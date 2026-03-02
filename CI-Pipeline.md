# CI Pipeline

## Triggers

Every push to `dev` or `main` and every pull request targeting `main` or `dev` runs the CI pipeline. A daily schedule (`0 6 * * *`) also triggers all jobs for CodeQL and security scanning.

## Job Graph

```
                          CI Workflow
   push → dev|main  /  pull_request → main|dev  /  schedule
                   │
        ┌──────────┼──────────────────────────────────────┐
        ▼          ▼            ▼            ▼             ▼
      Rust         Go          Web        Security       CodeQL           parallel
      ├─ lint      ├─ lint     ├─ test    ├─ govulncheck ├─ Go
      ├─ test      ├─ unit     └─ build   ├─ cargo audit ├─ TypeScript
      │            └─ integration         └─ npm audit   └─ Rust
      └─ generate golden files
               │
               ▼
        Golden verification     (needs Rust — consumes artifact)
               │
        SonarCloud Analysis     (needs Go unit + Rust test + Web)
        └─ downloads coverage artifacts from all 3 test jobs
               │
               └─────────── all 13 jobs must pass ─────────┐
                                                            ▼
                                              Auto-merge dev → main
                                              └─ Update coverage badge

           Go Benchmarks Workflow      Rust Benchmarks Workflow
           (CI success on dev)         (CI success on dev)
                    │                           │
                    ▼                           ▼
              Go Benchmarks              Rust Benchmarks
                    │                           │
                    └────── stored in gh-pages ──┘
```

## Jobs

The CI workflow contains **14 jobs** grouped by concern:

| Group | Jobs | Purpose |
|-------|------|---------|
| **Rust** | `rust-lint`, `rust-test` | `cargo fmt` + clippy, nextest + golden file generation + llvm-cov coverage |
| **Go** | `go-lint`, `go-unit`, `go-integration` | `go vet`, unit tests with coverage, QUIC integration tests |
| **Web** | `web-lint`, `web` | ESLint, Vitest (with v8 coverage) + Vite build |
| **Golden** | `golden` | Cross-language wire format verification (needs `rust-test` artifact) |
| **Security** | `security-audit` | govulncheck, cargo audit, npm audit |
| **CodeQL** | `codeql-go`, `codeql-js`, `codeql-rust` | GitHub Code Scanning with `security-and-quality` queries |
| **SonarCloud** | `sonarcloud` | Static analysis + coverage aggregation via SonarSource scan action |
| **Merge** | `merge-to-main` | Auto-merge `dev` → `main` after all 13 gate jobs pass |

## Sequencing

The **golden verification** job is sequenced after Rust so the Go verifier always works against freshly generated fixtures — this prevents Rust ↔ Go wire-format drift from going undetected.

Pull requests execute every job except auto-merge. Benchmarks only run on `dev` pushes.

## Coverage

The Go unit test job enforces a **70% minimum coverage** threshold — the build fails if coverage of production code drops below this level. Test utilities (`testutil/`) are excluded from the coverage calculation.

All three test jobs generate coverage artifacts that feed into SonarCloud:

| Language | Tool | Output | Artifact |
|----------|------|--------|----------|
| Go | `go test -coverprofile` | `server/coverage.out` | `go-coverage` |
| Rust | `cargo-llvm-cov` | `agent/lcov.info` | `rust-coverage` |
| TypeScript | `@vitest/coverage-v8` | `web/coverage/lcov.info` | `web-coverage` |

Each CI job posts a native Markdown summary (pass/fail counts, failed test names) to the GitHub Actions job summary tab for quick triage without digging into logs.

## SonarCloud Quality Gate

The `sonarcloud` job runs after Go unit, Rust test, and Web test jobs complete. It downloads all three coverage artifacts and runs `SonarSource/sonarqube-scan-action@v5` against the full codebase. The scan is skipped on scheduled runs.

Configuration lives in `sonar-project.properties` at the repo root (organization: `volchanskyi`, project key: `volchanskyi`).

Quality gate thresholds (configured in the SonarCloud UI):

| Metric | Condition | Value |
|--------|-----------|-------|
| New code coverage | ≥ | 80% |
| Overall coverage | ≥ | 70% |
| New bugs | = | 0 |
| New vulnerabilities | = | 0 |
| New code smells | = | 0 |
| Reliability rating on new code | = | A |
| Security rating on new code | = | A |
| Maintainability rating on new code | = | A |
| New security hotspots reviewed | = | 100% |
| Duplicated lines on new code | < | 3% |

If any threshold is breached, the `sonarcloud` job fails and blocks the auto-merge to `main`.

## Branch Protection

| Branch | Rules |
|--------|-------|
| `main` | No force pushes, no deletion |
| `dev` | All 13 gate jobs must pass before PR merge; no force pushes, no deletion |

Direct pushes to `dev` are allowed for daily development. PRs (including Dependabot) require all status checks to pass before merging.

## Benchmark Workflows

Two independent workflows, each triggered by `workflow_run` when CI completes successfully on `dev`:

- **Go Benchmarks** — `testing.B` + `-benchmem` for protocol codec, cert signing, DB, handshake
- **Rust Benchmarks** — Criterion 0.5 for frame/handshake encode/decode

Results are committed to `gh-pages` for historical tracking.
