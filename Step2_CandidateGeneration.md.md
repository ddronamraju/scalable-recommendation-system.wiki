# Step 2 — Candidate Generation

In this step, we explore how to **retrieve potentially relevant videos** for each user efficiently.  
Candidate generation is the **first stage** of a two-stage recommendation system. Its goal is to **maximize recall** — find as many good candidates as possible, even if some are imperfect.  

Later, the **ranking model** will refine these candidates for precision.

---

## 🎯 Objective

Learn how to retrieve top-K video candidates for a given user based on similarity.  
You’ll compare brute-force search with **Approximate Nearest Neighbor (ANN)** search using **Annoy**.

---

## 🧠 The Intuition

In a real recommendation system, there might be **millions of videos**, but you can’t rank all of them for every user in real time.  
So we do it in two stages:

1. **Candidate Generation (Recall-focused):** Quickly retrieve a few thousand relevant items.  
2. **Ranking (Precision-focused):** Apply a detailed ML model to sort these candidates accurately.

---

## ⚙️ Step 1 — Represent Users and Videos as Vectors

We assume that both users and videos can be represented as **embedding vectors**.  
You can generate random embeddings for now — later these might come from a neural model.

```python
import numpy as np

# Example: 1000 users, 3000 videos
user_embeddings = np.random.rand(1000, 64)  # 64-dim user vectors
video_embeddings = np.random.rand(3000, 64)  # 64-dim video vectors

# Normalize for cosine similarity
user_embeddings /= np.linalg.norm(user_embeddings, axis=1, keepdims=True)
video_embeddings /= np.linalg.norm(video_embeddings, axis=1, keepdims=True)
```

---

## ⚙️ Step 2 — Brute-Force Retrieval (for Understanding)

Compute cosine similarity between a user vector and all videos:

```python
from numpy import dot
from numpy.linalg import norm

def get_topk_bruteforce(user_vector, video_embeddings, k=10):
    sims = video_embeddings @ user_vector / (norm(video_embeddings, axis=1) * norm(user_vector))
    topk_indices = np.argsort(sims)[-k:][::-1]
    return topk_indices, sims[topk_indices]
```

**Test it:**
```python
user_id = 42
top_videos, scores = get_topk_bruteforce(user_embeddings[user_id], video_embeddings, k=20)
print("Top-20 brute-force results:", top_videos)
```

This is accurate but **very slow** for large catalogs.

---

## ⚙️ Step 3 — Approximate Nearest Neighbor Search with Annoy

Use **Annoy** (Approximate Nearest Neighbors Oh Yeah) to make retrieval faster.

```python
from annoy import AnnoyIndex

f = 64  # length of embedding vector
index = AnnoyIndex(f, 'angular')

# Build index for videos
for i, vec in enumerate(video_embeddings):
    index.add_item(i, vec.tolist())

index.build(30)  # number of trees; trade-off between speed and accuracy
index.save('video_index.ann')
```

To query top-K candidates:
```python
index.load('video_index.ann')
user_vector = user_embeddings[42]
candidates = index.get_nns_by_vector(user_vector.tolist(), 20, include_distances=True)
print("Top-20 ANN candidates:", candidates)
```

---

## ⚖️ Step 4 — Compare Brute Force vs ANN

| Metric | Brute Force | Annoy (ANN) |
|---------|--------------|-------------|
| **Latency (ms)** | High (linear in #videos) | Low (logarithmic) |
| **Accuracy (Recall)** | Perfect | Slightly lower |
| **Scalability** | Poor | Excellent |
| **Use Case** | Small datasets | Real-world systems |

Test with multiple users to estimate recall:
```python
def recall_at_k(brute, ann):
    return len(set(brute) & set(ann)) / len(brute)
```

Typical recall@K for Annoy ≈ **0.90–0.98**, depending on tree count and search parameters.

---

## 🧮 Choosing Parameters for Annoy

| Parameter | Effect |
|------------|---------|
| **n_trees** | Higher → better recall, slower build |
| **search_k** | Higher → better recall, slower queries |
| **metric** | 'angular' (cosine) works best for normalized embeddings |

Start small (30 trees, search_k=5000) and tune later based on latency–recall tradeoff.

---

## 🗂️ Integration Plan

After this step, the output of the candidate service will be a function or API that, given a user embedding, returns a list of candidate video IDs:

```python
def get_candidates(user_embedding, k=2000):
    return index.get_nns_by_vector(user_embedding.tolist(), k)
```

This function becomes the backbone of the **Candidate Generation Service** in later steps.

---

## 💬 Reflection

> *“ANN retrieval trades a tiny bit of accuracy for massive speed — and that’s exactly what we need for scalability.”*

Key takeaways:
- Two-stage architecture is essential for efficiency.  
- ANN methods like Annoy drastically reduce retrieval time.  
- Latency becomes predictable even with millions of videos.  

---

**Next → [Step 3 – Ranking Model](./Step3_RankingModel.md)**
