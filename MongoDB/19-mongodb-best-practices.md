# MongoDB Best Practices

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How to use this note](#1-how-to-use-this-note)
2. [Schema design principles](#2-schema-design-principles)
3. [Naming conventions](#3-naming-conventions)
4. [Data types and validation](#4-data-types-and-validation)
5. [Indexing rules](#5-indexing-rules)
6. [Query habits](#6-query-habits)
7. [Pagination](#7-pagination)
8. [Write habits and consistency](#8-write-habits-and-consistency)
9. [Security checklist](#9-security-checklist)
10. [Operations checklist](#10-operations-checklist)
11. [Anti-patterns](#11-anti-patterns)
12. [Migration strategy](#12-migration-strategy)
13. [When MongoDB is NOT the right choice](#13-when-mongodb-is-not-the-right-choice)
14. [SQL vs MongoDB decision guide](#14-sql-vs-mongodb-decision-guide)
15. [Interview questions](#15-interview-questions)
16. [Mini project ideas](#16-mini-project-ideas)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. How to use this note

This is a review sheet that pulls together everything from the MongoDB series into rules you can apply. Each rule has a short reason so you can judge when to break it. Where a claim could be tested locally, it was run against MongoDB 8.3; real outputs are shown.

---

## 2. Schema design principles

### 2.1 Design for your queries, not for the data

In SQL you normalise first and write queries later. In MongoDB you list the **access patterns** first (what the app reads and writes, how often, how fast) and shape documents so the most important operations touch **one document**.

Worksheet:

| Question | Example answer |
|---|---|
| What are the top 5 reads? | Order page, user's order list, product page |
| What are the top 5 writes? | Place order, update stock, add review |
| Read-to-write ratio? | 95 percent reads |
| Which data is always shown together? | Order + line items |
| How large can arrays grow? | Reviews: unbounded; line items: max 50 |

### 2.2 Embed or reference

| Embed when | Reference when |
|---|---|
| Data is read together ("contains" relationships) | The related data is large, or shared by many parents |
| The child belongs to one parent | The child is queried independently |
| The array is small and bounded | The array can grow without limit |
| Updates are atomic per parent | The child changes often, independently of the parent |

```js
// Embed: order with its line items (bounded, always read together)
{ _id: 1, userId: 7, items: [{ sku: "A1", qty: 2, price: 499 }], total: 998 }

// Reference: orders point to a user (shared, queried alone)
{ _id: 1, userId: 7 }   // users collection holds the profile
```

### 2.3 One-to-few, one-to-many, one-to-squillions

| Relationship | Pattern |
|---|---|
| One-to-few (addresses) | Embed an array |
| One-to-many (orders per user) | Reference from child to parent (`userId` in the order) |
| One-to-squillions (log lines per host) | Reference from child to parent, index it, consider time series |
| Many-to-many (students and courses) | Arrays of ids on one or both sides |

### 2.4 Useful schema patterns

| Pattern | Idea | Example |
|---|---|---|
| **Subset** | Embed only the hot subset (latest 5 reviews), keep the rest in another collection | Product page |
| **Extended reference** | Copy a few fields from the referenced doc | Store `userName` in the order to avoid a join |
| **Computed** | Store derived values updated on write | `orderCount`, `avgRating` |
| **Bucket** | Group many small items in one doc | Sensor readings per hour (or use time series collections) |
| **Outlier** | Handle the rare huge document separately | A celebrity with 10M followers |
| **Schema versioning** | `schemaVersion` field to migrate lazily | See section 12 |
| **Attribute** | Turn sparse key-values into an array of `{k, v}` for indexing | Product specs |
| **Polymorphic** | Different shapes in one collection with a `type` field | Notifications |

### 2.5 Limits to remember

- A document is at most **16 MB**; aim for far below (a few KB to hundreds of KB).
- Avoid arrays that grow without bound (each element makes the document larger and rewrites costlier; index on arrays creates multikey entries).
- Deeply nested documents (over about 100 levels) are rejected; keep depth to 3 or 4 for readability.
- Collections per database and indexes per collection (max 64) are limited; thousands of collections hurt performance.

### 2.6 Denormalize deliberately

Duplicating a field (like `userName` in orders) speeds reads but costs update complexity. Duplicate data that **rarely changes** (name at time of order) or that is **historically correct** (price at purchase time), and make the update path explicit.

---

## 3. Naming conventions

| Item | Convention | Example |
|---|---|---|
| Database | lowercase, short | `shop` |
| Collection | lowercase, **plural** nouns, snake_case or camelCase (pick one) | `orders`, `order_items` |
| Fields | one style for the whole project: camelCase is common with JS | `createdAt`, `firstName` |
| Booleans | prefix with `is`/`has` | `isActive` |
| Dates | suffix `At` and store as `Date` | `createdAt`, `deletedAt` |
| Foreign references | `<entity>Id` | `userId`, `orderId` |
| Arrays of ids | plural | `tagIds` |
| Indexes | let MongoDB name them, or `idx_<fields>` | `userId_1_createdAt_-1` |

Rules:

- No spaces, no `$` at the start, no `.` in field names (dots are for paths), no null characters.
- Keep field names **short but readable**: each document stores field names, so very long names add up across millions of documents. Do not abbreviate to cryptic one-letter names, that is a false economy.
- Do not use values as keys (`{ "2026-12-15": 5 }`); use arrays of `{ date, value }` so they can be indexed and queried.
- Standard fields on every collection: `_id`, `createdAt`, `updatedAt`, and `schemaVersion` if you plan to evolve.

---

## 4. Data types and validation

### 4.1 Use the right type

| Data | Use | Avoid |
|---|---|---|
| Timestamps | `Date` (UTC) | ISO strings, epoch numbers |
| Money | `Decimal128` or integer minor units (cents) | Double |
| Ids | `ObjectId` (or `UUID` when ids come from outside) | Mixed string and ObjectId for the same field |
| Enumerations | short strings or small ints, validated | Free text |
| Booleans | `true/false` | `"yes"`, `1` |
| Exact large ints | `Long` (int64) | Double above 2^53 |

Consistent types matter: `{ age: "30" }` and `{ age: 30 }` are different values, and comparisons across types follow BSON ordering, not your intuition.

### 4.2 Server-side validation with $jsonSchema

Mongo is "schemaless" but not "rule-less". Add validators to enforce the shape even if several apps write to the same database.

```js
db.createCollection("users", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["email", "age"],
    properties: {
      email: { bsonType: "string", pattern: "^.+@.+$" },
      age:   { bsonType: "int", minimum: 0 }
    }
  } },
  validationAction: "error",
  validationLevel: "strict"
})

db.users.insertOne({ email: "bad", age: -1 })
// MongoServerError: Document failed validation   (code 121)
```

(Real run: error code `121`.)

- `validationAction: "warn"` logs violations without rejecting, useful when rolling out a validator on a legacy collection.
- `validationLevel: "moderate"` skips validation of existing invalid documents on update.
- Change later with `collMod`.

Validate in the app too (Zod, Joi, Pydantic, Mongoose) to give friendly errors; keep the database validator as the last line of defence.

### 4.3 Soft delete

If you need history, use `deletedAt: Date | null` and filter `{ deletedAt: null }`, ideally with a **partial index**:

```js
db.users.createIndex({ email: 1 }, { unique: true, partialFilterExpression: { deletedAt: null } })
```

---

## 5. Indexing rules

Indexes are the biggest performance lever. Without a usable index, MongoDB scans the whole collection (COLLSCAN).

### 5.1 Rules of thumb

1. **Index what you query and sort on.** Every frequent filter or sort needs an index.
2. **Compound over many single indexes.** One compound index can serve several queries via its prefixes. `{a:1,b:1,c:1}` serves queries on `a`, `a+b`, `a+b+c`.
3. **ESR order for compound indexes**: **E**quality fields first, then **S**ort fields, then **R**ange fields.
4. **Selectivity**: put high-cardinality equality fields early; low-cardinality booleans rarely help alone.
5. **Directions** matter only for multi-field sorts with mixed directions.
6. **Cover queries** when hot: include all returned fields in the index and project out `_id`, so no documents are fetched.
7. **Do not over-index.** Each index slows writes, uses RAM and disk. Aim for 5 to 10 per collection, remove unused ones.
8. **Keep indexes in RAM.** Check `db.coll.stats().indexSizes` against available memory.
9. **Build in the background-safe way** (default since 4.2); on big collections build during low traffic and watch replica lag.
10. **Use special indexes** where they fit: unique, partial, TTL, sparse, text, 2dsphere, hashed, wildcard (only for truly dynamic fields).

### 5.2 ESR demonstrated (real run)

Collection of 1,000 orders; query `{ userId: 3, status: "paid" }` sorted by `at` descending.

```js
// No index
// stage: SORT, totalDocsExamined: 1000, nReturned: 66

db.o.createIndex({ userId: 1, status: 1, at: -1 })   // Equality, Equality, Sort
// totalDocsExamined: 66, totalKeysExamined: 66, nReturned: 66   (no in-memory SORT stage)

// Covered query: project only indexed fields and drop _id
db.o.find({ userId: 3, status: "paid" }, { _id: 0, userId: 1, status: 1, at: 1 }).sort({ at: -1 })
// totalDocsExamined: 0
```

The scan dropped from 1000 documents to 66, and then to **0 documents** when covered.

### 5.3 Reading explain

```js
db.o.find(q).sort(s).explain("executionStats").executionStats
```

| Field | Healthy |
|---|---|
| `executionStages.stage` / winning plan | `IXSCAN`/`EXPRESS_IXSCAN`, not `COLLSCAN` |
| `totalDocsExamined` vs `nReturned` | Close to each other |
| `totalKeysExamined` vs `nReturned` | Close |
| `SORT` stage present | Means in-memory sort; add an index with the sort field |
| `executionTimeMillis` | Low and stable |

### 5.4 Finding unused indexes

```js
db.o.aggregate([{ $indexStats: {} }, { $project: { name: 1, "accesses.ops": 1, "accesses.since": 1 } }])
```

Indexes with `ops: 0` after a long period (weeks, covering month-end jobs) are candidates for removal. Hide first, drop later:

```js
db.o.hideIndex("amt_1")      // planner ignores it; reversible
db.o.unhideIndex("amt_1")
db.o.dropIndex("amt_1")
```

### 5.5 Unique and partial

```js
db.users.createIndex({ email: 1 }, { unique: true })
db.orders.createIndex({ userId: 1, createdAt: -1 }, { partialFilterExpression: { status: "open" } })
```

Partial indexes are smaller and cheaper when only a subset is queried.

### 5.6 Case-insensitive search

Use a collation index instead of regex `/i`:

```js
db.users.createIndex({ email: 1 }, { collation: { locale: "en", strength: 2 }, unique: true })
db.users.find({ email: "A@X.com" }).collation({ locale: "en", strength: 2 })
```

(Or normalise to lowercase at write time and store `emailLower`.)

### 5.7 Regex and text

- A regex anchored at the start (`/^abc/`) can use an index; `/abc/` or `/i` generally cannot (full index scan).
- For search-box features use a text index or Atlas Search instead of unanchored regex.

---

## 6. Query habits

1. **Project only what you need.** `find(q, { name: 1, email: 1 })` cuts network and memory. Excluding `_id` can enable covered queries.
2. **Always limit.** No unbounded `find().toArray()` in request handlers.
3. **Filter early in pipelines.** Put `$match` (and `$sort` with `$limit`) at the start so indexes are used; project out big fields before `$group`.
4. **Avoid `$lookup` in hot paths.** It is a join per document. If you join in every request, embed or duplicate the field instead; index the foreign field when you must use it.
5. **Avoid `$where`, JavaScript execution, and `mapReduce`.** Slow and risky; use aggregation expressions.
6. **Avoid negation operators** (`$ne`, `$nin`, `$not`) as the main filter; they cannot use index bounds efficiently.
7. **Use `$in` instead of many `$or` on the same field.**
8. **Count wisely.** `countDocuments(filter)` is exact and walks the index; `estimatedDocumentCount()` is instant but unfiltered.
9. **Use `maxTimeMS`** on queries from user input so runaway queries are cut off server-side.
10. **Use `allowDiskUse: true`** for big group or sort stages instead of failing at 100 MB.
11. **Batch reads.** Replace N queries in a loop (N+1) with one `$in` query.

```js
// N+1 (bad)
for (const o of orders) o.user = await users.findOne({ _id: o.userId });

// One round trip (good)
const ids = [...new Set(orders.map((o) => o.userId))];
const map = new Map((await users.find({ _id: { $in: ids } }).toArray()).map((u) => [String(u._id), u]));
```

12. **Check plans in CI or staging** for key queries (`explain`) so a missing index is caught before production.
13. **Use the slow query profiler** (`db.setProfilingLevel(1, { slowms: 100 })`) and Atlas Performance Advisor.
14. **Read from primary by default.** Use secondaries only for workloads that accept stale data (reports), and say so explicitly with a read preference.

---

## 7. Pagination

### 7.1 Offset (skip and limit)

```js
db.posts.find().sort({ createdAt: -1 }).skip(page * size).limit(size)
```

Simple and supports "jump to page 50", but the server must walk and discard `skip` entries: cost grows with page number. Also, if rows are inserted while the user pages, items repeat or vanish. Fine for small collections and admin screens.

### 7.2 Keyset (range, "seek") pagination

Remember where the last page ended and ask for what comes next. The cost is constant regardless of depth.

```js
// first page
db.posts.find().sort({ _id: -1 }).limit(20)

// next page: pass the last _id from the previous page
db.posts.find({ _id: { $lt: lastId } }).sort({ _id: -1 }).limit(20)
```

With a non-unique sort field, add `_id` as a tiebreaker and use a compound condition:

```js
db.posts.find({
  $or: [
    { score: { $lt: lastScore } },
    { score: lastScore, _id: { $lt: lastId } }
  ]
}).sort({ score: -1, _id: -1 }).limit(20)
// index: { score: -1, _id: -1 }
```

Return an opaque cursor token (base64 of `{score, _id}`) to clients.

### 7.3 Comparison

| | Offset | Keyset |
|---|---|---|
| Deep pages | Slow | Fast |
| Jump to arbitrary page | Yes | No |
| Stable during inserts | No | Yes |
| Complexity | Low | Medium |
| Total count | Needs separate `countDocuments` | Same |

### 7.4 Total counts

Counting large filtered sets is costly. Show "1000+" or "next page" instead of an exact count, or cache the count, or maintain a counter document.

---

## 8. Write habits and consistency

- **Use atomic update operators** (`$inc`, `$set`, `$push`) rather than read-modify-write in application code (race conditions).
- **Single-document operations are atomic.** Prefer designs that update one document.
- **Transactions** when you truly need multi-document atomicity; keep them short (see the driver notes in `17-mongodb-with-nodejs.md`).
- **Write concern**: use `w: "majority"` for important data (the default on modern versions). `w: 1` risks losing writes on failover.
- **Read concern**: `majority` (or `snapshot` in transactions) when you need data that cannot roll back.
- **Idempotency**: use unique indexes and upserts so retries do not duplicate (`orderRef` unique).
- **Bulk operations** for imports: `insertMany` / `bulkWrite` in batches of 500 to 5000, `ordered: false`.
- **Avoid hot documents.** A single counter incremented by thousands of writers per second becomes a bottleneck; shard the counter across several docs (`counter_0..N`) and sum.
- **Avoid unbounded document growth.** Documents that keep growing are rewritten and can hit 16 MB.
- **Retry transient errors** with backoff, and label-based retry for transactions.
- **Set `updatedAt` automatically** with `$currentDate` or `$set: { updatedAt: new Date() }`.
- **Optimistic concurrency**: add a `version` field and update with `{ _id, version: n }`, `$inc: { version: 1 }`; if `modifiedCount` is 0, someone else changed it.

---

## 9. Security checklist

MongoDB used to be breached constantly because default installs listened on all interfaces without authentication. Check every item below.

### 9.1 Network

- [ ] `bindIp` is `127.0.0.1` (or private interfaces only), never `0.0.0.0` on a public host.
- [ ] Firewall or security group allows port 27017 only from app servers.
- [ ] Use private networking / VPC peering / PrivateLink; no public database endpoint.
- [ ] Atlas: IP access list is not `0.0.0.0/0`.

### 9.2 Authentication and authorization

- [ ] Authentication enabled (`security.authorization: enabled`).
- [ ] No application uses the admin user. Create **one user per app** with a role limited to its database (`readWrite` on `shop`).
- [ ] Use custom roles to grant specific actions (for example `find` only for reporting).
- [ ] Strong generated passwords, rotated, stored in a secret manager, never in git.
- [ ] Prefer SCRAM-SHA-256, x.509, or cloud IAM (Atlas AWS IAM) over shared passwords.

```js
use shop
db.createUser({
  user: "shop_app",
  pwd: passwordPrompt(),
  roles: [{ role: "readWrite", db: "shop" }]
})
```

### 9.3 Encryption

- [ ] TLS on all connections (`tls=true`, valid certificates). Atlas enforces it.
- [ ] Encryption at rest (WiredTiger encryption, disk encryption, Atlas default).
- [ ] Sensitive fields (card, SSN) use **Client-Side Field Level Encryption** or **Queryable Encryption** so the server never sees plaintext.
- [ ] Hash passwords with bcrypt or argon2 in the app; never store plaintext.

### 9.4 Application

- [ ] **Operator injection**: validate types of user input before using in filters. A login payload `{ "email": "a@x.com", "password": { "$ne": null } }` bypasses a naive query. Coerce to strings, use schema validation, or `express-mongo-sanitize`.
- [ ] Do not pass raw `req.body` as a filter or update.
- [ ] Escape user text before regex.
- [ ] Disable server-side JavaScript if unused (`security.javascriptEnabled: false`).
- [ ] Limit result sizes and query time (`limit`, `maxTimeMS`).
- [ ] Do not expose `_id`s that leak creation times if that matters; use public ids.

### 9.5 Auditing and backups

- [ ] Audit logging for admin actions (Enterprise/Atlas).
- [ ] Regular backups, tested restores (see operations checklist).
- [ ] Keep MongoDB and drivers patched.

---

## 10. Operations checklist

### 10.1 Deployment

- [ ] **Always run a replica set** in production (3 members minimum, odd number, across availability zones). Standalone has no failover or change streams.
- [ ] Use managed Atlas unless you have a team to run it.
- [ ] Pin versions, test upgrades in staging, upgrade one minor at a time, set `featureCompatibilityVersion` deliberately.
- [ ] XFS or ext4 filesystem, SSD storage, swap off or minimal, transparent huge pages disabled, raise file descriptor limits (self-hosted).

### 10.2 Capacity

- [ ] Working set (hot data and indexes) fits in RAM. WiredTiger cache is about 50 percent of (RAM minus 1 GB).
- [ ] Monitor disk usage and set alerts at 70 and 85 percent.
- [ ] Size the oplog to cover your longest maintenance window (needed for resume of change streams and secondary catch-up): `db.getReplicationInfo()`.
- [ ] Pool sizes: total connections across instances stay under the server limit.

### 10.3 Monitoring

| Metric | Why |
|---|---|
| Operation latency, slow queries | Spot missing indexes |
| Replication lag | Secondaries falling behind |
| Connections used | Leaks and pool misconfiguration |
| Cache dirty and evictions | Memory pressure |
| Page faults, disk IOPS | Working set larger than RAM |
| Queues (readers/writers waiting) | Contention |
| Oplog window | Resumability |

Tools: Atlas metrics and alerts, `mongostat`, `mongotop`, `db.serverStatus()`, `db.currentOp()`, Prometheus `mongodb_exporter`, Ops Manager, the profiler.

### 10.4 Backups

- [ ] Automated backups (Atlas continuous backup or snapshots, `mongodump` for small data).
- [ ] **Test restores** regularly; an untested backup is not a backup.
- [ ] Point-in-time recovery enabled for critical data.
- [ ] Backups stored in another account or region.

```bash
mongodump --uri "$MONGODB_URI" --gzip --archive=backup.gz
mongorestore --uri "$MONGODB_URI" --gzip --archive=backup.gz --drop
```

### 10.5 Change management

- [ ] Index changes and schema migrations via versioned scripts, in source control.
- [ ] Create indexes on large collections off-peak and watch replication lag.
- [ ] Separate environments (dev, staging, prod) with separate credentials.
- [ ] Runbooks for failover, restore, and slow-query triage.

### 10.6 Sharding

Do not shard early. First: indexes, schema, bigger hardware, read replicas. Shard when data or write throughput outgrows one replica set. Choose the shard key carefully: high cardinality, even distribution, matches common query filters, not monotonically increasing (or use hashed). It is hard to change later (resharding exists from 5.0 but is heavy).

---

## 11. Anti-patterns

| Anti-pattern | Why it hurts | Instead |
|---|---|---|
| **Unbounded arrays** (all comments inside a post) | Document grows toward 16 MB, slow updates | Separate collection with reference, or bucket pattern |
| **Massive arrays with an index** | Multikey index explosion | Limit or restructure |
| **Treating MongoDB like SQL tables** (a collection per entity, joins everywhere) | Many round trips, `$lookup` cost | Embed what is read together |
| **Over-embedding everything** (the whole customer in every order) | Duplication, hard updates | Extended reference with only needed fields |
| **No indexes on queried fields** | COLLSCAN | Index with ESR |
| **Too many indexes** | Slow writes, memory | Remove unused, use compound |
| **Huge `skip`** | Scans and discards | Keyset pagination |
| **Unanchored case-insensitive regex for search** | Full scans | Collation index, text index, Atlas Search |
| **Values as field names** (`{ "u123": ... }`) | Cannot index or query | Array of `{ key, value }` |
| **Mixed types in one field** | Surprising comparisons and sorts | Enforce with validation |
| **Storing money as double** | Rounding errors | Decimal128 or cents |
| **Storing dates as strings** | No range queries on real dates, no TTL | Date type |
| **Storing large files in documents** | Memory pressure | GridFS or object storage |
| **Giant transactions** | Locks, retries, memory | Short transactions or redesign |
| **Using `_id` as a business value that changes** | `_id` is immutable | Separate unique field |
| **Monotonic shard key** | All writes hit one shard | Hashed or compound key |
| **One client per request** | Connection exhaustion | Singleton client |
| **No replica set in production** | No HA, no transactions, no change streams | 3-node replica set |
| **Public database with no auth** | Data theft and ransom | Section 9 |
| **Polling for changes** | Wasted load | Change streams |
| **Application-level joins in loops (N+1)** | Latency | `$in`, `$lookup`, or embed |
| **Many collections (tens of thousands)** | File handle and memory overhead | Fewer collections with a discriminator field |
| **Ignoring write concern** | Lost writes on failover | `w: "majority"` |

---

## 12. Migration strategy

MongoDB lets documents of different shapes coexist, so you can evolve a schema **without downtime**. Use a schema version and migrate lazily or in batches.

### 12.1 Expand, migrate, contract

1. **Expand:** deploy code that can read both old and new shapes and writes the new shape. Add the new field/index (nullable). Nothing breaks.
2. **Migrate:** backfill old documents in batches.
3. **Contract:** once all documents are migrated and old code is gone, remove old-shape handling, old fields, and old indexes.

### 12.2 Schema versioning

```js
{ _id: 1, schemaVersion: 1, name: "Asha Rao" }            // old
{ _id: 2, schemaVersion: 2, firstName: "Ben", lastName: "Lee" }   // new
```

The app reads:

```js
function toModel(doc) {
  if (doc.schemaVersion === 1) {
    const [firstName, ...rest] = doc.name.split(" ");
    return { ...doc, firstName, lastName: rest.join(" "), schemaVersion: 2 };
  }
  return doc;
}
```

Optionally persist the upgraded document when you read it (lazy migration).

### 12.3 Batch backfill

```js
// pipeline update migrates in the server, no data transfer
db.users.updateMany(
  { schemaVersion: 1 },
  [{ $set: {
      firstName: { $arrayElemAt: [{ $split: ["$name", " "] }, 0] },
      lastName:  { $arrayElemAt: [{ $split: ["$name", " "] }, 1] },
      schemaVersion: 2
  } }, { $unset: "name" }]
)
```

For huge collections loop in batches by `_id` range to limit load and replication lag:

```js
let last = null;
while (true) {
  const q = { schemaVersion: 1, ...(last && { _id: { $gt: last } }) };
  const ids = await users.find(q, { projection: { _id: 1 } }).sort({ _id: 1 }).limit(1000).toArray();
  if (!ids.length) break;
  await users.updateMany({ _id: { $in: ids.map((d) => d._id) } }, [/* pipeline */]);
  last = ids[ids.length - 1]._id;
  await sleep(100);       // throttle
}
```

### 12.4 Tools

- Migration scripts with a tracking collection (`migrations` with applied ids): **migrate-mongo** (Node), **Mongock** (Java), custom scripts.
- Take a backup before each migration, test on a copy, make scripts idempotent (safe to re-run), run in a transaction only when the data is small.
- New validators: roll out with `validationAction: "warn"` first, fix violations, then switch to `"error"`.

### 12.5 Migrating from SQL to MongoDB

1. Inventory the queries, not just the tables.
2. Design documents from access patterns (join tables become embedded arrays or references).
3. Dual-run: write to both, compare, then switch reads, then retire the old store. **Change streams** or CDC (Debezium) can keep them in sync.
4. Tools: MongoDB Relational Migrator, custom ETL scripts, `mongoimport` for CSV/JSON.
5. Migrate ids carefully (keep SQL primary key in a field like `legacyId`).

```bash
mongoimport --uri "$MONGODB_URI" --db shop --collection users --type csv --headerline --file users.csv
```

### 12.6 Migrating from MongoDB to something else

Export with `mongoexport` / `mongodump`, or stream via change streams. Plan for flattening arrays into join tables.

---

## 13. When MongoDB is NOT the right choice

MongoDB is a strong general-purpose database, but pick something else when:

| Situation | Better fit | Why |
|---|---|---|
| Heavy multi-table transactions, strict relational integrity everywhere (accounting ledgers, banking core) | PostgreSQL, MySQL | Foreign keys, constraints, mature joins, ACID by default |
| Highly relational data with many-to-many joins, ad-hoc queries by analysts | PostgreSQL | Joins and SQL are the strength |
| Complex reporting and BI over huge historical data | Data warehouse (BigQuery, Snowflake, ClickHouse) | Columnar storage, SQL, cheap scans |
| Pure key-value caching, sessions, rate limits at microsecond latency | Redis, Memcached | In-memory speed |
| Graph traversals (friends of friends, recommendations, fraud rings) | Neo4j, Neptune | Native graph algorithms |
| Full-text search as the main feature | Elasticsearch/OpenSearch (or Atlas Search) | Relevance tuning |
| Massive write-heavy wide-column workloads at planetary scale | Cassandra, ScyllaDB | Linear write scaling |
| Tiny single-user or embedded apps | SQLite | No server |
| Blob storage of large media | Object storage (S3) | Cost and CDN |
| Strict enforced schema is a regulatory requirement and team lacks Mongo experience | SQL database | Constraints and familiarity |
| Pure metrics/time series with downsampling and Prometheus tooling | InfluxDB, TimescaleDB, Prometheus (MongoDB time series collections are fine for moderate needs) | Purpose-built |

Warning signs you chose wrong: you are using `$lookup` across five collections in every request, you constantly fight to keep duplicated data consistent, or most of your logic is multi-document transactions.

Many systems use **polyglot persistence**: MongoDB for flexible documents, Redis for cache, a warehouse for analytics, Elasticsearch for search.

---

## 14. SQL vs MongoDB decision guide

### 14.1 Concept mapping

| SQL | MongoDB |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Primary key | `_id` |
| Foreign key | Reference (no enforcement) |
| JOIN | `$lookup`, or embedding |
| GROUP BY | `$group` |
| Index | Index |
| Transaction | Single-document atomicity, or multi-document transaction |
| Schema migration (`ALTER TABLE`) | Gradual versioned migration, validators |
| View | View |

Query translation:

```sql
SELECT name, age FROM users WHERE age >= 18 ORDER BY age DESC LIMIT 10;
```

```js
db.users.find({ age: { $gte: 18 } }, { name: 1, age: 1, _id: 0 }).sort({ age: -1 }).limit(10)
```

```sql
SELECT status, COUNT(*), SUM(amount) FROM orders GROUP BY status;
```

```js
db.orders.aggregate([{ $group: { _id: "$status", n: { $sum: 1 }, total: { $sum: "$amount" } } }])
```

### 14.2 Decision questions

| Question | Leans MongoDB | Leans SQL |
|---|---|---|
| Is the data shape varied or evolving fast? | Yes | Stable |
| Are records naturally nested documents (orders with items, CMS pages, catalogs)? | Yes | Flat and tabular |
| Are reads mostly "get one aggregate by id"? | Yes | Ad-hoc multi-table queries |
| Is horizontal scaling expected? | Sharding built in | Possible but harder |
| Do you need many-to-many joins constantly? | No | Yes |
| Are strict cross-record constraints core (FK, check)? | Occasionally | Yes |
| Is the team strong in JavaScript/JSON? | Yes | Neutral |
| Do analysts write SQL daily? | Needs BI connector | Yes |
| Do you need geo, time series, change streams, vector search in one place? | Yes | Extensions needed |

### 14.3 Quick verdict

- **Content catalogs, user profiles, product data, event/IoT data, mobile backends, prototypes, CMS:** MongoDB shines.
- **Finance ledgers, ERP, inventory with strict relations, heavy reporting:** SQL is usually safer.
- **Unsure:** a relational database is a fine default; choose MongoDB when the document model clearly matches how your app reads data.

MongoDB supports ACID multi-document transactions (since 4.0) and schema validation, and PostgreSQL supports JSONB, so the old "SQL = rigid, Mongo = flexible" split is blurrier than it was. Decide by access patterns and team skills.

---

## 15. Interview questions

Short model answers; practise saying them in your own words.

**Q1. What is MongoDB and how is it different from a relational database?**
A document database storing BSON documents in collections; schema is flexible, related data can be embedded, scales horizontally by sharding. Relational databases use fixed tables and joins.

**Q2. What is BSON?**
A binary JSON format with extra types (ObjectId, Date, Decimal128, Binary, Int64) and efficient traversal.

**Q3. What is `_id`?**
The mandatory unique primary key of each document, indexed automatically, `ObjectId` by default, immutable.

**Q4. Embedding vs referencing?**
Embed bounded data that is read together; reference data that is large, shared, queried alone, or unbounded.

**Q5. What is a replica set?**
A group of mongod nodes with one primary and secondaries replicating via the oplog. Provides failover (elections) and read scaling. Needs an odd number of voting members.

**Q6. What is sharding?**
Horizontal partitioning across shards by a shard key, routed through `mongos`, with config servers holding metadata.

**Q7. What makes a good shard key?**
High cardinality, even distribution, not monotonically increasing, and matching common query filters to avoid scatter-gather.

**Q8. Explain the aggregation pipeline.**
Documents flow through stages (`$match`, `$group`, `$sort`, `$project`, `$lookup`, `$unwind`...), each transforming the stream.

**Q9. How do indexes work, and what is the ESR rule?**
B-tree structures on fields to avoid scanning. Compound index order: Equality, then Sort, then Range.

**Q10. What is a covered query?**
A query answered entirely from an index with no document fetch (`totalDocsExamined` is 0).

**Q11. How do you find and fix a slow query?**
`explain("executionStats")`, compare docs examined to returned, look for COLLSCAN and in-memory SORT, add or adjust an index, use the profiler or Atlas Performance Advisor.

**Q12. Does MongoDB support transactions?**
Yes: single-document operations are atomic; multi-document ACID transactions exist since 4.0 (replica sets) and 4.2 (sharded). Keep them short; prefer embedding.

**Q13. What are write concern and read concern?**
Write concern is how many nodes must acknowledge a write (`w: "majority"`). Read concern is the consistency level of reads (`local`, `majority`, `snapshot`).

**Q14. What are change streams?**
Real-time, resumable event feeds built on the oplog, requiring a replica set (see `15-mongodb-change-streams.md`).

**Q15. What is the difference between `updateOne` with `$set` and `replaceOne`?**
`$set` changes specific fields; `replaceOne` replaces the whole document except `_id`.

**Q16. How do you do pagination efficiently?**
Keyset (range) pagination using an indexed, unique-ordered field instead of large `skip`.

**Q17. What is a capped collection / TTL index?**
Capped: fixed-size circular collection. TTL: index that deletes documents after a time using a date field.

**Q18. How do you secure a MongoDB deployment?**
Enable auth with least-privilege users, bind to private interfaces, TLS, encryption at rest, field-level encryption for secrets, firewall, sanitise inputs against operator injection, audit, backups.

**Q19. What is GridFS?**
A spec for storing files above 16 MB in chunked form across `fs.files` and `fs.chunks`.

**Q20. CAP theorem and MongoDB?**
By default, MongoDB favours consistency and partition tolerance (CP): during a partition, only the side with the majority can accept writes.

**Q21. What happens during primary failure?**
Secondaries hold an election, a new primary is chosen (usually within seconds), and drivers with retryable writes reconnect automatically.

**Q22. What is the oplog?**
A capped collection in `local` recording all writes, used by secondaries and change streams.

**Q23. What is the difference between `$lookup` and embedding?**
`$lookup` joins at query time (extra cost each read); embedding stores related data in the same document (faster reads, duplication on updates).

**Q24. How do you avoid duplicate documents under concurrent requests?**
A unique index plus upsert or catching duplicate key errors (code 11000).

**Q25. Why avoid unbounded arrays?**
They enlarge the document toward 16 MB, slow updates, and bloat multikey indexes.

---

## 16. Mini project ideas

Each project exercises a different slice of the series. Build the first two before the others.

| # | Project | Concepts practised |
|---|---|---|
| 1 | **Blog API** (users, posts, comments) | CRUD, references vs embedding, indexes, keyset pagination, Node or Python driver |
| 2 | **URL shortener** | Unique index, upserts, counters with `$inc`, TTL for expiring links, click analytics aggregation |
| 3 | **E-commerce catalog and orders** | Schema design, subset and extended reference patterns, transactions for checkout, `$jsonSchema` validation |
| 4 | **Task/Kanban board with live updates** | Change streams plus SSE or WebSockets, array updates with positional operators |
| 5 | **IoT sensor dashboard** | Time series collection, `$dateTrunc`, `$setWindowFields` moving averages, TTL retention |
| 6 | **Store locator** | 2dsphere index, `$near`, `$geoWithin`, `$geoNear` distance output |
| 7 | **File vault** | GridFS upload and range download, metadata queries, per-user quotas |
| 8 | **Chat app** | Capped collection or normal collection, change streams, read receipts with arrays, unread counters |
| 9 | **Analytics rollups** | `$merge` materialized views, scheduled refresh, incremental aggregation |
| 10 | **Semantic FAQ search (RAG)** | Embeddings, Atlas Vector Search, hybrid search with Atlas Search |
| 11 | **Job queue** | `findOneAndUpdate` claiming, visibility timeouts, TTL cleanup, idempotent retries |
| 12 | **SQL to Mongo migration exercise** | Take a small Postgres schema, redesign for access patterns, migrate with a script, dual-run with change streams |

Stretch goals for any project: add authentication with least-privilege DB users, write `explain` checks for the top three queries, add backup and restore scripts, and run it in Docker Compose with a three-node replica set.

---

## Quick Cheat Sheet

| Area | Rule |
|---|---|
| Schema | Design from access patterns; embed bounded, co-read data; reference unbounded or shared |
| Names | lowercase plural collections, one field style (camelCase), `createdAt`, `userId` |
| Types | `Date` for time, `Decimal128`/cents for money, consistent types per field, `$jsonSchema` validator |
| Index | Compound, ESR order, cover hot queries, remove unused (`$indexStats`, `hideIndex`) |
| Query | Project, limit, filter early, avoid N+1 and hot-path `$lookup`, set `maxTimeMS` |
| Pagination | Keyset by `_id` (or sort field + `_id`) beyond small pages |
| Writes | Atomic operators, `w: "majority"`, unique indexes for idempotency, short transactions |
| Security | Auth on, private network, TLS, least-privilege users, sanitise operators, encrypt secrets, audit |
| Ops | 3-node replica set, monitored lag/oplog/cache, tested backups, versioned index/schema changes |
| Migrate | Expand, migrate in batches, contract; `schemaVersion`; validators in `warn` first |
| Avoid | Unbounded arrays, big `skip`, unanchored regex search, float money, string dates, client per request |

```js
// ESR index
db.o.createIndex({ userId: 1, status: 1, at: -1 })     // equality, equality, sort
// Keyset next page
db.p.find({ _id: { $lt: lastId } }).sort({ _id: -1 }).limit(20)
// Validator
db.createCollection("u", { validator: { $jsonSchema: { bsonType: "object", required: ["email"] } } })
// Unused indexes
db.o.aggregate([{ $indexStats: {} }])
// Optimistic lock
db.d.updateOne({ _id, version: 3 }, { $set: { x: 1 }, $inc: { version: 1 } })
```

---

## Practice Questions

**1. A page lists a user's open orders sorted by newest first. Which compound index fits, and why?**

<details>
<summary>Answer</summary>

`{ userId: 1, status: 1, createdAt: -1 }` following the ESR rule: equality fields (`userId`, `status`) first, then the sort field (`createdAt`). The query can seek straight to the matching keys already in sort order, with no in-memory SORT stage. In the test above this reduced documents examined from 1000 to 66 for 66 results.
</details>

**2. What is a covered query and how do you get one?**

<details>
<summary>Answer</summary>

A query satisfied entirely from an index, so no documents are read (`totalDocsExamined: 0`). Make an index containing every filtered and returned field, and project only those fields while excluding `_id` (unless `_id` is in the index).
</details>

**3. Why is `skip(100000)` slow and what replaces it?**

<details>
<summary>Answer</summary>

The server must walk past and discard 100,000 entries every time, so cost grows with the offset, and results shift if data changes between pages. Use keyset pagination: filter by the last seen `_id` (or sort field plus `_id` tiebreaker) with `limit`.
</details>

**4. When should you embed a child document and when should you reference it?**

<details>
<summary>Answer</summary>

Embed when the child is bounded, belongs to one parent, and is read with it. Reference when the child is large, shared among parents, queried independently, changes independently, or can grow without limit.
</details>

**5. Name three anti-patterns that make a document grow without bound or blow up an index, and the fix.**

<details>
<summary>Answer</summary>

Unbounded arrays (all comments or log lines in one document), values used as field names, and huge multikey-indexed arrays. Fix with a separate child collection referencing the parent, the bucket pattern or time series collections, and arrays of `{ key, value }` objects with limits.
</details>

**6. How does operator injection work and how do you prevent it?**

<details>
<summary>Answer</summary>

If raw request JSON is used as a filter, an attacker can send an operator object instead of a string, for example `{ "password": { "$ne": null } }`, which matches any user. Prevent it by validating and coercing input types (require strings), using schema validators or sanitising middleware, and never passing `req.body` directly as a query or update.
</details>

**7. List five security controls every production deployment needs.**

<details>
<summary>Answer</summary>

Authentication with least-privilege per-app users, network restriction (private network, firewall, no `0.0.0.0` exposure), TLS in transit, encryption at rest (and field-level encryption for secrets), and audited, tested backups. Also patching and input sanitisation.
</details>

**8. Describe an expand-migrate-contract schema change, such as splitting `name` into `firstName` and `lastName`.**

<details>
<summary>Answer</summary>

Expand: deploy code that reads both shapes and writes the new one (`schemaVersion: 2`). Migrate: backfill old documents in throttled batches, for example with a pipeline `updateMany` on `{ schemaVersion: 1 }`. Contract: when everything is migrated and old code is gone, remove the old field handling and unused indexes. The system stays online throughout.
</details>

**9. Give three situations where MongoDB is not the best choice.**

<details>
<summary>Answer</summary>

Highly relational data with heavy multi-table joins and strict integrity (use PostgreSQL), large-scale analytics over historical data (use a warehouse like BigQuery or ClickHouse), and ultra-low-latency caching (Redis). Graph traversal workloads (Neo4j) and search-centric products (Elasticsearch) are other examples.
</details>

**10. How do you safely find and remove an unused index?**

<details>
<summary>Answer</summary>

Check `$indexStats` over a long enough window (including periodic jobs) for indexes with `accesses.ops` of zero, hide it with `db.coll.hideIndex(name)` so the planner ignores it but it can be restored instantly, watch for regressions, and then `dropIndex` once confident.
</details>
