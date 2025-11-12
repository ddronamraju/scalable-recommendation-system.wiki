# Step 6 — APIs (Serving the Recommender)

At this point, you have a working recommendation pipeline: candidate generation → ranking → recommendation.  
To make this accessible to real users or applications, we’ll wrap it into **FastAPI microservices**.  
This transforms your notebook prototype into a lightweight, production-style API system.

---

## 🎯 Objective

Expose your recommendation logic as an **HTTP API** with endpoints for:
1. Getting top-N recommendations for a given user  
2. Triggering model reloads  
3. Health checks and metadata access

---

## 🧠 Architecture Overview

```
+-------------------+
|  Client (UI/App)  |
+-------------------+
          |
          v
+-------------------+
| FastAPI Server    |
|  - /recommend     |
|  - /reload_model  |
|  - /health        |
+-------------------+
          |
          v
+-----------------------------+
|  Candidate + Ranking Engine |
+-----------------------------+
```

The FastAPI app acts as the **serving gateway** to your entire recommender system.

---

## ⚙️ Step 1 — Setup FastAPI App

```python
from fastapi import FastAPI, Query
from pydantic import BaseModel
import numpy as np
import joblib
from annoy import AnnoyIndex

app = FastAPI(title="Video Recommendation API", version="1.0")

# Load models
ann_index = AnnoyIndex(64, 'angular')
ann_index.load('video_index.ann')
ranking_model = joblib.load('model_repo/model_latest/model.pkl')

# Mock features DataFrame
import pandas as pd
features_df = pd.read_parquet("data/features/latest_features.parquet")
```

---

## ⚙️ Step 2 — Define Input / Output Models

```python
class RecommendationRequest(BaseModel):
    user_id: int
    top_n: int = 10

class RecommendationResponse(BaseModel):
    user_id: int
    recommendations: list[int]
```

---

## ⚙️ Step 3 — Implement the Endpoints

```python
@app.get("/health")
def health_check():
    return {"status": "ok", "message": "Recommendation API running"}

@app.post("/recommend", response_model=RecommendationResponse)
def recommend_videos(req: RecommendationRequest):
    user_emb = np.random.rand(64)  # placeholder
    candidates = ann_index.get_nns_by_vector(user_emb.tolist(), 2000)
    X = features_df.loc[candidates]
    scores = ranking_model.predict_proba(X)[:, 1]
    top_idx = np.argsort(scores)[-req.top_n:][::-1]
    recs = [int(candidates[i]) for i in top_idx]
    return {"user_id": req.user_id, "recommendations": recs}

@app.post("/reload_model")
def reload_model():
    global ranking_model
    ranking_model = joblib.load('model_repo/model_latest/model.pkl')
    return {"status": "reloaded"}
```

---

## ⚙️ Step 4 — Run Locally

Start the API using **Uvicorn** (ASGI server).

```bash
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

Test the API in your browser or via `curl`:

```bash
curl -X POST "http://127.0.0.1:8000/recommend" -H "Content-Type: application/json" -d "{"user_id": 42, "top_n": 5}"
```

You’ll receive a list of recommended video IDs.

---

## 🧩 Step 5 — Add Caching (Optional)

Use Redis to cache recent results and reduce redundant queries.

```python
import redis, json

r = redis.Redis(host='localhost', port=6379, db=0)

@app.post("/recommend", response_model=RecommendationResponse)
def recommend_videos(req: RecommendationRequest):
    cache_key = f"user:{req.user_id}:top{req.top_n}"
    if cached := r.get(cache_key):
        return json.loads(cached)
    user_emb = np.random.rand(64)
    candidates = ann_index.get_nns_by_vector(user_emb.tolist(), 2000)
    X = features_df.loc[candidates]
    scores = ranking_model.predict_proba(X)[:, 1]
    top_idx = np.argsort(scores)[-req.top_n:][::-1]
    recs = [int(candidates[i]) for i in top_idx]
    response = {"user_id": req.user_id, "recommendations": recs}
    r.set(cache_key, json.dumps(response), ex=3600)  # cache 1 hr
    return response
```

---

## ⚙️ Step 6 — Containerize the Service

Dockerfile example:

```Dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY . .

RUN pip install fastapi uvicorn joblib numpy pandas annoy redis

EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

Build and run:

```bash
docker build -t video-recommender-api .
docker run -p 8000:8000 video-recommender-api
```

---

## 🧠 Bonus — API Performance Tips

| Technique | Description |
|------------|-------------|
| **Batch Inference** | Score multiple users at once to improve throughput |
| **gRPC over REST** | Reduces HTTP overhead for high-volume requests |
| **Async I/O** | Handle concurrent requests efficiently in FastAPI |
| **Horizontal Scaling** | Use Kubernetes HPA or load balancers |
| **Circuit Breakers** | Gracefully handle service timeouts |

---

## 💬 Reflection

> *“Turning a notebook into an API is the first step toward real-world deployment.”*

At this point, your model can serve recommendations dynamically.  
In the next step, you’ll learn how to **test and benchmark** the system under load to identify bottlenecks and prepare for scaling.

---

**Next → [Step 7 – Project Structure](./Step7_ProjectStructure.md)**
