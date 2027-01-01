# ModelOps Sentinel

**An explainable evaluation workbench for AI applications.**

ModelOps Sentinel helps developers inspect how an AI application behaves across repeatable scenarios. It records the application’s response and execution trace, applies deterministic and evidence-grounded checks, and makes failures inspectable instead of reducing evaluation to a single opaque score.

The project is a **local-first MVP**. Its built-in support assistant and retrieval-augmented generation (RAG) demo provide reproducible examples; an allowlisted Python adapter interface lets developers connect additional local assistants.

> **Current status:** This repository contains a working local, single-user MVP. Authentication, company workspaces, tenant isolation, customer uploads, hosted monitoring, and production privacy controls are planned work and are **not implemented**. Do not use this MVP to process sensitive company or customer data.

## Product goals

- Run the same evaluation scenarios against an AI application and inspect the outcome.
- Preserve tool calls, retrieved context, evidence, and check results for debugging.
- Separate supported, failed, unsupported, and human-review cases.
- Compare results across datasets, versions, and registered local targets.
- Keep evaluation decisions explainable through expected behavior, observed behavior, and check-level findings.

## What is implemented

| Capability | Current implementation |
| --- | --- |
| Support-agent demo | Deterministic local customer-support assistant with mock order and refund APIs. It is a test fixture, not a foundation model. |
| RAG demo | Local TF-IDF retrieval over a small sample knowledge base, with retrieved chunks and scores in the trace. |
| Evaluation | Deterministic checks for tool behavior, business outcomes, grounded facts, citations, unsupported claims, and abstention. |
| Human review | Ambiguous findings can be marked for review; review decisions and notes are stored separately from automated checks. |
| Datasets | SQLite-backed scenarios, immutable dataset-version snapshots, filtering, and JSON import/export. |
| Run history | Persisted runs, per-scenario results, normalized tool-call records, per-task metrics, and target version metadata. |
| Local targets | Explicit in-code `LocalTargetAdapter` registry. The UI can select registered targets; arbitrary modules and remote webhook URLs are not supported. |
| Web interface | React dashboard for overview metrics, datasets, scenarios, evaluation runs, run details, RAG traces, human review, and version comparison. |
| API | FastAPI routes for health, targets, scenarios, datasets, runs, and reviews. Interactive API docs are available at `/docs`. |

The current sample datasets contain **Core Support Evaluation v1** and **RAG Evaluation v1**. Their supported and unsupported scenarios are labeled separately; unsupported cases are excluded from the evaluable pass-rate denominator.

## System architecture

```mermaid
flowchart LR
    Dev[Developer] --> UI[React + Vite dashboard]
    UI --> API[FastAPI API]
    API --> Runs[Run orchestration]
    Runs --> Registry[Allowlisted target registry]
    Registry --> Support[Support-agent demo]
    Registry --> RAG[RAG demo]
    Registry --> Local[Registered local Python adapter]
    Support --> Trace[Structured execution trace]
    RAG --> Trace
    Local --> Trace
    Trace --> Validate[Trace validation]
    Validate --> Eval[Deterministic and evidence-grounded evaluators]
    Eval --> Store[(SQLite)]
    Runs --> Store
    UI --> StoreView[Run, dataset, and scenario views]
    Store --> API
    API --> UI
```

**Boundary:** The dashboard calls the FastAPI service. The service resolves a registered target, executes scenarios, validates the returned trace, evaluates it, and stores run results. Local adapters are Python code explicitly registered in the application; Sentinel does not execute arbitrary code supplied in a request.

## Evaluation flow

```mermaid
sequenceDiagram
    actor Developer
    participant UI as Web dashboard
    participant API as FastAPI
    participant Target as Registered target
    participant Eval as Evaluator
    participant DB as SQLite

    Developer->>UI: Select dataset and target
    UI->>API: POST /runs
    API->>DB: Load versioned scenario snapshots
    loop Each selected scenario
        API->>Target: Invoke with sanitized scenario input
        Target-->>API: Reply and structured trace
        API->>Eval: Validate trace and evaluate expectations
        Eval-->>API: Checks, status, and explanations
    end
    API->>DB: Save run summary and scenario results
    API-->>UI: Return run details and metrics
    Developer->>UI: Inspect trace or submit human review
```

### How to read the metrics

