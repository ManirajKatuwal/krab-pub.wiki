# Operational Runbook

## Service health endpoints

- Auth: `/health`, `/ready`
- Users: `/health`, `/ready`
- Frontend: `/health`, `/ready`
- Users split: `/health`, `/ready`

*New in 0.5.0:* `/metrics` and `/metrics/prometheus` are no longer on the
default open-path list. Scrapers must authenticate, or the service must set
`KRAB_METRICS_PUBLIC=true`. A scrape that starts returning 401 after an upgrade
from 0.4.0 is this change, not an outage.

Green health is not evidence the API is green. Those routes sit outside the
common governance layers, so a service that fails to apply them answers
`/health` 200 while its API answers 500.

## Metrics and alerts

*New in 0.6.0:*

- **Latency histogram renamed.** The Prometheus latency histogram is
  `krab_http_request_duration_seconds`, with `_sum` and `_count` — the name
  [`monitoring/alert_rules.yml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/monitoring/alert_rules.yml), the Grafana
  dashboard and the on-call playbook have always queried. 0.5.0 emits it as
  `krab_request_duration_seconds` with buckets only, so `HighP99Latency`,
  `LatencyBurnRateFast` and `LatencyBurnRateSlow` evaluate to nothing on a 0.5.0
  deployment. The old name is still emitted (buckets only) through 0.6.x and is
  removed in 0.7.0 — move dashboards and recording rules before then.
- The `+Inf` latency bucket counts completed requests, including those over 2 s;
  in 0.5.0 it was copied from `krab_requests_total`, which includes in-flight
  requests.
- **`ServiceNotReady` can fire.** It queried `krab_dependency_up`, which no
  service emits; it now alerts on `krab_readiness_status == 0`. A test fails if
  the alert rules or the dashboard query a metric the exposition does not
  contain.
- **Auth failures by reason.** `krab_auth_failures_by_reason_total{reason}`
  counts every rejection by cause (`expired`, `invalid_signature`,
  `unknown_key`, `key_retired`, `revoked`, `provider_unavailable`, …). In 0.5.0
  the reasons are only in logs.

## Auth incidents

*New in 0.6.0:*

- **Store outage during auth failures is 503, not 429.** The per-IP
  auth-failure limiter answers 503 when its store (Redis) is unreachable; 0.5.0
  answers 429, which reads as rate limiting during an outage. Alerts keyed on
  429s during Redis incidents should look at 503s.
- Only 401-class failures spend a client's auth-failure budget; provider
  outages (503) and misconfiguration (500) no longer do.
- **JWKS not loaded.** A service verifying against a remote key set
  (`KRAB_OIDC_JWKS_URL`) answers 503 until the first successful fetch. Check
  reachability of the identity provider and that the URL is `https://` outside
  dev.
- **Startup warning `auth_legacy_default_open_paths_in_use`.** Lists
  application routes that are unauthenticated only because the framework's
  default open-path list names them. Not an incident — declare your public
  routes (`KRAB_AUTH_PUBLIC_PATHS` or `RuntimeState::with_public_paths`) and set
  `KRAB_AUTH_LEGACY_OPEN_PATHS=false`; those entries leave the default in
  0.7.0. See [Service Auth](Service-Auth#open-paths).

## Incident first steps

1. Check service smoke workflow: [`.github/workflows/service-smoke.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/service-smoke.yaml)
2. Check release criteria: [`RELEASE_POLICY.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/RELEASE_POLICY.md)
3. Check on-call playbook: [`docs/operations/oncall_playbook.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/operations/oncall_playbook.md)
4. On a readiness-probe timeout, check for an ambient `KRAB_PORT` before
   assuming the service is down — see the
   [Troubleshooting Playbook](Troubleshooting-Playbook)

## DB governance

*New in 0.6.0:* `krab db lifecycle`, `db rollback` and
`db drift` fail when no Postgres is reachable. In 0.5.0 they printed "executed
NOTHING" and reported success on a machine without a database. The migration
ledger table is `krab_migrations`.

- Lifecycle checks and rollback process are defined in:
  - [`docs/operations/db_rollback_runbook.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/operations/db_rollback_runbook.md)
  - [`krab_core/src/db/`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/db/)
