# 🎬 Scalable Recommendation System — Home

Welcome to the **Scalable Recommendation System Wiki**.  
This wiki documents my end-to-end learning and implementation of a scalable two-stage recommendation engine inspired by real-world systems such as YouTube and TikTok.

---

## 🌐 Overview

The system is designed using a **two-stage architecture**:

1. **Candidate Generation Service** — retrieves a few thousand potentially relevant videos for a user using approximate nearest neighbor (ANN) search.  
2. **Ranking Service** — refines that candidate list to predict the top-N videos most likely to be watched.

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