- **Passed:** Every automated check for the scenario passed.
- **Failed:** One or more automated checks failed.
- **Unsupported:** The current target does not support the scenario; this is not a model failure.
- **Needs human review:** Automated checks found an ambiguous result that needs a person’s judgment.
- **Evaluable pass rate:** `passed / (total scenarios - unsupported scenarios)`. Unsupported scenarios are excluded; review-needed scenarios are shown separately and do not count as passed.

These are evaluation results for the defined scenario set, not a guarantee that an AI application is correct or safe in every real-world situation.

## Technology stack

| Layer | Technology |
| --- | --- |
| Backend | Python, FastAPI, Pydantic, Uvicorn |
| Evaluation and retrieval | Python deterministic evaluators and local TF-IDF retrieval |
| Persistence | SQLite using Python’s built-in `sqlite3` module |
| Frontend | React, Vite, React Router |
| Styling and icons | Tailwind CSS, Lucide React |
| Tests and checks | Python `unittest`, Node.js built-in test runner, oxlint, Vite build |
| Local target integration | Typed Python adapter protocol and explicit registry |

## Run locally

### Prerequisites

- Python 3.14
- Node.js and npm
- Git

### 1. Start the backend

From the repository root, open a PowerShell terminal:

```powershell
cd backend
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

The API is at `http://127.0.0.1:8000`; interactive documentation is at `http://127.0.0.1:8000/docs`. On startup, the application initializes or migrates the local SQLite database at `backend/sentinel.db` and seeds sample datasets when needed. The database is intentionally excluded from Git.

### 2. Start the frontend

Open a second PowerShell terminal at the repository root:

```powershell
cd frontend
npm ci
npm run dev -- --port 5173
```

Open `http://localhost:5173`.

If the backend uses a different port, set the API URL **before starting Vite**. For example, from `frontend/` when the backend is on port 8001:

```powershell
$env:VITE_API_BASE_URL = "http://127.0.0.1:8001"
npm run dev -- --port 5173
```

### 3. Run checks

From the repository root:

```powershell
.\backend\.venv\Scripts\python.exe -m unittest discover -s backend/tests -v
cd frontend
node --test src/utils/ragTrace.test.mjs src/utils/targetConfig.test.mjs
npm run lint
npm run build
```

## Register a local target

The adapter guide is in [backend/docs/LOCAL_TARGETS.md](backend/docs/LOCAL_TARGETS.md). A target implements the `LocalTargetAdapter` protocol and must be explicitly registered in the allowlist. The adapter receives only execution inputs such as the scenario message and task type—not the expected answer or evaluation assertions.

Targets return a structured trace that Sentinel validates before evaluation. A target’s key and version are recorded with each run so results can be attributed to a specific implementation version.

## Privacy and security boundaries

This repository currently describes and runs a **local development application**, not a hosted multi-tenant service:

- There is no signup, login, authentication, or company-workspace isolation.
- There is no customer document upload feature or production data-retention/deletion workflow.
- The sample support and RAG data are local demo fixtures.
- A registered local adapter may call services chosen by its developer; Sentinel does not yet provide hosted secret management or secure remote-target configuration.
- Do not place API keys, customer records, confidential company documents, or other sensitive data in the repository, sample scenarios, logs, or evaluation traces.

Privacy, encryption, isolation, and deletion guarantees should only be stated after the corresponding controls are implemented and verified.

## Roadmap

The items below are **planned**, not currently available:

1. Developer onboarding and a documented local target integration workflow.
2. Authentication and account recovery through a managed identity provider.
3. Personal and company workspaces with backend-enforced tenant isolation.
4. Workspace-scoped data lifecycle controls, including export and deletion.
5. Carefully scoped document uploads with explicit handling and retention rules.
6. Help and support workflows, including a documentation-only help assistant.
7. Optional remote-target integrations after SSRF protection, credential handling, timeouts, and response-size limits are designed and tested.
8. CI release gates and production trace ingestion.
9. Deployment configuration and production database support.

## Repository layout

```text
backend/
  app/          FastAPI routes, targets, assistants, evaluators, and database logic
  tests/        Backend unit and integration tests
  requirements.txt
frontend/
  src/          React pages, components, API client, and frontend tests
  package.json
```

## Contributing

Issues and focused pull requests are welcome. Before proposing a feature, describe the user problem it solves and its acceptance criteria. Avoid including local databases, credentials, private customer data, generated build output, or dependency folders in commits.

## License

No license has been added yet. Until a license is included, reuse and redistribution are not granted by this repository.

