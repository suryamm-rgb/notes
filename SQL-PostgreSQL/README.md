# SQL and PostgreSQL Notes: From Beginner to Production

A structured set of study notes that takes you from the first `SELECT` to designing, indexing, tuning, securing, backing up and operating a PostgreSQL database behind a full stack application, finishing with an end-to-end e-commerce capstone.

Every note uses the same sample schema (`customers`, `products`, `orders`, `order_items`), which is defined in note 00, so concepts build on each other. Each note covers its topic in natural order from the basic idea to the details that matter in production, with runnable examples, expected output, common mistakes, a cheat sheet and ten practice questions with answers. The target version is PostgreSQL 17/18. Examples in the later notes were run on PostgreSQL 18.4; where something could not be run locally (cloud services, PgBouncer, ORMs, Docker, extensions that were not installed), the note says it is "unverified locally".

---

## Suggested Learning Path

1. **Getting started** (note 00): what SQL and PostgreSQL are, installing, `psql`, the sample schema and seed script. Load the data before anything else.
2. **Querying** (notes 01, 04, 05, 06, 07): `SELECT` and filtering, joins and set operations, subqueries and CTEs, window functions, functions, dates and `NULL` handling. This is the core skill; spend the most time here.
3. **Defining and changing data** (notes 02, 03, 08): data types and DDL, `INSERT`/`UPDATE`/`DELETE`/upsert and aggregates, then schema design and normalization.
4. **Making it fast** (notes 09, 10): indexes, then reading query plans and optimizing. Do these together.
5. **Correctness under concurrency** (notes 11, 12): transactions, isolation levels and locking, then views, triggers and stored routines.
6. **PostgreSQL superpowers** (note 13): JSONB, arrays, ranges, enums and extensions.
7. **Running it in production** (notes 14, 15, 16, 18): partitioning, vacuum and tuning, roles and security, backups and replication, and the admin tools you use daily.
8. **Connecting your application** (note 17): connection strings, pooling, drivers, ORMs, migrations, N+1 and testing.
9. **Capstone** (note 19): build and operate a complete e-commerce database, then rehearse with interview-style questions.

If you are a full stack developer in a hurry: 00, 01, 02, 03, 04, 09, 10, 11, 17, then 15 and 16, and return for the rest.

---

## Notes

| # | Note | What it covers |
|---|---|---|
| 00 | [Introduction and Setup](00-sql-introduction-and-setup.md) | What a database and SQL are, installing PostgreSQL, `psql`, roles, the shared sample schema and seed data |
| 01 | [SELECT and Filtering](01-sql-select-and-filtering.md) | `SELECT`, aliases, `DISTINCT`, `WHERE`, `LIKE`, `NULL` logic, `CASE`, `ORDER BY`, `LIMIT` |
| 02 | [Data Types and DDL](02-sql-data-types-and-ddl.md) | Numeric, text, date/time, UUID, JSON types, `CREATE TABLE`, constraints, foreign keys, `ALTER TABLE` |
| 03 | [INSERT, UPDATE, DELETE and Aggregates](03-sql-insert-update-delete-and-aggregates.md) | Writing data, `RETURNING`, upsert, `MERGE`, `COPY`, `GROUP BY`, `HAVING`, `FILTER` |
| 04 | [Joins and Set Operations](04-sql-joins-and-set-operations.md) | Inner, outer, cross and self joins, anti-joins, `LATERAL`, `UNION`/`INTERSECT`/`EXCEPT`, join pitfalls |
| 05 | [Subqueries and CTEs](05-sql-subqueries-and-ctes.md) | Scalar and correlated subqueries, `EXISTS`, the `NOT IN` trap, `WITH`, writable and recursive CTEs |
| 06 | [Window Functions](06-sql-window-functions.md) | `OVER`, ranking, `LAG`/`LEAD`, frames, running totals, moving averages, top-N per group |
| 07 | [Functions, Expressions and NULLs](07-sql-functions-expressions-and-nulls.md) | String, numeric and date functions, time zones, `generate_series`, formatting, `NULL` handling |
| 08 | [Schema Design and Normalization](08-schema-design-and-normalization.md) | ER modeling, normal forms, relationships, keys, foreign key actions, design patterns |
| 09 | [Indexes](09-indexes.md) | B-tree, composite, partial, expression and covering indexes, GIN, GiST, BRIN, index maintenance |
| 10 | [Query Planning and Optimization](10-query-planning-and-optimization.md) | `EXPLAIN`/`ANALYZE`, scan and join methods, statistics, pagination, N+1, rewriting slow queries |
| 11 | [Transactions, Isolation and Locking](11-transactions-isolation-and-locking.md) | ACID, MVCC, isolation levels and anomalies, row locks, `SKIP LOCKED`, deadlocks |
| 12 | [Views, Triggers and Stored Routines](12-views-triggers-and-stored-routines.md) | Views, materialized views, SQL and PL/pgSQL functions, procedures, triggers, `SECURITY DEFINER` |
| 13 | [PostgreSQL Advanced Data Types](13-postgresql-advanced-data-types.md) | JSONB, arrays, enums, ranges, exclusion constraints, `hstore`, `citext`, UUIDs, extensions |
| 14 | [Partitioning, Vacuum and Performance Tuning](14-partitioning-vacuum-and-performance-tuning.md) | Range/list/hash partitioning and pruning, MVCC bloat, autovacuum, HOT updates, memory and WAL settings, `pg_stat_statements` |
| 15 | [Roles, Permissions and Security](15-roles-permissions-and-security.md) | Roles, `GRANT`/`REVOKE`, schemas, row level security, `pg_hba.conf`, SCRAM, TLS, SQL injection, auditing |
| 16 | [Backup, Replication and High Availability](16-backup-replication-and-high-availability.md) | `pg_dump`/`pg_restore`, base backups, WAL archiving and PITR, streaming and logical replication, failover, zero-downtime migrations |
| 17 | [Using PostgreSQL from Applications](17-using-postgresql-from-applications.md) | Connection strings, PgBouncer, node-postgres, Prisma, Drizzle/Knex, psycopg and SQLAlchemy, migrations, N+1, testing, Docker Compose |
| 18 | [psql and Admin Tools](18-psql-and-admin-tools.md) | Meta-commands, `\copy`, `\watch`, scripting, `.psqlrc`, `pg_stat_activity`, locks, sizes, catalogs, GUI tools, pgcli |
| 19 | [SQL and PostgreSQL Capstone Project](19-sql-postgresql-capstone-project.md) | A complete e-commerce database: schema, seed data, analytic queries, stock reservation, materialized view, RLS, backup and restore, interview questions |

