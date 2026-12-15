# MongoDB Transactions and ACID

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is ACID and Why It Matters](#1-what-is-acid-and-why-it-matters)
2. [Atomicity of Single-Document Operations](#2-atomicity-of-single-document-operations)
3. [Setting Up: Replica Set Required](#3-setting-up-replica-set-required)
4. [Multi-Document Transactions: The Basics](#4-multi-document-transactions-the-basics)
5. [Sessions](#5-sessions)
6. [withTransaction and the Callback API](#6-withtransaction-and-the-callback-api)
7. [Manual Control: startTransaction, commit, abort](#7-manual-control-starttransaction-commit-abort)
8. [Isolation: Snapshot Reads and Write Conflicts](#8-isolation-snapshot-reads-and-write-conflicts)
9. [Read Concern, Write Concern and Read Preference](#9-read-concern-write-concern-and-read-preference)
10. [Causal Consistency](#10-causal-consistency)
11. [Retry Logic and Error Labels](#11-retry-logic-and-error-labels)
12. [Limitations and Operational Limits](#12-limitations-and-operational-limits)
13. [A Complete Example in Node.js](#13-a-complete-example-in-nodejs)
14. [When NOT to Use Transactions](#14-when-not-to-use-transactions)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. What Is ACID and Why It Matters

A **transaction** groups several operations so they succeed or fail as one unit. The classic example is a bank transfer: subtract from account A **and** add to account B. If the system crashes between the two steps, money would vanish. Transactions prevent that.

**ACID** is the set of guarantees a reliable transaction system provides:

| Letter | Property | Meaning | Shop example |
|--------|----------|---------|--------------|
| **A** | Atomicity | All operations happen or none do | Decrease stock **and** create the order, or do neither |
| **C** | Consistency | Data moves from one valid state to another (constraints hold) | Stock never goes below 0; unique indexes stay unique |
| **I** | Isolation | Concurrent transactions do not see each other's half-finished work | Two shoppers buying the last item do not both succeed |
| **D** | Durability | Once committed, data survives crashes | A confirmed order is not lost after a restart |

MongoDB has had atomicity for **single documents** since the beginning. **Multi-document ACID transactions** arrived in version 4.0 (replica sets) and 4.2 (sharded clusters).

The important design insight: MongoDB's document model lets you put data that changes together **in one document**, so a large share of applications do not need multi-document transactions at all. Use transactions when the data is truly spread across documents or collections.

All outputs in this note come from MongoDB 8.3.4 (single-node replica set `rs0`) using mongosh and the shop dataset (`users`, `products`, `orders`).

---

## 2. Atomicity of Single-Document Operations

Every write to a **single document** is atomic, even if it changes many fields or embedded documents and arrays. Readers see the document either entirely before or entirely after the update, never half-way.

```js
db.orders.updateOne(
  { _id: 1 },
  {
    $set:  { status: "returned" },
    $push: { items: { productId: 9, qty: 1, price: 1 } }
  }
)
```

Result:

```json
{ "_id": 1, "status": "returned",
  "items": [ { "productId": 1, "qty": 1, "price": 80 },
             { "productId": 2, "qty": 2, "price": 25 },
             { "productId": 9, "qty": 1, "price": 1 } ] }
```

Both changes were applied together. If the server fails midway, neither is visible after recovery.

Useful atomic single-document tools:

| Operator or feature | Use |
|---------------------|-----|
| `$inc`, `$mul`, `$min`, `$max` | Atomic counters and bounds |
| `$push`, `$pull`, `$addToSet` | Atomic array changes |
| `findOneAndUpdate`, `findOneAndDelete` | Read and write in one atomic step |
| Update with a filter condition | Compare-and-set (optimistic concurrency) |

### 2.1 Atomic conditional update: reserve stock

```js
db.products.updateOne(
  { _id: 1, stock: { $gte: 1 } },       // the check...
  { $inc: { stock: -1 } }               // ...and the change happen atomically
)
// { matchedCount: 1, modifiedCount: 1 }   when stock was available
// { matchedCount: 0, modifiedCount: 0 }   when sold out (nothing is changed)
```

Because the filter and the update run as a single atomic operation on one document, two concurrent buyers cannot both take the last item. No transaction needed.

### 2.2 Optimistic concurrency with a version field

```js
db.products.updateOne(
  { _id: 1, version: 7 },                              // only if nobody changed it since I read it
  { $set: { price: 85 }, $inc: { version: 1 } }
)
// if modifiedCount is 0, somebody else changed it: re-read and retry
```

### 2.3 What single-document atomicity does not cover

- Operations spanning **multiple documents** (for example `updateMany`) are **not** atomic as a group: each document is atomic, but if the operation fails midway some documents will already be changed.
- Writes to **two collections**, or to a parent and a child document, are separate operations.

For those cases, either redesign so the data lives in one document (embedding), or use a multi-document transaction.

---

## 3. Setting Up: Replica Set Required

Multi-document transactions need a **replica set** (or sharded cluster). A standalone `mongod` rejects them. Even for local development, run a one-node replica set:

```bash
mongod --port 27017 --dbpath /data/db --replSet rs0
```

```js
// in mongosh, once
rs.initiate()
```

Check:

```js
const h = db.hello()
h.setName            // 'rs0'
h.isWritablePrimary  // true
h.hosts              // [ '127.0.0.1:27112' ]
```

Why a replica set? Transactions rely on the **oplog** (the replicated operation log) and snapshot support, which only exist in replica sets. MongoDB Atlas clusters are always replica sets, so transactions work there out of the box.

On a standalone server you get:

```
MongoServerError: Transaction numbers are only allowed on a replica set member or mongos
```

---

## 4. Multi-Document Transactions: The Basics

A multi-document transaction can read and write **multiple documents, in multiple collections, databases, and shards**, with ACID guarantees:

- **All-or-nothing commit**: either every change in the transaction becomes visible together, or none do.
- **Snapshot isolation**: inside the transaction you see a consistent snapshot of the data as of the transaction start. Changes made by others after that moment are not visible to you.
- Changes made inside the transaction are **invisible to everyone else** until commit.

The lifecycle:

```
startTransaction  ->  operations (reads and writes)  ->  commitTransaction   (changes become visible)
                                                    \->  abortTransaction    (everything is discarded)
```

All operations of the transaction must be issued **with the same session** (section 5). Operations outside the session are not part of the transaction.

The shop example: place an order. We must reduce stock **and** create the order document. Either both or neither.

```js
const session = db.getMongo().startSession()
const shop = session.getDatabase("shop")       // IMPORTANT: use the session's database handle

session.withTransaction(() => {
  const r = shop.products.updateOne({ _id: 1, stock: { $gte: 1 } }, { $inc: { stock: -1 } })
  if (r.modifiedCount !== 1) throw new Error("out of stock")

  shop.orders.insertOne({
    _id: 100, userId: 1, status: "pending", createdAt: new Date(),
    items: [ { productId: 1, qty: 1, price: 80 } ], total: 80
  })
}, { readConcern: { level: "snapshot" }, writeConcern: { w: "majority" } })

session.endSession()

db.products.findOne({ _id: 1 }).stock       // 24   (was 25)
db.orders.countDocuments({ _id: 100 })      // 1
```

Both changes committed together.

---

## 5. Sessions

A **session** is a server-side context that tracks a sequence of related operations for one logical client. Transactions are always bound to a session, so you create one first.

```js
const session = db.getMongo().startSession()                 // mongosh
// Node.js: const session = client.startSession()
```

What a session provides:

| Feature | Description |
|---------|-------------|
| Transaction scope | A session runs at most **one transaction at a time** |
| Causal consistency | Tracks operation and cluster times for read-your-writes (section 10) |
| Retryable writes | Session ids and transaction numbers let the server de-duplicate retried writes |
| Lifetime | Sessions time out after 30 minutes of inactivity by default |

Rules:

- Use the session's collection objects, or pass `{ session }` to every operation. In mongosh use `session.getDatabase("shop")`. In Node.js pass `{ session }` as an option on each call.
- A session is **not thread safe**: use it from one logical flow of operations at a time.
- Always call `session.endSession()` when done (use `try/finally`).
- Do not share a session between concurrent requests in a server; create one per request or transaction.

Options when starting a session:

```js
db.getMongo().startSession({ causalConsistency: true })
```

And default transaction options can be set per session or per transaction (see section 9).

---

## 6. withTransaction and the Callback API

`withTransaction` is the **recommended** way to run a transaction because it handles the commit and the **automatic retry** of transient failures for you.

```js
session.withTransaction(callback, options)
```

What it does:

1. Starts a transaction.
2. Runs your callback (all your operations).
3. Commits.
4. If a `TransientTransactionError` is raised (for example a write conflict), it **aborts and re-runs the whole callback** from the start.
5. If the commit fails with `UnknownTransactionCommitResult`, it **retries the commit**.
6. It stops retrying after about 120 seconds.

Consequences you must respect:

- **The callback may run more than once**, so it must be free of external side effects (do not send emails or charge cards inside it) and should be idempotent with respect to local state.
- If the callback throws a non-transient error, the transaction is aborted and the error is re-thrown.

Demonstration of abort: the second operation fails because the `_id` already exists. The first operation (a stock decrement) is rolled back.

```js
const s2 = db.getMongo().startSession()
try {
  s2.withTransaction(() => {
    s2.getDatabase("shop").products.updateOne({ _id: 1 }, { $inc: { stock: -1 } })
    s2.getDatabase("shop").orders.insertOne({ _id: 100 })           // duplicate key
  })
} catch (e) { print("aborted:", e.codeName || e.code) }
s2.endSession()

db.products.findOne({ _id: 1 }).stock       // 24   (unchanged: the decrement was rolled back)
```

Output:

```
aborted: 11000
stock after abort: 24
```

The duplicate key error (code 11000) is not transient, so the transaction was aborted, nothing was retried, and the earlier stock change disappeared.

---

## 7. Manual Control: startTransaction, commit, abort

The lower-level API gives full control (and full responsibility for retries).

```js
const s3 = db.getMongo().startSession()
s3.startTransaction({ readConcern: { level: "snapshot" }, writeConcern: { w: "majority" } })

const d3 = s3.getDatabase("shop")
d3.products.updateOne({ _id: 2 }, { $inc: { stock: -5 } })

d3.products.findOne({ _id: 2 }).stock         // 95   inside the transaction
db.products.findOne({ _id: 2 }).stock         // 100  outside: change is invisible until commit

s3.commitTransaction()
s3.endSession()

db.products.findOne({ _id: 2 }).stock         // 95   visible after commit
```

Rollback with `abortTransaction`:

```js
const s4 = db.getMongo().startSession()
s4.startTransaction()
s4.getDatabase("shop").products.updateOne({ _id: 2 }, { $inc: { stock: -50 } })
s4.abortTransaction()
s4.endSession()
db.products.findOne({ _id: 2 }).stock         // 95   unchanged
```

Notes:

- A transaction that fails with an error is automatically aborted by the server; calling `abortTransaction` afterwards is optional but harmless.
- After an error the transaction cannot continue: start a new one.
- Only `commitTransaction` makes writes durable and visible.
- Unlike `withTransaction`, you must implement the retry loops for transient errors and unknown commit results yourself (section 11).

Which to use:

| API | When |
|-----|------|
| `withTransaction` (callback API) | Default choice: retries built in |
| `startTransaction` / `commitTransaction` | Need custom retry/logic, or integrating with framework control flow |

---

## 8. Isolation: Snapshot Reads and Write Conflicts

### 8.1 Snapshot isolation

With read concern `"snapshot"` the transaction reads from a point-in-time snapshot. Other clients' changes after the transaction started are not visible inside it.

```js
const c = db.getMongo().startSession()
c.startTransaction({ readConcern: { level: "snapshot" } })

c.getDatabase("shop").products.findOne({ _id: 4 }).price      // 150
db.products.updateOne({ _id: 4 }, { $set: { price: 999 } })   // another client changes it, outside

c.getDatabase("shop").products.findOne({ _id: 4 }).price      // 150  (snapshot, still the old value)
db.products.findOne({ _id: 4 }).price                         // 999  (outside the transaction)
c.commitTransaction()
```

Output:

```
tx read: 150
tx read again: 150  outside: 999
```

So you get **repeatable reads** and no dirty reads.

### 8.2 Write conflicts

If two transactions try to modify the **same document**, the second writer fails immediately with a **`WriteConflict`** error (MongoDB does not wait). This protects isolation without long-held locks, but it means you must be ready to retry.

```js
const a = db.getMongo().startSession(), b = db.getMongo().startSession()
a.startTransaction(); b.startTransaction()

a.getDatabase("shop").products.updateOne({ _id: 3 }, { $inc: { stock: -1 } })
b.getDatabase("shop").products.updateOne({ _id: 3 }, { $inc: { stock: -1 } })   // fails
```

Output:

```
conflict: WriteConflict [TransientTransactionError] Caused by :: Write conflict during plan execution
          and yielding is disabled. :: Please retry your operation or multi-document transaction.
```

After the failure, transaction `b` has been aborted by the server:

```
b after conflict: NoSuchTransaction [TransientTransactionError] Transaction with { txnNumber: 1 } has been aborted.
```

Notice the `TransientTransactionError` label on both errors: it tells the application that retrying the **entire transaction** is safe. `withTransaction` does that automatically.

A plain single-document write outside a transaction that conflicts with an in-flight transaction will wait/retry internally (it is invisible to you but can add latency). Long transactions that touch hot documents cause many conflicts.

### 8.3 Reducing conflicts

- Keep transactions **short** and touch as few documents as possible.
- Always access documents in a **consistent order** to reduce contention.
- Avoid single "hot" documents (global counters) in transactions.

---

## 9. Read Concern, Write Concern and Read Preference

These three settings control **what data you read**, **how safe your writes are**, and **which node you read from**.

### 9.1 Read concern: what version of the data you see

| Level | Meaning |
|-------|---------|
| `local` | Default for most reads. Returns the node's most recent data; may later be rolled back |
| `available` | Like local but for sharded clusters may return orphan documents; lowest latency |
| `majority` | Returns data acknowledged by a majority of nodes: it will not be rolled back |
| `linearizable` | Reflects all majority-acknowledged writes before the read (primary only, slowest) |
| `snapshot` | Used in transactions: a consistent point-in-time snapshot |

For transactions the read concern is set **on the transaction** (not on individual operations): `startTransaction({ readConcern: { level: "snapshot" } })`. Allowed values for a transaction: `local` (default), `majority`, and `snapshot`.

Per query:

```js
db.products.find().readConcern("majority")
```

### 9.2 Write concern: how safe a write is before it is acknowledged

```js
{ w: <number | "majority">, j: <boolean>, wtimeout: <ms> }
```

| Option | Meaning |
|--------|---------|
| `w: 1` | Acknowledged by the primary only |
| `w: "majority"` | Acknowledged by a majority of voting nodes (survives failover); default since MongoDB 5.0 |
| `w: 0` | No acknowledgement (fire and forget; dangerous) |
| `j: true` | Wait until written to the on-disk journal |
| `wtimeout` | How long to wait for acknowledgement before returning an error |

For transactions, the write concern applies at **commit** time. Use `w: "majority"` for important data to avoid losing a committed transaction on failover.

Default write concern of the server in our test:

```js
db.adminCommand({ getDefaultRWConcern: 1 }).defaultWriteConcern
// { w: 'majority', wtimeout: 0 }
```

A write concern error does not undo a write. We asked for `w: 3` on a one-node replica set:

```js
db.orders.insertOne({ _id: 300, userId: 1 }, { writeConcern: { w: 3, wtimeout: 500 } })
// MongoServerError: UnsatisfiableWriteConcern: Not enough data-bearing nodes

db.orders.countDocuments({ _id: 300 })        // 1   <- the document WAS written
```

The lesson: a write concern error means "I cannot confirm the durability level you asked for", not "the write did not happen". Do not assume a rollback.

### 9.3 Read preference: which node serves reads

| Mode | Reads from |
|------|------------|
| `primary` (default) | The primary only |
| `primaryPreferred` | Primary; falls back to a secondary if unavailable |
| `secondary` | Secondaries only |
| `secondaryPreferred` | Secondary if possible; else primary |
| `nearest` | The lowest latency node |

```js
db.products.find().readPref("secondaryPreferred")
```

Facts:

- **Transactions with reads must use read preference `primary`** (all operations in a transaction run on the primary).
- Reading from secondaries can return **stale** data (replication lag). Use it for analytics and read scaling where slight staleness is fine, not for read-after-write logic, unless you use causal consistency.
- Tag sets and `maxStalenessSeconds` can restrict which secondaries are used.

### 9.4 Combining them: common recipes

| Goal | Settings |
|------|----------|
| Strongest durability for important writes | `writeConcern: { w: "majority", j: true }` |
| Reads that never roll back | `readConcern: "majority"` |
| Consistent multi-document reads and writes | Transaction: `readConcern: "snapshot"`, `writeConcern: "majority"` |
| Read-your-writes on secondaries | Causal consistency session + `majority` read and write |
| Analytics off the primary | `readPreference: "secondary"` |

---

## 10. Causal Consistency

In a replica set, writes go to the primary and replicate to secondaries a moment later. If you write to the primary and immediately read from a secondary, you might not see your own write. **Causal consistency** guarantees that reads reflect the writes that causally precede them, in the order you expect:

- **Read your writes**: you see your own earlier writes.
- **Monotonic reads**: you never see older data after seeing newer data.
- **Monotonic writes**: your writes are applied in order.
- **Writes follow reads**: a write is ordered after the reads that influenced it.

Enable it with a **causally consistent session**:

```js
const cs = db.getMongo().startSession({ causalConsistency: true })
cs.getDatabase("shop").orders.insertOne({ _id: 200, userId: 2, status: "pending", total: 1 })

// this read (even if routed to a secondary) waits until it has seen the write above
cs.getDatabase("shop").orders.find({ _id: 200 }).readConcern("majority").toArray().length    // 1
cs.endSession()
```

How it works: the session remembers the **operation time** and **cluster time** of its last operation and sends them with later reads (`afterClusterTime`). A secondary waits until it has replicated to at least that time before answering.

Requirements for the full guarantees:

- Use `readConcern: "majority"` and `writeConcern: { w: "majority" }`.
- Use the **same session** for the related operations (carry `operationTime` / `clusterTime` between sessions when you cannot, with `advanceOperationTime` and `advanceClusterTime`).
- Client sessions default to causal consistency in many drivers (check yours).

When to use: read-after-write on secondaries (a user posts a comment, then reloads the page and the read hits a secondary). Cost: a bit of waiting when the secondary lags.

---

## 11. Retry Logic and Error Labels

Distributed systems fail transiently: elections, network blips, write conflicts. MongoDB reports whether an error is safe to retry using **error labels**.

| Label | Meaning | Action |
|-------|---------|--------|
| `TransientTransactionError` | The transaction failed before commit due to a temporary cause (write conflict, election, aborted) | **Retry the whole transaction** from the beginning |
| `UnknownTransactionCommitResult` | The commit outcome is uncertain (network error at commit) | **Retry only the commit** |
| `RetryableWriteError` | A single write failed in a way that is safe to retry (drivers do this automatically with retryable writes) | Driver retries once automatically |

You saw `[TransientTransactionError]` in the write conflict output. With `withTransaction` the driver implements this logic, so most code needs no extra loop.

### 11.1 Manual retry pattern (when not using withTransaction)

```js
async function runTransactionWithRetry(session, txnFunc) {
  while (true) {
    try {
      await txnFunc(session)                         // startTransaction + operations
      break
    } catch (err) {
      await session.abortTransaction()
      if (err.errorLabels?.includes("TransientTransactionError")) {
        continue                                      // retry the entire transaction
      }
      throw err                                       // real error
    }
  }
}

async function commitWithRetry(session) {
  while (true) {
    try {
      await session.commitTransaction()
      break
    } catch (err) {
      if (err.errorLabels?.includes("UnknownTransactionCommitResult")) {
        continue                                      // retry just the commit
      }
      throw err
    }
  }
}
```

### 11.2 Retryable writes

Independent of transactions, **retryable writes** (on by default in modern drivers, `retryWrites=true` in the connection string) make the driver retry a single write once after a transient network error or failover, and the server ensures it is applied **at most once** using the session id and transaction number. Retryable writes do not cover multi-document operations like `updateMany`, but inside a transaction the transaction logic applies instead.

### 11.3 Idempotency

Because retries can happen, design for idempotency:

- Use a client-generated **unique order id** (or an idempotency key with a unique index) so a retried order insert does not create duplicates.
- Make callbacks free of external side effects; perform notifications **after** the transaction commits (for example write an "outbox" document inside the transaction and process it asynchronously).

---

## 12. Limitations and Operational Limits

| Topic | Limit or behaviour |
|-------|--------------------|
| Deployment | Needs a replica set or sharded cluster (not standalone) |
| Duration | `transactionLifetimeLimitSeconds` defaults to **60 seconds**; longer transactions are aborted |
| Size | All changes must fit in the oplog entries: since 4.2 split across multiple entries, but still limited by memory and cache pressure |
| Cache pressure | A transaction holds a snapshot, so long ones keep the storage engine from cleaning old versions |
| Collections | Can create collections and indexes inside a transaction (4.4+) as long as no data access conflicts; cannot create them in cross-shard writes in older versions |
| Operations not allowed | Operations on `config`, `admin`, `local` databases and `system.*` collections; `count` (use `countDocuments`); user and role management commands |
| Capped collections | Cannot write to a capped collection in a transaction |
| Read preference | Must be `primary` |
| Write conflicts | Fail immediately; need retry |
| Locks | Transactions wait up to `maxTransactionLockRequestTimeoutMillis` (default 5 ms) for locks |
| Performance | More overhead than a single-document write: extra round trips, snapshot retention, commit coordination, especially on shards |
| Sharded cluster | Supported from 4.2; commit uses two-phase protocol, slower than single-shard |
| Nesting | No nested transactions; one transaction per session at a time |
| Time series and some DDL | Restrictions on some collection types |

Check the lifetime limit on your server:

```js
db.adminCommand({ getParameter: 1, transactionLifetimeLimitSeconds: 1 }).transactionLifetimeLimitSeconds
// 60
```

Creating a collection inside a transaction works in modern versions:

```js
const e = db.getMongo().startSession()
e.startTransaction()
e.getDatabase("shop").createCollection("txcoll")
e.getDatabase("shop").txcoll.insertOne({ a: 1 })
e.commitTransaction()
e.endSession()
db.getCollectionNames().includes("txcoll")        // true
```

General performance guidance:

1. Keep transactions short: do reads and computations **before** starting when possible, and put only the necessary writes inside.
2. Limit the number of documents modified (rule of thumb: under 1,000).
3. Avoid user interaction or slow external calls inside a transaction.
4. Index all queries inside the transaction, since scans take longer and increase conflicts.
5. Use `w: "majority"` at commit, accept the latency.
6. Measure: monitor `serverStatus().transactions` (started, committed, aborted counts).

---

## 13. A Complete Example in Node.js

Placing an order for several items for a user, with stock checks, in one transaction. Uses `withTransaction` and the Node.js driver.

```js
const { MongoClient } = require("mongodb");

async function placeOrder(client, userId, cart) {
  const session = client.startSession();
  const shop = client.db("shop");
  let orderId;

  try {
    await session.withTransaction(async () => {
      let total = 0;
      const items = [];

      for (const line of cart) {                         // [{ productId, qty }]
        // atomic conditional decrement: fails if not enough stock
        const r = await shop.collection("products").findOneAndUpdate(
          { _id: line.productId, stock: { $gte: line.qty } },
          { $inc: { stock: -line.qty } },
          { session, returnDocument: "before", projection: { price: 1 } }
        );
        if (!r) throw new Error(`Insufficient stock for product ${line.productId}`);

        items.push({ productId: line.productId, qty: line.qty, price: r.price });   // price snapshot
        total += r.price * line.qty;
      }

      const res = await shop.collection("orders").insertOne(
        { userId, status: "pending", createdAt: new Date(), items, total },
        { session }
      );
      orderId = res.insertedId;

      await shop.collection("users").updateOne(
        { _id: userId },
        { $inc: { "stats.orderCount": 1, "stats.lifetimeValue": total } },
        { session }
      );
    }, {
      readConcern:  { level: "snapshot" },
      writeConcern: { w: "majority" },
      readPreference: "primary"
    });

    return orderId;                                      // committed: now safe to send emails etc.
  } finally {
    await session.endSession();
  }
}
```

Points to notice:

- Every operation passes `{ session }`.
- The callback only does database work (it can be retried safely).
- `findOneAndUpdate` with a stock condition gives the atomic check; the transaction guarantees all lines of the order succeed or none do.
- The price is read inside the transaction and stored as a snapshot in the order.
- Side effects (email, payment capture) happen **after** the transaction returns successfully.

Verification of the outcome using the shop data (from our mongosh run): after a committed transaction the stock dropped from 25 to 24 and order 100 existed; after an aborted transaction stock stayed at 24 and no partial order appeared.

---

## 14. When NOT to Use Transactions

Transactions are a tool, not a default. Prefer designs that avoid them:

1. **Single-document updates**: if everything that must change together lives in one document, atomic updates already give you ACID. This is the preferred MongoDB design (embedding). In the order example, an `orders` document with embedded `items` needs no transaction.
2. **Conditional atomic updates** (`stock >= qty`) solve many race conditions without a transaction.
3. **Idempotent, eventually consistent flows**: use an outbox or saga pattern: each step is a single-document atomic update, with compensation (undo) on failure. Good for microservices and long-running processes.
4. **High-throughput writes to a hot path**: transactions add latency and conflicts.
5. **Long-running or big batch work**: break into smaller idempotent batches rather than one giant transaction (60 second limit).
6. **Analytics reads**: transactions are not needed for read-only reporting; use `readConcern: "majority"` or snapshot reads in a short transaction if you need a consistent view.
7. **Operations on a standalone server**: not supported.

Use transactions when:

- Several documents (often in different collections) must change atomically and cannot sensibly be one document (transferring money between two accounts, order + stock + payment ledger entry).
- You need to **read and write multiple documents consistently** (snapshot isolation).
- Correctness matters more than a few extra milliseconds.

A quick decision guide:

| Situation | Choice |
|-----------|--------|
| Update many fields of one document | Single atomic update |
| Check-and-decrement a counter | Atomic update with a filter |
| Order + stock + ledger across collections | Multi-document transaction |
| Long process across services | Saga / outbox with idempotent steps |
| `updateMany` that should be all-or-nothing | Transaction (or redesign) |

Final remarks on design: if you find that most of your operations need multi-document transactions, it often signals that the model should be revisited (see the data modeling note): data that changes together should be stored together.

---

## Quick Cheat Sheet

```js
// Atomic single doc
db.c.updateOne({ _id: 1, stock: { $gte: 1 } }, { $inc: { stock: -1 } })

// Session + callback transaction (recommended)
const session = client.startSession()
await session.withTransaction(async () => {
  await col1.updateOne(f, u, { session })
  await col2.insertOne(doc, { session })
}, { readConcern: { level: "snapshot" }, writeConcern: { w: "majority" }, readPreference: "primary" })
await session.endSession()

// Manual
session.startTransaction({ readConcern: { level: "snapshot" }, writeConcern: { w: "majority" } })
session.commitTransaction()   // or session.abortTransaction()

// mongosh: use the session's db
const s = db.getMongo().startSession(); const d = s.getDatabase("shop")

// Per-operation settings
db.c.find().readConcern("majority").readPref("secondaryPreferred")
db.c.insertOne(doc, { writeConcern: { w: "majority", j: true, wtimeout: 5000 } })

// Causal consistency
db.getMongo().startSession({ causalConsistency: true })
```

| Concept | Remember |
|---------|----------|
| ACID | Atomicity, Consistency, Isolation, Durability |
| Single document | Always atomic, including embedded docs and arrays |
| Multi-document tx | Needs replica set; 4.0 (replica set), 4.2 (sharded) |
| Session | Every transaction operation must use it |
| `withTransaction` | Auto-retry on `TransientTransactionError` and commit unknowns; callback may run many times |
| Isolation | Snapshot reads; second writer to the same doc gets `WriteConflict` |
| Read concern | `local`, `majority`, `snapshot`, `linearizable` |
| Write concern | `w: "majority"` + `j: true` for safety; error does not undo the write |
| Read preference | Must be `primary` inside transactions |
| Causal consistency | Read-your-writes across nodes via session cluster times |
| Error labels | `TransientTransactionError` retry whole tx; `UnknownTransactionCommitResult` retry commit |
| Limits | 60 s default lifetime, keep short, no capped collections, no admin/config/local |
| Prefer | Embedding and atomic updates; transactions when truly multi-document |

---

## Practice Questions

**1.** What does ACID stand for, and which part does MongoDB guarantee natively for any single-document write?

<details>
<summary>Answer</summary>

Atomicity, Consistency, Isolation, Durability. Any write to a single document (including its embedded documents and arrays) is atomic: it applies entirely or not at all, so no transaction is needed for changes confined to one document.
</details>

**2.** Why can two shoppers not both buy the last keyboard with `updateOne({ _id: 1, stock: { $gte: 1 } }, { $inc: { stock: -1 } })`?

<details>
<summary>Answer</summary>

The filter check and the decrement happen atomically on one document. The second update sees stock 0, matches nothing (`matchedCount: 0`), and changes nothing.
</details>

**3.** What infrastructure is required for multi-document transactions, and how do you get it in local development?

<details>
<summary>Answer</summary>

A replica set (or sharded cluster). Locally start `mongod --replSet rs0` and run `rs.initiate()` for a single-node replica set. A standalone server rejects transactions.
</details>

**4.** In mongosh, you start a transaction on a session but your update is not rolled back after `abortTransaction`. What is the likely bug?

<details>
<summary>Answer</summary>

The operation was run on `db` (the non-session handle) instead of `session.getDatabase("shop")` (or without passing `{ session }` in the driver), so it was never part of the transaction. All operations must use the session.
</details>

**5.** What does `withTransaction` do that `startTransaction` / `commitTransaction` does not?

<details>
<summary>Answer</summary>

It automatically retries the whole callback on `TransientTransactionError` and retries the commit on `UnknownTransactionCommitResult` (up to about 120 seconds), and handles commit/abort for you. With manual control you write these loops yourself. Because the callback may run several times, it must have no external side effects.
</details>

**6.** Two transactions update the same product at the same time. What happens to the second?

<details>
<summary>Answer</summary>

It fails immediately with a `WriteConflict` error labelled `TransientTransactionError` (it does not wait), and its transaction is aborted. The application (or `withTransaction`) should retry the whole transaction.
</details>

**7.** Explain read concern `snapshot` and show what you observe inside versus outside a transaction.

<details>
<summary>Answer</summary>

The transaction reads from a consistent point-in-time snapshot. In our test a product price read inside the transaction stayed 150 even after another client set it to 999, while a read outside showed 999. This gives repeatable reads with no dirty reads.
</details>

**8.** What is the difference between `w: 1` and `w: "majority"`, and does a write concern error mean the write was rolled back?

<details>
<summary>Answer</summary>

`w: 1` is acknowledged by the primary only (it can be lost on failover); `w: "majority"` waits for a majority of voting nodes so the write survives failover. A write concern error does not roll back the write: with `w: 3` on a one-node set we got `UnsatisfiableWriteConcern` yet the document existed afterwards.
</details>

**9.** What is causal consistency and how do you enable it?

<details>
<summary>Answer</summary>

It guarantees read-your-writes, monotonic reads and writes, and writes-follow-reads across nodes, by tracking operation and cluster times in a session. Enable with `startSession({ causalConsistency: true })` and use `majority` read and write concerns, with related operations in the same session.
</details>

**10.** Name three situations where you should avoid a multi-document transaction and what to do instead.

<details>
<summary>Answer</summary>

(1) Changes confined to one document: use a single atomic update and embed related data. (2) Simple race conditions like stock decrement: use a conditional atomic update. (3) Long running or cross-service workflows: use an outbox or saga with idempotent single-document steps. Also avoid huge or slow transactions because of the 60 second lifetime and write conflicts.
</details>
