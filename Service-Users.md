# Service: Users (`service_users`)

## Role

[`service_users/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users/src/main.rs) serves user-domain APIs and GraphQL contracts with tenant-aware data access.

## Responsibilities

- GraphQL user queries/mutations
- tenant-scoped data access rules
- DB driver support (`postgres` / `sqlite`)
- health/readiness/metrics endpoints

## API and contract surface

Operational routes:

- `/health`
- `/ready`
- `/metrics` — *new in 0.5.0*: authenticated unless `KRAB_METRICS_PUBLIC=true`
- `/metrics/prometheus` — same

Versioned API surface:

- GraphQL endpoint under `/api/v1`
- admin/tenant-sensitive paths enforced by auth + context checks

*New in 0.6.0:* `service_frontend` serves
authenticated `GET /api/users/{id}` and `POST /api/users` through its
users-contract adapter (in-process or remote REST, chosen by the topology). In a
distributed topology the frontend forwards the **caller's** `Authorization` to
this service, via the new `UsersServiceContract::get_user_on_behalf_of(id,
authorization)` (which defaults to `get_user`), rather than its own
`KRAB_FRONTEND_DOWNSTREAM_BEARER_TOKEN` — so `/api/users/me` resolves to the
caller, not the frontend's service account.

Contract assets and checks:

- baseline schema: [`service_users/contracts/graphql_schema_v1.graphql`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users/contracts/graphql_schema_v1.graphql)
- contract tests in [`service_users/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users/src/main.rs)

## Contract assets

- GraphQL baseline schema: [`service_users/contracts/graphql_schema_v1.graphql`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_users/contracts/graphql_schema_v1.graphql)

## Operational notes

- runtime smoke in CI validates `/health` and `/ready`
- readiness reflects dependency availability

## Database behavior

- Supports `postgres` and `sqlite` driver modes.
- Readiness reports dependency state based on pool availability.
- Migration/bootstrap behavior differs by driver and environment policy.

## Extension checklist

When changing GraphQL contracts:

1. update schema baseline intentionally.
2. ensure contract tests are adjusted and pass.
3. validate auth/tenant invariants remain enforced.

## Related references

- [`docs/database.md`](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/reference/database.md)
- [CI/CD and Governance](CI-CD-and-Governance)
