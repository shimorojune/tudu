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
3. **No data moves (decided 6 Dec).** Staging and production start with empty databases and empty storage on the
   new host. Runtime secrets go into **new** Infisical folders (`/app-rraj` in Staging and Production), read by new
   vault providers: new `DATABASE_URL`, S3 keys and a fresh `AUTH_SECRET`; `RESEND_API_KEY`,
   `FEEDBACK_GITHUB_TOKEN` and `UPDATES_GITHUB_TOKEN` copied. The old stack's values stay untouched.
4. **Domains.** Everything moves to `dotudu.com` (below), which needs a code change: URLs are built into the Mac
   app, the workflows, the composes and the web build.

## Domain: dotudu.com (decided 6 Dec)

Rohit bought `dotudu.com` (Cloudflare DNS). Tudu moves to it together with the hosting:

| What        | Production                                    | Staging                  |
| ----------- | --------------------------------------------- | ------------------------ |
| Web         | `app.dotudu.com` (apex + `www` redirect here) | `app.staging.dotudu.com` |
| API         | `api.dotudu.com`                              | `api.staging.dotudu.com` |
| MCP         | `mcp.dotudu.com`                              | `mcp.staging.dotudu.com` |
| Mail sender | `auth@mail.dotudu.com` (new Resend domain)    | same                     |

- Cloudflare records for these are **DNS only** (grey cloud): Dokploy's Let's Encrypt issues the certs, and the
  live `/api/events` stream is not cut by Cloudflare's proxy timeout. The parking `A` record on the apex and the
  `www` CNAME are replaced; the MX/SPF records for Namecheap mail forwarding stay.
- The apex `dotudu.com` (and `www`) stays free for a landing page later; until then it redirects to `app.dotudu.com`.
- Web and API stay on one site (`app.dotudu.com` + `api.dotudu.com`), so the session cookie works as it does now.
- The Mac app's bundle id stays `net.ezdev.tudu` (and `.staging`, `.test`): changing it makes a different app with
  empty local data and breaks the updater. It is never shown to anyone.

**What this costs once:** a fresh start. Accounts, spaces, tasks, notes, connectors, API keys and uploaded files on
the old host do not come along; everyone signs up again on app.dotudu.com, and MCP clients authorise again. Feedback
screenshot links on existing GitHub issues (`api.tudu.ezdev.net/...`) stop loading once the old host is stopped.

**Installed Mac apps:** their update URL (`api.tudu.ezdev.net/updates/latest.json`) is built in, and `ezdev.net`
belongs to eGain, so there is no bridge (decided 6 Dec). Each installed Tudu and Tudu Staging is reinstalled by hand
once from the first dotudu.com release; after that the updater works as before. Since the database is new, local
caches from the old account are dropped on first sign-in (same as signing in as another user).

## Steps

Who: **C** = Claude (Dokploy API on admin.rraj.dev, GitHub PRs), **R** = Rohit (secrets, DNS, Resend, the old
Dokploy UI, Infisical, anything that shows a secret). Nothing is deleted on either server.

Because the new stack lives on new names and starts empty, it is built and tested in full next to the old one; the
old stack and its names never change.

### Phase 1: prepare (no user impact)

1. **C** PR A: multi-arch images in `deploy-staging.yml` and `release.yml` (amd64 + arm64, native runners, manifest
   merge). CI + a release rehearsal green; merge; one staging deploy to the old host proves arm64 still works.
2. **C** PR B (built now, merged in step 8): every `tudu.ezdev.net` URL becomes `dotudu.com` (track.rs, tauri
   confs: updater endpoints and remote URLs, windows.rs, workflows, both composes, `EMAIL_FROM`, env.ts default,
   .env.example, tests, docs/release.md). `CORS_ORIGINS` keeps only the new origin.
3. **R** Cloudflare (DNS only, TTL auto): `A` records for `dotudu.com`, `app`, `api`, `mcp`, `app.staging`, `api.staging`,
   `mcp.staging` → `213.210.21.191`; `www` CNAME → `dotudu.com`. **R** Resend: add domain `mail.dotudu.com` and the
   records it lists in Cloudflare; wait for Verified.
4. **C** new Dokploy: environment `staging`; in both envs Postgres `pgvector/pgvector:pg17` (app names
   `tudu-production-postgres` / `tudu-staging-postgres`, db/user `tudu`), MinIO composes (same file as the old ones;
   **R** pastes it, since the API redacts it), the two app composes (raw, autodeploy off) with the dotudu.com domains
   (web:80, api:3456, mcp:3457), memory limits.
5. **R** Infisical: folders `/app-rraj` in Staging and Production with the seven keys (new `DATABASE_URL`, S3 keys and
   `AUTH_SECRET`; the three tokens copied). **R** or **C** creates the vault providers `tudu-app-prod-rraj` /
   `tudu-app-staging-rraj` in the new Dokploy (client secret pasted by R) and the env tabs referencing them.
6. **C** new Dokploy: backup destination (R2 bucket `tudu-backups`, keys from **R**), daily Postgres backups for
   both databases, 14 kept.

### Phase 2: switch (no downtime: the old host keeps running until Rohit stops it)

