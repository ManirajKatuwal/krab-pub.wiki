# Architecture Map

## Core layers

- Shared primitives and middleware: [`krab_core/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/lib.rs)
- HTTP stack and middleware: [`krab_core/src/http.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/http.rs)
- DB governance and migrations: [`krab_core/src/db/`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/db/)

## Runtime modules

- SSR runtime: rendering primitives in [`krab_core/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/lib.rs) (`Render`, and `render_stream` — *new in 0.5.0*, native targets only, since on `wasm32` its `std::time::Instant` clock compiled and then panicked at runtime), served by [`service_frontend/src/rendering.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/rendering.rs) — the `krab_server` crate was removed (ADR 0005)
  - *New in 0.6.0:* `render_stream::render_to_stream` streams out of order — the shell flushes with `<Suspense>` fallbacks and each boundary's content follows in the same response ([ADR 0017](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0017-progressive-streaming-ssr.md)); `krab_core::suspense` holds the boundary itself ([ADR 0016](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0016-suspense-boundaries.md)), and `krab_core::signal` gains the context API ([ADR 0014](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0014-context-api-and-owners.md))
- WASM client runtime: [`krab_client/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/lib.rs) — *new in 0.6.0*, split into internal modules: [`hydration.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/hydration.rs) (entry points), [`reconcile.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/reconcile.rs), [`resources.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/resources.rs), [`isolation.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/isolation.rs) (per-island panic isolation), plus [`router.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/router.rs). No public API change from the split
- Macro generation: [`krab_macros/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/lib.rs) — *new in 0.6.0*, split into [`view.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/view.rs), [`island.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/island.rs) and [`server.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/server.rs)
- Service orchestration: [`krab_orchestrator/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/tooling/krab_orchestrator/src/main.rs) — *new in 0.5.0*, it also owns each service's port and name identity, declared in [`krab.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/krab.toml) and injected at spawn ([ADR 0012](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0012-orchestrator-owns-service-identity.md))

## Services

- Authentication: [`service_auth/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_auth/src/main.rs)
- Users API: [`service_users/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users/src/main.rs)
- Frontend: [`service_frontend/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/main.rs)
- Frontend islands: [`service_frontend_islands/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend_islands/src/lib.rs) — *new in 0.6.0*. A library, not a service: `service_frontend` links it without `web` for SSR markup, and `wasm-pack` builds it with `web` as the browser bundle. It holds the `Counter`/`Toggle`/`Likes` islands that shipped inside `krab_client` until 0.5.0
- Split-topology reference: [`service_users_split/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users_split/src/main.rs) — see [Service Users Split](Service-Users-Split)
