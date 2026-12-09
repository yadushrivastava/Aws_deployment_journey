# 01: Server Setup Commands

All run on the EC2 server in Session Manager.

## Getting a terminal
**Console:** EC2 → Instances → tick `mutualok-api` → **Connect** → **Session Manager** → **Connect**.
```bash
sudo su - ec2-user
```
- **Why Session Manager:** it works through the SSM agent and the IAM role
  (`AmazonSSMManagedInstanceCore`). No SSH port and no key file are needed, and access is controlled by
  AWS login.
- Session Manager logs you in as `ssm-user`. `sudo su - ec2-user` switches to the normal Amazon Linux
  user, whose home folder holds `~/backup` and `~/.ssh`.
- Sessions close after about 20 minutes idle. Shell variables (like `PGPASSWORD`) are then gone, so
  paste the setup lines again.

## System update, tools and swap ✅
```bash
sudo dnf -y update
sudo dnf -y install git nginx tar xz
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
```
| Command | What it does |
| --- | --- |
| `dnf -y update` | Install all available updates (security fixes). `dnf` is Amazon Linux's package manager; `-y` answers "yes" |
| `dnf -y install git nginx tar xz` | git (fetch code), nginx (web server), tar + xz (unpack `.tar.xz` files) |
| `fallocate -l 2G /swapfile` | Create a 2 GiB empty file |
| `chmod 600 /swapfile` | Only root may read it (swap can contain memory contents, including secrets) |
| `mkswap` / `swapon` | Format it as swap and switch it on |
| `echo … \| sudo tee -a /etc/fstab` | Add a line to `/etc/fstab` (`-a` = append) so swap comes back after a reboot |
| `free -h` | Show memory and swap in human units. You saw `Swap: 2.0Gi` |

**Why swap:** the server has 2 GiB of memory. `npm ci` and builds can briefly need more. Swap lets
Linux spill to disk instead of killing a process.

## Node.js 26.13.0 ✅
```bash
NODE_VERSION=26.13.0
curl -fsSLO https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-x64.tar.xz
sudo mkdir -p /opt/node && sudo tar -xJf node-v$NODE_VERSION-linux-x64.tar.xz -C /opt/node --strip-components=1
for b in node npm npx; do sudo ln -sf /opt/node/bin/$b /usr/local/bin/$b; done
rm node-v$NODE_VERSION-linux-x64.tar.xz
node -v && npm -v
```
| Part | Meaning |
| --- | --- |
| `curl -fsSLO URL` | Download: `-f` fail on HTTP errors, `-s` silent, `-S` still show errors, `-L` follow redirects, `-O` save under the remote file name |
| `tar -xJf FILE -C /opt/node --strip-components=1` | Extract (`-x`) an xz file (`-J`) into `/opt/node`, dropping the top folder name |
| `ln -sf TARGET LINK` | Create a symbolic link ("shortcut"); `-f` replaces an existing one. Now `node` works from anywhere |
| `for b in …; do …; done` | Repeat for `node`, `npm`, `npx` |

**Why this version:** the project pins it in `.nvmrc` (`26.13.0`), and `package.json` requires Node
≥ 22.12 and npm ≥ 11.20. A system-wide install in `/opt` lets the `mutualok` service user run it too.

**Error hit:** `libatomic.so.1: cannot open shared object file`. Fix:
```bash
sudo dnf -y install libatomic
```
Result: `v26.13.0`, `11.21.3`. ✅

## PostgreSQL 18 client ✅
```bash
dnf list available 'postgresql1*' 2>/dev/null | grep -E '^postgresql1[0-9]\.'
sudo dnf -y install postgresql18      # inferred: pg_dump 18.7 was present afterwards
pg_dump --version
```
- **Why:** `pg_dump` must be the same major version as the database or newer. Neon and RDS run 18.7.
- The later status check showed `pg_dump (PostgreSQL) 18.7`, with 15/16/17 still "available". So the
  18 package had been installed. ⚠️ (the exact install command was not shown)

