---
type: synthesis
status: active
updated: 2026-12-04
aliases: [memória dos agentes, heurística de memória, memória institucional, ledger de eventos, conhecimento não histórico]
tags: [agent-flow, liveagents, memory, ledger, mem0, hindsight, cognee, design]
---

# Memória dos agentes é conhecimento, não histórico

Aberta em 2026-12-04, numa conversa com msilva sobre a memória dos agentes do
[[Agent Flow]] (repo `livemode-fluxo-agentico`). Registra o desenho a que ele
chegou e o estudo de ferramentas que o sustenta. **Nada disto está em ADR, no
Linear ou no código**: é direção em teste, salva aqui "por enquanto" a pedido
dele. Continua o caderno [[Cognee como memória dos agentes e do time]].

## Ponto de partida

msilva (2026-12-04) não gosta de a memória ser código próprio e quer que cada
agente possa usar a memória do framework em que foi feito ("um framework igual
crewai já tem memória própria"). Disse que não há problema em refatorar a camada.

Estado antes da conversa, no repositório:

- ADR 0053 (2026-11-24): a memória permanente são duas tabelas no Postgres
  (`memory_events` e `memory_links`), atrás de quatro operações. Tudo o que os
  agentes guardam mora lá: retratos, relatórios, cobranças, estágio, propostas.
- ADR 0055, item 6 (2026-11-25): a memória própria do framework fica desligada.
- ADR 0021 (2026-10-30): nenhum agente cria memória própria.

## A heurística

> Memória é conhecimento, não histórico.

Formulação aceita por msilva em 2026-12-04 ("gostei da sua heurística"). Para
cada coisa que um agente queira guardar, três perguntas em ordem:

1. **Aconteceu?** Efeito externo ou observação com data vai para o **ledger**.
   Teste: tem data e não muda mais.
2. **Vale saber daqui para a frente?** É **memória**. Do agente, se serve só a
   ele; institucional, se serve a mais de um agente ou ao time.
3. **Se apagar, só perde tempo?** É **controle interno** (cache, fila, trava de
   rodada), nem ledger nem memória.

| O que é | Para onde vai |
|---|---|
| "Cobrança enviada ao líder do Farol em 03/12" | Ledger |
| Retrato diário de um projeto | Ledger (decidido por msilva, 2026-12-04) |
| A conversa em andamento com uma pessoa | Memória do agente |
| "O líder do Farol prefere o report na segunda" | Memória do agente |
| "A iniciativa Dados foi despriorizada pela diretoria" | Memória institucional |
| Cache da última análise | Controle interno |

## O desenho

Esboço de msilva (Excalidraw, 2026-12-04): a plataforma **liveagents** oferece
memória institucional, ledger, tools em comum e o resto; cada **agente** traz
memória, tools e modelo próprios.

Regras fechadas na conversa, todas com o aceite dele:

- **Ledger = tabela operacional de logs.** Registra todo efeito externo
  (cobrança, relatório, mensagem no Slack, escrita no Linear) e as observações
  (retratos). As regras em código leem dele, de forma exata; os agentes o
  consultam por uma tool. A gravação "só se não existir", que impede envio em
  dobro, é exigência do sistema e fica aqui, não na memória. msilva: "a gt pode
  ter uma tabela operacional pra registrar eventos. não precisa ser memória".
  **Revisto na segunda conversa do mesmo dia** (seção "O ledger, revisto"):
  registra só o que precisa de trava ou o que uma regra lê, e a consulta dos
  agentes por tool saiu.
- **Memória do agente.** Cada agente implementa a sua; o padrão é Mem0. Inclui a
  conversa em andamento. O agente avalia o que importa e guarda sozinho.
- **Sem aprovação para lembrar.** O fluxo propõe→aprova de
  [[2026-09-10 Memória de fatos do agente (agent_facts)]] sai: "ninguem usa. o
  agente vai avaliar o que é importante lembrar e já guiardar". Em 2026-11-24 a
  tabela de fatos estava vazia em produção.
- **Confirmação de ação continua.** É outra coisa: a pessoa confirma antes de o
  agente executar (ex.: proposta de prioridade). Na exportação de 2026-11-24
  havia 63 registros de propostas e decisões.
- **Memória institucional.** Todo agente grava e todos leem. Exposição: duas
  tools em comum (consultar e guardar); nas rotinas, o código busca pelo projeto
  e entrega como contexto pronto. Busca automática no começo da conversa só
  depois, se os agentes esquecerem de consultar. **Não injetar a cada turno**:
  custa em toda mensagem, traz ruído e quebra o cache de prompt.
  **Adiada na segunda conversa do mesmo dia:** "por enquanto não vamos ter
  memória institucional. complica muito por enquanto". O risco discutido foi a
  confusão com a memória própria do agente: onde guardar, onde consultar e o que
  fazer quando as duas discordam. Fica para o primeiro caso real de conhecimento
  que dois agentes precisem. Até lá, o que passa de um agente a outro são as
  leituras declaradas do ledger (estágio do projeto, entregas de milestone).
- **Quem decide.** A regra em código decide só pelo ledger. A memória chega ao
  modelo como contexto; na rotina ele pode enviar ou adiar com motivo, e o que
  fizer fica no ledger. Exemplo: "líder de férias até 10/12" adia a cobrança sem
  virar um `if` no código.
- **De quem é a conversa.** A plataforma sabe pelo ledger (toda mensagem
  publicada por um agente é registrada com a conversa) e pela escolha do
  roteador quando a pessoa começa. Para mostrar o histórico na tela, o agente
  devolve as mensagens num formato comum; Intake e Priorizador já têm essa função.
- **Efeito externo passa pelas tools em comum,** para o ledger registrar tudo
  qualquer que seja o framework do agente. **Revisto na segunda conversa:** o
  ledger não registra tudo por princípio; o que é comum é o mecanismo da trava.

## O ledger, revisto (2026-12-04, segunda conversa)

Segunda conversa no mesmo dia, só sobre o ledger. Continua sem ADR, issue ou
código.

### O que a leitura do código fechou

Lidos inteiros: `core/infra/ledger.py` e quem o chama,
`agents/common/infra/reservation.py`, `core/infra/cron.py` e
`agents/common/infra/outcomes.py` (branch `develop`, 2026-12-04).

- `agent_effects` guarda só as ações confirmadas por uma pessoa: a issue de
  triagem que o Intake cria depois do "sim" (não idempotente), o Valor e a
  Confiança do Priorizador e a mudança de campo de projeto, issue ou milestone
  pedida no chat (idempotentes). Cobrança, relatório, status update e aviso do
  Priorizador não passam por ele: usam a reserva com desfecho em `memory_events`.
- A trava de rodada (`cron_runs`) não cobre envio em dobro. É exclusão mútua
  entre rodadas, e o próprio módulo diz que a idempotência de cada publicação é
  da guarda do agente. A reserva por cobrança é a única camada, não uma segunda.
- `delivery_outcomes` não é mecanismo de envio: guarda o julgamento de um
  milestone entregue (efeito, aderência, adoção), refeito com o tempo.
- Lacuna da absorção de `agent_effects`: nele o resultado e a escrita local do
  agente fecham na mesma transação (a issue criada e a thread do Intake marcada
  como confirmada). A memória permanente abre a própria transação a cada
  gravação. Absorver pede que a gravação do ledger entre na transação de quem
  chama. As outras garantias (reserva atômica antes da chamada externa,
  resultado desconhecido não libera nova tentativa, repetição devolve o
  resultado guardado, reconciliação por uma pessoa) já têm equivalente na
  reserva das cobranças.

### Decisões de msilva

- **Formato.** Achou a tabela de eventos com "muitas colunas" e propôs "um
  identificador, um campo tipo metadata e uma busca semântica". Aceitou dois
  ajustes ("faz sentido"): o identificador é montado por nós e serve também de
  trava, porque gravar o mesmo identificador falha na segunda vez; a data do
  fato fica fora do metadata.
- **O registro nunca muda** ("gosto do caminho A"). O desfecho de um envio
  (enviada, devolvida, resolvida por uma pessoa) é um registro novo, com
  identificador derivado do primeiro. Recusado: completar o registro com o
  desfecho, que na prática vira uma situação editada várias vezes. As ações
  confirmadas passariam a seguir o mesmo par.
- **Metadata em três níveis** ("pode ser", "tá bom"): agente e tipo
  obrigatórios; projeto, iniciativa, pessoa e conversa com nome fixo e presença
  opcional; conteúdo livre dentro de uma chave só, com número de versão. O
  formato do conteúdo é do agente que grava; o ledger não confere.
- **Com a memória no Mem0, o ledger encolhe** ("faz sentido"). Pergunta dele:
  "nesse novo cenário, da memória ir pro mem0, precisamos de ledger?". Resposta
  aceita: sim, só para o que o Mem0 não faz, que são a trava contra envio em
  dobro e o histórico que as regras leem de forma exata (ex.: os retratos
  diários que a escalada da cobrança lê). Saem a busca semântica no ledger
  (pergunta aberta vai ao Mem0), o registro de todo efeito externo por princípio
  e a ferramenta de consulta para os agentes. Ficam três campos: identificador,
  data e metadata. O registro da conversa do Slack continua pelo mesmo critério:
  é uma regra em código que lê de forma exata.
- **Geral, não um por agente** ("pode ser um ledger geral, dessa forma mais
  simples"). Ele questionou o benefício de um ledger geral. Fechou em mecanismo
  único da plataforma, cada agente enxergando só os próprios registros, e
  leitura de outro agente como exceção declarada. Hoje a leitura exata entre
  agentes tem um caso: o estágio do projeto, gravado pelo `portfolio_analyst` e
  lido pelos outros.
- **Uma tabela só** ("eu só não gosto dele ter duas tabelas"). A ligação sai do
  identificador derivado ou de uma chave no metadata (ex.: a decisão que
  responde a uma proposta do Priorizador). Perde-se a conferência, pelo banco,
  de que o registro apontado existe; passa para a função que grava.
- **Não é para construir agora.** A tabela de eventos já faz o papel. O gatilho
  é a ida da memória para o Mem0.

A cobrança do líder do Farol em 03/12, no formato novo:

| Identificador | Data | Metadata |
|---|---|---|
| cobrança / líder do Farol / 03-12 / 1 | 03/12 12:20 | agente, tipo = cobrança, pessoa, projeto, conteúdo (canal, itens) |
| cobrança / líder do Farol / 03-12 / 1 / desfecho | 03/12 12:20 | agente, tipo = desfecho, resultado = enviada |

### O que isso corrige na primeira conversa

- "O ledger registra todo efeito externo" vira "registra o que precisa de trava
  ou o que uma regra lê".
- "Os agentes o consultam por uma tool" sai.
- "A tabela de eventos fica como é", com texto e vetor, sai: são três campos,
  numa tabela só.

## Levantamento dos registros (pelo código, 2026-12-04)

Terceira conversa do dia. Lidas as etiquetas declaradas na memória de cada
manifesto (branch `develop`) e os módulos que as gravam. Só código; a
quantidade de cada tipo em produção não foi contada.

| Etiqueta | Agente | O que é | Pela heurística |
|---|---|---|---|
| `charge`, `status_update`, `reservation_outcome` | A14, A10 | Reserva da cobrança e do update e o desfecho | Ledger (trava) |
| `snapshot` | A14, A10 | Retrato diário | Ledger (a escalada lê) |
| `stage` | A10 | Estágio declarado do projeto e da iniciativa | Ledger (os outros leem) |
| `report`, `publication` | A14, A10 | Relatório gerado e publicação validada | Ledger (aconteceu) |
| `proposal`, `alert`, `consultation` | Priorizador | Proposta e confirmação de Valor e Confiança, aviso fora de cadência, dia em que alguém leu a pendência | Ledger (as regras contam) |
| `capture` | Intake | A issue de triagem criada | Ledger (a trava do alerta lê) |
| `slack_message` | todos que conversam | Mensagem publicada no Slack | Ledger (leva a resposta ao agente certo) |
| `action`, `review` | core | Ação proposta e a decisão de uma pessoa | Ledger (confirmação de ação continua) |
| `suggestion` | core (feedback) | Item publicado e a resposta da pessoa (aceitou, rejeitou, adiou, corrigiu), com o motivo | Misto: a resposta é histórico que a regra lê; o motivo escrito pela pessoa é candidato a conhecimento |
| `fact` | core | Fato ensinado ao agente | Conhecimento |
| `deadline` | exemplo CrewAI | Exemplo, não roda em produção | Fora |

Resultado: a expectativa se confirmou. Das dezesseis etiquetas reais, catorze
são histórico, uma é mista (o feedback) e uma é conhecimento (os fatos). Os
candidatos a conhecimento são os fatos e o motivo escrito no feedback.

**Contagem em produção** (Cloud SQL, 2026-12-04, só leitura, com o aval de
msilva): 1.995 registros. Os retratos do A14 são 867; relatórios, 174 do A10 e
42 do A14. Conhecimento:

- **Fatos: 3**, todos do A14, de 25 e 26/11. Um rejeitado pela pessoa ("não
  registre"); dois pendentes: "o escopo da Etapa 2 foi combinado em contrato,
  corte de escopo não é alternativa" e "projetos em manutenção não devem gerar
  alertas no relatório de situação".
- **Motivo no feedback: 0.** Os 90 registros de feedback são só reserva (45),
  publicação confirmada (44) e uma anulada. Nenhuma resposta de pessoa.

Logo, o Mem0 começa vazio. Os dois fatos pendentes, se valerem, entram à mão.

Um caso não cabe limpo: a **dispensa de cobertura**. É um fato ("o campo prazo
não se aplica ao milestone X: motivo") que o relatório do A14 lê de forma exata
para tirar o campo da conta de cobertura. É conhecimento, mas uma regra decide
por ele, e pelo desenho a regra só lê o ledger. Não discutido ainda.

## Prova do Mem0 (2026-12-04, encerrada)

Encerrada com o aceite de msilva: respondeu ao que se propunha; o que sobra
(texto da instrução de extração, o agente escolher a lembrança mais recente) se
acerta na implementação. Postgres da prova apagado.

Com o aval de msilva. Pasta de experimento fora do repositório, Postgres
descartável em contêiner (`prova-mem0-postgres`, porta 5434).

Já respondido sem chamar modelo, lendo o código instalado (`mem0ai` 2.2.1):

- **Versões:** instala em Python 3.14 junto com as nossas versões travadas
  (`langchain` 1.3.17, `langgraph` 1.2.14, `langchain-openai` 1.6.0, `pydantic`
  2.13.4, `openai` 3.48.0, `psycopg` 3.3.4, `sqlalchemy` 2.1.4), sem conflito.
  Fecha a dúvida do limite `langchain<1.0`.
- **Histórico interno:** sempre um arquivo SQLite local, sem opção de Postgres
  (a classe é fixa no código; a configuração só muda o caminho do arquivo).
  Guarda duas coisas: o histórico de mudança de cada memória e as últimas
  mensagens de cada conversa, das quais as dez últimas entram como contexto na
  extração seguinte. No Cloud Run, sem disco que persista, as duas se perdem a
  cada reinício; as memórias em si ficam no Postgres. Usar em produção pede trocar
  essa peça por uma nossa em Postgres.
- **Conversa:** o Mem0 guarda uma janela das últimas mensagens, para extrair
  melhor, não a conversa inteira. A conversa continua na sessão do LangGraph.
- **Telemetria ligada por padrão** (envia eventos de uso ao fornecedor) e grava
  `~/.mem0/config.json`. Desliga com `MEM0_TELEMETRY=False`.
- **Tabela:** uma por coleção, criada na primeira gravação, com id, vetor e um
  JSON; roda `CREATE EXTENSION vector`.

Na conversa, mais dois pontos lidos no código:

- **Só acrescenta.** A extração da versão aberta é "ADD-only": nunca altera nem
  apaga uma lembrança. Uma correção vira lembrança nova ao lado da antiga.
- **Trocar o banco do histórico por Postgres** só substituindo uma peça interna
  por fora (gambiarra, nas palavras de msilva). O guia de integração com
  LangChain e LangGraph usa a versão hospedada (`MemoryClient`), onde esse
  arquivo não existe, mas os dados saem da nossa nuvem. msilva decidiu "seguir o
  que o guia de integração indicou": o encaixe do guia (buscar as lembranças
  antes de responder, gravar a troca fala + resposta depois), com a versão
  aberta.

**Rodada com modelo** (chave do produto, por decisão de msilva: "eu não tenho
controle das chaves"; `gpt-5.6-luna` com raciocínio baixo, `text-embedding-3-small`;
histórico interno só na memória do processo e um reinício no meio). Vinte turnos
de chat, seis perguntas buscadas de dois jeitos.

- **Custo:** cada gravação custa uma chamada ao modelo com cerca de 7.800 tokens
  de entrada, quase todos do texto fixo do Mem0, e 10 a 240 de saída, mesmo para
  "ok". Total: 156 mil tokens de entrada e 1,7 mil de saída em 20 gravações, mais
  69 chamadas de vetor (1,7 mil tokens). Valor em dólar não calculado (preço do
  modelo não conferido). De 1 a 8 segundos por gravação.
- **Português:** guardou em português, com "User" em inglês misturado em algumas
  ("User prefere receber o report...").
- **Ruído:** "bom dia", "valeu" e "ok" não viraram lembrança, mas cada um pagou a
  chamada inteira.
- **Histórico vazou:** "cobrei o líder do Farol ontem" e a resposta de status do
  Portal viraram lembrança, com data. Pela heurística são ledger.
- **A resposta do agente também vira lembrança:** "prefiro na segunda" gerou duas
  (a fala e "o plano combinado inclui o envio na segunda"); a dispensa do prazo
  também gerou duas.
- **Correção:** depois do reinício, "na verdade, prefiro na terça" foi entendida e
  guardada, sem precisar da janela. Mas as duas de segunda continuam, e a busca
  devolve as duas de segunda acima da de terça.
- **Recorte por pessoa (o do guia) perde o que outros disseram:** buscando só nas
  lembranças de quem pergunta, 1 das 6 perguntas veio com a resposta certa em
  primeiro; buscando na memória do agente inteira, 5 de 6 (a do Farol, por causa
  da correção, ficou com segunda em primeiro nos dois jeitos).

**Segunda rodada** (com o aval de msilva): mesmas falas e perguntas, com
instruções próprias de extração (guardar só o que continua valendo, nada datado,
em português, sem "User"), só a fala da pessoa na gravação e busca na memória do
agente inteira.

- **Resolveu:** o histórico não entrou (cobrança e status ficaram de fora); sumiu
  o "User"; sem lembrança repetida vinda da resposta do agente (14 lembranças
  contra 19).
- **Passou do ponto:** "a iniciativa Dados foi despriorizada até março" também
  ficou de fora, lida como fato datado. É conhecimento que vale até março; a
  pergunta sobre Dados passou a não ter resposta.
- **Não resolveu:** a correção. Segunda e terça continuam guardadas e a busca
  põe segunda em primeiro. A data de cada lembrança vem junto, então quem decide
  qual vale é o modelo do agente, ao ler.
- **Custo igual:** ~7.850 tokens de entrada por gravação; as instruções não
  encurtam o texto fixo.
- Acerto em primeiro: 3 de 6 (Etapa 2, manutenção, aviso de prazo); dentro das
  três primeiras: 4 de 6 (a Ana aparece em segundo).

**Onde fica cada parte** (resposta a msilva, depois da prova): as lembranças
(vector store) no nosso Postgres, no Cloud SQL de produção, que já tem a extensão
de vetores; o histórico interno (history store) só na memória do processo, perdido
a cada reinício e não compartilhado entre as cópias do Cloud Run e o contêiner das
rotinas na Cloudflare. **Uma tabela por agente** (decisão de msilva): cada agente
tem a própria coleção do Mem0, e um agente não lê a memória de outro, coerente com
a memória institucional adiada.

Leitura minha, não discutida: como o custo é fixo por gravação, gravar a cada
turno do chat soma uma chamada de ~7.800 tokens a cada mensagem. Gravar uma vez,
no fim da conversa, divide esse custo pelo número de turnos.

## O manifesto no desenho novo (2026-12-04, esboço)

Pedido por msilva ("me mostre como ficaria o manifesto do pm agent"). Esboço meu,
nada no código. Três mudanças, o resto igual:

- **A declaração de memória vira declaração do ledger.** Fica só a lista de tipos
  (gravar um tipo fora dela falha, como hoje). Saem a unidade de cada tipo (vira
  chave opcional no metadata), a função do texto da busca por significado (o
  ledger não tem busca) e o tipo `fact` (vai para o Mem0, dentro do agente).
- **Leitura de outro agente declarada.** O PM Agent declara que lê o estágio
  gravado pelo Portfólio; o Portfólio declararia o julgamento dos milestones
  entregues gravado pelo PM Agent.
- **A conferência da porta de mensagens** (os tipos de unidade que ela aceita
  eram conferidos contra os da memória) sai ou passa a outra lista.

Ficam iguais: quem responde pela unidade (a confirmação de ação continua; deixa
de decidir fatos), as escritas externas com confirmação e todo o resto. O Mem0
não entra no manifesto: cada agente o cria no próprio código, com a própria
tabela. Em aberto: se o isolamento da memória por caso da avaliação o traz para o
manifesto; esperar a implementação.

O manifesto do PM Agent (`project_reporter`) ficaria assim:

```python
MANIFEST = Manifest(
    key=KEY,
    description='Dá o status de um projeto específico.',
    prompts=(f"{KEY}/system-prompt",),
    routers=(router,),
    routines={
        KEY: Routine(run=cron.run_round, alert=cron.alert),
        cron.SNAPSHOT_ROUND: Routine(run=cron.run_snapshot_round, alert=cron.snapshot_alert),
        cron.REPORT_ROUND: Routine(run=cron.run_report_round, alert=cron.report_alert),
    },
    writes=WRITES,
    entrypoints={"run": run_entry, "chat": chat_entry},
    messages=Messages(receive=converse_entry, units=(UNIT_PROJECT,), profile=Profile(
        name="PM Agent",
        covers="O andamento de um projeto: status, prazos, marcos, riscos, pendências e o report.",
        examples=("como está o projeto Portal?", "o Portal vai atrasar?", "o que falta pra fechar o marco do Lançamento?"),
    )),
    evals={"report": report_suite},
    # O que o agente grava no ledger. Só o tipo: a unidade vai no metadata, o conteúdo
    # é do agente. Tipo fora da lista falha na gravação e na leitura.
    ledger=Ledger(
        types=(
            "charge", "status_update", "reservation_outcome",  # reserva e desfecho
            "snapshot",                                         # retrato diário
            "report", "publication",                            # relatório e publicação
            "delivery_outcome",                                 # julgamento do milestone entregue
            "suggestion",                                       # feedback das sugestões
            "action", "review",                                 # ação proposta e a decisão
            "slack_message",                                    # mensagem publicada no Slack
        ),
        # Leitura de outro agente, por exceção declarada.
        reads={"portfolio_analyst": ("stage",)},
    ),
    # Quem lidera o projeto no Linear confirma as ações sobre ele, além do admin.
    unit_owner=lambda project_id: linear.get_project(project_id).lead_email,
)
```

## Tabelas

Nenhuma tabela nova nossa.

| Grupo | Tabela | Situação |
|---|---|---|
| Ledger | uma tabela de três campos: identificador, data e metadata (hoje `memory_events` e `memory_links`) | Revisto na segunda conversa; antes eram as duas tabelas com outro nome |
| Memória | as que o Mem0 cria, uma por agente (decidido por msilva, 2026-12-04: "uma tabela por agente") | Novas, da ferramenta |
| Conversa | sessão do LangGraph | Existem |
| Controle interno | trava de rodada, fila, entrada do Slack, cache de análise | Existem |

Na primeira conversa o texto aqui dizia que a tabela de eventos ficaria como é
(dono e tipo, unidade, quando aconteceu e quando foi gravado, autor e origem,
conteúdo em JSON, chave única e texto com vetor) e que a de ligações
continuaria. **Corrigido na segunda conversa:** três campos, uma tabela, sem
texto nem vetor (seção "O ledger, revisto").

O ledger atual (`agent_effects`, das ações confirmadas) seria absorvido: cada
ação vira dois registros, reserva e desfecho. Conferido no código na segunda
conversa; a lacuna é a transação comum com a escrita local do agente (seção "O
ledger, revisto").

### Inventário das tabelas (conferido no código, 2026-12-04)

O código declara 19 tabelas nossas; o LangGraph cria mais 4 (`checkpoints`,
`checkpoint_writes`, `checkpoint_blobs`, `checkpoint_migrations`).

| Tabela | O que guarda | No desenho novo |
|---|---|---|
| `memory_events` | Tudo o que os agentes gravam hoje | Vira o ledger, com três campos; o conhecimento sai para o Mem0 |
| `memory_links` | As ligações entre registros | Sai: o ledger é uma tabela só |
| `agent_effects` | As ações confirmadas por uma pessoa | Sai: absorvida pelo ledger |
| `intake_threads` | A situação de cada conversa do Intake (aberta, confirmada, expirada) | Sai: nenhuma decisão do código lê a situação (só é gravada, e a varredura conta para o log); a conversa é da memória do agente e a confirmação fica no ledger |
| `delivery_outcomes` | O julgamento de cada milestone entregue | Vai para o ledger: fato com data, gravado uma vez pelo `project_reporter` e lido de forma exata pelo `portfolio_analyst` (segunda leitura entre agentes, com o estágio); reavaliação vira registro novo |
| `cron_runs` | A trava e o histórico das rodadas | Fica, controle interno |
| `queue_entries` | A fila de trabalhos pendentes | Fica, controle interno |
| `slack_events` | A trava contra evento do Slack reentregue | Fica, controle interno |
| `project_reporter_projects` | O cache da última análise de cada projeto | Fica, controle interno |
| `portfolio_analyst_last_analysis` | O cache da última análise por iniciativa e do texto do relatório por time | Fica, controle interno |

Sem leitor nem escritor, com o conteúdo já copiado para `memory_events` (9): os
dois estágios (`portfolio_analyst_initiative_stages`,
`project_reporter_project_stages`), `portfolio_analyst_snapshot`,
`portfolio_analyst_last_update`, `portfolio_analyst_posted_comments`,
`project_reporter_log`, `intake_history`, `agent_facts` e `agent_actions`. Saem
na PRO-1676, com ou sem este desenho.

Saldo: de 19 tabelas nossas ficam 6 (o ledger e as cinco de controle interno),
mais as 4 do LangGraph e as que o Mem0 criar. msilva propôs a saída de
`intake_threads` e `delivery_outcomes` ("também, né?") e aceitou o saldo ("ok
faz sentido"). Com a saída de `intake_threads`, some a lacuna da transação comum
apontada na absorção de `agent_effects`.

Com a heurística nova o Mem0 pode servir às duas memórias, com um escopo por
agente e um compartilhado. **Correção em relação ao começo da conversa:** a
resposta "Mem0 não serve para a memória comum" valia para a definição antiga, em
que as regras liam da memória.

## O que isso substitui

- ADR 0053, item 11 ("memória é o que, apagado, perde conhecimento"): por esse
  teste o histórico entrou na memória. Item 7 ("o modelo nunca grava") também cai.
- ADR 0055, item 6 (memória do framework desligada) e ADR 0021 (nenhum agente
  cria memória própria).
- A recusa de 2026-11-24 a "tabelas nossas ao lado" de uma ferramenta. Volta a
  haver dois lugares, agora com regra clara: um é o registro, o outro é o
  conhecimento. A decisão de 2026-11-13 (cobrança fora da memória) volta a valer.

Se virar implementação, pede ADR nova antes do código.

## Estudo de ferramentas (2026-12-04)

Cinco agentes de pesquisa, um estudo dedicado ao Hindsight e uma verificação
adversarial que leu código-fonte. Pergunta: alguma ferramenta pronta substitui a
camada atual? As notas completas ficaram numa pasta temporária da sessão; o que
segue é o que foi relatado, com a fonte quando houve leitura em texto bruto.

**Conclusão:** nenhuma junta identificador nosso, gravação "só se não existir" e
leitura exata completa rodando só em Postgres. Com a heurística nova essas
exigências passam para o ledger e deixam de eliminar as ferramentas.

| Ferramenta | O que se confirmou | Para a memória (conhecimento) |
|---|---|---|
| Mem0 (`mem0ai` 2.2.1, 2026-09-25) | No código: id sempre `uuid4`, `infer=False` duplica, `get_all` corta em 20 sem ordem; grafo removido do código aberto (só na plataforma paga); roda com pgvector + histórico em SQLite local; lematização só em inglês, mas o índice de palavra usa `to_tsvector('simple')` | Candidata padrão. Extrai fatos com uma chamada de modelo por gravação |
| Hindsight (`hindsight-api-slim` 1.3.1, 2026-12-02, MIT) | Postgres + pgvector; busca por vetor, palavra, grafo e tempo com reordenador local, sem modelo na leitura; modo `chunks` grava sem modelo; `document_id` nosso com regravação; é serviço separado (`fastmcp` 3.x exige `mcp<2`); ~1 versão por semana com quebras; integração CrewAI limitada a `crewai<1.10` | Candidata para a institucional; não aceita ligações nossas |
| Graphiti (0.32.1, 2026-11-24) | Sem driver Postgres (Neo4j, FalkorDB, Neptune, embutido); Kuzu removido na 0.32.0; não testado em Python 3.14; `EntityNode.save`/`EntityEdge.save` gravam sem modelo | Exige banco de grafo novo |
| Zep | Edição aberta descontinuada; só gerenciado (US$ 125/mês no plano pago); hospedar na nossa nuvem só Enterprise; multilíngue "no roteiro" | O dado sai da nossa nuvem |
| Cognee (1.6.11, 2026-11-26) | Nenhum motivo da recusa de 2026-11-24 caiu; grafo em Postgres é "demo"; `cognee-mcp` exige `mcp<2` e Python <3.14 | Não medido para texto solto |
| LangGraph Store | `put` é sempre upsert; ordem fixa; lembrança só por vetor; testado em Python 3.14 | Faz menos que a busca atual |
| LangMem | Sem versão desde 2025-10-27 | Parado |
| Letta | Servidor Python aposentado; produto atual em TypeScript com memória em arquivos git | Fora |
| Memory Bank (Google) | Aceita `memoryId` nosso e lista com ordem e páginas; `top_k` padrão 3; sem ligações; preço não confirmado | Amarra ao Gemini |

OpenAI e Anthropic não oferecem memória de longo prazo gerenciada pela API (a da
Anthropic são arquivos que o cliente guarda).

Fontes lidas em texto bruto: `mem0/memory/main.py` e `docs/migration/oss-v2-to-v3.mdx`
(mem0ai/mem0); `graphiti_core` e changelog (getzep/graphiti); FAQ do Zep
(`help.getzep.com/v4/faq.md`); `libs/checkpoint-postgres/langgraph/store/postgres/base.py`
(langchain-ai/langgraph); descrição da API v1beta1 do Vertex AI; repositório
`hindsightai/hindsight` (pyproject, documentação e código). Benchmarks publicados
por Mem0, Zep, Cognee e Hindsight são dos próprios fornecedores e contestados
entre eles; não entraram na conclusão.

A régua local continua disponível: 930 registros reais e 82 perguntas da prova de
2026-11-24 (`experiments/cognee/ampliada.py`, worktree `pro-983`). Naquele dia:
Postgres com ligações 52 de 82, Cognee 42; a camada em produção mediu 56.
**Ressalva:** pela heurística nova, quase todos esses registros são histórico
(ledger), não memória; a régua mede busca sobre o histórico.

## Sondagem local do Hindsight (interrompida)

Em 2026-12-04, sem modelo de linguagem e sem custo, com o mesmo modelo de vetores
local da prova de 2026-11-24. msilva mandou parar antes de medir acertos.

- Carga: 1.027 itens (930 registros + 97 unidades) em 40 s, modo `chunks`.
- Busca: achar os candidatos levou cerca de 40 ms; reordenar 300 candidatos com
  registros de até 6 mil caracteres levou cerca de 45 s por pergunta em CPU. A
  documentação declara 100 a 600 ms, com fatos curtos.
- A imagem ocupa 6,8 GB em disco (a documentação diz 4,5 GB).
- Pela documentação: não há gravação "só se não existir"; a janela de tempo da
  busca só reordena, não filtra; dá para informar entidades (projeto, iniciativa)
  sem modelo.

## Em aberto

- Mem0 com Python 3.14 e as nossas versões (unverified: compatível só por
  inferência do `pyproject`; a lista limita `langchain` a <1.0 em algum grupo,
  não se sabe se obrigatório).
- O histórico em SQLite local do Mem0 no Cloud Run, que não persiste disco
  (unverified: se dá para desligar ou apontar para o Postgres).
- Se o Mem0 guarda a lista de mensagens da conversa (unverified: pelo estudo,
  guarda só fatos extraídos; a conversa ficaria nas tabelas de sessão).
- Qualidade da extração em português e custo por gravação.
- Como isolar a memória em cada caso da avaliação.
- Que ferramenta fica com a memória institucional (Mem0 com escopo
  compartilhado ou Hindsight): sem efeito por enquanto, a memória institucional
  foi adiada. Se voltar, a sugestão registrada é uma consulta só que procura nos
  dois lugares e marca a origem, e gravação na institucional sempre explícita.
- Como o agente responde, numa conversa, a uma pergunta sobre o histórico ("o
  que foi cobrado do Farol em novembro?") sem ferramenta de consulta ao ledger e
  sem busca semântica nele. Hoje a lembrança por significado do chat lê o
  histórico de todos os agentes. Sugestão aceita por msilva ("gosto das suas
  sugestões"): uma consulta exata ao ledger, por filtros (tipo, projeto, pessoa,
  período), sem busca por semelhança. Revê em parte a saída da ferramenta de
  consulta.
- Quais registros de `memory_events` são conhecimento e iriam para o Mem0.
  Sugestão aceita: levantar os tipos de registro com a quantidade em produção e
  classificar pelas três perguntas; se forem poucos, o Mem0 começa vazio, sem
  migração. **Classificação pelo código feita** (seção "Levantamento dos
  registros"): só os fatos e o motivo do feedback. Contados em produção: 3 fatos
  (1 rejeitado, 2 pendentes) e nenhum motivo. Fechado: o Mem0 começa vazio, sem
  migração. Novo: onde fica a dispensa de cobertura.
- As verificações do Mem0 listadas acima. Sugestão aceita: uma prova pequena
  responde a todas de uma vez (instalar com as nossas versões, apontar para um
  Postgres local, gravar e ler umas vinte frases reais em português, medir o
  custo por gravação e ver onde fica o histórico interno), antes de qualquer
  ADR. Não feita. É o ponto que decide o resto da parte de memória; o ledger se
  sustenta sem ela.
- O que acontece com a régua de 82 perguntas, que mede busca sobre o histórico,
  quando o texto e o vetor saem do ledger.
- O nome. Sugestão aceita: manter "ledger"; o dono atual do nome no código
  (`agent_effects`) é absorvido por ele.- O projeto está parado à espera do plano do CTO desde 2026-11-30 (ver
  [[Agent Flow]]); este desenho não tem data.

## Relacionado

- [[Cognee como memória dos agentes e do time]]
- [[2026-09-10 Memória de fatos do agente (agent_facts)]]
- [[CrewAI vs LangGraph para o Fluxo Agêntico]]
- [[Como deve funcionar o molde de agente]]
- [[Construtor de agentes pelo MCP]]
- [[Mem0 - Introduction]]
- [[Agent Flow]]
