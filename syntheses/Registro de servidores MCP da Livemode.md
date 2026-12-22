---
type: synthesis
status: active
updated: 2026-12-22
date: 2026-12-22
aliases: [registro de mcps, mcp registry, gateway de mcp da livemode, porta única de mcp]
tags: [mcp, registry, gateway, livestry, liveauth, opta, governance]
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

## Em aberto

- O registro mora no LiveStry ou em serviço próprio?
- Como a porta única obtém credencial para o servidor de destino.
- O servidor MCP do proxy: não achei no repositório `proxy` em 2026-12-22
  `(unverified: pode estar em outra branch ou só no plano)`.
- Primeiro passo mais barato proposto, não aceito ainda: só o catálogo
  (servidores cadastrados e suas ferramentas), sem a porta única.

## Relacionado

- [[Uber - Designing an MCP Gateway]]
- [[Desenho de um Skills Registry corporativo]]
- [[LiveAuth]]
- [[Opta MCP]]
- [[Airtable Proxy]]
- [[Mapeamento dos fluxos do n8n]]
