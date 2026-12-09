# Troubleshooting Guide

Connect with **Session Manager** (EC2 → instance → Connect → Session Manager), then
`sudo su - ec2-user`. Work **from the outside in**: browser → nginx → API → database / S3 / mail.

## First 60 seconds: the status block
```bash
echo "--- services"; systemctl is-active nginx mutualok-secrets mutualok-api
echo "--- api local"; curl -s -m 5 127.0.0.1:4000/api/health; echo
echo "--- api public"; curl -s -m 5 https://app.16-178-129-205.sslip.io/api/health; echo
echo "--- listening"; sudo ss -ltnp | grep -E ':(80|443|4000)\b'
echo "--- disk"; df -h / | tail -1
echo "--- memory"; free -h | sed -n '1,3p'
echo "--- role"; aws sts get-caller-identity --query Arn --output text
echo "--- db"; timeout 5 bash -c '</dev/tcp/mutualok-db.cxosysg827qu.ap-southeast-2.rds.amazonaws.com/5432' && echo reachable || echo NOT reachable
```
Expect: `active active active`, `{"status":"ok"}` twice, ports 80/443 (nginx) and `127.0.0.1:4000`
(node), disk under 80%, the role ARN, `reachable`.

---

## Symptom → where to look
| Symptom | Likely cause | Check | Fix |
| --- | --- | --- | --- |
| Browser can't connect at all | Instance stopped; security group; Elastic IP not attached | EC2 console: state, SG rules 80/443, EIP | Start the instance / fix the rule |
| Certificate warning | Certificate expired; wrong host name | `sudo openssl x509 -enddate -noout -in /etc/letsencrypt/live/<host>/fullchain.pem` | `sudo certbot renew` then `sudo systemctl reload nginx` |
| **502 Bad Gateway** | nginx is fine but the API is down | `systemctl status mutualok-api` | See "API won't start" |
| **504 Gateway Timeout** | API hung or very slow (database?) | `journalctl -u mutualok-api -n 100` | Restart the API; check the DB |
| Blank page / JS fails to load | Files missing after publish; wrong MIME for `.mjs` | `ls /srv/mutualok/web/app`; `curl -sI <url>/<asset>.mjs` | Republish; roll back `web.old` |
| Deep link like `/processes/123` returns 404 | SPA fallback missing | nginx `try_files $uri /index.html` | Fix the config, `nginx -t`, reload |
| Sign-in loops or cookies don't stick | Wrong origin/URL settings in `api.env`; `TRUST_PROXY` missing | `grep -E 'ORIGIN|URL|TRUST' /etc/mutualok/api.env` | Correct, restart the API |
| "Too many requests" | Rate limit after repeated failures (E17) | Logs | Wait a minute |
| File preview/upload fails | IAM policy, bucket name, KMS | `aws s3 ls s3://flow-builder-one/` from the server; logs | Fix the policy/bucket env var |
| Emails don't arrive | SMTP password changed; recipient rejected; queue | Logs (`journalctl … \| grep -i mail`); `node dist/test-mail.js` | Update `SMTP_URL` with `putsecret`, restart |
| Admin site: `/api/...` returns 404 | **By design**: admin only reaches `/api/admin/` | — | Not a bug |
| Weird `POST (no route)` in logs | Internet scanners (E18) | — | Ignore |

## The API won't start
```bash
systemctl status mutualok-api --no-pager
journalctl -u mutualok-api -n 80 --no-pager        # last 80 lines
journalctl -u mutualok-secrets -n 30 --no-pager    # did the secrets load?
sudo ls -l /run/mutualok/                           # secrets.env should exist, owned by root, mode 600
```
| Log says | Meaning | Fix |
| --- | --- | --- |
| A config error from `env.ts` (missing/invalid variable) | The production checks refused to start | Add the missing setting to `api.env` or Parameter Store; restart **both** units |
| Something about the **database role** (`assertDatabaseRole`) | The API is connecting as a superuser/owner/BYPASSRLS role | `DATABASE_URL` must use `efb_app` |
| `password authentication failed` | Stored password ≠ database password (E8) | `ALTER ROLE efb_app PASSWORD …` and save the same value |
| `self signed certificate in certificate chain` / `unable to get local issuer` | Node doesn't trust the RDS CA | `NODE_EXTRA_CA_CERTS=/etc/mutualok/rds-ca.pem` in the unit/env |
| `ECONNREFUSED` / timeout to the DB | RDS stopped, or SG rule missing | Start RDS; check its SG allows the server's SG |
| `EADDRINUSE :4000` | Another copy is running | `sudo ss -ltnp \| grep 4000`, stop the stray process |
| Killed / out of memory | Memory cap or 2 GiB RAM | `journalctl -k \| grep -i oom`; check swap is on |

After a secret changes: `sudo systemctl restart mutualok-secrets mutualok-api`. The loader only reads
Parameter Store when it starts.

## nginx
```bash
sudo nginx -t                                 # test the config BEFORE reloading
sudo systemctl reload nginx                   # apply without dropping connections
sudo tail -n 50 /var/log/nginx/error.log
sudo tail -n 50 /var/log/nginx/access.log
```

## Database
```bash
dbq -c 'select now()'                                                  # can I connect as the owner?
dbq -Atc "select rolsuper, rolbypassrls, rolcanlogin from pg_roles where rolname='efb_app'"   # f|f|t
dbq -Atc "select count(*) from pg_stat_activity"                        # connections in use
```
RDS console: **Monitoring** (CPU, free storage, connections) and **Logs & events**.

## Certificates
```bash
systemctl list-timers certbot-renew.timer     # when renewal runs next
sudo certbot renew --dry-run                  # rehearse renewal without changing anything
```
Renewal needs **port 80 open** and the `/.well-known/acme-challenge/` location in nginx.

## Disk and memory
```bash
df -h                                    # disk
sudo du -sh /var/log/* | sort -h | tail  # what's big in the logs
sudo journalctl --vacuum-time=14d        # trim old journal logs (safe)
free -h; swapon --show                   # memory and swap
```

## AWS permissions
```bash
aws sts get-caller-identity              # is the role attached?
aws ssm get-parameters-by-path --path /mutualok/ --query 'Parameters[].Name'   # names only, no values
```
`AccessDenied` → read the message: it names the **action** and the **resource**. Compare them with the
role's policy.

## Rollback options
| What broke | Roll back by |
| --- | --- |
| Frontend publish | `sudo mv /srv/mutualok/web /srv/mutualok/web.bad && sudo mv /srv/mutualok/web.old /srv/mutualok/web` |
| API code | `git checkout <previous commit>`, rebuild, `sudo systemctl restart mutualok-api` |
| nginx config | Restore your copy of the file, `nginx -t`, reload |
| A setting in `api.env` | Edit it back, restart the API |
| Database data | RDS → **Restore to point in time** (makes a *new* instance; then point `DATABASE_URL` at it) |
| Everything | The Neon backup branch and the local backup in `backups/2026-12-09/` |

## When stuck
1. Copy the **exact** error line.
2. Ask: what changed since it last worked?
3. Test the smallest piece directly (curl one URL, one DB query, one `aws` call).
4. Write the answer into [07-Errors-and-Debugging](../07-Errors-and-Debugging/README.md) as E19, E20, …