7. **R** Infisical `tudu-ci`: staging and prod `/dokploy` get the new URL, key and compose ids.
8. **C** merges PR B (Rohit's ok). Deploy staging runs on the merge: it deploys to the new host, smoke-tests
   `app.staging.dotudu.com`. **R** checks a sign-in mail arrives from `mail.dotudu.com`.
9. **R** runs Production: release (rehearse, then real). It deploys to the new host, smoke-tests `app.dotudu.com` and
   publishes the Mac app that points at dotudu.com.
10. **R** installs the new dmg over Tudu and Tudu Staging (same bundle ids), signs up on app.dotudu.com, re-adds any
    MCP clients. **C** checks MCP and the update feed (tests below).

### Phase 3: afterwards

11. **R** stops (does not delete) the old `tudu-production-app` and `tudu-staging-app` on the eGain Dokploy when he
    no longer needs the old data. The eGain Tudu project stays for him to remove when he chooses.
12. **C** PR: drop the arm64 build once nothing deploys to the old host (halves image build time).

## Rollback

- Until step 11 the old stack keeps running on `tudu.ezdev.net` with its data, so the old Mac app (or a reinstall of
  the previous dmg) is the fallback.
- Images are multi-arch until step 12, so the old host can still pull any new tag.
- For the new stack itself: revert PR B and point the `tudu-ci` secrets back, or roll back with the Roll back
  workflow as today.

## Risks

- **Old data is gone from the new app** by choice. If any of it is wanted later, the old database is untouched
  (and not backed up; take a `pg_dump` before anyone removes the eGain project).
- **Old Mac app keeps the old account**: until the new dmg is installed, the installed app still talks to the old
  host. Easy to confuse which one is live; step 10 removes the old one from Rohit's Mac.
- **Let's Encrypt** on the new host issues certs only after DNS points at it. New names point there from phase 1,
  so their certs exist before the switch.
- **Shared host**: Tudu now shares 2 vCPU / 8 GB with Infisical and Ganaka. The new stack needs about 1.5-2 GB.
  Memory limits per service (api 512 MB, web 128 MB, mcp 256 MB, Postgres 512 MB, MinIO 256 MB) keep one app from
  starving the others.
- **Infisical on the same host** as Dokploy: if that host is down, deploys fail and so does the app. Same as
  today for deploys; new for the app's host. Backups go off-host to R2.
- Dokploy on the new host is older (v0.30.6 vs v0.30.10); the API calls `dokploy-deploy.mjs` uses exist in both.

## Test scenarios

New or updated:

| ID      | Kind                                                  | Scenario                                                                                                                                                                |
| ------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| C01-U32 | unit (scripts/deploy-runners.mjs check)               | Every image build in deploy-staging.yml and release.yml publishes both `linux/amd64` and `linux/arm64` (manifest merge job present, both platform jobs present).        |
| C01-U33 | unit                                                  | A release rehearsal builds both architectures and pushes nothing.                                                                                                       |
| MIG-01  | CI (Deploy staging, after merge)                      | Staging deploy on the old arm64 host still green with the multi-arch tags.                                                                                              |
| MIG-02  | manual, C                                             | `docker manifest inspect ghcr.io/shimorojune/tudu-api:staging` lists amd64 and arm64.                                                                                   |
| MIG-03  | manual, C                                             | New staging at `app.staging.dotudu.com`: wait-ready + smoke (`packages/e2e` smoke project) green.                                                                       |
| MIG-06  | CI (Deploy staging)                                   | First Deploy staging with the new `DOKPLOY_*` secrets deploys to admin.rraj.dev and passes smoke on dotudu.com.                                                         |
| MIG-07  | manual, C                                             | After step 9: `https://api.dotudu.com/updates/latest.json` returns the new version and resolves to `213.210.21.191`.                                                    |
| MIG-08  | manual, R                                             | The new dmg installed over the old Tudu opens app.dotudu.com, signs up, creates a task and a note; Check now finds no error.                                            |
| MIG-09  | manual, R                                             | Sign-in code mail arrives from `auth@mail.dotudu.com` and is not marked spam.                                                                                           |
| MIG-11  | manual, C                                             | `https://mcp.dotudu.com/mcp` answers the MCP handshake, OAuth metadata names `api.dotudu.com` as issuer.                                                                |
| MIG-12  | manual, C                                             | Dokploy backup of the new production Postgres runs and the file lands in R2, non-empty.                                                                                 |
| MIG-13  | manual, C                                             | `https://dotudu.com/` and `https://www.dotudu.com/` redirect to `https://app.dotudu.com/` (until a landing page exists).                                                |
| MIG-14  | CI (Production: release)                              | The first release after the switch deploys to the new host and passes its smoke test on dotudu.com.                                                                     |
| C01-U34 | unit                                                  | No `tudu.ezdev.net` URL is left in apps, packages, workflows or infra (a repo check).                                                                                   |
| C01-U35 | unit (Rust, track.rs)                                 | `Track::Production.web()` / `.endpoint()` and staging's return the dotudu.com URLs; windows.rs allows `https://app.dotudu.com/*` and refuses `https://tudu.ezdev.net/`. |
| C01-U36 | unit (updates.test.ts, links.test.ts, feedback tests) | Updated to dotudu.com hosts; update feed download URLs use `BASE_URL`.                                                                                                  |

All automated tests run in CI, not on Rohit's Mac.
