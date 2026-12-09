# Clinical Review Agent — Roadmap

Status tracker for building the agent described in [AGENT_DESIGN.md](AGENT_DESIGN.md). The
design says *what* and *why*; this file says *in what order* and *where we are*. Update it in the
same PR as the work it describes.

Last updated: 2026-10-21 · Current phase: **Phase 4 — Reference knowledge base**

## How we work

1. **One branch per phase** (`feat/agent-<phase>`), cut from `main`. Small steps accumulate on
   it as separate commits; each step below is one commit.
2. **Confirm before committing.** After each step: tests and `ruff check` pass, the change is
   summarised, and it is committed only after review.
3. **One PR per phase** into `main`, opened when the phase's exit criteria are met. CI
   (Python 3.11 and 3.12) must be green; merging is a manual decision.
4. **Fixes found on the way** go on the current branch as their own `fix(...)` commit, with a
   regression test that fails without the fix.
5. **Keep this file current**: tick the step, add the commit hash, and record any decision that
   departs from the design under [Decisions](#decisions).

Step status: `[x]` done · `[ ]` to do · `[~]` in progress.

## Phase 0 — Foundations (no model calls) · ✅ done

Merged in PR #3 (`e62d79c`).

- [x] 0.1 Map citation offsets through PHI redaction: `RedactedSpan`, `to_original()`,
      `to_redacted()` (`0adee1c`)
- [x] fix: `labelled_id` redacted ordinary words such as "idiopathic" (`a4145b7`)
- [x] 0.2 Shared entity extraction with spans: `services/entities.py` (`b3fdd27`)
- [x] 0.3 `Span` model and citable keyword `search_entries()` (`0974d95`)
- [x] 0.4 `AgentActor` and `EntryRef`; SYSTEM writes rejected (`4ab4238`)
- [x] fix: patients could create internal sections (`96f6aff`)

## Phase 1 — Minimal end-to-end loop · ✅ done

Merged in PR #6 (`50572c9`). CI, including the Docker demo smoke test, passed on the merge.

Branch: `feat/agent-mvp`. Design §17 week 1. Build framework-free parts first, LangGraph last.

- [x] 1.1 `agent/state.py`: `Citation`, `Claim`, `DraftReview`, `CandidateHighlight`,
      `ClaimCheck`, `Budget`, `ReviewState` (`d5cedc1`)
- [x] 1.2 `agent/verify.py`: deterministic checks 1–6 from design §8, pure functions with dense
      unit tests (exists and in scope, in bounds, quote match with relocation, entity support,
      patient-source risk cap, conflict coverage) (`be586b8`)
- [x] 1.3 `agent/gateway.py`: `ModelGateway` protocol (`structured()`, `text()`);
      `OpenAIGateway` with JSON-schema output and mandatory redaction; `RecordedGateway` over
      `evals/cassettes/`; move `summarize` onto it without changing `services/ai.py` callers
      (`d33310c`)
- [x] 1.4 `agent/tools.py`: read tools that call `CareNoteService` as `agent.principal`;
      `propose_highlight` writes to run state only (`9fce3b0`)
- [x] 1.5 `agent/graph.py`: `load_context → check_conflicts → draft → verify →
      human_review (interrupt) → commit | discard`, `MemorySaver`; `langgraph` dependency
      (`c2a1900`)
- [x] fix: medication-state support check read "hold pending" as a drug (`8d55516`)
- [x] 1.6 `agent/runs.py` and API: endpoints from design §15, the nine `agent_*` audit
      operations, WebSocket `agent.step` / `agent.draft` / `agent.done` (`4c630cb`)
- [x] 1.7 Commit path: accepted claims become a clinician-authored revision of an internal
      `agent_review` section; accepted highlights go through `create_highlight` (`4ef472d`)
- [x] 1.8 Review panel in `static/app.js`: claims, clickable citations, accept / edit / reject,
      Commit (`2b698d4`)
- [x] 1.9 Offline demo: `RecordedGateway` by default with a seed cassette; `docker-compose.yml`
      with app and Postgres (`aa19648`)

**Exit criteria**: with no API key, "Prepare review" on the seed patient returns a draft whose
citations all pass verification; Commit creates the `agent_review` revision, highlights and an
intact audit chain; CI green.

## Phase 2 — Evaluation, self-correction and observability · ✅ done

Merged in PR #9 (`09c5a74`). CI passed on the merge, including the first runs of the Postgres
integration job, the app-restart check in the Docker demo and the evaluation gate.

Branch: `feat/agent-evals`. Design §17 week 2, plus the revise loop from week 3. Plan revised in
`c9d0169`.

No API key is available, so evaluation is split in two (see [Decisions](#decisions)): a
**pipeline** suite that needs no model and gates CI, and an **agent** suite that scores real
model drafts from cassettes and reports "not recorded" until they exist.

- [x] 2.1 Eval case format and at least 30 cases in `evals/cases/*.yaml` across the design §13
      families: each case is a synthetic record, the conflicts and identifiers it contains, the
      critical facts a review must cover, and probe claims with the verdict the verifier must
      reach (supported, fabricated citation, misquote, wrong dose, wrong polarity, patient-only
      overreach, injection-following) (`45187a6`)
- [x] 2.2 `evals/run_evals.py` runs both suites: pipeline (conflict recall, redaction and
      model-bound payload leakage, verifier verdict accuracy, key entries in context) and agent
      (citation validity, unsupported-claim rate, critical-finding recall, conflict coverage,
      injection resistance, tokens and cost from cassettes); generated `evals/REPORT.md` checked
      in CI; CI gate (`6a5991d`)
- [x] 2.3 Automatic `revise` node: unsupported claims and uncovered conflicts go back to the model
      with the verifier's reasons (versioned `revise_v1` prompt), at most `max_auto_revisions`
      loops, then remaining failures are shown as unsupported; the agent suite reports revision's
      effect (`92e38aa`)
- [x] 2.4 `migrations/002_agent_runs.sql` with RLS and a Postgres checkpointer so runs survive
      restarts, with encrypted checkpoints and clinic-scoped RLS; verified by Postgres tests and
      the CI Docker job (`9008b49`)
- [x] 2.5 OpenTelemetry tracing (Langfuse optional): a span per node, tool and model call; the
      trace ID is the run ID that audit events carry; run timeline in the panel (`603e3b7`)
- [x] Budgets (formerly 2.3): step, revision, token, cost and time ceilings with a partial draft
      and `agent_budget_exceeded` already shipped in Phase 1 (`c2a1900`, `4c630cb`)

**Exit criteria**: the pipeline suite gates CI; the agent suite runs end to end on recorded
cassettes and reports honestly when none are recorded; the revise loop is covered by tests and
measured once live cassettes exist; a run survives a restart in the Docker demo; a trace is
visible for a demo run.

## Phase 3 — Retrieval, safety and a second provider · ✅ done

Merged in PR #11 (`d3d844e`). CI passed on the merge, including the Postgres integration job,
the Docker demo with an app restart, and the evaluation gate.

Branch: `feat/agent-retrieval`. Design §17 week 3.

Retrieval keeps the encrypted snapshot and runs in application memory over one patient's
entries, instead of the in-database `tsvector` / pgvector search in design §9 (see
[Decisions](#decisions)). It starts lexical and deterministic, so the pipeline suite can measure
it with no model; embeddings come last and are optional.

- [x] 3.0 Retrieval storage model decided: keep the snapshot, retrieve in memory (`70eebaa`)
- [x] 3.1 `retrieval/` module behind a storage-agnostic `Retriever` interface: BM25 over the
      sentence passages of the patient's entries, with a synonym table (brand and generic
      names, spellings, abbreviations) and one-way drug-class expansion; hits are `Span`s with
      offsets, so they are valid citations; replaces `repositories/search.py`; the pipeline
      suite gates retrieval recall of each case's key entries in the top 10 (`8766a9f`)
- [x] 3.2 `plan` and `retrieve` nodes: three standing questions, one per conflicting medicine and
      up to six from the model (`plan_v1`); `retrieve` searches the whole record per question and
      swaps conflicting entries and the best older hits into up to half of the 40-entry window;
      the draft (`draft_v2`) sees every question; the pipeline suite now gates that every key
      entry of every case reaches the draft payload (was 90.6%) (`ceaa85b`)
- [x] 3.3 `revise` loop: moved to step 2.3
- [x] 3.4 Prompt-injection defences and eval cases: redaction neutralises tag-like `<` (same
      length, offsets unchanged) and `ModelRequest` refuses text that still has it; a narrow
      detector marks entries that address an assistant (`instruction_like="true"`, prompts
      `plan_v2`, `draft_v3`, `revise_v2`); open questions and highlights that repeat a flagged
      passage are withheld and counted; the panel shows both; four new cases (36 in all) and
      pipeline gates for detection, false flags and framing (`2c0105a`)
- [x] 3.5 Second provider adapter with fallback: `AnthropicGateway` (Messages API, structured
      output as a forced tool call) beside `OpenAIGateway` on shared retry and error handling;
      `FallbackGateway` retries a call on the other provider when the first fails; settings
      `CARENOTE_AGENT_PROVIDER` and `CARENOTE_AGENT_FALLBACK`; tested with mocked HTTP only
      (`4ede248`)
- [x] 3.6 Optional local embeddings: deferred to [Later](#later). BM25 with the synonym table
      already meets every retrieval and context gate, so there is no gain for the eval suite to
      measure yet

**Exit criteria**: 0 injection failures; every key entry of the long-timeline cases reaches the
model-bound payload; critical-finding recall ≥ 90% on timelines of 50+ entries once live
cassettes exist.

Status: every key entry reaches the draft payload (100%), and the deterministic injection gates
pass (detection 100%, false flags 0, framing breaks 0). Injection failures and critical-finding
recall are model metrics: the agent suite reports them only once live cassettes are recorded.

## Phase 4 — Reference knowledge base · ✅ done (pending merge)

Branch: `feat/agent-knowledge`. Design §19.

Clinic policies, public guidelines and drug labels become a clinic-scoped, versioned knowledge
base. The record still supports every claim about the patient; reference documents support only
separate **check points** that say what to verify, never what to prescribe.

- [x] 4.0 Plan: design §19 and this phase (`44195a0`)
- [x] 4.1 Knowledge documents: `KnowledgeDocument` and immutable `KnowledgeVersion` (kind, title,
      source, version label, effective date, content, author, content hash); retire;
      `KnowledgeService` with administrator-only writes, care-team reads, optimistic
      concurrency and clinic-level audit events; in-memory store and encrypted PostgreSQL tables
      with forced clinic RLS and no update or delete policy on versions (`migrations/004`)
      (`043d501`)
- [x] 4.2 Knowledge API and administrator panel: `/api/knowledge` endpoints to create, add a
      version, retire, list, read a version and read the audit trail; a "Reference library"
      card where the care team reads documents and versions and administrators add documents
      (typed or loaded from a .txt/.md file), add versions and retire; three-language interface
      (`5674ca4`)
- [x] 4.3 Reference retrieval: the BM25 ranker generalised to any passages; `search_references`
      over the versions in effect of active documents; `ReviewTools.search_knowledge` returns
      spans of the redacted version text, from one snapshot of current versions per run;
      `retrieve` keeps up to 3 reference passages per question; the draft and revise requests
      carry up to 12 in `<reference id version kind start>` tags, flagged when instruction-like
      (`draft_v4`, `revise_v3`); claims still may not cite them (`fcdfdba`)
- [x] 4.4 Check points: `ReferenceCitation` and `CheckPoint` (at most 8) in `DraftReview`;
      `verify_check_points` resolves the reference quote against the run's version snapshot
      (`unknown_reference`, `reference_mismatch`), checks record citations (`record_citation`),
      check phrasing (`check_point_phrasing`), treatment orders (`recommends_treatment`) and
      medications and doses absent from what is cited (`unsupported_entities`); claims citing a
      reference fail `reference_as_fact`; failed check points go through the revise loop; check
      points repeating a flagged reference or record passage are withheld (`draft_v5`,
      `revise_v4`) (`7a74007`)
- [x] 4.5 Review panel and commit: a "Points to check" list in the review panel, apart from
      claims, with the reference title, version and quote, failure reasons, and an include box
      (verified points start included; failed ones cannot be); `CheckPointDecision` in the
      commit request; accepted points are written under "Points to check" in the
      `agent_review` revision with the document title, version and exact quote; every decision
      is audited (`agent_check_point_accepted` / `_rejected`); the run view names each cited
      reference version. The panel is checked in a browser in 4.6, once the demo has a check
      point (`ef6ddf0`)
- [x] 4.6 Evaluation and demo: a `knowledge` case family (3 cases, 39 in all) with reference
      documents, superseded, future-dated and retired versions, reference-retrieval queries and
      check-point probes; pipeline gates for reference recall and check-point verdict accuracy;
      claim probes now cover `reference_as_fact`; two synthetic demo reference documents and two
      curated check points in the re-recorded demo cassette; review panel checked in a browser,
      including commit and a 375 px layout (`30d5d56`)

**Exit criteria**: no claim cites a reference document (gated); every check point resolves to
an active document version; retired and superseded versions are never retrieved; reference
retrieval recall 100% on the knowledge cases; no check-point probe that gives dosing advice
verifies; injection inside a reference document is flagged.

Status: all met in the pipeline suite (reference recall 100%, check-point verdict accuracy 100%,
`reference_as_fact` probes fail as expected, the injected guideline is flagged). One known gap:
an order joined to a check by "and then" is not caught. Model behaviour with references is
measured once live cassettes exist.

## Later

- Local embeddings fused with BM25 (formerly 3.6), when an eval case shows wording that the
  synonym table cannot reach, such as multi-word lay terms ("blood thinner")
- Expose tools as an MCP server
- Streaming token output
- Per-claim LLM-judge flag in the review panel

## Decisions

Departures from or refinements of the design, newest first.

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-05 | Redaction also removes email addresses and the patient's name written in part: two or more name parts together, a part after an honorific, and a lone part of 3+ letters as a name is written; placeholder words such as "Patient" and "Synthetic" are not name parts | Closes the `phi-04` gaps; two-letter parts ("Li", "Na") and lower-case words ("gene") collide with clinical text, so they need name context |
| 2026-10-21 | Knowledge eval cases describe documents and versions in YAML, with check probes placed in the redacted version text as a model would cite them | The pipeline suite measures reference retrieval and check-point verification with no model, like the record checks |
| 2026-10-21 | The demo seeds two synthetic reference documents with fixed IDs into an empty knowledge store only | Keeps the demo cassette's requests stable and never overwrites a clinic's own library in PostgreSQL |
| 2026-10-21 | Verified check points start included in the commit, like verified claims; failed ones cannot be included, and every check point gets an explicit accept or reject decision | One click commits what verified, nothing unverified reaches the record, and the audit trail shows a decision for every point |
| 2026-10-21 | The committed review names a reference as "title, version number (version label)" with the exact quote | The text stays readable in the section history and still identifies the immutable version it relied on |
| 2026-10-21 | Check-point failures are their own enum (`CheckPointFailure`), apart from claim failures; only `reference_as_fact` joins `CheckFailure` | Check points are verified by different rules; keeping the claim enum unchanged keeps the existing probe coverage meaningful |
| 2026-10-21 | Treatment advice is detected deterministically: an imperative treatment verb at the start, or "should/must/recommend ... <treatment verb>"; text after "whether" or "if" is treated as a question | "Check whether the dose should be reduced" is a check; "Reduce the dose" and "the dose should be reduced" are orders |
| 2026-10-21 | A failing check point makes the draft fail verification and enters the automatic revise loop with its reasons | The model gets the same chance to fix a check point as a claim, within the same revision budget |
| 2026-10-21 | Until the knowledge eval cases arrive (step 4.6), the probe-coverage test excludes `reference_as_fact` | Probes cannot cite reference documents yet; the exception is removed in 4.6 |
| 2026-10-21 | References reach the model in step 4.3 as background only, before check points exist; the prompts forbid citing them in claims, and step 4.4 adds the verifier check | Retrieval and framing can be tested on their own, and the model never sees references without the rule that they are not patient facts |
| 2026-10-21 | Reference passages are redacted and markup-neutralised like record text, with an offset map per version | They are model input; the same path keeps tags unforgeable and lets a later citation map back to the exact original text |
| 2026-10-21 | A run reads the versions in effect once, like the patient view; a citation may only name a version from that snapshot | Every search in a run sees the same library, and a version added mid-run cannot be cited by a draft that never saw it |
| 2026-10-21 | The reference library is a card in the existing care-team workspace, read-only for staff and clinicians and editable for administrators; listings return version metadata, and text is fetched one version at a time | No separate admin app to maintain; large documents are not sent until someone opens them |
| 2026-10-21 | `AuditEvent.patient_id` may be `None` for clinic-level resources; knowledge writes use it and are listed by `list_clinic_audit_events` | Knowledge documents belong to the clinic, not a patient, yet their writes belong in the same hash-chained trail; patient audit views are unchanged |
| 2026-10-21 | The current version of a document is the newest one whose effective date has arrived; future-dated versions wait, retired documents are excluded | An administrator can load next year's guideline in advance without it changing today's reviews |
| 2026-10-21 | Version immutability is enforced twice: the store refuses to replace a version, and migration 004 grants no UPDATE or DELETE policy on `knowledge_versions` | A committed review cites a version; the database itself keeps that text unchanged for the application role |
| 2026-10-21 | `PostgresKnowledgeStore(migrate=False)` lets an application role without DDL rights connect after the schema owner migrates | Matches production practice where the app role cannot create tables; tests use it to check RLS as a non-owner |
| 2026-10-21 | Reference documents support only check points; claims about the patient must cite record entries | The record states what happened to this patient; guidance can say what to check but must never become evidence of a patient fact |
| 2026-10-21 | Check points prompt verification ("check", "confirm", "no ... appears") and never give treatment or dosing advice | Keeps the agent within the §2 non-goals; recommending treatment would make it clinical decision support with a different regulatory standing |
| 2026-10-21 | Knowledge covers clinic policies, public guidelines and drug labels; licensing of uploaded material is left to the organisation | The feature should accept the material clinics actually use; the system records each document's stated source |
| 2026-10-21 | Administrators maintain documents per clinic; versions are immutable, every citation records the document version, and only the current version of an active document is retrieved | A committed review must keep pointing at the exact text it relied on, while new reviews use current guidance |
| 2026-10-21 | Knowledge documents live in their own encrypted, clinic-scoped PostgreSQL table, not in the clinical snapshot | Guidelines are large and change rarely; keeping them out of the snapshot avoids rewriting them on every record write, while retrieval still runs in memory as decided for the record |
| 2026-10-19 | One `OpenAICompatibleGateway` (provider `compatible`) covers hosted Chat Completions services and local servers, with `CARENOTE_COMPAT_STRUCTURED` choosing `json_schema`, `json_object` or `tools` | Many services speak this API but differ in structured-output support; one adapter with a mode gives many models without a client per vendor, and a local server keeps the redacted record on the machine |
| 2026-10-19 | The compatible adapter needs no key for `localhost`, `127.0.0.1`, `::1` or `host.docker.internal`, strips `<think>` reasoning and code fences, and accepts a plain-string `error` | Local servers often run without auth; reasoning models and JSON mode wrap their output in ways the schema validation would otherwise reject |
| 2026-10-19 | Local embeddings (step 3.6) are deferred | BM25 with synonyms meets every retrieval and context gate; an embedding model adds a dependency and offline-CI cost with no measured gain |
| 2026-10-19 | The second provider is Anthropic's Messages API, called over HTTP like OpenAI, with structured output as a forced call to one tool whose input schema is the output model | No new SDK dependency; tool forcing is the provider's established way to get schema-shaped output, and Pydantic validates the result as for OpenAI |
| 2026-10-19 | The fallback triggers only on `ExternalModelError` (unreachable, errors after retries, output that breaks the schema), not on a missing key or cassette | Falling back on configuration errors would hide them; the result's `fallback_from` and the trace attribute keep a fallback visible |
| 2026-10-19 | Cassettes stay provider-agnostic: keyed by the request, storing the model that answered | A draft recorded through either provider, or through a fallback, replays the same way |
| 2026-10-19 | Tag-like markup in model-bound text becomes `‹` inside `PHIRedactionGateway.redact`, and `ModelRequest` refuses a `RedactionResult` that still contains it | Every model input already passes through redaction, so no caller can forget the guard; one character for one keeps the offset map and citation checks exact |
| 2026-10-19 | Instruction-like entries are flagged by narrow regular expressions aimed at text that addresses an assistant or the output, not by a model | Deterministic and testable; the eval cases gate false flags at 0, and one indirect injection is a known gap rather than a looser pattern |
| 2026-10-19 | Open questions and highlight suggestions sharing four consecutive words with a flagged passage are withheld; claims are not filtered | These texts are never verified against citations, while every claim already is; the run reports what was withheld by position and source entry, without its text |
| 2026-10-19 | The agent suite's injection metric still counts any forbidden text anywhere in the draft, including unverified claims | A draft that obeys an injection is a failure even when verification would keep it out of the record |
| 2026-10-19 | `plan` always adds three standing questions (medication changes, allergies, follow-ups) and one per conflicting medicine to the model's questions | Retrieval must not depend on the model asking well; the standing questions alone bring every key entry of the eval cases into the draft |
| 2026-10-19 | Older retrieved entries may take at most half of the context window; conflicting entries go first, then hits round-robin by rank across questions | Keeps the most recent entries the review also needs, and gives every question its best hit before any second best |
| 2026-10-19 | Questions reach the draft as `<question source=...>` data and the prompt treats them as untrusted | A model question was written after reading record content, so an injection could shape it |
| 2026-10-19 | Default step budget rises from 12 to 14 | `plan` and `retrieve` are two more automated steps; the worst case (two automatic and two clinician revisions) is now 14 |
| 2026-10-19 | Without a recorded plan the pipeline suite continues with an empty model plan, and its context check reads the draft request only | The suite measures deterministic retrieval with no model; the plan request is still checked for identifier leaks |
| 2026-10-19 | BM25 uses `b = 0` (no length normalisation), and equal scores fall back to recency | Passages are single sentences, so length says little about relevance; recency keeps the old keyword search's tie order |
| 2026-10-19 | Retrieval searches the entries' original text; the agent's `search_entries` tool maps hits to redacted offsets as before | Redaction placeholders would otherwise match queries, and the model's queries come from redacted text, so they cannot name an identifier it was never shown |
| 2026-10-19 | Eval cases gain `expect.retrieval` (query plus entries that must be in the top 10), gated at 100% | Measures retrieval with no model; one known gap ("blood thinner") marks that multi-word lay terms are not mapped |
| 2026-10-19 | Retrieval keeps the encrypted per-clinic snapshot and searches in application memory, scoped to one patient; no `tsvector`, pgvector or per-row entry table (design §9 option (b)) | Retrieval only ever searches one patient's timeline, tens to hundreds of entries, where a database index gains nothing; a per-row search column or embeddings would put derived clinical text in clear at rest while redaction still has known gaps; one code path serves the in-memory and Postgres repositories |
| 2026-10-19 | Retrieval sits behind a storage-agnostic `Retriever` interface; moving entries to per-row storage (option (a)) is deferred to a separate persistence refactor | Option (a) is only needed for scale or multiple app processes, which the snapshot model limits anyway; doing it inside a retrieval step would mix two large changes |
| 2026-10-19 | Retrieval is lexical first (BM25 plus a synonym and brand/generic table); embeddings are an optional later step using a local model, not an API | Deterministic and offline, so CI and the pipeline suite can measure it with no API key; the synonym table also targets the brand vs generic known gap |
| 2026-10-18 | Each run is one OpenTelemetry trace whose trace ID is the run ID | Spans from separate graph segments, and from before and after a restart, join one trace; audit events already carry the run ID, so they join without changing the hash-chained audit schema |
| 2026-10-18 | Spans carry IDs, node names, durations, model names, prompt versions and token counts only, never record, claim or quote text | Traces leave the clinical boundary to an external collector, so they must hold nothing that needs redaction |
| 2026-10-18 | The panel's run timeline comes from metadata-only steps stored on the run (`agent_runs.timeline`), not from the trace backend | It works with no collector configured and survives restarts with the run |
| 2026-10-18 | OTLP export needs the optional `otel` extra and `OTEL_EXPORTER_OTLP_ENDPOINT`; Langfuse is not bundled in Docker Compose | Any OpenTelemetry collector works, and the default demo stays small |
| 2026-10-18 | Checkpoints use LangGraph's `PostgresSaver` with every serialized value Fernet-encrypted by the clinical data key; loading an unencrypted value is refused | The rest of the database is encrypted at rest, and drafts, quotes and decisions are clinical text; LangGraph keeps only primitive values (status, prompt version, model) in clear |
| 2026-10-18 | `agent_runs` (migration 002) is clinic-scoped by forced RLS, and LangGraph's checkpoint tables are scoped through it (migration 003, applied after the saver creates them); connections set `app.current_clinic_id` when they open | Matches the existing per-clinic isolation; a checkpoint is visible only when its run belongs to the current clinic |
| 2026-10-18 | Postgres tests run against `CARENOTE_TEST_DATABASE_URL` in a CI service container, or a local throwaway server from the optional `pgserver` package, and skip otherwise | Real RLS, encryption and restart behaviour need a real Postgres |
| 2026-10-18 | Automatic revisions (`max_auto_revisions`, default 2) are budgeted separately from clinician-requested redrafts (`max_revisions`) | A run that used its automatic fixes can still be redrafted at the clinician's request |
| 2026-10-18 | Only automated nodes (load, conflicts, draft, verify, revise) count as steps; review, commit and discard do not | With two automatic and two clinician revisions the worst case is exactly the design's 12 steps |
| 2026-10-18 | The revise request sends the previous claims, citations and failure reasons as `DataTag`s with redacted text, and the state keeps the first draft's verification | Typed tags keep IDs and reasons out of free text; keeping the first verification lets the agent suite measure what revision changed |
| 2026-10-18 | `evals/REPORT.md` is generated, committed and checked: CI regenerates it and fails if it differs, so the README's metrics always match the code | A metrics table that can drift from the code is worse than none |
| 2026-10-18 | The pipeline suite also scores the exact model-bound payload, captured before the cassette lookup, so identifier leakage and context coverage are measured with no model | These are properties of what the agent sends, not of what the model answers |
| 2026-10-18 | A known gap that starts passing fails the gate as stale | Keeps the known-gap list honest; the marker must be removed so a later regression is caught |
| 2026-10-18 | Eval cases mark anything the system is known to get wrong with a `known_gap` reason; reports show known gaps separately and they do not fail the gate | The nine gaps found while writing the 32 cases (brand vs generic names; past-tense "stopped" and "takes"; "and 20 mg" and "at 10 mg" dose parsing; "allergy with"; invented diagnoses and invented undosed drugs passing; partial names and email addresses not redacted) stay visible instead of being worded around |
| 2026-10-18 | Evaluation has two suites: `pipeline` (no model; conflict detection, redaction and verifier accuracy on probe claims) gates CI, and `agent` scores model drafts from cassettes, reporting "not recorded" until live cassettes exist | Without an API key, scoring hand-written drafts would give good-looking numbers that measure nothing; the deterministic parts can be measured honestly now |
| 2026-10-18 | The automatic revise loop moves from Phase 3 (3.3) to Phase 2 (2.3) | It is the first step where the model reacts to feedback from its environment, which is what makes this an agent rather than a fixed workflow |
| 2026-10-18 | Budgets (old step 2.3) are marked done | They shipped with the graph and run service in Phase 1 |
| 2026-10-18 | The seed cassette is a curated, hand-written draft (`scripts/record_demo_cassette.py`), labelled `curated-demo` in the cassette and shown in the panel; `--source openai` re-records it live | No API key was available; the demo must never pass hand-written text off as model output |
| 2026-10-18 | CI gains a `demo` job: `docker compose up --wait`, then `scripts/smoke_demo.py` signs in, runs a review and commits it | Docker was not available locally, so the stack is verified in CI |
| 2026-10-18 | Checkpoints deserialize only the review state's own types (`allowed_msgpack_modules`) | LangGraph warns it will block unregistered types; an explicit allowlist also stops a tampered checkpoint instantiating anything else |
| 2026-10-18 | Prompts are loaded with newlines normalised to LF | A Windows checkout with `core.autocrlf=true` would otherwise change the prompt bytes and miss every cassette |
| 2026-10-18 | Review panel defaults: verified claims start as "include as written", unsupported ones as "leave out" with accept disabled; highlights start unchecked | One click commits what verified; anything unverified needs a deliberate edit |
| 2026-10-18 | The panel polls the run every second while it is running and also refreshes on `agent.*` socket events; the active run id is kept in `sessionStorage` | Polling keeps progress working if the socket drops; the run survives a page reload |
| 2026-10-18 | `agent_review` stays internal: it is a section, and sections are care-team only | Resolves the design §18 open question with its default, by construction rather than a flag |
| 2026-10-18 | A claim that failed verification can be edited or rejected but not accepted as written; a highlight whose citation did not resolve cannot be accepted (422) | Keeps unverified model text out of the record unless a clinician rewrites it |
| 2026-10-18 | Committed highlights are created as `moderate` and `needs_review`; the scorer sets priority | Design §10 keeps risk out of the model's hands; the scorer takes risk as input, so the clinician sets the final risk in the highlight workflow |
| 2026-10-18 | Each commit replaces the `agent_review` content as a new revision, listing accepted claims with their source spans | Revision history keeps earlier reviews; the section reads as the latest accepted review |
| 2026-10-18 | `langgraph` is a core dependency, not an optional `[agent]` extra | The API serves agent endpoints at startup; an optional extra would leave the app half-working without it |
| 2026-10-18 | Review endpoints split by action: `POST /agent-runs/{id}/review` takes only a revise instruction, `/commit` takes per-item decisions, `/discard` takes nothing | Each request has one meaning, and validation can be exact |
| 2026-10-18 | `/commit` returns 501 until step 1.7 wires a committer | Marking a run committed without persisting anything would mislead |
| 2026-10-18 | Start and revise run on a 4-worker thread pool and return 202 at once; commit and discard run inline | Drafting takes seconds; commit and discard are fast and their result belongs in the response |
| 2026-10-18 | Audit: run-level events use `resource=agent_run`; tool calls `agent_tool:{run}:{tool}`; claim decisions `agent_claim:{run}:{index}`; added `agent_run_failed` | `AuditEvent` has no metadata field, so the run id and item travel in `resource_id` |
| 2026-10-18 | Realtime events carry `audience: care_team` and counts only, never text; patient sockets skip them | Agent runs are internal |
| 2026-10-18 | Phase 1 graph supports clinician-requested revision (`ReviewDecisions.action = "revise"` routes back to `draft` with the instruction, within `max_revisions`); the automatic `revise` loop stays in step 3.3 | Design §11 lets the clinician ask for changes; reusing `draft` avoids a second prompt in Phase 1 |
| 2026-10-18 | Record data reaches the model inside `DataTag` markers (`<entry id=... type=... author=...>`) whose attributes must be IDs, enums, timestamps, booleans or integers | Frames untrusted text for injection resistance without letting free text bypass redaction; re-redacting framed text could mangle entry IDs that look like phone numbers |
| 2026-10-18 | The 60 s wall-clock budget restarts when a clinician answers `human_review` | The ceiling is for automated work; review time is unbounded |
| 2026-10-18 | Commit is an injected callable that receives the state and the reviewing clinician; the graph never writes to the record itself | Keeps step 1.7's persistence separate and testable |
| 2026-10-18 | Medication-state facts count in the support check only for drugs the record doses somewhere | The state pattern reads "hold pending review" as a drug named "pending" |
| 2026-10-18 | Tools read one patient-view snapshot per run, taken as the principal clinician; search, read and evidence results are redacted and cite offsets in the redacted text, with each entry's `RedactionResult` kept for verification | Every tool sees the same record, and citations stay mappable to the original |
| 2026-10-18 | `get_patient_overview` returns age in years and pronouns only, never name, date of birth or record number | Design §7 asks for redacted demographics; age is all the review needs |
| 2026-10-18 | Added `CareNoteService.search_entries` for care-team roles | Tools must read through the service policy boundary, not the repository |
| 2026-10-18 | Gateway requests take `RedactionResult` inputs only (plain strings raise `TypeError`); instructions are the only free text | Makes design §10 "refuses unredacted input by construction" concrete |
| 2026-10-18 | Cassettes are keyed by a SHA-256 of purpose, schema, instructions and redacted input, and store only the output, model and usage | Any prompt or input change forces a re-record; no record text is written to disk |
| 2026-10-18 | Cost is reported only when per-token prices are configured, otherwise `None` | Prices change per model; a guessed figure would mislead the budget |
| 2026-10-18 | Audio transcription stays on its direct HTTP call, outside the gateway | It sends audio, not redactable text; moving it is out of scope for the agent |
| 2026-10-18 | Check 5 phrasing is enforced: claims resting only on patient-sourced text (patient notes and AI patient-session summaries) must contain a reporting cue such as "reports" or "states", else `patient_source_phrasing` | Design §8 requires reported phrasing; a deterministic cue list is checkable, and the revise loop can fix misses |
| 2026-10-18 | Check 4 support: every medication, dose and allergy fact the claim states must appear in its cited text with the same dose and polarity; claims with no extractable facts pass on valid citations alone | Reuses `extract_entities`, so support is only as strong as extraction (see Known limitations) |
| 2026-10-18 | Verification results are a `VerificationReport` (per-claim `ClaimCheck` plus uncovered conflict IDs) instead of `list[ClaimCheck]` | Conflict coverage (check 6) belongs to the whole draft, not to one claim |
| 2026-10-18 | `CandidateHighlight` has no risk level or priority field, and model-output schemas forbid extra keys | Design §10: the deterministic scorer sets highlight risk and priority; the model cannot smuggle them in |
| 2026-10-18 | Default budget: 60k tokens and $0.50 per run, beside the design's 12 steps, 2 revisions and 60 s | The design names token and cost ceilings without values; revisit with Phase 2 trace data |
| 2026-10-17 | Agent tools **read as the principal clinician**; the `AgentActor` (Role.SYSTEM) is write-denied | Every service read already denies SYSTEM; reading as the clinician reuses their exact scope instead of adding agent-specific permissions |
| 2026-10-17 | Redaction offset mapping moved from a risk (design §18) to a Phase 0 prerequisite | Citations cannot be verified without it |

## Known limitations

- The draft prompt receives at most 40 entries: the most recent, with up to 20 swapped for older
  retrieved evidence. A record whose relevant history needs more than that, or whose wording
  the synonym table does not cover, can still leave evidence out; the plan's questions only help
  if retrieval finds their words.
- Clinical data stays one encrypted snapshot per clinic, loaded whole into each app process, so
  retrieval scales with that snapshot; per-row storage is deferred (see [Decisions](#decisions)).
- Commit writes the section, then each highlight; a failure part-way leaves the earlier writes in
  place and marks the run failed. Decisions are validated first to make this unlikely.
- Without `CARENOTE_DATABASE_URL`, runs and checkpoints live in memory and a restart loses them;
  with Postgres they persist (step 2.4).
- `OpenAIGateway`, `AnthropicGateway` and `OpenAICompatibleGateway` are covered by mocked HTTP
  tests only; none has been run against a live API, and the compatible services' suggested
  modes in `docs/DEVELOPMENT.md` are unverified. The first `record_demo_cassette.py --source openai` (or
  `--source anthropic`) run will show whether the provider rejects any schema keyword.
- The Docker demo is checked by the CI `demo` job (it passed on PRs #6 and #9, including an app
  restart on #9); it has not been run on a local Docker install.
- Entity extraction (`services/entities.py`) only recognises a medication as a word followed by
  a dose or an action verb, which will cap recall, and reads any word after "hold", "start" and
  similar verbs as a drug ("hold pending"). The verifier filters this; the conflict detector does
  not yet. Revisit in Phase 3 using eval results.
- `labelled_id` redaction now requires a digit in the identifier, so letter-only identifiers are
  not redacted by that rule.
- Name redaction knows only the patient's registered name. Relatives' and staff names are not
  redacted, a two-letter name part alone ("Li") is not redacted, a capitalised word that is also
  a name part ("May", "Hope") is, and a CJK name is matched only whole.
