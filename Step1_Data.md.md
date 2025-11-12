# Step 1 — Creating Synthetic Data and Understanding the Foundations

This step focuses on **creating a small, controlled dataset** to simulate user–video interactions and study their properties.  
By generating synthetic data first, you can experiment safely without worrying about data access, privacy, or storage limits.  

---

## 🎯 Objective

Before any modeling or retrieval, we need to understand:
1. What kind of data a recommender system operates on  
2. How to simulate realistic patterns of user engagement  
3. Why class imbalance is a core challenge in recommendation problems  

---

## 🧩 Data Structure

Each interaction between a user and a video can be represented as a single record.  

| Field | Description |
|--------|--------------|
| `user_id` | Unique identifier for the user |
| `video_id` | Unique identifier for the video |
| `timestamp` | Interaction time |
| `watched` | Target variable (1 = watched/clicked, 0 = skipped) |
| `dwell_time_s` | How long the user watched (proxy for interest) |
| `hour` | Hour of day (categorical feature) |
| `device` | Type of device (mobile, desktop, TV, etc.) |

---

## 🧠 Why Synthetic Data?

Real-world recommendation datasets are massive and often private.  
Synthetic data allows you to:
- Control data volume and signal-to-noise ratio  
- Test features quickly  
- Debug without access constraints  
- Build pipelines before connecting to real data sources  

---

## ⚙️ Example Code Snippet

```python
import numpy as np
import pandas as pd

# Basic setup
num_users = 1000
num_videos = 3000
num_interactions = 50000

# Generate synthetic interactions
users = np.random.randint(0, num_users, num_interactions)
videos = np.random.randint(0, num_videos, num_interactions)
watched = np.random.choice([0, 1], size=num_interactions, p=[0.9, 0.1])  # imbalance 1:9
dwell_time = np.where(watched == 1,
                      np.random.uniform(10, 300, num_interactions),
                      np.random.uniform(1, 10, num_interactions))
hours = np.random.randint(0, 24, num_interactions)
devices = np.random.choice(['mobile', 'desktop', 'tablet', 'tv'], num_interactions)

data = pd.DataFrame({
    'user_id': users,
    'video_id': videos,
    'watched': watched,
    'dwell_time_s': dwell_time,
    'hour': hours,
    'device': devices
})

data.head()
```

---

## 📊 Explore the Data

Once generated, visualize and analyze your synthetic dataset to understand key patterns.

### Watch Distribution
Plot the number of positive vs. negative samples:
```python
data['watched'].value_counts(normalize=True)
```
You should expect ~10% positives and 90% negatives — a common ratio in click-through or watch prediction tasks.

### Dwell Time
Plot dwell time distributions:
```python
data[data['watched']==1]['dwell_time_s'].hist(bins=50)
```
Higher dwell time typically correlates with positive engagement.

---

## 🧮 Observations & Key Learnings
- The dataset is **heavily imbalanced** (far more negatives than positives).  
- Positive interactions are *longer and more meaningful* than skipped ones.  
- The imbalance must be handled carefully later via **negative downsampling** or **weighted loss**.  
- User activity and video popularity distributions are both **long-tailed** (few users and videos dominate).

---

## 🗂️ Output Files
You can store your synthetic data as partitioned Parquet files for efficient processing later:
```
data/interactions/ts=YYYY-MM-DD/part-000.parquet
```
This structure integrates easily with Dask or Spark for parallelized feature generation.

---

## 💬 Reflection
> *“At this stage, the goal isn’t accuracy — it’s intuition.”*  
By simulating interactions and inspecting their imbalance, you develop a tangible understanding of what your future models will need to handle.

---

**Next → [Step 2 – Candidate Generation](./Step2_CandidateGeneration.md)**
