# 🧱 Candidate Generation

Candidate generation is the first stage — retrieving the top-K most relevant videos per user.

```mermaid
flowchart LR
    U[User Embedding] --> A[Annoy/FAISS Index]
    A --> B["Candidate List (K=1000)"]
```

#### Explanation
- **Embeddings**: represent users/videos in a shared latent space.  
- **ANN Index (e.g., Annoy)**: performs approximate nearest-neighbor lookups.  
- **Output**: a small set (1000–2000) of likely relevant video IDs.  