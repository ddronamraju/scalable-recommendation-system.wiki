# Step 3 — Ranking Model

After retrieving candidate videos, the next step is to **rank** them by their likelihood of being watched.  
The goal of ranking is **precision** — among the 1000+ candidate videos, find the top 100 that best match user preferences.

---

## 🎯 Objective

Train a supervised model that predicts **P(watched = 1 | user, video, context)** for each candidate pair.  
The model output (probability) is used to sort videos in descending order.

---

## 🧠 Key Idea

While candidate generation focuses on *recall* (getting enough good options), the ranking model focuses on *precision*.  
It uses richer features (user activity, video popularity, context) to estimate how likely a user is to engage with each video.

---

## ⚙️ Step 1 — Prepare Features

The features come from both **user** and **video** behaviors, plus context.

| Feature Type | Examples | Description |
|---------------|-----------|-------------|
| **User features** | avg_dwell_time, num_recent_watches, preferred_hour | Captures user habits |
| **Video features** | global_watch_rate, recency, category | Captures video performance |
| **Cross features** | user × video similarity, watch count | Captures pair-level interaction |
| **Contextual** | hour, device type | Captures environment signals |

A minimal synthetic pipeline:

```python
import pandas as pd
import numpy as np

# Sample synthetic interactions
data = pd.read_parquet("data/interactions/ts=YYYY-MM-DD/part-000.parquet")

# Feature engineering
data["user_activity_7d"] = np.random.poisson(10, len(data))
data["video_popularity"] = np.random.randint(0, 10000, len(data))
data["recency_days"] = np.random.randint(0, 30, len(data))
data["hour_sin"] = np.sin(2 * np.pi * data["hour"]/24)
data["hour_cos"] = np.cos(2 * np.pi * data["hour"]/24)
```

---

## ⚙️ Step 2 — Handle Class Imbalance

In most cases, less than 10% of interactions are positive (watched = 1).  
We can address this imbalance using **negative downsampling** or **class weights**.

```python
# Downsample negatives (keep 1 negative per 5)
pos = data[data["watched"] == 1]
neg = data[data["watched"] == 0].sample(len(pos) * 5, random_state=42)
balanced = pd.concat([pos, neg])
```

Alternatively, use a weighted loss function in your model (e.g., `scale_pos_weight` in XGBoost).

---

## ⚙️ Step 3 — Train a Logistic Regression Baseline

Start with logistic regression — transparent and easy to interpret.

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score, log_loss

features = ["user_activity_7d", "video_popularity", "recency_days", "hour_sin", "hour_cos"]
X = balanced[features]
y = balanced["watched"]

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

lr = LogisticRegression(max_iter=1000)
lr.fit(X_train, y_train)

preds = lr.predict_proba(X_test)[:, 1]
print("AUC:", roc_auc_score(y_test, preds))
print("Logloss:", log_loss(y_test, preds))
```

This baseline gives a reliable probability estimate, which can later be improved using tree-based models.

---

## ⚙️ Step 4 — Train an XGBoost Ranking Model

XGBoost often performs better on tabular data due to its ability to capture nonlinear relationships and feature interactions.

```python
from xgboost import XGBClassifier

xgb = XGBClassifier(
    n_estimators=300,
    max_depth=6,
    learning_rate=0.1,
    subsample=0.8,
    colsample_bytree=0.8,
    eval_metric="logloss",
    scale_pos_weight=5
)

xgb.fit(X_train, y_train)
xgb_preds = xgb.predict_proba(X_test)[:, 1]

print("AUC:", roc_auc_score(y_test, xgb_preds))
print("Logloss:", log_loss(y_test, xgb_preds))
```

You should see a small but consistent improvement over logistic regression.

---

## 🧩 Step 5 — Evaluate and Interpret Results

| Metric | Definition | Goal |
|---------|-------------|------|
| **AUC (Area Under ROC)** | Probability that a positive ranks higher than a negative | ↑ |
| **Logloss** | Measures how close predicted probabilities are to true labels | ↓ |
| **NCE (Normalized Cross-Entropy)** | Normalizes loss to account for background click rate | Stable across CTR ranges |

Feature importances help interpret what drives engagement:

```python
import matplotlib.pyplot as plt
importances = xgb.feature_importances_
plt.barh(features, importances)
plt.title("Feature Importance")
plt.show()
```

---

## 🧮 Step 6 — Store Model Artifacts

Save your trained model for serving later in the **Ranking Service**:

```python
import joblib, time, os

timestamp = time.strftime("%Y%m%d_%H%M%S")
save_path = f"model_repo/model_{timestamp}/"
os.makedirs(save_path, exist_ok=True)

joblib.dump(xgb, f"{save_path}/model.pkl")
print(f"Model saved to {save_path}")
```

Each new model version will be hot-loaded automatically in later steps.

---

## 💬 Reflection

> *“Ranking converts rough candidate sets into personalized experiences.”*

By now, you’ve learned:
- How to combine user, video, and context features  
- Why class imbalance matters in engagement modeling  
- How to train and evaluate models that output ranked probabilities  

You’re now ready to **connect candidate generation and ranking into a single pipeline.**

---

**Next → [Step 4 – End-to-End Flow](./Step4_EndToEnd.md)**
