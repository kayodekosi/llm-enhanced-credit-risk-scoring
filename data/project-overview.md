# LLM‑Enhanced Credit Risk Scoring

The project builds a credit‑risk model that scores loan applications and adds a short, human‑readable explanation for each score. It mixes a proven tree‑based model with a language model that turns numeric factors into simple sentences. Financial analysts and loan officers can see why a score was given without digging into complex code. The final output is a score between 0 and 100 plus an explanation like “High debt‑to‑income ratio reduced the score.”

Problem: Traditional credit scores are accurate but opaque, making regulators and borrowers uneasy. Adding clear explanations is difficult with pure numeric models.
Solution: Combine XGBoost for the numeric score with an LLM that translates feature contributions into plain English. Use model‑agnostic tools to feed the LLM the most important factors.
Users: Loan officers, credit risk analysts, and compliance reviewers who need both a risk number and a clear rationale.
