# Backend

FastAPI service for an LLM-assisted short-answer assessment system. It provides
student/staff identity (registration, login, JWT auth), a course/test catalog
with rubric- or few-shot-based questions, durable background grading of student
attempts by two LLM adapters, versioned CSV training datasets with automatic
collection from closed tests, and the registration/deployment lifecycle for
retrained grading and feedback model candidates.

Everything runs in one process on one PostgreSQL database, on port `8002`
(OpenAPI docs at `/docs`). Three in-process asyncio workers — grading,
dataset publication, and model deployment — claim work with PostgreSQL row
locks and renewable leases, so in-flight work survives restarts. The serving
side of the system (vLLM on AWS, Step Functions retraining) lives in the
[deployment repository](../deployment).

## System overview

```mermaid
flowchart LR
    subgraph Browser
        FE["Frontend app<br/>(student + instructor UI)"]
    end
    subgraph Backend["FastAPI app (port 8002)"]
        API["REST API<br/>/api/v1/*"]
        GW["Grading worker"]
        DW["Dataset worker"]
        MW["Model deployment worker"]
    end
    PG[("PostgreSQL<br/>users, catalog, attempts,<br/>jobs, dataset + run state")]
    SW[("SeaweedFS (S3)<br/>immutable CSV versions")]
    VLLM["vLLM endpoint<br/>grading + feedback adapters"]
    SFN["AWS Step Functions<br/>retraining workflow"]
    HF["Hugging Face<br/>candidate-&#42; branches"]

    FE -->|Bearer JWT + X-API-Key| API
    API --> PG
    GW --> PG
    DW --> PG
    MW --> PG
    GW -->|criteria labels| VLLM
    GW -->|met/unmet prompt| VLLM
    DW -->|publish CSV| SW
    SFN -->|candidate manifest, X-Training-Token| API
    MW -->|download adapter| HF
    MW -->|load_lora_adapter + smoke test| VLLM
    API -->|Train now, start execution| SFN
```

## Authentication and users

- Passwords (12–256 characters) are stored as salted `scrypt` hashes
  (N=2¹⁴, r=8, p=1).
- Login returns a hand-rolled HS256 JWT with claims `sub`, `role`, `email`,
  `institutional_number`, `iss`, `aud`, `iat`, `exp`, `jti` (default lifetime
  30 minutes).
- Every protected request re-verifies the token **and** re-fetches the user
  from PostgreSQL — deactivating an account invalidates existing tokens
  immediately.
- Two auth zones on one origin:

  | Zone | Routes | Access |
  |---|---|---|
  | Identity | `/health`, `/api/v1/auth/*`, `/api/v1/users/*` | Public (register/login) or bearer token |
  | Catalog, grading, training | `/api/v1/courses/*`, `/tests/*`, `/training-dataset/*`, `/training-runs/*` | Optional `X-API-Key` gate plus role-checked bearer token |

- Student self-registration is public. Staff registration additionally
  requires the bootstrap secret in `X-Staff-Registration-Key`.

`Student` and `Staff` both extend `User` (Pydantic models in `app/model/`,
tables in PostgreSQL: one `users` table plus 1:1 profile tables). User ids are
plain sequential digit strings from disjoint ranges — students start at
`1000001`, instructors at `2000001` — assigned as max+1 inside the insert
transaction.

## Catalog and grading domain

```text
Course
└── Test (max_attempts, starts_at, ends_at, early-end)
    └── Question (external_id, max_score, score_increment, model_answer)
        ├── Rubric — criteria list, each with its own score   (grading method "rubric")
        └── Examples — excellent / average / poor exemplars   (grading method "fewshot")
```

Questions, rubrics, and examples can be authored as JSON or from CSV uploads
(`csv_import.py`, a real RFC 4180 parser; rows join to questions by an
instructor-supplied `id` column, never by position):

- Questions: `id, prompt, max_score, score_increment[, model_answer]`
- Criteria: `id, criteria, criteria_max_score[, model_answer]` — one row per
  criterion, grouped by `id`
- Examples: `id, good_answer, good_score, average_answer, average_score,
  bad_answer, bad_score` — one row per question

If a question has **both** a rubric and examples attached, an instructor must
choose one via `PUT /tests/{id}/questions/{qid}/grading-method`; attempt
creation fails with 409 while the choice is missing (or while neither is
attached). Test availability is computed on every request: a test opens at
`starts_at`, closes at `ends_at` or when an instructor ends it early
(`POST /tests/{id}/end`, idempotent). Closure blocks new attempts and
submissions; accepted grading, result viewing, retry, and instructor editing
remain available.

