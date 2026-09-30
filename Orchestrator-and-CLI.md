# Orchestrator and CLI

## Orchestrator (`krab_orchestrator`)

Main file: [`krab_orchestrator/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/tooling/krab_orchestrator/src/main.rs)

### Responsibilities

- Load [`krab.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/krab.toml) — *new in 0.5.0*, TOML only; `krab.yaml` and `krab.json` are no longer incidentally accepted
- Validate the manifest before spawning anything (*new in 0.5.0*)
- Resolve startup order from dependencies
- Own each service's identity and inject it at spawn (*new in 0.5.0*)
- Spawn and supervise services
- Restart on failure using configured policy
- Run health checks after start/restart

### Supervision loop semantics

- startup order resolved from dependency graph before initial spawn.
- each service child is tracked by name + process handle.
- exited processes are evaluated against effective restart policy.
- restart attempts are capped per service.
- health checks run after initial start and every restart attempt.

*New in 0.6.0:*

- **Windows:** every service is placed in a kill-on-close Job Object
  ([`job_object.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/tooling/krab_orchestrator/src/job_object.rs)),
  so services started through `cargo run` are terminated even if the
  orchestrator crashes or is killed. Before, the real service — a grandchild
  behind `cargo run` — could survive with its port bound, and the next start
  failed.
- **Watch mode** (`[watch]` in `krab.toml`) ignores editor swap and backup files
  (`.swp`, `~`, `.#*`, vim's `4913`, JetBrains `___jb_*`) and writes under
  `target/`, `.git/` and `node_modules/`, in both the event and the polling
  watcher. It used to restart every watched service on them.
- **Service logs** go to `<artifact root>/orchestrator/run-<ts>-<pid>/` — see
  [Artifact root](#artifact-root).

### Service identity

*New in 0.5.0. The published 0.4.0 orchestrator has none of this.*

`port` and `service_name` are typed fields on each `[services.X]` entry. The
orchestrator injects them into the child as `KRAB_PORT` and
`KRAB_SERVICE_NAME`. Precedence, lowest first: the inherited environment, then
the injected identity, then explicit `[services.X].env` entries.

- `service_name` defaults to the `[services.<key>]` table key. `port` has no
  default; a service that declares none still inherits whatever is ambient and
  logs `service_port_unpinned_inheriting_ambient_krab_port`.
- Without this, one exported `KRAB_PORT` moved every service onto the same port.
  The symptom was not a bind error but a readiness-probe timeout on a service
  running perfectly well — the probe still addressed the port the manifest
  asserted. `KRAB_SERVICE_NAME` had the identical defect and never failed at
  all: every service simply reported one identity in logs, metrics, protocol
  selection, and migration records.
- A service run directly (`cargo run --bin service_auth`) still takes the
  ambient value. See [ADR 0012](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0012-orchestrator-owns-service-identity.md).

This is **breaking for downstream `krab.toml` consumers**: a service's identity
now defaults to its manifest key, so a `[services.api]` entry running a binary
whose own default name is `backend` reports `service=api` in telemetry.
Declare `service_name = "backend"` to keep the old value.

### Manifest validation

*New in 0.5.0.* Checked before the first spawn, and reported by
`krab topology doctor` as violations:

- two services declaring the same `port`
- two services resolving to the same `service_name`
- a `port` outside 1–65535

A declared port that disagrees with the port in that service's probe URL is
warned about, not rejected — a probe may legitimately address a proxy.

### Policy layering

Service policy can come from legacy flat fields or nested policy blocks in [`krab.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/krab.toml). Effective getters in orchestrator normalize both forms.

*New in 0.5.0:* the manifest is parsed with `toml`, the same parser
`krab doctor` and `krab topology doctor` already use on this file. It was
previously parsed with `config`, which lowercases every key it reads — so
`[services.X].env` entries such as `RUST_LOG = "info"` reached children as
`rust_log`: invisible on Windows, whose environment variables are
case-insensitive, and wholly inert on Linux and macOS. Entries that have been
silently doing nothing will start taking effect.

*New in 0.6.0:* `krab topology doctor` accepts the flat
`healthcheck_url` / `restart_on_exit` keys the orchestrator has always accepted
(validating that the URL targets `/ready`). In 0.5.0 it rejects them, failing
configs the orchestrator runs.

### Config schema highlights

- `port`, `service_name` (*new in 0.5.0*)
- `depends_on`, `startup_dependencies`
- `restart_policy` (`on_exit`, `backoff_ms`, `max_attempts`)
- `healthcheck` (`url`, `timeout_ms`, `retries`, `interval_ms`)
- `[project] client_package` — the crate built as the browser bundle.
  *New in 0.6.0:* `service_frontend_islands` in this
  repository's `krab.toml`

## CLI (`krab_cli`)

Purpose: stable operational commands and developer tooling.

Primary entrypoint: [`krab_cli/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/tooling/krab_cli/src/main.rs)

Command groups include:

- Service scaffolding (`gen service`)
- API contract gates
- DB governance checks (drift, rollback, policy)
- topology governance (`topology doctor`, including the static duplicate-port and duplicate-identity checks — *new in 0.5.0*)
- environment/setup helpers (`doctor`, `env-check`)

### Framework-only commands

*New in 0.6.0:* `krab contract check|protocol-check`,
`krab db lifecycle|rollback|drift|rehearsal` and `krab release check|certify`
validate Krab's own reference services. They refuse to run outside a Krab
framework checkout (one whose `Cargo.toml` lists `crates/framework/krab_core` as
a workspace member), with one message pointing at `cargo test`,
`krab doctor --strict`, `krab topology doctor` and
`krab security dependency-gate`. In 0.5.0 they fail confusingly in a generated
project.

`krab db lifecycle`, `db rollback` and `db drift` also fail when no Postgres is
reachable (*new in 0.6.0*). In 0.5.0 they ran their
suites without `KRAB_REQUIRE_DB_TESTS=1`, each suite printed "executed NOTHING",
and the command reported success.

### Environment checks read `.env`

*New in 0.6.0:* `krab doctor` and `krab env-check` load
`./.env` before evaluating the environment policy. Variables already set in the
process environment always win; the loaded file and variable count are
reported on stderr. A fresh `krab new` project passes `krab doctor --strict`
after `cp .env.example .env`. In 0.5.0 both read the process environment only.

### Artifact root

*New in 0.6.0:* generated artifacts go under `.krab/`
by default, or under `KRAB_ARTIFACT_DIR` when set:

| Producer | Path |
|---|---|
| `krab db rehearsal` | `<root>/evidence/rollback-rehearsal-evidence.txt` |
| `krab release certify` (no `--out`) | `<root>/release-certify/local` |
| orchestrator service logs | `<root>/orchestrator/run-<ts>-<pid>/` |

`krab new` adds `.krab/` to the generated `.gitignore`. In 0.5.0 the root is
`internal/audit/`; 0.6.0 still uses an existing `internal/audit/` directory with
a deprecation warning, removed in 0.7.0 — set `KRAB_ARTIFACT_DIR=internal/audit`
to keep it. Rehearsal evidence and the certify bundle record the local
`git rev-parse HEAD` when `GITHUB_SHA` is unset (they recorded `local`).

### Service Generation

The CLI provides scaffolding for creating new services with specific API types.

```bash
krab gen service <NAME> --type <TYPE> [--exposure-mode single|multi] [--protocols <CSV>] [--path-deps <KRAB_CHECKOUT>]
```

`--type` is required. Supported types:

- `rest`: an Axum-based REST service.
- `graphql`: an Async-GraphQL service.
- `rpc`: RPC served over the REST surface (enables `krab_core`'s `rest` feature; the CLI prints a note saying so).
- `grpc`: enables `krab_core`'s `grpc-semantics` feature — gRPC status-code and `grpc-timeout` vocabulary for a gateway, **not** a gRPC transport. `tonic`/`prost` are not dependencies; see [ADR 0007](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0007-grpc-feature-disposition.md).

*New in 0.5.0:* the `[services.X]` entry the CLI registers in
[`krab.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/krab.toml) carries `port` and `service_name` alongside the
probe URL, so generated services are pinned the same way the workspace services
are.

*New in 0.6.0:*

- `--path-deps <krab checkout>` points the generated service's `krab_core`
  dependency at a local checkout, like `krab new --path-deps`. Both reject a
  directory that is not a Krab checkout.
- `--exposure-mode multi` declares the `capabilities`, `domain` and `adapters`
  modules it generates, so that code is compiled and reachable from `main`; in
  0.5.0 it was never compiled.
- `gen service` no longer asks you to add the crate to workspace members when
  there is no enclosing `[workspace]`.
- `krab topology split` picks the first split-service port in 3200–3499 not
  already assigned in `krab.toml`, and errors when the range is exhausted.
  `--register` handles single- and multi-line `members` arrays, trailing commas,
  comments and CRLF, and is idempotent; it used to corrupt `Cargo.toml` when the
  array had no trailing comma.
- `krab doctor` / `krab topology doctor` treat a `service_*` crate as a service
  boundary only if it builds a binary, so a library under `services/` (such as
  `service_frontend_islands`) is shared code, not a cross-service import.

Use in CI for stable interfaces instead of brittle grep/test-name coupling.

### Frontend build and dev loop

`krab build [--target all|frontend|client] [--release]` builds the server and/or
the browser bundle named by `[project] client_package`.
*New in 0.6.0:* `krab dev --watch` debounces properly — the `settle_ms` timer
restarts on every change, so a long save burst no longer rebuilds mid-burst —
and asset fingerprinting no longer accumulates stale `<stem>.<hash>.<ext>`
copies in `dist/`.

### CI-oriented command usage

- contract checks should be executed through CLI contract action wiring.
- DB lifecycle/rollback/drift checks should be executed through CLI DB action wiring.
- CI pipelines should avoid ad-hoc command duplication when stable CLI wrappers exist.
- in a project generated by `krab new`, the framework-only commands above do not apply; gate on `cargo test`, `krab doctor --strict`, `krab topology doctor` and `krab security dependency-gate`.
