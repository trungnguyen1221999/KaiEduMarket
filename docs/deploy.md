# Deploy — KaiEduMarket

Sources: NFR table in [prd.md](prd.md) (NFR-14 uptime, NFR-19 RPO/RTO, NFR-16 tests, NFR-22 secrets), Tech Stack and Security in [architecture.md](architecture.md) sections 2 and 4. Hosting is Azure for everything ([log](decision-logs/2026-11-26-host-everything-on-azure.md), `Proposed` until the product owner confirms Container Apps). Resource names below are proposed; adjust them in one place when provisioning. Shell variables used in commands: `ENV` (`staging` or `prod`), `RG=rg-kaiedumarket-$ENV`, `ACR=acrkaiedumarket.azurecr.io`, `SHA=$(git rev-parse --short HEAD)`.

## 1. Environments

| | Local/dev | Staging | Production |
|---|---|---|---|
| Purpose | Daily development and tests | Rehearse every release and migration with the full flow | Real users (Stripe stays in test mode, PRD scope) |
| Config source | `appsettings.Development.json`, `dotnet user-secrets`, `.env.local` | GitHub environment `staging`, Key Vault `kv-kaiedumarket-staging` | GitHub environment `production` (required reviewer), Key Vault `kv-kaiedumarket-prod` |
| Database | PostgreSQL 18 in `docker compose` | `psql-kaiedumarket-staging` (smallest SKU), synthetic data only, never a copy of production | `psql-kaiedumarket-prod` |
| Files | Azurite (Azure Storage emulator) in `docker compose` | Storage account `stkaiedumarketstaging` | Storage account `stkaiedumarketprod` |
| Domains | `localhost` | `www.staging.kaiedumarket.com` (WWW), `admin.staging.kaiedumarket.com` (ADMIN), `api.staging.kaiedumarket.com` (API) | `www.kaiedumarket.com`, `admin.kaiedumarket.com`, `api.kaiedumarket.com` |
| Stripe | Test keys + `stripe listen` | Test keys, its own webhook endpoint | Test keys, its own webhook endpoint |
| Google sign-in | OAuth client with `localhost` redirect URIs | Same client, staging redirect URIs added | Same client, production redirect URIs added |
| Email | Resend with a test key | Resend, only team addresses (PROPOSED) | Resend, real recipients |

## 2. Infrastructure

| Component | Host (per environment) | Notes |
|---|---|---|
| API, Outbox, expiry job, ffmpeg worker | Azure Container Apps `ca-api-$ENV`, min 1 and max 1 replica | One replica because cache and rate limits are in memory (architecture section 2); probes on `/health/live` and `/health/ready` |
| Database migrations | Container Apps job `caj-migrate-$ENV` | Same API image, runs migrations only |
| StudentWeb | Azure Container Apps `ca-web-$ENV` (Next.js standalone image) | |
| AdminApp | Azure Static Web Apps `swa-admin-$ENV` | Security headers in `staticwebapp.config.json` (NFR-09) |
| PostgreSQL | Azure Database for PostgreSQL Flexible Server | Automated backups with point-in-time restore |
| Thumbnails, Videos | Azure Blob Storage, private containers `thumbnails`, `videos` | Soft delete and versioning on; access by managed identity |
| Secrets, certificates | Azure Key Vault `kv-kaiedumarket-$ENV` | Container Apps read secrets through a managed identity |
| Images | Azure Container Registry `acrkaiedumarket` (shared), tags are the git SHA | |
| Logs, metrics, alerts | Application Insights `appi-kaiedumarket-$ENV` + Log Analytics | Replaces Seq |
| DNS, TLS | Azure DNS zone `kaiedumarket.com`; managed certificates on Container Apps and Static Web Apps | HTTPS only (NFR-09) |

[NEEDS CLARIFICATION]: Azure region; SKU sizes and monthly budget; Azure subscription owner; confirmation of Container Apps over App Service; PostgreSQL 18 availability on Flexible Server (NFR-17); seed Admin password location because `secret.json` does not persist on Container Apps (proposed: Key Vault secret `seed-admin-password`); the e2e suite itself (the tool is Playwright).

## 3. Environment variables and secrets

Never committed. Storage: Key Vault (secrets and certificates) surfaced as Container Apps secrets; non-secret settings as Container Apps environment variables; CI values as GitHub environment secrets or variables; locally `dotnet user-secrets` (API) and `.env.local` (frontends, in `.gitignore`). Names are proposed and must be matched to the code when it exists.

