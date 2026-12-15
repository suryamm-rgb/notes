# Next.js Database Integration

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Where Data Code Lives in Next.js](#1-where-data-code-lives-in-nextjs)
2. [Choosing a Database and Access Tool](#2-choosing-a-database-and-access-tool)
3. [Prisma with PostgreSQL: Setup](#3-prisma-with-postgresql-setup)
4. [The Prisma Client Singleton for Hot Reload](#4-the-prisma-client-singleton-for-hot-reload)
5. [Querying in Server Components and Actions](#5-querying-in-server-components-and-actions)
6. [server-only and Keeping Secrets Off the Client](#6-server-only-and-keeping-secrets-off-the-client)
7. [DTOs and Shaping Data](#7-dtos-and-shaping-data)
8. [Transactions](#8-transactions)
9. [Connection Pooling and Serverless](#9-connection-pooling-and-serverless)
10. [Migrations and Seeding](#10-migrations-and-seeding)
11. [MongoDB and Mongoose Pointer](#11-mongodb-and-mongoose-pointer)
12. [Drizzle ORM](#12-drizzle-orm)
13. [Environment Secrets and Configuration](#13-environment-secrets-and-configuration)
14. [Caching, Revalidation and Database Data](#14-caching-revalidation-and-database-data)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. Where Data Code Lives in Next.js

In the Pages Router you fetched data in `getServerSideProps` and exposed APIs under `pages/api`. In the App Router, **Server Components can talk to the database directly**. There is no need for an API layer between your page and your data.

```tsx
// app/posts/page.tsx  (Server Component by default)
import { db } from "@/lib/db";

export default async function PostsPage() {
  const posts = await db.post.findMany({ orderBy: { createdAt: "desc" } });

  return (
    <ul>
      {posts.map((p) => (
        <li key={p.id}>{p.title}</li>
      ))}
    </ul>
  );
}
```

The query runs on the server; the browser only receives HTML (and the RSC payload). Your database credentials and driver never reach the client.

### The places where database code is valid

| Place | Use for |
|---|---|
| Server Components (pages, layouts) | Reads that render UI |
| Server Actions (`"use server"`) | Writes triggered by forms or events |
| Route Handlers (`app/api/**/route.ts`) | Public JSON APIs, webhooks, mobile clients |
| Middleware | Almost never (edge, latency) |
| Client Components | **Never.** They run in the browser |

### Recommended structure

```
app/
  posts/page.tsx
  actions/posts.ts        <- Server Actions (mutations)
lib/
  db.ts                   <- the single database client
  data/
    posts.ts              <- data access functions (reads), server-only
    users.ts
  dto/
    post.ts               <- shape types and mappers
prisma/
  schema.prisma
  migrations/
  seed.ts
```

The rule: **components call functions from `lib/data/*`; only those functions touch `db`.** That gives one place for authorization checks, caching, and shape control (see note 12, the data access layer pattern).

### Reads vs writes

- **Reads**: call data functions directly in Server Components. Wrap with `cache()` from React to dedupe per request, and `unstable_cache` / `"use cache"` for cross-request caching (section 14).
- **Writes**: use Server Actions or Route Handlers, then `revalidatePath` / `revalidateTag` so cached pages refresh.

---

## 2. Choosing a Database and Access Tool

### Databases

| Type | Examples | Good for |
|---|---|---|
| Relational (SQL) | PostgreSQL, MySQL, SQLite | Structured data, joins, transactions. PostgreSQL is the default choice. |
| Document | MongoDB | Flexible schemas, nested documents |
| Key-value | Redis, Upstash, Vercel KV | Cache, sessions, rate limiting |
| Serverless SQL | Neon, Supabase, PlanetScale, Turso | Managed, scales to zero, HTTP-friendly drivers |

### Access tools

| Tool | Style | Notes |
|---|---|---|
| **Prisma** | Schema-first ORM, generated typed client | Best DX, migrations built in, heavier |
| **Drizzle** | TypeScript-first, SQL-like query builder | Light, edge-friendly, schema in TS |
| **Kysely** | Typed query builder | No ORM features |
| **Mongoose** | ODM for MongoDB | Schemas and models |
| Raw driver (`pg`, `postgres`, `mysql2`) | Hand-written SQL | Maximum control |
| Supabase client | REST/RPC over Postgres | Pairs with RLS |

This note uses **Prisma + PostgreSQL** as the main example, then compares Drizzle and Mongoose.

---

## 3. Prisma with PostgreSQL: Setup

### Install

```bash
npm install prisma --save-dev
npm install @prisma/client
npx prisma init --datasource-provider postgresql
```

This creates `prisma/schema.prisma` and adds `DATABASE_URL` to `.env`.

### Local Postgres quickly

```bash
docker run --name pg -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=app -p 5432:5432 -d postgres:16
```

```bash
# .env
DATABASE_URL="postgresql://postgres:secret@localhost:5432/app?schema=public"
```

Or use a hosted free tier (Neon, Supabase, Railway) and paste its connection string.

### Define models

```prisma
// prisma/schema.prisma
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
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  password  String
  role      Role     @default(USER)
  posts     Post[]
  createdAt DateTime @default(now())
}

model Post {
  id        String   @id @default(cuid())
  title     String
  slug      String   @unique
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id], onDelete: Cascade)
  authorId  String
  tags      Tag[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([authorId])
}

model Tag {
  id    String @id @default(cuid())
  name  String @unique
  posts Post[]
}
```

### Create tables and the client

```bash
npx prisma migrate dev --name init   # creates SQL migration, applies it, runs generate
npx prisma generate                  # regenerates the typed client
npx prisma studio                    # GUI at localhost:5555
```

After any schema change, run `migrate dev` again (development) or `migrate deploy` (production, section 10). Run `prisma generate` in your build too, so deployments have the client:

```json
// package.json
{
  "scripts": {
    "postinstall": "prisma generate",
    "build": "prisma generate && next build"
  }
}
```

Without this, hosts that cache `node_modules` serve an outdated generated client.

---

## 4. The Prisma Client Singleton for Hot Reload

### The problem

In development, Next.js hot-reloads modules on every save. If `lib/db.ts` does `new PrismaClient()` at module top level, each reload creates **another** client with its own connection pool. After a few edits Postgres says:

```
Error: Too many connections / remaining connection slots are reserved
```

### The fix: store the instance on `globalThis`

`globalThis` survives module reloads, so you reuse one client.

```ts
// lib/db.ts
import "server-only";
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const db =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === "development" ? ["query", "error", "warn"] : ["error"],
  });

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = db;
}
```

Why this shape:

- `??` reuses the existing client if it is already on `globalThis`.
- In production there is no hot reload, so a plain module-level instance is enough, and we skip polluting globals.
- The same pattern applies to **any** stateful client: Mongoose connection, `pg.Pool`, Redis client, and so on.

### Using it

```ts
import { db } from "@/lib/db";
const users = await db.user.findMany();
```

### Same pattern for Mongoose (cached connection)

```ts
// lib/mongoose.ts
import "server-only";
import mongoose from "mongoose";

const MONGODB_URI = process.env.MONGODB_URI!;

type Cache = { conn: typeof mongoose | null; promise: Promise<typeof mongoose> | null };
const globalCache = globalThis as unknown as { mongoose?: Cache };
const cached: Cache = (globalCache.mongoose ??= { conn: null, promise: null });

export async function connectDB() {
  if (cached.conn) return cached.conn;
  cached.promise ??= mongoose.connect(MONGODB_URI, { bufferCommands: false });
  cached.conn = await cached.promise;
  return cached.conn;
}
```

Caching the **promise** (not just the connection) prevents two parallel requests from opening two connections during start-up.

---

## 5. Querying in Server Components and Actions

### Reading with relations and filters

```tsx
// app/blog/page.tsx
import { db } from "@/lib/db";

export default async function BlogPage({
  searchParams,
}: {
  searchParams: Promise<{ q?: string; page?: string }>;
}) {
  const { q = "", page = "1" } = await searchParams;
  const take = 10;
  const skip = (Number(page) - 1) * take;

  const [posts, total] = await Promise.all([
    db.post.findMany({
      where: {
        published: true,
        title: { contains: q, mode: "insensitive" },
      },
      include: { author: { select: { name: true } }, tags: true },
      orderBy: { createdAt: "desc" },
      take,
      skip,
    }),
    db.post.count({ where: { published: true, title: { contains: q, mode: "insensitive" } } }),
  ]);

  return (
    <>
      {posts.map((p) => (
        <article key={p.id}>
          <h2>{p.title}</h2>
          <p>by {p.author.name}</p>
        </article>
      ))}
      <p>{total} results</p>
    </>
  );
}
```

`Promise.all` runs the independent queries in parallel; do not `await` them one after another (a "waterfall").

### Writing with a Server Action

```ts
// app/actions/posts.ts
"use server";

import { z } from "zod";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { verifySession } from "@/lib/dal";

const CreatePost = z.object({
  title: z.string().min(3).max(120),
  content: z.string().max(10000).optional(),
});

export async function createPost(prev: unknown, formData: FormData) {
  const { userId } = await verifySession();

  const parsed = CreatePost.safeParse({
    title: formData.get("title"),
    content: formData.get("content"),
  });
  if (!parsed.success) {
    return { errors: parsed.error.flatten().fieldErrors };
  }

  const slug = parsed.data.title.toLowerCase().replace(/[^a-z0-9]+/g, "-");

  await db.post.create({
    data: { ...parsed.data, slug, authorId: userId },
  });

  revalidatePath("/blog");
  redirect("/blog");
}
```

Every action: authenticate, validate, mutate, revalidate. Do not trust anything from `formData` (including hidden fields like `authorId`).

### Update and delete with ownership checks

```ts
export async function deletePost(id: string) {
  const { userId } = await verifySession();

  // deleteMany lets you add the ownership filter in the same query
  const { count } = await db.post.deleteMany({ where: { id, authorId: userId } });
  if (count === 0) throw new Error("Not found or not yours");

  revalidatePath("/blog");
}
```

### Route Handler for an external client

```ts
// app/api/posts/route.ts
import { NextResponse } from "next/server";
import { db } from "@/lib/db";

export async function GET(req: Request) {
  const { searchParams } = new URL(req.url);
  const limit = Math.min(Number(searchParams.get("limit") ?? 20), 100);

  const posts = await db.post.findMany({
    where: { published: true },
    select: { id: true, title: true, slug: true },
    take: limit,
  });
  return NextResponse.json(posts);
}
```

Use route handlers when something other than your own React tree (mobile app, webhook, third party) needs HTTP access. For your own UI, prefer Server Components and Server Actions.

### Avoiding N+1 queries

```ts
// Bad: one query per post
for (const post of posts) {
  post.author = await db.user.findUnique({ where: { id: post.authorId } });
}

// Good: include (join) or batch with `in`
const posts = await db.post.findMany({ include: { author: true } });
```

### Dedupe with React cache

```ts
import { cache } from "react";

export const getPostBySlug = cache(async (slug: string) => {
  return db.post.findUnique({ where: { slug } });
});
```

Calling `getPostBySlug` from both `generateMetadata` and the page runs one query per request (see note 11).

---

## 6. server-only and Keeping Secrets Off the Client

Any module reachable from a Client Component is bundled for the browser. If it contains `process.env.DATABASE_URL` or imports Prisma, you risk leaking secrets or crashing the build. Mark server modules explicitly:

```bash
npm install server-only
```

```ts
// lib/db.ts
import "server-only";
```

Now if a Client Component (directly or transitively) imports this file, the **build fails** with a clear error: "You're importing a component that needs server-only...".

### Complementary: client-only

```ts
import "client-only"; // module that must only run in the browser (uses window)
```

### Environment variables

Only variables prefixed `NEXT_PUBLIC_` are inlined into client bundles. A plain `DATABASE_URL` is `undefined` in the browser, so you would not leak it, but `server-only` turns the silent bug into an explicit error. See note 15 for env files.

### Taint API (experimental)

React's taint APIs help prevent specific objects or values from being passed to client components:

```ts
// next.config.ts: experimental: { taint: true }
import { experimental_taintObjectReference, experimental_taintUniqueValue } from "react";

experimental_taintObjectReference("Do not pass user records to the client", user);
experimental_taintUniqueValue("Do not pass the key to the client", process, process.env.SECRET_KEY);
```

Treat it as a safety net, not a replacement for DTOs.

---

## 7. DTOs and Shaping Data

A **Data Transfer Object (DTO)** is the exact shape you return from your data layer to components, actions, or APIs. It prevents leaking columns such as `password`, internal flags, or other users' data.

### The danger

```tsx
// Server Component passes full DB record to a Client Component
const user = await db.user.findUnique({ where: { id } });
return <ProfileClient user={user} />; // password hash is now in the HTML/RSC payload
```

Props to Client Components are **serialized into the page**. Anything in the object is visible to the user in the browser.

### Option 1: select only what you need

```ts
const user = await db.user.findUnique({
  where: { id },
  select: { id: true, name: true, email: true },
});
```

### Option 2: explicit DTO mapper functions

```ts
// lib/dto/user.ts
import "server-only";
import type { User } from "@prisma/client";

export type UserDTO = {
  id: string;
  displayName: string;
  avatarUrl: string;
  isAdmin?: boolean;
};

export function toUserDTO(user: User, viewer: { id: string; role: string } | null): UserDTO {
  return {
    id: user.id,
    displayName: user.name ?? user.email.split("@")[0],
    avatarUrl: `/avatars/${user.id}.png`,
    // Field-level authorization: only admins see the role flag
    isAdmin: viewer?.role === "ADMIN" ? user.role === "ADMIN" : undefined,
  };
}
```

```ts
// lib/data/users.ts
import "server-only";
import { cache } from "react";
import { db } from "@/lib/db";
import { getSession } from "@/lib/dal";
import { toUserDTO } from "@/lib/dto/user";

export const getUserProfile = cache(async (id: string) => {
  const [user, viewer] = await Promise.all([
    db.user.findUnique({ where: { id } }),
    getSession(),
  ]);
  if (!user) return null;
  return toUserDTO(user, viewer ? { id: viewer.userId, role: viewer.role } : null);
});
```

### Option 3: Prisma validators to type selects

```ts
import { Prisma } from "@prisma/client";

const postCard = Prisma.validator<Prisma.PostDefaultArgs>()({
  select: { id: true, title: true, slug: true, author: { select: { name: true } } },
});
export type PostCard = Prisma.PostGetPayload<typeof postCard>;

export const getPostCards = () => db.post.findMany({ ...postCard, where: { published: true } });
```

### Serialization gotchas

Data crossing from a Server Component to a Client Component must be serializable. These need care:

| Type | Issue | Fix |
|---|---|---|
| `Date` | Supported by React 19 RSC, but JSON APIs turn it into strings | Format on the server or pass ISO strings |
| `BigInt` | Not JSON serializable in route handlers | Convert to `string` |
| `Decimal` (Prisma money) | Class instance, not plain object | `.toString()` or `.toNumber()` |
| Class instances, functions | Not serializable props | Map to plain objects |
| `ObjectId` (Mongoose) | Object | `String(doc._id)` or `.lean()` plus mapping |

```ts
// Money: never use floats; store integer cents or Decimal
price: Number(product.priceCents) / 100,
```

---

## 8. Transactions

A transaction groups operations so they **all succeed or all fail**. Use it when partial success would leave inconsistent data (transfer money, create an order with items and decrement stock).

### Nested writes (implicitly transactional)

```ts
await db.order.create({
  data: {
    userId,
    items: {
      create: cart.map((i) => ({ productId: i.productId, quantity: i.quantity, priceCents: i.priceCents })),
    },
  },
});
```

A single Prisma call with nested writes is atomic.

### Batch transaction (array form)

```ts
const [order, , payment] = await db.$transaction([
  db.order.create({ data: { userId, totalCents } }),
  db.product.update({ where: { id: productId }, data: { stock: { decrement: 1 } } }),
  db.payment.create({ data: { userId, amountCents: totalCents } }),
]);
```

All operations are sent together and rolled back if one fails. You cannot use the result of one inside another.

### Interactive transaction

```ts
export async function placeOrder(userId: string, items: { productId: string; qty: number }[]) {
  return db.$transaction(
    async (tx) => {
      let total = 0;

      for (const item of items) {
        const product = await tx.product.findUniqueOrThrow({ where: { id: item.productId } });

        if (product.stock < item.qty) {
          throw new Error(`Insufficient stock for ${product.name}`); // triggers rollback
        }

        await tx.product.update({
          where: { id: product.id },
          data: { stock: { decrement: item.qty } },
        });
        total += product.priceCents * item.qty;
      }

      return tx.order.create({ data: { userId, totalCents: total } });
    },
    {
      maxWait: 5000, // wait for a connection (ms)
      timeout: 10000, // max transaction duration (ms)
      isolationLevel: Prisma.TransactionIsolationLevel.Serializable,
    }
  );
}
```

Rules:

- Use `tx`, not `db`, inside the callback, otherwise the query runs outside the transaction.
- Keep transactions short. Do not call slow external APIs (payment gateways, email) inside; they hold a connection and locks.
- Throwing an error inside the callback rolls everything back.
- Race conditions: `stock: { decrement: n }` is atomic at the database level. A read-then-write (`product.stock - 1` calculated in JS) is not; use atomic updates or `Serializable`/row locks.
- Retry on serialization failures (`P2034` error code).

### Idempotency

Wrap order creation with a unique `idempotencyKey` column so a double-submit (user clicks twice, or a webhook retries) creates only one order.

---

## 9. Connection Pooling and Serverless

### The issue

PostgreSQL connections are expensive (each is a server process) and limited (often 100 total). Traditional servers keep a pool of connections. In **serverless** (Vercel functions, AWS Lambda), each invocation can spin up a new instance with its own pool. Hundreds of parallel invocations exhaust connections.

### Solutions

1. **Limit pool size per instance** through the connection string:

```
postgresql://user:pass@host:5432/db?connection_limit=5&pool_timeout=10
```

2. **Use an external pooler** (PgBouncer, Supabase Supavisor, Neon pooled endpoint, Prisma Accelerate). The app connects to the pooler URL; the pooler multiplexes onto few real connections.

```bash
# .env
# Pooled connection for the app (runtime queries)
DATABASE_URL="postgresql://user:pass@pooler.host:6543/db?pgbouncer=true"
# Direct connection for migrations (needs session features)
DIRECT_URL="postgresql://user:pass@db.host:5432/db"
```

```prisma
datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")
  directUrl = env("DIRECT_URL")
}
```

3. **Use HTTP/WebSocket drivers** designed for serverless and edge: Neon serverless driver, Vercel Postgres, Prisma driver adapters.

```ts
// Prisma with Neon driver adapter (edge-friendly)
import { Pool } from "@neondatabase/serverless";
import { PrismaNeon } from "@prisma/adapter-neon";
import { PrismaClient } from "@prisma/client";

const adapter = new PrismaNeon({ connectionString: process.env.DATABASE_URL });
export const db = new PrismaClient({ adapter });
```

(Driver-adapter setup changes between Prisma versions. Check the current Prisma docs; you also need `previewFeatures = ["driverAdapters"]` on older versions.)

### Self-hosted long-running server

With `next start` in Docker or a VM, one process holds a single pool; the default pool size is `num_cpus * 2 + 1`. Dev singleton (section 4) is the main protection.

### Rules of thumb

- Dev: singleton on `globalThis`.
- Serverless: pooled connection string with a small limit.
- Migrations: direct connection.
- Keep an eye on `max_connections` of your database plan.

### Edge runtime

The Edge runtime has no TCP sockets (in many hosts), so `pg` and the standard Prisma engine cannot run there. Use HTTP drivers or run the route on the Node.js runtime:

```ts
export const runtime = "nodejs"; // the default; set explicitly if the project defaults differ
```

---

## 10. Migrations and Seeding

### Development workflow

```bash
npx prisma migrate dev --name add_posts   # generate SQL + apply + generate client
npx prisma migrate reset                  # DROP everything, reapply migrations, run seed (dev only!)
npx prisma db push                        # prototype: sync schema without migration files
```

Commit the `prisma/migrations/` folder. It is the history of your schema.

### Production workflow

```bash
npx prisma migrate deploy   # applies pending migrations; never prompts; never resets
```

Run it as part of the deploy pipeline (CI step or release command), **not** from within the Next.js server at runtime. Avoid running migrations from many instances at once.

### Safe changes (expand and contract)

1. Add a new nullable column.
2. Deploy code that writes both.
3. Backfill.
4. Deploy code that reads the new column.
5. Remove the old column.

This avoids downtime when old and new app versions run during a rollout.

### Seeding

```ts
// prisma/seed.ts
import { PrismaClient } from "@prisma/client";
import bcrypt from "bcryptjs";

const prisma = new PrismaClient();

async function main() {
  const admin = await prisma.user.upsert({
    where: { email: "admin@example.com" },
    update: {},
    create: {
      email: "admin@example.com",
      name: "Admin",
      password: await bcrypt.hash("change-me-in-dev", 12),
      role: "ADMIN",
      posts: {
        create: [{ title: "Hello", slug: "hello", published: true }],
      },
    },
  });
  console.log({ admin });
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(() => prisma.$disconnect());
```

```json
// package.json
{
  "prisma": { "seed": "tsx prisma/seed.ts" }
}
```

```bash
npm i -D tsx
npx prisma db seed
```

`upsert` makes the seed idempotent (safe to run repeatedly). Never seed production with default passwords.

### Testing

Use a separate database (for example `DATABASE_URL` pointing to `app_test`) and reset it between test runs, or use a Docker Postgres in CI. Do not run tests against a dev or prod database.

---

## 11. MongoDB and Mongoose Pointer

If you choose MongoDB instead of SQL, the Next.js structure is the same: a server-only connection helper, models, and data functions used by Server Components and Server Actions.

For MongoDB fundamentals, see the notes in the sibling folder: `../MongoDB`. For Mongoose schemas, models, validation, population and the Express integration patterns, read `../Express/10-express-mongodb-and-mongoose.md`. The concepts there (schemas, `find`, `populate`, indexes, validation) carry over directly. What changes in Next.js:

1. **Connection caching** (section 4): do not call `mongoose.connect` on every request; cache the promise on `globalThis`.
2. **Model re-registration**: with hot reload, defining the same model twice throws `OverwriteModelError`. Guard it:

```ts
// models/Post.ts
import "server-only";
import mongoose, { Schema, type InferSchemaType, type Model } from "mongoose";

const PostSchema = new Schema(
  {
    title: { type: String, required: true, trim: true },
    slug: { type: String, required: true, unique: true },
    content: String,
    author: { type: Schema.Types.ObjectId, ref: "User", required: true },
  },
  { timestamps: true }
);

export type PostDoc = InferSchemaType<typeof PostSchema>;

export const Post: Model<PostDoc> =
  (mongoose.models.Post as Model<PostDoc>) || mongoose.model<PostDoc>("Post", PostSchema);
```

3. **Serialization**: Mongoose documents contain `ObjectId`, `Date`, and internal methods; they are not plain objects, so passing them to Client Components fails. Use `.lean()` and map to a DTO:

```ts
import { connectDB } from "@/lib/mongoose";
import { Post } from "@/models/Post";

export async function getPosts() {
  await connectDB();
  const docs = await Post.find().sort({ createdAt: -1 }).limit(20).lean();
  return docs.map((d) => ({
    id: String(d._id),
    title: d.title,
    slug: d.slug,
    createdAt: d.createdAt.toISOString(),
  }));
}
```

4. **Edge**: the MongoDB driver needs TCP, so use the Node.js runtime.
5. **Official driver alternative**: `mongodb` package with a cached `MongoClient` promise on `globalThis`, same pattern as above.
6. **Prisma also supports MongoDB** (with `provider = "mongodb"`), if you want the same typed client.

---

## 12. Drizzle ORM

Drizzle defines schemas in TypeScript and gives a SQL-like query API. It is smaller than Prisma, has no code generation step, and works well on the edge.

```bash
npm i drizzle-orm pg
npm i -D drizzle-kit @types/pg
```

```ts
// db/schema.ts
import { pgTable, text, timestamp, boolean, uuid } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: uuid("id").defaultRandom().primaryKey(),
  email: text("email").notNull().unique(),
  name: text("name"),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});

export const posts = pgTable("posts", {
  id: uuid("id").defaultRandom().primaryKey(),
  title: text("title").notNull(),
  published: boolean("published").default(false).notNull(),
  authorId: uuid("author_id").references(() => users.id, { onDelete: "cascade" }).notNull(),
});
```

```ts
// db/index.ts
import "server-only";
import { drizzle } from "drizzle-orm/node-postgres";
import { Pool } from "pg";
import * as schema from "./schema";

const globalForDb = globalThis as unknown as { pool?: Pool };
const pool = globalForDb.pool ?? new Pool({ connectionString: process.env.DATABASE_URL });
if (process.env.NODE_ENV !== "production") globalForDb.pool = pool;

export const db = drizzle(pool, { schema });
```

```ts
// drizzle.config.ts
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  schema: "./db/schema.ts",
  out: "./drizzle",
  dialect: "postgresql",
  dbCredentials: { url: process.env.DATABASE_URL! },
});
```

```bash
npx drizzle-kit generate   # create SQL migration from schema diff
npx drizzle-kit migrate    # apply
npx drizzle-kit studio     # GUI
```

Queries:

```ts
import { eq, desc, and } from "drizzle-orm";
import { db } from "@/db";
import { posts, users } from "@/db/schema";

const rows = await db
  .select({ id: posts.id, title: posts.title, author: users.name })
  .from(posts)
  .innerJoin(users, eq(posts.authorId, users.id))
  .where(and(eq(posts.published, true)))
  .orderBy(desc(posts.id))
  .limit(10);

await db.transaction(async (tx) => {
  await tx.insert(users).values({ email: "a@b.com" });
  // throw to roll back
});
```

### Prisma vs Drizzle

| | Prisma | Drizzle |
|---|---|---|
| Schema | `.prisma` DSL | TypeScript |
| Codegen | Required | None |
| Query style | Object API | SQL-like and relational API |
| Bundle size / cold start | Larger | Smaller |
| Edge | Via driver adapters | Native with HTTP drivers |
| Migrations | Built in, mature | `drizzle-kit` |
| Learning curve | Gentle | Need SQL knowledge |

Both work; the connection singleton, server-only, DTO and transaction advice applies equally.

---

## 13. Environment Secrets and Configuration

### Files

```
.env                # defaults, may be committed (no secrets)
.env.local          # local secrets, gitignored (create-next-app ignores .env*.local)
.env.development    # dev only
.env.production     # prod only
.env.test
```

Prisma CLI reads `.env` (not `.env.local`). Next.js reads all of them. Keep `DATABASE_URL` in `.env` for local use, or use `dotenv-cli` / `prisma.config.ts` to load `.env.local`.

### Rules

- Never prefix database credentials with `NEXT_PUBLIC_`.
- Never commit real secrets. Confirm `.gitignore` has `.env*.local` (and add `.env` if it has real values).
- In production, set variables in the hosting dashboard (Vercel, Railway, Docker env, Kubernetes secrets).
- Rotate leaked secrets immediately; Git history keeps them.
- Use separate databases for dev, preview and prod.

### Validate env at startup

```ts
// lib/env.ts
import "server-only";
import { z } from "zod";

const schema = z.object({
  DATABASE_URL: z.string().url(),
  SESSION_SECRET: z.string().min(32),
  NODE_ENV: z.enum(["development", "test", "production"]),
});

export const env = schema.parse(process.env);
```

A failing parse gives a clear error at boot instead of a confusing runtime failure. (`@t3-oss/env-nextjs` provides a ready-made version that also separates client and server variables.)

### Least privilege

Create a database user for the app with only the needed privileges (`SELECT/INSERT/UPDATE/DELETE`), and a separate admin user used only by migrations.

### SSL

Managed providers often require `?sslmode=require` in the connection string.

### More on env files

See note 15 for `NEXT_PUBLIC_`, build-time versus runtime variables and the loading order.

---

## 14. Caching, Revalidation and Database Data

Database calls are **not** `fetch` calls, so the built-in `fetch` cache does not apply. You control caching yourself.

### Per-request dedupe

```ts
import { cache } from "react";
export const getUser = cache(async (id: string) => db.user.findUnique({ where: { id } }));
```

### Cross-request caching

In Next.js 15 use `unstable_cache`:

```ts
import { unstable_cache } from "next/cache";

export const getPopularPosts = unstable_cache(
  async () => db.post.findMany({ where: { published: true }, orderBy: { views: "desc" }, take: 10 }),
  ["popular-posts"],           // cache key parts
  { revalidate: 300, tags: ["posts"] }
);
```

Newer versions introduce the `"use cache"` directive (behind `experimental.useCache` / `cacheComponents`) as the replacement. Check your Next.js version.

### Invalidate after writes

```ts
import { revalidateTag, revalidatePath } from "next/cache";

await db.post.create({ data });
revalidateTag("posts");     // everything cached with this tag
revalidatePath("/blog");    // a specific path
```

### Dynamic vs static rendering

A page that only queries a database and uses no dynamic API may be statically rendered at **build time**, freezing the data. In Next.js 15, pages are static unless they use dynamic APIs (`cookies`, `headers`, `searchParams`) or opt out:

```ts
export const dynamic = "force-dynamic"; // always render at request time
// or
export const revalidate = 60; // ISR: regenerate at most every 60 s
```

Common surprise: it works in `next dev` but shows stale data in production because the page was prerendered. Also, builds can fail if the build machine cannot reach the database; mark such pages dynamic or provide the DB at build time.

### Streaming with Suspense

Slow queries should not block the whole page:

```tsx
import { Suspense } from "react";

export default function Page() {
  return (
    <>
      <h1>Dashboard</h1>
      <Suspense fallback={<p>Loading stats...</p>}>
        <Stats />   {/* async Server Component that queries the DB */}
      </Suspense>
    </>
  );
}
```

### Pagination and indexes

- Offset pagination (`skip/take`) is simple but slows on deep pages; cursor pagination (`cursor`, `take`) scales better.
- Add `@@index` for columns you filter or sort by. Check with `EXPLAIN ANALYZE`.

---

## Quick Cheat Sheet

| Topic | Remember |
|---|---|
| Where | Server Components, Server Actions, Route Handlers. Never Client Components. |
| Structure | `lib/db.ts` (client), `lib/data/*` (queries), `lib/dto/*`, `app/actions/*` |
| Prisma setup | `npx prisma init`, define models, `npx prisma migrate dev`, `generate` |
| Singleton | Store `PrismaClient` on `globalThis` outside production |
| Mongoose | Cache connection promise on `globalThis`; guard `mongoose.models.X`; use `.lean()` |
| server-only | `import "server-only"` in db and data modules |
| DTO | `select` or mapper; never pass raw records to Client Components |
| Serialization | Convert `BigInt`, `Decimal`, `ObjectId` to strings/numbers |
| Transactions | `db.$transaction([...])` or `db.$transaction(async (tx) => ...)`; use `tx`; keep short |
| Atomic update | `{ stock: { decrement: 1 } }` not read-modify-write |
| Pooling | Pooled URL for runtime, direct URL for migrations, `connection_limit` |
| Edge | No TCP; use HTTP drivers or Node runtime |
| Migrations | Dev: `migrate dev`; Prod: `migrate deploy` in CI/release |
| Seed | `prisma db seed` with `upsert` for idempotence |
| Drizzle | TS schema, `drizzle-kit generate/migrate`, SQL-like queries |
| Secrets | `.env.local`, no `NEXT_PUBLIC_` for credentials, validate with Zod |
| Caching | `cache()` per request; `unstable_cache` + tags across requests; `revalidateTag` after writes |
| Static trap | DB pages can be prerendered; use `dynamic = "force-dynamic"` or `revalidate` |

---

## Practice Questions

**1. Why can a Server Component query the database directly, and why can't a Client Component?**

<details>
<summary>Answer</summary>

Server Components render only on the server, so credentials and drivers never enter the browser bundle. Client Components are shipped and executed in the browser; database access there would expose secrets and is impossible since the browser cannot reach the database safely.
</details>

**2. What problem does the `globalThis` singleton solve and why is it guarded by `NODE_ENV !== "production"`?**

<details>
<summary>Answer</summary>

In development hot reload re-evaluates modules, creating a new `PrismaClient` (and pool) each time until the database runs out of connections. Storing the instance on `globalThis` reuses it across reloads. Production has no hot reload, so a normal module-level instance suffices and the global assignment is skipped.
</details>

**3. What does `import "server-only"` do?**

<details>
<summary>Answer</summary>

It makes the build fail if the module is imported (directly or transitively) from a Client Component, so database clients and secrets cannot accidentally be bundled for the browser.
</details>

**4. Why return DTOs rather than raw database rows?**

<details>
<summary>Answer</summary>

Props sent to Client Components are serialized into the page payload and visible to users. Raw rows might contain password hashes, tokens or private fields. A DTO (via `select` or a mapper) controls exactly which fields leave the data layer and allows field-level authorization.
</details>

**5. When do you need a transaction, and what common mistake breaks it?**

<details>
<summary>Answer</summary>

When several writes must succeed or fail together (an order plus stock decrement plus payment record). The common mistake is using the global `db` instead of the `tx` argument inside an interactive transaction, so queries run outside it. Others: long transactions containing slow network calls, and read-modify-write instead of atomic updates.
</details>

**6. Why do serverless deployments exhaust Postgres connections, and how do you mitigate it?**

<details>
<summary>Answer</summary>

Each function instance has its own pool, so many concurrent invocations multiply connections. Mitigations: a small `connection_limit`, an external pooler (PgBouncer, Supavisor, Neon pooled endpoint, Prisma Accelerate), HTTP/WebSocket drivers, and a direct URL only for migrations.
</details>

**7. How do `migrate dev` and `migrate deploy` differ?**

<details>
<summary>Answer</summary>

`migrate dev` is for development: it creates new migration files from schema changes, applies them, may reset the dev DB on drift, and regenerates the client. `migrate deploy` only applies already-committed pending migrations, never prompts or resets, and is intended for CI/production.
</details>

**8. What changes when using Mongoose in Next.js compared with an Express app?**

<details>
<summary>Answer</summary>

You must cache the connection promise on `globalThis` (no single long-lived `app.listen` startup), guard model definitions with `mongoose.models.X ||` to avoid `OverwriteModelError` under hot reload, use `.lean()` and map to plain DTOs because documents and `ObjectId` are not serializable to Client Components, and use the Node runtime rather than the Edge. (See `../Express/10-express-mongodb-and-mongoose.md` and `../MongoDB` for the base concepts.)
</details>

**9. Why might a page that queries the database show stale data in production but fresh data in dev?**

<details>
<summary>Answer</summary>

Without dynamic APIs the page can be prerendered at build time, freezing the data. Fix with `export const dynamic = "force-dynamic"`, `export const revalidate = N`, or tag-based revalidation after writes (`revalidateTag` / `revalidatePath`).
</details>

**10. Name two differences between Prisma and Drizzle and one situation where Drizzle fits better.**

<details>
<summary>Answer</summary>

Prisma uses a `.prisma` schema and generated client with its own query API; Drizzle uses TypeScript schemas, no codegen, and SQL-like queries. Prisma has a larger footprint; Drizzle is lighter. Drizzle fits well for edge runtimes and small cold-start-sensitive serverless functions, or teams that prefer writing SQL-shaped queries.
</details>
