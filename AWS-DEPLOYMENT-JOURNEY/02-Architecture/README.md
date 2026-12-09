# 02: Architecture

## 1. What is running now (final architecture) ✅

```mermaid
flowchart TB
    Staff["Staff browser"]
    Patient["Patient or partner browser"]
    DNS["sslip.io<br/>free DNS: name to IP"]
    LE["Let's Encrypt<br/>free HTTPS certificates"]
    O365["Office 365 SMTP<br/>smtp.office365.com:587"]

    subgraph AWS["AWS account 540389263859, region ap-southeast-2 (Sydney)"]
        subgraph VPC["Default VPC (private network 172.31.0.0/16)"]
            subgraph SGAPI["Security group mutualok-api-sg<br/>in: 22 from my IP, 80 and 443 from anywhere"]
                subgraph EC2["EC2 mutualok-api: t3.small, Amazon Linux 2023<br/>Elastic IP 16.178.129.205"]
                    NGINX["nginx :80 / :443<br/>HTTPS, security headers, routing"]
                    WEB["/srv/mutualok/web<br/>app/ (builder), app/f/ (forms), admin/"]
                    API["Node.js API on 127.0.0.1:4000<br/>systemd: mutualok-api, user mutualok"]
                    LOADER["mutualok-load-secrets<br/>systemd: mutualok-secrets"]
                    CERTBOT["certbot<br/>timer: certbot-renew"]
                end
            end
            subgraph SGDB["Security group mutualok-db-sg<br/>in: 5432 only from mutualok-api-sg"]
                RDS[("RDS PostgreSQL 18.7<br/>mutualok-db, database mutualok<br/>not public")]
            end
        end
        S3[("S3 flow-builder-one<br/>uploaded files, SSE-KMS")]
        SSM["SSM Parameter Store<br/>/mutualok/* (7 SecureStrings)"]
        KMS["KMS AWS-managed keys<br/>aws/s3 and aws/ssm"]
        ROLE["IAM role mutualok-api-role"]
    end

    Staff -->|"1. look up app.16-178-129-205.sslip.io"| DNS
    Staff -->|"2. HTTPS :443"| NGINX
    Patient -->|"HTTPS :443 /f/..."| NGINX
    NGINX -->|"static files"| WEB
    NGINX -->|"/api, /v1, /api/admin<br/>plain HTTP inside the server"| API
    API -->|"TLS verify-full :5432<br/>as efb_app"| RDS
    API -->|"PutObject / GetObject"| S3
    S3 -.->|"encrypts with"| KMS
    LOADER -->|"GetParametersByPath"| SSM
    SSM -.->|"decrypts with"| KMS
    API -->|"STARTTLS :587"| O365
    CERTBOT -->|"ACME HTTP-01 challenge"| LE
    EC2 -.->|"credentials via instance metadata"| ROLE
```

### The same picture in words
1. A browser asks **sslip.io** where `app.16-178-129-205.sslip.io` is. sslip.io simply reads the IP
   that is written inside the name and answers `16.178.129.205`.
2. The browser connects to that IP on port **443** (HTTPS). The security group lets port 443 in.
3. **nginx** on the EC2 server proves who it is with the Let's Encrypt certificate and decrypts the
   request.
4. nginx looks at the address and the path:
   - `app…/` → the builder's files from `/srv/mutualok/web/app`
   - `app…/f/…` → the public form's files from `/srv/mutualok/web/app/f`
   - `app…/api/…` or `app…/v1/…` → passed on to the **API** on `127.0.0.1:4000`
   - `admin…/` → the admin portal's files; `admin…/api/admin/…` → the API; any other `/api` → 404
5. The **API** reads and writes the database over an encrypted, certificate-checked connection, keeps
   files in **S3**, and sends email through **Office 365**.
6. The API never holds AWS passwords. The server's **IAM role** gives it temporary credentials
   automatically, through the "instance metadata" service.

---

## 2. A request, step by step: a patient opening a form

```mermaid
sequenceDiagram
    autonumber
    participant B as Patient browser
    participant D as sslip.io DNS
    participant N as nginx (EC2)
    participant A as API (127.0.0.1:4000)
    participant R as RDS PostgreSQL
    B->>D: Where is app.16-178-129-205.sslip.io?
    D-->>B: 16.178.129.205
    B->>N: HTTPS GET /f/abc123 (TLS handshake, certificate checked)
    N-->>B: /f/index.html (no-cache, no-referrer, frame-ancestors none)
    B->>N: GET /f/assets/index-xxxx.js
    N-->>B: JavaScript file (cached for a year: the name changes when content changes)
    B->>N: GET /api/... (the form asks for its journey)
    N->>A: same request, with X-Forwarded-For = patient's IP
    A->>R: SET LOCAL ROLE app_tenant, then SELECT (row-level security applies)
    R-->>A: only this organisation's rows
    A-->>N: JSON
    N-->>B: JSON
```

