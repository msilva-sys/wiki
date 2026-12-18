---
type: concept
status: active
updated: 2026-12-18
date: 2026-08-17
aliases: [skills, packaging, skill packaging, distribution]
tags: [agents, skills, tokens, sharing, claude]
---

# Packaging as skills

**Wrapping a capability into a self-contained, distributable unit** — in practice,
a Claude *skill*: instructions plus any scripts, versioned as files, shareable, and
invocable without dragging its context along.

Filed as a concept because it has arrived independently from **seven sources**
without anyone setting out to establish it, and because it appears to answer two
problems that were being treated as separate.

## The claim

**Packaging is simultaneously the token-cost lever and the sharing mechanism.**

- **Cost** — a packaged capability fetches what it needs rather than being handed
  everything. Narrow retrieval is a design decision made at packaging time, not a
  tuning step afterwards.
- **Sharing** — a skill is a file. It can be sent, versioned, reviewed, and run by
  someone who didn't write it.

Same mechanism, two problems. That convergence is what makes it worth a page
rather than a bullet.

## The evidence

| Source | What it shows |
|---|---|
| [[2026-08-17 Matheus - Gabriel - CazéTV revenue recognition flow]] | The clearest natural experiment. **The component packaged as a skill works** (report audit, ~2 min); **the unpackaged one blows context and burns tokens.** Same author, same system, same day |
| ⇧ (part 2) | The same skill had **already been shared with his team** — packaging solved distribution without anyone planning it |
| [[Gabriel Packer - DAG-driven agent orchestration]] | An entire production system built from four skills — `orca-linear`, `orca-cli`, `orchestration`, plus one of his own |
| [[Gabriel Packer - solo founder AI workflow (part 1)]] | *"Write agent instructions to files, not memory. Memory compacts and agents forget context mid-task; files persist and every agent reads the same source of truth"* |
| [[Sharing the accounting automation with the team]] | Distribution options worked through for the accounting case; skills among them |
| [[Sharing via Projects - the accounting project]] | Projects as the container packaged work lives in |
| [[Rasmic - The 4-Step Agentic Engineering Workflow]] | Um workflow de engenharia inteiro empacotado como `AGENTS.md` + 4 skills nomeadas, `"model and harness agnostic"` — e o autor vive de entregar software pra terceiros com isso |
| [[Build your own vulnerability harness]] | A Cloudflare começou com uma skill de auditoria de ~450 linhas num repositório só e só criou arquitetura depois de a skill achar bugs reais. Em ~6 semanas a skill virou um sistema de 128 repositórios, com cada fase virando um agente, *"almost one-to-one"*. A skill é o protótipo do sistema, não só um jeito de distribuir |

The Gabriel case is the strongest because it is a controlled comparison: two
components, one packaged and one not, and the packaged one is the one that works.

