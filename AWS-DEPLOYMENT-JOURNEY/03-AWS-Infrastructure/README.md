# 03: AWS Infrastructure Inventory

Every AWS resource that exists because of this deployment, with its settings and how sure we are of
them. Region for everything regional: **ap-southeast-2 (Sydney)**.

> **How to check any of this yourself:** most rows include a read-only command. Run it on the EC2
> server (Session Manager), which already has an AWS identity. Where the server's role is not allowed
> to read something, use the AWS Console instead.

---

## Account and plan

| Item | Value | Status |
| --- | --- | --- |
| Account ID | `540389263859` | ✅ (from the IAM role ARN) |
| Created | 30 November 2026 | ✅ (your welcome email) |
| Plan | AWS **Free plan**. On 9 Dec 2026: $140 credits, 174 days remaining | ✅ (account menu screenshot) |
| Project region | Locked to **Asia Pacific (Sydney) ap-southeast-2** | ✅ ("Region Europe (London) unavailable" popup) |
| Customer verification | "Verified" (30 Nov 2026) | ✅ |
| Service verification | CloudShell and CloudFront report "account verification in progress" | ✅ (support case suggested; outcome ❓) |

**What the Free plan means:** usage is paid from credits, so there is no bill. When the credits run out
or the plan period ends, AWS stops the resources unless you upgrade. Some services are paid-plan only,
SMS for example. Other regions need the paid plan.

---

## Compute

