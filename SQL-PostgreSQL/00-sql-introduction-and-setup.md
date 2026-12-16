# SQL and PostgreSQL: Introduction and Setup

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is a Database, and What Is SQL?](#1-what-is-a-database-and-what-is-sql)
2. [Relational Databases and Core Vocabulary](#2-relational-databases-and-core-vocabulary)
3. [PostgreSQL vs MySQL vs SQLite](#3-postgresql-vs-mysql-vs-sqlite)
4. [Installing PostgreSQL](#4-installing-postgresql)
5. [Connecting with psql and Its Meta-Commands](#5-connecting-with-psql-and-its-meta-commands)
6. [Creating Databases, Roles, and Passwords](#6-creating-databases-roles-and-passwords)
7. [The Sample Schema Used Throughout This Series](#7-the-sample-schema-used-throughout-this-series)
8. [The Full Seed Script](#8-the-full-seed-script)
9. [Exploring the Data and Running Scripts](#9-exploring-the-data-and-running-scripts)
10. [How SQL Is Organized and Executed](#10-how-sql-is-organized-and-executed)
11. [Connecting from Application Code](#11-connecting-from-application-code)
12. [Quick Cheat Sheet](#quick-cheat-sheet)
13. [Practice Questions](#practice-questions)

> Verification note: every query output in this series was produced by running the statements against PostgreSQL 18.4 on macOS (Homebrew) using exactly the seed script in section 8. Anything not run locally is marked "unverified locally".

---

## 1. What Is a Database, and What Is SQL?

A **database** is an organized collection of data that survives restarts, can be queried quickly, and can be shared safely by many users at once. A **database management system (DBMS)** is the software that does this (PostgreSQL, MySQL, SQLite, SQL Server, Oracle).

**SQL (Structured Query Language)** is the standard language for talking to relational databases. You describe *what* you want, and the database engine decides *how* to get it. That is why SQL is called **declarative**.

```sql
-- You say WHAT: "give me the names of all active customers from the USA"
SELECT name FROM customers WHERE country = 'USA' AND is_active;
-- The planner decides HOW: which index to use, in which order to read tables, and so on.
```

SQL statements fall into families:

| Family | Meaning | Examples |
|---|---|---|
| DQL | Query data | `SELECT` |
| DML | Change data | `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| DDL | Define structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DCL | Permissions | `GRANT`, `REVOKE` |
| TCL | Transactions | `BEGIN`, `COMMIT`, `ROLLBACK` |

Why a full-stack developer cares:

- Almost every backend (Node, Django, Rails, Spring) ends in a SQL database.
- ORMs (Prisma, Sequelize, SQLAlchemy, TypeORM) generate SQL for you. When something is slow or wrong, you debug at the SQL level.
- Doing aggregation, filtering, and joining inside the database is usually far faster than pulling rows into your app and looping.

---

## 2. Relational Databases and Core Vocabulary

A **relational database** stores data in **tables** (formally *relations*). Tables are linked by **keys**.

| Term | Meaning | Example in our schema |
|---|---|---|
| Table | A set of rows with the same columns | `customers` |
| Row (tuple, record) | One entity | Alice Johnson |
| Column (attribute, field) | One property with a data type | `email` |
| Primary key (PK) | Column(s) that uniquely identify a row | `customers.id` |
| Foreign key (FK) | Column that references another table's key | `orders.customer_id -> customers.id` |
| Index | Auxiliary structure that speeds lookups | `idx_orders_customer_id` |
| Schema | A namespace of tables inside a database | `public` |
| Query | A request for data | `SELECT ...` |
| Transaction | A group of statements that succeed or fail together | `BEGIN ... COMMIT` |

### ACID in one minute

Relational databases promise **ACID** transactions:

- **Atomicity**: all statements in a transaction apply, or none do.
- **Consistency**: constraints (PK, FK, CHECK) are never violated by committed data.
- **Isolation**: concurrent transactions do not see each other's half-finished work.
- **Durability**: once committed, data survives a crash.

```sql
BEGIN;
UPDATE products SET stock = stock - 1 WHERE id = 1;
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES (3, 1, 1, 1200.00);
COMMIT;   -- or ROLLBACK; to undo both
```

### Relationships

- **One-to-many**: one customer has many orders (`orders.customer_id`).
- **Many-to-many**: orders contain many products and products appear in many orders. A **junction table** (`order_items`) resolves this.
- **Self-reference**: `customers.referred_by` points to another row in `customers`.

### Common mistake

Treating a database like a spreadsheet: duplicating customer names into every order row. Store each fact once (normalization) and join when reading.

---

## 3. PostgreSQL vs MySQL vs SQLite

| Feature | PostgreSQL | MySQL (InnoDB) | SQLite |
|---|---|---|---|
| Architecture | Client/server | Client/server | Embedded, one file, no server |
| Best for | Complex queries, correctness, extensibility | Web apps, simple read-heavy workloads | Mobile, tests, local tools, small sites |
| Standards compliance | Very high | Moderate | Moderate |
| Window functions, CTEs | Full support | Supported since 8.0 | Supported since 3.25 |
| `RETURNING` | Yes | No (MariaDB has it) | Yes (3.35+) |
| Rich types: `jsonb`, arrays, ranges, `uuid`, `inet` | Yes | JSON only, limited | Dynamic typing, few real types |
| Transactional DDL | Yes (`ALTER` is rollback-able) | No (implicit commit) | Yes |
| Extensions | PostGIS, pg_trgm, pgvector, TimescaleDB | Few | Loadable extensions |
| Concurrency | MVCC, strong | MVCC | One writer at a time |
| Case sensitivity of strings | Case sensitive by default | Case-insensitive by default collation | Case sensitive for `=` by default |

Practical advice:

- Pick **PostgreSQL** as the default for new full-stack projects. It handles JSON, full-text search, geospatial data, and heavy analytics in one engine.
- Use **SQLite** for prototypes, unit tests, and edge/desktop apps.
- Use **MySQL** when your host or existing stack demands it. Most SQL in this series works there with small changes, but `RETURNING`, `FILTER`, `ILIKE`, `LATERAL`, and `GENERATED ... AS IDENTITY` are PostgreSQL-flavored.

---

## 4. Installing PostgreSQL

### macOS (Homebrew)

```bash
brew install postgresql@18
brew services start postgresql@18      # start in background, and at login
# Homebrew formulae are keg-only: add the binaries to PATH
echo 'export PATH="/opt/homebrew/opt/postgresql@18/bin:$PATH"' >> ~/.zshrc
psql --version
```

Alternative on macOS: Postgres.app (a graphical, self-contained server).

### Linux (Debian/Ubuntu)

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl enable --now postgresql
sudo -u postgres psql          # open psql as the "postgres" superuser
```

For the newest major version, use the official PGDG apt repository (see postgresql.org/download). Unverified locally (macOS machine).

### Docker (works everywhere, nothing installed on the host)

```bash
docker run --name pg-learn \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=shop \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql \
  -d postgres:18

docker exec -it pg-learn psql -U postgres -d shop
```

Notes:

- `-v pgdata:...` keeps data in a named volume so it survives container removal. (Older images used `/var/lib/postgresql/data`; PostgreSQL 18 images changed the layout, so check the image documentation if you pin another version.) Docker commands are unverified locally.
- `POSTGRES_DB` creates the database on first start.

A `docker-compose.yml` that most full-stack projects use:

```yaml
services:
  db:
    image: postgres:18
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: shop
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql"]
volumes:
  pgdata:
```

### A throwaway local cluster (no service, no Docker)

This is how the examples in this series were verified: a private cluster on a custom port and socket directory.

```bash
initdb -D ./pg_scratch -A trust
pg_ctl -D ./pg_scratch -o "-p 54401 -k /tmp/pgsock" -l ./pg.log start
psql -h /tmp/pgsock -p 54401 -d postgres
pg_ctl -D ./pg_scratch stop          # then delete the directory
```

If startup fails with "postmaster became multithreaded during startup" on macOS, set `export LC_ALL=en_US.UTF-8` first (this really happened while preparing these notes).

---

## 5. Connecting with psql and Its Meta-Commands

`psql` is PostgreSQL's interactive terminal. Connection forms:

```bash
psql -h localhost -p 5432 -U app -d shop        # explicit parts
psql "postgresql://app:secret@localhost:5432/shop"   # connection URI (what your app uses)
psql shop                                       # local socket, current OS user
```

Inside psql, SQL ends with `;`. Lines starting with a backslash are **meta-commands** handled by psql itself (not SQL):

| Command | What it does |
|---|---|
| `\?` | Help for meta-commands |
| `\h SELECT` | Syntax help for a SQL command |
| `\l` | List databases |
| `\c shop` | Connect to database `shop` |
| `\dt` | List tables (`\dt *.*` includes all schemas) |
| `\d customers` | Describe a table: columns, indexes, FKs |
| `\d+ customers` | Same with storage and description details |
| `\di` | List indexes |
| `\dn` | List schemas |
| `\du` | List roles |
| `\df` | List functions |
| `\x` | Toggle expanded (vertical) output |
| `\timing` | Show execution time for each query |
| `\i file.sql` | Run a script file |
| `\copy` | Client-side bulk import/export (CSV) |
| `\set`, `\echo` | Variables and messages |
| `\e` | Edit the current query in `$EDITOR` |
| `\q` | Quit |

Real output from our database:

```sql
\conninfo
```

```text
        Connection Information
      Parameter       |     Value     
----------------------+---------------
 Database             | shop
 Client User          | suryamm
 Socket Directory     | /tmp/pgsock_a
 Server Port          | 54401
 ...
```

Useful settings in `~/.psqlrc`:

```text
\set QUIET 1
\pset null '(null)'
\timing on
\x auto
\set QUIET 0
```

`\pset null '(null)'` makes NULLs visible, which is very helpful while learning NULL logic.

### Common mistakes

- Forgetting the trailing `;` and wondering why psql shows `shop-#` (continuation prompt). Type `;` or press Ctrl-C to cancel.
- Using double quotes for strings. In SQL, **single quotes are strings** (`'USA'`); **double quotes are identifiers** (`"Order"`).
- Running `\dt` and seeing nothing: you are connected to the wrong database or schema.

---

## 6. Creating Databases, Roles, and Passwords

```sql
-- Create a login role for your application (not a superuser!)
CREATE ROLE app LOGIN PASSWORD 'change-me';

-- Create a database owned by that role
CREATE DATABASE shop OWNER app;

-- See all databases
SELECT datname FROM pg_database WHERE NOT datistemplate;
```

From the shell you can use wrappers:

```bash
createdb shop
dropdb shop
```

Real-world roles pattern:

```sql
CREATE ROLE app_readonly NOLOGIN;
GRANT CONNECT ON DATABASE shop TO app_readonly;
GRANT USAGE ON SCHEMA public TO app_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_readonly;
-- Make future tables readable too
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO app_readonly;

CREATE ROLE reporting LOGIN PASSWORD 'change-me' IN ROLE app_readonly;
```

Full-stack tips:

- Your web app should connect with a least-privilege role, never `postgres`.
- Keep the connection string in an environment variable (`DATABASE_URL`), never in source control.
- `DROP DATABASE` cannot run while others are connected, and it is irreversible. Never run it against production by accident: check `SELECT current_database();` first.

---

## 7. The Sample Schema Used Throughout This Series

A small online shop with four tables.

```text
customers ──< orders ──< order_items >── products
    └── referred_by (self reference to customers.id)
```

| Table | Purpose | Key columns |
|---|---|---|
| `customers` | People who buy | `id`, `name`, `email`, `country` (nullable), `referred_by` (self FK), `is_active`, `created_at` |
| `products` | Things for sale | `id`, `name`, `category`, `price`, `stock` |
| `orders` | One purchase by one customer | `id`, `customer_id`, `status`, `ordered_at` |
| `order_items` | Lines of an order (junction table) | `id`, `order_id`, `product_id`, `quantity`, `unit_price` |

Design choices worth noticing:

- `GENERATED ALWAYS AS IDENTITY` is the modern, standard-compliant auto-increment (preferred over `serial`).
- `unit_price` is copied into `order_items` so historical orders keep their price even if `products.price` changes later. This is a standard e-commerce design.
- Order totals are **not stored**. We compute them with `SUM(quantity * unit_price)`, which avoids totals drifting out of sync.
- `customers.country` is nullable on purpose (George has none), so we can study NULL behavior.
- Customer 8 (Hannah) has a pending order and Customer 7 (George) has no orders at all, so joins have interesting edge cases.
- Product 7 (Desk Lamp) has `stock = 0`.
- Timestamps are `timestamptz` (timestamp with time zone), the recommended type for moments in time.

---

## 8. The Full Seed Script

Save this as `seed.sql`. It is safe to re-run: it drops the tables first.

```sql
DROP TABLE IF EXISTS order_items, orders, products, customers CASCADE;

CREATE TABLE customers (
    id           integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name         text        NOT NULL,
    email        text        NOT NULL UNIQUE,
    country      text,
    referred_by  integer     REFERENCES customers(id),
    is_active    boolean     NOT NULL DEFAULT true,
    created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE products (
    id        integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name      text           NOT NULL,
    category  text           NOT NULL,
    price     numeric(10,2)  NOT NULL CHECK (price >= 0),
    stock     integer        NOT NULL DEFAULT 0 CHECK (stock >= 0)
);

CREATE TABLE orders (
    id           integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id  integer     NOT NULL REFERENCES customers(id),
    status       text        NOT NULL DEFAULT 'pending'
                 CHECK (status IN ('pending','paid','shipped','delivered','cancelled')),
    ordered_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE order_items (
    id          integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id    integer       NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id  integer       NOT NULL REFERENCES products(id),
    quantity    integer       NOT NULL CHECK (quantity > 0),
    unit_price  numeric(10,2) NOT NULL
);

CREATE INDEX idx_orders_customer_id    ON orders(customer_id);
CREATE INDEX idx_order_items_order_id  ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);

INSERT INTO customers (name, email, country, referred_by, is_active, created_at) VALUES
 ('Alice Johnson', 'alice@example.com', 'USA',     NULL, true,  '2025-01-05 09:00+00'),
 ('Bob Smith',     'bob@example.com',   'USA',     1,    true,  '2025-01-20 10:30+00'),
 ('Charlie Brown', 'charlie@example.com','UK',     1,    true,  '2025-02-11 14:15+00'),
 ('Diana Prince',  'diana@example.com', 'Canada',  2,    true,  '2025-03-02 08:45+00'),
 ('Ethan Hunt',    'ethan@example.com', 'USA',     3,    false, '2025-03-18 17:20+00'),
 ('Fiona Gallagher','fiona@example.com','Ireland', 3,    true,  '2025-04-07 11:00+00'),
 ('George Miller', 'george@example.com', NULL,     NULL, true,  '2025-05-01 13:10+00'),
 ('Hannah Lee',    'hannah@example.com','Canada',  4,    true,  '2025-06-15 16:40+00');

INSERT INTO products (name, category, price, stock) VALUES
 ('Laptop',          'electronics', 1200.00, 15),
 ('Smartphone',      'electronics',  800.00, 40),
 ('Headphones',      'electronics',  150.00, 100),
 ('Keyboard',        'accessories',   75.50, 60),
 ('Mouse',           'accessories',   25.00, 200),
 ('USB-C Cable',     'accessories',    9.99, 500),
 ('Desk Lamp',       'home',          35.00, 0),
 ('Office Chair',    'home',         220.00, 12),
 ('Notebook',        'stationery',     4.50, 300),
 ('Standing Desk',   'home',         450.00, 5);

INSERT INTO orders (customer_id, status, ordered_at) VALUES
 (1, 'delivered', '2025-02-01 10:00+00'),
 (1, 'delivered', '2025-03-15 12:30+00'),
 (1, 'paid',      '2025-06-20 09:15+00'),
 (2, 'delivered', '2025-02-10 15:00+00'),
 (2, 'cancelled', '2025-04-05 18:45+00'),
 (3, 'shipped',   '2025-03-01 11:11+00'),
 (3, 'delivered', '2025-05-12 14:00+00'),
 (4, 'paid',      '2025-04-20 10:10+00'),
 (4, 'pending',   '2025-07-02 09:00+00'),
 (5, 'delivered', '2025-04-01 20:00+00'),
 (6, 'shipped',   '2025-05-25 13:30+00'),
 (8, 'pending',   '2025-07-10 08:00+00');

INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
 (1, 1, 1, 1200.00), (1, 5, 2, 25.00),
 (2, 3, 1, 150.00),  (2, 6, 3, 9.99),
 (3, 2, 1, 800.00),
 (4, 4, 1, 75.50),   (4, 5, 1, 25.00), (4, 9, 5, 4.50),
 (5, 8, 1, 220.00),
 (6, 3, 2, 150.00),  (6, 6, 2, 9.99),
 (7, 10, 1, 450.00), (7, 7, 2, 35.00),
 (8, 2, 1, 800.00),  (8, 3, 1, 150.00),
 (9, 9, 10, 4.50),
 (10, 1, 1, 1200.00),(10, 4, 1, 75.50),
 (11, 8, 2, 220.00), (11, 5, 1, 25.00),
 (12, 6, 4, 9.99),   (12, 9, 2, 4.50);
```

Run it:

```bash
createdb shop
psql -d shop -v ON_ERROR_STOP=1 -f seed.sql
```

Expected tail of the output (verified):

```text
CREATE INDEX
INSERT 0 8
INSERT 0 10
INSERT 0 12
INSERT 0 22
```

### The data at a glance

`customers`

| id | name | country | referred_by | is_active |
|---|---|---|---|---|
| 1 | Alice Johnson | USA | NULL | true |
| 2 | Bob Smith | USA | 1 | true |
| 3 | Charlie Brown | UK | 1 | true |
| 4 | Diana Prince | Canada | 2 | true |
| 5 | Ethan Hunt | USA | 3 | false |
| 6 | Fiona Gallagher | Ireland | 3 | true |
| 7 | George Miller | NULL | NULL | true |
| 8 | Hannah Lee | Canada | 4 | true |

`products`

| id | name | category | price | stock |
|---|---|---|---|---|
| 1 | Laptop | electronics | 1200.00 | 15 |
| 2 | Smartphone | electronics | 800.00 | 40 |
| 3 | Headphones | electronics | 150.00 | 100 |
| 4 | Keyboard | accessories | 75.50 | 60 |
| 5 | Mouse | accessories | 25.00 | 200 |
| 6 | USB-C Cable | accessories | 9.99 | 500 |
| 7 | Desk Lamp | home | 35.00 | 0 |
| 8 | Office Chair | home | 220.00 | 12 |
| 9 | Notebook | stationery | 4.50 | 300 |
| 10 | Standing Desk | home | 450.00 | 5 |

`orders` (12 rows): customer 1 has orders 1-3, customer 2 has 4-5, customer 3 has 6-7, customer 4 has 8-9, customer 5 has 10, customer 6 has 11, customer 8 has 12. Customer 7 has none. Statuses are spread over `pending`, `paid`, `shipped`, `delivered`, `cancelled`.

`order_items` has 22 rows linking those orders to products.

---

## 9. Exploring the Data and Running Scripts

Your first queries:

```sql
SELECT count(*) AS customers FROM customers;
SELECT id, name, country FROM customers LIMIT 3;
```

Verified output:

| id | name | country |
|---|---|---|
| 1 | Alice Johnson | USA |
| 2 | Bob Smith | USA |
| 3 | Charlie Brown | UK |

Inspect a table definition in psql:

```text
shop=# \d customers
                                   Table "public.customers"
   Column    |           Type           | Collation | Nullable |           Default            
-------------+--------------------------+-----------+----------+------------------------------
 id          | integer                  |           | not null | generated always as identity
 name        | text                     |           | not null | 
 email       | text                     |           | not null | 
 country     | text                     |           |          | 
 referred_by | integer                  |           |          | 
 is_active   | boolean                  |           | not null | true
 created_at  | timestamp with time zone |           | not null | now()
Indexes:
    "customers_pkey" PRIMARY KEY, btree (id)
    "customers_email_key" UNIQUE CONSTRAINT, btree (email)
Foreign-key constraints:
    "customers_referred_by_fkey" FOREIGN KEY (referred_by) REFERENCES customers(id)
```

Other ways to run SQL from the shell:

```bash
psql -d shop -c "SELECT count(*) FROM orders"      # one statement
psql -d shop -f queries.sql                          # a file
psql -d shop -At -c "SELECT email FROM customers"    # -A unaligned, -t tuples only: script friendly
psql -d shop --csv -c "SELECT * FROM products" > products.csv
```

Resetting your practice database at any time: re-run `seed.sql`.

---

## 10. How SQL Is Organized and Executed

### Anatomy of a query

```sql
SELECT   country, count(*) AS n    -- 5. choose output columns
FROM     customers                 -- 1. pick the source rows
WHERE    is_active                 -- 2. filter rows
GROUP BY country                   -- 3. make groups
HAVING   count(*) > 1              -- 4. filter groups
ORDER BY n DESC                    -- 6. sort
LIMIT    5;                        -- 7. cut
```

The **logical execution order** is `FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT`. This single idea explains many beginner errors: you cannot use a `SELECT` alias inside `WHERE`, because `WHERE` runs earlier.

### Syntax conventions

- Keywords are case-insensitive. Unquoted identifiers are folded to **lowercase**. A table created as `"Order"` must always be quoted; avoid that.
- Use `snake_case` names. Avoid reserved words as names (`user`, `order`, `group`).
- Comments: `-- single line` and `/* block */`.
- Statements end with `;`.
- Strings use single quotes; escape a quote by doubling it: `'O''Brien'`.

### Seeing what the database will do

```sql
EXPLAIN SELECT * FROM orders WHERE customer_id = 1;
```

`EXPLAIN` shows the plan without running it. `EXPLAIN ANALYZE` runs it and shows real timings (careful with `INSERT/UPDATE/DELETE`: they really execute, so wrap in a transaction and `ROLLBACK`). With only a dozen rows PostgreSQL will usually choose a sequential scan; that is correct and not a problem.

### Transactions in psql

By default psql runs in **autocommit** mode: each statement commits immediately. Use `BEGIN` to group statements:

```sql
BEGIN;
DELETE FROM order_items WHERE order_id = 5;
-- oops, wrong order
ROLLBACK;
```

---

## 11. Connecting from Application Code

The URI format is the same everywhere:

```text
postgresql://USER:PASSWORD@HOST:PORT/DATABASE?sslmode=require
```

Node.js with `pg` (unverified locally):

```js
import pg from "pg";
const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

// ALWAYS use parameters: never build SQL by string concatenation
const { rows } = await pool.query(
  "SELECT id, name FROM customers WHERE country = $1 AND is_active = $2",
  ["USA", true]
);
```

Python with `psycopg` (unverified locally):

```python
import psycopg
with psycopg.connect("postgresql://app:secret@localhost/shop") as conn:
    rows = conn.execute("SELECT id, name FROM customers WHERE country = %s", ("USA",)).fetchall()
```

Rules to live by:

1. **Parameterize every value** (`$1`, `%s`). String-concatenated SQL is how SQL injection happens.
2. **Use a connection pool.** Opening a connection costs a process fork on the server; typical web apps use pools of 5-20 connections, or a pooler like PgBouncer.
3. Return only the columns you need; avoid `SELECT *` in application code.
4. Keep schema changes in **migration files** (Prisma Migrate, Flyway, Alembic, Knex) committed to git, not in ad hoc console commands.

---

## Quick Cheat Sheet

| Task | Command |
|---|---|
| Install (macOS) | `brew install postgresql@18 && brew services start postgresql@18` |
| Docker server | `docker run -e POSTGRES_PASSWORD=secret -p 5432:5432 -d postgres:18` |
| Connect | `psql "postgresql://user:pw@host:5432/db"` |
| List DBs / tables | `\l`, `\dt` |
| Describe table | `\d tablename` |
| Expanded output | `\x` |
| Run a file | `\i seed.sql` or `psql -f seed.sql` |
| Time queries | `\timing` |
| Quit | `\q` |
| Create DB | `CREATE DATABASE shop;` |
| Create role | `CREATE ROLE app LOGIN PASSWORD '...';` |
| Strings vs names | `'string'` vs `"identifier"` |
| Logical order | FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT |
| Plan a query | `EXPLAIN [ANALYZE] SELECT ...` |

Our schema: `customers(id, name, email, country, referred_by, is_active, created_at)`, `products(id, name, category, price, stock)`, `orders(id, customer_id, status, ordered_at)`, `order_items(id, order_id, product_id, quantity, unit_price)`.

---

## Practice Questions

**1. What is the difference between SQL and PostgreSQL?**

<details>
<summary>Answer</summary>

SQL is the language (a standard). PostgreSQL is one database system that implements it, plus its own extensions such as `RETURNING`, `ILIKE`, arrays, and `jsonb`. MySQL, SQLite, and SQL Server are other implementations with their own dialects.

</details>

**2. What do the letters of ACID stand for, and which one guarantees that a committed order is not lost when the server crashes?**

<details>
<summary>Answer</summary>

Atomicity, Consistency, Isolation, Durability. Durability guarantees committed data survives a crash (PostgreSQL does this with its write-ahead log).

</details>

**3. Why is `order_items` called a junction table?**

<details>
<summary>Answer</summary>

Orders and products have a many-to-many relationship (an order has many products, a product is in many orders). A relational table cannot store a list in one cell cleanly, so `order_items` stores one row per (order, product) pair, with `order_id` and `product_id` as foreign keys, and holds relationship data such as `quantity` and `unit_price`.

</details>

**4. You typed `SELECT * FROM customers` in psql and the prompt changed to `shop-#`. What happened?**

<details>
<summary>Answer</summary>

You forgot the terminating semicolon, so psql is waiting for more input (the `-#` prompt means "continuation"). Type `;` and press Enter to run it, or press Ctrl-C to discard the buffer.

</details>

**5. What is the difference between `'USA'` and `"USA"` in PostgreSQL?**

<details>
<summary>Answer</summary>

Single quotes make a string literal. Double quotes make a case-sensitive identifier (a table or column name). `SELECT * FROM customers WHERE country = "USA"` fails with `column "USA" does not exist`.

</details>

**6. Write the psql commands to (a) list tables, (b) show the structure of `orders`, (c) turn on query timing.**

<details>
<summary>Answer</summary>

```text
\dt
\d orders
\timing
```

</details>

**7. Why does our schema not store an order total column in `orders`?**

<details>
<summary>Answer</summary>

A stored total can drift out of sync with the line items (someone updates an item and forgets the total). Deriving it with `SUM(quantity * unit_price)` over `order_items` keeps a single source of truth. If performance demands it, you can add a generated or trigger-maintained summary later.

</details>

**8. Why does `order_items` have its own `unit_price` when `products.price` exists?**

<details>
<summary>Answer</summary>

Prices change. Copying the price at purchase time preserves the historical amount the customer actually paid, so old orders do not change when the catalog price is updated.

</details>

**9. Why should application code use `$1`-style parameters instead of building SQL strings?**

<details>
<summary>Answer</summary>

Parameters send values separately from the SQL text, so user input can never be interpreted as SQL. That prevents SQL injection, and it also lets the server reuse the parsed statement.

</details>

**10. Write the query that returns how many customers exist, then state the expected result for our seed data.**

<details>
<summary>Answer</summary>

```sql
SELECT count(*) FROM customers;
```

Result: `8`. The seed inserts 8 customers (and 10 products, 12 orders, 22 order items).

</details>
