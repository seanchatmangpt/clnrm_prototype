# clnrm_prototype

`clnrm_prototype` is the home of the `clnrm` crate (version 0.2.0), described in `Cargo.toml` as a
"Deterministic, hermetic execution environment for testing and validation". The crate header in `src/lib.rs`
calls it the Cleanroom Testing Framework: a Rust library plus a `cleanroom` CLI that run commands and tests in
isolated environments with security policies, deterministic execution, container backends, and observability.
It is MIT licensed (`LICENSE`; `Cargo.toml` `[package]`). The `repository` field in `Cargo.toml` still points at
`https://github.com/sac/ggen`; this checkout's remote is `https://github.com/seanchatmangpt/clnrm_prototype`.

## What is in the tree

- Library crate `clnrm`, whose public modules are declared in `src/lib.rs`: `cleanroom`, `scenario`, `policy`,
  `backend`, `builder`, `containers`, `services` (behind the `services` feature), `observability`, `otel`,
  `coverage`, `snapshots`, `attest`, `lifecycle`, `runtime`, `determinism`, `limits`, `ids`, and `test_utils`.
- Three binaries declared in `Cargo.toml`: `cleanroom` (`src/bin/cleanroom.rs`), `bench` (`src/bin/bench.rs`),
  and `micro_cli` (`src/bin/micro_cli.rs`).
- Cargo features from `Cargo.toml` `[features]`: `coverage`, `signing`, `services`, `advanced_benchmarks`.
- Criterion benchmarks under `benches/`; `production_benchmarks` and `dev_deps_contract` use `harness = false`.
- The test suite under `tests/`, example programs under `examples/`, and documentation under `docs/`.
- `bin/validate-crate`, a shell script that mimics the publish checks without publishing (`bin/README.md`).

## Prerequisites

- A Rust toolchain; the getting-started tutorial asks for 1.70+ (`docs/guides/getting-started-tutorial.md`).
- Docker, for the testcontainers-backed paths (`Cargo.toml` depends on `testcontainers` 0.25 and
  `testcontainers-modules` 0.13; `Makefile.toml` sets `[env.TESTCONTAINERS]`).
- The `cargo-make` tool, only if you want the task aliases defined in `Makefile.toml`.

## Build and run

```bash
$ git clone https://github.com/seanchatmangpt/clnrm_prototype.git
$ cd clnrm_prototype
$ cargo build --all-features
$ cargo run --bin cleanroom -- --help
$ cargo run --bin cleanroom -- run echo "hello world"
$ cargo run --bin cleanroom -- --output json run python3 --version
```

The CLI subcommands declared in `src/bin/cleanroom.rs` are `run`, `env`, `swarm`, `bench`, and `version`, with
global `--output {text,json,quiet}` and `--verbose` flags. `docs/CLI_COMMAND_TREE.md` and
`docs/CLI_ARCHITECTURE.md` describe the intended command tree.

## Library usage

```rust
use clnrm::{run, run_with_policy, Assert, Policy, SecurityLevel};

// One-shot execution (src/lib.rs, `run`)
let result = run(["echo", "hello world"])?;
result.assert_success();
assert_eq!(result.stdout.trim(), "hello world");

// Policy-based execution (src/lib.rs, `run_with_policy`)
let policy = Policy::with_security_level(SecurityLevel::High);
let result = run_with_policy(["python3", "--version"], &policy)?;
result.assert_success();
```

```rust
use clnrm::{scenario, CleanroomConfig, CleanroomEnvironment};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut environment = CleanroomEnvironment::new(CleanroomConfig::default()).await?;
    let outcome = environment
        .execute_test("integration_test", || Ok::<String, clnrm::Error>("done".to_string()))
        .await?;
    println!("{outcome}");
    environment.cleanup().await?;
    Ok(())
}

fn multi_step() -> clnrm::Result<clnrm::RunResult> {
    scenario("two steps")
        .step("first", ["echo", "one"])
        .step("second", ["echo", "two"])
        .run()
}
```

`SecurityLevel` (`src/policy.rs`) has the variants `Low`, `Medium`, `High`, `Maximum`, and `Standard`.
`Policy::locked()` and `Policy::standard()` are constructors, and `Policy::validate()` checks a policy at runtime.
`RunResult` (`src/scenario.rs`) exposes `exit_code`, `stdout`, `stderr`, `duration_ms`, and `backend`; the `Assert`
trait (`src/assertions.rs`) adds `assert_success` and `assert_stdout_contains`. `src/prelude.rs` re-exports the
common items (`run`, `Scenario`, `Assert`, `Policy`, `Backend`, and the service types). The service helpers
`Postgres` and `Redis` in `src/services/` are compiled only with the `services` feature.

Mock time (`src/test_utils/mock_time.rs`, re-exported from `src/lib.rs`):

```rust
use clnrm::{conditional_sleep, MockTime};
use std::time::Duration;

let clock = MockTime::new();
clock.advance(Duration::from_secs(10));
conditional_sleep(Duration::from_secs(10)).await; // instant in test mode
```

## Tests

The suite is organised as described in the module docs of `tests/mod.rs`:

