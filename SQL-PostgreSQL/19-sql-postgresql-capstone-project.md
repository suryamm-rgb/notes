# SQL and PostgreSQL Capstone Project: An E-Commerce Database

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What we are building and how to run it](#1-what-we-are-building-and-how-to-run-it)
2. [Schema DDL: tables, keys and constraints](#2-schema-ddl-tables-keys-and-constraints)
3. [Indexes](#3-indexes)
4. [Seed data](#4-seed-data)
5. [Sanity checks on the data](#5-sanity-checks-on-the-data)
6. [Analytic queries](#6-analytic-queries)
7. [A stock reservation transaction with locking](#7-a-stock-reservation-transaction-with-locking)
8. [A materialized view for the dashboard](#8-a-materialized-view-for-the-dashboard)
9. [Row level security: a tenant example](#9-row-level-security-a-tenant-example)
10. [Backup and restore walkthrough](#10-backup-and-restore-walkthrough)
11. [Checking a query plan](#11-checking-a-query-plan)
12. [Where to take it next](#12-where-to-take-it-next)
13. [Quick Cheat Sheet](#quick-cheat-sheet)
14. [Practice Questions](#practice-questions)

---

## 1. What we are building and how to run it

This capstone ties the whole series together. You will build the e-commerce database used in every note (`customers`, `products`, `orders`, `order_items`), add a few supporting tables, load deterministic seed data, answer business questions with analytic SQL, protect stock with row locks, precompute a dashboard with a materialized view, isolate tenants with row level security, and prove your backup works by restoring it into a second database.

Every output block in this note was produced by actually running the statements above it on PostgreSQL 18.4 (a scratch cluster, session time zone set to UTC). The seed uses `setseed(0.42)` so the shape of the data is repeatable, but the random-looking numbers can differ slightly across platforms and versions. If your numbers differ a little, that is expected; if your SQL errors, that is not.

To follow along:

```bash
createdb capstone
psql -d capstone
```

Then, inside `psql`, set the time zone so that month boundaries match the outputs below:

```sql
SET timezone = 'UTC';
```


Why `UTC`? `timestamptz` values display in the session time zone, and `date_trunc('month', ...)` truncates in that zone. Two people running the same query from different time zones can see an order land in different months. Pinning the zone in analytics sessions removes that source of confusion. In the real project you would set it per role or per database (`ALTER DATABASE capstone SET timezone = 'UTC'`).

The plan, in the order a real project goes: model, constrain, index, load, check, query, harden, operate.

---

## 2. Schema DDL: tables, keys and constraints

Design decisions worth stating out loud, because interviewers ask about them:

- **Primary keys** use `bigint GENERATED ALWAYS AS IDENTITY`. It is the standard-conforming replacement for `serial`, and `ALWAYS` stops application code from inserting ids by accident.
- **Money** is `numeric(10,2)`, never `float`. Floating point cannot represent 0.10 exactly.
- **Timestamps** are `timestamptz`, which stores an absolute instant.
- **Enumerations** such as order status use `text` plus a `CHECK` constraint. It is easy to change with a migration, unlike a native `ENUM` where removing a value is painful.
- **Foreign keys** are declared everywhere. Referential integrity belongs in the database, not only in application code.
- Every column is `NOT NULL` unless "unknown" is a legitimate value.

```sql
CREATE TABLE customers (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name       text        NOT NULL CHECK (length(trim(name)) > 0),
  email      text        NOT NULL,
  country    text        NOT NULL DEFAULT 'US' CHECK (length(country) = 2),
  created_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT customers_email_lower CHECK (email = lower(email)),
  CONSTRAINT customers_email_key UNIQUE (email)
);

CREATE TABLE products (
  id       bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name     text          NOT NULL,
  category text          NOT NULL,
  price    numeric(10,2) NOT NULL CHECK (price >= 0),
  stock    integer       NOT NULL DEFAULT 0 CHECK (stock >= 0)
);

CREATE TABLE orders (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id bigint        NOT NULL REFERENCES customers (id),
  status      text          NOT NULL DEFAULT 'pending'
              CHECK (status IN ('pending', 'paid', 'shipped', 'cancelled')),
  total       numeric(12,2) NOT NULL DEFAULT 0 CHECK (total >= 0),
  created_at  timestamptz   NOT NULL DEFAULT now()
);

CREATE TABLE order_items (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  order_id   bigint        NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
  product_id bigint        NOT NULL REFERENCES products (id),
  quantity   integer       NOT NULL CHECK (quantity > 0),
  unit_price numeric(10,2) NOT NULL CHECK (unit_price >= 0),
  CONSTRAINT order_items_order_product_key UNIQUE (order_id, product_id)
);

CREATE TABLE stock_reservations (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  order_id   bigint      NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
  product_id bigint      NOT NULL REFERENCES products (id),
  quantity   integer     NOT NULL CHECK (quantity > 0),
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE support_tickets (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  tenant_id   integer     NOT NULL,
  customer_id bigint      NOT NULL REFERENCES customers (id),
  subject     text        NOT NULL,
  status      text        NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'closed')),
  created_at  timestamptz NOT NULL DEFAULT now()
);
```


A few details in that DDL:

- `UNIQUE (order_id, product_id)` on `order_items` means a product appears at most once per order; to buy three, set `quantity = 3`. This prevents duplicate lines.
- `ON DELETE CASCADE` on `order_items.order_id` removes lines when an order is deleted. We deliberately did **not** cascade from `customers` to `orders`: deleting a customer with order history should fail loudly.
- `unit_price` is copied from `products.price` at purchase time. Never join to the current price to compute historical revenue; prices change.
- `support_tickets` exists for the row level security section. It is the only table that carries a `tenant_id`.

Verify the structure with a catalog query (the same one you would use in code review):

```sql
SELECT conrelid::regclass AS table_name, conname, contype
FROM pg_constraint
WHERE connamespace = 'public'::regnamespace AND contype IN ('p', 'f', 'u')
ORDER BY 1::text, contype DESC, conname;
```

Output:

```text
     table_name     |              conname               | contype 
--------------------+------------------------------------+---------
 customers          | customers_email_key                | u
 order_items        | order_items_order_product_key      | u
 customers          | customers_pkey                     | p
 order_items        | order_items_pkey                   | p
 orders             | orders_pkey                        | p
 products           | products_pkey                      | p
 stock_reservations | stock_reservations_pkey            | p
 support_tickets    | support_tickets_pkey               | p
 order_items        | order_items_order_id_fkey          | f
 order_items        | order_items_product_id_fkey        | f
 orders             | orders_customer_id_fkey            | f
 stock_reservations | stock_reservations_order_id_fkey   | f
 stock_reservations | stock_reservations_product_id_fkey | f
 support_tickets    | support_tickets_customer_id_fkey   | f
(14 rows)
```

Common mistakes at this stage:

- Using `serial` or `integer` ids and running out of range years later. Use `bigint` identity from day one.
- Forgetting `NOT NULL`, so that `NULL` quietly leaks into aggregates.
- Storing money in `float`/`double precision`.
- Skipping `CHECK` constraints because "the app validates". Another service, a script, or a late-night `UPDATE` will not.

---

## 3. Indexes

Primary keys and `UNIQUE` constraints already create indexes. PostgreSQL does **not** index foreign key columns automatically, and every join and every cascading delete needs them.

```sql
CREATE INDEX orders_customer_id_idx      ON orders (customer_id);
CREATE INDEX orders_created_at_idx       ON orders (created_at);
CREATE INDEX orders_open_idx             ON orders (created_at) WHERE status IN ('pending', 'paid');
CREATE INDEX order_items_product_id_idx  ON order_items (product_id);
CREATE INDEX products_category_idx       ON products (category);
CREATE INDEX stock_reservations_order_idx ON stock_reservations (order_id);
CREATE INDEX support_tickets_tenant_idx  ON support_tickets (tenant_id, created_at DESC);
```


Notes on the choices:

- `order_items(order_id)` needs no extra index: the composite unique constraint `(order_id, product_id)` already serves lookups by `order_id` (leading column).
- The partial index `orders_open_idx` is small because it only holds unfinished orders, which is what an operations dashboard polls.
- The composite `(tenant_id, created_at DESC)` serves "latest tickets for this tenant" with no sort step.

List what exists:

```sql
SELECT tablename, indexname FROM pg_indexes
WHERE schemaname = 'public' ORDER BY tablename, indexname;
```

Output:

```text
     tablename      |           indexname           
--------------------+-------------------------------
 customers          | customers_email_key
 customers          | customers_pkey
 order_items        | order_items_order_product_key
 order_items        | order_items_pkey
 order_items        | order_items_product_id_idx
 orders             | orders_created_at_idx
 orders             | orders_customer_id_idx
 orders             | orders_open_idx
 orders             | orders_pkey
 products           | products_category_idx
 products           | products_pkey
 stock_reservations | stock_reservations_order_idx
 stock_reservations | stock_reservations_pkey
 support_tickets    | support_tickets_pkey
 support_tickets    | support_tickets_tenant_idx
(15 rows)
```

---

## 4. Seed data

The seed must be realistic enough to make the analytics interesting: customers who sign up in different months, a few heavy buyers and many light ones, a mix of order statuses, and orders that only happen after the customer exists.

```sql
SELECT setseed(0.42);

INSERT INTO customers (name, email, country, created_at)
SELECT 'Customer ' || g,
       'user' || g || '@example.com',
       (ARRAY['US','IN','DE','GB','BR'])[1 + g % 5],
       timestamptz '2025-01-01 09:00+00' + (g * 0.9 || ' days')::interval
FROM generate_series(1, 200) AS g;

INSERT INTO products (name, category, price, stock)
SELECT 'Product ' || g,
       (ARRAY['books','toys','electronics','garden'])[1 + g % 4],
       round((5 + random() * 195)::numeric, 2),
       100 + (g * 7) % 100
FROM generate_series(1, 60) AS g;
```


Orders come next. Squaring `random()` skews the customer pick toward low ids, which gives us a long tail: a handful of heavy buyers and many occasional ones. Each order is placed some days after the customer signed up, always before the end of 2025. The `WHERE g > 0` inside the lateral subquery looks pointless, but it makes the subquery depend on `g`, so `random()` is evaluated once per generated row instead of once for the whole query (a classic `generate_series` trap).

```sql
INSERT INTO orders (customer_id, status, created_at)
SELECT c.id,
       CASE WHEN r.s < 0.60 THEN 'paid'
            WHEN r.s < 0.85 THEN 'shipped'
            WHEN r.s < 0.90 THEN 'pending'
            ELSE 'cancelled' END,
       c.created_at + ((g * 53) % (360 - (c.created_at::date - date '2025-01-01')) || ' days')::interval + ((g % 24) || ' hours')::interval
FROM generate_series(1, 5000) AS g
CROSS JOIN LATERAL (SELECT random() AS s, 1 + floor(200 * power(random(), 2))::int AS cid WHERE g > 0) AS r
JOIN customers c ON c.id = r.cid;

INSERT INTO order_items (order_id, product_id, quantity, unit_price)
SELECT o.id, p.id, 1 + (o.id + p.id) % 3, p.price
FROM orders o
CROSS JOIN LATERAL (
  SELECT id, price FROM products
  ORDER BY (id * 7919 + o.id * 104729) % 1009
  LIMIT 1 + o.id % 4
) AS p;

UPDATE orders o
SET total = s.t
FROM (SELECT order_id, sum(quantity * unit_price) AS t FROM order_items GROUP BY order_id) AS s
WHERE s.order_id = o.id;

INSERT INTO support_tickets (tenant_id, customer_id, subject, status)
SELECT 1 + g % 3, 1 + g % 200, 'Ticket ' || g, CASE WHEN g % 4 = 0 THEN 'closed' ELSE 'open' END
FROM generate_series(1, 30) AS g;

ANALYZE;
```


Real-world tips:

- `INSERT ... SELECT ... generate_series` is the fastest way to build a realistic data set for index and plan experiments. For tens of millions of rows it still loads in seconds to minutes.
- Run `ANALYZE` after a bulk load. Without statistics the planner guesses, and you will chase phantom performance problems.
- The `UPDATE ... FROM (aggregate)` pattern fills the denormalized `orders.total` in one pass. In a live system the total is written by application code inside the same transaction that inserts the items (see section 7).

---

## 5. Sanity checks on the data

Never analyze data you have not sanity-checked. These queries cost milliseconds and catch most loading bugs.

```sql
SELECT 'customers' AS tbl, count(*) FROM customers
UNION ALL SELECT 'products', count(*) FROM products
UNION ALL SELECT 'orders', count(*) FROM orders
UNION ALL SELECT 'order_items', count(*) FROM order_items;
```

Output:

```text
     tbl     | count 
-------------+-------
 customers   |   200
 products    |    60
 orders      |  5000
 order_items | 12500
(4 rows)
```

```sql
SELECT status, count(*) AS orders, round(avg(total), 2) AS avg_total,
       round(100.0 * count(*) / sum(count(*)) OVER (), 1) AS pct
FROM orders GROUP BY status ORDER BY orders DESC;
```

Output:

```text
  status   | orders | avg_total | pct  
-----------+--------+-----------+------
 paid      |   2978 |    482.66 | 59.6
 shipped   |   1250 |    488.05 | 25.0
 cancelled |    530 |    504.62 | 10.6
 pending   |    242 |    499.06 |  4.8
(4 rows)
```

Check that the denormalized total equals the sum of its lines (this should return zero rows) and that no order predates its customer (also zero):

```sql
SELECT o.id, o.total, s.t
FROM orders o JOIN (SELECT order_id, sum(quantity * unit_price) t FROM order_items GROUP BY 1) s ON s.order_id = o.id
WHERE o.total <> s.t;

SELECT count(*) AS orders_before_signup
FROM orders o JOIN customers c ON c.id = o.customer_id
WHERE o.created_at < c.created_at;

SELECT min(created_at)::date AS first_order, max(created_at)::date AS last_order FROM orders;
```

Output:

```text
 id | total | t 
----+-------+---
(0 rows)

 orders_before_signup 
----------------------
                    0
(1 row)

 first_order | last_order 
-------------+------------
 2025-01-02  | 2025-12-27
(1 row)
```

---

## 6. Analytic queries

Each query below answers a question a stakeholder would actually ask. The data excludes cancelled orders from revenue unless noted; define "revenue" once and use it everywhere, otherwise two dashboards will disagree. A convenient trick is a view (`CREATE VIEW paid_orders AS ...`), which section 8 builds on.

### 6.1 Top customers by revenue

```sql
SELECT c.id, c.name, c.country,
       count(*)              AS orders,
       sum(o.total)          AS revenue,
       round(avg(o.total),2) AS avg_order
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE o.status <> 'cancelled'
GROUP BY c.id
ORDER BY revenue DESC
LIMIT 5;
```

Output:

```text
 id |    name    | country | orders |  revenue  | avg_order 
----+------------+---------+--------+-----------+-----------
  1 | Customer 1 | IN      |    324 | 156289.71 |    482.38
  2 | Customer 2 | DE      |    124 |  59717.80 |    481.60
  3 | Customer 3 | GB      |     93 |  49662.75 |    534.01
  5 | Customer 5 | US      |     88 |  44668.13 |    507.59
  4 | Customer 4 | BR      |     81 |  40786.10 |    503.53
(5 rows)
```

`GROUP BY c.id` is allowed while selecting `c.name` and `c.country` because `id` is the primary key, so the other columns are functionally dependent on it. This is a PostgreSQL convenience that keeps queries short.

### 6.2 Monthly revenue

```sql
SELECT date_trunc('month', created_at)::date AS month,
       count(*)      AS orders,
       sum(total)    AS revenue
FROM orders
WHERE status <> 'cancelled'
GROUP BY 1
ORDER BY 1;
```

Output:

```text
   month    | orders |  revenue  
------------+--------+-----------
 2025-01-01 |    101 |  49743.82
 2025-02-01 |    175 |  90789.93
 2025-03-01 |    260 | 130304.28
 2025-04-01 |    328 | 164251.67
 2025-05-01 |    412 | 202644.99
 2025-06-01 |    402 | 200630.02
 2025-07-01 |    494 | 238202.67
 2025-08-01 |    530 | 249957.69
 2025-09-01 |    459 | 217436.21
 2025-10-01 |    467 | 216819.45
 2025-11-01 |    456 | 219738.71
 2025-12-01 |    386 | 187686.41
(12 rows)
```

### 6.3 Month over month growth with `lag`

```sql
WITH monthly AS (
  SELECT date_trunc('month', created_at)::date AS month, sum(total) AS revenue
  FROM orders WHERE status <> 'cancelled' GROUP BY 1
)
SELECT month, revenue,
       lag(revenue) OVER (ORDER BY month) AS prev_revenue,
       round(100.0 * (revenue - lag(revenue) OVER (ORDER BY month))
             / nullif(lag(revenue) OVER (ORDER BY month), 0), 1) AS growth_pct
FROM monthly
ORDER BY month;
```

Output:

```text
   month    |  revenue  | prev_revenue | growth_pct 
------------+-----------+--------------+------------
 2025-01-01 |  49743.82 |              |           
 2025-02-01 |  90789.93 |     49743.82 |       82.5
 2025-03-01 | 130304.28 |     90789.93 |       43.5
 2025-04-01 | 164251.67 |    130304.28 |       26.1
 2025-05-01 | 202644.99 |    164251.67 |       23.4
 2025-06-01 | 200630.02 |    202644.99 |       -1.0
 2025-07-01 | 238202.67 |    200630.02 |       18.7
 2025-08-01 | 249957.69 |    238202.67 |        4.9
 2025-09-01 | 217436.21 |    249957.69 |      -13.0
 2025-10-01 | 216819.45 |    217436.21 |       -0.3
 2025-11-01 | 219738.71 |    216819.45 |        1.3
 2025-12-01 | 187686.41 |    219738.71 |      -14.6
(12 rows)
```

`nullif(..., 0)` turns a zero denominator into `NULL`, so you get `NULL` instead of a "division by zero" error.

### 6.4 Running total

A window `SUM` with an ordered frame gives a cumulative total without a self join.

```sql
WITH monthly AS (
  SELECT date_trunc('month', created_at)::date AS month, sum(total) AS revenue
  FROM orders WHERE status <> 'cancelled' GROUP BY 1
)
SELECT month, revenue,
       sum(revenue) OVER (ORDER BY month) AS running_total,
       round(100.0 * sum(revenue) OVER (ORDER BY month) / sum(revenue) OVER (), 1) AS pct_of_year
FROM monthly
ORDER BY month;
```

Output:

```text
   month    |  revenue  | running_total | pct_of_year 
------------+-----------+---------------+-------------
 2025-01-01 |  49743.82 |      49743.82 |         2.3
 2025-02-01 |  90789.93 |     140533.75 |         6.5
 2025-03-01 | 130304.28 |     270838.03 |        12.5
 2025-04-01 | 164251.67 |     435089.70 |        20.1
 2025-05-01 | 202644.99 |     637734.69 |        29.4
 2025-06-01 | 200630.02 |     838364.71 |        38.7
 2025-07-01 | 238202.67 |    1076567.38 |        49.7
 2025-08-01 | 249957.69 |    1326525.07 |        61.2
 2025-09-01 | 217436.21 |    1543961.28 |        71.2
 2025-10-01 | 216819.45 |    1760780.73 |        81.2
 2025-11-01 | 219738.71 |    1980519.44 |        91.3
 2025-12-01 | 187686.41 |    2168205.85 |       100.0
(12 rows)
```

### 6.5 Seven day moving average of daily revenue

`RANGE` with an interval frame handles missing days correctly (a day with no orders is simply absent, not treated as zero rows inside a `ROWS` frame).

```sql
WITH daily AS (
  SELECT created_at::date AS day, sum(total) AS revenue
  FROM orders WHERE status <> 'cancelled' GROUP BY 1
)
SELECT day, revenue,
       round(avg(revenue) OVER (ORDER BY day RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW), 2) AS moving_avg_7d
FROM daily
ORDER BY day
LIMIT 5;
```

Output:

```text
    day     | revenue | moving_avg_7d 
------------+---------+---------------
 2025-01-02 |  336.33 |        336.33
 2025-01-03 |   66.32 |        201.33
 2025-01-04 |  348.64 |        250.43
 2025-01-05 | 1413.74 |        541.26
 2025-01-06 | 1467.36 |        726.48
(5 rows)
```

### 6.6 Revenue by country with share of total

```sql
SELECT c.country,
       count(DISTINCT c.id)  AS buyers,
       sum(o.total)          AS revenue,
       round(100.0 * sum(o.total) / sum(sum(o.total)) OVER (), 1) AS share_pct
FROM orders o JOIN customers c ON c.id = o.customer_id
WHERE o.status <> 'cancelled'
GROUP BY c.country
ORDER BY revenue DESC;
```

Output:

```text
 country | buyers |  revenue  | share_pct 
---------+--------+-----------+-----------
 IN      |     40 | 524457.14 |      24.2
 DE      |     40 | 435998.18 |      20.1
 GB      |     40 | 422571.38 |      19.5
 BR      |     40 | 399568.49 |      18.4
 US      |     40 | 385610.66 |      17.8
(5 rows)
```

### 6.7 Best selling products per category (top 2 each)

`row_number()` over a partition is the idiom for "top N per group".

```sql
SELECT category, name, units, revenue
FROM (
  SELECT p.category, p.name,
         sum(oi.quantity)                 AS units,
         sum(oi.quantity * oi.unit_price) AS revenue,
         row_number() OVER (PARTITION BY p.category ORDER BY sum(oi.quantity * oi.unit_price) DESC) AS rn
  FROM order_items oi
  JOIN products p ON p.id = oi.product_id
  JOIN orders o   ON o.id = oi.order_id AND o.status <> 'cancelled'
  GROUP BY p.id
) ranked
WHERE rn <= 2
ORDER BY category, rn;
```

Output:

```text
  category   |    name    | units | revenue  
-------------+------------+-------+----------
 books       | Product 52 |   406 | 76884.22
 books       | Product 12 |   360 | 69854.40
 electronics | Product 38 |   384 | 72284.16
 electronics | Product 10 |   367 | 55791.34
 garden      | Product 59 |   442 | 80196.48
 garden      | Product 39 |   431 | 67964.39
 toys        | Product 45 |   524 | 96342.64
 toys        | Product 41 |   553 | 91847.77
(8 rows)
```

### 6.8 Category by country pivot with `FILTER`

```sql
SELECT p.category,
       round(sum(oi.quantity * oi.unit_price) FILTER (WHERE c.country = 'US'), 0) AS us,
       round(sum(oi.quantity * oi.unit_price) FILTER (WHERE c.country = 'IN'), 0) AS "in",
       round(sum(oi.quantity * oi.unit_price) FILTER (WHERE c.country = 'DE'), 0) AS de,
       round(sum(oi.quantity * oi.unit_price), 0) AS all_countries
FROM order_items oi
JOIN products p ON p.id = oi.product_id
JOIN orders o ON o.id = oi.order_id AND o.status <> 'cancelled'
JOIN customers c ON c.id = o.customer_id
GROUP BY p.category
ORDER BY all_countries DESC;
```

Output:

```text
  category   |   us   |   in   |   de   | all_countries 
-------------+--------+--------+--------+---------------
 toys        | 113568 | 140661 | 120779 |        609400
 books       |  92118 | 127657 | 108915 |        528105
 garden      |  88068 | 132942 | 104053 |        515974
 electronics |  91857 | 123198 | 102250 |        514727
(4 rows)
```

### 6.9 Cohort retention

A cohort is the group of customers who signed up in the same month. Retention asks: of the customers in each cohort, how many placed an order in month 0, month 1, month 2, and so on after signup? This is the classic "advanced" interview analytic because it combines `date_trunc`, a self-contained CTE chain, age arithmetic and a pivot.

```sql
WITH cohorts AS (
  SELECT id AS customer_id, date_trunc('month', created_at)::date AS cohort_month
  FROM customers
),
activity AS (
  SELECT DISTINCT o.customer_id, date_trunc('month', o.created_at)::date AS active_month
  FROM orders o WHERE o.status <> 'cancelled'
),
aged AS (
  SELECT c.cohort_month,
         (extract(year FROM age(a.active_month, c.cohort_month)) * 12
          + extract(month FROM age(a.active_month, c.cohort_month)))::int AS month_n,
         c.customer_id
  FROM cohorts c JOIN activity a USING (customer_id)
),
sizes AS (
  SELECT cohort_month, count(*) AS cohort_size FROM cohorts GROUP BY 1
)
SELECT s.cohort_month, s.cohort_size,
       count(DISTINCT a.customer_id) FILTER (WHERE a.month_n = 0) AS m0,
       count(DISTINCT a.customer_id) FILTER (WHERE a.month_n = 1) AS m1,
       count(DISTINCT a.customer_id) FILTER (WHERE a.month_n = 2) AS m2,
       count(DISTINCT a.customer_id) FILTER (WHERE a.month_n = 3) AS m3,
       round(100.0 * count(DISTINCT a.customer_id) FILTER (WHERE a.month_n = 3) / s.cohort_size, 0) AS m3_pct
FROM sizes s LEFT JOIN aged a USING (cohort_month)
GROUP BY s.cohort_month, s.cohort_size
ORDER BY s.cohort_month;
```

Output:

```text
 cohort_month | cohort_size | m0 | m1 | m2 | m3 | m3_pct 
--------------+-------------+----+----+----+----+--------
 2025-01-01   |          34 | 22 | 33 | 33 | 34 |    100
 2025-02-01   |          31 | 18 | 27 | 29 | 28 |     90
 2025-03-01   |          34 | 21 | 27 | 28 | 28 |     82
 2025-04-01   |          33 | 20 | 28 | 26 | 26 |     79
 2025-05-01   |          35 | 24 | 29 | 29 | 33 |     94
 2025-06-01   |          33 | 14 | 31 | 29 | 29 |     88
(6 rows)
```

Read a row as: "of the customers who signed up in that month, this many ordered in the signup month (`m0`), the month after (`m1`), and so on". `m0` is lower than `m1` because a customer who signs up mid-month has only part of that month left to buy in. After that our seed's curve is roughly flat; real data usually decays. The important part is the pattern.

### 6.10 Customers who never ordered (anti-join)

```sql
SELECT c.id, c.name, c.created_at::date AS signed_up
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)
ORDER BY c.id
LIMIT 5;
```

Output:

```text
 id | name | signed_up 
----+------+-----------
(0 rows)
```

`NOT EXISTS` is the safe anti-join form. `NOT IN (subquery)` returns nothing at all if the subquery produces even one `NULL`.

### 6.11 Repeat purchase rate

```sql
WITH per_customer AS (
  SELECT customer_id, count(*) AS n FROM orders WHERE status <> 'cancelled' GROUP BY 1
)
SELECT count(*)                                         AS buyers,
       count(*) FILTER (WHERE n >= 2)                    AS repeat_buyers,
       round(100.0 * count(*) FILTER (WHERE n >= 2) / count(*), 1) AS repeat_rate_pct,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY n)    AS median_orders,
       max(n)                                            AS max_orders
FROM per_customer;
```

Output:

```text
 buyers | repeat_buyers | repeat_rate_pct | median_orders | max_orders 
--------+---------------+-----------------+---------------+------------
    200 |           200 |           100.0 |            17 |        324
(1 row)
```

### 6.12 Order value distribution (percentiles)

```sql
SELECT round(min(total), 2) AS min,
       round(percentile_cont(0.25) WITHIN GROUP (ORDER BY total)::numeric, 2) AS p25,
       round(percentile_cont(0.50) WITHIN GROUP (ORDER BY total)::numeric, 2) AS median,
       round(percentile_cont(0.90) WITHIN GROUP (ORDER BY total)::numeric, 2) AS p90,
       round(max(total), 2) AS max,
       round(avg(total), 2) AS mean
FROM orders WHERE status <> 'cancelled';
```

Output:

```text
 min  |  p25   | median |  p90   |   max   |  mean  
------+--------+--------+--------+---------+--------
 8.66 | 218.24 | 445.23 | 899.34 | 1651.96 | 485.06
(1 row)
```

### 6.13 Pareto: which customers make 50 percent of revenue?

A cumulative share over customers ranked by revenue answers "how concentrated is our business?".

```sql
WITH rev AS (
  SELECT customer_id, sum(total) AS revenue
  FROM orders WHERE status <> 'cancelled' GROUP BY 1
),
ranked AS (
  SELECT customer_id, revenue,
         sum(revenue) OVER (ORDER BY revenue DESC) / sum(revenue) OVER () AS cum_share,
         row_number() OVER (ORDER BY revenue DESC) AS rank
  FROM rev
)
SELECT count(*) AS customers_for_half_of_revenue,
       (SELECT count(*) FROM rev) AS total_buyers
FROM ranked WHERE cum_share <= 0.5;
```

Output:

```text
 customers_for_half_of_revenue | total_buyers 
-------------------------------+--------------
                            45 |          200
(1 row)
```

### 6.14 Days between first and second order

```sql
WITH numbered AS (
  SELECT customer_id, created_at,
         row_number() OVER (PARTITION BY customer_id ORDER BY created_at) AS n
  FROM orders WHERE status <> 'cancelled'
)
SELECT count(*) AS customers_with_2_orders,
       round(avg(extract(epoch FROM (second.created_at - first.created_at)) / 86400)::numeric, 1) AS avg_days_to_second,
       round((percentile_cont(0.5) WITHIN GROUP (ORDER BY extract(epoch FROM (second.created_at - first.created_at)) / 86400))::numeric, 1) AS median_days
FROM numbered first
JOIN numbered second ON second.customer_id = first.customer_id AND second.n = 2
WHERE first.n = 1;
```

Output:

```text
 customers_with_2_orders | avg_days_to_second | median_days 
-------------------------+--------------------+-------------
                     200 |               15.3 |        10.2
(1 row)
```

### 6.15 Low stock versus recent demand

```sql
WITH demand AS (
  SELECT oi.product_id, sum(oi.quantity) AS sold_since_oct
  FROM order_items oi
  JOIN orders o ON o.id = oi.order_id AND o.status <> 'cancelled'
  WHERE o.created_at >= '2025-10-01'
  GROUP BY oi.product_id
)
SELECT p.id, p.name, p.stock, coalesce(d.sold_since_oct, 0) AS sold_since_oct,
       CASE WHEN p.stock < coalesce(d.sold_since_oct, 0) THEN 'reorder' ELSE 'ok' END AS action
FROM products p LEFT JOIN demand d ON d.product_id = p.id
ORDER BY p.stock - coalesce(d.sold_since_oct, 0)
LIMIT 5;
```

Output:

```text
 id |    name    | stock | sold_since_oct | action  
----+------------+-------+----------------+---------
 46 | Product 46 |   122 |            168 | reorder
 43 | Product 43 |   101 |            143 | reorder
 45 | Product 45 |   115 |            138 | reorder
 59 | Product 59 |   113 |            133 | reorder
 44 | Product 44 |   108 |            127 | reorder
(5 rows)
```

A product is flagged for reordering when its stock is lower than what was sold since October. (The seed's stock numbers are arbitrary, so this is only to show the query shape: aggregate demand in a CTE first, then `LEFT JOIN` so products with zero sales still appear.)

### 6.16 Average basket and items per order

```sql
SELECT round(avg(items), 2) AS avg_lines_per_order,
       round(avg(units), 2) AS avg_units_per_order,
       round(avg(value), 2) AS avg_order_value
FROM (
  SELECT o.id, count(*) AS items, sum(oi.quantity) AS units, sum(oi.quantity * oi.unit_price) AS value
  FROM orders o JOIN order_items oi ON oi.order_id = o.id
  WHERE o.status <> 'cancelled'
  GROUP BY o.id
) t;
```

Output:

```text
 avg_lines_per_order | avg_units_per_order | avg_order_value 
---------------------+---------------------+-----------------
                2.49 |                4.97 |          485.06
(1 row)
```

### 6.17 Products frequently bought together

A self join on `order_items` counts pairs that share an order. The `a.product_id < b.product_id` condition counts each pair once.

```sql
SELECT a.product_id AS product_a, b.product_id AS product_b, count(*) AS together
FROM order_items a
JOIN order_items b ON b.order_id = a.order_id AND a.product_id < b.product_id
GROUP BY 1, 2
ORDER BY together DESC, 1, 2
LIMIT 5;
```

Output:

```text
 product_a | product_b | together 
-----------+-----------+----------
         8 |        41 |      185
        10 |        43 |      185
        11 |        44 |      185
        12 |        45 |      185
         9 |        42 |      184
(5 rows)
```

---

## 7. A stock reservation transaction with locking

The hardest correctness problem in an e-commerce database is **overselling**: two customers buy the last item at the same instant. Check-then-act code (`SELECT stock`, decide in the application, `UPDATE stock`) is a race condition, because both sessions can read `stock = 5` before either writes.

The fix is to make the check and the write one atomic step guarded by a row lock. We encapsulate it in a function that every checkout path calls.

First, a product with very little stock so the effect is easy to see:

```sql
INSERT INTO products (name, category, price, stock)
VALUES ('Limited Edition Mug', 'toys', 19.90, 5)
RETURNING id, name, stock;
```

Output:

```text
 id |        name         | stock 
----+---------------------+-------
 61 | Limited Edition Mug |     5
(1 row)

INSERT 0 1
```

```sql
CREATE FUNCTION reserve_stock(p_order_id bigint, p_product_id bigint, p_qty integer)
RETURNS void
LANGUAGE plpgsql AS $$
DECLARE
  v_stock integer;
BEGIN
  -- Lock the product row. Concurrent callers for the same product queue up here.
  SELECT stock INTO v_stock FROM products WHERE id = p_product_id FOR UPDATE;

  IF NOT FOUND THEN
    RAISE EXCEPTION 'product % does not exist', p_product_id USING ERRCODE = 'P0002';
  END IF;

  IF v_stock < p_qty THEN
    RAISE EXCEPTION 'insufficient stock for product %: have %, need %', p_product_id, v_stock, p_qty
      USING ERRCODE = 'check_violation';
  END IF;

  UPDATE products SET stock = stock - p_qty WHERE id = p_product_id;
  INSERT INTO stock_reservations (order_id, product_id, quantity) VALUES (p_order_id, p_product_id, p_qty);
END $$;
```


`SELECT ... FOR UPDATE` takes a row level lock. A second session running the same statement on the same row waits until the first transaction commits or rolls back, and then it reads the **new** committed value. That is the whole trick.

Now a complete checkout as one transaction: create the order, add its lines at the current price, reserve stock for each line, set the total, commit. If any step fails, everything rolls back (stock is not decremented, no half-created order).

```sql
BEGIN;

INSERT INTO orders (customer_id, status) VALUES (7, 'pending') RETURNING id AS new_order_id \gset

INSERT INTO order_items (order_id, product_id, quantity, unit_price)
SELECT :new_order_id, p.id, v.qty, p.price
FROM (VALUES (61::bigint, 2), (7::bigint, 1)) AS v(product_id, qty)
JOIN products p ON p.id = v.product_id;

SELECT reserve_stock(:new_order_id, product_id, quantity) FROM order_items WHERE order_id = :new_order_id;

UPDATE orders
SET total = (SELECT sum(quantity * unit_price) FROM order_items WHERE order_id = :new_order_id)
WHERE id = :new_order_id
RETURNING id, status, total;

COMMIT;
```

Output:

```text
BEGIN
INSERT 0 1
INSERT 0 2
 reserve_stock 
---------------
 
 
(2 rows)

  id  | status  | total  
------+---------+--------
 5001 | pending | 140.52
(1 row)

UPDATE 1
COMMIT
```

`\gset` is a `psql` feature: it stores the returned `id` in the client variable `new_order_id`, which later statements read as `:new_order_id`. In application code you would hold the id in a variable and pass it as a bind parameter.

Check the stock and the reservation rows:

```sql
SELECT id, name, stock FROM products WHERE id = 61;
SELECT order_id, product_id, quantity FROM stock_reservations ORDER BY id;
```

Output:

```text
 id |        name         | stock 
----+---------------------+-------
 61 | Limited Edition Mug |     3
(1 row)

 order_id | product_id | quantity 
----------+------------+----------
     5001 |          7 |        1
     5001 |         61 |        2
(2 rows)
```

Now try to buy 4 of a product that has 3 left. The function raises, the transaction aborts, and nothing changes:

```sql
BEGIN;
INSERT INTO orders (customer_id, status) VALUES (8, 'pending') RETURNING id AS bad_order_id \gset
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES (:bad_order_id, 61, 4, 19.90);
SELECT reserve_stock(:bad_order_id, 61, 4);
ROLLBACK;

SELECT id, stock FROM products WHERE id = 61;
SELECT count(*) AS orders_for_customer_8_today FROM orders WHERE customer_id = 8 AND created_at::date = current_date;
```

Output:

```text
BEGIN
INSERT 0 1
INSERT 0 1
ERROR:  insufficient stock for product 61: have 3, need 4
ROLLBACK
 id | stock 
----+-------
 61 |     3
(1 row)

 orders_for_customer_8_today 
-----------------------------
                           0
(1 row)
```

After the error, `psql` reports that the transaction is aborted until `ROLLBACK`; our explicit `ROLLBACK` ends it. The order row created at the start was rolled back too, so no orphan order exists.

### The race, demonstrated with two sessions

The following was run with two `psql` sessions against a copy of the database where product 61 has 3 units in stock. Session A reserves 2 units and holds the transaction open for three seconds before committing; session B starts one second later and asks for 2 units as well.

Session A (`reserve_stock(1, 61, 2)`, then sleeps and commits):

```text
[A] BEGIN
A reserved 2 units at +0.0s
A committed at +3.1s
```

Session B (started one second after A, same call):

```text
[B] BEGIN
[B] asking for 2 units...
ERROR:  insufficient stock for product 61: have 1, need 2
CONTEXT:  PL/pgSQL function reserve_stock(bigint,bigint,integer) line 13 at RAISE
[B] transaction aborted, rolling back
B finished at +2.0s
```

Final state:

```text
 id | stock 
----+-------
 61 |     1

 order_id | product_id | quantity 
----------+------------+----------
        1 |         61 |        2
```

Timeline: A took the row lock at t=0 and held it for 3 seconds. B asked at t=1, and its `SELECT ... FOR UPDATE` blocked. A committed at t=3.1; B resumed, re-read `stock = 1` and raised. B's own timer started one second after A's, hence "+2.0s" on B's clock for the same wall-clock moment as A's +3.1s.


Session B did not fail immediately and did not read a stale value. It waited on the row lock held by session A, and after A committed it re-read `stock = 1` and correctly refused. Total stock sold never exceeds stock available.

### An alternative without explicit locks

For a simple counter, one atomic `UPDATE` with a guard condition does the same job with a shorter lock window:

```sql
UPDATE products SET stock = stock - 2 WHERE id = 61 AND stock >= 2 RETURNING id, stock;
UPDATE products SET stock = stock - 2 WHERE id = 61 AND stock >= 2 RETURNING id, stock;
```

Output:

```text
 id | stock 
----+-------
 61 |     1
(1 row)

UPDATE 1
 id | stock 
----+-------
(0 rows)

UPDATE 0
```

The first statement succeeded (3 down to 1). The second matched zero rows because `stock >= 2` is false, so the application checks "rows affected = 0" and reports "out of stock". The `CHECK (stock >= 0)` constraint is the last line of defense: even buggy code cannot drive stock negative. Reach for the explicit `FOR UPDATE` function when you must do several things under the same lock (check rules, write a reservation row, and so on).

Deadlock warning: if one checkout reserves product 3 then product 9 and another reserves 9 then 3, each can wait for the other forever, and PostgreSQL will abort one with `deadlock detected`. Always lock rows in a consistent order, for example `ORDER BY product_id`, and retry on SQLSTATE `40P01`.

Restore the stock for the later sections (we want the dashboard numbers below to be independent of this experiment):

```sql
UPDATE products SET stock = 5 WHERE id = 61;
DELETE FROM stock_reservations;
```


---

## 8. A materialized view for the dashboard

The monthly revenue query scans every order. For a dashboard that 500 people refresh all day, compute it once and store the result. A materialized view is a table-like snapshot of a query that you refresh on demand.

```sql
CREATE MATERIALIZED VIEW mv_monthly_revenue AS
SELECT date_trunc('month', created_at)::date AS month,
       count(*)                  AS orders,
       sum(total)                AS revenue,
       count(DISTINCT customer_id) AS buyers
FROM orders
WHERE status <> 'cancelled'
GROUP BY 1
WITH DATA;

CREATE UNIQUE INDEX mv_monthly_revenue_month_idx ON mv_monthly_revenue (month);

SELECT * FROM mv_monthly_revenue ORDER BY month DESC LIMIT 3;
```

Output:

```text
SELECT 13
CREATE INDEX
   month    | orders |  revenue  | buyers 
------------+--------+-----------+--------
 2026-12-01 |      1 |    140.52 |      1
 2025-12-01 |    386 | 187686.41 |    162
 2025-11-01 |    456 | 219738.71 |    171
(3 rows)
```

The unique index is not decoration: it is required for `REFRESH MATERIALIZED VIEW CONCURRENTLY`, the variant that does not block readers.

A materialized view is a **snapshot**. New orders do not appear until you refresh:

```sql
INSERT INTO orders (customer_id, status, total, created_at) VALUES (1, 'paid', 100.00, '2026-01-05 10:00+00');

SELECT count(*) AS months_in_view_before FROM mv_monthly_revenue;

REFRESH MATERIALIZED VIEW CONCURRENTLY mv_monthly_revenue;

SELECT count(*) AS months_in_view_after FROM mv_monthly_revenue;
SELECT * FROM mv_monthly_revenue ORDER BY month DESC LIMIT 2;
```

Output:

```text
INSERT 0 1
 months_in_view_before 
-----------------------
                    13
(1 row)

REFRESH MATERIALIZED VIEW
 months_in_view_after 
----------------------
                   14
(1 row)

   month    | orders | revenue | buyers 
------------+--------+---------+--------
 2026-12-01 |      1 |  140.52 |      1
 2026-01-01 |      1 |  100.00 |      1
(2 rows)
```

In production, schedule the refresh with `pg_cron` or an external scheduler (a Kubernetes CronJob, a Celery beat task) at a cadence that matches how stale the dashboard may be. `CONCURRENTLY` takes longer and uses more memory than a plain refresh because it builds a new copy and diffs it, but readers are never blocked.

Common mistakes: forgetting that the view is stale, refreshing without `CONCURRENTLY` during business hours (takes an `ACCESS EXCLUSIVE` lock and blocks every reader), and trying `CONCURRENTLY` without a unique index (error: `cannot refresh materialized view concurrently`).

---

## 9. Row level security: a tenant example

Suppose the support tool is multi-tenant: three companies share the `support_tickets` table, and the application must never show company 1's tickets to company 2. Filtering with `WHERE tenant_id = ?` in every query works until someone forgets it once. Row level security (RLS) moves the rule into the database so it cannot be forgotten.

```sql
CREATE ROLE capstone_app LOGIN PASSWORD 'change-me-in-real-life';
GRANT SELECT, INSERT, UPDATE ON support_tickets TO capstone_app;
GRANT USAGE ON SEQUENCE support_tickets_id_seq TO capstone_app;
GRANT SELECT (id, name) ON customers TO capstone_app;

ALTER TABLE support_tickets ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON support_tickets
  USING      (tenant_id = current_setting('app.tenant_id', true)::int)
  WITH CHECK (tenant_id = current_setting('app.tenant_id', true)::int);
```


`current_setting('app.tenant_id', true)` reads a custom session variable; the second argument `true` means "return NULL if unset" instead of raising an error. A `NULL` tenant matches nothing, so a connection that forgets to set the tenant sees **zero rows** (fail closed).

The application sets the variable once per transaction. We simulate it with `SET LOCAL` inside a transaction while acting as the restricted role:

```sql
SELECT tenant_id, count(*) AS tickets FROM support_tickets GROUP BY 1 ORDER BY 1;

SET ROLE capstone_app;

SELECT count(*) AS tickets_without_tenant FROM support_tickets;

BEGIN;
SET LOCAL app.tenant_id = '2';
SELECT id, tenant_id, subject FROM support_tickets ORDER BY id LIMIT 3;
SELECT count(*) AS tenant2_visible FROM support_tickets;
COMMIT;

BEGIN;
SET LOCAL app.tenant_id = '2';
INSERT INTO support_tickets (tenant_id, customer_id, subject) VALUES (1, 5, 'wrong tenant');
ROLLBACK;

BEGIN;
SET LOCAL app.tenant_id = '2';
UPDATE support_tickets SET status = 'closed' WHERE tenant_id = 1;
ROLLBACK;

RESET ROLE;
```

Output:

```text
 tenant_id | tickets 
-----------+---------
         1 |      10
         2 |      10
         3 |      10
(3 rows)

SET
 tickets_without_tenant 
------------------------
                      0
(1 row)

BEGIN
SET
 id | tenant_id | subject  
----+-----------+----------
  1 |         2 | Ticket 1
  4 |         2 | Ticket 4
  7 |         2 | Ticket 7
(3 rows)

 tenant2_visible 
-----------------
              10
(1 row)

COMMIT
BEGIN
SET
ERROR:  new row violates row-level security policy for table "support_tickets"
ROLLBACK
BEGIN
SET
UPDATE 0
ROLLBACK
RESET
```

Reading the results:

- Without a tenant set, the role sees 0 tickets.
- With tenant 2, it sees only tenant 2's rows.
- Inserting a row for tenant 1 while acting as tenant 2 fails the `WITH CHECK` clause: `new row violates row-level security policy`.
- Updating tenant 1's rows while acting as tenant 2 silently affects **0** rows: the policy hides them, so there is nothing to update.

Important caveats you must know:

1. Superusers and roles with `BYPASSRLS` ignore policies. Table owners also bypass them unless you run `ALTER TABLE ... FORCE ROW LEVEL SECURITY`. Never connect your application as the owner or as a superuser.
2. With a connection pool in transaction mode, use `SET LOCAL` (transaction scoped) or `set_config('app.tenant_id', '2', true)`. A plain `SET` leaks the tenant to the next client that reuses the connection.
3. The policy expression runs on every row access. Index `tenant_id` (we did) and keep the expression simple.

---

## 10. Backup and restore walkthrough

A backup you have never restored is a hope, not a backup. The check below dumps the capstone database in custom format, restores it into a brand new database, and compares content with a checksum.

Dump the database in custom format and inspect the archive:

```bash
pg_dump -Fc -d capstone -f cap.dump
ls -l cap.dump
pg_restore -l cap.dump | grep -c "TABLE DATA"
```

Output:

```text
-rw-r--r--  1 me  staff  161772 cap.dump
6
```

Restore into a brand new database (in parallel with two jobs, ignoring ownership because the role names may differ on the target server):

```bash
createdb capstone_restored
pg_restore -d capstone_restored -j 2 --no-owner --no-privileges cap.dump
echo "restore exit=$?"
```

Output:

```text
restore exit=0
```

Verify the content with row counts and an order-independent checksum, in both databases:

```sql
SELECT 'orders' AS t, count(*), md5(string_agg(o::text, ',' ORDER BY id)) FROM orders o
UNION ALL SELECT 'order_items', count(*), md5(string_agg(i::text, ',' ORDER BY id)) FROM order_items i
UNION ALL SELECT 'products', count(*), md5(string_agg(p::text, ',' ORDER BY id)) FROM products p
ORDER BY 1;
```

Output (identical in `capstone` and `capstone_restored`):

```text
      t      | count |               md5                
-------------+-------+----------------------------------
 order_items | 12502 | 740a7b6f6e7f16b619bb8f34de9a2ab7
 orders      |  5002 | 8845d39327e63dcbbf7fa8120ddd94b8
 products    |    61 | 675eacb0d4d5fd1feb7a2a1f4d5d779f
(3 rows)
```

The materialized view (14 rows), the RLS flag on `support_tickets`, and all indexes came back as well.

A real gotcha we hit while writing this: our first comparison reported a **different** checksum for `orders`. The data was identical; the difference was the *text rendering* of `timestamptz`. The source database had `ALTER DATABASE capstone SET timezone = 'UTC'`, but that per-database setting is not part of a plain `pg_dump` (it is included with `--create`, or by `pg_dumpall`), so the restored database defaulted to the server zone and printed the same instants as `+05:30`. Running both checksums with `PGOPTIONS="-c timezone=UTC"` made them match. When you compare databases, pin the time zone, or compare `created_at::timestamptz AT TIME ZONE 'UTC'` explicitly.


Operational points from the walkthrough:

- `-Fc` (custom format) is compressed and lets `pg_restore` restore tables selectively and in parallel (`-j`).
- A plain `pg_dump` does **not** include roles; they live at the cluster level. Dump them with `pg_dumpall --globals-only` and restore them first, or restoring with ownership fails.
- The checksum compares content, not just row counts. Row counts alone would not catch a column that restored with different values.
- For a database that must survive a disaster with minimal data loss, `pg_dump` is not enough; combine base backups with WAL archiving for point in time recovery (see note 16).

---

## 11. Checking a query plan

The analytic queries above ran instantly on 10,000 rows. The point of an index shows up as data grows, but you can already see the plan change. `EXPLAIN (ANALYZE)` runs the query and shows what the planner actually did. We turn timing off so the output is stable.

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT count(*), sum(total) FROM orders WHERE customer_id = 7;
```

Output:

```text
                                      QUERY PLAN                                      
--------------------------------------------------------------------------------------
 Aggregate (actual rows=1.00 loops=1)
   Buffers: shared hit=62
   ->  Bitmap Heap Scan on orders (actual rows=60.00 loops=1)
         Recheck Cond: (customer_id = 7)
         Heap Blocks: exact=60
         Buffers: shared hit=62
         ->  Bitmap Index Scan on orders_customer_id_idx (actual rows=119.00 loops=1)
               Index Cond: (customer_id = 7)
               Index Searches: 1
               Buffers: shared hit=2
(10 rows)
```

Now remove the index inside a transaction (DDL is transactional in PostgreSQL) and look again, then roll back so the index returns:

```sql
BEGIN;
DROP INDEX orders_customer_id_idx;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT count(*), sum(total) FROM orders WHERE customer_id = 7;
ROLLBACK;
```

Output:

```text
BEGIN
DROP INDEX
                      QUERY PLAN                      
------------------------------------------------------
 Aggregate (actual rows=1.00 loops=1)
   Buffers: shared hit=82
   ->  Seq Scan on orders (actual rows=60.00 loops=1)
         Filter: (customer_id = 7)
         Rows Removed by Filter: 4942
         Buffers: shared hit=82
 Planning:
   Buffers: shared hit=5
(8 rows)

ROLLBACK
```

With the index the planner chooses a `Bitmap Heap Scan` / `Index Scan` and touches only the pages that hold customer 7's rows; without it, a `Seq Scan` reads the whole table and discards most of it (`Rows Removed by Filter`). At 10,000 rows both are fast. At 100 million rows the sequential scan is the difference between milliseconds and minutes.

---

## 12. Where to take it next

- Partition `orders` by month (note 14) once it passes tens of millions of rows, and automate partition creation.
- Move the RLS tenant id into a JWT claim set by your API layer at the start of every transaction (note 17).
- Add `pg_stat_statements` and a slow query log (note 14) and review the top queries weekly.
- Create separate roles for the app, the migration tool and analysts (note 15).
- Add PITR (note 16) and rehearse a restore quarterly.
- Build the application: a REST API on `orders`, `order_items` and `reserve_stock()`, with the queries from section 6 as reporting endpoints.

---

## Quick Cheat Sheet

| Task | Pattern |
|---|---|
| Surrogate key | `id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY` |
| Money | `numeric(10,2)`, never `float` |
| Enum-like column | `text CHECK (status IN (...))` |
| Index every FK | `CREATE INDEX ON child (parent_id)` |
| Top N per group | `row_number() OVER (PARTITION BY g ORDER BY x DESC)` then `WHERE rn <= N` |
| Running total | `sum(x) OVER (ORDER BY d)` |
| Previous row | `lag(x) OVER (ORDER BY d)` |
| Percentile / median | `percentile_cont(0.5) WITHIN GROUP (ORDER BY x)` |
| Conditional aggregate | `sum(x) FILTER (WHERE cond)` |
| Anti-join | `WHERE NOT EXISTS (SELECT 1 ...)` |
| Month bucket | `date_trunc('month', ts)` |
| Cohort age | `age(active_month, cohort_month)` |
| Avoid overselling | `SELECT ... FOR UPDATE` or `UPDATE ... WHERE stock >= n` |
| Snapshot for dashboards | `CREATE MATERIALIZED VIEW` + unique index + `REFRESH ... CONCURRENTLY` |
| Tenant isolation | `ENABLE ROW LEVEL SECURITY` + `CREATE POLICY ... USING (...) WITH CHECK (...)` |
| Backup | `pg_dump -Fc db -f db.dump`, restore with `pg_restore -d newdb` |
| See the plan | `EXPLAIN (ANALYZE, BUFFERS) query` |
| Rollback-able experiment | `BEGIN; ... ; ROLLBACK;` |

---

## Practice Questions

These are interview-style SQL questions on the capstone schema. Each answer was executed against the capstone database; the output is real.

**1. Write a query for the second highest distinct order total, and explain why `LIMIT 1 OFFSET 1` is not always right.**

<details><summary>Answer</summary>

`ORDER BY total DESC LIMIT 1 OFFSET 1` returns the second **row**, which is wrong when several orders share the top total. Rank the **distinct** values instead:

```sql
SELECT total AS second_highest
FROM (SELECT DISTINCT total FROM orders WHERE status <> 'cancelled') t
ORDER BY total DESC
OFFSET 1 LIMIT 1;

SELECT total
FROM (SELECT total, dense_rank() OVER (ORDER BY total DESC) AS r FROM orders WHERE status <> 'cancelled') t
WHERE r = 2
GROUP BY total;
```

Output:

```text
 second_highest 
----------------
        1569.79
(1 row)

  total  
---------
 1569.79
(1 row)
```

`dense_rank()` (no gaps after ties) is the general form and extends to "third highest per category" with `PARTITION BY`. `rank()` would skip numbers after ties; `row_number()` would break ties arbitrarily.

</details>

**2. Which customers placed at least 3 non-cancelled orders in the same calendar month? Why `HAVING` and not `WHERE`?**

<details><summary>Answer</summary>

`WHERE` filters rows **before** grouping, so it cannot reference an aggregate like `count(*)`. `HAVING` filters groups **after** aggregation.

```sql
SELECT customer_id, date_trunc('month', created_at)::date AS month, count(*) AS orders
FROM orders
WHERE status <> 'cancelled'
GROUP BY customer_id, date_trunc('month', created_at)
HAVING count(*) >= 3
ORDER BY orders DESC, customer_id
LIMIT 5;
```

Output:

```text
 customer_id |   month    | orders 
-------------+------------+--------
           1 | 2025-08-01 |     39
           1 | 2025-10-01 |     34
           1 | 2025-05-01 |     31
           1 | 2025-07-01 |     28
           1 | 2025-06-01 |     27
(5 rows)
```

Use `WHERE` for row conditions (cheap, can use indexes) and `HAVING` only for conditions on aggregates.

</details>

**3. A table has accidental duplicate rows. Delete the duplicates but keep the one with the lowest id.**

<details><summary>Answer</summary>

Number the rows inside each duplicate group and delete everything after the first:

```sql
CREATE TEMP TABLE dup_demo (id int, email text);
INSERT INTO dup_demo VALUES (1,'a@x.com'),(2,'a@x.com'),(3,'b@x.com'),(4,'a@x.com'),(5,'b@x.com'),(6,'c@x.com');

DELETE FROM dup_demo
WHERE id IN (
  SELECT id FROM (
    SELECT id, row_number() OVER (PARTITION BY email ORDER BY id) AS rn FROM dup_demo
  ) t
  WHERE rn > 1
);

SELECT * FROM dup_demo ORDER BY id;
```

Output:

```text
CREATE TABLE
INSERT 0 6
DELETE 3
 id |  email  
----+---------
  1 | a@x.com
  3 | b@x.com
  6 | c@x.com
(3 rows)
```

Afterwards add `UNIQUE (email)` so it cannot happen again. If the table has no id column, use `ctid` (the physical row address) in place of `id`, but do it inside a transaction and only once.

</details>

**4. What does `NOT IN (subquery)` do if the subquery returns a `NULL`, and what should you use instead?**

<details><summary>Answer</summary>

`x NOT IN (1, 2, NULL)` evaluates to `NULL` (unknown) for every `x` that is not 1 or 2, so the row is filtered out. The query silently returns nothing.

```sql
SELECT count(*) AS with_not_in
FROM (VALUES (1), (2), (3)) AS t(x)
WHERE x NOT IN (SELECT y FROM (VALUES (1), (NULL::int)) AS s(y));

SELECT count(*) AS with_not_exists
FROM (VALUES (1), (2), (3)) AS t(x)
WHERE NOT EXISTS (SELECT 1 FROM (VALUES (1), (NULL::int)) AS s(y) WHERE s.y = t.x);
```

Output:

```text
 with_not_in 
-------------
           0
(1 row)

 with_not_exists 
-----------------
               2
(1 row)
```

`NOT EXISTS` treats `NULL` correctly and usually plans as an efficient anti-join.

</details>

**5. Why can a "running total" with `ORDER BY` give surprising results when there are ties, and how do you fix it?**

<details><summary>Answer</summary>

With only `ORDER BY`, the default frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. `RANGE` treats rows with equal sort values as **peers** and includes all of them, so tied rows all show the same running total. Use `ROWS` (and a unique tiebreaker) for a strict row-by-row total.

```sql
SELECT d, amount,
       sum(amount) OVER (ORDER BY d)                                          AS range_default,
       sum(amount) OVER (ORDER BY d ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS rows_frame
FROM (VALUES (1, 10), (2, 20), (2, 30), (3, 40)) AS t(d, amount)
ORDER BY d, amount;
```

Output:

```text
 d | amount | range_default | rows_frame 
---+--------+---------------+------------
 1 |     10 |            10 |         10
 2 |     20 |            60 |         30
 2 |     30 |            60 |         60
 3 |     40 |           100 |        100
(4 rows)
```

Both rows with `d = 2` show 60 under the default frame, while the `ROWS` frame gives 30 and then 60. Which of the two tied rows gets 30 is not guaranteed unless you add a unique column to the window's `ORDER BY` (for example `ORDER BY d, id`), so always include a tiebreaker in running totals.

</details>

**6. How do you prevent two customers from buying the last unit of a product?**

<details><summary>Answer</summary>

Make "check availability" and "decrement" a single atomic step. Two correct options:

1. A guarded update, checking rows affected (zero rows returned means sold out):

```sql
UPDATE products SET stock = stock - 1 WHERE id = 61 AND stock >= 1 RETURNING stock;
```

2. `SELECT ... FOR UPDATE` inside a transaction (as in `reserve_stock()` in section 7) when more work must happen under the same lock.

Backstop with `CHECK (stock >= 0)`. Wrong answers: reading `stock` in application code and then updating (a race), or `SERIALIZABLE` without retry logic (it is correct but aborts transactions, so the app must retry on SQLSTATE `40001`).

Try it on the Limited Edition Mug (stock 5 after our reset):

```sql
UPDATE products SET stock = stock - 1 WHERE id = 61 AND stock >= 1 RETURNING id, stock;
```

Output:

```text
 id | stock 
----+-------
 61 |     4
(1 row)

UPDATE 1
```

</details>

**7. For each customer, return their most recent order and whether it was cancelled. Show three customers.**

<details><summary>Answer</summary>

`DISTINCT ON` is PostgreSQL's concise "first row per group":

```sql
SELECT DISTINCT ON (customer_id) customer_id, id AS order_id, status, created_at::date AS ordered_on
FROM orders
ORDER BY customer_id, created_at DESC
LIMIT 3;
```

Output:

```text
 customer_id | order_id | status | ordered_on 
-------------+----------+--------+------------
           1 |     5003 | paid   | 2026-01-05
           2 |      385 | paid   | 2025-12-26
           3 |     4890 | paid   | 2025-12-15
(3 rows)
```

The `ORDER BY` must start with the `DISTINCT ON` expression(s); the extra sort key decides which row per group survives. The portable alternative is `row_number() OVER (PARTITION BY customer_id ORDER BY created_at DESC) = 1` in a subquery.

</details>

**8. Find the longest streak of consecutive days on which customer 1 placed at least one order (gaps and islands).**

<details><summary>Answer</summary>

Subtract a row number from the date. Consecutive days produce the same constant, which identifies an "island":

```sql
WITH days AS (
  SELECT DISTINCT created_at::date AS d FROM orders WHERE customer_id = 1 AND status <> 'cancelled'
),
islands AS (
  SELECT d, d - (row_number() OVER (ORDER BY d))::int AS grp FROM days
)
SELECT min(d) AS streak_start, max(d) AS streak_end, count(*) AS days
FROM islands
GROUP BY grp
ORDER BY days DESC, streak_start
LIMIT 3;
```

Output:

```text
 streak_start | streak_end | days 
--------------+------------+------
 2025-05-02   | 2025-05-10 |    9
 2025-10-08   | 2025-10-16 |    9
 2025-08-02   | 2025-08-09 |    8
(3 rows)
```

The trick works because within an island both `d` and `row_number()` grow by one per row, so their difference stays constant; a gap makes the difference jump.

</details>

**9. A query filters `WHERE lower(email) = 'user5@example.com'` and is slow even though `email` has a unique index. Why, and what are two fixes?**

<details><summary>Answer</summary>

The index is on `email`, not on `lower(email)`. A function applied to the column prevents the planner from using a plain index on it. Fixes:

1. Create an expression index: `CREATE INDEX customers_email_lower_idx ON customers (lower(email));` (the query must use exactly `lower(email)`).
2. Normalize at write time and compare directly. In the capstone schema the `customers_email_lower` CHECK constraint guarantees emails are stored lowercase, so the application should lowercase the input and query `WHERE email = $1`, which uses the existing unique index.

Compare the two forms. Because `customers` has only 200 rows the planner would pick a sequential scan for both, so we discourage sequential scans for this experiment (inside a transaction, so the setting vanishes afterwards):

```sql
BEGIN;
SET LOCAL enable_seqscan = off;
EXPLAIN (COSTS OFF) SELECT * FROM customers WHERE email = 'user5@example.com';
EXPLAIN (COSTS OFF) SELECT * FROM customers WHERE lower(email) = 'user5@example.com';
ROLLBACK;
```

Output:

```text
BEGIN
SET
                    QUERY PLAN                     
---------------------------------------------------
 Index Scan using customers_email_key on customers
   Index Cond: (email = 'user5@example.com'::text)
(2 rows)

                      QUERY PLAN                      
------------------------------------------------------
 Seq Scan on customers
   Disabled: true
   Filter: (lower(email) = 'user5@example.com'::text)
(3 rows)

ROLLBACK
```

The first plan uses `customers_email_key`; the second cannot (it shows a sequential scan, marked `Disabled: true` because we forbade it but no index could serve the predicate).

Other common causes of an ignored index: implicit casts on the column, a leading wildcard in `LIKE '%x'`, a very unselective predicate where a sequential scan really is cheaper, and stale statistics (run `ANALYZE`).

</details>

**10. How do you know that your backup is actually good?**

<details><summary>Answer</summary>

Restore it somewhere else and verify, on a schedule, automatically:

1. Restore the dump (or base backup plus WAL) into a scratch instance.
2. Compare content: row counts and a checksum such as `md5(string_agg(t::text, ',' ORDER BY id))` per important table, as in section 10.
3. Run application smoke tests against the restored copy.
4. Time the restore; that is your real recovery time objective (RTO).
5. Alert if the backup job fails, if the archive stops growing, or if the backup is older than your recovery point objective (RPO).

Backups kept on the same disk or account as the database are not backups. Keep a copy in a separate location with different credentials, and encrypt it.

</details>
