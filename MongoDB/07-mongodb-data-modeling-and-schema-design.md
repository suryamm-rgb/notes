# MongoDB Data Modeling and Schema Design

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is Data Modeling in MongoDB](#1-what-is-data-modeling-in-mongodb)
2. [The Shop Dataset Used in These Notes](#2-the-shop-dataset-used-in-these-notes)
3. [Embedding vs Referencing](#3-embedding-vs-referencing)
4. [Relationship Types: One-to-One, One-to-Many, One-to-Squillions, Many-to-Many](#4-relationship-types-one-to-one-one-to-many-one-to-squillions-many-to-many)
5. [The 16 MB Document Limit](#5-the-16-mb-document-limit)
6. [Modeling for Your Workload](#6-modeling-for-your-workload)
7. [Design Patterns: Overview](#7-design-patterns-overview)
8. [Bucket Pattern](#8-bucket-pattern)
9. [Subset Pattern](#9-subset-pattern)
10. [Computed Pattern](#10-computed-pattern)
11. [Extended Reference Pattern](#11-extended-reference-pattern)
12. [Polymorphic Pattern](#12-polymorphic-pattern)
13. [Outlier Pattern](#13-outlier-pattern)
14. [Schema Versioning Pattern](#14-schema-versioning-pattern)
15. [Anti-Patterns to Avoid](#15-anti-patterns-to-avoid)
16. [A Complete Shop Schema Walkthrough](#16-a-complete-shop-schema-walkthrough)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. What Is Data Modeling in MongoDB

**Data modeling** is deciding how your data is organised into collections and documents, and how documents relate to each other.

In a relational database you start from the data: normalise it into tables, then write queries (joins) to put the pieces together. MongoDB flips the thinking:

> **Model your data the way your application uses it.**

MongoDB documents can hold arrays and nested documents, so data that is read together can be **stored together**. This avoids joins and lets one read return everything a screen needs.

Compare:

| Relational | MongoDB |
|------------|---------|
| Start from entities and normal forms | Start from application queries and access patterns |
| Joins combine tables at read time | Embedding combines data at write time |
| Schema is enforced by the table | Schema is flexible (and can be validated, see the schema validation note) |
| One "right" model for the data | Many valid models; the best depends on the workload |

A practical process for modeling:

1. **List the workload**: which queries and writes will run, how often, how fast must they be, how much data.
2. **Identify entities and relationships**: users, products, orders, reviews...
3. **Decide embed or reference** for each relationship (section 3).
4. **Apply patterns** to solve specific problems (sections 8 to 14).
5. **Add indexes** that support the queries.
6. **Test with realistic data** and revise. Schemas evolve; MongoDB makes this easy.

Rule of thumb: **data that is accessed together should be stored together**, unless there are reasons (size, growth, update frequency, independent access) to separate it.

---

## 2. The Shop Dataset Used in These Notes

Database `shop` with `users`, `products`, `orders`. Outputs shown below came from MongoDB 8.3.4 in mongosh.

```js
use shop

db.users.insertMany([
  { _id: 1, name: "Asha Rao",   email: "asha@example.com",  age: 28, city: "Pune",   tags: ["vip","newsletter"], createdAt: new Date("2024-01-10") },
  { _id: 2, name: "Ben Carter", email: "ben@example.com",   age: 35, city: "Delhi",  tags: ["newsletter"],       createdAt: new Date("2024-02-14") },
  { _id: 3, name: "Chen Wei",   email: "chen@example.com",  age: 42, city: "Pune",   tags: [],                   createdAt: new Date("2024-03-01") },
  { _id: 4, name: "Divya Nair", email: "divya@example.com", age: 23, city: "Mumbai", tags: ["vip"],              createdAt: new Date("2024-03-22") },
  { _id: 5, name: "Eli Moss",   email: "eli@example.com",   age: 31, city: "Delhi",  createdAt: new Date("2024-04-05"), phone: "555-0105" }
])

db.products.insertMany([
  { _id: 1, sku: "KB-100", name: "Mechanical Keyboard", category: "electronics", price: 80,  stock: 25 },
  { _id: 2, sku: "MS-200", name: "Wireless Mouse",      category: "electronics", price: 25,  stock: 100 },
  { _id: 3, sku: "DK-300", name: "Standing Desk",       category: "furniture",   price: 350, stock: 8 },
  { _id: 4, sku: "CH-400", name: "Office Chair",        category: "furniture",   price: 150, stock: 15 },
  { _id: 5, sku: "MN-500", name: "4K Monitor",          category: "electronics", price: 300, stock: 12 },
  { _id: 6, sku: "NB-600", name: "Notebook",            category: "stationery",  price: 3,   stock: 500 }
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

Notice that the dataset already makes modeling decisions:

- Order **items are embedded** in the order (they are always read with the order).
- The order **references** the user by `userId` and products by `productId` (users and products live on their own and are used elsewhere).
- The item carries a **copy of the price** at purchase time. The product price can change later but the order must keep what the customer paid.

---

## 3. Embedding vs Referencing

### 3.1 Embedding (denormalised)

Store related data **inside** the parent document.

```js
// order with embedded items: one read gets everything
db.orders.findOne({ _id: 3 }, { items: 1, total: 1, _id: 0 })
```

```js
{
  items: [
    { productId: 3, qty: 1, price: 350 },
    { productId: 4, qty: 1, price: 150 }
  ],
  total: 500
}
```

Advantages:

- **One query**, no join. Faster reads and fewer round trips.
- **Atomic updates**: all changes to one document are atomic (no transaction needed).
- Natural fit for "contains" and "has" relationships.
- Data locality: related data is stored together on disk.

Disadvantages:

- The parent document grows. Documents cannot exceed **16 MB**, and large documents waste memory when you need only part of them.
- Duplicated data if the same sub-document is embedded in many parents (updates must touch many documents).
- Hard to query the embedded data on its own across parents (needs `$unwind` or multikey indexes).

### 3.2 Referencing (normalised)

Store the related data in **another collection** and keep an id.

```js
{ _id: 1, userId: 1, status: "delivered", ... }      // order references user 1
{ _id: 1, name: "Asha Rao", ... }                    // user stored once in users
```

Fetch the related data with a second query or a `$lookup`.

Advantages:

- No duplication: a single source of truth.
- Documents stay small; unbounded growth is avoided.
- The referenced entity can be read and updated independently.
- Many-to-many relationships are easy.

Disadvantages:

- Extra queries or `$lookup` (more latency, more load).
- No atomicity across documents without a multi-document transaction.

### 3.3 How to decide

| Question | Lean towards embedding | Lean towards referencing |
|----------|------------------------|--------------------------|
| Are they read together almost every time? | Yes | No |
| Is the child meaningless without the parent? | Yes (order items) | No (a product lives on its own) |
| How many children? | Few and bounded | Many or unbounded |
| Do children change often and independently? | No | Yes |
| Is the child data shared by many parents? | No | Yes |
| Does the child need to be queried alone? | Rarely | Often |
| Need atomic updates across both? | Yes | Can use transactions |
| Document size growth | Small | Large |

Quick rules of thumb:

1. **"Contains" relationship** (order contains items): embed.
2. **Read together, written together**: embed.
3. **Large, unbounded, or shared**: reference.
4. **Different lifecycles** (product catalogue vs order history): reference, but keep a snapshot (see Extended Reference).
5. When in doubt, start with the simpler design that matches your main query, and evolve.

---

## 4. Relationship Types: One-to-One, One-to-Many, One-to-Squillions, Many-to-Many

### 4.1 One-to-One

Each A has exactly one B, for example a user and a profile or address.

Embed by default:

```js
{ _id: 1, name: "Asha Rao", profile: { bio: "Gadget fan", avatarUrl: "/a/1.png", timezone: "Asia/Kolkata" } }
```

Split into two collections only when:

- the sub-document is **large** or rarely needed (so the main document stays light),
- it has **different access control** (for example sensitive billing details),
- it is **updated very frequently** while the parent is not.

When separated, give both documents the same `_id` so the relationship needs no extra index:

```js
db.users.insertOne({ _id: 1, name: "Asha Rao" })
db.user_profiles.insertOne({ _id: 1, bio: "...", preferences: { ... } })
```

### 4.2 One-to-Few

Each A has a handful (up to dozens) of Bs, and the number is bounded: a user and their addresses, an order and its items.

Embed as an array:

```js
{ _id: 1, name: "Asha Rao",
  addresses: [ { label: "home", city: "Pune" }, { label: "work", city: "Pune" } ] }
```

### 4.3 One-to-Many

Each A has many Bs (hundreds to thousands), but not an unlimited number: a product and its reviews, a user and their orders.

Choices:

| Model | Shape | Use when |
|-------|-------|----------|
| Embed many in parent | `product: { reviews: [ ... ] }` | The list is bounded and small; always read with parent |
| Reference from the child (**parent reference**) | `review: { productId: 1, ... }` | Most common: list is large, queried independently |
| Array of child ids in parent | `product: { reviewIds: [101, 102] }` | Child ids rarely change; need ordering |

Prefer the **child holds the parent id** and add an index:

```js
db.reviews.insertMany([
  { productId: 1, userId: 1, rating: 5 },
  { productId: 1, userId: 2, rating: 4 },
  { productId: 2, userId: 1, rating: 3 }
])
db.reviews.createIndex({ productId: 1 })

db.reviews.aggregate([
  { $group: { _id: "$productId", avg: { $avg: "$rating" }, n: { $sum: 1 } } },
  { $sort: { _id: 1 } }
])
// [ { _id: 1, avg: 4.5, n: 2 }, { _id: 2, avg: 3, n: 1 } ]
```

Combine with the **Subset** and **Computed** patterns (sections 9 and 10) to show the latest reviews and average rating directly on the product page.

### 4.4 One-to-Squillions

Each A has a huge or unbounded number of Bs: a host and its log events, a sensor and its readings, a user and their clickstream. Embedding would break the 16 MB limit and make the parent huge.

Always **reference from the many side**:

```js
// log events point to their host; the host document stays tiny
{ _id: ObjectId(...), host: "web-01", ts: ISODate(...), level: "ERROR", msg: "disk full" }
db.logs.createIndex({ host: 1, ts: -1 })
```

Combine with the **Bucket** pattern (section 8) to reduce document count, and with TTL indexes to drop old data.

### 4.5 Many-to-Many

Products and categories, students and courses, users and followed users.

Options:

1. **Array of ids on one side**, when one side is much smaller (a product belongs to a few categories):

```js
{ _id: 4, name: "Office Chair", categoryIds: ["furniture", "office"] }
db.products.createIndex({ categoryIds: 1 })            // multikey
db.products.find({ categoryIds: "office" })
```

2. **Arrays of ids on both sides** for two-way navigation (needs two updates to keep in sync, use a transaction or tolerate a brief mismatch).
3. A **junction collection** when the relationship has its own data (an enrolment with a date and a grade):

```js
db.enrollments.insertOne({ studentId: 1, courseId: 10, enrolledAt: new Date(), grade: null })
db.enrollments.createIndex({ studentId: 1, courseId: 1 }, { unique: true })
```

### 4.6 Summary

| Relationship | Typical model |
|--------------|---------------|
| One-to-one | Embed (or same `_id` in separate collection) |
| One-to-few | Embed array |
| One-to-many | Child references parent (with index), or embed if bounded and small |
| One-to-squillions | Child references parent, add bucketing and TTL |
| Many-to-many | Id arrays on the smaller side, or junction collection |

---

## 5. The 16 MB Document Limit

A single BSON document can be at most **16 MiB** (`16,777,216` bytes). You can verify the server limit:

```js
db.adminCommand({ hello: 1 }).maxBsonObjectSize    // 16777216
```

Trying to grow a document beyond it fails. For example, doubling a 10 MB string in an update:

```js
db.big.insertOne({ _id: 1, a: "x".repeat(10 * 1024 * 1024) })
db.big.updateOne({ _id: 1 }, [ { $set: { a: { $concat: ["$a", "$a"] } } } ])
// Plan executor error during update :: caused by :: RCString too large.
// Requires size=20971520 < limit=16777216
```

Measure documents with:

```js
bsonsize(db.orders.findOne({ _id: 1 }))                         // 176 (bytes, in mongosh)
db.orders.aggregate([{ $project: { s: { $bsonSize: "$$ROOT" } } }])
// { _id: 1, s: 176 }, { _id: 2, s: 131 }, ...
```

Why the limit exists: it stops a single document from consuming too much RAM, network bandwidth, and being a hot spot. For large files use **GridFS** (it splits files into 255 KB chunks across two collections).

How to avoid hitting the limit:

1. Do not embed **unbounded arrays** (comments, events, logs). Reference them.
2. Use the **Bucket** pattern to cap the array size per document.
3. Use the **Subset** pattern to keep only the most recent or relevant items in the parent.
4. Store large binary data outside the database or in GridFS.
5. Watch **working set** costs: even a 1 MB document that you read often is expensive, because the full document is loaded into cache.

Practical guideline: aim for documents in the **KB range** (a few KB to maybe a few hundred KB). If a document regularly goes into MBs, revisit the design.

---

## 6. Modeling for Your Workload

There is no best schema in the abstract. Ask these questions and let them drive the design.

### 6.1 Workload table

Write down, for each operation: frequency, latency target, and read/write type.

| Operation | Frequency | Type | Design response |
|-----------|-----------|------|-----------------|
| Show product page with rating and 3 latest reviews | 10,000/min | Read | Subset + Computed in product doc |
| Create order | 200/min | Write | Embed items; snapshot prices |
| Show "my orders" list | 1,000/min | Read | Index `{ userId, createdAt }`, extended reference |
| Monthly revenue report | 1/day | Read | Aggregation or precomputed summary |
| Submit review | 50/min | Write | Insert into `reviews`, `$inc` counters on product |
| Update product price | 5/min | Write | Single doc update |

### 6.2 Read-heavy vs write-heavy

- **Read-heavy**: denormalise, embed, precompute (Computed pattern), duplicate small fields (Extended Reference). Accept extra work on writes.
- **Write-heavy**: keep documents small, avoid duplicated data (fewer updates), avoid big arrays that rewrite documents, use the Bucket pattern for ingestion.

### 6.3 Update patterns

- Fields that change **together** should live together.
- Fields that change at very different rates (a product's static description vs its live stock count) can live in different places if updates conflict.
- MongoDB rewrites the changed parts efficiently, but a large document with frequent small updates still increases cache pressure.

### 6.4 Query patterns and indexes

Model and index together. The query shape determines the index (see the indexes note): equality, sort, range. A model that forces `$lookup` on a very hot path needs an index on the join field, or should be denormalised.

```js
// "my orders, newest first" is served by one compound index
db.orders.createIndex({ userId: 1, createdAt: -1 })
```

### 6.5 Consistency requirements

Duplicated data (denormalisation) must be kept in sync, so decide how consistent it needs to be:

| Data | Needs to be exact? | Approach |
|------|--------------------|----------|
| Price in an order | Must NOT change after purchase | Snapshot at purchase (intended duplication) |
| Customer name on an order list | Eventual is fine | Extended reference, update with a job or on profile change |
| Stock count | Exact | Single document, atomic `$inc` with condition |
| Average rating | Approximate OK | Computed pattern, updated incrementally |

Atomic conditional update for stock (no transaction needed because one document):

```js
db.products.updateOne({ _id: 1, stock: { $gte: 1 } }, { $inc: { stock: -1 } })
```

### 6.6 Data size and growth

Estimate: documents per collection, average document size, growth per year. A rough model:

```
orders:  5 million per year x ~1 KB = ~5 GB per year  -> plan indexes, archive, and maybe sharding
```

### 6.7 Choosing identifiers

- `_id` can be any unique value: ObjectId (default), integer, string, UUID.
- Use natural identifiers (SKU) with a unique index rather than as `_id` when they may change.
- ObjectIds are roughly time-ordered, which makes them index-friendly for inserts.

---

## 7. Design Patterns: Overview

The following patterns come from common production problems. Each solves a specific issue with a known trade-off.

| Pattern | Problem it solves | Trade-off |
|---------|-------------------|-----------|
| Bucket | Too many small documents (time series, IoT) | Slightly more complex updates and queries |
| Subset | Large documents with rarely used data hurting the working set | Some data duplication |
| Computed | Repeated expensive calculations on read | Slightly stale or extra write work |
| Extended Reference | Frequent joins for a few fields | Duplicated fields to maintain |
| Polymorphic | Different shapes in one collection | Need a discriminator field, careful indexing |
| Outlier | A few documents far bigger than the rest | Extra logic for the exceptions |
| Schema Versioning | Evolving schemas without downtime | Application must handle several versions |

---

## 8. Bucket Pattern

**Problem**: Time series or event data such as one reading per second creates millions of tiny documents. Each has its own index entries and overhead.

**Solution**: Group many readings into **one document (a bucket)**, for example one per sensor per hour or up to N readings.

Bucket creation with upsert, capped at 3 readings per bucket:

```js
for (let i = 0; i < 5; i++) {
  db.sensor_buckets.updateOne(
    { sensor: "s1", day: "2024-08-01", count: { $lt: 3 } },        // find a bucket that is not full
    {
      $push: { readings: { t: i, v: 20 + i } },
      $inc:  { count: 1 },
      $min:  { minV: 20 + i },
      $max:  { maxV: 20 + i }
    },
    { upsert: true }                                                 // otherwise start a new bucket
  )
}
db.sensor_buckets.find({}, { _id: 0 })
```

Output (two buckets):

```js
[
  { day: '2024-08-01', sensor: 's1', count: 3, maxV: 22, minV: 20,
    readings: [ { t: 0, v: 20 }, { t: 1, v: 21 }, { t: 2, v: 22 } ] },
  { day: '2024-08-01', sensor: 's1', count: 2, maxV: 24, minV: 23,
    readings: [ { t: 3, v: 23 }, { t: 4, v: 24 } ] }
]
```

Benefits:

- Far fewer documents and index entries (5 readings became 2 documents).
- Pre-aggregated values (`count`, `minV`, `maxV`) are stored in the bucket.
- Queries for a time range touch fewer documents.

Tips:

- Bucket by **time** (hour/day) or by **count** (for example 200 readings).
- Keep a counter field, and include the bucket's start/end times for range queries and indexes.
- MongoDB also offers native **time series collections** (`db.createCollection("readings", { timeseries: { timeField: "ts", metaField: "sensor" } })`) that apply bucketing internally. Use them for pure time-series data; use the manual Bucket pattern when you need custom bucket logic.

---

## 9. Subset Pattern

**Problem**: A document holds a big array, but the application usually needs only a small part (the 3 latest reviews out of 5,000). Loading the full document wastes RAM and bandwidth, shrinking the useful working set.

**Solution**: Keep the **most-used subset** inside the main document and move the rest to another collection.

```js
// product document: only the latest 3 reviews embedded
db.products.updateOne({ _id: 1 }, { $set: { recentReviews: [] } })

// on each new review: insert into the reviews collection AND push to the subset, keeping the newest 3
db.reviews.insertOne({ productId: 1, userId: 1, rating: 5, text: "review 5", createdAt: new Date() })
db.products.updateOne({ _id: 1 }, {
  $push: { recentReviews: { $each: [ { rating: 5, text: "review 5" } ], $sort: { createdAt: -1 }, $slice: 3 } }
})
```

The `$push` with `$each`, `$sort`, and `$slice` keeps the array capped. In our test with five pushes and `$slice: 3`, only the newest three remained:

```js
{ _id: 1, productId: 1, recent: [ { r: 5, txt: 'review 5' }, { r: 4, txt: 'review 4' }, { r: 3, txt: 'review 3' } ] }
```

Good for: latest comments, top-rated reviews, last 10 orders on a customer profile, "cast of a movie" (top 10 actors).

Trade-offs: duplicate data in two places, and more write work. The reward is smaller documents and a hotter, smaller working set.

---

## 10. Computed Pattern

**Problem**: A value is computed from lots of data on every read (average rating, total sales, number of reviews), which is expensive when reads far outnumber writes.

**Solution**: **Pre-compute** and store the result, updating it incrementally on writes (or in a periodic batch).

```js
// store the building blocks, not just the average
db.products.updateOne({ _id: 1 }, { $set: { reviewCount: 0, ratingSum: 0 } })

// every new review: atomic increments
db.products.updateOne({ _id: 1 }, { $inc: { reviewCount: 1, ratingSum: 5 } })
db.products.updateOne({ _id: 1 }, { $inc: { reviewCount: 1, ratingSum: 4 } })

// average is cheap to compute from the stored sums
db.products.aggregate([
  { $match: { _id: 1 } },
  { $project: { name: 1, reviewCount: 1, avgRating: { $divide: ["$ratingSum", "$reviewCount"] } } }
])
// [ { _id: 1, name: 'Mechanical Keyboard', reviewCount: 2, avgRating: 4.5 } ]
```

Why store `ratingSum` and `reviewCount` rather than the average? Increments stay exact and atomic (`$inc`), and the average can be derived any time. Storing a rounded average would drift.

Variants:

- **Incremental update on every write** (as above): always fresh.
- **Batch job** with `$merge` (see the aggregation note): recompute a summary collection each night. Good for expensive reports.
- **On demand with caching**: compute when needed, store with a timestamp, and recompute when stale.

Use it for: counters, totals, averages, "number of followers", dashboards, leaderboards.

Trade-offs: extra write work, possible drift if updates fail midway (periodically recompute to reconcile).

---

## 11. Extended Reference Pattern

**Problem**: You reference another collection, but nearly every read needs a few fields from it (the customer's name on an order list). Doing a `$lookup` for each page view is costly.

**Solution**: Keep the reference **and copy the few frequently used fields** into the referencing document.

```js
db.orders_ext.insertOne({
  _id: 1,
  user: { _id: 1, name: "Asha Rao", city: "Pune" },   // reference (_id) + copied display fields
  total: 130
})
db.orders_ext.findOne()
// { _id: 1, user: { _id: 1, name: 'Asha Rao', city: 'Pune' }, total: 130 }
```

Rules:

- Copy only fields that are **small and stable** (name, city, SKU, product title), not big or fast-changing ones.
- Keep the real `_id` so you can still fetch the full document when needed.
- Decide how to keep copies fresh: for names that rarely change, update the copies in a batch when the source changes:

```js
db.orders_ext.updateMany({ "user._id": 1 }, { $set: { "user.name": "Asha R. Rao" } })
```

- Some copies must **never** change, such as the product price on an order (a historical snapshot). That is a deliberate use of the same idea.

Trade-off: duplicated data and more update work on the rare changes, in return for eliminating joins on the hot path.

---

## 12. Polymorphic Pattern

**Problem**: Documents in one collection are **similar but not identical**: a catalogue with books, laptops, and clothes; a feed with posts, photos, and videos; different payment methods.

**Solution**: Store them in **one collection**, with a **discriminator field** (`type`) and the type-specific fields only where they apply. Shared fields are common to all.

```js
db.catalog.insertMany([
  { type: "book",   title: "MongoDB 101", isbn: "978-1", pages: 300 },
  { type: "laptop", title: "Pro 14",      cpu: "M3",      ramGb: 16 }
])

db.catalog.find({ type: "laptop" }, { _id: 0 })
// [ { type: 'laptop', title: 'Pro 14', cpu: 'M3', ramGb: 16 } ]
```

Benefits:

- One query across all types ("search everything by title").
- No empty columns and no schema migration to add a new type.
- One set of shared indexes.

Practical notes:

- Index the discriminator plus common fields: `{ type: 1, title: 1 }`.
- Use **partial indexes** for type-specific fields: `createIndex({ isbn: 1 }, { partialFilterExpression: { type: "book" } })`.
- Use **schema validation** with `oneOf` / conditional rules so each type is validated against its own shape (see the schema validation note).
- Use **wildcard indexes** when type-specific attributes are unpredictable.
- In application code, map `type` to a class or handler.

---

## 13. Outlier Pattern

**Problem**: Most documents fit a design, but a few exceptions are extreme: a typical book has 100 buyers, a bestseller has 5 million. If you embed an array of buyers (which suits 99.9 percent of documents), the outliers break the 16 MB limit or slow everything.

**Solution**: Design for the **typical** case and flag the outliers. For outliers, move the overflow to another collection and mark the document with a flag such as `has_extras: true`.

```js
// normal book: buyers embedded
{ _id: 1, title: "A", buyers: ["u1", "u2"] }

// bestseller: first buyers embedded, overflow in another collection, flagged
{ _id: 2, title: "Bestseller", buyers: ["u1"], has_extras: true }
db.books_extra.insertOne({ bookId: 2, buyers: ["u2", "u3", "u4"] })

// only flagged documents pay the cost of the extra lookup
db.books_o.aggregate([
  { $match: { has_extras: true } },
  { $lookup: { from: "books_extra", localField: "_id", foreignField: "bookId", as: "extra" } }
])
```

The application code reads normally; when `has_extras` is true, it fetches the additional data.

Trade-off: a bit of extra code for exceptions; benefit: the common case stays fast and simple, and you avoid over-engineering for the rare giants.

---

## 14. Schema Versioning Pattern

**Problem**: The schema changes over time, but you cannot rewrite billions of documents at once or take downtime. A flexible schema means documents of different shapes can coexist.

**Solution**: Add a `schemaVersion` field to each document. Application code handles all versions, and old documents are migrated lazily (when touched) or in the background.

```js
db.users_v.insertMany([
  { _id: 1, schemaVersion: 1, name: "Asha Rao" },                     // old shape
  { _id: 2, schemaVersion: 2, firstName: "Ben", lastName: "Carter" }  // new shape
])
```

Migration in the background with an update pipeline, only touching version 1 documents:

```js
db.users_v.updateMany(
  { schemaVersion: 1 },
  [
    { $set: { firstName: { $arrayElemAt: [{ $split: ["$name", " "] }, 0] },
              lastName:  { $arrayElemAt: [{ $split: ["$name", " "] }, 1] },
              schemaVersion: 2 } },
    { $unset: "name" }
  ]
)
db.users_v.find()
// [ { _id: 1, schemaVersion: 2, firstName: 'Asha', lastName: 'Rao' },
//   { _id: 2, schemaVersion: 2, firstName: 'Ben',  lastName: 'Carter' } ]
```

Workflow:

1. Add `schemaVersion` (documents without it are treated as version 1).
2. Deploy application code that can **read both** versions and **writes the new** version.
3. Run the migration in batches during quiet times, monitoring load.
4. When no old documents remain (`countDocuments({ schemaVersion: 1 })` is `0`), remove the old-version code path.
5. Combine with schema validation: validate version 2 strictly, while allowing version 1 until the migration ends.

Benefits: zero downtime, gradual rollout, easy rollback.

---

## 15. Anti-Patterns to Avoid

| Anti-pattern | Why it hurts | Fix |
|--------------|--------------|-----|
| **Unbounded arrays** (all comments inside the post) | Hits 16 MB, slows every update | Reference from the many side, Bucket, Subset |
| **Massive arrays with updates** | Rewriting large arrays and big index maintenance | Separate collection |
| **Too many collections** (one per customer/day) | Each collection and index costs file handles and memory | One collection with a discriminating field |
| **Bloated documents** (everything in one doc) | Large working set, slow reads | Subset, split rarely used data |
| **Unnecessary indexes** | Slower writes, more memory | Audit with `$indexStats` |
| **No indexes for the real queries** | Collection scans | Design indexes with ESR |
| **Case-insensitive search by regex** | Cannot use normal indexes | Collation index, text/Atlas Search, or a normalised copy field |
| **Over-normalising like SQL** (join on every request) | Many `$lookup`s, slow | Embed, Extended Reference |
| **Over-embedding** (embedding shared, changing data) | Fan-out updates, inconsistency | Reference |
| **Separating data that is always read together** | Extra queries for no gain | Embed |
| **Arbitrary field names as keys** (`{ "2024-01-01": 5 }`) | Cannot index or query well | Array of `{ k, v }` pairs, or documents per entry |
| **Storing numbers or dates as strings** | Wrong sort order, no date operators, larger | Use proper BSON types |
| **Relying on `_id` ordering semantics** | Fragile | Store explicit timestamps |
| **Big `$lookup` chains across huge collections** | Slow and memory heavy | Pre-join, Computed pattern |
| **Using transactions to repair a poor model** | Overhead on every request | Put data that changes together into one document |
| **Hot documents** (one counter doc updated by everyone) | Write contention | Shard the counter (many docs, sum on read) |
| **Missing schema validation** on critical collections | Bad data leaks in | `$jsonSchema` validators |

A frequently seen mistake with arrays-as-maps:

```js
// bad: key names are data, cannot index or query uniformly
{ sensor: "s1", readings: { "2024-08-01": 20, "2024-08-02": 21 } }

// good: attribute pattern, one array of key/value pairs
{ sensor: "s1", readings: [ { date: ISODate("2024-08-01"), v: 20 }, { date: ISODate("2024-08-02"), v: 21 } ] }
db.sensors.createIndex({ "readings.date": 1 })
```

---

## 16. A Complete Shop Schema Walkthrough

Putting the decisions together for the shop.

**Users** (`users`): standalone entity, many orders. Embed addresses (one-to-few), reference orders from the order side.

```js
{ _id: 1, name: "Asha Rao", email: "asha@example.com",
  addresses: [ { label: "home", city: "Pune" } ],
  stats: { orderCount: 3, lifetimeValue: 580 },        // Computed
  schemaVersion: 2 }
```

**Products** (`products`): the catalogue, read-heavy. Computed rating and Subset of reviews, Polymorphic attributes.

```js
{ _id: 1, sku: "KB-100", name: "Mechanical Keyboard", category: "electronics", price: 80, stock: 25,
  attrs: { switches: "blue" },                           // polymorphic/wildcard-indexable
  reviewCount: 2, ratingSum: 9,                          // Computed
  recentReviews: [ { rating: 5, text: "Great" } ] }      // Subset
```

**Reviews** (`reviews`): one-to-many, potentially thousands per product. Parent reference and index `{ productId: 1, createdAt: -1 }`.

**Orders** (`orders`): embed items (bounded, read together), reference the user, copy a few fields (Extended Reference), snapshot prices.

```js
{ _id: 1,
  user: { _id: 1, name: "Asha Rao" },                                      // Extended Reference
  status: "delivered", createdAt: ISODate("2024-05-01"),
  items: [ { productId: 1, name: "Mechanical Keyboard", qty: 1, price: 80 } ],   // snapshot
  total: 130 }
```

Indexes that support the workload:

```js
db.orders.createIndex({ "user._id": 1, createdAt: -1 })    // my orders
db.orders.createIndex({ status: 1, createdAt: -1 })        // operations dashboard
db.products.createIndex({ category: 1, price: 1 })         // browse
db.reviews.createIndex({ productId: 1, createdAt: -1 })    // review pages
db.users.createIndex({ email: 1 }, { unique: true })
```

Checklist before finalising a model:

1. Does each main screen or API call need one (or very few) queries?
2. Are arrays bounded? What is the maximum realistic size?
3. Which data is duplicated and how does it stay in sync?
4. Which updates must be atomic, and are they within a single document?
5. Are there indexes for every frequent query, and not many more?
6. What happens at 10x data? Which collection grows fastest?
7. Is the structure documented, validated, and versioned?

---

## Quick Cheat Sheet

| Topic | Remember |
|-------|----------|
| Principle | Model for how data is **used**; data accessed together is stored together |
| Embed when | Contains/has, bounded, read together, atomic update needed |
| Reference when | Large/unbounded, shared, independent lifecycle, queried alone |
| One-to-one | Embed (separate only for size/security/frequency) |
| One-to-few | Embed array |
| One-to-many | Child holds parent id + index |
| One-to-squillions | Child holds parent id, add Bucket and TTL |
| Many-to-many | Ids array on smaller side or junction collection |
| 16 MB | `maxBsonObjectSize = 16777216`; avoid unbounded arrays; use GridFS for files |
| Bucket | Group many small events into one document with counters |
| Subset | Keep the hot few in the parent: `$push` + `$each` + `$sort` + `$slice` |
| Computed | Store sums/counts, update with `$inc` |
| Extended Reference | Reference + copy a few stable fields |
| Polymorphic | One collection + `type` discriminator |
| Outlier | Flag the few giants and overflow into another collection |
| Schema Versioning | `schemaVersion` + lazy/background migration |
| Anti-patterns | Unbounded arrays, too many collections, bloated docs, unneeded indexes, SQL-style over-normalising |

```js
// handy snippets
bsonsize(doc)                                           // size in bytes
db.adminCommand({ hello: 1 }).maxBsonObjectSize         // limit
db.c.updateOne(q, { $push: { arr: { $each: [x], $sort: { t: -1 }, $slice: 3 } } })
db.c.updateOne(q, { $inc: { count: 1, sum: v } })
db.c.updateMany({ schemaVersion: 1 }, [ { $set: { ..., schemaVersion: 2 } } ])
```

---

## Practice Questions

**1.** State the main principle of MongoDB data modeling and how it differs from relational modeling.

<details>
<summary>Answer</summary>

Model the data according to how the application uses it: data that is accessed together should be stored together (embedded). Relational modeling starts from normalised entities and uses joins at read time, while MongoDB favours denormalised documents designed around the query and update patterns, using references only where needed.
</details>

**2.** For the shop, should order items be embedded or referenced? Should the user?

<details>
<summary>Answer</summary>

Items are embedded: they are bounded, read with the order, meaningless without it, and must keep the price at purchase time. The user is referenced (by `userId`) because users exist independently and have many orders; commonly a few fields (name) are copied into the order via the Extended Reference pattern.
</details>

**3.** Which model fits a host with millions of log events: embed, or reference? Why?

<details>
<summary>Answer</summary>

Reference from the many side (each log document stores the host), indexed by `{ host: 1, ts: -1 }`. Embedding would exceed the 16 MB limit and create an enormous document. This is the one-to-squillions case; add Bucket and TTL indexes to manage volume.
</details>

**4.** What is the BSON document size limit and what happens if an update grows a document beyond it?

<details>
<summary>Answer</summary>

16 MiB (`maxBsonObjectSize` is 16777216 bytes). The write fails with an error (in our test "RCString too large. Requires size=20971520 < limit=16777216"). Large data should use references, bucketing, or GridFS.
</details>

**5.** Explain the Subset pattern and show the update that keeps only the 3 latest reviews on a product.

<details>
<summary>Answer</summary>

Keep only the most frequently used part of a large related set inside the main document and store the full set elsewhere. Update:
```js
db.products.updateOne({ _id: 1 }, {
  $push: { recentReviews: { $each: [ newReview ], $sort: { createdAt: -1 }, $slice: 3 } }
})
```
</details>

**6.** Why does the Computed pattern store `ratingSum` and `reviewCount` instead of only the average?

<details>
<summary>Answer</summary>

Both can be updated atomically and exactly with `$inc`; the average is derived as `ratingSum / reviewCount`. Storing only the average would require reading the old values and recomputing (a race) and rounding would cause drift.
</details>

**7.** When is the Extended Reference pattern appropriate, and what must you decide about the copied fields?

<details>
<summary>Answer</summary>

When a document references another but most reads need a few of its fields, causing frequent `$lookup`s. Copy only small, stable fields and keep the `_id`. Decide how copies are refreshed (batch update on change, or never if it is a deliberate historical snapshot such as an order price).
</details>

**8.** How does the Schema Versioning pattern allow changing the schema without downtime?

<details>
<summary>Answer</summary>

Each document has a `schemaVersion`. The application reads all versions and writes the newest; old documents are migrated lazily or in background batches (for example `updateMany({ schemaVersion: 1 }, [ pipeline ])`). When none remain, the old code path is removed.
</details>

**9.** Name five anti-patterns and the fix for one of them.

<details>
<summary>Answer</summary>

Unbounded arrays, too many collections, bloated documents, unnecessary indexes, SQL-style over-normalisation, storing dates/numbers as strings, using data values as field names. Fix example: replace an unbounded comments array with a `comments` collection holding `postId` (indexed), and keep only the latest few in the post (Subset).
</details>

**10.** A bestselling product has 5 million buyers but most have fewer than 100. How do you model this?

<details>
<summary>Answer</summary>

Use the Outlier pattern: design for the typical case (embed a buyers array), and for the exceptions embed only the first N, set a flag such as `has_extras: true`, and store the overflow in a separate collection. Application code follows the flag to fetch extra data only for outliers.
</details>
