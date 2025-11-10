# 🧮 Ranking Model

The ranking model reorders candidates to produce the final recommendation list.

```mermaid
flowchart LR
    A[Candidate List] --> B[Feature Join]
    B --> C[XGBoost/Logistic Model]
    C --> D[Ranked Top-N Videos]
```

#### Explanation
- **Feature Join**: merges user features (activity, history) with video metadata.  
- **Model**: predicts watch probability for each user-video pair.  
- **Output**: sorted list of videos, typically Top-100 shown to users.