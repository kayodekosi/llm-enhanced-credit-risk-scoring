# LLM‑Enhanced Credit Risk Scoring

> A credit model that also explains its decisions in plain language.

**Status: proposed project - starter code.** This repository is the starting point for a planned project prepared for a job application. The service runs end to end, but it is not a finished product and claims no users or results.

## What it does

The project builds a credit‑risk model that scores loan applications and adds a short, human‑readable explanation for each score. It mixes a proven tree‑based model with a language model that turns numeric factors into simple sentences. Financial analysts and loan officers can see why a score was given without digging into complex code. The final output is a score between 0 and 100 plus an explanation like “High debt‑to‑income ratio reduced the score.”

**Problem.** Traditional credit scores are accurate but opaque, making regulators and borrowers uneasy. Adding clear explanations is difficult with pure numeric models.

**Solution.** Combine XGBoost for the numeric score with an LLM that translates feature contributions into plain English. Use model‑agnostic tools to feed the LLM the most important factors.

**Who it is for.** Loan officers, credit risk analysts, and compliance reviewers who need both a risk number and a clear rationale.

## How a request flows

```mermaid
flowchart TD
  S0["1. Applicant submits data"]
  S0 --> S1
  S1["2. Data validation"]
  S1 --> S2
  S2["3. Score calculation"]
  S2 --> S3
  S3["4. Feature attribution"]
  S3 --> S4
  S4["5. LLM explanation"]
  S4 --> S5
  S5["6. Result delivery"]
```

1. **Applicant submits data** - User uploads a CSV or fills a web form with income, debt, credit history, etc.
2. **Data validation** - The system checks for missing or invalid fields and returns errors if needed.
3. **Score calculation** - XGBoost model predicts a risk score using the cleaned data.
4. **Feature attribution** - SHAP (or similar) identifies the top factors that influenced the score.
5. **LLM explanation** - OpenAI API receives the top factors and generates a short paragraph in plain language.
6. **Result delivery** - The web UI shows the numeric score and the generated explanation side by side.

## Architecture

```mermaid
flowchart LR
  U(["User / client"]) --> A["app: FastAPI API + web UI"]
  A --> G["Guardrails"]
  A --> DB[("PostgreSQL + pgvector")]
  A --> L["LLM endpoint (OpenAI-compatible)"]
  P["Prometheus"] -- scrapes /metrics --> A
  GR["Grafana"] --> P
  K[["Kafka"]] --> A
```

More detail, including the request sequence: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Quick start (local, Docker Compose)

```bash
cp .env.example .env        # set LLM_BASE_URL, LLM_API_KEY and LLM_MODEL
make up                     # or: docker compose up -d --build
make seed                   # load the sample documents
curl -s localhost:8000/health
curl -s -X POST localhost:8000/ask -H 'content-type: application/json' -d '{"question": "Explain LLM‑Enhanced Credit Risk Scoring in simple words"}'
```

- Web UI: http://localhost:8000  ·  API docs: http://localhost:8000/docs
- Prometheus: http://localhost:9090  ·  Grafana: http://localhost:3000 (admin / the GRAFANA_PASSWORD in .env)

With no LLM configured the API still runs: `/ask` returns the retrieved passages and says the model is not set up.

## Production (Docker Swarm)

```bash
docker swarm init                       # once, on the manager node
export LLM_API_KEY=... POSTGRES_PASSWORD=... GRAFANA_PASSWORD=...
./scripts/deploy-swarm.sh              # creates the secrets and runs: docker stack deploy -c docker-stack.yml llm-enhanced-credit-risk-scoring
```

The stack runs 2 API replicas with rolling, start-first updates, keeps passwords in Swarm secrets, and pins the database to a node labelled `db=true`. See [docs/OPERATIONS.md](docs/OPERATIONS.md).

## Repository layout

```
app/                FastAPI service (API, guardrails, retrieval, LLM client, metrics)
app/prompt.txt      system prompt of the assistant
web/index.html      small chat UI served at /
db/init.sql         pgvector schema
ingest/             loads documents into the store
data/               sample documents
eval/               evaluation questions and runner
tests/              unit tests (pytest)
monitoring/         Prometheus config, Grafana datasource and dashboard
docker-compose.yml  local stack
docker-stack.yml    Docker Swarm stack
scripts/            deploy-swarm.sh
.github/workflows/  CI: tests, image build, push to GHCR
docs/               architecture, build plan, operations, security, evaluation
```

## Build plan

- [ ] **1. Gather sample data** - Collect anonymized loan records in CSV format; verify with pandas that columns are consistent.
- [ ] **2. Train XGBoost model** - Use scikit‑learn's train_test_split, fit XGBoost, and validate AUC; store the model with joblib.
- [ ] **3. Add SHAP interpreter** - Install shap, compute SHAP values for a validation set, and select the top 3 features per record.
- [ ] **4. Create LLM prompt template** - Write a prompt that asks the LLM to turn feature names and values into a brief rationale; test with the OpenAI API.
- [ ] **5. Build API endpoint** - Use FastAPI to accept input, run the score model, get SHAP features, call the LLM, and return JSON.
- [ ] **6. Design UI** - Use Streamlit to let users upload data, see the score, and read the explanation; verify that UI updates on each upload.
- [ ] **7. Add logging & monitoring** - Log requests, model latency, and any OpenAI errors; set alerts for failures.
- [ ] **8. Run security review** - Check that no raw personal data is sent to the LLM; mask or hash identifiers before the call.

## Planned tools

Python · pandas · scikit-learn · XGBoost · shap · PyTorch · OpenAI API · FastAPI · Streamlit

## Risks and checks

- Sensitive data could be sent to the LLM; mitigate by stripping PII before the call.,- LLM may hallucinate or give incorrect reasons; add a verification step that only uses model‑provided features.,- Model drift over time reduces scoring accuracy; schedule periodic retraining and validation.

## Success targets

- Score and explanation are returned within 2 seconds for a typical request.,- Compliance team signs off that explanations only reference features used by the model.,- User testing shows loan officers can understand the rationale without additional training.

## Try asking

- Explain LLM‑Enhanced Credit Risk Scoring in simple words,- How would LLM‑Enhanced Credit Risk Scoring work for the organisation, step by step?,- Which tools would you use to build LLM‑Enhanced Credit Risk Scoring, and why?,- How would you test that LLM‑Enhanced Credit Risk Scoring works well?

## Configuration

| Variable | Purpose | Default |
|---|---|---|
| `LLM_BASE_URL` | OpenAI-compatible endpoint (vLLM, OpenRouter, OpenAI, Azure OpenAI...) | empty = no LLM |
| `LLM_MODEL` | model name | `gpt-4o-mini` |
| `LLM_API_KEY` | API key (in Swarm: the `llm_api_key` secret) | empty |
| `DATABASE_URL` | PostgreSQL with pgvector | in-memory store if empty |
| `STRICT_GROUNDING` | refuse when nothing relevant is retrieved | `true` |
| `DOCS_TOKEN` | token for `POST /documents` | empty = endpoint off |

## Copyright

Copyright (c) 2026 Kayode Okosi. Released under the MIT License (see LICENSE).
