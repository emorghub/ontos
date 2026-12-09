# Deploying Ontos to Databricks (bundle + Lakebase)

This guide deploys Ontos as a Databricks App using `src/databricks.yaml`, with
Lakebase Autoscaling (Postgres) for app metadata and a LiteLLM / OpenAI-compatible
gateway for LLM features.

## What gets deployed

| Piece | Resource |
|---|---|
| App | `ontos-<target>` (`dev` or `prod`) |
| Metadata DB | Lakebase project `ontos-db`, branch `production`, database `app-ontos` |
| SQL access | SQL warehouse (looked up by name, default "Serverless Starter Warehouse") |
| App files | UC volume `ontos.ontos.ontos` |
| LLM key | Secret `ontos/llm-api-key` |
| Test personas (demo) | Secret `ontos/test-user-token` |

Adjust names through the `variables:` block in `src/databricks.yaml` or with
`--var name=value`.

## Prerequisites

- Databricks CLI (recent, with `postgres` and `apps` commands) authenticated to the workspace:
  `databricks auth login --host <workspace-url>`
- Node 20+ and npm (the frontend is built locally)
- Workspace permission to create apps, Lakebase projects, and secret scopes

## 1. One-time setup

### Unity Catalog objects
Create the catalog, schema, and volume (names must match the variables):

```sql
CREATE CATALOG IF NOT EXISTS ontos;
CREATE SCHEMA  IF NOT EXISTS ontos.ontos;
CREATE VOLUME  IF NOT EXISTS ontos.ontos.ontos;
```

### Lakebase (Autoscaling)
```bash
databricks postgres create-project ontos-db
# Scale to zero: suspend compute after 1 hour idle (min 0.5 CU)
databricks postgres update-endpoint projects/ontos-db/branches/production/endpoints/primary \
  "spec.suspension,spec.suspend_timeout_duration" \
  --json '{"spec":{"suspend_timeout_duration":"3600s"}}'
# The database needs an owner role (spec.role is required); list roles first
databricks postgres list-roles projects/ontos-db/branches/production
databricks postgres create-database projects/ontos-db/branches/production \
  --database-id app-ontos --json '{"spec":{"role":"<role-from-list-roles>"}}'
```
Flags vary slightly across CLI versions; use `databricks postgres <command> --help`.

### Secrets
```bash
databricks secrets create-scope ontos
databricks secrets put-secret ontos llm-api-key          # LiteLLM API key
databricks secrets put-secret ontos test-user-token      # demo only: openssl rand -hex 32
```

## 2. Build the frontend

`src/backend/static` is gitignored but must be synced (the bundle's `sync.include`
handles that, and the `.prebuilt` marker stops Databricks rebuilding it):

```bash
cd src
npm install
npm run build                 # outputs to src/backend/static
touch backend/static/.prebuilt
```

## 3. Deploy

```bash
cd src
databricks bundle validate -t dev
databricks bundle deploy   -t dev
databricks bundle run ontos -t dev      # starts the app deployment
```

Check status and logs:

```bash
databricks apps get ontos-dev
databricks apps logs ontos-dev
```

## 4. Grant the app's service principal access

The app's service principal is created automatically. Find it with
`databricks apps get ontos-dev` (`service_principal_client_id`) and grant it what
Ontos needs on the catalog, e.g.:

```bash
databricks grants update catalog ontos --json '{"changes":[{"principal":"<sp-client-id>","add":["USE_CATALOG","USE_SCHEMA","CREATE_SCHEMA"]}]}'
```

The bundle already grants the SP the warehouse (`CAN_USE`), the volume
(`WRITE_VOLUME`), Lakebase (`CAN_CONNECT_AND_CREATE`), and the two secrets (`READ`).

## 5. First login and roles

- App access: the bundle gives `admins` CAN_MANAGE and `users` CAN_USE. Add anyone
  else (or their groups) to the app's permissions.
- Ontos roles: `APP_ADMIN_DEFAULT_GROUPS` (`["admins"]`) seeds the Admin role on
  first startup only. Manage other roles under Settings > Roles.
- User-token scopes are set by `user_api_scopes`. After changing them, users must
  re-authorize (private window, or clear `databricksapps.com` cookies).

## Test personas (demo only)

`TEST_USER_TOKEN` enables per-request user impersonation through the
`X-Test-Token`, `X-Test-User-Email`, and `X-Test-User-Groups` headers. The frontend
reads the token from `localStorage["ucapp.testToken"]`. Remove the
`TEST_USER_TOKEN` env entry and the `test-user-token` resource for real production.

## Troubleshooting

- **Deployment fails with "Package installation failed with Databricks-managed Python
  constraints enabled":** a pinned package conflicts with the Databricks Apps image
  (for example `certifi` < 2026.10.19 or `pandas` >= 3). Use the committed
  `src/requirements.txt` (already aligned) and avoid regenerating it without
  `src/backend/requirements.in` constraints.
- **App status UNAVAILABLE / compute STOPPED:** `databricks apps start ontos-dev`,
  then `bundle run` if no deployment is active.
- **Slow first request after idle:** Lakebase scaled to zero; it wakes on connect.
- **Schema Importer scope errors:** only catalogs, schemas, tables, and connections
  have documented UC scopes; volumes, functions, and registered models may fail.
- **LLM 401 / not enabled:** confirm `LLM_ENABLED`, `LLM_BASE_URL`, `LLM_ENDPOINT`
  and the `llm-api-key` secret value.
- **Prod:** `databricks bundle deploy -t prod` sets `ENV=PROD`; review the personas
  and permissions first.
