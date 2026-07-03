# DevOps and Operations

## 1. Systemd Service Management

```ini
# /etc/systemd/system/hrbot.service
[Unit]
Description=HR Virtual Assistant Bot
After=network.target

[Service]
Type=simple
User=hrbot
WorkingDirectory=/opt/hrbot
ExecStart=/usr/bin/docker-compose -f docker-compose.yml up
ExecStop=/usr/bin/docker-compose -f docker-compose.yml down
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
# Enable and start service
sudo systemctl enable hrbot.service
sudo systemctl start hrbot.service
sudo systemctl status hrbot.service

# View logs
sudo journalctl -u hrbot -f
```

## 2. Backup Strategy

```bash
#!/bin/bash
# daily_backup.sh - Run via cron: 0 2 * * * /opt/hrbot/scripts/daily_backup.sh

DATE=$(date +%Y%m%d)
BACKUP_DIR="/backups/hrbot"
mkdir -p $BACKUP_DIR

# Full backup
docker exec hrbot_postgres pg_dump -U postgres -Fc hrbot_db > \
  $BACKUP_DIR/hrbot_db_$DATE.dump

# Upload to S3
aws s3 cp $BACKUP_DIR/hrbot_db_$DATE.dump \
  s3://hrbot-backups/database/

# Retention: Keep last 30 days
find $BACKUP_DIR -name "*.dump" -mtime +30 -delete
```

## 3. Monitoring and Alerts

```python
# Prometheus metrics
from prometheus_client import Counter, Histogram

query_latency = Histogram('query_latency_seconds', 'Query latency')
query_errors = Counter('query_errors_total', 'Query errors')

# AlertManager rules (alerting.yml)
groups:
  - name: hrbot
    rules:
      - alert: HighQueryLatency
        expr: histogram_quantile(0.95, query_latency_seconds) > 2
        for: 5m
        annotations:
          summary: "Query latency > 2 seconds"
      
      - alert: HighErrorRate
        expr: rate(query_errors_total[5m]) > 0.05
        for: 5m
```

## 4. Log Aggregation

```yaml
# docker-compose.yml addition for logging
logging:
  driver: "json-file"
  options:
    max-size: "100m"
    max-file: "10"
    labels: "service=hrbot"

# Centralized logging (optional)
services:
  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - ./loki-config.yml:/etc/loki/local-config.yml
```

## 5. Continuous Deployment

```yaml
# GitHub Actions - .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Run tests
        run: pytest tests/
      
      - name: Build Docker images
        run: docker-compose build
      
      - name: Deploy to VPS
        run: |
          ssh -i ${{ secrets.SSH_KEY }} user@prod-server \
            "cd /opt/hrbot && docker-compose pull && docker-compose up -d"
```

---

**Document Version:** 1.0  
**Status:** Final
