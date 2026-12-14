---
type: meeting-prep
status: stable
date: 2026-12-14
updated: 2026-12-14
attendees: [Gabrielle Ferreira, Carolina Bezerra, Maria Fernanda Lemos, Yasmin Macedo, Gabriel Novais, João Victor Andrade, Camila Schueler, Thiago Saldanha, Matheus Oliveira da Silva]
tags: [weekly, prep, agente-revisor, opta, liveagents, airtable-proxy]
---

# Weekly – Projetos e Tarefas · 2026-12-14 · prep

Segunda, 15:00, sala Handebol, no horário de sempre. O [[Gabriel Novais]] ainda não tinha respondido ao convite quando o prep foi montado.

*LiveAgents = agentes de IA que acompanham os projetos no Linear. Agente revisor = agente que revisa o código publicado nos repositórios da LiveMode. Opta = dados de futebol (API e conector do Claude). Proxy do Airtable = passagem por onde os apps internos falam com o Airtable.*

## Desde o Recap (2026-12-10)

- [[Agente revisor de código]]: a primeira versão fechou em 11/12. Ele recebe cada mudança no GitHub, revisa numa máquina isolada e avisa o dono no Slack. Entraram também o teto de gasto por revisão e a revisão completa sob pedido.
- [[Opta]]: toda chave da API tem dono registrado e as ociosas foram revogadas (hoje). A lista de competições e temporadas do contrato aparece sozinha no Claude e na API, e o site de docs saiu da Vercel (11/12).
- LiveAgents: a saída do Supabase para o Google Cloud foi encerrada, com o banco antigo já desligado, antes dos 22/12 previstos. O agente de teste Hermes foi desligado (11/12).

## Essa semana (2026-12-14 a 2026-12-18)

| Item | Prazo | Ref |
|---|---|---|
| Agente revisor: a revisão não se perde mais quando a proposta de correção não abre (em andamento) | 2026-12-18 | PRO-1800 |
| Agente revisor, resto da versão: descrição da correção em linguagem natural, cobrança da correção parada sem repetir o que foi recusado, dono achado em repositório sem autor da LiveMode, revisão dos repositórios sem mudança nova, medição da qualidade das revisões | 2026-12-18 | PRO-1800 |
| Opta: tirar a senha do contrato dos fluxos do n8n (até 2026-12-23) e desligar o fluxo que renova o acesso (janeiro) | 2027-01-08 | PRO-1112 |
| Comparar Grafana, PostHog e BigQuery em custo e no que cada um entrega, para a decisão de assinatura | — | 1:1 de 08/12 |
| Montar uma segunda e uma terceira opção para a normalização dos repositórios e para o agente proativo | — | 1:1 de 08/12 |
| Proxy do Airtable: copiar o cadastro de apps para o banco, passar a produção para o banco e remover a cópia antiga | a alinhar | PRO-671 |

As datas do proxy (16, 17 e 18/12) dependem de alinhamento com a liderança, porque o resto do agente revisor vence no mesmo dia 18.

## Pontos rápidos pro grupo

- O site de docs da Opta mudou de endereço: agora é `lm-opta-docs.pages.dev`, com o mesmo login Google. O endereço antigo da Vercel saiu do ar.
- As chaves ociosas da API da Opta foram revogadas hoje. Se alguma ferramenta parar de responder, é só pedir uma chave nova.
- A API da Opta e o conector do Claude pedem o acesso à Opta sozinhos desde hoje. Nove fluxos do n8n ainda dependem do fluxo que renova o acesso de 4 em 4 horas; ele só é desligado depois que o último migrar.

## Mudou durante o prep

- **Opta ganhou prazo: 2027-01-08** (PRO-1112, que estava sem data). A issue começou em 11/12 e em cerca de um dia e meio útil fechou 4 dos 9 critérios, com 5 PRs em 3 repositórios; o que falta são 2 a 3 dias dedicados. A semana de 14/12 já está cheia, então os fluxos do n8n saem da tabela até 2026-12-23, o fluxo que renova o acesso fica ligado no recesso e é desligado na primeira semana de janeiro. A data não cobre a troca da senha junto à Opta, que depende da PRO-1230.
- **Painel do [[Airtable Proxy]] ficou "a alinhar".** As datas de 16, 17 e 18/12 (PRO-1750 a 1752, sob a PRO-671) vinham do prep de 07/12; msilva precisa alinhar com a liderança antes de mantê-las. O aviso ao grupo sobre a troca de 17/12 saiu por isso.
- **Dois itens do [[2026-12-08 1-1 Matheus - Gabrielle]] entraram na semana**, sem issue no Linear: o comparativo Grafana, PostHog e BigQuery e as opções para a normalização dos repositórios e o agente proativo.
- **Banco antigo do LiveAgents no Supabase: já desligado**, confirmado por msilva. O prep de 07/12 previa 22/12; a PRO-1792 fechou em 11/12.
- **Governança das chaves da Opta fechou no próprio dia** (PRO-694, 2026-12-14), antes da reunião.
- **Ficou de fora a PRO-1869** (alarme do n8n no fluxo do Golzinho, vencida em 10/12), por ser chamado pontual. A descrição nomeia a [[Yasmin Macedo]] como responsável pelo fluxo, mas a tarefa está atribuída a msilva.
- A própria PRO-1112 marca o fluxo "CALL OPTA API", um endereço aberto na internet, como risco urgente e sem issue própria (unverified: não foi conferido em 14/12 se ele continua ligado).
