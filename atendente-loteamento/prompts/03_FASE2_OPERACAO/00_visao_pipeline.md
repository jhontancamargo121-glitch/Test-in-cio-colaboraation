# Visão do Pipeline — Fase 2: Operação em Tempo Real

**Versão:** 1.0  
**Data:** 2026-05-19  
**Escopo:** Processamento completo de uma mensagem recebida via WhatsApp até a resposta enviada ao cliente

---

## Visão Geral

A Fase 2 é o núcleo operacional do sistema. Cada mensagem recebida percorre um pipeline de 10 etapas sequenciais com ramificações condicionais. O objetivo central é responder em menos de 3 segundos para 95% das mensagens, mantendo contexto conversacional, qualidade de resposta e rastreabilidade completa.

O pipeline roda inteiramente em Python assíncrono (FastAPI + asyncio). Nenhuma etapa bloqueia o event loop por mais de 50ms — operações I/O-bound (banco, LLM, ChromaDB, Evolution API) são todas `await`-adas.

---

## Diagrama de Fluxo

```
Webhook Evolution API
        │
        ▼
┌─────────────────────┐
│  1. Recepção        │  ~5ms
│  Webhook FastAPI    │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  2. Carrega Cliente │  ~10ms (cache Redis ou DB)
│  do Banco de Dados  │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  3. Detector de     │  ~300ms (Claude Haiku, chamada leve)
│  Intenção           │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  4. RAG ChromaDB    │  ~50ms (similarity search local)
│  Busca Contexto     │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  5. Monta Prompt    │  ~5ms (CPU-bound, sem I/O)
│  com Cache Hints    │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  6. Chama Claude    │  ~1.5–2s (maior latência do pipeline)
│  Sonnet 4.6         │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  7. Salva Resposta  │  ~10ms (INSERT assíncrono)
│  no Banco           │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  8. Rolling Summary │  ~300ms se ativado, 0ms se não
│  (condicional)      │  (chamada Haiku para sumarização)
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  9. Detecta         │  ~5ms (regex + parsing de entidades)
│  Agendamento        │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ 10. Envia Resposta  │  ~100ms (HTTP para Evolution API)
│  Evolution API      │
└─────────────────────┘
```

---

## Detalhamento de Cada Etapa

### Etapa 1 — Recepção do Webhook

**Responsável:** `app/webhooks/evolution_handler.py`  
**Latência esperada:** < 5ms  
**SLA:** FastAPI deve retornar `200 OK` ao webhook da Evolution API em menos de 500ms para evitar retry automático. O processamento pesado ocorre em background task via `BackgroundTasks`.

```python
# Estrutura do payload Evolution API v2
{
  "event": "messages.upsert",
  "instance": "minha-instancia",
  "data": {
    "key": {
      "remoteJid": "5511999998888@s.whatsapp.net",
      "fromMe": false,
      "id": "3EB0A1B2C3D4E5F60001"
    },
    "message": {
      "conversation": "Olá, quero saber sobre os lotes disponíveis"
    },
    "messageTimestamp": 1716134400,
    "pushName": "João Silva"
  }
}
```

**Validações na recepção:**
- Verificar assinatura HMAC-SHA256 do header `x-webhook-secret`
- Ignorar mensagens com `fromMe: true` (evitar loop de resposta)
- Ignorar mensagens de grupos (`remoteJid` terminado em `@g.us`)
- Ignorar status updates (`messageTimestamp` muito antigo — > 30s de delay)
- Normalizar `remoteJid` removendo sufixo `@s.whatsapp.net` para obter número limpo

---

### Etapa 2 — Carrega Cliente do Banco de Dados

**Responsável:** `app/services/cliente_service.py`  
**Latência esperada:** 5–15ms (DB hit) ou < 1ms (cache Redis)  
**Modelo de dados:** Tabela `clientes` com campos: `id`, `whatsapp`, `nome`, `fase_funil`, `produto_interesse`, `historico_msgs` (JSONB), `rolling_summary`, `total_msgs`, `created_at`, `updated_at`

**Comportamento:**
- Se cliente não existe na base: criar registro com `fase_funil = 'cold'`
- Se cliente existe: carregar apenas as últimas `N` mensagens do histórico (padrão: 20 mensagens) para não exceder janela de contexto
- O rolling summary (texto comprimido das mensagens antigas) é sempre carregado integralmente

