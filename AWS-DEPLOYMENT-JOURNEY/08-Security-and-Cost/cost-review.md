# Cost Review

> Prices are **approximate**, on-demand, for **Sydney (ap-southeast-2)**, as discussed on 9 December
> 2026. The EC2 price ($0.0264/h for t3.small) was shown on your launch screen ✅. The others are
> estimates ⚠️. Check the real numbers in **Billing and Cost Management → Bills / Cost Explorer** after
> a few days of running.

## What costs money
| Resource | How it's charged | About per month |
| --- | --- | --- |
| EC2 `mutualok-api`, t3.small | per hour while **running** ($0.0264/h) | **$19** |
| RDS `mutualok-db` (micro, Single-AZ) | per hour while **running** | **~$18** |
| EBS disk 20 GiB gp3 (server) | per GB-month, even when stopped | ~$2 |
| RDS storage 20 GiB | per GB-month, even when stopped | ~$3 |
| Public IPv4 (Elastic IP) | $0.005/h, even when the server is stopped | ~$3.65 |
| S3 (55 small files, 5 MB) | per GB + requests | < $0.10 |
| KMS (AWS-managed keys) | no key fee; tiny per-request cost (Bucket Key reduces it) | < $0.10 |
| SSM Parameter Store (standard) | free | $0 |
| Data transfer out | first 100 GB/month free across AWS | $0 at test volumes |
| RDS backups | free up to the database size | $0 |
| CloudFront leftovers (OAC, policies, function) | no charge without traffic | $0 |
| Empty bucket `mutualok-web-1` | nothing stored | $0 |
| sslip.io, Let's Encrypt | free | $0 |
| Office 365 mailbox | your existing Microsoft subscription | outside AWS |
| **Total** | | **≈ $45–50** |

## How long the credits last
- Credits on 9 Dec 2026: **$140**. Plan time left: **174 days** (to about the end of May 2027).
- $140 ÷ ~$47/month ≈ **3 months**, so the **credits run out first, around early March 2027**.
- On the Free plan you are **not billed** beyond the credits. AWS **stops** the resources instead.
  The app goes offline unless you upgrade.

## Watching it (once a week is enough)
1. **Budget alert:** Billing and Cost Management → Budgets → Create budget → template **Monthly cost
   budget**, e.g. **$50**, with your email. If **Advanced options → Credits** exists, untick it so the
   budget measures real usage. ❓ (not confirmed as done)
2. **Account menu** (top right): "Credits remaining" and "Days remaining".
3. **Cost Explorer:** group by service, to see what is actually spending.
4. Credit activities ("Explore …" panels) can add more credits, about $20 each (for example "Set up a
   cost budget", if still listed).

## Ways to save
| Action | Saves | Trade-off |
| --- | --- | --- |
| **Stop EC2** when not testing (Instance state → Stop) | ~$0.63/day | App offline; reminder jobs don't run; disk and IP still billed |
| **Stop RDS** (Actions → Stop temporarily) | ~$0.60/day | Restarts **by itself after 7 days**; stop again if needed. Start it *before* the server |
| Delete the unused `ORIGIN_VERIFY`, CloudFront leftovers, empty bucket | $0 (tidiness) | None |
| Smaller instance (t3.micro, 1 GiB) | ~$9/month | Too small to build on the server; tight for the form-engine workers |
| Neon (free) instead of RDS | ~$18–21/month | Back to an external database; was the "lean" option in the report |
| Don't keep old Neon branches you no longer need | Neon free-tier limits | Keep the backup until AWS is confirmed good |

**Start order after stopping:** start **RDS first**, wait for "Available", then start the **EC2
server**. The API's start-up needs the database. If you start EC2 first, systemd keeps retrying every 5
seconds until the database is up, so it recovers on its own.

## Costs to expect for real use (from the original report, London)
| Setup | About per month |
| --- | --- |
| Lean (Neon + t4g.micro) | $13.49 |
| t4g.micro + RDS | $29.29 |
| Recommended (t4g.small + RDS + CloudFront + SES) | $36.15 (₹3,362) |
| Hardened (Multi-AZ + customer-managed KMS key) | $52.95 (₹4,924) |

Add a domain (about $10–15 a year). Office 365 mail is already paid for, so SES is not needed unless you
want it.
