# Core Runtime (`krab_core`)

> **Canonical version:** [docs/architecture/core_runtime.md](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/architecture/core_runtime.md) — if this page and the doc ever differ, the doc is authoritative.

## Scope and responsibility

[`krab_core`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/lib.rs) is the platform contract layer for all runtime crates and services. It defines:

- configuration loading and validation semantics
- shared HTTP middleware and response contracts
- resilience primitives and telemetry bootstrap
- database governance and migration controls
- signal/reactivity primitives used by rendering layers

Think of this crate as the "operating system" for the framework.

---

## Module-by-module behavior

### 1) Configuration and environment policy

Primary file: [`krab_core/src/config.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/config.rs)

Responsibilities:

- Resolve environment defaults for service name/host/port.
- Parse HTTP/security-related config (CORS origins, auth mode, limits).
- Enforce production safety rules (secret sourcing and non-dev constraints).

Invariants:

- Non-dev environments should fail fast on insecure or missing secret sources.
- Config parsing should be deterministic and typed.

*New in 0.6.0:*

- `KrabConfig::from_env` (deprecated in 0.3.0; it panicked on an invalid
  `KRAB_PORT`) is removed. Use `KrabConfig::from_env_checked` and handle the
  error.
- A mistyped `KRAB_ENVIRONMENT` (`Environment::Unknown`) requires an explicit
  `KRAB_CORS_ORIGINS`, like staging and prod. It already got prod secret rules
  but was exempt from the CORS check, so a typo shipped wildcard CORS.
- `validate()` outside dev rejects a JWKS URL combined with an HMAC-only
  `KRAB_JWT_ALLOWED_ALGS` (including the `HS256` default) — a combination that
  validated and then rejected every token as `algorithm_rejected`.

Extension pattern:

1. Add new field to config struct.
2. Add parsing default in `from_env_checked`.
3. Add explicit validation in `validate`.
4. Add unit tests for both valid and invalid paths.

### 2) HTTP runtime and middleware composition

Primary file: [`krab_core/src/http.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/http.rs)

Responsibilities:

- Build common middleware layers applied by services.
- Provide health/readiness/metrics handlers and response formats.
- Enforce auth + security headers + request tracing conventions.

Critical middleware expectations:

- Auth checks should fail closed on invalid credentials.
- Header parsing paths should never panic.
- CORS behavior should map invalid configuration to controlled HTTP responses.

Operational outputs:

- `/health`, `/ready`, `/metrics`, `/metrics/prometheus`
- request identifiers propagated via headers/log fields

*New in 0.6.0:*

- An inbound `x-request-id` longer than 128 bytes or outside `[A-Za-z0-9._:-]`
  is replaced with a fresh id instead of being echoed into responses, logs and
  downstream calls.
- The Prometheus latency histogram is `krab_http_request_duration_seconds`, with
  `_sum` and `_count` (backed by `RuntimeState::latency_sum_micros`). The 0.5.0
  name, `krab_request_duration_seconds`, is still emitted — buckets only — and
  is removed in 0.7.0. See [Operational Runbook](Operational-Runbook#metrics-and-alerts).
- GraphQL introspection blocking parses the query and matches `__schema` /
  `__type` selections (aliases and fragments included) instead of a substring
  match, and sets the engine's own `disable_introspection` as well.

### 3) Authentication and open paths

Primary files: [`krab_core/src/http_auth.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/http_auth.rs), [`krab_core/src/http_runtime.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/http_runtime.rs)

*This whole section is new in 0.6.0.* In 0.5.0 keys are
static environment maps only and failure reasons appear only in logs.

- **Remote JWKS.** A provider's `jwks_url` (the default provider's
  `KRAB_OIDC_JWKS_URL`) verifies tokens against the keys the identity provider
  publishes: fetched and cached off the request path, refreshed in the
  background (`KRAB_OIDC_JWKS_REFRESH_SECS`, default 300), and refetched once
  when a token names an unknown `kid` — rate-limited by
  `KRAB_OIDC_JWKS_MIN_REFETCH_SECS` (default 30, floored at 1) and
  single-flight. `https://` is required outside dev and redirects are not
  followed; documents are capped at 1 MiB. Unsupported and symmetric keys in a
  published set are skipped one at a time rather than failing the whole set. A
  set that never loaded answers 503. Without a Tokio runtime there is no
  background task; the set is refreshed on the request path once the interval
  has elapsed, with a warning.
- **Scheduled key retirement.** `KRAB_JWT_KEY_NOT_AFTER_JSON` (or a provider's
  `key_not_after`) maps a `kid` to the time it stops verifying. Impossible dates
  are rejected.
- **Failure reasons.** `AuthFailure` / `AuthFailureReason` classify every
  rejection; `krab_auth_failures_by_reason_total{reason}` counts them.
