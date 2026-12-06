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
4. **Domains.** Everything moves to `dotudu.com` (below), which needs a code change: URLs are built into the Mac
   app, the workflows, the composes and the web build.

## Domain: dotudu.com (decided 6 Dec)

Rohit bought `dotudu.com` (Cloudflare DNS). Tudu moves to it together with the hosting:

| What        | Production                                    | Staging                  |
| ----------- | --------------------------------------------- | ------------------------ |
| Web         | `dotudu.com` (`www` redirects)                | `staging.dotudu.com`     |
| API         | `api.dotudu.com`                              | `api.staging.dotudu.com` |
| MCP         | `mcp.dotudu.com`                              | `mcp.staging.dotudu.com` |
| Mail sender | `sign-in@mail.dotudu.com` (new Resend domain) | same                     |

- Cloudflare records for these are **DNS only** (grey cloud): Dokploy's Let's Encrypt issues the certs, and the
  live `/api/events` stream is not cut by Cloudflare's proxy timeout. The parking `A` record on the apex and the
  `www` CNAME are replaced; the MX/SPF records for Namecheap mail forwarding stay.
- Web and API stay on one site (`dotudu.com` + `api.dotudu.com`), so the session cookie works as it does now.
- The Mac app's bundle id stays `net.ezdev.tudu` (and `.staging`, `.test`): changing it makes a different app with
  empty local data and breaks the updater. It is never shown to anyone.

**What this costs once:** everyone signs in again (cookies belong to the old API host), MCP clients authorise again
(the OAuth issuer changes), and the web app's local data in the browser (theme, drafts in the outbox) starts empty,
since it belongs to the old origin. Outbox items not yet synced at cutover are lost, so cutover happens with the app
stopped (writes already flushed).

**Installed Mac apps:** their update URL (`api.tudu.ezdev.net/updates/latest.json`) is built in. As long as
`api.tudu.ezdev.net` (and `api.staging.`) keep resolving to the new server for a few weeks, they pick up the first
dotudu.com release by themselves. The old web names redirect to the new ones; an old app shows a blocked page until
it updates (Check now in Settings fixes it at once). If ezdev.net cannot be kept, each Mac app is reinstalled by hand
once.

## Steps

Who: **C** = Claude (Dokploy API on admin.rraj.dev, GitHub PRs), **R** = Rohit (secrets, DNS, Resend, the old
Dokploy UI, Infisical, anything that shows a secret). Nothing is deleted on either server.

Because the new stack lives on new names, it can be built and tested in full next to the old one; the old names
only change at the very end.

### Phase 1: prepare (no user impact)

1. **C** PR A: multi-arch images in `deploy-staging.yml` and `release.yml` (amd64 + arm64, native runners, manifest
   merge). CI + a release rehearsal green; merge; one staging deploy to the old host proves arm64 still works.
2. **C** PR B (built now, merged at cutover): every `tudu.ezdev.net` URL becomes `dotudu.com` (track.rs, tauri
   confs: updater endpoints and remote URLs, windows.rs, workflows, both composes, `EMAIL_FROM`, env.ts default,
   .env.example, tests, docs/release.md). `CORS_ORIGINS` keeps only the new origin.
3. **R** Cloudflare (DNS only, TTL auto): `A` records for `dotudu.com`, `api`, `mcp`, `staging`, `api.staging`,
   `mcp.staging` → `213.210.21.191`; `www` CNAME → `dotudu.com`. **R** Resend: add domain `mail.dotudu.com` and the
   records it lists in Cloudflare; wait for Verified.
4. **C** new Dokploy: environment `staging`; in both envs Postgres `pgvector/pgvector:pg17` (app names
   `tudu-production-postgres` / `tudu-staging-postgres`, db/user `tudu`), MinIO composes (same file as the old ones;
   **R** pastes it, since the API redacts it), the two app composes (raw, autodeploy off) with the dotudu.com domains
   (web:80, api:3456, mcp:3457), memory limits.
