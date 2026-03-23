# Monitoring & Observability

## Overview

OpenGate uses a fully self-hosted observability stack deployed alongside the application on the same VPS. Total resource usage: ~405 MB RAM (3.3% of 12 GB), ~3 GB disk.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│  VPS (ARM64, 12 GB RAM, 50 GB disk)                 │
│                                                     │
│  ┌─────────────┐      ┌──────────────────┐          │
│  │ OpenGate    │──────│ VictoriaMetrics   │          │
│  │ Server      │scrape│ (metrics TSDB)    │          │
│  │ :8080       │      └────────┬─────────┘          │
│  │ /metrics    │               │                    │
│  └──────┬──────┘               │                    │
│         │logs              ┌───▼───┐                │
│    ┌────▼────┐             │Grafana│◄─SSH tunnel    │
│    │Promtail │──push──►┌───┤ :3000 │                │
│    └─────────┘         │   └───────┘                │
│                   ┌────▼──┐                         │
│  ┌────────────┐   │ Loki  │                         │
│  │Node        │   │ (logs)│                         │
│  │Exporter    │   └───────┘                         │
│  │ :9100      │                                     │
│  └────────────┘   ┌────────────┐                    │
│                   │Uptime Kuma │◄─SSH tunnel (admin) │
│                   │ :3001      │──►status.{domain}   │
│                   └────────────┘   (public via Caddy)│
└─────────────────────────────────────────────────────┘
```

## Components

| Component | Image | RAM | Purpose |
|-----------|-------|-----|---------|
| VictoriaMetrics | `victoriametrics/victoria-metrics:v1.114.0` | ~70 MB | Prometheus-compatible metrics TSDB (PromQL/MetricsQL) |
| Grafana OSS | `grafana/grafana-oss:11.6.0` | ~120 MB | Dashboards, unified alerting |
| Loki | `grafana/loki:3.5.0` | ~100 MB | Log aggregation (LogQL) |
| Promtail | `grafana/promtail:3.5.0` | ~40 MB | Docker log collection → Loki |
| Node Exporter | `prom/node-exporter:v1.9.1` | ~15 MB | Host system metrics (CPU, RAM, disk, network) |
| Uptime Kuma | `louislam/uptime-kuma:1` | ~60 MB | Uptime monitoring, public status page |

## Deployment

The monitoring stack uses a separate Docker Compose file with its own project name:

```bash
# Deploy monitoring stack
docker compose --project-name opengate-monitoring \
  -f docker-compose.monitoring.yml \
  --env-file .env.monitoring \
  up -d

# Check status
docker compose --project-name opengate-monitoring \
  -f docker-compose.monitoring.yml ps
```

The monitoring compose connects to the app's Docker network (`opengate_default`) as an external network for scraping.

## Access

| Tool | Access Method | Port |
|------|---------------|------|
| Grafana | `ssh -L 3000:localhost:3000 ubuntu@<VPS>` | 3000 |
| Uptime Kuma admin | `ssh -L 3001:localhost:3001 ubuntu@<VPS>` | 3001 |
| Uptime Kuma status page | Public at `https://status.{domain}` | 443 |
| VictoriaMetrics | Internal Docker network only | 8428 |
| Loki | Internal Docker network only | 3100 |
| Node Exporter | Internal Docker network only | 9100 |

No new ports are opened in the OCI security list or UFW. All monitoring UIs are localhost-only via SSH tunnel.

## Application Instrumentation

### Structured Logging

The server outputs structured JSON logs (via `slog.JSONHandler`). Set `LOG_LEVEL=debug` for verbose output. Promtail parses JSON fields from both the server and Caddy containers.

### Prometheus Metrics

The server exposes a `/metrics` endpoint on port 8080 (not proxied by Caddy — internal only). All metrics use the `opengate_` namespace with a custom `prometheus.Registry`.

