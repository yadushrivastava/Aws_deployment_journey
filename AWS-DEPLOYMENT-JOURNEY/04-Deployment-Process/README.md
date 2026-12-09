# 04: The Deployment Journey, Step by Step

This is the story in the order it happened. Each step says **what** you did, **why**, and **what it
gave you**. The exact commands and their explanations are in
[05-Commands-and-Scripts](../05-Commands-and-Scripts/README.md).

```mermaid
flowchart TD
    P0["Phase 0<br/>Analysis and plan"] --> P1["Phase 1<br/>Account and region"]
    P1 --> P2["Phase 2<br/>S3 buckets"]
    P2 --> P3["Phase 3<br/>RDS database"]
    P3 --> P4["Phase 4<br/>Backups of the old data"]
    P4 --> P5["Phase 5<br/>IAM role, EC2, IP, firewalls"]
    P5 --> P6["Phase 6<br/>Prepare the server"]
    P6 --> P7["Phase 7<br/>Copy the database"]
    P7 --> P8["Phase 8<br/>Secrets, build, migration check"]
    P8 --> P9["Phase 9<br/>Background jobs check"]
    P9 --> P10["Phase 10<br/>CloudFront attempt (blocked)"]
    P10 --> P11["Phase 11<br/>nginx, systemd, start the API"]
    P11 --> P12["Phase 12<br/>Upload files, build frontends"]
    P12 --> P13["Phase 13<br/>sslip.io + Let's Encrypt HTTPS"]
    P13 --> P14["Phase 14<br/>Browser test"]
```

---

## Phase 0: Analysis and plan (before 9 December)

**What:** Read the project (code, `env.ts`, the docs) and wrote the "AWS Deployment Feasibility &
Infrastructure Analysis Report".

**Why:** You cannot choose a server size, a database or a security setup without knowing what the
app needs. For example, the API refuses to start in production without S3, a real mail server, and a
database login that cannot bypass row-level security.

**Result:**
- **"PARTIALLY FREE"**: the frontends are nearly free, the API server and database are not.
- About **$36 a month** for the recommended setup in London.
- All three frontends are needed.
- Real patient data stays blocked by the project's own checklist.

**Rule we agreed:** you would say when to deploy. Until then the answers were instructions only.

---

## Phase 1: Account and region

**What happened:**
1. The console showed **Sydney**. Switching to London failed: *"Your project is assigned to Asia Pacific
   (Sydney) ap-southeast-2 … upgrade your plan first."* ✅
2. Two options came up: upgrade to the paid plan (London, SMS, no 6-month limit) or stay free in
   Sydney. **You chose to stay on the free account in Sydney for testing.** ✅

**Why it matters:** a region is a separate group of AWS data centres. Data stays where you put it, and
resources cannot be moved between regions. Testing in Sydney means rebuilding in London later.

**Lesson:** check the region selector before creating *anything*. Your first S3 buckets were created
in Sydney before we noticed. That turned out fine only because Sydney became the decision.

---

## Phase 2: S3 buckets ✅