### EC2 instance: `mutualok-api`
| Setting | Value | Status |
| --- | --- | --- |
| Instance ID | `i-0b7dd3e2f3e4a8ba3` | ✅ (in the role ARN) |
| Type | **t3.small**: 2 vCPU, 2 GiB memory, x86_64 | ✅ (you confirmed) |
| Why not t4g.small (ARM) | Your launch screen listed only x86 types as free-plan eligible | ✅ |
| Operating system | Amazon Linux 2023, 64-bit x86 | ✅ (`dnf`, `ec2-user`, `.amzn` packages) |
| Private IP | `172.31.35.59` | ✅ (shell prompt `ip-172-31-35-59`) |
| Public IP | **Elastic IP `16.178.129.205`** | ✅ |
| Public DNS name | `ec2-16-178-129-205.ap-southeast-2.compute.amazonaws.com` | ⚠️ (follows AWS's naming pattern) |
| IAM role (instance profile) | `mutualok-api-role` | ✅ (`aws sts get-caller-identity`) |
| Disk | 20 GiB gp3 | 📝 |
| Key pair | `mutualok-key` (ED25519, `.pem`), kept off the project folder | 📝 |
| Metadata (IMDS) | V2 only, hop limit 2 | 📝 |
| CPU credits | **Standard** (no surprise "unlimited" charges) | 📝 |
| Swap | 2 GiB file `/swapfile` | ✅ (`free -h`) |

Check the 📝 rows: **EC2 → Instances → mutualok-api**, then the **Details**, **Storage** and
**Security** tabs.

### Elastic IP
- `16.178.129.205`, associated with `mutualok-api`. ✅
- It **stays** when the server is stopped and started. It is only lost if you *release* it. Releasing it
  breaks the sslip.io addresses and the certificate.
- It costs about $0.005 per hour (about $3.65 a month), like every public IPv4 address.

---

## Database

### RDS instance: `mutualok-db`
| Setting | Value | Status |
| --- | --- | --- |
| Engine | **PostgreSQL** (not Aurora) | ✅ |
| Version | **18.7**. Easy create offered 18.3; you reported 18.7 afterwards | ✅ |
| Creation method | "Easy create" | ✅ (screenshot) |
| Instance class | Free-tier template: db.t4g.micro or db.t3.micro | ❓ (check **Configuration** tab) |
| Endpoint | `mutualok-db.cxosysg827qu.ap-southeast-2.rds.amazonaws.com`, port 5432 | ✅ |
| Private address | `172.31.37.34` | ✅ (seen in an error message) |
| Publicly accessible | **No** | ✅ (Easy create screen) |
| Encryption at rest | Enabled | ✅ (Easy create screen) |
| Multi-AZ | No (one copy, cheaper) | ✅ |
| Automatic backups | Enabled; retention days ❓ | ✅ / ❓ |
| Deletion protection | Off at creation; you were told to turn it on | ❓ |
| Security group | `mutualok-db-sg` | ⚠️ (the server reached the DB, which the default group would not allow) |
| Master user | `postgres`, self-managed password (kept by you; also inside `/mutualok/DATABASE_URL_DIRECT`) | ✅ |
| Application database | `mutualok` (created with `CREATE DATABASE`) | ✅ |
| Application login | `efb_app`: not superuser, no BYPASSRLS, can log in | ✅ (`f|f|t`) |
| Helper roles | `app_tenant`, `app_system`, `app_runtime` (no login) | ✅ |

**Why "Easy create" and not "express configuration":** the express option made an *Aurora Serverless*
database with **IAM-only authentication** that could not be changed later. The app logs in with a
username and password (`DATABASE_URL`), so it could never have connected. The express option was also
reachable from the internet and would have cost $73 to $580 a month. See
[07-Errors](../07-Errors-and-Debugging/README.md#e2-express-aurora-database-would-not-work).

---

## Storage

### S3 bucket: `flow-builder-one` (uploaded files) ✅
| Setting | Value | Status |
| --- | --- | --- |
| Region | ap-southeast-2 | ✅ (bucket list) |
| Contents | 55 objects under `org/<organisation>/{documents,journey,media}/…` (4 / 40 / 11) | ✅ |
| Encryption of the 55 objects | SSE-KMS with `aws/s3`, Bucket Key on | ✅ (`head-object` showed `aws:kms True`) |
| Bucket default encryption | Should be SSE-KMS / `aws/s3` | ❓ |
| Block public access, versioning, HTTPS-only policy | Recommended at creation | ❓ |
| Used by | The API (`S3_BUCKET=flow-builder-one`) | ✅ |

Check: **S3 → flow-builder-one → Properties** (encryption, versioning) and **Permissions** (block
public access, bucket policy).

### S3 bucket: `mutualok-web-1` (website files: unused now) ✅
- Made for the CloudFront plan. It is empty, has no bucket policy (the script stopped before that
  step), and costs nothing.
- The frontends are served from the EC2 disk instead (`/srv/mutualok/web`).

### KMS keys (AWS-managed)
| Key | Used for | Status |
| --- | --- | --- |
| `aws/s3` (`arn:aws:kms:ap-southeast-2:540389263859:key/49d0da51-…`) | Encrypting objects in `flow-builder-one` | ✅ |
| `aws/ssm` | Encrypting SecureString parameters | ⚠️ (default for SecureString) |
| `aws/rds` | RDS encryption at rest | ⚠️ (Easy create default) |

AWS-managed keys cost nothing to keep. Requests are billed in tiny amounts, and the Bucket Key cuts
them further.

---

## Networking and firewalls

All resources sit in the account's **default VPC** (`vpc-04b666ad068b65163`, seen on the Easy create
screen) and its public subnets. ✅

### Security group `mutualok-api-sg` (on the EC2 server)
| Direction | Port | From | Why | Status |
| --- | --- | --- | --- | --- |
| In | 22 (SSH) | My IP only | Optional SSH with the key; Session Manager does not need it | 📝 |
| In | 80 (HTTP) | Anywhere (0.0.0.0/0) | Let's Encrypt checks, and redirects to HTTPS | ✅ (certificate succeeded) |
| In | 443 (HTTPS) | Anywhere | The app itself | ✅ (site works) |
| Out | All | Anywhere | AWS default; needed for S3, SSM, Office 365, GitHub, Let's Encrypt | ⚠️ (default) |

The CloudFront script would have restricted port 80 to CloudFront only. It stopped before that step,
so nothing changed. ✅

### Security group `mutualok-db-sg` (on RDS)
| Direction | Port | From | Status |
| --- | --- | --- | --- |
| In | 5432 (PostgreSQL) | Security group `mutualok-api-sg` | ⚠️ (reachability proved it) |

**Security group as a source** means "any server wearing the `mutualok-api-sg` badge", not an IP.
If the server's IP changes, the rule still works.

---

## IAM

### Role `mutualok-api-role` (trusted by EC2)
| Policy | Type | What it allows | Status |
| --- | --- | --- | --- |
| `AmazonSSMManagedInstanceCore` | AWS managed | Session Manager (browser terminal), the SSM agent | ✅ (Session Manager works) |
| `mutualok-api-access` | Inline | See below | ✅ (S3 and SSM calls worked) |
| `mutualok-TEMP-cloudfront-setup` | Inline, **temporary** | CloudFront create, `s3:PutBucketPolicy`, security group changes | ❓ **Should be removed. Check!** |
| `mutualok-web-deploy` | Inline | Was going to allow uploads to `mutualok-web-1` | Never created (not needed now) |

`mutualok-api-access`, as it should look after the two edits made during the deployment:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "UploadsObjects", "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::flow-builder-one/*" },
    { "Sid": "UploadsList", "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::flow-builder-one" },
    { "Sid": "AppSecrets", "Effect": "Allow",
      "Action": ["ssm:GetParameter", "ssm:GetParameters", "ssm:GetParametersByPath", "ssm:PutParameter"],
      "Resource": "arn:aws:ssm:ap-southeast-2:*:parameter/mutualok/*" },
    { "Sid": "KmsViaS3AndSsm", "Effect": "Allow",
      "Action": ["kms:Decrypt", "kms:GenerateDataKey", "kms:Encrypt"],
      "Resource": "*",
      "Condition": { "StringEquals": { "kms:ViaService": [
        "s3.ap-southeast-2.amazonaws.com", "ssm.ap-southeast-2.amazonaws.com" ] } } }
  ]
}
```
✅ The `PutParameter` and `kms:Encrypt` additions were made: the server saved parameters
successfully afterwards.

**To check the temporary policy:** IAM → Roles → `mutualok-api-role` → Permissions. If
`mutualok-TEMP-cloudfront-setup` is listed, select it and click **Remove**.

---

## Secrets: SSM Parameter Store (`/mutualok/`) ✅

| Parameter | Type | What it holds | Where the value came from |
| --- | --- | --- | --- |
| `DATABASE_URL` | SecureString | The API's connection as `efb_app` (`sslmode=verify-full`) | Generated password on the server |
| `DATABASE_URL_DIRECT` | SecureString | The owner (`postgres`) connection, for migrations only | Your RDS master password, URL-encoded |
| `BETTER_AUTH_SECRET` | SecureString | Sign-in and two-factor secret | Copied from the laptop's `.env` |
| `SMTP_URL` | SecureString | Office 365 login (`@` in the password as `%40`) | Copied from the laptop's `.env` |
| `JOURNEY_LINK_KEYS` | SecureString | `1:<random>`: signs patient links | Generated on the server |
| `INTEGRATION_SECRET_KEYS` | SecureString | `2:<random>,1:development-only:<auth secret>` | Generated, plus the old development key |
| `ORIGIN_VERIFY` | SecureString | Secret header for the CloudFront plan (unused now) | Generated on the server |

List them (names only, no values):
```bash
aws ssm get-parameters-by-path --path /mutualok/ --query 'Parameters[].Name' --output text
```

---

## CloudFront leftovers

Created by steps 1–3 of the CloudFront script before it was blocked. They are free, unused, and safe
to leave. ✅

| Type | Name |
| --- | --- |
| Origin access control | `mutualok-web-oac` |
| Response headers policy | `mutualok-builder` |
| Response headers policy | `mutualok-noreferrer` |
| CloudFront Function (published) | `mutualok-spa` |
| Distributions | **none** (creation was denied) |

---

## Outside AWS

| Service | What | Status |
| --- | --- | --- |
| **sslip.io** | Turns `app.16-178-129-205.sslip.io` into `16.178.129.205`. Free, no account | ✅ |
| **Let's Encrypt** | One certificate for both names, at `/etc/letsencrypt/live/app.16-178-129-205.sslip.io/`, expires 2027-03-09 | ✅ |
| **Office 365** | Outgoing mail as `Mutual.OK@moreyeahs.com` via `smtp.office365.com:587` | ✅ (test email sent) |
| **GitHub** | Read-only **deploy key** on `Purvil-n/Easy-Form-Builder` (title `mutualok-api`) | ✅ (clone worked) |
| **Neon** | Old database (project "Easy Form Builder", branch `development`); backup branch `backup-2026-12-09` | ✅ / ❓ |

---

## What lives on the server's disk

| Path | What | Who made it |
| --- | --- | --- |
| `/srv/mutualok/app` | The git clone (commit `b637ebc`), `node_modules`, builds | `git clone`, `npm ci`, builds |
| `/srv/mutualok/web/{app,app/f,admin}` | Published frontends (no `.map` files) | Publish step |
| `/srv/mutualok/web.old` | Previous published copy (rollback) | Publish step |
| `/opt/node` | Node.js 26.13.0 (`node`, `npm`, `npx` linked into `/usr/local/bin`) | Install step |
| `/opt/certbot` | certbot 4.2.0 in a Python virtual environment | Install step |
| `/etc/mutualok/api.env` | Non-secret API settings | Services step |
| `/etc/mutualok/rds-ca.pem` | Amazon RDS certificate bundle for Sydney | Database step |
| `/usr/local/bin/mutualok-load-secrets` | Copies SSM parameters into `/run/mutualok/secrets.env` | Services step |
| `/run/mutualok/secrets.env` | Secrets **in memory** (root-only), rebuilt at every boot | The loader |
| `/etc/systemd/system/mutualok-*.service`, `certbot-renew.*` | Service and timer definitions | Services and HTTPS steps |
| `/etc/nginx/conf.d/mutualok.conf`, `mutualok-types.conf` | nginx sites and extra file types | HTTPS step |
| `/etc/nginx/mutualok-proxy.conf`, `mutualok-headers-{builder,noref}.conf` | Reusable nginx snippets | HTTPS step |
| `/var/www/certbot` | Folder for Let's Encrypt's checks | HTTPS step |
| `/home/ec2-user/backup/` | `mutualok-2026-12-09.dump`, `restore.list`, `restore-errors.log` | Database step |
| `/home/ec2-user/.ssh/github_deploy` | The deploy key (private part: never share) | Code step |
| `/home/ec2-user/mutualok-cloudfront.sh` | The CloudFront script (partly run) | CloudFront attempt |

And on your laptop: `C:\Users\AnmolSharma\Desktop\Flow_Builder\backups\2026-12-09\` (55 files and the
row counts before migration). ✅
