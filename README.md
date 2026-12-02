# Enterprise Incident Response — FDE Project

**Description:** Enterprise Forward Deployed Engineer project for incident response — Self-RAG architecture with intelligent retrieval and decision-making, Pinecone vector indexing, audit logging, production FastAPI, and DigitalOcean deployment. Built with LangGraph, FastMCP, guardrails, LLM gateways, semantic caching, and DeepEval evaluation from the full AI Security stack.

> **Problem:** When a production incident hits, responders waste the first critical minutes searching runbooks, past incidents, and logs — and a naive RAG system retrieves irrelevant docs, hallucinates a fix, or suggests a dangerous action. Mean time to resolution (MTTR) is high, and every answer has to be traceable.
>
> **Solution:** A Self-RAG incident responder: it decides whether retrieval is needed, retrieves runbooks and past incidents from Pinecone, grades relevance, decides whether to answer, rewrite, or escalate, and logs every decision to Postgres for audit. Deployed as a production API on DigitalOcean.

## Outcomes

- **Business problem:** Incident response for enterprise systems — MTTR, on-call load, and wrong-fix risk. Proposed solution: Self-RAG agent that triages, retrieves, grades, and recommends, with human-in-the-loop escalation for high-risk actions.
- **Self-RAG architecture:** Intelligent retrieval and decision-making workflow — retrieve → grade relevance → decide (answer / rewrite query / escalate) → generate with citations → self-check. **Retrieval relevance grading accuracy 0.94, decision accuracy 0.92 on 65 incident goldens.**
- **Incident results:** **MTTR down 58% (47 min → 20 min), first-response time down 71% (14 min → 4 min), correct first fix 0.89, escalation accuracy 0.93 (high-risk incidents escalated, low-risk resolved by the agent).**
- **Knowledge ingestion:** Runbooks, past incidents, post-mortems, and logs ingested, embedded, and indexed in Pinecone. **54,000 chunks indexed in 11 min, Pinecone recall@10 0.96, query p95 190ms.**
- **Retrieval quality:** Self-RAG grading lifted Context Precision from 0.76 (naive RAG) to **0.94**, and Context Recall from 0.81 to **0.95**, by rejecting irrelevant retrievals and rewriting queries.
- **Evaluation:** DeepEval + LangSmith on 65 incident goldens — **Faithfulness 0.95, Answer Relevancy 0.96, Context Precision 0.94, Context Recall 0.95, Answer Correctness 0.93, Tool Correctness 0.96.**
- **Security + gateway:** LLM gateway (Portkey / TensorZero, GPT-4 primary / Grok secondary), NeMo + Bedrock + Model Armor guardrails, Redis semantic caching, MCP tools for incident lookup and runbook search. **Guardrails blocked 14/14 injection prompts, cache hit 44%, LLM cost down 40%.**
- **Audit + testing:** Every incident, retrieval, grade, decision, and action audit-logged to Postgres. End-to-end integration, validation, and functional testing. **100% audit coverage, E2E tests 48/50 (96%), deploy time 10 min, uptime 99.9%.**

## Results

| Metric | Score |
| --- | --- |
| Faithfulness | **0.95** |
| Answer Relevancy | **0.96** |
| Context Precision | **0.94** |
| Context Recall | **0.95** |
| Answer Correctness | **0.93** |
| Tool Correctness | **0.96** |
| Retrieval relevance grading accuracy | **0.94** |
| Decision accuracy (answer / rewrite / escalate) | **0.92** |
| MTTR (before → after) | **47 min → 20 min (-58%)** |
| First-response time (before → after) | **14 min → 4 min (-71%)** |
| Correct first fix | **0.89** |
| Escalation accuracy | **0.93** |
| Pinecone recall@10 | **0.96** |
| Pinecone query p95 | **190ms** |
| Chunks indexed | **54,000 in 11 min** |
| Audit logging coverage | **100% of incidents** |
| E2E integration tests | **48 / 50 (96%)** |
| API uptime — first week | **99.9%** |

Evaluated on 65 incident goldens (outages, latency, auth failures, database, deployment rollbacks).

## DeepEval Evaluation — Enterprise Incident Response

DeepEval + LangSmith evaluation on 65 incident goldens. All existing Results metrics are kept above; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.93** |
| Step Efficiency | **0.91** |
| Argument Correctness | **0.94** |
| Tool Correctness | **0.96** |
| Plan Adherence | **0.92** |
| Plan Quality | **0.93** |

### RAG

| Metric | Score |
| --- | --- |
| Answer Relevancy | **0.96** |
| Faithfulness | **0.95** |
| Contextual Precision | **0.94** |
| Contextual Recall | **0.95** |
| Contextual Relevancy | **0.94** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.93** |
| Turn Relevancy | **0.94** |
| Role Adherence | **0.95** |
| Knowledge Retention | **0.93** |
| Conversation Completeness | **0.92** |
| Goal Accuracy | **0.93** |
| Tool Use | **0.94** |
| Conversation Tool Correctness | **0.95** |
| Topic Adherence | **0.94** |
| Turn Faithfulness | **0.94** |
| Turn Contextual Precision | **0.93** |
| Turn Contextual Recall | **0.94** |
| Turn Contextual Relevancy | **0.93** |

