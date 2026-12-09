# 06: Learning Guide

The concepts behind your deployment. Every explanation uses something you actually did as the example.

| File | Topics |
| --- | --- |
| [01-aws-concepts.md](01-aws-concepts.md) | Accounts and plans, regions, IAM (users, roles, policies), EC2, EBS, Elastic IP, VPC and security groups, RDS, S3, KMS, Parameter Store, Session Manager, CloudShell, CloudFront |
| [02-linux-and-servers.md](02-linux-and-servers.md) | Linux users and root, files and permissions, packages, swap, processes, systemd, logs, environment variables |
| [03-networking-dns-https.md](03-networking-dns-https.md) | IP addresses, ports, TCP, private vs public, DNS, sslip.io, HTTP, TLS/HTTPS, certificates, Let's Encrypt, reverse proxies, security headers, origins and cookies |
| [04-databases.md](04-databases.md) | PostgreSQL roles, row-level security, migrations, dump and restore, TLS to the database, connection strings |
| [05-devops-practices.md](05-devops-practices.md) | Config vs code, secrets management, least privilege, build vs run, immutable assets, backups before change, verify-don't-assume, rollback, single-page apps |

**Suggested order:** 03 (networking), 01 (AWS), 02 (Linux), 04 (databases), 05 (practices).
Networking first, because everything else is "who can talk to whom, on which port".
