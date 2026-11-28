<p align="center">
  <img src="assets/construction-rag-banner.svg" width="100%" alt="construction_rag">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-In%20Progress-orange?style=for-the-badge" alt="Status: In Progress">
  <img src="https://img.shields.io/badge/ETA-2027%20(open%20source)-blue?style=for-the-badge" alt="ETA 2027">
  <br>
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" alt="LangGraph">
  <img src="https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu">
</p>

> [!NOTE]
> **Status: 🚧 In progress.** Planned to go open source in **2027**. It is a general construction-domain project, not tied to any one client.

## What It Does

Construction RAG answers questions about a project's own documents: contracts, quality reports, progress reports and correspondence. Each answer is grounded in retrieved text, and each tenant only ever sees its own data.

Example questions:

- What does this contract clause say?
- What went wrong in this quality report, and what was the fix?
- How is progress trending across the daily reports?
- What was said in correspondence with a given stakeholder?

## How It Works

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant API as FastAPI
    participant Guard as Security Filter
    participant Agent as LangGraph Agent
    participant DB as PostgreSQL (RLS)
    participant LLM as Failover LLM
    participant Audit as Audit Log

    User->>API: POST /query (X-API-Key)
    API->>Guard: Check for prompt injection and off-domain queries
    Guard-->>API: Allowed
    API->>Agent: Classify intent and route
    loop up to 3 attempts
        Agent->>DB: Vector + keyword search (tenant scoped)
        DB-->>Agent: Results merged with RRF
        Agent->>Agent: Is the context enough to answer?
    end
    Agent->>LLM: Generate answer (next provider if one fails)
    LLM-->>Agent: Answer
    Agent->>Audit: Store hashes of query, chunks and answer
    Agent-->>User: Answer
```

- **Hybrid search:** `pgvector` cosine similarity plus `pg_trgm` keyword matching, merged with Reciprocal Rank Fusion.
- **Retry loop:** if the context isn't enough, the agent searches again, up to 3 times, before answering.
- **LLM failover:** Groq → OpenRouter → Cerebras → Gemini, tried in that order.
- **Tenant isolation:** PostgreSQL Row-Level Security, set per query with `SET LOCAL app.current_tenant_id`.
- **Defenses:** regex prompt-injection filter, and a semantic check that blocks queries outside the construction domain.
- **Audit log:** each request stores timestamp, tenant_id, query_hash, retrieved_chunk_ids, response_hash and latency_ms.

## Ingestion

Documents (PDF, JSON, XLSX) are split with a chunker per type, embedded with `all-MiniLM-L6-v2` (384 dimensions) and stored in PostgreSQL with an `ivfflat` index for vectors and a `GIN` index for keywords.

| Document type | Chunking |
| :--- | :--- |
| Contracts | Splits by heading |
| Quality and progress reports | Splits by structure, keeping each ID with its body |
| Correspondence | Splits by paragraph, adding Ref, Date, From and To |

## Quick Start

You need Python 3.12+ and Docker.

```bash
# 1. Environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env            # then fill in your keys

# 2. Database
docker compose up -d
python scripts/reinit_db.py

# 3. API
uvicorn src.api.main:app --reload
```

| `.env` variable | Required | Description |
| :--- | :--- | :--- |
| `POSTGRES_URL` | Yes | e.g. `postgresql://user:password@localhost:5432/db` |
| `GROQ_API_KEY` | Yes | First LLM provider |
| `OPENROUTER_API_KEY` | Yes | Second provider |
| `CEREBRAS_API_KEY` | Yes | Third provider |
| `GEMINI_API_KEY` | Yes | Last provider |
| `OPENAI_API_KEY` | No | Optional |
| `HF_TOKEN` | No | Optional |

Send a query:

```bash
curl -X POST http://localhost:8000/query \
  -H "X-API-Key: <your-key>" \
  -H "Content-Type: application/json" \
  -d '{"query": "What does the payment clause say?", "tenant_id": "tenant_a"}'
```

`entity_type_filter` is an optional string in the body that limits results to one document type.

**Run with Docker instead:**

```bash
docker build -t construction-rag .
docker run -p 8000:8000 --env-file .env construction-rag
```

The container needs a reachable PostgreSQL, set through `POSTGRES_URL`.

**Tests:** `python -m pytest tests/ -v`

> [!WARNING]
> API keys are checked against an in-memory dictionary. That is fine for development, but not for production.

## Project Structure

```text
.
├── src/
│   ├── agents/        # LangGraph orchestration and query routing
│   ├── api/           # FastAPI app and routes
│   ├── chunkers/      # Per-document-type splitting
│   ├── core/          # DB, LLM, pipeline and security
│   ├── evals/         # Evaluation metrics
│   └── utils/         # Config and environment
├── scripts/           # dev, evaluation, experiments, ingest, migration
├── evaluation/        # Evaluation runs
├── experiments/       # Experiment logs
├── data/              # Synthetic sample documents
├── docs/              # Decisions and planning guides
├── tests/             # Unit and integration tests
├── assets/            # README images
├── Dockerfile
├── docker-compose.yml # PostgreSQL + pgvector
├── .env.example
└── requirements.txt
```

## Performance

Retrieval takes tens of milliseconds at p95 (embedding ~2.8 ms, keyword search ~15 ms, RRF ~2 ms). The LLM call dominates at ~13.7 s with Llama 3.1, which depends on the network. The target is under 5 s.

## Roadmap

- [ ] Get answer latency under 5 s (local GPU hosting or prompt caching)
- [ ] Scale RLS to 50+ tenants
- [ ] Turn weekly correspondence into entity-relation nodes automatically
- [ ] Move API keys to a secrets store
- [ ] Add a LICENSE and CONTRIBUTING guide, then open source in 2027

## Contributors 👥

<p align="center">
  <a href="https://github.com/udaycodespace"><img src="assets/contrib-uday.svg" width="32%" alt="Uday, setup and mentor"></a>
  <a href="https://github.com/donthi-nishitha-4"><img src="assets/contrib-nishitha.svg" width="32%" alt="Nishitha, core developer"></a>
  <a href="https://github.com/balacsegprec"><img src="assets/contrib-bala.svg" width="32%" alt="Bala Sir, mentor and guide"></a>
</p>

<p align="center">Thank you for making construction_rag better. 💙</p>
