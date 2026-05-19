# 📖 Glossário — Atendente IA Loteamento

| Termo | Significado no projeto |
|-------|----------------------|
| **Alma do agente** | A biblioteca XML de exemplos extraídos das conversas reais do vendedor. É o que diferencia este agente de um chatbot genérico. |
| **Fase 1** | Aprendizado offline. Processa conversas brutas e gera a biblioteca XML + base vetorial. Roda uma vez (ou periodicamente). |
| **Fase 2** | Operação online. Pipeline que roda a cada mensagem recebida de um lead. |
| **Corpus** | Conjunto de conversas selecionadas pelo vendedor para alimentar a Fase 1. |
| **Categoria** | Uma das 11 situações de venda mapeadas (abertura, objeção preço, agendamento etc.). Cada categoria gera um arquivo XML. |
| **XML library** | Conjunto dos 11 arquivos XML gerados pela Fase 1. É o conhecimento comportamental do agente. |
| **Base vetorial** | Banco de embeddings (ChromaDB) que permite buscar exemplos por similaridade semântica, não só por categoria. |
| **Rolling summary** | Resumo gerado pelo Claude a cada 10 mensagens, capturando perfil e estado do lead para economizar tokens. |
| **Handoff** | Momento em que o agente encerra o atendimento e entrega o lead (com briefing) para o corretor humano. |
| **Briefing do corretor** | Documento gerado automaticamente no momento do agendamento: perfil do lead, objeções levantadas, interesse, tom. |
| **Follow-up** | Mensagem automática enviada a lead que sumiu (3º, 5º, 7º dia sem resposta). |
| **Prompt caching** | Técnica da API Anthropic que armazena tokens repetidos entre chamadas, reduzindo custo em ~90% no contexto fixo. |
| **faster-whisper** | Biblioteca de transcrição de áudio, 4x mais rápida que openai-whisper, usada na Fase 1. |
| **Evolution API** | Software open source que conecta o servidor ao WhatsApp via webhook. Roda em Docker. |
| **Produto de origem** | Tag nos exemplos XML indicando de qual produto (loteamento, curso, plano etc.) o trecho foi extraído. |
| **Corretor** | Vendedor humano que recebe o lead após o agendamento confirmado. |
| **Plantão** | Local físico de vendas do loteamento onde a visita acontece. |
| **Lead frio** | Lead que parou de responder antes de agendar a visita. |
| **Lead quente** | Lead com visita agendada, entregue ao corretor com briefing. |
| **ADR** | Architecture Decision Record. Registro de uma decisão técnica importante com contexto e justificativa. |
| **RAG** | Retrieval-Augmented Generation. Técnica de buscar exemplos relevantes (da base vetorial) e incluir no prompt. |