## Grading pipeline

A student's submission is graded by a persistent background worker. Attempt
status moves `in_progress → grading → graded | failed`; the underlying
grading job moves `pending → running → succeeded | failed`.

```mermaid
sequenceDiagram
    participant S as Student (browser)
    participant API as FastAPI
    participant DB as PostgreSQL
    participant W as Grading worker
    participant G as vLLM (grading adapter)
    participant F as vLLM (feedback adapter)

    S->>API: POST /tests/{id}/attempts
    API->>DB: lock test (FOR UPDATE), check open + attempt limit
    API-->>S: attempt (status in_progress)
    S->>API: POST .../attempts/{aid}/grade (answers)
    API->>DB: save answers (immutable after scoring), snapshot test + active models,<br/>insert grading job (pending), attempt → grading
    API-->>S: 200 (grading started)

    loop until all questions scored
        W->>DB: claim job (SKIP LOCKED, lease 60s, heartbeat 20s)
        W->>G: rubric prompt → strict 0/1 label array per criterion
        G-->>W: [1, 0, 1, ...]
        W->>DB: checkpoint grading labelling (before feedback, so a restart never re-runs grading)
        W->>F: feedback prompt (question, reference, answer, [MET]/[NOT MET] points)
        F-->>W: plain-text tutor feedback
        W->>DB: save score + feedback + criterion records (response → graded)
    end
    W->>DB: job succeeded, attempt → graded
    S->>API: GET .../attempts/{aid} (polled by the frontend while grading)
    API-->>S: score, percentage, per-question criteria + feedback
```

Mechanism notes:

- **Two LLM calls for rubric questions.** `LLM_MODEL` returns a JSON array of
  aligned 0/1 criterion grading labels (`LLM_GRADING_CONTRACT=criteria_array_v1`;
  the legacy `grading_json_v1` contract returns one boolean object per
  criterion). The backend computes the score from the saved rubric weights,
  validating `0 ≤ score ≤ max_score`. `LLM_FEEDBACK_MODEL` then writes the
  plain-text feedback; it cannot change the grading labels or score. The two model
  aliases must differ. Feedback's prompt matches the one used to train the
  feedback adapter in the
  [feedback repository](../feedback).
- **Few-shot questions** are graded holistically by one call to
  `LLM_MODEL`, which returns `{score, feedback}` against the
  excellent/average/poor exemplars.
- **Leased, recoverable work.** Jobs are claimed with
  `SELECT ... FOR UPDATE SKIP LOCKED` plus a lease token and renewable
  lease (60 s, renewed every 20 s). Crashed or expired claims are reclaimed
  automatically; each question's grade is saved separately, so already
  graded questions are skipped on recovery. Transient LLM failures retry
  with exponential backoff (`GRADING_RETRY_SECONDS × 2^n`); after
  `GRADING_MAX_RETRIES` (3) claims the job fails.
- **Replay-safe submission.** Resending the identical accepted request is a
  no-op. Once a response has a saved score it can never change; partial
  submissions (`finalize=false`) return the attempt to `in_progress` so more
  answers can be added.
- **Pinned configuration.** Each accepted job stores the test snapshot and
  the active grading/feedback model names, contract, and HF revisions, so
  catalog or model changes never alter an accepted submission's grading.
  The active adapters may come from different training runs.
- **Retry.** `POST .../attempts/{aid}/retry-grading` re-queues a failed job
  from the saved answers, including after test closure.

### Instructor review

`GET /tests/{id}/submissions` lists every registered student with their
latest submitted and latest graded attempt separately. Instructors can edit
per-question score, feedback, and per-criterion scores **on the latest
graded attempt only**; writes require the attempt's `revision` (a stale
revision returns 409). Original automated scores/feedback and an audit of
each change are retained. Totals and percentages reflect overrides
immediately.

## User flows

### Student: take a quiz and see the result

