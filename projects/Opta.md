---
type: project
status: active
updated: 2026-12-16
aliases: [opta]
tags: [opta, transição, n8n]
---

# Opta

Integração interna com a **Opta**, fornecedor externo de dados estatísticos
de futebol (muito usado pelo time de conteúdo, e conhecido fora da empresa —
é o "supercomputador" citado por comentaristas esportivos). Compartilhado
por Matheus e [[Luís Fernandez]] enquanto ele estiver presente na empresa
([[2026-10-07 Divisão de projetos na transição de Luís]]) — Matheus como
guardião técnico e revisor de PR. Detalhado em
[[2026-10-09 Opta - O que é isso]].

## Histórico de ownership

Nenhum dono formal/único até hoje. [[Pessanha]] começou a assumir a
responsabilidade antes de Luís entrar na empresa (já tinha saído quando
Luís chegou). [[Pedro Alves]] (também ligado ao [[Orca (CDE)]]) virou o
dono informal — conhecia bem o sistema, era procurado por quem tinha
dúvida.

> [!warning] Correção 2026-10-16 — quem construiu foi o Peçanha
> Luís atribuiu a construção da Opta API e do Opta MCP a [[Pedro Alves]].
> Os repos dizem outra coisa: todo commit inicial de `opta-api`, `opta-mcp`
> e `goal-webhook` é de `ppecanha`/`pedrompecanha`, e Pedro Peçanha
> anunciou a API no `#general` em 2026-05-11 e o [[Golzinho]] em
> 2025-10-03. O papel de Pedro Alves como **dono informal** (quem era
> procurado, quem conhecia o sistema) não é contraditado — só a autoria.
> Consequência prática: o autor das quatro peças saiu e não está acessível
> (msilva, 2026-10-16), e Luís, o único que ainda carregava contexto, está
> de saída.

[[Vini]] aprendeu bastante durante a Copa, perto do Pedro. Quem hoje é o
responsável interno pelo **contrato comercial** com a Opta não é conhecido —
pergunta em aberto, Luís ia levar a [[Carolina Bezerra]] e possivelmente
[[Gabrielle Ferreira]]. **Respondido em 2026-12-03**: quem fechou o contrato
foi o Biar (fora até 2026-12-23), e a Carol está alinhada com ele
([[Gabrielle Ferreira]], DM de Slack). A Gabi conseguiu os termos — ver
§ Termos do contrato.

**2026-11-30**: o Nível 1 do projeto de manutenção no Linear (P-PRO-31, 12
issues: acesso, medição de uso e senhas expostas a gente de fora) vira
prioridade de msilva para a primeira semana de dezembro, pedido da Gabi e
combinado com Yasmin, [[Thiago Saldanha]] e Carol (DM, 30/11). msilva:
"todas as issues do milestone 1 são minhas, aparentemente" — no Linear a
maioria segue sem responsável e a PRO-685 está com o Luís. Ver
[[2026-11-30 Combinados de dezembro (prep)]].

**2026-12-02**: [[Thiago Saldanha]] pede a msilva um relatório de adoção e
telemetria de **todos** os projetos dele, não só da Opta — amplia o eixo de
medição de uso do Nível 1. Se é a mesma entrega ampliada ou duas que se
sobrepõem, está em aberto. Ver [[2026-12-02 1-1 Matheus - Thiago]].

