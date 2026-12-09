# Linux and Server Concepts

## Users, root and sudo
- **root** is the all-powerful administrator. **sudo** runs one command as root.
- Your server has several users, each for a reason:

| User | Who | Why it exists |
| --- | --- | --- |
| `ssm-user` | Session Manager logs you in as this | Created by the SSM agent |
| `ec2-user` | You, after `sudo su - ec2-user` | Amazon Linux's normal admin user; owns `/srv/mutualok` and `~/backup` |
| `mutualok` | The API process | A **system user** with no login and no sudo. If the app were hacked, the attacker would hold only this user's very limited rights |
| `nginx` | nginx's worker processes | Same idea, for the web server |
| `root` | systemd, the secrets loader | Starts services, reads `/run/mutualok/secrets.env` |

**Principle:** each program runs as the least powerful user that can do its job.

## Files, folders and permissions
- Everything is a file under `/`. The important places on your server:

| Path | Convention |
| --- | --- |
| `/etc` | Configuration (`/etc/nginx`, `/etc/mutualok`, `/etc/systemd/system`) |
| `/opt` | Optional software installed by hand (`/opt/node`, `/opt/certbot`) |
| `/srv` | Data served by this machine (`/srv/mutualok/app`, `/srv/mutualok/web`) |
| `/usr/local/bin` | Your own commands (`node` links, `mutualok-load-secrets`) |
| `/run` | **RAM-only**, cleared at boot (`/run/mutualok/secrets.env`) |
| `/var/log`, the journal | Logs |
| `/home/ec2-user` (`~`) | Your home folder |

- **Permissions** say who can **r**ead, **w**rite and e**x**ecute, for the **owner**, the **group**
  and **others**.
  - `chmod 600 FILE` = owner read and write, nobody else (the swap file, the nginx config with its
    secret, the SSH config).
  - `chmod 755 FILE` = everyone can read and run it, only the owner can change it (the loader script).
  - `umask 077` = new files default to owner-only.
- `chown ec2-user: /srv/mutualok` changes the owner.

## Packages
- **dnf** is Amazon Linux 2023's package manager: `dnf install`, `dnf update`, `dnf list available`.
- When a package isn't available (certbot, Node 26), install by hand: a tarball into `/opt`, or a Python
  **virtual environment** (`python3 -m venv`). A venv keeps one program's libraries apart from the
  system's.
- **Shared libraries** (`.so` files) are code that programs load at start-up. `libatomic.so.1` missing =
  Node could not start until `dnf install libatomic`.

## Memory and swap
- **RAM** is fast working memory (2 GiB on t3.small).
- **Swap** is disk space used as overflow memory: slow, but it prevents crashes.
- When memory runs out completely, Linux's **OOM killer** ends a process.
- `free -h` shows both. The API's systemd unit caps it at 1.5 GB (`MemoryMax=1500M`), so it can't take
  everything.

## Processes and services: systemd
- A **process** is a running program. A **service** (daemon) is a process meant to run in the
  background all the time.
- **systemd** is Linux's service manager. It starts services at boot, restarts them if they crash, keeps
  their logs, and can sandbox them.
- A **unit file** (`.service`) describes a service. A `.timer` unit is a schedule (like cron).

| Command | Use |
| --- | --- |
| `systemctl status mutualok-api` | Is it running? Recent log lines |
| `systemctl is-active mutualok-api` | Just `active` or `inactive`/`failed` |
| `sudo systemctl restart mutualok-api` | Stop and start (after changing code or settings) |
| `sudo systemctl reload nginx` | Re-read configuration without stopping (nginx supports this) |
| `sudo systemctl enable --now NAME` | Start at boot, and now |
| `sudo systemctl daemon-reload` | After editing unit files |
| `systemctl list-timers` | When timers fire next (`certbot-renew.timer`) |
| `systemctl show NAME -p Prop` | Read effective settings |

**Unit relationships:**
- `Requires=` means "if that fails, don't start me".
- `After=` means "start me after that".
- `Wants=` is a soft dependency.
- `WantedBy=multi-user.target` means "part of normal boot".

**Sandboxing** (in your API unit):
- `ProtectSystem=strict`: a read-only file system.
- `ProtectHome=true`: no `/home`.
- `PrivateTmp=true`: its own `/tmp`.
- `NoNewPrivileges=true`: it can never gain more rights.

## Logs: journald
- systemd collects every service's output in the **journal**.
- `sudo journalctl -u mutualok-api -n 40 --no-pager` shows the last 40 lines. `-f` follows live, and
  `--since "10 min ago"` filters by time.
- The API writes **JSON** log lines (`"level":30` = info, 40 = warn, 50 = error). Each request has a
  `reqId`, so you can follow one request through the log.
- nginx has its own logs: `/var/log/nginx/access.log` and `error.log`.

## Environment variables
- Name–value pairs a program receives when it starts (`NODE_ENV=production`). This is the standard way
  to give an app its configuration without changing code.
- **Set by systemd** from `EnvironmentFile=` lines. **In your shell**: `export VAR=value`.
- A shell variable (without `export`) is invisible to programs you start. `export` passes it on.
- `env -u VAR command` runs a command **without** a variable.

## Shell sessions
- Each Session Manager tab is a new shell. Variables, functions (`putsecret`, `dbq`) and `export`s
  disappear when it closes.
- Idle sessions time out. Re-paste setup lines (or, better, avoid needing them: `dbq` reads from
  Parameter Store every time).
