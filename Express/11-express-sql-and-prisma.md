# Express with SQL and Prisma

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why SQL databases](#1-why-sql-databases)
2. [Setting up PostgreSQL](#2-setting-up-postgresql)
3. [Using pg directly](#3-using-pg-directly)
4. [Connection pools](#4-connection-pools)
5. [Parameterized queries](#5-parameterized-queries)
6. [CRUD with pg in Express](#6-crud-with-pg-in-express)
7. [Transactions with pg](#7-transactions-with-pg)
8. [Migrations](#8-migrations)
9. [Introducing Prisma](#9-introducing-prisma)
10. [The Prisma schema](#10-the-prisma-schema)
11. [Prisma Client CRUD](#11-prisma-client-crud)
12. [Relations in Prisma](#12-relations-in-prisma)
13. [Prisma transactions](#13-prisma-transactions)
14. [The N+1 problem](#14-the-n1-problem)
15. [Raw SQL and performance tuning](#15-raw-sql-and-performance-tuning)
16. [Comparing Prisma, Drizzle, and Sequelize](#16-comparing-prisma-drizzle-and-sequelize)
17. [Production checklist](#17-production-checklist)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Why SQL databases

A relational database stores data in **tables** with strict columns and types, and links tables with **foreign keys**. SQL (Structured Query Language) is the language you use to read and write.

Strengths:

- Strong consistency and **ACID** transactions (Atomicity, Consistency, Isolation, Durability)
- Constraints enforced by the database (NOT NULL, UNIQUE, FOREIGN KEY, CHECK)
- Powerful joins and aggregation
- Decades of tooling

Typical Node choices: **PostgreSQL** (most popular), MySQL/MariaDB, SQLite (great for small apps and tests).

A tiny schema we will use throughout:

```sql
CREATE TABLE users (
  id         SERIAL PRIMARY KEY,
  email      TEXT NOT NULL UNIQUE,
  name       TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE posts (
  id         SERIAL PRIMARY KEY,
  title      TEXT NOT NULL,
  body       TEXT NOT NULL DEFAULT '',
  published  BOOLEAN NOT NULL DEFAULT false,
  author_id  INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_posts_author_id ON posts(author_id);
```

Relationship types:

| Type         | How it is modelled                          |
| ------------ | ------------------------------------------- |
| One-to-many  | Foreign key on the "many" side (`posts.author_id`) |
| One-to-one   | Foreign key with a UNIQUE constraint        |
| Many-to-many | Join table with two foreign keys            |

---

## 2. Setting up PostgreSQL

Run Postgres with Docker:

```bash
docker run -d --name pg -p 5432:5432 \
  -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=myapp \
  -v pg-data:/var/lib/postgresql/data postgres:16
```

Connection URL format:

```
postgresql://USER:PASSWORD@HOST:PORT/DATABASE?sslmode=require
postgresql://postgres:secret@localhost:5432/myapp
```

`.env`:

```bash
DATABASE_URL=postgresql://postgres:secret@localhost:5432/myapp
PORT=3000
```

Install packages (ESM, Node 22):

```bash
npm install express pg
```

Run with `node --env-file=.env src/server.js`.

Try SQL quickly with `psql`:

```bash
docker exec -it pg psql -U postgres -d myapp
myapp=# SELECT now();
```

---

## 3. Using pg directly

`pg` (node-postgres) is the standard low-level driver. It sends your SQL string and returns rows as JavaScript objects.

```js
// src/db.js
import pg from 'pg';

export const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
});

export const query = (text, params) => pool.query(text, params);
```

A first query:

```js
const result = await query('SELECT id, email FROM users WHERE id = $1', [1]);
console.log(result.rows);
// [ { id: 1, email: 'asha@example.com' } ]
console.log(result.rowCount); // 1
console.log(result.fields.map(f => f.name)); // [ 'id', 'email' ]
```

The result object:

| Property   | Meaning                                    |
| ---------- | ------------------------------------------ |
| `rows`     | Array of row objects                       |
| `rowCount` | Rows returned (SELECT) or affected (INSERT/UPDATE/DELETE) |
| `fields`   | Column metadata                            |
| `command`  | `SELECT`, `INSERT`, ...                    |

Type parsing notes:

- `BIGINT` and `NUMERIC` come back as **strings** (JavaScript numbers cannot hold 64-bit ints safely). `COUNT(*)` returns bigint, so you get `'42'`. Cast it: `SELECT COUNT(*)::int AS n`.
- `TIMESTAMPTZ` becomes a JavaScript `Date`.
- `JSONB` is parsed into objects automatically.

```js
const { rows: [{ n }] } = await query('SELECT COUNT(*)::int AS n FROM users');
console.log(typeof n); // 'number'
```

---

## 4. Connection pools

Opening a TCP connection plus authentication per request is slow (tens of milliseconds) and databases only allow a limited number of connections (Postgres defaults to 100). A **pool** keeps a set of open connections and lends them out.

```js
const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,                      // maximum connections in this process
  idleTimeoutMillis: 30_000,    // close idle clients after 30s
  connectionTimeoutMillis: 5_000, // fail if no connection within 5s
  ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: true } : false,
});

pool.on('error', (err) => {
  // emitted when an idle client errors (e.g. DB restarted)
  console.error('Unexpected pg pool error', err);
});
```

Two ways to use the pool:

```js
// 1. pool.query: acquires a client, runs the query, releases it. Use for single statements.
await pool.query('SELECT 1');

// 2. pool.connect: you hold one client across several statements (transactions!)
const client = await pool.connect();
try {
  await client.query('SELECT 1');
} finally {
  client.release(); // ALWAYS release, or the pool leaks and the app hangs
}
```

Sizing the pool:

- Total connections = `max` x number of app instances. Ten instances with `max: 10` need 100 connections, which could exhaust Postgres.
- A small pool is usually enough. Database throughput rarely improves beyond a few connections per CPU core.
- With serverless or many instances, put **PgBouncer** (or a managed pooler) between app and database.

Check pool health:

```js
console.log(pool.totalCount, pool.idleCount, pool.waitingCount);
// 10 3 0   -> waitingCount > 0 means requests are queueing for a connection
```

Graceful shutdown:

```js
process.on('SIGTERM', async () => {
  server.close();
  await pool.end(); // waits for checked-out clients to be released
  process.exit(0);
});
```

A leaked client (forgetting `release`) is the most common pool bug. Always use `try/finally`.

---

## 5. Parameterized queries

**SQL injection** happens when user input is concatenated into SQL:

```js
// DANGEROUS
const email = req.query.email; // "' OR '1'='1"
await pool.query(`SELECT * FROM users WHERE email = '${email}'`);
// Becomes: SELECT * FROM users WHERE email = '' OR '1'='1'   -> returns every user
```

A worse input could be `'; DROP TABLE users; --`.

The fix is **parameterized queries**: the SQL text and the values travel separately, so values can never become code.

```js
// SAFE
await pool.query('SELECT * FROM users WHERE email = $1', [email]);
```

Postgres uses `$1, $2, ...` placeholders (MySQL uses `?`). Multiple parameters:

```js
await pool.query(
  'INSERT INTO users (email, name) VALUES ($1, $2) RETURNING id, email, name',
  ['asha@example.com', 'Asha']
);
```

What parameters **cannot** do: they bind values, not identifiers. You cannot parameterize table names, column names, or `ASC/DESC`. For dynamic sorting use an allowlist:

```js
const SORTABLE = { name: 'name', created: 'created_at' };
const col = SORTABLE[req.query.sort] ?? 'created_at';
const dir = req.query.order === 'asc' ? 'ASC' : 'DESC';
const { rows } = await pool.query(`SELECT * FROM users ORDER BY ${col} ${dir} LIMIT $1`, [20]);
```

Or use `pg-format` / `format('%I')` for escaping identifiers.

Building dynamic WHERE clauses safely:

```js
function buildFilter(q) {
  const where = [];
  const values = [];
  if (q.email) { values.push(q.email); where.push(`email = $${values.length}`); }
  if (q.name)  { values.push(`%${q.name}%`); where.push(`name ILIKE $${values.length}`); }
  return {
    sql: where.length ? 'WHERE ' + where.join(' AND ') : '',
    values,
  };
}

const { sql, values } = buildFilter(req.query);
const { rows } = await pool.query(`SELECT * FROM users ${sql} LIMIT 50`, values);
```

`IN` lists use `ANY`:

```js
await pool.query('SELECT * FROM users WHERE id = ANY($1::int[])', [[1, 2, 3]]);
```

Prepared statements (named) let the server cache the plan:

```js
await pool.query({ name: 'get-user', text: 'SELECT * FROM users WHERE id = $1', values: [1] });
```

(Named statements do not work through PgBouncer in transaction mode unless protocol-level support is enabled.)

---

## 6. CRUD with pg in Express

```js
// src/server.js
import express from 'express';
import { pool } from './db.js';

const app = express();
app.use(express.json());

// CREATE
app.post('/users', async (req, res) => {
  const { email, name } = req.body;
  try {
    const { rows } = await pool.query(
      'INSERT INTO users (email, name) VALUES ($1, $2) RETURNING *',
      [email, name]
    );
    res.status(201).json(rows[0]);
    // { "id": 1, "email": "asha@example.com", "name": "Asha", "created_at": "2026-12-11T10:00:00.000Z" }
  } catch (err) {
    if (err.code === '23505') {           // unique_violation
      return res.status(409).json({ error: 'Email already exists' });
    }
    throw err; // Express 5 forwards this; in Express 4 use next(err)
  }
});

// READ list with pagination
app.get('/users', async (req, res) => {
  const limit = Math.min(Number(req.query.limit) || 20, 100);
  const offset = Math.max(Number(req.query.offset) || 0, 0);
  const { rows } = await pool.query(
    'SELECT id, email, name FROM users ORDER BY id LIMIT $1 OFFSET $2',
    [limit, offset]
  );
  res.json(rows);
});

// READ one
app.get('/users/:id', async (req, res) => {
  const id = Number(req.params.id);
  if (!Number.isInteger(id)) return res.status(400).json({ error: 'Invalid id' });
  const { rows } = await pool.query('SELECT * FROM users WHERE id = $1', [id]);
  if (rows.length === 0) return res.status(404).json({ error: 'Not found' });
  res.json(rows[0]);
});

// UPDATE
app.patch('/users/:id', async (req, res) => {
  const { name } = req.body;
  const { rows } = await pool.query(
    'UPDATE users SET name = COALESCE($1, name) WHERE id = $2 RETURNING *',
    [name ?? null, Number(req.params.id)]
  );
  if (!rows[0]) return res.status(404).json({ error: 'Not found' });
  res.json(rows[0]);
});

// DELETE
app.delete('/users/:id', async (req, res) => {
  const r = await pool.query('DELETE FROM users WHERE id = $1', [Number(req.params.id)]);
  if (r.rowCount === 0) return res.status(404).json({ error: 'Not found' });
  res.status(204).end();
});

app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: 'Internal Server Error' });
});

app.listen(3000);
```

Useful Postgres error codes:

| Code    | Meaning                |
| ------- | ---------------------- |
| `23505` | unique violation       |
| `23503` | foreign key violation  |
| `23502` | not-null violation     |
| `22P02` | invalid text representation (bad uuid/int) |
| `40001` | serialization failure (retry the transaction) |
| `40P01` | deadlock detected      |

`RETURNING` gives you the inserted or updated row in the same round trip, so no second SELECT is needed.

Joins by hand:

```js
const { rows } = await pool.query(`
  SELECT p.id, p.title, u.name AS author_name
  FROM posts p
  JOIN users u ON u.id = p.author_id
  WHERE p.published = true
  ORDER BY p.created_at DESC
  LIMIT 10
`);
// [ { id: 5, title: 'Hello', author_name: 'Asha' } ]
```

A repository layer keeps SQL out of route handlers:

```js
// src/repos/users.js
import { pool } from '../db.js';

export const UsersRepo = {
  async findById(id) {
    const { rows } = await pool.query('SELECT * FROM users WHERE id = $1', [id]);
    return rows[0] ?? null;
  },
  async create({ email, name }) {
    const { rows } = await pool.query(
      'INSERT INTO users (email, name) VALUES ($1, $2) RETURNING *', [email, name]);
    return rows[0];
  },
};
```

---

## 7. Transactions with pg

A transaction groups statements so they all succeed or all fail. You **must** use one dedicated client, because `pool.query` may use a different connection for each call.

```js
export async function withTransaction(fn) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const result = await fn(client);
    await client.query('COMMIT');
    return result;
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

Usage: transfer money between accounts.

```js
app.post('/transfer', async (req, res) => {
  const { from, to, amount } = req.body;
  await withTransaction(async (c) => {
    const debit = await c.query(
      'UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1',
      [amount, from]
    );
    if (debit.rowCount === 0) throw Object.assign(new Error('Insufficient funds'), { status: 422 });
    await c.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [amount, to]);
    await c.query('INSERT INTO ledger (from_id, to_id, amount) VALUES ($1,$2,$3)', [from, to, amount]);
  });
  res.json({ ok: true });
});
```

Row locking prevents lost updates when you read then write:

```sql
BEGIN;
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;  -- other transactions wait here
UPDATE accounts SET balance = balance - 50 WHERE id = 1;
COMMIT;
```

`FOR UPDATE SKIP LOCKED` is the foundation of job queues in Postgres.

Isolation levels:

| Level            | Behaviour                                      |
| ---------------- | ---------------------------------------------- |
| READ COMMITTED (default) | Each statement sees data committed before it started |
| REPEATABLE READ  | Snapshot for the whole transaction             |
| SERIALIZABLE     | As if transactions ran one after another; may fail with `40001`, so retry |

```js
await client.query('BEGIN ISOLATION LEVEL SERIALIZABLE');
```

Keep transactions short; never call external HTTP APIs inside one, because that holds locks and a pooled connection while waiting.

---

## 8. Migrations

A **migration** is a versioned script that changes the database schema. Migrations live in source control, run in order, and are recorded in a table so each runs once. Never edit the production schema by hand.

Plain SQL migrations with `node-pg-migrate`:

```bash
npm install -D node-pg-migrate
npx node-pg-migrate create add-posts-table
```

`migrations/1733900000000_add-posts-table.js`:

```js
export const up = (pgm) => {
  pgm.createTable('posts', {
    id: 'id',
    title: { type: 'text', notNull: true },
    author_id: { type: 'integer', notNull: true, references: 'users', onDelete: 'CASCADE' },
    created_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
  });
  pgm.createIndex('posts', 'author_id');
};

export const down = (pgm) => {
  pgm.dropTable('posts');
};
```

Run:

```bash
DATABASE_URL=postgresql://... npx node-pg-migrate up
# > Migrating files:
# > - 1733900000000_add-posts-table
# ### MIGRATION 1733900000000_add-posts-table (UP) ###
# Migrations complete!
npx node-pg-migrate down 1   # revert the last one
```

Rules for safe migrations:

1. **Never modify a migration that has already run** elsewhere; add a new one.
2. Make changes **backward compatible** so old and new app versions work during a rolling deploy (expand, migrate, contract):
   - Expand: add a nullable column.
   - Migrate: backfill data and deploy code that writes both.
   - Contract: later, drop the old column.
3. Avoid long locks on big tables: `CREATE INDEX CONCURRENTLY`, add columns without volatile defaults, add `NOT NULL` via a check constraint first.
4. Run migrations as a separate deploy step, not on every app instance boot, to avoid races.
5. Test migrations against a copy of production-like data.

Other tools: Prisma Migrate, Drizzle Kit, Knex migrations, Flyway, Atlas.

---

## 9. Introducing Prisma

**Prisma** is a modern ORM/toolkit made of:

- **Prisma Schema**: one file describing your models
- **Prisma Client**: an auto-generated, fully type-safe query builder
- **Prisma Migrate**: generates and runs SQL migrations from schema changes
- **Prisma Studio**: a GUI to browse data

Why use it: less boilerplate than raw SQL, excellent autocomplete, relations handled for you, and a schema that is the single source of truth.

Setup:

```bash
npm install express @prisma/client
npm install -D prisma
npx prisma init --datasource-provider postgresql
# creates prisma/schema.prisma and a .env with DATABASE_URL
```

Workflow:

```bash
npx prisma migrate dev --name init   # create + apply migration in development, regenerates client
npx prisma generate                  # regenerate the client only
npx prisma migrate deploy            # apply pending migrations in CI/production
npx prisma studio                    # open the GUI
```

Create one shared client instance:

```js
// src/prisma.js
import { PrismaClient } from '@prisma/client';

export const prisma = new PrismaClient({
  log: process.env.NODE_ENV === 'production' ? ['error'] : ['query', 'warn', 'error'],
});
```

One instance per process: each `PrismaClient` opens its own pool. Creating a client per request exhausts connections. (In dev with hot reload, attach it to `globalThis` to avoid duplicates.)

---

## 10. The Prisma schema

`prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum Role {
  USER
  ADMIN
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  role      Role     @default(USER)
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  posts   Post[]
  profile Profile?

  @@map("users")
}

model Profile {
  id     Int     @id @default(autoincrement())
  bio    String?
  user   User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  userId Int     @unique @map("user_id")
}

model Post {
  id        Int        @id @default(autoincrement())
  title     String
  body      String     @default("")
  published Boolean    @default(false)
  author    User       @relation(fields: [authorId], references: [id], onDelete: Cascade)
  authorId  Int        @map("author_id")
  tags      Tag[]
  createdAt DateTime   @default(now()) @map("created_at")

  @@index([authorId])
  @@map("posts")
}

model Tag {
  id    Int    @id @default(autoincrement())
  name  String @unique
  posts Post[]
}
```

Attributes you will use most:

| Attribute        | Meaning                                  |
| ---------------- | ---------------------------------------- |
| `@id`            | Primary key                              |
| `@default(...)`  | Default (`autoincrement()`, `now()`, `uuid()`, `cuid()`) |
| `@unique`        | Unique constraint                        |
| `@updatedAt`     | Auto-set on update                       |
| `@map("col")`    | Column name in DB                        |
| `@@map("table")` | Table name in DB                         |
| `@@index([a,b])` | Composite index                          |
| `@@unique([a,b])`| Composite unique                         |
| `@relation`      | Defines foreign key side                 |

`?` makes a field optional (nullable); `[]` makes it a list (the "many" side, which has no column).

The relations above:

- `User` to `Post`: one-to-many (the foreign key `authorId` lives in `Post`)
- `User` to `Profile`: one-to-one (`userId @unique`)
- `Post` to `Tag`: implicit many-to-many (Prisma creates a hidden join table `_PostToTag`). Use an explicit join model when the relation needs extra columns.

After editing the schema run `npx prisma migrate dev` to create the SQL migration and regenerate the client. Generated SQL is saved in `prisma/migrations/<timestamp>_name/migration.sql`, so review it before committing.

---

## 11. Prisma Client CRUD

Create:

```js
const user = await prisma.user.create({
  data: { email: 'asha@example.com', name: 'Asha' },
});
console.log(user);
// { id: 1, email: 'asha@example.com', name: 'Asha', role: 'USER',
//   createdAt: 2026-12-11T10:00:00.000Z, updatedAt: 2026-12-11T10:00:00.000Z }

await prisma.user.createMany({
  data: [{ email: 'a@x.com', name: 'A' }, { email: 'b@x.com', name: 'B' }],
  skipDuplicates: true,
});
```

Read:

```js
await prisma.user.findMany();
await prisma.user.findUnique({ where: { id: 1 } });          // only on unique fields; null if none
await prisma.user.findUniqueOrThrow({ where: { email } });  // throws P2025 if missing
await prisma.user.findFirst({ where: { name: { startsWith: 'A' } } });

await prisma.user.findMany({
  where: {
    OR: [{ role: 'ADMIN' }, { name: { contains: 'a', mode: 'insensitive' } }],
    createdAt: { gte: new Date('2026-01-01') },
  },
  select: { id: true, email: true },       // choose columns
  orderBy: [{ createdAt: 'desc' }, { id: 'desc' }],
  take: 10,
  skip: 0,
});

await prisma.user.count({ where: { role: 'USER' } });
```

Update:

```js
await prisma.user.update({ where: { id: 1 }, data: { name: 'New' } });
await prisma.user.updateMany({ where: { role: 'USER' }, data: { name: 'x' } });
await prisma.post.update({ where: { id: 3 }, data: { views: { increment: 1 } } }); // atomic

// Upsert
await prisma.user.upsert({
  where: { email: 'a@x.com' },
  update: { name: 'Updated' },
  create: { email: 'a@x.com', name: 'Created' },
});
```

Delete:

```js
await prisma.user.delete({ where: { id: 1 } });         // throws P2025 if not found
await prisma.user.deleteMany({ where: { role: 'USER' } });
```

Error codes (class `Prisma.PrismaClientKnownRequestError`):

| Code    | Meaning                              |
| ------- | ------------------------------------ |
| `P2002` | Unique constraint failed             |
| `P2003` | Foreign key constraint failed        |
| `P2025` | Record to update/delete not found    |

Express routes with error mapping:

```js
import express from 'express';
import { Prisma } from '@prisma/client';
import { prisma } from './prisma.js';

const app = express();
app.use(express.json());

app.post('/users', async (req, res) => {
  const { email, name } = req.body;
  const user = await prisma.user.create({ data: { email, name } });
  res.status(201).json(user);
});

app.get('/users/:id', async (req, res) => {
  const user = await prisma.user.findUnique({
    where: { id: Number(req.params.id) },
    select: { id: true, email: true, name: true },
  });
  if (!user) return res.status(404).json({ error: 'Not found' });
  res.json(user);
});

app.use((err, req, res, next) => {
  if (err instanceof Prisma.PrismaClientKnownRequestError) {
    if (err.code === 'P2002') return res.status(409).json({ error: 'Already exists', target: err.meta?.target });
    if (err.code === 'P2025') return res.status(404).json({ error: 'Not found' });
  }
  console.error(err);
  res.status(500).json({ error: 'Internal Server Error' });
});

process.on('SIGTERM', async () => { await prisma.$disconnect(); process.exit(0); });
app.listen(3000);
```

Only `select` or `include` the data you need; never return a whole user object if it contains a password hash.

Cursor pagination:

```js
const page = await prisma.post.findMany({
  take: 10,
  skip: 1,                      // skip the cursor row itself
  cursor: { id: lastSeenId },
  orderBy: { id: 'asc' },
});
```

---

## 12. Relations in Prisma

Create with a nested write (all in one transaction):

```js
const user = await prisma.user.create({
  data: {
    email: 'asha@example.com',
    name: 'Asha',
    profile: { create: { bio: 'Developer' } },
    posts: {
      create: [
        { title: 'First', tags: { connectOrCreate: { where: { name: 'node' }, create: { name: 'node' } } } },
        { title: 'Second' },
      ],
    },
  },
  include: { posts: true, profile: true },
});
```

Nested write operations: `create`, `connect`, `connectOrCreate`, `disconnect`, `set`, `update`, `upsert`, `delete`.

Load relations with `include` or `select`:

```js
const posts = await prisma.post.findMany({
  where: { published: true },
  include: {
    author: { select: { id: true, name: true } },
    tags: true,
  },
  orderBy: { createdAt: 'desc' },
  take: 10,
});
console.log(posts[0]);
// {
//   id: 1, title: 'First', published: true, authorId: 1, ...,
//   author: { id: 1, name: 'Asha' },
//   tags: [ { id: 1, name: 'node' } ]
// }
```

Filter by relations:

```js
// users who have at least one published post
await prisma.user.findMany({ where: { posts: { some: { published: true } } } });
// users with no posts
await prisma.user.findMany({ where: { posts: { none: {} } } });
// posts whose author is admin
await prisma.post.findMany({ where: { author: { role: 'ADMIN' } } });
```

Counts of related rows without loading them:

```js
const users = await prisma.user.findMany({
  select: { name: true, _count: { select: { posts: true } } },
});
// [ { name: 'Asha', _count: { posts: 2 } } ]
```

Explicit many-to-many (when the join has its own data):

```prisma
model Enrollment {
  student   User   @relation(fields: [studentId], references: [id])
  studentId Int
  course    Course @relation(fields: [courseId], references: [id])
  courseId  Int
  grade     String?
  @@id([studentId, courseId])
}
```

Referential actions (`onDelete`): `Cascade` (delete children), `Restrict` (block deletion), `SetNull`, `NoAction`. Choose deliberately: cascade is convenient but can remove a lot of data.

Aggregations and grouping:

```js
const stats = await prisma.post.groupBy({
  by: ['authorId'],
  _count: { _all: true },
  _max: { createdAt: true },
  having: { id: { _count: { gt: 1 } } },
});
// [ { authorId: 1, _count: { _all: 3 }, _max: { createdAt: 2026-12-10T... } } ]
```

---

## 13. Prisma transactions

Prisma has three levels of atomicity.

1. **Nested writes** (shown above) are automatically atomic.

2. **Batch (sequential) transactions**: an array of independent operations.

```js
const [post, count] = await prisma.$transaction([
  prisma.post.create({ data: { title: 'x', authorId: 1 } }),
  prisma.post.count(),
]);
```

3. **Interactive transactions**: arbitrary logic with reads and writes.

```js
async function transfer(fromId, toId, amount) {
  return prisma.$transaction(async (tx) => {
    const from = await tx.account.update({
      where: { id: fromId },
      data: { balance: { decrement: amount } },
    });
    if (from.balance < 0) throw new Error('Insufficient funds'); // throwing rolls back

    await tx.account.update({
      where: { id: toId },
      data: { balance: { increment: amount } },
    });
    return tx.ledger.create({ data: { fromId, toId, amount } });
  }, {
    maxWait: 5000,   // wait for a connection
    timeout: 10000,  // max duration (default 5s)
    isolationLevel: Prisma.TransactionIsolationLevel.Serializable,
  });
}
```

Rules:

- Use `tx`, never the outer `prisma`, inside the callback.
- Keep transactions short; no network calls inside.
- Prefer atomic operators (`increment`, `decrement`) over read-modify-write.
- With `Serializable`, catch error `P2034` (write conflict or deadlock) and retry.

```js
async function retry(fn, tries = 3) {
  for (let i = 0; ; i++) {
    try { return await fn(); }
    catch (e) {
      if (e.code === 'P2034' && i < tries - 1) continue;
      throw e;
    }
  }
}
```

---

## 14. The N+1 problem

N+1 means: 1 query to fetch a list, then N more queries (one per item) to fetch related data. It is the classic ORM performance trap.

Bad:

```js
const posts = await prisma.post.findMany();               // 1 query
for (const post of posts) {
  post.author = await prisma.user.findUnique({            // N queries
    where: { id: post.authorId },
  });
}
// 100 posts = 101 queries
```

Fix 1: let the ORM load the relation in a batch.

```js
const posts = await prisma.post.findMany({ include: { author: true } });
// 2 queries total (Prisma batches: SELECT posts; SELECT users WHERE id IN (...))
```

Fix 2: manual batching with `in`.

```js
const posts = await prisma.post.findMany();
const ids = [...new Set(posts.map(p => p.authorId))];
const authors = await prisma.user.findMany({ where: { id: { in: ids } } });
const byId = new Map(authors.map(a => [a.id, a]));
const result = posts.map(p => ({ ...p, author: byId.get(p.authorId) }));
```

Fix 3: one SQL join with `pg`.

```sql
SELECT p.*, u.name AS author_name FROM posts p JOIN users u ON u.id = p.author_id;
```

Fix 4: in GraphQL APIs use **DataLoader** to batch and cache per request.

Detect N+1: enable query logging and look for repeated near-identical queries.

```js
const prisma = new PrismaClient({ log: ['query'] });
// prisma:query SELECT ... FROM "users" WHERE "id" = $1
// prisma:query SELECT ... FROM "users" WHERE "id" = $1   <- repeated: smell
```

Over-fetching is the opposite problem: `include` of big relations returns lots of data. Use `select` and `take` to limit.

---

## 15. Raw SQL and performance tuning

When the query builder is not enough, Prisma allows raw SQL using tagged templates, which are **parameterized automatically**:

```js
const minPosts = 3;
const rows = await prisma.$queryRaw`
  SELECT u.id, u.name, COUNT(p.id)::int AS posts
  FROM users u JOIN posts p ON p.author_id = u.id
  GROUP BY u.id HAVING COUNT(p.id) >= ${minPosts}
`;
// [ { id: 1, name: 'Asha', posts: 4 } ]

await prisma.$executeRaw`UPDATE posts SET published = true WHERE id = ${id}`;
```

Danger: `$queryRawUnsafe(string)` and building a template with string concatenation reintroduce SQL injection. Prefer the tagged template, or `Prisma.sql` and `Prisma.join` for dynamic parts:

```js
import { Prisma } from '@prisma/client';
const ids = [1, 2, 3];
await prisma.$queryRaw`SELECT * FROM users WHERE id IN (${Prisma.join(ids)})`;
```

Performance checklist:

1. **Index** columns used in `WHERE`, `JOIN`, and `ORDER BY` (foreign keys are not indexed automatically in Postgres).
2. Use `EXPLAIN ANALYZE` to see the plan:

```sql
EXPLAIN ANALYZE SELECT * FROM posts WHERE author_id = 1 ORDER BY created_at DESC LIMIT 10;
-- Index Scan using idx_posts_author_id ... (good)
-- Seq Scan on posts ... (bad on big tables)
```

3. Prefer **keyset pagination** over big `OFFSET`s.
4. Select only needed columns.
5. Use connection pooling and set `connection_limit` in the URL: `?connection_limit=10&pool_timeout=10`.
6. Add composite indexes matching query patterns: `@@index([authorId, createdAt])`.
7. Use `pg_stat_statements` in production to find slow queries.
8. Cache hot, rarely-changing reads (Redis).

---

## 16. Comparing Prisma, Drizzle, and Sequelize

| Aspect              | Prisma                          | Drizzle                          | Sequelize                      |
| ------------------- | ------------------------------- | -------------------------------- | ------------------------------ |
| Style               | Schema DSL + generated client   | SQL-like TypeScript builder      | Classic ORM (Active Record-ish) |
| Schema defined in   | `schema.prisma`                 | TypeScript files                 | JS/TS model classes            |
| Type safety         | Excellent (generated)           | Excellent (inferred)             | Weaker, bolted on              |
| Migrations          | Prisma Migrate                  | Drizzle Kit                      | sequelize-cli                  |
| Raw SQL control     | Limited but available           | Very close to SQL                | Available                      |
| Learning curve      | Gentle                          | Needs SQL knowledge              | Moderate                       |
| Bundle and runtime  | Heavier (query engine; lighter in recent versions) | Very light, edge-friendly | Medium                  |
| Relations           | Nested includes                 | Relational queries or joins      | `include` associations         |
| Maturity            | Large community                 | Newer, fast growing              | Oldest, huge legacy usage      |

The same query three ways: "latest 10 published posts with their author name."

Prisma:

```js
const posts = await prisma.post.findMany({
  where: { published: true },
  include: { author: { select: { name: true } } },
  orderBy: { createdAt: 'desc' },
  take: 10,
});
```

Drizzle:

```js
import { eq, desc } from 'drizzle-orm';
import { posts, users } from './schema.js';

const rows = await db
  .select({ id: posts.id, title: posts.title, author: users.name })
  .from(posts)
  .innerJoin(users, eq(users.id, posts.authorId))
  .where(eq(posts.published, true))
  .orderBy(desc(posts.createdAt))
  .limit(10);
```

Sequelize:

```js
const rows = await Post.findAll({
  where: { published: true },
  include: [{ model: User, as: 'author', attributes: ['name'] }],
  order: [['createdAt', 'DESC']],
  limit: 10,
});
```

Plain `pg`: fastest and most transparent, but you handle mapping, typing, and dynamic query building yourself. A query builder such as **Knex** or **Kysely** sits between raw SQL and a full ORM.

How to choose:

- Want productivity and a great developer experience: **Prisma**.
- Comfortable in SQL, want thin and edge-ready: **Drizzle** or **Kysely**.
- Existing codebase already on Sequelize: keep it, migrate gradually if needed.
- Heavy reporting or unusual SQL: use raw SQL for those parts regardless of ORM.

ORMs are not a replacement for understanding SQL. Always inspect the generated queries for hot paths.

---

## 17. Production checklist

- Use environment variables for `DATABASE_URL`; never commit secrets.
- Run `prisma migrate deploy` (not `migrate dev`) in CI/CD.
- Use TLS to the database (`sslmode=require`).
- Create a **least-privilege** database user for the app (no DROP, no superuser).
- Size pools so that `instances x max` stays under the database limit; add PgBouncer if needed.
- Set statement timeouts: `SET statement_timeout = '5s'` or `options: '-c statement_timeout=5000'` in the pool config.
- Handle unique, foreign key, and not-found errors and map them to 409/422/404.
- Add indexes for foreign keys and common filters; verify with `EXPLAIN`.
- Take automated backups and rehearse restores.
- Health endpoint: `SELECT 1` through the pool.

```js
app.get('/health', async (req, res) => {
  try {
    await pool.query('SELECT 1');
    res.json({ db: 'up' });
  } catch {
    res.status(503).json({ db: 'down' });
  }
});
```

Testing: run migrations against a throwaway database (Docker or Testcontainers) and wrap each test in a transaction or truncate tables between tests.

---

## Quick Cheat Sheet

```js
// pg
const pool = new pg.Pool({ connectionString, max: 10 });
await pool.query('SELECT * FROM users WHERE id = $1', [id]);   // always parameterize
const c = await pool.connect(); try { ... } finally { c.release(); }

// pg transaction
BEGIN -> work on SAME client -> COMMIT | ROLLBACK (in catch) -> release

// Prisma commands
npx prisma migrate dev --name x   // dev: create + apply + generate
npx prisma migrate deploy         // prod: apply only
npx prisma generate               // regenerate client
npx prisma studio

// Prisma client
prisma.user.findMany({ where, select, include, orderBy, take, skip, cursor })
prisma.user.create({ data })      prisma.user.update({ where, data })
prisma.user.upsert({ where, create, update })
prisma.$transaction([ ...ops ])   prisma.$transaction(async (tx) => { ... })
prisma.$queryRaw`SELECT ... ${value}`
```

| Problem                   | Solution                                   |
| ------------------------- | ------------------------------------------ |
| SQL injection             | Parameters (`$1`) or tagged templates      |
| Pool exhaustion           | Always `release()`, one shared pool/client |
| N+1 queries               | `include`, batching with `IN`, joins       |
| Slow deep pagination      | Keyset (cursor) pagination                 |
| Schema drift              | Migrations in version control              |
| Lost update               | Atomic operators or `SELECT ... FOR UPDATE`|

Common error codes: pg `23505` unique, `23503` foreign key; Prisma `P2002`, `P2003`, `P2025`.

---

## Practice Questions

1. Why should you use a connection pool instead of opening a connection per request?

<details><summary>Answer</summary>

Connecting is slow (TCP, TLS, authentication) and databases cap concurrent connections. A pool reuses a limited set of open connections, which lowers latency and protects the database from overload.
</details>

2. What is wrong with this code and how do you fix it? `pool.query("SELECT * FROM users WHERE name = '" + name + "'")`

<details><summary>Answer</summary>

It concatenates user input into SQL, enabling SQL injection. Use a parameterized query: `pool.query('SELECT * FROM users WHERE name = $1', [name])`.
</details>

3. Why must a pg transaction use `pool.connect()` rather than `pool.query()`?

<details><summary>Answer</summary>

`pool.query` may run each call on a different connection, but BEGIN, the statements, and COMMIT must all occur on the same connection. `pool.connect()` gives one dedicated client, which you must release in `finally`.
</details>

4. Can you parameterize a column name or `ORDER BY` direction? What do you do instead?

<details><summary>Answer</summary>

No, parameters bind values only. Use an allowlist mapping (for example an object of permitted sort columns) or an identifier-escaping helper, then interpolate only the validated result.
</details>

5. Explain the expand, migrate, contract pattern.

<details><summary>Answer</summary>

To change a schema without downtime: first add new structures in a backward-compatible way (expand), backfill and deploy code that uses both (migrate), and finally remove the old structures once nothing uses them (contract).
</details>

6. What is the difference between `prisma migrate dev` and `prisma migrate deploy`?

<details><summary>Answer</summary>

`migrate dev` is for development: it creates new migrations from schema changes, applies them, can reset the dev database, and regenerates the client. `migrate deploy` only applies existing, committed migrations and is safe for CI and production.
</details>

7. What is the N+1 problem and how does Prisma help avoid it?

<details><summary>Answer</summary>

One query loads N parents and then N more queries load each parent's relation. With `include` or `select` on relations Prisma loads them in a fixed small number of queries. You can also batch manually with `where: { id: { in: ids } }`.
</details>

8. When would you use an interactive transaction rather than a batch `$transaction([...])`?

<details><summary>Answer</summary>

When later operations depend on the results of earlier ones or you need conditional logic (for example check a balance, then debit). Batch transactions run independent operations with no logic in between.
</details>

9. Why create only one `PrismaClient` per process?

<details><summary>Answer</summary>

Each client creates its own connection pool. Many instances (for example one per request) quickly exhaust database connections and hurt performance.
</details>

10. Give two situations where you would choose Drizzle or raw SQL over Prisma.

<details><summary>Answer</summary>

When you need precise control over complex SQL (window functions, CTEs, heavy reporting), when you want a lightweight runtime for edge or serverless environments, or when your team prefers SQL-like code with type inference over a generated client.
</details>