**2026-12-16**: [[Gabrielle Ferreira]] vê msilva como dono de fato do
projeto, depois que ele pegou as dívidas técnicas, com a outra pessoa em
outras frentes (unverified: [[Yasmin Macedo]]; a transcrição diz "as
minas"). Pede que ela não perca de vista o que mudou. msilva mandou a ela um
aviso das mudanças na semana de 07/12. Ver
[[2026-12-16 PDI Matheus - Gabrielle]].

## Arquitetura — três repos, quatro peças

> [!note] Verificado no código em 2026-10-16
> O relato de Luís em [[2026-10-09 Opta - O que é isso]] descreve três
> projetos. A leitura dos repos mostra uma quarta peça que ninguém citou: o
> banco de gols e partidas do [[Golzinho]], que nasceu sete meses antes da
> API e que ela apenas expõe.

- **[[Opta API]]** — proxy dos feeds da Opta **e** leitura do banco do
  [[Golzinho]] (`/ourGoals`, `/ourMatches`, WebSocket). Duas naturezas no
  mesmo serviço, unidas só pela `X-API-Key`. Não confirmado se o proxy
  cobre todos os endpoints licenciados.
- **[[Opta MCP]]** — seis ferramentas pro Claude, edição corrente de 18
  competições, chave única compartilhada.
- **Opta Docs** — repo `livemode-opta-docs`, Astro Starlight na Vercel com
  login Google. Documentação gerada por Luís via Claude, autenticada (não
  exposta fora da empresa). Mistura orientação de uso (como integrar, lista
  de competições disponíveis) com uma seção de operação interna (como
  adicionar competição, gestão de chave) que não deveria ser pública —
  ainda sem solução de separação.
- **[[Golzinho]]** — o produtor dos dados próprios: o fluxo n8n
  `[GOLZINHO] Upload de Gols da Opta`, que pergunta à Opta a cada 30s e faz
  upsert em `matches`/`goals`. Identificado em 2026-10-19; é a única peça que
  não vive em repositório. Ver [[Quem escreve nas tabelas goals e matches]].

- **[[Atualizador do Token Opta]]** — fluxo n8n que renova o token da Opta a cada
  4h e grava em `opta_chaves_api`. Identificado em 2026-10-26; é a peça de que as
  outras quatro dependem, e também não vive em repositório.

Luís já cogitou unificar os três repos num monorepo; não chegou a fazer —
hoje é incômodo trabalhar com Claude Code cruzando os três.

### Como a credencial circula (verificado 2026-10-26)

```
                        a cada 4h
n8n: [OPTA] Atualizador ──────────► BigQuery data-analytics-422617
  (segredo do contrato               bronze_layer.opta_chaves_api
   em texto claro no código)         (key = bearer token, insert_ts)
                                              │ SELECT key … ORDER BY insert_ts DESC LIMIT 1
              ┌───────────────────────────────┼───────────────────────────────┐
              ▼                               ▼                               ▼
         Opta API                         Opta MCP                  n8n: [GOLZINHO]
  SA opta-api@ (JSON na env)      JSON na env ou ADC, cache 5min    SA n8n-bigquery
              │                               │                               │
              └──────────────► api.performfeeds.com ◄─────────────────────────┘
                              (Authorization: Bearer <token>)
```

O que fica no BigQuery é um **token derivado, de vida curta**, não a credencial do
contrato. A credencial de verdade (outlet + segredo) está no nó `Code` do
[[Atualizador do Token Opta]]. Se o Atualizador para, os três consumidores caem
juntos algumas horas depois. Foi o que aconteceu em
[[Por que as automações da Opta pararam em 2026-10-22]].

### Onde cada peça roda (verificado 2026-10-26)

| Peça | Onde | Revisão / estado |
| --- | --- | --- |
| [[Opta API]] | Cloud Run, projeto `n8n-automation-hub-448718`, `southamerica-east1` **e** `us-east4` | `opta-api-00010-plr` e `opta-api-00007-bt8`, ambas de 2026-10-20 |
| [[Opta MCP]] | Cloud Run, mesmo projeto, `southamerica-east1` | `opta-mcp-00013-blc`, de 2026-10-19 |
| Token, log de auditoria, SAs | Projeto `data-analytics-422617` | — |
| Atualizador, [[Golzinho]] e demais fluxos `[OPTA]` | n8n (contas `tech@`/`projetos@`) | — |

Acesso: a conta pessoal de msilva não lê logs em nenhum dos dois projetos GCP
(`PRO-1213`, aberta em 2026-10-26). A leitura feita naquele dia usou
`tech@livemode.com`.

## Contrato e chave de API

Contrato não é barato; mudar o escopo (ex: licenciar uma nova competição,
tipo La Liga) é renegociação de contrato, não um simples gerar-de-chave —
valores citados perto de R$150.000, contratos de longo prazo. A empresa usa
**uma única chave de API compartilhada por todo mundo** (ao contrário das
chaves de agente, individuais e revogáveis) — comparada por Luís a "escova
de dente compartilhada." Plano verbal de rotação (não implementado): avisar
a empresa toda, ~30 dias pra migrar pra chave nova, ~60 dias depois desligar
a antiga.

**Credencial hoje é buscada direto do BigQuery, não é secret do GCP** —
mesma classe de dívida que o [[Airtable Proxy]] já resolveu, apontada por
Luís como "um problema" real.

> [!warning] Correção 2026-10-26 — o que está no BigQuery é um token de 4h
> O que fica em `opta_chaves_api` não é a credencial do contrato: é um bearer
> token OAuth (`client_credentials`), renovado a cada 4h pelo
> [[Atualizador do Token Opta]]. A credencial do contrato (outlet + segredo)
> fica **em texto claro no código** desse fluxo n8n, o que é pior do que o
> BigQuery. "Rotacionar a chave" tem então duas leituras: a chave de cliente da
> [[Opta API]] (o plano verbal acima) ou o segredo do contrato com a Opta (que
> exige a Opta).

### Termos do contrato (2026-12-03)

Fonte: [[Gabrielle Ferreira]], DM de Slack com msilva em 2026-12-03, lendo os
documentos do contrato. msilva não leu o contrato. A pasta de contratos tem os
work orders da CazéTV com a Perform Content Brasil e o aditivo de
setembro/2026; nenhum fixa limite, excedente ou armazenamento, todos remetem ao
**MLA online da Stats Perform**, que não está na pasta. Vale o MLA de
dezembro/2025, aplicável ao work order vigente (desde 2026-01-01, 36 meses).
Pelo preâmbulo, o work order prevalece em conflito, mas não tem regra própria
sobre esses temas.

- **Limite (MLA 3(e))**: até 2.000.000 de chamadas por mês, teto de 20 por
  segundo. Acima da base, a Stats Perform pode limitar.
- **Excedente (MLA 3(e))**: US$ 1.500 por milhão adicional no mês, pagos em 30
  dias da fatura. Em dólar; work order e aditivo são em BRL.
- **Guardar dados**: não, ao menos não como base ou arquivo próprio.
  - MLA 4(c): veda baixar em massa ou formar arquivos com os Licensed Materials.
  - MLA 4(d): restringe publicar várias categorias ou temporadas em tabela ou
    base pesquisável sem autorização escrita.
  - MLA 10(b)(iii): no fim do contrato, devolver ou destruir os dados; a Stats
    Perform pode pedir declaração de um officer.
- **Uso permitido (work order, seção 4)**: só para exibir nos Permitted
  Services (YouTube, Instagram, TikTok e X da CazéTV e app próprio), no Brasil
  e em português, e administração interna estritamente necessária a isso.
- **IA (work order e MLA 4(c))**: proíbe usar os dados para treinar, testar ou
  apoiar modelos.
- **Dados pessoais (MLA 19(c)(iii))**: não manter mais que o necessário.

Contra o consumo medido (~160 mil chamadas/mês, parcial da `PRO-1222` de
2026-12-02), estamos em ~8% do limite. O número não inclui quem chama a Opta
direto (risco 23). O pico por segundo não foi conferido contra o teto de 20.
Registrado na `PRO-1222` em 2026-12-03; a Gabi disse que o contrato não será
mexido pelo time: é negociado direto com a Opta, por competição contratada.

Leitura de msilva, não jurídica: duas peças esbarram nos termos — ver riscos 24
e 25.

## Uso em produção

No ar desde **30/03/2026**. Relatório de uso feito por Luís a pedido de
[[Maria Fernanda Lemos]] (~2026-08-25): até 28/08/2026, 1556 requests em 31
dias; principal consumidor é tráfego via agente (Claude/Cloud), +25% Node,
7% Python; chamadas de ferramenta estáveis em ~230/mês.

Taxas de sucesso por ferramenta (mesmo relatório):
- `get_schedule`: **51%** de 246 chamadas — muito baixo, bug que Luís acha
  que corrigiu parcialmente, sem certeza; sem detalhamento do erro.
- `get_standings`: 100%.
- `squads`: 97%.

Outros achados: lista de competições disponíveis é um JSON fixo atualizado
manualmente em produção (deveria vir dinamicamente da própria API); log de
uso só começou perto do 5º dia da Copa (não cobre o histórico real); alguns
erros 401 por chave mal configurada do lado de quem consome, sem
identificação de quem é.

> [!warning] Correção 2026-10-19 — esses números não cobrem o maior consumidor
> O relatório mede o log `opta-proxy`, e o fluxo n8n do [[Golzinho]] chama a Opta
> **direto**, sem passar pelo proxy. Um `GET` a cada 30s, 24/7, é da ordem de 86
> mil chamadas/mês — contra os 1556 em 31 dias medidos aqui. Qualquer conclusão
> sobre custo ou volume do contrato tirada deste relatório está subestimada por
> uma ordem de grandeza.

Cobrança da Opta: fixa até um limite de chamadas, por faixa adicional acima
disso. Pedro Alves teria feito algum cache seletivo de dado pra reduzir
custo (nível de detalhe não levantado). **Cuidado**: cachear resposta pode
esbarrar em cláusula contratual que proíbe — não ficou claro qual, ver
[[2026-10-09 Opta - O que é isso]]. **Respondido em 2026-12-03**: são as
cláusulas 4(c) e 4(d) do MLA — ver § Termos do contrato.

## Resultados entregues por msilva (medido em 2026-12-07)

Registro para apontar depois (fechamento de combinados, conversa de
desempenho). Separa o que já foi entregue do que está só previsto.

### Tempo de resposta da [[Opta API]] — medido antes e depois

Mesma fonte e mesmo método nas duas janelas: registros de requisição do Cloud
Run do serviço `opta-api` (projeto `n8n-automation-hub-448718`), só respostas
`200`, todas as requisições de cada janela (21.299 e 11.533 de repasse; 4.139
e 14.085 de gols).

| Tipo de chamada | Antes (2026-11-24 a 26) | Depois (2026-12-02 a 04) | Variação |
| --- | --- | --- | --- |
| Repasse da Opta (`/v1/soccerdata`), metade das chamadas | 3,20 s | 1,36 s | −58% |
| Repasse da Opta, 95% das chamadas | 9,20 s | 1,98 s | −78% |
| Gols (`/v1/ourGoals`), metade das chamadas | 412 ms | 38 ms | −91% |
| Gols, 95% das chamadas | 1,44 s | 0,07 s | −95% |

> [!note] Correção no mesmo dia — números do conjunto completo
> A primeira versão desta tabela usava as 4.000 requisições mais recentes de
> cada janela (3,01 s → 1,35 s; 8,02 s → 2,00 s; 405 ms → 40 ms; 1,45 s →
> 0,11 s). Ao exportar a evidência, a conta foi refeita com todas as
> requisições. A conclusão não muda; os números acima são os que valem.

- **Evidência bruta guardada** em
  `C:\Users\msilva\Documents\opta-tempo-de-resposta-2026-12-07\` (quatro CSVs,
  `resumo.csv` e `LEIAME.md` com o método). Sem IP, navegador, parâmetros de
  URL, chave ou token. Fora do git: a pasta existe só nessa máquina.
- **A região não explica a queda**: o repasse foi atendido em `us-east4` e os
  gols em `southamerica-east1`, antes e depois.

- **O que mudou entre as janelas**: só os PRs de msilva. O repo `opta-api` não
  tinha commit desde 2026-06-08; entre 30/11 e 01/12 entraram os PRs #2 a #9,
  todos dele. Os que mexem em tempo de resposta: `#5` (a busca do token no
  BigQuery deixa de travar o servidor enquanto espera — `PRO-1114`), `#6`
  (resposta compactada — `PRO-1114`) e `#3` (conta do próprio serviço no lugar
  do arquivo de chave — `PRO-1535`).
