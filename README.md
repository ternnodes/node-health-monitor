# node-health-monitor

Prometheus rules and a Grafana dashboard for validator nodes. Built after two
incidents caused by alert noise: the goal is **few, actionable alerts**.

## What is included

- `rules/validator.rules.yml` — miss, lag, peer and disk alerts
- `dashboards/validator.json` — Grafana dashboard (import as-is)
- `docker-compose.yml` — Prometheus + node_exporter + Grafana

## Alert philosophy

Only four conditions page anyone:

1. signing gap above 2 minutes
2. block height lagging the head by more than 20
3. peer count under 3
4. disk above 85%

Everything else is a dashboard panel, not a page.

## Setup

```bash
docker compose up -d
# Grafana on :3000, admin / changeme
```

Add scrape targets to `prometheus.yml`, then import the dashboard and point it
at the Prometheus datasource.
