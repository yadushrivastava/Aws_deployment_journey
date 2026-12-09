# My AWS Deployment Journey: Mutual OK (Easy-Form-Builder)

A personal learning journal for the first deployment of **Mutual OK**, the Easy-Form-Builder project,
to AWS. The deployment ran from 4 to 9 December 2026.

This is a record of **what** was done, **why** it was done, **how it works** behind the scenes, and
**how to do it again** without copying commands blindly.

---

## The deployment in one picture

```mermaid
flowchart LR
    Browser["Your browser"] -->|"HTTPS"| Nginx
    subgraph AWS["AWS, Sydney region (ap-southeast-2)"]
        subgraph EC2["EC2 server: mutualok-api (t3.small)"]
            Nginx["nginx<br/>web server and gateway"] --> API["Node.js API<br/>(systemd service)"]
            Nginx --> Static["Built frontends<br/>builder, forms, admin"]
        end
        API --> RDS[("RDS PostgreSQL 18.7<br/>mutualok-db (private)")]
        API --> S3[("S3 bucket<br/>flow-builder-one")]
        API -. "secrets at startup" .-> SSM["SSM Parameter Store"]
    end
    API --> Mail["Office 365 SMTP"]
```

**Live addresses:**

| What | Address |
| --- | --- |
| Builder (staff) and public forms | `https://app.16-178-129-205.sslip.io` |
| Admin portal | `https://admin.16-178-129-205.sslip.io` |

---

## How to read this journal

Every statement is marked by how sure we are of it:

| Mark | Meaning |
| --- | --- |
| ✅ **Confirmed** | Seen in a command output or screenshot you shared |
| 📝 **Instructed** | You were told to do this, but no output confirmed the exact result |
| ⚠️ **Assumption** | Reasoned from evidence and probably true, but not checked directly |
| ❓ **Unknown** | Not seen. Check it yourself; the files say how |

No passwords, keys or secret values appear anywhere in this journal. Where a command uses a secret, it
reads it from AWS Parameter Store or asks for it without showing it.

---

## Contents

| Folder | What you will find | Start here if... |
| --- | --- | --- |
| [01-Project-Overview](01-Project-Overview/README.md) | What the application is, its parts, and what production demands of it | you forgot what you deployed |
| [02-Architecture](02-Architecture/README.md) | Diagrams, how a request travels, what the original CloudFront plan was | you want the big picture |
| [03-AWS-Infrastructure](03-AWS-Infrastructure/README.md) | Every AWS resource with its name, settings and status | you need to find or change a resource |
| [04-Deployment-Process](04-Deployment-Process/README.md) | The full chronological story, step by step, with the "why" | you want to relive the journey |
| [05-Commands-and-Scripts](05-Commands-and-Scripts/README.md) | Every important command and script, explained flag by flag | you want to understand what you typed |
| [06-Learning-Guide](06-Learning-Guide/README.md) | AWS, Linux, networking, HTTPS, database and DevOps concepts | you want to learn the theory behind it |
| [07-Errors-and-Debugging](07-Errors-and-Debugging/README.md) | Every error we hit, why it happened, how it was fixed | something similar breaks again |
| [08-Security-and-Cost](08-Security-and-Cost/README.md) | Security review, risks, monthly cost, ways to save | before showing it to anyone, or when credits run low |
| [09-Personal-Learning](09-Personal-Learning/README.md) | Reflection: what you built, learned, and can now do yourself | you want to remember how far you came |
| [10-Future-Deployments](10-Future-Deployments/README.md) | Reusable runbook, troubleshooting guide, interview questions, next steps | you deploy something new, or prepare for an interview |

---

## The ten most important facts

1. **Region: Sydney (`ap-southeast-2`).** The AWS Free plan locked the account's project to Sydney.
   London needs the paid plan. ✅
2. **Account `540389263859`, Free plan.** On 9 December 2026: $140 in credits and 174 days remaining. ✅
3. **Server:** EC2 `mutualok-api`, t3.small, Amazon Linux 2023, fixed IP `16.178.129.205`. ✅
4. **Database:** RDS PostgreSQL **18.7**, `mutualok-db`, private, database `mutualok`. All data copied
   from Neon and checked: 65 tables, 26,044 rows, 41 tables with row-level security. ✅
5. **Files:** 55 uploaded files in S3 bucket `flow-builder-one`, encrypted with KMS. ✅
6. **Secrets:** 7 parameters in SSM Parameter Store under `/mutualok/`. They are loaded into memory
   when the API starts and never written to the project folder. ✅
7. **The API** runs as systemd service `mutualok-api` under its own locked-down user `mutualok`. ✅
8. **HTTPS:** a Let's Encrypt certificate for both addresses, valid until 9 March 2027, renewed
   automatically by a systemd timer. ✅
9. **CloudFront was planned but blocked** by AWS account verification. We used free `sslip.io`
   addresses with nginx instead. ✅
10. **This is a test deployment.** It is not approved for real patient data: the data is in Sydney, the
    address is temporary, and the project's own checklist (`docs/BEFORE_PRODUCTION.md`) has not been
    worked through. ✅

---

## Open questions to check yourself

Things that were instructed but never confirmed by an output. Each one is explained where it appears.

- ❓ Was the temporary IAM policy `mutualok-TEMP-cloudfront-setup` removed from `mutualok-api-role`?
  See [03-AWS-Infrastructure](03-AWS-Infrastructure/README.md#iam).
- ❓ Was **deletion protection** turned on for `mutualok-db` after it was created?
- ❓ Was the Neon backup branch `backup-2026-12-09` created?
- ❓ Was a **budget alert** created in AWS Budgets?
- ❓ Browser checks not reported yet: opening an uploaded file, sending a journey link by email,
  signing in to the admin portal.
- ❓ Was the Office 365 mailbox password changed? It was visible once during the session.
