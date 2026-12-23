# RAG Learning Lab

[![CI](https://github.com/KonP969/rag-learning-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/KonP969/rag-learning-lab/actions/workflows/ci.yml)

An interactive local web app for exploring a Retrieval-Augmented Generation (RAG) pipeline end to end. Instead of hiding everything behind a chat window, it exposes the documents, chunks, embeddings, retrieval scores, assembled prompt, sources, latency and token cost.

![RAG Learning Lab dashboard](docs/screenshots/rag-learning-lab-dashboard.png)

## Pipeline at a glance

`PDF / DOCX / TXT / blog URL` → `text extraction` → `chunking` → `OpenAI embeddings` → `ChromaDB retrieval` → `prompt assembly` → `answer with sources`

## What you can inspect

| Panel | What is visible |
|---|---|
| **Documents** | File upload or blog crawl, extracted text, folders and source metadata |
| **Chunking Lab** | Fixed-size, recursive and sentence-based chunking with chunk statistics |
| **Embeddings** | OpenAI embeddings projected to 2-D with PCA and cosine-similarity comparison |
| **Chat** | Retrieved chunks, relevance scores, source references, the full prompt and token counts |
| **Metrics** | Per-query latency, token usage and estimated API cost |
| **Tutorial** | A built-in walkthrough of the complete workflow |

### Built-in walkthrough

![RAG Learning Lab tutorial](docs/screenshots/rag-learning-lab-tutorial.png)

## Stack

- **Backend:** FastAPI, ChromaDB, OpenAI SDK, Python
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS
- **Quality checks:** Pytest, ESLint, TypeScript and GitHub Actions

## Run locally

### Prerequisites

- Python 3.9–3.12 (3.12 recommended). Python 3.13+ does not work yet: the pinned `tiktoken==0.7.0` has no wheels for it, so `pip install` tries to compile it and fails without a Rust compiler.
- Node.js 18+
- An OpenAI API key for embeddings and chat

### 1. Clone

```bash
git clone https://github.com/KonP969/rag-learning-lab.git
cd rag-learning-lab
```

### 2. Start the backend

```bash
cd backend
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
Copy-Item .env.example .env
```

```bash
# macOS / Linux
source .venv/bin/activate
cp .env.example .env
```

Add your key to `backend/.env`, then run:

```bash
pip install -r requirements.txt
python -m uvicorn main:app --reload --port 8000
```

The API runs at `http://localhost:8000`; Swagger UI is available at `http://localhost:8000/docs`.

### 3. Start the frontend

```bash
cd frontend
npm ci
npm run dev
```

The app runs at `http://localhost:5173`.

## Checks

```bash
# Backend
cd backend
python -m pytest tests -q

# Frontend
cd ../frontend
npm run lint
npm run build
```

The repository also contains a separate RAG evaluation suite in `backend/tests/rag_evaluation/`. It calls the running API and may use paid OpenAI requests, so it is not part of the default CI job.

## Project structure

```text
backend/
├── api/           # FastAPI routes
├── models/        # Pydantic models
├── services/      # Parsing, chunking, embeddings, retrieval and LLM logic
├── tests/         # Unit tests and the optional RAG evaluation suite
├── persistence.py # Local JSON persistence helpers
└── main.py

frontend/
└── src/
    ├── api/           # Typed API client
    ├── components/    # Documents, chunks, embeddings, chat, metrics and tutorial
    └── types/         # Shared TypeScript types
```

## Current scope and limits

- Documents, chunks and folders are stored locally as JSON; embeddings persist in local ChromaDB storage.
- The app is intended for local, single-user learning and experimentation, not production deployment.
- The current “semantic” chunking option preserves sentence boundaries; it does not compare sentence embeddings.
- Public websites may rate-limit or block the blog crawler.
- API use may generate OpenAI charges. Keep keys in `backend/.env`; the file is ignored by Git.

## AI-assisted development

Claude Code and Codex were used during iterative implementation, debugging, refactoring and verification of the web application.

## License

MIT — see [LICENSE](LICENSE).
