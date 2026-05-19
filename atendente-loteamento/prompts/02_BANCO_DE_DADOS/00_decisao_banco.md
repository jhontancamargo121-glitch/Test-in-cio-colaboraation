# ADR-001: Decisão de Banco de Dados — PostgreSQL em Produção, SQLite em Desenvolvimento

**Status:** Aceito  
**Data:** 2026-05-19  
**Deciders:** Equipe de Engenharia  
**Contexto do projeto:** Atendente IA para vendas de loteamento via WhatsApp

---

## Contexto e Problema

O sistema recebe mensagens via webhooks assíncronos da Evolution API. Cada mensagem dispara uma pipeline que envolve leitura e escrita no banco de dados: carregar histórico do cliente, persistir resposta gerada, atualizar rolling summary, registrar métricas. Em ambiente de desenvolvimento, conveniência e velocidade de setup são prioritárias. Em produção, concorrência e integridade são não-negociáveis.

A escolha do banco de dados afeta diretamente a arquitetura do ORM, os drivers assíncronos, as migrations e o comportamento sob carga.

---

## Decisão

**Usar PostgreSQL (via asyncpg) em produção e SQLite (via aiosqlite) em desenvolvimento local.**

A alternância é controlada exclusivamente pela variável de ambiente `DATABASE_URL` no arquivo `.env`.

---

## Problema Técnico: Single-Writer Lock do SQLite

SQLite usa um modelo de concorrência baseado em file-level locking com um único writer por vez (WAL mode melhora leituras concorrentes, mas escritas ainda são serializadas). O problema manifesta-se da seguinte forma no contexto deste sistema:

### Cenário de falha com SQLite em produção

```
Webhook 1 (msg cliente A) → abre transação → BEGIN WRITE
Webhook 2 (msg cliente B) → tenta abrir transação → SQLITE_BUSY → aguarda
Webhook 3 (msg cliente A) → rolling summary update → SQLITE_BUSY → timeout
Webhook 4 (msg cliente C) → idem → SQLite lança OperationalError: database is locked
```

Com FastAPI + asyncio, múltiplos webhooks chegam simultaneamente. O `aiosqlite` executa SQLite em uma thread separada via `run_in_executor`, mas o lock ainda é do processo. Com 10+ mensagens simultâneas (pico de campanha), a taxa de erros `database is locked` pode ultrapassar 30%.

### Por que PostgreSQL resolve

PostgreSQL implementa MVCC (Multi-Version Concurrency Control): leitores nunca bloqueiam escritores e vice-versa. Cada transação vê um snapshot consistente. Sob carga de 100 webhooks simultâneos, o comportamento é determinístico e sem bloqueios de file-level.

---

## Configuração SQLAlchemy com Drivers Assíncronos

### Dependências

```toml
# pyproject.toml
[tool.poetry.dependencies]
sqlalchemy = {version = "^2.0", extras = ["asyncio"]}
asyncpg = "^0.29"        # driver PostgreSQL assíncrono
aiosqlite = "^0.20"      # driver SQLite assíncrono
alembic = "^1.13"        # migrations (funciona com ambos)
```

### Engine Factory — alternância automática via DATABASE_URL

