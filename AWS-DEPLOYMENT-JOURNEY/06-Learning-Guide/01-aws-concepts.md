# AWS Concepts in Your Deployment

## Account, plan and region
- **AWS account:** a container for resources and billing. Yours is `540389263859`. Everything you
  create belongs to it.
- **Free plan vs paid plan (2026 model):**
  - New accounts start on the Free plan, with credits ($100, plus up to $100 more earned through
    activities).
  - It lasts up to 6 months. Usage comes out of the credits, so there is no bill. When the credits or
    the time run out, the resources stop unless you upgrade.
  - Some services and regions are paid-plan only: SMS, and London for your project.
- **Region:** a geographic group of data centres. You are in `ap-southeast-2` (Sydney); the original
  plan was `eu-west-2` (London).
  - Resources live in one region. Data does not leave it unless you copy it.
  - That is why region matters for privacy law (UK GDPR) and for speed.
- **Availability Zone (AZ):** a separate data centre inside a region. "Multi-AZ" RDS keeps a standby
  copy in another AZ. Yours is Single-AZ: cheaper, but no automatic standby.
- **Global services:** IAM and CloudFront are not tied to a region.

## IAM: who may do what
IAM is AWS's permission system.

| Thing | What it is | In your deployment |
| --- | --- | --- |
| **Root user** | The account's email login. Can do everything | Use it rarely |
| **IAM user** | A person or program with a login and/or access keys | Not used |
| **IAM role** | A set of permissions that something *assumes* temporarily. No password, no permanent keys | `mutualok-api-role`, assumed by the EC2 server |
| **Policy** | A JSON document: allow or deny these actions on these resources | `mutualok-api-access` |
| **Inline vs managed policy** | Inline: belongs to one role. Managed: reusable | Inline `mutualok-api-access`; AWS-managed `AmazonSSMManagedInstanceCore` |
| **Trust policy** | Who may assume the role | "EC2 may assume it" (chosen when creating the role) |

**Reading a policy statement:**
```json
{ "Sid": "UploadsObjects", "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
  "Resource": "arn:aws:s3:::flow-builder-one/*" }
```
"**Allow** reading, writing and deleting **objects** in the bucket `flow-builder-one`." It allows
nothing in other buckets, and nothing like deleting the bucket itself.

- **ARN** (Amazon Resource Name) is a resource's full ID: `arn:aws:s3:::flow-builder-one/*`,
  `arn:aws:ssm:ap-southeast-2:*:parameter/mutualok/*`.
- **Conditions** narrow it further. `kms:ViaService = s3.ap-southeast-2.amazonaws.com` means "use the
  KMS key only when S3 asks on your behalf", not directly.

**How the server gets credentials without keys:** EC2 offers an internal web address, the **instance
metadata service (IMDS)**, at `169.254.169.254`. The AWS CLI and SDKs ask it for the role's temporary
credentials, which rotate automatically.
- **IMDSv2** requires a session token first. That blocks a common attack where a tricked web app
  fetches the metadata URL.
- **Hop limit 2** lets a Docker container on the server reach it too (one extra network hop).

**Least privilege** means granting only what's needed. Example: the role may read `/mutualok/*`
parameters, not every parameter. Setup powers (the CloudFront policy) were temporary.

## EC2: virtual servers
- **Instance:** a virtual machine. Yours is `mutualok-api`.
- **Instance type:** its size. `t3.small` = 2 vCPU, 2 GiB, x86.
  - The `t` family is **burstable**: you earn CPU credits while idle and spend them in bursts.
  - **Standard** mode slows the server down when credits run out. **Unlimited** mode bills extra
    instead. You chose Standard.
- **AMI:** the starting disk image (Amazon Linux 2023, x86_64).
- **Architecture:** x86 (Intel/AMD) or ARM (Graviton, the `g` in `t4g`). The free-plan list only
  offered x86 for you.
- **EBS volume:** the server's network disk (20 GiB gp3). It survives stop and start.
- **Stop vs terminate:** *stop* is like turning it off; the disk and Elastic IP stay, and compute
  billing stops. *Terminate* deletes it.
- **Key pair:** SSH login keys. You made `mutualok-key` but used Session Manager instead.

## Elastic IP
- A public IPv4 address you **own** until you release it: `16.178.129.205`.
- Without one, a server gets a new public IP after every stop and start.
- Since 2024, AWS charges for every public IPv4 address (about $0.005/hour), in use or not.

