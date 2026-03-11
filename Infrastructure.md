# Infrastructure

OpenGate uses Infrastructure as Code (Terraform) to provision cloud resources and Docker Compose for the production runtime stack.

## Cloud Provider

**Oracle Cloud Always Free** (primary), Hetzner CAX11 (fallback).

| Resource | Spec |
|----------|------|
| Shape | VM.Standard.A1.Flex (ARM64) |
| OCPUs | 2 (up to 4 in Always Free) |
| RAM | 12 GB (up to 24 GB in Always Free) |
| Boot volume | 50 GB |
| OS | Ubuntu 24.04 |

Fly.io and Railway were eliminated — no UDP support for QUIC.

## Directory Layout

```
deploy/
├── terraform/
│   ├── main.tf              # OCI provider, VCN, subnet, security list, compute
│   ├── variables.tf          # All configurable inputs
│   ├── outputs.tf            # Instance IP, resource OCIDs
│   ├── cloud-init.yaml       # Docker + UFW bootstrap on first boot
│   ├── terraform.tfvars.example  # Template for credentials and sizing
│   └── .gitignore            # Excludes state files and credentials
├── caddy/
│   ├── Caddyfile             # Production reverse proxy (auto-TLS, security headers)
│   └── Caddyfile.staging     # Staging (plain HTTP, port 80)
├── docker-compose.yml        # Production stack
├── docker-compose.staging.yml  # Ephemeral staging overrides
└── .env.example              # Environment variable template
```

## Terraform Resources

The Terraform configuration provisions:

1. **VCN** (`10.0.0.0/16`) with internet gateway and route table
2. **Public subnet** (`10.0.1.0/24`)
3. **Security list** with ingress rules:
   - TCP 22 (SSH) — restricted to operator IP
   - TCP 80 (HTTP redirect)
   - TCP 443 (HTTPS)
   - UDP 9090 (QUIC agent connections)
4. **Compute instance** — ARM64 (Ampere A1), Ubuntu 24.04

### Provisioning

```bash
cd deploy/terraform
cp terraform.tfvars.example terraform.tfvars  # fill in OCI credentials
terraform init
terraform plan    # review resources
terraform apply   # provision
```

### Cloud-Init Bootstrap

On first boot the instance automatically:
- Installs Docker CE + Compose plugin
- Configures UFW firewall (same ports as security list — defense in depth)
- Creates `/opt/opengate/` data directories

## Docker Compose Stack

### Production

```bash
cd deploy
cp .env.example .env   # set JWT_SECRET and DOMAIN
docker compose up -d
```

Services:
- **server** — OpenGate Go server (GHCR image), exposes ports 9090/UDP (QUIC) and 4433 (MPS) directly
- **caddy** — Reverse proxy on ports 80/443, auto-TLS via Let's Encrypt, HTTP/3

The server's HTTP port (8080) is only exposed to the Caddy container, not the host.

### Staging

```bash
docker compose -f docker-compose.yml -f docker-compose.staging.yml up -d
```

Staging uses offset ports (18080, 18443, 19090, 14433) and a hardcoded JWT secret. Designed for ephemeral smoke testing in the CD pipeline — spin up, test, tear down.

## Zero-Downtime Deployment (Blue-Green)

1. "Blue" (current) serves on internal port 8080
2. Deploy "green" (new) on internal port 8081
3. Health-check green: `GET /api/v1/health`
4. If healthy: update Caddy upstream, drain blue
5. If unhealthy: tear down green, blue continues

QUIC (port 9090/UDP): agents reconnect within seconds via QUIC connection migration — no special handling needed.

## Caddyfile

Production Caddyfile provides:
- Automatic HTTPS (Let's Encrypt, TLS 1.3)
- HTTP/3 support (UDP 443)
- Security headers (HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy)
- Health-check-based reverse proxy to the Go server
- Gzip compression
- JSON access logs

## Firewall Rules

Two layers of firewall (defense in depth):

| Port | Protocol | Source | Purpose |
|------|----------|--------|---------|
| 22 | TCP | Operator IP only | SSH |
| 80 | TCP | 0.0.0.0/0 | HTTP → HTTPS redirect |
| 443 | TCP | 0.0.0.0/0 | HTTPS (Caddy) |
| 443 | UDP | 0.0.0.0/0 | HTTP/3 (Caddy) |
| 9090 | UDP | 0.0.0.0/0 | QUIC (agent connections, mTLS) |
| 4433 | TCP | 0.0.0.0/0 | MPS (Intel AMT CIRA, TLS) |

Grafana, Prometheus, and Loki are NOT exposed — access via SSH tunnel only (Phase D).

## TLS

- **HTTPS**: Caddy handles automatic cert provisioning (Let's Encrypt, TLS 1.3)
- **QUIC**: mTLS with ECDSA P-256 certificates (server's `cert.NewManager`)
- **MPS**: RSA 2048 TLS for Intel AMT compatibility
- No plaintext HTTP in production
