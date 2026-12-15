# MongoDB Aggregation Framework

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is the Aggregation Pipeline](#1-what-is-the-aggregation-pipeline)
2. [The Shop Dataset Used in These Notes](#2-the-shop-dataset-used-in-these-notes)
3. [$match: Filtering Documents](#3-match-filtering-documents)
4. [$project, $addFields and $set: Shaping Documents](#4-project-addfields-and-set-shaping-documents)
5. [$group and Accumulators](#5-group-and-accumulators)
6. [$sort, $limit and $skip](#6-sort-limit-and-skip)
7. [$unwind: Flattening Arrays](#7-unwind-flattening-arrays)
8. [$lookup: Joining Collections](#8-lookup-joining-collections)
9. [$facet, $bucket and $count](#9-facet-bucket-and-count)
10. [$replaceRoot and $expr](#10-replaceroot-and-expr)
11. [Operators for Strings, Dates, Arrays and Conditionals](#11-operators-for-strings-dates-arrays-and-conditionals)
12. [Writing Results: $out and $merge](#12-writing-results-out-and-merge)
13. [More Useful Stages](#13-more-useful-stages)
14. [Pipeline Optimization](#14-pipeline-optimization)
15. [Real Report Examples](#15-real-report-examples)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. What Is the Aggregation Pipeline

`find()` can filter and project, but it cannot group, join, reshape, or compute totals. The **aggregation framework** can. You describe a **pipeline**: an ordered list of **stages**. Documents flow through the stages like items on a conveyor belt, and each stage transforms them and hands the result to the next stage.

```
collection -> [ $match ] -> [ $group ] -> [ $sort ] -> [ $limit ] -> result
               filter       summarise     order        top N
```

Basic syntax:

```js
db.collection.aggregate([
  { $stage1: { ... } },
  { $stage2: { ... } }
])
```

Key ideas:

- Each stage receives the documents output by the previous stage. It does not touch the original collection (except `$out`/`$merge` which write at the end).
- Stage order matters. `$match` then `$group` is not the same as `$group` then `$match`.
- Field names in expressions are referenced with a `$` prefix: `"$price"` means "the value of the field `price`". Variables use `$$`: `"$$ROOT"`, `"$$value"`.
- Most real-world analytics (totals per month, top customers, category reports) are aggregation pipelines.
- `aggregate()` returns a cursor, so use `.toArray()` in scripts.
- Each stage has a **100 MB** memory limit by default for blocking stages like `$group` and `$sort`; add `{ allowDiskUse: true }` to spill to disk (modern versions already allow disk use by default).

Compare with SQL:

| SQL | Aggregation stage |
|-----|-------------------|
| `WHERE` | `$match` |
| `SELECT` / computed columns | `$project`, `$addFields` |
| `GROUP BY` + `SUM/AVG/COUNT` | `$group` |
| `HAVING` | `$match` after `$group` |
| `ORDER BY` | `$sort` |
| `LIMIT / OFFSET` | `$limit`, `$skip` |
| `JOIN` | `$lookup` |
| `UNION ALL` | `$unionWith` |

---

## 2. The Shop Dataset Used in These Notes

Database `shop` with `users`, `products`, `orders`. All outputs below were produced on MongoDB 8.3.4 with mongosh (shown in compact form).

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
  { _id: 1, sku: "KB-100", name: "Mechanical Keyboard", category: "electronics", price: 80,  stock: 25,  tags: ["usb","gaming"] },
  { _id: 2, sku: "MS-200", name: "Wireless Mouse",      category: "electronics", price: 25,  stock: 100, tags: ["wireless"] },
  { _id: 3, sku: "DK-300", name: "Standing Desk",       category: "furniture",   price: 350, stock: 8,   tags: ["office"] },
  { _id: 4, sku: "CH-400", name: "Office Chair",        category: "furniture",   price: 150, stock: 15,  tags: ["office","ergonomic"] },
  { _id: 5, sku: "MN-500", name: "4K Monitor",          category: "electronics", price: 300, stock: 12,  tags: ["usb","display"] },
  { _id: 6, sku: "NB-600", name: "Notebook",            category: "stationery",  price: 3,   stock: 500, tags: [] }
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

---

## 3. $match: Filtering Documents

`$match` keeps only the documents that satisfy a condition. It uses the same query syntax as `find()`.

```js
db.orders.aggregate([
  { $match: { status: "delivered" } }
])
```

You can use all the usual operators:

```js
{ $match: { status: { $in: ["delivered", "shipped"] }, total: { $gte: 100 } } }
{ $match: { createdAt: { $gte: new Date("2024-06-01"), $lt: new Date("2024-07-01") } } }
{ $match: { $or: [ { city: "Pune" }, { age: { $lt: 25 } } ] } }
```

Why it matters: put `$match` **as early as possible**. Early `$match` reduces the number of documents later stages must process and lets MongoDB use an index (only a `$match` at the start of the pipeline can use an index, or a `$match` the optimizer moves there).

Limitations: `$match` cannot use aggregation expressions (like comparing two fields) directly. For that use `$expr` (see section 10). `$where` is not allowed in `$match` with `$expr`.

---

## 4. $project, $addFields and $set: Shaping Documents

### 4.1 $project

`$project` selects, renames, and computes fields. `1` includes a field; `0` excludes it. `_id` is included by default.

```js
db.orders.aggregate([
  { $match: { status: "delivered" } },
  { $project: { _id: 0, userId: 1, total: 1, year: { $year: "$createdAt" } } }
])
```

Output:

```js
[
  { userId: 1, total: 130, year: 2024 },
  { userId: 2, total: 500, year: 2024 },
  { userId: 2, total: 175, year: 2024 },
  { userId: 1, total: 150, year: 2024 }
]
```

Rules for `$project`:

- You cannot mix inclusion and exclusion (`1` and `0`) except for `_id`.
- Computed fields use expressions: `{ fullName: { $concat: ["$first", " ", "$last"] } }`.
- Renaming: `{ productName: "$name" }`.
- Embedded fields use dot notation: `{ "address.city": 1 }`.

### 4.2 $addFields and $set

`$addFields` adds new fields **while keeping all existing fields**. `$set` is an alias of `$addFields` (same behaviour, a name that matches the update operator `$set`).

```js
db.products.aggregate([
  { $addFields: { inventoryValue: { $multiply: ["$price", "$stock"] } } },
  { $project: { name: 1, inventoryValue: 1 } },
  { $limit: 3 }
])
```

```js
[
  { _id: 1, name: 'Mechanical Keyboard', inventoryValue: 2000 },
  { _id: 2, name: 'Wireless Mouse',      inventoryValue: 2500 },
  { _id: 3, name: 'Standing Desk',       inventoryValue: 2800 }
]
```

`$set` and `$unset` together, to add a price including 18% tax and remove a field:

```js
db.products.aggregate([
  { $set: { priceWithTax: { $round: [{ $multiply: ["$price", 1.18] }, 2] } } },
  { $unset: "description" },
  { $limit: 1 }
])
// { _id: 1, sku: 'KB-100', name: 'Mechanical Keyboard', category: 'electronics',
//   price: 80, stock: 25, tags: [ 'usb', 'gaming' ], priceWithTax: 94.4 }
```

When to use which:

| Stage | Use when |
|-------|----------|
| `$project` | You want a **whitelist** of fields in the output |
| `$addFields` / `$set` | You want to **keep everything** and add or overwrite a few fields |
| `$unset` | You want to **remove** a few fields |

Adding a field with an existing name overwrites it.

---

## 5. $group and Accumulators

`$group` is the heart of aggregation. It groups documents by a key (`_id`) and computes values for each group using **accumulators**.

```js
{ $group: { _id: <grouping expression>, <field>: { <accumulator>: <expression> } } }
```

Example: one row per customer, with counts and totals (ignoring cancelled orders).

```js
db.orders.aggregate([
  { $match: { status: { $ne: "cancelled" } } },
  { $group: {
      _id: "$userId",
      orders:   { $sum: 1 },
      revenue:  { $sum: "$total" },
      avg:      { $avg: "$total" },
      max:      { $max: "$total" },
      first:    { $first: "$createdAt" },
      statuses: { $addToSet: "$status" },
      ids:      { $push: "$_id" }
  } },
  { $sort: { revenue: -1 } }
])
```

Output:

```js
[
  { _id: 2, orders: 2, revenue: 675, avg: 337.5, max: 500,
    first: ISODate('2024-06-03T00:00:00.000Z'), statuses: ['delivered'], ids: [3, 6] },
  { _id: 1, orders: 3, revenue: 580, avg: 193.33333333333334, max: 300,
    first: ISODate('2024-05-01T00:00:00.000Z'), statuses: ['delivered', 'shipped'], ids: [1, 2, 7] },
  { _id: 3, orders: 1, revenue: 30, avg: 30, max: 30,
    first: ISODate('2024-06-15T00:00:00.000Z'), statuses: ['pending'], ids: [4] }
]
```

### 5.1 Accumulators

| Accumulator | Result |
|-------------|--------|
| `$sum` | Sum of values (`$sum: 1` counts documents) |
| `$avg` | Average |
| `$min`, `$max` | Smallest / largest |
| `$first`, `$last` | First/last value in the group (meaningful only after a `$sort`) |
| `$push` | Array of all values (keeps duplicates) |
| `$addToSet` | Array of unique values |
| `$count` | Count of documents (`{ $count: {} }`) |
| `$stdDevPop`, `$stdDevSamp` | Standard deviation |
| `$topN`, `$bottomN`, `$firstN`, `$lastN`, `$maxN`, `$minN` | N best items per group |
| `$mergeObjects` | Merge documents |

### 5.2 Grouping on everything and on several fields

`_id: null` groups all documents into one group (grand totals):

```js
db.orders.aggregate([{ $group: { _id: null, total: { $sum: "$total" }, n: { $count: {} } } }])
// [ { _id: null, total: 1310, n: 7 } ]
```

Group by multiple fields with a compound `_id` object:

```js
{ $group: { _id: { userId: "$userId", status: "$status" }, n: { $sum: 1 } } }
```

Group by a computed value, for example month:

```js
{ $group: { _id: { $dateToString: { format: "%Y-%m", date: "$createdAt" } }, revenue: { $sum: "$total" } } }
```

### 5.3 Group users by city

```js
db.users.aggregate([
  { $group: { _id: "$city", n: { $count: {} }, avgAge: { $avg: "$age" }, names: { $push: "$name" } } },
  { $sort: { n: -1, _id: 1 } }
])
```

```js
[
  { _id: 'Delhi',  n: 2, avgAge: 33, names: ['Ben Carter', 'Eli Moss'] },
  { _id: 'Pune',   n: 2, avgAge: 35, names: ['Asha Rao', 'Chen Wei'] },
  { _id: 'Mumbai', n: 1, avgAge: 23, names: ['Divya Nair'] }
]
```

### 5.4 Top N per group

```js
db.orders.aggregate([
  { $group: { _id: "$userId", top2: { $topN: { n: 2, sortBy: { total: -1 }, output: "$total" } } } },
  { $sort: { _id: 1 } }
])
```

```js
[
  { _id: 1, top2: [300, 150] },
  { _id: 2, top2: [500, 175] },
  { _id: 3, top2: [30] },
  { _id: 4, top2: [25] }
]
```

### 5.5 Gotchas

- Group output order is **not defined**. Always add `$sort` when order matters.
- `$push` and `$addToSet` can grow past the 16 MB document limit if a group holds a huge number of items.
- `$first` and `$last` rely on input order; place a `$sort` before the `$group`.
- `$sum` ignores non-numeric values (strings count as 0).
- The shortcut stage `{ $sortByCount: "$status" }` equals `$group` + `$sort` by count descending:

```js
db.orders.aggregate([{ $sortByCount: "$status" }])
// [ { _id:'delivered', count:4 }, { _id:'shipped', count:1 }, { _id:'pending', count:1 }, { _id:'cancelled', count:1 } ]
```

---

## 6. $sort, $limit and $skip

```js
db.products.aggregate([
  { $sort: { price: -1 } },        // most expensive first
  { $skip: 1 },                    // skip the top item
  { $limit: 2 },                   // take next two
  { $project: { _id: 0, name: 1, price: 1 } }
])
```

```js
[ { name: '4K Monitor', price: 300 }, { name: 'Office Chair', price: 150 } ]
```

Details:

- `$sort: { field: 1 }` ascending, `-1` descending. Multiple keys: `{ category: 1, price: -1 }`.
- `$sort` followed by `$limit` is optimized into a "top-k sort" which only keeps `limit` items in memory.
- `$sort` at the beginning of a pipeline (or right after a `$match` on the same index) can use an index for ordering; a `$sort` after `$group` cannot.
- For stable pagination add a tiebreaker such as `_id`: `{ $sort: { price: -1, _id: 1 } }`.
- Large `$skip` values are slow because the skipped documents are still processed. For deep pagination use range-based pagination (`$match: { _id: { $gt: lastId } }`).
- Order of `$skip` and `$limit` matters: skip first, then limit.

---

## 7. $unwind: Flattening Arrays

`$unwind` takes a document with an array field and outputs **one document per array element**. It is how you work with array data (like order items) in `$group` or `$lookup`.

```js
// order 1 has two items; $unwind creates two documents
{ _id: 1, items: [ {productId:1,qty:1}, {productId:2,qty:2} ] }
        |  $unwind: "$items"
        v
{ _id: 1, items: {productId:1,qty:1} }
{ _id: 1, items: {productId:2,qty:2} }
```

Units sold and revenue per product:

```js
db.orders.aggregate([
  { $unwind: "$items" },
  { $group: {
      _id: "$items.productId",
      unitsSold: { $sum: "$items.qty" },
      revenue:   { $sum: { $multiply: ["$items.qty", "$items.price"] } }
  } },
  { $sort: { revenue: -1 } }
])
```

```js
[
  { _id: 3, unitsSold: 1,  revenue: 350 },
  { _id: 5, unitsSold: 1,  revenue: 300 },
  { _id: 4, unitsSold: 2,  revenue: 300 },
  { _id: 1, unitsSold: 3,  revenue: 240 },
  { _id: 2, unitsSold: 3,  revenue: 75  },
  { _id: 6, unitsSold: 15, revenue: 45  }
]
```

### 7.1 Options

By default, documents whose array is **missing, null, or empty are dropped**. Use the document form to change that:

```js
db.users.aggregate([
  { $unwind: { path: "$tags", preserveNullAndEmptyArrays: true, includeArrayIndex: "i" } },
  { $project: { name: 1, tags: 1, i: 1 } }
])
```

```js
[
  { _id: 1, name: 'Asha Rao',   tags: 'vip',        i: Long('0') },
  { _id: 1, name: 'Asha Rao',   tags: 'newsletter', i: Long('1') },
  { _id: 2, name: 'Ben Carter', tags: 'newsletter', i: Long('0') },
  { _id: 3, name: 'Chen Wei',   i: null },
  { _id: 4, name: 'Divya Nair', tags: 'vip',        i: Long('0') },
  { _id: 5, name: 'Eli Moss',   i: null }
]
```

| Option | Effect |
|--------|--------|
| `path` | Array field to unwind (with `$`) |
| `preserveNullAndEmptyArrays` | Keep documents with empty, null, or missing arrays |
| `includeArrayIndex` | Adds the element position as a new field |

Prefer array operators (`$map`, `$filter`, `$reduce`, `$sum` on arrays) when you only need a calculation *inside one document*. `$unwind` multiplies documents, so use it only when you need to group or join across elements.

---

## 8. $lookup: Joining Collections

`$lookup` performs a left outer join with another collection in the same database. The matched documents are added as an **array** field.

### 8.1 Simple form (equality join)

```js
db.orders.aggregate([
  { $match: { _id: 1 } },
  { $lookup: { from: "users", localField: "userId", foreignField: "_id", as: "user" } },
  { $project: { total: 1, "user.name": 1 } }
])
```

```js
[ { _id: 1, total: 130, user: [ { name: 'Asha Rao' } ] } ]
```

| Parameter | Meaning |
|-----------|---------|
| `from` | The other collection to join (same database; unsharded in older versions) |
| `localField` | Field in the input documents |
| `foreignField` | Field in the `from` collection |
| `as` | Name of the output array field |

The result is always an array, even for a one-to-one match. Turn it into a single object with `$unwind: "$user"` or `{ $first: "$user" }`:

```js
{ $addFields: { user: { $first: "$user" } } }
```

If nothing matches, the array is empty (a left join).

Find users with no orders (anti-join):

```js
db.users.aggregate([
  { $lookup: { from: "orders", localField: "_id", foreignField: "userId", as: "o" } },
  { $match: { o: { $size: 0 } } },
  { $project: { name: 1 } }
])
// [ { _id: 5, name: 'Eli Moss' } ]
```

### 8.2 Pipeline form (`let` + `pipeline`)

The pipeline form allows complex conditions, multiple join fields, joining on expressions, and running a sub-pipeline (filter, project, sort, even aggregate) on the foreign collection.

```js
db.orders.aggregate([
  { $match: { _id: 1 } },
  { $unwind: "$items" },
  { $lookup: {
      from: "products",
      let: { pid: "$items.productId", q: "$items.qty" },     // variables from the outer document
      pipeline: [
        { $match: { $expr: { $eq: ["$_id", "$$pid"] } } },   // compare with the variable
        { $project: { _id: 0, name: 1, category: 1 } }
      ],
      as: "product"
  } },
  { $project: { _id: 0, qty: "$items.qty", product: { $first: "$product" } } }
])
```

```js
[
  { qty: 1, product: { name: 'Mechanical Keyboard', category: 'electronics' } },
  { qty: 2, product: { name: 'Wireless Mouse',      category: 'electronics' } }
]
```

Rules for the pipeline form:

- Outer fields are only available through `let` variables, referenced as `$$name`.
- Inside the sub-pipeline, `$` fields refer to the foreign collection's documents.
- A `$match` that needs a variable must use `$expr`.
- You can also combine `localField`/`foreignField` with `pipeline` in recent versions (the join condition and the extra sub-pipeline stages).
- The sub-pipeline can be uncorrelated (no `let`), for example to attach "top 3 products" to every document.

### 8.3 Performance tips

- Index the `foreignField` (for example `orders.userId`) so each lookup is an index seek instead of a collection scan. Without that index, `$lookup` is a nested loop over the foreign collection.
- Use `$match` before `$lookup` to reduce the outer set.
- `$lookup` followed by `$unwind` and `$match` on the joined field is optimized into one stage by the optimizer.
- If you do the same `$lookup` on every request, consider **embedding** or the Extended Reference pattern (see the data modeling note).
- `$lookup` works across sharded collections in newer versions, but cross-shard joins are expensive.

---

## 9. $facet, $bucket and $count

### 9.1 $count

`$count` outputs a single document containing the number of input documents under the name you give.

```js
db.orders.aggregate([
  { $match: { status: "delivered" } },
  { $count: "deliveredOrders" }
])
// [ { deliveredOrders: 4 } ]
```

It is shorthand for `{ $group: { _id: null, deliveredOrders: { $sum: 1 } } }` without the `_id`. If no documents arrive, no output document is produced (not zero).

### 9.2 $bucket and $bucketAuto

`$bucket` groups documents into ranges that you define (a histogram).

```js
db.products.aggregate([
  { $bucket: {
      groupBy: "$price",
      boundaries: [0, 50, 200, 1000],     // buckets: [0,50) [50,200) [200,1000)
      default: "other",                   // anything outside the boundaries
      output: { count: { $sum: 1 }, names: { $push: "$name" } }
  } }
])
```

```js
[
  { _id: 0,   count: 2, names: ['Wireless Mouse', 'Notebook'] },
  { _id: 50,  count: 2, names: ['Mechanical Keyboard', 'Office Chair'] },
  { _id: 200, count: 2, names: ['Standing Desk', '4K Monitor'] }
]
```

The `_id` is the lower bound of each bucket. Boundaries must be sorted ascending and the same type. Values outside go to `default` (if missing, a value outside the boundaries raises an error).

`$bucketAuto` picks the boundaries automatically to spread documents evenly:

```js
db.products.aggregate([{ $bucketAuto: { groupBy: "$price", buckets: 2 } }])
// [ { _id: { min: 3,   max: 150 }, count: 3 },
//   { _id: { min: 150, max: 350 }, count: 3 } ]
```

### 9.3 $facet

`$facet` runs **several sub-pipelines on the same input** in one stage and returns one document with an array per sub-pipeline. It is perfect for a search page with results, counts, and filters at once.

```js
db.products.aggregate([
  { $facet: {
      byCategory: [ { $group: { _id: "$category", n: { $sum: 1 } } }, { $sort: { _id: 1 } } ],
      priceStats: [ { $group: { _id: null, min: { $min: "$price" }, max: { $max: "$price" }, avg: { $avg: "$price" } } } ]
  } }
])
```

```js
[
  {
    byCategory: [
      { _id: 'electronics', n: 3 },
      { _id: 'furniture',   n: 2 },
      { _id: 'stationery',  n: 1 }
    ],
    priceStats: [ { _id: null, min: 3, max: 350, avg: 151.33333333333334 } ]
  }
]
```

Pagination with total count:

```js
db.products.aggregate([
  { $match: { category: "electronics" } },
  { $facet: {
      data:  [ { $sort: { price: 1 } }, { $skip: 0 }, { $limit: 2 } ],
      total: [ { $count: "n" } ]
  } }
])
```

Limitations of `$facet`:

- The whole output is **one document**, so it must fit in 16 MB.
- Sub-pipelines cannot use indexes (the input documents come from the previous stage, only the stages before `$facet` can use indexes).
- Some stages are not allowed inside (`$out`, `$merge`, `$facet`, `$indexStats`, `$collStats`).

---

## 10. $replaceRoot and $expr

### 10.1 $replaceRoot (and $replaceWith)

`$replaceRoot` promotes an embedded document to become the top-level document. It is the way to turn an array of embedded documents into a stream of ordinary documents.

```js
db.orders.aggregate([
  { $match: { _id: 1 } },
  { $unwind: "$items" },
  { $replaceRoot: { newRoot: { $mergeObjects: ["$items", { orderId: "$_id" }] } } }
])
```

```js
[
  { productId: 1, qty: 1, price: 80, orderId: 1 },
  { productId: 2, qty: 2, price: 25, orderId: 1 }
]
```

`{ $replaceWith: "$items" }` is the shorter equivalent. `$mergeObjects` lets you keep some outer fields, as above. A common use is `{ $replaceRoot: { newRoot: { $mergeObjects: [ { $arrayElemAt: ["$joined", 0] }, "$$ROOT" ] } } }` after a `$lookup` to merge joined data into the root.

### 10.2 $expr

`$expr` lets you use aggregation expressions (field-to-field comparisons, arithmetic) inside `$match` and also inside normal `find()` queries.

```js
// products whose price is more than ten times their stock
db.products.find(
  { $expr: { $gt: ["$price", { $multiply: ["$stock", 10] }] } },
  { name: 1, _id: 0 }
)
// [ { name: 'Standing Desk' }, { name: '4K Monitor' } ]
```

In an aggregation:

```js
db.orders.aggregate([
  { $match: { $expr: { $gt: [{ $size: "$items" }, 1] } } },     // orders with more than one line
  { $project: { _id: 1 } }
])
// [ { _id: 1 }, { _id: 3 }, { _id: 6 } ]
```

Notes:

- Inside `$expr`, field paths need `$`: `"$price"`.
- Comparison operators inside `$expr` are array-form: `{ $gt: [ left, right ] }`.
- Regular indexes are generally not used for `$expr` comparisons between two fields (equality and range on a field against a constant may use an index in recent versions).
- `$expr` is required in `$lookup` sub-pipelines to compare with `let` variables.

---

## 11. Operators for Strings, Dates, Arrays and Conditionals

These are used inside `$project`, `$addFields`, `$group`, `$match` with `$expr`.

### 11.1 String operators

```js
db.users.aggregate([
  { $project: {
      _id: 0,
      upper:  { $toUpper: "$name" },
      first:  { $arrayElemAt: [ { $split: ["$name", " "] }, 0 ] },
      domain: { $arrayElemAt: [ { $split: ["$email", "@"] }, 1 ] },
      len:    { $strLenCP: "$name" },
      sub:    { $substrCP: ["$name", 0, 3] },
      label:  { $concat: ["$name", " (", { $toString: "$age" }, ")"] }
  } },
  { $limit: 2 }
])
```

```js
[
  { upper: 'ASHA RAO',   first: 'Asha', domain: 'example.com', len: 8,  sub: 'Ash', label: 'Asha Rao (28)' },
  { upper: 'BEN CARTER', first: 'Ben',  domain: 'example.com', len: 10, sub: 'Ben', label: 'Ben Carter (35)' }
]
```

| Operator | Purpose |
|----------|---------|
| `$concat` | Join strings |
| `$toUpper`, `$toLower` | Change case |
| `$trim`, `$ltrim`, `$rtrim` | Strip whitespace or chars |
| `$split` | String to array |
| `$substrCP` | Substring (by code points) |
| `$strLenCP` | Length |
| `$indexOfCP` | Position of a substring |
| `$regexMatch`, `$regexFind`, `$regexFindAll` | Regular expressions |
| `$replaceOne`, `$replaceAll` | Replace text |
| `$toString`, `$toInt`, `$toDouble`, `$toDate`, `$toObjectId`, `$convert` | Type conversion |

### 11.2 Date operators

```js
db.orders.aggregate([
  { $project: { _id: 0,
      ym:  { $dateToString: { format: "%Y-%m", date: "$createdAt" } },
      dow: { $dayOfWeek: "$createdAt" },                              // 1 = Sunday
      q:   { $ceil: { $divide: [ { $month: "$createdAt" }, 3 ] } } } },    // quarter
  { $limit: 2 }
])
// [ { ym: '2024-05', dow: 4, q: 2 }, { ym: '2024-05', dow: 2, q: 2 } ]
```

Date arithmetic:

```js
db.orders.aggregate([
  { $match: { _id: 1 } },
  { $project: { _id: 0,
      plus7: { $dateAdd:   { startDate: "$createdAt", unit: "day", amount: 7 } },
      diff:  { $dateDiff:  { startDate: "$createdAt", endDate: new Date("2024-06-01"), unit: "day" } },
      trunc: { $dateTrunc: { date: "$createdAt", unit: "month" } } } }
])
// [ { plus7: ISODate('2024-05-08T00:00:00.000Z'), diff: Long('31'), trunc: ISODate('2024-05-01T00:00:00.000Z') } ]
```

| Operator | Purpose |
|----------|---------|
| `$year`, `$month`, `$dayOfMonth`, `$hour`, `$dayOfWeek`, `$week`, `$dayOfYear` | Extract parts |
| `$dateToString` | Format a date (`%Y-%m-%d`) |
| `$dateFromString`, `$dateFromParts` | Build dates |
| `$dateAdd`, `$dateSubtract` | Add/subtract units |
| `$dateDiff` | Difference in units |
| `$dateTrunc` | Round down to unit (month, week, hour) |
| `$$NOW` | Current server time (variable) |

Dates are UTC by default. Pass `timezone: "Asia/Kolkata"` to most date operators to get local-time groupings.

### 11.3 Array operators

```js
db.orders.aggregate([
  { $match: { _id: 6 } },
  { $project: { _id: 0,
      n:     { $size: "$items" },
      ids:   { $map:    { input: "$items", as: "i", in: "$$i.productId" } },
      multi: { $filter: { input: "$items", as: "i", cond: { $gte: ["$$i.qty", 2] } } },
      units: { $sum: "$items.qty" },
      tot:   { $reduce: { input: "$items", initialValue: 0,
                          in: { $add: ["$$value", { $multiply: ["$$this.qty", "$$this.price"] }] } } },
      has6:  { $in: [6, "$items.productId"] } } }
])
```

```js
[
  { n: 2, ids: [1, 6],
    multi: [ { productId: 1, qty: 2, price: 80 }, { productId: 6, qty: 5, price: 3 } ],
    units: 7, tot: 175, has6: true }
]
```

| Operator | Purpose |
|----------|---------|
| `$size` | Array length |
| `$map` | Transform each element |
| `$filter` | Keep elements matching a condition |
| `$reduce` | Fold into a single value |
| `$arrayElemAt`, `$first`, `$last` | Pick an element |
| `$slice` | Sub-array |
| `$in` | Is a value in the array |
| `$concatArrays`, `$setUnion`, `$setIntersection`, `$setDifference` | Combine |
| `$arrayToObject`, `$objectToArray` | Convert between arrays and objects |
| `$zip`, `$range`, `$reverseArray`, `$sortArray` | Helpers |

Note: `$sum: "$items.qty"` inside `$project` sums an array of values (in `$group` it would accumulate across documents).

### 11.4 Conditional operators

```js
db.orders.aggregate([
  { $project: {
      total: 1,
      size: { $switch: { branches: [ { case: { $lt: ["$total", 50]  }, then: "small"  },
                                      { case: { $lt: ["$total", 200] }, then: "medium" } ],
                         default: "large" } },
      flag: { $cond: { if: { $eq: ["$status", "cancelled"] }, then: 0, else: 1 } },
      note: { $ifNull: ["$note", "none"] } } },
  { $limit: 4 }
])
```

```js
[
  { _id: 1, total: 130, size: 'medium', flag: 1, note: 'none' },
  { _id: 2, total: 300, size: 'large',  flag: 1, note: 'none' },
  { _id: 3, total: 500, size: 'large',  flag: 1, note: 'none' },
  { _id: 4, total: 30,  size: 'small',  flag: 1, note: 'none' }
]
```

| Operator | Purpose |
|----------|---------|
| `$cond` | if / then / else (array form `[cond, then, else]` or object form) |
| `$switch` | Many branches with `default` |
| `$ifNull` | Fallback for null or missing values |
| `$and`, `$or`, `$not` | Boolean logic in expressions |
| `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$cmp` | Comparisons |

A conditional **inside** an accumulator gives conditional counting, similar to SQL `SUM(CASE WHEN ...)`:

```js
db.orders.aggregate([{ $group: { _id: "$userId",
  delivered: { $sum: { $cond: [{ $eq: ["$status", "delivered"] }, 1, 0] } },
  cancelled: { $sum: { $cond: [{ $eq: ["$status", "cancelled"] }, 1, 0] } } } }])
```

---

## 12. Writing Results: $out and $merge

Both stages must be the **last** stage and write the pipeline output to a collection.

### 12.1 $out

`$out` writes to a collection and **replaces it completely** (atomically swapping at the end).

```js
db.orders.aggregate([
  { $match: { status: "delivered" } },
  { $out: "delivered_orders" }
])
db.delivered_orders.countDocuments()   // 4
```

You can write to another database: `{ $out: { db: "reporting", coll: "delivered_orders" } }`.

### 12.2 $merge

`$merge` is more flexible: it can **insert, update, or merge** into an existing collection (including the input collection in recent versions) without replacing it. It is the right tool for incrementally refreshed summary ("materialized view") collections.

```js
db.orders.aggregate([
  { $match: { status: { $ne: "cancelled" } } },
  { $group: { _id: "$userId", orders: { $sum: 1 }, revenue: { $sum: "$total" } } },
  { $merge: { into: "user_stats", on: "_id", whenMatched: "replace", whenNotMatched: "insert" } }
])

db.user_stats.find().sort({ _id: 1 })
```

```js
[
  { _id: 1, orders: 3, revenue: 580 },
  { _id: 2, orders: 2, revenue: 675 },
  { _id: 3, orders: 1, revenue: 30 }
]
```

| Option | Values |
|--------|--------|
| `into` | Target collection or `{ db, coll }` |
| `on` | Field(s) identifying matching documents (needs a unique index; `_id` by default) |
| `whenMatched` | `replace`, `keepExisting`, `merge`, `fail`, or a pipeline |
| `whenNotMatched` | `insert`, `discard`, `fail` |

| | `$out` | `$merge` |
|---|--------|----------|
| Existing collection | Replaced | Updated in place |
| Incremental updates | No | Yes |
| Can write into a sharded collection | Limited | Yes |
| Typical use | Full snapshot | Materialized views, rollups |

Run these on a schedule (cron, Atlas Triggers) to pre-compute reports so that dashboards read a small summary collection instead of running a heavy aggregation each time.

---

## 13. More Useful Stages

| Stage | What it does |
|-------|--------------|
| `$unionWith` | Appends the documents of another collection (like `UNION ALL`) |
| `$sample` | Random sample of N documents |
| `$sortByCount` | Group + count + sort in one stage |
| `$graphLookup` | Recursive lookup (trees, org charts, social graph) |
| `$geoNear` | Distance-sorted results with distances (must be first stage) |
| `$setWindowFields` | Window functions: running totals, moving averages, ranks |
| `$densify`, `$fill` | Fill gaps in time series |
| `$redact` | Field-level access filtering |
| `$unset` | Remove fields |
| `$indexStats`, `$collStats` | Metadata about indexes / collections |
| `$changeStream` | Watch changes (must be first) |

Running total per user with `$setWindowFields`:

```js
db.orders.aggregate([
  { $match: { userId: 1 } },
  { $setWindowFields: {
      partitionBy: "$userId",
      sortBy: { createdAt: 1 },
      output: { running: { $sum: "$total", window: { documents: ["unbounded", "current"] } } }
  } },
  { $project: { total: 1, running: 1 } }
])
```

```js
[
  { _id: 1, total: 130, running: 130 },
  { _id: 2, total: 300, running: 430 },
  { _id: 7, total: 150, running: 580 }
]
```

---

## 14. Pipeline Optimization

MongoDB rewrites your pipeline for speed, but you should write it efficiently from the start.

### 14.1 Rules

1. **`$match` and `$sort` first.** Only at the start (or after being moved there) can they use indexes.
2. **Reduce early**: `$match` and `$project` before expensive stages like `$group`, `$unwind`, `$lookup`.
3. **`$project` only the fields you need** before `$group`; less data per document, less memory.
4. **Limit memory**: `$group` and `$sort` have a 100 MB limit per stage unless disk use is enabled.
5. **Index the join field** used by `$lookup`.
6. **Avoid `$unwind` + `$group` to simply compute an array sum**; use array operators in `$project`.
7. **Avoid `$facet`** on large inputs when separate indexed queries would do.
8. Use `$limit` as early as correctness allows.

### 14.2 What the optimizer does for you

- Moves `$match` before `$sort` and `$project` when the filter does not depend on them.
- Merges `$sort` + `$limit` into a top-k sort.
- Merges consecutive `$match` stages, consecutive `$limit` / `$skip`.
- Merges `$lookup` + `$unwind` (+ `$match` on the joined field).
- Pushes `$project` dependencies down so only needed fields are read.

Demonstration: we write `$sort` first and `$match` second, but the plan shows that `$match` is run first, using the index.

```js
db.orders.createIndex({ status: 1, total: 1 })

db.orders.explain().aggregate([
  { $sort: { total: 1 } },
  { $match: { status: "delivered" } }
]).queryPlanner.winningPlan
```

```json
{
  "stage": "FETCH",
  "inputStage": {
    "stage": "IXSCAN",
    "keyPattern": { "status": 1, "total": 1 },
    "indexName": "status_1_total_1",
    "indexBounds": { "status": ["[\"delivered\", \"delivered\"]"], "total": ["[MinKey, MaxKey]"] }
  }
}
```

There is no separate `SORT` stage: the filter was moved ahead and the index supplied the sort order within the `delivered` range.

### 14.3 Inspecting a pipeline

```js
db.orders.explain("executionStats").aggregate([
  { $match: { status: "delivered" } },
  { $group: { _id: "$userId", n: { $sum: 1 } } }
])
// executionStats.totalDocsExamined: 4,  nReturned: 2
```

Check `explain.stages` (or `queryPlanner.winningPlan` for pipelines that are fully pushed down to the query layer) and watch `totalDocsExamined`, `usedDisk`, and `executionTimeMillis`. In sharded clusters, `$group` runs partly on each shard and is merged on a shard or `mongos`.

---

## 15. Real Report Examples

### 15.1 Monthly revenue (delivered or shipped orders)

```js
db.orders.aggregate([
  { $match: { status: { $in: ["delivered", "shipped"] } } },
  { $group: { _id: { $dateToString: { format: "%Y-%m", date: "$createdAt" } },
              orders: { $sum: 1 }, revenue: { $sum: "$total" } } },
  { $sort: { _id: 1 } }
])
```

```js
[
  { _id: '2024-05', orders: 2, revenue: 430 },
  { _id: '2024-06', orders: 1, revenue: 500 },
  { _id: '2024-07', orders: 1, revenue: 175 },
  { _id: '2024-08', orders: 1, revenue: 150 }
]
```

### 15.2 Top customers with their names

Group first (small data), then look up details for just the winners.

```js
db.orders.aggregate([
  { $match: { status: "delivered" } },
  { $group: { _id: "$userId", spent: { $sum: "$total" }, orders: { $sum: 1 } } },
  { $sort: { spent: -1 } },
  { $limit: 2 },
  { $lookup: { from: "users", localField: "_id", foreignField: "_id", as: "u" } },
  { $project: { _id: 0, name: { $first: "$u.name" }, city: { $first: "$u.city" }, spent: 1, orders: 1 } }
])
```

```js
[
  { spent: 675, orders: 2, name: 'Ben Carter', city: 'Delhi' },
  { spent: 280, orders: 2, name: 'Asha Rao',   city: 'Pune' }
]
```

### 15.3 Sales by product category (join order items with products)

```js
db.orders.aggregate([
  { $match: { status: { $ne: "cancelled" } } },
  { $unwind: "$items" },
  { $lookup: { from: "products", localField: "items.productId", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },
  { $group: { _id: "$p.category",
              units:   { $sum: "$items.qty" },
              revenue: { $sum: { $multiply: ["$items.qty", "$items.price"] } } } },
  { $sort: { revenue: -1 } }
])
```

```js
[
  { _id: 'furniture',   units: 3,  revenue: 650 },
  { _id: 'electronics', units: 6,  revenue: 590 },
  { _id: 'stationery',  units: 15, revenue: 45 }
]
```

### 15.4 Order status distribution, conditional counts, and customer segments

```js
db.orders.aggregate([
  { $group: { _id: "$userId",
      delivered: { $sum: { $cond: [{ $eq: ["$status", "delivered"] }, 1, 0] } },
      lifetime:  { $sum: "$total" } } },
  { $addFields: { segment: { $switch: { branches: [
        { case: { $gte: ["$lifetime", 500] }, then: "gold" },
        { case: { $gte: ["$lifetime", 100] }, then: "silver" } ], default: "bronze" } } } },
  { $sort: { lifetime: -1 } }
])
```

### 15.5 Product catalogue page: results, count, and filters in one call

```js
db.products.aggregate([
  { $match: { price: { $lte: 400 } } },
  { $facet: {
      items:      [ { $sort: { price: 1 } }, { $limit: 3 }, { $project: { name: 1, price: 1 } } ],
      total:      [ { $count: "n" } ],
      categories: [ { $sortByCount: "$category" } ]
  } }
])
```

### 15.6 Materialized summary refreshed with $merge

Section 12.2 builds `user_stats`; run it nightly and let the dashboard read that collection.

### Report-writing checklist

1. Start with `$match` on indexed fields (dates, status).
2. Do the heavy `$group` early on the smallest possible shape of data.
3. `$lookup` **after** grouping when you only need details for the group keys.
4. Always `$sort` before presenting (group order is undefined).
5. Verify with `explain("executionStats")` on production-sized data.
6. For repeated heavy reports, precompute with `$merge` into a summary collection.

---

## Quick Cheat Sheet

```js
db.c.aggregate([
  { $match:  { field: value } },                          // filter (use indexes, put early)
  { $project:{ a: 1, b: 0, c: "$x", d: { $add: ["$p","$q"] } } },
  { $addFields / $set: { newField: <expr> } },            // add, keep others
  { $unset: "field" },
  { $group:  { _id: "$key", n: { $sum: 1 }, avg: { $avg: "$f" } } },
  { $sort:   { n: -1 } },
  { $skip: 10 }, { $limit: 5 },
  { $unwind: { path: "$arr", preserveNullAndEmptyArrays: true } },
  { $lookup: { from: "other", localField: "a", foreignField: "b", as: "arr" } },
  { $lookup: { from: "other", let: { v: "$a" }, pipeline: [ { $match: { $expr: { $eq: ["$b","$$v"] } } } ], as: "arr" } },
  { $facet:  { x: [ ... ], y: [ ... ] } },
  { $bucket: { groupBy: "$f", boundaries: [0,10,20], default: "other" } },
  { $count: "name" },
  { $replaceRoot: { newRoot: "$embedded" } },
  { $out: "coll" }, { $merge: { into: "coll", on: "_id" } }
])
```

| Need | Use |
|------|-----|
| Filter | `$match` |
| Totals per key | `$group` with `$sum`/`$avg`/`$max` |
| Array to rows | `$unwind` |
| Join | `$lookup` (simple or pipeline form) |
| Compare two fields | `$expr` |
| Several outputs from one input | `$facet` |
| Histogram | `$bucket`, `$bucketAuto` |
| Running total / rank | `$setWindowFields` |
| Save results | `$out` (replace), `$merge` (upsert) |
| If / else | `$cond`, `$switch`, `$ifNull` |
| Array math | `$map`, `$filter`, `$reduce`, `$size` |

Remember:

- Stage order matters; `$match` early, `$sort` + `$limit` together.
- `$group` output order is undefined.
- `$lookup` returns an array; `$unwind` or `$first` to flatten.
- Index the `$lookup` foreign field.
- `$facet` output must stay under 16 MB.

---

## Practice Questions

**1.** What is the difference between `$project` and `$addFields`?

<details>
<summary>Answer</summary>

`$project` returns only the fields you list (a whitelist, plus `_id` by default) or removes the ones you exclude. `$addFields` (alias `$set`) keeps all existing fields and adds or overwrites the ones you specify.
</details>

**2.** Write a pipeline that returns total revenue per customer for non-cancelled orders, highest first.

<details>
<summary>Answer</summary>

```js
db.orders.aggregate([
  { $match: { status: { $ne: "cancelled" } } },
  { $group: { _id: "$userId", revenue: { $sum: "$total" } } },
  { $sort: { revenue: -1 } }
])
```
Result: user 2 with 675, user 1 with 580, user 3 with 30.
</details>

**3.** What does `$unwind` do by default with a document whose array is empty, and how do you keep that document?

<details>
<summary>Answer</summary>

It drops the document. Use `{ $unwind: { path: "$tags", preserveNullAndEmptyArrays: true } }` to keep it (the array field is then missing in the output). We saw this with Chen Wei (empty `tags`) and Eli Moss (no `tags`).
</details>

**4.** How do you find users who have never placed an order?

<details>
<summary>Answer</summary>

```js
db.users.aggregate([
  { $lookup: { from: "orders", localField: "_id", foreignField: "userId", as: "o" } },
  { $match: { o: { $size: 0 } } }
])
```
It returns Eli Moss (`_id: 5`).
</details>

**5.** When do you need the pipeline form of `$lookup` rather than the simple form?

<details>
<summary>Answer</summary>

When the join condition is more than a single equality (several fields, ranges, expressions), when you need to filter, project, or sort the joined documents before attaching them, or when you need outer fields as variables via `let` and `$expr`.
</details>

**6.** What is `$facet` used for and what is its main limitation?

<details>
<summary>Answer</summary>

It runs several sub-pipelines over the same input and returns one document with an array result per sub-pipeline (for example items, total count, and category counts for a catalogue page). Its output is a single document limited to 16 MB, and the sub-pipelines cannot use indexes.
</details>

**7.** Compare `$out` and `$merge`.

<details>
<summary>Answer</summary>

`$out` replaces the whole target collection with the output. `$merge` can insert, replace, merge, keep, or fail per document against an existing collection, so it supports incremental updates and materialized views. `$merge` needs a unique index on its `on` fields (the `_id` by default).
</details>

**8.** The pipeline is `[ { $sort: { total: 1 } }, { $match: { status: "delivered" } } ]`. Does MongoDB sort everything first?

<details>
<summary>Answer</summary>

No. The optimizer moves the `$match` before the `$sort`, so only delivered orders are considered, and an index on `{ status, total }` can serve both (the explain plan showed FETCH over IXSCAN with no SORT stage). Still, write `$match` first yourself for clarity.
</details>

**9.** How would you compute, for each order, the total from its `items` array without `$unwind`?

<details>
<summary>Answer</summary>

Use array operators such as `$reduce`:
```js
{ $project: { computed: { $reduce: { input: "$items", initialValue: 0,
    in: { $add: ["$$value", { $multiply: ["$$this.qty", "$$this.price"] }] } } } } }
```
For order 6 this gives 175. This avoids multiplying documents with `$unwind`.
</details>

**10.** Why can `$group` results come back in a different order than expected, and what do you do?

<details>
<summary>Answer</summary>

`$group` does not guarantee any output order (it depends on internal hashing). Add a `$sort` stage after `$group` whenever the order matters, and a `$sort` before `$group` if you rely on `$first` or `$last`.
</details>
