# 02: Database Migration Commands (Neon → RDS)

## Step 0: What Claude checked on Neon first (read-only, from the laptop)
Before writing any restore commands, Claude queried Neon with a small Node script that printed no
connection details. It looked at:
- version (**PostgreSQL 18.7**), size (30 MB), row counts of all 65 tables
- roles and **role memberships** (who is a member of whom, with which options)
- **default privileges** (grants that new tables get automatically)
- which tables have row-level security (41, none of them "forced")
- table and function owners (`neondb_owner`)

**Why:** a dump does not carry roles or memberships. The restore had to recreate exactly what the
data depends on. Measure before you move.

## Step 1: Connect to RDS with full TLS checking ✅
```bash
sudo mkdir -p /etc/mutualok
sudo curl -fsSL -o /etc/mutualok/rds-ca.pem https://truststore.pki.rds.amazonaws.com/ap-southeast-2/ap-southeast-2-bundle.pem
export PGHOST=mutualok-db.cxosysg827qu.ap-southeast-2.rds.amazonaws.com PGPORT=5432 PGUSER=postgres PGSSLMODE=verify-full PGSSLROOTCERT=/etc/mutualok/rds-ca.pem
read -rsp 'RDS master password: ' PGPASSWORD; echo; export PGPASSWORD
psql -d postgres -Atc 'select version()'
```
| Part | Meaning |
| --- | --- |
| `rds-ca.pem` | Amazon's certificate authorities for RDS in Sydney. Lets the client check it is talking to the real database |
| `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD` | Standard variables every PostgreSQL tool reads, so later commands need no `-h -U -p` |
| `PGSSLMODE=verify-full` | Encrypt **and** check the certificate **and** check the host name matches |
| `PGSSLROOTCERT` | Which certificate authorities to trust |
| `psql -d postgres -Atc '…'` | Connect to database `postgres`; `-A` unaligned, `-t` no headers, `-c` run one command |

## Step 2: Database, roles and memberships ✅
```bash
psql -d postgres -v ON_ERROR_STOP=1 -c 'CREATE DATABASE mutualok'
psql -d mutualok -v ON_ERROR_STOP=1 <<'SQL'
CREATE ROLE app_tenant  NOLOGIN NOBYPASSRLS;
CREATE ROLE app_system  NOLOGIN NOBYPASSRLS;
CREATE ROLE app_runtime NOLOGIN NOBYPASSRLS;
GRANT app_tenant TO app_runtime WITH INHERIT FALSE, SET TRUE;
GRANT app_system TO app_runtime WITH INHERIT FALSE, SET TRUE;
SQL
```
| Part | Meaning |
| --- | --- |
| `-v ON_ERROR_STOP=1` | Stop at the first SQL error instead of continuing |
| `NOLOGIN` | A group role: nobody logs in as it directly |
| `NOBYPASSRLS` | Row-level security applies to it |
| `GRANT app_tenant TO app_runtime` | `app_runtime` becomes a member of `app_tenant` |
| `WITH INHERIT FALSE` | …but does **not** automatically get `app_tenant`'s rights |
| `SET TRUE` | …it may **switch** to `app_tenant` (`SET ROLE`) when the code asks |

This copies the app's own migration `identity/0003_runtime_roles.sql`. The app opens a transaction,
switches to `app_tenant` for one organisation's work, and the database enforces row-level security.

