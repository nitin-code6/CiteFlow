<div align="center">

# 🔍 CiteFlow

### *Production-Grade Multi-Tenant Hybrid RAG Engine with Reciprocal Rank Fusion, Grounded `[N]` Citations & LLM-as-Judge Verification*

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](./Dockerfile)
[![CI](https://github.com/nitin-code6/CiteFlow/actions/workflows/test.yml/badge.svg)](https://github.com/nitin-code6/CiteFlow/actions/workflows/test.yml)
[![Code Style: Ruff](https://img.shields.io/badge/Code_Style-Ruff-000000?style=for-the-badge&logo=ruff&logoColor=white)](https://github.com/astral-sh/ruff)
[![Type Checked: mypy strict](https://img.shields.io/badge/Typed-mypy_strict-blueviolet?style=for-the-badge)](https://mypy-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](./LICENSE)

<br/>

<p align="center">
  <strong>CiteFlow</strong> is a multi-tenant Retrieval-Augmented Generation (RAG) platform engineered for <strong>verifiable accuracy over blind generation</strong>. It fuses dense vector embeddings and sparse BM25 keyword search via <strong>Reciprocal Rank Fusion (RRF)</strong>, enforces strict per-user tenant isolation, verifies every inline <code>[N]</code> citation with an automated <strong>LLM-as-judge</strong>, and short-circuits low-confidence queries behind a deterministic <em>"I don't know."</em> gate.
</p>

<p align="center">
  <a href="#-core-highlights">Highlights</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-mathematical-foundations">Math & Scoring</a> •
  <a href="#-api-reference">API Reference</a> •
  <a href="#-cli-reference">CLI</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-architecture-decision-records">ADRs</a>
</p>

</div>

---

## 📊 At a Glance

<table align="center">
  <tr>
    <td align="center" width="25%"><h3>Hybrid RRF</h3>Dense Cosine + Sparse BM25 fused with rank-based RRF (k=60)</td>
    <td align="center" width="25%"><h3>Zero-Trust Citations</h3>Every claim cites [N] &amp; is audited by an LLM judge</td>
    <td align="center" width="25%"><h3>Tenant Scoped</h3>Per-user filtering applied <em>before</em> top-K retrieval</td>
    <td align="center" width="25%"><h3>80%+ Coverage Gate</h3>Automated CI with pytest, strict mypy &amp; ruff checks</td>
  </tr>
</table>

---

## ✨ Core Highlights

- **Hybrid Retrieval (Dense + BM25 + RRF)**: Combines semantic similarity (`text-embedding-3-small`) with lexical precision (`BM25Okapi`) via rank-based **Reciprocal Rank Fusion ($k = 60$)** — eliminating brittle cross-query score calibration.
- **Pluggable Reranking Layer**: Supports zero-overhead `NoOpReranker`, pointwise `LLMReranker` (`gpt-4o-mini` default), or local `CrossEncoderReranker` (`sentence-transformers` optional extra).
- **Grounded Generation & LLM-as-Judge Verifier**: Forces the generator to ground every factual claim with `[N]` chunk markers. An independent LLM judge then audits each citation against its source text to compute `citation_accuracy`.
- **Hard `"I Don't Know."` Safety Gate**: When `retrieval_confidence < 0.35` (or zero chunks match), CiteFlow short-circuits immediately *before* calling the generator — preventing hallucinations and saving tokens.
- **Three Swappable Chunking Strategies**: Switch between `fixed`, `recursive` (default), and embedding-powered `semantic` chunking via config (`RAG_CHUNKING_STRATEGY`), with strategy-namespaced indexes for apples-to-apples evaluation.
- **Zero-Cost Deduplication & Atomic Versioning**: Pre-extraction `SHA-256` hashing skips identical re-uploads at zero token cost; semantic chunk deduplication prunes near-duplicate chunks ($\cos \ge 0.95$); document updates build new embeddings fully before atomically swapping index files.
- **Strict Multi-Tenant Isolation**: Relational metadata lives in **PostgreSQL** (`asyncpg` connection pool + SSL in production) or **SQLite** locally; search filters eligible chunk IDs by `user_id` *before* top-K retrieval.
- **Bundled Web Studio UI & CLI**: Zero-framework Vanilla JS/CSS console served at `/app`, interactive Swagger docs at `/docs`, and a `Click` CLI (`rag`) for offline ingestion and golden-set evaluation.

---

## 🏗 System Architecture

```mermaid
flowchart TB
    subgraph Client["Multi-Tenant Client Layer"]
        UI["CiteFlow Web Studio (/app)"]
        API_Client["REST / CLI Clients"]
    end

    subgraph Gateway["FastAPI Gateway & Security"]
        Auth["JWT Auth (PyJWT) & Per-User/IP Rate Limiter"]
        DocMgr["Document Manager (SHA-256 Dedup & Atomic Swap)"]
    end

    subgraph Ingestion["Ingestion & Storage Pipeline"]
        Loaders["Loaders: PDF · HTML · Markdown · TXT"]
        Chunkers["Swappable Chunkers: Fixed · Recursive · Semantic"]
        CosDedup["Cosine Dedup (>= 0.95) & Batch Embeddings"]
        DB[("PostgreSQL / SQLite\nUsers, Docs, Versions, Usage, History")]
        DenseStore[("Dense Index\n(NumPy Cosine + JSON)")]
        SparseStore[("Sparse Index\n(BM25Okapi + JSON)")]
    end

    subgraph QueryEngine["CiteFlow RAG Engine"]
        Filter["Tenant & Document Pre-Filter (user_id)"]
        DenseRet["Dense Top-20"]
        SparseRet["Sparse BM25 Top-20"]
        RRF["Reciprocal Rank Fusion (k = 60)"]
        Rerank["Reranker (LLM / Cross-Encoder / None)"]
        Gate{"retrieval_conf >= 0.35?"}
        IDK["Short-Circuit: 'I don't know.'"]
        Gen["Grounded Generator ([1][2] Citations)"]
        Judge["LLM-as-Judge Citation Verifier"]
        Resp["Verified Answer + Composite Confidence"]
    end

    UI --> Auth
    API_Client --> Auth
    Auth --> DocMgr
    Auth --> Filter

    DocMgr --> Loaders --> Chunkers --> CosDedup
    CosDedup --> DenseStore
    CosDedup --> SparseStore
    DocMgr --> DB

    Filter --> DenseRet
    Filter --> SparseRet
    DenseStore --> DenseRet
    SparseStore --> SparseRet
    DenseRet --> RRF
    SparseRet --> RRF
    RRF --> Rerank --> Gate

    Gate -- No --> IDK
    Gate -- Yes --> Gen --> Judge --> Resp
    Judge -. Audit & Tokens .-> DB
```

---

## 🧮 Mathematical Foundations

CiteFlow makes retrieval quality, refusal safety, and answer trust **observable and deterministic**:

### 1. Reciprocal Rank Fusion (RRF)
Instead of normalizing incompatible raw dense cosine scores $[-1, 1]$ against unbounded BM25 scores $[0, \infty)$, CiteFlow fuses rankings by position:

$$\text{RRF}(d) = \sum_{r \in \{\text{dense}, \text{bm25}\}} \frac{1}{k + \text{rank}_r(d)}$$

*(Default $k = 60$, configurable via `RAG_RRF_K`)*

### 2. Retrieval Confidence
Post-rerank chunk scores are aggregated so a single authoritative chunk is not unfairly suppressed by lower-ranked tail context:

$$\text{retrieval\_confidence} = \max\left(0.75 \cdot s_{\text{top}},\; 0.70 \cdot s_{\text{top}} + 0.30 \cdot \bar{s}\right)$$

If $\text{retrieval\_confidence} < \text{RAG\_IDK\_RETRIEVAL\_THRESHOLD}$ (`0.35`), CiteFlow halts generation and returns `"I don't know."`.

### 3. Composite Confidence
Every answered query blends retrieval quality with verified citation fidelity:

$$\text{composite\_confidence} = w \cdot \text{citation\_accuracy} + (1 - w) \cdot \text{retrieval\_confidence}$$

*(Default $w = 0.5$, configurable via `RAG_JUDGE_WEIGHT`)*

---

## 🔐 Multi-Tenant Isolation & Atomic Updates

1. **Foreign-Keyed Relational Schema** (`src/rag/db/schema.py`):
   - `users`: Salted password hashes, roles, and unique email constraints.
   - `documents`: Owned by `users(id)` with cascade deletes and current version pointers.
   - `document_versions`: Immutable revision audit log (`sha256`, chunk counts, strategy).
   - `usage_records`: Per-user daily token and query metering.
   - `query_history`: End-to-end query audit logs tracking confidence, latency, tokens, and IDK refusals.
2. **Pre-Retrieval Tenant Filtering**:
   - Allowed chunk IDs for the authenticated `user_id` are resolved *before* dense cosine and BM25 scoring execute — preventing another tenant's documents from displacing a user's top-K results. Unowned CLI-ingested chunks remain hidden from web users.
3. **Atomic Index Persistence**:
   - Index mutations write to temporary files and swap atomically on disk. Corrupted index files are quarantined as `<name>.corrupt` rather than silently overwritten.

---

## 🛠 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & API** | Python 3.11+, FastAPI, Uvicorn, Pydantic v2, Pydantic Settings, Click, Structlog, Tenacity |
| **Retrieval & NLP** | OpenAI Embeddings (`text-embedding-3-small`), `rank-bm25`, NumPy, `tiktoken`, `pypdf`, BeautifulSoup4, Sentence-Transformers *(optional)* |
| **Database & Auth** | PostgreSQL 16 (`asyncpg`), SQLite (local dev), PyJWT (`HS256`), In-Memory Sliding Window Rate Limiter |
| **Frontend Studio** | Semantic HTML5, Vanilla CSS Design System, Modular ES6 JavaScript (zero bundler bloat) |
| **Quality & DevOps** | `pytest`, `pytest-asyncio`, `pytest-cov` (80% gate), `respx`, `mypy --strict`, `ruff`, Docker, GitHub Actions, Render Blueprint |

---

## 🚀 Quick Start

### Prerequisites
- **Python 3.11+** (or **Docker & Docker Compose**)
- **OpenAI API Key**

### 1. Local Development Setup

```bash
# Clone the repository
git clone https://github.com/nitin-code6/CiteFlow.git
cd CiteFlow

# Create & activate virtual environment
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows (PowerShell):
.venv\Scripts\Activate.ps1

# Install package in editable mode with dev tooling
pip install --upgrade pip
pip install -e ".[dev]"
```

### 2. Configure Environment

```bash
cp .env.example .env
```

Update `.env` with your credentials:

```env
RAG_OPENAI_API_KEY=sk-...
RAG_ADMIN_EMAIL=admin@citeflow.dev
RAG_ADMIN_PASSWORD=change-me-strong-password
RAG_JWT_SECRET=replace-with-a-random-64-char-secret
```

### 3. Run CiteFlow

```bash
rag serve
```
*Or via Python module:* `python -m rag.cli serve`

- **CiteFlow Web Studio:** [http://localhost:8100/app](http://localhost:8100/app)
- **Interactive API Docs (Swagger):** [http://localhost:8100/docs](http://localhost:8100/docs)
- **Health Check:** [http://localhost:8100/health](http://localhost:8100/health)

### 4. Run with Docker Compose

```bash
docker compose up --build
```

- **Nginx Web Studio:** [http://localhost:8501](http://localhost:8501)
- **FastAPI Backend:** [http://localhost:8100](http://localhost:8100)

---

## 📡 API Reference

All `/v1/*` routes (except `POST /v1/auth/login`) require `Authorization: Bearer <token>` and enforce per-user/IP rate limiting (`60 req/min`).

### Endpoints

| Category | Method | Endpoint | Description |
| :--- | :--- | :--- | :--- |
| **Auth** | `POST` | `/v1/auth/login` | Authenticate credentials and issue JWT access token |
| **Auth** | `GET` | `/v1/auth/me` | Fetch authenticated user profile |
| **Documents** | `GET` | `/v1/documents` | List caller's indexed documents |
| **Documents** | `POST` | `/v1/documents` | Upload & index (`PDF`, `HTML`, `MD`, `TXT`) with SHA-256 dedup |
| **Documents** | `GET` | `/v1/documents/{id}` | Retrieve document metadata & current version |
| **Documents** | `PUT` | `/v1/documents/{id}` | Atomic re-index (embeds new chunks before swapping index) |
| **Documents** | `DELETE` | `/v1/documents/{id}` | Delete document, raw file, and associated index chunks |
| **Documents** | `GET` | `/v1/documents/{id}/versions` | Inspect full revision audit trail |
| **Query** | `POST` | `/v1/ask` | Run hybrid search, generate cited answer & verify via LLM judge |
| **Telemetry** | `GET` | `/v1/history` | List user query audit logs (confidence, latency, IDK flags) |
| **Telemetry** | `GET` | `/v1/usage` | View 30-day token and query metering |
| **System** | `GET` | `/health` | Database backend status and dense/sparse chunk counts |

### Sample Query Request & Response

```bash
curl -X POST http://localhost:8100/v1/ask \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"question": "How does Reciprocal Rank Fusion work?"}'
```

```json
{
  "request_id": "req_84ef81c2",
  "question": "How does Reciprocal Rank Fusion work?",
  "text": "Reciprocal Rank Fusion (RRF) merges ranked lists from dense and sparse retrievers using 1 / (k + rank) [1], removing the need for brittle score normalization across retrievers [2].",
  "citations": [
    {
      "marker": "[1]",
      "chunk_id": "chunk_9df8a3",
      "source": "docs/ADR-002-rrf-fusion.md",
      "title": "ADR-002: Reciprocal Rank Fusion",
      "quote": "Reciprocal Rank Fusion (RRF) is the canonical version: Σ 1 / (k + rank_i)."
    }
  ],
  "retrieval_confidence": 0.88,
  "citation_accuracy": 1.0,
  "composite_confidence": 0.94,
  "is_idk": false,
  "model": "gpt-4o",
  "latency_ms": 1420,
  "tokens_used": 3127
}
```

---

## 💻 CLI Reference

The bundled `rag` CLI supports offline ingestion, querying, and evaluation benchmarks:

```bash
# Ingest a directory of PDF, HTML, Markdown, or TXT documents
rag ingest --path ./docs/

# Run a grounded query with inline citation output
rag ask --question "Why does CiteFlow use a hard IDK gate?"

# Execute the golden Q&A evaluation suite
rag eval --cases eval/golden_qa.jsonl

# Launch the API & Web Studio server
rag serve --host 0.0.0.0 --port 8100

# Inspect resolved runtime configuration
rag config
```

---

## ☁️ One-Click Cloud Deployment (Render)

CiteFlow ships with an Infrastructure-as-Code [`render.yaml`](./render.yaml) Blueprint provisioning:
1. **Managed PostgreSQL 16** (`rag-postgres`) with automated backups and private networking.
2. **Containerized FastAPI Web Service** (`citeflow`) with a persistent 10 GB `/data` disk for vector/BM25 indexes and raw uploads.

**Deploy steps:**
1. Open [Render Dashboard](https://dashboard.render.com/) → **New +** → **Blueprint**.
2. Connect your `nitin-code6/CiteFlow` repository.
3. Supply `RAG_OPENAI_API_KEY` and `RAG_ADMIN_PASSWORD` (`RAG_JWT_SECRET` is auto-generated).
4. Verify live health at `https://<your-app>.onrender.com/health` and UI at `/app`.

---

## ⚙️ Configuration Reference

All settings support `RAG_*` environment overrides (validated at startup via Pydantic):

| Variable | Default | Description |
| :--- | :--- | :--- |
| `RAG_OPENAI_API_KEY` | *(required)* | OpenAI API key |
| `RAG_DATABASE_URL` | `""` | PostgreSQL URL (auto-falls back to SQLite `./data/rag.db` when empty) |
| `RAG_ENV` | `development` | `development` or `production` (blocks startup if placeholder JWT secret is used) |
| `RAG_EMBEDDING_MODEL` | `text-embedding-3-small` | Dense vector embedding model |
| `RAG_GENERATION_MODEL` | `gpt-4o` | Primary answer synthesis model |
| `RAG_JUDGE_MODEL` | `gpt-4o-mini` | Citation verification judge model |
| `RAG_CHUNKING_STRATEGY` | `recursive` | `fixed`, `recursive`, or `semantic` |
| `RAG_CHUNK_SIZE_TOKENS` | `512` | Maximum tokens per chunk |
| `RAG_CHUNK_OVERLAP_TOKENS` | `64` | Token overlap between adjacent chunks |
| `RAG_DEDUP_COSINE_THRESHOLD` | `0.95` | Cosine similarity cutoff for semantic chunk deduplication |
| `RAG_DENSE_TOP_K` | `20` | Candidate count retrieved from dense index |
| `RAG_SPARSE_TOP_K` | `20` | Candidate count retrieved from BM25 index |
| `RAG_RRF_K` | `60` | Smoothing constant for RRF ranking |
| `RAG_FINAL_TOP_K` | `5` | Top reranked chunks injected into generator context |
| `RAG_IDK_RETRIEVAL_THRESHOLD` | `0.35` | Minimum retrieval confidence required before answering |
| `RAG_JUDGE_WEIGHT` | `0.5` | Weight of `citation_accuracy` in `composite_confidence` |
| `RAG_JWT_SECRET` | *(placeholder)* | HMAC signing secret (**enforced non-default in production**) |
| `RAG_CORS_ALLOWED_ORIGINS` | `""` | Comma-separated external origins allowed (empty = same-origin only) |

---

## 📂 Project Structure

```text
CiteFlow/
├── .github/workflows/test.yml   # Matrix CI (Python 3.11 & 3.12, ruff, mypy, pytest)
├── docs/                        # Architecture Decision Records (ADR-001 to ADR-003)
├── eval/golden_qa.jsonl         # Golden evaluation dataset
├── examples/example_query.py    # Programmatic Python SDK usage example
├── frontend/                    # Bundled CiteFlow Web Studio SPA (Vanilla JS + CSS)
├── src/rag/
│   ├── api/                     # FastAPI app factory & /v1 routes (auth, docs, query, usage)
│   ├── auth/                    # PyJWT security helpers & route dependencies
│   ├── db/                      # PostgreSQL / SQLite abstraction, schema DDL & repositories
│   ├── generation/              # Grounded answerer, citation parser, LLM judge & confidence
│   ├── ingestion/               # Loaders (PDF/HTML/MD/TXT), chunkers & DocumentManager
│   ├── middleware/              # Per-user / per-IP sliding window rate limiter
│   ├── retrieval/               # Dense + BM25 HybridRetriever, RRF fusion & rerankers
│   ├── storage/                 # Atomic raw file storage
│   ├── store/                   # JSON-backed DenseVectorStore & BM25Store
│   ├── cli.py                   # Click CLI entrypoint (`rag`)
│   ├── config.py                # Pydantic settings & startup validation
│   ├── engine.py                # Stateless end-to-end RagEngine pipeline
│   └── models.py                # Strict Pydantic v2 domain contracts
├── tests/                       # Deterministic unit, API, security & regression test suite
├── Dockerfile                   # Non-root production container image
├── docker-compose.yml           # Local multi-container stack (API + Nginx UI)
├── render.yaml                  # Render IaC deployment Blueprint
├── Makefile                     # Developer shortcuts (`make check`, `make serve`, etc.)
└── pyproject.toml               # Package metadata, dependencies, mypy & coverage config
```

---

## 🧪 Testing & Quality Assurance

CiteFlow runs **100% deterministic offline tests** using `httpx.MockTransport` and hash-based pseudo-embeddings (zero external API calls during CI), enforcing strict typing and an **80% minimum branch coverage gate**:

```bash
# Run full quality suite (lint + strict types + tests with coverage)
make check

# Or run checks individually:
ruff check src tests
ruff format --check .
mypy src
pytest -v --cov
```

---

## 📘 Architecture Decision Records

Key design choices and engineering trade-offs are documented in `docs/`:

- [**ADR-001: Three Swappable Chunking Strategies**](docs/ADR-001-three-chunking-strategies.md) — Why `fixed`, `recursive`, and `semantic` share one `Chunker` ABC with strategy-namespaced indexes.
- [**ADR-002: Reciprocal Rank Fusion over Score Blending**](docs/ADR-002-rrf-fusion.md) — Why rank-based fusion ($k=60$) outperforms min-max/z-score normalization across dense and BM25 retrievers.
- [**ADR-003: Composite Confidence & Hard IDK Gate**](docs/ADR-003-confidence-and-idk.md) — Why retrieval refusal precedes generation and how `retrieval_confidence` blends with `citation_accuracy`.

---

## ⚠️ Known Limitations & Engineering Trade-offs

- **In-Process Vector Index**: Embeddings persist to JSON (`dense.json` / `sparse.json`) and evaluate exact cosine similarity in NumPy — optimal for single-node corpora up to tens of thousands of chunks, rather than distributed multi-million-vector clusters (for which optional Qdrant hooks are stubbed).
- **Two-Store Boundary**: PostgreSQL stores relational records while chunks persist in atomic JSON index files rather than a single ACID transaction.
- **Heuristic Confidence Scores**: The `0.35` IDK threshold and `0.7 / 0.3` retrieval blend are engineered heuristics rather than Platt-calibrated probabilities.
- **Text-Focused Ingestion**: Supports native PDF, HTML, Markdown, and plain text without OCR for scanned images or multi-turn conversational memory.

---

## 👨‍💻 Author

<div align="center">

**Nitin Kumar**

[![GitHub](https://img.shields.io/badge/GitHub-nitin--code6-181717?style=for-the-badge&logo=github)](https://github.com/nitin-code6)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nitbit07-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/nitbit07)
[![Portfolio](https://img.shields.io/badge/Portfolio-nitincode.vercel.app-2b5797?style=for-the-badge)](https://nitincode.vercel.app/)
[![Email](https://img.shields.io/badge/Email-nitbit710%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nitbit710@gmail.com)

</div>

---

## 📄 License

Licensed under the **MIT License**. See [LICENSE](./LICENSE) for details.
