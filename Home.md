# 🧠 Scalable Recommendation System  
### *Building a Production-Style Recommender From Scratch*  

---

## 🎯 Purpose  

This project explores how **real recommendation systems** work—beyond academic notebooks—by implementing a **production-inspired, retrainable architecture**.  

The focus is on understanding each stage of the pipeline—  
**data → retrieval → ranking → feedback → deployment**—  
and engineering it to be portable, maintainable, and easily scalable.  

It mirrors the backbone of large-scale recommenders like YouTube or Netflix, but begins as a **fully functioning local prototype** designed to scale naturally to cloud or distributed environments.

---

## 🏗️ Architecture Overview  

```mermaid
flowchart LR
    A[User Request] --> B[Candidate Generation Service]
    B --> C[Ranking Service]
    C --> D[Top-N Recommendations]
    D --> E[Feedback Loop]
    E --> B
```

### In Simple Terms  
1. **Candidate Generation** retrieves thousands of potentially relevant items using vector similarity search.  
2. **Ranking** applies an ML model to score and sort the candidates.  
3. **Feedback Loop** collects click data and retrains models to adapt over time.  

---

## 🧩 Why a Two-Stage Architecture?  

| Stage | Objective | Typical Technique |
|:------|:-----------|:------------------|
| Candidate Generation | High recall (broad retrieval) | ANN / Embeddings search |
| Ranking | High precision (fine scoring) | XGBoost / Neural Rankers |

This division enables the system to balance **speed, accuracy, and personalization**, even as the dataset scales into millions of users and items.

---

## 🧱 Core Components  

| Component | Role |
|------------|------|
| **Data Pipeline** | Generates and transforms user-video interactions. |
| **Candidate Service** | Retrieves relevant items using ANN (Annoy or FAISS). |
| **Ranking Service** | Scores and orders candidates using XGBoost; supports hot-reload for continuous learning. |
| **App Server** | Orchestrates the retrieval → ranking → recommendation flow via FastAPI. |
| **Feedback & Retraining** | Captures user feedback and retrains models automatically. |

---

## 🔁 System Flow  

```mermaid
graph TD
    D[Data Generation] --> F[Feature Engineering]
    F --> G[Candidate Generation]
    G --> R[Ranking]
    R --> O[Top-N Output]
    O --> L[Feedback Collection]
    L --> U[Model Retraining]
    U --> R
```

Each loop strengthens model accuracy and stability, just like continuous learning systems in production.

---

## 🚀 Advanced Enhancements  

These modules transform the prototype into a more realistic, scalable system:

### 🔹 Real Dataset Integration  
Replace synthetic data with the **MovieLens** dataset to validate end-to-end training on real-world behavior.  

### 🔹 Embedding-Based Candidate Generation (MF / Two-Tower)  
Learn dense vector representations for users and items, enabling smarter retrieval using FAISS or ScaNN.  

### 🔹 Model Hot-Reload  
Allow the ranking service to detect and load newer models automatically from `model_repo/`, without downtime.  

### 🔹 A/B Testing Simulation  
Add a small experimentation framework to compare model variants by CTR, NCE, or latency.  

### 🔹 Front-End Demo  
A lightweight web UI (Streamlit or React) where users can input a `user_id` and see real-time recommendations.

---

## ⚙️ Tech Stack  

| Area | Tools |
|------|-------|
| Language | Python |
| Framework | FastAPI |
| ML Model | XGBoost |
| Vector Search | Annoy |
| Data Processing | Dask, Pandas |
| Storage | Parquet / MinIO |
| Deployment | Docker / Compose |
| Load Testing | Locust |
| Config & Logging | Pydantic, YAML |

---

## ☁️ Scaling From Laptop → Production  

The system is designed to **scale linearly** with minimal code change.  
Here’s how each layer can evolve from local to distributed:

| Layer | Laptop Version | Production Upgrade |
|:------|:----------------|:-------------------|
| **Data Pipeline** | Dask on local threads | Dask/YARN or Spark cluster on GCP/AWS (Parquet → BigQuery/S3) |
| **Candidate Service** | Annoy index on disk | FAISS / ScaNN / Milvus in distributed mode (GPU or multi-node ANN search) |
| **Ranking Service** | FastAPI + local XGBoost | Dockerized microservice behind a load balancer (Kubernetes / Cloud Run) |
| **Model Registry** | Local `model_repo/` folder | MLflow or Google Vertex AI Model Registry for version tracking |
| **Feedback Store** | SQLite or local Parquet logs | Kafka → feature store (Feast, Redis, or DynamoDB) |
| **Retraining** | Manual script | Airflow or Kubeflow pipeline triggered by feedback data |
| **Monitoring** | Console logs | Prometheus + Grafana (API metrics + model drift detection) |

**Key Principle:**  
> The same modular boundaries (data, candidate, rank, feedback) used for the local version remain identical in production—the only difference is the scale and orchestration layer.

This design ensures a seamless transition from **prototype → proof-of-concept → production**.

---

## 🧭 Development Philosophy  

Build for **clarity before complexity**:
- Prove correctness at small scale  
- Modularize each component  
- Containerize for repeatability  
- Scale via distributed compute or managed services  

---

## 🧠 Key Takeaways  

- Real recommendation systems blend **retrieval efficiency**, **ranking accuracy**, and **feedback-driven adaptation**.  
- Production ML requires **observability, versioning, and fault tolerance**.  
- Scaling up is a matter of infrastructure—not rewriting your pipeline.  

---

## 🗺️ Wiki Navigation  

- [Data Pipeline](./Data-Pipeline)  
- [Candidate Generation](./Candidate-Generation)  
- [Ranking Model](./Ranking-Model)  
- [Feedback & Retraining](./Feedback-Retraining)  
- [Phase 3 Enhancements](./Phase-3-Enhancements)  
- [Deployment & Scaling](./Deployment)  
- [Lessons Learned](./Lessons-Learned)  

---

*Maintained by [@ddronamraju](https://github.com/ddronamraju)*  
