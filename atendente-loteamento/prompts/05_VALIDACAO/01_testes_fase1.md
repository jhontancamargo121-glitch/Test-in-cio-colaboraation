# Checklist de Validação — Fase 1: Aprendizado

**Versão:** 1.0  
**Data:** 2026-05-19  
**Pré-requisito:** Fase 1 concluída (transcrições feitas, conversas classificadas, anonimização aplicada, ChromaDB populado)

---

## Visão Geral

Este checklist garante que os artefatos produzidos na Fase 1 têm qualidade suficiente para alimentar a Fase 2. Cada item possui critério de aceitação, comando de verificação e ação corretiva caso falhe.

Execute os checks na ordem listada. Falhas em checks iniciais (banco de dados, arquivos) invalidam checks posteriores.

---

## Pré-requisitos para rodar o checklist

```bash
# Ativar ambiente virtual do projeto
source .venv/bin/activate

# Garantir que as dependências estão instaladas
pip install -r requirements.txt

# Configurar variável de ambiente para dev
export DATABASE_URL="sqlite+aiosqlite:///./dev.db"

# Verificar que o diretório de dados existe
ls data/fase1/conversas_xml/
ls data/fase1/chromadb/
```

---

## CHECK 1 — Qualidade do XML Gerado

### Critério de aceitação

- Pelo menos **3 exemplos por categoria** de intenção (ver lista abaixo)
- Cada XML deve passar na validação de schema
- Nenhum campo obrigatório ausente

### Categorias esperadas e quantidade mínima

| Categoria | Mínimo | Campo XML |
|-----------|--------|-----------|
| `INTEREST_LOTE` | 5 | `<intencao>INTEREST_LOTE</intencao>` |
| `PRICE_INQUIRY` | 5 | `<intencao>PRICE_INQUIRY</intencao>` |
| `OBJECTION` | 5 | `<intencao>OBJECTION</intencao>` |
| `SCHEDULE_REQUEST` | 3 | `<intencao>SCHEDULE_REQUEST</intencao>` |
| `GENERAL_QUESTION` | 3 | `<intencao>GENERAL_QUESTION</intencao>` |
| `FAREWELL` | 3 | `<intencao>FAREWELL</intencao>` |
| `ANGRY_CUSTOMER` | 2 | `<intencao>ANGRY_CUSTOMER</intencao>` |

### Comando de verificação

```python
# scripts/check_xml_quality.py
import os
import xml.etree.ElementTree as ET
from pathlib import Path
from collections import Counter, defaultdict

XML_DIR = Path("data/fase1/conversas_xml")
REQUIRED_FIELDS = [
    "id_conversa", "produto_origem", "intencao",
    "fase_funil", "turno_cliente", "turno_assistente",
    "qualidade_resposta", "notas"
]
MIN_PER_CATEGORY = {
    "INTEREST_LOTE": 5,
    "PRICE_INQUIRY": 5,
    "OBJECTION": 5,
    "SCHEDULE_REQUEST": 3,
    "GENERAL_QUESTION": 3,
    "FAREWELL": 3,
    "ANGRY_CUSTOMER": 2,
}

errors = []
category_counts = Counter()
category_examples = defaultdict(list)

xml_files = list(XML_DIR.glob("**/*.xml"))
print(f"Total de arquivos XML encontrados: {len(xml_files)}")

for xml_file in xml_files:
    try:
        tree = ET.parse(xml_file)
        root = tree.getroot()
    except ET.ParseError as e:
        errors.append(f"XML INVÁLIDO: {xml_file} — {e}")
        continue

    # Verificar campos obrigatórios
    missing = []
    for field in REQUIRED_FIELDS:
        if root.find(field) is None:
            missing.append(field)
    if missing:
        errors.append(f"CAMPOS AUSENTES em {xml_file.name}: {missing}")

    # Contar por categoria
    intencao_elem = root.find("intencao")
    if intencao_elem is not None:
        intencao = intencao_elem.text.strip()
        category_counts[intencao] += 1
        if category_counts[intencao] <= 3:
            # Guardar primeiros 3 exemplos para revisão manual
            turno_cliente = root.findtext("turno_cliente", "N/A")[:80]
            category_examples[intencao].append({
                "file": xml_file.name,
                "preview": turno_cliente
            })

# Verificar mínimos por categoria
print("\n--- CONTAGEM POR CATEGORIA ---")
for cat, min_count in MIN_PER_CATEGORY.items():
    actual = category_counts.get(cat, 0)
    status = "OK" if actual >= min_count else "FALHOU"
    print(f"  [{status}] {cat}: {actual}/{min_count}")
    if actual < min_count:
        errors.append(f"INSUFICIENTE: {cat} tem {actual} exemplos, mínimo é {min_count}")

# Mostrar 3 exemplos por categoria para revisão manual
print("\n--- EXEMPLOS POR CATEGORIA (primeiros 3) ---")
for cat, examples in sorted(category_examples.items()):
    print(f"\n  {cat}:")
    for ex in examples:
        print(f"    [{ex['file']}] {ex['preview']}...")

# Relatório final
print(f"\n--- RESULTADO FINAL ---")
if errors:
    print(f"FALHOU — {len(errors)} erro(s) encontrado(s):")
    for err in errors:
        print(f"  ✗ {err}")
    exit(1)
else:
    print(f"PASSOU — {len(xml_files)} XMLs válidos, todas as categorias OK")
```

