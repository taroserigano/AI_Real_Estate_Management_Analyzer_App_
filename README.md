# PropertyPilot AI

Enterprise AI-powered property operations platform.

## What This Is

PropertyPilot AI is a full-stack platform for property management companies that automates:

- **Lease document intelligence** — Upload lease PDFs, extract key fields, detect risky clauses
- **Property document search (RAG)** — Ask natural language questions across leases, policies, and contracts
- **Lease renewal tracking** — Detect expiring leases, generate alerts, create follow-up tasks
- **Risk & compliance checks** — Flag policy conflicts, missing sections, unusual terms
- **Applicant evaluation** — Rules-based scoring with AI-powered explanation and inconsistency detection
- **Document extraction** — Process pay stubs, bank statements, IDs via Textract
- **Workflow automation** — Temporal-powered workflows for ingestion, review, renewal
- **Real-time UX** — SSE streaming for all long-running operations

## Tech Stack

| Layer          | Technologies                                         |
| -------------- | ---------------------------------------------------- |
| Frontend       | React, Vite, JavaScript                              |
| Backend        | FastAPI, Python                                      |
| AI/LLM         | Amazon Bedrock, LangChain, LangGraph, LlamaIndex     |
| Orchestration  | Temporal, Amazon EventBridge                         |
| Vector Search  | Pinecone, pgvector                                   |
| Search         | OpenSearch                                           |
| Database       | PostgreSQL (SQLAlchemy + Alembic)                    |
| Cache          | Redis                                                |
| Storage        | Amazon S3                                            |
| Doc Processing | Amazon Textract                                      |
| Observability  | OpenTelemetry, Prometheus, Grafana, LangSmith, Ragas |
| Security       | OpenFGA, AWS KMS, AWS Secrets Manager                |
| Testing        | pytest, Playwright                                   |
| Local Dev      | Docker Compose                                       |

## Quick Start

```bash
# 1. Clone and enter the project
cd PropertyPilot-AI

# 2. Copy environment variables
cp .env.example .env

# 3. Start infrastructure (Postgres, Redis, OpenSearch, etc.)
docker compose up -d

# 4. Start backend
cd backend
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000

# 5. Start frontend
cd frontend
npm install
npm run dev
```

## Architecture

```
User → React UI → FastAPI → Services → Integrations (Bedrock, S3, Textract, Pinecone)
                     ↓
                  Temporal (workflow orchestration)
                     ↓
              PostgreSQL / Redis / OpenSearch
```

Key design decisions:

- **Rules-first applicant scoring** — LLM explains, but deterministic rules decide
- **Temporal for workflows** — not ad-hoc async tasks
- **SSE for streaming** — simpler than WebSockets for this use case
- **Clear service layers** — routers → services → repositories → integrations
- **No fake complexity** — every library and pattern earns its place
# AI_Real_Estate_Management_Analyzer_App_
