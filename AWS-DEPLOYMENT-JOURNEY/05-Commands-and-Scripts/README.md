# 05: Commands and Scripts

Every important command you ran, explained piece by piece. These are the **real commands** from the
deployment. Values that are secret never appear: commands read them from Parameter Store or ask for
them without showing them.

| File | Covers |
| --- | --- |
| [00-reading-shell-commands.md](00-reading-shell-commands.md) | **Read this first.** How to read `$( )`, `&&`, `\|`, `<<'EOF'`, `read -rsp`, `export` and other shell syntax |
| [01-server-setup.md](01-server-setup.md) | Session Manager, updates, swap, Node.js, libatomic, PostgreSQL client, checks, deploy key, clone |
| [02-database-migration.md](02-database-migration.md) | RDS certificate, roles, `efb_app`, `pg_dump`, `pg_restore`, default privileges, verification |
| [03-secrets-build-and-services.md](03-secrets-build-and-services.md) | Parameter Store, `putsecret`, build, migrate, jobs check, the secrets loader, systemd units, mail and S3 tests |
| [04-nginx-https-and-publishing.md](04-nginx-https-and-publishing.md) | certbot, nginx configuration line by line, renewal timer, publishing the frontends, the final tests |
| [05-cloudfront-script.md](05-cloudfront-script.md) | The CloudFront script: what each part does and where it stopped |

## Where each command was run

| Where | How you got there | Prompt looks like |
| --- | --- | --- |
| **EC2 server** (almost everything) | EC2 → Instances → `mutualok-api` → Connect → Session Manager → `sudo su - ec2-user` | `[ec2-user@ip-172-31-35-59 ~]$` |
| **AWS Console** (browser) | IAM, S3, RDS, EC2 pages | none |
| **Your laptop** | Only by Claude, read-only: inspecting the project and the Neon database | none |
| **CloudShell** | Tried, blocked by account verification | none |

## The three golden rules learned the hard way
1. **A command that asks for input (`read`) must be pasted on its own.** Otherwise it takes the next
   pasted line as its answer. See error E10.
2. **Running a "create" step twice is not harmless.** It can leave half-changed state. Read the output
   before re-running anything.
3. **Never paste secrets into chat or logs.** Use `read -rsp`, Parameter Store, or the console. The
   commands here were designed so values never appear on screen.