| Metric | Type | Labels | Source |
|--------|------|--------|--------|
| `opengate_http_requests_total` | Counter | `method`, `route`, `status_code` | HTTP middleware |
| `opengate_http_request_duration_seconds` | Histogram | `method`, `route` | HTTP middleware |
| `opengate_relay_active_sessions` | Gauge | — | Relay session count |
| `opengate_agents_connected` | Gauge | — | Connected agent count |
| `opengate_mps_connected_devices` | Gauge | — | MPS device count |
| `opengate_signaling_upgrades_total` | Counter | `result` | Signaling tracker |
| `opengate_db_query_duration_seconds` | Histogram | `operation` | InstrumentedStore |
| `opengate_db_queries_total` | Counter | `operation`, `status` | InstrumentedStore |
| `opengate_db_size_bytes` | Gauge | — | SQLite PRAGMA |
| Go runtime (`go_goroutines`, `go_memstats_*`, etc.) | Various | — | Go collector |
| Process (`process_cpu_seconds_total`, `process_open_fds`) | Various | — | Process collector |

The `route` label uses chi's `RoutePattern()` (e.g., `/api/v1/devices/{id}`) to prevent cardinality explosion.

### InstrumentedStore

Every `db.Store` method call is wrapped by `metrics.InstrumentedStore`, which records query duration and count. This provides per-operation visibility (e.g., `UpsertDevice`, `ListGroups`) rather than generic SQL-level metrics.

## Grafana Dashboards

Dashboards are provisioned as code from `deploy/grafana/provisioning/dashboards/`:

| Dashboard | UID | Content |
|-----------|-----|---------|
| OpenGate Overview | `opengate-overview` | HTTP rate/latency, connected agents, relay sessions, MPS devices, signaling, goroutines, memory, DB size |
| DB Performance | `opengate-db-perf` | Query rate by operation, error rate, p50/p95/p99 duration, slowest operations, DB size trend |

## Alerting

Grafana Unified Alerting routes alerts to Telegram:

| Severity | Channel | Pending | Repeat | Examples |
|----------|---------|---------|--------|----------|
| Critical (P1) | Telegram | 1 min | 1 hour | Health check failing, disk >90% |
| Warning (P2) | Telegram | 5 min | 4 hours | p99 latency >2s, error rate >5%, disk >75%, memory >80% |

Alert rules are provisioned from `deploy/grafana/provisioning/alerting/`.

## Data Retention

| Component | Retention | Disk Cost |
|-----------|-----------|-----------|
| VictoriaMetrics | 30 days | ~0.7 GB |
| Loki | 14 days | ~2 GB |
| Uptime Kuma | 90 days | ~50 MB |

## Configuration Files

```
deploy/
├── docker-compose.monitoring.yml    # Monitoring stack definition
├── .env.monitoring.example          # Required env vars (secrets)
├── victoriametrics/
│   └── scrape.yml                   # Prometheus-format scrape targets
├── loki/
│   └── loki-config.yml              # Loki single-binary config
├── promtail/
│   └── promtail-config.yml          # Docker log collection config
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── datasources.yml      # VictoriaMetrics + Loki
        ├── dashboards/
        │   ├── dashboards.yml       # Dashboard provider config
        │   ├── opengate-overview.json
        │   └── db-performance.json
        └── alerting/
            ├── alert-rules.yml
            ├── contact-points.yml
            └── notification-policies.yml
```

## Required Secrets

| Secret | Location | How to Obtain |
|--------|----------|---------------|
| `GF_SECURITY_ADMIN_PASSWORD` | `.env.monitoring` on VPS | Choose a password |
| `TELEGRAM_BOT_TOKEN` | `.env.monitoring` on VPS + GitHub Secret | Create bot via @BotFather on Telegram |
| `TELEGRAM_CHAT_ID` | `.env.monitoring` on VPS + GitHub Secret | Send message to bot, call `getUpdates` API |

## CD Integration

The monitoring stack is deployed automatically during production deployments:
1. CD workflow copies monitoring configs to VPS via `scp`
2. `deploy.sh` runs `docker compose up -d` for the monitoring project (production only)
3. Smoke tests verify the `/metrics` endpoint returns Prometheus metrics

## Uptime Kuma Monitors

Configure these monitors on first boot (via SSH tunnel to `:3001`):
- `https://<domain>/api/v1/health` — HTTP 200, 60s interval
- `https://<domain>/` — HTTP 200, 60s interval
- TCP port 9090 — QUIC agent reachability
- TCP port 4433 — MPS Intel AMT reachability
