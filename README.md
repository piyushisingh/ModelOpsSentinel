# ModelOps Sentinel

ModelOps Sentinel is a local-first AI application evaluation tool. It runs saved test scenarios against local assistants, records tool-call and retrieval traces, executes deterministic evidence-grounded checks, and presents pass/fail results, failure explanations, and human-review workflows in a web dashboard.

> **Project Status:** ModelOps Sentinel is currently a local, single-user MVP. It does **not** include user authentication, company workspace isolation, or production privacy/encryption controls.

## Tech Stack

- **Backend:** Python 3.14, FastAPI, Pydantic v2, Uvicorn, SQLite (`sqlite3`)
- **Frontend:** React, Vite, Tailwind CSS, React Router, Lucide React

## Implemented Capabilities

- **Support-Agent & RAG Evaluation:** Built-in deterministic customer-support assistant (`backend/app/assistant.py`) and local TF-IDF RAG demo (`backend/app/rag_assistant.py`, `backend/app/rag_kb.py`).
- **Evidence-Grounded Checks:** Verifies tool selection, tool-call order, tool arguments, API business-rule compliance, entity/outcome consistency, unsupported claims, citations (`[DOC-XX#cY]`), and abstention behavior (`backend/app/evaluator.py`, `backend/app/rag_evaluator.py`).
- **Versioned Datasets:** SQLite-backed datasets, immutable version snapshots, category/difficulty/support filtering, and JSON import/export (`Core Support Evaluation v1` and `RAG Evaluation v1`).
- **Human Review Workflow:** Ambiguous findings are flagged `needs_human_review` so reviewers can record `Reviewed Pass` / `Reviewed Fail` decisions and notes without altering automated check results.
- **Local Python Target Adapters:** Allowlisted in-code `LocalTargetAdapter` interface (`backend/app/targets.py`, guide in `backend/docs/LOCAL_TARGETS.md`) for evaluating local Python assistants.

## Running Locally (Windows PowerShell)

### 1. Start the Backend (`http://127.0.0.1:8000`)

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
uvicorn app.main:app
```

Interactive API docs are available at `http://127.0.0.1:8000/docs`. SQLite tables and starter datasets are initialized automatically in `backend/sentinel.db` on startup.

### 2. Start the Frontend (`http://localhost:5173`)

In a second terminal:

```powershell
cd frontend
npm install
npm run dev -- --port 5173
```

If your backend is running on a different port (for example, `8001`), set `VITE_API_BASE_URL` before starting Vite:

```powershell
$env:VITE_API_BASE_URL = "http://127.0.0.1:8001"
npm run dev -- --port 5173
```

## Running Tests

- **Backend:** `.\backend\.venv\Scripts\python.exe -m unittest discover -s backend/tests -v`
- **Frontend (from `frontend/`):** `node --test src/utils/ragTrace.test.mjs src/utils/targetConfig.test.mjs`
