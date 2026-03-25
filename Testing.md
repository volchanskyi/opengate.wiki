# Testing

The project follows a strict test-first approach. All logic is covered before shipping, the Go test runner always uses `-race`, and every test gets its own ephemeral database — no shared state between test cases.

## Test Layers

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Load Tests                                 │
│  k6 HTTP/WS scenarios + Go QUIC harness (staging, on-demand)        │
├─────────────────────────────────────────────────────────────────────┤
│                         E2E (Playwright)                            │
│  Auth flows, device list, settings panel, navigation — via docker      │
├─────────────────────────────────────────────────────────────────────┤
│                        Golden (cross-language)                      │
│  Rust generates binary fixtures  →  Go verifies bit-identical       │
├─────────────────────────────────────────────────────────────────────┤
│                        Integration                                  │
│  HTTP round-trips + real QUIC + live SQLite (in-process server)     │
├────────────────────────────────┬────────────────────────────────────┤
│         Unit (Go)              │           Unit (Rust)              │
│  auth, DB, cert, API,          │  protocol codec, platform traits,  │
│  protocol, agentapi, relay     │  agent-core, proptest              │
├────────────────────────────────┴────────────────────────────────────┤
│                     Web Unit / Component                            │
│  React components, Zustand stores, protocol codec, transport,      │
│  session features (desktop, terminal, files, chat) (Vitest + RTL)  │
├─────────────────────────────────────────────────────────────────────┤
│                     Web Integration                                 │
│  Full page flows: auth, routing, device list/detail with stores     │
└─────────────────────────────────────────────────────────────────────┘
```

| Layer | Stack | Location |
|-------|-------|----------|
| **Unit (Go)** | `testing` + testify | `server/internal/*/` |
| **Unit (Rust)** | `#[test]` + proptest | `agent/crates/*/` |
| **Integration** | `httptest` + real QUIC + live SQLite | `server/tests/integration/` |
| **Golden** | Rust generates → Go verifies | `testdata/golden/` |
| **Web Unit** | Vitest + React Testing Library | `web/src/**/*.test.{ts,tsx}` |
| **Web Integration** | Vitest + React Testing Library | `web/tests/integration/**/*.test.tsx` |
| **E2E** | Playwright (Chromium) | `web/e2e/*.spec.ts` |
| **Load (HTTP)** | k6 | `load/k6/scenarios/` |
| **Load (QUIC)** | Go harness | `server/tests/loadtest/` |

## Running Tests Locally

```bash
make test               # All tests — Rust + Go + Web
make test-go            # Go server (unit + integration) with race detector
make test-integration   # Integration suite only
make test-rust          # Rust workspace
make test-web           # React / TypeScript
make test-coverage      # Go coverage report printed to stdout
make golden             # Regenerate golden fixtures and verify cross-language compat
make e2e                # Playwright E2E via docker-compose.test.yml
make load-test          # k6 HTTP/WS load tests against localhost:8080
make load-test-quic     # Go QUIC load harness (100 concurrent agents)
```

### Individual commands

```bash
# Go — unit + integration, race detector, 5 min timeout
cd server && go test -race -timeout 5m ./...

# Rust — all crates
cd agent && cargo test --workspace

# Web
cd web && npx vitest run
```

## Frontend Performance

### Bundle Size Monitoring

`size-limit` with `@size-limit/file` enforces gzip size budgets on the production build output. Configuration: `web/.size-limit.json`.

```bash
# Check bundle size locally
cd web && npm run build && npm run size
```

### Lighthouse CI

After E2E tests, Lighthouse CI audits `/login` with 3 runs (desktop, no throttling). Accessibility and best-practices failures are hard errors; performance is warn-only due to CI runner variance. Configuration: `web/.lighthouserc.json`.

```bash
# Run locally (requires server at localhost:8080)
npm install -g @lhci/cli
cd web && lhci autorun
```

## Performance Benchmarks

CI tracks performance of hot paths across commits to catch regressions. Results are stored in the `gh-pages` branch via [github-action-benchmark](https://github.com/benchmark-action/github-action-benchmark).

| Language | What's Benchmarked | Tool |
|----------|--------------------|------|
| Go | Protocol codec, cert signing, DB operations, handshake | `testing.B` + `-benchmem` |
| Rust | Frame encode/decode, handshake encode/decode | Criterion 0.5 |

### Running benchmarks locally

```bash
# Go
cd server && go test -bench=. -benchmem -run='^$' ./internal/...

# Rust
cd agent && cargo bench -p mesh-protocol
```

### Regression threshold

**120%** — the bench workflow fails if any benchmark is more than 20% slower than the stored baseline. Historical charts are viewable on GitHub Pages.

## End-to-End Tests (Playwright)

E2E tests run Playwright against a real server instance via `deploy/docker-compose.test.yml`. The test environment uses a single server container built from source with tmpfs storage.

### Test suites

| Suite | Tests | Description |
|-------|-------|-------------|
| `auth.spec.ts` | 5 | Register, login (valid/invalid), logout, expired token |
| `device-list.spec.ts` | 3 | Empty state, group creation, device listing |
| `admin.spec.ts` | 4 | Non-admin blocked from /settings, user list, audit log, sidebar sections |
| `navigation.spec.ts` | 4 | Unauthenticated redirects, SPA routing |
| `security-permissions.spec.ts` | 6 | Security groups, permissions, access control |

### Fixtures

Custom Playwright fixtures in `web/e2e/fixtures.ts` provide:
- `testUser` — registers a fresh user via API before each test
- `authedPage` — a page with auth token pre-injected into localStorage

### Configuration

- **CI**: `web/playwright.config.ts` — targets `http://localhost:8080` (docker-compose)
- **Staging**: `web/playwright.staging.config.ts` — targets `http://127.0.0.1:18080` (SSH tunnel)

### Running locally

```bash
# Bring up test server, run Playwright, tear down
make e2e

# Or manually:
cd deploy && docker compose -f docker-compose.test.yml up -d --build --wait
cd web && npx playwright test
cd deploy && docker compose -f docker-compose.test.yml down -v
```

## Security & Middleware Tests

The codebase audit added targeted tests for security hardening:

| Test File | Coverage |
|-----------|----------|
| `server/internal/api/ratelimit_test.go` | Under/over limit behavior, per-IP independence, `X-Forwarded-For` parsing |
| `server/internal/api/middleware_test.go` | `RequestTimeout` middleware, HSTS header assertion in `SecurityHeaders` |
| `server/internal/api/handlers_auth_test.go` | Email validation (invalid formats rejected, valid formats accepted) |
| `web/src/components/ErrorBoundary.test.tsx` | Error boundary renders fallback UI on child component crash |

The existing 22 Playwright E2E tests continue to pass with the auth rate limiter active, confirming no regressions from the new middleware.

## Load Tests

### k6 HTTP/WS Scenarios

Three k6 scenarios in `load/k6/scenarios/`:

| Scenario | VUs | Duration | Thresholds |
|----------|-----|----------|------------|
| `api-baseline.js` | 50 | 2 min | p95 < 200ms, errors < 0.1% |
| `relay-throughput.js` | 20 | 1 min | p95 relay latency < 50ms |
| `concurrent-agents.js` | 100 | 2 min | p99 < 500ms, errors < 0.1% |

Each scenario registers a test user in `setup()`, then exercises API endpoints (health, groups, devices, sessions) under load.

### Go QUIC Load Harness

`server/tests/loadtest/main.go` spawns N concurrent goroutines, each performing the full mTLS QUIC handshake and agent registration. Reports p50/p95/p99 latency for connect, handshake, and register phases.

```bash
# Default: 100 agents against localhost
cd server && go run ./tests/loadtest/ -agents=100 -addr=127.0.0.1:9090

# Custom agent count and address
cd server && go run ./tests/loadtest/ -agents=500 -addr=staging.example.com:9090
```

### CI integration

- **E2E** runs on every push and gates `merge-to-main` (includes Lighthouse CI audits)
- **Bundle size** runs on every push and gates `merge-to-main` (size-limit gzip check)
- **Load tests** run on `workflow_dispatch` and weekly schedule only (not on every push)
- **PageSpeed Insights** runs during staging CD deploy (requires `PSI_API_KEY`)
