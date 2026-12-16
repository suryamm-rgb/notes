# Using PostgreSQL from Applications

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How an application talks to PostgreSQL](#1-how-an-application-talks-to-postgresql)
2. [Connection strings](#2-connection-strings)
3. [Why connection pooling matters](#3-why-connection-pooling-matters)
4. [PgBouncer](#4-pgbouncer)
5. [node-postgres (pg)](#5-node-postgres-pg)
6. [Transactions in application code](#6-transactions-in-application-code)
7. [Parameterization and common query patterns](#7-parameterization-and-common-query-patterns)
8. [Prisma](#8-prisma)
9. [Drizzle and Knex](#9-drizzle-and-knex)
10. [Python: psycopg 3 and SQLAlchemy](#10-python-psycopg-3-and-sqlalchemy)
11. [Migration tools](#11-migration-tools)
12. [ORMs versus raw SQL](#12-orms-versus-raw-sql)
13. [The N+1 query problem](#13-the-n1-query-problem)
14. [Testing against a real database](#14-testing-against-a-real-database)
15. [Docker Compose for development](#15-docker-compose-for-development)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. How an application talks to PostgreSQL

Your application never "runs SQL on the database" directly. It uses a **driver** (a library such as `pg` for Node.js or `psycopg` for Python) that speaks PostgreSQL's **wire protocol** over a TCP connection (or a Unix socket):

1. The driver opens a connection and **authenticates** (SCRAM, note 15), optionally over TLS.
2. It sends queries. Each query is either a *simple* query (SQL text with values inlined; this is what `psql` does) or, much better, the *extended* protocol: **Parse** (SQL with `$1, $2` placeholders), **Bind** (the values, sent separately), **Execute**. The separation of SQL and values is what makes parameterized queries injection-proof and allows prepared statements to be reused.
3. The server sends back rows (in text or binary form); the driver converts them into language types (numbers, dates, JSON).
4. The connection stays open and is reused for many queries, because opening one is expensive (TCP, TLS, authentication, a new server process).

On top of the driver sit optional layers, each hiding more SQL: **query builders** (Knex, Drizzle's query API, SQLAlchemy Core) that compose SQL in code, and **ORMs** (Prisma, SQLAlchemy ORM, TypeORM, Django ORM) that map tables to objects. Every layer ends with the same wire protocol. Knowing the SQL beneath is what lets you debug them.

Which pieces did we run for this note? The SQL itself (upserts, queues, serialization failures, connection limits, N+1 call counts, connection URIs through `psql`) was executed on PostgreSQL 18.4. The Node.js, Python, Prisma, PgBouncer and Docker snippets are standard usage patterns shown in the documented style; **no driver, ORM, pooler or container was installed or run locally, so they are unverified locally**. Check the exact API of the library version you install.

---

## 2. Connection strings

A **connection string** tells the driver where and how to connect. Two equivalent forms exist:

```text
# URI form
postgresql://web_app:s3cret@db.example.com:5432/shop?sslmode=verify-full&application_name=checkout-api&connect_timeout=5

# key=value form (libpq style)
host=db.example.com port=5432 dbname=shop user=web_app password=s3cret sslmode=verify-full application_name=checkout-api
```

| Part | Meaning | Notes |
|---|---|---|
| scheme | `postgresql://` or `postgres://` | both accepted by libpq and most drivers |
| user:password | credentials | URL-encode special characters (`@`, `:`, `/`, `#`, `%` in passwords: `p@ss` becomes `p%40ss`) |
| host:port | server | default port 5432; a path like `/var/run/postgresql` means a Unix socket |
| database | after the `/` | defaults to the user name if omitted |
| `sslmode` | TLS policy | `require` at least, `verify-full` in production (note 15) |
| `application_name` | label shown in `pg_stat_activity` and logs | set it to the service name |
| `connect_timeout` | seconds to wait for a connection | always set |
| `options` | server settings for the session, e.g. `-c statement_timeout=30000` | |
| `target_session_attrs` | `read-write`, `read-only`, `prefer-standby` | with several hosts, picks the right node |

We verified the URI forms through `psql`, which uses the same library (libpq) as many drivers:

```bash
psql "postgresql:///shop?host=/tmp/pgsock_c&port=54403&application_name=my-api&connect_timeout=5" \
  -Atc "select current_database(), application_name from pg_stat_activity where pid = pg_backend_pid()"
```

```text
shop|my-api
```

and over TCP with credentials (to a local test role):

```bash
psql "postgres://web_app:change-me@localhost:54403/shop?application_name=web" -Atc "select current_user, inet_client_addr()"
```

```text
web_app|::1
```

`application_name` is worth the thirty seconds: it makes `pg_stat_activity`, logs and `pg_stat_statements` show which service runs which query:

```sql
SELECT set_config('application_name', 'checkout-service', false);
SELECT application_name FROM pg_stat_activity WHERE pid = pg_backend_pid();
```

```text
 application_name 
------------------
 checkout-service
```

Environment variables: libpq (and `psql`, `pg_dump`) read `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`, `PGSSLMODE`. Node's `pg` also reads those if you pass no config. Applications usually read a single `DATABASE_URL` from the environment (the twelve-factor convention) and hand it to the driver or ORM.

Common mistakes:

- Hard-coding the string, or committing `.env` (note 15). Keep the secret outside the repository.
- Unescaped special characters in the password, which break the URI. Encode them, or use the key-value form.
- No `connect_timeout`/`statement_timeout`, so a network blip hangs requests forever.
- Different services using the same role and no `application_name`, so you cannot tell who is slow.
- Pointing the app at the primary's IP instead of a stable name or proxy, so failover (note 16) requires a redeploy.

---

## 3. Why connection pooling matters

Every PostgreSQL connection is an operating system process that uses memory (a few MB at least) and a slot out of `max_connections`. Opening one costs a TCP handshake, a TLS handshake and authentication: typically 20 to 100 ms or more across a network. Two problems follow:

1. **Opening a connection per request** makes every request slow and floods the server with connection churn.
2. **Too many open connections**: 50 application instances with a pool of 20 each is 1,000 connections. Beyond a few hundred, PostgreSQL slows down because of contention, even if most connections are idle.

A **pool** keeps a set of open connections and lends one to a piece of code for the duration of a query or transaction, then takes it back. The two levels of pooling:

- **In-process pool** inside the application (the `pg` `Pool`, SQLAlchemy's engine pool, Prisma's built-in pool, HikariCP in Java). Cheap and always present. Sized per instance.
- **External pooler** (PgBouncer, Pgpool-II, or the pooler a cloud provider offers) that sits between all application instances and PostgreSQL and multiplexes thousands of client connections onto a few dozen server connections. Needed when you have many instances (serverless functions, autoscaled containers) or many small services.

What happens at the limit? We set a connection limit of 1 on a role and opened two sessions:

```sql
ALTER ROLE web_app CONNECTION LIMIT 1;
-- session 1 holds a connection (select pg_sleep(3));
-- session 2 tries to connect:
```

```text
psql: error: connection to server on socket "/tmp/pgsock_c/.s.PGSQL.54403" failed: FATAL:  too many connections for role "web_app"
```

That is what your users see when the pool or the instance count outgrows the limit. At the cluster level the message is `FATAL: sorry, too many clients already`.

Sizing rule of thumb: total server connections needed for good throughput is small, about `2 x CPU cores` of the database server for CPU-bound work plus some for waiting on disk. A 16-core server is usually happiest with 30 to 60 active connections. Make `instances x pool_size` stay under `max_connections` minus reserved slots for admins and monitoring. In serverless setups (many short-lived function instances) always put an external pooler or the provider's pooling endpoint in front.

---

## 4. PgBouncer

**PgBouncer** is a lightweight, widely used connection pooler (unverified locally: it was not installed). Clients connect to PgBouncer (default port 6432) as if it were PostgreSQL, and PgBouncer hands them server connections from a small pool.

A minimal `pgbouncer.ini`:

```ini
[databases]
shop = host=127.0.0.1 port=5432 dbname=shop

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction
default_pool_size = 20
max_client_conn = 2000
server_idle_timeout = 600
ignore_startup_parameters = extra_float_digits
```

The three **pool modes** are the key decision:

| Mode | A server connection is held for | Multiplexing | What breaks |
|---|---|---|---|
| `session` | the whole client session | low | nothing; it behaves like a direct connection |
| `transaction` | one transaction | high (the usual choice) | session-level state: `SET` (without `LOCAL`), session advisory locks, `LISTEN/NOTIFY`, `WITH HOLD` cursors, temporary tables, and (in older PgBouncer versions) protocol-level prepared statements |
| `statement` | one statement | highest | multi-statement transactions are impossible |

Transaction mode is what you want for web applications, but you must write code that keeps no state on the connection between transactions:

- Use `SET LOCAL` or `set_config(..., true)` for per-request context such as a tenant id for row level security. A plain `SET` would leak into the next client (see the RLS section of note 15).
- Use transaction-scoped advisory locks (`pg_advisory_xact_lock`) rather than session ones.
- Prepared statements: a client's named prepared statement lives on one server connection, but the next transaction may run on another. Recent PgBouncer versions (1.21 and later) can track protocol-level prepared statements in transaction mode when `max_prepared_statements` is set to a non-zero value. With older versions, disable prepared statements in your driver (Prisma: `?pgbouncer=true`; node-postgres: do not use named queries; psycopg: `prepare_threshold=None`).
- Run migrations and `LISTEN` workers over a **direct** connection to PostgreSQL (port 5432), not through the pooler. Many ORMs therefore take two URLs: a pooled one for the app and a direct one for migrations.

Monitor it by connecting to its admin console: `psql -p 6432 pgbouncer -c "SHOW POOLS;"` shows clients waiting versus server connections in use. Waiting clients mean the pool is too small or queries are too slow.

Managed equivalents: Supabase's Supavisor, Neon's built-in PgBouncer endpoint (the `-pooler` host name), RDS Proxy, Cloud SQL managed pooling. Use the provider's pooled connection string for application traffic and the direct one for migrations and `pg_dump`.

---

## 5. node-postgres (pg)

`pg` is the standard low-level PostgreSQL driver for Node.js (unverified locally; the code follows the library's documented API). Install with `npm install pg`.

### Pool and queries

```javascript
import pg from 'pg';

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,                      // connections in this process
  idleTimeoutMillis: 30_000,    // close idle connections after 30 s
  connectionTimeoutMillis: 5_000, // fail if no connection is available within 5 s
  application_name: 'checkout-api',
});

pool.on('error', (err) => {
  // an idle client errored (e.g. the server restarted); do not crash the process silently
  console.error('Unexpected pool error', err);
});

// Simple parameterized query. The pool checks a client out and back in for you.
const { rows } = await pool.query(
  'SELECT id, name, email FROM customers WHERE country = $1 AND created_at >= $2 ORDER BY id LIMIT $3',
  ['DE', '2025-06-01', 20],
);
console.log(rows); // [{ id: '3', name: 'Customer 3', ... }, ...]
```

The result object has `rows` (array of objects), `rowCount`, and `fields`. Important type conversions to know:

| PostgreSQL type | JavaScript value by default | Why |
|---|---|---|
| `integer`, `smallint` | number | |
| `bigint` (`int8`), `bigserial`, identity `bigint` ids | **string** | exceeds JavaScript's safe integer range |
| `numeric` / `decimal` | **string** | avoids losing precision; money stays exact |
| `timestamptz`, `timestamp`, `date` | `Date` (a `date` is local midnight) | watch time zones |
| `json`, `jsonb` | parsed object | |
| `boolean` | boolean | |
| `bytea` | `Buffer` | |

So `order.total` arrives as `"123.45"`, and `customer.id` as `"3"`. Convert deliberately (`Number(id)`, or a decimal library for money); do not add them with `+` and get string concatenation. You can register parsers (`pg.types.setTypeParser(20, BigInt)`) if you want `BigInt` for ids.

### Always release clients you check out

`pool.query()` handles checkout and release. When you need several statements on the **same** connection (a transaction), check a client out and release it in a `finally`; forgetting `release()` leaks connections until the pool is exhausted and the app hangs:

```javascript
const client = await pool.connect();
try {
  const { rows } = await client.query('SELECT stock FROM products WHERE id = $1', [61]);
  // ... more queries on the same connection
} finally {
  client.release();
}
```

### Shutting down cleanly

```javascript
process.on('SIGTERM', async () => {
  await pool.end();       // waits for checked-out clients, then closes all connections
  process.exit(0);
});
```

Also in serverless environments, create the pool **outside** the request handler (module scope) so warm invocations reuse it, keep `max` small (1 to 3), and point at a pooler.

### Errors

Database errors carry a **SQLSTATE** code in `err.code`; branch on it instead of parsing messages:

| code | Meaning | Typical handling |
|---|---|---|
| `23505` | unique violation | return 409 Conflict ("email already registered") |
| `23503` | foreign key violation | 400/422 or 409 |
| `23514` | check constraint violation | 400/422 |
| `23502` | not-null violation | 400, a bug if it came from your code |
| `40001` | serialization failure | retry the whole transaction |
| `40P01` | deadlock detected | retry the whole transaction |
| `57014` | query canceled (timeout) | 503/504, log |
| `53300` | too many connections | back off, alert |

```javascript
try {
  await pool.query('INSERT INTO customers (name, email) VALUES ($1, $2)', [name, email]);
} catch (err) {
  if (err.code === '23505') throw new HttpError(409, 'Email already exists');
  throw err;
}
```

---

## 6. Transactions in application code

A transaction groups statements so they succeed or fail together (note 11). In application code three rules matter above all:

1. **All statements of one transaction must run on the same connection.** With a pool, that means checking out one client and issuing `BEGIN`, the statements, and `COMMIT` on it. Calling `pool.query('BEGIN')` then `pool.query('INSERT ...')` is a bug: the two calls can run on different connections.
2. **Always `ROLLBACK` on error and always release the connection.**
3. **Keep transactions short.** Never hold one open while calling another service, sending an email or waiting for user input. Open transactions hold locks, pin old row versions so that vacuum cannot clean (note 14), and eat connections. `idle in transaction` sessions are a classic outage cause.

A reusable helper in Node (pattern; unverified locally):

```javascript
export async function withTransaction(pool, fn) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const result = await fn(client);
    await client.query('COMMIT');
    return result;
  } catch (err) {
    await client.query('ROLLBACK').catch(() => {});
    throw err;
  } finally {
    client.release();
  }
}

// usage: place an order and reserve stock atomically
const orderId = await withTransaction(pool, async (tx) => {
  const { rows: [order] } = await tx.query(
    'INSERT INTO orders (customer_id, status) VALUES ($1, $2) RETURNING id', [customerId, 'pending']);
  for (const item of items) {
    await tx.query('SELECT reserve_stock($1, $2, $3)', [order.id, item.productId, item.qty]);
  }
  return order.id;
});
```

(`reserve_stock` is the locking function built in the capstone note.)

### Retrying transient failures

Under `REPEATABLE READ` or `SERIALIZABLE`, PostgreSQL may abort a transaction with `40001` (serialization failure), and any isolation level can hit `40P01` (deadlock). These are not bugs: the contract is "retry the whole transaction". We reproduced one with two concurrent `SERIALIZABLE` transactions that each read the total balance of two accounts (200) and then each withdrew 100 from a different account, which would break a rule "total must stay positive" if both succeeded (this is called write skew):

```text
ERROR:  could not serialize access due to read/write dependencies among transactions
DETAIL:  Reason code: Canceled on identification as a pivot, during write.
HINT:  The transaction might succeed if retried.
```

One of the two transactions committed; the other was rolled back by PostgreSQL. The helper therefore needs a retry wrapper:

```javascript
async function retrying(fn, attempts = 3) {
  for (let i = 1; ; i++) {
    try { return await fn(); }
    catch (err) {
      const retryable = err.code === '40001' || err.code === '40P01';
      if (!retryable || i === attempts) throw err;
      await new Promise((r) => setTimeout(r, 20 * 2 ** i + Math.random() * 20)); // backoff + jitter
    }
  }
}
```

Important: retry the *entire* transaction function, re-reading data, because the earlier reads are no longer valid, and make sure the function has no side effects outside the database (an email sent inside would be sent twice).

### Idempotency

Networks fail between "commit" and "response", so clients retry requests. Make writes idempotent with a unique key:

```sql
INSERT INTO payments (idempotency_key, order_id, amount)
VALUES ($1, $2, $3)
ON CONFLICT (idempotency_key) DO NOTHING
RETURNING id;
```

If no row is returned, the request was already processed; look up and return the previous result.

### Isolation level and locking in app code

The default is `READ COMMITTED`, fine for most things. For "check then act" logic use a row lock (`SELECT ... FOR UPDATE`, as in `reserve_stock`) or an atomic guarded `UPDATE ... WHERE stock >= n`. Use `SERIALIZABLE` only when you have a retry wrapper. Use `SELECT ... FOR UPDATE SKIP LOCKED` for job queues. We ran this on the scratch database:

```sql
BEGIN;
UPDATE jobs SET status = 'running'
WHERE id IN (SELECT id FROM jobs WHERE status = 'queued' ORDER BY id FOR UPDATE SKIP LOCKED LIMIT 2)
RETURNING id, status;
COMMIT;
```

```text
 id | status  
----+---------
  1 | running
  2 | running
(2 rows)
```

Several workers running this statement concurrently each claim different jobs without blocking each other.

---

## 7. Parameterization and common query patterns

All values go through placeholders (`$1` in PostgreSQL's native syntax and `pg`; `%s` or `%(name)s` in psycopg; `:name` in SQLAlchemy `text()`). Never build SQL by string concatenation or template literals with user input (note 15).

### Patterns that need a little thought

**IN lists**: a single parameter holding an array, using `ANY`:

```javascript
await pool.query('SELECT id, name FROM products WHERE id = ANY($1::bigint[])', [[1, 5, 7]]);
```

**Bulk insert** with `unnest` (one statement, one round trip):

```javascript
await pool.query(
  `INSERT INTO order_items (order_id, product_id, quantity, unit_price)
   SELECT $1, * FROM unnest($2::bigint[], $3::int[], $4::numeric[])`,
  [orderId, productIds, quantities, prices],
);
```

For very large loads use `COPY` (`pg-copy-streams` in Node, `cursor.copy()` in psycopg 3); it is an order of magnitude faster than many `INSERT`s.

**Upsert** with `ON CONFLICT` and the trick for telling insert from update with `xmax = 0`. We ran this twice on the scratch database; the second run updated the existing row:

```sql
INSERT INTO customers (name, email, country) VALUES ('Ada', 'ada@example.com', 'GB')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name
RETURNING id, name, (xmax = 0) AS inserted;
```

```text
 id  | name | inserted 
-----+------+----------
 102 | Ada  | t

 id  | name  | inserted 
-----+-------+----------
 102 | Ada L | f
```

`RETURNING` avoids a second query to read back generated ids and defaults; use it on every insert and update where you need the result.

**Dynamic filters**: build the `WHERE` clause from a whitelist of fixed fragments and push values into the parameter array, never the values into the string:

```javascript
const where = [], params = [];
if (filters.country) { params.push(filters.country); where.push(`country = $${params.length}`); }
if (filters.since)   { params.push(filters.since);   where.push(`created_at >= $${params.length}`); }
const sql = `SELECT id, name FROM customers ${where.length ? 'WHERE ' + where.join(' AND ') : ''} ORDER BY id LIMIT 50`;
const { rows } = await pool.query(sql, params);
```

**Pagination**: `OFFSET` gets slower as the offset grows (it reads and discards rows). Use **keyset pagination** for large lists: `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 50`, with an index on `(created_at, id)`.

**Select only what you need**: `SELECT *` fetches columns you ignore, defeats index-only scans, and breaks when a column is added.

---

## 8. Prisma

**Prisma** is a TypeScript ORM with its own schema language, a code generator that produces a fully typed client, and a migration tool (unverified locally; Prisma was not installed, and the snippets follow its documented usage). Setup: `npm install prisma @prisma/client`, then `npx prisma init`.

### The schema

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")      // pooled URL for the app
  directUrl = env("DIRECT_URL")       // direct connection used for migrations
}

model Customer {
  id        BigInt   @id @default(autoincrement())
  name      String
  email     String   @unique
  country   String   @default("US")
  createdAt DateTime @default(now()) @map("created_at")
  orders    Order[]

  @@map("customers")
}

model Order {
  id         BigInt      @id @default(autoincrement())
  customerId BigInt      @map("customer_id")
  status     String      @default("pending")
  total      Decimal     @default(0) @db.Decimal(12, 2)
  createdAt  DateTime    @default(now()) @map("created_at")
  customer   Customer    @relation(fields: [customerId], references: [id])
  items      OrderItem[]

  @@index([customerId])
  @@map("orders")
}
```

`@map` and `@@map` connect Prisma's camelCase names to the snake_case columns and tables of the shared schema. The ORM maps PostgreSQL `bigint` to JavaScript `BigInt` and `numeric` to its `Decimal` type.

### Migrations

```bash
npx prisma migrate dev --name add_orders     # development: diff the schema, create + apply a SQL migration, regenerate client
npx prisma migrate deploy                    # production / CI: apply pending migrations, never prompts, never resets
npx prisma migrate status                    # which migrations are applied
npx prisma db pull                           # introspect an existing database into the schema
```

`migrate dev` writes plain SQL files into `prisma/migrations/<timestamp>_<name>/migration.sql`. **Read them before committing**: Prisma may generate a destructive `DROP COLUMN` plus `ADD COLUMN` for a rename. You can edit the SQL, for example to add `CREATE INDEX CONCURRENTLY` or a data backfill, before applying. `migrate dev` is for development databases only; never run it (or `migrate reset`) against production.

### Queries

```typescript
import { PrismaClient } from '@prisma/client';
const prisma = new PrismaClient();   // create ONE instance per process and reuse it

// read with a relation (see N+1 section)
const customer = await prisma.customer.findUnique({
  where: { email: 'user5@example.com' },
  include: { orders: { where: { status: 'paid' }, orderBy: { createdAt: 'desc' }, take: 5 } },
});

// create
const order = await prisma.order.create({
  data: { customerId: 7n, status: 'pending' },
});

// aggregate
const revenue = await prisma.order.aggregate({
  _sum: { total: true }, _count: true, where: { status: { not: 'cancelled' } },
});

// transaction: array form (independent statements) or interactive form
await prisma.$transaction([
  prisma.product.update({ where: { id: 61n }, data: { stock: { decrement: 2 } } }),
  prisma.order.update({ where: { id: order.id }, data: { status: 'paid' } }),
]);

await prisma.$transaction(async (tx) => {
  const p = await tx.product.findUniqueOrThrow({ where: { id: 61n } });
  if (p.stock < 2) throw new Error('out of stock');
  await tx.product.update({ where: { id: 61n }, data: { stock: { decrement: 2 } } });
}, { isolationLevel: 'Serializable', timeout: 10_000 });
```

The interactive form above has the "check then act" race of any `READ COMMITTED` read followed by a write; it is safe here only because of `Serializable` (plus the retry on error code `P2034`) or because you use a guarded atomic update such as `updateMany({ where: { id: 61n, stock: { gte: 2 } }, data: { stock: { decrement: 2 } } })` and check `count`.

### Raw SQL

Use raw SQL for reporting queries, window functions, `ON CONFLICT`, `FOR UPDATE SKIP LOCKED`, and anything the query API cannot express:

```typescript
// SAFE: tagged template; values become bind parameters
const rows = await prisma.$queryRaw`
  SELECT date_trunc('month', created_at) AS month, sum(total) AS revenue
  FROM orders WHERE status <> 'cancelled' AND created_at >= ${since}
  GROUP BY 1 ORDER BY 1`;

// UNSAFE with user input: $queryRawUnsafe('... ' + userInput) -- avoid
```

### Operational notes

- One `PrismaClient` per process. Instantiating one per request exhausts connections. In development with hot reloading, store it on `globalThis`.
- Prisma has its own connection pool; its size defaults to `num_cpus * 2 + 1` per instance. Control it with `?connection_limit=10&pool_timeout=10` in the URL.
- Behind PgBouncer in transaction mode (older PgBouncer versions) add `?pgbouncer=true` to the URL, and use `directUrl` for migrations.
- Logging queries during development: `new PrismaClient({ log: ['query'] })`; it is the fastest way to spot N+1 patterns.
- `BigInt` is not JSON serializable by default; convert ids to strings at the API boundary.

---

## 9. Drizzle and Knex

Brief orientation (unverified locally).

### Drizzle ORM

Drizzle is a TypeScript-first, SQL-like query builder: you define the schema in TypeScript, and queries read like the SQL they produce, with full type inference and no code generation step. Migrations come from **drizzle-kit** (`drizzle-kit generate` produces SQL files, `drizzle-kit migrate` applies them, `drizzle-kit push` syncs a development database directly).

```typescript
import { drizzle } from 'drizzle-orm/node-postgres';
import { pgTable, bigint, text, numeric, timestamp } from 'drizzle-orm/pg-core';
import { eq, and, ne, desc, sql } from 'drizzle-orm';
import { Pool } from 'pg';

export const orders = pgTable('orders', {
  id: bigint('id', { mode: 'number' }).primaryKey().generatedAlwaysAsIdentity(),
  customerId: bigint('customer_id', { mode: 'number' }).notNull(),
  status: text('status').notNull().default('pending'),
  total: numeric('total', { precision: 12, scale: 2 }).notNull().default('0'),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});

const db = drizzle(new Pool({ connectionString: process.env.DATABASE_URL }));

const recent = await db.select().from(orders)
  .where(and(eq(orders.customerId, 7), ne(orders.status, 'cancelled')))
  .orderBy(desc(orders.createdAt)).limit(5);

const monthly = await db.execute(sql`
  SELECT date_trunc('month', created_at) AS month, sum(total) FROM orders GROUP BY 1`);
```

Drizzle stays close to SQL, so what you learned in the earlier notes transfers directly.

### Knex

Knex is an older, popular **query builder** (not an ORM) with a built-in migration and seed system, for plain JavaScript or TypeScript:

```javascript
import knex from 'knex';
const db = knex({ client: 'pg', connection: process.env.DATABASE_URL, pool: { min: 0, max: 10 } });

const rows = await db('orders').where({ customer_id: 7 }).whereNot('status', 'cancelled')
  .orderBy('created_at', 'desc').limit(5);

await db.transaction(async (trx) => {
  const [order] = await trx('orders').insert({ customer_id: 7 }).returning('id');
  await trx.raw('SELECT reserve_stock(?, ?, ?)', [order.id, 61, 2]);
});
```

```bash
npx knex migrate:make add_orders_index   # creates a timestamped migration file with up/down
npx knex migrate:latest                  # apply
npx knex migrate:rollback                # revert the last batch
```

Both are thin over the driver (`pg`) and share its type conversions (`bigint` and `numeric` arrive as strings unless configured). Knex is in maintenance mode compared with newer tools, but it is stable and widely deployed.

---

## 10. Python: psycopg 3 and SQLAlchemy

Unverified locally: Python packages were not installed. The snippets follow the libraries' documented APIs.

### psycopg 3

`psycopg` (version 3) is the modern PostgreSQL driver for Python, with sync and async APIs, server-side parameter binding, `COPY` support, and pipeline mode. Install with `pip install "psycopg[binary,pool]"`.

```python
import os
import psycopg
from psycopg.rows import dict_row

DSN = os.environ["DATABASE_URL"]

# Connection as a context manager: commits on success, rolls back on exception, then closes.
with psycopg.connect(DSN, row_factory=dict_row, application_name="reports") as conn:
    with conn.cursor() as cur:
        cur.execute(
            "SELECT id, name FROM customers WHERE country = %s AND created_at >= %s ORDER BY id LIMIT %s",
            ("DE", "2025-06-01", 20),
        )
        for row in cur:               # {'id': 3, 'name': 'Customer 3'}
            print(row)
```

Key points:

- Placeholders are `%s` (positional) or `%(name)s`, and **values are bound by the server**, not string-formatted, so they are injection-safe. A literal percent sign in SQL must be written `%%`. Never use f-strings for values.
- `int8` arrives as `int`, `numeric` as `Decimal`, `timestamptz` as timezone-aware `datetime`, `jsonb` as `dict` or `list` (Python's types are richer than JavaScript's here).
- Transactions: the first statement starts a transaction implicitly; leaving the `with conn:` block commits or rolls back. `with conn.transaction():` creates a nested block (a savepoint when nested). `autocommit=True` disables the implicit transaction.
- Pooling: `psycopg_pool.ConnectionPool` for sync, `AsyncConnectionPool` for async:

```python
from psycopg_pool import ConnectionPool

pool = ConnectionPool(DSN, min_size=2, max_size=10, kwargs={"row_factory": dict_row}, open=True)

with pool.connection() as conn:             # checkout; commits on exit, returns the connection
    row = conn.execute("SELECT stock FROM products WHERE id = %s", (61,)).fetchone()
```

- Bulk loading: `with cur.copy("COPY orders (customer_id, status) FROM STDIN") as copy: copy.write_row((7, 'paid'))`.
- Behind PgBouncer in transaction mode (older versions) pass `prepare_threshold=None` to turn off automatic server-side prepared statements.
- Retry `psycopg.errors.SerializationFailure` and `DeadlockDetected` (SQLSTATE `40001`, `40P01`) like in section 6. Catch `psycopg.errors.UniqueViolation` for `23505`.

### SQLAlchemy (brief)

SQLAlchemy 2.x has two layers: **Core** (SQL expression language, engine, connection pool) and the **ORM** (mapped classes, `Session`, unit of work). Install with `pip install sqlalchemy "psycopg[binary]"`. The URL names the driver: `postgresql+psycopg://user:pass@host/dbname`.

```python
from sqlalchemy import create_engine, select, func, ForeignKey, text
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship, Session, selectinload
from decimal import Decimal
from datetime import datetime

class Base(DeclarativeBase): pass

class Customer(Base):
    __tablename__ = "customers"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]
    email: Mapped[str] = mapped_column(unique=True)
    orders: Mapped[list["Order"]] = relationship(back_populates="customer")

class Order(Base):
    __tablename__ = "orders"
    id: Mapped[int] = mapped_column(primary_key=True)
    customer_id: Mapped[int] = mapped_column(ForeignKey("customers.id"))
    status: Mapped[str] = mapped_column(default="pending")
    total: Mapped[Decimal]
    created_at: Mapped[datetime]
    customer: Mapped[Customer] = relationship(back_populates="orders")

engine = create_engine("postgresql+psycopg://web_app:s3cret@localhost/shop",
                       pool_size=10, max_overflow=5, pool_pre_ping=True)

with Session(engine) as session:
    # eager-load orders in ONE extra query instead of N (see the N+1 section)
    stmt = select(Customer).options(selectinload(Customer.orders)).where(Customer.country == "DE").limit(20)
    for c in session.scalars(stmt):
        print(c.name, len(c.orders))

    # aggregate with Core-style expressions
    revenue = session.execute(
        select(func.date_trunc("month", Order.created_at).label("month"), func.sum(Order.total))
        .where(Order.status != "cancelled").group_by("month").order_by("month")).all()

    # raw SQL with bound parameters
    session.execute(text("SELECT reserve_stock(:o, :p, :q)"), {"o": 1, "p": 61, "q": 2})
    session.commit()
```

`pool_pre_ping=True` tests connections before use, which survives database restarts and failovers. Schema migrations for SQLAlchemy are handled by **Alembic** (`alembic revision --autogenerate -m "msg"`, `alembic upgrade head`); always review autogenerated migrations. Async variants: `create_async_engine` with `postgresql+psycopg://` or `postgresql+asyncpg://` and `AsyncSession`. Everything about transaction boundaries (commit per unit of work, short sessions, one session per request) applies as above.

---

## 11. Migration tools

A **migration** is a versioned, ordered change to the database schema stored in your repository next to the code. The rules, regardless of tool:

1. **Never edit the schema by hand in production.** Every change is a migration file, reviewed and applied by a pipeline.
2. **Never edit a migration that has been applied elsewhere.** Add a new one. Tools record applied migrations in a table (`_prisma_migrations`, `alembic_version`, `flyway_schema_history`, `__drizzle_migrations`, `knex_migrations`) and checksum them.
3. **Forward-only is realistic.** Down migrations are rarely safe on real data; plan fixes as new forward migrations and use backups (note 16) for disasters.
4. **Make them safe for a running system**: use the zero-downtime patterns from note 16 (`lock_timeout`, `CREATE INDEX CONCURRENTLY`, `NOT VALID` constraints, expand and contract).
5. **Run them in CI/CD with a dedicated role** (the schema owner, note 15), through a direct connection, once per deploy, not from every application instance at startup.
6. **Test them** on a copy of production-like data and in CI from an empty database to head.
7. Order deploys so that code and schema are compatible in both directions: deploy the additive migration first, then the code that uses it; remove old columns in a later release.

Common tools:

| Tool | Ecosystem | Style |
|---|---|---|
| Prisma Migrate | TypeScript | generates SQL from a declarative schema diff |
| drizzle-kit | TypeScript | generates SQL from TypeScript schema |
| Knex migrations, node-pg-migrate | JavaScript | hand-written up/down in JS or SQL |
| Alembic | Python/SQLAlchemy | Python migration scripts, optional autogenerate |
| Django migrations | Python/Django | generated from models |
| Flyway, Liquibase | JVM, language-agnostic | versioned SQL (or XML/YAML) files |
| golang-migrate, goose, dbmate, sqitch | language-agnostic | plain SQL files, simple CLI |

A plain SQL migration pair (Flyway/dbmate style) looks like this and works with any tool that runs SQL:

```sql
-- V2026_01_15__add_order_notes.sql
SET lock_timeout = '3s';
ALTER TABLE orders ADD COLUMN note text;
-- index in a separate migration file, because CONCURRENTLY cannot run inside a transaction:
-- V2026_01_15_1__index_orders_note.sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS orders_note_idx ON orders (note) WHERE note IS NOT NULL;
```

Common mistakes: running an auto-generated migration without reading it, applying `prisma migrate dev` or `push` to production, letting two deployments migrate at once (use the tool's advisory lock, which most take; Flyway, Prisma and Alembic users still should run migrations as a single pipeline step), and mixing a long data backfill into the same transaction as DDL (it holds locks for the whole duration).

---

## 12. ORMs versus raw SQL

Neither is "correct"; they trade convenience for control.

| | ORM / query builder | Raw SQL (with a driver) |
|---|---|---|
| Productivity for CRUD | high; typed models, relations, validation | more boilerplate |
| Type safety | strong in Prisma/Drizzle/SQLAlchemy 2 | manual, or generated (sqlc, pgtyped) |
| Complex queries (windows, CTEs, lateral joins, `ON CONFLICT`, `FOR UPDATE SKIP LOCKED`) | awkward or impossible; needs raw escape hatches | natural |
| Performance visibility | easy to hide N+1 and `SELECT *` | you see exactly what runs |
| Migrations | often integrated | separate tool |
| Portability across databases | partly (you then lose Postgres-specific power) | none |
| Learning curve | the ORM's API **and** SQL when it breaks | SQL |

A pragmatic rule for full-stack projects:

- Use the ORM or query builder for the routine 80 percent: create, read by id, simple filters, simple relations.
- Drop to **raw, parameterized SQL** (through the same connection pool and transaction) for reports, analytics, bulk operations, locking logic, full text search and anything performance critical. This is normal, not a failure.
- Keep SQL in one place (a repository or `queries/` directory), covered by tests, and reviewed with `EXPLAIN` for the hot paths.
- Learn SQL first. Every ORM bug in production is diagnosed at the SQL level (turn on query logging).
- Consider SQL-first generators such as **sqlc** (Go and others), **pgtyped** and **Kysely** (typed query builder) if you like SQL but want types.

The ORM is not a substitute for database design: constraints, indexes and transactions belong in the schema and the migrations, not only in model validators.

---

## 13. The N+1 query problem

The most common ORM performance bug: you load a list with one query, then touch a related object for each row, causing one extra query per row: **1 + N queries**.

```javascript
// pseudo-ORM code
const orders = await orderRepo.findMany({ limit: 20 });      // 1 query
for (const o of orders) {
  console.log(o.id, (await itemRepo.findByOrder(o.id)).length);   // 20 more queries
}
```

On a laptop with local database each query takes 0.3 ms and nobody notices. In production, with 1 ms of network latency per round trip and 200 rows, it adds 200 ms, and it multiplies by concurrent users.

We simulated exactly this with plain SQL against the scratch database and asked `pg_stat_statements` how many times each statement ran:

```sql
-- N+1: first the list, then one query per order (20 times)
SELECT id FROM orders ORDER BY id LIMIT 20;
SELECT * FROM order_items WHERE order_id = 1;      -- ... and so on for orders 2..20

-- Fix 1: one JOIN
SELECT o.id, i.product_id, i.quantity FROM orders o JOIN order_items i ON i.order_id = o.id WHERE o.id <= 20;

-- Fix 2: two queries with an array
SELECT * FROM order_items WHERE order_id = ANY(ARRAY(SELECT id FROM orders ORDER BY id LIMIT 20));
```

```text
 calls |                                 query                                  
-------+------------------------------------------------------------------------
    20 | SELECT * FROM order_items WHERE order_id = $1
     1 | SELECT o.id, i.product_id, i.quantity FROM orders o JOIN order_items i
     1 | SELECT id FROM orders ORDER BY id LIMIT $1
     1 | SELECT * FROM order_items WHERE order_id = ANY(ARRAY(SELECT id FROM or
```

Twenty calls of the same normalized statement is the telltale signature: **a high `calls` count with tiny `mean_exec_time`** in `pg_stat_statements` means N+1. The JOIN version returns the same information in one round trip.

How to fix it in each tool (all unverified locally; semantics from the documentation):

| Tool | Lazy / N+1 form | Eager form |
|---|---|---|
| Prisma | looping with `prisma.item.findMany({ where: { orderId } })` | `findMany({ include: { items: true } })` or `select: { items: true }` (Prisma batches into one or two queries) |
| Drizzle | per-row `db.select()` in a loop | relational `db.query.orders.findMany({ with: { items: true } })` or a join |
| Knex | per-row query in a loop | `whereIn('order_id', ids)` once, then group in code; or a join |
| SQLAlchemy | accessing `order.items` in a loop (lazy load) | `selectinload(Order.items)` (1 extra query using `IN`) or `joinedload(Order.items)` (a single JOIN) |
| Django ORM | `order.items.all()` in a loop | `select_related` (JOIN for FK) / `prefetch_related` (second query) |

Choosing between a JOIN and a second query: for one-to-many relations, joining multiplies parent columns for every child row (wide, repeated data); a second `IN` query ("select-in" loading) usually transfers less. For many-to-one (an order's customer), a JOIN is ideal.

Detection:

- Turn on query logging in development (`log: ['query']` in Prisma, `echo=True` in SQLAlchemy, `log_min_duration_statement = 0` on a dev database, see note 14) and watch for repeated statements.
- In tests, assert the number of queries for a request (Django `assertNumQueries`, custom counters elsewhere).
- In production, sort `pg_stat_statements` by `calls`.
- APM tools (Datadog, New Relic, OpenTelemetry) flag repeated query spans.

Another variant is **write amplification**: inserting 1,000 rows with 1,000 `INSERT` calls instead of one multi-row insert or `COPY`. And the opposite pitfall: fetching a huge result with a giant JOIN to avoid N+1 and then discarding most of it. Always measure.

---

## 14. Testing against a real database

If production runs PostgreSQL, tests that touch the database should run against PostgreSQL, not SQLite or an in-memory fake. They differ in transactions and locking, types (`numeric`, `timestamptz`, arrays, JSONB), constraints, `ON CONFLICT` behavior, and error codes; fakes pass tests that fail in production.

Practical options:

- **A Postgres container per test run** with **Testcontainers** (Node, Python, Java and others): starts a throwaway `postgres` container from code, gives you a connection string, and deletes it afterwards. Slow to start (a few seconds) but shared across the whole run, so it is acceptable.
- **A Docker Compose service** for local tests and CI service containers (GitHub Actions `services: postgres:`), see section 15.
- **A local PostgreSQL** with a dedicated `*_test` database.

Keeping tests isolated and fast:

1. **Run migrations once** at the start against an empty test database, so tests also verify that your migrations work from scratch.
2. **Wrap each test in a transaction and roll it back**: open a transaction in `beforeEach`, pass that connection to the code under test, `ROLLBACK` in `afterEach`. Very fast, no cleanup code. It does not work if the code under test starts and commits its own transactions on other connections, and it cannot test locking between sessions.
3. Alternatively **truncate tables** between tests: `TRUNCATE customers, orders, order_items RESTART IDENTITY CASCADE;`. Slower but also works with multi-connection code.
4. **Template databases** for speed: build the migrated schema and seed data once into `shop_template`, then create each test's private database in about a second with:

```sql
CREATE DATABASE test_worker_3 TEMPLATE shop_template;
```

(We used `createdb -T capstone cap_demo` the same way in the capstone note; the template must have no open connections while it is copied.) This makes parallel test workers easy: one database per worker.

5. For **concurrency behavior** (locking, deadlocks, retries) use two real connections in the test and assert on the outcome, as in the stock reservation example.
6. Use **factories** to build test data (`createCustomer()`, `createOrderWithItems()`) rather than sharing a giant fixture.
7. Tune the test server for speed only (never production): `fsync = off`, `synchronous_commit = off`, `full_page_writes = off`, and a `tmpfs` data directory. This can make tests several times faster.

```typescript
// Vitest/Jest sketch of the transaction-rollback pattern (unverified locally)
let client: PoolClient;
beforeEach(async () => { client = await pool.connect(); await client.query('BEGIN'); });
afterEach(async () => { await client.query('ROLLBACK'); client.release(); });

test('reserve_stock refuses to oversell', async () => {
  await client.query('INSERT INTO products (id, name, category, price, stock) OVERRIDING SYSTEM VALUE VALUES (9001, $1, $2, $3, $4)',
                     ['Test Mug', 'toys', 9.9, 1]);
  await expect(client.query('SELECT reserve_stock(1, 9001, 2)')).rejects.toMatchObject({ code: '23514' });
});
```

Test the SQL as well as the app: constraints (does inserting a negative price fail?), migrations, and your slow queries with `EXPLAIN` on realistic data volumes.

---

## 15. Docker Compose for development

Running PostgreSQL in a container gives every developer the same version and setup with one command (unverified locally: Docker was not run for this note). A typical `docker-compose.yml`:

```yaml
services:
  db:
    image: postgres:18
    restart: unless-stopped
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: devpassword          # development only; use secrets in real environments
      POSTGRES_DB: shop
    ports:
      - "5432:5432"                           # bind to 127.0.0.1:5432:5432 to avoid exposing it to the network
    volumes:
      - pgdata:/var/lib/postgresql            # persistent data (path for the PostgreSQL 18 images; older images use /var/lib/postgresql/data)
      - ./db/init:/docker-entrypoint-initdb.d:ro   # *.sql / *.sh run once, on first start with an empty volume
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d shop"]
      interval: 5s
      timeout: 3s
      retries: 10
    command: ["postgres", "-c", "shared_preload_libraries=pg_stat_statements", "-c", "log_min_duration_statement=200"]

  pgbouncer:                                  # optional: test the pooled path locally
    image: edoburu/pgbouncer
    depends_on:
      db: { condition: service_healthy }
    environment:
      DB_HOST: db
      DB_USER: app
      DB_PASSWORD: devpassword
      POOL_MODE: transaction
    ports: ["6432:5432"]

  api:
    build: .
    depends_on:
      db: { condition: service_healthy }      # wait until Postgres accepts connections
    environment:
      DATABASE_URL: postgresql://app:devpassword@db:5432/shop
    ports: ["3000:3000"]

volumes:
  pgdata:
```

Points to understand:

- Inside the Compose network, containers reach the database by **service name** (`db`), not `localhost`. From your laptop, use `localhost:5432`.
- Files in `docker-entrypoint-initdb.d` run **only when the data directory is empty** (first start). To re-run them, remove the volume: `docker compose down -v` (this deletes your data).
- Always add a **healthcheck** and `depends_on: condition: service_healthy`; otherwise the app starts before PostgreSQL is ready and crashes.
- The named volume keeps data across restarts. Without one, data vanishes with the container.
- Image tags: pin the **major version** (`postgres:18`) that matches production, so that behavior and extensions match. Do not use `latest`.
- Production databases should not be run in a single container without a plan for backups, upgrades and storage (note 16); many teams use managed PostgreSQL in production and Compose only for development and CI.
- Handy commands: `docker compose up -d db`, `docker compose exec db psql -U app shop`, `docker compose logs -f db`, `docker compose exec db pg_dump -U app -Fc shop > shop.dump`.

---

## Quick Cheat Sheet

```text
# Connection string
postgresql://user:pass@host:5432/db?sslmode=verify-full&application_name=svc&connect_timeout=5
# special characters in the password must be percent-encoded

# Pool sizing
instances x pool_size  <  max_connections - reserved     # and use PgBouncer (transaction mode) for many clients
```

```javascript
// node-postgres
const pool = new pg.Pool({ connectionString, max: 10, idleTimeoutMillis: 30000, connectionTimeoutMillis: 5000 });
await pool.query('SELECT * FROM t WHERE id = $1', [id]);          // safe
const c = await pool.connect(); try { /* BEGIN ... COMMIT */ } finally { c.release(); }
// bigint and numeric come back as strings; err.code is the SQLSTATE
```

```python
# psycopg 3
with psycopg.connect(dsn) as conn: conn.execute("SELECT * FROM t WHERE id = %s", (id,))
# SQLAlchemy: select(Model).options(selectinload(Model.children))
```

| Task | Pattern |
|---|---|
| Transaction on a pool | check out one client; `BEGIN`; work; `COMMIT`; `ROLLBACK` on error; always release |
| Retry | `40001` and `40P01`: rerun the whole transaction with backoff |
| Idempotent write | unique key + `ON CONFLICT DO NOTHING RETURNING` |
| IN list | `= ANY($1::bigint[])` |
| Bulk insert | `INSERT ... SELECT * FROM unnest($1::int[], $2::text[])` or `COPY` |
| Upsert | `INSERT ... ON CONFLICT (key) DO UPDATE SET ... RETURNING *` |
| Job queue | `SELECT ... FOR UPDATE SKIP LOCKED LIMIT n` |
| Tenant context with pooler | `SET LOCAL` / `set_config(name, value, true)` inside the transaction |
| Find N+1 | `pg_stat_statements` sorted by `calls`; query logging in dev |
| Test DB per worker | `CREATE DATABASE t1 TEMPLATE migrated_template` |
| Apply migrations | CI step, dedicated role, direct connection, `migrate deploy` / `alembic upgrade head` |

---

## Practice Questions

**1. Why must a transaction in a pooled Node application use a single checked-out client instead of calling `pool.query('BEGIN')`, `pool.query(...)`, `pool.query('COMMIT')`?**

<details><summary>Answer</summary>

Each `pool.query()` may run on a different connection from the pool, so `BEGIN`, your statements and `COMMIT` could execute on three different connections: the "transaction" would not be atomic, and one connection could be left in an open transaction. You must `pool.connect()`, send all statements on that one client, `COMMIT` or `ROLLBACK`, and `release()` it in a `finally` block.
</details>

**2. Your API behind PgBouncer in transaction mode starts leaking one tenant's data to another. What is the likely bug?**

<details><summary>Answer</summary>

The tenant context is set with a session-level `SET app.tenant_id = ...` (or with a session advisory lock/temp state). In transaction pooling, the next client's transaction may reuse the same server connection and inherit that value. Use `SET LOCAL` (or `set_config(..., true)`) inside the transaction so the setting disappears at commit or rollback.
</details>

**3. A `numeric(12,2)` column and a `bigint` id come back from `pg` as strings. Why, and how do you handle it?**

<details><summary>Answer</summary>

JavaScript numbers are IEEE doubles with 53 bits of integer precision, so `bigint` values could lose precision, and `numeric` is an exact decimal type that doubles cannot represent exactly. The driver returns strings to avoid silent corruption. Convert deliberately: `BigInt(id)` or keep ids as strings, and use a decimal library (decimal.js, big.js) or integer cents for money; or register custom type parsers with `pg.types.setTypeParser`.
</details>

**4. What is the telltale sign of an N+1 problem in `pg_stat_statements`, and what are two fixes?**

<details><summary>Answer</summary>

One normalized statement such as `SELECT * FROM order_items WHERE order_id = $1` with a very high `calls` count and a tiny mean time, appearing alongside a list query that runs once (in our demo 20 calls versus 1). Fix it by loading the related rows in bulk: a JOIN, or a second query with `WHERE order_id = ANY($1)` (ORMs: Prisma `include`, SQLAlchemy `selectinload`/`joinedload`, Django `prefetch_related`/`select_related`).
</details>

**5. Two `SERIALIZABLE` transactions run concurrently and one fails with SQLSTATE `40001`. Is that a bug in the database? What must the application do?**

<details><summary>Answer</summary>

No. It is the designed behavior: PostgreSQL detected a dependency pattern that could produce a result impossible in any serial order (for example write skew) and aborted one transaction, with the hint "might succeed if retried". The application must catch `40001` (and `40P01` for deadlocks), roll back, and retry the **whole** transaction with a small backoff, making sure the transaction has no non-database side effects that would be repeated.
</details>

**6. When would you use raw SQL inside a project that uses Prisma or SQLAlchemy?**

<details><summary>Answer</summary>

For queries the ORM cannot express or expresses poorly: window functions and CTE-heavy analytics, `INSERT ... ON CONFLICT`, `SELECT ... FOR UPDATE SKIP LOCKED` job queues, bulk operations (`unnest`, `COPY`), full text search, and performance critical statements you tuned with `EXPLAIN`. Keep it parameterized (`$queryRaw` tagged templates, `text()` with bind parameters), in the same transaction and pool as the ORM, and in a dedicated module with tests.
</details>

**7. Why is applying `prisma migrate dev` or `drizzle-kit push` to a production database a bad idea, and what do you use instead?**

<details><summary>Answer</summary>

Those commands are meant for development: they may prompt, diff against the live schema, reset the database, or apply destructive changes (a rename becomes drop plus add) without review or a recorded, reviewed migration file. In production you commit reviewed migration files and apply only pending ones in CI/CD with `prisma migrate deploy` (or the equivalent, such as `alembic upgrade head`), as a dedicated role over a direct connection, using the zero-downtime patterns (`lock_timeout`, `CONCURRENTLY`, expand and contract).
</details>

**8. How can you give every parallel test worker its own isolated PostgreSQL database cheaply?**

<details><summary>Answer</summary>

Create a template database once, containing the migrated schema (and any seed data): run migrations against `shop_template`. Then each worker runs `CREATE DATABASE test_worker_N TEMPLATE shop_template;`, which copies the files in about a second, as long as nobody is connected to the template. Drop the databases afterwards. Alternative: wrap each test in a rolled-back transaction when tests share one connection.
</details>

**9. In a Compose file, the API container crashes at startup with "connection refused" even though `depends_on: db` is set. Why?**

<details><summary>Answer</summary>

Plain `depends_on` only waits for the database **container to start**, not for PostgreSQL inside it to accept connections (it first initializes the data directory and runs init scripts). Add a `healthcheck` using `pg_isready` to the `db` service and use `depends_on: db: condition: service_healthy`, and also make the app retry its initial connection. Also check that the app uses the service name `db`, not `localhost`, as the host.
</details>

**10. Your serverless functions (hundreds of short-lived instances) exhaust `max_connections`. What do you change?**

<details><summary>Answer</summary>

Put an external pooler in front of PostgreSQL (PgBouncer in transaction mode, RDS Proxy, Supavisor or the provider's pooled endpoint) and connect the functions to it, keep each function's own pool tiny (`max: 1` to `3`) and created at module scope so warm invocations reuse it, avoid session state (use `SET LOCAL`, no session advisory locks), disable or manage prepared statements as needed for the pooler version, and use the direct connection only for migrations. Also set per-role `CONNECTION LIMIT` as a safety net and `idle_in_transaction_session_timeout`.
</details>
