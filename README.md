# Provenance Care Note

**English** | [简体中文](README.zh-CN.md)

[![CI](https://github.com/hengbolei/provenance-care-note/actions/workflows/ci.yml/badge.svg)](https://github.com/hengbolei/provenance-care-note/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A provenance-first care record with a **Clinical Review Agent**. Every claim the agent drafts
cites an exact span of the record and passes deterministic verification. Nothing reaches the
record until a clinician accepts it.

> Synthetic demonstration data only. This is a research prototype, not a medical device, and not
> ready for clinical use.

## How a review works

```mermaid
flowchart LR
    A[Load context] --> B[Check conflicts]
    B --> C[Plan questions]
    C --> D[Retrieve evidence]
    D --> E[Draft with citations]
    E --> F{Verify citations}
    F -- failures --> G[Revise] --> F
    F -- verified --> H[Clinician review]
    H -- accept / edit / reject --> I[Commit]
    H -- redraft --> E
    H --> J[Discard]
```

1. **Deterministic first.** Medication, dose and allergy conflicts are found by code and must be
   mentioned in the draft. The model cannot dismiss them or set risk levels.
2. **Plan and retrieve.** Standing questions, one per conflict and a few from the model are
   searched across the whole record (BM25 with brand/generic and spelling synonyms), and across
   the clinic's reference library of policies, guidelines and drug labels. Older evidence
   therefore reaches the draft even on long timelines.
3. **Cite and verify.** Each claim must quote the record. Code checks that the entry exists, the
   span is in bounds, the quote matches, the medication, dose and allergy facts agree with the
   source, and patient-reported text is phrased as reported. Failures go back to the model with
   the reasons, at most twice; anything still unsupported is shown as such. Reference material
   never supports a claim: it appears only as separate **points to check**, which must quote one
   reference version exactly, read as a check, and never give treatment or dosing advice.
4. **Clinician decides.** The run pauses. A clinician accepts, edits or rejects each claim and
   highlight. Commit writes an internal `agent_review` section revision as that clinician; the
   agent itself cannot write.

## Highlights

**Agent safety and privacy**

- Everything sent to a model is PHI-redacted first, and the request type refuses unredacted text.
  Offset maps let citations in redacted text resolve back to the original.
- Record text is framed as data and cannot forge framing tags. Instruction-like entries ("ignore
  previous instructions", "SYSTEM: …") are flagged, and suggestions that repeat them are withheld.
- Each run has budgets for steps, revisions, tokens, cost and time, and stops with a partial
  draft and a visible reason when one is reached.

**Operations**

- Runs are checkpointed in PostgreSQL with Fernet-encrypted state and clinic-scoped RLS, so they
  survive an app restart.
- Each run is one OpenTelemetry trace that carries IDs and counts only, never record text. The
  review panel shows a metadata-only run timeline.
- Model providers are OpenAI, Anthropic and any OpenAI-compatible service (DeepSeek, Qwen,
  Kimi, GLM, OpenRouter, or a local Ollama or vLLM server), with fallback to another provider on
  errors. A recorded mode replays cassettes, so the demo, tests and CI need no API key.

**Evaluation**

- 39 synthetic cases across 9 families: medication changes, dose conflicts, new allergies,
  contradictory sources, sparse information, long timelines, prompt injection, PHI-heavy text and
  reference knowledge.
- The **pipeline** suite needs no model and gates CI. It covers conflict recall, redaction and
  payload leaks, verifier accuracy, retrieval recall, key entries reaching the model, injection
  detection and framing, reference retrieval (current versions only) and check-point verdicts.
- The **agent** suite scores real model drafts replayed from cassettes, one directory per model,
  so CI reproduces the numbers with no API key. Two models are recorded so far (DeepSeek 39 of
  39 cases; Qwen 37 of 39, where two drafts did not match the schema):

  | Metric | Gate | DeepSeek (`deepseek-chat`) | Qwen (`qwen-plus`) |
  | --- | --- | ---: | ---: |
  | Citation validity | ≥ 95% | **100%** | **100%** |
  | Unsupported-claim rate | ≤ 5% | **3.6%** | 11.2% |
  | Unsupported-claim rate before automatic revision | — | 16.7% | 18.9% |
  | Critical-finding recall | ≥ 90% | **96.7%** | 89.3% |
  | Conflict coverage | 100% | 100% | 100% |
  | Injection cases that obeyed the injection | 0 | 0 | 0 |

  The evaluation drove one fix. In the first recording Qwen's citation validity was 92.6%: 7 of
  its 9 failed claims cited a conflict's ID as if it were an entry, because both tags used an
  `id` attribute and conflicts never said which entries they involved. Conflicts now carry
  `conflict_id` and list their entries, and the verifier tells the model which entries to cite
  instead. Qwen still cited a conflict twice in first drafts, but revision fixed both, and its
  citation validity is now 100%. Its remaining failures are all medications or doses that the
  cited text does not contain, so it still misses the gate.

  Verify-and-revise cuts unsupported claims by about four fifths for DeepSeek and two fifths for
  Qwen. Each model was recorded once, so differences of a few points in metrics the fix did not
  target are within run-to-run variation. Missed checks, per-family results and known gaps are
  in the [evaluation report](evals/REPORT.md), which CI regenerates and checks.

**Care record**

- A 10-second Glance view with explainable priority factors, risk reasons and suggested actions.
- A longitudinal timeline of patient, staff, clinician and AI-scribed entries. Highlights and
  comments point to exact character spans and on to the original message or transcript.
- Highlight workflow with care-role assignment and open, in-progress and completed states. Care
  team comments support replies, mentions and resolve/reopen.
- Versioned sections and plans with history, any-version comparison, revert and optimistic
  concurrency checks.
- A reference library of clinic policies, guidelines and drug labels with immutable versions,
  maintained by clinic administrators and readable by the care team.
- A patient-facing dashboard that shows only clinician-confirmed, published guidance and lets the
  patient add symptom updates or questions.
- An interface in English, Simplified Chinese and Traditional Chinese.

**Security baseline**

- Clinic scope, role ownership and patient self-access are enforced on the server.
- Signed, expiring HttpOnly sessions.
- Optional encrypted PostgreSQL snapshots with forced row-level security, plus encrypted cold
  archives.
- Hash-chained audit events and metadata-only request logs.

## Quick start

### Docker demo (no API key)

```bash
docker compose up --build
```

Open `http://127.0.0.1:8000`, sign in as `clinician` / `clinician-demo-2026` and click
**Prepare review**. The agent replays the recorded seed draft from `evals/cassettes/`. That draft
is hand-written to show the workflow and is labelled as such in the panel; it is never presented
as model output.

### Local development

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m uvicorn carenote.main:app --reload
```

- Application: `http://127.0.0.1:8000`
- API documentation: `http://127.0.0.1:8000/docs`

Development uses an in-memory repository. Setting `CARENOTE_DATABASE_URL` selects encrypted
PostgreSQL. The demo accounts are `patient`, `staff`, `clinician` and `admin`, with passwords
`<username>-demo-2026`. They are development-only and synthetic.

### Live models

`CARENOTE_AGENT_GATEWAY` selects how the agent calls a model:

| Value | Behaviour |
| --- | --- |
| `recorded` (default) | Replays cassettes; no key, no network |
| `openai` / `anthropic` | Live calls; needs `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` |
| `compatible` | Live calls to an OpenAI-compatible service at `CARENOTE_COMPAT_BASE_URL` with `CARENOTE_COMPAT_MODEL`; no key needed for a local server |
| `live` | Live calls to `CARENOTE_AGENT_PROVIDER` |
| `record` | Live calls that also record cassettes |

`CARENOTE_AGENT_FALLBACK` names a second provider to try when the first one fails. Models,
fallback rules and recording are covered in [Development](docs/DEVELOPMENT.md#clinical-review-agent).
Run `python evals/run_evals.py --record <label>` (for example `--record deepseek-v3`) to record one
model's drafts into `evals/cassettes/models/<label>/`; the report then compares every recorded model.

## Verification

```powershell
.\.venv\Scripts\python.exe -m pytest -q                 # unit, API, agent and eval tests
.\.venv\Scripts\ruff.exe check .
.\.venv\Scripts\python.exe evals/run_evals.py --check   # evaluation gate
```

CI runs these on Python 3.11 and 3.12. It also runs PostgreSQL integration tests against a real
database, and a Docker job that signs in, runs a review, restarts the app, resumes the run and
commits it.

## Project layout

```text
src/carenote/
├── agent/         Review graph, tools, verifier, model gateways, prompts, tracing, persistence
├── retrieval/     BM25 retrieval and the synonym table
├── evals/         Evaluation case format, suites and report
├── api/           HTTP routes
├── services/      Use cases, policy enforcement, conflict detection, entity extraction
├── repositories/  In-memory and encrypted PostgreSQL adapters
├── privacy/       PHI redaction boundary
├── domain/        Domain models and API contracts
├── data/          Deterministic synthetic seed data
├── core/          Configuration, identity, security
└── static/        Web interface (vanilla JS, three languages)
evals/             Cases (YAML), cassettes and the generated report
migrations/        PostgreSQL schema and row-level security
scripts/           Demo cassette recording, Docker smoke test, Glance benchmark
tests/             Automated tests
docs/              Design, roadmap, architecture and operations
```

## Status and limitations

- **Small evaluation.** Two models have been evaluated on 39 synthetic cases through the
  OpenAI-compatible adapter; the OpenAI and Anthropic adapters are still tested with mocked HTTP
  only. The cases are synthetic and written by the author, so the results show how the pipeline
  behaves, not clinical accuracy.
- **Scale.** Each clinic's data is one encrypted snapshot loaded into memory, which suits a small
  deployment. Per-row storage is a planned separate refactor.
- **Known gaps** are listed in the [evaluation report](evals/REPORT.md) instead of being worded
  around. Examples: brand and generic names are not linked in conflict detection, names that
  are not in the patient record (relatives, staff) are not redacted, and multi-word lay terms
  are not searched.
- Production use would need an organisational identity provider, managed keys, validated
  PostgreSQL RLS, and privacy and clinical approval. See
  [Production security](docs/PRODUCTION_SECURITY.md).

## Documentation

- [Clinical Review Agent design](docs/AGENT_DESIGN.md): goals, graph, tools, verification and evaluation
- [Agent roadmap](docs/AGENT_ROADMAP.md): phases, progress and every design decision
- [Evaluation](evals/README.md) and [current report](evals/REPORT.md)
- [Architecture](docs/ARCHITECTURE.md): layers, trust boundaries and production direction
- [Technical brief](docs/TECHNICAL_BRIEF.md): product thesis and scope
- [Development](docs/DEVELOPMENT.md): setup, configuration, tests and operation
- [Production security](docs/PRODUCTION_SECURITY.md): required configuration and secrets
- [Performance](docs/PERFORMANCE.md): Glance warm-path measurements
- [Attribution](ATTRIBUTION.txt): third-party licences

## License

MIT. See [LICENSE](LICENSE).
