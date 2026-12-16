# PostgreSQL Backup, Replication and High Availability

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The problem: failure, loss and recovery goals](#1-the-problem-failure-loss-and-recovery-goals)
2. [Logical backups with pg_dump](#2-logical-backups-with-pg_dump)
3. [Restoring with pg_restore and psql](#3-restoring-with-pg_restore-and-psql)
4. [pg_dumpall and cluster-wide objects](#4-pg_dumpall-and-cluster-wide-objects)
5. [Physical base backups](#5-physical-base-backups)
6. [WAL archiving and point in time recovery](#6-wal-archiving-and-point-in-time-recovery)
7. [Streaming replication](#7-streaming-replication)
8. [Replicas for read scaling](#8-replicas-for-read-scaling)
9. [Logical replication](#9-logical-replication)
10. [Failover, promotion and split brain](#10-failover-promotion-and-split-brain)
11. [Patroni and managed services](#11-patroni-and-managed-services)
12. [Zero-downtime schema migrations](#12-zero-downtime-schema-migrations)
13. [A backup and recovery plan you can defend](#13-a-backup-and-recovery-plan-you-can-defend)
14. [Quick Cheat Sheet](#quick-cheat-sheet)
15. [Practice Questions](#practice-questions)

---

## 1. The problem: failure, loss and recovery goals

Servers die, disks corrupt, people run `DROP TABLE` in the wrong terminal, and a bad deploy deletes the wrong rows. High availability and backups solve different problems, and you need both:

| Problem | Replication / HA helps? | Backup helps? |
|---|---|---|
| Server or disk crashes | yes (failover to a replica) | yes (slow restore) |
| Datacenter outage | yes (replica in another zone) | yes |
| Accidental `DROP TABLE` or bad `UPDATE` | **no** (replicated instantly to every replica) | yes (restore, or point in time recovery) |
| Software bug corrupts data silently | no | yes, if you kept older backups |
| Ransomware or malicious deletion | no | yes, if backups are isolated and immutable |

Two numbers define what you need to build:

- **RPO** (recovery point objective): how much recent data you can afford to lose. "We can lose 5 minutes" needs frequent WAL archiving; "zero" needs synchronous replication.
- **RTO** (recovery time objective): how long you can be down. A restore of a 2 TB database from backup takes hours; a failover to a standby takes seconds to minutes.

This note covers the whole ladder: logical dumps, physical base backups, WAL archiving with point in time recovery (PITR), streaming and logical replication, failover, and migrating schemas without downtime. Everything marked "run" was executed on PostgreSQL 18.4 against scratch clusters (a primary and, at different times, a streaming replica, a logical subscriber and a PITR restore). Pieces involving Patroni and cloud services are described conceptually and marked "unverified locally".

---

## 2. Logical backups with pg_dump

`pg_dump` connects like any client and reads a **consistent snapshot** of **one database** (it uses a single transaction with `REPEATABLE READ` semantics, so concurrent writes do not corrupt the dump). It produces a logical description: SQL statements or an archive that recreates the schema and data. It does not block normal reads and writes (it takes only light locks that conflict with schema changes).

Four output formats, from the same database:

```bash
pg_dump -d shop -Fp -f shop.sql        # plain SQL text
pg_dump -d shop -Fc -f shop.dump       # custom: compressed single file
pg_dump -d shop -Fd -j 2 -f shop_dir   # directory: one file per table, parallel dump
pg_dump -d shop -Ft -f shop.tar        # tar archive (no compression, rarely used)
```

Sizes we measured for the same small database:

```text
 780582  shop.dump      (custom, compressed)
12974847 shop.sql       (plain SQL)
13033472 shop.tar       (tar)
     768 shop_dir/      (directory; contains 4039.dat.gz, 4041.dat.gz, ... plus toc.dat)
```

| Format | Restore tool | Compressed | Selective restore | Parallel dump | Parallel restore |
|---|---|---|---|---|---|
| plain (`-Fp`) | `psql -f` | only if you pipe through gzip | no | no | no |
| custom (`-Fc`) | `pg_restore` | yes | yes | no | yes (`-j`) |
| directory (`-Fd`) | `pg_restore` | yes | yes | yes (`-j`) | yes (`-j`) |
| tar (`-Ft`) | `pg_restore` | no | yes | no | no |

Recommendation: **custom** for small and medium databases, **directory with `-j`** for big ones, **plain** when you want to read or diff the SQL or load into a different tool.

A plain dump begins like this (trimmed):

```text
--
-- PostgreSQL database dump
--

\restrict 1POjZ9pEiVAHhINuA85ycA7C2H5ThdfZI4ToxOuKaJebPVMTSE3ADeSUEz1iJnv

-- Dumped from database version 18.4 (Homebrew)
-- Dumped by pg_dump version 18.4 (Homebrew)

SET statement_timeout = 0;
...
CREATE TABLE public.customers (
    id bigint NOT NULL,
    name text NOT NULL,
    ...
```

The `\restrict` line is a recent security hardening: it makes `psql` refuse to interpret further backslash commands from a maliciously crafted dump. It means you should restore plain dumps with a `psql` of the same or newer minor version.

Useful options:

| Option | Effect |
|---|---|
| `--schema-only` / `-s` | structure only, no data |
| `--data-only` / `-a` | data only |
| `-t table` / `-T table` | include / exclude tables (patterns allowed, e.g. `-T 'hot_*'`) |
| `-n schema` / `-N schema` | include / exclude schemas |
| `--exclude-table-data=t` | keep the table definition, skip its rows |
| `-j N` | parallel jobs (directory format only) |
| `--no-owner`, `--no-privileges` | skip `OWNER TO` and `GRANT` statements (useful when restoring to a different server) |
| `--create` | include `CREATE DATABASE` and per-database settings |
| `-Z N` or `--compress=zstd` | compression level or method |

A slimmer dump that leaves out scratch tables and the data of a big table:

```bash
pg_dump -d shop -Fc -T bloat_demo -T 'hot_*' --exclude-table-data=order_items_h -f slim.dump
```

which produced a 110,298 byte file instead of 780,582.

You can inspect an archive without restoring it:

```bash
pg_restore -l shop.dump | grep -E "TABLE |INDEX " | head -4
```

```text
254; 1259 16674 TABLE app invoices suryamm
4077; 0 0 ACL app TABLE invoices suryamm
250; 1259 16654 TABLE app notes app_owner
4079; 0 0 ACL app TABLE notes app_owner
```

The table of contents (`-l`) can be edited and fed back with `-L` to restore only some items.

What `pg_dump` does **not** capture:

- Roles and tablespaces (they belong to the cluster): use `pg_dumpall` (section 4).
- Per-database settings (`ALTER DATABASE ... SET`) unless you use `--create`. In the capstone note this difference made a checksum comparison look wrong even though the data was identical.
- Anything after the snapshot moment: a dump is a point in time at the **start** of the dump.

Limits of logical backups: they must read and re-insert every row, so restoring a multi-terabyte database can take many hours (index builds included), and they give you no point in time recovery. They are best for small and medium databases, for upgrades between major versions, for copying a subset, and as a second line of defense.

Real-world tips:

- Pipe to compression and offsite storage: `pg_dump -Fc db | gpg --encrypt ... | aws s3 cp - s3://bucket/db-$(date +%F).dump.gpg`. Always encrypt backups that contain personal data.
- Dump from a replica to keep load off the primary (but see the recovery-conflict caveat in section 8).
- Use `-Fc` with `--lock-wait-timeout=60s` on busy systems so that a pending schema change does not stall the dump.

---

## 3. Restoring with pg_restore and psql

Plain dumps are replayed through `psql`:

```bash
createdb shop_copy
psql -d shop_copy -v ON_ERROR_STOP=1 -f shop.sql
```

`ON_ERROR_STOP=1` stops at the first error instead of ploughing on. Add `--single-transaction` (`-1`) to make the whole restore all-or-nothing.

Archives (custom, directory, tar) are restored with `pg_restore`:

```bash
createdb shop_restored
pg_restore -d shop_restored -j 2 --no-owner --exit-on-error shop.dump
```

Result: restore succeeded and `select count(*) from orders` returned 2000 and `order_items` 4000, matching the source.

Selective restore of one table into a new database:

```bash
createdb shop_partial
pg_restore -d shop_partial -t customers shop.dump
psql -d shop_partial -c "\dt"
```

```text
            List of tables
 Schema |   Name    | Type  |  Owner  
--------+-----------+-------+---------
 public | customers | table | suryamm
(1 row)
```

You can also output SQL instead of restoring, for example to look at one table's definition:

```bash
pg_restore -f - --schema-only -t products shop.dump | grep -E "^CREATE"
```

```text
CREATE TABLE public.products (
```

Restoring **over an existing database** is where people get hurt. When we ran `pg_restore -d shop_restored shop.dump` again on a database that already had the objects, it printed errors for every object that existed and finished with:

```text
pg_restore: warning: errors ignored on restore: 84
```

To replace objects, use `--clean --if-exists` (drops before creating), or better, restore into a fresh database and swap. Options worth knowing:

| Option | Effect |
|---|---|
| `-j N` | parallel restore: loads tables in parallel and builds indexes in parallel |
| `--clean --if-exists` | drop objects before recreating them |
| `--create` | create the database named in the archive (connect to `postgres` first) |
| `--no-owner`, `--no-privileges` | ignore ownership and grants from the source |
| `-t`, `-n`, `-L list` | restore selected tables, schemas, or items from an edited list |
| `--single-transaction` | wrap in one transaction (cannot be combined with `-j`) |
| `--data-only`, `--schema-only` | partial restores |
| `--disable-triggers` | for data-only restores into tables with foreign keys (superuser) |

Speed tips for large restores: use `-j` with the number of cores, set `maintenance_work_mem` high (1 to 2 GB) and `max_wal_size` large during the restore, and temporarily disable `fsync` **only** on a restore into a throwaway instance whose failure you would simply redo. Run `ANALYZE` afterwards: planner statistics were historically not part of a dump (PostgreSQL 18's `pg_dump` includes them by default and has `--no-statistics`, but dumps from older versions do not), and fresh statistics are cheap insurance.

The restore-test habit: **a backup you have never restored is not a backup.** Restore on a schedule into a scratch instance, compare row counts or checksums, and time it: that time is your real RTO for logical recovery.

---

## 4. pg_dumpall and cluster-wide objects

Roles, their passwords, role memberships and tablespaces are cluster-level objects that `pg_dump` does not include. `pg_dumpall` dumps **everything**, in plain SQL only:

```bash
pg_dumpall --globals-only > globals.sql     # roles and tablespaces only
pg_dumpall > everything.sql                 # all databases + globals (plain SQL, no parallelism)
```

Excerpt of `--globals-only` on our scratch cluster:

```text
CREATE ROLE analyst;
ALTER ROLE analyst WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB LOGIN NOREPLICATION NOBYPASSRLS PASSWORD 'SCRAM-SHA-256$4096:...';
CREATE ROLE app_owner;
ALTER ROLE app_owner WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB NOLOGIN NOREPLICATION NOBYPASSRLS;
...
```

(The password hash is shown truncated here. The dump contains hashes, so treat it as a secret.)

A typical routine for a whole-server logical backup is `pg_dumpall --globals-only` once, plus `pg_dump -Fc` per database. On restore, load the globals first (so that `OWNER TO` and `GRANT` statements find their roles), then restore each database.

On managed services you cannot run `pg_dumpall` against all of it (no superuser); you dump roles by hand or recreate them from infrastructure code.

---

## 5. Physical base backups

A **physical backup** copies the actual data files. It is much faster to restore for large databases than a logical dump (no re-inserting rows or rebuilding indexes), covers the **entire cluster**, and is the foundation for replicas and point in time recovery.

`pg_basebackup` takes one over the replication protocol while the server is running and consistent:

```bash
pg_basebackup -D /backups/base -Ft -z -P -X stream -c fast
```

- `-Ft -z`: tar format, gzip compressed. Omit for a plain copy of the directory (`-Fp`).
- `-X stream`: stream the WAL generated during the backup in parallel, so the backup is self-contained.
- `-c fast`: do the starting checkpoint immediately (otherwise it can wait up to `checkpoint_timeout`).
- `-P`: progress.

Output and contents on our 113 MB scratch cluster:

```text
113250/113250 kB (100%), 1/1 tablespace
 296929 backup_manifest
12862236 base.tar.gz
   17096 pg_wal.tar.gz
```

(`base.tar.gz` is the data directory; `pg_wal.tar.gz` is the WAL streamed during the copy; `backup_manifest` lists files and checksums.)

The server must allow replication connections: a role with `REPLICATION` (or superuser), a `replication` line in `pg_hba.conf`, `wal_level` of `replica` or higher, and `max_wal_senders` of at least 1 (default 10).

Verify a base backup, which checks every file against the manifest:

```bash
pg_verifybackup -n /backups/base
```

```text
backup successfully verified
```

(`-n` skips WAL parsing, which is required for tar-format backups; a plain-format backup can also have its WAL checked.)

### Incremental backups (PostgreSQL 17+)

Instead of copying the whole database every night, take one full backup and then incremental backups that copy only changed blocks. This needs `summarize_wal = on` on the server.

```bash
pg_basebackup -D full1 -c fast -X stream
# ... data changes ...
pg_basebackup -D incr1 -c fast -X stream --incremental=full1/backup_manifest
pg_combinebackup full1 incr1 -o combined
```

We ran exactly this on the scratch cluster, after adding 500 rows between the two backups:

```text
full1:      220576 kB
incr1:       30968 kB
combined:   220664 kB
```

The incremental backup was about 14 percent the size of the full one, `pg_combinebackup` reassembled a complete data directory, and starting a server on it returned the 500 new rows. Incremental backups shorten backup windows and storage; the restore needs the whole chain.

### The tools people actually use

Hand-written `pg_basebackup` scripts are fine for learning. In production most teams use a purpose-built tool that adds retention, compression, parallelism, encryption, cloud storage, verification and WAL archiving in one: **pgBackRest**, **Barman**, **WAL-G** (all unverified locally; none were installed). The concepts below (base backup plus WAL archive) are exactly what they automate.

### The old-style alternative: file system snapshots

Snapshots of the volume (LVM, ZFS, EBS) work if they are **atomic across the data directory and WAL** (one consistent snapshot) or if you bracket them with `pg_backup_start()` / `pg_backup_stop()`. Copying the data directory with `cp` or `rsync` while the server runs, without these, produces an inconsistent, unusable backup.

---

## 6. WAL archiving and point in time recovery

Every change is written first to the **write-ahead log (WAL)**, a series of 16 MB segment files. A base backup is a snapshot at time T0. If you also keep **every WAL segment generated after T0**, you can replay them on top of the base backup and stop at *any* moment after T0. That is **point in time recovery (PITR)**: "restore the database as it was at 12:55:29, one second before someone dropped the table".

Setting it up has two halves.

**1. Continuous archiving** on the primary:

```text
# postgresql.conf
wal_level = replica
archive_mode = on
archive_command = 'test ! -f /backups/arch/%f && cp %p /backups/arch/%f'
```

`%p` is the path of the WAL segment and `%f` its file name. The command must return success only if the file is safely stored, and it must not overwrite an existing file. Production commands copy to object storage (`aws s3 cp`, `wal-g wal-push`, `pgbackrest archive-push`); newer PostgreSQL versions also offer `archive_library` for modules instead of shell commands. `archive_mode` requires a restart. To bound the data you can lose, add `archive_timeout = 60` so a segment is archived at least every minute even when it is not full.

Monitor it; a failing archive command makes WAL pile up on the primary until the disk fills:

```sql
SELECT archived_count, failed_count, last_archived_wal FROM pg_stat_archiver;
```

```text
 archived_count | failed_count |    last_archived_wal     
----------------+--------------+--------------------------
              5 |            0 | 000000010000000000000010
```

**2. A base backup** (section 5) taken at some point.

### A real PITR run

On the scratch cluster we did the following, in order:

1. Took a base backup (`pg_basebackup ... -Ft -z -X stream`).
2. Created `pitr_demo` with 5 rows, forced a WAL segment switch (`SELECT pg_switch_wal();`), and recorded the time: `2026-12-16 12:55:29.214308+05:30`.
3. Two seconds later, simulated the disaster: `DROP TABLE pitr_demo;` and switched the WAL segment again so it was archived (5 segments in the archive).

To recover, extract the base backup into a **new, empty directory** (never on top of the damaged cluster), put the streamed WAL into `pg_wal`, and tell PostgreSQL how to fetch archived WAL and where to stop:

```bash
mkdir pitr && chmod 700 pitr
tar -xzf base/base.tar.gz -C pitr
tar -xzf base/pg_wal.tar.gz -C pitr/pg_wal

cat >> pitr/postgresql.auto.conf <<'EOF'
restore_command = 'cp /backups/arch/%f %p'
recovery_target_time = '2026-12-16 12:55:29.214308+05:30'
recovery_target_action = 'promote'
EOF
touch pitr/recovery.signal

pg_ctl -D pitr start
```

The server log shows the recovery process:

```text
LOG:  starting backup recovery with redo LSN 0/E000028, checkpoint LSN 0/E000080, on timeline ID 1
LOG:  starting point-in-time recovery to 2026-12-16 12:55:29.214308+05:30
LOG:  redo starts at 0/E000028
LOG:  completed backup recovery with redo LSN 0/E000028 and end LSN 0/E000120
LOG:  consistent recovery state reached at 0/E000120
LOG:  recovery stopping before commit of transaction 1145, time 2026-12-16 12:55:31.316961+05:30
LOG:  redo done at 0/10001390
LOG:  archive recovery complete
```

"Recovery stopping before commit of transaction 1145" is the `DROP TABLE`. Query the recovered server:

```sql
SELECT * FROM pitr_demo;
SELECT pg_is_in_recovery();
```

```text
1|row 1
2|row 2
3|row 3
4|row 4
5|row 5
f
```

The dropped table is back with its 5 rows, and `pg_is_in_recovery()` is `f` because `recovery_target_action = 'promote'` ended recovery and opened the database for writes. In a real incident you would then dump the lost table from the recovered server and load it into production, or switch production over to the recovered instance.

Recovery targets: `recovery_target_time`, `recovery_target_xid`, `recovery_target_lsn`, and `recovery_target_name` (a restore point you created with `SELECT pg_create_restore_point('before_migration');`, an excellent habit before risky deploys). `recovery_target_inclusive = off` stops just before the target. `recovery_target_action` can be `pause` (inspect first, then `SELECT pg_wal_replay_resume();`), `promote` or `shutdown`.

Concepts and gotchas:

- **Timelines**: each promotion or recovery starts a new timeline (a branch of history), so WAL file names start with a timeline id (`00000001...`). It prevents WAL from the old history being replayed by mistake. `recovery_target_timeline = 'latest'` is the default.
- You need an unbroken sequence of WAL from the base backup onwards. A missing segment stops recovery at that point.
- Keep **older base backups** and the WAL between them for as long as your retention policy demands. Delete WAL only when no retained base backup needs it (tools like pgBackRest manage this).
- Restoring PITR is slower than failing over; rehearse it and time it.
- The restored copy inherits the configuration of the source, including `archive_mode = on` and the archive path. Make sure the restored instance does not write into the production archive. (We set `archive_mode = off` for ours.)

---

## 7. Streaming replication

Streaming replication continuously sends WAL from the **primary** to one or more **standbys (replicas)**, which replay it, so each standby is a byte-for-byte physical copy of the whole cluster. Standbys can serve read-only queries (**hot standby**) and take over if the primary dies.

Building a replica from a base backup takes one command. On the primary, we ran:

```bash
pg_basebackup -D replica_data -R -X stream -c fast -S replica1 -C
```

- `-R` writes the replication configuration for you: it creates `standby.signal` (the marker that makes the server start as a standby) and sets `primary_conninfo` in `postgresql.auto.conf`.
- `-S replica1 -C` creates a **physical replication slot** named `replica1` on the primary.

What `-R` wrote (abbreviated):

```text
primary_conninfo = 'user=... host=''/tmp/pgsock_c'' port=54403 sslmode=prefer ...'
primary_slot_name = 'replica1'
```

Start the standby (on its own port here, since it shares our laptop):

```bash
pg_ctl -D replica_data -o "-p 54404" start
```

On the primary, see the connected standby and its slot:

```sql
SELECT application_name, state, sync_state, sent_lsn, replay_lsn FROM pg_stat_replication;
SELECT slot_name, slot_type, active, restart_lsn FROM pg_replication_slots;
```

```text
 application_name |   state   | sync_state |  sent_lsn  | replay_lsn 
------------------+-----------+------------+------------+------------
 walreceiver      | streaming | async      | 0/1369CB08 | 0/1369CB08

 slot_name | slot_type | active | restart_lsn 
-----------+-----------+--------+-------------
 replica1  | physical  | t      | 0/1369B1D0
```

`state = streaming` and `sent_lsn = replay_lsn` means the standby is fully caught up. On the standby:

```sql
SELECT pg_is_in_recovery();                              -- t
INSERT INTO customers (name, email) VALUES ('x', 'x@x.com');
```

```text
t
ERROR:  cannot execute INSERT in a read-only transaction
```

We then inserted a row on the primary (`Replica Test`) and read it back on the standby a moment later, along with the replication lag:

```sql
SELECT id, name FROM customers ORDER BY id DESC LIMIT 1;
SELECT pg_last_wal_replay_lsn(), now() - pg_last_xact_replay_timestamp() AS lag;
SELECT status, slot_name FROM pg_stat_wal_receiver;
```

```text
 id  |     name     
-----+--------------
 101 | Replica Test

 pg_last_wal_replay_lsn |       lag       
------------------------+-----------------
 0/1369CB08             | 00:00:01.116682

  status   | slot_name 
-----------+-----------
 streaming | replica1
```

(The "lag" computed this way is the age of the last replayed transaction, so it grows when the primary is idle; use `pg_stat_replication.replay_lag` on the primary for a real measure.)

### Asynchronous versus synchronous

By default replication is **asynchronous**: the primary commits without waiting for the standby, so if the primary dies, the last few transactions can be lost (RPO greater than zero, usually milliseconds to seconds). With `synchronous_standby_names = 'FIRST 1 (replica1, replica2)'` and `synchronous_commit = on`, a commit waits until a standby has flushed (or, with `remote_apply`, applied) the WAL: no committed data is lost, at the cost of commit latency and the risk that the primary stalls if all synchronous standbys are down. Common compromise: one synchronous standby in the same region and asynchronous ones elsewhere, or quorum commit (`ANY 1 (a, b, c)`).

### Replication slots

A slot tells the primary "keep the WAL this standby still needs". That prevents the standby from falling too far behind and breaking, but an **abandoned slot makes WAL accumulate until the disk is full**. Monitor `pg_replication_slots` (`active`, `restart_lsn`), drop unused slots (`SELECT pg_drop_replication_slot('replica1');`), and cap retention with `max_slot_wal_keep_size`. `wal_keep_size` is the slot-free alternative that keeps a fixed amount of WAL.

---

## 8. Replicas for read scaling

A hot standby accepts read-only queries, so you can send reporting, analytics, search pages and other read traffic to replicas and keep the primary for writes. Setup: `hot_standby = on` (the default; we saw `on` on our standby).

Design constraints you must respect in the application:

- **Replication lag.** A replica can be seconds or minutes behind. A user who posts a comment and immediately reloads the page from a replica may not see it ("read your own writes" violated). Strategies: read from the primary for a few seconds after a write; stick a user's session to the primary after writing; or compare the LSN (`pg_current_wal_lsn()` after write versus `pg_last_wal_replay_lsn()` on the replica) before choosing where to read. Never use replicas for logic that must see the very latest data (stock reservations, uniqueness checks, payments).
- **Read-only.** Any write attempt fails. Your connection pool or ORM needs two configurations (a writer and a reader) and code that chooses.
- **Recovery conflicts.** A long query on a replica can conflict with WAL that wants to remove rows the query still needs. PostgreSQL then cancels the query (`canceling statement due to conflict with recovery`) or delays replay. Mitigations: `hot_standby_feedback = on` (the replica tells the primary which rows it needs, at the price of some bloat on the primary), `max_standby_streaming_delay` larger for reporting replicas, and keeping analytic queries on a dedicated replica.
- Replicas replicate **everything**, including bloat and the cost of the full WAL stream; they do not reduce write load on the primary.
- Cross-region replicas add network latency to lag.

Routing options: application-level (two connection strings; the ORM's read replica feature), libpq's multi-host connection strings with `target_session_attrs=read-only` / `read-write`, a proxy such as PgBouncer plus HAProxy, Pgpool-II, or the reader endpoint offered by a cloud provider.

```text
postgresql://app@db1:5432,db2:5432/shop?target_session_attrs=read-write
postgresql://app@db1:5432,db2:5432/shop?target_session_attrs=prefer-standby&load_balance_hosts=random
```

(libpq connection-string forms; the first picks whichever host is the writable primary, which is handy during failover. Not run against a real multi-host setup here.)

---

## 9. Logical replication

Physical replication copies bytes and always replicates the whole cluster. **Logical replication** replicates **row changes for chosen tables** using a publish and subscribe model, and the subscriber is an independent, writable database, possibly on a different major version or even a different schema. Use cases: replicating a subset of tables, upgrading major versions with minimal downtime, feeding a reporting or search database, and consolidating data from several systems.

Requirements: `wal_level = logical` on the publisher (restart), tables should have a primary key (or `REPLICA IDENTITY FULL`), and **the subscriber needs the tables to exist already: logical replication does not copy schema.**

We ran it between two scratch clusters:

```sql
-- On the publisher (the primary):
CREATE PUBLICATION shop_pub FOR TABLE customers, products, orders, order_items;
SELECT * FROM pg_publication_tables;
```

```text
 pubname  | schemaname |  tablename  |                   attnames                   | rowfilter 
----------+------------+-------------+----------------------------------------------+-----------
 shop_pub | public     | customers   | {id,name,email,country,created_at}           | 
 shop_pub | public     | products    | {id,name,category,price,stock}               | 
 shop_pub | public     | orders      | {id,customer_id,status,total,created_at}     | 
 shop_pub | public     | order_items | {id,order_id,product_id,quantity,unit_price} | 
```

The subscriber's schema came from `pg_dump --schema-only` of those four tables. Then:

```sql
-- On the subscriber:
CREATE SUBSCRIPTION shop_sub
  CONNECTION 'host=/tmp/pgsock_c port=54403 dbname=shop'
  PUBLICATION shop_pub;
```

```text
NOTICE:  created replication slot "shop_sub" on publisher
CREATE SUBSCRIPTION
```

Behind the scenes PostgreSQL creates a **logical replication slot** on the publisher, copies the existing rows ("initial table sync"), then streams changes. After a few seconds the subscriber had the data and every table was in state `r` (ready):

```sql
SELECT (SELECT count(*) FROM customers) c, (SELECT count(*) FROM orders) o, (SELECT count(*) FROM order_items) oi;
SELECT srsubstate FROM pg_subscription_rel;
```

```text
  c  |  o   |  oi  
-----+------+------
 101 | 2000 | 4000

 srsubstate 
------------
 r
 r
 r
 r
```

Now change data on the publisher, and read it on the subscriber:

```sql
-- publisher
INSERT INTO products (name, category, price, stock) VALUES ('Live Product', 'toys', 9.99, 5);
UPDATE customers SET country = 'JP' WHERE id = 1;
DELETE FROM order_items WHERE id = 1;
```

```text
 id |     name     
----+--------------
 41 | Live Product

 id | country 
----+---------
  1 | JP

 count 
-------
     0
```

(first two queries show the new product and updated country on the subscriber; the third counts `order_items` with id 1, now 0.) On the publisher, `pg_replication_slots` shows the logical slot (`plugin = pgoutput`, `slot_type = logical`, `active = t`), and `pg_stat_replication` shows `shop_sub` in state `streaming`.

### The big limitation: DDL is not replicated

We added a column on the publisher and inserted a row using it:

```sql
ALTER TABLE products ADD COLUMN sku text;
INSERT INTO products (name, category, price, stock, sku) VALUES ('with sku', 'toys', 1, 1, 'S1');
```

The subscriber's log immediately showed the apply worker failing and retrying forever:

```text
ERROR:  logical replication target relation "public.products" is missing replicated column: "sku"
LOG:  background worker "logical replication apply worker" (PID 30991) exited with exit code 1
```

Replication stalled on that transaction until we added the column on the subscriber by hand. The operating rule: **apply schema changes on the subscriber first** (for additive changes), then on the publisher, and monitor subscription errors; for column drops and renames, coordinate carefully.

Other logical replication facts:

- Row filters (`WHERE (...)`) and column lists on publications reduce what is sent (PostgreSQL 15+).
- `UPDATE`/`DELETE` need a **replica identity**: the primary key by default. A table without one cannot replicate updates unless you set `REPLICA IDENTITY FULL`.
- **Sequences are not replicated** in the versions covered here (check the release notes of your version before assuming otherwise). After switching a writer to the subscriber you must set sequence values past the old maximum, for example with `setval`.
- Large objects are not replicated. Failover of logical slots was historically a gap; PostgreSQL 17 added `failover` slots for the subscriber side and `sync_replication_slots` for standbys.
- Conflicts (a unique violation on the subscriber, a missing row for an update) stop the apply worker until fixed. Recent versions log conflicts in more detail and count them in `pg_stat_subscription_stats`.

Cleaning up: drop the subscription first (`DROP SUBSCRIPTION`), which removes the slot on the publisher; an orphaned logical slot holds WAL like any other. When we tore ours down we disabled the subscription, detached the slot (`ALTER SUBSCRIPTION ... SET (slot_name = NONE)`), dropped the subscription, and dropped the slot on the publisher by hand.

| | Physical (streaming) | Logical |
|---|---|---|
| Granularity | whole cluster | chosen tables |
| Standby writable | no | yes |
| Cross major version | no | yes |
| Schema changes | replicated automatically | **not** replicated |
| Sequences | replicated (bytes) | not (traditionally) |
| Best for | HA, read replicas | migrations, selective feeds, upgrades |

---

## 10. Failover, promotion and split brain

**Failover** means a standby becomes the new primary when the old one fails. Mechanically, it is one call:

```sql
SELECT pg_promote();         -- or: pg_ctl promote
```

We promoted our streaming replica:

```text
 pg_promote 
------------
 t
```

A moment later `SELECT pg_is_in_recovery()` returned `f` on it, and inserting a customer succeeded (`INSERT 0 1`, new id 134). Two details from that run deserve attention:

- The new customer id was **134, not 102**. Sequence values are logged to WAL in advance (a batch of 32 at a time), so a promoted standby can resume a sequence ahead of the old primary's last handed-out value. Ids are unique but can have gaps after failover; never rely on gapless sequences.
- On the old primary the replication slot `replica1` became inactive (`active = f`) and, if left alone, would retain WAL forever. After a failover you drop slots that belonged to the replica that no longer follows.

Promotion is only the easy part. A safe failover system must answer:

1. **Detect failure reliably** without false alarms (a network blip should not trigger promotion).
2. **Pick the best standby** (the most advanced one, or the synchronous one).
3. **Fence the old primary** so it cannot accept writes. If the old primary is only partitioned from the network and keeps accepting writes while a new primary also accepts them, you have **split brain**: two diverging histories, and lost or conflicting data when they are reconciled.
4. **Redirect clients** (virtual IP, DNS, proxy, or a connection library that finds the writable host).
5. **Reattach the old primary** as a standby. It may have WAL the new primary never saw, so it must be rewound or rebuilt: `pg_rewind` makes the old primary a follower again without a full copy (it needs `wal_log_hints = on` or data checksums). Unverified locally.

This is hard to get right with hand-written scripts, which is why you use a tool.

---

## 11. Patroni and managed services

### Patroni

**Patroni** is the most widely used open-source HA manager for self-hosted PostgreSQL (unverified locally). Each PostgreSQL node runs a Patroni agent; the agents use a distributed consensus store (etcd, Consul or ZooKeeper, or the Kubernetes API) to hold a **leader lock**. Whoever holds the lock is the primary; if it stops renewing the lock, the standbys race to take it, the best candidate wins, the old primary demotes itself (fencing), and a proxy or load balancer (HAProxy, a virtual IP, or the Kubernetes service) follows the leader. Patroni also manages `pg_rewind`, synchronous mode, replication slots, configuration and switchovers (`patronictl switchover`). Packaged variants include Zalando's **Spilo**, and operators for Kubernetes such as **CloudNativePG**, **Crunchy PGO** and the **Zalando operator**. A pooler (PgBouncer) typically sits in front.

Alternatives: **repmgr**, **Pacemaker/Corosync** clusters, and **pg_auto_failover**. Multi-primary setups (BDR/pgEdge, Citus for sharding) solve different problems and bring conflict handling and complexity.

### Managed services

Most teams now rent HA rather than build it. All of these are unverified locally.

| Service | What you get |
|---|---|
| **Amazon RDS for PostgreSQL** | automated backups with PITR (daily snapshot plus continuous WAL to S3, retention 1 to 35 days), Multi-AZ (a synchronous standby in another zone with automatic failover, usually 1 to 2 minutes), read replicas (asynchronous, cross-region possible), minor-version auto-upgrade, parameter groups instead of `postgresql.conf`. No superuser and no OS access. |
| **Amazon Aurora PostgreSQL** | a PostgreSQL-compatible engine with distributed storage; replicas share storage, so failover is faster and replica lag is lower. |
| **Supabase** | managed PostgreSQL plus auth, storage and realtime APIs; daily backups, PITR as a paid add-on; read replicas on higher plans; exposes the database directly with RLS as a first-class tool (see note 15). |
| **Neon** | serverless PostgreSQL that separates compute from storage: branching (instant copy-on-write copies of a database for dev or preview environments), scale-to-zero compute, a built-in PITR window based on its WAL history. |
| **Google Cloud SQL / AlloyDB, Azure Database for PostgreSQL, Crunchy Bridge, Aiven** | similar HA, backup and replica features with provider-specific tooling. |

What to check in any managed offering: the actual RPO/RTO numbers they promise; whether PITR is included; which extensions are allowed; how maintenance windows and major-version upgrades work; connection limits (use their pooler); how you export your data (`pg_dump` always works, so keep an independent logical backup in your own storage); and the cost of cross-region replication and egress.

Managed services do not remove your responsibilities: you still test restores, size connections, design for replica lag, review slow queries and plan schema migrations.

---

## 12. Zero-downtime schema migrations

Changing a schema on a table that serves traffic is where outages happen, because many `ALTER TABLE` forms take an `ACCESS EXCLUSIVE` lock that blocks every read and write. Two ideas:

1. Prefer operations that are fast and take only brief locks.
2. Use `lock_timeout` so a migration that cannot get its lock **fails fast** instead of queueing behind a long query and blocking everyone behind itself.

Why the queue matters: a lock request waits in line. If a long-running query holds a conflicting lock, your `ALTER TABLE` waits, and **every new query on that table queues behind your ALTER**, even simple selects. The table appears frozen. We reproduced the protective behavior: one session held a transaction open on a table, and a migration with a one second `lock_timeout` was attempted:

```sql
SET lock_timeout = '1s';
ALTER TABLE big_orders ADD COLUMN x int;
```

```text
ERROR:  canceling statement due to lock timeout
```

The migration failed after one second, nothing else was blocked, and the column was not added (checked in the catalog: 0 rows). Your migration tool should retry with backoff.

### A table of safe patterns

We ran these on a 1,000,000-row table `big_orders` (timings on a laptop):

```sql
ALTER TABLE big_orders ADD PRIMARY KEY (id);                      -- 635 ms (builds an index)
ALTER TABLE big_orders ADD COLUMN currency text NOT NULL DEFAULT 'USD';   -- 5 ms
CREATE INDEX CONCURRENTLY big_orders_cust_idx ON big_orders (customer_id); -- 541 ms
ALTER TABLE big_orders ADD CONSTRAINT total_pos CHECK (total >= 0) NOT VALID;  -- 2 ms
ALTER TABLE big_orders VALIDATE CONSTRAINT total_pos;             -- 94 ms
```

```text
 conname   | convalidated 
-----------+--------------
 total_pos | t
```

What each one demonstrates:

| Operation | Safe form | Why |
|---|---|---|
| Add a column with a default | `ADD COLUMN c type NOT NULL DEFAULT 'x'` | Since PostgreSQL 11 a constant default is stored in the catalog, no table rewrite: 5 ms on a million rows. A *volatile* default (`DEFAULT random()` or `clock_timestamp()`) still rewrites the table. |
| Create an index | `CREATE INDEX CONCURRENTLY` | Builds without blocking writes (it takes longer, cannot run inside a transaction, and if it fails leaves an `INVALID` index you must drop). A plain `CREATE INDEX` blocks writes for the whole build. |
| Add a CHECK or foreign key | `ADD CONSTRAINT ... NOT VALID` then `VALIDATE CONSTRAINT` | `NOT VALID` takes a brief lock and checks only new rows; `VALIDATE` scans the table with a weaker lock that does not block writes. |
| Make a column `NOT NULL` | add `CHECK (c IS NOT NULL) NOT VALID`, `VALIDATE`, then `SET NOT NULL` (PostgreSQL skips the scan because the validated check proves it), then drop the check | avoids a long exclusive scan |
| Change a column type | usually requires a rewrite; instead add a new column, backfill in batches, switch, drop | see expand and contract below |
| Drop a column | `DROP COLUMN` is instant (marks it dropped) | but deploy the code that stops using it first |
| Drop an index | `DROP INDEX CONCURRENTLY` | avoids blocking |
| Rename a column or table | fast, but breaks running code | use expand and contract |

### Expand and contract

The safest general technique for changes that old and new application versions must both tolerate:

1. **Expand**: add the new structure alongside the old (new nullable column, new table). Deploy code that writes both.
2. **Backfill**: copy old data to the new structure in small batches (for example 5,000 rows per transaction with a short sleep), so that you do not hold locks or flood the WAL and replicas:

```sql
UPDATE orders SET status_v2 = status
WHERE id IN (SELECT id FROM orders WHERE status_v2 IS NULL ORDER BY id LIMIT 5000);
-- repeat until 0 rows; each batch is its own transaction
```

3. **Switch**: deploy code that reads the new structure.
4. **Contract**: after everything has used the new column for a while, remove the old column and the dual-write code.

Rename `orders.status` to `orders.state` this way: add `state`, dual write (a trigger or application code), backfill, switch reads, stop writing `status`, drop `status`. It takes several deploys, which is the price for zero downtime.

### Other practices

- Put `SET lock_timeout = '3s'; SET statement_timeout = '15min';` at the top of every migration, and retry on lock timeout.
- Run migrations from a dedicated role (note 15) and from CI, not from application start-up in a multi-instance deployment (races).
- Backfills and index builds generate lots of WAL; watch replica lag during them.
- Test migrations on a restored copy of production data to learn their duration and locking.
- Tools that help: **pgroll** and **reshape** (automate expand and contract), **pg_repack** for online table rewrites, **strong_migrations** (Rails) or squawk (a linter for dangerous SQL migrations). All unverified locally.
- For huge data moves or major version upgrades with near-zero downtime, logical replication (section 9) lets you build the new database alongside, let it catch up, and then switch writers in seconds. `pg_upgrade --link` is the in-place alternative: minutes of downtime regardless of data size (unverified locally).

---

## 13. A backup and recovery plan you can defend

Putting the pieces together for a typical production database:

1. **Continuous archiving plus base backups** with pgBackRest, Barman or WAL-G, or your managed service's PITR. Daily (or weekly with incrementals) base backup; WAL archived every minute or less.
2. **A streaming replica in another availability zone** (synchronous if RPO must be zero) managed by Patroni or a managed Multi-AZ setup, for failover.
3. **A logical backup** (`pg_dump -Fc` plus `pg_dumpall --globals-only`) at least daily, stored separately. It protects against subtle issues in physical backups and is portable between major versions.
4. **Offsite, encrypted, immutable copies** in a different account or region so ransomware or an operator mistake cannot delete both data and backups.
5. **Retention** that matches business and legal needs (for example 7 daily, 4 weekly, 12 monthly).
6. **Monitoring and alerts**: archive failures (`pg_stat_archiver.failed_count`), replica lag, replication slot WAL retention, age of the latest backup, disk space on the primary (`pg_wal`).
7. **Restore tests** on a schedule: restore the latest backup to a scratch server, run PITR to a chosen time, verify checksums or row counts, record the time taken.
8. **A written runbook** for "database is down", "we dropped a table", "we need to fail over", with named owners. Practice it.

| Need | Technique |
|---|---|
| Survive a server crash | replica + automatic failover |
| Undo a mistake from 20 minutes ago | PITR |
| Move to a new major version | logical replication or `pg_upgrade` |
| Copy production data to staging | `pg_dump`/`pg_restore` (with anonymization) |
| Fast recovery of a multi-TB database | physical base backup + WAL |
| Protect against deletion of everything | offsite immutable backup |

---

## Quick Cheat Sheet

```bash
# Logical backup / restore
pg_dump -d db -Fc -f db.dump                    pg_dump -d db -Fd -j 4 -f db_dir
pg_dump -d db -s -t tbl                         # schema only, one table
pg_restore -d newdb -j 4 --no-owner db.dump     pg_restore -l db.dump | less
pg_restore -d db --clean --if-exists db.dump    psql -d newdb -v ON_ERROR_STOP=1 -f db.sql
pg_dumpall --globals-only > globals.sql         # roles and tablespaces

# Physical backup / PITR
pg_basebackup -D dir -Ft -z -X stream -c fast -P
pg_verifybackup -n dir                          pg_combinebackup full incr -o out
# postgresql.conf: wal_level=replica  archive_mode=on  archive_command='...'
# restore: restore_command='cp /arch/%f %p'  recovery_target_time='...'  + touch recovery.signal
SELECT pg_create_restore_point('before_migration');     SELECT pg_switch_wal();

# Replication
pg_basebackup -D replica -R -X stream -S slot1 -C          # build a standby
SELECT * FROM pg_stat_replication;                         -- on primary
SELECT pg_is_in_recovery(), pg_last_wal_replay_lsn();      -- on standby
SELECT pg_promote();                                       -- failover
SELECT slot_name, active, restart_lsn FROM pg_replication_slots;
CREATE PUBLICATION p FOR TABLE t;    CREATE SUBSCRIPTION s CONNECTION '...' PUBLICATION p;

# Safe migrations
SET lock_timeout='3s';
ALTER TABLE t ADD COLUMN c int DEFAULT 0 NOT NULL;
CREATE INDEX CONCURRENTLY i ON t(c);
ALTER TABLE t ADD CONSTRAINT k CHECK (...) NOT VALID;   ALTER TABLE t VALIDATE CONSTRAINT k;
```

| Concept | One line |
|---|---|
| RPO / RTO | data you can lose / time you can be down |
| pg_dump | logical, one database, consistent snapshot, portable, slow for huge data |
| Base backup + WAL | physical, whole cluster, fast restore, enables PITR |
| PITR | base backup + archived WAL + `recovery_target_*` |
| Streaming replica | physical copy, read-only, HA, async or sync |
| Logical replication | per table, writable subscriber, no DDL, needs PK |
| Slot | keeps WAL for a consumer; abandoned slots fill the disk |
| Failover | promote + fence old primary + reroute clients |

---

## Practice Questions

**1. Why is replication not a substitute for backups?**

<details><summary>Answer</summary>

Replication copies every change, including mistakes: a `DROP TABLE` or a bad `UPDATE` is applied to all replicas within moments. Backups (with PITR) let you go back to a point before the mistake. Replication protects against hardware and availability failures; backups protect against data loss from logical errors, corruption and malicious deletion. You need both.
</details>

**2. When would you choose `pg_dump -Fd -j 4` over `-Fc`, and what are the limits of `pg_dump` as a disaster recovery tool?**

<details><summary>Answer</summary>

Directory format with `-j` dumps tables in parallel, so it is the choice for large databases; custom format is a single file and cannot be dumped in parallel. As disaster recovery, `pg_dump` is limited: it reads and re-inserts every row and rebuilds indexes (slow for big databases), it captures a single point in time (the start of the dump), it excludes roles, and it offers no point in time recovery. Use physical backups plus WAL archiving for serious RPO/RTO needs and keep dumps as a portable secondary copy.
</details>

**3. You ran `pg_restore -d mydb dump` into a database that already contained the tables and got "errors ignored on restore: 84". What happened and what should you do?**

<details><summary>Answer</summary>

Every `CREATE` statement for an existing object failed and was skipped (pg_restore continues by default), leaving a mix of old and new data. Restore into a fresh empty database instead, or use `--clean --if-exists` to drop objects first, with `--exit-on-error` or `--single-transaction` where appropriate so you never get a half-restored state. Then verify with row counts or checksums.
</details>

**4. What do you need to do point in time recovery, and what does `recovery_target_action = 'promote'` do?**

<details><summary>Answer</summary>

A base backup taken before the target time, plus every WAL segment from that backup up to and beyond the target (continuous archiving via `archive_command`). Restore the base backup into an empty directory, configure `restore_command` and a `recovery_target_*` setting (time, xid, LSN or named restore point), create `recovery.signal` and start the server. With `recovery_target_action = 'promote'` the server finishes recovery at the target and opens for read-write on a new timeline; `pause` would stop so you can inspect first, and `shutdown` stops the server.
</details>

**5. The primary's disk is filling up with files in `pg_wal`. Name the usual culprits and how to check each.**

<details><summary>Answer</summary>

A failing `archive_command` (check `pg_stat_archiver.failed_count` and the log), an inactive or abandoned replication slot, physical or logical (check `pg_replication_slots` for `active = f` and an old `restart_lsn`), a standby that is far behind with `wal_keep_size` large, or a burst of write activity with a large `max_wal_size`. Fix the root cause: repair archiving, drop abandoned slots (`pg_drop_replication_slot`), and set `max_slot_wal_keep_size` to cap retention.
</details>

**6. Explain the difference between physical streaming replication and logical replication, and give one use case for each.**

<details><summary>Answer</summary>

Streaming (physical) replication ships WAL, producing an identical read-only copy of the whole cluster: used for high availability and read replicas. Logical replication publishes row-level changes of selected tables to a subscriber that is a normal, writable database and may run a different major version: used for selective data feeds, consolidating databases and near-zero-downtime major upgrades. Logical replication does not replicate DDL (we saw the apply worker fail on a missing column), needs primary keys or a replica identity, and does not copy sequence values in the traditional setup.
</details>

**7. A user posts a comment and, after the redirect, the comment is missing. The page reads from a replica. Why, and how can you fix it?**

<details><summary>Answer</summary>

Asynchronous replication lag: the replica had not yet replayed the transaction when the redirected request arrived (read-your-writes violation). Fixes: read from the primary for a short period after a write or for that user's session, route only lag-tolerant reads to replicas, wait until the replica's `pg_last_wal_replay_lsn()` passes the LSN captured after the write, or use synchronous replication with `remote_apply` for the cases that need it.
</details>

**8. What is split brain in a failover, and how do tools like Patroni prevent it?**

<details><summary>Answer</summary>

Split brain means two nodes both act as primary and accept writes, producing divergent histories that cannot be merged without data loss. Patroni prevents it with a leader lock in a consensus store (etcd, Consul, ZooKeeper or Kubernetes): only the lock holder runs as primary, a node that loses or cannot renew the lock demotes itself, and the new leader is elected only when the lock expires. Combined with fencing (stopping or isolating the old primary) and `pg_rewind` to bring it back as a standby, this keeps a single writer.
</details>

**9. Why do two `ALTER TABLE` migrations, one that adds a column with a constant default and another that adds a column with `DEFAULT clock_timestamp()`, behave so differently on a 500 million row table?**

<details><summary>Answer</summary>

Since PostgreSQL 11 a constant (non-volatile) default is recorded in the catalog and applied lazily when rows are read, so `ADD COLUMN ... DEFAULT 'USD'` is a metadata-only change that takes milliseconds (5 ms on a million rows in our test). A volatile default must be evaluated for each row, which forces a full table rewrite under an `ACCESS EXCLUSIVE` lock, blocking all access for a long time. The safe approach is to add the column without a default, backfill in batches, and then set the default for new rows.
</details>

**10. Outline a zero-downtime way to rename the column `orders.status` to `orders.state`.**

<details><summary>Answer</summary>

Use expand and contract. Expand: `ALTER TABLE orders ADD COLUMN state text;` (fast, with a short `lock_timeout`). Deploy application code that writes both columns (or add a trigger keeping them in sync). Backfill existing rows in small batches, each as its own transaction. Switch: deploy code that reads `state`. Contract: deploy code that no longer writes `status`, wait until no old code is running, then `ALTER TABLE orders DROP COLUMN status;`. Add `NOT NULL` safely via a validated `CHECK ... NOT VALID` first. A direct `RENAME COLUMN` is instant, but it breaks every running application instance that still uses the old name.
</details>
