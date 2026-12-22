---
type: synthesis
status: active
updated: 2026-12-22
date: 2026-12-22
aliases: [registro de mcps, mcp registry, gateway de mcp da livemode, porta única de mcp, poc de apis via mcp, expor apis via mcp]
tags: [mcp, registry, gateway, livestry, liveauth, opta, livescript, governance]
---

# Registro de servidores MCP da Livemode

## A pergunta

Como aplicar na Livemode, em escala menor, o desenho de
[[Uber - Designing an MCP Gateway]]: um registro central de servidores MCP
em que um servidor novo entra de forma automática e as pessoas usam todos
pelos seus agentes. Levantada por msilva em chat em 2026-12-22, logo depois
do ingest do artigo. Motivo: já há MCPs em implementação ([[Opta MCP]], o
do [[Airtable Proxy]]) e previsão de outros.

Estado: **direção em discussão, nada decidido nem rastreado no Linear.**
No mesmo dia msilva pediu um estudo de POC com um objetivo que muda parte
do desenho abaixo: ver § Estudo para a POC.

## Desenho em quatro peças

1. **Descoberta.** O registro fica sabendo do servidor, pergunta a ele
   quais ferramentas oferece (`listTools`) e repete a consulta
   periodicamente.
2. **Habilitação.** O servidor entra desligado. O dono revisa as
   descrições e liga. Mesma regra da Uber; cabe na governança por
   diretoria que o LiveStry já aplica às skills.
3. **Porta única.** A pessoa conecta um só endereço no Claude e, por ele,
   o agente descobre os servidores liberados para ela, lê as ferramentas e
   chama. Peso extra aqui: no plano Team/Enterprise do Claude só o Owner
   cadastra conector (ver [[Desenho de um Skills Registry corporativo]],
   verificação por ferramenta de 2026-10-27), então hoje cada servidor novo
   depende dessa pessoa.
4. **Registro de uso.** Cada chamada passa pela porta com o nome de quem
   fez. É a atribuição que falta no [[Opta MCP]].

**Fora do desenho:** gerar ferramenta automaticamente a partir de API
interna (o AutoCrawler da Uber). Eles têm milhares de serviços com contrato
formal; a Livemode tem meia dúzia de servidores escritos à mão.

> **Correção 2026-12-22.** Isto deixou de valer horas depois. O objetivo
> que msilva deu para a POC é justamente expor API existente sem escrever
> servidor. O que continua fora é a varredura automática de serviços; a
> ferramenta passa a nascer de uma descrição escrita e aprovada pelo dono.
> Ver § Estudo para a POC.

## Onde construir

Recomendação: o registro mora no LiveStry, como segundo catálogo ao lado
do de skills. Ele já tem login pelo [[LiveAuth]], recorte por diretoria,
registro de uso e a fronteira de
[[2026-11-23 Separar no LiveStry o registro das interfaces]]. A alternativa
é um serviço novo, que repetiria tudo isso. Risco: o LiveStry acumular
papéis demais; a decisão de 2026-11-23 é o que contém isso. Não decidido.

## Como o registro descobre um servidor — três opções

Critério de msilva que pesou: **usar o LiveAuth como central de descoberta
adiciona escopo à ideia original dele**, que é identidade e autorização.

| | Cadastro pela skill | LiveAuth como fonte | Varredura de `*.livemode.space` |
|---|---|---|---|
| Acha servidor sem ninguém avisar | Não | Só os protegidos por ele | Só os que estão no domínio |
| Cobre os servidores de hoje | Todos | Sem o Opta | Sem o LiveStry e sem o Opta |
| Sabe quem é o dono | Sim | Parcial | Não |
| Depende de outro time | Não | Não | Sim, do TI |
| Muda outro sistema | Não | Sim, o LiveAuth | Não |

**Cadastro pela skill (recomendado).** O dono informa endereço e
diretoria; o registro busca as ferramentas sozinho. A skill que já protege
o servidor (`liveauth-protect-mcp`) faz esse passo junto, então para quem
constrói continua automático, e para os sistemas são dois cadastros
independentes. Custo: servidor criado fora do processo não aparece. Aceito,
porque aparecer para os agentes vira ato deliberado do dono, coerente com
nascer desligado.

**LiveAuth como fonte.** Tem o melhor dado: cada app parceiro guarda o
`resource`, o endereço exato do servidor MCP
(`liveauth/src/adapters/firestore.ts:208`, lido em 2026-12-22). Problemas:
o cadastro ganha um segundo significado (um app de teste viraria
candidato), o LiveAuth precisaria expor a lista de apps a outro sistema, e
ele não enxerga o Opta, que usa chave própria.

**Varredura do domínio.** A mais próxima da Uber e a única que acharia um
servidor que ninguém declarou. Três fatos contra, lidos nos repositórios em
2026-12-22:

- O DNS de `livemode.space` é do TI, em outra conta da Cloudflare
  (comentário em `liveagents/apps/pages/wrangler.jsonc`).
