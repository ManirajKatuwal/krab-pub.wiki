# Troubleshooting Playbook

> **Canonical version:** [docs/guides/troubleshooting.md](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/guides/troubleshooting.md) — if this page and the doc ever differ, the doc is authoritative.

## Triage matrix

| Symptom | Likely layer | First file to inspect |
|---|---|---|
| Hydration fallback alert | Client/macros | [`krab_client/src/hydration.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/hydration.rs) |
| Every island stuck at `missing-definition` after upgrading | Browser bundle | bundle built from `krab_client` instead of the crate that defines the islands (*new in 0.6.0*) — see [Hydration issues](#hydration-issues) |
| Bundle fails to load; 404 on `pkg/snippets/…` | Static serving | serve the whole `pkg/` directory (*new in 0.6.0*) |
| Page never hydrates under Krab's security headers | CSP | an inline executable `<script>`; serve it as a file (see [Service Frontend](Service-Frontend#content-security-policy)) |
| Route returns unexpected 404/500 | Service router | [`service_frontend/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/main.rs) + generated route registration ([`build.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/build.rs)) |
| Ready fails but health passes | Service dependency | [`service_users/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users/src/main.rs) |
| Readiness probe times out on a service that is running fine | Service identity | an ambient `KRAB_PORT` overriding the per-service default — pin [`krab.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/krab.toml) `[services.X].port` (*new in 0.5.0*) |
| Health and ready green, every API route 500 | Router assembly | a router missing `apply_common_http_layers`, which is what inserts `AuthContext` |
| Every JWT request 503 | Auth / JWKS | remote key set never loaded — `KRAB_OIDC_JWKS_URL` unreachable or not `https://` outside dev (*new in 0.6.0*) |
| Auth failures answered 503 during a Redis incident | Auth-failure limiter | expected: a store outage is 503, not 429 (*new in 0.6.0*) |
| Startup refused for a missing `KRAB_CORS_ORIGINS` in what should be dev | Config | a mistyped `KRAB_ENVIRONMENT` is `Unknown`, which now needs explicit CORS (*new in 0.6.0*) |
| Latency alerts and dashboards show no data | Metrics | 0.5.0 emits `krab_request_duration_seconds`; the rules query `krab_http_request_duration_seconds` — see [Operational Runbook](Operational-Runbook#metrics-and-alerts) |
| Contract gate CI fails | CLI/workflow | [`krab_cli/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/tooling/krab_cli/src/main.rs) |
| `krab contract`/`db`/`release` exits at once in your own project | CLI scope | expected: framework-only commands refuse outside a Krab checkout (*new in 0.6.0*) — see [Orchestrator and CLI](Orchestrator-and-CLI#framework-only-commands) |
| DB lifecycle gate fails | DB governance | [`krab_core/src/db/`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/db/) — *new in 0.6.0*: also fails when no Postgres is reachable |

## Hydration issues

Symptoms:

- UI islands not interactive
- boundary fallback alert rendered

Checks:

1. Inspect browser console for hydration diagnostics from [`krab_client`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/hydration.rs) — an `island_panic` diagnostic carries the panic message (*new in 0.6.0*).
2. Confirm island props are valid JSON and schema-compatible.
3. Verify island registration path in [`krab_macros/src/island.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/island.rs).
4. Check `data-krab-boundary-state` on the wrapper: `missing-definition` means the bundle never registered that island. *New in 0.6.0:* `krab_client` contains no islands, so the bundle must be built from the crate that defines them, for `wasm32`, with its `web` feature — e.g. `/pkg/service_frontend_islands.js` for the reference frontend, not `/pkg/krab_client.js`.
5. A state stuck at `ssr` on every island after the first failing one is the 0.5.0 behaviour for a panicking island; *new in 0.6.0*, the failing island is marked `error` and hydration continues.

## Service startup failures

Checks:

1. Validate environment via [`.env.example`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.env.example).
2. Confirm DB connectivity and driver settings.
3. Check orchestrator healthcheck and restart policy in [`krab.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/krab.toml).
4. Reproduce the policy checks with `krab doctor --strict` / `krab env-check --strict`. *New in 0.6.0:* both load `./.env` (process variables win); in 0.5.0 they read the process environment only, so export the values first.

Deep checks:

- confirm dependency graph in orchestrator startup order.
- inspect restart-attempt cap behavior and backoff timing.
- verify endpoint-specific readiness dependencies are actually reachable.
- on Windows, a previous run's service still holding its port after the orchestrator died: fixed by the kill-on-close Job Object (*new in 0.6.0*); on 0.5.0, end the orphaned process.

## CI failures

Checks:

1. Identify failing workflow in [`.github/workflows/`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows).
2. Re-run equivalent local command (check/test/deny/contract command).
3. Review policy constraints in [`RELEASE_POLICY.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/RELEASE_POLICY.md) and [`deny.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/deny.toml).

Workflow-specific hints:

- API contract: ensure schema/contract snapshots were intentionally changed.
- DB lifecycle: check migration ordering, checksum, and rehearsal artifacts (*new in 0.6.0*: under `.krab/evidence/` unless `KRAB_ARTIFACT_DIR` is set).
- service-smoke: verify startup env and readiness loops for users/auth/frontend.
- ops-hardening: a new undocumented public item in `krab_core` fails clippy (`missing_docs`, *new in 0.6.0*).

## Escalation artifacts

- service logs with request IDs
- failing command output
- relevant workflow URL/run id

## Recovery procedure template

1. isolate failing layer from matrix above.
2. reproduce with minimal local command.
3. collect logs with request IDs and timestamps.
4. apply targeted fix + regression test.
5. re-run affected CI workflow(s) and document closure.
