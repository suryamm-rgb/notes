# SQL Subqueries and CTEs

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What a Subquery Is](#1-what-a-subquery-is)
2. [Scalar Subqueries](#2-scalar-subqueries)
3. [Row Subqueries](#3-row-subqueries)
4. [Table Subqueries: IN and Derived Tables](#4-table-subqueries-in-and-derived-tables)
5. [Correlated Subqueries](#5-correlated-subqueries)
6. [EXISTS vs IN vs JOIN](#6-exists-vs-in-vs-join)
7. [NOT IN, NOT EXISTS, and the NULL Trap](#7-not-in-not-exists-and-the-null-trap)
8. [ANY and ALL](#8-any-and-all)
9. [Common Table Expressions (WITH)](#9-common-table-expressions-with)
10. [MATERIALIZED and NOT MATERIALIZED](#10-materialized-and-not-materialized)
11. [Writable CTEs](#11-writable-ctes)
12. [Recursive CTEs: Trees](#12-recursive-ctes-trees)
13. [Recursive CTEs: Graphs, Cycles, and Series](#13-recursive-ctes-graphs-cycles-and-series)
14. [Choosing Between Subqueries, CTEs, Joins, and Temp Tables](#14-choosing-between-subqueries-ctes-joins-and-temp-tables)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

> Outputs come from PostgreSQL 18.4 running on the seed from note 00. Examples that modify data ran on a scratch copy.

---

## 1. What a Subquery Is

A **subquery** is a `SELECT` nested inside another statement, always in parentheses. Where it appears decides what it may return:

| Position | Must return | Name |
|---|---|---|
| In the `SELECT` list or in an expression | one row, one column | scalar subquery |
| Compared with a row constructor `(a, b) = (SELECT ...)` | one row, several columns | row subquery |
| After `IN`, `ANY`, `ALL`, `EXISTS` | any number of rows | table subquery |
| In `FROM` | any rows and columns | derived table (needs an alias) |

Subqueries can be **uncorrelated** (self-contained, evaluated once) or **correlated** (reference the outer query, conceptually evaluated per outer row).

---

## 2. Scalar Subqueries

A scalar subquery returns a single value that you can use anywhere a value fits.

```sql
SELECT name, price
FROM products
WHERE price > (SELECT avg(price) FROM products)
ORDER BY price DESC;
```

| name | price |
|---|---|
| Laptop | 1200.00 |
| Smartphone | 800.00 |
| Standing Desk | 450.00 |

The average is 296.999, and only three products are above it. This replaces what would otherwise be two queries plus application logic. (Aggregates are not allowed directly in `WHERE`; a subquery is the way around it.)

In the `SELECT` list:

```sql
SELECT name, price, price - (SELECT avg(price) FROM products) AS diff_from_avg
FROM products
WHERE id <= 3;
```

| name | price | diff_from_avg |
|---|---|---|
| Laptop | 1200.00 | 903.0010000000000000 |
| Smartphone | 800.00 | 503.0010000000000000 |
| Headphones | 150.00 | -146.9990000000000000 |

An uncorrelated scalar subquery is computed once and reused.

### Rules and errors

- **Zero rows** become `NULL`:

```sql
SELECT (SELECT id FROM customers WHERE false) AS empty_scalar;   -- (null)
```

- **More than one row** is an error:

```text
SELECT name FROM products WHERE price = (SELECT price FROM products WHERE category = 'home');
ERROR:  more than one row returned by a subquery used as an expression
```

Three products are in `home`, so the subquery yields three prices. Use `IN`, `= ANY`, an aggregate (`max`), or `LIMIT 1` with an explicit `ORDER BY` when that is what you mean.

```sql
SELECT name FROM products WHERE price = (SELECT max(price) FROM products);   -- Laptop
```

Beware: if data later changes so a "single value" subquery returns two rows, the query starts failing in production. Prefer an aggregate or a unique-key lookup when a single value is required.

---

## 3. Row Subqueries

Compare several columns at once using a row constructor.

```sql
SELECT id, name
FROM customers
WHERE (country, is_active) = (SELECT country, is_active FROM customers WHERE id = 1)
ORDER BY id;
```

| id | name |
|---|---|
| 1 | Alice Johnson |
| 2 | Bob Smith |

Alice is `('USA', true)`. Customers with the same pair: Alice and Bob (Ethan is `('USA', false)`, so he is excluded). Row comparisons are also handy for **keyset pagination** (note 01): `WHERE (ordered_at, id) < ($1, $2)`.

Row subqueries must return exactly one row (like scalar subqueries), or you use `IN` with a row constructor: `WHERE (a, b) IN (SELECT x, y FROM ...)`.

---

## 4. Table Subqueries: IN and Derived Tables

### IN (subquery)

```sql
SELECT id, name
FROM customers
WHERE id IN (SELECT customer_id FROM orders WHERE status = 'paid')
ORDER BY id;
```

| id | name |
|---|---|
| 1 | Alice Johnson |
| 4 | Diana Prince |

`IN (subquery)` is a **semi-join**: duplicates in the subquery do not duplicate outer rows (Diana has two orders but would still appear once).

```sql
SELECT name FROM products
WHERE id IN (
  SELECT product_id FROM order_items oi JOIN orders o ON o.id = oi.order_id
  WHERE o.status = 'cancelled'
);
```

| name |
|---|
| Office Chair |

### Derived tables (subquery in FROM)

A subquery in `FROM` acts as a temporary table and **needs an alias**.

```sql
SELECT t.category, t.avg_price
FROM (
    SELECT category, avg(price) AS avg_price
    FROM products
    GROUP BY category
) AS t
WHERE t.avg_price > 100
ORDER BY 1;
```

| category | avg_price |
|---|---|
| electronics | 716.6666666666666667 |
| home | 235.0000000000000000 |

Derived tables let you filter on computed values (select aliases and aggregates) in an outer `WHERE`, and join aggregated results to detail rows. For anything longer than a few lines, a CTE (section 9) reads better.

Missing the alias is a common error: `ERROR: subquery in FROM must have an alias`.

---

## 5. Correlated Subqueries

A correlated subquery refers to a column of the outer query, so it logically runs once per outer row.

### Compare each row with its own group's aggregate

"Products priced above the average of their own category":

```sql
SELECT p.name, p.price, p.category
FROM products p
WHERE p.price > (
    SELECT avg(p2.price) FROM products p2 WHERE p2.category = p.category
)
ORDER BY p.category, p.price DESC;
```

| name | price | category |
|---|---|---|
| Keyboard | 75.50 | accessories |
| Laptop | 1200.00 | electronics |
| Smartphone | 800.00 | electronics |
| Standing Desk | 450.00 | home |

`stationery` has only one product, which cannot exceed its own average, so it is absent.

### Correlated scalar subquery in SELECT

```sql
SELECT c.name,
       (SELECT max(o.ordered_at) FROM orders o WHERE o.customer_id = c.id) AS last_order
FROM customers c
ORDER BY c.id
LIMIT 4;
```

| name | last_order |
|---|---|
| Alice Johnson | 2025-06-20 09:15:00+00 |
| Bob Smith | 2025-04-05 18:45:00+00 |
| Charlie Brown | 2025-05-12 14:00:00+00 |
| Diana Prince | 2025-07-02 09:00:00+00 |

Another version counts orders per customer in the `SELECT` list: `(SELECT count(*) FROM orders o WHERE o.customer_id = c.id) AS n_orders` returned 3, 2, 2 for the first three customers.

### In WHERE

```sql
SELECT c.name FROM customers c
WHERE (SELECT count(*) FROM orders o WHERE o.customer_id = c.id) >= 2
ORDER BY c.id;
```

Returns Alice, Bob, Charlie, Diana.

### Performance

The planner often **decorrelates** subqueries into joins (semi/anti joins for `EXISTS`/`IN`). Correlated scalar subqueries in the `SELECT` list are usually executed per row, but are fast when the inner query hits an index (`orders(customer_id)`). For heavy reporting, a `JOIN` to a pre-aggregated subquery, a `LEFT JOIN LATERAL` (note 04), or a window function (note 06) scales better. Always check with `EXPLAIN ANALYZE`.

---

## 6. EXISTS vs IN vs JOIN

All three can answer "which customers have a delivered order?"

```sql
-- EXISTS
SELECT name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id AND o.status = 'delivered');

-- IN
SELECT name FROM customers
WHERE id IN (SELECT customer_id FROM orders WHERE status = 'delivered');

-- JOIN (needs DISTINCT, because customers with several delivered orders repeat)
SELECT DISTINCT c.name FROM customers c JOIN orders o ON o.customer_id = c.id WHERE o.status = 'delivered';
```

All return Alice Johnson, Bob Smith, Charlie Brown, and Ethan Hunt (verified for `EXISTS` and `JOIN`; `IN` gives the same set).

| | `EXISTS` | `IN (subquery)` | `JOIN` |
|---|---|---|---|
| Duplicates from inner side | None | None | Yes (needs `DISTINCT`) |
| Can return inner columns | No | No | Yes |
| NULL-safety for the negated form | `NOT EXISTS` safe | `NOT IN` unsafe | n/a |
| Multi-column match | Naturally | Row constructors | Naturally |
| Typical plan | Semi Join | Semi Join | Hash/Nested Loop Join |

Modern PostgreSQL plans `EXISTS` and `IN` the same way in most cases, so choose by **readability and NULL-safety**, not by superstition about speed. Use `EXISTS` for "has any related row", `IN` for a short literal list or simple one-column subquery, and `JOIN` when you need columns from the other table.

`SELECT 1` inside `EXISTS` is a convention; the select list is ignored.

---

## 7. NOT IN, NOT EXISTS, and the NULL Trap

"Customers who have not referred anyone" (nobody has them as `referred_by`):

```sql
SELECT name FROM customers WHERE id NOT IN (SELECT referred_by FROM customers);
```

| name |
|---|
| (0 rows) |

Zero rows! `referred_by` contains NULLs (Alice and George have no referrer), so the list is `(1, 1, 2, 3, 3, 4, NULL, NULL)`. For `id NOT IN (...)`, a comparison with NULL gives UNKNOWN, so the whole condition can never be TRUE.

Two correct versions:

```sql
SELECT name FROM customers
WHERE id NOT IN (SELECT referred_by FROM customers WHERE referred_by IS NOT NULL)
ORDER BY id;

SELECT name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM customers r WHERE r.referred_by = c.id)
ORDER BY id;
```

Both return:

| name |
|---|
| Ethan Hunt |
| Fiona Gallagher |
| George Miller |
| Hannah Lee |

**Rule: use `NOT EXISTS` for anti-joins.** It is immune to NULLs, expresses intent, and gets a good "Anti Join" plan. Use `NOT IN` only against a list that is provably NULL-free (a literal list or a `NOT NULL` column).

---

## 8. ANY and ALL

`ANY` (synonym `SOME`) is true if the comparison holds for **at least one** value of the subquery. `ALL` requires it to hold for **every** value.

```sql
-- more expensive than at least one accessory
SELECT id, name, price FROM products
WHERE price > ANY (SELECT price FROM products WHERE category = 'accessories')
ORDER BY price LIMIT 3;
```

| id | name | price |
|---|---|---|
| 5 | Mouse | 25.00 |
| 7 | Desk Lamp | 35.00 |
| 4 | Keyboard | 75.50 |

(The cheapest accessory costs 9.99, so anything above 9.99 qualifies: this equals `price > (SELECT min(price) ...)`.)

```sql
-- more expensive than every accessory
SELECT id, name, price FROM products
WHERE price > ALL (SELECT price FROM products WHERE category = 'accessories')
ORDER BY price LIMIT 3;
```

| id | name | price |
|---|---|---|
| 3 | Headphones | 150.00 |
| 8 | Office Chair | 220.00 |
| 10 | Standing Desk | 450.00 |

Equivalent to `price > (SELECT max(price) ...)` (75.50).

Equivalences to remember:

| Expression | Same as |
|---|---|
| `x = ANY (subq)` | `x IN (subq)` |
| `x <> ALL (subq)` | `x NOT IN (subq)` (same NULL trap) |
| `x > ANY (subq)` | `x > (SELECT min ...)` |
| `x > ALL (subq)` | `x > (SELECT max ...)` |

### Empty sets

`ALL` over an empty set is **true**; `ANY` over an empty set is **false**:

```sql
SELECT id FROM products WHERE price > ALL (SELECT price FROM products WHERE category = 'nothing') ORDER BY id LIMIT 2;   -- 1, 2 (vacuous truth)
SELECT id FROM products WHERE price > ANY (SELECT price FROM products WHERE category = 'nothing') LIMIT 2;               -- 0 rows
```

This is a classic source of surprising results when a filter happens to match nothing.

### Arrays: the app-facing use

`ANY` also works with arrays, which is how you pass a list from an application: `WHERE id = ANY($1::int[])`. Node's `pg` converts a JS array to a PostgreSQL array parameter, which avoids building `IN (?, ?, ?)` strings with a variable number of placeholders.

### "Top of each group" with ALL

```sql
SELECT p.name, p.price FROM products p
WHERE p.price >= ALL (SELECT p2.price FROM products p2 WHERE p2.category = p.category)
ORDER BY p.category;
```

| name | price |
|---|---|
| Keyboard | 75.50 |
| Laptop | 1200.00 |
| Standing Desk | 450.00 |
| Notebook | 4.50 |

The most expensive product per category (ties would return several). Window functions (note 06) handle this more flexibly.

---

## 9. Common Table Expressions (WITH)

A **CTE** gives a name to a subquery that you can reference later in the same statement. Think of it as a temporary, named view that exists for one query.

```sql
WITH order_totals AS (
    SELECT order_id, sum(quantity * unit_price) AS total
    FROM order_items
    GROUP BY order_id
)
SELECT c.name, count(*) AS orders, sum(t.total) AS spent
FROM customers c
JOIN orders o ON o.customer_id = c.id
JOIN order_totals t ON t.order_id = o.id
GROUP BY c.id, c.name
ORDER BY spent DESC;
```

| name | orders | spent |
|---|---|---|
| Alice Johnson | 3 | 2229.97 |
| Ethan Hunt | 1 | 1275.50 |
| Diana Prince | 2 | 995.00 |
| Charlie Brown | 2 | 839.98 |
| Fiona Gallagher | 1 | 465.00 |
| Bob Smith | 2 | 343.00 |
| Hannah Lee | 1 | 48.96 |

Why join to a pre-aggregated `order_totals` instead of joining raw items? It avoids the fan-out problem from note 04: each order contributes one row.

### Multiple CTEs build a pipeline

Later CTEs can use earlier ones. "Customers who spent more than the average customer (excluding cancelled orders)":

```sql
WITH order_totals AS (
    SELECT order_id, sum(quantity * unit_price) AS total
    FROM order_items GROUP BY order_id
),
customer_spend AS (
    SELECT o.customer_id, sum(t.total) AS spent
    FROM orders o
    JOIN order_totals t ON t.order_id = o.id
    WHERE o.status <> 'cancelled'
    GROUP BY o.customer_id
),
avg_spend AS (
    SELECT avg(spent) AS avg_spent FROM customer_spend
)
SELECT c.name, cs.spent, round(a.avg_spent, 2) AS avg_spent
FROM customer_spend cs
JOIN customers c ON c.id = cs.customer_id
CROSS JOIN avg_spend a
WHERE cs.spent > a.avg_spent
ORDER BY cs.spent DESC;
```

| name | spent | avg_spent |
|---|---|---|
| Alice Johnson | 2229.97 | 853.92 |
| Ethan Hunt | 1275.50 | 853.92 |
| Diana Prince | 995.00 | 853.92 |

CTEs make long queries **readable and testable**: you can run each CTE alone while debugging. Naming a step (`customer_spend`) documents intent.

Notes:

- A CTE is visible only to the statement it belongs to, and CTE names shadow real tables of the same name.
- A CTE can be referenced multiple times (computed once, if materialized, see next section).
- `WITH` can precede `SELECT`, `INSERT`, `UPDATE`, `DELETE`, and `MERGE`.
- CTE column lists: `WITH t(a, b) AS (...)`.

---

## 10. MATERIALIZED and NOT MATERIALIZED

Before PostgreSQL 12, every CTE was an **optimization fence**: it was computed fully, stored, and outer filters could not be pushed inside. Since 12:

- A CTE that is **referenced once** and has no side effects is **inlined** (treated like a subquery), so filters push down.
- A CTE referenced **more than once** is **materialized** (computed once) by default.
- You can force either behavior with `AS MATERIALIZED` / `AS NOT MATERIALIZED`.

Verified plans (`EXPLAIN (COSTS OFF)`):

```sql
-- default: referenced once, inlined, filter merged with the scan
EXPLAIN (COSTS OFF)
WITH t AS (SELECT * FROM orders WHERE customer_id = 1)
SELECT * FROM t WHERE status = 'paid';
```

```text
 Bitmap Heap Scan on orders
   Recheck Cond: (customer_id = 1)
   Filter: (status = 'paid'::text)
   ->  Bitmap Index Scan on idx_orders_customer_id
         Index Cond: (customer_id = 1)
```

```sql
-- forced materialization: a separate "CTE Scan" node appears
EXPLAIN (COSTS OFF)
WITH t AS MATERIALIZED (SELECT * FROM orders WHERE customer_id = 1)
SELECT * FROM t WHERE status = 'paid';
```

```text
 CTE Scan on t
   Filter: (status = 'paid'::text)
   CTE t
     ->  Bitmap Heap Scan on orders
           Recheck Cond: (customer_id = 1)
           ->  Bitmap Index Scan on idx_orders_customer_id
                 Index Cond: (customer_id = 1)
```

Referenced twice (`FROM t a JOIN t b ON a.id = b.id`) the plan shows one `CTE t` computed once and two `CTE Scan` nodes.

(The index scans above are a function of this tiny table's statistics; do not read performance conclusions from them.)

When to force:

| Hint | Use when |
|---|---|
| `MATERIALIZED` | The CTE is expensive and used several times, or you want to prevent the planner from inlining and re-evaluating something volatile or costly (it also acts as an intentional optimization fence when the planner picks a bad plan). |
| `NOT MATERIALIZED` | You reference it more than once but each use filters heavily, so inlining lets each use push its own filters down. |

CTEs containing data-modifying statements or volatile functions (`random()`, `nextval()`) are always materialized.

---

## 11. Writable CTEs

PostgreSQL allows `INSERT`, `UPDATE`, `DELETE` (with `RETURNING`) inside a `WITH`. All sub-statements run in one snapshot as a single atomic statement.

### Move rows between tables

```sql
CREATE TABLE orders_archive (LIKE orders);

WITH moved AS (
    DELETE FROM orders
    WHERE status = 'delivered' AND ordered_at < '2025-03-01'
    RETURNING *
)
INSERT INTO orders_archive
SELECT * FROM moved
RETURNING id, customer_id, status;
```

| id | customer_id | status |
|---|---|---|
| 1 | 1 | delivered |
| 4 | 2 | delivered |

Afterward `orders` held 9 rows instead of 12 (I ran it inside a transaction and rolled back afterwards so the numbers stay reproducible; note the `order_items` of orders 1 and 4 disappear through `ON DELETE CASCADE` in a real run). One statement, no window where rows exist in both tables or neither.

### Insert a parent and children at once

```sql
WITH new_order AS (
    INSERT INTO orders (customer_id, status) VALUES (7, 'paid') RETURNING id
),
new_items AS (
    INSERT INTO order_items (order_id, product_id, quantity, unit_price)
    SELECT id, 5, 2, 25.00 FROM new_order
    RETURNING order_id, product_id, quantity
)
SELECT * FROM new_items;
```

| order_id | product_id | quantity |
|---|---|---|
| 13 | 5 | 2 |

The generated order id flows from the first CTE into the second without a round trip. This is a handy pattern for APIs (create order plus lines) when you do not want an ORM transaction.

### Rules

- Sub-statements in the same `WITH` **cannot see each other's changes** to the same table (they share one snapshot). Data passes between them only via `RETURNING`.
- A data-modifying CTE runs **even if the main query never references it**.
- You cannot have two sub-statements modify the same row.
- Execution order of independent sub-statements is not defined.

---

## 12. Recursive CTEs: Trees

`WITH RECURSIVE` lets a query refer to itself, which is how SQL walks hierarchies of unknown depth: org charts, category trees, comment threads, bill of materials, and our **referral chains** (`customers.referred_by`).

Structure:

```text
WITH RECURSIVE name AS (
    <anchor query>        -- starting rows (non-recursive)
    UNION ALL             -- or UNION to deduplicate
    <recursive query>     -- joins to `name` itself, produces the next level
)
SELECT ... FROM name;
```

Execution: run the anchor, then repeatedly run the recursive part against the rows produced by the previous iteration, until an iteration returns no rows.

### Walk down: the full referral tree

```sql
WITH RECURSIVE tree AS (
    SELECT id, name, referred_by, 0 AS depth, name::text AS path
    FROM customers
    WHERE referred_by IS NULL                       -- roots
    UNION ALL
    SELECT c.id, c.name, c.referred_by, t.depth + 1, t.path || ' > ' || c.name
    FROM customers c
    JOIN tree t ON c.referred_by = t.id             -- children of the previous level
)
SELECT id, repeat('  ', depth) || name AS indented, depth, path
FROM tree
ORDER BY path;
```

| id | indented | depth | path |
|---|---|---|---|
| 1 | Alice Johnson | 0 | Alice Johnson |
| 2 |   Bob Smith | 1 | Alice Johnson > Bob Smith |
| 4 |     Diana Prince | 2 | Alice Johnson > Bob Smith > Diana Prince |
| 8 |       Hannah Lee | 3 | Alice Johnson > Bob Smith > Diana Prince > Hannah Lee |
| 3 |   Charlie Brown | 1 | Alice Johnson > Charlie Brown |
| 5 |     Ethan Hunt | 2 | Alice Johnson > Charlie Brown > Ethan Hunt |
| 6 |     Fiona Gallagher | 2 | Alice Johnson > Charlie Brown > Fiona Gallagher |
| 7 | George Miller | 0 | George Miller |

Sorting by the accumulated `path` text yields a depth-first outline. (The leading spaces in `indented` are real; Markdown collapses them in the table.)

### Walk up: all ancestors of one node

"The referral chain above Hannah (id 8)":

```sql
WITH RECURSIVE chain AS (
    SELECT id, name, referred_by, 0 AS hops
    FROM customers WHERE id = 8
    UNION ALL
    SELECT c.id, c.name, c.referred_by, ch.hops + 1
    FROM customers c
    JOIN chain ch ON c.id = ch.referred_by          -- parent of the previous row
)
SELECT * FROM chain;
```

| id | name | referred_by | hops |
|---|---|---|---|
| 8 | Hannah Lee | 4 | 0 |
| 4 | Diana Prince | 2 | 1 |
| 2 | Bob Smith | 1 | 2 |
| 1 | Alice Johnson | (null) | 3 |

The only difference from walking down is the join condition (`c.id = ch.referred_by` instead of `c.referred_by = t.id`).

### Aggregate over a subtree

"How many people are downstream of each customer?" Build `(root, descendant)` pairs for every node:

```sql
WITH RECURSIVE sub AS (
    SELECT id AS root_id, id FROM customers
    UNION ALL
    SELECT s.root_id, c.id
    FROM customers c
    JOIN sub s ON c.referred_by = s.id
)
SELECT c.name, count(*) - 1 AS downline
FROM sub
JOIN customers c ON c.id = sub.root_id
GROUP BY c.id, c.name
ORDER BY downline DESC, c.id;
```

| name | downline |
|---|---|
| Alice Johnson | 6 |
| Bob Smith | 2 |
| Charlie Brown | 2 |
| Diana Prince | 1 |
| Ethan Hunt | 0 |
| Fiona Gallagher | 0 |
| George Miller | 0 |
| Hannah Lee | 0 |

(`count(*) - 1` removes the root itself.)

### Ordering: SEARCH BREADTH/DEPTH FIRST (PostgreSQL 14+)

```sql
WITH RECURSIVE tree AS (
    SELECT id, name, referred_by FROM customers WHERE id = 1
    UNION ALL
    SELECT c.id, c.name, c.referred_by FROM customers c JOIN tree t ON c.referred_by = t.id
) SEARCH BREADTH FIRST BY id SET ordercol
SELECT id, name, ordercol FROM tree ORDER BY ordercol;
```

| id | name | ordercol |
|---|---|---|
| 1 | Alice Johnson | (0,1) |
| 2 | Bob Smith | (1,2) |
| 3 | Charlie Brown | (1,3) |
| 4 | Diana Prince | (2,4) |
| 5 | Ethan Hunt | (2,5) |
| 6 | Fiona Gallagher | (2,6) |
| 8 | Hannah Lee | (3,8) |

`ordercol` holds `(depth, id)`, so sorting by it gives level-by-level (breadth-first) order. Use `SEARCH DEPTH FIRST` for outline order.

### Practical notes for trees

- Real-world category trees and nested comments often store `parent_id`, and use a recursive CTE exactly like this. Index `parent_id`.
- For very deep or very hot hierarchies, consider alternatives: `ltree` extension (materialized paths), closure tables, or nested sets. Recursive CTEs are the simplest and usually fine up to modest depths.
- Always filter the anchor (`WHERE id = ...`) when you only need one subtree; an unfiltered anchor walks everything.

---

## 13. Recursive CTEs: Graphs, Cycles, and Series

### Number and date series

```sql
WITH RECURSIVE n(i) AS (
    SELECT 1
    UNION ALL
    SELECT i + 1 FROM n WHERE i < 5
)
SELECT i, i * i AS sq FROM n;
```

| i | sq |
|---|---|
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |
| 5 | 25 |

Fibonacci numbers below 50: `WITH RECURSIVE fib(a, b) AS (SELECT 0, 1 UNION ALL SELECT b, a + b FROM fib WHERE b < 50) SELECT a FROM fib;` returned `0, 1, 1, 2, 3, 5, 8, 13, 21, 34`.

Dates (for simple cases `generate_series` is better, see note 04):

```sql
WITH RECURSIVE d AS (
    SELECT date '2025-04-28' AS day
    UNION ALL
    SELECT day + 1 FROM d WHERE day < '2025-05-02'
)
SELECT day, to_char(day, 'Dy') FROM d;
```

| day | to_char |
|---|---|
| 2025-04-28 | Mon |
| 2025-04-29 | Tue |
| 2025-04-30 | Wed |
| 2025-05-01 | Thu |
| 2025-05-02 | Fri |

### Danger: infinite recursion

A recursive part that always produces rows never terminates. Always include a terminating condition (`WHERE i < 5`). For safety, you can add a depth counter (`WHERE depth < 20`). Interestingly, the following works only because the outer query stops pulling rows:

```sql
WITH RECURSIVE t AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM t)
SELECT n FROM t LIMIT 3;       -- 1, 2, 3
```

Do not depend on that in production: `LIMIT` is applied lazily here, but without it the query would run until it runs out of memory or you cancel it.

### Graphs with cycles

Hierarchies (trees) cannot loop, but general graphs (flight routes, dependency graphs, friend-of-friend) can. Example edges: `A->B`, `B->C`, `C->A` (a cycle), `C->D`.

```sql
CREATE TEMP TABLE edges (src text, dst text);
INSERT INTO edges VALUES ('A','B'), ('B','C'), ('C','A'), ('C','D');
```

**Manual cycle detection** with a path array:

```sql
WITH RECURSIVE walk AS (
    SELECT 'A'::text AS node, ARRAY['A'] AS path, false AS is_cycle
    UNION ALL
    SELECT e.dst, w.path || e.dst, e.dst = ANY (w.path)
    FROM walk w
    JOIN edges e ON e.src = w.node
    WHERE NOT w.is_cycle
)
SELECT node, path, is_cycle FROM walk;
```

| node | path | is_cycle |
|---|---|---|
| A | {A} | f |
| B | {A,B} | f |
| C | {A,B,C} | f |
| A | {A,B,C,A} | t |
| D | {A,B,C,D} | f |

The walk marks the row that revisits `A` and stops extending that branch (`WHERE NOT w.is_cycle`).

**Built-in `CYCLE` clause (PostgreSQL 14+)** does the same bookkeeping:

```sql
WITH RECURSIVE walk AS (
    SELECT src, dst FROM edges WHERE src = 'A'
    UNION ALL
    SELECT e.src, e.dst FROM edges e JOIN walk w ON e.src = w.dst
) CYCLE src SET is_cycle USING path
SELECT * FROM walk;
```

| src | dst | is_cycle | path |
|---|---|---|---|
| A | B | f | {(A)} |
| B | C | f | {(A),(B)} |
| C | A | f | {(A),(B),(C)} |
| C | D | f | {(A),(B),(C)} |
| A | B | t | {(A),(B),(C),(A)} |

Here the revisit of `src = A` is flagged `t` and recursion stops there.

**Reachability with plain `UNION`:** using `UNION` (not `UNION ALL`) discards rows already seen, so the recursion terminates on cycles automatically when you only need the set of reachable nodes:

```sql
WITH RECURSIVE reach AS (
    SELECT dst AS node FROM edges WHERE src = 'A'
    UNION
    SELECT e.dst FROM edges e JOIN reach r ON e.src = r.node
)
SELECT node FROM reach ORDER BY node;
```

| node |
|---|
| A |
| B |
| C |
| D |

`A` is reachable from itself through the cycle `A -> B -> C -> A`. This costs a dedupe per iteration but is simple and safe. It only works when the carried columns are identical for repeated nodes; adding `depth` or `path` columns makes rows distinct and defeats it.

### Restrictions

- The recursive reference may appear only once in the recursive term, and not inside an outer join's nullable side, subquery, or aggregate.
- Column types of the anchor and recursive parts must match (cast the anchor: `name::text`, `ARRAY['A']`).
- Recursive CTEs process level by level; they are not parallelized.

---

## 14. Choosing Between Subqueries, CTEs, Joins, and Temp Tables

| Situation | Prefer |
|---|---|
| Single value for a comparison | Scalar subquery |
| "Exists / does not exist" | `EXISTS` / `NOT EXISTS` |
| Short list from another table | `IN (subquery)` |
| Need columns from the other table | `JOIN` |
| Multi-step logic, readability | CTE chain |
| Same intermediate result used several times | CTE (materialized) or temp table |
| Parent and child inserts in one statement | Writable CTE |
| Hierarchies, graph traversal | `WITH RECURSIVE` |
| Top-N per group | `LATERAL` or window function |
| Very large intermediate result reused across queries | Temp table with an index, or materialized view |

Style tips:

- Name CTEs for what they contain (`customer_spend`), not how (`step1`).
- Keep each CTE small and single-purpose; test them independently.
- Avoid deeply nested subqueries; flatten into CTEs.
- Before blaming a CTE for slowness, run `EXPLAIN (ANALYZE, BUFFERS)`; on PostgreSQL 12 and later they are usually inlined and no slower than subqueries.

---

## Quick Cheat Sheet

| Concept | Syntax |
|---|---|
| Scalar subquery | `WHERE price > (SELECT avg(price) FROM products)` |
| Row comparison | `WHERE (a, b) = (SELECT x, y FROM ...)` |
| Membership | `WHERE id IN (SELECT ...)` |
| Derived table | `FROM (SELECT ...) AS t` |
| Correlated | `WHERE x > (SELECT avg(x) FROM t2 WHERE t2.g = t1.g)` |
| Exists | `WHERE EXISTS (SELECT 1 FROM ... WHERE ...)` |
| Anti-join | `WHERE NOT EXISTS (SELECT 1 FROM ...)` |
| Any / all | `> ANY (subq)`, `>= ALL (subq)` |
| CTE | `WITH name AS (SELECT ...) SELECT ... FROM name` |
| Force/forbid materialize | `AS MATERIALIZED` / `AS NOT MATERIALIZED` |
| Writable CTE | `WITH d AS (DELETE ... RETURNING *) INSERT ... SELECT * FROM d` |
| Recursion | `WITH RECURSIVE t AS (anchor UNION ALL recursive) SELECT ...` |
| Cycle safe | `CYCLE col SET is_cycle USING path` or `UNION` |
| Ordering of tree | `SEARCH BREADTH FIRST BY id SET ordercol` |

Common mistakes: `NOT IN` with a NULL-capable subquery, scalar subquery returning several rows, forgetting the alias on a derived table, recursive CTE with no stop condition, mismatched column types between anchor and recursive terms, assuming CTEs are always optimization fences (not true since PostgreSQL 12), expecting writable CTE parts to see each other's changes.

---

## Practice Questions

**1. List products priced above the average product price.**

<details>
<summary>Answer</summary>

```sql
SELECT name, price FROM products
WHERE price > (SELECT avg(price) FROM products)
ORDER BY price DESC;
```

Returns Laptop (1200.00), Smartphone (800.00), Standing Desk (450.00). The average is 296.999.

</details>

**2. For each product category, list the products priced above their own category's average.**

<details>
<summary>Answer</summary>

```sql
SELECT p.name, p.price, p.category
FROM products p
WHERE p.price > (SELECT avg(p2.price) FROM products p2 WHERE p2.category = p.category);
```

A correlated subquery: it references `p.category` from the outer query. Result: Keyboard, Laptop, Smartphone, Standing Desk.

</details>

**3. Why does `SELECT name FROM customers WHERE id NOT IN (SELECT referred_by FROM customers)` return no rows, and how do you fix it?**

<details>
<summary>Answer</summary>

The subquery returns NULLs (Alice and George have no referrer). `id NOT IN (..., NULL)` evaluates to UNKNOWN for every row that is not in the list, and `WHERE` only keeps TRUE rows. Fix with `NOT EXISTS (SELECT 1 FROM customers r WHERE r.referred_by = c.id)` or by filtering `WHERE referred_by IS NOT NULL` inside the subquery. Either gives Ethan, Fiona, George, Hannah.

</details>

**4. Compare `EXISTS` and `IN` for finding customers with at least one delivered order. Which can return duplicates when written as a join?**

<details>
<summary>Answer</summary>

`EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id AND o.status = 'delivered')` and `id IN (SELECT customer_id FROM orders WHERE status = 'delivered')` both return each customer once (semi-joins; the planner treats them alike). The `JOIN` version repeats a customer once per delivered order (Alice has two), so it needs `DISTINCT`. Result: Alice, Bob, Charlie, Ethan.

</details>

**5. What do `price > ANY (...)` and `price > ALL (...)` mean, and what happens when the subquery is empty?**

<details>
<summary>Answer</summary>

`> ANY` is true if the price exceeds at least one value (like `> min`); `> ALL` is true only if it exceeds every value (like `> max`). With an empty subquery, `ANY` is false (no rows qualify) and `ALL` is vacuously true (every row qualifies). In our test with `category = 'nothing'`, `> ALL` returned products and `> ANY` returned none.

</details>

**6. Use a CTE to list each customer's total spend (all orders), highest first, without double counting.**

<details>
<summary>Answer</summary>

```sql
WITH order_totals AS (
    SELECT order_id, sum(quantity * unit_price) AS total
    FROM order_items GROUP BY order_id
)
SELECT c.name, count(*) AS orders, sum(t.total) AS spent
FROM customers c
JOIN orders o ON o.customer_id = c.id
JOIN order_totals t ON t.order_id = o.id
GROUP BY c.id, c.name
ORDER BY spent DESC;
```

Alice leads with 2229.97 over 3 orders. Pre-aggregating items to one row per order prevents fan-out.

</details>

**7. What does `AS MATERIALIZED` change, and when would you use `NOT MATERIALIZED`?**

<details>
<summary>Answer</summary>

`MATERIALIZED` forces PostgreSQL to compute the CTE once and store it; the plan then shows a `CTE Scan` and outer filters cannot be pushed into it. By default (PostgreSQL 12+) a CTE referenced once is inlined, while one referenced several times is materialized. Use `NOT MATERIALIZED` when a CTE is referenced multiple times but each reference filters heavily, so inlining lets each use push its own filter down to the base table.

</details>

**8. Write a single statement that creates an order for customer 7 with one line (product 5, quantity 2, price 25.00) and returns the new line.**

<details>
<summary>Answer</summary>

```sql
WITH new_order AS (
    INSERT INTO orders (customer_id, status) VALUES (7, 'paid') RETURNING id
)
INSERT INTO order_items (order_id, product_id, quantity, unit_price)
SELECT id, 5, 2, 25.00 FROM new_order
RETURNING order_id, product_id, quantity;
```

The generated order id passes from the first `INSERT` to the second through `RETURNING`. (Both this form and the two-CTE form in section 11 were verified; on the scratch copy the new order id was 14 or 13 depending on earlier runs.)

</details>

**9. Show the full referral chain above Hannah Lee (customer 8) from Hannah up to the root.**

<details>
<summary>Answer</summary>

```sql
WITH RECURSIVE chain AS (
    SELECT id, name, referred_by, 0 AS hops FROM customers WHERE id = 8
    UNION ALL
    SELECT c.id, c.name, c.referred_by, ch.hops + 1
    FROM customers c JOIN chain ch ON c.id = ch.referred_by
)
SELECT * FROM chain;
```

Returns Hannah (hops 0), Diana (1), Bob (2), Alice (3). The recursion stops when `referred_by` is NULL because the join then finds no parent.

</details>

**10. A recursive query over a graph never finishes. What are two ways to make it terminate when cycles exist?**

<details>
<summary>Answer</summary>

(1) Use PostgreSQL 14's `CYCLE col SET is_cycle USING path` clause, or carry a `path` array and stop when the next node is already in it (`WHERE NOT is_cycle`). (2) Use `UNION` instead of `UNION ALL` when you only need the set of reachable nodes, since already-seen rows are discarded and the recursion eventually produces nothing new. A depth limit (`WHERE depth < N`) is a good extra safety net.

</details>
