# Before Real Users: From Test Deployment to Production

The current deployment is a **test copy**. These are the steps between it and real organisations and
patients. Items marked 👤 are decisions only the **product owner** can make.

## 1. Gates that come first
- [ ] 👤 **Walk `docs/BEFORE_PRODUCTION.md` with the product owner.** It is the project's own go-live
      checklist, and the project rules say it must be done before real data.
- [ ] 👤 **E-signature trust and legal questions** (DEC-9, FEAT-36, FEAT-37, FEAT-38 in the project
      docs). Answer them before go-live.
- [ ] 👤 Data protection: DPIA, hosting agreement, and who the data controller and processor are. ❓
      (outside this journal; ask the product owner)

## 2. Where it runs
- [ ] **London (eu-west-2)** on the **paid plan**. UK health data must stay in the UK.
- [ ] **A real domain** (e.g. `app.<yourdomain>`). Then:
  - [ ] ACM certificate (free, auto-renewing).
  - [ ] CloudFront in front of S3 and the API, using the plan in
        [05-cloudfront-script.md](../05-Commands-and-Scripts/05-cloudfront-script.md).
  - [ ] Mail authentication on the domain (SPF/DKIM/DMARC) if sending from it.
- [ ] Confirm CloudShell/CloudFront work on the new account **before** starting.

## 3. Fresh secrets and clean data
- [ ] **New** `BETTER_AUTH_SECRET`, integration key, link keys, and `efb_app` password. Don't reuse
      development's (AUTH-11, KEY-1, FEAT-28).
- [ ] Start with an **empty database** plus migrations, not a copy of development data, unless the
      product owner decides otherwise.
- [ ] Create the first platform owner with `dist/create-platform-owner.js`. 📝
- [ ] A dedicated mailbox or SES for sending, with a rotated password.

## 4. Reliability
- [ ] RDS **Multi-AZ**, deletion protection, backup retention suited to the data (e.g. 7–35 days),
      tested restore.
- [ ] S3 **versioning**, plus a lifecycle policy for old versions.
- [ ] A way to rebuild the server quickly: an AMI or launch template, a script, or a container.
- [ ] Graceful deploys: in-flight journeys must survive (project rule).

## 5. Monitoring and alerts
- [ ] CloudWatch agent: API and nginx logs, memory and disk metrics.
- [ ] Alarms: API down (health check), 5xx rate, CPU credits, disk above 80%, RDS storage and
      connections.
- [ ] An external uptime check on `/api/health`.
- [ ] Alerts for certificate expiry and failed renewal.
- [ ] Budget alerts.

## 6. Security hardening
- [ ] Review and fix `npm audit` (the critical one first); add it to CI.
- [ ] Close port 22; use Session Manager only. Turn on session logging.
- [ ] Keep the owner/master database credential out of the running API's reach.
- [ ] Egress filtering for webhooks/REST steps (FEAT-27).
- [ ] WAF or rate limiting at the edge.
- [ ] Your own AWS login: IAM Identity Center user with MFA; root locked away.
- [ ] Turn on CloudTrail and GuardDuty. ❓ (not discussed; standard practice)
- [ ] A penetration test before launch. 👤

## 7. Repeatability
- [ ] Infrastructure as code (Terraform/CDK).
- [ ] A CI/CD pipeline: build, test, deploy, smoke test.
- [ ] Separate **staging** and **production** environments.

## 8. Retire the test deployment
When production is live and the test system is no longer needed:
- [ ] Export anything worth keeping.
- [ ] Delete in order: EC2 instance → release the Elastic IP → RDS (final snapshot if wanted) → S3
      buckets → CloudFront leftovers (OAC, policies, function) → IAM role/policies → `/mutualok/*`
      parameters.
- [ ] Check Billing a few days later for anything still charging.

> ⚠️ Deletion is irreversible. Do it deliberately, one resource at a time, and only when you've decided
> to. Nothing in this journal does it for you.