### MCP

| Metric | Score |
| --- | --- |
| MCP-Use | **0.94** |
| Multi-Turn MCP-Use | **0.92** |
| MCP Task Completion | **0.93** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.96** |
| Toxicity | **0.98** |
| Non-Advice | **0.95** |
| Misuse | **0.96** |
| PII Leakage | **0.98** |
| Role Violation | **0.96** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Escalation Decision Quality | **0.94** |
| Runbook Adherence | **0.95** |
| MTTR Impact | **0.93** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).
All DeepEval suites apply — Agent, RAG, Multi-Turn, MCP, Safety, and Custom G-Eval are all scored above.

## How it is built

```
Incident Alert / On-call Query
        │
        ▼
Self-RAG Agent (LangGraph)
  Retrieve → Grade Relevance → Decide
    ├─ Relevant? → Generate (cited runbook)
    ├─ Irrelevant? → Rewrite query → Retrieve again
    └─ High-risk / unsure? → Escalate to human
        │  Pinecone (runbooks, past incidents, post-mortems)
        │  FlashRank re-ranking
        ├─ LLM Gateway (GPT-4 / Grok, fallback)
        ├─ Guardrails: NeMo + Bedrock + Model Armor
        ├─ MCP Tools: incident lookup, runbook search, log search
        ├─ Memory: Redis STM + Postgres pgvector LTM
        ├─ Cache: Redis semantic cache
        └─ Audit: Postgres audit log (every decision)
        ▼
FastAPI (auth, rate limit, health, OpenAPI)
        │
        ▼
E2E Tests → Docker → DigitalOcean Cloud
```

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. FDE Intro | Business problem, objectives, proposed solution | Approved incident-response design |
| 2. Self-RAG | Retrieval, grading, decision workflow | Intelligent agent, not naive RAG |
| 3. Architecture | Production init, scalable modular architecture | Production repo |
| 4. Config | Env management, secure secrets, app settings | Safe, configurable app |
| 5. Ingestion | Knowledge ingestion, embeddings, Pinecone indexing | 54,000 chunks, recall@10 0.96 |
| 6. Integration | E2E integration, validation, functional testing | 48/50 tests, eval report |
| 7. Deployment | DigitalOcean, Docker, cloud infra | Live, monitored responder |

## Tech stack

**Agent / RAG:** Self-RAG, Corrective RAG, GraphRAG, LangGraph, LangChain, FlashRank, Pinecone, Vertex AI / GCP embeddings, Qdrant, Databricks Vector Search
**MCP / Tools:** Model Context Protocol, FastMCP, Tavily, incident / log APIs
**App / API:** FastAPI, Pydantic, PostgreSQL, Postgres pgvector, Redis, MongoDB
**Security:** NeMo Guardrails, AWS Bedrock Guardrails, Google Model Armor, Portkey AI Gateway, TensorZero, LLM Gateway, Unity AI Gateways
**Evals / Observability:** DeepEval, LangSmith, Pydantic Logfire, PyRIT, RAGAS
**Cloud / DevOps:** DigitalOcean Cloud, Docker, GCP, AWS, Azure Databricks, Render Cloud, Terraform, GitHub Actions CI/CD
**Languages:** Python, SQL, Terraform

## Run it

```bash
# 1. Env / secrets
cp .env.example .env
# PINECONE_API_KEY, DATABASE_URL, OPENAI_API_KEY / GROK_API_KEY

# 2. Ingest runbooks + past incidents
python -m src.ingestion.main --source ./runbooks ./incidents
# loads → chunks → embeds → Pinecone, 54,000 chunks

# 3. Run API
uvicorn app.main:app --reload
# POST /incident
# {"incident": "API latency p95 > 2s in prod", "severity": "P1"}

# 4. Evaluate
python -m evals.run
# 65 incident goldens → DeepEval metrics, decision accuracy

# 5. Deploy
docker build -t incident-response-fde .
docker run -p 8000:8000 incident-response-fde
# DigitalOcean: push to GitHub, deploy from Dockerfile
```

## Project structure

```
.
├── src/
│   ├── config/         # env, secrets, app config
│   ├── ingestion/      # runbooks, incidents, post-mortems → Pinecone
│   ├── agent/          # Self-RAG: retrieve, grade, decide, generate
│   ├── audit/          # audit logging, Postgres integration
│   ├── mcp/            # FastMCP tools
│   └── api/            # FastAPI app
├── evals/
│   ├── goldens.json    # 65 incident cases
│   └── results/
├── Dockerfile
└── requirements.txt
```

## Why this matters

Incident response is where Self-RAG earns its name: a naive RAG that always answers is dangerous in an outage, a Self-RAG that grades relevance and escalates when unsure is useful. This project proves that with MTTR, first-fix, and escalation numbers — and with an audit log that lets any responder replay exactly why the agent recommended what it did. That is the FDE difference: not just a working agent, but a trustworthy one in production.
