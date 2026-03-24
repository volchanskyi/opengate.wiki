# OpenGate Wiki

Developer documentation for the OpenGate remote device management platform.

## Contents

| Chapter | Description |
|---------|-------------|
| [[Architecture]] | System overview, component interactions, connection model |
| [[API Reference]] | REST API endpoints, OpenAPI spec, code generation, authentication |
| [[Wire Protocol]] | MessagePack framing, handshake sequence, golden file testing |
| [[Platform Abstraction]] | OS-specific traits for capture, input, and service lifecycle |
| [[Database]] | SQLite schema, WAL mode, migrations |
| [[Testing]] | Test layers, running tests, benchmarks |
| [[CI Pipeline]] | Workflows, job graph, branch protection, auto-merge |
| [[Continuous Deployment]] | CD pipeline, staging/production deploys, smoke tests, rollback |
| [[Container Images]] | Dockerfile, GHCR registry, multi-arch builds, image tags |
| [[Monitoring]] | Observability stack — VictoriaMetrics, Grafana, Loki, Uptime Kuma |
| [[Container Images]] | Dockerfile, GHCR registry, multi-arch builds, image tags |
| [[Infrastructure]] | Terraform IaC, Docker Compose, Caddy, firewall, secrets management |
| [[Agent Updates]] | OTA update system — Ed25519 signing, rollback, GitHub Release sync |
| [[Security and Dependencies]] | CodeQL, vulnerability scanning, Dependabot, key dependencies |
