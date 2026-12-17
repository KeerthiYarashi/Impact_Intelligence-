# ImpactIntel — AI-Powered Repository Impact Intelligence System

> **“Graph determines impact; evidence supports the result; AI explains it.”**

An intelligent, GitHub-integrated static analysis and conversational intelligence platform that maps multi-language software repositories into a fine-grained **Code Knowledge Graph**, computes the deterministic reverse-dependency **blast radius** of Pull Request changes before merge, and powers **Prathiksha**, an evidence-grounded **Conversational Graph RAG** assistant orchestrated by **LangGraph**.

---

## Key Features

- **Multi-Language AST & Tree-sitter Parsing (`MultiLanguageExtractor`):**
  - **JavaScript / TypeScript / JSX / TSX:** Concrete Syntax Tree extraction via `tree-sitter` with relative import resolution.
  - **Python:** Syntax-aware AST extraction (`ast`) including FastAPI route handlers and Pytest tests.
  - **30+ Generic Languages:** Structural extraction for Java, C, C++, C#, Go, Rust, Ruby, PHP, Swift, Kotlin, Scala, Dart, SQL, and more via `GenericTreeSitterExtractor`.
- **Fine-Grained Code Knowledge Graph (`CodeKnowledgeGraph`):**
  - Built on `networkx.DiGraph` and persisted in **PostgreSQL** (`GraphNodeRecord`, `GraphEdgeRecord`, `CommitIndex`).
  - **6 Node Types:** `File`, `Function`, `Class`, `Component` (React), `ApiRoute` (Express / FastAPI), `Test` (Jest / Vitest / Pytest).
  - **8 Relationship Types:** `imports`, `defines`, `calls`, `renders`, `exposes`, `handled_by`, `fetches`, `tests`.
- **Deterministic Reverse-Dependency Impact Engine (`find_affected_components`):**
  - Computes `Direct (Depth 1)` and `Indirect (Depth 2–3)` dependents with line-level source `evidence` and causal `dependency_path`s.
  - **Depth-3 Bounded Traversal:** Halts functional propagation at `max_depth = 3` to prevent noisy over-propagation.
  - **Test-Depth Independence:** `tests` edges are collected into `related_tests` without consuming the 3-level depth limit.
  - **Cycle Safety & File-Level Fallback:** Shortest-path `visited` tracking prevents infinite loops; falls back to file-level traversal when symbol mappings are absent.
- **Conversational Graph RAG & Agentic AI (`ConversationalRAGOrchestrator`):**
  - **Hybrid Retrieval + Intent-Weighted RRF (`rrf_k = 60`):** Combines code-aware **BM25** (`camelCase`/`snake_case` splitting), **Graph RAG** (structural callers/callees/renders/tests), and **Vector Search** (`BAAI/bge-small-en-v1.5` 384-d embeddings in `pgvector` HNSW).
  - **Neural Cross-Encoder Reranking:** Reranks top-30 RRF candidates locally via ONNX Runtime (`Xenova/ms-marco-MiniLM-L-6-v2` via `fastembed`).
  - **LangGraph + 4 LangChain `@tool`s:** `simulate_file_blast_radius`, `read_file_chunks`, `inspect_symbol_graph`, and `get_pull_request_details`.
  - **Hardened & Verified Generation:** Indirect prompt-injection sanitization (`<UNTRUSTED_REPO_DATA>` delimiters), Groq Cloud LLM (`qwen/qwen3.8-27b` with fallback chain), graph-backed `EvidenceVerifier` with bounded retry, and 3-tier `ConversationManager` memory (20-message sliding window, rolling summary, persistent per-repo memory).
- **GitHub Integration & Interactive Web Dashboard:**
  - **GitHub App & OAuth:** Scoped installation tokens (RS256 JWT), HMAC-signed OAuth CSRF state, 24h HS256 JWT sessions, Tar-Slip-safe remote archive ingestion, and `X-Hub-Signature-256` webhook verification.
  - **React 18 Frontend (11 Pages):** Repository selection, live indexing status, overview dashboard, PR impact reports, interactive **React Flow** Knowledge Graph explorer, full-page ChatGPT-style repository chat + floating `PrathikshaWidget`, and analysis history.

---

## System Architecture

```mermaid
flowchart LR
    UI["React 18 + Vite + React Flow"] <-->|"HTTPS + JWT"| API["FastAPI Backend (/api/*)"]
    GH["GitHub (OAuth, App, Webhooks)"] <-->|"Webhooks / REST"| API
    API --> Indexer["RepositoryIndexer & MultiLanguageExtractor"]
    Indexer --> CKG["CodeKnowledgeGraph (NetworkX)"]
    Indexer --> Chunker["CodeChunker + BAAI/bge-small-en-v1.5"]
    CKG <--> DB[("Neon PostgreSQL + pgvector")]
    Chunker --> DB
    API --> PR["PullRequestImpactService (Reverse BFS <= 3)"]
    DB --> PR
    API --> RAG["LangGraph RAG (BM25 + Graph + Vector + MiniLM Reranker)"]
    DB <--> RAG
    RAG <--> LLM["Groq Cloud API (qwen/qwen3.8-27b)"]
```

### Canonical Graph Direction