- **Kid-less tokens** are tried against every configured key, default first, up
  to 8 (`MAX_KIDLESS_KEY_TRIALS`). 0.5.0 tried one, so during a rotation a valid
  kid-less token signed with the other key was rejected.
- **Auth-failure limiter.** Only 401-class failures count; provider outages
  (503) and misconfiguration (500) no longer spend a client's budget. A store
  outage answers **503** (0.5.0 answers 429). A kid-less token from an address
  already over its budget is answered 429 before verification; a token naming a
  `kid` is always verified, so other callers' failures on a shared address
  cannot lock it out.
- **Policy resolved once.** `AuthPolicy` and `RuntimeState::{auth_policy,
  auth_open_paths, auth_failure_reasons}` resolve the claim policy and open-path
  list once per `RuntimeState`.
- **Public routes declared in code.** `RuntimeState::with_public_paths` is how a
  service declares its public routes; they are held in `code_public_paths` and
  checked through `RuntimeState::is_public_path`. `RuntimeState::public_paths`
  holds only `KRAB_AUTH_PUBLIC_PATHS`, which stays additive. An explicit
  `KRAB_AUTH_OPEN_PATHS` is the complete unauthenticated list: code-declared
  paths do not reopen routes it omits, and a warning,
  `auth_code_public_paths_ignored`, names them.
- **Deprecated default open paths.** The default open-path list still names
  application routes — `/`, `/contact`, `/api/contact`, `/api/status`,
  `/data/dashboard`, `/rpc/version`, `/rpc/now`, `/asset-manifest.json`,
  `/blog/*`, `/pkg/*` and the `/api/v1/auth/*` token endpoints. They leave the
  default in 0.7.0; the startup warning `auth_legacy_default_open_paths_in_use`
  lists them until then. `KRAB_AUTH_LEGACY_OPEN_PATHS=false` adopts the 0.7.0
  default now.
- `KRAB_BEARER_TOKEN` is read through `read_env_or_file`, so its `_FILE` and
  `_VAULT_REF` forms work; they were silently ignored.
- Both rate limiters increment and set expiry atomically. The global limiter
  logs as `global_per_ip_fixed_window`; it was logged as a token bucket, which
  it never was.

### 4) Database connectivity and governance

Primary module: [`krab_core/src/db/`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/db/) (`mod.rs`, `driver.rs`, `postgres.rs`)

Responsibilities:

- DB pool construction from typed config.
- migration execution and checksum validation.
- drift detection and rollback rehearsal helpers.
- promotion policy and governance audit records.

Governance invariants:

- migration drift must be detectable and reportable.
- promotion ordering should be policy-driven, not implicit.
- rollback flows must be testable and reproducible in CI.

*New in 0.6.0:* `run_migrations` (deprecated in 0.5.0)
is removed — use `run_versioned_migrations(&pool, &migrations,
MigrationFailurePolicy::Halt)` with your own `&[Migration]` slice. The feature
aliases `db` and `grpc` and the module alias `krab_core::grpc` (deprecated in
0.2.0) are removed; use `db-postgres`, `grpc-semantics` and
`krab_core::grpc_semantics`.

### 5) Resilience primitives

Primary file: [`krab_core/src/resilience.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/resilience.rs)

Responsibilities:

- Circuit breaker behavior for transient dependency failures.
- retry/backoff helper behavior for external calls.

Usage model:

- Services and orchestrator should use shared primitives instead of ad-hoc loops.

### 6) Telemetry bootstrap

Primary file: [`krab_core/src/telemetry.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/telemetry.rs)

Responsibilities:

- tracing initialization and baseline telemetry dimensions.
- consistent service naming/environment labels.

*New in 0.6.0:* use
`init_tracing_with_version(name, env!("CARGO_PKG_VERSION"))`. `init_tracing(name)`
is deprecated (removed in 0.7.0) because it logs `krab_core`'s own version as
the service's; `service_started` also carries the framework version as
`krab.version`. `RequestTelemetry`, `RedMetrics` and `EndpointMetrics` are
deprecated — nothing populates or reads them. `StreamTelemetry::first_visible_chunk_ms`
is now the first flush containing paintable text, distinct from `ttfb_ms`.

### 7) Signal/reactivity primitives

