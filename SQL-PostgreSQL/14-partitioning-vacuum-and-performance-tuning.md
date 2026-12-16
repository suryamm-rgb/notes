# PostgreSQL Partitioning, Vacuum and Performance Tuning

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why these topics belong together](#1-why-these-topics-belong-together)
2. [Declarative partitioning: range](#2-declarative-partitioning-range)
3. [List, hash, default and multi-level partitions](#3-list-hash-default-and-multi-level-partitions)
4. [Partition pruning and reading the plan](#4-partition-pruning-and-reading-the-plan)
5. [Managing partitions over time](#5-managing-partitions-over-time)
6. [MVCC and table bloat](#6-mvcc-and-table-bloat)
7. [VACUUM, VACUUM FULL and ANALYZE](#7-vacuum-vacuum-full-and-analyze)
8. [Autovacuum and how to tune it](#8-autovacuum-and-how-to-tune-it)
9. [HOT updates and fillfactor](#9-hot-updates-and-fillfactor)
10. [Memory settings in postgresql.conf](#10-memory-settings-in-postgresqlconf)
11. [WAL and checkpoint settings](#11-wal-and-checkpoint-settings)
12. [Connection limits](#12-connection-limits)
13. [The pg_stat views and pg_stat_statements](#13-the-pg_stat-views-and-pg_stat_statements)
14. [The slow query log and auto_explain](#14-the-slow-query-log-and-auto_explain)
15. [A tuning workflow you can repeat](#15-a-tuning-workflow-you-can-repeat)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. Why these topics belong together

Once a table grows past a few tens of millions of rows, and once many users write to it at the same time, three things start to matter that did not matter on a laptop:

1. **How the data is physically laid out.** One huge table is hard to maintain; many smaller tables that look like one (partitioning) are easier to scan, index, back up and expire.
2. **How PostgreSQL cleans up after itself.** PostgreSQL never overwrites a row in place. An `UPDATE` writes a new version and leaves the old one behind. Something has to reclaim the old versions: that is `VACUUM`, usually run for you by autovacuum.
3. **How the server is configured.** The defaults in `postgresql.conf` are deliberately tiny so PostgreSQL starts on any machine. A production server needs memory, WAL and connection settings that match the hardware and the workload.

All examples in this note use the shared e-commerce schema (`customers`, `products`, `orders`, `order_items`). They were run on PostgreSQL 18.4 in a scratch cluster. The session time zone of that cluster was `Asia/Kolkata`, which is why some timestamps in the outputs end in `+05:30`. Where something could not be run locally (extensions that are not installed, cloud features), it is marked "unverified locally".

---

## 2. Declarative partitioning: range

A **partitioned table** is a table with no storage of its own. It is a logical parent; the rows live in child tables called **partitions**. Queries and inserts go to the parent, and PostgreSQL routes each row to the correct partition.

Why partition?

- **Maintenance**: dropping a month of old data is `DROP TABLE orders_2024_01` (instant) instead of `DELETE ... WHERE` (slow, creates bloat, heavy WAL).
- **Query speed**: a query that filters on the partition key reads only the matching partitions (pruning, section 4).
- **Vacuum and index size**: each partition is vacuumed and indexed on its own, so they stay small.

Why not partition? A table of a few million rows rarely benefits; partitioning adds planning overhead and rules (primary keys must include the partition key). A common rule of thumb is to consider it when a table is larger than the server's RAM, or when you routinely delete old data by date.

The most common method is **range partitioning**, usually on a timestamp. We create a partitioned copy of `orders`:

```sql
CREATE TABLE orders_p (
  id          bigint GENERATED ALWAYS AS IDENTITY,
  customer_id bigint        NOT NULL,
  status      text          NOT NULL DEFAULT 'pending',
  total       numeric(12,2) NOT NULL DEFAULT 0,
  created_at  timestamptz   NOT NULL,
  PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

CREATE TABLE orders_p_2025 PARTITION OF orders_p
  FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
CREATE TABLE orders_p_2026 PARTITION OF orders_p
  FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');
CREATE TABLE orders_p_default PARTITION OF orders_p DEFAULT;
```

Key rules visible in this example:

- The range is **inclusive at the start and exclusive at the end** (`FROM ... TO` means `>= from AND < to`). Adjacent partitions therefore share a boundary value with no overlap and no gap.
- The **primary key must include the partition key** (`created_at`). A unique index is enforced per partition, so PostgreSQL can only guarantee global uniqueness if the partition key is part of it. Without it you get an error:

```sql
CREATE TABLE bad (id int PRIMARY KEY, at date) PARTITION BY RANGE (at);
```

```text
ERROR:  unique constraint on partitioned table must include all partitioning columns
DETAIL:  PRIMARY KEY constraint on table "bad" lacks column "at" which is part of the partition key.
```

Load the existing orders and see where each row went:

```sql
INSERT INTO orders_p (customer_id, status, total, created_at)
SELECT customer_id, status, total, created_at FROM orders;

SELECT tableoid::regclass AS partition, count(*) FROM orders_p GROUP BY 1 ORDER BY 1;
```

```text
    partition     | count 
------------------+-------
 orders_p_2025    |   765
 orders_p_2026    |   797
 orders_p_default |   438
(3 rows)
```

`tableoid::regclass` is a handy trick: every row knows which physical table it is in.

Notice the 438 rows in `orders_p_default`. Our sample data runs into 2027, and we created no 2027 partition, so those rows went to the default partition. Without a default partition the insert would have failed:

```sql
CREATE TABLE ev (id int, at date) PARTITION BY RANGE (at);
CREATE TABLE ev_2025 PARTITION OF ev FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
INSERT INTO ev VALUES (1, '2027-01-01');
```

```text
ERROR:  no partition of relation "ev" found for row
DETAIL:  Partition key of the failing row contains (at) = (2027-01-01).
```

That error is the number one production incident with time partitioning: at midnight on the first day of a new period nobody had created the partition and inserts start failing. Two defenses: create partitions well ahead of time (section 5), and monitor.

Look at the structure with `\d`:

```text
                             Partitioned table "public.orders_p"
   Column    |           Type           | Collation | Nullable |           Default            
-------------+--------------------------+-----------+----------+------------------------------
 id          | bigint                   |           | not null | generated always as identity
 customer_id | bigint                   |           | not null | 
 status      | text                     |           | not null | 'pending'::text
 total       | numeric(12,2)            |           | not null | 0
 created_at  | timestamp with time zone |           | not null | 
Partition key: RANGE (created_at)
Indexes:
    "orders_p_pkey" PRIMARY KEY, btree (id, created_at)
    "orders_p_created_at_idx" btree (created_at)
Number of partitions: 3 (Use \d+ to list them.)
```

An index created on the parent (`CREATE INDEX ON orders_p (created_at)`) is automatically created on every existing partition and on every future one. The parent's index has size zero; the real indexes live on the partitions.

Common mistakes:

- Partitioning on a column you do not filter by. If queries never mention `created_at`, every query scans every partition and gets slower, not faster.
- Too many partitions. Thousands of partitions make planning slow and use memory. Monthly partitions for a few years, or daily for high volume with a retention policy, are typical.
- Forgetting the default partition (or a process that creates the next partition) and hitting the "no partition found" error.

---

## 3. List, hash, default and multi-level partitions

Range is not the only strategy.

### List partitioning

Each partition holds an explicit set of values. It suits low-cardinality categories such as country, region or tenant tier.

```sql
CREATE TABLE customers_l (id bigint, name text, country text NOT NULL)
  PARTITION BY LIST (country);
CREATE TABLE customers_l_eu    PARTITION OF customers_l FOR VALUES IN ('DE', 'GB');
CREATE TABLE customers_l_other PARTITION OF customers_l DEFAULT;

INSERT INTO customers_l SELECT id, name, country FROM customers;
SELECT tableoid::regclass, count(*) FROM customers_l GROUP BY 1 ORDER BY 1;
```

```text
     tableoid      | count 
-------------------+-------
 customers_l_eu    |    40
 customers_l_other |    60
(2 rows)
```

### Hash partitioning

When there is no natural range or list (for example you just want to spread a huge table evenly), hash the key into N buckets. `MODULUS` is the number of partitions and `REMAINDER` identifies which bucket this partition holds.

```sql
CREATE TABLE order_items_h (id bigint, order_id bigint, qty int)
  PARTITION BY HASH (order_id);
CREATE TABLE order_items_h_0 PARTITION OF order_items_h FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE order_items_h_1 PARTITION OF order_items_h FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE order_items_h_2 PARTITION OF order_items_h FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE order_items_h_3 PARTITION OF order_items_h FOR VALUES WITH (MODULUS 4, REMAINDER 3);

INSERT INTO order_items_h SELECT id, order_id, quantity FROM order_items;
SELECT tableoid::regclass, count(*) FROM order_items_h GROUP BY 1 ORDER BY 1;
```

```text
    tableoid     | count 
-----------------+-------
 order_items_h_0 |   994
 order_items_h_1 |  1002
 order_items_h_2 |  1064
 order_items_h_3 |   940
(4 rows)
```

The distribution is roughly even but not perfect. Hash partitioning gives even sizes and parallel maintenance, but you cannot drop "old" data by partition and range queries touch all partitions. Pick it only when you filter by equality on the key (for example always `WHERE order_id = ?`).

Choosing a strategy:

| Method | Good for | Weakness |
|---|---|---|
| RANGE | time series, expiring old data, archiving | need to create new partitions over time |
| LIST | tenants, regions, categories | skew if one value is huge |
| HASH | even spread, equality lookups | no data lifecycle benefits, range queries hit all |

### Multi-level (sub-)partitioning

A partition can itself be partitioned. Example: range by year, then list by country inside each year. Use it sparingly; most workloads do not need it.

```sql
CREATE TABLE events (id bigint, at date NOT NULL, country text NOT NULL)
  PARTITION BY RANGE (at);
CREATE TABLE events_2025 PARTITION OF events
  FOR VALUES FROM ('2025-01-01') TO ('2026-01-01')
  PARTITION BY LIST (country);
CREATE TABLE events_2025_us PARTITION OF events_2025 FOR VALUES IN ('US');
```

(Multi-level syntax shown from the documentation; not run in the scratch cluster.)

### The default partition trap

The default partition catches rows that fit nowhere else. It is useful as a safety net, but it has a cost: creating a new partition whose range could contain rows already sitting in the default partition requires PostgreSQL to scan the default partition to prove it holds no conflicting rows, and it fails if it does. We ran into this:

```sql
CREATE TABLE orders_p_2027_01 PARTITION OF orders_p
  FOR VALUES FROM ('2027-01-01') TO ('2027-02-01');
```

```text
ERROR:  updated partition constraint for default partition "orders_p_default" would be violated by some row
```

The fix is to move the stray rows out first (create a standalone table, move the rows, then `ATTACH` it), or to never let rows accumulate in the default partition (alert when it is non-empty).

---

## 4. Partition pruning and reading the plan

**Partition pruning** means the planner (and sometimes the executor) skips partitions that cannot contain matching rows. It is the main performance benefit of partitioning, and you must check that it is happening.

```sql
EXPLAIN (COSTS OFF)
SELECT * FROM orders_p
WHERE created_at >= '2026-02-01' AND created_at < '2026-03-01';
```

```text
                                       QUERY PLAN
--------------------------------------------------------------------------------------------------
 Index Scan using orders_p_2026_created_at_idx on orders_p_2026 orders_p
   Index Cond: ((created_at >= '2026-02-01 00:00:00+05:30'::timestamp with time zone) AND (created_at < '2026-03-01 00:00:00+05:30'::timestamp with time zone))
```

Only `orders_p_2026` appears: the 2025 partition and the default partition were pruned away. Compare a query that does not filter on the partition key:

```sql
EXPLAIN (COSTS OFF) SELECT * FROM orders_p WHERE status = 'paid';
```

```text
                  QUERY PLAN                   
-----------------------------------------------
 Append
   ->  Seq Scan on orders_p_2025 orders_p_1
         Filter: (status = 'paid'::text)
   ->  Seq Scan on orders_p_2026 orders_p_2
         Filter: (status = 'paid'::text)
   ->  Seq Scan on orders_p_default orders_p_3
         Filter: (status = 'paid'::text)
```

Every partition is scanned (`Append` over all of them). The same happens with hash partitions when you filter on the key:

```sql
EXPLAIN (COSTS OFF) SELECT * FROM order_items_h WHERE order_id = 42;
```

```text
                QUERY PLAN                 
-------------------------------------------
 Seq Scan on order_items_h_2 order_items_h
   Filter: (order_id = 42)
```

Pruning happens at different times:

| When | Example | How to see it |
|---|---|---|
| Plan time | literal values in the query | the pruned partitions are absent from the plan |
| Executor start | stable expressions and bind parameters, such as `WHERE created_at >= $1` in a prepared statement, or `now()` | `EXPLAIN ANALYZE` shows `Subplans Removed: N` |
| Execution time | values from a join, such as a nested loop with the partitioned table on the inner side | `(never executed)` on skipped partitions |

Things that **defeat pruning**:

- Wrapping the key in a function: `WHERE date_trunc('month', created_at) = '2026-02-01'` cannot be matched against partition bounds. Rewrite as a range: `created_at >= '2026-02-01' AND created_at < '2026-03-01'`.
- Type mismatches that add casts to the column side.
- Setting `enable_partition_pruning = off` (it is `on` by default; only turn it off to test).
- Filtering on a column that is not the partition key.

Tip: always test with `EXPLAIN` after partitioning. If every partition shows up, your queries and your partition key do not agree.

Also remember the benefit of partition-wise operations: `enable_partitionwise_join` and `enable_partitionwise_aggregate` (both off by default) let PostgreSQL join or aggregate partition by partition, which helps when two large tables are partitioned the same way. They increase planning cost, so test before enabling.

---

## 5. Managing partitions over time

### Detach and attach

Detaching turns a partition back into an ordinary table without copying data; attaching does the reverse. This is how you archive or bulk load.

```sql
ALTER TABLE orders_p DETACH PARTITION orders_p_2025;
SELECT count(*) FROM orders_p;   -- now only 1235 rows visible

ALTER TABLE orders_p ATTACH PARTITION orders_p_2025
  FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
SELECT count(*) FROM orders_p;   -- 2000 again
```

```text
 count 
-------
  1235
(1 row)

 count 
-------
  2000
(1 row)
```

Bulk loading pattern: create a standalone table with the same columns, load it with `COPY`, add a `CHECK` constraint that matches the partition bounds (so PostgreSQL can skip the validation scan on attach), build indexes, then `ATTACH PARTITION`. Readers never see half-loaded data.

`DETACH PARTITION ... CONCURRENTLY` detaches without a long exclusive lock. It has a restriction we hit when we tried it:

```text
ERROR:  cannot detach partitions concurrently when a default partition exists
```

So with a default partition you must use the plain `DETACH` (it takes an `ACCESS EXCLUSIVE` lock on the parent, so run it with a short `lock_timeout`), or design the table without a default partition and rely on pre-created partitions.

### Expiring old data

```sql
-- instant and with no bloat, compared to DELETE ... WHERE created_at < ...
ALTER TABLE orders_p DETACH PARTITION orders_p_2025;
DROP TABLE orders_p_2025;
```

Archive first if you need the data: `pg_dump -t orders_p_2025 ...` or move it to cheap storage.

### Creating future partitions

Create partitions ahead of time. A small `DO` block does it:

```sql
DO $$
DECLARE m date;
BEGIN
  FOR m IN SELECT generate_series(date '2027-01-01', date '2027-03-01', interval '1 month')::date LOOP
    EXECUTE format(
      'CREATE TABLE IF NOT EXISTS %I PARTITION OF orders_p FOR VALUES FROM (%L) TO (%L)',
      'orders_p_' || to_char(m, 'YYYY_MM'), m, (m + interval '1 month')::date);
  END LOOP;
END $$;
```

`format` with `%I` (identifier) and `%L` (literal) quotes safely. In our sandbox this block failed with the default-partition error shown earlier, because 2027 rows were already in the default partition. In a clean setup it creates the three monthly partitions.

For production use an established tool rather than hand-rolled scripts:

- **pg_partman** (extension): creates and retires partitions on a schedule. Unverified locally (not installed).
- **pg_cron** (extension) or an external scheduler calling a SQL function nightly. Unverified locally.

### Limitations to remember

- Primary keys and unique constraints must include the partition key.
- A foreign key *from* a partitioned table to a normal table works. A foreign key *to* a partitioned table is supported, but it must reference the unique key, which includes the partition key (so `order_items.order_id` referencing `orders_p(id)` alone is not possible if `orders_p`'s key is `(id, created_at)`). This is a real design cost: you often keep a plain `orders` table and partition only the very large, append-only child tables (events, logs, audit rows).
- `UPDATE` that changes the partition key moves the row to another partition (allowed, but it is a delete plus insert).
- Each partition can be set to different storage parameters, tablespaces, or autovacuum settings.

---

## 6. MVCC and table bloat

PostgreSQL uses **multiversion concurrency control (MVCC)**: readers never block writers and writers never block readers, because every change creates a new **tuple version** (row version) instead of editing in place. Each version carries two transaction ids:

- `xmin`: the transaction that created this version
- `xmax`: the transaction that deleted or replaced it (0 while it is live)

and a physical location `ctid` (page number, item number). You can see these hidden columns:

```sql
CREATE TABLE bloat_demo (id int PRIMARY KEY, payload text, n int)
  WITH (autovacuum_enabled = off);
INSERT INTO bloat_demo SELECT g, repeat('x', 100), 0 FROM generate_series(1, 100000) g;

SELECT ctid, xmin, xmax, id FROM bloat_demo WHERE id = 1;
```

```text
 ctid  | xmin | xmax | id 
-------+------+------+----
 (0,1) |  837 |    0 |  1
(1 row)
```

(We disabled autovacuum on this one table only so that the experiment is not changed by a background worker. Never do this in production.)

Now update every row once and look again:

```sql
UPDATE bloat_demo SET n = n + 1;
SELECT ctid, xmin, xmax, id FROM bloat_demo WHERE id = 1;
SELECT pg_size_pretty(pg_table_size('bloat_demo')) AS size_after_update;
```

```text
   ctid   | xmin | xmax | id 
----------+------+------+----
 (1724,9) |  838 |    0 | 1
(1 row)

 size_after_update 
-------------------
 27 MB
(1 row)
```

The row moved from page 0 to page 1724 with a new `xmin`. The table was 14 MB before the update and is now 27 MB: the old versions are still on disk. They are invisible to new queries but cannot be removed yet because an older snapshot might still need them. The statistics agree:

```sql
SELECT n_live_tup, n_dead_tup, n_tup_upd, n_tup_hot_upd
FROM pg_stat_user_tables WHERE relname = 'bloat_demo';
```

```text
 n_live_tup | n_dead_tup | n_tup_upd | n_tup_hot_upd 
------------+------------+-----------+---------------
     100000 |     100000 |    100000 |             0
(1 row)
```

100,000 dead tuples. **Bloat** is the space occupied by dead tuples (in tables) and by dead index entries (in indexes). It wastes disk, memory (cached pages full of garbage) and I/O (scans read dead pages).

What causes serious bloat in practice:

- **High-churn tables** (queues, session tables, counters updated constantly) with autovacuum that cannot keep up.
- **Long-running transactions**, including idle ones (`idle in transaction`). Vacuum cannot remove any version that a still-open snapshot might need. One forgotten transaction can block cleanup for the whole database.
- **Abandoned replication slots** and long-running replicas with `hot_standby_feedback = on`, which hold the same horizon back.
- **Mass updates/deletes** in one statement.

To spot trouble, look for old transactions:

```sql
SELECT pid, state, now() - xact_start AS xact_age, left(query, 40) AS query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start
LIMIT 5;
```

Set `idle_in_transaction_session_timeout` (for example `'60s'`) so that clients that forget to commit are disconnected.

---

## 7. VACUUM, VACUUM FULL and ANALYZE

### VACUUM

`VACUUM` scans a table, finds dead tuples that no snapshot can still see, and marks their space reusable. It also updates the visibility map (which makes index-only scans possible) and freezes old rows (section 8).

```sql
VACUUM (VERBOSE) bloat_demo;
```

Trimmed output:

```text
INFO:  vacuuming "shop.public.bloat_demo"
INFO:  finished vacuuming "shop.public.bloat_demo": index scans: 1
pages: 0 removed, 3449 remain, 3449 scanned (100.00% of total), 0 eagerly scanned
tuples: 99934 removed, 100000 remain, 0 are dead but not yet removable
removable cutoff: 839, which was 0 XIDs old when operation ended
visibility map: 3449 pages set all-visible, 1724 pages set all-frozen (0 were all-visible)
index scan needed: 1725 pages from table (50.01% of total) had 100000 dead item identifiers removed
index "bloat_demo_pkey": pages: 551 in total, 0 newly deleted, 0 currently deleted, 0 reusable
WAL usage: 7448 records, 3 full page images, 1310429 bytes, 0 buffers full
```

"99934 removed" is the cleanup. `0 are dead but not yet removable` is the number to watch: if it is large, a long transaction is holding the horizon back.

The crucial fact: **plain VACUUM does not shrink the file**. It makes space reusable inside the file:

```sql
SELECT pg_size_pretty(pg_table_size('bloat_demo')) AS size_after_vacuum;
UPDATE bloat_demo SET n = n + 1;
SELECT pg_size_pretty(pg_table_size('bloat_demo')) AS size_after_second_update;
```

```text
 size_after_vacuum 
-------------------
 27 MB

 size_after_second_update 
--------------------------
 27 MB
```

Still 27 MB after vacuum, and still 27 MB after a second full-table update: the second update reused the freed space instead of growing the table again. That steady state, a file as large as the peak and then reused, is healthy.

### VACUUM FULL

`VACUUM FULL` rewrites the whole table into a new compact file and rebuilds the indexes:

```sql
VACUUM FULL bloat_demo;
SELECT pg_size_pretty(pg_table_size('bloat_demo')) AS size_after_full;
```

```text
 size_after_full 
-----------------
 13 MB
```

Back to 13 MB. But `VACUUM FULL` takes an `ACCESS EXCLUSIVE` lock (no reads or writes) for the entire rewrite and needs enough free disk for a second copy. Use it only in maintenance windows. Online alternatives are the **pg_repack** extension (rewrites with only brief locks) or, for a single index, `REINDEX INDEX CONCURRENTLY`. Both are unverified locally.

### ANALYZE

`ANALYZE` samples a table and stores statistics (distinct counts, most common values, histograms, correlation) that the planner uses to estimate row counts. Bad statistics are the most common cause of bad plans.

```sql
ANALYZE orders;
SELECT attname, n_distinct, correlation
FROM pg_stats WHERE tablename = 'orders' AND attname IN ('status', 'created_at');
```

```text
  attname   | n_distinct | correlation 
------------+------------+-------------
 status     |          4 |  0.27903953
 created_at |         -1 |           1
(2 rows)
```

`n_distinct = -1` means "every value is distinct"; a negative number is a fraction of the row count. `correlation = 1` means physical order matches logical order (great for range scans). Run `ANALYZE` manually after a bulk load or a big data change; do not wait for autovacuum's analyze to catch up. For columns with skewed data you can raise the sample detail: `ALTER TABLE orders ALTER COLUMN status SET STATISTICS 500;` and re-analyze. For correlated columns use extended statistics: `CREATE STATISTICS s (dependencies) ON country, city FROM addresses;`.

Combine them as `VACUUM (ANALYZE)` for one pass.

| Command | Frees space for reuse | Shrinks file | Blocks queries | Updates statistics |
|---|---|---|---|---|
| `VACUUM` | yes | no (only trailing empty pages) | no | no |
| `VACUUM (ANALYZE)` | yes | no | no | yes |
| `VACUUM FULL` | yes | yes | yes, fully | no (run `ANALYZE` after) |
| `ANALYZE` | no | no | no | yes |

---

## 8. Autovacuum and how to tune it

You almost never run vacuum by hand. The **autovacuum launcher** wakes up every `autovacuum_naptime` (default 1 minute), checks every table, and starts worker processes (up to `autovacuum_max_workers`, default 3) for tables that need it. A table is vacuumed when:

```text
dead tuples > autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor * reltuples
              (50)                           (0.2)
```

and analyzed when changed rows exceed `autovacuum_analyze_threshold + autovacuum_analyze_scale_factor * reltuples`. There is a similar trigger for insert-only tables (`autovacuum_vacuum_insert_*`), so freshly loaded data still gets frozen and marked all-visible.

Defaults on our server:

```sql
SHOW autovacuum_vacuum_scale_factor;  SHOW autovacuum_vacuum_threshold;
SHOW autovacuum_naptime;              SHOW autovacuum_max_workers;
SHOW autovacuum_vacuum_cost_delay;
```

```text
 autovacuum_vacuum_scale_factor | 0.2
 autovacuum_vacuum_threshold    | 50
 autovacuum_naptime             | 1min
 autovacuum_max_workers         | 3
 autovacuum_vacuum_cost_delay   | 2ms
```

### The scale factor problem

`0.2` means vacuum when 20 percent of the table is dead. On a 100-row table that is trivial. On a 500-million-row table that is **100 million dead tuples** before cleanup even starts, and then the vacuum takes hours. Big, busy tables need a **lower** scale factor, set per table:

```sql
ALTER TABLE orders SET (
  autovacuum_vacuum_scale_factor  = 0.02,
  autovacuum_analyze_scale_factor = 0.01
);
SELECT reloptions FROM pg_class WHERE relname = 'orders';
```

```text
                                 reloptions                                 
----------------------------------------------------------------------------
 {autovacuum_vacuum_scale_factor=0.02,autovacuum_analyze_scale_factor=0.01}
(1 row)
```

For very large tables a fixed threshold is even better: set the scale factor to `0` and `autovacuum_vacuum_threshold` to, say, `100000`.

### Throttling: the cost limit

Autovacuum deliberately runs slowly so it does not starve your queries. It does a little work (accumulating "cost" for each page it touches), then sleeps. The relevant settings are `autovacuum_vacuum_cost_delay` (sleep length, 2 ms by default) and `autovacuum_vacuum_cost_limit` (work before each sleep; `-1` means use `vacuum_cost_limit`, default 200). On fast SSD storage, raising the cost limit to 1000 or 2000 lets autovacuum keep up on busy systems. If `pg_stat_user_tables.n_dead_tup` keeps growing and `last_autovacuum` is old, autovacuum is too slow or blocked.

### Signs that autovacuum is losing

```sql
SELECT relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 1) AS dead_pct,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 10;
```

Watch for tables with a high dead percentage, an old `last_autovacuum`, or `autovacuum_count = 0` despite lots of writes. Also set `log_autovacuum_min_duration = 0` (or `1s`) so every autovacuum run is logged with the same detail as `VACUUM VERBOSE`.

### Transaction id wraparound and freezing

Transaction ids are 32 bit numbers that wrap around after about 2 billion. To keep old rows visible forever, vacuum **freezes** them (marks them as older than every transaction). If a table is not frozen in time, PostgreSQL eventually refuses new writes to protect data: an outage. The safeguard is an aggressive **anti-wraparound autovacuum**, forced when a table's age passes `autovacuum_freeze_max_age` (200 million by default), which runs even if autovacuum is disabled.

Monitor it:

```sql
SELECT datname, age(datfrozenxid) AS xid_age FROM pg_database WHERE datname = 'shop';
SHOW autovacuum_freeze_max_age;
```

```text
 datname | xid_age 
---------+---------
 shop    |    1183
(1 row)

 autovacuum_freeze_max_age 
---------------------------
 200000000
```

Alert when the age of any database or table (`age(relfrozenxid)`) passes about 50 to 70 percent of `autovacuum_freeze_max_age` (that is, around 100 to 140 million), and investigate: it usually means a long transaction, an abandoned replication slot, or a prepared transaction that is holding things back.

Real-world tips:

- Never disable autovacuum globally. Disable it for a single table only with a specific reason, as we did in the demo.
- Batch large deletes and updates (10,000 to 100,000 rows per transaction) so vacuum can clean as you go.
- After a huge delete, run `VACUUM (ANALYZE)` yourself.
- Increase `maintenance_work_mem` (or `autovacuum_work_mem`) so vacuum can remember more dead tuples per index pass.

---

## 9. HOT updates and fillfactor

Every `UPDATE` normally creates a new row version at a new location, and every index on the table needs a new entry pointing to it. That is expensive. A **HOT (heap-only tuple) update** avoids it when two conditions hold:

1. The update changes **no indexed column**.
2. The new version fits on the **same page** as the old one.

Then no index entry is written; the old tuple just points to the new one inside the page, and later pruning cleans the chain without a full vacuum.

**fillfactor** controls how full table pages are packed during inserts (default 100 for tables). Leaving free space (say 70 or 80) gives updated rows room to stay on the same page. We compare two identical tables, one with `fillfactor = 100` and one with `70`, updating a non-indexed column:

```sql
CREATE TABLE hot_a (id int PRIMARY KEY, a int, b int) WITH (fillfactor = 100);
CREATE TABLE hot_b (id int PRIMARY KEY, a int, b int) WITH (fillfactor = 70);
INSERT INTO hot_a SELECT g, g, g FROM generate_series(1, 50000) g;
INSERT INTO hot_b SELECT g, g, g FROM generate_series(1, 50000) g;
UPDATE hot_a SET b = b + 1;
UPDATE hot_b SET b = b + 1;

SELECT relname, n_tup_upd, n_tup_hot_upd, pg_size_pretty(pg_table_size(relid)) AS size
FROM pg_stat_user_tables WHERE relname IN ('hot_a', 'hot_b') ORDER BY 1;
```

```text
 relname | n_tup_upd | n_tup_hot_upd |  size   
---------+-----------+---------------+---------
 hot_a   |     50000 |             0 | 4352 kB
 hot_b   |     50000 |         21728 | 4880 kB
(2 rows)
```

With a completely full table (`hot_a`) not a single update could be HOT, even though no indexed column changed: there was no room on the page. With 30 percent free space (`hot_b`) 21,728 of 50,000 updates were HOT. A single full-table update is a worst case (every row updated, so the free space runs out); for typical workloads that update a fraction of the rows, a fillfactor of 70 to 90 gives a much higher HOT ratio.

Now the other condition. Add an index on the column we update:

```sql
CREATE INDEX ON hot_a (b);
UPDATE hot_a SET b = b + 1;
SELECT relname, n_tup_upd, n_tup_hot_upd FROM pg_stat_user_tables WHERE relname = 'hot_a';
```

```text
 relname | n_tup_upd | n_tup_hot_upd 
---------+-----------+---------------
 hot_a   |    100000 |             0
```

Zero HOT updates again (no new HOT updates were added to the earlier 0): updating an indexed column can never be HOT. The lesson: **every index you add makes updates to that column more expensive**, and unused indexes are pure cost. Find them with `pg_stat_user_indexes.idx_scan = 0`.

Check your own ratio:

```sql
SELECT relname, n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 1) AS hot_pct
FROM pg_stat_user_tables ORDER BY n_tup_upd DESC LIMIT 10;
```

Setting fillfactor:

```sql
ALTER TABLE hot_b SET (fillfactor = 80);   -- applies to newly written pages
VACUUM FULL hot_b;                          -- or pg_repack, to repack existing pages
```

Tradeoff: a lower fillfactor makes the table physically bigger (more pages to scan and cache). Use it on small-to-medium, update-heavy tables (counters, status tables, queues), not on append-only tables, where it only wastes space. Indexes also have a fillfactor (default 90) that matters for random inserts.

---

## 10. Memory settings in postgresql.conf

Settings live in `postgresql.conf`; check where a value comes from with `pg_settings`, apply changes with `SELECT pg_reload_conf();` (most settings) or a restart (those with `context = postmaster`, such as `shared_buffers`, `max_connections`, `shared_preload_libraries`).

```sql
SELECT name, setting, unit, source, pending_restart
FROM pg_settings WHERE name IN ('shared_buffers', 'work_mem', 'max_connections');
```

```text
      name       | setting | unit |       source       | pending_restart 
-----------------+---------+------+--------------------+-----------------
 max_connections | 100     |      | configuration file | f
 shared_buffers  | 16384   | 8kB  | configuration file | f
 work_mem        | 4096    | kB   | default            | f
(3 rows)
```

You can also use `ALTER SYSTEM SET work_mem = '16MB';` (written to `postgresql.auto.conf`), or set values per role/database (`ALTER ROLE report SET work_mem = '256MB'`) and per session (`SET work_mem = '256MB'`).

The settings that matter most, with the defaults of our server:

| Setting | Default seen | What it does | Typical starting point |
|---|---|---|---|
| `shared_buffers` | 128MB | PostgreSQL's own page cache | about 25% of RAM (up to a few tens of GB) |
| `effective_cache_size` | 4GB | hint to the planner of total cache (shared buffers + OS cache); allocates nothing | 50 to 75% of RAM |
| `work_mem` | 4MB | memory **per sort/hash node, per query** before spilling to disk | 16 to 64MB for OLTP, more for analytics, with care |
| `maintenance_work_mem` | 64MB | memory for `VACUUM`, `CREATE INDEX`, `ALTER TABLE ADD FOREIGN KEY` | 512MB to 2GB |
| `huge_pages` | try | lets the kernel use huge pages for shared memory | `try` or `on` on Linux for big servers |
| `random_page_cost` | 4 | planner cost of a random page read | 1.1 on SSD/NVMe |
| `effective_io_concurrency` | 16 | prefetch depth for bitmap scans | 100 to 200 on SSD |

### work_mem is a multiplier, not a limit

`work_mem` is **per operation**, and one query can use many sort and hash nodes, in parallel workers, across many connections. A server with `max_connections = 200`, `work_mem = 64MB` and queries with three hash nodes could theoretically try to use 200 x 3 x 64MB = 38 GB. So raise it gradually and prefer setting it higher only for the roles or sessions that need it (reporting users, a migration, a nightly job). Spot undersized `work_mem` in plans: `Sort Method: external merge  Disk: 52000kB` or `Batches: 8` on a hash node means it spilled to disk. Setting `log_temp_files = 0` logs every temp file created.

### effective_cache_size and random_page_cost

These two do not allocate memory; they influence **plan choices**. A too-low `effective_cache_size` or a default `random_page_cost = 4` (designed for spinning disks) makes the planner shy away from index scans on SSD-based systems. Lowering `random_page_cost` to 1.1 is one of the most common and effective tunings on modern hardware. Measure with `EXPLAIN (ANALYZE)` before and after, session-level with `SET random_page_cost = 1.1;`.

### Other memory-related settings

- `max_parallel_workers_per_gather` (default 2), `max_worker_processes`, `max_parallel_workers`: parallel query.
- `hash_mem_multiplier` (default 2.0): lets hash operations use a multiple of `work_mem`.
- `temp_buffers`: per-session buffer for temporary tables.
- `io_method` (new in PostgreSQL 18): our server reported `worker`. PostgreSQL 18 has asynchronous I/O; `io_uring` is available on Linux builds that support it. Benefits show on read-heavy workloads; evaluate before changing.

Tools: **PGTune** (web calculator) and `pgtune`-style scripts give a sane baseline from RAM and CPU count; treat the output as a starting point and measure.

---

## 11. WAL and checkpoint settings

Every change is first written to the **write-ahead log (WAL)** and flushed on commit; data files are written later in the background. A **checkpoint** forces all dirty pages to disk so that crash recovery only has to replay WAL from the last checkpoint.

| Setting | Default seen | Meaning |
|---|---|---|
| `wal_level` | replica | how much information goes into WAL: `minimal`, `replica` (needed for replication and archiving), `logical` (needed for logical replication) |
| `max_wal_size` | 1GB | soft limit that triggers a checkpoint when WAL grows past it |
| `min_wal_size` | 80MB | WAL files recycled rather than deleted below this size |
| `checkpoint_timeout` | 5min | maximum time between checkpoints |
| `checkpoint_completion_target` | 0.9 | spread checkpoint writes over this fraction of the interval |
| `wal_compression` | off | compress full-page images in WAL (set `lz4` or `zstd` to save I/O at some CPU cost) |
| `synchronous_commit` | on | wait for WAL flush on commit |
| `wal_buffers` | auto | in-memory WAL buffer, usually fine |

Tuning guidance:

- If checkpoints are triggered by WAL volume rather than time (`pg_stat_checkpointer.num_requested` climbing faster than `num_timed`), raise `max_wal_size` (e.g. 4GB to 16GB) and consider `checkpoint_timeout = 15min`. Fewer, spread-out checkpoints mean fewer I/O spikes and fewer full-page writes. The cost is longer crash recovery.

```sql
SELECT num_timed, num_requested FROM pg_stat_checkpointer;
```

```text
 num_timed | num_requested 
-----------+---------------
         0 |             0
```

(Note: in PostgreSQL 17 and later these counters moved from `pg_stat_bgwriter` to `pg_stat_checkpointer`; older tutorials show the old view.)

- `synchronous_commit = off` makes commits return before the WAL is flushed. A crash can lose the last fraction of a second of commits, but it **cannot corrupt** the database. It is a legitimate setting for non-critical data (analytics events, caches) and can even be set per transaction (`SET LOCAL synchronous_commit = off`) or per role. Never for payments.
- `wal_level = logical` (what our scratch cluster uses for the replication demos) increases WAL volume slightly; `minimal` cannot support replication or PITR at all.
- Put WAL on fast, separate storage on very write-heavy systems. Monitor WAL volume with `pg_stat_wal` and the size of `pg_wal`; a growing `pg_wal` usually means a stuck archive command or an inactive replication slot.
- `fsync = off` and `full_page_writes = off` can corrupt data. Never use them in production.

---

## 12. Connection limits

Each connection is a separate OS process with its own memory (several MB, much more for complex queries). Hundreds or thousands of connections waste memory and cause lock-manager and snapshot contention; throughput usually peaks at a connection count near a small multiple of the CPU cores and then falls.

- `max_connections` (default 100): hard limit; requires restart. A few of the slots are reserved by `superuser_reserved_connections` (default 3).
- Per-role and per-database limits: `ALTER ROLE web_app CONNECTION LIMIT 20;` and `ALTER DATABASE shop CONNECTION LIMIT 50;`. Use them so one misbehaving service cannot starve the others.
- Timeouts that protect you:

```sql
ALTER ROLE web_app SET idle_in_transaction_session_timeout = '60s';
ALTER ROLE web_app SET statement_timeout = '30s';
ALTER ROLE web_app SET lock_timeout = '5s';
```

On our server `statement_timeout` and `idle_in_transaction_session_timeout` are both `0` (disabled) by default. Set them for application roles, not for the migration role or long-running reports.

The scalable answer is not a bigger `max_connections` but a **connection pooler** (PgBouncer, or the pooler built into your cloud provider), covered in note 17. Application pool size, a rough rule: `pool_size = cores * 2 + effective spindles`, in practice 10 to 30 connections per application instance, and make sure `instances x pool_size` stays below `max_connections`.

See how many connections are open and what they are doing:

```sql
SELECT state, count(*) FROM pg_stat_activity
WHERE backend_type = 'client backend' GROUP BY state ORDER BY 2 DESC;
```

Expected shape of the output:

```text
        state        | count 
---------------------+-------
 idle                |    18
 active              |     3
 idle in transaction |     1
```

A large `idle in transaction` count is a bug in the application (transactions kept open while waiting on something else).

---

## 13. The pg_stat views and pg_stat_statements

PostgreSQL continuously collects statistics. The views you will use most:

| View | Question it answers |
|---|---|
| `pg_stat_activity` | who is connected, what are they running, who is waiting |
| `pg_stat_database` | commits, rollbacks, cache hits, deadlocks, temp files per database |
| `pg_stat_user_tables` | scans, rows read, inserts/updates/deletes, dead tuples, vacuum times |
| `pg_stat_user_indexes` | how often each index is used |
| `pg_statio_user_tables` | buffer cache hits versus disk reads per table |
| `pg_stat_checkpointer`, `pg_stat_wal` | checkpoint and WAL behavior |
| `pg_stat_replication` | replica lag (primary side) |
| `pg_stat_statements` (extension) | the cost of each normalized query |

Examples run against the scratch database:

```sql
SELECT relname, seq_scan, idx_scan, n_live_tup, n_dead_tup
FROM pg_stat_user_tables WHERE relname IN ('orders', 'customers') ORDER BY 1;
```

```text
  relname  | seq_scan | idx_scan | n_live_tup | n_dead_tup 
-----------+----------+----------+------------+------------
 customers |        3 |     2000 |        200 |          0
 orders    |        7 |     4002 |       4000 |       2000
(2 rows)
```

A table with a large `seq_scan` and `seq_tup_read` relative to `idx_scan` is a candidate for a missing index. (The counts above are inflated by earlier statements in our scratch session: the numbers are cumulative counters, not live row counts, until `ANALYZE` or autovacuum corrects them.)

**Cache hit ratio** (aim for above 99 percent on OLTP):

```sql
SELECT datname, blks_hit, blks_read,
       round(100.0 * blks_hit / nullif(blks_hit + blks_read, 0), 2) AS hit_pct
FROM pg_stat_database WHERE datname = 'shop';
```

```text
 datname | blks_hit | blks_read | hit_pct 
---------+----------+-----------+---------
 shop    |  3094989 |      1883 |   99.94
```

**Unused indexes** (candidates to drop, once you have confirmed the statistics cover a full business cycle and no unique or constraint role):

```sql
SELECT s.relname, s.indexrelname, s.idx_scan, pg_size_pretty(pg_relation_size(s.indexrelid)) AS size
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0 AND NOT i.indisunique
ORDER BY pg_relation_size(s.indexrelid) DESC LIMIT 5;
```

### pg_stat_statements

`pg_stat_statements` is the single most useful performance tool. It records, for every normalized query (constants replaced by `$1`, `$2`), how many times it ran and how much time it used in total. It is an extension that must be preloaded, so it needs a restart:

```text
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements'
pg_stat_statements.track = all
```

```sql
CREATE EXTENSION pg_stat_statements;

SELECT calls,
       round(total_exec_time::numeric, 2) AS total_ms,
       round(mean_exec_time::numeric, 3)  AS mean_ms,
       rows, left(query, 60) AS query
FROM pg_stat_statements
WHERE query LIKE '%FROM orders%'
ORDER BY total_exec_time DESC LIMIT 5;
```

```text
 calls | total_ms | mean_ms | rows |                            query                             
-------+----------+---------+------+--------------------------------------------------------------
     2 |     6.99 |   3.495 |    2 | SELECT count(*) FROM orders WHERE customer_id = $1
     1 |     1.01 |   1.007 |    5 | SELECT c.country, sum(o.total) FROM orders o JOIN customers 
(2 rows)
```

Notice the two executions with different customer ids collapsed into one row with `$1`. How to read it:

- Sort by `total_exec_time` to find what costs the most overall (a cheap query run a million times matters more than one slow report run once).
- Sort by `mean_exec_time` to find slow individual queries.
- Look at `shared_blks_read` and `temp_blks_written` for I/O heavy queries, and `calls` for N+1 patterns (note 17).
- `SELECT pg_stat_statements_reset();` clears the counters, handy before an experiment.

Real-world tip: review the top 10 by total time once a week. It beats guessing.

---

## 14. The slow query log and auto_explain

The server log can record queries that exceed a duration:

```text
# postgresql.conf
log_min_duration_statement = 500      # milliseconds; -1 disables, 0 logs everything
log_lock_waits = on                   # log waits longer than deadlock_timeout (1s)
log_temp_files = 0                    # log every temp file (sort/hash spilled to disk)
log_autovacuum_min_duration = 1s
log_line_prefix = '%m [%p] %q%u@%d '  # timestamp, pid, user@database
```

`log_min_duration_statement` can be set without a restart. Setting it to `0` for a session shows what gets logged:

```sql
SET log_min_duration_statement = 0;
SELECT pg_sleep(0.2);
```

In the server log:

```text
LOG:  duration: 0.024 ms  statement: SET log_min_duration_statement = 0;
LOG:  duration: 0.012 ms  statement: SHOW log_min_duration_statement;
LOG:  duration: 201.103 ms  statement: SELECT pg_sleep(0.2);
```

Cautions:

- `log_min_duration_statement = 0` on a busy server creates gigantic logs. Use `log_statement_sample_rate` and `log_min_duration_sample` to log a sample of the fast ones.
- Parameter values appear in the log only if you enable `log_parameter_max_length`, which can leak sensitive data. Be deliberate.
- Parse logs with **pgBadger** (unverified locally) to get a ranked report.

**auto_explain** is a contrib module that writes the execution plan of slow queries into the log, so you see *why* a query was slow in production without reproducing it:

```text
shared_preload_libraries = 'pg_stat_statements,auto_explain'   # or LOAD 'auto_explain' per session
auto_explain.log_min_duration = '1s'
auto_explain.log_analyze = on          # includes actual rows; adds overhead
auto_explain.log_buffers = on
```

(Configuration shown from the documentation; not run locally.)

Set `track_io_timing = on` (we saw it is `off` by default) to get I/O timings in `EXPLAIN (ANALYZE, BUFFERS)` and in `pg_stat_statements`; the overhead is small on modern Linux.

---

## 15. A tuning workflow you can repeat

1. **Find the problem queries**: `pg_stat_statements` sorted by total time, plus the slow query log.
2. **Look at the plan**: `EXPLAIN (ANALYZE, BUFFERS)`. Compare estimated and actual row counts; big gaps mean bad statistics (`ANALYZE`, `SET STATISTICS`, extended statistics).
3. **Fix the query or schema first**: add or fix an index, remove a function around an indexed column, avoid `SELECT *`, fetch fewer rows, batch N+1 loops.
4. **Check maintenance health**: dead tuples, autovacuum recency, table and index bloat, long transactions, wraparound age.
5. **Then consider structural changes**: partitioning for lifecycle and scan reduction, fillfactor for update-heavy tables, dropping unused indexes.
6. **Only then tune the server**: memory, `random_page_cost`, WAL and checkpoint settings, connection pooling.
7. **Change one thing at a time and measure** with the same workload. Keep notes of what you changed and the result.

A table to remember which symptom points where:

| Symptom | First suspects |
|---|---|
| One query slow | missing index, bad row estimate, function on indexed column |
| Everything slower over days | bloat, autovacuum blocked, stale statistics, growing table |
| Slow only at certain hours | checkpoints, lock contention, batch jobs, connection storms |
| Disk full | `pg_wal` growth (dead replication slot, failing archive), temp files, bloat |
| "too many connections" | missing pooler, leaked connections, `idle in transaction` |
| Inserts suddenly failing | missing partition, wraparound protection, disk full |

---

## Quick Cheat Sheet

```sql
-- Partitioning
CREATE TABLE t (...) PARTITION BY RANGE (created_at);
CREATE TABLE t_2026_01 PARTITION OF t FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE t_default PARTITION OF t DEFAULT;
-- LIST: FOR VALUES IN ('DE','GB')   HASH: FOR VALUES WITH (MODULUS 4, REMAINDER 0)
ALTER TABLE t DETACH PARTITION t_2026_01;           -- CONCURRENTLY not allowed with a default partition
ALTER TABLE t ATTACH PARTITION t_2026_01 FOR VALUES FROM (...) TO (...);
SELECT tableoid::regclass, count(*) FROM t GROUP BY 1;   -- which partition holds what
EXPLAIN (COSTS OFF) SELECT ... WHERE created_at >= ... AND created_at < ...;   -- check pruning

-- Vacuum and statistics
VACUUM (VERBOSE, ANALYZE) tbl;      VACUUM FULL tbl;      ANALYZE tbl;
ALTER TABLE tbl SET (autovacuum_vacuum_scale_factor = 0.02, fillfactor = 80);
SELECT relname, n_dead_tup, last_autovacuum FROM pg_stat_user_tables ORDER BY n_dead_tup DESC;
SELECT datname, age(datfrozenxid) FROM pg_database;

-- Settings
SHOW work_mem;   SET work_mem = '64MB';   ALTER SYSTEM SET shared_buffers = '4GB';   SELECT pg_reload_conf();
SELECT name, setting, unit, context, pending_restart FROM pg_settings WHERE name = 'max_connections';

-- Observation
SELECT * FROM pg_stat_activity WHERE state <> 'idle';
SELECT query, calls, total_exec_time, mean_exec_time FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10;
SET log_min_duration_statement = 500;     -- per session (superuser), or in postgresql.conf
```

| Setting | Starting point |
|---|---|
| `shared_buffers` | 25% of RAM |
| `effective_cache_size` | 50-75% of RAM |
| `work_mem` | 16-64MB (per sort/hash node, per connection) |
| `maintenance_work_mem` | 512MB-2GB |
| `random_page_cost` | 1.1 on SSD |
| `max_wal_size` | 4-16GB on busy servers |
| `checkpoint_timeout` | 15min on busy servers |
| `autovacuum_vacuum_scale_factor` | 0.02-0.05 on big tables |
| `idle_in_transaction_session_timeout` | 30-60s for app roles |
| `max_connections` | keep low, use a pooler |

---

## Practice Questions

**1. Why must the primary key of a range-partitioned table include the partition column?**

<details><summary>Answer</summary>

Unique indexes are enforced separately inside each partition. PostgreSQL can only guarantee uniqueness across the whole partitioned table if the partition key is part of the unique key, because then two equal keys must be in the same partition. Otherwise `CREATE TABLE ... PRIMARY KEY (id) PARTITION BY RANGE (at)` fails with "unique constraint on partitioned table must include all partitioning columns". The practical consequence is a composite key such as `PRIMARY KEY (id, created_at)`.
</details>

**2. A query `WHERE date_trunc('month', created_at) = '2026-02-01'` scans every partition of a table partitioned by `created_at`. Why, and how do you fix it?**

<details><summary>Answer</summary>

The planner compares the filter with partition bounds on the raw column. A function applied to the column hides the key, so no partition can be excluded. Rewrite it as a range on the bare column: `WHERE created_at >= '2026-02-01' AND created_at < '2026-03-01'`. Confirm with `EXPLAIN` that only the February partition appears.
</details>

**3. What is the difference between `VACUUM` and `VACUUM FULL`, and when would you use each?**

<details><summary>Answer</summary>

`VACUUM` marks dead tuples' space as reusable, updates the visibility map and freezes old rows without blocking reads or writes; it normally does not shrink the file. `VACUUM FULL` rewrites the table into a new compact file, which does shrink it (in our demo from 27 MB to 13 MB), but takes an `ACCESS EXCLUSIVE` lock for the whole rewrite and needs extra disk space. Use plain vacuum (usually via autovacuum) routinely; use `VACUUM FULL` or `pg_repack` only for severe bloat, ideally in a maintenance window.
</details>

**4. A 300-million-row `events` table is only vacuumed every few days and queries keep getting slower. What is the likely cause and the fix?**

<details><summary>Answer</summary>

With the default `autovacuum_vacuum_scale_factor = 0.2`, autovacuum waits until 20 percent of the rows (about 60 million) are dead. Fix it per table: `ALTER TABLE events SET (autovacuum_vacuum_scale_factor = 0, autovacuum_vacuum_threshold = 200000);` (and a lower analyze factor), possibly raise `autovacuum_vacuum_cost_limit` so the worker finishes faster, and check for long transactions that stop dead rows from being removable.
</details>

**5. What conditions must hold for an UPDATE to be a HOT update, and how does fillfactor help?**

<details><summary>Answer</summary>

No indexed column may change, and the new row version must fit in the same page as the old one. HOT updates skip index maintenance and are cleaned up by page pruning. A fillfactor below 100 leaves free space in every page so new versions can stay on the same page. In our test with 50,000 updates, the `fillfactor = 100` table had 0 HOT updates, while the `fillfactor = 70` table had 21,728.
</details>

**6. A colleague sets `work_mem = 1GB` globally on a server with 100 connections. What can go wrong?**

<details><summary>Answer</summary>

`work_mem` is allocated per sort or hash operation, not per connection or per query. A complex query can have several such nodes, parallel workers each get their own, and 100 connections can run at once, so worst-case use is many times the machine's RAM, which ends in the OOM killer or heavy swapping. Keep the global value modest (for example 16 to 64MB) and raise it for specific roles or sessions that run big sorts, for example `ALTER ROLE reporting SET work_mem = '512MB'`.
</details>

**7. `pg_stat_statements` is not available after `CREATE EXTENSION`. Queries fail with "must be loaded via shared_preload_libraries". What do you do?**

<details><summary>Answer</summary>

Add `shared_preload_libraries = 'pg_stat_statements'` to `postgresql.conf` and restart the server (the setting has `postmaster` context, so a reload is not enough), then run `CREATE EXTENSION pg_stat_statements;` in the database. Afterwards query the view, sorted by `total_exec_time`, to find the most expensive queries.
</details>

**8. Your disk is filling up because `pg_wal` keeps growing. Name three possible causes.**

<details><summary>Answer</summary>

(1) A failing or slow `archive_command` (check `pg_stat_archiver.failed_count`), so WAL cannot be recycled. (2) An inactive or abandoned replication slot (check `pg_replication_slots`; `restart_lsn` far behind) that forces PostgreSQL to keep WAL. (3) `max_wal_size` too large combined with a long checkpoint interval, or a huge write burst. Fix the cause (repair archiving, drop the unused slot, or use `max_slot_wal_keep_size` to cap retention).
</details>

**9. How do you find out whether autovacuum is keeping up on a given table?**

<details><summary>Answer</summary>

Query `pg_stat_user_tables` for `n_dead_tup`, `last_autovacuum`, `autovacuum_count`, `n_mod_since_analyze` and `last_autoanalyze`. Rising dead tuples with an old `last_autovacuum` means it is behind or blocked. Turn on `log_autovacuum_min_duration` to see what each run did and how many tuples were "dead but not yet removable" (a sign that a long-running transaction or an old replication slot is holding back the cleanup horizon). Also watch `age(relfrozenxid)` for wraparound risk.
</details>

**10. Give a safe procedure to drop a year of old data from a 2-billion-row table.**

<details><summary>Answer</summary>

If the table is range-partitioned by date, archive the partition if needed (`pg_dump -t partition` or copy it to cold storage), then `ALTER TABLE t DETACH PARTITION p_2023;` (use `CONCURRENTLY` when there is no default partition, otherwise run with a short `lock_timeout`) and `DROP TABLE p_2023;`. This is instant and creates no bloat or WAL storm. On an unpartitioned table, `DELETE ... WHERE created_at < ...` in batches of 10,000 to 100,000 rows with a short pause, followed by `VACUUM (ANALYZE)`, and plan to partition afterwards.
</details>