```python
async def get_or_create_cliente(
    session: AsyncSession,
    whatsapp: str,
    nome: str | None = None,
) -> Cliente:
    result = await session.execute(
        select(Cliente).where(Cliente.whatsapp == whatsapp)
    )
    cliente = result.scalar_one_or_none()
    if cliente is None:
        cliente = Cliente(
            whatsapp=whatsapp,
            nome=nome,
            fase_funil="cold",
            total_msgs=0,
        )
        session.add(cliente)
        await session.flush()  # obtém ID sem commit
    return cliente
```

---

### Etapa 3 — Detector de Intenção

**Responsável:** `app/services/intent_detector.py`  
**Modelo:** Claude Haiku 3.5 (custo ~$0.0002 por chamada)  
**Latência esperada:** 200–400ms  
**Objetivo:** Classificar a mensagem em uma das intenções predefinidas antes de construir o prompt completo. Isso permite:
- Selecionar o template de prompt correto (vendas, objeção, agendamento, fora de escopo)
- Decidir a profundidade da busca RAG
- Sinalizar mensagens urgentes (ex.: cliente irritado)

**Intenções suportadas:**

| Código | Descrição | Ação downstream |
|--------|-----------|-----------------|
| `INTEREST_LOTE` | Cliente pergunta sobre lote específico | RAG profundo + detalhes do produto |
| `PRICE_INQUIRY` | Pergunta sobre preço ou condições | RAG sobre tabela de preços |
| `OBJECTION` | Objeção de compra (caro, longe, etc.) | Template de contorno de objeção |
| `SCHEDULE_REQUEST` | Quer agendar visita ou ligação | Acionar fluxo de agendamento |
| `GENERAL_QUESTION` | Dúvida genérica sobre o empreendimento | RAG padrão |
| `OUT_OF_SCOPE` | Mensagem não relacionada a vendas | Resposta padrão de redirecionamento |
| `ANGRY_CUSTOMER` | Tom agressivo ou reclamação | Escalar para humano, tom mais empático |
| `FAREWELL` | Despedida ou encerramento | Resposta de fechamento + CTA agendamento |

**Prompt do detector (otimizado para brevidade):**
```
Você é um classificador de intenções para uma imobiliária.
Mensagem: "{mensagem}"
Responda APENAS com o código JSON: {"intent": "<CODIGO>", "confidence": 0.0-1.0}
Códigos válidos: INTEREST_LOTE, PRICE_INQUIRY, OBJECTION, SCHEDULE_REQUEST, GENERAL_QUESTION, OUT_OF_SCOPE, ANGRY_CUSTOMER, FAREWELL
```

---

### Etapa 4 — RAG ChromaDB

**Responsável:** `app/services/rag_service.py`  
**Tecnologia:** ChromaDB com embeddings `text-embedding-3-small` (OpenAI) ou `voyage-02` (Voyage AI)  
**Latência esperada:** 30–80ms (busca vetorial local)  
**Coleções ChromaDB:**

| Coleção | Conteúdo | Documentos estimados |
|---------|----------|----------------------|
| `conversas_anonimizadas` | Exemplos de conversas bem-sucedidas da Fase 1 | 500–2000 |
| `produtos_loteamento` | Fichas técnicas dos lotes, plantas, infraestrutura | 50–200 |
| `objecoes_respostas` | Pares objeção → resposta validada | 30–100 |
| `tabela_precos` | Preços, condições de pagamento, promoções | 20–50 |
| `faq_empreendimento` | Perguntas frequentes e respostas oficiais | 50–150 |

**Lógica de busca por intenção:**
```python
INTENT_TO_COLLECTIONS = {
    "INTEREST_LOTE":     ["produtos_loteamento", "conversas_anonimizadas"],
    "PRICE_INQUIRY":     ["tabela_precos", "conversas_anonimizadas"],
    "OBJECTION":         ["objecoes_respostas", "conversas_anonimizadas"],
    "SCHEDULE_REQUEST":  ["conversas_anonimizadas"],
    "GENERAL_QUESTION":  ["faq_empreendimento", "produtos_loteamento"],
    "OUT_OF_SCOPE":      [],   # sem busca RAG
    "ANGRY_CUSTOMER":    ["objecoes_respostas"],
    "FAREWELL":          [],   # sem busca RAG
}

async def search_context(intent: str, query: str, n_results: int = 5) -> list[str]:
    collections = INTENT_TO_COLLECTIONS.get(intent, [])
    results = []
    for col_name in collections:
        col = chroma_client.get_collection(col_name)
        hits = col.query(query_texts=[query], n_results=n_results)
        results.extend(hits["documents"][0])
    return results[:8]  # máximo 8 chunks para não inflar o prompt
```

