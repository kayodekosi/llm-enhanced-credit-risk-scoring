# How it works

Step 1: Applicant submits data. User uploads a CSV or fills a web form with income, debt, credit history, etc.
Step 2: Data validation. The system checks for missing or invalid fields and returns errors if needed.
Step 3: Score calculation. XGBoost model predicts a risk score using the cleaned data.
Step 4: Feature attribution. SHAP (or similar) identifies the top factors that influenced the score.
Step 5: LLM explanation. OpenAI API receives the top factors and generates a short paragraph in plain language.
Step 6: Result delivery. The web UI shows the numeric score and the generated explanation side by side.

Tools: Python, pandas, scikit-learn, XGBoost, shap, PyTorch, OpenAI API, FastAPI, Streamlit.
