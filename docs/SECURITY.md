# Security - LLM‑Enhanced Credit Risk Scoring

- Secrets never live in the repository: `.env` is git-ignored locally and Swarm secrets are used in production.
- `POST /documents` is off unless `DOCS_TOKEN` is set, and then needs that token.
- Prompt-injection patterns and over-long inputs are refused before the model is called; refusals are counted and logged without the raw text.
- With `STRICT_GROUNDING=true` the assistant refuses when nothing relevant was retrieved, instead of guessing.
- The container runs as a non-root user; the database is reachable only on the internal overlay network.

## Risks named in the proposal

- Sensitive data could be sent to the LLM; mitigate by stripping PII before the call.,- LLM may hallucinate or give incorrect reasons; add a verification step that only uses model‑provided features.,- Model drift over time reduces scoring accuracy; schedule periodic retraining and validation.

---
Copyright (c) 2026 Kayode Okosi.
