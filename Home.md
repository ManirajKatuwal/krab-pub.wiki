# Krab Developer Wiki

Welcome to the developer wiki for **Krab**, a full-stack Rust web framework: server-side rendering with island hydration (WASM), built-in multi-service composition, and production-oriented operational governance.

> This wiki is the internals-and-operations companion to the main documentation. Task-oriented guides and reference material live in [docs/](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/README.md) — that is the authoritative source for public behaviour.

> **Release status.** The current published release is **0.6.0** (2026-10-03). Behaviour it introduced is marked *new in 0.6.0*. 0.6.0 removes every API that carried a removal version and changes behaviour a deployment can notice — read the [0.5.0 → 0.6.0 migration guide](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/guides/migration_guide.md#050--060) before upgrading.

## Recommended reading order

1. [Getting Started](Getting-Started)
2. [Architecture Map](Architecture-Map)
3. [Development Workflows](Development-Workflows)
4. [Operational Runbook](Operational-Runbook)

## Reading paths

### Path A — New framework contributor (2–3 hours)

1. This page
2. [Getting Started](Getting-Started)
3. [Architecture Map](Architecture-Map)
4. [Core Runtime](Core-Runtime)
5. [Development Workflows](Development-Workflows)

### Path B — Runtime internals deep dive (half day)

1. [Core Runtime](Core-Runtime)
2. [Client Hydration](Client-Hydration)
3. [Macro System](Macro-System)
4. [Service Frontend](Service-Frontend)

### Path C — Platform / release owner

1. [Orchestrator and CLI](Orchestrator-and-CLI)
2. [CI CD and Governance](CI-CD-and-Governance)
3. [Operational Runbook](Operational-Runbook)
4. [Troubleshooting Playbook](Troubleshooting-Playbook)

## Documentation coverage matrix

| Area | Deep doc |
|---|---|
| Core config/middleware/db/resilience | [Core Runtime](Core-Runtime) |
| WASM hydration/reconciliation | [Client Hydration](Client-Hydration) |
| `view!` syntax, islands, server functions | [Macro System](Macro-System) |
| Orchestrator policies and CLI gates | [Orchestrator and CLI](Orchestrator-and-CLI) |
| CI/CD and release governance | [CI CD and Governance](CI-CD-and-Governance) |
| Auth service runtime/contracts | [Service Auth](Service-Auth) |
| Users service runtime/contracts | [Service Users](Service-Users) |
| Frontend service SSR/streaming/cache/islands | [Service Frontend](Service-Frontend) |
| Split-topology reference service | [Service Users Split](Service-Users-Split) |
| Incidents/debug/triage | [Troubleshooting Playbook](Troubleshooting-Playbook) |

## Benchmarks

- [Benchmark Methodology](Benchmark-Methodology) — scope, profiles, fairness rules, and how to run
- [Benchmark Results](Benchmark-Results) — latest published results

## Key modules

- Core framework: [krab_core](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/lib.rs)
- Client runtime: [krab_client](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/lib.rs)
- Macros: [krab_macros](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/lib.rs)
- Orchestrator: [krab_orchestrator](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/tooling/krab_orchestrator/src/main.rs)
- Reference islands (the frontend's browser bundle, *new in 0.6.0*): [service_frontend_islands](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend_islands/src/lib.rs)

## Canonical references

- API reference: [docs/reference/api.md](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/api.md)
- Security model: [docs/reference/security.md](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/security.md)
- Database guide: [docs/reference/database.md](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/database.md)
- Deployment guide: [docs/reference/deployment.md](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/deployment.md)
