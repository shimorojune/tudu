# Move Tudu hosting from the eGain Dokploy to admin.rraj.dev

Status: proposal, awaiting Rohit's approval. Nothing has been changed on either server.
Canvas step: not applicable (pure infrastructure, no visible change in the app). Needs Rohit's ok to skip.

## What runs where today (checked 6 Dec 2026)

**Old: eGain Dokploy** (v0.30.10, AWS, `100.23.158.43`, arm64). Project `Tudu`:

| Env        | Service                    | Kind / image               | Data                        | Domains                                                    |
| ---------- | -------------------------- | -------------------------- | --------------------------- | ---------------------------------------------------------- |
| production | `tudu-production-app`      | compose (raw), api/web/mcp | none                        | `tudu.ezdev.net` → web:80, `api.tudu.ezdev.net` → api:3456 |
| production | `tudu-production-postgres` | `pgvector/pgvector:pg17`   | volume ~70 MB               | none (internal)                                            |
| production | `tudu-production-minio`    | compose (raw), S3 on 9000  | volume ~4 MB, bucket `tudu` | none                                                       |
| staging    | `tudu-staging-app`         | compose (Git source)       | none                        | `staging.tudu.ezdev.net`, `api.staging.tudu.ezdev.net`     |
| staging    | `tudu-staging-postgres`    | Postgres 17                | volume ~68 MB               | none                                                       |
| staging    | `tudu-staging-minio`       | compose (raw)              | volume ~0.1 MB              | none                                                       |

- No Dokploy backups are configured for either database, and the old Dokploy has no backup destination. Today,
  production's only copy of its data is that one volume.
- `mcp.tudu.ezdev.net` / `mcp.staging.tudu.ezdev.net` were never added: no Dokploy domain, no DNS. The MCP
  containers run but are unreachable.
- The old `dev` environment (CI runner, dev Postgres/MinIO) is already gone. Leftover empty volumes
  (`tudu-*-postgres-ctmz2c/rkjkft/eladom`) stay; we delete nothing on the old server.
- DNS: `ezdev.net` is on AWS Route 53. All four Tudu names are A records to `100.23.158.43`.
- Runtime secrets: Dokploy env tabs reference Infisical (`infisical.rraj.dev`, project Tudu, folder `/app`, envs
  Staging + Production) through vault providers (`tudu-app-prod` and the staging one).
- CI: images built on `ubuntu-24.04-arm`, **`linux/arm64` only**, pushed to public GHCR; `scripts/dokploy-deploy.mjs`
  writes the compose file and deploys through the Dokploy API (`DOKPLOY_URL`, `DOKPLOY_API_KEY`,
  `DOKPLOY_COMPOSE_ID`, synced from Infisical `tudu-ci` into the GitHub `staging` and `release` environments).

**New: admin.rraj.dev** (Dokploy v0.30.6, `213.210.21.191`, same host as Infisical). Project `Tudu`
(`ysYNqBk3_3q3FJdi1IbxK`), one empty environment `production`. Host: **amd64**, 2 vCPU, 7.8 GB RAM (3.1 GB used),
100 GB disk (37 GB used); it also runs Infisical and Ganaka. Vault providers exist for Ganaka only. One backup
destination (Cloudflare R2, bucket `ganaka`).

## What has to change, and why

1. **Image architecture.** Today's images are arm64 only; the new host is amd64, so they will not start there.
   CI must publish multi-arch images (amd64 + arm64): the old host keeps working during the move and rollback stays
   possible. Built natively on `ubuntu-24.04` (amd64) and `ubuntu-24.04-arm`, then merged into one manifest with
   `docker buildx imagetools create`; no QEMU.
