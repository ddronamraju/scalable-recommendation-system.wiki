# Step 9 — Load Testing and Benchmarking

After implementing APIs and tooling, it’s time to **stress test** your system.  
Load testing helps ensure that your recommender can serve real-time predictions at scale — handling thousands of concurrent requests while maintaining low latency.

---

## 🎯 Objective

Evaluate your system’s:
- **Throughput** (requests per second)
- **Latency** (average and 95th percentile)
- **Scalability** (how well performance holds under increasing load)
- **Reliability** (error rate, crash recovery, bottlenecks)

---

## 🧠 Why Load Testing Matters

Even if your pipeline runs perfectly in notebooks, production traffic behaves differently.  
Load testing simulates real user behavior to detect bottlenecks in:

| Layer | Common Bottleneck |
|-------|-------------------|
| API Server | Slow I/O, blocking requests |
| Ranking Model | Large model inference time |
| Candidate Generation | ANN index lookup under concurrent load |
| Feature Retrieval | Disk or network I/O delay |
| Caching Layer | Expired cache misses or lock contention |

---

## ⚙️ Step 1 — Setup Locust for Load Simulation

[**Locust**](https://locust.io/) is a lightweight open-source tool for performance testing web services.

Install Locust:
```bash
pip install locust
```

Create a file `locustfile.py`:

```python
from locust import HttpUser, task, between
import json, random

class RecommenderUser(HttpUser):
    wait_time = between(1, 3)

    @task
    def get_recommendations(self):
        user_id = random.randint(1, 1000)
        payload = {"user_id": user_id, "top_n": 10}
        self.client.post(
            "/recommend",
            headers={"Content-Type": "application/json"},
            data=json.dumps(payload)
        )
```

Run Locust:
```bash
locust -f locustfile.py --host http://localhost:8000
```

Then open the UI in your browser:  
➡️ http://localhost:8089  

You’ll see metrics for **requests/sec**, **response time**, and **failure rate**.

---

## ⚙️ Step 2 — Test Metrics to Monitor

| Metric | Target | Description |
|---------|---------|-------------|
| **p50 latency** | < 50 ms | Median request latency |
| **p95 latency** | < 100 ms | 95% of requests complete under this time |
| **Throughput** | 500+ RPS (requests per second) | Scales with replicas |
| **Error rate** | < 0.1% | Acceptable failure rate |
| **CPU / Memory** | Balanced | Avoid saturation > 80% usage |

---

## ⚙️ Step 3 — Visualize Results

### 1️⃣ Locust Web UI
Displays live request rate, average latency, and failure percentages.

### 2️⃣ Export Metrics
Export raw results to CSV:
```bash
locust -f locustfile.py --csv results --headless -u 1000 -r 50 -t 5m
```

Then visualize:
```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("results_stats.csv")
plt.plot(df["Timestamp"], df["Average Response Time"])
plt.title("Average Latency Over Time")
plt.xlabel("Time")
plt.ylabel("Latency (ms)")
plt.show()
```

---

## ⚙️ Step 4 — Scale and Re-Test

Run multiple instances of your API container to test scalability.

```bash
docker-compose up --scale api=3
```

Or simulate scaling manually:
```bash
for i in {1..3}; do
  docker run -d -p $((8000 + i)):8000 video-recommender-api;
done
```

Re-run Locust to check whether **latency remains stable** as throughput increases.

---

## ⚙️ Step 5 — Identify and Optimize Bottlenecks

| Component | Symptom | Fix |
|------------|----------|-----|
| **Candidate Retrieval (Annoy)** | Latency spikes under load | Preload indexes into RAM, use multiple shards |
| **Ranking (XGBoost)** | Slow inference | Quantize model or migrate to ONNX |
| **Feature Lookup** | High I/O wait | Use Redis for hot features |
| **API Server** | Blocking calls | Use `async def` in FastAPI |
| **Logging** | Disk I/O delays | Asynchronous or batched logging |

---

## ⚙️ Step 6 — Advanced Benchmarking with Apache Benchmark (AB)

For simpler testing without Locust:

```bash
ab -n 1000 -c 50 -p payload.json -T application/json http://localhost:8000/recommend
```

This command sends 1000 POST requests (`-n`) with 50 concurrent users (`-c`), measuring response time distribution.

---

## ⚙️ Step 7 — Load Testing Dashboard

Combine monitoring tools like **Prometheus** and **Grafana** to visualize metrics.

Prometheus configuration example (`prometheus.yml`):

```yaml
scrape_configs:
  - job_name: 'video-recommender'
    static_configs:
      - targets: ['localhost:8000']
```

Grafana can visualize:
- API request rates (RPS)
- Average latency (ms)
- Error counts
- Resource utilization (CPU/memory per container)

---

## ⚙️ Step 8 — Target Scaling Goals

| Scale Level | Approx. RPS | Recommended Setup |
|--------------|-------------|--------------------|
| **Laptop Prototype** | 50–100 | Single FastAPI instance |
| **Small Server (8 cores)** | 500–800 | Docker Compose + Redis cache |
| **Cloud Cluster (K8s)** | 1000+ | Autoscaling + Load Balancer |
| **Enterprise Scale** | 10k+ | Multi-region load balancing, vector DB + async serving |

---

## 💬 Reflection

> *“Load testing exposes weaknesses long before users do.”*

This step helps you quantify system readiness for production.  
You now know how to simulate concurrent users, capture performance metrics, and optimize your system for scalable, low-latency recommendations.

Next, you’ll move to the **final step — scaling this laptop prototype to a real-time production system.**

---

**Next → [Step 10 – Scaling to Real-Time Systems](./Step10_PortfolioPolish.md)**
