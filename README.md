# monitor-stack

A small Docker Compose monitoring setup I put together to practice Prometheus + Grafana alerting on a Linux host.

It brings up Prometheus, Grafana, Node Exporter, and Alertmanager with a couple of basic alert rules.

## Stack
- Prometheus (scrape + rules)
- Node Exporter (host metrics)
- Alertmanager (routing)
- Grafana (dashboards)

## Run
```bash
docker compose up -d
```

Endpoints:
- Grafana: http://localhost:3000 (admin / admin)
- Prometheus: http://localhost:9090
- Alertmanager: http://localhost:9093

## Alerts included
- `InstanceDown` — target unreachable for 1m
- `DiskSpaceLow` — <20% free on a filesystem
- `HighCPU` — >85% CPU for 5m

Rules live in `prometheus/alerts.yml`. Alertmanager config is in `alertmanager/alertmanager.yml` (defaults to a placeholder receiver — wire up email/Slack/webhook for real use).

## Try it
- stop node-exporter: `docker compose stop node-exporter` and watch `InstanceDown` fire in Prometheus
- bring it back: `docker compose start node-exporter`

## Notes
- Grafana is provisioned with the Prometheus datasource; dashboard JSON can be added under `grafana/provisioning/`
- this is a lab setup, not hardened for production
