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

## Incident first steps

1. Check service smoke workflow: [`.github/workflows/service-smoke.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/service-smoke.yaml)
2. Check release criteria: [`RELEASE_POLICY.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/RELEASE_POLICY.md)
3. Check on-call playbook: [`docs/operations/oncall_playbook.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/operations/oncall_playbook.md)
4. On a readiness-probe timeout, check for an ambient `KRAB_PORT` before
   assuming the service is down — see the
   [Troubleshooting Playbook](Troubleshooting-Playbook)

## DB governance

- Lifecycle checks and rollback process are defined in:
  - [`docs/operations/db_rollback_runbook.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/operations/db_rollback_runbook.md)
  - [`krab_core/src/db/`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/db/)
