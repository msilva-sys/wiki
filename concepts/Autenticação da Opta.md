---
type: concept
status: active
updated: 2026-12-10
aliases: [auth da opta, oauth da opta, token da opta, autenticação da stats perform, outlet e secret]
tags: [opta, credencial, oauth]
---

# Autenticação da Opta

Como a Stats Perform autentica quem consome os feeds da [[Opta]]. A credencial do
contrato não acompanha as consultas: ela serve só para pedir um **token
temporário**, e é o token que vai em cada consulta.

> [!note] Fontes
> - E-mail de Ignacio Danza (Technical Success Manager da Stats Perform) de
>   2026-12-10, na conversa "CazeTV Technical support - API Keys" do Gmail de
>   msilva. Sem cópia em `raw/`.
> - Código do fluxo [[Atualizador do Token Opta]], lido em 2026-10-26 e em
>   2026-12-03 (notas da `PRO-1112`).
> - Testes de 2026-12-03, registrados na `PRO-1112`.
> - Código de `opta-api/main.py` e `opta-mcp/lib/opta.ts`, lido em 2026-12-10.
>
> A documentação oficial é o artigo `KB0015510` em
> `statsperform.service-now.com`. Ele exige login no portal de suporte e **não
> foi lido** (2026-12-10).

## As peças

| Como chamamos | Nome do fornecedor | Papel |
| --- | --- | --- |
| outlet | API key (outlet key) | Identifica o contrato. Vai na URL do pedido de token e na URL de cada feed |
| segredo | secret key | Entra só no cálculo do hash. Não trafega |
| token | access token | Opaco (não é JWT), temporário. É o que autoriza cada consulta |

O contrato da LiveMode tem **uma API key e duas secret keys**, segundo João Pedro
Dobes, gerente de contas da Stats Perform no Brasil (e-mail de 2026-12-09).
As secret keys continuam valendo até serem trocadas, o que inclui o período em
que a API key nova já existe (msilva em 2026-12-10, citando o suporte da Stats
Perform; sem registro escrito na conversa de e-mail).

> [!warning] Correção 2026-12-10 — a conta já tem duas API keys
> Ignacio Danza informou, por e-mail de 2026-12-10 (14:35 UTC), que a conta já
> tem uma **segunda API key**, diferente da que usamos, e perguntou se cria uma
> terceira. Ninguém do lado da LiveMode sabia dela. Quem a tem e se está em uso
> é desconhecido. Ela não aparece nos repositórios `opta-api`, `opta-mcp` e
> `livemode-opta-docs` (busca de 2026-12-10); os fluxos do n8n não foram
> conferidos. O fornecedor identifica cada key pelos três primeiros caracteres;
> os das duas estão na conversa de e-mail.

Nenhum valor de outlet, segredo ou token está neste wiki. Onde ficam: ver
"Como a LiveMode usa hoje", abaixo.

## Passo 1: pedir o token

O que o fornecedor disse (2026-12-10): a API key e o segredo entram num `POST`,
junto com o horário do pedido, combinados numa função de hash, e a resposta traz
o token.

O que o código do [[Atualizador do Token Opta]] faz, e funciona em produção:

```
hash = SHA-512( outlet + timestamp_ms + segredo )

POST https://oauth.performgroup.com/oauth/token/{outlet}?_fmt=json&_rt=b
  Authorization: Basic <hash>
  Timestamp: <timestamp_ms>
  corpo: grant_type=client_credentials&scope=b2b-feeds-auth

resposta: { "access_token": "<token>", ... }
```

O horário entra duas vezes, no hash e no cabeçalho `Timestamp`, e precisa ser o
mesmo valor nos dois.

## Passo 2: usar o token

```
GET https://api.performfeeds.com/soccerdata/{feed}/{outlet}?_rt=b&_fmt=json
  Authorization: Bearer <token>
```

Visto no código: o [[Opta MCP]] monta essa URL com o outlet fixo; a [[Opta API]]
repassa o caminho que o cliente pediu e acrescenta o cabeçalho `Authorization`.

