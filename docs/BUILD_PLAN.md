# Build plan - LLM‑Enhanced Credit Risk Scoring

Tick each step when its check passes.

## 1. Gather sample data,,Collect anonymized loan records in CSV format; verify with pandas that columns are consistent.,,- [ ] Done,- [ ] Check passed,
## 2. Train XGBoost model,,Use scikit‑learn's train_test_split, fit XGBoost, and validate AUC; store the model with joblib.,,- [ ] Done,- [ ] Check passed,
## 3. Add SHAP interpreter,,Install shap, compute SHAP values for a validation set, and select the top 3 features per record.,,- [ ] Done,- [ ] Check passed,
## 4. Create LLM prompt template,,Write a prompt that asks the LLM to turn feature names and values into a brief rationale; test with the OpenAI API.,,- [ ] Done,- [ ] Check passed,
## 5. Build API endpoint,,Use FastAPI to accept input, run the score model, get SHAP features, call the LLM, and return JSON.,,- [ ] Done,- [ ] Check passed,
## 6. Design UI,,Use Streamlit to let users upload data, see the score, and read the explanation; verify that UI updates on each upload.,,- [ ] Done,- [ ] Check passed,
## 7. Add logging & monitoring,,Log requests, model latency, and any OpenAI errors; set alerts for failures.,,- [ ] Done,- [ ] Check passed,
## 8. Run security review,,Check that no raw personal data is sent to the LLM; mask or hash identifiers before the call.,,- [ ] Done,- [ ] Check passed,
---
Copyright (c) 2026 Kayode Okosi.