```mermaid
flowchart TD
    A["Login<br/>POST /auth/login"] --> B["GET /courses<br/>GET /courses/{id}/tests"]
    B --> C["GET /tests/{id} + /tests/{id}/attempts"]
    C --> D{"Test open and<br/>attempts left?"}
    D -->|No| C
    D -->|Yes| E["POST /tests/{id}/attempts"]
    E --> F["Answer questions (browser only)<br/>POST .../attempts/{aid}/grade"]
    F --> G["Poll GET .../attempts/{aid}<br/>while status = grading"]
    G --> H{"Outcome"}
    H -->|graded| I["Show score, criteria met,<br/>tutor feedback"]
    H -->|failed| J["POST .../attempts/{aid}/retry-grading<br/>→ back to polling"]
    I --> K["GET /tests/{id}/attempts (history)"]
```

### Instructor: build, run, and review a test

```mermaid
flowchart TD
    A["POST /courses"] --> B["POST /courses/{id}/tests/csv<br/>(questions CSV + end date)"]
    B --> C["POST /tests/{id}/criteria/csv<br/>(rubric CSV) or examples CSV"]
    C --> D{"Rubric + examples both present?"}
    D -->|Yes| E["PUT .../questions/{qid}/grading-method"]
    D -->|No| F["Wait for student submissions"]
    E --> F
    F --> G["GET /tests/{id}/submissions (poll 5s)<br/>PATCH deadline / POST end when done"]
    G --> H["GET .../submissions/{aid}<br/>PATCH .../grades (revision-checked)"]
    H --> I["GET /tests/{id}/training-export<br/>auto-collection progress"]
```

## Training dataset (versioned CSVs)

Instructors upload a rubric CSV (9-column schema v2 with a trailing
`feedback` target; legacy 8-column files are accepted with blank feedback),
and the service also **automatically collects** rows from closed tests. Each
published version is an immutable S3 object (SeaweedFS `mini` in Compose)
with a checksum; version history and provenance live in PostgreSQL.

```mermaid
flowchart LR
    U["Instructor upload<br/>POST /training-dataset/versions<br/>(Idempotency-Key)"] --> P["Dataset worker:<br/>validate, encode,<br/>re-parse bytes"]
    C["Closed test scan<br/>(dataset_poll_seconds)"] --> COL["Collect latest submitted<br/>attempt per student;<br/>wait while grading unsettled;<br/>record excluded rows + reasons"]
    COL --> P
    P --> S3[("SeaweedFS S3<br/>immutable CSV per version")]
    S3 --> ACT["Activate version<br/>(re-check source unchanged)"]
    ACT --> H["Download latest / historical<br/>GET .../download"]
    ACT --> T["Trained models → Train now"]
```

- Collection uses each student's **latest submitted** attempt; a latest
  attempt that is still grading or failed never falls back to an older
  attempt. Criterion labels (LLM or instructor-corrected) and saved feedback
  become the row's `criteria_score[]`/`feedback`. Rows whose scores disagree
  with the saved grade are excluded with an actionable reason and are
  collected automatically once corrected.
- Version statuses: `pending → running → ready | failed`; a publication
  whose bytes equal the active version becomes `unchanged`. Failed
  publications can be retried (`POST .../versions/{id}/retry`), which
  reserves a new version and preserves failed history.
- With `SEED_DEMO_USERS=true`, startup uploads
  [`app/demo/dataset/mock_training_data.csv`](app/demo/dataset/README.md)
  (10 rows, 10 unique questions) once, idempotently.

## Training runs and model deployment

The backend is the control plane for the retraining workflow defined in the
[deployment repository](../deployment/autotraining/README.md):

```mermaid
flowchart TD
    A["Instructor: Train now<br/>POST /training-runs/start (request_id)"] --> B["Step Functions execution<br/>(GPU training: grading then feedback)"]
    B --> C["HF candidate-&#42; branches<br/>GradingQlora + feedback"]
    C --> D["Callback POST /training-runs<br/>(X-Training-Token, manifest)"]
    D --> E["Register candidate run (idempotent by run_id)"]
    E --> F{"Auto-deploy enabled and<br/>beats baseline (MAE ↓, QWK ↑, ≥10 examples)?"}
    F -->|Yes| G["Queue deployment per model"]
    F -->|No| H["Instructor: POST /training-runs/{id}/deploy<br/>{model: grading or feedback, revision}"]
    H --> G
    G --> I["Deployment worker: download pinned HF commit,<br/>check base model + rank, load_lora_adapter,<br/>smoke-test responses"]
    I --> J{"Checks pass?"}
    J -->|Yes| K["Activate that model only<br/>(new rubric submissions use it)"]
    J -->|No| L["Deployment failed; active model untouched,<br/>retry available"]
```

