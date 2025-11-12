# 🧠 Video Recommendation System — Home

Welcome to the documentation for my **Video Recommendation System**, a slow-built, fully-understood personal project inspired by real-world large-scale designs (like YouTube and TikTok).  
This wiki records every stage of the journey — from synthetic data creation to real-time scaling — showing how a simple laptop prototype can evolve into a production-ready recommender system.

---

## 🎯 Project Overview

The architecture follows the classic **two-stage recommendation flow**:

```
User → Candidate Generation → Ranking → Top-N Recommendations → Feedback Loop
```

### 1. Candidate Generation  
Quickly retrieves a large pool of relevant videos (hundreds to thousands) using *Approximate Nearest Neighbor* (ANN) search.  

### 2. Ranking  
A lightweight ML model (Logistic Regression → XGBoost) scores those candidates by predicted watch probability.  

### 3. Feedback Loop  
User actions (clicks / skips) are streamed back into training data for continuous improvement.

---

## ⚙️ Core Components

| Component | Description |
|------------|-------------|
| **Synthetic Data Generator** | Simulates users, videos, and watch history. |
| **Feature Pipeline (Dask)** | Builds user/video features like popularity and recency. |
| **Candidate Generation Service** | Retrieves relevant videos using ANN. |
| **Ranking Service** | Scores candidates via an ML model. |
| **Application Server** | Orchestrates services and serves recommendations. |
| **Model Repository** | Stores versioned artifacts; supports hot-reload. |
| **Feedback Pipeline** | Captures user engagement events. |
| **Deployment Setup** | Docker + optional Kubernetes manifests for scaling. |

---

## 🧩 Architecture Diagram

```
+---------------------+        +--------------------------+
|     Application     | ---->  | Candidate Generation Svc |
|      Server         | <----  |  (Annoy / Vector Index)  |
+---------------------+        +--------------------------+
          |                               |
          |                               v
          |                     +--------------------+
          |                     |   Ranking Service  |
          |                     | (XGBoost / Scorer) |
          |                     +--------------------+
          |                               |
          v                               v
   +----------------+         +--------------------------+
   | User Feedback  | <------ |   Model Repository (S3)  |
   +----------------+         +--------------------------+
```

---

## 📚 Wiki Pages

| Page | Title | Description |
|------|--------|-------------|
| [**Home**](./Home.md) | Overview | System design and learning roadmap |
| [**Step 1 – Synthetic Data**](./Step1_Data.md) | Create and explore simulated interaction data |
| [**Step 2 – Candidate Generation**](./Step2_CandidateGeneration.md) | Retrieve relevant videos using ANN search |
| [**Step 3 – Ranking Model**](./Step3_RankingModel.md) | Train logistic / XGBoost rankers |
| [**Step 4 – End-to-End Flow**](./Step4_EndToEnd.md) | Connect retrieval + ranking into one pipeline |
| [**Step 5 – Feedback Loop**](./Step5_FeedbackLoop.md) | Simulate user feedback and retraining |
| [**Step 6 – APIs**](./Step6_APIs.md) | Build FastAPI micro-services |
| [**Step 7 – Project Structure**](./Step7_ProjectStructure.md) | Organize code + configs for reproducibility |
| [**Step 8 – Tooling**](./Step8_Tooling.md) | Introduce Docker, Dask, or model hot-reload |
| [**Step 9 – Load Testing**](./Step9_LoadTesting.md) | Measure system performance |
| [**Step 10 – Scaling to Real-Time Systems**](./Step10_PortfolioPolish.md) | Recommendations for real-time production scaling |

---

## 🌱 Why This Wiki Exists
This isn’t just a project — it’s a **learning artifact**.  
Each page explains the reasoning behind design choices and shows how to evolve from a local prototype to a distributed, real-time recommendation platform.

---

**Next → [Step 1 – Creating Synthetic Data and Understanding Foundations](./Step1_Data.md)**
