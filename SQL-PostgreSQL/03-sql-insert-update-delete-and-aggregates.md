# SQL INSERT, UPDATE, DELETE, and Aggregates

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [INSERT: Single Row, Multi-Row, and INSERT ... SELECT](#1-insert-single-row-multi-row-and-insert--select)
2. [RETURNING: Getting Data Back from Writes](#2-returning-getting-data-back-from-writes)
3. [UPDATE and UPDATE ... FROM](#3-update-and-update--from)
4. [DELETE and DELETE ... USING](#4-delete-and-delete--using)
5. [UPSERT with INSERT ... ON CONFLICT](#5-upsert-with-insert--on-conflict)
6. [MERGE (PostgreSQL 15+)](#6-merge-postgresql-15)
7. [Bulk Loading with COPY](#7-bulk-loading-with-copy)
8. [Transactions Around Writes](#8-transactions-around-writes)
9. [Aggregate Functions](#9-aggregate-functions)
10. [GROUP BY and HAVING](#10-group-by-and-having)
11. [FILTER and Conditional Aggregation](#11-filter-and-conditional-aggregation)
12. [string_agg, array_agg, and jsonb_agg](#12-string_agg-array_agg-and-jsonb_agg)
13. [GROUPING SETS, ROLLUP, and CUBE](#13-grouping-sets-rollup-and-cube)
14. [Aggregation Pitfalls](#14-aggregation-pitfalls)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

> Every output below was produced on PostgreSQL 18.4 using the seed from note 00. Data-changing examples ran against a scratch database that was re-seeded before the run (read-only aggregate queries ran against the seeded `shop` database). Because failed statements still consume identity values, the ids you see after experimenting may differ from a fresh run; re-run `seed.sql` to reset.

---

## 1. INSERT: Single Row, Multi-Row, and INSERT ... SELECT

### Single row

Always name the columns. Columns you omit receive their `DEFAULT` (or NULL).

```sql
INSERT INTO customers (name, email, country)
VALUES ('Ivy Chen', 'ivy@example.com', 'USA');
```

Columns not listed: `id` (identity), `referred_by` (NULL), `is_active` (default `true`), `created_at` (default `now()`).

Positional inserts without a column list (`INSERT INTO customers VALUES (...)`) break the moment someone adds a column. Avoid them in application code.

### Multi-row insert

One statement, many rows. It is much faster than many separate statements because it saves network round trips and parse/plan work.

```sql
INSERT INTO customers (name, email, country) VALUES
  ('Jack Black', 'jack@example.com', 'UK'),
  ('Kate Moss',  'kate@example.com', NULL);
```

Multi-row inserts are atomic: if one row violates a constraint, **none** are inserted. Batch sizes of several hundred to a few thousand rows per statement are typical. Parameter limit: the protocol allows at most 65,535 bind parameters per statement, so chunk large batches.

### DEFAULT VALUES and the DEFAULT keyword

```sql
INSERT INTO products (name, category, price, stock)
VALUES ('Webcam', 'electronics', 59.90, DEFAULT);       -- stock uses its default 0
INSERT INTO customers DEFAULT VALUES;                    -- fails here: name/email are NOT NULL
```

### Constraint errors (real output)

```text
INSERT INTO customers (name) VALUES ('NoEmail');
ERROR:  null value in column "email" of relation "customers" violates not-null constraint

INSERT INTO customers (name, email) VALUES ('Dup', 'ivy@example.com');
ERROR:  duplicate key value violates unique constraint "customers_email_key"
DETAIL:  Key (email)=(ivy@example.com) already exists.

INSERT INTO customers (id, name, email) VALUES (50, 'X', 'x@example.com');
ERROR:  cannot insert a non-DEFAULT value into column "id"
HINT:  Use OVERRIDING SYSTEM VALUE to override.
```

### INSERT ... SELECT: copy rows from a query

```sql
CREATE TABLE customer_archive (LIKE customers INCLUDING DEFAULTS);

INSERT INTO customer_archive (id, name, email, country, referred_by, is_active, created_at)
SELECT id, name, email, country, referred_by, is_active, created_at
FROM customers
WHERE NOT is_active;

SELECT id, name FROM customer_archive;
```

| id | name |
|---|---|
| 5 | Ethan Hunt |

Use it for archiving, backfills, denormalized summary tables, and copying a draft order into a real order.

Insert an order and its items in a single statement with a CTE (covered further in note 05):

```sql
WITH new_order AS (
    INSERT INTO orders (customer_id) VALUES (2) RETURNING id
)
INSERT INTO order_items (order_id, product_id, quantity, unit_price)
SELECT id, 5, 2, 25.00 FROM new_order;
```

---

## 2. RETURNING: Getting Data Back from Writes

`RETURNING` (PostgreSQL, also SQLite and MariaDB) returns columns from the rows just inserted, updated, or deleted. It saves a second `SELECT` and avoids race conditions.

```sql
INSERT INTO customers (name, email, country)
VALUES ('Ivy Chen', 'ivy@example.com', 'USA')
RETURNING id, name, is_active, created_at IS NOT NULL AS has_ts;
```

| id | name | is_active | has_ts |
|---|---|---|---|
| 9 | Ivy Chen | t | t |

Multi-row inserts return one row per inserted row:

| id | name |
|---|---|
| 10 | Jack Black |
| 11 | Kate Moss |

`RETURNING *` returns all columns, including server-generated ones:

| id | name | category | price | stock |
|---|---|---|---|---|
| 11 | Webcam | electronics | 59.90 | 0 |

Full-stack tip: this is how you obtain the generated id in Node (`const { rows } = await pool.query("INSERT ... RETURNING id", [...])`) without `lastInsertId` tricks or a follow-up query. ORMs use the same mechanism.

### PostgreSQL 18: OLD and NEW in RETURNING

PostgreSQL 18 lets `UPDATE`, `DELETE`, `MERGE` return both the prior and new row versions:

```sql
UPDATE products SET price = price * 2 WHERE id = 6
RETURNING old.price AS old_price, new.price AS new_price;
```

| old_price | new_price |
|---|---|
| 9.99 | 19.98 |

(Ran inside a transaction that was rolled back. Not available before version 18.)

---

## 3. UPDATE and UPDATE ... FROM

### Basics

```sql
UPDATE products
SET price = price * 1.10
WHERE category = 'accessories'
RETURNING id, name, price;
```

| id | name | price |
|---|---|---|
| 4 | Keyboard | 83.05 |
| 5 | Mouse | 27.50 |
| 6 | USB-C Cable | 10.99 |

Rules:

- The right-hand side sees the **old** row values. `SET a = b, b = a` swaps them.
- **No `WHERE` means every row is updated.** The classic disaster. Habit: write the `WHERE` first, or run `BEGIN;` first and check the row count (`UPDATE 3`) before `COMMIT`.
- Multiple columns: `SET stock = stock - 1, price = 20`.
- An update matching nothing is not an error: psql reports `UPDATE 0`.
- Constraints still apply:

```text
UPDATE orders SET status = 'bogus' WHERE id = 1;
ERROR:  new row for relation "orders" violates check constraint "orders_status_check"
```

Numeric rounding: `price * 1.10` on `numeric(10,2)` is rounded to 2 decimals when stored (9.99 became 10.99 because 9.99 * 1.10 = 10.989).

### Updating with a subquery

```sql
UPDATE customers SET is_active = false
WHERE id NOT IN (SELECT customer_id FROM orders)
RETURNING id, name;
```

This marks customers who never ordered. (`customer_id` is `NOT NULL`, so this `NOT IN` is safe here; `NOT EXISTS` is the safer habit. See note 05.)

### UPDATE ... FROM: update using another table

Standard SQL has no join in `UPDATE`; PostgreSQL adds a `FROM` clause.

```sql
UPDATE order_items oi
SET unit_price = p.price
FROM products p
WHERE p.id = oi.product_id
  AND oi.order_id = 9
RETURNING oi.id, oi.unit_price;
```

| id | unit_price |
|---|---|
| 16 | 4.50 |

The join conditions go in `WHERE`. Order 9's single line is the Notebook (4.50).

Pitfalls:

- If the joined row matches **more than one** source row, PostgreSQL silently picks one arbitrary match. Make sure the join is one-to-one for the target.
- An omitted join condition creates a cross join: every row gets an arbitrary value. Always check the count.
- MySQL syntax is `UPDATE a JOIN b ON ... SET ...`; it does not work in PostgreSQL.

### Updating many rows: use set-based updates, not loops

Pulling rows into the app, changing them, and writing them back one at a time is slow (N round trips) and racy. Express the change in SQL:

```sql
UPDATE products SET stock = stock - oi.quantity
FROM (SELECT product_id, sum(quantity) AS quantity FROM order_items WHERE order_id = 3 GROUP BY product_id) oi
WHERE products.id = oi.product_id;
```

Note `SET stock = stock - 1` is atomic under concurrency, but `SELECT stock` in the app followed by `UPDATE ... SET stock = :newvalue` can lose updates.

---

## 4. DELETE and DELETE ... USING

```sql
DELETE FROM order_items WHERE order_id = 5 RETURNING *;
```

| id | order_id | product_id | quantity | unit_price |
|---|---|---|---|---|
| 9 | 5 | 8 | 1 | 220.00 |

- No `WHERE` deletes every row (use `TRUNCATE` if that is truly the goal).
- Foreign keys can block it, or cascade:

```text
DELETE FROM customers WHERE id = 1;
ERROR:  update or delete on table "customers" violates foreign key constraint "customers_referred_by_fkey" on table "customers"
DETAIL:  Key (id)=(1) is still referenced from table "customers".
```

Alice (id 1) referred Bob and Charlie, so she cannot be deleted. Deleting pending orders cascades to their lines, because `order_items.order_id` was declared `ON DELETE CASCADE`:

```sql
DELETE FROM orders WHERE status = 'pending' RETURNING id;
```

| id |
|---|
| 9 |
| 12 |

### DELETE ... USING: delete based on another table

```sql
DELETE FROM order_items oi
USING orders o
WHERE o.id = oi.order_id
  AND o.status = 'shipped'
RETURNING oi.id, oi.order_id;
```

| id | order_id |
|---|---|
| 10 | 6 |
| 11 | 6 |
| 19 | 11 |
| 20 | 11 |

The standard-SQL equivalent uses a subquery and works in every database:

```sql
DELETE FROM order_items
WHERE order_id IN (SELECT id FROM orders WHERE status = 'shipped');
```

### Soft delete vs hard delete

Hard deletes lose history and break references. Many apps add `deleted_at timestamptz` (or `is_active` as in `customers`), then filter `WHERE deleted_at IS NULL` everywhere. Pair it with a **partial index** (`WHERE deleted_at IS NULL`) and a partial unique index so deleted rows do not block re-registration (note 02).

### Deleting in batches

Huge deletes bloat the table and hold locks for a long time. Delete in chunks:

```sql
DELETE FROM events
WHERE id IN (SELECT id FROM events WHERE created_at < now() - interval '90 days' LIMIT 10000);
```

Repeat until `DELETE 0`. (`events` is a hypothetical table; the pattern is not run locally.) For time-series data, partitioning and dropping old partitions is better.

---

## 5. UPSERT with INSERT ... ON CONFLICT

"Insert, or if it already exists, update/skip." PostgreSQL does this atomically with `ON CONFLICT`, which is safe under concurrency (unlike "SELECT then INSERT or UPDATE" in application code).

We will use a small helper table:

```sql
CREATE TABLE product_stock (
    sku        text PRIMARY KEY,
    qty        int NOT NULL,
    updated_at timestamptz DEFAULT now()
);
```

### DO NOTHING

```sql
INSERT INTO product_stock (sku, qty) VALUES ('A1', 10) ON CONFLICT (sku) DO NOTHING;
INSERT INTO product_stock (sku, qty) VALUES ('A1', 99) ON CONFLICT (sku) DO NOTHING;   -- ignored
SELECT sku, qty FROM product_stock;
```

| sku | qty |
|---|---|
| A1 | 10 |

### DO UPDATE with EXCLUDED

`EXCLUDED` refers to the row you tried to insert. The table name refers to the existing row.

```sql
INSERT INTO product_stock (sku, qty) VALUES ('A1', 5)
ON CONFLICT (sku)
DO UPDATE SET qty = product_stock.qty + EXCLUDED.qty, updated_at = now()
RETURNING sku, qty, (xmax = 0) AS inserted;
```

| sku | qty | inserted |
|---|---|---|
| A1 | 15 | f |

Running the same statement for a new key (`B2`, 7) returns `qty = 7, inserted = t`. The `(xmax = 0)` trick (xmax is a system column) tells you whether the row was inserted or updated; it is a widely used idiom but relies on an implementation detail.

### Conflict target options

| Form | Meaning |
|---|---|
| `ON CONFLICT (col)` | Use the unique index/constraint on `col` |
| `ON CONFLICT (a, b)` | Composite unique key |
| `ON CONFLICT ON CONSTRAINT name` | Name a constraint |
| `ON CONFLICT DO NOTHING` | Any unique violation is ignored (no target) |
| `ON CONFLICT (col) DO UPDATE ... WHERE cond` | Only update when the condition is true |

A conditional update:

```sql
INSERT INTO product_stock (sku, qty) VALUES ('A1', 1)
ON CONFLICT (sku) DO UPDATE SET qty = EXCLUDED.qty WHERE product_stock.qty < 1
RETURNING *;
```

Zero rows come back, because the existing qty (15) is not below 1, so nothing was updated or returned.

Another real example: re-registering an existing email updates the name rather than failing:

```sql
INSERT INTO customers (name, email) VALUES ('Alice X', 'alice@example.com')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name
RETURNING id, name, email;
```

| id | name | email |
|---|---|---|
| 1 | Alice X | alice@example.com |

### Limitations and gotchas

- The conflict target must match a **unique index or constraint**. There is no way to upsert on a non-unique column.
- A single statement cannot affect the same row twice:

```text
INSERT INTO product_stock (sku, qty) VALUES ('B2', 1), ('B2', 2)
ON CONFLICT (sku) DO UPDATE SET qty = EXCLUDED.qty;
ERROR:  ON CONFLICT DO UPDATE command cannot affect row a second time
HINT:  Ensure that no rows proposed for insertion within the same command have duplicate constrained values.
```

Deduplicate your batch first (`SELECT DISTINCT ON (sku) ...`).
- Burned identity values: every conflicting insert attempt may consume a sequence value, so identity ids will have gaps on busy upsert tables.
- `DO NOTHING` returns no row for the conflicting input in `RETURNING`; to always get the id, use `DO UPDATE SET col = EXCLUDED.col` (a no-op update) or a follow-up `SELECT`.

---

## 6. MERGE (PostgreSQL 15+)

`MERGE` is the SQL-standard way to synchronize a target table from a source in one statement: update matches, insert misses, delete selected matches.

```sql
CREATE TABLE stock_feed (product_id int, qty_delta int, discontinue boolean DEFAULT false);
INSERT INTO stock_feed VALUES (1, 5, false), (7, 20, false), (9, 0, true), (999, 1, false);

MERGE INTO products p
USING stock_feed f ON p.id = f.product_id
WHEN MATCHED AND f.discontinue AND p.stock = 0 THEN DELETE
WHEN MATCHED THEN UPDATE SET stock = p.stock + f.qty_delta
WHEN NOT MATCHED THEN DO NOTHING
RETURNING merge_action(), p.id, p.name, p.stock;
```

| merge_action | id | name | stock |
|---|---|---|---|
| UPDATE | 1 | Laptop | 20 |
| UPDATE | 7 | Desk Lamp | 20 |
| UPDATE | 9 | Notebook | 300 |

Notes on this run: the Notebook row is discontinued but still has stock 300, so it fell through to the update branch; product 999 does not exist and did nothing. `RETURNING` with `merge_action()` needs PostgreSQL 17+. Plain `MERGE` is available from 15.

An "insert if missing, otherwise update" form:

```sql
MERGE INTO products p
USING (VALUES ('Webcam', 'electronics', 59.90, 10)) AS n(name, category, price, stock)
  ON p.name = n.name
WHEN MATCHED THEN UPDATE SET price = n.price
WHEN NOT MATCHED THEN INSERT (name, category, price, stock)
                      VALUES (n.name, n.category, n.price, n.stock)
RETURNING merge_action(), p.id, p.name, p.price;
```

| merge_action | id | name | price |
|---|---|---|---|
| INSERT | 11 | Webcam | 59.90 |

### MERGE vs ON CONFLICT

| | `INSERT ... ON CONFLICT` | `MERGE` |
|---|---|---|
| Needs unique index | Yes | No: any join condition |
| Concurrency | Designed to be safe: no spurious errors | A concurrent insert can raise a unique violation (you must retry) |
| Multiple actions (update, delete, insert) | No delete | Yes, with extra `AND` conditions |
| Standard SQL | No | Yes |
| Best for | High-concurrency "upsert one key" | Batch synchronization / ETL |

Advice: for application-level upserts keyed by a unique column, use `ON CONFLICT`. For ETL or bulk reconciliation, use `MERGE`.

---

## 7. Bulk Loading with COPY

`COPY` moves data between tables and files in bulk, typically 10-100x faster than row-by-row `INSERT`.

Server side: `COPY table FROM '/path/file.csv'` reads a file **on the database server** and requires superuser or `pg_read_server_files`. Client side (what you normally want): psql's `\copy`, which reads or writes files on **your** machine.

Export (verified):

```sql
\copy (SELECT id, name, price FROM products ORDER BY id LIMIT 3) TO 'out.csv' WITH (FORMAT csv, HEADER)
```

Produces:

```text
id,name,price
1,Laptop,1200.00
2,Smartphone,800.00
3,Headphones,150.00
```

Import (verified), given `in.csv`:

```text
name,category,price,stock
Cable,accessories,3.50,10
"Lamp, Desk",home,12.00,
```

```sql
CREATE TABLE products_import (name text, category text, price numeric(10,2), stock int);
\copy products_import FROM 'in.csv' WITH (FORMAT csv, HEADER)
```

| name | category | price | stock |
|---|---|---|---|
| Cable | accessories | 3.50 | 10 |
| Lamp, Desk | home | 12.00 | (null) |

An empty unquoted CSV field becomes NULL; the quoted field kept its comma. Options: `DELIMITER`, `NULL 'NA'`, `QUOTE`, `ENCODING`, `FORCE_NOT_NULL`. In PostgreSQL 17+, `ON_ERROR ignore` can skip bad rows.

Good practice:

- Load into a **staging table** with loose types, validate and clean it, then `INSERT ... SELECT` into the real tables.
- Drop or defer indexes for huge loads, then recreate them; run `ANALYZE` afterwards.
- From an application, streaming `COPY ... FROM STDIN` is available in drivers (`pg-copy-streams` for Node, `copy` in psycopg 3). Unverified locally.
- `COPY` runs inside one transaction: a single bad row aborts the whole load (without `ON_ERROR`).

---

## 8. Transactions Around Writes

Wrap related writes in a transaction so they all succeed or all fail:

```sql
BEGIN;
INSERT INTO orders (customer_id, status) VALUES (4, 'paid') RETURNING id;      -- say it returns 13
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES (13, 3, 1, 150.00);
UPDATE products SET stock = stock - 1 WHERE id = 3 AND stock >= 1;             -- check "UPDATE 1"
COMMIT;
```

- `UPDATE ... WHERE stock >= 1` and then checking the affected row count is a lock-free way to avoid overselling.
- `SELECT ... FOR UPDATE` locks the selected rows until the transaction ends, for read-modify-write logic.
- On any error inside a transaction block, PostgreSQL marks the transaction aborted: later statements fail with `current transaction is aborted, commands ignored until end of transaction block` until you `ROLLBACK` (we saw exactly this message when a `MERGE` hit a foreign key error). Use `SAVEPOINT` for partial rollback.
- Keep transactions short. Long-open transactions hold locks and prevent vacuum from cleaning dead rows.

---

## 9. Aggregate Functions

An **aggregate** collapses many rows into one value.

| Function | Result | NULL handling |
|---|---|---|
| `count(*)` | number of rows | counts every row |
| `count(col)` | rows where col is not NULL | skips NULLs |
| `count(DISTINCT col)` | distinct non-NULL values | skips NULLs |
| `sum(x)`, `avg(x)` | total, mean | ignore NULLs; NULL if no input |
| `min(x)`, `max(x)` | smallest, largest | ignore NULLs |
| `bool_and`, `bool_or` | all/any true | ignore NULLs |
| `stddev`, `variance` | spread | ignore NULLs |
| `string_agg`, `array_agg`, `jsonb_agg` | collect values | see section 12 |
| `percentile_cont`, `mode` | ordered-set aggregates | |

```sql
SELECT count(*) AS all_rows, count(country) AS with_country, count(DISTINCT country) AS countries
FROM customers;
```

| all_rows | with_country | countries |
|---|---|---|
| 8 | 7 | 4 |

`count(country)` is 7 because George's country is NULL. `count(DISTINCT country)` is 4 (USA, UK, Canada, Ireland).

```sql
SELECT count(*), sum(price), avg(price), min(price), max(price) FROM products;
```

| count | sum | avg | min | max |
|---|---|---|---|---|
| 10 | 2969.99 | 296.9990000000000000 | 4.50 | 1200.00 |

Wrap in `round(avg(price), 2)` for display (`297.00`).

### Aggregates over zero rows

```sql
SELECT sum(stock) FROM products WHERE category = 'nothing';              -- NULL
SELECT coalesce(sum(stock), 0) FROM products WHERE category = 'nothing'; -- 0
```

`count(*)` over zero rows returns 0, but `sum` returns NULL. Use `coalesce(sum(...), 0)` so your API returns `0` not `null`.

### Statistical and ordered-set aggregates

```sql
SELECT round(avg(price), 2) AS avg_price,
       round(stddev(price), 2) AS sd,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY price) AS median,
       mode() WITHIN GROUP (ORDER BY category) AS top_cat
FROM products;
```

| avg_price | sd | median | top_cat |
|---|---|---|---|
| 297.00 | 405.38 | 112.75 | accessories |

`percentile_cont` interpolates (the median of ten prices is the average of the 5th and 6th: (75.50 + 150.00) / 2 = 112.75). `percentile_disc` returns an actual value. `mode()` ties resolve to the first value in sort order (three categories tie at 3, and `accessories` sorts first).

```sql
SELECT bool_and(is_active), bool_or(is_active), count(*) FILTER (WHERE is_active) AS active FROM customers;
```

| bool_and | bool_or | active |
|---|---|---|
| f | t | 7 |

### Aggregates are not allowed in WHERE

```sql
SELECT * FROM products WHERE price > avg(price);
-- ERROR: aggregate functions are not allowed in WHERE
```

Use a subquery: `WHERE price > (SELECT avg(price) FROM products)` (note 05) or a window function (note 06).

---

## 10. GROUP BY and HAVING

`GROUP BY` splits rows into groups; each aggregate is computed per group; the result has one row per group.

```sql
SELECT status, count(*) AS n
FROM orders
GROUP BY status
ORDER BY n DESC, status;
```

| status | n |
|---|---|
| delivered | 5 |
| paid | 2 |
| pending | 2 |
| shipped | 2 |
| cancelled | 1 |

Multiple aggregates per group:

```sql
SELECT category,
       count(*)              AS n,
       round(avg(price), 2)  AS avg_price,
       sum(stock)            AS units
FROM products
GROUP BY category
ORDER BY category;
```

| category | n | avg_price | units |
|---|---|---|---|
| accessories | 3 | 36.83 | 760 |
| electronics | 3 | 716.67 | 155 |
| home | 3 | 235.00 | 17 |
| stationery | 1 | 4.50 | 300 |

NULLs form their own group:

| country | count |
|---|---|
| USA | 3 |
| Canada | 2 |
| Ireland | 1 |
| UK | 1 |
| (null) | 1 |

### Order total: join, then group

```sql
SELECT o.id AS order_id,
       sum(oi.quantity * oi.unit_price) AS total,
       count(*) AS lines
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
GROUP BY o.id
ORDER BY o.id;
```

| order_id | total | lines |
|---|---|---|
| 1 | 1250.00 | 2 |
| 2 | 179.97 | 2 |
| 3 | 800.00 | 1 |
| 4 | 123.00 | 3 |
| 5 | 220.00 | 1 |
| 6 | 319.98 | 2 |
| 7 | 520.00 | 2 |
| 8 | 950.00 | 2 |
| 9 | 45.00 | 1 |
| 10 | 1275.50 | 2 |
| 11 | 465.00 | 2 |
| 12 | 48.96 | 2 |

The sum of all order totals is `6197.41` (we will use this number to sanity check later queries).

### The GROUP BY rule

Every column in `SELECT` must either appear in `GROUP BY` or be inside an aggregate.

```text
SELECT customer_id, name FROM orders JOIN customers ON customers.id = customer_id GROUP BY customer_id;
ERROR:  column "customers.name" must appear in the GROUP BY clause or be used in an aggregate function
```

PostgreSQL is smart about **primary keys**: if you group by `c.id` (the primary key), other columns of `c` are allowed, because they are functionally dependent: `SELECT c.id, c.name ... GROUP BY c.id` works. Columns of other joined tables (like `o.status`) are still rejected:

```text
SELECT c.name, o.status FROM customers c JOIN orders o ON o.customer_id=c.id GROUP BY c.id;
ERROR:  column "o.status" must appear in the GROUP BY clause or be used in an aggregate function
```

(MySQL without `ONLY_FULL_GROUP_BY` silently returns an arbitrary value here; PostgreSQL protects you.)

You can group by expressions, aliases, or ordinal positions:

```sql
SELECT date_trunc('month', ordered_at)::date AS month, count(*) AS orders
FROM orders GROUP BY 1 ORDER BY 1;
```

| month | orders |
|---|---|
| 2025-02-01 | 2 |
| 2025-03-01 | 2 |
| 2025-04-01 | 3 |
| 2025-05-01 | 2 |
| 2025-06-01 | 1 |
| 2025-07-01 | 2 |

This is the basis of every "orders per month" chart. Convert to the business time zone before truncating if "month" is local.

### HAVING: filter groups

`WHERE` filters rows **before** grouping; `HAVING` filters groups **after** aggregation.

```sql
SELECT o.customer_id, sum(oi.quantity * oi.unit_price) AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
WHERE o.status <> 'cancelled'
GROUP BY o.customer_id
HAVING sum(oi.quantity * oi.unit_price) > 500
ORDER BY revenue DESC;
```

| customer_id | revenue |
|---|---|
| 1 | 2229.97 |
| 5 | 1275.50 |
| 4 | 995.00 |
| 3 | 839.98 |

Rule of thumb: put row-level conditions in `WHERE` (it reduces work early and can use indexes), and only aggregate conditions in `HAVING`.

```sql
SELECT category, count(*) AS n FROM products GROUP BY category HAVING count(*) > 2;
```

Returns accessories, home, and electronics (3 each); `stationery` (1 product) is filtered out.

A `HAVING` without `GROUP BY` treats the whole table as one group: `SELECT count(*) FROM orders WHERE status = 'paid' HAVING count(*) > 5` returned zero rows because there are only 2 paid orders.

---

## 11. FILTER and Conditional Aggregation

`FILTER (WHERE ...)` applies a condition to a single aggregate, so you can compute several conditional counts in one pass.

```sql
SELECT category,
       count(*)                              AS total,
       count(*) FILTER (WHERE stock = 0)     AS out_of_stock,
       count(*) FILTER (WHERE price > 100)   AS pricey
FROM products
GROUP BY category
ORDER BY category;
```

| category | total | out_of_stock | pricey |
|---|---|---|---|
| accessories | 3 | 0 | 0 |
| electronics | 3 | 0 | 3 |
| home | 3 | 1 | 2 |
| stationery | 1 | 0 | 0 |

Revenue split by order status, in a single row (a pivot-like result):

```sql
SELECT sum(oi.quantity * oi.unit_price) FILTER (WHERE o.status = 'paid')      AS paid_rev,
       sum(oi.quantity * oi.unit_price) FILTER (WHERE o.status = 'delivered') AS delivered_rev
FROM orders o
JOIN order_items oi ON oi.order_id = o.id;
```

| paid_rev | delivered_rev |
|---|---|
| 1750.00 | 3348.47 |

The portable older form is `sum(CASE WHEN o.status = 'paid' THEN ... END)`; it works everywhere, while `FILTER` is cleaner and standard in PostgreSQL and SQLite. Because aggregates ignore NULLs, the `CASE` without `ELSE` is equivalent.

Also useful: `FILTER` works with `count(DISTINCT ...)`, `array_agg`, and `string_agg`.

---

## 12. string_agg, array_agg, and jsonb_agg

These collect values from a group into one value.

### string_agg

```sql
SELECT category,
       string_agg(name, ', ' ORDER BY name) AS names,
       array_agg(price ORDER BY price DESC) AS prices
FROM products
GROUP BY category
ORDER BY category;
```

| category | names | prices |
|---|---|---|
| accessories | Keyboard, Mouse, USB-C Cable | {75.50,25.00,9.99} |
| electronics | Headphones, Laptop, Smartphone | {1200.00,800.00,150.00} |
| home | Desk Lamp, Office Chair, Standing Desk | {450.00,220.00,35.00} |
| stationery | Notebook | {4.50} |

- `ORDER BY` **inside** the aggregate controls the order of collected values. Without it the order is undefined.
- NULL inputs are skipped by `string_agg` and kept by `array_agg` (use `FILTER (WHERE x IS NOT NULL)` if needed).
- `string_agg(DISTINCT name, ', ')` removes duplicates (the `ORDER BY` must then match the aggregated expression).
- Over zero rows both return NULL, not an empty string or array.

### array_agg

```sql
SELECT country, array_agg(name ORDER BY name) FROM customers GROUP BY country ORDER BY country;
```

| country | array_agg |
|---|---|
| Canada | {"Diana Prince","Hannah Lee"} |
| Ireland | {"Fiona Gallagher"} |
| UK | {"Charlie Brown"} |
| USA | {"Alice Johnson","Bob Smith","Ethan Hunt"} |
| (null) | {"George Miller"} |

Arrays map directly to JS arrays in `pg`, so one query can return each country with its list of customers, no N+1 requests.

### jsonb_agg and jsonb_build_object: build API payloads in SQL

```sql
SELECT jsonb_agg(jsonb_build_object('id', id, 'name', name) ORDER BY id)
FROM products WHERE category = 'stationery' OR id = 1;
```

| jsonb_agg |
|---|
| [{"id": 1, "name": "Laptop"}, {"id": 9, "name": "Notebook"}] |

A common full-stack pattern: return an order with its nested lines as one JSON document:

```sql
SELECT o.id, o.status,
       jsonb_agg(jsonb_build_object('product', p.name, 'qty', oi.quantity, 'price', oi.unit_price)) AS items
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
JOIN products p ON p.id = oi.product_id
WHERE o.id = 1
GROUP BY o.id;
```

For order 1 the verified output (with `ORDER BY oi.id` inside `jsonb_agg`) is `[{"qty": 1, "price": 1200.00, "product": "Laptop"}, {"qty": 2, "price": 25.00, "product": "Mouse"}]`; `jsonb` normalizes key order, so keys appear shortest-first, not in the order you wrote them.

---

## 13. GROUPING SETS, ROLLUP, and CUBE

These produce **several levels of aggregation in one query**: detail rows, subtotals, and grand totals. NULL in a grouping column of the output means "all values" for that subtotal row (but can also be a genuine NULL; use `GROUPING()` to tell them apart).

### GROUPING SETS: choose the exact groupings

```sql
SELECT c.country, o.status, count(*)
FROM orders o
JOIN customers c ON c.id = o.customer_id
GROUP BY GROUPING SETS ((c.country, o.status), (c.country), ())
ORDER BY c.country NULLS LAST, o.status NULLS LAST;
```

| country | status | count |
|---|---|---|
| Canada | paid | 1 |
| Canada | pending | 2 |
| Canada | (null) | 3 |
| Ireland | shipped | 1 |
| Ireland | (null) | 1 |
| UK | delivered | 1 |
| UK | shipped | 1 |
| UK | (null) | 2 |
| USA | cancelled | 1 |
| USA | delivered | 4 |
| USA | paid | 1 |
| USA | (null) | 6 |
| (null) | (null) | 12 |

The `(country, status)` rows are detail, `(country)` rows are per-country subtotals (status NULL), and `()` is the grand total (both NULL, 12 orders). Note: George has no orders, so his NULL country does not appear here.

### ROLLUP: hierarchical subtotals

`ROLLUP (a, b)` = grouping sets `(a, b)`, `(a)`, `()`. Ideal for category then sub-category reports.

```sql
SELECT p.category, o.status,
       sum(oi.quantity * oi.unit_price) AS revenue,
       GROUPING(p.category, o.status)   AS g
FROM order_items oi
JOIN orders   o ON o.id = oi.order_id
JOIN products p ON p.id = oi.product_id
GROUP BY ROLLUP (p.category, o.status)
ORDER BY p.category NULLS LAST, o.status NULLS LAST;
```

| category | status | revenue | g |
|---|---|---|---|
| accessories | delivered | 255.97 | 0 |
| accessories | pending | 39.96 | 0 |
| accessories | shipped | 44.98 | 0 |
| accessories | (null) | 340.91 | 1 |
| electronics | delivered | 2550.00 | 0 |
| electronics | paid | 1750.00 | 0 |
| electronics | shipped | 300.00 | 0 |
| electronics | (null) | 4600.00 | 1 |
| home | cancelled | 220.00 | 0 |
| home | delivered | 520.00 | 0 |
| home | shipped | 440.00 | 0 |
| home | (null) | 1180.00 | 1 |
| stationery | delivered | 22.50 | 0 |
| stationery | pending | 54.00 | 0 |
| stationery | (null) | 76.50 | 1 |
| (null) | (null) | 6197.41 | 3 |

`GROUPING(a, b)` returns a bitmask: `0` for a detail row, `1` when `status` is rolled up, `3` when both are. It lets you label rows (`CASE WHEN GROUPING(...) = 3 THEN 'Grand total'`) and distinguish a "total" NULL from a data NULL. The grand total `6197.41` matches the sum of order totals computed earlier.

### CUBE: every combination

`CUBE (a, b)` = `(a, b)`, `(a)`, `(b)`, `()`.

```sql
SELECT p.category, o.status, count(*)
FROM order_items oi
JOIN orders o ON o.id = oi.order_id
JOIN products p ON p.id = oi.product_id
WHERE o.status IN ('paid', 'delivered')
GROUP BY CUBE (p.category, o.status)
ORDER BY 1 NULLS LAST, 2 NULLS LAST;
```

| category | status | count |
|---|---|---|
| accessories | delivered | 5 |
| accessories | (null) | 5 |
| electronics | delivered | 3 |
| electronics | paid | 3 |
| electronics | (null) | 6 |
| home | delivered | 2 |
| home | (null) | 2 |
| stationery | delivered | 1 |
| stationery | (null) | 1 |
| (null) | delivered | 11 |
| (null) | paid | 3 |
| (null) | (null) | 14 |

The `(null) | delivered | 11` row is the per-status total across categories, which `ROLLUP` would not have produced. Cube size grows as 2^n, so keep the column count small.

Use case: dashboards and pivot tables ("revenue by category and status with subtotals") computed in one scan instead of several `UNION ALL` queries.

---

## 14. Aggregation Pitfalls

### Pitfall 1: count(*) with LEFT JOIN counts the NULL-extended row

```sql
SELECT c.id, c.name,
       count(o.id) AS orders,
       count(*)    AS wrong_count
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY c.id;
```

| id | name | orders | wrong_count |
|---|---|---|---|
| 1 | Alice Johnson | 3 | 3 |
| 2 | Bob Smith | 2 | 2 |
| 3 | Charlie Brown | 2 | 2 |
| 4 | Diana Prince | 2 | 2 |
| 5 | Ethan Hunt | 1 | 1 |
| 6 | Fiona Gallagher | 1 | 1 |
| 7 | George Miller | 0 | **1** |
| 8 | Hannah Lee | 1 | 1 |

George has no orders; the LEFT JOIN yields one row with NULLs, so `count(*)` reports 1 while `count(o.id)` correctly reports 0. Count a column from the optional side.

### Pitfall 2: join fan-out inflates sums

Joining `orders` to `order_items` and then to anything else with multiple rows per order multiplies the rows. Summing an order-level value after joining to items counts it once per item. Aggregate each "many" side separately in a subquery or CTE, then join the results.

### Pitfall 3: averaging integers

```sql
SELECT avg(quantity) AS avg_qty, avg(quantity)::numeric(10,2) FROM order_items;
```

| avg_qty | avg |
|---|---|
| 2.0909090909090909 | 2.09 |

PostgreSQL returns `numeric` for `avg(int)`, so there is no integer truncation. (Dividing two integers yourself with `/` does truncate.)

### Pitfall 4: WHERE vs HAVING and aggregate in WHERE

Use `WHERE` for rows, `HAVING` for aggregates (section 10).

### Pitfall 5: NULL results from sum

Use `coalesce(sum(x), 0)` in reports and APIs.

### Performance notes

- `count(*)` on a large table is a full scan in PostgreSQL (MVCC prevents a stored row count). For approximate counts use `reltuples` from `pg_class`; for exact counts on huge tables, maintain a counter.
- Group by indexed columns when possible; add `EXPLAIN ANALYZE` to see `HashAggregate` vs `GroupAggregate`.
- Pre-aggregate heavy reports into a **materialized view** (`CREATE MATERIALIZED VIEW ... ; REFRESH MATERIALIZED VIEW ...`).

---

## Quick Cheat Sheet

| Task | Syntax |
|---|---|
| Multi-row insert | `INSERT INTO t (a,b) VALUES (1,2),(3,4)` |
| Get new id | `INSERT ... RETURNING id` |
| Copy rows | `INSERT INTO t (cols) SELECT ...` |
| Update from other table | `UPDATE t SET c = s.c FROM s WHERE s.id = t.id` |
| Delete using other table | `DELETE FROM t USING s WHERE s.id = t.sid` |
| Upsert | `INSERT ... ON CONFLICT (key) DO UPDATE SET c = EXCLUDED.c` |
| Ignore duplicates | `ON CONFLICT DO NOTHING` |
| Sync tables | `MERGE INTO t USING s ON ... WHEN MATCHED ... WHEN NOT MATCHED ...` |
| Bulk load/export | `\copy t FROM 'f.csv' WITH (FORMAT csv, HEADER)` |
| Count non-NULL | `count(col)` |
| Conditional aggregate | `count(*) FILTER (WHERE cond)` |
| Filter groups | `HAVING` |
| Concatenate | `string_agg(x, ', ' ORDER BY x)` |
| Collect array | `array_agg(x ORDER BY x)` |
| Nested JSON | `jsonb_agg(jsonb_build_object(...))` |
| Subtotals | `GROUP BY ROLLUP (a, b)` / `CUBE` / `GROUPING SETS` |
| Detect subtotal rows | `GROUPING(a, b)` |
| Default for empty sum | `coalesce(sum(x), 0)` |

Common mistakes: `UPDATE`/`DELETE` without `WHERE`, `UPDATE ... FROM` with a non-unique join, upserting duplicates in one batch, `count(*)` after a LEFT JOIN, aggregates in `WHERE`, non-grouped columns in `SELECT`, join fan-out in sums, forgetting `ORDER BY` inside `string_agg`, relying on gap-free identity ids.

---

## Practice Questions

**1. Insert two customers in a single statement and return their generated ids.**

<details>
<summary>Answer</summary>

```sql
INSERT INTO customers (name, email, country) VALUES
  ('Jack Black', 'jack@example.com', 'UK'),
  ('Kate Moss',  'kate@example.com', NULL)
RETURNING id, name;
```

On a freshly seeded database this returns ids 9 and 10. (In our run the ids were 10 and 11 because an earlier insert had already used 9.) If one row violated a constraint, neither would be inserted.

</details>

**2. Raise the price of every accessory by 10% and show the new prices. What protects you from forgetting the `WHERE`?**

<details>
<summary>Answer</summary>

```sql
UPDATE products SET price = price * 1.10 WHERE category = 'accessories' RETURNING id, name, price;
```

Returns Keyboard 83.05, Mouse 27.50, USB-C Cable 10.99. To protect yourself, run it inside `BEGIN;`, check the reported row count, then `COMMIT` or `ROLLBACK`. Many teams also configure their SQL client to require a `WHERE`.

</details>

**3. Set each line of order 9 to the product's current catalog price using `UPDATE ... FROM`.**

<details>
<summary>Answer</summary>

```sql
UPDATE order_items oi
SET unit_price = p.price
FROM products p
WHERE p.id = oi.product_id AND oi.order_id = 9
RETURNING oi.id, oi.unit_price;
```

Returns `id 16, unit_price 4.50`. The join must be many-to-one (each item matches exactly one product) or the value assigned is arbitrary.

</details>

**4. Delete all order items belonging to shipped orders, using `DELETE ... USING`, and show what was removed.**

<details>
<summary>Answer</summary>

```sql
DELETE FROM order_items oi USING orders o
WHERE o.id = oi.order_id AND o.status = 'shipped'
RETURNING oi.id, oi.order_id;
```

Removes items 10 and 11 (order 6) and 19 and 20 (order 11) in the seed data. The portable alternative is `DELETE FROM order_items WHERE order_id IN (SELECT id FROM orders WHERE status = 'shipped')`.

</details>

**5. Write an upsert that adds to a stock counter if the SKU exists, or inserts it otherwise, and tells you which happened.**

<details>
<summary>Answer</summary>

```sql
INSERT INTO product_stock (sku, qty) VALUES ('A1', 5)
ON CONFLICT (sku)
DO UPDATE SET qty = product_stock.qty + EXCLUDED.qty, updated_at = now()
RETURNING sku, qty, (xmax = 0) AS inserted;
```

`inserted` is `t` for a new row and `f` when the existing row was updated. `EXCLUDED` is the row proposed for insertion, `product_stock` is the existing row.

</details>

**6. When should you use `MERGE` instead of `INSERT ... ON CONFLICT`?**

<details>
<summary>Answer</summary>

Use `MERGE` for batch synchronization where you need different actions (update, delete, insert) depending on conditions, or where the match is not backed by a unique index. Use `ON CONFLICT` for concurrent, single-key upserts; it is designed to be race-free, whereas a `MERGE` running concurrently with an insert of the same key can fail with a unique violation. `MERGE` needs PostgreSQL 15+, and `RETURNING merge_action()` needs 17+.

</details>

**7. Why does `SELECT c.id, count(*) FROM customers c LEFT JOIN orders o ON o.customer_id = c.id GROUP BY c.id` report 1 order for George, who has none?**

<details>
<summary>Answer</summary>

The LEFT JOIN produces one row for George with all `o.*` columns NULL, and `count(*)` counts rows, not values. Use `count(o.id)`, which skips NULLs and returns 0.

</details>

**8. Which statement lists, for each category, how many products there are and how many are out of stock, in one query?**

<details>
<summary>Answer</summary>

```sql
SELECT category,
       count(*) AS total,
       count(*) FILTER (WHERE stock = 0) AS out_of_stock
FROM products
GROUP BY category
ORDER BY category;
```

Only `home` has an out-of-stock product (Desk Lamp), so it shows `3 | 1`; every other category shows 0.

</details>

**9. Produce revenue per category and status, with per-category subtotals and a grand total. How do you identify the total rows?**

<details>
<summary>Answer</summary>

```sql
SELECT p.category, o.status,
       sum(oi.quantity * oi.unit_price) AS revenue,
       GROUPING(p.category, o.status) AS g
FROM order_items oi
JOIN orders o ON o.id = oi.order_id
JOIN products p ON p.id = oi.product_id
GROUP BY ROLLUP (p.category, o.status)
ORDER BY p.category NULLS LAST, o.status NULLS LAST;
```

`g = 0` is a detail row, `g = 1` a category subtotal (status rolled up), `g = 3` the grand total (6197.41). Checking `GROUPING()` is more reliable than checking for NULL, which could also be genuine data.

</details>

**10. List customers (id, name) who spent more than 500 in total on non-cancelled orders, with their total, highest first.**

<details>
<summary>Answer</summary>

```sql
SELECT c.id, c.name, sum(oi.quantity * oi.unit_price) AS revenue
FROM customers c
JOIN orders o ON o.customer_id = c.id
JOIN order_items oi ON oi.order_id = o.id
WHERE o.status <> 'cancelled'
GROUP BY c.id, c.name
HAVING sum(oi.quantity * oi.unit_price) > 500
ORDER BY revenue DESC;
```

Customers 1 (Alice, 2229.97), 5 (Ethan, 1275.50), 4 (Diana, 995.00), and 3 (Charlie, 839.98) qualify. Row filters go in `WHERE`, the aggregate filter in `HAVING`. (Verified on the seed data.)

</details>