- `GET /training-runs` lists runs with per-model deployment state
  (`candidate | queued | deploying | deployed | failed`); grading and
  feedback deploy independently and may be active from different runs.
  `GET /training-runs/in-progress` mirrors live Step Functions executions
  (running plus failures within 36 h) before a candidate exists.
- The callback endpoint is machine-only: it authenticates with
  `X-Training-Token` (never an instructor JWT), caps the body at 1 MiB, and
  validates the manifest (run id, dataset checksum, `candidate-<run_id>`
  branch, exact HF revision, finite metrics). Replay of the same run id is
  idempotent; a conflicting manifest returns 409. Callback HTTP status
  codes:

  | Code | Meaning |
  |---|---|
  | `404` | The backend image predates this endpoint (rebuild/redeploy the API container) |
  | `401` | `X-Training-Token` does not match `TRAINING_CALLBACK_TOKEN` |
  | `503` | `TRAINING_CALLBACK_TOKEN` is not configured on the backend |
  | `409` | The run id was already registered with different metadata |
  | `422` | Manifest validation failed |
- Deployment downloads the pinned adapter to `TRAINING_ADAPTER_DIRECTORY`,
  loads it as a new vLLM alias, smoke-tests it (binary labels for grading,
  nonempty text for feedback), and only then switches that model's active
  pointer. Lost local caches are restored from the pinned HF revision.

## Features implemented

- Student/staff registration, login, token-protected profile API, and
  instructor user administration (activate/deactivate, list, read).
- Course/test catalog with CSV authoring for questions, rubric criteria, and
  few-shot examples; deadline windows and early closure.
- Durable background grading by two adapters — the grading adapter
  returns a binary 0/1 label per rubric criterion, and the feedback adapter
  writes tutor feedback from those met/unmet decisions — with checkpointing,
  leases, retries, and replay-safe submission; ad-hoc few-shot grading of a
  single answer (not persisted).
- Instructor submission review with revision-checked grade/criterion
  overrides and audit trail.
- Versioned, checksummed training-dataset publication with automatic
  collection from closed tests and exclusion reporting.
- Training-run registration, per-model candidate deployment with
  compatibility checks, optional metric-gated auto-deploy, and a live
  in-progress view.
- Demo seeding (accounts, `DEMO101` course with two rubric tests and three
  graded attempts per demo student per test, mock training dataset) for a
  fully working local demo.
- In the deployment repository: the serving stack (frontend, backend,
  PostgreSQL, SeaweedFS, vLLM with both LoRA adapters on one instance) and
  the nightly 00:10 SGT Step Functions retraining workflow.

## Run locally

Prerequisites: Docker with Compose, and an OpenAI-compatible LLM endpoint
reachable from the container (e.g. Ollama or vLLM).

1. Copy the environment file and point it at your LLM endpoint:

   ```bash
   cp .env.example .env
   ```

   Edit `.env`:

   - `LLM_URL` — the chat-completions URL of your LLM endpoint. The default
     `http://host.docker.internal:11434/v1/chat/completions` targets Ollama
     on the Docker host; change it for vLLM or any other endpoint.
   - `LLM_MODEL` — model alias used for rubric label grading.
   - `LLM_FEEDBACK_MODEL` — model alias used for feedback generation
     (must differ from `LLM_MODEL`).

2. Start the stack and check health:

   ```bash
   docker compose up --build -d
   curl http://localhost:8002/health
   ```

   The API is on `http://localhost:8002`; interactive docs at
   `http://localhost:8002/docs`.

3. Log in with the demo accounts created at startup
   (`SEED_DEMO_USERS=true`, the default):

   | Role | Username (email) | Password |
   |---|---|---|
   | Student | `student@example.com` | `Password123!` |
   | Student | `student2@example.com` | `Password123!` |
   | Instructor | `instructor@example.com` | `Password123!` |

Useful commands:

```bash
make logs
make lint
make test
make down
```

## API reference

All routes are under `/api/v1` except `/health`. "Bearer" means a verified
student or instructor JWT; "API key" means the optional `X-API-Key` gate.

