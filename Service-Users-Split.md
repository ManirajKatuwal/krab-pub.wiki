# Service: Users Split (`service_users_split`)

## Role

[`service_users_split/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users_split/src/main.rs) is the in-tree split-topology reference service: one domain contract sitting behind a REST adapter and a GraphQL adapter in a single process. It is the shape a service takes *before* its adapters are moved into separate binaries, which is what makes it useful as a worked example of the composition model.

> **Release state:** the service ships in 0.4.0, but most of the runtime behaviour described below — the common governance layers, `RuntimeState`, `401` on unauthenticated API calls, the pinned `3207`/`users-split` identity, and a working `KRAB_PROTOCOL_ENABLED_USERS_SPLIT` — landed after 0.4.0 and is **new in 0.5.0**. Individual sections say so where it matters.

## Responsibilities

- one `DomainService` contract shared by both protocol adapters
- a REST adapter and a GraphQL adapter over that single contract
- protocol exposure resolved under this service's own name
- health/readiness/metrics endpoints

## API and contract surface

Operational routes:

- `/health`
- `/ready`
- `/metrics` — authenticated unless `KRAB_METRICS_PUBLIC=true` (*new in 0.5.0*; in 0.4.0 both metrics routes are open)
- `/metrics/prometheus` — same

Versioned API surface (`/api/v1`):

- `GET /users/me` — REST adapter
- `POST /graphql` — GraphQL adapter

Both answer `401 Unauthorized` to an unauthenticated caller. *New in 0.5.0* — in 0.4.0 every `/api/v1/*` route answers `500` instead; see [Runtime behaviour](#runtime-behaviour) below.

Both adapters are enabled by default. `KRAB_PROTOCOL_ENABLED_USERS_SPLIT` overrides the enabled set, with the framework's usual precedence: a service-local list wins over `KRAB_PROTOCOL_ENABLED`, and the service's default protocol stays in the enabled set. The key is derived from the *resolved* service name, so the documented variable applies whether the binary is run directly or under the orchestrator (*new in 0.5.0*; in 0.4.0 a directly-run binary resolves no name and the framework looks for `KRAB_PROTOCOL_ENABLED_SERVICE`, so the documented key does nothing).

Contract assets and checks:

- adapter conformance tests in [`service_users_split/tests/contract_conformance.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users_split/tests/contract_conformance.rs), driving the real router with a minted bearer token rather than a hand-injected `AuthContext`

## Runtime behaviour

*This whole section is new in 0.5.0.*

- [`build_app`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users_split/src/runtime.rs) finishes with `apply_common_http_layers`, so the service carries the same governance stack as the other three reference services: auth, rate limiting, CSRF, protocol resolution, request id, tracing, metrics, timeout and concurrency.
- `AppState` carries a `RuntimeState` built with the fail-closed `RuntimeState::try_new`. An unreachable `KRAB_REDIS_URL` is a boot refusal, not a silent downgrade to per-process counters.
- The service boots through `KrabConfig` and `serve_with_graceful_shutdown`, with `3207` as the default port rather than a hardcoded bind.
- In 0.4.0 the router never applied `apply_common_http_layers` — the only thing in the workspace that inserts the `AuthContext` extension both adapters extract. The result was green `/health` and `/ready` alongside a `500` on every `/api/v1/*` route: a service the orchestrator reports healthy with its entire API dead.

## Build configuration

Compiled against `krab_core`'s `graphql`, `rest`, and `redis-store` features. `auth` is deliberately absent — that feature is password credential verification, and this service authenticates bearer tokens only. (`redis-store` is *new in 0.5.0*; without it a configured `KRAB_REDIS_URL` is refused rather than honoured, so the auth-failure and rate-limit counters could never be replica-wide.)

The domain layer is in-memory by design. What the service demonstrates is the adapter boundary, not persistence.

## Operational notes

- registered in [`krab.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/krab.toml) as `users_split`, pinned to port `3207` with `service_name = "users-split"` — the one workspace service whose reported identity differs from its manifest key (*port/name pinning is new in 0.5.0*)
- health checks alone are not evidence the API works here. The ops routes sit outside the common governance layers, so a split service that skips them looks healthy from every probe while answering `500` to real traffic.

## Extension checklist

When adding or moving an adapter:

1. keep transport-specific code in `src/adapters/`, and domain logic behind `DomainService`.
2. gate the mount on the resolved protocol set rather than mounting unconditionally.
3. drive conformance tests through the real router with a real token, never a hand-injected `AuthContext` extension.

## Related references

- [`docs/architecture/service_composition.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/architecture/service_composition.md)
- [Orchestrator and CLI](Orchestrator-and-CLI)
- [Architecture Map](Architecture-Map)
