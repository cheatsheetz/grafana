# Grafana Cheat Sheet

## Installation
```bash
# Ubuntu/Debian
sudo apt-get install -y software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
sudo apt-get update && sudo apt-get install grafana

# Docker
docker run -d -p 3000:3000 --name grafana grafana/grafana-oss

# With persistent storage
docker run -d -p 3000:3000 --name grafana -v grafana-data:/var/lib/grafana grafana/grafana-oss
```

## Data Sources Configuration
```yaml
# prometheus.yml (as code)
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
  
  - name: MySQL
    type: mysql
    url: mysql-server:3306
    database: mydb
    user: grafana
    secureJsonData:
      password: mypassword

  - name: Elasticsearch
    type: elasticsearch
    url: http://elasticsearch:9200
    index: logstash-*
    timeField: "@timestamp"
```

## Dashboard JSON Example
```json
{
  "dashboard": {
    "title": "System Monitoring",
    "panels": [
      {
        "title": "CPU Usage",
        "type": "stat",
        "targets": [
          {
            "expr": "100 - (avg(rate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
            "legendFormat": "CPU Usage %"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "thresholds": {
              "steps": [
                {"color": "green", "value": null},
                {"color": "yellow", "value": 70},
                {"color": "red", "value": 85}
              ]
            }
          }
        }
      }
    ]
  }
}
```

## Alerting Rules
```yaml
# alerting.yml
groups:
  - name: system
    rules:
      - alert: HighCPUUsage
        expr: cpu_usage_percent > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: High CPU usage detected
          
  - name: application
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
        for: 2m
```

## Provisioning
```yaml
# provisioning/dashboards/dashboard.yml
apiVersion: 1
providers:
  - name: 'default'
    orgId: 1
    folder: ''
    type: file
    disableDeletion: false
    updateIntervalSeconds: 10
    options:
      path: /var/lib/grafana/dashboards

# provisioning/notificationChannels/slack.yml
notifiers:
  - name: slack-notifications
    type: slack
    uid: slack1
    settings:
      url: https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK
      username: grafana
      channel: '#alerts'
```

## Common Queries
```promql
# System metrics
rate(node_cpu_seconds_total[5m])
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100
rate(node_network_receive_bytes_total[5m])

# Application metrics
rate(http_requests_total[5m])
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
up{job="myapp"}
```

## Variables and Templating
```json
{
  "templating": {
    "list": [
      {
        "name": "instance",
        "type": "query",
        "query": "label_values(up, instance)",
        "refresh": 1,
        "includeAll": true,
        "multi": true
      },
      {
        "name": "interval",
        "type": "interval",
        "query": "1m,5m,15m,30m,1h",
        "current": {"text": "5m", "value": "5m"}
      }
    ]
  }
}
```

## API Usage
```bash
# Create dashboard
curl -X POST http://admin:admin@localhost:3000/api/dashboards/db \
  -H "Content-Type: application/json" \
  -d @dashboard.json

# Get dashboard
curl http://admin:admin@localhost:3000/api/dashboards/uid/dashboard-uid

# Create data source
curl -X POST http://admin:admin@localhost:3000/api/datasources \
  -H "Content-Type: application/json" \
  -d '{
    "name": "prometheus",
    "type": "prometheus",
    "url": "http://prometheus:9090",
    "access": "proxy",
    "isDefault": true
  }'
```

## Official Links
- [Grafana Documentation](https://grafana.com/docs/)
- [Dashboard Examples](https://grafana.com/grafana/dashboards/)
- [Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)