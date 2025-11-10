# 🧩 Overview & Architecture

The video recommendation system operates as a multi-stage pipeline. This structure separates **retrieval (candidate generation)** from **precision scoring (ranking)**.

```mermaid
flowchart TD
    U[User Embedding] --> CG[Candidate Generation]
    CG --> RK[Ranking Model]
    RK --> OUT[Top-N Videos]
    OUT --> FB[Feedback Loop]
```

#### Explanation
- **Candidate Generation** handles scalability by quickly narrowing millions of items to thousands.  
- **Ranking** focuses on precision by reordering candidates using rich features.  
- **Feedback Loop** keeps models fresh by learning from user behavior drift.  
