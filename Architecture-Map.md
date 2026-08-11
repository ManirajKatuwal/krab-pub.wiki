# Architecture Map

## Core layers

- Shared primitives and middleware: [`krab_core/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/lib.rs)
- HTTP stack and middleware: [`krab_core/src/http.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/http.rs)
- DB governance and migrations: [`krab_core/src/db/`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/db/)

## Runtime modules

- SSR runtime: rendering primitives in [`krab_core/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/lib.rs) (`Render`, `render_stream`), served by [`service_frontend/src/rendering.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/rendering.rs) — the `krab_server` crate was removed (ADR 0005)
- WASM client runtime: [`krab_client/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/lib.rs)
- Macro generation: [`krab_macros/src/lib.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/lib.rs)
- Service orchestration: [`krab_orchestrator/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/tooling/krab_orchestrator/src/main.rs)

## Services

- Authentication: [`service_auth/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_auth/src/main.rs)
- Users API: [`service_users/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users/src/main.rs)
- Frontend: [`service_frontend/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/main.rs)