---

## Which Note Covers What

| If you want to learn about... | Read |
|---|---|
| Installing PostgreSQL, `psql`, loading the sample data | 00, 18 |
| `SELECT`, `WHERE`, sorting, pagination | 01, 10 |
| Choosing column types, constraints, `ALTER TABLE` | 02, 08 |
| Inserting, updating, deleting, upserts, bulk loading | 03 |
| Joining tables, anti-joins, `UNION` | 04 |
| Subqueries, CTEs, recursive queries | 05 |
| Rankings, running totals, top N per group | 06, 19 |
| Dates, time zones, strings, `NULL` handling | 07 |
| Modeling a database, normalization, keys | 08 |
| Indexes and when they are used | 09, 10 |
| Reading `EXPLAIN` output, slow queries | 10, 14 |
| Transactions, locks, deadlocks, isolation levels | 11, 17 |
| Views, materialized views, triggers, functions | 12, 19 |
| JSONB, arrays, enums, ranges, extensions | 13 |
| Partitioning large tables, vacuum, bloat | 14 |
| Server tuning, memory, WAL, connection limits | 14, 17 |
| Users, permissions, row level security | 15, 19 |
| SQL injection and parameterized queries | 15, 17 |
| Backups, point in time recovery, restore tests | 16, 19 |
| Replicas, failover, high availability | 16 |
| Safe schema changes on a live system | 16, 17 |
| Node.js, Python, Prisma, SQLAlchemy with PostgreSQL | 17 |
| Connection pooling and PgBouncer | 14, 17 |
| N+1 queries | 10, 17 |
| Monitoring, killing queries, finding locks and sizes | 14, 18 |
| Interview preparation | 19 and the practice questions in every note |

---

## Cheat Sheet: Top 30 Commands