---

### Etapa 5 — Monta Prompt com Cache Hints

**Responsável:** `app/services/prompt_builder.py`  
**Latência esperada:** < 5ms (CPU-bound)  
**Estratégia de cache:** O system prompt e as instruções base são marcados com `cache_control: {"type": "ephemeral"}` da API da Anthropic. Isso armazena a parte estática do prompt no cache de servidor (~5 min TTL), reduzindo tokens processados e custo em ~80% para o system prompt.

**Estrutura do prompt montado:**

```python
messages = [
    # ---- BLOCO CACHEÁVEL (não muda entre mensagens do mesmo cliente) ----
    {
        "role": "user",
        "content": [
            {
                "type": "text",
                "text": SYSTEM_INSTRUCTIONS,  # ~2000 tokens
                "cache_control": {"type": "ephemeral"}
            },
            {
                "type": "text", 
                "text": format_rag_context(rag_chunks),  # ~1000 tokens
                "cache_control": {"type": "ephemeral"}
            }
        ]
    },
    # ---- HISTÓRICO (parcialmente cacheável se conversa longa) ----
    *format_historico(cliente.rolling_summary, ultimas_msgs),
    # ---- MENSAGEM ATUAL (sempre nova, nunca cacheada) ----
    {
        "role": "user",
        "content": mensagem_atual
    }
]
```

**Tokens típicos por categoria:**
- System instructions: ~2.000 tokens (cacheado)
- RAG context: ~800–1.500 tokens (cacheado)
- Rolling summary: ~300 tokens (cacheado se não mudou)
- Histórico recente (20 msgs): ~1.500 tokens
- Mensagem atual: ~50 tokens
- **Total médio: ~5.500–6.000 tokens de input**

---

### Etapa 6 — Chamada ao Claude Sonnet 4.6

**Responsável:** `app/services/llm_service.py`  
**Modelo:** `claude-sonnet-4-6`  
**Latência esperada:** 1.200–2.500ms (first token ~800ms)  
**Parâmetros:**

```python
response = await anthropic_client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=600,       # resposta curta para WhatsApp
    temperature=0.7,      # alguma variação para não soar robótico
    messages=messages,
    system=SYSTEM_PROMPT,
)
```

**Custo estimado por mensagem:**
- Input: 6.000 tokens × $3/MTok = $0.018
- Com cache (80% hit rate): $0.018 × 0.2 = ~$0.0036 efetivo
- Output: 200 tokens × $15/MTok = $0.003
- **Custo total médio por mensagem: ~$0.006 a $0.007**

**Tratamento de erros:**
- `anthropic.APITimeoutError`: retry com backoff exponencial (2 tentativas)
- `anthropic.RateLimitError`: enfileirar mensagem e responder com mensagem de espera
- `anthropic.APIStatusError` (5xx): fallback para resposta padrão + alertar via Sentry

---

### Etapa 7 — Salva Resposta no Banco

**Responsável:** `app/services/mensagem_service.py`  
**Latência esperada:** 8–15ms  
**Operações realizadas em uma transação:**
1. `INSERT` na tabela `mensagens` (mensagem do cliente + resposta do assistente)
2. `UPDATE` em `clientes.total_msgs += 2`
3. `UPDATE` em `clientes.updated_at = now()`
4. Se intenção foi `INTEREST_LOTE` ou `PRICE_INQUIRY`: `UPDATE clientes.fase_funil`