- **A mistura de clientes não explica a queda**: desde 01/12 o [[Golzinho]]
  passou a usar a API, mas os demais clientes, medidos à parte no log
  `opta_proxy` (02 a 04/12), ficam em 1,23 s (metade) e 2,00 s (95%).
- O "antes" bate com o que a `PRO-693` registrava em 2026-09-22 (~3,1 s nos
  feeds), escrito pelo [[Luís Fernandez]].
- (unverified: qual PR causou quanto. A leitura provável é o `#5`, porque
  antes dele cada busca de token segurava todas as outras requisições, o que
  explica a queda também nos gols, que nem usam o token. Confirmaria publicar
  uma revisão sem o `#5` e medir; não vale o risco.)
- Os registros de requisição do Cloud Run duram 30 dias: a janela "antes"
  some por volta de 2026-12-24. O que fica é a exportação acima.

### Corte de gasto — feito

- **Robô dos gols desligado em 2026-12-04** (`PRO-1767`, filha da `PRO-1222`).
  A legenda automática custava cerca de **R$ 270/mês** de Gemini (R$ 810,63 no
  trimestre set–nov no projeto de dados; 1.212 chamadas em 30 dias, R$ 0,27 por
  legenda) e ninguém usava. É mais que toda a infra da Opta (~R$ 230/mês).
  Fonte: parcial de 02/12 na `PRO-1222`; o levantamento que achou o gasto foi
  de msilva, a decisão de desligar foi da [[Gabrielle Ferreira]] (02/12).
  - O valor é antes do crédito do Google Cloud, que zera a fatura até ~jan/2027.
    O corte vira dinheiro de verdade quando o crédito acabar.
  - O gasto do robô com a OpenAI não foi medido. O serviço no Cloud Run segue
    de pé, parado, até a `PRO-1798`.
  - (unverified: a fatura de dezembro sem o Gemini. Confirma quando o mês
    fechar, no relatório de faturamento.)
