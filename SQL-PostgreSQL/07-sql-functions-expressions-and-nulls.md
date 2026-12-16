# SQL Functions, Expressions and NULLs in PostgreSQL

### Concepts explained step by step, from the basics to advanced

---

All examples use the shared sample schema (`customers`, `products`, `orders`, `order_items`) from note 00. Outputs shown were produced on PostgreSQL 18.4 in a scratch cluster with the sample rows listed in note 00 (5 customers, 5 products, 5 orders, 7 order items). Timestamps depend on the session `TimeZone`; where it matters it is set explicitly.

## Table of Contents

1. [Expressions, Operators and Literals](#1-expressions-operators-and-literals)
2. [String Functions](#2-string-functions)
3. [Pattern Matching: LIKE, ILIKE, SIMILAR TO and Regex](#3-pattern-matching-like-ilike-similar-to-and-regex)
4. [Numeric Functions and Precision](#4-numeric-functions-and-precision)
5. [Date and Time Basics](#5-date-and-time-basics)
6. [Timezones Without Pain](#6-timezones-without-pain)
7. [Intervals, Arithmetic, age and extract](#7-intervals-arithmetic-age-and-extract)
8. [date_trunc and Time Bucketing](#8-date_trunc-and-time-bucketing)
9. [generate_series: Calendars and Gap Filling](#9-generate_series-calendars-and-gap-filling)
10. [Formatting and Parsing: to_char, to_date, format](#10-formatting-and-parsing-to_char-to_date-format)
11. [CASE Expressions](#11-case-expressions)
12. [Casting and Type Conversion](#12-casting-and-type-conversion)
13. [NULL: Three-Valued Logic](#13-null-three-valued-logic)
14. [COALESCE, NULLIF and Friends](#14-coalesce-nullif-and-friends)
15. [NULL Handling Patterns for Real Applications](#15-null-handling-patterns-for-real-applications)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. Expressions, Operators and Literals

An expression is anything that produces a value: a literal, a column, a function call, an operator combination, a subquery. You can use expressions in `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, `JOIN ... ON`, `CHECK` constraints, `DEFAULT` and index definitions.

```sql
select 1 + 2 * 3 as math,            -- 7 (usual precedence)
       'Hello' || ', ' || 'World' as greeting,
       10 between 1 and 20 as in_range,
       'x' in ('x', 'y') as in_list;
```

| math | greeting     | in_range | in_list |
|------|--------------|----------|---------|
| 7    | Hello, World | t        | t       |

Key ideas:

- `SELECT` does not need a `FROM`. `select now();` is valid and handy for experiments.
- Column aliases (`as total_with_tax`) can be used in `ORDER BY` and `GROUP BY` but **not** in `WHERE` of the same query level. Wrap in a subquery or CTE if you need that.
- String literals use single quotes. Double quotes are for identifiers (`"user"`, `"Order Total"`). Mixing them up is a classic beginner error.
- Dollar quoting (`$$text with 'quotes'$$`) avoids escaping and is used for function bodies.

```sql
select e'line1\nline2' as escaped, $$it's fine$$ as dollar_quoted;
```

Common mistake: `where name = "Asha"` raises `column "Asha" does not exist` because double quotes mean an identifier.

Full-stack tip: never build SQL by concatenating user input. Use parameters (`$1`, `$2`) through your driver (node-postgres, Prisma, SQLAlchemy). Expressions in this note are all safe when values arrive as bound parameters.

## 2. String Functions

```sql
select upper('hello') as up, lower('HeLLo') as low, initcap('hello world') as title,
       length('héllo') as chars, octet_length('héllo') as bytes;
```

| up    | low   | title       | chars | bytes |
|-------|-------|-------------|-------|-------|
| HELLO | hello | Hello World | 5     | 6     |

`length` counts characters; `octet_length` counts bytes (UTF-8 `é` takes 2 bytes). Matters when a limit is in bytes, for example a 255-byte index key.

### Concatenation

```sql
select 'a' || 'b' || 1 as op,                  -- ab1  (|| converts the non-text operand)
       concat('a', NULL, 'b') as c,              -- ab   (concat ignores NULL)
       concat_ws('-', 'a', NULL, 'c') as cws;    -- a-c  (separator, skips NULL)
```

| op  | c  | cws |
|-----|----|-----|
| ab1 | ab | a-c |

The `||` operator returns NULL if any operand is NULL (`'a' || NULL` is NULL). `concat` and `concat_ws` skip NULLs. Pick deliberately.

### Slicing and searching

```sql
select substring('PostgreSQL' from 1 for 4) as s1,
       left('PostgreSQL', 4) as l,
       right('PostgreSQL', 3) as r,
       position('SQL' in 'PostgreSQL') as pos,
       strpos('PostgreSQL', 'g') as strpos;
```

| s1   | l    | r   | pos | strpos |
|------|------|-----|-----|--------|
| Post | Post | SQL | 8   | 5      |

SQL strings are **1-indexed**. `position` returns 0 when the substring is not found.

### Trimming, padding, replacing

```sql
select trim('  hi  ') as t, ltrim('xxhixx', 'x') as lt, rtrim('xxhixx', 'x') as rt, btrim('xxhixx', 'x') as bt;
select replace('a-b-c', '-', '/') as rep, translate('12345', '143', 'ax') as tr,
       repeat('ab', 3) as rpt, reverse('abc') as rev, lpad('7', 3, '0') as lp, rpad('7', 3, '*') as rp;
```

| t  | lt   | rt   | bt |
|----|------|------|----|
| hi | hixx | xxhi | hi |

| rep   | tr   | rpt    | rev | lp  | rp  |
|-------|------|--------|-----|-----|-----|
| a/b/c | a2x5 | ababab | cba | 007 | 7** |

`translate` maps characters one to one (`1`->`a`, `4`->`x`, `3` is deleted because the replacement list is shorter). `lpad` is the standard way to zero-pad invoice numbers: `'INV-' || lpad(id::text, 6, '0')`.

### Splitting and aggregating

```sql
select split_part('a,b,c', ',', 2) as part,
       string_to_array('a,b,c', ',') as arr,
       regexp_replace('Phone: 555-1234', '\d', '#', 'g') as masked,
       regexp_match('order #123', '#(\d+)') as m;
```

| part | arr     | masked          | m     |
|------|---------|-----------------|-------|
| b    | {a,b,c} | Phone: ###-#### | {123} |

```sql
select string_agg(name, ', ' order by name) as all_customers from customers;
```

| all_customers                                              |
|------------------------------------------------------------|
| Asha Rao, Ben Carter, Chloe Dubois, Dev Patel, Eva Müller |

`string_agg` is the SQL way to build comma-separated lists. Always give it an `ORDER BY` inside the call for deterministic output. Also available: `array_agg`, and `regexp_split_to_table` for splitting a string into rows.

### Safe string building with format

```sql
select format('%s has %s orders (%I, %L)', 'Asha', 2, 'my col', 'it''s') as msg;
```

| msg                                   |
|---------------------------------------|
| Asha has 2 orders ("my col", 'it''s') |

`%s` is a plain string, `%I` quotes as an identifier, `%L` quotes as a literal (and renders NULL as `NULL`). `%I` and `%L` are what you use in dynamic SQL inside PL/pgSQL (see note 12) to avoid injection.

Common mistakes:

- Doing `lower(email) = lower($1)` on a big table without an expression index (see note 09). Or store emails in a `citext` column.
- Comparing text with trailing spaces; `char(n)` pads and surprises people. Prefer `text` or `varchar`.
- Using `length` to validate byte limits.

## 3. Pattern Matching: LIKE, ILIKE, SIMILAR TO and Regex

```sql
select name, email from customers where email ilike 'ASHA%';
select 'abc' like 'a%'              as like_,       -- % = any chars, _ = one char
       'abc' similar to '(a|b)%'    as similar_,
       'abc' ~ '^a.c$'              as regex,        -- case sensitive
       'ABC' ~* 'abc'               as regex_ci;     -- case insensitive
```

| name     | email            |
|----------|------------------|
| Asha Rao | asha@example.com |

| like_ | similar_ | regex | regex_ci |
|-------|----------|-------|----------|
| t     | t        | t     | t        |

| Operator  | Meaning                                     |
|-----------|---------------------------------------------|
| `LIKE`    | SQL wildcard match, case sensitive          |
| `ILIKE`   | PostgreSQL extension, case insensitive      |
| `~`, `~*` | POSIX regex match, case sensitive/insensitive |
| `!~`, `!~*` | negated regex                             |

Performance notes (details in note 09 and note 13):

- `LIKE 'abc%'` (prefix) can use a B-tree index only if the index uses `text_pattern_ops` or the database collation is `C`.
- `LIKE '%abc%'` (contains) cannot use a B-tree. Use a `pg_trgm` GIN index.
- Escape literal `%` or `_` with a backslash: `like '50\%%'`.

## 4. Numeric Functions and Precision

```sql
select ceil(4.2) as ceil, floor(-4.2) as floor, round(2.5) as r25, round(3.5) as r35,
       round(2.567, 2) as r2, trunc(2.567, 1) as t1, mod(10, 3) as m, 10 % 3 as pct,
       abs(-5) as abs, power(2, 10) as pow, sqrt(16) as sqrt;
```

| ceil | floor | r25 | r35 | r2   | t1  | m | pct | abs | pow  | sqrt |
|------|-------|-----|-----|------|-----|---|-----|-----|------|------|
| 5    | -5    | 3   | 4   | 2.57 | 2.5 | 1 | 1   | 5   | 1024 | 4    |

For `numeric`, `round` rounds half away from zero (2.5 -> 3). For `double precision` the result follows the platform's rounding mode (banker-like for exact halves). Do not depend on it for money.

### Integer vs decimal division

```sql
select 7 / 2 as int_div, 7 / 2.0 as dec_div, 5 / 2::numeric as cast_div, div(7, 2) as div_fn;
```

| int_div | dec_div            | cast_div           | div_fn |
|---------|--------------------|--------------------|--------|
| 3       | 3.5000000000000000 | 2.5000000000000000 | 3      |

Two integers divide as integers and truncate. This is the number one source of "my percentage is always 0" bugs: `count(*) / total` is 0; use `count(*)::numeric / total` or `100.0 * count(*) / total`.

### Money: use numeric, not float

```sql
select 0.1::float8 + 0.2::float8 as float_sum, 0.1::numeric + 0.2::numeric as numeric_sum;
```

| float_sum           | numeric_sum |
|---------------------|-------------|
| 0.30000000000000004 | 0.3         |

`numeric(12,2)` stores exact decimals (that is why `orders.total` and `products.price` use it). Use `integer` cents as an alternative. Avoid the `money` type: it depends on locale settings.

### Overflow and types

```sql
select 2147483647::bigint + 1 as ok;
select 2147483647 + 1;
```

The second statement fails with `ERROR:  integer out of range`. Integer literals that fit in 32 bits are `integer`; arithmetic stays in `integer` until you cast. Use `bigint` for ids and counters that can pass 2 billion.

### Aggregates and friends

```sql
select round(avg(price), 2) as avg_price, sum(price) as total, min(price), max(price) from products;
select greatest(1, 5, 3) as g, least(1, 5, 3) as l, sign(-3) as sign;
```

| avg_price | total   | min  | max     |
|-----------|---------|------|---------|
| 351.90    | 1759.49 | 3.99 | 1200.00 |

`greatest` and `least` ignore NULL arguments (they return NULL only if all are NULL), unlike `+` or `max()` semantic expectations.

Random values: `random()` returns a float in [0,1). For sampling use `order by random() limit 10` only on small tables (it sorts the whole table); `TABLESAMPLE SYSTEM (1)` is cheaper.

## 5. Date and Time Basics

PostgreSQL date/time types:

| Type | Stores | Example |
|------|--------|---------|
| `date` | calendar day | `2024-06-15` |
| `time` | time of day, no date | `13:45:10` |
| `timestamp` (without time zone) | wall-clock date+time, no zone | `2024-06-15 13:45:10` |
| `timestamptz` | an absolute instant (stored as UTC), displayed in session zone | `2024-06-15 13:45:10+00` |
| `interval` | a duration | `3 days 02:00:00` |

Rule of thumb for application data: **use `timestamptz` for anything that happened at a moment in time** (`created_at`, `paid_at`). Use `date` for calendar facts (birthday, due date). Use plain `timestamp` rarely (recurring local schedules such as "every day at 09:00 local").

Current time functions:

| Function | Meaning |
|----------|---------|
| `now()` / `current_timestamp` | transaction start time (same value throughout a transaction) |
| `statement_timestamp()` | start of the current statement |
| `clock_timestamp()` | actual wall clock, changes during a statement |
| `current_date` | date in session time zone |

Within one transaction `now()` never changes; a long-running transaction that inserts rows with `default now()` stamps them all with the same time. Use `clock_timestamp()` when you really need real elapsed time.

```sql
select make_date(2024, 6, 15) as d, make_interval(days => 3, hours => 2) as iv,
       to_timestamp('2024-06-15 10:00', 'YYYY-MM-DD HH24:MI') as ts;
```

| d          | iv              | ts                     |
|------------|-----------------|------------------------|
| 2024-06-15 | 3 days 02:00:00 | 2024-06-15 10:00:00+00 |

(The `ts` display shows the session zone; here it was UTC.)

## 6. Timezones Without Pain

`timestamptz` does **not** store a time zone. It stores a UTC instant. The session `TimeZone` setting only controls how it is displayed and how zone-less input is interpreted.

```sql
set timezone = 'UTC';
select '2024-06-15 10:00'::timestamptz as input_interpreted_in_utc;
set timezone = 'Asia/Kolkata';
select '2024-06-15 10:00+00'::timestamptz as utc_input_shown_in_ist,
       '2024-06-15 10:00'::timestamptz     as ist_input;
```

| utc_input_shown_in_ist    | ist_input                 |
|---------------------------|---------------------------|
| 2024-06-15 15:30:00+05:30 | 2024-06-15 10:00:00+05:30 |

The same text produced two different instants because the session zone changed how the second literal was read.

### AT TIME ZONE

`AT TIME ZONE` converts in two directions, and this is confusing at first:

```sql
set timezone = 'UTC';
-- timestamptz -> timestamp (wall clock in that zone)
select timestamptz '2024-05-01 10:00+00' at time zone 'Asia/Kolkata'      as ist,
       timestamptz '2024-05-01 10:00+00' at time zone 'America/New_York'  as ny;
-- timestamp -> timestamptz (interpret wall clock as being in that zone)
select timestamp '2024-05-01 10:00' at time zone 'Asia/Kolkata' as treat_as_ist;
```

| ist                 | ny                  |
|---------------------|---------------------|
| 2024-05-01 15:30:00 | 2024-05-01 06:00:00 |

| treat_as_ist           |
|------------------------|
| 2024-05-01 04:30:00+00 |

Memory aid: applying `AT TIME ZONE` to a `timestamptz` gives a zone-less wall clock; applying it to a zone-less `timestamp` gives an instant.

### Full-stack recommendations

- Store everything as `timestamptz`; let the API return ISO 8601 with offset (`2024-06-15T10:00:00Z`) and let the browser format it for the user.
- Set the zone per connection in a known way. node-postgres returns `timestamptz` as JavaScript `Date` (an instant), which is what you want. Keep the DB session at `UTC` to avoid surprises.
- For "per-user local day" reports convert explicitly: `created_at at time zone u.timezone`.
- Use IANA names (`Asia/Kolkata`), never abbreviations (`IST` means India, Israel or Irish depending on context). List valid names with `select name from pg_timezone_names`.
- Daylight saving: adding `interval '1 day'` to a `timestamptz` shifts by one calendar day in the session zone (can be 23 or 25 hours), while `interval '24 hours'` is exactly 24 hours.

Common mistake: storing `timestamp` (no zone) from servers in different zones. The data cannot be fixed afterwards without guessing.

## 7. Intervals, Arithmetic, age and extract

```sql
set timezone = 'UTC';
select date '2024-01-31' + interval '1 month'                as plus_month,
       date '2024-01-31' + 30                                as plus_30_days,
       timestamptz '2024-03-30 12:00+00' + interval '1 day'  as plus_day;
```

| plus_month          | plus_30_days | plus_day               |
|---------------------|--------------|------------------------|
| 2024-02-29 00:00:00 | 2024-03-01   | 2024-03-31 12:00:00+00 |

`date + interval` returns a `timestamp`. Month arithmetic clamps to the end of the month (31 January plus one month is 29 February in 2024).

```sql
select age(timestamp '2024-06-15', timestamp '2000-02-29') as age,
       date '2024-06-15' - date '2024-01-01'              as days_between,
       '2024-06-15 10:00+00'::timestamptz - '2024-06-15 08:30+00'::timestamptz as duration;
```

| age                     | days_between | duration |
|-------------------------|--------------|----------|
| 24 years 3 mons 15 days | 166          | 01:30:00 |

- `date - date` gives an integer number of days.
- `timestamp - timestamp` gives an `interval` (in days and time, never months).
- `age()` gives a "symbolic" interval with years and months.

```sql
select interval '1 year 2 months 3 days' as iv,
       justify_hours(interval '50 hours')  as normalized,
       (timestamptz '2024-05-01', timestamptz '2024-05-31')
         overlaps (timestamptz '2024-05-15', timestamptz '2024-06-15') as overlap;
```

| iv                   | normalized      | overlap |
|----------------------|-----------------|---------|
| 1 year 2 mons 3 days | 2 days 02:00:00 | t       |

### extract / date_part

```sql
select extract(year from timestamp '2024-06-15 13:45:10') as year,
       extract(dow from date '2024-06-15')                as dow,      -- 0 = Sunday
       extract(isodow from date '2024-06-16')             as isodow,   -- 7 = Sunday
       extract(quarter from date '2024-06-15')            as q,
       extract(week from date '2024-12-30')               as iso_week,
       extract(epoch from interval '1 day')               as seconds;
```

| year | dow | isodow | q | iso_week | seconds      |
|------|-----|--------|---|----------|--------------|
| 2024 | 6   | 7      | 2 | 1        | 86400.000000 |

Notice that 30 December 2024 belongs to ISO week 1 of 2025. If you group by `extract(week ...)` across year boundaries also group by `isoyear`. `extract(epoch from ts)` gives Unix seconds, useful to hand times to JavaScript (`* 1000`).

Practical age filter: "customers who signed up in the last 30 days":

```sql
select name from customers where created_at >= now() - interval '30 days';
```

Always compare a raw column against a computed boundary. Do not wrap the column (`extract(...) = ...` or `created_at::date = ...`) when you want an index on `created_at` to help.

## 8. date_trunc and Time Bucketing

`date_trunc(unit, ts)` rounds a timestamp **down** to the start of a unit. It is the basis of every time-series chart.

```sql
select date_trunc('month', timestamp '2024-06-15 13:45:10') as month,
       date_trunc('week',  timestamp '2024-06-15 13:45:10') as week,   -- Monday start
       date_trunc('hour',  timestamp '2024-06-15 13:45:10') as hour;
```

| month               | week                | hour                |
|---------------------|---------------------|---------------------|
| 2024-06-01 00:00:00 | 2024-06-10 00:00:00 | 2024-06-15 13:00:00 |

Monthly revenue from the sample orders:

```sql
select date_trunc('month', created_at) as month, count(*) as orders, sum(total) as revenue
from orders
group by 1
order by 1;
```

| month                  | orders | revenue |
|------------------------|--------|---------|
| 2024-05-01 00:00:00+00 | 3      | 1759.49 |
| 2024-06-01 00:00:00+00 | 2      | 1225.50 |

### Day boundaries depend on the zone

For a `timestamptz`, `date_trunc('day', x)` uses the session time zone. PostgreSQL 12+ accepts a third argument:

```sql
select date_trunc('day', timestamptz '2024-06-15 23:30+00', 'Asia/Kolkata') as ist_day_start;
```

| ist_day_start          |
|------------------------|
| 2024-06-15 18:30:00+00 |

The instant `2024-06-15 23:30 UTC` is already 16 June in Kolkata, so the day starts at `2024-06-16 00:00 IST`... which is `18:30 UTC` on the 15th. That is exactly what was returned, shown here in UTC.

Bucketing to arbitrary widths: PostgreSQL 14+ has `date_bin`:

```sql
select date_bin('15 minutes', timestamp '2024-06-15 13:47:10', timestamp '2024-01-01') as bucket;
```

Returns `2024-06-15 13:45:00` (verified).

Last day of the month: `(date_trunc('month', now()) + interval '1 month - 1 day')::date`.

## 9. generate_series: Calendars and Gap Filling

`generate_series` produces rows from numbers or timestamps. It is the tool for test data and for filling holes in reports.

```sql
select generate_series(1, 5) as n;                 -- 1..5
select generate_series(0, 10, 5) as step;          -- 0, 5, 10
select d::date from generate_series(date '2024-06-01', date '2024-06-05', interval '1 day') as d;
```

The third returns five rows, `2024-06-01` through `2024-06-05`.

### Gap filling

A report that groups orders by day silently skips days with no orders. Left join from a calendar:

```sql
select d::date as day, count(o.id) as orders
from generate_series(date '2024-05-09', date '2024-05-12', interval '1 day') as d
left join orders o on o.created_at::date = d::date
group by 1
order by 1;
```

| day        | orders |
|------------|--------|
| 2024-05-09 | 0      |
| 2024-05-10 | 1      |
| 2024-05-11 | 1      |
| 2024-05-12 | 0      |

Use `count(o.id)` (not `count(*)`) so missing days count as 0 rather than 1.

Generating bulk test data (used throughout notes 09 and 10):

```sql
insert into customers(name, email, country)
select 'User ' || g, 'user' || g || '@example.com',
       (array['India','USA','France','Germany'])[1 + g % 4]
from generate_series(1, 10000) g;
```

Common mistake: using two set-returning functions in one `SELECT` list. PostgreSQL 10+ pads the shorter with NULLs, which is rarely what you want. Put each in `FROM`.

## 10. Formatting and Parsing: to_char, to_date, format

```sql
select to_char(timestamp '2024-06-15 13:45:10', 'YYYY-MM-DD HH24:MI:SS') as iso,
       to_char(timestamp '2024-06-15', 'Dy, DD Mon YYYY')               as friendly,
       to_char(1234567.891, 'FM9,999,999.00')                           as money,
       to_char(0.5, 'FM990.0%')                                         as pct;
```

| iso                 | friendly         | money        | pct  |
|---------------------|------------------|--------------|------|
| 2024-06-15 13:45:10 | Sat, 15 Jun 2024 | 1,234,567.89 | 0.5% |

Common template patterns: `YYYY`, `MM`, `DD`, `HH24`, `HH12`, `MI`, `SS`, `Dy`/`Day`, `Mon`/`Month`, `TZ`, `FM` (fill mode: removes padding). Literal text goes in double quotes: `'YYYY-MM-DD"T"HH24:MI'`.

Parsing:

```sql
select to_date('15/06/2024', 'DD/MM/YYYY') as d,
       to_timestamp('2024-06-15 10:00', 'YYYY-MM-DD HH24:MI') as ts,
       to_number('1,234.50', '9,999.99') as n;
```

| d          | ts                     | n       |
|------------|------------------------|---------|
| 2024-06-15 | 2024-06-15 10:00:00+00 | 1234.50 |

Formatting belongs in the UI layer in most apps. Send ISO dates and numbers from the API and format with `Intl.DateTimeFormat`/`Intl.NumberFormat` in the browser. Use `to_char` for CSV exports, invoices rendered on the server and reports.

Input format: ISO 8601 (`2024-06-15`) always parses unambiguously. Strings like `03/04/2024` depend on the `DateStyle` setting; avoid them. Invalid input raises an error:

```sql
select '2024-13-45'::date;
-- ERROR:  date/time field value out of range: "2024-13-45"
```

## 11. CASE Expressions

`CASE` is SQL's if/else. It is an expression, so it goes anywhere a value can.

```sql
select name, price,
       case when price < 10  then 'cheap'
            when price < 500 then 'mid'
            else 'premium' end as tier
from products
order by price;
```

| name     | price   | tier    |
|----------|---------|---------|
| Notebook | 3.99    | cheap   |
| Mouse    | 25.50   | mid     |
| Chair    | 180.00  | mid     |
| Desk     | 350.00  | mid     |
| Laptop   | 1200.00 | premium |

Conditions are tested top to bottom and the first match wins. Without `ELSE`, no match yields NULL:

```sql
select status, case status when 'paid' then 1 when 'shipped' then 2 end as code
from orders order by id;
```

`pending` and `cancelled` rows return NULL for `code`.

### Conditional aggregation (pivot-style)

```sql
select category,
       count(*) filter (where price > 100)         as pricey,
       sum(case when stock = 0 then 1 else 0 end)  as out_of_stock
from products
group by category
order by 1;
```

| category    | pricey | out_of_stock |
|-------------|--------|--------------|
| electronics | 1      | 0            |
| furniture   | 2      | 1            |
| stationery  | 0      | 0            |

`FILTER (WHERE ...)` is the cleaner PostgreSQL way; the `CASE` form is portable to other databases.

### CASE in ORDER BY and UPDATE

```sql
select id, status from orders
order by case status when 'pending' then 0 when 'paid' then 1 else 2 end, id;
update products set price = case when stock = 0 then price * 0.9 else price end;  -- single pass
```

Pitfalls:

- All branches must produce a compatible type (`then 1 else 'x'` fails).
- `CASE` does not guarantee short-circuit evaluation for constant sub-expressions that are evaluated at planning time, but for row values it does evaluate lazily. The classic guard `case when d <> 0 then x / d end` is safe; prefer `x / nullif(d, 0)` anyway.
- `CASE x WHEN NULL` never matches. Use `CASE WHEN x IS NULL`.

## 12. Casting and Type Conversion

Three equivalent syntaxes:

```sql
select '42'::int + 1        as pg_style,      -- PostgreSQL shorthand
       cast('3.14' as numeric) as standard,   -- ANSI
       int4('7')            as fn_style;      -- type-name function (less common)
```

```sql
select '2024-06-15'::date, 42::text || '!', 3.99::int as rounds, 1e3::int, 'yes'::bool, '{1,2}'::int[];
```

| date       | ?column? | rounds | int4 | bool | int4  |
|------------|----------|--------|------|------|-------|
| 2024-06-15 | 42!      | 4      | 1000 | t    | {1,2} |

Casting numeric to integer **rounds** (it does not truncate): `1.5::int` is 2, `2.5::int` is 3, `(-1.5)::int` is -2. Use `trunc()` or `floor()` if you need otherwise.

Inspecting types:

```sql
select pg_typeof(1), pg_typeof(1.0), pg_typeof(1::bigint + 1), pg_typeof(now()), pg_typeof(1 / 2);
```

| pg_typeof | pg_typeof | pg_typeof | pg_typeof                | pg_typeof |
|-----------|-----------|-----------|--------------------------|-----------|
| integer   | numeric   | bigint    | timestamp with time zone | integer   |

Cast failures abort the whole statement:

```sql
select 'abc'::int;
-- ERROR:  invalid input syntax for type integer: "abc"
```

For messy imports, guard with a regex or validation function. PostgreSQL 16+ has `pg_input_is_valid('abc', 'integer')` returning false instead of raising; PostgreSQL 16+ also has `pg_input_error_info`. Example:

```sql
select raw, case when pg_input_is_valid(raw, 'integer') then raw::int end as parsed
from (values ('12'), ('x7'), ('40')) t(raw);
```

Result: `12` and `40` parse, `x7` gives NULL (verified on PostgreSQL 18).

Implicit vs explicit casts: `where id = '5'` works because the unknown literal adopts the column type. `where text_col = 5` fails; you must cast. Comparing a `bigint` column to a `numeric` parameter may prevent index use in some cases; ensure driver parameter types match column types (a frequent ORM problem with `varchar` vs `text` and `int` vs `bigint` is usually harmless, but `numeric` vs `int` can be a seq scan).

Collation affects comparisons and sorting of text: `'a' < 'B'` is true under an `en_US` collation but false under `"C"` (byte order). Index sort order follows the column collation.

## 13. NULL: Three-Valued Logic

NULL means "unknown", not "empty" and not zero. SQL logic has three values: true, false and unknown (NULL). A `WHERE` clause keeps only rows where the condition is **true**.

```sql
select null = null                    as eq,           -- NULL
       null is null                   as is_null,      -- true
       null is not distinct from null as nd,           -- true
       1 is distinct from null        as d,            -- true
       null::int + 1                  as arith,        -- NULL
       null and false                 as and_false,    -- false
       null or true                   as or_true,      -- true
       not null::bool                 as not_null;     -- NULL
```

| eq | is_null | nd | d | arith | and_false | or_true | not_null |
|----|---------|----|---|-------|-----------|---------|----------|
| (null) | t   | t  | t | (null) | f        | t       | (null)   |

Truth tables for `AND`/`OR`:

| a | b | a AND b | a OR b |
|---|---|---------|--------|
| T | NULL | NULL | T |
| F | NULL | F | NULL |
| NULL | NULL | NULL | NULL |

### The classic trap: `<>` and NULL

Eva Müller has `country = NULL`.

```sql
select name, country from customers where country <> 'India';
```

| name         | country |
|--------------|---------|
| Ben Carter   | USA     |
| Chloe Dubois | France  |

Eva is missing, because `NULL <> 'India'` is unknown. To include her:

```sql
select name, country from customers where country is distinct from 'India';
```

| name         | country |
|--------------|---------|
| Ben Carter   | USA     |
| Chloe Dubois | France  |
| Eva Müller   | (null)  |

### NULL in aggregates

```sql
select count(*), count(country), count(distinct country) from customers;
select avg(x) from (values (1), (null), (3)) t(x);
select sum(total) from orders where false;
```

| count | count | count |
|-------|-------|-------|
| 5     | 4     | 3     |

`count(*)` counts rows; `count(col)` counts non-NULL values. The average of 1, NULL, 3 is `2.0000000000000000` (NULL ignored, not treated as 0). `sum` over zero rows is NULL, not 0, so wrap: `coalesce(sum(total), 0)`.

### NULL and IN / NOT IN

```sql
select 1 in (1, null) as a, 2 in (1, null) as b, 2 not in (1, null) as c;
```

| a | b      | c      |
|---|--------|--------|
| t | (null) | (null) |

`NOT IN` with a NULL in the list never returns true. That is why `where id not in (select customer_id from orders)` returns **zero rows** if even one `orders.customer_id` is NULL. Prefer `NOT EXISTS`:

```sql
select c.name from customers c
where not exists (select 1 from orders o where o.customer_id = c.id);
```

Output: Dev Patel and Eva Müller, the customers with no orders.

### Sorting NULLs

```sql
select name, country from customers order by country desc;               -- NULL first
select name, country from customers order by country desc nulls last;    -- NULL last
```

Default: `ASC` puts NULLs last, `DESC` puts NULLs first. Both can be overridden with `NULLS FIRST` / `NULLS LAST`. Remember that an index must match the ordering to be used for sorting.

### NULLs in constraints and indexes

- `UNIQUE` allows many NULLs (each NULL is distinct). PostgreSQL 15+ adds `UNIQUE NULLS NOT DISTINCT` to treat them as equal.
- `NOT NULL` is enforced as a constraint; `CHECK (price >= 0)` passes when `price` is NULL (unknown is not false).
- B-tree indexes do store NULLs, so `where country is null` can use an index.

## 14. COALESCE, NULLIF and Friends

`coalesce(a, b, c, ...)` returns the first non-NULL argument. Arguments after the first non-NULL are not evaluated.

```sql
select name, coalesce(country, 'Unknown') as country from customers order by id;
```

| name         | country |
|--------------|---------|
| Asha Rao     | India   |
| Ben Carter   | USA     |
| Chloe Dubois | France  |
| Dev Patel    | India   |
| Eva Müller   | Unknown |

`nullif(a, b)` returns NULL when `a = b`, otherwise `a`. It converts sentinel values to NULL and prevents division by zero:

```sql
select nullif('', '') as n1, nullif('x', '') as n2, 10 / nullif(0, 0) as safe_div;
```

| n1     | n2 | safe_div |
|--------|----|----------|
| (null) | x  | (null)   |

Without `nullif`, `10 / 0` raises `ERROR:  division by zero`.

Typical combos:

```sql
-- average order value, safe for customers with no orders
select c.name, coalesce(round(avg(o.total), 2), 0) as avg_total
from customers c left join orders o on o.customer_id = c.id
group by c.id, c.name order by c.id;

-- empty string from a form should be NULL, then fall back to a default
select coalesce(nullif(trim($1), ''), 'Guest');
```

`greatest`/`least` skip NULL arguments. `coalesce(a, b)` is the portable alternative to `ifnull`/`nvl`.

`IS DISTINCT FROM` is the NULL-safe `<>`; `IS NOT DISTINCT FROM` is the NULL-safe `=`. Useful in joins on nullable keys and in "did this value change?" checks inside triggers:

```sql
update customers set country = $1 where id = $2 and country is distinct from $1;  -- skip no-op writes
```

Boolean tests: `x IS TRUE`, `x IS NOT TRUE`, `x IS UNKNOWN` handle NULL booleans explicitly.

## 15. NULL Handling Patterns for Real Applications

1. **Decide per column whether NULL is meaningful.** `shipped_at timestamptz` NULL means "not shipped yet", a meaningful state. `name text` should be `NOT NULL`. Default to `NOT NULL` and relax only with a reason.
2. **Do not use sentinel values** such as `''`, `0`, `-1` or `1970-01-01` for "unknown". They pollute aggregates. Use NULL and handle it at the edge.
3. **JSON boundary.** NULL becomes JSON `null`; a missing JavaScript property and `null` are different. When the API accepts PATCH requests, decide whether "absent" means "leave unchanged" and "null" means "clear". A common SQL pattern: `update customers set country = coalesce($1, country)` leaves unchanged on NULL but cannot clear. To allow clearing, use a separate boolean or build the SET list dynamically.
4. **Optional filters in one query.** The "catch-all" search pattern:

```sql
select * from orders
where ($1::text   is null or status = $1)
  and ($2::bigint is null or customer_id = $2);
```

It is compact, but plans can be suboptimal because one generic plan must fit all combinations. For high-traffic endpoints build the `WHERE` dynamically (still with bound parameters) or rely on PostgreSQL's custom plans (the default `plan_cache_mode = auto` handles many cases).

5. **Reporting.** Show `coalesce(x, 'Unknown')` in the output only; keep the stored value NULL. Report "unknown" as its own category rather than letting it disappear from a `GROUP BY` (NULL forms one group).
6. **Outer joins create NULLs.** After `LEFT JOIN`, filtering the right table in `WHERE` (`where o.status = 'paid'`) silently turns it into an inner join. Put the condition in `ON`:

```sql
select c.name, count(o.id) as paid_orders
from customers c
left join orders o on o.customer_id = c.id and o.status = 'paid'
group by c.id, c.name order by c.id;
```

| name         | paid_orders |
|--------------|-------------|
| Asha Rao     | 1           |
| Ben Carter   | 0           |
| Chloe Dubois | 1           |
| Dev Patel    | 0           |
| Eva Müller   | 0           |

7. **Unique-or-null columns.** Optional but unique values (such as `phone`) work naturally with `UNIQUE`; many NULLs are allowed. Never store `''` in such a column; two empty strings collide.
8. **Three-state flags.** A nullable `boolean` (`accepted_terms`) is true/false/unknown. Query with `IS TRUE` / `IS NOT TRUE` to be explicit.
9. **Check constraints and NULL.** If a rule must also reject NULL, add `NOT NULL` separately.
10. **ORM awareness.** Prisma's `String?` and TypeORM's `nullable: true` map to nullable columns; `where: { country: { not: 'India' } }` generates `<>` and therefore drops NULL rows, the same trap as in section 13.

Debugging checklist when "rows are missing":

- Is a comparison involving a nullable column?
- Is a `NOT IN` subquery returning NULL?
- Did a `WHERE` on an outer-joined table cancel the join?
- Is `count(col)` used instead of `count(*)`?

## Quick Cheat Sheet

| Need | Use |
|------|-----|
| Concatenate, skipping NULL | `concat_ws(',', a, b)` |
| Concatenate, NULL if any NULL | `a \|\| b` |
| Case-insensitive match | `ilike`, `lower(x) =` with expression index, or `citext` |
| Split / join | `split_part`, `string_to_array`, `string_agg(x, ',' order by x)` |
| Pad | `lpad(id::text, 6, '0')` |
| Exact money math | `numeric(12,2)`, never `float` |
| Avoid integer division | `a::numeric / b` or `100.0 * a / b` |
| Current time (stable in txn) | `now()`; real time: `clock_timestamp()` |
| Convert instant to wall clock | `ts_tz at time zone 'Asia/Kolkata'` |
| Bucket by month | `date_trunc('month', created_at)` |
| Fill calendar gaps | `generate_series(...) left join ...` with `count(o.id)` |
| ISO year/week | `extract(isoyear ...)`, `extract(week ...)` |
| Format / parse | `to_char`, `to_date`, `to_timestamp`, `to_number` |
| Branching | `case when ... then ... else ... end` |
| Conditional count | `count(*) filter (where ...)` |
| First non-NULL | `coalesce(a, b, c)` |
| Value to NULL / avoid /0 | `nullif(x, 0)` |
| NULL-safe equality | `is not distinct from` |
| NULL-safe anti-join | `not exists` (not `not in`) |
| Row count vs non-NULL count | `count(*)` vs `count(col)` |
| Sort NULLs | `order by x nulls last` |
| Type of an expression | `pg_typeof(expr)` |
| Cast | `x::type`, `cast(x as type)` |

## Practice Questions

**Question 1.** Why does `select count(*) / count(country) from customers` not return `1.25`, and how do you fix it?

<details>
<summary>Answer</summary>

Both counts are integers (5 and 4), so `/` performs integer division and returns `1`. Cast one side: `count(*)::numeric / count(country)` returns `1.2500000000000000`. In percentage calculations use `100.0 * a / b`.

</details>

**Question 2.** Write a query that lists customers whose country is not India, including customers with an unknown country.

<details>
<summary>Answer</summary>

```sql
select name, country from customers where country is distinct from 'India';
```

`country <> 'India'` would drop Eva Müller because `NULL <> 'India'` is unknown. Equivalent: `where country <> 'India' or country is null`.

</details>

**Question 3.** What is the difference between `concat('a', NULL, 'b')` and `'a' || NULL || 'b'`?

<details>
<summary>Answer</summary>

`concat` ignores NULL arguments and returns `ab`. The `||` operator propagates NULL and returns NULL. Use `concat_ws` to join optional parts with a separator while skipping NULLs.

</details>

**Question 4.** Show the daily number of orders for 9 to 12 May 2024, including days with no orders.

<details>
<summary>Answer</summary>

```sql
select d::date as day, count(o.id) as orders
from generate_series(date '2024-05-09', date '2024-05-12', interval '1 day') d
left join orders o on o.created_at::date = d::date
group by 1 order by 1;
```

Result: 0, 1, 1, 0 for the four days. Use `count(o.id)` so the NULL side counts as 0. Note `created_at::date` uses the session time zone; for an index on `created_at` prefer a range condition.

</details>

**Question 5.** `select timestamp '2024-05-01 10:00' at time zone 'Asia/Kolkata'` and `select timestamptz '2024-05-01 10:00+00' at time zone 'Asia/Kolkata'` return different types. Explain.

<details>
<summary>Answer</summary>

`AT TIME ZONE` flips between types. Applied to a zone-less `timestamp`, it interprets the wall clock as being in Kolkata and returns a `timestamptz` (an instant: `2024-05-01 04:30:00+00` in a UTC session). Applied to a `timestamptz`, it returns the wall clock in Kolkata as a zone-less `timestamp` (`2024-05-01 15:30:00`).

</details>

**Question 6.** What does `date_trunc('week', timestamp '2024-06-15 13:45:10')` return and why?

<details>
<summary>Answer</summary>

`2024-06-10 00:00:00`. Weeks start on Monday in `date_trunc`. 15 June 2024 is a Saturday, so the Monday of that week is 10 June.

</details>

**Question 7.** Why can `select * from customers where id not in (select customer_id from orders)` return no rows even though some customers have no orders?

<details>
<summary>Answer</summary>

If the subquery returns even one NULL, `id NOT IN (..., NULL)` evaluates to unknown for every non-matching row, so nothing passes the `WHERE`. (`orders.customer_id` is `NOT NULL` in the sample schema, but this happens often with nullable foreign keys.) Use `NOT EXISTS`, or add `where customer_id is not null` in the subquery.

</details>

**Question 8.** Convert an empty string coming from a web form into NULL and fall back to `'Guest'`.

<details>
<summary>Answer</summary>

```sql
select coalesce(nullif(trim($1), ''), 'Guest');
```

`trim` removes spaces, `nullif(..., '')` turns an empty result into NULL, and `coalesce` supplies the default.

</details>

**Question 9.** `select round(2.5), round(3.5), 2.5::int, (-1.5)::int` returns what, and what does that teach about casts?

<details>
<summary>Answer</summary>

`round(2.5)` on numeric returns 3, `round(3.5)` returns 4, `2.5::int` returns 3 and `(-1.5)::int` returns -2. Casting a numeric to integer rounds half away from zero; it does not truncate. Use `trunc(x)` or `floor(x)` when you need truncation.

</details>

**Question 10.** A report groups `orders` by `date_trunc('month', created_at)` but a user in Kolkata complains that orders made at 00:30 local time on 1 June appear in May. What is happening and how do you fix it?

<details>
<summary>Answer</summary>

For `timestamptz`, `date_trunc` uses the session time zone, which is probably UTC. 00:30 IST on 1 June is 19:00 UTC on 31 May. Truncate in the user's zone: `date_trunc('month', created_at at time zone 'Asia/Kolkata')` (returns a zone-less timestamp) or `date_trunc('month', created_at, 'Asia/Kolkata')` (PostgreSQL 12+). Store the user's IANA zone and pass it as a parameter.

</details>
