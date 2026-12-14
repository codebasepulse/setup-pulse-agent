# Setup Codebase Pulse Agent

Install the standalone **`pulse-agent`** NativeAOT CLI binary on Linux, macOS, and Windows runners (with SHA256 verification) to enforce **Non-Functional Regression (NFR) quality gates** across your CI/CD pipeline.

**Codebase Pulse** catches the regressions that silently slip past green `200 OK` builds and functional tests — N+1 SQL queries, memory spikes, flaky tests, `p99` latency drift, bloated JS bundles or Docker images, and new security findings — automatically compared against your branch baseline.

---

## Quick Start

```yaml
name: Codebase Pulse CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  quality-gate:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write # Required only if posting PR summary comments
    env:
      CBP_API_KEY: ${{ secrets.CBP_API_KEY }}

    steps:
      - uses: actions/checkout@v4

      - name: Setup Codebase Pulse Agent
        uses: codebasepulse/setup-pulse-agent@v1

      # 1. Tests + Runtime (OpenTelemetry N+1 SQL, HTTP fan-out, RAM/CPU spikes)
      - name: Run Tests with Runtime Guard
        run: pulse-agent test --runtime -- npm test

      # 2. Artifacts (Web bundle raw/gzip/brotli & Docker image size gates)
      - name: Check Build Artifacts
        run: pulse-agent artifacts frontend:web=./dist

      # 3. Codebase (SARIF 2.1 static analysis / security drift & Git repo hygiene)
      - name: Check Static Analysis & Repo Hygiene
        run: |
          pulse-agent scan -f results.sarif
          pulse-agent repo

      # 4. Unified Verdict & Single PR Comment
      - name: Post Unified Summary
        if: always()
        run: pulse-agent summary --vcs-token "${{ secrets.GITHUB_TOKEN }}"
```

---

## Modules Covered by `pulse-agent`

`pulse-agent` is **language- and stack-agnostic**, built around open standards (`JUnit XML`, `OTLP`, `SARIF 2.1`, `OCI/Docker`) and local pre-aggregation on your CI runner:

| Module | CLI Command | What It Catches Before Production | Supported Ecosystems & Formats |
| :--- | :--- | :--- | :--- |
| **Tests** | `pulse-agent test` | Flaky tests (commit-aware state machine), test duration regressions calibrated against CI runner CPU/RAM/I/O noise, failure spikes | JUnit XML (`pytest`, `Vitest`, `Playwright`, `Gradle`, `Maven`, `gotestsum`), Jest JSON, `.trx`, `cargo test` |
| **Runtime** | `pulse-agent runtime`<br>`pulse-agent test --runtime` | Silent **N+1 SQL queries**, external HTTP fan-out, error spans, payload bloat, Peak RAM & CPU spikes under passing tests | Any **OpenTelemetry (`OTLP`)** instrumented app (Node/TS, Python, Go, .NET, Java, Rust) |
| **Performance** | `pulse-agent loadtest`<br>`pulse-agent benchmark` | Endpoint `p50`/`p95`/`p99` latency regressions, throughput drops, error rates under load, and critical-path microbenchmark drift | **Load:** `k6`, `oha`, `Goose`, `NBomber`<br>**Bench:** `BenchmarkDotNet`, `Criterion`, `pytest-benchmark`, `vitest bench`, `go test -bench`, `JMH`, `Google Benchmark` |
| **Artifacts** | `pulse-agent artifacts` | Bloated frontend bundles (`raw` / `gzip` / `brotli`), oversized Docker/OCI layers, unexpected files in archives or Lambda zips | Directories, files, `:web` bundles, archives (`.zip`/`.tgz`), packages, `:docker` images |
| **Codebase** | `pulse-agent scan`<br>`pulse-agent repo` | New security/linter issues hidden under legacy warnings, oversized binaries committed without Git LFS, repository bloat | **SARIF 2.1** (`Semgrep`, `Trivy`, `CodeQL`, `ESLint`, `Bandit`, `golangci-lint`, `Clippy`, `Roslyn`) & Git |

---

## Module Examples

### Performance — Load Tests & Microbenchmarks

```yaml
      # Grafana k6 load test against staging or preview environment
      - name: API Load Test Gate
        run: pulse-agent loadtest k6 -f k6-summary.json -- k6 run --summary-export=k6-summary.json loadtest.js

      # Microbenchmarks (vitest-bench, pytest-bench, go-bench, criterion, bdn, jmh, google-bench)
      - name: Microbenchmark Gate
        run: pulse-agent benchmark vitest-bench -f bench.json
```

### Artifacts — Web Bundles & Docker Images

```yaml
      - name: Bundle & Container Size Gate
        run: |
          pulse-agent artifacts frontend:web=./dist
          pulse-agent artifacts api:docker=myorg/api:${{ github.sha }}
```

### Pinning a Specific Agent Version

```yaml
      - uses: codebasepulse/setup-pulse-agent@v1
        with:
          version: '1.0.0'
```

---

## Action Inputs

| Input | Description | Required | Default |
| :--- | :--- | :---: | :--- |
| `version` | `pulse-agent` version to install (`latest` or an exact version such as `1.0.0`) | No | `latest` |
| `base-url` | Base distribution URL for downloading `pulse-agent` and `.sha256` checksums | No | `https://get.codebasepulse.com` |
| `skip-verify` | Skip SHA256 checksum verification (`true` / `false`) | No | `false` |

## Supported Runners

- **Linux:** `x64`, `arm64`
- **macOS:** `x64`, `arm64` (Apple Silicon)
- **Windows:** `x64`, `arm64`

## License

[MIT](LICENSE)
