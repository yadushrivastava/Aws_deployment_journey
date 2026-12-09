# 09: Personal Learning Journal

> **This page is a draft for you to rewrite in your own words.** Claude filled it in from what happened
> in the conversation. Feelings, confidence levels and "what I'd do differently" are **your** answers;
> the prompts in *italics* are placeholders. Edit freely. A journal is only useful if it's honest.

## Snapshot
| | |
| --- | --- |
| Date | 9 December 2026 |
| What I deployed | Mutual OK (Easy-Form-Builder): API, builder, form app, admin portal, database, file storage |
| Where | AWS Sydney (ap-southeast-2), Free plan with $140 credits |
| Time taken | ❓ *(fill in: one day? several sessions?)* |
| Starting level | ❓ *(fill in: e.g. "first time using AWS beyond the console home page")* |

## What I did, in one paragraph
I created two S3 buckets, an RDS PostgreSQL 18 database and an EC2 server. I moved our development data
from Neon to RDS without losing a row (65 tables, 26,044 rows), and stored every secret in Parameter
Store. I ran the API as a locked-down systemd service behind nginx, and got free HTTPS from Let's
Encrypt using an sslip.io address after CloudFront was blocked by account verification. I signed in
with two-factor on the live site.

## The five things I understand now that I didn't before
*(Suggested from the conversation. Keep the ones that are true for you, replace the rest.)*
1. **An IAM role beats access keys.** The server never holds a password for AWS; it gets temporary
   credentials.
2. **Private networking:** the database has no public address; only the server's security group can
   reach it.
3. **"0 errors" isn't proof.** My first restore "succeeded" with an empty dump. Counting rows caught
   it.
4. **Paste carefully.** A `read` line pasted with other lines eats the next line as its input.
5. **How HTTPS certificates are issued:** Let's Encrypt checks a file over port 80, so DNS and port 80
   must work first.

## Moments that were hard
| Moment | What I felt *(fill in)* | What got me through |
| --- | --- | --- |
| London region blocked; Sydney only | *…* | Accepting Sydney for testing |
| The roles/password mismatch (E8, E9) | *…* | Testing the login with the stored URL |
| The 1.1K "dump" (E10) | *…* | Checking file size and table counts |
| CloudFront AccessDenied after an hour of setup (E14) | *…* | Having a plan B (sslip.io) |

## What I'd do differently next time
*(Suggestions. Agree, disagree, add your own.)*
- Pick the region and plan **before** creating anything.
- Check that the account can use every service I need (CloudShell, CloudFront) on day one.
- Paste one block at a time, and read the output before the next.
- Write the runbook **while** deploying (this journal), not after.
- Get a real domain early; it unlocks CloudFront/ACM and looks trustworthy.

## Skills checklist: rate yourself 1–5
| Skill | Before | Now | Evidence |
| --- | --- | --- | --- |
| Navigating the AWS console | *?* | *?* | Created EC2, RDS, S3, IAM, SSM resources |
| IAM roles and policies | *?* | *?* | Wrote/attached `mutualok-api-access` |
| Linux shell basics | *?* | *?* | dnf, systemctl, journalctl, sudo, heredocs |
| PostgreSQL admin | *?* | *?* | Roles, pg_dump/pg_restore, RLS checks |
| nginx and HTTPS | *?* | *?* | Reverse proxy, certbot, headers |
| Debugging from error messages | *?* | *?* | E1–E18 |
| Security thinking | *?* | *?* | Least privilege, secrets, threat list |
| Cost awareness | *?* | *?* | Credit forecast, stop/start plan |

## Questions I still have
*(Add yours. Some starters:)*
- How would I do this with Docker, or with Terraform?
- What does a Multi-AZ failover actually look like?
- How do CloudWatch alarms get set up for the API?

## Next learning goals
- [ ] Answer every question in [interview-questions.md](../10-Future-Deployments/interview-questions.md)
      without looking.
- [ ] Do the open checks in the [top-level README](../README.md#open-questions-to-check-yourself).
- [ ] Rebuild the same thing in a fresh account/region using only the
      [runbook](../10-Future-Deployments/runbook.md), and note every gap.
- [ ] Learn one infrastructure-as-code tool.