**Rodar com:**
```bash
python scripts/check_xml_quality.py
```

**Ação corretiva se falhar:**
- XMLs inválidos: re-rodar o script de geração para aquelas conversas
- Categorias insuficientes: selecionar mais conversas da categoria faltante do pool original
- Campos ausentes: verificar o prompt de geração de XML (ver `prompts/01_FASE1_APRENDIZADO/03_geracao_xml.md`)

---

## CHECK 2 — Anonimização de Dados Pessoais

### Critério de aceitação

**Zero** ocorrências de qualquer dado pessoal real nos arquivos XML após anonimização. Dados pessoais incluem:
- Nomes próprios de clientes (não do assistente)
- CPF, CNPJ, RG
- Telefones e celulares
- E-mails
- Endereços residenciais completos
- Nomes de cidades fora das já mencionadas no material de vendas do loteamento

### Comando de verificação

```python
# scripts/check_anonimizacao.py
import re
from pathlib import Path

XML_DIR = Path("data/fase1/conversas_xml")

# Padrões de dados pessoais que NÃO devem aparecer
PATTERNS = {
    "CPF":            re.compile(r'\d{3}[\.\-]?\d{3}[\.\-]?\d{3}[\.\-]?\d{2}'),
    "Telefone_BR":    re.compile(r'(?:\+55\s?)?(?:\(?\d{2}\)?\s?)(?:9\s?)?\d{4}[-\s]?\d{4}'),
    "Email":          re.compile(r'[a-zA-Z0-9._%+\-]+@[a-zA-Z0-9.\-]+\.[a-zA-Z]{2,}'),
    "CNPJ":           re.compile(r'\d{2}[\.\-]?\d{3}[\.\-]?\d{3}[\/]?\d{4}[\-]?\d{2}'),
    "Placa_Veiculo":  re.compile(r'[A-Z]{3}[\-\s]?\d[A-Z0-9]\d{2}'),
    "RG":             re.compile(r'\d{1,2}[\.\-]?\d{3}[\.\-]?\d{3}[\-]?[0-9Xx]'),
}

# Nomes de placeholder válidos (não são dados reais)
VALID_PLACEHOLDERS = {
    "[CLIENTE]", "[NOME]", "[TELEFONE]", "[EMAIL]", "[CPF]",
    "[ENDERECO]", "[CORRETOR]", "CLIENTE_ANONIMO",
}

violations = []

for xml_file in sorted(Path(XML_DIR).glob("**/*.xml")):
    content = xml_file.read_text(encoding="utf-8")
    
    for pattern_name, pattern in PATTERNS.items():
        matches = pattern.findall(content)
        # Filtrar matches que são apenas placeholders
        real_matches = [
            m for m in matches
            if m.upper() not in VALID_PLACEHOLDERS
        ]
        if real_matches:
            violations.append({
                "file": xml_file.name,
                "type": pattern_name,
                "matches": real_matches[:3],  # mostrar até 3 ocorrências
            })

print(f"Arquivos verificados: {len(list(XML_DIR.glob('**/*.xml')))}")
print(f"\n--- VERIFICAÇÃO DE ANONIMIZAÇÃO ---")

if violations:
    print(f"FALHOU — {len(violations)} violação(ões) encontrada(s):\n")
    for v in violations:
        print(f"  Arquivo: {v['file']}")
        print(f"  Tipo: {v['type']}")
        print(f"  Exemplos: {v['matches']}")
        print()
    exit(1)
else:
    print("PASSOU — Nenhum dado pessoal detectado nos XMLs")
```

