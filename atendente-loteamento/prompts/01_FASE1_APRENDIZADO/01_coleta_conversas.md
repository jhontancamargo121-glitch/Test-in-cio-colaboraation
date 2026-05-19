# Coleta de Conversas — Fase 1: Aprendizado

**Versão:** 1.0  
**Data:** 2026-05-19  
**Objetivo:** Exportar e organizar conversas reais de vendas do WhatsApp para alimentar o pipeline de aprendizado da Fase 1

---

## Visão Geral

Esta etapa consiste em coletar as conversas históricas dos corretores com clientes. As conversas são o único material de treinamento do sistema — a qualidade e diversidade desta coleção determina diretamente a qualidade do atendente IA. Não use templates ou conversas fictícias.

**Quantidade mínima recomendada:** 30 conversas completas (do primeiro contato até o encerramento ou venda).

---

## Parte 1 — Exportar Conversas do WhatsApp

### Exportação no Android

1. Abrir o WhatsApp
2. Entrar na conversa desejada
3. Tocar nos três pontos (menu) no canto superior direito
4. Selecionar **Mais** → **Exportar conversa**
5. Escolher entre **Sem mídia** (apenas texto) ou **Incluir mídia** (inclui áudios e imagens)
   - **Recomendado: Incluir mídia** — os áudios são fundamentais para treinar o tom de voz
   - Áudios do WhatsApp são exportados como arquivos `.opus`
6. Selecionar destino: **Google Drive**, **E-mail** ou **Salvar localmente**
   - Recomendado: Google Drive → pasta compartilhada com o time
7. O arquivo exportado será um `.zip` contendo:
   - `_chat.txt` — transcrição textual da conversa
   - Arquivos de mídia nomeados como `PTT-YYYYMMDD-WAXXXX.opus` (áudios)
   - Imagens como `IMG-YYYYMMDD-WAXXXX.jpg`

**Limitação do Android:** O WhatsApp exporta no máximo os últimos 40.000 textos ou 10.000 mensagens com mídia por conversa.

### Exportação no iOS

1. Abrir o WhatsApp
2. Entrar na conversa desejada
3. Tocar no nome do contato no topo para abrir o perfil
4. Rolar até o final e tocar em **Exportar Chat**
5. Escolher **Incluir Mídia** (recomendado) ou **Sem Mídia**
6. Selecionar destino: **iCloud Drive**, **AirDrop** ou **E-mail**
   - Recomendado: salvar no iCloud Drive em pasta organizada
7. O arquivo exportado será um `.zip` com estrutura idêntica ao Android:
   - `_chat.txt`
   - Arquivos de áudio `.m4a` (iOS usa formato diferente do Android)
   - Imagens `.jpg`

**Nota iOS:** Mensagens de voz do iOS são exportadas como `.m4a` — o pipeline de transcrição Whisper suporta ambos os formatos (`.opus` e `.m4a`).

### Exportação via WhatsApp Web (alternativa)

O WhatsApp Web **não suporta exportação direta** de conversas. Use sempre o aplicativo móvel. Se necessário, acesse o backup do dispositivo:
- Android: `Android/media/com.whatsapp/WhatsApp/Databases/` (requer backup local sem criptografia)
- iOS: backup iTunes descriptografado → extração com ferramentas como iMazing

---

## Parte 2 — Estrutura de Pastas Esperada

Após exportar as conversas, organizá-las na seguinte estrutura antes de iniciar o pipeline:

```
data/
└── fase1/
    ├── conversas_brutas/
    │   ├── produto_A/
    │   │   ├── conv_001/
    │   │   │   ├── _chat.txt
    │   │   │   ├── PTT-20250301-WA0001.opus
    │   │   │   ├── PTT-20250301-WA0002.opus
    │   │   │   └── IMG-20250301-WA0001.jpg
    │   │   ├── conv_002/
    │   │   │   └── _chat.txt
    │   │   └── conv_003/
    │   │       └── ...
    │   ├── produto_B/
    │   │   ├── conv_001/
    │   │   └── ...
    │   └── produto_C/
    │       └── ...
    ├── audios_brutos/       ← criado automaticamente pelo pipeline
    ├── transcricoes/        ← criado pelo Whisper
    ├── conversas_xml/       ← criado pela classificação Claude
    ├── chromadb/            ← criado pelo script de população
    └── logs/                ← criado pelos scripts
```

