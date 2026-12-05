# Internal `UserSyncRequest` schema leaks into the public API docs

- **Severity:** Low
- **Owner:** orchestration (generator filter and regenerated API docs);
  permission-service (rename)
- **Status:** Open. Both fixes agreed on 2026-11-18.
- **Source:** 2026-11-14 Redis split API-doc regeneration; 2026-11-18 issue
  triage

## Problem

permission-service `c7aecf9` ("use POST for user sync", #52) added a request body
record, `UserSyncRequest`, for `POST /internal/v1/users/sync`. The endpoint path
is internal, but the schema name does not use the `Internal` prefix that the
other internal DTOs use (`InternalPermissionsResponse`,
`InternalAuthorizationResponse`).

`scripts/repo/generate-unified-api-docs.sh:288-290` removes `/internal` paths
and `Internal*` component schemas. It keeps `UserSyncRequest` as an unreferenced
component, so the public unified contract exposes the shape of an internal
Session Gateway-to-permission-service contract. It appears in:

- `docs-aggregator/openapi.json` and `docs-aggregator/openapi.yaml`, served at
  `/api-docs`;
- `../budget-analyzer-web/docs/api/budget-analyzer-api.yaml`;
- `../budget-analyzer-api-tests/schemas/openapi.json` after its next refresh.

permission-service does not document the `Internal` prefix convention, and
`PermissionOpenApiIntegrationTest.java` asserts the current
`#/components/schemas/UserSyncRequest` reference.

## Root cause in the generator

The schema filter depends on naming discipline in three services. After
dropping `/internal` paths, the generator never removes the component schemas
those paths leave unreferenced. Any internal DTO without the prefix leaks the
same way.

The 2026-11-18 triage computed reachability on the current outputs, following
`$ref`s from `paths` through the schemas:

- `docs-aggregator/openapi.json` has exactly one unreachable schema:
  `UserSyncRequest`.
- `../budget-analyzer-web/docs/api/session-gateway-api.yaml` has none. Its
  filter (`filter_session_gateway_spec`, `:173-175`) removes paths only.

## Naming convention check

The rename is consistent with the codebase. `InternalPermissionController`
(`@RequestMapping("/internal/v1/users")`) is the only `/internal` controller in
permission-service, transaction-service and currency-service. It uses three
DTOs: `InternalPermissionsResponse`, `InternalAuthorizationResponse` and
`UserSyncRequest`. `UserSyncRequest` is the only one without the prefix.

A schema rename does not change the JSON body, so Session Gateway needs no
change.

## Proposed fix

Do both. The filter is the durable control; the rename restores the naming
convention.

1. In orchestration, after the existing path and `Internal*` filters, prune
   component schemas that are not reachable from the remaining `paths`
   through `$ref` closure. Apply it per service spec before the merge, and
   apply the same pruning in `filter_session_gateway_spec` so both modes
   behave the same.
2. In permission-service, rename `UserSyncRequest` to `InternalUserSyncRequest`,
   update `PermissionOpenApiIntegrationTest`, and document the `Internal` prefix
   rule for internal-endpoint DTOs.
3. Rerun `./scripts/repo/generate-unified-api-docs.sh` and refresh the
   api-tests `schemas/openapi.json` snapshot.

Keep the `Internal*` name filter alongside the pruning. It also removes
schemas that a public path wrongly references, which pruning alone would keep.

## Acceptance

- No `UserSyncRequest` or `InternalUserSyncRequest` schema appears in the
  regenerated `docs-aggregator/` outputs, the web `docs/api/` snapshot or the
  api-tests snapshot.
- Every component schema in the generated outputs is reachable from a public
  path.
- The generator prunes an unreferenced schema even when its name lacks the
  `Internal` prefix. Running it against permission-service before the rename
  is enough to show this.
- Session Gateway login-time user sync still succeeds against the renamed
  permission-service contract.