**Rodar com:**
```bash
python scripts/check_anonimizacao.py
```

**Verificação adicional manual (obrigatória):**
```bash
# Buscar padrões de nome próprio (heurística: palavras capitalizadas isoladas)
grep -rn --include="*.xml" -P '[A-Z][a-z]{3,} [A-Z][a-z]{3,}' data/fase1/conversas_xml/ | head -20

# Buscar possíveis endereços
grep -rn --include="*.xml" -iP 'rua |av\.|avenida |bairro |cep ' data/fase1/conversas_xml/ | head -20
```

**Ação corretiva se falhar:**
- Re-rodar o pipeline de anonimização nos arquivos com violação
- Ver `prompts/01_FASE1_APRENDIZADO/04_anonimizacao.md` para o prompt correto
- Após re-anonimizar, rodar este check novamente até passar com zero violações

---

## CHECK 3 — ChromaDB Populado Corretamente

### Critério de aceitação

- Todas as 5 coleções existem e têm documentos
- Quantidade mínima de documentos por coleção
- Busca semântica retorna resultados relevantes (teste de sanidade)

### Quantidades mínimas esperadas

| Coleção | Mínimo de documentos |
|---------|----------------------|
| `conversas_anonimizadas` | 100 |
| `produtos_loteamento` | 10 |
| `objecoes_respostas` | 15 |
| `tabela_precos` | 5 |
| `faq_empreendimento` | 10 |

### Comando de verificação

```python
# scripts/check_chromadb.py
import chromadb
from chromadb.config import Settings

# Ajustar path conforme configuração do projeto
CHROMA_PATH = "data/fase1/chromadb"

client = chromadb.PersistentClient(
    path=CHROMA_PATH,
    settings=Settings(anonymized_telemetry=False)
)

EXPECTED_COLLECTIONS = {
    "conversas_anonimizadas": 100,
    "produtos_loteamento": 10,
    "objecoes_respostas": 15,
    "tabela_precos": 5,
    "faq_empreendimento": 10,
}

errors = []
print("--- VERIFICAÇÃO DE COLEÇÕES CHROMADB ---\n")

# 1. Verificar existência e contagem
existing = {col.name for col in client.list_collections()}
for col_name, min_docs in EXPECTED_COLLECTIONS.items():
    if col_name not in existing:
        errors.append(f"AUSENTE: coleção '{col_name}' não existe no ChromaDB")
        print(f"  [AUSENTE] {col_name}")
        continue
    
    col = client.get_collection(col_name)
    count = col.count()
    status = "OK" if count >= min_docs else "INSUFICIENTE"
    print(f"  [{status}] {col_name}: {count} documentos (mínimo: {min_docs})")
    
    if count < min_docs:
        errors.append(f"INSUFICIENTE: '{col_name}' tem {count} docs, mínimo é {min_docs}")

# 2. Teste de sanidade: busca semântica deve retornar algo relevante
print("\n--- TESTE DE SANIDADE (busca semântica) ---\n")

sanity_tests = [
    ("conversas_anonimizadas", "qual o preço do lote", ["preço", "lote", "valor", "parcela"]),
    ("objecoes_respostas", "está muito caro", ["caro", "preço", "investimento", "valor"]),
    ("produtos_loteamento", "tamanho do lote", ["m²", "metros", "área", "lote"]),
]

for col_name, query, expected_keywords in sanity_tests:
    if col_name not in existing:
        continue
    col = client.get_collection(col_name)
    results = col.query(query_texts=[query], n_results=3)
    docs = results["documents"][0] if results["documents"] else []
    
    if not docs:
        errors.append(f"BUSCA VAZIA: '{col_name}' não retornou resultados para '{query}'")
        print(f"  [VAZIO] {col_name} — query: '{query}'")
        continue
    
    # Verificar se algum resultado contém keywords esperadas
    combined = " ".join(docs).lower()
    found_keywords = [kw for kw in expected_keywords if kw.lower() in combined]
    
    if len(found_keywords) >= 1:
        print(f"  [OK] {col_name} — query: '{query}' → {len(docs)} resultados, keywords: {found_keywords}")
    else:
        errors.append(f"IRRELEVANTE: busca em '{col_name}' para '{query}' não retornou keywords esperadas {expected_keywords}")
        print(f"  [IRRELEVANTE] {col_name} — keywords esperadas não encontradas")
        print(f"    Trecho do primeiro resultado: {docs[0][:150]}...")

# Resultado final
print(f"\n--- RESULTADO FINAL ---")
if errors:
    print(f"FALHOU — {len(errors)} problema(s):")
    for e in errors:
        print(f"  ✗ {e}")
    exit(1)
else:
    print("PASSOU — ChromaDB populado corretamente e busca semântica funcionando")
```

