---
type: meeting-prep
status: stable
date: 2026-11-30
updated: 2026-12-10
attendees: [Matheus Oliveira da Silva, Gabrielle Ferreira]
aliases: [fechamento de novembro]
tags: [combinados, fechamento, pdi, agent-flow, liveauth, opta]
---

# Fechamento de combinados — Matheus · 28/10 a 30/11/2026

Preparado com a skill `combinados-do-mes`, modo `preparar`, a pedido de [[Gabrielle Ferreira]] (DM, 2026-11-30, 08:34). Combinados de origem: a prévia de [[2026-10-27 Fechamento de combinados - outubro (prep)]] na versão enviada na DM em 27/10, com 6 itens (inclui "v2 do MCP de skill", ausente daquela página). Validada pela Gabi segundo msilva (30/11), sem registro escrito. Entregue em `C:\Users\msilva\Documents\Fechamento de combinados de novembro - Matheus.md`; enviado por msilva no corpo da DM em 30/11, 14:54. Sem resposta da Gabi até 16:26. Prévia de dezembro: [[2026-11-30 Combinados de dezembro (prep)]].

## Resumo

6 combinados: 2 entregues · 2 com atraso · 2 parciais. v1 do [[Agent Flow]] completa (9 responsabilidades). Pendência de outubro, fora dos combinados de novembro: [[Airtable Proxy]] em produção com o LiveScript (PRO-1379, 05/11).

## Entregue × combinado

| # | Combinado | Prazo | Entregue | Status | Evidência |
|---|---|---|---|---|---|
| 1 | Escopo da PRO-910 validado com a Gabi | 05/11 | 30/10 · 04/11 | Entregue | Comentário de 30/10; implementação no PR #231 |
| 2 | v1, primeira metade: memória (PRO-1350), 2.1 (PRO-914), 2.2 (PRO-913) | 06/11 | 11/11 | Com atraso | 2.2 por último |
| 3 | v1, segunda metade: 2.3, 2.4, 2.9, 3.1, 3.2, 3.3 (PRO-915 a 920) | 13/11 | 19/11 | Com atraso | — |
| 4 | [[LiveAuth]]: PRO-1205 a 1208 + decisão sobre a POC | 25/11 | 23/11 | Parcial | Decisão não pedida |
| 5 | v2 do MCP de skill | 30/11 | 19/11 | Entregue | Reunião "Agente de Skills" (19/11, Granola); PRO-1616, PRO-1351 |
| 6 | Degrau: renegociar no dia | 30/11 | — | Parcial | Nenhuma mensagem no formato; msilva diz que renegociou, sem prova |

## Fora dos combinados

- **LiveAgents:** ~20 issues + 72 PRs sem issue (de 291 mergeados em `livemode-fluxo-agentico`, 28/10 a 30/11). Reorganização (PRO-1390, 1480; 06 a 10/11), Cloud Run (PRO-1617), conversa pelo Slack (25 a 27/11), auditoria do CODING_STANDARDS e calibração pelo Langfuse (27/11). Impacto: atrasou a 2.2.
- **Homologação A10/A14:** ~12 ajustes, incluindo outros times (pedido da Gabi em 17/11, PRO-1573 a 1577).
- **[[Opta]]:** PRO-1423 (06/11) e PRO-1496 (18/11), pedidos da Gabi.
- **Proxy:** PRO-1197, 996, 88 (03/11). **LiveAuth:** PRO-1599, 1629 a 1633. **Skills:** PRO-1252, 1267, 1616.

## Atrasos e causas (validadas por msilva, 30/11)

- **2:** prioridade mudou por decisão própria (reorganização). Comunicado à Gabi só de forma geral: "alguns trabalhos no fluxo eu percebia a necessidade ao decorrer do desenvolvimento".
- **3:** estimativa errada; risco apontado em 27/10, primeiro aviso em 17/11.
- **4:** "já sabia que as discussões iam ficar para segundo plano"; não avisou. A decisão vai ao CTO.
- **6:** dois pontos cegos: demanda da Gabi tratada como já negociada; trabalho puxado por ele não visto como demanda. Emissão de chave da Opta não conta ("gerar chave não precisa de negociação").

## Padrão e degrau

- **Ajuda:** escopo escrito, entrega no prazo ou antes.
- **Atrapalha:** (1) trabalho próprio entra na frente sem renegociar (repete outubro); (2) risco percebido sem aviso ou com aviso tardio; (3) conversa e decisão escorregam, código sai.
- **[[PDI Matheus 2026]]:** F1.2 igual a outubro; F1.1: "comuniquei depois de fazer a comparação"; F2.3 no LiveAuth. Fora do PDI: dimensionar combinados e data de recuo.
- **Degrau de dezembro:** renegociar no dia, incluindo o trabalho próprio; risco vira mensagem antes do prazo. O combinado 7 foi reescrito no fechamento (7 é a numeração da DM de 11:02; na tabela de [[2026-11-30 Combinados de dezembro (prep)]] o degrau é o 6 — esclarecido no lint de 2026-12-10, conferido na DM). A mensagem da prévia (11:02) mantém o texto antigo; a do fechamento (14:54) avisa que "o combinado 7 da prévia passa a valer assim".

## Fora do Linear

- Diagnóstico do Claude antigo voltando no computador do Djeckson (rotina da TI; 28/10).
- 4 chaves da API da Opta à mão (06, 10, 13, 17/11): rotina, e argumento para o painel da Opta.
- Token da conta tech (09/11); avisos no #projetos (Livestry em 23/11, LiveAgents no Slack em 27/11); doc da reunião Livestry/vitrine/skills para a Camila (30/11).

## Para a 1:1

- Data de recuo entra no próximo checkpoint do PDI?
- Divisão do Nível 1 entre msilva e [[Yasmin Macedo]].
