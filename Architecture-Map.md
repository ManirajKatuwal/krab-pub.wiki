# Architecture Map

## Core layers

- Shared primitives and middleware: [`krab_core/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/lib.rs)
- HTTP stack and middleware: [`krab_core/src/http.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/http.rs)
- DB governance and migrations: [`krab_core/src/db/`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/db/)

## Runtime modules

- SSR runtime: rendering primitives in [`krab_core/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/lib.rs) (`Render`, and `render_stream` — *new in 0.5.0*, native targets only, since on `wasm32` its `std::time::Instant` clock compiled and then panicked at runtime), served by [`service_frontend/src/rendering.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/rendering.rs) — the `krab_server` crate was removed (ADR 0005)
- WASM client runtime: [`krab_client/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/lib.rs)
- Macro generation: [`krab_macros/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/lib.rs)
- Service orchestration: [`krab_orchestrator/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/tooling/krab_orchestrator/src/main.rs) — *new in 0.5.0*, it also owns each service's port and name identity, declared in [`krab.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/krab.toml) and injected at spawn ([ADR 0012](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0012-orchestrator-owns-service-identity.md))

## Services

- Authentication: [`service_auth/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_auth/src/main.rs)
- Users API: [`service_users/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users/src/main.rs)
- Frontend: [`service_frontend/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/main.rs)
- Split-topology reference: [`service_users_split/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users_split/src/main.rs) — see [Service Users Split](Service-Users-Split)
