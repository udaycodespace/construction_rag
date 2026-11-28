<p align="center">
  <img src="assets/construction-rag-banner.svg" width="100%" alt="construction_rag">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/LangGraph-agentic-1C3C3C?style=for-the-badge" alt="LangGraph">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <br>
  <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/Tenant%20isolation-RLS-success?style=flat-square" alt="RLS">
  <img src="https://img.shields.io/badge/Client%20data-masked-black?style=flat-square" alt="Client data masked">
</p>

## Overview

Information on large infrastructure projects is scattered across systems, teams and subcontractors. Construction RAG lets people ask questions in plain language and get answers grounded in the project's own documents, without ever seeing another tenant's data.

It was built for a metro rail client and works over contracts (G**/F****), quality reports (N**), progress reports (D**) and official correspondence.

Typical questions:

- What does this clause in the contract actually say?
- What went wrong in this quality report, and what was the corrective action?
- How is progress trending in the daily reports?
- What was said in correspondence with a given stakeholder?

> [!NOTE]
> **Sensitive data is masked.** Client names, document identifiers and real project data are not part of this repo. Examples use masked values, and the sample corpora are synthetic.

## Team

<img src="https://github.com/udaycodespace.png?size=64" width="44" align="absmiddle" alt="Uday"> &nbsp;**[Uday](https://github.com/udaycodespace)** &nbsp;
![Setup](https://img.shields.io/badge/Setup-0b0f1a?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Windows + Ubuntu](https://img.shields.io/badge/Windows%20%2B%20Ubuntu-444?style=flat-square)
![Mentor](https://img.shields.io/badge/Mentor-ff4a1c?style=flat-square)

Initial phase: project setup, the Docker environment, and making it run on both Windows and Ubuntu. Mentored Nishitha through the build.

<img src="https://github.com/donthi-nishitha-4.png?size=64" width="44" align="absmiddle" alt="Nishitha"> &nbsp;**[Nishitha](https://github.com/donthi-nishitha-4)** &nbsp;
![Core Developer](https://img.shields.io/badge/Core%20Developer-16a34a?style=flat-square)
![Retrieval](https://img.shields.io/badge/Retrieval-4169E1?style=flat-square)
![Agents](https://img.shields.io/badge/Agents-1C3C3C?style=flat-square)
![Security](https://img.shields.io/badge/Security-b91c1c?style=flat-square)
![Evals](https://img.shields.io/badge/Evals-7c3aed?style=flat-square)

Built the core system: hybrid retrieval, the agent, query routing, security and evaluation.

<img src="https://github.com/balacsegprec.png?size=64" width="44" align="absmiddle" alt="Bala Sir"> &nbsp;**[Bala Sir](https://github.com/balacsegprec)** &nbsp;
![Mentor](https://img.shields.io/badge/Mentor-ff4a1c?style=flat-square)
![Project Guide](https://img.shields.io/badge/Project%20Guide-444?style=flat-square)

Project guide and mentor.

## Features

- **Hybrid retrieval:** `pgvector` dense cosine similarity plus PostgreSQL `pg_trgm` keyword matching, merged with Reciprocal Rank Fusion (RRF).
- **Intelligent query routing:** an LLM intent classifier sends each query to the right domain strategy.
- **Agentic orchestration:** a LangGraph state machine checks whether the context is sufficient and retries retrieval up to 3 times before answering.
- **LLM failover:** providers are tried in order (Groq → OpenRouter → Cerebras → Gemini) for high availability.
- **Tenant isolation:** Row-Level Security (RLS) enforces separation at the database engine, not just in application code.
- **Adversarial defenses:** pre-retrieval prompt-injection filters and a semantic-centroid check that blocks off-domain queries.
- **Audit logging:** every request records timestamp, tenant_id, query_hash, retrieved_chunk_ids, response_hash and latency_ms.

## Architecture

```mermaid
flowchart TD
    User --> API[FastAPI Endpoint]
    API --> Security[Adversarial & Injection Filter]
    Security --> Router[LLM Query Router]
    Router -->|Intent| Agent[LangGraph Agent]
    Agent --> Retriever[Hybrid Retriever]

    Retriever --> VectorDB[PostgreSQL pgvector]
    Retriever --> SparseDB[PostgreSQL pg_trgm]
    VectorDB --> RLS[RLS Tenant Isolation]
    SparseDB --> RLS

    RLS --> Fusion[Reciprocal Rank Fusion]
    Fusion --> Eval[Context Sufficiency Evaluator]
    Eval -->|Insufficient and loops < 3| Retriever
    Eval -->|Sufficient or loops >= 3| Generator[Answer Generator]

    Generator --> LLM[Failover LLM]
    LLM --> Audit[Audit Ledger]
    Audit --> Response
```

## Retrieval Pipeline

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant API as FastAPI
    participant Guard as Security Filter
    participant Agent as LangGraph Agent
    participant DB as PostgreSQL (RLS)
    participant LLM as Failover LLM
    participant Audit as Audit Ledger

    User->>API: POST /query (X-API-Key)
    API->>Guard: Check injection patterns and domain
    Guard-->>API: Allowed
    API->>Agent: Route intent
    loop up to 3 attempts
        Agent->>DB: Dense + trigram search (tenant scoped)
        DB-->>Agent: Candidates, fused with RRF
        Agent->>Agent: Is the context sufficient?
    end
    Agent->>LLM: Build prompt and generate
    LLM-->>Agent: Answer (next provider if one fails)
    Agent->>Audit: Hash query, chunks, response
    Agent-->>User: Answer
```

1. **Query processing:** the query is sanitized against injection patterns and checked against a semantic centroid to confirm it belongs to the construction domain.
2. **Retrieval:** the router picks the domain intent, then the retriever runs dense vector search and sparse trigram search in PostgreSQL.
3. **Fusion:** both result sets are merged and scored with a custom RRF algorithm.
4. **Sufficiency check:** an evaluator node decides if the context can answer the query. If not, it retrieves again, up to 3 times.
5. **Generation:** the answer generator builds the prompt and streams it to the LLM. A wrapper tries each provider in turn so an answer is always returned.

## Ingestion Pipeline

1. **Upload:** raw PDFs, JSON and XLSX files are read from the filesystem.
2. **Chunking:** each document type gets its own strategy.
   - **Contracts (G**/F****):** heading-aware semantic splitting.
   - **Quality and progress reports (N** / D**):** structure-aware splitting that keeps IDs attached to their body text.
   - **Correspondence:** paragraph splitting with injected metadata (Ref, Date, From, To).
3. **Embedding:** a local `all-MiniLM-L6-v2` SentenceTransformer produces 384-dimension vectors.
4. **Indexing:** vectors and text go into PostgreSQL, with an `ivfflat` index for `pgvector` and a `GIN` index for `pg_trgm`.

## Security

> [!WARNING]
> API keys are checked against a dictionary held in memory. That is fine for development and demos. Move them to a secrets store or database before any production use.

- **Authentication:** `X-API-Key` header, verified against the configured keys.
- **Multi-tenancy:** PostgreSQL RLS policies, with queries scoped by `SET LOCAL app.current_tenant_id`.
- **Prompt-injection defense:** regex heuristics block common jailbreak patterns before retrieval.
- **Data isolation:** tested with no cross-tenant leakage observed.
- **Audit trail:** queries and retrieved chunks are SHA-256 hashed and appended to both a JSON ledger and a database table.
- **Masked data:** no client names, real identifiers or confidential records are stored in the repo.

## API Reference

| Endpoint | Method | Headers | Body | Description |
| :--- | :--- | :--- | :--- | :--- |
| `/query` | `POST` | `X-API-Key` | `{"query": str, "tenant_id": str, "entity_type_filter": Optional[str]}` | Main RAG query endpoint |

## Technology Stack

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Uvicorn](https://img.shields.io/badge/Uvicorn-499848?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6467F2?style=flat-square)
![Cerebras](https://img.shields.io/badge/Cerebras-F15A29?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![RAGAS](https://img.shields.io/badge/RAGAS-444?style=flat-square)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)

## Project Structure

```text
.
├── src/
│   ├── agents/          # LangGraph orchestration and query routing
│   ├── api/             # FastAPI application and routes
│   ├── chunkers/        # Domain-specific document splitting
│   ├── core/            # DB, LLM, pipeline and security components
│   ├── evals/           # Evaluation metrics
│   └── utils/           # Configuration and environment management
├── scripts/
│   ├── dev/             # Development scripts
│   ├── evaluation/      # Evaluation scripts
│   ├── experiments/     # Experimental stubs
│   ├── ingest/          # Chunking and ingestion scripts
│   └── migration/       # Database migrations
├── data/                # Synthetic sample corpora (no real client data)
├── docs/                # Architecture decisions and planning guides
├── experiments/         # Output logs from experiments
├── tests/               # Pytest suite (unit and integration)
└── docker-compose.yml   # PostgreSQL + pgvector infrastructure
```

## Installation

1. Clone the repository and open it.
2. Create and activate a virtual environment.

   **Ubuntu / macOS**
   ```bash
   python -m venv venv
   source venv/bin/activate
   ```

   **Windows (PowerShell)**
   ```powershell
   python -m venv venv
   venv\Scripts\Activate.ps1
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

Create a `.env` file with:

| Variable | Description | Example |
| :--- | :--- | :--- |
| `POSTGRES_URL` | PostgreSQL connection string | `postgresql://user:password@localhost:5432/db` |
| `GROQ_API_KEY` | Groq API key | `gsk_...` |
| `OPENROUTER_API_KEY` | OpenRouter API key | `sk-or-v1-...` |
| `CEREBRAS_API_KEY` | Cerebras API key | `csk-...` |
| `GEMINI_API_KEY` | Google Gemini API key | `AIza...` |
| `OPENAI_API_KEY` | OpenAI API key (optional) | `sk-...` |
| `HF_TOKEN` | HuggingFace token (optional) | `hf_...` |

## Running Locally

1. Start the database:
   ```bash
   docker compose up -d
   ```
2. Initialize the schema:
   ```bash
   python scripts/reinit_db.py
   ```
3. Start the API:
   ```bash
   uvicorn src.api.main:app --reload
   ```

## Testing

```bash
python -m pytest tests/ -v
```

## Deployment

1. Build the image:
   ```bash
   docker build -t construction-rag .
   ```
2. Run the container:
   ```bash
   docker run -p 8000:8000 --env-file .env construction-rag
   ```

## Performance & Evaluation

From the recorded experiments in `docs/docs_for_planning/Deliverables_Guide_***_FINAL.md`:

| Stage | p95 latency |
| :--- | :--- |
| Embedding (`all-MiniLM-L6-v2`) | ~2.8 ms |
| BM25 search | ~15 ms |
| Vector search | ~0.02 ms |
| RRF fusion | ~2.0 ms |
| LLM generation (Llama 3.1) | ~13.7 s (network dependent) |

Retrieval is fast. Almost all of the latency is the LLM call over the network.

## Future Improvements

- [ ] Host an LLM locally (for example on an L40S GPU) or add prompt caching, to get under the sub-5s latency target.
- [ ] Scale RLS to 50+ subcontractor tenants efficiently.
- [ ] Automate ingestion of weekly correspondence into entity-relation nodes in the database.