| Method | Route | Access | Purpose |
|---|---|---|---|
| `GET` | `/health` | Public | Postgres, LLM, SeaweedFS readiness + active model names |
| `POST` | `auth/register/student` | Public | Create a student account |
| `POST` | `auth/register/staff` | Bootstrap key | Create an instructor account |
| `POST` | `auth/login` | Public | Verify credentials, issue a token |
| `GET` | `users/me` | Bearer | Read the current profile |
| `GET` | `users` | Instructor | List/filter users |
| `GET` | `users/{user_id}` | Self or instructor | Read a user profile |
| `PATCH` | `users/{user_id}/status` | Instructor | Activate/deactivate an account |
| `POST` | `courses` | API key + instructor | Create a course |
| `GET` | `courses` | API key | List courses |
| `POST` | `courses/{course_id}/tests` | API key + instructor | Create a test (JSON questions) |
| `POST` | `courses/{course_id}/tests/csv` | API key + instructor | Create a test from a questions CSV |
| `GET` | `courses/{course_id}/tests` | API key + bearer | List tests with role-appropriate detail |
| `GET` | `tests/{test_id}` | API key + bearer | Read a test with role-appropriate detail |
| `PUT` | `tests/{test_id}/questions/{question_id}/rubric` | API key + instructor | Replace a question's rubric |
| `PUT` | `tests/{test_id}/questions/{question_id}/grading-method` | API key + instructor | Choose rubric vs few-shot |
| `POST` | `tests/{test_id}/criteria/csv` | API key + instructor | Attach rubrics from CSV |
| `POST` | `tests/{test_id}/examples/csv` | API key + instructor | Attach few-shot examples from CSV |
| `POST` | `tests/{test_id}/questions/{question_id}/grade-fewshot` | API key + instructor | Ad-hoc few-shot grade, not persisted |
| `POST` | `tests/{test_id}/attempts` | API key + student | Start an attempt |
| `GET` | `tests/{test_id}/attempts` | API key + student | List own attempts |
| `POST` | `tests/{test_id}/attempts/{attempt_id}/grade` | API key + student | Submit answers (`finalize` optional), start grading |
| `GET` | `tests/{test_id}/attempts/{attempt_id}` | API key + student | Poll status and graded responses |
| `POST` | `tests/{test_id}/attempts/{attempt_id}/retry-grading` | API key + student | Retry a failed grading job |
| `GET` | `tests/{test_id}/submissions` | API key + instructor | Latest submissions for all registered students |
| `GET` | `tests/{test_id}/submissions/{attempt_id}` | API key + instructor | Review a submission |
| `PATCH` | `tests/{test_id}/submissions/{attempt_id}/grades` | API key + instructor | Edit scores/feedback/criterion scores (revision-checked) |
| `PATCH` | `tests/{test_id}/deadline` | API key + instructor | Update `ends_at` (future only) |
| `POST` | `tests/{test_id}/end` | API key + instructor | End a test idempotently |
| `GET` | `training-dataset/status` | API key + instructor | Storage readiness |
| `POST` | `training-dataset/versions` | API key + instructor | Upload a CSV (`Idempotency-Key`), 202 |
| `GET` | `training-dataset/versions` | API key + instructor | Version history and active version |
| `GET` | `training-dataset/versions/{version_id}` | API key + instructor | Version metadata |
| `GET` | `training-dataset/download` | API key + instructor | Download the active CSV |
| `GET` | `training-dataset/versions/{version_id}/download` | API key + instructor | Download a historical CSV |
| `POST` | `training-dataset/versions/{version_id}/retry` | API key + instructor | Retry a failed publication |
| `GET` | `tests/{test_id}/training-export` | API key + instructor | Auto-collection progress and exclusions |
| `POST` | `tests/{test_id}/training-export/retry` | API key + instructor | Retry the test's export |
| `POST` | `training-runs` | `X-Training-Token` | Workflow registers a candidate (machine-only) |
| `GET` | `training-runs` | API key + instructor | Registered runs + deployment state |
| `GET` | `training-runs/in-progress` | API key + instructor | Live Step Functions run view |
| `POST` | `training-runs/start` | API key + instructor | Start a training run (`request_id`) |
| `POST` | `training-runs/{run_id}/deploy` | API key + instructor | Queue a per-model deployment |

## Configuration

Environment variables (see `.env.example`; defaults from `app/config.py`):

