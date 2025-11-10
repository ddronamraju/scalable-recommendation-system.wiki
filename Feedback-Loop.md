# 🔁 Feedback Loop & Retraining

Feedback ensures models adapt to user behavior over time.

```mermaid
flowchart TD
    A[Served Recommendations] --> B[User Interactions]
    B -->|Clicks| C[Positive Samples]
    B -->|Misses| D[Negative Samples]
    C & D --> E[Feedback Dataset]
    E --> F[Model Retraining]
    F --> G[Model Repository]
```

#### Explanation
- **Positive/Negative Labels**: defined by clicks and no-clicks (10-min rule).  
- **Retraining**: merges fresh feedback with historical data.  
- **Model Repo**: stores new versions and triggers live reloads.