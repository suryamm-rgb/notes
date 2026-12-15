# MongoDB Indexes

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Indexes Exist](#1-why-indexes-exist)
2. [How Indexes Work: The B-Tree](#2-how-indexes-work-the-b-tree)
3. [The Shop Dataset Used in These Notes](#3-the-shop-dataset-used-in-these-notes)
4. [Single-Field Indexes](#4-single-field-indexes)
5. [Reading explain() Basics](#5-reading-explain-basics)
6. [Compound Indexes and the ESR Rule](#6-compound-indexes-and-the-esr-rule)
7. [Multikey Indexes (Arrays)](#7-multikey-indexes-arrays)
8. [Text Indexes](#8-text-indexes)
9. [Geospatial Indexes (2dsphere)](#9-geospatial-indexes-2dsphere)
10. [Hashed Indexes](#10-hashed-indexes)
11. [Unique Indexes](#11-unique-indexes)
12. [Partial Indexes](#12-partial-indexes)
13. [Sparse Indexes](#13-sparse-indexes)
14. [TTL Indexes](#14-ttl-indexes)
15. [Wildcard Indexes](#15-wildcard-indexes)
16. [Collation and Indexes](#16-collation-and-indexes)
17. [Covered Queries](#17-covered-queries)
18. [Index Builds and Managing Indexes](#18-index-builds-and-managing-indexes)
19. [The Cost of Indexes](#19-the-cost-of-indexes)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. Why Indexes Exist

Imagine a book with 1,000 pages and no table of contents. To find the word "ergonomic" you would read every page. That is what MongoDB does without an index: a **collection scan** (`COLLSCAN`). It reads every document in the collection and checks it against your filter.

An **index** is a small, sorted side structure that stores the values of one or more fields together with a pointer to the full document. Looking up a value in a sorted structure is fast (logarithmic) instead of reading everything (linear).

```
Without index:  find({ sku: "KB-100" })   ->  read doc1, doc2, doc3 ... docN   (O(N))
With index:     find({ sku: "KB-100" })   ->  jump in sorted index -> 1 doc     (O(log N))
```

Rules of thumb:

- Every collection automatically has one index: the unique index on `_id`.
- Indexes speed up **reads** (filter, sort, range queries, joins via `$lookup`) but slow down **writes** and use memory and disk.
- You should create indexes for the queries your application actually runs, not for every field.

What indexes help with:

| Operation | How an index helps |
|-----------|--------------------|
| Equality filter `{ sku: "KB-100" }` | Direct lookup |
| Range filter `{ price: { $gt: 100 } }` | Scan a contiguous slice of the index |
| Sort `.sort({ price: -1 })` | Index is already sorted, so no in-memory sort |
| `$lookup` / joins | Fast lookup on the foreign field |
| Uniqueness | Rejects duplicate values |
| Covered query | Answer comes from the index alone |

---

## 2. How Indexes Work: The B-Tree

MongoDB's default index type is a **B-tree** (strictly a B+ tree variant in WiredTiger). Think of a tree where:

- Each node holds many sorted keys (not just two like a binary tree), so the tree stays very shallow.
- Leaf entries point to the record location of the document.
- Keys are stored in sorted order, so range scans just walk neighbouring leaf entries.

```
                [ 80 | 300 ]                 <- root (internal node)
               /     |      \
        [3, 25]   [80, 150]   [300, 350]     <- leaves: key -> record id
```

Consequences you should remember:

1. **Equality and range** queries on the indexed field are fast.
2. **Sorted order** is free: reading the index in order (or reverse) gives sorted output.
3. **Prefix property** (for compound indexes): the index can be used for any leading prefix of its fields.
4. **Selectivity matters**: an index on a field with only two distinct values (like a boolean) barely narrows the search.
5. The index is itself a data structure that must be updated whenever indexed fields change.

Index keys are compared using BSON type ordering, which means mixed types in one field sort by type first (numbers before strings, and so on).

---

## 3. The Shop Dataset Used in These Notes

All examples use database `shop`, with three collections. Outputs shown below were produced on MongoDB 8.3.4 using mongosh.

```js
use shop

db.users.insertMany([
  { _id: 1, name: "Asha Rao",   email: "asha@example.com",  age: 28, city: "Pune",   tags: ["vip","newsletter"], createdAt: new Date("2024-01-10"), loc: { type:"Point", coordinates:[73.85,18.52] } },
  { _id: 2, name: "Ben Carter", email: "ben@example.com",   age: 35, city: "Delhi",  tags: ["newsletter"],       createdAt: new Date("2024-02-14"), loc: { type:"Point", coordinates:[77.21,28.61] } },
  { _id: 3, name: "Chen Wei",   email: "chen@example.com",  age: 42, city: "Pune",   tags: [],                   createdAt: new Date("2024-03-01"), loc: { type:"Point", coordinates:[73.9,18.55] } },
  { _id: 4, name: "Divya Nair", email: "divya@example.com", age: 23, city: "Mumbai", tags: ["vip"],              createdAt: new Date("2024-03-22"), loc: { type:"Point", coordinates:[72.88,19.07] } },
  { _id: 5, name: "Eli Moss",   email: "eli@example.com",   age: 31, city: "Delhi",  createdAt: new Date("2024-04-05"), phone: "555-0105" }
])

db.products.insertMany([
  { _id: 1, sku: "KB-100", name: "Mechanical Keyboard", category: "electronics", price: 80,  stock: 25,  tags: ["usb","gaming"],        description: "Mechanical keyboard with blue switches" },
  { _id: 2, sku: "MS-200", name: "Wireless Mouse",      category: "electronics", price: 25,  stock: 100, tags: ["wireless"],            description: "Ergonomic wireless mouse" },
  { _id: 3, sku: "DK-300", name: "Standing Desk",       category: "furniture",   price: 350, stock: 8,   tags: ["office"],              description: "Adjustable standing desk" },
  { _id: 4, sku: "CH-400", name: "Office Chair",        category: "furniture",   price: 150, stock: 15,  tags: ["office","ergonomic"],  description: "Ergonomic office chair with lumbar support" },
  { _id: 5, sku: "MN-500", name: "4K Monitor",          category: "electronics", price: 300, stock: 12,  tags: ["usb","display"],       description: "27 inch 4K monitor" },
  { _id: 6, sku: "NB-600", name: "Notebook",            category: "stationery",  price: 3,   stock: 500, tags: [],                      description: "Ruled paper notebook" }
])

db.orders.insertMany([
  { _id: 1, userId: 1, status: "delivered", createdAt: new Date("2024-05-01"), items: [{productId:1,qty:1,price:80},{productId:2,qty:2,price:25}], total: 130 },
  { _id: 2, userId: 1, status: "shipped",   createdAt: new Date("2024-05-20"), items: [{productId:5,qty:1,price:300}], total: 300 },
  { _id: 3, userId: 2, status: "delivered", createdAt: new Date("2024-06-03"), items: [{productId:3,qty:1,price:350},{productId:4,qty:1,price:150}], total: 500 },
  { _id: 4, userId: 3, status: "pending",   createdAt: new Date("2024-06-15"), items: [{productId:6,qty:10,price:3}], total: 30 },
  { _id: 5, userId: 4, status: "cancelled", createdAt: new Date("2024-07-02"), items: [{productId:2,qty:1,price:25}], total: 25 },
  { _id: 6, userId: 2, status: "delivered", createdAt: new Date("2024-07-19"), items: [{productId:1,qty:2,price:80},{productId:6,qty:5,price:3}], total: 175 },
  { _id: 7, userId: 1, status: "delivered", createdAt: new Date("2024-08-08"), items: [{productId:4,qty:1,price:150}], total: 150 }
])
```

The dataset is tiny so the examples fit on a page. The planner behaviour (which index is picked, what is examined) is the same as with millions of documents; only the timings differ.

---

## 4. Single-Field Indexes

The simplest index is on one field. `1` means ascending, `-1` means descending.

```js
db.products.createIndex({ sku: 1 }, { unique: true })
// 'sku_1'

db.products.getIndexes()
```

Output:

```json
[
  { "v": 2, "key": { "_id": 1 }, "name": "_id_" },
  { "v": 2, "key": { "sku": 1 }, "name": "sku_1", "unique": true }
]
```

Points to know:

- The default index name is `field_direction`, for example `sku_1`. You can give your own with `{ name: "my_name" }`.
- For a **single-field** index, direction does not matter. MongoDB can walk the index backwards, so `{ price: 1 }` supports `sort({ price: -1 })` too.
- Indexes on **embedded fields** use dot notation: `db.orders.createIndex({ "items.productId": 1 })`.
- Indexing an **embedded document as a whole** (`{ loc: 1 }`) only matches exact document equality, in exact field order. Usually you index specific subfields instead.
- `createIndex` is idempotent: running it again with the same definition does nothing.

Useful commands:

```js
db.products.getIndexes()               // list indexes
db.products.dropIndex("sku_1")         // drop by name
db.products.dropIndexes()              // drop all except _id
db.products.totalIndexSize()           // bytes
db.products.stats().indexSizes         // size per index
```

---

## 5. Reading explain() Basics

`explain()` shows how MongoDB plans to run (or ran) a query. It is the main tool for verifying that an index is actually used.

```js
db.products.find({ name: "Notebook" }).explain("executionStats")
```

Three verbosity modes:

| Mode | What it does |
|------|--------------|
| `"queryPlanner"` (default) | Shows the winning plan, does NOT run the query |
| `"executionStats"` | Runs the winning plan and reports counts and timing |
| `"allPlansExecution"` | Also reports stats for rejected candidate plans |

Key plan stages:

| Stage | Meaning |
|-------|---------|
| `COLLSCAN` | Full collection scan, no usable index |
| `IXSCAN` | Index scan |
| `FETCH` | Read the full document using a pointer from the index |
| `SORT` | In-memory sort (an index did not provide the order) |
| `PROJECTION_COVERED` | Projection answered entirely from index keys |
| `PROJECTION_SIMPLE` | Projection done after fetching documents |

Key numbers in `executionStats`:

| Field | Meaning |
|-------|---------|
| `nReturned` | Documents returned |
| `totalKeysExamined` | Index entries read |
| `totalDocsExamined` | Documents read from the collection |
| `executionTimeMillis` | Total run time |

The healthy goal: `totalKeysExamined` and `totalDocsExamined` close to `nReturned`. If you examine 1,000,000 documents to return 10, the query needs a better index.

A query without a usable index:

```js
const e = db.products.find({ name: "Notebook" }).explain("executionStats")
e.queryPlanner.winningPlan.stage       // 'COLLSCAN'
e.executionStats.totalDocsExamined     // 6   (every document in the collection)
```

The same pattern on an indexed field (after `createIndex({ category: 1, price: -1 })`):

```js
const e = db.products.find({ category: "electronics" }).sort({ price: -1 }).explain("executionStats")
JSON.stringify(e.queryPlanner.winningPlan)
```

```json
{
  "stage": "FETCH",
  "inputStage": {
    "stage": "IXSCAN",
    "keyPattern": { "category": 1, "price": -1 },
    "indexName": "category_1_price_-1",
    "isMultiKey": false,
    "direction": "forward",
    "indexBounds": {
      "category": ["[\"electronics\", \"electronics\"]"],
      "price": ["[MaxKey, MinKey]"]
    }
  }
}
```

```
nReturned = 3, totalKeysExamined = 3, totalDocsExamined = 3
```

Note there is no `SORT` stage: the index delivered the documents already in descending price order. `indexBounds` shows the exact slice of the index that is scanned: only the `"electronics"` key range, with any price.

Reading plans from the inside out: the innermost stage (`IXSCAN`) runs first and feeds the stage above it (`FETCH`).

You can also force an index with `.hint("index_name")`, mainly for testing and comparisons. Avoid hardcoding hints in application code unless you have a clear reason; the query planner usually picks well.

The planner picks the winning plan by running candidate plans briefly in a "race" and caching the winner for that query shape. The plan cache is invalidated when indexes change.

---

## 6. Compound Indexes and the ESR Rule

A **compound index** has more than one field. The order of fields matters a lot.

```js
db.products.createIndex({ category: 1, price: -1 })
```

The index entries are sorted first by `category`, then by `price` (descending) within each category.

```
(electronics, 300) -> doc 5
(electronics,  80) -> doc 1
(electronics,  25) -> doc 2
(furniture,   350) -> doc 3
(furniture,   150) -> doc 4
(stationery,    3) -> doc 6
```

### 6.1 The prefix rule

A compound index supports queries on its **leading prefix**:

| Query on | Uses `{ category, price }` index? |
|----------|-----------------------------------|
| `category` | Yes (prefix) |
| `category` and `price` | Yes (full) |
| `price` only | No (not a prefix), generally falls back to COLLSCAN or another index |

Verified with a `{ city: 1, age: 1 }` index on `users`:

```js
db.users.find({ city: "Pune" }).explain().queryPlanner.winningPlan.inputStage.indexName
// 'city_1_age_1'      (prefix used)

db.users.find({ age: 30 }).explain().queryPlanner.winningPlan.stage
// 'COLLSCAN'          (age alone is not a prefix)

db.users.find({ city: "Pune", age: { $gt: 25 } }).explain("executionStats").executionStats.totalKeysExamined
// 2
```

So an index on `{ a, b, c }` also serves queries on `{ a }` and `{ a, b }`. You do not need separate indexes for those prefixes.

### 6.2 Sort direction in compound indexes

For a compound index, relative direction between fields matters when you sort by several fields. An index `{ a: 1, b: -1 }` supports `sort({ a: 1, b: -1 })` and the exact reverse `sort({ a: -1, b: 1 })`, but NOT `sort({ a: 1, b: 1 })`.

### 6.3 The ESR rule

To order the fields in a compound index, use **Equality, Sort, Range**:

1. **E - Equality** fields first (fields matched with exact values like `status: "delivered"`).
2. **S - Sort** fields next (fields in `.sort()`).
3. **R - Range** fields last (`$gt`, `$lt`, `$gte`, `$in` with many values, `$ne`, regex...).

Why this order? Equality narrows to a single contiguous block. Inside that block, entries are already sorted by the next field, so the sort is free. A range on a field in the middle would break the sort order of later fields, because the range spans many values of that field and the later field is only sorted *within* each value.

Example query: delivered orders of at least 100, newest first.

```js
db.orders.find({ status: "delivered", total: { $gte: 100 } }).sort({ createdAt: -1 })
```

Fields: equality = `status`, sort = `createdAt`, range = `total`. So the ESR index is:

```js
db.orders.createIndex({ status: 1, createdAt: -1, total: 1 }, { name: "esr_idx" })
```

Result:

```js
const e = db.orders.find({ status: "delivered", total: { $gte: 100 } })
                   .sort({ createdAt: -1 }).explain("executionStats")
// winning plan: FETCH -> IXSCAN (esr_idx), no SORT stage
// totalKeysExamined: 5, nReturned: 4
```

Compare with the wrong order (equality, range, sort):

```js
db.orders.createIndex({ status: 1, total: 1, createdAt: -1 }, { name: "ers_idx" })
db.orders.find({ status: "delivered", total: { $gte: 100 } })
         .sort({ createdAt: -1 }).hint("ers_idx").explain("executionStats")
// winning plan: FETCH -> SORT -> IXSCAN   (blocking in-memory SORT stage appears)
```

With the wrong order MongoDB must collect all range matches and sort them in memory. On large collections, an in-memory sort is limited (100 MB by default unless `allowDiskUse` is used) and costs time.

Notes on ESR:

- It is a guideline, not an absolute law. Always test with `explain("executionStats")` using your data distribution.
- Put the **most selective equality** field first when you have several equalities.
- `$in` with a small list behaves like multiple equalities; with a large list it behaves like a range.
- A sort on several fields requires index fields in the same order as the sort keys.

### 6.4 Limits

- A compound index can have up to 32 fields.
- A compound index cannot contain more than one array (multikey) field.
- Do not create `{ a }` and `{ a, b }` both; the compound already covers `{ a }`. Redundant indexes only cost writes.

---

## 7. Multikey Indexes (Arrays)

When you index a field that holds an array, MongoDB automatically creates a **multikey index**: one index entry for each array element.

```js
db.products.createIndex({ tags: 1 })

db.products.find({ tags: "usb" }).explain("executionStats")
```

Plan details:

```json
{
  "stage": "IXSCAN",
  "keyPattern": { "tags": 1 },
  "indexName": "tags_1",
  "isMultiKey": true,
  "multiKeyPaths": { "tags": ["tags"] },
  "indexBounds": { "tags": ["[\"usb\", \"usb\"]"] }
}
```

```
totalKeysExamined: 2     (keyboard and monitor both have the "usb" tag)
```

How the entries look for the dataset:

```
"display"   -> product 5
"ergonomic" -> product 4
"gaming"    -> product 1
"office"    -> product 3, product 4
"usb"       -> product 1, product 5
"wireless"  -> product 2
```

Empty arrays (the notebook with `tags: []`) get an index entry equivalent to "undefined/null", so they can still be found by `{ tags: { $size: 0 } }` style queries in some cases.

Multikey on arrays of embedded documents:

```js
db.orders.createIndex({ "items.productId": 1 })
db.orders.find({ "items.productId": 4 })      // orders containing the chair
```

Rules and gotchas:

- You cannot create a compound index where **two** indexed fields are both arrays in the same document ("parallel arrays"). One array field plus scalar fields is fine.
- Shard keys cannot be multikey.
- A multikey index is larger than a scalar one, because one document produces many entries.
- A multikey index cannot fully **cover** a query on the array field (the stored entry is one element, not the whole array).
- `$elemMatch` on arrays of subdocuments needs bounds on the same element. Multikey indexes can apply bounds on multiple fields from the same array element only when the fields share the path prefix (the planner tracks this through `multiKeyPaths`).
- Very large arrays (thousands of elements) create thousands of index entries per document and slow writes significantly. Prefer the Bucket pattern or a separate collection for unbounded arrays.

---

## 8. Text Indexes

A text index supports keyword search on strings: tokenizing, case-insensitive matching, stop-word removal, and stemming (for example "ergonomics" matches "ergonomic").

```js
db.products.createIndex({ name: "text", description: "text" })

db.products.find(
  { $text: { $search: "ergonomic" } },
  { name: 1, score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } })
```

Output:

```js
[
  { _id: 2, name: 'Wireless Mouse', score: 0.6666666666666666 },
  { _id: 4, name: 'Office Chair',   score: 0.6 }
]
```

Behaviour:

| Feature | Detail |
|---------|--------|
| One text index per collection | Put all text fields in the same index |
| Multiple words | `"ergonomic mouse"` means OR between the words |
| Phrase | `"\"office chair\""` (escaped quotes) means exact phrase |
| Negation | `"ergonomic -mouse"` excludes documents with "mouse" |
| Score | `{ $meta: "textScore" }` ranks by relevance |
| Weights | `{ weights: { name: 10, description: 1 } }` make some fields count more |
| Wildcard text | `createIndex({ "$**": "text" })` indexes all string fields |
| Language | Default `english`; set `default_language` or per-document `language` field |

Weights example:

```js
db.products.dropIndex("name_text_description_text")
db.products.createIndex(
  { name: "text", description: "text" },
  { weights: { name: 10, description: 1 }, name: "product_text" }
)
```

Limits and alternatives:

- A query can have only one `$text` expression and it cannot be combined with `$near` in the same query.
- `$text` does not do fuzzy matching or partial words ("ergo" will NOT match "ergonomic").
- For serious search (autocomplete, fuzzy, facets) use Atlas Search or a dedicated search engine; text indexes are good for simple keyword search.
- Text indexes can be large and slow to build because every token is indexed.

---

## 9. Geospatial Indexes (2dsphere)

A `2dsphere` index supports queries on an Earth-like sphere using GeoJSON. Coordinates are always `[longitude, latitude]` (longitude first).

```js
db.users.createIndex({ loc: "2dsphere" })

// users within 10 km of a point near Pune
db.users.find(
  { loc: { $near: { $geometry: { type: "Point", coordinates: [73.86, 18.52] }, $maxDistance: 10000 } } },
  { name: 1, _id: 0 }
)
```

Output (nearest first):

```js
[ { name: 'Asha Rao' }, { name: 'Chen Wei' } ]
```

Common geospatial operators:

| Operator | Purpose |
|----------|---------|
| `$near`, `$nearSphere` | Results sorted by distance (needs the index) |
| `$geoWithin` | Inside a shape (`$geometry` polygon, `$centerSphere`, `$box`) |
| `$geoIntersects` | Geometry intersects another geometry |
| `$geoNear` (aggregation) | Distance-sorted results plus the computed distance |

```js
// within 10 km using a spherical circle (radius in radians = km / 6378.1)
db.users.find(
  { loc: { $geoWithin: { $centerSphere: [[73.85, 18.52], 10 / 6378.1] } } },
  { name: 1, _id: 0 }
)
// [ { name: 'Asha Rao' }, { name: 'Chen Wei' } ]
```

Notes:

- `$near` and `$geoNear` require a geospatial index; `$geoWithin` and `$geoIntersects` do not require one but are faster with it.
- The legacy `2d` index handles flat (planar) coordinate pairs; use `2dsphere` for real map data.
- Valid values: longitude -180 to 180, latitude -90 to 90.
- A 2dsphere index can be compound: `{ category: 1, loc: "2dsphere" }` to filter and search by location together.
- Distances are in metres for GeoJSON points.

---

## 10. Hashed Indexes

A hashed index stores a hash of the field value instead of the value itself.

```js
db.users.createIndex({ email: "hashed" })
// 'email_hashed'
```

Properties:

- Supports **equality** only (`{ email: "x" }`, `$in`). It does NOT support range queries or sorts, because hashed values have no meaningful order.
- Distributes values evenly, which makes it the standard choice for a **hashed shard key** when the field is monotonically increasing (like `_id` ObjectId or timestamps), avoiding a hot shard.
- Cannot be unique and cannot be multikey.
- Floating point values are truncated to 64-bit integers before hashing, so `2.3` and `2.2` hash alike.
- Cannot be part of a compound index in older versions; recent versions allow one hashed field in a compound index.

Typical uses: hashed shard keys, equality lookups on very long strings (smaller index entries).

---

## 11. Unique Indexes

A unique index rejects a second document with the same key value.

```js
db.users.createIndex({ email: 1 }, { unique: true })

db.users.insertOne({ _id: 99, email: "asha@example.com" })
```

Error produced:

```
E11000 duplicate key error collection: shop.users index: email_1 dup key: { email: "asha@example.com" }
```

Things to know:

- `_id` always has a unique index.
- A **compound unique** index makes the *combination* unique: `{ userId: 1, productId: 1 }` allows each user to review a product once.
- A document with the field **missing** is treated as `null`. Only **one** document may omit the field in a unique index. To allow many missing values, combine unique with a **partial** index:

```js
db.users.createIndex(
  { phone: 1 },
  { unique: true, partialFilterExpression: { phone: { $exists: true } } }
)
```

- Creating a unique index on a collection that already has duplicates fails. Find them first with an aggregation `$group` and `$match: { count: { $gt: 1 } }`.
- For unique multikey indexes, uniqueness is enforced across *different documents*, not within the array of one document.
- In a sharded cluster, a unique index must include the shard key prefix.
- You can convert a regular index to unique with `collMod` (`prepareUnique` then `unique: true`) in modern versions.

---

## 12. Partial Indexes

A partial index only includes documents that match a filter. Smaller index, cheaper writes, targeted speed-up.

```js
// only index pending orders by userId
db.orders.createIndex(
  { userId: 1 },
  { partialFilterExpression: { status: "pending" } }
)
```

The index is used **only when the query filter guarantees** that results satisfy the partial filter:

```js
db.orders.find({ userId: 3, status: "pending" }).explain().queryPlanner.winningPlan.inputStage.indexName
// 'userId_1'          <- usable, query includes status: "pending"

db.orders.find({ userId: 3 }).explain().queryPlanner.winningPlan.stage
// 'COLLSCAN'          <- NOT usable, query could match non-pending docs
```

Allowed expressions in `partialFilterExpression`: equality, `$exists: true`, `$gt/$gte/$lt/$lte`, `$type`, and `$and` at the top level.

Good use cases:

- "Active" or "open" records that are a small fraction of the collection.
- Unique constraint only for a subset (for example unique `email` only where `status` is `active`).
- Replacing a sparse index with a more precise rule.

---

## 13. Sparse Indexes

A sparse index only contains entries for documents that **have** the indexed field (even if the value is `null`).

```js
db.users.createIndex({ phone: 1 }, { sparse: true })

db.users.find({ phone: { $exists: true } }).explain().queryPlanner.winningPlan.inputStage.indexName
// 'phone_1'
```

Only user 5 (Eli) has a `phone`, so the index has a single entry. This saves space when a field is rare.

Gotchas:

- A query that would need to return documents missing the field (like sorting the whole collection by `phone`) may ignore a sparse index, since the index would return incomplete results.
- Sparse + unique lets several documents omit the field while enforcing uniqueness among those that have it.
- Partial indexes are the more flexible modern replacement: `partialFilterExpression: { phone: { $exists: true } }`. MongoDB recommends partial over sparse. You cannot specify both options on the same index.

---

## 14. TTL Indexes

A TTL (time to live) index automatically deletes documents after a period. It is a single-field index on a **date** field.

```js
// delete documents 30 days after createdAt
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 60 * 60 * 24 * 30 })
```

In the shop dataset, a TTL index looks like this (10 years, kept long so the sample data is not removed):

```js
db.orders.createIndex({ createdAt: 1 }, { expireAfterSeconds: 315360000 })
db.orders.getIndexes().filter(i => i.expireAfterSeconds)
// [ { ..., name: 'createdAt_1', expireAfterSeconds: 315360000 } ]
```

Behaviours:

- A background task runs about **every 60 seconds** and removes expired documents. Deletion is not instant, so expired documents may linger briefly.
- The field must be a BSON **date** (or an array containing dates; the earliest date is used). Documents where the field is missing or not a date never expire.
- To expire at a specific moment per document, set `expireAfterSeconds: 0` and store the exact expiry time in the field (`expiresAt`).
- Change the TTL with `collMod`: `db.runCommand({ collMod: "sessions", index: { keyPattern: { createdAt: 1 }, expireAfterSeconds: 3600 } })`.
- TTL indexes must be single-field (compound TTL indexes do not expire documents).
- On replica sets, the primary deletes and the deletes replicate to secondaries.
- Not available on capped collections.

Good for: sessions, password reset tokens, caches, logs, temporary carts.

---

## 15. Wildcard Indexes

A wildcard index indexes fields whose names you do not know in advance, for example documents with free-form attributes.

```js
db.products.updateOne({ _id: 1 }, { $set: { attrs: { color: "black", weight: 900 } } })

db.products.createIndex({ "attrs.$**": 1 }, { name: "attrs_wc" })

db.products.find({ "attrs.color": "black" }).explain().queryPlanner.winningPlan.inputStage.indexName
// 'attrs_wc'
```

Variants:

```js
db.products.createIndex({ "$**": 1 })                                  // every field
db.products.createIndex({ "$**": 1 }, { wildcardProjection: { tags: 0 } })   // all except tags
db.products.createIndex({ "$**": 1 }, { wildcardProjection: { name: 1, price: 1 } }) // only these
```

Rules:

- Good for polymorphic or attribute-style documents (`attributes: { color, size, material, ... }`).
- Each wildcard index entry only indexes **one** field path of the query. Queries on several fields cannot combine bounds on multiple wildcard fields in one scan.
- It does not support compound indexing across multiple user-defined fields (some newer versions support compound wildcard indexes, but check your version).
- It is not a replacement for proper indexes on well-known query patterns. Use it when the field set is unpredictable.
- `_id` is excluded from wildcard indexes by default.

---

## 16. Collation and Indexes

**Collation** defines language-specific comparison rules: case sensitivity, accents, numeric ordering. An index with a collation can only serve queries that use the **same collation**.

```js
db.users.createIndex(
  { name: 1 },
  { collation: { locale: "en", strength: 2 }, name: "name_ci" }
)

db.users.find({ name: "asha rao" }).collation({ locale: "en", strength: 2 })
// [ 'Asha Rao' ]    <- case-insensitive match

db.users.find({ name: "asha rao" }).collation({ locale: "en", strength: 2 })
  .explain().queryPlanner.winningPlan.inputStage.indexName
// 'name_ci'
```

Collation strengths:

| Strength | Compares |
|----------|----------|
| 1 | Base letters only (ignores case and accents) |
| 2 | Base letters + accents (ignores case) |
| 3 | Default: base + accents + case |

Other options: `numericOrdering: true` (so `"10"` sorts after `"2"`), `caseFirst`, `alternate`.

Remember:

- A query without the matching collation will not use the collation index (it uses default binary comparison).
- You can set a **default collation** on a collection at creation: `db.createCollection("users", { collation: { locale: "en", strength: 2 } })`. Indexes and queries then use it automatically.
- The `_id` index always uses the simple binary collation unless the collection default is set.

---

## 17. Covered Queries

A **covered query** is answered entirely from the index: no documents are fetched. It is the fastest kind of read.

Conditions:

1. All fields in the filter are in the index.
2. All fields returned (the projection) are in the index.
3. `_id` is excluded from the projection (unless it is in the index).
4. No indexed field is an array (multikey) in the returned/filtered path.

```js
// index: { category: 1, price: -1 }
const e = db.products.find(
  { category: "electronics" },
  { _id: 0, category: 1, price: 1 }
).explain("executionStats")

JSON.stringify(e.queryPlanner.winningPlan)
```

Plan:

```json
{
  "stage": "PROJECTION_COVERED",
  "transformBy": { "_id": 0, "category": 1, "price": 1 },
  "inputStage": { "stage": "IXSCAN", "indexName": "category_1_price_-1" }
}
```

```
totalKeysExamined: 3, totalDocsExamined: 0     <- zero documents read
```

Sign of a covered query: `totalDocsExamined: 0` and no `FETCH` stage. Forgetting `_id: 0` is the most common mistake, since `_id` is returned by default and is not in the index.

Covered queries are great for dashboards, autocomplete lists, and existence checks. Design indexes to include the few extra fields that make a hot query covered, but only for the hottest queries, because wide indexes cost more.

---

## 18. Index Builds and Managing Indexes

### 18.1 How an index is built

Creating an index on a big collection takes time. Since MongoDB 4.2 a single "hybrid" build process is used: the server scans the collection, builds the index, and allows reads and writes on the collection during most of the build. Only brief locks at the start and end are taken.

```js
db.products.createIndexes([{ stock: 1 }, { price: 1 }])
// [ 'stock_1', 'price_1' ]       <- building several in one command shares one collection scan
```

Notes:

- Building multiple indexes in one `createIndexes` call is much faster than separate calls, because the data is scanned once.
- On a replica set, the index build starts on the primary and secondaries replicate it; the build commits once enough voting members are ready (`commitQuorum`, default `votingMembers`).
- You can watch progress with `db.currentOp({ "command.createIndexes": { $exists: true } })`.
- Abort a running build with `db.collection.dropIndex("name")` (or `killOp`).
- In production, create indexes during a quiet period and monitor disk space and CPU. Builds are memory-bound (`maxIndexBuildMemoryUsageMegabytes`).

### 18.2 Drop, hide, and rebuild

```js
db.products.dropIndex("stock_1")
// { nIndexesWas: 8, ok: 1 }

db.products.hideIndex("tags_1")        // planner ignores it, but it is still maintained
db.products.getIndexes().find(i => i.name == "tags_1").hidden   // true
db.products.unhideIndex("tags_1")
```

**Hiding** is the safe way to test whether an index is needed: hide it, watch performance, and if nothing breaks drop it. Unhiding is instant, unlike rebuilding a dropped index.

### 18.3 Finding unused indexes

```js
db.products.aggregate([ { $indexStats: {} }, { $project: { name: 1, "accesses.ops": 1 } } ])
```

```js
[
  { name: 'category_1_price_-1', accesses: { ops: Long('0') } },
  { name: 'attrs_wc',            accesses: { ops: Long('0') } },
  { name: 'sku_1',               accesses: { ops: Long('0') } }
]
```

`accesses.ops` is the number of times the index has been used since the server started. Indexes with zero or very low use (after weeks of real traffic) are candidates for removal.

### 18.4 Index sizes

```js
db.products.stats().indexSizes
```

```js
{
  _id_: 4096,
  sku_1: 20480,
  'category_1_price_-1': 20480,
  name_text_description_text: 20480,
  attrs_wc: 4096,
  tags_1: 20480
}
```

Sizes are in bytes. Compare total index size with available RAM: ideally the **working set** (frequently used index pages and documents) fits in memory.

### 18.5 Index properties summary

| Option | Effect |
|--------|--------|
| `unique` | Reject duplicates |
| `sparse` | Only docs that have the field |
| `partialFilterExpression` | Only docs matching a filter |
| `expireAfterSeconds` | TTL deletion |
| `collation` | Language-aware comparison |
| `name` | Custom index name |
| `hidden` | Hidden from the planner |
| `wildcardProjection` | Include/exclude paths in a wildcard index |
| `weights`, `default_language` | Text index tuning |

---

## 19. The Cost of Indexes

Indexes are not free. Every index you add has these costs:

| Cost | Explanation |
|------|-------------|
| **Write overhead** | Each insert must add an entry to every index; each delete removes entries; each update to an indexed field changes entries |
| **Storage** | Indexes take disk space (see `indexSizes`) |
| **Memory** | Index pages compete with documents for the WiredTiger cache |
| **Build time** | Large builds use CPU, disk, and I/O |
| **Planner overhead** | More candidate indexes means more plans to evaluate |

Updates that touch only non-indexed fields do not modify indexes. Updates that change an indexed field do, so frequently updated fields (counters, `lastSeen`) are poor index candidates.

Practical guidelines:

1. **Index for your queries.** Start from the actual filters, sorts, and joins.
2. **Prefer compound over many single-field indexes.** MongoDB can intersect indexes, but a purpose-built compound index usually wins.
3. **Follow ESR** to order compound fields.
4. **Remove redundant indexes** (`{ a }` when `{ a, b }` exists).
5. **Use partial indexes** for subsets, and **TTL** for expiring data.
6. **Avoid low-selectivity indexes** alone (booleans, status with few values), but they are fine as the leading equality field in a compound index.
7. **Watch `$indexStats`**, and **hide before dropping**.
8. **Keep it under ~10 indexes per collection** as a loose guide; write-heavy collections should have fewer.
9. **Check the plan** after creating an index: `COLLSCAN` and `SORT` are the red flags; `totalDocsExamined` near `nReturned` is the target.
10. **Regex** is only index-efficient when it is a case-sensitive **prefix** (`/^Mech/`). `/keyboard/` still scans the whole index.

Some queries cannot use an index well:

- `$where`, JavaScript expressions
- `$ne` and `$nin` on most values (they must examine almost everything)
- Case-insensitive regex (`/abc/i`)
- A query that returns most of the collection (a collection scan can be cheaper than index plus fetch)

Putting the whole workflow together for the shop: "latest delivered orders for a user".

```js
db.orders.find({ userId: 1, status: "delivered" }).sort({ createdAt: -1 }).limit(10)
// E: userId, status    S: createdAt    R: none
db.orders.createIndex({ userId: 1, status: 1, createdAt: -1 })
```

This single index handles the filter and the sort and stops after 10 index entries thanks to `limit`.

---

## Quick Cheat Sheet

```js
// Create / inspect / drop
db.c.createIndex({ f: 1 })                       // ascending single field
db.c.createIndex({ a: 1, b: -1 })                // compound
db.c.createIndexes([{ a: 1 }, { b: 1 }])         // several at once (one scan)
db.c.getIndexes()
db.c.dropIndex("a_1")
db.c.hideIndex("a_1"); db.c.unhideIndex("a_1")

// Types
{ tags: 1 }                  // multikey (automatic on arrays)
{ name: "text" }             // text, query with $text
{ loc: "2dsphere" }          // geo, [lng, lat]
{ email: "hashed" }          // equality only, hashed shard keys
{ "$**": 1 }                 // wildcard

// Options
{ unique: true }  { sparse: true }  { partialFilterExpression: {...} }
{ expireAfterSeconds: N }   { collation: { locale: "en", strength: 2 } }

// Analyse
db.c.find(q).explain("executionStats")           // look at stage, keys, docs
db.c.aggregate([{ $indexStats: {} }])            // usage
db.c.stats().indexSizes                          // sizes
```

| Concept | One-line memory |
|---------|-----------------|
| Default index | B-tree, always on `_id` |
| ESR | Equality, Sort, Range |
| Prefix rule | `{a,b,c}` serves `a`, `a,b`, `a,b,c` |
| Covered query | All filter + projection fields in the index, `_id: 0`, `totalDocsExamined: 0` |
| Multikey | One entry per array element; max one array field per compound index |
| Partial | Query must include the filter to use it |
| Sparse | Only docs with the field; prefer partial |
| TTL | Date field, deletes ~every 60 s |
| Hashed | Equality only; shard key |
| Collation | Query collation must match index collation |
| COLLSCAN / SORT | Red flags in `explain` |

---

## Practice Questions

**1.** What does a `COLLSCAN` stage mean, and how can you fix it?

<details>
<summary>Answer</summary>

It means MongoDB read every document in the collection because no suitable index existed for the filter. Fix it by creating an index on the filtered fields (matching the query shape, using ESR for compound indexes) and re-running `explain("executionStats")` to confirm an `IXSCAN` replaces it.
</details>

**2.** You have the index `{ category: 1, price: -1 }`. Which of these queries can use it efficiently: (a) `{ category: "electronics" }`, (b) `{ price: { $gt: 100 } }`, (c) `{ category: "furniture", price: { $lt: 200 } }`?

<details>
<summary>Answer</summary>

(a) and (c). (a) uses the index prefix `category`; (c) uses both fields. (b) filters on `price` alone, which is not a prefix of the index, so it cannot use it efficiently (we observed COLLSCAN for the equivalent `age` query on `{ city, age }`).
</details>

**3.** State the ESR rule and give the best compound index for `find({ status: "delivered", total: { $gte: 100 } }).sort({ createdAt: -1 })`.

<details>
<summary>Answer</summary>

ESR means order index fields as Equality, Sort, Range. Equality = `status`, Sort = `createdAt`, Range = `total`, so the index is `{ status: 1, createdAt: -1, total: 1 }`. The wrong order `{ status, total, createdAt }` produced an in-memory `SORT` stage in our test.
</details>

**4.** What is a multikey index and what is its main restriction in a compound index?

<details>
<summary>Answer</summary>

A multikey index is created automatically when an indexed field contains an array; MongoDB adds one index entry for each array element. A compound index cannot include more than one array field from the same document (no "parallel arrays").
</details>

**5.** How do you make a query covered, and how can you verify it?

<details>
<summary>Answer</summary>

Ensure every filter field and every projected field is in the same index, exclude `_id` (`_id: 0`) unless it is indexed, and avoid indexed array fields. Verify with `explain("executionStats")`: the plan shows `PROJECTION_COVERED` with no `FETCH` stage and `totalDocsExamined` equals `0`.
</details>

**6.** Why does `db.orders.find({ userId: 3 })` do a COLLSCAN when a partial index `{ userId: 1 }` with filter `status: "pending"` exists?

<details>
<summary>Answer</summary>

A partial index only contains documents matching its filter. The query does not guarantee `status: "pending"`, so using the index could miss matching documents. The planner therefore ignores it. Adding `status: "pending"` to the query makes the index usable.
</details>

**7.** Two users are inserted without a `phone` field and you have a unique index on `phone`. What happens, and how do you fix it?

<details>
<summary>Answer</summary>

Missing fields are indexed as `null`, so the second insert fails with a duplicate key error on `null`. Fix by making the index partial: `createIndex({ phone: 1 }, { unique: true, partialFilterExpression: { phone: { $exists: true } } })` (or sparse + unique).
</details>

**8.** How does a TTL index work, and what are two important limitations?

<details>
<summary>Answer</summary>

It is a single-field index on a date field with `expireAfterSeconds`. A background task about every 60 seconds deletes documents whose date plus the TTL has passed. Limitations: deletion is not immediate, the field must be a date (otherwise the document never expires), and compound indexes or capped collections do not support TTL expiry.
</details>

**9.** When would you pick a hashed index, and what can it not do?

<details>
<summary>Answer</summary>

Use a hashed index for equality lookups and especially as a hashed shard key to spread monotonically increasing values evenly across shards. It cannot support range queries or sorting, cannot be unique, and cannot be multikey.
</details>

**10.** You suspect an index is unused. How do you check safely and remove it?

<details>
<summary>Answer</summary>

Check `db.c.aggregate([{ $indexStats: {} }])` for low `accesses.ops` over a representative period. Then `hideIndex("name")` so the planner ignores it while it is still maintained, monitor for regressions, and if none appear `dropIndex("name")`. If problems show up, `unhideIndex` restores it instantly.
</details>
