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

### Config schema highlights

- `port`, `service_name` (*new in 0.5.0*)
- `depends_on`, `startup_dependencies`
- `restart_policy` (`on_exit`, `backoff_ms`, `max_attempts`)
- `healthcheck` (`url`, `timeout_ms`, `retries`, `interval_ms`)

## CLI (`krab_cli`)

Purpose: stable operational commands and developer tooling.

Primary entrypoint: [`krab_cli/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/tooling/krab_cli/src/main.rs)

Command groups include:

- Service scaffolding (`gen service`)
- API contract gates
- DB governance checks (drift, rollback, policy)
- topology governance (`topology doctor`, including the static duplicate-port and duplicate-identity checks — *new in 0.5.0*)
- environment/setup helpers

### Service Generation

The CLI provides scaffolding for creating new services with specific API types.

```bash
krab gen service <NAME> --type <TYPE>
```

Supported types:
- `rest` (Default): Scaffolds an Axum-based REST service.
- `graphql`: Scaffolds an Async-GraphQL service.
- `grpc`: Scaffolds a Tonic-based gRPC service. **Note**: This sets up dependencies but requires manual `.proto` file creation and `build.rs` configuration.

*New in 0.5.0:* the `[services.X]` entry the CLI registers in
[`krab.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/krab.toml) carries `port` and `service_name` alongside the
probe URL, so generated services are pinned the same way the workspace services
are.

Use in CI for stable interfaces instead of brittle grep/test-name coupling.

### CI-oriented command usage

- contract checks should be executed through CLI contract action wiring.
- DB lifecycle/rollback/drift checks should be executed through CLI DB action wiring.
- CI pipelines should avoid ad-hoc command duplication when stable CLI wrappers exist.