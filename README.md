# 🛡️ Customer Retention & SLA Breach MLOps Engine

An end-to-end, production-grade Machine Learning & MLOps microservice that predicts **real-time customer churn risk** and **support ticket SLA breaches** (`<100ms` latency), providing human-readable **SHAP** explanations to power proactive retention workflows.

> 🚧 **Project Status:** Active Development — Currently completing **Phase 1 (Data Engineering & Baseline Modeling)**.

---

## 🎯 Business Problem
Traditional customer support systems and LLM chatbots are **reactive**—they only respond to what a customer types in the moment, missing hidden churn signals buried in historical account and ticket logs. 

This engine acts as a **real-time early-warning radar** behind the scenes:
1. **Detects Silent Churn:** Flags high-risk customers based on behavioral patterns (repeat calls, billing friction, unresolved tickets) before they cancel.
2. **Prevents SLA Breaches:** Predicts which active tickets will miss their SLA timer and triggers priority queue routing.
3. **Explains the "Why":** Uses **SHAP** attribution so support agents or AI agents know the exact root cause driving the risk score.

---

## 🏗️ System Architecture

```text
[ Customer / Ticket Event ]
            │
            ▼
┌───────────────────────┐      ┌──────────────────────────┐
│  Feature Store / Cache│ ───► │   FastAPI Inference API  │ ──► Risk Score + SHAP Reasons
│   (Feast + Redis)     │      │   (XGBoost + SHAP <100ms)│     (Consumed by Support Agent)
└───────────────────────┘      └──────────────────────────┘
                                            │
                                            ▼ (Prediction Logs)
                               ┌──────────────────────────┐
                               │  MLOps & Drift Monitor   │
                               │  (MLflow + Evidently AI) │ ──► Alerts & Retraining Trigger
                               └──────────────────────────┘
```

---

## 🛠️ Tech Stack
* **Data & Feature Engineering:** Python, Pandas, PostgreSQL, Redis / Feast
* **Modeling & Explainability:** XGBoost, LightGBM, Scikit-learn, Optuna, SHAP
* **API & Serving:** FastAPI, Pydantic, Uvicorn
* **MLOps & Monitoring:** MLflow (Experiment Tracking & Model Registry), Evidently AI (Data Drift Detection)
* **Deployment & CI/CD:** Docker, GitHub Actions, AWS / GCP

---

## 🗺️ Phased Build Roadmap

### 🔹 Phase 1: Data Pipeline & Imbalanced Modeling *(Current Focus)*
- [ ] Exploratory Data Analysis (EDA) on customer churn & support ticket SLA datasets
- [ ] Feature engineering (rolling ticket frequency, billing delay ratios, tenure buckets)
- [ ] Handling severe class imbalance (`SMOTE` / `scale_pos_weight`) & optimizing **PR-AUC**
- [ ] Training baseline & tuned **XGBoost** classifiers tracked via **MLflow**

### 🔹 Phase 2: Model Explainability (SHAP)
- [ ] Integrating **SHAP TreeExplainer** to extract top 3 risk drivers per prediction
- [ ] Mapping raw feature contributions into human-readable operational reasons

### 🔹 Phase 3: Real-Time FastAPI Microservice
- [ ] Building async `/predict` and `/health` endpoints with **FastAPI** & **Pydantic**
- [ ] Adding **Redis** caching to achieve sub-100ms inference latency
- [ ] Writing unit & integration tests with `pytest`

### 🔹 Phase 4: Containerization, CI/CD & Drift Monitoring
- [ ] Packaging the inference engine into a lightweight **Docker** container
- [ ] Setting up **GitHub Actions** for automated linting, testing, and builds
- [ ] Implementing **Evidently AI** drift detection reports on production logs
- [ ] Connecting `/predict` as an external tool for my **Agentic Customer Support System**

---

## 📂 Planned Repository Structure

```text
customer-retention-mlops-engine/
├── data/                  # Raw and processed datasets (gitignored)
├── notebooks/             # EDA and feature experimentation
├── src/                   # Data preprocessing, XGBoost training, MLflow & SHAP logic
├── api/                   # FastAPI serving layer & Pydantic schemas
├── models/                # Serialized model artifacts
├── tests/                 # Automated API and model validation tests
├── Dockerfile             # Production container configuration
├── requirements.txt       # Project dependencies
└── README.md              # System design and build roadmap
```
nd Real-Time Customer Churn &amp; SLA Breach Prediction Engine with XGBoost, SHAP, FastAPI, MLflow, and Drift Monitoring.
