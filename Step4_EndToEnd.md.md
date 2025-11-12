# Step 4 — End-to-End Flow

Now that both the **Candidate Generation** and **Ranking** models are ready, it’s time to connect them into a single pipeline.  
This step marks the transition from individual components to a working recommendation system that can return ranked video lists for any given user.

---

## 🎯 Objective

Combine the **retrieval** and **ranking** stages into a unified flow:
1. Generate user embedding  
2. Retrieve candidate videos (recall phase)  
3. Score and sort them using the ranking model (precision phase)  
4. Return the top-N recommendations  

---

## 🧠 Conceptual Pipeline

```
User → get_candidates() → rank() → recommend()
```

Each stage performs a distinct role:
- **get_candidates:** Finds a few thousand relevant items quickly.  
- **rank:** Evaluates the watch probability for each candidate.  
- **recommend:** Combines the two and selects the top-N results.

---

## ⚙️ Step 1 — Implement Core Functions

```python
import numpy as np
import joblib
from annoy import AnnoyIndex

# Load prebuilt Annoy index and ranking model
ann_index = AnnoyIndex(64, 'angular')
ann_index.load('video_index.ann')

ranking_model = joblib.load('model_repo/model_latest/model.pkl')

# Example: get_candidates
def get_candidates(user_emb, k=2000):
    "Retrieve k candidate videos for a given user embedding."
    return ann_index.get_nns_by_vector(user_emb.tolist(), k)

# Example: rank
def rank(user_id, candidates, features_df):
    "Score candidates for a given user."
    X = features_df.loc[candidates]  # Precomputed features
    preds = ranking_model.predict_proba(X)[:, 1]
    scores = dict(zip(candidates, preds))
    return scores

# Example: recommend
def recommend(user_id, user_emb, features_df, top_n=100):
    candidates = get_candidates(user_emb)
    scores = rank(user_id, candidates, features_df)
    top = sorted(scores.items(), key=lambda x: x[1], reverse=True)[:top_n]
    return [vid for vid, _ in top]
```

---

## ⚙️ Step 2 — Run an Example Flow

```python
user_id = 42
user_embedding = np.random.rand(64)  # placeholder embedding
features_df = ...  # your precomputed feature matrix

recommendations = recommend(user_id, user_embedding, features_df, top_n=20)
print("Top 20 recommendations:", recommendations)
```

This simple function chain is the heart of the recommendation engine.

---

## 🧮 Step 3 — Measure Latency (Laptop Prototype)

```python
import time

start = time.time()
_ = recommend(user_id, user_embedding, features_df, top_n=100)
end = time.time()

print(f"Latency: {(end - start)*1000:.2f} ms")
```
Typical local results:
| Component | Avg Latency (ms) |
|------------|------------------|
| Candidate Generation | 30–50 |
| Ranking | 40–60 |
| Overall | 70–120 |

This is perfectly fine for a prototype.  
Later, in the **Scaling** section, we’ll target <100 ms end-to-end in production.

---

## ⚙️ Step 4 — Combine Outputs into a DataFrame

Useful for evaluation or A/B testing:

```python
recommendations_df = pd.DataFrame({
    'user_id': [user_id] * len(recommendations),
    'video_id': recommendations,
    'score': [scores[v] for v in recommendations]
})

recommendations_df.head()
```

This structured output can later be written to databases, served via an API, or stored for evaluation.

---

## 🧠 Optional — Add Logging and Metadata

Each recommendation call can be logged with metadata:
```python
import json, datetime

log_entry = {
    "user_id": user_id,
    "timestamp": datetime.datetime.now().isoformat(),
    "num_candidates": len(candidates),
    "top_n": len(recommendations)
}

with open("logs/recommendations.log", "a") as f:
    f.write(json.dumps(log_entry) + "\n")
```

---

## 🧩 Validation Checklist

✅ The pipeline retrieves candidates successfully.  
✅ The ranking model scores them without error.  
✅ The combined function returns top-N ranked video IDs.  
✅ Latency is measured and logged.  

---

## 💬 Reflection

> *“This was the first moment the system started feeling alive.”*

By chaining candidate generation and ranking, you now have a functional recommender that behaves like a simplified version of YouTube’s architecture.  
The next step is to close the feedback loop — enabling the model to learn continuously from user behavior.

---

**Next → [Step 5 – Feedback Loop](./Step5_FeedbackLoop.md)**
