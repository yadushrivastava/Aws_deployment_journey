# Runbook: Deploying Mutual OK on AWS (single server)

A checklist version of what was done on 9 December 2026. Exact commands with explanations are in
[05-Commands-and-Scripts](../05-Commands-and-Scripts/README.md). This page tells you **the order** and
**what to check** at each step.

**Fill these in first** (the values used this time are shown):
| Name | This time | Next time |
| --- | --- | --- |
| `REGION` | `ap-southeast-2` | e.g. `eu-west-2` (London, paid plan) |
| `BUCKET` (uploads) | `flow-builder-one` | |
| `DB_ID` | `mutualok-db` | |
| `SERVER` | `mutualok-api` (t3.small) | |
| `IP` | `16.178.129.205` | |
| `APP_HOST` / `ADMIN_HOST` | `app.16-178-129-205.sslip.io` / `admin.…` | your own domain |
| Parameter path | `/mutualok/` | |

> Legend: ✅ done exactly this way on 9 Dec · 📝 a variant that was not run (needs testing)

---

## Phase A: Decide before clicking (10 min)
- [ ] **Region** chosen, and the account/plan allows it (E1).
- [ ] Account can use **every** service needed: open CloudShell and try a CloudFront create *before*
      relying on them (E13, E14).
- [ ] Domain decided (own domain → ACM/CloudFront possible; otherwise sslip.io).
- [ ] Budget alert created.
- [ ] Data source known (Neon branch, or a fresh empty database).

## Phase B: Back up the source ✅
- [ ] Row counts saved per table (the `row-counts-before-migration.txt` approach).
- [ ] Uploaded files copied locally.
- [ ] A Neon backup branch (or snapshot) made.

## Phase C: AWS resources (console) ✅
1. [ ] **S3 bucket** for uploads: Block Public Access **on**, SSE-KMS default encryption.
2. [ ] **RDS PostgreSQL**, matching the source's major version (E3). Not the IAM-only "express" option
       (E2). Turn on **deletion protection**.
3. [ ] **IAM role** for the server, with the inline policy from
       [03-AWS-Infrastructure](../03-AWS-Infrastructure/README.md) (one bucket, one parameter path,
       KMS via S3/SSM) plus `AmazonSSMManagedInstanceCore`.
4. [ ] **EC2** instance, x86 or ARM consistently (E5), 2 GiB+ RAM, 20 GiB gp3, the role attached;
       security group with 80 and 443 open (22 optional, My IP).
5. [ ] **Elastic IP** associated.
6. [ ] RDS security group: allow 5432 **from the server's security group only**.
- **Check:** RDS is "Available"; the instance has passed 2/2 status checks.

## Phase D: Server base ✅ ([01-server-setup.md](../05-Commands-and-Scripts/01-server-setup.md))
- [ ] Connect with **Session Manager**.
- [ ] `dnf update`, tools, **swap file**, `libatomic` (E6).
- [ ] Node (the version the project uses; `linux-x64` or `linux-arm64` to match).
- [ ] PostgreSQL client of the **same major version** as the database.
- [ ] Deploy key → GitHub (read-only), then `git clone` into `/srv/mutualok/app`.
- **Check:** the one-shot status block prints Node, swap, "DB reachable", the role ARN, "S3 OK" and the
  commit.

## Phase E: Database ✅ ([02-database-migration.md](../05-Commands-and-Scripts/02-database-migration.md))
- [ ] Download the RDS CA bundle to `/etc/mutualok/rds-ca.pem`; connect with `sslmode=verify-full`.
- [ ] Create the database, the three no-login roles, and `efb_app` (random password, saved straight
      into Parameter Store). Run **once**; chain with `&&` (E8). Don't mention SUPERUSER on RDS (E9).
- [ ] **Test the login with the stored URL**, expecting `efb_app|t|t`.
- [ ] Paste the `read` line **alone** (E10). Dump the source with `env -u PG…` (E11), using
      `pg_dump -Fc`.
