# SQL Window Functions

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What a Window Function Is](#1-what-a-window-function-is)
2. [OVER, PARTITION BY, and Aggregates as Windows](#2-over-partition-by-and-aggregates-as-windows)
3. [ORDER BY Inside OVER](#3-order-by-inside-over)
4. [Ranking: ROW_NUMBER, RANK, DENSE_RANK](#4-ranking-row_number-rank-dense_rank)
5. [LAG and LEAD](#5-lag-and-lead)
6. [FIRST_VALUE, LAST_VALUE, NTH_VALUE](#6-first_value-last_value-nth_value)
7. [Frames: ROWS, RANGE, and GROUPS](#7-frames-rows-range-and-groups)
8. [Running Totals and Cumulative Percentages](#8-running-totals-and-cumulative-percentages)
9. [Moving Averages and Period-over-Period Change](#9-moving-averages-and-period-over-period-change)
10. [Top-N per Group](#10-top-n-per-group)
11. [NTILE, PERCENT_RANK, CUME_DIST, and Percentiles](#11-ntile-percent_rank-cume_dist-and-percentiles)
12. [Gaps and Islands](#12-gaps-and-islands)
13. [Combining Windows with GROUP BY, FILTER, and the WINDOW Clause](#13-combining-windows-with-group-by-filter-and-the-window-clause)
14. [Rules, Restrictions, and Performance](#14-rules-restrictions-and-performance)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

> Outputs come from PostgreSQL 18.4 running on the seed from note 00. Small helper tables (`scores`, `logins`, `ticket`) are temporary tables created in the examples.

---

## 1. What a Window Function Is

A **window function** computes a value for each row using a set of related rows (its **window**), **without collapsing the rows** the way `GROUP BY` does.

| | `GROUP BY` aggregate | Window function |
|---|---|---|
| Output rows | one per group | one per input row |
| Can show detail and aggregate side by side | No | Yes |
| Syntax marker | `GROUP BY` | `OVER (...)` |

Typical questions window functions answer:

- Rank products within each category.
- Show each order next to the customer's previous order.
- Running totals, moving averages, percent of total.
- Top 3 per group, de-duplicate by "latest row".
- Find consecutive streaks and missing ranges.

General shape:

```sql
function_name(args) OVER (
    [PARTITION BY expr, ...]      -- split rows into independent groups
    [ORDER BY expr [ASC|DESC]]    -- order inside each partition
    [frame_clause]                -- which rows around the current row count
)
```

Logical order: window functions run **after** `WHERE`, `GROUP BY`, and `HAVING`, and **before** `DISTINCT`, `ORDER BY`, and `LIMIT`. This is why they are not allowed in `WHERE` (you must wrap the query in a subquery or CTE to filter on them).

---

## 2. OVER, PARTITION BY, and Aggregates as Windows

Any aggregate (`sum`, `avg`, `count`, `min`, `max`, `string_agg`, ...) becomes a window function when you add `OVER`.

### An empty OVER () means "all rows"

```sql
SELECT id, name, category, price,
       avg(price) OVER ()           AS overall_avg,
       price - avg(price) OVER ()   AS diff
FROM products
WHERE id <= 4;
```

| id | name | category | price | overall_avg | diff |
|---|---|---|---|---|---|
| 1 | Laptop | electronics | 1200.00 | 556.3750 | 643.6250 |
| 2 | Smartphone | electronics | 800.00 | 556.3750 | 243.6250 |
| 3 | Headphones | electronics | 150.00 | 556.3750 | -406.3750 |
| 4 | Keyboard | accessories | 75.50 | 556.3750 | -480.8750 |

Important: the window is computed **after** `WHERE`, so the average is over these four filtered rows (556.375), not over all ten products (296.999). If you want the average of the whole table with a filtered result, compute it in a subquery/CTE first.

### PARTITION BY: independent groups

```sql
SELECT category, name, price,
       round(avg(price) OVER (PARTITION BY category), 2) AS cat_avg,
       count(*)       OVER (PARTITION BY category)       AS cat_n
FROM products
ORDER BY category, price DESC;
```

| category | name | price | cat_avg | cat_n |
|---|---|---|---|---|
| accessories | Keyboard | 75.50 | 36.83 | 3 |
| accessories | Mouse | 25.00 | 36.83 | 3 |
| accessories | USB-C Cable | 9.99 | 36.83 | 3 |
| electronics | Laptop | 1200.00 | 716.67 | 3 |
| electronics | Smartphone | 800.00 | 716.67 | 3 |
| electronics | Headphones | 150.00 | 716.67 | 3 |
| home | Standing Desk | 450.00 | 235.00 | 3 |
| home | Office Chair | 220.00 | 235.00 | 3 |
| home | Desk Lamp | 35.00 | 235.00 | 3 |
| stationery | Notebook | 4.50 | 4.50 | 1 |

All ten rows survive, and each carries its category's average and size. The same with `GROUP BY` would return only four rows and lose the per-product detail. Before window functions you needed a self-join or correlated subquery (note 05).

---

## 3. ORDER BY Inside OVER

`ORDER BY` inside `OVER` orders rows **within the partition** for functions that depend on order (rank, lag, running totals). For aggregates it also changes the default frame (next section): **adding `ORDER BY` turns `sum()` into a running total**.

```sql
-- without ORDER BY: every row gets the partition total
sum(price) OVER (PARTITION BY category)

-- with ORDER BY: cumulative total up to the current row (and its ties)
sum(price) OVER (PARTITION BY category ORDER BY price)
```

Do not confuse this with the query's final `ORDER BY`, which sorts the output. They are independent: you often need both.

---

## 4. Ranking: ROW_NUMBER, RANK, DENSE_RANK

| Function | Ties | Gaps after ties |
|---|---|---|
| `row_number()` | broken arbitrarily (unique 1, 2, 3, ...) | n/a |
| `rank()` | same rank | yes (1, 2, 2, 4) |
| `dense_rank()` | same rank | no (1, 2, 2, 3) |

With our products, prices inside a category are distinct, so all three agree:

```sql
SELECT name, category, price,
       row_number() OVER (PARTITION BY category ORDER BY price DESC) AS rn,
       rank()       OVER (PARTITION BY category ORDER BY price DESC) AS rnk
FROM products
ORDER BY category, price DESC;
```

| name | category | price | rn | rnk |
|---|---|---|---|---|
| Keyboard | accessories | 75.50 | 1 | 1 |
| Mouse | accessories | 25.00 | 2 | 2 |
| USB-C Cable | accessories | 9.99 | 3 | 3 |
| Laptop | electronics | 1200.00 | 1 | 1 |
| Smartphone | electronics | 800.00 | 2 | 2 |
| Headphones | electronics | 150.00 | 3 | 3 |
| Standing Desk | home | 450.00 | 1 | 1 |
| Office Chair | home | 220.00 | 2 | 2 |
| Desk Lamp | home | 35.00 | 3 | 3 |
| Notebook | stationery | 4.50 | 1 | 1 |

To see the differences, use a tiny leaderboard with a tie:

```sql
CREATE TEMP TABLE scores (player text, pts int);
INSERT INTO scores VALUES ('a',100), ('b',90), ('c',90), ('d',80), ('e',70);

SELECT player, pts,
       row_number() OVER w AS rn,
       rank()       OVER w AS rnk,
       dense_rank() OVER w AS drnk
FROM scores
WINDOW w AS (ORDER BY pts DESC);
```

| player | pts | rn | rnk | drnk |
|---|---|---|---|---|
| a | 100 | 1 | 1 | 1 |
| b | 90 | 2 | 2 | 2 |
| c | 90 | 3 | 2 | 2 |
| d | 80 | 4 | 4 | 3 |
| e | 70 | 5 | 5 | 4 |

- `row_number` gives `b` 2 and `c` 3: which tied row goes first is arbitrary unless you add a tiebreaker (`ORDER BY pts DESC, player`).
- `rank` shows the Olympic-medal style: two silvers, no bronze, next is 4th.
- `dense_rank` has no gap: 3rd place follows the tie.

Choose by meaning:

| Need | Use |
|---|---|
| One row per group (de-duplicate), pagination numbering | `row_number()` |
| Competition ranking with gaps | `rank()` |
| "Second highest salary" style, no gaps | `dense_rank()` |

Common mistake: using `row_number()` for "top 2 salaries" when two people tie for 2nd: you silently drop one of them. Use `dense_rank()` or `rank()` if ties should all be included.

---

## 5. LAG and LEAD

`lag(expr, offset, default)` reads a value from a **previous** row of the partition; `lead(...)` reads from a **following** row. The offset defaults to 1; rows with no such neighbor give NULL (or the default).

```sql
SELECT id, ordered_at::date AS day, status,
       lag(ordered_at::date) OVER (ORDER BY ordered_at) AS prev_day,
       ordered_at::date - lag(ordered_at::date) OVER (ORDER BY ordered_at) AS days_since_prev
FROM orders
ORDER BY ordered_at
LIMIT 5;
```

| id | day | status | prev_day | days_since_prev |
|---|---|---|---|---|
| 1 | 2025-02-01 | delivered | (null) | (null) |
| 4 | 2025-02-10 | delivered | 2025-02-01 | 9 |
| 6 | 2025-03-01 | shipped | 2025-02-10 | 19 |
| 2 | 2025-03-15 | delivered | 2025-03-01 | 14 |
| 10 | 2025-04-01 | delivered | 2025-03-15 | 17 |

Per customer (partitioned), with both directions:

```sql
SELECT customer_id, id, ordered_at::date AS day,
       lag(id)                 OVER (PARTITION BY customer_id ORDER BY ordered_at) AS prev_order,
       lead(ordered_at::date)  OVER (PARTITION BY customer_id ORDER BY ordered_at) AS next_day
FROM orders
WHERE customer_id IN (1, 3)
ORDER BY customer_id, ordered_at;
```

| customer_id | id | day | prev_order | next_day |
|---|---|---|---|---|
| 1 | 1 | 2025-02-01 | (null) | 2025-03-15 |
| 1 | 2 | 2025-03-15 | 1 | 2025-06-20 |
| 1 | 3 | 2025-06-20 | 2 | (null) |
| 3 | 6 | 2025-03-01 | (null) | 2025-05-12 |
| 3 | 7 | 2025-05-12 | 6 | (null) |

`PARTITION BY customer_id` makes the "previous row" belong to the same customer; Alice's first order has no previous order, and Charlie's neighbors never leak into Alice's partition.

The third argument is the default: `lag(id, 1, 0)` returns `0, 1, 2` for Alice's orders instead of NULL, 1, 2. `lag(x, 2)` looks two rows back.

Real-world uses: days between purchases, month-over-month change, detecting status transitions (compare `status` with `lag(status)`), time between events, "next appointment".

---

## 6. FIRST_VALUE, LAST_VALUE, NTH_VALUE

These return a value from a specific position of the **frame**, and that is where the famous `last_value` trap comes from.

```sql
SELECT name, category, price,
       first_value(name) OVER w AS cheapest,
       last_value(name)  OVER w AS last_default,
       last_value(name)  OVER (PARTITION BY category ORDER BY price
                               ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS priciest,
       nth_value(name, 2) OVER (PARTITION BY category ORDER BY price
                               ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS second
FROM products
WINDOW w AS (PARTITION BY category ORDER BY price)
ORDER BY category, price;
```

| name | category | price | cheapest | last_default | priciest | second |
|---|---|---|---|---|---|---|
| USB-C Cable | accessories | 9.99 | USB-C Cable | USB-C Cable | Keyboard | Mouse |
| Mouse | accessories | 25.00 | USB-C Cable | Mouse | Keyboard | Mouse |
| Keyboard | accessories | 75.50 | USB-C Cable | Keyboard | Keyboard | Mouse |
| Headphones | electronics | 150.00 | Headphones | Headphones | Laptop | Smartphone |
| Smartphone | electronics | 800.00 | Headphones | Smartphone | Laptop | Smartphone |
| Laptop | electronics | 1200.00 | Headphones | Laptop | Laptop | Smartphone |
| Desk Lamp | home | 35.00 | Desk Lamp | Desk Lamp | Standing Desk | Office Chair |
| Office Chair | home | 220.00 | Desk Lamp | Office Chair | Standing Desk | Office Chair |
| Standing Desk | home | 450.00 | Desk Lamp | Standing Desk | Standing Desk | Office Chair |
| Notebook | stationery | 4.50 | Notebook | Notebook | Notebook | (null) |

- `first_value` works as expected with the default frame.
- `last_default` (the default frame) simply returns the **current row's own name**. That is not a bug: the default frame ends at the current row (and its ties), so the "last" row in the frame is the current one.
- With an explicit full frame (`ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`), `last_value` returns the real last row, and `nth_value(name, 2)` gives the 2nd cheapest (NULL for `stationery`, which has only one row).

Rule: whenever you use `last_value` or `nth_value`, specify the frame explicitly. An alternative is to flip the ordering and use `first_value`.

---

## 7. Frames: ROWS, RANGE, and GROUPS

The **frame** is the subset of the partition used for each row's calculation. Syntax:

```text
{ROWS | RANGE | GROUPS} BETWEEN frame_start AND frame_end [EXCLUDE ...]
frame bounds: UNBOUNDED PRECEDING | n PRECEDING | CURRENT ROW | n FOLLOWING | UNBOUNDED FOLLOWING
```

### Defaults (the source of many surprises)

| Window | Default frame |
|---|---|
| No `ORDER BY` | the entire partition |
| With `ORDER BY` | `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` |

### ROWS, RANGE, GROUPS differ when there are ties

- `ROWS`: counts physical rows.
- `RANGE`: uses **values** of the `ORDER BY` column; rows with equal values (peers) are all included together. Also supports value offsets such as `INTERVAL '30 days' PRECEDING`.
- `GROUPS`: counts groups of peers.

Using the `scores` table (two players tied at 90):

```sql
SELECT player, pts,
       sum(pts) OVER (ORDER BY pts)                                            AS default_range,
       sum(pts) OVER (ORDER BY pts ROWS UNBOUNDED PRECEDING)                   AS rows_run,
       sum(pts) OVER (ORDER BY pts GROUPS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS groups_run
FROM scores
ORDER BY pts, player;
```

| player | pts | default_range | rows_run | groups_run |
|---|---|---|---|---|
| e | 70 | 70 | 70 | 70 |
| d | 80 | 150 | 150 | 150 |
| b | 90 | 330 | 240 | 330 |
| c | 90 | 330 | 330 | 330 |
| a | 100 | 430 | 430 | 430 |

For the tied rows `b` and `c`, the default (`RANGE`) frame treats them as peers, so both show 330 (70 + 80 + 90 + 90). `ROWS` gives 240 then 330, and **which of the two tied rows gets 240 is arbitrary** unless you add a tiebreaker to the `ORDER BY`. For a true running total on data with duplicate sort keys, use `ROWS` (or add a unique tiebreaker).

The same effect on orders, ordering by a non-unique `status`:

```sql
SELECT id, status,
       count(*) OVER (ORDER BY status)                       AS range_count,
       count(*) OVER (ORDER BY status ROWS UNBOUNDED PRECEDING) AS rows_count
FROM orders WHERE id <= 6
ORDER BY status, id;
```

| id | status | range_count | rows_count |
|---|---|---|---|
| 5 | cancelled | 1 | 1 |
| 1 | delivered | 4 | 2 |
| 2 | delivered | 4 | 3 |
| 4 | delivered | 4 | 4 |
| 3 | paid | 5 | 5 |
| 6 | shipped | 6 | 6 |

All three `delivered` rows are peers: `RANGE` counts to the end of the peer group (4) for each, `ROWS` counts one at a time.

### Value-based frames with RANGE

```sql
SELECT id, ordered_at::date AS day,
       count(*) OVER (ORDER BY ordered_at
                      RANGE BETWEEN INTERVAL '30 days' PRECEDING AND CURRENT ROW) AS orders_last_30d
FROM orders
ORDER BY ordered_at;
```

| id | day | orders_last_30d |
|---|---|---|
| 1 | 2025-02-01 | 1 |
| 4 | 2025-02-10 | 2 |
| 6 | 2025-03-01 | 3 |
| 2 | 2025-03-15 | 2 |
| 10 | 2025-04-01 | 2 |
| 5 | 2025-04-05 | 3 |
| 8 | 2025-04-20 | 3 |
| 7 | 2025-05-12 | 2 |
| 11 | 2025-05-25 | 2 |
| 3 | 2025-06-20 | 2 |
| 9 | 2025-07-02 | 2 |
| 12 | 2025-07-10 | 3 |

This is a **time-based rolling window** ("orders in the last 30 days"). `ROWS` could not do this, because it counts rows regardless of how far apart they are in time. `RANGE` with an offset needs exactly one `ORDER BY` column of a type that supports the offset (numbers, dates, timestamps).

### EXCLUDE

`EXCLUDE CURRENT ROW` removes the current row from its own frame, which is handy for "all others" calculations:

```sql
SELECT name, price,
       sum(price) OVER (PARTITION BY category ORDER BY price
                        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
                        EXCLUDE CURRENT ROW) AS others_total
FROM products WHERE category = 'home'
ORDER BY price;
```

| name | price | others_total |
|---|---|---|
| Desk Lamp | 35.00 | 670.00 |
| Office Chair | 220.00 | 485.00 |
| Standing Desk | 450.00 | 255.00 |

(The `home` total is 705.00; subtract each row's own price.) Other options: `EXCLUDE GROUP`, `EXCLUDE TIES`, `EXCLUDE NO OTHERS` (default).

---

## 8. Running Totals and Cumulative Percentages

A running (cumulative) total is `sum(...) OVER (ORDER BY ...)`. Add a unique tiebreaker so the order is deterministic.

```sql
WITH t AS (
    SELECT o.id AS order_id, o.ordered_at::date AS day,
           sum(oi.quantity * oi.unit_price) AS total
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.id
    WHERE o.status <> 'cancelled'
    GROUP BY o.id
)
SELECT order_id, day, total,
       sum(total) OVER (ORDER BY day, order_id) AS running_total,
       round(100.0 * sum(total) OVER (ORDER BY day, order_id) / sum(total) OVER (), 1) AS pct_of_all
FROM t
ORDER BY day, order_id;
```

| order_id | day | total | running_total | pct_of_all |
|---|---|---|---|---|
| 1 | 2025-02-01 | 1250.00 | 1250.00 | 20.9 |
| 4 | 2025-02-10 | 123.00 | 1373.00 | 23.0 |
| 6 | 2025-03-01 | 319.98 | 1692.98 | 28.3 |
| 2 | 2025-03-15 | 179.97 | 1872.95 | 31.3 |
| 10 | 2025-04-01 | 1275.50 | 3148.45 | 52.7 |
| 8 | 2025-04-20 | 950.00 | 4098.45 | 68.6 |
| 7 | 2025-05-12 | 520.00 | 4618.45 | 77.3 |
| 11 | 2025-05-25 | 465.00 | 5083.45 | 85.0 |
| 3 | 2025-06-20 | 800.00 | 5883.45 | 98.4 |
| 9 | 2025-07-02 | 45.00 | 5928.45 | 99.2 |
| 12 | 2025-07-10 | 48.96 | 5977.41 | 100.0 |

Here two windows coexist: a running one (`ORDER BY`) and a whole-table one (`OVER ()`) used as the denominator. The last running total (5977.41) is the sum of non-cancelled orders (6197.41 minus cancelled order 5's 220.00). The window `ORDER BY day, order_id` includes the unique `order_id` tiebreaker.

Per-group running totals add `PARTITION BY customer_id`, which restarts the total for each customer. This is how account ledgers and wallet balances are computed: `sum(amount) OVER (PARTITION BY account_id ORDER BY created_at, id)`.

---

## 9. Moving Averages and Period-over-Period Change

### Moving average with a ROWS frame

A 3-month moving average smooths monthly revenue:

```sql
WITH monthly AS (
    SELECT date_trunc('month', o.ordered_at)::date AS month,
           sum(oi.quantity * oi.unit_price) AS revenue
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.id
    WHERE o.status <> 'cancelled'
    GROUP BY 1
)
SELECT month, revenue,
       round(avg(revenue) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 2) AS ma3,
       count(*) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)               AS n_in_window,
       revenue - lag(revenue) OVER (ORDER BY month)                                          AS mom_change,
       round(100.0 * (revenue - lag(revenue) OVER (ORDER BY month))
             / lag(revenue) OVER (ORDER BY month), 1)                                        AS mom_pct
FROM monthly
ORDER BY month;
```

| month | revenue | ma3 | n_in_window | mom_change | mom_pct |
|---|---|---|---|---|---|
| 2025-02-01 | 1373.00 | 1373.00 | 1 | (null) | (null) |
| 2025-03-01 | 499.95 | 936.48 | 2 | -873.05 | -63.6 |
| 2025-04-01 | 2225.50 | 1366.15 | 3 | 1725.55 | 345.1 |
| 2025-05-01 | 985.00 | 1236.82 | 3 | -1240.50 | -55.7 |
| 2025-06-01 | 800.00 | 1336.83 | 3 | -185.00 | -18.8 |
| 2025-07-01 | 93.96 | 626.32 | 3 | -706.04 | -88.3 |

- `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` is a 3-row window. The first two months use fewer rows (`n_in_window` is 1 and 2): the average of an incomplete window. If you only want full windows, filter on `n_in_window = 3` in an outer query.
- `mom_change` and `mom_pct` use `lag` to compare with the previous month (month-over-month). The first row is NULL because there is no previous month.
- `ROWS` assumes **every month exists**. If a month had no orders it would be missing from `monthly`, and "2 preceding rows" would silently span a longer period. Fix by left joining to a generated month series first (note 04, gap filling).

A centered window uses `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING`.

### Percent of group and gap to the top

```sql
SELECT name, category, price,
       round(100 * price / sum(price) OVER (PARTITION BY category), 1) AS pct_of_cat,
       max(price) OVER (PARTITION BY category) - price                 AS gap_to_top
FROM products
WHERE category = 'electronics'
ORDER BY price DESC;
```

| name | category | price | pct_of_cat | gap_to_top |
|---|---|---|---|---|
| Laptop | electronics | 1200.00 | 55.8 | 0.00 |
| Smartphone | electronics | 800.00 | 37.2 | 400.00 |
| Headphones | electronics | 150.00 | 7.0 | 1050.00 |

### Customer order number and days since signup

```sql
SELECT c.name, o.id, o.ordered_at::date,
       (o.ordered_at::date - c.created_at::date) AS days_since_signup,
       row_number() OVER (PARTITION BY c.id ORDER BY o.ordered_at) AS order_no
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE c.id IN (1, 4)
ORDER BY c.id, o.ordered_at;
```

| name | id | ordered_at | days_since_signup | order_no |
|---|---|---|---|---|
| Alice Johnson | 1 | 2025-02-01 | 27 | 1 |
| Alice Johnson | 2 | 2025-03-15 | 69 | 2 |
| Alice Johnson | 3 | 2025-06-20 | 166 | 3 |
| Diana Prince | 8 | 2025-04-20 | 49 | 1 |
| Diana Prince | 9 | 2025-07-02 | 122 | 2 |

`order_no = 1` identifies each customer's first order, which is the basis for "new vs returning customer" reports and cohort analyses.

---

## 10. Top-N per Group

Window functions cannot appear in `WHERE`, so the standard recipe is: rank in a subquery or CTE, then filter on the rank.

### Top 2 products per category

```sql
SELECT *
FROM (
    SELECT name, category, price,
           row_number() OVER (PARTITION BY category ORDER BY price DESC) AS rn
    FROM products
) t
WHERE rn <= 2
ORDER BY category, rn;
```

| name | category | price | rn |
|---|---|---|---|
| Keyboard | accessories | 75.50 | 1 |
| Mouse | accessories | 25.00 | 2 |
| Laptop | electronics | 1200.00 | 1 |
| Smartphone | electronics | 800.00 | 2 |
| Standing Desk | home | 450.00 | 1 |
| Office Chair | home | 220.00 | 2 |
| Notebook | stationery | 4.50 | 1 |

`stationery` has only one product, so it contributes one row.

### Include ties: use rank

```sql
SELECT name, category, price
FROM (
    SELECT name, category, price,
           rank() OVER (PARTITION BY category ORDER BY price DESC) AS r
    FROM products
) t
WHERE r = 1
ORDER BY category;
```

| name | category | price |
|---|---|---|
| Keyboard | accessories | 75.50 |
| Laptop | electronics | 1200.00 |
| Standing Desk | home | 450.00 |
| Notebook | stationery | 4.50 |

If two products tied for the top price, both would appear.

### Top 2 customers per country by spend (with ranking over an aggregate)

```sql
WITH spend AS (
    SELECT c.id, c.name, coalesce(c.country, '(none)') AS country,
           coalesce(sum(oi.quantity * oi.unit_price), 0) AS spent
    FROM customers c
    LEFT JOIN orders o ON o.customer_id = c.id AND o.status <> 'cancelled'
    LEFT JOIN order_items oi ON oi.order_id = o.id
    GROUP BY c.id
)
SELECT country, name, spent,
       dense_rank() OVER (PARTITION BY country ORDER BY spent DESC) AS rk
FROM spend
ORDER BY country, rk, name;
```

| country | name | spent | rk |
|---|---|---|---|
| (none) | George Miller | 0 | 1 |
| Canada | Diana Prince | 995.00 | 1 |
| Canada | Hannah Lee | 48.96 | 2 |
| Ireland | Fiona Gallagher | 465.00 | 1 |
| UK | Charlie Brown | 839.98 | 1 |
| USA | Alice Johnson | 2229.97 | 1 |
| USA | Ethan Hunt | 1275.50 | 2 |
| USA | Bob Smith | 123.00 | 3 |

Add `WHERE rk <= 2` in an outer query to keep the top two (`Bob Smith` drops out). Note how the cancelled order is excluded in the `ON` of the left join so that every customer (even George) stays in the list.

### De-duplicating: keep the latest row per key

```sql
WITH ranked AS (
    SELECT id, customer_id,
           row_number() OVER (PARTITION BY customer_id ORDER BY ordered_at DESC) AS rn
    FROM orders
)
SELECT customer_id, id AS latest_order FROM ranked WHERE rn = 1 ORDER BY customer_id;
```

| customer_id | latest_order |
|---|---|
| 1 | 3 |
| 2 | 5 |
| 3 | 7 |
| 4 | 9 |
| 5 | 10 |
| 6 | 11 |
| 8 | 12 |

The same "latest row per customer" can also be written with `DISTINCT ON` (note 01) or `LEFT JOIN LATERAL ... LIMIT 1` (note 04). For deleting duplicates, rank rows by `row_number()` and delete those with `rn > 1`.

### No QUALIFY in PostgreSQL

Some databases (Snowflake, BigQuery, DuckDB) have a `QUALIFY` clause to filter on window results directly. PostgreSQL does not (verified: `syntax error at or near "QUALIFY"`), and `WHERE row_number() OVER () = 1` fails with `window functions are not allowed in WHERE`. Wrap the query in a subquery or CTE as above.

---

## 11. NTILE, PERCENT_RANK, CUME_DIST, and Percentiles

### NTILE(n): equal-sized buckets

```sql
SELECT name, price,
       ntile(4)       OVER (ORDER BY price)                          AS quartile,
       round(percent_rank() OVER (ORDER BY price)::numeric, 3)       AS pct_rank,
       round(cume_dist()    OVER (ORDER BY price)::numeric, 2)       AS cume
FROM products
ORDER BY price;
```

| name | price | quartile | pct_rank | cume |
|---|---|---|---|---|
| Notebook | 4.50 | 1 | 0.000 | 0.10 |
| USB-C Cable | 9.99 | 1 | 0.111 | 0.20 |
| Mouse | 25.00 | 1 | 0.222 | 0.30 |
| Desk Lamp | 35.00 | 2 | 0.333 | 0.40 |
| Keyboard | 75.50 | 2 | 0.444 | 0.50 |
| Headphones | 150.00 | 2 | 0.556 | 0.60 |
| Office Chair | 220.00 | 3 | 0.667 | 0.70 |
| Standing Desk | 450.00 | 3 | 0.778 | 0.80 |
| Smartphone | 800.00 | 4 | 0.889 | 0.90 |
| Laptop | 1200.00 | 4 | 1.000 | 1.00 |

- `ntile(4)` splits 10 rows into 4 buckets of sizes 3, 3, 2, 2: when the rows do not divide evenly, the **first** buckets get the extra rows. `ntile(3)` over the ten product ids gives bucket sizes 4, 3, 3.
- `percent_rank()` = `(rank - 1) / (rows - 1)`, from 0 to 1.
- `cume_dist()` = fraction of rows with value less than or equal to the current row, from just above 0 to 1.

Use `ntile` for quartiles/deciles of customers by spend (RFM segmentation), A/B test bucketing, or splitting work into batches. Window functions cannot be used inside `GROUP BY`; to count rows per bucket wrap in a subquery:

```sql
SELECT bucket, count(*)
FROM (SELECT ntile(3) OVER (ORDER BY id) AS bucket FROM products) t
GROUP BY bucket ORDER BY bucket;
```

| bucket | count |
|---|---|
| 1 | 4 |
| 2 | 3 |
| 3 | 3 |

### Percentiles: ordered-set aggregates

Percentiles use `WITHIN GROUP (ORDER BY ...)` and collapse to one row, like aggregates:

```sql
SELECT percentile_cont(ARRAY[0.25, 0.5, 0.75]) WITHIN GROUP (ORDER BY price) AS quartiles,
       percentile_disc(0.5)                    WITHIN GROUP (ORDER BY price) AS median_disc
FROM products;
```

| quartiles | median_disc |
|---|---|
| {27.5,112.75,392.5} | 75.50 |

- `percentile_cont` **interpolates** between rows (the median 112.75 is the average of 75.50 and 150.00).
- `percentile_disc` returns an **actual value** from the data (75.50, the first value whose cumulative share reaches 50%).
- `mode()` returns the most frequent value.

Ordered-set aggregates cannot be used with `OVER`. To get a percentile per group, use `GROUP BY` with them: `SELECT category, percentile_cont(0.5) WITHIN GROUP (ORDER BY price) FROM products GROUP BY category`. Percentiles such as p95 or p99 latency over event tables are a common monitoring query.

---

## 12. Gaps and Islands

A classic family of problems: find **islands** (unbroken runs of consecutive values) and **gaps** (missing ranges). Examples: login streaks, consecutive days with sales, missing invoice numbers, sessions of activity.

Setup: customer logins (with a duplicate day for customer 2):

```sql
CREATE TEMP TABLE logins (customer_id int, day date);
INSERT INTO logins VALUES
 (1,'2025-06-01'),(1,'2025-06-02'),(1,'2025-06-03'),(1,'2025-06-05'),(1,'2025-06-06'),(1,'2025-06-10'),
 (2,'2025-06-02'),(2,'2025-06-03'),(2,'2025-06-03');
```

### Technique 1: row number difference

Within a run of consecutive days, `day - row_number()` is **constant**. Rows with the same constant belong to one island.

```sql
WITH d AS (SELECT DISTINCT customer_id, day FROM logins),
g AS (
    SELECT customer_id, day,
           day - (row_number() OVER (PARTITION BY customer_id ORDER BY day))::int AS grp
    FROM d
)
SELECT customer_id, min(day) AS streak_start, max(day) AS streak_end, count(*) AS days
FROM g
GROUP BY customer_id, grp
ORDER BY customer_id, streak_start;
```

| customer_id | streak_start | streak_end | days |
|---|---|---|---|
| 1 | 2025-06-01 | 2025-06-03 | 3 |
| 1 | 2025-06-05 | 2025-06-06 | 2 |
| 1 | 2025-06-10 | 2025-06-10 | 1 |
| 2 | 2025-06-02 | 2025-06-03 | 2 |

Why it works (customer 1's intermediate `grp` values):

| day | row_number | grp = day - rn |
|---|---|---|
| 2025-06-01 | 1 | 2025-05-31 |
| 2025-06-02 | 2 | 2025-05-31 |
| 2025-06-03 | 3 | 2025-05-31 |
| 2025-06-05 | 4 | 2025-06-01 |
| 2025-06-06 | 5 | 2025-06-01 |
| 2025-06-10 | 6 | 2025-06-04 |

Consecutive days keep the same `grp`; a gap bumps it. `DISTINCT` first, because duplicate days would break the arithmetic (customer 2 has `2025-06-03` twice). This technique relies on the values being integers or dates, with step 1.

### Technique 2: flag the start of each island, then running sum

Works for any ordering and any definition of "adjacent" (time gaps, status changes):

```sql
WITH d AS (SELECT DISTINCT customer_id, day FROM logins),
f AS (
    SELECT customer_id, day,
           CASE WHEN day - lag(day) OVER (PARTITION BY customer_id ORDER BY day) = 1
                THEN 0 ELSE 1 END AS new_island
    FROM d
),
s AS (
    SELECT *, sum(new_island) OVER (PARTITION BY customer_id ORDER BY day) AS island_id
    FROM f
)
SELECT customer_id, island_id, min(day), max(day), count(*)
FROM s
GROUP BY 1, 2
ORDER BY 1, 2;
```

| customer_id | island_id | min | max | count |
|---|---|---|---|---|
| 1 | 1 | 2025-06-01 | 2025-06-03 | 3 |
| 1 | 2 | 2025-06-05 | 2025-06-06 | 2 |
| 1 | 3 | 2025-06-10 | 2025-06-10 | 1 |
| 2 | 1 | 2025-06-02 | 2025-06-03 | 2 |

The first row of every partition has `lag = NULL`, so the `CASE` falls to `ELSE 1`, starting island 1. Each break in the sequence yields another 1, and the running sum numbers the islands.

### Finding the gaps

Use `lag` and compare to the previous row:

```sql
WITH d AS (SELECT DISTINCT customer_id, day FROM logins),
x AS (SELECT customer_id, day, lag(day) OVER (PARTITION BY customer_id ORDER BY day) AS prev FROM d)
SELECT customer_id, prev + 1 AS gap_start, day - 1 AS gap_end, day - prev - 1 AS missing_days
FROM x
WHERE day - prev > 1
ORDER BY 1, 2;
```

| customer_id | gap_start | gap_end | missing_days |
|---|---|---|---|
| 1 | 2025-06-04 | 2025-06-04 | 1 |
| 1 | 2025-06-07 | 2025-06-09 | 3 |

Missing identifiers (for example deleted or skipped ticket numbers) use `lead`:

```sql
CREATE TEMP TABLE ticket (id int);
INSERT INTO ticket VALUES (1), (2), (3), (7), (8), (12);

WITH x AS (SELECT id, lead(id) OVER (ORDER BY id) AS next_id FROM ticket)
SELECT id + 1 AS gap_from, next_id - 1 AS gap_to
FROM x
WHERE next_id - id > 1;
```

| gap_from | gap_to |
|---|---|
| 4 | 6 |
| 9 | 11 |

### Sessionization: new session after a long pause

Group each customer's orders into "sessions" separated by more than 60 days of inactivity:

```sql
WITH x AS (
    SELECT customer_id, id, ordered_at,
           CASE WHEN ordered_at - lag(ordered_at) OVER (PARTITION BY customer_id ORDER BY ordered_at)
                     > interval '60 days' THEN 1 ELSE 0 END AS new_s
    FROM orders
),
s AS (
    SELECT *, sum(new_s) OVER (PARTITION BY customer_id ORDER BY ordered_at) AS session_no
    FROM x
)
SELECT customer_id, session_no, count(*) AS orders,
       min(ordered_at)::date AS first_day, max(ordered_at)::date AS last_day
FROM s
WHERE customer_id IN (1, 2, 3)
GROUP BY 1, 2
ORDER BY 1, 2;
```

| customer_id | session_no | orders | first_day | last_day |
|---|---|---|---|---|
| 1 | 0 | 2 | 2025-02-01 | 2025-03-15 |
| 1 | 1 | 1 | 2025-06-20 | 2025-06-20 |
| 2 | 0 | 2 | 2025-02-10 | 2025-04-05 |
| 3 | 0 | 1 | 2025-03-01 | 2025-03-01 |
| 3 | 1 | 1 | 2025-05-12 | 2025-05-12 |

(Here the first row's flag is `0` because `lag` is NULL and `NULL > interval` is not true, so session numbering starts at 0; the numbers are labels, not meaningful values.) The identical pattern (flag, then running sum) underlies web analytics sessions and "streak" features in apps.

---

## 13. Combining Windows with GROUP BY, FILTER, and the WINDOW Clause

### Windows run after GROUP BY

You can apply a window function **to aggregated results**, including aggregates inside the window call:

```sql
SELECT category,
       sum(price)                                         AS cat_total,
       round(100.0 * sum(price) / sum(sum(price)) OVER (), 1) AS pct_of_total,
       rank() OVER (ORDER BY sum(price) DESC)             AS rk
FROM products
GROUP BY category
ORDER BY rk;
```

| category | cat_total | pct_of_total | rk |
|---|---|---|---|
| electronics | 2150.00 | 72.4 | 1 |
| home | 705.00 | 23.7 | 2 |
| accessories | 110.49 | 3.7 | 3 |
| stationery | 4.50 | 0.2 | 4 |

`sum(sum(price)) OVER ()` is the grand total of the per-category sums. This "percent of total" pattern replaces a separate total query.

### FILTER inside a window aggregate

```sql
SELECT category, name,
       sum(price) FILTER (WHERE stock > 0) OVER (PARTITION BY category) AS in_stock_value
FROM products
WHERE category = 'home'
ORDER BY name;
```

All three `home` rows show `670.00`: the sum of in-stock products (the Desk Lamp has stock 0, so 220 + 450 = 670).

### The WINDOW clause: name and reuse

```sql
SELECT id, price,
       sum(price) OVER w AS run,
       avg(price) OVER w AS run_avg
FROM products
WINDOW w AS (ORDER BY id)
ORDER BY id
LIMIT 3;
```

| id | price | run | run_avg |
|---|---|---|---|
| 1 | 1200.00 | 1200.00 | 1200.0000 |
| 2 | 800.00 | 2000.00 | 1000.0000 |
| 3 | 150.00 | 2150.00 | 716.6667 |

Named windows remove repetition and guarantee consistency. A window definition can extend another: `OVER (w ROWS BETWEEN ...)`.

### Cumulative customer count

```sql
SELECT created_at::date AS signup,
       count(*) OVER (ORDER BY created_at) AS customers_so_far
FROM customers
ORDER BY created_at
LIMIT 4;
```

| signup | customers_so_far |
|---|---|
| 2025-01-05 | 1 |
| 2025-01-20 | 2 |
| 2025-02-11 | 3 |
| 2025-03-02 | 4 |

A growth curve in one query.

---

## 14. Rules, Restrictions, and Performance

### Restrictions (all hit while testing)

| Rule | Error or behavior |
|---|---|
| No window functions in `WHERE`, `GROUP BY`, `HAVING` | `window functions are not allowed in WHERE` / `... in GROUP BY` |
| `DISTINCT` in a window aggregate is not supported | `DISTINCT is not implemented for window functions` (use a subquery or `dense_rank` trick) |
| Windows are evaluated after `WHERE`/`GROUP BY` | Filtering rows changes the window input |
| No `QUALIFY` | Wrap in a subquery or CTE |
| `RANGE` with offsets needs one numeric/date `ORDER BY` column | otherwise an error |

### Choosing the right tool

| Goal | Window function | Alternative |
|---|---|---|
| Aggregate beside detail | `agg() OVER (PARTITION BY ...)` | Self-join or correlated subquery (slower, noisier) |
| Latest row per group | `row_number() ... WHERE rn = 1` | `DISTINCT ON`, `LATERAL` |
| Running total | `sum() OVER (ORDER BY ...)` | Self-join on `<=` (quadratic) |
| Compare with previous row | `lag()` | Self-join on id - 1 (fragile) |

### Performance notes

- A window needs its input **sorted** by `PARTITION BY` then `ORDER BY` columns. An index matching that order, such as `(customer_id, ordered_at)`, can avoid the sort. Look for `WindowAgg` and `Sort` nodes in `EXPLAIN`.
- Several window functions with the **same** `OVER` definition share one sort. Different definitions require separate sorts, so reuse a named window when you can.
- Windows hold partitions in memory; very large partitions spill to disk (`work_mem`).
- Filter early (in `WHERE` or a CTE) before the window step, since every input row is processed.
- For huge running totals consider pre-aggregating (daily totals) and then windowing the smaller result.

### Full-stack tips

- Dashboards: month-over-month growth, moving averages, rankings, and percent of total are all single queries, far cheaper than pulling raw rows into Node or Python.
- Leaderboards: `dense_rank() OVER (ORDER BY score DESC)`, but for paginated leaderboards cache or materialize, since rank over a full table is a full scan.
- Pagination metadata: `count(*) OVER () AS total_count` returns the total number of matching rows with each page row (the count applies before `LIMIT`), saving a second query at the cost of computing all matches.

---

## Quick Cheat Sheet

| Task | Pattern |
|---|---|
| Aggregate on every row | `sum(x) OVER ()` |
| Per-group aggregate on every row | `avg(x) OVER (PARTITION BY g)` |
| Number rows | `row_number() OVER (PARTITION BY g ORDER BY x)` |
| Rank with gaps / without | `rank()` / `dense_rank()` |
| Previous / next row | `lag(x)` / `lead(x)` with optional offset and default |
| First / last / nth in frame | `first_value`, `last_value`, `nth_value` (give an explicit frame for last/nth) |
| Running total | `sum(x) OVER (ORDER BY d, id)` |
| Moving average (3 rows) | `avg(x) OVER (ORDER BY d ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)` |
| Rolling 30 days | `RANGE BETWEEN INTERVAL '30 days' PRECEDING AND CURRENT ROW` |
| Percent of total | `x / sum(x) OVER ()` |
| Top N per group | subquery with `row_number()`, then `WHERE rn <= N` |
| Buckets | `ntile(4) OVER (ORDER BY x)` |
| Percentile | `percentile_cont(0.5) WITHIN GROUP (ORDER BY x)` |
| Islands | `day - row_number() OVER (PARTITION BY g ORDER BY day)` grouped |
| Gaps | `lag(x)` and filter where `x - prev > 1` |
| Named window | `WINDOW w AS (...)` then `OVER w` |

Defaults to remember: no `ORDER BY` means whole partition; with `ORDER BY` the frame is `RANGE UNBOUNDED PRECEDING to CURRENT ROW` (ties included).

Common mistakes: window function in `WHERE`; forgetting the frame with `last_value`; using `row_number()` when ties should be kept; non-unique `ORDER BY` causing nondeterministic running totals; assuming `ROWS` frames mean time periods when months are missing; forgetting that windows run after `WHERE` (so filtered rows are excluded from the window); `DISTINCT` inside a window aggregate.

---

## Practice Questions

**1. Show every product with its category's average price next to it, without losing any rows.**

<details>
<summary>Answer</summary>

```sql
SELECT name, category, price,
       round(avg(price) OVER (PARTITION BY category), 2) AS cat_avg
FROM products;
```

Each row keeps its detail and gains its category average (accessories 36.83, electronics 716.67, home 235.00, stationery 4.50). `GROUP BY` would collapse to four rows.

</details>

**2. What is the difference between `ROW_NUMBER`, `RANK`, and `DENSE_RANK` for scores 100, 90, 90, 80?**

<details>
<summary>Answer</summary>

`row_number`: 1, 2, 3, 4 (ties broken arbitrarily). `rank`: 1, 2, 2, 4 (ties share a rank, then a gap). `dense_rank`: 1, 2, 2, 3 (ties share a rank, no gap). Our `scores` experiment with a 100, 90, 90, 80, 70 board showed exactly this.

</details>

**3. Return the most recent order id for each customer using a window function.**

<details>
<summary>Answer</summary>

```sql
SELECT customer_id, id AS latest_order
FROM (
    SELECT id, customer_id,
           row_number() OVER (PARTITION BY customer_id ORDER BY ordered_at DESC) AS rn
    FROM orders
) t
WHERE rn = 1
ORDER BY customer_id;
```

Gives 3, 5, 7, 9, 10, 11, 12 for customers 1 to 6 and 8. The filter on `rn` must happen in an outer query because window functions are not allowed in `WHERE`.

</details>

**4. For each order, show days since that customer's previous order.**

<details>
<summary>Answer</summary>

```sql
SELECT customer_id, id, ordered_at::date AS day,
       ordered_at::date
         - lag(ordered_at::date) OVER (PARTITION BY customer_id ORDER BY ordered_at) AS days_since_prev
FROM orders
ORDER BY customer_id, ordered_at;
```

`lag` with `PARTITION BY customer_id` looks at the same customer's prior order; the first order of each customer yields NULL. For Alice: NULL, 42, 97.

</details>

**5. Why does `last_value(name) OVER (PARTITION BY category ORDER BY price)` return the current row's own name, and how do you fix it?**

<details>
<summary>Answer</summary>

With an `ORDER BY` the default frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, so the last row of the frame is the current row (or its last tie). Specify the full frame: `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, or order descending and use `first_value`.

</details>

**6. Compute a running total of non-cancelled order revenue by date, and explain why a tiebreaker belongs in the window `ORDER BY`.**

<details>
<summary>Answer</summary>

```sql
WITH t AS (
    SELECT o.id AS order_id, o.ordered_at::date AS day, sum(oi.quantity * oi.unit_price) AS total
    FROM orders o JOIN order_items oi ON oi.order_id = o.id
    WHERE o.status <> 'cancelled'
    GROUP BY o.id
)
SELECT order_id, day, total,
       sum(total) OVER (ORDER BY day, order_id) AS running_total
FROM t ORDER BY day, order_id;
```

The final running total is 5977.41. Without the unique `order_id`, orders on the same day are peers; the default `RANGE` frame would give them identical cumulative values, and a `ROWS` frame would assign the intermediate totals arbitrarily.

</details>

**7. Write a 3-month moving average of monthly revenue and say what is special about the first two rows.**

<details>
<summary>Answer</summary>

```sql
SELECT month, revenue,
       avg(revenue) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS ma3
FROM monthly;   -- monthly = a CTE grouping revenue by date_trunc('month', ordered_at)
```

The first two months average fewer than 3 rows (1 and 2 rows), because the frame cannot reach back further. Filter with `count(*) OVER (same frame) = 3` for full windows only. In our data the results were 1373.00, 936.48, 1366.15, 1236.82, 1336.83, 626.32. `ROWS` also assumes no missing months.

</details>

**8. Return the top 2 most expensive products in each category, and explain which ranking function you chose and why.**

<details>
<summary>Answer</summary>

```sql
SELECT name, category, price
FROM (
    SELECT name, category, price,
           row_number() OVER (PARTITION BY category ORDER BY price DESC) AS rn
    FROM products
) t
WHERE rn <= 2;
```

`row_number()` returns exactly two rows per category (stationery has just one). If ties at the cut-off should all be included, use `rank()` or `dense_rank()` instead.

</details>

**9. Find each customer's login streaks (runs of consecutive days) from a `logins(customer_id, day)` table.**

<details>
<summary>Answer</summary>

```sql
WITH d AS (SELECT DISTINCT customer_id, day FROM logins),
g AS (
    SELECT customer_id, day,
           day - (row_number() OVER (PARTITION BY customer_id ORDER BY day))::int AS grp
    FROM d
)
SELECT customer_id, min(day) AS streak_start, max(day) AS streak_end, count(*) AS days
FROM g GROUP BY customer_id, grp ORDER BY customer_id, streak_start;
```

In consecutive runs `day - row_number` stays constant; a gap changes it. Deduplicate first, otherwise repeated days break the arithmetic. Our sample gave streaks 06-01 to 06-03 (3 days), 06-05 to 06-06 (2 days), and 06-10 (1 day) for customer 1.

</details>

**10. Find missing ticket numbers in a table holding ids 1, 2, 3, 7, 8, 12.**

<details>
<summary>Answer</summary>

```sql
WITH x AS (SELECT id, lead(id) OVER (ORDER BY id) AS next_id FROM ticket)
SELECT id + 1 AS gap_from, next_id - 1 AS gap_to
FROM x
WHERE next_id - id > 1;
```

Returns the ranges 4 to 6 and 9 to 11. `lead` brings the next id onto each row, and any difference greater than 1 marks a gap.

</details>