| Name | Used by | Local source |
|---|---|---|
| `ConnectionStrings__Default` | API, migrate job | Local compose PostgreSQL |
| `Stripe__SecretKey`, `Stripe__WebhookSecret` | API | Stripe dashboard (test mode); `stripe listen` prints the local webhook secret |
| `Google__ClientId`, `Google__ClientSecret` | API | Google Cloud OAuth client |
| `Resend__ApiKey`, `Resend__FromAddress` | API | Resend dashboard |
| `Storage__AccountName`, `Storage__ThumbnailsContainer`, `Storage__VideosContainer` | API | Azurite (`UseDevelopmentStorage=true`) |
| `PlaybackToken__SigningKey` | API | Any random string in user-secrets |
| `OpenIddict__SigningCertificate`, `OpenIddict__EncryptionCertificate` | API | Development certificates |
| `Seed__AdminEmail` (`trungnguyen1221999@gmail.com`) | API | user-secrets |
| `Cors__AllowedOrigins`, `Notification__StudentWebUrl`, `Revenue__DefaultShareRate` | API | `appsettings.Development.json` |
| `Outbox__Enabled`, `Outbox__PollingInterval`, `Outbox__BatchSize` | API | `appsettings.Development.json` |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | API, StudentWeb | Unset locally |
| `API_BASE_URL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `SESSION_SECRET` | StudentWeb | `.env.local` |
| `VITE_API_BASE_URL`, `VITE_OIDC_AUTHORITY`, `VITE_OIDC_CLIENT_ID` (public, build time) | AdminApp | `.env.local` |
| `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `SWA_DEPLOYMENT_TOKEN` | GitHub Actions | Not used locally |

Local start: `docker compose up -d` (PostgreSQL 18 + Azurite), then `dotnet user-secrets set <Name> <value>` per API name. Missing values: ask the product owner; never invent or copy production secrets.

## 4. Build & CI/CD

GitHub Actions: `.github/workflows/ci.yml` (every push and pull request) and `deploy.yml` (staging on merge to `main`, production by manual dispatch). Azure login uses OIDC federation (`azure/login`), no stored client secret. Jobs are chained with `needs:`, so the pipeline stops at the first layer that fails.

1. **Build:** `dotnet restore && dotnet build backend -c Release --no-restore`; `pnpm install --frozen-lockfile && pnpm lint && pnpm build`.
2. **Unit tests (gate 1):** `dotnet test backend/tests/KaiEduMarket.Application.UnitTests -c Release --no-build --collect:"XPlat Code Coverage"`; fail if line coverage of Domain and Application is below 70% (NFR-16).
3. **Integration tests (gate 2):** `dotnet test backend/tests/KaiEduMarket.Api.IntegrationTests -c Release --no-build` (Testcontainers PostgreSQL; includes checkout, course CRUD and the webhook race tests, NFR-04, NFR-16).
4. **Images** (only after gates 1 and 2): `docker build -f backend/Dockerfile -t $ACR/kaiedumarket-api:$SHA backend`, same for `frontend/apps/web`, then `docker push`. The Dockerfiles are created in the build tasks.
5. **Deploy to staging**, then **e2e/smoke (gate 3)** against staging; production is blocked until gate 3 passes for the same SHA.
6. **Production:** `workflow_dispatch` with environment `production`; a required reviewer approves, in addition to section 9.

## 5. Database migration

- Migrations live in the Infrastructure project and run through the `caj-migrate-$ENV` job, never from a laptop against staging or production.
- Every migration is backward compatible with the running code (expand → migrate → contract) because the old revision keeps serving during a deploy; dropping or renaming a column is a later release.
- A migration is reversible (a working `Down`) or its rollback plan is written in the pull request before it reaches production. Destructive steps use the point-in-time restore of section 7.
- Staging runs every migration first. Local: `dotnet ef database update --project backend/src/KaiEduMarket.Infrastructure --startup-project backend/src/KaiEduMarket.Api`.
- Production: note the UTC time before the job starts (`date -u +%FT%TZ`); it is the restore point for section 7.

## 6. Deploy procedure

Pre-check
1. `git fetch && git status -sb` is clean and on `main`; the SHA to deploy is `git rev-parse origin/main`.
2. `gh run list --branch main --limit 1` shows CI green for that SHA.
3. Production only: the same SHA is already on staging and gate 3 passed; the user confirmed (section 9); `date -u +%FT%TZ` recorded.

Build
4. `az acr login -n acrkaiedumarket`; the images `$ACR/kaiedumarket-api:$SHA` and `$ACR/kaiedumarket-web:$SHA` exist (`az acr repository show-tags -n acrkaiedumarket --repository kaiedumarket-api | grep $SHA`).

Migrate
5. `az containerapp job update -n caj-migrate-$ENV -g $RG --image $ACR/kaiedumarket-api:$SHA`
6. `az containerapp job start -n caj-migrate-$ENV -g $RG`, then `az containerapp job execution list -n caj-migrate-$ENV -g $RG -o table` until `Succeeded`. Stop on `Failed` and read the logs.

