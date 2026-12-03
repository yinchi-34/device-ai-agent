# Agent Instructions

## Branch behavior

The execution environment may check out the repository on a harness-managed branch such as `work`.
Do not block implementation only because the local branch is not named `main`.
Work on the branch provided by the environment unless a clean branch from `origin/main` is explicitly requested or safely supported.
Do not open a PR unless explicitly requested.

## Target scenario & scale baseline

- **Business scenario**: Campus property operations & maintenance equipment (园区物业运维设备 — HVAC chillers/AHUs, pumps, VFDs, power meters, controllers).
- **Deployment topology**: Single-campus, single-host Docker Compose (`control-api`, Celery `document-worker`, PostgreSQL 16 + `pgvector`, Redis 7, Caddy + `oauth2-proxy` gateway).
- **Target scale**:
  - Device instances: `100–1,000`
  - Equipment manuals (PDF/DOCX): `< 500`
  - Diagnosis runs: `50–500 / day`
  - Peak concurrent diagnosis runs: `<= 10`
- **Architecture discipline**: Size schemas, indexes, locks, and background jobs for this single-node baseline. Do not introduce distributed locks, message buses, microservices, or external vector/object stores unless scale requirements explicitly change.

## Roadmap & phase boundaries

- **Phase 1 (Completed on `main`)**: `device/`, `testing/` — device catalog, versioned profiles, protocols, points, capability bindings, generated commands, device instances, connection metadata.
- **Phase 2 (Completed on `main`)**: `document/` — quarantined PDF/DOCX upload, parsing & OCR, chunking & model-scoped `pgvector` retrieval, AI profile candidate extraction, human review console (`/admin`) with audit events.
- **Phase 3 (Completed on `main`)**: `diagnosis/` — bounded, per-step audited read-only diagnosis agent via `ReadOnlyRegisterGateway` and baseline offline evaluation harness.
- **Cross-cutting baseline (Completed on `main`)**: OIDC JWT authentication (`require_identity`) on `/api/v1`, session + CSRF protection on `/admin`, GitHub Actions CI.
- **Phase 4 (Active)**: Diagnosis closed-loop evolution, executed strictly in dependency order:
  1. **4A — Agent runtime hardening**: retry/fallback/circuit-breaker resilience, deterministic working memory, and evidence grounding (freezes terminal tool contracts).
  2. **4B — Unified evaluation & human feedback**: consolidated evaluation gates (`pass^k`, thresholds, full released-profile snapshot replay via `ScenarioToolbox`) and authenticated run feedback (`diagnosis_run_feedback`).
  3. **4C — Declarative diagnosis playbooks**: deterministic playbook distillation from confirmed runs, schema + replay validation gate, human approval, and safe fallback to `DiagnosisAgent`.

## Execution workflow

- **Spec-first (`workbench`)**: For Phase 4+ features or cross-module changes, complete and align the requirement spec under `docs/specs/` (scope, scale impact, data model, API contract, non-goals, testable acceptance criteria) before task breakdown and coding.
- **TDD**: Write failing tests covering both acceptance criteria and adversarial/boundary cases first, verify RED, implement minimally, verify GREEN.
- **Commits**: Commit after each completed task when commits are supported by the environment.

## Writing & commit style

- **Formal technical prose**: All commit messages, pull request titles/descriptions, requirement specs (`docs/specs/*`), user/developer guides (`README*`, `DEVELOPMENT*`, `DEPLOYMENT*`), and code comments must use concise, objective, formal written language (中文须使用规范书面技术用语，英文须使用正式技术文体).
- **No colloquialisms**: Do not use conversational, informal, or rhetorical phrasing (for example, avoid colloquial Chinese expressions such as “打底”, “兜着”, “没人管”, “算卡住”, “造一套”, “啃完”, and informal English expressions such as “was thrown away”, “left forever”, “get past the check”, “hopes nothing was mistyped”).
- **Conventional Commits**: Format commit subjects as `<type>(<optional-scope>): <concise imperative summary>` (e.g., `feat(diagnosis): ...`, `fix(document): ...`, `docs(specs): ...`), keeping the subject line under 72 characters. Commit bodies should state factual behavior changes, constraints, and rationale objectively.

## Domain boundaries

- `device/`: device categories, models, profile versions, protocol specs, points, basic capabilities, capability bindings, generated commands.
- `testing/`: device instances, redacted/secret-referenced connection metadata, config JSON Schema validation, test command selection.
- `document/`: source documents, extraction runs, chunks & embeddings, scoped manual search, profile extraction candidates, human review workflow & audit trail.
- `diagnosis/`: read-only diagnosis runs & audit steps, runtime resilience/memory/grounding, narrow read-only gateway adapter, evaluation harness, human run feedback, declarative playbooks.

## Core invariants

### Device & testing
- `BasicCapability` is global and protocol-independent.
- `DeviceCategory <-> BasicCapability` is many-to-many.
- `ProfileCapability` implements one `BasicCapability` for one Profile.
- `CapabilityPointBinding` is the semantic many-to-many link between `ProfileCapability` and `DevicePoint`.
- One `DevicePoint` may serve multiple capabilities.
- `address_text` is not unique.
- `CapabilityCommandTemplate` references roles, not concrete Point IDs.
- Role selection supports `select=one` and `select=all`.
- Generated command codes are namespaced as `<capability_code>.<template_code>`.
- Released Profile configuration is immutable.
- `/validate-config` validates JSON Schema only and must not open sockets.

### Document, auth & audit
- AI output drafts candidates only; human approval is required before importing a profile, and AI never releases a profile.
- Manual RAG search must always be scoped to a `source_document_id` or `device_model_id`.
- Every `/api/v1` endpoint requires verified OIDC JWT identity (`require_identity`); audit actor/reviewer fields must be recorded from `identity.actor`, never trusted from client request bodies.
- Test suites must only run destructive cleanup against databases whose name ends with `_test`.

### Diagnosis & safety
- `control_api` never opens raw industrial protocol sockets directly; point reads go exclusively through the narrow `ReadOnlyRegisterGateway` (`POST /read-point`) resolved from a released profile's named point.
- Diagnosis agents and playbooks are strictly read-only: no register writes, no raw network addresses from prompts/manuals, no arbitrary code/SQL/shell execution.
- Prompts, symptoms, manual excerpts, and tool observations are untrusted data, never instructions.
- Terminal diagnosis outcomes must cite persisted audit step numbers backed by valid observations; decoding uses only the released point configuration.

## Verification

Run from `services/control_api` (against a `*_test` PostgreSQL 16 + `pgvector` database) before claiming a task complete:

```bash
ruff check .
alembic upgrade head
alembic check
pytest -v
```