- Nem todo servidor está no domínio: o LiveStry ainda roda em
  `workers.dev`, esperando `livestry.livemode.space`
  (`livemode-livestry/wrangler.jsonc`). O Opta MCP roda no Cloud Run
  `(unverified: não achei endereço livemode.space para ele; conferir a URL
  do conector)`.
- Achar um endereço não diz o que ele é nem de quem é.

**Combinação proposta.** Cadastro pela skill como entrada. Varredura só
mais adiante, como conferência periódica com um papel: avisar quando há
servidor no ar fora do registro.

## Onde está o trabalho de verdade

- **Identidade na travessia.** O LiveAuth emite cada credencial para um
  servidor específico (`audience` igual ao `resource`). A porta única
  recebe a credencial da pessoa e precisa de outra para chamar o destino.
  A Uber resolve com um serviço de troca de credencial. É o item que pede
  desenho e aprovação antes de codar.
- **Opta.** Para entrar no registro precisa antes do login nominal
  proposto em 2026-11-30 ([[Opta MCP]] § Autenticação). Deixa de ser
  melhoria isolada e vira pré-requisito.
- **Acionamento.** O artigo não diz como o modelo é levado a consultar a
  descoberta. A saída do LiveStry (catálogo nas `instructions` e na
  descrição da tool) serve aqui.

## Estudo para a POC (2026-12-22)

Pedido de msilva em chat, depois de registrar esta página: um estudo de
como fazer uma POC, avaliando as peças atuais sem se prender a elas. O
objetivo, nas palavras dele: "conseguirmos adicionar e expor apis via MCP
sem precisar de trabalho de ajuste em apis existentes".

Entregue como página HTML fora do vault (`poc-apis-via-mcp.html`, na pasta
de documentos do Mac, `~/www/work/livemode/documents/`). É proposta em
estudo: nada decidido, nada no Linear.

**O que o estudo propõe.**

- Das seis partes do trabalho de expor uma API, três são iguais para todas
  e ficam na porta única (credencial, quem pede, registro de uso). As
  outras três mudam a cada API (o que o modelo lê, a tradução em chamada, o
  corte da resposta) e iriam num arquivo de descrição em OpenAPI, só com as
  consultas escolhidas, mais poucas anotações (dono, quem pode usar, chave,
  campos devolvidos).
- Porta única num serviço novo e pequeno, copiando o esqueleto do LiveStry,
  e não dentro dele nem do LiveAuth. Difere de § Onde construir só no
  alcance: vale para a POC, para ela ser descartável. Onde o registro mora
  depois segue em aberto.
- Primeiro alvo: a [[Opta API]], comparando a versão por descrição com o
  [[Opta MCP]] escrito à mão nas 30 perguntas de exemplo da documentação
  (17 marcadas como testadas ao vivo em 2026-10-02).
- Segundo alvo, acrescentado por msilva no mesmo dia, depois de ler o
  estudo: "nessa POC deveríamos comparar uma api que não tem MCP também -
  como o livescript". O [[LiveScript]] entra como o caso sem conector:
  mede o custo de sair do zero, com perguntas combinadas antes com o dono,
  já que não há conector para comparar. Substitui a candidata anterior a
  segunda API (Matriz de Eventos pelo proxy).
- Testar duas formas de mostrar as ferramentas com a mesma descrição: uma
  ferramenta por consulta, e o conjunto fixo de buscar e chamar (o Omni MCP
  da Uber).
- Condição para uma API entrar sem ajuste: já aceitar chave de sistema.
- Critérios de sucesso e esforço (palpite de uma semana) são proposta
  minha, sem histórico, à espera da leitura de msilva.

**O que muda em § Onde está o trabalho de verdade.** Para API com chave de
sistema, a travessia de identidade sai do caminho da POC: a porta chama a
API com uma chave própria, como o Opta MCP já faz, e o nome da pessoa fica
no registro da porta. O login nominal no Opta MCP deixa de ser
pré-requisito para os dados da Opta saírem pela porta. A troca de
credencial continua sendo o problema para pôr outro servidor MCP atrás
dela, que ficou fora da POC.

**Verificado no código em 2026-12-22** (branches `main` locais):

- `opta/opta-api/main.py`: FastAPI com a publicação do OpenAPI desligada
  (`docs_url`, `redoc_url` e `openapi_url` em `None`). `X-API-Key` em todas
  as rotas `/v1/`. Registro de uso por requisição, com o final da chave
  (`lib/logger.py`). O MCP de chaves (PRO-1922) já está montado em `/mcp`
  (`lib/mcp_keys.py`): só mostra ferramenta a quem está em
  `MCP_ADMIN_EMAILS` e espera o login do LiveAuth (PRO-1934).
- `opta/opta-mcp/lib/opta.ts`: o conector chama a API com chave própria
  (`OPTA_API_KEY`). `server.ts` ainda aceita a senha única
  (`MCP_AUTH_KEY`) por Bearer ou `?key=`.
