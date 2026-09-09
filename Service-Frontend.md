# Service: Frontend (`service_frontend`)

## Role

[`service_frontend/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/main.rs) serves SSR pages, island hydration bootstrapping, API endpoints, and cache middleware.

## Responsibilities

- server-side page rendering
- static/data endpoint handling
- island hydration bootstrapping scripts
- cache management with explicit authority model

## Route and runtime surface

Operational routes:

- `/health`
- `/ready`
- `/metrics` — *new in 0.5.0*: authenticated unless `KRAB_METRICS_PUBLIC=true`
- `/metrics/prometheus` — same

Application routes include:

- SSR pages (home/about/greet/blog/...)
- data and API helper endpoints
- hydration bootstrapping script integration

## Cache model

- `CacheAuthority::Isr` for selected page routes
- `CacheAuthority::Distributed` for selected API/static payload routes
- separation implemented in [`cache_authority()`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/main.rs)

Behavioral contract:

- ISR routes should not be served from distributed cache path.
- distributed cache routes should avoid ISR revalidation semantics.
- cache/debug headers should communicate path decisions (`x-cache`, `x-isr-state`).
- *new in 0.5.0*: ISR keys and revalidation carry the locale dimension,
  so one locale cannot poison another or be overwritten by an English
  revalidation. `@` and `%` are escaped in both the path and the locale, so a
  request path containing `@` cannot be read as a locale suffix. Entries cached
  under the old key format miss once after the upgrade.

## Operational notes

- exposes `/health`, `/ready`, and metrics endpoints
- CI smoke validates runtime availability
- *new in 0.5.0*: request-path `spawn_blocking` failures map to 500
  responses instead of panicking a worker thread

## Extension checklist

When adding/changing routes:

1. classify route cache authority explicitly.
2. add/adjust middleware tests for expected headers and freshness behavior.
3. confirm hydration scripts remain aligned with island registration contracts.

## Related references

- [Client Hydration](Client-Hydration)
- [CI/CD and Governance](CI-CD-and-Governance)
