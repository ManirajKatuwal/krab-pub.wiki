# Service: Auth (`service_auth`)

## Role

[`service_auth/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_auth/src/main.rs) provides authentication and token lifecycle endpoints.

## API surface

Root/ops routes:

- `/health`
- `/ready`
- `/metrics`
- `/metrics/prometheus`

`/health` and `/ready` are open. *New in 0.5.0:* the two metrics routes
are **not** — they were removed from the default unauthenticated open-path list,
because they publish the route inventory, request volumes, error counts and
latency histograms. Set `KRAB_METRICS_PUBLIC=true` to reopen them; it applies on
top of `KRAB_AUTH_OPEN_PATHS`, which *replaces* the baseline list rather than
extending it, so reopening metrics does not mean restating every other default.
In the published 0.4.0 crates all four routes are open.

Versioned auth routes (`/api/v1`):

- `POST /auth/login`
- `POST /auth/refresh`
- `POST /auth/revoke`
- `GET /auth/jwks`
- `GET /auth/status`
- protected contract probe route(s)

## Responsibilities

- credential verification/login flows
- token issuance/refresh/revoke lifecycle
- health/readiness/metrics endpoints

## Runtime security behavior

- refresh token replay detection and revoke semantics
- token-use validation for refresh/revoke flows
- key-ring based JWT verification behavior
- secret sourcing enforcement in non-dev environments
- *new in 0.5.0* — per-client-IP auth-failure rate limiting: once
  failures exceed `KRAB_AUTH_FAILURE_THRESHOLD` (default `100`) inside
  `KRAB_AUTH_FAILURE_WINDOW_SECS` (default `60`), further unauthorized attempts
  are answered `429 Too Many Requests`. The counter goes through
  `DistributedStore`, so it is shared across replicas when `KRAB_REDIS_URL` is
  set and per-process otherwise. The window is fixed (tumbling), not sliding —
  worst case a client spends `2 x` the threshold across two adjacent windows, so
  size the threshold accordingly.
- *new in 0.5.0* — revocation and refresh-marker persistence fail closed
  with `503 Service Unavailable` on store errors, rather than swallowing the
  failure

## Configuration surface (high level)

- auth mode and bearer token settings
- JWT key material / key-ring controls
- login bootstrap credential sources (`*_FILE`/vault variants)
- auth-failure limiter window/threshold, with a shared store via `KRAB_REDIS_URL` (*new in 0.5.0*)
- `KRAB_METRICS_PUBLIC`, for anonymous metrics scraping (*new in 0.5.0*)

Use [`docs/security.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/security.md) and [`.env.example`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.env.example) as canonical value references.

## Operational notes

- configure auth mode via environment
- ensure secrets are provided via secure sourcing in non-dev

## Related references

- [`docs/security.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/security.md)
- [`RELEASE_POLICY.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/RELEASE_POLICY.md)