- **22 chaves de API sem uso revogadas em 2026-12-02** (`PRO-694`). É risco a
  menos, não dinheiro.

### Previsto, ainda não entregue

- **`PRO-1112`** (Backlog): a API passa a pedir o token à Opta sozinha e
  guardá-lo em memória. Tira a consulta ao BigQuery de cada chamada: R$ 8/mês
  medidos em set–out, perto de R$ 16 com o [[Golzinho]] na API (estimativa por
  proporção), e mais um corte no tempo de resposta do repasse. Desligar o
  [[Atualizador do Token Opta]] em si não economiza: a máquina do n8n custa o
  mesmo. O ganho principal é segurança e o fim do ponto único de falha.
- Correção ao que esta página diz acima ("token de 4h"): o token é **renovado**
  a cada 4h, mas **dura entre 5 e 9 horas** (teste de 2026-12-03, na
  `PRO-1112`), e um token novo não derruba o anterior. Em 2026-12-10 o
  fornecedor confirmou **8 horas**; o protocolo está em
  [[Autenticação da Opta]].
- **`PRO-1230`** (Backlog): troca da credencial do contrato junto à Stats
  Perform. Contato por e-mail aberto em 2026-12-09; o fornecedor propôs criar
  uma segunda API key, manter as duas secret keys e descartar a antiga depois
  da migração. Nada criado nem revogado até 2026-12-10. Perguntas em aberto em
  [[Autenticação da Opta]].