```sql
-- 1. Explore (psql)
\dt   \d table   \l   \du   \x auto   \timing on   \conninfo   \copy

-- 2. Read data
SELECT col, count(*) FROM t WHERE x > 10 GROUP BY col HAVING count(*) > 1 ORDER BY 2 DESC LIMIT 10;

-- 3. Join
SELECT o.id, c.name FROM orders o JOIN customers c ON c.id = o.customer_id;

-- 4. Anti-join (rows with no match)
SELECT c.id FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);

-- 5. CTE
WITH monthly AS (SELECT date_trunc('month', created_at) AS m, sum(total) AS rev FROM orders GROUP BY 1) SELECT * FROM monthly;

-- 6. Window function
SELECT m, rev, sum(rev) OVER (ORDER BY m) AS running, lag(rev) OVER (ORDER BY m) AS prev FROM monthly;

-- 7. Top N per group
SELECT * FROM (SELECT *, row_number() OVER (PARTITION BY category ORDER BY price DESC) rn FROM products) t WHERE rn <= 3;

-- 8. Conditional aggregate
SELECT count(*) FILTER (WHERE status = 'paid') AS paid, count(*) AS all_orders FROM orders;

-- 9. NULL-safe expressions
SELECT coalesce(x, 0), nullif(y, ''), x IS DISTINCT FROM y FROM t;

-- 10. Insert with returning
INSERT INTO customers (name, email) VALUES ('Ada', 'ada@example.com') RETURNING id;

-- 11. Upsert
INSERT INTO t (k, v) VALUES (1, 'a') ON CONFLICT (k) DO UPDATE SET v = EXCLUDED.v;

-- 12. Update from another table
UPDATE orders o SET total = s.t FROM (SELECT order_id, sum(quantity * unit_price) t FROM order_items GROUP BY 1) s WHERE s.order_id = o.id;

-- 13. Create a table with good defaults
CREATE TABLE t (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, created_at timestamptz NOT NULL DEFAULT now());

-- 14. Change a table safely
ALTER TABLE t ADD COLUMN c int NOT NULL DEFAULT 0;   ALTER TABLE t ADD CONSTRAINT k CHECK (c >= 0) NOT VALID;

-- 15. Indexes
CREATE INDEX CONCURRENTLY idx ON orders (customer_id, created_at DESC);   CREATE INDEX ON orders (created_at) WHERE status = 'pending';

-- 16. See the plan
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;

-- 17. Fresh statistics and cleanup
ANALYZE orders;   VACUUM (VERBOSE, ANALYZE) orders;

-- 18. Transaction
BEGIN;  UPDATE ...;  COMMIT;   -- or ROLLBACK;

-- 19. Row lock for check-then-act
SELECT stock FROM products WHERE id = 1 FOR UPDATE;   -- queues: FOR UPDATE SKIP LOCKED

-- 20. JSONB
SELECT data->>'name', data #>> '{address,city}' FROM docs WHERE data @> '{"vip": true}';

-- 21. Roles and privileges
CREATE ROLE app LOGIN PASSWORD '...';   GRANT SELECT, INSERT ON ALL TABLES IN SCHEMA public TO app;

-- 22. Row level security
ALTER TABLE t ENABLE ROW LEVEL SECURITY;   CREATE POLICY p ON t USING (tenant_id = current_setting('app.tenant_id')::int);

-- 23. Who is running what
SELECT pid, state, wait_event, now() - query_start AS runtime, left(query, 60) FROM pg_stat_activity WHERE state <> 'idle';

-- 24. Cancel / terminate
SELECT pg_cancel_backend(pid);   SELECT pg_terminate_backend(pid);

-- 25. Blocking
SELECT pid, pg_blocking_pids(pid) FROM pg_stat_activity WHERE cardinality(pg_blocking_pids(pid)) > 0;

-- 26. Sizes
SELECT pg_size_pretty(pg_total_relation_size('orders')), pg_size_pretty(pg_database_size(current_database()));

-- 27. Slowest queries (pg_stat_statements)
SELECT calls, total_exec_time, mean_exec_time, query FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10;

-- 28. Partition a big table
CREATE TABLE ev (...) PARTITION BY RANGE (created_at);   CREATE TABLE ev_2026_01 PARTITION OF ev FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

-- 29. Materialized view
CREATE MATERIALIZED VIEW mv AS SELECT ...;   REFRESH MATERIALIZED VIEW CONCURRENTLY mv;   -- needs a unique index

-- 30. Settings
SHOW work_mem;   ALTER SYSTEM SET work_mem = '32MB';   SELECT pg_reload_conf();
```

```bash
# Backup and restore (also: pg_basebackup for physical backups, see note 16)
pg_dump -Fc -d shop -f shop.dump        pg_restore -d shop_new -j 4 --no-owner shop.dump
psql -X -v ON_ERROR_STOP=1 -1 -f migration.sql     # safe script run
```

---

## How to Use These Notes

- Read the notes in order the first time; use the lookup table above afterwards.
- Load the sample schema from note 00 into a scratch database and type out every example. Change the queries until they break, then fix them.
- Always look at `EXPLAIN` output for a query you care about (notes 09 and 10), and run `EXPLAIN` before and after adding an index.
- Answer each note's practice questions before expanding the answers.
- Treat the security note (15), the backup and replication note (16) and the application note (17) as checklists to apply to every real project.
- Never experiment on a production database. Use a scratch cluster or a restored copy, and wrap risky changes in `BEGIN; ... ROLLBACK;` first.