## VPC and security groups
- **VPC (Virtual Private Cloud):** your private network inside AWS. You used the **default VPC**
  (`172.31.0.0/16`). Your server is `172.31.35.59` and the database `172.31.37.34`; they talk over
  private addresses.
- **Subnet:** a slice of the VPC in one AZ. The default VPC's subnets are "public": they have a route to
  the internet gateway.
- **Security group (SG):** a firewall attached to a resource.
  - **Stateful**: if a request is allowed in, its reply is allowed out automatically.
  - You list what to **allow**; everything else is denied.
  - A rule's source can be an IP range (`0.0.0.0/0` = anywhere, or "My IP") or **another security
    group**: "anything wearing badge `mutualok-api-sg`". That is how only the server can reach the
    database.

## RDS: managed databases
- AWS runs PostgreSQL for you: installation, patches ("auto minor version upgrade"), backups, encryption
  at rest, and monitoring.
- You get an **endpoint** (a DNS name), not a server login. You can't SSH into RDS.
- **The master user (`postgres`)** is powerful but **not a true superuser** on RDS: it belongs to
  `rds_superuser`. That is why `ALTER ROLE … NOSUPERUSER` was refused (error E9).
- **Automated backups** give point-in-time restore within the retention window.
- **Deletion protection** prevents accidental deletion; it must be turned off first.
- **Public access: No** means the endpoint resolves to a private IP, reachable only inside the VPC.
- **"Aurora and RDS" console:** one console, several engines. **Aurora** is AWS's own
  PostgreSQL-compatible engine; Aurora Serverless scales in "ACUs". It is more expensive at your size,
  and the app's per-second polling keeps it awake.
- **Easy create vs Standard (full) create:** easy uses defaults; full lets you choose everything.

## S3: object storage
- **Bucket:** a container with a globally unique name (`flow-builder-one`). **Object:** a file plus
  metadata, stored under a **key** like `org/<org-id>/documents/<file-id>`. There are no real folders;
  `/` is just part of the key.
- **Block Public Access:** a master switch that stops anything in the bucket becoming public.
- **Bucket policy:** the bucket's own permissions document. An example is the "deny if not HTTPS" rule.
- **Versioning:** keeps old versions when objects are overwritten or deleted (a safety net).
- **Server-side encryption:** S3 encrypts objects on disk.
  - **SSE-S3:** keys managed entirely by S3.
  - **SSE-KMS:** encrypted with a KMS key (here `aws/s3`). Using the key is logged, and its use can be
    controlled by IAM. The app requires this.
  - **Bucket Key:** S3 asks KMS for a bucket-level key and reuses it. Fewer KMS calls, lower cost.

## KMS: encryption keys
- **KMS key:** an encryption key that never leaves AWS's hardware. Services ask KMS to encrypt and
  decrypt.
- **AWS-managed keys** (`aws/s3`, `aws/ssm`, `aws/rds`) are created automatically per service. They
  are free to keep and work only through that service.
- **Customer-managed keys** cost about $1 a month each and can have custom policies and rotation. The
  report noted this as an option for production.

## Systems Manager (SSM)
- **Parameter Store:** a key–value store for configuration. **SecureString** parameters are encrypted
  with KMS. Standard parameters are free. Yours are under `/mutualok/`.
  - The hierarchy (`/mutualok/...`) lets one IAM rule cover all of them.
  - `get-parameters-by-path` fetches them all at once.
- **Session Manager:** a browser terminal into the server, through the SSM agent and the role. No
  inbound port is needed, and access is controlled by AWS login.
- **SSM agent:** a small program, preinstalled on Amazon Linux, that talks to Systems Manager.

## CloudShell
A browser terminal **in AWS itself** (not on your server) with the AWS CLI, using **your console
login's permissions**. Good for one-off admin scripts. It was blocked for you by account verification.

## CloudFront (planned, blocked)
- A **CDN**: copies of your files at "edge locations" around the world, plus HTTPS, caching and
  protection.
- A **distribution** has **origins** (S3, your server) and **behaviours** (which path goes to which
  origin, with which cache rules).
- **OAC** lets a private S3 bucket accept only that distribution's signed requests.
- **Response headers policies** add security headers. **CloudFront Functions** are tiny JavaScript
  handlers at the edge.
- A new account may need **verification** before it can create distributions. That is what you hit.

## Cost basics
- **On-demand pricing:** pay per hour or second while a resource exists or runs.
- Running servers and databases cost money even when nobody uses them. Stopping them saves the compute
  part. Storage and IP addresses keep costing.
- **AWS Budgets** emails you when spending approaches an amount you set.
