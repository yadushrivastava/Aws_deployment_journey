# Security Review

**Scope:** the test deployment as of 9 December 2026. **Verdict:** a solid base for *testing with
made-up data*. **Not ready for real patients.** See the risks below and the project's own
`docs/BEFORE_PRODUCTION.md`.

## What protects it, layer by layer

### 1. Identity and access (IAM) ✅
- **No AWS access keys anywhere.** The server uses an **IAM role**, with temporary credentials from the
  instance metadata service (IMDSv2 📝).
- The role's permissions are narrow:
  - S3 objects in **one** bucket
  - parameters under **`/mutualok/*`** only (read, plus `PutParameter`)
  - KMS only **through** S3 and SSM
  - Session Manager (the AWS-managed policy)
- ❓ **Check:** the temporary `mutualok-TEMP-cloudfront-setup` policy must be removed. While present, the
  server could create CloudFront resources and **edit security groups**.
- **Your own console login:** if you use the root account day to day, consider an IAM Identity Center or
  IAM admin user with MFA instead. ❓ (not discussed)

### 2. Server access ✅
- **Session Manager** is the way in. No SSH needed; access goes through your AWS login, and sessions can
  be logged.
- SSH port 22 is open only to "My IP" 📝, with the key `mutualok-key`. **Improvement:** remove the port
  22 rule entirely, since Session Manager covers it. Note that "My IP" changes when your home or office
  IP changes.
- The **GitHub deploy key** is read-only and opens one repository.

### 3. Network ✅
| Exposure | Status |
| --- | --- |
| 443 (HTTPS) open to all | Needed: it's the app |
| 80 (HTTP) open to all | Needed for Let's Encrypt; everything else is redirected to HTTPS |
| API port 4000 | Bound to `127.0.0.1` only, unreachable from outside |
| Database 5432 | Private IP, and only the server's security group may connect |
| Unknown host names | nginx closes the connection (`444`) or refuses the TLS handshake |
| Admin address | Forwards only `/api/admin/*`; other `/api` and `/v1` return 404 |

### 4. Encryption ✅
- **In transit:**
  - Browser ↔ nginx: TLS 1.2/1.3, with a Let's Encrypt certificate and HSTS.
  - API ↔ RDS: TLS with `verify-full`, checked against the RDS CA bundle.
  - API ↔ Office 365: STARTTLS on 587.
  - API ↔ AWS services: HTTPS.
  - nginx ↔ API: plain HTTP, but **inside the same machine** (loopback). Acceptable.
- **At rest:**
  - RDS storage encrypted (Easy create default).
  - S3 objects: SSE-KMS (`aws/s3`) ✅ (verified on an object).
  - Parameters: SecureString (KMS).
  - The EC2 disk: ❓ (EBS encryption by default wasn't checked).

### 5. Secrets ✅
- Stored in **Parameter Store as SecureString**; loaded into **`/run`** (RAM, root-only); passed to the
  API as environment variables.
- Generated on the server where possible; never printed. Commands used `read -rsp`, `>/dev/null` and
  `unset`.
- The app's logs **redact** cookies and authorization headers (`platform/logging.ts`).
- ⚠️ **Exposed once:** the Office 365 SMTP password appeared in an editor selection shared in the chat.
  **Change it**, then: `putsecret SMTP_URL` (with `@` → `%40`) and
  `sudo systemctl restart mutualok-secrets mutualok-api`.
- ⚠️ **Shared with development:** `BETTER_AUTH_SECRET` (and the `development-only:` integration key
  derived from it) are the same as on the laptop. Fine for a test copy of development data; a real
  environment needs **new** secrets of its own (checklist items AUTH-11 / KEY-1 / FEAT-28).
- ⚠️ **The RDS master password** is inside `/mutualok/DATABASE_URL_DIRECT`, readable by the server role.
  That is convenient for migrations. For production, consider keeping the owner credential out of the
  running server's reach.
- ℹ️ `ORIGIN_VERIFY` is unused and loaded into the API's environment. Harmless; delete it if CloudFront
  is never used.

### 6. Application and data ✅
- The API runs as `efb_app`: not owner, not superuser, no BYPASSRLS. The **row-level security** on 41
  tables applies, and the API's start-up check enforces it.
- The OS sandbox: user `mutualok`, read-only file system, no new privileges, memory cap.
- Security headers on every static response (HSTS, `frame-ancestors 'none'`, `X-Frame-Options`,
  `nosniff`, the right Referrer-Policy). The API sets its own headers (helmet).
- **No source maps** published.
- Two-factor sign-in works and is on by default for everyone.

## Remaining risks, ranked
| # | Risk | Why it matters | What to do |
| --- | --- | --- | --- |
| 1 | **Data residency: Sydney** | UK health data must not leave the UK/adequate countries | Real use only after rebuilding in **London** on the paid plan |
| 2 | **Project gate not passed** | `docs/BEFORE_PRODUCTION.md` lists decisions only the product owner can make (including e-signature legal/trust items) | Walk it with the product owner before real organisations |
| 3 | **Exposed SMTP password** | Anyone who saw it could send mail as `Mutual.OK@` | Change it now |
| 4 | **Temporary IAM policy possibly still attached** | Lets the server edit firewalls | Check and remove |
| 5 | **npm audit: 1 critical, 13 moderate** | Unknown until reviewed; earlier audits found them only in dev tools | Run `npm audit --omit=dev` and review |
| 6 | **sslip.io** | Third-party DNS; looks untrustworthy; links may be flagged as spam | Own domain before sharing outside the team |
| 7 | **Single server, single-AZ database** | Downtime if the instance or AZ fails | Fine for testing; plan Multi-AZ/backups for production |
| 8 | **No monitoring/alerts** | You won't know if it's down, the disk is full, or the certificate failed to renew | CloudWatch agent + alarms, uptime check, `certbot renew --dry-run` |
| 9 | **Dev data copied** | Contains real staff names/emails from development | Treat the test system as containing personal data; keep access tight |
| 10 | **Deletion protection on RDS** ❓ | Accidental delete | Turn it on (RDS → Modify) |
| 11 | **S3 bucket hardening** ❓ | Block Public Access/versioning/TLS policy not confirmed | Check the bucket's Permissions and Properties |
| 12 | **certbot on Python 3.9** | Future certbot releases drop 3.9; renewal could break after an upgrade | Rebuild the venv with `python3.11` |
| 13 | **Outbound traffic unrestricted** | The project wants webhooks/REST steps behind an egress filter (FEAT-27) | Production item |
| 14 | **No WAF/rate limiting at the edge** | Only the app's own rate limits | CloudFront/WAF or nginx `limit_req` later |

## Quick security checks you can run
```bash
# Who am I on AWS (should be the role, nothing else)
aws sts get-caller-identity --query Arn --output text
# What is listening, and on which address (4000 must be 127.0.0.1)
sudo ss -ltnp
# The API's sandbox settings
systemctl show mutualok-api -p User -p ProtectSystem -p NoNewPrivileges -p MemoryMax
# Certificate expiry and renewal timer
sudo openssl x509 -enddate -noout -in /etc/letsencrypt/live/app.16-178-129-205.sslip.io/fullchain.pem
systemctl list-timers certbot-renew.timer
# Security headers
curl -sI https://app.16-178-129-205.sslip.io/ | grep -iE 'strict-transport|content-security|x-frame|nosniff|referrer'
# Database login flags (must be f|f|t)
dbq -Atc "select rolsuper, rolbypassrls, rolcanlogin from pg_roles where rolname='efb_app'"
```
