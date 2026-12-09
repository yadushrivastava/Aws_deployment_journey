# 01: Project Overview

## What the application is

**Mutual OK**, the Easy-Form-Builder repository, is a digital process automation platform for
healthcare organisations. An organisation builds a **process**, made of forms (webflows) and a
workflow, and sends each patient or partner their own **journey link**. The patient fills in the form
in the browser, and staff follow progress in a **tracker**. The platform also does documents,
e-signatures, email reminders, webhooks and a public `/v1` API. ✅ (from the project's `CLAUDE.md`)

The code lives in `C:\Users\AnmolSharma\Desktop\Flow_Builder\Easy-Form-Builder` and on GitHub
(`Purvil-n/Easy-Form-Builder`, branch `main`). The commit deployed was **`b637ebc`** ("Two-factor for
everyone on by default"). ✅

---

## The four parts that had to be deployed

The repository is a **monorepo**: one repository holding several apps that share code (an npm
"workspaces" setup).

| Part | Folder | Technology | What it is | How it is deployed |
| --- | --- | --- | --- | --- |
| **API** (backend) | `apps/api` | Node.js, Fastify, Drizzle ORM, Better Auth | The server: sign-in, data, jobs, emails, files | Built to `apps/api/dist/server.js`, run by systemd on EC2 |
| **Builder** | `apps/builder` | React + Vite | The staff web app where processes are built and tracked | Built to static files, served by nginx at `/` |
| **Runtime** | `apps/runtime` | Preact + Vite | The public form a patient opens from a link | Built to static files, served by nginx at `/f/` |
| **Admin portal** | `apps/admin` | React + Vite | The platform staff portal: organisations, audit | Built to static files, served by nginx on its **own** address |

**Static files**: the three frontends become plain HTML, CSS and JavaScript after `vite build`. They
need no server program of their own; any web server can hand them out. Only the API needs a program
running all the time.

### Why the admin portal needs its own address
The API refuses to start if `ADMIN_APP_URL` has the same origin as the builder
(`apps/api/src/config/env.ts`). The reason: the admin portal's sign-in cookie must never be sent to
the builder or to the public forms. Browsers keep cookies per **origin** (scheme + host + port), so two
different host names keep the cookies apart. That is why there are two addresses: `app.` and `admin.`. ✅

---

## What the API needs to run in production

The API checks its settings when it starts (`apps/api/src/config/env.ts`). With `NODE_ENV=production`
it **refuses to start** unless all of these hold. This list shaped the whole deployment. ✅

| Requirement | What it means | How we met it |
| --- | --- | --- |
| `DATABASE_URL` | Where the database is | RDS, as the restricted user `efb_app` |
| The database user must not bypass row-level security | The API checks this at startup (`platform/database-role.ts`) | `efb_app`: not superuser, no BYPASSRLS, not table owner |
| `BETTER_AUTH_SECRET` (32+ characters) | Signs sessions, encrypts two-factor secrets | Copied from development, so existing two-factor setups keep working |
| `JOURNEY_LINK_KEYS` | Signs patient links | Generated on the server |
| `INTEGRATION_SECRET_KEYS` | Encrypts webhook secrets | Generated, plus the old development key so existing webhooks stay readable |
| `FILE_STORAGE=s3` with `S3_BUCKET`, `S3_REGION`, `S3_KMS_KEY_ID` | Patient files never on the server's disk | S3 bucket `flow-builder-one` with the KMS key `alias/aws/s3` |
| `SMTP_URL` pointing at a real mail server | Not localhost, not a private address | Office 365 (`smtp.office365.com:587`) |
| `MAIL_FROM` not `@localhost` | A real sender | `Mutual OK <Mutual.OK@moreyeahs.com>` |
| `ADMIN_APP_URL` on its own origin | See above | `https://admin.16-178-129-205.sslip.io` |
| `SMS_REGION=eu-west-2` *if* SMS is on | UK numbers stay in the UK | SMS left **off** (`SMS_PROVIDER=none`) because the account is in Sydney |
| One API per database | Each API also runs the job queue | Exactly one API runs against RDS |

---

## The database at a glance

- **PostgreSQL**, one schema per module: `identity`, `flows`, `delivery`, `journeys`, plus `drizzle`
  for the migration history. ✅
- **Row-level security (RLS)** on 41 tables. Every row belongs to an organisation, and the database
  itself refuses to show one organisation's rows to another. ✅
- **Three helper roles** made by the migrations: `app_tenant`, `app_system`, `app_runtime`. The login
  user `efb_app` is a member of `app_runtime`, which may *switch to* the other two. ✅
- **Triggers** stop anyone changing published versions and sealed documents. ✅
- At migration time: **65 tables, 26,044 rows, 61 migrations**, including 39 forms, 31 live processes,
  158 submissions, 24 sealed documents, 12 organisations and 42 users. ✅

---

## Where the project was before AWS

| Piece | Before (development) | After (AWS test deployment) |
| --- | --- | --- |
| Database | Neon (project "Easy Form Builder", branch `development`, London) | RDS PostgreSQL 18.7 in Sydney |
| Files | A folder on the laptop: `apps/api/data/files` | S3 bucket `flow-builder-one` |
| Secrets | `apps/api/.env` on the laptop | SSM Parameter Store `/mutualok/*` |
| API | `npm run dev:api` on the laptop | systemd service on EC2 |
| Frontends | Vite dev servers on ports 5173, 5174 and 5176 | Built files served by nginx |
| Email | Office 365 | Office 365 (unchanged) |

---

## The analysis that came first

Before any deployment, a feasibility report was written as a Claude Doc: "AWS Deployment Feasibility &
Infrastructure Analysis Report". Its conclusions:

- The app can be deployed **without code changes**. ✅
- It is **PARTIALLY FREE**: static files cost almost nothing, but the always-on API server and the
  database cost money. ✅
- All **three frontends are needed**, and they cost about $0 to host. ✅
- **Real patient data is blocked by the project's own gates** (`docs/BEFORE_PRODUCTION.md`), whatever
  the budget. ✅