**Argumento à parte, não evidência da tese — 2026-11-13.**
[[Rovo - What's the difference between a skill and tool]] defende skill por
transparência: dá para ver qual skill roda e em que passo, o que facilita
confiar e investigar. Não fala de custo nem de distribuição, por isso fica
fora da tabela.

## Why narrow fetching is the cost lever

msilva's diagnosis, 2026-08-17: an agent handed an entire 816-row Airtable table
plus an uploaded spreadsheet, when it needed slices of both. The fix proposed was
not a smaller prompt but **a skill that fetches only what's needed** — *"ensinar o
agente a aprender só o que você quer, que aí não estoura esse contexto."*

> [!warning] Packaging is not the whole cost story — and the numbers don't settle it
> The same investigation found a run of that flow cost **11 centavos** against ~$7
> earlier. ~~Cost is **intermittent**, which points at a **runaway execution** — two
> workflows firing concurrently — rather than context volume as the primary cause.~~
>
> **Struck 2026-08-18**: the author switched LLM provider between the two runs, so the
> delta isn't attributable to variance — see
> [[2026-08-17 Matheus - Gabriel - CazéTV revenue recognition flow]]. The runaway-execution
> hypothesis still stands on two people's independent judgement, but **not on this
> measurement.**
>
> The structural point is unaffected, and it is the one this page needs: **packaging
> addresses a fixed context premium; it does nothing about a broken trigger chain.**
> Different problems, different fixes, and packaging only reaches one of them —
> regardless of which turns out to dominate the bill.

## What packaging does *not* solve

**Maintenance.** This is the gap that survives. Gabriel's team has his skill — but
whether anyone other than the author can debug it is untested
([[Agent Flow]]). Distribution and maintainability are not the same property, and
the wiki has evidence only for the first.

Two things that plausibly close it, neither yet tried here: a **README carrying the
four-field spec** (inputs/outputs · consults/feeds · success criteria · limits),
and **tests**. Both are why [[How to implement A5 Watcher]] puts A5's triage logic
in `skill/` with a spec and a test directory beside it, rather than inline.

**Isolation.** A shared runtime undoes some of the benefit: on the finance team's
shared n8n licence, one person's stuck execution blocked debugging entirely and
~~crowded others' logs out of view~~ (see the note below — overstated; per-user
filtering, not crowding, is the real defect). Packaging the logic doesn't isolate
the runtime.

> [!note] Partly a settings problem, not purely a tenancy one — 2026-08-18
> One of the three symptoms had a mundane cause: **execution logs were not being
> saved at all**, and the team turned saving on for both failures and production runs
> ([[2026-08-18 Save n8n execution logs for audit]]). So *"crowded others' logs out of
> view"* overstated it — some of that history did not exist to be crowded.
>
> The stuck-lock and no-per-user-filtering halves stand, and they are genuine tenancy
> problems. **Worth separating**, because it narrows what packaging is being asked to
> solve: the runtime still isn't isolated, but observability on a shared runtime turns
> out to be configurable rather than structurally lost.
>
> More precisely still (transcript read 2026-08-18): **failed executions were being
> saved all along; successful production ones were not.** So the history wasn't crowded
> out — for successful runs it never existed. Per-user filtering is the real tenancy
> defect: the list is searchable by name only and sorted by recency, which is what
> pushed one person's runs out of view.

## Consequences already acted on

- A5's triage logic is specified as a **skill**, not inline code —
  [[How to implement A5 Watcher]].
- The agents monorepo keeps `shared/` **empty until two agents need the same
  thing**, so extraction follows evidence rather than prediction.
- `contracts/bug-sistema.md` is written first: the contract is the packaged
  interface between agents that don't exist yet.

## The team-generic vs. project-specific boundary is itself unsettled

New, 2026-08-18 ([[2026-08-18 1-1 Matheus - Luís]]). While migrating the proxy
backlog to Linear, msilva started from a set of Linear-automation skills he
associates with [[Orca (CDE)]], already stripping out Orca-specific references
to generalize them. At least **three divergent versions exist**, none official:
a "PM linear" skill attributed to Gabrielle, msilva's Orca-derived generalization,
and Luís's own — evolved further, and living inside the **"Fronte de Negócios"**
project repo rather than anywhere shared.

Luís named the risk directly: *"a gente tem coisas que são do nosso time [...]
elas não deveriam ter citação de nada de nenhum projeto [...] senão a gente vai
entrar num fluxo de despadronização muito grande."* A reusable skill that still
carries one project's name (Orca) is coupled to that project by construction —
packaging alone doesn't prevent this; naming and placement discipline does.

**A real, generic, team-wide skills/plugins repo is being built by Carol**
(repo literally named `livemode`), and **Luís is starting to help her build it.**
No standard exists yet, and Luís is explicit that's fine for now — *"a gente tem
que definir em algum momento como nosso padrão. Por enquanto [...] tá tudo bem."*

This adds a layer above what this page previously covered: the evidence so far is
about whether *one skill in isolation* works. This is the layer above it — which
skills are team-generic versus project-bound, and where the generic ones actually
live. Worth revisiting once Carol's repo exists as something to compare the
current fragments against.

## Um caso real, dentro do time — as skills de conexão do proxy, 2026-09-15

[[2026-09-15 Proxy e Fluxo Agêntico com Luís]]: Luís já tinha empacotado a
integração ao [[Airtable Proxy]] como duas skills desvinculadas do repo do
proxy — `airtable-proxy-connect` (registra o app, muda endpoint, verifica)
e `airtable-proxy-doctor` (diagnostica 401/403/telemetria ausente) — e
Matheus, colega de time, nem sabia que existiam até essa conversa. Instância
concreta do que esta página já registrava em teoria: packaging resolveu
compartilhamento sem ninguém ter planejado a distribuição (a skill "sai" do
repo do proxy sem precisar clonar nada).

**Mas expõe o lado da manutenção que a página já apontava como não
testado**: as skills ficaram pra trás de uma mudança de requisito real (a
autenticação por API key, `PRO-553`/`PRO-587`) sem que ninguém as
atualizasse — o autor original (Luís) não estava olhando pra elas, e quem
ia usá-las (Matheus, testando com Yasmin) não sabia que existiam pra
verificar se estavam desatualizadas. Empacotar resolveu achar e rodar a
capacidade; não resolveu sozinho saber que ela precisava de update.

**Reforça a resposta já registrada sobre onde skills genéricas vivem**:
Luís confirma de novo que é a Carolina quem está puxando o repo
`livemode` — ele começou uma versão própria antes, mas despriorizou; não
vai se meter enquanto ela cuida disso, a menos que ela peça. O destino de
longo prazo que ele imagina pras skills do proxy é o admin do Claude Cloud
(empresa toda, automático) — mas isso também ficou parado, pelo mesmo
motivo de não estar sendo envolvido nas decisões de plataforma.

## Framework externo — MKT1 "4 Cs", 2026-09-25

[[Marketing teams are stuck in single-player Claude mode. Here's how to go multiplayer]]
categoriza capability em seis tipos (skill/agent/sub-agent/workflow/MCP/plugin)
— mais fino que o [[Vocabulário do Fluxo Agêntico]] atual, que não nomeia
"sub-agent" nem "plugin" como termos próprios. O repo `livemode` da Carol
(seção acima) é exatamente o padrão de "capabilities num lugar único,
repo+plugin" que o artigo descreve funcionando no caso Buffer.

O artigo também propõe um pipeline de skills pra manter skills
(Build/Review/Publish + Dupe Check/Update + Maintain/Repo Stats) como
resposta ao problema de manutenção — a mesma lacuna que esta página já
registra como não resolvida. **Não testado, e o mecanismo real fica sem
explicação**: nem o artigo nem quem o leu (msilva) conseguem dizer como a
skill de "Update" acessaria o contexto da skill que está atualizando sem
reprocessar tudo. Candidato a pista, não resposta.

## Candidato a arquitetura — Skills Registry, 2026-10-02

[[Desenho de um Skills Registry corporativo]] parte dos mesmos três
problemas desta página (compartilhamento manual, manutenção que não
propaga, falta de controle de qualidade — agora com um caso concreto,
`pm-linear`) e propõe um registry central servido via MCP, com formato de
pacote na spec aberta `agentskills.io` (não o plugin marketplace do Claude
Code, descartado por não ser harness-agnostic). Ainda não resolve a
"manutenção" por completo — resolve distribuição/descoberta/trigger, mas o
gate de qualidade real segue em aberto, mesma lacuna que esta página já
registra.

## Quando uma skill morre — o critério descritor vs. workflow, 2026-10-20

[[Rasmic - The 4-Step Agentic Engineering Workflow]] divide skills em dois
tipos com destinos opostos conforme os modelos melhoram:

- **Descritor** — explica ao agente algo a que ele já tem acesso (como o
  código está estruturado, onde ficam as pastas). *"That's for sure gone.
  You shouldn't do that."*
- **Workflow** — codifica como a pessoa trabalha e o que ela aceita como
  pronto. Sobrevive, porque não é informação que o modelo possa derivar
  lendo o repo.

Isso dá a esta página um critério que ela não tinha: **nem toda skill
empacotada é igualmente durável, e dá pra dizer qual é qual antes de
investir em padronizá-la.** As skills de proxy do Luís
(`airtable-proxy-connect`, `airtable-proxy-doctor`) são workflow — carregam
a ordem dos passos e o que conta como integração verificada, não descrevem
o repo. O que envelheceu nelas foi um requisito do mundo (API key), não o
modelo ficar mais esperto. Consistente com o critério, não contra ele.

O mesmo autor prevê que o que aposenta as skills de workflow dele não é o
modelo, é o **harness** passar a incorporar a prática — o que empurra a
pergunta em aberto desta página sobre "qual deveria ser o padrão" uma
camada pra cima: padronizar no repo do time pode ser padronizar algo que o
harness vai absorver.

**Não testado aqui.** O critério é plausível e vem de prática relatada, sem
medição; nada no vault ainda mediu uma skill ficando obsoleta por melhora
de modelo, em vez de por mudança de requisito.

## Open questions

- **Como uma skill de manutenção enxerga o contexto da skill que mantém?**
  Levantado por msilva lendo
  [[Marketing teams are stuck in single-player Claude mode. Here's how to go multiplayer]]
  (2026-09-25) — nem a fonte
  externa nem esta página têm resposta ainda.
- **Candidato a resposta parcial, 2026-09-25**: ver
  [[A6 Curador deve padronizar e sinalizar defasagem de skills]] — atribuir
  a padronização e
  o sinal de defasagem a A6 Curador, não a uma skill isolada. Reasoning
  ainda não passou por Luís/Gabrielle.
- **Mecanismo real revelado, 2026-09-25**:
  [[Inside team MKT1's multiplayer AI setup]] (parte 3) mostra como a
  própria MKT1 resolve
  isso — `/skill-update` não enxerga a skill em abstrato, só lê a sessão
  específica em que a pessoa acabou de usá-la, disparado manualmente.
  Detecção de defasagem sem gatilho humano existe (`/skill-audit`,
  `/team-repo-stats`), mas é rasa — atividade de git, não conteúdo. Ou
  seja: nem a fonte do conceito automatizou isso de verdade; mantém
  humano no gatilho.

- **Does packaging survive complexity?** Every example here is small — a report
  audit, a Linear wrapper, a worktree manager. Nothing tests a skill doing
  something genuinely large.
- **Where do skills live** once there are several — the agents monorepo, a Project,
  or somewhere the whole company can reach? Bears on
  [[Sharing via Projects - the accounting project]]. **Partially answered
  2026-08-18**: Carol's `livemode` repo is meant to be that place for team-generic
  skills, though it doesn't exist as a working target yet.
- **Cross-area sharing** is unexamined. Within a team it works; between areas
  nobody has tried.
- **What should the standard actually be**, once Carol's repo and Luís's evolved
  "Fronte de Negócios" version can be compared against msilva's Orca-derived one?
  Nobody has done the comparison yet.
