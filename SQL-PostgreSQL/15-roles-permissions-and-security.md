# PostgreSQL Roles, Permissions and Security

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The security model at a glance](#1-the-security-model-at-a-glance)
2. [Roles: users and groups](#2-roles-users-and-groups)
3. [GRANT and REVOKE](#3-grant-and-revoke)
4. [Default privileges](#4-default-privileges)
5. [Schemas and search_path](#5-schemas-and-search_path)
6. [Row level security](#6-row-level-security)
7. [Authentication: pg_hba.conf](#7-authentication-pg_hbaconf)
8. [Passwords and SCRAM](#8-passwords-and-scram)
9. [SSL/TLS](#9-ssltls)
10. [SQL injection and parameterized queries](#10-sql-injection-and-parameterized-queries)
11. [Secrets management](#11-secrets-management)
12. [Encryption](#12-encryption)
13. [Auditing](#13-auditing)
14. [Least privilege for applications](#14-least-privilege-for-applications)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. The security model at a glance

Securing a PostgreSQL deployment means defending several layers. Each answers a different question:

| Layer | Question | PostgreSQL mechanism |
|---|---|---|
| Network | Who can reach the server at all? | `listen_addresses`, firewall, VPC, security groups |
| Authentication | Who are you? | `pg_hba.conf`, SCRAM, certificates, LDAP, cloud IAM |
| Transport | Can anyone eavesdrop? | SSL/TLS |
| Authorization | What may you do? | roles, `GRANT`/`REVOKE`, schemas, row level security |
| Input | Can the query be hijacked? | parameterized queries, least privilege |
| Data | What if the disk or backup is stolen? | disk/volume encryption, column encryption, encrypted backups |
| Accountability | Who did what? | logging, `pgaudit`, audit tables |

The golden rule that ties them together is **least privilege**: every person and service gets only the permissions it needs, and nothing connects as a superuser except for administration.

Examples in this note were run on PostgreSQL 18.4 in a scratch cluster (a role named `suryamm` is the local superuser there; in your cluster it is likely `postgres`). Items we could not run locally are marked "unverified locally".

---

## 2. Roles: users and groups

PostgreSQL has a single concept, the **role**. A role can own objects, hold privileges, log in, and contain other roles. "User" is just a role with `LOGIN`; "group" is just a role that other roles are members of.

```sql
CREATE ROLE app_owner     NOLOGIN;                 -- owns the schema and tables
CREATE ROLE app_readonly  NOLOGIN;                 -- group: may only read
CREATE ROLE app_readwrite NOLOGIN;                 -- group: may read and write
CREATE ROLE web_app LOGIN PASSWORD 'change-me' CONNECTION LIMIT 20;   -- the application
CREATE ROLE analyst LOGIN PASSWORD 'change-me2' IN ROLE app_readonly;  -- a person
GRANT app_readwrite TO web_app;                    -- web_app inherits readwrite rights
```

Check the result:

```sql
SELECT rolname, rolcanlogin, rolsuper, rolinherit, rolconnlimit
FROM pg_roles WHERE rolname IN ('app_owner','app_readonly','app_readwrite','web_app','analyst')
ORDER BY 1;
```

```text
    rolname    | rolcanlogin | rolsuper | rolinherit | rolconnlimit 
---------------+-------------+----------+------------+--------------
 analyst       | t           | f        | t          |           -1
 app_owner     | f           | f        | t          |           -1
 app_readonly  | f           | f        | t          |           -1
 app_readwrite | f           | f        | t          |           -1
 web_app       | t           | f        | t          |           20
(5 rows)
```

The important role attributes:

| Attribute | Meaning | Advice |
|---|---|---|
| `LOGIN` | may connect | only on roles used by people or services |
| `SUPERUSER` | bypasses **all** checks | keep to one or two admin accounts; never used by apps |
| `CREATEDB`, `CREATEROLE` | may create databases or roles | give to provisioning tooling only |
| `REPLICATION` | may stream WAL | only the replication role |
| `BYPASSRLS` | ignores row level security | only admin/backup roles |
| `CONNECTION LIMIT n` | max concurrent sessions | use for each service role |
| `VALID UNTIL 'ts'` | password expiry | useful for temporary access |
| `INHERIT` / `NOINHERIT` | member automatically gets the group's privileges | default is inherit |

Common patterns and facts:

- **Group roles**: create `NOLOGIN` roles that hold privileges (`app_readonly`, `app_readwrite`), then grant them to login roles. When a person leaves, you drop one login role instead of revoking dozens of grants.
- **`SET ROLE`** lets a session temporarily act as another role it is a member of; `current_user` changes, `session_user` stays the login:

```sql
SET ROLE analyst;
SELECT current_user, session_user;
```

```text
 current_user | session_user 
--------------+--------------
 analyst      | suryamm
(1 row)
```

(We switched from a superuser session; a normal user can only `SET ROLE` to roles it belongs to.) Use `RESET ROLE` to go back. `SET ROLE` is the best way to test what a role can do.

- **Predefined roles** exist for common needs, so you do not hand out superuser: `pg_read_all_data`, `pg_write_all_data`, `pg_monitor` (read statistics views), `pg_read_all_settings`, `pg_stat_scan_tables`, `pg_signal_backend` (cancel other sessions), `pg_read_server_files` (dangerous). We granted one to the analyst to see it work:

```sql
GRANT pg_read_all_data TO analyst;
SELECT roleid::regrole, member::regrole, inherit_option, admin_option
FROM pg_auth_members WHERE member = 'analyst'::regrole ORDER BY 1;
```

```text
      roleid      | member  | inherit_option | admin_option 
------------------+---------+----------------+--------------
 pg_read_all_data | analyst | t              | f
 app_readonly     | analyst | t              | f
(2 rows)
```

After this grant, `SET ROLE analyst; SELECT count(*) FROM public.customers;` returned 102, although the analyst has no table privileges on `public`. `pg_read_all_data` is a blunt tool: it reads every table in every schema, bypassing per-table grants. Prefer explicit grants for application roles, and use `pg_monitor` for monitoring tools. (We then revoked it again.)

Dropping a role fails while it still owns objects or holds privileges. Use `REASSIGN OWNED BY old_role TO new_role; DROP OWNED BY old_role; DROP ROLE old_role;` (run in each database).

Common mistakes:

- Running the application as the `postgres` superuser "because it works". A single SQL injection then owns the whole server.
- Sharing one role between many services, so you cannot revoke or audit one of them.
- Granting privileges to individual login roles instead of group roles.
- Forgetting that `ALTER ROLE ... PASSWORD` on a command line can land in `psql` history and logs; use `\password rolename` in psql, which hashes on the client.

---

## 3. GRANT and REVOKE

New objects are private to their owner (plus superusers). Privileges are added with `GRANT` and removed with `REVOKE`.

### Object privileges

| Object | Privileges |
|---|---|
| Table | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` (PostgreSQL 17+: vacuum, analyze, etc.) |
| Column | `SELECT`, `INSERT`, `UPDATE`, `REFERENCES` on listed columns |
| Sequence | `USAGE` (use `nextval`), `SELECT` (read `currval`), `UPDATE` |
| Schema | `USAGE` (look up objects in it), `CREATE` (make objects in it) |
| Database | `CONNECT`, `CREATE`, `TEMPORARY` |
| Function | `EXECUTE` |

Two layers must both allow access: the role needs `USAGE` on the **schema** *and* the right privilege on the **table**. Forgetting schema `USAGE` is the classic "permission denied for schema" surprise.

We build the schema, owned by a dedicated role:

```sql
CREATE SCHEMA app AUTHORIZATION app_owner;
GRANT USAGE ON SCHEMA app TO app_readonly, app_readwrite;

SET ROLE app_owner;
CREATE TABLE app.notes (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, body text);
INSERT INTO app.notes (body) VALUES ('hello');
RESET ROLE;

GRANT SELECT ON ALL TABLES IN SCHEMA app TO app_readonly;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA app TO app_readwrite;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA app TO app_readwrite;
```

`GRANT ... ON ALL TABLES IN SCHEMA` affects the tables that exist *now*; tables created later need default privileges (section 4).

Now test as the analyst (read-only) and as the application:

```sql
SET ROLE analyst;
SELECT * FROM app.notes;
INSERT INTO app.notes (body) VALUES ('nope');
SELECT * FROM public.customers LIMIT 1;
RESET ROLE;
```

```text
 id | body  
----+-------
  1 | hello
(1 row)

ERROR:  permission denied for table notes
ERROR:  permission denied for schema public
```

(The last error appears because we removed access to the `public` schema, see section 5.) And as the application role:

```sql
SET ROLE web_app;
INSERT INTO app.notes (body) VALUES ('from web_app');
DELETE FROM app.notes WHERE body = 'from web_app';
CREATE TABLE app.x (a int);
RESET ROLE;
```

```text
INSERT 0 1
DELETE 1
ERROR:  permission denied for schema app
```

The application can read and write data but cannot change the structure (`CREATE` needs schema `CREATE`, which only the owner has). That is exactly what we want: schema changes belong to the migration tool, not to the running app.

### Inspecting privileges

```sql
SELECT has_table_privilege('analyst', 'app.notes', 'SELECT') AS can_select,
       has_table_privilege('analyst', 'app.notes', 'INSERT') AS can_insert;
```

```text
 can_select | can_insert 
------------+------------
 t          | f
(1 row)
```

In `psql`, `\dp app.*` shows the access privilege strings:

```text
 Schema |     Name     |   Type   |      Access privileges       
--------+--------------+----------+------------------------------
 app    | notes        | table    | app_owner=arwdDxtm/app_owner+
        |              |          | app_readonly=r/app_owner    +
        |              |          | app_readwrite=arwd/app_owner
 app    | notes_id_seq | sequence | app_owner=rwU/app_owner     +
        |              |          | app_readwrite=U/app_owner
```

Read it as `grantee=privileges/grantor`. Letters: `r` SELECT (read), `w` UPDATE (write), `a` INSERT (append), `d` DELETE, `D` TRUNCATE, `x` REFERENCES, `t` TRIGGER, `m` MAINTAIN, `U` USAGE. A missing grantee name (an `=r/...` entry) means `PUBLIC`.

### REVOKE

```sql
REVOKE INSERT ON app.notes FROM app_readwrite;
SELECT grantee, privilege_type FROM information_schema.role_table_grants
WHERE table_schema = 'app' AND table_name = 'notes' AND grantee LIKE 'app_read%'
ORDER BY 1, 2;
```

```text
    grantee    | privilege_type 
---------------+----------------
 app_readonly  | SELECT
 app_readwrite | DELETE
 app_readwrite | SELECT
 app_readwrite | UPDATE
(4 rows)
```

`REVOKE` only removes what was granted *to that exact grantee*. If a user can still do something, check whether it comes through another role, through `PUBLIC`, or through ownership.

### Column-level privileges

You can expose only some columns, for example to a reporting role that must not see email addresses:

```sql
GRANT USAGE ON SCHEMA public TO app_readonly;
GRANT SELECT (id, name, country) ON public.customers TO app_readonly;

SET ROLE analyst;
SELECT id, name FROM public.customers LIMIT 2;
SELECT email FROM public.customers LIMIT 2;
RESET ROLE;
```

```text
 id |    name    
----+------------
  1 | Customer 1
  2 | Customer 2
(2 rows)

ERROR:  permission denied for table customers
```

Note that `SELECT *` fails for such a role because it includes forbidden columns; list the columns explicitly.

### PUBLIC

`PUBLIC` is a pseudo-role meaning "everyone". Some privileges are granted to `PUBLIC` by default: `CONNECT` and `TEMPORARY` on databases, `USAGE` on the `public` schema, and `EXECUTE` on new functions. Lock down what you do not want shared:

```sql
REVOKE ALL ON DATABASE shop FROM PUBLIC;           -- then grant CONNECT explicitly
REVOKE ALL ON SCHEMA public FROM PUBLIC;
REVOKE EXECUTE ON FUNCTION some_function() FROM PUBLIC;
```

### WITH GRANT OPTION and ownership

`GRANT ... WITH GRANT OPTION` lets the grantee pass the privilege on. Avoid it except in tightly controlled administrative setups. Owners can always do everything on their objects (and can revoke their own privileges, which makes the object hard to manage; do not).

---

## 4. Default privileges

A frequent source of confusion: you granted `SELECT` on all tables, then someone created a new table, and the read-only role cannot see it. `GRANT ... ON ALL TABLES` is a one-time snapshot.

`ALTER DEFAULT PRIVILEGES` defines what privileges **future** objects created by a given role automatically receive:

```sql
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
  GRANT SELECT ON TABLES TO app_readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_readwrite;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
  GRANT USAGE ON SEQUENCES TO app_readwrite;

SET ROLE app_owner;
CREATE TABLE app.tags (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, label text);
RESET ROLE;
```

The new table `app.tags` picked up the grants without any further statement (`\dp app.*` showed `app_readonly=r/app_owner` and `app_readwrite=arwd/app_owner` on it), and `\ddp` lists the defaults:

```text
                  Default access privileges
   Owner   | Schema |   Type   |      Access privileges       
-----------+--------+----------+------------------------------
 app_owner | app    | sequence | app_readwrite=U/app_owner
 app_owner | app    | table    | app_readonly=r/app_owner    +
           |        |          | app_readwrite=arwd/app_owner
(2 rows)
```

The rule that bites people: default privileges apply only to objects created **by the role named in `FOR ROLE`** (or the current role if omitted). If a migration runs as a different role, the defaults do not fire. So: one role owns the schema and runs all migrations (`app_owner`), and you set default privileges for exactly that role.

---

## 5. Schemas and search_path

A **schema** is a namespace inside a database. `app.notes` and `public.notes` can both exist. Schemas help you organize (one per module), separate ownership, and apply privileges to groups of objects.

When you write an unqualified name like `notes`, PostgreSQL looks through the **search_path**, a list of schemas, in order:

```sql
SHOW search_path;
```

```text
   search_path   
-----------------
 "$user", public
```

The default is the schema named like the current user (if it exists), then `public`. You can change it for a session, a role or a database:

```sql
SET search_path = app, public;
ALTER ROLE web_app SET search_path = app;
ALTER DATABASE shop SET search_path = app, public;
```

After `ALTER DATABASE shop SET search_path = app, public;` a new connection to `shop` shows `app, public`. Our `web_app` can now write `SELECT * FROM notes` without the prefix.

### The public schema and its history

Until PostgreSQL 14, every role could create objects in `public` by default. That enabled **search_path attacks**: a malicious user creates a function or table in `public` that shadows a built-in one (or one in a later schema), then waits for a privileged user to run an unqualified call. Since PostgreSQL 15, `CREATE` on `public` is no longer granted to everyone, and `public` is owned by `pg_database_owner`. Still, a hardened setup does this explicitly:

```sql
REVOKE CREATE ON SCHEMA public FROM PUBLIC;   -- (already the default from PG15)
-- or stricter: do not use public for application objects at all
REVOKE ALL ON SCHEMA public FROM PUBLIC;
```

### SECURITY DEFINER and search_path

A function marked `SECURITY DEFINER` runs with the **owner's** privileges, a useful way to expose a controlled operation (for example "read one note") to a role that has no table access. Because it runs with elevated rights, always pin its `search_path`, and revoke `EXECUTE` from `PUBLIC`:

```sql
CREATE FUNCTION app.get_note(p int) RETURNS text
LANGUAGE sql SECURITY DEFINER SET search_path = app, pg_temp
AS $$ SELECT body FROM app.notes WHERE id = p $$;

REVOKE ALL ON FUNCTION app.get_note(int) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION app.get_note(int) TO web_app;
```

As `web_app` the call returns `hello`. As `analyst` (no `EXECUTE`), it fails:

```text
ERROR:  permission denied for function get_note
```

`pg_temp` at the end of the list keeps temporary-schema objects from shadowing real ones.

### Schemas for multi-tenancy

Schema-per-tenant is one multi-tenant design (each customer gets a schema with identical tables). It gives strong isolation but does not scale to tens of thousands of tenants (catalog size, migrations that must run per schema). The alternative is a shared schema with a `tenant_id` column and row level security (next section). Choose before you have customers.

---

## 6. Row level security

Privileges decide *which tables or columns* a role may touch. **Row level security (RLS)** decides *which rows*. It is the right tool when many users or tenants share one table and each may see only their own rows.

We use a multi-tenant `invoices` table:

```sql
CREATE TABLE app.invoices (
  id        int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  tenant_id int NOT NULL,
  amount    numeric(10,2) NOT NULL,
  note      text
);
INSERT INTO app.invoices (tenant_id, amount, note)
VALUES (1, 100, 'acme a'), (1, 250, 'acme b'), (2, 75, 'globex a'), (3, 10, 'initech a');
GRANT SELECT, INSERT, UPDATE, DELETE ON app.invoices TO app_readwrite;
GRANT USAGE ON SEQUENCE app.invoices_id_seq TO app_readwrite;
```

Enable RLS and define a policy that compares each row's `tenant_id` with a per-session setting:

```sql
ALTER TABLE app.invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.invoices FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON app.invoices
  USING      (tenant_id = current_setting('app.tenant_id')::int)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::int);
```

- `USING` is the visibility rule: it filters rows for `SELECT`, `UPDATE`, and `DELETE`.
- `WITH CHECK` is the write rule: it rejects new or changed rows that would violate the condition. If omitted, `USING` is used for both.
- `ENABLE` turns RLS on. Without any policy, a role subject to RLS sees **nothing** (default deny).
- `FORCE` makes the rule apply to the table owner too. Without it, the owner bypasses RLS.
- Roles with `BYPASSRLS` and superusers always bypass.

What happens when the session forgets to set the tenant? With the strict form `current_setting('app.tenant_id')` it raises an error, a fail-closed behavior that makes the bug loud:

```sql
SET ROLE web_app;
SELECT * FROM app.invoices;
```

```text
ERROR:  unrecognized configuration parameter "app.tenant_id"
```

(With `current_setting('app.tenant_id', true)` an unset variable returns `NULL`, which matches no rows, so you silently get zero rows. Both fail closed; the error is easier to notice, the NULL is friendlier to pooled connections that previously set the variable.)

Now set the tenant and use the table:

```sql
SET ROLE web_app;
SET app.tenant_id = '1';

SELECT * FROM app.invoices ORDER BY id;
INSERT INTO app.invoices (tenant_id, amount, note) VALUES (2, 5, 'sneaky');
INSERT INTO app.invoices (tenant_id, amount, note) VALUES (1, 5, 'legit') RETURNING id, tenant_id;
UPDATE app.invoices SET amount = 0 WHERE tenant_id = 2;
DELETE FROM app.invoices WHERE id = 3;
```

```text
 id | tenant_id | amount |  note  
----+-----------+--------+--------
  1 |         1 | 100.00 | acme a
  2 |         1 | 250.00 | acme b
(2 rows)

ERROR:  new row violates row-level security policy for table "invoices"

 id | tenant_id 
----+-----------
  6 |         1
(1 row)

UPDATE 0
DELETE 0
```

Interpreting this:

- Tenant 1 sees only its two rows.
- Inserting a row for tenant 2 is rejected by `WITH CHECK`.
- The update and delete of other tenants' rows report `0` rows: those rows are invisible, so there is nothing to modify. No error, which is deliberate: the existence of the rows is not revealed.
- The id of the legit insert is 6, not 5: the rejected insert still consumed a sequence value. Sequences are not rolled back.

Show how the policy appears in the plan; it is just an added filter, so it can use indexes (index `tenant_id`):

```sql
EXPLAIN (COSTS OFF) SELECT * FROM app.invoices;
```

```text
                                QUERY PLAN                                 
---------------------------------------------------------------------------
 Seq Scan on invoices
   Filter: (tenant_id = (current_setting('app.tenant_id'::text))::integer)
```

Switch tenant safely inside a transaction, which is how a connection pool should do it:

```sql
BEGIN;
SET LOCAL app.tenant_id = '2';
SELECT * FROM app.invoices;
COMMIT;
```

```text
 id | tenant_id | amount |   note   
----+-----------+--------+----------
  3 |         2 |  75.00 | globex a
```

`SET LOCAL` lasts until the end of the transaction. With a transaction-mode pooler (PgBouncer, note 17) a plain `SET` would leak to the next client that reuses the connection, a serious data leak. Always `SET LOCAL` or `SELECT set_config('app.tenant_id', '2', true)` (the `true` makes it local).

Inspecting RLS state:

```sql
SELECT relname, relrowsecurity, relforcerowsecurity FROM pg_class WHERE relname = 'invoices';
SELECT policyname, cmd, qual, with_check FROM pg_policies WHERE tablename = 'invoices';
```

```text
 relname  | relrowsecurity | relforcerowsecurity 
----------+----------------+---------------------
 invoices | t              | t
```

Pitfalls:

- The superuser sees all rows (our superuser count was 5: the four seeded rows plus the legit one). Test with a normal role, not as the superuser or owner.
- Policies can be `PERMISSIVE` (default; combined with OR) or `RESTRICTIVE` (combined with AND). Use a restrictive policy for rules that must always hold on top of the others.
- Policies are per command (`FOR SELECT`, `FOR INSERT`, ...) when you need different read and write rules.
- Foreign keys and unique constraints are checked by the system regardless of RLS, which can leak whether a key exists. Plan for that.
- Views run with the owner's rights unless created `WITH (security_invoker = true)` (PostgreSQL 15+). Use `security_invoker` so that RLS applies to the caller.
- RLS is a safety net, not a substitute for correct application logic or for indexes.

---

## 7. Authentication: pg_hba.conf

Authentication is controlled by **`pg_hba.conf`** (host-based authentication). Each line is a rule; the server uses the **first line that matches** the connection type, database, user and client address, and then applies its method. If none matches, the connection is refused.

Format:

```text
# TYPE      DATABASE   USER       ADDRESS          METHOD   [OPTIONS]
local       all        postgres                    peer
local       all        all                         scram-sha-256
hostssl     shop       web_app    10.0.1.0/24      scram-sha-256
host        all        all        0.0.0.0/0        reject
hostssl     replication replicator 10.0.2.5/32     scram-sha-256
```

| Field | Values |
|---|---|
| TYPE | `local` (Unix socket), `host` (TCP, with or without TLS), `hostssl` (TLS only), `hostnossl`, `hostgssenc` |
| DATABASE | name, `all`, `sameuser`, `replication` (replication connections) |
| USER | role name, `all`, `+group` |
| ADDRESS | CIDR range or hostname |
| METHOD | `scram-sha-256` (recommended), `peer` (OS username equals role, local only), `cert` (client certificate), `ldap`, `gss`, `md5` (legacy), `password` (cleartext, never), `trust` (no authentication, never in production), `reject` |

A fresh `initdb` cluster created with `-A trust` (as our scratch cluster was, for convenience) has rules like these; you can read the parsed file from SQL, including syntax errors:

```sql
SELECT rule_number, type, database, user_name, address, auth_method, error
FROM pg_hba_file_rules;
```

```text
 rule_number | type  |   database    | user_name |  address  | auth_method | error 
-------------+-------+---------------+-----------+-----------+-------------+-------
           1 | local | {all}         | {all}     |           | trust       | 
           2 | host  | {all}         | {all}     | 127.0.0.1 | trust       | 
           3 | host  | {all}         | {all}     | ::1       | trust       | 
           4 | local | {replication} | {all}     |           | trust       | 
           5 | host  | {replication} | {all}     | 127.0.0.1 | trust       | 
           6 | host  | {replication} | {all}     | ::1       | trust       | 
```

`trust` lets anyone who can reach the socket log in as any user. That is fine for a throwaway local cluster and a catastrophe on a server.

To prove how rule order and `hostssl` work, we put these two lines first in our scratch `pg_hba.conf` and reloaded the server:

```text
hostssl shop web_app 127.0.0.1/32 scram-sha-256
host    all  web_app 127.0.0.1/32 reject
```

Results of four connection attempts as `web_app` over TCP (messages from the real server):

```text
sslmode=require, correct password, database shop  ->  connected (TLSv1.3)
sslmode=disable, database shop      -> FATAL: pg_hba.conf rejects connection for host "127.0.0.1", user "web_app", database "shop", no encryption
sslmode=require, wrong password     -> FATAL: password authentication failed for user "web_app"
sslmode=require, database postgres  -> FATAL: pg_hba.conf rejects connection for host "127.0.0.1", user "web_app", database "postgres", SSL encryption
```

The rules did exactly what they say: `web_app` may reach only database `shop`, only with TLS, and only with the right password. The server log explains the match: `Connection matched file ".../pg_hba.conf" line 1: "hostssl shop web_app 127.0.0.1/32 scram-sha-256"`.

Practical advice:

- Put specific rules before general ones, and end with a `reject` or be sure the default is reject.
- Reload after editing (`SELECT pg_reload_conf();`), then check `pg_hba_file_rules` for an `error` column. A typo in the file can lock you out; keep a superuser `local ... peer` rule and an SSH session.
- Never `host all all 0.0.0.0/0 ...` over the internet. Restrict to your VPC CIDR or use a private network and security groups. Binding: `listen_addresses = 'localhost'` by default; widen it deliberately.
- Use `peer` for local admin tasks, and `scram-sha-256` everywhere else.
- Managed services (RDS, Supabase, Neon) replace `pg_hba.conf` with network rules and their own authentication layer.

---

## 8. Passwords and SCRAM

Passwords are stored hashed in `pg_authid` (superuser-only). The recommended scheme is **SCRAM-SHA-256**, controlled by `password_encryption` (default since PostgreSQL 14):

```sql
SHOW password_encryption;
SELECT left(rolpassword, 14) AS prefix FROM pg_authid WHERE rolname = 'web_app';
```

```text
 password_encryption 
---------------------
 scram-sha-256

     prefix     
----------------
 SCRAM-SHA-256$
```

Why SCRAM beats the legacy `md5` method:

- The password never crosses the network, not even hashed in a replayable form; a salted challenge-response proves knowledge of it.
- The stored verifier is salted and iterated, so a stolen `pg_authid` is expensive to brute force. (`md5` hashes are unsalted per user and directly usable to authenticate.)
- Channel binding (`channel_binding=require` on the client) protects against some man-in-the-middle attacks when combined with TLS.

Migrating from md5: set `password_encryption = 'scram-sha-256'`, then have each user set their password again (`\password`), and finally change `pg_hba.conf` entries from `md5` to `scram-sha-256`. A role whose stored verifier is still md5 cannot log in with a `scram-sha-256` rule.

Other good practices:

- Set the password interactively with `\password web_app` (the client hashes it) instead of `ALTER ROLE ... PASSWORD '...'` in scripts.
- Use `VALID UNTIL` for temporary accounts: `ALTER ROLE contractor VALID UNTIL '2026-12-31';`.
- Prefer certificate or cloud-IAM authentication for services (RDS IAM auth, Cloud SQL IAM), and short-lived tokens over long-lived passwords.
- Use passwords that are generated, long and unique per service. Never reuse the same password across environments.
- Enable `passwordcheck` (contrib extension, unverified locally) or enforce strength in your provisioning tooling.

---

## 9. SSL/TLS

TLS encrypts the connection between client and server, preventing eavesdropping and tampering. Enable it on the server:

```text
# postgresql.conf
ssl = on
ssl_cert_file = 'server.crt'
ssl_key_file  = 'server.key'          # must be chmod 600
ssl_min_protocol_version = 'TLSv1.2'  # default; TLSv1.3 where all clients support it
```

We generated a self-signed certificate with `openssl req -new -x509 -days 30 -nodes -text -out server.crt -keyout server.key -subj "/CN=localhost"`, set those parameters, and restarted. A client then confirms the session is encrypted:

```sql
SELECT ssl, version, cipher FROM pg_stat_ssl WHERE pid = pg_backend_pid();
```

```text
 ssl | version |         cipher         
-----+---------+------------------------
 t   | TLSv1.3 | TLS_AES_256_GCM_SHA384
```

The client chooses how strict to be with `sslmode`:

| sslmode | Encrypts | Verifies server identity |
|---|---|---|
| `disable` | no | no |
| `prefer` (default) | if the server supports it | no |
| `require` | yes | no (vulnerable to man-in-the-middle) |
| `verify-ca` | yes | certificate signed by a trusted CA |
| `verify-full` | yes | CA **and** hostname match |

Use `sslmode=verify-full` with `sslrootcert` pointing to your CA bundle in production. We tried `verify-full` against our self-signed server and the client refused, as it should:

```text
psql: error: connection to server at "127.0.0.1", port 54403 failed: root certificate file "/Users/suryamm/.postgresql/root.crt" does not exist
Either provide the file, use the system's trusted roots with sslrootcert=system, or change sslmode to disable server certificate verification.
```

Common mistakes: leaving the default `prefer` (silently falls back to plaintext), using `require` and believing it checks the server, and not rotating certificates (a certificate that expires at 3 a.m. is an outage). Managed services give you a CA bundle to download; use it. Mutual TLS (client certificates with `cert` authentication in `pg_hba.conf`) is available for service-to-service links (configuration not run locally).

---

## 10. SQL injection and parameterized queries

**SQL injection** happens when user input is pasted into SQL text, so data is parsed as code. Consider a login lookup built by string concatenation, in a table with an admin user:

```sql
CREATE TABLE users_demo (id int, username text, is_admin boolean);
INSERT INTO users_demo VALUES (1, 'alice', false), (2, 'root', true);
```

The application builds: `"SELECT id, username FROM users_demo WHERE username = '" + input + "'"`. With the input `x' OR '1'='1`, the database receives:

```sql
SELECT id, username FROM users_demo WHERE username = 'x' OR '1'='1';
```

```text
 id | username 
----+----------
  1 | alice
  2 | root
(2 rows)
```

Every user is returned. Worse payloads add `; DROP TABLE ...`, `UNION SELECT` against other tables, or time-delay probes. The cure is to keep the SQL text and the values separate: a **parameterized query** (prepared statement) sends the SQL with placeholders (`$1`) and the values in a separate protocol message. The server never parses the value as SQL:

```sql
PREPARE q(text) AS SELECT id, username FROM users_demo WHERE username = $1;
EXECUTE q('x'' OR ''1''=''1');
```

```text
 id | username 
----+----------
(0 rows)
```

The attack string is just a username that does not exist. Inside PL/pgSQL the same distinction exists between concatenating, quoting, and using parameters; we ran all three with the malicious input:

```sql
DO $$
DECLARE r text := 'x'' OR ''1''=''1'; n int;
BEGIN
  EXECUTE 'SELECT count(*) FROM users_demo WHERE username = ''' || r || '''' INTO n;
  RAISE NOTICE 'concatenated: % rows', n;
  EXECUTE 'SELECT count(*) FROM users_demo WHERE username = ' || quote_literal(r) INTO n;
  RAISE NOTICE 'quote_literal: % rows', n;
  EXECUTE 'SELECT count(*) FROM users_demo WHERE username = $1' INTO n USING r;
  RAISE NOTICE 'USING: % rows', n;
END $$;
```

```text
NOTICE:  concatenated: 2 rows
NOTICE:  quote_literal: 0 rows
NOTICE:  USING: 0 rows
```

Concatenation leaks both rows; `quote_literal` and `USING` are safe. In application code the pattern is always the same placeholder-plus-values call (details in note 17):

```javascript
// node-postgres: safe
await pool.query('SELECT id, username FROM users WHERE username = $1', [username]);
// UNSAFE: never do this
await pool.query(`SELECT id, username FROM users WHERE username = '${username}'`);
```

```python
# psycopg 3: safe
cur.execute("SELECT id, username FROM users WHERE username = %s", (username,))
```

(Client-library snippets are shown for pattern; unverified locally.)

What parameters **cannot** do: they stand in for values, not identifiers or keywords. You cannot parameterize a table name, column name, `ORDER BY` direction or `LIMIT` keyword. When you need a dynamic identifier (sorting by a user-chosen column), validate against an allowlist in code, or build it with `format('%I', ...)`:

```sql
SELECT format('SELECT * FROM %I WHERE id = %L', 'users_demo', '1; DROP TABLE x');
```

```text
                        format                         
-------------------------------------------------------
 SELECT * FROM users_demo WHERE id = '1; DROP TABLE x'
```

`%I` quotes an identifier and `%L` quotes a literal, so the malicious text stays a string.

Defense in depth, because injection bugs still happen:

1. Run the application with a **least-privilege** role: no `DROP`, no `CREATE`, no superuser, no access to `pg_authid`. An injection then reads or writes only what the app role can.
2. Use RLS so that even a hijacked query only sees one tenant's rows.
3. Set `statement_timeout` for application roles.
4. Use an ORM or query builder that parameterizes by default, but be careful with its "raw SQL" escape hatches (`$queryRawUnsafe`, `sequelize.query` with interpolation, `text(f"...")`).
5. Validate input types (numbers, UUIDs, enums) before they reach the database.
6. Log database errors server-side and return generic errors to clients, since SQL error messages help attackers.

Common mistake: believing that escaping or "sanitizing" quotes by hand is enough. Use parameters.

---

## 11. Secrets management

Database credentials are secrets. Rules:

- **Never commit** passwords or connection strings to Git. Add `.env` to `.gitignore`, and use a secret scanner (gitleaks, trufflehog, GitHub secret scanning) in CI. If one is ever committed, rotate it; deleting the commit is not enough.
- Provide them to the app through the environment or a secret manager (AWS Secrets Manager, GCP Secret Manager, HashiCorp Vault, Kubernetes secrets with encryption at rest), not baked into images.
- Use **different credentials per environment** (dev, staging, production) and per service.
- **Rotate** them. Dynamic secrets (Vault's database engine, cloud IAM tokens) create short-lived roles per workload and remove the rotation burden.
- Do not log connection strings. Mask passwords in error messages and in `pg_stat_activity.query`.
- A `~/.pgpass` file (mode 0600) or `PGPASSFILE` keeps passwords off the command line: a password in `psql postgres://user:pass@host/db` is visible in the process list and shell history. `\password` and `PGPASSWORD` have their own caveats; the password file is the better option for interactive use.
- Keep `log_statement = 'ddl'` or `'none'` rather than `'all'` if statements can contain secrets (for example `ALTER ROLE ... PASSWORD`), or set `log_parameter_max_length = 0`.

---

## 12. Encryption

Encryption protects different threats at different layers:

| Threat | Protection |
|---|---|
| Network sniffing | TLS (section 9) |
| Stolen disk or snapshot | volume or file system encryption (LUKS, dm-crypt, EBS/RDS/Cloud SQL "encryption at rest") |
| Stolen backup file | encrypt backups (`pg_dump` piped to `gpg` or `age`, `pgBackRest` repo encryption, encrypted S3 buckets) |
| A DBA or SQL injection reading sensitive columns | application-level or column encryption |
| Passwords in the table | hashing (not encryption) |

PostgreSQL has no built-in transparent data encryption (TDE) in the community edition; at-rest protection comes from the storage layer or a vendor build.

### Column-level encryption with pgcrypto

`pgcrypto` provides hashing and encryption functions:

```sql
CREATE EXTENSION pgcrypto;

SELECT crypt('s3cret', gen_salt('bf', 10)) ~ '^\$2a\$10\$' AS bcrypt_hash;
SELECT crypt('s3cret', h) = h AS matches FROM (SELECT crypt('s3cret', gen_salt('bf')) AS h) t;
SELECT pgp_sym_decrypt(pgp_sym_encrypt('4111-1111', 'key123'), 'key123');
```

```text
 bcrypt_hash 
-------------
 t

 matches 
---------
 t

 pgp_sym_decrypt 
-----------------
 4111-1111
```

Be careful with what this does and does not give you:

- For **user passwords**, prefer hashing in the application with a modern algorithm (argon2id, bcrypt) rather than inside SQL, so plaintext passwords never reach the database or its logs. `crypt()` with bcrypt works if you must do it in SQL.
- For **encrypted columns**, the key must come from the caller and ends up in the statement text, so it can appear in logs and `pg_stat_statements`. Keep keys out of SQL (use client-side encryption with a KMS) unless you accept that risk. Encrypted columns cannot be indexed for search or range queries, except for deterministic or blind-index schemes.
- Hash lookups of sensitive tokens (API keys): store a SHA-256 of the key and compare hashes; the original is never kept.

Practical default: TLS in transit, encrypted volumes and backups, application-level encryption only for the few fields (card numbers, national ids) that truly need it, and better still, not storing them (use a payment processor's tokens).

---

## 13. Auditing

Auditing answers "who changed this and when?". Options, from simple to thorough:

1. **Connection and statement logging** in `postgresql.conf`:

```text
log_connections = 'authentication'     # PostgreSQL 18 takes a list of stages; older versions use on/off
log_disconnections = on
log_statement = 'ddl'                  # none | ddl | mod | all
log_line_prefix = '%m [%p] %u@%d %a '  # include user, database, application name
```

`ddl` logs schema changes (`CREATE`, `ALTER`, `DROP`), `mod` also logs data changes (`INSERT`/`UPDATE`/`DELETE`), `all` logs everything. Our scratch server had `log_statement = none` (the default).

2. **`pgaudit`** (extension, unverified locally; available on RDS, Cloud SQL and most packaged distributions): structured session and object audit logs that tell you which role read which table. Required by many compliance frameworks (PCI DSS, SOC 2, HIPAA).

3. **Audit tables with triggers**: a generic trigger records the old and new row as JSON in an append-only table. Good for application-visible history ("who changed this price?"):

```sql
CREATE TABLE audit_log (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  at         timestamptz NOT NULL DEFAULT now(),
  actor      text        NOT NULL DEFAULT current_user,
  table_name text        NOT NULL,
  action     text        NOT NULL,
  old_row    jsonb,
  new_row    jsonb
);

CREATE FUNCTION log_change() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  INSERT INTO audit_log (table_name, action, old_row, new_row)
  VALUES (TG_TABLE_NAME, TG_OP,
          CASE WHEN TG_OP <> 'INSERT' THEN to_jsonb(OLD) END,
          CASE WHEN TG_OP <> 'DELETE' THEN to_jsonb(NEW) END);
  RETURN NULL;
END $$;

CREATE TRIGGER products_audit AFTER INSERT OR UPDATE OR DELETE ON products
FOR EACH ROW EXECUTE FUNCTION log_change();
```

(Pattern shown from standard practice; not run here. Remember the audited role must not have `UPDATE`/`DELETE` on `audit_log`, and consider that triggers add write overhead.)

4. Keep **application-level audit events** (who clicked what) in your application, since the database only sees the shared application role. Set the real user per transaction with `SET LOCAL app.user_id = '...'` and have the trigger read it with `current_setting('app.user_id', true)`.

Send logs off the database host (to a log service) so an intruder who gains the database cannot erase them. Never turn off an audit log that records your own actions.

---

## 14. Least privilege for applications

Putting it all together, a standard blueprint uses **separate roles for separate jobs**:

| Role | Purpose | Privileges |
|---|---|---|
| `postgres` (superuser) | administration only | everything; used by humans via SSH or break-glass |
| `app_owner` | owns schemas and tables; runs migrations | `CREATE` on the app schema, owns objects; `NOLOGIN` or used by CI only |
| `app_migrator` (login, member of `app_owner`) | CI/CD migration job | schema changes only; credentials available only to the pipeline |
| `web_app` (login, member of `app_readwrite`) | the running API | `SELECT/INSERT/UPDATE/DELETE` on app tables, `USAGE` on sequences; no DDL |
| `app_readonly`, `analyst` | BI and support | `SELECT` only; column grants hide sensitive columns; RLS where needed |
| `monitoring` (member of `pg_monitor`) | metrics exporters | read statistics, no table data |
| `replicator` | streaming replication | `REPLICATION` attribute only |
| `backup` | `pg_dump` / `pg_basebackup` | `pg_read_all_data` or `REPLICATION`, `BYPASSRLS` as needed |

A complete bootstrap, assembled from the pieces in this note:

```sql
-- cluster level
CREATE ROLE app_owner NOLOGIN;
CREATE ROLE app_readonly NOLOGIN;
CREATE ROLE app_readwrite NOLOGIN;
CREATE ROLE web_app LOGIN PASSWORD '...' CONNECTION LIMIT 30;
GRANT app_readwrite TO web_app;
ALTER ROLE web_app SET statement_timeout = '30s';
ALTER ROLE web_app SET idle_in_transaction_session_timeout = '60s';
ALTER ROLE web_app SET search_path = app;

-- database level
REVOKE ALL ON DATABASE shop FROM PUBLIC;
GRANT CONNECT ON DATABASE shop TO web_app, app_readonly;

-- schema level
REVOKE ALL ON SCHEMA public FROM PUBLIC;
CREATE SCHEMA app AUTHORIZATION app_owner;
GRANT USAGE ON SCHEMA app TO app_readonly, app_readwrite;

-- defaults for tables created by the migration role
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app GRANT SELECT ON TABLES TO app_readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_readwrite;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app GRANT USAGE ON SEQUENCES TO app_readwrite;
```

Most of these statements were exercised individually in this note on the scratch server (roles, schema, grants, default privileges, `search_path`, role-level setting syntax). The checklist for a new deployment:

1. No application connects as a superuser or as the table owner.
2. `pg_hba.conf` has no `trust`, no `0.0.0.0/0` for databases that are not meant to be public; TLS required (`hostssl`) with `scram-sha-256`.
3. `PUBLIC` privileges on the database and the `public` schema are revoked.
4. Application roles have timeouts and connection limits.
5. Credentials come from a secret manager; they are rotated.
6. Backups are encrypted and restore-tested (note 16).
7. Logging captures connections, DDL, slow queries, and errors, and is shipped off the host.
8. Dependencies and PostgreSQL itself get minor-version security updates promptly (minor releases are bug and security fixes only and need no migration).

---

## Quick Cheat Sheet

```sql
-- Roles
CREATE ROLE r NOLOGIN;                       CREATE ROLE u LOGIN PASSWORD '...' CONNECTION LIMIT 20;
GRANT r TO u;                                REVOKE r FROM u;
ALTER ROLE u SET statement_timeout = '30s';  ALTER ROLE u VALID UNTIL '2026-12-31';
SET ROLE u;  RESET ROLE;                     \du     \password u
REASSIGN OWNED BY old TO new;  DROP OWNED BY old;  DROP ROLE old;

-- Privileges
GRANT USAGE ON SCHEMA s TO r;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA s TO r;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA s TO r;
GRANT SELECT (col1, col2) ON t TO r;
REVOKE ALL ON SCHEMA public FROM PUBLIC;
REVOKE ALL ON DATABASE db FROM PUBLIC;       GRANT CONNECT ON DATABASE db TO r;
ALTER DEFAULT PRIVILEGES FOR ROLE owner IN SCHEMA s GRANT SELECT ON TABLES TO r;
SELECT has_table_privilege('u', 's.t', 'SELECT');        \dp s.*       \ddp

-- Schemas
SET search_path = app, public;   ALTER ROLE u SET search_path = app;
CREATE FUNCTION ... SECURITY DEFINER SET search_path = app, pg_temp ...;

-- Row level security
ALTER TABLE t ENABLE ROW LEVEL SECURITY;     ALTER TABLE t FORCE ROW LEVEL SECURITY;
CREATE POLICY p ON t USING (tenant_id = current_setting('app.tenant_id')::int) WITH CHECK (...);
SET LOCAL app.tenant_id = '2';               -- per transaction, safe with pools

-- Auth and transport
-- pg_hba.conf:  hostssl  db  user  10.0.0.0/24  scram-sha-256
SELECT * FROM pg_hba_file_rules;   SELECT pg_reload_conf();   SELECT * FROM pg_stat_ssl;
-- client: sslmode=verify-full&sslrootcert=/path/ca.pem

-- Injection
-- always: query('... WHERE x = $1', [value]);   identifiers: format('%I', name)
```

| Do | Do not |
|---|---|
| Use group roles and grant to them | Grant to individuals one by one |
| Separate migration and runtime roles | Run the app as owner or superuser |
| `scram-sha-256` + `hostssl` | `trust`, `md5`, plaintext `password` |
| Parameterized queries | String concatenation of user input |
| `SET LOCAL` for tenant context with pools | Plain `SET` on pooled connections |
| Rotate and store secrets in a manager | Commit `.env` files |

---

## Practice Questions

**1. What is the difference between a user and a group in PostgreSQL?**

<details><summary>Answer</summary>

There is no technical difference: both are roles. A "user" is a role with the `LOGIN` attribute; a "group" is a role (usually `NOLOGIN`) that other roles are members of via `GRANT group TO user`. Best practice is to grant privileges to group roles and put people and services into them.
</details>

**2. You granted `SELECT ON ALL TABLES IN SCHEMA app` to `app_readonly`, but a table created next week is not readable. Why, and how do you fix it permanently?**

<details><summary>Answer</summary>

`GRANT ... ON ALL TABLES` applies only to tables that exist at that moment. Use `ALTER DEFAULT PRIVILEGES FOR ROLE <role that creates tables> IN SCHEMA app GRANT SELECT ON TABLES TO app_readonly;`. It only affects objects created by the named role, so make sure migrations run as that role. Grant the new table's privileges now with a one-off `GRANT`.
</details>

**3. A role has `SELECT` on `app.notes` but gets "permission denied for schema app". What is missing?**

<details><summary>Answer</summary>

`USAGE` on the schema. Access to an object requires `USAGE` on its schema (to look the name up) and the object privilege itself. Fix with `GRANT USAGE ON SCHEMA app TO that_role;`.
</details>

**4. Explain `USING` versus `WITH CHECK` in a row level security policy. What happens when a tenant tries to update another tenant's row?**

<details><summary>Answer</summary>

`USING` decides which existing rows the role can see or target (for `SELECT`, `UPDATE`, `DELETE`). `WITH CHECK` validates rows being written (`INSERT`, and the new version of an `UPDATE`) and raises "new row violates row-level security policy" if the condition fails. When a tenant tries to update another tenant's rows, those rows are filtered out by `USING`, so the statement succeeds but reports `UPDATE 0` without revealing that the rows exist (we saw `UPDATE 0` and `DELETE 0` in the demo). Trying to insert a row for another tenant is rejected by `WITH CHECK`.
</details>

**5. Why must you use `SET LOCAL` (or `set_config(..., true)`) when passing a tenant id through a transaction-mode connection pool?**

<details><summary>Answer</summary>

In transaction pooling a server connection is shared by different clients between transactions. A session-level `SET app.tenant_id = '1'` persists on that connection, so the next client, possibly from another tenant who forgot to set theirs, inherits tenant 1's access. `SET LOCAL` is scoped to the current transaction and is discarded at `COMMIT`/`ROLLBACK`.
</details>

**6. What does `pg_hba.conf` do, and what is the rule for which line is used?**

<details><summary>Answer</summary>

It controls which hosts may connect to which databases as which users and with which authentication method. The server reads it top to bottom and uses the first line that matches the connection type, database, user and address; if none match, the connection is refused. Put specific rules first, use `scram-sha-256` and `hostssl`, avoid `trust`, and validate edits with `pg_hba_file_rules` before and after `pg_reload_conf()`.
</details>

**7. Why is SCRAM-SHA-256 better than md5 authentication?**

<details><summary>Answer</summary>

SCRAM is a salted, iterated challenge-response: the password is never sent, the stored verifier cannot be replayed to authenticate, and it resists offline brute force far better than the unsalted-per-user md5 hash, whose stored hash is itself enough to log in. It also supports channel binding with TLS. Migrate by setting `password_encryption = 'scram-sha-256'`, re-setting each password, then updating `pg_hba.conf`.
</details>

**8. What is the difference between `sslmode=require` and `sslmode=verify-full`?**

<details><summary>Answer</summary>

`require` encrypts the connection but does not verify who is on the other end, so an active attacker with any certificate can impersonate the server. `verify-full` also verifies that the certificate chains to a trusted CA (`sslrootcert`) and that the certificate's name matches the host you connected to. Use `verify-full` in production.
</details>

**9. Parameterized queries prevent SQL injection. Name two things they cannot parameterize and what to do instead.**

<details><summary>Answer</summary>

Identifiers (table and column names) and SQL keywords/syntax such as `ORDER BY ... ASC|DESC` or the structure of the query. Validate such values against an allowlist in application code, or build them with `format('%I')`/`quote_ident` for identifiers (and `%L` for literals) inside functions. Never concatenate raw user input.
</details>

**10. Design the roles for a web application with a migration pipeline, an API, a BI tool and a metrics exporter.**

<details><summary>Answer</summary>

`app_owner` (NOLOGIN) owns the schema and objects; a migration login role (member of `app_owner`) used only by CI runs DDL. `app_readwrite` (NOLOGIN) has DML on app tables and `USAGE` on sequences, and the API's login role (`web_app`) is its member, with `CONNECTION LIMIT`, `statement_timeout` and `idle_in_transaction_session_timeout` set. `app_readonly` (NOLOGIN) has `SELECT`, possibly column-limited, and the BI login role is its member, with RLS if tenants share tables. The exporter uses a login role in `pg_monitor`. Revoke `PUBLIC` privileges on the database and `public` schema, set default privileges for objects created by `app_owner`, and use `hostssl` + `scram-sha-256` rules for each.
</details>