## Visão de produto

Luís quer que o time trate a Opta como produto próprio (mesmo discurso do
[[LiveScript]]): dar visibilidade real (dashboard no telão da sala de
reunião, como o dashboard "Insights" do [[Airtable Proxy]]), tratar quem usa
como cliente, citar a Opta como case de sucesso do time (como já fizeram com
LiveScript e [[Orca (CDE)]]). Pediu a Matheus e [[Yasmin Macedo]] que
considerassem apresentar a Opta pro time como dupla.

## Riscos levantados (2026-10-16, atualizado 2026-10-26)

Consolidado da leitura dos repos, da doc interna, do relato de 09/10, do fluxo
n8n exportado em 19/10 e dos logs de API do Supabase do mesmo dia. Ordenado por gravidade.

| # | Risco | Origem | No Linear? |
| --- | --- | --- | --- |
| 1 | Chave **`service_role`** do Supabase em texto claro dentro do fluxo n8n do [[Golzinho]] — escrita total no banco da transmissão, e todo export vaza de novo | fluxo n8n | não |
| 1b | Fluxo n8n `[OPTA] CALL OPTA API`: webhook sem trava, **acessível pela internet**, recebe da chamada o endereço de destino e anexa a credencial do contrato — a credencial pode ser enviada a servidor externo, e a resposta volta inteira para quem chamou. Visto em 2026-10-26, ver [[Mapeamento dos fluxos do n8n]] | fluxo n8n | não |
| 2 | [[Opta MCP]] sobe **sem autenticação** se `MCP_AUTH_KEY` sumir | código | não |
| 3 | ~~**Consumo do contrato invisível**: o fluxo do [[Golzinho]] chama a Opta direto, fora do proxy — ~86 mil chamadas/mês que não entram em relatório nenhum~~ **Resolvido em 2026-12-01**: o Golzinho passou a usar a API e entra no log `opta_proxy` (corrigido no lint de 2026-12-10) | fluxo n8n | não |
| 4 | Chave única do MCP: sem revogação individual nem atribuição | doc + 09/10 | não |
| 5 | 28 chaves de API sem registro de dono | doc | `PRO-694` |
| 6 | Chaves em claro no log e no BigQuery | doc | não |
| 7 | Token da Opta no BigQuery, não no Secret Manager. **Corrigido em 26/10**: é um token de 4h; o segredo do contrato está no item 19 | 09/10 | não |
| 8 | Produtor do [[Golzinho]] sem alerta de parada (identificado em 19/10). **Confirmado em 26/10**: ficou ~3,7 dias parado (22–26/10) sem ninguém perceber; o histórico de execução **não** cobre isso (item 22) | fluxo n8n | não |
| 9 | Três clientes no Supabase direto, fora da auditoria | código | não |
| 10 | Duas regiões da API em revisões divergentes. Em 26/10 as duas tinham revisão de 2026-10-20 (`00010` e `00007`); se é a mesma imagem não foi conferido. `us-east4` recebe quase só scanner | doc + Cloud Run (26/10) | não |
| 11 | `service-account.json` versionado no `goal-webhook` (conteúdo não lido) | repo | não |
| 12 | Rotação de chave é plano verbal, nunca executada | 09/10 | não |
| 13 | Placar ao vivo possivelmente errado: o fluxo testa `scores.total` e grava `scores.ft` (não verificado) | fluxo n8n | não |
| 13b | Amplificação: o fluxo reescreve a janela inteira a cada tick e o gatilho dispara **por linha** — ~150 mil escritas/dia e ~3M invocações/mês do `goal-webhook`, acima do teto gratuito do Cloud Run. Correção mais barata: cláusula `WHEN` no trigger | logs Supabase | não |
| 13c | A proteção contra flood do `#golzinho-alertas` é uma condição dentro do handler, não do banco | logs + código | não |
| 14 | `get_schedule` com 51% de sucesso em 246 chamadas | 09/10 + doc | `PRO-680`, `PRO-682` |
| 15 | `competitions.json` fixo, editado à mão em produção, duplicado no docs | 09/10 + código | `PRO-679`, `PRO-683` |
| 16 | Credencial lida do BigQuery a cada chamada do proxy | código | `PRO-693` |
| 17 | README do `opta-mcp` anuncia ferramenta removida (`opta_raw`) | código | não |
| 18 | `401`/`403` não entram no log de auditoria | doc | `PRO-699` |
| 19 | **Segredo do contrato da Opta em texto claro** no nó `Code` do [[Atualizador do Token Opta]] — visível a quem lê o n8n | fluxo n8n (26/10) | não |
| 20 | **Ponto único de falha sem alerta**: se o Atualizador para, API, MCP e Golzinho caem juntos; em 23/10 ficou ~23h sem renovar e ninguém viu | incidente 22–26/10 | não |
| 21 | Fluxos `[OPTA]` dependiam da conta `tech@livemode.com`; migrados para a SA `n8n-bigquery` em 23–26/10, credencial antiga não aposentada | incidente 22–26/10 | não |
| 22 | Histórico de execução do n8n não passa de ~1 dia, apesar de `saveDataSuccessExecution: "all"` — impossível auditar falhas passadas | incidente 22–26/10 | não |
| 23 | **Credencial do contrato fora do n8n**: Arthur Augusto usa outlet + segredo da conta no app da Central de Produção (repo `cazetv-central-de-producaoVF`) e num projeto pessoal no Claude; recebeu de [[Pessanha]]. Dois dos três finais que ele mandou batem com o [[Atualizador do Token Opta]]; o terceiro segredo não foi achado. O app chama a Opta direto, fora da [[Opta API]] — consumo não medido | Slack + fluxo n8n (03/12) | não |
| 24 | Tabelas de gols e jogos no Supabase, gravadas pelo [[Golzinho]] e servidas pela [[Opta API]], podem contar como arquivo ou base própria (MLA 4(c) e 4(d)) | contrato (03/12) | não |
| 25 | [[Opta MCP]] entrega os dados ao Claude; pode conflitar com a proibição de "apoiar modelos", conforme a leitura do texto original | contrato (03/12) | não |

