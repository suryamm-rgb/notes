# MongoDB Query Operators

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How a Query Filter Works](#1-how-a-query-filter-works)
2. [Comparison Operators](#2-comparison-operators)
3. [Logical Operators](#3-logical-operators)
4. [Element Operators](#4-element-operators)
5. [Evaluation Operators](#5-evaluation-operators)
6. [Regular Expressions](#6-regular-expressions)
7. [Querying Arrays](#7-querying-arrays)
8. [Array Operators: all, elemMatch, size](#8-array-operators-all-elemmatch-size)
9. [Dot Notation and Embedded Documents](#9-dot-notation-and-embedded-documents)
10. [Projection](#10-projection)
11. [Sort, Limit and Skip](#11-sort-limit-and-skip)
12. [Pagination Patterns](#12-pagination-patterns)
13. [Cursors](#13-cursors)
14. [distinct and Counting](#14-distinct-and-counting)
15. [Collation](#15-collation)
16. [Explaining Queries](#16-explaining-queries)
17. [Common Mistakes](#17-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

> All outputs were generated on a real `mongod` 8.3.4 with the `shop` dataset (5 users, 5 products, 4 orders). Reset it with `seed.js` from the introduction note to follow along. In the outputs, `nm(...)` means "the `name` values of the result" for brevity.

---

## 1. How a Query Filter Works

A filter is a document describing the shape a matching document must have.

```js
db.users.find({ city: "Delhi" })
```

- `{ field: value }` is an **equality** test.
- Several fields in one filter are combined with **AND**.
- To say anything other than equality, nest an operator document: `{ field: { $gt: 30 } }`.
- Operators start with `$`. **Query operators go inside the field**, and **logical operators wrap filters**.

```js
// field-level operator
{ age: { $gt: 30 } }

// logical operator wraps whole conditions
{ $or: [ { age: { $lt: 20 } }, { city: "Mumbai" } ] }
```

Operators are grouped by purpose: comparison, logical, element, evaluation, array, geospatial, bitwise. This note covers the commonly used ones.

---

## 2. Comparison Operators

| Operator | Meaning | SQL |
|---|---|---|
| `$eq` | equal | `=` |
| `$ne` | not equal | `<>` |
| `$gt` | greater than | `>` |
| `$gte` | greater or equal | `>=` |
| `$lt` | less than | `<` |
| `$lte` | less or equal | `<=` |
| `$in` | equals any value in a list | `IN` |
| `$nin` | equals none of the list | `NOT IN` |

### Examples

```js
db.users.find({ age: { $eq: 28 } })            // Asha  (same as { age: 28 })
db.users.find({ city: { $ne: "Pune" } })       // Ravi, Meera, Zoya
db.users.find({ age: { $gt: 30 } })            // Ravi, Meera, Zoya
db.users.find({ age: { $gte: 31, $lte: 35 } }) // Ravi, Zoya
```

Combining two bounds on one field uses **one** operator document: `{ age: { $gte: 31, $lte: 35 } }`.

### The duplicate key trap

```js
db.users.find({ age: { $gt: 20 }, age: { $lt: 30 } })    // WRONG: second "age" overwrites the first
// Asha, John                  <- only age < 30 applied!

db.users.find({ age: { $gt: 20, $lt: 30 } })              // right
// Asha
```

A JavaScript object cannot hold the same key twice, so the first condition silently disappears. Put both operators in the same object, or use `$and`.

### `$in` and `$nin`

```js
db.users.find({ city: { $in: ["Pune", "Mumbai"] } })        // Asha, Meera, John
db.users.find({ city: { $nin: ["Pune", "Mumbai"] } })       // Ravi, Zoya
db.users.find({ name: { $in: [/^A/, /^Z/] } })              // Asha, Zoya  (regex allowed in $in)
```

`$in` is the clean replacement for a long chain of `$or` conditions on the same field, and it uses an index.

### `$ne` and `$nin` match missing fields too

```js
db.users.find({ "address.city": { $ne: "Pune" } })
// Ravi, Meera, John, Zoya       <- John has NO address and is still returned
```

Negative operators return documents that lack the field. Add `$exists: true` when you want only documents that have it.

### Comparison only within the same type

```js
db.mx.countDocuments({ v: { $gt: 1 } })    // matches numbers only; strings/booleans are ignored
```

See the data types note on type bracketing.

---

## 3. Logical Operators

| Operator | Meaning |
|---|---|
| `$and` | all conditions true |
| `$or` | at least one true |
| `$nor` | none true |
| `$not` | negates an operator expression (field level) |

### Implicit AND

```js
db.users.find({ city: "Delhi", age: { $gt: 32 } })   // Ravi
```

### Explicit `$and`

Needed when the same field (or the same operator) appears twice:

```js
db.users.find({ $and: [ { age: { $gt: 20 } }, { age: { $lt: 30 } } ] })   // Asha
db.users.find({ $and: [ { $or: [{ a: 1 }, { b: 1 }] }, { $or: [{ c: 1 }, { d: 1 }] } ] })
```

The second line shows the typical case: two `$or`s cannot share one key, so they are wrapped in `$and`.

### `$or`

```js
db.users.find({ $or: [ { age: { $lt: 20 } }, { city: "Mumbai" } ] })   // Meera, John
```

Each branch of `$or` can use its own index; MongoDB combines results. For best performance, every branch should be indexed.

### Mixing AND with OR

```js
db.users.find({ city: "Delhi", $or: [ { age: { $lt: 32 } }, { tags: "vip" } ] })
// Zoya     (Delhi AND (age < 32 OR vip))
```

### `$nor`

```js
db.users.find({ $nor: [ { city: "Pune" }, { active: false } ] })    // Ravi, Zoya
```

Returns documents that satisfy **none** of the conditions.

### `$not`

Negates an operator expression on a field:

```js
db.users.find({ age: { $not: { $gt: 30 } } })     // Asha, John   (age <= 30 or missing)
```

`$not` also matches documents where the field is missing. For simple cases, `$lte` is clearer.

---

## 4. Element Operators

### `$exists`

```js
db.users.find({ address: { $exists: true } })     // Asha, Ravi, Meera, Zoya
db.users.find({ address: { $exists: false } })    // John
```

`$exists: true` matches a field that is present **even if null**.

### `$type`

```js
db.users.find({ age: { $type: "int" } })            // all five (stored as int32)
db.users.find({ age: { $type: "number" } })         // any numeric type
db.users.find({ f: { $type: ["string", "null"] } }) // several types
```

Type names are strings (`"string"`, `"double"`, `"objectId"`, `"date"`, `"array"`, ...) or numbers.

### Null versus missing

```js
db.users.countDocuments({ address: null })       // 1  (John: missing counts as null)
```

Use `$exists` and `$type` to be exact (see the data types note).

---

## 5. Evaluation Operators

### `$expr`: compare fields within a document

Use aggregation expressions in a query. Essential when you compare **two fields** of the same document.

```js
db.products.find({ $expr: { $gt: ["$price", { $multiply: ["$stock", 1000] }] } })
// Laptop, Desk, Chair
```

Reads as: `price > stock * 1000`. Inside `$expr`, field paths need a `$` prefix.

### `$mod`

```js
db.users.find({ age: { $mod: [2, 0] } })      // age % 2 == 0 -> Asha, Meera
```

### `$regex`

See the next section.

### `$jsonSchema`

Match documents against a JSON Schema (also used for validation):

```js
db.users.find({ $jsonSchema: { required: ["address"] } })    // Asha, Ravi, Meera, Zoya
```

### `$where`

Runs a JavaScript expression per document:

```js
db.users.find({ $where: "this.age > 40" })     // Meera
```

**Avoid `$where`.** It is slow (no index use, per-document JavaScript), and risky with user input. Use `$expr` instead. On Atlas and some deployments it is disabled.

### `$text`

Full-text search against a text index (`db.c.createIndex({ field: "text" })`) with `{ $text: { $search: "..." } }`. It is covered in the indexes note.

---

## 6. Regular Expressions

MongoDB uses PCRE-style regular expressions.

```js
db.users.find({ name: { $regex: "^A" } })          // Asha         names starting with A
db.users.find({ name: /a$/i })                     // Asha, Meera, Zoya   ending with a, case-insensitive
db.users.find({ email: { $regex: "EXAMPLE", $options: "i" }, age: { $lt: 30 } })   // Asha, John
```

### Options

| Option | Meaning |
|---|---|
| `i` | case-insensitive |
| `m` | multiline anchors |
| `x` | extended (ignore whitespace) |
| `s` | `.` matches newline |

### Performance

- A **case-sensitive prefix** regex (`/^abc/`) can use an index efficiently (a range scan).
- Unanchored regexes (`/abc/`) and case-insensitive ones (`/^abc/i`) must examine every index key or document.
- For real text searching use a **text index** or **Atlas Search**; for case-insensitive equality use a collation index.

```js
db.users.find({ name: /^A/ }).explain("queryPlanner").queryPlanner.winningPlan.stage
// 'COLLSCAN'     <- with no index on name; with one it becomes an IXSCAN range
```

### Escaping user input

Never place raw user text inside a regex: characters like `.` and `*` change its meaning and can cause very slow patterns. Escape them first (`str.replace(/[.*+?^${}()|[\]\\]/g, "\\$&")`).

---

## 7. Querying Arrays

Queries on an array field look **inside** the array automatically.

### Equality on one element

```js
db.users.find({ tags: "vip" })              // Asha, Meera
```

Reads as "the array contains `"vip"`".

### Exact array match

```js
db.users.find({ tags: ["vip", "early"] })   // Asha
db.users.find({ tags: ["early", "vip"] })   // []   (order matters for an exact match)
```

### By position

```js
db.users.find({ "tags.0": "vip" })          // Asha, Meera   first element is vip
```

### `$in` and `$nin` with arrays

```js
db.users.find({ tags: { $in: ["new", "wholesale"] } })    // Ravi, Meera, Zoya (any overlap)
db.users.find({ tags: { $nin: ["vip"] } })                // Ravi, John, Zoya  (no vip, or no tags)
```

### The combined-conditions surprise

With a **range on an array**, each condition may be satisfied by a **different** element:

```js
db.products.find({ ratings: { $gt: 4, $lt: 5 } })
// Laptop, Notebook
```

No rating is strictly between 4 and 5, yet two products match. Laptop `[5, 4, 4]`: the element `5` satisfies `> 4`, and `4` satisfies `< 5`. For "one element satisfying both" use `$elemMatch`.

```js
db.products.find({ ratings: { $elemMatch: { $gt: 3, $lt: 5 } } })
// Laptop, Phone, Notebook      (some single element is 4)
```

---

## 8. Array Operators: all, elemMatch, size

### `$all`

The array must contain **all** listed values, in any order and with other values allowed.

```js
db.users.find({ tags: { $all: ["vip", "early"] } })     // Asha
```

Equivalent to `$and` of two equality conditions.

### `$size`

Matches an array with exactly that length.

```js
db.users.find({ tags: { $size: 2 } })        // Asha, Meera, Zoya
db.users.find({ tags: { $size: 0 } })        // John   (empty array)
```

`$size` accepts only an exact number, not ranges. For "more than 2" either store a `count` field, use `{ "tags.2": { $exists: true } }`, or `$expr` with `$size`:

```js
db.users.find({ $expr: { $gt: [{ $size: "$tags" }, 1] } })
```

### `$elemMatch`: several conditions on the **same** array element

Essential with arrays of documents.

```js
// Orders containing sku 105 with quantity >= 2
db.orders.find({ items: { $elemMatch: { sku: 105, qty: { $gte: 2 } } } })
// [ { _id: 1004, ... } ]
```

Without `$elemMatch`, conditions on different dotted paths may be satisfied by **different** array elements. Order 1001 has the Laptop (sku 101, price 55000) and the Notebook (sku 105, price 120):

```js
// "an item with sku 101" AND "an item priced 120": can be two different items
db.orders.find({ "items.sku": 101, "items.price": 120 }, { _id: 1 })
// [ { _id: 1001 } ]         <- matched, although the sku 101 item costs 55000

// the same line item must have both
db.orders.find({ items: { $elemMatch: { sku: 101, price: 120 } } }, { _id: 1 })
// []                         <- correctly no match

db.orders.find({ items: { $elemMatch: { sku: 105, price: 120 } } }, { _id: 1 })
// [ { _id: 1001 }, { _id: 1004 } ]
```

Rule of thumb: **if two or more conditions must hold for the same array element, use `$elemMatch`.**

### Querying by position in an array of documents

```js
db.orders.find({ "items.0.sku": 103 })      // 1003  (first item is the Desk)
```

---

## 9. Dot Notation and Embedded Documents

Use quotes around a dotted path.

```js
db.users.find({ "address.city": "Delhi" })          // Ravi, Zoya
db.users.find({ "address.zip": { $gt: "200000" } }) // string comparison on zip
db.orders.find({ "items.sku": 105 })                // orders where any item has sku 105
```

### Whole-subdocument match is exact

```js
db.users.countDocuments({ address: { city: "Pune", zip: "411001" } })   // 1
db.users.countDocuments({ address: { zip: "411001", city: "Pune" } })   // 0
```

Prefer dot notation: it is order independent and flexible.

### Combining arrays and embedded docs

`"items.price"` collects the `price` of every element. Combine with `$gt`:

```js
db.orders.find({ "items.price": { $gt: 50000 } }, { _id: 1 })    // 1001
```

### Dot notation in updates and projections

The same paths are used in `$set: { "address.zip": "..." }` and in `projection: { "address.city": 1 }`.

---

## 10. Projection

The second argument to `find` chooses which fields come back.

### Include fields

```js
db.users.find({ _id: 1 }, { name: 1, "address.city": 1 })
// [ { _id: 1, name: 'Asha', address: { city: 'Pune' } } ]
```

`_id` is returned unless you exclude it.

### Exclude `_id`

```js
db.users.find({ _id: 1 }, { _id: 0, name: 1 })
// [ { name: 'Asha' } ]
```

### Exclude fields (return everything else)

```js
db.users.find({ _id: 1 }, { tags: 0, address: 0, email: 0 })
// [ { _id: 1, name: 'Asha', age: 28, city: 'Pune', active: true } ]
```

### Do not mix include and exclude

```js
db.users.find({}, { name: 1, age: 0 })
// Cannot do exclusion on field age in inclusion projection
```

The only mixing allowed is excluding `_id` in an inclusion projection.

### Array projection operators

```js
// first N elements ($slice)
db.products.find({ _id: 105 }, { name: 1, ratings: { $slice: 2 } })
// [ { _id: 105, name: 'Notebook', ratings: [ 3, 4 ] } ]

// last element
db.products.find({ _id: 105 }, { name: 1, ratings: { $slice: -1 } })
// [ { _id: 105, name: 'Notebook', ratings: [ 5 ] } ]

// the first array element matching the projection's $elemMatch
db.orders.find({ _id: 1001 }, { items: { $elemMatch: { sku: 105 } } })
// [ { _id: 1001, items: [ { sku: 105, qty: 1, price: 120 } ] } ]

// the first element matching the query condition ("positional $")
db.products.find({ ratings: 5 }, { "ratings.$": 1, name: 1 }).limit(1)
// [ { _id: 101, name: 'Laptop', ratings: [ 5 ] } ]
```

### Computed fields in projection

Since MongoDB 4.4 `find` projections accept expressions:

```js
db.products.find({ _id: 101 }, { name: 1, priceWithTax: { $multiply: ["$price", 1.18] } })
// [ { _id: 101, name: 'Laptop', priceWithTax: 64900 } ]
```

### Why project

- Less data crosses the network.
- A **covered query** (filter and projection fields all in one index, `_id` excluded or indexed) is answered from the index alone without reading documents.

---

## 11. Sort, Limit and Skip

### sort

`1` ascending, `-1` descending.

```js
db.users.find({}, { name: 1, age: 1, _id: 0 }).sort({ age: -1 })
// Meera 42, Ravi 35, Zoya 31, Asha 28, John 19
```

### Multi-field sort

```js
db.users.find({}, { name: 1, city: 1, age: 1, _id: 0 }).sort({ city: 1, age: -1 })
// Ravi(Delhi,35), Zoya(Delhi,31), Meera(Mumbai,42), Asha(Pune,28), John(Pune,19)
```

Fields are applied in the order written: sort by city, then by age within a city.

### limit and skip

```js
db.users.find({}, { name: 1, _id: 0 }).sort({ _id: 1 }).skip(1).limit(2)
// [ { name: 'Ravi' }, { name: 'Meera' } ]
```

### Order of application

Regardless of how you chain them, MongoDB always applies **sort, then skip, then limit**. Always include a `sort` with `skip`/`limit`; without a sort the order is unspecified.

### Sorting is expensive without an index

A sort not backed by an index happens in memory (100 MB limit unless `allowDiskUse`). Create an index matching the sort (see the indexes note).

### Sorting on equal values

Add `_id` as a final tiebreaker to get a **stable, repeatable** order:

```js
.sort({ city: 1, _id: 1 })
```

### Natural order

```js
db.users.find({}, { _id: 1 }).sort({ $natural: -1 }).limit(2)
// [ { _id: 5 }, { _id: 4 } ]       reverse insertion order (not guaranteed in general)
```

---

## 12. Pagination Patterns

### Offset pagination (skip/limit)

```js
const page = 2, size = 2
db.users.find({}, { name: 1, _id: 0 }).sort({ _id: 1 }).skip((page - 1) * size).limit(size)
// [ { name: 'Meera' }, { name: 'John' } ]
```

Simple, but `skip(n)` still **walks over n entries**, so deep pages get slow, and inserts between page requests cause duplicates or gaps.

### Range (keyset) pagination

Remember the last `_id` you returned and ask for the next ones:

```js
db.users.find({ _id: { $gt: 2 } }, { name: 1 }).sort({ _id: 1 }).limit(2)
// [ { _id: 3, name: 'Meera' }, { _id: 4, name: 'John' } ]
// next page: { _id: { $gt: 4 } }
```

This uses the index to jump straight to the start, so every page costs the same. For a non-unique sort field, paginate on the pair `(field, _id)`:

```js
db.orders.find({ $or: [
  { createdAt: { $gt: lastDate } },
  { createdAt: lastDate, _id: { $gt: lastId } }
] }).sort({ createdAt: 1, _id: 1 }).limit(20)
```

| Offset pagination | Keyset pagination |
|---|---|
| Can jump to page N | Next/previous only |
| Slower as N grows | Constant time |
| Unstable under inserts | Stable |

---

## 13. Cursors

`find()` returns a **cursor**: a pointer to the results that fetches them from the server in **batches** (the first batch is up to 101 documents, later batches up to 16 MiB).

### Iterating

```js
const c = db.users.find({}, { name: 1 }).sort({ _id: 1 }).batchSize(2)
const out = []
while (c.hasNext()) { out.push(c.next().name) }
out
// [ 'Asha', 'Ravi', 'Meera', 'John', 'Zoya' ]
```

### Common cursor methods

```js
const c = db.users.find().sort({ _id: 1 })
c.next().name         // 'Asha'   (consumes one document)
c.itcount()           // 4        (counts and consumes the rest)
c.isClosed()          // true     (exhausted)
```

| Method | Purpose |
|---|---|
| `hasNext()`, `next()` | Manual iteration |
| `toArray()` | Load all remaining into memory (careful with big results) |
| `forEach(fn)` | Run a function for each document |
| `map(fn)` | Transform; returns another cursor (add `.toArray()`) |
| `sort()`, `skip()`, `limit()` | Shape the query before it runs |
| `batchSize(n)` | Documents per round trip |
| `maxTimeMS(ms)` | Abort the query if it exceeds the time |
| `hint(index)` | Force an index |
| `comment("text")` | Tag the query in logs and the profiler |
| `explain()` | Show the query plan |
| `collation()` | Locale-aware comparison |
| `itcount()` | Count remaining |
| `close()` | Free server resources early |

```js
db.users.find({}, { name: 1 }).sort({ _id: 1 }).forEach(d => print(d.name.toUpperCase()))
// ASHA RAVI MEERA JOHN ZOYA

db.users.find().sort({ _id: 1 }).map(d => d.age).toArray()
// [ 28, 35, 42, 19, 31 ]
```

### Methods must be chained **before** iteration

You cannot call `.sort()` after the cursor has begun returning documents. Build the whole chain first.

### Cursor lifetime

An idle cursor is closed by the server after about **10 minutes** (`cursor not found` error afterwards). Process promptly, or use `noCursorTimeout` carefully.

### Large result sets

- Prefer a good filter and projection to reduce results.
- Iterate with `forEach` or a loop instead of `toArray()` when results are huge.

---

## 14. distinct and Counting

### distinct

Returns an array of unique values for a field.

```js
db.users.distinct("city")                                   // [ 'Delhi', 'Mumbai', 'Pune' ]
db.users.distinct("city", { age: { $gt: 30 } })             // [ 'Delhi', 'Mumbai' ]
db.users.distinct("tags")                                   // [ 'early', 'new', 'vip', 'wholesale' ]
db.orders.distinct("items.sku")                             // [ 101, 102, 103, 104, 105 ]
```

- Arrays are flattened: every element counts as a value.
- The result must fit in a single 16 MiB document. For huge cardinality use `aggregate` with `$group`.

### Counting

```js
db.users.countDocuments()                                   // 5
db.users.countDocuments({ city: "Pune" })                   // 2
db.users.estimatedDocumentCount()                           // 5  (metadata only, no filter)
db.users.countDocuments({}, { limit: 3 })                   // 3
```

| Method | Accuracy | Speed | Filter |
|---|---|---|---|
| `countDocuments(filter)` | Exact | Scans matching docs or index | Yes |
| `estimatedDocumentCount()` | Approximate (can be off after crashes or in sharded clusters with orphans) | Very fast | No |

The older `cursor.count()` and `collection.count()` are deprecated.

### Counting with aggregation

```js
db.users.aggregate([{ $match: { active: true } }, { $count: "activeUsers" }])
// [ { activeUsers: 4 } ]
```

---

## 15. Collation

A **collation** defines language rules for string comparison: case sensitivity, accents, numeric ordering.

```js
db.users.find({ name: "asha" }).collation({ locale: "en", strength: 2 })
// [ { _id: 1, name: 'Asha', ... } ]
```

| strength | Behaviour |
|---|---|
| 1 | Base letters only (ignore case and accents) |
| 2 | Ignore case, respect accents |
| 3 | Default: case and accents matter |

Other options: `numericOrdering: true` sorts `"2" < "10"` numerically. To make an index usable with a collation, create the index with the same collation. You can also set a default collation on a collection.

---

## 16. Explaining Queries

`explain()` shows how MongoDB runs a query.

```js
db.users.find({ age: { $gt: 30 } }).explain("executionStats").executionStats
// { nReturned: 3, totalDocsExamined: 5, ... }
```

| Field | Meaning |
|---|---|
| `winningPlan.stage` | `COLLSCAN` (full scan) or `IXSCAN`/`FETCH` (index) |
| `nReturned` | Documents returned |
| `totalKeysExamined` | Index keys read |
| `totalDocsExamined` | Documents read |

A healthy query has `totalDocsExamined` close to `nReturned`. Here 5 documents were read to return 3: a collection scan, because there is no index on `age`. The performance note digs deeper.

---

## 17. Common Mistakes

| Mistake | Fix |
|---|---|
| Two conditions on the same key in one object literal | Combine operators in one object, or use `$and` |
| `{ field: { $ne: x } }` returning documents lacking the field | Add `$exists: true` |
| Range conditions on an array expecting same-element semantics | Use `$elemMatch` |
| `$size` with a range | Store a length field, or `$expr` |
| Exact subdocument match with fields in another order | Use dot notation |
| `skip` for deep pagination | Use keyset pagination |
| `sort` without an index on large collections | Add a matching index |
| `$where` for filtering | `$expr` or normal operators |
| Unanchored or case-insensitive regex on large data | Text index, Atlas Search, collation index |
| Forgetting `.toArray()` in scripts | A cursor is not an array |
| Comparing ObjectId to a string | Convert to ObjectId |
| Mixed include/exclude projection | Choose one (except `_id`) |
| Expecting `find` to return in insertion order | Always `sort` explicitly |
| `toArray()` on millions of documents | Iterate the cursor in batches |

---

## Quick Cheat Sheet

```js
// Comparison
{ f: v }  { f: { $eq: v } }  $ne  $gt  $gte  $lt  $lte
{ f: { $in: [..] } }   { f: { $nin: [..] } }

// Logical
{ $and: [ {..}, {..} ] }  { $or: [ ... ] }  { $nor: [ ... ] }  { f: { $not: { $gt: 1 } } }

// Element / evaluation
{ f: { $exists: true } }   { f: { $type: "string" } }
{ $expr: { $gt: ["$a", "$b"] } }   { f: { $mod: [2, 0] } }   { f: /^abc/i }

// Arrays
{ tags: "vip" }  { tags: { $all: [a, b] } }  { tags: { $size: 2 } }
{ items: { $elemMatch: { sku: 1, qty: { $gt: 1 } } } }   { "tags.0": "vip" }

// Embedded
{ "address.city": "Pune" }

// Projection
find(f, { a: 1, b: 1, _id: 0 })   { arr: { $slice: 2 } }   { "arr.$": 1 }

// Sort / page
.sort({ a: 1, _id: 1 }).skip(20).limit(10)
{ _id: { $gt: lastId } }          // keyset pagination

// Cursor / counts
.toArray()  .forEach(fn)  .hasNext()/.next()  .batchSize(n)  .maxTimeMS(ms)
db.c.distinct("f", filter)  db.c.countDocuments(filter)  db.c.estimatedDocumentCount()
db.c.find(f).explain("executionStats")
```

---

## Practice Questions

1. Write a query for users aged 30 to 40 inclusive who live in Delhi.
2. Why does `{ age: { $gt: 20 }, age: { $lt: 30 } }` give the wrong result in the shell?
3. What does `{ tags: ["early", "vip"] }` match, compared with `{ tags: { $all: ["early", "vip"] } }`?
4. You want orders that contain sku 105 with quantity at least 2 on the same line. Which operator is needed?
5. Why does `db.products.find({ ratings: { $gt: 4, $lt: 5 } })` return Laptop?
6. How do you return only the first two ratings of each product, without `_id`?
7. Why is `skip(100000)` a poor pagination strategy, and what is the alternative?
8. What is the difference between `countDocuments` and `estimatedDocumentCount`?
9. Which users are returned by `{ "address.city": { $ne: "Pune" } }` and why is John included?
10. What order does MongoDB apply `sort`, `skip` and `limit`, regardless of how they are chained?

<details>
<summary>Answers</summary>

1. `db.users.find({ age: { $gte: 30, $lte: 40 }, city: "Delhi" })` returns Ravi (35) and Zoya (31).
2. A JS object literal cannot have two `age` keys; the second overwrites the first so only `age < 30` is applied. Write `{ age: { $gt: 20, $lt: 30 } }` or use `$and`.
3. `{ tags: ["early","vip"] }` is an exact array match (same elements and order); it matched no user because Asha's tags are `["vip","early"]`. `$all` matches any array containing both values in any order, so it returns Asha.
4. `$elemMatch`: `db.orders.find({ items: { $elemMatch: { sku: 105, qty: { $gte: 2 } } } })` (order 1004).
5. For arrays each condition can be satisfied by a different element. In `[5, 4, 4]`, 5 is `> 4` and 4 is `< 5`. Use `$elemMatch` to require one element to satisfy both.
6. `db.products.find({}, { _id: 0, name: 1, ratings: { $slice: 2 } })`.
7. The server still walks over the skipped entries so it gets slower with depth, and concurrent inserts shift pages. Use keyset pagination: `{ _id: { $gt: lastSeenId } }` with `sort({ _id: 1 }).limit(n)`.
8. `countDocuments(filter)` counts exactly (scans index or documents, accepts a filter). `estimatedDocumentCount()` reads collection metadata: very fast but approximate, with no filter.
9. Ravi, Meera, John and Zoya. `$ne` also matches documents where the field is missing, and John has no `address`. Add `address: { $exists: true }` to exclude him.
10. Sort first, then skip, then limit.

</details>
