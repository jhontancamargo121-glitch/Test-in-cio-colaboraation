# Prompt 00 — Introdução e Checklist de Início

**⏱️ Tempo estimado**: 30 minutos
**📋 Pré-requisitos**: Nenhum
**🎯 Output esperado**: Ambiente local configurado, repositório criado, .env preenchido

---

## O que este projeto é

Atendente IA que replica o jeito real de vender de um vendedor humano via WhatsApp.
Missão única: **agendar visita ao plantão** e entregar lead quente para o corretor.

Não é um chatbot de FAQ. É um agente que aprendeu a vender lendo as conversas reais do vendedor.

---

## Checklist de início obrigatório

Antes de qualquer prompt técnico, confirme:

- [ ] Python 3.11+ instalado (`python --version`)
- [ ] pip atualizado (`python -m pip install --upgrade pip`)
- [ ] Git instalado e configurado
- [ ] Conta Anthropic com API key
- [ ] Chave API anotada em local seguro (NUNCA no código)
- [ ] ffmpeg instalado (`winget install ffmpeg` ou ffmpeg.org)
- [ ] Docker Desktop instalado (PostgreSQL local + Evolution API)
- [ ] Repositório git criado

---

## Estrutura de pastas do código Python

```
atendente_ia/
├── .env                     # variáveis de ambiente — NUNCA commitar
├── .env.example             # template sem valores — commitar
├── docker-compose.yml       # PostgreSQL + Evolution API + app
├── requirements.txt
├── alembic.ini
├── alembic/versions/
├── app/
│   ├── main.py              # FastAPI app
│   ├── config.py            # pydantic-settings
│   ├── database.py          # SQLAlchemy engine
│   ├── models/              # ORM: client, conversation, message, visit
│   ├── routers/
│   │   ├── webhook.py       # recebe mensagens WhatsApp
│   │   └── dashboard.py     # interface do corretor
│   ├── services/
│   │   ├── classifier.py    # detector de intenção
│   │   ├── retriever.py     # RAG ChromaDB
│   │   ├── prompt_builder.py
│   │   ├── claude_client.py # prompt caching incluso
│   │   ├── memory.py        # rolling summary
│   │   ├── scheduler.py     # follow-ups APScheduler
│   │   └── whatsapp.py      # Evolution API client
│   └── xml_library/         # XMLs gerados pela Fase 1
├── fase1/                   # scripts offline de aprendizado
│   ├── transcribe.py        # faster-whisper
│   ├── reconstruct.py
│   ├── anonymize.py
│   ├── classify.py          # Claude Opus
│   └── build_vectordb.py    # ChromaDB
└── tests/
```

---

## Template do .env

```env
ANTHROPIC_API_KEY=sk-ant-...
DATABASE_URL=postgresql+asyncpg://atendente:senha@localhost:5432/atendente_db
EVOLUTION_API_URL=http://localhost:8080
EVOLUTION_API_KEY=sua-chave-aqui
EVOLUTION_INSTANCE=atendente-loteamento
SECRET_KEY=gere-uma-chave-de-32-chars
DEBUG=true
NOME_LOTEAMENTO=Nome do Empreendimento
NOME_VENDEDOR=Nome do Vendedor
```

---

## Critérios de aceitação

- [ ] `python --version` retorna 3.11+
- [ ] `ffmpeg -version` sem erro
- [ ] `docker --version` sem erro
- [ ] `.env` criado com API key preenchida
- [ ] Repositório git com primeiro commit
