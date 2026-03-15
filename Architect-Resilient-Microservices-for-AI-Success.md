Source: [Architect Resilient Microservices for AI Success](https://www.coursera.org/learn/architect-resilient-microservices-for-ai-success/home/welcome) on Coursera.

AI systems have more fragile dependencies than normal software because they connect data pipelines, models, and user feedback loops over time. A failure today (e.g., bad data, stale features) can silently degrade model performance days or weeks later.

To manage this complexity, we need to conduct dependency mapping across the AI infrastructure.

1. Map dependencies in 3 dimensions
* Service  → Service: APIs between microservices (auth → feature store → model inference).
* Layer → Layer: Infra → platform → application (Kubernetes → feature store → AI APIs).
* Time → Time: Training cycles and data quality over time.

2. Prioritize risks using FMEA (Failure Mode and Effects Analysis)
* Evaluate each dependency by:
* Business impact (e.g., fraud model accuracy drop = real $$ loss)
* Failure probability (schema drift, infra failures, memory limits)
* Detection time (AI failures often degrade slowly).

3. Identify “critical path” services
* Some services sit in many dependency chains—typically:
* Authentication
* Feature stores
* Model registries
* Investing resilience here protects multiple AI features at once.

4. Monitor dependency health, not just service health
Traditional metrics (CPU, uptime) aren’t enough. Track:
* end-to-end workflows
* data freshness
* model performance drift
* distributed tracing across AI pipelines