## Checks before building anything ✅
```bash
timeout 5 bash -c '</dev/tcp/mutualok-db.cxosysg827qu.ap-southeast-2.rds.amazonaws.com/5432' && echo "DB reachable" || echo "DB NOT reachable"
aws sts get-caller-identity --query Arn --output text
aws s3 ls s3://flow-builder-one && echo "S3 OK"
```
| Command | What it proves |
| --- | --- |
| `</dev/tcp/HOST/PORT` | Bash's built-in way to open a TCP connection. Success means DNS, routing and **both security groups** are right |
| `timeout 5` | Give up after 5 seconds instead of hanging |
| `aws sts get-caller-identity` | "Who am I?" Showed `assumed-role/mutualok-api-role/i-0b7…`: the IAM role is attached |
| `--query Arn --output text` | Pick one field (JMESPath query) and print it as plain text instead of JSON |
| `aws s3 ls s3://flow-builder-one` | The role may list the uploads bucket |

## Code from GitHub with a deploy key ✅
```bash
ssh-keygen -t ed25519 -f ~/.ssh/github_deploy -N "" -C mutualok-api
cat ~/.ssh/github_deploy.pub
```
| Part | Meaning |
| --- | --- |
| `ssh-keygen -t ed25519` | Make a new key pair of the modern ED25519 type |
| `-f ~/.ssh/github_deploy` | File names: `github_deploy` (**private**: never share) and `github_deploy.pub` (public: safe to share) |
| `-N ""` | No passphrase (the server must use it unattended) |
| `-C mutualok-api` | A comment, to recognise the key in GitHub |

The `.pub` line went to **GitHub → repo Settings → Deploy keys**, with **write access unticked**.
```bash
printf 'Host github.com\n  IdentityFile ~/.ssh/github_deploy\n  IdentitiesOnly yes\n' >> ~/.ssh/config && chmod 600 ~/.ssh/config
ssh -o StrictHostKeyChecking=accept-new -T git@github.com
sudo mkdir -p /srv/mutualok && sudo chown ec2-user: /srv/mutualok
git clone git@github.com:Purvil-n/Easy-Form-Builder.git /srv/mutualok/app
cd /srv/mutualok/app && git log -1 --oneline
```
| Part | Meaning |
| --- | --- |
| `~/.ssh/config` entry | "When connecting to github.com, use this key and only this key" |
| `StrictHostKeyChecking=accept-new` | Remember GitHub's server fingerprint the first time, without an interactive question |
| `ssh -T git@github.com` | Test the key. GitHub answers "successfully authenticated" |
| `chown ec2-user:` | Make `ec2-user` the owner of `/srv/mutualok` |
| `git log -1 --oneline` | The latest commit: `b637ebc Two-factor for everyone on by default` ✅ |

**Why a deploy key:** it opens **one** repository, **read-only**. If the server were broken into, the
key could not push code or reach your other repositories.

## One-shot status check ✅
```bash
echo "--- node/npm";  node -v; npm -v
echo "--- swap";      free -h | grep -i swap
echo "--- pg tools";  (pg_dump --version 2>/dev/null || echo "pg_dump NOT installed")
echo "--- database";  timeout 5 bash -c '</dev/tcp/mutualok-db.cxosysg827qu.ap-southeast-2.rds.amazonaws.com/5432' && echo "DB reachable" || echo "DB NOT reachable"
echo "--- iam role";  aws sts get-caller-identity --query Arn --output text
echo "--- s3";        aws s3 ls s3://flow-builder-one >/dev/null && echo "S3 OK" || echo "S3 FAILED"
echo "--- code";      (cd /srv/mutualok/app 2>/dev/null && git log -1 --oneline) || echo "code NOT cloned"
```
A good habit: **one block that prints every check, labelled**, so one paste tells you the whole state.