**Regras de nomenclatura:**
- Pasta de conversa: `conv_NNN` com numeração sequencial dentro de cada produto
- Não usar nomes reais de clientes nas pastas (usar sequencial mesmo antes da anonimização)
- O `_chat.txt` deve permanecer com o nome original exportado pelo WhatsApp

### Script de organização automática

```bash
#!/bin/bash
# scripts/organizar_zips.sh
# Uso: ./scripts/organizar_zips.sh /caminho/para/zips produto_A

ZIPS_DIR="$1"
PRODUTO="$2"
DEST="data/fase1/conversas_brutas/${PRODUTO}"
COUNTER=1

mkdir -p "$DEST"

for zipfile in "$ZIPS_DIR"/*.zip; do
    [ -f "$zipfile" ] || continue
    FOLDER_NAME=$(printf "conv_%03d" $COUNTER)
    mkdir -p "$DEST/$FOLDER_NAME"
    unzip -q "$zipfile" -d "$DEST/$FOLDER_NAME/"
    echo "Extraído: $zipfile → $DEST/$FOLDER_NAME/"
    COUNTER=$((COUNTER + 1))
done

echo "Total de conversas organizadas: $((COUNTER - 1))"
```

---

## Parte 3 — Critérios de Seleção de Conversas

### O que INCLUIR

**Conversas com alta prioridade de inclusão:**

1. **Conversas que resultaram em venda** — são o exemplo mais valioso. Incluir 100% das que o corretor tiver disponíveis, independente do tamanho.

2. **Conversas que superaram objeções comuns** — cliente disse "está caro", "vou pensar", "preciso falar com meu cônjuge" e o corretor converteu ou conduziu bem o diálogo. Incluir pelo menos 5 exemplos por tipo de objeção.

3. **Conversas completas** — do primeiro "Olá" ao encerramento (seja venda, agendamento, ou despedida). Conversas incompletas (apenas meio do funil) são menos úteis.

4. **Conversas com uso de áudio** — corretores que usam mensagens de voz transmitem tom, ritmo e linguagem natural. Estes exemplos são mais ricos que texto puro.

5. **Conversas com clientes que fizeram muitas perguntas** — ricas em FAQ, detalhes de produto, condições de pagamento.

6. **Conversas de diferentes corretores** — captura variação de estilo; o sistema aprende a média e as melhores práticas.

7. **Conversas de épocas diferentes** — se o produto mudou de preço ou teve nova fase de lançamento, incluir conversas de cada período para cobrir as variações.

### O que DESCARTAR

**Conversas que NÃO devem ser incluídas:**

1. **Conversas sobre outros produtos** — se o corretor vende mais de um empreendimento, incluir apenas conversas do produto em questão, identificado pela pasta de produto.

2. **Conversas de suporte pós-venda** — reclamações sobre obra, prazo de entrega, documentação. O atendente IA é de vendas, não de suporte.

3. **Conversas internas** — com outros corretores, gestores, fornecedores. Incluir apenas conversas com clientes externos (potenciais compradores).

4. **Conversas muito curtas** — menos de 5 trocas de mensagem. Geralmente são apenas "boa tarde, tudo bem?" sem conteúdo útil. Exceção: se a conversa curta terminou em agendamento, incluir.

5. **Conversas com spam ou ruído** — cliente que mandou mensagem por engano, bots de spam, ou clientes que nunca responderam além da primeira mensagem.

6. **Conversas onde o corretor cometeu erros graves** — informações incorretas sobre preços, condições inexistentes, promessas fora do contrato. O sistema aprenderia práticas ruins.

