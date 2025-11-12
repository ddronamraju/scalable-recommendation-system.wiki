# Step 7 — Project Structure

By this stage, your recommender system has evolved from a notebook experiment into a set of working services.  
Now it’s time to organize everything into a **clean, modular project structure** — the kind you can share publicly or deploy confidently.

---

## 🎯 Objective

Establish a **well-structured repository** with clear boundaries between components:
- Data
- Models
- Services
- Configurations
- Utilities
- Documentation

A professional project layout improves reproducibility, collaboration, and deployment readiness.

---

## 🧩 Recommended Folder Layout

```
video-recommender/
│
├── data/
│   ├── interactions/         # Raw & processed interaction logs
│   ├── features/             # Feature store (daily/weekly)
│   └── feedback/             # User feedback data
│
├── model_repo/
│   ├── model_20250101/       # Versioned models
│   └── model_latest/         # Symlink or alias to latest model
│
├── services/
│   ├── candidate_service.py  # ANN retrieval logic
│   ├── ranking_service.py    # Scoring and ranking logic
│   ├── feedback_service.py   # Logging and updates
│   └── api_service.py        # FastAPI endpoints
│
├── configs/
│   ├── model_config.yaml     # Model params
│   ├── feature_config.yaml   # Feature definitions
│   └── env.yaml              # Environment vars (dev/prod)
│
├── notebooks/
│   ├── 01_data_simulation.ipynb
│   ├── 02_candidate_generation.ipynb
│   ├── 03_ranking_model.ipynb
│   ├── 04_end_to_end.ipynb
│   └── 05_feedback_loop.ipynb
│
├── tests/
│   ├── test_candidate_service.py
│   ├── test_ranking_service.py
│   ├── test_feedback_service.py
│   └── test_api.py
│
├── scripts/
│   ├── retrain_model.py
│   ├── build_index.py
│   └── update_features.py
│
├── docker/
│   ├── Dockerfile
│   ├── docker-compose.yaml
│   └── entrypoint.sh
│
├── logs/
│   ├── training.log
│   ├── api_requests.log
│   └── retraining.log
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Step 1 — Configuration Management

Keep all environment-dependent settings in `configs/env.yaml`.

Example:

```yaml
environment: "development"

data_paths:
  interactions: "data/interactions"
  features: "data/features"

model_repo: "model_repo/"
feature_config: "configs/feature_config.yaml"
```

Load this config at runtime:

```python
import yaml

with open("configs/env.yaml", "r") as f:
    cfg = yaml.safe_load(f)

print(cfg["environment"])
```

---

## ⚙️ Step 2 — Logging Standards

Use Python’s built-in logging module for consistent logs.

```python
import logging

logging.basicConfig(
    filename="logs/api_requests.log",
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s"
)

logging.info("API started successfully")
```

Logging should exist in every major module:
- `candidate_service.py` logs retrieval latency
- `ranking_service.py` logs scoring metrics
- `feedback_service.py` logs retraining summaries

---

## ⚙️ Step 3 — Testing Structure

Example PyTest layout:

```python
def test_candidate_generation():
    from services.candidate_service import get_candidates
    import numpy as np
    emb = np.random.rand(64)
    res = get_candidates(emb, k=10)
    assert isinstance(res, list)
    assert len(res) == 10
```

Run all tests:
```bash
pytest -v
```

Include tests for all critical components before each deployment.

---

## ⚙️ Step 4 — Documentation (README and Wiki)

A strong **README.md** includes:
- Project overview
- Architecture diagram
- Setup instructions
- Example API usage
- Link to your GitHub Wiki (this guide)

Example snippet:

```markdown
# Video Recommendation System
A modular recommendation engine built using Python, FastAPI, and XGBoost.

## Run Locally
```bash
docker-compose up --build
```

## Access API
http://localhost:8000/docs
```

---

## ⚙️ Step 5 — Git Best Practices

Use consistent naming conventions and branches:
- `main`: production-ready code  
- `dev`: experimental changes  
- `feature/<name>`: short-lived feature branches  

Add `.gitignore` entries for:
```
__pycache__/
data/
logs/
*.pkl
*.ann
.env
```

Commit often and include descriptive messages:
```
git commit -m "Added ranking model evaluation metrics"
```

---

## 💬 Reflection

> *“A clean structure turns an idea into a product.”*  

By now, your project has evolved from a notebook into a modular, reproducible repository that mirrors professional ML engineering standards.  
Next, you’ll explore **tooling optimizations** — using Docker, Dask, and model hot-reload to make it production-grade.

---

**Next → [Step 8 – Tooling](./Step8_Tooling.md)**
