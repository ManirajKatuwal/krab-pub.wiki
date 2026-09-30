# Development Workflows

## Common checks

Run full workspace check:

```bash
cargo check --workspace
```

Run targeted checks:

```bash
cargo check -p krab_client -p krab_macros -p krab_core
```

## CI workflow references

- Service smoke: [`.github/workflows/service-smoke.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/service-smoke.yaml)
- API contract: [`.github/workflows/api-contract.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/api-contract.yaml)
- DB lifecycle: [`.github/workflows/db-lifecycle.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/db-lifecycle.yaml)

## Security and policy

- Release policy: [`RELEASE_POLICY.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/RELEASE_POLICY.md)
- Dependency governance: [`deny.toml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/deny.toml)

## Scaffolding

Generate new resources using the CLI:

```bash
# Generate a service
cargo run -p krab_cli -- gen service <NAME> --type <rest|graphql|rpc|grpc>

# Generate a component (for frontend)
cargo run -p krab_cli -- gen component <NAME>

# Generate a route (for frontend)
cargo run -p krab_cli -- gen route <NAME>
```

*New in 0.6.0:* `gen service --exposure-mode multi`
output compiles its `capabilities`, `domain` and `adapters` modules (0.5.0
generated them but never declared them), `gen service --path-deps <krab
checkout>` builds the service against a local checkout, and the
`generated-project` CI workflow now builds, tests, lints and format-checks
`gen service` output in single and multi mode.

## Frontend dev loop

`krab dev --watch` rebuilds and restarts the frontend on file changes.
*New in 0.6.0:* the settle window is a real debounce —
it restarts on every change, so a formatter run or a branch switch no longer
triggers a rebuild mid-burst — and asset fingerprinting no longer leaves stale
`<stem>.<hash>.<ext>` copies in `dist/`. The orchestrator's watch mode
(`[watch]` in `krab.toml`) ignores
editor swap and backup files (`.swp`, `~`, `.#*`, vim's `4913`, JetBrains
`___jb_*`) and writes under `target/`, `.git/` and `node_modules/`.

## Generated artifacts

*New in 0.6.0:* tooling output defaults to `.krab/`
(`krab new` adds it to the generated `.gitignore`); set `KRAB_ARTIFACT_DIR` to
choose another root. In 0.5.0 it is `internal/audit/`, and 0.6.0 still uses an
existing `internal/audit/` directory with a deprecation warning until 0.7.0.
See [Orchestrator and CLI](Orchestrator-and-CLI#artifact-root).

## Framework-only commands

*New in 0.6.0:* `krab contract check|protocol-check`,
`krab db lifecycle|rollback|drift|rehearsal` and `krab release check|certify`
validate Krab's own reference services and refuse to run outside a Krab
framework checkout. In your own project, use `cargo test`,
`krab doctor --strict`, `krab topology doctor` and
`krab security dependency-gate`.