$$\text{Caller / Dependent (source)} \longrightarrow \text{Dependency / Callee (target)}$$

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.13, FastAPI, Uvicorn, SQLAlchemy, Pydantic |
| **Static Analysis & Graph** | `tree-sitter`, `tree-sitter-javascript`, `tree-sitter-typescript`, Python `ast`, NetworkX |
| **AI, RAG & Embeddings** | LangGraph, LangChain Core, `rank-bm25`, `fastembed`, ONNX Runtime (`BAAI/bge-small-en-v1.5`, `Xenova/ms-marco-MiniLM-L-6-v2`), Groq API (`qwen/qwen3.8-27b`) |
| **Database** | PostgreSQL + `pgvector` (`Vector(384)` + HNSW index), SQLite fallback for local tests |
| **Frontend** | React 18, Vite, Tailwind CSS, TanStack React Query, React Router v6, React Flow, Lucide React |
| **Testing** | `pytest`, `vitest`, `@testing-library/react`, `jsdom` |

---

## Project Structure

```text
impactintel/
├── backend/
│   ├── app/
│   │   ├── api/            # FastAPI app factory, CORS middleware, 27 REST & webhook routes
│   │   ├── core/           # Configuration, supported extensions, HMAC webhook security
│   │   ├── db/             # SQLAlchemy models (VectorType), session pooling, RepositoryStore
│   │   ├── extractors/     # JS/TS Tree-sitter, Python AST, 30+ Generic Tree-sitter, unified orchestrator
│   │   ├── graph/          # Normalized schema (Node, DependencyEdge) & NetworkX CodeKnowledgeGraph
│   │   ├── impact/         # Bounded reverse-BFS impact engine & report models
│   │   ├── rag/            # Chunker, BM25, pgvector, GraphRAG, Hybrid RRF, Reranker, Tools, Security, Verifier, Memory, LangGraph
│   │   ├── services/       # GitHub App, OAuth, Tar-Slip-safe ingestion, Indexer, PR Analyzer
│   │   └── main.py         # CLI impact analysis entrypoint
│   ├── tests/              # Automated pytest suites, RAG retrieval benchmark & prompt-injection evals
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/            # Typed API clients (auth, repositories, pullRequests, graph, chat)
│   │   ├── components/     # Layout, Sidebar, Header, Badge, ProtectedRoute, PrathikshaWidget
│   │   ├── context/        # AuthContext
│   │   ├── pages/          # 11 application pages (Landing, Dashboard, GraphExplorer, ImpactReport, Chat, etc.)
│   │   └── test/           # Vitest unit & integration suites
│   └── package.json
├── sample-repository/      # 17-file JS/JSX ground-truth repository for testing & demos
├── run-backend.bat         # Windows helper to start FastAPI on http://127.0.0.1:8000
└── run-frontend.bat        # Windows helper to start Vite on http://localhost:5173
```

---

## Quickstart

### 1. Environment Setup
Copy `.env.example` to `.env` in `impactintel/` (and `frontend/.env.example` to `frontend/.env`) and configure your credentials (`DATABASE_URL`, `GROQ_API_KEY`, `GITHUB_APP_ID`, `GITHUB_PRIVATE_KEY` / `GITHUB_PRIVATE_KEY_PATH`, `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GITHUB_WEBHOOK_SECRET`, `JWT_SECRET_KEY`).

### 2. Backend Server
```bash
# Activate virtual environment
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1

# Install dependencies
pip install -r backend/requirements.txt

# Start FastAPI server (http://127.0.0.1:8000)
PYTHONPATH=backend uvicorn app.api.app:app --host 127.0.0.1 --port 8000 --reload
```
- **Swagger / OpenAPI Docs:** `http://127.0.0.1:8000/docs`
- **Windows Shortcut:** Run `run-backend.bat`

### 3. Frontend Application
```bash
cd frontend
npm install
npm run dev
```
- **Frontend UI:** `http://localhost:5173`
- **Windows Shortcut:** Run `run-frontend.bat`

### 4. CLI Impact Analysis (Optional)
```bash
# Symbol-level analysis on sample-repository
PYTHONPATH=backend python backend/app/main.py --repo sample-repository --changed src/database/database.js::query

# React component rendering analysis
PYTHONPATH=backend python backend/app/main.py --repo sample-repository --changed src/components/PaymentForm.jsx::PaymentForm
```

---

## Testing & Evaluation

### Backend Tests (`pytest`)
```bash
PYTHONPATH=backend pytest backend/tests/ -v
```
- For low-memory or offline environments without downloading ONNX models, set `USE_HASH_EMBEDDER=1` and `USE_CROSS_ENCODER=0`.
- Standalone benchmarks in `backend/tests/`:
  - `run_rag_eval.py` (`eval_dataset.json`): Frozen `tune` / `held_out` retrieval & negative-case evaluation.
  - `eval_security.py`: Adversarial indirect prompt-injection & benign false-positive evaluation.

### Frontend Tests (`vitest`)
```bash
cd frontend
npm test
```

---

## Team 11 — Dayananda Sagar College of Engineering (CSE-ICB)

Built as a B.E. Mini-Project under the guidance of **Prof. Priyanka A** (Assistant Professor, Dept. of CSE — IoT & Cybersecurity Including Blockchain Technology):

- **Keerthi Yarashi** (`1DS24IC026`) — Graph & AI Developer (Team Lead)
- **Madhusudhan Reddy K** (`1DS24IC030`) — Backend Developer
- **Asra Khanum S** (`1DS24IC011`) — Requirement Analyst & SRS Lead
- **Gangireddy Vigneswar Reddy** (`1DS24IC019`) — Testing & QA Engineer
- **Prathiksha I S** (`1DS24IC043`) — Frontend Developer
