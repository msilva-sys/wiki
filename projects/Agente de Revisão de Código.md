---
type: project
status: draft
updated: 2026-12-16
aliases: [agente de segurança, agente de vulnerabilidades, code review agent]
tags: [agents, seguranca, github, code-review]
---

# Agente de Revisão de Código

MVP de um agente que **revisa código e encontra vulnerabilidades** nos
repositórios da organização `livemode-org` no GitHub. Pedido de
[[Thiago Saldanha]] a msilva na 1:1 de 2026-12-02
([[2026-12-02 1-1 Matheus - Thiago]]), relatado por msilva em 2026-12-03.

**Não faz parte do [[Agent Flow]].** Não é um dos 14 agentes do catálogo nem
um dos 4 a que msilva reduziu a visão em 2026-10-01; msilva confirma
(2026-12-03) que é agente novo e separado. ~~O Agent Flow segue parado à espera
do plano do CTO.~~ **Corrigido no lint de 2026-12-10:** separado do catálogo, mas
desde 2026-12-04 o revisor é um agente do LiveAgents e roda no repositório do
Agent Flow (`livemode-fluxo-agentico`), que está ativo; ver
[[Agente revisor de código]].

## Estado

> [!note] Desatualizado desde 2026-12-04
> O desenho, as decisões e o andamento vivem em
> [[Agente revisor de código]] (issue-mãe `PRO-1800`). Em 2026-12-08 msilva
> relatou à Gabi que a parte que recebe o aviso do GitHub e roda o agente
> numa máquina isolada já está desenvolvida, e que faltam os critérios do
> Saldanha — ver [[2026-12-08 1-1 Matheus - Gabrielle]]. Em 2026-12-16 a Gabi
> disse que o Saldanha quer os agentes de segurança como prioridade do início
> de 2027 ([[2026-12-16 PDI Matheus - Gabrielle]]). O texto abaixo é o
> retrato de 2026-12-03.

Só o pedido existe. Sem prazo, sem issue no Linear, sem desenho, sem código.
Entra **por cima** dos combinados de dezembro, sem substituir nenhum
(msilva, 2026-12-03); o conflito de capacidade vai ao Papo de Projetos de
2026-12-03.

## Perguntas em aberto

> [!note] Respondidas em [[Agente revisor de código]] (lint de 2026-12-10)
> As seis perguntas abaixo foram respondidas no design doc entre 2026-12-04 e
> 2026-12-09: prazo e MVP, escopo (amostra na POC), modo de execução, o que
> conta como problema (funcionamento e exposição de dado, não só
> vulnerabilidade), construir ou montar, e destino dos achados. Ficam aqui
> como retrato de 2026-12-03.

- **Prazo e o que conta como MVP** — nada foi relatado.
- **Escopo**: todos os repos da `livemode-org` ou um recorte; quais
  linguagens.
- **Modo de execução**: revisão de PR em CI, varredura periódica do repo
  inteiro, ou sob demanda.
- **O que conta como vulnerabilidade**: segredo no código, dependência com
  CVE, padrão inseguro (injeção, auth), configuração exposta. Cada um pede
  ferramenta diferente.
- **Construir ou montar**: GitHub já oferece varredura de segredos,
  Dependabot e CodeQL; Claude Code tem revisão de segurança nativa. Se o
  MVP for orquestrar o que já existe, é outro tamanho de trabalho (unverified:
  não conferido quais desses recursos estão ativos na `livemode-org`).
- **Para onde vão os achados**: issue no Linear, comentário no PR, relatório.

## Contexto

O Nível 1 da [[Opta]] (P-PRO-31), combinado com o próprio Thiago em
2026-11-30, já tinha "senhas expostas a gente de fora" entre os eixos — e a
wiki registra credenciais em texto claro na Opta (chave `service_role`,
segredo do contrato no n8n). Leitura não confirmada: o pedido amplia essa
preocupação para a org inteira. Ver [[2026-12-02 1-1 Matheus - Thiago]]
§ Leitura.