2. **Dokploy target.** New compose ids and API key; `DOKPLOY_URL` becomes `https://admin.rraj.dev`.
3. **Secrets that point at the database and storage.** `DATABASE_URL`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`
   change with the new Postgres/MinIO. They go into **new** Infisical folders (`/app-rraj` in Staging and
   Production), read by new vault providers, so the old stack's values stay untouched and a rollback works.
   `AUTH_SECRET` is copied unchanged (otherwise every session and every feedback screenshot link breaks).
4. **Domains.** Depends on the open decision below.

## Open decision: which domain

| Option                                                                  | App changes                                                     | Installed Mac apps                                    | Sign-ins                                                          |
| ----------------------------------------------------------------------- | --------------------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------- |
| **A. Keep `*.tudu.ezdev.net`** (Rohit still controls the Route 53 zone) | none                                                            | keep updating                                         | kept                                                              |
| **B. Move to `*.tudu.rraj.dev`, old names bridged**                     | track.rs, tauri confs, workflows, composes, CORS, Resend domain | one more update from the old name, then the new one   | everyone signs in once; MCP clients re-authorise (issuer changes) |
| **C. Move to rraj.dev, ezdev.net goes away**                            | as B                                                            | must be reinstalled by hand (updater URL is baked in) | as B                                                              |

The Mac app's bundle id (`net.ezdev.tudu`) stays in every option: changing it makes a different app with empty
local data and breaks the updater.

Recommendation: **A** now, if the zone is Rohit's to keep. It moves hosting with zero app changes; a domain
move can follow as its own change. If `ezdev.net` belongs to eGain, B (bridge while the old names still resolve).

The rest of this plan is written for A. B adds a code PR (step 2b) and a Resend domain verification.

## Steps

Who: **C** = Claude (Dokploy API on admin.rraj.dev, GitHub PRs), **R** = Rohit (secrets, DNS, the old Dokploy UI,
Infisical, anything that shows a secret). Nothing is deleted on either server.

### Phase 1: prepare (no user impact)

1. **C** PR: multi-arch images in `deploy-staging.yml` and `release.yml` (amd64 + arm64, native runners, manifest
   merge), the composes' header comments, docs/release.md (new host, backups). CI + a release rehearsal must be green.
   Merge, then one staging deploy to the old host proves arm64 still works.
2. **C** new Dokploy: environment `staging` in project Tudu; in both envs Postgres `pgvector/pgvector:pg17`
   (app names `tudu-production-postgres` / `tudu-staging-postgres`, db/user `tudu`), MinIO composes (same compose
   file as the old ones; **R** pastes it, since the API redacts it), the two app composes (raw, autodeploy off) with
   the domains (web:80, api:3456, and the missing `mcp.*` → mcp:3457).
3. **R** Infisical: folders `/app-rraj` in Staging and Production with the seven keys (new `DATABASE_URL` + S3 keys,
   others copied), a machine identity for them; **R** or **C** creates the vault providers `tudu-app-prod-rraj` /
   `tudu-app-staging-rraj` in the new Dokploy (client secret pasted by R) and the env tabs referencing them.
4. **C** new Dokploy: backup destination (R2 bucket `tudu-backups`, keys from **R**), daily Postgres backups for
   both databases, 14 kept.

### Phase 2: staging moves first

5. **R** old Dokploy: Backups → manual backup of `tudu-staging-postgres` is not possible without a destination, so
   instead in its terminal: `pg_dump -U tudu -Fc tudu > /tmp/staging.dump`, download through the Dokploy file view
   or `docker cp`. (Or just start staging empty: say which.) MinIO: `mc mirror` old → new over a temporary
   internal route, or skip (0.1 MB of test files).
6. **C** restore into the new staging Postgres (`pg_restore --no-owner -d tudu`), deploy `tudu-staging-app` on the
   new host with a temporary hostname (`staging-new.tudu.rraj.dev`) and run the smoke test against it.
7. **R** Route 53: lower TTL of all four Tudu records to 60 s (a day before phase 3). Then point
   `staging.` and `api.staging.` at `213.210.21.191`. **R** Infisical `tudu-ci` staging `/dokploy`: new URL, key,
   compose id. **C** runs Deploy staging; green = staging is moved. Old staging compose: **R** stops it (not deletes).

### Phase 3: production cutover (about 10-15 min of downtime)

8. **C** rehearsal: restore a fresh prod dump into the new production Postgres, deploy on a temporary hostname,
   smoke test, row counts match. Then wipe that database again (it is the new, empty one).
9. Cutover, at a time Rohit picks:
   1. **R** old Dokploy: stop `tudu-production-app` (writes stop; the database stays up).
   2. **R** final `pg_dump -Fc` of `tudu-production-postgres`, MinIO bucket `tudu` copied (`mc mirror`, 4 MB).
   3. **C** `pg_restore` into the new Postgres, row counts per table compared with the dump's, MinIO object count
      compared.
   4. **C** deploy `tudu-production-app` on the new host (migrations run on start, none pending).
   5. **R** Route 53: `tudu.`, `api.tudu.`, plus new `mcp.tudu.` / `mcp.staging.tudu.` → `213.210.21.191`.
   6. **C** wait-ready + smoke test, `updates/latest.json` returns the current version, a sign-in mail arrives,
      a feedback screenshot link from an existing issue still loads.
   7. **R** Infisical `tudu-ci` prod `/dokploy`: new URL, key, compose id. The next release deploys to the new host.

### Phase 4: afterwards

10. **C** PR: drop the arm64 build once nothing deploys to the old host (halves image build time).
11. Old eGain Tudu project stays stopped, untouched, for Rohit to remove when he chooses. Raise TTLs again.

## Rollback

- Before step 9.1: nothing to undo; production never left the old host.
- After cutover: **R** points the DNS records back to `100.23.158.43` and starts the old `tudu-production-app`
  (its database and secrets were never touched). Anything written on the new host after cutover is lost unless it is
  dumped and restored back the same way; decide within the first hour to keep that small.
- Images are multi-arch, so the old host can still pull every new tag.

## Risks

- **Downtime**: the app is down from 9.1 until DNS reaches clients; with 60 s TTLs, about 10-15 minutes.
- **Let's Encrypt** on the new host issues certs only after DNS points at it; the first minute after the switch
  can show cert errors (seen on the first release). wait-ready covers it.
- **Shared host**: Tudu now shares 2 vCPU / 8 GB with Infisical and Ganaka. The new stack needs about 1.5-2 GB.
  Memory limits per service (api 512 MB, web 128 MB, mcp 256 MB, Postgres 512 MB, MinIO 256 MB) keep one app from
  starving the others.
- **Infisical on the same host** as Dokploy: if that host is down, deploys fail and so does the app. Same as
  today for deploys; new for the app's host. Backups go off-host to R2.
- Dokploy on the new host is older (v0.30.6 vs v0.30.10); the API calls `dokploy-deploy.mjs` uses exist in both.

## Test scenarios

New or updated:

| ID      | Kind                                    | Scenario                                                                                                                                                                         |
| ------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| C01-U32 | unit (scripts/deploy-runners.mjs check) | Every image build in deploy-staging.yml and release.yml publishes both `linux/amd64` and `linux/arm64` (manifest merge job present, both platform jobs present).                 |
| C01-U33 | unit                                    | A release rehearsal builds both architectures and pushes nothing.                                                                                                                |
| MIG-01  | CI (Deploy staging, after merge)        | Staging deploy on the old arm64 host still green with the multi-arch tags.                                                                                                       |
| MIG-02  | manual, C                               | `docker manifest inspect ghcr.io/shimorojune/tudu-api:staging` lists amd64 and arm64.                                                                                            |
| MIG-03  | manual, C                               | New staging on the temporary hostname: wait-ready + smoke (`packages/e2e` smoke project) green.                                                                                  |
| MIG-04  | manual, C                               | After restore: per-table row counts in the new database equal the dump's (`pg_restore -l` + `count(*)`), `vector` extension present, `drizzle` migration table at the latest id. |
| MIG-05  | manual, C                               | MinIO bucket object count and total size equal old vs new.                                                                                                                       |
| MIG-06  | CI (Deploy staging)                     | First Deploy staging with the new `DOKPLOY_*` secrets deploys to admin.rraj.dev and passes smoke.                                                                                |
| MIG-07  | manual, C                               | After prod cutover: `https://api.tudu.ezdev.net/updates/latest.json` returns the current release version and resolves to `213.210.21.191`.                                       |
| MIG-08  | manual, R                               | Installed Tudu for Mac stays signed in, shows existing tasks and notes, and "Check now" finds no error.                                                                          |
| MIG-09  | manual, R                               | Sign-in code mail arrives (Resend still works from the new host).                                                                                                                |
| MIG-10  | manual, C                               | An existing feedback screenshot link on a GitHub issue still loads (AUTH_SECRET carried over, storage copied).                                                                   |
| MIG-11  | manual, C                               | `https://mcp.tudu.ezdev.net/mcp` answers the MCP handshake / OAuth metadata.                                                                                                     |
| MIG-12  | manual, C                               | Dokploy backup of the new production Postgres runs and the file lands in R2, non-empty.                                                                                          |
| MIG-13  | manual, R                               | Rollback drill on staging: DNS back + old compose started serves the old staging again.                                                                                          |
| MIG-14  | CI (Production: release)                | The next real release deploys to the new host and passes its smoke test.                                                                                                         |

All automated tests run in CI, not on Rohit's Mac.
