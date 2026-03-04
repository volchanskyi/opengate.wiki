# CI Pipeline

## Triggers

Every push to `dev`, `main`, or `dependabot-dev` and every pull request targeting `main`, `dev`, or `dependabot-dev` runs the CI pipeline. A daily schedule (`0 6 * * *`) also triggers all jobs for CodeQL and security scanning.

## Branching Flow

```
dependabot/* ──► dependabot-dev ──► dev ──► main
                 (CI-gated)         (CI-gated)
```

- **`dependabot-dev`** — integration branch for all Dependabot dependency updates. Dependabot PRs target this branch. After all CI checks pass, the `merge-to-dev` job automatically merges into `dev`.
- **`dev`** — primary development branch. All feature work lands here. After all CI checks pass, the `merge-to-main` job automatically merges into `main`.
- **`main`** — stable branch. Receives code only via automated CI merge jobs, never via direct push.
- **`dependabot-dev` sync** — a nightly workflow (04:00 UTC) forward-merges `dev` into `dependabot-dev` to keep dependency updates tested against the latest code.

## Job Graph

```
                          CI Workflow
   push → dev|main|dependabot-dev  /  pull_request → main|dev|dependabot-dev  /  schedule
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
               └─────────── all 13 jobs must pass ─────────┬──────────────────┐
                                                            ▼                  ▼
                                              Auto-merge dev → main    Auto-merge dependabot-dev → dev
                                              └─ Update coverage badge  (only on push to dependabot-dev)
                                              (only on push to dev)

           Go Benchmarks Workflow      Rust Benchmarks Workflow
           (CI success on dev)         (CI success on dev)
                    │                           │
                    ▼                           ▼
              Go Benchmarks              Rust Benchmarks
                    │                           │
                    └────── stored in gh-pages ──┘
```

## Jobs

The CI workflow contains **15 jobs** grouped by concern:

| Group | Jobs | Purpose |
|-------|------|---------|
| **Rust** | `rust-lint`, `rust-test` | `cargo fmt` + clippy, nextest + golden file generation + llvm-cov coverage |
| **Go** | `go-lint`, `go-unit`, `go-integration` | `go vet`, unit tests with coverage, QUIC integration tests |
| **Web** | `web-lint`, `web` | ESLint, Vitest (with v8 coverage) + Vite build |
| **Golden** | `golden` | Cross-language wire format verification (needs `rust-test` artifact) |
| **Security** | `security-audit` | govulncheck, cargo audit, npm audit |
| **CodeQL** | `codeql-go`, `codeql-js`, `codeql-rust` | GitHub Code Scanning with `security-and-quality` queries |
| **SonarCloud** | `sonarcloud` | Static analysis + coverage aggregation via SonarSource scan action |
| **Merge** | `merge-to-main` | Auto-merge `dev` → `main` after all 13 gate jobs pass (push to `dev` only) |
| **Merge** | `merge-to-dev` | Auto-merge `dependabot-dev` → `dev` after all 13 gate jobs pass (push to `dependabot-dev` only) |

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

The `sonarcloud` job runs after Go unit, Rust test, and Web test jobs complete. It downloads all three coverage artifacts and runs `SonarSource/sonarqube-scan-action@v7` against the full codebase. The scan is skipped on scheduled runs.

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
| `main` | No force pushes, no deletion. Receives code only via `merge-to-main` CI job — never via direct push. |
| `dev` | All 13 gate jobs must pass before PR merge; no force pushes, no deletion |
| `dependabot-dev` | All 13 gate jobs must pass before PR merge (required for Dependabot auto-merge to work correctly) |

Direct pushes to `dev` are allowed for daily development. Dependency updates land on `dependabot-dev` and propagate to `dev` only after full CI validation.

## Benchmark Workflows

Two independent workflows, each triggered by `workflow_run` when CI completes successfully on `dev`:

- **Go Benchmarks** — `testing.B` + `-benchmem` for protocol codec, cert signing, DB, handshake
- **Rust Benchmarks** — Criterion for frame/handshake encode/decode

Results are committed to `gh-pages` for historical tracking.

## Dependabot Isolation

Dependabot PRs target `dependabot-dev` (not `dev` directly) to prevent broken dependency updates from interfering with feature development:

1. Dependabot opens a grouped PR against `dependabot-dev` (one PR per ecosystem)
2. `dependabot-auto-merge.yml` approves and enables GitHub auto-merge (squash)
3. CI runs on the PR — if all checks pass, GitHub merges into `dependabot-dev`
4. CI runs on the `dependabot-dev` push — if all 13 jobs pass, `merge-to-dev` merges into `dev`
5. CI runs on the `dev` push — if all 13 jobs pass, `merge-to-main` merges into `main`
6. A nightly sync workflow (04:00 UTC) merges `dev` back into `dependabot-dev` to keep it current

Grouping configuration in `.github/dependabot.yml` batches all updates per ecosystem into a single PR.
