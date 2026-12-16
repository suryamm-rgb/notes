# Transactions, Isolation and Locking in PostgreSQL

### Concepts explained step by step, from the basics to advanced

---

A transaction groups statements so they succeed or fail as one unit, even with many users working at once. This note explains ACID, how PostgreSQL's MVCC works, what each isolation level allows, how row and advisory locks behave, how deadlocks arise, and patterns for real applications: optimistic locking, idempotency keys and job queues.

How the examples were produced: PostgreSQL 18.4 in a scratch database. Two-session demos were run with two `psql` processes started a moment apart, with `pg_sleep` to force the interleaving; the outputs are real, with blank lines trimmed. The `accounts` table used for most demos:

```sql
create table accounts (id int primary key, owner text, balance numeric not null check (balance >= 0));
insert into accounts values (1, 'Asha', 100), (2, 'Ben', 50);
```

Other tables (`oncall`, `docs`, `payments`, `jobs`) are defined where they appear. The shared sample schema (`customers`, `orders`, ...) is used in the application-level examples.

## Table of Contents

1. [Why Transactions: ACID](#1-why-transactions-acid)
2. [BEGIN, COMMIT, ROLLBACK and Autocommit](#2-begin-commit-rollback-and-autocommit)
3. [Savepoints and Error Handling](#3-savepoints-and-error-handling)
4. [MVCC: How PostgreSQL Isolates Without Blocking Readers](#4-mvcc-how-postgresql-isolates-without-blocking-readers)
5. [Isolation Levels and Anomalies](#5-isolation-levels-and-anomalies)
6. [Read Committed in Practice](#6-read-committed-in-practice)
7. [Repeatable Read and Snapshot Isolation](#7-repeatable-read-and-snapshot-isolation)
8. [Serializable and Write Skew](#8-serializable-and-write-skew)
9. [Lost Updates and Row Locks: SELECT FOR UPDATE](#9-lost-updates-and-row-locks-select-for-update)
10. [NOWAIT, SKIP LOCKED and Lock Timeouts](#10-nowait-skip-locked-and-lock-timeouts)
11. [Table-Level Locks and DDL](#11-table-level-locks-and-ddl)
12. [Advisory Locks](#12-advisory-locks)
13. [Deadlocks](#13-deadlocks)
14. [Optimistic vs Pessimistic Locking](#14-optimistic-vs-pessimistic-locking)
15. [Idempotency](#15-idempotency)
16. [Job Queues with SKIP LOCKED](#16-job-queues-with-skip-locked)
17. [Observing Locks and Long Transactions](#17-observing-locks-and-long-transactions)
18. [Transactions in Application Code](#18-transactions-in-application-code)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Why Transactions: ACID

Moving 30 from Asha to Ben is two updates. If the server crashes between them, money disappears. A transaction makes the pair atomic.

| Letter | Property | Meaning | PostgreSQL mechanism |
|--------|----------|---------|----------------------|
| A | Atomicity | all statements take effect, or none | rollback via MVCC (aborted row versions are simply invisible) |
| C | Consistency | constraints always hold after commit | `CHECK`, `FOREIGN KEY`, `UNIQUE`, triggers |
| I | Isolation | concurrent transactions do not see each other's partial work | MVCC snapshots, locks, isolation levels |
| D | Durability | committed data survives a crash | write-ahead log (WAL) flushed at commit (`synchronous_commit`) |

"Consistency" in ACID is mostly your job: the database enforces the rules you declare (note 08). A transaction moves the database from one valid state to another.

## 2. BEGIN, COMMIT, ROLLBACK and Autocommit

Outside a transaction block, every statement is its own transaction (autocommit). `BEGIN` starts an explicit block:

```sql
begin;
update accounts set balance = balance - 30 where id = 1;
select * from accounts order by id;
rollback;                      -- undo
select * from accounts order by id;
```

Inside the transaction, the first `select` showed Asha at 70; after `rollback` it showed 100 again.

| Command | Effect |
|---------|--------|
| `BEGIN` / `START TRANSACTION` | open a block (optionally `isolation level ...`, `read only`, `deferrable`) |
| `COMMIT` / `END` | make changes permanent and visible |
| `ROLLBACK` / `ABORT` | discard changes |
| `SET LOCAL ...` | setting that lasts until the end of this transaction |

Key behaviors:

- **An error aborts the whole transaction.** After any error, later statements fail until you roll back:

```sql
begin;
select 1/0;
-- ERROR:  division by zero
select 1;
-- ERROR:  current transaction is aborted, commands ignored until end of transaction block
rollback;
```

- **DDL is transactional in PostgreSQL**: `create table`, `alter table`, `drop index` can be rolled back (a big advantage for safe migrations: wrap a migration in `begin; ... commit;`). Exceptions: `CREATE INDEX CONCURRENTLY`, `VACUUM`, `CREATE DATABASE`.
- `now()` returns the transaction start time, constant inside the transaction.
- Sequences (`generated ... as identity`) are **not rolled back**; gaps are normal.
- Keep transactions short. A transaction holds locks and prevents vacuum from cleaning old row versions until it ends.

Check the state in `psql` prompts or `select txid_current_if_assigned();`. A connection that is `idle in transaction` is a classic production problem (section 17).

## 3. Savepoints and Error Handling

A savepoint is a marker inside a transaction that you can roll back to without losing earlier work.

```sql
begin;
update accounts set balance = balance - 10 where id = 1;
savepoint s1;
update accounts set balance = balance - 1000 where id = 1;
-- ERROR:  new row for relation "accounts" violates check constraint "accounts_balance_check"
-- DETAIL:  Failing row contains (1, Asha, -910).
rollback to savepoint s1;                  -- discards only the failed step; transaction is usable again
select balance from accounts where id = 1; -- 90
commit;
```

After `commit` the balance was 90: the first `-10` survived, the failing update was undone. Statements: `SAVEPOINT name`, `ROLLBACK TO SAVEPOINT name`, `RELEASE SAVEPOINT name`.

Where savepoints appear implicitly:

- PL/pgSQL `BEGIN ... EXCEPTION ... END` blocks create a subtransaction (note 12).
- ORMs use them for "nested transactions" (Django `atomic()` inside `atomic()`, Prisma interactive transactions do not nest, TypeORM `startTransaction` with nesting config, SQLAlchemy `begin_nested()`).
- A pattern for batch imports: one savepoint per row so one bad row does not abort the batch.

Caveats: many subtransactions in one transaction (over 64 active at once) can overflow a per-backend cache and slow down concurrent readers; do not wrap every tiny statement in a savepoint in hot loops. For a single "insert if not exists" use `INSERT ... ON CONFLICT DO NOTHING` rather than catching the error with a savepoint.

## 4. MVCC: How PostgreSQL Isolates Without Blocking Readers

MVCC (Multi-Version Concurrency Control): an `UPDATE` does not overwrite a row; it creates a **new row version** and marks the old one as expired. Each version records which transaction created it (`xmin`) and which deleted it (`xmax`). A query sees a row version only if its creator committed before the query's **snapshot** and no committed deleter did.

```sql
select xmin, xmax, ctid, * from accounts order by id;
```

| xmin | xmax | ctid  | id | owner | balance |
|------|------|-------|----|-------|---------|
| 1016 | 0    | (0,5) | 1  | Asha  | 90      |
| 1013 | 0    | (0,2) | 2  | Ben   | 50      |

```sql
update accounts set balance = balance where id = 2;   -- no logical change
select xmin, xmax, ctid, id from accounts order by id;
```

| xmin | xmax | ctid  | id |
|------|------|-------|----|
| 1016 | 0    | (0,5) | 1  |
| 1018 | 0    | (0,6) | 2  |

Even a no-op update created a new version for Ben (new `xmin` 1018, new physical position `(0,6)`). (Transaction ids in your database will differ.)

Consequences you should internalize:

1. **Readers never block writers, and writers never block readers.** A `SELECT` reads from its snapshot and takes no row locks.
2. **Writers block writers** only on the same row.
3. **Dead row versions accumulate** and are reclaimed by `VACUUM` (autovacuum). Heavy update workloads cause bloat (note 09), and long transactions hold back cleanup.
4. **`SELECT count(*)` has to check visibility** of rows, so it is a scan, not a stored counter.
5. Rolled-back writes are just versions nobody can see: rollback is instant, no undo log.
6. `UPDATE` on a row writes a whole new row version (and index entries unless it is a HOT update); updating a hot row thousands of times a second is expensive. Counters often deserve their own table or batching.
7. Transaction ids are 32-bit with wraparound handled by vacuum freezing; never disable autovacuum.

## 5. Isolation Levels and Anomalies

Isolation levels define which anomalies concurrent transactions can observe.

| Anomaly | Description |
|---------|-------------|
| Dirty read | reading another transaction's **uncommitted** data |
| Non-repeatable read | re-reading a row in the same transaction gives a different value (someone committed an update) |
| Phantom read | re-running a range query returns different **rows** (someone committed an insert or delete) |
| Lost update | two transactions read the same value, both write; one write overwrites the other |
| Write skew | two transactions read overlapping data, each writes a different row, together violating a rule |
| Serialization anomaly | the outcome is not equal to any serial ordering |

What PostgreSQL allows (this differs from the SQL standard table because of snapshot isolation):

| Level | Dirty read | Non-repeatable read | Phantom | Lost update | Write skew |
|-------|-----------|---------------------|---------|-------------|------------|
| Read Uncommitted | no (treated as Read Committed) | yes | yes | possible | possible |
| **Read Committed** (default) | no | yes | yes | possible with read-modify-write | possible |
| Repeatable Read | no | no | no | **blocked**: error `40001` | possible |
| Serializable | no | no | no | blocked | **blocked**: error `40001` |

Choose per transaction:

```sql
begin isolation level repeatable read;
-- or: begin; set transaction isolation level serializable;
-- default for the session: set default_transaction_isolation = 'repeatable read';
```

Higher levels prevent more anomalies but can **abort** transactions with SQLSTATE `40001` (`serialization_failure`) or `40P01` (`deadlock_detected`). The application must be ready to **retry the entire transaction** (section 18).

## 6. Read Committed in Practice

Each **statement** sees a fresh snapshot of data committed before that statement started. Two-session demo:

Session A (`begin;` default level) reads, waits 2 seconds, reads again. Session B updates the row and commits in between.

```sql
-- A
begin;
select balance from accounts where id = 1;   -- 100
select pg_sleep(2);
select balance from accounts where id = 1;   -- 200  (B committed meanwhile)
commit;
-- B (one second after A started)
update accounts set balance = 200 where id = 1;
```

Real output for A: first read `100`, second read `200`. That is a **non-repeatable read**, allowed in Read Committed. No dirty reads: A never saw B's value before B committed.

The same applies to phantoms. A `count(*)` on a `notes` table returned `0`, then `1` after B inserted and committed.

Why this matters: a report that runs several queries in one transaction at Read Committed can mix data from different moments (totals that do not add up). Use `repeatable read` (ideally `read only`) for multi-query consistent reads.

Read Committed also has a subtle rule for `UPDATE`/`DELETE`/`SELECT FOR UPDATE`: if the target row is changed by another transaction that commits while you wait, PostgreSQL **re-evaluates your `WHERE` clause against the newest version** of that row (EvalPlanQual) and proceeds. That makes `update accounts set balance = balance - 30 where id = 1` safe (section 9).

## 7. Repeatable Read and Snapshot Isolation

At `REPEATABLE READ`, the snapshot is taken at the **first statement** of the transaction and kept until the end. All statements see the same data, so non-repeatable reads **and phantoms** disappear (stronger than the SQL standard requires).

```sql
-- A
begin isolation level repeatable read;
select balance from accounts where id = 1;   -- 100
select pg_sleep(2);                          -- B updates to 200 and commits meanwhile
select balance from accounts where id = 1;   -- still 100
update accounts set balance = balance + 1 where id = 1;
-- ERROR:  could not serialize access due to concurrent update
rollback;
```

Real output: `100`, then `100` again, then the error on the update. The read is repeatable. Trying to modify a row that changed since the snapshot fails with `40001`, which prevents a lost update by forcing a retry.

Phantom check at repeatable read: A's `select count(*) from notes` gave `0` before and `0` after B inserted a row and committed (real output).

Use it for: consistent reports and exports (`begin isolation level repeatable read read only;`), multi-step reads such as "list orders and their items" so items match the orders. It does not prevent write skew (next section).

## 8. Serializable and Write Skew

**Write skew**: a rule spans rows, and two transactions each check the rule on their snapshot, then change *different* rows. Example: at least one doctor must be on call.

```sql
create table oncall (id int primary key, doctor text, on_call bool);
insert into oncall values (1, 'Alice', true), (2, 'Bob', true);
```

Each doctor's session does:

```sql
begin isolation level repeatable read;
select count(*) from oncall where on_call;         -- 2 in both sessions: "safe to leave"
update oncall set on_call = false where doctor = 'Alice';   -- B updates Bob
commit;
```

At `REPEATABLE READ`, both committed (they updated different rows), leaving nobody on call. Final state in my run: `Alice|f`, `Bob|f`. The rule was violated.

At `SERIALIZABLE`, PostgreSQL (using Serializable Snapshot Isolation) tracks read/write dependencies and aborts one transaction:

```
ERROR:  could not serialize access due to read/write dependencies among transactions
DETAIL:  Reason code: Canceled on identification as a pivot, during write.
HINT:  The transaction might succeed if retried.
```

Result: Bob went off call, Alice's transaction failed and the final state was `Alice|t`, `Bob|f`. Retried, Alice's transaction would see only one doctor on call and the application can refuse.

Serializable is the easiest *correct* choice when invariants span several rows, but:

- You **must** retry on `40001` (and `40P01`).
- It tracks predicate locks (`SIReadLock` in `pg_locks`), using memory; long, wide transactions cause more false-positive failures.
- Keep transactions short, read only what you need, and use indexes so predicate locks are fine-grained (a seq scan locks the whole relation).
- Use `begin isolation level serializable read only deferrable;` for long reports that must be consistent without being aborted.

Alternatives to serializable for such rules: lock a parent row (`SELECT ... FOR UPDATE` on the department row), a constraint, or an advisory lock.

## 9. Lost Updates and Row Locks: SELECT FOR UPDATE

### The classic read-modify-write bug

App code: read the balance, compute in the application, write back.

```sql
-- both sessions, at read committed
begin;
select balance from accounts where id = 1;           -- both read 100
-- A computes 100 - 30 and writes 70; B computes 100 - 50 and writes 50
update accounts set balance = :new where id = 1;
commit;
```

In my run, A read 100, B read 100, B committed 50, then A wrote 70. Final balance: **70**. B's withdrawal of 50 was **lost**; the correct result is 20.

### Fix 1: do the arithmetic in SQL

```sql
update accounts set balance = balance - 30 where id = 1;   -- A
update accounts set balance = balance - 50 where id = 1;   -- B
```

The second update waits for the first to commit, re-reads the row and applies `-50` to the new value. Final balance in my run: **20**. Single-statement updates are atomic at every isolation level. Whenever the new value is a function of the old value, compute it in SQL.

### Fix 2: pessimistic lock with SELECT FOR UPDATE

When you must read, decide in application code, then write:

```sql
begin;
select balance from accounts where id = 1 for update;     -- locks the row
-- ... application logic ...
update accounts set balance = :new where id = 1;
commit;
```

Real run: A locked the row and held it for 2 seconds; B's `select ... for update` printed `B waiting for lock`, then `B got lock, balance 70` after A committed (it saw A's committed value, not the stale 100) and final balance was 20.

Lock strengths (row level):

| Clause | Blocks | Typical use |
|--------|--------|-------------|
| `FOR UPDATE` | other `FOR UPDATE`/`NO KEY UPDATE`/`SHARE`/`KEY SHARE` locks, updates, deletes | you will update or delete the row |
| `FOR NO KEY UPDATE` | updates/deletes of the row, but not FK checks | update non-key columns (this is what plain `UPDATE` takes) |
| `FOR SHARE` | updates and deletes | keep the row stable while you read dependent data |
| `FOR KEY SHARE` | deletes and key updates | taken automatically by foreign key checks |

Plain `SELECT` takes no row lock. Row locks are stored in the row's `xmax`, not in a lock table, so locking a million rows is cheap in memory (but writes to disk pages).

Always lock in a **consistent order** (`order by id`) to avoid deadlocks, and keep the locked section short. Typical "transfer" code:

```sql
begin;
select id, balance from accounts where id in (1, 2) order by id for update;
update accounts set balance = balance - 30 where id = 1;
update accounts set balance = balance + 30 where id = 2;
commit;
```

`FOR UPDATE` can be restricted with `OF table` in joins, so you lock only one table's rows: `select ... from orders o join customers c on ... for update of o`.

## 10. NOWAIT, SKIP LOCKED and Lock Timeouts

By default, a locking statement waits indefinitely for the lock. Options:

```sql
-- A: holds the lock on row 1 for 2 seconds
begin; select id from accounts where id = 1 for update; select pg_sleep(2); commit;
```

```sql
-- B, while A holds the lock
begin;
select id from accounts where id = 1 for update nowait;
-- ERROR:  could not obtain lock on row in relation "accounts"
rollback;
begin;
select id from accounts for update skip locked;     -- returns only id 2; skips the locked row
rollback;
set lock_timeout = '500ms';
select id from accounts where id = 1 for update;
-- ERROR:  canceling statement due to lock timeout
-- CONTEXT:  while locking tuple (0,20) in relation "accounts"
```

| Option | Behavior | Use |
|--------|----------|-----|
| `NOWAIT` | error immediately if the row is locked | "someone else is editing this" messages |
| `SKIP LOCKED` | silently ignore locked rows | work queues, pools of workers |
| `lock_timeout` | give up after waiting N ms (applies to any lock, including DDL) | keep web requests responsive |
| `statement_timeout` | cancel after N ms total | guard against runaway queries |
| `idle_in_transaction_session_timeout` | kill sessions idle inside a transaction | stop leaked locks |

Set `lock_timeout` and `statement_timeout` per role or per transaction (`set local`), and handle SQLSTATE `55P03` (`lock_not_available`) and `57014` (`query_canceled`) in the API with a friendly "try again" response.

`SKIP LOCKED` returns an **inconsistent view by design** (rows missing because others hold them); never use it for reports.

## 11. Table-Level Locks and DDL

Every statement takes a table lock, usually a weak one that does not conflict with other DML:

| Statement | Table lock mode |
|-----------|-----------------|
| `SELECT` | `ACCESS SHARE` |
| `INSERT`/`UPDATE`/`DELETE` | `ROW EXCLUSIVE` |
| `CREATE INDEX` (plain) | `SHARE` (blocks writes) |
| `CREATE INDEX CONCURRENTLY`, `VACUUM` | `SHARE UPDATE EXCLUSIVE` |
| most `ALTER TABLE` | `ACCESS EXCLUSIVE` (blocks everything, even reads) |
| `TRUNCATE`, `DROP TABLE`, `VACUUM FULL` | `ACCESS EXCLUSIVE` |

The danger of `ACCESS EXCLUSIVE` is the **lock queue**: if an `ALTER TABLE` waits behind a long-running transaction, every new query queues behind the `ALTER`, even plain `SELECT`s, and the site stalls. Protect migrations:

```sql
set lock_timeout = '3s';          -- fail fast instead of queueing the whole app
alter table orders add column note text;
```

Retry the migration in a loop. Prefer operations that are cheap and take brief locks (adding a nullable column, `NOT VALID` constraints, `CONCURRENTLY` indexes), see notes 08 and 09.

Explicit table locks (`LOCK TABLE accounts IN SHARE ROW EXCLUSIVE MODE`) exist but are rarely needed in applications.

## 12. Advisory Locks

Advisory locks are application-defined locks on arbitrary numbers. The database does not tie them to any row, you decide what the key means. Great for "only one worker may run this job", "one import per customer at a time", or gapless invoice numbering.

```sql
-- session A
select pg_try_advisory_lock(42) as a_got;      -- t
-- session B, while A holds it
select pg_try_advisory_lock(42) as b_got;      -- f (returns immediately, no waiting)
-- session A
select pg_advisory_unlock(42);                 -- t
```

Real output: A got `t`, B got `f`, A's unlock returned `t`.

| Function | Behavior |
|----------|----------|
| `pg_advisory_lock(key)` | blocks until acquired; **session-level**, held until unlocked or disconnect |
| `pg_try_advisory_lock(key)` | non-blocking, returns boolean |
| `pg_advisory_xact_lock(key)` | **transaction-level**, released automatically at commit or rollback (preferred) |
| `pg_advisory_unlock(key)` | release a session lock |
| `..._shared` variants | shared (reader) mode |

Keys are a `bigint` or two `int`s. Derive them from names with `hashtext('invoice-numbers')` (a 32-bit hash; collisions across unrelated uses are possible but harmless: they only cause extra waiting) or from ids: `pg_advisory_xact_lock(customer_id)`.

Practical use:

```sql
begin;
select pg_advisory_xact_lock(hashtext('monthly-billing'));   -- only one billing run at a time
-- ... do the work ...
commit;                                                        -- lock released
```

Pitfalls with connection pools: session-level advisory locks stay with the physical connection. With PgBouncer in transaction pooling mode, the next request may get that connection (lock leaks) or your unlock may run on a different connection. Use the `xact` variants inside transactions.

## 13. Deadlocks

A deadlock is a cycle: A holds lock 1 and waits for lock 2, while B holds lock 2 and waits for lock 1. PostgreSQL detects it after `deadlock_timeout` (1 second by default) and aborts one transaction with SQLSTATE `40P01`.

```sql
-- A                                                 -- B
begin;                                               begin;
update accounts set balance = balance - 1 where id = 1;   update accounts set balance = balance - 1 where id = 2;
-- (sleep 1)                                         -- (sleep 1)
update accounts set balance = balance + 1 where id = 2;   update accounts set balance = balance + 1 where id = 1;
```

Real output (process ids vary):

```
ERROR:  deadlock detected
DETAIL:  Process 36271 waits for ShareLock on transaction 1050; blocked by process 36274.
Process 36274 waits for ShareLock on transaction 1049; blocked by process 36271.
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,22) in relation "accounts"
```

A was chosen as the victim and rolled back; B finished normally.

Prevention:

1. **Acquire locks in a consistent order**, for example always by ascending id. When I made both sessions touch id 1 before id 2, there was no deadlock.
2. Keep transactions short; do not call external APIs (payment gateways, emails) while holding locks.
3. Lock everything you need up front: `select ... where id in (...) order by id for update`.
4. Use `lock_timeout` so waits do not pile up.
5. Index foreign keys; missing indexes make cascades lock more than needed.
6. Be ready to **retry** on `40P01`. Rare deadlocks are normal at high concurrency; frequent ones indicate a design problem.
7. Enable `log_lock_waits = on` so waits longer than `deadlock_timeout` are logged.

Other subtle deadlock sources: batch `update ... where id in (...)` statements from two workers touching the same rows in different physical orders (sort the ids), `INSERT ... ON CONFLICT` upserts in different orders, and foreign key checks (`KEY SHARE` on parents).

## 14. Optimistic vs Pessimistic Locking

| | Pessimistic | Optimistic |
|--|-------------|------------|
| Idea | lock first, then work | work first, detect conflict at write |
| SQL | `SELECT ... FOR UPDATE` | version column or compare-and-set in `WHERE` |
| Holds locks during user think time | yes (bad over HTTP) | no |
| Best when | conflicts are frequent, work is short, e.g. inventory decrement | conflicts are rare, user edits forms, long-running flows |
| Failure mode | waiting, deadlocks, timeouts | conflict error, user must retry or merge |

Optimistic locking with a version column (an HTTP `ETag` or `If-Match` header maps naturally):

```sql
create table docs (id int primary key, body text, version int not null default 1);
insert into docs values (1, 'hello', 1);

-- user A loads version 1, user B loads version 1
update docs set body = 'A edit', version = version + 1 where id = 1 and version = 1;   -- UPDATE 1
update docs set body = 'B edit', version = version + 1 where id = 1 and version = 1;   -- UPDATE 0
```

Real output: `UPDATE 1` then `UPDATE 0`; the row ended as `A edit`, version 2. Application code checks the affected-row count: `0` means someone else changed it, so return HTTP `409 Conflict` (or `412`) and let the user reload or merge. ORMs implement it: Prisma needs an explicit `version` filter, Hibernate `@Version`, Rails `lock_version`, TypeORM `@VersionColumn`, Sequelize `version: true`.

Without a version column you can compare `updated_at` or the old values (`where id = 1 and body = $old`), or use the hidden `xmin` column (`where xmin = $1`) as a free version stamp.

Pessimistic is the right choice for short, high-contention operations:

```sql
-- decrement stock only if available, atomically (no explicit lock needed)
update products set stock = stock - 1 where id = 1 and stock > 0 returning stock;
```

If no row is returned, the item was out of stock. This single-statement compare-and-set is both pessimistic-safe and fast; it is the preferred form for counters and inventory.

## 15. Idempotency

Networks retry. A user double-clicks "Pay", a mobile client resends after a timeout, a webhook is delivered twice. An operation is **idempotent** if running it twice has the same effect as once.

Technique: a client-supplied **idempotency key** with a unique constraint.

```sql
create table payments (
  id        bigint generated always as identity primary key,
  idem_key  text not null unique,
  amount    numeric not null,
  status    text not null default 'done'
);

insert into payments (idem_key, amount) values ('req-abc', 25)
on conflict (idem_key) do nothing returning id;
```

First call returned `id 1` (`INSERT 0 1`); the retry returned no rows (`INSERT 0 0`). The application sees "no row returned", fetches the stored payment by key and returns the **same response** as the first call:

```sql
insert into payments (idem_key, amount) values ('req-abc', 25)
on conflict (idem_key) do update set idem_key = excluded.idem_key     -- no-op update so RETURNING works
returning id, (xmax = 0) as inserted;
```

Real output: `id 1`, `inserted = f` on the retry (the `xmax = 0` trick distinguishes an insert from the conflict path; it relies on an implementation detail, so prefer the two-step approach for important code).

Design notes:

- Scope keys per user or tenant (`unique (user_id, idem_key)`), store the request hash to detect a key reused with a different body (return 422), and expire old keys.
- Do the business change and the key insert in **one transaction**, so a crash cannot record the key without the effect or the reverse.
- Never "check then insert" (`select` then `insert`): two concurrent requests both pass the check. The unique constraint is what makes it race-free.
- Natural idempotency: `PUT` semantics, `INSERT ... ON CONFLICT DO UPDATE`, setting absolute values rather than incrementing, `UPDATE ... WHERE status = 'pending'` state transitions (the second run changes 0 rows).
- Stripe-style: client sends `Idempotency-Key: <uuid>` header; the server stores the response for replay. Client-generated UUIDs (v7 are friendly to indexes, note 08) as primary keys give the same guarantee for creates.
- Exactly-once processing of messages = at-least-once delivery + idempotent consumer (an `inbox` table keyed by message id, inserted in the same transaction as the effect).

## 16. Job Queues with SKIP LOCKED

PostgreSQL makes a good small-to-medium job queue (thousands of jobs per second): transactional with your business data, no extra infrastructure. The key is `FOR UPDATE SKIP LOCKED`, so many workers claim **different** rows without waiting for each other.

```sql
create table jobs (
  id        bigint generated always as identity primary key,
  payload   text,
  state     text not null default 'queued',     -- queued | running | done | failed
  locked_at timestamptz,
  attempts  int not null default 0
);
create index jobs_queued on jobs (id) where state = 'queued';     -- partial index, note 09
insert into jobs (payload) select 'job' || g from generate_series(1, 6) g;
```

Claim and mark running atomically:

```sql
with c as (
  select id from jobs
  where state = 'queued'
  order by id
  limit 2
  for update skip locked
)
update jobs j set state = 'running', locked_at = now(), attempts = attempts + 1
from c where j.id = c.id
returning j.id, j.payload;
```

Two workers ran at the same time (worker 1 held its transaction open for 2 seconds). Real output:

| worker | claimed |
|--------|---------|
| 1 | job 1, job 2 |
| 2 | job 3, job 4 |

Without `SKIP LOCKED` the same two statements used `FOR UPDATE`: worker 2 **waited about 1.5 seconds** for worker 1's transaction to finish and then returned the *same* ids 1 and 2 (real timing from `\timing`; will vary).

Worker loop design:

1. Claim jobs in one short transaction (above) and **commit immediately**; the `state = 'running'` update is the claim. Do the slow work outside the transaction.
2. On success: `update jobs set state = 'done' where id = $1`. On failure: set `state = 'queued'` with a delayed `run_at` and incremented `attempts`, or `'failed'` after N attempts (a dead-letter state).
3. **Recover crashed workers**: a reaper job resets `running` jobs with `locked_at < now() - interval '10 minutes'` back to `queued`.
4. If you keep the job locked for the duration of the work instead (claim, process, commit in one transaction), a crash automatically releases the lock, so no reaper is needed, but you hold a long transaction (vacuum impact, one connection per active job). Both patterns are used.
5. Add `run_at timestamptz` and `order by priority desc, run_at, id`; index it accordingly (partial index on `state = 'queued'`).
6. Delete or partition completed jobs regularly; a hot queue table needs aggressive autovacuum (`autovacuum_vacuum_scale_factor = 0.01`).
7. Wake workers with `LISTEN`/`NOTIFY` (note 12) instead of tight polling.

Libraries built on this: Graphile Worker and pg-boss (Node), Oban (Elixir), Procrastinate (Python), River (Go), Que and GoodJob (Ruby), `pgmq` (extension). For very high throughput or complex routing, a dedicated broker (RabbitMQ, Kafka, SQS) may fit better.

## 17. Observing Locks and Long Transactions

Who is blocked and by whom:

```sql
select pid, pg_blocking_pids(pid) as blocked_by, wait_event_type, wait_event, state, left(query, 40) as q
from pg_stat_activity
where datname = 'txdb' and cardinality(pg_blocking_pids(pid)) > 0;
```

Real output while one session slept inside an open transaction that had updated a row:

| pid   | blocked_by | wait_event_type | wait_event    | state  | q                                       |
|-------|------------|-----------------|---------------|--------|-----------------------------------------|
| 36375 | {36369}    | Lock            | transactionid | active | update accounts set balance=balance+0 wh |

(`wait_event = transactionid` means "waiting for another transaction to finish", the usual row-level wait.)

Useful queries:

```sql
-- long-running or idle-in-transaction sessions
select pid, usename, state, now() - xact_start as xact_age, now() - state_change as idle_for, left(query, 60) as last_query
from pg_stat_activity
where state <> 'idle' and xact_start is not null
order by xact_start;

-- cancel the query (polite) or terminate the connection (rollback of its transaction)
select pg_cancel_backend(12345);
select pg_terminate_backend(12345);

-- lock table
select locktype, mode, granted, pid, relation::regclass from pg_locks where not granted;
```

Guardrails (set per role or database):

```sql
alter role app_user set statement_timeout = '15s';
alter role app_user set lock_timeout = '5s';
alter role app_user set idle_in_transaction_session_timeout = '30s';
```

An `idle in transaction` session (an app that opened `BEGIN` and then awaits an HTTP call or crashed) holds row locks and blocks vacuum for everyone. It is the number one cause of "the database got slow" incidents.

## 18. Transactions in Application Code

Principles for full-stack developers:

1. **One request, one short transaction.** Open it late, commit early. Never wait for user input or call external services inside it.
2. **Use a client from the pool for the whole transaction.** With node-postgres:

```js
const client = await pool.connect();
try {
  await client.query('BEGIN');
  await client.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [30, 1]);
  await client.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [30, 2]);
  await client.query('COMMIT');
} catch (e) {
  await client.query('ROLLBACK');
  throw e;
} finally {
  client.release();
}
```

Running `pool.query('BEGIN')` and later `pool.query(...)` can hit **different connections**, so the transaction does not span them. ORMs offer `prisma.$transaction`, `sequelize.transaction`, `dataSource.transaction`, Django `transaction.atomic()`.

3. **Retry transient errors** (`40001` serialization failure, `40P01` deadlock) by re-running the **whole** transaction function, with jitter and a small attempt limit:

```js
async function withRetry(fn, attempts = 5) {
  for (let i = 0; i < attempts; i++) {
    try { return await fn(); }
    catch (e) {
      if (!['40001', '40P01'].includes(e.code) || i === attempts - 1) throw e;
      await new Promise(r => setTimeout(r, 20 * 2 ** i + Math.random() * 20));
    }
  }
}
```

4. Make transactions **idempotent** so retries are safe (section 15). Side effects (emails, payments, webhooks) must happen **after** commit, or via an **outbox table** inserted in the same transaction and processed by a worker (so you never send an email for a transaction that rolled back).
5. Choose the lowest level that is correct: Read Committed plus atomic SQL, `FOR UPDATE`, or unique constraints covers most cases; use Repeatable Read for consistent multi-query reads; Serializable for cross-row invariants you cannot express with constraints.
6. Prefer **constraints** as the last line of defense: `CHECK (balance >= 0)` stopped the `-910` update; exclusion constraints stop double bookings (note 09); unique indexes stop duplicates.
7. PgBouncer in transaction pooling mode: do not use session-level features (session advisory locks, `SET` without `LOCAL`, `LISTEN`, unnamed prepared statements issues) across transactions.
8. Test concurrency: write a test that fires parallel requests (`Promise.all` of 20 withdrawals) and asserts the final balance.

## Quick Cheat Sheet

| Task | Do this |
|------|---------|
| Group statements atomically | `BEGIN; ... COMMIT;` |
| Undo part of a transaction | `SAVEPOINT s; ... ROLLBACK TO s;` |
| Default isolation | Read Committed: each statement sees latest committed data |
| Consistent multi-query read | `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY` |
| Cross-row invariants | `SERIALIZABLE` and retry on `40001`, or lock a parent row |
| Avoid lost update | do arithmetic in SQL, or `SELECT ... FOR UPDATE`, or version column |
| Don't wait for locks | `NOWAIT`, `lock_timeout` |
| Work queue | `FOR UPDATE SKIP LOCKED` in a CTE + `UPDATE` |
| Mutual exclusion by key | `pg_advisory_xact_lock(key)` / `pg_try_advisory_xact_lock` |
| Prevent deadlocks | lock rows in a consistent order, short transactions, retry on `40P01` |
| Optimistic concurrency | `UPDATE ... WHERE id = $1 AND version = $2`, check affected rows |
| Idempotent create | unique key + `ON CONFLICT DO NOTHING` |
| Inventory decrement | `UPDATE ... SET stock = stock - 1 WHERE id = $1 AND stock > 0 RETURNING stock` |
| Who is blocking? | `pg_blocking_pids(pid)` in `pg_stat_activity` |
| Kill idle transactions | `idle_in_transaction_session_timeout` |
| Safe DDL | `SET lock_timeout = '3s'`, retry |

| SQLSTATE | Meaning | Action |
|----------|---------|--------|
| `40001` | serialization failure | retry the whole transaction |
| `40P01` | deadlock detected | retry |
| `55P03` | lock not available (NOWAIT / lock_timeout) | back off or report |
| `23505` | unique violation | treat as "already exists" or conflict |
| `23503` | FK violation | report invalid reference |
| `23514` | check violation | report validation error |
| `57014` | query canceled (statement timeout) | report timeout |

## Practice Questions

**Question 1.** Two requests withdraw 30 and 50 from an account of 100, with code that reads the balance, subtracts in the application and writes back. The result is 70. Explain and give two fixes.

<details>
<summary>Answer</summary>

This is a lost update under Read Committed: both read 100; one writes 50 and commits, the other overwrites with 70 and the 50 withdrawal is lost (correct result 20). Fixes: (1) compute in SQL, `update accounts set balance = balance - $1 where id = $2` (the second statement waits for the first, then re-evaluates against the new value; my run ended at 20), possibly with `and balance >= $1` plus checking the affected-row count; (2) lock the row first with `select ... for update`; (3) optimistic version column; (4) run at Repeatable Read/Serializable and retry on `40001`.

</details>

**Question 2.** What do `xmin` and `xmax` represent, and why does PostgreSQL not need an undo log for `ROLLBACK`?

<details>
<summary>Answer</summary>

`xmin` is the id of the transaction that created the row version, `xmax` the id of the transaction that deleted or locked it (0 if none). Updates create new versions; visibility rules decide who sees which. A rolled-back transaction's versions are simply never visible and get reclaimed by vacuum, so rollback is instant. The price is bloat from dead versions and the need for autovacuum.

</details>

**Question 3.** Session A runs two identical `SELECT`s at Read Committed with a committed update from session B in between. What does A see at Read Committed vs Repeatable Read?

<details>
<summary>Answer</summary>

At Read Committed each statement gets a new snapshot, so A sees the old value (100) first and the new value (200) second: a non-repeatable read. At Repeatable Read the snapshot is fixed at A's first statement, so both reads return 100. If A then tries to update that row, it fails with `could not serialize access due to concurrent update` (`40001`), which the application must retry.

</details>

**Question 4.** Define write skew and show why Repeatable Read does not prevent it while Serializable does.

<details>
<summary>Answer</summary>

Write skew: two transactions read overlapping data, make decisions on it and update *different* rows so no row-level conflict occurs, yet together they violate a rule (for example both on-call doctors go off call). Snapshot isolation (Repeatable Read) only detects write-write conflicts on the same row, so both commit (final `Alice|f`, `Bob|f` in my run). Serializable Snapshot Isolation tracks read/write dependencies and aborts one transaction with `could not serialize access due to read/write dependencies` (`40001`); after a retry the rule check sees the updated data. The application must retry.

</details>

**Question 5.** What is `SELECT ... FOR UPDATE SKIP LOCKED` for, and why is it unsafe for reports?

<details>
<summary>Answer</summary>

It selects rows and locks them, silently skipping rows already locked by others, so multiple workers can claim disjoint sets of rows (job queues, task pools) without waiting. Because locked rows are omitted, results are intentionally incomplete and non-deterministic, which is wrong for reports or any logic requiring all rows. In my test, worker 1 claimed jobs 1 and 2 and concurrent worker 2 claimed jobs 3 and 4; without `SKIP LOCKED` worker 2 waited 1.5 seconds and returned the same rows 1 and 2.

</details>

**Question 6.** How does PostgreSQL resolve a deadlock, and how do you design code to avoid and survive it?

<details>
<summary>Answer</summary>

After `deadlock_timeout` (1 s default) the deadlock detector finds the cycle in the wait-for graph and aborts one transaction with `40P01 deadlock detected`; the other continues. To avoid: access rows in a consistent order (sort ids, `order by id for update`), keep transactions short, lock everything up front, avoid calling external services inside transactions. To survive: catch `40P01` and retry the whole transaction with backoff; log lock waits with `log_lock_waits`.

</details>

**Question 7.** Compare optimistic and pessimistic locking for an admin form where two people may edit the same product, and for decrementing stock at checkout.

<details>
<summary>Answer</summary>

Admin form: optimistic. Users hold the form open for minutes, conflicts are rare; do not hold database locks across HTTP requests. Store a `version` (or use `ETag`/`If-Match`) and `update ... where id = $1 and version = $2`; `0 rows affected` means a conflict (HTTP 409) and the user reloads or merges. Checkout stock: pessimistic or atomic SQL, because conflicts are frequent and the critical section is tiny: `update products set stock = stock - $1 where id = $2 and stock >= $1 returning stock` (no row returned means insufficient stock), or `select ... for update` then update inside one short transaction.

</details>

**Question 8.** How do you make a "create payment" API endpoint safe against client retries and double clicks?

<details>
<summary>Answer</summary>

Require an idempotency key from the client, store it in a column with a unique constraint (scoped to the user), and insert it in the same transaction as the payment effect using `INSERT ... ON CONFLICT (idem_key) DO NOTHING RETURNING id`. If no row is returned, load the existing record and return the original response. The unique constraint makes it race-free (unlike `select` then `insert`). Also store a hash of the request to reject a reused key with a different body, and perform external side effects only after commit or through an outbox table.

</details>

**Question 9.** Why is `SET statement_timeout`/`lock_timeout` important for migrations that run `ALTER TABLE`, and what is the failure scenario without it?

<details>
<summary>Answer</summary>

Most `ALTER TABLE` forms need an `ACCESS EXCLUSIVE` lock. If a long transaction currently touches the table, the `ALTER` waits, and every new query on that table (even `SELECT`) queues behind the waiting `ALTER`, so the whole application stalls although the migration itself is trivial. Setting `lock_timeout = '3s'` makes the `ALTER` fail fast and release the queue; the deploy tooling retries later. Also prefer cheap forms: nullable columns, `NOT VALID` constraints, `CONCURRENTLY` indexes.

</details>

**Question 10.** What can go wrong with session-level advisory locks behind a transaction-pooling PgBouncer, and what do you use instead?

<details>
<summary>Answer</summary>

In transaction pooling mode, consecutive transactions from one client may run on different server connections. A session-level lock (`pg_advisory_lock`) remains held by the physical connection after your transaction ends, so the lock leaks to another client and your later `pg_advisory_unlock` may run on a different connection and fail. Use transaction-level locks (`pg_advisory_xact_lock` / `pg_try_advisory_xact_lock`), which are released automatically at commit or rollback, inside the same transaction that does the protected work.

</details>
