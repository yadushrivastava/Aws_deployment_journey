# Reading Shell Commands (Bash)

The server runs **Bash**, the Linux command shell. Almost every command in this deployment uses a
handful of patterns. Learn these and you can read all of them.

## The building blocks

| Pattern | Meaning | Real example from the deployment |
| --- | --- | --- |
| `cmd1 && cmd2` | Run `cmd2` **only if** `cmd1` succeeded | `sudo nginx -t && sudo systemctl reload nginx`: reload only if the configuration is valid |
| `cmd1 \|\| cmd2` | Run `cmd2` **only if** `cmd1` failed | `grep … /etc/nginx/mime.types \|\| echo "mjs/wasm not in mime.types"` |
| `cmd1; cmd2` | Run both, whatever happens | |
| `cmd1 \| cmd2` | Send `cmd1`'s output into `cmd2` as input (a "pipe") | `aws s3 ls … --recursive \| wc -l`: count the lines, so count the files |
| `$(cmd)` | Replace this with `cmd`'s output | `EFB_PW=$(openssl rand -hex 32)`: store 64 random hex characters |
| `VAR=value` | Set a shell variable (only in this shell) | `NODE_VERSION=26.13.0` |
| `$VAR` or `${VAR}` | Use the variable's value | `node-v$NODE_VERSION-linux-x64.tar.xz` |
| `export VAR=value` | Set it **and** pass it to programs started from this shell | `export PGHOST=mutualok-db…` so `psql` sees it |
| `unset VAR` | Delete a variable | `unset EFB_PW`: don't leave a password in memory |
| `VAR=x cmd` | Set a variable **for that one command only** | `DATABASE_URL_DIRECT="…" node dist/migrate.js` |
| `\` at line end | "The command continues on the next line" | long `aws` commands |
| `> file` / `>> file` | Write output to a file (overwrite / append) | `> ~/backup/restore.list` |
| `2> file` | Write **error** output to a file | `2> ~/backup/restore-errors.log` |
| `>/dev/null` | Throw output away | `aws ssm put-parameter … >/dev/null` hides the JSON reply |
| `# text` | A comment, ignored | |
| `~` | Your home folder (`/home/ec2-user`) | `~/backup` |

## Quotes
| Quote | Effect | Example |
| --- | --- | --- |
| `"double"` | Keeps spaces together; `$VAR` and `$(…)` **are** replaced | `"$NEON_URL"`: the URL stays one argument even with `&` or spaces in it |
| `'single'` | Everything literal; nothing replaced | `'select version()'` |

**Always put variables in double quotes** (`"$VAR"`). Without them, a value with spaces or special
characters breaks into pieces.

## Heredocs: writing files from the terminal
```bash
sudo tee /etc/mutualok/api.env >/dev/null <<'EOF'
NODE_ENV=production
…
EOF
```
- `<<'EOF' … EOF` feeds the lines between the markers to the command as input.
- `'EOF'` **in quotes** = taken literally: `$host` stays `$host`. Used for nginx files, where `$host`
  is nginx's own variable.
- `EOF` **without quotes** = Bash replaces `$VARIABLES` first. Used when we *wanted* a value inserted,
  like the domain or the secret header. Inside such a heredoc, `\$host` protects a `$` meant for nginx.
- `sudo tee FILE` writes its input to `FILE` **as root**. `sudo echo … > FILE` would not work: the
  `>` is done by *your* shell, which is not root. `>/dev/null` stops `tee` from also printing it all.

## Reading input without showing it
```bash
read -rsp 'RDS master password: ' PGPASSWORD; echo; export PGPASSWORD
```
| Part | Meaning |
| --- | --- |
| `read` | Wait for a line of input and store it in a variable |
| `-r` | Raw: a backslash in the input stays a backslash |
| `-s` | **Silent**: the typing is not shown |
| `-p '…'` | Show this prompt first |
| `PGPASSWORD` | Store it here. `psql` reads this variable automatically |
| `echo` | Print a newline (silent mode leaves the cursor on the prompt line) |

⚠️ **Paste `read` lines on their own.** If the next commands are in the same paste, `read` takes the
next pasted line as its answer (error E10).

## Shell functions: small reusable commands
```bash
putsecret() { read -rsp "$1 (paste, then Enter): " V; echo; aws ssm put-parameter --name "/mutualok/$1" --type SecureString --overwrite --value "$V" >/dev/null && echo "$1 saved"; unset V; }
putsecret SMTP_URL
```
`putsecret` is defined once; `$1` is its first argument (`SMTP_URL`). A function lives only until the
terminal closes.

## String tricks used once
```bash
NEON_URL=${NEON_URL#psql }          # remove "psql " from the START of the value
NEON_URL=${NEON_URL//\'/}           # remove every single quote
NEON_URL=${NEON_URL//\"/}           # remove every double quote
case "$NEON_URL" in postgresql://*|postgres://*) echo "format OK";; *) echo "NOT a connection string";; esac
```
- `${VAR#text}` removes a prefix.
- `${VAR//a/b}` replaces every `a` with `b` (here with nothing).
- `case … in pattern) … ;; esac` checks what the value looks like before using it.

## `env -u`: run a command *without* some variables
```bash
env -u PGHOST -u PGPORT -u PGUSER -u PGPASSWORD -u PGSSLMODE -u PGSSLROOTCERT pg_dump -d "$NEON_URL" …
```
The session had `PG*` variables pointing at RDS. `env -u NAME` runs `pg_dump` with those removed, so
they can't leak into the Neon connection (error E11).

## `sudo`, `su` and users
| Command | Meaning |
| --- | --- |
| `sudo cmd` | Run one command as **root** (the administrator) |
| `sudo su - ec2-user` | Become `ec2-user` with its own environment (Session Manager starts as `ssm-user`) |
| `sudo -u mutualok cmd` / `--uid=mutualok` | Run as the app's own user |
