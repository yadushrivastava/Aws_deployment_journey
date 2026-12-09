# 03: Secrets, Build, and the systemd Services

## Secrets into Parameter Store ✅
Copied from the laptop's `apps/api/.env`, pasted invisibly, **one `putsecret` line at a time**:
```bash
putsecret() { read -rsp "$1 (paste, then Enter): " V; echo; aws ssm put-parameter --name "/mutualok/$1" --type SecureString --overwrite --value "$V" >/dev/null && echo "$1 saved"; unset V; }
putsecret BETTER_AUTH_SECRET
putsecret SMTP_URL
```
Generated on the server:
```bash
BAS=$(aws ssm get-parameter --name /mutualok/BETTER_AUTH_SECRET --with-decryption --query Parameter.Value --output text)
aws ssm put-parameter --name /mutualok/JOURNEY_LINK_KEYS --type SecureString --overwrite \
  --value "1:$(openssl rand -hex 32)" >/dev/null && echo "JOURNEY_LINK_KEYS saved"
aws ssm put-parameter --name /mutualok/INTEGRATION_SECRET_KEYS --type SecureString --overwrite \
  --value "2:$(openssl rand -hex 32),1:development-only:${BAS}" >/dev/null && echo "INTEGRATION_SECRET_KEYS saved"
unset BAS
aws ssm get-parameters-by-path --path /mutualok/ --query 'Parameters[].Name' --output text
```
| Value | Why it has this shape |
| --- | --- |
| `JOURNEY_LINK_KEYS=1:<random>` | Format `<id>:<secret>`. The id lets keys be rotated later without breaking links |
| `INTEGRATION_SECRET_KEYS=2:<new>,1:development-only:<auth secret>` | Newest first. Key 2 encrypts new webhook secrets. Key 1 is the key development *derived* (`development-only:` + auth secret, from `env.ts`), kept so the 4 existing webhooks can still be decrypted |
| `--with-decryption` | Return the real value of a SecureString, not the encrypted blob |

Result: 6 names listed. `ORIGIN_VERIFY` was added later, making 7. ✅

## Building the API ✅
```bash
cd /srv/mutualok/app
npm ci
npm run build -w @flow/api
ls apps/api/dist
```
| Command | Meaning |
| --- | --- |
| `npm ci` | "Clean install": installs **exactly** the versions in `package-lock.json`, deleting any old `node_modules` first. Use it on servers and in CI (`npm install` may change versions) |
| `npm run build -w @flow/api` | Run the `build` script of **one workspace** (`-w`) of the monorepo. It runs `tsup`, which bundles TypeScript into JavaScript |
| `dist/` | `server.js`, `engine-worker.js`, `migrate.js`, `create-platform-owner.js`, `test-mail.js`, chunks, and the `migrations/` folder |

`npm ci` also printed **14 vulnerabilities (13 moderate, 1 critical)**. Not fixed yet; see the security
review. Don't run `npm audit fix --force` on a server: it may jump to incompatible major versions.

## Migration check ✅
```bash
cd /srv/mutualok/app/apps/api
DATABASE_URL_DIRECT="$(aws ssm get-parameter --name /mutualok/DATABASE_URL_DIRECT --with-decryption --query Parameter.Value --output text)" \
NODE_EXTRA_CA_CERTS=/etc/mutualok/rds-ca.pem node dist/migrate.js
```
| Part | Meaning |
| --- | --- |
| `VAR=… VAR2=… node …` | Variables for this one run only, gone afterwards |
| `NODE_EXTRA_CA_CERTS` | Node's own list of trusted certificate authorities doesn't include Amazon RDS's. This adds the bundle, so `sslmode=verify-full` succeeds |
| Output `✓ identity_migrations` … | Each module's history matches its files, so **nothing was applied**. Correct, because the data arrived with its history |

**Rule from the project:** migrations are a separate deploy step, run as the owner, never on every app
start.

## Background-jobs check ✅
```bash
dbq -Atc "select status||' | '||kind||' | '||count(*)||' | next due '||coalesce(min(available_at)::text,'-') from journeys.jobs group by status, kind order by 1"
```
Found `queued | send_reminder | 6 | next due 2026-12-11 …`. The rest were `done` or `dead`.

