---
type: meeting
status: stable
date: 2026-12-16
updated: 2026-12-16
attendees: [Matheus Oliveira da Silva, Gabrielle Ferreira]
aliases: [checkpoint do PDI de 16/12, PDI com a Gabi de 16/12, PDI Matheus / Gabi 2026-12-16]
tags: [pdi, checkpoint, combinados, agente-revisor, agent-flow, opta]
---

# PDI Matheus · Gabi — 2026-12-16 (checkpoint de 60 dias)

Checkpoint do [[PDI Matheus 2026]] v2 com [[Gabrielle Ferreira]], evento
"PDI | Matheus <> Gabi", 14:00–14:45, sala RJ-5 Triatlo (remarcado de 15/12).
Gravação iniciada às 14:03, cerca de 36 minutos. Prep em
[[2026-12-15 PDI Matheus - Gabrielle (prep)]].

**Fonte:** anotações e transcrição do Gemini no Google Meet,
[PDI | Matheus <> Gabi - 2026/12/16 14:03 - Anotações do Gemini](https://docs.google.com/document/d/15hz26RMMBcYRP-atTR-XEJbhh12zEQSMEvvp0YJMTFA/edit).
Não há cópia em `raw/` nem nota no Granola.

**Confiança baixa na atribuição.** A transcrição põe todas as falas no nome
da Gabrielle, como em [[2026-12-08 1-1 Matheus - Gabrielle]]. Quem disse o quê
foi inferido pelo conteúdo. Nomes errados pela transcrição: "Cloud Fry"/"Cloud
FLIR" é a Cloudflare; "L agents" é o LiveAgents; "Soldan", "Sen", "Saudânia" e
"Salha" são o [[Thiago Saldanha]]; "Marí"/"Mafia" é a
[[Maria Fernanda Lemos]]; "lives", "Lest" e "livestream MCP" são o LiveStry;
"Líia" é o Linear; "ópta"/"óbita" é a [[Opta]]. Três leituras confirmadas por
msilva em 2026-12-16:

- "Carol Dav" e "Carol Saldanha" são [[Carolina Bezerra]] e Thiago Saldanha,
  duas pessoas. **O resumo do Gemini trata "Carol Saldanha" como uma só, o
  que está errado.**
- "as minas"/"minim", na parte da Opta, é a [[Yasmin Macedo]].
- "live pro live e pros livre", as frentes que tiraram o foco, são o LiveStry
  e o [[LiveAuth]].

## Decisões

- **Os agentes de segurança são o foco do início de 2027.** A Gabi disse que
  o Saldanha conversou com ela e com a Carol em 15/12 e quer priorizar "esses
  agentes mais preocupados com segurança do que a gente tá subindo" para o
  início do ano. É a frente do documento da esteira de desenvolvimento que
  msilva mandou; o [[Agente revisor de código]] é a peça dela que está em
  POC. O projeto terá roadmap, prazos, entregas e acompanhamento mais de
  perto.
- **A F2.2 fica em andamento, não feita.** msilva tinha marcado como feita no
  painel. A Gabi quer manter a participação ativa em conversas de produto à
  vista enquanto a visão de produto ainda é foco; msilva aceitou.
- **Focos do próximo ciclo, na ordem da Gabi:** (1) priorização, andamento e
  prazos, com menos desvio para outras frentes; (2) comparar caminhos em
  decisões grandes; (3) feedback, que ela chamou de "muito importante
  também". Visão de produto continua em desenvolvimento, sem ser a principal.

## Status das ações depois da conversa

| Ação | Status | Quem disse o quê |
|---|---|---|
| F1.1 Opções antes de decidir | Em andamento | msilva: mais naturalizado, ainda a melhorar. Gabi: falta nas decisões grandes |
| F1.2 Comunicar de forma assíncrona | Em andamento, a mais avançada | Os dois concordam. Gabi: falta achar o equilíbrio do que precisa de aviso |
| F2.1 Porquê de produto | Em andamento | msilva: "uma grande lacuna minha" |
| F2.2 Conversas de produto | Em andamento | Revertida pela Gabi (ver Decisões) |
| F2.3 Vender um projeto | Feita | Gabi: "poderia entrar na ótica do feito" |
| F3.1 Feedback direto | A iniciar | msilva: não começou |

## Commitments

- msilva vai pôr a transcrição no painel do PDI, atualizar os combinados e
  avisar a Gabi; ela confere quando receber o aviso. Sem issue no Linear: sai
  em seguida pela skill `pdi-da-area`.
- A Gabi vai ler com calma o documento da esteira de desenvolvimento, com o
  escopo, o cronograma e a estrutura dos agentes revisores.
- msilva quer chegar à próxima conversa com algum avanço em feedback.
- A Gabi ajusta a firmeza da cobrança se msilva disser que precisa.

## Perguntas em aberto

- **O documento da esteira traz caminhos alternativos ou só a esteira?** A
  Gabi ainda não tinha lido. Ela espera ver ali se o que foi feito faz
  sentido e quais são os outros caminhos, "sem se preocupar se já perdeu
  tempo". O documento não está na wiki.
- ~~**Como o foco de priorização vira combinado na v3.**~~ Resolvido por
  msilva no mesmo dia, na v3 do [[PDI Matheus 2026]]: Foco 1 "Priorizar e
  cumprir o combinado" (F1.1 roadmap dos agentes de segurança, F1.2
  renegociar no dia, F1.3 deixar as outras frentes com quem cuida delas).
  A Gabi ainda vai conferir.
- **Cadência e data do próximo checkpoint.** Não foi tratado. A v3 volta ao
  bimestral, com CP2 por volta de 15/02/2027, a confirmar com a Gabi.
