# MongoDB CRUD Operations

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [CRUD at a Glance](#1-crud-at-a-glance)
2. [Create with insertOne](#2-create-with-insertone)
3. [Create with insertMany](#3-create-with-insertmany)
4. [Reading with find](#4-reading-with-find)
5. [Reading with findOne](#5-reading-with-findone)
6. [Updating with updateOne](#6-updating-with-updateone)
7. [Updating with updateMany](#7-updating-with-updatemany)
8. [Replacing with replaceOne](#8-replacing-with-replaceone)
9. [Deleting with deleteOne and deleteMany](#9-deleting-with-deleteone-and-deletemany)
10. [Upsert](#10-upsert)
11. [findOneAndUpdate and Friends](#11-findoneandupdate-and-friends)
12. [bulkWrite](#12-bulkwrite)
13. [Return Values Summary](#13-return-values-summary)
14. [Write Concern Basics](#14-write-concern-basics)
15. [Atomicity and Idempotency](#15-atomicity-and-idempotency)
16. [Common Errors](#16-common-errors)
17. [Common Mistakes](#17-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

> Every output below was produced on a real `mongod` 8.3.4 with the `shop` sample dataset (users, products, orders) from the introduction note. Generated `ObjectId` values will differ on your machine.

---

## 1. CRUD at a Glance

CRUD stands for **Create, Read, Update, Delete**. In the shell, each is a method on a collection (`db.<collection>.<method>()`).

| Operation | Methods | SQL equivalent |
|---|---|---|
| Create | `insertOne`, `insertMany` | `INSERT` |
| Read | `find`, `findOne` | `SELECT` |
| Update | `updateOne`, `updateMany`, `replaceOne` | `UPDATE` |
| Delete | `deleteOne`, `deleteMany` | `DELETE` |
| Atomic read and write | `findOneAndUpdate`, `findOneAndReplace`, `findOneAndDelete` | `UPDATE ... RETURNING` |
| Batch of mixed writes | `bulkWrite` | multiple statements in one round trip |

All write operations on a **single document** are atomic. If an update changes three fields in one document, other readers see either none or all of the changes.

The `shop` data is reset by running `seed.js` (see the introduction note). Each section below assumes a fresh reset unless stated.

---

## 2. Create with insertOne

### Basic form

```js
db.reviews.insertOne({ productId: 101, stars: 5, text: "great" })
// { acknowledged: true, insertedId: ObjectId('6b210ab92a6f7acf0cc85ca7') }
```

- The `reviews` collection did not exist; it was created automatically.
- No `_id` was given, so the driver generated an `ObjectId` and returned it as `insertedId`.

### Supplying your own `_id`

```js
db.users.insertOne({ _id: 6, name: "Kiran", age: 25, city: "Goa" })
// { acknowledged: true, insertedId: 6 }
```

Any non-array value is allowed as `_id`: numbers, strings, UUIDs, even embedded documents. Pick your own `_id` only when you have a natural unique key (an order number, an email, a SKU).

### Duplicate `_id`

```js
db.users.insertOne({ _id: 6, name: "Dup" })
// MongoServerError: E11000 duplicate key error collection: shop.users index: _id_ dup key: { _id: 6 }
```

In a script you can catch it:

```js
try {
  db.users.insertOne({ _id: 6, name: "Dup" })
} catch (e) {
  print(e.name, e.code)       // MongoServerError 11000
}
```

Error code **11000** is the duplicate key error. It is the same for any unique index violation, not just `_id`.

### Options

| Option | Meaning |
|---|---|
| `writeConcern` | Acknowledgement level (see section 14) |
| `bypassDocumentValidation` | Skip schema validation (needs privilege) |

---

## 3. Create with insertMany

### Basic form

```js
db.users.insertMany([
  { _id: 7, name: "Lena", age: 29 },
  { _id: 8, name: "Omar", age: 51 }
])
// { acknowledged: true, insertedIds: { '0': 7, '1': 8 } }
```

`insertedIds` maps the array position to the `_id` of each inserted document. One command is sent to the server, so it is much faster than many `insertOne` calls.

### Ordered inserts (default)

By default the server inserts in order and **stops at the first error**. Documents before the failure remain; documents after it are never attempted.

```js
db.users.insertMany([{ _id: 20, n: 1 }, { _id: 6, n: 2 }, { _id: 21, n: 3 }])
// MongoBulkWriteError: E11000 duplicate key error ... dup key: { _id: 6 }
```

Checking afterwards:

```js
db.users.countDocuments({ _id: { $in: [20, 21] } })
// 1        <- only _id 20 was inserted; 21 was skipped
```

### Unordered inserts

With `{ ordered: false }` the server attempts every document and reports all errors at the end.

```js
try {
  db.users.insertMany(
    [{ _id: 30, n: 1 }, { _id: 6, n: 2 }, { _id: 31, n: 3 }],
    { ordered: false }
  )
} catch (e) {
  print(e.result.insertedCount, e.writeErrors.length)   // 2  1
}
```

Both good documents went in; the duplicate failed. Use `ordered: false` for bulk loads where failures are independent. It can also run faster because the server may process the batch in parallel.

### Batch size

Drivers split very large arrays into batches automatically (the server accepts up to 100,000 operations per batch, subject to the 48 MB message size). You can pass millions of documents; the driver handles the splitting, but memory grows with the array. For huge loads, insert in chunks of a few thousand.

---

## 4. Reading with find

### Syntax

```js
db.collection.find(filter, projection, options)
```

- `filter`: which documents (the query; `{}` matches all).
- `projection`: which fields to return.
- Returns a **cursor**, not an array.

### All documents (first batch)

```js
db.users.find({}, { name: 1 }).limit(3).toArray()
// [ { _id: 1, name: 'Asha' }, { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Meera' } ]
```

### Equality and conditions

```js
db.products.find(
  { category: "electronics", price: { $lt: 30000 } },
  { name: 1, price: 1, _id: 0 }
).toArray()
// [ { name: 'Phone', price: 20000 } ]
```

Listing several fields in the filter means **AND**. The query operators ($gt, $in, $or, ...) are covered in the query operators note.

### The cursor

```js
db.users.find().constructor.name
// 'Cursor'
```

In the interactive shell, a cursor prints its first 20 documents; type `it` for more. In scripts, convert with `.toArray()` or loop (`forEach`, `hasNext/next`). Cursors are explained in detail in the query operators note.

### Sort, limit, skip

```js
db.products.find({}, { name: 1, _id: 0 }).sort({ price: -1 }).limit(2).toArray()
// [ { name: 'Laptop' }, { name: 'Phone' } ]
```

`1` ascending, `-1` descending.

### Find by `_id`

```js
db.users.find({ _id: 3 })
```

This is the fastest possible lookup: it uses the automatic `_id` index.

```js
db.products.find({ _id: 101 }).explain().queryPlanner.winningPlan.stage
// 'EXPRESS_IXSCAN'
```

---

## 5. Reading with findOne

`findOne` returns **one document** (the first match in natural order, or in your sort order) or `null`.

```js
db.users.findOne({ name: "Asha" })
// { _id: 1, name: 'Asha', email: 'asha@example.com', age: 28, city: 'Pune',
//   tags: [ 'vip', 'early' ], active: true, address: { city: 'Pune', zip: '411001' } }

db.users.findOne({ name: "Nobody" })
// null
```

Always handle `null` in application code:

```js
const u = db.users.findOne({ email: "x@y.com" })
if (!u) { print("not found") }
```

### With projection

```js
db.users.findOne({ _id: 1 }, { name: 1, email: 1, _id: 0 })
// { name: 'Asha', email: 'asha@example.com' }
```

### `find().limit(1)` vs `findOne()`

They are nearly the same on the server. `findOne` returns the document itself; `find().limit(1)` returns a cursor.

### Getting only a count or existence

```js
db.users.countDocuments({ city: "Pune" })           // 2
db.users.estimatedDocumentCount()                   // 5 (fast, uses metadata, no filter)
db.users.findOne({ _id: 1 }, { _id: 1 }) !== null   // existence check
```

---

## 6. Updating with updateOne

### Syntax

```js
db.collection.updateOne(filter, update, options)
```

- `filter` selects documents; **only the first match** is updated.
- `update` must use **update operators** like `$set`, `$inc` (or be an aggregation pipeline array).

### Example

```js
db.users.updateOne({ name: "Asha" }, { $set: { age: 29 } })
// UpdateResult {
//   acknowledged: true, insertedId: null,
//   matchedCount: 1, modifiedCount: 1, upsertedCount: 0
// }
```

### matchedCount vs modifiedCount

| Situation | matchedCount | modifiedCount |
|---|---|---|
| Filter matched, value changed | 1 | 1 |
| Filter matched, value was already the same | 1 | **0** |
| Filter matched nothing | 0 | 0 |

Real runs:

```js
db.users.updateOne({ name: "Nobody" }, { $set: { age: 1 } })
// matchedCount: 0, modifiedCount: 0

db.users.updateOne({ name: "Asha" }, { $set: { age: 29 } })   // value already 29
// matchedCount: 1, modifiedCount: 0
```

Not matching is **not an error**. Always inspect `matchedCount` when it matters.

### An update document without operators is an error

```js
db.users.updateOne({ _id: 99 }, { x: 1 })
// Update document requires atomic operators
```

This protects you from accidentally replacing a whole document. To replace, use `replaceOne`.

### Choosing the filter

Use a unique field (usually `_id`) in the filter so you update exactly the document you mean. A non-unique filter such as `{ city: "Pune" }` updates only the first match in natural order, which is rarely what you want.

The update operators (`$set`, `$inc`, `$push`, ...) have their own note.

---

## 7. Updating with updateMany

Same arguments, but **every** match is updated.

```js
db.products.updateMany({ category: "furniture" }, { $inc: { stock: 10 } })
// matchedCount: 2, modifiedCount: 2, upsertedCount: 0
```

### Updating all documents

```js
db.users.updateMany({}, { $set: { verified: false } })
```

An empty filter `{}` matches everything. Double-check before running it in production.

### Is `updateMany` atomic?

Each **document** update is atomic, but the multi-document operation as a whole is not isolated: concurrent readers can see some documents updated and others not, and a failure halfway leaves partial changes. Use a transaction when you need all-or-nothing across documents.

### Safe pattern: count first

```js
db.users.countDocuments({ active: false })     // see what you are about to touch
db.users.updateMany({ active: false }, { $set: { archived: true } })
```

---

## 8. Replacing with replaceOne

`replaceOne` swaps the **entire document** (except `_id`) with a new one.

```js
db.users.replaceOne(
  { _id: 4 },
  { name: "John", email: "john@new.com", age: 20 }
)
// matchedCount: 1, modifiedCount: 1

db.users.findOne({ _id: 4 })
// { _id: 4, name: 'John', email: 'john@new.com', age: 20 }
```

Notice that `city`, `tags` and `active` are **gone**. Everything not in the replacement is removed.

### update vs replace

| `updateOne` + `$set` | `replaceOne` |
|---|---|
| Changes only the named fields | Replaces everything except `_id` |
| Uses update operators | Replacement must have **no** operators |
| Safer for partial changes | Useful when you rebuild the whole document |

```js
db.users.replaceOne({ _id: 99 }, { $set: { x: 1 } })
// Replacement document must not contain atomic operators
```

`_id` cannot change. If the replacement contains a different `_id`, the operation fails.

---

## 9. Deleting with deleteOne and deleteMany

### deleteOne

Deletes the **first** matching document.

```js
db.users.deleteOne({ name: "Newbie2" })
// DeleteResult { acknowledged: true, deletedCount: 1 }
```

### deleteMany

Deletes **all** matches.

```js
db.users.deleteMany({ _id: { $in: [6, 7, 8, 20, 21, 30, 31] } })
// DeleteResult { acknowledged: true, deletedCount: 6 }

db.users.deleteMany({ age: 999 })
// DeleteResult { acknowledged: true, deletedCount: 0 }
```

No match gives `deletedCount: 0`, not an error.

### Delete everything

```js
db.logs.deleteMany({})     // removes all documents, keeps the collection and its indexes
db.logs.drop()             // removes the collection and its indexes (returns true)
```

`drop()` is much faster for removing everything, but it also removes indexes and validation rules.

### Deleting safely

1. Run the same filter with `find` or `countDocuments` first.
2. Prefer deleting by `_id`.
3. Consider a **soft delete** (`{ $set: { deletedAt: new Date() } }`) when you may need the data back.
4. Make backups before bulk deletions.

---

## 10. Upsert

An **upsert** means "update if it exists, insert if it does not". Enable it with `{ upsert: true }` on `updateOne`, `updateMany`, `replaceOne` or `findOneAndUpdate`.

### When nothing matches: insert

```js
db.users.updateOne(
  { email: "new@example.com" },
  { $set: { name: "Newbie" }, $setOnInsert: { joined: "2026" } },
  { upsert: true }
)
// matchedCount: 0, modifiedCount: 0, upsertedCount: 1,
// insertedId: ObjectId('6b210ab9e7074751d0cb7aa7')
```

The new document is built from the **equality conditions in the filter** plus the update operators:

```js
{ _id: ObjectId('6b21...'), email: "new@example.com", name: "Newbie", joined: "2026" }
```

### When something matches: normal update

```js
db.users.updateOne(
  { email: "new@example.com" },
  { $set: { name: "Newbie2" } },
  { upsert: true }
)
// matchedCount: 1, modifiedCount: 1, upsertedCount: 0, insertedId: null
```

### `$setOnInsert`

Fields that should be written **only when a document is inserted** (like a creation timestamp) go in `$setOnInsert`. On a normal update they are ignored.

### Upsert and uniqueness

Upserts are not safe against concurrent duplicates unless a **unique index** exists on the filter field. Two simultaneous upserts for the same new key might both insert. With a unique index, one of them fails with E11000 (retry it; the second attempt will match and update).

```js
db.users.createIndex({ email: 1 }, { unique: true })
```

### Typical uses

- Counters and visit trackers: `{ $inc: { n: 1 } }` with upsert.
- Idempotent sync from another system: upsert by external id.
- Settings stored by key: `updateOne({ _id: "theme" }, { $set: { v: "dark" } }, { upsert: true })`.

---

## 11. findOneAndUpdate and Friends

`updateOne` tells you how many documents changed but not **what the document looked like**. The `findOneAnd*` methods find one document, modify it **atomically**, and return it.

| Method | Action |
|---|---|
| `findOneAndUpdate(filter, update, options)` | Update and return |
| `findOneAndReplace(filter, replacement, options)` | Replace and return |
| `findOneAndDelete(filter, options)` | Delete and return |

### Before or after?

By default the **original** (before) document is returned.

```js
db.products.findOneAndUpdate({ _id: 101 }, { $inc: { stock: -2 } })
// { _id: 101, name: 'Laptop', price: 55000, category: 'electronics',
//   stock: 11, tags: [...], ratings: [...] }
// (the returned stock is the value before this decrement)
```

Use `returnDocument: "after"` to get the updated version, and `projection` to limit fields:

```js
db.products.findOneAndUpdate(
  { _id: 101 },
  { $inc: { stock: -2 } },
  { returnDocument: "after", projection: { name: 1, stock: 1 } }
)
// { _id: 101, name: 'Laptop', stock: 7 }
```

### With sort: pick which document

```js
db.products.findOneAndUpdate(
  { category: "electronics" },
  { $set: { featured: true } },
  { sort: { price: 1 }, projection: { name: 1 } }
)
// { _id: 102, name: 'Phone' }      <- the cheapest electronics item was updated
```

`sort` decides which document is chosen when several match. That is how queues work: "claim the oldest pending job".

### findOneAndReplace

```js
db.products.findOneAndReplace(
  { _id: 105 },
  { name: "Notebook A5", price: 150, category: "stationery", stock: 250 },
  { returnDocument: "after" }
)
// { _id: 105, name: 'Notebook A5', price: 150, category: 'stationery', stock: 250 }
```

### findOneAndDelete

```js
db.products.findOneAndDelete({ _id: 104 })
// { _id: 104, name: 'Chair', price: 3200, category: 'furniture', stock: 0,
//   tags: [ 'office' ], ratings: [] }

db.products.findOneAndDelete({ _id: 9999 })
// null
```

It returns the deleted document, or `null` when nothing matched.

### Auto-increment counter with upsert

```js
db.counters.findOneAndUpdate(
  { _id: "orderSeq" },
  { $inc: { seq: 1 } },
  { upsert: true, returnDocument: "after" }
)
// { _id: 'orderSeq', seq: 1 }

// run again
// { _id: 'orderSeq', seq: 2 }
```

This is the classic safe way to produce sequential numbers. The read and the increment happen as a single atomic step, so two clients never receive the same value.

### Job queue pattern

```js
db.jobs.findOneAndUpdate(
  { status: "pending" },
  { $set: { status: "running", startedAt: new Date() } },
  { sort: { createdAt: 1 }, returnDocument: "after" }
)
```

### Why not `find` then `update`?

Between the two calls another client could change the document (a race condition). `findOneAndUpdate` does both in one atomic operation.

---

## 12. bulkWrite

`bulkWrite` sends a **list of mixed write operations** in one round trip.

```js
db.products.bulkWrite([
  { insertOne:  { document: { _id: 106, name: "Pen", price: 10, category: "stationery", stock: 1000 } } },
  { updateOne:  { filter: { _id: 101 }, update: { $inc: { stock: -1 } } } },
  { updateMany: { filter: { category: "stationery" }, update: { $set: { taxed: true } } } },
  { replaceOne: { filter: { _id: 104 }, replacement: { name: "Chair", price: 3500, category: "furniture", stock: 3 } } },
  { deleteOne:  { filter: { _id: 106 } } }
])
// BulkWriteResult {
//   acknowledged: true,
//   insertedCount: 1, insertedIds: { '0': 106 },
//   matchedCount: 4, modifiedCount: 4,
//   deletedCount: 1,
//   upsertedCount: 0, upsertedIds: {}
// }
```

### Supported operation types

`insertOne`, `updateOne`, `updateMany`, `replaceOne`, `deleteOne`, `deleteMany`. Each can use options such as `upsert: true`, `arrayFilters`, `collation`, `hint`.

### Ordered vs unordered

| Option | Behaviour |
|---|---|
| `ordered: true` (default) | Run in sequence; stop at the first error |
| `ordered: false` | Run all (possibly in parallel); report all errors; faster |

```js
db.products.bulkWrite(ops, { ordered: false })
```

Operations that depend on each other (insert then update that same document) need `ordered: true`.

### Upsert inside bulkWrite

```js
db.products.bulkWrite([
  { updateOne: { filter: { _id: 200 }, update: { $set: { name: "Mug" } }, upsert: true } }
])
```

### When to use it

- Importing or syncing many records with a mix of inserts and updates.
- Applying hundreds of small updates (one per record) without one round trip each.

It is **not** a transaction. Operations that succeeded before an error stay applied.

---

## 13. Return Values Summary

| Method | Returns |
|---|---|
| `insertOne` | `{ acknowledged, insertedId }` |
| `insertMany` | `{ acknowledged, insertedIds }` |
| `find` | Cursor |
| `findOne` | Document or `null` |
| `updateOne` / `updateMany` / `replaceOne` | `{ acknowledged, matchedCount, modifiedCount, upsertedCount, insertedId }` (`insertedId` is the upserted `_id` or `null`) |
| `deleteOne` / `deleteMany` | `{ acknowledged, deletedCount }` |
| `findOneAndUpdate` / `Replace` / `Delete` | Document (before by default, after with `returnDocument: "after"`) or `null` |
| `bulkWrite` | `{ insertedCount, matchedCount, modifiedCount, deletedCount, upsertedCount, upsertedIds, insertedIds }` |
| `countDocuments` | A number |
| `distinct` | An array |

Always check these in application code; they are how you detect "nothing happened".

---

## 14. Write Concern Basics

**Write concern** states how many nodes must acknowledge a write before the server reports success.

| Field | Meaning |
|---|---|
| `w: 1` | The primary acknowledged (default for standalone) |
| `w: "majority"` | A majority of replica set members have it (the default since MongoDB 5.0 for most deployments) |
| `w: 0` | Do not wait for any acknowledgement (fire and forget) |
| `w: <n>` | n members must acknowledge |
| `j: true` | The write is recorded in the on-disk journal |
| `wtimeout` / `wtimeoutMS` | Max milliseconds to wait for acknowledgement |

### Examples

```js
db.users.insertOne({ _id: 99, name: "W" }, { writeConcern: { w: "majority", wtimeout: 5000 } })
// { acknowledged: true, insertedId: 99 }

db.users.insertOne({ _id: 98, name: "W0" }, { writeConcern: { w: 0 } })
// { acknowledged: false, insertedId: 98 }

db.users.updateOne({ _id: 99 }, { $set: { a: 1 } }, { writeConcern: { w: 1, j: true } })
// { acknowledged: true, matchedCount: 1, modifiedCount: 1, ... }
```

With `w: 0` the result says `acknowledged: false`: the shell cannot tell whether the write really succeeded. Avoid it for data that matters.

### Trade-offs

| Stronger concern (`majority`, `j: true`) | Weaker concern (`w: 1`, `w: 0`) |
|---|---|
| Survives failover and crashes | Faster |
| Higher latency | A write can be rolled back after a primary failover |

### Setting a default

In the connection string: `mongodb://.../?w=majority`. Per collection or per database via options in your driver.

Write concern is closely related to read concern and read preference; the replication note covers them fully.

---

## 15. Atomicity and Idempotency

### What is atomic

- Any operation on **one document**, including its nested fields and arrays, is atomic.
- `findOneAnd*` operations are atomic read-modify-write.
- Multi-document operations (`updateMany`, `insertMany`, `bulkWrite`) are **not** atomic as a group; use a transaction when you need that.

### Prefer operators over read-modify-write

Wrong (race condition):

```js
const p = db.products.findOne({ _id: 101 })
db.products.updateOne({ _id: 101 }, { $set: { stock: p.stock - 1 } })
```

Right:

```js
db.products.updateOne({ _id: 101, stock: { $gt: 0 } }, { $inc: { stock: -1 } })
```

The second version decrements in one atomic step and refuses to go below zero, because the filter itself checks `stock > 0`. Check `matchedCount === 0` to know the stock ran out.

### Idempotent writes

An operation is idempotent if repeating it gives the same result. Retrying after a network error is only safe for idempotent writes.

| Operation | Idempotent? |
|---|---|
| `$set: { status: "paid" }` | Yes |
| `$inc: { stock: -1 }` | **No** (a retry decrements twice) |
| `$addToSet` | Yes |
| `$push` | No |
| `upsert` by natural key | Yes |

Drivers use `retryWrites=true` with transaction numbers so that single-statement writes retried by the driver are applied only once.

---

## 16. Common Errors

| Error | Cause and fix |
|---|---|
| `E11000 duplicate key error` | `_id` or unique index violated. Choose another key, or use an upsert. |
| `Update document requires atomic operators` | You passed a plain document to `updateOne`. Wrap with `$set` or use `replaceOne`. |
| `Replacement document must not contain atomic operators` | You used `$set` inside `replaceOne`. Use `updateOne`. |
| `Cannot apply $inc to a value of non-numeric type` | The field holds a string or other type. Fix the data. |
| `Updating the path 'x' would create a conflict` | Two operators target the same path in one update. |
| `Performing an update on the path '_id' would modify the immutable field '_id'` | `_id` cannot be changed. Insert a new document and delete the old one. |
| `Document failed validation` | The collection has validation rules that your document violates. |
| `Document is larger than the maximum size 16777216` | Over 16 MiB. Restructure or use GridFS. |

---

## 17. Common Mistakes

| Mistake | Fix |
|---|---|
| Using `update`, `remove`, `insert`, `save` (legacy methods) | Use `updateOne/Many`, `deleteOne/Many`, `insertOne/Many` |
| Forgetting `$set` and wondering why `updateOne` fails | The update document needs operators |
| Using `replaceOne` expecting a partial update | It wipes all other fields; use `$set` |
| Not checking `matchedCount` | A zero means nothing was found; handle it |
| Assuming `updateMany` is all or nothing | It is not; use a transaction |
| Reading then writing with a computed value | Use `$inc`, `$push` etc. or `findOneAndUpdate` |
| Upsert without a unique index | Concurrent upserts can create duplicates |
| `insertMany` stops at the first failure and you did not realise | Use `ordered: false` if failures are independent |
| `deleteMany({})` on the wrong collection | Test the filter with `find` first; use backups |
| Using `w: 0` for important data | Use at least `w: 1`, preferably `majority` |

---

## Quick Cheat Sheet

```js
// Create
db.c.insertOne({ ... })                          // { acknowledged, insertedId }
db.c.insertMany([{...}, {...}], { ordered: false })

// Read
db.c.find(filter, projection).sort({a: -1}).skip(n).limit(n)
db.c.findOne(filter, projection)                 // doc or null
db.c.countDocuments(filter)

// Update
db.c.updateOne(filter, { $set: { a: 1 } })       // first match
db.c.updateMany(filter, { $inc: { n: 1 } })      // all matches
db.c.replaceOne(filter, newDoc)                  // whole doc except _id
db.c.updateOne(filter, update, { upsert: true }) // insert if absent

// Delete
db.c.deleteOne(filter)
db.c.deleteMany(filter)                          // {} = all docs
db.c.drop()

// Atomic read + write
db.c.findOneAndUpdate(f, u, { returnDocument: "after", sort: {...}, upsert: true })
db.c.findOneAndReplace(f, doc, { returnDocument: "after" })
db.c.findOneAndDelete(f)

// Mixed batch
db.c.bulkWrite([{ insertOne: { document } }, { updateOne: { filter, update } }], { ordered: false })

// Write concern
{ writeConcern: { w: "majority", j: true, wtimeout: 5000 } }
```

| Result field | Meaning |
|---|---|
| matchedCount | Documents the filter matched |
| modifiedCount | Documents actually changed |
| upsertedCount / insertedId | Document inserted by upsert |
| deletedCount | Documents removed |

---

## Practice Questions

1. What does `insertOne` return, and what do you do if you need the generated `_id`?
2. What happens to the remaining documents when an ordered `insertMany` fails on the second document? How do you change that?
3. An `updateOne` returns `matchedCount: 1, modifiedCount: 0`. What does it mean?
4. Why does `db.users.updateOne({ _id: 1 }, { age: 30 })` fail and how do you fix it?
5. What is the difference between `updateOne` with `$set` and `replaceOne`?
6. What are the two key behaviours of `upsert: true`, and what does `$setOnInsert` do?
7. Which method would you use to implement a job queue where each worker claims the oldest pending job, and why?
8. How do you decrement `stock` safely so it never goes below zero?
9. What is the default document returned by `findOneAndUpdate`, and how do you change it?
10. Is `bulkWrite` a transaction? What does `ordered: false` change?

<details>
<summary>Answers</summary>

1. `{ acknowledged: true, insertedId: <value> }`. Read `insertedId` from the result (for `insertMany`, `insertedIds`).
2. The first document stays inserted, the failing one raises an error, and the rest are never attempted. Use `{ ordered: false }` to attempt all and collect errors.
3. The filter matched one document but the update did not change anything because the field already had that value.
4. The update document has no update operators (`Update document requires atomic operators`). Use `{ $set: { age: 30 } }`, or `replaceOne` if you really want to replace.
5. `$set` changes only the named fields and keeps the rest. `replaceOne` replaces the whole document except `_id`, dropping every field not in the replacement.
6. If no document matches, it inserts one built from the filter's equality fields plus the update; if one matches, it updates it normally. `$setOnInsert` sets fields only when the upsert inserts.
7. `findOneAndUpdate({ status: "pending" }, { $set: { status: "running" } }, { sort: { createdAt: 1 }, returnDocument: "after" })`. It atomically selects and claims one document so no two workers get the same job.
8. `db.products.updateOne({ _id: 101, stock: { $gt: 0 } }, { $inc: { stock: -1 } })`, and treat `matchedCount: 0` as out of stock.
9. The document as it was **before** the update. Pass `returnDocument: "after"` to get the updated version.
10. No. It is only a batch of operations in one round trip; operations already applied stay applied when a later one fails. `ordered: false` lets the server continue after errors and process operations in any order (often faster), reporting all errors at the end.

</details>
