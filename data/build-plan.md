# Build plan

Step 1: Gather sample data. Collect anonymized loan records in CSV format; verify with pandas that columns are consistent.
Step 2: Train XGBoost model. Use scikit‑learn's train_test_split, fit XGBoost, and validate AUC; store the model with joblib.
Step 3: Add SHAP interpreter. Install shap, compute SHAP values for a validation set, and select the top 3 features per record.
Step 4: Create LLM prompt template. Write a prompt that asks the LLM to turn feature names and values into a brief rationale; test with the OpenAI API.
Step 5: Build API endpoint. Use FastAPI to accept input, run the score model, get SHAP features, call the LLM, and return JSON.
Step 6: Design UI. Use Streamlit to let users upload data, see the score, and read the explanation; verify that UI updates on each upload.
Step 7: Add logging & monitoring. Log requests, model latency, and any OpenAI errors; set alerts for failures.
Step 8: Run security review. Check that no raw personal data is sent to the LLM; mask or hash identifiers before the call.

Risks and checks: Sensitive data could be sent to the LLM; mitigate by stripping PII before the call. LLM may hallucinate or give incorrect reasons; add a verification step that only uses model‑provided features. Model drift over time reduces scoring accuracy; schedule periodic retraining and validation.
Success targets: Score and explanation are returned within 2 seconds for a typical request. Compliance team signs off that explanations only reference features used by the model. User testing shows loan officers can understand the rationale without additional training.