**O outlet é a API key, e vai na URL de quem consome.** Cada cliente da
[[Opta API]] escreve o outlet no caminho do pedido, e o site de docs o publica
nos exemplos: em 2026-12-10 o valor atual aparecia 33 vezes em 21 arquivos dos
três repositórios. Trocar a API key muda a URL de todo consumidor, a menos que a
API passe a reescrever esse trecho do caminho. (unverified: se um token pedido
com a key nova aceita a key antiga na URL. Confirmaria perguntar ao fornecedor
ou testar com as duas keys ativas.)

## Validade e renovação

- **O token vale 8 horas** (fornecedor, 2026-12-10). Bate com o teste de
  2026-12-03: tokens de 1,2 h e 5,2 h respondiam `200`; os de 9,2 h em diante,
  `401`.
- **Token vencido responde `401`.**
- **Não existe código de renovação.** Quando o token vence, pede-se outro com
  outlet e segredo (2026-12-03).
- **Descartar uma API key não derruba os tokens já pedidos com ela.** Eles
  valem até completar as 8 horas (Ignacio Danza, e-mail de 2026-12-10). Quem
  ainda usa a key antiga só para de funcionar na renovação seguinte.
- **Um token novo não derruba o anterior.** Testado com dois tokens válidos ao
  mesmo tempo (2026-12-03); com três ou mais, não.
- (unverified: o campo `expires_in` da resposta do passo 1. Nenhum código nosso
  o lê. Confirmaria imprimir a resposta uma vez, sem o token.)

> [!warning] Correção 2026-12-10
> [[Atualizador do Token Opta]] estimava a validade "entre ~12 e ~20 horas", pela
> falha de 2026-10-22. A estimativa estava errada: a falha só mostrava que um
> token de 12,6 h já não valia. O valor é 8 horas.

## Como a LiveMode usa hoje

O [[Atualizador do Token Opta]] faz o passo 1 a cada 4 horas e grava o token em
`data-analytics-422617.bronze_layer.opta_chaves_api`. A [[Opta API]] lê a linha
mais recente a cada pedido, o [[Opta MCP]] guarda por 5 minutos, e nove fluxos
do n8n leem a mesma tabela. Com token de 8 horas renovado a cada 4, uma
renovação perdida não derruba ninguém; duas seguidas derrubam todos.

O outlet e o segredo estão em texto em sete fluxos do n8n (lista na `PRO-1112`)
e fora do n8n (item 23 da tabela de riscos em [[Opta]]). A `PRO-1112` leva o
passo 1 para dentro da [[Opta API]], com outlet e segredo no Secret Manager.

## Troca da credencial

Em andamento com o fornecedor desde 2026-12-09, na `PRO-1230`. Caminho proposto
por eles: criar uma segunda API key mantendo as duas secret keys; depois que a
LiveMode passar para a key nova, descartar a antiga e trocar as secret keys uma
de cada vez.

Em 2026-12-10 msilva pediu a geração da segunda API key. O fornecedor pediu os
três primeiros caracteres da API key atual, para confirmar a conta (enviados
por msilva no mesmo dia, 14:19 UTC), e respondeu
que as duas API keys podem ficar ativas lado a lado pelo tempo que for preciso
(Ignacio Danza, e-mail de 2026-12-10). Depois de saber que a conta já tinha uma segunda API key, msilva pediu
uma **terceira** (15:24 UTC), avisou que o plano é trocar todas as credenciais
antigas e usar só a nova, e perguntou se o fornecedor tem dados de uso das duas
keys existentes. A key nova ainda não foi entregue e nada foi revogado.

## Em aberto

- Quem tem a segunda API key da conta, quando foi criada e se está em uso.
- Um token pedido com a API key nova funciona com a key antiga na URL do feed?
- Ler o artigo `KB0015510` e conferir o passo 1 contra ele.
- (unverified: o terceiro segredo do item 23 de [[Opta]], que não foi achado em
  lugar nenhum, pode ser a segunda secret key do contrato. Confirmaria comparar
  os últimos caracteres com o fornecedor.)
