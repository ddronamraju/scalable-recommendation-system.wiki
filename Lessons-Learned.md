# 🧭 Lessons Learned

Throughout the build, several key insights emerged.

#### Takeaways
- Start small — understand the data flow before scaling.  
- Two-stage design provides the best latency vs. accuracy balance.  
- Feedback integration makes the system adaptive, not static.  
- Modular APIs help debug each stage independently.  
- Realistic metrics (AUC, p95 latency) reveal production readiness.  

#### Future Improvements
- Integrate semantic embeddings (e.g., sentence transformers).  
- Add drift detection alerts.  
- Expand to multi-objective ranking (watch time + engagement).