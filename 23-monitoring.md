# Monitoring and Observability

## 1. Key Metrics

**System Metrics:**
- CPU usage
- Memory usage
- Disk usage (PostgreSQL growth)
- Network latency

**Application Metrics:**
- Request latency (P50, P95, P99)
- Error rate (4xx, 5xx)
- Throughput (queries/second)
- Active users

**Business Metrics:**
- Daily active users
- Query volume by category
- User satisfaction (NPS)
- Hallucination rate
- Escalation rate

## 2. Prometheus Scrape Config

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'fastapi'
    static_configs:
      - targets: ['localhost:8000']
    metrics_path: '/metrics'
    scrape_interval: 15s
  
  - job_name: 'postgres'
    static_configs:
      - targets: ['localhost:9187']
    scrape_interval: 30s
```

## 3. Grafana Dashboard

```json
{
  "dashboard": {
    "title": "HR Bot Monitoring",
    "panels": [
      {
        "title": "Query Latency (P95)",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, query_latency_seconds)"
          }
        ]
      },
      {
        "title": "Queries per Minute",
        "targets": [
          {
            "expr": "rate(queries_total[1m])"
          }
        ]
      },
      {
        "title": "Error Rate",
        "targets": [
          {
            "expr": "rate(errors_total[5m])"
          }
        ]
      }
    ]
  }
}
```

## 4. Structured Logging

```python
import structlog

logger = structlog.get_logger()

# Log with context
logger.info(
    "query_processed",
    user_id="uuid",
    query="...",
    latency_ms=1200,
    confidence=0.92,
    error=None
)

# Structured logs are JSON, easy to parse
# {"event": "query_processed", "user_id": "...", "latency_ms": 1200, ...}
```

## 5. Alerting Rules

```yaml
groups:
  - name: hrbot
    rules:
      - alert: SystemDown
        expr: up{job="fastapi"} == 0
        for: 1m
        actions: [page_oncall]
      
      - alert: HighLatency
        expr: histogram_quantile(0.95, query_latency) > 2.0
        for: 5m
        annotations:
          summary: "P95 latency > 2 seconds"
      
      - alert: HighHallucination
        expr: hallucination_rate > 0.05
        for: 10m
        actions: [email_hr_team]
```

---

**Document Version:** 1.0  
**Status:** Final