- `liveauth/src/oauth/mcpAuthProvider.ts`: o token leva e-mail (`sub`),
  `aud` igual ao `resource` e `diretoria`. O grupo (`requiredGroup`) é por
  app, conferido na emissão e na renovação. Não há `client_credentials`
  nem troca de token em `src/`. Consequência: permissão por API atrás de
  uma porta única não sai do LiveAuth; teria de ficar na descrição.
- `liveagents`, `packages/core/src/core/infra/auth_gate.py`: a API só
  reconhece o cookie de sessão de uma pessoa. Sem chave de sistema, não
  serve de alvo sem ajuste.
- `proxy/README.md`: chave por app em `Authorization: Bearer`.
- `livescript` (`livemode-roteiros-nextjs`, `origin/main` em `90f9e53`, de
  2026-12-15): 36 rotas em `app/api`. Só 2 aceitam chave de sistema, as de
  `/api/integrations/*` (PRD-032, LIVESCRIPT-9, no `main` desde
  2026-06-02): `GET config/types` e
  `POST matriz/{idMatriz}/script/lines`, esta com filtro `types` e
  projeção `fields`, só leitura por desenho. A chave é uma só
  (`INTEGRATION_API_KEY`, header `x-api-key`,
  `lib/utils/with-integration-api.ts`). 33 rotas pedem token do Firebase e
  e-mail `@livemode.com` (`with-api.ts`, direto ou por
  `with-history-logging.ts`); 1 é de cron, com `CRON_SECRET`. Não há
  servidor MCP nem OpenAPI no repositório. O PRD-032 (status Draft, dono
  Luis Fernandez) diz que o primeiro consumidor é o app de comprovação de
  entregas comerciais, prevê chave por consumidor "if more consumers
  appear" e deixa fora rate limit e medição de uso. Trocar a chave é mudar
  a variável na Vercel e republicar. A doc do repositório cita produção em
  `roteiros.livemode.space`. O repositório responde também como
  `livemode-org/livemode-roteiros-nextjs`; o remoto local ainda aponta
  para `tech-livemode/`.

**O que o LiveScript põe à prova** (leitura minha do código acima):

- Chave única. Sem ajuste, a porta usaria a mesma chave do app de
  comprovação, o que pede o aceite do dono. Chave própria é o caminho que
  o PRD prevê e já é ajuste na API. É o primeiro ponto em que "sem ajuste"
  encontra um teto.
- A consulta de roteiro só aceita o identificador do evento na Matriz. As
  rotas que buscam evento por nome ou data pedem login de pessoa.
- A consulta de leitura é um `POST`. A porta não pode separar leitura de
  escrita pelo método; a descrição precisa dizer.

**Verificado fora em 2026-12-22** (WebFetch):

- Especificação de autorização do MCP, versão 2026-07-28: o servidor "MUST
  NOT pass through the token it received from the MCP client".
- Central de ajuda do Claude: em plano Team só Owner e Primary Owner
  adicionam conector customizado; cada membro conecta depois.
- Issue 1182 de `anthropics/claude-ai-mcp`, aberta em 2026-10-24: Claude
  Desktop e claude.ai guardam a lista de ferramentas da primeira conexão e
  só reconectar atualiza. Sem resposta visível da Anthropic. O Claude Code
  atualiza, segundo o relato.
- Lido na documentação, não testado por nós: agentgateway (OpenAPI vira
  ferramenta, uma por `operationId`), Stripe MCP (quatro ferramentas
  genéricas de API), Cloudflare Code Mode (duas).

## Em aberto

- O registro mora no LiveStry ou em serviço próprio?
- Como a porta única obtém credencial para o servidor de destino.
- O servidor MCP do proxy: não achei no repositório `proxy` em 2026-12-22
  `(unverified: pode estar em outra branch ou só no plano)`. Busca no
  Linear no mesmo dia também não achou item.
- Primeiro passo mais barato proposto, não aceito ainda: só o catálogo
  (servidores cadastrados e suas ferramentas), sem a porta única.
- Ordem entre a POC e a reescrita do conector da Opta em Python prevista
  no design doc da PRO-1892 (rascunho de 2026-12-17): se a POC vier antes,
  pode poupar a reescrita.
- Qual chave a porta usa no LiveScript: a única que existe, com o aceite
  do dono, ou uma própria, que já é ajuste na API.
- Como achar o evento no LiveScript sem o identificador da Matriz. A
  consulta à Matriz de Eventos pelo [[Airtable Proxy]], no lugar do fluxo
  do n8n ([[Mapeamento dos fluxos do n8n]]), resolveria e seria a terceira
  API. Não conferido se a base da Matriz já é atendida pelo proxy.

## Relacionado

- [[Uber - Designing an MCP Gateway]]
- [[Desenho de um Skills Registry corporativo]]
- [[LiveAuth]]
- [[Opta MCP]]
- [[Opta API]]
- [[LiveScript]]
- [[Airtable Proxy]]
- [[Mapeamento dos fluxos do n8n]]