- **Os desvios de foco vêm da abstração do Fluxo Agêntico ou de msilva?** A
  Gabi quer que o projeto novo, com roadmap e prazos claros, responda.
- **A conversa com o Saldanha sobre o projeto.** A Gabi contou que em 15/12
  pediu a msilva para marcar também com ele (unverified: se foi marcada).

## Fatos registrados

### F1.1 — opções antes de decidir

- msilva: fez esforço no último mês, com comparação de custo e de impacto na
  infraestrutura entre Cloudflare e GCP nas migrações de banco do Fluxo
  Agêntico e da Opta. Não lembrava se tinha comunicado isso à Gabi.
- Gabi: msilva traz comparações até do que só ouve falar, como a mudança que
  alguém pediu e que ele levou a ela e à Carol com custos. Falta nas decisões
  de projeto, de estrutura e de fluxo, como no caso do agente.
- Gabi: nos agentes, a comparação nem sempre será de infraestrutura. Como o
  agente se comporta e como reporta também são decisões a comparar.
- msilva: no revisor, quis só reaproveitar a infraestrutura do Fluxo Agêntico
  e não pesou começar do zero, sem as dívidas técnicas e as decisões
  antigas. Diz que pensou nisso nas últimas semanas e entende o ponto da
  Gabi de 08/12.

### F1.2 — comunicar

- msilva: sente que avisou mais neste ciclo; ao mexer em escopo, pensa em
  avisar a Gabi.
- Gabi: concorda, ele deu bastante visibilidade. Algumas decisões ele já
  poderia tomar sozinho. Segurança pede mais aviso agora, porque o Saldanha
  está muito preocupado com o tema; isso deve diminuir quando estiver tudo
  mais estruturado.

### Foco 2 — produto

- msilva: no revisor, alinhou com o Saldanha antes de começar o que o agente
  revisaria, o foco e o teto de gasto, que o Saldanha pediu menor. Pensou
  desde o início na ligação com o [[Sentinela]].
- msilva: a conversa sobre o MCP do LiveStry com a Carol e a Mafê é o melhor
  registro da F2.2. Saiu dela o acordo de um motor só para a validação de
  skills, na Vitrine, no LiveStry ou em qualquer lugar, com uma porta de
  entrada. (O prep data essa reunião em 19/11.)
- msilva: apresentou o LiveStry à [[Camila Schueler]] em linguagem de produto
  e passou a frente a ela, com a arquitetura e os próximos passos que
  imaginava, deixando a análise e as decisões com ela. Diz que tem
  dificuldade de abrir mão dos projetos que cria.
- Gabi: ficou em dúvida sobre quem tinha ficado com a revisão das skills,
  porque via msilva ainda olhando; depois percebeu que era transição.
- msilva: no relatório de uso pedido pelo Saldanha, deu a visão do produto (o
  que faz, caso de uso, problema que resolve), e não a técnica.
- msilva: ainda não conseguiu vender o [[LiveAuth]] como melhor do que cada
  projeto pôr a própria trava de domínio.
- Gabi: a Opta ficou com msilva como dono de fato, depois que ele pegou as
  dívidas técnicas; a [[Yasmin Macedo]] está em outras frentes e não pode
  perder de vista o que mudou. A área não trabalha com dono único de
  projeto. msilva: mandou a ela, na semana anterior, um aviso do que mudou.

### F3.1 — feedback

- msilva: não deu nenhum. Pensou em alguns e ficou em dúvida se eram
  válidos.
- Gabi: percebe que msilva às vezes não concorda com um direcionamento dela
  ou da Carol e não diz. Exemplo: em 08/12 ele disse que tinha entendido o
  pedido de testar outros caminhos para o agente, e na conversa seguinte
  perguntou de novo o que deveria ter sido testado. Um direcionamento não é
  ordem; ela e a Carol querem ouvir a discordância.
- msilva: precisa digerir antes de responder. Gabi: então falta voltar e
  falar depois.
- msilva sobre a Gabi, a pedido dela: é tranquila de lidar e não cobrou o
  esquecimento dele de subir os combinados. Ele não sente falta de cobrança
  mais firme, porque se cobra muito.

### Foco e priorização

- Gabi: msilva tem dificuldade de ficar num projeto só. O combinado da
  primeira quinzena era olhar só para o agente (a transcrição diz "para
  dezembro, para novembro"), e ele foi para o LiveStry e o [[LiveAuth]]. Ela
  acha que as dívidas técnicas de projetos anteriores o puxam.
- Gabi: o Fluxo Agêntico ficou abstrato demais como projeto, fácil de se
  perder nele.
- msilva: concorda com o desvio e o atribui a senso de dono: vê algo a fazer
  e tenta tocar em paralelo.
- msilva: a confusão sobre o [[Agent Flow]] passou. Se o projeto seguir, é
  como plataforma de agentes, como o Saldanha já disse (unverified: a
  transcrição diz "plataforma de pressão de agente").
- msilva: no documento da esteira, formalizou o escopo a partir da conversa
  com o Saldanha e estimou datas pela própria vazão no Linear dos últimos
  meses. Incomodava-o a Gabi não ter visibilidade do que ele fazia e de
  quanto demoraria.

## Citações

Atribuídas à Gabi pelo conteúdo (ver o aviso de confiança no topo).

- Sobre a discordância guardada: *"se você não fala, a gente não sabe"*
- Sobre o Fluxo Agêntico: *"ele era um projeto que ficou muito abstrato e era
  fácil se perder nele"*
- Sobre o próximo ciclo: *"principal foco para mim deveria ser essa questão,
  né, do da priorização e do andamento do trabalho, dos prazos"*