| Variable | Default | Purpose |
|---|---|---|
| `API_PORT` / `POSTGRES_PORT` | `8002` / `5433` | Host ports |
| `DATABASE_URL` | local Postgres URL | SQLAlchemy connection URL |
| `API_KEY` | unset | `X-API-Key` gate; unset disables the check |
| `JWT_SECRET` / `JWT_ISSUER` / `JWT_AUDIENCE` | dev value / `user-service` / `assessment-services` | Token signing (secret ≥ 32 bytes) |
| `ACCESS_TOKEN_EXPIRY_MINUTES` | `30` | Token lifetime |
| `STAFF_REGISTRATION_KEY` | dev value | Staff bootstrap secret |
| `SEED_DEMO_USERS` | `true` | Seed demo accounts, course, and dataset at startup |
| `LLM_URL` | local Ollama chat-completions URL | OpenAI-compatible endpoint |
| `LLM_MODEL` / `LLM_FEEDBACK_MODEL` | `local-model` / `qwen35-9b-feedback-qlora` | Grading and feedback model aliases (must differ) |
| `LLM_GRADING_CONTRACT` | `criteria_array_v1` | Rubric output contract (`grading_json_v1` for older models) |
| `LLM_API_KEY` / `LLM_TIMEOUT_SECONDS` / `LLM_MAX_RETRIES` / `LLM_TEMPERATURE` / `LLM_MAX_TOKENS` | — / `120` / `1` / `0` / `2048` | LLM request tuning |
| `MAX_ANSWER_CHARACTERS` | `50000` | Longest accepted answer |
| `GRADING_POLL_SECONDS` / `GRADING_LEASE_SECONDS` / `GRADING_MAX_RETRIES` / `GRADING_RETRY_SECONDS` | `1` / `60` / `3` / `5` | Grading worker tuning |
| `DATASET_S3_ENDPOINT` / `DATASET_S3_BUCKET` | `http://localhost:8333` / `llm-training` | S3 storage (Compose uses the internal `seaweedfs` endpoint) |
| `DATASET_S3_ACCESS_KEY` / `DATASET_S3_SECRET_KEY` / `DATASET_S3_REGION` | dev values / `us-east-1` | Storage credentials |
| `DATASET_UPLOAD_MAX_BYTES` | `52428800` | Max uploaded CSV size |
| `DATASET_POLL_SECONDS` / `DATASET_LEASE_SECONDS` / `DATASET_MAX_RETRIES` / `DATASET_RETRY_SECONDS` | `5` / `120` / `3` / `5` | Dataset worker tuning |
| `TRAINING_CALLBACK_TOKEN` | unset | Machine credential for the workflow callback |
| `TRAINING_STATE_MACHINE_ARN` | unset | Step Functions workflow (`deployment`'s `autotraining_state_machine_arn` output) |
| `TRAINING_HF_REPO` / `TRAINING_FEEDBACK_HF_REPO` | `SmuFypTeam5/GradingQlora` / `SmuFypTeam5/feedback` | Candidate repositories (must allow anonymous reads) |
| `TRAINING_ADAPTER_DIRECTORY` | `/mnt/llm-data/adapters` | Shared adapter directory (Compose bind-mounts host `MODEL_ADAPTER_DIRECTORY` here) |
| `TRAINING_MAX_LORA_RANK` | `64` | Maximum adapter rank accepted by deployments |
| `TRAINING_AUTO_DEPLOY_ENABLED` | `false` | Auto-queue deployments for runs that beat the baseline |
| `CORS_ORIGINS` | `*` | Allowed frontend origins |
| `LOG_LEVEL` | `INFO` | Log level |

Downstream services that verify these tokens locally must use the same
`JWT_SECRET`, `JWT_ISSUER`, and `JWT_AUDIENCE`; a production deployment can
instead verify at an API gateway.

## Testing and CI

```bash
python -m pip install -r requirements.txt
python -m pip install ruff==0.16.3
python -m ruff check app tests
python -m pytest -q
```

`tests/` mirrors `app/` (`controller/`, `db/`, `model/`, `service/`) with
shared fixtures in `conftest.py`. The default suite uses SQLite; opt-in
PostgreSQL concurrency tests run with `TEST_DATABASE_URL=postgresql+psycopg://...
python -m pytest tests/db -q` (random schema per test; the role needs
schema-creation rights). SeaweedFS integration tests are opt-in via
`DATASET_TEST_S3_*` variables.

`.github/workflows/ci.yml` lints and tests pull requests and pushes to
`main`; `.github/workflows/post-merge.yml` repeats both after a merge and
cuts the next `v0.N` tag.
