# Step 5 — Feedback Loop

A recommendation system is only as good as its ability to **learn from feedback**.  
Once recommendations are served, user actions (clicks, watches, skips) must flow back into the system to retrain and refine future predictions.

This stage introduces **data freshness**, **model retraining**, and **adaptive learning** — closing the loop that keeps your recommender relevant over time.

---

## 🎯 Objective

Enable the system to capture user engagement and use it to update the ranking model periodically.  
The feedback loop ensures the model stays aligned with **changing user preferences** and **new content**.

---

## 🧠 Conceptual Flow

```
Serve Recommendations → Capture Feedback → Update Dataset → Retrain Model → Redeploy
```

### Key Insights
- **Feedback is the heartbeat** of a recommender system.  
- Continuous learning prevents **model staleness** (user drift, content drift).  
- The loop can run in **batch** (daily) or **streaming** (real time).

---

## ⚙️ Step 1 — Capture Feedback

Each served recommendation can be logged along with the user’s eventual response.

```python
import pandas as pd
import numpy as np
import datetime

def simulate_feedback(recommendations, click_prob=0.1):
    feedback = []
    for rec in recommendations:
        event = {
            "user_id": rec["user_id"],
            "video_id": rec["video_id"],
            "timestamp": datetime.datetime.now().isoformat(),
            "clicked": np.random.choice([0, 1], p=[1 - click_prob, click_prob])
        }
        feedback.append(event)
    return pd.DataFrame(feedback)

# Example usage
recommendations = [{"user_id": 42, "video_id": v} for v in range(100)]
feedback_df = simulate_feedback(recommendations)
feedback_df.head()
```

---

## ⚙️ Step 2 — Store Feedback

Append to a log file or event store:

```python
feedback_df.to_csv("data/feedback/feedback_log.csv", mode="a", header=False, index=False)
```

In production, these logs would come from **frontend clickstream events** via Kafka, Pub/Sub, or Kinesis.

---

## ⚙️ Step 3 — Process Feedback for Retraining

You can aggregate new interactions daily or hourly to refresh the dataset.

```python
# Example aggregation
agg = feedback_df.groupby("video_id").agg(
    total_impressions=("clicked", "count"),
    total_clicks=("clicked", "sum")
).reset_index()

agg["ctr"] = agg["total_clicks"] / agg["total_impressions"]
agg.head()
```

These updated metrics can replace or augment existing training features.

---

## ⚙️ Step 4 — Retrain the Ranking Model

The simplest retraining schedule is **batch-based retraining**, e.g., once per day.  
You can use Airflow or a cron job to automate this.

```python
from sklearn.model_selection import train_test_split
from xgboost import XGBClassifier
import joblib, os, time

# Load updated dataset
data = pd.read_parquet("data/interactions/updated.parquet")

X = data[["user_activity_7d", "video_popularity", "recency_days", "hour_sin", "hour_cos"]]
y = data["watched"]

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = XGBClassifier(
    n_estimators=200, learning_rate=0.1, max_depth=6, eval_metric="logloss"
)
model.fit(X_train, y_train)

# Save as a new version
timestamp = time.strftime("%Y%m%d_%H%M%S")
save_path = f"model_repo/model_{timestamp}/"
os.makedirs(save_path, exist_ok=True)
joblib.dump(model, f"{save_path}/model.pkl")
```

---

## ⚙️ Step 5 — Model Hot Reload

The serving layer can detect and load new model versions automatically.

```python
import glob, joblib

def load_latest_model():
    versions = sorted(glob.glob("model_repo/model_*/model.pkl"))
    latest = versions[-1]
    print(f"Loading {latest}")
    return joblib.load(latest)

ranking_model = load_latest_model()
```

This allows **continuous improvement** without downtime.

---

## ⚙️ Step 6 — Optional: Feedback Weighting

Recent interactions can be **weighted more heavily** to make the model more responsive.

```python
feedback_df["days_since"] = (
    datetime.datetime.now() - pd.to_datetime(feedback_df["timestamp"])
).dt.days

feedback_df["weight"] = np.exp(-0.05 * feedback_df["days_since"])
```

Apply these weights in model training to give more importance to recent data.

---

## 🧩 Step 7 — Evaluate Freshness

Monitor the **CTR (Click-Through Rate)** or **Watch Time** after each retraining cycle.

| Metric | Description | Goal |
|---------|-------------|------|
| CTR | Fraction of clicked videos | ↑ |
| Watch Time | Total seconds watched | ↑ |
| Model Drift | Change in AUC or Logloss vs. prior model | Stable or ↑ |
| Data Drift | Change in feature distributions | Low |

---

## 💬 Reflection

> *“Without feedback, even the best model goes stale.”*  

The feedback loop transforms your system from a static pipeline into a **living system** that continuously evolves.  
This step closes the intelligence gap between your model and real-world user behavior.

---

**Next → [Step 6 – APIs](./Step6_APIs.md)**