Deploy
7. `az containerapp update -n ca-api-$ENV -g $RG --image $ACR/kaiedumarket-api:$SHA --revision-suffix r$SHA`; when the revision is healthy (`az containerapp revision list -n ca-api-$ENV -g $RG -o table`), `az containerapp ingress traffic set -n ca-api-$ENV -g $RG --revision-weight ca-api-$ENV--r$SHA=100`.
8. Same two commands for `ca-web-$ENV` with the web image.
9. AdminApp: `pnpm --filter admin build`, then `swa deploy frontend/apps/admin/dist --deployment-token "$SWA_DEPLOYMENT_TOKEN" --env production` (the staging and production SWA apps are separate).

Smoke test
10. `curl -fsS https://$API/health/live` and `curl -fsS https://$API/health/ready` return 200.
11. `curl -fsS "https://$API/api/v1/courses"` returns 200; `curl -sI https://$WWW/courses` and `curl -sI https://$ADMIN/` return 200.
12. Staging: buy a Course with the Stripe test card `4242 4242 4242 4242`; the Order is Paid and the Enrollment exists within 30 s (NFR-02); a Preview lesson plays.
13. Production: in the Stripe dashboard send a test webhook; `INVALID_SIGNATURE` is a failure, `ORDER_NOT_FOUND` is expected.
14. Any failed step in 10 to 13: go to section 7.

## 7. Rollback

Roll back when, within 30 minutes after a deploy: a smoke step fails; `/health/ready` fails 3 checks in a row; the 5xx rate stays above 2% for 5 minutes (PROPOSED threshold); Paid Orders have no Enrollment after 2 minutes; or data is wrong. Staging and production use the same steps with `ENV` set.

| Part | Steps |
|---|---|
| API, StudentWeb | `az containerapp revision list -n ca-api-$ENV -g $RG -o table`; `az containerapp ingress traffic set -n ca-api-$ENV -g $RG --revision-weight <previous-revision>=100`; `az containerapp revision deactivate -n ca-api-$ENV -g $RG --revision <bad-revision>`; repeat for `ca-web-$ENV` |
| AdminApp | `gh workflow run deploy.yml -f environment=$ENV -f sha=<previous-sha>` |
| Database | Expand-only migration: nothing to undo, the previous revision works. Destructive migration or bad data: `az postgres flexible-server restore -g $RG -n psql-kaiedumarket-$ENV-restored --source-server psql-kaiedumarket-$ENV --restore-time <UTC time noted before migrating>`; point `ConnectionStrings__Default` in Key Vault to the restored server; restart the revision; run section 6 smoke tests. Writes after the restore time are lost |
| Files | Restore the previous blob version in the portal, or `az storage blob undelete` for a soft-deleted blob |

After a rollback: record what failed and why in a decision log if the procedure or architecture has to change. Production RTO is 4 hours and RPO 24 hours (NFR-19); the point-in-time restore usually loses far less.

## 8. Post-deploy monitoring

Right after every deploy (first 30 minutes):
- `https://$API/health/ready` is 200; replicas are running with no restarts (`az containerapp replica list -n ca-api-$ENV -g $RG -o table`).
- Application Insights (Logs): `requests | where timestamp > ago(30m) and success == false | summarize count() by resultCode, name`; no new exception types.
- Trace one request by CorrelationId: `traces | where customDimensions.CorrelationId == "<id>"` (NFR-15).
- Outbox is draining: the oldest unprocessed `OutboxMessage` is under 30 s (NFR-02); the Stripe dashboard shows webhook deliveries with 2xx.

Standing Azure Monitor alerts (action group emails the product owner, `trungnguyen1221999@gmail.com`, PROPOSED):

| Alert | Condition |
|---|---|
| Uptime (NFR-14) | Availability test on `https://$API/health/ready` every 5 minutes from 3 locations; alert if 2 locations fail. Monthly availability must stay at or above 99% |
| Errors | 5xx rate above 2% for 5 minutes |
| Latency (NFR-01) | p95 of catalog list and detail above 300 ms for 15 minutes |
| Restarts | Any API replica restart |
| Database | CPU above 80% or storage above 80% |
| Outbox (NFR-02) | Oldest unprocessed message older than 60 s |

Backups (NFR-19), set once and checked after each infrastructure change:
- `az postgres flexible-server update -g $RG -n psql-kaiedumarket-$ENV --backup-retention 14`.
- `az storage account blob-service-properties update -g $RG --account-name stkaiedumarket$ENV --enable-delete-retention true --delete-retention-days 14 --enable-versioning true`.
- Every quarter rehearse a database restore in staging and time it against the 4-hour RTO.

## 9. Rules for the agent

Deploy to production only when the user explicitly confirms in the current session (see CLAUDE.md section 8). Staging may be deployed automatically if the pipeline allows it.
