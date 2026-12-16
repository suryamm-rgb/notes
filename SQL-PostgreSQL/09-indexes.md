# Indexes in PostgreSQL

### Concepts explained step by step, from the basics to advanced

---

An index is a separate data structure that lets PostgreSQL find rows without reading the whole table. This note explains each index type, how to design them for real queries, and how to prove they are used.

How the examples were produced: a scratch PostgreSQL 18.4 database was loaded with the sample schema (`customers`, `products`, `orders`, `order_items`) at larger volume: 50,005 customers, 2,005 products, 300,005 orders and 900,007 order items, then `VACUUM ANALYZE`. Plans below are real `EXPLAIN (ANALYZE, BUFFERS)` output with `COSTS OFF, TIMING OFF` to keep them readable and stable; I removed `Planning:` lines in places for brevity. Timings are intentionally omitted because they vary by machine and cache state; buffer counts and row counts are reproducible (buffer `read` vs `hit` depends on cache warmth). Session time zone was `Asia/Kolkata`, which is why timestamps in plans show `+05:30`.

## Table of Contents

1. [What an Index Is and Why It Helps](#1-what-an-index-is-and-why-it-helps)
2. [B-tree: The Default Index](#2-b-tree-the-default-index)
3. [Composite Indexes and Column Order](#3-composite-indexes-and-column-order)
4. [Unique Indexes and Constraints](#4-unique-indexes-and-constraints)
5. [Partial Indexes](#5-partial-indexes)
6. [Expression Indexes](#6-expression-indexes)
7. [Covering Indexes with INCLUDE and Index-Only Scans](#7-covering-indexes-with-include-and-index-only-scans)
8. [Hash Indexes](#8-hash-indexes)
9. [GIN: Arrays, JSONB and Full-Text](#9-gin-arrays-jsonb-and-full-text)
10. [GiST: Ranges, Geometry and Exclusion Constraints](#10-gist-ranges-geometry-and-exclusion-constraints)
11. [SP-GiST](#11-sp-gist)
12. [BRIN: Huge Naturally Ordered Tables](#12-brin-huge-naturally-ordered-tables)
13. [When Indexes Are NOT Used](#13-when-indexes-are-not-used)
14. [Creating Indexes in Production: CONCURRENTLY](#14-creating-indexes-in-production-concurrently)
15. [Index Bloat and Maintenance](#15-index-bloat-and-maintenance)
16. [Finding Unused and Missing Indexes: pg_stat_user_indexes](#16-finding-unused-and-missing-indexes-pg_stat_user_indexes)
17. [A Practical Indexing Strategy](#17-a-practical-indexing-strategy)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. What an Index Is and Why It Helps

Without an index, `where customer_id = 777` forces a **sequential scan**: read every page of the table and test every row.

```sql
explain (analyze, buffers, costs off, timing off, summary off)
select * from orders where customer_id = 777;
```

```
 Gather (actual rows=5.00 loops=1)
   Workers Planned: 1
   Workers Launched: 1
   Buffers: shared hit=2556
   ->  Parallel Seq Scan on orders (actual rows=2.50 loops=2)
         Filter: (customer_id = 777)
         Rows Removed by Filter: 150000
         Buffers: shared hit=2556
```

The scan touched 2,556 pages (8 kB each, about 20 MB) to return 5 rows. After creating an index:

```sql
create index orders_customer_id_idx on orders (customer_id);
```

```
 Bitmap Heap Scan on orders (actual rows=5.00 loops=1)
   Recheck Cond: (customer_id = 777)
   Heap Blocks: exact=5
   Buffers: shared hit=8 read=3
   ->  Bitmap Index Scan on orders_customer_id_idx (actual rows=5.00 loops=1)
         Index Cond: (customer_id = 777)
         Index Searches: 1
         Buffers: shared hit=3 read=3
```

About 11 pages instead of 2,556. The index cost 3,240 kB on disk (the table is 20 MB), a price paid on every `INSERT`, `UPDATE` of an indexed column and `DELETE`.

Trade-off in one line: **indexes speed up reads and slow down writes, and use disk and memory.** Add them for queries you actually run.

PostgreSQL index facts worth knowing early:

- Every index is a separate relation that stores pointers (heap tuple ids) to table rows.
- A primary key or unique constraint automatically creates a unique B-tree index. A foreign key does **not** create an index on the referencing column; create it yourself.
- The planner chooses between a sequential scan, index scan, bitmap scan and index-only scan based on statistics and costs (see note 10). Having an index never *forces* its use.

## 2. B-tree: The Default Index

`CREATE INDEX` without `USING` builds a B-tree. It stores keys in sorted order in a balanced tree, so it supports:

| Operator or feature | Example |
|---------------------|---------|
| Equality | `where email = 'a@x.com'` |
| Range | `where created_at >= '2024-06-01' and created_at < '2024-07-01'` |
| `BETWEEN`, `<`, `>` | `where price between 10 and 50` |
| `IN` list | `where id in (1, 5, 9)` |
| `ORDER BY` / `min` / `max` | `order by created_at desc limit 10` |
| Prefix `LIKE` (with right operator class or `C` collation) | `where name like 'User 77%'` |
| `IS NULL` / `IS NOT NULL` | B-tree indexes store NULLs |

Lookups cost O(log n): even for hundreds of millions of rows a B-tree is only 3 to 5 levels deep.

### Index scan, bitmap scan and sort avoidance

```sql
create index orders_status_created_idx on orders (status, created_at);
explain (costs off) select * from orders where status = 'paid' order by created_at desc limit 10;
```

```
 Limit
   ->  Index Scan Backward using orders_status_created_idx on orders
         Index Cond: (status = 'paid'::text)
```

The index already holds rows for `status = 'paid'` sorted by `created_at`, so PostgreSQL reads the last 10 entries backwards and stops. No sort, no scan of the 100,250 paid orders. This "filter then sort then limit" shape is the heart of paginated lists, and a matching index turns it from a full scan into a handful of page reads.

### Prefix matching and operator classes

With the usual `en_US` collation a plain B-tree cannot answer `LIKE 'prefix%'`:

```sql
explain (analyze, buffers, costs off, timing off, summary off)
select * from customers where name like 'User 77%';
```

```
 Seq Scan on customers (actual rows=111.00 loops=1)
   Filter: (name ~~ 'User 77%'::text)
   Rows Removed by Filter: 49894
   Buffers: shared hit=525
```

Build the index with `text_pattern_ops` (byte-wise comparison, which is what prefix search needs):

```sql
create index customers_name_pattern_idx on customers (name text_pattern_ops);
```

```
 Bitmap Heap Scan on customers (actual rows=111.00 loops=1)
   Filter: (name ~~ 'User 77%'::text)
   Heap Blocks: exact=5
   Buffers: shared hit=5 read=3
   ->  Bitmap Index Scan on customers_name_pattern_idx (actual rows=111.00 loops=1)
         Index Cond: ((name ~>=~ 'User 77'::text) AND (name ~<~ 'User 78'::text))
```

The planner rewrote the prefix into a range (`>= 'User 77' and < 'User 78'`). The same index no longer serves ordinary `ORDER BY name` or `=` equally well in every collation, so you may need both. Alternatives: create the column with `COLLATE "C"`, or use `pg_trgm` (section 9) for contains searches.

### Sort order and NULL placement

`create index on orders (created_at desc nulls last)` matters when a query sorts by multiple columns in mixed directions: `order by status asc, created_at desc` needs an index `(status asc, created_at desc)`. For a single column a B-tree can be scanned in either direction, so `desc` adds nothing.

## 3. Composite Indexes and Column Order

A composite (multi-column) index sorts by the first column, then by the second within equal first values, and so on, like a phone book sorted by last name then first name.

```sql
create index orders_status_created_idx on orders (status, created_at);
```

Query using both columns, equality then range:

```sql
select * from orders
where status = 'paid' and created_at >= '2024-06-01' and created_at < '2024-06-08';
```

```
 Bitmap Heap Scan on orders (actual rows=993.00 loops=1)
   Heap Blocks: exact=829
   ->  Bitmap Index Scan on orders_status_created_idx (actual rows=993.00 loops=1)
         Index Cond: ((status = 'paid') AND (created_at >= ...) AND (created_at < ...))
         Index Searches: 1
         Buffers: shared read=6
```

Only 6 index pages were read to find 993 entries, because the matching entries are contiguous.

### The column order rules

1. **Equality columns first, range column last.** After a range condition, later columns cannot narrow the scan range (they are only filtered).
2. Among equality columns, put the more *selective* or most commonly used first, but also consider reuse: `(customer_id, created_at)` also serves `where customer_id = ?` alone.
3. A query can use a composite index efficiently when it constrains a **leading prefix** of the columns. Historically, `where created_at >= ...` alone could not use `(status, created_at)` except through a full index scan.
4. For `ORDER BY`, the index columns after the equality columns must match the sort order.

### PostgreSQL 18 skip scan

PostgreSQL 18 added **index skip scan**: when the leading column has few distinct values, the planner can search each distinct value separately. On this data:

```sql
select * from orders where created_at >= '2024-06-01' and created_at < '2024-06-02';
```

```
 Bitmap Heap Scan on orders (actual rows=431.00 loops=1)
   ->  Bitmap Index Scan on orders_status_created_idx (actual rows=431.00 loops=1)
         Index Cond: ((created_at >= ...) AND (created_at < ...))
         Index Searches: 9
         Buffers: shared hit=18 read=16
```

`Index Searches: 9` shows the skip scan: the index was searched several times (the `status` column has only 4 distinct values) instead of once. I did not dig into exactly why the count is 9 rather than 4. Before PostgreSQL 18 this query would not have used this index efficiently. Skip scan works well only when the skipped column has **low cardinality**; do not rely on it for high-cardinality leading columns. Still design indexes for the common query's leading column.

### Common mistakes

- Creating one single-column index per column and expecting them to combine well. PostgreSQL can combine them with a bitmap AND, but a single composite index is typically much faster.
- Indexes `(a)` and `(a, b)` both existing: `(a)` is usually redundant. Drop it unless it is much smaller and your workload is dominated by queries on `a` alone.
- Putting a low-selectivity column like `status` first when queries always filter by a high-selectivity column such as `customer_id`. Equality on either works, but ordering by the column present in *all* queries maximizes reuse.

## 4. Unique Indexes and Constraints

```sql
alter table customers add constraint customers_email_key unique (email);
-- equivalent to: create unique index customers_email_key on customers (email);
```

Use constraints for business rules (they appear in `\d`, and can be targeted by foreign keys and `ON CONFLICT ON CONSTRAINT`). Unique indexes allow things constraints cannot: partial and expression forms:

```sql
create unique index users_email_active on users (lower(email)) where deleted_at is null;
```

Notes:

- Unique indexes treat NULLs as distinct (multiple NULLs allowed). PostgreSQL 15+: `unique nulls not distinct`.
- A unique violation raises SQLSTATE `23505`, which the application can turn into "email already exists". Prefer inserting and handling the error (or `INSERT ... ON CONFLICT`) over "select then insert", which has a race condition.
- Uniqueness on a lookup: `select ... where email = $1` uses the same index.

Index-only demonstration (see section 7 for the full story):

```
 Index Only Scan using customers_email_key on customers (actual rows=1.00 loops=1)
   Index Cond: (email = 'user777@example.com'::text)
   Heap Fetches: 0
```

`select email from customers where email = ...` is answered from the index alone.

## 5. Partial Indexes

A partial index covers only rows matching a predicate, so it is smaller and cheaper to maintain.

```sql
create index orders_pending_idx on orders (created_at) where status = 'pending';
select pg_size_pretty(pg_relation_size('orders_pending_idx')) as partial,
       pg_size_pretty(pg_relation_size('orders_status_created_idx')) as full;
```

| partial | full    |
|---------|---------|
| 1112 kB | 9704 kB |

```sql
select id from orders
where status = 'pending' and created_at >= '2024-06-01' and created_at < '2024-07-01';
```

```
 Bitmap Heap Scan on orders (actual rows=2124.00 loops=1)
   ->  Bitmap Index Scan on orders_pending_idx (actual rows=2124.00 loops=1)
```

The query's `WHERE` must **imply** the index predicate (`status = 'pending'` literally appears). A query with a parameter `status = $1` generally cannot use it, because the planner does not know `$1` equals `'pending'`, unless the plan is built with the constant.

Great uses:

| Use case | Index |
|----------|-------|
| Work queue: only unprocessed rows | `create index on jobs (run_at) where state = 'queued'` |
| Soft deletes | `unique (lower(email)) where deleted_at is null` |
| Rare flag | `create index on orders (customer_id) where status = 'cancelled'` |
| Skip NULLs | `create index on orders (shipped_at) where shipped_at is not null` |
| Conditional uniqueness | `create unique index on subscriptions (user_id) where active` (one active subscription per user) |

## 6. Expression Indexes

If the query applies a function to the column, a normal index on the column is useless.

```sql
explain (analyze, buffers, costs off, timing off, summary off)
select * from customers where lower(email) = 'user777@example.com';
```

```
 Seq Scan on customers (actual rows=1.00 loops=1)
   Filter: (lower(email) = 'user777@example.com'::text)
   Rows Removed by Filter: 50004
   Buffers: shared hit=525
```

```sql
create index customers_lower_email_idx on customers (lower(email));
```

```
 Bitmap Heap Scan on customers (actual rows=1.00 loops=1)
   Recheck Cond: (lower(email) = 'user777@example.com'::text)
   ->  Bitmap Index Scan on customers_lower_email_idx (actual rows=1.00 loops=1)
         Index Cond: (lower(email) = 'user777@example.com'::text)
```

The query expression must match the indexed expression exactly (`lower(email)`, not `lower(trim(email))`). Functions used in an index must be `IMMUTABLE`.

Other common expression indexes:

```sql
create index on orders (date_trunc('day', created_at at time zone 'UTC'));   -- immutable form
create index on orders ((created_at at time zone 'UTC')::date);
create index on docs ((data->>'type'));                                       -- a JSONB field
create index on customers ((split_part(email, '@', 2)));                      -- email domain
```

A date cast like `created_at::date` on a `timestamptz` is **not** immutable (it depends on the session time zone), so PostgreSQL refuses to index it; use `at time zone 'UTC'` first, or better rewrite the query as a range on `created_at` (section 13).

After creating an expression index, the planner gathers statistics for the expression on the next `ANALYZE`, giving better row estimates too.

## 7. Covering Indexes with INCLUDE and Index-Only Scans

An **index-only scan** answers a query using only the index, without visiting the table, when every needed column is in the index. For that PostgreSQL also needs the visibility map: pages marked all-visible (by `VACUUM`) need no heap check.

`INCLUDE` adds non-key payload columns that are stored in the index leaf pages but not sorted or searched:

```sql
create index customers_email_incl on customers (country) include (name);
vacuum customers;
explain (analyze, buffers, costs off, timing off, summary off)
select name from customers where country = 'Brazil';
```

```
 Index Only Scan using customers_email_incl on customers (actual rows=10000.00 loops=1)
   Index Cond: (country = 'Brazil'::text)
   Heap Fetches: 0
   Index Searches: 1
   Buffers: shared hit=1 read=52
```

`Heap Fetches: 0` means no table pages were read (52 index pages for 10,000 rows). If the table had many recently modified, unvacuumed pages, `Heap Fetches` would be large and the benefit would shrink. Check it in `EXPLAIN ANALYZE`.

When to use `INCLUDE` instead of extra key columns:

- The extra columns are only returned, not filtered or sorted.
- You want a unique index on `(email)` but also return `name` (`create unique index on customers (email) include (name)`). Adding `name` as a key column would change the uniqueness rule.
- Included columns can use types with no B-tree operator class.

Costs: a bigger index, more write cost. Cover only your hottest queries, such as list endpoints with a narrow projection.

Note that `select *` almost never gets an index-only scan, which is one more reason to select only the columns you need.

## 8. Hash Indexes

Hash indexes support only equality (`=`). They are WAL-logged and crash-safe since PostgreSQL 10.

```sql
create index customers_email_hash on customers using hash (email);
select pg_size_pretty(pg_relation_size('customers_email_hash')) as hash,
       pg_size_pretty(pg_relation_size('customers_email_key')) as btree;
```

| hash    | btree   |
|---------|---------|
| 2064 kB | 3464 kB |

They can be smaller for long keys (they store a 4-byte hash, not the value) and lookups are O(1) on average. But they cannot enforce uniqueness, cannot sort, do not support range or `IS NULL`, and cannot be index-only. B-tree is almost always good enough, so choose hash only for equality lookups on long strings (URLs, tokens) after measuring.

## 9. GIN: Arrays, JSONB and Full-Text

GIN (Generalized Inverted Index) maps **each element** inside a value to the rows that contain it, like the index at the back of a book. It fits values that contain many keys: arrays, `jsonb`, `tsvector`, and trigrams.

### Arrays

```sql
create index docs_tags_gin on docs using gin (tags);
select count(*) from docs where tags @> array['t3'];
```

```
 Aggregate (actual rows=1.00 loops=1)
   ->  Bitmap Heap Scan on docs (actual rows=16000.00 loops=1)
         Recheck Cond: (tags @> '{t3}'::text[])
         ->  Bitmap Index Scan on docs_tags_gin (actual rows=16000.00 loops=1)
               Index Cond: (tags @> '{t3}'::text[])
               Buffers: shared hit=6
```

Operators served: `@>` (contains), `<@`, `&&` (overlap), `=`.

### JSONB

```sql
create index docs_data_gin on docs using gin (data);
select count(*) from docs where data @> '{"attrs":{"color":"red"},"type":"a"}';
```

```
 Bitmap Index Scan on docs_data_gin (actual rows=8333.00 loops=1)
   Index Cond: (data @> '{"type": "a", "attrs": {"color": "red"}}'::jsonb)
```

Two operator classes:

| Class | Supports | Size on 100k rows |
|-------|----------|-------------------|
| `jsonb_ops` (default) | `@>`, `?`, `?\|`, `?&`, `@?`, `@@` | 6264 kB |
| `jsonb_path_ops` | `@>`, `@?`, `@@` only | 5784 kB |

`jsonb_path_ops` is smaller and faster for containment queries but does not support key-existence `?`. A narrower option is an expression index on one key, `create index on docs ((data->>'type'))`, which is a plain B-tree and supports `=`, range and `ORDER BY`.

### Trigrams for `LIKE '%text%'`

```sql
create extension pg_trgm;
create index customers_name_trgm on customers using gin (name gin_trgm_ops);
select * from customers where name like '%7777%';
```

```
 Bitmap Heap Scan on customers (actual rows=5.00 loops=1)
   Recheck Cond: (name ~~ '%7777%'::text)
   Rows Removed by Index Recheck: 90
   ->  Bitmap Index Scan on customers_name_trgm (actual rows=95.00 loops=1)
```

This supports `LIKE '%x%'`, `ILIKE`, regex (`~`) and similarity (`%`). Details in note 13.

### GIN trade-offs

- Slow to update: GIN uses a **pending list** (`fastupdate`) that buffers inserts and merges them later, so writes are fast on average but occasional ones (or `VACUUM`) pay a merge cost.
- Big indexes; use `jsonb_path_ops` or targeted expression indexes when you can.
- Returns candidates that need **recheck** against the heap (`Recheck Cond`).
- Full-text: `create index on articles using gin (to_tsvector('english', body))`.
- `btree_gin` extension lets GIN index plain scalar types in multi-column indexes.

## 10. GiST: Ranges, Geometry and Exclusion Constraints

GiST (Generalized Search Tree) is a framework for tree indexes over data where "overlaps", "contains", "nearest" make sense: ranges, geometric types, `ltree`, full-text (older), PostGIS geometries, and `pg_trgm` as an alternative to GIN.

Nearest-neighbor search on points:

```sql
create table places (id serial primary key, loc point);
create index places_gist on places using gist (loc);
select id from places order by loc <-> point '(50,50)' limit 3;
```

```
 Limit (actual rows=3.00 loops=1)
   ->  Index Scan using places_gist on places (actual rows=3.00 loops=1)
         Order By: (loc <-> '(50,50)'::point)
```

The `<->` distance operator drives an index-ordered scan: "k nearest neighbors" without sorting the table.

### Exclusion constraints: no overlapping bookings

A unique constraint says "no equal"; an exclusion constraint says "no two rows conflict under these operators". Needs a GiST index. `btree_gist` allows mixing `=` on scalar columns with `&&` on ranges.

```sql
create extension btree_gist;
create table bookings (
  id     serial primary key,
  room   int not null,
  during tstzrange not null,
  exclude using gist (room with =, during with &&)
);
insert into bookings(room, during) values (1, '[2024-06-01 10:00, 2024-06-01 12:00)');
insert into bookings(room, during) values (1, '[2024-06-01 11:00, 2024-06-01 13:00)');
```

```
ERROR:  conflicting key value violates exclusion constraint "bookings_room_during_excl"
DETAIL:  Key (room, during)=(1, ["2024-06-01 11:00:00+05:30","2024-06-01 13:00:00+05:30")) conflicts with existing key (room, during)=(1, ["2024-06-01 10:00:00+05:30","2024-06-01 12:00:00+05:30"))
```

A third insert `[12:00, 13:00)` succeeded, because ranges `[)` that touch but do not overlap are fine. This is the correct, race-free way to prevent double booking: the database enforces it, even for concurrent transactions.

## 11. SP-GiST

SP-GiST (space-partitioned GiST) supports **non-balanced partitioning trees**: radix tries for text, quadtrees and k-d trees for points, and IP ranges. Good when data splits naturally into disjoint regions (phone number prefixes, IP networks, points on a map).

```sql
create index customers_email_spgist on customers using spgist (email);
select pg_size_pretty(pg_relation_size('customers_email_spgist')) as spgist;
```

| spgist  |
|---------|
| 2392 kB |

For text it supports `=`, `<`, `>`, prefix (`^@`) and `LIKE 'abc%'`-style searches without needing special operator classes. Compared to B-tree it rarely wins for ordinary data; consider it for very specific workloads: prefix-heavy text, `inet`, and point data where clustering is highly non-uniform. I created it and checked size only; I did not benchmark it against the alternatives (do so before adopting).

## 12. BRIN: Huge Naturally Ordered Tables

BRIN (Block Range INdex) stores only the **min and max** of a column for each range of table pages (128 pages by default). It is tiny, and works when the column values correlate with physical row order: append-only logs, event tables, time series where `created_at` grows with insertion.

```sql
create table events (id bigint generated always as identity, created_at timestamptz not null, payload text);
insert into events (created_at, payload)
select timestamptz '2024-01-01' + (g || ' seconds')::interval, 'x' from generate_series(1, 2000000) g;
create index events_btree on events (created_at);
create index events_brin on events using brin (created_at);
select pg_size_pretty(pg_relation_size('events_btree')) as btree,
       pg_size_pretty(pg_relation_size('events_brin')) as brin,
       pg_size_pretty(pg_relation_size('events')) as tbl;
```

| btree | brin  | tbl    |
|-------|-------|--------|
| 43 MB | 24 kB | 100 MB |

The BRIN index is about 1,800 times smaller. Query with only the BRIN index present:

```sql
select count(*) from events where created_at >= '2024-01-10' and created_at < '2024-01-10 01:00';
```

```
 Aggregate (actual rows=1.00 loops=1)
   Buffers: shared hit=133
   ->  Bitmap Heap Scan on events (actual rows=3600.00 loops=1)
         Rows Removed by Index Recheck: 16496
         Heap Blocks: lossy=128
         ->  Bitmap Index Scan on events_brin (actual rows=1280.00 loops=1)
               Buffers: shared hit=5
```

It read 133 buffers instead of scanning the table (12,800 pages), at the cost of rechecking some extra rows (`Rows Removed by Index Recheck`, `lossy`). It is lossy: it narrows to block ranges, not rows.

Use BRIN when: table is very large, data is inserted roughly in order of the indexed column, queries read ranges, and you can accept less precision. Do not use it for randomly distributed values (min/max of every range would span everything). Check physical correlation: `select correlation from pg_stats where tablename = 'events' and attname = 'created_at'` should be close to 1 or -1. Tune with `with (pages_per_range = 32)`. PostgreSQL 14+ also has `brin ... minmax_multi_ops` and `bloom` operator classes for less ordered data.

## 13. When Indexes Are NOT Used

Understanding why the planner ignores an index is more valuable than memorizing index types. Always confirm with `EXPLAIN`.

### 1. A function or cast is applied to the indexed column

```sql
select * from orders where created_at::date = '2024-06-01';          -- Seq Scan
select * from orders where customer_id::text = '777';                 -- Seq Scan
select * from orders where customer_id + 0 = 777;                     -- Seq Scan
```

All three produced `Parallel Seq Scan on orders ... Rows Removed by Filter: ~150000` in the scratch run. Rewrite so the **column stands alone**:

```sql
select * from orders where created_at >= '2024-06-01' and created_at < '2024-06-02';
select * from orders where customer_id = 777;
```

This is the **sargable** (search-argument-able) rule. Alternative: an expression index matching the expression (section 6).

### 2. Leading wildcard in LIKE

`name like '%777'` produced `Seq Scan on customers` (`Rows Removed by Filter: 49955`). Use a trigram GIN index (section 9).

### 3. Wrong prefix of a composite index

Before PostgreSQL 18 an index on `(status, created_at)` could not efficiently serve `where created_at ...` alone. PostgreSQL 18's skip scan helps when `status` has few distinct values (section 3); for a high-cardinality leading column the index remains unusable for the second column.

### 4. Low selectivity: the planner correctly prefers a seq scan

If a condition returns a large fraction of the table, reading the index and then jumping to random heap pages costs more than one sequential pass.

```sql
select * from orders where status in ('paid','shipped','pending','cancelled');   -- all 300,005 rows
```

```
 Seq Scan on orders (actual rows=300005.00 loops=1)
   Filter: (status = ANY ('{paid,shipped,pending,cancelled}'::text[]))
```

Forcing the index with `set enable_seqscan = off` gave a Bitmap Heap Scan that returned the same rows; it is only useful as a diagnostic. Rule of thumb: an index helps when the query touches a small fraction of rows (roughly under 5 to 10 percent, depending on correlation and hardware). Selecting 100,250 of 300,005 `paid` orders (33 percent) still used a bitmap scan in my run, so there is no exact threshold; compare the actual plans.

### 5. Small tables

A table that fits in a few pages is faster to scan than to index. The 5-row sample `customers` table in note 00 always uses a seq scan, and that is right.

### 6. Stale or missing statistics

After a bulk load, run `ANALYZE`. Wrong row estimates lead to wrong plan choices (note 10).

### 7. Type mismatch

Comparing a column to a value of a different type can force a cast on the column side. `integer` vs `bigint` is fine; `text` column vs `numeric` parameter is a cast of the column and prevents index use. Make the driver send parameters with the correct type (for example in node-postgres pass a number, not `'777'::text` for an `int` column when your ORM casts the column).

### 8. `OR` across different columns, `NOT`, `<>`

```sql
select * from orders where customer_id = 777 or status = 'zzz';
```

Used a `BitmapOr` of two index scans (OK when both sides are indexed and selective). `where customer_id <> 777` cannot use the index meaningfully (returns almost everything).

### 9. Different collation, operator class, or opclass mismatch

A B-tree built with `text_pattern_ops` is used for `LIKE 'x%'` but not for ordinary `=` comparisons as well as the default opclass would be in a non-C collation, and vice versa.

### 10. The index is invalid or the planner thinks a seq scan is cheaper

Check `indisvalid` (section 14). Tune `random_page_cost` (default 4.0; on SSDs 1.1 is commonly used) so index scans are not overpenalized.

Debug checklist: `EXPLAIN (ANALYZE, BUFFERS)`; compare estimated vs actual rows; check the exact predicate shape; check the column type; run `ANALYZE`; test with `set enable_seqscan = off` to see whether the index *could* be used and what it costs.

## 14. Creating Indexes in Production: CONCURRENTLY

A plain `CREATE INDEX` takes a `SHARE` lock that **blocks all writes** (`INSERT`, `UPDATE`, `DELETE`) on the table for the entire build. Reads still work. On a large busy table that is an outage.

```sql
create index concurrently orders_total_idx on orders (total);
```

`CONCURRENTLY` builds without blocking writes, at the price of:

- Two table scans and waiting for existing transactions, so it takes longer (often 2 to 3 times).
- It cannot run inside a transaction block (migration tools need a "no transaction" option: Flyway `executeInTransaction=false`, Rails `disable_ddl_transaction!`, Prisma needs raw SQL in a migration marked accordingly, Alembic `autocommit_block()`).
- If it fails, it leaves an **INVALID index** behind that still slows writes. Demonstration:

```sql
create table dup (id int, v int);
insert into dup values (1, 1), (2, 1);
create unique index concurrently dup_v_uq on dup (v);
```

```
ERROR:  could not create unique index "dup_v_uq"
DETAIL:  Key (v)=(1) is duplicated.
```

```sql
select indexrelid::regclass, indisvalid from pg_index where indrelid = 'dup'::regclass;
```

| indexrelid | indisvalid |
|------------|------------|
| dup_v_uq   | f          |

`\d dup` shows `"dup_v_uq" UNIQUE, btree (v) INVALID`. Drop it (`drop index dup_v_uq;` or `drop index concurrently`) and retry.

Related commands:

- `DROP INDEX CONCURRENTLY` avoids blocking queries while dropping.
- `REINDEX INDEX CONCURRENTLY name` rebuilds without long locks (PostgreSQL 12+).
- Adding a unique/primary key constraint without a long lock: build a unique index concurrently, then `alter table ... add constraint ... unique using index idx_name`.
- Set `lock_timeout` for the short lock steps so they fail fast instead of queuing behind long transactions.
- Monitor progress in `pg_stat_progress_create_index`.

## 15. Index Bloat and Maintenance

PostgreSQL's MVCC (note 11) never overwrites rows. An `UPDATE` writes a new row version; a `DELETE` leaves a dead one. Index entries for dead rows are cleaned by `VACUUM`, but **pages that become mostly empty are not always returned to the OS or reused efficiently**. Heavy update/delete workloads cause **bloat**: indexes larger than needed, with more pages to read.

Verified experiment:

```sql
create table bl (id int primary key, v text);
insert into bl select g, md5(g::text) from generate_series(1, 200000) g;
-- table 13 MB, bl_pkey 4408 kB
delete from bl where id % 2 = 0;      -- delete half the rows
vacuum bl;
-- table 13 MB, bl_pkey 4408 kB  (unchanged: space reusable, not shrunk)
update bl set v = 'x' where id < 50000;
reindex index concurrently bl_pkey;
select pg_size_pretty(pg_relation_size('bl_pkey'));
```

| i_after_reindex |
|-----------------|
| 2208 kB         |

After `VACUUM` the sizes did not shrink, because vacuum marks space as reusable but rarely truncates. A `REINDEX` rebuilt the index to half the size, since half the keys were gone.

What to do:

- Let **autovacuum** run and keep it healthy (tune per table: `alter table orders set (autovacuum_vacuum_scale_factor = 0.02)`).
- Avoid long-running transactions, which stop vacuum from removing dead rows.
- Use `HOT` updates: updates that do not touch indexed columns and have room in the same page (`fillfactor` 90 or lower on hot-update tables) avoid index writes entirely. This is a reason not to index frequently updated columns (for example `updated_at`, counters) unless needed.
- Rebuild bloated indexes with `REINDEX CONCURRENTLY` on a schedule or by threshold. The `pgstattuple` extension (`pgstatindex('index')`, look at `avg_leaf_density`) and `pg_stat_user_tables.n_dead_tup` help measure.
- `VACUUM FULL` rewrites the whole table with an exclusive lock; avoid in production, use `pg_repack` instead.
- Monotonic keys (identity, UUID v7, timestamps) keep B-tree pages full; random UUID v4 keys fragment (note 08).

## 16. Finding Unused and Missing Indexes: pg_stat_user_indexes

`pg_stat_user_indexes` records usage since the last statistics reset. After my scratch workload:

```sql
select relname, indexrelname, idx_scan, idx_tup_read,
       pg_size_pretty(pg_relation_size(indexrelid)) as size
from pg_stat_user_indexes
where relname in ('orders', 'customers')
order by relname, indexrelname;
```

| relname   | indexrelname               | idx_scan | idx_tup_read | size    |
|-----------|----------------------------|----------|--------------|---------|
| customers | customers_email_hash       | 0        | 0            | 2064 kB |
| customers | customers_email_key        | 3        | 3            | 3464 kB |
| customers | customers_email_spgist     | 0        | 0            | 2392 kB |
| customers | customers_name_trgm        | 1        | 95           | 1208 kB |
| orders    | orders_customer_id_idx     | 1        | 5            | 3240 kB |
| orders    | orders_status_created_idx  | 11       | 101674       | 9704 kB |

(Some rows omitted.) `idx_scan = 0` means the index was never used since the stats were reset: the hash and SP-GiST indexes were created for demonstration and never needed. Unused indexes cost writes, disk and vacuum time.

Safe cleanup procedure:

1. Look at a full business cycle of stats (a month, including month-end jobs); restarts after crash reset stats, and statistics reset also happens on `pg_stat_reset()`.
2. Exclude indexes that back constraints (`indisunique`, primary keys) since they are enforced even if never scanned.
3. Check replicas separately: stats are per server and reads may go to a replica.
4. Drop with `drop index concurrently`. Keep the definition (`select indexdef from pg_indexes where indexname = ...`) in the migration to recreate.

Useful queries:

```sql
-- table scan pressure: tables with many seq scans and big size are candidates for new indexes
select relname, seq_scan, seq_tup_read, idx_scan, n_live_tup
from pg_stat_user_tables order by seq_tup_read desc limit 10;

-- duplicate or redundant indexes, by definition text
select indexrelid::regclass, indrelid::regclass, indkey from pg_index where indisvalid order by indrelid;

-- size of every index on a table
select indexrelid::regclass, pg_size_pretty(pg_relation_size(indexrelid)) from pg_index where indrelid = 'orders'::regclass;
```

To discover missing indexes use `pg_stat_statements` to find slow, frequent queries, then `EXPLAIN` them (note 10). Also check foreign keys without indexes on the referencing column.

## 17. A Practical Indexing Strategy

1. Start with primary keys and unique constraints.
2. Index every foreign key column used in joins or cascades (`orders(customer_id)`, `order_items(order_id)`).
3. Add composite indexes for your top queries: equality columns first, then range/sort column; add `INCLUDE` for hot read-only projections.
4. Use partial indexes for queue-like tables and soft deletes.
5. Use GIN for `jsonb`, arrays, full-text and trigram search; GiST for ranges and exclusion constraints; BRIN for huge append-only time series.
6. Always verify with `EXPLAIN (ANALYZE, BUFFERS)` on realistic data volumes. An index that wins on 100 rows can lose on 100 million, and the reverse.
7. In migrations use `CREATE INDEX CONCURRENTLY` and validate `indisvalid`.
8. Periodically review `pg_stat_user_indexes` and index sizes; drop what is unused.
9. Remember the write cost: each extra index slows `INSERT` and non-HOT `UPDATE`. A table with 15 indexes is a smell.
10. Prefer fixing the query (sargable predicates, `LIMIT`, keyset pagination) over adding indexes.

Full-stack tip: when an endpoint is slow, copy the exact SQL (from ORM logs or `pg_stat_statements`), run `EXPLAIN (ANALYZE, BUFFERS)` against production-sized data, and look for `Seq Scan` with a big `Rows Removed by Filter`. That single check explains most "the page got slow" tickets.

## Quick Cheat Sheet

| Need | Index |
|------|-------|
| Equality, range, sort, prefix | B-tree (default) |
| `LIKE 'abc%'` in non-C collation | B-tree with `text_pattern_ops` |
| `LIKE '%abc%'`, `ILIKE`, fuzzy | GIN with `gin_trgm_ops` |
| `jsonb @>` containment | GIN (`jsonb_path_ops` if only `@>`) |
| One JSON key `=` / range | B-tree on `((data->>'key'))` |
| Array `@>`, `&&` | GIN |
| Full-text | GIN on `tsvector` |
| Overlap, nearest, no-double-booking | GiST (+ `EXCLUDE`) |
| Prefix trees, IP ranges, points | SP-GiST |
| Huge, time-ordered append-only | BRIN |
| Equality on long keys only | Hash |
| Function in WHERE | expression index |
| Subset of rows | partial index |
| Avoid heap access | `INCLUDE` + vacuumed table (index-only scan) |
| Build without blocking writes | `CREATE INDEX CONCURRENTLY` |
| Rebuild bloated index | `REINDEX INDEX CONCURRENTLY` |
| Find unused | `pg_stat_user_indexes` where `idx_scan = 0` |
| Check invalid | `select indisvalid from pg_index` |

| Index not used because | Fix |
|------------------------|-----|
| function/cast on column | rewrite as range or add expression index |
| leading `%` | trigram GIN |
| low selectivity | accept seq scan; maybe partial index |
| stats stale | `ANALYZE` |
| composite order wrong | reorder, or rely on PG 18 skip scan if low cardinality |
| type mismatch | pass correct parameter type |

## Practice Questions

**Question 1.** You run `select * from orders where created_at::date = '2024-06-01'` and it scans the whole table although `created_at` is indexed. Why, and how do you fix it?

<details>
<summary>Answer</summary>

The cast wraps the indexed column, so the B-tree on `created_at` cannot be searched (the predicate is not sargable). The scratch run showed `Parallel Seq Scan ... Rows Removed by Filter: 149787` per worker. Rewrite as a range on the bare column: `created_at >= '2024-06-01' and created_at < '2024-06-02'` (mind the time zone), which uses the index. Alternatively create an expression index matching the expression, but `timestamptz::date` is not immutable, so you would have to use `(created_at at time zone 'UTC')::date`.

</details>

**Question 2.** Which composite index is better for `where status = 'paid' and created_at >= '2024-06-01' order by created_at`: `(status, created_at)` or `(created_at, status)`? Why?

<details>
<summary>Answer</summary>

`(status, created_at)`. Equality columns come first and the range/sort column last, so matching entries form one contiguous, already sorted run, with no extra sort. With `(created_at, status)` the index must scan every entry in the date range and filter by status, and the sort order is not by `created_at` within one status.

</details>

**Question 3.** What does `Heap Fetches: 0` mean in an `Index Only Scan` and what makes it non-zero?

<details>
<summary>Answer</summary>

It means PostgreSQL answered the query from the index alone, never visiting table pages, because all needed pages are marked all-visible in the visibility map. Rows modified since the last `VACUUM` live on pages that are not all-visible, forcing heap fetches to check row visibility. A high count means the index-only scan gives little benefit; vacuum more aggressively on that table.

</details>

**Question 4.** When would you choose a partial index, and what condition must the query satisfy to use it?

<details>
<summary>Answer</summary>

When a small, well-defined subset of rows is queried much more than the rest (pending jobs, active users, non-null values) or when uniqueness should apply only to part of the data (live rows). In the run, a partial index on pending orders was 1112 kB versus 9704 kB for the full composite index. The query's `WHERE` must imply the index predicate, for example repeating `status = 'pending'` as a constant; a bind parameter that the planner cannot prove equals `'pending'` may not match.

</details>

**Question 5.** Compare B-tree, GIN and BRIN for a 2 billion row append-only `events(created_at, ...)` table queried by time ranges.

<details>
<summary>Answer</summary>

B-tree gives exact, fast range scans but is huge (43 MB versus 100 MB table in the 2M-row test, so tens of GB at 2 billion rows) and costs on every insert. GIN is for containment of multiple values (arrays, jsonb, text) and does not fit scalar time ranges. BRIN stores min/max per block range and was 24 kB for the same 2M rows; since `created_at` correlates with physical order, it narrows queries to a few block ranges (133 buffers read in the test) with a recheck. Choose BRIN, possibly combined with partitioning by time, and verify `correlation` in `pg_stats`.

</details>

**Question 6.** Why is `create index orders_idx on orders (customer_id)` dangerous on a busy production table and what is the safe form?

<details>
<summary>Answer</summary>

A plain `CREATE INDEX` holds a lock that blocks all writes for the duration of the build, causing request queueing or timeouts. Use `CREATE INDEX CONCURRENTLY`, which does not block writes but takes longer, cannot run inside a transaction, and can leave an invalid index if it fails. Afterwards check `select indisvalid from pg_index where indexrelid = 'orders_idx'::regclass`, drop and retry if false. Set `lock_timeout` on any DDL that needs brief locks.

</details>

**Question 7.** After `DELETE`ing half of a table and running `VACUUM`, the index is still the same size. Is this a bug? How do you reclaim space?

<details>
<summary>Answer</summary>

No. `VACUUM` removes dead entries and marks the space reusable for future inserts, but it generally does not shrink the index or table files. In the test, `bl_pkey` stayed at 4408 kB after vacuum and shrank to 2208 kB after `REINDEX INDEX CONCURRENTLY`. For the table, use `pg_repack` or `VACUUM FULL` (exclusive lock) in a maintenance window. Prevent bloat by avoiding long transactions, tuning autovacuum and using HOT updates.

</details>

**Question 8.** Your `jsonb` column `data` is queried with `data @> '{"type":"a"}'` and with `data ? 'discount'`. Which GIN operator class do you pick?

<details>
<summary>Answer</summary>

The default `jsonb_ops`, because `jsonb_path_ops` does not support the key-existence operators (`?`, `?|`, `?&`). `jsonb_path_ops` is smaller (5784 kB versus 6264 kB in the test) and faster for pure containment (`@>`), so choose it if you never use `?`. For one very hot key, a B-tree expression index on `(data->>'type')` is smaller and also supports ranges and sorting.

</details>

**Question 9.** How do you guarantee, at the database level, that no two bookings for the same room overlap?

<details>
<summary>Answer</summary>

Use an exclusion constraint with a GiST index: `exclude using gist (room with =, during with &&)`, with `btree_gist` installed so the scalar `=` can participate. In the test, inserting an overlapping booking for room 1 failed with `conflicting key value violates exclusion constraint`, while an adjacent non-overlapping `[12:00, 13:00)` range was accepted. It is safe under concurrency, unlike an application-level "check then insert".

</details>

**Question 10.** An index shows `idx_scan = 0` in `pg_stat_user_indexes`. List what you check before dropping it.

<details>
<summary>Answer</summary>

Confirm the statistics window covers a full business cycle (stats reset on `pg_stat_reset()` and are lost after crash recovery), that the index does not back a primary key, unique or exclusion constraint, whether read replicas use it (stats are per server), and whether rare jobs (month-end reports) need it. Save its definition from `pg_indexes`, then `drop index concurrently` and watch query latency. Unused indexes cost disk, memory and write throughput.

</details>
