---
type: meeting
status: stable
date: 2026-12-08
updated: 2026-12-09
attendees: [Matheus Oliveira da Silva, Gabrielle Ferreira]
aliases: [1-1 com a Gabi de 08/12, 1-1 Matheus / Gabrielle 2026-12-08]
tags: [1-1, agente-revisor, opta, grafana, posthog, agent-flow, combinados]
---

# 1-1 Matheus · Gabrielle — 2026-12-08

1:1 recorrente com [[Gabrielle Ferreira]], 17:00–17:30, sala RJ-5 Triatlo
(remarcada das 10:30 do mesmo dia). Cerca de 32 minutos gravados.

**Fonte:** anotações e transcrição do Gemini no Google Meet,
[1:1 Matheus / Gabrielle - 2026/12/08 17:00 - Anotações do Gemini](https://docs.google.com/document/d/1kXIsraM1yXrVWBivSb2jFniJf3B6VHMShEFrROleMhs/edit).
Não há cópia em `raw/` nem nota no Granola. O evento no calendário não tem
descrição.

**Confiança baixa na atribuição.** A transcrição põe todas as falas no nome
da Gabrielle. Quem disse o quê foi inferido pelo conteúdo e pelo resumo do
Gemini. A transcrição também erra nomes: "Soldan"/"Saldan" é o
[[Thiago Saldanha]] (corrigido por msilva em 2026-12-09), "Óbita" é a
[[Opta]], "Postg"/"postrog" é o PostHog, "chaves neósas" são as chaves
ociosas da `PRO-694`.

## Decisões

- **A tarefa de custo da Opta fecha agora e o comparativo vira outra.** A
  `PRO-1222` (prazo 2026-12-30) esperava dezembro fechar para comparar com o
  mês base. A Gabi pediu para fechar a atual e abrir uma só para consolidar
  o comparativo no fim do mês, usando também novembro; msilva aceitou. A
  issue nova ainda não existe (conferido no Linear em 2026-12-09).

Nada mais foi fechado. O resto da conversa foi alinhamento e feedback.

## Commitments

Todos de msilva. O Gemini lista os mesmos cinco em "Próximas etapas".

1. **Revogar as chaves que faltam** — as ociosas da API da Opta (`PRO-694`)
   e "a chave da Opta", que msilva disse que vai pressionar para resolver
   (unverified: qual chave é e de quem depende; a transcrição não deixa
   claro). É o único item da primeira semana de dezembro ainda aberto.
2. **Fechar a `PRO-1222` e abrir a issue do comparativo de dezembro** (ver
   Decisões).
3. **Voltar ao Saldanha** sobre o [[Agente revisor de código]] (`PRO-1800`):
   quais critérios o agente avalia e o que é o Agent Space que ele citou.
   Voltar também ao Jackson sobre o limite da conta, que continua dando o
   mesmo erro nos testes.
4. **Montar uma segunda e uma terceira opção** para a automação de
   normalização dos repositórios e para o agente proativo, antes de o
   Saldanha trazer um contraponto. Sem issue no Linear.
5. **Comparar Grafana, PostHog e BigQuery** (a Gabi citou também o Bugsnag):
   custo e o que cada um entrega, para a decisão de assinatura. Inclui ler a
   resposta dela sobre o custo do Grafana, que msilva ainda não tinha visto.
   Sem issue no Linear.

## Perguntas em aberto

- **Que critérios o agente revisor avalia?** msilva deixou dois (o código
  funciona; há chave, senha ou segredo exposto) e perguntou ao Saldanha, que
  não tinha respondido até a reunião.
- **O que é o Agent Space?** O Saldanha citou, dizendo que apresentaram para
  ele em São Paulo. msilva leu como um agrupador de ferramentas de criação
  de agentes, e não uma ferramenta (unverified: msilva não confirmou com
  ele). A Gabi acha que faltou voltar e entender o que ele sugeriu.
- **O Grafana é assinado, ou o monitoramento vai para uma ferramenta só?**
  Decisão do Saldanha e da [[Carolina Bezerra]], que depende do comparativo.
  Reabre a premissa de plano gratuito de
  [[2026-09-04 Use Grafana Cloud for Airtable Proxy production telemetry]].
- **Como o PostHog cobra acima de 1 milhão de eventos por mês?** Por faixa
  ou por evento. A Gabi não lembrava.
- **O que o Grafana faz que o PostHog e o Bugsnag não fazem?** msilva acha
  que só o Grafana permite coleta personalizada, como o dono da chave em
  cada chamada (unverified: ele ficou de pesquisar).
- **Quanto do desenho original do [[Agent Flow]] continua?** E se a
  infraestrutura fica com outra forma, mais simples, de criar e personalizar
  agentes. Os dois concordam que o desenho não seria refeito igual hoje;
  nenhum caminho foi escolhido.
- **Números da amostra da POC.** msilva descreveu na reunião 10
  repositórios por dia e uma mudança por hora em cada um. A
  [[Agente revisor de código]] registra, no mesmo dia, sorteio de 20% e
  intervalo de 24 horas (`PRO-1832`). Não resolvido aqui; o desenho e o PR
  são fonte mais forte que a fala transcrita.
- **Quem é a "Mari"** que a Gabi procurou duas vezes, sem achar, por causa
  das chaves. A wiki tem duas Marinas e nenhuma ligada a isso.

## Fatos registrados

### Primeira semana de dezembro

- msilva: tudo o que estava planejado para a primeira semana foi entregue,
  menos a revogação das chaves. Ele tinha duas issues abertas ligadas a
  isso. Ver [[2026-11-30 Combinados de dezembro (prep)]].
- msilva: o relatório de uso foi feito para todos os projetos dele e
  entregue ao Saldanha, que não deu retorno. (O pedido está em
  [[2026-12-02 1-1 Matheus - Thiago]].)

### Agente revisor de código

- msilva: a parte que recebe o aviso do GitHub, cria o job no GCP e roda o
  agente num contêiner isolado já está desenvolvida. Ele entende que essa
  parte existiria em qualquer caminho.
- msilva: o Saldanha pediu escopo menor para o MVP. msilva não quis limitar
  aos repositórios do próprio time, para a amostra ter repositórios de
  outros times.
- msilva: além do MVP, o Saldanha pediu duas coisas — um agente proativo
  que olhe cada evento do GitHub, e uma automação sob comando que passe por
  todos os repositórios e os normalize, porque nenhum agente revisou todos
  ainda.
- msilva: para a automação, pensou em expor pelo MCP do fluxo agêntico, só
  para ele, a Gabi e o Saldanha acionarem. Disse que um script no próprio
  computador seria mais simples, mas que o MCP deixa os três acionarem.
  Ainda não tinha mandado a ideia ao Saldanha. (A
  [[Agente revisor de código]] registra a mesma lista de três pessoas,
  decidida em 08/12.)
- msilva: perguntou ao Saldanha sobre a sobreposição com o [[Sentinela]], e
  ele respondeu que é outra coisa; o que quer é a revisão de cada mudança
  que sobe. O agente revisa a mudança de cada commit, não o repositório
  inteiro; o repositório inteiro é a automação.
- msilva: o Saldanha pediu rapidez, porque a cada dia acumula mais dívida
  técnica. Por isso msilva seguiu com o que já existia no fluxo agêntico.
  msilva apresentou o projeto a ele e ouviu que estava bom.
- msilva: os testes esbarram no limite da conta; o Jackson pediu para
  testar de novo e o erro se repetiu.

### Feedback da Gabi: um caminho só

- Gabi: msilva seguiu de novo uma ideia única, sem testar outras, tema que
  os dois já tinham conversado (unverified: qual conversa; a 1:1 de PDI
  [[2026-10-13 Matheus - Gabrielle (PDI)]] é candidata). Pedir rapidez não
  impede testes rápidos em outras frentes.
- Gabi: antes de desenvolver, apresentar mais de um caminho possível. Se o
  Saldanha pedir outro depois de dois ou três dias de desenvolvimento, esse
  tempo se perdeu. O MVP já está feito; o pedido vale sobretudo para a
  automação, que ainda não começou.
- Gabi: ter segunda e terceira opções prontas mostra que msilva não está
  preso a uma ideia e encurta a resposta a um contraponto.
- msilva: o fluxo agêntico foi escolhido para reaproveitar as conexões que
  já existem, com o Slack e com o GitHub (unverified: a transcrição diz
  "Hub"), e não por estar preso a ele; a mesma base aceita outro framework.

### Grafana, PostHog e BigQuery

- Gabi: msilva escreveu a ela que o Grafana "começa em 19", assinatura base
  mais o uso. É o plano Pro de US$ 19/mês da decisão de 2026-09-04. **O
  resumo do Gemini registrou isso como "início em 2019", o que está
  errado.** msilva: o uso deve ficar bem abaixo.
- Gabi: a resposta de msilva focou no que ele configurou no Grafana, e não
  no que a ferramenta pode ou não entregar.
- msilva: os logs do proxy da [[Opta]] já vão todos para o BigQuery, e foi
  por isso que as chaves vazaram, porque quem acessa os logs as vê. O mesmo
  daria para fazer no [[Airtable Proxy]], mas sem painel: para ver um log é
  preciso acesso ao projeto no GCP ou perguntar a um agente. O que se perde
  é o painel de saúde, usado para acompanhar uma migração ao vivo.
- msilva (mensagem lida pela Gabi): o produto de métricas do PostHog guarda
  30 dias; daria para improvisar mandando cada chamada como evento, mas os
  painéis e o alerta teriam de ser refeitos.
- Gabi: consultou a mensagem de msilva (unverified: com quem ou com qual
  assistente) e ouviu que o limite gratuito do PostHog é de 1 milhão de
  eventos por mês, e que só o [[LiveScript]] gera cerca de 400 mil eventos
  de API por mês; jogar o proxy lá pode exigir o plano pago. **O resumo do
  Gemini atribuiu esse limite ao BigQuery, o que está errado.**
- Gabi: o Saldanha quer assinar tudo o que faz sentido, por entender que a
  assinatura corporativa é mais segura, e não só quando uma cota estoura.
  Ele tem sido contra manter ferramenta no plano gratuito. O PostHog também
  está no gratuito.
- Gabi: hoje só o proxy e a Opta usam o Grafana.
- Gabi: o Grafana foi um dos últimos direcionamentos do Luís. Quando ela
  apresentou o PostHog no lugar do LogRocket, ele disse que para algumas
  soluções o Grafana monitoraria melhor, sem que um impedisse o outro. Ela
  não aprofundou na época.

### Futuro do Agent Flow

- msilva: tem dúvida sobre os próximos passos. O Saldanha achou o projeto
  bom, mas o desenho original está distante. msilva vê o projeto como um
  lugar onde o time cria agentes com facilidade, com bons padrões prontos,
  e já tem agentes de exemplo com CrewAI.
- Gabi: explorar alternativas não é jogar fora o que foi feito. É saber se
  a infraestrutura fica e a criação de agentes muda para algo mais simples,
  se a infraestrutura muda, ou se o caminho atual é o certo. Essa resposta
  não existe porque nenhuma outra possibilidade foi explorada.
- Gabi: no teste dela com o CrewAI, criar e personalizar um agente é
  simples; no fluxo atual não é, por causa das regras de negócio escritas
  em detalhe. O objetivo é que qualquer pessoa do time consiga criar e
  alterar agentes, sem depender de uma ou duas.
- Gabi: as análises dos agentes foram travadas em regras. O primeiro
  caminho, com menos regras, nunca foi validado como pior; o time passou
  direto para o segundo.

## Citações

Atribuídas à Gabi pelo conteúdo (ver o aviso de confiança no topo).

- Sobre a tarefa de custo: *"Fecha ela e abre uma outra, senão ela vai ficar
  em andamento, tipo, o mês inteiro."*
- Sobre o caminho único: *"não ficar preso nesse mesmo, numa mesma única
  ideia, numa mesma única solução e tentar, né, abrir, expandir um pouco
  mais para outros caminhos."*
- Sobre o Agent Flow: *"é muito mais nesse sentido de realmente ter
  alternativas pra gente ter segurança do caminho que a gente escolheu e
  menos do que o que foi feito não funciona ou a gente quer jogar fora"*