```python
async def salvar_troca(
    session: AsyncSession,
    cliente_id: int,
    msg_cliente: str,
    msg_assistente: str,
    intencao: str,
    tokens_usados: int,
    custo_usd: float,
) -> None:
    session.add(Mensagem(
        cliente_id=cliente_id,
        role="user",
        content=msg_cliente,
        intencao_detectada=intencao,
        created_at=datetime.utcnow(),
    ))
    session.add(Mensagem(
        cliente_id=cliente_id,
        role="assistant",
        content=msg_assistente,
        tokens_input=tokens_usados,
        custo_usd=custo_usd,
        created_at=datetime.utcnow(),
    ))
    await session.execute(
        update(Cliente)
        .where(Cliente.id == cliente_id)
        .values(total_msgs=Cliente.total_msgs + 2, updated_at=datetime.utcnow())
    )
```

---

### Etapa 8 — Atualização do Rolling Summary (Condicional)

**Responsável:** `app/services/summary_service.py`  
**Ativação:** Quando `cliente.total_msgs % 10 == 0` (a cada 10 mensagens trocadas)  
**Modelo:** Claude Haiku 3.5 (barato, tarefa simples de sumarização)  
**Latência esperada:** 250–400ms quando ativado; 0ms quando não ativado

**Objetivo:** Manter um resumo comprimido das mensagens mais antigas, evitando crescimento ilimitado do contexto. O rolling summary substitui as mensagens antigas no contexto enviado ao Claude Sonnet.

**Estratégia:**
```python
async def atualizar_rolling_summary(
    session: AsyncSession,
    cliente: Cliente,
    mensagens_antigas: list[Mensagem],  # as que excedem as últimas 20
) -> str:
    prompt = f"""
    Resumo atual do cliente: {cliente.rolling_summary or "Nenhum ainda."}
    
    Novas mensagens para incorporar ao resumo:
    {format_mensagens(mensagens_antigas)}
    
    Gere um resumo atualizado em até 300 palavras que capture:
    - Produtos de interesse mencionados
    - Objeções levantadas e como foram tratadas
    - Nível de interesse atual (frio/morno/quente)
    - Compromissos assumidos (visitas agendadas, materiais enviados)
    - Tom emocional do cliente
    """
    
    response = await anthropic_client.messages.create(
        model="claude-haiku-3-5",
        max_tokens=400,
        messages=[{"role": "user", "content": prompt}]
    )
    
    novo_summary = response.content[0].text
    await session.execute(
        update(Cliente)
        .where(Cliente.id == cliente.id)
        .values(rolling_summary=novo_summary)
    )
    return novo_summary
```

---

### Etapa 9 — Detecção de Agendamento

**Responsável:** `app/services/schedule_detector.py`  
**Latência esperada:** 2–10ms (regex + heurísticas simples)  
**Ativação:** Se intenção da Etapa 3 foi `SCHEDULE_REQUEST` OU se a resposta do assistente contém entidades de data/hora

**O que detectar na resposta do assistente:**
- Menção a dia da semana: regex `(segunda|terça|quarta|quinta|sexta|sábado|domingo)`
- Horário: regex `(\d{1,2}[h:]\d{0,2})`
- Frases de confirmação: `"combinado"`, `"agendado"`, `"confirmo"`

**Ação:**
```python
async def processar_agendamento(
    resposta: str,
    cliente: Cliente,
    session: AsyncSession,
) -> None:
    agendamento = extrair_agendamento(resposta)
    if agendamento:
        session.add(Agendamento(
            cliente_id=cliente.id,
            tipo=agendamento.tipo,        # "visita" | "ligacao" | "video"
            data_hora_sugerida=agendamento.datetime,
            status="pendente_confirmacao",
            origem_msg_id=agendamento.mensagem_id,
        ))
        # Disparar notificação interna para corretor responsável
        await notificar_corretor(cliente, agendamento)
```

---

### Etapa 10 — Envio via Evolution API

**Responsável:** `app/services/evolution_service.py`  
**Latência esperada:** 80–200ms (HTTP externo)  
**Endpoint:** `POST {EVOLUTION_API_URL}/message/sendText/{instancia}`

```python
async def enviar_mensagem(
    numero: str,
    texto: str,
    delay_digitando: int = 1500,  # milissegundos de "digitando..."
) -> dict:
    # 1. Simular "digitando" para naturalidade
    await httpx_client.post(
        f"{EVOLUTION_API_URL}/chat/sendPresence/{INSTANCIA}",
        json={"number": numero, "options": {"presence": "composing", "delay": delay_digitando}},
        headers={"apikey": EVOLUTION_API_KEY},
    )
    
    # 2. Enviar mensagem real
    response = await httpx_client.post(
        f"{EVOLUTION_API_URL}/message/sendText/{INSTANCIA}",
        json={
            "number": numero,
            "options": {"delay": delay_digitando, "presence": "composing"},
            "textMessage": {"text": texto},
        },
        headers={"apikey": EVOLUTION_API_KEY},
        timeout=10.0,
    )
    response.raise_for_status()
    return response.json()
```