```
tests/
├── mod.rs                     # target `mod`: core, integration, performance, fixtures, helpers, examples, legacy
├── core/                      # unit tests for config, containers, environment, limits, policies, runtime, ...
├── integration/               # commands, containers, file operations, performance, scenarios, security
├── performance/               # benchmarks, stress, memory
├── fixtures/                  # TestEnvironments, TestEnvironmentBuilder, TestConfigs, TestPolicies, mock_time
├── templates/                 # unit, integration, performance, security, error-handling templates
├── legacy/                    # bdd_tests.rs (migration in progress)
└── *_test.rs, eighty_twenty_test_suite.rs, mock_time.rs, validator_test.rs   # standalone targets
```

Shared fixtures are compiled into the `mod` target through `tests/mod.rs` (`pub mod fixtures;`), so tests inside
that target import them as `use crate::fixtures::{TestEnvironments, ...}` (see `tests/core/environment.rs`).
They are not part of the published `clnrm` crate. `tests/README.md`, `tests/MOCK_TIME_GUIDE.md`, and
`tests/CORE_TEAM_TEST_BEST_PRACTICES.md` document the fixtures and conventions.

```bash
$ cargo test --all-features                      # everything
$ cargo test --test mod --all-features           # core + integration + performance modules
$ cargo test --test integration_tests            # standalone integration target
$ ./run_fast_tests.sh                            # sets SKIP_SLOW_TESTS=1 SKIP_DOCKER_TESTS=1
```

## Task aliases and CI

`Makefile.toml` defines `cargo-make` tasks; the main ones are `build`, `fmt`, `lint`, `test`, `test-unit`,
`test-integration`, `test-doc`, `test-containers-all`, `test-coverage` (tarpaulin), `bench-all`, `docs-build`,
`audit-all`, `ci` (`fmt-check`, `lint`, `test`, `audit-all`, `docs-test`), and `ci-containers`.
`.github/workflows/ci.yml` runs on pushes to `master` and `develop` and on pull requests to `master`, with jobs
`check` (fmt, clippy with `-D warnings`, doc), `build`, `test` (lib, integration targets, doc tests, examples),
`coverage` (`cargo llvm-cov`), `security` (`cargo audit`, `cargo deny`), `benchmark`, `dependency-review`, and
`ci-success`. `nightly.yml` and `release.yml` sit beside it; `.github/dependabot.yml` is configured.

## Documentation

- `docs/README.md` indexes the set; `docs/architecture-overview.md`, `docs/container-lifecycle.md`,
  `docs/test-execution-flow.md`, `docs/security-architecture.md`, and `docs/performance-monitoring.md` cover the
  core architecture; `docs/error-architecture.md`, `docs/error-flow-diagrams.md`, and `docs/error-examples.md`
  cover the error system.
- `docs/api/README.md` plus `configuration-reference.md`, `type-system.md`, `module-reference.md`, and
  `error-catalog.md` describe the public API.
- `docs/guides/getting-started-tutorial.md`, `best-practices.md`, `testing-strategy.md`, `migration-guide.md`.
- `docs/development/` (setup, benchmarking, release process, checklist) and `docs/operations/` (production
  runbook, monitoring, performance tuning, disaster recovery, troubleshooting).
- `docs/adr/` holds ADR-001 through ADR-006 (backend abstraction, singleton containers, deterministic execution,
  error hierarchy, security isolation, resource monitoring).
- `docs/TEST_BEST_PRACTICES.md`, `docs/TEST_QUALITY_ASSURANCE.md`, `docs/CORE_TEAM_TEST_PRACTICES.md`.
- `docs/archive/` keeps earlier validation and swarm reports (Docker validation, production readiness, mock
  detection, and similar); treat them as historical records rather than current measurements.
- `docs/ggen-test-harness-spec.md`, `docs/ggen-test-strategy.md`, `docs/jira/`, and `FORWARD_DEPLOYMENT.md`
  record the project's tie-in to the ggen ecosystem and the author's forward-deployment portfolio.
- `examples/README.md` lists the example programs; several are kept as `*.rs.disabled` and are not compiled.
- `CHANGELOG.md` tracks `0.2.0` (2025-10-14) and an Unreleased section; `CONTRIBUTING.md` has the contribution
  process.

## Repository status

| Item | Value | How it was derived |
|------|-------|--------------------|
| As-of commit | `d221746` (`d221746b81da123beb367922c348edfa6b883dbc`) | `git rev-parse HEAD` |
| Branch | `master` | task brief; CI triggers on `master` and `develop` |
| Primary language | Rust (`.rs`, 50628 lines; next is `.toml` at 1435) | `git ls-files '*.rs' \| xargs wc -l`, `git ls-files '*.toml' \| xargs wc -l` |
| Active source lines | 50628 lines of `.rs` across 145 files (`src/` 30884, `tests/` 12742) | `git ls-files '*.rs' \| xargs wc -l`, `git ls-files '*.rs' \| wc -l` |
| Markdown docs | 121 `.md` files | `git ls-files '*.md' \| wc -l` |
| Last commit | 2026-12-05T22:03:50-08:00, "chore: preserve in-flight work (sweep 2026-12-05)" | `git log -1 --format=%cI`, `git log -1 --format=%s` |
| README last changed | 2025-10-14 | `git log -1 --format=%cI -- README.md` |
| Status | active | HEAD landed 3 days before the 2026-12-08 as-of date; prior commit `973ac23` is dated 2026-11-16 |

The history is short (38 commits, first dated 2025-10-13, `git log --format=%cI | tail -1`), and the two most
recent commits are "preserve" snapshots rather than feature work, so recent activity is maintenance sweeps and
dependency updates (`git log -5 --format='%h %cI %s'`).
