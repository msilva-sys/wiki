---
type: log
updated: 2026-10-13



---

# Log

Append-only. Newest at the bottom. Never rewrite an entry.
Prefixes: `ingest` | `callout` | `query` | `synthesis` | `lint` | `refactor` | `decision`.

## [2026-09-04] ingest | Direcionamento PRO-84 PRO-87 (Luís)
- Read `raw/2026-09-04 Direcionamento PRO-84 PRO-87.html` (copied in from
  Downloads, dated-filename convention).
- New: `sources/Direcionamento PRO-84 PRO-87.md`,
  `decisions/2026-09-04 Deploy Airtable Proxy publicly on Cloud Run with
  per-app API keys.md`,
  `decisions/2026-09-04 Use Grafana Cloud for Airtable Proxy production
  telemetry.md`.
- Updated: `decisions/2026-08-21 Deploy Airtable Proxy privately behind
  VPN.md` (→ `status: superseded`),
  `syntheses/Grafana hospedado vs Cloud Monitoring para telemetria de
  produção.md` (→ `status: superseded`, kept as archived reference),
  `decisions/2026-08-19 Identify proxy apps by URL path, not header.md`
  (app-key layer activated, no longer future), `projects/Airtable
  Proxy.md`, `people/Luís Fernandez.md`.
- Flagged, not yet acted on: the memo maps `PRO-90` to "Load Balancer
  interno", but Linear's real `PRO-90` is the whole IaC (Pulumi) epic,
  still holding live work (`PRO-91`, `PRO-92`) — closing it as the memo
  literally says would cancel valid work. No open ticket matching
  "X-Api-Key backlog item" was found either (closest is the already-Done
  `PRO-79`). Linear changes (PRO-84/87 comments, PRO-90/93 disposition, new
  API-key ticket, PRO-87 title/scope correction) held pending msilva's call.

## [2026-09-04] ingest | 1-1 Matheus - Luís (confirmação PRO-84/87 + cronograma)
- Read `raw/Luis _ Matheus - 2026_09_04 17_45 GMT-03_00 - Anotações do
  Gemini.md` in full.
- New: `meetings/2026-09-04 1-1 Matheus - Luís.md`.
- Updated: `decisions/2026-09-04 Deploy Airtable Proxy publicly on Cloud
  Run with per-app API keys.md` (new fact: no VPN is used to reach
  internal apps, reinforcing why private networking was never viable, not
  just costlier), `projects/Airtable Proxy.md` (internal Sept-10 staging
  target vs. Carol's official Sept-15 date, flagged tension with the
  2026-08-19 no-due-dates decision; git workflow adjustment), `people/Luís
  Fernandez.md` (product-boundary stance with Carol, pending 2026-09-08),
  `index.md`.
- Not decided in this meeting, just confirmed: the deploy/telemetry
  architecture from [[Direcionamento PRO-84 PRO-87]] — msilva had already
  agreed in writing before the call.

## [2026-09-08] refactor | Ajuste dos tickets do Linear (PRO-84/87/90/92/93)
- Executa o ajuste de Linear que ficara pendente desde o ingest do
  [[Direcionamento PRO-84 PRO-87]] (2026-09-04): comentários de decisão em
  `PRO-84` (deploy público, Cloud Run) e `PRO-87` (Grafana Cloud); título
  da `PRO-87` corrigido ("sem mudar código" não era mais verdade);
  comentário de nota de escopo em `PRO-90` (sem fechar — ainda é o épico
  de IaC/Pulumi, `PRO-91` segue válido); `PRO-92` e `PRO-93` canceladas
  com comentário explicando o motivo (presas ao Cloud Monitoring,
  abandonado); ticket novo
  [PRO-553](https://linear.app/projetos-livemode/issue/PRO-553/adicionar-autenticacao-por-api-key-nas-requisicoes-ao-proxy)
  criado (Story, sub-issue de `PRO-84`) para a API key por app.
- Updated: `sources/Direcionamento PRO-84 PRO-87.md`, `decisions/2026-09-04
  Deploy Airtable Proxy publicly on Cloud Run with per-app API keys.md`,
  `decisions/2026-09-04 Use Grafana Cloud for Airtable Proxy production
  telemetry.md`, `projects/Airtable Proxy.md`.
- Nenhuma issue nova precisou de Estimate: nenhuma das ~34 issues do
  projeto tem esse campo preenchido, então `PRO-553` seguiu a prática real
  do time em vez do checklist da convenção ao pé da letra.

## [2026-08-17] refactor | LLM-wiki setup
- Initialized git in the vault; snapshot commit taken before any changes.
- Added `CLAUDE.md` (schema), `index.md`, `log.md`.
- Created `projects/ systems/ concepts/ people/ decisions/ sources/ meetings/ syntheses/`.
- Filed 5 pre-existing notes into the new structure; renamed two for readability
  (`proxy project` → `Airtable Proxy`, `envs prxy` → `Proxy Environments`).
- `raw/` designated the immutable source layer; currently empty.
- Open: no sources ingested yet; concepts/, people/, decisions/ are stubs.

## [2026-08-17] refactor | Schema: meeting-transcript ingest variant
- Added a transcript-specific `ingest` flow to `CLAUDE.md`: extract decisions /
  action items / open questions rather than summarize; attribute claims to the
  speaker; separate decided from discussed; judgment on what propagates.

## [2026-08-17] ingest | Onboarding Técnico - Matheus (2026-08-10)
- Source: `raw/2026-08-10 Onboarding Técnico - Matheus - Anotações do Gemini.txt`
  (renamed at msilva's direction to date-first; time and `(1)` suffix dropped).
- Machine transcription, low confidence — Gemini attributes all speech to
  Gabrielle Ferreira, including other speakers. Noted on the meeting page.
- New: `meetings/2026-08-10 Onboarding Técnico - Matheus.md`,
  `projects/Agent Flow.md`, `systems/LiveScript.md`,
  `concepts/Airtable Rate Limits.md`,
  `decisions/2026-08-10 Onboarding runs proxy and agent flow in parallel.md`.
- Updated: `projects/Airtable Proxy.md` — added a "Why this project exists"
  section (World Cup trigger, LiveScript *travas* as product debt, base-URL-swap
  migration, merged initiative) and flagged an unresolved tension: Gabrielle
  describes proxy-side 429 retry, but the page records v1 as
  observability-only with no intervention.
- Updated: `index.md`, `CLAUDE.md` (raw/ rename rule; transcripts satisfy the
  `sources/` lint check via `meetings/`).

## [2026-08-19] ingest | Luis / Matheus 1:1, 15:01
- Source: `raw/Luis _ Matheus - 2026_08_19 15_01 GMT-03_00 - Anotações do Gemini.md`.
- Discussed takeaways with msilva before writing, per the schema — confirmed
  the URL-based app identification is a **path** (`proxy.livemode.com/livescript`,
  not a subdomain) and that it's **settled**, not still pending Luís's earlier
  "mini relatório" ask.
- New: `meetings/2026-08-19 1-1 Matheus - Luís.md`,
  `decisions/2026-08-19 Identify proxy apps by URL path, not header.md`,
  `concepts/Claude Agent SDK.md`.
- Updated: `syntheses/How LiveScript sends the proxy X-App-Id header.md` —
  marked `superseded`, the whole header-injection option comparison retired by
  the new URL-path decision, kept as historical record.
  `projects/Airtable Proxy.md` — auth/identification section flags the
  supersession, not yet implemented. `concepts/Linear Project Structure.md` —
  fourth convention (only the active project needs structure now, delete the
  rest of the restored Jira backlog), msilva's autonomy on Linear decisions,
  `Release` added as an open question. `projects/Agent Flow.md` — dev-subagent
  design clarified as project-harness scope, not architecture scope; pointer
  to the new [[Claude Agent SDK]] concept; third independent confirmation
  (Luís, after Gabrielle and Carol) of the cross-project visibility pain.
  `people/Luís Fernandez.md` — Linear-org autonomy grant, visibility-pain
  confirmation, Claude Agent SDK experimentation, harness-scope statement.
- Also recorded but not promoted to pages: several open questions (what a
  Linear "Release" maps to, whether a written comparison report is still
  wanted, who originally deleted the Jira-migrated Linear issues, which
  restored issues are still valid) — left as open questions on the new
  meeting page rather than guessed at.

## [2026-08-19] callout | Four `[!msilva]` callouts on 2026-08-19 1-1 Matheus - Luís
- msilva answered four of his own open questions on
  `meetings/2026-08-19 1-1 Matheus - Luís.md` directly as `[!msilva]` callouts,
  same day the page was created. Discussed each in chat before resolving:
  1. **Mini-comparison report**: not needed — the identification decision is
     already settled.
  2. **`X-Api-Key`**: staying deferred and decoupled from the URL-path
     identification decision — not being touched now.
  3. **Linear "Release"**: resolved as *not* a distinct concept below
     Project — a release *is* a project inside the initiative, matching the
     LiveScript precedent already recorded on `concepts/Linear Project
     Structure.md` from Gabrielle's 2026-08-18 walkthrough. Milestones stay a
     manual per-project call; "ticket" = "issue."
  4. **Jira-restored issue validity**: msilva will personally triage the
     active project's own restored issues; folded into the existing action
     item rather than left as a separate question.
- All four callouts resolved as action taken and deleted from the page (they
  were to-do markers, not standing opinions).
- Updated: `meetings/2026-08-19 1-1 Matheus - Luís.md` (open questions
  resolved inline, action item extended), `concepts/Linear Project
  Structure.md` (Release open question answered, citing the resolution above).
- msilva's call, same session: the fifth open question (who deleted the
  original Jira-migrated Linear issues) doesn't matter and isn't worth
  pursuing — dropped, not answered. Updated:
  `meetings/2026-08-19 1-1 Matheus - Luís.md`.
- Confirmed by msilva: **LiveScript and the "roteiros" app are the same system** —
  merged into one page with both names as aliases.
- Per msilva's instruction, org-related material in the transcript (vendor
  evaluation, an inter-colleague disagreement, a team departure) was **left in
  the raw file and not filed**. No `people/` pages created this ingest;
  speaker attribution is inline on the meeting page instead.
- Open after this ingest: does proxy-side retry belong to v1? Is "Orca" a real
  system? Which agent gets built first and where does it live?

## [2026-08-17] refactor | Schema: derive dates automatically
- Added a `Dates` section to `CLAUDE.md` at msilva's request: never ask for a
  date that can be read.
- Precedence: file contents → filename → filesystem timestamps (last resort,
  must be flagged unverified). Evidence: the 2026-08-10 transcript reports
  `birth=2026-08-17`, i.e. its download date, a week after the meeting.
- Recorded PT month abbreviations and day-first `DD/MM/YYYY` parsing.
- Clarified `date:` (event) vs `updated:` (last touched) and which one leads a
  filename.

## [2026-08-17] lint | First health check
- 13 pages, 4 raw sources. Reported before changing anything.
- **Critical: live credentials found in [[Proxy Environments]]** — Airtable PAT,
  Firebase service-account private key, LogRocket / Bugsnag / integration keys.
  Present since 2026-08-11; committed to git by the setup on 2026-08-17.
- Also found: 3 uningested sources; malformed frontmatter in [[Zed Cheatsheet]];
  off-schema `type`/`status` on the prep note; `log.md` containing zero
  wikilinks; 3 broken links. No stale pages, no contradictions.
- Corroboration, not a defect: the env file independently confirms LiveScript =
  roteiros, the edit-lock *trava*, and the base-URL-swap migration mechanism.
  It also revealed an unexploited PRD/ADR corpus.

## [2026-08-17] refactor | Redact credentials from the wiki
- [[Proxy Environments]] rewritten: every non-browser-exposed credential replaced
  with `<REDACTED>`. All variable names, comments, base/table/field IDs kept —
  that was the actual knowledge. `NEXT_PUBLIC_*` values retained deliberately.
- Added a hard rule to `CLAUDE.md`: never write a credential into the wiki; stop
  and tell msilva if one is found.
- **Git history was NOT rebuilt** — the operation was blocked by the permission
  layer. The secrets remain recoverable from commits made on 2026-08-17.
  **Rotation of the Airtable PAT and Firebase service-account key is still
  required and is msilva's to perform.**

## [2026-08-17] ingest | Three 2026-08-14 meetings (first pass)
- Sources: the 1:1, Recap da Semana, and Papo de Projetos. `.docx` originals were
  read by extracting `word/document.xml`; msilva later supplied Recap as `.txt`
  and it was re-ingested in full from that.
- New: `meetings/2026-08-14 1-1 Matheus - Gabrielle.md`,
  `meetings/2026-08-14 Recap da Semana.md`,
  `meetings/2026-08-14 Papo de Projetos.md`, `projects/Pulse.md`,
  `decisions/2026-08-14 Migrate project management from Jira to Linear.md`,
  `decisions/2026-08-14 No mandatory PR review while the proxy is pre-production.md`.
- Updated: [[Airtable Proxy]] (app auth is **active**, not deferred phase 3 —
  Luís reordered the issues; World Cup caused **data loss**; msilva's own framing
  of the project), [[LiveScript]] (data loss; first confirmed over-fetch found;
  roteiros identity now confirmed three ways), [[Agent Flow]] (token cost as a
  design constraint; sharing as the underlying problem; PRD→delivery scope),
  `CLAUDE.md` (Jira → Linear), `index.md`.
- **Date correction**: `raw/2026-06-14-Papo de Projetos…` is misnamed — its
  content header reads `ago. 14, 2026`. Filed as 2026-08-14 per the
  file-contents-over-filename rule. Raw filename left untouched.
- **Correction to an earlier page**: the review-flow decision was initially
  recorded as confirmed in two meetings. Wrong — the Recap describes a *separate*
  change on the Farol project, reviewed by an AI in a fresh session rather than
  by Luís. Corrected on the decision page.
- Resolved: **Orca is real** — cited as the example of a project essential to
  operations. Distinct from an unrelated orchestration tool of the same name.
- Excluded per msilva's standing instruction: contract, working hours, commute,
  previous employer, team socializing, org structure, hiring, role transitions.
- Open: deadlines for both projects (meeting set for end of week beginning
  2026-08-17); does the design doc's phase numbering still mean anything; where
  the first agent lives; locating the PRD/ADR corpus and the documentation Hub.

## [2026-08-17] lint | Second health check
- 19 pages, 4 sources, 7 commits.
- **Credentials still present in git history** — unchanged; the purge remains
  blocked and rotation is still outstanding.
- Found: [[2026-08-14 Papo de Projetos]] had been built from Gemini's summary
  only (32 of 309 lines read); stale `.docx` source path on
  [[2026-08-14 1-1 Matheus - Gabrielle]] after msilva re-supplied it as `.txt`;
  the "observability-only" framing now contradicted twice over; unfixed
  frontmatter items carried from the first lint.
- Clean: raw coverage complete, every page indexed, no stale pages, working tree
  free of secrets. Hubs formed — [[Airtable Proxy]] 14 inbound links,
  [[LiveScript]] 12, [[Agent Flow]] 11.

## [2026-08-17] ingest | Papo de Projetos, re-ingested in full
- Rebuilt [[2026-08-14 Papo de Projetos]] from the complete transcript. Better
  source than the others: Gemini labelled multiple speakers correctly.
- **Orca substantially upgraded**: a machine-learning system, in production,
  whose automation is valued at ~10 headcount and which cannot go down. Now the
  stronger candidate for the first monitoring agent in [[Agent Flow]].
- **`Brain` repository discovered** — a company-wide Markdown-in-GitHub knowledge
  base rendered into a Hub, with per-project architecture/decisions/README pages.
  Direct precedent for this vault and overlaps the proposed institutional-memory
  agent. msilva has write access and was asked to correct his own entries.
- Also recorded: the team's five own products (CRM, Orca, LiveScript, Taxonomia,
  Pulse); a homologation flow being built for large projects; project ownership
  resting with area managers; Luís is part-time (afternoons); the matriz de
  eventos — the source of the `AIRTABLE_MATRIZ_*` IDs in [[Proxy Environments]] —
  was built by a departed colleague and maintained by Arthur Tavares, who is
  changing area.
- Verified the re-supplied 1:1 `.txt` against the earlier `.docx` extraction:
  same content, same endpoint. **No re-ingest needed** — only the source path was
  corrected.

## [2026-08-17] refactor | Lint fixes
- [[Zed Cheatsheet]] frontmatter repaired — the delimiter and fields had
  collapsed onto one line, so nothing parsed.
- Meeting prep note given an `updated:` field; `meeting-prep`, `reference`, and
  `draft` added to the schema's enumerations rather than forcing the page to fit.
- `CLAUDE.md` now exempts itself, `index.md`, and `log.md` from frontmatter and
  orphan checks, so lint stops re-reporting them.
- Citation example de-linked so it no longer registers as a broken link.
## [2026-08-17] ingest | 1:1 re-read from the .txt source
- Read the re-supplied `.txt` directly rather than relying on the earlier
  comparison against the `.docx` extraction. **The comparison had been too
  shallow** — it matched line counts, byte counts and the final line, which
  established the transcript bodies were the same but missed detail.
- **The `.txt` is transcript-only**: it drops Gemini's summary block that the
  `.docx` carried. Every existing claim on the page is supported by the
  transcript body, so nothing was invalidated, but the `.txt` is the thinner
  source of the two.
- **Two additions the first pass missed**, both on [[Agent Flow]]: the design
  approach is genuinely undecided between a deterministic flow and simply
  exposing tools to agents, and **Luís suggested graph-based approaches**
  (transcription garbled — flagged unverified). Also recorded msilva's prior
  related work and Gabrielle's ownership framing.
- Pinned Gabrielle's leave to the week of 2026-08-24 by cross-referencing
  [[2026-08-14 Papo de Projetos]].
- Lesson recorded: verifying a file by metadata is not the same as reading it.

## [2026-08-17] ingest | Fluxo Agêntico diagram (14 agents)
- Source: `raw/fluxo_agentico_ajustado (2).html` — an SVG architecture diagram,
  the design artifact behind [[Agent Flow]]. First non-transcript source.
- New: `sources/Fluxo Agêntico diagram.md` with the full 14-agent table and flow.
- **Three corrections to [[Agent Flow]]**, which had been built from the verbal
  description only: **A6 Curator is the architectural centre**, not one of six
  transversal agents; **A5 Watcher is not transversal** and feeds back directly
  into A3 Executor; **A13 Deduplication blocks**, it doesn't merely advise.
- Noted `Bug (sistema)` as a machine-generated entry channel — the likely
  integration point between the [[Airtable Proxy]] and [[Agent Flow]].
- The diagram is a **revision**: stale HTML comments preserve an older numbering
  (e.g. `A10: Project Orchestrator` now renders as A8), so agents were renumbered
  at least once. Rendered labels treated as authoritative.
- Date unresolved — no internal or filename date; filesystem mtime is the
  download. Flagged unverified per the Dates rule.
- **Schema fix**: the `sources/Source: <Title>.md` convention was unusable — a
  colon is an illegal filename character on Windows. Dropped the prefix.
- Raised: the `Brain` repository overlaps A6 Curator, i.e. the centrepiece of the
  architecture rather than a peripheral component.

## [2026-08-17] synthesis | Agent Flow research agenda
- msilva stated the project is at the **research step**. Recorded as
  `phase: research` on [[Agent Flow]].
- New: `syntheses/What should the Agent Flow research phase study.md`, derived
  from existing pages only — no external research performed yet.
- **Names a sequencing problem not previously identified**: A5 Watcher, the
  suggested first build, has no consumers (A3 doesn't exist), and almost every
  agent depends on A6 Curator, making A6 a precondition rather than a peer. The
  real first decision is leaf-that-proves-plumbing vs hub-everything-needs.
- Four research tracks: resolve A6 against `Brain` (blocking); the
  deterministic/autonomous fork; adoption (the recorded cause of the prior
  failure, unaddressed by the diagram); and what feeds `Bug (sistema)`.
- Observed that the diagram is **not paradigm-uniform** — A13 must be
  deterministic to block, while A3 and A9 create sub-agents dynamically. So the
  question is which parts are deterministic, not which paradigm wins.
- Sequencing tied to the calendar: Gabrielle on leave from the week of
  2026-08-24, Luís part-time afternoons, deadline meeting end of the week of
  2026-08-17.

## [2026-08-17] refactor | Lint fixes (continued)
- **Not done**: the two dangling links from the meeting prep note
  (`Claude - context window and large data`,
  `LiveMode - AI tooling and data access`) are left as intentional to-do markers.
  Writing those pages means reading that note in full first — creating them from
  a skim is the mistake that produced the bad Papo page.

## [2026-08-17] synthesis | LiveScript → proxy auth (X-App-Id, GC-5)
- Source: code investigation of `livemode-roteiros-nextjs` + the installed
  `airtable` SDK v0.12.2 (`node_modules/airtable/lib/*.js`), plus the pasted GC-5
  task note. No `raw/` file — findings are code-derived, so filed as a synthesis,
  not a `sources/` page.
- Also posted as a comment on the proxy epic **AIRTABLEGC-5** ("Auth + multi-app"),
  comment id 10085 — the LiveScript client-side counterpart to that proxy work.
  (Jira, not Linear, at msilva's explicit direction despite the migration.)
- New: `syntheses/How LiveScript sends the proxy X-App-Id header.md`. Core
  findings, all verified in code: (1) the SDK's 401 → "provide valid api key"
  message is synthesized from the status code, ignoring the body
  (`base.js:119-121`) — a red herring for a missing `X-App-Id`; (2) `customHeaders`
  is a no-op in v0.12.2 for every op the app uses (all go through the deprecated
  `runAction`/`run_action.js`, not `makeRequest`); (3) `createMonitoredAirtableBase`
  is metrics-only and never touches outbound HTTP, so only the REST wrapper can
  set the header app-side; (4) the SDK uses its own `node-fetch`, so a global
  `fetch` patch misses it. Two fixes left open pending research: a startup
  `node-fetch` interceptor (Option A, doubles as the OTel propagation seam) or an
  SDK upgrade (Option B).
- **Corrections to the recorded onboarding model** on [[Airtable Proxy]] (design
  §4/§11): `X-Api-Key` is deferred (only `X-App-Id` now), and "drop the PAT" is
  not literally possible — the SDK always sends `Authorization: Bearer` and won't
  start without a non-empty key, so the app needs a **dummy** `AIRTABLE_API_KEY`
  and the proxy must overwrite the header. Annotated points 2 and 4 inline rather
  than rewriting them.
- Updated: [[Airtable Proxy]] (two inline corrections), [[LiveScript]] (new
  "Wiring to the proxy (auth)" section), [[Proxy Environments]] (the "uncomment
  one variable" note flagged incomplete — 401s without the header first),
  `index.md`.
- Open (carried to the ticket): does the proxy overwrite the incoming
  `Authorization`? Does it serve the Metadata API or only the data plane? Both
  gate how narrowly the interceptor is scoped.

## [2026-08-17] synthesis | Agent Flow research agenda
- msilva stated the project is at the **research step**. Recorded as
  `phase: research` on [[Agent Flow]].
- New: `syntheses/What should the Agent Flow research phase study.md`.
- First version argued a **sequencing problem**: A5 Watcher has no consumers and
  A6 Curator is a precondition, so the first decision was leaf-vs-hub.
- Per msilva's instruction, the `Brain` repository was **dropped as a research
  track**. The factual record of its existence stays in
  [[2026-08-14 Papo de Projetos]]; only the agenda changed.

## [2026-08-17] ingest | Fluxo Agêntico project instruction
- Source: `raw/instrucao-projeto-fluxo-agentico.md.txt` — *"Instrução do Projeto:
  Fluxo Agêntico AI-First"*, created by Gabi. **The authoritative spec for
  [[Agent Flow]]**; supersedes verbal descriptions and the diagram.
- New: `sources/Fluxo Agêntico project instruction.md` — per-agent specification
  for all 14, the authoritative connection list, and the build strategy.
- **Corrected the synthesis**: the sequencing problem it led with **does not
  exist**. The instruction mandates *"anárquica primeiro, integrada depois"* —
  agents built independently, in production individually, explicitly **without
  cross-dependency**. A consumer-less A5 is the method, not a problem. Correction
  left visible on the page.
- Resolved: **autonomy over determinism** (AI-First — *"a IA é o meio de
  execução"*, humans as strategic approvers); **`Bug (sistema)`** is A1 ingesting
  *"alertas de sistemas"*; the intelligences' dotted lines go to **A9**; **A12
  also hard-blocks**, so A13 isn't the only gate; the project currently lives in a
  **claude.ai Project** with an unconfigured recurring-task facility.
- Recorded A5's concrete cadences (health 5 min / usage 1h / report 24h) and the
  four-part agent spec template the instruction requires: inputs and outputs,
  dependencies, success criteria, **limits**.
- New open questions: **Monday** is listed as an intake channel despite the Linear
  migration; **A9's controlled stack omits Go** while the [[Airtable Proxy]] is
  Go; whether **Programado** can drive a 5-minute cadence.
- Track 2 reframed: scheduling and runtime is now the sharpest unknown, and token
  cost binds there — a 5-minute cadence is ~288 invocations/day.

## [2026-08-17] ingest | Matheus / Gabriel — CazéTV revenue recognition
- Source: `raw/Matheus _ Gabriel - Fluxo de reconhecimento da receita cztv -
  2026_08_17 15_02 GMT-03_00 - Anotações do Gemini.txt`. The consultation
  Gabrielle routed to msilva on 2026-08-14; held today.
- New: `meetings/2026-08-17 Matheus - Gabriel - CazéTV revenue recognition flow.md`.
- Gemini attributed **every** line to msilva this time — the inverse of the
  earlier transcripts. Attribution inferred from content.
- **The $7/day token case now has a mechanism**, not just a number: wholesale
  context loading (an entire 816-row Airtable table fed to an agent that needs
  slices) plus a probable **loop** repeating operations. Gabriel's working
  component is the one packaged as a **skill that fetches narrowly**; the broken
  one is unpackaged.
- **n8n is the de facto runtime** for agent flows here, on a **licence shared with
  finance** — no isolation, executions crowd each other's logs, and a stuck
  *"fechamento em andamento"* lock blocked the debugging session entirely.
- Updated: [[Agent Flow]] (token cost now has a diagnosed cause),
  [[What should the Agent Flow research phase study]] (Track 2 shortened — n8n
  already answers much of the runtime question), `index.md`.
- First recorded instance of msilva doing the **A4 Teacher** job by hand:
  diagnose, explain, agree next steps.
- Financial figures deliberately not recorded; the process is, since the
  automation can't be reasoned about without it.
- Open: the review can't proceed until Gabriel resets the stuck lock and produces
  an execution with logs.

## [2026-08-17] refactor | Cite airtable.js source for the customHeaders limitation
- Added upstream source permalinks to
  [[How LiveScript sends the proxy X-App-Id header]] finding #2: `run_action.ts`
  (hardcoded headers, no `customHeaders` merge — verified via raw GitHub),
  `base.ts` (`makeRequest` merges them), `airtable.ts` (the constructor option
  that makes it *look* usable).
- Recorded that **no official doc states the limitation** — the README advertises
  `customHeaders` without noting it's inert on the deprecated `runAction` path, so
  the source is the only authoritative evidence.
- Also confirmed out-of-band (npm dist-tags): **0.12.2 is the latest published
  version**, so "Option B — upgrade the SDK" has no target. Left the synthesis's
  Option B wording as-is for now (still says "unconfirmed a version exists");
  flagged to tighten on the next pass.

## [2026-08-17] synthesis | GC-5 implemented — X-App-Id on both transports; code review #1 fixed
- Context: a code review of `livemode-roteiros-nextjs` flagged that our
  uncommitted GC-5 change broke `pnpm test` (→ `pnpm build`): a top-level import
  of `AIRTABLE_APP_ID` from `airtable-constants` dragged in its load-time
  `requireEnv()`, so the monitoring suites threw at import. Confirmed by running
  the two suites. Fixed by moving the constant into its sole consumer
  (`airtable-monitoring.ts`). Suite green: 47 files / 370 tests.
- Implemented the REST-path half of GC-5: `X-App-Id` injected centrally in
  `fetchAirtableWithMonitoring`; `airtableApiBaseUrl()` makes **data-plane** REST
  honour `AIRTABLE_ENDPOINT_URL` like the SDK; **metadata** API pinned to
  `AIRTABLE_METADATA_BASE_URL` (direct) pending the proxy contract.
- Commits in `livemode-roteiros-nextjs` on `feature/airtable-proxy-observability`:
  `754896b` (SDK path — pnpm patch + monitored-base header + constant move) and
  `d565c26` (REST path). Both validated: `tsc --noEmit` clean, 370 tests, lint clean.
- Updated: [[How LiveScript sends the proxy X-App-Id header]] (Resolution section;
  Options A/B marked not-taken, B confirmed impossible), [[Airtable Proxy]]
  (point-2 warning → resolved), [[LiveScript]] (GC-5 wiring section → implemented),
  `index.md` (synthesis line; removed a stray `a`).
- Still open (gate the endpoint flip): does the proxy overwrite `Authorization`,
  and does it serve the Metadata API. The 5 metadata call sites stay direct and
  still need a real PAT until answered.

## [2026-08-17] lint | Third health check
- 27 pages, 8 raw sources, 16 commits.
- **Credentials still in git history** (6 commits) — third lint reporting it.
  Purge remains blocked; PAT and Firebase key rotation still outstanding.
- Found: the "observability-only" claim is now contradicted by shipped code;
  three accounting pages misfiled in `sources/` with `type: reference`, missing
  `status`/`updated`, absent from the index, one a full orphan; an empty
  `Novo(a) Documento de Texto.txt` in `raw/`; the prep note still `draft` after
  its meeting date.
- Clean: raw coverage complete, no stale pages, no other contradictions, working
  tree free of secrets, one legitimate dead-end page.

## [2026-08-17] refactor | Lint fixes — misfiled reference pages, stale claim
- **Corrected [[Airtable Proxy]]**: *"no enforcement"* removed. The proxy 401s
  requests without `X-App-Id` — that is enforcement, shipping in v1 — and
  proxy-side 429 retry is intended. Narrowed the claim to "no caching, no
  rate-limiting" and kept observability-*first* as the strategy. Correction left
  visible rather than silently rewritten. This closes a tension carried since the
  first lint.
- **Moved to `reference/`** (they are original material, not summaries of `raw/`
  documents, so `sources/` was wrong): [[Claude capabilities map - accounting data scope]],
  [[Sharing the accounting automation with the team]],
  [[Sharing via Projects - the accounting project]]. Added `status:`/`updated:`
  and aliases; all three now in `index.md`.
- **Resolved both dangling links.** The prep note's `## Related` section pointed
  at two never-written placeholders; the three companion pages above already
  covered that territory, so the links were repointed rather than new pages
  invented. **The wiki now has zero broken links.**
- **Wired the sharing research into [[Agent Flow]]** — the substantive find. The
  project names collaborative maintenance as the gap it exists to fill, and a
  worked page on distributing one person's workflow to a team had been sitting
  unlinked in the wrong folder. Combined with the Gabriel session (working
  component = packaged skill, broken one = unpackaged), **packaging is emerging
  as both the token-cost lever and the sharing mechanism.**
- Not touched: the empty file in `raw/` (immutable layer, needs msilva's word).

## [2026-08-17] ingest | Gabriel session, part 2 (15:31)
- Source: the 15:31 transcript — a **second segment of the same meeting**, after
  the stuck lock was cleared. Appended to the existing meeting page rather than
  creating a second one; both files now listed in its frontmatter.
- **Corrects a claim carried across three pages**: ~$7/day is the **bad case**,
  not the characteristic cost. One observed run cost **11 centavos** against ~670
  earlier, same flow, same day. Cost is intermittent, so the primary suspect
  shifts from context volume to a **runaway execution** — two workflows firing
  concurrently where one should chain into the next. Prime suspect: the
  `simplificado` pass-through workflow.
- **Corrects the sharing claim on [[Agent Flow]]**: work *can* be handed to a
  team today — the colleague had already shared his Claude skill, and the n8n
  instance is team-wide. The real gaps are narrower: **maintenance by someone
  other than the author**, **isolation** on a shared instance, and **cross-area**
  sharing.
- New fact: a **token-consumption dashboard exists** and is obtainable on request.
  The measurement instrument for a constraint the wiki had only recorded as unease.
- Separated two failure classes that were being conflated: **business-rule
  comprehension** (the revenue figure is wrong) versus **execution/orchestration**
  (runaway cost, concurrency, missing logs).
- Updated: [[Agent Flow]] (two corrections),
  [[What should the Agent Flow research phase study]] (cost causes reordered — a
  broken trigger chain on a 5-minute cadence compounds where an oversized prompt
  does not).
- Open: execution traceability is still the blocker; the revenue number is still
  wrong.

## [2026-08-17] ingest | Gabriel Packer — DAG-driven agent orchestration
- Source: `raw/Clippings/Gabriel Packer → visorfinance.app (@gkpacker) no X.md`,
  published 2026-07-23, clipped 2026-08-17. First web-clipped source, and the
  first with reliable dates in its own frontmatter.
- New: `sources/Gabriel Packer - DAG-driven agent orchestration.md`.
- **Almost certainly the model Luís shared** — it uses Orca, orchestrates
  information flow, and is graph-based, matching all three details msilva recorded
  in [[2026-08-14 1-1 Matheus - Gabrielle]].
- **Resolves "gráfis"**: Luís meant a **dependency graph (DAG) driving execution
  waves** — explicit `blockedBy` edges, parallelism from the graph rather than
  from agent count. Previously flagged unverified on [[Agent Flow]].
- **Resolves the Orca collision**: Livemode's Orca is a business-critical ML
  system; Packer's Orca creates git worktrees and runs agent terminals. Unrelated.
- Recorded as a **production-tested implementation of the projects branch**
  (A7→A8→A9): orchestrator that writes no code, waves off a fresh `origin/main`,
  one agent per ticket, human quality gate at merge.
- **His ticket template is effectively A7's output spec** — scope and explicit
  out-of-scope, acceptance criteria, test scenarios, affected files, `blockedBy`,
  rollout and kill switch, success metrics. *"Colocar mais agentes não corrige uma
  especificação ruim"* — which argues A7, not A9, is the highest-leverage agent.
- Third independent convergence on **skills as the packaging unit**.
- Updated: [[Agent Flow]] (graphs resolved, Orca disambiguated, prior-art section),
  [[What should the Agent Flow research phase study]] (Track 2b added; the Luís
  artifact removed from the blocking list), `index.md`.
- Caveats recorded: solo founder, single codebase, and one-agent-per-ticket where
  A9 is specified to spawn sub-agents on demand.

## [2026-08-17] ingest | Gabriel Packer — solo founder AI workflow (part 1)
- Source: `raw/Clippings/Post by @gkpacker on X.md`, published 2026-03-26.
  **Part 1** of the series whose part 2 was ingested earlier today.
- New: `sources/Gabriel Packer - solo founder AI workflow (part 1).md`;
  cross-linked from the part 2 page.
- **The delta between the two posts is the finding**: part 1 dispatches every
  ticket by hand, part 2 automates only that. Every quality gate, the spec
  discipline, and the human merge review are unchanged. **He automated the
  coordination and left the judgement alone** — a migration order, not just a
  target state.
- New material from part 1: a quality-gate-heavy pipeline (QA agent driving Chrome
  via DevTools, CI, manual test, staging, post-deploy verification); **two levels
  of parallelism** (DAG across tickets; function contracts agreed between
  implementation and test agents within one); the loop closing on **AppSignal +
  PostHog**, which is A11 Product Intelligence performed by a human; and
  role-specialized agents rather than on-demand sub-agents.
- **Outside lesson worth keeping**: a practitioner reply — *"write agent
  instructions to files, not memory […] files persist across sessions and every
  agent reads the same source of truth."* Direct design input for **A6 Curator**,
  and the premise this wiki already runs on.
- **Linear ships its own agent**, which Packer judged comparable to his first
  stage but less flexible. Relevant given
  [[2026-08-14 Migrate project management from Jira to Linear]].
- **Tooling instability recorded**: Conductor (March) → Orca (July). Argues against
  committing to a single orchestrator.
- New open question: nothing among the 14 agents covers **automated QA**, which is
  a first-class stage in Packer's flow. Gap or deliberate omission?
- Updated: [[Agent Flow]], [[What should the Agent Flow research phase study]],
  [[Gabriel Packer - DAG-driven agent orchestration]], `index.md`.

## [2026-08-17] lint | Fourth health check
- 29 pages, 20 commits. **Structurally clean** — no frontmatter gaps, no orphans,
  no broken links, no stale pages, everything indexed.
- **Credentials still in git history** (6 commits), fourth report. Rotation
  outstanding.
- Content findings: [[Agent Flow]] and its synthesis recommended **different first
  builds** (A5 vs A7) without reconciling; time-critical questions for Gabrielle
  scattered across five pages with her leave starting the week of 2026-08-24;
  **packaging** and **token cost** are themes with no `concepts/` home despite
  four and three sources respectively; `people/` still empty while operational
  who-knows-what accumulates in meeting pages.
- Noted a limitation: the mechanical checks (links, frontmatter, orphans) do not
  read page bodies, so intra-page contradictions pass them.

## [2026-08-17] query | Agent Flow
- Answered from [[Agent Flow]], both Fluxo Agêntico sources, both Packer sources,
  and [[What should the Agent Flow research phase study]]. No new synthesis page —
  the research agenda already covers the ground.
- **Two defects found by reading the page**, both missed by the lint: a duplicated
  "longer-term ambition" paragraph, and an internal contradiction where the
  Philosophy section recorded autonomy as settled while "Design approach" and
  "Open questions" still listed deterministic-vs-autonomous as the first open call.

## [2026-08-17] refactor | Fix query-surfaced defects; reconcile A5 vs A7
- Removed the duplicated paragraph on [[Agent Flow]].
- **Resolved the deterministic/autonomous contradiction**: the spec settles
  autonomy; what remains open is **where the human gates sit**. Bounded by two
  facts already recorded — A12 and A13 must be deterministic because they block,
  and Packer keeps a human gate at merge.
- **Reconciled A5 vs A7** in [[What should the Agent Flow research phase study]]:
  they answer different questions. A5 is the safest *first build* (closed scope,
  no human initiative required); A7 is where the *leverage* is (spec quality
  bounds everything downstream). Recommendation recorded: **A5 first, specified to
  A7's standard.**

## [2026-08-17] synthesis | Which agent should be built first
- Worked through in discussion with msilva. New:
  `syntheses/Which agent should be built first.md`.
- **Conclusion: A5 Watcher, targeting the [[Airtable Proxy]]'s telemetry.**
- **The load-bearing argument is narrower than the wiki previously implied**: not
  that A5 is best-specified, but that it is the **only agent needing no human
  initiative** — the one documented cause of the prior attempt's death.
- Recorded the honest case *against* A5 so it isn't rediscovered: least
  agent-shaped of the fourteen, most cost-exposed (~288 invocations/day against a
  runaway-loop failure mode), teaches least, and Gabrielle's suggestion predates
  every document now in hand.
- **A1 evaluated as the alternative** at msilva's prompting. Better second build:
  most-connected agent where A5 is least; produces nothing usable alone; maximally
  exposed to the adoption failure; and its data contract can't be designed before
  its consumers exist. Named explicitly that **choosing A1 first is an argument
  against anarchic-first**, and should be raised with Gabrielle as such.
- **Scope caveat recorded**: the proxy serves incident detection cleanly, but its
  anti-pattern dashboards are *technical* opportunity (inefficient queries), not
  the *product/process* opportunity the instruction specifies. Must be stated in
  A5's spec rather than silently redefining the agent.
- **Timing dependency identified**: the proxy carries no production traffic until
  GC-5 lands, so the two tracks become usefully sequential — GC-5 → real telemetry
  → A5 has data → A5 produces `Bug (sistema)`. Specify A5 now against telemetry
  being built now.
- Flagged for repo verification: `hasFilter`/`recordCount`/`bytes` are recorded as
  coming only from LiveScript's SDK wrapper, so some anti-pattern panels may be
  app-fed. Code wins over docs.
- Updated: [[Agent Flow]], [[What should the Agent Flow research phase study]],
  `index.md`.

## [2026-08-17] synthesis | A5 as event receiver, and the risks that introduces
- Continued the A5 discussion. Expanded
  [[Which agent should be built first]] with the watching mechanism and its risks.
- **A5 does not poll.** Grafana alert rules already evaluate on a schedule and
  fire; A5 becomes the **webhook receiver**. Matches the spec, which lists
  *"webhooks"* and *"alertas de sistemas"* among A1's channels. Cost falls from
  ~288 invocations/day to *(real incidents)* + one daily pass, and detection stays
  deterministic and free in PromQL.
- **The proxy is not modified** — its telemetry path is deliberately non-blocking
  (drops rather than stalls), and Grafana already does the alerting.

**Settled with msilva 2026-08-17:**
- **Hybrid**: event-driven incidents, periodic 24h pass for opportunities, which
  are trend-shaped and have no firing moment. The 5-minute cadence belongs to
  Grafana.
- **Grouping and throttling** in Grafana's notification policy, applied *before*
  the agent, plus a daily invocation ceiling that fails closed.
- **The daily pass doubles as a dead-man's switch** — event-driven monitoring
  otherwise fails silently, and there is a documented instance of exactly that
  (Gabriel's stuck lock with no logs on the shared n8n instance).
- **A5 gets direct access to Prometheus, Loki and the observability stack**, not
  just alert payloads — otherwise the intelligence migrates into static thresholds
  and A5 degrades into a notification formatter.
- **Explicit limit**: A5 never quotes payloads or headers into an issue; IDs and
  metrics only. Also: files but never fixes, never touches production, stays
  silent unless it can say why something matters.

**Open direction, explicitly not a decision** — msilva raised implementing A13.
Recorded because A5 without A13 generates precisely what A13 exists to block:
recurring conditions filing the same issue daily. The observation worth keeping is
that **A5's required dedup logic and A13's purpose are the same thing**, so A13 may
be the natural second build. Undecided: separate agent, or logic inside A5.

- Also recorded as accepted risk: alert fatigue carries higher stakes than the
  prior attempt (Linear is the team's live board, mid-migration), and **nothing can
  be tuned until GC-5 lands** — the tuning loop *is* the project.

## [2026-08-17] query | A5
- Answered from [[Fluxo Agêntico project instruction]],
  [[Fluxo Agêntico diagram]], [[Agent Flow]] and
  [[Which agent should be built first]]. No new page — the synthesis already
  holds it.
- Surfaced a maintenance hazard: `AGENTS.md` had been created as a **full copy** of
  `CLAUDE.md` (identical but for self-references).

## [2026-08-17] refactor | AGENTS.md becomes a pointer, not a copy
- Two copies of the schema would drift, and the schema is the one file where drift
  is expensive.
- `CLAUDE.md` kept **canonical** — it is the file this environment auto-loads, and
  the mechanism the vault has relied on throughout.
- `AGENTS.md` rewritten as a pointer to it, repeating **only** the two hard rules
  (never write a credential; never modify `raw/`) so a tool reading that file alone
  still fails safe. Those two are stable, so the drift risk is negligible and the
  safety value is not.
- `CLAUDE.md` updated: directory layout now names `AGENTS.md` and explains the
  arrangement, with an explicit *don't re-duplicate the schema* instruction so a
  future session doesn't helpfully undo this. Frontmatter exemption extended to
  cover it.

## [2026-08-17] synthesis | How to implement A5 Watcher
- New: `syntheses/How to implement A5 Watcher.md` (`status: draft` — unvalidated
  against the repo). Linked from [[Which agent should be built first]] and
  `index.md`.
- **The GC-5 dependency is narrower than recorded.** The repo ships a local
  `grafana/otel-lgtm` stack, so the proxy can be run against a sandbox base with
  deliberately bad traffic generated on purpose — unfiltered reads, N+1 loops,
  enough volume to trip 429s. Rules, notification policy, receiver, dedup, the
  skill and the daily pass can all be built and validated **before** GC-5 lands.
  **Only threshold tuning needs production traffic.**
- **Alert rules belong in the proxy repo**, provisioned as code beside the
  dashboards — they depend on metric names the proxy emits, and should version with
  the code that emits them.
- **The existing 429 rule needs re-tuning**: `increase(...[5m]) > 0` fires on any
  single 429, and 429s are bursty by design. Needs a rate plus a `for:` duration so
  it fires on sustained limiting.
- **A proxy-liveness alert is missing and matters most** — without a no-data rule,
  a dead proxy produces silence, which the event-driven design cannot distinguish
  from health.
- **Dedup via Linear as the state store** — fingerprint from the alert's grouping
  labels, search for an open issue, comment rather than create. That logic *is*
  A13's core scoped to one producer, and needs no new infrastructure.
- **New open decision surfaced**: n8n versus a Cloud Run service for the receiver.
  n8n is free and is the area's runtime; Cloud Run is isolated and already the
  proxy's target. The shared-n8n isolation problem is documented, not hypothetical.
- Recorded read-only credentials as a structural enforcement of the "never fixes"
  limit, and success criteria led by **action rate** — the proportion of filed
  issues a human acts on — as the anti-fatigue measure.
- Flagged **verify against the repo**: exact metric names and label sets, and the
  metrics-vs-logs naming convention, before writing PromQL.

## [2026-08-17] decision | Agents live in a monorepo, starting with A5 only
- msilva: **monorepo layout, single-agent contents.** Explicitly not building
  infrastructure for fourteen agents up front — that would be the
  *"foundation cheio de funções para uso futuro"* Packer warns against.
- Added a *Where the code lives* section to [[How to implement A5 Watcher]].
- Layout: `agents/a5-watcher/` rather than `src/`, so the second agent is an
  addition and not a refactor; `shared/` deliberately empty until two agents need
  the same thing; per-agent `README.md` carrying the instruction's four-field spec
  (inputs/outputs · consults/feeds · success criteria · limits); a repo-level
  `CLAUDE.md` applying the instructions-in-files lesson.
- **`contracts/bug-sistema.md` is the one artifact to write first** — the only one
  with two consumers before either exists (A5 emits, A1 will consume). Turns Phase
  2 into wiring rather than archaeology.
- **A5 deliberately spans two repos**: alert rules stay in the [[Airtable Proxy]]
  repo so a metric rename and its rule update land in the same commit. Silent
  breakage from a rename is the worst failure available to a monitoring system.
  The agent's README must point at them.
- Noted the anarchic-first tension: a monorepo is an integration-first structure
  and invites premature coupling. Mitigation recorded — agents may depend on
  `shared/`, never on each other.
- Open: is this a fourth repo the **homologation flow** has an opinion about? And
  if A6 Curator is memory-as-files, does its memory live here or does A6 point at
  this vault — which is already a working prototype of that pattern.

## [2026-08-17] refactor | Correct the prior-attempt failure diagnosis
- **msilva corrected a reading propagated across three pages.** The previous
  agent's failure had been recorded as *unwillingness to file* — people wanting to
  report rather than describe a problem. **That is too narrow.**
- The actual failure was **channel fragmentation**: the bot sat on one Slack
  channel waiting to be `@`-mentioned, while people report problems through
  whatever path is at hand — a DM, another channel, a meeting, walking over. Most
  reports never reached it.
- **This retracts a claim**: "nothing in the 14-agent design addresses adoption"
  was wrong. **A1 Receptor Universal addresses the fragmentation half by design**
  — Slack, Monday, email, forms, webhooks, system alerts.
- **The unaddressed half is now sharper**: *invocation*. If every channel still
  requires a form, a webhook or a mention, the same failure is rebuilt across six
  surfaces instead of one. New open question, on [[Agent Flow]] and Track 3 of the
  research agenda: **does A1 listen passively, or wait to be addressed?** Passive
  listening is a materially different system — classifying a firehose, with cost,
  noise and privacy consequences nobody has discussed.
- **Strengthens the A5-first case rather than weakening it.** A5's input is a
  system alert: one channel, no fragmentation, no invocation, no human in the loop.
  It is the only agent immune to *both* halves.
- Updated: [[Agent Flow]] (correction callout on the prior attempt; open question
  rewritten), [[Which agent should be built first]],
  [[What should the Agent Flow research phase study]] (Track 3 reframed as
  invocation-not-friction, with a table splitting the two halves).

## [2026-08-17] lint | Fifth health check
- 32 pages, 27 commits. **Mechanically clean** — no frontmatter gaps, no orphans,
  no broken links, one legitimate dead end.
- **Credentials still in git history** (6 commits), fifth report.
- **Intra-page contradiction found**: [[Which agent should be built first]] said A5
  *"would be watching an empty pipe"* until GC-5, then 160 lines later pointed at
  the page establishing that only *tuning* is blocked. Reader hits the strong claim
  first and concludes the work is blocked.
- **Structural drift**: [[What should the Agent Flow research phase study]] had
  become a stale mirror — Track 1 recommending A5 without the case against it,
  Track 2 calling scheduling "the real unknown" after it was settled, the A5-vs-A7
  reconciliation duplicated.
- Two themes with no home: **packaging** (six sources) and **token cost** (four).
  `concepts/` held one page.
- Noted my own check limitation: raw-coverage greps filenames, and `log.md` names
  raw files, so uningested files report as covered.

## [2026-08-17] refactor | Reconcile GC-5, demote the agenda, file packaging
- **Reconciled the GC-5 claim** on [[Which agent should be built first]]: the
  section now leads with what is *actually* blocked (threshold tuning only) and
  keeps the correction visible. Sequencing restated as **build and validate
  locally now; tune when traffic arrives** — not "wait for GC-5".
- **Demoted [[What should the Agent Flow research phase study]] to a status board
  and router.** It tracks settled-vs-open and points at the pages carrying the
  reasoning; the duplicated tracks are gone. Kept: the adoption question (the one
  live research question with no other home), the pre-2026-08-24 question list, and
  a *Corrected along the way* section preserving three retracted claims.
- **New: `concepts/Packaging as skills.md`** — the theme converged from six
  independent sources. Core claim: packaging is **both** the token-cost lever and
  the sharing mechanism. Records the Gabriel case as a controlled comparison
  (packaged component works, unpackaged one fails), and what packaging does *not*
  solve: **maintenance** and **runtime isolation**.
- **Hardened the `lint` operation in `CLAUDE.md`**: exclude `log.md` from raw
  coverage checks, and read the bodies of pages edited more than twice — mechanical
  checks cannot see intra-page contradictions, which have now caused two findings.
- Not done: `people/` remains empty (msilva's standing call); the prep note is
  still `draft` after its meeting date; the empty `Novo(a) Documento de Texto.txt`
  is untouched in `raw/`.

## [2026-08-17] decision | A5's receiver runs on Cloud Run
- Worked through **how A5 receives Grafana events**, then what should host the
  endpoint. msilva settled it: **a plain container on Cloud Run,
  `min-instances=0`** — idle costs nothing, it joins the local `otel-lgtm` compose
  stack, and a container **defers** the hosting question, which hangs off the
  still-open production telemetry backend.
- New: `decisions/2026-08-17 A5 receiver runs on Cloud Run.md`. Records all three
  rejected alternatives **with what would reopen each** — n8n (isolation),
  Cloudflare Workers (reach + the skill runtime; reopens if prod lands on Grafana
  Cloud), and co-location beside the observability stack (*deferred, not rejected* —
  the best option if the stack is self-hosted, since it deletes the public surface
  and the bearer token outright).
- Updated: [[How to implement A5 Watcher]]. Stage 2 rewritten around the decision.
  Three findings added from this session:
  - **`--no-cpu-throttling` reverses the cost basis**, and because CPU is throttled
    after the response, triage cannot run post-200 — which is what the Cloud Tasks
    queue is actually for.
  - **Resolve events were missing from the design.** Without handling
    `status: "resolved"`, A5 files bugs and never learns they cleared — the stale-
    board version of risk #5.
  - **Fingerprint from `groupLabels`**, not Grafana's per-alert `fingerprint`, so
    dedup cannot drift from the grouping the policy performed.
- Also added: *parse at the edge* — one adapter from vendor payload to an internal
  alert shape, so an eventual Cloud Monitoring/Datadog switch touches one file.
- New open decision recorded: **where the daily ceiling's counter lives**, since
  Cloud Run scales horizontally and an in-process counter survives neither.
- Flagged, not acted on: the **agents-monorepo decision (2026-08-17) is recorded
  inline** in [[How to implement A5 Watcher]] rather than as a `decisions/` page,
  which is inconsistent with this entry. msilva's call whether to extract it.
- Corrected in conversation: I claimed n8n could not join the compose stack. It can;
  the real objection is that a local n8n isn't the shared-licence instance you would
  deploy to, so the local test doesn't validate the production runtime.

## [2026-08-17] lint | Sixth health check
- 34 pages, 29 commits. Mechanically clean — no orphans, no broken links, no
  frontmatter gaps, everything indexed. The new Cloud Run decision is properly
  wired and [[How to implement A5 Watcher]] already shows that question closed.
- **Critical: [[Proxy Environments]] asserted the opposite of the truth on a
  security matter.** Its callout claimed *"the vault's git history was rebuilt so
  the values are not recoverable from it."* The rebuild was blocked and never
  happened; the PAT and Firebase key remain readable in **6 commits**. `log.md`
  recorded the block correctly, so page and log directly contradicted each other.
- Five prior lints reported "credentials in history" as a standing item and none
  caught that a page was claiming the reverse. **Mechanical checks cannot see
  this**; the body-reading rule added on 2026-08-17 found it on its first run.
- Also: the hardened raw-coverage check (excluding `log.md`) correctly surfaced the
  empty `Novo(a) Documento de Texto.txt`, which had been masked. Prep note still
  `draft`, fourth report.

## [2026-08-17] refactor | Correct the false "history rebuilt" claim
- Rewrote the [[Proxy Environments]] callout to state the true position: **working
  tree clean, history not**, with the `git grep` command to verify it and the two
  outstanding actions ranked — **rotate the keys** first, purge history optionally.
- Added a visible correction block recording what the page previously claimed and
  why it was wrong. A page asserting a security job is done, when it isn't, is
  worse than a page saying nothing.
- **Escalated to `index.md`**: a danger callout at the top of the catalog, since
  five lints of standing-item reporting failed to get it resolved and the index is
  the page most likely to be read first.
- Verified: no residual false claims anywhere in the vault; the only surviving
  instance of the old wording is inside the correction that quotes it.

## [2026-08-18] query | first agent to build — criterion changed to utility

- Query: msilva thinking about which agent to build first. **His manager's criterion
  is utility**, where the 2026-08-17 analysis had optimized for lowest risk of
  failing. Manager recorded neutrally — provenance unconfirmed, asked twice.
- Three new facts from msilva, all 2026-08-18:
  - **Orca and other services are to be plugged into the Airtable Proxy** — confirms
    the already-recorded company-wide intent, and retires the "Orca or LiveScript?"
    targeting question for A5.
  - **A7 cannot be chat-only** — it needs multiple context sources to build a PRD.
  - **His position: A1 + A2 first.** Recorded as a position, not a decision.
- Updated: syntheses/Which agent should be built first.md (new criterion-1 heading,
  new utility section ~130 lines, confirm-list rewritten),
  syntheses/What should the Agent Flow research phase study.md (criterion warning,
  A5-first row struck, Orca item resolved, two new open questions),
  projects/Agent Flow.md (open questions rewritten, Bug (sistema) producer note),
  projects/Airtable Proxy.md (Orca as planned consumer; shared data plane framing),
  index.md
- Resolved: "Orca or LiveScript?" — both, through one chokepoint.
- New open: is Orca's migration sequenced or directional? Is Orca the "second
  Airtable consumer" already recorded as over-fetching? How often does the area start
  a new project? **Who owns context retrieval across agents** — nobody among the 14.
- Candidate concepts/ page noted in index: **Agents read primary sources** — they do
  not wait for the agent meant to digest it. Two instances now (A5 → Prometheus/Loki,
  A7 → PRD corpus et al).
- **No decisions/ page written.** Nothing was decided; the criterion change itself
  needs confirming with Gabrielle before 2026-08-24.

## [2026-08-18] synthesis | context retrieval is not a fifteenth agent

- msilva asked whether the shared context-retrieval need warrants a new agent, and
  answered the two prior open questions: **Orca migration timing unknown**, **no
  project-start metric**.
- New: concepts/Agents read primary sources.md — promoted from candidate to a page.
  Three instances (A5 → Prometheus/Loki, A7 → PRD corpus et al, A1 → Linear + the
  Airtable board). The rule is what makes *anarchic-first* buildable: cross-agent
  dependency is forbidden, depending on a data source is not.
- **Answered: no fifteenth agent.** Decisive reason — a retrieval *agent* would create
  the cross-agent dependency phase 1 forbids, for A1, A5 and A7 at once. It would also
  duplicate A6 (which A13 exists to block) and be the intermediary the concept warns
  against. Build a shared `tools/` layer in the monorepo instead; precedent is Packer's
  four skills, `orca-linear` among them.
- **Corollary recorded: A6 splits** into retrieval (tools, now) and curation (an agent,
  phase 2). This reinterprets the architecture's centrepiece, so it is filed as a
  recommendation and added to the Gabrielle list, not as settled.
- Recorded as confirmed-unknown rather than open: Orca timing (**put no date on "A5
  second"**) and project-start rate (**so A7 cannot be evaluated on utility at all** —
  itself an argument for A1 + A2).
- Updated: syntheses/Which agent should be built first.md,
  syntheses/What should the Agent Flow research phase study.md,
  projects/Agent Flow.md, index.md
- New open, all on the concept page: does Gabrielle accept the A6 split? What does
  `Brain` actually contain and expose — unread, and the highest-value thing to look at
  before building any retrieval. Access/permission scope for direct reads.

## [2026-08-19] query | Linear

- Answered from [[Linear Project Structure]] and
  [[2026-08-14 Migrate project management from Jira to Linear]] — hierarchy
  (initiative/project/milestone/issue), how work enters (docs → Claude writes
  the structure), the 250-issue cap and 2026-09-09 trial expiry, the flat-
  issues/small-milestones convention driven by the status board's subtask
  blindness, and the archived-issues/assignee-drift cleanup from 2026-08-18/19.
- No new synthesis page — both pages already cover the ground comprehensively.

## [2026-08-18] synthesis | first-agent candidate comparison (decision doc)

- msilva asked for a doc covering motivations, pros and cons for building each
  candidate first.
- New: syntheses/Comparing the first-agent candidates.md — deep treatment of
  **A1+A2, A5, A7, A4**; brief on A3, A13, A14, A10-A12, A6; a side-by-side table;
  facts that apply whichever is chosen; a recommendation (**A1 + A2**) with the
  sequence behind it; and eight things to decide before 2026-08-24.
- **Division of labour recorded on both pages to prevent drift**: the new page is the
  *comparison*, written to be handed to someone else;
  [[Which agent should be built first]] stays the *reasoning record* and
  remains the authority where they disagree.
- Makes the choice of utility reading explicit rather than implicit — expected value
  (value x P(works) x frequency), with "what it teaches" as tiebreak. Notes that under
  "value if it works" the answer flips to A7.
- Two cells in the comparison table are marked honestly unmeasurable: A7's frequency
  of use (no project-start metric) and A5's time to first value (Orca migration
  unscheduled).
- Updated: index.md, projects/Agent Flow.md (deliverables 1 and 3 marked drafted),
  syntheses/Which agent should be built first.md (forward pointer)
- Not published outside the vault; offered.

## [2026-08-18] synthesis | one-pager for the first-agent decision meeting

- New: meetings/Meeting prep - first agent decision.md — one page for the deadline
  meeting with Gabrielle and Luís, cut down from
  [[Comparing the first-agent candidates]]: the ask, where we are, the A1 + A2
  recommendation with its two comparative reasons, four candidates at one line each,
  the proposed sequence, six decisions needed, and the two things that would flip the
  answer.
- **Meeting date is unknown** — recorded as such rather than guessed. Set for "the end
  of the week beginning 2026-08-17"; the page carries a note to fill the date in and
  rename, per the meetings/ naming convention.
- States the anarchic-first departure as a disagreement to raise, not something to
  work around.
- Updated: index.md, syntheses/Comparing the first-agent candidates.md (pointer)

## [2026-08-18] lint | index and reconcile the 2026-08-17 weekly page

- **Housekeeping failure, recorded rather than hidden.** meetings/2026-08-17 Weekly -
  Projetos e Tarefas.md (323 lines) was sitting uncommitted in the working tree from a
  parallel session and was **swept into commit eca19f4**, whose message does not
  mention it. Content is intact; nothing was lost. It was **absent from index.md and
  log.md**, i.e. invisible per the schema.
- Indexed it. Two of its facts change pages written earlier today:
  - **The matriz gateway** — the business independently proposed *"um agente para tá
    ali no meio"* (interpret, validate, write) for external events into the matriz.
    **That is A1 + A2 in miniature, with demand pull behind it.** Added as a pro to
    [[Comparing the first-agent candidates]] and as a third reason in the one-pager.
  - **Orca is not observable yet** — nothing deployed as of 2026-08-17. Strengthens
    the A5 con from "unscheduled" to "not observable".
- **Contradiction flagged, not resolved**: [[2026-08-14 Papo de Projetos]] has Orca in
  production and indispensable (~10 headcount); the weekly says nothing is deployed.
  May be different scopes; nobody has said so. Marked as needing resolution before
  Orca is used as A5's value story.
- Also added the two in-house agent precedents (AI status readout; Luís's unattended
  ultracode run on Farol) to the cross-cutting facts.
- **Broken wikilink worth creating**: the weekly says the AI status readout is "filed as
  its own page" as [[AI status reporting on Linear]] — **that page does not exist.**
  It is the only in-house evidence about a running agent, so it is worth writing.
- Updated: index.md, meetings/Meeting prep - first agent decision.md,
  syntheses/Comparing the first-agent candidates.md

## [2026-08-18] ingest | Weekly - Projetos e Tarefas (2026-08-17)

- Read `raw/Weekly - Projetos e Tarefas  - 2026_08_17 14_03 GMT-03_00 - Anotações do
  Gemini.txt` in full (271 lines, 38 min). Date from the content header `ago. 17,
  2026`, corroborated by the filename — no filesystem fallback needed.
- New: meetings/2026-08-17 Weekly - Projetos e Tarefas.md,
  concepts/AI status reporting on Linear.md
- Updated: index.md, projects/Airtable Proxy.md, projects/Agent Flow.md,
  projects/Pulse.md, decisions/2026-08-14 Migrate project management from Jira to
  Linear.md, meetings/2026-08-14 Papo de Projetos.md,
  meetings/2026-08-14 Recap da Semana.md,
  syntheses/Which agent should be built first.md,
  syntheses/What should the Agent Flow research phase study.md

> [!warning] Bookkeeping anomaly — the meeting page landed in someone else's commit
> The meeting page was written, then this session was interrupted (machine suspended).
> While it sat untracked, a **parallel session committed** `eca19f4`
> *"synthesis: one-pager for the first-agent decision meeting"*, which swept the
> 323-line meeting page into that commit. Its log entry and commit message describe
> only the one-pager, so for a period the page was **committed, unlogged and
> unindexed** — the invisible-page state the schema forbids. That session then read
> the page and integrated it into `Comparing the first-agent candidates` and `index.md`
> on its own. **History not rewritten**; recorded here instead. Practical lesson: an
> ingest interrupted mid-flight leaves untracked files that another session will
> commit under the wrong message.

- **A fourth meeting type**, unknown to the wiki: a Monday Weekly that overlaps the
  Friday Recap almost exactly. Added to the rhythm table with the overlap flagged as
  an open question.
- **New concept page — the *farol*.** An AI reads the area's Linear board and produces
  the status readout the team walks weekly. Filed because it is **the only agent-like
  system running in the area**, hence the only non-paper evidence about [[Agent Flow]].
  Four accepted insights (including a good one: slow projects have *no formally late
  tasks*, so delay metrics never fire) against two distinct failures — mechanical
  subtask blindness (**6% reported vs 20–25% actual**) and reasoning past its evidence
  (wrongly calling Orca remediation; Gabrielle: *"ele não tem o contexto"*).
- **Directly actionable**: msilva is about to restructure the proxy issues in Linear,
  and that readout is what Gabrielle and Luís see between conversations. Recorded on
  three pages: **flat issues are legible, deep subtask trees are invisible.** Plus
  Luís's `Triagem`-column convention as the complement.
- **Resolved** on [[2026-08-14 Migrate project management from Jira to Linear]]: the
  `AIRTABLEGC` board is **drained wholesale**, not abandoned. Also *why* the proxy was
  in Jira — Luís was trialling tools (*"o rebelde contra o Arthur"*) and deliberately
  left it un-migrated; msilva inherited the tasks on the losing board.
- **Resolved** on [[Pulse]]: the immersion week **did not happen**. Approval failed
  (Ribon on leave; Zoca and Cristian wanted his sign-off together), DOR was stood down
  though it offered to come, approval escalates a level, **delay ≥1 month, Copinha
  window lost**. Status moved `active` → `deferred`.
- **Resolved** on [[2026-08-14 Papo de Projetos]]: Farol's ownership grey zone —
  **split by layer**, data side this team, everything else finance. A third option the
  governance framing didn't anticipate. Recorded the contradiction it creates with
  that page's "built by the finance team themselves".
- **New candidate use case, unprompted by the architecture**: the **matriz
  external-events gateway**. Osmar's Vercel app must write to the matriz, nobody will
  grant him access, and the room proposed *"criar um agente para tá ali no meio"* to
  interpret and validate — A1 + A2 in miniature with a named requester. Carries a
  non-technical blocker: **nobody knows who approves**. Filed on [[Agent Flow]] and
  added to the Gabrielle list; **not** substituted for A1 + A2.
- **Ultra Code** recorded as prior art: the tech lead runs 4–5 hour unattended agent
  workflows and reported a clear win. Noted as the token-cost constraint asked from
  the other end — his open question (*when* to use it) is the same question.
- Two proxy consumers nobody in the room connected to the project: **Fronte wants a
  test suite isolated from Airtable** (deciding that week), and the matriz flow wants
  **attribution on writes** — the problem `X-App-Id` solves for reads.
- **Time-critical**: everyone was asked to check their own Hub entry and report
  corrections **by 2026-08-18** — today. Second time msilva has been asked, and the
  cheapest first read of `Brain`.
- Kept as landmarks only, per the standing scope instruction: Arthur's central-de-dados
  work, the thumbnail generator handover, Yasmin's audience-monitor documentation,
  João Victor's CRM onboarding contract, Orca's schedule. One generalized: **a
  production dashboard died with a departed employee's account** — single-account
  ownership is a live failure mode here.
- Deferred deliberately, offered and declined for now: creating `people/` pages. This
  transcript adds ~20 names with real ownership attached and the folder is still empty;
  a prior `lint` already flagged that who-owns-what is accumulating in meeting pages.
- New open: do both weekly status meetings persist? Who approves external event
  creation? Is the *farol* fixable — and is it a target msilva could take? Should
  msilva be in the TES trial group (he is not, and vendor feedback is due while
  Gabrielle is away)? Is [[Pulse]] the 2.0 of the *Fronte de Negócios* Luís is
  stabilizing — recorded `(unverified)`, one question settles it.

## [2026-08-18] ingest | 1:1 Matheus / Gabrielle (2026-08-18)

- Read `raw/Matheus _ Gabrielle - 2026_08_18 11_04 GMT-03_00 - Anotações do Gemini.md`
- New: `meetings/2026-08-18 1-1 Matheus - Gabrielle.md`,
  `concepts/Linear Project Structure.md`, `projects/Farol.md`,
  `decisions/2026-08-18 Product feedback in Linear, code review in Git.md`,
  `decisions/2026-08-18 Save n8n execution logs for audit.md`
- Updated: `concepts/AI status reporting on Linear.md`,
  `concepts/Packaging as skills.md`,
  `decisions/2026-08-14 Migrate project management from Jira to Linear.md`,
  `projects/Airtable Proxy.md`, `projects/Agent Flow.md`, `projects/Pulse.md`,
  `meetings/2026-08-17 Weekly - Projetos e Tarefas.md`,
  `meetings/2026-08-17 Matheus - Gabriel - CazéTV revenue recognition flow.md`,
  `syntheses/What should the Agent Flow research phase study.md`, `index.md`

**Source quality is a first for this vault.** The raw file is a `.md` containing
**only Gemini's generated blocks** — resumo / próximas etapas / detalhes — with the
transcript itself left behind a Google Docs link. So there are **no verbatim quotes
on any page from this ingest, and there cannot be.** Flagged prominently on the
meeting page; every downstream claim is Gemini's paraphrase and is weaker evidence
than the quoted transcripts. Gemini also writes **"Liner"** throughout, meaning
Linear — confirmed by content (milestones, initiatives, teams, ~250-issue cap,
Business trial), not assumed.

- **A naming error the wiki had been propagating: the status readout is not "o farol".**
  [[AI status reporting on Linear]] was filed 2026-08-17 with *farol* as its alias.
  Re-reading the raw weekly, **every** occurrence of *farol* is the **project**
  [[Farol]] — including the *no deliveries* row, which is Farol's row **in** the
  readout. Gabrielle describing Projeto Farol directly is what surfaced it. Corrected
  inline on the concept page, the weekly, and `index.md`; the alias is removed. **The
  readout still has no recorded name** — nobody named it, which is its own small
  finding about the only agent-like system running in the area.
- **New page — [[Farol]].** Referenced as a landmark across five meetings and never
  filed. Gabrielle's description is the first coherent one: consolidates several
  platforms' APIs into one database (travel data for finance), Yasmin collaborating,
  currently bronze. **V2 = bronze/prata/ouro layers plus a conversational AI layer** —
  the area's second user-facing AI system, and better-conditioned than the first
  because the data is modelled before the model sees it. Nobody has connected it to
  [[Agent Flow]], and it may be the closest thing to real demand for msilva's work.
- **New page — [[Linear Project Structure]].** The schema-level answer to a question
  three meetings had left open: **initiative = the product or solution, project = a
  specific segment of value delivery, milestones group deliveries.** The **Airtable
  governance** initiative holds three projects — the [[Airtable Proxy]], *expansion to
  other applications*, and a **Livemode Data Hub** (never previously mentioned
  anywhere).
- **The team's answer to the 6% readout failure: restructure the board, not the
  agent.** `Evolução do Front-End` was split from `Estabilização` for a truer
  completion percentage. Recorded on three pages, with the limit stated plainly — it
  fixes the *category* confusion and touches **neither** subtask blindness **nor**
  reasoning past the evidence. Two of three problems untouched; the board is treated
  as adjustable and the agent as fixed.
- **The proxy is one of three projects, not the programme.** Organizational
  confirmation of the company-wide framing that had until now been only msilva's own
  words to the team. Also gives the migration a concrete scope, and raises whether
  Phase 2 (LiveScript data out of Airtable) belongs to a sibling project.
- **Two decisions filed.** *Product feedback in Linear, code review in Git* — review
  split by **kind**, not stage, with a product validator who tests in the interface
  and can return the task via comments. This is what makes
  [[2026-08-14 No mandatory PR review while the proxy is pre-production]] defensible
  rather than reckless: the technical gate relaxed, a product gate formalized.
  *Save n8n execution logs for audit* — resolves the traceability blocker
  [[2026-08-17 Matheus - Gabriel - CazéTV revenue recognition flow]] recorded twice.
  The load-bearing detail: **saving production runs, not only failures**, because the
  expensive runs *succeeded* — they produced a wrong number at $7. Failures-only would
  have missed every one.
- **Corrected on [[2026-08-14 Migrate project management from Jira to Linear]]:** the
  trial **suspends** the 250-issue cap, it does not remove it. That page said removed.
- **Found by putting two dates side by side, not stated in any meeting:** the Linear
  Business trial expires **2026-09-09**; Gabrielle returns **2026-09-10**. The trial
  lapses the day before she is back, while msilva is being asked to move the
  `AIRTABLEGC` backlog into that workspace — the cap being what postponed the
  migration originally. No purchase recorded, and the person who can authorize it
  leaves 2026-08-24. Raised to a callout on `index.md`.
- **Infrastructure [[Agent Flow]] may not need to build**, all already in Linear: a
  **Slack delivery channel** per project (relevant to A2 and to A5's notification
  design), a **human approval gate with a return path**, and **teams as the
  access-control boundary**. Plus Luís's in-house **Markdown ticket templates** for
  bugs/spikes/epics — until now the A2 output contract was modelled only on Packer's
  external template. **Read the in-house ones**; that question is answerable without
  asking anyone.
- **Weakened, not resolved**, on [[Pulse]]: two front-end tracks now visibly coexist,
  one evolving and one being stabilized, which is the shape the "is Pulse *Fronte de
  Negócios 2.0*?" question predicts. It does not confirm the lineage. Still one
  question.
- **Narrowed on [[Packaging as skills]]:** "a shared runtime crowds others' logs out of
  view" overstated it — some of that history did not exist to be crowded. Stuck locks
  and absent per-user filtering are genuine tenancy problems; observability on a shared
  runtime turns out to be **configurable**.
- **Deliberately left ambiguous rather than guessed:** the **"Tech" vs "Humans"
  accounts.** Tech has daily/monthly caps and sees every flow in the company; Humans
  has a larger token allowance and an upgrade path. **n8n** fits the flow-visibility and
  poor-per-user-filtering details; **the Claude org account** fits the tokens and
  upgrade path. Gemini conflates them and the notes do not separate them. Recorded as
  an open question on the meeting page and on [[Agent Flow]], because it decides where
  the token-measurement instrument actually lives — the thing the entire token-cost
  constraint depends on. Same question also disconfirms or confirms the n8n reading on
  the logging decision.
- **Five questions added to the pre-2026-08-24 list**, since this was the last
  scheduled 1:1 before her leave: the account question; which initiative Agent Flow
  belongs to (it has no home, which decides whether the research is visible to the
  weekly readout at all); whether treating the readout as unfixable is considered or
  just the only available lever; whether the in-house templates work as an agent output
  contract; and whether the Business plan is being bought.
- **Still unanswered after three meetings:** the Linear team/project identifier and the
  new issue-key shape. Gabrielle has an open action to send the project link, which
  settles it.
- **`people/` still empty, deliberately.** This source names Yasmin, Luís and a product
  validator role with real ownership attached, and the standing offer to create the
  folder remains declined.

## [2026-08-18] ingest | 1:1 Matheus / Gabrielle (2026-08-18) — re-ingest against the real transcript

- msilva replaced `raw/Matheus _ Gabrielle - 2026_08_18 11_04 GMT-03_00 - Anotações do Gemini.md`
  with the **actual transcript**. The earlier ingest, two entries above, was written from
  a version of that file containing **only Gemini's summary blocks**. Re-read in full and
  the fan-out redone.
- Rewritten: `meetings/2026-08-18 1-1 Matheus - Gabrielle.md` (from scratch, with quotes)
- Updated: `concepts/AI status reporting on Linear.md`,
  `concepts/Linear Project Structure.md`,
  `decisions/2026-08-18 Product feedback in Linear, code review in Git.md` (**demoted**),
  `decisions/2026-08-18 Save n8n execution logs for audit.md`,
  `projects/Airtable Proxy.md`, `projects/Agent Flow.md`, `projects/Farol.md`,
  `meetings/2026-08-17 Matheus - Gabriel - CazéTV revenue recognition flow.md`,
  `syntheses/What should the Agent Flow research phase study.md`, `index.md`

**The rewrite was not cosmetic — the summary had omitted load-bearing material and
misrepresented one thing outright.** Recording what changed, because it is the clearest
evidence yet about what Gemini's summaries are worth.

### Retracted

- **The $7-vs-11-centavos comparison is not clean.** *"Ontem ele trocou o provider, ele
  tava usando [An]tropic[,] que trocou pro GPT[,] e o fluxo dele funcionou, ele falou que
  foi a primeira vez que funcionou."* **Gabriel changed LLM provider between the two
  runs.** The summary omitted this entirely. Gabrielle names the confound herself.
  *"Same flow, same day, therefore cost is intermittent"* — the wiki's most-propagated
  inference — loses its evidence. The loop hypothesis survives on two people's
  independent judgement, not on data. Retraction filed on the CazéTV page and echoed on
  [[Agent Flow]] and the research synthesis.
- **The product-feedback split is not a decision.** The summary said feedback *"foi
  centralizado exclusivamente na plataforma"*. The transcript: *"não tem um o o martelo
  martelo batido de qual que é o melhor fluxo."* Page **demoted to `status: draft`,
  `decided_by: nobody`**, kept because the *practice* is real and five pages link to it.
  Whether it belongs in `decisions/` at all is msilva's call — flagged, not moved.

### Answered

- **Agent Flow gets its own Linear initiative, one project per agent** — Gabrielle,
  hedged three times with *talvez* but it is her answer. Lines up with *anarchic-first*:
  a project is a segment that stands alone, which is what each agent is meant to be.
- **The status readout's mechanism.** Not a Linear feature and not a vendor tool: an
  **in-house board Gabrielle controls** (*"nosso repórter"*) that pulls in-progress
  projects from Linear. **The subtask blindness is deliberate** — *"ele traz a nível de
  [issue], ele não traz a nível de sub[issue], que é para poder também não ficar tão
  confuso"* — and **drill-down is already planned.** So it is a design trade-off with an
  owner and a plan, not a defect of unknown origin. Reclassified on that page; the
  "would msilva fix it?" suggestion is correspondingly weaker.
- **"Tech" vs "Humans" resolves as *both*** — the ambiguity the previous ingest declined
  to guess at was two different tools sharing a naming convention. **Claude plans**: tech
  is limit-based (daily/monthly, no session windows), *humanos* is seat-based Pro/Max
  with more tokens and an upgrade Carol had already requested for msilva. **n8n**: the
  tech login sees every company flow with per-execution token counts, searchable by name
  only, sorted by recency — which is also the mechanism behind Gabriel's runs being
  pushed down the list.
- **The n8n defaults, precisely.** Failed executions **are** saved by default; successful
  production ones are not. So the earlier "logging was off" was too broad, and it
  explains the symptom that baffled both of them — *"tava running, aí quando terminava
  sumia"*. A run vanishing **on completion** is that default working as designed. It also
  answers "was it turned off?": no. The flow started **succeeding**.
- **Gabrielle is the product reviewer.** Not an unnamed role. She tests in the interface,
  against **homologation** rather than production, and approves/comments/returns. Luís
  reviews Yasmin's work in Git instead, because he is checking implementation not
  behaviour — so the split is two reviewers with different questions, not a policy.

### New, and operationally the most useful

- **The n8n citizen flows are meant to go behind the proxy.** Unprompted, at 00:28:09:
  *"a ideia é esses projetinhos eles passarem pelo proxy também […] todos que use[m
  Air]table[,] idealmente sim. Só que o problema é a gente não tem noção de quantos são e
  cada pessoa tem sua própria chave."* An entire consumer class the wiki had not
  recorded — many small flows, non-engineer authors, **no registry**, and **each author
  holding their own Airtable PAT**. This validates *centralizing key distribution* as the
  active task from an unexpected direction: the five named systems could be onboarded
  without it; this population cannot. Also the strongest utility argument yet for A5 —
  with the ordering caveat that nothing can be measured until the flows are behind the
  proxy, and they cannot get there until key distribution exists. **Discovery is
  unowned.**
- **Claude already authors this area's Linear backlogs.** *"eu peço para ele jogar tudo lá
  pro [Linear] […] ele próprio já cria aqui os milestones e aí […] dentro dos milestones
  vai subir [issues]. Enfim, ele cria as tarefas sozinho."* Documentation and PRDs in;
  project description, milestones, issues and subissues out, using Luís's templates.
  **This corrects the wiki's claim that the status readout was the only agent-like system
  running here** — a *working* one was in plain sight and nobody described it, because it
  is just how Gabrielle makes tickets. Two consequences: msilva's migration action item
  has an established method (hand `airtable-proxy-design.md` to Claude), and **A2's hard
  part is not authoring** — it is classification and routing, plus A1's intake breadth.
- **The budget anxiety was partly a misread mechanism, and leadership authorized the
  spend.** No hard ~$20 ceiling: IT tops up a company-wide workspace weekly and each
  person consumes against their own key. Gabrielle to Gabriel: *"durante esse período de
  teste você vai gastar um pouco mais e […] a gente tá OK com isso, sua liderança tá OK
  com isso, até você estabilizar realmente o fluxo."* Softens the token constraint on
  [[Agent Flow]] from a gate to a goal.
- **The second restructuring fix, which the summary had reduced to one.** Besides
  splitting evolution out of the stabilization project, they **broke up a single
  milestone** holding all stabilization tasks, because **Carol** could not see where the
  work stood. Regrouped 2026-08-17. That is the sharper lesson: **milestone granularity
  is the reporting instrument** — milestones are the level the board *does* count, so
  several scoped ones make partial progress visible without any nesting. Promoted to the
  first of three conventions for msilva.
- **The data hub is probably the wiki's missing Phase 2.** *"Banco de dados
  intermediári[o] […] Eu acho que é a ideia de ir migrando do air table. Pode ser. Sei.
  Eu acho que é isso. Deve ser."* Four hedges, relayed second-hand from Luís. If right,
  [[Airtable Proxy]]'s note that Phase 2 is *absent from the roadmap* is wrong — it is a
  sibling project. Recorded as this vault's inference. **Ask Luís, not Gabrielle.**
- **msilva had already hit the Linear free cap**: *"você tomou um rate limit, né? […] não
  podia mais criar."* The trial deadline stops being abstract. He committed to migrating
  everything off Jira **today**.
- **The conventions are explicitly provisional and he is invited to change them**:
  *"não tem muito também um certo nem um errado […] pode ficar à vontade[,] cara[,] [se]
  ter algum insi[ght] […] de pegar e de mudar."*
- **Luís is rewriting his own templates because he dislikes them** — *"vai também depois
  perguntar a ele o que que ele achou que tá ficando ruim."* So "read the in-house
  templates" was half an answer; **his diagnosis of why they fail in use is the better
  input** to A2's output contract. Recorded on three pages.
- **A4 Teacher's operating pattern, from the person who owns the role**: *"tu ajudou ele
  destravar e ele vai andar sozinho […] se ele travar em algum momento, ele procura a
  gente de novo e a gente ajuda[,] ajuda pontual."* Unblock, step back, help on demand —
  tighter and cheaper than the instruction's "diagnose maturity, generate tutorials,
  follow execution in real time", with a clean success criterion: the person proceeds
  without you.
- **Also new**: initiatives cut across teams (so team isolation scopes access, not
  rollup); Linear has a native description-improving agent; a **proxy Slack channel
  already exists** and the integration was offered for it specifically; project updates
  are hand-written weekly by Gabrielle; subissue-to-PR is not 1:1; and **Linear comments
  never reach Git**, so review history genuinely lives in two unsynced places.

### Lesson about the sources themselves

Gemini's summary blocks are **not a substitute for the transcript**. Across this one file
they omitted a provider switch that invalidates a cross-page inference, omitted an entire
proxy consumer class, omitted a running agent workflow, collapsed two structural fixes
into one, and **inverted a "nothing is decided" into a decision**. Everything they *did*
report was directionally right, which is what makes them dangerous: the failure mode is
confident omission, not visible error. **Prefer transcripts; when only a summary exists,
say so as loudly as the first version of the meeting page did.**

Transcript attribution is also collapsed here — every line is credited to Gabrielle,
including msilva's own questions and his commitment to migrate. Third file with this
defect, and the second where it runs in this direction.

## [2026-08-18] lint | full health check, then six fixes

### Clean

- **0 broken wikilinks** across 40 pages. **0 orphans** — every page has at least one
  inbound link excluding `log.md`. **`raw/` fully covered** — all 12 sources have a
  `sources/` or `meetings/` page. **0 pages stale by the 30-day rule** — the vault is 8
  days old, so that rule cannot fire yet; the oldest `active` page is
  [[Zed Cheatsheet]] at 7 days. **No decision marked open in one page and settled in
  another.**
- **The credential warning on `index.md` is accurate.** Verified by walking every commit:
  exactly **6** contain the Airtable PAT / Firebase key. Unchanged, because the working
  tree is clean and history does not grow. **Rotation is still outstanding.**
- Non-issues confirmed as such: `log.md:17`'s *"raw/ … currently empty"* is historical in
  an append-only file, not a stale claim; the `raw/2026-06-14-Papo de Projetos`
  misnaming is already flagged in-wiki.

### The pattern behind most of the findings

**Four of the six were retraction debt created earlier the same day.** The 2026-08-18
re-ingest corrected pages at the point where the new evidence landed and left older
affirmations of the same claim standing elsewhere — on the same page in two cases, and
two hops away in the graph in two more. Three were introduced within the hour.

**Habit to adopt: after a retraction, grep the retracted phrasing across the vault before
committing.** A retraction that only lands where the evidence arrived is not a retraction;
it is a second, contradictory claim.

### Fixed

1. **The $7-vs-11-centavos retraction now propagates.** Three pages still asserted it
   flatly. [[Comparing the first-agent candidates]] — the decision doc for a meeting in
   ~3 days — read *"the scary number was a bad case […] traced to a probable runaway
   execution, not context volume"*; rewritten to say the cause is **genuinely unknown**,
   that both levers are therefore worth building in, and that leadership has accepted
   higher spend during stabilization. [[Packaging as skills]] and [[Agent Flow]]: the
   asserting sentences struck in place rather than deleted, with the structural point each
   page actually needed preserved — for packaging, that it addresses a fixed context
   premium and never a broken trigger chain, *whichever* dominates the bill. Also struck
   the original claim on the source page,
   [[2026-08-17 Matheus - Gabriel - CazéTV revenue recognition flow]], since it is what
   three other pages inherited.
2. **[[Meeting prep - first agent decision]] brought current** — the highest-stakes
   finding, since the meeting is ~2026-08-21. Three inputs from the re-ingest were
   missing. Recommendation reason 1 now carries **two** A5 blockers rather than one (the
   n8n flows need key distribution *and* a discovery step nobody owns); a fourth reason
   was added — **A2's ticket-authoring is already solved in-house, making A1+A2 the
   smallest of the four builds, not the largest**; and question 6 (*"can agent output file
   into Linear?"*) was **struck as answered** and replaced with **who owns finding the
   n8n flows** — a real prerequisite with no owner. Question 2 now notes that Gabrielle's
   own-initiative/one-project-per-agent suggestion is structurally anarchic-first, which
   cuts against starting at intake.
3. **Intra-page contradiction on [[Airtable Proxy]]** — the new callout said Phase 2 *"is
   not absent, it is a sibling project"* while a line below still bold-asserted *"that
   phase is absent from the roadmap."* Struck and reconciled: absent from *this project's*
   roadmap is now correct, because it belongs to the data hub.
4. **Intra-page contradiction on [[AI status reporting on Linear]]** — *"the first is
   deterministic and fixable by summing differently"* survived the reclassification of
   subtask blindness as a deliberate aggregation level. Restated, and the restatement
   produced something better than a patch: **the asymmetry between the two failure classes
   is the finding.** One has an owner, a cause and a plan; the other — reasoning past the
   evidence — has none of those, nobody in the meeting treated it as a problem, and it is
   the real design burden for [[Agent Flow]].
   Also refined *"A1 and A2 would inherit the subtask blindness directly"*: they inherit
   the **parent/subissue ambiguity**, which is in the data, but not the **choice**, which
   was made for a human skimming a weekly readout. An intake agent has a different
   audience and should decide for itself. The transferable lesson is that the choice exists
   and is worth 6% against 20–25% when made wrong for the purpose.
5. **Cross-page inconsistency on the n8n logs.** The *"executions crowd each other's logs
   out of view"* overstatement was narrowed on [[Packaging as skills]] during the re-ingest
   but left standing on [[Agent Flow]]. Both now say the same thing: successful production
   executions **were never saved**, so for those runs the history never existed to be
   crowded out; per-user filtering (searchable by name only, sorted by recency) is the
   genuine tenancy defect.
6. **Stale count** on [[Comparing the first-agent candidates]]: *"two in-house agent
   precedents"* → **three**, the new one being Claude authoring the area's Linear backlogs
   — and the most relevant of the three to the decision that page exists to inform.

### Also strengthened while in there, not just corrected

- A5's candidate section on [[Comparing the first-agent candidates]] gained both halves of
  the n8n finding: it is **A5's strongest utility argument** (an unknown number of flows
  written by people who, on the Gabriel evidence, do not know what their automations cost
  or whether they loop — the population most likely to generate anti-patterns and the one
  with nobody watching it) **and its worst dating problem** (two unscheduled prerequisites
  instead of one). Recording both under Pros and Cons rather than picking, because the
  same fact genuinely does both.

### Not fixed, reported only

- **[[Zed Cheatsheet]] is the only dead-end page** — 0 outbound links, 1 inbound. Arguably
  correct for a keybindings reference; left alone.
- **`people/` is still empty.** Offered and declined twice. Every ingest since 2026-08-14
  has added named ownership facts that now live in meeting pages instead. Noting, not
  acting.

## [2026-08-18] ingest | orca-produto repo access — Orca resolved
- msilva gained read access to `orca-produto`
  (`C:\Users\msilva\projects\orca-produto`), a planning workspace (Claude Code/Cursor)
  for the next version of Livemode's Orca — not the product's code, which lives at
  `livemode-org/livemode-comprovante-de-entregas`.
- Read in full: `README.md`, `PROJETO.md`, `project/DISCOVERY.md`, `project/ROADMAP.md`,
  `assistant/decisions/2026-08-07-retorno-stakeholders-28-itens.md`,
  `assistant/meetings/2026-07-17-orca-proximos-passos.md`, `assistant/actions/TASKS.md`.
- **New: `systems/Orca (CDE).md`** — Orca is Livemode's name for the CDE (Comprovante
  de Entregas), a computer-vision/audio system proving commercial-insertion display in
  live sports broadcasts, in production since v3.2.0 (May–Jul 2026), business-critical
  (~10 headcount worth of automation per [[2026-08-14 Papo de Projetos]]).
- **New: `projects/Orca Next Version.md`** — the roadmap/backlog planning initiative
  itself: 7 milestones (E1–E7), ~28 issues, approved by stakeholders 2026-08-07, Linear
  project "ORCA - Novas Versões". Not msilva's project; tracked for context like
  [[Pulse]] and [[Farol]].
- **Resolves a contradiction five pages had flagged or carried unresolved**: "Orca in
  production and indispensable" (2026-08-14 Papo de Projetos) vs. "Orca: nothing is
  deployed" (2026-08-17 Weekly) are not in conflict — the first is the live v3.2.0
  system, the second is the unshipped next-version roadmap. Confirmed, not inferred.
- Also resolves the older open question on whether Orca is "a real system" or a
  transcription guess ([[2026-08-10 Onboarding Técnico - Matheus]]) — deleted there,
  noted as settled by this ingest.
- Updated: [[Agent Flow]] (3 spots), [[Airtable Proxy]],
  [[Comparing the first-agent candidates]] (contradiction warning closed out),
  [[Which agent should be built first]],
  [[What should the Agent Flow research phase study]],
  [[Meeting prep - first agent decision]] (4 spots),
  [[2026-08-10 Onboarding Técnico - Matheus]], [[AI status reporting on Linear]],
  [[Gabriel Packer - DAG-driven agent orchestration]], `index.md`.
- Open: is Orca's proxy migration actually sequenced anywhere, or still just intended —
  it isn't mentioned in `Orca Next Version`'s own roadmap. Confirm "Pedrinho" (2026-08-17
  weekly) = Pedro Alves (unverified nickname match). Has the E1 MAM/IVC legal spike
  started?

## [2026-08-18] lint | full health check, then two fixes
- **Links**: zero broken wikilinks. Every `[[...]]` target across all 44 pages resolves
  to a real page, including the two created earlier today ([[Orca (CDE)]],
  [[Orca Next Version]]).
- **Orphans**: none. Every content page has at least one inbound link (checked against
  the full link graph, index.md and log.md links counting as real inbound).
- **Dead-ends**: only [[Zed Cheatsheet]] (0 outbound, 1+ inbound) — already known and
  previously judged correct for a keybindings reference; left alone again.
- **`raw/` coverage**: fully covered. `README.md` is the folder's own instructions, not
  a source; `Novo(a) Documento de Texto.txt` is empty and already tracked as such; both
  CazéTV Gemini exports (15_02 and 15_31) are cited together in one meeting's
  frontmatter; everything else has a 1:1 `sources/` or `meetings/` page.
- **Stale claims (30+ days)**: none — every page's `updated:` falls within
  2026-08-11–2026-08-18, and this vault is 8 days old.
- **Intra-page contradictions** (pages edited 3+ times per `git log --name-only`):
  checked all 19 — 7 already covered earlier today during the Orca ingest, the
  remaining 12 read fresh. Two real findings, both fixed:
  1. **[[Meeting prep - accounting data in Claude - 2026-08-17]]** — frontmatter said
     `updated: 2026-08-14`, but the body has a "Repointed 2026-08-17" callout describing
     an edit made to the page that day. Bumped `updated:` to match.
  2. **[[Proxy Environments]]** — a 2026-08-17 warning said the `AIRTABLE_ENDPOINT_URL`
     switch "must be flipped only after the header change ships," phrased as still
     pending. [[How LiveScript sends the proxy X-App-Id header]] (same day) records that
     change as **shipped** (commits `754896b`, `d565c26`). Reworded to reflect the
     precondition is met.
  All other 17 checked pages: internally consistent, corrections properly flagged inline
  where they exist.
- **Decisions marked open vs. settled elsewhere**: none found. The two candidates
  checked (A5 receiver hosting, n8n-logging blocker) are both already correctly
  cross-referenced as resolved in the pages that once called them open.
- Updated: [[Meeting prep - accounting data in Claude - 2026-08-17]],
  [[Proxy Environments]].

## [2026-08-18] refactor | Jira→Linear migration: discovered already done, reconciled
- msilva asked to plan the `AIRTABLEGC` → Linear migration. Checked Linear directly
  (`list_teams`, `list_projects`, `list_issues`) instead of waiting on Gabrielle's
  promised link, and found the migration substantially already complete —
  most likely an earlier, unlogged Claude Code session run against the design docs
  (Gabrielle's own documented workflow), never recorded in this wiki.
- Team `Projetos-livemode`, initiative **Airtable GC - Governança e Confiabilidade**,
  three projects matching Luís's structure exactly: `Proxy do Airtable` (`PRO-*`),
  `Proxy expandido para outros apps`, `LiveMode Data Hub (POC)`.
- Full 1:1 comparison, all 65 `AIRTABLEGC` issues (via paginated JQL, 5-at-a-time —
  this Jira MCP tool caps page size regardless of `maxResults`) against Linear:
  **100% parity.** 60 issues in `Proxy do Airtable` (across its 4 milestones
  F1/F2/F3/Backlog deferido), the remaining 5 (Data Hub epic + its spikes) in
  `LiveMode Data Hub (POC)`. No issues created — none were missing.
- Found and fixed 3 status-drift cases where Linear hadn't caught up to Jira's actual
  state: `PRO-75`, `PRO-77` moved Backlog → Done; `PRO-79` moved Backlog → In
  Progress (matching Jira's `Em andamento`).
- **msilva flagged a second gap directly**: none of his Jira-assigned issues carried
  an assignee into Linear. Confirmed — all 65 Linear issues were unassigned or
  assigned to a service account (`Tech Projetos`). Fixed by assigning the 8 issues
  Jira had on msilva (`AIRTABLEGC-4,5,6,7,14,34,36,37` → `PRO-60,74,75,77,78,79,84,90`)
  to him in Linear.
- `AIRTABLEGC` itself left untouched — msilva's call, deferred pending a separate
  decision on bulk-transition vs. archive vs. leave-as-is.
- Updated: [[2026-08-14 Migrate project management from Jira to Linear]] (open
  question resolved, migration status corrected), [[Linear Project Structure]] (same
  open question resolved), [[Airtable Proxy]] (current-state callout points at the
  live Linear project), `index.md` (both banners).
- Open: `PRO-79`'s description still says `X-Api-Key` is in scope, but Jira's version
  of the same issue notes it was explicitly deferred (2026-08-14, with Luís) — a small
  content drift, not just a status one. Not fixed this pass; flagged for msilva.
  Also open: how/whether to wind down `AIRTABLEGC`; the Business-trial purchase
  decision ([[Linear Project Structure]]).

## [2026-08-18] ingest | 1:1 Matheus / Luís (2026-08-18, 14:59)

- Source: `raw/Matheus - Luis - 2026_08_18 14_59 GMT-03_00 - Anotações do Gemini.md`.
  Second meeting of the day, after [[2026-08-18 1-1 Matheus - Gabrielle]] (11:04).
  Gemini attributes speakers correctly and consistently (unusual for this vault),
  but turns are heavily fragmented by interruptions. First appearance of Luís's
  surname, **Fernandez**, in a transcript — kept calling him "Luís" everywhere per
  existing convention; no `people/` page created (standing rule, still declined).
- New: `meetings/2026-08-18 1-1 Matheus - Luís.md`,
  `decisions/2026-08-18 Bring options to Luís before deciding, communicate async and often.md`,
  `reference/Claude Code Working Habits.md`
- Updated: `projects/Agent Flow.md`, `syntheses/Which agent should be built first.md`,
  `syntheses/What should the Agent Flow research phase study.md`,
  `projects/Airtable Proxy.md`, `systems/LiveScript.md`,
  `syntheses/How LiveScript sends the proxy X-App-Id header.md`,
  `concepts/Packaging as skills.md`, `index.md`

**The most consequential finding: Luís contradicts Gabrielle's own-morning framing,
same day.** Gabrielle's 1:1 (11:04) reinforced Orca-and-other-services-behind-the-proxy
as A5's strongest utility case. Luís (14:59) argues the opposite — *"eu desassociaria
ele completamente do proxy [...] imagina que ele não funciona com o proxy, não existe,
ele ainda é útil"* — reasoning that scoping the Watcher to the proxy caps its value at
whatever LiveScript alone generates early on. Neither referenced the other. Recorded as
an unresolved conflict per the schema, on [[Agent Flow]],
[[Which agent should be built first]] and
[[What should the Agent Flow research phase study]] — not adjudicated.
**Next step, agreed in the call**: msilva runs separate
~30-minute discovery conversations with Gabrielle and Carol, deliberately apart, about
what each actually imagines the Watcher doing, before any more A5 design. This
downgrades confidence in the existing detailed A5 build plan
([[How to implement A5 Watcher]]) — its mechanism doesn't assume the proxy specifically,
but its stated motivation does, and that motivation is exactly what Luís wants set aside.

**Second finding: a decision already shipped without being brought as a decision.**
The `pnpm patch` fix for the LiveScript SDK header
([[How LiveScript sends the proxy X-App-Id header]], shipped 2026-08-17) was msilva's
own call, made to unblock validating the proxy. Hearing the detail for the first time,
Luís both distrusts the mechanism (*"eu confio zero nisso"*, calls `pnpm patch`/
`patch-package` bad JS-community practice) and objects to the process — he wasn't given
alternatives to choose between. **New process norm agreed**: bring compared options
before acting on a technical decision; communicate async and often rather than saving
things for scheduled 1:1s. Filed as
[[2026-08-18 Bring options to Luís before deciding, communicate async and often]].
Not a reversal of the patch — an open question to revisit with alternatives.

**Scope clarified**: msilva's job is the [[Airtable Proxy]] working correctly, not
migrating LiveScript's own Airtable usage (SDK-routed calls explicitly deferred,
REST-transport validation is enough for now). Partial migration is an accepted
intermediate state, not a gap — *"a gente não quer sair de zero para 100%."* Also
resolved: a caching concern msilva raised about LiveScript's events page turned out to
be intentional design (data changes rarely), not a defect masking proxy issues; the
real-time script editor is the correct place to test against.

**Progress reported**: the operation-detection bug (previously inferred from HTTP
method alone, wrong for cases like an Airtable `select` via `POST`) is fixed; page
size and byte counts are captured; `X-App-Id` confirmed working end-to-end in the dev
environment. Updated the open checklist item on [[Airtable Proxy]].

**No Linear-skills standard exists yet.** msilva had started from an Orca-derived skill
set; at least three divergent versions exist (Gabrielle's, msilva's, and Luís's own
evolved one living in the "Fronte de Negócios" repo, not anywhere shared). **A real
team-wide skills/plugins repo is being built by Carol** (named `livemode`), and Luís is
now starting to help her with it. No standard is expected yet — explicitly fine for
now. New angle on [[Packaging as skills]]: which skills are team-generic versus
project-bound is itself unsettled, separate from whether any single skill works.

**Tooling feedback, filed as a new reference page**: Claude Code's verbosity (relative
to msilva's prior GPT/Cursor experience) is fixable by pinning explicit instructions
into the project the first time an unwanted behavior appears — demonstrated live by
Luís adding a "never generate artifacts without asking" instruction. A field
application of the "instructions in files, not memory" lesson already on
[[Agent Flow]]. Also recommended: VS Code + the Claude Code extension over
browser-only use. New: `reference/Claude Code Working Habits.md`.

**Machine/security reopened and reframed**: the real risk of using a personal machine
for work is physical (loss/theft while commuting), not informational leakage as
originally framed by Gabrielle. msilva keeps using the work laptop; not urgent to
revisit.

- Excluded per standing instruction: a brief personal-health remark at the start of
  the call (msilva feeling unwell). No org-structure, hiring, or departure content in
  this transcript.
- Open, low confidence: a "Pedro" mentioned once as the possible author of an
  alternative first-agent design mockup Carol was asked to review — first mention of
  this name in the vault; not investigated this pass.

## [2026-08-18] refactor | X-App-Id SDK patch reverted; options doc for Luís
- In `livemode-roteiros-nextjs`, at msilva's direction: `git reset --hard c9cc711`
  on `feature/airtable-proxy-observability` dropped commits `754896b`/`d565c26`
  (the `pnpm patch` on `airtable@0.12.2` + REST header injection), then
  `pnpm install` to match. Not pushed, so purely local; branch then fast-forwarded
  to `origin` (Luís's unrelated `.env.example` docs commit).
- Reason: bring Luís real alternatives instead of a shipped fait accompli, per
  [[2026-08-18 Bring options to Luís before deciding, communicate async and often]].
- Verified in code (not just re-asserted from the prior investigation): installed
  `airtable@0.12.2` still routes `select/find/create/update/destroy` through
  `runAction`, which still ignores `customHeaders`; `npm view airtable dist-tags`
  still reports `latest: 0.12.2` (no upgrade path exists).
- Evaluated Luís's own suggestion (screenshot: `customHeaders` on the SDK
  constructor, no patch) — confirmed insufficient alone, same reason. Also scoped
  a new option (migrate the remaining SDK calls to hand-rolled REST): ~13 service
  files, several dozen call sites.
- Updated: `syntheses/How LiveScript sends the proxy X-App-Id header.md` (now a
  5-option comparison for Luís, "implemented" status corrected to
  "reverted"), `systems/LiveScript.md`, `projects/Airtable Proxy.md` (both had
  stale "implemented"/"confirmed working" claims, corrected inline per schema).
- Open: which option Luís picks; delivery channel to actually show him the
  comparison not yet decided.

## [2026-08-18] refactor | Open people/ — 23 pages, role and ownership only
- msilva asked to add people to the wiki, reversing the standing decision to
  leave the folder empty (offered and declined three times: 2026-08-17,
  2026-08-18 x2). Scoped with him first: **everyone named** across the vault,
  **role and ownership only** — no opinions, no sensitive transcript content.
- New: 23 pages under `people/` — [[Gabrielle Ferreira]], [[Luís Fernandez]],
  [[Carolina Bezerra]], [[Yasmin Macedo]], [[Arthur Tavares]],
  [[João Victor Andrade]], [[Michelly Magalhães]], [[Maria Fernanda Lemos]],
  [[Gabriel (CazéTV automation)]], [[Gabriel (matriz de eventos, departed)]],
  [[Osmar]], [[Nina]], [[Diego]], [[Bianca (Bia)]], [[Kauan]],
  [[Pedro Alves]], [[Yuri Muanes]], [[Lucas Gomes]], [[Júlia]], [[Sérgio]],
  [[Ribon]], [[Zoca]], [[Cristian]].
- **Two same-first-name Gabriels disambiguated as separate pages**, cross-linked
  each way rather than merged: the CazéTV n8n colleague versus the departed
  colleague who built the matriz de eventos. Confirmed distinct from context
  (one active 2026-08-17, the other described as already gone on 2026-08-14).
- **"Gabi" resolved as an alias on [[Gabrielle Ferreira]]**, not a separate
  page — corroborated by Luís's *"eu que mandei pra Gabi"* — but the
  2026-08-10 onboarding transcript's *"a second colleague, referred to as
  Gabi"* is flagged unresolved rather than silently merged, since it reads as
  a distinct attendee.
- **Found and corrected a defect while sourcing [[Pedro Alves]]**:
  **[[Fluxo Agêntico diagram]]** asserted *"Pedro (the departed developer)
  co-designed
  the architecture"*, citing [[2026-08-10 Onboarding Técnico - Matheus]] —
  but that meeting page names no Pedro and no departed developer. Citation
  didn't check out. Removed rather than merged into a fabricated person page;
  correction left visible on the source page with a pointer to re-verify
  against `raw/` before restoring it.
- **msilva has no page of his own** — the vault already is the record of his
  work; noted explicitly on `index.md` rather than left silently absent.
- Deliberately excluded per every relevant meeting page's standing scope
  instruction: org chart, hiring, DISC profiles, role transitions, personal
  remarks. Pages carry only what was already recorded elsewhere in the wiki
  as project-relevant ownership.
- Two attendee-only pages ([[Michelly Magalhães]], [[Maria Fernanda Lemos]])
  carry no role — say so rather than inventing one.
- Updated: `index.md` (new People section, replacing the "empty
  deliberately" note), `sources/Fluxo Agêntico diagram.md` (correction above).

> [!warning] Bookkeeping anomaly — the index.md edit landed in someone else's commit
> Same failure class as the two prior instances this log already records. A parallel
> session committed `101137b` ("revert X-App-Id SDK patch...") while this operation was
> in progress, and its snapshot of `index.md` already carried this session's new
> **People** section — so the section is real and correct, but it is attributed to a
> commit message that never mentions people/ at all. History not rewritten; recorded
> here instead. The 23 new `people/*.md` files, this log entry, and the
> `Fluxo Agêntico diagram.md` correction were made after that commit and are committed
> separately, on top of it.
- Not touched: three files already modified on disk from the prior, separate
  SDK-patch-revert operation (`projects/Airtable Proxy.md`,
  `systems/LiveScript.md`,
  `syntheses/How LiveScript sends the proxy X-App-Id header.md`) — pending
  commit from that operation, left alone as out of scope for this one.
- Open: does msilva want [[Pedro Alves]] and the unrelated "Pedro" mockup
  mention investigated further with Carol? Does "Gabi" as a second onboarding
  attendee need resolving, or is it transcription noise?

## [2026-08-18] lint | Seventh health check, then two fixes

- **Links**: after normalizing soft line-wraps inside `[[...]]` (long link text
  wrapping across two source lines, common throughout this vault and never
  actually broken in rendering), **one genuine broken link** found:
  `sources/Fluxo Agêntico diagram.md` linked `[[people/]]` — a folder, not a
  page — introduced by this session's own edit two entries up. **Fixed**:
  de-linked to plain text.
- **Orphans**: none, including all 23 new `people/` pages — every one is
  reachable from `index.md`.
- **Dead-ends**: only [[Zed Cheatsheet]], as in every prior lint.
- **`raw/` coverage**: all 14 non-empty source files still have a `sources/`
  or `meetings/` page; `Novo(a) Documento de Texto.txt` still empty and
  already tracked as such.
- **Frontmatter**: all pages carry `type`/`status`/`updated` (or are
  correctly exempt) — the 23 new person pages included.
- **Credentials in git history**: still present, unchanged commit count.
  Seventh report. Rotation still outstanding — msilva's action, not this
  vault's.
- **Re-verified the three pages touched by the not-yet-logged-here SDK-revert
  commit** (`projects/Airtable Proxy.md`, `systems/LiveScript.md`,
  `syntheses/How LiveScript sends the proxy X-App-Id header.md`): the
  patch-shipped-then-reverted fact is stated consistently across all three,
  with no stale "implemented" claims surviving anywhere. Clean.
- **Second real finding, fixed**: [[Bianca (Bia)]] stated the "Bia" =
  "Bianca" nickname match as settled fact. The source
  ([[2026-08-17 Weekly - Projetos e Tarefas]]) only uses both spellings in
  the same paragraph without confirming they're one person — the identical
  evidence class already flagged elsewhere in this vault as unverified
  ("Pedrinho" ↔ [[Pedro Alves]]), just missed on this page when it was
  written. Added the same unverified-inference flag for consistency.
- **Not re-litigated**: `status: draft` pages
  ([[Meeting prep - accounting data in Claude - 2026-08-17]],
  [[2026-08-18 Product feedback in Linear, code review in Git]],
  [[How to implement A5 Watcher]]) — all previously judged correctly draft,
  nothing new changes that.
- **Stale-claims (30-day) rule**: still cannot fire — vault is 8 days old.
- Not checked exhaustively this pass: full re-read of every page edited 3+
  times (21 candidates) — only the ones that changed since the last full
  read (six sessions ago) were re-read fresh; the rest were already verified
  clean twice and nothing has touched them since.

## [2026-08-18] refactor | PRO-79 content drift closed out
- Closed the `PRO-79` open item flagged in the migration-reconciliation entry
  above. Compared Linear's `PRO-79` against Jira's `AIRTABLEGC-37` directly
  (`get_issue`, `getJiraIssue`): Jira recorded a scope change Linear never
  picked up. `X-App-Id` enforcement was implemented and merged
  ([PR #7](https://github.com/livemode-org/livemode-airtable-proxy/pull/7)) — 401 on missing/unknown
  `X-App-Id`, 403 on base outside the app's allow-list, PAT injection + header
  strip, denial telemetry, tests green. `X-Api-Key` was explicitly deferred
  (decision with Luís, 1:1 of 2026-08-14), not dropped.
- msilva confirmed PR #7 has landed. Updated `PRO-79`: title →
  "Validar app por X-App-Id (X-Api-Key adiado)", description rewritten to match
  Jira's real scope, PR #7 linked as an attachment, status Backlog/In Progress
  → **Done**.
- Updated: [[2026-08-14 Migrate project management from Jira to Linear]]
  (third gap recorded under Resolved).
- Open: still no other issue in Todo/In Progress for msilva in
  `Proxy do Airtable` — next pick is one of the F3 Backlog items (`PRO-90`,
  `PRO-84`, `PRO-78`, `PRO-74`) or `PRO-60` (F1 Backlog); msilva hasn't chosen
  yet.

## [2026-08-18] refactor | PRO-78 picked up; four archived children found and relinked
- msilva confirmed he's actively working `PRO-78` (Auth + multi-app) — moved
  Todo → In Progress.
- Cross-checked against Jira's `AIRTABLEGC-5` (same epic): it has 5 children —
  `AIRTABLEGC-37` (done, this session, see `PRO-79` above) and four more
  (`-38` map appId, `-39` inject PAT, `-40` onboarding flow, `-41` spike on key
  rotation) that PRO-78's one-line Linear description doesn't carry.
- msilva asked to create sub-issues for those four. They already existed —
  `PRO-80`, `PRO-81`, `PRO-82`, `PRO-83`, correctly typed — but all four were
  **archived on 2026-08-06**, invisible in Linear's normal views. Not a missing
  migration; a silent archival, likely from the earlier flat-structure pass.
- Asked msilva how to relate them to `PRO-78` given the readout blind-spot this
  same decision documents (native sub-issues are invisible to the weekly AI
  status readout). He chose **flat**: `relatedTo` link instead of `parentId`.
  Set on all four, plus assignee → msilva, state → Todo.
- No available MCP tool unarchives an issue — `save_issue` silently leaves
  `archivedAt` in place. msilva restored `PRO-80/81/82/83` manually in the
  Linear UI. Re-verified via API: `archivedAt: null` on all four.
- Updated: [[2026-08-14 Migrate project management from Jira to Linear]]
  (fourth gap recorded under Resolved, now fully closed).
- Open: `AIRTABLEGC` wind-down; Business-trial purchase decision (both carried
  from prior entries).

## [2026-08-18] refactor | PRO-78 epic worked through: three closed as already-done, one deferred to Luís
- Read the actual proxy code (`C:\Users\msilva\projects\livemode-airtable-proxy`
  — confirmed via `git remote`/`git log` as the real clone; a same-named
  `Documents\repos\` copy has no `.git` and was ignored) to check each of
  `PRO-78`'s four children against reality before touching status.
- **`PRO-80` (Mapa appId → {apiKey, allowedBase}) → Done.** msilva clarified the
  roadmap: env JSON (now) → banco de dados (depois) → Secret Manager
  (eventualmente) — not straight to Secret Manager as originally designed.
  `internal/config/config.go`'s `PROXY_APPS` env var already is that map.
  Nothing left to build at this step; description updated, closed.
- **`PRO-81` (Injetar PAT) → Done.** Read `internal/proxy/proxy.go`'s
  `Director` with msilva: confirmed PAT injection from the same registry,
  `Authorization` stripped from clients first. Already shipped in PR #7 (the
  same PR `PRO-79` cited) — linked it here too.
- **`PRO-82` (Onboarding/key-issuance flow) → In Progress, not closed.**
  msilva called this one out for Luís rather than deciding it — matches
  [[2026-08-18 Bring options to Luís before deciding, communicate async and often]].
  Drafted and tightened 3 options, posted as a Linear comment
  (`@Luis Fernandez` — first draft used the accented spelling and wouldn't
  have resolved as a real mention; corrected).
- **`PRO-83` (Spike: rotação de chaves) → `blockedBy: PRO-82`** (native
  relation, confirmed via `get_issue` `includeRelations`). msilva's own call:
  rotation can't be designed before onboarding/key-issuance is settled.
- Searched the wiki for a Luís conversation about Secret Manager msilva
  remembered having — not found. Two "Secret Manager" mentions exist
  ([[Airtable Proxy]], [[Proxy Environments]]) but neither ties to Luís; the
  only related decision (`X-Api-Key` deferral) is sourced from Jira comment
  text, not a wiki-ingested transcript. That conversation was never captured
  here — flagged to msilva.
- Updated: [[2026-08-14 Migrate project management from Jira to Linear]].
- Open: Luís's answer on `PRO-82`'s onboarding-flow options; everything else
  carried from prior entries.

## [2026-08-18] query | is a month realistic for the proxy — surfaced a timeline conflict
- msilva asked whether one month is realistic to finish the proxy (F3
  milestone). Counted open work: ~19 issues across auth-tail (blocked on
  Luís), production deploy, IaC, and LiveScript integration, against 13 Done
  since onboarding (2026-08-10).
- To check for prior context, opened `https://livemode-intranet.vercel.app/#pessoa/matheus`
  (Claude in Chrome, msilva's real logged-in session — the in-app browser hit
  Google SSO and couldn't get past it). Read all four tabs
  (Responsabilidades/Perfil/Combinados/Metas) — genuinely new source, not
  previously in this wiki.
- Found a real conflict: Luís's 2026-08-18 1:1 says the proxy is msilva's
  actual current job, 100%. The intranet's `metas.md`/`combinados.md` instead
  make the Agent Flow design (due 2026-08-31, with Gabi) and "first agent in
  production" (day 60, 2026-10-09) the headline commitments — the proxy reads
  as secondary there. Also noted in passing: the 30-day mark (2026-09-09)
  coincides exactly with the Linear Business-trial expiration already on
  record, unrelated but same date.
- msilva's call: **leave the proxy's Linear dates as they are** — no
  milestone or issue due dates set — rather than resolve the tension now.
- Updated: [[Airtable Proxy]] (new section recording the conflict; also
  resolved an old open item — confirmed the real repo clone's path via `git
  remote`/`git log`).
- Open: the Metas-vs-Luís conflict itself, unresolved by design; everything
  else carried from prior entries. The intranet page's `combinados.md`/
  `metas.md` content is not otherwise ingested — worth a proper `ingest` pass
  if msilva wants a `people`-style page for his own onboarding tracked here.

## [2026-08-19] lint | Eighth health check, then three fixes

### Clean

- **Links**: 0 broken wikilinks across 72 pages (re-ran the soft-line-wrap
  normalization from the seventh lint, extended to also collapse blockquote
  `>` continuations — needed for a wrap inside [[Airtable Proxy]]). The three
  remaining `[[...]]`/`[[people/]]` hits are inside `log.md`, quoting past
  entries as literal text, not live links.
- **Orphans**: none. **Dead-ends**: only [[Zed Cheatsheet]], as in every prior
  lint. **Frontmatter**: all pages carry `type`/`status`/`updated` or are
  correctly exempt. **`raw/` coverage**: unchanged, still complete — no new
  source files since the seventh lint.
- **Credentials**: working tree still clean (only the intentionally-kept
  `NEXT_PUBLIC_FIREBASE_API_KEY` matches a key-shaped pattern); still present
  in git history, unchanged. Eighth report — rotation still outstanding,
  still msilva's action.
- **Decisions open-vs-settled**: no mismatches.
  [[2026-08-18 Product feedback in Linear, code review in Git]] is still
  correctly `draft` everywhere it's
  referenced.
- **Intra-page contradictions**: the only page edited since the seventh lint
  besides `log.md` —
  [[2026-08-14 Migrate project management from Jira to Linear]], across five
  refactor commits (PRO-79 content drift, PRO-78's four
  archived children restored, the PRO-78 epic worked through) — read in full.
  Internally consistent; each new "Resolved" bullet is additive, none
  contradicts an earlier one.

### Fixed

1. **Dating slip on [[Airtable Proxy]] and its `log.md` entry.** The "is a
   month realistic" query and its "Timeline tension" section were dated
   2026-08-18, but the commit that recorded them (`c027ed5`) landed
   **2026-08-19 10:44 GMT-03:00** — today. Corrected the page's section
   header, its two internal date references, and its `updated:` frontmatter
   to 2026-08-19, with a visible correction note. **`log.md`'s heading is
   left as 2026-08-18** — append-only, never rewritten — so the two now
   disagree on record; this entry is the pointer between them.
2. **`index.md` had gone five commits without an update.** `PRO-79`'s content
   drift, the `PRO-78` archived-children restoration, the `PRO-78` epic
   resolution (3 of 4 children closed, one hard-blocked on Luís), and the
   2026-08-19 timeline-tension finding were all logged and landed on their
   source pages, but never reached the catalog — the exact "invisible page"
   failure mode `CLAUDE.md` warns about, this time for a stale summary line
   rather than a missing page. Caught up the [[Airtable Proxy]] bullet with
   both findings; bumped `index.md`'s own `updated:`.
3. Nothing else needed changing — see Clean above.

### Not fixed, reported only

- **[[Meeting prep - first agent decision]]** still has no confirmed meeting
  date (estimated ~2026-08-21, which is in 2 days); the file still needs
  renaming once it's known, per the `meetings/` convention. Unchanged since
  it was first flagged.
- **`AIRTABLEGC` wind-down** and the **Linear Business-trial purchase**
  decision are both still open, carried from every recent entry.

## [2026-08-19] refactor | old empty-Issues-tab mystery finally explained: 47 of 60 issues were archived
- msilva was studying `PRO-84`/`PRO-90`/`PRO-74` (deploy, IaC, observability)
  and, in the course of checking `PRO-76` specifically, hit the same
  `save_comment` "Could not find referenced Issue" error as the fourth-gap
  issues — `PRO-76` was archived too. Swept the whole project with
  `list_issues`/`includeArchived` to check for more.
- **Found 47 of 60 issues archived**, one timestamp cluster (2026-08-06,
  17:04:12–15) — the same bulk operation as the fourth gap, just far larger
  than the 4 issues caught then. Included **Done** work (`PRO-98–105`, the
  entire MVP/dashboards/alerting) and nearly all untouched Backlog.
- **This is almost certainly the answer to the empty-Issues-tab mystery from
  earlier in this migration** — msilva reported a completely empty Issues tab
  well before the fourth-gap discovery; that investigation checked team
  membership and `isAdmin` status as a candidate cause, went nowhere, and
  **was never written down**, so it silently dropped when the thread moved on.
  Not a permissions problem — archived issues just don't show up.
- msilva restored F1/F2/F3 in the Linear UI (no unarchive tool exists via
  MCP — same limitation as the fourth gap). **Left `Backlog deferido`
  (`PRO-106–117`) archived on purpose** — deferred scope, not being worked.
- Assigned all 47 to msilva (assignee changes apply even while archived,
  confirmed by testing it against `PRO-106–117` which are still archived).
  He's now the explicit sole owner of the whole backlog going forward.
- One loose end: `PRO-67` still shows `archivedAt` set despite being in the
  restored F2 group — not yet explained, needs a manual look.
- Updated: [[2026-08-14 Migrate project management from Jira to Linear]]
  (fifth gap, closing the old mystery explicitly).
- Open: `PRO-67`'s stray archive state; whether/when `Backlog deferido` gets
  restored; everything else carried from prior entries.

## [2026-08-19] refactor | LiveScript-vs-proxy split proposed and paused; Done issues linked to real PRs
- msilva asked to split the ~20 LiveScript-side issues in `Proxy do Airtable`
  out into **Fluxo Agêntico**, so a separate agent could pick them up. Issued
  18 parallel `save_issue` project-moves; **all 18 rejected by msilva** with
  "for now these will stay under Proxy do Airtable" (later corrected: the
  project's real name is "Proxy do Airtable", not "Airtable GC"). Reverted the
  one issue that had already moved (`PRO-58`) back to its original project and
  `F1 - Visibilidade LiveScript na Vercel` milestone.
- Then: "all the done issues should have the related PR." Ran
  `gh pr list --repo livemode-org/livemode-airtable-proxy --state all` — 7 PRs
  total, #1 closed/unmerged (superseded by #2), #2–7 merged.
- Linked real PRs as attachments: `PRO-75` → PR #2, `PRO-77` → PR #4, `PRO-80`
  → PR #7 (`PRO-79`/`PRO-81` already carried PR #7 from an earlier fix).
- Checked `git show b29f85b` to confirm `PRO-60`, `PRO-98`–`PRO-105` predate
  PR-based review (direct bootstrap commit to `main`, Luís, 2026-06-26) —
  **deliberately left unlinked**, no PR invented for them.
- Updated: [[2026-08-14 Migrate project management from Jira to Linear]] (two
  new Resolved bullets).
- Open: whether the LiveScript/proxy split gets revisited; `PRO-67`'s stray
  archive state; `Backlog deferido` restoration; everything else carried
  from prior entries.

## [2026-08-19] ingest | 1:1 Matheus / Gabrielle (2026-08-19)
- Source: `raw/Gabrielle _ Matheus - 2026_08_19 11_37 GMT-03_00 - Anotações do
  Gemini.md`. Third 1:1 on record, 13 min 17 s, single-topic: [[Agent Flow]]
  design (A1/A2 intake, A5 Watcher's shape, A3-vs-A7 boundary).
- New: `meetings/2026-08-19 1-1 Matheus - Gabrielle.md`.
- Updated: `projects/Agent Flow.md` (four spots), `syntheses/How to implement
  A5 Watcher.md`, `syntheses/Which agent should be built first.md` (two
  spots), `syntheses/What should the Agent Flow research phase study.md`
  (two spots), `index.md`.
- **Source quality: attribution collapsed completely**, not partially — every
  line credited to Matheus, including what reads as Gabrielle's prompting
  questions and short backchannel reactions folded mid-paragraph. Same defect
  family as [[2026-08-10 Onboarding Técnico - Matheus]] and
  [[2026-08-14 1-1 Matheus - Gabrielle]], but total this time. Content
  presented as msilva's own thinking, said aloud; anything attributed to
  Gabrielle specifically is flagged unconfirmed on the page.
- **No decisions.** Pure working/brainstorming session — flagged as such
  rather than promoted.
- **The one substantive new design material**: A5 Watcher laid out as two
  candidate architectures for the first time — **Path A** (instrumented
  per-project, e.g. inside [[LiveScript]], recurring setup cost) vs. **Path B**
  (a consolidator of tools already in use — LogRocket, Vercel, the
  [[Airtable Proxy]]'s telemetry as one input among several). msilva leans B.
- **Candidate reconciliation for the Luís/Gabrielle proxy-scoping conflict**
  (flagged unresolved since 2026-08-18): if Watch is a multi-tool
  consolidator, the proxy is one input, not Watch's defining scope — which
  may answer Luís's objection without losing Gabrielle's utility case.
  **msilva's own synthesis from this meeting, not run past Luís** — recorded
  as a candidate everywhere it touches, never as settled.
  [[How to implement A5 Watcher]]'s existing build plan is flagged as the
  Path-A/proxy-only
  slice, since it predates this distinction.
- **A3-vs-A7 axis corrected**: msilva explicitly rejects "fast vs. slow
  demand" as the differentiator (a framing [[Agent Flow]]'s own agent table
  still uses, annotated in place rather than rewritten) in favor of
  **implementation complexity and how many approval layers a change needs**.
- **New open question, not previously asked**: should discovery/planning
  precede *every* execution (the way msilva personally uses Claude Code —
  plan then act, scaled to complexity) rather than being a separate step
  gated by complexity? If universal, today's A3-vs-A7 fork could collapse
  into "discover always, fork by complexity after."
- **New open question**: is A1+A2 one agent or two? msilva's own test —
  worth splitting only if A2's inputs come from more than just A1.
- **New open question**: is usage/UX-pattern monitoring part of A5 Watcher,
  or a separate "product" concern? Left open, not assigned either way.
- **Governance/approval tiers wanted, not designed**: msilva wants an
  explicit tiered structure (no review needed / his approval / Gabrielle's /
  Luís's too), loosely tied to A6 Curator as the agent that would route work
  to the right tier. Noted as a new open question rather than a design.
- `Bug (sistema)` mention **confirms, doesn't extend**, the existing reading
  that it's machine-fed with A5 Watcher as a candidate producer.
- Open, carried forward: everything above, plus everything already open on
  [[Agent Flow]] and its syntheses (the Gabrielle/Carol discovery
  conversations remain the actual next step; this meeting's material is
  input to those, not a substitute for them).

## [2026-08-19] decision | PRO-94 (Pulumi language) options brought to Luís
- With the auth epic closed out and `PRO-82`/`83`/`76` blocked on Luís,
  identified `PRO-94` (choose Go/TypeScript/Python for the Pulumi program) as
  the one unblocked next issue — no GCP project needed, part of the deploy
  step (`PRO-90`/`84`/`74`) msilva wanted to study.
- Discussed tradeoffs in chat: Go (same language/toolchain/CI as the proxy,
  first-class Pulumi SDK, mock-testing support) vs. TypeScript (denser
  example coverage for `pulumi-gcp`, but a second toolchain in an all-Go repo)
  vs. Python (no clear fit). msilva's own preference: Go.
- Per
  [[2026-08-18 Bring options to Luís before deciding, communicate async and often]],
  posted the same 3 options as a Linear comment on `PRO-94`
  rather than deciding unilaterally, lean toward Go stated but left as Luís's
  call. Moved `PRO-94` to In Progress.
- Updated:
  [[2026-08-18 Bring options to Luís before deciding, communicate async and often]]
  (new "Applied since" section, also backfilling the
  `PRO-82` instance).
- Open: Luís's reply on `PRO-82` and now `PRO-94`; everything else carried
  from prior entries.

## [2026-08-19] ingest | 1:1 Matheus / Gabrielle (2026-08-19), Part 2
- Source: `raw/Gabrielle _ Matheus - 2026_08_19 11_56 GMT-03_00 - Anotações do
  Gemini.md`, 26 min 29 s, starting 6 minutes after Part 1 ended — treated as
  the same meeting's second Gemini segment, per the precedent set for the
  Gabriel session's two-part recording. **Not a new page** — appended to
  `meetings/2026-08-19 1-1 Matheus - Gabrielle.md` as "Part 2," frontmatter
  `source` now lists both raw files.
- Updated: `projects/Agent Flow.md` (five spots), `syntheses/Which agent
  should be built first.md` (two spots), `syntheses/Comparing the
  first-agent candidates.md`, `syntheses/What should the Agent Flow research
  phase study.md` (two spots), `concepts/Linear Project Structure.md`,
  `index.md` (three spots).
- **Same attribution defect as Part 1, unchanged** — everything below is
  presented as msilva's own account.
- **Finishes the 14-agent walkthrough this pair started in Part 1**: A6
  Curator's **four** functions named for the first time (institutional
  memory, continuous learning, cross-area redundancy detection, and an
  agent-facing interface layer — *"uma intranet dos agentes"*), with msilva
  flagging that four functions may be too much for one agent — sharpens,
  doesn't resolve, the existing "A6 splits into retrieval + curation"
  corollary from 2026-08-18. A9 Developer clarified against A3 (both
  executors; A3 fast/operational, A9 behind full A7 discovery). A10
  Portfolio possibly already prototyped by **Carol's intranet tool**
  (unconfirmed) and feeding A11 Product Intelligence. A12 Data Gov resolved
  as data-usage validation, with a new question of whether this team even
  owns it versus a platform/foundation layer. A13 Deduplication may be the
  same agent as A10. A14 (garbled as "prêmio," almost certainly PM Agent) is
  a reporting layer — and Linear can already auto-post release notes to
  Slack on ship, per Luís, needing no new build for that piece.
- **A genuinely new, separate debate, from a conversation with Carol and
  Luís "yesterday": how much upfront context does agentic coding actually
  need?** Not about [[Agent Flow]]'s design directly, but a direct input to
  it, and in tension with Part 1's "should discovery be universal?" question.
  Luís preps heavily and isn't clearly faster for it; Carol has had good
  results giving **less** context over time; msilva's own practice — push to
  homologation, test himself, report back via an agent, rather than
  understand everything upfront — is a concrete example of the same lean.
  Recorded as a live tension, not resolved either way; msilva says
  explicitly he still has to study this properly with Carol and Luís.
- **Possible convergence, flagged carefully.** msilva reports agreeing with
  a view attributed to Gabrielle that scoping Watch to the proxy doesn't
  make structural sense today — the same objection Luís raised on
  2026-08-18. If that attribution holds, the "unreconciled tension" recorded
  since then may be narrowing on its own, independent of the Path A/B
  reconciliation from Part 1. **Not promoted to fact anywhere it's
  recorded** — total attribution collapse means this could equally be
  msilva restating his own view. Needs a direct check with Gabrielle.
- **A third "which agent first" framing.** Carol: start with whatever
  relieves the team's **own most immediate pain**, not utility broadly.
  msilva's own two pains, stated directly for the first time: (1) no
  unified cross-project backlog/prioritization view across paused vs. active
  projects — A10+A14 territory; (2) no good discovery/documentation minimum
  — A7+A8 territory, and the same pain as the context-tradeoff debate above.
  Neither points at A1+A2 or A5. Recorded as new input, not a new decision —
  [[Comparing the first-agent candidates]] explicitly not yet rewritten to
  reflect it.
- **A8 Orchestrator gets a new stated role**: checking whether A7's BRD
  output already carries enough context before build starts — an explicit
  context-sufficiency gate not previously recorded.
- Cut off mid-sentence at the very end — *"foi um feedback que eu e Luís
  chegamos ontem"* — content lost, flagged rather than guessed at.
- Open: everything above, plus the discovery conversations with Gabrielle
  and Carol already planned since 2026-08-18, which this meeting's material
  feeds into rather than replaces.

## [2026-08-19] refactor | `[!msilva]` callout convention, Obsidian-native

- Reverted the earlier `note <idea>` operation (chat-triggered) at msilva's
  request — he wants to add his own ideas **through Obsidian directly**, not
  via a Claude Code conversation.
- Added a `[!msilva]` callout convention to `CLAUDE.md` instead: msilva writes
  `> [!msilva] ...` directly on any page, in Obsidian, no session needed.
  Kept verbatim, never silently rewritten. Stays on the page if it only
  concerns that page; fanned out (attributed, dated, same tier as a spoken
  meeting quote) the next time that area is touched if it bears on other
  pages; promoted to `decisions/` only once msilva confirms it's settled.
- Added a `lint` check for unfanned `[!msilva]` callouts.

## [2026-08-19] refactor | `[!claude]` replies + session-start callout check

- msilva wants his `[!msilva]` callouts actually **seen and thought about**,
  not just silently fanned out (or not) whenever a page happens to get
  touched later.
- Added a `[!claude]` reply convention: every `[!msilva]` callout gets a
  dated `[!claude]` reply written directly beneath it — real reasoning, a
  question back, or what was done — not an acknowledgment.
- Added a new first-thing-every-session step to `CLAUDE.md`: search for
  `[!msilva]` callouts with no `[!claude]` reply yet, think about each one,
  reply inline, fan out if it bears on other pages, then summarize the
  thinking to msilva before starting whatever the session was actually
  asked to do.
- No callouts exist yet to process — convention just created.

## [2026-08-19] refactor | Drop [!claude] inline reply — discuss in chat, register in log.md

- msilva: an inline `[!claude]` reply under every callout would clutter the
  wiki. Reverted that part.
- New shape: unhandled `[!msilva]` callouts (ones `log.md` doesn't yet
  reference) get discussed live in chat at session start, not answered on
  the page. Once talked through, the callout is either **deleted** — outcome
  folded into the page's real prose or fanned out elsewhere — or, if it's a
  standing opinion with nothing to action, **left in place** untouched.
  Either way, one `log.md` line records it was seen — that line is also what
  stops it being re-surfaced next session.
- Updated the `lint` check and the *Session start* operation in `CLAUDE.md`
  to match.

## [2026-08-19] refactor | log.md entry carries the actual reasoning, not a marker

- msilva asked where Claude's thinking on a `[!msilva]` callout actually
  lives, once it's not written on the page. As drafted, `log.md` was only
  getting a bare "seen" flag — the real reasoning would have existed only in
  that session's chat, which a later session doesn't reliably re-read.
- Fixed: the `log.md` entry for a discussed callout now carries the actual
  gist of the discussion and its conclusion — same substance as any other
  log entry — not a bookkeeping marker. Its presence is still what stops the
  callout being re-surfaced, but now it's also the durable record.

## [2026-08-19] refactor | Name the callout procedure `notes`, add `callout` log prefix

- msilva wants an explicit command to trigger the callout search-and-discuss
  procedure, not just the automatic session-start run.
- Named the procedure `notes` in `CLAUDE.md`: same steps as before (search
  unhandled `[!msilva]` callouts, discuss in chat, resolve on the page, log
  the actual reasoning), now invokable on demand by typing `notes`, and it's
  what runs automatically at session start too — one procedure, two triggers.
- Added a `callout` log prefix for entries `notes` produces, and pointed the
  `lint` checklist item at it (should rarely fire, since session start
  already covers it — `lint` is the backstop).

## [2026-08-19] callout | First `notes` run — six callouts on the 2026-08-19 1-1

- First real run of `notes`. Found six `[!msilva]` callouts on
  [[2026-08-19 1-1 Matheus - Gabrielle]] — msilva's own post-meeting
  annotations, added directly in Obsidian, none referenced here yet.
- **A1/A2 merge lean.** Agreed as a position, not a decision: merge into one
  agent, since separating them earns nothing if their scope is this similar.
  Folded into [[Agent Flow]]'s existing open question; callout deleted.
- **A5 hybrid design, via an SDK.** New material — neither Path A nor Path B
  alone, but both: Path B's multi-tool aggregation plus Path A's in-service
  integration where a service's scope justifies it, sharing one SDK for the
  in-service half instead of bespoke setup per project. Added to the
  Path A/B reconciliation block on both [[Agent Flow]] and the meeting page
  itself, and to the open question on [[How to implement A5 Watcher]].
  Untested against Luís or the existing build plan. Callout deleted.
- **Discovery-as-transversal lean.** msilva leans toward discovery being
  universal (called early, by most flows), but this is flagged against the
  same meeting's Part 2 tension (Carol/msilva's own practice favor *less*
  upfront context) rather than presented as resolving it. Folded into
  [[Agent Flow]]'s open question; callout deleted.
- **UI/UX wants its own agent.** New scope not present anywhere in the
  14-agent design — msilva's lean is that UX-pattern monitoring is narrower
  than general observability and shouldn't live inside Watch. Folded into
  [[Agent Flow]]'s existing open question on Watch's UX scope; worth raising
  in the planned discovery conversations. Callout deleted.
- **A7's foundational role.** Read as commentary, not a new claim — folded
  directly into the "Echo of the A4 Teacher pattern" paragraph on the meeting
  page itself. Callout deleted.
- **Pain 1 as a strong starting point, because it's recurring.** msilva
  confirmed this belongs on Pain 1 (cross-project backlog/prioritization,
  A10 Portfolio + A14 PM Agent), not Pain 2 as originally placed — he'd
  already moved it in Obsidian by the time this was resolved. Folded into
  the meeting page's Pain 1 paragraph, plus a light touch on
  [[Which agent should be built first]] and
  [[Comparing the first-agent candidates]], both of which already carried
  the pain-based argument and just gained the "recurring, not one-off"
  reasoning. Callout deleted.
- All six resolved by editing rather than by leaving a reply on the page,
  per msilva's instruction that inline replies clutter the wiki — the
  discussion happened in chat, this entry is the durable record.

## [2026-08-19] lint | Ninth health check, one fix

- **Link graph** (Node script, 73 pages): 0 real broken links. The five
  hits the script flags are expected non-issues: `CLAUDE.md`'s `[[Page]]` is
  the schema's own citation-format example (deliberately not a live link,
  per that section), and `log.md`'s `[[...]]`/`[[people/]]` hits are this
  file quoting past log entries verbatim.
- **Orphans**: none. **Dead ends**: one, `reference/Zed Cheatsheet.md` —
  known and accepted since the eighth lint, no outbound links by nature of
  what the page is.
- **Frontmatter**: clean across all non-exempt pages.
- **`raw/` coverage**: every source file has a wiki page except
  `Novo(a) Documento de Texto.txt` (empty, nothing to ingest) and `README.md`
  (not a source). The `2026-06-14-Papo de Projetos...docx` filename-vs-content
  date mismatch (docx says June, the meeting page correctly says
  `date: 2026-08-14`) was already resolved by a prior ingest per the
  file-contents-over-filename precedence rule — re-confirmed, not a new fix.
- **`[!msilva]` callouts**: none outstanding — the prior commit's `notes` run
  cleared all six on the 2026-08-19 1:1 page, and no others exist in the vault.
- **Intra-page consistency**: read the pages touched by both parts of the
  2026-08-19 ingest and the callout-resolution commit in full —
  [[Agent Flow]], the [[2026-08-19 1-1 Matheus - Gabrielle]] meeting page,
  [[Which agent should be built first]],
  [[Comparing the first-agent candidates]],
  [[What should the Agent Flow research phase study]],
  [[How to implement A5 Watcher]], [[Linear Project Structure]]. All
  consistent: the "possible convergence" finding is flagged as unconfirmed
  identically everywhere it appears, decided-vs-discussed is kept straight,
  and no decision anywhere is recorded as settled in one place and open in
  another.
- **Fixed**: a stray editing artifact from the callout-resolution commit —
  the "tiered governance" open question on the meeting page had picked up a
  trailing `.so ` after "route work to the right tier" (`tier.so `),
  left over from folding a callout's text into the paragraph. Corrected to
  end cleanly at "tier."
- **Not fixed / no action needed**: everything else. This was the cleanest
  lint pass to date — no dating errors, no stale index, no unresolved
  callouts.

## [2026-08-19] refactor | Correct Luís's A5-proxy objection
- msilva clarified in chat: Luís's position on 2026-08-18 was mischaracterized
  across five pages as "decouple A5/Watcher from the proxy entirely." The
  actual objection, per msilva (who was in the meeting): the proxy should not
  be A5's *defining scope*, not that the proxy must play no role at all.
- Kept the verbatim quote ("desassociaria ele completamente") in place per
  schema — it is real transcript evidence — but added inline corrections
  rather than rewriting it.
- Updated: meetings/2026-08-18 1-1 Matheus - Luís.md (added correction
  callout), projects/Agent Flow.md, syntheses/What should the Agent Flow
  research phase study.md, syntheses/Which agent should be built first.md,
  index.md.
- Consequence: the Gabrielle/Luís tension is narrower than previously
  recorded, and closer to (maybe identical to) the multi-tool-consolidator
  reconciliation msilva already proposed 2026-08-19. Not re-confirmed with
  Luís; still to raise in the planned discovery conversation.

## [2026-08-19] refactor | Promote F3 from milestone to its own Linear project
- msilva asked to plan the Airtable Linear reorg "like Luís said" — went back
  to `raw/Luis _ Matheus - 2026_08_19 15_01...md` (not just the wiki's earlier
  summary of it) because msilva's own recollection ("F3 should be a project
  under the Airtable initiative") didn't match what
  [[Linear Project Structure]]'s "fourth convention" bullet had recorded.
- **Found a real compression error in the earlier ingest.** The raw transcript
  has Luís saying explicitly: *"Isso é um projeto, cara. Esse projeto tem
  milestones"* — the milestone msilva is actively working in gets promoted to
  its own project, not just "the active project needs structure." The
  earlier wiki summary lost the promotion mechanism itself.
- Pulled live Linear state (`get_project`/`list_issues`) before planning,
  rather than trusting the wiki's 2026-08-18/19 snapshot — confirmed
  `PRO-67` still shows `archivedAt` despite being "restored," and that F3 had
  32 issues (13 Done) sitting flat under one 43%-progress milestone.
- **Executed, confirmed by msilva** (new project name = the milestone's own
  name; `Proxy do Airtable` left as-is, no rename):
  - Created project **Proxy em produção validado c/ LiveScript**
    (`24c71c2a-…`), sibling to `Proxy do Airtable` inside **Airtable GC —
    Governança e Confiabilidade**.
  - Created 6 milestones inside it, one per **existing epic** already in the
    32 issues — no new categorization invented: MVP local do proxy (`PRO-98`
    + 7), Auth + multi-app (`PRO-78` + 5), Observabilidade completa no proxy
    (`PRO-74` + 3), Deploy em produção (Cloud Run) (`PRO-84` + 5), IaC
    (Pulumi) (`PRO-90` + 4, including `PRO-92`/`93` which an earlier
    in-chat draft of this plan had missed), Integração & validação com
    LiveScript (`PRO-95` + 2).
  - Moved all 32 issues (`PRO-74–105`) into the new project and their
    matching milestone.
  - Left `Proxy do Airtable` (F1, F2, Backlog deferido, the `PRO-67`
    straggler) completely untouched, per msilva's explicit call — matches
    Luís's "no rush, no cognitive cost" framing for everything outside the
    actively-worked milestone.
- Updated: [[Linear Project Structure]] (corrected the fourth convention with
  the verbatim quotes, recorded the execution), [[Airtable Proxy]] (top
  callout + timeline-tension section), `index.md`.
- Not done, deliberately: `Proxy do Airtable`'s now-empty F3 milestone
  shell wasn't deleted — "leave it as it is now" was read as covering the
  whole project, including that leftover. Worth a manual glance next time
  that project is touched.
- **Follow-up, same session**: filled in the new project's summary and
  description (pt-BR, business-first per the standing Linear convention) and
  added two resource links — the GitHub repo and the sibling `Proxy do
  Airtable` project it was split from. Linear auto-flipped the project's
  status to "In Progress" on save, presumably because its milestones already
  carry real progress; not something set explicitly.

## [2026-08-19] lint | Tenth health check
- Scoped to the 14 files changed since the ninth lint (`123b0a5`), rather than
  re-reading everything: that pass had already verified the rest of the vault
  clean, and the mechanical checks below cover the whole vault regardless.
- **Mechanical checks, whole vault**: zero broken wikilinks (the only
  `[[Page]]`/`[[people/]]`-shaped hits are literal example text in `CLAUDE.md`
  and historical narration in `log.md`, not real links); zero orphans besides
  the four schema-exempt infra pages (`AGENTS.md`, `CLAUDE.md`, `index.md`,
  `log.md`); zero dead-ends besides the two already-known/accepted ones
  (`AGENTS.md`, [[Zed Cheatsheet]]); frontmatter has `type`/`status`/`updated`
  on every non-exempt page; every `raw/` file (bar `.obsidian/`, `README.md`,
  the empty `Novo(a) Documento de Texto.txt`) is cited somewhere outside
  `log.md`; no `[!msilva]` callouts outstanding; nothing close to the 30-day
  staleness threshold (oldest `updated:` is 2026-08-11, eight days).
- **Read the 14 changed files for intra-page and cross-page contradictions**
  (the check mechanical tools can't do). Two real findings, both fixed:
  1. [[2026-08-19 Identify proxy apps by URL path, not header]]'s "What's
     still open" list still carried the mini-relatório question as unclear,
     but [[2026-08-19 1-1 Matheus - Luís]] had already answered and deleted
     that exact `[!msilva]` callout in the same day's earlier commit. Struck
     through and answered on the decision page.
  2. [[2026-08-18 1-1 Matheus - Luís]]'s open question "should the `pnpm
     patch` stay in production?" and its "SDK header patch" section both
     still read as unresolved, but the patch was already reverted
     2026-08-18 and the 2026-08-19 URL-path decision retires header-based
     identification entirely — there's no live decision left to make.
     Marked moot in both places, Luís's general discomfort with
     `pnpm patch`-class tools kept as standing feedback.
- Everything else in the 14 files checked out consistent — in particular the
  A5-proxy-scoping correction and the Path A/B reconciliation read the same
  way across [[Agent Flow]], both syntheses, and the Carol prep note.
- Not done: didn't re-verify the pages the ninth lint already cleared
  (`Agent Flow`'s 30 prior commits, `Airtable Proxy`'s 19, etc. weren't
  touched again in full — only their diffs since then).

## [2026-08-19] refactor | Meeting prep — A5 Watcher discovery with Carol
- msilva asked for a prep doc for today's discovery conversation with Carol,
  modeled on the working style of the [[2026-08-19 1-1 Matheus - Gabrielle]]
  session — the second of the two deliberately-separate Watcher/A5 discovery
  conversations agreed on 2026-08-18.
- New: `meetings/Meeting prep - A5 Watcher discovery with Carol - 2026-08-19.md`.
  Structured to protect the point of asking separately: the cold opening
  question comes first, background (A5's shape, the Gabrielle/Luís tension,
  msilva's own Path B reconciliation) is held back until after she answers.
  Also flags three Carol-specific threads: her own "team's pain" criterion,
  whether her intranet tool is already A10 Portfolio, and skills-repo overlap
  with A6 Curator.
- Updated: `index.md`.

## [2026-08-19] refactor | Broaden Carol prep doc beyond A5
- msilva corrected: today's Carol meeting should not be specific to A5. The
  prior entry this session created a Watcher-only prep doc, too narrow.
- Renamed (git mv, content rewritten): `meetings/Meeting prep - A5 Watcher
  discovery with Carol - 2026-08-19.md` -> `meetings/Meeting prep - Agent Flow
  discovery with Carol - 2026-08-19.md`.
- New structure covers five threads: which-agent-first against Carol's own
  "team's pain" criterion; the Watcher/A5 discovery question (kept, asked
  cold, since it's still the specific action item from
  [[2026-08-18 1-1 Matheus - Luís]]); A6 Curator vs. the skills repo she's
  building; her intranet tool as a possible A10 Portfolio; and getting her
  context-minimalism view first-hand rather than relayed secondhand from
  [[2026-08-19 1-1 Matheus - Gabrielle]].
- Updated: `index.md` (entry rewritten in place, notes the rename).

## [2026-08-19] refactor | Add Gabi-comparison to Carol prep doc
- msilva asked for the same doc, but with what was already gathered from the
  Gabi conversation laid alongside each thread for direct comparison during
  the Carol meeting.
- Rewrote `meetings/Meeting prep - Agent Flow discovery with Carol -
  2026-08-19.md`: added a quick-comparison table at the top, and a
  "what the Gabi conversation already gave us" subsection under each of the
  five threads (which-agent-first, Watcher/A5 scope, A6-vs-skills-repo, A10/
  intranet tool, context minimalism).
- **Explicit caveat added and repeated**:
  [[2026-08-19 1-1 Matheus - Gabrielle]]'s transcription collapsed
  attribution entirely, so most of the
  "Gabi side" is msilva's own thinking said out loud, not confirmed quotes
  from her. The doc tells msilva to treat Carol's answers as the more
  reliable signal, not to use the Gabi column as a tie-breaker.
- Updated: `index.md`.

## [2026-08-19] refactor | Reshape the new proxy project's milestones, add parent/sub-issues
- msilva pushed back on the milestone shape from the F3-promotion session:
  *"epic are more related to an issue, no? help me think new milestones"* —
  correct instinct, milestones are project-level checkpoints, epics are
  issue-level parents, and a 1:1 mirror between the two (what was built) is
  redundant.
- Before reshaping, found that **`PRO-84` (Deploy em produção) and `PRO-90`
  (IaC Pulumi) aren't two phases** — `PRO-91`/`92`/`93` re-declare the same
  Cloud Run/Secret Manager/dashboards work `PRO-85`/`86`/(already-done
  `102`/`103`) do by hand, just as Pulumi code. Surfaced this before asking
  msilva to choose a milestone shape, since it changes the answer.
- Presented 3 milestone-shape options and asked which issue clusters should
  get real parent/sub-issue structure (`AskUserQuestion`). msilva chose the
  **3-checkpoint shape** and **4 of 6 candidate clusters** (skipped the
  already-Done MVP cluster; the Deploy+IaC cluster was chosen contingent on
  merging the two epics first, which happened).
- **Executed**: renamed 3 of the 6 existing milestones in place (no delete
  tool exists via this MCP) — `Auth + multi-app` → **Proxy funcionalmente
  completo**, `Deploy em produção (Cloud Run)` → **Proxy em produção**,
  `Integração & validação com LiveScript` → **Validado com o LiveScript**.
  Moved every issue from the other 3 (`MVP local do proxy`,
  `Observabilidade completa no proxy`, `IaC (Pulumi)`) into these; those 3
  now sit empty and can't be deleted through the API — msilva can remove
  them by hand in the Linear UI if he wants them gone.
- Set real `parentId` on 4 clusters: `PRO-78` → `79-83`; `PRO-74` → `75-77`;
  `PRO-95` → `96-97`; `PRO-90` (itself now a child of `PRO-84`) → `92-94`
  (`91` already was); plus `PRO-85-89` directly under `PRO-84`. MVP cluster
  (`PRO-98` → `99-105`) left flat, per msilva's selection.
- Updated project summary/description to match the 3-checkpoint shape and
  the epic merge.
- **Flagged, not resolved, before acting**: real parent/sub-issue structure
  is exactly what [[Linear Project Structure]] convention 3 (flat issues)
  exists to avoid — the readout's subtask blind spot was measured on a
  parent issue with unfinished children, same shape as these four now have.
  msilva chose to proceed anyway; milestones (which the readout does count)
  remain the actual reporting signal, so the risk is contained as long as
  that stays true.
- **Not resolved**: whether `PRO-85`/`86`/`89` (manual) and `PRO-91`/`92`
  (Pulumi) are both still needed now that they sit under one parent, or
  whether one side should be closed once the deploy method is settled.
  `PRO-94` (choosing the Pulumi language) is already In Progress, which
  leans Pulumi, but nothing decided or closed.
- Updated: [[Linear Project Structure]], [[Airtable Proxy]].
- **msilva deleted the 3 leftover empty milestone shells by hand in the
  Linear UI** (no delete tool exists via this MCP) — confirmed live, the
  project now holds exactly the 3 checkpoint milestones.

## [2026-08-19] decision | Deploy via Pulumi settled; PRO-85/86 marked duplicate
- Continued the Deploy-vs-IaC discussion from the reshape above. msilva:
  named it exactly right first — merging `PRO-85`/`86` into `PRO-91` isn't
  Linear housekeeping, it's deciding the deploy *method*, the same shape of
  call [[2026-08-18 Bring options to Luís before deciding, communicate async and often]]
  exists for. Presented three options (merge now / raise with Luís first /
  link without merging) rather than assuming.
- **msilva: "pulumi choice is already settled"** — decision predates this
  session and wasn't newly made here; not independently re-confirmed with
  Luís in this conversation.
- **Executed**: `PRO-85` (manual Cloud Run deploy) and `PRO-86` (manual
  Secret Manager provisioning) marked `duplicateOf` `PRO-91` — Linear
  auto-cancelled both (`status: Duplicate`) on save.
- **Left alone, deliberately, not swept into the same merge**:
  - `PRO-89` (wiring the real notification channel) and `PRO-92` (codifying
    the alert policy in Pulumi) — related, not duplicate: one's the rule,
    one's the channel it fires into.
  - `PRO-93` (dashboards as code) — re-declares the already-Done
    `PRO-102`/`103` dashboards, which is legitimate IaC scope (formalizing
    what already shipped), not wasted duplicate effort to cancel.
- Updated: [[Airtable Proxy]] (finding section resolved, superseded framing
  removed).

## [2026-08-19] refactor | Backlog review pass, Proxy em produção validado c/ LiveScript
- Went through all 13 remaining `Backlog` issues in the new project one by
  one with msilva, per his request ("lets review and validate all the
  backlog items"). Scope confirmed explicitly beforehand: this project only,
  not `Proxy do Airtable`'s F1/F2/Backlog deferido.
- Order: `PRO-74`, `76`, `84`, `87`, `88`, `89`, `90`, `91`, `92`, `93`,
  `95`, `96`, `97`. All titles/descriptions/hierarchy confirmed accurate;
  msilva confirmed `PRO-96`'s "Cenário A" framing is a settled design
  decision, not still open.
- **Status fixes made**:
  - `PRO-84`, `PRO-90` (epics): `Backlog` → `In Progress` — their child
    `PRO-94` had already started and status hadn't caught up. Same gap
    previously fixed for `PRO-78` during the auth-epic pass.
  - `PRO-91`: `Backlog` → `Todo` — next actionable step in the deploy
    milestone, gated only on the in-progress `PRO-94` spike.
- **Structural fix**: `PRO-89` ("alertas de produção com canal real") and
  `PRO-117` ("definir canal de notificação", previously sitting inert in
  `Proxy do Airtable`'s "Backlog deferido" milestone) were duplicative in
  intent — deciding the channel vs. wiring it up. Merged as parent/sub-issue
  instead of two disconnected items: `PRO-117` moved into this project,
  reassigned to the "Proxy em produção" milestone, parented under `PRO-89`.
  Also discovered `PRO-117` was **archived** (since 2026-08-06, part of the
  same bulk-archive event already documented for `Proxy do Airtable`) —
  msilva unarchived it manually in the Linear UI after getting the link.
- **PRO-76 found blocked in practice**: propagating `app.route` needs
  LiveScript to *send* it, which is LiveScript-side code, out of scope per
  [[2026-08-18 1-1 Matheus - Luís]]. Already recorded as a comment on the
  issue itself (2026-08-19, pre-dates this session) — the comment names
  Luís directly, which msilva confirmed is fine to leave as-is (he wants to
  raise the underlying scope question with Luís directly instead).
- **New decision written**:
  [[2026-08-18 Proxy first, defer LiveScript-side SDK changes]] — msilva
  confirmed during this pass that the constraint
  first stated for `PRO-76` generalizes ("mostly will be deferred") rather
  than being a one-off, so it's now recorded as a real decision, not just an
  issue comment. Cites both `PRO-76` and `PRO-82` as blocked by it.
- Updated: [[Airtable Proxy]] (backlog-review-pass note added to the top
  callout), `index.md` (new decision listed).

## [2026-08-20] decision | Luís resolved PRO-82 (onboarding flow)
- Luís replied on `PRO-82`'s options comment: *"Vamos pelo caminho mais
  simples possível. Um novo app entraria no proxy com configuração direto na
  base no pior dos casos. Vamos descobrir a melhor forma conforme os
  primeiros apps de fora da nossa equipe começarem a acessar o proxy."*
- Reads as option 3 of the three posted (defer formal tooling until the DB
  migration) in pragmatic form: no self-serve script now, worst case is
  direct config, real flow worked out once real external apps show up.
  Matches msilva's stated lean.
- Second instance of
  [[2026-08-18 Bring options to Luís before deciding, communicate async and often]]
  reaching a reply (after `PRO-94`, still
  pending).
- Updated:
  [[2026-08-18 Bring options to Luís before deciding, communicate async and often]]
  (`PRO-82` entry marked resolved), [[Airtable Proxy]]
  (auth epic's tail note — `PRO-82` no longer blocked; `PRO-83` still blocked
  on it but now unblockable).

## [2026-08-20] decision | PRO-83 (key/secret rotation) follows PRO-82's policy
- Discussed with msilva: `PRO-83` bundles two secrets — the Airtable PAT the
  proxy holds, and the per-app keys it issues (the `PRO-82` side). Since
  `PRO-82` settled on manual env-edit + redeploy with no self-serve layer,
  any rotation strategy today is bounded to the same manual mechanism —
  generate, edit env, redeploy, revoke/replace old value.
- **msilva's call: yes, same policy** — manual rotation for both secrets, no
  tooling built now, revisit once real DB-backed storage exists. Not run past
  Luís, on the reasoning that this is applying an already-settled precedent
  (not a fresh architectural fork), which the
  [[2026-08-18 Bring options to Luís before deciding, communicate async and often]]
  norm already scopes to
  "real alternatives," not every micro-choice.
- Noted in passing: `PRO-83` was overdue (`dueDate` 2026-07-31); msilva to
  handle the Linear-side status himself.
- Updated: [[Airtable Proxy]] (auth epic's tail note), `index.md`.

## [2026-08-20] ingest | Fabio Akita — Harness, Loop and Graph Engineering are bullshit
- Read `raw/Clippings/Hot take Harness, Loop Engineering, Graph Engineering
  são Bullshit.md` in full (blog post, 2026-08-18, pt-BR).
- Discussed takeaways with msilva before writing, per the schema: agreed to
  register the piece as a counterpoint against [[Agent Flow]] (not reopen any
  decision), and separately discussed the structural parallel between
  Akita's **ai-memory** tool and this vault's own CLAUDE.md-governed
  wiki-over-spec approach. Conclusion on that discussion: worth recording as
  an open question — should this vault ever also ingest raw coding-tool
  session transcripts, the way ai-memory does? — left explicitly undecided,
  not acted on. Any change to what this vault ingests is a `CLAUDE.md` schema
  proposal, not a page-level decision.
- New: [[Fabio Akita - Harness, Loop and Graph Engineering are bullshit]] —
  summary, key claims (harness choice matters for cost more than quality;
  compounding-failure math against multi-agent orchestration, corroborated by
  Cognition/Anthropic/a Berkeley study; spec-as-source-of-truth critique
  paralleling UML/MDA; his own Agile-Vibe-Coding practice; the ai-memory
  parallel), open questions.
- Updated: [[Agent Flow]] (counterpoint callout on orchestration depth and
  A7's PRD-first output contract, cross-referenced against
  [[Gabriel Packer - DAG-driven agent orchestration]]'s narrower practice),
  [[Claude Agent SDK]] (harness choice as a cost decision, not an
  architecture one), `index.md` (Sources, Agent Flow and Claude Agent SDK
  entries).
- Not folded into any decision — registered as a counterpoint to weigh,
  per msilva's explicit direction.

## [2026-08-20] refactor | render the Fluxo Agêntico diagram as Mermaid
- msilva asked for the 14-agent architecture diagram to be easy to access in
  the wiki. It previously existed only as an SVG inside
  `raw/fluxo_agentico_ajustado (2).html` and a rough ASCII sketch on
  [[Fluxo Agêntico diagram]].
- Re-read the raw SVG's actual coordinates and edges directly (not just the
  page's prior summary) to render it faithfully: A5→A3 feedback loop,
  A5→A10/A11/A12 context feed, A10↔A11↔A12 collaboration, A10/A11/A12→A9,
  A13→A1 context-back-to-receptor, and A6 Curator's near-universal (faint,
  low-opacity in the original) connections to every other agent.
- Updated: [[Fluxo Agêntico diagram]] (ASCII sketch replaced with a
  Mermaid flowchart, color-classed to match the original SVG's node
  groupings), `index.md`.
- **Follow-up, same day**: msilva reported the render overflowing. Shrunk it —
  shortened node labels to `id + name` (role text stays in the table, not
  duplicated), added a Mermaid `init` directive for tighter spacing/font, and
  pruned A6 Curator's edges from all nine agents down to three representative
  ones. That pruning matters for more than size: the original SVG draws those
  nine lines at ~0.1 opacity — decoration meaning "everything feeds the
  memory hub," not nine equally load-bearing connections — so drawing all
  nine at full weight had overstated them, independent of the overflow issue.

## [2026-08-20] refactor | bring the notebook in as a git-ignored, schema-exempt folder

msilva had started a separate, deliberately ungoverned Obsidian vault at
`Documents\notes` for loose Livemode-work-related thoughts (this session
named it **notebook**), kept outside this repo so it would never be indexed
or maintained by me. He asked to move it inside `work/` for the convenience
of one Obsidian window, without giving up that separation.

- Moved: `Documents\notes` → `work\notebook` (contents untouched —
  `.obsidian/` config and `Fluxo agêntico.md`).
- `.gitignore`: added `notebook/` — its contents are never tracked.
- `CLAUDE.md`: added `notebook/` as a fifth root exemption alongside
  `CLAUDE.md`/`AGENTS.md`/`index.md`/`log.md` — no frontmatter, no indexing,
  no linking from wiki pages, read only on explicit request, never edited or
  reorganized by me. Treated like `raw/` in spirit (hands off) but not a
  source to ingest.
- `index.md`: not updated — the folder is explicitly exempt from indexing,
  same as the four other root files.

## [2026-08-20] ingest | primary sources behind Akita's anti-orchestration citations

Akita's post ([[Fabio Akita - Harness, Loop and Graph Engineering are bullshit]])
cited Cognition's "Don't Build Multi-Agents" and Anthropic's "How we built
our multi-agent research system" secondhand, for their caveats only. msilva
asked for both ingested directly.

- Read `raw/Clippings/Don't Build Multi-Agents.md` in full (Walden Yan,
  Cognition, 2025-06-12). New: [[Don't Build Multi-Agents]] — two context-
  engineering principles (share full agent traces; actions carry implicit
  decisions that conflict in parallel), the Flappy Bird worked example, and
  the Claude Code subagent data point (June 2025: never parallel to the main
  agent, scoped to Q&A only).
- `raw/Clippings/How we built our multi-agent research system.md` turned out
  to contain only frontmatter and a title — the clipping never captured the
  body. Fetched the live page instead
  (https://www.anthropic.com/engineering/multi-agent-research-system) via
  WebFetch, 2026-08-20. New: [[How we built our multi-agent research system]] —
  flagged inline that its content is sourced from a live fetch, not the raw
  clipping.
- **Correction to the wiki's own framing, not just new content**: reading
  Anthropic's post directly shows Akita's citation was selective — that
  system beat single-agent Opus 4 by **90.2%** on their eval; the post is a
  build report with caveats, not a warning-only piece. The real claim in
  both primary sources is a **fit test** (parallel/independent/high-value
  work vs. shared-context/interdependent work, most coding), not a blanket
  verdict against multi-agent.
- **Sharpened the counterpoint against [[Agent Flow]]**, checked against
  [[Fluxo Agêntico diagram]]'s actual edges rather than the verbal
  description: A10↔A11↔A12 are bidirectional, A5→A3 is a direct feedback
  loop, every agent feeds A6 Curator (a shared-context hub), and A7→A8→A9
  runs on one shared upfront PRD — none of this is the independent-parallel
  shape either source calls a good fit. The one candidate exception (A3/A9's
  on-demand sub-agents, if genuinely independent) is an open question, not
  settled by the current spec.
- Updated: [[Agent Flow]] (new callout sharpening and partially complicating
  the existing Akita counterpoint), [[Claude Agent SDK]] (Claude Code
  subagent data point, corroborating Luís's harness-scope framing a year
  early), [[Fabio Akita - Harness, Loop and Graph Engineering are bullshit]]
  (added the two missing URLs plus the Berkeley study link, flagged the
  selective-citation correction), `index.md`.

## [2026-08-20] lint | Eleventh health check
- Scoped to the 12 files changed since the tenth lint (`d8a0850`), plus the
  usual whole-vault mechanical sweep. Reported before changing anything.
- **Mechanical checks, whole vault**: zero orphans (besides the four
  schema-exempt infra pages), one known/accepted dead-end
  ([[Zed Cheatsheet]]), frontmatter complete everywhere, nothing near the
  30-day staleness threshold, zero outstanding `[!msilva]` callouts. Zero new
  broken wikilinks beyond one real finding below — the rest of the regex hits
  are the same known false positives as the tenth lint (line-wrapped links
  resolving fine, and literal `[[Page]]`/`[[people/]]` example text in
  `CLAUDE.md`/`log.md`).
- **Read the 12 changed files for contradictions.** Three real findings, not
  yet fixed:
  1. **Stale claim, not yet corrected**:
     [[2026-08-18 Proxy first, defer LiveScript-side SDK changes]] (still
     `updated: 2026-08-19`) lists
     `PRO-82` under "What this blocks," but `PRO-82` was resolved the next day
     — recorded correctly on [[Airtable Proxy]] and in this log. `index.md`'s
     Decisions-section summary of this same page repeats the stale "Blocks
     `PRO-76` and `PRO-82`" line.
  2. **Wikilink to a non-page**: the same decision page links
     `[[Proxy em produção validado c/ LiveScript]]` — a Linear project name,
     referenced everywhere else in the vault as plain text or a Linear URL,
     not a wiki entity with its own page. The one `[[...]]` instance is an
     outlier, not an intentional to-do marker for a page that should exist.
  3. **Citation byte-mismatch**: [[Don't Build Multi-Agents]]'s `source:`
     field and the wiki page's own filename use a straight apostrophe, but
     the real raw file (`raw/Clippings/Don't Build Multi-Agents.md`) uses a
     curly right single quote (U+2019) — confirmed by inspecting the raw
     filename's bytes. The citation doesn't exactly match the file it points
     at.
- **Raw-layer anomaly, not a wiki defect**: `raw/Clippings/How we built our
  multi-agent research
  system.md` — the file [[How we built our multi-agent research system]] cites as its `source:` — no longer exists in `raw/`.
  It was there and empty (frontmatter + title only) during the 2026-08-20
  ingest; something removed it since. `raw/` is off-limits to touch or
  investigate further on my own initiative — flagged for msilva, not acted
  on. The page's own content is unaffected since it was written from a live
  WebFetch, already flagged inline as such.
- Not done (at the time of the report): none of the three wiki-side findings
  fixed yet, per the report-before-changing rule. Also not re-verified:
  [[Agent Flow]] and [[Airtable Proxy]]'s prior history (30+ and 25+ commits
  respectively) — only the diffs since the tenth lint were read in full,
  consistent with the ninth/tenth lints' own scoping choice.

## [2026-08-20] refactor | Lint fixes — stale PRO-82 claim, stray wikilink, citation byte-mismatch
- msilva asked for the three findings from the eleventh lint fixed.
- **[[2026-08-18 Proxy first, defer LiveScript-side SDK changes]]**: struck
  through the `PRO-82` line under "What this blocks" and added a visible
  **Resolved 2026-08-20** correction pointing at Luís's actual decision and
  [[Airtable Proxy]] — `PRO-76` remains genuinely open, `PRO-82` no longer
  blocked by this scope rule. The stray
  `[[Proxy em produção validado c/ LiveScript]]` wikilink (a Linear project
  name, not a wiki entity) changed to
  plain quoted text, matching how it's written everywhere else in the vault.
  `updated:` bumped to 2026-08-20.
- **`index.md`**: the Decisions-section line for the same page rewritten to
  drop the stale "Blocks `PRO-76` and `PRO-82`" and state the current split —
  `PRO-76` still blocks, `PRO-82` resolved. `updated:` bumped to 2026-08-20.
- **[[Don't Build Multi-Agents]]**: `source:` frontmatter field corrected to
  use the real raw filename's curly right single quote (U+2019) instead of a
  straight apostrophe — confirmed byte-for-byte against
  `raw/Clippings/Don't Build Multi-Agents.md`. The wiki page's own filename
  and title are unaffected — wiki naming is Title Case/readable by
  convention, independent of the raw file's exact characters; only the
  citation pointer needed to match exactly.
- Not touched: the missing-raw-file anomaly on
  [[How we built our multi-agent research system]] — still flagged for
  msilva, not a wiki-side
  fix.

## [2026-08-20] ingest | 1:1 Matheus - Gabrielle (2026-08-20)
- Source: `raw/1_1 Matheus _ Gabrielle - 2026_08_20 15_17 GMT-03_00 -
  Anotações do Gemini.md`. Machine transcription, attribution fully collapsed
  onto "Gabrielle Ferreira" — worse than prior 1:1s, but content reads as a
  genuine back-and-forth check-in rather than one continuous voice; turns
  inferred from phrasing.
- Discussed with msilva before writing: confirmed "Ias" (transcription
  artifact) is Yasmin Macedo, getting more of Luís's time tied to Farol
  GCP/deploy ramp-up; asked to keep the personal/emotional content (feeling
  timid, adjusting to in-person work, comparisons to peers) lighter than the
  established candor precedent for prior 1:1s — written accordingly, kept to
  neutral, professionally-relevant framing.
- New: `meetings/2026-08-20 1-1 Matheus - Gabrielle.md`.
- Updated: `projects/Agent Flow.md` (msilva's own reconsideration of the
  14-agent diagram's shape, reinforcing the existing Akita counterpoint),
  `people/Gabrielle Ferreira.md` (leave detail refined), `people/Carolina
  Bezerra.md` (looped into Agent Flow conversations, weekly check-in),
  `people/Yasmin Macedo.md` (getting more of Luís's time), `index.md`.
- No new decisions — `PRO-94` (Pulumi language) confirmed still open, gated
  on Luís, who was sick Tue–Thu this week.

## [2026-08-20] decision | Pulumi IaC language: Go, aligned with Luís
- `PRO-94` resolved same day as the above 1:1 note (which had it still open,
  gated on Luís): msilva aligned with Luís on **Go**, matching msilva's
  stated lean (toolchain/CI consistency with the proxy).
- Updated: `decisions/2026-08-18 Bring options to Luís before deciding,
  communicate async and often.md` (Applied since — PRO-94 bullet resolved),
  `projects/Airtable Proxy.md` (open question resolved).

## [2026-08-20] ingest | 1:1 Matheus - Luís (2026-08-20)
- Source: `raw/Matheus _ Luis - 2026_08_20 16_55 GMT-03_00 - Anotações do
  Gemini.md`. Machine transcription, attribution fully collapsed onto
  "Matheus Oliveira da Silva" for every turn — same failure mode as the
  same-day Gabrielle transcript. Turns inferred from phrasing; attribution
  confirmed directly with msilva before writing (Luís = coaching/discovery
  feedback voice, msilva = the agir/informar analysis and memory-structure
  questions).
- New: `meetings/2026-08-20 1-1 Matheus - Luís.md`.
- Updated: `projects/Agent Flow.md` (new **agir vs. informar** heuristic for
  agent-vs-skill classification; A4 Teacher's status as a standalone agent
  reopened; Luís's same-day, independent reinforcement of msilva's own
  14-agent-diagram doubts), `people/Luís Fernandez.md` (agents-as-colleagues
  framing, discovery-first push), `index.md`.
- No decisions made this call — coaching and framework-building only. Two
  open threads for msilva to chase directly: which two of the 14 agents
  Luís considers redundant (not named in the transcript), and how much of
  this Gabrielle already independently agrees with.
- Also found and fixed while cross-checking: the 16:55 meeting page above had
  never been added to `index.md` (an un-indexed page from that session) —
  added below.

## [2026-08-20] ingest | Fluxo Agêntico diagram walkthrough with Luís
- Source: `raw/Luis _ Matheus - 2026_08_20 18_22 GMT-03_00 - Anotações do
  Gemini.md`. A second, later Luís call the same day (18:22, vs. the 16:55
  coaching call above) — the actual per-agent walkthrough of the 14-agent
  diagram, msilva running the same exercise he'd already run with Gabrielle
  on 2026-08-19. Machine transcription, attribution fully collapsed onto
  msilva except the opening line; turns inferred from phrasing and confirmed
  directly with msilva before writing (seven specific points checked one by
  one: Luís pushed to eliminate A6 as standalone; the later "organize memory
  well" line is about memory-as-infrastructure, not about Curator being
  necessary; A3 and A9 are literally the same agent, not merely similar; the
  A8+A9≈Claude Code read; the actor→input→output working-method shift;
  Luís's LangGraph-vs-Claude experiment task; and the third-voice read on
  Gabrielle's Portfolio-first pain).
- New: `meetings/2026-08-20 Fluxo Agêntico diagram walkthrough with Luís.md`.
- Updated: `projects/Agent Flow.md` (A6 Curator resolved as not-a-standalone-
  agent while the underlying memory-organization need stays critical and
  unowned; A3/A9 merge reverses the 2026-08-19 split; A8+A9 collapse toward
  "Claude Code itself"; only A13 fits "transversal intelligence," narrowing
  the A10/A13-merge question toward no; new actor→input→output working
  method, deferring inter-agent graph design; Discovery-vs-PRD-generation
  split added as open; LangGraph-vs-Claude validation experiment and the
  memory-source/per-agent-tooling inventories added as next steps; A4
  Teacher's standalone status gets a second, input/output-based argument for
  survival), `people/Luís Fernandez.md` (the verdict pass, the working
  method, the validation-experiment task), `syntheses/Which agent should be
  built first.md` and `syntheses/Comparing the first-agent candidates.md`
  (Gabrielle's own stated pain as a third independent voice for A10+A14 over
  A1+A2 — not yet folded into either page's formal recommendation), `index.md`.
- No new decisions on which agent to build first — msilva's own position
  (A1+A2) stands, now against three independently-arrived-at voices (Carol,
  msilva's own Pain #1, Gabrielle) favoring A10 Portfolio + A14 PM Agent.

## [2026-08-21] refactor | purge leaked secrets from git history, first push to remote
- msilva asked to push the vault to `git@github.com:msilva-sys/wiki.git`
  (previously local-only). No remote had been configured yet.
- The only SSH key on this machine authenticated as the `tech-livemode` GitHub
  account; the target repo belongs to the separate personal `msilva-sys`
  account. Generated a dedicated keypair, added a `github-personal` host alias
  in `~/.ssh/config`, msilva added the public key to `msilva-sys`'s GitHub
  account, remote re-pointed at the alias.
- First push attempt was rejected by **GitHub push protection**: an Airtable
  PAT was live in two commits. This vault's own `systems/Proxy Environments.md`
  had already flagged this exact gap on 2026-08-17 (redaction landed in the
  working tree; a history purge was attempted, blocked by a permission layer,
  and never completed) — the push attempt is what finally forced it.
- Scoped the exposure: real secrets existed only in the two root commits
  (`Snapshot: vault before LLM-wiki setup`, `LLM-wiki setup — schema, index,
  log, folder structure`) — five values total: Airtable PAT, Firebase
  service-account private key, LogRocket API key, Bugsnag server key,
  integration API key. Every commit after the 2026-08-17 redaction was clean.
  (An initial grep sweep over-counted ~70 "hits" — a false positive from a
  later commit's danger-callout quoting the grep pattern as documentation.)
- Used `git filter-branch --tree-filter` (built into git; no external tool
  install) to redact the five values at those two commits only, preserving all
  96 commits' messages and dates. Verified zero matches for the actual secret
  values across `git rev-list --all` after deleting the `refs/original/*`
  safety refs filter-branch leaves behind and running `git gc --prune=now`.
  Pushed the cleaned history; push succeeded.
- Updated: `systems/Proxy Environments.md` (danger callout rewritten from
  "not resolved" to "purge completed 2026-08-21," corrected the credential
  count from three to five, kept the rotation task open).
- **Open, msilva's to perform: rotate all five credentials.** They sat in
  plaintext on disk since 2026-08-11; the git purge does not undo that
  exposure window regardless of whether the push protection would have caught
  it. Treat all five as potentially compromised.

## [2026-08-21] synthesis | Fluxo Agêntico convergences published to Linear
- msilva asked to get the key points from
  [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]] into Linear so
  the team can access them, without going through the wiki.
- Found the existing Linear structure first rather than assuming one: team
  **PRO** (Projetos-livemode), project **Fluxo Agêntico** (under initiative
  *Fluxo agêntico*), which already carries two Documents (the architecture
  diagram, the project instruction). Matched that pattern rather than
  creating an issue.
- Drafted the content as an HTML artifact first for review — msilva's
  request mid-task — then two rounds of correction before publishing:
  1. Standing global convention (never name a colleague in Linear-visible
     text) does **not** apply here — msilva explicitly said Luís can be
     named, and each verdict is attributed to him directly.
  2. msilva flagged the framing as reading too much like a settled
     spec/PRD. Retitled the doc from "Decisões de arquitetura" to
     **"Convergências da revisão dos 14 agentes"**, renamed the section
     from "Decisões" to "O que convergimos," and added an explicit line
     that the document is not a spec or PRD and does not lock the
     architecture.
- Published: Linear document
  [Convergências da revisão dos 14 agentes (2026-08-20)](https://linear.app/projetos-livemode/document/convergencias-da-revisao-dos-14-agentes-2026-08-20-26cc437061a9)
  under project Fluxo Agêntico. Seven points carried over: A1+A2 merge,
  A6 not standalone (memory-as-infra still critical), A3=A9, A8+A9≈Claude
  Code, only A13 is transversal, actor→input→output working method,
  default-through-classifier. Plus next steps (LangGraph vs. Claude
  experiment, memory-source inventory, per-agent tooling) and two open
  questions.
- Nothing changed on the wiki page itself — this operation only pushed
  existing wiki content outward to Linear.

## [2026-08-21] query | Harness framing for A10-A13, missed on first extraction
- msilva asked what Luís said about the transversal-intelligences agents
  being "skills or steps on a CI/CD" — no literal CI/CD anywhere in the
  vault or the raw transcript, but re-reading
  `raw/Luis _ Matheus - 2026_08_20 18_22 GMT-03_00 - Anotações do Gemini.md`
  in full (160 lines, not fully covered by the first extraction) surfaced a
  closer match at 00:34:34: Luís calls A13 (dedup) and A12 (data gov) a
  **"harness"** — a rule-enforcement/guardrail layer, closer to an automated
  gate than to something that reasons.
- Updated: [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]] (new
  Facts-stated bullet and quote); [[Agent Flow]] (harness framing added under
  the existing "only A13 is transversal" callout, as the mechanism behind
  that split, not a new decision).

## [2026-08-21] synthesis | Linear doc restructured as a per-agent walkthrough
- msilva asked for the Linear document (from the 2026-08-21 synthesis entry
  above) to be restructured: instead of a flat list of seven convergence
  points, walk through **every one of the 14 agents**, matching how the
  actual 2026-08-20 conversation with Luís went — agent by agent, same as
  he'd already done with Gabrielle.
- Rewrote the Linear document in full (same id/URL, title unchanged —
  "Convergências da revisão dos 14 agentes" still fits a per-agent record):
  one section per agent A1–A14, each stating what it is and what the
  conversation actually covered for it — including points that don't
  resolve to a clean verdict (A3's non-code scope, A5's auto-trigger
  question, A7-vs-PRD-generation split) rather than only the seven that
  landed as firm calls.
- Folded in the "harness" detail from the entry above under A12/A13,
  per msilva's confirmation to add it to the Linear doc too.
- Kept the not-a-spec/PRD framing and the "O que convergimos"-style caveat
  from the previous version; nothing on the wiki page itself changed by
  this operation beyond what the entry above already recorded.

## [2026-08-21] synthesis | Same treatment for the Gabrielle diagram walkthrough
- msilva asked for the same per-agent Linear treatment for
  [[2026-08-19 1-1 Matheus - Gabrielle]] (the earlier full 14-agent
  walkthrough, done with Gabrielle before the Luís one). Reviewed the draft
  with him in chat first, same as the Luís version.
- Flagged two real differences before drafting, both confirmed with msilva:
  1. This meeting is thinking-out-loud, not a decision meeting — the wiki
     page itself says so explicitly. No verdicts to report the way the Luís
     doc reports verdicts.
  2. Attribution in this transcript is **fully** collapsed (unlike the Luís
     one, which was partial and confirmed with msilva afterward) — the wiki
     page already flags any specific claim about what Gabrielle thinks as
     unconfirmed. msilva chose to name her the same way as Luís anyway; the
     doc carries an explicit source note saying attributions to her follow
     msilva's own read, not a confirmed quote.
  3. A4 Teacher was not actually discussed in this meeting — msilva starts
     to mention it and self-corrects mid-sentence to talk about A3 instead.
     Recorded as "not discussed" rather than inventing content for it.
- Published: Linear document
  [Passagem pelos 14 agentes com Gabrielle (2026-08-19)](https://linear.app/projetos-livemode/document/passagem-pelos-14-agentes-com-gabrielle-2026-08-19-177b8945bb1a),
  project Fluxo Agêntico. Per msilva's request, kept only the per-agent
  sections (A1–A14) — dropped the standalone "which agent first" and "open
  questions" roll-up sections that the review draft had, though open
  questions specific to one agent's own discussion stayed inline under that
  agent.
- Nothing changed on the wiki page itself — same as the Luís operation, this
  only pushed existing wiki content outward to Linear.

## [2026-08-21] ingest | Agent Harness Template (Luís, Slack message)
- msilva pasted a Slack message from Luís proposing a generic agent spec:
  Trigger (Human|Machine) + Trigger Channel → Input → Harness (Soul.md,
  Skills, Tools, MCP) → Output. No `raw/` file — pasted directly into the
  session, not a transcript or document.
- Discussed with msilva first (per the ingest procedure) before writing:
  flagged that it refines the actor→input→output method from
  [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]], and that it
  gives "harness" — used twice before in different senses (project-harness
  scope for dev subagents on [[2026-08-19 1-1 Matheus - Luís]]; A12/A13 as a
  rule-enforcement harness on the 2026-08-20 walkthrough) — one consistent
  meaning for the first time.
- New: [[Agent Harness Template]] (status `draft` — a proposed template, not
  yet validated against the 14-agent list). Includes msilva's own candidate
  synthesis (flagged as unconfirmed) that A12/A13 being called "harness"
  rather than "agent" may mean they run on Skills+Tools with no real
  Soul.md — consistent with the agir/informar heuristic.
- Updated: [[Agent Flow]] (linked under the actor→input→output working
  method); `index.md`.

## [2026-08-21] refactor | add README.md, amend schema
- Now that the vault is pushed to a real GitHub remote, added a `README.md`
  landing page (points to `CLAUDE.md` and `index.md`, notes raw/ lives outside
  the repo).
- Amended `CLAUDE.md`'s root-layout list and frontmatter-exemption clause to
  include `README.md` as infrastructure, rather than letting root drift from
  what the schema documents.

## [2026-08-21] callout | Two `[!msilva]` callouts on Agent Harness Template
- Ran `notes` at session start. Found two unresolved `[!msilva]` callouts on
  [[Agent Harness Template]], added directly in Obsidian after the ingest that
  created the page, not yet referenced here. Discussed both with msilva:
  1. **"Some agents does not need to have this harness (maybe theyre part of
     another agent harness)"** — confirmed: some of the 14 agents may not be
     top-level entries at all, but invoked as a Tool/Skill *inside* a parent
     agent's harness, with no standalone Trigger/Input/Output. This sharpens
     (doesn't just restate) the existing "maybe just a skill" flag on A4
     Teacher and the transversal group. Folded into page prose; opened a
     narrower open question — which agents nest, and into whose harness —
     since msilva's answer resolves the general case but not the specific
     mapping.
  2. **"Is Trigger Channel meant to replace or sit alongside the four entry
     channels? / No"** — confirmed as "sits alongside": Trigger Channel is a
     separate axis from [[Agent Flow]]'s four entry channels, both coexist.
     Folded into page prose as settled, no follow-up question needed.
- Both callouts deleted from the page after folding.

## [2026-08-21] decision | Private Airtable Proxy infrastructure behind VPN
- Discussed the IaC shape with msilva before writing. Settled production access
  as private at `https://proxy.livemode.com`, reached through the corporate VPN,
  GCP VPC, private DNS, a regional internal HTTPS load balancer/serverless NEG,
  and Cloud Run with `internal` ingress.
- Settled the first-phase trust model: app-id in the URL path selects the PAT,
  base allow-list, and telemetry identity but does not authenticate the caller;
  network reachability is the initial gate. A separate app key is explicitly a
  future layer, while the VPN boundary remains.
- New: [[2026-08-21 Deploy Airtable Proxy privately behind VPN]] — includes the
  request path, split-horizon DNS/TLS boundary, Pulumi vs. central-infra
  ownership, secrets, egress, future app-key phase, and pre-code open inputs.
- Reconciled [[2026-08-19 Identify proxy apps by URL path, not header]] and
  [[Airtable Proxy]] with repo ground truth: path routing is no longer pending;
  it shipped in `8e4297b` and was hardened in `bf5e681`/`12d1423`.
- Updated: `index.md` (project timeline + both decision entries).

## [2026-08-24] refactor | correct proxy domain TLD to .space
- msilva, in chat: "todos os nossos domínios terminam em *.livemode.space,
  exemplo: proxy.livemode.space." Several pages had recorded the proxy's
  domain as `proxy.livemode.com` — wrong TLD, not a typo caught earlier.
  [[Orca (CDE)]] and [[Orca Next Version]] already had it right
  (`cde.livemode.space` / `orca.livemode.space`), as did the 2026-08-10
  onboarding meeting note's illustrative `airtable.livemode.space` — so this
  was an inconsistency between pages, not a vault-wide error.
- Corrected `proxy.livemode.com` -> `proxy.livemode.space` (and the bare
  `livemode.com` DNS-zone reference) in: `index.md`,
  [[2026-08-19 Identify proxy apps by URL path, not header]],
  [[2026-08-21 Deploy Airtable Proxy privately behind VPN]] (incl. its alias
  and the still-open DNS-zone-ownership line), [[Airtable Proxy]] (5
  occurrences), and the superseded synthesis
  [[How LiveScript sends the proxy X-App-Id header]].
- Left `log.md`'s own prior entries (2026-08-19, 2026-08-21) unchanged — they
  quote what was written at the time, and this log is append-only.
  `systems/Proxy Environments.md`'s `livemode.com` hits are email addresses
  (`CHANGE_HISTORY_ADMIN_EMAILS`), unrelated to the service domain, not
  touched.
- Updated: `index.md`.

## [2026-08-24] ingest | Fluxo Agêntico diagram v0 (earlier PNG render)
- Read `sources/fluxo agêntico diagrama 0.png` in full (resized earlier this
  session, 2050x2450 -> 643x768, at msilva's request, purely for on-screen
  display — no content change).
- Compared node-by-node against the already-ingested
  [[Fluxo Agêntico diagram]] (from `raw/fluxo_agentico_ajustado (2).html`).
  Found no structural or content differences — same 14 agents, roles, three
  branches, four entry channels, colors, and both named dashed context-edges.
- Discussed with msilva before writing: confirmed this PNG is an **earlier**
  version of the already-ingested HTML source, not an independent or later
  one, and confirmed the two extra side-annotation labels visible in this
  render (`Desenvolvimento` next to A8, `Sub-agentes` next to A9) are real
  and should be folded into the existing page rather than duplicated.
- New: `sources/Fluxo Agêntico diagram v0.md` — provenance record, flags that
  the underlying PNG is filed at `sources/` rather than `raw/` (not moved,
  per the rule against touching the raw layer on my own initiative).
- Updated: `sources/Fluxo Agêntico diagram.md` (table gained the two missing
  side-labels, callout documenting why), `index.md`.

## [2026-08-24] refactor | drop the v0 source page, fold into the main diagram page
- msilva: "não há necessidade desse v0" — the separate provenance page from
  the entry above was unwarranted overhead for a render with no structural
  differences from [[Fluxo Agêntico diagram]].
- Deleted: `sources/Fluxo Agêntico diagram v0.md`.
- The actual finding survives — the "Desenvolvimento"/"Sub-agentes" labels
  stay in [[Fluxo Agêntico diagram]]'s table — only the separate-page
  treatment is retracted. Reworded that page's callout and `index.md`'s
  entry to cite `sources/fluxo agêntico diagrama 0.png` directly instead of
  a wikilink to the now-deleted page.
- Updated: `sources/Fluxo Agêntico diagram.md`, `index.md`.

## [2026-08-24] refactor | Schema: wiki content converts to pt-BR
- msilva: "gostaria de modificar a wiki para ptBR, mantendo só os jargões e
  expressões tech em inglês" — added an **Idioma** section to `CLAUDE.md`.
- New content (page prose, `index.md` catalog lines, `log.md` entries) is
  pt-BR from now on. English stays only for technical jargon/proper nouns
  (system names, frontmatter keys/values, filenames, wikilink targets, code
  blocks) and for verbatim quotes originally spoken in English.
- `CLAUDE.md` / `AGENTS.md` / `README.md` stay in English — agent-operation
  docs, not vault content.
- Migration is gradual, not a mass rewrite: existing English pages convert
  to pt-BR prose only when next touched for another reason. `log.md`'s past
  entries are never rewritten (append-only); only new ones follow pt-BR.
- Updated: `CLAUDE.md`.

## [2026-08-24] lint | Décimo segundo health check

- Escopo: os 20 arquivos de conteúdo alterados desde o último lint (commit
  `65c6a69`), lidos por dois agentes em paralelo, mais a varredura mecânica
  de sempre no vault inteiro.
- **Mecânico, vault inteiro**: 0 órfãs, 1 dead-end conhecido/aceito
  ([[Zed Cheatsheet]]), 0 páginas `status: active` estagnadas (a mais antiga
  tem 13 dias), 0 callouts `[!msilva]` pendentes, 0 wikilinks quebrados
  novos — os hits de regex restantes são os mesmos falsos-positivos já
  documentados no 9º/11º lints (`log.md` citando literalmente suas próprias
  entradas passadas; `[[Page]]`/`[[people/]]` como exemplos do próprio
  schema).
- **Achado confirmado, sem mudança**: `raw/Clippings/How we built our
  multi-agent research system.md` continua ausente — já flagado no 11º
  lint, já documentado inline em
  [[How we built our multi-agent research system]].
- **Duas fontes em `raw/Clippings/` sem página em `sources/`**: `Harness
  engineering for coding agent users.md` (Böckeler/Martin Fowler) e `How to
  Build a Custom Agent Harness.md` (Runkle/LangChain), ambas capturadas
  2026-08-21, mesmo tema (harness).
- **Contradições reais, não corrigidas ainda** (quatro, relatadas a
  msilva antes de qualquer mudança):
  1. [[Proxy Environments]] ainda descrevia o patch de header `X-App-Id`
     como implantado e necessário — foi revertido 2026-08-18 e toda a
     abordagem por header foi substituída por roteamento via path
     ([[2026-08-19 Identify proxy apps by URL path, not header]]).
  2. [[How LiveScript sends the proxy X-App-Id header]] tinha um banner
     dizendo "Not yet implemented", mas a identificação por path já estava
     implementada e endurecida (commits de 2026-08-20/21).
  3. [[2026-08-18 Bring options to Luís before deciding, communicate async and often]]
     dizia que a decisão do SDK patch estava "aberta para revisão" — na
     verdade foi extinta no dia seguinte pela decisão de path, não apenas
     reaberta.
  4. [[Agent Flow]] tinha contradição interna e cross-page sobre o status da
     fusão A1+A2: "Open questions" tratava como posição não resolvida,
     enquanto outro trecho da mesma página já tratava como fundida, e
     [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]] já
     registrava isso como decisão reconfirmada por Luís. [[Luís Fernandez]]
     também omitia essa fusão na lista das outras da mesma reunião.
- Não corrigido por decisão consciente: pergunta em aberto de
  [[2026-08-20 1-1 Matheus - Luís]] respondida 90 min depois na reunião
  seguinte — tratado como aceitável por serem notas de reunião (fotografia
  no tempo), não uma contradição a corrigir.

## [2026-08-24] refactor | Correção dos quatro achados do 12º lint

- msilva pediu para aplicar os quatro achados de contradição do lint acima.
- **[[Proxy Environments]]**: reescrito o callout "Uncommenting alone is not
  enough" para registrar a linha do tempo completa — header shipado
  2026-08-17, revertido 2026-08-18, todo o approach substituído por path em
  2026-08-19 — em vez de descrever o header como solução atual.
- **[[How LiveScript sends the proxy X-App-Id header]]**: banner corrigido
  de "Not yet implemented" para "Implemented 2026-08-20/21", citando os
  commits que endureceram o roteamento por path.
- **[[2026-08-18 Bring options to Luís before deciding, communicate async and often]]**:
  frase sobre a decisão do SDK patch estar "aberta para revisão" reescrita
  para deixar claro que ela foi extinta no dia seguinte, não apenas
  reaberta.
- **[[Agent Flow]]**: "Is A1 + A2 one agent or two?" riscado e marcado como
  fundido/reconfirmado 2026-08-20, citando a fala de Luís
  ("Para mim eles são a mesma coisa"). **[[Luís Fernandez]]**: adicionada a
  fusão A1+A2 à lista de vereditos da mesma reunião, que antes só citava
  A6/A3-A9/A8-A9/transversais.
- Updated: `systems/Proxy Environments.md`,
  `syntheses/How LiveScript sends the proxy X-App-Id header.md`,
  `decisions/2026-08-18 Bring options to Luís before deciding, communicate async and often.md`,
  `projects/Agent Flow.md`, `people/Luís Fernandez.md`.

## [2026-08-24] ingest | Duas fontes externas sobre harness (Böckeler, LangChain)

- Lidas em full as duas clippings flagadas pelo lint acima, mesmo lote
  (`raw/Clippings/`, capturadas 2026-08-21), ambas sobre harness de agentes.
- New: [[Harness engineering for coding agent users]] — modelo mental de
  Böckeler/Martin Fowler (guias/sensores × computacional/inferencial; três
  categorias de harness, sendo "behaviour" a mais difícil). Complementa,
  não repete, o [[Agent Harness Template]] de Luís — eixo de ciclo de
  controle, não de composição.
- New: [[How to Build a Custom Agent Harness]] — guia prático de
  `create_agent`/middleware da LangChain (Runkle). `HumanInTheLoopMiddleware`
  e `SubAgentMiddleware` mapeiam diretamente em duas perguntas em aberto do
  [[Agent Flow]]: onde ficam os gates humanos, e como A3/A9 criam
  sub-agentes sob demanda.
- Updated: [[Agent Harness Template]] (nova seção citando as duas fontes),
  `index.md`.

## [2026-08-24] decision | manage Airtable Proxy secrets in the codebase before Secret Manager
- During the `PRO-91` implementation session (Pulumi program for Cloud Run +
  Secret Manager), msilva relayed a call from Luís: `PROXY_APPS` stays
  managed as a Pulumi secret config value for now, wired straight into the
  Cloud Run env var, rather than moving to GCP Secret Manager. Secret
  Manager remains the eventual target, just deferred, not dropped.
- No transcript exists for the source conversation — same gap already
  flagged 2026-08-18 for an earlier, separate Luís/Secret-Manager
  conversation that was also never ingested. Flagged again here rather than
  silently treated as equivalent to a wiki-sourced decision.
- New: [[2026-08-24 Manage Airtable Proxy secrets in the codebase before Secret Manager]].
- Updated: [[2026-08-21 Deploy Airtable Proxy privately behind VPN]] (inline
  correction under "Pulumi ownership" and "Secrets" — Secret Manager
  resources deferred; "still open" list item on secret-delivery procedure
  marked settled for this phase); [[Airtable Proxy]] (PRO-91 coded —
  `infra/pulumi/`: API enablement, Artifact Registry repo, runtime service
  account, Cloud Run v2 service; NEG/LB/DNS left for a later `PRO-90`
  sibling); `index.md`.

## [2026-08-24] refactor | traduzir o prep de discovery com a Carol para pt-BR
- msilva pediu a tradução do meeting prep da Carol para pt-BR, seguindo a
  convenção "Idioma" decidida em 2026-08-24 no `CLAUDE.md`. Página tocada
  pela primeira vez desde a decisão, então migra nesta mesma passada em vez
  de esperar por outro motivo.
- Atualizado: [[Meeting prep - Agent Flow discovery with Carol - 2026-08-24]]
  — prosa inteira traduzida para pt-BR; frontmatter, wikilinks, nomes de
  agente (A1–A14, Watcher, Curator) e a citação verbatim em português
  (*"a ideia é não ser só o nosso time... a empresa toda"*) mantidos como
  estão, conforme a regra de idioma. Sem mudança de conteúdo ou de estrutura
  — só tradução. `updated:` avançado para 2026-08-24.
- Updated: `index.md` (linha reescrita em pt-BR, nota de tradução
  adicionada).

## [2026-08-24] refactor | explicitar convergências com Luís e Gabi no prep da Carol
- msilva pediu para explicitar, no mesmo prep, pontos já conversados com o
  Luís e a Gabi e onde eles convergem — a doc original (2026-08-19) só
  comparava contra a conversa com a Gabi, e quatro conversas com o Luís
  desde então ([[2026-08-18 1-1 Matheus - Luís]],
  [[2026-08-19 1-1 Matheus - Luís]], [[2026-08-20 1-1 Matheus - Luís]],
  [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]]) tinham
  material direto para os mesmos cinco temas, nunca cruzado com esta doc.
- Sem registro de que a conversa com a Carol já tenha efetivamente
  acontecido — sinalizado explicitamente na própria doc em vez de assumido
  silenciosamente, já que o material acrescentado é cronologicamente
  posterior à data no título da página (2026-08-19).
- Atualizado: [[Meeting prep - Agent Flow discovery with Carol - 2026-08-24]]
  — novo callout e seção "Convergências já mapeadas antes desta conversa";
  coluna extra na tabela de comparação rápida; bloco "Da conversa com o
  Luís" acrescentado em cada uma das quatro seções de tema que tinham
  material correspondente (qual agente primeiro, A6 vs. repositório de
  skills, A10/intranet, minimalismo de contexto — este último já incluía o
  Luís na conversa original, só não estava explícito); checklist final
  ajustada. Principais convergências registradas: (1) dor de visibilidade
  cross-project agora em três vozes independentes — Carol, Luís, e
  Gabrielle relatada pelo Luís — apontando para A10 Portfolio + A14 PM
  Agent; (2) A6 Curator não existe como agente autônomo por ora (veredito
  do Luís), o que muda a pergunta sobre onde termina o repositório de
  skills; (3) instrução direta do Luís para entender o apetite de ritmo da
  Carol antes de desenhar estrutura de memória; (4) A10 confirmado distinto
  de A13 Deduplication.
- Updated: `index.md`.

## [2026-08-24] refactor | reescrever o prep da Carol bem mais enxuto
- msilva: a passada anterior ficou text-heavy demais — meeting preps
  precisam ser mais concisas. Feedback de processo, não específico desta
  doc; guardado em memória para as próximas.
- Reescrito [[Meeting prep - Agent Flow discovery with Carol - 2026-08-24]]
  do zero: os blocos de prosa "Da conversa com a Gabi" / "Da conversa com o
  Luís" repetidos em cada seção de tema foram cortados; todo o conteúdo
  informativo (o que cada um já disse, convergências) agora vive só na
  tabela de comparação, uma linha por tema, três colunas (Gabi/Luís/Carol).
  Perguntas viraram bullets de uma linha em vez de parágrafos. Nenhum fato
  ou convergência removido do conteúdo anterior — só a verbosidade.
- Updated: `index.md` (linha também encurtada).

## [2026-08-24] decision | despriorizar A5 Watcher como candidato a primeiro agente
- msilva: *"o Watcher é só mais um agente. Nós não precisamos focar nele."*
  Perguntei o escopo (só o prep da Carol, também a análise de "qual agente
  primeiro", ou também o design do A5 em si) — resposta: o mais amplo,
  despriorizar o design do A5 em si.
- New: [[2026-08-24 Deprioritize A5 Watcher as first-agent candidate]] —
  registra a decisão; nada do raciocínio técnico é invalidado, só deixa de
  ser prioridade/foco ativo.
- Updated: [[Which agent should be built first]] e
  [[Comparing the first-agent candidates]] (callout no topo apontando para
  a decisão; conteúdo existente sobre A5 preservado como registro
  histórico, não recomendação viva); [[How to implement A5 Watcher]]
  (`status: draft` → `deferred`, callout no topo); [[Agent Flow]] (callout
  no resumo; item aberto "qual agente primeiro" marcado como resolvido
  para A5 especificamente, resto continua aberto);
  [[Meeting prep - Agent Flow discovery with Carol - 2026-08-24]] (linha do
  Watcher/A5 na tabela marcada "se surgir", não item de abertura).
- Updated: `index.md` (entradas de todas as páginas acima).

## [2026-08-24] refactor | reformular o prep da Carol como artefato de reunião
- msilva pediu um formato diferente para o prep: o diagrama dos 14 agentes,
  a descrição de cada um segundo a instrução do projeto, e o que o Luís e a
  Gabi já acharam de cada um — para servir como substrato durante a
  conversa em si, não só como lista de temas a perguntar.
- Reescrito [[Meeting prep - Agent Flow discovery with Carol - 2026-08-24]]
  do zero: diagrama Mermaid copiado de [[Fluxo Agêntico diagram]]; tabela
  de 14 linhas (uma por agente) com descrição resumida de
  [[Fluxo Agêntico project instruction]], coluna "Luís acha" e coluna "Gabi
  acha", cada uma citando a meeting de origem
  ([[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]],
  [[2026-08-19 1-1 Matheus - Gabrielle]], [[2026-08-18 1-1 Matheus - Luís]],
  [[2026-08-19 1-1 Matheus - Luís]]). A tabela por-tema da versão
  anterior foi retirada — a maior parte das perguntas (A6 vs. skills repo,
  A10/intranet, qual agente primeiro) já fica embutida no contexto de cada
  linha da tabela de agentes; sobrou só uma lista curta de "perguntas pra
  levar" no fim. A5/Watcher permanece como uma linha normal, com nota de
  que foi despriorizado em 2026-08-24.
- Updated: `index.md`.

## [2026-08-24] refactor | usar o diagrama original no prep da Carol
- msilva: o diagrama deve ser o original (`sources/fluxo agêntico diagrama
  0.png`), não a recriação em Mermaid da passada anterior.
- Updated: [[Meeting prep - Agent Flow discovery with Carol - 2026-08-24]]
  — bloco Mermaid trocado por embed direto do PNG original
  (`![[fluxo agêntico diagrama 0.png]]`), já usado como fonte por
  [[Fluxo Agêntico diagram]].
- Updated: `index.md`.

## [2026-08-24] refactor | cortar ressalva e perguntas do prep da Carol
- msilva pediu para remover a ressalva de leitura (aviso sobre a
  transcrição da Gabi e sobre a conversa ainda não ter acontecido) e a
  seção "Perguntas pra levar" do prep.
- Updated: [[Meeting prep - Agent Flow discovery with Carol - 2026-08-24]]
  — doc agora é só a introdução de uma linha, o diagrama, e a tabela dos
  14 agentes; fecha com a instrução de fold pós-conversa.
- Updated: `index.md`.

## [2026-08-24] refactor | renomear o prep da Carol pra data real da reunião
- msilva vai se reunir com a Carol hoje (2026-08-24), não em 2026-08-19 —
  a data original era só de quando o prep foi rascunhado, não da reunião.
- Renomeado (git mv): `meetings/Meeting prep - Agent Flow discovery with
  Carol - 2026-08-19.md` -> `meetings/Meeting prep - Agent Flow discovery
  with Carol - 2026-08-24.md`. Título (H1) atualizado junto; `date:
  2026-08-24` adicionado ao frontmatter (antes só tinha `updated:`).
- Updated: todos os wikilinks pro nome antigo em `index.md` e neste log
  (`decisions/2026-08-24 Deprioritize A5 Watcher as first-agent
  candidate.md` também corrigido).

## [2026-08-24] refactor | revisar o schema — eixo entidade/proposição, audiência explícita
- Conversa longa com msilva sobre a estrutura de pastas parecer inflada e
  difusa, especialmente a fronteira `syntheses/` vs `decisions/` vs
  `concepts/` vs `reference/`.
- **Modelo assentado**: duas dimensões, não uma lista plana de pastas.
  **Entidade** (`projects/`, `systems/`, `people/` — âncora estável pra
  algo nomeável, nunca "decidida", só é) vs. **proposição** (`decisions/`,
  `concepts/`, `syntheses/` — uma afirmação, filtrada por teste em ordem:
  alguém se comprometeu com isso? não, mas seria verdade sem dono nem
  momento? não, então é raciocínio ainda em teste). Fora disso, **evidência**
  (`sources/`, `meetings/`) e **fora-do-domínio** (`reference/`, scratch
  pessoal/ferramental).
- `syntheses/` redefinida como bancada de trabalho, não corredor
  obrigatório — a maioria das decisões/conceitos nunca passa por lá.
- **Correção em cima da própria correção**: a primeira versão da regra
  dizia "dobrar toda síntese resolvida pra dentro da decisão". Testada
  contra as 4 sínteses reais do vault (`Comparing the first-agent
  candidates`, `Which agent should be built first`,
  `How LiveScript sends the proxy X-App-Id header`, `How to implement A5
  Watcher`) — são investigações densas de 300-600 linhas, não páginas-
  ponteiro, e já estão corretamente linkadas às decisões que as
  resolveram. Fundir teria enterrado a decisão sob o arquivo. Regra final:
  esconde por tamanho — pequeno raciocínio de apoio dobra pra dentro e
  apaga a síntese; investigação grande/densa fica arquivada como página
  própria, `status: superseded`/`deferred`, ligada de volta à decisão.
  Nenhuma das 4 foi alterada.
- **Nova seção "Audience"** no `CLAUDE.md`: a wiki é pro uso do próprio
  msilva, não pra um colega pegar do zero; geração de artefato
  compartilhável só sob pedido explícito dele.
- **Aplicado como teste real**: as três páginas em cadeia sobre
  compartilhar a automação de contabilidade —
  [[Claude capabilities map - accounting data scope]],
  [[Sharing the accounting automation with the team]],
  [[Sharing via Projects - the accounting project]] — são
  raciocínio de domínio ainda aberto (`status: active`), não scratch
  pessoal; movidas de `reference/` pra `syntheses/`, frontmatter `type:`
  corrigido de `reference` pra `synthesis`.
- Updated: `CLAUDE.md` (seções "Audience" e "Directory layout"),
  `index.md` (as três linhas movidas de `## Reference` pra
  `## Syntheses`, com nota da mudança).

## [2026-08-24] refactor | Lint fixes — fan-out incompleto da decisão do A5
- Rodado `lint` completo: reescrita a checagem de wikilinks (bugs próprios de
  encoding e de continuação de blockquote geravam falsos positivos) —
  resultado real: **zero links quebrados, zero páginas órfãs**, um dead-end
  legítimo ([[Zed Cheatsheet]]), zero páginas `status: active` desatualizadas
  (vault com 2 semanas), zero callouts `[!msilva]` pendentes, cobertura
  `raw/` completa.
- **Achado**: [[2026-08-24 Deprioritize A5 Watcher as first-agent candidate]]
  atualizou duas sínteses com banner, mas deixou de fora duas páginas que
  também tratavam A5 como candidato ativo:
  - [[What should the Agent Flow research phase study]] — o router da fase
    de pesquisa (21 edições). Adicionado banner `[!danger]` no topo, linha
    da tabela *Settled* atualizada de "reopened" para "deprioritized
    entirely", e a pergunta "is A5 still her recommendation" riscada como
    moot.
  - [[Meeting prep - first agent decision]] — banner `[!danger]` adicionado.
    **Não resolvido**: permanece incerto se a reunião que esta página
    preparava (data nunca preenchida) de fato aconteceu; se não, a
    recomendação inteira está datada, não só o ponto do A5. Marcado
    explicitamente na própria página e no `index.md` para confirmação do
    msilva, não assumido de um jeito ou de outro.
- Updated: `index.md` (as duas linhas correspondentes).

## [2026-08-24] callout | Reunião do prep do primeiro agente confirmada: nunca aconteceu
- Perguntado diretamente, msilva não lembra da reunião que
  [[Meeting prep - first agent decision]] preparava — não foi esquecida sem
  registro, simplesmente nunca foi marcada além deste prep.
- **Resolvido**: `status` mudado de `active` pra `superseded`. Banner
  reescrito confirmando o fato em vez de deixar como pergunta em aberto.
  Página mantida (não apagada) como registro do plano tal como estava em
  2026-08-18 — não como raciocínio vivo. Aponta pra
  [[What should the Agent Flow research phase study]] como estado atual da
  questão.
- Updated: `index.md`.

## [2026-08-24] refactor | Documentar `AIRTABLE_ENDPOINT_URL` no `.env.example` do LiveScript
- A pedido de msilva, adicionado exemplo comentado
  `AIRTABLE_ENDPOINT_URL=http://localhost:8080/livescript` ao
  `.env.example` do repo `livemode-roteiros-nextjs`, para testar localmente
  apontando pro [[Airtable Proxy]] em vez da Airtable direto.
- Confirmado lendo `node_modules/airtable/lib/airtable.js`: a var é lida
  nativamente pelo SDK `airtable` — nenhuma mudança de código foi
  necessária, só doc. Mas cobertura é parcial: as chamadas REST hand-rolled
  em `config.service.ts`, `airtable-helpers.ts`, `airtable.service.ts` e
  `script-base.service.ts` hardcodam `https://api.airtable.com` e não leem
  essa var — continuam indo direto. Consistente com
  [[2026-08-18 Proxy first, defer LiveScript-side SDK changes]].
- Updated: [[Proxy Environments]] — exemplo corrigido pra incluir o path
  segment `/livescript` (decisão
  [[2026-08-19 Identify proxy apps by URL path, not header]] não estava
  refletida no bloco de código), e novo callout documentando a cobertura
  parcial do SDK vs. REST hand-rolled.

## [2026-08-24] ingest | 1:1 Matheus - Luís (14:43)
- Lido raw/Luis _ Matheus - 2026_08_24 14_43 GMT-03_00 - Anotações do Gemini.md.
- Novo: [[2026-08-24 1-1 Matheus - Luís]].
- Confirmações: integração local LiveScript+proxy funcionando end-to-end sob
  o esquema de identificação por URL path; rastreamento por Handler ainda
  depende de mudança do lado do LiveScript, não feito. Achado o dashboard
  padrão "antipatterns" do Grafana (nunca aberto antes) já disparando 2× full
  table scan e 2× select sem projeção nos testes locais do msilva.
- Novo item aberto: risco de isolamento por conta GCP (plano atual não isola
  projetos entre usuários; só Enterprise resolveria, segundo Luís).
- Reforçado, não substituído:
  [[2026-08-14 No mandatory PR review while the proxy is pre-production]] —
  instância concreta via review por demo ao vivo.
- Atualizado: [[2026-08-21 Deploy Airtable Proxy privately behind VPN]] —
  pergunta do backend de estado do Pulumi (Cloud vs. GCS) detalhada, ainda
  aberta; novo callout sobre o risco de tier da conta GCP.
- Atualizado: [[Airtable Proxy]] — confirmação de integração local, item de
  dashboard gerencial e commit da branch de observabilidade adicionados a
  "Things to actually do".
- Atualizado: [[Agent Flow]] — msilva confirma início do PoC LangGraph vs.
  Claude Code (tarefa de 2026-08-20); instrução de Luís pra compilar extração
  vs. opinião própria separadamente após a reunião com a Carol.
- Atualizado: [[Luís Fernandez]] — preferência por review via demo ao vivo,
  pareamento no deploy GCP, e o alerta sobre o tier de conta GCP.
- Atualizado: `index.md`.

## [2026-08-24] lint | health check pós-ingest do 1:1 das 14:43
- **Links**: zero wikilinks quebrados (recontagem mecânica confirma o
  resultado do lint anterior — os únicos "alvos" que não batem com uma
  página real são quebras de linha suaves dentro de `[[...]]` já
  documentadas, mais o exemplo genérico `[[Page]]` do `CLAUDE.md` e citações
  históricas dentro deste próprio log).
- **Órfãos**: nenhum — toda página de conteúdo tem pelo menos um link de
  entrada; só `AGENTS.md`/`CLAUDE.md`/`README.md`/`index.md` não têm, o que é
  esperado e isento pelo schema.
- **Dead-end** (zero link de saída): `reference/Zed Cheatsheet.md` — esperado
  para um cheatsheet pessoal, não é um problema real, só registrado porque o
  checklist do lint pede.
- **`raw/` sem página correspondente**: nenhum de fato — todo arquivo
  substancial em `raw/` (incluindo os dois `Clippings` do Gabriel Packer e os
  quatro de harness/multi-agent) já tem página em `sources/` ou `meetings/`.
  `raw/Novo(a) Documento de Texto.txt` é um placeholder de 0 bytes, sem
  conteúdo pra ingerir.
- **Achado, não é erro do wiki**: `raw/2026-06-14-Papo de Projetos  -
  Anotações do Gemini.docx` tem data errada no nome do arquivo — o cabeçalho
  interno do documento diz "ago. 14, 2026", batendo com
  [[2026-08-14 Papo de Projetos]] (que já usa a data certa). Nome do arquivo
  só é renomeado a pedido explícito do msilva, por regra.
- **Páginas `status: active` desatualizadas (30+ dias)**: nenhuma — o vault
  todo tem duas semanas, a página mais antiga sem toque é de 2026-08-11.
- **Callouts `[!msilva]` pendentes**: nenhum — os dois encontrados
  (`concepts/Agent Harness Template.md`, `decisions/2026-08-19 Identify proxy
  apps by URL path, not header.md`) já são citações de callouts já resolvidos
  e removidos, não blocos `> [!msilva]` ainda vivos.
- **Defeito real encontrado e corrigido**: `decisions/2026-08-14 No mandatory
  PR review while the proxy is pre-production.md` tinha `updated: 2026-08-17`
  mesmo depois de eu ter editado essa página no ingest de hoje (adicionei a
  nota do review por demo ao vivo) — `updated:` corrigido pra 2026-08-24.
- Nenhuma contradição intra-página nova encontrada nas páginas mais editadas
  (`index.md`, `projects/Airtable Proxy.md`, `projects/Agent Flow.md`); as
  tensões já registradas (ex.: prazo do proxy vs. metas.md, retry de 429)
  continuam corretamente marcadas como não resolvidas em ambos os lugares.

## [2026-08-24] ingest | Agent Flow discovery com a Carol (reunião das 15:00)
- Lido `raw/Carol - Matheus.txt` — extração de leitor de tela de um corpo de
  e-mail, sem timestamps, tags só `Speaker A`/`Speaker B`. Confiança de
  transcrição marcada como `low`. Speaker A = Carolina Bezerra, Speaker B =
  msilva (inferido pelo conteúdo: B pergunta sobre "meu 1:1" e "a Gabi"; A
  se declara fora da autoria do desenho e delega pra Gabi).
- Novo: [[2026-08-24 Agent Flow discovery with Carol]].
- **Decisão nova**: [[2026-08-24 Start Agent Flow with A10 Portfolio]] —
  msilva decide começar por A10 Portfolio, convergência direta de quatro
  vozes (Gabrielle, Luís, Carol, a própria dor do msilva). Supersede
  [[Which agent should be built first]] e
  [[Comparing the first-agent candidates]] (ambas `status: superseded`,
  mantidas como registro de
  raciocínio) e atualiza a tabela Settled de
  [[What should the Agent Flow research phase study]].
- Pergunta já aberta **respondida**: A12 Data Gov não é trabalho deste time,
  segundo a Carol — atualizado em
  [[What should the Agent Flow research phase study]].
- Novas perguntas abertas: se A3=A9 ainda vale (trecho de baixa confiança
  reabre a dúvida) e qual dos dois — Luís ou Carol — está certo sobre quais
  agentes são de fato "transversais" (Luís: só A13; Carol: A10 sim, A11
  não).
- Reforço, não mudança:
  [[2026-08-24 Deprioritize A5 Watcher as first-agent candidate]] ganha
  confirmação em primeira mão da Carol sobre agentes de
  monitoramento serem menos prioritários.
- Atualizado: [[Agent Flow]], [[Carolina Bezerra]] (vira o 1:1 do msilva
  durante a licença da Gabrielle; framework de priorização em 3 variáveis;
  opiniões sobre Farol/monitoramento/Teacher/Executor),
  [[Gabrielle Ferreira]] (cobertura da licença), [[Maria Fernanda Lemos]] e
  [[João Victor Andrade]] (lacunas reais de rastreamento pro A10), [[Farol]]
  (opinião da Carol sobre priorização, registrada sem mudar o status do
  projeto).
- Atualizado: `index.md`.

## [2026-08-24] lint | health check pós-ingest da reunião com a Carol
- **Links**: zero quebrados — recontagem mecânica incluindo as páginas
  novas (`decisions/2026-08-24 Start Agent Flow with A10 Portfolio.md`,
  `meetings/2026-08-24 Agent Flow discovery with Carol.md`) confirma o
  mesmo resultado do lint anterior; os dois "alvos" novos que apareceram
  (`Gabrielle`, `João`) são quebras de linha suaves dentro do próprio
  registro deste log, não links reais.
- **Órfãos e dead-end**: sem mudança — nenhuma página nova ficou sem link
  de entrada; `reference/Zed Cheatsheet.md` continua o único dead-end real,
  já registrado.
- **`updated:` de todo arquivo tocado hoje**: confirmado `2026-08-24` em
  todos — sem repetição do defeito do lint anterior.
- **Achado e corrigido**: `meetings/Meeting prep - Agent Flow discovery
  with Carol - 2026-08-24.md` (o artefato de preparo) não apontava pra
  reunião real depois que ela aconteceu — adicionado um callout curto
  apontando pra [[2026-08-24 Agent Flow discovery with Carol]], mantendo o
  resto do artefato como estava (registro do que já se sabia antes da
  conversa). Linha correspondente em `index.md` também atualizada.
- **`[!msilva]` pendentes**: nenhum novo.
- Nenhuma contradição nova entre as três syntheses de "qual agente primeiro"
  e a decisão nova — os banners de `superseded` em
  [[Which agent should be built first]] e
  [[Comparing the first-agent candidates]] apontam consistentemente pra
  [[2026-08-24 Start Agent Flow with A10 Portfolio]], e a tabela Settled de
  [[What should the Agent Flow research phase study]] reflete o mesmo
  desfecho.

## [2026-08-24] refactor | PRO-371 criada — gap de duplicata em chamadas filtradas
- Durante um brainstorm em chat (não uma sessão de ingest) sobre um novo
  dashboard de "insights" no Grafana em cima da telemetria já coletada pelo
  proxy, surgiu um gap real: `hasFilter`/`hasFieldProjection` no proxy
  (`internal/proxy/telemetry.go`, `proxy.go emit()`) são só booleanos — o
  conteúdo real do filtro/campos nunca é logado. Isso é suficiente pra
  detectar duplicata/candidato-a-cache no caso sem filtro (full-table scan,
  não tem parâmetro pra variar), mas não no subconjunto **com filtro**: duas
  chamadas filtradas diferentes são indistinguíveis nos dados de hoje.
- msilva pediu pra mapear isso no backlog do Linear em vez de resolver agora.
  Delegado ao agente `pm-linear`: criou **`PRO-371`** ("Detectar duplicatas
  entre chamadas filtradas ao Airtable"), projeto "Proxy em produção
  validado c/ LiveScript", parent `PRO-74` (mesma milestone das irmãs
  `PRO-75`/`76`/`77`), label `Task`, sem estimate (nenhuma irmã tem).
  Descrição registra a direção discutida (hash do filtro/fields, não o
  valor cru) como algo a explorar, não solução fechada.
- Updated: [[Airtable Proxy]] (nova linha em "Things to actually do").
- Open: o próprio dashboard de insights ainda não foi construído — essa
  issue só destrava a fatia filtrada dele; o caso sem filtro (#5 original,
  full-scan) já é construível com o dado atual.

## [2026-08-24] decision | Base access via PAT scoping, not proxy logic
- msilva decided in chat (no transcript) that [[Airtable Proxy]] will not
  implement its own base-level authorization: no per-app base allow-list
  enforced in the proxy's code. Which bases an app can reach is controlled
  by how that app's Airtable PAT is scoped in Airtable itself.
- New: [[2026-08-24 Control base access via PAT scoping, not proxy logic]].
- Updated: [[Airtable Proxy]] (trust-model wording, resolves the "one base
  or all bases in v1" open question),
  [[2026-08-21 Deploy Airtable Proxy privately behind VPN]] (inline
  correction — the "base allow-list"
  verification step and "per-app base allow-lists" mitigation described
  there are not being built).
- Open: no rationale captured beyond the decision itself — flagged
  unverified on the new decision page in case msilva wants one recorded.

## [2026-08-24] decision | Luís confirma o motivo por trás da decisão de base/PAT
- Luís mandou uma mensagem no Slack (relayed by msilva) confirmando/explicando
  a decisão anterior: a configuração da PAT no Airtable já resolve o escopo de
  bases, ele não vê utilidade em duplicar isso no proxy, nem lembra se foi ele
  quem colocou. Ponto novo: nao deveria haver aplicações compartilhando a
  mesma PAT.
- Updated: [[2026-08-24 Control base access via PAT scoping, not proxy logic]]
  (citação verbatim de Luís na seção Why, dois pontos separados: redundância
  do allow-list e não-compartilhamento de PAT entre apps). Nota adicionada:
  o campo `"bases": []` já existe no `PROXY_APPS` do repo
  (`livemode-airtable-proxy/.env.example`) e fica como follow-up de limpeza,
  não removido nesta passada.
- Open: nenhum novo — a decisão em si já estava registrada; isso só preenche
  o "Why" que tinha ficado marcado como unverified.

## [2026-08-24] refactor | Meeting prep — Agent Flow discovery com Mafé e João Victor (2026-08-25)
- msilva avisou que a reunião de amanhã com [[Maria Fernanda Lemos]] e
  [[João Victor Andrade]] existe pra coletar como as demandas chegam até
  eles — os dois atuam como primeiro contato.
- New: `meetings/Meeting prep - Agent Flow discovery with Mafé and João Victor - 2026-08-25.md`
  — liga a reunião aos dois action items de
  [[2026-08-24 Agent Flow discovery with Carol]] (mapear fontes de dado do
  A10 Portfolio) e ao mapeamento de canal de intake do A1 Receptor Universal;
  perguntas separadas por objetivo (A10 vs. A1), formato tabela.
- Updated: `index.md`.
- Open: nenhum ainda — perguntas ficam pra reunião real; page fica como
  `meeting-prep` até a reunião acontecer e virar `meetings/2026-08-25 ...`.

## [2026-08-24] refactor | Mafé é a instância humana do front de Enablement/A4
- msilva colou no chat o cargo real de [[Maria Fernanda Lemos]], extraído do
  Hub interno (`Brain`, `pessoas/maria-fernanda-mafe`): Analista Pleno,
  Produto UX & Adoção de IA, camada **Habilitadores de IA** — apoio reativo
  às áreas, escalado ao letramento de cada uma, sem construir por elas; PM
  em projetos de produto à parte; segunda posição da cadeira vaga (Caio
  recusou).
- Achado central: essa descrição bate quase ponto a ponto com a
  especificação de **A4 Teacher** e também cobre parte da função de
  "corporatização" de **A6 Curator** ([[Fluxo Agêntico project instruction]]).
  Muda a leitura do gap que a Carol tinha apontado (2026-08-24, reunião
  anterior) — a hipótese agora é que o não-rastreado é especificamente o
  registro de interações de apoio, não o trabalho de PM dela.
- Updated: [[Maria Fernanda Lemos]] (reescrita com o cargo real),
  [[Agent Flow]] (nota nos "três fronts" e no open question de A4 Teacher),
  [[Meeting prep - Agent Flow discovery with Mafé and João Victor - 2026-08-25]]
  (novo propósito da reunião, nova tabela de perguntas específicas pra A4),
  `index.md`.
- Open: confirmar tudo isso na reunião de 2026-08-25 — nada aqui foi
  verificado com ela diretamente ainda.

## [2026-08-24] decision | M1 = A10 Portfolio + A14 PM Agent juntos, PoC primeiro
- Discussão em chat sobre o que seria a M1 do projeto Fluxo Agêntico
  (Linear, PRO), depois de M0 - Discovery. msilva decide construir A10
  Portfolio e A14 PM Agent juntos, não em sequência, com uma PoC antes de
  qualquer build de produção — estendendo a comparação LangGraph vs. Claude
  Code que o Luís já tinha tarefado num recorte só de A10.
- Resolve a lacuna deixada em aberto por
  [[2026-08-24 Start Agent Flow with A10 Portfolio]] (A10+A14 é um build ou
  dois). Resposta: um build, duas specs (actor→input→output cada, per
  método do Luís); A14 tem o escopo reduzido nessa fase porque sua spec
  completa pressupõe um pipeline (A1/A2/A7/A8) que ainda não existe.
- New: [[2026-08-24 Build A10 and A14 together, PoC first]].
- Updated: [[Agent Flow]] (novo callout de M1),
  [[2026-08-24 Start Agent Flow with A10 Portfolio]] (aponta pra resolução),
  `index.md`.
- Linear: milestone **M1 - PoC A10 + A14** criada no projeto Fluxo Agêntico
  (PRO), com issues pra especificar cada agente e rodar a PoC.

## [2026-08-25] refactor | Correção de grafia: apelido é "Mafê", não "Mafé"
- msilva corrigiu: o apelido de [[Maria Fernanda Lemos]] se escreve **Mafê**.
  Entradas anteriores deste log com "Mafé" ficam como estão (append-only),
  mas todo o resto do vault foi corrigido.
- Renamed: `meetings/Meeting prep - Agent Flow discovery with Mafé and João
  Victor - 2026-08-25.md` → `meetings/Meeting prep - Agent Flow discovery
  with Mafê and João Victor - 2026-08-25.md`.
- Updated: [[Maria Fernanda Lemos]] (alias e corpo), [[Agent Flow]], `index.md`.

## [2026-08-25] ingest | Bossabox AI transformation discovery (vendor)
- Lido `raw/bossabox.txt` — export HTML do tl;dv (3MB, uma linha só, cada
  palavra num `<span>` com timestamp). Extraído o conteúdo de
  `transcript-container` com um script perl ad-hoc (61 falas), não com as
  ferramentas usuais de leitura de arquivo.
- **msilva não estava na call.** Attendees: Carolina Bezerra (Livemode) +
  três reps da **Bossabox**, vendor de transformação com IA (Pedro
  Arantes, JV Abreu, Camila Sande) — nome novo neste vault.
- Data não confirmada: nem cabeçalho nem nome do arquivo trazem data; usado
  o mtime do arquivo (2026-08-25) como aproximação, com uma pista interna
  (Carol hesitando se o feriado é dia 1 ou dia 7 do mês seguinte — quase
  certamente 7 de setembro) que aponta pra final de agosto de 2026,
  consistente com o mtime. Marcado como unverified na própria página.
- Novo: [[2026-08-25 Bossabox AI transformation discovery]],
  [[Bossabox Engagement]], [[Pedro Arantes]], [[JV Abreu]], [[Camila Sande]].
- **Achado principal**: Carol, sem saber que isso alimentaria este vault,
  nomeia pra um vendor externo quase as mesmas dores que
  [[Agent Flow]] já existe pra resolver — priorização em duas camadas,
  ferramentas fragmentadas, "nada atuando no grande" (o buraco exato do
  A10 Portfolio), um dia depois de msilva ter decidido começar por ali
  ([[2026-08-24 Start Agent Flow with A10 Portfolio]]). Terceiro canal
  independente confirmando a mesma dor, sem nenhum interesse no resultado
  do Agent Flow.
- Duas dores novas, ainda não desenhadas em nenhum dos 14 agentes:
  previsibilidade de entrega assistida por IA como métrica (não tokens/
  tamanho de commit), e medição de efetividade pós-lançamento (sobrepõe
  A11 Product — e é um exemplo concreto do próprio argumento da Carol de
  2026-08-24 de que análise de uso é pós-produto, não fase de construção).
- Atualizado: [[Agent Flow]], [[Carolina Bezerra]], [[Luís Fernandez]]
  (confirmação independente do padrão de disponibilidade só à tarde),
  `index.md`.
- `updated:` de `people/Carolina Bezerra.md` e `people/Luís Fernandez.md`
  corrigido de 2026-08-24 pra 2026-08-25 — datas ficaram desalinhadas com
  o estado real do vault (`index.md` e `projects/Agent Flow.md` já
  estavam em 2026-08-25 por edições concorrentes de outra sessão).

## [2026-08-25] refactor | Correção: msilva e Luís estavam na call da Bossabox
- msilva corrigiu: ele e o Luís estavam presentes fisicamente na
  [[2026-08-25 Bossabox AI transformation discovery]] — não só a
  Carolina. Os três foram captados pelo microfone da Carolina, então o
  "Speaker A" único do export do tl;dv na verdade mistura os três; não dá
  pra saber quem falou o quê.
- `attendees` da página corrigido pra incluir Matheus Silva e Luís
  Fernandez; `transcription_confidence` rebaixado de `high` pra `low`
  (a transcrição da palavra em si continua confiável, a atribuição de
  quem fala não).
- Rebaixado em cascata: a leitura de "canal terceiro, independente,
  confirmando a dor do A10 Portfolio" não se sustenta se quem falou foi o
  próprio msilva ou o Luís — pode ser eco da própria posição deles, não
  validação de fora. Deixado como pergunta aberta, não decidido num
  sentido ou outro.
- Atualizado: [[2026-08-25 Bossabox AI transformation discovery]]
  (banner de correção, attendees, todas as atribuições "Carolina"
  trocadas por "lado da Livemode, não distinguível"),
  [[Bossabox Engagement]], [[Agent Flow]], [[Carolina Bezerra]],
  [[Luís Fernandez]],
  `index.md`.
- Item de ação novo: msilva confirmar, se lembrar, quem disse o quê —
  principalmente o framework de priorização e as opiniões sobre Farol/
  monitoramento, que ficam sem atribuição confiável por ora.

## [2026-08-25] ingest | Agent Flow discovery com Mafê (Granola)
- Fonte: link de notas compartilhadas do Granola
  (`https://notes.granola.ai/t/3df40d40-04bd-4a4e-b4c7-40086f928fbd-008umkv4`,
  compartilhado por Maria Fernanda Lemos) — sem arquivo em `raw/`, é notas
  estruturadas geradas por IA, não transcrição verbatim (sem timestamps
  nem citações diretas). `transcription_confidence: medium` na página,
  mais alto que uma máquina-transcrição ruim mas mais baixo que o padrão
  de uma transcrição real.
- A reunião planejada era conjunta com [[João Victor Andrade]]
  ([[Meeting prep - Agent Flow discovery with Mafê and João Victor - 2026-08-25]]);
  rodou só com Mafê. A metade do João fica para conversa
  separada — novo action item.
- New: `meetings/2026-08-25 Agent Flow discovery with Mafê.md`.
- **Refina (não fecha) o gap de fonte de dados do A10 Portfolio**: a
  demanda de suporte de Mafê vive sim em sistema compartilhado (Airtable,
  "fonte de verdade do time") — contrário à leitura inicial de "nenhum
  sistema". O que continua sem confirmação é o registro específico de
  evolução das pessoas (quem já anda sozinho), a peça que Carol
  originalmente flagou como não rastreada.
- **Testa o teste agir/informar contra a prática real dela** — cada
  exemplo (quebrar demanda complexa em etapas, redirecionar pra camada
  técnica, reconhecer padrão institucional) é uma decisão de julgamento,
  não relay de informação. Inclina o A4 Teacher a passar como agente
  próprio, não skill aninhada — resolve provisoriamente o warning já
  registrado em [[Agent Flow]], sem fechar de vez (só notas estruturadas
  até aqui, não a transcrição completa).
- Reforça concretamente a sobreposição com A6 Curator (corporatização) já
  registrada em [[Maria Fernanda Lemos]] — dois exemplos reais (Google
  Earth Studio, Instagram/Twitter). Reforça também o risco de
  fragmentação de canal do A1 — ela recebe demanda por três canais
  diferentes.
- Atualizado: [[Maria Fernanda Lemos]] (método de suporte, Airtable como
  fonte de intake, exemplos de padrão→institucionalização), [[Agent Flow]]
  (tip novo, warning do A4 endereçado, open question fechada com
  ressalva),
  [[Meeting prep - Agent Flow discovery with Mafê and João Victor - 2026-08-25]]
  (ponteiro pra reunião real), `index.md`.
- Aberto: as perguntas específicas de diagnóstico A4 (L0–L3, se "camada
  técnica" é grupo fixo ou ad hoc) não foram todas respondidas nas notas
  estruturadas — conferir contra a transcrição completa quando Mafê
  compartilhar.

## [2026-08-25] ingest | 1:1 Matheus - João Victor, 16:30
- Fonte: `raw/João _ Matheus - 2026_08_25 16_30 GMT-03_00 - Anotações do
  Gemini.md` — transcrição real, os dois falantes bem atribuídos pelo
  Gemini (sem os problemas de atribuição de transcrições anteriores).
  Segunda metade da reunião conjunta planejada com Mafê, rodou separada,
  mesmo dia.
- New: `meetings/2026-08-25 1-1 Matheus - João Victor.md`.
- **Corrige a descrição do backlog do CRM de João Victor.** Carol
  descreveu de segunda mão como "planilha pessoal"
  ([[2026-08-24 Agent Flow discovery with Carol]]); na real é **ClickUp
  com pipeline definido** (Backlog → Qualificação → Em progresso →
  Atrasado → Concluído), alimentado por um arquivo de roadmap na Claude e
  com automação N8N+Slack já rodando (resumo segunda de manhã, ping em
  tempo real, overview sexta à tarde). Mais rastreado, não menos, do que
  a descrição original sugeria — mas ainda não é compartilhado com o
  time, que é o gap real pro A10 Portfolio.
- **Corrige a data de início de João Victor**: registrada como
  "2026-08-17" (na real, a data em que foi *discutido* numa weekly, não
  quando começou). Pelas próprias palavras dele (quarta semana em
  2026-08-25, completa um mês em 2026-09-03), o início real é por volta
  de **2026-08-03**.
- **Validação concreta, de segunda mão, do A10 Portfolio**: ele relata
  que a Gabrielle, dias antes de sair de férias, disse que a automação
  dele dá boa visão micro (status por card) mas falta visão macro/do
  todo — exatamente o gap que A10 existe para fechar.
- Mais dois precedentes humanos do mesmo padrão já visto na reunião com
  Mafê no mesmo dia: julgamento de complexidade (baixa/média/alta) em
  demanda ad hoc, precedente pra A2; abordagem direta sem canal formal,
  precedente pro problema de fragmentação de canal do A1.
- João Victor decide levantar com Carol, ainda essa semana, se o backlog
  do CRM deveria migrar do ClickUp pro Linear — terceiro candidato a
  migração de ferramenta individual, ao lado do proxy. Não decidido.
- Atualizado: [[João Victor Andrade]] (correção do backlog e da data de
  início, método de triagem, automação, dor da Gabrielle relatada),
  [[Agent Flow]] (tip novo, correção inline no tip do A10 de 2026-08-24),
  [[Meeting prep - Agent Flow discovery with Mafê and João Victor - 2026-08-25]]
  (ponteiro), `index.md`.
- Aberto: se Carol/Gabi confirmam Linear como o caminho certo pro CRM
  especificamente; se o histórico do ClickUp é importável; se a ideia de
  auto-sincronizar o arquivo da Claude via agente (N8N ou MCP) vira algo
  real ou fica só como ideia solta.

## [2026-08-25] ingest | Farol | Dados, 17:39
- Fonte: `raw/Farol _ Dados - 2026_08_25 17_39 GMT-03_00 - Anotações do
  Gemini.md`. **Transcrição de baixa confiança**: Gemini atribuiu a call
  inteira a "Carolina Bezerra", mesmo padrão de falha já visto no
  onboarding de 2026-08-10. Conteúdo é claramente duas vozes; msilva
  nunca fala e é referenciado em terceira pessoa uma vez — presença dele
  na call não confirmada.
- New: `meetings/2026-08-25 Farol - Dados.md`, `people/Marina.md`,
  `people/Bruno.md`.
- **Atribuição por conteúdo, não diarização** — marcada como inferida em
  todo lugar: a voz que explica arquitetura e defende entregar
  código+banco pra Marina bate com a postura já registrada do Luís
  (2026-08-17, "a parte de dados pela gente, o resto por eles"); a voz
  que questiona prioridade bate com a opinião já registrada da Carolina
  sobre o Farol (2026-08-24) — **repetida quase verbatim numa conversa
  independente**, o que dá mais peso à atribuição do que um palpite cego
  daria.
- **Decisão concreta**: Airtable descartado como storage do dado bruto —
  por volume (~612–750k registros/ano vs. cap do plano Enterprise do
  Airtable, ~500k por base), não por preferência. Ingestão e dedup
  continuam com o time de dados; Marina recebe repo do GitHub + cópia do
  banco (3–5 tabelas) + alertas fortes, constrói o que quiser por cima.
  Uma tabela de controle marca o último job completo, exposto via views
  — corrige uma tentativa anterior de merge/modelagem que "ficou
  complexo pra caramba."
- Atualizado: [[Farol]] (seção "Ownership is split by layer" ganhou o
  mecanismo concreto; open question do banco de dados parcialmente
  restringida — Airtable descartado, produto específico do GCP ainda não
  nomeado), [[Luís Fernandez]], [[Carolina Bezerra]] (ambos com o fato
  novo marcado como voz inferida), `index.md`.
- Pessoas novas, sem página em nenhum outro lugar do vault ainda:
  **Marina** (financeiro, consumidora do Farol), **Bruno** (financeiro,
  caso antigo do mesmo padrão estrutural). **Raira** e **Letícia**
  mencionadas de passagem, sem página própria — não há substância
  suficiente ainda.
- Aberto: se "Marina" e "Mariana" (mencionada uma vez, sobre outra
  integração via API) são a mesma pessoa; qual produto específico do GCP
  guarda o dado (BigQuery ainda não confirmado); se o time do Bruno
  algum dia ganha uma pessoa de banco de dados própria.

## [2026-08-25] refactor | Correção: eram quatro na reunião do Farol | Dados
- msilva corrigiu: **ele, Luís, Carolina e Arthur Tavares** estavam
  todos na reunião — não só Luís e Carolina como eu tinha assumido.
  Gemini atribuiu a call inteira a "Carolina Bezerra" sozinha; o problema
  é mais grave do que eu tinha registrado (não são duas vozes coladas
  numa etiqueta, são até quatro).
- **As duas atribuições com evidência real continuam de pé** — a regra de
  fronteira de dados ("a gente não cria banco de dados para outras
  áreas") bate com a posição já registrada do Luís em 2026-08-17; a
  opinião de baixa prioridade do Farol repete quase verbatim o que
  Carolina disse numa conversa *diferente* em 2026-08-24. Essas duas
  seguem atribuídas com confiança acima da média, porque a evidência é
  independente da contagem de presentes.
- **Todo o resto do conteúdo técnico voltou a "alguém do lado de dados,"
  sem nome** — a moldura anterior de "são só duas vozes, A ou B" estava
  errada; qualquer trecho sem evidência específica pode ser do Arthur ou
  do próprio msilva, não só do Luís ou da Carolina.
- Removida a pergunta aberta "msilva estava mesmo nessa reunião?" —
  confirmado que sim.
- Atualizado: [[2026-08-25 Farol - Dados]] (attendees, banner de
  correção, seção de fatos reestruturada em "evidência real" vs.
  "alguém do lado de dados"), [[Luís Fernandez]], [[Carolina Bezerra]],
  [[Arthur Tavares]] (presença confirmada), `index.md`.

## [2026-08-25] ingest | Foto do quadro do Farol
- Fonte: `raw/foto quadro farol 2026_08_25.JPG` — foto de um quadro
  branco, quase certamente desenhado durante a mesma
  [[2026-08-25 Farol - Dados]] (mesmas quatro fontes, mesmas perguntas
  abertas). Sem problema de atribuição — é uma imagem, não fala.
- New: `sources/Farol pipeline whiteboard diagram.md`.
- **Corrige o método de ingestão por fonte**, que a transcrição garantida
  só por texto tinha deixado ambíguo: OnFly via REST (API), Expresso via
  REST, Uber via SFTP, **Itaú deixado como "?" no próprio quadro** — não
  confirmado como "SFTP reverso" do jeito que a transcrição sozinha
  sugeria.
- **Confirma que duas perguntas abertas são reais, desenhadas como
  incógnita por quem fez o quadro** — não só algo que ficou de fora do
  registro: a etapa de processamento entre fonte crua e armazenamento
  (uma caixa sem rótulo, batendo com a fala da transcrição sobre "essa
  caixinha que a gente não sabe o que que é"), e a própria camada de
  armazenamento (um cilindro sem rótulo, reforçando a pergunta aberta já
  registrada em [[Farol]] sobre qual banco).
- Atualizado: [[2026-08-25 Farol - Dados]] (correção do método de
  ingestão por fonte), [[Farol]] (duas perguntas abertas novas/
  reforçadas), `index.md`.

## [2026-08-26] ingest | E-mail e deck de assessment da Bossabox
- Fonte 1: e-mail colado direto no chat (o link do Gmail não resolveu via
  API — `FMfcgz...` é o formato de permalink, não o ID que a API aceita).
  Pedro Arantes (Bossabox), 2026-08-26 12:38, assunto "LiveMode &
  Bossabox Services" — abre thread dedicada para centralizar os próximos
  passos pós-[[2026-08-25 Bossabox AI transformation discovery]].
- Fonte 2: `raw/Material Institucional - Assessment.pptx.pdf` — o anexo
  do e-mail, caminho local fornecido por msilva.
- New: `sources/LiveMode e Bossabox Services - email thread.md`,
  `sources/Bossabox Assessment - institutional deck.md`,
  `people/Alexandre Brito.md`, `people/André Cabral.md` (cc'd no e-mail,
  sem outra fala registrada ainda).
- **Detalha concretamente o "Modelo Operacional Digital"** que
  [[Bossabox Engagement]] já registrava de forma vaga: Método fixo de 12
  etapas (Backlog → ... → Prod Validate, upstream/downstream na fronteira
  do Ready to Dev), +40 agentes, 8 quality gates, conectores MCP.
- **O Assessment lê direto de Jira, GitHub, Linear, Confluence e
  entrevistas** — quase o toolset exato da Livemode — com uma modalidade
  de entrada gratuita e uma aprofundada paga, por escopo. Case anonimizado
  citado usa métricas DORA/VSM reais (lead time, flow efficiency,
  concentração de risco por squad).
- Atualizado: [[Bossabox Engagement]] (seção "How they engage" ganhou o
  Método concreto; "Next" atualizado com a thread de e-mail),
  `index.md`.
- Aberto: se a proposta de terça-feira é a modalidade gratuita ou já a
  paga; qual escopo (um squad, múltiplos, ou a área inteira).

## [2026-08-26] synthesis | O que o método da Bossabox sugere pro Agent Flow
- msilva perguntou diretamente como o e-mail e o deck de assessment
  enriquecem o planejamento do [[Agent Flow]]. New:
  `syntheses/What Bossabox's Assessment suggests for Agent Flow.md`.
- **Sete pontos, do mais concreto ao mais estratégico**: (1) confirma o
  gap de QA automatizado já registrado — o Método deles dá QA duas
  etapas próprias com gate; (2) sugere um segundo eixo de decomposição
  (por etapa de pipeline, não só por agente) pra checar cobertura dos 14
  contra os 12 estágios do Método; (3) valida de forma independente e
  convergente a regra já assentada em [[Agents read primary sources]] —
  o motor de Assessment deles também lê Jira/GitHub/Linear/Confluence
  direto, sem camada intermediária; (4) oferece DORA+VSM como
  vocabulário de métrica pronto pro A10 Portfolio, resolvendo o "msilva
  has no metric" já registrado; (5) o AI Readiness (0–4, 7 dimensões) é
  uma versão concreta do L0–L3 ainda vago do A4 Teacher; (6) nomeia um
  padrão de risco de bus-factor já espalhado no vault mas nunca unificado
  (Luís no GCP, Arthur no schema da matriz); (7) levanta uma pergunta de
  build-vs-buy nunca feita — vale deixar a Bossabox rodar o assessment
  gratuito pra acelerar a pesquisa do próprio Agent Flow? — temperada
  pelo ceticismo já registrado da Carolina e pelo problema de
  corroboração ainda não resolvido do
  [[2026-08-25 Bossabox AI transformation discovery]].
- Atualizado: [[Agent Flow]] (tip novo, nota no gap de QA),
  [[What should the Agent Flow research phase study]] (ponteiro),
  [[Bossabox Assessment - institutional deck]] (ponteiro),
  [[Luís Fernandez]] e [[Arthur Tavares]] (risco de bus-factor nomeado),
  `index.md`.

## [2026-08-27] ingest | Recap da Semana, 15:06
- Fonte: `raw/Recap da Semana - 2026_08_27 15_06 GMT-03_00 - Anotações
  do Gemini.md` — **mesma falha de transcrição** do
  [[2026-08-25 Farol - Dados]] e do onboarding de 2026-08-10: Gemini
  atribuiu a call inteira a "Maria Fernanda Lemos" sozinha.
- **Perguntei os presentes antes de escrever a página**, em vez de
  adivinhar de novo (já corrigido duas vezes nesta sessão por
  transcrições parecidas) — confirmado por msilva: **Mafê, Yasmin
  Macedo, msilva e Carolina Bezerra**, quatro pessoas.
- New: `meetings/2026-08-27 Recap da Semana.md`, `people/Talisa.md`
  (nova na área, onboarding).
- **Dois blocos atribuídos com confiança acima da média, por
  correspondência temática, não diarização**: a atualização extensa da
  Mafê (Farol, LiveScript, documentação low-code, Talisa, acesso ao
  Airtable, suporte a Jorge/Valesca, Taxonomia — tudo já estabelecido
  como dela em outras páginas) e a atualização do msilva (proxy, Fluxo
  Agêntico/A14, reflexão sobre disciplina no Linear — áreas que só ele
  possui). **O resto (perguntas de esclarecimento, coaching sobre
  documentação vs. comunicação) fica como "Yasmin ou Carolina," sem
  distinguir.**
- **Farol**: reunião com Marina terça-feira, dados da Expresso
  entregues, só falta Uber.
- **LiveScript**: bug histórico registrado pela primeira vez — roteiros
  de teste do Brasileirão sobreviveram a uma migração e precisaram ser
  apagados/regenerados; Luís já mapeou e corrigiu.
- **Achado mais relevante pro [[Agent Flow]]**: msilva propõe uma
  distinção nova — monitoramento interno de build/qualidade (nosso) vs.
  priorização por usabilidade (dos usuários) — como input direto pra um
  dos agentes que o Fluxo Agêntico precisa construir, disparado por uma
  dúvida real e não resolvida da Mafê sobre o LiveScript. Também
  descreve sua própria prática de conectar Linear ao Claude Code pra
  ser avisado de prazos em risco — precedente vivo do que A10/A14
  pretendem formalizar pro time todo.
- Atualizado: [[Maria Fernanda Lemos]] (semana ativa, dúvida sobre
  LiveScript), [[Farol]] e [[Marina]] (Expresso entregue), [[LiveScript]]
  (bug histórico), [[Agent Flow]] (tip novo), [[Yasmin Macedo]] e
  [[Carolina Bezerra]] (presença confirmada, conteúdo não distinguido
  entre as duas), `index.md`.
- Aberto: se Taxonomia merece página própria como [[Pulse]] e
  [[LiveScript]]; o que de fato é o projeto "Live Mansion"/redes —
  história confusa mesmo pra quem falou dela.

## [2026-08-26] refactor | Schema: `Action items` → `Commitments`, sai o checkbox
- msilva: não usa a seção `Action items` das notas de reunião como task
  tracker — os checkboxes só acumulavam, sem ninguém marcar `- [x]`, e o
  `/day` chegou a reportar como "pendente" um item que já tinha sido feito
  (falar com João Victor).
- `CLAUDE.md`: seção renomeada para `Commitments`, sem `- [ ]`/`- [x]`
  — vira registro em prosa, não rastreador. Compromisso acionável e
  próprio de msilva deve virar issue no Linear em vez de viver só aqui.
- Reescritas todas as 17 notas em `meetings/` que tinham `## Action items`
  (mais uma com o mesmo padrão sob outro título,
  [[2026-08-14 Recap da Semana]]): cabeçalho renomeado, checkboxes
  removidos, prosa preservada. Onde o item já tinha issue correspondente
  no Linear ou já foi feito por outra reunião, anotado inline (ex.:
  `PRO-374`–`PRO-377` para o PoC LangGraph vs. Claude Code; conversas com
  Mafê e João Victor marcadas como feitas).
- Não foi feita auditoria retroativa completa contra o Linear — anotado
  só o que já era óbvio pelo contexto já lido. Uma varredura completa
  criando issues para o resto fica para quando msilva pedir.
- Idioma de cada nota preservado como estava (a decisão de pt-BR do
  vault, 2026-08-24, não força retradução de página só por causa deste
  refactor estrutural).
- Atualizado também: `.claude/skills/day/SKILL.md` — não lê mais
  checkbox de `meetings/` como pendência de msilva; Linear passa a ser a
  fonte de verdade para isso, a wiki só contribui prep faltando e
  compromissos de terceiros.

## [2026-08-26] lint | Décimo terceiro health check
- Escopo: vault inteiro (109 páginas incluindo raiz), mecânico completo mais
  leitura de corpo das páginas mais editadas e checagem cruzada dos threads
  em aberto mais recentes (desde o 12º lint, 2026-08-24).
- **Mecânico**: 0 órfãs, 1 dead-end conhecido/aceito ([[Zed Cheatsheet]]),
  0 páginas `status: active` estagnadas (mais antiga sem toque: 15 dias —
  [[Zed Cheatsheet]]/`AIRTABLEGC-34`), 0 wikilinks quebrados reais — os
  únicos hits residuais são os mesmos falsos-positivos já documentados
  (`[[Page]]`/`[[people/]]` como exemplo do schema em `CLAUDE.md`,
  auto-citação de achados antigos dentro do próprio `log.md`, e um embed de
  imagem `![[fluxo agêntico diagrama 0.png]]` que resolve normalmente — só
  não é uma página `.md`), 0 callouts `[!msilva]` pendentes (busca por
  `> [!msilva]` literal, zero hits).
- **Cobertura `raw/`**: completa — todo arquivo substancial tem página em
  `sources/` ou `meetings/` (confirmado pelo campo `source:` de cada uma,
  não por grep de nome no log). Única lacuna: `Novo(a) Documento de
  Texto.txt` (0 bytes), já sinalizado em lints anteriores, sem conteúdo pra
  ingerir.
- **Achado novo, cosmético, sem correção aplicada**: 4 arquivos têm BOM
  UTF-8 no início (`projects/Agent Flow.md`, `people/Maria Fernanda
  Lemos.md`, a `meeting-prep` do Mafê/João Victor, `index.md`) — o resto do
  vault não tem. Inofensivo para o Obsidian, só quebrou minha primeira
  tentativa de extração mecânica de frontmatter (script corrigido). Não
  vale a pena corrigir a não ser que msilva queira uniformidade.
- **Checagem cruzada de threads em aberto recentes** (Pulumi state backend
  Cloud vs. GCS, A3=A9 reaberto com baixa confiança): ambos consistentes
  entre todas as páginas que os citam — nenhuma contradição.
- **Corpo das páginas mais editadas** (`projects/Agent Flow.md` — 49
  commits, `projects/Airtable Proxy.md` — 36, mais as duas alteradas hoje):
  nenhuma contradição intra-página nova. O 12º lint (2026-08-24) já tinha
  zerado as duas; os pontos em aberto genuinamente não resolvidos (prazo do
  proxy vs. `metas.md`, atribuição da call da Bossabox, migração ClickUp→
  Linear do CRM) continuam corretamente marcados como abertos em todo lugar
  que aparecem, não como contradição.
- **Corrigido en passant**: `index.md` tinha `updated: 2026-08-25` mesmo
  após três edições minhas hoje — bumped para 2026-08-26.
- Sem contradições novas encontradas. Vault seguiu limpo desde o 12º lint —
  o hábito de fan-out/correção same-day already registrado nos logs de
  2026-08-24/25 está se sustentando.

## [2026-08-26] refactor | Airtable Proxy — correção do status do dashboard "Insights"
- Checado o repo `livemode-airtable-proxy` direto (não só a wiki): o
  dashboard gerencial "Insights" que o Luís pediu em 2026-08-24 já estava
  construído (`grafana/dashboards/airtable-insights.json`, 5 painéis),
  não "em desenho" como a página registrava.
- Updated: `projects/Airtable Proxy.md` (item da checklist marcado feito,
  nota de correção adicionada, `updated:` para 2026-08-26), `index.md`.
- Mesma checagem encontrou uma branch local não enviada,
  `msilva/airtable-proxy-dashboard-telemetry-fixes` (commit `c8f1941`),
  corrigindo dupla contagem em "Total de chamadas", falso positivo de N+1
  por `trace_id` vazio, e correlação de trace ausente em logs emitidos de
  forma assíncrona. PR aberta para `main` no mesmo momento.
- Also: montado o artefato "Sinais do Proxy Airtable" (catálogo de
  métricas em linguagem de negócio) para a conversa de msilva com o Luís.

## [2026-08-26] synthesis | Desenho da PoC do A10+A14 em três frentes
- Sessão de brainstorm em chat sobre como implementar a PoC de
  [[2026-08-24 Build A10 and A14 together, PoC first]]. O desenho evoluiu
  bastante: começou como LangGraph vs. "Claude direto", virou LangGraph vs.
  Skill do Claude Code vs. Claude Agent SDK — três frentes leves, nenhuma
  "principal" — depois que ficou claro que Skill (uso pessoal/interativo) e
  Agent SDK (serviço autônomo) testam coisas genuinamente diferentes.
- Mudança de enquadramento: a pergunta do Luís ("framework é necessário")
  era provocativa sobre o Fluxo Agêntico como um todo (multi-etapa,
  multi-agente); A10/A14 no recorte do M1 são passo único, então não
  respondem essa pergunta mais ampla — isso só se resolve nos agentes de
  pipeline (A7→A8→A9). O valor real da PoC virou "ter algo palpável +
  opções em mãos", não "decidir se framework compensa".
- Caso de teste definido: o Farol (Carolina Bezerra avaliou, em discovery,
  que não deveria ter sido prioritário) — não a reunião inteira com a
  Carol, que é discovery/estratégia, sem exercício de priorização real.
- Confirmado via web: `langchain-mcp-adapters` existe e é oficial da
  LangChain (cogitado, depois descartado em favor de acesso direto por API
  key do Linear pro LangGraph); o MCP do Linear é remoto (Streamable HTTP,
  `mcp.linear.app/mcp`, não stdio); o Claude Agent SDK funciona com
  assinatura Pro/Max via crédito mensal separado a partir de 15/06/2026,
  mas só pra uso individual — produção compartilhada precisa de API key
  (fonte: support.claude.com/en/articles/15036540).
- New: [[Como implementar a PoC do A10+A14 (LangGraph, Skill, Agent SDK)]].
- Updated: [[2026-08-24 Build A10 and A14 together, PoC first]] (pointer
  pro novo desenho), [[Agent Flow]] (novo callout), `index.md`.
- Linear: PRO-375 e PRO-376 atualizadas com critérios de detecção
  compartilhados e o caso de teste (Farol). PRO-377 retitulada e reescrita
  pra refletir três frentes; ganhou 4 sub-issues: PRO-392 (LangGraph),
  PRO-393 (Skill), PRO-394 (Agent SDK), PRO-395 (validação com Luís/Carol,
  bloqueada pelas três).

## [2026-08-26] refactor | Airtable Proxy — dois compromissos passam a ter issue no Linear
- Revisão do que faltava rastrear no Linear depois do trabalho de dashboard
  desta sessão. Achado: o compromisso do 1:1 de 24/08 (dashboard "Insights"
  gerencial) nunca teve issue — a página de reunião registrava
  explicitamente "no Linear issue yet". Já estava entregue (5 painéis +
  PR #11), então virou issue direto em Done.
- New no Linear: PRO-396 (dashboard "Insights", Done, sob o épico PRO-74,
  com o PR #11 anexado); PRO-397 (Backlog) — gap novo, achado ao documentar
  as ressalvas do PR #11: filtro por `view` do Airtable não é detectado
  (`hasFilter` só olha `filterByFormula`), distinto do PRO-371 (que é sobre
  diferenciar um `filterByFormula` de outro). PRO-397 relacionada ao
  PRO-371.
- Confirmado que PRO-371 e PRO-76 (`app.route`/tracing por handler) já
  refletiam o estado real (abertas) — nenhuma mudança necessária ali.
- Updated: `projects/Airtable Proxy.md` (checklist aponta agora para
  PRO-396 e PRO-397, link do PR #11 adicionado).

## [2026-08-26] refactor | Duas correções, faladas por msilva
- **PR #11 mergeado** (`f530530`, verificado em `origin/main`) — a página do
  projeto e o log anterior ainda diziam "PR opened". Corrigido para
  "merged" em `projects/Airtable Proxy.md`.
- **O commit do lado do LiveScript não foi feito, e não vai ser por
  enquanto** — msilva corrigiu diretamente. Esse era o compromisso do 1:1
  de 24/08 de comitar `feat/airtable-observability-local` e confirmar a
  fonte da URL no caminho REST. Registrado como mais uma instância de
  [[2026-08-18 Proxy first, defer LiveScript-side SDK changes]] (que já
  bloqueia `PRO-76`), não como compromisso abandonado.
- Linear: comentário em `PRO-62` confirmando o adiamento, mantido em
  Backlog (não cancelado).
- Updated: `projects/Airtable Proxy.md` (checklist do item LiveScript
  marcada com a correção; PR #11 → merged), `decisions/2026-08-18 Proxy
  first, defer LiveScript-side SDK changes.md` (novo bullet `PRO-62`,
  `updated:` para 2026-08-26).

## [2026-08-26] callout | Revisão completa dos Commitments — status de cada um
- Revisão item a item, com msilva, de todo compromisso próprio dele nas 18
  notas de reunião reescritas no refactor `Action items` → `Commitments`
  mais cedo hoje. Terceiros (Luís, Gabrielle, Gabriel, João Victor, Maria
  Fernanda, Bossabox) ficaram de fora por decisão de msilva — não são dele
  pra fechar, ficam só como registro.
- Achados/decisões ao longo da revisão:
  - **Correção**:
    [[2026-08-10 Onboarding runs proxy and agent flow in parallel]] tinha um
    gatilho de revisão disparado (proxy estourou a
    estimativa de 1-2 semanas, ainda pre-produção 2026-08-26) — msilva
    também corrigiu que a divisão nunca foi estritamente
    primário/secundário, ele alternou com o Agent Flow. Banner de
    correção adicionado à decisão.
  - **Marcados feitos** (resolvidos por outra reunião/decisão/issue já
    existente, sem novidade): avançar o entendimento dos 14 agentes;
    propor qual agente construir primeiro (→
    [[2026-08-24 Start Agent Flow with A10 Portfolio]]); compartilhar
    doc de design do Agent Flow; migração Jira→Linear (citada 3x em
    reuniões diferentes); reunião com Gabriel sobre a automação dele;
    dashboard "antipatterns" virar visão de gestão; conectar projeto
    Linear do proxy ao canal Slack; revisitar o diagrama Fluxo Agêntico
    (resolvido no mesmo dia, outra call); restructurar o projeto F3 no
    Linear; conversa de discovery com Carol.
  - **Marcados superados/moot**: itens do A5/Watcher (despriorizado
    inteiro 2026-08-24); itens do header `X-App-Id` (aposentados pela
    migração pra URL path, 2026-08-19); o inventário formal de agentes
    e a apresentação ao time (os vereditos saíram direto do walkthrough
    com Luís no mesmo dia, nunca existiu apresentação formal); compilar
    extração+opinião pós-Carol (msilva decidiu apresentar o PoC ao time
    em vez disso).
  - **Descartados / confirmados não-feitos** (ficam registrados como tal,
    sem ação): "avançar Claude" e "Claude Agent SDK" (viraram hábito/
    página de conceito, sem estado de conclusão); mapear capacidades/
    acesso por agente (msilva: não é prioridade agora); vários itens de
    18/08 com Luís (comparar skills Linear, instalar VS Code, fixar
    instrução de verbosidade); Hub interno (18/08); lista de pessoas-
    chave da Gabrielle; pergunta do campo de status de homologação
    (ainda solta, ninguém cobrou); atribuição das opiniões na call da
    Bossabox (deixado passar por escolha).
  - **Achado durante a revisão, não sobre um item específico**: msilva
    "ainda não trabalha com datas" — explica por que tantos `dueDate` do
    Linear ficam stale sem uso real.
  - **Handoff criado e depois corrigido**: abri uma tarefa em background
    pra confirmar se o caminho REST do LiveScript usa a mesma env var do
    SDK — só depois descobri, por uma sessão paralela também editando
    esta wiki, que msilva já tinha resolvido isso por outro caminho
    (deferido, comentário no `PRO-62`). A tarefa já tinha sido iniciada
    por msilva antes de eu tentar cancelar, e acabou concluindo de
    verdade: SDK lê `AIRTABLE_ENDPOINT_URL` nativamente, mas 7 chamadas
    REST manuais em 4 arquivos estão hardcoded pra `api.airtable.com` —
    filed em `PRO-96`. A nota em
    [[2026-08-24 1-1 Matheus - Luís]] reflete esse achado final, não a
    minha correção intermediária (que apontava, errado, pra `PRO-62`).
- Updated: as 18 notas de `meetings/` do refactor de mais cedo (novas
  anotações inline de status), `decisions/2026-08-10 Onboarding runs
  proxy and agent flow in parallel.md` (banner de correção).

## [2026-08-26] query | Confirmado: caminho REST do LiveScript não usa a env var do proxy
- Respondida a metade pendente do compromisso do 1:1 de 24/08: se as
  chamadas REST manuais do LiveScript (não via SDK) leem `AIRTABLE_ENDPOINT_URL`
  como o caminho SDK lê. Investigado direto no repo `livemode-roteiros-nextjs`,
  branch `feature/airtable-proxy-observability`.
- Achado: não leem. 7 pontos de chamada REST hand-rolled em 4 arquivos
  (`lib/services/airtable-helpers.ts:76,226,335`,
  `lib/services/airtable.service.ts:298`,
  `lib/services/script/script-base.service.ts:82,115`,
  `lib/services/config.service.ts:45`) estão cravados em `api.airtable.com`.
  Todos passam pelos mesmos dois wrappers compartilhados
  (`fetchAirtableWithMonitoring` / `requestAirtableJsonWithMonitoring` em
  `lib/services/airtable-monitoring.ts`), o que dá um único ponto de fix em
  vez de 7.
- **Correção**: a passada anterior ("Duas correções, faladas por msilva",
  acima) tinha registrado essa metade do compromisso sob `PRO-62` por
  engano — esse issue é sobre comitar a branch, sem relação com a questão
  SDK-vs-REST. O achado foi registrado em `PRO-96` (já o issue certo para
  o roteamento LiveScript↔proxy, Cenário A), que segue em Backlog — só
  documenta o gap, não agenda o fix (mesma regra de adiamento do `PRO-62`,
  via [[2026-08-18 Proxy first, defer LiveScript-side SDK changes]]).
- Updated no Linear: `PRO-96` (descrição reescrita com o achado).
- Updated: `projects/Airtable Proxy.md` (checklist corrigido, `PRO-62` →
  `PRO-96`), `meetings/2026-08-24 1-1 Matheus - Luís.md` (compromisso e
  pergunta em aberto resolvidos), `index.md`.

## [2026-08-26] query | O que é "design build" na Bossabox
- Pergunta de msilva: o que significa o termo "design build", usado nas
  páginas sobre a Bossabox só como rótulo, sem explicação.
- Wiki não tinha a resposta — só citava o termo. Voltei ao raw
  (`raw/bossabox.txt`, transcript word-by-word) e extraí o trecho falado
  por JV/Pedro (~13:55–16:49) que explica: "design build" é o nome da
  jornada inteira de engajamento da Bossabox — desenhar a solução +
  implementar, como um pacote só, não uma fase de consultoria separada
  de uma fase de entrega. O assessment (diagnóstico) fica *dentro* dessa
  jornada, não como gate de pré-venda antes dela.
- Updated: `projects/Bossabox Engagement.md`, `meetings/2026-08-25
  Bossabox AI transformation discovery.md` (citação verbatim adicionada
  em ambas, atribuição lado-Bossabox não distinguível entre JV e Pedro).

## [2026-08-26] query | Aprofundando os dois eixos (módulos/modelo operacional, default/custom)
- Pedido de msilva: mergulhar mais fundo nos dois eixos de engajamento da
  Bossabox, já registrados como rótulo em `projects/Bossabox
  Engagement.md`.
- Voltei ao raw (`raw/bossabox.txt`, ~13:55–17:30) e extraí o racional
  por trás de cada eixo: módulos vs. modelo operacional nasce da
  dificuldade de mudar uma operação já rodando de uma vez só (modelo
  operacional só viável para squad do zero); default vs. custom vive
  dentro de cada escolha de escopo, com o custom justificado por
  contextos regulatórios/de qualidade distintos — mesma lógica citada
  como motivação para o OSV2 (ontologia agnóstica de ferramenta).
- Novo: um segundo nome não identificado do lado da Bossabox, "Edu",
  endereçado diretamente no fechamento da explicação — mesmo padrão do
  "Davi"/"Divi" já registrado; não investigado.
- Updated: `projects/Bossabox Engagement.md` (seção "How they engage"
  expandida com racional + exemplo do módulo Slack; open question sobre
  "Edu" adicionada).

## [2026-08-26] query | Camada de sustentação (OSV2) + Pulso confirmado como Pulse
- Continuei o mergulho no raw (`raw/bossabox.txt`) e extraí a explicação
  completa da "camada de sustentação"/OSV2 (Camila, Bossabox): sistemas de
  registro vs. sistema de inteligência, contexto acoplado antes mesmo do
  Linear/Jira, skills agnósticas editáveis fora da ferramenta, job to be
  done de visibilidade de uso de IA.
- Achado: o trecho sobre "o outro projeto" (já registrado como open
  question) menciona um projeto "Pulso" — bateu com `projects/Pulse.md`
  já existente (aliases Pulso, esteira de negócios). Pedi confirmação a
  msilva por causa da ambiguidade de atribuição no raw; ele confirmou:
  (1) a direção do "outro projeto" é Bossabox demonstrando metodologia
  para a Livemode (não o contrário), (2) Pulso = Pulse, mesmo projeto.
- Updated: `projects/Bossabox Engagement.md` (seção "What Bossabox is"
  expandida com a camada de sustentação; "Relationship history" com a
  confirmação de direção + link para Pulse; open questions ajustadas),
  `projects/Pulse.md` (nova seção "External mention — Bossabox call"),
  `meetings/2026-08-25 Bossabox AI transformation discovery.md` (open
  question marcada como confirmada).

## [2026-08-26] query | Local do repositório da PoC A10+A14 (três frentes)
- msilva definiu onde o código das três frentes do PoC vai morar: repo
  único, pasta local `C:\Users\msilva\projects\livemode-fluxo-agentico`,
  remoto `git@github.com:tech-livemode/livemode-fluxo-agentico.git`. Resolve
  uma das três pendências operacionais deixadas em aberto na síntese do
  design da PoC
  ([[Como implementar a PoC do A10+A14 (LangGraph, Skill, Agent SDK)]],
  sessão anterior no mesmo dia). Seguem abertas: origem da
  API key da Anthropic pro LangGraph (pessoal vs. Livemode) e quem paga o
  uso.
- Antes disso, montei em chat um guia de estudo (sem código, só leitura)
  pras três frentes, calibrado ao que msilva já sabe (LangGraph) vs. o que
  é novo (Skills do Claude Code, Agent SDK): auth via API key crua no
  GraphQL do Linear (`api.linear.app/graphql`, sem SDK Python oficial,
  histórico de mudanças de issue não é exposto pela API — staleness tem
  que ser derivada de `createdAt`/`updatedAt`); estrutura de `SKILL.md`
  (frontmatter, herança automática de MCP já conectado na sessão,
  `allowed-tools` pra pré-aprovar sem prompt); e o Agent SDK (`query()`,
  MCP remoto via HTTP+Bearer em `mcp_servers`, `permission_mode: "dontAsk"`
  pra travar em modo sugestão-só, execução single-shot agendada por fora
  do SDK). Não persistido como página — é material de estudo pontual, não
  uma síntese/decisão nova.
- Updated: `syntheses/Como implementar a PoC do A10+A14 (LangGraph, Skill,
  Agent SDK).md` (pendência do repositório marcada resolvida),
  `projects/Agent Flow.md` (pointer no callout da PoC).

## [2026-08-26] lint | Décimo quarto health check — confirmatório
- Rodado a pedido de msilva, independente do 13º lint (mesma data, sessão
  paralela) — sem ler aquele resultado antes de terminar a checagem
  mecânica própria, só depois para comparar.
- **Mecânico**: mesmo resultado do 13º — 0 órfãs, 1 dead-end aceito
  ([[Zed Cheatsheet]]), 0 `status: active` estagnada (impossível havendo
  <30 dias de vault), 0 wikilinks quebrados reais (mesmos falsos-positivos
  documentados: `[[Page]]`/`[[people/]]`/`[[log]]` como exemplo do schema,
  auto-citação do próprio `log.md`, o embed
  `[[fluxo agêntico diagrama 0.png]]`, e a citação histórica
  `[[...Mafé...]]` num log entry de antes
  da correção de grafia — mesma categoria, texto histórico append-only).
  0 callouts `[!msilva]` pendentes (os dois hits de `[!msilva]` no vault
  são citações em prosa de callouts já resolvidos, não blocos vivos).
- **Achado novo, menor**: `sources/How we built our multi-agent research
  system.md` cita `source: "raw/Clippings/How we built our multi-agent
  research system.md"`, mas esse arquivo não existe mais em
  `raw/Clippings/` (confirmado por listagem direta do diretório — só os 6
  clippings esperados estão lá). A página já tem um callout `[!warning]`
  avisando que a clipping só trouxe frontmatter/título e que o conteúdo
  real veio de um WebFetch ao vivo, então não é um gap de conteúdo — é só
  o `source:` do frontmatter apontando pra um arquivo que não está mais no
  disco. Não mexi em `raw/`; sinalizando pra msilva confirmar se apagou
  esse clipping de propósito.
- Sem contradições novas, sem checagem cruzada de threads em aberto além
  da já feita no 13º lint hoje. Vault segue limpo.

## [2026-08-26] refactor | Corrigida referência morta em How we built our multi-agent research system
- msilva confirmou que não apagou o clipping de propósito — não sabia que
  tinha sumido — e pediu para remover a referência.
- Updated: `sources/How we built our multi-agent research system.md` —
  `source:` do frontmatter trocado de `raw/Clippings/...` (arquivo
  inexistente) para descrever a fonte real (live WebFetch, 2026-08-20);
  callout de aviso no corpo atualizado para registrar que o arquivo sumiu
  de `raw/Clippings/`, não só que a captura original veio incompleta.
  `raw/` não foi tocado — só a citação na wiki.

## [2026-08-26] query | Desenho do agente LangGraph para A10+A14 (PRO-392)
- Sessão de discovery em chat, antes de qualquer código, sobre o interior
  da frente LangGraph da PoC A10+A14 — não uma pergunta pontual, um
  brainstorm conduzido perguntando as opiniões e dúvidas de msilva em
  cada passo.
- Query na wiki antes de desenhar: [[Fluxo Agêntico project instruction]],
  as duas decisões de 2026-08-24, [[Agent Harness Template]],
  [[2026-08-20 Fluxo Agêntico diagram walkthrough with Luís]],
  [[Fabio Akita - Harness, Loop and Graph Engineering are bullshit]],
  [[Gabriel Packer - DAG-driven agent orchestration]],
  [[Linear Project Structure]], [[AI status reporting on Linear]],
  [[Farol]].
- Decisões: padrão "agent" (`create_agent`, não `StateGraph` à mão — a
  ramificação real do Fluxo Agêntico só existe no sistema inteiro, não
  dentro do A10/A14 isolados); A10 e A14 como agentes independentes, A14
  despachado por projeto via loop simples; toolset determinístico pros
  critérios computáveis do A10 (evita erro de aritmética de data) e livre
  pros de julgamento; `calcular_progresso_do_projeto` do A14 por
  milestone, não issue/subtask, especificamente pra não repetir a subtask
  blindness já documentada em [[AI status reporting on Linear]];
  validação contra o Farol como pergunta simples ao agente A10;
  `recursion_limit` como trava mecânica + Langfuse Cloud só observabilidade;
  **modelo OpenAI** (não Anthropic), resolvendo as duas pendências de API
  key que ficaram em aberto na síntese-mãe; trigger só CLI, saída em HTML;
  `pip`+`venv`.
- Achado fora do desenho: `.env` do repo `livemode-fluxo-agentico` (branch
  `langgraph`) não tinha `.gitignore` — `OPENAI_API_KEY`/Langfuse keys
  expostos pro próximo `git add` amplo. Criado `.gitignore` cobrindo
  `.env`/`.venv`/`__pycache__`.
- New: `syntheses/Desenho do agente LangGraph para A10+A14.md`.
- Updated: `syntheses/Como implementar a PoC do A10+A14 (LangGraph, Skill,
  Agent SDK).md` (pendências de API key resolvidas), `projects/Agent
  Flow.md`, `index.md`.
- Linear: `PRO-392` — seção "Como (decisões de desenho, 2026-08-26)"
  adicionada à descrição, checklist "Pronto quando" atualizado (API key
  resolvida).
- Fora da wiki, mesmo repo: `.gitignore` criado (não commitado ainda).

## [2026-08-27] refactor | Vocabulário padronizado: Fluxo Agêntico / sistema agêntico / workflow
- Percebido escrevendo uma mensagem pro time (rascunho de Slack, ainda não
  enviada): "Fluxo Agêntico" (nome próprio do projeto) e "fluxo" (termo
  técnico, sequência fixa de passos dentro de um agente) colidiam na mesma
  frase.
- msilva decidiu não renomear o projeto — resolvido como convenção de
  vocabulário: "Fluxo Agêntico" só como nome próprio (links/títulos do
  Linear); "sistema agêntico" pra arquitetura toda em prosa; "workflow"
  (inglês, não traduzido) pro termo técnico. Mesmo padrão de colisão já
  resolvido antes pro [[Farol]] vs. [[AI status reporting on Linear]].
- Updated: `projects/Agent Flow.md` (novo callout), `index.md`.
- Também salvo em memória automática (fora da wiki) pra aplicar
  proativamente em escrita futura, mesmo fora de uma sessão de wiki.

## [2026-08-27] synthesis | Contrato Entrada/Saída mapeado agente a agente
- Ponto 4 pendente da sessão anterior (aplicar o nível de detalhe de
  "Saída" do A10/A14 aos outros 12 agentes) — trabalhado em chat,
  informal, sem virar issue no Linear; artifact externo "Contratos dos
  Agentes" como registro de trabalho, compartilhado com o time no fim.
- A1+A2 fundidos num contrato só (já eram o mesmo agente, Luís
  2026-08-20). A3+A9 também fundidos (mesma razão). A6 fora do
  mapeamento (não é agente standalone).
- A7 Discovery: saída redesenhada como **ticket graph** (dependências
  explícitas, `blockedBy`), não PRD monolítico — contraponto direto ao
  risco de spec-as-source já registrado contra o Agent Flow
  ([[Fabio Akita - Harness, Loop and Graph Engineering are bullshit]]).
  Reverte, sem confirmar com Luís ainda, a leitura dele de 2026-08-20 de
  que Discovery e conversão-em-PRD seriam agentes separados.
- A8 Orchestrator: executa o ticket graph em ondas, modelo direto do
  [[Gabriel Packer - DAG-driven agent orchestration]].
- **Achado de sessão**: Triage Intelligence, feature nativa do Linear
  (sugestão de time/projeto/labels/relacionadas + duplicata, já exposta
  via MCP), sobrepõe parte real do trabalho desenhado pro A1+A2 e A13 —
  mesmo padrão de "parte disso já existe" já visto antes (Claude autora
  backlog, status readout). A13 mantém razão de existir: Triage
  Intelligence só sugere, A13 tem autoridade de **bloquear**.
- Erro recorrente corrigido nesta sessão, duas vezes: contrato definido
  por **quem chama** ("vem do A8") em vez de por **formato** — mesma
  regra que já tinha sido fixada pro A5 (fonte adapter-agnóstica), vazou
  de novo em A7/A8/A9 e foi corrigida.
- **Novo**: `concepts/Vocabulário do Fluxo Agêntico.md` — glossário dos
  termos técnicos que emergiram (sinal, contrato, ticket graph, etc.),
  puxado pra wiki em vez de ficar só no artifact.
- Updated: `projects/Agent Flow.md`, `index.md`.
- Ainda pendente: A12 Data Governance (falta mapear); confirmar com Luís
  a reversão do A7 (ticket graph vs. dois agentes separados).

## [2026-08-27] refactor | Docs do Fluxo Agêntico no Linear: glossário separado
- Dois Documents já existentes ("Arquitetura dos Agentes A10 + A14",
  "Contratos dos Agentes") tinham cada um sua cópia parcial do
  vocabulário técnico, duplicada e fragmentada.
- Criado Document próprio "Glossário do Fluxo Agêntico" (projeto Fluxo
  Agêntico) com todos os termos num lugar só; os outros dois docs editados
  pra linkar em vez de repetir a definição.
- `concepts/Vocabulário do Fluxo Agêntico.md` atualizada com o pointer pro
  espelho no Linear.

## [2026-08-27] synthesis | Roster de contratos fechado (11 de 11)
- A12 Data Governance fechado, último agente do mapeamento. Dono em
  aberto mais forte que qualquer outro caso do roster: levantado que
  A12 talvez não seja função deste time, e sim do time de dados
  (Carolina Bezerra, 2026-08-24) — contrato documentado como "como
  seria", independente de quem constrói.
- Ponto 4 da lista pendente (aplicar detalhe de Saída aos 12 agentes
  restantes) fechado. A6 fora do escopo (infraestrutura, não agente).
- Updated (Linear): Document "Contratos dos Agentes" com A12 e status
  final; artifact externo "Contratos dos Agentes" também atualizado.
- Ainda pendente: confirmar com Luís a reversão do A7 (ticket graph vs.
  dois agentes separados); dono do A12.

## [2026-08-27] synthesis | A7: um agente só, por ora (pensado em voz alta)
- msilva revisitou a pendência do A7 pensando em voz alta em chat — não
  decisão nova baseada em fala do Luís, raciocínio próprio antes de levar
  pra ele.
- Corrigido um ângulo que eu tinha trazido errado: a referência do
  [[Gabriel Packer - DAG-driven agent orchestration]] mantém a
  decomposição em ticket manual (ele mesmo escreve), só automatizou o
  despacho — isso não é o que o Luís defenderia; msilva: ele defende
  automatizar a decomposição em DAG também, não deixar pra um humano.
  Reformulado a pergunta pra "um agente de IA fazendo os dois, ou dois
  agentes de IA" (não mais "IA vs. humano").
- Pesados os dois lados: separar testa a decomposição isolada e permite
  reuso por outros fluxos; juntar evita mais uma peça/modo de falha
  (decompor bem geralmente exige reinterpretar o achado, não é um
  repasse limpo numa direção só).
- **Decidido, por ora**: um agente só. Ainda precisa ser confirmado com
  o Luís, que em 2026-08-20 vinha pendendo pra separar.
- Updated (Linear): Document "Contratos dos Agentes", nota do A7.
  Artifact externo também atualizado.

## [2026-08-27] query | Resposta do Luís sobre "conversacional" (Slack)
- Puxado o DM de hoje com o Luís (Slack, não reunião): confirmou que a
  pergunta original era a leitura 2 (memória dentro de uma mesma
  conversa), não a 1 (múltiplos triggers). Posição dele, verbatim: *"é
  desejável não travarmos a solução para inviabilizar, mas se for mais
  simples não pensar nisso, pode seguir sem isso."*
- Fecha a open question que ficava em
  [[2026-08-26 1-1 Matheus - Luís (agentes A10-A14)]] e em
  [[Desenho do agente LangGraph para A10+A14]] —
  a ideia de `thread_id`/`chat_id` por adapter (já registrada como
  "possível caminho") cumpre a condição do Luís: não trava, não precisa
  ser construída agora.
- Updated: `meetings/2026-08-26 1-1 Matheus - Luís (agentes A10-A14).md`
  (open question fechada, commitment do envio atualizado — foi enviado,
  não estava mais pendente), `syntheses/Desenho do agente LangGraph para
  A10+A14.md` (open question fechada com a citação).

## [2026-08-27] synthesis | Langfuse Prompt Management adotado
- msilva decidiu usar o Prompt Management do Langfuse (prompts
  versionados, labels, sem redeploy pra trocar versão), mesmo em fase de
  PoC — julgado "bom demais pra não usar". Expande o escopo do Langfuse
  além de "só observabilidade", framing original da mesma sessão de
  design; decisão explícita, não descuido.
- Alternativa mais simples (prompt como arquivo no git) considerada e
  descartada.
- Updated: `syntheses/Desenho do agente LangGraph para A10+A14.md`.
  Ainda pendente propagar pro `HANDOFF.md` do repo de código e pro
  PRO-392.
- Propagado: `HANDOFF.md` do repo `livemode-fluxo-agentico` (junto com
  mudanças acumuladas e não commitadas da outra sessão — ports-and-
  adapters, gap-check, memória do A14) e PRO-392.

## [2026-08-27] decision | Sub-issues de implementação do PRO-392
- Passos de construção discutidos em chat, aplicando o próprio padrão de
  ticket graph desenhado pro A7 na issue-mãe. Granularidade escolhida pra
  clareza de progresso (msilva constrói sozinho, não é execução paralela
  por vários agentes) — 5 sub-issues, não mais.
- Criadas no Linear, `blockedBy` nativo: PRO-475 (setup) → PRO-476
  (cliente do Linear) → PRO-477 (A10) e PRO-478 (A14, em paralelo entre
  si) → PRO-479 (orquestração, depende dos dois agentes).

## [2026-08-26] synthesis | Tooling do agente LangGraph A10+A14 (pydantic, poethepoet)
- Continuação, mesma sessão de [[Desenho do agente LangGraph para A10+A14]] —
  msilva pediu Pydantic pros contratos e "poe" pra task management; a
  ambiguidade poe/Poetry foi resolvida perguntando: poethepoet só como task
  runner, sem substituir pip+venv.
- Decisões: Pydantic explícito, dois lugares — modelos do shape do Linear
  dentro de `linear_client.py`, contratos de saída (`SugestaoA10`,
  `RelatorioA14`) em `contracts.py` novo; `poethepoet` precisa de
  `pyproject.toml`, que também passa a declarar as dependências (PEP 621),
  substituindo o `requirements.txt` cogitado antes; cada agente roda
  isolado via bloco `__main__` (`python -m a10.agent`/`a14.agent`),
  despejando o contrato em JSON — `main.py` fica só o orquestrador do
  pipeline completo (A10+A14+HTML).
- Updated: `syntheses/Desenho do agente LangGraph para A10+A14.md` (seção
  "Estrutura de pastas" reescrita), `index.md`.
- Fora da wiki, mesmo repo (`livemode-fluxo-agentico`, branch `langgraph`):
  `HANDOFF.md` atualizado pra refletir a estrutura nova — não commitado
  ainda, msilva decide quando.
- Achado, confirmado por msilva: Python instalado e no PATH (3.14.7);
  `LINEAR_API_KEY` adicionada ao `.env` — as duas pendências operacionais
  do handoff anterior estão resolvidas.

## [2026-08-26] synthesis | Escopo do backlog do A10+A14 fechado
- Revisão de gap-check pedida por msilva ("há algo que nos escapou?") sobre
  o desenho de [[Desenho do agente LangGraph para A10+A14]] — identifiquei
  que `listar_issues()`/`listar_projetos()` nunca tiveram escopo definido
  (um projeto só? o time inteiro?), o que travava até a assinatura das
  tools. msilva decidiu: **backlog inteiro do time** `Projetos-livemode`,
  não um projeto só — bate com a spec do A10 ("analyses full backlog") em
  [[Fluxo Agêntico project instruction]].
- Updated: `syntheses/Desenho do agente LangGraph para A10+A14.md` (nova
  seção "Escopo: backlog inteiro, não um projeto só").
- Fora da wiki, mesmo repo (`livemode-fluxo-agentico`, branch `langgraph`):
  `HANDOFF.md` atualizado com o mesmo escopo — ainda não commitado.
- Outras lacunas levantadas no mesmo gap-check, ainda em aberto (não
  bloqueiam começar a codar): `load_dotenv()` precisa rodar em cada
  entrypoint (não só `main.py`, agora que os agentes rodam isolados);
  paginação por cursor do Linear GraphQL não coberta; versões dos pacotes
  não pinadas no `pyproject.toml`; modelo OpenAI exato não escolhido;
  Python 3.14.7 é recente o bastante pra valer testar o `pip install` cedo.

## [2026-08-26] synthesis | Cinco lacunas do gap-check fechadas (A10+A14 LangGraph)
- Continuação de [[Desenho do agente LangGraph para A10+A14]] — msilva pediu
  pra resolver as lacunas levantadas no gap-check anterior.
- Fechadas: `load_dotenv()` no nível de módulo de cada entrypoint (não só
  `main.py`, pela decisão de rodar agentes isolados); paginação por cursor
  do Linear GraphQL feita dentro de `linear_client.py` (necessária agora
  que o escopo é o backlog inteiro); versões pinadas testando de verdade —
  `.venv` criado no repo, `pip install langchain langgraph langchain-openai
  langfuse python-dotenv poethepoet` rodou limpo no Python 3.14.7, sem
  risco de wheel ausente; modelo OpenAI exato pesquisado ao vivo (pós-cutoff
  de conhecimento) na doc oficial — família `gpt-5.6-{sol,terra,luna}`,
  `-terra` escolhido pro equilíbrio custo/capacidade dessa PoC.
- Updated: `syntheses/Desenho do agente LangGraph para A10+A14.md` (seções
  "Modelo e empacotamento" e nova "Gap-check 2026-08-26").
- Fora da wiki, mesmo repo (`livemode-fluxo-agentico`, branch `langgraph`):
  `.venv` criado (gitignored); `HANDOFF.md` atualizado com as mesmas
  cinco resoluções — ainda não commitado.

## [2026-08-26] synthesis | Cinco lacunas do gap-check fechadas (A10+A14 LangGraph)
- Continuação de [[Desenho do agente LangGraph para A10+A14]] — msilva pediu
  pra resolver as lacunas levantadas no gap-check anterior.
- Fechadas: `load_dotenv()` no nível de módulo de cada entrypoint (não só
  `main.py`, pela decisão de rodar agentes isolados); paginação por cursor
  do Linear GraphQL feita dentro de `linear_client.py` (necessária agora
  que o escopo é o backlog inteiro); versões pinadas testando de verdade —
  `.venv` criado no repo, `pip install langchain langgraph langchain-openai
  langfuse python-dotenv poethepoet` rodou limpo no Python 3.14.7, sem
  risco de wheel ausente; modelo OpenAI exato pesquisado ao vivo (pós-cutoff
  de conhecimento) na doc oficial — família `gpt-5.6-{sol,terra,luna}`,
  `-terra` escolhido pro equilíbrio custo/capacidade dessa PoC.
- Updated: `syntheses/Desenho do agente LangGraph para A10+A14.md` (seções
  "Modelo e empacotamento" e nova "Gap-check 2026-08-26").
- Fora da wiki, mesmo repo (`livemode-fluxo-agentico`, branch `langgraph`):
  `.venv` criado (gitignored); `HANDOFF.md` atualizado com as mesmas
  cinco resoluções — ainda não commitado.

## [2026-08-26] synthesis | Agentes A10+A14 como ports-and-adapters
- msilva propôs que cada agente defina a própria interface (Entrada/Saída)
  em vez de depender do shape externo (Linear, `linear_client.py`) — pediu
  minha opinião antes de registrar.
- Concordei e nomeei o padrão: ports and adapters (arquitetura hexagonal).
  Isso expôs um problema na decisão de escopo anterior — `team_id` do time
  `Projetos-livemode` ia ficar embutido dentro do agente, contradizendo
  "agnóstico". Fechado: `team_id` (A10) e `project_id` (A14) viram campo
  da própria `Entrada` de cada agente, não constante interna; `main.py`
  é quem sabe o valor (env var `LINEAR_TEAM_ID`) e monta a Entrada.
  Distinção nova: parâmetro de domínio (campo da Entrada) vs infra/segredo
  (continua env var, carregado por dentro do agente/client).
- Estrutural: `contracts.py` deixa de ser único na raiz — cada agente
  ganha o seu (`a10/contracts.py`, `a14/contracts.py`), reforçando que a
  interface é do agente, não compartilhada.
- Updated: `syntheses/Desenho do agente LangGraph para A10+A14.md` (nova
  seção "Ports and adapters", árvore de pastas revisada), `index.md`.
- Fora da wiki, mesmo repo: `HANDOFF.md` atualizado com a mesma mudança —
  ainda não commitado.
- Aberto, baixo risco: como o `__main__` standalone do A14 recebe um
  `project_id` (provável: argumento de CLI).

## [2026-08-26] synthesis | Memoria do A14, testes simples, revisao de proposta hexagonal (GPT)
- msilva perguntou como a memoria dos agentes persiste e pediu suite de
  testes por agente + benchmark Langfuse, "pode ser simples"; trouxe tambem
  uma proposta de arquitetura hexagonal completa escrita por outro
  assistente (GPT) pra eu avaliar.
- Memoria: distingui execucao (efemera, ja resolvida pelo create_agent, sem
  desenho necessario) de dominio entre execucoes (real, ja implicita na
  saida do A14 - "o que mudou desde a ultima vez" - mas sem lugar pra
  persistir). Fechado: `a14/memoria.py`, port simples
  ler_ultimo_relatorio/salvar_relatorio, adapter de arquivo em `.state/`
  (gitignored). A10 nao precisa - sua saida nao tem delta.
- Testes: 3 niveis (calculo puro em regras.py, agente com PortfolioReader
  fake, Farol como aceitacao). Langfuse: Datasets + Experiments nativos,
  dataset pequeno com o Farol, avaliacao visual na UI, sem scorer
  automatizado.
- Revisao da proposta GPT: adotado DTO-do-Linear != tipo de dominio com
  mapper explicito, calculo puro separado do wrapper de tool (`regras.py`),
  `PortfolioReader` como `typing.Protocol`. Rejeitado: arvore completa
  domain/application/adapters (pesada demais pra PoC); `A10Analyzer`/
  `A14Reporter` como Protocol que o agente LangChain implementaria - reabre
  o padrao ja descartado em
  [[Como implementar a PoC do A10+A14 (LangGraph, Skill, Agent SDK)]] de uma
  interface compartilhada entre frentes, que
  colapsaria as tres numa so; classes Run*/RunPipeline (cerimonia sem
  ganho em Python); suite de 4 niveis (mais do que "pode ser simples"
  pedia).
- Updated: `syntheses/Desenho do agente LangGraph para A10+A14.md` (novas
  secoes "Memoria entre execucoes..." e "Revisao de uma analise externa
  (GPT)...", arvore de pastas revisada com `regras.py`/`memoria.py`/
  `tests/`), `index.md`.
- Fora da wiki, mesmo repo: `HANDOFF.md` atualizado com as mesmas decisoes
  - ainda nao commitado.

## [2026-08-27] ingest | 1:1 Matheus - Luís sobre A10/A14 (Granola, 2026-08-26)
- Fonte: link de notas estruturadas do Granola (sem transcrição verbatim),
  lido ao vivo via browser — sem arquivo em `raw/`.
- Novo: `meetings/2026-08-26 1-1 Matheus - Luís (agentes A10-A14).md` —
  Luís questiona ao vivo o argumento de msilva pra pular LangGraph (também
  suporta zero-determinismo) e pede referência resumida com critérios
  claros antes de fechar; reforça a distinção trigger/input; nomeia o
  problema central dos 14 agentes (descritos macro, sem capacidades
  específicas — analogia "agente como funcionário novo"); pede
  documentação compartilhada com o time. Questão em aberto: a escolha
  LangGraph/agente autônomo se sustenta se o agente precisar ser
  conversacional? Seção "Testes e Fluxo de Desenvolvimento" (versão
  liberada pra Carol, triagem de bugs via LLM) não foi atribuída a nenhum
  projeto — sistema não identificado nas notas.
- Linear: criada [PRO-430](https://linear.app/projetos-livemode/issue/PRO-430/documentar-e-compartilhar-arquitetura-dos-agentes-com-o-time)
  pro commitment de documentar/compartilhar arquitetura (sem issue prévia
  cobrindo). Os outros três commitments de Matheus já tinham issue
  (PRO-375 "Especificar A10 Portfolio", PRO-392 cujo texto já cobre a
  referência LangGraph pedida) — nenhuma issue nova pra esses.
- Updated: `concepts/Agent Harness Template.md` (reforço ao vivo da
  distinção trigger/input), `projects/Agent Flow.md` (novo callout),
  `syntheses/Desenho do agente LangGraph para A10+A14.md` (esta reunião
  como provável origem do pedido de referência, nova open question sobre
  cenário conversacional), `people/Luís Fernandez.md` (nova linha de
  atividade), `index.md`.

## [2026-08-27] synthesis | Key-points da reunião com Luís revisitados
- Discussão em chat sobre os 4 key-points de
  [[2026-08-26 1-1 Matheus - Luís (agentes A10-A14)]].
- Confirmado: referência LangGraph ainda não foi enviada ao Luís (commitment
  seguia pendente).
- **Resolvido**: a pergunta "e se precisar ser conversacional?" tinha duas
  perguntas diferentes dentro. Múltiplos triggers/adapters (Slack, cron,
  outro agente) já é resolvido pelo port `Entrada → Saída` (ports-and-
  adapters, reformulação de msilva) — não precisa desenho novo. Memória
  dentro de uma mesma conversa (thread_id/checkpointer) é pergunta
  diferente e continua em aberto — desenho atual é CLI single-shot.
- **Esclarecido**: a crítica "capacidades específicas" (analogia do
  funcionário novo) já tem resposta prática pro A10/A14 — é a seção "Saída"
  do desenho técnico (sugestão + critério + justificativa). O gap real
  continua nos outros 12 agentes do diagrama, ainda descritos numa frase
  só, sem especificação de entrega.
- Confirmado: PRO-430 é a issue certa pro pedido de documentação
  compartilhada, sem mudança.
- Updated: `meetings/2026-08-26 1-1 Matheus - Luís (agentes A10-A14).md`
  (nova seção "Discussão de continuação"), `syntheses/Desenho do agente
  LangGraph para A10+A14.md` (open question atualizada).

## [2026-08-27] decision | PRO-392 roda em waves, mas por pair programming
- msilva perguntou se dá pra trabalhar em "waves" como
  [[Gabriel Packer - DAG-driven agent orchestration]] descreve — o modelo
  do post são agentes de implementação autônomos, um por ticket,
  worktree isolado, humano só revisando PR.
- Primeira leitura (minha, confirmada por escolha explícita de msilva
  numa pergunta de esclarecimento): adotar o modelo ao pé da letra —
  agente escreve sozinho, msilva só revisa PR.
- **Corrigido pelo próprio msilva, mesma sessão**: *"eu não quero
  construir sozinho / iremos construir juntos por pair programming / eu
  queria era estudar antes as 3 soluções"*. Nem "msilva sozinho" (a regra
  original do `HANDOFF.md`) nem "agente sozinho" (minha primeira leitura)
  — **pair programming**.
- O que sobrevive do modelo do Packer: a estrutura de waves vinda do DAG
  nativo das sub-issues (`blockedBy`) — wave 1 `PRO-475` (feita), wave 2
  `PRO-476`, wave 3 `PRO-477`+`PRO-478` (paralelas entre si), wave 4
  `PRO-479`. O que não sobrevive: worktree isolado por agente autônomo,
  dispatch sem o msilva no teclado.
- Decidido continuar agora na wave 2 (`PRO-476`) em pair programming,
  sem pausar antes pra estudar as 3 frentes comparativamente — essa
  pergunta ficou em aberto e msilva escolheu seguir.
- New: `decisions/2026-08-27 Implementar PRO-392 em waves, mas em pair
  programming.md`.
- Updated: `index.md`.

## [2026-08-27] decision | Sem sub-agent nem na wave 3 (PRO-477+478)
- msilva perguntou se, seguindo "waves", eu podia spawnar sub-agents pra
  implementar sozinhas as issues que não se bloqueiam (`PRO-477`+`PRO-478`,
  as únicas paralelas de verdade no DAG de `PRO-392`) — pediu pra
  planejar antes de decidir.
- Três opções levantadas: pair programming numa + sub-agent sozinho na
  outra; sub-agent nas duas com msilva revisando os PRs; só planejar a
  mecânica sem decidir ainda.
- **Escolhido**: nenhuma — pair programming também na wave 3, sem
  paralelismo de execução por enquanto. Confirma o que a decisão de
  waves já previa (paralelo é sobre o DAG, não sobre múltiplos agentes
  escrevendo ao mesmo tempo).
- Updated: `decisions/2026-08-27 Implementar PRO-392 em waves, mas em
  pair programming.md` (seções "Resolvido"/"Reconfirmado").

## [2026-08-27] lint | Fixes aplicados apos relatorio
- Corrigido: systems/LiveScript.md ainda descrevia X-App-Id como mecanismo
  de auth vigente; atualizado para refletir a decisao de identificacao por
  URL path (2026-08-19), com o header reclassificado como historico.
- Corrigido: 3 wikilinks quebrados — [[I'll study X = self-study]] em
  decisions/2026-08-27 Implementar PRO-392 em waves...md (nao e pagina do
  vault, virou prosa); [[Fluxo Agêntico]] e [[Projetos-livemode]] em
  meetings/2026-08-26 1-1 Matheus - Luis (agentes A10-A14).md (nomes
  proprios do Linear, viraram crase).
- Cosmetico: bullet "conversacional" em syntheses/Desenho do agente
  LangGraph para A10+A14.md riscada e movida para o padrao de fechamento
  usado na pagina da reuniao (ja estava respondida, so nao tinha o
  tachado).
- Updated: systems/LiveScript.md, decisions/2026-08-27 Implementar PRO-392
  em waves, mas em pair programming.md, meetings/2026-08-26 1-1 Matheus -
  Luis (agentes A10-A14).md, syntheses/Desenho do agente LangGraph para
  A10+A14.md.

## [2026-08-28] synthesis | Gateway vs sistema agêntico — onde fica a fronteira
- Discussão em chat, durante pair programming do PRO-479 (main.py):
  msilva perguntou sobre como expor os agentes a triggers de canais
  diferentes (Slack, CLI etc.) no longo prazo.
- Confirmado: ports-and-adapters já resolve isso por design — nenhuma
  mudança de código necessária quando um canal novo chegar.
- msilva propôs: centralizar recepção de trigger num canal
  especializado, em vez de "contaminar" o sistema agêntico com essa
  função (ex.: não construir uma FastAPI por agente).
- **Primeira leitura minha, errada**: equiparei o gateway ao A1 Receptor
  Universal. **Segunda leitura, também errada**: tentei traçar a
  fronteira entre A1 e A2. **Corrigido por msilva**: A1 já é lógica de
  domínio (interpreta a demanda), não infra. A fronteira real é
  **gateway (infra pura, fora do sistema) vs. A1 em diante (tudo já é
  domínio)**.
- Updated: `concepts/Vocabulário do Fluxo Agêntico.md` (novo termo
  "Gateway", com a correção registrada inline), `index.md`.

## [2026-08-28] decision | Remover list_issues do toolset de chat do A10
- msilva perguntou se já havíamos investigado um custo alto sem apontar
  qual operação; investigação via API pública do Langfuse (traces +
  observations) achou dois traces fora da curva sozinha (~$1,60 cada
  contra ~$0,002 do normal).
- Causa raiz: `list_issues()` (`a10/tools.py`) devolve o backlog inteiro
  do time (~281 mil tokens) como resultado de tool call — cobrado por
  inteiro na primeira vez que entra no contexto (sem prompt caching
  possível nessa passada). O loop determinístico que roda depois já se
  beneficia do caching automático da OpenAI, isso não precisou de
  mudança.
- `chat_a10` corria esse risco a cada pergunta (nunca passa pelo cache
  do app antes de chamar o LLM, por design), não só uma vez por dia como
  `run_a10`.
- Resolvido no repo `livemode-fluxo-agentico`: `create_tools` ganhou
  `include_list_issues` (default `True`); `chat_a10` passa `False`,
  ficando só com as duas tools de cálculo pontual.
- New: `decisions/2026-08-28 Remover list_issues do toolset de chat do
  A10.md`. Updated: `projects/Agent Flow.md` (callout na seção de custo
  de token), `index.md`.

## [2026-08-28] callout | Revisão de contratos do Luís — foco em A10/A14
- Buscado no Slack a pedido de msilva: DM do Luís respondendo o artefato
  de contratos que msilva mandou um dia antes, com um arquivo revisando
  5 dos 11 agentes (A1+A2, A10, A14, A4, A5 — os outros 6 ainda não
  vistos por ele).
- msilva confirmou: foco agora é só nos comentários de A10 e A14 (o
  resto fica registrado, não acionado, até esses agentes entrarem em
  escopo).
- Resumo das sugestões: A10 precisa deixar explícito que a entrada é
  backlog de projetos (macro) e ganhar uma dimensão de "saúde do
  portfólio"; A14 precisa de entrada menos genérica e saída mais rica
  (desvio de escopo/prazo com evidência, bloqueios com dono, decisões
  pendentes, riscos com idade, veredito explícito, recorte por
  audiência) — com limites explícitos do que não é papel dele.
- Discutido em chat: separado o que era ajuste de redação do contrato
  (grátis) do que era feature nova (custo variável — veredito
  explícito e riscos com idade seriam baratos, desvio de escopo e
  recorte por audiência seriam trabalho novo de verdade).
- **Resolvido, mesma sessão**: msilva decidiu não mexer em nada disso
  agora — prioridade é fechar a PoC (framework) primeiro, não expandir
  escopo do A10/A14 no meio do caminho. Sugestões do Luís viram backlog
  pós-PoC.
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC
  first.md` (seção "Reforçado 2026-08-28"), `index.md`.

## [2026-08-28] callout | Aprofundado: saúde do portfólio (A10) e desvio de escopo (A14)
- Continuação da discussão acima, agora lendo o artefato original
  completo dos 11 contratos (não só o resumo do Luís), a pedido de
  msilva.
- "Saúde do portfólio" do A10: msilva confirma que é papel do A10, não
  do A14. Achado: `/api/a14/overview` já faz um rollup parecido — vale
  considerar consumir esse agregado em vez de recalcular, quando a
  frente for retomada.
- "Desvio de escopo" do A14: eu tinha registrado como bloqueado até o
  A7 Discovery existir (precisaria de um "grafo aprovado" formal).
  msilva corrigiu — o mesmo julgamento por inferência que o A10 já usa
  em `escopo_descontrolado` (evidência, não prova) resolve isso sem
  precisar do A7. Decisão: "cabe agora, depois ajustamos quando existir
  o A7" — sai do backlog pós-PoC, vira candidata real pro
  `contracts.py` do A14 (ainda não implementada, sessão é wiki).
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC
  first.md` (seção "Aprofundado 2026-08-28"), `index.md`.

## [2026-08-28] synthesis | Desenho final de "saúde do portfólio" pro A10
- msilva corrigiu uma sugestão minha (A10 consumir o agregado do A14)
  citando o "anarchic first" já decidido em `Agent Flow.md` — nenhum
  agente deve depender de outro, entradas agnósticas. Redesenhado pra
  A10 recalcular tudo por conta própria.
- Pesquisa via WebSearch de frameworks de PMO (Tempo, Epicflow, P3M3)
  pra fundamentar dimensões, a pedido de msilva, em vez de eu inventar.
- Desenho final: 4 campos (`projects_with_alerts`, `risk_by_project`,
  `workload_by_project`, `trend`), todos deriváveis do que o A10 já
  busca (`Issue.project_id` + `linear_client.list_projects()`, sem
  query nova no Linear) — zero custo de LLM, puro `rules.py`, mesmo
  padrão de `summarize_backlog` que já existe. Validado por msilva
  ("faz sentido") depois de eu explicar concretamente o que cada campo
  contribui pra leitura gerencial (cobertura, concentração de risco,
  concentração de carga por projeto, tendência).
- Conferido contra `linear_client.py`/`a10/rules.py`/`a10/contracts.py`
  reais antes de desenhar, não por suposição.
- Nada implementado em código ainda — sessão é wiki. Updated:
  `decisions/2026-08-24 Build A10 and A14 together, PoC first.md`
  (mesma seção "Aprofundado"), `index.md`.

## [2026-08-28] decision | Implementação das duas candidatas iniciada
- Fechada a inconsistência entre "nenhuma sugestão entra agora" e "essa
  sai do backlog": msilva confirmou que as duas promovidas (portfolio
  health do A10, desvio de escopo do A14) entram em implementação agora,
  no repo `livemode-fluxo-agentico` — resto do feedback do Luís continua
  no backlog pós-PoC, sem mudança.
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC
  first.md` (nova seção "Implementação iniciada"), `index.md`.

## [2026-08-28] callout | Ideia: A14 ler repositórios de código
- msilva propôs, à parte do feedback do Luís: A14 acessar os
  repositórios dos projetos pra enxergar evolução real de código, não
  só o que o Linear registra.
- Diferença notada: é fonte de dado nova (Git/GitHub), não campo novo
  em cima do que já lemos — categoria diferente das duas promovidas
  antes. Ressalvas: mapeamento projeto→repo não é trivial (nem todo
  projeto tem repo 1:1); risco de virar métrica de vaidade (contagem de
  commits) se não for bem desenhado.
- Registrado como item próprio do backlog pós-PoC.
- **Confirmado com query real contra a API do Linear** (a pedido de
  msilva, "quero que você comprove sua teoria"): introspecção do tipo
  `Attachment` + query real na `PRO-16` (zero attachments — nomear
  branch certo não basta) + varredura das 409 issues do time (67, 16%,
  têm PR do GitHub vinculado de verdade, em 5 repos diferentes) + full
  metadata de um caso real (`PRO-481`: `status`, `mergedAt`, `closedAt`,
  `createdAt`/`updatedAt`, `repoName`). Confirma: Linear já expõe o
  vínculo issue↔PR nativamente, zero acesso a repositório necessário,
  mapeamento projeto→repo deixa de ser problema (é por issue).
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC
  first.md` (seção "Ideia registrada", refinada), `index.md`.

## [2026-08-28] synthesis | Hallucination de issue_id no A10: agent vs. workflow, fix escolhido
- Sessão de frontend achou tabela de sugestões do A10 divergindo da
  soma de `risk_by_project` — investigado e confirmado contra o cache
  real: 21 sugestões, 6 com `issue_id` inválido (28,6%), batendo com o
  ~29% já documentado no `PRO-480` (nunca corrigido).
- msilva cogitou migrar `agent` → `workflow` por causa disso. Discutido
  em chat: comparadas três opções (per-issue em Python, índice de
  posição, workflow) — concluído que o bug é de fidelidade de geração
  de string, não de controle de fluxo; `workflow` sozinho não resolve,
  só combinado com a mesma técnica de índice/identifier que já resolve
  dentro do `agent` atual, sem reabrir a decisão "agent, não workflow"
  de 2026-08-26 nem custar chamada de LLM extra (restrição explícita
  de msilva).
- Fix escolhido: `A10Suggestion` passa a pedir `issue_identifier`
  (curto, ex. "PRO-343") em vez de `issue_id` (UUID) — resolução em
  Python depois do `agent.invoke()`, suggestions não resolvidas
  marcadas `unresolved: True`.
- New: `syntheses/Taxa de hallucination de issue_id no A10.md` (linha
  de base registrada, comparação pendente pra depois do fix). Updated:
  `decisions/2026-08-24 Build A10 and A14 together, PoC first.md`
  (seção "Corrigido 2026-08-28"), `index.md`.

## [2026-08-28] decision | Registra a trava de domínio, retroativo
- A trava de domínio (Google OAuth, `middleware.js`, `auth_gate.py`)
  foi implementada nesta mesma sessão, mais cedo, mas nunca tinha sido
  registrada na wiki pessoal — só ficou nos commits do repo. Registrado
  agora, a pedido implícito de msilva ao perguntar sobre recuperar
  `thread_id` por e-mail (o que expôs o gap).
- Também registrado: msilva quer que o `thread_id` do chat siga a
  pessoa por e-mail, não por `localStorage`/UUID aleatório — precisa do
  middleware repassar o e-mail verificado pro backend (header
  `x-lm-user-email`, endpoint `GET /api/me` novo). **Adiado
  explicitamente** ("depois fazemos isso"), sem prazo.
- New: `decisions/2026-08-28 Trava de domínio no Fluxo Agêntico via
  Google OAuth.md`. Updated: `index.md`.

## [2026-08-31] refactor | A14 já lê PRs do GitHub — corrige backlog "pós-PoC" como já feito
- Pergunta de msilva: o projeto Fluxo Agêntico tem repositório vinculado
  no Linear? Não tinha nenhum — nem attachment, nem link. Registrado um
  link (`links` do projeto, via `save_project`) apontando pro repo
  `github.com/tech-livemode/livemode-fluxo-agentico` no projeto Fluxo
  Agêntico.
- Esclarecido que esse link é só decorativo — não é o mecanismo que dá
  aos agentes "acesso ao repo". Esse mecanismo é a integração GitHub
  nativa do Linear via `Issue.attachments` (`sourceType: "github"`), já
  investigada e confirmada em 2026-08-28.
- Lendo o repo `livemode-fluxo-agentico` direto (não relatado em
  nenhuma sessão de wiki até agora): a implementação dessa ideia,
  registrada como backlog pós-PoC em 2026-08-28, **já existe no
  código**. `linear_client.py` busca `attachments { nodes { sourceType
  metadata } }` nas duas queries de issues (`list_issues`,
  `list_project_issues`), parseia num modelo `GithubPR`, e
  `a14/rules.py::detect_code_signals()` já consome isso — sinaliza
  `pr_aberto_ha_muito_tempo` e `concluida_sem_merge`.
- O que ainda falta não é código: é o GitHub App instalado na org
  (`tech-livemode`) cobrir os repos que se quer que o A14 enxergue —
  configuração de admin (`github.com/organizations/tech-livemode/
  settings/installations`), fora do alcance de qualquer sessão de
  código ou de wiki.
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC
  first.md` (seção "Corrigido 2026-08-31"), `index.md`.

## [2026-08-31] refactor | Conta certa pra conectar é `tech-livemode`, não a org já ativa
- Tentei verificar se msilva já tinha conectado o GitHub App sob
  `tech-livemode`: `gh` (autenticado como essa conta) não tem escopo
  pra listar installations (precisa de auth como o App, não PAT);
  browser não estava logado; `livemode-fluxo-agentico` tem zero PRs
  abertos, então não há attachment real pra testar contra o Linear.
- **Corrigido o link dado antes**: `tech-livemode` é conta de usuário
  (`gh api users/tech-livemode` → `"type":"User"`), não Organization —
  `github.com/organizations/.../settings/installations` estava errado.
  Certo: `github.com/settings/installations`, logado como `tech@livemode`.
- **msilva corrigiu**: `livemode-fluxo-agentico` está na conta pessoal
  `tech-livemode`, que **não** é a mesma já conectada ao Linear — essa
  é uma organization separada (`livemode-org`, confirmado real Org via
  API). Reconcilia um dado estranho: `livemode-roteiros-nextjs` (um dos
  repos com PR vinculado no teste de 2026-08-28) hoje também pertence a
  `tech-livemode`, mas provavelmente foi transferido pra lá depois do
  teste — transferência de repo não carrega a autorização do App
  junto. **Nenhuma evidência de que `tech-livemode` já esteja
  conectado**; precisa ser feito do zero.
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC
  first.md` (mesma seção, addendum).

## [2026-08-31] refactor | Repo transferido pra livemode-org, contorna a conexão de conta
- msilva transferiu `livemode-fluxo-agentico` pra
  `github.com/livemode-org/livemode-fluxo-agentico` — a organization já
  conectada ao GitHub App do Linear — em vez de conectar `tech-livemode`
  do zero.
- Ajustes: remote local (`git remote set-url origin git@github.com:
  livemode-org/livemode-fluxo-agentico.git`, confirmado via `gh api`);
  link do repo nos resources do projeto Fluxo Agêntico no Linear
  (`save_project`, novo link apontando pra `livemode-org`). O link
  antigo (`tech-livemode`) não pôde ser removido — `delete_attachment`
  não reconheceu o ID do resource tipo `link` de projeto — fica como
  entrada morta duplicada, remoção manual pendente na UI do Linear.
- Ainda sem PR real aberto no repo, então a verificação ponta a ponta
  contra `Issue.attachments` no Linear continua pendente.
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC
  first.md` (seção "Resolvido 2026-08-31"), `projects/Agent Flow.md`
  (correção inline no callout do repositório), `index.md`.

## [2026-08-31] decision | A10/A14 caminham pra proatividade real (gatilho + publicação sem gate)
- Discussão em chat: proatividade quebrada em três eixos — gatilho
  (quando roda), publicação (o que acontece com o resultado), julgamento
  (já resolvido antes nos dois agentes).
- Decidido: **gatilho** por Vercel Cron diário (sem infra nova, deploy já
  é Vercel); **publicação** sem gate de pré-aprovação — A14 no status
  update nativo do projeto no Linear, A10 em comentário na issue;
  correção acontece depois, publicamente (Linear já posta status update
  no Slack).
- Confirmado ao vivo (schema da tool + tentativa de leitura): status
  update de projeto no Linear não tem estado de rascunho — sem gate é a
  única opção que o objeto oferece, não uma escolha contra um recurso
  nativo existente.
- Regras de conteúdo pro A10 (reduzir custo social de errar em público,
  já que não há gate): nunca citar o assignee; critérios de julgamento
  viram pergunta, não veredito; critérios factuais continuam diretos.
  Controle de ruído (skip-se-nada-mudou no A14, dedupe/cooldown no A10)
  vira requisito com cron diário.
- Handoff de implementação (mutations novas em `linear_client.py`,
  módulos novos `a10/formatting.py`/`a10/memory.py`, tabela
  `a10_posted_suggestions`, `crons` no `vercel.json`) discutido em chat,
  **não escrito como arquivo no repo** — por pedido explícito de msilva.
- Em aberto: cooldown de dedupe do A10 (dias); nomes exatos dos campos
  GraphQL de `commentCreate`/`projectUpdateCreate`; onde vive a rota de
  cron.
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC
  first.md` (seção "Proatividade decidida 2026-08-31"), `projects/Agent
  Flow.md` (novo tip), `index.md`.

## [2026-08-31] refactor | A10/A14 proativos implementados via subagente em pairing
- Criado um subagente (Agent tool) primed com o handoff completo da
  decisão acima, seguindo a mesma regra do `HANDOFF.md` do repo
  (`livemode-fluxo-agentico`): mostrar código, esperar confirmação antes
  de cada arquivo, nunca implementar sozinho.
- Ao longo da sessão, três itens que estavam em aberto na decisão foram
  fechados em chat: cooldown do A10 em 7 dias; schema real de
  `commentCreate`/`projectUpdateCreate` confirmado por introspecção ao
  vivo; rota de cron virou `cron.py` novo, não `gateway.py`/`main.py`
  como cogitado antes (`main.py` não é mais o orquestrador — isso migrou
  pra `report.py::main()` em algum commit não registrado nesta wiki até
  agora).
- Nova decisão de escopo, no meio da sessão: publicação proativa restrita
  a uma constante `PROACTIVE_SCOPE_PROJECT_IDS` em `cron.py` (só o
  Project Fluxo Agêntico por enquanto) — msilva não queria afetar
  projetos de colegas antes de validar. A10 continua analisando o
  backlog do time inteiro, só o comentário é filtrado; A14 filtra
  cálculo e publicação juntos. Cogitou-se resolver via a Linear
  Initiative de mesmo nome (existe, id `24fa95ef-...`), descartado a
  favor do filtro arbitrário simples — expansão fica manual.
- Achado no caminho: `middleware.js` (trava de domínio) bloquearia o
  próprio cron sem uma exceção pra `/api/cron/` — corrigido junto.
- Implementação completa: novos `a10/formatting.py`, `a14/formatting.py`,
  `a10/memory.py`, `cron.py`; editados `linear_client.py`, `a14/rules.py`,
  `db.py`, `a10/seed_prompt.py`, `gateway.py`, `middleware.js`,
  `vercel.json`. Todos compilando limpo, nada testado em runtime, nada
  commitado no repo do código.
- Pendências fora de código, só msilva resolve: `CRON_SECRET`; promover
  label `production` no Langfuse (sem isso a regra de anonimização/
  pergunta do A10 não entra em vigor); checar limite de cron do plano
  Vercel; testes (adiados pra depois da validação manual).
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC
  first.md` (seção "Implementado 2026-08-31"), `index.md`.

## [2026-09-01] decision | A10 e A14 ganham acesso real ao GitHub
- Retroativo: cobre trabalho de código feito em 2026-08-31 no repo
  `livemode-fluxo-agentico` (commits `8b6059d`, `e376031`) — só agora
  documentado na wiki.
- A14 respondia "não tenho acesso ao repositório" no chat; só existia
  sinal de PR via citação de identifier. Decisão: quatro capacidades
  novas pros dois agentes (arquivos, commits, PRs/CI, métricas).
- Mapeamento projeto→repo via `Project.externalLinks` nativo do Linear,
  não dict manual; link do Linear é fonte de verdade completa
  (org/repo). Sem Checks API (não existe pra fine-grained PAT nesse
  contexto) — CI só via Commit Status legado. `ref` opcional como
  escape hatch pra branch padrão desatualizada (`main` quase vazio,
  trabalho real em `langgraph`).
- `list_branches` faltou na primeira passada — achado inspecionando um
  trace real do Langfuse via API pública (sem tool dedicado no
  ambiente), não por teste unitário.
- Discutido em pair programming (mostrar trecho, aguardar aprovação,
  então escrever+testar), por pedido de msilva.
- **Mesma sessão, 2026-09-01**: revisão apontou `a10/tools.py` e
  `a14/tools.py` misturando tools de domínio genuíno com a wiring de
  acesso a repo (formatação de resposta do `github_client` duplicada
  quase idêntica nos dois arquivos). Extraída pra `repo_tools.py`
  (módulo compartilhado, raiz do repo) — commit `4968e20`, testado
  ponta a ponta contra dados reais antes de commitar.
- Tracked em Linear como PRO-488 (Done).
- New: `decisions/2026-08-31 A10 e A14 ganham acesso real ao GitHub.md`.
- Updated: `projects/Agent Flow.md` (novo tip), `index.md`.

## [2026-09-01] synthesis | Como deve funcionar o molde de agente
- Registrada a questão trazida por msilva após conversa com Luís: ter um molde
  reutilizável de agente que também sustente configuração não programática.
- Hipótese inicial, ainda não decidida: separar molde, instância e runtime; o
  molde descreve contrato, capabilities, permissões, memória, critérios de
  sucesso e schema da Soul, não apenas um prompt-base.
- Mantida em aberto a investigação seguinte: o que compõe a Soul e como seus
  atributos devem virar comportamento observável.
- New: `syntheses/Como deve funcionar o molde de agente.md`.
- Updated: `concepts/Agent Harness Template.md`, `index.md`.

## [2026-09-01] decision | Modelar SOUL em tabelas com composição plana
- SOUL separada do `system_prompt` da tarefa e do Prompt Management do
  Langfuse; o harness combina as fontes somente no contexto de execução.
- V1 decidido com duas tabelas: `soul_versions` (conteúdo textual direto,
  versões imutáveis, `fragment` ou `profile`) e `soul_composition` (join table
  ordenada por `position`).
- Composição plana; fragments não herdam de outros fragments; atualização não
  propaga silenciosamente para profiles ou agentes.
- YAML descartado como fonte de verdade e campos comportamentais aninhados
  adiados. Langfuse recebe versão/metadados para tracing, não guarda a entidade
  canônica.
- A instrução posterior de implementar em A10/A14 foi corrigida por msilva:
  esta operação registra somente a decisão na wiki, sem mudança no código.
- New: `decisions/2026-09-01 Modelar SOUL em tabelas com composição plana.md`.
- Updated: `concepts/Agent Harness Template.md`, `syntheses/Como deve funcionar
  o molde de agente.md`, `index.md`.

## [2026-09-01] decision | A10 para de comentar em issue, publica status update agregado
- Luís (relatado por msilva em chat): comentário automático do A10 por issue
  polui a issue. Reverte só o "onde" da publicação decidida em 2026-08-31 —
  gatilho (cron diário) e julgamento (critérios) continuam iguais; A14 (status
  update nativo de projeto) não muda, nunca foi alvo da reclamação.
- Novo desenho: A10 troca `commentCreate` por `(issue, critério)` por um post
  agregado por projeto via `projectUpdateCreate` (mesma mutation que o A14 já
  usa), agrupado por critério, linkando cada issue em vez de comentar nela.
  Cooldown/dedupe de 7 dias continua por `(issue_id, criterio)`.
- Implementado em `livemode-fluxo-agentico` na mesma sessão: `linear_client.py`
  perde `create_comment`; `create_project_update` passa a devolver `(id, url)`;
  `a10/formatting.py` ganha `format_portfolio_digest` (substitui
  `format_suggestion_comment`); `cron.py` agrupa por projeto em vez de por
  sugestão; stats renomeadas (`a10_comments_published` →
  `a10_suggestions_published`/`a10_digests_published`); frontend
  (`a10-page.tsx`, `cron-run-summary.tsx`, `types.ts`) segue o mesmo renome.
  Tabela/coluna Postgres `a10_posted_comments`/`comment_url` mantidas por nome
  (detalhe interno). Testes e `tsc --noEmit` passam; ainda não commitado no
  repo, nem testado contra o Linear de verdade.
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC first.md`,
  `projects/Agent Flow.md`.

## [2026-09-01] query | Replicar a camada de ontologia da Bossabox no Fluxo Agêntico
- msilva perguntou como replicar a lógica de "camada de ontologia" (OS V2,
  vocabulário comum tool-agnostic) a que a [[Bossabox Engagement]] chegou.
- Resposta cruzou três peças já existentes no Fluxo Agêntico que são a mesma
  lógica em miniatura — contrato/ports-and-adapters
  ([[Vocabulário do Fluxo Agêntico]]), [[Agent Harness Template]], e o
  próprio [[Como deve funcionar o molde de agente]] — contra duas lacunas
  reais: o mapeamento DTO≠domínio
  só existe para o Linear, e "sinal"/"memória do sistema agêntico" não tem
  dono.
- Filed como seção nova em [[Como deve funcionar o molde de agente]] (a
  pergunta já tinha lugar natural ali, entre as questões em aberto), não como
  synthesis separada — reasoning curto o suficiente para caber na página-mãe.
- Updated: `syntheses/Como deve funcionar o molde de agente.md`, `index.md`.

## [2026-09-01] refactor | Pointer do molde de agente / SOUL / ontologia Bossabox em Agent Flow
- msilva perguntou se o cruzamento com a ontologia da Bossabox merecia mais
  registro; confirmado que era só wiki (nenhuma issue no Linear). Revisando
  [[Agent Flow]] pra decidir onde, achado um gap real: a página-mãe não tinha
  nenhum callout apontando pro trabalho de
  [[Como deve funcionar o molde de agente]] nem pra
  [[2026-09-01 Modelar SOUL em tabelas com composição plana]], apesar de
  ambos serem do mesmo dia e do mesmo projeto.
- Adicionado callout `[!tip]` em [[Agent Flow]], seguindo o padrão dos demais
  pointers cronológicos, cobrindo molde + SOUL + o cruzamento com a
  [[Bossabox Engagement]].
- Updated: `projects/Agent Flow.md`, `index.md`.

## [2026-09-01] lint | Auditoria completa do vault
- Health check só de leitura, dois agentes em paralelo (estrutural +
  conteúdo), reportado a msilva antes de qualquer alteração — nenhuma página
  foi tocada nesta entrada.
- **Frontmatter/staleness/links/raw**: nenhum campo obrigatório faltando,
  nenhuma página `active` desatualizada >30 dias, zero orfãs, zero link
  quebrado vivo (as strings sem match são citações históricas dentro do
  próprio `log.md` ou o exemplo ilustrativo em `CLAUDE.md`), zero raw sem
  cobertura exceto um `.txt` vazio (`Novo(a) Documento de Texto.txt`, lixo do
  Explorer, sem conteúdo pra ingerir). Achado à parte: BOM UTF-8 antes do
  `---` de frontmatter em `projects/Agent Flow.md`, `people/Maria Fernanda
  Lemos.md` e a meeting-prep de Mafê/João Victor 2026-08-25 — não quebra o
  parsing hoje, mas vale normalizar na próxima passada por esses arquivos.
- **`[!msilva]` sem tratar**: nenhum — os únicos 4 hits de `[!msilva]` no
  vault são citações em prosa de callouts já resolvidos e apagados
  ([[Agent Harness Template]],
  [[2026-08-19 Identify proxy apps by URL path, not header]]), confirmando o
  lint anterior de 2026-08-27.
- **Contradições internas** (páginas com 3+ commits, lidas por inteiro) — 12
  achados reais, entre eles: [[Agent Flow]] com `phase: research` no
  frontmatter contra callouts recentes de PoC/produção; checklist marcado
  `[x]` em [[Airtable Proxy]] contradizendo prosa "não confirmado" ao lado;
  [[Como deve funcionar o molde de agente]] com o disclaimer "Soul não é o
  escopo desta página" já defasado pela própria seção de SOUL V1 adicionada
  no mesmo dia; duas 1:1s com Gabrielle (2026-08-14, 2026-08-20) com
  "Questões em aberto" desatualizado frente a "Commitments" mais recente na
  mesma página; [[Farol]] com "engine nunca foi nomeado" apesar de seção
  posterior já nomear BigQuery; [[LiveScript]] e a synthesis do header
  `X-App-Id` com seções "em aberto" que outras páginas (inclusive a própria
  [[Airtable Proxy]]) já responderam. Lista completa com os 12 arquivos e
  trechos no transcript da sessão — não reproduzida aqui por tamanho.
- **Decisão aberta numa página, resolvida noutra**: confirmado um caso real —
  `syntheses/How LiveScript sends the proxy X-App-Id header.md` (status
  `superseded`) ainda lista "o proxy sobrescreve o Authorization?" como
  questão aberta, mas [[Airtable Proxy]] e [[LiveScript]] já respondem que sim
  (confiança: provável).
- Nenhuma correção aplicada ainda — decisão de quais achados corrigir agora
  fica com msilva.

## [2026-09-01] decision | Atacar a lacuna de memória do sistema agêntico primeiro
- msilva decide, entre as duas lacunas de ontologia identificadas no query
  anterior, priorizar "memória do sistema agêntico sem dono" sobre
  "DTO≠domínio só existe pro Linear" — a primeira não tem nem padrão nem dono,
  a segunda já tem `linear_client.py` como modelo pra copiar.
- Como Luís já havia pedido explicitamente, em 2026-08-20, para não desenhar
  memória antes de assentar quais entidades existem (ver
  [[Vocabulário do Fluxo Agêntico]]), o trabalho criado não é desenho direto
  — é revisitar com
  ele se essa objeção ainda se sustenta, agora que A10/A14 estão em construção
  e o molde de agente está sendo fechado.
- Criado spike [PRO-517](https://linear.app/projetos-livemode/issue/PRO-517/revisitar-se-ja-da-pra-desenhar-a-memoria-compartilhada-dos-agentes)
  no projeto Fluxo Agêntico (team Projetos-livemode): Priority High, Estimate
  XS, assignee msilva, sem parent/blocked-by (evita presumir se o molde/SOUL é
  o lugar certo pra memória antes da pergunta ser respondida).
- Updated: `syntheses/Como deve funcionar o molde de agente.md`,
  `projects/Agent Flow.md`, `index.md`.

## [2026-09-01] refactor | Unificar as duas representações de PR (Lacuna 1)
- Auditoria pedida por msilva sobre a Lacuna 1 (DTO≠domínio só existe pro
  Linear), desta vez lendo o código real do repo `livemode-fluxo-agentico`
  (`linear_client.py`, `repo_tools.py`, `github_client.py`, `a10/tools.py`),
  não só a hipótese registrada antes na wiki.
- Achado: não é silo completo — `linear_client.Issue.github_pr: GithubPR`
  já é um ponto de integração real. O problema concreto era outro: PR
  modelado duas vezes sem relação — `GithubPR` (status/url/repo_name/datas)
  vs. o dict solto de `get_pr_status`/`repo_pr_status`
  (number/title/author/draft/review_status/ci_status).
- `Issue`/`Project`/`Milestone` confirmados como já corretamente genéricos
  (sem shape do Linear vazando no tipo) — não precisam de trabalho agora;
  não há hoje uma segunda fonte de tickets competindo por esses conceitos.
  O resto do dado do GitHub (arquivos, commits, branches) fica cru de
  propósito — é "sinal" pro LLM julgar, não domínio, per
  [[Vocabulário do Fluxo Agêntico]].
- Fix aplicado no repo `livemode-fluxo-agentico`: `GithubPR` ganhou os
  campos que só existiam no dict solto (todos opcionais);
  `github_client.get_pr_status` devolve `list[GithubPR]`;
  `repo_tools.repo_pr_status` serializa pra dict só na borda
  (`model_dump(mode="json")`), mesmo padrão de `list_issues()` em
  `a10/tools.py`. Imports verificados, suite `a10.test_agent` (unittest)
  passa. **Não commitado no repo de código** — já havia bastante trabalho
  pendente de outras sessões (SOUL, `db.py`, frontend) sem relação com esta
  mudança; decisão de commit fica com msilva.
- Correção de nome encontrada de passagem: a wiki citava `a14/memoria.py`;
  o arquivo real é `a14/memory.py`. Corrigido em
  `syntheses/Como deve funcionar o molde de agente.md` (este `log.md` é
  append-only, mantém a citação antiga como estava).
- Updated: `syntheses/Como deve funcionar o molde de agente.md`,
  `projects/Agent Flow.md`, `index.md`.

## [2026-09-01] lint | Correção dos 12 achados de contradição interna
- msilva confirmou ("sim") pra aplicar as correções do lint anterior. BOM
  UTF-8 removido de `projects/Agent Flow.md`, `people/Maria Fernanda
  Lemos.md` e a meeting-prep de Mafê/João Victor 2026-08-25.
- Corrigidas 10 das 12 contradições internas reportadas (2 revisadas e
  descartadas como falso-positivo, já coerentes na leitura completa):
  [[Agent Flow]] (`phase: research` → `build`, abstract atualizado — nota:
  esta mesma correção acabou também dentro do commit anterior
  `decision | Atacar a lacuna de memória...`, feito por uma sessão paralela
  no mesmo working tree enquanto esta correção estava em andamento — sem
  perda de conteúdo, só um commit com escopo misto); [[Airtable Proxy]]
  (checklist `[x]` reconciliado com o que o resto da página já confirma:
  `hasFilter`/`hasFieldProjection`/`bytes` capturados, `recordCount` ainda
  genuinely aberto); [[Como deve funcionar o molde de agente]] (disclaimer
  de escopo da Soul datado, não mais contradizendo a seção SOUL V1 —
  também capturada no commit misto acima); duas 1:1s com
  [[Gabrielle Ferreira]] (2026-08-14: pergunta de deadline fechada por
  prática, não
  por reunião; 2026-08-20: `PRO-94` marcado resolvido no mesmo dia,
  espelhando o Commitments); a decisão de `PRO-392` em waves (linguagem
  "objetivo real" reescrita como superada pela seção Resolvido);
  `concepts/Packaging as skills.md` (frase sobre logs "crowded out" riscada,
  apontando pra nota que já retratava isso); [[LiveScript]] (seção de
  escopo do `X-App-Id` marcada como terminologia desatualizada, conteúdo
  ainda válido); a synthesis do header `X-App-Id` (pergunta sobre overwrite
  de Authorization marcada respondida por [[Airtable Proxy]]/[[LiveScript]];
  seções Open Questions/Rollout marcadas como histórico, não mais gate
  vivo); [[Farol]] (database "nunca nomeado" corrigido — já nomeado BigQuery
  na seção Progress; sinalizados, sem resolver, o aparecimento não
  explicado de Itaú no escopo e a divergência entre "cópia do banco" vs.
  "acesso ao BigQuery" como mecanismo de handoff); a meeting de discovery
  da Bossabox (pergunta "quem falou o quê" marcada como fechada por
  escolha, não por resposta, 2026-08-26); status da meeting-prep
  `Meeting prep - Agent Flow discovery with Carol - 2026-08-24.md`
  alinhado pra `superseded` (a reunião já aconteceu, mesma situação de
  `Meeting prep - first agent decision.md`).
- **Descartados como falso-positivo**: a suposta contradição no rate-limit
  do Linear na 1:1 de 2026-08-18 com Gabrielle (é sequência cronológica
  coerente: já bateu o teto uma vez, hoje sem bater graças ao trial); a
  suposta contradição em `people/Carolina Bezerra.md` entre recusar um
  ranking formal dos 14 agentes e dar opiniões pontuais sobre projetos
  específicos (são coisas diferentes, não contradição).
- Achado do lint anterior **não corrigido, por regra do schema**: o `.txt`
  vazio em `raw/` (`Novo(a) Documento de Texto.txt`) não foi apagado —
  `raw/` só é tocado sob direção explícita de msilva.
- **Efeito colateral observado**: duas sessões Claude Code paralelas
  (`work-98`, `work-8c`, via `ListAgents`) estão ativas no mesmo working
  tree; uma delas commitou `decision | Atacar a lacuna de memória do
  sistema agêntico primeiro` no meio desta correção, capturando de
  carona as edições já feitas em [[Agent Flow]] e
  [[Como deve funcionar o molde de agente]]. Sinalizado a msilva; nenhuma
  edição foi perdida.
- Updated: `concepts/Packaging as skills.md`, `decisions/2026-08-27
  Implementar PRO-392 em waves, mas em pair programming.md`,
  `meetings/2026-08-14 1-1 Matheus - Gabrielle.md`, `meetings/2026-08-20
  1-1 Matheus - Gabrielle.md`, `meetings/2026-08-25 Bossabox AI
  transformation discovery.md`, `meetings/Meeting prep - Agent Flow
  discovery with Carol - 2026-08-24.md`, `projects/Airtable Proxy.md`,
  `projects/Farol.md`, `syntheses/How LiveScript sends the proxy X-App-Id
  header.md`, `systems/LiveScript.md`, plus BOM-only touches on
  `people/Maria Fernanda Lemos.md` and the Mafê/João Victor meeting-prep.

## [2026-09-01] synthesis | Workflow autônomo guiado por vocabulário interno, adapters na escrita
- msilva trouxe em chat uma reformulação da "Lacuna 1" (DTO≠domínio só
  resolvido pro Linear) como princípio arquitetural geral: qualquer agente
  do Fluxo Agêntico deveria ter um fluxo de trabalho autônomo guiado pelo
  vocabulário/ontologia interna (issue, milestone, PR), não pela API nativa
  da ferramenta em que grava — o mesmo padrão ports-and-adapters já usado
  na entrada (Trigger/Input), agora nomeado explicitamente pro lado da
  saída, um adapter por plataforma-alvo.
- Exemplo dele: mandar ao A14 um arquivo detalhando um projeto e o agente
  gerar toda a config (projeto, milestones, issues) em qualquer plataforma
  de PM. Confirmado em perguntas de esclarecimento: escopo é geral (todo
  agente que escreve externamente, não só A14); Jira é só exemplo
  ilustrativo, sem alvo real hoje (AIRTABLEGC é legado, migrando pro
  Linear).
- Não é capacidade nova — é a mesma lacuna já registrada e ainda não
  desenhada com Luís. Sem decisão tomada; registrado como refinamento.
- Updated: `syntheses/Como deve funcionar o molde de agente.md`,
  `index.md`.

## [2026-09-02] synthesis | Vocabulário de domínio partido em três camadas
- Discussão em chat, puxada por msilva questionando os próximos passos do
  Agent Flow, resolve a questão em aberto que a generalização de 2026-09-01
  ("adapters também na escrita") tinha deixado pendente: o molde carrega o
  vocabulário de domínio compartilhado, ou é camada separada?
- **Resolvido**: molde (contrato comportamental — Trigger/Input/Harness/
  Output, invariantes por instância) e vocabulário de domínio são eixos
  diferentes; nenhum vive dentro do outro.
- **"Vocabulário de domínio" estava cobrindo duas coisas sob um nome só**,
  travando a resposta — partido em chat, com msilva testando e corrigindo
  cada hipótese:
  1. Semântica mecânica de campo (o que `Issue`/`state_type` significam) —
     **não precisa de fragment nem skill dedicados** se o adapter for
     exposto como Tool: o schema da tool (nomes, tipos, descriptions) já
     entrega o vocabulário ao modelo via tool-calling. Regra de negócio hoje
     hardcoded (`a10/tools.py: CLOSED_STATE_TYPES`) deveria idealmente virar
     campo computado no tipo (`Issue.is_closed`) em vez de exigir texto à
     parte — uma fonte só, sem risco de divergência.
  2. Metodologia de estruturação de demanda (como decompor em project/
     milestones/issues) — **essa sim precisa de fragment/skill**, e
     msilva confirmou o ponto chave: deliberadamente **independente de
     qualquer adapter**, mesma separação ports-and-adapters aplicada à
     lógica de domínio em si. Candidata a fragment compartilhado entre
     agentes que estruturam demanda (A7, A14, possivelmente A2) —
     `soul_composition` já suporta reuso n:n de um fragment entre profiles,
     sem infra nova; msilva confirmou que fragments compartilhados são
     aceitáveis quando fizer sentido, não é regra fixa contra
     compartilhamento.
- Critério geral registrado pra fragment-vs-skill: sempre relevante e
  pequeno → fragment; às vezes relevante ou grande → skill (mesmo lever de
  narrow fetching já validado no A10).
- Confirmado, de passagem: hoje não existe segundo sistema de registro além
  do Linear — o item "estender DTO-vs-domínio pros demais sistemas" (do
  "Caminho prático" registrado em 2026-09-01) fica dormente até um aparecer
  de fato.
- Duas novas questões em aberto registradas na página: quais agentes de fato
  compartilham a metodologia de estruturação de demanda (não confirmado com
  Luís); se vale migrar `CLOSED_STATE_TYPES` pra campo computado agora ou só
  quando uma segunda fonte de tickets entrar.

## [2026-09-02] ingest | Estado real de A10/A14, auditado direto no repo `livemode-fluxo-agentico`
- msilva perguntou "como está a arquitetura dos agentes A10 e A14?" e depois
  pediu explicitamente pra buscar no código, não só na wiki. Lido o repo
  (`C:\Users\msilva\projects\livemode-fluxo-agentico`, branch `langgraph`):
  `domain.py`, `linear_adapter.py`, `a10/`+`a14/` (`contracts.py`,
  `agent.py`, `rules.py`), `soul/` (`contracts.py`, `render.py`, `store.py`,
  `api.py`), `db.py`, `gateway.py`, `cron.py`, `HANDOFF.md`, `git log`.
- Achado central: o código está bem à frente do último ponto que a wiki
  registrava (SOUL "desenhada, não implementada", 2026-09-01). Nenhuma
  síntese ou decisão cobria: SOUL em produção com dashboard admin e trava de
  confirmação pra `production` (histórico de promoção com rollback);
  anticorruption layer formalizada (`domain.py`+`linear_adapter.py`, mais
  explícita do que a Lacuna 1 tinha auditado); chat com memória real via
  `PostgresSaver` pros dois agentes (não estava previsto — virou dashboard
  interativo, não só CLI/relatório); troca de modelo pra `gpt-5.6-luna` via
  API Responses; digest por projeto do A10 confirmado publicando de verdade
  (`cron.py`), não só decidido; harness de avaliação real no Langfuse
  (Datasets/Experiments, `soul/eval_*.py`).
- Sem `[!msilva]` callouts pendentes encontrados na varredura inicial desta
  sessão (os 4 hits de `[!msilva]` no vault continuam sendo citações de
  callouts já resolvidos e apagados, mesmo achado do lint de 2026-09-01).
- Updated: `decisions/2026-09-01 Modelar SOUL em tabelas com composição
  plana.md` (seção "Implementação" nova, itens de "Consequências e questões
  restantes" resolvidos), `projects/Agent Flow.md` (callout novo),
  `concepts/Vocabulário do Fluxo Agêntico.md` (termos SOUL/fragment/profile/
  promoção adicionados ao glossário; open question sobre "memória do
  sistema agêntico" corrigida — só a fatia de sinal entre agentes segue sem
  dono), `index.md`.
- Updated: `syntheses/Como deve funcionar o molde de agente.md`, `index.md`.

## [2026-09-02] refactor | Prep do 1:1 Matheus × Carol
- msilva tem 1:1 hoje com Carol Bezerra (evento "Matheus x Carol", 15h). Achada
  na DM do Slack a mensagem dela de 2026-08-28 pedindo os combinados do
  onboarding em 4 categorias (em andamento/Setembro, não iniciado mas
  prioridade, novo a cobrir, perdeu o sentido) mais feedback positivo/negativo
  das primeiras semanas e do gerenciamento.
- New: `meetings/Meeting prep - 1-1 Matheus - Carol - 2026-09-02.md` —
  rascunho das 4 categorias puxado do estado atual de [[Airtable Proxy]] e
  [[Agent Flow]] (índice já auditado no código nesta mesma sessão, ver entrada
  acima). Seção de feedback deixada como prompts em aberto, não preenchida —
  é reflexão do msilva, não algo a inventar.
- Updated: `index.md`.

## [2026-09-02] ingest | 1:1 Matheus - Luís (Granola)
- Ingerido `https://notes.granola.ai/t/1507add0-8198-46aa-bbe2-009dc860a684-009c2hma`
  (data confirmada via metadata `og:image` da própria página: 2026-09-02).
  Notas estruturadas do Granola, sem transcrição verbatim.
- Correção de atribuição feita por msilva ao revisar: as notas descreviam os
  dois primeiros itens de "próximos passos" como tarefas do Luís; na real,
  foi Luís quem pediu que msilva fizesse essas análises.
- Linear: novos comentários em `PRO-84` (Deploy em produção Cloud Run — VM
  vs. Cloud Run reaberto) e `PRO-87` (backend de telemetria — Grafana
  hospedado vs. Cloud Monitoring); nova issue
  [PRO-518](https://linear.app/projetos-livemode/issue/PRO-518/verificar-se-o-proxy-funciona-com-sdks-fora-do-node-ex-python)
  pra compatibilidade do proxy com SDKs fora do Node (Task, time
  Projetos-livemode, projeto Proxy do Airtable, atribuída a msilva).
- New: `meetings/2026-09-02 1-1 Matheus - Luís.md`.
- Updated: `decisions/2026-08-21 Deploy Airtable Proxy privately behind VPN.md`
  (callout de reabertura), `projects/Airtable Proxy.md` (callout de topo +
  opções de telemetria/SDK no "Questions still genuinely open"),
  `projects/Agent Flow.md` (callout novo sobre o debate PM vs. Portfolio),
  `people/Luís Fernandez.md` (nova linha de atividade), `index.md`.

## [2026-09-02] decision | A10 para de expor detalhe de issue, encaminha pro A14

Continuação, mesma sessão, do debate PM vs. Portfolio registrado no ingest
acima. Discutido em chat com msilva até fechar o exemplo concreto de Luís
("A10 olha o portfólio como um todo; detalhe de issue é com o A14") e
implementado no repo `livemode-fluxo-agentico` (branch `langgraph`, commit
`aa8d89a`), não só planejado.

- Código: `a10/formatting.py` (digest conta por critério, não lista mais
  issue por issue), `a10/contracts.py` (`A10PublicOutput`, sem
  `suggestions`), `a10/api.py` (`/a10/run` devolve a forma pública),
  `a10/tools.py` (`include_list_issues` → `include_issue_detail`, chat perde
  tools de repo por issue), `a10/agent.py` (cache injetado no chat exclui
  `suggestions`), `a10/seed_prompt.py` (regra de redirecionamento pro A14),
  `frontend/src/pages/a10-page.tsx` + `overview-page.tsx` +
  `frontend/src/api/types.ts` (tabela de issues removida do dashboard).
- Testado ao vivo: subiu API+frontend locais, confirmou tabela sumida do
  dashboard, publicou o prompt novo no Langfuse (label `development` —
  `production` ainda pendente) e testou o chat conversando de verdade —
  pergunta de issue específica foi redirecionada pro A14, pergunta agregada
  respondeu normal. `eval_datasets.py` apareceu modificado no working tree
  (processo dev já rodava antes da sessão, provavelmente outra janela de
  msilva) — não tocado, deixado de fora do commit.
- New: `decisions/2026-09-02 A10 para de expor detalhe de issue, encaminha
  pro A14.md`.
- Updated: `projects/Agent Flow.md` (callout de aberto → resolvido, linkando
  a decisão), `people/Luís Fernandez.md` (fecho da linha de atividade),
  `index.md`.

## [2026-09-03] refactor | Pendência `CRON_SECRET` corrigida, verificada direto no repo
- msilva perguntou como gerar a secret; antes de dar o script, conferi
  `livemode-fluxo-agentico` (branch `langgraph`) e `vercel env ls
  production` — `CRON_SECRET` já está setado nos dois lugares (`.env`
  local e Vercel production, adicionado ~2026-09-01). A wiki registrava
  como pendente sem nunca ter capturado a resolução.
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC first.md`
  — callout inline corrigindo o item da lista de pendências, sem apagar o
  registro original. Restam as outras duas: label `production` no
  Langfuse e limite de cron do plano Vercel.

## [2026-09-03] query | Checando as outras duas pendências do cron (label Langfuse, limite Vercel)
- Query ao vivo na API pública do Langfuse (`/api/public/v2/prompts/<nome>`)
  pros dois prompts: `a10-portfolio` e `a14-pm-agent` têm label `production`
  preso na **versão 3**, enquanto `development`/`latest` já está na
  **versão 6** — o cron em produção roda uma versão defasada, sem a regra
  de redirecionamento pro A14 de
  [[2026-09-02 A10 para de expor detalhe de issue, encaminha pro A14]].
  Pendência confirmada real, ainda em aberto.
- Limite de cron do plano Vercel: `vercel.json` só define um cron diário;
  o projeto vive num team (`livemodes-projects`, exige Pro+), folga grande
  o suficiente pra não ser risco. Considerado fechado (sem confirmar
  billing direto, só por dedução).
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC first.md`
  — dois callouts novos com os achados.

## [2026-09-03] decision | Cron do A10/A14 falhava em silêncio quando o Postgres caía — achado, corrigido e validado
- Origem: msilva reportou um erro de login pontual (`auth_gate.py`, loop
  reproduzível de 5 tentativas, autorresolvido, causa não confirmada).
  Investigando os logs da Vercel no caminho, achado algo mais sério: o cron
  diário das 07:00 UTC de hoje tinha falhado de verdade —
  `psycopg.errors.ConnectionTimeout` contra o Postgres (Supabase) derrubava
  o app inteiro no lifespan (`init_db()` sem try/except, sem
  `connect_timeout` explícito) — nenhum digest publicado, nenhum rastro
  além dos logs brutos (o histórico do dashboard também depende do
  Postgres).
- Causa raiz (fundamentada no código, não confirmada do lado do Supabase):
  sem timeout de conexão; `init_db()` roda toda a migração (DDL completo +
  setup do PostgresSaver + seed da SOUL) em todo cold start, não só na
  primeira vez; region mismatch (function em `iad1`, pooler em
  `sa-east-1`).
- Corrigido (commit `9587d9a`, branch `langgraph`, local): `db.py` ganha
  `connect_timeout=10`; `gateway.py` não derruba mais o app se `init_db()`
  falhar (`app.state.db_ready`/`db_error`); `cron.py::run_all()` confere
  `db_ready` e publica um alerta no Linear (`offTrack`, projeto Fluxo
  Agêntico, que posta automático no Slack) em vez de falhar em silêncio —
  qualquer exceção inesperada durante a execução real também dispara o
  mesmo alerta.
- Validado: `test_cron.py` ganha 2 testes novos (5/5 + `test_auth_gate.py`
  3/3 passam); timeout medido em 10.0s exatos contra host inalcançável,
  mesma classe de erro da produção; app local sobrevivendo a DB quebrado
  com `/api/auth/login` funcionando; teste ao vivo publicando o alerta real
  no Linear, confirmado por query direta na API e visível no Slack do
  time. **Decisão explícita de msilva**: não postar esclarecimento de que
  o alerta real era um teste.
- New: `decisions/2026-09-03 Cron do A10-A14 parava em silêncio quando o
  Postgres caía.md`.
- Updated: `projects/Agent Flow.md` (callout novo), `index.md`.

## [2026-09-03] decision | Label `production` do Langfuse promovido — última pendência do cron fechada
- msilva promoveu o label `production` pelo dashboard do Langfuse pros dois
  prompts (`a10-portfolio`, `a14-pm-agent`). Reconferido direto na API:
  ambos agora na versão 6 (igual `development`/`latest`), antes travados na
  versão 3. Fecha a última pendência da lista original de
  [[2026-08-24 Build A10 and A14 together, PoC first]] — todas as três
  (`CRON_SECRET`, label do Langfuse, limite de cron do plano Vercel) agora
  resolvidas.
- Updated: `decisions/2026-08-24 Build A10 and A14 together, PoC first.md`,
  `index.md`.

## [2026-09-03] refactor | Auditoria e organização do projeto A10 & A14 (Fluxo Agêntico) no Linear
- msilva pediu pra "organizar o projeto do Linear". Levantamento completo do
  board (33 issues) cruzado com o código real (`livemode-fluxo-agentico`,
  80 commits) via agente pm-linear: só 2/33 issues com Estimate, 11 sem
  label de tipo, 6 issues + 2 documentos com nome de colega no título
  (viola a convenção de anonimização), status updates do projeto todos
  arquivados (incluindo o de hoje), M1 em 44% real (não 50% que a barra do
  Linear mostrava) com target date estourado.
- msilva renomeou o projeto "Fluxo Agêntico" → **"A10 & A14"** (Initiative
  continua "Fluxo agêntico") e setou **M1 target date pra 2026-09-15**.
- Achado principal: cluster de 9 issues da SOUL (PRO-503–511, criadas em
  bloco 2026-09-01) preso em Triage sem milestone, apesar do módulo já
  implementado. Confirmado contra o código issue a issue (`soul/render.py`,
  integração nos 4 entrypoints de `a10/agent.py`/`a14/agent.py`, gate de
  produção, 25/25 testes passando) — todas as 9 movidas pra Done dentro de
  M1; PRO-503 reparentada de PRO-377 pra PRO-374.
- Restante do plano (cancelar PRO-393/394/395/377, renomear títulos com
  nome de colega, Estimate/label em massa, novo status update) fica pra
  depois — pausado por decisão de msilva, não descartado.
- Updated: `projects/Agent Flow.md` (aliases, callout novo).

## [2026-09-03] query | PRO-518, compatibilidade do proxy com SDKs Python
- Pesquisado (docs + código-fonte) se `pyairtable` — sucessor mantido do
  antigo `airtable-python-wrapper`, mesmo projeto renomeado na v1.0.0 —
  suporta o mesmo mecanismo de apontamento do SDK Node (`endpointUrl`).
  Confirmado: `endpoint_url` substitui `https://api.airtable.com` na
  construção de toda URL de request, dados e meta/schema sem exceção —
  sem o caveat que o Node teve com `customHeaders` não chegando nas
  chamadas de meta.
- Verificado contra o proxy real: `internal/proxy/proxy.go:145-155`
  sempre descarta e sobrescreve o header `Authorization` recebido, então
  o `api_key` (obrigatório no construtor do `pyairtable`) pode ser um
  placeholder, igual ao truque já usado pro SDK Node.
- Updated (repo `livemode-airtable-proxy`): `doc/INTEGRATION-GUIDE.md` —
  nova seção D com o padrão Python, e o grep do Passo 1 estendido pra
  `*.py`.
- Updated: `projects/Airtable Proxy.md` (item da lista de perguntas em
  aberto resolvido pra Python, permanece aberto o levantamento de quais
  apps não-Node consomem o proxy — depende de conversa com o Pedro,
  ainda não feita), `index.md`.
- **Não testado ponta a ponta** com uma app Python real — só verificado
  contra documentação/código-fonte do `pyairtable` e do proxy.

## [2026-09-03] refactor | Auditoria e limpeza de datas/status do proxy no Linear
- Pedido de msilva: "validar as datas e algumas coisas relacionadas ao proxy
  no Linear". Auditoria via agente `pm-linear` (sem edições nessa etapa) nos
  dois projetos — `Proxy do Airtable` e `Proxy em produção validado c/
  LiveScript` — cobrindo due dates, status/estimate de ~13 issues, e
  estrutura (milestones/parent/labels), depois correções aplicadas em
  conversa, uma de cada vez.
- Corrigido: `PRO-518` tinha o nome de um colega na descrição — trocado por
  referência neutra de papel (violava a convenção de anonimização do
  Linear).
- Due dates residuais removidos: 25 issues (13 em `Proxy do Airtable` — todo
  o backlog F1/F2 ainda aberto, herdando 17/07 ou 24/07 da criação em lote
  de 2026-07-27; 12 em `Proxy em produção validado c/ LiveScript` — as
  ainda abertas herdando 31/07) tiveram o `dueDate` limpo. Issues já `Done`
  foram deixadas como estavam (data ali é histórico, não uma promessa em
  aberto). `startDate`/`targetDate` do projeto `Proxy do Airtable`
  (13/07–28/08), o `targetDate` dos milestones `F1`/`F2`, e o milestone `F3`
  vazio (casca de quando F3 virou o projeto irmão, sem nenhuma issue)
  também removidos — os dois últimos manualmente por msilva, direto na UI,
  já que as ferramentas de edição de projeto/milestone usadas não suportam
  limpar `startDate`/`targetDate` de projeto nem excluir milestone.
- Status/estrutura corrigidos: `PRO-87` avançado de `Backlog` para
  `In Progress` (trabalho já em andamento, registrado em comentário de
  2026-09-02); `PRO-396`/`PRO-397` ganharam o milestone `Proxy
  funcionalmente completo`, que faltava (a issue-irmã `PRO-371`, mesmo pai
  `PRO-74`, já tinha).
- Achado, não corrigido: `PRO-371` e `PRO-397` já estavam `Done` (fechadas
  hoje às 16:02, antes desta sessão) — a wiki ainda as listava como
  abertas.
- Deixado como está, por decisão explícita de msilva: `PRO-74` (epic
  "Observabilidade completa") continua `Backlog` apesar de 5 de 6 filhas já
  `Done` — sem previsão de quando o trabalho restante (`PRO-76`) será
  retomado.
- Updated: `projects/Airtable Proxy.md` (novo callout do achado/limpeza,
  `PRO-371`/`PRO-397` marcadas feitas, status do `PRO-87` atualizado),
  `index.md`.

## [2026-09-04] ingest | A10 A14 Fronteira, Informação e Métricas
- Read `raw/2026-09-02 A10 A14 fronteira - resposta IA trazida por Luís.html`
  — resposta de IA que Luís trouxe a pedido de msilva em
  [[2026-09-02 1-1 Matheus - Luís]], sobre a fronteira PM (A14) vs.
  Portfolio (A10) das entregas. Discutido em chat antes de escrever.
- New: `sources/A10 A14 Fronteira, Informação e Métricas.md`,
  `concepts/Fronteira A10×A14 (informação e métricas).md` (teste de
  pergunta, o que cada agente possui, níveis de informação N0–N4, painel
  de métrica por agente, faça/não-faça, roteamento pro A2, heurísticas de
  eval, e a lacuna do loop de retorno A14→A10).
- Updated: `decisions/2026-09-02 A10 para de expor detalhe de issue,
  encaminha pro A14.md` (seção "Atualização 2026-09-04" — o doc pedido
  chegou, confirma a regra implementada como caso mais estreito do modelo
  N0–N4, não a contradiz), `people/Luís Fernandez.md` (bullet novo — doc
  entregue), `projects/Agent Flow.md` (callout novo), `index.md`.
- Cruzado com auditoria direta do código (mesma sessão, sem novo arquivo):
  confirma que o loop de retorno A14→A10 nomeado pelo doc não existe hoje
  em `livemode-fluxo-agentico` — `run_a10` só lê o backlog do Linear, sem
  consumir nada do A14. Fica registrado como lacuna aberta, não como
  decisão de como fechá-la.

## [2026-09-04] synthesis | Acoplamento do outcome A14→A10, sem virar dependência de código
- Discussão em chat: quão acoplado o A10 ficaria do A14 ao consumir o
  efeito medido de uma entrega. Achado um precedente direto no próprio
  projeto — [[2026-08-24 Build A10 and A14 together, PoC first]] já
  rejeitou A10 depender de um agregado calculado pelo A14, em nome do
  "anarchic first"; confirmado no código real que hoje não existe nenhum
  import cruzado entre `a10/` e `a14/`.
- Diferença nomeada: aquele caso tinha saída por redundância (A10
  recalcula do Linear); "efeito medido" não tem fonte primária pra
  recalcular, então fechar o loop cria dependência real, não redundância.
- Espectro de acoplamento levantado (tabela Postgres própria + tipo em
  módulo neutro → chamada síncrona → import direto de código); msilva
  escolheu a combinação mais solta (tabela + tipo neutro).
- Mapeadas as fontes reais do A10 no código (`linear_adapter` via
  `PortfolioReader`/`SourceType`, GitHub de carona pelo Linear,
  `cache.py`, `a10/memory.py`, Langfuse, SOUL) — outcome do A14 não entra
  como novo `SourceType` (isso responde "de onde vem o backlog"), entra
  como quinta fonte na família memória, paralela a `a10/memory.py`.
- Nota lateral confirmada, sem mudança de desenho: A10 lê issues cruas
  internamente (`run_a10` direto + tool `list_issues` do próprio LLM,
  fora só no `chat_a10`) — a regra de
  [[2026-09-02 A10 para de expor detalhe de issue, encaminha pro A14]] é
  sobre o que ele expõe, não o que lê; mais frouxa que a leitura estrita
  do N0-N4, lacuna já registrada, não afeta o outcome (que é agregado por
  natureza).
- Updated: `concepts/Fronteira A10×A14 (informação e métricas).md`
  (seções novas "Acoplamento" e "Onde o outcome se encaixa"), `index.md`.

## [2026-09-04] synthesis | Grafana hospedado vs. Cloud Monitoring para telemetria de produção
- Aprofundamento pedido por Luís (`PRO-87`, 1:1 de 2026-09-02): custo real
  entre Grafana self-hosted e Cloud Monitoring. Construído em conversa,
  passo a passo, com números reais em vez de estimativa de cabeça.
- Achados: os números de `PRO-84` (VM `e2-small` sem HA, US$ 20,91/mês vs.
  Cloud Run `min=1 max=3` com HA, US$ 70,84/mês incluindo Load Balancer
  interno) mapeiam três opções de hospedagem do Grafana (VM do proxy, VM
  própria, Cloud Run) — cada uma presa a uma combinação diferente da
  decisão ainda pendente de `PRO-84`. Cloud SQL verificado ao vivo
  (`cloud.google.com/sql/pricing`) como custo real caso o banco interno do
  Grafana precise ficar externo (só necessário na opção Cloud Run).
- Durabilidade resolvida à parte da hospedagem: dashboards/alertas como
  código (padrão já existente, `PRO-93`), Loki/Tempo em GCS (nativamente
  suportado), métricas no Google Cloud Managed Service for Prometheus
  (GMP) em vez de Prometheus self-hosted ou Mimir — decisão de msilva.
- Achado central: GMP é tecnicamente parte do Cloud Monitoring (mesmo
  backend, Monarch) — esvazia a dicotomia original "qual backend é mais
  barato" e reabre a pergunta certa: vale pagar a infra extra do Grafana
  pra manter dashboards/UX existentes, ou usar o console nativo? Prós/
  contras de cada lado verificados contra documentação oficial ao vivo
  (import de painéis Grafana→Cloud Monitoring, PromQL nativo no Metrics
  Explorer, dashboard-as-code via Terraform, Log Analytics, Cloud Trace,
  alerting policies) — corrige um exagero inicial de que Cloud Monitoring
  seria menos configurável.
- Ainda bloqueado por `PRO-84`: resposta do Luís sobre VM vs. Cloud Run do
  proxy segue pendente.
- New: `syntheses/Grafana hospedado vs Cloud Monitoring para telemetria de
  produção.md`. Updated: `projects/Airtable Proxy.md` (dois callouts),
  `index.md`.

## [2026-09-04] query | Como o A10 calcula "capacidade" e "prioridade média" no status de portfólio
- msilva trouxe o status do A10 pra iniciativa Airtable GC ("consome 15,4%
  da capacidade... prioridade média 0") e perguntou como esses dois
  números são calculados.
- Auditado direto em `initiative_summaries()`,
  `C:\Users\msilva\projects\livemode-fluxo-agentico\a10\rules.py:87-118`:
  `capacity_share` é contagem de issues ativas da iniciativa sobre o total
  de issues ativas de todo o backlog do time (não usa Estimate/story
  points); `avg_priority` é média aritmética simples do campo `priority`
  bruto do Linear (`linear_client.py:178`, sem tratamento), escala nativa
  `0=No priority, 1=Urgent, 2=High, 3=Medium, 4=Low`.
- Achado relevante: `0` no Linear significa "sem prioridade definida", não
  "prioridade mínima" — uma `avg_priority` de 0 pode refletir descuido de
  preenchimento (bate com o outro sinal do mesmo report, 28/35 issues com
  descrição curta) em vez de despriorização deliberada. Sinal
  "priorização desalinhada" do A10 herda essa ambiguidade.
- Updated: `concepts/Fronteira A10×A14 (informação e métricas).md` (nova
  entrada na seção "Cálculo real de capacidade e prioridade"), `index.md`.

## [2026-09-04] query | Prep pra reunião com Carol sobre métricas A10/A14
- msilva pediu prep pra reunião "Carolina / Matheus" (17h, Sala Handebol,
  confirmada via calendário) — dúvidas sobre métricas de saúde de
  portfólio (A10), métricas de progresso de projeto (A14), e onde essas
  entregas de insight acontecem hoje (Linear? Slack?).
- Cruzado com o achado já auditado no código (`a10/rules.py:87-118`,
  mesmo dia, entrada acima) e com as decisions de publicação
  (`projectUpdateCreate`) de 2026-09-01/02/03 — separado o que já está
  resolvido do que é pergunta real pra levar à Carol (confiabilidade da
  `avg_priority` bruta, se o painel amplo ainda bate com a visão dela de
  "priorização transversa", loop de retorno A14→A10, canal do Slack
  dedicado vs. status update do Linear).
- New: `meetings/Meeting prep - Carolina - Matheus - 2026-09-04.md`.
- Updated: `index.md`.
- **Mesmo dia, revisão pedida por msilva**: doc achado pouco informativo —
  termos como "capacidade" e "prioridade média" apareciam só como fórmula
  (`capacity_share`, `avg_priority`), sem explicar o que significam. Reescrito
  com uma explicação em linguagem simples antes de cada fórmula, e cada item
  do painel A10/A14 proposto (concentração de risco, lead time, retrabalho,
  etc.) ganhou uma linha dizendo o que é, não só o nome.
- **Mesmo dia, segunda revisão**: msilva pediu exemplos. Adicionado exemplo
  real pra capacidade e prioridade média — reaproveitando o status real do
  A10 pra iniciativa Airtable GC citado na entrada de log acima (15,4% de
  capacidade, prioridade média 0) — e um exemplo numérico ilustrativo pra
  cada item do painel A10/A14 ainda não implementado, marcados
  explicitamente como hipotéticos pra não confundir com o dado real.
- Updated: `meetings/Meeting prep - Carolina - Matheus - 2026-09-04.md`.

## [2026-09-04] query | Onde "Projeto" do Linear entra na granularidade do A14
- msilva perguntou, olhando o artifact da prep: a descrição do A14 ("escopo,
  sequência, dependências, prazo... desce ao nível de entrega/tarefa") nunca
  menciona "Projeto" do Linear — ele é pulado, ou é o nível operado?
- Auditado no código real (`livemode-fluxo-agentico`): não é pulado — é o
  nível de despacho. `A14Input.project_id`; `cron.py` chama o A14 uma vez
  por `Project` do Linear (`_run_a14_for_project`); dentro do projeto, o
  relatório agrega por **Milestone** (`a14/rules.py::progress_by_milestone`),
  não por issue crua (evita a "subtask blindness" já documentada em
  [[AI status reporting on Linear]]); Issue é lida sempre como insumo e só
  exposta seletivamente (sinais de código, alertas).
- Achado: a página de fronteira N0-N4 nunca usa a palavra "Projeto" do
  Linear — amarração entre o framework abstrato e a hierarquia real
  (Iniciativa→Projeto→Milestone→Issue) nunca tinha sido escrita. Fechada
  nesta entrada: N2 (entrega/épico) = Projeto (despacho) + Milestone
  (agregação); N3 (tarefa) = Issue.
- Updated: `concepts/Fronteira A10×A14 (informação e métricas).md` (nova
  seção sob N0-N4, granularidade do A14 detalhada em "O que cada um
  possui"), `index.md`.

## [2026-09-04] refactor | Reunião com Carol cancelada, dúvidas viram HTML pra Slack
- A reunião "Carolina / Matheus" das 17h foi cancelada; msilva decide mandar
  as mesmas dúvidas pra Carol de forma assíncrona pelo Slack, como anexo
  HTML em vez de link de artifact (mesmo padrão já usado com o Luís).
- Reescrita completa do doc pra esse novo público: de "roteiro de reunião
  ao vivo" (primeira pessoa, checkboxes de progresso salvos em
  localStorage) para "mensagem endereçada à Carol" (segunda pessoa, sem
  checklist interativo). **Removida inteiramente a seção "Contexto de
  fundo"** — continha leitura interna de msilva sobre o viés provável da
  Carol (divergência dela com o Luís sobre "transversalidade"), inadequada
  pra mandar pra ela mesma. Removida também a nota de auto-lembrete
  "verificar antes" sobre o formato de publicação do A14 — vira pergunta
  neutra em vez de ressalva interna exposta.
- `meetings/Meeting prep - Carolina - Matheus - 2026-09-04.md` marcada
  `status: superseded` — reunião não aconteceu, mas o conteúdo sobrevive
  reformatado; se a Carol responder pelo Slack, o fan-out das respostas
  segue o fluxo normal de decisions/concepts.
- New: arquivo local (fora da wiki) `A10-A14-duvidas-metricas.html`,
  entregue a msilva pra anexar no Slack manualmente.
- Updated: `meetings/Meeting prep - Carolina - Matheus - 2026-09-04.md`,
  `index.md`.

## [2026-09-04] ingest | Loop de retorno A14→A10 foi implementado no meio do dia
- msilva perguntou por que o loop A14→A10 (nomeado como lacuna em
  [[Fronteira A10×A14 (informação e métricas)]], auditado como inexistente
  na mesma manhã) ainda não existia, no contexto da pergunta que estava
  formulando pra Carol sobre isso.
- Ao explicar o motivo (problema estruturalmente mais difícil + restrição
  "anarchic first" + desenho de acoplamento só fechado em chat mais cedo no
  dia), msilva pediu pra olhar o repo de novo — **e o loop já tinha sido
  implementado**, num commit posterior ao audit da manhã:
  `eafa28c` (2026-09-04 12:34, "A14 registra outcome de entrega, A10 le
  como sinal de portfolio").
- Confirmado lendo o código real: `outcomes.py` (módulo neutro, raiz) —
  `DeliveryOutcome` + `save_outcome`/`read_outcomes_by_project` sobre tabela
  Postgres nova `delivery_outcomes`; `a14/agent.py::run_a14` grava outcome
  com aderência-ao-prazo determinística quando um milestone chega a 100%;
  `a10/rules.py::outcome_summary()` agrega por iniciativa
  (`deliveries_measured`, `effect_confirmed_rate`, `chronic_no_effect`),
  consumido em `portfolio_health()`. Sem import cruzado `a10`↔`a14` —
  exatamente a direção 1+2 desenhada mais cedo no dia.
- **Lacuna real que sobra**: `effect`/`adoption` nascem sempre
  `nao_avaliado`/`sem_dado` — o commit já diz que julgar isso exige um sinal
  que não existe hoje (comentário da área), fica pra incremento futuro
  maior. A pergunta "resolveu o problema de verdade?" segue sem resposta
  automática, só "entregou no prazo?" ficou automático.
- Lição prática: a wiki tinha ficado defasada em poucas horas dentro do
  mesmo dia — código como fonte de verdade valeu mesmo num intervalo curto.
- Updated: `concepts/Fronteira A10×A14 (informação e métricas).md`
  (correção inline, não sobrescrita — estado antigo mantido com nota de
  correção), `index.md`.

## [2026-09-04] ingest | Segunda auditoria: A10 mudou de unidade hoje, outcome não é visível
- msilva perguntou "há algo que deixamos de fora?" sobre o material pra
  Carol. Auditoria de código de novo, já que o repo estava mudando durante
  a própria conversa.
- **Achado 1 — A10 mudou de unidade de julgamento/publicação duas vezes
  hoje à tarde**: `3f8bdc1` (13h12, issue→projeto: A10 para de julgar
  issue por issue) e `7fcb354` (13h49, projeto→iniciativa: A10 agrupa
  projetos por iniciativa e julga/publica nesse nível). Resultado: A10
  agora publica via `publish_initiative_update`, não mais
  `publish_project_update` — a prep pra Carol e a `Meeting prep` tinham
  "A10 publica no projeto", que ficou errado a partir das 13h49 (estava
  certo antes disso). `capacity_share`/`avg_priority` em
  `initiative_summaries()` continuam nas mesmas linhas (`a10/rules.py:
  87-118`), lógica intacta — só o nível de despacho/publicação mudou.
- **Achado 2 — o outcome (loop A14→A10 fechado mais cedo, `eafa28c`) não
  aparece em lugar nenhum visível**: `outcome_by_initiative`/
  `OutcomeSummary` chegam até `frontend/src/api/types.ts`, mas nenhum
  componente `.tsx` renderiza isso (grep vazio); `a10/formatting.py::
  format_portfolio_digest` (o texto publicado no Linear) também não
  menciona outcome, só as 4 sugestões de risco de sempre.
  `chronic_no_effect` — o sinal mais óbvio pra virar um quinto tipo de
  alerta — não alimenta nenhuma das 4 sugestões, fica calculado e parado.
- **Achado 3 (confirmação, não descoberta)**: `commentCreate` não existe
  em lugar nenhum do repo — resolve de vez a dúvida antiga sobre o A14
  publicar via comentário vs. status update (é status update, sempre foi
  desde 01/09).
- Updated: `concepts/Fronteira A10×A14 (informação e métricas).md` (nova
  seção sobre outcome invisível, nota sobre A10 mudar de unidade hoje),
  `meetings/Meeting prep - Carolina - Matheus - 2026-09-04.md` (tabela
  "Já resolvido" corrigida e ampliada), `index.md`.

## [2026-09-09] ingest | Duas reuniões de 2026-09-08: Overview de Linear (João Victor) e Weekly de Projetos
- Fontes lidas do **Google Drive**, não de `raw/` — os docs do Gemini de
  08/09 nunca chegaram ao `raw/` local (o arquivo mais recente lá é de
  04/09, e não havia nada em `raw/Clippings/` nem em `~/Downloads`).
  msilva confirmou que estão no Drive e mandou buscar lá. As duas páginas
  citam o `fileId` do Drive e carregam nota explícita de que o arquivo em
  `raw/` está pendente. Sem página em `sources/`: o schema dispensa para
  transcrição, satisfeita pela página em `meetings/`.
  - *Overview de linear - 2026/09/08 15:12 GMT-03:00 - Anotações do Gemini*
    (`1hxqgWF375FzEvpcIMCRaQb2Env0RY1V4KSbHCzMuUSg`)
  - *Weekly - Projetos e Tarefas | Remarcação - 2026/09/08 13:59 GMT-03:00 -
    Anotações do Gemini* (`1L-bbmK9YV-bv8nAjTGAyDGy70CsB28Jzz2urI4-xxkw`)
- New: `meetings/2026-09-08 Overview de Linear com João Victor.md`,
  `meetings/2026-09-08 Weekly - Projetos e Tarefas.md`
- Updated: `concepts/Linear Project Structure.md`,
  `projects/Airtable Proxy.md`, `people/João Victor Andrade.md`,
  `people/Maria Fernanda Lemos.md`, `index.md`
- Linear: criada
  [PRO-567](https://linear.app/projetos-livemode/issue/PRO-567) (Task, XS,
  `dueDate` 2026-09-09, `Todo`) para o único commitment de msilva das duas
  reuniões — localizar o documento de definições formais de "iniciativa" e
  "projeto" da Carol. Prazo escolhido por msilva; a skill
  `linear-abrir-trabalho` bloqueia criação priorizada sem data.

**Achados que mudam páginas existentes:**

- **O painel de portfólio lê o projeto errado.** Mafê descobriu ao vivo que
  o painel interno puxa de `Proxy do Airtable`, não de `Proxy em produção
  validado c/ LiveScript`, onde msilva gerencia as issues desde a promoção
  de 2026-08-19 — logo, o progresso real do proxy não aparece pra Carol e
  Gabrielle. É o custo não previsto da quarta convenção de
  [[Linear Project Structure]] ("milestone ativa pode virar projeto
  irmão"): promover move o trabalho pra um projeto que o painel não lê.
  A convenção segue válida, mas quem promove precisa avisar o dono do
  painel. Ação é da Mafê, não de msilva — a ata do Gemini atribuiu errado
  ("[Mateus] Validar Proxy"), corrigido nas duas páginas.
- **Carol contesta a estrutura de projetos do proxy** — *"esses três aí
  deveriam ser uma coisa só"*, com Mafê concordando. Conflita frontalmente
  com a estrutura que veio do Luís e que msilva executou em 2026-08-19 sob
  instrução explícita dele. Luís estava ausente. Registrado como tensão,
  não como reversão; verificado que os quatro projetos seguem separados.
  Hipótese registrada na página: as duas posições podem ser sobre coisas
  diferentes — Carol olhando redundância de *nome* num painel, Luís tendo
  desenhado por *segmento de entrega*. Se for isso, a correção é renomear,
  não fundir — e msilva já admitiu que o nome está errado.
- **msilva propagou uma convenção sem ter a fonte.** Ensinou a João Victor
  que "cada demanda ou entregável vira um projeto"; a definição registrada
  da Gabrielle é mais estreita (projeto = segmento de entrega de valor).
  Ele mesmo reconheceu na call: *"não tenho esse conceito escrito, não
  lembro como é que ela escreveu."* João Victor executou no mesmo dia, então
  a leitura não verificada já está em duas cabeças e numa estrutura real.
  Origem da PRO-567.
- **A skill de Linear da Carol existe e foi distribuída** — responde
  parcialmente o que [[2026-08-18 1-1 Matheus - Luís]] deixou aberto
  ("no team standard yet for Linear skills, and Carol is building the real
  one"). msilva já usava uma versão anterior obtida com o Luís: dois
  caminhos independentes de distribuição da mesma skill, evidência direta
  pra [[Packaging as skills]].
- **João Victor migrou do ClickUp pro Linear** e a iniciativa `Monday - CRM`
  existe com três projetos. Fecha na prática a lacuna de "backlog em
  sistema não compartilhado" registrada na página dele desde 2026-08-25 —
  e é uma fonte de dados a menos pro A10 Portfolio ter que integrar por
  fora.

**Ressalvas da passada:**

- **Migração de idioma parcial, deliberada.** O schema manda a prosa de uma
  página virar pt-BR quando ela é tocada. Feito integralmente em
  `people/João Victor Andrade.md` (~60 linhas). **Não feito** em
  `concepts/Linear Project Structure.md` (~400 linhas) nem em
  `projects/Airtable Proxy.md` (~875 linhas): retraduzir wholesale duas
  páginas densas e cheias de citação verbatim, como efeito colateral de
  acrescentar uma seção, é exatamente o trabalho em lote que a política diz
  não fazer — e o risco de corromper registro probatório é real. As seções
  novas dessas duas páginas estão em pt-BR; a migração completa fica como
  operação própria, a pedido de msilva.
- **Trial do Linear expira hoje (2026-09-09)** segundo
  [[Linear Project Structure]], com o cap de ~250 issues atrás dele, e
  nenhuma compra registrada. Não confirmável pela API (o endpoint de
  workspace do MCP devolve só `id`/`name`/`url`). A criação da PRO-567
  funcionou normalmente, o que **descarta bloqueio imediato** mas não prova
  compra. Gabrielle, que autoriza, volta 10/09. Registrado em
  `index.md` e na página do conceito.

## [2026-09-09] decision | Manter os projetos de proxy separados no Linear
- msilva confirmou a hipótese levantada ao registrar a
  [[2026-09-08 Weekly - Projetos e Tarefas]]: Carol e Luís falavam de
  coisas diferentes. *"O ponto do Luís é mantermos frentes de trabalhos
  diferentes, enquanto a Carol acha que são a mesma coisa."* Decisão:
  **ficam separados, nada é fundido.**
- O raciocínio que sustenta: Luís separou por **frente de trabalho**
  (a definição de projeto registrada em [[Linear Project Structure]]);
  Carol leu **redundância de nome** numa lista de painel. Como respondem
  perguntas diferentes, fundir resolveria o problema dela destruindo a
  estrutura dele — o custo cairia todo de um lado.
- **A objeção da Carol continua legítima no que ela é de fato**:
  legibilidade. Registrados os dois caminhos que a endereçam sem fundir —
  renomear `Proxy em produção validado c/ LiveScript` (msilva já admitiu
  na weekly que o nome está errado; depende de saber qual app vai apontar,
  decisão do Luís) e corrigir o projeto que o painel de portfólio lê (ação
  da Mafê). Nenhum dos dois decidido aqui.
- **Pendência de comunicação registrada**: Carol levantou a proposta em
  fórum, não teve resposta na hora (Luís ausente) e não sabe da decisão.
  Próxima weekly é 10/09 15:00.
- New: `decisions/2026-09-09 Manter os projetos de proxy separados no Linear.md`
- Updated: `concepts/Linear Project Structure.md` (tensão vira resolvida),
  `projects/Airtable Proxy.md`, `meetings/2026-09-08 Weekly - Projetos e
  Tarefas.md` (open question apontando pra decisão, mantida como registro
  do que estava aberto na hora), `index.md`
- Nada mexido no Linear: manter separado é ausência de ação.

## [2026-09-10] refactor | Registrar rascunho de issue do Linear bloqueada por trial expirado
- Sessão no repo `livemode-roteiros-nextjs` (branch
  `feature/airtable-proxy-observability`): identificado gap não coberto por
  nenhuma issue existente — `PRO-96` (roteamento do LiveScript pelo proxy,
  `Done`) não previa a exigência de app-key que `PRO-553` (em andamento) está
  adicionando ao proxy; o lado consumidor (LiveScript) ainda manda o PAT no
  `Authorization: Bearer`. Implementação (`resolveAirtableAuthHeaders`/
  `requireAirtableProxyAppKey`, `AIRTABLE_PROXY_APP_KEY`) já existe no repo,
  não commitada.
- Tentativa de criar a issue (Task, Projetos-livemode / Proxy em produção
  validado c/ LiveScript, blocked by `PRO-553`) via `save_issue` falhou:
  "You've exceeded the free issue limit for this workspace." msilva confirma
  que o trial gratuito do Linear expirou e o time ainda não fez upgrade.
- Rascunho completo da issue registrado em `projects/Airtable Proxy.md` para
  colar manualmente quando o plano for resolvido.
- Updated: `projects/Airtable Proxy.md` (novo tip + item em "Things to
  actually do"), `concepts/Linear Project Structure.md` (confirmação do
  trial expirado em "Plan constraints"), `index.md`.

## [2026-09-10] lint | Checagem de saúde da wiki
- Rodadas as 8 checagens do schema (contradições, claims obsoletos, órfãs/
  dead-ends, `raw/` sem `sources/`, contradição intra-página, wikilinks
  quebrados, decisão aberta vs. resolvida, callouts `[!msilva]` pendentes).
- Único achado acionável: `projects/Airtable Proxy.md` listava "Pulumi IaC
  (phase 4)" em "Deferred (do not start unprompted)" mesmo com `PRO-91`
  codado desde 2026-08-24 (Go/Pulumi, Cloud Run + Secret Manager) — mesmo
  padrão de item desatualizado já corrigido para "multi-app API-key auth"
  na mesma lista.
- Achados menores sem ação: `reference/Zed Cheatsheet.md` roçando o limiar
  de 30 dias sem update (esperado, cheatsheet pessoal); cópia duplicada do
  vault em `.claude/worktrees/agent-a8ff7cdda35be0a24/` de um worktree
  antigo (fora do escopo da wiki, sinalizado para limpeza manual).
- Updated: `projects/Airtable Proxy.md` (item Pulumi riscado + callout de
  supersede), `index.md`.

## [2026-09-10] ingest | 1-1 Matheus - Luís (Granola, memória e comunicação entre agentes)
- Lido via MCP Granola (autenticação feita nesta sessão): transcrição bruta
  disponível, mas diarização quebrada — só a primeira fala rotulada (`Me:`),
  resto sem separação de falante. Atendee confirmado com msilva: Luís
  Fernandez.
- New: `meetings/2026-09-10 1-1 Matheus - Luís.md` — reconfirma fronteira PM
  (quantitativo) vs. Portfolio (qualitativo); comunicação entre agentes hoje
  só via tabela compartilhada, sem chamada direta; memória com fluxo
  `pendente` → aprovação humana discutido e aparentemente endossado por
  Luís (atribuição incerta); triagem no Linear cogitada pra padronizar
  entrada de A1/A2; chave OpenRouter própria a solicitar via Carol; dev de
  A1/A2 confirmado pra 15/09 (já tracked: projeto A1 & A2, milestone M0 -
  Discovery, PRO-543/544/545).
- Sem decisão formal nesta conversa — é precursor informal de duas decisões
  técnicas já rascunhadas no mesmo dia em sessão de código separada:
  cross-linkadas em `decisions/2026-09-10 Memória de fatos do agente
  (agent_facts).md` e `decisions/2026-09-10 Agentes expostos como tool uns
  para os outros.md`. Essas duas ainda não estão indexadas em `index.md`
  (fora do escopo deste ingest — sinalizado a msilva, não corrigido aqui).
- `sources/Reunião Luís.md` era um rascunho manual de msilva, fora do
  schema (sources/ sem raw/ correspondente). A pedido dele: movido pra
  `raw/2026-09-10 Notas PM vs Portfólio - pré-1-1 Luís.md` e ingerido como
  fonte própria — `sources/Notas PM vs Portfólio (pré-1-1 Luís).md`. Achou
  uma nuance que a página da reunião tinha errado: Portfolio olha
  qualitativo **e** quantitativo, não só qualitativo — corrigido na página
  da reunião.
- Updated: `index.md` (entradas Agent Flow, Luís Fernandez, Meetings,
  Sources), `people/Luís Fernandez.md`, `decisions/2026-09-10 Memória de
  fatos do agente (agent_facts).md`, `decisions/2026-09-10 Agentes
  expostos como tool uns para os outros.md`, `meetings/2026-09-10 1-1
  Matheus - Luís.md` (correção de nuance pós-ingest da nota raw).

## [2026-09-14] refactor | Correções de estado: trial do Linear, proxy em produção, ritmo de reuniões
- msilva corrigiu três fatos que a wiki tinha desatualizados: (1) o trial
  do Linear que bloqueava criação de issue (achado 2026-09-10) já foi
  resolvido, upgrade feito; (2) o proxy já está rodando em produção no
  Cloud Run — `PRO-84` segue `In Progress` porque falta validação
  pós-deploy, não porque o deploy em si não aconteceu; (3) a Weekly de
  segunda e o Recap de sexta não são redundantes — a primeira é
  prospectiva (no que vou trabalhar essa semana), o segundo é
  retrospectivo (progresso da semana que passou). Fecha uma pergunta em
  aberto desde 2026-08-14/17.
- Updated: `concepts/Linear Project Structure.md` (trial marcado
  resolvido), `projects/Airtable Proxy.md` (callout novo sobre deploy já
  no ar), `index.md` (callout do trial corrigido), `meetings/2026-08-14
  Recap da Semana.md` e `meetings/2026-08-17 Weekly - Projetos e
  Tarefas.md` (pergunta em aberto sobre redundância resolvida nas duas
  pontas).

## [2026-09-14] refactor | Skill `/weekly-prep` criada + primeiro prep da Weekly + PRO-587
- msilva pediu uma skill pra montar o prep da Weekly de segunda,
  construída junto em chat (não entregue pronta) — nome, gatilho, e
  conteúdo (prospectivo: resumo curto da semana passada + no que vou
  trabalhar + pontos rápidos pro grupo, sem seção de status alheio,
  cortada a pedido dele) decididos em conjunto antes de escrever o
  arquivo. Vive em `dotfiles/claude/skills/weekly-prep/SKILL.md`
  (global, mesmo padrão do `start-day`/`finish-day`), não neste vault.
- Rodada a skill pra gerar o prep de hoje. No processo, msilva confirmou
  que a mudança de app-key do LiveScript (branch
  `feature/airtable-proxy-observability`, commit `7570ee6`) já estava
  commitada e pushada, sem PR aberto — criada a issue
  [PRO-587](https://linear.app/projetos-livemode/issue/PRO-587/adaptar-o-livescript-para-autenticar-no-proxy-do-airtable-com-chave)
  no Linear já refletindo esse estado (status `In Review`, parent
  `PRO-95`, blocked by `PRO-553`), em vez de registrada como "a fazer".
- New: `meetings/2026-09-14 Weekly - Projetos e Tarefas.md`.
- Updated: `projects/Airtable Proxy.md` (issue `PRO-587` referenciada,
  checklist "things to actually do" atualizado), `index.md` (entrada
  Meetings).

## [2026-09-14] lint | Checagem de saúde da wiki (16ª)
- Rodada via fork read-only, checklist do `CLAUDE.md`: 5 páginas
  `status: active` cruzam 30 dias em ~2 dias se não forem tocadas
  (`Airtable Rate Limits`, `2026-08-17 A5 receiver runs on Cloud Run`, 3
  syntheses); 1 órfã real (`2026-09-10 A14 - dependência e sequência
  (blocked_by)` — nenhuma das 5 decisões-irmãs do mesmo dia linkava de
  volta); nenhum wikilink quebrado real; 4 `raw/Clippings` e 2 outros
  arquivos de `raw/` sem source/meeting correspondente; nenhum callout
  `[!msilva]` pendente; uma conexão implícita não escrita em nenhuma
  página — as 6 decisões de 2026-09-10 mostram A10 rodando em modo chat
  de verdade, o que responde (sem nunca ter sido dito) a pergunta aberta
  em `Agent Flow.md` sobre se LangGraph sustenta um agente conversacional.
- **Fixes aplicados** (só os dois fáceis, resto fica pra depois por
  decisão de msilva): link recíproco adicionado em
  `2026-09-10 A14 - vazão e lead time (novo dado de fonte).md` de volta
  pra `2026-09-10 A14 - dependência e sequência (blocked_by)` (que ela
  próprio já linkava, mas não o contrário) — resolve a órfã e corrige a
  seção "Em aberto" da página de vazão, que ainda listava dependência
  como não desenhada; questão do LangGraph conversacional em `Agent
  Flow.md` marcada respondida, citando as decisões de 2026-09-10.
- **Não feito, registrado só como achado**: as 6 decisões de 2026-09-10
  (molde de agente) ainda não têm entrada própria na seção `## Decisions`
  de `index.md` — gap já sinalizado no ingest do mesmo dia, não corrigido
  agora (fora do escopo que msilva pediu nesta passada). Itens de `raw/`
  sem source e as 5 páginas próximas do limiar de 30 dias também ficam
  sem ação.
- Updated: `decisions/2026-09-10 A14 - vazão e lead time (novo dado de
  fonte).md`, `projects/Agent Flow.md`.

## [2026-09-14] refactor | A5 receiver em Cloud Run marcada deferred
- msilva, sobre um dos achados do lint anterior: os agentes que de fato
  existem hoje, A10 e A14, rodam na **Vercel**, não no GCP. A decisão de
  2026-08-17 (A5's receiver em Cloud Run) tinha um argumento — "mantém
  secrets e deploys numa nuvem só" — que pressupunha o oposto. Combinado
  com A5 já despriorizado desde 2026-08-24 (nunca construído), a página
  vira `deferred` em vez de `active`. Sem contradição com o resto da
  wiki: `Agent Flow.md` já registrava Vercel Cron pro A10/A14 antes desta
  sessão, só não tinha sido cruzado com esta decisão específica.
- Updated: `decisions/2026-08-17 A5 receiver runs on Cloud Run.md`.

## [2026-09-14] refactor | Indexa as 6 decisões do molde de agente (2026-09-10)
- Gap achado no lint da sessão: as 6 decisões da sessão de código de
  2026-09-10 (molde de agente A10/A14) não tinham entrada própria na
  seção `## Decisions` de `index.md`, só apareciam citadas dentro do
  bullet do `Agent Flow`. msilva pediu pra indexar.
- Uma linha por decisão, mesmo padrão das demais: `2026-09-10 A10 -
  critérios julgados por skill`, `2026-09-10 A14 - retrofit dos verdicts
  para skill`, `2026-09-10 A14 - vazão e lead time`, `2026-09-10 A14 -
  dependência e sequência (blocked_by)`, `2026-09-10 Memória de fatos do
  agente (agent_facts)`, `2026-09-10 Agentes expostos como tool uns para
  os outros`. Todas marcadas "só desenho, nada implementado" — nenhuma
  das 6 autorizou código nesta sessão de origem.
- Aproveitado: a linha da `2026-08-17 A5 receiver runs on Cloud Run` no
  índice ainda dizia `active` — corrigida pra citar o `deferred` do
  commit anterior, que tinha atualizado a página mas não essa linha.
- Updated: `index.md`.

## [2026-09-14] refactor | Meeting prep — A10 e A14 com Carol
- msilva marcou reunião de produto de 15 min com a Carol, pra apresentar
  A10/A14 e entender comportamento desejado do ponto de vista dela.
  Auditados direto no código (`livemode-fluxo-agentico`) os 5 critérios
  reais do A10 (`a10/contracts.py`, `a10/seed_skills.py`,
  `a10/seed_prompt.py`) e os do A14 (`a14/contracts.py`, `a14/agent.py`,
  `a14/seed_skills.py`), mais como cada um alimenta o digest publicado
  (`a10/formatting.py::format_portfolio_digest`,
  `a14/formatting.py::format_status_update`).
- Correção no meio da prep: msilva descreveu inicialmente o A10 como já
  cumprindo o papel de "vale a pena continuar investindo" — auditoria do
  prompt (`a10/seed_prompt.py`: "NUNCA executa nada — só sugere") e dos
  contratos mostrou que ele só sinaliza risco hoje; o papel mais amplo
  (aprovar/recusar demanda, realocar capacidade, recomendar encerrar
  iniciativa) é desenho ainda não implementado, já registrado em
  [[Fronteira A10×A14 (informação e métricas)]].
- Pauta final iterada com o msilva: cortada de um rascunho maior pra 3
  perguntas-chave dentro de 15 min, com explicação da mecânica de cada
  critério movida pra seção de material de apoio (não pra leitura ao
  vivo).
- New: `meetings/Meeting prep - A10 e A14 com Carol - 2026-09-14.md`.
- Updated: `index.md`.

## [2026-09-14] refactor | Adiciona exemplo real à prep A10/A14 com Carol
- msilva perguntou se faltava algo na prep. Adicionado exemplo concreto
  pra abrir a seção de critérios em vez de só listar de forma abstrata:
  Airtable GC, números já auditados em
  [[Fronteira A10×A14 (informação e métricas)]] (2026-09-04) — 15,4% da
  capacidade, prioridade sem preencher, 28/35 issues com descrição curta.
  Doc marca explicitamente pra conferir se o número ainda bate antes da
  reunião — é dado de 10 dias atrás, não puxado ao vivo desta vez.
- Updated: `meetings/Meeting prep - A10 e A14 com Carol - 2026-09-14.md`.

## [2026-09-14] ingest | Reunião Carolina - Matheus (critérios A10-A14)
- Read Granola meeting `9c2d9dfc-3e1d-48ff-bcab-b83b7429cbcd` (URL id in the
  share link differs from the API's internal meeting id). Diarização
  quebrada, atribuição por inferência de conteúdo.
- Diagnóstico central: Carolina confirma que o A10 construído é um segundo
  A14 (saúde por iniciativa), não a comparação/priorização de portfólio da
  proposta original de [[2026-08-24 Start Agent Flow with A10 Portfolio]].
  Faltam 3 dados no Linear — esforço, retorno esperado, risco — hoje só no
  Airtable; Gabi já tem regras de priorização definidas (fato novo).
- Nenhuma decisão fechada. 3 commitments do msilva viraram issues Linear:
  PRO-593 (enviar critérios pra Carolina validar), PRO-594 (reforçar no
  grupo que cada um revisa o próprio projeto), PRO-595 (entender regras de
  priorização da Gabi e decidir migração Airtable → Linear de
  esforço/retorno).
- New: `meetings/2026-09-14 Carolina - Matheus (critérios A10-A14).md`,
  `syntheses/A10 avalia saúde, não prioriza portfólio.md`.
- Updated: `decisions/2026-08-24 Start Agent Flow with A10 Portfolio.md`,
  `concepts/Fronteira A10×A14 (informação e métricas).md`,
  `people/Carolina Bezerra.md`, `index.md`.

## [2026-09-15] refactor | Meeting prep — Discovery A1 e A2 com Gabrielle
- msilva marcou 45 min com Gabrielle (11:45–12:30) pra discovery de
  PRO-543/PRO-544 (A1 & A2: como pedidos chegam e são roteados hoje) e, na
  mesma conversa, PRO-595 (regras de priorização de portfólio que ela já
  tem — levantado por Carolina em
  [[2026-09-14 Carolina - Matheus (critérios A10-A14)]]).
- Um agente foi disparado antes pra varrer o Slack atrás de evidência real
  de canais de intake e roteamento; postou achados como comentário em
  PRO-543/544 e mudou o status pra In Progress antes de receber a instrução
  de msilva de não tocar no Linear ainda. Revertido: comentários apagados,
  status voltado pra Backlog. Achados guardados nesta prep como ponto de
  partida a confirmar com Gabrielle, não como fato registrado.
- New: `meetings/Meeting prep - Discovery A1 e A2 com Gabrielle - 2026-09-15.md`.
- Updated: `index.md`.

## [2026-09-15] refactor | Meeting prep — Proxy e Fluxo Agêntico com Luís
- msilva pediu ajuda pra preparar reunião de hoje com Luís sobre próximos
  passos do proxy e os novos agentes do Fluxo Agêntico.
- Pauta reduzida a 2 itens a pedido dele: (1) padrão de entrada do A1/A2 —
  perspectiva de produto do Luís, combinado desde
  [[2026-09-10 1-1 Matheus - Luís]] decidir junto antes do dev começar
  hoje; (2) qual consumidor apontar pro proxy — deliberadamente deixado em
  aberto, sem LiveScript ou apps não-Node pré-assumidos como opções fixas
  (msilva corrigiu um rascunho anterior que os apresentava como as duas
  alternativas).
- Seção "se sobrar tempo" reduzida, a pedido de msilva, a um único ponto:
  o achado de Carolina em
  [[2026-09-14 Carolina - Matheus (critérios A10-A14)]] de que Gabi já tem
  regras de priorização de portfólio definidas, e o que isso reabre no
  escopo do A10 — ver [[A10 avalia saúde, não prioriza portfólio]].
- New: `meetings/Meeting prep - Proxy e Fluxo Agêntico com Luís - 2026-09-15.md`.
- Updated: `index.md`.

## [2026-09-15] ingest | Discovery A1 e A2 com Gabrielle
- Read `raw/Gabrielle _ Matheus - 2026_09_15 11_49 GMT-03_00 - Anotações do
  Gemini.md` (Gemini notes, mesmo problema de diarização quebrada já visto
  na reunião com Carolina de 2026-09-14 — quase tudo rotulado "Gabrielle
  Ferreira", atribuição por conteúdo, não por rótulo).
- Achado principal: os "critérios já definidos" que Carolina descreveu em
  [[2026-09-14 Carolina - Matheus (critérios A10-A14)]] como
  esforço/ganho/risco não são uma régua pronta — são os quatro eixos de um
  GPT customizado que Gabrielle mesma construiu (valor pro negócio peso 2,
  complexidade, escalabilidade, economia de tempo), que ela própria
  considera obsoletos hoje.
- Também: Airtable explicado como sistema legado (todo o histórico
  pré-migração pro Linear vive só lá, e a própria ferramenta da Gabrielle
  ainda cria tarefa lá em vez do Linear); dores reais do A1 (zero
  visibilidade unificada de demanda) e A2 (roteamento hoje depende de
  conhecimento tribal); ideia inicial de bot Vercel/Slack pro A1, sem
  formato decidido.
- Commitments: msilva marca a reunião de critérios com Carol, Luís e
  Gabrielle (PRO-595); msilva pensa nos formatos de exposição do A1.
- Achados ainda não levados pro Linear (PRO-543/544/595) — revisão com
  msilva primeiro, por instrução dele.
- New: `meetings/2026-09-15 Discovery A1 e A2 com Gabrielle.md`.
- Updated: `syntheses/A10 avalia saúde, não prioriza portfólio.md`,
  `people/Gabrielle Ferreira.md`, `projects/Agent Flow.md`, `index.md`.

## [2026-09-15] refactor | Prompt real do GPT priorizador da Gabrielle
- msilva colou o system prompt completo do GPT customizado da Gabrielle
  (link https://chatgpt.com/gpts/editor/g-6967b8ab3140819197cda61702e3a006,
  já citado como referência na sessão anterior de hoje).
- Correção fina sobre o que ficou registrado antes: os pesos reais são
  Valor pro Negócio peso 2, Escalabilidade/Economia de Tempo/Complexidade
  de Desenvolvimento peso 1 cada (não "quatro eixos" sem peso
  especificado). Escala 1/3/5, Complexidade invertida.
- Achado novo: a fórmula de score caiu em desuso (confirmado, sem
  mudança), mas a **filosofia de fundo** do prompt ("testar primeiro é dar
  autonomia," projeto não é permissão pra agir, matar rápido em vez de
  escalar cedo) não foi rejeitada por Gabrielle — é candidata a insumo
  direto pro desenho do A2/A7, separado da fórmula obsoleta.
- New: apêndice com o prompt verbatim em
  `meetings/2026-09-15 Discovery A1 e A2 com Gabrielle.md`.
- Updated: `meetings/2026-09-15 Discovery A1 e A2 com Gabrielle.md`,
  `syntheses/A10 avalia saúde, não prioriza portfólio.md`,
  `people/Gabrielle Ferreira.md`, `projects/Agent Flow.md`, `index.md`.

## [2026-09-15] lint | Health check completo do vault
- Checagem das 8 categorias do checklist (contradições, claims obsoletos,
  órfãs/becos sem saída, `raw/` sem `sources/`, contradição intra-página,
  wikilinks quebrados, decisão aberta vs. resolvida, callouts `[!msilva]`
  não tratados).
- Sete categorias limpas. Único problema real: `projects/Agent Flow.md`
  com `updated: 2026-09-04` no frontmatter, apesar de editado duas vezes
  nesta sessão (2026-09-15) — corrigido.
- Nota fora do schema: 3 diretórios `.claude/worktrees/*` (26/08, 04/09)
  gitignorados, sobra de sessões antigas de agente — não é conteúdo da
  wiki, flagueado a msilva pra ele decidir se limpa.
- Updated: `projects/Agent Flow.md` (frontmatter).

## [2026-09-15] ingest | Proxy e Fluxo Agêntico com Luís
- Read `raw/Luis _ Matheus - 2026_09_15 15_02 GMT-03_00 - Anotações do
  Gemini.md` — reunião 1:1 msilva/Luís, ~54min, diarização por turno
  confiável.
- Proxy: skills `airtable-proxy-connect`/`airtable-proxy-doctor` já
  existiam (Luís as criou), msilva não sabia; ficaram pra trás da exigência
  de API key (`PRO-553`/`PRO-587`). Yasmin vira cobaia testando a conexão
  no LiveScript; nada vai pra produção sem revisão conjunta Luís+msilva.
  Confusão de branch não resolvida entre os dois sobre onde está o diff
  mínimo de conexão.
- Fluxo Agêntico: dev do A1/A2 começa hoje. Duas decisões de produto de
  Luís — identidade própria por agente + resposta imediata do A1 — viraram
  decisão própria. Desenho mais concreto do A1→A2 (classifica tipo →
  análise contextual → rota por risco). Tensão aberta: critérios de
  classificação do A2 têm ligação com os de priorização do A10? Sem
  convicção de nenhum dos dois lados. Escopo corrigido: só sistemas
  internos do time, não qualquer demanda de qualquer área.
- Resolvido: "a dinda" (open question de `Claude Agent SDK` desde
  2026-08-19) — fluxo pessoal de Luís, LangGraph+Claude Code, funcionando,
  mas não pode usar a assinatura do Claude Code comercialmente.
- New: `meetings/2026-09-15 Proxy e Fluxo Agêntico com Luís.md`,
  `decisions/2026-09-15 Agente voltado a usuário externo precisa de
  identidade própria e resposta imediata.md`.
- Updated: `projects/Airtable Proxy.md`, `projects/Agent Flow.md`,
  `systems/LiveScript.md`, `concepts/Packaging as skills.md`,
  `concepts/Claude Agent SDK.md`, `people/Luís Fernandez.md`,
  `people/Yasmin Macedo.md`, `index.md`.

## [2026-09-16] query | Pendências da reunião de 15/09 com Luís, resolvidas
- msilva confirmou em chat (sem novo raw) que os 3 commitments dele da
  reunião de 2026-09-15 com Luís foram cumpridos: skills atualizadas pra
  API key, branch confirmada, conversa com Yasmin feita.
- Resolve a confusão de branch: são duas branches distintas, não uma
  confusão sobre a mesma — `feature/airtable-proxy-observability` (onde
  `PRO-587` foi commitado) é a certa, sem OTel implementado, porque a
  telemetria é responsabilidade do proxy, não do LiveScript;
  `airtable-observability` é a outra, com a config de OTel/Vercel que
  preocupou Luís.
- Updated: `meetings/2026-09-15 Proxy e Fluxo Agêntico com Luís.md`,
  `systems/LiveScript.md`, `projects/Airtable Proxy.md`, `index.md`.

## [2026-09-16] refactor | Correção — branch do proxy, verificada no repo real
- msilva desconfiou da própria resposta anterior (branch "sem OTel" errada)
  e pediu pra buscar direto no repo. Usado `gh api` contra
  `tech-livemode/livemode-roteiros-nextjs` (branches, commits, diff de
  arquivos por branch vs. `main`) em vez de reconstituir de memória.
- **Correção**: não existe `airtable-observability` — as duas branches
  reais são `feature/airtable-proxy` (2 arquivos, 1 commit de 26/06, sem
  OTel mas também sem a autenticação por API key — anterior a
  `PRO-96`/`PRO-587`) e `feature/airtable-proxy-observability` (11
  arquivos, OTel real desde 27/06 **e** os commits recentes necessários —
  `PRO-96`, `PRO-587`, docs de 15/09). Nenhuma das duas está pronta como
  está. Decisão de como resolver (cherry-pick vs. aceitar o OTel) deixada
  em aberto — msilva priorizou os outros pontos da reunião com Luís.
- Updated: `meetings/2026-09-15 Proxy e Fluxo Agêntico com Luís.md`,
  `systems/LiveScript.md`, `projects/Airtable Proxy.md`, `index.md`.

## [2026-09-16] query | Plano de rollback do proxy — hipótese refutada, proposta desenhada
- msilva pediu pra desenhar o plano de rollback rápido do LiveScript
  (commitment #4 da reunião de 15/09 com Luís). Verificado direto no
  repo `livemode-roteiros-nextjs` (`gh api`, leitura de
  `lib/services/airtable-monitoring.ts` na branch
  `feature/airtable-proxy-observability`).
- Hipótese do Luís (só variável de ambiente) **refutada**: Vercel exige
  redeploy pra aplicar mudança de env var em Serverless Function (~1-3min,
  não instantâneo).
- Mecanismo real confirmado: um único env var, `AIRTABLE_ENDPOINT_URL`,
  controla SDK e REST; `AIRTABLE_PROXY_APP_KEY` só é exigida quando ele
  está setado.
- Alternativa investigada: flag em runtime. Comparado Vercel Global
  Config (nativo, mas 17 arquivos chamam o wrapper — leitura por chamada
  arriscaria estourar quota/custo) vs. Firestore (já é dependência do
  repo, free tier ~15x maior, ~5x mais barato por leitura, verificado via
  docs oficiais do Google Cloud). Proposta final: flag booleano no
  Firestore + cache em memória (~5-10s) no wrapper compartilhado.
- Mensagem resumindo a proposta enviada a Luís por msilva (Slack, fora
  desta sessão) — resposta ainda pendente.
- Updated: `meetings/2026-09-15 Proxy e Fluxo Agêntico com Luís.md`,
  `projects/Airtable Proxy.md`, `index.md`.

## [2026-09-16] ingest | How to Write an Effective Software Design Document
- Read `raw/Clippings/How to Write an Effective Software Design Document.md`
  (Michael Lynch, publicado 2026-06-23).
- New: `sources/How to Write an Effective Software Design Document.md`.
- Trazido pra estruturar o design doc de A1/A2 (em construção, ainda só em
  chat, não escrito em arquivo): Non-goals absorve a correção de escopo do
  Luís (sistemas internos do time, não qualquer demanda de qualquer área);
  Open Issues (problema · opções · próximo passo) formaliza as duas
  perguntas não resolvidas do M0 (A1+A2 um agente ou dois; A2 acoplado ou
  não ao critério de complexidade do A10) em vez de forçar decisão
  prematura.
- Updated: `projects/Agent Flow.md`, `index.md`.

## [2026-09-16] synthesis | Design Doc — Intake (A1+A2 vira um agente só)
- Construído em chat, seção por seção, com a skill `design-doc` (baseada em
  `sources/How to Write an Effective Software Design Document.md`).
- Resolve a Open Issue "A1+A2 um agente ou dois?" a favor de um agente
  único, "Intake" — as duas responsabilidades (captar/catalogar vs. buscar
  contexto/classificar) seguem como estágios internos, não agentes
  numerados.
- Escopo ficou mais estreito que o desenho original: não avalia risco de
  execução, não decide esteira automática de PR, não decide priorização de
  portfólio — resolve por tabela a tensão A2×A10 registrada em
  `syntheses/A10 avalia saúde, não prioriza portfólio.md`.
- 5 Open Issues residuais: onde mora o catálogo central (Linear Triagem,
  Airtable, outro); quem recebe o ack quando a demanda é lançada direto
  numa base sem conversa de origem; schema do catálogo; se o Intake precisa
  de persona própria; canal de exposição (bot em DM vs. canal que só
  encaminha).
- New: `syntheses/Design Doc — Intake.md`.
- Updated: `projects/Agent Flow.md`, `index.md`.

## [2026-09-17] decision | Rollback do LiveScript e branch de conexão ao proxy resolvidos antes do "Proxy | Próximos Passos"
- Prep pra reunião com Luís e Gabrielle: revisado o Slack e o repo
  `livemode-roteiros-nextjs` pra fechar dois itens em aberto desde
  2026-09-15/16.
- Rollback: Slack (DM Matheus–Luís, 2026-09-16) mostra Luís rejeitando a
  proposta de flag em runtime (Firestore+cache) por complexidade
  desnecessária — prefere só checar env vars do proxy no build/deploy.
- Branch: `git log` no repo real mostra que a "confusão de branch" já foi
  resolvida na prática em 2026-09-16 — não por cherry-pick pontual, mas por
  reimplementação completa do roteamento pelo proxy (19 arquivos, commits
  `83d1a7f`/`84cea6f`) sobre a `feature/airtable-proxy` limpa, descartando
  `feature/airtable-proxy-observability` como fonte. Achado colateral, não
  confirmado: os arquivos tocados incluem os 4 que o gap do `PRO-96`
  (2026-08-26) tinha deixado hardcoded pra `api.airtable.com` — pode fechar
  esse gap por tabela.
- New: `decisions/2026-09-16 Resolver rollback do LiveScript com checagem
  de variáveis de ambiente.md`, `decisions/2026-09-17 Conectar o LiveScript
  ao proxy via feature-airtable-proxy, sem OTel por ora.md`.
- Updated: `meetings/2026-09-15 Proxy e Fluxo Agêntico com Luís.md`,
  `systems/LiveScript.md`, `projects/Airtable Proxy.md`, `index.md`.

## [2026-09-17] query | PRO-96 já mapeava o gap REST que a entrada acima chamou de "não confirmado"
- msilva perguntou se o achado colateral da entrada anterior (gap de REST
  hardcoded, 4 arquivos) já não estava mapeado na `PRO-96`. Sim — a issue
  descreve os 7 pontos com arquivo e linha exatos, e já tinha um fix real
  comentado em 2026-08-26 (`0af8bc4`, branch `-observability`, testado e
  validado no Grafana), via mecanismo centralizado nos wrappers
  compartilhados (`resolveAirtableUrl()`).
- Correção: o `83d1a7f` de 2026-09-16 não fecha um gap por acaso — é uma
  **reimplementação completa e paralela** do mesmo fix, arquivo por
  arquivo, com env vars renomeadas (`AIRTABLE_PROXY_KEY`/`AIRTABLE_PROXY_URL`
  em vez de `AIRTABLE_ENDPOINT_URL`/`AIRTABLE_PERSONAL_ACCESS_TOKEN`). Não é
  regressão porque a branch antiga já estava descartada como fonte.
  `PRO-96` segue `Done`, sem mudança de status.
- Updated: `decisions/2026-09-17 Conectar o LiveScript ao proxy via
  feature-airtable-proxy, sem OTel por ora.md`, `systems/LiveScript.md`,
  `projects/Airtable Proxy.md`, `index.md`.
- Comentário novo deixado na `PRO-96` (Linear) linkando pro fix atual.

## [2026-09-17] refactor | Skill `/weekly-recap` criada
- msilva pediu ajuda com o recap da semana; rascunho inicial errou o
  formato (tabela de status atual, parecido com o que o `/weekly-prep`
  produz) — corrigido pra retrospectivo puro (só o que mudou na semana),
  organizado por projeto. A partir disso, msilva pediu a skill nova,
  construída seção por seção em chat antes de escrever o arquivo (mesmo
  método do `/weekly-prep`).
- Espelha `/weekly-prep`: mesma janela de descoberta (`Glob` na última
  ocorrência, não um "~7 dias" fixo — a cadência do Recap já variou entre
  sexta e quinta), mesmo escopo (só a parte de msilva, mesmo a reunião
  reunindo o time todo), mesmo fluxo de escrita (rascunho em chat →
  confirmação → grava). Fonte primária pro conteúdo é o `log.md` da
  janela, cruzado com `decisions/`/`meetings/` novos e issues do Linear
  fechadas/criadas por msilva — regra central: só entra o que **mudou**
  essa semana, nunca "estado atual do projeto" sem mudança por trás (isso
  já é `projects/*.md`).
- Vive em `dotfiles/claude/skills/weekly-recap/SKILL.md` (global, mesmo
  padrão do `weekly-prep`/`start-day`/`finish-day`), não neste vault.
- Updated: nenhuma página deste vault (skill vive fora dele, como o
  `weekly-prep`).

## [2026-09-21] synthesis | LiveAuth — identidade e autorização por grupo entre apps Livemode
- msilva pediu ajuda pra planejar autorização granular por grupo (a trava
  de domínio existente só resolve autenticação). Construído em chat, seção
  por seção, com a skill `design-doc`. Escopo mudou de "só Fluxo Agêntico"
  pra "abstrato, multi-app", primeiro consumidor concreto sendo a rota
  `/dashboard` (planejada, não implementada) da Airtable Proxy.
- Desenho passou por várias voltas até fechar: (1) fonte de grupo —
  descartado Google Workspace Groups e ABAC, fechado em RBAC com grupo
  como roster arbitrário, não fronteira organizacional; (2) autenticação —
  descoberto que a Livemode já usa Firebase Auth (LiveScript,
  `livemode-roteiros-dev`), então LiveAuth vira abstração sobre Firebase
  Auth em vez de OAuth próprio; (3) onde mora grupo/política — girou entre
  local-por-app e centralizado no LiveAuth várias vezes, fechado em
  LiveAuth decidindo autorização por completo (não só identidade) e
  emitindo um token assinado escopado por app; (4) enforcement —
  isolamento de rede (LiveAuth como reverse proxy completo) considerado e
  descartado, porque Cloud Run restringe ingress por serviço inteiro, não
  por rota; fechado em middleware mínimo por app, instalado por uma skill
  companheira `liveauth-connect` (espelha `airtable-proxy-connect`), pra
  ninguém escrever a integração à mão.
- Cruzado com um resumo colado por msilva de uma sessão paralela (RBAC por
  grupo, Firestore, Google IAP descartado pelo mesmo motivo — não cobre
  Vercel/Cloudflare) — convergência em RBAC/grupo/IAP descartado; diverge
  em onde mora o registro de grupo (Firestore de terceiros vs. dado
  próprio do LiveAuth aqui).
- New: `syntheses/LiveAuth — Identidade e Autorização por Grupo entre Apps
  Livemode.md`.
- Updated: `index.md`. **Por pedido explícito de msilva, não linkado ainda
  de `projects/Airtable Proxy.md` nem da decisão de trava de domínio do
  Fluxo Agêntico** — projeto ainda precisa amadurecer antes de fanar pras
  páginas de entidade.

## [2026-09-21] ingest | DORA Metrics guide (dora.dev)
- Read `https://dora.dev/guides/dora-metrics/` (live WebFetch, sem raw
  local — mesma convenção já usada em `sources/How we built our
  multi-agent research system.md`).
- Achado: o framework oficial da DORA tem **5** métricas hoje (throughput:
  change lead time, deployment frequency, failed-deployment recovery time;
  instability: change fail rate + **deployment rework rate**, nova), não
  as 4 clássicas já citadas nesta wiki via o deck de vendas da Bossabox.
  Sem faixas numéricas (Elite/High/Medium/Low) nesta página específica —
  ao contrário do esperado.
- New: `sources/DORA Metrics Guide.md`.
- Updated: `syntheses/What Bossabox's Assessment suggests for Agent
  Flow.md` (callout de correção — 4 vs. 5 métricas, sem reescrever o que o
  deck da Bossabox de fato disse), `projects/Agent Flow.md` (mesmo
  callout do cross-read da Bossabox, 2026-08-26, ganhou a atualização),
  `index.md`.

## [2026-09-21] synthesis | LiveAuth — confirmação do Luís sobre a skill liveauth-connect
- Conversa com Luís confirma a criação da skill `liveauth-connect`
  (ajusta código do cliente, espelha `airtable-proxy-connect`) — já
  estava desenhada na seção Interfaces do synthesis, agora validada.
- Updated: `syntheses/LiveAuth — Identidade e Autorização por Grupo entre
  Apps Livemode.md`.

## [2026-09-21] lint | health check + fixes
- Rodado o check completo (contradições, staleness, órfãs/dead-ends,
  raw sem página, contradição intra-página, wikilinks quebrados,
  decisão aberta vs. resolvida, callouts `[!msilva]` pendentes).
- Achado real e corrigido: as duas decisions mais novas do LiveScript
  (`2026-09-16 Resolver rollback...`, `2026-09-17 Conectar o
  LiveScript...`) eram linkadas em 6 lugares sem o prefixo de data,
  quebrando o wikilink — causa também das duas aparecerem como órfãs.
  Corrigido o link em todos os call sites, incluindo dois casos com
  quebra de linha dentro do `[[...]]`.
- Corrigido também um line-wrap quebrando a data dentro do link em
  `concepts/Fronteira A10×A14 (informação e métricas).md` (linha 387).
- `reference/AIRTABLEGC-34.md`: `status: active` → `stale` (Jira já é
  legado, página não é mais mantida) e `updated` atualizado.
- Sem ação: demais achados são ruído esperado (source pages de uma
  sessão só, meeting/people pages naturalmente paradas, dois clippings
  reais ainda não ingeridos — decisão de ingest fica para quando
  msilva pedir) ou falsos positivos já descartados no próprio check.
- Updated: `index.md` (×2 blocos), `projects/Airtable Proxy.md` (×2),
  `meetings/2026-09-15 Proxy e Fluxo Agêntico com Luís.md` (×2),
  `systems/LiveScript.md`, `decisions/2026-09-17 Conectar o LiveScript
  ao proxy via feature-airtable-proxy, sem OTel por ora.md`,
  `concepts/Fronteira A10×A14 (informação e métricas).md`,
  `reference/AIRTABLEGC-34.md`.

## [2026-09-22] synthesis | LiveAuth — nome fechado com Luís
- msilva confirmou em chat: nome do projeto fechado como LiveAuth com
  Luís (conversa fora do Slack, sem transcript). Falta validar com a
  Gabi antes de considerar definitivo.
- Updated: `syntheses/LiveAuth — Identidade e Autorização por Grupo
  entre Apps Livemode.md` (nota datada + novo Open Issue), `index.md`.

## [2026-09-24] query | LiveAuth virou POC no Linear
- msilva apontou que o LiveAuth já existe como POC no Linear (projeto
  `LiveAuth - POC`, P-PRO-29, iniciativa LiveAuth), pedido de
  `get_project`/`list_issues`. Estado: In Progress, `targetDate`
  2026-09-25, 3/4 issues `Done` (PRO-711 login restrito a
  @livemode.com, PRO-714 login único decide quem entra, PRO-713 tela
  do grupo `admin-proxy`); PRO-717 (skill de auditoria de auth) em
  andamento. Nenhuma issue cobre deploy em produção — sinalizado como
  gap, sem issue criada ainda.
- New: `projects/LiveAuth.md` — página de entidade acompanhando o
  estado de execução, separada da synthesis (que segue como o
  desenho).
- Updated: `syntheses/LiveAuth — Identidade e Autorização por Grupo
  entre Apps Livemode.md` (nota de graduação a POC, remove "ainda não
  linkado"), `index.md` (nova linha em Projects, linha da synthesis
  atualizada).

## [2026-09-24] lint | correções aplicadas
- Rodado o lint completo da wiki (delegado a um fork, ~40 páginas
  `active` checadas, wikilinks, órfãs, raw/ sem cobertura, contradição
  intra-página, `[!msilva]` pendentes). Achados sem ação: stale claims
  esperados em `decisions/`/`sources/`/`people/`; nenhuma órfã real;
  2 `raw/` genuinamente sem página (`2026-06-14 Papo de Projetos` e
  `2026-09-22 Agente de portfólio`, ambas notas do Gemini); nenhum
  callout `[!msilva]` pendente.
- Corrigido: dois wikilinks quebrados por falta de prefixo de data
  (apontavam pro decision certo mas sem resolver) em
  `projects/Airtable Proxy.md` e `meetings/2026-09-15 Proxy e Fluxo
  Agêntico com
  Luís.md`, agora `[[2026-09-17 Conectar o LiveScript ao proxy via feature-airtable-proxy, sem OTel por ora]]`
  e
  `[[2026-09-16 Resolver rollback do LiveScript com checagem de variáveis de ambiente]]`.
- Corrigido: `syntheses/What should the Agent Flow research phase
  study.md` listava "A1 + A2 um agente ou dois?" como pergunta aberta;
  já resolvida em 2026-09-16 (virou o agente único **Intake**, ver
  [[Design Doc — Intake]]) — riscado e marcado resolvido.
- Não aplicado, fica pra msilva confirmar: se a rotação de credenciais
  sinalizada em `[!danger]` no `index.md` (pendente desde 2026-08-11)
  já foi feita — `systems/Proxy Environments.md` não teve nenhum touch
  desde 2026-08-24 que confirme isso.

## [2026-09-24] query | inventário de trava de domínio/auth pro LiveAuth
- Pergunta de msilva: quais repos na conta GitHub `tech-livemode`
  implementam trava de domínio, pra medir o impacto de uma futura
  migração pro [[LiveAuth]]. Pesquisa via `gh` cobrindo a org
  `livemode-org` (34 repos) e os repos pessoais da conta `tech-livemode`
  (59 repos).
- Lacuna de método achada no caminho: primeira rodada usou
  `gh api search/code`; msilva achou por fora, na Vercel, um deploy
  (`tasks-projetos`, `/login`) que a busca não indexava (nem
  `filename:middleware.ts` retornava o arquivo, que existia). Segunda
  rodada trocou pra varredura direta de árvore de arquivos (API de
  conteúdo), confiável, não depende de indexação.
- Achado: **11 deploys** com auth própria, em 5 padrões distintos —
  skill `trava-de-dominio` (5, já conhecida), Auth.js/NextAuth própria
  com domínio restrito por código (5, RBAC por pessoa em 2 delas),
  sessão Firebase própria (1, `tasks-projetos`, arquitetura mais
  parecida com o próprio LiveAuth). Mais 2 com Basic Auth (modelo
  diferente) e 10 repos com `vercel.json` sem gate detectável no código
  (não é prova de ausência). Nenhum dos 11 é consumidor do LiveAuth
  hoje. Achado colateral: `livemode-org/livemode-juridico` existe vazio,
  o app real mora só na conta pessoal — mesma fragmentação de ownership
  já vista na trava de domínio.
- Achado colateral que resolve um Open Issue: `livemode-org/livemode-
  liveauth` já existe (Cloudflare Worker, skill `liveauth-connect` já
  no repo); `.firebaserc` aponta pro projeto Firebase dedicado
  `livemode-liveauth-42ca1`, não o `livemode-roteiros-dev`
  compartilhado com o LiveScript.
- New: `syntheses/Trava de domínio e autenticação — inventário para o
  LiveAuth.md`.
- Updated: `projects/LiveAuth.md` (Open questions + nova seção de
  impacto), `syntheses/LiveAuth — Identidade e Autorização por Grupo
  entre Apps Livemode.md` (Open Issue do projeto Firebase marcado
  resolvido), `index.md` (nova linha em Syntheses, linhas de LiveAuth
  atualizadas em Projects e Syntheses).

## [2026-09-24] query | correção — inventário de auth tinha lacuna de método
- msilva apontou que o LiveScript (`livemode-roteiros-nextjs`) tem login
  em produção (`roteiros.livemode.space/auth/signin`) mas a synthesis
  do mesmo dia listava esse repo como "sem gate detectável" — a
  varredura de árvore de arquivos só procurava `middleware.js/ts`,
  `functions/`, `vercel.json` na raiz; o LiveScript protege por
  `app/(auth)/layout.tsx` (client) + validação de token nas rotas de
  API (`withApi`, server), sem middleware nenhum — sinal que o método
  não pegava.
- Rodada uma terceira passada (grep de `auth`/`signin`/`login`/
  `passport` na árvore inteira de todo repo antes marcado "sem gate")
  e achou mais 5 casos reais perdidos pela segunda rodada:
  `caz-tv-escala-hub` (Supabase, domínio confirmado), `portal-
  audiencia-programacao` (Express+Passport, servidor próprio),
  `livemode-video-downloader` (Firebase, infra em Terraform),
  `livemode-projects-management` (Firebase + **autorização por grupo
  própria**, `authz.ts` — precedente mais próximo do objetivo do
  LiveAuth achado em todo o levantamento), `copa-audiencia`/
  `reports-app` (senha única, não domínio — some da lista "sem gate"
  mas não conta como app domain-restricted).
- Checagem extra por `firebase.json` na raiz (Firebase Hosting não
  aparece em `vercel.json`) não achou nenhum caso novo — os outros
  resultados eram repos vazios (placeholder), confirmado por leitura
  direta.
- Total corrigido: 17 deploys com auth/domínio próprio (era 11) + Fluxo
  Agêntico = 18 apps; lista "sem gate detectável" caiu de 10 pra 6
  repos.
- Updated (correção inline, nada reescrito por cima): `syntheses/Trava
  de domínio e autenticação — inventário para o LiveAuth.md` (Método,
  Padrões 3–6 reescritos, Implicação, Open questions),
  `projects/LiveAuth.md` (seção de impacto), `index.md` (linhas de
  LiveAuth em Projects e Syntheses).

## [2026-09-24] query | segunda correção — auth embutida no HTML escapava do grep
- msilva perguntou "quais apps podemos ter deixado de fora" — pergunta
  aberta, não apontando um caso específico. Investigação achou mais uma
  lacuna de método real: a rodada 3 (grep de palavra-chave) buscava só
  em **nome de arquivo**, não em conteúdo — auth embutida direto num
  `index.html`, sem arquivo próprio, passava batido.
- Achado concreto: `chamados-administrativo` e `liberacao-acesso`
  (cluster do `hub-administrativo`) tinham sido classificados sem gate;
  na verdade usam Google Identity Services embutido no HTML +
  validação real de `id_token` no worker `chamados-administrativo-worker`
  (chama `oauth2.googleapis.com/tokeninfo`, confere `aud` + domínio).
  `portal-salas-realtime` (mesmo cluster) segue o mesmo contrato.
- Rodada uma quarta passada: grep de **conteúdo** (não só nome de
  arquivo) nos 6 repos que ainda restavam "sem gate detectável". Achou
  mais 2 casos reais — `content-pulse` (login Google só no client, sem
  nenhum backend, o padrão mais fraco do levantamento) e confirmou
  `copa2026-labelling` como **aberto de propósito** (Firebase Realtime
  Database sincronizado sem login, regra recomendada no próprio código
  é `.read`/`.write` público — achado sem ambiguidade, não é limite de
  método).
- Dois candidatos ficaram sem confirmação por código, registrados como
  tal: `painel-salas` (sem sinal de auth, mas o backend que consome
  exige token — não dá pra saber sem abrir a URL) e `livemode-brain`
  (sem sinal de auth e sem pipeline de deploy encontrado — não está
  claro se está publicado).
- Total corrigido de novo: 20 deploys com auth/domínio próprio (era 17)
  + Fluxo Agêntico = 21 apps; mais 1 app confirmado aberto e 2
  candidatos não confirmados.
- Updated (correção inline de novo): `syntheses/Trava de domínio e
  autenticação — inventário para o LiveAuth.md` (Método, Padrões 7–8
  novos, seção "Achado sem ambiguidade" e "Candidatos a gap" novas,
  Implicação, Open questions), `projects/LiveAuth.md` (seção de
  impacto), `index.md` (linhas de LiveAuth em Projects e Syntheses).

## [2026-09-25] ingest | MKT1 "Marketing teams are stuck in single-player Claude mode" (parte 1)
- Lido `raw/Fichamento da newsletter de mkt1 - primeira parte.md` (fichamento
  próprio de msilva, com 4 imagens coladas) + data/título/autora confirmados
  via WebFetch no artigo original (Emily Kramer, MKT1, 2026-07-27).
- New: `sources/Marketing teams are stuck in single-player Claude mode. Here's
  how to go multiplayer.md` — framework dos 4 Cs, taxonomia de capability
  (skill/agent/sub-agent/workflow/MCP/plugin), as 12 perguntas de sistema
  multiplayer, e o pipeline de skills-que-mantêm-skills (Build/Review/Publish
  + Dupe Check/Update + Maintain/Repo Stats).
- Updated: `concepts/Packaging as skills.md` (nova seção "Framework externo —
  MKT1 '4 Cs'", citando o repo `livemode` da Carol como instância real do
  padrão descrito; nova open question sobre como a skill de manutenção
  acessaria contexto da skill mantida — pergunta do próprio msilva, sem
  resposta na fonte), `index.md` (linhas em Sources e Concepts).
- Parte 2 da série ("Inside the multiplayer AI setups at Mintlify, LangChain,
  and Buffer") discutida mas não ingerida — fica como to-do, wikilink sem
  página ainda.

## [2026-09-25] synthesis | A6 Curador deve padronizar e sinalizar defasagem de skills
- Discussão em chat a partir da pergunta em aberto de `Packaging as skills`
  (o que packaging não resolve: manutenção) cruzada com a leitura da MKT1
  parte 1. Correção de enquadramento no meio do caminho: curadoria já
  pressupõe padronizar o que existe e o que vem, não é ampliação de escopo
  de A6 — só explicita a função "templates" que Luís já tinha nomeado em
  2026-08-19.
- New: `syntheses/A6 Curador deve padronizar e sinalizar defasagem de
  skills.md` — dá dono à pergunta "qual deveria ser o padrão" de
  `Packaging as skills` e à lacuna de "sinal entre agentes" de
  `Vocabulário do Fluxo Agêntico`. Autoridade (propor vs. bloquear) e se
  é função nova ou só explicitação seguem abertas; não passou por
  Luís/Gabrielle.
- Updated: `concepts/Packaging as skills.md` (open question ganha
  candidato a resposta parcial), `index.md` (linha em Syntheses).
- Pendente, não feito nesta sessão: 3 reações de msilva do fichamento
  ainda faltam em `sources/Marketing teams are stuck in single-player
  Claude mode...md` (desperdício de oportunidade, AGENTS.md, Collaboration
  como C mais importante), um trecho inventado por Claude a corrigir, e a
  citação do caso Buffer (que é da Parte 2, não da Parte 1) a ajustar.

## [2026-09-25] refactor | corrige lacunas do fichamento MKT1 apontadas por msilva
- Updated: `sources/Marketing teams are stuck in single-player Claude
  mode...md` — 3 reações de msilva do fichamento que tinham ficado de
  fora (desperdício de oportunidade de não avançar junto com IA;
  AGENTS.md como "capacidade"; Collaboration como C mais importante);
  removido trecho inventado por Claude, atribuído por engano a msilva, na
  frase sobre David Johnson-Igra; citação do caso Buffer removida e
  marcada como pertencente à Parte 2 (não ingerida), não a esta página.

## [2026-09-25] ingest | MKT1 "Inside the multiplayer AI setups..." (parte 2)
- Lido `raw/Fichamento da newsletter de mkt1 - segunda parte.md`
  (fichamento próprio de msilva, sem imagens desta vez); data/título
  confirmados no clip já existente em `raw/Clippings/`.
- New: `sources/Inside the multiplayer AI setups at Mintlify, LangChain,
  and Buffer.md` — casos Buffer/LangChain/Mintlify aplicando os 4 Cs.
  msilva puxa 4 pontos próprios: restrição de design (agência individual
  do time), confirmação independente da divisão de A6, distinção
  harness vs. gerenciamento de skills, e preocupação com acoplamento ao
  dashboard do Fluxo Agêntico.
- Updated: `syntheses/A6 Curador deve padronizar e sinalizar defasagem de
  skills.md` (segunda leitura independente reforça a mesma divisão),
  `concepts/Agent Harness Template.md` (nota sobre harness vs. skill
  management), `projects/Agent Flow.md` (2 open questions novas —
  agência individual do time, acoplamento ao dashboard), `index.md`
  (Sources, Concepts, Syntheses, Projects).

## [2026-09-25] ingest | MKT1 "Inside team MKT1's multiplayer AI setup" (parte 3)
- Lido `raw/Fichamento da newsletter de mkt1 - terceira parte.md`
  (fichamento curto, sem imagens); data/título/autoria confirmados via
  WebFetch no artigo original (Emily Kramer + Halley Johnson,
  2026-09-17).
- New: `sources/Inside team MKT1's multiplayer AI setup.md` — a MKT1
  aplica o framework a si mesma (2 repos, 100+ skills, 30+ rotinas).
  Revela o mecanismo real de `/skill-update`: manual, session-scoped, lê
  só a sessão em que a skill foi usada — não a skill em abstrato.
  Detecção sem gatilho humano (`/skill-audit`, `/team-repo-stats`) é
  rasa (duplicata/atividade de git, não conteúdo).
- Updated: `concepts/Packaging as skills.md` (open question de
  manutenção ganha mecanismo real, não mais só candidato), `syntheses/A6
  Curador deve padronizar e sinalizar defasagem de skills.md` (terceira
  leitura — dado a favor de A6 propor/sinalizar em vez de atualizar
  sozinho), `index.md` (Sources, Concepts, Syntheses).
- Teste de férias/computador novo do artigo converge, sem msilva ter
  puxado a conexão sozinho, com o que Gabrielle e Mafê já tinham
  levantado no thread do Slack `#projetos` (2026-09-24/25, resposta ao
  pedido da Carol sobre as newsletters) — registrado como nota, thread
  em si ainda não virou página própria na wiki.

## [2026-09-30] ingest | LiveAuth discovery com Gustavo Cruz (Hub Fiscal)
- Lida transcrição do Granola (reunião "Gustavo / Matheus", 2026-09-30,
  via `get_meetings`/`get_meeting_transcript`). Diarização ausente (canal
  único de microfone); Granola's próprio resumo parece ter invertido
  Matheus e Gustavo nos itens de ação. Atribuição reconstruída por
  conteúdo e confirmada com msilva em chat antes de escrever: Gustavo
  Cruz é o dono do hub fiscal, msilva lidera o discovery do LiveAuth.
  Duas correções feitas por msilva depois do rascunho: ERP é TOTVS (não
  TOTI); Gustavo não é o único usuário do hub. Commitment de msilva
  mandar prompt de rate limiting via Slack foi descartado por ele e
  removido da nota.
- New: `meetings/2026-09-30 LiveAuth - Discovery com Gustavo Cruz (Hub
  Fiscal).md`, `people/Gustavo Cruz.md`, `people/Marina Ferrão.md`.
- Updated: `projects/LiveAuth.md` (nova seção com os dois casos de uso —
  hub fiscal do Gustavo, requisito de granularidade via Marina Ferrão),
  `people/Marina.md` (open question cruzando com Marina Ferrão),
  `index.md` (People, Meetings, entrada do LiveAuth em Projects).

## [2026-10-01] ingest | 1-1 Matheus - Luís
- Lida transcrição do Granola (`get_meetings`/`get_meeting_transcript`,
  reunião "Matheus / Luís 01-10"). Diarização confiável por fonte de
  áudio: `Microphone` = msilva (gravador confirmado), `System audio` =
  Luís (confirmado pelo título e pelo conteúdo).
- Achado central: três violações concretas, no mesmo 1:1, da norma já
  registrada em
  [[2026-08-18 Bring options to Luís before deciding, communicate async and often]]
  — intake retomado sem avisar, Cloudflare
  Workers escolhido no lugar do Next.js sem comunicar, Supabase adotado
  por ruído de comunicação (Luís alega decisão contrária prévia, sem
  registro nesta wiki — ficou como open question). Corolário novo:
  equipe técnica (não de produto) deve manter stack simples e
  padronizada, GoLang no proxy é a única exceção justificada.
- Também: feedback sobre a saída dos agentes do [[Agent Flow]]
  (descreve dado, não recomenda ação — exceção boa no Pulso); Luís
  começou a remover numeração de milestone nos próprios projetos;
  desenho de testes end-to-end determinísticos com Playwright
  (isolando a comunicação com Airtable) como próxima frente pra msilva
  e Yasmin.
- Confirmado com msilva antes de escrever: não criar agora a synthesis
  de "Supabase vs. alternativas" (só quando a análise sair), não abrir
  issue no Linear pro commitment (fica só registrado na wiki por ora).
- New: `meetings/2026-10-01 1-1 Matheus - Luís.md`.
- Updated: `decisions/2026-08-18 Bring options to Luís before deciding,
  communicate async and often.md` (seção "Violated, 2026-10-01"),
  `people/Luís Fernandez.md`, `projects/Agent Flow.md` (novo callout),
  `syntheses/Design Doc — Intake.md` (Open Issue 1 parcialmente
  respondida), `index.md` (Projects, People, Decisions, Syntheses,
  Meetings).

## [2026-10-02] synthesis | Desenho de um Skills Registry corporativo
- Ponto de partida: esboço de msilva (imagem, não salva em `raw/`) com um
  "Skills registry" central + servidor MCP/API + usuários. Validados em
  chat os três problemas reais por trás: compartilhamento manual/defasado,
  manutenção que não propaga, controle de qualidade inexistente (caso
  real: skill `pm-linear`), escala "todos".
- Plugin marketplace do Claude Code pesquisado e descartado como solução
  única — resolve distribuição/versionamento, mas não é harness-agnostic
  (requisito de msilva). Formato de pacote resolvido com a spec aberta
  `agentskills.io/specification` (`SKILL.md`), confirmada cross-harness via
  `agentskills.io/clients.md` (~45 adotantes).
- Problema de trigger mapeado (nada faz o modelo chamar `search_skills`
  sozinho) e seis alternativas comparadas; hook nativo por harness
  escolhido por msilva. Pesquisado suporte a hook-equivalente em 14
  harnesses — 11 confirmados, sem padrão cross-vendor (Agent Plugins Spec
  exclui hooks de propósito). Escopo final, decidido por msilva: Claude
  Code, Cursor, Codex/GPT, Gemini CLI — os 4 com suporte confirmado sem gap
  de documentação.
- New: `syntheses/Desenho de um Skills Registry corporativo.md`.
- Updated: `concepts/Packaging as skills.md` (nova seção "Candidato a
  arquitetura — Skills Registry"), `syntheses/A6 Curador deve padronizar e
  sinalizar defasagem de skills.md` (link relacionado), `index.md`
  (Syntheses).

## [2026-10-02] synthesis | LiveStry — segundo esboço e comparação com Claude Marketplace
- msilva trouxe uma segunda versão do diagrama, já nomeada **LiveStry**
  (convenção Live*). Novidades: "Manutenção" explicitada entre as funções
  do registry; "Upload de skills → Esteira de qualidade" nomeando o gate
  de qualidade que ficou em aberto (ainda sem definir o que ela roda); três
  pitches ("Soluciona?"), um deles ("skill de mapeamento das skills
  pessoais e de projeto") com escopo ainda não esclarecido.
- Inconsistência encontrada e corrigida na arquitetura: o diagrama descrevia
  o trigger como "busca semântica e hook ao inicializar a sessão", mas
  `SessionStart` roda antes de haver texto do usuário pra servir de query.
  Corrigido para `UserPromptSubmit` (busca por turno, com o texto do
  usuário) + `SessionStart` opcional (só catálogo estático).
- Construída comparação LiveStry × Claude Marketplace nos três eixos do
  diagrama (granularidade de controle, analytics, provider lock-in) —
  marketplace nativo não cobre nenhum dos três assim que entra o requisito
  harness-agnostic.
- Updated: `syntheses/Desenho de um Skills Registry corporativo.md` (nova
  seção "Segundo esboço", nova seção "LiveStry vs. Claude Marketplace",
  correção do trigger na arquitetura, open issues atualizadas), `index.md`
  (entrada de Syntheses).

## [2026-10-05] ingest | Carolina - Matheus, feedback dos reports do A14
- Lido `raw/carol-matheus.pdf` (transcrição enviada por e-mail pela
  Carolina, 2026-10-05 09:40; Speaker A = Carolina, Speaker B = msilva,
  confirmado por msilva).
- New: `meetings/2026-10-05 Carolina - Matheus (feedback reports A14).md`
  — revisão de produto dos status updates semanais do A14: três blocos
  (falta de dado · alertas/progresso · sugestões), sinais errados
  conferidos ao vivo, estágio de ciclo de vida questionado pra v1, agente
  separado para sistemas em manutenção, agente "pré-requisito" de
  completude de dados. Nenhuma decisão formal.
- Linear (projeto `A10 & A14 — Homologação`): criadas PRO-860 (pausar
  publicação semanal e reenviar a última rodada com feedback) e PRO-861
  (spike: mapeamento dos sinais errados pra investigação, por escolha de
  msilva em vez de correção direta).
- Updated: `projects/Agent Flow.md` (callout novo), `people/Carolina
  Bezerra.md`, `concepts/Fronteira A10×A14 (informação e métricas).md`,
  `concepts/Linear Project Structure.md` (status de projeto sem valores
  customizados), `index.md`.
- Achado lateral: o Linear mostra o A10/A14 bem à frente da wiki (estágio
  por projeto PRO-669/704, prioridade calculada PRO-785, publicação
  semanal PRO-667 etc., todas Done) — nada disso foi ingerido aqui ainda.

## [2026-10-05] refactor | PRO-860 — validação pelo preview do dashboard, sem reenvio
- msilva: não vai reenviar a última rodada de reports do A14; vai pedir ao
  pessoal que revise o preview no dashboard.
- Linear: PRO-860 com título/descrição/checklist ajustados.
- Updated: `meetings/2026-10-05 Carolina - Matheus (feedback reports
  A14).md` (commitment com correção inline), `projects/Agent Flow.md`
  (callout), `index.md`.

## [2026-10-05] refactor | Lista de tarefas enviada à Carolina; estágio sai da análise, fica como campo
- Lido o thread do DM com Carolina no Slack (2026-10-05 10:36–10:54): ela
  pediu a lista de tarefas que saiu da reunião, msilva mandou 7 itens, todos
  já cobertos por PRO-860/PRO-861.
- msilva esclarece: o estágio de vida **não é removido como campo**, só sai da
  análise do A10 e do A14 por enquanto. PRO-860 deixou de dizer "avaliar
  tirar" e passou a dizer isso.
- Updated: `meetings/2026-10-05 Carolina - Matheus (feedback reports
  A14).md` (seção "Depois da reunião"), `projects/Agent Flow.md` (callout).
- Ainda em aberto: a pausa do cron vale também para a publicação do A10 na
  iniciativa? A mensagem dizia "update dos agentes", mas a PRO-860 cita só
  o A14.

## [2026-10-05] ingest | Cognee — Introduction
- Lido `raw/Clippings/cognee introduction.md` (livemode-raw); doc completa
  lida ao vivo em `docs.cognee.ai` (overview, architecture, improve,
  feedback, fact validity, multi-user/permissions, plugin do Claude Code).
- Discutido com msilva: (1) RAG no `agent_facts` foi descartado por
  complexidade, não princípio — solução pronta é bem-vinda; (2) o Cognee não
  tem gate humano nativo: curadoria por LLM (curator + writer/rejecter no
  `improve`) e feedback 1–5 como sinal de ranking, desligado por padrão; um
  propõe→aprova dá para montar por fora (sessão como staging, ou dataset
  `proposals` vs. `approved` com permissões separadas; `close_node` como
  `retired`, só no Ladybug e sem filtro na busca); (3) escopo é
  time/organização — este wiki é a versão pessoal do msilva; (4) msilva
  quer um roteiro guiado de estudo.
- New: `sources/Cognee - Introduction.md`, `syntheses/Cognee como memória
  dos agentes e do time.md` (inclui roteiro de estudo em 6 passos).
- Updated: `decisions/2026-09-10 Memória de fatos do agente
  (agent_facts).md` (esclarecimento inline sobre o descarte do RAG),
  `index.md`.

## [2026-10-05] synthesis | PRO-870 — spike de estudo do Cognee
- Criada a PRO-870 no Linear: Spike, Infra do Fluxo Agêntico, Todo, prazo
  2026-10-09 (msilva: "priorizado, com prazo até sexta agora"), Effort M,
  relacionada à PRO-517. Escopo = passos 1–5 do roteiro; feedback e
  destilação fora.
- Updated: `syntheses/Cognee como memória dos agentes e do time.md`,
  `index.md`.

## [2026-10-06] refactor | merge da branch `mac` em `work`
- Resolvidos os três conflitos de merge (`index.md`, `log.md`,
  `projects/Agent Flow.md`) entre o trabalho feito no PC de casa (mac,
  esquecido sem push) e o trabalho feito hoje no PC do trabalho. Todos os
  conflitos eram aditivos — os dois lados só tinham adicionado conteúdo em
  pontos diferentes, nenhuma contradição real.
- Reordenados os dois itens de 2026-09-08 na lista de Meetings do
  `index.md` pra posição cronológica correta (antes de 2026-09-14).
- Push feito pra `origin/work`.

## [2026-10-06] ingest | Feedback pra Carol sobre o Guia de um Builder
- Carolina Bezerra pediu feedback sobre o seu projeto **Guia de um Builder**
  (https://guia-de-um-builder.livemode.space/). Repo
  `livemode-org/guia-de-um-builder` lido por completo via GitHub (login
  Google da página impedia fetch direto).
- Três dúvidas do rascunho de msilva (`raw/Feedback Carol guia de um
  builder.md`) viraram achados confirmados contra o código-fonte:
  inconsistência "etiqueta"/"TAG" na própria página, revisão trimestral sem
  mecanismo especificado no contrato, "SSO" usado sem explicação.
  Feedback reescrito na voz do msilva (perfil levantado a partir de
  mensagens reais dele no Slack) e enviado por Slack.
- Mesma investigação corrigiu o entendimento de msilva sobre o **Sentinela**
  (artefato `liveauth-vs-sentinela.html` de 2026-09-22 dizia que quem roda é
  o time de TI depois do deploy; na verdade é a própria pessoa que
  construiu, antes e depois do deploy, em duas passadas).
- New: `sources/Feedback Carol guia de um builder.md`,
  `systems/Sentinela.md`.
- Updated: `people/Carolina Bezerra.md` (dona do Programa de Governança),
  `projects/Agent Flow.md` (link `[[linear-a1-a2-project]]` sem disclaimer
  corrigido, achado do lint abaixo), `index.md` (Systems, Sources).
- Perfil de voz do msilva pra comunicação registrado em
  `C:\Users\msilva\.claude\skills\team-comms\SKILL.md`, levantado a partir
  de mensagens reais dele no Slack — não é página desta wiki.

## [2026-10-06] lint
- Health check completo (29º registrado). Sem contradições entre páginas;
  uma única staleness real (`systems/Proxy Environments.md`, rotação de
  credenciais ainda não confirmada desde 2026-08-21); sem órfãs reais; 3
  clippings novos em `raw/Clippings/` ainda não ingeridos (DAGs
  orchestration, Mem0, Enterprise Agent Build & Runtime — msilva optou por
  não ingerir agora); link `[[Sentinela]]` sem página corrigido (ver ingest
  acima); link `[[linear-a1-a2-project]]` sem disclaimer corrigido no
  `Agent Flow.md`. `Agent Flow.md` (1593 linhas, 84 edits) só foi lido até a
  metade por orçamento — não confirmado como livre de contradição interna,
  sinalizado como pendente de verificação. Zero callouts `[!msilva]` sem
  log.

## [2026-10-06] synthesis | Cognee — grafo é necessário?
- Discussão em chat (não transcript): msilva concluiu que o grafo vale a
  pena para a memória de time/organização do PRO-870 — a necessidade real
  é travessia relacional, não só factoide isolado, mesmo padrão que este
  wiki já modela via wikilinks.
- Updated: `syntheses/Cognee como memória dos agentes e do time.md`
  (seção "Enquadramento do msilva").

## [2026-10-06] ingest | Mem0 — Introduction
- Lido `raw/Clippings/Mem0 - AI Memory Layer for your Agents & Apps.md`
  (clip de 2026-09-11, sinalizado pendente no lint do mesmo dia). Post de
  lançamento do Mem0: camada de memória pra LLM (detecção → atualização →
  recall com scoring), posicionado contra context window e RAG genérico.
  Não cobre o add-on de graph memory (Neo4j) do Mem0.
- New: `sources/Mem0 - Introduction.md`.
- Updated: `syntheses/Cognee como memória dos agentes e do time.md`
  (nota sobre o comparativo "Mem0 sem grafo" e nova pergunta aberta),
  `index.md` (Sources, Syntheses).

## [2026-10-06] ingest | Vitrine de IA — contrato com o Sentinela
- Lido `livemode-org/vitrine-ia-lmarques` via GitHub (sem cópia em `raw/`):
  scaffold Google AI Studio, catálogo com cadastro de projeto e ranking.
  `CONTRATO-SENTINELA.md` v2 revela o mecanismo de integração: o Sentinela
  (atrás de VPN) puxa a fila da Vitrine (pública, Cloudflare) e grava o
  resultado de volta, nunca o contrário; grau A/B aparece "aprovado", C
  entra no catálogo sem endereço divulgado. Checagem de segurança mais
  recente da própria Vitrine: Grau A.
- New: `systems/Vitrine de IA.md`.
- Updated: `systems/Sentinela.md` (nova seção "Ponte com a Vitrine de IA",
  `Relação com outros sistemas` e `Status operacional` linkando a nova
  página), `index.md` (Systems).

## [2026-10-06] synthesis | Vitrine de IA já modela "Skill", escondida do catálogo
- Lido o código de `App.tsx`/`CadastroModal.tsx` (mesmo repo do ingest
  acima): campo `tipo` já suporta `Projeto`/`Skill`/`Artefato`, com campo
  próprio de comando de ativação (`/nome-da-skill`), exibição do conteúdo
  como `SKILL.md` e contador de downloads; tela de curadoria interna já
  trata os três tipos. Mas o catálogo público filtra `tipo === 'Skill'` de
  propósito (comentário no código: "escondida por ora") e o form de
  cadastro não tem controle pra escolher `tipo` — só entra como Skill por
  edição direta do dado.
- Isso muda o enquadramento do LiveStry: de "paralelo institucional
  parecido" para "candidata a já ser a plataforma, com a parte de skill
  desligada". Achado de código, não levado a ninguém do time ainda.
- Updated: `systems/Vitrine de IA.md` (nova seção "Skill já modelada,
  escondida do catálogo", open question nova), `syntheses/Desenho de um
  Skills Registry corporativo.md` (nova seção "Achado novo", link em
  Relacionado), `index.md` (Systems, Syntheses).

## [2026-10-06] lint | resolve 2 achados — status inválido e syntheses superadas
- **Status inválido**: `syntheses/A10 avalia saúde, não prioriza portfólio.md`
  e `syntheses/Cognee como memória dos agentes e do time.md` tinham
  `status: open`, fora do enum do schema — corrigidas pra `active` (ambas
  seguem genuinamente abertas, workbench de verdade, não resolvidas).
- **Syntheses superadas nunca marcadas**: confirmado em
  `projects/Agent Flow.md` (callout 2026-09-03) que as vias alternativas da
  PoC A10/A14 (PRO-393 Skill, PRO-394 Agent SDK, PRO-395, PRO-377) ficaram
  abandonadas — só a frente LangGraph (PRO-392) seguiu e virou o código real
  em produção. Isso resolve (por via de fato, não pelo critério de
  encerramento original) `syntheses/Como implementar a PoC do A10+A14
  (LangGraph, Skill, Agent SDK).md` e `syntheses/Desenho do agente LangGraph
  para A10+A14.md` — ambas densas demais pra fold, mantidas arquivadas com
  `status: superseded` e nota explicando o que as superou, por
  [[Fronteira A10×A14 (informação e métricas)]].
- Updated: as 4 páginas acima, `index.md` (Syntheses, 2 entradas).

## [2026-10-06] synthesis | LiveStry — gate de qualidade também corroborado pela MKT1
- msilva confirmou em chat o enquadramento "Claude Code tem governança
  limitada sobre skills" lido na síntese; checando, o ponto de gate de
  qualidade já estava documentado ali (Marketplace binário, `claude plugin
  eval` dev-time, `skills-ref validate` só estrutural, update pull,
  telemetria dependente de exporter), mas a corroboração externa — nem a
  MKT1 automatizou manutenção por conteúdo
  ([[Inside team MKT1's multiplayer AI setup]], Parte 3) — não estava citada
  nesta página, só em
  [[A6 Curador deve padronizar e sinalizar defasagem de skills]].
- Updated: `syntheses/Desenho de um Skills Registry corporativo.md` (seção
  "Arquitetura resultante", linka a Parte 3 da MKT1 no ponto de gate de
  qualidade).

## [2026-10-07] ingest | raw/sobre o livestry.md — escopo do LiveStry
- Lido raw/sobre o livestry.md: nota de msilva questionando se o sync local
  das skills no início da sessão é tarefa do LiveStry.
- Discutido em chat: confirmado que "sync local" = o catálogo estático
  leve injetado no `SessionStart`, já citado na arquitetura da página. Sem
  página nova em `sources/` — conteúdo pequeno demais, dobrado direto na
  synthesis.
- Decisão fechada: LiveStry se restringe ao repositório/registry central
  (MCP `search_skills`/`load_skill`); a sincronização/injeção local via
  hook do harness é outra abstração, dono ainda não definido.
- Updated: `syntheses/Desenho de um Skills Registry corporativo.md` (nova
  seção "Escopo: LiveStry termina no repositório", bullet novo em "O que
  continua em aberto"), `index.md` (entrada LiveStry).

## [2026-10-07] synthesis | LiveStry — duas opções pro mecanismo de sync local
- Discussão em chat sobre como a abstração de sync local funcionaria:
  coldstart (fetch síncrono no `SessionStart`, sem processo residente) vs.
  serviço persistente a nível de OS (systemd/launchd/Windows Service,
  cache sempre quente, elimina latência por sessão ao custo de instalação e
  manutenção cross-platform). Cache local com refresh assíncrono sem
  processo residente foi descartado — não resolve primeira sessão nem
  sessão já em andamento, sem o ganho real de um serviço persistente.
  Nenhuma das duas opções escolhida ainda.
- Updated: `syntheses/Desenho de um Skills Registry corporativo.md` (seção
  "Escopo: LiveStry termina no repositório" ganha as duas opções mapeadas;
  bullet de "O que continua em aberto" reescrito).

## [2026-10-07] synthesis | Cognee — custo real medido via Langfuse, comparativo de onde rodar
- Consultada a API de métricas do Langfuse (`us.cloud.langfuse.com`) do
  projeto `livemode-fluxo-agentico`: 30 dias (= todo o histórico, começa em
  2026-09-07) = 21,78M tokens / $3,29; últimos 7 dias = 9,84M tokens / $1,24
  — uso acelerando, não estável. Custo baixo por cache de prompt pesado
  (SOUL cacheada por agente).
- Montada tabela comparando Cognee Cloud free tier / Standard / self-host
  dev / self-host produção contra esse volume real: free tier (1M
  tokens/mês) estoura em dias no volume atual da frota; Standard ($1/1M)
  viraria a maior linha de custo LLM do projeto; self-host segue o preço do
  próprio modelo, sem markup.
- Investigado `livemode-fluxo-agentico` (dir adicionada à sessão): a metade
  individual de `agent_facts` já está implementada desde 2026-09-11
  (`ff2ad74`), não só desenhada — `core/agent_facts.py`,
  `core/agent_facts_api.py`, com testes. Metade global segue não
  implementada (gate do Luís, PRO-517, intacto).
- Updated: `syntheses/Cognee como memória dos agentes e do time.md` (novas
  seções "Onde rodar — comparativo" e "Achado no código").

## [2026-10-07] synthesis | Cognee — gate confirmado, close_node/Ladybug deixa de ser bloqueio
- Decidido em chat: fila de aprovação (pending/rejected) fica inteiramente
  fora do Cognee, numa tabela própria (hipótese 2 da synthesis confirmada);
  só o aprovado vira `.remember`. Fato desatualizado não precisa manter
  histórico — soma com `.forget` em vez de ser aposentado com `close_node`.
- Consequência: a trava "`close_node` só persiste no Ladybug" deixa de ser
  bloqueio, já que não vamos chamar `close_node`. Qualquer backend de grafo
  (Neo4j, Kuzu-remote, Memgraph) serve — simplifica o passo 4 do roteiro e
  a comparação self-host produção.
- Updated: `syntheses/Cognee como memória dos agentes e do time.md`
  (resolvida a ressalva 3 do gate humano, duas perguntas abertas marcadas
  resolvidas, tabela de comparativo ajustada), `index.md`.

## [2026-10-07] synthesis | Cognee — leaning por centralizar o gate (não fechado)
- msilva: "acho que faz sentido centralizar no Cognee" — mover a fila de
  pending/rejected de `agent_facts` pro dataset `proposals`/`approved` do
  próprio Cognee, em vez de manter as duas coisas em paralelo.
- Contraponto discutido: `agent_facts` já está em produção desde 09-11; o
  Cognee ainda não passou pelos passos 2-6 do roteiro. Centralizar antes de
  validar qualidade/custo/pt-BR arrisca migrar o gate duas vezes se o
  Cognee for descartado. Registrado como **leaning, não decisão fechada** —
  ordem sugerida é validar primeiro, centralizar depois.
- Updated: `syntheses/Cognee como memória dos agentes e do time.md`.

## [2026-10-07] ingest | Reunião Daniel Robillotta / Matheus (Granola)
- Lido transcript + resumo via Granola MCP (note `adeb2e0c-073a-49ff-9694-986fcbec6da1`).
  Diarização de baixa confiança (canal único de microfone); atribuição
  reconstruída por conteúdo e confirmada por msilva em chat.
- Primeiro contato com Daniel Robillotta, novo na Livemode, liderando a
  pedido do CFO Zoca um mapeamento de processos/projetos/ferramentas e API
  keys em uso pelas áreas — contraparte paralela ao LiveAuth. msilva
  demonstrou a POC do LiveAuth; combinaram seguir em paralelo e unir os
  esforços depois, sem desenho de como ainda.
- Confirmado em chat: "Zoca" (CFO citado por Daniel) é a mesma pessoa já
  catalogada como approver financeiro do Pulse; "Gabriela" (chaves de API
  organizadas) é a mesma Gabrielle Ferreira ("Gabi").
- New: `meetings/2026-10-07 Daniel - Matheus (Inventário de Processos e Governança de Auth).md`,
  `people/Daniel Robillotta.md`, `projects/Inventário de Processos e Ferramentas.md`.
- Updated: `projects/LiveAuth.md` (seção da conversa com Daniel),
  `people/Zoca.md` (papel de CFO, link ao inventário), `index.md`.

## [2026-10-07] callout | Correção: fato faltante na reunião com Daniel
- msilva apontou que faltava registrar um fato da reunião: auth/autorização
  hoje é fragmentada, cada projeto/processo implementa sua própria lógica
  sem padrão único (Daniel resumindo o entendimento, msilva confirmando com
  o exemplo de dois projetos reimplementando SSO do Google
  independentemente).
- Updated: `meetings/2026-10-07 Daniel - Matheus (Inventário de Processos e Governança de Auth).md`
  (seção Facts stated).

## [2026-10-07] ingest | Discovery LiveAuth com Marina Ferrão (2026-10-02)
- Lido `raw/Marina _ Matheus - 2026_10_02 14_30 GMT-03_00 - Anotações do Gemini.md`
  (transcript do Gemini, boa diarização — diferente das outras calls de
  LiveAuth, de baixa confiança).
- Follow-up direto ao caso citado de segunda mão por Gustavo Cruz
  (2026-09-30): Marina Souza Ferrão, atendimento, São Paulo, sob Mateus
  Favato. Dor real revelada: compartilhamento de Drive/planilha com
  clientes externos, controlado por convenção (não código), motivado por
  um vazamento de link real durante a Copa — não o caso específico do
  núcleo criativo relatado por Gustavo.
- **msilva reconheceu em tempo real, na própria call, que essa dor pode não
  ser o mesmo problema que o LiveAuth resolve** (LiveAuth restringe login a
  `@livemode.com`; o problema de Marina é acesso de conta externa/cliente)
  — registrado como open issue de escopo, não como requisito novo do
  LiveAuth.
- Confirmado por decisão de msilva em chat: não abrir projeto/concept novo
  pra essa dor agora — fica só como contexto nas páginas da Marina e do
  LiveAuth.
- New: `meetings/2026-10-02 Discovery LiveAuth com Marina Ferrão (Atendimento).md`,
  `people/Mateus Favato.md`.
- Updated: `people/Marina Ferrão.md` (nome completo, time, dores reais —
  antes só citação de segunda mão), `projects/LiveAuth.md` (seção de
  follow-up + flag de escopo), `index.md`.

## [2026-10-07] decision | PRO-870 segue aberta, criada PRO-983 pra rodar a PoC
- Revisado em chat o "pronto quando" da PRO-870: só o desenho teórico do
  gate humano (hipótese 2) foi resolvido; custo de ingestão real, encaixe
  no Postgres, qualidade em pt-BR e recomendação escrita seguem sem
  resposta — todos dependem de rodar o Cognee de verdade.
- Decidido: manter PRO-870 aberta (não fechar reescopada); criar
  [PRO-983](https://linear.app/projetos-livemode/issue/PRO-983/rodar-poc-do-cognee-cloud-com-dados-reais-do-time)
  como sub-issue (parent PRO-870, team Projetos-livemode, projeto Infra do
  Fluxo Agêntico, label Task, estimate S) pra rodar a PoC no Cognee Cloud.
- Fonte do dado de teste decidida em chat: nem a wiki pessoal, nem o
  Airtable legado — **recorte real do time Projetos-livemode inteiro no
  Linear**, por ser o sistema de registro atual, em pt-BR, com volume real.
- Updated: `syntheses/Cognee como memória dos agentes e do time.md` (nova
  seção "Execução da PoC — PRO-983"), `index.md`.

## [2026-10-07] refactor | LiveAuth — Estado reescrito, estava escondendo deploy já feito
- Pedido: atualizar a seção "Estado" (lint tinha flagado linguagem relativa
  obsoleta, "amanhã" pra um targetDate 12 dias no passado).
- Checado direto no Linear: achado maior que o esperado. Dois projetos
  inteiros nunca tinham sido trazidos pra wiki — **LiveAuth em produção**
  (`Completed` 2026-09-24, mesmo dia que a página registrava "falta issue
  de deploy") migrou a hospedagem pra Cloudflare, tíquete de login pro
  Firestore, conexão MCP incluída, login validado ponta a ponta. E
  **Integração com LiveAuth** (conectar o proxy do Airtable como primeiro
  consumidor real) e **LiveAuth - Melhorias** (papel leitura/escrita por
  grupo) existem como projetos `Backlog`, não iniciados.
- "Nenhum consumidor real do LiveAuth hoje" continua verdadeiro — produção
  está no ar, mas ninguém consome ainda.
- Updated: `projects/LiveAuth.md` (seção Estado reescrita com os 4
  projetos e status reais), `index.md`.

## [2026-10-08] ingest | Matheus - Luis (Transição), 2026-10-07 (Granola)
- Lido via Granola MCP (notes.granola.ai/d/f41e9f8e-1a4e-4d73-b040-76e56640cb7f),
  resumo estruturado — sem transcrição verbatim.
- Fato central: Luís Fernandez está saindo da empresa. Divisão de projetos
  decidida na reunião, corrigida por msilva no chat (Yasmin fica com
  LiveScript e Farol, não Luís; projeto compartilhado é "Opta", não
  "Óptica"; o onboarding é o repo `livemode-onboarding-devs`, sem "Bot" no
  nome).
- New: `meetings/2026-10-07 Matheus - Luis (Transição).md`,
  `decisions/2026-10-07 Divisão de projetos na transição de Luís.md`,
  `projects/Onboarding.md`, `projects/Opta.md`, `projects/Live Hub.md`.
- Updated: `people/Luís Fernandez.md` (transição, AirBridge sendo
  desligado), `people/Yasmin Macedo.md` (assume LiveScript/Farol),
  `projects/Airtable Proxy.md` (min-instance 1 antes do go-live, reunião
  admin 09/10, rate limit 429 em aberto, confirma backlog de 3 projetos),
  `projects/Agent Flow.md` (msilva dono único), `index.md`.
- Flagged, não confirmado: `Live Hub` pode se sobrepor ao "Livemode data
  hub" já citado em `projects/Airtable Proxy.md` como sibling project na
  mesma iniciativa — não resolvido nesta operação.

## [2026-10-08] refactor | Live Hub e Livemode data hub são o mesmo projeto
- msilva confirma diretamente: `projects/Live Hub.md` (criada hoje) e o
  "Livemode data hub" que `projects/Airtable Proxy.md` carregava como
  inferência não verificada desde 2026-08-18 são o mesmo projeto.
- Updated: `projects/Live Hub.md` (alias `livemode data hub`, remove
  incerteza), `projects/Airtable Proxy.md` (três passagens que citavam
  "Livemode data hub" como inferência não verificada agora linkam
  [[Live Hub]] e marcam confirmado), `index.md`.

## [2026-10-08] decision | Issues criadas pros 2 commitments do msilva na transição
- De 4 commitments seus na reunião de transição, msilva priorizou os 2 de
  escopo técnico do proxy e confirmou que há projeto — **Melhorias do
  Proxy** (`P-PRO-26`, iniciativa Airtable Proxy, team Projetos-livemode),
  já com as outras duas pendências citadas pelo Luís (PRO-671 painel
  admin, PRO-619 sobrecarga).
- Criadas: [PRO-996](https://linear.app/projetos-livemode/issue/PRO-996/descobrir-como-o-airtable-aplica-o-limite-de-requisicoes-por-base-por)
  (limite 429, estimate XS) e
  [PRO-997](https://linear.app/projetos-livemode/issue/PRO-997/levantar-melhorias-e-riscos-do-proxy-do-airtable-numa-visao-propria)
  (visão própria de melhorias/riscos, estimate S), ambas label Task,
  assignee msilva.
- Updated: `meetings/2026-10-07 Matheus - Luis (Transição).md` (seção
  Commitments referencia as duas issues).

## [2026-10-08] ingest | Discovery LiveAuth com Ana Beatriz Fonseca (Jurídico)
- Lido `raw/Ana Beatriz _ Matheus - 2026_10_08 13_59 GMT-03_00 -
  Anotações do Gemini.md` — transcrição automática do Gemini, confiança
  baixa em termos técnicos (STT corrompe "Vercel"/"GitHub").
- Correção em chat antes de escrever: "não temos projetos públicos" da
  Ana é sobre audiência, não exposição de rede — o hub jurídico já é
  público na rede, protegido só por trava de domínio. É o mesmo
  `livemode-juridico` já catalogado no inventário de 2026-09-24, não um
  app novo.
- New: `meetings/2026-10-08 Discovery LiveAuth com Ana Beatriz Fonseca
  (Jurídico).md`, `people/Ana Beatriz Fonseca.md`, `people/Letícia.md`.
- Updated: `people/Bianca (Bia).md` (desambiguação — "Bia" tem duas
  pessoas distintas na wiki), `people/Kauan.md` (possível mesma pessoa
  no financeiro, não confirmado), `people/Luís Fernandez.md` (deu acesso
  de GitHub, achou vazamento no código do jurídico),
  `projects/LiveAuth.md` (nova seção de discovery), `syntheses/Trava de
  domínio e autenticação — inventário para o LiveAuth.md` (possível
  fechamento do gap "repo fantasma na org", não reconferido no código),
  `systems/Sentinela.md` (evidência de adoção), `index.md`.

## [2026-10-09] ingest | Transcrição parcial (Gemini) da reunião Matheus/Luís 2026-10-07
- Lido `raw/Matheus _ Luis ( Transição) - 2026_10_07 17_35 GMT-03_00 -
  Anotações do Gemini.md` — transcrição verbatim, mas cobre só os
  primeiros ~4m30 de uma reunião de 30min (corta no meio de frase).
- Mesma reunião já ingerida via Granola em `meetings/2026-10-07 Matheus -
  Luis (Transição).md` (commit 487e7f8); conteúdo sobre o proxy é
  redundante com o resumo já registrado. Decisão: não criar página nova
  em `sources/`, só dobrar o que é novo na página existente.
- Updated: `meetings/2026-10-07 Matheus - Luis (Transição).md` — citação
  da transcrição como fonte secundária, novo fact sobre um sistema não
  identificado (usabilidade ruim, em produção, sem uso — Luís queria
  apresentar ao Matheus; não confundir com o "repo fantasma" do LiveAuth
  sem confirmação), nova open question correspondente.
- Em paralelo, no Linear (`Projetos-livemode` / `Melhorias do Proxy`):
  criada [PRO-1004](https://linear.app/projetos-livemode/issue/PRO-1004/preparar-demonstracao-da-integracao-livescript-proxy-pra-reuniao-com)
  (tarefa externa — demonstração do LiveScript+proxy pra reunião de
  2026-10-13 com Luís e Yasmin) e atualizada
  [PRO-997](https://linear.app/projetos-livemode/issue/PRO-997/levantar-melhorias-e-riscos-do-proxy-do-airtable-numa-visao-propria)
  (due date 2026-10-13, critério de apresentação na mesma reunião).

## [2026-10-09] ingest | Matheus - Luís (práticas de IA e governança)
- Lido via Granola MCP (`get_meetings`/`get_meeting_transcript`,
  notes.granola.ai/d/ee29120c-76da-406a-bb9f-8a5497ccd2d3) — transcrição de
  baixa confiança (STT, canal único de microfone, sem diarização).
- Correções confirmadas em chat antes de escrever: "Linnea" → Linear,
  "Manual Rápido"/"Turbo Rápido" → Turborepo, "Homem Zero cognitivo" → Mem0
  e Cognee.
- New: `meetings/2026-10-09 Matheus - Luís (práticas de IA e
  governança).md`.
- Updated: `projects/Agent Flow.md` (otimização de queries ao Linear,
  prática de prompt caching, DRY, proposta de Open Router), `syntheses/Cognee
  como memória dos agentes e do time.md` (reafirma migração de memória
  adiada, consistente com PoC ainda aberta), `index.md`.

## [2026-10-13] ingest | Opta - O que é isso
- Lido `raw/Opta - O que é isso_ - 2026_10_09 17_35 GMT-03_00 - Anotações do
  Gemini.md` — transcrição automática do Gemini, toda a fala atribuída a um
  único locutor (mesmo problema de diarização já visto em
  [[2026-08-25 Farol - Dados]] e no [[Bossabox Engagement]]).
- Discutido em chat antes de escrever: confirmados os três presentes
  (Luís, msilva, Yasmin Macedo); "Mafia"/"Mafê" = Maria Fernanda Lemos,
  "Carol" = Carolina Bezerra, "Gabi"/"GB" = Gabrielle Ferreira. O "Pedro"
  que construiu a Opta API/MCP foi inicialmente confundido com Pedro
  Arantes (externo, Bossabox) — corrigido por msilva: é outro Pedro,
  ligado ao projeto Orca — identificado como Pedro Alves, já cadastrado.
  "Vini" (só primeiro nome) e "Pessanha" (colega já saído da empresa) não
  tinham página — criadas como stubs mínimos.
- New: `meetings/2026-10-09 Opta - O que é isso.md`, `people/Vini.md`,
  `people/Pessanha.md`.
- Updated: `projects/Opta.md` (reescrita completa — histórico de
  ownership, arquitetura em três repos, contrato/chave de API, métricas de
  uso, visão de produto, backlog de melhorias), `people/Pedro Alves.md`
  (dono informal da Opta), `people/Yasmin Macedo.md`,
  `people/Maria Fernanda Lemos.md`, `people/Carolina Bezerra.md`,
  `people/Gabrielle Ferreira.md`, `people/Luís Fernandez.md`, `index.md`.

## [2026-10-13] ingest | PDI Matheus - Gabrielle (validação)
- Lido `raw/PDI _ Matheus __ Gabi - 2026_10_13 17_02 GMT-03_00 - Anotações do
  Gemini.md` — transcrição automática do Gemini, toda a fala atribuída a um
  único locutor (mesmo problema de diarização recorrente); atribuição
  reconstruída por conteúdo.
- Reunião de validação da v1 do PDI de Matheus (skill `pdi-da-area`,
  perfil B). Decide separar a ação de dar feedback num Foco 3 próprio,
  reforçar o Foco 2 com ação de discovery (ouvir mais, pensar em escala/
  arquitetura) e confirma a ação de "vender projeto" como já suficiente.
  Confirma ausência de ciclo formal de senioridade na empresa e descreve o
  perfil buscado pra vaga que substitui o Luís. v2 do painel do PDI em
  elaboração, separada deste ingest.
- New: `meetings/2026-10-13 Matheus - Gabrielle (PDI).md`.
- Updated: `people/Gabrielle Ferreira.md`, `people/Luís Fernandez.md`,
  `index.md`.

## [2026-10-13] decision | PDI Matheus v2 (ajustar, skill pdi-da-area)
- Aplicadas as decisões da validação na v2 do painel (artefato,
  https://claude.ai/code/artifact/e46d94a6-53e9-4b5b-9977-7f297dc61033) e no
  espelho em markdown: ação de dar feedback (F1.3) separada num Foco 3
  próprio; Foco 2 ampliado (F2.1 cobre arquitetura + buscar pessoas
  ativamente); ação de "vender projeto" (F2.3) confirmada sem mudança;
  ritual do 1:1 semanal com o Luís fundido no Recap da Semana (ele sai da
  empresa) — ajustado em chat (F2.4 proposta e descartada por não dar pra
  quantificar de fora, virou pergunta de ritual em vez de ação).
- New: `reference/PDI Matheus 2026.md`.
- Updated: artefato do painel (republicado na mesma URL), `index.md`.
- **Mesmo dia, ajuste fino do ritual**: texto trocado de autorrelato
  ("dizer se...") pra demonstração ("mostrar..., caso tenha") — msilva não
  queria um ritual que só pede pra falar, e sim trazer evidência concreta.
  Updated: artefato do painel (republicado), `reference/PDI Matheus 2026.md`.

## [2026-10-13] synthesis | CrewAI vs LangGraph para o Fluxo Agêntico
- Luís pediu uma comparação LangGraph vs CrewAI (chat, não reunião
  formal). Verificado: docs/pricing do CrewAI (framework open-source
  Agent/Task/Crew/Flow + plataforma Enterprise, memória unificada
  opinativa — LanceDB + LLM em toda gravação/recall) contra o estado real
  do código de `livemode-fluxo-agentico` (já LangGraph+LangChain+Langfuse
  nos 4 agentes, memória determinística via Linear+Postgres, sem busca
  vetorial). Em aberto — msilva volta nisso depois.
- Correção: data de saída do Luís da empresa é fim de outubro/2026, não
  2026-10-07 (essa foi só a reunião de transição) — `people/Luís
  Fernandez.md` e `projects/Agent Flow.md` tinham essa leitura errada.
- New: `syntheses/CrewAI vs LangGraph para o Fluxo Agêntico.md`.
- Updated: `projects/Agent Flow.md`, `people/Luís Fernandez.md`.

## [2026-10-16] ingest | Atas de 14 e 15/10 (proxy, Git/Linear, Recap, PDIs)
- Quatro atas do Gemini ingeridas de uma vez, nenhuma com cópia prévia em
  `raw/`. Exportadas direto do Drive a pedido de msilva — sem
  retranscrição minha, para que sirvam como fonte imutável:
  `raw/2026-10-14 Luis - Yasmin - Matheus (demo do proxy).md`,
  `raw/2026-10-14 Workflow de Git + Linear Status.md`,
  `raw/2026-10-15 Papo de Projetos.md`,
  `raw/2026-10-15 Recap da Semana.html` (HTML porque o export Markdown
  desse não cabia no caminho sem passar pelo contexto do agente).
- **Decisão real extraída**: migração obrigatória para o proxy — skill de
  integração distribuída e todas as chaves diretas do Airtable
  desabilitadas após ~2 meses.
- **Correções feitas pelo código, não pela ata** (repos conferidos em
  `C:\Users\msilva\projects\`):
  - Os antipadrões do proxy não são detectados no Go — `telemetry.go`
    emite sinais crus e os rótulos vivem nas queries de
    `grafana/dashboards/airtable-usage.json`.
  - Paginação profunda não duplica full scan (dúvida levantada ao vivo e
    não respondida): sinais independentes, painéis distintos.
  - O "algoritmo de bucket" listado como próximo passo já existe em parte
    — `airtable-ratelimit.json` cobre o teto de 5 req/s por base. O que
    falta é o teto por conta emissora.
  - O fluxo `release/*` → staging, tratado na reunião de Git como
    proposta, já é prática no `livemode-roteiros-nextjs` (`c94dde5`,
    `b1d3d27`, `9461d9d`).
- **Correção contra a documentação oficial do Airtable**, a pedido de
  msilva: o segundo teto não é "somatório por conta" como dito na reunião,
  e sim **50 req/s para todo o tráfego de PATs de um mesmo usuário ou
  service account**. Escopo é a conta emissora, não o token.
- **Erro meu, corrigido por msilva antes de ir pro disco**: eu havia
  redigido o risco como "o proxy concentra todo o acesso num PAT único".
  Falso — `internal/config/config.go` mantém um `Token` por app em
  `PROXY_APPS`. A questão real é de qual conta esses PATs por app são
  emitidos, que o design doc não define.
- **Atribuição não confiável nas duas atas de 15/10**: a transcrição do
  Recap colapsa todas as falas numa pessoa só, e o Papo troca nomes entre
  "Próximas etapas" e "Detalhes" (existe um "Mateus" na ata do Papo que
  não é msilva). Ambas as páginas levam callout de aviso; só o
  confirmável pelo conteúdo foi atribuído.
- Decidido com msilva: o compromisso dele de validar permissões de chave
  com a liderança fica como prosa na ata, **sem** virar issue no Linear —
  contrariando a preferência de 2026-08-26, por escolha explícita dele.
- New: `decisions/2026-10-14 Migração obrigatória para o proxy do
  Airtable.md`, `meetings/2026-10-14 Luís - Yasmin - Matheus (demo do
  proxy).md`, `meetings/2026-10-14 Workflow de Git + Linear Status.md`,
  `meetings/2026-10-15 Recap da Semana.md`, `meetings/2026-10-15 Papo de
  Projetos (rodada de PDIs).md`.
- Updated: `concepts/Airtable Rate Limits.md` (dois tetos, correção de
  escopo, prosa migrada pra pt-BR), `projects/Airtable Proxy.md`,
  `systems/LiveScript.md`, `people/Luís Fernandez.md`, `people/Yasmin
  Macedo.md`, `projects/Farol.md`, `index.md`.
- Pendente, não feito: registrar o teto por conta emissora no
  `airtable-proxy-design.md` do repo do proxy, que hoje só documenta os
  5 req/s por base. É mudança no repo, não no wiki.

## [2026-10-16] synthesis | Opta — arquitetura real, Golzinho e 15 riscos

- Leitura completa dos três repos da Opta (`opta-api`, `opta-mcp`,
  `livemode-opta-docs`), incluindo histórico git, mais a doc interna em
  `livemode-opta-docs/src/content/docs/`. Disparado por uma pergunta de msilva
  sobre o que é a Opta e como o codebase está organizado.
- **Achado principal**: a Opta não são três projetos, e sim quatro peças. As
  rotas `/ourGoals`, `/ourMatches` e os WebSockets da [[Opta API]] não falam
  com a Opta — leem um banco Supabase que pertence ao [[Golzinho]], produto do
  Live Content que existe desde 2025-09, sete meses antes da API. O serviço só
  lê: não há `insert`, `update` nem job em lugar nenhum do repo.
- **Nenhum repositório escreve nessas tabelas.** Busca em `tech-livemode` e
  `livemode-org` (~60 repos), nos repos locais, na wiki, no Slack e no Linear.
  Os três consumidores achados (`goal-webhook`, `goal-clipper`, `live-content`)
  só leem ou reagem. Virou `syntheses/Quem escreve nas tabelas goals e
  matches.md`, com as três vias que ainda podem fechar a pergunta.
- **Correção de autoria, contra o relato de 09/10**: Luís atribuiu a construção
  da Opta API e do Opta MCP a [[Pedro Alves]]; todos os commits iniciais de
  `opta-api`, `opta-mcp` e `goal-webhook` são de `ppecanha`/`pedrompecanha`, e
  foi Peçanha quem anunciou a API no `#general` (2026-05-11) e o Golzinho
  (2025-10-03). msilva confirmou (2026-10-16) que [[Pessanha]] é Pedro Peçanha,
  que já saiu e **não está acessível** — o que fecha o caminho humano pra
  lacuna acima e agrava o risco 2. O papel de dono informal de Pedro Alves não
  foi contraditado, só a autoria; as duas páginas levam callout de correção, sem
  apagar o relato original.
- **15 riscos consolidados** em `projects/Opta.md`. Cinco não têm issue no
  Linear: MCP subindo sem auth se `MCP_AUTH_KEY` sumir (`server.ts:318`),
  produtor do Golzinho invisível e sem alerta, três clientes no Supabase direto
  fora da auditoria, duas regiões da API em revisões divergentes, e um
  `service-account.json` versionado na raiz do `goal-webhook` — **conteúdo não
  lido de propósito**, precisa ser checado por msilva.
- Erro meu, corrigido na mesma sessão: afirmei a msilva que os campos
  `confirmed`/`additional_comments` eram preenchidos por operador humano. Era
  inferência pelo formato, não evidência; o anúncio do Live Content mostra que a
  origem é a Opta, com delay de ≤30s. A página do Golzinho registra a versão
  correta.
- Não verificado: nada foi conferido em execução. Os números de revisão do Cloud
  Run e a divergência entre regiões vêm da doc interna, não do GCP — o token do
  `gcloud` de msilva estava expirado.
- New: `systems/Opta API.md`, `systems/Opta MCP.md`, `systems/Golzinho.md`,
  `syntheses/Quem escreve nas tabelas goals e matches.md`.
- Updated: `projects/Opta.md` (arquitetura reescrita, seção de riscos nova,
  callout de autoria), `people/Pessanha.md` (identidade, o que construiu,
  última atividade observada), `people/Pedro Alves.md` (callout de correção),
  `index.md`.

## [2026-10-19] synthesis | Produtor do Golzinho identificado — fluxo n8n

- msilva localizou o fluxo no n8n e exportou o JSON
  (`[GOLZINHO] Upload de Gols da Opta`, `active: true`, 18 nós). Fecha a pergunta
  aberta em 2026-10-16: a hipótese n8n estava certa.
- **Como funciona**: Schedule Trigger no campo `seconds` (default 30s do n8n, que
  bate com o "delay de no máximo 30 segundos" do anúncio de 2025-10-03); nó
  BigQuery com a mesma query de credencial dos dois serviços; `GET` em
  `api.performfeeds.com/soccerdata/match` com `live=yes`, `lineups=yes`,
  `_pgSz=100` e range de ontem a amanhã; upsert em `matches`/`goals` via REST do
  Supabase (`on_conflict=id`, `merge-duplicates`) mais Edge Functions
  `upsert-match` e `mark-disallowed-goals` — esta última deduz gol anulado por
  ausência no feed, origem do `confirmed: disallowed`.
- **Achado de segurança**: o export carrega uma chave `service_role` do Supabase em
  texto claro (duas ocorrências) e uma `anon`. Só os claims foram decodificados
  para identificar o papel; **nenhum valor foi registrado na wiki**. Vira o risco
  #1 da Opta. A rotação derruba o fluxo e a `opta-api` juntos — precisa de janela
  combinada. Correção estrutural: migrar pra credencial Header Auth no n8n, senão
  todo export futuro vaza de novo.
- **Achado de governança**: o fluxo chama a Opta **direto**, fora do proxy, então
  não entra no log `opta-proxy`. Um GET a cada 30s, 24/7, é da ordem de 86 mil
  chamadas/mês contra os 1556 em 31 dias do relatório de 2026-08-25 — que, logo,
  subestima o consumo do contrato por uma ordem de grandeza. Callout de correção
  na seção de uso de `projects/Opta.md` e em `systems/Opta API.md`.
- **Bug candidato, não verificado**: o `Upsert Match` testa
  `liveData.matchDetails.scores.total.home` mas grava `scores.ft.home` (idem away).
  Se `ft` não existir em partida em andamento, o placar de `/ourMatches` fica
  errado durante o jogo. Confirmável por uma execução salva de jogo ao vivo — o
  fluxo tem `saveDataSuccessExecution: "all"`.
- **Contra-indício anterior derrubado**: o episódio de 2025-11-10 ("o Golzinho
  seguiu no ar no fim de semana") tinha sido registrado como evidência contra a
  hipótese n8n. A leitura do `#golzinho-alertas` mostra dezenas de alertas reais no
  domingo 2025-11-09, inclusive um gol anulado — o produtor estava vivo —, mas a
  premissa de que o n8n ficou fora o fim de semana todo era hipótese do próprio
  Peçanha, nunca verificada. Correção registrada na synthesis antes de ela ser
  respondida.
- Updated: `systems/Golzinho.md` (fluxo real no lugar da caixa "não
  identificado", dois callouts), `syntheses/Quem escreve nas tabelas goals e
  matches.md` (`status: superseded`, resposta no topo), `projects/Opta.md` (tabela
  de riscos reordenada, 15 → 18 itens), `systems/Opta API.md`, `systems/Opta
  MCP.md` (correção: não é o maior consumidor do contrato), `index.md`.
- Pendente, não feito: rotação da `service_role` e migração pra credencial do n8n;
  confirmar o bug do placar; alerta de parada do produtor.

## [2026-10-19] query | Volume real do Golzinho pelos logs do Supabase

- msilva abriu o painel do Supabase e exportou 100 registros dos logs de API.
  Projeto identificado: **`live-content`**, org **LiveMode Tech**, plano Pro, ref
  `cegrhqontjltmfqfrkqr`, branch `main` como `PRODUCTION`. A wiki registrava só
  "Supabase".
- **Todo tráfego de escrita na janela é n8n** (64 `POST /rest/v1/goals`, 35
  `POST /rest/v1/matches` em 27s). Confirma pelo lado do banco o que o export do
  fluxo já dizia: o produtor é único.
- **O fluxo reescreve a janela inteira a cada tick**, sem detectar mudança — ~50
  escritas por tick, duas rajadas separadas por 24s, da ordem de 150 mil
  escritas/dia no Postgres de produção.
- **Cascata**: o Database Webhook `CLOUD_RUN_Webhook` existe **só** em `goals`
  (`INSERT`+`UPDATE`) e aponta pro `goal-webhook`. Como upsert com
  `merge-duplicates` conta como UPDATE, cada gol reescrito invoca o serviço —
  ordem de 3 milhões de invocações/mês, quase todas descartadas. `matches` não tem
  webhook.
- **Correção de um número meu**: eu havia estimado ~5M invocações/mês em chat,
  contando 64 gols por tick quando os 64 cobriam dois ticks. O valor correto é da
  ordem de 3M. A wiki já foi escrita com o número corrigido.
- **Achado de desenho**: o que impede flood no `#golzinho-alertas` é uma única
  condição no handler do `goal-webhook` (só publica se `scorer` ou `confirmed`
  mudaram) — não há proteção no banco nem na config do webhook.
- Em aberto: nenhuma leitura (`GET`) apareceu na janela de 27s — amostra curta
  demais pra concluir, mas vale medir o uso real de `/ourGoals` e `/ourMatches`
  numa janela maior.
- Updated: `systems/Golzinho.md` (seção § Volume medido, dois riscos novos),
  `projects/Opta.md` (riscos 13b e 13c), `index.md`.

## [2026-10-19] query | O gatilho do Golzinho dispara por linha, não por execução

- Pergunta de msilva: toda run do fluxo n8n aciona o Cloud Run? Sim, e pior que a
  leitura inicial sugeria — o Database Webhook é um trigger de linha, então cada
  gol regravado é uma invocação, não uma por ciclo.
- ~32 invocações por ciclo (tamanho da janela de gols), ~75 por minuto, ordem de 3
  milhões/mês — **acima do teto gratuito de 2 milhões de requisições** do Cloud Run.
  Cada uma ainda faz um `fetchMatch` no Supabase antes de ser descartada pelo `if`
  do handler.
- O que escala é a janela de 48h, não o relógio: o pico coincide com rodada cheia de
  fim de semana, que é quando a transmissão está sob carga real.
- **Duas correções registradas**, nenhuma tocando o Cloud Run: filtrar por
  `lastUpdated` da Opta no fluxo (mata a reescrita na origem), ou recriar o webhook
  como trigger com cláusula `WHEN` sobre `scorer`/`confirmed` (mais barata, e move
  pro banco a proteção contra flood que hoje vive no código do handler).
- Updated: `systems/Golzinho.md` (§ Volume medido reescrita), `projects/Opta.md`
  (risco 13b). Também refletido no relatório HTML entregue a msilva.

## [2026-10-19] lint | Vault inteiro + correção dos wikilinks quebrados por quebra de linha

Lint completo sobre as 212 páginas. Achado principal: a prosa quebra em 76
colunas e quebrava os wikilinks junto — o Obsidian não resolve `[[...]]` com
newline no meio, então 116 links em 50 páginas não funcionavam, não apareciam
no grafo e não contavam como inbound.

- Corrigidos os 116 links: cada um recolhido para uma linha só, com o trecho
  afetado re-wrapado em 76 colunas e a pontuação vizinha preservada.
- Casos dentro de citação (`> `) tinham o próprio marcador preso *dentro* do
  link — ex. `[[Which agent should be built > first]]`. O `> ` solto foi
  removido do alvo; é a única alteração de conteúdo da passada.
- Verificação: multiset de palavras idêntico antes/depois nos 50 arquivos,
  ignorando o marcador de citação. Nenhuma perda de texto.
- Efeito colateral: os "alvos inexistentes" caíram de 31 para 5, e
  `sources/Feedback Carol guia de um builder.md` deixou de ser órfã.
- `log.md` ficou de fora da correção de propósito — é append-only.

Restante do relatório de lint, não corrigido nesta passada: premissa vencida
em [[2026-08-14 No mandatory PR review while the proxy is pre-production]]
(o proxy está em produção desde 2026-09-14); pergunta sobre o plano Business
ainda marcada aberta em
[[2026-08-14 Migrate project management from Jira to Linear]] embora
resolvida em 2026-09-14; `PDI.md` vazio na raiz, fora do
layout; 7 arquivos de `raw/` sem cobertura, sendo o transcript
`Agente de portfólio - 2026_09_22` o único realmente não ingerido; e 90
páginas `status: active` paradas há 30+ dias, das quais ~37 são convenção
errada (nota de reunião e `sources/` deveriam nascer `stable`).

## [2026-10-19] refactor | log.md incluído na correção de wikilinks + remoção de PDI.md

- Mesma correção da entrada anterior aplicada ao `log.md`: 56 links
  recolhidos para uma linha só. A regra de append-only foi aberta
  explicitamente por msilva nesta passada — a alternativa era manter 56
  links mortos no registro mais linkado do vault. Nenhuma entrada teve
  texto alterado: multiset de palavras idêntico antes/depois.
- `PDI.md` removido da raiz. Arquivo vazio (0 bytes), nunca commitado, fora
  do layout permitido para a raiz. O PDI de verdade segue em
  [[PDI Matheus 2026]].

## [2026-10-19] lint | Premissas vencidas em duas decisões e limpeza de links soltos

Continuação do lint do mesmo dia, agora no conteúdo e não só na formatação.

- [[2026-08-14 No mandatory PR review while the proxy is pre-production]]
  movida para `status: stale`. As duas condições que a sustentavam caíram:
  o proxy saiu de pre-production em 2026-09-14, e o revisor nomeado na
  decisão está deixando a empresa, com a transição em curso desde
  2026-10-07. Nada foi decidido em substituição — a prática segue por
  inércia, e agora sem a revisão a jusante que era a contrapartida do
  acordo. Registrado em callout na própria página; a pergunta aberta foi
  reescrita para apontar pra ele.
- [[2026-08-14 Migrate project management from Jira to Linear]]: a pergunta
  "Is the Business plan being purchased before 2026-09-09?" estava marcada
  aberta mas já tinha resposta desde 2026-09-14, registrada em
  [[Linear Project Structure]]. Riscada e datada. O wind-down do
  `AIRTABLEGC`, que explicitamente esperava por ela, ficou desbloqueado e
  continua em aberto.
- Três wikilinks apontavam para slugs de memória do Claude Code, não para
  páginas — `linear-a1-a2-project` (2x) e `feedback-agentic-output-informative`.
  A prosa já dizia "memória, não página da wiki"; viraram código inline, que
  é o que sempre foram. Param de contar como link quebrado.

Dos cinco "alvos inexistentes" do relatório, sobraram três, todos corretos
como estão: `[[Page]]` é exemplo dentro do `CLAUDE.md`,
`[[Guia de um Builder]]` é marcador legítimo de página a criar, e
`![[fluxo agêntico diagrama 0.png]]` era falso positivo meu — o arquivo
existe em `sources/`, e o Obsidian resolve anexo por nome em qualquer pasta.

## [2026-10-19] decision | `status` passa a ser definido por pasta; 68 páginas normalizadas

Decidido por msilva no fecho do lint do dia. `meetings/`, `sources/` e
`decisions/` nascem `stable`; `active` fica reservado a páginas que ainda
deveriam ser editadas — `projects/`, `systems/`, `people/`, `concepts/` e
`syntheses/` vivas. Regra escrita no `CLAUDE.md`, em **Page conventions**.

O motivo é o próprio `lint`: o check de "não atualizada há 30+ dias"
reportava 90 páginas, das quais ~41 eram só categoria errada — nota de
reunião e resumo de fonte não envelhecem, são registro de um momento. Com
68 páginas normalizadas (25 em `meetings/`, 16 em `sources/`, 27 em
`decisions/`), o check caiu para **29**, e essas 29 são rot de verdade:
14 em `people/`, 6 em `syntheses/`, 3 em `concepts/`, 2 em cada um de
`projects/`, `systems/` e `reference/`.

Duas escolhas de msilva dentro da decisão:

- **Sem bump de `updated:`.** Mudar `status` para alinhar à convenção é
  bookkeeping, não edição; bater a data nas 68 apagaria exatamente o sinal
  de envelhecimento que a regra existe pra proteger. Verificado
  mecanicamente: no diff das três pastas, nenhuma linha fora de `status:`
  mudou. Isso abre uma exceção ao "bump on every edit" do schema, agora
  registrada na própria regra.
- **`decisions/` entra junto.** Uma decisão tomada não muda — mas pode
  **vencer**, e aí vai para `stale`, não `stable`. É o caso de
  [[2026-08-14 No mandatory PR review while the proxy is pre-production]],
  movida ainda hoje. Com `active` deixando de ser o padrão da pasta,
  `stale` vira sinal legível em vez de ruído.

A normalização foi mecânica e **não auditou premissa de decisão nenhuma**.
As 27 de `decisions/` foram para `stable` por serem `active`, não por
alguém ter conferido se ainda valem. Se outras estiverem vencidas como a do
PR review, só aparece quando a página for lida.

## [2026-10-20] ingest | Rasmic — The 4-Step Agentic Engineering Workflow
- Lido raw/The 4-Step Agentic Engineering Workflow I Use to Ship Real Apps Ras Mic.md (1865 linhas, transcript de vídeo do YouTube; host Peter, convidado Michael/Rasmic)
- Data de publicação não determinável — sem cabeçalho de data, sem data no nome do arquivo, `birth` = 2026-10-20 (dia do download). Registrado como indeterminado em vez de usar o mtime.
- Nova: sources/Rasmic - The 4-Step Agentic Engineering Workflow.md
- Atualizadas: concepts/Packaging as skills.md (7ª fonte de evidência + nova seção com o critério descritor-vs-workflow pra durabilidade de skill), concepts/Agent Harness Template.md (os 4 passos mapeados no eixo guias/sensores da Böckeler; primeira fonte do vault onde composição e ciclo de controle do harness são a mesma coisa), reference/Claude Code Working Habits.md (roteamento de modelo por tarefa, não só por etapa; hábito de testar modelo novo sem AGENTS.md antes de reinjetar skills)
- Atualizados: index.md
- Takeaway central: "software factory" dele não é o loop autônomo — é `AGENTS.md` + 4 skills nomeadas dizendo em que ponto do fluxo chamar qual, com os passos 3 e 4 (Prove, Ship) existindo pra encurtar o review manual, não eliminá-lo. Rigor proporcional a quem usa o software; security audit obrigatório onde há gente e dinheiro.
- Decidido não criar concept novo pra "evidência antes do merge" — já é o eixo *sensores* de [[Harness engineering for coding agent users]]; virou citação na source, não página.
- Ressalva registrada na própria página: nomes de modelo ("Astra", "Fable", "Luna", "Soul") corrompidos pela transcrição automática; claims específicos de modelo marcados como unverified.

## [2026-10-21] ingest | 2026-10-20 Matheus - Luís (arquitetura dos agentes, ADR e tokens)
- Transcrições não estavam em `raw/` — localizadas no Drive via Calendar (evento 18:00-19:00 de 2026-10-20) e baixadas a pedido de msilva: `raw/2026-10-20 Luis - Matheus (18h19 walkthrough do repo dos agentes) - Transcript.md` e `raw/2026-10-20 Luis - Matheus (18h42 arquitetura, ADR e tokens) - Anotações do Gemini.md`. Duas gravações do mesmo evento de calendário, uma página só.
- **Diarização colapsada nos dois arquivos**: 100% das falas atribuídas a msilva, inclusive as inequivocamente de Luís. O resumo automático do Gemini herdou o erro e atribui a msilva a crítica feita ao trabalho dele — marcado na página como fonte não confiável para atribuição. Tudo reatribuído por inferência de contexto e marcado `(unverified)`.
- Nova: meetings/2026-10-20 Matheus - Luís (arquitetura dos agentes, ADR e tokens).md
- Atualizadas: syntheses/Como deve funcionar o molde de agente.md (loop vs. workflow resolvido como não-eixo do molde; teste de portabilidade vira critério de aceitação, e a primeira aplicação falha), projects/Agent Flow.md (revisão de arquitetura, estado do MCP registrado pela primeira vez, dívidas apontadas), concepts/Agent Harness Template.md (seção nova: a arquitetura é peça do harness, não contexto do arquiteto — três fontes convergindo, Luís + Rasmic `code-structure` + guias da Böckeler), reference/Claude Code Working Habits.md (ADR sagrada, papel do arquiteto, modelo pela tarefa e não pelo limite da conta, Ultra Code só com plano lido, CLI travada), people/Luís Fernandez.md (o método que ele prescreve, em seis passos, e a proposta de projeto conjunto)
- Atualizados: index.md
- Decidido com msilva: registrar o diagnóstico técnico por inteiro, manter as frases mais ásperas da devolutiva só na página de `meetings/`, sem fan-out. E **não** criar concept novo para "arquitetura disponibilizada ao agente" — virou seção do [[Agent Harness Template]], onde o slot Skills já estava descrito como neutro.
- Pendência deixada explícita na página, não resolvida: dois compromissos de msilva (renovação/plano da conta com Gabrielle e Carolina; avisar o time sobre a CLI) não foram abertos no Linear — nenhum time/projeto confirmado, e ambos parecem tarefa externa, não issue de projeto.

## [2026-10-21] query | Qual a opinião do Luís sobre como está o projeto dos agentes?

- Wiki primeiro (`people/Luís Fernandez`, `projects/Agent Flow`, meetings de
  ago–out, syntheses do molde), depois o que ela não tinha: Slack (busca por
  autor, set–out/2026), `raw/Agente de portfólio - 2026_09_22 15_00 GMT-03_00 -
  Anotações do Gemini.md` (único raw de reunião não ingerido — lido para a
  resposta, **não** ingerido: segue sem página em `meetings/`) e `PRO-1005`.
- Verificação adversarial das 20 atribuições de
  [[2026-10-20 Matheus - Luís (arquitetura dos agentes, ADR e tokens)]] contra
  os dois raws: 18 confirmadas como Luís; ajustes anotados inline na página
  (citação sintetizada de dois trechos; "brain" é palavra de msilva;
  "bagunçado" provavelmente msilva; uma frase não verbatim).
- Achados que a wiki não tinha: 2026-09-16 (Slack: mensagens dos agentes
  "flodando" os canais, "não tô achando útil ainda"), 2026-09-23
  (`#privado-pulso`: agente deve fazer update e ação em momentos distintos;
  validar formatos como wireframes), 2026-09-25 (`#projetos`: fluxo agêntico
  como caminho para agentes de outras áreas), 2026-10-01 (DM: o exercício dos
  dois reports, "foi sua leitura ou de algum agente?"), 2026-10-02 ("fórmula
  mais simples?"), e a **revisão de arquitetura de 2026-10-08** — sem
  transcript, registrada só em `PRO-1005` ("estrutura atual difícil de
  manter"); o "uma bagunça" lembrado em sessão anterior não aparece em fonte
  escrita.
- Leituras que evitam confusão: a "bagunça generalizada" de 2026-10-14 é
  sobre os ~200 desenvolvedores-cidadãos da empresa, não sobre o repo dos
  agentes; o canal `#_alertas_projetos_` que Luís questionou em 20/10 recebe
  status de Cloudflare/GitHub, não saída dos agentes.
- New: `syntheses/O que Luís acha do projeto dos agentes.md`.
- Updated: `people/Luís Fernandez.md`, `projects/Agent Flow.md`,
  `meetings/2026-10-20 Matheus - Luís (arquitetura dos agentes, ADR e tokens).md`
  (callout de correções), `index.md`.
- Pendências sugeridas, não executadas: ingest do raw de 2026-09-22; página
  para a revisão de 2026-10-08 (fontes: `PRO-1005` + DM), se msilva quiser
  registrar.

## [2026-10-21] synthesis | O que falta para os agentes passarem no teste de portabilidade

- Pedido de msilva: pensar o Agent Flow de forma arquitetural "como o Luís
  indicou", com o exemplo da lista `Criterion` em
  `portfolio_analyst/domain/contracts.py`.
- Varredura read-only do repo `livemode-fluxo-agentico` (commit `fb44842`) em 8
  fatias paralelas, 212 achados brutos. A verificação adversarial automática
  morreu por falta de crédito no meio da sessão; os achados que sustentam as
  conclusões foram conferidos direto no código: core importa agentes (12
  imports em `app.py` e `models.py`), único import agente→agente
  (`alert_cron_failure`), adapter do Linear é cópia (`model_dump`), `Criterion`
  em 6 lugares contra a decisão escrita em `prompts-langfuse.md` (l. 269 e
  284), prompt em Python no prioritizer, prioritizer confirma sem a trava do
  intake, kill switch literal no cron do A14, repo sem `CLAUDE.md`/`AGENTS.md`.
- Achados avulsos conferidos: `_ACTIVE_ISSUE_FILTER` não exclui `duplicate`
  (bug pequeno), e-mail de colega num comentário (não reproduzido na wiki),
  texto "report de segunda" com cadência de quinta, código morto, eval
  escrevendo no banco do app. `stage_inconsistent` do A14 conferido como morto
  (as outras ocorrências da string são chave de dict no A10).
- New: `syntheses/O que falta para os agentes passarem no teste de
  portabilidade.md`.
- Updated: `syntheses/Como deve funcionar o molde de agente.md` (primeira
  aplicação do teste ao código; ponteiros nas duas questões em aberto que o
  estudo toca, sem marcá-las como resolvidas), `projects/Agent Flow.md`,
  `index.md`.
- Não mexi no repo nem no Linear: proposta não decidida, e a regra de
  conservadorismo com issues vale aqui. Próximo passo sugerido é ADR com o
  Luís antes de 2026-10-31.

## [2026-10-21] lint | links do PDI e página do Guia de um Builder

- Lint completo reportado em chat, nada mais corrigido além do que segue.
  Pendente de decisão de msilva: 15 contradições (concentradas em
  `projects/Agent Flow.md` e `projects/Airtable Proxy.md`), 2 HTML fora do
  layout (`liveauth-vs-sentinela.html` na raiz, `Pre-leitura … 2026-09-16.html`
  em `meetings/`), raws sem ingest (`cenarios-a14-2.2`, `O que quero que cada
  agente faça`, `relatório de riscos e melhorias sobre o proxy`, reunião de
  2026-09-22, 2 clippings), 3 meetings sem citação do raw, 27 páginas `active`
  com mais de 30 dias, `syntheses/What should the Agent Flow research phase
  study.md` candidata a `superseded`.
- `[[PDI]]` (sobra da remoção de `PDI.md` em `8913ea4`) redirecionado para
  `[[PDI Matheus 2026|PDI]]` em `index.md` e na reunião de 2026-10-13.
- New: `projects/Guia de um Builder.md` — só fatos já presentes na wiki;
  registra como open question a contradição "público vs. trava de domínio"
  do inventário do LiveAuth.
- Updated: `systems/Sentinela.md` (removida a open question da página
  ausente), `meetings/2026-10-13 Matheus - Gabrielle (PDI).md`, `index.md`.

## [2026-10-21] lint | contradições internas do Agent Flow e do Airtable Proxy

- Correções inline, sem apagar o texto antigo: trecho vencido riscado ou
  marcado "Superado/Obsoleto/Respondido <data>", com link para o que o
  substituiu.
- `projects/Agent Flow.md`: callout "Status: design only" marcado superado
  (fase de build desde 2026-09-01); recomendação A1 + A2 dos entregáveis
  marcada superada pela decisão de A10 (2026-08-24); open questions de A5
  (despriorizado), A12 (Carol respondeu "não") e "qual agente primeiro"
  (A10) marcadas como resolvidas.
- `projects/Airtable Proxy.md`: "ainda não está em produção" (2026-10-14)
  corrigido — deploy no ar desde 2026-09-14, falta `min=1` e primeiro
  consumidor; "qual app aponta" resolvido (LiveScript, 2026-10-07); escopo do
  429 respondido (5 req/s por base, 50 req/s por conta emissora); nota
  "unverified, ask Luís" do Data Hub riscada (confirmado 2026-10-08); todo o
  plano de VPN privada (current state de 2026-08-21, itens 4 e 6 das
  decisões, seção de infra privada, inputs em aberto, dois to-dos) marcado
  superado pelo Cloud Run público de 2026-09-04; backend OTLP de produção
  atualizado para Grafana Cloud; `PRO-96` em Backlog anotado como `Done`.
- `index.md`: linha do Agent Flow dizia "design only".
- Não tocado (lado vencido está em outras páginas, fica para outra passada):
  `concepts/Linear Project Structure.md` (Data Hub, app do proxy, plano
  Business, estágio de ciclo de vida), `systems/LiveScript.md` (fonte dos
  sinais de uso, integração não commitada vs. `83d1a7f`),
  `people/Carolina Bezerra.md`, página de research, decisão A10+A14 (gate da
  PoC sem desfecho), molde de agente (2 vs. 4 agentes). Prosa antiga em
  inglês das duas páginas não foi retraduzida — tradução da página inteira
  fica para quando houver edição maior.

## [2026-10-22] query | achados do discovery do LiveAuth, e a correção do "nenhum consumidor real"

- Pergunta de msilva: quais os achados do discovery do LiveAuth. Respondido
  pelas três conversas de discovery (hub fiscal 2026-09-30, atendimento
  2026-10-02, jurídico 2026-10-08) mais o inventário de 2026-09-24.
- **msilva corrigiu a resposta na hora**: a wiki afirmava "nenhum consumidor
  real do LiveAuth", e o Fluxo Agêntico já é um. Conferido no código de
  `livemode-fluxo-agentico` antes de escrever: login migrado pro
  `/api/authorize` do LiveAuth em 2026-09-24 (`f4b69ae`, PRO-717) e servidor
  MCP virando resource server do LiveAuth em 2026-09-28 (`f8d6fdd`, PRO-762,
  JWT ES256 + JWKS). Do lado do LiveAuth, PRO-755 (`e7cb622`) + skill
  `liveauth-protect-mcp` (`06fe3d8`) + correção de assinatura (`c752aac`).
- Causa do erro: o inventário de 2026-09-24 classificou o Fluxo Agêntico como
  "auth própria em `auth_gate.py`" (verdade até aquele dia; a migração entrou
  no mesmo dia), e a passada de 2026-10-07 leu só o Linear — onde o trabalho
  está sob o projeto do Fluxo Agêntico, não sob a iniciativa LiveAuth.
  Reforça a regra de domínio: repo e código acima de doc de design.
- Updated: `projects/LiveAuth.md` (nova seção "Consumidores reais, 2026-10-22",
  duas afirmações antigas corrigidas inline, sem apagar o texto anterior),
  `syntheses/Trava de domínio e autenticação — inventário para o LiveAuth.md`
  (implicação corrigida, open question "algum dos 21 vira consumidor"
  respondida), `syntheses/LiveAuth — Identidade e Autorização por Grupo entre
  Apps Livemode.md` ("primeiro consumidor" vira "previsto"; open issue da
  migração do Fluxo Agêntico marcada resolvida), `index.md` (duas linhas).
- Não tocado, fica para outra passada: `projects/Agent Flow.md` não registra
  em lugar nenhum que o Fluxo Agêntico usa o LiveAuth (login e MCP) — a
  página é grande e a edição certa é na seção de MCP.

## [2026-10-22] refactor | auth do Fluxo Agêntico registrada na página do projeto

- Fecha a pendência deixada na entrada anterior: `projects/Agent Flow.md` não
  registrava em lugar nenhum que o projeto usa o [[LiveAuth]].
- Updated: `projects/Agent Flow.md` (parágrafo novo na seção da revisão de
  arquitetura, ao lado do "Estado do MCP" — login via `/api/authorize` desde
  2026-09-24, MCP como resource server com JWT ES256 + JWKS desde
  2026-09-28), `index.md` (linha do Agent Flow).
- Sem fato novo: mesma evidência de código da entrada anterior, só levada pra
  página do consumidor.

## [2026-10-22] synthesis | mapeamento dos fluxos do n8n

- Pedido de msilva depois da correção do LiveAuth: o inventário de auth só
  tinha varrido repos do GitHub, e automação de n8n não deixa repo. Conector
  MCP do n8n autenticado nesta sessão.
- New: `syntheses/Mapeamento dos fluxos do n8n.md`.
- Totais exatos (campo `count` do n8n): 1.256 workflows, 1.036 na raiz, 38.694
  execuções em ~1,5 dia, 200+ credenciais em 53 contas distintas, 54 tags
  cobrindo ~150 usos.
- Amostra de 781 workflows (62%): 433 ativos, 98 ativos sem edição há 6+
  meses, 76 com nome de teste/cópia (20 ativos), 306 ativos sem descrição,
  198 expostos como ferramenta de MCP.
- Achado central: `teamProjectsEnabled: false` — todo workflow e credencial
  mora em projeto pessoal; 30 chaves de Airtable distintas, várias nomeadas
  por pessoa. É o problema do [[Inventário de Processos e Ferramentas]] e da
  distribuição de chaves do [[Airtable Proxy]], com número.
- Limite declarado na página: `search_workflows` do MCP não tem paginação
  (limit 200, sem cursor), então 38% dos fluxos não foram enumerados —
  fechar exige API key da instância (`/api/v1/workflows?cursor=`).
- Updated: `index.md`.

## [2026-10-22] synthesis | auditoria dos webhooks do n8n

- Continuação do mapeamento, pedida por msilva: dos 41 fluxos que citam
  webhook, 26 estão ativos; classifiquei os 26 por tipo de trava, lendo o
  `triggerInfo` de todos e o JSON completo dos decisivos.
- Grupos: 4 fluxos com trava no nó do n8n (header/Basic Auth); 6+ com
  checagem dentro do fluxo contra segredo literal escrito no JSON; 1
  capability URL (UUID como token, documentado pelo autor); 1 com sessão
  própria + login Google; 2 **sem trava nenhuma, confirmado no código**; 3
  abertos de propósito com dado de baixo risco; 4 integrações de terceiro sem
  verificação de assinatura aparente; 4 ativos que o MCP recusa ler
  (`availableInMCP: false`).
- Achado mais grave: o site de controle de **cartões corporativos** é servido
  por webhook GET sem nenhuma verificação, path legível, 4 nós. Segundo: o
  registro do checklist de manutenção aceita POST anônimo com CORS `*` e faz
  o bot postar no WhatsApp e no Slack da empresa.
- Achado pro LiveAuth: a página de Ranking do CRM reimplementou **login
  Google com cookie de sessão à mão** dentro de um fluxo de n8n — mais um
  caso de auth reimplementada, o primeiro fora do GitHub.
- Segredos literais encontrados dentro do JSON de fluxos. **Valores não
  foram escritos na wiki** (regra de credencial), só o padrão.
- Updated: `syntheses/Mapeamento dos fluxos do n8n.md` (seção nova + open
  question respondida).

## [2026-10-22] lint | contradições do LiveAuth, fan-out do n8n e higiene de frontmatter

- Lint completo reportado em chat. Corpo lido só nas páginas mexidas desde
  o lint de 2026-10-21 (LiveAuth, as duas syntheses de auth, diff do Agent
  Flow); o resto ficou coberto por aquele.
- **PRO-717, conferido no Linear**: é a skill de auditoria de auth, projeto
  LiveAuth - POC — não trabalho do Fluxo Agêntico. O commit `f4b69ae`
  (migração do login) cita esse número. Corrigido inline o "Por que a wiki
  errou" em `projects/LiveAuth.md`; a entrada `query` desta mesma data
  repete o erro e fica como está (append-only).
- **Desenho vs. código do LiveAuth**, conferido no checkout local do
  `livemode-liveauth` (`c752aac`): login por OAuth do Google direto (não
  Firebase Auth), domínio checado no callback (não Blocking Function),
  tíquete de uso único trocado em `POST /api/authorize/verify` (não token
  verificado só por assinatura), chave ES256 própria pro MCP (não custódia
  do Firebase). Seção nova "Desenho vs. código" na synthesis do design.
- PRO-728 conferido: cancelado às 12h22 de 2026-09-24, antes do commit do
  Fluxo Agêntico (16h14). "Nenhum app conectado ainda" estava certo.
- Inventário de trava de domínio: trecho que punha o Fluxo Agêntico com
  `auth_gate.py` próprio, no presente, marcado como válido só até
  2026-09-24.
- Fan-out do [[Mapeamento dos fluxos do n8n]], que só o index e o log
  linkavam: `projects/LiveAuth.md`, inventário de trava de domínio,
  `projects/Airtable Proxy.md` (callout dos fluxos cidadãos),
  `projects/Inventário de Processos e Ferramentas.md`. No próprio
  mapeamento, "22º caso" virou 21º: o Fluxo Agêntico deixou de contar como
  reimplementação ao migrar pro LiveAuth.
- `2026-08-18 Product feedback in Linear, code review in Git` movida de
  `decisions/` para `syntheses/`, `status: deferred`, por delegação de
  msilva: nunca foi decisão (*"não tem martelo batido"*). Prosa em inglês
  mantida — mover não é edição maior.
- Mecânico: 2 wikilinks quebrados por quebra de linha
  (`projects/Onboarding.md` e o inventário de trava de domínio — este desde
  2026-09-24, escapou da correção de 2026-10-19); `aliases: []` em 18
  páginas e 4 meeting-preps `draft` → `stable`, sem bump de `updated:`
  (mesma regra de 2026-10-19); as 3 `superseded` ficaram; raw citado em 3
  meetings (dois de 2026-09-15, um de 2026-10-02); `updated:` da synthesis
  do design do LiveAuth, que não tinha sido batido na edição de hoje.
- Pendente, sem mudança desde 2026-10-21: contradições em
  `Linear Project Structure`, `LiveScript`, `Carolina Bezerra`, página de
  research, decisão A10+A14 e molde de agente; 2 HTML fora do layout; raws
  não ingeridos (`cenarios-a14-2.2`, `O que quero que cada agente faça`,
  `relatório de riscos e melhorias sobre o proxy`, 2 clippings); 28 páginas
  `active` paradas há 30+ dias. Novo: `raw/Novo(a) Documento de Texto.txt`
  com 0 bytes — remover é decisão de msilva.
- Updated: `index.md` (linha da synthesis do design do LiveAuth; linha da
  página movida, agora em Syntheses).

## [2026-10-22] synthesis | segunda rodada do mapeamento do n8n, instância inteira via API
- Pedido por msilva: nova varredura do n8n. Somente leitura.
- Tentativa via MCP: enumerou 1.213 de 1.256, mas 835 têm `availableInMCP=false` (o MCP não lê o conteúdo). Os agentes em paralelo geraram "Too many requests" e o conector do claude.ai com o n8n caiu ("Server not found" do lado do claude.ai; a instância segue no ar). Corrige a rodada 1, que tratava só 4 fluxos como fechados ao MCP.
- Tentativa via API REST, com API key de curta duração criada por msilva: 1.658 workflows (1.256 + 402 arquivados), 940 credenciais (só metadados), última execução dos ativos. Script local sobre todos; agentes leram 289 ativos de risco sobre digests com segredos e caminhos de webhook redigidos; achados médios ou piores passaram por verificadores céticos. Cópia bruta e key apagadas do disco local ao fim.
- Resultado: 158 achados confirmados (2 críticos, 29 altos, 127 médios). Credenciais: 940, não 200+; Airtable: 130, não ~30.
- Updated: `syntheses/Mapeamento dos fluxos do n8n.md` (seção "Segunda rodada", nota de correção no método, open questions), `index.md` (linha da página).
- Pendente de msilva: revogar a API key usada nesta rodada.

## [2026-10-22] lint | pendências resolvidas: contradições, páginas paradas, Camila

- Pedido de msilva: resolver as pendências do lint. Análise das
  contradições e triagem das páginas paradas delegadas a 5 subagentes só
  de leitura; cada achado conferido antes de aplicar, os de código
  reconferidos nos repos (`livemode-fluxo-agentico`,
  `livemode-roteiros-nextjs`).
- **Contradições das 6 páginas da lista de 2026-10-21**, corrigidas inline:
  - `Linear Project Structure`: Data Hub confirmado (é o [[Live Hub]]), app
    do proxy decidido (LiveScript), plano do Linear resolvido em
    2026-09-14, estágio de ciclo de vida esclarecido.
  - `LiveScript`: são duas integrações com o proxy — com fallback, sem
    commit em `main`; só-proxy, commitada em `83d1a7f` na
    `feature/airtable-proxy`. Sinais de uso já extraídos no próprio proxy;
    "dummy PAT" e `X-Api-Key` superados.
  - `Carolina Bezerra`: escalonamento depois da saída do Luís, central de
    skills, e a pausa do A14 era compromisso do msilva (PRO-860), não dela.
  - `What should the Agent Flow research phase study` → `superseded`,
    arquivada com banner que lista as 7 perguntas que ficaram sem dono;
    corrigidos os links que a tratavam como viva (Agent Flow, decisão do
    A10, meeting prep, index).
  - `2026-08-24 Build A10 and A14 together, PoC first` → `stale`: o gate
    da PoC nunca foi avaliado; cadência, unidade do A10 e commits
    atualizados.
  - `Como deve funcionar o molde de agente`: 4 agentes reais, não 2; SOUL
    e skills no Langfuse; ADRs 0011–0013.
  - Achados de fora da lista: `2026-09-01 Modelar SOUL em tabelas` →
    `stale` (ADR 0003, `b846701`); nota na decisão de critérios por skill;
    `AgentKey` aberto (`ad8df96`) na synthesis de portabilidade.
- **Camila**: a Camila do time é outra pessoa — Camila Ribeiro de Schueler
  Machado Xavier, pelo convite da reunião de 2026-10-15 no raw. Nova
  página `people/Camila Schueler.md`; links corrigidos em 4 notas de
  reunião e em `Maria Fernanda Lemos`; aviso em `Camila Sande`, que perdeu
  o alias "Camila".
- **Páginas `active` paradas: de 28 para 9.**
  - Atualizadas com fatos mais novos: `Proxy Environments` (callout com o
    estado de 2026-09-17 em diante), `Orca (CDE)`, `Orca Next Version`,
    `AI status reporting on Linear`, `Agents read primary sources`,
    `Vocabulário do Fluxo Agêntico`, `A10 avalia saúde`,
    `Bossabox Engagement`, `Marina`, `Arthur Tavares`,
    `João Victor Andrade`.
  - `deferred`, sem bump de `updated:`: as 3 syntheses de contabilidade,
    `Taxa de hallucination de issue_id no A10` e
    `What Bossabox's Assessment suggests for Agent Flow`.
    `Zed Cheatsheet` → `stable`.
  - Sobram 9 páginas de pessoas sem fato novo desde agosto; `people/` é
    `active` por convenção, então seguem aparecendo no relatório.
- Layout: `liveauth-vs-sentinela.html` movido para `systems/` e linkado do
  Sentinela; pré-leitura de 2026-09-16 linkada de `A10 avalia saúde`.
  Links novos para `Bruno`, `Osmar` e para a decisão do PRO-392.
- Pendente, depende de msilva: os 5 ingests (em discussão no chat); apagar
  `raw/Novo(a) Documento de Texto.txt`; se a rotação das 5 credenciais
  citada em `Proxy Environments` aconteceu; status do
  `Bossabox Engagement`; alias `JV` em duas páginas de pessoa diferentes.

## [2026-10-22] ingest | 5 raws pendentes + respostas do msilva ao lint

- Respostas de msilva às pendências do lint anterior:
  - **O LiveScript ainda não está conectado ao proxy.** Corrigidos dois
    textos que eu mesmo tinha escrito hoje dizendo que ele "é o primeiro
    consumidor desde 2026-10-07" (`Proxy Environments`,
    `Linear Project Structure`). O certo é: escolhido em 2026-10-07, ainda
    não conectado. O erro veio do resumo que passei aos subagentes.
  - Rotação das 5 credenciais de `Proxy Environments`: feita (msilva, sem
    data). Callout e index atualizados.
  - Bossabox: a conversa morreu. `Bossabox Engagement` → `stable` com
    banner de encerrado; as páginas dos 5 representantes → `stable`, sem
    bump; pergunta do tier gratuito no molde marcada como moot.
  - Alias `JV` fica só em `JV Abreu`; saiu de `João Victor Andrade`.
  - `raw/Novo(a) Documento de Texto.txt` (0 bytes) apagado a pedido de
    msilva.
- Ingest (takeaways discutidos no chat antes de escrever):
  - New: `sources/O que quero que cada agente faça.md` — os 4 agentes
    (Portfólio, PM, Taquinho, Priorização), mapeados para o repo. Taquinho
    é a persona do Intake (PRO-546), conferido no código.
  - New: `sources/Anotações sobre os cenários do A14 (2.2).md` — as
    perguntas do msilva foram respondidas no próprio doc de cenários em
    2026-10-07 (`3e6909c`); a página registra pergunta e resposta, lidas do
    repo.
  - New: `sources/Relatório de riscos e melhorias sobre o proxy.md` — as
    duas perguntas já tinham resposta em `Airtable Rate Limits`.
  - New: `sources/Arpit Nath - Orchestrating AI Agent Systems with DAGs.md`
    e `sources/CrewAI - landing page.md` — recortes de 2026-09-11.
  - Fan-out: `projects/Agent Flow.md`, molde de agente, synthesis de
    portabilidade, `concepts/Airtable Rate Limits.md`, fonte do Packer,
    `CrewAI vs LangGraph`, `index.md`.
- Páginas `active` paradas: 5, todas de pessoas internas sem fato novo.

## [2026-10-23] query | Como LiveAuth pode autenticar sistemas e automações
- Consultados o projeto LiveAuth, seu desenho e a reunião com Daniel de 2026-10-07; sem nova verificação do código ou do Linear. Nenhum callout pendente encontrado.
- Nova síntese em rascunho: identidade por serviço/automação, permissões, tokens curtos, enforcement no destino e limites de revogação. Auth app-to-app continua fora do escopo implementado documentado; proposta não é decisão.
- Distintos acesso interno, credenciais de fornecedores e governança de custo; Client Credentials conferido na RFC 6749 e federação na documentação GCP.
- New: syntheses/Como LiveAuth pode autenticar sistemas e automações.md. Updated: projects/LiveAuth.md, index.md.

## [2026-10-23] query | LiveStry × PRO-903
- Pergunta de msilva: o que temos levantado do LiveStry e quanto disso cruza com a `PRO-903` (servidor MCP de skills).
- Lidos: `syntheses/Desenho de um Skills Registry corporativo.md`, `meetings/2026-10-15 Recap da Semana.md`, `systems/Vitrine de IA.md`; no Linear, `PRO-903` e as 15 issues do projeto "Skills do time", mais os comentários de `PRO-902`/`PRO-899`; no Slack, o DM da Maria Fernanda de 2026-10-22 sobre o MCP do A10/A14.
- Achado: os três pitches do segundo esboço (2026-10-02) viraram o projeto inteiro, com três donos. A `PRO-903` cobre registry+MCP e propagação de versão; "acesso por pessoa" é critério de aceite sem desenho na wiki; o problema de trigger/hook não aparece na issue.
- Open question do mapeamento fechada pela `PRO-899`; gate de qualidade ganhou resposta parcial na `PRO-902` (`testar-skill`, conteúdo não lido). Registrada possível contradição: no Recap de 2026-10-15, msilva propôs distribuir "como plugins", caminho descartado em 2026-10-02.
- Updated: `syntheses/Desenho de um Skills Registry corporativo.md` (nova seção de intersecção, open questions revisadas), `index.md`.

## [2026-10-23] query | O que sabemos sobre a Opta
- Pergunta de msilva: panorama do que a wiki sabe sobre a Opta. `notes` rodou antes: nenhum callout `[!msilva]` pendente.
- Lidos: `projects/Opta.md`, `systems/Opta API.md`, `systems/Opta MCP.md`, `systems/Golzinho.md`, `meetings/2026-10-09 Opta - O que é isso.md`, `syntheses/Quem escreve nas tabelas goals e matches.md`.
- Respondido em chat. Nada novo filado: `projects/Opta.md` já é a consolidação (quatro peças, contrato, uso, 18 riscos, backlog). Lacunas que seguem abertas: responsável interno pelo contrato, cláusula sobre cache, item 13 (placar ao vivo) não verificado, qual região do Cloud Run atende o domínio.

## [2026-10-26] synthesis | reconfirmação manual do n8n + PRO-1198
- Pedido por msilva antes de comunicar os stakeholders: confirmar os achados. Lidos 9 dos 31 críticos/altos pelo MCP do n8n (`get_workflow_details`), só leitura. Nenhum refutado. 22 fechados ao MCP (`availableInMCP=false`).
- Achado novo: o conector MCP devolve segredos literais em claro (cookies de admin, PAT do Airtable, JWT do Monday). Nenhum valor copiado para o wiki.
- Criada PRO-1198 (tarefa interna, Backlog, sem projeto, S, prazo 2026-10-28): apresentar os riscos aos stakeholders; critério de aceite inclui reproduzir críticos e altos na UI antes.
- Updated: syntheses/Mapeamento dos fluxos do n8n.md (seção "Reconfirmação manual"), index.md.

## [2026-10-26] synthesis | webhooks do n8n expostos à internet + credencial da Opta
- Pedido por msilva depois de testar pelo 5G.
- DNS: o interno aponta a instância para IP privado; o público, para a Cloudflare. Caminho de webhook inexistente chamado pelo 5G devolveu 404: os webhooks respondem pela internet. Contraria a premissa da TI de que o n8n só responde na rede.
- Releitura do `[OPTA] CALL OPTA API` pelo MCP (somente leitura): o destino vem da chamada e a credencial da Opta é anexada; a credencial pode sair para servidor externo. Não testado ao vivo.
- Updated: syntheses/Mapeamento dos fluxos do n8n.md (seção nova, open question), projects/Opta.md (risco 1b), index.md.

## [2026-10-26] synthesis | Arquitetura da credencial da Opta e a quebra de 2026-10-22
- Pedido por msilva: registrar o que foi mapeado da arquitetura da Opta durante a investigação de "trocaram a credencial e automações do n8n quebraram". Fontes: leitura dos repos `opta-api`/`opta-mcp`/`livemode-opta-docs`, Cloud Run, auditoria IAM e BigQuery, log `opta-proxy`, n8n via MCP. Só leitura, com `tech@livemode.com` por `--account`; conta pessoal sem acesso (PRO-1213).
- Achado central: a "chave" em `opta_chaves_api` é um bearer token de 4h, gerado pelo fluxo n8n `[OPTA] Atualizador do Token Opta`, que carrega o segredo do contrato em texto claro. Ponto único de falha para API, MCP e Golzinho. Nenhum valor copiado para o wiki; da tabela só `insert_ts` foi lida.
- Quebra: credencial `tech@` do n8n parou em 22/10 ~23:53 UTC; token ~23h sem renovar; MCP com 9 `401` em 23/10; Golzinho parado até 26/10 16:17; Opta API não afetada. Migração para a SA `n8n-bigquery` (criada 23/10). Causa da parada da `tech@` não confirmada.
- Correções: risco 7 (o que está no BigQuery é token, não a credencial do contrato), 8 e 10; o histórico de execução do n8n dura menos de ~1 dia (Golzinho dizia que servia para auditar).
- New: systems/Atualizador do Token Opta.md, syntheses/Por que as automações da Opta pararam em 2026-10-22.md.
- Updated: projects/Opta.md, systems/Opta API.md, systems/Opta MCP.md, systems/Golzinho.md, index.md.

## [2026-10-27] synthesis | Fechamento de combinados de outubro (prep da 1:1)
- Skill `combinados-do-mes`, modo `preparar`. Combinados lidos da DM com a Gabi (08/10, ajuste de 09/10); Linear de 01 a 26/10; PDI de `reference/PDI Matheus 2026.md`.
- Correções do msilva no caminho: o combinado 2 é a v1 inteira da doc da Gabi (9 responsabilidades, PRO-881), não só a 2.7; a 2.7 não levou 11 dias, foram ~5 de trabalho com tempo dividido; o proxy parou por dependência do Luís; não houve conversa sobre o LiveAuth, só a entrega escrita (22/10).
- Padrão validado: demanda paralela entra sem renegociar o combinado (cruza F1.2). Degrau escolhido: renegociar no dia.
- New: meetings/2026-10-27 Fechamento de combinados - outubro (prep).md. Updated: index.md.

## [2026-10-27] synthesis | LiveStry — PRD da PRO-903 montado em chat e publicado no Linear
- Lido no Linear: PRO-903, projeto P-PRO-45 e todas as issues irmãs
  (PRO-899, 900, 901, 902, 904, 1092, 1200–1204). Contexto mudou desde
  2026-10-07: repositório oficial + marketplace (PRO-1200) e rotina de
  sync nos projetos (PRO-1202) já entregues; mapeamento (PRO-899) e teste
  antes de publicar (PRO-902) já fechados. LiveStry v1 = canal de entrega
  do repositório oficial, não o registry.
- PRD montado seção a seção com msilva (10 seções + 3 anexos) e publicado
  como Document anexado à PRO-903:
  https://linear.app/projetos-livemode/document/prd-livestry-servidor-que-entrega-as-skills-da-empresa-a05dcf2d0210
  Prazo da issue acertado 2026-10-23 → 2026-10-30.
- Workflow de 10 agentes verificou na doc oficial das 5 ferramentas
  (app do Claude, Claude Code, Cursor, Codex, Gemini CLI): instructions no
  contexto, prompts como `/`, OAuth remoto, restrição de admin. Achados
  principais: Codex não implementa prompts; app do Claude exige Owner pra
  cadastrar conector; `/livestry__nome` não existe em ferramenta nenhuma.
- Achado de padrão: extensão oficial `io.modelcontextprotocol/skills`
  (SEP-2640, final 2026-09-13), sem suporte nas 5 ferramentas ainda.
  `skillsprotocol.com` descartado (protocolo próprio, anônimo, v0.1).
- Updated: `syntheses/Desenho de um Skills Registry corporativo.md` (nova
  seção "PRD da v1 publicado no Linear", "O que continua em aberto"
  reescrito), `index.md` (entrada LiveStry).

## [2026-11-12] synthesis | Plano de migração da API do Fluxo Agêntico para a Cloudflare
- Montado em chat (Claude Code, repo `livemode-fluxo-agentico`). Lidos: `docs/future_migrations/cloudflare.md`, ADR 0028, `docs/agent-framework.md`, `apps/worker` (wrangler, index.ts, Dockerfile), `vercel.json`, `migrate.yml`, `scripts/worker_secrets.py`, pontos `vercel_*` em `core/infra`.
- Ponto de partida: só a rotina está na Cloudflare; a imagem dela já carrega o código da API.
- msilva quer migrar a API também. Escolhido em chat: Worker separado do da rotina (pública vs. privada, rollback e logs independentes, `/run` fora do domínio público).
- Só registro, a pedido de msilva: sem ADR, issue no Linear ou spike.
- New: syntheses/Plano de migração da API do Fluxo Agêntico para a Cloudflare.md. Updated: index.md.

## [2026-11-13] ingest | Rovo — What's the difference between a skill and tool
- Lido `raw/Clippings/What's the difference between a skill and tool  Rovo.md` (suporte da Atlassian, publicado 2026-08-07).
- Doc de produto, peso baixo. Tool = ação única com input/output definidos; skill = instruções que combinam tools com raciocínio. Mesmo corte das camadas Tools/Skills do template de harness.
- Novo para o wiki: skill declara as tools de que depende (toca a pergunta de agentes aninhados) e transparência como argumento para skill. Confirma a divisão calcular vs. julgar sem mudar decisões.
- Decidido em chat: não entra como fonte da tese de Packaging as skills, só como nota à parte.
- New: `sources/Rovo - What's the difference between a skill and tool.md`.
- Updated: `concepts/Agent Harness Template.md`, `concepts/Vocabulário do Fluxo Agêntico.md` (verbetes Tool e Skill), `concepts/Packaging as skills.md`, `index.md`.

## [2026-11-20] synthesis | Design Doc — Curadoria de skills pelo LiveAgents
- Montado em chat (Claude Code, repo `livemode-livestry`) em 2026-11-19. Lidos: `DESIGN.md` e ADR 0003 do LiveStry; ADRs 0014, 0020, 0025, 0027, 0042 e 0046 do Fluxo Agêntico; `qualificacao-skill` (modo testar).
- Decidido por msilva: curadoria antes do PR; o LiveStry abre o PR por callback do LiveAgents (trocado no fim, depois de cogitar o LiveAgents escrevendo no GitHub); avisos por DM a todos os contribuidores; falha vai para #alertas; `metadata.origem`.
- Cogitado e recusado: rodar a `qualificacao-skill` no curador (etapa 2 exige a pessoa) e outros critérios além de duplicação e gatilho.
- New: syntheses/Design Doc — Curadoria de skills pelo LiveAgents.md. Updated: index.md, syntheses/Desenho de um Skills Registry corporativo.md.

## [2026-11-23] decision | LiveStry: registro separado das interfaces e status das propostas
- `notes` rodou antes: nenhum callout `[!msilva]` pendente.
- Começou numa pergunta de msilva sobre a arquitetura do LiveStry. Lidos `src/`, ADRs 0001–0004 e `DESIGN.md` do `livemode-livestry` (commit `43c56bc`). msilva notou que o LiveStry mistura registry, MCP e outras interfaces, que o esboço de 2026-09-28 separava.
- Achado: o registry existia só como dados no git, e as regras foram parar no Worker do MCP (recorte por diretoria em `server.ts`, `pin` e `origem` em `propose.ts`). Isso contradiz o PRD de 2026-10-27 ("LiveStry v1 não é o registry"); a correção está anotada na página do registry.
- Decidido por msilva: separar no mesmo Worker (`registry/`, `store/`, `interfaces/`); repositório de skills e `skill_curator` ficam como persistência e juiz por enquanto; `origem: mcp`; log por interface adiado.
- Decidido por msilva: status das propostas no D1 do LiveStry, só com o sha256; rota única `POST /proposals/{id}/verdict`; PR fechado avisa o LiveStry, que repassa ao `skill_curator`. Recusados: o LiveAgents escrever no D1 do LiveStry (proposto por msilva) e um segundo webhook.
- Linear: criadas PRO-1620 e PRO-1621 (filhas da PRO-1616, bloqueiam a PRO-1614); PRO-1615 reescrita; tabela de passos da PRO-1616 atualizada (passos 5a, 5b e 7).
- New: decisions/2026-11-23 Separar no LiveStry o registro das interfaces.md, decisions/2026-11-23 LiveStry guarda o status das propostas de skill.md.
- Updated: syntheses/Design Doc — Curadoria de skills pelo LiveAgents.md (revisão de 2026-11-23 e correções inline nos blocos 1, 4 e 5, Objetivos, Decisões, Segurança e Mudanças), syntheses/Desenho de um Skills Registry corporativo.md (seção nova), index.md.

## [2026-11-23] decision | A API e o painel do LiveAgents vão para a Cloudflare
- Partiu da pergunta de msilva sobre o andamento da migração para a Cloudflare. `notes` rodou antes: nenhum callout `[!msilva]` pendente.
- Lidos: commit `6c2cfdb` da branch `msilva/pro-1618-o-painel-e-a-api-do-liveagents-sobem-na` (ADR 0048, `apps/edge/`), PRO-1617 (descrição e notas do spike de 2026-11-22), lista de issues do Linear e lista de Workers da conta Cloudflare "LiveMode - Projetos".
- Estado: a ADR 0048 está "Proposta", sem merge em `main`; PRO-1617, PRO-1618 e PRO-1619 estão em Backlog; o `liveagents-worker` ainda não foi publicado. Registrado como decisão porque a PRO-1617 lista as decisões como já tomadas.
- Correção: o rascunho de 2026-11-12 escolhia dois Workers permanentes, e a ADR 0048 recusa essa forma (um Worker só no fim). As duas decisões em aberto do rascunho foram fechadas: domínio `liveagents.livemode.space` e container que desliga quando ocioso.
- New: decisions/2026-11-23 A API e o painel do LiveAgents vão para a Cloudflare.md.
- Updated: syntheses/Plano de migração da API do Fluxo Agêntico para a Cloudflare.md (`superseded`, correções no topo), projects/Agent Flow.md (seção Hospedagem, alias LiveAgents), index.md.

## [2026-11-23] decision | A API e o painel do LiveAgents vão para o Cloud Run
- Mesmo dia da entrada anterior. msilva seguia com a PRO-1618 e perguntou se dava para chamar a API sem passar pelo Worker. Não dá: na Cloudflare, o container não tem endereço próprio. msilva: o Worker devia resolver só o timeout do webhook.
- Escolhido em chat: API no Cloud Run, servindo o painel. Depois de "o gcp tem o problema de timeout tb?": o prazo de 3 s é do Slack, mas no Cloud Run a rota pode responder antes de processar, porque a instância não congela, e o Worker deixou de ser necessário. Instância sempre ligada recusada pelo custo: escala a zero, e a reentrega do Slack mais a trava por `event_id` cobrem a partida a frio.
- Repo `livemode-fluxo-agentico`, branch `claude/cloudflare-migration-610wja`: ADR 0048 reescrita no lugar (`0048-api-e-painel-no-cloud-run.md`, commit `4fac72d`), e desfeito o commit do `deploy-edge`/`--worker painel` feito antes na mesma sessão.
- Linear: PRO-1617 e PRO-1618 reescritas (título e descrição); PRO-1619 com o texto trocado de Cloudflare para Cloud Run.
- New: decisions/2026-11-23 A API e o painel do LiveAgents vão para o Cloud Run.md.
- Updated: decisions/2026-11-23 A API e o painel do LiveAgents vão para a Cloudflare.md (`superseded`, aviso no topo), syntheses/Plano de migração da API do Fluxo Agêntico para a Cloudflare.md (aviso aponta para a decisão nova), projects/Agent Flow.md (Hospedagem), index.md.

## [2026-11-23] decision | Saída da Vercel adiada; a API fica lá por enquanto
- Mesmo dia das duas entradas anteriores. msilva perguntou por que não usar o Cloudflare Container (ele também escala a zero) e se, com domínio próprio, dava para chegar ao container sem Worker. Não dá: na Cloudflare, um domínio só se liga a um Worker. Depois disso, msilva decidiu deixar a API na Vercel por enquanto.
- Por que adiar não custa nada agora: a rotina já saiu da Vercel, e o Slack segue com a reentrega mais a trava por `event_id`.
- Repo: a ADR 0048 (versão Cloud Run) fica só na branch `claude/cloudflare-migration-610wja`, sem PR. O PR #521 (Cloudflare Container) foi fechado sem merge, com comentário.
- Linear: PRO-1617 e PRO-1618 receberam comentário de adiamento com as opções avaliadas, e seguem em Backlog. Na PRO-1619, mantida viva a pedido de msilva, a descrição agora diz que a saída da Vercel foi adiada.
- Updated: decisions/2026-11-23 A API e o painel do LiveAgents vão para o Cloud Run.md (`deferred`, aviso no topo), projects/Agent Flow.md (Hospedagem), index.md.


## [2026-11-23] update | Curadoria de skills: passo 7 entregue
- msilva pediu para atualizar o design doc depois da entrega da PRO-1615. `notes` não rodou: a sessão era de implementação, não de wiki.
- Lidos: PRO-1615 (descrição final), PRs livemode-livestry#15 e livemode-fluxo-agentico#542 e #543, log do serviço `liveagents-api`, tabela `proposals` do LiveStry e as DMs do teste no Slack.
- O que entrou: o webhook do GitHub ficou no LiveStry (ADR 0008 de lá), o desfecho entra na fila do `skill_curator` (ADR 0051 do LiveAgents), e o repasse que falha volta 500 ao GitHub para reenvio manual, sem alerta. Decisões de msilva no dia: reenvio só manual e linhas antigas corrigidas por SQL, sem DM; textos das DMs aprovados.
- Com isso os oito passos da PRO-1616 estão concluídos. O doc segue `active` porque ainda tem uma pergunta aberta (check de CI exigindo `origem`); resolver a síntese numa decisão fica para quando msilva quiser.
- A cópia local da wiki estava divergente do remoto (3 commits locais de pessoas, 5 remotos); a edição foi feita numa worktree a partir do remoto, sem tocar nos commits locais.
- Updated: syntheses/Design Doc — Curadoria de skills pelo LiveAgents.md (status no topo, nota de entrega, correção do diagrama, Decisões, blocos 5 e 6, Segurança, checklist e Perguntas em aberto), index.md.

## [2026-11-23] update | Páginas de Thiago Saldanha e Gabriel Novais
- Origem: prep da Weekly de 2026-11-23; dois e-mails do convite não tinham página em `people/`. Nomes e papéis informados por msilva em chat.
- Thiago Saldanha: CTO, entrou em 2026-11-23. Escopo e linha de reporte não registrados.
- Gabriel Novais: dono do Maluquinho, que ainda não tem página. Em aberto se é o mesmo de `Gabriel (CazéTV automation)`; páginas mantidas separadas.
- New: `people/Thiago Saldanha.md`, `people/Gabriel Novais.md`.
- Updated: `index.md`.

## [2026-11-23] update | Gabriel Novais e Gabriel Abib são pessoas diferentes
- Conferido no Linear, no Slack e no calendário, a pedido de msilva.
- O Gabriel da automação de receita da CazéTV é Gabriel Abib, de FP&A: criou o convite de 2026-08-17 (`gabib@livemode.com`) e tem o título "FP&A" no Slack.
- Gabriel Novais (`gnovais@livemode.com`) é o responsável pelas issues do Maluquinho no Linear (projeto "Teste de férias: Maluquinho").
- Em aberto: o "Gabriel" da Weekly de 2026-09-08 parece ser o Novais, sem fonte com o sobrenome.
- Updated: `people/Gabriel Novais.md`, `people/Gabriel (CazéTV automation).md`, `index.md`.

## [2026-11-27] synthesis | Construtor de agentes pelo MCP
- Origem: sessão de `/design-doc` com msilva, seção por seção, sobre deixar usuários criarem e editarem agentes pelo MCP.
- Decisões de msilva: agente gerado como código (non-goal do arcabouço fica); construtor no LiveAgents faz tudo, PR é o único portão humano; prompts direto no Langfuse fora da produção; mudança só de prompt confirmada por admin no Slack; avisos de todo estado numa conversa em grupo dos admins; qualquer pessoa pede mudança em qualquer agente; sem limite de custo; Claude Agent SDK como hipótese de framework.
- Em aberto: prova do SDK, avaliação do agente gerado, confirmação em conversa em grupo, proteção de branch, rede do job, dono de cada agente.
- New: `syntheses/Construtor de agentes pelo MCP.md`.
- Updated: `index.md`.

## [2026-11-27] update | Construtor de agentes: job no Cloud Run
- msilva decidiu pelo job no Cloud Run para a máquina do construtor, depois de comparar com o container da Cloudflare e o GitHub Actions (limite de rede nativo, mesmo provedor da API; preço é centavos nos três).
- Achado no repo: o CI só roda no PR de release (`develop` para `main`); os testes do agente gerado rodam na máquina do construtor, que repete o job de backend do `ci.yml` com Postgres local.
- Desenho: o job só lê e devolve o diff; PR, Langfuse e Slack ficam com a rodada na API. Custo estimado por pedido: ~US$ 0,06 de máquina, US$ 2 a 10 de modelo.
- Updated: `syntheses/Construtor de agentes pelo MCP.md` (e o Document no Linear).

## [2026-11-30] synthesis | Combinados de dezembro (prévia)
- Skill `combinados-do-mes` direto na parada 5, a pedido de msilva (novembro dado como encerrado). Fontes: DM com a Gabi (30/11, pedido e prioridade do Nível 1 da Opta), prévia de novembro enviada em 27/10, Linear (205 issues concluídas desde 27/10, abertas de msilva, projeto P-PRO-31).
- Decisões de msilva: LiveAgents sai até o plano do CTO; o degrau quase saiu e voltou; todas as issues do Nível 1 da Opta são dele ("aparentemente"); recesso ainda indefinido.
- Entregue em `Documents\Combinados de dezembro - Matheus.md` e `.html`. Envio à Gabi fica com msilva.
- New: meetings/2026-11-30 Combinados de dezembro (prep).md. Updated: projects/Opta.md, projects/Agent Flow.md, index.md.

## [2026-11-30] update | Combinados de dezembro: decisão da POC do LiveAuth sai
- msilva: a decisão sobre ampliar a POC do LiveAuth não está na pauta com a Gabi; deve conversar com o CTO. Combinado 5 fica só com as duas brechas (PRO-1632, PRO-1634).
- Updated: meetings/2026-11-30 Combinados de dezembro (prep).md, index.md (e os arquivos de entrega em `Documents`).

## [2026-11-30] update | Combinados de dezembro: painel de chaves da Opta
- msilva pediu um painel para a Opta parecido com o do proxy; entrou como combinado 7, até 18/12, primeiro a ir para janeiro se o Nível 1 atrasar.
- Lido: design doc do painel do proxy (Linear, revisado 27/11) e `systems/Opta API.md` (chaves em `ALLOWED_API_KEYS`, lidas uma vez por instância).
- Escolha de msilva: painel próprio da Opta reaproveitando a base do painel do proxy, com banco e conta de serviço próprios, em vez de uma seção no painel do proxy.
- Updated: meetings/2026-11-30 Combinados de dezembro (prep).md, index.md (e os arquivos de entrega em `Documents`).

## [2026-11-30] update | Combinados de dezembro: Opta na primeira semana
- msilva: "painel do proxy vai ceder. vamos focar na opta essa semana". As três entregas do Nível 1 da Opta passam a fechar até 04/12; o painel do proxy vai de 10/12 para 11/12.
- Updated: meetings/2026-11-30 Combinados de dezembro (prep).md, index.md (e os arquivos de entrega em `Documents`).

## [2026-11-30] synthesis | Fechamento de combinados de novembro
- Skill `combinados-do-mes`, modo `preparar`, a pedido da Gabi (DM, 30/11). Fontes: prévia enviada na DM em 27/10 (6 combinados, validada segundo msilva), Linear (207 issues concluídas desde 27/10), GitHub (291 PRs mergeados em `livemode-fluxo-agentico`, 72 sem issue), Slack (DMs e #projetos), Granola (reunião "Agente de Skills", 19/11), PDI.
- Resultado: 2 entregues, 2 com atraso (v1 em duas metades), 2 parciais (decisão da POC do LiveAuth, degrau sem prova). Causas e padrões validados por msilva; emissão de chave da Opta tratada como rotina, fora do degrau.
- Degrau de dezembro reescrito: inclui trabalho que msilva mesmo puxa e aviso de risco antes do prazo.
- Entregue em `Documents\Fechamento de combinados de novembro - Matheus.md`; enviado por msilva na DM.
- New: meetings/2026-11-30 Fechamento de combinados - novembro (prep).md. Updated: meetings/2026-11-30 Combinados de dezembro (prep).md (resposta da Gabi de 11:08–11:09, divisão do Nível 1 indefinida, combinado do degrau), index.md.

## [2026-11-30] update | Opta MCP: proposta de login nominal; fechamento enviado
- Lida a DM com a Gabi: fechamento enviado às 14:54 (sem resposta até 16:26); proposta de msilva às 16:25 de trocar a chave única do conector pelo login @livemode via LiveAuth, depois do Nível 1; Gabi (16:26) deixa para conversar com calma depois.
- Updated: systems/Opta MCP.md (§ Autenticação e Histórico), meetings/2026-11-30 Fechamento de combinados - novembro (prep).md (horário do envio; combinado 7 atualizado na mensagem do fechamento), meetings/2026-11-30 Combinados de dezembro (prep).md (primeira evidência do degrau), index.md.

## [2026-12-01] update | Combinados de dezembro: segunda evidência do degrau
- Lida a DM com a Gabi de 30/11 a 01/12. msilva confirmou as duas evidências do combinado 6: login nominal na Opta MCP (30/11, já registrada) e identidade visual no site de docs da Opta (01/12, 15:48), ajuste pequeno e rápido avisado no mesmo dia, sem resposta dela.
- Não entrou como evidência: a pergunta sobre desativar o Golzinho (01/12, 11:00) é esclarecimento de escopo do Nível 1. Gabi: só o envio das mensagens no canal do Slack sai; o fluxo segue alimentando os placares. Ela pediu (13:07) aviso no canal do Golzinho dizendo que foi alinhado com os antigos usuários.
- Updated: meetings/2026-11-30 Combinados de dezembro (prep).md. index.md sem mudança (linha de catálogo segue correta).

## [2026-12-01] update | Combinados de dezembro: Gabi reagiu ao aviso da identidade visual
- Conferido na DM: a mensagem de 01/12, 15:48, recebeu um joinha da Gabi. msilva considera isso a resposta dela.
- Updated: meetings/2026-11-30 Combinados de dezembro (prep).md (segunda evidência do degrau deixa de constar sem resposta).

## [2026-12-03] ingest | 1:1 com o CTO: relatório de adoção e agente de vulnerabilidades
- Fonte: relato de msilva em chat (2026-12-03) sobre a 1:1 de 2026-12-02 com Thiago Saldanha, achada no Google Calendar ("Matheus / Thiago - Fluxo Agentico", criada por ele em 26/11). Sem gravação: nada no Granola nem anotação do Gemini.
- Dois pedidos, sem prazo relatado: relatório de uso no sentido de adoção/telemetria (não status), e MVP de agente que revisa código e acha vulnerabilidades na `livemode-org`. msilva confirmou: o agente é novo e separado do Agent Flow, e os pedidos somam aos combinados de dezembro sem substituir; conflito vai ao Papo de Projetos de hoje.
- O Agent Flow continua parado à espera do plano do CTO. Leitura não confirmada: segurança como fio condutor desde o Nível 1 da Opta (senhas expostas).
- Sem issue no Linear: sem prazo, não há o que abrir.
- New: meetings/2026-12-02 1-1 Matheus - Thiago.md, projects/Agente de Revisão de Código.md
- Updated: people/Thiago Saldanha.md, projects/Agent Flow.md, projects/Opta.md, index.md

## [2026-12-03] ingest | Termos do contrato da Opta
- Fonte: DM de Slack com Gabrielle Ferreira (2026-12-03), que leu os work orders da CazéTV e o MLA da Stats Perform de dez/2025. msilva não leu o contrato.
- Limite de 2M chamadas/mês e 20/s, excedente de US$ 1.500 por milhão, sem base ou arquivo próprio, uso só nos canais da CazéTV, proibido apoiar modelos. Consumo ~160 mil/mês, ~8% do limite.
- Respondidas: quem é o responsável pelo contrato (Biar fechou, Carol alinhada) e qual cláusula restringe cache (MLA 4(c)/4(d)).
- Riscos novos: 23 (credencial do contrato com Arthur Augusto, verificado por final contra o n8n), 24 (tabelas do Golzinho), 25 (MCP e a cláusula de IA). 24 e 25 são leitura de msilva, não jurídica.
- Registrado também na PRO-1222.
- Updated: projects/Opta.md, people/Gabrielle Ferreira.md, index.md

## [2026-12-04] synthesis | Agente revisor de código
- Origem: sessão de `/design-doc` com msilva, seção por seção, sobre o MVP pedido por Thiago Saldanha em 02/12 (agente que revisa o código dos repos da livemode-org). Pedido confirmado na DM de msilva com a Gabi (03/12); não há gravação da conversa com o CTO.
- Decisões de msilva: começa pelos 122 repositórios, sem piloto; reage a cada publicação, não por rotina diária; o agente abre PR com a correção e avisa o dono; fallback do aviso no #projetos, só depois de esgotar a procura do dono.
- Medição de 04/12: 5.009 commits em 118 repositórios, 72% com e-mail da LiveMode; em 91 o autor mais frequente usa e-mail da LiveMode.
- Em aberto: código saindo para o provedor do modelo e o Langfuse, prévia publicada a cada branch, configuração do aplicativo do Claude na organização, ligação com o Sentinela, n8n, custo, quem cria o aplicativo no GitHub.
- New: `syntheses/Agente revisor de código.md`. Cópia no Linear (projeto Infra do Fluxo Agêntico), sem nomes.
- Updated: `index.md`.

## [2026-12-04] update | Agente revisor de código: cobrança em degraus
- msilva pediu que o agente veja PR não mergeado depois de um intervalo e avise o dono de novo, como escalada de cobrança.
- Desenho aprovado: rotina diária só para medir PR aberto; primeira cobrança ao dono em 3 dias, segunda ao dono e à próxima pessoa da procura em 7, terceira no #projetos em 14, contados da abertura; depois silêncio. Intervalos em configuração.
- Em aberto (novo): PR ignorado trava a revisão do repositório, porque só há um PR do agente por repositório.
- Updated: `syntheses/Agente revisor de código.md` (e o Document no Linear).

## [2026-12-04] update | Agente revisor de código: agente cria e roda testes
- Releitura do doc apontou três lacunas: correção aceita sem teste, falta de critério para ligar, item de segurança que prometia demais.
- msilva decidiu: o agente cria e roda testes (sai o non-goal "não rodar o código"); recusou a etapa silenciosa antes de ligar ("o agente tem que ser proativo mesmo").
- Desenho: máquina isolada por revisão (job no Cloud Run, molde do construtor de agentes), sem credencial de escrita; a rodada abre o PR. Item 4 de Security reescrito; item 8 novo (execução isolada); alternativa 6 invertida; Open Issue 10 nova (qual agente de código, mesma prova do construtor).
- Conferido: nenhum repositório revisa PR de forma automática com o Claude; três o usam sob pedido.
- Updated: `syntheses/Agente revisor de código.md`, o Document no Linear e a PRO-1800 (escopo).

## [2026-12-04] synthesis | Memória dos agentes é conhecimento, não histórico
- Conversa com msilva sobre rever a memória dos agentes: ele quer cada agente com memória própria e um framework de memória no lugar de código nosso. Estudo de ferramentas com 7 agentes (Mem0, Zep/Graphiti, Cognee, LangGraph Store/LangMem/Letta, Memory Bank e novatos, mais um estudo do Hindsight e uma verificação lendo código-fonte): nenhuma substitui a camada atual enquanto as regras leem dela.
- A saída veio dele: separar histórico de conhecimento. O que aconteceu vai para um ledger (tabela operacional de logs, as duas tabelas de hoje com outro nome); memória é só conhecimento. Heurística de três perguntas aceita. Cada agente implementa a própria memória, Mem0 por padrão, incluindo a conversa em andamento; sem aprovação para lembrar; memória institucional gravada e lida por todos, por duas tools em comum; regra em código decide só pelo ledger; retratos diários no ledger.
- Só conversa: sem ADR, issue ou código. Substituiria itens das ADRs 0021, 0053 e 0055. Sondagem local do Hindsight interrompida por ele antes de medir acertos (carga em 40 s; reordenação de ~45 s por pergunta em CPU).
- Registrado o desfecho do Cognee, que faltava na wiki: não adotado em 2026-11-24 (Postgres 52 de 82, Cognee 42).
- New: `syntheses/Memória dos agentes é conhecimento, não histórico.md`
- Updated: `syntheses/Cognee como memória dos agentes e do time.md` (`superseded`, callout de desfecho), `projects/Agent Flow.md` (callout), `index.md`.

## [2026-12-04] update | Memória dos agentes: o ledger, revisto
- Segunda conversa do dia com msilva, só sobre o ledger. Li inteiros o ledger atual e quem o chama, a reserva das cobranças, a trava de rodada e a tabela de resultado de entregas: `agent_effects` guarda só ações confirmadas por pessoa; a trava de rodada não cobre envio em dobro; `delivery_outcomes` não é mecanismo de envio; absorver `agent_effects` pede transação comum com a escrita local do agente.
- Decisões dele: formato de identificador montado por nós (que também é a trava), data e metadata; registro que nunca muda, com o desfecho como registro novo ("gosto do caminho A"); metadata em três níveis; com a memória no Mem0 o ledger fica só com a trava e o histórico que as regras leem, sem busca semântica, sem tool de consulta e sem registrar todo efeito por princípio; ledger geral, cada agente vê só o seu; uma tabela só. Não é para construir agora.
- Isso revê três pontos da primeira conversa, marcados na página. Em aberto (novo): como o agente responde a pergunta sobre o histórico numa conversa; quais registros são conhecimento; o destino da régua de 82 perguntas; o nome.
- Updated: `syntheses/Memória dos agentes é conhecimento, não histórico.md`, `index.md`.

## [2026-12-04] update | Memória dos agentes: inventário das tabelas
- msilva perguntou quais outras tabelas existem e quais sairiam no cenário novo. Conferido no código: 19 tabelas nossas mais 4 do LangGraph; 9 já estão sem leitor nem escritor (saem na PRO-1676 de qualquer jeito, incluindo `agent_facts` e `agent_actions`).
- Pelo desenho saem `memory_links` e `agent_effects`; por proposta dele, também `intake_threads` (nenhuma decisão lê a situação da conversa) e `delivery_outcomes` (vai para o ledger). Ficam 6: o ledger e cinco de controle interno (trava de rodada, fila, trava de eventos do Slack, dois caches de análise).
- Fechado o item em aberto das tabelas antigas.
- Updated: `syntheses/Memória dos agentes é conhecimento, não histórico.md`.

## [2026-12-04] update | Memória dos agentes: memória institucional adiada
- msilva perguntou como o agente interage com a memória institucional, se ela é injetada e se confundiria com a memória própria. O risco de confusão é real (onde guardar, onde consultar, discordância entre as duas).
- Decisão dele: "por enquanto não vamos ter memória institucional. complica muito por enquanto". Fica para o primeiro caso real de conhecimento que dois agentes precisem.
- Sugestões para os pontos em aberto, aceitas por ele ("gosto das suas sugestões"): consulta exata ao ledger para perguntas sobre o histórico; levantar os tipos de registro e classificar; prova pequena do Mem0 antes de qualquer ADR; manter o nome "ledger". Nenhuma executada.
- Updated: `syntheses/Memória dos agentes é conhecimento, não histórico.md`.

## [2026-12-04] update | Memória dos agentes: levantamento dos registros pelo código
- Terceira conversa do dia. Com o aval de msilva, classifiquei pelas três perguntas as etiquetas que os manifestos declaram (só código, sem contagem em produção).
- Das dezesseis etiquetas reais, catorze são histórico (ledger), uma é mista (feedback) e uma é conhecimento (fatos). Candidatos a conhecimento: os fatos ensinados e o motivo escrito na resposta ao feedback. Caso que não cabe limpo: a dispensa de cobertura, um fato que a regra do relatório do A14 lê de forma exata.
- Updated: `syntheses/Memória dos agentes é conhecimento, não histórico.md`.
- Contagem em produção (Cloud SQL, só leitura, com aval): 1.995 registros; 3 fatos (1 rejeitado, 2 pendentes), nenhum motivo escrito no feedback (os 90 registros são reserva e publicação, sem resposta de pessoa). O Mem0 começa vazio, sem migração.

## [2026-12-04] update | Memória dos agentes: prova do Mem0
- Com o aval de msilva, prova em pasta de experimento e Postgres descartável. `mem0ai` 2.2.1 instala em Python 3.14 com as nossas versões. Histórico interno sempre em SQLite local (trocar por Postgres só por gambiarra); extração só acrescenta, nunca altera.
- msilva decidiu seguir o encaixe do guia de integração (buscar antes, gravar a troca depois), com a versão aberta, e usar a chave do produto.
- Rodada: ~7.800 tokens de entrada por gravação, mesmo para "ok"; guardou em português; histórico (cobrança, status) e a resposta do agente viraram lembrança; a correção para terça foi guardada mas a busca põe segunda antes; o recorte por pessoa do guia acertou 1 de 6 perguntas, a memória do agente inteira 5 de 6.
- Updated: `syntheses/Memória dos agentes é conhecimento, não histórico.md`.
- Segunda rodada, com instruções próprias, só a fala da pessoa e busca no agente inteiro: histórico e "User" saíram, sem repetição; mas "Dados despriorizada até março" também saiu (passou do ponto); a correção segue com segunda antes de terça; custo igual. Acerto em primeiro 3 de 6.
- Prova encerrada com o aceite de msilva; contêiner e volume do Postgres da prova apagados.
- msilva decidiu: uma tabela do Mem0 por agente. Lembranças no Cloud SQL de produção; histórico interno do Mem0 só na memória do processo.

## [2026-12-04] update | Memória dos agentes: o manifesto no desenho novo
- A pedido de msilva, esbocei o manifesto do PM Agent no desenho novo: a declaração de memória vira lista de tipos do ledger (sem unidade, sem texto de busca, sem `fact`), a leitura de outro agente passa a ser declarada (o estágio do Portfólio) e o Mem0 fica fora do manifesto, no código do agente.
- Updated: `syntheses/Memória dos agentes é conhecimento, não histórico.md`.

## [2026-12-07] query | Opta: resultados entregues por msilva (custo e tempo de resposta)
- msilva pediu para registrar que o trabalho dele cortou gasto e melhorou a performance. A frase não valia para a `PRO-1112` (Backlog; R$ 8 a R$ 16/mês previstos, hoje cobertos pelo crédito), então o registro separa feito de previsto, com o aceite dele.
- Medido no dia, registros de requisição do Cloud Run do `opta-api`, só `200`, 4.000 requisições por janela: repasse da Opta 3,01 s → 1,35 s (metade) e 8,02 s → 2,00 s (95%); gols 405 ms → 40 ms e 1,45 s → 0,11 s. Janelas 24–26/11 e 02–04/12. Entre elas, só os PRs #2 a #9 dele no repo. Os demais clientes, sem o Golzinho, ficam em 1,23 s / 2,00 s, então a mistura não explica.
- Corte feito: robô dos gols desligado em 04/12 (`PRO-1767`), ~R$ 270/mês de Gemini, antes do crédito. Não verificado: fatura de dezembro e qual PR causou quanto da queda.
- Correção registrada na página: o token da Opta é renovado a cada 4h mas dura de 5 a 9h (`PRO-1112`, teste de 03/12).
- A janela "antes" some dos registros do Cloud Run por volta de 24/12 (retenção de 30 dias).
- Updated: `projects/Opta.md`, `index.md`.

## [2026-12-07] query | Opta: evidência bruta do tempo de resposta exportada
- A pedido de msilva, exportados os registros de requisição do Cloud Run das duas janelas (24–26/11 e 02–04/12), todas as respostas `200` de `/v1/soccerdata` e `/v1/ourGoals`: 51.056 linhas em quatro CSVs, em `C:\Users\msilva\Documents\opta-tempo-de-resposta-2026-12-07\`, com `LEIAME.md`. Sem IP, navegador, parâmetros de URL, chave ou token. Fora do git.
- Conta refeita com o conjunto completo: repasse 3,20 s → 1,36 s (metade) e 9,20 s → 1,98 s (95%); gols 412 ms → 38 ms e 1,44 s → 0,07 s. A tabela da página foi corrigida, com a versão anterior (amostra de 4.000) citada.
- Conferido: a região que atende é a mesma antes e depois (repasse em `us-east4`, gols em `southamerica-east1`).
- Updated: `projects/Opta.md`, `index.md`.

## [2026-12-07] decision | Agente revisor de código: MVP para quarta, prévia e provedor do modelo aceitos
- Fonte: preparação da Weekly com msilva (2026-12-07). O CTO pediu rapidez; msilva fixou o MVP para 09/12 e o resto para 18/12.
- Linear: PRO-1800 vira issue-mãe (prazo 18/12), com sub-issues PRO-1816 a 1818 (MVP, 09/12) e PRO-1819 a 1822 (18/12). A revisão roda o Claude Code num job do Cloud Run, no lugar da prova do Agent SDK. Opta de 08/12 passa para 11/12 (PRO-1535, 1802, 1798); painel do proxy para 18/12 (PRO-671, etapas 1750 a 1752 em 16, 17 e 18/12). O corte das chaves antigas dos clientes da API da Opta continua em 08/12.
- Decisões de msilva: código pode ir para o provedor do modelo (fica aberto só o registro no Langfuse); prévia das branches do agente aceita no MVP. msilva é administrador da `livemode-org` e cria o aplicativo do agente.
- Updated: `syntheses/Agente revisor de código.md`, `index.md`.

## [2026-12-07] ingest | Prep da Weekly de 07/12, primeiro gravado como histórico
- msilva decidiu (07/12) gravar cada prep da Weekly e do Recap na wiki, para ter histórico; revê a decisão de 2026-11-17 de não gravar. Skills `weekly-prep` e `weekly-recap` atualizadas no `dotfiles`.
- New: `meetings/2026-12-07 Weekly - Projetos e Tarefas (prep).md`, com a seção "Mudou durante o prep" (agente revisor com MVP em 09/12, Opta para 11/12, proxy para 18/12).
- Updated: `index.md`.

## [2026-12-09] ingest | 1:1 Matheus - Gabrielle de 08/12
- Fonte: anotações e transcrição do Gemini no Google Meet (documento do Drive anexado ao evento; sem cópia em `raw/`, sem nota no Granola). O evento não tem descrição no calendário. msilva pediu o resumo em chat e depois "salvar na wiki".
- A transcrição atribui todas as falas à Gabrielle; quem disse o quê foi inferido pelo conteúdo. msilva corrigiu "Soldan" para Saldanha. Dois erros do resumo do Gemini registrados na página: Grafana "início em 2019" (é o plano de US$ 19/mês) e o limite de 1 milhão de eventos atribuído ao BigQuery (é do PostHog). "Chaves neósas" são as chaves ociosas da `PRO-694`.
- Decidido na reunião: fechar a `PRO-1222` e abrir outra para o comparativo de custo de dezembro. Compromissos de msilva com issue: `PRO-694`, `PRO-1222`, `PRO-1800`. Sem issue no Linear: as alternativas para a automação de normalização e o comparativo Grafana × PostHog × BigQuery. Nenhuma issue criada ou alterada nesta operação.
- Conflito registrado, não resolvido: na reunião msilva falou em 10 repositórios por dia e intervalo de uma hora; a síntese do agente revisor registra sorteio de 20% e 24 horas (`PRO-1832`).
- `syntheses/Agente revisor de código.md` não foi tocada: tinha alteração de outra sessão ainda sem commit.
- New: `meetings/2026-12-08 1-1 Matheus - Gabrielle.md`.
- Updated: `people/Gabrielle Ferreira.md`, `people/Thiago Saldanha.md` (aliases Saldanha, Soldan, Saldan), `projects/Agente de Revisão de Código.md`, `decisions/2026-09-04 Use Grafana Cloud for Airtable Proxy production telemetry.md`, `index.md`.

## [2026-12-09] decision | Agente revisor de código: Codex mantido e freios de custo no desenho
- Alteração feita em outra sessão em 2026-12-09 e ainda sem commit; gravada aqui a pedido de msilva ("comite e push"), sem mudar o texto.
- A primeira revisão concluída num repositório real (`livemode-geradores`, 08/12) custou cerca de US$ 5,63 por estimativa. Depois de uma pesquisa de cerca de 55 SDKs, agentes e produtos prontos, só em documentação, msilva decidiu manter o Codex pela linha de comando (Alternatives Considered 16 a 20).
- Desenho revisto, a implementar: o juiz confere só as correções refeitas (`PRO-1858`); a saída de cada comando ganha limite e a busca na web fica só em modo de cache (`PRO-1859`); teto de US$ 3 por revisão e custo no resumo por etapa (`PRO-1860`); a mensagem do Slack e a descrição do PR passam a ser escritas por um agente do LiveAgents (`PRO-1861`). As chaves das issues vêm do Linear, conferidas em 2026-12-09; a página não as cita.
- Open Issue 8 nova: o modo de cache da busca faz pedido ao endereço aberto? Leitura só da mudança em produção desde 09/12 (`PRO-1857`, release #709).
- Updated: `syntheses/Agente revisor de código.md`.

## [2026-12-10] ingest | Autenticação da Opta: resposta da Stats Perform de 10/12
- Fonte: e-mails de 2026-12-09 e 2026-12-10 na conversa "CazeTV Technical support - API Keys" (Gmail de msilva; sem cópia em `raw/`), mais o que já estava na `PRO-1112` (código do Atualizador e testes de 2026-12-03) e o código de `opta-api` e `opta-mcp`. msilva pediu "registrar na wiki como essa auth funciona".
- O fornecedor confirmou o desenho: API key + segredo + horário num hash, `POST` devolve o token, que vale 8 horas e vai como `Bearer`. O artigo `KB0015510` do portal deles exige login e não foi lido.
- Correção: `systems/Atualizador do Token Opta.md` estimava a validade em 12 a 20 horas; são 8. A tabela de consumidores da mesma página foi marcada como envelhecida (Golzinho pela API desde 01/12, conta própria desde 30/11).
- Novo: o contrato tem uma API key e duas secret keys (gerente de contas, 09/12). Hipótese não conferida: o terceiro segredo do item 23 de `projects/Opta.md` é a segunda secret key.
- Linear: comentário de andamento publicado na `PRO-1230` em 2026-12-10. Nenhum valor de credencial foi escrito no wiki.
- New: `concepts/Autenticação da Opta.md`.
- Updated: `systems/Atualizador do Token Opta.md`, `projects/Opta.md`, `index.md`.

## [2026-12-10] ingest | Autenticação da Opta: secret keys valem até a troca
- Fonte: msilva, em sessão, citando o suporte da Stats Perform (2026-12-10). Sem registro escrito na conversa de e-mail.
- As secret keys continuam funcionando até serem trocadas. A pergunta "as duas secret keys funcionam com a API key nova?" saiu de "Em aberto".
- Updated: `concepts/Autenticação da Opta.md`.

## [2026-12-10] ingest | Autenticação da Opta: respostas do fornecedor sobre o descarte da key antiga
- Fonte: e-mail de Ignacio Danza de 2026-12-10 14:11 UTC, na conversa "CazeTV Technical support - API Keys" (Gmail de msilva; sem cópia em `raw/`), em resposta ao e-mail de msilva das 14:07 UTC que pediu a geração da segunda API key.
- Respondido: tokens pedidos com a key antiga valem até completar as 8 horas depois do descarte; as duas API keys convivem pelo tempo necessário. As duas perguntas saíram de "Em aberto".
- Pendente do lado de msilva: informar os três primeiros caracteres da API key atual, pedidos para confirmar a conta. O artigo `KB0015510` segue sem leitura; o fornecedor não comentou o link.
- Updated: `concepts/Autenticação da Opta.md`.

## [2026-12-10] ingest | Autenticação da Opta: confirmação da conta enviada ao fornecedor
- Fonte: e-mail de msilva de 2026-12-10 14:19 UTC, na conversa "CazeTV Technical support - API Keys". Os três primeiros caracteres da API key atual foram enviados; o valor não está no wiki.
- Linear: o comentário de 10/12 na `PRO-1230` foi atualizado com as respostas do fornecedor e o estado atual (falta receber a key nova; acesso ao portal de suporte ainda não pedido).
- Updated: `concepts/Autenticação da Opta.md`.

## [2026-12-10] ingest | Autenticação da Opta: a conta já tem uma segunda API key
- Fonte: e-mail de Ignacio Danza de 2026-12-10 14:35 UTC, na conversa "CazeTV Technical support - API Keys" (Gmail de msilva; sem cópia em `raw/`). Ele diz que a conta já tem uma segunda API key e pergunta se cria uma terceira.
- Conflito registrado: o gerente de contas falava em uma API key e duas secret keys (2026-12-09). A segunda key não aparece nos três repositórios do workspace `livemode-opta`; n8n não conferido. Dono e uso desconhecidos.
- Achado ao conferir: o outlet é a própria API key e vai no caminho da URL de cada cliente da Opta API; o valor atual aparece 33 vezes em 21 arquivos, a maioria no site de docs. Trocar a key muda a URL de todo consumidor, a menos que a API reescreva o caminho. Nenhum valor foi escrito no wiki.
- Updated: `concepts/Autenticação da Opta.md`.

## [2026-12-10] ingest | Autenticação da Opta: pedida a terceira API key
- Fonte: e-mail de msilva de 2026-12-10 15:24 UTC, na conversa "CazeTV Technical support - API Keys". Pede a terceira API key, avisa que todas as credenciais antigas serão trocadas e pergunta por dados de uso das duas keys existentes.
- Linear: o comentário de 10/12 na `PRO-1230` foi atualizado com a segunda key desconhecida, o pedido da terceira e o achado de que a API key vai na URL de cada cliente. A hipótese sobre o terceiro segredo do item 23 saiu do comentário; continua nesta página.
- Updated: `concepts/Autenticação da Opta.md`.

## [2026-12-10] refactor | Callouts `[!msilva]` e a operação `notes` saem do schema
- Decisão de msilva, depois de um levantamento de uso da wiki. Foram 9 callouts desde agosto: 8 em agosto e 1 em outubro, nenhum aberto. A regra de rodar `notes` no início de cada sessão também não era cumprida na prática.
- Alternativas descartadas: manter como está, ou manter o `notes` só quando msilva pedisse. Escolhida a remoção: ideias de msilva entram pelo chat, como os pedidos de "registra na wiki" já fazem.
- `CLAUDE.md`: saem o item `[!msilva]` das convenções de página, a seção `notes` e a verificação de callouts do `lint`; o prefixo `callout` sai da lista, e as entradas antigas que o usam ficam como estão.
- As citações de callouts antigos nas páginas (ex.: `concepts/Agent Harness Template.md`) ficam como histórico.

## [2026-12-10] lint | contradições confirmadas corrigidas
- Lint completo reportado em chat. Checagens mecânicas por script; contradições nas páginas mexidas desde o lint de 2026-10-22 conferidas por 4 subagentes só de leitura, com os achados principais reconferidos.
- Corrigidas inline, com marca "corrigido no lint de 2026-12-10" e sem apagar o texto antigo:
  - `Plano de migração da API do Fluxo Agêntico para a Cloudflare` e a linha dela no `index.md`: o Cloud Run não é a decisão final; foi adiado em 2026-11-23 e a API segue na Vercel.
  - `Opta` (risco 3) e `Opta API` (aviso do log): o [[Golzinho]] passa pela API desde 2026-12-01.
  - `Agente revisor de código`: o parágrafo do topo dizia que só o teto de gasto e o resumo estavam em produção; PRO-1858 e os freios também estão desde 09/12.
  - `Agente de Revisão de Código`: as seis perguntas abertas apontam para as respostas na síntese; o alias duplicado "revisor de código" saiu; "Agent Flow parado" corrigido.
  - `Agent Flow`: o aviso de "parado" ganhou a nota de que o repo segue ativo (revisor, banco novo em 07/12, PRO-1803).
  - `Gabrielle Ferreira` e a linha dela no `index.md`: ela não é dona do Agent Flow; dono é msilva, o rumo é do [[Thiago Saldanha]].
  - `2026-11-30 Fechamento de combinados - novembro (prep)`: o "combinado 7" é a numeração da DM de 11:02, conferida no Slack; na tabela da prévia de dezembro o degrau é o 6. O subagente tinha lido isso como erro de contagem de novembro; não era.
- Ficou para decisão de msilva: o link quebrado `[[Maluquinho]]` (criar a página), os itens prováveis da Opta (token de 8h, credencial do serviço, segunda e terceira API key, tabela de riscos, cache do BigQuery), o Cloud Run citado em `Construtor de agentes pelo MCP` e `Memória dos agentes` (falta conferir no repo), as 55 páginas `active` paradas e os arquivos fora do padrão de nome.
- `syntheses/Agente revisor de código.md` fica fora deste commit: ela já tinha uma edição pendente de antes desta sessão, e a correção foi feita sobre ela.

## [2026-12-10] synthesis | Agente revisor de código: o que entrou em produção em 09/12
- Edição pendente de antes da sessão do lint, commitada a pedido de msilva junto com a correção do topo feita nesse lint.
- Em produção desde 09/12: o juiz confere só as correções refeitas (PRO-1858, release #715), os três freios da máquina e o resumo por etapa mais rico (PRO-1860). Em PR, ainda não em produção: o limite de dez rodadas (PRO-1866) e a desistência da correção refeita que não mudou nada (PRO-1867).
- Normalização pelo assistente (Interface 10): o nome do repositório é conferido pelo token comum de leitura da API (ADR 0046), que enxerga 178 repositórios; repositório sem o aplicativo aparece na situação como falha, com o motivo. Open Issues 4, 7 e 8 atualizadas (custo, limite da OpenAI na leitura inteira, modo de cache da busca).
- Updated: `syntheses/Agente revisor de código.md`.

## [2026-12-11] ingest | EARS — Easy Approach to Requirements Syntax
- Lida `https://alistairmavin.com/ears/` (WebFetch ao vivo, sem cópia em `raw/`, mesma regra do guia DORA).
- Referência geral, a pedido de msilva, sem projeto específico: nenhuma página de entidade foi atualizada.
- New: `sources/EARS - Easy Approach to Requirements Syntax.md`.
- Updated: `index.md`.

## [2026-12-11] lint | contradições do revisor de código e EARS sem saída
- Checagens mecânicas por script nas 247 páginas; leitura de contradições só no que mudou desde o lint de 2026-12-10 (`Agente revisor de código` e a página do EARS).
- Mecânico: sem frontmatter faltando, sem status fora da convenção, sem órfãs. Links para `.html`/`.png` e as 7 transcrições do Gemini eram falsos positivos do script. 54 páginas `active` paradas há mais de 30 dias (eram 55).
- Corrigidas inline em `syntheses/Agente revisor de código.md`, com marca "corrigido no lint de 2026-12-11" e sem apagar o texto antigo:
  - Open Issue 4 e Resolved Issue "Varrer tudo ou revisar o que entra": a leitura inteira no primeiro contato saiu em 09/12 (PRO-1857); ela fica só na normalização.
  - Open Issue 5: 20 de 168 repositórios sem autor com e-mail da LiveMode (revisão de 07/12), não 12 de 118.
  - Nota de 09/12 no topo: a referência certa é a Interface 3, não "3 e 4".
- `sources/EARS - Easy Approach to Requirements Syntax.md` ganhou "Ver também" para [[How to Write an Effective Software Design Document]].
- Seguem para decisão de msilva as pendências do lint de 2026-12-10 (`[[Maluquinho]]`, itens da Opta, Cloud Run em `Construtor de agentes pelo MCP` e `Memória dos agentes`, páginas `active` paradas, nomes fora do padrão), mais as 4 imagens soltas em `raw/` que nenhuma página cita.

## [2026-12-14] ingest | prep da Weekly de 2026-12-14
- Prep montado pela skill `/weekly-prep` a partir da agenda, do Linear e do [[2026-12-08 1-1 Matheus - Gabrielle]]; sem fonte em `raw/`.
- Decidido no prep: prazo 2027-01-08 para a `PRO-1112`; datas do painel do proxy (`PRO-671`) a alinhar com a liderança; dois itens do 1:1 de 08/12 entram na semana sem issue.
- Confirmado por msilva: o banco antigo do LiveAgents no Supabase já foi desligado (`PRO-1792`, 11/12), antes dos 22/12 do prep de 07/12.
- New: `meetings/2026-12-14 Weekly - Projetos e Tarefas (prep).md`.
- Updated: `index.md`.

## [2026-12-14] synthesis | Agente revisor de código: aviso ao dono implementado
- Item 6 (Aviso) atualizado: `PRO-1818` entrou em 14/12 (PRs #784 e #785, release #787, ADR 0075), com o desenho proposto confirmado por msilva. Dono achado pelos commits, aviso escrito por agente sem ferramenta, texto fixo como reserva, prova em três repositórios de teste. Ficam de fora `PRO-1820`, `PRO-1861` e a resposta do agente ao dono.
- Escrito em 14/12 e commitado em 15/12 (estava pendente no início da sessão; registro feito agora).
- Updated: `syntheses/Agente revisor de código.md`.

## [2026-12-15] ingest | prep do checkpoint do PDI com a Gabi
- Skill `pdi-da-area`, modo `checkpoint`, para o "PDI | Matheus <> Gabi" de 15/12. Fontes: wiki, Linear (`PRO-1788`, `PRO-1789`, `PRO-1802`), DM com a Gabi, #projetos, Granola ("Agente de Skills", 19/11) e o painel no claude.ai (lido depois da troca de conta).
- Painel em 15/12: registro vazio, status todos em "a iniciar", checkpoints quinzenais sem registro.
- Evidências pedidas por msilva (avisos de escopo à Gabi e comparação de bancos na Opta e no LiveAgents) gravadas com data e fonte. Entrada de Checkpoint no painel, status e v3 ficam para depois da reunião, com o ok de msilva.
- Não verificado: anotações das reuniões no Meetings do claude.ai (o login do Claude Code não lê).
- New: `meetings/2026-12-15 PDI Matheus - Gabrielle (prep).md`.
- Updated: `index.md`.

## [2026-12-15] refactor | registro retroativo e status no painel do PDI
- Com o ok de msilva, gravadas no banco do painel (claude.ai) cinco entradas de registro: v1 (07/10), v2 (13/10), fechamentos de combinados de 27/10 e 30/11, 1:1 de 08/12. Status: F1.1, F1.2, F2.1 e F2.2 em andamento; F2.3 feito; F3.1 a iniciar.
- Entrada de Checkpoint e v3 ficam para depois do "PDI | Matheus <> Gabi", remarcado para 2026-12-16, 14:00.
- Updated: `meetings/2026-12-15 PDI Matheus - Gabrielle (prep).md`.

## [2026-12-15] refactor | evidências de F1 e F2 no painel do PDI
- Com o ok de msilva, 14 entradas do tipo "Evidência" gravadas no banco do painel, de 15/10 a 08/12 (fontes: DM com a Gabi, #projetos, Linear, Granola e as páginas da wiki). Tipo novo, fora da lista do template `pdi-da-area`.
- F2.2 marcada como feita (Recap de 15/10 e reunião de skills de 19/11).
- Updated: `meetings/2026-12-15 PDI Matheus - Gabrielle (prep).md`.

## [2026-12-16] ingest | checkpoint do PDI com a Gabi (16/12)
- Lida a transcrição do Gemini no Google Docs ("PDI | Matheus <> Gabi - 2026/12/16 14:03"); sem cópia em `raw/` nem nota no Granola. Todas as falas vêm no nome da Gabrielle; atribuição inferida pelo conteúdo.
- Decidido na reunião: agentes de segurança como foco do início de 2027 (pedido do Saldanha, relatado pela Gabi); F2.2 volta para em andamento; focos do próximo ciclo na ordem priorização e prazos, comparação de caminhos, feedback.
- Três leituras de nome ficam `(unverified)`: "Carol Dav"/"Carol Saldanha", "as minas" (Yasmin) e as frentes que tiraram o foco (LiveStry e LiveAuth).
- Feedbacks pessoais ficam só na página da reunião e na do PDI. Sem issue nova no Linear. O documento da esteira de desenvolvimento não está na wiki.
- Pendente: entrada de Checkpoint e v3 no painel do PDI, e o aviso à Gabi.
- New: `meetings/2026-12-16 PDI Matheus - Gabrielle.md`.
- Updated: `reference/PDI Matheus 2026.md`, `meetings/2026-12-15 PDI Matheus - Gabrielle (prep).md`, `syntheses/Agente revisor de código.md`, `projects/Agente de Revisão de Código.md`, `projects/Agent Flow.md`, `projects/Opta.md`, `people/Gabrielle Ferreira.md`, `people/Thiago Saldanha.md`, `people/Camila Schueler.md`, `index.md`.

## [2026-12-16] ingest | nomes do checkpoint do PDI confirmados
- msilva confirmou as três leituras da transcrição de 16/12: "Carol Dav"/"Carol Saldanha" são a Carolina Bezerra e o Thiago Saldanha; "as minas" é a Yasmin; as frentes que tiraram o foco são o LiveStry e o LiveAuth.
- Marcas `(unverified)` correspondentes retiradas.
- Updated: `meetings/2026-12-16 PDI Matheus - Gabrielle.md`, `projects/Opta.md`, `people/Yasmin Macedo.md`.

## [2026-12-16] refactor | v3 do PDI no painel e no espelho
- Skill `pdi-da-area`, modo `checkpoint`, com o ok de msilva em cada parada (focos, ações, fechamento).
- Painel no claude.ai editado para a v3: três focos (priorizar e cumprir o combinado; entender e comparar antes de construir; feedback direto), 9 ações, selos de 30 dias em F1.1, F1.2, F2.1 e F3.2, rituais por reunião, cadência bimestral, fonte "Gabrielle — checkpoint" e linhas de 16/12 na tabela de origem.
- Banco do painel: status regravado para os novos códigos (F2.1 a F2.3 em andamento, o resto a iniciar) e duas entradas no registro: Checkpoint "Checkpoint de 60 dias (dez/2026)" e Feedback "Discordância guardada".
- Pendente: aviso à Gabi.
- Updated: `reference/PDI Matheus 2026.md`, `meetings/2026-12-16 PDI Matheus - Gabrielle.md`, `meetings/2026-12-15 PDI Matheus - Gabrielle (prep).md`, `index.md`.

## [2026-12-17] refactor | PDI Matheus 2026 passa a espelhar a v3
- Fonte: DM de msilva com Gabrielle no Slack (16/12 e 17/12/2026); sem fonte em `raw/`. O painel da v3 não abriu para o agente (acesso negado), então o espelho é parcial.
- Nova seção "v3 — o que mudou" e aviso de espelho parcial; tabelas dos focos marcadas como v2.
- Nova seção "Registro" com o comparativo de login da Opta de 17/12 (Foco 2), validado pela Gabrielle no mesmo dia.
- Link do painel trocado pelo novo endereço, sem a chave de compartilhamento.
- Updated: `reference/PDI Matheus 2026.md`, `index.md`.

## [2026-12-17] refactor | PDI Matheus 2026 espelha a v3 inteira
- Fonte: o próprio painel (claude.ai, slug `e46d94a6-…`), lido depois do login, com as coleções `registro` (21 entradas) e `status` (9 ações).
- Substitui o espelho parcial da entrada anterior: focos, status, rituais, papel de Gabrielle, checkpoints, feedback do checkpoint de 16/12 e mapa de origem agora vêm do painel.
- Registro resumido no espelho; a entrada de 17/12 (comparativo de login da Opta, F2.1) existe só aqui, ainda não lançada no painel.
- Updated: `reference/PDI Matheus 2026.md`, `index.md`.

## [2026-12-17] refactor | entrada da Opta lançada no Registro do painel do PDI
- Gravada no painel a entrada de 17/12 (Evidência, F2.1): comparativo de login da Opta validado pela Gabrielle.
- O espelho deixa de marcá-la como "só neste espelho".
- Updated: `reference/PDI Matheus 2026.md`.

## [2026-12-17] refactor | entrada da Opta no PDI passa a contar para a F1.3
- Conferido no Slack: o estudo de login da Opta foi enviado também à Yasmin em 17/12, às 11h50.
- Entrada do Registro no painel atualizada (versão 2) com o envio à Yasmin e a ação F1.3.
- Updated: `reference/PDI Matheus 2026.md`.

## [2026-12-17] ingest | prep do Recap da Semana de 2026-12-17
- Prep retrospectivo (janela 2026-12-10 a 2026-12-17) montado de Linear, PRs mergeados e Slack, aprovado por msilva sem ajustes.
- Ficaram de fora a PRO-1535 (anterior à janela), os PRs do second brain de 10/12 (unverified) e a PRO-1904 (PR ainda aberto).
- Created: `meetings/2026-12-17 Recap da Semana (prep).md`. Updated: `index.md`.

## [2026-12-18] ingest | Cloudflare: Build your own vulnerability harness
- Post lido do site (https://blog.cloudflare.com/build-your-own-vulnerability-harness/) em 2026-12-18. Não existe recorte em `raw/`. O gráfico com o detalhamento dos números não pôde ser lido.
- Os pontos principais foram discutidos com msilva antes de gravar. Ele pediu um resumo com cenários de aplicação, e esses cenários entraram na página da fonte como leitura nossa, não como afirmação do post.
- Um cenário fica `(unverified)`: o mesmo erro repetido em muitos repositórios.
- Nada foi decidido. As aplicações ao revisor são material para o roadmap de segurança de 2027.
- New: `sources/Build your own vulnerability harness.md`.
- Updated: `syntheses/Agente revisor de código.md`, `concepts/Agent Harness Template.md`, `concepts/Packaging as skills.md`, `projects/Agent Flow.md`, `index.md`.

## [2026-12-18] ingest | recorte do post da Cloudflare em raw/
- msilva salvou `raw/Clippings/Build your own vulnerability harness.md` (recorte de 2026-12-18). O conteúdo confere com a leitura do site usada no ingest anterior. O gráfico continua sem valores legíveis.
- A página da fonte passa a citar o recorte no lugar de "lido do site".
- Updated: `sources/Build your own vulnerability harness.md`, `index.md`.

## [2026-12-18] refactor | junção do histórico local com o de 17/12
- O envio foi recusado: o remoto tinha 5 commits de 17/12 (cópia da v3 do PDI, entrada da Opta, prep do Recap) e esta pasta tinha 9 commits de 14/12 a 18/12 que nunca foram enviados.
- Com o ok de msilva, `reference/PDI Matheus 2026.md` e a linha dele no `index.md` ficaram com a versão de 17/12. `log.md` guardou as entradas dos dois lados, em ordem de data.
- Ficaram de fora da página do PDI, e foram mostrados a msilva antes do envio: a data da meta de 60 dias (14/02/2027), a nota de que os quinzenais da v2 não têm registro e o link para o prep do checkpoint.
- Updated: `log.md`, `index.md`, `reference/PDI Matheus 2026.md`.

## [2026-12-18] refactor | três itens da versão local de volta ao PDI
- Com o ok de msilva, voltaram à página do PDI: a data da meta de 60 dias no Foco 1 (até 14/02/2027), a nota de que os quinzenais da v2 não têm registro e o link para o prep do checkpoint na entrada de 16/12 do Registro.
- Updated: `reference/PDI Matheus 2026.md`.

## [2026-12-22] ingest | Uber — MCP Gateway (blog de engenharia)
- Read `https://www.uber.com/au/en/blog/designing-mcp-gateway/` (live WebFetch, sem raw local, mesma convenção de `sources/DORA Metrics Guide.md`). Data de publicação e citações vieram do resumo do WebFetch, marcadas como unverified na página.
- Takeaways discutidos com msilva antes de escrever; fan-out aprovado sem ajustes.
- Achado: Registry (controle) separado do Proxy (dados), ferramenta nasce desabilitada e o dono aprova, e três extensões de escala (Omni MCP, response projection, Code Mode). Confirma de fora a separação registro × interfaces do LiveStry; o Code Mode entra como hipótese nova para o problema de trigger.
- New: `sources/Uber - Designing an MCP Gateway.md`.
- Updated: `syntheses/Desenho de um Skills Registry corporativo.md`, `decisions/2026-11-23 Separar no LiveStry o registro das interfaces.md`, `decisions/2026-08-28 Remover list_issues do toolset de chat do A10.md`, `systems/Opta MCP.md`, `syntheses/Mapeamento dos fluxos do n8n.md`, `index.md`.
- Não tocados de propósito: `concepts/Vocabulário do Fluxo Agêntico.md` e `concepts/Agent Harness Template.md` (o artigo não traz termo que o time use).

## [2026-12-22] synthesis | Registro de servidores MCP da Livemode
- Conversa em chat com msilva depois do ingest do artigo da Uber: como aplicar o desenho em escala menor, e como o registro descobre um servidor novo.
- Três opções de descoberta comparadas com fatos lidos nos repositórios (`liveauth`, `liveagents`, `livemode-livestry`); recomendado o cadastro pela skill. msilva apontou que o LiveAuth como central de descoberta aumenta o escopo dele; a recomendação o deixa fora, sem decisão formal.
- New: `syntheses/Registro de servidores MCP da Livemode.md`.
- Updated: `sources/Uber - Designing an MCP Gateway.md`, `syntheses/Desenho de um Skills Registry corporativo.md`, `systems/Opta MCP.md`, `projects/LiveAuth.md`, `index.md`.

## [2026-12-22] synthesis | Estudo para a POC de APIs via MCP
- Pedido de msilva em chat: uma doc para estudar como fazer uma POC, com o objetivo de adicionar e expor APIs via MCP sem ajuste nas APIs existentes. Entregue como página HTML fora do vault (`poc-apis-via-mcp.html`, pasta de documentos do Mac), depois de msilva corrigir o formato: ele queria HTML, não design doc.
- Corrige a página no mesmo dia: gerar ferramenta a partir de API interna deixou de estar fora do desenho. Para API com chave de sistema, a travessia de identidade sai do caminho da POC.
- Fatos lidos no código (`opta-api`, `opta-mcp`, `liveauth`, `liveagents`, `proxy`) e fora (especificação do MCP, ajuda do Claude, issue 1182 de `anthropics/claude-ai-mcp`) registrados na seção nova, com data. Critérios de sucesso e palpite de esforço marcados como proposta minha.
- Updated: `syntheses/Registro de servidores MCP da Livemode.md`, `index.md`.

## [2026-12-22] synthesis | LiveScript como segundo alvo da POC
- msilva, em chat, depois de ler o estudo: a POC deve comparar também uma API que não tem MCP, como o LiveScript. Página HTML do estudo atualizada no mesmo arquivo (fora do vault).
- Lido no `origin/main` do `livemode-roteiros-nextjs` (`90f9e53`): só 2 das 36 rotas aceitam chave de sistema, as de `/api/integrations/*` (PRD-032), com uma chave única para todos os consumidores; 33 pedem login de pessoa. Sem MCP e sem OpenAPI.
- Consequência registrada: chave única, identificador da Matriz como entrada e leitura por `POST` são três pontos que a Opta não testa. A candidata anterior a segunda API (Matriz de Eventos) vira possível terceira.
- Não tocado de propósito: `systems/LiveScript.md`. Os fatos ficaram na synthesis, que agora linka a página; editar a página pediria traduzi-la inteira na mesma passada.
- Updated: `syntheses/Registro de servidores MCP da Livemode.md`, `index.md`.