---

## Latências e SLAs

### Orçamento de Latência por Etapa

| Etapa | P50 | P95 | P99 |
|-------|-----|-----|-----|
| 1. Recepção webhook | 3ms | 8ms | 15ms |
| 2. Carrega cliente | 8ms | 20ms | 50ms |
| 3. Detector intenção | 250ms | 450ms | 700ms |
| 4. RAG ChromaDB | 40ms | 100ms | 200ms |
| 5. Monta prompt | 2ms | 5ms | 10ms |
| 6. Claude Sonnet 4.6 | 1.5s | 2.5s | 4s |
| 7. Salva no banco | 10ms | 25ms | 60ms |
| 8. Rolling summary | 0ms* | 350ms* | 500ms* |
| 9. Detecta agendamento | 3ms | 8ms | 15ms |
| 10. Envia Evolution API | 100ms | 250ms | 500ms |
| **TOTAL** | **~2.0s** | **~3.4s** | **~6.0s** |

*Etapa 8 só ativa a cada 10 mensagens; P50/P95/P99 se ativada.

### Meta de SLA

- **Meta principal:** 95% das mensagens respondidas em < 3 segundos
- **Meta secundária:** 99% das mensagens respondidas em < 6 segundos
- **Timeout máximo:** Mensagem marcada como falha após 10 segundos; cliente recebe aviso automático de indisponibilidade temporária

---

## Decisões de Arquitetura

### Por que Haiku no detector de intenção e não Sonnet?

O detector de intenção precisa apenas classificar em um de 8 rótulos fixos. Haiku custa ~15x menos que Sonnet e responde em menos da metade do tempo. A qualidade para classificação binária/multiclasse simples é equivalente. Sonnet é reservado para a geração de resposta, onde qualidade narrativa importa.

### Por que ChromaDB local e não um serviço gerenciado?

ChromaDB embarcado (modo persistente em disco) tem latência de busca de 30–80ms, sem overhead de rede. Para o volume esperado (< 5.000 documentos), um serviço gerenciado como Pinecone acrescentaria 100–200ms de latência de rede sem benefício real. A troca para serviço gerenciado faz sentido acima de 50.000 documentos ou em setup multi-instância.

### Por que `BackgroundTasks` e não uma fila (Redis/Celery)?

No volume atual (estimado < 500 mensagens/dia), a execução direta em BackgroundTask do FastAPI é suficiente e elimina a dependência de Redis como broker. A migração para Celery/Redis está planejada se o volume ultrapassar 5.000 mensagens/dia ou se for necessário retry sofisticado com dead-letter queue.

### Cache de prompt da Anthropic

O cache de prompt (`cache_control: ephemeral`) reduz o custo do system prompt em ~80% quando o mesmo bloco de texto é reutilizado dentro de 5 minutos. Como o system prompt muda raramente (apenas quando regras de negócio mudam), na prática o custo de input cai para ~20% do valor nominal para clientes ativos.

---

## Monitoramento e Observabilidade

Cada execução do pipeline registra um `PipelineTrace` com:
- `pipeline_id`: UUID único por execução
- `cliente_id`: FK para cliente
- `intencao_detectada`: resultado da Etapa 3
- `rag_chunks_usados`: quantidade de chunks retornados
- `tokens_input`, `tokens_output`, `cache_read_tokens`
- `custo_usd`: calculado ao final
- `latencia_total_ms`: tempo total do pipeline
- `latencia_llm_ms`: tempo exclusivo da chamada ao Claude
- `status`: `success` | `timeout` | `llm_error` | `send_error`

Dashboards Grafana monitoram:
- Latência P95 do pipeline completo (alerta se > 4s)
- Taxa de erros por etapa (alerta se > 2%)
- Custo diário estimado em USD (alerta se > $5/dia)
- Distribuição de intenções detectadas (detecta anomalias comportamentais)
