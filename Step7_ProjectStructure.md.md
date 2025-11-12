# Step 7 — Project Structure

At this stage, your recommender system has matured from a notebook prototype into a multi-service project.  
To maintain clarity, scalability, and collaboration potential, it’s essential to adopt a **professional, modular structure** that separates logic, data, configurations, and services.

---

## 🎯 Objective

Design a clean, maintainable, and deployment-ready project layout that includes:
- Organized folders for **data**, **models**, and **services**
- Clear separation between **development**, **testing**, and **production**
- Configuration and logging consistency across all components

---

## 🧩 Recommended Repository Layout

```
video-recommender/
│
├── data/
│   ├── interactions/         # Raw + processed interaction logs
│   ├── features/             # Generated features for ranking
│   └── feedback/             # User feedback data
│
├── model_repo/
│   ├── model_20250101/       # Versioned model folders
│   └── model_latest/         # Symlink or alias to latest trained model
│
├── services/
│   ├── candidate_service.py  # ANN retrieval logic
│   ├── ranking_service.py    # Model scoring logic
│   ├── feedback_service.py   # Collects and processes user feedback
│   └── api_service.py        # FastAPI endpoints for serving recommendations
│
├── configs/
│   ├── model_config.yaml     # Model hyperparameters and thresholds
│   ├── feature_config.yaml   # Feature definitions and transformations
│   └── env.yaml              # Environment variables (dev / prod)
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
│   ├── api_requests.log
│   ├── training.log
│   └── retraining.log
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Step 1 — Configuration Management

Keep environment-dependent parameters centralized in YAML config files.  
Example: `configs/env.yaml`

```yaml
environment: "development"

data_paths:
  interactions: "data/interactions"
  features: "data/features"
  feedback: "data/feedback"

model_repo: "model_repo/"
feature_config: "configs/feature_config.yaml"
```

Load configurations at runtime:

```python
import yaml
with open("configs/env.yaml", "r") as f:
    cfg = yaml.safe_load(f)

print(cfg["environment"])
```

---

## ⚙️ Step 2 — Logging Standards

Use Python’s `logging` module to maintain consistent, timestamped logs.

```python
import logging

logging.basicConfig(
    filename="logs/api_requests.log",
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s"
)

logging.info("API service started successfully")
```

**Best Practices:**
- Log latency and recall metrics in `candidate_service.py`
- Log AUC, loss, and prediction stats in `ranking_service.py`
- Log retraining events and model versions in `feedback_service.py`

---

## ⚙️ Step 3 — Testing and Validation

Use **PyTest** for automated validation of components.

Example test for candidate retrieval:

```python
def test_candidate_generation():
    from services.candidate_service import get_candidates
    import numpy as np
    emb = np.random.rand(64)
    results = get_candidates(emb, k=10)
    assert isinstance(results, list)
    assert len(results) == 10
```

Run all tests:

```bash
pytest -v
```

This ensures your logic works before every deployment.

---

## ⚙️ Step 4 — Documentation (README and Wiki)

A great **README.md** should summarize your project and link to this Wiki.  

Example outline:

```markdown
# Video Recommendation System
A modular recommendation engine built using Python, FastAPI, and XGBoost.

## Run Locally
```bash
docker-compose up --build
```

## Access API
http://localhost:8000/docs

## Learn More
See the [GitHub Wiki](./wiki/Home.md) for architecture and step-by-step guide.
```

---

## ⚙️ Step 5 — Git and Versioning Practices

Follow a clean Git workflow:
- **main** → production-ready  
- **dev** → active development  
- **feature/** branches → specific features or fixes  

Add `.gitignore` entries for unnecessary artifacts:

```
__pycache__/
data/
logs/
*.pkl
*.ann
.env
```

Commit frequently with meaningful messages:
```bash
git commit -m "Refactored candidate generation to support batch retrieval"
```

---

## 💬 Reflection

> *“Structure is the bridge between experimentation and production.”*

With this layout:
- Your data pipelines, models, and APIs are clearly separated.  
- Configurations and logs are centralized.  
- The project can scale to multi-developer or multi-environment setups.  

Next, you’ll explore **tooling improvements** to optimize training, deployment, and model hot-reload performance.

---

**Next → [Step 8 – Tooling](./Step8_Tooling.md)**