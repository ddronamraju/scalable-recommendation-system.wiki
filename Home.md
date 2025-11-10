# 🧠 Scalable Recommendation System
### *A slow, structured journey into building a production-style recommender from scratch*

---

## 🎯 Purpose

This project is my hands-on exploration of how **large-scale recommendation systems** work in practice.  
Instead of jumping directly into code or complex frameworks, I took a *slow learning approach*—building each piece step by step until the architecture made intuitive sense.

The goal is not just to make something that works, but to understand **why** it works and how each decision—data, modeling, infrastructure—affects the system as a whole.

---

## 🧩 What This System Does

The system simulates the backbone of platforms like YouTube or Netflix:
- It **retrieves a broad pool of candidate videos** using fast similarity search (Approximate Nearest Neighbors).  
- It then **ranks those candidates** using a trained model that estimates watch probability.  
- Finally, it **learns continuously** from simulated user feedback, retraining itself as behaviors shift.

---

## 🏗️ High-Level Architecture

```mermaid
flowchart LR
    A[User Request] --> B[Candidate Generation Service]
    B --> C[Ranking Service]
    C --> D[Top-N Recommendations]
    D --> E[Feedback Loop]
    E --> B
```

### In Simple Terms
1. **Candidate Generation** quickly retrieves thousands of potentially relevant items.  
2. **Ranking** applies a heavier model to pick the top few with the highest engagement probability.  
3. **Feedback Loop** collects what the user actually watched or skipped and retrains the model over time.

This two-stage design balances **speed, accuracy, and scalability**.

---

## 🧱 Why Two Stages?

Real-world systems must serve millions of users with strict latency budgets (typically under 200 ms).  
One huge model is too slow; one simple heuristic is too inaccurate.  
The solution is a **two-stage pipeline**:

| Stage | Goal | Typical Algorithm |
|-------|------|-------------------|
| Candidate Generation | High recall (get *many* reasonable options) | ANN / embeddings search |
| Ranking | High precision (pick *the best* ones) | Gradient-boosted trees / neural rankers |

This separation allows the system to be **both scalable and smart**.

---

## 🧪 Components Overview

| Component | Description |
|------------|-------------|
| **Data Pipeline** | Generates synthetic user–video interactions and engineered features. |
| **Candidate Service** | Uses Annoy (Approximate Nearest Neighbor) to retrieve relevant videos quickly. |
| **Ranking Service** | Applies an XGBoost model to rank candidates by predicted watch probability. |
| **Application Server** | Orchestrates the retrieval → ranking → recommendation flow via FastAPI. |
| **Feedback & Retraining** | Simulates user clicks and missed views, then retrains the model on new data. |

---

## 🧭 Development Philosophy

Instead of chasing speed, I focused on **clarity and comprehension**:
- Start with small, notebook-based experiments.  
- Convert working ideas into modular scripts.  
- Only then wrap them into services (FastAPI).  
- Finally, explore tooling like Docker, Dask, and Locust once the concepts are solid.

This rhythm keeps the learning curve smooth and prevents “black-box engineering.”

---

## 🔁 System Flow

```mermaid
graph TD
    D[Data Generation] --> F[Feature Engineering]
    F --> G[Candidate Generation]
    G --> R[Ranking]
    R --> P[Predictions / Top-N Output]
    P --> L[Feedback Collection]
    L --> U[Model Update & Retraining]
    U --> R
```

Each loop strengthens model understanding and stability—mimicking real production retraining cycles.

---

## 📂 Repository Structure

```
video-recommendation-system/
│
├── data_pipeline/
├── candidate_service/
├── ranking_service/
├── app_server/
├── training_pipeline/
├── model_repo/
├── deployment/
├── tests/
└── notebooks/
```

Every folder has its own `README.md` explaining its purpose and major scripts.

---

## ⚙️ Tech Stack

| Area | Tools |
|------|-------|
| Core Language | Python |
| Web Framework | FastAPI |
| Model | XGBoost |
| ANN Search | Annoy |
| Data Processing | Dask, Pandas |
| Storage | Local Parquet + MinIO (optional) |
| Deployment | Docker / Compose |
| Load Testing | Locust |
| Logging & Config | Pydantic, YAML |

---

## 🧩 Learning Themes

Throughout this build I explore:
- Handling **class imbalance** via down-sampling  
- Managing **feature pipelines** efficiently  
- Building **modular APIs** for ML models  
- Implementing **model hot-reload**  
- Understanding **feedback loops** for continuous learning  
- Practicing **clean, production-style ML engineering**

---

## 🧠 Key Takeaways So Far
- Building slowly reveals design trade-offs invisible in large frameworks.  
- A small dataset can teach nearly every big-system concept.  
- Feedback loops are not an “add-on”; they define the health of the system.  
- Writing clear logs and docs is part of engineering, not an afterthought.

---

## 🚀 What’s Next
- Replace synthetic data with a real open dataset (e.g., MovieLens).  
- Explore embedding-based candidate generation (Matrix Factorization / neural).  
- Add model hot-reload to ranking service.  
- Introduce A/B testing simulation.  
- Create a small front-end demo to visualize recommendations.

---

## 🗺️ Navigation
- [Data Pipeline](./Data-Pipeline)  
- [Candidate Generation](./Candidate-Generation)  
- [Ranking Model](./Ranking-Model)  
- [Feedback & Retraining](./Feedback-Retraining)  
- [Deployment](./Deployment)  
- [Lessons Learned](./Lessons-Learned)

---

*Maintained by [@ddronamraju](https://github.com/ddronamraju)*