# DevOps Practices You Used (and Why)

## 1. Configuration lives outside the code
The same code runs on your laptop and on AWS. Only the **environment variables** differ: database,
URLs, secrets. This is the "twelve-factor app" idea.
- **Non-secret settings** go in `/etc/mutualok/api.env` (readable, versionable).
- **Secrets** go in Parameter Store, loaded into RAM at start (`/run/mutualok/secrets.env`).
- The app **validates** its configuration at start-up (`env.ts`) and refuses to run with a dangerous
  setup. Fail fast, with a clear message.

## 2. Secrets management
| Do | Example from your deployment |
| --- | --- |
| Generate strong secrets on the machine that needs them | `openssl rand -hex 32` for `efb_app` and the link keys |
| Never show them on screen | `read -rsp`, `>/dev/null`, `unset` afterwards |
| Store them encrypted, with access control | SSM SecureString + an IAM policy limited to `/mutualok/*` |
| Keep them off disk where possible | `/run` is RAM-only |
| Keep secrets that existing data depends on | `BETTER_AUTH_SECRET` copied, or 2FA would break |
| Rotate exposed ones | The Office 365 password was visible once, so change it |

## 3. Least privilege
Give each person and program only the access its job needs:
- **The IAM role:** one bucket, one parameter path, KMS only via S3/SSM.
- **The database:** the app logs in as `efb_app`, not as the owner.
- **The OS:** the API runs as `mutualok`, with a read-only file system.
- **The network:** the DB accepts only the server; the API listens only on `127.0.0.1`; the admin
  address forwards only `/api/admin/`.
- **Temporary elevation:** the CloudFront setup policy was meant to exist for minutes only.

## 4. Build once, run the output
- `npm ci` + `npm run build` produce **artifacts**: `apps/api/dist` and three `dist` folders.
- The server runs the built JavaScript, not TypeScript or a dev server.
- `npm ci` installs the exact lock-file versions, so the server matches what was tested.

## 5. Immutable, fingerprinted assets
- Vite names files by content hash (`index-BoSU9tFQ.js`). Changed content means a new name, so caches
  can keep files "forever" (`immutable`), while `index.html` is always re-checked (`no-cache`).
- Result: fast repeat visits, and instant updates after a deploy.

## 6. Atomic deploys with rollback
- Publish into `web.new`, then swap folders. Keep `web.old`.
- The secrets loader writes `secrets.env.new`, then `mv`. Readers never see half a file.
- Rolling back = swapping back.

## 7. Back up before changing; verify after
- **Before:** row counts saved, files copied, a Neon branch, a dump file.
- **After:** compare counts (65 / 26,044 / 41), test the login with the stored secret, `head-object` the
  encryption, curl every route.
- **Don't trust a success message alone.** The first restore said "errors: 0" because it had restored
  an **empty** dump.

## 8. Check what will run before you start it
The job-queue check found 6 queued reminders. Starting an app on copied data can trigger real side
effects (emails, webhooks). Look first.

## 9. One instance per database (for this app)
The API runs its own job queue. Two APIs on one database would both send emails. This is also why the
local API must not run against Neon on 11 December: two databases, the same jobs.

## 10. Smoke tests in one block
Print every check, labelled, in one paste: Node version, swap, DB reachable, role, S3, code. A habit
that turns "is it working?" into a 10-second answer.

## 11. Single-page applications (SPAs)
- The builder and admin are SPAs: one `index.html`, and JavaScript decides what to show for
  `/processes/123`.
- The web server must answer *any* unknown path with `index.html` (`try_files $uri /index.html`), but
  must **not** do that for missing assets or API routes.

## 12. Infrastructure as code (not used yet)
Everything was created by clicking and pasting. The next level is to describe the infrastructure in
files (Terraform, AWS CDK, CloudFormation) and the server setup in scripts (or Docker), so a rebuild in
London is one command. This journal is the first step: a precise written recipe.

## 13. Observability (minimal so far)
- **Now:** `journalctl` logs, `/api/health`, nginx logs.
- **Missing:** alerts when the API is down, CloudWatch logs and metrics, disk and memory alarms,
  uptime checks. Listed in the security review.

## 14. Change control
Production rules from the project's `CLAUDE.md`:
- design before building
- migrations are forward-only
- in-flight work must survive a deploy
- the `BEFORE_PRODUCTION.md` gate is walked with the product owner before real data
