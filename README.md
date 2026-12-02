# Customer Retention & SLA Breach Prediction Engine

A machine learning microservice that predicts customer churn risk and support ticket SLA breaches in real time. 

**Status:** In Progress (Currently working on Phase 1 - Data prep and baseline model)

---

## Why I Am Building This
While working on my Customer Support Agent project, I noticed a gap: an LLM chat agent only knows what the user says in the current conversation. It cannot see hidden account history—like repeated support calls, payment delays, or tickets sitting close to their SLA deadline.

I am building this standalone ML service to act as an early-warning system. It takes customer and ticket metrics, predicts the risk of churn or SLA breach, and uses SHAP to explain the main reason behind the score so support agents can act before the customer leaves.

---

## How It Works (High-Level Flow)
1. **Input:** Customer account details and recent support ticket activity.
2. **Prediction:** An XGBoost model calculates the probability of churn or SLA breach.
3. **Explanation:** SHAP identifies the top factors driving that risk (e.g., high call frequency in the last 48 hours).
4. **API Output:** FastAPI returns the risk score and reasons as JSON so it can be used by a support dashboard or connected to my Customer Support Agent.

---

## Tech Stack
* **Language & Data:** Python, Pandas, Scikit-learn
* **Model & Explainability:** XGBoost, SHAP
* **Experiment Tracking & Monitoring:** MLflow, Evidently AI
* **Backend & Deployment:** FastAPI, Redis, Docker, GitHub Actions

---

## Build Plan

### Phase 1: Data & Baseline Model (Current)
- [ ] Explore customer churn and support ticket datasets
- [ ] Clean missing values and create basic features (call counts, tenure, ticket age)
- [ ] Handle class imbalance and evaluate using Precision-Recall AUC
- [ ] Train an XGBoost baseline model and log runs in MLflow

### Phase 2: Explainability
- [ ] Add SHAP to output the top 3 reasons for every high-risk prediction

### Phase 3: FastAPI Service
- [ ] Build `/predict` and `/health` endpoints using FastAPI
- [ ] Add Redis caching for faster responses and write basic pytest checks

### Phase 4: Docker & Drift Checks
- [ ] Containerize the app with Docker and set up GitHub Actions
- [ ] Add basic data drift checks with Evidently AI
- [ ] Connect this API as a tool inside my Customer Support Agent repo

---

## Folder Structure
```text
customer-retention-mlops-engine/
├── data/          # Datasets (ignored in git)
├── notebooks/     # EDA and testing
├── src/           # Preprocessing, training, and SHAP scripts
├── api/           # FastAPI app
├── models/        # Saved model files
├── tests/         # Unit tests
├── Dockerfile
├── requirements.txt
└── README.md
```