**Rodar com:**
```bash
python scripts/check_chromadb.py
```

**Verificação de embedding dimensions:**
```python
# Verificar consistência dos embeddings (todos devem ter a mesma dimensão)
col = client.get_collection("conversas_anonimizadas")
sample = col.get(limit=5, include=["embeddings"])
dims = [len(e) for e in sample["embeddings"]]
print(f"Dimensões dos embeddings: {set(dims)}")
# Deve imprimir apenas um valor, ex: {1536} para text-embedding-3-small
```

**Ação corretiva se falhar:**
- Coleção ausente: re-rodar `scripts/populate_chromadb.py`
- Documentos insuficientes: verificar se todos os XMLs foram processados
- Busca irrelevante: verificar se o modelo de embedding usado na população é o mesmo configurado para busca

---

## CHECK 4 — Custo Total da Classificação com Claude Opus

### Critério de aceitação

- Custo total documentado e dentro do orçamento previsto (< $50 para até 500 conversas)
- Log de uso de tokens disponível e auditável
- Taxa de erro na classificação < 5%

### Comando de verificação

```python
# scripts/check_custo_classificacao.py
import json
from pathlib import Path

# O script de classificação deve ter gerado um log de uso
LOG_FILE = Path("data/fase1/logs/classificacao_tokens.jsonl")
BUDGET_USD = 50.0  # orçamento máximo para classificação

if not LOG_FILE.exists():
    print(f"ERRO: Arquivo de log não encontrado: {LOG_FILE}")
    print("O script de classificação deve gerar um log JSONL com uso de tokens por arquivo.")
    exit(1)

total_input_tokens = 0
total_output_tokens = 0
total_cache_write_tokens = 0
total_cache_read_tokens = 0
errors_count = 0
total_files = 0

with open(LOG_FILE) as f:
    for line in f:
        entry = json.loads(line.strip())
        total_files += 1
        
        if entry.get("status") == "error":
            errors_count += 1
            continue
        
        usage = entry.get("usage", {})
        total_input_tokens += usage.get("input_tokens", 0)
        total_output_tokens += usage.get("output_tokens", 0)
        total_cache_write_tokens += usage.get("cache_creation_input_tokens", 0)
        total_cache_read_tokens += usage.get("cache_read_input_tokens", 0)

# Preços Claude Opus 4 (verificar preços atuais em console.anthropic.com)
# Usando preços de referência: input $15/MTok, output $75/MTok, cache_write $18.75/MTok, cache_read $1.50/MTok
PRICE_INPUT = 15.0 / 1_000_000
PRICE_OUTPUT = 75.0 / 1_000_000
PRICE_CACHE_WRITE = 18.75 / 1_000_000
PRICE_CACHE_READ = 1.50 / 1_000_000

custo_input = total_input_tokens * PRICE_INPUT
custo_output = total_output_tokens * PRICE_OUTPUT
custo_cache_write = total_cache_write_tokens * PRICE_CACHE_WRITE
custo_cache_read = total_cache_read_tokens * PRICE_CACHE_READ
custo_total = custo_input + custo_output + custo_cache_write + custo_cache_read

error_rate = errors_count / total_files if total_files > 0 else 0

print("--- RELATÓRIO DE CUSTO DA CLASSIFICAÇÃO ---\n")
print(f"  Arquivos processados:      {total_files}")
print(f"  Erros de classificação:    {errors_count} ({error_rate:.1%})")
print(f"  Tokens input:              {total_input_tokens:,}")
print(f"  Tokens output:             {total_output_tokens:,}")
print(f"  Tokens cache write:        {total_cache_write_tokens:,}")
print(f"  Tokens cache read:         {total_cache_read_tokens:,}")
print(f"\n  Custo input:               ${custo_input:.4f}")
print(f"  Custo output:              ${custo_output:.4f}")
print(f"  Custo cache write:         ${custo_cache_write:.4f}")
print(f"  Custo cache read:          ${custo_cache_read:.4f}")
print(f"  CUSTO TOTAL:               ${custo_total:.4f}")
print(f"  Custo médio por arquivo:   ${custo_total/total_files:.4f}" if total_files else "")

errors = []
if custo_total > BUDGET_USD:
    errors.append(f"ORÇAMENTO EXCEDIDO: ${custo_total:.2f} > ${BUDGET_USD:.2f}")
if error_rate > 0.05:
    errors.append(f"TAXA DE ERROS ALTA: {error_rate:.1%} > 5%")

print(f"\n--- RESULTADO FINAL ---")
if errors:
    print(f"FALHOU:")
    for e in errors:
        print(f"  ✗ {e}")
    exit(1)
else:
    print(f"PASSOU — Custo dentro do orçamento, taxa de erro aceitável")
```

