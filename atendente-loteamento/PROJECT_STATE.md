# 📊 Estado do Projeto — Atendente IA Loteamento

**Última atualização**: 2026-05-19
**Fase atual**: 00_SETUP
**Progresso geral**: 0 / 34 prompts concluídos

---

## ✅ Decisões já tomadas

### Setup
- [x] Arquitetura definida: 2 fases (Offline + Online)
- [x] Stack travada: Python 3.11 + FastAPI + PostgreSQL + ChromaDB + Claude API
- [x] IA: Claude claude-sonnet-4-6 (produção) + claude-opus-4-7 (classificação Fase 1)
- [x] Transcrição: faster-whisper modelo medium (local, gratuito)
- [x] Compliance: LGPD — anonimização antes de qualquer análise
- [x] Escopo do agente: agendar visita (NÃO fechar venda)
- [x] WhatsApp: Evolution API (open source, Docker, gratuito)
- [x] Banco: PostgreSQL (produção) + SQLite (dev local)
- [x] Prompt caching: habilitado para XML library + persona (redução ~90% custo)

### Fase 1 — Aprendizado
- [ ] Conversas selecionadas pelo vendedor
- [ ] Número de conversas confirmado
- [ ] faster-whisper instalado no Windows
- [ ] Script de transcrição rodado
- [ ] Conversas reconstruídas e anonimizadas
- [ ] Classificação por categoria executada
- [ ] Biblioteca XML gerada (11 categorias)
- [ ] Base vetorial ChromaDB populada

### Fase 2 — Operação
- [ ] Schema PostgreSQL aplicado
- [ ] FastAPI servidor rodando
- [ ] Pipeline detector → RAG → Claude → resposta testado
- [ ] Sistema de follow-up agendado ativo
- [ ] Briefing do corretor gerado automaticamente
- [ ] Evolution API webhook conectado

---

## 🤔 Decisões Pendentes

- [ ] Número de conversas selecionadas (define robustez do corpus)
- [ ] Provedor de hospedagem (VPS Hostinger vs Railway vs Render)
- [ ] Dashboard do corretor: interface web ou só WhatsApp?
- [ ] Quantidade de leads simultâneos esperados (define necessidade de queue Celery)

---

## 🚨 Riscos e Bloqueios

| Risco | Impacto | Status |
|-------|---------|--------|
| WhatsApp bloquear número | Alto | Monitorar — usar número dedicado, nunca spam |
| Custo API explodir sem cache | Alto | **Cache habilitado por padrão** |
| Corpus pobre (< 20 conversas) | Alto | Vendedor precisa selecionar mínimo 30 |
| Alucinação sobre produto | Médio | Prompt com instrução explícita de "não chutar" |
| Rotatividade de produto (nova fase/preço) | Médio | Processo de atualização documentado |

---

## 💰 Estimativa de Custos Mensais

| Item | Custo | Provedor |
|------|-------|----------|
| Claude API (Sonnet, com cache) | ~R$ 50–150 | Anthropic |
| PostgreSQL + VPS | ~R$ 80–150 | Hostinger / Railway |
| Evolution API | R$ 0 | Open source (auto-hospedado) |
| ffmpeg + faster-whisper | R$ 0 | Open source local |
| Domínio + SSL | ~R$ 40/ano | Registrobr |
| **Total estimado** | **~R$ 150–350/mês** | |

> Fase 1 (classificação): custo único estimado R$ 30–80 dependendo do volume de conversas, usando claude-opus-4-7.

---

## 📁 Mapa de Arquivos

| Arquivo | Formato | Status |
|---------|---------|--------|
| SETUP_WIZARD.html | HTML | ✅ |
| PROJECT_STATE.md | MD | ✅ |
| DECISIONS.md | MD | ✅ |
| GLOSSARY.md | MD | ✅ |
| 00_SETUP/01_arquitetura_geral.html | HTML | ✅ |
| 00_SETUP/02_stack_tecnologico.html | HTML | ✅ |
| 00_SETUP/03_compliance_lgpd.html | HTML | ✅ |
| 01_FASE1/02_transcricao_whisper.html | HTML | ✅ |
| 01_FASE1/03_reconstrucao_anonimizacao.html | HTML | ✅ |
| 01_FASE1/04_classificacao_claude.html | HTML | ✅ |
| 01_FASE1/05_geracao_xml.html | HTML | ✅ |
| 01_FASE1/06_base_vetorial.html | HTML | ✅ |
| 02_BANCO_DE_DADOS/01_schema_completo.html | HTML | ✅ |
| 02_BANCO_DE_DADOS/02_memoria_cliente.html | HTML | ✅ |
| 03_FASE2/01_detector_intencao.html | HTML | ✅ |
| 03_FASE2/03_montagem_prompt_cache.html | HTML | ✅ |
| 03_FASE2/04_fastapi_servidor.html | HTML | ✅ |
| 03_FASE2/05_followup_agendado.html | HTML | ✅ |
| 04_WHATSAPP/00_comparacao_provedores.html | HTML | ✅ |
| 04_WHATSAPP/01_evolution_api_setup.html | HTML | ✅ |
