---
type: project
status: active
phase: build
updated: 2026-12-18
aliases: [LiveAgents, fluxo, fluxo de agentes, agent architecture, the agent project, A10 & A14]
tags: [agents, llm, automation, onboarding, research]
---

# Agent Flow

> [!abstract] Research phase (2026-08-17) → **build phase** (as of 2026-09-01)
> Authoritative spec: [[Fluxo Agêntico project instruction]] (per-agent detail for
> all 14). Architecture: [[Fluxo Agêntico diagram]]. Agenda and open questions
> from the research phase: [[What should the Agent Flow research phase study]] (arquivada, `superseded` 2026-10-22).
> A10 Portfolio + A14 PM Agent moved into a live PoC (three parallel fronts),
> already with real GitHub/Linear access and a proactive digest running on a
> Vercel Cron in pairing — see the chronological callouts below.

> [!warning] LiveAgents parado à espera do plano do CTO — msilva, 2026-11-30
> Fora dos combinados de dezembro até [[Thiago Saldanha]] definir o que
> planeja para o projeto. Saem do mês a PRO-1384 (retrato diário na memória
> permanente, prazo 05/12 no Linear) e as limpezas PRO-1500 a 1506. Ver
> [[2026-11-30 Combinados de dezembro (prep)]].
>
> **2026-12-02 — a 1:1 com o CTO não desbloqueou.** Apesar do título
> "Fluxo Agentico", o que ele pediu foi um agente novo e separado
> ([[Agente de Revisão de Código]]), não um plano para este projeto
> (msilva, 2026-12-03). Ver [[2026-12-02 1-1 Matheus - Thiago]].
>
> **Corrigido no lint de 2026-12-10 — "parado" não vale mais para o
> repositório.** Continua fora dos combinados, mas o repo segue ativo: o
> [[Agente revisor de código]] é um agente do LiveAgents e roda aqui (msilva
> "seguiu com o que já existia no fluxo agêntico",
> [[2026-12-08 1-1 Matheus - Gabrielle]]); o LiveAgents saiu do Supabase para o
> banco do Google Cloud em 2026-12-07, e a PRO-1803 (registro único do que os
> agentes fizeram) entrou na semana — ver
> [[2026-12-07 Weekly - Projetos e Tarefas (prep)]].
>
> **2026-12-16 — leitura da Gabi e de msilva no checkpoint do PDI.**
> [[Gabrielle Ferreira]]: o projeto "ficou muito abstrato e era fácil se
> perder nele". msilva: se o projeto seguir, é como plataforma de agentes,
> como o Saldanha já disse (unverified: palavra exata na transcrição). A
> prioridade do início de 2027 são os agentes de segurança, não este
> catálogo. Ver [[2026-12-16 PDI Matheus - Gabrielle]].


> [!note] Memória dos agentes repensada, em conversa — msilva, 2026-12-04
> Direção em teste, sem ADR nem código: memória é conhecimento, não histórico;
> o que aconteceu vai para um ledger (tabela operacional de logs), cada agente
> tem memória própria (Mem0 por padrão) e há uma memória institucional por
> tools em comum. Ver [[Memória dos agentes é conhecimento, não histórico]].

> [!danger] A5 Watcher deprioritized — msilva, 2026-08-24
> [[2026-08-24 Deprioritize A5 Watcher as first-agent candidate]]: it's one
> of 14 agents, not a special focus — as a first-agent candidate or as
> active design. Everywhere A5 gets detailed treatment below (design paths,
> cost lever, Gabrielle/Luís tension) is preserved as history, not a
> standing priority.