---

## The settings file: `/etc/mutualok/api.env` ✅ (current content)
```ini
NODE_ENV=production
HOST=127.0.0.1
PORT=4000
LOG_LEVEL=info
DATABASE_POOL_MAX=10
TRUST_PROXY=1
FILE_STORAGE=s3
S3_BUCKET=flow-builder-one
S3_REGION=ap-southeast-2
S3_KMS_KEY_ID=alias/aws/s3
SMS_PROVIDER=none
MAIL_FROM="Mutual OK <Mutual.OK@moreyeahs.com>"
NODE_EXTRA_CA_CERTS=/etc/mutualok/rds-ca.pem
AUTH_BASE_URL=https://app.16-178-129-205.sslip.io
CORS_ORIGINS=https://app.16-178-129-205.sslip.io
PUBLIC_BASE_URL=https://app.16-178-129-205.sslip.io
ADMIN_APP_URL=https://admin.16-178-129-205.sslip.io
```
| Setting | Why this value |
| --- | --- |
| `HOST=127.0.0.1` | The API listens **only inside the server**. Nobody can reach port 4000 from outside; everything goes through nginx |
| `TRUST_PROXY=1` | Exactly one proxy (nginx) is in front, so trust one `X-Forwarded-For` hop. It was 2 while CloudFront was planned (CloudFront + nginx) |
| `S3_KMS_KEY_ID=alias/aws/s3` | The AWS-managed key. The S3 test showed it resolves to the real key ARN |
| `MAIL_FROM="…"` | Quoted because of the spaces and `< >`. systemd removes the quotes |
| The `*_URL`s | Where browsers reach the app; used in emails, links and cookie/CORS checks |

The placeholders `https://app.pending.invalid` were swapped for the real addresses with `sed` once the
addresses existed. `.invalid` is a reserved top-level domain that can never resolve.

## The secrets loader: `/usr/local/bin/mutualok-load-secrets` ✅
```bash
#!/bin/bash
# Writes every /mutualok/* parameter to /run/mutualok/secrets.env (root only, memory only).
set -euo pipefail
umask 077
mkdir -p /run/mutualok
aws ssm get-parameters-by-path --region ap-southeast-2 --path /mutualok/ --with-decryption \
  --query 'Parameters[].[Name,Value]' --output text \
  | awk -F'\t' '{ n=$1; sub(/^.*\//, "", n); print n "=" $2 }' > /run/mutualok/secrets.env.new
mv /run/mutualok/secrets.env.new /run/mutualok/secrets.env
```
| Line | Meaning |
| --- | --- |
| `#!/bin/bash` | "Run this file with Bash" |
| `set -euo pipefail` | Stop on any error (`-e`), on an unset variable (`-u`), and if any part of a pipe fails |
| `umask 077` | Files created from here on are readable by the owner (root) only |
| `/run/…` | A **RAM-only** folder, emptied at every boot. Secrets never touch the disk |
| `--query 'Parameters[].[Name,Value]' --output text` | One line per parameter: `/mutualok/NAME<TAB>value` |
| `awk -F'\t' …` | Split on the tab, cut `/mutualok/` off the name, print `NAME=value` |
| write `.new`, then `mv` | An "atomic" swap: a reader never sees a half-written file |

