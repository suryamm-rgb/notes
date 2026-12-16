# Query Planning and Optimization in PostgreSQL

### Concepts explained step by step, from the basics to advanced

---

Every SQL statement goes through a **planner** that picks how to execute it. Learning to read its plan is the single most useful performance skill. This note covers `EXPLAIN`, scan and join strategies, statistics, pagination, the N+1 problem, rewriting slow queries and the tools (`pg_stat_statements`, `auto_explain`) that find slow queries in production.

How the examples were produced: PostgreSQL 18.4 scratch database with the sample schema (`customers`, `products`, `orders`, `order_items`) loaded with 50,005 customers, 300,005 orders and 900,007 order items, then `VACUUM ANALYZE`, plus indexes on `orders(customer_id)`, `order_items(order_id)` and `order_items(product_id)`. Plans and row counts are real output. **Execution times and costs vary by machine, cache state and parallelism; treat them as illustrations of relative differences, not benchmarks.** Where I quote milliseconds, they were measured once on an Apple Silicon laptop. Some plans were trimmed (lines removed) for readability.

## Table of Contents

1. [How PostgreSQL Executes a Query](#1-how-postgresql-executes-a-query)
2. [EXPLAIN Basics: Reading a Plan](#2-explain-basics-reading-a-plan)
3. [EXPLAIN ANALYZE and BUFFERS](#3-explain-analyze-and-buffers)
4. [Scan Types: Sequential, Index, Index-Only and Bitmap](#4-scan-types-sequential-index-index-only-and-bitmap)
5. [Join Algorithms: Nested Loop, Hash and Merge](#5-join-algorithms-nested-loop-hash-and-merge)
6. [Sorting, Aggregation and work_mem](#6-sorting-aggregation-and-work_mem)
7. [Statistics and ANALYZE](#7-statistics-and-analyze)
8. [The Cost Model](#8-the-cost-model)
9. [Pagination: OFFSET vs Keyset](#9-pagination-offset-vs-keyset)
10. [The N+1 Query Problem](#10-the-n1-query-problem)
11. [Rewriting Slow Queries](#11-rewriting-slow-queries)
12. [Finding Slow Queries: pg_stat_statements](#12-finding-slow-queries-pg_stat_statements)
13. [auto_explain](#13-auto_explain)
14. [A Repeatable Tuning Workflow](#14-a-repeatable-tuning-workflow)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. How PostgreSQL Executes a Query

Stages of a statement:

1. **Parse**: text to a syntax tree; errors like `syntax error at or near` come from here.
2. **Rewrite**: views are expanded into their definitions, rules applied.
3. **Plan/optimize**: the planner enumerates ways to scan tables, join them in different orders and aggregate, estimates a cost for each using statistics, and picks the cheapest.
4. **Execute**: the executor runs the plan tree; each node pulls rows from its children.

SQL is declarative: you say *what* you want, the planner decides *how*. The same query can be fast or slow depending on indexes, statistics and data distribution, so plans must be read against realistic data.

A plan is a tree. Leaves read tables (scan nodes); inner nodes join, sort, aggregate or limit. Data flows **upward**. When reading indented text, the most-indented nodes run first.

## 2. EXPLAIN Basics: Reading a Plan

`EXPLAIN` shows the plan **without executing** the query.

```sql
explain select * from orders where id = 5;
```

```
 Index Scan using orders_pkey on orders  (cost=0.42..8.44 rows=1 width=37)
   Index Cond: (id = 5)
```

How to read `(cost=0.42..8.44 rows=1 width=37)`:

| Part | Meaning |
|------|---------|
| `cost=0.42` | estimated **startup cost**: work before the first row can be returned |
| `..8.44` | estimated **total cost** to return all rows |
| `rows=1` | estimated number of rows this node outputs |
| `width=37` | estimated average row size in bytes |

Costs are in arbitrary planner units, not milliseconds (section 8). Compare costs only inside the same server and settings.

Useful options:

| Option | Effect |
|--------|--------|
| `ANALYZE` | **executes** the query and adds actual rows, loops, timing |
| `BUFFERS` | shows pages hit in cache, read from disk, dirtied |
| `VERBOSE` | output columns, schema-qualified names |
| `SETTINGS` | lists non-default planner settings that affected the plan |
| `WAL` | WAL volume generated (for writes) |
| `FORMAT JSON` | machine-readable; paste into visualizers (explain.dalibo.com, pev2) |
| `COSTS OFF`, `TIMING OFF`, `SUMMARY OFF` | shorter, more stable output for notes and tests |

In PostgreSQL 18, `BUFFERS` is on automatically with `ANALYZE`, and output includes `Index Searches` per index scan.

**Warning:** `EXPLAIN ANALYZE` really runs the statement. For `INSERT`, `UPDATE`, `DELETE`, wrap it in a transaction and roll back:

```sql
begin;
explain (analyze, buffers) update orders set status = 'paid' where customer_id = 777;
rollback;
```

## 3. EXPLAIN ANALYZE and BUFFERS

```sql
explain (analyze, buffers) select * from orders where customer_id = 777;
```

```
 Bitmap Heap Scan on orders  (cost=4.48..31.47 rows=7 width=37) (actual rows=5.00 loops=1)
   Recheck Cond: (customer_id = 777)
   Heap Blocks: exact=5
   Buffers: shared hit=11
   ->  Bitmap Index Scan on orders_customer_id_idx  (cost=0.00..4.48 rows=7 width=0) (actual rows=5.00 loops=1)
         Index Cond: (customer_id = 777)
         Index Searches: 1
         Buffers: shared hit=6
 Planning Time: 0.065 ms
 Execution Time: 0.142 ms
```

(Times vary on every run.) What to look at:

1. **Estimated vs actual rows** (`rows=7` vs `actual rows=5.00`). Close is good. Off by 10x or more means bad statistics and likely a poor plan.
2. **loops**: a node under a nested loop runs once per outer row. The shown `actual` values are **per loop averages**; multiply by `loops` for totals. `rows=3.00 loops=19999` means about 60,000 rows.
3. **Buffers**: `shared hit` = pages found in `shared_buffers`; `shared read` = pages fetched from the OS/disk; `dirtied`/`written` for writes. `temp read/written` indicates spills to disk (sorts, hashes over `work_mem`). Pages touched is a more stable measure than time.
4. **Rows Removed by Filter**: a filter that discards most rows read means an index could help.
5. **Time**: with `TIMING`, `actual time=a..b` is startup..total in ms *per loop*. The top node's total is the runtime; child time is included in the parent's time.
6. **Planning Time vs Execution Time**: planning may dominate for trivial queries or huge joins; prepared statements amortize it.

Run it twice: the first run may show `read` (cold cache); the second `hit` (warm). Decide whether you are tuning the cold or hot case.

## 4. Scan Types: Sequential, Index, Index-Only and Bitmap

### Sequential scan

Reads the whole table front to back. Cheap per page (sequential I/O), the right choice when you need a large part of the table or the table is small.

```
 Parallel Seq Scan on orders (actual rows=2.50 loops=2)
   Filter: (customer_id = 777)
   Rows Removed by Filter: 150000
   Buffers: shared hit=2556
```

That is the plan *before* `orders_customer_id_idx` existed: 2,556 pages to return 5 rows. "Parallel" means worker processes split the pages (note the `Gather` node above it, and `loops=2` meaning leader plus one worker).

### Index scan

Walks the index, then fetches each matching heap row (random I/O). Best for a handful of rows or when rows come out already sorted (`ORDER BY ... LIMIT`).

```
 Index Scan using orders_pkey on orders (cost=0.42..8.44 rows=1 width=37)
   Index Cond: (id = 5)
```

### Index-only scan

Answers entirely from the index if all columns needed are in it and the visibility map says pages are all-visible. Look for `Heap Fetches: 0` (see note 09).

```
 Index Only Scan using orders_pkey on orders o (actual rows=19999.00 loops=1)
   Index Cond: (id < 20000)
   Heap Fetches: 0
```

### Bitmap scan

Two steps: a `Bitmap Index Scan` collects matching row locations into a bitmap in physical order, then a `Bitmap Heap Scan` reads the heap pages in order, each at most once. It is the middle ground between index scan (few rows) and seq scan (many rows), and it can combine several indexes (`BitmapAnd`, `BitmapOr`).

```
 Bitmap Heap Scan on orders (actual rows=5.00 loops=1)
   Recheck Cond: (customer_id = 777)
   Heap Blocks: exact=5
   ->  Bitmap Index Scan on orders_customer_id_idx
```

`Heap Blocks: lossy=...` means the bitmap exceeded `work_mem` and tracks pages, not rows; rows are then rechecked.

How the planner chooses, roughly: the fewer rows it expects (the lower the selectivity fraction), the more likely it uses an index scan, then bitmap, then seq scan. High physical correlation between the index order and table order makes plain index scans cheaper.

## 5. Join Algorithms: Nested Loop, Hash and Merge

All three produce the same result; the planner picks by estimated cost. I forced each one with `enable_*` settings on the same query to compare:

```sql
select o.id, oi.id from orders o join order_items oi on oi.order_id = o.id where o.id < 20000;
```

### Hash join

```
 Hash Join  (cost=817.30..19680.92 rows=59687 width=16) (actual rows=59989.00 loops=1)
   Hash Cond: (oi.order_id = o.id)
   ->  Seq Scan on order_items oi  (actual rows=900007.00 loops=1)
   ->  Hash  (actual rows=19999.00 loops=1)
         Buckets: 32768  Batches: 1  Memory Usage: 1038kB
         ->  Index Only Scan using orders_pkey on orders o  (actual rows=19999.00 loops=1)
```

Builds an in-memory hash table from the smaller input (`Hash` node), then streams the other input and probes it. Supports only equality conditions. Excellent for large unsorted inputs. `Batches: 1` is good; more than 1 means the hash table spilled to disk because of `work_mem`.

### Nested loop

```
 Nested Loop  (actual rows=59989.00 loops=1)  -- with hash/merge disabled
   ->  Parallel Bitmap Heap Scan on orders o  (...)
   ->  Index Scan using order_items_order_id_idx on order_items oi  (actual rows=3.00 loops=19999)
         Index Cond: (order_id = o.id)
```

For each outer row, probe the inner side (ideally via an index). Cost is roughly `outer_rows x inner_lookup_cost`. Best when the outer side is small and the inner has an index. Supports any join condition. A nested loop over two big inputs without an index is the classic disaster (`loops=100000` on a seq scan).

A natural nested loop from my run: `select c.name, o.id from customers c join orders o on o.customer_id = c.id where o.status = 'paid' and o.created_at >= '2024-06-01' and o.created_at < '2024-06-03'` found 299 orders and probed `customers_pkey` once per order (`Index Scan using customers_pkey on customers c (actual rows=1.00 loops=299)`, `Index Searches: 299`). That is exactly the nested-loop sweet spot: few outer rows, indexed inner side.

### Merge join

```
 Merge Join  (cost=0.85..51583.94 rows=59687 width=16) (actual rows=59989.00 loops=1)
   Merge Cond: (o.id = oi.order_id)
   ->  Index Only Scan using orders_pkey on orders o
   ->  Index Scan using order_items_order_id_idx on order_items oi
```

Walks two inputs **sorted on the join key** in lockstep. Good when both sides are already sorted (indexes) or large, and for `FULL JOIN`. The planner added no sort here because both indexes provide order.

For this query the planner's own estimated costs were: hash join 19,680; merge join 51,583; forced nested loop 37,885. The planner picked the hash join (cost 19,680) which matches its estimate. I did not time them separately; use `EXPLAIN ANALYZE` on your own data.

| Algorithm | Best when | Needs | Weakness |
|-----------|-----------|-------|----------|
| Nested loop | small outer, indexed inner, or non-equality joins | index on inner join column | blows up when outer estimate is wrong |
| Hash join | medium or large, unsorted, equality | memory (`work_mem` per hash) | spills to disk if too big |
| Merge join | both inputs sorted or huge | sorted inputs (index or sort) | sort cost if no index |

Join order matters too: the planner reorders inner joins freely (up to `join_collapse_limit`, default 8). Outer joins constrain reordering.

## 6. Sorting, Aggregation and work_mem

Sort node details:

```
 Sort Method: top-N heapsort  Memory: 25kB       -- ORDER BY ... LIMIT: keeps only N rows
 Sort Method: quicksort  Memory: 25kB            -- fits in work_mem
 Sort Method: external merge  Disk: 7976kB       -- spilled to temp files
```

Real spill example: with `set work_mem = '64kB'`:

```sql
select * from orders order by total desc limit 100000;
```

```
 Sort Key: total DESC
 Sort Method: external merge  Disk: 7976kB
 Worker 0:  Sort Method: external merge  Disk: 7232kB
```

At the default `work_mem = 4MB` the planner would handle more in memory. `work_mem` is **per sort/hash node per query**, so a query with several nodes, run by many connections and parallel workers, can multiply it. Raise it per session or per transaction for analytic jobs (`set local work_mem = '256MB'`), not globally to a huge value.

Aggregation strategies:

- `HashAggregate`: groups via hash table; no sort needed.
- `GroupAggregate`: needs sorted input (can use an index); streams groups.
- Parallel plans show `Partial` and `Finalize` stages joined by `Gather` or `Gather Merge`:

```
 Finalize GroupAggregate  (actual rows=6.00 loops=1)
   Group Key: c.country
   ->  Gather Merge
         ->  Sort ... Sort Key: c.country
               ->  Partial HashAggregate
                     ->  Hash Join
                           Hash Cond: (o.customer_id = c.id)
                           ->  Parallel Seq Scan on orders o
                           ->  Hash -> Seq Scan on customers c
```

This is `select c.country, count(*), sum(o.total) from customers c join orders o on o.customer_id = c.id group by c.country` over all 300k orders: aggregating everything legitimately needs a full scan (about 62 ms in my run).

An index can remove a sort when its order matches `ORDER BY` (see section 9), or enable `Index Only Scan` plus `GroupAggregate`.

## 7. Statistics and ANALYZE

The planner estimates row counts from statistics collected by `ANALYZE` (run automatically by autovacuum) into `pg_statistic`, viewable through `pg_stats`:

```sql
select attname, n_distinct, most_common_vals from pg_stats
where tablename = 'orders' and attname = 'status';
```

| attname | n_distinct | most_common_vals                 |
|---------|------------|----------------------------------|
| status  | 4          | {paid,shipped,cancelled,pending} |

Per column PostgreSQL keeps: fraction of NULLs, `n_distinct`, most common values and their frequencies, a histogram of the rest (100 buckets by default, `default_statistics_target = 100`), and physical `correlation`. Table size comes from `pg_class.reltuples` and `relpages` (for `orders`: 300005 tuples, 2556 pages).

`WHERE status = 'paid'` is estimated from the most-common-value frequency; `created_at between ...` from the histogram.

### Stale statistics

I loaded 100,000 rows with `v = 1`, ran `ANALYZE`, then inserted 100,000 rows with `v = 2` with autovacuum disabled:

```
 Seq Scan on st  (cost=0.00..3382.18 rows=1 width=8) (actual rows=100000.00 loops=1)
   Filter: (v = 2)
```

Estimated `rows=1` versus actual 100,000. After `ANALYZE st`:

```
 Seq Scan on st  (cost=0.00..3385.00 rows=100907 width=8) (actual rows=100000.00 loops=1)
```

Estimate now right. Here the plan shape did not change, but with joins a wrong estimate by a factor of 100,000 could choose a nested loop instead of a hash join. **Always `ANALYZE` after bulk loads and big deletes** (autovacuum analyze triggers after about 10 percent of rows change, controlled by `autovacuum_analyze_scale_factor`).

### Correlated columns and extended statistics

The planner assumes columns are independent and multiplies selectivities. A table `addr(city, zip)` where each `city` determines `zip`:

```sql
explain analyze select * from addr where city = 'city7' and zip = 'zip7';
```

```
 Seq Scan on addr (cost=0.00..2129.00 rows=9 width=15) (actual rows=1000.00 loops=1)
```

Estimated 9 rows (1% x 1% x 100,000) versus 1,000 actual. Tell PostgreSQL about the dependency:

```sql
create statistics addr_cz (dependencies) on city, zip from addr;
analyze addr;
```

```
 Seq Scan on addr (cost=0.00..2129.00 rows=960 width=15) (actual rows=1000.00 loops=1)
```

Estimate improved from 9 to 960. Other kinds: `ndistinct` (for `GROUP BY` of several columns), `mcv` (multi-column most common values), and expression statistics.

Other statistics knobs:

- Raise accuracy for one skewed column: `alter table orders alter column status set statistics 1000; analyze orders;`.
- Bind-parameter plans: prepared statements use custom plans for the first 5 executions, then may switch to a generic plan if its cost is comparable (`plan_cache_mode`).
- Unknown quantities (function results, `jsonb` fields) use default guesses; expression indexes and expression statistics give the planner real numbers.

## 8. The Cost Model

Each plan node's cost is a sum of unit costs, set by these parameters (defaults shown by `show` in my cluster):

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `seq_page_cost` | 1.0 | reading a page sequentially |
| `random_page_cost` | 4.0 | reading a page randomly |
| `cpu_tuple_cost` | 0.01 | processing one row |
| `cpu_index_tuple_cost` | 0.005 | processing one index entry |
| `cpu_operator_cost` | 0.0025 | evaluating one operator or function |
| `effective_cache_size` | 4GB here | planner's guess at OS+DB cache; favors index scans if large |
| `work_mem` | 4MB | memory per sort/hash node |

A sequential scan on `orders` (2,556 pages, 300,005 rows) costs about `2556 x 1.0 + 300005 x 0.01 = 5556.05`, exactly the `cost=0.00..5556.05` visible on the non-parallel `Seq Scan on orders` in the plans. That is how you can check you understand the planner.

Tuning guidance:

- On SSDs set `random_page_cost` to about 1.1 to 1.5, so index scans are chosen more often. The default 4.0 assumes spinning disks.
- Set `effective_cache_size` to roughly 50 to 75 percent of RAM on a dedicated database server.
- Do not "fix" a bad plan by disabling nodes globally. `set enable_seqscan = off` and similar settings are diagnostic tools to test "would an alternative plan be better?" in one session.
- Parallel plans depend on `max_parallel_workers_per_gather` and table size thresholds.
- JIT compilation (`jit = on` by default) can slow short analytic queries; it appears in `EXPLAIN ANALYZE` as a `JIT:` section. Consider `jit = off` for OLTP.

## 9. Pagination: OFFSET vs Keyset

The most common endpoint pattern: list orders newest first. First make the ORDER BY indexable:

```sql
create index orders_created_idx on orders (created_at desc, id desc);
```

Without it the plan was `Parallel Seq Scan` + `Sort Method: top-N heapsort` (reads all 300k rows to return 10).

### OFFSET pagination

```sql
select * from orders order by created_at desc, id desc limit 10 offset 200000;
```

```
 Limit (actual rows=10.00 loops=1)
   Buffers: shared hit=197396 read=3305
   ->  Index Scan using orders_created_idx on orders (actual rows=200010.00 loops=1)
 Execution Time: 282.704 ms
```

The executor walked **200,010 index entries and fetched 200,010 heap rows**, and threw away 200,000. About 200,000 buffers touched. Page 1 is instant, page 20,000 is slow: cost grows linearly with the offset. It also yields duplicates or gaps when rows are inserted while the user pages.

### Keyset (seek) pagination

Remember the last row of the previous page and ask for rows "after" it:

```sql
select * from orders
where (created_at, id) < ('2023-02-01', 0)      -- last seen (created_at, id) from the previous page
order by created_at desc, id desc
limit 10;
```

```
 Limit (actual rows=10.00 loops=1)
   Buffers: shared hit=11 read=2
   ->  Index Scan using orders_created_idx on orders (actual rows=10.00 loops=1)
         Index Cond: (ROW(created_at, id) < ROW('2023-02-01 00:00:00+05:30', 0))
 Execution Time: 0.198 ms
```

13 buffers and about 0.2 ms, regardless of how deep you are (compared with 200,000 buffers and 283 ms for the offset). The row comparison `(created_at, id) < (...)` is index-friendly, and `id` is a tie-breaker to make the order total (many rows can share a timestamp; without a unique tie-breaker rows get skipped or repeated).

Implementation for an API:

```sql
-- first page
select * from orders order by created_at desc, id desc limit 11;      -- fetch limit + 1 to know if there is a next page
-- next page: client sends cursor = base64(created_at, id) of the last item
select * from orders where (created_at, id) < ($1, $2) order by created_at desc, id desc limit 11;
```

Trade-offs: no "jump to page 500", cannot show total pages cheaply, and sorting on a user-chosen column needs a matching index per sort. If you must offer page numbers, cap the offset or accept approximate counts. `select count(*)` on large tables is itself a full scan (an index-only scan helps a little); for display use `reltuples` estimates or cached counters.

## 10. The N+1 Query Problem

N+1 happens when code runs 1 query to fetch a list and then N more queries, one per row (typically from lazy loading in an ORM):

```js
const customers = await db.query('select id from customers limit 5');       // 1 query
for (const c of customers.rows) {
  const orders = await db.query('select * from orders where customer_id = $1', [c.id]);  // N queries
}
```

Each query is fast (about 0.1 ms in the database), but network round trips, parsing, connection pool waits and ORM overhead add up: 100 customers means 101 round trips, 10,000 means 10,001. In `pg_stat_statements` it shows as one normalized statement with a huge `calls` count:

| calls | rows | query                                          |
|-------|------|------------------------------------------------|
| 5     | 24   | `select * from orders where customer_id = $1`  |
| 1     | 24   | `select * from orders where customer_id = any(array[$1 /*, ...*/])` |

(From my run: five separate calls returned 24 rows total; the single `= any(array[...])` returned the same 24 rows in one call.)

Fixes:

```sql
-- 1) batch with ANY (what "eager loading" or DataLoader does):
select * from orders where customer_id = any($1::bigint[]);        -- pass [1,2,3,4,5]

-- 2) join when you need columns from both:
select c.id, c.name, o.id as order_id, o.total
from customers c left join orders o on o.customer_id = c.id
where c.id = any($1);

-- 3) aggregate in SQL instead of the app:
select c.id, count(o.id) as order_count
from customers c left join orders o on o.customer_id = c.id
where c.id <= 1000 group by c.id;

-- 4) JSON aggregation to return nested data in one query:
select c.id, c.name, coalesce(jsonb_agg(jsonb_build_object('id', o.id, 'total', o.total)) filter (where o.id is not null), '[]') as orders
from customers c left join orders o on o.customer_id = c.id
where c.id = any($1) group by c.id;
```

ORM equivalents: Prisma `include`, TypeORM `relations`/`leftJoinAndSelect`, Sequelize `include` / `separate`, Django `select_related` / `prefetch_related`, SQLAlchemy `selectinload` / `joinedload`, Rails `includes`, GraphQL DataLoader.

Detect it: turn on query logging in development, look for repeated statements differing only by id, or count queries per request in tests. Not every loop of queries is wrong: a 5-iteration loop is fine; unbounded loops are not.

Note that a correlated subquery in `SELECT` is a *database-side* N+1, but it can still be fast. In my run, a scalar subquery `(select count(*) from orders o where o.customer_id = c.id)` for 1,000 customers took about 1.4 ms using an index-only scan 1,000 times (`loops=1000`), while the equivalent `LEFT JOIN ... GROUP BY` took about 22 ms because the planner chose to scan all 300k orders. The join form is not always faster; it depends on how many outer rows you have. Measure.

## 11. Rewriting Slow Queries

Principles: return fewer rows and columns, avoid work per row that can be done once, keep predicates sargable, and let the planner see joins and anti-joins instead of hiding them.

### 1. NOT IN vs NOT EXISTS vs LEFT JOIN IS NULL

Customers with no orders, all three on 300k orders (counts are 146 in this data):

```sql
select count(*) from customers where id not in (select customer_id from orders);
```

```
 Filter: (NOT (ANY (id = (SubPlan 1).col1)))
 SubPlan 1 -> Seq Scan on orders (actual rows=50073.04 loops=19399)
 Execution Time: 71181.754 ms
```

**About 71 seconds.** The subplan could not be hashed within `work_mem` (it must stay NULL-aware), so it re-scanned the table repeatedly (`loops=19399`).

```sql
select count(*) from customers c where not exists (select 1 from orders o where o.customer_id = c.id);
```

```
 Parallel Hash Right Anti Join  Hash Cond: (o.customer_id = c.id)
 Execution Time: 32.740 ms
```

About 33 ms: the planner turns `NOT EXISTS` into an **anti join**. The `LEFT JOIN ... WHERE o.id IS NULL` form took about 28 ms. Prefer `NOT EXISTS` (also NULL-safe, see note 07). This is the biggest win in the section: a three-orders-of-magnitude difference from rewriting one predicate (times from a single run on this machine).

### 2. Do not wrap columns in functions (sargable)

```sql
where created_at::date = '2024-06-01'             -- seq scan
where created_at >= '2024-06-01' and created_at < '2024-06-02'   -- index range scan
where lower(email) = $1                            -- needs an expression index
where email = $1                                   -- better with citext or normalized storage
```

### 3. `OR` across columns: UNION ALL

```sql
select * from orders where customer_id = 777 or status = 'zzz';       -- BitmapOr: fine here
```

When `OR` spans different tables or a bitmap plan is poor, `union all` of two index-friendly queries is often better (use `union` only if you need de-duplication).

### 4. EXISTS instead of JOIN + DISTINCT

```sql
select distinct c.id, c.name from customers c join orders o on o.customer_id = c.id where o.status = 'paid';
-- better:
select c.id, c.name from customers c where exists (select 1 from orders o where o.customer_id = c.id and o.status = 'paid');
```

The `EXISTS` form stops at the first match per customer and avoids the sort or hash for `DISTINCT`.

### 5. Select only what you need

`select *` defeats index-only scans, transfers wide rows (TOASTed text and JSON) and breaks when columns are added. List columns.

### 6. Aggregate before joining

```sql
-- join 900k items to orders, then aggregate: heavy
select o.customer_id, sum(oi.quantity * oi.unit_price) from orders o join order_items oi on oi.order_id = o.id group by o.customer_id;
-- often cheaper: aggregate items per order first only if you need fewer rows afterward; otherwise let the planner do it
```

Measure both; a `WITH` (CTE) is inlined by default since PostgreSQL 12 unless it is referenced more than once or has side effects (`MATERIALIZED` / `NOT MATERIALIZED` override it).

### 7. Counting

`select count(*) from orders` is a full scan (MVCC means no stored exact count). For approximate UI numbers use `select reltuples::bigint from pg_class where relname = 'orders'`, a cached counter, or `explain`-based estimates. `count(*)` with a selective `WHERE` is fine with an index.

### 8. Batch writes

Insert many rows with one multi-row `INSERT ... VALUES (...), (...)`, `COPY`, or `INSERT ... SELECT unnest($1::int[], $2::text[])`, not thousands of single statements. Use `ON CONFLICT` for upserts. Update in chunks of a few thousand rows to keep transactions short.

### 9. Keep transactions short and use pooling

Many slow endpoints are waiting on locks or pool exhaustion, not on bad plans (note 11). Check `pg_stat_activity` for `wait_event`.

## 12. Finding Slow Queries: pg_stat_statements

`pg_stat_statements` aggregates statistics per **normalized** query (constants replaced by `$1`). It must be preloaded, which needs a restart:

```
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements'
pg_stat_statements.track = all
```

```sql
create extension pg_stat_statements;
select calls,
       round(total_exec_time::numeric, 1) as total_ms,
       round(mean_exec_time::numeric, 3)  as mean_ms,
       rows, shared_blks_hit, shared_blks_read,
       left(query, 60) as query
from pg_stat_statements
order by total_exec_time desc
limit 10;
```

Real output from my run (sorted by total time) listed the slow `NOT IN` query first: `calls 1`, `mean_ms 71183.439`, `shared_blks_hit 8301970` (8.3 million buffers), then the `OFFSET 200000` query at 284.7 ms with 197,529 hits and 3,308 reads, then a small `DO` loop. This is exactly how a hot spot shows up: huge `shared_blks_hit` and total time.

Useful ways to sort:

| Order by | Finds |
|----------|-------|
| `total_exec_time` | queries consuming the most overall database time (start here) |
| `mean_exec_time` | individually slow queries |
| `calls` | chatty code, N+1 candidates |
| `shared_blks_read` | cache-missing queries, I/O heavy |
| `temp_blks_written` | spills: raise `work_mem` or add index |
| `rows / calls` | queries returning too many rows per call |
| `stddev_exec_time` | unstable queries (plan flips, lock waits) |

Other columns: `plans`, `total_plan_time`, `wal_bytes`, `jit_*`. Reset with `pg_stat_statements_reset()` after a deploy to measure fresh. Queries inside functions are tracked with `track = all`. It does not log parameter values; use `auto_explain` or logging for those.

Related settings: `log_min_duration_statement = 500` logs any statement over 500 ms (cheap and effective); `log_lock_waits = on`; `track_io_timing = on` (adds I/O time to `EXPLAIN (BUFFERS)` and statements). Managed services expose the same data (RDS Performance Insights, Cloud SQL Query Insights, Supabase dashboard).

## 13. auto_explain

`auto_explain` logs the actual plan of slow statements, so you can see what happened in production without re-running them (parameter values and the cache state at that moment included).

Enable globally (`shared_preload_libraries = 'auto_explain'`, or `session_preload_libraries`), then:

```
auto_explain.log_min_duration = '500ms'
auto_explain.log_analyze = on          # actual rows/timing (adds overhead; consider sample_rate)
auto_explain.log_buffers = on
auto_explain.log_nested_statements = on   # plans for queries inside functions
auto_explain.sample_rate = 0.1            # explain 10% of qualifying statements
```

I tested it in a session with `load 'auto_explain'` (superuser only) and `auto_explain.log_min_duration = 0`:

```
LOG:  duration: 2.295 ms  plan:
Query Text: select count(*) from orders where customer_id = 777;
Aggregate  (cost=4.56..4.57 rows=1 width=8) (actual time=2.282..2.283 rows=1.00 loops=1)
  Buffers: shared hit=7
  ->  Index Only Scan using orders_customer_id_idx on orders  (cost=0.42..4.55 rows=7 width=0) (actual time=2.259..2.265 rows=5.00 loops=1)
        Index Cond: (customer_id = 777)
        Heap Fetches: 0
        Index Searches: 1
        Buffers: shared hit=7
```

Caveats: `log_analyze` adds timing overhead to every query (use a sample rate on busy systems), a threshold of 0 would flood logs (done here only for the demonstration), and plans are written to the server log, so you need log access. Pair it with `pg_stat_statements`: statements finds *which* query, auto_explain shows *why*.

## 14. A Repeatable Tuning Workflow

1. **Find** the worst offenders: `pg_stat_statements` by total time, `log_min_duration_statement`, APM traces.
2. **Reproduce** with realistic data and parameters (a copy of production data or enough generated rows; small dev data lies).
3. **Run** `EXPLAIN (ANALYZE, BUFFERS)`, twice (cold, warm).
4. **Read** bottom-up: where is most of the time or most buffers? Compare estimated and actual rows at each node. Look for `Seq Scan` with large `Rows Removed by Filter`, nested loops with huge `loops`, sorts to disk, `Heap Fetches` high, `lossy` bitmaps.
5. **Fix** in this order: (a) rewrite the query (sargable predicates, `NOT EXISTS`, keyset pagination, fewer columns); (b) add or adjust an index; (c) refresh statistics or add extended statistics; (d) tune settings (`work_mem`, `random_page_cost`); (e) change the schema (denormalize, partition, precompute); (f) cache or move work out of the request path.
6. **Re-measure** and compare buffers and time; make sure other queries did not regress (check `pg_stat_statements` after deploy).
7. **Guard**: add a regression test or a dashboard alert on query time.

Full-stack tips:

- Fix N+1 and over-fetching in the data layer before touching the database.
- Set a `statement_timeout` for web requests (for example 5 to 15 seconds) so one slow query cannot hold a connection forever.
- Use `EXPLAIN` through the same driver and parameter types as the app; plans with generic prepared statements can differ from plans with literals (`explain (generic_plan) select ... where id = $1` shows the generic plan in PostgreSQL 16+).
- Remember cache: the second run is faster; production may be cold after a restart or failover.

## Quick Cheat Sheet

| Task | Command or rule |
|------|-----------------|
| Show plan only | `EXPLAIN query` |
| Run and measure | `EXPLAIN (ANALYZE, BUFFERS) query` (wrap writes in `BEGIN; ... ROLLBACK;`) |
| Stable short output | `EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) ...` |
| Estimated vs actual rows far apart | `ANALYZE table`, raise statistics target, `CREATE STATISTICS` |
| `Seq Scan` + big `Rows Removed by Filter` | add index, or make predicate sargable |
| Nested loop with huge `loops` | missing index on the inner side or bad estimate |
| `Sort Method: external merge Disk` | raise `work_mem` (per session) or add an index for the order |
| `Heap Fetches` high on index-only | `VACUUM` the table |
| Deep pagination | keyset: `where (created_at, id) < ($1, $2) order by created_at desc, id desc limit N` |
| N+1 | batch with `= any($1)`, join, aggregate, ORM eager loading |
| Anti-join | `NOT EXISTS` (not `NOT IN`) |
| Find hot queries | `pg_stat_statements` ordered by `total_exec_time` |
| See plan of slow production query | `auto_explain` with `log_min_duration` |
| Planner units | `seq_page_cost` 1, `random_page_cost` 4 (use ~1.1 on SSD), `cpu_tuple_cost` 0.01 |
| Seq scan cost formula | `pages x seq_page_cost + rows x cpu_tuple_cost` |
| Diagnostic only | `set enable_seqscan = off` (never in production config) |

## Practice Questions

**Question 1.** In `Index Scan using customers_pkey on customers c (actual rows=1.00 loops=299)` what do `rows` and `loops` tell you, and how many rows were produced in total?

<details>
<summary>Answer</summary>

`actual rows` is the average per loop and `loops` is how many times the node ran (once per outer row of a nested loop). The total is about `1 x 299 = 299` rows. Never compare per-loop `rows` directly with the parent's total without multiplying by `loops`. Also `actual time` is per loop.

</details>

**Question 2.** The planner estimated `rows=1` but the actual was 100,000. Name a cause, the consequence for joins, and two fixes.

<details>
<summary>Answer</summary>

Typical cause: stale statistics (a bulk load or large change after the last `ANALYZE`, as in the `st` table experiment) or correlated columns (independence assumption). A badly low estimate makes the planner choose nested loops with index lookups or an underprovisioned hash that explode at runtime. Fixes: `ANALYZE` the table, raise the statistics target for skewed columns, create extended statistics (`CREATE STATISTICS ... (dependencies)`), or rewrite so the predicate is estimable (expression index or statistics).

</details>

**Question 3.** Why is `OFFSET 200000 LIMIT 10` slow even with a perfect index, and what replaces it?

<details>
<summary>Answer</summary>

The executor still has to walk and discard the first 200,000 rows (200,010 rows read, about 200,000 buffers, 283 ms in the test), so cost grows with the offset. Use keyset pagination: `where (created_at, id) < ($last_created, $last_id) order by created_at desc, id desc limit 10` backed by an index on `(created_at desc, id desc)`. It read 13 buffers (about 0.2 ms) in the same table. The `id` tie-breaker keeps ordering total and stable.

</details>

**Question 4.** Compare nested loop, hash join and merge join: when does the planner prefer each?

<details>
<summary>Answer</summary>

Nested loop: few outer rows and an index on the inner join column, or non-equality conditions. Hash join: equality join on larger unsorted inputs, building a hash table of the smaller side in `work_mem` (watch `Batches`). Merge join: both inputs already sorted on the key (via indexes) or very large, and FULL joins. Planner chooses by estimated cost; you can diagnose by disabling one in a session (`set enable_hashjoin = off`) and comparing.

</details>

**Question 5.** A query `select * from customers where id not in (select customer_id from orders)` takes over a minute. Why, and what is the fix?

<details>
<summary>Answer</summary>

`NOT IN` must handle NULLs (if the subquery yields NULL, no row qualifies), so PostgreSQL cannot convert it to an anti join. When the subplan is not hashable in `work_mem` it rescans the subquery per outer row (`loops=19399` in the test, 71 seconds). Rewrite with `NOT EXISTS (select 1 from orders o where o.customer_id = c.id)`, which becomes a hash anti join (about 33 ms in the test) and has intuitive NULL semantics.

</details>

**Question 6.** What does `Sort Method: external merge Disk: 7976kB` indicate and how can you resolve it?

<details>
<summary>Answer</summary>

The sort did not fit in `work_mem` and spilled to temp files. Resolve by raising `work_mem` for that session or transaction (`set local work_mem = '64MB'`), reducing the rows or columns sorted, adding an index that returns rows in the needed order (avoiding the sort entirely), or using `LIMIT` so a top-N heapsort suffices. Avoid raising global `work_mem` blindly since it applies per node per connection.

</details>

**Question 7.** How would you detect an N+1 problem in production and fix it for a list of customers with their orders?

<details>
<summary>Answer</summary>

In `pg_stat_statements` look for a normalized statement like `select * from orders where customer_id = $1` with a very high `calls` count per request (or per minute) and small `mean_exec_time`; confirm with APM traces or query logs. Fix by fetching all orders in one query with `where customer_id = any($1)` (or a join, or `jsonb_agg` for nested JSON), using your ORM's eager loading (`include`, `selectinload`, `prefetch_related`) or a DataLoader in GraphQL.

</details>

**Question 8.** Why can `EXPLAIN ANALYZE` be dangerous, and how do you use it safely on an `UPDATE`?

<details>
<summary>Answer</summary>

It executes the statement, so writes really happen (and locks are taken, triggers fire). Wrap it: `begin; explain (analyze, buffers) update ...; rollback;`. On production prefer running it on a replica or a restored copy, and set a `statement_timeout` in case the plan is terrible.

</details>

**Question 9.** What is the role of `pg_stat_statements` compared to `auto_explain`, and how do you pick the first query to tune?

<details>
<summary>Answer</summary>

`pg_stat_statements` aggregates statistics by normalized query text (calls, total/mean time, buffers, rows), telling you **which** queries cost the most; start with `order by total_exec_time desc` since it weights frequency by duration. `auto_explain` writes the actual **plan** of slow statements to the log, telling you **why** they were slow, including real parameters and cache effects. Use them together; add `log_min_duration_statement` for a simple slow-query log.

</details>

**Question 10.** On an SSD-backed server, plans keep choosing sequential scans for queries returning about 2 percent of a large table. Which setting do you examine and what are the risks of tuning it?

<details>
<summary>Answer</summary>

`random_page_cost` (default 4.0, which models random I/O as four times costlier than sequential). On SSDs, values around 1.1 to 1.5 are common, making index and bitmap scans more attractive; also check `effective_cache_size`. Risks: if the data is mostly not cached or the storage is slow, over-eager index use can slow queries, so change it in a session first, compare `EXPLAIN (ANALYZE, BUFFERS)` for representative queries, then apply server-wide and monitor `pg_stat_statements`. Also verify statistics are fresh before blaming costs.

</details>