### The application login, `efb_app`
```bash
EFB_PW=$(openssl rand -hex 32)
psql -d mutualok -v ON_ERROR_STOP=1 -v pw="$EFB_PW" <<'SQL'
CREATE ROLE efb_app LOGIN NOSUPERUSER NOBYPASSRLS PASSWORD :'pw';
GRANT app_runtime TO efb_app;
SQL
aws ssm put-parameter --name /mutualok/DATABASE_URL --type SecureString --overwrite \
  --value "postgresql://efb_app:${EFB_PW}@${PGHOST}:5432/mutualok?sslmode=verify-full" >/dev/null && echo "DATABASE_URL saved"
aws ssm put-parameter --name /mutualok/DATABASE_URL_DIRECT --type SecureString --overwrite \
  --value "postgresql://postgres:$(node -e 'process.stdout.write(encodeURIComponent(process.env.PGPASSWORD))')@${PGHOST}:5432/mutualok?sslmode=verify-full" >/dev/null && echo "DATABASE_URL_DIRECT saved"
unset EFB_PW
```
| Part | Meaning |
| --- | --- |
| `openssl rand -hex 32` | 32 random bytes as 64 hex characters: a strong password that is safe inside a URL |
| `-v pw="$EFB_PW"` and `:'pw'` | Pass the password as a psql variable. `:'pw'` inserts it **quoted safely**, so it never appears on the command line as SQL |
| `--type SecureString` | Parameter Store encrypts it with KMS |
| `--overwrite` | Replace if it already exists |
| `encodeURIComponent(…)` | The master password might contain `@ / :`, which break a URL. Encode them (`@` → `%40`) |

**Two URLs, two jobs:**
- `DATABASE_URL`: the **app**, as `efb_app`, which row-level security applies to.
- `DATABASE_URL_DIRECT`: **migrations only**, as the owner `postgres`.

### The fix after the mistakes (errors E8 and E9)
```bash
EFB_PW=$(openssl rand -hex 32)
psql -d mutualok -v ON_ERROR_STOP=1 -v pw="$EFB_PW" <<'SQL'
ALTER ROLE efb_app PASSWORD :'pw';
SQL
aws ssm put-parameter --name /mutualok/DATABASE_URL --type SecureString --overwrite \
  --value "postgresql://efb_app:${EFB_PW}@${PGHOST}:5432/mutualok?sslmode=verify-full" >/dev/null && echo "DATABASE_URL saved"
unset EFB_PW
psql "$(aws ssm get-parameter --name /mutualok/DATABASE_URL --with-decryption --query Parameter.Value --output text)" \
  -Atc "select current_user, pg_has_role('app_tenant','SET'), pg_has_role('app_system','SET')"
psql -d mutualok -Atc "select rolsuper, rolbypassrls, rolcanlogin from pg_roles where rolname='efb_app'"
```
Results: `efb_app|t|t` (can log in, can switch to both roles) and `f|f|t` (not superuser, no bypass,
can log in). ✅

**Pattern to remember:** set the password and save the same value in one block, then **test the login
with the saved value**. That proves the role and the stored secret agree.

## Step 3: Dump Neon ✅
Paste 1, **on its own**:
```bash
read -rsp 'Neon connection string: ' NEON_URL; echo
```
Paste 2:
```bash
NEON_URL=${NEON_URL#psql }; NEON_URL=${NEON_URL//\'/}; NEON_URL=${NEON_URL//\"/}
case "$NEON_URL" in
  postgresql://*|postgres://*)
    env -u PGHOST -u PGPORT -u PGUSER -u PGPASSWORD -u PGSSLMODE -u PGSSLROOTCERT \
      pg_dump -d "$NEON_URL" -Fc -f ~/backup/mutualok-2026-12-09.dump \
      && ls -lh ~/backup/mutualok-2026-12-09.dump \
      && echo "tables with data: $(pg_restore -l ~/backup/mutualok-2026-12-09.dump | grep -c 'TABLE DATA')" ;;
  *) echo "NOT a connection string - run Paste 1 again" ;;
esac
unset NEON_URL
```
| Part | Meaning |
| --- | --- |
| Neon URL | From Neon → Easy Form Builder → `development` → Connect, with **pooling OFF** and role **`neondb_owner`**. The direct connection, as the owner |
| `pg_dump -Fc` | **Custom format**: compressed, and `pg_restore` can pick and choose parts of it |
| `-f FILE` | Write to this file |
| `pg_restore -l FILE` | List the dump's contents (its "table of contents") without restoring |
| `grep -c 'TABLE DATA'` | Count the tables that have data entries. Expected 65 |

