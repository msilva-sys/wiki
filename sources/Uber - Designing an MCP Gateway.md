---
type: source
status: stable
updated: 2026-12-22
date: 2026-10-01
aliases: [uber mcp gateway, mcp gateway da uber, omni mcp, code mode da uber]
source: "live WebFetch, sem raw local"
url: "https://www.uber.com/au/en/blog/designing-mcp-gateway/"
tags: [mcp, gateway, registry, livestry, governance, prior-art, agent-flow]
---

# Uber — "MCP Gateway: Uber's AI Agent Infrastructure Platform"

Post do blog de engenharia da Uber, publicado em **2026-10-01**
`(unverified: data e citações vieram do resumo do WebFetch, que passa a
página por um modelo pequeno; conferir no original antes de citar
literalmente)`. Autores: Alok Srivastava, Deepanshu Mehndiratta, Gaurav
Gill, Prashik Sahare, Vaibhav Tayal, Shiven Tripathi, Uday Kiran Medisetty
e Abhishek Bhatia. Lido a pedido de msilva em 2026-12-22, sem raw local,
mesma convenção de [[DORA Metrics Guide]] e
[[How we built our multi-agent research system]].

## O problema que eles tinham

Integrações MCP feitas time a time, sem coordenação: ferramental
inconsistente, infraestrutura duplicada, descoberta ruim e acoplamento a
serviços específicos. A resposta foi um gateway central, que segundo o
post serve hoje **mais de 800 servidores MCP e 5.000 ferramentas**.

## Arquitetura

Um microsserviço com duas partes:

- **MCP Registry (plano de controle).** Catálogo de servidores e
  ferramentas, fonte única de verdade para descoberta, dono e habilitação.
- **Proxy Gateway (plano de dados).** Executa as chamadas em tempo de
  execução: traduz MCP em HTTP, gRPC ou TChannel, encaminha ao serviço e
  converte a resposta de volta. Lê a configuração do plano de controle e
  atualiza o estado em memória em intervalos fixos, sem restart. Cada
  serviço vira um servidor MCP virtual em `/<service-name>/mcp`.

### AutoCrawler, a descoberta automática

Workflow distribuído (Cadence) inscrito no registro de IDL da Uber. Para
cada serviço novo ou schema alterado:

1. cria ou atualiza o servidor MCP correspondente;
2. lê métodos, schemas e documentação do IDL (Protobuf ou Thrift);
3. usa um LLM para gerar descrições de ferramenta melhores para agente;
4. traduz o schema para JSON-RPC 2.0;
5. registra a ferramenta **desabilitada**.

Servidores MCP nativos (framework interno MCPFx) são descobertos por
heartbeat; o crawler chama `listTools` e cria um servidor virtual que
faz proxy para o original.

### Habilitação

Princípio declarado: *"discovery doesn't imply exposure"*. Todo servidor
e toda ferramenta nascem desabilitados. O time dono revisa e ajusta a
definição gerada, aprova o diff de configuração, publica e pode voltar à
versão anterior. O gate é aprovação humana do dono, não eval automático.

### Segurança

Autorização e redação por ferramenta, usando o sistema de controle de
acesso interno, com políticas diferentes conforme o tipo de ator
detectado: pessoa, serviço ou agente. Redação de PII nas respostas vem de
fábrica.

### MCP de terceiros (Jira, Google)

O gateway repassa o token do usuário que chamou e aplica autorização,
rate limiting e redação. Um serviço separado troca esse token interno pela
credencial do terceiro antes de chamar o servidor externo.

## O que quebrou com a escala, e as três extensões

O MCP não tem busca entre servidores: o agente precisa já saber qual
servidor usar, e configurar centenas deles estoura o contexto do modelo.

- **Omni MCP.** Um servidor único de descoberta gradual, com quatro
  ferramentas: `discover_server` (por intenção), `discover_tools`,
  `get_tool_schema` e `invoke_tool`.
- **Response Projection.** O agente pede só os campos que precisa, num
  padrão parecido com GraphQL, e o gateway corta a resposta em tempo de
  execução.
- **Code Mode.** A CLI interna (`aifx mcp list | search | call`) chama o
  gateway sem instalar servidor MCP nenhum. O agente de código encadeia
  comandos e grava a saída em arquivo, lendo só o que precisa. Virou o
  **padrão da empresa** para uso de ferramenta MCP em agentes de código.

## Tese do post

*"Existing APIs are the fastest way to provide tools to an agent."* Nenhum
serviço foi reescrito: o gateway gera a ferramenta a partir do contrato
que já existe. E o trabalho difícil em agente de produção é a *"connective
tissue"*: descoberta, segurança e confiabilidade.

## Relevância pra Livemode

A escala não se compara (800 servidores contra um punhado), então o valor
aqui é o desenho, não a infraestrutura.

- **Registro separado da execução.** Mesma fronteira de
  [[2026-11-23 Separar no LiveStry o registro das interfaces]], chegada de
  forma independente.
- **Nasce desabilitado, dono aprova.** Resposta concreta ao gate de
  qualidade em aberto em [[Desenho de um Skills Registry corporativo]] e
  ao papel do `skill_curator` em
  [[Design Doc — Curadoria de skills pelo LiveAgents]]: na Uber quem julga
  é o dono do serviço, com diff e rollback.
- **Descoberta gradual.** `discover_server`/`discover_tools`/
  `get_tool_schema`/`invoke_tool` é o par `search_skills`/`load_skill` do
  LiveStry com mais dois degraus. O post não diz como o agente é levado a
  chamar `discover_server`, que é o problema de trigger daquela página.
- **Code Mode.** Uma CLI é mais portável entre harnesses que hook ou
  `instructions` do servidor. Alternativa não considerada no LiveStry.
- **Response Projection.** Versão sistemática do que
  [[2026-08-28 Remover list_issues do toolset de chat do A10]] resolveu
  caso a caso.
- **Identidade por ator.** Contraste com a chave única do [[Opta MCP]] e
  reforço da proposta de login nominal via [[LiveAuth]].
- **Fragmentação antes do gateway.** O retrato inicial da Uber é o do
  [[Mapeamento dos fluxos do n8n]]: fluxos expostos como ferramenta MCP
  sem registro central nem dono declarado.

A aplicação desse desenho à Livemode está sendo pensada em
[[Registro de servidores MCP da Livemode]].

## Perguntas abertas

- O post não traz número de custo, latência ou taxa de erro do gateway.
- Não explica como o Omni MCP é acionado pelo modelo (instrução fixa?
  único servidor configurado?).
- Não diz quanto das 5.000 ferramentas está de fato habilitado.