5. **R** Infisical: folders `/app-rraj` in Staging and Production with the seven keys (new `DATABASE_URL` + S3 keys,
   `AUTH_SECRET` and the rest copied). **R** or **C** creates the vault providers `tudu-app-prod-rraj` /
   `tudu-app-staging-rraj` in the new Dokploy (client secret pasted by R) and the env tabs referencing them.
6. **C** new Dokploy: backup destination (R2 bucket `tudu-backups`, keys from **R**), daily Postgres backups for
   both databases, 14 kept.

### Phase 2: staging moves first

7. **C** deploys PR B's staging images (built from its branch) on the new host at `staging.dotudu.com`, with a copy
   of staging's data (**R** runs `pg_dump -U tudu -Fc tudu` in the old staging Postgres terminal and hands over the
   file, or staging starts empty: Rohit's pick). Smoke test green, sign-in mail arrives from `mail.dotudu.com`.
8. **R** Infisical `tudu-ci` staging `/dokploy`: new URL, key, compose id.

### Phase 3: production cutover (about 15 minutes of downtime)

9. **C** rehearsal: restore a fresh prod dump into the new production Postgres, deploy at `dotudu.com`, smoke test,
   row counts match. Then empty that database again.
10. Cutover, at a time Rohit picks:
    1. **R** old Dokploy: stop `tudu-production-app` (writes stop; the database stays up).
    2. **R** final `pg_dump -Fc` of `tudu-production-postgres`; MinIO bucket `tudu` copied (`mc mirror`, 4 MB).
    3. **C** `pg_restore` into the new Postgres; per-table row counts and MinIO object count compared.
    4. **R** Infisical `tudu-ci` prod `/dokploy`: new URL, key, compose id. **C** merges PR B (Rohit's ok) and
       **R** runs Production: release (rehearse, then real). It deploys to the new host on dotudu.com, smoke-tests and
       publishes the Mac app that points at dotudu.com.
    5. **R** Route 53: `api.tudu.ezdev.net` and `api.staging.tudu.ezdev.net` → `213.210.21.191` (bridge for the
       updater); `tudu.` and `staging.tudu.ezdev.net` → same IP. **C** adds those four names on the new composes:
       the two API names serve the API, the two web names redirect to dotudu.com.
    6. **C** checks: `updates/latest.json` on both old and new API names returns the new version; old web names
       redirect; an existing feedback screenshot link (rewritten to the new host) loads.
11. **R** updates his Mac app (Check now), signs in again, and re-adds any MCP clients.

### Phase 4: afterwards

12. **C** PR: drop the arm64 build once nothing deploys to the old host (halves image build time).
13. After a few weeks, the ezdev.net bridge records can go. The old eGain Tudu project stays stopped and untouched for
    Rohit to remove when he chooses.

## Rollback

- Before step 10.1: nothing to undo; production never left the old host and the old names never changed.
- After cutover: **R** starts the old `tudu-production-app` (its database and secrets were never touched) and points
  the ezdev.net records back to `100.23.158.43`. Installed apps that already updated point at dotudu.com, so for
  them **C** reverts PR B and **R** releases again, or dotudu.com is pointed at the old host too (add the domains
  there). Anything written on the new host after cutover is lost unless dumped and restored back; decide within the
  first hour.
- Images are multi-arch, so the old host can still pull every new tag.

## Risks

- **Downtime**: from 10.1 until the release in 10.4 is deployed, about 15 minutes (the release builds the Mac app
  too). Build PR B's images ahead (rehearsal) to keep it short.
- **Feedback screenshot links** on existing GitHub issues point at `api.tudu.ezdev.net`; they keep working while the
  bridge lasts. A one-off script can rewrite them in the issues to `api.dotudu.com` (C, after cutover).
- **Let's Encrypt** on the new host issues certs only after DNS points at it. New names point there from phase 1,
  so their certs exist before cutover; the bridged ezdev.net names get theirs in the first minute after step 10.5.
- **Shared host**: Tudu now shares 2 vCPU / 8 GB with Infisical and Ganaka. The new stack needs about 1.5-2 GB.
  Memory limits per service (api 512 MB, web 128 MB, mcp 256 MB, Postgres 512 MB, MinIO 256 MB) keep one app from
  starving the others.
- **Infisical on the same host** as Dokploy: if that host is down, deploys fail and so does the app. Same as
  today for deploys; new for the app's host. Backups go off-host to R2.
- Dokploy on the new host is older (v0.30.6 vs v0.30.10); the API calls `dokploy-deploy.mjs` uses exist in both.

## Test scenarios

New or updated:

| ID      | Kind                                                  | Scenario                                                                                                                                                                                  |
| ------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| C01-U32 | unit (scripts/deploy-runners.mjs check)               | Every image build in deploy-staging.yml and release.yml publishes both `linux/amd64` and `linux/arm64` (manifest merge job present, both platform jobs present).                          |
| C01-U33 | unit                                                  | A release rehearsal builds both architectures and pushes nothing.                                                                                                                         |
| MIG-01  | CI (Deploy staging, after merge)                      | Staging deploy on the old arm64 host still green with the multi-arch tags.                                                                                                                |
| MIG-02  | manual, C                                             | `docker manifest inspect ghcr.io/shimorojune/tudu-api:staging` lists amd64 and arm64.                                                                                                     |
| MIG-03  | manual, C                                             | New staging at `staging.dotudu.com`: wait-ready + smoke (`packages/e2e` smoke project) green.                                                                                             |
| MIG-04  | manual, C                                             | After restore: per-table row counts in the new database equal the dump's, `vector` extension present, migrations table at the latest id.                                                  |
| MIG-05  | manual, C                                             | MinIO bucket object count and total size equal old vs new.                                                                                                                                |
| MIG-06  | CI (Deploy staging)                                   | First Deploy staging with the new `DOKPLOY_*` secrets deploys to admin.rraj.dev and passes smoke on dotudu.com.                                                                           |
| MIG-07  | manual, C                                             | After cutover: `https://api.dotudu.com/updates/latest.json` and the bridged `https://api.tudu.ezdev.net/updates/latest.json` both return the new version and resolve to `213.210.21.191`. |
| MIG-08  | manual, R                                             | An installed Tudu for Mac from before the move updates itself (Check now), then opens dotudu.com; after signing in again it shows existing tasks and notes.                               |
| MIG-09  | manual, R                                             | Sign-in code mail arrives from `sign-in@mail.dotudu.com` and is not marked spam.                                                                                                          |
| MIG-10  | manual, C                                             | An existing feedback screenshot link still loads (AUTH_SECRET carried over, storage copied).                                                                                              |
| MIG-11  | manual, C                                             | `https://mcp.dotudu.com/mcp` answers the MCP handshake, OAuth metadata names `api.dotudu.com` as issuer.                                                                                  |
| MIG-12  | manual, C                                             | Dokploy backup of the new production Postgres runs and the file lands in R2, non-empty.                                                                                                   |
| MIG-13  | manual, C                                             | `https://tudu.ezdev.net/anything` and `https://www.dotudu.com/` redirect to `https://dotudu.com/anything`.                                                                                |
| MIG-14  | CI (Production: release)                              | The cutover release deploys to the new host and passes its smoke test on dotudu.com.                                                                                                      |
| C01-U34 | unit                                                  | No `tudu.ezdev.net` URL is left in apps, packages, workflows or infra (a repo check, except the bridge comment).                                                                          |
| C01-U35 | unit (Rust, track.rs)                                 | `Track::Production.web()` / `.endpoint()` and staging's return the dotudu.com URLs; windows.rs allows `https://dotudu.com/*` and refuses `https://tudu.ezdev.net/`.                       |
| C01-U36 | unit (updates.test.ts, links.test.ts, feedback tests) | Updated to dotudu.com hosts; update feed download URLs use `BASE_URL`.                                                                                                                    |

All automated tests run in CI, not on Rohit's Mac.