7. **Conversas muito antigas** — mais de 2 anos. Preços, disponibilidade e condições mudaram; o sistema pode aprender informações desatualizadas.

### Tabela de decisão rápida

| Característica | Incluir? |
|----------------|----------|
| Resultou em venda | Sim, obrigatório |
| Superou objeção de preço | Sim, prioritário |
| Agendou visita | Sim |
| Somente texto, sem áudio | Sim (menos rico, mas válido) |
| Tem áudio do corretor | Sim, prioritário |
| Menos de 5 trocas | Não (exceto se fechou negócio) |
| Produto diferente do alvo | Não |
| Suporte pós-venda | Não |
| Corretor deu informação errada | Não |
| Mais de 2 anos atrás | Avaliar caso a caso |
| Conversa de grupo | Não |

---

## Parte 4 — Quantidade Mínima Recomendada

### Mínimo absoluto para operação

- **30 conversas completas** distribuídas entre as categorias abaixo

### Distribuição recomendada para 30 conversas

| Tipo de conversa | Mínimo | Ideal |
|-----------------|--------|-------|
| Convertidas em venda | 8 | 15+ |
| Superaram objeção de preço | 5 | 8 |
| Agendaram visita (sem vender ainda) | 4 | 6 |
| Cliente fez muitas perguntas (FAQ rico) | 5 | 8 |
| Cliente desistiu (com boa condução do corretor) | 4 | 6 |
| Clientes irritados ou impacientes | 2 | 4 |
| Despedidas com CTA futuro | 2 | 3 |

**Por que 30 é o mínimo e não 10 ou 100?**

Com menos de 30 conversas, o ChromaDB não tem exemplos suficientes para cobrir a diversidade de situações. A busca semântica retorna o mesmo exemplo para perguntas diferentes. Com 30 conversas bem selecionadas, o sistema já funciona em nível básico. Com 100+, a qualidade aumenta significativamente. O ideal para lançamento em produção é 60–100 conversas.

### Se não houver conversas suficientes

Se o corretor tiver menos de 30 conversas completas disponíveis:

1. Incluir conversas de outros corretores da mesma empresa que vendem o mesmo produto
2. Incluir conversas de produtos similares (ex.: outros loteamentos do mesmo padrão), com nota no XML de que é produto diferente
3. Entrevistar o corretor e transcrever manualmente 5–10 conversas simuladas com base na sua experiência (menos ideal, mas válido para bootstrap)

---

## Parte 5 — Organização por Produto de Origem

Cada conversa deve ser associada ao empreendimento/produto que está sendo vendido. Isso é crítico porque:
- Preços, disponibilidade e características mudam entre produtos
- O sistema usa o `produto_origem` para filtrar contexto no RAG
- Evita que o atendente misture informações de produtos diferentes

### Identificar o produto de uma conversa

**Método 1 — Pelo histórico do corretor:** Perguntar ao corretor qual produto estava sendo trabalhado naquele período e naquele contato.

**Método 2 — Pelo conteúdo da conversa:** Procurar no `_chat.txt` por menções ao nome do empreendimento, localização, ou código do lote.

```bash
# Buscar menções ao nome do produto em todas as conversas
grep -l "Nome do Empreendimento" data/fase1/conversas_brutas/**/chat.txt
```

**Método 3 — Pela data:** Se o corretor trabalhava apenas um produto em determinado período, a data de exportação identifica o produto.

### Codificação de produtos

Definir códigos curtos e consistentes para cada produto antes de começar a organização:

```python
# app/config/produtos.py
PRODUTOS = {
    "PROD_A": {
        "nome_completo": "Residencial São José — Fase 1",
        "cidade": "Sorocaba",
        "tipo": "loteamento_fechado",
        "status": "em_vendas",
    },
    "PROD_B": {
        "nome_completo": "Parque das Araucárias — Fase 2",
        "cidade": "Campinas",
        "tipo": "loteamento_aberto",
        "status": "lancamento",
    },
    # ... adicionar produtos reais aqui
}
```

