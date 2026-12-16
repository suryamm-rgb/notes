# SQL SELECT and Filtering

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [SELECT Basics and Expressions](#1-select-basics-and-expressions)
2. [Column and Table Aliases](#2-column-and-table-aliases)
3. [DISTINCT and DISTINCT ON](#3-distinct-and-distinct-on)
4. [WHERE and Comparison Operators](#4-where-and-comparison-operators)
5. [AND, OR, NOT and Precedence](#5-and-or-not-and-precedence)
6. [IN, BETWEEN, and Range Filtering](#6-in-between-and-range-filtering)
7. [Pattern Matching: LIKE, ILIKE, and Regular Expressions](#7-pattern-matching-like-ilike-and-regular-expressions)
8. [NULL and Three-Valued Logic](#8-null-and-three-valued-logic)
9. [Conditional Expressions: CASE, COALESCE, NULLIF](#9-conditional-expressions-case-coalesce-nullif)
10. [ORDER BY](#10-order-by)
11. [LIMIT, OFFSET, and FETCH FIRST](#11-limit-offset-and-fetch-first)
12. [Pagination Strategies: OFFSET vs Keyset](#12-pagination-strategies-offset-vs-keyset)
13. [Logical Execution Order and Alias Rules](#13-logical-execution-order-and-alias-rules)
14. [Quick Cheat Sheet](#quick-cheat-sheet)
15. [Practice Questions](#practice-questions)

> All outputs below were produced on PostgreSQL 18.4 with the seed from note 00, with `SET timezone = 'UTC'` and `\pset null '(null)'` so NULLs are visible. Re-run the seed script any time to reset.

Tables used here (see note 00 for full DDL): `customers(id, name, email, country, referred_by, is_active, created_at)`, `products(id, name, category, price, stock)`, `orders(id, customer_id, status, ordered_at)`, `order_items(id, order_id, product_id, quantity, unit_price)`.

---

## 1. SELECT Basics and Expressions

`SELECT` reads rows. The minimum is a list of columns and a source table.

```sql
SELECT id, name, country FROM customers;
```

| id | name | country |
|---|---|---|
| 1 | Alice Johnson | USA |
| 2 | Bob Smith | USA |
| 3 | Charlie Brown | UK |
| 4 | Diana Prince | Canada |
| 5 | Ethan Hunt | USA |
| 6 | Fiona Gallagher | Ireland |
| 7 | George Miller | (null) |
| 8 | Hannah Lee | Canada |

`SELECT *` returns every column. It is fine in `psql` exploration, but in application code it is fragile (adding a column changes your payload, and large `text`/`jsonb` columns get dragged over the network) and it blocks index-only scans. List the columns you need.

### Expressions

A select list item can be any expression: arithmetic, functions, string operations, casts.

```sql
SELECT price, price * 1.2 AS with_tax FROM products WHERE id IN (1, 4, 6);
```

| price | with_tax |
|---|---|
| 1200.00 | 1440.000 |
| 75.50 | 90.600 |
| 9.99 | 11.988 |

`numeric` multiplication keeps decimal places exact (no floating-point error), which is why money should be `numeric`.

```sql
SELECT 10/3 AS int_div, 10/3.0 AS dec_div, 10 % 3 AS modulo, 2^10 AS pow, 'a' || 'b' AS cat;
```

| int_div | dec_div | modulo | pow | cat |
|---|---|---|---|---|
| 3 | 3.3333333333333333 | 1 | 1024 | ab |

Common mistake: **integer division**. `10/3` is `3` because both operands are integers. Cast one side (`10/3.0` or `10::numeric/3`) when you want a fraction. (In JavaScript `10/3` is 3.33, so this surprises full-stack developers.)

### Handy scalar functions

```sql
SELECT length(name), left(name, 3), substring(name from 2 for 3), position('o' in name)
FROM customers WHERE id = 1;
```

| length | left | substring | position |
|---|---|---|---|
| 13 | Ali | lic | 8 |

`SELECT` without `FROM` is allowed in PostgreSQL (`SELECT 1 + 1;`), which is perfect for testing expressions.

### Casting

```sql
SELECT '42'::int, CAST('2025-01-05' AS date), now()::date;
```

`::type` is PostgreSQL shorthand; `CAST(x AS type)` is the standard form.

---

## 2. Column and Table Aliases

An **alias** renames a column in the output or a table inside the query.

```sql
SELECT name AS customer_name, upper(country) AS country_code
FROM customers
WHERE id <= 3;
```

| customer_name | country_code |
|---|---|
| Alice Johnson | USA |
| Bob Smith | USA |
| Charlie Brown | UK |

Rules:

- `AS` is optional but recommended for readability. Forgetting a comma between columns silently creates an alias! `SELECT id name FROM customers` returns the `id` column renamed to `name`.
- Aliases with spaces or capitals need double quotes: `AS "Customer Name"`. Prefer `snake_case`.
- Table aliases shorten qualified names and are mandatory for self-joins: `FROM customers c`.
- Output column names become JSON keys in your API, so alias to what the frontend expects (`AS "createdAt"` if you must, or map in code).

```sql
SELECT c.id, c.name
FROM customers AS c
WHERE c.is_active;
```

### Where an alias can be used

| Clause | Can use a `SELECT` alias? |
|---|---|
| `WHERE` | No |
| `GROUP BY` | Yes (PostgreSQL extension) |
| `HAVING` | No |
| `ORDER BY` | Yes |
| Another expression in the same `SELECT` | No |

```sql
-- ERROR: column "with_tax" does not exist
-- SELECT price * 1.2 AS with_tax FROM products WHERE with_tax > 100;

-- Fix 1: repeat the expression
SELECT name, price * 1.2 AS with_tax FROM products WHERE price * 1.2 > 100;

-- Fix 2: a subquery (or CTE)
SELECT * FROM (SELECT name, price * 1.2 AS with_tax FROM products) p WHERE with_tax > 100;
```

---

## 3. DISTINCT and DISTINCT ON

`DISTINCT` removes duplicate rows from the result (comparing the entire select list).

```sql
SELECT DISTINCT country FROM customers ORDER BY country;
```

| country |
|---|
| Canada |
| Ireland |
| UK |
| USA |
| (null) |

Observations:

- NULL appears once. For `DISTINCT` (and `GROUP BY`), NULLs are considered equal to each other, even though `NULL = NULL` is not true in `WHERE`.
- `NULL` sorts **last** in ascending order by default in PostgreSQL.
- `DISTINCT` on several columns dedupes the *combination*: `SELECT DISTINCT country, is_active ...`.

Count distinct values with `count(DISTINCT country)`; note it ignores NULL (returns 4 here).

### DISTINCT ON (PostgreSQL specific): first row per group

"Latest order per customer" is one of the most common real-world queries.

```sql
SELECT DISTINCT ON (customer_id) customer_id, id AS order_id, ordered_at
FROM orders
ORDER BY customer_id, ordered_at DESC;
```

| customer_id | order_id | ordered_at |
|---|---|---|
| 1 | 3 | 2025-06-20 09:15:00+00 |
| 2 | 5 | 2025-04-05 18:45:00+00 |
| 3 | 7 | 2025-05-12 14:00:00+00 |
| 4 | 9 | 2025-07-02 09:00:00+00 |
| 5 | 10 | 2025-04-01 20:00:00+00 |
| 6 | 11 | 2025-05-25 13:30:00+00 |
| 8 | 12 | 2025-07-10 08:00:00+00 |

How it works: rows are sorted by `ORDER BY`, then for each distinct `customer_id` only the **first** row is kept. The `ORDER BY` must start with the `DISTINCT ON` expressions, and the second sort key decides which row is "first".

Common mistake: omitting `ORDER BY`. The row kept is then arbitrary. A portable alternative is `ROW_NUMBER()` (see note 06).

---

## 4. WHERE and Comparison Operators

`WHERE` keeps only rows for which the condition is **true** (not false, not NULL).

| Operator | Meaning |
|---|---|
| `=` | equal |
| `<>` or `!=` | not equal |
| `<`, `<=`, `>`, `>=` | ordering |
| `IS NULL`, `IS NOT NULL` | NULL tests |
| `IS DISTINCT FROM` | NULL-safe inequality |
| `IS NOT DISTINCT FROM` | NULL-safe equality |
| `BETWEEN a AND b` | inclusive range |
| `IN (...)` | membership |
| `LIKE`, `ILIKE`, `~`, `~*` | pattern matching |

```sql
SELECT name, price FROM products WHERE price >= 100 AND category = 'electronics';
```

Boolean columns can be used directly:

```sql
SELECT name FROM customers WHERE is_active;        -- same as is_active = true
SELECT name FROM customers WHERE NOT is_active;    -- Ethan Hunt
```

### Comparing dates and timestamps

```sql
SELECT id, status, ordered_at
FROM orders
WHERE ordered_at >= '2025-04-01' AND ordered_at < '2025-05-01';
```

| id | status | ordered_at |
|---|---|---|
| 5 | cancelled | 2025-04-05 18:45:00+00 |
| 8 | paid | 2025-04-20 10:10:00+00 |
| 10 | delivered | 2025-04-01 20:00:00+00 |

Best practice: use a **half-open range** (`>= start AND < next_start`) for timestamps. `BETWEEN '2025-04-01' AND '2025-04-30'` would miss everything on April 30 after midnight, because `'2025-04-30'` means `00:00:00`.

Also avoid wrapping an indexed column in a function: `WHERE ordered_at::date = '2025-04-01'` cannot use a plain index on `ordered_at`, while the range form can. (We only have tiny tables here, so you will not feel it locally, but production tables will.)

### Comparing mixed types

String-to-number comparisons are strict in PostgreSQL:

```sql
SELECT 'x' IN (1);
-- ERROR: invalid input syntax for type integer: "x"
```

PostgreSQL does not silently coerce like MySQL does. This is a feature: it catches bugs.

---

## 5. AND, OR, NOT and Precedence

`NOT` binds tighter than `AND`, which binds tighter than `OR`. Use parentheses to be explicit.

```sql
-- Reads as: status='paid' OR (status='shipped' AND ordered_at < '2025-04-01')
SELECT id, status FROM orders
WHERE status = 'paid' OR status = 'shipped' AND ordered_at < '2025-04-01';
```

| id | status |
|---|---|
| 3 | paid |
| 6 | shipped |
| 8 | paid |

```sql
-- What was probably intended
SELECT id, status FROM orders
WHERE (status = 'paid' OR status = 'shipped') AND ordered_at < '2025-05-01';
```

| id | status |
|---|---|
| 6 | shipped |
| 8 | paid |

Same-looking queries, different results: this is one of the most common SQL bugs. **Always parenthesize mixed AND/OR.**

Dynamic filters in application code: build `WHERE` clauses with a base `WHERE true` (or `1=1`) and append `AND ...` conditions, using parameters:

```sql
SELECT * FROM products
WHERE true
  AND ($1::text IS NULL OR category = $1)
  AND ($2::numeric IS NULL OR price <= $2);
```

This "optional filter" pattern keeps a single prepared statement for many filter combinations.

---

## 6. IN, BETWEEN, and Range Filtering

### IN

```sql
SELECT name, country FROM customers WHERE country IN ('USA', 'UK');
```

| name | country |
|---|---|
| Alice Johnson | USA |
| Bob Smith | USA |
| Charlie Brown | UK |
| Ethan Hunt | USA |

`IN (a, b, c)` is shorthand for `= a OR = b OR = c`. `IN` can also take a subquery (note 05) and, in application code, an array: `WHERE country = ANY($1)` with a single array parameter is the idiomatic way to pass a list from Node or Python.

```sql
SELECT name FROM customers WHERE id = ANY(ARRAY[1, 3, 5]);   -- Alice, Charlie, Ethan
```

### NOT IN and the NULL trap

```sql
SELECT name FROM customers WHERE country NOT IN ('USA', 'UK');
```

| name |
|---|
| Diana Prince |
| Fiona Gallagher |
| Hannah Lee |

George (country NULL) is **not returned**: `NULL NOT IN ('USA','UK')` evaluates to NULL, not true. Worse, if the list itself contains a NULL, `NOT IN` returns **no rows at all**:

```sql
SELECT name FROM customers WHERE country NOT IN ('UK', NULL);
-- (0 rows)
```

Why: `country <> 'UK' AND country <> NULL`. The second part is never true. We expand on this in section 8 and note 05.

### BETWEEN

```sql
SELECT name, price FROM products WHERE price BETWEEN 25 AND 150 ORDER BY price;
```

| name | price |
|---|---|
| Mouse | 25.00 |
| Desk Lamp | 35.00 |
| Keyboard | 75.50 |
| Headphones | 150.00 |

`BETWEEN a AND b` is inclusive on both ends: `>= a AND <= b`. `NOT BETWEEN` and `BETWEEN SYMMETRIC` (order of bounds does not matter) also exist.

### ANY / ALL with comparison

```sql
SELECT * FROM products WHERE price > ALL(ARRAY[100, 500]);   -- price > 100 AND price > 500
```

Returns Laptop and Smartphone.

---

## 7. Pattern Matching: LIKE, ILIKE, and Regular Expressions

### LIKE

| Wildcard | Meaning |
|---|---|
| `%` | any sequence (including empty) |
| `_` | exactly one character |

```sql
SELECT name FROM customers WHERE name LIKE 'A%' OR name LIKE '%son';   -- Alice Johnson
SELECT name FROM customers WHERE name LIKE '_ob%';                     -- Bob Smith
```

`LIKE` is **case-sensitive** in PostgreSQL. Use `ILIKE` for case-insensitive:

```sql
SELECT name FROM customers WHERE name ILIKE '%LEE%';     -- Hannah Lee
```

To match a literal `%` or `_`, escape it: `LIKE '100\%'` (default escape character is backslash) or `LIKE '100!%' ESCAPE '!'`.

Performance notes:

- `LIKE 'abc%'` (anchored prefix) can use a btree index only with the right operator class (`text_pattern_ops`) or a `C` collation.
- `LIKE '%abc%'` cannot use a normal btree. For search boxes, use the `pg_trgm` extension with a GIN index (`CREATE EXTENSION pg_trgm; CREATE INDEX ... USING gin (name gin_trgm_ops);`). Not run locally here, so treat that as unverified locally.
- Never build patterns by concatenating raw user input; pass `'%' || $1 || '%'` with a parameter, and escape `%`/`_` if users should not be able to use wildcards.

### SIMILAR TO

SQL-standard hybrid of LIKE and regex. Rarely used.

```sql
SELECT name FROM customers WHERE name SIMILAR TO '(Alice|Bob)%';   -- Alice Johnson, Bob Smith
```

### POSIX regular expressions

| Operator | Meaning |
|---|---|
| `~` | matches, case-sensitive |
| `~*` | matches, case-insensitive |
| `!~` | does not match |
| `!~*` | does not match, case-insensitive |

```sql
SELECT name FROM customers WHERE email ~ '^[a-c]';              -- Alice, Bob, Charlie
SELECT name FROM customers WHERE name ~* '^(alice|bob)\y';      -- Alice Johnson, Bob Smith
```

Gotcha verified while writing this note: in PostgreSQL regular expressions the **word boundary is `\y`**, not `\b`. In PostgreSQL's regex flavor `\b` means a backspace character, so `'^(alice|bob)\b'` silently matched **zero rows**. Other handy classes: `\d`, `\s`, `\w`, `[[:alpha:]]`, `\m` (start of word), `\M` (end of word).

Regex functions:

```sql
SELECT name,
       regexp_replace(email, '@.*$', '')       AS handle,
       substring(email from '@(.*)$')          AS domain
FROM customers WHERE id <= 2;
```

| name | handle | domain |
|---|---|---|
| Alice Johnson | alice | example.com |
| Bob Smith | bob | example.com |

Others: `regexp_match(text, pattern)` (first match as array), `regexp_matches(..., 'g')` (all matches), `regexp_split_to_table`, `regexp_count`.

### Choosing the right tool

| Need | Use |
|---|---|
| Starts with / ends with / contains, case-sensitive | `LIKE` |
| Same, case-insensitive | `ILIKE` |
| Complex validation or extraction | `~`, `regexp_*` |
| Fast fuzzy search at scale | `pg_trgm` or full-text search (`tsvector`) |

---

## 8. NULL and Three-Valued Logic

NULL means **unknown / missing**, not zero and not empty string. Because of that, SQL logic has three truth values: TRUE, FALSE, and UNKNOWN (represented by NULL).

```sql
SELECT NULL = NULL                 AS eq,
       NULL IS NULL                AS isnull,
       true AND NULL               AS and_null,
       false AND NULL              AS false_and_null,
       true OR NULL                AS true_or_null,
       NOT NULL::boolean           AS not_null;
```

| eq | isnull | and_null | false_and_null | true_or_null | not_null |
|---|---|---|---|---|---|
| (null) | t | (null) | f | t | (null) |

Truth tables:

| a | b | a AND b | a OR b |
|---|---|---|---|
| T | T | T | T |
| T | F | F | T |
| T | U | U | T |
| F | F | F | F |
| F | U | F | U |
| U | U | U | U |

`NOT U = U`. Remember: `FALSE AND anything = FALSE` and `TRUE OR anything = TRUE`; everything else involving UNKNOWN stays UNKNOWN.

### Consequences for WHERE

`WHERE` keeps a row only if the condition is **TRUE**. So:

```sql
SELECT name FROM customers WHERE country <> 'USA';
```

| name |
|---|
| Charlie Brown |
| Diana Prince |
| Fiona Gallagher |
| Hannah Lee |

George (NULL country) is missing, because `NULL <> 'USA'` is UNKNOWN. To include him, use the NULL-safe operator:

```sql
SELECT name FROM customers WHERE country IS DISTINCT FROM 'USA';
```

That returns 5 rows, including George Miller.

Testing for NULL:

```sql
SELECT name, country FROM customers WHERE country IS NULL;
```

| name | country |
|---|---|
| George Miller | (null) |

`WHERE country = NULL` never matches anything. This is the #1 NULL mistake.

A neat demonstration: this sounds like it must return all 8 rows, but it returns 7:

```sql
SELECT count(*) FROM customers WHERE country = 'USA' OR country <> 'USA';   -- 7, not 8
```

### NULL in other places

| Context | Behavior |
|---|---|
| Arithmetic | `5 + NULL` is NULL |
| String concat `\|\|` | `'a' \|\| NULL` is NULL (use `concat()` to ignore NULLs) |
| `count(*)` vs `count(col)` | `count(col)` skips NULLs |
| `SUM`, `AVG`, `MIN`, `MAX` | ignore NULLs (return NULL if all are NULL) |
| `ORDER BY` | NULLs sort last ascending, first descending (by default) |
| `DISTINCT`, `GROUP BY` | NULLs are grouped together |
| `UNIQUE` constraint | Multiple NULLs are allowed (PostgreSQL 15+ has `NULLS NOT DISTINCT`) |
| `CHECK` constraint | NULL passes (unknown is not a violation) |

### Full-stack tip

JavaScript `null`/`undefined` map to SQL NULL, and a query parameter bound to NULL in `col = $1` matches nothing. If an API filter is optional, use `col IS NOT DISTINCT FROM $1` or the optional filter pattern shown in section 5.

---

## 9. Conditional Expressions: CASE, COALESCE, NULLIF

### CASE

```sql
SELECT name, stock > 0 AS in_stock,
       CASE WHEN stock = 0 THEN 'out'
            WHEN stock < 10 THEN 'low'
            ELSE 'ok' END AS level
FROM products ORDER BY id;
```

The result shows `Desk Lamp` as `out`, `Standing Desk` as `low`, and everything else as `ok`. `CASE` returns the first matching branch; without `ELSE` unmatched rows give NULL.

### COALESCE: first non-NULL

```sql
SELECT coalesce(country, 'unknown') AS country, count(*)
FROM customers GROUP BY 1 ORDER BY 1;
```

| country | count |
|---|---|
| Canada | 2 |
| Ireland | 1 |
| UK | 1 |
| unknown | 1 |
| USA | 3 |

Note `ORDER BY` here is by the text, so `unknown` sorts between `UK` and `USA` in this database's collation (en_US-style, case-insensitive-ish ordering). Sort order of text depends on the **collation**; a `C` collation would put uppercase before lowercase.

### NULLIF: turn a value into NULL

```sql
SELECT name, nullif(country, 'USA') AS c FROM customers WHERE id <= 3;
```

| name | c |
|---|---|
| Alice Johnson | (null) |
| Bob Smith | (null) |
| Charlie Brown | UK |

Classic use: avoid division by zero: `total / nullif(count, 0)` gives NULL instead of an error.

---

## 10. ORDER BY

Without `ORDER BY`, row order is **not guaranteed**, even if it looks stable today. Always sort when order matters (and always for pagination).

```sql
SELECT name, category, price FROM products ORDER BY category, price DESC;
```

| name | category | price |
|---|---|---|
| Keyboard | accessories | 75.50 |
| Mouse | accessories | 25.00 |
| USB-C Cable | accessories | 9.99 |
| Laptop | electronics | 1200.00 |
| Smartphone | electronics | 800.00 |
| Headphones | electronics | 150.00 |
| Standing Desk | home | 450.00 |
| Office Chair | home | 220.00 |
| Desk Lamp | home | 35.00 |
| Notebook | stationery | 4.50 |

Features:

- Multiple keys, each with its own `ASC` (default) or `DESC`.
- By position: `ORDER BY 2 DESC` (handy in ad hoc queries, avoid in committed code).
- By alias or expression: `ORDER BY price * stock DESC`.
- `NULLS FIRST` / `NULLS LAST` control NULL placement.

```sql
SELECT id, name, country FROM customers ORDER BY country DESC NULLS LAST;
```

This lists Alice, Bob, Ethan (USA), Charlie (UK), Fiona (Ireland), Diana, Hannah (Canada), and finally George (NULL). Notice the order among ties (the USA rows) was shown as ids 1, 2, 5 here, but that tie order is not guaranteed. **Add a unique tie-breaker** such as `, id` to make results deterministic.

```sql
SELECT id, name, country FROM customers ORDER BY country NULLS FIRST, name DESC;
```

George (NULL) comes first, then Hannah Lee and Diana Prince (Canada, names descending), and so on.

Common mistakes:

- Sorting numbers stored as text: `'10' < '9'` alphabetically. Store numbers as numeric types.
- Sorting large results without a supporting index forces a sort in memory or on disk. A btree index on `(category, price DESC)` can serve the query above directly.

---

## 11. LIMIT, OFFSET, and FETCH FIRST

```sql
SELECT id, name, price FROM products ORDER BY price DESC LIMIT 3;
```

| id | name | price |
|---|---|---|
| 1 | Laptop | 1200.00 |
| 2 | Smartphone | 800.00 |
| 10 | Standing Desk | 450.00 |

```sql
SELECT id, name, price FROM products ORDER BY price DESC LIMIT 3 OFFSET 3;
```

| id | name | price |
|---|---|---|
| 8 | Office Chair | 220.00 |
| 3 | Headphones | 150.00 |
| 4 | Keyboard | 75.50 |

`OFFSET n` skips the first n rows. Page `p` of size `s` is `LIMIT s OFFSET (p-1)*s`.

### The SQL-standard form: FETCH FIRST

```sql
SELECT id, name, price FROM products
ORDER BY price DESC, id
FETCH FIRST 3 ROWS ONLY;
```

Same as `LIMIT 3`. You can also write `OFFSET 3 ROWS FETCH NEXT 3 ROWS ONLY`. This form is portable to Oracle and SQL Server.

### WITH TIES

`WITH TIES` also returns additional rows that tie with the last row, per the `ORDER BY`.

```sql
SELECT id, category, price FROM products ORDER BY category FETCH FIRST 3 ROWS WITH TIES;
```

| id | category | price |
|---|---|---|
| 4 | accessories | 75.50 |
| 5 | accessories | 25.00 |
| 6 | accessories | 9.99 |

All three accessories tie, so exactly three rows return. With `FETCH FIRST 2 ROWS WITH TIES` you would still get all three, because the 3rd ties with the 2nd. `WITH TIES` requires an `ORDER BY`. When no ties exist (e.g. `ORDER BY price DESC` fetching 2) it behaves like a normal limit:

| id | name | price |
|---|---|---|
| 1 | Laptop | 1200.00 |
| 2 | Smartphone | 800.00 |

### Rules and mistakes

- `LIMIT` without `ORDER BY` returns arbitrary rows.
- `LIMIT ALL` and `LIMIT NULL` mean no limit; `OFFSET 0` means skip nothing.
- `LIMIT` takes parameters: `LIMIT $1 OFFSET $2`. Validate and cap the page size in your API (for example, max 100) to avoid abuse.

---

## 12. Pagination Strategies: OFFSET vs Keyset

### OFFSET pagination: simple but flawed

```sql
SELECT id, name FROM products ORDER BY id LIMIT 3 OFFSET 3;   -- page 2: ids 4, 5, 6
```

Problems:

1. **Slow for deep pages.** To return page 10,000 the database still reads and discards all earlier rows. Cost grows linearly with the offset.
2. **Unstable under writes.** If a row is inserted or deleted while the user is paging, items shift: they see duplicates or miss rows.

### Keyset (seek) pagination: stable and fast

Instead of "skip N rows," say "give me rows after the last one I saw." The client sends the last row's sort key.

```sql
-- Page 1
SELECT id, name FROM products ORDER BY id LIMIT 3;
-- ids 1, 2, 3

-- Page 2: after last id seen (3)
SELECT id, name FROM products WHERE id > 3 ORDER BY id LIMIT 3;
-- ids 4, 5, 6 (Keyboard, Mouse, USB-C Cable)

-- Page 3
SELECT id, name FROM products WHERE id > 6 ORDER BY id LIMIT 3;
-- ids 7, 8, 9 (Desk Lamp, Office Chair, Notebook)
```

With an index on the key, each page is an index range scan whose cost is independent of depth.

### Keyset on a non-unique sort column

Sorting by `ordered_at` DESC (timestamps may tie), you need a **tie-breaker** and a **row comparison**:

```sql
-- Newest first
SELECT id, ordered_at FROM orders
ORDER BY ordered_at DESC, id DESC
LIMIT 3;
```

| id | ordered_at |
|---|---|
| 12 | 2025-07-10 08:00:00+00 |
| 9 | 2025-07-02 09:00:00+00 |
| 3 | 2025-06-20 09:15:00+00 |

```sql
-- Next page: after (ordered_at = '2025-06-20 09:15', id = 3)
SELECT id, ordered_at FROM orders
WHERE (ordered_at, id) < ('2025-06-20 09:15+00', 3)
ORDER BY ordered_at DESC, id DESC
LIMIT 3;
```

| id | ordered_at |
|---|---|
| 11 | 2025-05-25 13:30:00+00 |
| 7 | 2025-05-12 14:00:00+00 |
| 8 | 2025-04-20 10:10:00+00 |

`(a, b) < (x, y)` is a **row-value comparison**: it is true when `a < x`, or `a = x AND b < y`. It maps neatly to a composite index `(ordered_at DESC, id DESC)`. Both columns must be sorted in the same direction for the row comparison form to work as shown.

### Trade-offs

| | OFFSET | Keyset |
|---|---|---|
| Jump to page N | Yes | No (next/previous only) |
| Deep page speed | Slow | Fast |
| Stable with concurrent writes | No | Yes |
| Implementation | Trivial | Needs a cursor token |
| Total count | `count(*)` separately | `count(*)` separately |

Full-stack tip: expose an opaque `cursor` (for example base64 of `{"t":"2025-06-20T09:15:00Z","id":3}`) in your API (GraphQL "connections" work the same way). Fetch `limit + 1` rows to learn whether a next page exists without a second query.

---

## 13. Logical Execution Order and Alias Rules

You write `SELECT` first, but the database evaluates it in a different order:

| Step | Clause | Effect |
|---|---|---|
| 1 | `FROM` / `JOIN` | build the row source |
| 2 | `WHERE` | filter rows (no aggregates, no select aliases) |
| 3 | `GROUP BY` | form groups |
| 4 | `HAVING` | filter groups |
| 5 | `SELECT` | compute expressions, aliases appear here |
| 6 | `DISTINCT` / `DISTINCT ON` | dedupe |
| 7 | `ORDER BY` | sort (can see aliases) |
| 8 | `LIMIT` / `OFFSET` | cut |

This explains why:

- `WHERE` cannot reference a `SELECT` alias or an aggregate.
- `ORDER BY` can use an alias.
- `LIMIT` applies after sorting, so `ORDER BY ... LIMIT` yields "top N".

Putting it together:

```sql
SELECT category,
       count(*)           AS products,
       round(avg(price), 2) AS avg_price
FROM products
WHERE stock > 0
GROUP BY category
HAVING count(*) >= 2
ORDER BY avg_price DESC
LIMIT 5;
```

| category | products | avg_price |
|---|---|---|
| electronics | 3 | 716.67 |
| home | 2 | 335.00 |
| accessories | 3 | 36.83 |

(`home` excludes the out-of-stock Desk Lamp, and `stationery` is dropped by `HAVING`. Aggregation is covered fully in note 03.)

---

## Quick Cheat Sheet

| Goal | Syntax |
|---|---|
| Rename column | `expr AS alias` |
| Unique rows | `SELECT DISTINCT ...` |
| First row per group | `SELECT DISTINCT ON (k) ... ORDER BY k, sort_col DESC` |
| Range (inclusive) | `x BETWEEN a AND b` |
| Time range | `ts >= a AND ts < b` |
| Membership | `x IN (...)`, `x = ANY($1)` |
| Case-insensitive match | `ILIKE` or `~*` |
| Word boundary in regex | `\y` (not `\b`) |
| NULL test | `IS NULL`, `IS NOT NULL` |
| NULL-safe equality | `IS NOT DISTINCT FROM` |
| Default for NULL | `coalesce(x, default)` |
| NULL on purpose | `nullif(x, 0)` |
| Sort with NULL control | `ORDER BY x DESC NULLS LAST` |
| Top N | `ORDER BY ... LIMIT n` or `FETCH FIRST n ROWS ONLY` |
| Include ties | `FETCH FIRST n ROWS WITH TIES` |
| Keyset page | `WHERE (k1, id) < (:k1, :id) ORDER BY k1 DESC, id DESC LIMIT n` |

Top mistakes: `= NULL`, `NOT IN` with NULLs, unparenthesized AND/OR, `BETWEEN` on timestamps, `LIMIT` without `ORDER BY`, integer division, forgetting a comma between select columns.

---

## Practice Questions

**1. Return the name and country of every customer whose country is NOT the USA, including customers with no country.**

<details>
<summary>Answer</summary>

```sql
SELECT name, country FROM customers WHERE country IS DISTINCT FROM 'USA';
```

`country <> 'USA'` would drop George Miller because `NULL <> 'USA'` is unknown. Result: 5 rows (Charlie, Diana, Fiona, George, Hannah).

</details>

**2. List the distinct categories in `products`, alphabetically.**

<details>
<summary>Answer</summary>

```sql
SELECT DISTINCT category FROM products ORDER BY category;
```

| category |
|---|
| accessories |
| electronics |
| home |
| stationery |

</details>

**3. Find products priced between 25 and 150 (inclusive), cheapest first.**

<details>
<summary>Answer</summary>

```sql
SELECT name, price FROM products WHERE price BETWEEN 25 AND 150 ORDER BY price;
```

Returns Mouse 25.00, Desk Lamp 35.00, Keyboard 75.50, Headphones 150.00. Both bounds are inclusive.

</details>

**4. Why does `SELECT name FROM customers WHERE country NOT IN ('UK', NULL)` return nothing?**

<details>
<summary>Answer</summary>

It expands to `country <> 'UK' AND country <> NULL`. The second comparison is never TRUE (it is UNKNOWN or FALSE), so the whole `AND` can never be TRUE. A row is kept only when the condition is TRUE. Remove the NULL from the list, or filter NULLs out of a subquery, or use `NOT EXISTS`.

</details>

**5. Find customers whose name contains "lee" regardless of case, and customers whose email starts with a letter from a to c.**

<details>
<summary>Answer</summary>

```sql
SELECT name FROM customers WHERE name ILIKE '%lee%';     -- Hannah Lee
SELECT name FROM customers WHERE email ~ '^[a-c]';       -- Alice, Bob, Charlie
```

</details>

**6. Return the 3 most expensive products, then the next 3.**

<details>
<summary>Answer</summary>

```sql
SELECT name, price FROM products ORDER BY price DESC, id LIMIT 3;            -- Laptop, Smartphone, Standing Desk
SELECT name, price FROM products ORDER BY price DESC, id LIMIT 3 OFFSET 3;   -- Office Chair, Headphones, Keyboard
```

The `id` tie-breaker keeps order deterministic.

</details>

**7. For each customer that has orders, return their most recent order (id and timestamp).**

<details>
<summary>Answer</summary>

```sql
SELECT DISTINCT ON (customer_id) customer_id, id AS order_id, ordered_at
FROM orders
ORDER BY customer_id, ordered_at DESC;
```

Seven rows come back (customers 1 to 6 and 8; George has no orders). The `ORDER BY` must start with `customer_id`.

</details>

**8. Explain the result of `SELECT count(*) FROM customers WHERE country = 'USA' OR country <> 'USA'` (8 customers exist).**

<details>
<summary>Answer</summary>

It returns 7. George's country is NULL, so `NULL = 'USA'` is UNKNOWN and `NULL <> 'USA'` is UNKNOWN. `UNKNOWN OR UNKNOWN` is UNKNOWN, and `WHERE` discards non-TRUE rows. This shows that SQL has three-valued logic: a row can be neither "equal" nor "not equal".

</details>

**9. Write a keyset pagination query returning the next 3 orders (newest first) after the last row seen: `ordered_at = '2025-06-20 09:15+00'`, `id = 3`.**

<details>
<summary>Answer</summary>

```sql
SELECT id, ordered_at FROM orders
WHERE (ordered_at, id) < ('2025-06-20 09:15+00', 3)
ORDER BY ordered_at DESC, id DESC
LIMIT 3;
```

Returns orders 11, 7, and 8. A composite index on `(ordered_at DESC, id DESC)` makes it fast regardless of how deep the page is.

</details>

**10. Why can `WHERE with_tax > 100` fail when `with_tax` is a `SELECT` alias, and how do you fix it?**

<details>
<summary>Answer</summary>

`WHERE` runs before `SELECT` in logical order, so the alias does not exist yet. Repeat the expression (`WHERE price * 1.2 > 100`) or compute the alias in a subquery or CTE and filter in the outer query. `ORDER BY` runs after `SELECT`, so it can use the alias.

</details>