> [!tip] Building starts with A10 Portfolio — msilva, 2026-08-24
> [[2026-08-24 Start Agent Flow with A10 Portfolio]]: four independent
> readings (Gabrielle, Luís, Carol, msilva's own pain) converge, and msilva
> commits. Same conversation
> ([[2026-08-24 Agent Flow discovery with Carol]]) surfaces real gaps in
> A10's data sources — Maria Fernanda Lemos's day-to-day work and João
> Victor Andrade's CRM backlog live in no system shared with the team
> (**refined 2026-08-25**: João Victor's own system, ClickUp + a Claude
> roadmap file, turns out more tracked than the original "personal
> spreadsheet" framing — see the tip further down), only Linear covers
> project-shaped work — and a genuine disagreement with Luís's 2026-08-20
> verdict on which agents are "transversal": Carol thinks **A10
> (prioritization) is transversal, A11 (usage analysis) is not** (needs a
> shipped product, so it's post-launch not construction-phase), where Luís
> found only **A13** transversal. Also new: Carol says **A12 Data Gov isn't
> this team's job** at all (belongs to the data team); and a low-confidence
> exchange where msilva's own words seem to reopen the A3=A9 merge rather
> than confirm it — flagged, not treated as a real reversal.

> [!info] Same pain named to a vendor, 2026-08-25 — attribution corrected
> [[2026-08-25 Bossabox AI transformation discovery]]: msilva and Luís were
> both on this call, picked up on Carolina's mic — the transcript can't
> reliably tell the three of them apart (corrected 2026-08-25, downgrading
> an earlier "independent third channel" reading). Someone on the Livemode
> side, pitching to external vendor [[Bossabox Engagement]], names
> *"nada atuando no grande [...] de olhar para a área como um todo"* —
> A10 Portfolio's exact gap — the day after msilva committed to it
> ([[2026-08-24 Start Agent Flow with A10 Portfolio]]). If that was msilva
> or Luís, it's restating the case rather than corroborating it from
> outside. Two pains surface either way that aren't yet designed for
> anywhere in the 14 agents: **predictability of AI-assisted delivery** as
> a metric (a team shipping a constant N per period, not raw tokens/commit
> size), and **post-launch usage-effectiveness** — did a prioritized,
> shipped feature actually get used — which overlaps with A11 Product and
> is a concrete instance of Carol's own 2026-08-24 argument that usage
> analysis is post-launch, not construction-phase.

> [!tip] Mafê 1:1 leans A4 Teacher toward standalone, not nested skill — 2026-08-25
> [[2026-08-25 Agent Flow discovery with Mafê]] (only Mafê — the planned
> joint session with João Victor split; his half is deferred). Every
> worked example of her real support practice is a judgment call (how far
> to break a task down, when to redirect to the technical layer, when a
> pattern is institutional-scale) — reasoning toward a decision, not
> plain relay of information. Leans the agir/informar heuristic toward
> **A4 staying a standalone agent**, addressing the reopened warning
> below, though not fully confirmed (only structured Granola notes so
> far, not the full transcript). Also reinforces the A6 Curator overlap
> with two concrete examples (Google Earth Studio tooling gap, scattered
> Instagram/Twitter search), and **partially answers** the A10
> data-source gap: her demand intake does live in a shared system
> (Airtable), though the specific untracked piece Carol flagged — skill
> progression / support-interaction logging — is still unconfirmed.

> [!tip] João Victor 1:1 — CRM backlog is more tracked than thought, macro-visibility gap confirmed — 2026-08-25
> [[2026-08-25 1-1 Matheus - João Victor]] (second half of the joint session
> planned in
> [[Meeting prep - Agent Flow discovery with Mafê and João Victor - 2026-08-25]]).
> **Corrects the "personal spreadsheet" framing**:
> his CRM backlog actually lives in a defined ClickUp pipeline, fed by a
> Claude-hosted roadmap file, with an N8N+Slack automation already
> running — more tracked than the secondhand description suggested, just
> not shared with the team. He relays (secondhand) that Gabrielle
> specifically named a **macro/aggregate-view gap** despite his automation
> giving good micro (per-card) visibility — a concrete, independent
> restatement of A10 Portfolio's exact purpose. Same-day parallel to the
> Mafê 1:1 above: another live human precedent for A2's complexity
> classification (his baixa/média/alta triage of walk-up requests) and
> another instance of A1's channel-fragmentation pattern (people
> approaching him directly, no formal channel). He's decided to raise a
> ClickUp→Linear migration with Carol this week — a third individual-tool
> migration candidate alongside the proxy, not yet decided.

> [!tip] A product-watching agent's scope, sketched in a real discussion — 2026-08-27
> [[2026-08-27 Recap da Semana]] (low transcription confidence, four
> attendees collapsed into one Gemini label): Maria Fernanda raises a
> genuinely unresolved question about [[LiveScript]] — should the team
> proactively prune complex, barely-used features, or stay purely
> reactive? msilva's response (his content, high confidence) draws a new
> line not yet in this wiki: **internal build/code-quality monitoring**
> (noticing disproportionate complexity for actual usage — the team's own
> job) versus **user-facing usability prioritization** (primarily the
> users' job to raise, unless feedback volume becomes overwhelming). He
> names this explicitly as input toward **one of the agents Agent Flow
> needs to build** — a product-watching agent, bearing on A5 Watcher/A11
> Product's still-unsettled scope. Also: msilva describes his own ad hoc
> practice of connecting Linear to Claude Code so it proactively flags
> at-risk dates — a live precedent for exactly what A10/A14 are meant to
> formalize for the whole team, not just himself.

> [!tip] Bossabox's Assessment method cross-read, 2026-08-26
> [[What Bossabox's Assessment suggests for Agent Flow]]: confirms the
> automated-QA gap below isn't just deliberate; offers DORA/VSM as a
> ready metric vocabulary for A10; independently validates the
> [[Agents read primary sources]] design call; and names an unowned
> bus-factor risk pattern (Luís on GCP, Arthur on the matriz schema)
> nobody currently tracks.
>
> **DORA read direct from the source, 2026-09-21**: [[DORA Metrics Guide]]
> — the official framework is actually **5** metrics now (throughput:
> change lead time, deployment frequency, failed-deployment recovery time;
> instability: change fail rate, and a new one, deployment rework rate),
> not the classic 4 Bossabox's deck cited. No numeric Elite/High/Medium/Low
> thresholds on that particular DORA page. Still open whether A10 adopts
> this vocabulary outright.

> [!tip] M1 scope settled — A10 + A14 together, PoC first — msilva, 2026-08-24
> [[2026-08-24 Build A10 and A14 together, PoC first]]: answers the "one
> build or two" question the A10 decision above left open. A10 Portfolio and
> A14 PM Agent build together as **M1**, gated by a PoC that extends the
> LangGraph-vs-Claude-Code prototype Luís already tasked to cover both
> agents. Each still gets its own actor→input→output spec; A14's scope is
> narrowed for this phase since its full spec presupposes a pipeline
> (A1/A2/A7/A8) that doesn't exist yet.

> [!tip] Desenho da PoC fechado em três frentes leves — msilva, 2026-08-26
> [[Como implementar a PoC do A10+A14 (LangGraph, Skill, Agent SDK)]]: a PoC
> deixou de ser "framework é necessário" (essa pergunta só se resolve nos
> agentes de pipeline, tipo A7→A8→A9) e virou "ter algo palpável + opções em
> mãos". Três implementações leves, nenhuma "principal": LangGraph, Skill do
> Claude Code (uso pessoal/interativo), Claude Agent SDK (serviço autônomo).
> Caso de teste: o Farol, não a reunião inteira com a Carol.
> **Repositório definido, mesmo dia**: as três frentes moram num repo só —
> local `C:\Users\msilva\projects\livemode-fluxo-agentico`, remoto
> `git@github.com:tech-livemode/livemode-fluxo-agentico.git`.
>
> **Corrigido 2026-08-31**: o repo foi transferido pra
> `github.com/livemode-org/livemode-fluxo-agentico` — `livemode-org` é a
> organization já conectada à integração GitHub do Linear, ao contrário
> da conta pessoal `tech-livemode` onde o repo vivia antes. Motivo e
> contexto completo: [[2026-08-24 Build A10 and A14 together, PoC first]].

> [!tip] Vocabulário — três termos, três usos, sem sobreposição — msilva, 2026-08-27
> Percebido escrevendo uma mensagem pro time: **"Fluxo Agêntico"** e o termo
> técnico "fluxo"/workflow colidiam na mesma frase. Resolvido sem renomear o
> projeto (custo alto pra um problema só de vocabulário):
> - **"Fluxo Agêntico"** — nome próprio, só quando aponta pro projeto/
>   iniciativa em si (links do Linear, títulos).
> - **"sistema agêntico"** — como nos referimos à arquitetura toda (os 14
>   agentes) em prosa, no dia a dia.
> - **"workflow"** (inglês, não traduzido) — o termo técnico pro padrão de
>   passos fixos dentro de um agente, contraposto a "agent"
>   ([[Desenho do agente LangGraph para A10+A14]]). Nunca "fluxo" sozinho
>   pra esse sentido.
>
> Mesmo padrão de colisão de nome já resolvido antes pro [[Farol]] vs.
> [[AI status reporting on Linear]]. Termos técnicos de desenho (sinal,
> contrato, ticket graph, ports and adapters...) ficam num glossário à
> parte: [[Vocabulário do Fluxo Agêntico]].

> [!tip] Desenho técnico da frente LangGraph fechado — msilva, 2026-08-26
> [[Desenho do agente LangGraph para A10+A14]]: padrão **"agent"**, não
> "workflow" (`create_agent`, não grafo desenhado à mão — a ramificação real
> do Fluxo Agêntico só existe no sistema inteiro, não dentro do A10/A14
> isolados); A10 e A14 como agentes independentes, A14 despachado por projeto;
> toolset determinístico pros critérios computáveis (evita erro de aritmética
> de data) e livre pros de julgamento; progresso do A14 calculado por
> milestone, não issue/subtask, pra não repetir a subtask blindness já
> documentada em [[AI status reporting on Linear]]; **modelo OpenAI**,
> resolvendo as pendências de API key da síntese-mãe. Mapeado em
> [PRO-392](https://linear.app/projetos-livemode/issue/PRO-392/implementar-poc-em-langgraph).

> [!note] Luís pede capacidades específicas por agente e documentação compartilhada — 1:1, 2026-08-26
> [[2026-08-26 1-1 Matheus - Luís (agentes A10-A14)]]: antes da sessão de
> design técnico acima, Luís questiona o argumento de msilva pra pular
> LangGraph (ele também suporta zero-determinismo) e pede uma referência
> resumida da decisão com critérios claros — provavelmente o gatilho direto
> da pesquisa `workflows-agents` que aparece na síntese acima, mesmo dia.
> Reforça de novo a distinção trigger/input ([[Agent Harness Template]]) e
> nomeia o problema central dos 14 agentes: descritos de forma macro, sem
> capacidades específicas listadas — analogia de "agente como funcionário
> novo," precisa de objetivo claro e entrega de valor definida. ~~**Questão
> em aberto, ainda não resolvida em nenhuma síntese**: se o agente precisar
> ser conversacional (Slack, chat interno, Telegram), a escolha LangGraph
> vs. agente autônomo ainda se sustenta? A síntese acima assume uso CLI
> single-shot, não conversacional — não é a mesma pergunta.~~
>
> **Respondida na prática, 2026-09-10** (achado no lint, não afirmado
> explicitamente em nenhuma página até agora): as 6 decisões da sessão de
> código do mesmo dia (ver [[2026-09-10 A10 - critérios julgados por skill, não determinísticos em Python]])
> tratam A10 rodando em **modo chat de verdade** — `list_initiative_summaries()`
> liberado pro chat, skills sempre incluídas no prompt composto em vez de
> dispatch por critério — não CLI single-shot. LangGraph sustenta os dois
> modos (chat e batch) no mesmo agente; a pergunta original tratava os dois
> como mutuamente exclusivos, e não são.

> [!tip] A10/A14 caminham pra proatividade real — msilva, 2026-08-31
> [[2026-08-24 Build A10 and A14 together, PoC first]] (seção "Proatividade
> decidida 2026-08-31"): de "publica quando alguém roda" pra "o agente
> notou sozinho e avisou o time". Três eixos separados — gatilho, publicação,
> julgamento (o terceiro já resolvido antes). Decidido: **Vercel Cron
> diário** como gatilho; **publicação sem gate de pré-aprovação** (A14 no
> status update nativo do projeto no Linear, A10 em comentário na issue),
> correção acontece depois, publicamente; regras de anonimização/pergunta
> no conteúdo do A10; controle de ruído (skip-se-nada-mudou no A14,
> dedupe/cooldown no A10) virando requisito por causa do cron diário.
> Handoff de implementação ficou só na conversa, por pedido de msilva —
> não virou arquivo no repo.
>
> **Revertido 2026-09-01**: Luís reclamou que comentário automático por issue
> polui a issue. A10 para de usar `commentCreate` e passa a publicar, como o
> A14, um status update agregado por projeto (`projectUpdateCreate`) — mesmo
> gatilho e julgamento, só o "onde" da publicação do A10 muda. Detalhe
> completo na mesma seção da decisão.

> [!tip] A10/A14 ganham acesso real ao GitHub — msilva, 2026-08-31
> [[2026-08-31 A10 e A14 ganham acesso real ao GitHub]]: testando o A14 no
> chat, "não tenho acesso ao repositório" era literalmente verdade. Agora
> os dois navegam arquivos, commits, PRs/CI e métricas do repo mapeado via
> `Project.externalLinks` do Linear (fonte de verdade, sem dict manual).
> **Correção 2026-09-01**: wiring de acesso a repo extraída pra
> `repo_tools.py`, separada dos tools de domínio de cada agente.

> [!tip] Molde de agente e SOUL ganham desenho próprio, cruzado com a ontologia da Bossabox — msilva, 2026-09-01
> [[Como deve funcionar o molde de agente]]: conversa com Luís levanta duas
> questões — dashboard não-programático pra configurar a Soul, e um **molde
> de agente** reutilizável/instanciável, generalizando o
> [[Agent Harness Template]] (Trigger/Trigger Channel → Input → Harness →
> Output) em contrato
> configurável. **SOUL resolvida em V1** como fonte comportamental
> independente do `system_prompt`, persistida em tabelas com composição
> plana — ver [[2026-09-01 Modelar SOUL em tabelas com composição plana]].
> Mesmo dia, cruzado com a camada de ontologia que a [[Bossabox Engagement]]
> chegou na OS V2: peças equivalentes já existem no Fluxo Agêntico (contrato/
> ports-and-adapters, o próprio Harness Template), mas faltam generalizar o
> mapeamento DTO≠domínio além do Linear e dar dono à "memória do sistema
> agêntico" — a mesma lacuna sem dono desde 2026-08-20 (ver
> [[Vocabulário do Fluxo Agêntico]]). **Priorizada e rastreada, mesmo dia**:
> msilva decide
> atacar a lacuna de memória primeiro (DTO≠domínio já tem padrão pra copiar,
> memória não tem nenhum); como Luís pediu em 2026-08-20 pra não desenhar
> memória antes de assentar as entidades, o passo criado não é desenho —
> é revisitar com ele se essa objeção ainda se aplica. Spike PRO-517.
> **Lacuna 1 auditada no código real, mesmo dia**: não é silo completo — só
> o Pull Request era modelado duas vezes sem relação entre si (`GithubPR`
> dentro de `Issue` vs. dict solto de `get_pr_status`), já unificado.
> `Issue`/`Project`/`Milestone` não precisam de generalização agora — já são
> tipos genéricos, só não têm uma segunda fonte competindo por eles ainda. O
> resto do dado do GitHub (arquivos, commits) fica cru de propósito — é
> "sinal" pro LLM, não domínio.

> [!tip] Estado real do código auditado direto no repo, bem à frente do que a wiki registrava — 2026-09-02
> msilva pediu uma leitura do repo `livemode-fluxo-agentico` (branch
> `langgraph`) pra responder "como está a arquitetura de A10/A14" — achado:
> o código está bem além do último ponto registrado aqui (SOUL "desenhada,
> não implementada", 2026-09-01). Direto do código, não de conversa:
>
> - **SOUL em produção**, com dashboard admin e trava de confirmação
>   explícita pra promover em `production` — ver
>   [[2026-09-01 Modelar SOUL em tabelas com composição plana]] (seção
>   "Implementação" adicionada nesta mesma auditoria).
> - **Anticorruption layer mais avançada que a Lacuna 1 sugeria**:
>   `domain.py` (vocabulário puro: `Issue`/`Project`/`Milestone`) +
>   `linear_adapter.py` (único tradutor `linear_client.py` → domínio) —
>   `a10/rules.py`/`a14/rules.py` não conhecem mais o shape do Linear.
> - **Chat com memória real** — `chat_a10`/`chat_a14` usam
>   `PostgresSaver` (checkpointer do LangGraph) com `thread_id` por
>   conversa, expostos no frontend (`chat-panel.tsx`). Isso não era
>   necessidade prevista no desenho original ("CLI single-shot, sem
>   thread_id") — virou produto (dashboard interativo), não só relatório.
> - **Modelo trocado para `gpt-5.6-luna`** via API Responses
>   (`ChatOpenAI(..., use_responses_api=True)`), não mais `gpt-5.4` — não
>   documentado em nenhuma síntese existente.
> - **Digest por projeto do A10 confirmado implementado**, não só
>   decidido: `cron.py::_publish_a10_project` publica um
>   `projectUpdateCreate` agregado por projeto, com dedupe e cooldown de
>   7 dias via `a10/memory.py` — bate com o "Revertido 2026-09-01" acima.
> - **Harness de avaliação real**: `soul/eval_datasets.py` +
>   `soul/eval_experiment.py`, Langfuse Datasets/Experiments — não
>   registrado em nenhuma síntese.
> - **Parcialmente resolve a lacuna de "memória do sistema agêntico"**
>   nomeada em [[Vocabulário do Fluxo Agêntico]] (Luís, 2026-08-20) — mas
>   só a fatia de **memória comportamental/config** (SOUL: como o agente
>   se porta) e **memória de domínio entre execuções** (snapshot do
>   último relatório do A14, histórico de sugestões do A10). A fatia que
>   ainda falta — **acumular "sinal" entre agentes diferentes** (A7
>   consultando o que A5/A10/A11/A12 já observaram) — segue sem dono,
>   sem mudança aqui.

> [!tip] A10 para de expor detalhe de issue, encaminha pro A14 — Luís, 2026-09-02, implementado mesmo dia
> [[2026-09-02 1-1 Matheus - Luís]]: Luís deu feedback sobre o dashboard de
> portfólio do A10 (18 itens, critérios: item estagnado, gargalo de
> capacidade, priorização desalinhada, escopo descontrolado) — **portfólio
> não deveria descer a nível de tarefa**. Gestão de portfólio é visão
> gerencial (métricas, o todo); gestão de produto é granular (nível de
> tarefa e detalhe). Misturar os dois deixa os agentes "capengas," na palavra
> dele.
>
> **Implementado e testado no mesmo dia**: digest publicado, dashboard e chat
> do A10 pararam de expor issue específica — só agregado (contagem por
> critério, tendência, concentração de carga); pergunta de issue específica
> no chat é redirecionada pro A14. A leitura interna de issues cruas não
> mudou, só o que é exposto. Detalhe completo, arquivos mexidos e teste ao
> vivo do redirecionamento:
> [[2026-09-02 A10 para de expor detalhe de issue, encaminha pro A14]].
>
> **Nuance que essa implementação não fecha**: msilva ainda tinha pedido que
> Luís trouxesse fontes e argumentos (inclusive resposta de IA "crua," sem
> viés) pra embasar a fronteira PM vs. Portfolio antes de fechar a **direção
> de produto** do A10/A14 — isso ainda não foi recebido. O que foi
> implementado é a regra de interação mais estreita que Luís já tinha dado
> como exemplo, não necessariamente a versão final e mais ampla da
> fronteira.

> [!tip] Organização do projeto no Linear — renomeado, M1 replanejado, cluster SOUL fechado, 2026-09-03
> msilva renomeou o **projeto** do Linear de "Fluxo Agêntico" pra **"A10 & A14"**
> — a **Initiative** continua se chamando "Fluxo agêntico" (o guarda-chuva dos
> 14 agentes); o projeto agora nomeia especificamente o escopo do M1. **M1
> ganhou target date novo, 2026-09-15** (o antigo, 31/08, tinha estourado).
> Auditoria completa do board (33 issues) cruzada com o código real
> (`livemode-fluxo-agentico`, 80 commits) achou o cluster de 9 issues da SOUL
> (PRO-503 a PRO-511, criadas em bloco 2026-09-01) preso em Triage sem
> milestone, apesar do módulo já estar implementado — confirmado issue a
> issue contra o código (`soul/render.py`, integração em `a10/agent.py`/
> `a14/agent.py`, gate de confirmação pra `production`, 25/25 testes do
> módulo passando) e movidas todas pra **Done, dentro de M1**; PRO-503
> (a mãe) reparentada de PRO-377 (comparação de abordagens de PoC, onde não
> fazia sentido) pra **PRO-374** (o guarda-chuva de construção do M1).
> Restam no board: cancelar as vias alternativas abandonadas (PRO-393 Skill,
> PRO-394 Agent SDK, PRO-395, e o próprio PRO-377), renomear 6 issues com
> nome de colega no título, preencher Estimate/label em massa, e postar um
> status update novo (os 4 existentes, incluindo o de hoje, foram arquivados
> — o projeto está sem status ativo visível). Pausado aqui por decisão de
> msilva ("acho que tá de boa") — não é uma decisão de não fazer, só parou
> por ora.

> [!danger] Cron falhava em silêncio quando o Postgres caía — achado e corrigido, 2026-09-03
> [[2026-09-03 Cron do A10-A14 parava em silêncio quando o Postgres caía]]:
> investigando um erro de login pontual, achado que **o cron das 07:00 UTC
> desse dia tinha falhado de verdade** — `ConnectionTimeout` contra o
> Postgres (Supabase) derrubava o app inteiro na inicialização, sem publicar
> nenhum digest e sem deixar rastro nenhum além dos logs brutos da Vercel
> (o próprio histórico do dashboard depende do Postgres). Corrigido:
> timeout de conexão explícito (10s), o app não cai mais inteiro se o DB
> falhar, e o cron agora publica um alerta no Linear (visível no Slack) em
> vez de morrer em silêncio. Validado com unit tests, um teste de timeout
> isolado e um teste ao vivo que publicou o alerta real. Commit `9587d9a`
> na branch `langgraph`, ainda local. Fecha o "gap de silêncio" apontado nas
> pendências de [[2026-08-24 Build A10 and A14 together, PoC first]].

> [!tip] Doc de fronteira A10×A14 chega, pedido cumprido — Luís, 2026-09-04
> [[Fronteira A10×A14 (informação e métricas)]]: material que msilva pediu
> ao Luís em [[2026-09-02 1-1 Matheus - Luís]] — resposta de IA "crua, sem
> viés" sobre a fronteira PM (A14) vs. Portfolio (A10). Não contradiz a
> regra já implementada
> ([[2026-09-02 A10 para de expor detalhe de issue, encaminha pro A14]]);
> confirma ela como o caso mais estreito de um modelo
> mais amplo (níveis de informação N0–N4, painel de métrica próprio por
> agente, permissões de escrita por nível). **Achado mais concreto**: o
> doc nomeia uma lacuna real, e a auditoria direta no código confirma que
> ela existe — falta um **loop de retorno A14→A10**. Hoje `run_a10` só lê
> o backlog do Linear; o efeito medido de uma entrega do A14 nunca sobe
> para o A10 decidir o próximo ciclo de portfólio. Fonte completa:
> [[A10 A14 Fronteira, Informação e Métricas]]. Ainda não é decisão —
> desenho de como fechar esse loop (definição de "efeito medido", contrato
> de dado, cadência) segue como próximo passo, não iniciado.

> [!tip] Discovery A1/A2 com Gabrielle — panorama de dados legados e GPT priorizador achado — 2026-09-15
> [[2026-09-15 Discovery A1 e A2 com Gabrielle]]: discovery do projeto A1 & A2
> (PRO-543/544), aproveitando pra também cobrir PRO-595. Gabrielle detalha a
> origem do Airtable como sistema legado — todo o histórico de projetos
> anterior ao "marco zero" da migração pro Linear
> ([[2026-08-14 Migrate project management from Jira to Linear]]) vive só lá,
> e continua recebendo tarefas soltas hoje, inclusive via ferramenta própria
> dela, que ainda cria no Airtable em vez do Linear. **Corrige**
> [[2026-09-14 Carolina - Matheus (critérios A10-A14)]]: os "critérios já
> definidos" que Carolina mencionou não são esforço/ganho/risco prontos pra
> reusar — são a fórmula ponderada de um GPT customizado que Gabrielle
> mesma construiu (valor pro negócio peso 2, escalabilidade/economia de
> tempo/complexidade peso 1), que ela própria considera obsoleta. **A
> filosofia por trás não foi descartada**: "testar primeiro é dar
> autonomia," projeto não é permissão pra agir, matar rápido em vez de
> escalar cedo — prompt completo colado por msilva no apêndice da reunião,
> candidato a insumo direto pro A2/A7 (decidir projeto vs. teste pequeno),
> independente da fórmula obsoleta. Ver
> [[A10 avalia saúde, não prioriza portfólio]]. Nomeia as dores reais do A1
> (zero visibilidade unificada de demanda, roteamento hoje depende de
> conhecimento tribal de quem está há mais tempo) e uma ideia inicial de
> expor o A1 como bot na Vercel/Slack, formato ainda não decidido — msilva
> vai pensar nas opções e marcar a reunião de critérios com Carol e Luís.
> Achados ainda não levados pro Linear, revisão pendente.

> [!important] Dev do A1/A2 começa — identidade por agente, resposta imediata, desenho A1→A2 — 2026-09-15
> [[2026-09-15 Proxy e Fluxo Agêntico com Luís]], mesmo dia da discovery com
> Gabrielle acima: dev do A1/A2 começa oficialmente hoje (já previsto em
> [[2026-09-10 1-1 Matheus - Luís]]). Duas decisões de produto, convicção
> forte de Luís — ver
> [[2026-09-15 Agente voltado a usuário externo precisa de identidade própria e resposta imediata]]:
> - **Cada agente que fala com usuário externo tem identidade/persona
>   própria** (nome, foto) — não dá pra adiar, porque a primeira resposta
>   ao usuário já compromete essa escolha.
> - **A1 Receptor responde quase na hora** (poucos minutos), mesmo que a
>   classificação/decisão real venha depois — *"se demorar 4 minutos [...]
>   já não valeu a pena."*
>
> **Design mais concreto do A1→A2**: A1 classifica tipo rápido (bug,
> feature, dúvida, investigação, pedido de projeto); A2 faz a análise
> contextual (Linear + GitHub + logs + código) e decide a rota — risco 1
> vai pra esteira automática (abre PR, humano só aprova), risco maior gera
> issue no fluxo de dev normal. Luís, sem se comprometer, sugere simplificar
> A1+A2 num agente só pra começar, quebrar em dois depois se ficar evidente
> que faz coisa demais — mesma lógica de "avança e descobre" já usada em
> outras decisões deste projeto.
>
> **Tensão nova, não resolvida**: msilva enxerga ligação entre os critérios
> de classificação do A2 (complexidade de uma demanda) e os critérios de
> priorização de portfólio do A10 (mesmo tema da discovery com Gabrielle,
> acima) — mesma análise de complexidade, achava ele. Luís discorda —
> profundidades diferentes, classificador rápido vs. decisão que exige mais
> contexto — mas admite baixa convicção dos dois lados. Em aberto.
>
> **Correção de escopo**: msilva presumiu inicialmente que A1/A2 seriam
> abertos pra qualquer demanda de qualquer área da empresa (lendo a
> discovery com Gabrielle nesse sentido). Luís corrige — escopo é só os
> sistemas internos do próprio time (LiveScript, Orca, o proxy, etc.) com
> usuário interno da empresa, não qualquer demanda de qualquer área.
>
> **[[Claude Agent SDK]] ganha resposta e um limite novo**: Luís confirma
> que "a dinda" (referência de 2026-08-19) é um fluxo pessoal
> LangGraph+Claude Code, já funcionando — mas ele não vai poder usar a
> API/assinatura do próprio Claude Code comercialmente, precisa da API da
> Anthropic direta, custo maior.

> [!important] A1+A2 vira um agente só, "Intake" — design doc fechado, msilva, 2026-09-16
> [[Design Doc — Intake]]: construído em chat, seção por seção, com a skill
> `design-doc` (baseada em [[How to Write an Effective Software Design Document]]).
> **Resolve a Open Issue "A1+A2 um agente ou dois?" a favor de um agente único**,
> chamado **Intake** — as duas responsabilidades (captar/catalogar vs. buscar
> contexto/classificar) seguem existindo como estágios internos, não como
> agentes numerados separados. Objective/Goals/Non-goals/Interfaces/Scenarios/
> Constraints todos fechados; 5 Open Issues residuais (onde mora o catálogo
> central — Linear Triagem, Airtable ou outro; ack sem destinatário quando a
> demanda é lançada direto numa base; schema do catálogo; persona própria;
> canal de exposição). **Escopo do agente ficou mais estreito do que o desenho
> original**: não avalia risco de execução, não decide esteira automática de
> PR, não decide priorização de portfólio — resolve por tabela a tensão
> A2×A10 que estava em aberto (ver [[A10 avalia saúde, não prioriza portfólio]]).

> [!tip] Saída do A10/A14 precisa virar recomendação, não só descrição — Luís, 2026-10-01
> [[2026-10-01 1-1 Matheus - Luís]]: revisão das análises de projeto em
> produção. Problema nomeado: os agentes descrevem o que os dados
> significam (estágio errado, entrega atrasada), mas não dizem o que fazer
> com isso — falta a camada de recomendação acionável. Exceção boa, já
> encontrada em produção: o Pulso gerou "revisar e decidir o PR aberto há
> 12 dias ou registrar explicitamente o próximo passo" — exatamente a
> forma esperada. Luís mandou um formato alternativo (mais direto, tipo
> resumo de status) que msilva recebeu bem, não como versão final. **A
> causa de alguns projetos não gerarem recomendação nenhuma ainda não foi
> investigada** — próximo passo de msilva. Mesma conversa: Luís começou a
> remover a numeração de milestone (`M1 -`, `M2 -`) nos próprios projetos —
> atrapalha mais do que ajuda na hora de reordenar — ainda não é padrão
> fechado pro time, só uma experiência em andamento; ver
> `linear-a1-a2-project` (memória, não página da wiki) pra a convenção de
> numeração ainda vigente no projeto A1 & A2.
>
> **Abertura de Open Issue 1 do [[Design Doc — Intake]]**: na prática, o
> catálogo central do Intake já foi implementado em **Supabase** — mas essa
> escolha, junto com trocar o front de Next.js por **Cloudflare Workers**,
> foi feita e justificada tecnicamente sem passar pela norma de
> [[2026-08-18 Bring options to Luís before deciding, communicate async and often]]
> primeiro. Luís já tinha dito, numa reunião sem registro algumas semanas
> antes, que o time não usaria Supabase — msilva simplesmente esqueceu,
> confirmado por ele mesmo no mesmo dia. Pediu a msilva um estudo
> comparativo Supabase vs. Neon/Cloud SQL antes de considerar essa escolha
> assentada. Também nesse
> 1:1: desenho de testes end-to-end com Playwright (determinísticos, a
> cada PR, sem depender do Airtable de produção/sandbox) como próxima
> frente técnica pra msilva e Yasmin — briefing ainda por escrever por
> Luís.

> [!warning] Reports do A14 pausados para iteração de formato — Carolina, 2026-10-05
> [[2026-10-05 Carolina - Matheus (feedback reports A14)]]: revisão de produto dos status updates semanais do A14. Carolina
> pede três blocos (o que não deu pra medir por falta de dado · alertas e
> progresso · sugestões), sem "resumo", e "nenhuma movimentação" como
> alerta. Vários sinais conferidos ao vivo saíram errados (prioridade
> urgente, atraso de milestone, vazão zero sem estimate). msilva pausa o
> envio automático e pede ao grupo que valide o novo formato pelo preview
> do dashboard (não reenvia a última rodada)
> ([PRO-860](https://linear.app/projetos-livemode/issue/PRO-860/pausar-a-publicacao-semanal-do-a14-e-reenviar-a-ultima-rodada-com-o));
> os bugs viram mapeamento pra investigação
> ([PRO-861](https://linear.app/projetos-livemode/issue/PRO-861/investigar-sinais-errados-nos-status-updates-do-a14-prioridade-atraso)).
> Estágio de ciclo de vida sai da **análise** do A10/A14 por enquanto, mas
> continua como campo (msilva, mesmo dia). Em aberto: agente "pré-requisito" de completude de dados; sistemas em
> manutenção (ORCA, LiveScript) talvez precisem de outro agente, não do A14.

> [!important] msilva vira dono único do projeto — transição do Luís, 2026-10-07
> [[2026-10-07 Matheus - Luis (Transição)]]: na saída do [[Luís Fernandez]]
> da empresa (**confirmado 2026-10-13: último dia só no fim de outubro/2026**,
> não já em 2026-10-07 — essa data foi a reunião de transição/divisão de
> projetos, ele segue presente), Agent Flow fica com msilva (junto com o
> [[Airtable Proxy]]) — ver
> [[2026-10-07 Divisão de projetos na transição de Luís]]. Luís era até aqui
> o contato técnico primário em paralelo a
> msilva; passa a não ter papel ativo *decisório* neste projeto, mas segue
> presente e pedindo coisas pontuais (ver callout abaixo).

> [!tip] Luís pede comparação LangGraph vs CrewAI — 2026-10-13
> Levantado em chat, consistente com ele seguir presente até o fim do mês.
> Comparação completa em [[CrewAI vs LangGraph para o Fluxo Agêntico]]:
> confirma que o repo já roda LangGraph+LangChain+Langfuse nos 4 agentes
> (intake, prioritizer, project_reporter, portfolio_analyst), memória hoje
> determinística (Linear + checkpoint Postgres, sem busca vetorial). CrewAI
> ganharia um sistema de memória opinativo (LanceDB + LLM em toda
> gravação/recall) e menos trabalho de orquestração — mas só valeria a
> troca se surgir um padrão real de "comitê de personas" colaborando no
> mesmo turno, que hoje não existe nos 4 agentes. **Em aberto**, msilva
> volta nisso depois.

## Philosophy and build strategy

From [[Fluxo Agêntico project instruction]] — this is the spec, and it overrides
the verbal descriptions the rest of this page was originally built from.

**AI-First.** *"A IA é o meio de execução, não apenas um assistente."* Autonomous
agents write code, build automations, deploy, monitor, and teach. **Humans are
strategic approvers and quality refiners**, not operators. This settles the
deterministic-versus-autonomous question below in favour of autonomy with human
approval gates.

**Anarchic first, integrated second.** *"A estratégia de construção é anárquica
primeiro, integrada depois."*

- **Phase 1** — each agent built independently, closed scope, validated in
  isolation, **running in production individually even without integration**.
  Explicit goal: no cross-dependency.
- **Phase 2** — wire them per the architecture; A6 begins capturing from
  everything; the transversal intelligences start running in parallel.

**This means an agent with no consumers is buildable by design.** Any concern that
A5 needs A3, or that A6 must come first, is answered by the strategy rather than
by sequencing.

**Working method**: one conversation per agent or per connection. Each agent is
specified as **inputs/outputs · what it consults and feeds · success criteria ·
limits (what it does not do)**. That four-part frame is the shape the
"understanding of each agent" deliverable should take.

A proposed multi-agent architecture to automate how msilva's area receives,
classifies, and executes demands. msilva's **second onboarding track**, running
in parallel with the [[Airtable Proxy]] but with no delivery deadline —
[[2026-08-10 Onboarding runs proxy and agent flow in parallel]].

> [!info] Status: design only, but the design is now in hand
> Described as *"um desenho inicial"* — an initial drawing. Validated
> conceptually, but **no decision on where it would live or how it would be
> built**. The diagram itself was received on 2026-08-17 and is transcribed at
> [[Fluxo Agêntico diagram]]; it is a **revision**, with agents renumbered at
> least once. The accompanying design documentation and recorded design
> conversations have still not been received.
>
> **Superado 2026-09-01**: o projeto saiu da fase de desenho — A10/A14 estão
> em PoC rodando (ver o abstract no topo). Mantido como registro do estado em
> 2026-08-17.

## The three fronts it automates

The architecture mirrors how the area actually works today:

1. **Project creation** — new projects, discovery through delivery.
2. **Enablers** (*habilitadores*) — a teaching role; sitting with people to
   unblock them and help them level up.
3. **Quick execution** — pointed demands on things already built: production
   breakage, small fixes, a newly requested feature.

> [!important] Front 2 already has a human occupant — [[Maria Fernanda Lemos]], 2026-08-24
> Pasted by msilva from the internal `Brain`/Hub entry
> (`pessoas/maria-fernanda-mafe`): Mafê's actual role, **Analista Pleno,
> Produto, UX & Adoção de IA**, sits in a layer literally called
> **Habilitadores de IA** — the same word this section uses. Her listed
> responsibilities map closely onto two agents at once, not just one:
> - **A4 Teacher** — reactive support scaled to each area's literacy level
>   (product, UX, vibecoding, LLM use); the success shape Gabrielle
>   described (*"destravar → passo atrás → ajudar sob demanda"*) matches
>   Mafê's *"apoiar a construção das próprias soluções — não construir por
>   elas"* almost word for word.
> - **A6 Curator's "corporatização" function** — she's tasked with spotting
>   when an individual solution should become a corporate one, i.e. exactly
>   the cross-area redundancy detection A6 is specified to do.
> This resolves part of the open "does A4 overlap the Claude Code training
> programme" question differently than expected: the overlap risk isn't
> with the training programme, it's with an **existing formal role**.
> Understand her actual practice before designing A4 — see
> [[Meeting prep - Agent Flow discovery with Mafê and João Victor - 2026-08-25]].

## Proposed shape — 14 agents

*(2026-10-01: msilva reduziu a visão a 4 agentes — Portfólio, PM, Taquinho
e Priorização; ver [[O que quero que cada agente faça]].)*

Rewritten 2026-08-17 from the design diagram itself
([[Fluxo Agêntico diagram]]), which is more specific than the verbal description
this section previously relied on. Full agent table on that page.

**Four entry channels** — `Bug (sistema)` · `Bug (manual)` · `Tarefa` ·
`Consultoria` — converge on **A1 Receptor Universal** (filters, formats,
classifies), which hands off to **A2 Classificador & Decisor** for routing:

| Route | Pipeline |
|---|---|
| **Projetos** | A7 Discovery (**generates a complete PRD**) → A8 Orchestrator → A9 Developer, which creates sub-agents on demand |
| **Enablement** | A4 Teacher — teaches areas. A single agent, not a pipeline |
| **Operacional** | A3 Executor — orchestrates fast demands, also creates sub-agents on demand |

> [!danger] A8 + A9 collapse toward "Claude Code itself" — Luís, 2026-08-20
> [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]]: *"da forma que
> tá desenhado para mim, A8 e A9 é o Cloud Code"* — an orchestrator that spins
> up its own subagents on demand is what Claude Code already is. Independent
> convergence with Luís's own earlier point
> ([[2026-08-19 1-1 Matheus - Luís]]) that dev-subagent design is
> project-harness scope, not architecture
> scope — reached again here, more bluntly, folded together with the A3/A9
> merge above.

**Five transversal intelligences**: A10 Portfolio (prioritization), A11 Product
(usage analysis), A12 Data Gov (data quality), A13 Deduplication (**detects and
blocks**), A14 PM Agent (request through to delivery).

> [!danger] Only one of the five actually is "transversal intelligence" — Luís, 2026-08-20
> [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]]: on review, only
> **A13 Deduplication** clearly fits the transversal-intelligence shape. A10
> Portfolio, A11 Product and A12 Data Gov are *"coisas realmente separadas"* —
> real, distinct concerns, not instances of one homogeneous layer. Bears on
> the open question below asking whether A13 and A10 are the same agent: this
> reads as **no** — A13 is the one that stays cross-cutting, A10 is its own
> separate thing.
>
> **The mechanism behind the split**: Luís frames A13 (dedup) and A12 (data
> gov) as a *"harness"* — a rule-enforcement/guardrail layer applied
> transversally, closer to an automated gate than to something that reasons.
> Portfolio and Product don't fit that shape, which is why they read as
> separate concerns rather than transversal intelligence.

> [!note] Uma receita de deduplicação em produção — 2026-12-18
> [[Build your own vulnerability harness]] (Cloudflare) junta duplicatas em
> duas etapas. Um índice montado por código, sem modelo, gera uma lista curta
> de candidatos. Um agente decide só sobre essa lista. Comparar todos os pares
> com o modelo cresce com o quadrado do número de itens e não escala. Para o
> A13, isso preserva a condição do Luís de que o bloqueio seja
> determinístico: o modelo entra só na comparação final, com poucos
> candidatos. É uma leitura de msilva, não discutida com o Luís.

> [!note] A6, A9–A14 walked through in detail — 2026-08-19
> [[2026-08-19 1-1 Matheus - Gabrielle]] (Part 2), reading the diagram live.
>
> - **A6 Curator has (at least) four functions**, named for the first time:
>   institutional memory (captures/organizes everything); continuous learning
>   (patterns, tutorials, templates); redundancy detection across areas
>   ("corporatização," interfacing heavily with A10); and an interface layer
>   every other agent goes through — *"uma intranet dos agentes."* msilva's
>   own flag: this may be **too much for one agent**, sharpening (not
>   resolving) the existing "A6 splits into retrieval + curation" corollary
>   below — the split may be 4-way, not 2-way.
>
>   > [!danger] Resolved differently 2026-08-20 — not a standalone agent, but the underlying need is the real prize
>   > [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]]: Luís's call —
>   > **A6 Curator does not exist as its own agent, for now.** If a piece of it
>   > is only a skill, it's a skill; if it's only memory serving another part,
>   > it doesn't need a dedicated agent yet — that split earns its keep only
>   > once the system is genuinely more complex. **This isn't a demotion of the
>   > problem**: the same conversation calls a well-organized memory maybe the
>   > single most important piece of this whole project — *"se você conseguir
>   > organizar a memória muito bem, fodeu."* Read together: memory-as-
>   > infrastructure stays critical; memory-as-its-own-agent is off the table
>   > for now. Nothing currently owns the infrastructure need — see that
>   > meeting's open questions and action items (a memory-source inventory is
>   > next: message history, the "team brand" body of work, Linear).
> - **A9 Developer clarified against A3**: both are executors; **A3 is the
>   fast/operational one, A9 is the project-pipeline one** (behind full A7
>   discovery). First time the two have been distinguished this plainly.
>
>   > [!danger] Reversed 2026-08-20 — A3 and A9 are the same agent
>   > [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]] collapses
>   > this distinction: **A3 and A9 are one agent, not two.** Combined with the
>   > A8+A9 merge below, the "quick execution" and "project pipeline" fronts
>   > converge toward a single executor whose behavior — plan first or not,
>   > open a PR or ship straight to prod — depends on the task's
>   > complexity/risk, not on which named agent picked it up.
> - **A10 Portfolio may already be partly built.** Open question: is
>   **Carol's intranet tool** (`livemode-intranet.vercel.app`) already
>   functioning as A10? Company-wide scope confirmed (not just this team);
>   redundancy and anomaly detection (misaligned priorities, uncontrolled
>   capacity) overlap what the weekly *recap* already does by hand.
>   **A10 feeds A11**, which analyzes real usage and produces the reports A10
>   surfaces.
> - **A12 Data Gov resolved as data-usage validation** (e.g. every product
>   must source from the *repositório de competições*; ties to the
>   [[Airtable Proxy]] — is data sourced correctly, any unauthorized external
>   API use). **New open question: does this team even own A12**, or does it
>   belong to a platform/foundation layer, since it's internal validation
>   rather than anything externally facing? Could also double as a routing
>   layer telling other agents which data source to use.
> - **A13 may be the same agent as A10** — deduplication and portfolio-level
>   redundancy detection could be one job seen from two angles. Not resolved.
> - **A14 (garbled as "prêmio," almost certainly PM Agent)**: a log/reporting
>   layer, producing stakeholder-facing status reports requesting approval.
>   **New infrastructure fact, from Luís**: Linear can already auto-post a
>   release note to Slack on a new version — see
>   [[Linear Project Structure]].

> [!note] "Fast" is the wrong word for A3, per msilva himself — 2026-08-19
> The table row above says "orchestrates fast demands." In
> [[2026-08-19 1-1 Matheus - Gabrielle]] msilva explicitly rejects that framing:
> *"Eu nem sei se eu usaria demanda rápida e demorada como balizador."* The
> real axis dividing A3 from A7 is **implementation complexity and how many
> validation/approval layers a change needs** — not how quickly it resolves.
> Left uncorrected in the table itself since the diagram source uses similar
> shorthand; the distinction matters for design, not for the label.

> [!important] Three corrections to what this page previously said
> The verbal description in [[2026-08-10 Onboarding Técnico - Matheus]] flattened
> distinctions the diagram makes:
>
> 1. **A6 Curator is the architectural centre, not one transversal agent among
>    six.** It occupies its own layer — `MEMÓRIA & APRENDIZADO` — is drawn
>    emphasized, and every other agent connects to it. This page previously
>    listed institutional memory as a peer of portfolio and product. It isn't.
> 2. **A5 Watcher is not transversal either.** It's a separate concern that
>    **feeds back directly into A3 Executor** (*"retroalimenta execução"*) as
>    well as into the intelligences. Monitoring drives execution here, it doesn't
>    just report.
> 3. **A13 Deduplication blocks.** *"Detecta e bloqueia"* — a gate with authority
>    to stop work, feeding context back to A1. Previously recorded as merely
>    ensuring things aren't built twice.

**`Bug (sistema)` is a machine-generated channel**, distinct from `Bug (manual)`.
Nothing states what emits it — but the [[Airtable Proxy]]'s telemetry and A5
Watcher are the two obvious candidates, which would make it the concrete
integration point between msilva's two projects.

> [!important] Dev subagents are project-harness scope, not architecture scope — Luís, 2026-08-19
> Carol asked Luís, in a "projetos arquitetura de agentes" group, where the
> architecture's dev subagents are designed. His answer, in
> [[2026-08-19 1-1 Matheus - Luís]]: he wouldn't design that as part of this
> 14-agent flow at all — *"Isso é 100% harness de projeto[...] Esse harness tá
> dentro do projeto[...] ele tem um contexto de quem que é o time dele que sabe
> trabalhar dentro dele."* Whatever agent triggers development work, the
> concrete subagents it spins up are a property of the target project's own
> setup (CLAUDE.md, skills, tooling), decided per-project — not something the
> Agent Flow diagram needs to specify. Relevant to **A3** and **A9**, both of
> which dispatch development work.
>
> Same conversation surfaced **[[Claude Agent SDK]]** — running Claude Code via
> API/CLI without an IDE — as a related but distinct topic worth tracking:
> the substrate an agent would use to *invoke* a project's harness
> programmatically, as opposed to the harness itself. Luís is already
> experimenting with it; nothing concrete tied to a specific agent yet.

> [!note] Resolved in part, 2026-08-18 (msilva)
> **[[Orca (CDE)]] and other services are to be plugged into the
> [[Airtable Proxy]]**, so the proxy becomes the shared Airtable data plane for
> the area rather than LiveScript-specific infrastructure. That makes proxy
> telemetry the credible `Bug (sistema)` producer for *several* business-critical
> systems at once, including Orca — and it retires the "Orca or LiveScript?"
> targeting question. Timing is still open — Orca's migration isn't mentioned in
> its own roadmap ([[Orca Next Version]]) — see [[Which agent should be built first]].

> [!danger] Contradicted the same day by Luís — 2026-08-18, unresolved
> Hours after the note above was written, [[2026-08-18 1-1 Matheus - Luís]] has Luís
> arguing the opposite: **decouple the Watcher/A5 from the proxy entirely.**
> *"eu desassociaria ele completamente do proxy [...] imagina que ele não funciona
> com o proxy, não existe, ele ainda é útil."* His reasoning — the proxy will only
> serve LiveScript for a long while, so an agent scoped to it generates little
> value early on: *"ele vai ficar vigiando um proxy que só [...] script usa no
> começo. Pouco valor."*
>
> Neither speaker referenced the other's framing; recorded as a genuine,
> unreconciled tension per the schema, not resolved by picking one. It means the
> proxy-reach argument above — and the detailed A5 design in
> [[Which agent should be built first]] / [[How to implement A5 Watcher]] — may be
> optimizing for a target Luís wants set aside. Next step, per the same
> conversation: msilva runs separate discovery conversations with Gabrielle and
> Carol about what each actually imagines the Watcher doing, before any more design.

> [!important] Corrected 2026-08-19 by msilva — narrower than "decouple entirely"
> Luís's actual objection, per msilva: **A5 shouldn't be *scoped to* the proxy** —
> not that the proxy must play no role. That's a materially smaller gap from
> Gabrielle's framing than this page previously suggested, and it lines up with —
> maybe just restates — the Path B reconciliation immediately below (proxy as one
> input, not the defining scope). Not re-confirmed with Luís; the planned
> discovery conversations still stand.

> [!tip] A candidate reconciliation, 2026-08-19 — msilva's own synthesis, not agreed with Luís
> [[2026-08-19 1-1 Matheus - Gabrielle]]: Watcher has (at least) two possible
> designs. **Path A** — instrumented inside each project directly (e.g.
> [[LiveScript]]), paying a per-project setup cost every time. **Path B** — a
> **consolidator of tools already in use** (LogRocket, Vercel, and the
> [[Airtable Proxy]]'s own telemetry as one input among several, not the
> defining scope). msilva leans toward B. **B is the shape that could satisfy
> both sides of the conflict above**: the proxy stays genuinely useful once it
> exists (Gabrielle's case) without Watch being *defined* by it (Luís's
> objection). Not run past Luís yet — raise it in the discovery conversations
> already planned, not as a settled answer. Full writeup on the meeting page;
> [[How to implement A5 Watcher]]'s existing build plan is Path-A-shaped,
> scoped only to the proxy.
>
> **His own follow-up, added afterward: maybe both, not either/or.** Watch
> could run Path B's aggregation (metrics/logs from tools already in use) *and*
> Path A's in-service integration where a service's scope is well-defined
> enough to justify it — via a shared **SDK** for the in-service half, rather
> than one-off per-project instrumentation each time. Untested against
> [[How to implement A5 Watcher]]'s build plan; also not run past Luís.

> [!danger] Possible convergence, later the same day — read carefully, attribution is collapsed
> [[2026-08-19 1-1 Matheus - Gabrielle]] (Part 2): msilva reports agreeing with
> a view attributed to Gabrielle that **scoping Watch to the proxy doesn't
> make structural sense today**, since the proxy currently serves one
> specific project — the same objection Luís raised on 2026-08-18. If the
> attribution holds, **Gabrielle's position may have moved toward Luís's**,
> narrowing the tension above on its own, independently of the Path A/B
> reconciliation immediately above. **Not promoted to fact** — total
> attribution collapse means this could equally be msilva restating his own
> evolving view. Needs a direct check with Gabrielle.

A longer-term ambition, from the onboarding: once built for this area, the flow
could be adapted and reused by other areas, helping them produce more structured
projects without routing through the projects team.

## Agent vs. skill — msilva's own working heuristic (2026-08-20)

From [[2026-08-20 1-1 Matheus - Luís]], continuing the inventory work Luís
says msilva is already doing informally. msilva's own pattern, arrived at
while testing which of the 14 are genuinely agents: **agir versus informar**
(act vs. inform). An agent *acts* — changes state, writes code, produces a
report, alters material against a standard — or **reasons** over its input
toward a judgment (A5 Watch classifying something as a **bad pattern**, not
just relaying metrics). Something that only **informs** — plain input in,
data out, no orchestration, no reasoning, "just one LLM call" — is not a
standalone agent; it's a **skill or capability living inside another agent**,
and as a fifteenth entity it "dies."

> [!warning] A4 Teacher's status as a standalone agent reopened
> Floated as the candidate that might not clear this bar — purely
> informational rather than acting or reasoning. Not resolved; the table
> entry above (*"A4 Teacher — teaches areas. A single agent, not a
> pipeline"*) predates this heuristic and hasn't been re-tested against it.
> **Leaning resolved, 2026-08-25**:
> [[2026-08-25 Agent Flow discovery with Mafê]] tests it against her real
> practice and every example is a
> judgment call, not a relay — leans toward A4 clearing the bar. See the
> tip near the top of this page.

> [!note] Luís: don't design memory yet — you don't know your team's shape
> Same call: msilva had started thinking about memory structure (per-agent
> ownership; Linear-native, a standalone monitoring app, or Claude Code
> itself) to make the architecture feel concrete. Luís's pushback: premature —
> settle which entities exist first, then bring build options (A/B/C) once
> Gabrielle and Carol's appetite for pace is understood. Reinforces the
> already-open "orchestration shape" question in **Design approach** below and
> the Akita counterpoint above — same direction, independent source, same day
> as msilva's own diagram reconsideration in
> [[2026-08-20 1-1 Matheus - Gabrielle]].

> [!tip] How to validate the inventory, per Luís
> Complete it and present it plainly: a component that fails the agir/informar
> test should be self-evidently indefensible (*"isso aqui, galera, não faz
> sentido nenhum [...] não tem como contra-argumentar"*); one that survives
> will show real capabilities and consultations that justify its existence.
> Framed explicitly as **discovery/product work, not implementation** — the
> standing critique that msilva has been more oriented toward *how* to build
> than *what* to build.

## Prior attempt — failed on adoption, not capability

A product agent was built once before, as a **custom GPT** scoped to a single
project and dropped into that project's group chat. Worth reading before
designing the next one:

- **It worked technically.** It investigated reported problems, checked whether
  something had been recently implemented or was sitting in the backlog, and
  answered. *"O funcionamento dele foi OK."*
- **It was never called.** Users had to **@mention it every time**, and they
  didn't — the bot sat on one channel, waiting to be addressed.

  > [!important] Corrected 2026-08-17 by msilva — this is channel fragmentation
  > The failure was previously recorded here as *unwillingness to file*, drawing on
  > Gabrielle's *"elas querem falar que tem um problema"*. That reading is too
  > narrow. **People report a problem through whatever path is at hand** — a DM, a
  > different channel, a meeting, walking over to someone. The bot listened on one
  > surface and only when explicitly invoked, so most reports never reached it.
  >
  > This matters because it changes the fix. Reducing friction on one channel does
  > nothing; **being present on the channels people already use** is the answer —
  > which is what **A1 Receptor Universal** is for.
- **It read as a chatbot, not a colleague** — occasionally strange replies, and
  Gabrielle kept having to step in and complete its answers.
- **No agent-to-agent interaction.** It could not call another agent, which is
  the premise the whole architecture rests on.

It was abandoned. The flows *"não necessariamente eram conversacionais entre si"*.

## Constraints that surfaced later

**Token cost is a first-class design constraint, not an afterthought.** A
colleague's flow burned roughly **$7 in a single day of testing**. Gabrielle's
framing: a flow running once a month in production at that cost is fine; the same
spend every day through a long experimentation phase is not obviously
sustainable. Optimizing token consumption — context, memory, how much the agent
is handed — is an explicit goal
([[2026-08-14 1-1 Matheus - Gabrielle]]).

That flow was diagnosed on 2026-08-17 —
[[2026-08-17 Matheus - Gabriel - CazéTV revenue recognition flow]].

> [!warning] $7/day is a bad case, not the norm — but the comparison is not clean
> Measured consumption for one observed run was **11 centavos**, against ~$7 for the
> earlier period. ~~Same flow, same day. **Cost is intermittent, not inherent**~~ —
> **struck 2026-08-18: Gabriel switched LLM provider (Anthropic → GPT) between the two
> runs**, so the delta cannot be attributed to run-to-run variance. Full retraction on
> [[2026-08-17 Matheus - Gabriel - CazéTV revenue recognition flow]].
>
> **What still stands:** $7 happened, 11 centavos happened, and $7 is not explicable by
> context volume alone for this workload. The **runaway-execution** hypothesis (two
> workflows firing concurrently when one should chain into the next) also still stands —
> msilva and Gabrielle reached it independently — but it now rests on two people's
> judgement rather than on a measurement. Wholesale context loading remains worth
> fixing. **Which of the two dominates is unknown**, and the execution logs are what
> would say.
>
> A **token-consumption dashboard exists** and is obtainable on request — the
> measurement instrument this constraint always needed.

> [!tip] Instância concreta do lever no A10, achada e corrigida no mesmo dia — 2026-08-28
> [[2026-08-28 Remover list_issues do toolset de chat do A10]]: dois traces do
> Langfuse (~$1,60 cada, contra ~$0,002 do normal) — a causa era `list_issues()`
> devolvendo o backlog inteiro do time (~281 mil tokens) como resultado de tool
> call, cobrado por inteiro na primeira vez que aparece no contexto (sem cache
> possível). `chat_a10` corria esse risco a cada pergunta, não só uma vez por
> dia como `run_a10`. Resolvido tirando `list_issues` do toolset do chat.
> **A mesma "narrow fetching" nomeada como lever logo abaixo**, desta vez
> auto-diagnosticada via a instrumentação Langfuse da própria PoC, não por
> reconstituição posterior.

> [!tip] Práticas de IA e governança revisadas com o Luís, 2026-10-09
> [[2026-10-09 Matheus - Luís (práticas de IA e governança)]]: queries ao
> Linear no código do Agent Flow tinham ineficiências — redução de 35 pra
> 3-4 chamadas possível só trocando as queries (achado complementar ao
> `list_issues()` acima, desta vez do lado das queries, não do volume por
> chamada). Prática adotada pra prompt caching: parte estática sempre no
> início do prompt, TTL alinhado à frequência real de acesso. DRY vira
> prática padrão em todos os projetos daqui pra frente. Proposta em aberto
> (sem decisão): Open Router como camada de governança de chaves de LLM.

> [!note] The instrument has two halves, and both had to be switched on — 2026-08-18
> From [[2026-08-18 1-1 Matheus - Gabrielle]]:
>
> - **Execution history was off by default.** The team decided to save both failed
>   *and* production runs — [[2026-08-18 Save n8n execution logs for audit]]. The
>   generalizable point for this project: on the platform the agents would actually run
>   on, **observability is opt-in, and the default is off.** The [[Airtable Proxy]] is
>   observability-first by design; its runtime is not.
> - **Company-wide visibility exists but is coarse.** The **"Tech" account can see
>   every flow in the company**, though per-user filtering is limited enough that
>   isolating one person's runs means manually scanning update history. A second
>   account, **"Humans"**, was described as having a larger token allowance and an
>   upgrade path. *(unverified: whether these are n8n accounts or the Claude org
>   account — the notes conflate them. The open question on the 1:1 page decides where
>   the token instrument actually lives, and it should be asked before 2026-08-24.)*
>
> Consequence for **A5 Watcher**, whose whole cost story is throttling
> ([[How to implement A5 Watcher]]): **you cannot throttle what you cannot see**, and
> the seeing was a setting nobody had turned on.

> [!danger] What the retraction means for this project — 2026-08-18
> Mechanics in the struck callout above. The design consequence: **the token constraint
> is real, but the wiki does not know whether wholesale context or runaway execution
> dominates.** Do not design around either answer until the execution logs produce one
> ([[2026-08-18 Save n8n execution logs for audit]]).

> [!note] Leadership has authorized higher spend during stabilization — 2026-08-18
> Gabrielle's guidance to Gabriel: *"talvez é só alinhar que durante esse período de
> teste você vai gastar um pouco mais e que, tipo, a gente tá OK com isso, sua liderança
> tá OK com isso, até você estabilizar realmente o fluxo."*
>
> She also corrected the budget mechanism he was worried about: there is no hard ~$20
> ceiling. IT tops up a **company-wide workspace weekly** and each person consumes
> against their own key — *"não é necessariamente um budget […] que tem que ser recarga
> pelo cartão."*
>
> **This softens the constraint at the top of this section.** The 1:1 framing was that
> daily spend at experiment scale *"is not obviously sustainable"*. The manager's actual
> position is that experimentation cost is expected and accepted **until a flow
> stabilizes**. Optimizing tokens remains an explicit goal; it is not a gate on
> building. Aligning expectations up front is the recommended move — which is also
> Luís's answer on Ultra Code, from the other end.

The cost lever is therefore twofold: **narrow fetching** (a design decision per
agent) and **a correct trigger chain** (an orchestration problem). For A5 Watcher
at a 5-minute cadence, the second matters more — a runaway loop on a schedule
compounds in a way a one-off experiment doesn't.

> [!note] A third data point, 2026-08-17
> Luís's Ultra Code run on [[Farol]] was **deliberately** 4–5 hours of unattended
> parallel agent work, and he reported the outcome as a clear win with no mention of
> cost. So the team's live position is not "minimize tokens" — it is that a long
> expensive run is fine **when the output justifies it**, and the open question he
> posed is precisely *when that is*: *"em que momento que a gente usa isso e em que
> momento que a gente trabalha do jeito que a gente vem trabalhando."* That is the
> same question as this constraint, asked from the other end. Worth resolving with
> him rather than optimizing in isolation.

**Sharing is the underlying problem.** Work built in Claude can't easily be
handed to a team — at best a shared workspace, or packaging it as a skill to
distribute. n8n covers scheduled and event-triggered runs that Claude alone
doesn't, which is why colleagues build in one and move to the other. **A
platform where agent flows can live and be maintained collaboratively is the gap
this project exists to fill.**

> [!important] Corrected 2026-08-17 — sharing is narrower than recorded
> Observed working in practice
> ([[2026-08-17 Matheus - Gabriel - CazéTV revenue recognition flow]]): a
> colleague **had already sent his Claude skill to his team**, the **n8n instance
> is shared team-wide**, and extending delivery to the team is just repointing the
> output channel.
>
> So the gap is **not** "work can't be handed over" — skills plus a shared n8n
> already do that inside a team. The real gaps are narrower and worth restating:
> - **Maintenance**, not distribution. The team has the skill; whether anyone but
>   the author can debug it is untested.
> - **Isolation.** A shared n8n licence means a stuck lock blocks everyone, and the
>   execution list is searchable by name only and sorted by recency — so one person's
>   runs get pushed out of view. *(Narrowed 2026-08-18: the flow was untraceable mainly
>   because **successful production executions weren't being saved at all** — a setting,
>   not the shared tenancy. See [[2026-08-18 Save n8n execution logs for audit]].)*
> - **Cross-area** sharing, as opposed to within one team, remains unexamined.

> [!tip] This is already researched — three sources converge on packaging
> Linked 2026-08-17 during a lint; these existed but nothing pointed at them.
>
> - [[Sharing the accounting automation with the team]] — distribution options for
>   getting one person's workflow to a whole team, worked through for the
>   accounting case on 2026-08-14.
> - [[Sharing via Projects - the accounting project]] — Projects as a sharing
>   mechanism and what belongs in one. The Fluxo Agêntico project **is** a shared
>   Project ([[Fluxo Agêntico project instruction]]), so this describes the
>   container the work already lives in.
> - [[Claude capabilities map - accounting data scope]] — capabilities by layer,
>   cheapest-to-adopt first.
>
> Field evidence points the same way: in
> [[2026-08-17 Matheus - Gabriel - CazéTV revenue recognition flow]] the component
> that **works** is the one packaged as a skill, and the one that fails is
> unpackaged. **Packaging is emerging as both the cost lever and the sharing
> mechanism** — the same answer to two problems, which is worth testing rather
> than assuming.

**Scope, as msilva described it to the team**: automate *"desde os PRDs […] até a
entrega"* — from PRDs through delivery ([[2026-08-14 Recap da Semana]]). Narrower
and more concrete than the full architecture diagram, and it makes the PRD corpus
flagged in [[Proxy Environments]] directly relevant input.

Work starts **2026-08-17**, splitting time with the [[Airtable Proxy]].

## msilva's deliverable

1. An understanding of what each proposed agent is for.
2. **One agent actually built.**
3. A proposal for which one, and where its first version lives.

**Deliverables 1 and 3 are drafted**: [[Comparing the first-agent candidates]]
carries the motivations, pros and cons for each candidate and a recommendation
(A1 + A2), plus the eight things needing a decision before 2026-08-24.
**Superado 2026-08-24**: a escolha foi A10 Portfolio, não A1 + A2 — ver
[[2026-08-24 Start Agent Flow with A10 Portfolio]].

Gabrielle's suggestion: start with the **monitoring/watch agent**, scoped to a
single project rather than the whole portfolio — [[LiveScript]] or
[[Orca (CDE)]] were named, as the systems under most constant use. Scoping it
to one project is how the agent picks up real context and gets working in
practice.

> [!note] A5's shape, settled 2026-08-17
> **A5 does not poll.** Grafana alert rules fire webhooks; A5 receives them. The
> 5-minute cadence belongs to Grafana. **Hybrid**: event-driven for incidents,
> a daily analytical pass for opportunities — which also serves as a dead-man's
> switch, since event-driven monitoring otherwise fails silently. A5 gets direct
> access to Prometheus, Loki and the observability stack, not just alert payloads.
> **The proxy is not modified.** Full design and the risks it introduces:
> [[Which agent should be built first]].

> [!tip] Orca is the stronger candidate
> [[2026-08-14 Papo de Projetos]] describes Orca as a **machine-learning system,
> in production, that the team using it cannot work without** — its automation is
> valued at roughly ten headcount, and *"isso não pode estar fora do ar."* A
> business-critical system that must not go down makes the value of a monitoring
> agent self-evident, which is exactly what the prior attempt failed to achieve.
> [[LiveScript]] is the system msilva knows better; [[Orca (CDE)]] is the one
> where an alert would obviously matter. Full profile, including why "in
> production" and "nothing deployed" (2026-08-17) both hold at once:
> [[Orca (CDE)]].

## Prior art — a working implementation of the projects branch

[[Gabriel Packer - DAG-driven agent orchestration]] (2026-07-23) is the model Luís
pointed at, and it runs A7 → A8 → A9 in production for one author: an orchestrator
that writes no code builds a dependency graph from Linear tickets, releases work
in **waves**, starts one implementation agent per ticket, monitors PRs and CI, and
opens the next wave as blockers merge. A **human quality gate at merge** — which
matches the AI-First stance of humans as strategic approvers.

Its predecessor, [[Gabriel Packer - solo founder AI workflow (part 1)]]
(2026-03-26), shows the same system before that automation — every ticket
dispatched by hand. **The delta between the two posts is the most useful thing
here: he automated the coordination and left the judgement alone.** The quality
gates, spec discipline, and human merge review are identical in both. That is a
migration path, not just an end state, and it says which piece to automate first.

Three things to take from them before designing anything:

- **The ticket is the prompt.** His ticket template — scope and explicit
  out-of-scope, acceptance criteria, test scenarios, affected files, `blockedBy`
  edges, rollout and kill switch, success metrics — is effectively a worked
  specification for what **A7 Discovery** must generate.
- **Spec quality bounds agent quality**: *"colocar mais agentes não corrige uma
  especificação ruim."* On this evidence A7 is the highest-leverage agent in the
  architecture, not A9.
- **Agent instructions belong in files, not memory.** From a practitioner replying
  to part 1: *"memory compacts and agents forget context mid-task. files persist
  across sessions and every agent reads the same source of truth."* A direct
  design input for **A6 Curator** — durable shared files rather than per-agent
  context.

Also worth noting from part 1: **QA is a first-class stage there** (a `qa-tester`
agent driving Chrome via DevTools) and **the loop closes on observability**
(AppSignal for traces, PostHog for adoption, adoption feeding the next round).
Nothing among the 14 covers automated QA — possibly a gap, possibly deliberate.
**2026-08-26**: [[What Bossabox's Assessment suggests for Agent Flow]] —
an unrelated vendor's production Método gives QA two explicit named
stages with gates, leaning this toward "gap."

> [!warning] Counterpoint — heavy orchestration and PRD-as-source-of-truth, both challenged externally (2026-08-20)
> [[Fabio Akita - Harness, Loop and Graph Engineering are bullshit]], registered as a
> counterpoint to weigh, not a reopened decision (msilva's direction):
>
> - **Compounding-failure math**: a 10-agent chain at an optimistic 90%
>   per-step accuracy succeeds ~35% of the time (0.9^10). Akita measured a
>   69-point swing (24 vs. 91) on the *same model* orchestrated vs. solo in his
>   own benchmark; his benchmark's best score came from one strong model in a
>   simple loop, no orchestration. External corroboration cited: Cognition's
>   "Don't Build Multi-Agents," Anthropic's own multi-agent research post
>   (15x token cost, coding is a poor multi-agent fit, 80% of their gains came
>   from spending more tokens not architecture), and a Berkeley study finding
>   68% of production agents run ≤10 steps before human intervention. His
>   carve-out — genuinely parallel/independent bulk work, and unattended
>   overnight runs with credentials — may cover *some* of this architecture's
>   breadth, not all of it.
> - **A7 Discovery's "complete PRD" as the artifact A8/A9 build from** reads
>   structurally close to "spec-as-source" (Akita's and Thoughtworks's target
>   for criticism — Thoughtworks parks SDD in Radar's "Assess," not "Adopt"),
>   not the lighter "spec-anchored" version. [[Gabriel Packer - DAG-driven agent orchestration]]'s
>   actual practice — ticket-is-the-prompt, scoped per unit of work,
>   dependency-graph-driven, validated by running, human merge gate — sits
>   closer to the legitimate end than A7's current spec suggests. The two
>   prior-art sources aren't in tension with each other; A7's output contract
>   is what's worth checking against Packer's narrower version.
>
> Not a decision, not acted on — a reason to weigh chain depth and A7's output
> shape before committing, next to the existing open questions below.

> [!warning] Both primary sources now read directly — the counterpoint sharpens, and is not one-sided (2026-08-20)
> Akita's post cited [[Don't Build Multi-Agents]] and
> [[How we built our multi-agent research system]] only for their caveats.
> Reading them directly changes the shape of the argument:
>
> - **Checked against [[Fluxo Agêntico diagram]]'s actual edges**, almost
>   nothing in the 14-agent design clears either source's bar for when
>   multi-agent is the right call. Both sources converge on the same test:
>   does a piece of work need shared context or have real dependencies on
>   another agent's decisions? By that test: **A10 ↔ A11 ↔ A12 are
>   bidirectional**, not independent parallel lanes; **A5 → A3** is a direct
>   feedback loop, not two agents working apart; **every agent feeds A6
>   Curator**, a shared-context hub the Anthropic post names as a poor fit,
>   not a mitigation for one; and **A7 → A8 → A9** is a sequential chain
>   built on one shared upfront PRD, not independent per-unit dispatch. None
>   of this is the map-reduce shape either source calls a good fit.
> - **The one part of the diagram that might genuinely qualify**: A3/A9
>   "creates sub-agents on demand," *if* those sub-agents work independent,
>   non-communicating units rather than each reading a shared plan first.
>   Nothing in [[Fluxo Agêntico project instruction]] settles which it is —
>   worth resolving before assuming any part of the architecture is exempt
>   from this counterpoint.
> - **The counterpoint is not one-sided.** Anthropic's own multi-agent system
>   beat single-agent Opus 4 by **90.2%** on their eval — they shipped it,
>   they didn't just warn against the pattern. The real finding from both
>   primary sources is a **fit test** (parallel + independent + high task
>   value vs. shared-context + interdependent + coding-adjacent), not a
>   blanket verdict — Akita's citation flattened that into the latter only.
> - **Claude Code's own subagents** (per [[Don't Build Multi-Agents]], June
>   2025): never run parallel to the main agent, scoped to answering
>   questions rather than writing code — the same conclusion Luís reaches
>   independently a year later calling dev-subagent design project-harness
>   scope, not Agent Flow architecture (see [[Claude Agent SDK]]).
>
> Still not a decision, not acted on — same standing as the Akita counterpoint
> above, now backed by primary sources instead of one secondhand summary.

## Other prior art

Livemode already has more in this space than the architecture diagram suggests:

- **[[AI status reporting on Linear]] — an agent already running, weekly.** The
  strongest item on this list, added 2026-08-18. An AI reads the area's Linear board
  and produces the status readout the team walks at the top of
  [[2026-08-17 Weekly - Projetos e Tarefas]]. **Corrected 2026-08-18: not the only one** —
  Claude already authors the area's Linear backlogs (see above), and that one works. This
  remains the most *instructive* case, because it failed in public: four real insights
  and two real failures in one sitting. See that page for what each implies here.
- **Ultra Code — the tech lead runs unattended multi-hour agent workflows.** Luís
  tested Claude Code's ultracode on [[Farol]]: it plans a workflow, parallelizes, and
  runs *"4, 5 horas"* unattended. One run took Uber, OnFly and Expresso to
  near-integrated, with the leftovers being genuine inconsistencies in the vendors'
  APIs rather than agent errors. He wants to present it and agree when it's the right
  mode. This is the AI-First premise demonstrated inside the team by the person who
  would validate the architecture — and a 4–5 hour unattended run is the sharp end of
  the **token-cost constraint** below.
- **A shared AI architecture for Livemode**, named as a long-term goal by the
  area lead, with no detail given.
- **A Claude Code training programme** being built for all areas.
- **TES**, an AI-orchestration vendor under trial
  ([[2026-08-14 Recap da Semana]]). Trial is live as of 2026-08-17: presented the
  prior week, a WhatsApp group formed with **Bia, Arthur and Kauan**, first feedback
  already relayed, formal feedback to the vendor targeted for the week of 2026-08-24.
  **msilva is not in that group** — worth fixing, since TES is the item on this list
  most likely to overlap or pre-empt his project.

None of these were mentioned when the project was handed over. Understanding how
Agent Flow relates to them — complement, replacement, or duplicate — is worth
doing before designing, particularly given that one of the transversal agents is
explicitly about **not building the same thing twice**.

## Claude already authors this area's Linear backlogs (2026-08-18)

The single most consequential fact from [[2026-08-18 1-1 Matheus - Gabrielle]], and it
arrived as an aside describing routine practice:

> *"eu primeiro pego […] alguma documentação ali do projeto em si, mas de produto,
> PRDs, etc. E aí eu chego no [Claude] com ele aqui. E aí depois que eu faço isso, eu
> peço para ele jogar tudo lá pro [Linear]. E aí ele […] cria tanto a descrição do
> projeto […] ele próprio já cria aqui os milestones e aí […] dentro dos milestones vai
> subir [issues]. Enfim, ele cria as tarefas sozinho."*

Documentation and PRDs in; project description, milestones and issues written into
Linear, using Luís's templates, unattended. Plus: Luís authors issue context through
Claude and leaves review comments for Gabrielle from inside it, and Linear itself has a
**native description-improving agent** (*"o agentezinho[que] trata a descrição para dar
uma melhorada"*).

> [!important] This corrects the wiki's central claim about local evidence
> [[AI status reporting on Linear]] was filed as *the only agent-like system actually
> running in the area*. **It is not.** Backlog authoring is agent-driven, in daily use
> by the manager, and — unlike the status readout — uncontroversial.
>
> The correction cuts both ways. The area has **more** agent adoption than the wiki
> credited, which strengthens the *"adopts this kind of thing"* read. But it also means
> the one system this project had been reasoning from was the **atypical** case: the one
> that failed in public. A working example was sitting in plain sight and nobody
> described it, because it is just how Gabrielle makes tickets.

**What it means for A2.** A2 Classificador's job includes producing well-formed tickets,
and the wiki has treated its output shape as an open design question resting on Packer's
external template. **An agent writing structured Linear issues from context is already
solved here.** So A2's hard part is not authoring — it is the *classification and
routing* upstream of it, and the intake breadth of A1. That narrows the first build
usefully; see [[Which agent should be built first]].

**And it is directly operational today.** msilva must migrate the proxy backlog, has the
design docs, and now has the established method for doing it. See [[Airtable Proxy]].

## Infrastructure that already exists in Linear (2026-08-18)

From [[2026-08-18 1-1 Matheus - Gabrielle]], written up at
[[Linear Project Structure]]. Three pieces of this architecture may not need
building, and one design input finally has a local instance.

**A delivery channel exists.** Linear projects can be wired to **specific Slack
channels**, pushing progress and task movements automatically. Available, not
configured. So an agent that writes a Linear issue gets Slack delivery for free —
relevant to **A2** (whose output is a ticket) and to
[[How to implement A5 Watcher]], where notification is otherwise treated as
something to build. **Reporting is not the hard part; deciding what is worth
reporting is.**

**An approval gate exists, with a return path.** Work is validated by someone from
product, who tests it and can send it back through Linear's comment system —
[[2026-08-18 Product feedback in Linear, code review in Git]]. The architecture's
*humans as strategic approvers* premise
([[Fluxo Agêntico project instruction]]) therefore has a concrete place to live, and
a split: **product/business-rule approval in Linear, technical in Git.** An agent
submitting work has to know which gate it is aiming at — different reviewers,
different rejection criteria.

**An access-control boundary exists.** Freelancer projects are isolated in separate
**Linear teams** — *"para ele não ter acesso a todos os nossos outros projetos."* Teams
are the workspace/permission unit, and it is what would scope any agent given Linear
credentials. Note that **initiatives cut across teams** (*"a iniciativa ela olha pro todo
projeto"*), so an initiative-level view is not constrained by the team boundary — worth
knowing before assuming team isolation contains anything reading at initiative level.

**A4 Teacher's operating pattern has been stated by the person who owns the role.**
Gabrielle on the Gabriel consultation: *"A ideia é[:] tu ajudou ele destravar e ele vai
andar sozinho. […] se ele travar em algum momento, ele procura a gente de novo e a gente
ajuda[,] ajuda pontual."* Unblock → step back → help on demand. Not continuous teaching,
and not ownership transfer. That is a tighter spec for A4 than the instruction's
*"diagnose maturity, generate tutorials, follow execution in real time"*, and it is
cheaper: the success criterion is **the person proceeding without you**.

**The ticket template is no longer only external prior art.** This project's design
has leaned on Packer's ticket template as the target output shape for A2
([[Gabriel Packer - DAG-driven agent orchestration]] — *the ticket is the prompt*).
**Luís has authored in-house Markdown templates for bugs, spikes and epics**, plus a
structural one covering how to divide work across milestones, epics, issues and
subissues. Gabrielle has her own and rates it poorly (*"o meu eu não achei que tá tão
bom"*).

But: **Luís is already rewriting his, because he dislikes how they turned out** —
*"ele tava ajustando um pouco porque ele não tava gostando muito dos templates de como
tavam."* So "read the in-house templates" is only half the move. **The valuable artifact
is Luís's diagnosis of what's wrong with them**, and Gabrielle explicitly assigned
asking him: *"Vai também depois perguntar a ele o que que ele achou que tá ficando
ruim."* A template author's account of why his own template fails in use is better input
to A2's output contract than the template itself.

> [!success] Agent Flow gets its own initiative — Gabrielle, 2026-08-18
> *"talvez quando você for fazer o de agente do fluxo agêntico, talvez você iria criar
> uma iniciativa e aí talvez cada parte ali seria um projeto, enfim, acho que talvez
> depois você entender melhor como ele dividir."*
>
> Hedged three times over with *talvez*, and she defers the division to msilva — but it
> is her answer: **its own initiative, each part a project.** That maps cleanly onto the
> build strategy. *Anarchic first* means each agent is independently buildable and
> independently in production, which is exactly what a project is here — a segment of
> value delivery that stands alone. **One project per agent**, with the four-part spec
> (inputs/outputs · consults/feeds · success criteria · limits) as the project
> description.
>
> Practical: creating the initiative makes the research **visible to the weekly
> readout**, which is otherwise the reason work on this track looks like nothing is
> happening while msilva is heads-down on the proxy.

## A use case that arrived from the business (2026-08-17)

Recorded because it is the **first time anyone at Livemode proposed building an
agent for a problem they actually had**, rather than as part of this architecture.
Full detail in [[2026-08-17 Weekly - Projetos e Tarefas]]; the shape:

[[Osmar]] built a Vercel app centralizing *reportagem*'s requests to create **external
events**. The second leg has to create them in the **matriz**, which is sensitive
data nobody wants to grant him write access to. The proposal, unprompted: *"a gente
pode até criar um agente para tá ali no meio, ver o que que ele mandou pra gente, a
gente já interpretar ali e validar ou não e jogar na matriz."* Alongside it, a
second requirement — the flow should persist in an Airtable base rather than only in
Vercel, *"porque senão você perde a história e você não sabe quem é [da] automação"*
— i.e. log who requested and who cancelled.

**This is A1 + A2 in miniature**: receive an unstructured request, interpret it,
classify it as valid or not, route it to an action, and keep an audit trail. It
carries three properties the paper candidates in
[[Comparing the first-agent candidates]] don't:

- **A named requester and a real deadline pressure**, from outside the team.
- **A concrete definition of success** — Osmar stops asking, Nina and Diego stop
  hand-creating, nothing malformed reaches the matriz.
- **A write path into Airtable**, which puts it in the same territory as the
  [[Airtable Proxy]] and the tables pinned in [[Proxy Environments]].

It also carries an unresolved blocker that is not technical: **nobody knows who is
supposed to approve these** — *"mas quem deveria [a]provar isso? Porque no final é
uma gravação."* An approval agent with no defined approver is not buildable, which
makes this a question to answer before treating it as a candidate.

Not currently on the candidate list, and **not proposed as a replacement for
A1 + A2** — but it may be the concrete first instance of them, which is a different
and better thing than a synthetic pilot. Worth raising with Gabrielle before
2026-08-24.

## Design approach

msilva's own framing of the fork, from [[2026-08-14 1-1 Matheus - Gabrielle]],
with what has since been settled marked as such.

- ~~**Deterministic vs. autonomous.**~~ **Settled by the spec.**
  [[Fluxo Agêntico project instruction]] is explicit — AI-First, *"a IA é o meio de
  execução"*, agents execute autonomously and humans approve. The 1:1 framing
  (*"mostrar as ferramentas pros agentes […] para ele resolver as coisas"*)
  predates that document.
  **What remains open is where the gates sit, not whether to be autonomous.** Two
  constraints bound it: **A12 and A13 must be deterministic** because they block,
  and Packer keeps a **human quality gate at merge**
  ([[Gabriel Packer - DAG-driven agent orchestration]]). So the live question is
  *which steps are gated*, not which paradigm wins.
- **Graphs — resolved 2026-08-17.** Luís's *"questão de gráfis"* meant a
  **dependency graph (DAG) driving execution order**, per the model he pointed at:
  [[Gabriel Packer - DAG-driven agent orchestration]]. Not a graph database, not a
  general framework — tickets carry explicit `blockedBy` edges, and parallelism
  comes from the graph rather than from how many agents you start. Concrete and
  already working in production for one author.
- **Orchestration shape** — how the orchestrating agent works, unaddressed.

> [!tip] Working method sharpened, 2026-08-20 — stop designing the inter-agent graph
> [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]]: *"eu não me
> preocuparia em montar uma estrutura em que como que eles se falam. Isso não
> é importante. Importante é saber que existe um cara que tem um input e que
> tem um output."* Every entity gets specified as **actor (person, agent, or
> trigger) → input → output**, nothing more, until real necessity forces a
> sequencing decision. Generalizes, doesn't replace, the four-part spec frame
> above. Paired with an explicit warning against picking an implementation
> tool prematurely (*"não caia na besteira de falar[...] 'vou fazer em
> LangGraph'"*) — but Luís also tasked msilva with a bounded comparison
> experiment: build a small **A10 Portfolio prototype in LangGraph** and
> compare it against building the same thing directly in Claude, to settle
> empirically whether a framework is even needed. Continues the standing
> tension with
> [[Fabio Akita - Harness, Loop and Graph Engineering are bullshit]].
>
> **Default while this settles**: route everything through the front
> classifier (A1+A2) uniformly, rather than deciding per-agent whether it can
> bypass it — *"acho que é precipitado tomar essa decisão."*

> [!tip] Starting the LangGraph/Claude Code PoC, 2026-08-24
> [[2026-08-24 1-1 Matheus - Luís]]: msilva confirms he's about to start the
> LangGraph-vs-Claude-Code comparison task above, once the 15:00 meeting with
> Carol is done. Same call, Luís's instruction for after that meeting: compile
> **two things separately** — what msilva actually extracted from the various
> conversations (not his own take), and his own direction/opinion on top of
> it — then present both to the team. A discovery-methodology note, not yet
> tied to a specific agent.

> [!tip] The method gets a concrete shape — Luís, Slack message, 2026-08-21
> [[Agent Harness Template]]: Trigger (Human|Machine) + Trigger Channel →
> Input → **Harness** (Soul.md, Skills, Tools, MCP) → Output. Same
> actor→input→output idea above, with the actor side split into trigger
> type/channel, and the black-box middle given a name and an internal shape
> for the first time. Also the first template that gives "harness" (used
> twice before, in two different senses) one consistent meaning.

msilva has done related work before, with people at his previous employer, so
this isn't a standing start.

Gabrielle's framing of ownership: *"é teu filho e teu projeto"*, with Luís as
consultant rather than validator.

## Revisão de arquitetura com Luís — 2026-10-20

Último walkthrough técnico longo antes da saída dele. Ver [[2026-10-20 Matheus - Luís (arquitetura dos agentes, ADR e tokens)]].
Trajetória completa da opinião dele (ago→out), com o que a wiki não tinha
(Slack, 22/09, 08/10) e correções de atribuição: [[O que Luís acha do projeto dos agentes]].
O teste de portabilidade aplicado ao código, com o que falta e uma
arquitetura-alvo proposta (2026-10-21): [[O que falta para os agentes passarem no teste de portabilidade]].

**O teste de portabilidade falha hoje.** Luís propôs apagar tudo que é
específico de Linear e levar o projeto para outra empresa; a leitura dele ao
olhar o código foi *"parece que tá tudo ainda grudadão"*. Caso concreto: a
pasta `core`, que deveria ser o comum a qualquer agente, carrega `outcomes`
com vocabulário de domínio (milestone, delivery). Contraexemplo aprovado na
mesma passada: a camada `review` — agente propõe fato ou ação, humano aprova
ou rejeita, nada salva ou executa sozinho — é genérica de verdade.
Critério registrado em [[Como deve funcionar o molde de agente]].

**Loop vs. workflow deixou de ser questão de desenho.** Luís: *"é zero dentro
dessa discussão"* — estratégia de execução interna, não campo do molde.

**Estado do MCP, pela primeira vez registrado aqui.** Integra os agentes
Portfólio e Projeto com Claude e Codex via **chat streaming**: o Claude
conversa com o agente e pergunta o que ele sabe, mas **não** recebe as
ferramentas dele. Origem: ideia da Carolina, implementado às pressas e pouco
testado desde então. O argumento a favor desse desenho, articulado por Luís:
entregar tools direto ao Claude faz cada instalação ficar configurada de um
jeito e **perde o "coração" de cada agente**. Em aberto: msilva levantou que o
chat consome token duas vezes, e a alternativa discutida foi expor rotas com
objetivo delimitado (*"analisa o projeto, dado o ID"*) em vez de um chat que
pode fazer qualquer coisa — Luís sem opinião formada, *"falta pensar, planejar
e talvez testar"*.

**Auth do Fluxo Agêntico, registrado aqui em 2026-10-22.** Nem o login do
app nem o do MCP é próprio — os dois passam pelo [[LiveAuth]]. O
`auth_gate.py` redireciona pro `/api/authorize` do LiveAuth desde
2026-09-24 (`f4b69ae`, PRO-717); antes disso o projeto rodava OAuth do
Google por conta própria. O servidor MCP é *resource server* do LiveAuth
desde 2026-09-28 (`f8d6fdd`, PRO-762): verifica o `access_token` por JWT
ES256 + JWKS, com `audience` igual à URL do MCP cadastrada como `resource`
do app (`apps/api/src/core/infra/mcp.py:52-107`). Isso faz do Fluxo
Agêntico o **primeiro consumidor real do LiveAuth** — antes do
`/dashboard` do proxy, que o design doc previa como primeiro. Ver
[[LiveAuth]], seção "Consumidores reais", que corrige a afirmação contrária
que a wiki carregou de 2026-09-24 a 2026-10-22.

**Dívida apontada, não endereçada**: `agent_actions` (o agente agir sobre as
próprias sugestões) está parado; a integração com Bugsnag não foi verificada
quanto a ser a oficial ou um caminho inventado pelo modelo; `infra` merece ser
desmembrada.

`(unverified: diarização colapsada no raw dos dois arquivos; atribuição de
falas inferida por contexto)`

## Hospedagem

- **Rotina** dos agentes num Cloudflare Container desde 2026-11-10 (ADR 0028,
  PRO-1481), no Worker `fluxo-agentico-rotina`.
- **Painel, API, chat, MCP e webhooks** ficam na Vercel: a saída foi **adiada** em
  2026-11-23, depois de dois desenhos no mesmo dia (Cloudflare Container e Cloud Run).
  Ver [[2026-11-23 A API e o painel do LiveAgents vão para o Cloud Run]] (`deferred`,
  ADR 0048 sem merge, PRO-1617). Segue viva só a PRO-1619: o domínio
  `liveagents.livemode.space`, ainda na Vercel.
- O produto passou a se chamar **LiveAgents** no repositório em 2026-11-20 (PRO-1495).

## Open questions

- ~~**What, concretely, does the Watcher/A5 agent do — and does it need the proxy at
  all?**~~ **Despriorizado 2026-08-24** — ver
  [[2026-08-24 Deprioritize A5 Watcher as first-agent candidate]]; mantido
  como histórico. New 2026-08-18, from [[2026-08-18 1-1 Matheus - Luís]]. Luís's read of
  msilva's own description was *"muito genérico"*, and he wants **separate**
  ~30-minute discovery conversations with Gabrielle and Carol — deliberately apart,
  so neither's answer shapes the other's — before more design happens. This also
  carries the unresolved Gabrielle-vs-Luís tension above.
- **Where do the human gates sit?** Autonomy itself is settled; which steps are
  gated is not. See *Design approach* above. **2026-08-19**: msilva wants this
  as an explicit **tiered structure** — some work needs no review at all, some
  needs only his own approval, some needs Gabrielle's, some needs Luís's too —
  loosely tied to A6 Curator as the agent that would route work to the right
  tier ([[2026-08-19 1-1 Matheus - Gabrielle]]). Not designed, just wanted.
- ~~**Is A1 + A2 one agent or two?**~~ **Merged, reconfirmed 2026-08-20.** New
  2026-08-19: msilva's own test was whether A2's inputs come from more than
  just A1 (e.g. A6 Curator); his own lean, added afterward, was to merge
  them. [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]] confirms
  it directly as an actual call, not a lean — Luís: *"Para mim eles são a
  mesma coisa"* — one orchestrator/classifier, not two agents.
  [[Which agent should be built first]] and
  [[Comparing the first-agent candidates]] should
  be read with this settled, not as an open pair.
- **Does discovery/planning belong before every execution, or only complex
  work?** New 2026-08-19, from msilva questioning his own A3-vs-A7 split live:
  should A3 itself always plan before acting — the way he uses Claude Code
  personally — rather than discovery being a separate step gated by
  complexity? If discovery is universal, today's A3-vs-A7 fork (by complexity)
  might collapse into "discover always, then fork by complexity."
  [[2026-08-19 1-1 Matheus - Gabrielle]]. Echoes the A4 Teacher pattern, which
  also opens with understanding context before helping. **His own lean, added
  afterward: yes — discovery reads as transversal, one of the first agents
  most flows would need to call after ingestion/structuring.** Flagged, not
  resolved: this same meeting's Part 2 (two bullets below) pulls the other
  way — Carol and msilva's own practice favor **less** upfront context, not
  more. The two aren't reconciled.
- **Is usage/UX-pattern monitoring part of A5 Watcher, or a separate "product"
  concern?** New 2026-08-19, raised and left open, same source. **His own
  lean, added afterward: separate — UX monitoring is a narrower, more
  specific scope than general observability, and probably wants its own
  agent rather than living inside Watch.** Not on the 14-agent list anywhere
  if so; worth raising in the planned discovery conversations.
- **How much upfront context/documentation is actually right?** New
  2026-08-19, from a separate debate msilva had "yesterday" with Carol and
  Luís about how they build software with AI agents *today* — not about
  [[Agent Flow]]'s design directly, but a direct input to it. Luís preps
  heavily and isn't clearly moving faster; Carol has had success giving
  **less** context over time; msilva's own practice favors rapid
  ship-to-homologation-and-report over understanding everything upfront.
  **Tension with the bullet above**, not a resolution — see
  [[2026-08-19 1-1 Matheus - Gabrielle]] Part 2.
- ~~**Does this team even own A12 Data Gov?**~~ **Respondido 2026-08-24,
  Carol: não** — é trabalho do time de dados, ver
  [[2026-08-24 Agent Flow discovery with Carol]]. New 2026-08-19 — it's internal
  data-usage validation, which may belong to a platform/foundation layer
  instead. Same source.
- ~~**Is A13 Deduplication the same agent as A10 Portfolio?**~~ **Leans "no,"
  2026-08-20.** Raised 2026-08-19 — redundancy detection shows up in both.
  [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]] has Luís calling
  A13 the only one of the five transversal intelligences that actually fits
  that shape, with A10 (and A11, A12) described as *"coisas realmente
  separadas."* Not a formal decision, but the two are now read as distinct.
- **Is "converge findings into a PRD" a separate step/agent from A7 Discovery
  itself, or the same thing?** New 2026-08-20, from
  [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]]. Argued at
  length as decoupled — Discovery produces raw research material, a separate
  step converges it into an executable PRD, modeled on standard
  product-discovery frameworks. Leaned toward yes, not fully settled against
  how it fits the three branches above.
- ~~**Which agent to build first?**~~ **Respondido 2026-08-24: A10
  Portfolio** — [[2026-08-24 Start Agent Flow with A10 Portfolio]]. O resto deste item é o histórico até a decisão.
  **A5 is off the table, 2026-08-24** —
  [[2026-08-24 Deprioritize A5 Watcher as first-agent candidate]] closes it
  as a candidate regardless of criterion. The rest of the question stays
  open. **The selection criterion changed on 2026-08-18** —
  msilva's manager wants the agent with the **most utility** first, where the
  2026-08-17 analysis had optimized for lowest risk of failing. Both readings are
  worked through in [[Which agent should be built first]]. Under lowest-risk the
  answer was **A5 Watcher on proxy telemetry**; under utility it is the intake pair,
  **A1 + A2**, which is also **msilva's own position (2026-08-18)**. *Position, not
  decision — nothing is settled, and the criterion itself needs confirming with
  Gabrielle before 2026-08-24.* **2026-08-19, third pass**: Carol's own criterion —
  start with what relieves **the team's own most immediate pain** — plus msilva's
  two stated pains (no unified cross-project backlog/prioritization; no good
  discovery/documentation minimum) point toward **A10+A14** and **A7/A8** rather
  than A1+A2 or A5. Not a new decision — see
  [[Which agent should be built first]] and
  [[Comparing the first-agent candidates]] for the detail.
  **2026-08-20, a third independent voice**: in
  [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]], Gabrielle's own
  stated pain (visibility across projects) is why she says she'd start with
  Portfolio herself — converging with Carol's pain-based criterion and
  msilva's own Pain #1. Three people now independently point at **A10
  Portfolio + A14 PM Agent**, against msilva's standing A1+A2 position. Still
  not a decision.
- **Is the current 14-agent diagram the right shape at all, or should Agent
  Flow start simpler and evolve?** New 2026-08-20, from
  [[2026-08-20 1-1 Matheus - Gabrielle]] — msilva's own reconsideration,
  not yet discussed with Luís or Carol. Reinforces, rather than restates, the
  Akita counterpoint above (compounding-failure math against a heavy
  up-front design): a complete-but-static architecture risks being obsolete
  in a few months, versus something smaller that evolves with real use.
  Position, not decision. **Same day, independently, Luís pushes the same
  direction from a different angle** — do the agent inventory and discovery
  work before any implementation/memory design — see *Agent vs. skill* above
  ([[2026-08-20 1-1 Matheus - Luís]]).
  **Third independent confirmation, 2026-08-19**: in
  [[2026-08-19 1-1 Matheus - Luís]], Luís agrees unprompted that the
  visibility pain (backlog state, project progress) is real and one he shares
  too, alongside Carol — *"De visibilidade, né?[...] Concordo."* Now three
  people (msilva, Carol, Luís) independently naming the same pain.
- ~~**Who owns context retrieval?**~~ **Answered 2026-08-18 — it is not an agent.**
  Raised from msilva's point that **A7 cannot be chat-only**, then asked whether it
  needed a fifteenth agent. It does not: a retrieval *agent* would create the
  cross-agent dependency phase 1 forbids, duplicate A6, and be the intermediary that
  [[Agents read primary sources]] exists to avoid. Build a shared `tools/` layer in
  the monorepo instead. **Corollary: A6 is two jobs** — retrieval (tools, now) and
  curation (an agent, phase 2) — which is a reinterpretation of the architecture's
  centrepiece and so a spec disagreement to raise with Gabrielle explicitly.
- **How often does the area start a new project?** **msilva has no metric (2026-08-18).**
  So A7 cannot be evaluated on utility at all — which is itself an argument for
  A1 + A2, the build that would produce the number.
- ~~**Is A4 Teacher actually a standalone agent, or a skill nested inside
  another agent?**~~ **Leaning resolved, 2026-08-25** —
  [[2026-08-25 Agent Flow discovery with Mafê]] ran the agir/informar test
  against [[Maria Fernanda Lemos]]'s real practice (her actual job,
  *Habilitadores de IA*, being the human version of this front) and every
  worked example is a judgment call, not a plain relay — leans toward A4
  clearing the bar as its own agent. Not fully confirmed: only Granola's
  structured notes so far, not the full transcript, and only Mafê's half
  of the originally-planned joint session with João Victor happened. New
  2026-08-20, from
  [[2026-08-20 1-1 Matheus - Luís]] — the first concrete test case for
  msilva's own agir/informar heuristic (act/reason vs. purely inform). The
  table entry above predates the heuristic and hasn't been re-checked
  against it; unresolved. Was also raised, from a different angle, later the
  same day: [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]]
  argues Teacher stays distinct from A7 Discovery specifically because their
  *outputs* differ (a direct answer to one person vs. broad raw material for
  a decision), even though both "search then answer" internally — an
  input/output-only argument for keeping Teacher standalone, not yet
  reconciled with the agir/informar question above.
  ~~Also unresolved from the same call: which two of the 14 Luís considers
  "the same agent"~~ — **answered same day**: A3/A9, and A8/A9, per
  [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]] above.
- **Does A5 Watch's opportunity-detection mode now cover code/query
  inefficiency, auto-feeding A3/A9 directly without going through the
  classifier?** New 2026-08-20, from
  [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]]. Discussed as
  making sense (catching an inefficient Grafana query without a human
  checking manually) but not fully resolved as in-scope for A5 specifically
  vs. a separate concern.
- **Does A1 listen passively, or must it still be addressed?** The sharpened
  version of the adoption question. A1's multi-channel capture answers the
  *fragmentation* half of the prior failure — but if every channel still needs a
  form, a webhook, or a mention, the same failure is rebuilt across six surfaces
  instead of one. **Passive listening is a different proposition**: classifying a
  firehose, with cost, noise and privacy consequences nobody has discussed.
- How do agents actually talk to each other? The unsolved problem that killed
  the prior attempt.
- ~~Is **Orca** a distinct system?~~ **Resolved 2026-08-17, confirmed 2026-08-18.**
  Livemode's Orca is a business-critical **machine-learning** system — see
  [[Orca (CDE)]], written after msilva gained access to its planning repo — which
  makes it a credible first target for the monitoring agent. The unrelated
  **Orca** in [[Gabriel Packer - DAG-driven agent orchestration]] is a tool that
  creates git worktrees and runs agent terminals. Same word, no relation.
- **Qualquer solução de compartilhamento de contexto/capacidades precisa
  respeitar a agência individual do time?** New 2026-09-25, lendo
  [[Inside the multiplayer AI setups at Mintlify, LangChain, and Buffer]]
  (MKT1, parte 2): o caso Buffer funciona porque o processo se encaixa na
  cultura que já existia (bootstrapped, alta agência). msilva generaliza:
  *"cada pessoa na livemode tem agência de fazer as coisas de sua
  maneira. A ideia é que qualquer solução que cheguemos tenha isso em
  mente."* Não é sobre um agente específico — é uma restrição de design
  que valeria pra qualquer coisa construída sob o Fluxo Agêntico (skills
  compartilhadas, o próprio A6 Curador padronizando). Ainda não
  confrontada com nenhum desenho existente nem levada a Luís/Gabrielle.
- **O acesso a contexto do Fluxo Agêntico está preso demais a um
  dashboard específico?** New 2026-09-25, mesma fonte: msilva, reagindo a
  *"you need an easy way for agents to reach your team's context,
  wherever it lives"* — *"isso é importantíssimo. É uma das preocupações
  que tenho com o fluxo-agêntico. Atualmente eu entendo que está muito
  ligado ao dashboard que desenvolvi. A ideia é termos mais
  flexibilidade."* Relacionado mas distinto do open question logo acima
  sobre como agentes conversam entre si — este é sobre como um agente (ou
  pessoa) alcança contexto em geral. Toca [[Agents read primary sources]]
  (tool layer compartilhado); vale checar se a resposta já dada ali
  (tools determinísticas por agente) já cobre essa preocupação, ou se o
  dashboard é um acoplamento diferente, ainda não examinado.