## Step 4: Restore into RDS ✅
```bash
pg_restore -l ~/backup/mutualok-2026-12-09.dump | grep -v 'DEFAULT ACL' > ~/backup/restore.list
pg_restore -d mutualok --no-owner -L ~/backup/restore.list ~/backup/mutualok-2026-12-09.dump 2> ~/backup/restore-errors.log
echo "errors: $(grep -c 'error:' ~/backup/restore-errors.log)"; head -20 ~/backup/restore-errors.log
```
| Part | Meaning |
| --- | --- |
| `grep -v 'DEFAULT ACL'` | Keep every line **except** default-privilege entries. They name `neondb_owner` and `cloud_admin`, which don't exist on RDS |
| `-L restore.list` | Restore only what this edited list contains |
| `--no-owner` | Skip "ALTER … OWNER TO neondb_owner". Objects are owned by whoever restores: `postgres` |
| `2> restore-errors.log` | Keep errors in a file, then count them |

**Why `--no-owner` is right here:** the app connects as `efb_app`. Row-level security does not apply to
a table's **owner**. Having `postgres` own the tables, and not `efb_app`, is exactly what the app's
startup check demands.

**Why the restore order works:** `pg_dump` puts triggers, foreign keys, "ENABLE ROW LEVEL SECURITY"
and policies *after* the data. While rows are loaded, no trigger fires and no policy filters.

## Step 5: Default privileges for future tables ✅
```bash
psql -d mutualok -v ON_ERROR_STOP=1 <<'SQL'
ALTER DEFAULT PRIVILEGES IN SCHEMA delivery GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_tenant, app_system;
ALTER DEFAULT PRIVILEGES IN SCHEMA flows    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_tenant, app_system;
ALTER DEFAULT PRIVILEGES IN SCHEMA journeys GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_tenant, app_system;
ALTER DEFAULT PRIVILEGES IN SCHEMA identity GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_runtime;
SQL
psql -d mutualok -Atc "select n.nspname||' | '||defaclacl::text from pg_default_acl d join pg_namespace n on n.oid=d.defaclnamespace order by 1"
```
On Neon these were `app_tenant=arwd/neondb_owner`. In PostgreSQL's shorthand, `a` = INSERT
(append), `r` = SELECT (read), `w` = UPDATE (write), `d` = DELETE. The check printed the same four
lines, owned by `postgres`. ✅

**Why:** when a future migration (run as `postgres`) creates a table, it automatically gets the right
grants, just like on Neon.

## Step 6: Verify by counting ✅
```bash
psql -d mutualok -At <<'SQL'
SELECT format('SELECT %L || ''='' || count(*) FROM %I.%I', schemaname||'.'||relname, schemaname, relname)
FROM pg_stat_user_tables ORDER BY schemaname, relname \gexec
SQL
psql -d mutualok -Atc "select count(*) filter (where relrowsecurity) as rls_tables from pg_class c join pg_namespace n on n.oid=c.relnamespace where n.nspname in ('identity','flows','delivery','journeys') and relkind='r'"
```
| Part | Meaning |
| --- | --- |
| `format('SELECT %L … FROM %I.%I', …)` | **Builds** one `SELECT count(*)` query per table. `%I` quotes a name safely, `%L` a text value |
| `\gexec` | psql runs every query that the first query produced |

Claude compared the output with the morning's Neon counts: 65 tables, 26,044 rows vs 26,043 (one new
`journeys.events` row written in between), and 41 row-level-security tables. ✅

## Handy: query RDS without typing the password
```bash
export PGSSLROOTCERT=/etc/mutualok/rds-ca.pem
dbq() { psql "$(aws ssm get-parameter --name /mutualok/DATABASE_URL_DIRECT --with-decryption --query Parameter.Value --output text)" "$@"; }
dbq -Atc "select status||' | '||kind||' | '||count(*) from journeys.jobs group by status, kind order by 1"
```
`dbq` reads the owner URL from Parameter Store and passes on your extra arguments (`"$@"`).
