# Step 8 — Tooling and Optimization

With your recommender system structured and modular, this step focuses on **enhancing scalability, reproducibility, and efficiency** through better tooling.  
You’ll integrate Docker, Dask, and MLflow to streamline development, monitoring, and deployment workflows.

---

## 🎯 Objective

Upgrade your project to production-grade standards by integrating:
1. **Containerization** (Docker) for portability  
2. **Parallel computing** (Dask) for faster feature processing  
3. **Experiment tracking** (MLflow) for versioned experiments  
4. **Hot-reload tools** for seamless model updates  

---

## 🧩 1. Docker — Reproducible Environments

Docker ensures the same environment runs everywhere — locally, on cloud servers, or inside CI/CD pipelines.

### Example Dockerfile

```Dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY . .

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 8000
CMD ["uvicorn", "services.api_service:app", "--host", "0.0.0.0", "--port", "8000"]
```

Build and run:

```bash
docker build -t video-recommender .
docker run -p 8000:8000 video-recommender
```

### Benefits
- Identical runtime for every environment  
- Dependency isolation  
- Easier integration with Kubernetes later

---

## ⚙️ 2. Docker Compose — Multi-Service Management

If your system includes multiple services (API, Redis, MLflow), use **docker-compose**:

```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - redis
      - mlflow

  redis:
    image: redis:latest
    ports:
      - "6379:6379"

  mlflow:
    image: ghcr.io/mlflow/mlflow:v2.12.1
    environment:
      - MLFLOW_TRACKING_URI=http://0.0.0.0:5000
    ports:
      - "5000:5000"
```

Run all containers:
```bash
docker-compose up --build
```

---

## ⚙️ 3. Dask — Parallelized Data Processing

For large datasets, Dask distributes computation across cores or machines.

### Example — Parallel Feature Generation

```python
import dask.dataframe as dd

df = dd.read_parquet("data/interactions/*.parquet")
df["hour_sin"] = np.sin(2 * np.pi * df["hour"]/24)
df["hour_cos"] = np.cos(2 * np.pi * df["hour"]/24)

agg = df.groupby("video_id").dwell_time_s.mean().compute()
print(agg.head())
```

### Benefits
- Parallel feature engineering  
- Handles datasets larger than RAM  
- Easy transition to cloud-scale clusters (AWS Fargate, Kubernetes, etc.)

---

## ⚙️ 4. MLflow — Experiment Tracking and Model Registry

Track metrics, parameters, and artifacts from every experiment.

### Setup

```bash
pip install mlflow
mlflow ui --port 5000
```

### Log from Python

```python
import mlflow
import mlflow.sklearn

mlflow.set_experiment("VideoRanking")

with mlflow.start_run():
    mlflow.log_param("model_type", "xgboost")
    mlflow.log_metric("AUC", 0.89)
    mlflow.sklearn.log_model(xgb, "model")
```

Check runs at:  
➡️ http://localhost:5000  

MLflow also integrates with **Docker**, **S3**, and **Azure ML**, allowing full versioning and CI/CD integration.

---

## ⚙️ 5. Hot Reload — Seamless Model Updates

When new models are saved to `model_repo/`, your service can auto-reload the latest version.

```python
import os, glob, joblib, time

def load_latest_model():
    versions = sorted(glob.glob("model_repo/model_*/model.pkl"))
    return joblib.load(versions[-1])

def watch_for_changes(interval=60):
    last_loaded = None
    while True:
        latest = sorted(glob.glob("model_repo/model_*/model.pkl"))[-1]
        if latest != last_loaded:
            print(f"Reloading model: {latest}")
            global model
            model = joblib.load(latest)
            last_loaded = latest
        time.sleep(interval)
```

This logic can run as a background thread or via a CRON job.

---

## ⚙️ 6. Optional — GPU or Cloud Integration

When scaling to cloud or GPU setups:
- Use **NVIDIA Docker** for GPU acceleration (`--gpus all`)  
- Integrate with **AWS S3**, **GCP Storage**, or **Azure Blob** for feature and model storage  
- Use **Kubernetes Deployments** for horizontal scaling  
- Leverage **Vertex AI Pipelines**, **SageMaker**, or **Azure ML** for automated retraining

---

## ⚙️ 7. CI/CD Integration (Optional)

Use **GitHub Actions** or **GitLab CI** for automation.

Example workflow (`.github/workflows/deploy.yml`):

```yaml
name: Build and Deploy

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Docker image
        run: docker build -t video-recommender .
      - name: Run tests
        run: pytest -v
      - name: Deploy (stub)
        run: echo "Deploy step triggered"
```

---

## 🧠 Summary of Tools and Benefits

| Tool | Purpose | Key Benefit |
|------|----------|--------------|
| **Docker** | Containerization | Portability and reproducibility |
| **Docker Compose** | Service orchestration | Runs multi-container setups easily |
| **Dask** | Parallel processing | Scales feature generation |
| **MLflow** | Experiment tracking | Tracks metrics and model versions |
| **Hot Reload** | Model updates | Seamless retraining and redeployment |
| **CI/CD** | Automation | Continuous testing and deployment |

---

## 💬 Reflection

> *“The right tools transform a project from working to scalable.”*

With these additions, your system becomes cloud-ready and maintainable — capable of parallel processing, continuous monitoring, and automated retraining.

Next, you’ll learn how to **load test and benchmark** the system under simulated production loads.

---

**Next → [Step 9 – Load Testing](./Step9_LoadTesting.md)**
