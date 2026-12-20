# Architecture - LLM‑Enhanced Credit Risk Scoring

## Components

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

- **app** (FastAPI): `/ask`, `/documents`, `/health`, `/metrics` and the web UI. Stateless, so Swarm can run several replicas.
- **Guardrails** (`app/guardrails.py`): input length and prompt-injection checks before the model; grounding and empty-answer checks after it.
- **Retriever** (`app/retrieval.py`): stores passages with a 256-dimension embedding in PostgreSQL + pgvector (or in memory for tests). The built-in hashing embedder needs no external service; swap in a real embedding model for production quality.
- **LLM client** (`app/llm.py`): any OpenAI-compatible chat endpoint.
- **Monitoring**: Prometheus scrapes `/metrics`; Grafana ships with a dashboard for request rate, latency and refusals.
- **Kafka**: event stream for incoming data; `ingest/` can be extended into a consumer.

## Request flow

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

## Request sequence

```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  participant G as Guardrails
  participant R as Retriever (pgvector)
  participant L as LLM
  U->>A: POST /ask {question}
  A->>G: check_input()
  alt unsafe or out of scope
    G-->>A: refuse
    A-->>U: refusal (logged)
  else allowed
    A->>R: search(question, k)
    R-->>A: top-k passages
    A->>L: system prompt + passages + question
    L-->>A: draft answer
    A->>G: check_output()
    A-->>U: answer + sources
  end
```

---
Copyright (c) 2026 Kayode Okosi.
