---
type: meeting-prep
status: stable
date: 2026-12-15
updated: 2026-12-16
attendees: [Matheus Oliveira da Silva, Gabrielle Ferreira]
aliases: [prep do PDI de 15/12, checkpoint do PDI de dezembro]
tags: [pdi, checkpoint, combinados]
---

# PDI Matheus · Gabi — 2026-12-15 (prep do checkpoint)

Evento "PDI | Matheus <> Gabi", 16:00–16:45, sala RJ-5 Vôlei. Preparado com a skill `pdi-da-area`, modo `checkpoint`, sobre o [[PDI Matheus 2026]] v2 (validado em 13/10; meta de 60 dias venceu por volta de 12/12). Fontes: wiki, Linear, DM com a Gabi, #projetos, Granola e o painel no claude.ai.

**Estado do painel em 15/12:** registro vazio (nem a criação de 07/10 nem a validação de 13/10), todos os status em "a iniciar", stepper parado na validação. Os checkpoints quinzenais de 27/10, 10/11 e 24/11 não têm registro em lugar nenhum.

**Atualizado em 15/12, depois do prep:** com o ok de msilva, o painel ganhou cinco entradas de registro retroativas (v1 de 07/10, v2 de 13/10, fechamentos de 27/10 e 30/11, 1:1 de 08/12) e os status propostos abaixo. A reunião foi remarcada para 2026-12-16, 14:00.

Na mesma tarde, também com o ok de msilva, entraram no painel 14 entradas do tipo "Evidência" (fora da lista de tipos do template): as desta página, mais o Recap de 15/10 (proposta de repositório único de skills, F2.2), a conversa de 20/10 com o Luís (chat ou rotas, F1.1), a comparação CrewAI ou LangGraph deixada em aberto (22/10, F1.1 parcial) e o pedido do CTO avisado à Gabi e ligado ao [[Sentinela]] (03/12, F2.1 e F1.2). Com o Recap de 15/10, a F2.2 chega a 2 de 2 e foi marcada como feita.

**Resultado da conversa:** [[2026-12-16 PDI Matheus - Gabrielle]]. A Gabi devolveu a F2.2 para "em andamento" e pôs priorização e prazos como primeiro foco do próximo ciclo. A v3 entrou no painel em 16/12 (ver [[PDI Matheus 2026]]).

## Status proposto

| Ação | Meta de 60 dias | Status proposto |
|---|---|---|
| F1.1 Opções antes de decidir | Zero decisões sem checagem prévia | Em andamento: forte em infraestrutura, falha quando o pedido vem com pressa |
| F1.2 Comunicar de forma assíncrona | Nada chega como novidade | Em andamento |
| F2.1 Porquê de produto | 2 projetos + 1 conversa ativa | Em andamento, 1 de 2 |
| F2.2 Conversas de produto | 2 reuniões com contribuição | Feito, 2 de 2 (15/10 e 19/11) |
| F2.3 Vender um projeto | 1 apresentação | Feito |
| F3.1 Feedback direto | 1 feedback dado | A iniciar |

Proposta para a v3: F1.1 passa a pedir duas ou três opções antes de começar a desenvolver (pedido da Gabi em [[2026-12-08 1-1 Matheus - Gabrielle]]); entra F1.3, renegociar no dia o que entra fora dos combinados, inclusive o trabalho que msilva puxa (degrau de outubro, novembro e dezembro); F2.3 sai como hábito; selo de 30 dias em F1.1, F1.3, F2.1 e F3.1; volta ao bimestral da área, próximo checkpoint por volta de 15/02/2027 (a confirmar com a Gabi).

## Evidências

### F1.1 — trazer opções antes de decidir

| Data | O quê | Fonte |
|---|---|---|
| 23/11 | Campo de prioridade: três usos explicados e alternativa oferecida ("cobrar só nos milestones onde o corte aparece") | DM com a Gabi |
| 30/11 | Painel da Opta: painel próprio contra seção no painel do proxy, com o motivo | DM; [[2026-11-30 Combinados de dezembro (prep)]] |
| 03–04/12 | Banco do LiveAgents: ADR com alternativas recusadas (Neon, AWS RDS, banco aberto com senha) e custo comparado ao do Supabase | `PRO-1788`, `PRO-1789` |
| 04/12 | Banco de gols: quatro destinos com prós, contras e custo; troca começou em 07/12 | `PRO-1802` |
| 07/12 | Servidor único contra um por projeto: custo por número de projetos, risco sem responsável, servidores desligados cobrando | DM com a Gabi |
| 07/12 | Grafana, PostHog e Bugsnag comparados antes da decisão de assinatura | DM com a Gabi |
| 14/12 | Duas opções de chaves da Opta oferecidas a outra equipe | DM |

Contra: 23/11, Cloudflare contra Cloud Run para a API do LiveAgents, decidido sozinho em chat e revertido no mesmo dia (ver [[2026-11-23 A API e o painel do LiveAgents vão para o Cloud Run]]); 30/11, "comparei as opções e te comuniquei depois" (fechamento de novembro); 08/12, agente revisor com um caminho só (feedback da Gabi).

### F1.2 — comunicar de forma assíncrona

| Data | O quê | Fonte |
|---|---|---|
| 09/11, 23/11, 27/11 | Avisos antes de rodar o agente de campos do Linear; anúncio do LiveStry; agentes no Slack | #projetos |
| 30/11 | Login nominal na Opta MCP proposto para depois do Nível 1 | DM |
| 01/12 | Identidade visual no site de docs da Opta, avisada no mesmo dia | DM |
| 03/12 | PRO-1535 dividida, prazo para 08/12; senha do MCP para o Nível 2 | DM |
| 08/12 | Lista das chaves antes de revogar: "Revogo as 8 hoje, como combinado, ou seguro alguma?" | DM |
| 09/12 | Correções do revisor mandadas para validação antes do merge | DM |

Também: os fechamentos de 27/10 e 30/11 nomearam os próprios atrasos e avisos tardios. Contra: 17/11, "tô na penúltima milestone", dito no dia do prazo.

### F2.1 e F2.2 — produto

- **F2.1, 07/12:** o estudo do servidor partiu de um pedido de outra equipe (banco do OPEC, via Djeckson) e liga a solução ao resto da empresa ("pode ser o começo do plano da migração do airtable").
- **F2.2, 19/11:** na reunião "Agente de Skills" (Granola) com [[Carolina Bezerra]], [[Maria Fernanda Lemos]] e [[Camila Schueler]], msilva defendeu concentrar a validação de skills num lugar só. Resumo da reunião: "Matheus defende unificar para evitar fragmentação de agentes de validação".

### F3.1 — feedback direto

Nada que conte. Os dois feedbacks achados (03/11 e 22/10, ambos para o Djeckson) são de produto e de ferramenta, não o feedback difícil que a ação pede.

## Não verificado

As anotações das Weeklies, dos Recaps e dos Papos de Projetos de novembro e dezembro ficam no Meetings do claude.ai, que o login do Claude Code não lê. Contribuições de produto ou feedbacks dados nessas reuniões não entraram.