| Bucket | Purpose |
| --- | --- |
| `flow-builder-one` | Uploaded files (documents, images, patients' journey files) |
| `mutualok-web-1` | Website files for CloudFront (unused after the plan changed) |

**Why two buckets:** different access rules. Uploaded files are private to the API. Website files
were going to be readable by CloudFront only. Keeping them apart means one bucket policy can never
open the other's contents by accident.

Recommended settings for `flow-builder-one`: Block Public Access on, default encryption SSE-KMS with
`aws/s3` and Bucket Key, versioning on, HTTPS-only bucket policy. (Whether all were set: ❓.)

---

## Phase 3: The RDS database

**What happened, in order:**
1. **"Aurora and RDS"**: the console renamed the service, which caused confusion. It is one console
   with two engines: *Aurora PostgreSQL* and plain *RDS for PostgreSQL*. ✅
2. **Aurora vs RDS:** Aurora works with the app but costs about 3× more here (about $55+ against about
   $16 a month). The API checks for jobs every second, so Aurora Serverless never gets to pause.
   **Decision: RDS for PostgreSQL.** ✅
3. **The express-configuration trap:** the "express" form was Aurora Serverless with **IAM-only
   authentication** (not changeable), internet access, and $0.20 per ACU-hour. The app logs in with a
   password, so **cancelled**. ✅
4. **Easy create** with PostgreSQL. It showed safe defaults: not public, encrypted, Single-AZ, backups
   on. It had no option to create a custom security group or turn on deletion protection. Both can be
   changed after creation. ✅
5. **Version:** you asked whether 17.x was OK. We checked the migrations for PostgreSQL 18-only
   features and found none. But the old database (Neon) was **18.7**, and restoring a dump into an
   *older* major version is not supported. **Decision: 18.** The database is now **18.7**, an exact
   match. ✅

**Result:** `mutualok-db.cxosysg827qu.ap-southeast-2.rds.amazonaws.com`, private, PostgreSQL 18.7. ✅

---

## Phase 4: Backing up the old data (safety first)

**Why:** you asked to keep every existing form and process. A migration is the moment when data is
most at risk, so take copies first.

| Backup | Where | Status |
| --- | --- | --- |
| Inventory: row counts of all 65 tables (26,043 rows), database size (30 MB), roles, version | `backups\2026-12-09\row-counts-before-migration.txt` | ✅ |
| The 55 uploaded files (5.3 MB) from `apps/api/data/files` | `backups\2026-12-09\files\` | ✅ |
| Neon backup branch `backup-2026-12-09` from `development` | Neon | ❓ (you were walking through it) |
| A full `pg_dump` file | On the EC2 server: `~/backup/mutualok-2026-12-09.dump` | ✅ (Phase 7) |

**Finding the right Neon database:** the `.env` named endpoint `ep-shy-mouse-zazrrifs`. Of the
projects and branches in Neon, **Easy Form Builder → `development`** matched; `production` and
`DummyApp01` did not. Warning noted: never press **"Reset from parent"** on `development`, because it
would replace the app's data with `production`'s. ✅

**Why files needed their own backup:** the database stores only *references* to files. The files
themselves were in a laptop folder, and a database dump does not include them.

**Why no `pg_dump` on the laptop:** PostgreSQL tools were not installed, and downloading them was
blocked pending your approval. Then we noticed: **RDS is private, so the copy has to happen from the
EC2 server anyway.** We moved the dump there.

---

## Phase 5: IAM role, EC2 server, fixed IP, firewalls

**Order matters:** the role first, because the server is launched *with* it.

1. **IAM role `mutualok-api-role`** for EC2, with `AmazonSSMManagedInstanceCore` (the browser terminal)
   and an inline policy for the uploads bucket, the `/mutualok/*` secrets, and KMS through S3/SSM.
   - **Why:** the server gets short-lived credentials automatically; no access keys are stored anywhere.
2. **Launch the server:** Amazon Linux 2023, **t3.small** (x86), 20 GiB gp3, security group
   `mutualok-api-sg` (SSH from your IP; HTTP and HTTPS from anywhere), IMDSv2 with hop limit 2,
   **Standard** CPU credits.
   - **Why t3.small:** t3.micro (1 GiB) is too small to build the app and run the form-engine workers;
     c7i/m7i-flex cost $80+ a month. `Standard` credits avoid the extra charges of t3's default
     "Unlimited" mode.
3. **Elastic IP `16.178.129.205`**, associated with the server. ✅
   - **Why:** without it, the public IP changes on every stop and start.
4. **Database firewall `mutualok-db-sg`:** PostgreSQL 5432 only from `mutualok-api-sg`. Then RDS →
   Modify → swap the `default` group for `mutualok-db-sg`.
   - **Why:** only the API server may talk to the database.

---

## Phase 6: Preparing the server ✅

Done in **Session Manager** (EC2 → Connect → Session Manager), switching to `ec2-user`:

| Step | Why |
| --- | --- |
| `dnf update`; install `git`, `nginx`, `tar`, `xz` | Current security patches and the tools needed |
| 2 GiB **swap** file | Spare memory on disk, so the build or a spike doesn't crash a 2 GiB server |
| **Node.js 26.13.0** from nodejs.org into `/opt/node` | The version pinned in `.nvmrc`; the npm version must be at least 11.20 |
| `libatomic` | **Error:** Node would not start without it. Fixed by installing it |
| PostgreSQL **18** client (`pg_dump` 18.7) | `pg_dump` must be the same version as the server or newer |
| Checks: database reachable, IAM role active, S3 readable | Prove the network, firewall and permissions before building on them |
| GitHub **deploy key** (read-only) + `git clone` into `/srv/mutualok/app` | The repo is private. A deploy key is per-repository and cannot push |

**Result:** Node v26.13.0, npm 11.21.3, swap 2 GiB, pg_dump 18.7, "DB reachable", role ARN
`…assumed-role/mutualok-api-role/…`, "S3 OK", commit `b637ebc`. ✅

---

## Phase 7: Copying the database from Neon to RDS ✅

This was the most delicate phase.

**The challenge:** a `pg_dump` file contains tables, data, permissions and policies, but **not roles or
role memberships**. Those are global to the PostgreSQL server, not part of one database. The data's
row-level security depends on `app_tenant`, `app_system` and `app_runtime`, so those had to exist on
RDS first, with exactly the same memberships as on Neon. We read the memberships from Neon first.

**Steps:**
1. Download the **RDS certificate bundle** and connect with `sslmode=verify-full`, so the connection
   is encrypted *and* the server's identity is checked.
2. `CREATE DATABASE mutualok`, then create the three roles and the two `GRANT … WITH INHERIT FALSE,
   SET TRUE` memberships.
3. Create `efb_app` with a random password and `GRANT app_runtime TO efb_app`. Save
   `DATABASE_URL` and `DATABASE_URL_DIRECT` straight to Parameter Store.
4. `pg_dump` from Neon (direct connection, owner role) into `~/backup/mutualok-2026-12-09.dump`.
5. `pg_restore --no-owner`, leaving out Neon's `DEFAULT ACL` entries (they name Neon-only roles).
6. Recreate the four **default privileges** for RDS, so tables added by future migrations get the right
   grants automatically.
7. **Verify:** row counts on RDS against the saved Neon counts.

**Errors along the way** (all in [07-Errors](../07-Errors-and-Debugging/README.md)):
- The Neon "Copy snippet" pasted a `psql '…'` command instead of a bare URL.
- Running the role step twice made a *new* password that did not match the role.
- `ALTER ROLE … NOSUPERUSER` is refused on RDS.
- `read` swallowed the next pasted line, so the first "dump" was of the *empty* RDS database (1.1 KB).
- Session variables pointing at RDS would have broken the Neon connection. Cleared with `env -u`.

**Result:**

| Check | Neon | RDS |
| --- | --- | --- |
| Tables | 65 | 65 ✅ |
| Rows | 26,043 (morning snapshot) | 26,044 ✅ (one new timeline event in between) |
| Tables with row-level security | 41 | 41 ✅ |
| Default privileges | 4 (owned by `neondb_owner`) | 4 (owned by `postgres`) ✅ |
| `efb_app` login test | | `efb_app\|t\|t` ✅ |

---

## Phase 8: Secrets, build and migration check ✅

1. **Secrets into Parameter Store:**
   - `BETTER_AUTH_SECRET` and `SMTP_URL` were copied from the laptop's `.env`, pasted invisibly with a
     small `putsecret` helper.
   - `JOURNEY_LINK_KEYS` and `INTEGRATION_SECRET_KEYS` were generated on the server.
   - **Why copy the auth secret instead of making a new one:** it encrypts the two-factor setup of the
     6 users who have it. A new secret would have locked them out.
2. **SMTP password fix:** the Office 365 password contains `@`. Inside a URL it must be written `%40`.
3. **Build:** `npm ci` (exact versions from the lock file), then `npm run build -w @flow/api`. Output
   in `apps/api/dist`.
4. **Migration check:** `node dist/migrate.js` printed ✓ for all four modules and applied nothing.
   This proved the app's own code can reach RDS over verified TLS, and that the migration history came
   across with the data.

`npm ci` reported **14 vulnerabilities (1 critical)**. Not fixed: it is on the list before real users.
`npm audit fix --force` was deliberately not run on the server.

---

## Phase 9: Checking background jobs before the first start ✅

**Why:** the moment the API starts, it runs queued jobs: emails, reminders, webhooks. Copied
development data could have sent real emails with links pointing to `localhost`.

**Found:** only **6 queued `send_reminder` jobs, due 11 December 2026**. Everything else was `done`
or `dead`.

**Decision:** let them run on AWS, where their links will point to the new address. **Don't run the
local API against Neon on 11 December**, or the same people get every reminder twice.

---

## Phase 10: The CloudFront attempt (blocked) ✅

1. **Web addresses:** option A (your own domain) or option B (free `*.cloudfront.net` addresses).
   **You chose B.**
2. A **CloudShell** script was prepared. CloudShell refused: *"Your account verification is in
   progress."*
3. The account was 9 days old and "Verified", so a support case was suggested.
4. The CloudFront console's *Create* form opened, so the script was rewritten to run **from the EC2
   server**, with a **temporary** IAM policy.
5. It created the OAC, header policies and function, then **`CreateDistribution` was denied**: *"Your
   account must be verified before you can add new CloudFront resources."*
6. You were told to **remove the temporary policy** (❓ confirm) and open a support case.

**Lesson:** a console form that *opens* does not prove the action is allowed. Only a real create
does. Accounts can also be partly verified: identity verified while some services stay locked.

---

## Phase 11: nginx, systemd, and starting the API ✅

| Block | What it did |
| --- | --- |
| A | Generated `ORIGIN_VERIFY`. nginx on port 80 passed requests to the API only with that secret header (meant for CloudFront) |
| B | System user `mutualok`; `/etc/mutualok/api.env`; the loader script; units `mutualok-secrets.service` and `mutualok-api.service` |
| C | Started nginx and the API: `active`, `{"status":"ok"}` with the secret, `403` without it |
| D | Uploaded a test object with SSE-KMS `alias/aws/s3`, then deleted it. Got the key ARN back |
| E | `test-mail.js`: signed in to Office 365. First `you@example.com` was refused (reserved address), then a real address: **✓ Sent** |

**Why a separate secrets service:** systemd reads `EnvironmentFile=` before starting the API. A
one-shot service that runs first writes `/run/mutualok/secrets.env`, which lives in memory only and is
readable by root only. The API then starts with those values. Nothing secret is stored on the disk.

---

## Phase 12: Uploaded files and frontend builds ✅

- **Files:** S3 console → `flow-builder-one` → Upload → **Add folder** `org`, with SSE-KMS / `aws/s3`
  / Bucket Key.
  - The first count showed **30**, because it ran *while the upload was still going*. It was then
    **55** (4 documents, 40 journey, 11 media).
  - The S3 names match the old folder layout exactly, so no database change was needed.
- **Builds:**
  - `npm run build` for `@flow/builder`, `@flow/runtime` and `@flow/admin`.
  - The runtime build checks its size budget: **82.2 KB of the 95 KB allowed**.

---

## Phase 13: sslip.io + Let's Encrypt HTTPS (option 2) ✅

You chose "option 2" over waiting for AWS Support.

1. **Names:** `app.16-178-129-205.sslip.io` and `admin.16-178-129-205.sslip.io` both resolve to the
   server.
2. **certbot** installed in a Python virtual environment at `/opt/certbot`.
3. **Temporary port-80 site** that serves `/.well-known/acme-challenge/` and redirects everything else.
4. **Certificate:** `certbot certonly --webroot` for both names. *"Successfully received
   certificate"*, expires **2027-03-09**.
5. **Full nginx setup:**
   - Two HTTPS sites (app and admin) with security headers.
   - A catch-all that drops unknown names.
   - Admin allows only `/api/admin/`.
   - `.mjs` and `.wasm` file types added.
6. **Automatic renewal:** `certbot-renew.timer`, twice a day; it renews only when due.
7. **API settings:** the real addresses replaced the placeholders, and `TRUST_PROXY` went from 2 to 1.
8. **Publish:**
   - The three `dist` folders copied into a fresh `/srv/mutualok/web.new`.
   - `.map` files deleted.
   - Swapped into place, keeping `web.old`.
   - nginx reloaded, the API restarted.
9. **Tests:** pages 200, API `ok`, admin's non-admin API 404, all five security headers, `.mjs` as
   JavaScript, 0 source maps. ✅

---

## Phase 14: Browser test ✅ (partly)

From the server log after you signed in:
- The organisation code was mistyped once (404), then found (200).
- **3 wrong passwords**, then the password accepted.
- **Two-factor accepted**. This proves the copied `BETTER_AUTH_SECRET` works.
- `/api/me` and `/api/flows` returned 200: your forms loaded.
- Your real IP was logged, so `TRUST_PROXY=1` is correct.
- A scanner (`68.183.9.16`) probed the server and got 404. This is normal internet background noise.

Not yet reported: opening an uploaded file, sending a journey link by email, signing in to the admin
portal. ❓

---

## Phase 15: Running it

- **Credits:** about $45–50 a month, so $140 lasts until around **early March 2027**. Set a budget alert
  and check weekly. Stop the server and database when not testing to stretch the credits.
- **URL lifetime:** as long as the Elastic IP is kept, sslip.io is up, and the server runs. The
  certificate renews itself.
- **CloudShell/CloudFront:** no need to wait. sslip.io is enough for testing. For real users, the next
  step is **your own domain** plus **London** on the **paid plan**, and the `BEFORE_PRODUCTION.md`
  checklist.