- [ ] **Check the dump**: size in MB, not KB; the number of `TABLE DATA` entries.
- [ ] `pg_restore --no-owner`, excluding DEFAULT ACL entries; then recreate the default privileges.
- [ ] **Compare counts:** tables, rows and RLS tables must equal the source (65 / 26,044 / 41 this
      time).

## Phase F: Secrets and the API ✅ ([03-secrets-build-and-services.md](../05-Commands-and-Scripts/03-secrets-build-and-services.md))
- [ ] `putsecret` for each secret. Keep the secrets that existing data depends on
      (`BETTER_AUTH_SECRET`); generate new ones for the rest. URL-encode `@` in SMTP (E12).
- [ ] `/etc/mutualok/api.env` with the non-secret settings.
- [ ] `npm ci && npm run build -w @flow/api`.
- [ ] Migration check: `node dist/migrate.js` as the owner (expect ✓ and nothing applied for copied
      data).
- [ ] **Jobs check:** look at queued jobs **before** starting (reminders and emails will fire).
- [ ] Install the secrets loader and the two systemd units; `systemctl enable --now`.
- **Check:** `systemctl is-active mutualok-api` → `active`; `curl -s 127.0.0.1:4000/api/health` → ok;
  the test email arrives.

## Phase G: Web and HTTPS ✅ ([04-nginx-https-and-publishing.md](../05-Commands-and-Scripts/04-nginx-https-and-publishing.md))
- [ ] Build the three frontends.
- [ ] certbot in a venv; temporary port-80 site; `certbot certonly --webroot` for both hosts.
- [ ] nginx snippets plus the full site config; `nginx -t`.
- [ ] Renewal timer enabled.
- [ ] Real addresses into `api.env`, plus `TRUST_PROXY=1`.
- [ ] Publish via `web.new` → swap, delete `*.map` and `.vite/`, reload nginx, restart the API.
- **Check:** the final curl block (200 / ok / 200 / 200 / 404, headers present).

## Phase H: Prove it in a browser ✅/❓
- [ ] Sign in, including two-factor ✅
- [ ] Open a process, preview an uploaded file ❓
- [ ] Send a journey link and open it from the email ❓
- [ ] Admin sign-in ❓

## Phase I: Clean up and harden
- [ ] Remove any temporary IAM policies ❓
- [ ] Remove the port 22 rule if not needed.
- [ ] Turn on RDS deletion protection ❓
- [ ] Monitoring and alerts (see [before-real-users.md](before-real-users.md)).
- [ ] Record what you did in this journal.

---

## Shipping a new version of the code 📝 (not yet done on this server; derived from the same commands)
```bash
cd /srv/mutualok/app
git pull                                     # get the new commit
git log -1 --oneline                         # confirm which commit you're deploying
npm ci
npm run build -w @flow/api
npm run build -w @flow/builder && npm run build -w @flow/runtime && npm run build -w @flow/admin
# If the release has new migrations: run them first, as the owner (see 03-secrets-build-and-services.md)
cd apps/api && DATABASE_URL_DIRECT="$(aws ssm get-parameter --name /mutualok/DATABASE_URL_DIRECT --with-decryption --query Parameter.Value --output text)" \
  NODE_EXTRA_CA_CERTS=/etc/mutualok/rds-ca.pem node dist/migrate.js && cd ../..
# Then publish exactly as in "Publishing the frontends (with a rollback copy)", which also restarts the API
```
Then run the final curl block. ⚠️ Read the project's release notes and `CLAUDE.md` rules first:
migrations are forward-only, and in-flight journeys must survive the deploy.

**Rollback (frontends):** swap `web.old` back (see 04). **Rollback (API):** `git checkout <previous
commit>`, rebuild, restart. A migration can't be rolled back, so take an RDS snapshot before migrating.
