# MongoDB with Node.js (Official Driver)

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Driver vs Mongoose](#1-driver-vs-mongoose)
2. [Installing and project setup](#2-installing-and-project-setup)
3. [Connection strings](#3-connection-strings)
4. [MongoClient and connecting](#4-mongoclient-and-connecting)
5. [Connection pooling](#5-connection-pooling)
6. [Databases, collections, and ObjectId](#6-databases-collections-and-objectid)
7. [Create: insertOne and insertMany](#7-create-insertone-and-insertmany)
8. [Read: find, findOne, and projections](#8-read-find-findone-and-projections)
9. [Update operations](#9-update-operations)
10. [Delete operations](#10-delete-operations)
11. [Cursors](#11-cursors)
12. [Aggregation](#12-aggregation)
13. [Bulk writes](#13-bulk-writes)
14. [Transactions](#14-transactions)
15. [Error handling](#15-error-handling)
16. [Indexes](#16-indexes)
17. [Change streams](#17-change-streams)
18. [TypeScript support](#18-typescript-support)
19. [Project structure](#19-project-structure)
20. [Testing and debugging](#20-testing-and-debugging)
21. [Common pitfalls](#21-common-pitfalls)
22. [Quick Cheat Sheet](#quick-cheat-sheet)
23. [Practice Questions](#practice-questions)

---

## 1. Driver vs Mongoose

There are two common ways to talk to MongoDB from Node.js:

|                             | Official `mongodb` driver                                   | Mongoose                                         |
| --------------------------- | ----------------------------------------------------------- | ------------------------------------------------ |
| What it is                  | Thin, low-level client from MongoDB Inc.                    | ODM (object-document mapper) built on the driver |
| Schemas                     | None (optional server-side validation)                      | Defined in code                                  |
| Validation, hooks, populate | Manual                                                      | Built in                                         |
| Performance/overhead        | Minimal                                                     | Small overhead                                   |
| Learning curve              | Closer to the mongosh syntax                                | Extra concepts (models, middleware)              |
| Best for                    | Scripts, services, tight control, TypeScript with own types | CRUD apps with strict structure                  |

This note covers the **official driver**. The query syntax (`find`, `$set`, aggregation) is identical to mongosh, which makes it easy to move between them.

> For the Mongoose approach (schemas, models, populate, hooks) see `../Express/10-express-mongodb-and-mongoose.md`.

All outputs below are from real runs using `mongodb` driver v7.10 on Node 22 against MongoDB 8.3.

---

## 2. Installing and project setup

```bash
mkdir app && cd app
npm init -y
npm install mongodb
```

Use ES modules by adding `"type": "module"` to `package.json`, so you can write `import`:

```json
{
  "name": "app",
  "type": "module",
  "scripts": { "start": "node src/server.js" }
}
```

Requirements: current drivers need a supported Node LTS (v7 requires Node 20+).

Also useful:

```bash
npm install dotenv                 # load .env (or: node --env-file=.env)
npm install -D nodemon             # restart on change
```

---

## 3. Connection strings

A connection string (URI) tells the driver where and how to connect.

```
mongodb://[user:pass@]host1[:port1][,host2...]/[database][?options]
mongodb+srv://[user:pass@]cluster.example.mongodb.net/[database][?options]
```

| Form                                        | Use                                                   |
| ------------------------------------------- | ----------------------------------------------------- |
| `mongodb://127.0.0.1:27017`                 | Local single server                                   |
| `mongodb://127.0.0.1:27017/?replicaSet=rs0` | Local replica set                                     |
| `mongodb://h1,h2,h3/?replicaSet=rs0`        | Self-hosted replica set with seed list                |
| `mongodb+srv://`                            | Atlas. `+srv` looks up hosts and TLS settings via DNS |

Useful options:

| Option                              | Meaning                                               |
| ----------------------------------- | ----------------------------------------------------- |
| `replicaSet=rs0`                    | Replica set name                                      |
| `retryWrites=true`                  | Retry a write once on transient errors (default true) |
| `w=majority`                        | Write concern                                         |
| `readPreference=secondaryPreferred` | Where reads go                                        |
| `authSource=admin`                  | Database where the user is defined                    |
| `maxPoolSize=50`                    | Pool size                                             |
| `serverSelectionTimeoutMS=5000`     | How long to wait for a usable server                  |
| `appName=myapi`                     | Shows in server logs and Atlas                        |
| `directConnection=true`             | Connect to one node, skip discovery                   |

Rules:

- **Percent-encode** special characters in passwords (`@` becomes `%40`, `/` becomes `%2F`).
- Keep the URI in an environment variable, never in source control.

```bash
# .env
MONGODB_URI=mongodb://127.0.0.1:27017/?replicaSet=rs0
DB_NAME=shop
```

---

## 4. MongoClient and connecting

```js
import { MongoClient } from "mongodb";

const client = new MongoClient(process.env.MONGODB_URI);

async function main() {
  await client.connect();
  const ping = await client.db("admin").command({ ping: 1 });
  console.log("connected", ping.ok); // connected 1
}
main()
  .catch(console.error)
  .finally(() => client.close());
```

Key points:

- Create **one** `MongoClient` per process and reuse it. It manages a pool internally.
- Since driver 4.7, `client.connect()` is optional: the first operation connects lazily. Calling it explicitly makes startup errors appear early (fail fast).
- `await client.close()` on shutdown (for scripts, otherwise the process stays alive).

If the server is unreachable, after `serverSelectionTimeoutMS` you get:

```
MongoServerSelectionError
```

### Client options

```js
const client = new MongoClient(uri, {
  maxPoolSize: 20,
  minPoolSize: 2,
  serverSelectionTimeoutMS: 5000,
  socketTimeoutMS: 45000,
  retryWrites: true,
  appName: "shop-api",
});
```

### Stable API

Pin server behaviour so a server upgrade cannot break your queries:

```js
import { MongoClient, ServerApiVersion } from "mongodb";
const client = new MongoClient(uri, {
  serverApi: {
    version: ServerApiVersion.v1,
    strict: true,
    deprecationErrors: true,
  },
});
```

---

## 5. Connection pooling

The driver keeps a **pool of TCP connections per server**. Each operation borrows a connection, runs, and returns it.

| Option               | Default      | Meaning                                 |
| -------------------- | ------------ | --------------------------------------- |
| `maxPoolSize`        | 100          | Max simultaneous connections per server |
| `minPoolSize`        | 0            | Connections kept open                   |
| `maxIdleTimeMS`      | 0 (no limit) | Close idle connections after this time  |
| `waitQueueTimeoutMS` | 0 (no limit) | Max wait for a free connection          |
| `maxConnecting`      | 2            | Concurrent connection creations         |

Guidance:

- **One client per process**, created at startup and exported. Creating a client per request leaks connections and slows everything.
- In serverless (Lambda, Vercel), cache the client in a module-level variable so warm invocations reuse it:

```js
let cached;
export async function getClient() {
  if (!cached) {
    cached = new MongoClient(process.env.MONGODB_URI, { maxPoolSize: 5 });
    await cached.connect();
  }
  return cached;
}
```

- Total connections = instances x `maxPoolSize` x servers. Make sure the sum stays below the server connection limit (Atlas tiers cap it).
- Monitor with pool events:

```js
const client = new MongoClient(uri, { monitorCommands: true });
client.on("connectionPoolCreated", (e) => console.log("pool created"));
client.on("connectionCheckOutFailed", (e) =>
  console.log("checkout failed", e.reason),
);
client.on("commandFailed", (e) => console.log("command failed", e.commandName));
```

---

## 6. Databases, collections, and ObjectId

```js
const db = client.db("shop"); // no network call; lazy
const users = db.collection("users"); // lazy; created on first write
```

Databases and collections are created automatically on the first insert.

### ObjectId

The default `_id` is a 12-byte `ObjectId` (timestamp + random + counter). Query by id with an `ObjectId`, not a string:

```js
import { ObjectId } from "mongodb";

const id = new ObjectId("6b210acfdb6ffd6856779bfb");
await users.findOne({ _id: id });

ObjectId.isValid(req.params.id); // validate user input first
id.getTimestamp(); // creation Date
id.toString(); // hex string
```

Querying `{ _id: "6b21..." }` with a string silently matches nothing, a classic bug.

---

## 7. Create: insertOne and insertMany

```js
const r1 = await users.insertOne({
  name: "Asha",
  email: "asha@x.com",
  age: 30,
  tags: ["a"],
});
console.log(r1);
// { acknowledged: true, insertedId: new ObjectId('6b210b9acbe3ef632be2beff') }

const r2 = await users.insertMany([
  { name: "Ben", email: "ben@x.com", age: 25 },
  { name: "Cy", email: "cy@x.com", age: 41 },
]);
console.log(r2.insertedCount, Object.keys(r2.insertedIds));
// 2 [ '0', '1' ]
```

- The driver adds `_id` to your object if missing (it **mutates** the object passed in).
- `insertMany` is **ordered** by default: it stops at the first error. Use `{ ordered: false }` to continue and collect all errors.
- Large arrays are batched automatically (the driver splits by size/count limits).
- Documents must be under 16 MB.

---

## 8. Read: find, findOne, and projections

```js
// one document or null
await users.findOne(
  { email: "ben@x.com" },
  { projection: { _id: 0, name: 1, age: 1 } },
);
// { name: 'Ben', age: 25 }

// many documents: find() returns a cursor, not an array
const rows = await users
  .find({ age: { $gte: 30 } })
  .sort({ age: -1 })
  .project({ _id: 0, name: 1 })
  .limit(10)
  .skip(0)
  .toArray();
// [ { name: 'Cy' }, { name: 'Asha' } ]
```

Query operators are the same as in mongosh:

```js
users.find({ age: { $gt: 20, $lt: 40 } });
users.find({ name: { $in: ["Asha", "Ben"] } });
users.find({ $or: [{ age: { $lt: 18 } }, { tags: "vip" }] });
users.find({ name: { $regex: /^a/i } });
users.find({ "address.city": "Pune" });
users.find({ tags: { $all: ["a", "b"] } });
users.find({ phone: { $exists: false } });
```

Counting:

```js
await users.countDocuments({ age: { $gt: 20 } }); // exact, runs a query
await users.estimatedDocumentCount(); // fast, from metadata, no filter
await users.distinct("age"); // [ 20, 26, 30, 42 ]
```

Collation (case-insensitive sorting and matching):

```js
users.find({ name: "asha" }).collation({ locale: "en", strength: 2 });
```

---

## 9. Update operations

Always use update **operators** (`$set`, `$inc`, ...). A plain object as the update is rejected by the driver (it requires atomic operators), which protects you from accidentally replacing documents.

```js
const r = await users.updateOne(
  { name: "Ben" },
  { $set: { age: 26 }, $inc: { logins: 1 } },
);
console.log(r);
// { acknowledged: true, modifiedCount: 1, upsertedId: null, upsertedCount: 0, matchedCount: 1 }
```

| Method                                   | Behaviour                            |
| ---------------------------------------- | ------------------------------------ |
| `updateOne(filter, update, opts)`        | First match only                     |
| `updateMany(filter, update, opts)`       | All matches                          |
| `replaceOne(filter, doc)`                | Replace whole document (keeps `_id`) |
| `findOneAndUpdate(filter, update, opts)` | Update and return the document       |
| `findOneAndReplace`, `findOneAndDelete`  | Same idea                            |

### Upsert

```js
const r = await users.updateOne(
  { email: "d@x.com" },
  {
    $set: { lastSeen: new Date() },
    $setOnInsert: { name: "Dee", createdAt: new Date() },
  },
  { upsert: true },
);
r.upsertedCount; // 1 on first run, 0 after
```

### Return the updated document

```js
const doc = await users.findOneAndUpdate(
  { name: "Cy" },
  { $inc: { age: 1 } },
  { returnDocument: "after", projection: { _id: 0 } },
);
// driver v6+ returns the document directly (or null), not { value }
// { name: 'Cy', email: 'cy@x.com', age: 42 }
```

### Array operators

```js
await users.updateOne({ name: "Asha" }, { $push: { tags: "x" } });
await users.updateOne({ name: "Asha" }, { $addToSet: { tags: "y" } });
await users.updateOne({ name: "Asha" }, { $pull: { tags: "x" } });
await users.updateOne({ "items.sku": "A1" }, { $set: { "items.$.qty": 5 } }); // first matching element
await users.updateOne(
  { _id },
  { $set: { "items.$[e].qty": 0 } },
  { arrayFilters: [{ "e.qty": { $lt: 0 } }] },
);
```

Do not use two operators on the same path in one update (`$push` and `$addToSet` on `tags`): the server reports a conflict error.

### Pipeline updates

```js
await users.updateOne({ _id }, [
  { $set: { fullName: { $concat: ["$first", " ", "$last"] } } },
]);
```

---

## 10. Delete operations

```js
await users.deleteOne({ email: "d@x.com" }); // { acknowledged: true, deletedCount: 1 }
await users.deleteMany({ active: false });
await users.findOneAndDelete({ name: "Ben" }); // returns the deleted doc
await users.drop(); // whole collection (and indexes)
```

`deleteMany({})` removes all documents but keeps the collection and indexes (slower than `drop()` for large data).

---

## 11. Cursors

`find()` and `aggregate()` return a **cursor**, a lazy handle that fetches documents from the server in batches (default first batch 101 docs, then up to 16 MB).

### 11.1 Consume a cursor

```js
// 1. all at once (loads everything in memory)
const all = await users.find().toArray();

// 2. async iteration (streams, memory-friendly): recommended
for await (const doc of users.find().sort({ age: 1 })) {
  console.log(doc.name);
}
// Dee, Ben, Asha, Cy   (real output)

// 3. manual
const cursor = users.find();
while (await cursor.hasNext()) {
  const doc = await cursor.next();
}

// 4. forEach
await users.find().forEach((d) => console.log(d._id));
```

### 11.2 Tuning

```js
users.find().batchSize(500); // docs per round trip
users.find().maxTimeMS(2000); // server aborts long queries
users.find().hint({ email: 1 }); // force an index
users.find().allowDiskUse(true); // for big sorts
```

### 11.3 Always close early-exited cursors

If you stop iterating before the end (a `break`), close it to free the server resource:

```js
const cursor = users.find();
for await (const d of cursor) {
  if (found(d)) break;
}
await cursor.close();
```

`for await` closes the cursor automatically on `break` or error, but manual iteration does not.

### 11.4 Cursors are single-use

Once exhausted, a cursor returns nothing. Call `cursor.rewind()` or create a new one.

### 11.5 Streaming to HTTP

```js
app.get("/export", async (req, res) => {
  res.type("application/x-ndjson");
  for await (const doc of users.find()) res.write(JSON.stringify(doc) + "\n");
  res.end();
});
```

### 11.6 Pagination

Use `skip/limit` for small pages and **range queries** (keyset) for large ones, as described in `19-mongodb-best-practices.md`:

```js
const page = await posts
  .find({ _id: { $lt: lastId } })
  .sort({ _id: -1 })
  .limit(20)
  .toArray();
```

---

## 12. Aggregation

`collection.aggregate(pipeline)` returns a cursor.

```js
const out = await users
  .aggregate([
    {
      $group: {
        _id: { $gte: ["$age", 30] },
        n: { $sum: 1 },
        avg: { $avg: "$age" },
      },
    },
    { $sort: { _id: 1 } },
  ])
  .toArray();
// [ { _id: false, n: 2, avg: 23 }, { _id: true, n: 2, avg: 36 } ]
```

A more realistic pipeline (orders by customer, joined with users):

```js
const top = await db
  .collection("orders")
  .aggregate(
    [
      {
        $match: { status: "paid", createdAt: { $gte: new Date("2026-01-01") } },
      },
      {
        $group: {
          _id: "$userId",
          total: { $sum: "$amount" },
          orders: { $sum: 1 },
        },
      },
      { $sort: { total: -1 } },
      { $limit: 5 },
      {
        $lookup: {
          from: "users",
          localField: "_id",
          foreignField: "_id",
          as: "user",
        },
      },
      { $unwind: "$user" },
      { $project: { _id: 0, name: "$user.name", total: 1, orders: 1 } },
    ],
    { allowDiskUse: true, maxTimeMS: 10_000 },
  )
  .toArray();
```

Tips:

- Put `$match` and `$limit` as early as possible so indexes are used.
- Build pipelines from small functions for reuse:

```js
const byStatus = (status) => ({ $match: { status } });
const paginate = (page, size) => [{ $skip: page * size }, { $limit: size }];
await orders.aggregate([byStatus("paid"), ...paginate(0, 20)]).toArray();
```

- Use `explain` to check the plan:

```js
const plan = await users.find({ email: "ben@x.com" }).explain("queryPlanner");
console.log(plan.queryPlanner.winningPlan);
// { isCached: false, stage: 'EXPRESS_IXSCAN', keyPattern: '{ email: 1 }', indexName: 'email_1' }
```

---

## 13. Bulk writes

`bulkWrite` sends many mixed operations in one round trip.

```js
const res = await users.bulkWrite(
  [
    { insertOne: { document: { name: "E", email: "e@x.com", age: 50 } } },
    { updateOne: { filter: { name: "E" }, update: { $set: { age: 51 } } } },
    {
      updateMany: {
        filter: { age: { $lt: 18 } },
        update: { $set: { minor: true } },
      },
    },
    {
      replaceOne: {
        filter: { name: "F" },
        replacement: { name: "F", age: 1 },
        upsert: true,
      },
    },
    { deleteOne: { filter: { name: "Dee" } } },
  ],
  { ordered: false },
);

console.log(
  res.insertedCount,
  res.modifiedCount,
  res.deletedCount,
  res.upsertedCount,
);
```

- `ordered: true` (default) stops at the first error; `false` runs all and reports errors together (faster, parallelizable).
- Ideal for importing data and syncing batches: chunk to a few thousand operations.

---

## 14. Transactions

Transactions need a **replica set** (or sharded cluster). A transaction groups writes across documents and collections so they all commit or none do.

### 14.1 withTransaction (recommended)

`withTransaction` starts the transaction, runs your callback, commits, and **automatically retries** on transient errors and unknown commit results.

```js
async function transfer(from, to, amount) {
  const session = client.startSession();
  try {
    await session.withTransaction(async () => {
      const debit = await accounts.updateOne(
        { _id: from, balance: { $gte: amount } },
        { $inc: { balance: -amount } },
        { session },
      );
      if (debit.modifiedCount === 0) throw new Error("insufficient funds");
      await accounts.updateOne(
        { _id: to },
        { $inc: { balance: amount } },
        { session },
      );
    });
  } finally {
    await session.endSession();
  }
}
```

Real run, starting with A=100, B=0:

```
transfer("A","B",60)  -> [ { _id: 'A', bal: 40 }, { _id: 'B', bal: 60 } ]
transfer("A","B",60)  -> rolled back: insufficient funds
final                 -> [ { _id: 'A', bal: 40 }, { _id: 'B', bal: 60 } ]
```

### 14.2 Rules

- **Pass `{ session }` to every operation** that should be in the transaction. An operation without it runs outside and is not rolled back (the most common mistake).
- The callback may run **more than once** (retries), so avoid non-idempotent side effects (sending emails) inside it.
- Throwing an error aborts and rolls back.
- Keep transactions short: default lifetime limit is 60 seconds.
- Collections must exist before the transaction (create them first on older versions; 4.4+ can create implicitly).
- Options:

```js
await session.withTransaction(fn, {
  readConcern: { level: "snapshot" },
  writeConcern: { w: "majority" },
  readPreference: "primary",
});
```

### 14.3 Manual control

```js
session.startTransaction();
try {
  await col.insertOne(doc, { session });
  await session.commitTransaction();
} catch (e) {
  await session.abortTransaction();
  throw e;
}
```

You then handle `TransientTransactionError` retries yourself. Prefer `withTransaction`.

### 14.4 Design to avoid transactions

MongoDB documents are atomic on their own. If you embed related data in one document, one `updateOne` is already atomic. Use multi-document transactions only when you truly span documents.

---

## 15. Error handling

### 15.1 Error classes

| Class                                                | When                                                              |
| ---------------------------------------------------- | ----------------------------------------------------------------- |
| `MongoServerError`                                   | The server rejected the command (duplicate key, validation, auth) |
| `MongoServerSelectionError`                          | No suitable server within `serverSelectionTimeoutMS`              |
| `MongoNetworkError` / `MongoNetworkTimeoutError`     | Connection problems                                               |
| `MongoBulkWriteError`                                | `bulkWrite` / `insertMany` partial failures                       |
| `MongoParseError`, `MongoInvalidArgumentError`       | Bad URI or arguments                                              |
| `MongoNotConnectedError`, `MongoTopologyClosedError` | Using a closed client                                             |

### 15.2 Duplicate key (11000)

```js
import { MongoServerError } from "mongodb";

try {
  await users.insertOne({ name: "Dup", email: "asha@x.com" });
} catch (err) {
  if (err instanceof MongoServerError && err.code === 11000) {
    console.log(err.keyValue); // { email: 'asha@x.com' }
    // respond with 409 Conflict
  } else {
    throw err;
  }
}
```

Real output: `true 11000 {"email":"asha@x.com"}`.

### 15.3 Common codes

| Code  | Meaning                               |
| ----- | ------------------------------------- |
| 11000 | Duplicate key                         |
| 121   | Document failed validation            |
| 13    | Unauthorized                          |
| 18    | Authentication failed                 |
| 50    | MaxTimeMSExpired                      |
| 112   | WriteConflict (retry the transaction) |
| 286   | Change stream history lost            |

### 15.4 Labels

```js
if (err.hasErrorLabel("TransientTransactionError")) {
  /* retry the whole transaction */
}
if (err.hasErrorLabel("UnknownTransactionCommitResult")) {
  /* retry commit */
}
if (err.hasErrorLabel("RetryableWriteError")) {
  /* driver retries once automatically */
}
```

### 15.5 Fail fast on startup

```js
try {
  await client.connect();
  await client.db("admin").command({ ping: 1 });
} catch (err) {
  console.error("MongoDB connection failed:", err.message);
  process.exit(1);
}
```

### 15.6 Express central handler

```js
app.use((err, req, res, next) => {
  if (err?.code === 11000)
    return res
      .status(409)
      .json({ error: "Already exists", fields: err.keyValue });
  if (err?.code === 121)
    return res.status(400).json({ error: "Validation failed" });
  console.error(err);
  res.status(500).json({ error: "Internal error" });
});
```

### 15.7 Graceful shutdown

```js
for (const sig of ["SIGINT", "SIGTERM"]) {
  process.on(sig, async () => {
    await client.close();
    process.exit(0);
  });
}
```

---

## 16. Indexes

```js
await users.createIndex({ email: 1 }, { unique: true }); // 'email_1'
await users.createIndex({ lastName: 1, firstName: 1 }); // compound
await users.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 }); // TTL
await users.createIndex(
  { status: 1 },
  { partialFilterExpression: { active: true } },
);
await posts.createIndex({ title: "text", body: "text" });
await users.createIndexes([{ key: { a: 1 } }, { key: { b: -1 } }]);

const list = await users.indexes();
console.log(list.map((i) => i.name)); // [ '_id_', 'email_1' ]

await users.dropIndex("email_1");
```

- `createIndex` is **idempotent** when the definition is identical. Running it at startup is safe.
- A different definition under the same name throws `IndexOptionsConflict`.
- Create indexes in a migration or startup script, not on every request.
- Building an index on a large collection takes time but does not block reads and writes (4.2+).
- Use `explain("executionStats")` to confirm: `totalDocsExamined` should be close to `nReturned`.

```js
const s = await users.find({ age: { $gt: 20 } }).explain("executionStats");
console.log(s.executionStats.totalDocsExamined, s.executionStats.nReturned);
```

---

## 17. Change streams

Requires a replica set. Full coverage is in `15-mongodb-change-streams.md`; the essentials:

```js
const stream = orders.watch(
  [{ $match: { operationType: { $in: ["insert", "update"] } } }],
  { fullDocument: "updateLookup" },
);

for await (const change of stream) {
  console.log(
    change.operationType,
    change.documentKey._id,
    change.fullDocument,
  );
  await saveToken(stream.resumeToken);
}
```

Real output of an insert, update, and delete sequence:

```
{"op":"insert", "full":{"item":"book","qty":1,"status":"new"}}
{"op":"update", "full":{"item":"book","qty":1,"status":"paid"}, "upd":{"updatedFields":{"status":"paid"}}}
{"op":"delete"}
```

Resume after restart with `orders.watch([], { resumeAfter: savedToken })`.

---

## 18. TypeScript support

The driver ships types. Give the collection an interface for autocompletion and type-checked filters:

```ts
import { MongoClient, ObjectId, Collection } from "mongodb";

interface User {
  _id: ObjectId;
  name: string;
  email: string;
  age?: number;
  tags: string[];
  createdAt: Date;
}

const users: Collection<User> = client.db("shop").collection<User>("users");

const u = await users.findOne({ email: "a@x.com" }); // User | null
u?.name;

await users.insertOne({
  name: "A",
  email: "a@x.com",
  tags: [],
  createdAt: new Date(),
}); // _id optional on insert
await users.updateOne({ _id: u!._id }, { $set: { age: 31 } }); // checked against User
```

Use `OptionalId<User>` for inserts and `WithId<User>` for documents read back.

---

## 19. Project structure

A layout that keeps database access separate from HTTP code:

```
shop-api/
  package.json
  .env                      # MONGODB_URI, DB_NAME (not committed)
  src/
    server.js               # start HTTP server after DB connects
    app.js                  # express app, routes, error handler
    config/
      env.js                # read and validate env vars
    db/
      client.js             # MongoClient singleton, connect/close
      indexes.js            # ensureIndexes()
    repositories/
      users.repo.js         # all queries for users
      orders.repo.js
    services/
      checkout.service.js   # business logic, transactions
    routes/
      users.routes.js
    middleware/
      errors.js
  scripts/
    seed.js
    migrate.js
  test/
    users.repo.test.js
```

### db/client.js

```js
import { MongoClient } from "mongodb";
import { env } from "../config/env.js";

const client = new MongoClient(env.MONGODB_URI, {
  maxPoolSize: 20,
  appName: "shop-api",
});
let db;

export async function connect() {
  await client.connect();
  db = client.db(env.DB_NAME);
  return db;
}

export const getDb = () => {
  if (!db) throw new Error("DB not connected. Call connect() first.");
  return db;
};

export const getClient = () => client;
export const close = () => client.close();
```

### db/indexes.js

```js
import { getDb } from "./client.js";

export async function ensureIndexes() {
  const db = getDb();
  await db.collection("users").createIndex({ email: 1 }, { unique: true });
  await db.collection("orders").createIndex({ userId: 1, createdAt: -1 });
}
```

### repositories/users.repo.js

```js
import { ObjectId } from "mongodb";
import { getDb } from "../db/client.js";

const col = () => getDb().collection("users");

export const findById = (id) => col().findOne({ _id: new ObjectId(id) });
export const findByEmail = (email) => col().findOne({ email });
export async function create(data) {
  const doc = { ...data, createdAt: new Date() };
  const { insertedId } = await col().insertOne(doc);
  return { _id: insertedId, ...doc };
}
export const list = ({ limit = 20, after } = {}) =>
  col()
    .find(after ? { _id: { $gt: new ObjectId(after) } } : {})
    .sort({ _id: 1 })
    .limit(limit)
    .toArray();
```

### server.js

```js
import { connect, close } from "./db/client.js";
import { ensureIndexes } from "./db/indexes.js";
import { app } from "./app.js";

await connect();
await ensureIndexes();
const server = app.listen(3000, () => console.log("listening on 3000"));

async function shutdown() {
  server.close();
  await close();
  process.exit(0);
}
process.on("SIGINT", shutdown);
process.on("SIGTERM", shutdown);
```

Why this layout: routes know nothing about MongoDB, repositories own query shapes, services own transactions, and tests can swap the repository.

---

## 20. Testing and debugging

- **mongodb-memory-server** gives an in-memory mongod for tests (use `MongoMemoryReplSet` when you need transactions or change streams).

```bash
npm i -D mongodb-memory-server
```

```js
import { MongoMemoryReplSet } from "mongodb-memory-server";
const rs = await MongoMemoryReplSet.create({ replSet: { count: 1 } });
const client = new MongoClient(rs.getUri());
```

- Use a unique database name per test file, and drop it in `afterAll`.
- Turn on command logging:

```js
const client = new MongoClient(uri, { monitorCommands: true });
client.on("commandStarted", (e) =>
  console.log(e.commandName, JSON.stringify(e.command).slice(0, 200)),
);
```

- Slow queries: `db.setProfilingLevel(1, { slowms: 100 })` in mongosh, then inspect `system.profile`.

---

## 21. Common pitfalls

1. **New `MongoClient` per request.** Exhausts connections. Create one and reuse it.
2. **String `_id` vs `ObjectId`.** `findOne({ _id: req.params.id })` matches nothing. Convert with `new ObjectId(id)` after `ObjectId.isValid`.
3. **Forgetting `await` on `toArray()`.** You get a Promise, not data.
4. **Forgetting `{ session }` in a transaction.** The write escapes the transaction.
5. **Mutating inserted objects.** The driver adds `_id` to the object you passed; reusing it for a second `insertOne` causes a duplicate key error.
6. **Unbounded `find().toArray()`.** Always `limit` or stream through a cursor.
7. **Thinking `modifiedCount` equals `matchedCount`.** Setting a field to its current value matches but does not modify.
8. **Using `skip` for deep pagination.** It scans and discards. Use range queries.
9. **Closing the client while operations are pending.** `await` all work first.
10. **Old return shape of `findOneAndUpdate`.** Older drivers returned `{ value }`; v6+ returns the document directly.
11. **Storing money as a JS number.** Use `Decimal128` or integer cents.
12. **Not handling duplicate key errors.** Turn code 11000 into a 409 response.

---

## Quick Cheat Sheet

```js
import { MongoClient, ObjectId } from "mongodb";
const client = new MongoClient(uri, { maxPoolSize: 20 });
await client.connect();
const col = client.db("app").collection("things");

await col.insertOne({ a: 1 }); // { insertedId }
await col.insertMany([{ a: 2 }, { a: 3 }]);
await col.findOne({ _id: new ObjectId(id) });
await col
  .find({ a: { $gt: 1 } })
  .sort({ a: -1 })
  .limit(10)
  .toArray();
await col.updateOne({ a: 1 }, { $set: { b: 2 } }, { upsert: true });
await col.findOneAndUpdate(f, u, { returnDocument: "after" });
await col.deleteMany({ a: { $lt: 0 } });
await col.countDocuments(filter);
await col
  .aggregate([{ $match: {} }, { $group: { _id: "$k", n: { $sum: 1 } } }])
  .toArray();
await col.bulkWrite(ops, { ordered: false });
await col.createIndex({ k: 1 }, { unique: true });

for await (const doc of col.find()) {
  /* stream */
}

const s = client.startSession();
await s.withTransaction(async () => {
  await col.updateOne(f, u, { session: s });
});
await s.endSession();

const cs = col.watch([{ $match: { operationType: "insert" } }]);
await client.close();
```

| Error                           | Meaning               |
| ------------------------------- | --------------------- |
| code 11000                      | duplicate key         |
| code 121                        | validation failed     |
| MongoServerSelectionError       | cannot reach server   |
| TransientTransactionError label | retry the transaction |

---

## Practice Questions

**1. Why should an application create only one `MongoClient`?**

<details>
<summary>Answer</summary>

The client owns a connection pool and server monitoring. Creating one per request opens many connections, slows requests, and can exhaust server connection limits. Create one at startup, share it, and close it on shutdown.

</details>

**2. `findOne({ _id: req.params.id })` returns `null` even though the document exists. Why?**

<details>
<summary>Answer</summary>

`_id` is an `ObjectId`, but the query used a string. Convert with `new ObjectId(req.params.id)` (after checking `ObjectId.isValid`).

</details>

**3. What does `find()` return, and how do you read large results without loading everything into memory?**

<details>
<summary>Answer</summary>

It returns a `FindCursor`, a lazy handle. Iterate with `for await (const doc of cursor)` so documents are streamed in batches, rather than `toArray()` which loads them all.

</details>

**4. What does `withTransaction` do that manual transactions do not?**

<details>
<summary>Answer</summary>

It starts the transaction, runs the callback, commits, aborts on errors, and automatically retries the callback on `TransientTransactionError` and the commit on `UnknownTransactionCommitResult`. Because it may re-run the callback, the callback must be free of non-idempotent side effects.

</details>

**5. What is the most common bug inside a transaction callback?**

<details>
<summary>Answer</summary>

Forgetting to pass `{ session }` to an operation. That operation then runs outside the transaction and is not rolled back on failure.

</details>

**6. How do you detect and respond to a duplicate-key error?**

<details>
<summary>Answer</summary>

Catch the error and check `err instanceof MongoServerError && err.code === 11000`. `err.keyValue` shows the conflicting field and value (for example `{ email: "asha@x.com" }`). An API typically responds with HTTP 409.

</details>

**7. What is the difference between `countDocuments` and `estimatedDocumentCount`?**

<details>
<summary>Answer</summary>

`countDocuments(filter)` runs an actual query and is exact, supporting filters. `estimatedDocumentCount()` reads collection metadata, is fast, accepts no filter, and may be slightly off after unclean shutdowns or on sharded clusters with orphan documents.

</details>

**8. Explain `ordered: false` in `insertMany` and `bulkWrite`.**

<details>
<summary>Answer</summary>

By default operations run in order and stop at the first error. With `ordered: false` the server continues past failures, executes the rest (possibly in parallel), and reports all errors at the end in a `MongoBulkWriteError`. It is faster and suited to imports where partial success is acceptable.

</details>

**9. What are the differences between the official driver and Mongoose, and where do you find Mongoose notes?**

<details>
<summary>Answer</summary>

The driver is a thin client with no schemas; Mongoose adds schemas, validation, hooks, and populate on top of it. Use the driver for control and minimal overhead, Mongoose for structured CRUD apps. Mongoose is covered in `../Express/10-express-mongodb-and-mongoose.md`.

</details>

**10. How would you structure a Node project so database code stays testable?**

<details>
<summary>Answer</summary>

Create the client once in `db/client.js`, manage indexes in `db/indexes.js`, put queries in repository modules, business logic and transactions in services, and keep routes thin. Tests can use `mongodb-memory-server` (a replica set variant for transactions) or stub the repositories.

</details>
