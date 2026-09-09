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

## Create a new service

Use the CLI to scaffold a new service:

```bash
# REST service (default)
cargo run -p krab_cli -- gen service my_service --type rest

# GraphQL service
cargo run -p krab_cli -- gen service my_graphql_service --type graphql
```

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

## Next steps

1. Read the [Architecture Map](Architecture-Map)
2. Follow the [Development Workflows](Development-Workflows)
3. Review service-specific pages:
   - [Service Auth](Service-Auth)
   - [Service Users](Service-Users)
   - [Service Frontend](Service-Frontend)
   - [Service Users Split](Service-Users-Split)