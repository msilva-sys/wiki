---
type: meeting-prep
status: stable
date: 2026-11-30
updated: 2026-12-01
attendees: [Matheus Oliveira da Silva, Gabrielle Ferreira]
aliases: [combinados de dezembro, prévia de dezembro]
tags: [combinados, opta, airtable-proxy, liveauth, liveagents]
---

# Combinados de dezembro — Matheus · prévia

Prévia montada com a skill `combinados-do-mes` (direto na parada 5, sem fechamento de novembro: msilva considerou novembro encerrado). Pedido de [[Gabrielle Ferreira]] na DM em 2026-11-30, 08:34: "fechamento dos seus combinados + combinados de dezembro até o fim do dia". Mesma mensagem: prioridade da semana é o que está aberto no Nível 1 da [[Opta]], combinado com [[Yasmin Macedo]], [[Thiago Saldanha]] e [[Carolina Bezerra]].

Entregue a msilva em `C:\Users\msilva\Documents\Combinados de dezembro - Matheus.md` e `.html`. Enviada por msilva na DM em 30/11, 11:02 (editada às 11:47 para pôr o Nível 1 da Opta como prioridade do mês e o resto depois). Fechamento de novembro: [[2026-11-30 Fechamento de combinados - novembro (prep)]].

**Resposta da Gabi (DM, 30/11, 11:08–11:09):** as issues do Nível 1 "estao sem responsavel pois ainda estava a definir quem tocaria entre vc e yasmin, a prioridade é fechar esse primeiro milestone ou reajustar ele para o que cabe dentro do mês"; "todas as entregas desse primeiro nivel deveriam ter prioridade antes de outras iniciativas". msilva respondeu que fecha o Nível 1 até 04/12. Os demais combinados ainda sem validação dela.

## Combinados

| # | Combinado | Prazo | Como a gente sabe | Origem | Issues |
|---|---|---|---|---|---|
| 1 | [[Opta]] Nível 1 · segurança: fechar acesso aos dados e às senhas, repos na org da LiveMode, acesso nominal a msilva e Yasmin | 04/12 | Dados não ficam abertos se uma config sumir; senhas não legíveis por quem só tem leitura | Pedido da Gabi (30/11) | PRO-1109, 1535, 1539, 1227 |
| 2 | [[Airtable Proxy]]: cadastro de apps e chaves no banco, sem interromper apps | 11/12 | Apps seguem funcionando, cadastro antigo removido, painel edita | Pendente desde 17/09 (pedido da Gabi) | PRO-671, 1750–1752 |
| 3 | Opta Nível 1 · uso e custo: registrar todas as chamadas (inclusive WebSocket), BigQuery, consumo por origem, custo real do contrato | 04/12 | Painel de uso por consumidor; custo real documentado | Pedido da Gabi (30/11) | PRO-1220, 699, 1114, 1216, 698, 1222 |
| 4 | Opta Nível 1 · para quem usa: respostas do MCP cabem no Claude + guia para não técnicos | 04/12 | Consultas grandes não estouram o limite; guia publicado | Pedido da Gabi (30/11) | PRO-685, 1231 |
| 5 | [[LiveAuth]]: duas brechas restantes | 18/12 | 2 issues concluídas | Pendente de novembro | PRO-1632, 1634 |
| 6 | Degrau: renegociar no dia toda demanda fora dos combinados, inclusive trabalho que msilva mesmo puxa; risco percebido vira mensagem antes do prazo | 18/12 | Nenhum atraso aparece pela primeira vez no fechamento; cada atraso tem mensagem datada antes do prazo | Degrau (de [[2026-10-27 Fechamento de combinados - outubro (prep)]], reescrito em [[2026-11-30 Fechamento de combinados - novembro (prep)]]) | criar depois da 1:1 |
| 7 | Painel da [[Opta API]]: chaves de cliente num banco, com tela própria (base do painel do [[Airtable Proxy]]) para ver dono, emitir e revogar | 18/12 | Emitir/revogar sem publicar versão nova da API; chaves atuais migradas sem derrubar consumidor | Novo (msilva, 30/11) | criar depois da 1:1 |

Semana do Natal sem prazo.

## Fora da prévia

- **[[Agent Flow]] (LiveAgents)**: parado até o CTO ([[Thiago Saldanha]]) definir o plano do projeto (msilva, 2026-11-30). PRO-1384 (prazo 05/12 no Linear) e PRO-1500 a 1506 saem.
- **Decisão sobre ampliar a POC do [[LiveAuth]]**: fora da pauta com a Gabi; msilva deve levar ao CTO (msilva, 2026-11-30). Estava na prévia de novembro e no rascunho de dezembro.
- [[Onboarding]] (PRO-880), PoCs de A1/A2, anti-padrões do [[LiveScript]] (PRO-66 a 73).

## Observações

- **Nível 1 da Opta é todo de msilva**: "todas as issues do milestone 1 são minhas, aparentemente" (msilva, 30/11). No Linear, a maioria segue sem responsável e a PRO-685 está com o Luís. Correção (Gabi, 30/11): a divisão entre msilva e [[Yasmin Macedo]] ainda não foi definida.
- **Ritmo**: 12 issues, pedido para "essa próxima semana". msilva decidiu (30/11) fechar o Nível 1 inteiro até 04/12; o painel do proxy cede e passa para 11/12.
- **Painel da Opta (combinado 7)**: pedido de msilva em 30/11 ("a opta precisaria de um painel similar ao do proxy"). Motivo: a [[Opta API]] lê as chaves de cliente da variável `ALLOWED_API_KEYS` uma vez por instância, então cada chave emitida ou revogada exige revisão nova do Cloud Run — pelo menos 4 chaves emitidas à mão em novembro. msilva escolheu **painel próprio da Opta copiando a base do painel do proxy** (Worker, login LiveAuth, gravação no Firestore), com banco e conta de serviço próprios, em vez de uma seção no painel do proxy: mesmo critério do design doc do proxy (27/11) de separar cadastros e manter a conta do painel restrita a um produto. O grosso do trabalho é a API ler as chaves do banco e migrar as atuais. Primeiro a ir para janeiro se o Nível 1 atrasar.
- **Primeira evidência do degrau (combinado 6)**: em 30/11, 16:25, msilva avisou a Gabi antes de puxar trabalho novo (login nominal na [[Opta MCP]]) e propôs para depois do Nível 1, sem tirar nada do mês. Gabi: "a gente fala com calma dps". Ver [[Opta MCP]] § Autenticação.
- **Segunda evidência do degrau (combinado 6)**: em 01/12, 15:48, msilva avisou a Gabi no mesmo dia que alinhou o site de docs da Opta à identidade visual da LiveMode (skill da [[Carolina Bezerra]] no LiveStry) enquanto mexia nele. Ajuste pequeno e rápido, não um refatoramento (msilva, 01/12); por isso o aviso veio com o trabalho já em andamento e sem dizer qual combinado cede. Gabi reagiu com um joinha em 01/12, o que msilva considera a resposta dela.
- **Recesso**: não definido em 30/11. Se cair antes de 18/12, movem os combinados de 18/12 (5, 6 e 7).
- **Degrau quase saiu**: msilva questionou por que todo mês entra um degrau; é regra da skill (pelo menos um combinado vem do degrau). Ficou.
- **Novembro sem fechamento formal registrado**: a prévia de 27/10 não tem validação registrada; em 2026-11-10 a Gabi propôs remarcar o horário da 1:1. Pelo Linear, a v1 do A10/A14 fechou entre 11/11 e 26/11 e as PRO-1205 a 1208 em 23/11.