```python
# app/database/engine.py
from __future__ import annotations

import os
from functools import lru_cache

from sqlalchemy.ext.asyncio import AsyncEngine, AsyncSession, create_async_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import NullPool, AsyncAdaptedQueuePool

DATABASE_URL: str = os.environ["DATABASE_URL"]
# Exemplos de valor:
#   Produção:    postgresql+asyncpg://user:pass@host:5432/loteamento
#   Dev:         sqlite+aiosqlite:///./dev.db


def _build_engine_kwargs(url: str) -> dict:
    """
    Retorna kwargs de pool e configuração adequados ao driver.
    SQLite não suporta pool de conexões real; usa NullPool.
    PostgreSQL usa AsyncAdaptedQueuePool com tamanho controlado.
    """
    if url.startswith("sqlite"):
        return {
            "poolclass": NullPool,
            # SQLite em WAL mode: permite leituras concorrentes
            "connect_args": {"check_same_thread": False},
        }
    else:
        return {
            "poolclass": AsyncAdaptedQueuePool,
            "pool_size": 10,
            "max_overflow": 20,
            "pool_timeout": 30,
            "pool_recycle": 1800,   # recicla conexões a cada 30 min
            "pool_pre_ping": True,  # valida conexão antes de usar
        }


@lru_cache(maxsize=1)
def get_engine() -> AsyncEngine:
    kwargs = _build_engine_kwargs(DATABASE_URL)
    engine = create_async_engine(
        DATABASE_URL,
        echo=os.getenv("SQL_ECHO", "false").lower() == "true",
        **kwargs,
    )
    return engine


AsyncSessionLocal: sessionmaker = sessionmaker(
    bind=get_engine(),
    class_=AsyncSession,
    expire_on_commit=False,
    autocommit=False,
    autoflush=False,
)


async def get_db_session() -> AsyncSession:
    """Dependency para FastAPI — injeta sessão e garante fechamento."""
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()
```

### Habilitando WAL mode no SQLite (dev)

```python
# app/database/sqlite_setup.py
from sqlalchemy import event
from sqlalchemy.ext.asyncio import AsyncEngine


def enable_wal_mode(engine: AsyncEngine) -> None:
    """
    Ativa WAL (Write-Ahead Logging) no SQLite para melhorar
    concorrência de leituras em dev. Sem efeito em PostgreSQL.
    """
    if not engine.url.drivername.startswith("sqlite"):
        return

    @event.listens_for(engine.sync_engine, "connect")
    def set_wal(dbapi_conn, connection_record):
        cursor = dbapi_conn.cursor()
        cursor.execute("PRAGMA journal_mode=WAL")
        cursor.execute("PRAGMA synchronous=NORMAL")
        cursor.execute("PRAGMA foreign_keys=ON")
        cursor.close()
```

### Lifespan FastAPI — inicialização correta

```python
# app/main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI
from app.database.engine import get_engine
from app.database.sqlite_setup import enable_wal_mode
from app.database.models import Base


@asynccontextmanager
async def lifespan(app: FastAPI):
    engine = get_engine()
    enable_wal_mode(engine)
    # Em dev com SQLite, cria tabelas automaticamente
    # Em produção, Alembic gerencia as migrations
    if engine.url.drivername.startswith("sqlite"):
        async with engine.begin() as conn:
            await conn.run_sync(Base.metadata.create_all)
    yield
    await engine.dispose()


app = FastAPI(lifespan=lifespan)
```

---

## Configuração via .env

### Estrutura do arquivo .env

```dotenv
# .env.example — commitar este arquivo (sem valores reais)

# ============================================================
# BANCO DE DADOS
# ============================================================

# Desenvolvimento local (SQLite)
# DATABASE_URL=sqlite+aiosqlite:///./dev.db

# Produção (PostgreSQL via asyncpg)
# DATABASE_URL=postgresql+asyncpg://loteamento_user:SENHA_FORTE@localhost:5432/loteamento_prod

# Staging (PostgreSQL local via Docker)
# DATABASE_URL=postgresql+asyncpg://loteamento_user:dev_pass@localhost:5433/loteamento_staging

# Modo verboso de SQL (útil em dev)
SQL_ECHO=false
```

### .gitignore obrigatório

```gitignore
.env
*.db
*.sqlite3
dev.db
```

### Carregamento com python-dotenv

```python
# app/config.py
from pydantic_settings import BaseSettings
from pydantic import Field


class Settings(BaseSettings):
    database_url: str = Field(..., env="DATABASE_URL")
    sql_echo: bool = Field(False, env="SQL_ECHO")

    # Outras configurações do sistema
    anthropic_api_key: str = Field(..., env="ANTHROPIC_API_KEY")
    evolution_api_url: str = Field(..., env="EVOLUTION_API_URL")
    evolution_api_key: str = Field(..., env="EVOLUTION_API_KEY")

    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"
        case_sensitive = False


settings = Settings()
```

