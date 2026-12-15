# MongoDB Change Streams

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What are change streams](#1-what-are-change-streams)
2. [Requirements: replica set and versions](#2-requirements-replica-set-and-versions)
3. [Setting up a local replica set](#3-setting-up-a-local-replica-set)
4. [Your first change stream in mongosh](#4-your-first-change-stream-in-mongosh)
5. [watch() on a collection, database, or cluster](#5-watch-on-a-collection-database-or-cluster)
6. [Anatomy of a change event](#6-anatomy-of-a-change-event)
7. [Operation types](#7-operation-types)
8. [Filtering with a pipeline](#8-filtering-with-a-pipeline)
9. [The fullDocument option](#9-the-fulldocument-option)
10. [Pre-images and post-images](#10-pre-images-and-post-images)
11. [Resume tokens and resuming](#11-resume-tokens-and-resuming)
12. [Starting at a point in time](#12-starting-at-a-point-in-time)
13. [Change streams in Node.js](#13-change-streams-in-nodejs)
14. [Change streams in Python](#14-change-streams-in-python)
15. [Use cases](#15-use-cases)
16. [Production patterns](#16-production-patterns)
17. [Change streams vs alternatives](#17-change-streams-vs-alternatives)
18. [Limits and gotchas](#18-limits-and-gotchas)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. What are change streams

A **change stream** lets your application subscribe to changes happening in MongoDB in real time. Instead of polling ("has anything new arrived?") every few seconds, you open a cursor that stays open and the server pushes an event each time a document is inserted, updated, replaced, or deleted.

```
 App A  --insert-->  +-----------+
 App B  --update-->  |  MongoDB  |  --change events-->  Your watcher
 Shell  --delete-->  +-----------+                       (notify, sync, cache)
```

Under the hood, change streams are built on the **oplog** (the replication log). MongoDB already records every write there so secondaries can copy it. Change streams expose a safe, filtered, resumable view of that log so you never read the oplog directly.

Key properties:

- **Ordered**: events arrive in the order the operations were committed.
- **Resumable**: each event carries a token so you can continue after a crash or disconnect.
- **Filterable**: you can use an aggregation pipeline to receive only events you care about.
- **Majority-committed**: events are only delivered once the write is durable on a majority of nodes, so you never see a change that later rolls back.
- **Secure**: they respect the user's role-based access control (the `changeStream` action).

---

## 2. Requirements: replica set and versions

Change streams are **not available on a standalone `mongod`**. They need the oplog, which only exists with replication. You need one of:

| Deployment | Works? |
|---|---|
| Standalone mongod (no `--replSet`) | No |
| Replica set (even single node) | Yes |
| Sharded cluster | Yes |
| MongoDB Atlas (any tier, including free) | Yes |

Other requirements:

- Storage engine: WiredTiger.
- Read concern `majority` support (enabled by default on modern versions).
- `watch()` on a database or the whole deployment needs MongoDB 4.0+; collection-level needs 3.6+.
- Pre/post images (section 10) need MongoDB 6.0+.

If you try on a standalone server you get an error like:

```
MongoServerError: The $changeStream stage is only supported on replica sets
```

For local development, a **single-node replica set** is the usual trick (next section).

---

## 3. Setting up a local replica set

Start `mongod` with a replica set name, then initiate it once.

```bash
mkdir -p ~/data/rs0
mongod --port 27017 --replSet rs0 --dbpath ~/data/rs0 --bind_ip 127.0.0.1
```

In another terminal:

```bash
mongosh --port 27017 --eval 'rs.initiate({_id:"rs0", members:[{_id:0, host:"127.0.0.1:27017"}]})'
```

Output (real run, on port 27114 in my test):

```
{ ok: 1, ... }
```

Verify the node became primary:

```bash
mongosh --port 27017 --quiet --eval 'db.hello().isWritablePrimary'
# true
```

Connection string for apps must name the replica set:

```
mongodb://127.0.0.1:27017/?replicaSet=rs0
```

With Docker:

```bash
docker run -d --name mongo-rs -p 27017:27017 mongo:8 --replSet rs0 --bind_ip_all
docker exec mongo-rs mongosh --eval 'rs.initiate()'
```

> Tip: with Docker and `rs.initiate()` without a host, the member is registered with the container hostname; connecting from the host machine may then need `directConnection=true` in the URI.

---

## 4. Your first change stream in mongosh

Open two shells. In shell 1, open a stream on a collection:

```js
use shop
const cs = db.orders.watch()
// poll it in a loop
while (!cs.isClosed()) {
  if (cs.hasNext()) printjson(cs.next())
}
```

(`cs.tryNext()` is the non-blocking version. `cs.next()` blocks until an event arrives.)

In shell 2, make some writes:

```js
use shop
db.orders.insertOne({ item: "book", qty: 1, status: "new" })
db.orders.updateOne({ item: "book" }, { $set: { status: "paid" } })
db.orders.deleteOne({ item: "book" })
```

Shell 1 now prints three events (trimmed, real shape):

```js
{
  _id: { _data: '826B210ACF000000022B042C0100296E5A10...' },
  operationType: 'insert',
  clusterTime: Timestamp({ t: 1797327567, i: 2 }),
  wallTime: ISODate('2026-12-15T09:39:27.341Z'),
  fullDocument: { _id: ObjectId('6b21...'), item: 'book', qty: 1, status: 'new' },
  ns: { db: 'shop', coll: 'orders' },
  documentKey: { _id: ObjectId('6b21...') }
}
```

Notice that:

- `fullDocument` is present for inserts automatically.
- Updates, by default, contain only the **delta** (`updateDescription`), not the whole document.
- Deletes contain only the `documentKey`.

---

## 5. watch() on a collection, database, or cluster

`watch()` exists at three scopes. The wider the scope, the more events flow in.

### 5.1 Collection

```js
db.orders.watch()
```

Only events for `shop.orders`.

### 5.2 Database

```js
db.watch()
```

All collections in the current database, including ones created later. DDL events such as `create`, `drop`, `rename`, `createIndexes` appear only if you ask (`showExpandedEvents`, section 7).

Real run: opening `db.watch()` and inserting into collections `a1` and `b1` produced:

```
db-level: [ 'insert:a1', 'insert:b1' ]
```

### 5.3 Whole deployment (cluster)

```js
db.getMongo().watch()          // mongosh
// Node driver:  client.watch()
// PyMongo:      client.watch()
```

Every database except `admin`, `local`, and `config`. Useful for audit-style tooling, but heavy, so filter aggressively.

| Scope | Node | Python | Min version |
|---|---|---|---|
| Collection | `collection.watch()` | `collection.watch()` | 3.6 |
| Database | `db.watch()` | `db.watch()` | 4.0 |
| Deployment | `client.watch()` | `client.watch()` | 4.0 |

---

## 6. Anatomy of a change event

Each event is a document with these main fields:

| Field | Meaning |
|---|---|
| `_id` | The **resume token** (`{ _data: "..." }`). Opaque; store it, do not parse it. |
| `operationType` | `insert`, `update`, `replace`, `delete`, `drop`, `rename`, `dropDatabase`, `invalidate`, ... |
| `clusterTime` | Logical timestamp of the operation. |
| `wallTime` | Wall-clock time on the server (5.0+). |
| `ns` | `{ db, coll }` the change belongs to. |
| `documentKey` | `{ _id }` of the changed document (plus the shard key on sharded collections). |
| `fullDocument` | The document, depending on operation and `fullDocument` option. |
| `fullDocumentBeforeChange` | The document before the change, when pre-images are enabled. |
| `updateDescription` | For updates: `updatedFields`, `removedFields`, `truncatedArrays`. |
| `txnNumber`, `lsid` | Present when the change happened inside a multi-document transaction. |

A real update event from my run (token shortened):

```json
{
  "operationType": "update",
  "ns": { "db": "shop", "coll": "orders" },
  "documentKey": { "_id": "6b210acfdb6ffd6856779bfb" },
  "updateDescription": {
    "updatedFields": { "status": "paid" },
    "removedFields": [],
    "truncatedArrays": []
  },
  "fullDocument": { "item": "book", "qty": 1, "status": "paid" }
}
```

---

## 7. Operation types

| `operationType` | Triggered by | Notes |
|---|---|---|
| `insert` | `insertOne`, `insertMany`, upsert that inserts | `fullDocument` always present. |
| `update` | `updateOne`, `updateMany`, `findOneAndUpdate` | Has `updateDescription`. |
| `replace` | `replaceOne`, `findOneAndReplace` | `fullDocument` always present. |
| `delete` | `deleteOne`, `deleteMany`, TTL expiry | Only `documentKey` (or pre-image if enabled). |
| `drop` | `drop()` on the collection | Followed by an `invalidate` on collection-level streams. |
| `rename` | `renameCollection` | Followed by `invalidate`. |
| `dropDatabase` | `dropDatabase()` | |
| `invalidate` | Stream can no longer continue | Closes the stream; resume with `startAfter`. |

Extra DDL events (`create`, `createIndexes`, `dropIndexes`, `modify`, `shardCollection`, ...) are delivered when you set `showExpandedEvents: true` (6.0+).

Remember: an `updateMany` that touches 1000 documents produces **1000 separate events**, one per document.

---

## 8. Filtering with a pipeline

`watch()` accepts an aggregation pipeline as its first argument. Only a small set of stages are allowed:

`$match`, `$project`, `$addFields`, `$set`, `$replaceRoot`, `$replaceWith`, `$redact`, `$unset`.

Filtering **on the server** saves network and CPU, so always prefer it over filtering in app code.

### 8.1 Only certain operations

```js
db.orders.watch([
  { $match: { operationType: { $in: ["insert", "update"] } } }
])
```

### 8.2 Only certain field values

For inserts and replaces, match on `fullDocument.*`:

```js
db.orders.watch([
  { $match: { "fullDocument.status": "paid" } }
])
```

For updates, `fullDocument` exists only if you requested `updateLookup`. Otherwise match on the delta:

```js
db.orders.watch([
  { $match: { "updateDescription.updatedFields.status": "shipped" } }
])
```

### 8.3 Combining conditions

```js
db.orders.watch([
  {
    $match: {
      $or: [
        { operationType: "insert", "fullDocument.total": { $gte: 1000 } },
        { operationType: "update", "updateDescription.updatedFields.status": "cancelled" }
      ]
    }
  }
])
```

### 8.4 Reshaping events

```js
db.orders.watch([
  { $match: { operationType: "insert" } },
  { $project: { _id: 1, "fullDocument.item": 1, "fullDocument.total": 1, ns: 1 } }
])
```

> Do not project away `_id`. It is the resume token; removing or modifying it makes the stream fail with "Encountered an event whose _id field, which contains the resume token, was modified by the pipeline".

### 8.5 Database or cluster level: filter by namespace

```js
db.watch([{ $match: { "ns.coll": { $in: ["orders", "payments"] } } }])
```

---

## 9. The fullDocument option

By default only inserts and replaces carry `fullDocument`. The `fullDocument` option changes this for updates.

| Value | Behaviour |
|---|---|
| `"default"` | Full doc only for insert/replace. Updates get a delta only. |
| `"updateLookup"` | For updates, the server does a lookup at delivery time and attaches the **current** document. |
| `"whenAvailable"` | (6.0+) Post-image if pre/post images are enabled, else `null`. |
| `"required"` | (6.0+) Post-image; error if pre/post images are not enabled. |

```js
const cs = db.orders.watch([], { fullDocument: "updateLookup" })
```

Real result from my run, after `updateOne({_id}, {$set:{status:"paid"}})`:

```json
{ "op": "update",
  "full": { "item": "book", "qty": 1, "status": "paid" },
  "upd":  { "updatedFields": { "status": "paid" }, "removedFields": [], "truncatedArrays": [] } }
```

### The updateLookup caveat

`updateLookup` reads the document **when the event is delivered**, not at the moment of the update. If two updates happen quickly, both events can show the state after the second update. And if the document was deleted in between, `fullDocument` is `null`. For exact point-in-time snapshots use post-images (next section).

---

## 10. Pre-images and post-images

MongoDB 6.0 added the ability to store the state of a document **before** and **after** each change, so events can carry exact snapshots. It is opt-in per collection because it costs storage.

Enable on an existing collection:

```js
db.runCommand({
  collMod: "acc",
  changeStreamPreAndPostImages: { enabled: true }
})
```

Or at creation:

```js
db.createCollection("acc", { changeStreamPreAndPostImages: { enabled: true } })
```

Then request them:

```js
db.acc.watch([], {
  fullDocument: "required",              // post-image
  fullDocumentBeforeChange: "required"   // pre-image
})
```

Real event from my run, after `$inc: { bal: 5 }` on `{ bal: 10 }`:

```json
{
  "operationType": "update",
  "ns": { "db": "shop", "coll": "acc" },
  "updateDescription": { "updatedFields": { "bal": 15 }, "removedFields": [], "truncatedArrays": [] },
  "fullDocumentBeforeChange": { "_id": "6b210ad2...", "bal": 10 },
  "fullDocument": { "_id": "6b210ad2...", "bal": 15 }
}
```

`fullDocumentBeforeChange` values: `"off"` (default), `"whenAvailable"`, `"required"`.

Pre-images also make **delete** events useful: you get the document that was removed.

Pre-images are stored in `config.system.preimages` and expire after `expireAfterSeconds` (set with `setClusterParameter changeStreamOptions`), otherwise they are kept as long as the oplog entries they belong to.

```js
db.adminCommand({
  setClusterParameter: { changeStreamOptions: { preAndPostImages: { expireAfterSeconds: 100 } } }
})
```

---

## 11. Resume tokens and resuming

Every event's `_id` is a **resume token**. If your process crashes, the network drops, or you deploy a new version, you can continue exactly where you stopped, as long as that point is still inside the oplog window.

### 11.1 Options

| Option | Meaning |
|---|---|
| `resumeAfter: token` | Continue with the first event **after** the token. Cannot be used if the token came from an `invalidate` event. |
| `startAfter: token` | Like `resumeAfter` but can also start a new stream after an `invalidate`. |
| `startAtOperationTime: ts` | Start from a cluster timestamp (no token needed). |

### 11.2 Demo (real run)

I opened a stream, did insert, update, delete, saved the token of the first event, closed the stream, then opened a new one with `resumeAfter`:

```
token: {"_data":"826B210ACF000000022B042C0100296E5A100463E877AEB8..."}
resumed events: [ 'update', 'delete' ]
```

Only the two events after the stored token are replayed.

### 11.3 Where to store the token

- Persist it **after** you have processed the event (at-least-once delivery).
- Store it in MongoDB (a small `checkpoints` collection), Redis, or a file.
- Store it as the object you got (`{ _data: "..." }`), not as a parsed value.

```js
await checkpoints.updateOne(
  { _id: "orders-watcher" },
  { $set: { token: change._id, at: new Date() } },
  { upsert: true }
);
```

### 11.4 postBatchResumeToken

Even when no matching events occur (heavy filtering), the cursor advances. Drivers expose `stream.resumeToken`, which reflects the latest position, including empty batches. Saving it regularly keeps your resume point fresh so you do not fall off the oplog.

### 11.5 Automatic resume

Official drivers **automatically resume** on transient errors (network blip, primary election) using the last token they saw. You only handle resume yourself across process restarts.

### 11.6 When resume fails

If the oplog has rolled past your token you get:

```
ChangeStreamHistoryLost / error code 286
```

or `Resume of change stream was not possible, as the resume point may no longer be in the oplog`. Then you must do a full resync (reload from a snapshot) and start a fresh stream. Prevent this by sizing the oplog for your longest expected downtime:

```js
db.getReplicationInfo()   // shows oplog size and time window
```

---

## 12. Starting at a point in time

```js
// From an operation time (Timestamp)
db.orders.watch([], { startAtOperationTime: Timestamp({ t: 1797327000, i: 1 }) })
```

Pattern for **initial load + changes without gaps**:

1. Open the change stream first and remember the first `resumeToken` (or get the current cluster time from `db.hello().$clusterTime`).
2. Copy the existing data with a normal query.
3. Process events from the stream.

Because events are idempotent upserts keyed by `_id`, overlap between the copy and the stream is harmless.

---

## 13. Change streams in Node.js

Using the official `mongodb` driver (version 7.x tested). Three ways to consume a stream.

### 13.1 Event emitter

```js
import { MongoClient } from "mongodb";

const client = new MongoClient("mongodb://127.0.0.1:27017/?replicaSet=rs0");
await client.connect();
const orders = client.db("shop").collection("orders");

const stream = orders.watch(
  [{ $match: { operationType: { $in: ["insert", "update", "delete"] } } }],
  { fullDocument: "updateLookup" }
);

stream.on("change", (e) => {
  console.log(e.operationType, e.documentKey._id, e.fullDocument);
});
stream.on("error", (err) => console.error("stream error", err));
stream.on("close", () => console.log("closed"));
```

Real output of a run doing insert, update, delete:

```
{"op":"insert","key":{"_id":"6b21..."},"full":{"item":"book","qty":1,"status":"new"}}
{"op":"update","key":{"_id":"6b21..."},"full":{"item":"book","qty":1,"status":"paid"},"upd":{"updatedFields":{"status":"paid"}, ...}}
{"op":"delete","key":{"_id":"6b21..."}}
```

### 13.2 Async iterator (recommended)

```js
const stream = orders.watch();
try {
  for await (const change of stream) {
    await handle(change);
    await saveToken(stream.resumeToken);
  }
} finally {
  await stream.close();
}
```

### 13.3 hasNext / next / tryNext

```js
while (await stream.hasNext()) {
  const change = await stream.next();
}

// non-blocking poll
const maybe = await stream.tryNext();   // null if nothing right now
```

### 13.4 Resuming after restart

```js
const saved = await checkpoints.findOne({ _id: "orders-watcher" });
const stream = orders.watch([], saved ? { resumeAfter: saved.token } : {});
```

### 13.5 Closing and graceful shutdown

```js
process.on("SIGTERM", async () => {
  await stream.close();
  await client.close();
  process.exit(0);
});
```

### 13.6 Pushing events to browsers with Server-Sent Events

```js
app.get("/orders/stream", (req, res) => {
  res.set({ "Content-Type": "text/event-stream", "Cache-Control": "no-cache", Connection: "keep-alive" });
  res.flushHeaders();

  const stream = orders.watch([{ $match: { operationType: "insert" } }]);
  stream.on("change", (e) => res.write(`data: ${JSON.stringify(e.fullDocument)}\n\n`));

  req.on("close", () => stream.close());
});
```

One change stream per HTTP client does not scale. For many clients, open **one** stream per server and fan out events through an in-memory emitter.

### 13.7 Mongoose

```js
const stream = Order.watch([{ $match: { operationType: "insert" } }]);
stream.on("change", (e) => console.log(e.fullDocument));
```

Mongoose models expose `Model.watch()`, which wraps the driver (see `../Express/10-express-mongodb-and-mongoose.md`).

---

## 14. Change streams in Python

```python
from pymongo import MongoClient

client = MongoClient("mongodb://127.0.0.1:27017/?replicaSet=rs0")
orders = client.shop.orders

pipeline = [{"$match": {"operationType": {"$in": ["insert", "update"]}}}]

with orders.watch(pipeline, full_document="updateLookup") as stream:
    for change in stream:
        print(change["operationType"], change["documentKey"])
        token = stream.resume_token   # persist this
```

Non-blocking poll:

```python
with orders.watch() as stream:
    while stream.alive:
        change = stream.try_next()
        if change is None:
            continue
        handle(change)
```

Resume:

```python
orders.watch(resume_after=saved_token)
```

Motor (async):

```python
async with orders.watch() as stream:
    async for change in stream:
        ...
```

---

## 15. Use cases

| Use case | How change streams help |
|---|---|
| **Real-time notifications** | Push a message when an order is paid or a comment is added. |
| **Cache invalidation** | Evict or update Redis entries when the source document changes. |
| **Search index sync** | Mirror writes to Elasticsearch/OpenSearch. |
| **Event-driven microservices** | Publish domain events to Kafka/RabbitMQ without dual writes. |
| **Auditing** | Record who changed what, using pre-images. |
| **Analytics pipelines** | Stream changes to a warehouse. |
| **Live dashboards** | Update counters and charts without polling. |
| **Data migration / dual-write replacement** | Keep old and new stores in sync during a migration. |
| **Triggers** | Run business logic after a write (Atlas Triggers are built on them). |

A common pattern is the **outbox pattern**: a service writes the business document and an `outbox` document in one transaction; a change stream on `outbox` publishes to a broker and marks it done. This guarantees you never publish an event for a write that rolled back.

---

## 16. Production patterns

### 16.1 One watcher process

Only one instance should process a given stream, otherwise every instance handles every event. Options:

- Run the watcher as a **separate worker** deployment with one replica.
- Use **leader election** (a lock document with TTL in MongoDB, or Redis `SET NX PX`).
- Partition by a hash of `documentKey._id` and run N filtered streams:

```js
{ $match: { $expr: { $eq: [{ $abs: { $mod: [{ $toHashedIndexKey: "$documentKey._id" }, 4] } }, 0] } } }
```

### 16.2 Idempotent handlers

Delivery is **at-least-once** around restarts (you may reprocess an event after crashing before saving the token). Make handlers idempotent: use upserts, event ids, or unique constraints.

### 16.3 Checkpointing strategy

- Save the token every N events or every few seconds, not on every event, if throughput is high.
- Always save after the side effect succeeded.

### 16.4 Backpressure

Do not run slow work inside the event callback without limits. Use a queue with bounded concurrency, or process via `for await` so the cursor only fetches more when you are ready.

### 16.5 Error handling and reconnection

```js
async function watchForever() {
  let token = await loadToken();
  while (true) {
    const stream = orders.watch([], token ? { resumeAfter: token } : {});
    try {
      for await (const change of stream) {
        await process(change);
        token = stream.resumeToken;
        await saveToken(token);
      }
    } catch (err) {
      console.error("stream failed, retrying", err.message);
      if (err.code === 286) { token = null; await fullResync(); }  // history lost
      await new Promise((r) => setTimeout(r, 1000));
    } finally {
      await stream.close().catch(() => {});
    }
  }
}
```

### 16.6 Large documents

An event, including `fullDocument`, must fit in 16 MB. Since 7.0, `$changeStreamSplitLargeEvent` can split oversized events into fragments:

```js
db.orders.watch([{ $changeStreamSplitLargeEvent: {} }])
```

### 16.7 Monitoring

- Lag: compare `event.clusterTime` with the current time.
- Oplog window: `db.getReplicationInfo().timeDiffHours` must exceed your worst downtime.
- Count of resumes and `286` errors.

---

## 17. Change streams vs alternatives

| Approach | Pros | Cons |
|---|---|---|
| **Polling** (query by `updatedAt`) | Simple, works anywhere | Latency, wasted queries, misses deletes |
| **Tailing the oplog directly** | Fast | Unsupported, fragile, unsafe on sharded clusters |
| **Tailable cursors on capped collections** | Simple, works on standalone | Only capped collections, no filtering/resume |
| **Application events** (emit after write) | Easy | Misses writes from other apps/scripts; dual-write risk |
| **Change streams** | Official, resumable, filterable, cluster-wide | Replica set required; oplog window limits |
| **Atlas Triggers** | No server to run | Atlas only, platform limits |

---

## 18. Limits and gotchas

- **Needs a replica set.** A standalone server cannot open a stream.
- **Do not modify `_id`** in the pipeline (resume token).
- **Updates are deltas** unless you use `updateLookup` or post-images.
- **`updateLookup` is not a snapshot**; it can reflect a later state or be `null`.
- **Deletes carry no document** unless pre-images are enabled.
- **Multi-document transactions**: events are emitted at commit, in order, sharing the transaction's `clusterTime`.
- **Dropping the watched collection** invalidates a collection-level stream; resume with `startAfter`.
- **Each stream holds a server cursor.** Thousands of streams are costly; fan out in your app.
- **Oplog window**: if you are offline longer than the oplog covers, you cannot resume.
- **Idle streams** still work but the cursor has `maxAwaitTimeMS` (default 1s polling inside the server).
- **Read preference** applies; secondaries can serve streams but may lag.
- **Sharded clusters** need `mongos`; events are merged and ordered by `clusterTime`.
- **Security**: users need the `changeStream` and `find` privileges on the resources.

---

## Quick Cheat Sheet

```js
// Scopes
db.coll.watch()                    // collection
db.watch()                         // database
client.watch()                     // deployment

// Filter on the server
db.coll.watch([{ $match: { operationType: "insert" } }])

// Update snapshots
db.coll.watch([], { fullDocument: "updateLookup" })

// Exact pre/post images (6.0+)
db.runCommand({ collMod: "c", changeStreamPreAndPostImages: { enabled: true } })
db.c.watch([], { fullDocument: "required", fullDocumentBeforeChange: "required" })

// Resume
coll.watch([], { resumeAfter: token })       // continue after token
coll.watch([], { startAfter: token })        // also works after invalidate
coll.watch([], { startAtOperationTime: ts }) // from a timestamp

// Node
for await (const change of stream) { await handle(change); save(stream.resumeToken) }

// Local replica set
mongod --replSet rs0 --dbpath ./data
mongosh --eval 'rs.initiate()'
```

| Event field | Meaning |
|---|---|
| `_id` | Resume token |
| `operationType` | insert / update / replace / delete / ... |
| `documentKey` | `_id` of changed doc |
| `fullDocument` | Doc (rules depend on options) |
| `updateDescription` | Delta for updates |
| `fullDocumentBeforeChange` | Pre-image |

---

## Practice Questions

**1. Why can't you open a change stream on a standalone mongod?**

<details>
<summary>Answer</summary>

Change streams read from the oplog, which only exists when replication is enabled. A standalone server has no oplog. Run a single-node replica set (`--replSet rs0` plus `rs.initiate()`) for development.
</details>

**2. What is the difference between `collection.watch()`, `db.watch()`, and `client.watch()`?**

<details>
<summary>Answer</summary>

They differ in scope: a single collection, all collections in one database, or all databases in the deployment (except `admin`, `local`, `config`). The wider the scope, the more events arrive, so use `$match` on `ns` to filter.
</details>

**3. An `updateOne` event has no full document. Why, and how do you get it?**

<details>
<summary>Answer</summary>

By default updates only include `updateDescription` (the delta). Set `fullDocument: "updateLookup"` to have the server attach the current document, or enable pre/post images and use `fullDocument: "required"` for an exact post-image.
</details>

**4. What is the caveat of `updateLookup`?**

<details>
<summary>Answer</summary>

The lookup happens when the event is delivered, not when the update happened. Quick successive updates can show the later state in both events, and if the document was deleted meanwhile, `fullDocument` is `null`. Post-images are exact.
</details>

**5. What is a resume token and how do you use it?**

<details>
<summary>Answer</summary>

It is the `_id` of each change event (`{ _data: "..." }`), an opaque marker of a position in the stream. Persist it after processing each event, then pass it as `resumeAfter` (or `startAfter`) when reopening the stream so you continue without missing or reprocessing events (beyond at-least-once overlap).
</details>

**6. When would resuming fail, and what do you do?**

<details>
<summary>Answer</summary>

When the oplog has rolled over past the token's position (error code 286, `ChangeStreamHistoryLost`). You must do a full resync (reload current state) and open a fresh stream. Prevent it by sizing the oplog window larger than your longest downtime and checkpointing `resumeToken` regularly.
</details>

**7. Which pipeline stages can you use in `watch()`, and what must you never change?**

<details>
<summary>Answer</summary>

Only `$match`, `$project`, `$addFields`, `$set`, `$replaceRoot`, `$replaceWith`, `$redact`, `$unset`. You must not remove or modify the `_id` field because it is the resume token.
</details>

**8. How do you enable pre-images and what does a delete event then contain?**

<details>
<summary>Answer</summary>

Run `collMod` with `changeStreamPreAndPostImages: { enabled: true }` (MongoDB 6.0+) and open the stream with `fullDocumentBeforeChange: "required"` or `"whenAvailable"`. A delete event then includes `fullDocumentBeforeChange`, the document as it was before removal.
</details>

**9. Several app instances each open the same change stream and send emails. What goes wrong and how do you fix it?**

<details>
<summary>Answer</summary>

Every instance receives every event, so each email is sent multiple times. Run the watcher as a single worker, use leader election, or partition events by hashing `documentKey._id` across workers. Also make handlers idempotent.
</details>

**10. Explain the outbox pattern with change streams.**

<details>
<summary>Answer</summary>

In one transaction, write the business document and an `outbox` document describing the event. A change stream on `outbox` inserts publishes the event to a broker (Kafka, RabbitMQ) and then marks or deletes it. This avoids dual-write inconsistencies, because an event only exists if the business write committed.
</details>
