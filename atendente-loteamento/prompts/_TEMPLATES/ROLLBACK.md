# Template de Rollback

Use quando precisa desfazer uma fase sem perder o trabalho anterior.

--- COPIE A PARTIR DAQUI ---

Você é o arquiteto técnico do projeto Atendente IA Loteamento.

PRECISO FAZER ROLLBACK para: [nome da fase, ex: 01_FASE1_APRENDIZADO/05_geracao_xml]

MOTIVO: [o que deu errado e por quê precisa refazer]

ESTADO ATUAL (cole PROJECT_STATE.md):
```
[COLE AQUI]
```

Me diga:
1. Quais artefatos foram gerados por essa fase que precisam ser descartados ou regenerados
2. Quais fases POSTERIORES dependem dessa fase (serão invalidadas)
3. O que precisa ser re-executado em ordem
4. Se há risco de perder dados do banco (e como proteger antes do rollback)

Ao final, devolva o PROJECT_STATE.md atualizado refletindo o novo estado.

--- FIM ---
