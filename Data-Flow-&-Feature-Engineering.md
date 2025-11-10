# 📊 Data Flow & Feature Engineering

The feature pipeline powers both candidate and ranking models.

```mermaid
flowchart TD
    A[Raw Interaction Logs] --> B[Data Cleaning]
    B --> C[Feature Extraction]
    C --> D[Train Candidate Model]
    C --> E[Train Ranking Model]
    D & E --> F[Model Repository]
```

#### Explanation
- **Raw Logs**: contain user-video interactions and watch times.  
- **Feature Extraction**: aggregates user activity, device, and temporal signals.  
- **Candidate Model**: learns embeddings for retrieval.  
- **Ranking Model**: learns probabilities of engagement.  
