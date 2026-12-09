# Database Concepts

## PostgreSQL basics
- A PostgreSQL **server** (your RDS instance) holds several **databases** (`postgres`, `mutualok`).
- A database holds **schemas** (namespaces: `identity`, `flows`, `delivery`, `journeys`, `drizzle`),
  and schemas hold **tables**.
- **Roles** are users and groups. They are **global to the server, not inside a database**. That is why
  `pg_dump` (one database) doesn't include them, and we created them by hand.
- **Major versions** (17, 18) change the internal format. **Minor versions** (18.3 → 18.7) are bug
  fixes. A dump restores into the same or a **newer** major version, not an older one. Hence 18, not 17.

## Roles in your app
```text
efb_app (LOGIN)  ── member of ──►  app_runtime
                                     │  (INHERIT FALSE, SET TRUE)
                                     ├──► app_tenant   (can SET ROLE to it)
                                     └──► app_system   (can SET ROLE to it)
postgres (owner of all tables; migrations only)
```
- **INHERIT:** do I automatically have the other role's rights? **SET:** may I switch to it
  (`SET ROLE`)?
- `efb_app` inherits `app_runtime`'s rights: it can use the `identity` schema directly.
- `app_runtime` may only **switch** to `app_tenant` or `app_system`; it does not inherit them. The code
  switches inside a transaction for one organisation's work (`inOrganisation` / `asSystem` in the
  project's `tenancy.ts`).
- **Why not just log in as the owner?** Row-level security does **not** apply to a table's owner or to
  roles with `BYPASSRLS`. The API checks this at start-up and refuses to run in production as such a
  role.

## Row-level security (RLS)
- Normal permissions say "may this role read table X?". **RLS** adds "…and which **rows**?".
- A **policy** on a tenant table says roughly "only rows whose `organization_id` equals the
  organisation set for this transaction".
- Even if the code had a bug and forgot a `WHERE organization_id = …`, the database would still not
  return another organisation's rows. Defence in depth.
- 41 tables have it. The check `select count(*) filter (where relrowsecurity) …` returned 41 on both
  sides.

## Grants and default privileges
- `GRANT SELECT, INSERT, UPDATE, DELETE ON table TO app_tenant` = that role may do those things.
- `ALTER DEFAULT PRIVILEGES IN SCHEMA flows GRANT … TO app_tenant` = **future** tables created (by
  this role, in this schema) get those grants automatically. Without it, the next migration's new
  table would be unreadable to the app.
- `arwd` in `pg_default_acl` output = **a**ppend (INSERT), **r**ead (SELECT), **w**rite (UPDATE),
  **d**elete.

## Migrations
- **A migration** is a numbered SQL file that changes the schema (create a table, add a column). The
  project has one folder per module (61 files in total).
- A **history table** (`drizzle.identity_migrations` and the others) records which have run.
  `migrate.js` runs only the missing ones. After the restore, the history came along, so ✓ for all,
  and nothing ran.
- **The project's rules:** never edit an applied migration; run migrations as a deploy step, as the
  owner, after a backup; never on every app start.

## Dump and restore
| Tool | What it does |
| --- | --- |
| `pg_dump` | Writes one database to a file: schemas, tables, data, indexes, triggers, policies, grants |
| `-Fc` (custom format) | Compressed; `pg_restore` can list it and restore selectively |
| `pg_restore -l` | Lists the contents (the "TOC") |
| `pg_restore -L list` | Restores only the items in your edited list (we dropped `DEFAULT ACL`) |
| `--no-owner` | Don't try to give objects to the original owner (`neondb_owner` doesn't exist on RDS) |

**Order inside a dump:** "pre-data" (tables), then "data", then "post-data" (indexes, constraints,
triggers, RLS enable, policies). So triggers and foreign keys don't get in the way while rows load.

**Verification is part of the job:** compare row counts, RLS count and default privileges with the
source. A restore that "finished" is not proof. Remember the first dump, which was of the empty
database.

## Connection strings
```text
postgresql://USER:PASSWORD@HOST:5432/DATABASE?sslmode=verify-full
```
- Special characters in the password must be URL-encoded (`encodeURIComponent`).
- **Pooled vs direct:** Neon offers a *pooler* host (`-pooler`) for many short app connections, and a
  direct host for tools like `pg_dump` and migrations. RDS has only direct connections.
- **`sslmode`:**

| Value | Encrypts | Checks certificate | Checks host name |
| --- | --- | --- | --- |
| `require` | ✅ | ❌ (libpq: ✅ if a root certificate file is present) | ❌ |
| `verify-ca` | ✅ | ✅ | ❌ |
| `verify-full` | ✅ | ✅ | ✅ ← used |

- To verify, the client needs the CA. For `psql` that is `PGSSLROOTCERT=/etc/mutualok/rds-ca.pem`; for
  Node it is `NODE_EXTRA_CA_CERTS=/etc/mutualok/rds-ca.pem`.
- The trap from error E11: a root certificate file set in the environment also applies to *other*
  servers (Neon), whose certificate comes from a different CA.

## Managed database features you rely on
- **Automated backups and point-in-time restore** (RDS). The Neon equivalent is **branches** and
  history.
- **Encryption at rest** (RDS, enabled).
- **Minor version upgrades** applied automatically in the maintenance window.
