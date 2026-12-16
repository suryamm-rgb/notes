# Views, Triggers and Stored Routines in PostgreSQL

### Concepts explained step by step, from the basics to advanced

---

This note covers code that lives **inside the database**: views (saved queries), materialized views (saved results), functions and procedures (reusable logic, mostly in PL/pgSQL), triggers (code that runs automatically on changes), `LISTEN`/`NOTIFY` (lightweight messaging), event triggers (reacting to DDL), and the security and design questions around all of them, including when *not* to put logic in the database.

All examples ran on PostgreSQL 18.4 in a scratch database with the sample schema (`customers`, `products`, `orders`, `order_items`) from note 00 and the five-customer sample rows. Output is copied from the runs; ids and timestamps depend on the session (`TimeZone` was `Asia/Kolkata`, shown as `+05:30`).

## Table of Contents

1. [Views](#1-views)
2. [Updatable Views and WITH CHECK OPTION](#2-updatable-views-and-with-check-option)
3. [Views and Security: security_invoker and Barriers](#3-views-and-security-security_invoker-and-barriers)
4. [Materialized Views and Refresh](#4-materialized-views-and-refresh)
5. [SQL Functions](#5-sql-functions)
6. [PL/pgSQL Basics and Control Flow](#6-plpgsql-basics-and-control-flow)
7. [Exceptions and Error Handling](#7-exceptions-and-error-handling)
8. [Function Volatility and Performance](#8-function-volatility-and-performance)
9. [Procedures and Transaction Control](#9-procedures-and-transaction-control)
10. [Triggers](#10-triggers)
11. [Trigger Patterns: Audit, Validation, Derived Data](#11-trigger-patterns-audit-validation-derived-data)
12. [SECURITY DEFINER and Safe Privileges](#12-security-definer-and-safe-privileges)
13. [LISTEN / NOTIFY](#13-listen--notify)
14. [Event Triggers](#14-event-triggers)
15. [When to Put Logic in the Database](#15-when-to-put-logic-in-the-database)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. Views

A **view** is a named query. It stores no data; selecting from it runs the underlying query.

```sql
create view order_summary as
select o.id as order_id, c.name as customer, o.status, o.total, o.created_at
from orders o join customers c on c.id = o.customer_id;

select * from order_summary where status = 'paid' order by order_id;
```

| order_id | customer     | status | total   | created_at                |
|----------|--------------|--------|---------|---------------------------|
| 1        | Asha Rao     | paid   | 1225.50 | 2024-05-01 15:30:00+05:30 |
| 4        | Chloe Dubois | paid   | 25.50   | 2024-06-02 21:50:00+05:30 |

How views are executed: the **rewriter** substitutes the view's definition into the outer query, and the planner optimizes the result as a whole. So filtering `where order_id = 1` becomes an index lookup on `orders`, not "build the whole view then filter":

```
 Nested Loop
   ->  Index Scan using orders_pkey on orders o
         Index Cond: (id = 1)
   ->  Index Scan using customers_pkey on customers c
         Index Cond: (id = o.customer_id)
```

Uses of views:

- **Encapsulate joins** you repeat (`order_summary`), so application code and BI tools share one definition.
- **Hide columns** (expose `customers` without `email`) and rows (a view filtered to one region).
- **Stable interface**: rename or restructure tables underneath while keeping the view contract.
- **Backward compatibility** during schema migrations.

Things to know:

- `select *` in a view definition is expanded **at creation time**. After `alter table customers add column phone text`, the view `bad` created with `select *` did not include `phone`. Recreate the view to pick up new columns.
- `create or replace view` can add columns at the **end** and keep the existing ones unchanged (I added `c.country` as a last column without a problem); it cannot drop or reorder columns.
- Dependency tracking: you cannot drop a table used by a view without `cascade`. `\d+ viewname` shows the definition.
- Stacking many views on views makes plans hard to read; keep layers shallow.
- A plain view is **not** a performance feature: it never caches. Use materialized views or indexes for speed.

## 2. Updatable Views and WITH CHECK OPTION

A simple view (one table, no `GROUP BY`, `DISTINCT`, window functions, set operations, or aggregates) is **automatically updatable**: `INSERT`, `UPDATE` and `DELETE` on the view are applied to the base table.

```sql
create view paid_orders as
select id, customer_id, total, status from orders where status = 'paid'
with check option;

update paid_orders set total = total + 1 where id = 1;     -- UPDATE 1
insert into paid_orders (customer_id, total, status) values (3, 10, 'pending');
-- ERROR:  new row violates check option for view "paid_orders"
-- DETAIL:  Failing row contains (6, 3, pending, 10.00, 2026-12-16 13:08:44.135682+05:30).
```

`WITH CHECK OPTION` rejects changes that would make a row disappear from the view (here a non-paid row). Without it, you could insert a `pending` order through `paid_orders` and never see it again.

```sql
select table_name, is_updatable from information_schema.views where table_schema = 'public';
```

| table_name    | is_updatable |
|---------------|--------------|
| order_summary | NO           |
| paid_orders   | YES          |

`order_summary` contains a join, so it is not automatically updatable. Aggregated views fail with a helpful hint:

```sql
create view customer_stats as
select c.id, c.name, count(o.id) as orders, coalesce(sum(o.total), 0) as spent
from customers c left join orders o on o.customer_id = c.id group by c.id;

update customer_stats set name = 'x' where id = 1;
-- ERROR:  cannot update view "customer_stats"
-- DETAIL:  Views containing GROUP BY are not automatically updatable.
-- HINT:  To enable updating the view, provide an INSTEAD OF UPDATE trigger or an unconditional ON UPDATE DO INSTEAD rule.
```

The fix is an **`INSTEAD OF` trigger**, which turns a write on the view into whatever operations you want (section 10). Example, a view over names that forwards updates to the base table:

```sql
create view customer_names as select id, name from customers;
create function cn_upd() returns trigger language plpgsql as $$
begin update customers set name = new.name where id = old.id; return new; end $$;
create trigger cn_ins instead of update on customer_names for each row execute function cn_upd();
update customer_names set name = 'Asha R.' where id = 1;     -- customers.name is now 'Asha R.'
```

(That simple view was already auto-updatable; the trigger form matters for joins and aggregates.)

Common use: expose a restricted writable "API" surface (`api.customers`) while the real tables stay private.

## 3. Views and Security: security_invoker and Barriers

By default a view runs with the privileges of its **owner**, not of the user querying it. That makes a view a legitimate way to grant access to selected columns or rows:

```sql
create table secrets (id int primary key, owner text, token text);
insert into secrets values (1, 'app_user', 't-111'), (2, 'other', 't-222');
create role app_user login;
revoke all on secrets from public;
create view v_def as select * from secrets;
create view v_inv with (security_invoker = true) as select * from secrets;
grant select on v_def, v_inv to app_user;
```

Connected as `app_user`:

```
select count(*) from v_def;    -- 2   (runs as the owner: bypasses table permissions)
select count(*) from v_inv;    -- ERROR:  permission denied for table secrets
```

Real output matched exactly. Lessons:

- Default views are a **privilege boundary**: great for column hiding, dangerous if you forget that the caller inherits the owner's access. Filtering by `current_user` inside the view is the typical safe pattern.
- `security_invoker = true` (PostgreSQL 15+) makes the view check permissions and **row-level security** as the querying user. Use it when you want RLS (note 08) to apply through views. Without it, RLS policies are evaluated against the view owner.
- `security_barrier` views prevent user-supplied functions from being pushed down below the view's filter, which could otherwise leak hidden rows through side effects (error messages, `RAISE NOTICE`). Use it for views whose purpose is to filter rows for security.

## 4. Materialized Views and Refresh

A **materialized view** stores the query result on disk, like a table you refresh on demand. It is the simplest way to precompute expensive aggregates for dashboards.

```sql
create materialized view monthly_revenue as
select date_trunc('month', created_at) as m, sum(total) as revenue, count(*) as n
from orders where status <> 'cancelled' group by 1;

create unique index on monthly_revenue (m);
select * from monthly_revenue order by m;
```

| m                         | revenue | n |
|---------------------------|---------|---|
| 2024-05-01 00:00:00+05:30 | 1760.49 | 3 |
| 2024-06-01 00:00:00+05:30 | 25.50   | 1 |

After inserting a new paid order for June (`500`), selecting again returned the **same stale numbers**. The data changes only on refresh:

```sql
refresh materialized view concurrently monthly_revenue;
select * from monthly_revenue order by m;
```

| m                         | revenue | n |
|---------------------------|---------|---|
| 2024-05-01 00:00:00+05:30 | 1760.49 | 3 |
| 2024-06-01 00:00:00+05:30 | 525.50  | 2 |

Refresh options:

| Command | Behavior |
|---------|----------|
| `REFRESH MATERIALIZED VIEW name` | rebuilds fully, takes an `ACCESS EXCLUSIVE` lock: readers are blocked during the refresh |
| `REFRESH MATERIALIZED VIEW CONCURRENTLY name` | builds a new copy and diffs it in; readers keep reading the old data; requires a **unique index** with no `WHERE`; slower and more I/O |
| `WITH NO DATA` (at creation or refresh) | leaves the view empty and unpopulated (`pg_matviews.ispopulated = false`); querying raises an error |

Scheduling refresh:

- `pg_cron` extension: `select cron.schedule('0 * * * *', 'refresh materialized view concurrently monthly_revenue');` (unverified locally: extension not installed in my cluster).
- An external job (a cron, a queue worker, a Kubernetes CronJob), or after bulk loads.
- A trigger-based refresh is almost always a mistake (refresh cost on every write).

Materialized views can have indexes (as above), unlike plain views, so lookups are fast. PostgreSQL has **no built-in incremental refresh**; for incremental needs build a summary table maintained by triggers or a job (section 11), or use an extension (pg_ivm, unverified locally).

Trade-offs: staleness vs speed. Show "updated at" in the UI (store a timestamp in a one-row table updated by the refresh job). Good for dashboards, leaderboards and report pages; wrong for data users expect to be instantly consistent (a shopping cart, account balance).

## 5. SQL Functions

A function takes arguments and returns a value or a set of rows. The simplest form is `LANGUAGE sql`: a single query body.

```sql
create function order_total(p_order bigint) returns numeric
language sql stable as $$
  select coalesce(sum(quantity * unit_price), 0) from order_items where order_id = p_order
$$;

select order_total(1), order_total(99);
```

| order_total | order_total |
|-------------|-------------|
| 1225.50     | 0           |

Set-returning function with a default argument:

```sql
create function top_customers(p_limit int default 3) returns table (name text, spent numeric)
language sql stable as $$
  select c.name, sum(o.total) from customers c join orders o on o.customer_id = c.id
  group by c.name order by 2 desc limit p_limit
$$;

select * from top_customers(2);
```

| name       | spent   |
|------------|---------|
| Asha Rao   | 1580.49 |
| Ben Carter | 1380.00 |

Advantages of simple SQL functions: the planner can often **inline** them into the calling query (if they are a single `SELECT`, not `VOLATILE`, no `SECURITY DEFINER`, etc.), so no function-call overhead and good row estimates. Parameters can be referenced by name (PostgreSQL 9.2+) or `$1`, `$2`. Calling styles: `select f(x)`, `select * from f(x)` for sets, `lateral` joins: `select c.id, t.* from customers c, lateral top_for_customer(c.id) t`.

Argument modes: `IN` (default), `OUT`, `INOUT`, `VARIADIC`. Overloading by argument types is allowed. `create or replace function` keeps the signature stable; changing the return type requires `drop function`.

## 6. PL/pgSQL Basics and Control Flow

PL/pgSQL is PostgreSQL's procedural language: variables, conditionals, loops, exception handling, mixed with SQL.

```sql
create function classify(p numeric) returns text language plpgsql immutable as $$
begin
  if p is null then return 'unknown';
  elsif p < 10 then return 'cheap';
  elsif p < 500 then return 'mid';
  else return 'premium';
  end if;
end $$;

select name, classify(price) from products order by price;
```

| name     | classify |
|----------|----------|
| Notebook | cheap    |
| Mouse    | mid      |
| Chair    | mid      |
| Desk     | mid      |
| Laptop   | premium  |

Structure: `DECLARE` section (variables), `BEGIN ... END` body, statements end with `;`. Whole body is a string literal, usually dollar-quoted (`$$`).

### Variables, loops and queries

```sql
create function fib(n int) returns bigint language plpgsql as $$
declare a bigint := 0; b bigint := 1; t bigint; i int;
begin
  for i in 1..n loop
    t := a + b; a := b; b := t;
  end loop;
  return a;
end $$;

select fib(10), fib(50);       -- 55 | 12586269025
```

Constructs:

| Construct | Example |
|-----------|---------|
| Assign | `x := 5;` or `select ... into x` |
| Conditionals | `if ... elsif ... else ... end if;`, `case when ... then ... end case;` |
| Loops | `loop ... exit when ...; end loop;`, `while cond loop`, `for i in 1..10 loop`, `for r in select ... loop`, `foreach x in array arr loop` |
| Return a set | `return next row; ... return;` or `return query select ...` in `returns setof` / `returns table` functions |
| Query results | `select ... into v` (row), `if not found then`, `get diagnostics n = row_count` |
| Dynamic SQL | `execute format('select count(*) from %I where id = $1', tbl) using p_id into n;` |
| Messages | `raise notice 'x=%', x;`, `raise exception '...'` |
| Arrays and records | `declare r record;`, `r.col`, `rowtype` variables: `v customers%rowtype` |

Always use `format('%I', ...)` for identifiers and `%L` or `USING` parameters for values in dynamic SQL; string concatenation invites SQL injection.

Prefer **set-based SQL** to row-by-row loops. A `for r in select ...` loop running one `UPDATE` per row is orders of magnitude slower than one `UPDATE ... FROM`. Loops are for control flow, not for processing big data.

A realistic transactional function:

```sql
create function place_order(p_customer bigint, p_product bigint, p_qty int) returns bigint
language plpgsql as $$
declare v_stock int; v_price numeric; v_order bigint;
begin
  select stock, price into v_stock, v_price from products where id = p_product for update;
  if not found then
    raise exception 'product % not found', p_product using errcode = 'P0002';
  end if;
  if v_stock < p_qty then
    raise exception 'insufficient stock for product %: have %, need %', p_product, v_stock, p_qty
      using errcode = 'P0001', hint = 'Reduce quantity';
  end if;
  update products set stock = stock - p_qty where id = p_product;
  insert into orders (customer_id, status, total) values (p_customer, 'pending', v_price * p_qty)
    returning id into v_order;
  insert into order_items (order_id, product_id, quantity, unit_price) values (v_order, p_product, p_qty, v_price);
  return v_order;
end $$;
```

Run:

```sql
select place_order(1, 2, 3);     -- 8   (new order id; stock of product 2 went from 200 to 197)
select place_order(1, 4, 1);
-- ERROR:  insufficient stock for product 4: have 0, need 1
-- HINT:  Reduce quantity
-- CONTEXT:  PL/pgSQL function place_order(bigint,bigint,integer) line 6 at RAISE
select place_order(1, 99, 1);
-- ERROR:  product 99 not found
```

A function runs inside the caller's transaction: if it raises, the whole statement's effects (including the stock update) are rolled back, and the failed calls left stock unchanged (product 4 stayed at 0, product 2 at 197 in my run). The `FOR UPDATE` lock serializes concurrent buyers of the same product (note 11).

## 7. Exceptions and Error Handling

An `EXCEPTION` block catches errors raised inside its `BEGIN ... END`. It creates a **subtransaction** (like a savepoint): the work done inside the block is rolled back when an error is caught.

```sql
create function safe_div(a numeric, b numeric) returns numeric language plpgsql as $$
begin
  return a / b;
exception when division_by_zero then
  raise notice 'division by zero, returning NULL';
  return null;
end $$;

select safe_div(10, 2), safe_div(1, 0);
-- NOTICE:  division by zero, returning NULL
```

| safe_div           | safe_div |
|--------------------|----------|
| 5.0000000000000000 | (null)   |

Catching a custom error and reading its details:

```sql
do $$
declare s text; m text;
begin
  begin
    perform place_order(1, 4, 1000);
  exception when sqlstate 'P0001' then
    get stacked diagnostics s = returned_sqlstate, m = message_text;
    raise notice 'caught % : %', s, m;
  end;
end $$;
-- NOTICE:  caught P0001 : insufficient stock for product 4: have 9, need 1000
```

(Stock for product 4 was 9 at that point because I had restocked 10 in the procedure test.)

Guidelines:

- Catch **specific** conditions (`unique_violation`, `foreign_key_violation`, `check_violation`, `no_data_found`, `too_many_rows` with `STRICT`), never a bare `when others` unless you re-raise.
- Use custom SQLSTATEs starting with `P0` (`P0001` is the default for `raise exception`) or your own five-character codes so the application can map them to HTTP responses (`P0001` stock error -> 409).
- Each `EXCEPTION` block costs a subtransaction; do not use one around every statement in a hot loop. For "insert if absent", use `ON CONFLICT DO NOTHING` instead of catching `unique_violation`.
- `RAISE` levels: `DEBUG`, `LOG`, `INFO`, `NOTICE`, `WARNING`, `EXCEPTION`. Only `EXCEPTION` aborts. `ASSERT cond, 'message'` for debugging checks.
- In drivers, the error arrives with `code` (SQLSTATE), `message`, `detail`, `hint`, `constraint`, `table`, `column`; node-postgres exposes them on the error object.

## 8. Function Volatility and Performance

Declare how a function behaves; the planner uses it for optimization and index use:

| Category | Meaning | Examples |
|----------|---------|----------|
| `IMMUTABLE` | same inputs always same output, no database access | `lower(text)`, arithmetic; required for use in **index expressions** |
| `STABLE` | same output within one statement; may read the database | `now()`, lookups by id |
| `VOLATILE` (default) | may change anything, result can differ per call | `random()`, `nextval()`, functions that write |

Marking a function `IMMUTABLE` when it is not (reads a table, depends on time zone) produces **wrong results** from cached plans and indexes. Marking pure helpers `IMMUTABLE` (or `STABLE`) lets them be inlined, constant-folded and used in indexes. Other attributes: `STRICT` (returns NULL on NULL input without calling), `PARALLEL SAFE`, `COST`, `ROWS`, `LEAKPROOF`.

Performance cautions:

- A PL/pgSQL function is a black box to the planner: row estimates default to 1000 for set-returning functions (set `ROWS n`), and it cannot be inlined. Where possible write simple helpers as `LANGUAGE sql`.
- Calling a function per row in a big query (`select classify(price) from huge_table`) costs a function call per row; inline `CASE` is faster.
- Functions called in `WHERE` on an indexed column defeat the index (note 09) unless an expression index exists.
- Each PL/pgSQL statement involving SQL is prepared and cached per session, so repeated calls are efficient, but extremely chatty logic still adds up.

## 9. Procedures and Transaction Control

A **procedure** (`CREATE PROCEDURE`, `CALL`) differs from a function: it does not return a value (it may have `OUT`/`INOUT` parameters) and, importantly, **can commit and roll back transactions inside its body** (not allowed in functions).

```sql
create procedure restock(p_id bigint, p_qty int) language plpgsql as $$
begin
  update products set stock = stock + p_qty where id = p_id;
  commit;                                    -- ends the transaction; a new one starts
  update products set stock = stock where id = p_id;
end $$;

call restock(4, 10);
select stock from products where id = 4;    -- 10
```

Use procedures for **batch jobs** that process data in chunks with a commit per chunk, avoiding one giant transaction (which would hold locks and bloat tables):

```sql
create procedure archive_old_orders(p_before timestamptz, p_batch int default 5000) language plpgsql as $$
declare n int;
begin
  loop
    with d as (
      delete from orders where id in (select id from orders where created_at < p_before limit p_batch) returning *
    ) insert into orders_archive select * from d;
    get diagnostics n = row_count;
    commit;
    exit when n = 0;
  end loop;
end $$;
```

(Pattern shown; the archive table is not part of the sample schema, so this specific procedure was not executed.)

Restrictions: `CALL` must not be inside an outer explicit transaction block that is managed elsewhere (called from an already-open transaction, `COMMIT` inside raises an error); you cannot commit inside a block with an `EXCEPTION` clause. With drivers, send `CALL my_proc(...)` in autocommit mode.

## 10. Triggers

A **trigger** runs a function automatically when a table is modified. Defined by *timing*, *event* and *granularity*:

| Dimension | Options |
|-----------|---------|
| Timing | `BEFORE`, `AFTER`, `INSTEAD OF` (views only) |
| Event | `INSERT`, `UPDATE [OF col, ...]`, `DELETE`, `TRUNCATE` |
| Granularity | `FOR EACH ROW` or `FOR EACH STATEMENT` |
| Filter | `WHEN (condition)` on `OLD`/`NEW` |

Trigger functions return `trigger` and have special variables: `NEW`, `OLD`, `TG_OP` (`'INSERT'`, `'UPDATE'`, `'DELETE'`), `TG_TABLE_NAME`, `TG_WHEN`, `TG_ARGV`.

Rules for return values:

| Trigger type | Return |
|--------------|--------|
| `BEFORE ... FOR EACH ROW` | `NEW` (possibly modified) to proceed; `NULL` to **skip** the operation for that row; for `DELETE` return `OLD` |
| `AFTER ...` (any) | return value ignored; return `NULL` |
| `INSTEAD OF` | `NEW`/`OLD`, or `NULL` to say "nothing done" |

Choose **BEFORE** to validate or modify the incoming row; **AFTER** to react once the row is stored (audit, denormalized totals, notifications). When several triggers exist for an event, they fire **in alphabetical order by name**.

Statement-level triggers can see *all* affected rows via transition tables:

```sql
create table stmt_log (n int, at timestamptz default now());
create function log_stmt() returns trigger language plpgsql as $$
begin insert into stmt_log (n) select count(*) from newrows; return null; end $$;
create trigger products_stmt after insert on products
  referencing new table as newrows for each statement execute function log_stmt();

insert into products (name, category, price, stock) values ('A','x',1,1), ('B','x',2,2), ('C','x',3,3);
select n from stmt_log;      -- 3  (one trigger call for the whole 3-row insert)
```

That is far cheaper than a row trigger firing three times for bulk loads.

Management:

```sql
select tgname, tgenabled from pg_trigger where not tgisinternal;
alter table products disable trigger products_audit;   -- during bulk loads (careful!)
drop trigger products_audit on products;
```

Gotchas:

- Triggers are invisible to application developers reading the code; document them (`COMMENT ON TRIGGER`).
- They fire inside the writing transaction: a slow or failing trigger slows or fails the original `INSERT`.
- Recursion: a trigger that updates its own table re-fires itself; guard with `pg_trigger_depth() = 0` or `WHEN` conditions.
- `COPY` and bulk loads fire row triggers (cost!).
- Triggers do not fire on rows changed by `TRUNCATE` (use a `TRUNCATE` trigger) or when logical replication applies changes on subscribers (by default).

## 11. Trigger Patterns: Audit, Validation, Derived Data

### Audit trail

```sql
create table audit_log (
  id bigserial primary key, tbl text, op text, row_id bigint,
  old_row jsonb, new_row jsonb,
  changed_by text default current_user, changed_at timestamptz default now()
);
create function audit_row() returns trigger language plpgsql as $$
begin
  if tg_op = 'INSERT' then
    insert into audit_log (tbl, op, row_id, new_row) values (tg_table_name, tg_op, new.id, to_jsonb(new));
  elsif tg_op = 'UPDATE' then
    insert into audit_log (tbl, op, row_id, old_row, new_row) values (tg_table_name, tg_op, new.id, to_jsonb(old), to_jsonb(new));
  elsif tg_op = 'DELETE' then
    insert into audit_log (tbl, op, row_id, old_row) values (tg_table_name, tg_op, old.id, to_jsonb(old));
  end if;
  return null;
end $$;
create trigger products_audit after insert or update or delete on products
  for each row execute function audit_row();
```

Updating a price twice with the same value logged two rows, including a pointless `1300.00 -> 1300.00` entry:

| tbl      | op     | row_id | old_price | new_price |
|----------|--------|--------|-----------|-----------|
| products | UPDATE | 1      | 1200.00   | 1300.00   |
| products | UPDATE | 1      | 1300.00   | 1300.00   |

Skip no-op updates with a `WHEN` clause:

```sql
create trigger products_audit after update on products
  for each row when (old.* is distinct from new.*) execute function audit_row();
```

After that, running `update ... set price = 1300` (no change) logged nothing and `set price = 1250` logged exactly one row (`1300.00 -> 1250.00`).

To record the **application user** (not just the DB role used by the connection pool), set a transaction-local variable and read it in the trigger:

```sql
select set_config('app.user_id', '42', true);                   -- application, per transaction
-- in the trigger:  current_setting('app.user_id', true)
```

### BEFORE trigger: normalize and validate

```sql
create function normalize_customer() returns trigger language plpgsql as $$
begin
  new.email := lower(trim(new.email));
  if new.email !~ '^[^@\s]+@[^@\s]+$' then
    raise exception 'invalid email: %', new.email using errcode = '23514';
  end if;
  return new;
end $$;
create trigger customers_norm before insert or update on customers
  for each row execute function normalize_customer();

insert into customers (name, email) values ('Zed', '  ZED@Example.COM ') returning email;   -- zed@example.com
insert into customers (name, email) values ('Bad', 'nope');
-- ERROR:  invalid email: nope
```

For simple rules, a `CHECK` constraint is cleaner and visible in the table definition; triggers are for logic constraints cannot express.

### AFTER trigger: maintain a derived value

Keep `orders.total` in sync with `order_items` (a denormalization discussed in note 08):

```sql
create function refresh_order_total() returns trigger language plpgsql as $$
declare v_order bigint := coalesce(new.order_id, old.order_id);
begin
  update orders set total = (select coalesce(sum(quantity * unit_price), 0) from order_items where order_id = v_order)
  where id = v_order;
  return null;
end $$;
create trigger items_total after insert or update or delete on order_items
  for each row execute function refresh_order_total();

insert into order_items (order_id, product_id, quantity, unit_price) values (3, 5, 2, 3.99);
select id, total from orders where id = 3;      -- 187.98  (180.00 + 2 x 3.99)
```

Concurrency note: two sessions adding items to the same order will serialize on the `orders` row lock (the trigger's `UPDATE`), which is correct but can become a hotspot. For high-write counters prefer batched recomputation or a separate summary table.

Alternatives to triggers for derived data: generated columns (same-row only), views, materialized views, or computing in the application inside the same transaction.

## 12. SECURITY DEFINER and Safe Privileges

A function normally runs with the privileges of the **caller** (`SECURITY INVOKER`). A `SECURITY DEFINER` function runs with the privileges of its **owner**, like `setuid` in Unix. It lets you expose a controlled operation without granting table access.

```sql
create function my_token() returns text
language sql security definer set search_path = pg_catalog, public as $$
  select token from public.secrets where owner = session_user
$$;
revoke all on function my_token() from public;
grant execute on function my_token() to app_user;
```

Connected as `app_user` (a real login, so `session_user` is `app_user`):

```
select my_token();           -- t-111  (only app_user's own row)
select * from secrets;       -- ERROR:  permission denied for table secrets
```

The function reads the table as its owner but only returns the caller's row. Note a subtle point I hit while testing: using `set role app_user` inside a superuser session left `session_user` as the superuser, so the function returned nothing. `session_user` is the authenticated login; `current_user` changes with `set role` **and inside** `SECURITY DEFINER` functions (it becomes the owner). Pick the identity function deliberately; with application-level users behind one pooled DB role, pass the user id explicitly (or via `set_config('app.user_id', ...)`).

**Security checklist for SECURITY DEFINER:**

1. **Always set `search_path`** on the function (`set search_path = pg_catalog, public` or a dedicated schema) and schema-qualify objects. Otherwise a caller could create a same-named object in a schema earlier on their `search_path` and hijack the function's privileges (a well-known privilege escalation).
2. `REVOKE EXECUTE ... FROM PUBLIC`, then `GRANT` only to the roles that need it (new functions are executable by `PUBLIC` by default).
3. Keep the function minimal, validate arguments, do not build SQL by string concatenation.
4. Owner should be a dedicated low-privilege role, not a superuser, when possible.
5. Remember that RLS is bypassed for the table owner unless `FORCE ROW LEVEL SECURITY` is enabled.

Related privilege tools: `GRANT/REVOKE` on tables, columns (`grant select (id, name) on customers to reporting`), schemas and sequences; roles for groups; default privileges (`alter default privileges ...`); row-level security (note 08). Least-privilege application roles (no `CREATE`, no `DROP`, separate migration role) limit damage from SQL injection.

## 13. LISTEN / NOTIFY

PostgreSQL has a built-in publish/subscribe channel. A session registers interest with `LISTEN channel`; any session can send `NOTIFY channel, 'payload'` (or `pg_notify(channel, payload)`); listeners receive it asynchronously.

```sql
-- session A
listen order_events;
select pg_sleep(2);       -- (psql prints notifications after its next command)
select 'A: after sleep';
-- session B, during A's sleep
select pg_notify('order_events', '{"order_id": 42, "status": "paid"}');
notify order_events, 'plain text';
```

Real output in A:

```
Asynchronous notification "order_events" with payload "{"order_id": 42, "status": "paid"}" received from server process with PID 37871.
Asynchronous notification "order_events" with payload "plain text" received from server process with PID 37871.
```

Notifications are **transactional**: they are delivered only when the sending transaction **commits** (and discarded on rollback). That makes them ideal from triggers:

```sql
create function notify_order() returns trigger language plpgsql as $$
begin
  perform pg_notify('order_events', json_build_object('id', new.id, 'status', new.status)::text);
  return null;
end $$;
create trigger orders_notify after insert or update of status on orders
  for each row execute function notify_order();
```

Test: a listener received `{"id" : 1, "status" : "shipped"}` for an update committed, and **nothing** for a second update that was rolled back (verified).

Node.js listener with node-postgres:

```js
const client = new pg.Client(config);
await client.connect();
await client.query('LISTEN order_events');
client.on('notification', msg => handle(JSON.parse(msg.payload)));   // msg.channel, msg.payload
```

Properties and limits:

- Payload is a string up to **8000 bytes**; send ids, not whole rows, and let the listener query for details.
- Delivery is **at most once** and not persistent: a listener that is disconnected misses messages. For reliability combine NOTIFY with a table (an outbox or jobs table): NOTIFY means "wake up and check the table", and the worker also polls periodically as a safety net.
- Identical notifications within one transaction (same channel and payload) are de-duplicated.
- A listener must hold a **dedicated, long-lived connection** (not a transaction-pooled one: PgBouncer transaction mode breaks `LISTEN`).
- The notification queue is shared (default 8 GB); a listener stuck inside a long transaction blocks queue cleanup (`pg_notification_queue_usage()` reports usage, 0 in my test).
- Throughput is modest and commit of a transaction sending notifications takes a global lock; do not use it as a high-volume event stream (use Kafka or logical decoding for that).

Typical uses: cache invalidation, waking job workers (section 16 of note 11), live dashboards (push to WebSockets from one listener process), "new message" signals.

## 14. Event Triggers

Regular triggers fire on row changes; **event triggers** fire on DDL events at the database level: `ddl_command_start`, `ddl_command_end`, `table_rewrite`, `sql_drop`, `login`. Superuser required to create them.

Audit DDL:

```sql
create table ddl_log (id serial, cmd text, obj text, at timestamptz default now());
create function log_ddl() returns event_trigger language plpgsql as $$
declare r record;
begin
  for r in select * from pg_event_trigger_ddl_commands() loop
    insert into ddl_log (cmd, obj) values (r.command_tag, r.object_identity);
  end loop;
end $$;
create event trigger ddl_audit on ddl_command_end execute function log_ddl();

create table tmp_x (id int);
alter table tmp_x add column v text;
create index on tmp_x (v);
select cmd, obj from ddl_log order by id;
```

| cmd          | obj                |
|--------------|--------------------|
| CREATE TABLE | public.tmp_x       |
| ALTER TABLE  | public.tmp_x       |
| CREATE INDEX | public.tmp_x_v_idx |

Enforce policy by raising an exception:

```sql
create function block_drop() returns event_trigger language plpgsql as $$
begin raise exception 'DROP is disabled by policy'; end $$;
create event trigger no_drop on sql_drop execute function block_drop();

drop table tmp_x;
-- ERROR:  DROP is disabled by policy
```

Uses: DDL audit logs, blocking dangerous commands in production, automatically granting privileges on new tables, notifying tooling about schema changes, detecting table rewrites (`table_rewrite` + `pg_event_trigger_table_rewrite_reason()`), and `login` triggers (PostgreSQL 17+, unverified locally) for per-connection setup. Be careful: a buggy event trigger can block all DDL; drop it as a superuser (`drop event trigger name`) or connect in single-user mode to recover. Managed services may restrict them.

## 15. When to Put Logic in the Database

There is no universal answer; use this guide.

**Put it in the database when:**

- It is a **data integrity rule** that must hold for every writer: constraints, `CHECK`, unique and exclusion constraints, foreign keys, small validation triggers.
- It must be **atomic with the data change**: audit rows, derived totals, outbox rows inserted in the same transaction.
- It is **set-based data work** that is far cheaper next to the data: reporting views, materialized views, bulk transformations, batch archival procedures.
- **Several applications or languages** share the database (a Node API, a Python worker, BI tools) and rules must not be duplicated.
- You need **security boundaries**: views and `SECURITY DEFINER` functions, row-level security.
- Reducing **round trips**: a single function call replaces 5 sequential queries from a distant app server (`place_order` above).

**Keep it in the application when:**

- It is **business logic that changes often**, needs unit tests, feature flags, code review tooling, gradual rollouts, observability and debugging; app code has better tooling than PL/pgSQL.
- It calls **external services** (email, payments): never inside a transaction or trigger.
- It needs libraries, complex algorithms or machine learning.
- The team lacks PL/pgSQL expertise: hidden trigger logic that surprises developers causes outages.
- You want to **scale horizontally**: application servers scale out easily, while the primary database is a single write node; CPU-heavy logic in the database steals capacity from queries.
- Portability matters (PL/pgSQL is PostgreSQL-specific).

Practical middle path for full-stack teams:

1. Constraints, indexes, `created_at`/`updated_at` triggers, audit triggers and RLS: in the database.
2. Request orchestration, validation messages, permissions, external calls: in the application.
3. A few well-tested functions for hot, multi-statement transactional operations (such as order placement), called from the API.
4. Put **all** DDL (including functions, triggers, views) in version-controlled migrations, with tests (pgTAP, or app-level integration tests against a real database), and document triggers in the schema docs.
5. Avoid trigger chains (trigger A updates table B whose trigger updates table C): they are hard to reason about and to debug.
6. Measure: if a function or trigger shows up in `pg_stat_statements` or `auto_explain` (note 10) with `track_functions = 'pl'`, optimize it like any query.

## Quick Cheat Sheet

| Object | Create | Notes |
|--------|--------|-------|
| View | `create view v as select ...` | no storage, inlined by planner; `select *` expanded at creation |
| Updatable view | simple single-table view | add `with check option`; otherwise `INSTEAD OF` trigger |
| View security | `with (security_invoker = true)` (PG 15+) | default views run as the owner |
| Materialized view | `create materialized view mv as ...` | `refresh materialized view [concurrently] mv`; concurrent needs a unique index |
| SQL function | `create function f(a int) returns int language sql stable as $$ ... $$` | inlinable |
| PL/pgSQL function | `language plpgsql` with `declare ... begin ... end` | `if/elsif`, `loop/for/while`, `return query`, `execute format(...)` |
| Procedure | `create procedure p() ...; call p();` | can `COMMIT`/`ROLLBACK` inside |
| Volatility | `immutable` / `stable` / `volatile` | `immutable` needed for index expressions |
| Exception | `exception when unique_violation then ...` | subtransaction per block |
| Trigger function | `returns trigger`; use `NEW`, `OLD`, `TG_OP` | BEFORE row: return `NEW`; AFTER: `NULL` |
| Skip no-op updates | `when (old.* is distinct from new.*)` | cuts audit noise |
| Bulk trigger | `referencing new table as t for each statement` | one call per statement |
| SECURITY DEFINER | `security definer set search_path = pg_catalog, public` | revoke from `PUBLIC`, grant to specific roles |
| Messaging | `listen ch;` / `pg_notify('ch', payload)` | delivered on commit, at most once, payload under 8000 bytes |
| Event trigger | `create event trigger t on ddl_command_end execute function f()` | `pg_event_trigger_ddl_commands()` |
| Inspect | `\df`, `\dv`, `\dm`, `\d+ table` (triggers), `pg_get_functiondef(oid)`, `pg_trigger` | |

## Practice Questions

**Question 1.** Why did a `SELECT *` view not show a column added later to the base table, and how do you fix it?

<details>
<summary>Answer</summary>

PostgreSQL expands `*` into the list of columns **when the view is created** and stores that list. A later `ALTER TABLE ... ADD COLUMN phone` does not change the view (in my test, selecting from the view `bad` showed no `phone`). Recreate it with `create or replace view` (it may append new columns at the end but not reorder or drop existing ones), or list columns explicitly in the definition and update them deliberately.

</details>

**Question 2.** What does `WITH CHECK OPTION` do on `paid_orders`, and what error did inserting a `pending` order through the view produce?

<details>
<summary>Answer</summary>

It makes inserts and updates through the view fail if the resulting row would not satisfy the view's `WHERE` clause (here `status = 'paid'`). Otherwise you could insert a row that immediately vanishes from the view. The test returned `ERROR: new row violates check option for view "paid_orders"`. The base-table `UPDATE` of an allowed row (`total + 1`) succeeded.

</details>

**Question 3.** A report on `orders` is slow. When should you choose a materialized view over a plain view, and how do you refresh it without blocking readers?

<details>
<summary>Answer</summary>

Choose a materialized view when the query is expensive (large aggregations) and slightly stale data is acceptable: it stores results, supports indexes, and reads are fast. A plain view recomputes each time. Create a unique index on it and run `REFRESH MATERIALIZED VIEW CONCURRENTLY name`, which builds the new data aside and swaps differences in while readers continue to see the old rows (plain `REFRESH` locks out readers). Schedule it with `pg_cron` or an external job. In the test the view showed stale revenue until the refresh updated June from 25.50 to 525.50.

</details>

**Question 4.** What is the difference between a function and a procedure in PostgreSQL, and when do you need a procedure?

<details>
<summary>Answer</summary>

Functions are invoked inside queries (`select f(x)`), return values, and always run within the caller's transaction (no `COMMIT`/`ROLLBACK` inside). Procedures are invoked with `CALL`, return no value (only `OUT`/`INOUT` parameters), and can control transactions: commit after each batch. Use a procedure for long maintenance or archival jobs that should commit in chunks to avoid one huge transaction holding locks and bloating tables.

</details>

**Question 5.** Why are `IMMUTABLE`, `STABLE` and `VOLATILE` important, and what happens if you mislabel a function?

<details>
<summary>Answer</summary>

They tell the planner what it may assume. `IMMUTABLE` functions can be constant-folded, inlined and used in index expressions; `STABLE` ones give one result per statement and can drive index scans; `VOLATILE` ones are re-evaluated for every row and block some optimizations. Labeling a function `IMMUTABLE` that reads a table or depends on time zone or settings can cause stale or wrong results from indexes and cached plans, and corrupt expression indexes. Choose the strictest label that is truthful.

</details>

**Question 6.** Write a trigger that sets `updated_at = now()` on every update, and explain `BEFORE` vs `AFTER` here.

<details>
<summary>Answer</summary>

```sql
create function set_updated_at() returns trigger language plpgsql as $$
begin new.updated_at := now(); return new; end $$;
create trigger docs_upd before update on docs for each row execute function set_updated_at();
```

It must be `BEFORE` because it modifies the row being written (`NEW`) and returns it; in an `AFTER` trigger the row is already stored and changes to `NEW` are ignored. Note `now()` is the transaction start time, so several updates in one transaction get the same timestamp (use `clock_timestamp()` if needed).

</details>

**Question 7.** Why must a `SECURITY DEFINER` function set `search_path`, and what else should you configure?

<details>
<summary>Answer</summary>

The function runs with the owner's privileges, but unqualified names resolve through the **caller's** `search_path`. An attacker could create a function or table with the same name in a schema earlier in their path and trick the function into running it with elevated rights. Fix: `set search_path = pg_catalog, public` on the function (and schema-qualify objects). Also `revoke execute on function ... from public` then grant only to the intended roles, keep the function small and validated, avoid dynamic SQL built by concatenation, and prefer a low-privilege owner role.

</details>

**Question 8.** Your trigger calls `pg_notify` and a rolled-back transaction updated an order. Does the listener receive anything? Is NOTIFY reliable enough to drive order fulfillment on its own?

<details>
<summary>Answer</summary>

No. Notifications are queued with the transaction and delivered only at commit; in my test the committed update produced a notification and the rolled-back one produced nothing. But NOTIFY is at-most-once and not persisted: a disconnected listener misses messages, payloads are limited to 8000 bytes, and transaction-pooled connections cannot listen. Use it as a wake-up signal on top of a durable table (jobs or outbox) that the worker also polls periodically.

</details>

**Question 9.** What does `refresh_order_total` (an AFTER trigger on `order_items`) cost, and what are two alternatives?

<details>
<summary>Answer</summary>

Every insert, update or delete of an item runs an extra aggregate query and an `UPDATE` on `orders`, which takes the order row lock, so concurrent writers to the same order serialize, and bulk loads fire it per row (use a statement-level trigger with transition tables, or recompute after the load). Alternatives: compute `total` in the application inside the same transaction when creating the order; avoid storing it at all and use a view or query (`sum(quantity * unit_price)`) with an index on `order_items(order_id)`; or a materialized view for reporting. Reconcile with a periodic check query (note 08).

</details>

**Question 10.** Give three criteria for deciding whether new business logic belongs in a PL/pgSQL function or in your Node.js service.

<details>
<summary>Answer</summary>

Database: (1) the rule is a data-integrity invariant that every writer must obey, or must be atomic with the data change (audit, outbox); (2) it is set-based work or a multi-statement transaction that benefits from fewer round trips. Application: (3) it changes frequently, needs unit tests, observability and feature flags, calls external services, or needs libraries. Also consider team skills, debuggability (hidden triggers surprise people), scaling (the primary database does not scale horizontally like app servers) and portability. A common compromise is constraints and audit triggers in the database, orchestration in the app, plus a few tested functions for hot transactional operations.

</details>