**Rodar com:**
```bash
python scripts/check_custo_classificacao.py
```

**Verificar também via API Anthropic (cross-check):**
```bash
# Acessar console.anthropic.com → Usage → filtrar pelo período de classificação
# Confirmar que os valores batem com o log local
```

**Ação corretiva se falhar:**
- Custo excedido: revisar prompt de classificação para reduzir tokens; considerar usar Sonnet em vez de Opus para reclassificações
- Taxa de erro alta: revisar arquivos com erro no log (`"status": "error"`), identificar padrão (timeout? JSON inválido?) e re-processar

---

## CHECK 5 — Tempo Total de Transcrição Whisper

### Critério de aceitação

- Todas as mensagens de áudio foram transcritas (zero arquivos pendentes)
- Tempo médio de transcrição documentado (referência: < 10s por minuto de áudio com Whisper large-v3)
- Taxa de erros de transcrição < 3%
- Transcrições salvas no formato correto (texto plano em UTF-8)

### Comando de verificação

```python
# scripts/check_transcricoes_whisper.py
import json
import os
from pathlib import Path

AUDIO_DIR = Path("data/fase1/audios_brutos")
TRANSCRICAO_DIR = Path("data/fase1/transcricoes")
LOG_FILE = Path("data/fase1/logs/whisper_transcricao.jsonl")

# Encontrar todos os arquivos de áudio esperados
audio_extensions = {".ogg", ".mp3", ".m4a", ".opus", ".wav"}
audio_files = [
    f for f in AUDIO_DIR.rglob("*")
    if f.suffix.lower() in audio_extensions
]

print(f"Arquivos de áudio encontrados: {len(audio_files)}")

missing_transcricoes = []
errors_transcricao = []

for audio_file in audio_files:
    # Espera-se arquivo .txt com mesmo nome base
    expected_txt = TRANSCRICAO_DIR / audio_file.relative_to(AUDIO_DIR).with_suffix(".txt")
    
    if not expected_txt.exists():
        missing_transcricoes.append(audio_file.name)
        continue
    
    # Verificar que o arquivo não está vazio
    content = expected_txt.read_text(encoding="utf-8", errors="replace").strip()
    if len(content) < 10:
        errors_transcricao.append(f"{audio_file.name}: transcrição vazia ou muito curta")

# Estatísticas de tempo (se log existe)
if LOG_FILE.exists():
    total_duracao_audio = 0.0
    total_tempo_transcricao = 0.0
    log_entries = 0
    
    with open(LOG_FILE) as f:
        for line in f:
            entry = json.loads(line.strip())
            if entry.get("status") == "success":
                total_duracao_audio += entry.get("duracao_audio_s", 0)
                total_tempo_transcricao += entry.get("tempo_transcricao_s", 0)
                log_entries += 1
    
    if log_entries > 0:
        rtf = total_tempo_transcricao / total_duracao_audio if total_duracao_audio > 0 else 0
        print(f"\n--- ESTATÍSTICAS DE TRANSCRIÇÃO ---")
        print(f"  Arquivos com log:              {log_entries}")
        print(f"  Duração total de áudio:        {total_duracao_audio/60:.1f} minutos")
        print(f"  Tempo total de transcrição:    {total_tempo_transcricao/60:.1f} minutos")
        print(f"  Real-Time Factor (RTF):        {rtf:.2f}x")
        print(f"  (RTF < 0.2 = bom; Whisper large-v3 típico: 0.05–0.15x em GPU)")
else:
    print("\n  [AVISO] Log de transcrição não encontrado — estatísticas de tempo indisponíveis")

# Calcular taxa de erro
total = len(audio_files)
erros = len(missing_transcricoes) + len(errors_transcricao)
error_rate = erros / total if total > 0 else 0

print(f"\n--- VERIFICAÇÃO DE COMPLETUDE ---")
print(f"  Total de áudios:           {total}")
print(f"  Transcrições ausentes:     {len(missing_transcricoes)}")
print(f"  Transcrições com problema: {len(errors_transcricao)}")
print(f"  Taxa de erro:              {error_rate:.1%}")

if missing_transcricoes:
    print(f"\n  Arquivos sem transcrição:")
    for f in missing_transcricoes[:10]:
        print(f"    - {f}")
    if len(missing_transcricoes) > 10:
        print(f"    ... e mais {len(missing_transcricoes)-10}")

errors = []
if missing_transcricoes:
    errors.append(f"{len(missing_transcricoes)} arquivo(s) de áudio sem transcrição correspondente")
if error_rate > 0.03:
    errors.append(f"Taxa de erro ({error_rate:.1%}) acima do limite de 3%")

print(f"\n--- RESULTADO FINAL ---")
if errors:
    print(f"FALHOU:")
    for e in errors:
        print(f"  ✗ {e}")
    exit(1)
else:
    print("PASSOU — Todas as transcrições presentes e dentro da taxa de erro aceitável")
```

