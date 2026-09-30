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

### Open paths

*New in 0.6.0:* the service declares its public token
endpoints in code with `RuntimeState::with_public_paths` (`login`, `refresh`,
`revoke`, `jwks`, `capabilities`, `status` under `/api/v1/auth/`), instead of
relying on the framework's default open-path list naming them. That list's
application entries — the `/api/v1/auth/*` token endpoints among them — are
deprecated and leave the default in 0.7.0; the startup warning
`auth_legacy_default_open_paths_in_use` lists them until then, and
`KRAB_AUTH_LEGACY_OPEN_PATHS=false` adopts the 0.7.0 default now.

An explicit `KRAB_AUTH_OPEN_PATHS` is the **complete** unauthenticated list:
paths declared in code do not reopen routes it omits, and the warning
`auth_code_public_paths_ignored` names them. `KRAB_AUTH_PUBLIC_PATHS` stays
additive.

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

*New in 0.6.0:*

- The signing config and key ring are loaded **once at startup**. In 0.5.0
  every login, refresh, revoke, `/jwks` and `/status` request re-read them, key
  files included — so a key file changed on disk now takes effect on restart.
- Auth-failure limiter: only 401-class failures count (provider outages and
  misconfiguration no longer spend a client's budget); a store outage answers
  **503**, not 429; the counter's increment and expiry are one atomic operation,
  so a failure between them can no longer leave a client limited forever. A
  token without a `kid` from an address already over its budget is answered 429
  before verification; tokens naming a `kid` are always verified.
- A JWT without a `kid` is tried against every configured key, default first,
  up to 8 — during a rotation a valid kid-less token signed with the other key
  was rejected.
- Every rejection is counted by cause in
  `krab_auth_failures_by_reason_total{reason}` (`expired`, `invalid_signature`,
  `unknown_key`, `key_retired`, `revoked`, `provider_unavailable`, …).

### Verifying against an identity provider

*New in 0.6.0.* These apply to any Krab service that
verifies JWTs, not only this one:

- **Remote JWKS.** `KRAB_OIDC_JWKS_URL` (or a provider's `jwks_url`) verifies
  tokens against the identity provider's published keys — cached, refreshed in
  the background every `KRAB_OIDC_JWKS_REFRESH_SECS` (default 300), and
  refetched once on an unknown `kid`, at most every
  `KRAB_OIDC_JWKS_MIN_REFETCH_SECS` (default 30). `https://` is required outside
  dev, redirects are not followed, and a set that never loaded answers 503.
  Set `KRAB_JWT_ALLOWED_ALGS` to the provider's algorithm: outside dev, startup
  rejects a JWKS URL combined with an HMAC-only allowlist (the `HS256` default
  included).
- **Scheduled key retirement.** `KRAB_JWT_KEY_NOT_AFTER_JSON` (or a provider's
  `key_not_after`) maps a `kid` to the time it stops verifying. In 0.5.0 a
  rotated-out key kept verifying until it was removed from the key map and the
  service redeployed.

## Configuration surface (high level)

- auth mode and bearer token settings — *new in 0.6.0*: `KRAB_BEARER_TOKEN` honours its `_FILE` / `_VAULT_REF` forms
- JWT key material / key-ring controls
- remote JWKS and key retirement: `KRAB_OIDC_JWKS_URL`, `KRAB_OIDC_JWKS_REFRESH_SECS`, `KRAB_OIDC_JWKS_MIN_REFETCH_SECS`, `KRAB_OIDC_JWKS_TIMEOUT_MS`, `KRAB_JWT_KEY_NOT_AFTER_JSON` (*new in 0.6.0*)
- login bootstrap credential sources (`*_FILE`/vault variants)
- auth-failure limiter window/threshold, with a shared store via `KRAB_REDIS_URL` (*new in 0.5.0*)
- `KRAB_METRICS_PUBLIC`, for anonymous metrics scraping (*new in 0.5.0*)
- `KRAB_AUTH_PUBLIC_PATHS`, `KRAB_AUTH_OPEN_PATHS`, and `KRAB_AUTH_LEGACY_OPEN_PATHS` (*new in 0.6.0*)

Use [`docs/security.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/security.md), [`docs/reference/environment.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/environment.md) and [`.env.example`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.env.example) as canonical value references.

## Operational notes

- configure auth mode via environment
- ensure secrets are provided via secure sourcing in non-dev
- rotating a key file on disk takes effect on restart (*new in 0.6.0*); use `KRAB_JWT_KEY_NOT_AFTER_JSON` to retire the old `kid` on a schedule

## Related references

- [`docs/security.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/security.md)
- [`RELEASE_POLICY.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/RELEASE_POLICY.md)
- [Core Runtime — authentication and open paths](Core-Runtime#3-authentication-and-open-paths)