Usar estes códigos como nome da pasta em `conversas_brutas/PROD_A/`, `conversas_brutas/PROD_B/`, etc.

### Metadados mínimos por conversa

Criar um arquivo `meta.json` dentro de cada pasta de conversa com as informações mínimas:

```json
{
  "id_conversa": "conv_001",
  "produto_origem": "PROD_A",
  "corretor": "corretor_01",
  "data_inicio": "2025-03-01",
  "data_fim": "2025-03-15",
  "resultado": "venda",
  "tem_audio": true,
  "notas": "Cliente perguntou muito sobre infraestrutura e financiamento"
}
```

O campo `resultado` aceita: `venda`, `agendamento`, `em_andamento`, `desistencia`, `desqualificado`.

### Script de validação da organização

```python
# scripts/validar_organizacao.py
import json
from pathlib import Path

BASE = Path("data/fase1/conversas_brutas")
erros = []

for produto_dir in sorted(BASE.iterdir()):
    if not produto_dir.is_dir():
        continue
    
    conversas = [d for d in produto_dir.iterdir() if d.is_dir()]
    print(f"\nProduto: {produto_dir.name} — {len(conversas)} conversa(s)")
    
    for conv_dir in sorted(conversas):
        # Verificar _chat.txt
        chat_files = list(conv_dir.glob("*chat.txt")) + list(conv_dir.glob("*_chat.txt"))
        if not chat_files:
            erros.append(f"SEM _chat.txt: {conv_dir}")
        
        # Verificar meta.json
        meta_file = conv_dir / "meta.json"
        if not meta_file.exists():
            erros.append(f"SEM meta.json: {conv_dir}")
        else:
            meta = json.loads(meta_file.read_text())
            for campo in ["id_conversa", "produto_origem", "resultado"]:
                if campo not in meta:
                    erros.append(f"CAMPO FALTANDO em {conv_dir}/meta.json: {campo}")
        
        # Contar áudios
        audios = list(conv_dir.glob("*.opus")) + list(conv_dir.glob("*.m4a"))
        print(f"  {conv_dir.name}: {len(chat_files)} chat.txt, {len(audios)} áudio(s)")

print(f"\n--- RESULTADO ---")
if erros:
    print(f"PROBLEMAS ENCONTRADOS ({len(erros)}):")
    for e in erros:
        print(f"  ✗ {e}")
else:
    print("Organização OK — todas as conversas têm estrutura correta")
```

---

## Checklist de Coleta

Antes de passar para a próxima etapa (transcrição e classificação), confirmar:

- [ ] Pelo menos 30 conversas exportadas e organizadas nas pastas corretas
- [ ] Cada conversa tem `_chat.txt` e `meta.json`
- [ ] Conversas distribuídas em pelo menos 4 das 7 categorias da tabela de distribuição
- [ ] Cada pasta de produto contém apenas conversas do produto correspondente
- [ ] Nenhuma pasta usa o nome real do cliente (usar sequencial)
- [ ] Arquivos de mídia (áudios) estão presentes nas conversas onde existiam
- [ ] Script `validar_organizacao.py` rodou sem erros
- [ ] Total de conversas documentado em `data/fase1/logs/coleta_resumo.txt`

Ao concluir, registrar no arquivo de log:

```bash
echo "Coleta concluída em $(date)" > data/fase1/logs/coleta_resumo.txt
echo "Total de conversas: $(find data/fase1/conversas_brutas -name 'meta.json' | wc -l)" >> data/fase1/logs/coleta_resumo.txt
echo "Total de áudios: $(find data/fase1/conversas_brutas -name '*.opus' -o -name '*.m4a' | wc -l)" >> data/fase1/logs/coleta_resumo.txt
find data/fase1/conversas_brutas -mindepth 1 -maxdepth 1 -type d | while read p; do
    count=$(find "$p" -name 'meta.json' | wc -l)
    echo "  $(basename $p): $count conversa(s)"
done >> data/fase1/logs/coleta_resumo.txt
cat data/fase1/logs/coleta_resumo.txt
```