## The two systemd units ✅
`/etc/systemd/system/mutualok-secrets.service`
```ini
[Unit]
Description=Mutual OK: load secrets from Parameter Store
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/mutualok-load-secrets
```
`/etc/systemd/system/mutualok-api.service`
```ini
[Unit]
Description=Mutual OK API
After=network-online.target mutualok-secrets.service
Wants=network-online.target
Requires=mutualok-secrets.service

[Service]
User=mutualok
Group=mutualok
WorkingDirectory=/srv/mutualok/app/apps/api
EnvironmentFile=/etc/mutualok/api.env
EnvironmentFile=/run/mutualok/secrets.env
ExecStart=/usr/local/bin/node dist/server.js
Restart=always
RestartSec=5
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
MemoryMax=1500M

[Install]
WantedBy=multi-user.target
```
| Directive | Meaning |
| --- | --- |
| `Type=oneshot` + `RemainAfterExit=yes` | Runs once and then counts as "active", so it isn't re-run until restarted on purpose |
| `After=` / `Requires=` | Start the loader first; if it fails, don't start the API |
| `User=mutualok` | Run as a system user with no login, no home and no sudo |
| `EnvironmentFile=` (twice) | Settings, then secrets, become environment variables of the process |
| `Restart=always`, `RestartSec=5` | If the API crashes, start it again after 5 seconds |
| `NoNewPrivileges=true` | The process can never gain more rights (no `sudo`, no setuid) |
| `ProtectSystem=strict` | The whole file system is **read-only** for the API. It needs no disk writes, because files go to S3 |
| `ProtectHome=true` | `/home` is invisible to it |
| `PrivateTmp=true` | Its own private `/tmp` |
| `MemoryMax=1500M` | A hard memory cap, so a leak can't take the whole server down |
| `WantedBy=multi-user.target` | Start at boot (once `enable`d) |

```bash
sudo useradd --system --no-create-home --shell /sbin/nologin mutualok
sudo systemctl daemon-reload
sudo systemctl enable --now nginx
sudo systemctl enable --now mutualok-api
systemctl is-active mutualok-api
sudo journalctl -u mutualok-api -n 25 --no-pager
systemctl show mutualok-api -p User -p ProtectSystem -p NoNewPrivileges -p MemoryMax -p Restart
```
| Command | Meaning |
| --- | --- |
| `useradd --system --no-create-home --shell /sbin/nologin` | A service account: nobody can log in as it |
| `daemon-reload` | Tell systemd to re-read unit files after you change them |
| `enable --now` | Start at boot (`enable`) **and** start right now (`--now`) |
| `journalctl -u NAME -n 25 --no-pager` | The last 25 log lines of that service, printed directly |
| `systemctl show -p …` | Print chosen properties. Confirmed `User=mutualok`, `ProtectSystem=strict` and the rest |

**After changing a secret:** `sudo systemctl restart mutualok-secrets mutualok-api`.

## Tests run through the service's environment ✅
**S3 with KMS:**
```bash
echo test > /tmp/kms-test.txt
aws s3api put-object --bucket flow-builder-one --key healthcheck/kms-test.txt --body /tmp/kms-test.txt \
  --server-side-encryption aws:kms --ssekms-key-id alias/aws/s3 --query SSEKMSKeyId --output text \
  && aws s3 rm s3://flow-builder-one/healthcheck/kms-test.txt
```
Printed the key ARN `…key/49d0da51-…`, then `delete:`. This proves the role's S3 **and** KMS-via-S3
permissions.

**Email:**
```bash
sudo systemd-run --quiet --wait --pipe --uid=mutualok \
  -p EnvironmentFile=/etc/mutualok/api.env -p EnvironmentFile=/run/mutualok/secrets.env \
  -p WorkingDirectory=/srv/mutualok/app/apps/api \
  /usr/local/bin/node dist/test-mail.js --to <your address>
```
| Part | Meaning |
| --- | --- |
| `systemd-run` | Run a one-off command **the way systemd would**: same user, same environment files. If it works here, it works in the service |
| `--wait --pipe` | Wait until it finishes and show its output in your terminal |
| `-p EnvironmentFile=…` | The same settings and secrets as the API |

Result: "✓ Connected and signed in … ✓ Sent". ✅

**Uploaded files check:**
```bash
echo "files: $(aws s3 ls s3://flow-builder-one/org/ --recursive | wc -l)"
aws s3 ls s3://flow-builder-one/org/ --recursive | awk '{print $4}' | awk -F/ '{print $3}' | sort | uniq -c
```
`awk '{print $4}'` takes the 4th column (the key). `awk -F/ '{print $3}'` takes the 3rd part of the
path (documents / journey / media). `sort | uniq -c` counts each. Result: 55 = 4 + 40 + 11. ✅