---

## Migrations com Alembic

Alembic funciona com ambos os drivers, mas requer configuração de `render_as_batch` para SQLite (que não suporta `ALTER TABLE` nativo).

### alembic/env.py — configuração dual-driver

```python
# alembic/env.py
import asyncio
import os
from logging.config import fileConfig

from alembic import context
from sqlalchemy.ext.asyncio import create_async_engine

from app.database.models import Base

config = context.config
fileConfig(config.config_file_name)

target_metadata = Base.metadata

DATABASE_URL = os.environ["DATABASE_URL"]


def run_migrations_offline():
    context.configure(
        url=DATABASE_URL,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        render_as_batch=DATABASE_URL.startswith("sqlite"),
    )
    with context.begin_transaction():
        context.run_migrations()


async def run_migrations_online():
    engine = create_async_engine(DATABASE_URL)
    async with engine.connect() as conn:
        await conn.run_sync(
            lambda sync_conn: context.configure(
                connection=sync_conn,
                target_metadata=target_metadata,
                render_as_batch=DATABASE_URL.startswith("sqlite"),
            )
        )
        async with conn.begin():
            await conn.run_sync(lambda _: context.run_migrations())
    await engine.dispose()


if context.is_offline_mode():
    run_migrations_offline()
else:
    asyncio.run(run_migrations_online())
```

### Comandos de migration

```bash
# Criar nova migration após alterar models.py
DATABASE_URL=sqlite+aiosqlite:///./dev.db alembic revision --autogenerate -m "add_cliente_table"

# Aplicar migrations em dev
DATABASE_URL=sqlite+aiosqlite:///./dev.db alembic upgrade head

# Aplicar migrations em produção
DATABASE_URL=postgresql+asyncpg://... alembic upgrade head

# Verificar estado atual
alembic current

# Ver histórico
alembic history --verbose
```

---

## Consequências

### Positivas
- Ambiente dev sem dependência de Docker ou serviço externo (SQLite é um arquivo)
- Produção com MVCC real e suporte a conexões concorrentes
- Alternância por variável de ambiente — sem mudança de código
- `render_as_batch` do Alembic torna as migrations compatíveis com SQLite

### Negativas
- Comportamento de tipos difere entre bancos: `JSONB` do PostgreSQL vs `JSON` do SQLite (mapeado como texto). Testar com ambos antes de fazer migration.
- `ARRAY` do PostgreSQL não existe no SQLite — evitar em models compartilhados; usar `JSONB` como alternativa portável.
- `RETURNING` clause funciona em PostgreSQL; em SQLite apenas a partir da versão 3.35. Verificar versão do SQLite em CI.

### Riscos monitorados
- Discrepância de comportamento entre dev (SQLite) e produção (PostgreSQL) para queries complexas. Mitigação: rodar suite de testes também com PostgreSQL via Docker em CI.

---

## Alternativas Consideradas

| Opção | Razão para rejeição |
|---|---|
| SQLite em produção | Single-writer lock incompatível com webhooks assíncronos simultâneos |
| MySQL/MariaDB | Ausência de JSONB nativo; ecossistema Python menos maduro para async |
| MongoDB | Schema flexível não compensa a perda de JOINs para relatórios de vendas |
| PostgreSQL em dev (via Docker) | Aumenta barreira de setup para novos devs; SQLite é suficiente para dev unitário |

---

## Referências

- [SQLite WAL Mode](https://www.sqlite.org/wal.html)
- [SQLAlchemy Async Engine](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)
- [asyncpg documentation](https://magicstack.github.io/asyncpg/current/)
- [aiosqlite documentation](https://aiosqlite.omnilib.dev/)
- [Alembic batch operations](https://alembic.sqlalchemy.org/en/latest/batch.html)
