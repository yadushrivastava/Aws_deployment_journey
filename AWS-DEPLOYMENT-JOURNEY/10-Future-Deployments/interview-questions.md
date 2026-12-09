# Interview Questions, Based on My Own Deployment

Answer out loud **before** opening the answer. Each answer refers to something you actually did, which
is the best kind of interview answer: "In my deployment, I…".

## Beginner

<details><summary>1. What is the difference between EC2, RDS and S3, and what did each do for you?</summary>

EC2 is a virtual server. Mine (`mutualok-api`, t3.small) runs nginx and the Node API. RDS is a managed
database: AWS handles patching, backups and storage. Mine runs PostgreSQL 18 and holds 65 tables.
S3 is object storage for files. `flow-builder-one` holds the uploaded documents and media (55 files,
encrypted with KMS).
</details>

<details><summary>2. What is a region? Why did you end up in Sydney?</summary>

A region is a separate geographic set of AWS data centres (e.g. ap-southeast-2 = Sydney, eu-west-2 =
London). Resources live in one region. The AWS Free plan locked my project to Sydney; London needs
the paid plan. Fine for testing, but **not** for real UK health data.
</details>

<details><summary>3. What is a security group?</summary>

A stateful virtual firewall attached to a resource. Mine: the server allows 80 and 443 from anywhere
(22 from my IP only); the database allows 5432 **only from the server's security group**, not from an
IP range.
</details>

<details><summary>4. What is an Elastic IP and why use one?</summary>

A fixed public IPv4 address. Without it, the public IP changes when the instance stops and starts. My
sslip.io host names contain the IP (`16-178-129-205`), so it must never change. It costs about
$0.005/hour, even while the instance is stopped.
</details>

<details><summary>5. What does systemd do in your setup?</summary>

It starts the API at boot, restarts it if it crashes, runs it as the `mutualok` user with sandboxing,
and collects its logs (`journalctl -u mutualok-api`). A second oneshot unit loads the secrets first.
</details>

<details><summary>6. What is nginx doing for you?</summary>

It is the public front door: it ends HTTPS (TLS), serves the built frontends from
`/srv/mutualok/web`, forwards `/api` to the API on `127.0.0.1:4000`, adds security headers, redirects
HTTP to HTTPS, and rejects unknown host names.
</details>

<details><summary>7. How did you get HTTPS for free?</summary>

Let's Encrypt via certbot, using the HTTP-01 webroot challenge. Let's Encrypt fetches a token file
from `http://<host>/.well-known/acme-challenge/…`, which proves I control the host. sslip.io provides
DNS: `app.16-178-129-205.sslip.io` resolves to `16.178.129.205`. A systemd timer renews the
certificate.
</details>

## Intermediate

<details><summary>8. Why an IAM role instead of access keys on the server?</summary>

A role gives temporary credentials, rotated automatically through the instance metadata service.
Nothing is stored on disk that could leak or be committed. The role's policy is least-privilege: one
bucket, the `/mutualok/*` parameters, KMS only via S3/SSM.
</details>

<details><summary>9. Where are your secrets stored and how does the API get them?</summary>

In SSM Parameter Store as SecureString (KMS-encrypted). At boot, the oneshot unit
`mutualok-secrets` runs a loader script that reads `/mutualok/*` and writes
`/run/mutualok/secrets.env`: RAM-only and root-only, written atomically via a temp file and `mv`. The
API unit reads it with `EnvironmentFile=`. After changing a secret, I restart both units.
</details>

<details><summary>10. How did you migrate the database from Neon to RDS without losing data?</summary>

1. Backup first: row counts per table, a Neon branch, local file copies.
2. On EC2 (inside the VPC), created the roles, then `pg_dump -Fc` from Neon (with `env -u` to stop RDS
   settings leaking in).
3. Checked the dump size and the number of `TABLE DATA` entries.
4. `pg_restore --no-owner`, excluding DEFAULT ACLs; recreated the default privileges.
5. Verified: 65 tables, 26,044 rows, 41 RLS tables, all equal to the source.
</details>

<details><summary>11. Why did the app need its own database login, efb_app?</summary>

The app relies on PostgreSQL row-level security to keep organisations apart. Superusers, table owners
and BYPASSRLS roles skip RLS. `efb_app` is none of those; it is granted `app_runtime` and switches into
`app_tenant`/`app_system` with `SET ROLE`. The API checks this at start-up (`assertDatabaseRole`) and
refuses to run otherwise.
</details>

<details><summary>12. What does sslmode=verify-full do, and why did Node need NODE_EXTRA_CA_CERTS?</summary>

`verify-full` encrypts the connection **and** checks that the server's certificate is signed by a
trusted CA and matches the host name. That stops a man-in-the-middle. The RDS CA isn't in Node's
built-in list, so `NODE_EXTRA_CA_CERTS=/etc/mutualok/rds-ca.pem` adds the RDS bundle.
</details>

