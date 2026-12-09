# 07: Errors and Debugging

Every problem met during the deployment, in order. Format: **symptom → cause → how it was found → fix
→ lesson.**

---

## E1. London region unavailable
- **Symptom:** "Region Europe (London) unavailable. Your project is assigned to Asia Pacific (Sydney)
  ap-southeast-2 … upgrade your plan first." The region selector was also missing from the console. ✅
- **Cause:** the AWS Free plan assigns a project to one region.
- **Found by:** changing the region directly in the address bar
  (`https://eu-west-2.console.aws.amazon.com/rds/home?region=eu-west-2`), which produced the popup.
- **Fix/decision:** stay in Sydney for testing. London needs the paid plan.
- **Lesson:** decide the region first, and check it **before** creating resources. The first buckets
  were made in Sydney before anyone noticed.

## E2. Express Aurora database would not work
- **Symptom:** the "express configuration" screen showed **Authentication: IAM only (not modifiable)**,
  **Network access: Internet Access Gateway**, **$0.20/ACU-hour**. ✅
- **Cause:** that option creates Aurora Serverless with IAM database authentication.
- **Found by:** searching the code. The API connects with a password in `DATABASE_URL` (`env.ts`, line
  37) and has no IAM-token code (`rds-signer` / `generateAuthToken`: none found).
- **Fix:** cancel, and use RDS for PostgreSQL ("Easy create").
- **Lesson:** read every row of a "quick create" summary, especially the settings marked *not
  modifiable later*.

## E3. "Which PostgreSQL version?" (17 vs 18)
- **Question:** you had picked 17.x. Would it work? ✅
- **Investigation:** Neon was **18.7**. A grep of the migrations for 18-only features (`uuidv7`,
  virtual generated columns, `NOT ENFORCED`, `RETURNING OLD` …) found none.
- **Decision:** use 18 anyway. A dump from 18 into 17 is not supported (a newer dump into an older
  server), and all testing had been on 18.
- **Lesson:** match the source's major version when migrating data.

## E4. No tools on the laptop (`aws`, `pg_dump`)
- **Symptom:** `aws: command not found`, `pg_dump: command not found`. Downloading PostgreSQL tools was
  blocked pending your approval. ✅
- **Fix:** do the database work **on the EC2 server**. RDS is private, so the laptop couldn't reach it
  anyway.
- **Lesson:** run data-moving tools where the network allows: inside the VPC.

## E5. t4g (ARM) instance types not offered
- **Symptom:** only t3.micro, t3.small, t8i.*, c7i-flex.large and m7i-flex.large were listed as "Free
  tier eligible". ✅
- **Cause:** the AMI architecture was x86, and the free-plan list for your account showed x86 types.
- **Fix:** t3.small (2 GiB), x86 AMI, CPU credits **Standard**.
- **Lesson:** architecture (x86 vs ARM) must match between the AMI and the instance type, and any
  binaries you download (`linux-x64` for Node).

## E6. Node: `libatomic.so.1: cannot open shared object file` ✅
- **Cause:** the official Node binary needs the `libatomic` library, which Amazon Linux 2023 doesn't
  install by default.
- **Fix:** `sudo dnf -y install libatomic`.
- **Lesson:** "error while loading shared libraries: X.so" means install the package that provides X.
  On Amazon Linux, `dnf provides '*/libatomic.so.1'` finds it.

## E7. `pg_dump: error: missing "=" after "psql" in connection info string` ✅
- **Cause:** Neon's **Copy snippet** copied a whole command, `psql 'postgresql://…'`, not just the URL.
  `pg_dump` tried to parse `psql` as part of a connection string.
- **Fix:** strip `psql ` and the quotes automatically (`${NEON_URL#psql }` …), and check that the value
  starts with `postgresql://` before using it.
- **Lesson:** **validate input** before acting on it. Look at what a "copy" button actually copies.

## E8. Role already exists → password mismatch → login failed ✅
- **Symptom:** `ERROR: role "app_tenant" already exists`, `ERROR: role "efb_app" already exists`, then
  later `password authentication failed for user "efb_app"`.
