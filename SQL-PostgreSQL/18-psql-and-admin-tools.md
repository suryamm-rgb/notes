# psql and PostgreSQL Admin Tools

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why learn psql well](#1-why-learn-psql-well)
2. [Connecting and the basics](#2-connecting-and-the-basics)
3. [Meta-commands for exploring a database](#3-meta-commands-for-exploring-a-database)
4. [Output control: \x, \timing, \pset, \o and \g](#4-output-control-x-timing-pset-o-and-g)
5. [Importing and exporting with \copy](#5-importing-and-exporting-with-copy)
6. [\watch and repeating queries](#6-watch-and-repeating-queries)
7. [Scripting psql: variables, conditionals and files](#7-scripting-psql-variables-conditionals-and-files)
8. [.psqlrc: customizing your session](#8-psqlrc-customizing-your-session)
9. [Seeing who is connected: pg_stat_activity](#9-seeing-who-is-connected-pg_stat_activity)
10. [Cancelling and killing queries](#10-cancelling-and-killing-queries)
11. [Inspecting locks and blocking](#11-inspecting-locks-and-blocking)
12. [Sizes: databases, tables and indexes](#12-sizes-databases-tables-and-indexes)
13. [The catalogs: information_schema and pg_catalog](#13-the-catalogs-information_schema-and-pg_catalog)
14. [Command-line utilities beyond psql](#14-command-line-utilities-beyond-psql)
15. [GUI tools and pgcli](#15-gui-tools-and-pgcli)
16. [A troubleshooting runbook](#16-a-troubleshooting-runbook)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. Why learn psql well

`psql` is PostgreSQL's interactive terminal. It ships with every installation, is available on every server you will ever SSH into (where there is no GUI), works over any connection, and is scriptable. Using it fluently makes you faster at exploration, debugging production problems, running migrations, loading data and automating routine admin tasks.

Everything in this note was run on PostgreSQL 18.4 with its bundled `psql`, against the shared e-commerce schema in a scratch cluster. The few items that need extra software (`pgcli`, GUI clients) are described but marked "unverified locally".

Two important distinctions:

- **SQL commands** end with a semicolon and are sent to the server (`SELECT ...;`).
- **Meta-commands** start with a backslash (`\dt`, `\x`) and are handled by `psql` itself. They end at the end of the line and need no semicolon. Many of them are shortcuts for queries against the system catalogs. Start `psql` with `-E` to see exactly what a meta-command runs:

```bash
psql -E -d shop -c '\dn'
```

```text
/******** QUERY *********/
SELECT n.nspname AS "Name",
  pg_catalog.pg_get_userbyid(n.nspowner) AS "Owner"
FROM pg_catalog.pg_namespace n
WHERE n.nspname !~ '^pg_' AND n.nspname <> 'information_schema'
ORDER BY 1;
/************************/

      List of schemas
  Name  |       Owner       
--------+-------------------
 app    | app_owner
 public | pg_database_owner
```

That is also a great way to learn the catalog queries behind admin tasks.

---

## 2. Connecting and the basics

```bash
psql -h localhost -p 5432 -U web_app -d shop        # explicit
psql "postgresql://web_app@localhost:5432/shop"      # URI
psql shop                                            # local socket, current OS user
psql                                                 # uses PGHOST, PGPORT, PGUSER, PGDATABASE env vars
```

Useful startup flags:

| Flag | Meaning |
|---|---|
| `-c "SQL"` | run one command and exit (can be repeated) |
| `-f file.sql` | run a file and exit |
| `-X` | do not read `~/.psqlrc` (use in scripts for reproducibility) |
| `-q` | quiet: no notices or command tags |
| `-A` | unaligned output; `-t` tuples only (no headers); `-F,` field separator |
| `-v name=value` | set a psql variable |
| `-1` / `--single-transaction` | run the whole file in one transaction |
| `-a` | echo all input; `-e` echo queries as they are sent |
| `-E` | show the SQL behind backslash commands |
| `-o file` | write query output to a file |
| `-w` / `-W` | never / always prompt for a password |
| `-l` | list databases and exit |

Inside a session:

```text
shop=# \conninfo
```

```text
        Connection Information
      Parameter       |     Value     
----------------------+---------------
 Database             | shop
 Client User          | suryamm
 Socket Directory     | /tmp/pgsock_c
 Server Port          | 54403
 Options              | 
 Protocol Version     | 3.0
 Password Used        | false
 GSSAPI Authenticated | false
 Backend PID          | 31500
 SSL Connection       | false
 Superuser            | on
 Hot Standby          | off
(12 rows)
```

`\conninfo` is the first thing to run when you are not sure *which* database you are connected to. The prompt also tells you: `shop=#` means superuser, `shop=>` means a regular user. `\c dbname [user]` switches connection; `\q` (or Ctrl-D) quits; `\?` lists meta-commands; `\h CREATE INDEX` shows SQL syntax help.

Editing aids: the up arrow recalls history (stored in `~/.psql_history`), Tab completes keywords and object names, `\e` opens the current query buffer in `$EDITOR` (`\ef function_name` edits a function's definition), `\g` re-runs the last query, `\s` shows history, and `\! command` runs a shell command.

---

## 3. Meta-commands for exploring a database

The ones you will use daily:

| Command | Shows |
|---|---|
| `\l` | databases |
| `\dn` | schemas |
| `\dt [pattern]` | tables (`\dt+` adds sizes) |
| `\d name` | a table's columns, indexes, constraints and foreign keys (`\d+` adds storage details) |
| `\di`, `\dv`, `\dm`, `\ds`, `\dT` | indexes, views, materialized views, sequences, types |
| `\df [pattern]` | functions (`\df+` includes source and owner) |
| `\dx` | installed extensions |
| `\du` / `\dg` | roles |
| `\dp [pattern]` | table access privileges (note 15); `\ddp` default privileges |
| `\dD`, `\dd`, `\dO` | domains, object comments, collations |
| `\sf name`, `\sv name` | source of a function or view |

Patterns accept `*` and `?` and can be schema-qualified: `\dt app.*`, `\d order*`.

### \l and \dt

```sql
\l shop
```

```text
                                           List of databases
 Name |  Owner  | Encoding | Locale Provider | Collate | Ctype | Locale | ICU Rules | Access privileges 
------+---------+----------+-----------------+---------+-------+--------+-----------+-------------------
 shop | suryamm | UTF8     | libc            | en_IN   | en_IN |        |           | 
(1 row)
```

```sql
\dt public.order*
```

Output (trimmed):

```text
 Schema |       Name       |       Type        |  Owner  
--------+------------------+-------------------+---------
 public | order_items      | table             | suryamm
 public | order_items_h    | partitioned table | suryamm
 public | orders           | table             | suryamm
 public | orders_p         | partitioned table | suryamm
```

### \d: the most useful command

```sql
\d customers
```

```text
                                  Table "public.customers"
   Column   |           Type           | Collation | Nullable |           Default            
------------+--------------------------+-----------+----------+------------------------------
 id         | bigint                   |           | not null | generated always as identity
 name       | text                     |           | not null | 
 email      | text                     |           | not null | 
 country    | text                     |           | not null | 'US'::text
 created_at | timestamp with time zone |           | not null | now()
Indexes:
    "customers_pkey" PRIMARY KEY, btree (id)
    "customers_email_key" UNIQUE CONSTRAINT, btree (email)
Referenced by:
    TABLE "orders" CONSTRAINT "orders_customer_id_fkey" FOREIGN KEY (customer_id) REFERENCES customers(id)
```

In one screen you see the columns, the keys, every index, and which tables reference this one. `\d+ products` adds storage type, statistics target, check constraints, `NOT NULL` constraint names (new in PostgreSQL 18's display) and the access method:

```text
Indexes:
    "products_pkey" PRIMARY KEY, btree (id)
Check constraints:
    "products_price_check" CHECK (price >= 0::numeric)
    "products_stock_check" CHECK (stock >= 0)
Referenced by:
    TABLE "order_items" CONSTRAINT "order_items_product_id_fkey" FOREIGN KEY (product_id) REFERENCES products(id)
Access method: heap
```

`\di+ orders*` lists the indexes with their sizes, which tells you quickly which indexes are big:

```text
 Schema |              Name               |       Type        |  Owner  |      Table       | Access method |  Size   
--------+---------------------------------+-------------------+---------+------------------+---------------+---------
 public | orders_created_idx              | index             | suryamm | orders           | btree         | 104 kB  
 public | orders_customer_idx             | index             | suryamm | orders           | btree         | 56 kB   
 public | orders_p_created_at_idx         | partitioned index | suryamm | orders_p         | btree         | 0 bytes 
 public | orders_pkey                     | index             | suryamm | orders           | btree         | 104 kB  
```

### Other quick inspections

```sql
\dn
\du web_app
\dx
\sf pg_catalog.now
\df+ pg_sleep
```

```text
      List of schemas
  Name  |       Owner       
--------+-------------------
 app    | app_owner
 public | pg_database_owner

       List of roles
 Role name |   Attributes   
-----------+----------------
 web_app   | 20 connections

                     List of installed extensions
        Name        | Version |   Schema   |                              Description                               
--------------------+---------+------------+------------------------------------------------------------------------
 pg_stat_statements | 1.12    | public     | track planning and execution statistics of all SQL statements executed
 plpgsql            | 1.0     | pg_catalog | PL/pgSQL procedural language

CREATE OR REPLACE FUNCTION pg_catalog.now()
 RETURNS timestamp with time zone
 LANGUAGE internal
 STABLE PARALLEL SAFE STRICT
AS $function$now$function$
```

`\sf` is the fastest way to read a stored function's source. `\dp products` shows privileges; an empty "Access privileges" column means defaults only (owner has everything).

---

## 4. Output control: \x, \timing, \pset, \o and \g

### Expanded display with \x

Wide rows are unreadable in a table. `\x` toggles **expanded** (vertical) output, one column per line:

```sql
\x on
SELECT * FROM customers WHERE id = 1;
\x off
```

```text
Expanded display is on.
-[ RECORD 1 ]-------------------------
id         | 1
name       | Customer 1
email      | user1@example.com
country    | JP
created_at | 2025-01-04 00:00:00+05:30

Expanded display is off.
```

`\x auto` is the best default: psql uses vertical format only when a row is too wide for your terminal.

### Timing

```sql
\timing on
SELECT count(*) FROM order_items;
```

```text
 count 
-------
  3999
(1 row)

Time: 4.178 ms
```

`\timing` measures wall-clock time as seen by the client, including network. Use `EXPLAIN (ANALYZE)` for server-side detail.

### \pset: formatting

| Command | Effect |
|---|---|
| `\pset null '∅'` | show NULLs visibly instead of empty strings |
| `\pset format csv` | output as CSV (also `unaligned`, `html`, `latex`, `aligned`, `wrapped`) |
| `\pset pager off` | disable the pager for long output |
| `\pset border 2` | table borders |
| `\pset tuples_only on` | no headers or row count (same as `-t`) |

```sql
\pset format csv
SELECT id, name FROM customers LIMIT 2;
\pset format aligned
\pset null '∅'
SELECT NULL AS n;
```

```text
id,name
2,Customer 2
3,Customer 3
 n 
---
 ∅
(1 row)
```

(The two customers shown are the rows returned by that session, which had earlier changes.) For long output, a pager such as `less -S` avoids line wrapping: `export PAGER='less -S'`, or in psql `\setenv PAGER 'less -S'`.

### Redirecting output: \o and \g

```sql
\o /tmp/report.txt              -- send all following output to a file
SELECT ... ;
\o                              -- back to the terminal

SELECT id, name FROM customers LIMIT 5 \g /tmp/five.txt     -- this one query to a file
SELECT id, name FROM customers LIMIT 5 \g | head -2         -- pipe to a shell command
```

### Inspect a result's column types with \gdesc

```sql
SELECT name, country FROM customers WHERE id <= 3 ORDER BY id \gdesc
```

```text
 Column  | Type 
---------+------
 name    | text
 country | text
(2 rows)
```

### Pivot with \crosstabview

`\crosstabview` rotates a three-column result into a grid in the client:

```sql
SELECT country, to_char(created_at, 'YYYY-MM') AS m, count(*)
FROM customers WHERE country IN ('US', 'IN') AND created_at < '2025-04-01'
GROUP BY 1, 2 \crosstabview country m count
```

```text
 country | 2025-01 | 2025-03 | 2025-02 
---------+---------+---------+---------
 IN      |       1 |       2 |       2
 US      |       2 |       2 |       1
```

(Column order follows first appearance; use an `ORDER BY` in the query to control it.)

---

## 5. Importing and exporting with \copy

`COPY` is PostgreSQL's fast bulk load and export command. There are two forms:

| | Runs where | File path is on | Privilege needed |
|---|---|---|---|
| `COPY ... TO/FROM 'file'` | the **server** | the server's disk | superuser or `pg_read_server_files`/`pg_write_server_files` |
| `\copy ...` (psql meta-command) | the **client** | your machine | your normal table privileges |

Almost always you want `\copy`, because you are typically working from your machine against a remote server whose filesystem you cannot (and should not) access.

Export a query to CSV:

```sql
\copy (SELECT id, name, country FROM customers ORDER BY id LIMIT 3) TO '/tmp/cust.csv' WITH (FORMAT csv, HEADER)
\! cat /tmp/cust.csv
```

```text
id,name,country
1,Customer 1,JP
2,Customer 2,DE
3,Customer 3,GB
```

Import it back into a table (here a temporary table):

```sql
CREATE TEMP TABLE cust_in (id int, name text, country text);
\copy cust_in FROM '/tmp/cust.csv' WITH (FORMAT csv, HEADER)
SELECT * FROM cust_in;
```

```text
 id |    name    | country 
----+------------+---------
  1 | Customer 1 | JP
  2 | Customer 2 | DE
  3 | Customer 3 | GB
(3 rows)
```

Options worth remembering: `DELIMITER ','`, `NULL ''` (what represents NULL in the file), `QUOTE`, `ENCODING 'UTF8'`, `FORCE_NULL (col)`, and `ON_ERROR ignore` (PostgreSQL 17+, skips rows that fail type conversion instead of aborting). `\copy` can also read from a program: `\copy t FROM PROGRAM 'gunzip -c data.csv.gz' CSV HEADER` (server-side `COPY FROM PROGRAM` is superuser only and dangerous).

Practices for real imports: load into a **staging table** with loose types first, validate and clean with SQL, then `INSERT ... SELECT` into the real tables; run it inside a transaction; and `ANALYZE` afterwards. `COPY` is dramatically faster than loops of `INSERT`s, typically hundreds of thousands of rows per second.

Single-line caveat: a `\copy` command must be on one line (meta-commands end at the newline).

---

## 6. \watch and repeating queries

`\watch` re-runs the **previous query** every N seconds, which is a poor man's monitoring screen:

```sql
SELECT count(*) AS c FROM customers \watch i=1 c=2
```

```text
Wed Dec 16 12:57:44 2026 (every 1s)

  c  
-----
 102
(1 row)

Wed Dec 16 12:57:45 2026 (every 1s)

  c  
-----
 102
(1 row)
```

`i=1` is the interval in seconds and `c=2` the number of repetitions (the `i=`/`c=` forms need a recent psql; plain `\watch 2` also works and runs until interrupted with Ctrl-C). Good uses:

```sql
SELECT state, count(*) FROM pg_stat_activity GROUP BY 1 ORDER BY 2 DESC \watch 2
SELECT pid, now() - query_start AS runtime, left(query, 40) FROM pg_stat_activity WHERE state = 'active' \watch 1
SELECT slot_name, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained FROM pg_replication_slots \watch 5
```

Watch a replica catching up, a long-running `CREATE INDEX` (`pg_stat_progress_create_index`), or a vacuum (`pg_stat_progress_vacuum`).

---

## 7. Scripting psql: variables, conditionals and files

### Variables

`\set name value` defines a psql variable. Reference it in SQL as `:name` (raw text), `:'name'` (as a quoted **literal**, safe for strings), or `:"name"` (as a quoted **identifier**). Set them from the command line with `-v`.

```sql
\set min_total 1000
SELECT count(*) FROM orders WHERE total > :min_total;

\set country 'DE'
SELECT count(*) FROM customers WHERE country = :'country';

\echo Current db: :DBNAME user: :USER
```

```text
 count 
-------
    17

 count 
-------
    20

Current db: shop user: suryamm
```

Built-in variables include `DBNAME`, `USER`, `HOST`, `PORT`, `VERSION`, `LASTOID`, `ROW_COUNT`, `ERROR`, `ON_ERROR_STOP`, `AUTOCOMMIT`, `ECHO`, `HISTSIZE`, `PROMPT1`, `QUIET`.

`:'var'` is the right way to inject values into scripts, because it quotes correctly; a plain `:var` pasted into a string context is an injection risk if the value is untrusted.

### Storing query results with \gset and running generated SQL with \gexec

`\gset` stores the columns of a **single-row** result as variables (optionally with a prefix):

```sql
SELECT id, name FROM customers WHERE id = 1 \gset first_
\echo :first_id :first_name
```

(Output: `1 Customer 1`.) When the query returns more than one row, psql refuses:

```text
psql:...: error: more than one row returned for \gset
```

`\gexec` is a powerful trick: it executes **each value of the result as a SQL statement**, so you can generate DDL with a query:

```sql
SELECT format('SELECT count(*) FROM %I', 'orders') \gexec
```

```text
 count 
-------
  2000
```

A real use: `SELECT format('VACUUM (ANALYZE) %I.%I', schemaname, relname) FROM pg_stat_user_tables WHERE n_dead_tup > 10000 \gexec` vacuums only the tables that need it.

### Conditionals and passing parameters

```sql
-- s1.sql
\if :{?env}
  \echo running in :env
\else
  \echo no env given
\endif
\set ON_ERROR_STOP on
SELECT :'country' AS country, count(*) AS customers FROM customers WHERE country = :'country';
SELECT 1/0;
SELECT 'not reached';
```

```bash
psql -d shop -v country=DE -v env=staging -f s1.sql
```

```text
running in staging
 country | customers 
---------+-----------
 DE      |        20
(1 row)

psql:s1.sql:12: ERROR:  division by zero
```

`:{?env}` tests whether the variable is defined. Because `ON_ERROR_STOP` is on, the script halted at the error and `'not reached'` was never run.

### Script hygiene

- Set `\set ON_ERROR_STOP on` (or run with `-v ON_ERROR_STOP=1`) so scripts stop at the first error. By default psql continues after errors, which turns one failure into a mess. It also makes the exit code non-zero (3) for CI.
- Wrap migrations in a transaction with `-1`/`--single-transaction`. We verified the all-or-nothing behavior:

```bash
psql -d shop --single-transaction -v ON_ERROR_STOP=1 -c "create table sx(a int)" -c "select 1/0"
psql -d shop -Atc "select to_regclass('sx')"
```

```text
CREATE TABLE
ERROR:  division by zero

```

The second command returned an empty value: `sx` does not exist, because the whole run was rolled back after the error.
- Use `\i file.sql` to include another file (path relative to the current directory) and `\ir file.sql` to include relative to the including script's location.
- Use `-X` in scripts so that someone's `~/.psqlrc` cannot change output.
- Machine-readable output: `psql -At -F, -c "select id,name,country from customers order by id limit 3"` printed `1,Customer 1,JP` and so on, one row per line with no header, ready for shell pipelines. For real CSV, use `--csv` or `\copy ... CSV`.
- `-c` runs one command string; with several `-c` options each runs in its own transaction (unless `--single-transaction`). A multi-statement `-c` string is sent as one implicit transaction.

---

## 8. .psqlrc: customizing your session

At startup `psql` runs the commands in `~/.psqlrc` (unless `-X`). Put your preferences there. A good starting file:

```text
\set QUIET 1
\pset null '∅'
\x auto
\set HISTSIZE 5000
\set HISTCONTROL ignoredups
\set COMP_KEYWORD_CASE upper
\timing on
\set PROMPT1 '%n@%/%R%x%# '
\set PROMPT2 '%R> '
\unset QUIET
```

We verified it by pointing `PSQLRC` at a test file and running one query:

```bash
PSQLRC=/tmp/psqlrc_demo psql -d shop -c "select null as n"
```

```text
 n 
---
 ∅
(1 row)

Time: 0.467 ms
```

NULL shows as `∅`, and `\timing` is on from the start. What the settings do:

- `\set QUIET 1` suppresses the chatter of the rc file itself.
- `\x auto` switches to vertical display for wide rows automatically.
- `\set COMP_KEYWORD_CASE upper` makes Tab completion produce `SELECT` rather than `select`.
- `PROMPT1` customizes the prompt: `%n` user, `%/` database, `%R` `=` or `-` for continuation, `%x` transaction status (`*` inside a transaction, `!` after an error), `%#` `#` for superusers or `>`. A prompt that shows when you are inside a transaction (`*`) or connected to a superuser prevents mistakes.
- Named queries as macros:

```text
\set activity 'SELECT pid, usename, state, now() - query_start AS runtime, left(query, 60) AS query FROM pg_stat_activity WHERE state <> ''idle'' AND pid <> pg_backend_pid() ORDER BY runtime DESC;'
\set locks 'SELECT ...;'
```

Then type `:activity` in any session. Per-environment prompts are useful: put a `\set PROMPT1` with the host name (`%M`) in a file for production access so that you always see where you are, and consider a red color: `\set PROMPT1 '%[%033[1;31m%]PROD%[%033[0m%] %n@%/%R%# '`.

Other files: `~/.pg_service.conf` (named connection profiles: `psql service=prod`), `~/.pgpass` (passwords, mode 0600), and per-version rc files such as `~/.psqlrc-18`.

---

## 9. Seeing who is connected: pg_stat_activity

`pg_stat_activity` has one row per server process: client backends, but also autovacuum workers, WAL writer, replication senders and so on. It is the first place to look when "the database is slow". We simulated three sessions: one holding an open transaction that updated a row, one waiting for that row, and one running a long `pg_sleep`:

```sql
SELECT pid, application_name, state, wait_event_type, wait_event,
       now() - xact_start AS xact_age, left(query, 50) AS query
FROM pg_stat_activity
WHERE backend_type = 'client backend' AND pid <> pg_backend_pid()
ORDER BY application_name;
```

```text
  pid  | application_name | state  | wait_event_type |  wait_event   |    xact_age     |                       query                        
-------+------------------+--------+-----------------+---------------+-----------------+----------------------------------------------------
 31561 | holder           | active | Timeout         | PgSleep       | 00:00:02.053129 | SET application_name='holder'; BEGIN; UPDATE produ
 31568 | slowq            | active | Timeout         | PgSleep       | 00:00:01.546423 | SET application_name='slowq'; SELECT pg_sleep(60);
 31567 | waiter           | active | Lock            | transactionid | 00:00:01.546855 | SET application_name='waiter'; UPDATE products SET
(3 rows)
```

Reading the key columns:

| Column | Meaning |
|---|---|
| `pid` | OS process id of the backend (what you pass to `pg_cancel_backend`) |
| `usename`, `datname`, `application_name`, `client_addr` | who, where, which service |
| `state` | `active` (running a query), `idle`, `idle in transaction` (inside `BEGIN` but doing nothing: dangerous), `idle in transaction (aborted)` |
| `query` | the current or last query text (truncated by `track_activity_query_size`, default 1 kB) |
| `xact_start`, `query_start`, `state_change`, `backend_start` | timestamps: how long the transaction, the query, the state or the connection have existed |
| `wait_event_type`, `wait_event` | what it is waiting on: `Lock` (a row or table lock), `IO` (disk), `LWLock`, `Client` (waiting for the app), `Timeout` (a sleep) |
| `backend_xmin` | oldest snapshot it holds, which blocks vacuum (note 14) |

Ready-made queries:

```sql
-- Longest running active queries
SELECT pid, now() - query_start AS runtime, wait_event_type, wait_event, left(query, 60) AS query
FROM pg_stat_activity
WHERE state = 'active' AND pid <> pg_backend_pid()
ORDER BY runtime DESC;

-- Connections by state and application
SELECT application_name, state, count(*) FROM pg_stat_activity
WHERE backend_type = 'client backend' GROUP BY 1, 2 ORDER BY 3 DESC;

-- Sessions idle in transaction for more than a minute (usually an application bug)
SELECT pid, application_name, now() - xact_start AS idle_for, left(query, 60)
FROM pg_stat_activity
WHERE state = 'idle in transaction' AND now() - state_change > interval '1 minute';
```

Set `application_name` in every application's connection string (note 17) so this view is readable. Non-superusers see only their own sessions' query text unless they are members of `pg_read_all_stats` or `pg_monitor`.

Progress views for long operations: `pg_stat_progress_vacuum`, `pg_stat_progress_create_index`, `pg_stat_progress_copy`, `pg_stat_progress_analyze`, `pg_stat_progress_basebackup`, `pg_stat_progress_cluster`. They are empty when nothing is running (we queried `pg_stat_progress_vacuum` and got zero rows).

---

## 10. Cancelling and killing queries

Two functions, in escalating order:

| Function | Effect | Use when |
|---|---|---|
| `pg_cancel_backend(pid)` | cancels the **current query** (like Ctrl-C), connection stays open | first choice; the session keeps its connection and any open transaction is aborted |
| `pg_terminate_backend(pid)` | closes the **whole connection**, rolling back its transaction | the session ignores cancel, or it is idle in transaction and holding locks |

```sql
SELECT pg_cancel_backend(pid)    AS cancelled  FROM pg_stat_activity WHERE application_name = 'slowq';
SELECT pg_terminate_backend(pid) AS terminated FROM pg_stat_activity WHERE application_name = 'holder';
```

```text
 cancelled 
-----------
 t

 terminated 
------------
 t
```

Afterwards `pg_stat_activity` showed no remaining client sessions: the cancelled long query ended, the terminated holder's transaction rolled back, and the waiting session's update proceeded and finished. The waiter then also completed, so nothing was left.

Rules:

- Always `WHERE`-filter by `pid` or a clear condition; an unfiltered `SELECT pg_terminate_backend(pid) FROM pg_stat_activity` kills everyone, including you and the replication connections (use `WHERE pid <> pg_backend_pid() AND backend_type = 'client backend'`).
- You need to be the same role, a member of `pg_signal_backend` (cannot signal superusers), or a superuser.
- Killing a session rolls back its transaction. A transaction that has been running a huge `UPDATE` for an hour can take a long time to roll back; killing is not instant.
- Never `kill -9` a backend process from the OS: it makes the whole server restart to protect shared memory. Use the SQL functions (or plain `kill` with SIGTERM, equivalent to `pg_terminate_backend`).
- Fix the cause: set `statement_timeout`, `idle_in_transaction_session_timeout`, and `lock_timeout` for application roles so the database cancels runaway work by itself (note 14).

---

## 11. Inspecting locks and blocking

Most "stuck" queries are waiting for a lock. Two questions: who is blocked, and who is blocking them? `pg_blocking_pids(pid)` answers directly:

```sql
SELECT blocked.pid   AS blocked_pid,   blocked.application_name   AS blocked_app,
       blocking.pid  AS blocking_pid,  blocking.application_name  AS blocking_app,
       pg_blocking_pids(blocked.pid) AS pids
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking ON blocking.pid = ANY(pg_blocking_pids(blocked.pid));
```

```text
 blocked_pid | blocked_app | blocking_pid | blocking_app |  pids   
-------------+-------------+--------------+--------------+---------
       31567 | waiter      |        31561 | holder       | {31561}
(1 row)
```

The `holder` session updated a row inside a transaction and never committed; the `waiter` wants the same row. The raw lock table:

```sql
SELECT locktype, relation::regclass, mode, granted, pid
FROM pg_locks WHERE relation = 'products'::regclass ORDER BY granted DESC, pid;
```

```text
 locktype | relation |       mode       | granted |  pid  
----------+----------+------------------+---------+-------
 relation | products | RowExclusiveLock | t       | 31561
 relation | products | RowExclusiveLock | t       | 31567
 tuple    | products | ExclusiveLock    | t       | 31567
```

Interpretation: both sessions hold the ordinary table lock (`RowExclusiveLock`, taken by any `UPDATE`; these do not conflict with each other). The waiter holds a `tuple` lock, meaning it is first in the queue for the row, and in `pg_stat_activity` its wait event was `Lock / transactionid`, waiting for the holder's transaction to finish. `granted = f` rows in `pg_locks` are the waiting requests.

Row-level locks (`FOR UPDATE`, `UPDATE`) are not listed one by one in `pg_locks`; they are recorded in the row's header, and waiting shows up as a `transactionid` or `tuple` lock. That is why `pg_blocking_pids` is more convenient than reading `pg_locks` by hand.

A frequently useful query: find the **root** blockers, sessions that block others but are not blocked themselves, and see how long they have held their transaction:

```sql
SELECT a.pid, a.application_name, a.state, now() - a.xact_start AS xact_age, left(a.query, 50) AS query
FROM pg_stat_activity a
WHERE a.pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_stat_activity)
  AND cardinality(pg_blocking_pids(a.pid)) = 0;
```

Settings that help: `log_lock_waits = on` (log any wait longer than `deadlock_timeout`, 1 s by default), `lock_timeout` to give up quickly, and `deadlock_timeout` (when PostgreSQL checks for a deadlock and aborts one participant with SQLSTATE `40P01`).

Table-level lock modes worth knowing (from weakest to strongest): `ACCESS SHARE` (plain `SELECT`), `ROW SHARE`, `ROW EXCLUSIVE` (`INSERT/UPDATE/DELETE`), `SHARE UPDATE EXCLUSIVE` (`VACUUM`, `CREATE INDEX CONCURRENTLY`), `SHARE` (`CREATE INDEX`), `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` (most `ALTER TABLE`, `DROP`, `TRUNCATE`, `VACUUM FULL`: blocks everything, including reads). Advisory locks (`pg_advisory_lock`) are application-defined named locks that show up in `pg_locks` with `locktype = 'advisory'`.

---

## 12. Sizes: databases, tables and indexes

Size functions return bytes; wrap them with `pg_size_pretty`:

```sql
SELECT pg_size_pretty(pg_database_size('shop')) AS db_size;
```

```text
 db_size 
---------
 122 MB
```

Biggest tables with a breakdown (heap vs indexes; the total includes TOAST storage):

```sql
SELECT relname,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS total,
       pg_size_pretty(pg_relation_size(c.oid))       AS heap,
       pg_size_pretty(pg_indexes_size(c.oid))        AS indexes
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public' AND c.relkind = 'r'
ORDER BY pg_total_relation_size(c.oid) DESC LIMIT 5;
```

```text
   relname   |  total  |  heap   | indexes 
-------------+---------+---------+---------
 bloat_demo  | 16 MB   | 13 MB   | 2208 kB
 hot_a       | 11 MB   | 6488 kB | 4704 kB
 hot_b       | 7088 kB | 4856 kB | 2200 kB
 orders      | 568 kB  | 264 kB  | 264 kB
 order_items | 560 kB  | 272 kB  | 256 kB
```

| Function | Measures |
|---|---|
| `pg_database_size(db)` | whole database |
| `pg_total_relation_size(rel)` | table + indexes + TOAST |
| `pg_table_size(rel)` | table + TOAST, without indexes |
| `pg_relation_size(rel)` | the main heap file only |
| `pg_indexes_size(rel)` | all indexes of the table |
| `pg_size_pretty(bytes)` | human readable |

For a partitioned parent the parent's own size is zero; sum the partitions. Other things worth measuring: the biggest indexes (`pg_relation_size(indexrelid)` from `pg_stat_user_indexes`), which indexes are never scanned (`idx_scan = 0`, candidates to drop):

```sql
SELECT s.relname, s.indexrelname, s.idx_scan, pg_size_pretty(pg_relation_size(s.indexrelid)) AS size
FROM pg_stat_user_indexes s JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0 AND NOT i.indisunique AND s.schemaname = 'public'
ORDER BY pg_relation_size(s.indexrelid) DESC LIMIT 3;
```

```text
         indexrelname         | idx_scan |   size   
------------------------------+----------+---------
 hot_a_b_idx                  |        0 | 2200 kB
 order_items_product_idx      |        0 | 56 kB
 orders_p_2026_created_at_idx |        0 | 40 kB
```

(Only drop an index after confirming the statistics cover a full business cycle and that nothing depends on it; `idx_scan` counters reset with `pg_stat_reset()` and on crash recovery.) Total WAL generated so far: `SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0'));` (we saw `592 MB`). Table sizes in `psql`: `\dt+`, `\di+`, `\l+`.

The server's size on disk includes the WAL (`pg_wal`), which is not part of `pg_database_size`. Find files with `SELECT pg_relation_filepath('orders');`.

---

## 13. The catalogs: information_schema and pg_catalog

PostgreSQL stores all metadata (tables, columns, types, roles, settings) in ordinary tables called **system catalogs**. You can query them with SQL, which is how every GUI and ORM learns your schema. There are two layers:

| | `information_schema` | `pg_catalog` |
|---|---|---|
| Standard | SQL standard views, portable across databases | PostgreSQL specific tables and views |
| Detail | basic (types, nullability, constraints) | complete (indexes, storage, OIDs, partitions, extensions) |
| Speed | slower (views that join many catalogs and filter by privilege) | fast and direct |
| Visibility | only objects you have access to | everything (subject to privileges on the catalog itself) |

Columns of a table, via the standard view:

```sql
SELECT table_name, column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'orders' AND table_schema = 'public'
ORDER BY ordinal_position;
```

```text
 table_name | column_name |        data_type         | is_nullable 
------------+-------------+--------------------------+-------------
 orders     | id          | bigint                   | NO
 orders     | customer_id | bigint                   | NO
 orders     | status      | text                     | NO
 orders     | total       | numeric                  | NO
 orders     | created_at  | timestamp with time zone | NO
```

The same through `pg_catalog`, which also shows the exact declared type (`numeric(12,2)`):

```sql
SELECT a.attname, format_type(a.atttypid, a.atttypmod) AS type
FROM pg_attribute a
WHERE a.attrelid = 'orders'::regclass AND a.attnum > 0 AND NOT a.attisdropped;
```

```text
   attname   |           type           
-------------+--------------------------
 id          | bigint
 customer_id | bigint
 status      | text
 total       | numeric(12,2)
 created_at  | timestamp with time zone
```

Note the difference: `information_schema` reports `numeric` while `pg_attribute` plus `format_type` reports `numeric(12,2)`.

The most useful catalogs and helpers:

| Object | Contents |
|---|---|
| `pg_class` | every relation: tables, indexes, views, sequences (`relkind`: `r` table, `i` index, `v` view, `m` materialized view, `S` sequence, `p` partitioned table); `reltuples` and `relpages` are estimates |
| `pg_attribute` | columns |
| `pg_namespace` | schemas |
| `pg_index`, `pg_indexes` | indexes (`pg_indexes` gives the `CREATE INDEX` text) |
| `pg_constraint` | primary, unique, foreign key and check constraints; `pg_get_constraintdef(oid)` renders them |
| `pg_proc`, `pg_type`, `pg_extension`, `pg_trigger` | functions, types, extensions, triggers |
| `pg_roles`, `pg_auth_members` | roles and membership (`pg_authid` has hashes, superuser only) |
| `pg_settings`, `pg_file_settings` | configuration with source, context and pending restart |
| `pg_stat_*`, `pg_statio_*` | activity and I/O statistics |
| `pg_get_viewdef(view)`, `pg_get_functiondef(func)`, `pg_get_indexdef(idx)` | reconstruct DDL |

```sql
SELECT conname, contype, pg_get_constraintdef(oid)
FROM pg_constraint WHERE conrelid = 'orders'::regclass ORDER BY conname;
```

```text
           conname           | contype |                          pg_get_constraintdef                         
-----------------------------+---------+------------------------------------------------------------------------
 orders_created_at_not_null  | n       | NOT NULL created_at
 orders_customer_id_fkey     | f       | FOREIGN KEY (customer_id) REFERENCES customers(id)
 orders_pkey                 | p       | PRIMARY KEY (id)
 orders_status_check         | c       | CHECK ((status = ANY (ARRAY['pending'::text, 'paid'::text, 'shipped'::text, 'cancelled'::text])))
 ...
```

(`orders` has eight constraint rows in PostgreSQL 18 because `NOT NULL` constraints are now catalogued as `n` entries; output shortened.)

```sql
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'orders';
```

```text
      indexname      |                                  indexdef                                   
---------------------+-----------------------------------------------------------------------------
 orders_pkey         | CREATE UNIQUE INDEX orders_pkey ON public.orders USING btree (id)
 orders_customer_idx | CREATE INDEX orders_customer_idx ON public.orders USING btree (customer_id)
 orders_created_idx  | CREATE INDEX orders_created_idx ON public.orders USING btree (created_at)
```

Number of tables per schema (this shows that the catalogs themselves are in `pg_catalog`):

```text
      nspname       | count 
--------------------+-------
 pg_catalog         |    64
 public             |    17
 app                |     6
 information_schema |     4
```

**`regclass`** is a handy type: `'orders'::regclass` turns a name into the table's OID and respects `search_path`; `oid::regclass` turns an OID back into a name (it printed `orders` above). **Where the config lives:**

```sql
SELECT name, setting, source, pending_restart FROM pg_settings WHERE name IN ('archive_mode', 'max_connections');
SELECT sourcefile, sourceline, name, setting FROM pg_file_settings WHERE name IN ('archive_mode', 'wal_level');
SHOW data_directory;   SHOW config_file;   SHOW hba_file;
```

`pg_file_settings` shows what each line of the configuration files would set, including errors, so you can check a change before reloading.

Never write to the catalogs. Use DDL. And do not rely on the exact column layout of `pg_*` catalogs across major versions (for example `pg_stat_bgwriter` checkpoint columns moved to `pg_stat_checkpointer` in PostgreSQL 17); `information_schema` is more stable but incomplete.

---

## 14. Command-line utilities beyond psql

PostgreSQL ships a family of small client programs. They accept the same connection options (`-h -p -U -d`, `PGHOST`...):

| Tool | Purpose | Example |
|---|---|---|
| `createdb`, `dropdb` | create/drop a database | `createdb -T shop_template test1` |
| `createuser`, `dropuser` | create/drop a role | `createuser --pwprompt app` |
| `pg_isready` | is the server accepting connections? (health checks) | `pg_isready -h db -p 5432` |
| `pg_dump`, `pg_restore`, `pg_dumpall` | logical backup and restore (note 16) | |
| `pg_basebackup`, `pg_verifybackup`, `pg_combinebackup` | physical backups (note 16) | |
| `vacuumdb` | run `VACUUM`/`ANALYZE` across databases | `vacuumdb --analyze-only --verbose -d shop` |
| `reindexdb` | rebuild indexes | `reindexdb --concurrently -d shop -t orders` |
| `clusterdb` | physically reorder tables by an index | rarely needed |
| `pg_ctl` | start, stop, restart, reload, promote a server | `pg_ctl -D $PGDATA reload` |
| `initdb` | create a new cluster | |
| `pg_controldata` | read the control file of a cluster (state, checkpoint, system id) | |
| `pg_waldump`, `pg_receivewal`, `pg_resetwal`, `pg_rewind` | WAL and recovery tooling (dangerous ones: `pg_resetwal`) | |
| `pg_upgrade` | in-place major version upgrade | |
| `pg_amcheck` | check tables and indexes for corruption | |
| `pgbench` | built-in benchmarking tool | `pgbench -i -s 10 shop && pgbench -c 10 -T 30 shop` |

Real outputs from our scratch cluster:

```bash
pg_isready -h /tmp/pgsock_c -p 54403
pg_controldata $PGDATA | grep -E "cluster state|Latest checkpoint location|checksum"
vacuumdb --analyze-only --verbose -d shop -t customers
```

```text
/tmp/pgsock_c:54403 - accepting connections
Database cluster state:               in production
Latest checkpoint location:           0/2503DF38
Data page checksum version:           1
vacuumdb: vacuuming database "shop"
INFO:  analyzing "public.customers"
INFO:  "customers": scanned 6 of 6 pages, containing 602 live rows and 1 dead rows; 602 rows in sample, 602 estimated total rows
```

Notes: `pg_isready` returns exit code 0 when ready, which is exactly what a Docker or Kubernetes health check needs (note 17). `Data page checksum version: 1` means data checksums are on (the default for `initdb` since PostgreSQL 18): corrupted pages are detected when read. `reindexdb --concurrently` rebuilds indexes without blocking writes (it uses `REINDEX CONCURRENTLY`). `pgbench` is the standard tool to generate synthetic load for sizing and tuning experiments (unverified locally).

Monitoring and analysis tools beyond the standard distribution (unverified locally): **pg_stat_statements** (note 14), **pgBadger** (log analyzer), **pg_top** / **pgcenter** (a `top` for PostgreSQL), **postgres_exporter** + **Prometheus** + **Grafana** (dashboards and alerts), **pganalyze**, **Datadog**, **check_postgres**, and **pgwatch**. Index and bloat diagnostics: `pgstattuple` and `pg_buffercache` (contrib extensions, both available in our scratch installation), and `pg_repack`.

---

## 15. GUI tools and pgcli

### GUI clients

Graphical tools are good for browsing schemas, drawing ER diagrams, editing small data sets by hand and visual query plans. None was installed or run for this note (unverified locally); they all speak the same protocol as `psql`.

| Tool | Notes |
|---|---|
| **pgAdmin 4** | the official, free, web-based admin tool; server dashboards, query tool with graphical `EXPLAIN`, backup/restore dialogs |
| **DBeaver** (Community/Pro) | free universal client for many databases; ER diagrams, data export, good for mixed environments |
| **DataGrip** (JetBrains) | paid IDE for databases; excellent completion and refactoring |
| **TablePlus**, **Postico** (macOS), **Beekeeper Studio**, **Navicat** | polished, lighter GUIs |
| **VS Code / Cursor extensions** (PostgreSQL by Microsoft, SQLTools) | query from the editor you already use |
| **Supabase Studio**, **Neon console** | built-in table editor and SQL editor for those platforms |
| **Metabase, Superset, Grafana** | BI and dashboards on top of read-only roles |

Practical advice for GUIs:

- Connect with a **read-only role** by default; use a separate, clearly named connection for write access. In production never leave an auto-commit-off transaction open from a GUI: an unfinished transaction holds locks and blocks vacuum (the `idle in transaction` symptom from section 9).
- Turn on `EXPLAIN (ANALYZE, BUFFERS)` plan visualization (pgAdmin, DBeaver, DataGrip, or the web tools explain.dalibo.com and explain.depesz.com) to read plans faster.
- Be careful that tools which "edit data in the grid" generate `UPDATE`s by primary key; tables without a primary key can be edited wrongly.
- Do not paste production data or connection strings into online tools without checking the privacy policy.

### pgcli

**pgcli** is a drop-in replacement for `psql` with smarter autocompletion (it knows your table and column names and suggests columns after `SELECT ... FROM table`), syntax highlighting, multi-line editing and a pager. Install with `pip install pgcli` or `brew install pgcli`, then run it like psql:

```bash
pgcli -h localhost -U web_app shop
pgcli postgresql://web_app@localhost:5432/shop
```

(Unverified locally: not installed.) It supports most backslash commands (`\dt`, `\d`, `\x`, `\timing`, named queries with `\ns`), keeps a config at `~/.config/pgcli/config` (set `multi_line`, `smart_completion`, `keyword_casing`, a prompt, and `less_chatty`), and has a "destructive command warning" for statements like `DELETE` and `DROP` without `WHERE`/confirmation, a sensible guard for production sessions. Its sibling **mycli** is for MySQL. Both are good for interactive work; use plain `psql` for scripts and servers where you cannot install extras.

---

## 16. A troubleshooting runbook

Common situations and the first commands to run, using what this note covered:

**"The app is slow right now."**

```sql
SELECT pid, now() - query_start AS runtime, wait_event_type, wait_event, left(query, 80) AS query
FROM pg_stat_activity WHERE state = 'active' AND pid <> pg_backend_pid() ORDER BY runtime DESC;
```

Look at the oldest queries and their wait events. `Lock` means blocking (section 11); `IO` means disk; `Client` means the application is slow to read results.

**"Requests hang."**

Check blockers (section 11 query) and `idle in transaction` sessions. Cancel or terminate the root blocker (section 10), then find why the transaction was left open.

**"too many connections".**

```sql
SELECT count(*), state FROM pg_stat_activity GROUP BY state;
SHOW max_connections;
```

Find which `application_name` owns the connections, fix pool sizes, add a pooler (note 17).

**"Disk is filling up."**

```sql
SELECT pg_size_pretty(pg_database_size(datname)), datname FROM pg_database ORDER BY pg_database_size(datname) DESC;
SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained FROM pg_replication_slots;
SELECT * FROM pg_stat_archiver;
```

Look at the biggest tables (section 12), replication slots retaining WAL, a failing archive command, and temp files (`log_temp_files`).

**"Did the migration work?"**

```text
\d tablename          \di+ tablename*          \dx
```

and compare the catalog with expectation (`pg_constraint`, `pg_indexes`), checking for `INVALID` indexes left by a failed `CREATE INDEX CONCURRENTLY`:

```sql
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
```

**"What changed in the configuration?"**

```sql
SELECT name, setting, source, sourcefile FROM pg_settings WHERE source NOT IN ('default', 'override') ORDER BY name;
```

Habits that save careers: check `\conninfo` before running anything destructive; wrap risky changes in `BEGIN; ... ROLLBACK;` first and look at the row counts; run `SELECT` with the same `WHERE` before an `UPDATE`/`DELETE`; keep `-X` and `ON_ERROR_STOP` in scripts; and use a prompt that shows the environment and transaction state.

---

## Quick Cheat Sheet

```text
\?  \h CMD     help                         \q          quit
\conninfo      where am I                   \c db [user] switch database
\l   \dn       databases, schemas           \dt[+] [pat] tables (+ sizes)
\d[+] name     describe table               \di+ \dv \dm \ds \dT  index/view/matview/sequence/type
\df[+] \sf fn  functions, function source   \dx  extensions       \du  roles
\dp \ddp       privileges, default privs    \x [auto]  expanded   \timing  time queries
\pset null '∅' \pset format csv             \o file / \o   output redirect
\g file | \g | cmd   run & redirect         \gdesc  column types   \gset  query -> variables
\gexec  run each result as SQL              \watch [i=sec c=n]  repeat   \crosstabview  pivot
\copy t FROM/TO 'file' CSV HEADER           \i file  \ir file  include   \! cmd  shell
\set var val   :var  :'var'  :"var"         \if :{?var} ... \else ... \endif   \echo
\e  \ef fn  edit buffer / function          \s  history        \password role
```

```bash
psql -X -v ON_ERROR_STOP=1 -1 -f migration.sql        # safe script run
psql -At -F, -c "SELECT ..." > out.csv                # quick export
psql "postgresql://u@h:5432/db?sslmode=require&application_name=me"
pg_isready -h host -p 5432                            # health check
```

```sql
-- Operations
SELECT pid, state, wait_event_type, now()-query_start AS age, left(query,60) FROM pg_stat_activity WHERE state <> 'idle';
SELECT pg_cancel_backend(pid);   SELECT pg_terminate_backend(pid);
SELECT pg_blocking_pids(pid);
SELECT pg_size_pretty(pg_total_relation_size('t')), pg_size_pretty(pg_database_size(current_database()));
SELECT * FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 10;
SELECT * FROM pg_indexes WHERE tablename = 't';   SELECT 't'::regclass;
SELECT name, setting, source FROM pg_settings WHERE name = 'work_mem';
```

---

## Practice Questions

**1. What is the difference between `COPY` and `\copy`, and which should you normally use?**

<details><summary>Answer</summary>

`COPY` runs on the server and reads or writes files on the server's file system, requiring superuser or the `pg_read_server_files` / `pg_write_server_files` roles. `\copy` is a `psql` meta-command that reads or writes files on the client machine and streams the data over the connection using `COPY ... STDIN/STDOUT`, needing only normal table privileges. Normally you want `\copy`, since you work from your machine against a database whose file system you cannot or should not touch.
</details>

**2. A script run with `psql -f migrate.sql` hit an error on line 10, yet lines 11 to 50 still ran and left the schema half-changed. How do you prevent that?**

<details><summary>Answer</summary>

By default `psql` keeps going after an error. Run it with `-v ON_ERROR_STOP=1` (or `\set ON_ERROR_STOP on` at the top of the file) so it stops at the first error and exits with a non-zero status, and with `-1`/`--single-transaction` so that everything is rolled back on failure (not possible for statements that cannot run in a transaction, such as `CREATE INDEX CONCURRENTLY`). We verified that a failing `--single-transaction` run left no table behind.
</details>

**3. How do you safely put a user-supplied value into a psql script?**

<details><summary>Answer</summary>

Pass it with `-v name=value` and reference it as `:'name'`, which psql expands as a properly quoted SQL literal (use `:"name"` for an identifier). Plain `:name` is pasted verbatim and is unsafe for untrusted text. In application code use parameterized queries instead of psql variables.
</details>

**4. A query has been stuck for ten minutes. Describe how you find out why, and how you resolve it.**

<details><summary>Answer</summary>

Look it up in `pg_stat_activity` (`state`, `wait_event_type`, `wait_event`, `query_start`). If it waits on `Lock`, run `SELECT pg_blocking_pids(pid)` (or the blocked/blocking join) to find the blocker, and inspect the blocker's `state`; often it is `idle in transaction` from an application that never committed. Resolve with `pg_cancel_backend(blocker_pid)` and, if needed, `pg_terminate_backend(blocker_pid)`, then fix the cause with timeouts (`idle_in_transaction_session_timeout`, `lock_timeout`) and short transactions. If the wait is `IO` or the query is active and CPU-bound, look at its plan with `EXPLAIN (ANALYZE, BUFFERS)`.
</details>

**5. What is the difference between `pg_cancel_backend` and `pg_terminate_backend`?**

<details><summary>Answer</summary>

`pg_cancel_backend(pid)` cancels the session's current query (like Ctrl-C) and leaves the connection open (an open transaction is marked aborted). `pg_terminate_backend(pid)` closes the entire connection, rolling back its transaction. Try cancel first; terminate when cancel is ignored or the session is idle in a transaction and holding locks. Never `kill -9` a backend, because that forces the whole server to restart.
</details>

**6. Why would you query `pg_catalog` instead of `information_schema`, and why might you prefer the opposite?**

<details><summary>Answer</summary>

`pg_catalog` is complete (indexes, partitions, storage details, exact types like `numeric(12,2)`, extensions) and fast, but its layout is PostgreSQL specific and changes between versions. `information_schema` is the SQL standard, portable across databases and more stable between versions, but slower, filtered by your privileges, and missing PostgreSQL-specific details. Use `information_schema` for portable tooling and `pg_catalog` for PostgreSQL-specific administration.
</details>

**7. Write a query that lists the ten largest tables with their index sizes in human-readable form.**

<details><summary>Answer</summary>

```sql
SELECT c.relname,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS total,
       pg_size_pretty(pg_relation_size(c.oid))       AS heap,
       pg_size_pretty(pg_indexes_size(c.oid))        AS indexes
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public' AND c.relkind IN ('r', 'm')
ORDER BY pg_total_relation_size(c.oid) DESC
LIMIT 10;
```

`pg_total_relation_size` includes indexes and TOAST; for partitioned tables sum the partitions (the parent has size zero).
</details>

**8. What does `\gexec` do, and give an example of using it for administration.**

<details><summary>Answer</summary>

`\gexec` sends each value of the query result to the server as a SQL statement, so you can generate and run statements in one step. Example: `SELECT format('VACUUM (ANALYZE) %I.%I', schemaname, relname) FROM pg_stat_user_tables WHERE n_dead_tup > 10000 \gexec` vacuums every table with many dead tuples. Use `%I` to quote identifiers. Inspect the generated statements first by running the query without `\gexec`.
</details>

**9. What should go into `~/.psqlrc`, and why use `-X` in scripts?**

<details><summary>Answer</summary>

Personal comfort settings: `\pset null`, `\x auto`, `\timing on`, history size, completion keyword case, a prompt showing user, database and transaction state, and macros such as `:activity` for frequent queries. Scripts and CI should run `psql -X` to skip `~/.psqlrc`, so one person's settings (timing output, expanded mode, NULL display) cannot change the output or behavior of an automated job.
</details>

**10. After a failed `CREATE INDEX CONCURRENTLY`, how do you detect and fix the leftover problem?**

<details><summary>Answer</summary>

A failure leaves an `INVALID` index that still adds write overhead but is not used by queries. Find it with `SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;` (in `psql`, `\d tablename` also marks it `INVALID`). Drop it with `DROP INDEX CONCURRENTLY name;` and run `CREATE INDEX CONCURRENTLY` again once the cause (a deadlock, a unique violation in existing data, a cancelled statement) is fixed.
</details>
