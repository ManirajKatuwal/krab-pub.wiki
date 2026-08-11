# Operational Runbook

## Service health endpoints

- Auth: `/health`, `/ready`
- Users: `/health`, `/ready`
- Frontend: `/health`, `/ready`

## Incident first steps

1. Check service smoke workflow: [`.github/workflows/service-smoke.yaml`](https://github.com/ManirajKatuwal/krab-pub/blob/main/.github/workflows/service-smoke.yaml)
2. Check release criteria: [`RELEASE_POLICY.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/RELEASE_POLICY.md)
3. Check on-call playbook: [`docs/operations/oncall_playbook.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/operations/oncall_playbook.md)

## DB governance

- Lifecycle checks and rollback process are defined in:
  - [`docs/operations/db_rollback_runbook.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/operations/db_rollback_runbook.md)
  - [`krab_core/src/db/`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_core/src/db/)