**Rodar com:**
```bash
python scripts/check_transcricoes_whisper.py
```

**Verificação de qualidade manual (amostragem):**
```bash
# Selecionar 5 transcrições aleatórias e comparar com o áudio original
# Critério: pelo menos 90% do conteúdo reconhecível (palavras-chave presentes)
ls data/fase1/transcricoes/ | shuf | head -5 | while read f; do
    echo "=== $f ==="; cat "data/fase1/transcricoes/$f"; echo
done
```

**Verificar idioma detectado pelo Whisper:**
```python
# Os áudios devem ser transcritos como pt-BR
# Se detectado outro idioma, re-transcrever com --language pt
import json
from pathlib import Path

log = Path("data/fase1/logs/whisper_transcricao.jsonl")
idiomas = {}
with open(log) as f:
    for line in f:
        entry = json.loads(line.strip())
        lang = entry.get("language_detected", "unknown")
        idiomas[lang] = idiomas.get(lang, 0) + 1

print("Idiomas detectados:", idiomas)
# Esperado: {"pt": N} ou {"pt-BR": N}
# Se houver "en" ou outros em grande quantidade, revisar os áudios
```

**Ação corretiva se falhar:**
- Transcrições ausentes: re-rodar `scripts/transcrever_audios.py --missing-only`
- Erros de idioma: re-transcrever com parâmetro `--language pt`
- RTF muito alto (> 0.5): verificar se está usando GPU; considerar modelo `whisper-medium` se sem GPU

