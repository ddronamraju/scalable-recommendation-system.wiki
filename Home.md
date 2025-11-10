# 🎬 Video Recommendation System — Wiki Home

Welcome to the **Video Recommendation System Wiki**.

This wiki documents the complete design and build of a production-style recommendation system based on a two-stage pipeline: Candidate Generation and Ranking. Each page explores one aspect of the system with clear explanations and diagrams.

---

## 📘 Main Sections

- [Overview & Architecture](Overview-and-Architecture)
- [Data Flow & Feature Engineering](Data-Flow-and-Features)
- [Candidate Generation](Candidate-Generation)
- [Ranking Model](Ranking-Model)
- [Feedback Loop & Retraining](Feedback-Loop)
- [Deployment & Scaling](Deployment-and-Scaling)
- [Lessons Learned](Lessons-Learned)

---

## 🧠 High-Level Architecture

```mermaid
flowchart LR
    A[User Request] --> B[Application Server]
    B --> C[Candidate Generation Service]
    C --> D[Ranking Service]
    D --> E[Top-N Recommendations]
    E --> F[Feedback Loop]
    F --> B
```

#### Explanation
This architecture mirrors modern large-scale recommendation systems.

- **Application Server** – orchestrates the flow across services  
- **Candidate Generation Service** – retrieves a set of potential video IDs using vector similarity search  
- **Ranking Service** – scores and orders candidates based on predicted watch probability  
- **Feedback Loop** – collects click/miss signals and triggers retraining  
