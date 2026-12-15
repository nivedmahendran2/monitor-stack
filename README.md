# monitor-stack

Reproducible Linux monitoring stack with dashboards and alerts (Docker Compose).

## What it does
- Runs Prometheus + Grafana + Node Exporter + Alertmanager to monitor a Linux host and fire alerts.

## Tech stack
- Docker Compose, Prometheus, Grafana, Node Exporter, Alertmanager

## Key features
- One command: `docker compose up -d`
- Prebuilt Grafana dashboard for node metrics
- Alert rules: InstanceDown, HighCPU, DiskSpaceLow
- Alertmanager routing (webhook/email placeholder)
- "Induce failure" demo steps (stop service / fill disk)

## Quick start
```bash
docker compose up -d
# Grafana: http://localhost:3000  Prometheus: http://localhost:9090
```

## README outline / next
- [ ] add docker-compose.yml + prometheus/alert rules
- [ ] dashboard JSON
- [ ] demo/troubleshooting section

## Resume bullet
Deployed Prometheus+Grafana+Alertmanager via Docker Compose with disk/CPU/host-down alerts, enabling proactive incident detection on Linux nodes.
