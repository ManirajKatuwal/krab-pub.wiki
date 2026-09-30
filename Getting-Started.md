# Getting Started

## Audience

Developers who want to install Krab locally, run services, and start building features.

## Prerequisites

- Rust toolchain (stable)
- Cargo
- Git
- PostgreSQL (or SQLite for lightweight local runs)

## Install / Clone

```bash
git clone https://github.com/ManirajKatuwal/krab-pub.git
cd krab-pub
```

Copy environment template:

```bash
cp .env.example .env
```

Edit `.env` for your local setup (DB/auth values).

*New in 0.6.0:* `krab doctor` and `krab env-check` load
`./.env` before evaluating the environment policy (values already in the process
environment win; the file and variable count are reported on stderr). In 0.5.0
they read the process environment only, so export the variables — for a fresh
`krab new` project, at least `KRAB_AUTH_MODE=static` — before running
`krab doctor --strict`.

## Build workspace

```bash
cargo check --workspace
```

## Choose database mode

### PostgreSQL mode (default)

Set `KRAB_DB_DRIVER=postgres` and a valid `DATABASE_URL` in `.env`.

### SQLite mode (quick local)

Set:

```bash
KRAB_DB_DRIVER=sqlite
DATABASE_URL=sqlite://krab_users.sqlite?mode=rwc
```

## Run key services

- Auth service: `cargo run --bin service_auth`
- Users service: `cargo run --bin service_users`
- Frontend service: `cargo run --bin service_frontend`
- Split-topology reference: `cargo run --bin service_users_split`

Run this way, each binary takes its own default port only while `KRAB_PORT` is
unset — one exported `KRAB_PORT` moves all of them onto the same port. Under the
orchestrator the port and name are pinned per service instead (*new in 0.5.0*, see below).

## Build the frontend's browser bundle

Islands only come alive once a WASM bundle built from **the crate that defines
them** is served under `/pkg/`.

*New in 0.6.0:* the reference frontend's islands live in
[`services/service_frontend_islands`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend_islands/Cargo.toml),
which is also its browser bundle (`/pkg/service_frontend_islands.js`):

```bash
wasm-pack build services/service_frontend_islands --release --target web --out-dir ../../dist/pkg -- --features web
# or, reading the same settings from krab.toml:
cargo run -p krab_cli -- build --target client --release
```

Serve the whole `pkg/` directory, including `pkg/snippets/` — `krab_client`'s
per-island panic isolation ships there as a JS snippet, and a bundle served
without it fails to load. In 0.5.0 the bundle is `krab_client` itself, carrying
the `demo-islands` feature; `krab_client` 0.6.0 contains no islands, so loading
`/pkg/krab_client.js` on its own hydrates nothing.

## Create a new service

Use the CLI to scaffold a new service:

```bash
# REST service
cargo run -p krab_cli -- gen service my_service --type rest

# GraphQL service
cargo run -p krab_cli -- gen service my_graphql_service --type graphql
```

`--type` is required. See [Orchestrator and CLI](Orchestrator-and-CLI#service-generation)
for the other types and flags.

## Run orchestrator

Use [`krab.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/krab.toml) and run:

```bash
cargo run --bin krab_orchestrator
```

*New in 0.5.0:* each `[services.X]` entry declares a `port` and a
`service_name`, which the orchestrator injects into that child as `KRAB_PORT`
and `KRAB_SERVICE_NAME`, over whatever it inherited. Two services declaring the
same port, or resolving to the same name, are reported by name before anything
is spawned. In the published 0.4.0 orchestrator neither field exists and both
variables are whatever the ambient environment holds.

## Verify local runtime

Check service health endpoints:

```bash
curl -sf http://127.0.0.1:3001/health   # service_auth
curl -sf http://127.0.0.1:3002/health   # service_users
curl -sf http://127.0.0.1:3000/health   # service_frontend
curl -sf http://127.0.0.1:3207/health   # service_users_split
```

A green `/health` is not evidence the API is up: the ops routes sit outside the
common governance layers, so a service that fails to apply them answers
`/health` 200 and its API 500.

Open frontend:

- `http://127.0.0.1:3000`
- `http://127.0.0.1:3000/streaming` — progressive streaming SSR demo
  (*new in 0.6.0*)

## Next steps

1. Read the [Architecture Map](Architecture-Map)
2. Follow the [Development Workflows](Development-Workflows)
3. Review service-specific pages:
   - [Service Auth](Service-Auth)
   - [Service Users](Service-Users)
   - [Service Frontend](Service-Frontend)
   - [Service Users Split](Service-Users-Split)