---
type: meeting-prep
status: stable
date: 2026-12-07
updated: 2026-12-07
attendees: [Gabrielle Ferreira, Carolina Bezerra, Maria Fernanda Lemos, Yasmin Macedo, Gabriel Novais, João Victor Andrade, Camila Schueler, Thiago Saldanha, Matheus Oliveira da Silva]
tags: [weekly, prep, agente-revisor, opta, liveagents, airtable-proxy]
---

# Weekly – Projetos e Tarefas · 2026-12-07 · prep

Segunda, 15:00, sala Olímpicos, no horário de sempre. Primeiro prep gravado depois da decisão de 2026-12-07 de manter histórico (ver `/weekly-prep`).

*LiveAgents = agentes de IA que acompanham os projetos no Linear. Opta = dados de futebol (API e MCP). Proxy do Airtable = passagem por onde os apps internos falam com o Airtable.*

## Desde o Recap (2026-12-03)

- O relatório de quem usa as quatro entregas que eu mantenho, e quanto usa, ficou pronto em 04/12 (pedido do [[Thiago Saldanha]]).
- [[Opta]]: o robô dos gols foi desligado em 04/12. Economiza cerca de R$ 270/mês de Gemini.
- LiveAgents: saiu do Supabase e já roda no banco novo do Google Cloud desde hoje. O banco antigo é desligado em 22/12.

## Essa semana

| Item | Prazo | Ref |
|---|---|---|
| Agente que revisa o código dos repositórios: primeira versão no ar, propondo correção testada e avisando o dono | 2026-12-09 | PRO-1800 |
| LiveAgents guarda o que os agentes fizeram num registro único, separado do que eles sabem (release aberta) | — | PRO-1803 |
| Opta: só quem precisa consegue ler as senhas da API no Google Cloud | 2026-12-11 | PRO-1535 |
| Opta: escolher para onde vai o banco de gols e partidas e tirá-lo do Supabase | 2026-12-11 | PRO-1802 |
| Opta: apagar de vez o robô dos gols, se ninguém reclamar até lá | 2026-12-11 | PRO-1798 |
| Desligar o agente de teste Hermes, que continua ligado no Google Cloud | 2026-12-11 | PRO-1804 |

O painel do proxy do Airtable passou para 2026-12-18, para dar lugar ao agente revisor.

## Pontos rápidos pro grupo

- A partir de quarta, 2026-12-09, um agente passa a revisar cada mudança publicada nos repositórios da LiveMode no GitHub. Quando acha um erro ou dado exposto, ele abre um PR com a correção e avisa no Slack quem mais publica no repositório. A decisão de aceitar continua sendo da pessoa.
- As chaves antigas dos clientes da API da Opta param de funcionar amanhã, 2026-12-08.
- A API da Opta está mais rápida. Comparando 24–26/11 com 02–04/12: consulta repassada à Opta de 3,2 s para 1,36 s no caso típico; consulta de gols de 412 ms para 38 ms.
- O robô dos gols parou: as mensagens no Slack, a legenda e as imagens deixaram de sair. Quem sentir falta precisa avisar até 11/12, quando ele é apagado.

## Mudou durante o prep

- **[[Agente revisor de código]] entrou na semana.** Estava em Backlog sem prazo (PRO-1800). O CTO pediu rapidez; msilva fixou o MVP para 2026-12-09 e o resto para 2026-12-18, com sub-issues PRO-1816 a 1818 (MVP) e PRO-1819 a 1822 (resto). Decididos também: código pode ir para o provedor do modelo; prévia das branches do agente aceita.
- **Opta passou de 08/12 para 11/12**: PRO-1535, PRO-1802 e PRO-1798. O corte das chaves antigas dos clientes da API continua em 08/12.
- **Painel do [[Airtable Proxy]] passou de 11/12 para 18/12** (PRO-671; etapas PRO-1750 a 1752 em 16, 17 e 18/12).
- **Pergunta pro grupo retirada.** A prioridade do agente revisor foi definida no próprio prep, e msilva é administrador da `livemode-org`, então cria o aplicativo do GitHub sem pedir a ninguém do grupo.
