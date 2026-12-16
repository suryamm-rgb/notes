# SQL Data Types and DDL

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Choosing Data Types: The Big Picture](#1-choosing-data-types-the-big-picture)
2. [Numeric Types](#2-numeric-types)
3. [Text Types](#3-text-types)
4. [Boolean, UUID, JSON, and Arrays](#4-boolean-uuid-json-and-arrays)
5. [Date and Time Types, and timestamptz](#5-date-and-time-types-and-timestamptz)
6. [Auto-Incrementing Keys: serial vs Identity vs UUID](#6-auto-incrementing-keys-serial-vs-identity-vs-uuid)
7. [CREATE TABLE and Column Defaults](#7-create-table-and-column-defaults)
8. [Constraints: NOT NULL, UNIQUE, CHECK, PRIMARY KEY](#8-constraints-not-null-unique-check-primary-key)
9. [Foreign Keys and Referential Actions](#9-foreign-keys-and-referential-actions)
10. [ALTER TABLE, DROP, and Transactional DDL](#10-alter-table-drop-and-transactional-ddl)
11. [Generated Columns](#11-generated-columns)
12. [Schemas and search_path](#12-schemas-and-search_path)
13. [Sequences](#13-sequences)
14. [Enums and Domains](#14-enums-and-domains)
15. [TRUNCATE, Temporary Tables, CREATE TABLE AS](#15-truncate-temporary-tables-create-table-as)
16. [Safe Migration Habits](#16-safe-migration-habits)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

> Outputs come from PostgreSQL 18.4. The DDL experiments ran in a scratch database (not the `shop` database) so nothing in the seed data changed. Our `shop` schema from note 00 is used as the model of "good" DDL.

---

## 1. Choosing Data Types: The Big Picture

A column's type controls what values it accepts, how much space it uses, how it sorts and compares, and which operators and indexes work. Rules of thumb:

| Data | Use | Avoid |
|---|---|---|
| Whole numbers | `integer`, `bigint` | `float` |
| Money, exact decimals | `numeric(p,s)` | `float`, `real`, `money` |
| Free text | `text` | `char(n)` |
| True/false | `boolean` | `int` 0/1, `'Y'/'N'` |
| Moments in time | `timestamptz` | `timestamp` (without zone) |
| Calendar dates | `date` | text |
| Identifiers exposed publicly | `uuid` | guessable sequential ids |
| Flexible documents | `jsonb` | `json`, stringified JSON in `text` |
| Fixed set of values | `text` + `CHECK`, or `enum` | magic numbers |

You can inspect any expression's type: `SELECT pg_typeof(1.5);` returns `numeric`.

---

## 2. Numeric Types

| Type | Size | Range / precision | Typical use |
|---|---|---|---|
| `smallint` | 2 bytes | -32,768 to 32,767 | small counters, enums |
| `integer` (`int`) | 4 bytes | about -2.1e9 to 2.1e9 | ids, quantities |
| `bigint` | 8 bytes | about +/- 9.2e18 | large tables, counters |
| `numeric(p,s)` | variable | exact, up to 131072 digits before the point | money, rates |
| `real` | 4 bytes | ~6 digits, inexact | scientific |
| `double precision` (`float8`) | 8 bytes | ~15 digits, inexact | scientific, ML scores |

### Integers overflow with an error (no silent wrap)

```sql
SELECT 2147483647::int + 1;
-- ERROR:  integer out of range
SELECT 2147483647::bigint + 1 AS ok;
```

| ok |
|---|
| 2147483648 |

Full-stack tip: a table that may exceed 2 billion rows (events, logs) should use `bigint` ids from day one. Converting later rewrites the table. JavaScript numbers lose precision above 2^53, so `bigint` values often arrive in Node as strings. Handle that deliberately (`pg` returns `bigint` as string by default).

### Floating point is inexact; numeric is exact

```sql
SELECT 0.1::float8 + 0.2::float8 AS float_sum,
       0.1::numeric + 0.2::numeric AS numeric_sum,
       (0.1::float8 + 0.2::float8) = 0.3 AS float_eq;
```

| float_sum | numeric_sum | float_eq |
|---|---|---|
| 0.30000000000000004 | 0.3 | f |

That is why `products.price` is `numeric(10,2)`: 10 total digits, 2 after the decimal point.

### numeric(precision, scale)

```sql
SELECT 123.456::numeric(5,2) AS n1;       -- 123.46  (rounded to 2 places)
SELECT 12345.6::numeric(5,2);             -- ERROR:  numeric field overflow
```

`numeric(5,2)` holds up to 999.99. Rounding of fractions is automatic; overflow of whole digits is an error.

Rounding differences worth knowing:

```sql
SELECT round(2.5), round(3.5), round(2.675::numeric, 2);
```

| round | round | round |
|---|---|---|
| 3 | 4 | 2.68 |

`numeric` rounds half away from zero. `float8` uses "round half to even" (banker's rounding) on many platforms, so `round(2.5::float8)` is `2`. Avoid float for anything where cents matter.

### Money handling: three accepted designs

1. `numeric(12,2)`: simplest, readable (what we use).
2. `bigint` in minor units (cents): fast, no decimals, common with Stripe; remember the currency.
3. Avoid the `money` type: locale dependent and awkward.

Always store the currency (`char(3)` ISO code) alongside an amount if you support more than one.

---

## 3. Text Types

| Type | Meaning |
|---|---|
| `text` | Unlimited length string. Preferred default in PostgreSQL. |
| `varchar(n)` | Max `n` characters (error if longer on insert). |
| `char(n)` | Fixed width, space padded. Almost never a good idea. |

In PostgreSQL there is **no performance difference** between `text` and `varchar(n)`. Use `text`, and add a `CHECK (length(col) <= 200)` when you truly need a limit.

```sql
SELECT 'abc'::varchar(2);                       -- ab   (explicit cast truncates silently)
SELECT length('abc'::char(5)), octet_length('abc'::char(5));
```

| length | octet_length |
|---|---|
| 3 | 5 |

Notice: an explicit cast to `varchar(2)` silently truncates, but an `INSERT` into a `varchar(2)` column raises `value too long for type character varying(2)`. And `char(5)` stores padding spaces (5 bytes) while `length` hides them, a trap for comparisons.

### Case sensitivity and collations

`text` comparison is case-sensitive: `'Alice' = 'alice'` is false. Options for case-insensitive lookups:

```sql
WHERE lower(email) = lower($1)             -- plus an index on lower(email)
```

or use a nondeterministic collation, or the `citext` extension. For emails, a unique index on `lower(email)` is the most common pattern.

Sorting depends on the database collation: `ORDER BY name` can order `'unknown'` between `'UK'` and `'USA'` (locale-aware) whereas `COLLATE "C"` sorts by raw bytes (all uppercase before lowercase). Pick one collation at database creation time and keep it consistent across environments, otherwise results and index validity can differ between machines.

---

## 4. Boolean, UUID, JSON, and Arrays

### boolean

Values: `true`, `false`, NULL. Accepts `'t'`, `'yes'`, `'on'`, `'1'` as input text. Prefer `NOT NULL DEFAULT false` for flags like `is_active`, otherwise you reintroduce three-valued logic.

### uuid

128-bit identifiers, great for public ids and distributed generation.

```sql
SELECT gen_random_uuid() IS NOT NULL AS ok, pg_typeof(gen_random_uuid());
```

| ok | pg_typeof |
|---|---|
| t | uuid |

PostgreSQL 18 adds `uuidv7()`, a **time-ordered** UUID. `SELECT uuidv7() IS NOT NULL` returned `t` on 18.4. Time ordering matters: random UUIDv4 primary keys scatter inserts across the whole btree index (page splits, poor cache locality), while v7 values are mostly increasing like a sequence. On PostgreSQL 17 or older, use `gen_random_uuid()` (v4) or an extension.

```sql
CREATE TABLE sessions (
    id         uuid PRIMARY KEY DEFAULT uuidv7(),   -- PG18+; use gen_random_uuid() before 18
    user_id    integer NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now()
);
```

### jsonb

Binary JSON with indexing and operators. Prefer `jsonb` over `json`.

```sql
SELECT '{"a":1,"tags":["x","y"]}'::jsonb -> 'tags' ->> 0 AS first_tag;   -- x
```

`->` returns JSON, `->>` returns text. Query with `@>` (contains), index with GIN. Use `jsonb` for genuinely flexible attributes (feature flags, third-party payloads), not for data you filter and join on all day; those deserve real columns.

### Arrays

```sql
SELECT ARRAY[1,2,3] AS arr, (ARRAY[1,2,3])[2] AS second;
```

| arr | second |
|---|---|
| {1,2,3} | 2 |

Arrays are 1-indexed. A column like `tags text[]` is convenient (`WHERE 'sale' = ANY(tags)`), but if tags need their own attributes or you need referential integrity, use a separate table.

---

## 5. Date and Time Types, and timestamptz

| Type | Stores | Example |
|---|---|---|
| `date` | calendar day | `2025-03-02` |
| `time` | time of day | `08:45:00` |
| `timestamp` | date + time, **no zone** | `2025-03-02 08:45:00` |
| `timestamptz` | an **absolute instant** | `2025-03-02 08:45:00+00` |
| `interval` | a duration | `6 mons 5 days` |

### Why timestamptz

`timestamptz` stores a UTC instant and converts it to the session time zone for display. `timestamp` just stores wall-clock digits with no meaning attached. For events ("when was the order placed") always use `timestamptz`.

```sql
SELECT '2025-03-02 08:45+00'::timestamptz                                AS ts,
       '2025-03-02 08:45+00'::timestamptz AT TIME ZONE 'Asia/Kolkata'    AS ist_wall,
       '2025-03-02 08:45'::timestamp                                      AS naive;
```

| ts | ist_wall | naive |
|---|---|---|
| 2025-03-02 08:45:00+00 | 2025-03-02 14:15:00 | 2025-03-02 08:45:00 |

Same instant, different session time zones:

```sql
SET timezone = 'America/New_York';
SELECT '2025-03-02 08:45+00'::timestamptz AS ny;
```

| ny |
|---|
| 2025-03-02 03:45:00-05 |

Whichever time zone the session uses, the instant is identical. Note that `timestamptz` does not store the original zone; it stores the instant only. If you need the user's zone (to render local calendar days), store it separately as an IANA name like `Europe/Dublin`.

Practical advice:

- Set the application connection time zone to UTC and convert in the UI.
- When grouping by "day", convert explicitly: `date_trunc('day', ordered_at AT TIME ZONE 'America/New_York')`.
- Node's `pg` converts `timestamptz` to JS `Date` correctly; `timestamp` without zone is interpreted as local time and causes off-by-hours bugs.

### Arithmetic and functions

```sql
SELECT date '2025-01-31' + interval '1 month' AS plus_month,
       date '2025-01-31' + 30                 AS plus30,
       age(timestamptz '2025-07-10', timestamptz '2025-01-05') AS age_;
```

| plus_month | plus30 | age_ |
|---|---|---|
| 2025-02-28 00:00:00 | 2025-03-02 | 6 mons 5 days |

Adding one month to January 31 clamps to the last day of February.

```sql
SELECT extract(year FROM timestamptz '2025-03-02 08:45+00')              AS y,
       date_trunc('month', timestamptz '2025-03-17 08:45+00')           AS m,
       to_char(timestamptz '2025-03-17 08:45+00', 'YYYY-MM-DD HH24:MI') AS fmt;
```

| y | m | fmt |
|---|---|---|
| 2025 | 2025-03-01 00:00:00+00 | 2025-03-17 08:45 |

`now()` returns the transaction start time (constant inside a transaction); `clock_timestamp()` returns the actual current time at each call.

---

## 6. Auto-Incrementing Keys: serial vs Identity vs UUID

### serial (legacy)

```sql
CREATE TABLE demo_serial (id serial PRIMARY KEY, label text);
```

`\d demo_serial` shows what `serial` really is: an `integer` with `DEFAULT nextval('demo_serial_id_seq'::regclass)`, plus a separate sequence object.

| Column | Type | Default |
|---|---|---|
| id | integer | nextval('demo_serial_id_seq'::regclass) |
| label | text | |

Drawbacks: the sequence is only loosely tied to the column, permissions on the sequence must be granted separately, and nothing stops you from inserting your own id (which later collides with the sequence).

### GENERATED ... AS IDENTITY (modern, standard)

```sql
CREATE TABLE demo_ident (id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, label text);
INSERT INTO demo_ident (label) VALUES ('a'), ('b');          -- ids 1, 2
INSERT INTO demo_ident (id, label) VALUES (100, 'manual');
```

```text
ERROR:  cannot insert a non-DEFAULT value into column "id"
DETAIL:  Column "id" is an identity column defined as GENERATED ALWAYS.
HINT:  Use OVERRIDING SYSTEM VALUE to override.
```

| Variant | Behavior |
|---|---|
| `GENERATED ALWAYS AS IDENTITY` | Database always generates; manual values rejected unless `OVERRIDING SYSTEM VALUE`. Safest. |
| `GENERATED BY DEFAULT AS IDENTITY` | Manual values allowed (useful when importing data). |

Options go in parentheses:

```sql
CREATE TABLE demo_byd (
    id    integer GENERATED BY DEFAULT AS IDENTITY (START WITH 1000 INCREMENT BY 10) PRIMARY KEY,
    label text
);
INSERT INTO demo_byd (label) VALUES ('x'), ('y');
INSERT INTO demo_byd (id, label) VALUES (5, 'five');
```

| id | label |
|---|---|
| 5 | five |
| 1000 | x |
| 1010 | y |

### Gaps are normal

Sequences are not transactional. A rolled-back insert or a failed insert still consumes a number.

```sql
BEGIN; INSERT INTO demo_ident (label) VALUES ('rolled back'); ROLLBACK;
INSERT INTO demo_ident (label) VALUES ('after rollback') RETURNING id;
```

| id |
|---|
| 4 |

(1 and 2 were used, the manual 100 did not touch the sequence, 3 was burned by the rollback.) Never rely on ids being gap-free. If you need gap-free invoice numbers, you need a dedicated, locked counter table, and that has a concurrency cost.

After bulk-loading explicit ids, resync the sequence:

```sql
SELECT setval(pg_get_serial_sequence('demo_ident', 'id'), (SELECT max(id) FROM demo_ident));
```

### Which key should you choose?

| Choice | Pros | Cons |
|---|---|---|
| `bigint` identity | Small, fast, ordered, simple | Guessable, leaks counts, harder across shards |
| `uuid` (v7) | Unguessable, client-generatable, mergeable across systems | 16 bytes, larger indexes |
| `uuid` (v4) | Same, but random | Random inserts fragment the index |

A common full-stack pattern: internal `bigint identity` PK for joins plus a public `uuid` column for URLs and APIs.

---

## 7. CREATE TABLE and Column Defaults

Our `orders` table from note 00 is a good template:

```sql
CREATE TABLE orders (
    id           integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id  integer     NOT NULL REFERENCES customers(id),
    status       text        NOT NULL DEFAULT 'pending'
                 CHECK (status IN ('pending','paid','shipped','delivered','cancelled')),
    ordered_at   timestamptz NOT NULL DEFAULT now()
);
```

Parts:

- Column name, type, then column constraints (`NOT NULL`, `DEFAULT`, `CHECK`, `REFERENCES`).
- `DEFAULT` is used when the column is omitted or when `DEFAULT` is written explicitly. Defaults can be expressions (`now()`, `gen_random_uuid()`, `nextval(...)`).
- Useful variants: `CREATE TABLE IF NOT EXISTS ...` (idempotent scripts), `CREATE TABLE new (LIKE old INCLUDING ALL)` (copy structure), `CREATE TABLE ... AS SELECT ...` (copy data).

Naming habits: plural snake_case table names, singular column names, `id` as PK, `<table>_id` for foreign keys, `created_at`/`updated_at` timestamps. Name your constraints (`CONSTRAINT accounts_email_uk UNIQUE (email)`) so that error messages and later `ALTER` statements are readable.

PostgreSQL has no automatic `updated_at` refresh; `DEFAULT now()` only fires on insert. Use a trigger or set it in the `UPDATE` statement (or let your ORM do it).

---

## 8. Constraints: NOT NULL, UNIQUE, CHECK, PRIMARY KEY

Constraints are the database enforcing your business rules even when application code has bugs. We will use a scratch `accounts` table:

```sql
CREATE TABLE accounts (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email      text NOT NULL,
  username   text,
  age        integer,
  balance    numeric(12,2) NOT NULL DEFAULT 0,
  status     text NOT NULL DEFAULT 'active',
  created_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT accounts_email_uk   UNIQUE (email),
  CONSTRAINT accounts_age_ck     CHECK (age IS NULL OR age BETWEEN 13 AND 120),
  CONSTRAINT accounts_status_ck  CHECK (status IN ('active','suspended','closed')),
  CONSTRAINT accounts_balance_ck CHECK (balance >= 0)
);
```

### Each constraint failing (real error messages)

```sql
INSERT INTO accounts (email, age) VALUES ('a@x.com', 30);     -- OK
INSERT INTO accounts (email, age) VALUES ('a@x.com', 31);
```

```text
ERROR:  duplicate key value violates unique constraint "accounts_email_uk"
DETAIL:  Key (email)=(a@x.com) already exists.
```

```sql
INSERT INTO accounts (email, age) VALUES ('b@x.com', 5);
```

```text
ERROR:  new row for relation "accounts" violates check constraint "accounts_age_ck"
```

```sql
INSERT INTO accounts (email) VALUES (NULL);
```

```text
ERROR:  null value in column "email" of relation "accounts" violates not-null constraint
```

Application tip: catch these by error code, not by message text: `23505` unique violation, `23503` foreign key violation, `23502` not-null violation, `23514` check violation. Return a friendly 409 or 422 to the client (for example "email already registered").

### Which constraint for what

| Constraint | Guarantees | Notes |
|---|---|---|
| `NOT NULL` | A value must exist | Make it the default choice for columns. |
| `DEFAULT` | A value when omitted | Not a constraint, but works with `NOT NULL`. |
| `UNIQUE` | No two rows share the value(s) | Creates a unique index; NULLs do not conflict. |
| `PRIMARY KEY` | `UNIQUE` + `NOT NULL`, one per table | Composite allowed. |
| `CHECK` | A boolean expression is not false | Row-level only; NULL result passes. |
| `FOREIGN KEY` | Referenced row exists | See next section. |
| `EXCLUDE` | No two rows "conflict" (for example overlapping time ranges) | Needs GiST index. |

### UNIQUE and NULL

Two rows with NULL in a unique column do not violate it. Inserting two accounts with `username` NULL succeeded:

```sql
INSERT INTO accounts (email, username) VALUES ('d@x.com', NULL), ('e@x.com', NULL);   -- INSERT 0 2
```

PostgreSQL 15+ lets you write `UNIQUE NULLS NOT DISTINCT (username)` when you want NULLs treated as equal.

### Composite keys

```sql
CREATE TABLE order_items_demo (
    order_id   int,
    product_id int,
    quantity   int NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (order_id, product_id)
);
INSERT INTO order_items_demo VALUES (1, 1, 1);
INSERT INTO order_items_demo VALUES (1, 1, 2);
```

```text
ERROR:  duplicate key value violates unique constraint "order_items_demo_pkey"
DETAIL:  Key (order_id, product_id)=(1, 1) already exists.
```

(Our real `order_items` uses a surrogate `id` instead, which allows the same product on two lines of one order.)

### Partial and expression unique indexes

A uniqueness rule that applies only to some rows, or is case-insensitive:

```sql
CREATE TABLE coupons (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, code text NOT NULL, active boolean NOT NULL DEFAULT true);
CREATE UNIQUE INDEX coupons_active_code ON coupons (lower(code)) WHERE active;

INSERT INTO coupons (code) VALUES ('SAVE10');                    -- OK
INSERT INTO coupons (code) VALUES ('save10');                    -- ERROR: duplicate key ... (lower(code))=(save10)
INSERT INTO coupons (code, active) VALUES ('SAVE10', false);     -- OK: inactive rows are exempt
```

This is the standard way to implement "soft delete" with uniqueness: unique among rows where `deleted_at IS NULL`.

---

## 9. Foreign Keys and Referential Actions

A foreign key guarantees that a value in the child table exists in the parent table.

```sql
CREATE TABLE posts (
    id         int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    account_id bigint NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
    title      text NOT NULL
);
INSERT INTO posts (account_id, title) VALUES (999, 'orphan');
```

```text
ERROR:  insert or update on table "posts" violates foreign key constraint "posts_account_id_fkey"
DETAIL:  Key (account_id)=(999) is not present in table "accounts".
```

### ON DELETE / ON UPDATE actions

| Action | When the parent row is deleted |
|---|---|
| `NO ACTION` (default) | Error at end of statement if children exist |
| `RESTRICT` | Error immediately if children exist |
| `CASCADE` | Delete the children too |
| `SET NULL` | Set child FK to NULL (column must be nullable) |
| `SET DEFAULT` | Set child FK to its default |

Verified behavior:

```sql
INSERT INTO posts (account_id, title) VALUES (1, 'hello'), (1, 'world');
DELETE FROM accounts WHERE id = 1;          -- DELETE 1
SELECT count(*) FROM posts;                  -- 0 : cascaded
```

And with the default action (no `ON DELETE`), deleting a referenced parent fails:

```text
ERROR:  update or delete on table "users" violates foreign key constraint "comments_account_id_fkey" on table "comments"
DETAIL:  Key (id)=(6) is still referenced from table "comments".
```

Choosing: `CASCADE` suits true ownership (order items die with their order; this is what `order_items.order_id` uses in our schema). Use default/`RESTRICT` for things you must not delete silently (customers with orders; products referenced by order items). For business data, prefer **soft delete** (`deleted_at`) or `is_active` flags over physical deletion.

### Index your foreign keys

PostgreSQL indexes the **referenced** column (it is a PK/unique) but **not** the referencing column. Without an index on `orders.customer_id`, joins and `ON DELETE` checks scan the whole child table. Our seed creates `idx_orders_customer_id`, `idx_order_items_order_id`, and `idx_order_items_product_id` for this reason.

### Deferrable constraints

`FOREIGN KEY (...) REFERENCES ... DEFERRABLE INITIALLY DEFERRED` postpones the check to commit time, which helps when inserting rows that reference each other in one transaction. (Syntax shown; not exercised locally, so treat as unverified locally.)

### Self-referencing keys

`customers.referred_by REFERENCES customers(id)` is a tree structure (a referral chain). Roots have NULL. We query it with joins (note 04) and recursive CTEs (note 05).

---

## 10. ALTER TABLE, DROP, and Transactional DDL

Common `ALTER TABLE` operations (all ran successfully against the `accounts` table, renamed `users` at the end):

```sql
ALTER TABLE accounts ADD COLUMN bio text;
ALTER TABLE accounts ADD COLUMN verified boolean NOT NULL DEFAULT false;
ALTER TABLE accounts RENAME COLUMN bio TO about;
ALTER TABLE accounts ALTER COLUMN about SET DEFAULT '';
ALTER TABLE accounts ALTER COLUMN age TYPE smallint;
ALTER TABLE accounts DROP COLUMN about;
ALTER TABLE accounts DROP CONSTRAINT accounts_balance_ck;
ALTER TABLE accounts ADD CONSTRAINT accounts_balance_ck CHECK (balance >= 0) NOT VALID;
ALTER TABLE accounts VALIDATE CONSTRAINT accounts_balance_ck;
ALTER TABLE accounts RENAME TO users;
```

Related: `ALTER COLUMN x SET NOT NULL` / `DROP NOT NULL`, `ADD PRIMARY KEY`, `ADD FOREIGN KEY`, `SET SCHEMA`, `OWNER TO`.

Setting `NOT NULL` fails if NULLs exist; fix the data first:

```text
ALTER TABLE accounts ALTER COLUMN username SET NOT NULL;
ERROR:  column "username" of relation "accounts" contains null values
```

### Transactional DDL (a PostgreSQL superpower)

Most DDL can be rolled back, so a failed migration leaves nothing half-applied. Verified:

```sql
BEGIN;
ALTER TABLE users ADD COLUMN temp_col int;   -- \d users now shows temp_col
ROLLBACK;
-- information_schema.columns no longer lists temp_col
```

MySQL implicitly commits on DDL, so this is a real advantage. (Exceptions: `CREATE INDEX CONCURRENTLY` and a few others cannot run inside a transaction block.)

### DROP

```sql
DROP TABLE IF EXISTS nope;          -- NOTICE: table "nope" does not exist, skipping
DROP TABLE users;
```

```text
ERROR:  cannot drop table users because other objects depend on it
DETAIL:  constraint posts_account_id_fkey on table posts depends on table users
constraint comments_account_id_fkey on table comments depends on table users
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```

`DROP TABLE users CASCADE` removes the **foreign key constraints** of dependents (not the dependent tables). Never run `CASCADE` blindly in production.

### Locking and risk in production

| Change | Cost on large tables |
|---|---|
| `ADD COLUMN` with no default or constant default | Fast (metadata only, PG 11+) |
| `ADD COLUMN` with volatile default (`random()`, `clock_timestamp()`) | Rewrites table |
| `ALTER COLUMN TYPE` | Usually rewrites table, holds a strong lock |
| `SET NOT NULL` | Scans table (PG 12+ can skip the scan if a validated `CHECK (col IS NOT NULL)` exists) |
| `ADD FOREIGN KEY` / `ADD CHECK` | Scans table; use `NOT VALID` then `VALIDATE CONSTRAINT` to shorten the lock |
| `CREATE INDEX` | Blocks writes; use `CREATE INDEX CONCURRENTLY` |

Set `lock_timeout` in migrations (`SET lock_timeout = '5s'`) so a migration waiting on a lock does not queue up all your application traffic behind it.

---

## 11. Generated Columns

A generated column's value is computed from other columns of the same row.

```sql
CREATE TABLE line_items (
    id          int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    quantity    int NOT NULL,
    unit_price  numeric(10,2) NOT NULL,
    line_total  numeric(12,2) GENERATED ALWAYS AS (quantity * unit_price) STORED
);
INSERT INTO line_items (quantity, unit_price) VALUES (3, 9.99);
SELECT * FROM line_items;
```

| id | quantity | unit_price | line_total |
|---|---|---|---|
| 1 | 3 | 9.99 | 29.97 |

You cannot write to it:

```text
INSERT INTO line_items (quantity, unit_price, line_total) VALUES (3, 9.99, 1);
ERROR:  cannot insert a non-DEFAULT value into column "line_total"
DETAIL:  Column "line_total" is a generated column.
```

| Kind | Meaning | Availability |
|---|---|---|
| `STORED` | Computed on write, stored on disk, can be indexed | PostgreSQL 12+ |
| `VIRTUAL` | Computed on read, uses no storage | PostgreSQL 18+ (the default when you omit the keyword) |

Verified on 18.4:

```sql
CREATE TABLE people (
    first_name text,
    last_name  text,
    full_name  text GENERATED ALWAYS AS (first_name || ' ' || last_name) VIRTUAL
);
INSERT INTO people VALUES ('Ada', 'Lovelace');
SELECT * FROM people;
```

| first_name | last_name | full_name |
|---|---|---|
| Ada | Lovelace | Ada Lovelace |

Restrictions: the expression must be immutable (no `now()`, no subqueries), and cannot reference other generated columns. Great uses: `line_total`, normalized search keys (`lower(email)`), `tsvector` columns for full-text search (stored).

---

## 12. Schemas and search_path

A **schema** is a namespace inside a database. Fully qualified names look like `schema.table`. Default schema: `public`.

```sql
CREATE SCHEMA analytics;
CREATE TABLE analytics.daily_sales (day date PRIMARY KEY, total numeric(12,2));
SHOW search_path;
```

| search_path |
|---|
| "$user", public |

PostgreSQL looks for unqualified names in the `search_path` in order. Our new table is not visible until the path includes the schema:

```text
SELECT * FROM daily_sales;
ERROR:  relation "daily_sales" does not exist
```

```sql
SET search_path = analytics, public;
SELECT count(*) FROM daily_sales;      -- works: 0
RESET search_path;
```

Uses: separate modules (`billing`, `auth`), multi-tenant designs (a schema per tenant), isolating staging data, and giving analysts a read-only `analytics` schema. Useful commands: `\dn` (list schemas), `SELECT current_schema();`.

Security note: on shared databases, do not rely on `search_path` for access control; use `GRANT USAGE ON SCHEMA`. PostgreSQL 15+ no longer lets ordinary users create objects in `public` by default.

---

## 13. Sequences

A sequence is a counter object used by identity columns, `serial`, and by you directly.

```sql
CREATE SEQUENCE invoice_no START 1000 INCREMENT 1;
SELECT nextval('invoice_no'), nextval('invoice_no'), currval('invoice_no');
```

| nextval | nextval | currval |
|---|---|---|
| 1000 | 1001 | 1001 |

```sql
SELECT setval('invoice_no', 5000);      -- 5000
SELECT nextval('invoice_no');           -- 5001
ALTER SEQUENCE invoice_no RESTART WITH 1;
CREATE TABLE inv (id int PRIMARY KEY DEFAULT nextval('invoice_no'), note text);
INSERT INTO inv (note) VALUES ('a') RETURNING id;     -- 1
```

Key facts:

- `nextval` is atomic and concurrency-safe; values are never reused, even after rollbacks (gaps).
- `currval` works only after `nextval` in the same session.
- Identity columns own an internal sequence; find it with `pg_get_serial_sequence('demo_ident', 'id')`, which returned `public.demo_ident_id_seq`.
- Use `CACHE n` for high-throughput sequences; cached values are lost on crash, creating more gaps.

---

## 14. Enums and Domains

### ENUM type

```sql
CREATE TYPE order_status AS ENUM ('pending','paid','shipped','delivered','cancelled');
CREATE TABLE enum_demo (id int, s order_status);
INSERT INTO enum_demo VALUES (1, 'paid');
INSERT INTO enum_demo VALUES (2, 'bogus');
```

```text
ERROR:  invalid input value for enum order_status: "bogus"
```

`SELECT enum_range(NULL::order_status);` returns `{pending,paid,shipped,delivered,cancelled}`. Enums sort by declaration order (`s > 'pending'` returned the `paid` row).

Enum vs `text + CHECK`:

| | `enum` | `text` + `CHECK` |
|---|---|---|
| Storage | 4 bytes | text |
| Add a value | `ALTER TYPE ... ADD VALUE` (cannot remove/reorder easily) | Replace the constraint |
| Readability in tools | Needs the type | Plain strings |
| ORM friendliness | Varies | Excellent |

Our `orders.status` uses `text + CHECK` because changing the allowed set is a simple constraint swap. A lookup table with a FK (`order_statuses(code)`) is a third option and lets you attach labels, ordering, and flags.

### DOMAIN: reusable constrained type

```sql
CREATE DOMAIN email_address AS text CHECK (VALUE ~* '^[^@\s]+@[^@\s]+\.[^@\s]+$');
SELECT 'a@b.co'::email_address;       -- OK
SELECT 'nope'::email_address;
```

```text
ERROR:  value for domain email_address violates check constraint "email_address_check"
```

Use domains for rules you repeat across many tables (emails, positive amounts, slugs).

---

## 15. TRUNCATE, Temporary Tables, CREATE TABLE AS

### TRUNCATE

`TRUNCATE` empties a table instantly (no per-row work, so far faster than `DELETE` without `WHERE`).

```sql
CREATE TABLE t1 (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, v text);
INSERT INTO t1 (v) VALUES ('a'), ('b'), ('c');

DELETE FROM t1;
INSERT INTO t1 (v) VALUES ('d') RETURNING id;         -- 4  (identity continues)
TRUNCATE t1;
INSERT INTO t1 (v) VALUES ('e') RETURNING id;         -- 5  (still continues!)
TRUNCATE t1 RESTART IDENTITY;
INSERT INTO t1 (v) VALUES ('f') RETURNING id;         -- 1  (restarted)
```

| Statement | Resets identity? |
|---|---|
| `DELETE FROM t1` | No |
| `TRUNCATE t1` | No (default `CONTINUE IDENTITY`) |
| `TRUNCATE t1 RESTART IDENTITY` | Yes |

Differences from `DELETE`:

- No `WHERE` clause; removes everything.
- Does not fire row-level triggers.
- Refuses to run if the table is referenced by a foreign key unless you truncate the child too or use `CASCADE`:

```text
TRUNCATE users;
ERROR:  cannot truncate a table referenced in a foreign key constraint
DETAIL:  Table "posts" references "users".
HINT:  Truncate table "posts" at the same time, or use TRUNCATE ... CASCADE.
```

`TRUNCATE users CASCADE` printed `NOTICE: truncate cascades to table "posts"` and `... "comments"`. Danger: it wiped those tables as well. TRUNCATE is transactional in PostgreSQL (you can `ROLLBACK`), but it takes an `ACCESS EXCLUSIVE` lock, blocking all readers while it runs.

Real-world use: resetting test databases between integration tests (`TRUNCATE a, b, c RESTART IDENTITY CASCADE`).

### Temporary tables

A temp table lives only for the session (or transaction) and is invisible to others.

```sql
CREATE TEMP TABLE tmp_top AS SELECT 1 AS id, 'x'::text AS v;
SELECT * FROM tmp_top;
```

`\dt tmp_top` shows it in a special schema (`pg_temp_12` in our session). Options:

```sql
CREATE TEMP TABLE tmp_2 (n int) ON COMMIT DROP;        -- vanishes at COMMIT
CREATE TEMP TABLE tmp_3 (n int) ON COMMIT DELETE ROWS; -- table stays, rows go
```

Use them for multi-step ETL or reports where an intermediate result is reused several times. A CTE (note 05) is simpler when the result is used once. Caveat: with connection poolers in **transaction mode** (PgBouncer), session-level temp tables may disappear between statements.

### CREATE TABLE AS and LIKE

```sql
CREATE TABLE snapshot AS SELECT id, email FROM users;      -- copies data, no constraints
CREATE TABLE users_copy (LIKE users INCLUDING ALL);        -- copies structure, constraints, defaults, indexes, no data
```

`INCLUDING ALL` also copied the identity property, the unique constraints, and check constraints in our test. Without it you only get columns and NOT NULL.

---

## 16. Safe Migration Habits

1. Put every change in a numbered migration file under version control (Prisma Migrate, Knex, Flyway, Alembic, Rails migrations).
2. Make migrations small, reversible when possible, and **idempotent** in scripts (`IF NOT EXISTS`).
3. Deploy in expand/contract steps: add a nullable column, deploy code that writes both, backfill in batches, add constraints with `NOT VALID` then `VALIDATE`, switch reads, finally drop the old column.
4. Backfill large tables in batches (for example 10,000 rows per transaction), not one giant `UPDATE`.
5. Create indexes with `CREATE INDEX CONCURRENTLY` in production.
6. Test migrations against a copy of production data size, not just an empty dev database.

---

## Quick Cheat Sheet

| Need | DDL |
|---|---|
| Auto id | `id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY` |
| Public id | `uuid DEFAULT uuidv7()` (PG18) or `gen_random_uuid()` |
| Money | `numeric(12,2)` |
| Timestamp of event | `timestamptz NOT NULL DEFAULT now()` |
| Flag | `boolean NOT NULL DEFAULT false` |
| Allowed values | `CHECK (status IN (...))` or `ENUM` |
| Unique | `UNIQUE (col)`, partial: `CREATE UNIQUE INDEX ... WHERE cond` |
| FK | `REFERENCES parent(id) ON DELETE CASCADE\|RESTRICT\|SET NULL` |
| Computed column | `GENERATED ALWAYS AS (expr) STORED` or `VIRTUAL` (PG18) |
| Add/drop column | `ALTER TABLE t ADD COLUMN c type` / `DROP COLUMN c` |
| Change type | `ALTER TABLE t ALTER COLUMN c TYPE newtype` |
| Rename | `ALTER TABLE t RENAME [COLUMN a] TO b` |
| Empty a table | `TRUNCATE t [RESTART IDENTITY] [CASCADE]` |
| Temp table | `CREATE TEMP TABLE ... [ON COMMIT DROP]` |
| Namespace | `CREATE SCHEMA s;` `SET search_path = s, public;` |
| Counter | `CREATE SEQUENCE s;` `nextval('s')` |
| Error codes | 23505 unique, 23503 FK, 23502 not null, 23514 check |

Common mistakes: `float` for money, `timestamp` without zone, `char(n)`, forgetting to index foreign keys, relying on gap-free ids, `DROP ... CASCADE` or `TRUNCATE ... CASCADE` without checking dependents, long-locking `ALTER`s in production, using `serial` in new schemas.

---

## Practice Questions

**1. Why is `numeric(10,2)` used for `products.price` instead of `real`?**

<details>
<summary>Answer</summary>

Binary floating point cannot represent most decimal fractions exactly (`0.1 + 0.2` gives `0.30000000000000004` as `float8`), so sums and comparisons drift. `numeric` stores exact decimal digits; `(10,2)` means up to 10 digits total with 2 after the decimal point.

</details>

**2. What is the difference between `timestamp` and `timestamptz`, and which should `orders.ordered_at` use?**

<details>
<summary>Answer</summary>

`timestamp` stores bare wall-clock digits with no time-zone meaning. `timestamptz` stores an absolute instant (internally UTC) and renders it in the session's time zone. `ordered_at` marks a real moment in time, so use `timestamptz`.

</details>

**3. Compare `serial` and `GENERATED ALWAYS AS IDENTITY`. Which should new tables use and why?**

<details>
<summary>Answer</summary>

`serial` is shorthand for an integer column with a `nextval()` default and a loosely coupled sequence; manual inserts can collide with the sequence. Identity columns are SQL standard, own their sequence, and with `GENERATED ALWAYS` reject manual ids unless `OVERRIDING SYSTEM VALUE` is given. New tables should use identity.

</details>

**4. You roll back an insert into a table with an identity column. Will the next insert reuse the id? Show it.**

<details>
<summary>Answer</summary>

No. Sequences are not transactional, so the number is consumed. In our test, ids 1 and 2 existed, a rolled-back insert burned 3, and the next row got `4`. Gaps are normal; never depend on gap-free ids.

</details>

**5. Write `CREATE TABLE` DDL for a `reviews` table: id, customer and product foreign keys (deleting a product deletes its reviews, deleting a customer is blocked while reviews exist), rating 1-5, optional comment, created timestamp, one review per customer per product.**

<details>
<summary>Answer</summary>

```sql
CREATE TABLE reviews (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id integer NOT NULL REFERENCES customers(id) ON DELETE RESTRICT,
    product_id  integer NOT NULL REFERENCES products(id)  ON DELETE CASCADE,
    rating      smallint NOT NULL CHECK (rating BETWEEN 1 AND 5),
    comment     text,
    created_at  timestamptz NOT NULL DEFAULT now(),
    UNIQUE (customer_id, product_id)
);
CREATE INDEX idx_reviews_product_id ON reviews(product_id);
```

The unique constraint on `(customer_id, product_id)` also indexes lookups by customer; the product index supports the FK on `product_id`. (Verified: on a scratch copy of the seed, a second review by customer 1 for product 1 fails with `duplicate key value violates unique constraint "reviews_customer_id_product_id_key"`.)

</details>

**6. Two accounts are inserted with `username` NULL under a unique constraint on `username`. Does it fail? How do you change that?**

<details>
<summary>Answer</summary>

It does not fail, because NULLs are never considered equal for uniqueness (we inserted two such rows, `INSERT 0 2`). To forbid duplicates among NULLs use `UNIQUE NULLS NOT DISTINCT (username)` (PostgreSQL 15+), or make the column `NOT NULL`.

</details>

**7. What is the difference between `DELETE FROM t`, `TRUNCATE t`, and `TRUNCATE t RESTART IDENTITY` regarding speed, triggers, and the identity counter?**

<details>
<summary>Answer</summary>

`DELETE` removes rows one by one (slow on big tables), fires row triggers, and does not reset the identity. `TRUNCATE` removes everything at once, is fast, does not fire row triggers, takes an exclusive lock, and by default does not reset the identity either (in our test, the next id after `TRUNCATE` was 5). `TRUNCATE ... RESTART IDENTITY` also resets the sequence (next id was 1).

</details>

**8. Why is index creation on foreign key columns your responsibility in PostgreSQL?**

<details>
<summary>Answer</summary>

PostgreSQL automatically indexes primary key and unique columns (the referenced side) but never the referencing column. Without an index on, say, `orders.customer_id`, joins from customers to orders and the check performed when deleting a customer must scan the entire `orders` table.

</details>

**9. Add a stored generated column `line_total` to `order_items` equal to `quantity * unit_price`, and explain what happens if an INSERT supplies a value for it.**

<details>
<summary>Answer</summary>

```sql
ALTER TABLE order_items
  ADD COLUMN line_total numeric(12,2) GENERATED ALWAYS AS (quantity * unit_price) STORED;
```

An `INSERT` or `UPDATE` that sets `line_total` fails with `cannot insert a non-DEFAULT value into column "line_total"` / `Column "line_total" is a generated column`. (Verified on a scratch copy of the seed: order 1 then shows `line_total` 1200.00 and 50.00, and an `UPDATE` that sets it fails with `column "line_total" can only be updated to DEFAULT`. Adding a stored column rewrites the table.)

</details>

**10. A migration `ALTER TABLE big_table ADD CONSTRAINT ... CHECK (...)` blocks writes for minutes in production. How can you avoid that?**

<details>
<summary>Answer</summary>

Add it as `NOT VALID` (new writes are checked immediately, existing rows are not scanned, so the lock is brief), then run `ALTER TABLE ... VALIDATE CONSTRAINT ...` separately, which scans the table under a weaker lock that permits normal reads and writes. Also set a `lock_timeout` so the migration fails fast instead of queuing behind long transactions.

</details>