<details><summary>13. Your restore reported "0 errors" but the data was missing. What happened and what did you learn?</summary>

A `read` line pasted with other lines swallowed the next line, so the Neon URL was invalid. `pg_dump`
with an empty `-d` fell back to the `PG*` variables and dumped the **empty RDS** database (1.1 KB).
Restoring that "succeeded". Lessons: validate inputs, guard commands, and verify with sizes and counts,
not success messages.
</details>

<details><summary>14. How do you deploy frontend changes with zero downtime and a rollback?</summary>

Copy the builds into `web.new`, delete source maps and `.vite/`, move `web` → `web.old`, then
`web.new` → `web`. Each rename is instant, so no one sees a half-copied site. Then `nginx -t` and
reload. Rollback = swap `web.old` back. Hashed file names plus `no-cache` on `index.html` mean browsers
pick up the new version immediately.
</details>

<details><summary>15. Why did you check the job queue before starting the API?</summary>

The data was copied from development and included 6 queued `send_reminder` jobs due 11 December.
Starting the API would send real emails. Also, two APIs on two copies of the same data would both send
them, so the local API must not run against Neon that day.
</details>

## Advanced

<details><summary>16. CloudFront was blocked. What did you lose by using nginx + sslip.io instead?</summary>

- A CDN (global caching, lower latency).
- AWS-managed TLS (ACM) on my own domain.
- Edge security-header policies, and the option of WAF.
- Shielding the origin: with CloudFront, the server could accept traffic only from CloudFront (the
  `ORIGIN_VERIFY` header idea).

Instead, nginx serves everything and is directly exposed on 80/443. That is acceptable for testing. The
CloudFront plan is documented in `05-cloudfront-script.md` for later.
</details>

<details><summary>17. Name three risks of this deployment and how you'd fix them for production.</summary>

1. Data residency (Sydney): rebuild in London.
2. Single server and single-AZ database: Multi-AZ RDS, AMI/launch template or containers, health
   checks.
3. No monitoring: CloudWatch agent, alarms on 5xx/CPU/disk, uptime checks, renewal alerts.

Others: secrets shared with development; the exposed SMTP password; 1 critical npm advisory; sslip.io.
</details>

<details><summary>18. How would you make this rebuild repeatable?</summary>

Infrastructure as code (Terraform or CDK) for the VPC, security groups, RDS, S3, IAM and EC2. A
user-data script, Ansible, or a Docker image for the server setup. A CI pipeline to build artifacts and
deploy. Secrets stay in Parameter Store and are referenced, never committed. The runbook in this
journal is the specification for that code.
</details>

<details><summary>19. Why is the API port bound to 127.0.0.1, and what does TRUST_PROXY=1 change?</summary>

Binding to loopback means only processes on the same machine (nginx) can reach the API. The internet
can't bypass nginx's TLS, headers and host checks. With TRUST_PROXY=1 the API trusts one proxy hop's
`X-Forwarded-For`/`X-Forwarded-Proto`. Without it, every request would appear to come from
`127.0.0.1` over HTTP, which breaks rate limiting per client IP and secure-cookie logic. Trusting more
hops than really exist would let clients spoof their IP.
</details>

<details><summary>20. On RDS, why couldn't you run ALTER ROLE … NOSUPERUSER?</summary>

RDS's master user is a member of `rds_superuser`, not a true PostgreSQL superuser. Only real
superusers may set or even mention the SUPERUSER attribute. The fix: change only the password, and
verify the flags with a query (`rolsuper=f`, `rolbypassrls=f`, `rolcanlogin=t`).
</details>

<details><summary>21. Estimate the monthly cost and say how you'd cut it.</summary>

About $45–50/month in Sydney:
- EC2 t3.small: ~$19
- RDS micro: ~$18
- EBS + RDS storage: ~$5
- Elastic IP: ~$3.65
- S3/KMS: cents

To cut it: stop EC2/RDS when idle (RDS restarts itself after 7 days); right-size; use ARM (t4g) in
production; use Neon for a lean setup. Budget alerts to watch it.
</details>

<details><summary>22. A user reports 502 errors. Walk through your diagnosis.</summary>

1. 502 from nginx means the upstream API isn't answering.
2. `systemctl status mutualok-api` → `journalctl -u mutualok-api -n 80`.
3. Common causes: a config validation failure, secrets not loaded (`mutualok-secrets`), the database
   unreachable (RDS stopped or the SG changed), a password mismatch, or out of memory.
4. Test `curl 127.0.0.1:4000/api/health` directly.
5. Fix the cause, restart, re-run the smoke tests, and write it in the errors log.
</details>
