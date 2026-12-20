# Evaluation - LLM‑Enhanced Credit Risk Scoring

`eval/questions.jsonl` holds questions with the expected behaviour (`answer` or `refuse`). `make eval` runs them against the API and reports the pass rate and latency.

## Success targets from the proposal

- [ ] Score and explanation are returned within 2 seconds for a typical request.,- [ ] Compliance team signs off that explanations only reference features used by the model.,- [ ] User testing shows loan officers can understand the rationale without additional training.

## Adding cases

Add one JSON object per line: `{"question": "...", "expect": "answer"}` or `{"question": "...", "expect": "refuse"}`. Keep at least 20 cases, including ones the assistant must refuse.

---
Copyright (c) 2026 Kayode Okosi.
