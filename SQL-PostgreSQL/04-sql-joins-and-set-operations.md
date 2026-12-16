# SQL Joins and Set Operations

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Joins Exist](#1-why-joins-exist)
2. [INNER JOIN](#2-inner-join)
3. [LEFT JOIN and RIGHT JOIN](#3-left-join-and-right-join)
4. [ON vs WHERE in Outer Joins](#4-on-vs-where-in-outer-joins)
5. [Anti-Joins and Semi-Joins](#5-anti-joins-and-semi-joins)
6. [FULL OUTER JOIN](#6-full-outer-join)
7. [CROSS JOIN](#7-cross-join)
8. [Self Joins](#8-self-joins)
9. [Joining Many Tables](#9-joining-many-tables)
10. [USING and NATURAL JOIN](#10-using-and-natural-join)
11. [LATERAL Joins](#11-lateral-joins)
12. [UNION, INTERSECT, and EXCEPT](#12-union-intersect-and-except)
13. [Join Pitfalls: Duplicates, Fan-Out, and NULL Keys](#13-join-pitfalls-duplicates-fan-out-and-null-keys)
14. [Join Performance Basics](#14-join-performance-basics)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

> Outputs below were produced on PostgreSQL 18.4 against the seed from note 00. Where PostgreSQL does not guarantee row order (for example `EXCEPT ALL`), the note says so and you should add `ORDER BY` in real code.

Reminder of the relationships: `customers 1-N orders 1-N order_items N-1 products`, and `customers.referred_by -> customers.id`.

---

## 1. Why Joins Exist

Normalized data is split across tables so each fact is stored once. A **join** recombines rows from two row sources based on a condition, so you can answer questions like "which customer placed which order?"

Conceptually: take every pair of rows from the two tables (a Cartesian product), then keep the pairs where the `ON` condition is true. The planner uses nested loops, hash joins, or merge joins instead of really building all the pairs.

| Join type | Keeps |
|---|---|
| `INNER JOIN` | only pairs that match |
| `LEFT JOIN` | all left rows, matched right rows or NULLs |
| `RIGHT JOIN` | all right rows, matched left rows or NULLs |
| `FULL JOIN` | all rows from both sides |
| `CROSS JOIN` | every pair, no condition |
| Self join | a table joined to itself |

---

## 2. INNER JOIN

```sql
SELECT c.name, o.id AS order_id, o.status
FROM customers c
INNER JOIN orders o ON o.customer_id = c.id
ORDER BY c.id, o.id;
```

| name | order_id | status |
|---|---|---|
| Alice Johnson | 1 | delivered |
| Alice Johnson | 2 | delivered |
| Alice Johnson | 3 | paid |
| Bob Smith | 4 | delivered |
| Bob Smith | 5 | cancelled |
| Charlie Brown | 6 | shipped |
| Charlie Brown | 7 | delivered |
| Diana Prince | 8 | paid |
| Diana Prince | 9 | pending |
| Ethan Hunt | 10 | delivered |
| Fiona Gallagher | 11 | shipped |
| Hannah Lee | 12 | pending |

Twelve rows, one per order. George Miller does not appear: he has no orders, so no pair matches. `INNER` is optional (`JOIN` alone means inner).

Points to remember:

- Always alias tables (`c`, `o`) and qualify every column (`c.name`). Otherwise `id` is ambiguous: `ERROR: column reference "id" is ambiguous`.
- The `ON` clause holds the relationship (usually foreign key = primary key).
- Result row count for a one-to-many join equals the number of rows on the "many" side that match.
- Old style `FROM customers c, orders o WHERE o.customer_id = c.id` is equivalent for inner joins, but forgetting the `WHERE` silently produces a Cartesian product. Prefer explicit `JOIN ... ON`.

---

## 3. LEFT JOIN and RIGHT JOIN

`LEFT JOIN` keeps **every row from the left table**. Where no right row matches, right columns are NULL.

```sql
SELECT c.name, o.id AS order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE c.id IN (6, 7, 8)
ORDER BY c.id;
```

| name | order_id |
|---|---|
| Fiona Gallagher | 11 |
| George Miller | (null) |
| Hannah Lee | 12 |

George appears with NULL for the order columns. This is the foundation for "customers with or without orders" reports.

`RIGHT JOIN` is the mirror image. It keeps every row from the right table. In practice almost everyone swaps the table order and uses `LEFT JOIN`, because queries then read top to bottom: `customers LEFT JOIN orders` is clearer than `orders RIGHT JOIN customers`.

```sql
-- Equivalent to the LEFT JOIN above (with the tables swapped)
SELECT c.name, o.id AS order_id
FROM orders o
RIGHT JOIN customers c ON o.customer_id = c.id;
```

Tip: use `LEFT JOIN` when the left table is "the thing the report is about" and the right table is optional detail.

### Left join with aggregation

```sql
SELECT p.name, count(oi.id) AS times_ordered
FROM products p
LEFT JOIN order_items oi ON oi.product_id = p.id
GROUP BY p.id, p.name
ORDER BY times_ordered, p.id
LIMIT 4;
```

| name | times_ordered |
|---|---|
| Desk Lamp | 1 |
| Standing Desk | 1 |
| Laptop | 2 |
| Smartphone | 2 |

Every product has been ordered at least once in the seed. If a product had never been ordered, `count(oi.id)` would be `0` (counting a column from the optional side), whereas `count(*)` would wrongly give 1.

---

## 4. ON vs WHERE in Outer Joins

The same condition in `ON` and `WHERE` behaves differently for outer joins. This is a top interview question and a top source of bugs.

- `ON` decides **which right rows match**; unmatched left rows are still kept (with NULLs).
- `WHERE` filters the **final** result; it can remove left rows entirely.

```sql
-- Condition in ON: every customer is kept
SELECT c.name, o.id AS order_id, o.status
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'paid'
ORDER BY c.id, o.id;
```

| name | order_id | status |
|---|---|---|
| Alice Johnson | 3 | paid |
| Bob Smith | (null) | (null) |
| Charlie Brown | (null) | (null) |
| Diana Prince | 8 | paid |
| Ethan Hunt | (null) | (null) |
| Fiona Gallagher | (null) | (null) |
| George Miller | (null) | (null) |
| Hannah Lee | (null) | (null) |

```sql
-- Condition in WHERE: the NULL-extended rows are filtered away
SELECT c.name, o.id AS order_id, o.status
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.status = 'paid'
ORDER BY c.id;
```

| name | order_id | status |
|---|---|---|
| Alice Johnson | 3 | paid |
| Diana Prince | 8 | paid |

The second query is effectively an inner join: rows where `o.status` is NULL fail `o.status = 'paid'`. If you write `LEFT JOIN` and then filter the right table in `WHERE`, you probably meant `INNER JOIN`, or you needed the condition in `ON`.

Rule: **filters on the optional (right) table go in `ON`; filters on the main (left) table go in `WHERE`.** The one deliberate exception is `WHERE right.col IS NULL`, which is the anti-join (next section).

A related pitfall in aggregation: counting only non-cancelled orders per customer, but still listing all customers:

```sql
SELECT c.name, count(o.id)
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id AND o.status <> 'cancelled'
GROUP BY c.id, c.name
ORDER BY c.id
LIMIT 3;
```

| name | count |
|---|---|
| Alice Johnson | 3 |
| Bob Smith | 1 |
| Charlie Brown | 2 |

Bob's cancelled order no longer counts, but Bob stays in the list.

---

## 5. Anti-Joins and Semi-Joins

### Anti-join: rows with NO match

"Customers who never ordered." Three equivalent patterns:

```sql
-- 1. LEFT JOIN ... IS NULL
SELECT c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL;

-- 2. NOT EXISTS (usually the clearest and safest)
SELECT c.name
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);

-- 3. NOT IN (dangerous with NULLs, see below)
SELECT c.name FROM customers c WHERE c.id NOT IN (SELECT customer_id FROM orders);
```

All three return:

| name |
|---|
| George Miller |

(All three were run. Form 3 is safe here because `orders.customer_id` is `NOT NULL`.) The `IS NULL` test must use a column that cannot be NULL in a real match, typically the right table's primary key.

Why prefer `NOT EXISTS` over `NOT IN`: if the subquery can return even one NULL, `NOT IN` returns no rows at all (three-valued logic, note 01). `NOT EXISTS` is immune. PostgreSQL plans both `NOT EXISTS` and `LEFT JOIN ... IS NULL` as an efficient "Anti Join".

### Semi-join: rows with at least one match

"Customers who have a pending order", without duplicating a customer who has several:

```sql
SELECT c.name
FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id AND o.status = 'pending');
```

| name |
|---|
| Diana Prince |
| Hannah Lee |

Compare with an inner join, which returns one row per matching order and may duplicate customers (you would need `DISTINCT`). `EXISTS` (or `IN (subquery)`) stops at the first match, expresses intent, and never multiplies rows. Plans show it as "Semi Join".

| Question | Pattern |
|---|---|
| Has at least one related row | `EXISTS` / `IN` (semi-join) |
| Has no related row | `NOT EXISTS` / `LEFT JOIN ... IS NULL` (anti-join) |
| I need data from the related rows too | `JOIN` |

---

## 6. FULL OUTER JOIN

Keeps unmatched rows from **both** sides. Useful for reconciliation: "what is in A but not B, in B but not A, and in both."

We simulate a marketing list in a temporary table:

```sql
CREATE TEMP TABLE leads (email text, source text);
INSERT INTO leads VALUES ('alice@example.com','web'), ('zoe@example.com','ads'), ('bob@example.com','web');

SELECT c.email AS customer_email, l.email AS lead_email, l.source
FROM customers c
FULL JOIN leads l ON l.email = c.email
ORDER BY c.id NULLS LAST;
```

| customer_email | lead_email | source |
|---|---|---|
| alice@example.com | alice@example.com | web |
| bob@example.com | bob@example.com | web |
| charlie@example.com | (null) | (null) |
| diana@example.com | (null) | (null) |
| ethan@example.com | (null) | (null) |
| fiona@example.com | (null) | (null) |
| george@example.com | (null) | (null) |
| hannah@example.com | (null) | (null) |
| (null) | zoe@example.com | ads |

(The first two matched, six customers have no lead, `zoe@example.com` is a lead that is not a customer.) To list **only the mismatches**, add `WHERE c.email IS NULL OR l.email IS NULL`.

Notes:

- The join condition must be mergeable/hashable (equality). `FULL JOIN` with a non-equality condition fails: `FULL JOIN is only supported with merge-joinable or hash-joinable join conditions`.
- `FULL JOIN` is rare in application code, common in data migrations and audits.

---

## 7. CROSS JOIN

Every combination of rows. No `ON`.

```sql
SELECT count(*) FROM customers CROSS JOIN products;      -- 80 (8 x 10)
```

Legitimate uses: generate combinations, fill in missing combinations, or build a calendar scaffold.

```sql
SELECT s.status, c.country
FROM (VALUES ('paid'), ('pending')) AS s(status)
CROSS JOIN (SELECT DISTINCT country FROM customers WHERE country IN ('UK', 'Canada')) c
ORDER BY 2, 1;
```

| status | country |
|---|---|
| paid | Canada |
| pending | Canada |
| paid | UK |
| pending | UK |

### Gap filling with a date series

"Orders per day, including days with zero orders", by joining a generated calendar to the data:

```sql
SELECT d::date AS day, count(o.id) AS orders
FROM generate_series('2025-04-18'::date, '2025-04-22'::date, '1 day') d
LEFT JOIN orders o ON o.ordered_at::date = d::date
GROUP BY d
ORDER BY d;
```

| day | orders |
|---|---|
| 2025-04-18 | 0 |
| 2025-04-19 | 0 |
| 2025-04-20 | 1 |
| 2025-04-21 | 0 |
| 2025-04-22 | 0 |

Charts need the zero-days so the line does not skip. Danger: an accidental cross join (a missing `ON`) between two large tables returns billions of rows.

---

## 8. Self Joins

A table joined to itself, with two different aliases. Use it for hierarchies and pairs. `customers.referred_by` points to the referrer.

```sql
SELECT c.name AS customer, r.name AS referred_by
FROM customers c
LEFT JOIN customers r ON r.id = c.referred_by
ORDER BY c.id;
```

| customer | referred_by |
|---|---|
| Alice Johnson | (null) |
| Bob Smith | Alice Johnson |
| Charlie Brown | Alice Johnson |
| Diana Prince | Bob Smith |
| Ethan Hunt | Charlie Brown |
| Fiona Gallagher | Charlie Brown |
| George Miller | (null) |
| Hannah Lee | Diana Prince |

`LEFT JOIN` keeps the root customers (no referrer). Count referrals per referrer:

```sql
SELECT r.name AS referrer, count(c.id) AS referrals
FROM customers r
JOIN customers c ON c.referred_by = r.id
GROUP BY r.id, r.name
ORDER BY referrals DESC, r.name;
```

| referrer | referrals |
|---|---|
| Alice Johnson | 2 |
| Charlie Brown | 2 |
| Bob Smith | 1 |
| Diana Prince | 1 |

### Pairs without duplicates

"Pairs of customers from the same country": use `a.id < b.id` so each pair appears once and nobody pairs with themselves.

```sql
SELECT a.name AS a, b.name AS b
FROM customers a
JOIN customers b ON a.country = b.country AND a.id < b.id
ORDER BY a.id;
```

| a | b |
|---|---|
| Alice Johnson | Ethan Hunt |
| Alice Johnson | Bob Smith |
| Bob Smith | Ethan Hunt |
| Diana Prince | Hannah Lee |

(The order of the two Alice rows can vary because only `a.id` is in the `ORDER BY`.) A self join only goes one level deep. For arbitrary-depth chains (referrer of referrer of ...), use a recursive CTE in note 05.

---

## 9. Joining Many Tables

Chain joins, each with its own `ON`. Read them as: start with the first table, attach the next, and so on.

```sql
SELECT c.name,
       o.id                         AS order_id,
       p.name                       AS product,
       oi.quantity,
       oi.quantity * oi.unit_price  AS line_total
FROM customers   c
JOIN orders      o  ON o.customer_id = c.id
JOIN order_items oi ON oi.order_id   = o.id
JOIN products    p  ON p.id          = oi.product_id
WHERE c.id = 4
ORDER BY o.id, oi.id;
```

| name | order_id | product | quantity | line_total |
|---|---|---|---|---|
| Diana Prince | 8 | Smartphone | 1 | 800.00 |
| Diana Prince | 8 | Headphones | 1 | 150.00 |
| Diana Prince | 9 | Notebook | 10 | 45.00 |

Guidelines:

- Mixing inner and outer joins: once you `LEFT JOIN` a table, later joins that reference its columns should also usually be `LEFT JOIN`, otherwise an inner join silently eliminates the NULL-extended rows.
- You can join to subqueries and CTEs: `JOIN (SELECT ... GROUP BY ...) s ON ...`.
- The planner reorders inner joins freely for speed; the order you write them does not dictate execution order (for up to `join_collapse_limit` tables, 8 by default).

---

## 10. USING and NATURAL JOIN

### USING

When the join columns have the **same name** in both tables, `USING (col)` is shorthand and outputs the column once.

```sql
SELECT o.id, customer_id, name
FROM orders o
JOIN (SELECT id AS customer_id, name FROM customers) c USING (customer_id)
WHERE o.id < 3;
```

| id | customer_id | name |
|---|---|---|
| 1 | 1 | Alice Johnson |
| 2 | 1 | Alice Johnson |

In our schema the FK is `orders.customer_id` while the PK is `customers.id`, so `USING` rarely applies directly (hence the subquery to rename the column). Naming FKs identically to the referenced PK (`customer_id` in both tables) is a convention that makes `USING` possible; many teams prefer plain `id` plus `<table>_id` and explicit `ON`.

### NATURAL JOIN: avoid

`NATURAL JOIN` joins on **all columns with the same name**. It is fragile: adding a column that happens to share a name changes the query silently. Our tables all have an `id` column, so:

```sql
SELECT id, name FROM customers NATURAL JOIN (SELECT id, 1 AS x FROM orders) o LIMIT 3;
```

| id | name |
|---|---|
| 1 | Alice Johnson |
| 2 | Bob Smith |
| 3 | Charlie Brown |

This "joined" customer 1 with order 1 only because both have `id = 1`. Complete nonsense semantically. Likewise `orders JOIN order_items USING (id)` compares order ids to line-item ids and produces plausible-looking but wrong data. Always use an explicit `ON`.

---

## 11. LATERAL Joins

A `LATERAL` subquery in the `FROM` clause can **reference columns of tables that appear earlier** in the `FROM` list. It runs once per outer row, like a correlated subquery that can return many columns and many rows. Think of it as a `for each` loop in SQL.

### Latest order per customer (top-1 per group)

```sql
SELECT c.name, lo.id AS order_id, lo.ordered_at
FROM customers c
LEFT JOIN LATERAL (
    SELECT o.id, o.ordered_at
    FROM orders o
    WHERE o.customer_id = c.id
    ORDER BY o.ordered_at DESC
    LIMIT 1
) lo ON true
ORDER BY c.id;
```

| name | order_id | ordered_at |
|---|---|---|
| Alice Johnson | 3 | 2025-06-20 09:15:00+00 |
| Bob Smith | 5 | 2025-04-05 18:45:00+00 |
| Charlie Brown | 7 | 2025-05-12 14:00:00+00 |
| Diana Prince | 9 | 2025-07-02 09:00:00+00 |
| Ethan Hunt | 10 | 2025-04-01 20:00:00+00 |
| Fiona Gallagher | 11 | 2025-05-25 13:30:00+00 |
| George Miller | (null) | (null) |
| Hannah Lee | 12 | 2025-07-10 08:00:00+00 |

`LEFT JOIN LATERAL ... ON true` keeps customers with no orders (George). With `CROSS JOIN LATERAL` or `JOIN LATERAL ... ON true` those customers would disappear. Since `LIMIT` can sit inside the lateral subquery, this is the standard "top-N per group" pattern; it can be extremely fast with an index on `orders(customer_id, ordered_at DESC)`.

### Top 2 products per customer by spend

```sql
SELECT c.name, t.product, t.spent
FROM customers c
CROSS JOIN LATERAL (
    SELECT p.name AS product, sum(oi.quantity * oi.unit_price) AS spent
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.id
    JOIN products p ON p.id = oi.product_id
    WHERE o.customer_id = c.id
    GROUP BY p.name
    ORDER BY spent DESC
    LIMIT 2
) t
WHERE c.id IN (1, 3)
ORDER BY c.id, t.spent DESC;
```

| name | product | spent |
|---|---|---|
| Alice Johnson | Laptop | 1200.00 |
| Alice Johnson | Smartphone | 800.00 |
| Charlie Brown | Standing Desk | 450.00 |
| Charlie Brown | Headphones | 300.00 |

### Set-returning functions are implicitly lateral

```sql
SELECT o.id, x.n
FROM orders o
CROSS JOIN LATERAL generate_series(1, 2) AS x(n)
WHERE o.id = 1;
```

| id | n |
|---|---|
| 1 | 1 |
| 1 | 2 |

Expanding an array column works the same way, and `LATERAL` is optional for functions:

```sql
SELECT c.name, tag
FROM (SELECT name, ARRAY['a','b'] AS tags FROM customers WHERE id = 1) c,
     unnest(c.tags) AS tag;
```

| name | tag |
|---|---|
| Alice Johnson | a |
| Alice Johnson | b |

The same applies to `jsonb_array_elements`, `jsonb_to_recordset`, and `regexp_matches`, which are everyday tools when your tables store JSON.

When to use `LATERAL`: top-N per group, calling a set-returning function per row, and reusing a computed value in later expressions. When the problem is only "latest row", `DISTINCT ON` (note 01) or a window function (note 06) may be simpler.

---

## 12. UNION, INTERSECT, and EXCEPT

Set operators combine the **results of two queries** vertically (stack rows), as opposed to joins which combine horizontally (add columns).

| Operator | Result |
|---|---|
| `UNION` | rows in A or B, duplicates removed |
| `UNION ALL` | rows in A plus rows in B, duplicates kept |
| `INTERSECT` | rows in both A and B |
| `EXCEPT` | rows in A not in B |
| `INTERSECT ALL`, `EXCEPT ALL` | multiset versions that respect duplicate counts |

Rules:

1. Both queries must return the **same number of columns** with **compatible types**; column names come from the first query.
2. `ORDER BY` / `LIMIT` apply to the whole combined result (wrap each part in parentheses to order or limit parts separately).
3. Duplicate removal compares entire rows and treats NULLs as equal.

### UNION vs UNION ALL

```sql
SELECT name, 'customer' AS kind FROM customers WHERE id <= 2
UNION ALL
SELECT name, 'product' FROM products WHERE id <= 2
ORDER BY kind, name;
```

| name | kind |
|---|---|
| Alice Johnson | customer |
| Bob Smith | customer |
| Laptop | product |
| Smartphone | product |

```sql
SELECT country FROM customers WHERE country IS NOT NULL
UNION
SELECT 'USA'
ORDER BY 1;
```

| country |
|---|
| Canada |
| Ireland |
| UK |
| USA |

`UNION` removed the duplicates (three USA customers plus the literal). `UNION ALL` on the same inputs would keep all of them. **Prefer `UNION ALL`** when you know there are no duplicates or you do not care: `UNION` must sort or hash to deduplicate, which is expensive.

Mixed chains evaluate left to right (with `INTERSECT` binding tighter than `UNION`/`EXCEPT`):

```sql
SELECT 1 AS n UNION ALL SELECT 1 UNION SELECT 2 ORDER BY 1;      -- 1, 2 (the final UNION dedupes everything)
```

### INTERSECT

"Customers who have both a delivered order and a paid order":

```sql
SELECT customer_id FROM orders WHERE status = 'delivered'
INTERSECT
SELECT customer_id FROM orders WHERE status = 'paid'
ORDER BY 1;
```

| customer_id |
|---|
| 1 |

Only Alice has both. (Diana has paid and pending; Ethan only delivered.)

### EXCEPT

"Customers with no orders" (set-difference version of the anti-join):

```sql
SELECT id FROM customers
EXCEPT
SELECT customer_id FROM orders
ORDER BY 1;
```

| id |
|---|
| 7 |

`EXCEPT` is directional (A minus B), and it deduplicates. `EXCEPT ALL` subtracts duplicate counts: `SELECT customer_id FROM orders EXCEPT ALL SELECT id FROM customers WHERE id <= 3` returned 9 rows (customer 1 twice, 2 once, 3 once, 4 twice, and 5, 6, 8 once each); the original 12 minus one occurrence each of 1, 2, 3. Without an `ORDER BY` the row order is not guaranteed.

### Type compatibility errors

```sql
SELECT id, name FROM customers
UNION ALL
SELECT id, price FROM products;
```

```text
ERROR:  UNION types text and numeric cannot be matched
```

Cast to a common type: `SELECT id, price::text FROM products`.

### Per-branch ORDER BY and LIMIT

```sql
(SELECT name, price FROM products ORDER BY price DESC LIMIT 2)
UNION ALL
(SELECT name, price FROM products ORDER BY price LIMIT 2)
ORDER BY price DESC;
```

| name | price |
|---|---|
| Laptop | 1200.00 |
| Smartphone | 800.00 |
| USB-C Cable | 9.99 |
| Notebook | 4.50 |

The two most expensive and the two cheapest products in one result.

### Real-world uses

- A unified activity feed: `SELECT 'order' AS type, id, ordered_at AS at FROM orders UNION ALL SELECT 'signup', id, created_at FROM customers ORDER BY at DESC LIMIT 20` (verified; the newest rows are orders 12, 9, and 3).
- Combining partitioned or archived tables.
- Comparing two environments or imports with `EXCEPT` in both directions.

---

## 13. Join Pitfalls: Duplicates, Fan-Out, and NULL Keys

### Pitfall 1: one-to-many joins multiply rows

```sql
SELECT count(*) AS order_rows, (SELECT count(*) FROM orders) AS orders
FROM orders o JOIN order_items oi ON oi.order_id = o.id;
```

| order_rows | orders |
|---|---|
| 22 | 12 |

Joining orders to their items yields 22 rows (one per item), not 12. Selecting order-level columns now repeats each order once per item.

### Pitfall 2: fan-out corrupts counts and sums

```sql
SELECT c.id,
       count(*)             AS wrong_orders,
       count(DISTINCT o.id) AS orders,
       sum(oi.quantity)     AS units
FROM customers c
JOIN orders o ON o.customer_id = c.id
JOIN order_items oi ON oi.order_id = o.id
WHERE c.id IN (1, 2)
GROUP BY c.id
ORDER BY c.id;
```

| id | wrong_orders | orders | units |
|---|---|---|---|
| 1 | 5 | 3 | 8 |
| 2 | 4 | 2 | 8 |

`count(*)` counted item rows (5 and 4), not orders (3 and 2). `count(DISTINCT o.id)` fixes counts, but **sums of order-level values** cannot be fixed with `DISTINCT` (two orders with the same total would collapse into one). The robust fix is to aggregate each many-side to the grain you need **before** joining:

```sql
SELECT c.id, o_agg.order_count, i_agg.units
FROM customers c
JOIN (SELECT customer_id, count(*) AS order_count FROM orders GROUP BY customer_id) o_agg ON o_agg.customer_id = c.id
JOIN (SELECT o.customer_id, sum(oi.quantity) AS units
      FROM orders o JOIN order_items oi ON oi.order_id = o.id GROUP BY o.customer_id) i_agg ON i_agg.customer_id = c.id
WHERE c.id IN (1, 2);
```

(Verified: returns `1 | 3 | 8` and `2 | 2 | 8`, matching the distinct counts and unit sums above.)

### Pitfall 3: accidentally using DISTINCT to hide duplicates

If a join gives unexpected duplicates, find out **why** (wrong join key, missing condition, genuinely many rows) instead of wrapping the query in `SELECT DISTINCT`. `DISTINCT` hides the symptom and costs a sort.

### Pitfall 4: NULL join keys never match

`NULL = NULL` is not true, so rows with NULL keys are dropped by inner joins and never match each other:

```sql
SELECT a.id, b.id FROM customers a JOIN customers b ON a.country = b.country WHERE a.id = 7;   -- 0 rows
```

George (country NULL) does not even match himself. For NULL-safe matching use `IS NOT DISTINCT FROM`:

```sql
SELECT a.id, b.id FROM customers a JOIN customers b ON a.country IS NOT DISTINCT FROM b.country WHERE a.id = 7;
```

| id | id |
|---|---|
| 7 | 7 |

Careful: `IS NOT DISTINCT FROM` generally cannot use a normal index for the join in older versions, which makes it slow on big tables; prefer cleaning the data or using `COALESCE` with a sentinel only when safe.

### Pitfall 5: filtering the optional side in WHERE

Covered in section 4. A `LEFT JOIN` followed by `WHERE right.col = value` is an inner join in disguise.

### Pitfall 6: joining on non-key columns or mismatched types

Joining `text` to `integer` columns fails with an operator error in PostgreSQL (no implicit cast), which is good. Joining two text columns that differ in case or whitespace silently loses matches. Normalize (`lower(trim(...))`) or fix the data.

### Pitfall 7: forgetting that join order does not filter

`customers JOIN orders ON ... JOIN order_items ON ...` followed by `WHERE c.country = 'USA'`: the planner pushes the filter down; you do not need to restructure for speed.

---

## 14. Join Performance Basics

- **Index the foreign key** on the child side (`orders.customer_id`, `order_items.order_id`). Primary keys are indexed automatically; FKs are not.
- PostgreSQL chooses among **nested loop** (few outer rows, indexed inner), **hash join** (equi-join, no index needed, builds a hash table in memory), and **merge join** (sorted inputs). `EXPLAIN` shows which.
- With tiny tables (like our seed) PostgreSQL will choose sequential scans regardless of indexes; that is normal.
- Select only needed columns, filter early, and avoid functions on join keys (`ON lower(a.x) = lower(b.x)` cannot use a plain index; create an expression index).
- Check `EXPLAIN (ANALYZE, BUFFERS)` when a join is slow: look for huge row-count estimates versus actual rows (stale statistics: run `ANALYZE`).

```sql
EXPLAIN SELECT c.name, o.id FROM customers c JOIN orders o ON o.customer_id = c.id;
```

The plan will show `Hash Join` (or `Nested Loop`) with `Seq Scan` on both tables at this size. The exact plan text is not reproduced here because it depends on table statistics.

---

## Quick Cheat Sheet

| Need | Pattern |
|---|---|
| Matching rows only | `A JOIN B ON a.fk = b.id` |
| All of A, matches from B | `A LEFT JOIN B ON ...` |
| All of both | `A FULL JOIN B ON ...` |
| Every combination | `A CROSS JOIN B` |
| Hierarchy / pairs | `T a JOIN T b ON b.id = a.parent_id` |
| Rows with no match | `NOT EXISTS (SELECT 1 FROM B WHERE B.fk = A.id)` |
| Rows with some match | `EXISTS (SELECT 1 FROM B WHERE B.fk = A.id)` |
| Top-N per group | `LEFT JOIN LATERAL (SELECT ... ORDER BY ... LIMIT n) x ON true` |
| Stack results, dedupe | `UNION` |
| Stack results, keep all | `UNION ALL` |
| In both | `INTERSECT` |
| In first not second | `EXCEPT` |
| Optional-side filter | in `ON`, not `WHERE` |
| NULL-safe join | `ON a.x IS NOT DISTINCT FROM b.x` |
| Count with left join | `count(right.id)`, not `count(*)` |

Common mistakes: filtering the right side of a `LEFT JOIN` in `WHERE`; `NOT IN` with NULLs; summing after a fan-out join; `NATURAL JOIN`; relying on `DISTINCT` to fix bad joins; no index on the FK column; `UNION` when `UNION ALL` is enough; mismatched column counts or types in set operations; assuming set-operation results are sorted.

---

## Practice Questions

**1. List every customer with their orders, including customers who have none. Which join do you use and what appears for George Miller?**

<details>
<summary>Answer</summary>

```sql
SELECT c.name, o.id AS order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
ORDER BY c.id, o.id;
```

`LEFT JOIN` keeps all customers. George Miller appears once with `order_id` NULL. An `INNER JOIN` would drop him.

</details>

**2. What is the difference between putting `o.status = 'paid'` in the `ON` clause versus the `WHERE` clause of a `LEFT JOIN customers c ... orders o`?**

<details>
<summary>Answer</summary>

In `ON`, it only restricts which orders match, so all 8 customers still appear (six with NULL order columns). In `WHERE`, it filters the joined result after NULL extension, so only customers with a paid order remain (Alice and Diana): the query behaves like an inner join. Filters on the optional side belong in `ON` when you want to keep unmatched left rows.

</details>

**3. Find customers who have never placed an order in three different ways.**

<details>
<summary>Answer</summary>

```sql
-- LEFT JOIN anti-join
SELECT c.name FROM customers c LEFT JOIN orders o ON o.customer_id = c.id WHERE o.id IS NULL;
-- NOT EXISTS
SELECT c.name FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
-- EXCEPT (ids only)
SELECT id FROM customers EXCEPT SELECT customer_id FROM orders;
```

All identify George Miller (id 7). `NOT EXISTS` is the safest because `NOT IN` returns nothing when the subquery contains a NULL.

</details>

**4. For each customer, show their referrer's name (or NULL if they have none).**

<details>
<summary>Answer</summary>

```sql
SELECT c.name AS customer, r.name AS referred_by
FROM customers c
LEFT JOIN customers r ON r.id = c.referred_by
ORDER BY c.id;
```

It is a self join with two aliases of `customers`. The `LEFT JOIN` keeps Alice and George, whose `referred_by` is NULL.

</details>

**5. Return each customer's most recent order (id and date), including customers with no orders, using LATERAL.**

<details>
<summary>Answer</summary>

```sql
SELECT c.name, lo.id AS order_id, lo.ordered_at
FROM customers c
LEFT JOIN LATERAL (
    SELECT o.id, o.ordered_at FROM orders o
    WHERE o.customer_id = c.id
    ORDER BY o.ordered_at DESC LIMIT 1
) lo ON true
ORDER BY c.id;
```

The subquery runs per customer and can reference `c.id`. `LEFT JOIN ... ON true` keeps George with NULLs. Alice's latest is order 3 (2025-06-20).

</details>

**6. Explain why `SELECT count(*) FROM customers c JOIN orders o ON o.customer_id = c.id JOIN order_items oi ON oi.order_id = o.id WHERE c.id = 1` returns 5 and not 3, and how to count Alice's orders correctly.**

<details>
<summary>Answer</summary>

The second join fans out: Alice has 3 orders but 5 order items (2 + 2 + 1), so the join produces 5 rows. Count distinct orders (`count(DISTINCT o.id)` returns 3), or avoid joining the items when you only need orders, or aggregate items in a subquery before joining.

</details>

**7. What is the difference between `UNION` and `UNION ALL`, and when does it matter?**

<details>
<summary>Answer</summary>

`UNION` removes duplicate rows from the combined result (requiring a sort or hash), `UNION ALL` keeps everything and is much cheaper. Use `UNION ALL` when duplicates are impossible or acceptable, and `UNION` only when you actually need deduplication. For example `SELECT country ... UNION SELECT 'USA'` returns USA once, while `UNION ALL` would return it for each USA customer plus the literal.

</details>

**8. Which customers have both a `delivered` order and a `paid` order? Which have only one of them?**

<details>
<summary>Answer</summary>

```sql
SELECT customer_id FROM orders WHERE status = 'delivered'
INTERSECT
SELECT customer_id FROM orders WHERE status = 'paid';
```

Only customer 1 (Alice). To find those with a delivered order but no paid order, use `EXCEPT` with the two queries in that order: customers 2, 3, and 5 (Bob, Charlie, Ethan).

</details>

**9. Generate a report of orders per day for 2025-04-18 to 2025-04-22 that includes days with zero orders.**

<details>
<summary>Answer</summary>

```sql
SELECT d::date AS day, count(o.id) AS orders
FROM generate_series('2025-04-18'::date, '2025-04-22'::date, '1 day') d
LEFT JOIN orders o ON o.ordered_at::date = d::date
GROUP BY d
ORDER BY d;
```

Result: 0, 0, 1, 0, 0. Only order 8 (2025-04-20) falls in the range. Generating the calendar and left joining the data guarantees zero rows appear, which a plain `GROUP BY` over `orders` would omit. Note the date comparison uses the session time zone.

</details>

**10. A colleague writes `SELECT * FROM orders NATURAL JOIN order_items` to get orders with items. What is wrong?**

<details>
<summary>Answer</summary>

`NATURAL JOIN` joins on every column name the tables share. Both tables have `id`, so it joins `orders.id = order_items.id` (and nothing meaningful), producing wrong data (order 1 with item 1, order 2 with item 2, and so on) rather than using `order_items.order_id`. The correct query is `orders o JOIN order_items oi ON oi.order_id = o.id`. Always spell out `ON`.

</details>
