# ⚙️ Deployment & Scaling

The deployment uses microservices for modularity and scalability.

```mermaid
flowchart LR
    LB[Load Balancer] --> APP[App Server Pods]
    APP --> CG[Candidate Pods]
    APP --> RK[Ranking Pods]
    CG & RK --> MR[(Model Repository)]
```

#### Explanation
- **Pods**: containerized services for isolation.  
- **Autoscaling**: based on QPS and latency thresholds.  
- **Model Repository**: shared read-only volume for current model artifacts.