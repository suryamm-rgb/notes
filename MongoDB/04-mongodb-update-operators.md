# MongoDB Update Operators

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How Update Operators Work](#1-how-update-operators-work)
2. [set and unset](#2-set-and-unset)
3. [inc and mul](#3-inc-and-mul)
4. [min and max](#4-min-and-max)
5. [rename](#5-rename)
6. [currentDate and setOnInsert](#6-currentdate-and-setoninsert)
7. [Array Updates: push](#7-array-updates-push)
8. [Array Updates: addToSet](#8-array-updates-addtoset)
9. [Array Updates: pull, pullAll and pop](#9-array-updates-pull-pullall-and-pop)
10. [The Positional Operator](#10-the-positional-operator)
11. [All Elements and Filtered Positional Operators](#11-all-elements-and-filtered-positional-operators)
12. [arrayFilters in Depth](#12-arrayfilters-in-depth)
13. [Updating Embedded Documents](#13-updating-embedded-documents)
14. [Pipeline Updates](#14-pipeline-updates)
15. [Conflicts and Rules](#15-conflicts-and-rules)
16. [Practical Recipes](#16-practical-recipes)
17. [Common Mistakes](#17-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

> Every output was produced on a real `mongod` 8.3.4 using the `shop` dataset from the introduction note. The examples change data as they go, so each section states what it starts from; reset with `seed.js` whenever you want a clean copy.

---

## 1. How Update Operators Work

An update document says **how** to change matched documents, instead of replacing them. It is made of operators, each holding the fields it applies to.

```js
db.users.updateOne(
  { _id: 1 },                                   // filter: which document
  { $set: { age: 29 }, $inc: { logins: 1 } }    // update: what to do
)
```

- The change is **atomic per document**: other operations see all of it or none.
- Fields not mentioned are left untouched.
- Several operators can appear in one update, as long as they do not target the **same path**.
- Operators exist for fields, numbers, arrays, and timestamps.

| Category | Operators |
|---|---|
| Fields | `$set`, `$unset`, `$rename`, `$setOnInsert`, `$currentDate` |
| Numbers | `$inc`, `$mul`, `$min`, `$max` |
| Arrays | `$push`, `$addToSet`, `$pull`, `$pullAll`, `$pop` |
| Array modifiers | `$each`, `$position`, `$slice`, `$sort` |
| Array positions | `$`, `$[]`, `$[<identifier>]` with `arrayFilters` |
| Bitwise | `$bit` |

Updates can also be written as an **aggregation pipeline** (section 14) for computed changes.

---

## 2. set and unset

### `$set`

Sets the value of a field. Creates it if it does not exist.

```js
db.users.updateOne({ _id: 1 }, { $set: { age: 29, "address.zip": "411002", phone: "999" } })
// matchedCount: 1, modifiedCount: 1

db.users.findOne({ _id: 1 })
// { _id: 1, name: 'Asha', email: 'asha@example.com', age: 29, city: 'Pune',
//   tags: [ 'vip', 'early' ], active: true,
//   address: { city: 'Pune', zip: '411002' },    <- only zip changed
//   phone: '999' }                                <- new field appended
```

### Creating nested structure

`$set` with a dotted path creates every missing level.

```js
db.users.updateOne({ _id: 4 }, { $set: { "address.city": "Pune", "prefs.theme.dark": true } })
db.users.findOne({ _id: 4 })
// { _id: 4, name: 'John', email: 'john@example.com', age: 19, city: 'Pune',
//   tags: [], active: true,
//   address: { city: 'Pune' },
//   prefs: { theme: { dark: true } } }
```

### Setting the whole embedded document replaces it

```js
db.users.updateOne({ _id: 5 }, { $set: { address: { zip: "1" } } })
db.users.findOne({ _id: 5 }).address
// { zip: '1' }        <- the old "city" field inside address is gone
```

Use dotted paths (`"address.zip"`) to change part of a subdocument and keep the rest.

### Setting array elements by index

```js
db.products.updateOne({ _id: 101 }, { $set: { "tags.1": "office" } })
db.products.findOne({ _id: 101 }).tags
// [ 'computer', 'office' ]

// writing past the end pads with nulls
db.products.updateOne({ _id: 103 }, { $set: { "tags.4": "x" } })
db.products.findOne({ _id: 103 }).tags
// [ 'office', 'wood', null, null, 'x' ]
```

### `$unset`

Removes a field. The value you give (`""`, `1`) is ignored.

```js
db.users.updateOne({ _id: 1 }, { $unset: { phone: "", tags: 1 } })
db.users.findOne({ _id: 1 })
// { _id: 1, name: 'Asha', email: 'asha@example.com', age: 29, city: 'Pune',
//   active: true, address: { city: 'Pune', zip: '411002' } }
```

On an **array element**, `$unset` sets it to `null` instead of removing it (the array keeps its length):

```js
db.products.updateOne({ _id: 103 }, { $unset: { "tags.0": 1 } })
db.products.findOne({ _id: 103 }).tags
// [ null, 'wood', null, null, 'x' ]

// remove the nulls afterwards
db.products.updateOne({ _id: 103 }, { $pull: { tags: null } })
db.products.findOne({ _id: 103 }).tags
// [ 'wood', 'x' ]
```

### Set a field to `null` vs `$unset`

| `{ $set: { f: null } }` | `{ $unset: { f: "" } }` |
|---|---|
| Field exists with value null | Field removed entirely |
| `{ f: { $exists: true } }` matches | Does not match |

---

## 3. inc and mul

### `$inc`

Adds a number (negative to subtract). If the field is missing it is created with that value.

```js
db.products.updateOne({ _id: 101 }, { $inc: { stock: -2, price: 100 } })
db.products.updateOne({ _id: 101 }, { $inc: { views: 1 } })      // "views" did not exist
db.products.findOne({ _id: 101 }, { stock: 1, price: 1, views: 1 })
// { _id: 101, price: 55100, stock: 10, views: 1 }
```

Nested counters work through dot notation, creating the path as needed:

```js
db.users.updateOne({ _id: 1 }, { $inc: { "stats.logins": 1 } })
db.users.updateOne({ _id: 1 }, { $inc: { "stats.logins": 1 } })
db.users.findOne({ _id: 1 }).stats
// { logins: 2 }
```

On a non-numeric field it fails:

```js
db.products.updateOne({ _id: 101 }, { $inc: { name: 1 } })
// Cannot apply $inc to a value of non-numeric type. {_id: 101} has the field 'name' of non-numeric type string
```

Important properties:

- `$inc` is **atomic**; concurrent increments never lose updates. This is why counters use it rather than read-modify-write.
- `$inc` is **not idempotent**: retrying it applies it twice.
- It can promote types: int to long on overflow, int to double when you add a fractional value (see the data types note).

### `$mul`

Multiplies the field.

```js
db.products.updateOne({ _id: 102 }, { $mul: { price: 0.9 } })        // 20000 * 0.9
db.products.updateOne({ _id: 102 }, { $mul: { newf: 5 } })           // field did not exist
db.products.findOne({ _id: 102 }, { price: 1, newf: 1 })
// { _id: 102, price: 18000, newf: 0 }
```

A missing field is created as **0** (0 multiplied by anything), not as the multiplier. Remember that when using `$mul` on optional fields.

### Applying changes across many documents

```js
db.products.updateMany({ category: "electronics" }, { $mul: { price: 1.1 } })    // 10% increase
db.products.updateMany({ category: "stationery" }, { $inc: { stock: 50 } })
```

---

## 4. min and max

### `$min`

Updates the field **only if the new value is lower** than the current one.

```js
db.products.updateOne({ _id: 103 }, { $min: { price: 8000 }, $max: { stock: 3, peak: 99 } })
db.products.findOne({ _id: 103 }, { price: 1, stock: 1, peak: 1 })
// { _id: 103, price: 7500, stock: 5, peak: 99 }
//   price: 8000 is not lower than 7500 -> unchanged
//   stock: 3 is not higher than 5     -> unchanged
//   peak:  did not exist              -> set to 99
```

```js
db.products.updateOne({ _id: 103 }, { $min: { price: 5000 } })
db.products.findOne({ _id: 103 }, { price: 1 })
// { _id: 103, price: 5000 }          <- lowered
```

### `$max`

Updates only if the new value is **higher**. Works with dates too:

```js
db.users.updateOne({ _id: 1 }, { $max: { lastSeen: new Date("2026-05-01") } })
db.users.updateOne({ _id: 1 }, { $max: { lastSeen: new Date("2026-04-01") } })   // older: ignored
db.users.findOne({ _id: 1 }).lastSeen
// 2026-05-01T00:00:00.000Z
```

### Typical uses

- Track **high score**, **peak value**, **last seen**, **lowest price** in a single atomic step without reading first.
- Safe against out-of-order messages: an old event can never overwrite a newer timestamp.

---

## 5. rename

Renames a field.

```js
db.users.updateMany({}, { $rename: { city: "town" } })
db.users.findOne({ _id: 2 })
// { _id: 2, name: 'Ravi', email: 'ravi@example.com', age: 35, tags: [ 'new' ],
//   active: true, address: { city: 'Delhi', zip: '110001' }, town: 'Delhi' }

db.users.updateMany({}, { $rename: { town: "city" } })     // rename back
```

- The renamed field **moves to the end** of the document.
- If the old field is missing in a document, that document is untouched.
- It works with dotted paths: `{ $rename: { "address.zip": "address.postcode" } }`.
- It cannot rename fields inside arrays of documents; use a pipeline update for that.

Typical use: schema migrations with `updateMany({}, { $rename: { ... } })`.

---

## 6. currentDate and setOnInsert

### `$currentDate`

Sets a field to the **server's** current time.

```js
db.users.updateOne({ _id: 2 }, { $currentDate: { lastLogin: true, ts: { $type: "timestamp" } } })
// lastLogin -> BSON Date, ts -> BSON Timestamp
```

- `true` or `{ $type: "date" }` produces a `Date`.
- `{ $type: "timestamp" }` produces the internal `Timestamp` type.

Use it for `updatedAt` so that all clients share one clock.

### `$setOnInsert`

Used with `upsert: true`. The fields are written **only if the upsert creates a new document**.

```js
db.visits.updateOne(
  { page: "/home" },
  { $inc: { n: 1 }, $setOnInsert: { first: "yes" } },
  { upsert: true }
)
// 1st call: inserted -> { page: '/home', n: 1, first: 'yes' }

db.visits.updateOne(
  { page: "/home" },
  { $inc: { n: 1 }, $setOnInsert: { first: "no" } },
  { upsert: true }
)
db.visits.findOne({}, { _id: 0 })
// { page: '/home', first: 'yes', n: 2 }        <- "first" stayed "yes"
```

Natural use: `createdAt` that must be set once and never overwritten.

```js
{ $set: { name: "Q" }, $setOnInsert: { createdAt: new Date() }, $currentDate: { updatedAt: true } }
```

### Upsert with `_id` in the filter

```js
db.cfg.updateOne({ _id: "theme" }, { $set: { v: "dark" } }, { upsert: true })
db.cfg.findOne()
// { _id: 'theme', v: 'dark' }
```

---

## 7. Array Updates: push

### `$push`: append one element

```js
db.users.updateOne({ _id: 2 }, { $push: { tags: "vip" } })
db.users.findOne({ _id: 2 }).tags
// [ 'new', 'vip' ]
```

If the field does not exist, `$push` creates a new array. If it exists but is **not** an array, it fails:

```js
db.users.updateOne({ _id: 2 }, { $push: { age: 1 } })
// The field 'age' must be an array but is of type int in document {_id: 2}
```

`$push` allows duplicates.

### `$each`: append several

```js
db.users.updateOne({ _id: 2 }, { $push: { tags: { $each: ["a", "b", "c"] } } })
db.users.findOne({ _id: 2 }).tags
// [ 'new', 'vip', 'a', 'b', 'c' ]
```

Without `$each`, `{ $push: { tags: ["a","b"] } }` would add **one element that is itself an array**.

### `$position`: insert at an index

```js
db.users.updateOne({ _id: 2 }, { $push: { tags: { $each: ["first"], $position: 0 } } })
db.users.findOne({ _id: 2 }).tags
// [ 'first', 'new', 'vip', 'a', 'b', 'c' ]
```

`$position` needs `$each`. A negative position counts from the end.

### `$slice`: cap the array size

A positive number keeps the **first** N elements; a negative keeps the **last** N.

```js
db.users.updateOne({ _id: 2 }, { $push: { tags: { $each: ["z1", "z2"], $slice: -4 } } })
db.users.findOne({ _id: 2 }).tags
// [ 'b', 'c', 'z1', 'z2' ]            <- only the last 4 remain
```

This implements a **bounded list** (last 10 notifications, latest 5 logins) without growing documents forever.

### `$sort`: keep the array ordered

```js
// array of numbers
db.products.updateOne({ _id: 105 }, { $push: { ratings: { $each: [1, 2], $sort: -1, $slice: 4 } } })
db.products.findOne({ _id: 105 }).ratings
// [ 5, 5, 4, 3 ]       <- [3,4,5,5,1,2] sorted descending, top 4 kept
```

For arrays of documents, sort by a field:

```js
db.scores.insertOne({ _id: 1, top: [ { n: "a", s: 50 }, { n: "b", s: 70 } ] })
db.scores.updateOne({ _id: 1 }, { $push: { top: {
  $each: [ { n: "c", s: 60 }, { n: "d", s: 90 } ],
  $sort: { s: -1 },
  $slice: 3
} } })
db.scores.findOne().top
// [ { n: 'd', s: 90 }, { n: 'b', s: 70 }, { n: 'c', s: 60 } ]
```

This is the **top-N leaderboard** pattern in a single atomic update.

### Order of modifiers

Whatever order you write them, MongoDB applies: `$each` and `$position` (insert), then `$sort`, then `$slice`.

---

## 8. Array Updates: addToSet

`$addToSet` adds a value **only if it is not already present**, treating the array as a set.

```js
db.users.updateOne({ _id: 3 }, { $addToSet: { tags: "vip" } })     // already there -> no change
const r = db.users.updateOne({ _id: 3 }, { $addToSet: { tags: "gold" } })
r.modifiedCount                                                    // 1
db.users.findOne({ _id: 3 }).tags
// [ 'vip', 'wholesale', 'gold' ]
```

### Several values with `$each`

```js
db.users.updateOne({ _id: 3 }, { $addToSet: { tags: { $each: ["gold", "silver", "vip"] } } })
db.users.findOne({ _id: 3 }).tags
// [ 'vip', 'wholesale', 'gold', 'silver' ]       <- only "silver" was new
```

### Notes

- It is **idempotent**: running it twice gives the same result. That makes it safe to retry.
- For documents it compares the **whole embedded document** (field values and order); two documents that differ in any field are considered different.
- Existing duplicates in the array are not cleaned up.
- The array is not kept in any particular order (new items are appended).

| `$push` | `$addToSet` |
|---|---|
| Always appends | Appends only if absent |
| Supports `$position`, `$sort`, `$slice` | Only `$each` |
| Not idempotent | Idempotent |

---

## 9. Array Updates: pull, pullAll and pop

### `$pull`: remove by value or condition

```js
db.users.updateOne({ _id: 3 }, { $pull: { tags: "gold" } })
db.users.findOne({ _id: 3 }).tags
// [ 'vip', 'wholesale', 'silver' ]
```

With a condition (removes **all** matching elements):

```js
db.products.updateOne({ _id: 101 }, { $pull: { ratings: { $lt: 5 } } })
db.products.findOne({ _id: 101 }).ratings
// [ 5 ]          <- the two 4s were removed
```

With a document condition on an array of documents:

```js
db.orders.updateOne({ _id: 1001 }, { $pull: { items: { sku: 105 } } })
db.orders.findOne({ _id: 1001 }).items
// [ { sku: 101, qty: 1, price: 55000 } ]
```

Conditions on `$pull` apply to each element directly (you write `{ sku: 105 }`, not `$elemMatch`).

### `$pullAll`: remove a list of exact values

```js
db.users.updateOne({ _id: 3 }, { $pullAll: { tags: ["vip", "silver"] } })
db.users.findOne({ _id: 3 }).tags
// [ 'wholesale' ]
```

`$pullAll` takes exact values only (no conditions); `$pull` with `$in` gives similar behaviour with conditions allowed.

### `$pop`: remove the first or last element

`1` removes the **last**, `-1` the **first**.

```js
// tags before: [ 'b', 'c', 'z1', 'z2' ]
db.users.updateOne({ _id: 2 }, { $pop: { tags: 1 } })      // removes 'z2'  -> [ 'b', 'c', 'z1' ]
db.users.updateOne({ _id: 2 }, { $pop: { tags: -1 } })     // removes 'b'   -> [ 'c', 'z1' ]
```

`$pop` on an empty array does nothing. Together with `$push`, it lets an array behave as a **stack** (push/pop last) or a **queue** (push, pop first).

### Removing from nested arrays of documents

```js
db.grades.updateOne({ _id: 1 }, { $pull: { subjects: { name: "sci" } } })
db.grades.findOne().subjects.map(x => x.name)
// [ 'math' ]
```

---

## 10. The Positional Operator

`$` updates **the first array element that matched the query filter**. It stands in for that element's index.

### Array of scalars

```js
// products 102 ratings: [4, 3]
db.products.updateOne({ _id: 102, ratings: 3 }, { $set: { "ratings.$": 2 } })
db.products.findOne({ _id: 102 }).ratings
// [ 4, 2 ]
```

The filter `ratings: 3` identified the element; `ratings.$` refers to it.

### Array of documents

```js
db.orders.updateOne({ _id: 1003, "items.sku": 104 }, { $set: { "items.$.qty": 5 } })
db.orders.findOne({ _id: 1003 }).items
// [ { sku: 103, qty: 1, price: 7500 }, { sku: 104, qty: 5, price: 3200 } ]
```

### Rules and limits

- The array field **must appear in the filter**; `$` uses the position of the first match.
- It updates **only the first** matching element, even when several match. Use `$[<id>]` (below) to update all matches.
- It cannot be used with `upsert` to create a new element.
- With several array fields in the filter, which array `$` refers to is ambiguous. Prefer `$[<id>]`.
- With `$elemMatch` in the filter, `$` points at the first element satisfying the whole `$elemMatch`.

---

## 11. All Elements and Filtered Positional Operators

### `$[]`: all elements

Applies the update to **every element** of the array.

```js
// order 1003 items: qty 1 and 5 -> add 1 to every line item's qty
db.orders.updateOne({ _id: 1003 }, { $inc: { "items.$[].qty": 1 } })
db.orders.findOne({ _id: 1003 }).items
// [ { sku: 103, qty: 2, price: 7500 }, { sku: 104, qty: 6, price: 3200 } ]
```

Across many documents:

```js
db.orders.updateMany({}, { $set: { "items.$[].reviewed": false } })
// matchedCount: 4, modifiedCount: 4
```

### `$[<identifier>]`: elements that match an `arrayFilters` condition

Update only some elements, chosen by a condition you supply in the options.

```js
db.orders.updateOne(
  { _id: 1003 },
  { $set: { "items.$[el].discount": 10 } },
  { arrayFilters: [ { "el.price": { $gt: 5000 } } ] }
)
db.orders.findOne({ _id: 1003 }).items
// [ { sku: 103, qty: 2, price: 7500, discount: 10 },     <- price > 5000: updated
//   { sku: 104, qty: 6, price: 3200 } ]                   <- untouched
```

`el` is an identifier of your choice (lowercase letter first, alphanumeric). Each identifier used in the update must have exactly one filter in `arrayFilters`.

### Scalar arrays

For arrays of plain values the identifier stands for the value itself:

```js
db.products.updateOne(
  { _id: 105 },
  { $set: { "ratings.$[r]": 0 } },
  { arrayFilters: [ { r: { $lt: 3 } } ] }
)
// sets every rating below 3 to 0 (here none qualified, so the array [5, 5, 4, 3] was unchanged)
```

### Comparison

| Syntax | Updates | Needs `arrayFilters` | Needs array in filter |
|---|---|---|---|
| `items.$.qty` | First element matched by the query | No | Yes |
| `items.$[].qty` | All elements | No | No |
| `items.$[el].qty` | Elements matching the filter | Yes | No |

---

## 12. arrayFilters in Depth

### Nested arrays

Each level gets its own identifier and filter.

```js
db.grades.insertOne({ _id: 1, subjects: [
  { name: "math", marks: [40, 90] },
  { name: "sci",  marks: [70, 30] }
] })

db.grades.updateOne(
  { _id: 1 },
  { $set: { "subjects.$[s].marks.$[m]": 50 } },
  { arrayFilters: [ { "s.name": "math" }, { m: { $lt: 50 } } ] }
)
db.grades.findOne().subjects
// [ { name: 'math', marks: [ 50, 90 ] },       <- 40 became 50 (math only)
//   { name: 'sci',  marks: [ 70, 30 ] } ]      <- sci untouched even though 30 < 50
```

### Multiple conditions in one filter

```js
{ arrayFilters: [ { "el.price": { $gt: 1000 }, "el.qty": { $gte: 2 } } ] }
```

All conditions in one filter document apply to the same element (like `$elemMatch`).

### Combine with `updateMany`

```js
db.orders.updateMany(
  { status: "pending" },
  { $set: { "items.$[i].priceChecked": true } },
  { arrayFilters: [ { "i.price": { $gt: 0 } } ] }
)
```

### Error: identifier without a filter

```js
db.orders.updateOne({ _id: 1001 }, { $set: { "items.$[a].x": 1 } }, { arrayFilters: [ { "b.sku": 1 } ] })
// No array filter found for identifier 'a' in path 'items.$[a].x'
```

The identifier in the path (`a`) and in `arrayFilters` (`b`) must match, and a filter that matches no elements is allowed (it simply changes nothing).

### Identifier naming

Must start with a lowercase letter and contain only letters and digits. `el`, `item`, `m1` are fine; `_x`, `El` are not.

### Counting what changed

`modifiedCount` reports documents changed, not elements. Check with a follow-up query when the number of updated elements matters.

---

## 13. Updating Embedded Documents

### Update one field of a subdocument

```js
db.users.updateOne({ _id: 1 }, { $set: { "address.zip": "411002" } })
```

### Increment a nested counter

```js
db.users.updateOne({ _id: 1 }, { $inc: { "stats.logins": 1 } })
```

### Remove a nested field

```js
db.users.updateOne({ _id: 1 }, { $unset: { "address.zip": "" } })
```

### Merge an object

There is no `$merge` operator in classic updates, but a pipeline update can do it:

```js
db.rw.insertOne({ _id: 1, a: { x: 1, y: 2 }, z: 3 })
db.rw.updateOne({ _id: 1 }, [ { $replaceWith: { $mergeObjects: ["$a", { z: "$z" }] } } ])
db.rw.findOne()
// { _id: 1, x: 1, y: 2, z: 3 }          <- "a" was flattened into the top level
```

### Replace vs partial update

| Update | Effect |
|---|---|
| `{ $set: { address: { zip: "1" } } }` | Replaces the whole subdocument |
| `{ $set: { "address.zip": "1" } }` | Changes just zip |

---

## 14. Pipeline Updates

Since MongoDB 4.2, the update argument can be an **array of aggregation stages**. That lets the new value depend on other fields of the same document (something classic operators cannot do).

Supported stages: `$set` (alias `$addFields`), `$unset`, `$replaceRoot`/`$replaceWith`, and `$project` (alias for including/excluding fields).

### Compute a field from others

```js
db.orders.updateOne({ _id: 1002 }, [
  { $set: { total2: { $multiply: ["$total", 1.18] }, statusUpper: { $toUpper: "$status" } } }
])
db.orders.findOne({ _id: 1002 }, { total2: 1, statusUpper: 1 })
// { _id: 1002, total2: 23600, statusUpper: 'PENDING' }
```

### Build a field from several others

```js
db.users.updateMany({}, [
  { $set: { displayName: { $concat: ["$name", " (", { $ifNull: ["$city", "n/a"] }, ")"] } } }
])
// displayName values: 'Asha (Pune)', 'Ravi (Delhi)', 'Meera (Mumbai)', 'John (Pune)', 'Zoya (Delhi)', ...
```

### Conditional values

```js
db.products.updateMany({}, [
  { $set: { level: { $switch: {
      branches: [
        { case: { $lte: ["$stock", 0] }, then: "out" },
        { case: { $lt:  ["$stock", 10] }, then: "low" }
      ],
      default: "ok"
  } } } }
])
// Laptop 10 -> ok, Phone 40 -> ok, Desk 5 -> low, Chair 0 -> out, Notebook 300 -> ok
```

### Unset in a pipeline

```js
db.users.updateMany({}, [ { $unset: ["displayName"] } ])
```

### Append to an array computed from the document

```js
db.users.updateOne({ _id: 1 }, [
  { $set: { log: { $concatArrays: [ { $ifNull: ["$log", []] }, ["login"] ] } } }
])
db.users.findOne({ _id: 1 }).log
// [ 'login' ]
```

### Several stages run in order

```js
db.orders.updateMany({}, [
  { $set: { subtotal: { $sum: "$items.price" } } },
  { $set: { tax: { $multiply: ["$subtotal", 0.18] } } },
  { $set: { grand: { $add: ["$subtotal", "$tax"] } } }
])
```

Each stage sees the result of the previous one.

### When to use pipeline updates

- New value depends on other fields or on the old value in a non-trivial way.
- Type conversions in migrations (`$toDouble`, `$toDate`).
- Conditional updates in a single statement.

### Differences from operator updates

| Operator update | Pipeline update |
|---|---|
| `$push`, `$pull`, `$inc` ... | Express with `$concatArrays`, `$filter`, `$add` ... |
| Not allowed to combine with a pipeline | The whole argument must be an array |
| Simpler and often faster | More expressive |
| Supports `arrayFilters` | Does not support `arrayFilters` (use `$map`/`$filter`) |

---

## 15. Conflicts and Rules

### The same path twice is a conflict

```js
db.users.updateOne({ _id: 1 }, { $set: { age: 1 }, $inc: { age: 1 } })
// Updating the path 'age' would create a conflict at 'age'
```

### A parent and its child together conflict

```js
db.users.updateOne({ _id: 1 }, { $set: { address: {}, "address.city": "X" } })
// Updating the path 'address.city' would create a conflict at 'address'
```

### `_id` is immutable

```js
db.users.updateOne({ _id: 1 }, { $set: { _id: 50 } })
// Performing an update on the path '_id' would modify the immutable field '_id'
```

To change an `_id`, insert a copy with the new `_id` and delete the old document.

### Operator arguments must be non-empty documents

`{ $set: {} }` is allowed in modern versions (a no-op), but passing something that is not a document is an error.

### Shard key fields

In a sharded collection, updating a shard key value has extra restrictions (it needs a retryable write or transaction and the full key in the filter on older versions).

### Order of fields

Existing fields keep their position after an update; new fields are appended; renamed fields move to the end.

---

## 16. Practical Recipes

### Safe stock decrement

```js
db.products.updateOne({ _id: 101, stock: { $gte: 1 } }, { $inc: { stock: -1 } })
// check matchedCount: 0 means out of stock
```

### Upsert counter

```js
db.visits.updateOne({ page: "/home" }, { $inc: { n: 1 } }, { upsert: true })
```

### Add a tag only once

```js
db.users.updateOne({ _id: 1 }, { $addToSet: { tags: "vip" } })
```

### Keep the last 5 events

```js
db.users.updateOne({ _id: 1 }, { $push: { events: { $each: [ { t: new Date(), a: "login" } ], $sort: { t: -1 }, $slice: 5 } } })
```

### Soft delete and restore

```js
db.users.updateOne({ _id: 3 }, { $set: { deletedAt: new Date() } })
db.users.updateOne({ _id: 3 }, { $unset: { deletedAt: "" } })
```

### Touch `updatedAt` on each change

```js
db.users.updateOne({ _id: 1 }, { $set: { age: 30 }, $currentDate: { updatedAt: true } })
```

### Add a field to every document (migration)

```js
db.users.updateMany({ verified: { $exists: false } }, { $set: { verified: false } })
```

### Update a line item inside an order

```js
db.orders.updateOne({ _id: 1003, "items.sku": 104 }, { $inc: { "items.$.qty": 1 } })
```

### Mark all shipped orders' items as dispatched

```js
db.orders.updateMany(
  { status: "shipped" },
  { $set: { "items.$[].dispatched": true } }
)
```

---

## 17. Common Mistakes

| Mistake | Fix |
|---|---|
| Passing a plain document (no operator) to `updateOne` | Use `$set`, or `replaceOne` to replace |
| `$set` of a whole subdocument to change one field | Use the dotted path |
| `$push` of an array without `$each` | Add `$each` or you nest an array |
| Expecting `$unset` on an array index to delete the element | It sets `null`; follow with `$pull: { field: null }` |
| Forgetting that `$mul` on a missing field creates `0` | Initialise the field first |
| Using `$` when several elements match | It only updates the first; use `$[id]` with `arrayFilters` |
| Using `$` without the array in the filter | Include the array field in the query |
| Same path in two operators | Merge into one operator or two updates |
| Using `$inc` in retried writes | Not idempotent; design for it, or use `$set` and unique request ids |
| Unbounded `$push` | Add `$slice` or move items into their own collection |
| `$pull` with `$elemMatch` for simple conditions | `$pull` conditions already apply per element |
| Mixing pipeline and operator syntax in one update | Choose one form |
| Not checking `modifiedCount` vs `matchedCount` | `modifiedCount: 0` can mean "no change needed" |
| Updating `_id` | Not allowed; insert new, delete old |

---

## Quick Cheat Sheet

```js
// Fields
{ $set:   { a: 1, "x.y": 2 } }        { $unset: { a: "" } }
{ $rename:{ old: "new" } }            { $currentDate: { t: true } }
{ $setOnInsert: { createdAt: new Date() } }          // with upsert

// Numbers
{ $inc: { n: 1 } }   { $mul: { price: 1.1 } }   { $min: { low: v } }   { $max: { high: v } }

// Arrays
{ $push:     { a: v } }
{ $push:     { a: { $each: [..], $position: 0, $sort: -1, $slice: 5 } } }
{ $addToSet: { a: v } }   { $addToSet: { a: { $each: [..] } } }
{ $pull:     { a: v } }   { $pull: { a: { $lt: 5 } } }   { $pull: { items: { sku: 1 } } }
{ $pullAll:  { a: [v1, v2] } }
{ $pop:      { a: 1 } }   // 1 = last, -1 = first

// Positions
{ $set: { "arr.$": v } }                       filter must include arr; first match
{ $set: { "arr.$[].f": v } }                   all elements
{ $set: { "arr.$[e].f": v } }, { arrayFilters: [ { "e.f": { $gt: 1 } } ] }

// Pipeline update (array argument)
db.c.updateMany({}, [ { $set: { total: { $add: ["$a", "$b"] } } }, { $unset: ["tmp"] } ])
```

| Need | Use |
|---|---|
| Change a value | `$set` |
| Counter | `$inc` |
| Keep the highest/lowest | `$max` / `$min` |
| Add to a list once | `$addToSet` |
| Top N list | `$push` with `$each`, `$sort`, `$slice` |
| One matched array element | `$` |
| All array elements | `$[]` |
| Some array elements | `$[id]` + `arrayFilters` |
| Value from other fields | Pipeline update |

---

## Practice Questions

1. What is the difference between `{ $set: { address: { zip: "1" } } }` and `{ $set: { "address.zip": "1" } }`?
2. What happens when you run `$mul` on a field that does not exist?
3. What does `$min: { price: 8000 }` do when the current price is 7500?
4. How do you add the tags `"a"`, `"b"` to an array in one update without nesting an array?
5. Write an update that keeps only the last 3 login events in an array while adding a new one.
6. What is the difference between `$push` and `$addToSet` regarding retries?
7. When does `$unset` on `"tags.0"` not shrink the array, and how do you remove the leftover?
8. Explain the three positional forms `$`, `$[]` and `$[id]`.
9. Write an update that sets `discount: 10` on every item priced above 5000 in order 1003.
10. When must you use a pipeline update instead of `$set`?

<details>
<summary>Answers</summary>

1. The first **replaces the entire subdocument** (other fields such as `city` are lost); the second changes only `zip` and keeps everything else.
2. The field is created with value `0` (a missing field is treated as 0 and multiplied).
3. Nothing: `$min` updates only if the new value is lower; 8000 is not lower than 7500 so the price stays 7500.
4. `db.users.updateOne({ _id: 2 }, { $push: { tags: { $each: ["a", "b"] } } })`. Without `$each` you would add a single element that is the array `["a","b"]`.
5. `db.users.updateOne({ _id: 1 }, { $push: { logins: { $each: [new Date()], $slice: -3 } } })`. A negative `$slice` keeps the last 3.
6. `$push` appends every time, so a retry duplicates the element. `$addToSet` adds only when absent, so repeating it is harmless (idempotent).
7. `$unset` on an array element always sets it to `null` and leaves the length unchanged. Remove the nulls with `$pull: { tags: null }`.
8. `$` updates the first element matched by the query filter (array field must be in the filter). `$[]` updates every element. `$[id]` updates the elements that satisfy the matching condition in `arrayFilters`.
9. `db.orders.updateOne({ _id: 1003 }, { $set: { "items.$[el].discount": 10 } }, { arrayFilters: [ { "el.price": { $gt: 5000 } } ] })`.
10. When the new value is computed from other fields of the same document (for example `total = price * qty`), needs conditionals (`$cond`, `$switch`), or requires type conversion, since classic operators can only use constant values.

</details>
