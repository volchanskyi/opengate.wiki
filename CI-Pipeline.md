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
               └─────────── all 11 jobs must pass ─────────┐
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

The CI workflow contains **12 jobs** grouped by concern:

| Group | Jobs | Purpose |
|-------|------|---------|
| **Rust** | `rust-lint`, `rust-test` | `cargo fmt` + clippy, nextest + golden file generation |
| **Go** | `go-lint`, `go-unit`, `go-integration` | `go vet`, unit tests with coverage, QUIC integration tests |
| **Web** | `web` | Vitest + Vite build |
| **Golden** | `golden` | Cross-language wire format verification (needs `rust-test` artifact) |
| **Security** | `security-audit` | govulncheck, cargo audit, npm audit |
| **CodeQL** | `codeql-go`, `codeql-js`, `codeql-rust` | GitHub Code Scanning with `security-and-quality` queries |
| **Merge** | `merge-to-main` | Auto-merge `dev` → `main` after all 11 gate jobs pass |

## Sequencing

The **golden verification** job is sequenced after Rust so the Go verifier always works against freshly generated fixtures — this prevents Rust ↔ Go wire-format drift from going undetected.

Pull requests execute every job except auto-merge. Benchmarks only run on `dev` pushes.

## Coverage

The Go unit test job enforces a **70% minimum coverage** threshold — the build fails if coverage of production code drops below this level. Test utilities (`testutil/`) are excluded from the coverage calculation.

Each CI job posts a native Markdown summary (pass/fail counts, failed test names) to the GitHub Actions job summary tab for quick triage without digging into logs.

## Branch Protection

| Branch | Rules |
|--------|-------|
| `main` | No force pushes, no deletion |
| `dev` | All 11 gate jobs must pass before PR merge; no force pushes, no deletion |

Direct pushes to `dev` are allowed for daily development. PRs (including Dependabot) require all status checks to pass before merging.

## Benchmark Workflows

Two independent workflows, each triggered by `workflow_run` when CI completes successfully on `dev`:

- **Go Benchmarks** — `testing.B` + `-benchmem` for protocol codec, cert signing, DB, handshake
- **Rust Benchmarks** — Criterion 0.5 for frame/handshake encode/decode

Results are committed to `gh-pages` for historical tracking.