Só 5, 14, 15, 16 e 18 têm issue. O item 1 é o único com cara de incidente, não de
dívida: a rotação derruba o fluxo e a [[Opta API]] juntos, então precisa de janela
combinada. O item 3 inverte a leitura de uso do contrato — ver a correção na seção
anterior.

## Backlog de melhorias (não aprovado/priorizado ainda)

- ~~Achar quem é o responsável interno pelo contrato comercial.~~ Feito em
  2026-12-03: Biar fechou, Carol está alinhada.
- Implementar a rotação de chave planejada acima.
- Investigar e corrigir de vez os 401s e o bug do `get_schedule`.
- Migrar a credencial pra GCP Secret Manager.
- Página de competições disponíveis dinâmica, com fluxo de pedido de acesso
  a competição nova (abre canal no Slack / dispara e-mail pro responsável
  pelo contrato).
- Separar documentação pública de documentação de operação no Opta Docs.
- Considerar reaproveitar um bot/agente de chat interno antigo (parado
  desde fevereiro) dentro do repo do Opta MCP.
- Considerar monorepo pros três projetos.
- Dashboard de uso no telão.

Nada disso está decidido — Luís foi claro que não é pra agir sozinho sem
aprovar com Gabi/Carol primeiro, embora seja a favor e vá levar a elas.
