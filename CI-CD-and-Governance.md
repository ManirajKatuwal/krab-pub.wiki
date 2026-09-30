# CI/CD and Governance

> ## GitHub Actions has never executed on this repository
>
> Every workflow run fails at startup with zero jobs — an account-level billing
> condition, not a defect in the workflow definitions. **No commit here has ever
> been validated by CI.**
>
> The gates below describe what the workflows are *defined* to enforce. What
> actually backs a release today is a containerised run against the same command
> surface, recorded per release in
> [`docs/operations/`](https://github.com/ManirajKatuwal/krab-pub/tree/main/docs/operations).
>
> "Verified in a containerised run" and "enforced on push" are different claims.
> Do not conflate them in release evidence. When Actions starts running, delete
> this callout — until then, read every "must pass" on this page as "is defined
> to be required", not "was checked".

## Core workflows

Fourteen, all under [`.github/workflows/`](https://github.com/ManirajKatuwal/krab-pub/tree/main/.github/workflows):

| Workflow | Enforces |
|---|---|
| [`ops-hardening.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/ops-hardening.yaml) | layout, version pinning, fmt, clippy `-D warnings` (*new in 0.6.0*: including `krab_core`'s `missing_docs`), rustdoc, `cargo-deny`, publish dry-run, release certify |
| [`generated-project.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/generated-project.yaml) | `krab new` output builds, tests, and lints — all five templates (`default`, `saas`, `edge-ssr`, `event-stream`, `fullstack`; `fullstack` is *new in 0.5.0*); *new in 0.6.0*: also `krab gen service` output, single and multi mode |
| [`reference-app.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/reference-app.yaml) | `islands_rpc` on native and `wasm32`, plus browser suites in headless Chrome |
| [`dependency-security.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/dependency-security.yaml) | `cargo-audit`, SBOM |
| [`api-contract.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/api-contract.yaml) | contract check, protocol parity, protocol matrix |
| [`db-lifecycle.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/db-lifecycle.yaml) | migration lifecycle, rollback sim, drift, rehearsal evidence |
| [`e2e-depth.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/e2e-depth.yaml) | multi-service E2E via docker-compose |
| [`nft.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/nft.yaml) | load and non-functional gates against `benchmarks/thresholds.json`, plus (*new in 0.5.0*) multi-replica shared-state validation of the per-IP auth-failure counter |
| [`topology-matrix.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/topology-matrix.yaml) | single vs split topology — *new in 0.5.0*, the legs now take different assertion paths on the env the workflow sets, rather than running byte-identical code |
| [`streaming-slo-gate.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/streaming-slo-gate.yaml) | streaming SLO thresholds |
| [`wasm-size.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/wasm-size.yaml) | WASM bundle size budget — *new in 0.6.0*: also checks the bundle contains `data-krab-boundary-state` (a real runtime, not the no-`web` stub); it grepped for `Hydrating island`, which only `debug` builds contain, and so failed every correct release build |
| [`release-attestation.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/release-attestation.yaml) | provenance hashes, certification bundle |
| [`rustdoc-publish.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/rustdoc-publish.yaml) | docs publish |
| [`service-smoke.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/service-smoke.yaml) | per-service smoke |

## Workflow intent and gate semantics

### Ops hardening

- defined to block on format/lint/test/doc/dependency checks.
- ensures baseline engineering quality before merge.
- *new in 0.6.0*: every public item in `krab_core` is
  documented, and `#![warn(missing_docs)]` — an error under
  `clippy -D warnings` — keeps it that way (521 items were undocumented).

### API contract

- validates API behavior through stable contract-oriented checks.
- intended to prevent accidental envelope or route contract drift.

### DB lifecycle

- validates migration lifecycle, rollback, and drift checks.
- intended to enforce migration governance policy under CI.
- *new in 0.5.0*: runs `krab_core`'s `db_tests` against the job's
  Postgres service with `KRAB_REQUIRE_DB_TESTS=1`, so a skipped test is a
  failure rather than a silent green. `ops-hardening.yaml`'s per-driver steps
  are compile-isolation checks only.
- *new in 0.6.0*: `krab db lifecycle`, `db rollback`
  and `db drift` fail without a reachable Postgres. In 0.5.0 only
  `db rehearsal` set `KRAB_REQUIRE_DB_TESTS=1`; the other three printed
  "executed NOTHING" and reported success. All four, with `krab contract` and
  `krab release`, refuse to run outside a Krab framework checkout.

### Metrics and alert rules

- *new in 0.6.0*: a test fails if
  [`monitoring/alert_rules.yml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/monitoring/alert_rules.yml)
  or the Grafana dashboard query a metric the Prometheus exposition does not
  contain. It covers `ServiceNotReady` (which queried `krab_dependency_up`, a
  metric no service emits; now `krab_readiness_status == 0`) and the latency
  alerts (which query `krab_http_request_duration_seconds`, emitted by 0.5.0 as
  `krab_request_duration_seconds` without `_sum`/`_count`). See
  [Operational Runbook](Operational-Runbook#metrics-and-alerts).

### Redis store tests

- *new in 0.6.0*: `RedisStore` has tests against a real
  server, pointed at by `KRAB_TEST_REDIS_URL`. They skip loudly without one and
  fail under `KRAB_REQUIRE_REDIS_TESTS=1`, covering TTL semantics, the atomic
  `incr_with_ttl` script, `PERSIST` on a zero TTL, `SET NX` leases and literal
  glob characters in `keys_with_prefix`. No workflow sets `KRAB_TEST_REDIS_URL`
  yet, so they run only where you provide a server.

### Service smoke

- validates runtime health endpoints for key services.
- includes users runtime readiness checks (not compile-only).

## Governance artifacts

- Release policy: [`RELEASE_POLICY.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/RELEASE_POLICY.md)
- Dependency policy: [`deny.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/deny.toml)
- Audit evidence: generated locally by `krab release certify` (not tracked in the repository). *New in 0.6.0:* written to `.krab/release-certify/local` unless `--out` or `KRAB_ARTIFACT_DIR` says otherwise, and stamped with the local `git rev-parse HEAD` when `GITHUB_SHA` is unset — see [Orchestrator and CLI](Orchestrator-and-CLI#artifact-root)

## Policy consistency model

- Release policy language in [`RELEASE_POLICY.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/RELEASE_POLICY.md) should match enforced CI gates.
- Dependency policy in [`deny.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/deny.toml) should align with release criteria statements.
- Governance docs should be updated whenever a gate's behavior changes.

## Gate expectations

Required for promotion. Since Actions does not run, each must be satisfied by a
containerised or local run and recorded in the release checklist:

- formatting/lint/tests
- contract and DB lifecycle checks
- service smoke including users runtime readiness
- `cargo publish --workspace --dry-run`

Three traps when reproducing these outside Actions:

- `cargo test --workspace` proves little. `krab_core` has no default features, so
  it compiles a fraction of the surface — `cargo test -p krab_core --all-features`
  is the run that matters.
- `krab db rehearsal` needs a reachable database and `KRAB_REQUIRE_DB_TESTS=1`.
  *New in 0.5.0*, it writes no evidence file when the rehearsal does not
  run; it used to record `rollback_rehearsal: ok` for a rehearsal that had
  skipped for want of a database. An absent evidence file is the honest outcome,
  not a tooling failure. *New in 0.6.0*, the file lands
  in `.krab/evidence/` (or `$KRAB_ARTIFACT_DIR/evidence/`) rather than
  `internal/audit/evidence/`.
- Run the publish dry-run on the host, not in a Linux container mounted onto a
  Windows checkout. `cargo publish` refuses a dirty tree, and Linux git reads a
  CRLF working tree against an LF index as ~155 modified files.
  `git diff --ignore-cr-at-eol --stat` coming back empty is how you tell a false
  failure from a real one. Only this gate consults git.

## Promotion policy

Use release channels and criteria from [`RELEASE_POLICY.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/RELEASE_POLICY.md) as source of truth.

## Change management checklist

When modifying workflows:

1. update this doc + relevant wiki pages.
2. ensure local reproducibility of changed gate commands.
3. confirm no gate regression by running the changed commands yourself — PR runs
   cannot confirm anything while Actions is not executing.