---

## CHECK 6 — Verificação Final Integrada

Execute este check apenas após todos os anteriores passarem.

```python
# scripts/check_final_fase1.py
"""
Verifica integração entre os artefatos: cada XML deve ter
seus chunks correspondentes no ChromaDB.
"""
import xml.etree.ElementTree as ET
import chromadb
from pathlib import Path

XML_DIR = Path("data/fase1/conversas_xml")
CHROMA_PATH = "data/fase1/chromadb"

client = chromadb.PersistentClient(path=CHROMA_PATH)
col = client.get_collection("conversas_anonimizadas")

xml_files = list(XML_DIR.glob("**/*.xml"))
orphan_xmls = []   # XMLs sem chunks no ChromaDB
orphan_chunks = [] # Chunks no ChromaDB sem XML correspondente

# IDs dos XMLs
xml_ids = set()
for xml_file in xml_files:
    tree = ET.parse(xml_file)
    root = tree.getroot()
    id_elem = root.find("id_conversa")
    if id_elem is not None:
        xml_ids.add(id_elem.text.strip())

# IDs dos documentos no ChromaDB (assumindo que metadados contêm id_conversa)
chroma_data = col.get(include=["metadatas"])
chroma_ids = {
    meta.get("id_conversa")
    for meta in chroma_data["metadatas"]
    if meta.get("id_conversa")
}

orphan_xmls = xml_ids - chroma_ids
orphan_chunks = chroma_ids - xml_ids

print(f"XMLs processados:         {len(xml_ids)}")
print(f"IDs únicos no ChromaDB:   {len(chroma_ids)}")
print(f"XMLs sem chunks (orphan): {len(orphan_xmls)}")
print(f"Chunks sem XML (orphan):  {len(orphan_chunks)}")

if orphan_xmls:
    print(f"\nXMLs não indexados no ChromaDB:")
    for id_ in sorted(orphan_xmls)[:10]:
        print(f"  - {id_}")

if orphan_xmls or orphan_chunks:
    print("\nFALHOU — Inconsistência entre XMLs e ChromaDB")
    print("Ação: re-rodar scripts/populate_chromadb.py para sincronizar")
    exit(1)
else:
    print("\nPASSOU — Todos os XMLs estão indexados no ChromaDB")
```

---

## Sumário de Comandos

```bash
# Rodar todos os checks em sequência
python scripts/check_xml_quality.py && \
python scripts/check_anonimizacao.py && \
python scripts/check_chromadb.py && \
python scripts/check_custo_classificacao.py && \
python scripts/check_transcricoes_whisper.py && \
python scripts/check_final_fase1.py

echo "=== FASE 1 VALIDADA COM SUCESSO ==="
```

Se qualquer check retornar código de saída não-zero, o pipeline para e exibe o motivo. Corrija o problema reportado e re-execute a partir do check que falhou.

---

## Critério de Go/No-Go para a Fase 2

| Check | Status necessário |
|-------|-------------------|
| 1. Qualidade XML | PASSOU |
| 2. Anonimização | PASSOU (zero tolerância) |
| 3. ChromaDB populado | PASSOU |
| 4. Custo classificação | PASSOU ou AVISO documentado |
| 5. Transcrições Whisper | PASSOU |
| 6. Integração final | PASSOU |

**Qualquer check com status FALHOU bloqueia o início da Fase 2.** O check de anonimização tem tolerância zero: um único dado pessoal real encontrado requer re-processamento completo dos arquivos afetados.