- **Cause:**
  1. Step 2 had been run once already.
  2. The re-run generated a **new** random password.
  3. `CREATE ROLE` failed, so the role kept the old password.
  4. The `aws ssm put-parameter` lines still ran (they weren't chained with `&&`) and saved the **new**
     one.
- **Found by:** the login test with the stored URL, a test designed for exactly this.
- **Fix:** `ALTER ROLE efb_app PASSWORD :'pw'` with a fresh value, save the same value, test again →
  `efb_app|t|t`.
- **Lesson:** creation steps are not **idempotent** (safe to repeat). Read the output before
  re-running, and chain dependent steps with `&&`, so a failure stops the rest.

## E9. `permission denied to alter role … Only roles with the SUPERUSER attribute may change the SUPERUSER attribute` ✅
- **Cause:** the fix used `ALTER ROLE efb_app WITH LOGIN NOSUPERUSER NOBYPASSRLS PASSWORD …`. On RDS,
  `postgres` is **not a true superuser** (it is `rds_superuser`). It may not even *mention* the
  SUPERUSER attribute, not even to keep it off.
- **Fix:** change only the password (`ALTER ROLE efb_app PASSWORD …`), then check the flags separately
  (`f|f|t`).
- **Lesson:** managed databases restrict superuser powers. Change only what you need.

## E10. `read` swallowed the next line → the "dump" was of the empty RDS database ✅
- **Symptoms:**
  - `NOT a connection string - copy again`
  - `FATAL: database "read -rsp Neon connection string:  NEON_URL; echo" does not exist`
  - a dump file of **1.1K**
  - `errors: 0`
  - then `ERROR: schema "delivery" does not exist`
- **Cause:**
  1. The whole block was pasted at once. `read` took the **next pasted line** as its answer, so
     `NEON_URL` held a command.
  2. Running the lines again by hand, `NEON_URL` was empty or invalid. `pg_dump -d ""` fell back to the
     `PG*` variables, which pointed at **RDS**, and dumped the **empty** RDS database.
  3. Restoring an empty dump "succeeded" with 0 errors, and the next step found no schemas.
- **Found by:** the file size (1.1K for a 30 MB database) and the missing schema.
- **Fix:** paste the `read` line **alone**; guard `pg_dump` behind the `case` format check; print the
  dump size **and** the number of `TABLE DATA` entries (65) before restoring.
- **Lessons:** commands that read input must be pasted separately. "0 errors" doesn't mean "correct":
  check sizes and counts.

## E11. (Prevented) RDS TLS settings would break the Neon connection
- **Cause found in advance:** `PGSSLROOTCERT` pointed at the **RDS** CA bundle. libpq applies a root
  certificate file even with `sslmode=require`, so Neon's certificate (from another CA) would fail
  verification. `PGHOST` and the others could also leak in.
- **Fix:** `env -u PGHOST -u PGPORT -u PGUSER -u PGPASSWORD -u PGSSLMODE -u PGSSLROOTCERT pg_dump …`.
- **Lesson:** environment variables are invisible, global inputs. When one shell talks to two servers,
  isolate them.

## E12. SMTP: `@` in the password, then `501 5.1.5 Recipient address reserved by RFC 2606` ✅
- **Part 1:** the Office 365 password contains `@`. In `smtp://user:pass@host`, an unencoded `@` is
  ambiguous. **Fix:** write it as `%40` in Parameter Store. ("Connected and signed in" then
  confirmed the login.)
- **Part 2:** the test used `you@example.com` literally. `example.com` is reserved for documentation,
  and Office 365 refused it. **Fix:** a real address → "✓ Sent".
- **Lesson:** URL-encode credentials inside URLs. Replace placeholders in examples.

## E13. CloudShell: "Unable to create the environment. Your account verification is in progress." ✅
- **Cause:** account-level service verification. The account was 9 days old and identity-verified,
  yet some services were still locked (probably tied to the Free plan "project" account).
- **Fix:** open an AWS Support case (Account and billing, free); run commands on the EC2 server instead.
- **Lesson:** "verified" in one place doesn't mean every service is unlocked.

## E14. `CreateDistribution … AccessDenied: Your account must be verified before you can add new CloudFront resources.` ✅
- **Cause:** the same verification. The console *form* opened, but creation was refused.
- **State after:** steps 1–3 had created an OAC, 2 header policies and a function (free). No bucket
  policy or firewall changes.
- **Fix:** remove the temporary IAM policy (❓ confirm); switch to sslip.io + Let's Encrypt.
- **Lesson:** only a real create proves permission. Write scripts with `set -euo pipefail`, so they
  stop at the first failure and you know exactly where they stopped.

## E15. "files: 30" instead of 55 ✅
- **Cause:** the count ran **while the console upload was still going**.
- **Fix:** none needed. Recount after "Succeeded" → 55 (4 / 40 / 11).
- **Lesson:** wait for long operations to finish before verifying. Browser uploads stop if the tab is
  closed.

## E16. Harmless messages (no action needed) ✅
| Message | Why it is harmless |
| --- | --- |
| `nginx: [warn] conflicting server name "_" on 0.0.0.0:80, ignored` | Amazon Linux's default nginx site also uses `_`. Our `default_server` wins |
| `aws: [ERROR]: [Errno 32] Broken pipe` | `head -1` closed the pipe after the first line while `aws` was still printing |
| `CryptographyDeprecationWarning: DSA is deprecated` | A library warning inside certbot |
| `Python 3.9 support will be dropped in the next planned release of Certbot` | A future problem. Rebuild the venv with Python 3.11 before upgrading certbot |
| `npm warn deprecated @esbuild-kit/…` | Old development-tool packages, not shipped |
| `npm notice New major version of npm available` | Information only. Don't upgrade casually on a server |

## E17. Sign-in: organisation code 404, then "Invalid password" ×3 ✅
- **From the log:** `/api/sign-in/organisations/:code` → 404 (mistyped), then 200. Three `WARN
  [Better Auth]: Invalid password`, then 200, then the two-factor 200.
- **Cause:** typing mistakes. The accounts are the **same** as development, because they were copied.
- **Lesson:** read logs as a story, with timestamps. Repeated failures can trigger rate limits, so wait
  a minute.

## E18. Strangers hitting the server ✅
- **From the log:** `POST (no route)` from `68.183.9.16` → 404.
- **Cause:** automated scanners probe every public IP within minutes.
- **Lesson:** this is normal. Unknown host names get `444` from nginx; unknown paths get 404. Keep
  software patched and expose only what's needed.

---

## How the debugging was done: the method
1. **Read the exact error text.** It usually names the cause (E6, E9, E14).
2. **Ask "what changed?"** (E8: a re-run; E10: the paste style).
3. **Check sizes and counts**, not just "success" (E10: 1.1K; E15: 30 vs 55).
4. **Test the smallest thing directly:** a TCP connection to 5432, a login with the stored URL, one
   object upload, one email.
5. **Look at the code** to know what the app expects (E2: password login; E3: no PG18 features).
6. **Keep a safe state:** backups first, so no mistake was ever fatal.
7. **Write down the fix and the lesson.** This file.
