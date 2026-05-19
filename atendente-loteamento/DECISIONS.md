# 📋 Architecture Decision Records — Atendente IA Loteamento

---

## ADR-001 — PostgreSQL em produção (não SQLite)

**Data**: 2026-05-19
**Status**: Decidido

**Contexto**: O documento original sugeria SQLite. SQLite é single-writer: em qualquer momento de escrita simultânea (dois leads respondendo ao mesmo tempo), a segunda escrita bloqueia ou falha. Com leads vindos de WhatsApp (webhook assíncrono), isso acontece com frequência.

**Decisão**: PostgreSQL para produção. SQLite aceito apenas em ambiente de desenvolvimento local (sem tráfego real).

**Consequências**: Necessidade de PostgreSQL na VPS (ou Railway/Render que já oferecem). Custo adicional de ~R$20–50/mês vs zero do SQLite. Vale: o sistema não pode perder histórico de cliente.

---

## ADR-002 — faster-whisper no lugar de openai-whisper

**Data**: 2026-05-19
**Status**: Decidido

**Contexto**: O documento original recomendava `openai-whisper`. Existe o `faster-whisper` (Systran), que usa CTranslate2 como backend: 4x mais rápido em CPU, consome menos memória, mesma qualidade de transcrição, mesma interface de uso.

**Decisão**: `faster-whisper` modelo `medium` para Fase 1. Não requer GPU.

**Consequências**: Instalação ligeiramente diferente (`pip install faster-whisper`). API Python minimamente diferente mas documentada no prompt de instalação.

---

## ADR-003 — Prompt caching obrigatório (Anthropic Beta)

**Data**: 2026-05-19
**Status**: Decidido

**Contexto**: A biblioteca XML (11 categorias, ~50 exemplos) e a persona do vendedor são estáticos dentro de uma sessão. Enviar esse contexto em cada chamada à API sem cache significa pagar pelo mesmo input repetidamente. Com 100 conversas/dia × 10 mensagens = 1000 chamadas. Se o contexto fixo são 3000 tokens, isso é 3M tokens extras por dia sendo cobrados.

**Decisão**: Usar `cache_control: {"type": "ephemeral"}` nos blocos de sistema (persona + XML library). Cache dura 5 minutos por padrão. Redução esperada de 85–95% no custo de input.

**Consequências**: Requer uso da API Anthropic com suporte a prompt caching (disponível no `claude-sonnet-4-6`). Implementação adicional de ~30 linhas. ROI imediato.

---

## ADR-004 — Evolution API para WhatsApp

**Data**: 2026-05-19
**Status**: Decidido

**Contexto**: O documento original deixou a integração WhatsApp "a definir". Opções avaliadas:
- WhatsApp Business API oficial (Meta): processo de aprovação longo, custo por mensagem após 1000/mês, complexidade alta
- Z-API: paga (~R$150/mês), simples mas proprietária
- Twilio: cara para Brasil (~R$0,05/msg)
- Evolution API: open source, Docker, sem custo de licença, amplamente usada no Brasil, webhook simples

**Decisão**: Evolution API v2.

**Consequências**: Precisa de Docker na VPS. Risco de bloqueio do WhatsApp (usar número dedicado, nunca disparos em massa, seguir limites de velocidade).

---

## ADR-005 — claude-sonnet-4-6 para produção, claude-opus-4-7 para Fase 1

**Data**: 2026-05-19
**Status**: Decidido

**Contexto**: Fase 1 (classificação de conversas) é um trabalho analítico profundo, feito uma vez. Fase 2 (produção) é tempo-real, custo importa, contexto é mais estruturado.

**Decisão**: Opus 4.7 na Fase 1 (melhor raciocínio, roda uma vez, custo não é problema). Sonnet 4.6 na Fase 2 (velocidade, custo, qualidade suficiente com bom prompt).

---

## ADR-006 — Memória com rolling summary (não histórico infinito)

**Data**: 2026-05-19
**Status**: Decidido

**Contexto**: Lote tem ciclo longo. Um lead pode contatar o atendente por meses. Enviar 200 mensagens de histórico na API seria inviável em custo e latência.

**Decisão**: Estratégia de memória em 3 camadas:
1. **Sumário do cliente** (gerado pelo Claude após cada 10 mensagens): perfil, objeções, interesses, estado emocional
2. **Últimas 8 mensagens brutas**: contexto imediato da conversa
3. **Dados estruturados do banco**: agendamentos, status, follow-ups pendentes

O prompt monta: sumário + últimas 8 msgs + dado estruturado. Histórico completo fica salvo no banco mas não vai para a API.

---

## ADR-007 — Agente NÃO fecha venda, APENAS agenda visita

**Data**: 2026-05-19
**Status**: Decidido (herdado do planejamento original)

**Contexto**: Lote fecha presencialmente. Forçar fechamento em chat é contra a natureza do produto e do ciclo de venda.

**Decisão**: Missão única e mensurável: visita agendada + briefing para corretor.

---

## ADR-008 — Anonimização ANTES de qualquer chamada à API

**Data**: 2026-05-19
**Status**: Decidido

**Contexto**: LGPD. Dados pessoais de clientes (nomes, CPFs, telefones) presentes nas conversas do WhatsApp não podem ser enviados para APIs de terceiros sem base legal explícita e consentimento.

**Decisão**: Script de anonimização roda localmente, antes de qualquer envio ao Claude. O que vai para a API são apenas trechos com tokens anonimizados.