Primary file: [`krab_core/src/signal.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/signal.rs)

Responsibilities:

- reactive signal creation and effect execution model used by render/hydration logic.

*New in 0.6.0:* the context API
([ADR 0014](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0014-context-api-and-owners.md)) —
`provide_context`, `use_context`, `with_owner`, and `Owner` (`new`, `current`,
`with`, `dispose`). It works in SSR and in the browser; effects and memos keep
their scope across re-runs, and component tags and every `#[island]` body run
in their own scope. `provide_context` outside any scope is a no-op that logs
`context_provided_without_owner` — there is no thread-wide fallback, which on a
server would leak one request's values into the next.

### 8) Rendering: nodes, Suspense, streaming

Primary files: [`krab_core/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/lib.rs), [`krab_core/src/suspense.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/suspense.rs), [`krab_core/src/render_stream.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/render_stream.rs)

*New in 0.6.0:*

- **Breaking:** `Attribute` has a new public field, `dynamic`; struct literals
  need `dynamic: None` (or use `Attribute::new`). It carries reactive attributes
  ([ADR 0015](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0015-reactive-attributes.md)):
  `Attribute::dynamic`, `is_dynamic`, `current_value`, `DynamicAttributeValue`,
  `IntoAttributeValue`.
- **Breaking:** `Node` has a new variant, `Comment` — comments that take part in
  hydration, used by `<Suspense>` markers. Exhaustive matches need an arm. `Node`
  also implements `Default` (an empty fragment), so props holding `children`
  can derive `Default`.
- `krab_core::suspense::{suspense, use_suspense, SuspenseContext}` back
  `<Suspense>` ([ADR 0016](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0016-suspense-boundaries.md)).
  Resources created inside register with the nearest boundary; SSR renders the
  children (with initial data) or the fallback between `krab:suspense`
  markers. A refetch or an error does not bring the fallback back.
- `render_stream::{render_to_stream, render_to_stream_with, StreamOptions,
  RenderStream, STREAM_SWAP_SCRIPT}` and `Resource::with_server_loader` stream
  out of order ([ADR 0017](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0017-progressive-streaming-ssr.md)):
  the shell flushes with fallbacks, server loaders run, and each resolved
  boundary streams as a `<template>` that an external swap script
  (`/_krab/stream.js`, CSP-compatible) moves into place. Page-level only — a
  deferred boundary inside an island is not supported. Native targets only.
- `SuspenseMarker` (deprecated in 0.5.0) is removed; use
  `is_finalized_ssr_snapshot`.
- `<script>` and `<style>` children rendered by `view!` are raw text, with
  `</script`, `</style` and (in scripts) `<!--` neutralised. They used to be
  entity-escaped, so `=>` reached the browser as `=&gt;` and the script did not
  parse.
- `HeadContext::merge` merges tags by attribute *and* key, so
  `<meta name="author">` and `<meta property="author">` no longer replace each
  other. `LinkTag`/`ScriptTag` `extra_attrs` drop `on*` handler names, and
  `LinkTag` drops names that are not valid attribute names.
- `krab_core::image` (`optimized_image`, `ImageProps`) and
  `krab_core::style_scope` are deprecated, removed in 0.7.0.

### 9) Shared store and WebSockets

Primary files: [`krab_core/src/store.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/store.rs), [`krab_core/src/ws.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/ws.rs)

*New in 0.6.0:*

- `DistributedStore::incr_with_ttl` increments and sets expiry atomically (a
  Redis script; one lock section in `MemoryStore`). It is a provided method, so
  external implementations keep compiling.
- `MemoryStore::incr` on a non-numeric value returns an error and leaves the
  value alone, as Redis does; it used to overwrite it.
- `RedisStore` has tests against a real server — see
  [CI/CD and Governance](CI-CD-and-Governance#redis-store-tests).
- `WsRoom::connect` / `WsRoom::disconnect` (deprecated in 0.3.0) are removed.
  Use `WsRoom::join`, whose guard decrements the count on drop.

### 10) Server functions

Primary file: [`krab_core/src/server_fn.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/server_fn.rs)

*New in 0.6.0:* `#[server(stream)]` functions have a
browser half. On `wasm32` the call returns `ServerEventStream`, which POSTs the
arguments like any server function and yields parsed `ServerEvent`s (`event`,
`data`, `id`) as the body arrives; `SseParser` is the target-independent parser
behind it. In 0.5.0 every `#[server(stream)]` function failed to compile for
`wasm32`.

---

## Integration boundaries

Used directly by:

- [`service_auth/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_auth/src/main.rs)
- [`service_users/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users/src/main.rs)
- [`service_frontend/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/main.rs)
- [`krab_orchestrator/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/tooling/krab_orchestrator/src/main.rs)

Depends conceptually with:

- client hydration runtime: [Client Hydration](Client-Hydration)
- governance policy: [CI/CD and Governance](CI-CD-and-Governance)

---

## Change safety checklist

Before merging any `krab_core` change:

1. Run workspace checks and relevant target crate checks.
2. Validate service startup and readiness behavior still passes.
3. Confirm CI gates that rely on contract/DB policy still pass.
4. Update docs if behavior/contract changed.
   *New in 0.6.0:* a new public item without a doc comment fails the build —
   `krab_core` is `#![warn(missing_docs)]`, an error under
   `clippy -D warnings`.

## Related docs

- [`docs/security.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/security.md)
- [`docs/database.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/database.md)
- [CI/CD and Governance](CI-CD-and-Governance)