**Why the IP is passed on (`X-Forwarded-For`):** the API only ever sees nginx (`127.0.0.1`) as the
caller. nginx writes the real visitor's IP in a header, and the API, told to trust exactly one proxy
(`TRUST_PROXY=1`), reads it. Rate limits then count per visitor. The server log after your first
sign-in showed your real IP (`103.15.67.130`), which proves this works. ✅

---

## 3. What was planned first: CloudFront (blocked) ✅

The original plan put **Amazon CloudFront** (AWS's content delivery network) in front:

```mermaid
flowchart LR
    B["Browser"] -->|"HTTPS"| CF1["CloudFront 1<br/>xxxx.cloudfront.net"]
    B -->|"HTTPS"| CF2["CloudFront 2<br/>yyyy.cloudfront.net"]
    CF1 -->|"/ and /f/* (private, via OAC)"| WEB[("S3 mutualok-web-1")]
    CF2 -->|"/ (private, via OAC)"| WEB
    CF1 -->|"/api/*, /v1/*<br/>HTTP + secret header"| EC2["EC2 nginx :80"]
    CF2 -->|"/api/admin/*<br/>HTTP + secret header"| EC2
    EC2 --> API["API"]
```

- **Why it was attractive:** files served from locations near the visitor; free `*.cloudfront.net`
  HTTPS addresses without buying a domain; S3 hosting for the frontends.
- **Its weak point without a domain:** the hop from CloudFront to the server would have been plain HTTP.
- **What stopped it:** `CreateDistribution` failed with *"Your account must be verified before you can
  add new CloudFront resources"*. CloudShell was blocked by the same verification.
- **What remains of it:** four free CloudFront items (an origin access control, two header policies,
  a routing function), the empty bucket `mutualok-web-1`, and the `ORIGIN_VERIFY` secret. They cost
  nothing. See [03-AWS-Infrastructure](../03-AWS-Infrastructure/README.md#cloudfront-leftovers).

### Why the final setup is better *for testing*
| | sslip.io + Let's Encrypt + nginx (chosen) | CloudFront without a domain |
| --- | --- | --- |
| Encrypted all the way to the server | ✅ yes | ❌ no (CloudFront to EC2 was HTTP) |
| Works on a new, unverified account | ✅ | ❌ |
| Speed for faraway users | Every request goes to Sydney | Faster (edge caching) |
| Reliability of the name | Depends on volunteer-run sslip.io | AWS |

---

## 4. Why each component exists

| Component | Problem it solves | What would happen without it |
| --- | --- | --- |
| **EC2** | Something must run the API 24/7: its job queue polls every second | No backend, no emails, no forms |
| **Elastic IP** | A fixed public address | The IP changes every time the server stops and starts, which breaks the sslip.io name and the certificate |
| **RDS** | A managed PostgreSQL: backups, patches, encryption done by AWS | You would run and back up PostgreSQL on the server yourself |
| **S3 + KMS** | Patients' files off the server's disk, encrypted with a managed key | The API refuses to start in production with local files |
| **SSM Parameter Store** | Secrets stored encrypted, outside the code and off the disk | Secrets in a file on the server, readable by anyone who gets in |
| **IAM role** | Gives the server AWS permissions without any stored access key | You would have to put AWS access keys on the server, a common cause of leaks |
| **Security groups** | Firewalls: the database only accepts the API server | The database would be reachable from more places |
| **nginx** | HTTPS, security headers, serving static files, routing to the API | Node would have to do TLS and static serving itself |
| **systemd** | Starts the API at boot, restarts it if it crashes, sandboxes it | The API would stop when you log out, or after a crash |
| **Let's Encrypt + certbot** | Free, trusted HTTPS certificates that renew automatically | Browser warnings, or paying for certificates |
| **sslip.io** | A host name without buying a domain | Let's Encrypt cannot issue for a bare IP in this setup |

---

## 5. Region choice

- The **plan** was London (`eu-west-2`): UK data stays in the UK, and the app's SMS check demands
  eu-west-2.
- The **account** is on the AWS **Free plan**, which assigned its project to **Sydney** and refused
  London: *"To access other commercial AWS Regions, upgrade your plan first"*. ✅
- **Decision:** stay on the Free plan in Sydney **for testing with made-up data only**, and rebuild in
  London on the paid plan before any real use. Nothing can be moved between regions: S3 buckets and
  databases are rebuilt there.
