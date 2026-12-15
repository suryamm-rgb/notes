# MongoDB Data Types and BSON

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [BSON Type Overview](#1-bson-type-overview)
2. [ObjectId](#2-objectid)
3. [Strings](#3-strings)
4. [Numbers: int, long, double and Decimal128](#4-numbers-int-long-double-and-decimal128)
5. [Dates and Timestamps](#5-dates-and-timestamps)
6. [Booleans](#6-booleans)
7. [Arrays](#7-arrays)
8. [Embedded Documents](#8-embedded-documents)
9. [Null, Missing and Undefined](#9-null-missing-and-undefined)
10. [Binary Data](#10-binary-data)
11. [UUID](#11-uuid)
12. [Other Types](#12-other-types)
13. [Type Checks and Conversion](#13-type-checks-and-conversion)
14. [Comparison and Sort Order Across Types](#14-comparison-and-sort-order-across-types)
15. [Size Limits and Field Names](#15-size-limits-and-field-names)
16. [Pitfalls](#16-pitfalls)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

> Outputs below come from a real `mongod` 8.3.4 session with `mongosh`. Dates are shown in UTC. The `shop` dataset is the one defined in the introduction note.

---

## 1. BSON Type Overview

MongoDB stores values as **BSON** types. Each type has a name and a numeric code you can use in `$type`.

| Type | Alias (string) | Number | Shell example |
|---|---|---|---|
| Double | `"double"` | 1 | `5.5` |
| String | `"string"` | 2 | `"Asha"` |
| Object (embedded doc) | `"object"` | 3 | `{ city: "Pune" }` |
| Array | `"array"` | 4 | `[1, 2, 3]` |
| Binary data | `"binData"` | 5 | `BinData(0, "SGVsbG8=")` |
| ObjectId | `"objectId"` | 7 | `ObjectId()` |
| Boolean | `"bool"` | 8 | `true` |
| Date | `"date"` | 9 | `new Date()`, `ISODate()` |
| Null | `"null"` | 10 | `null` |
| Regular expression | `"regex"` | 11 | `/ab+c/i` |
| 32-bit integer | `"int"` | 16 | `NumberInt(7)`, `Int32(7)` |
| Timestamp | `"timestamp"` | 17 | `Timestamp(...)` |
| 64-bit integer | `"long"` | 18 | `Long("9007199254740993")` |
| Decimal128 | `"decimal"` | 19 | `Decimal128("19.99")` |
| MinKey / MaxKey | `"minKey"` / `"maxKey"` | -1 / 127 | `MinKey()`, `MaxKey()` |

There is also a pseudo-alias `"number"` that matches int, long, double and decimal together.

---

## 2. ObjectId

`ObjectId` is the default type of `_id`. It is a 12-byte value shown as 24 hexadecimal characters.

```js
const oid = new ObjectId("65a1b2c3d4e5f6a7b8c9d0e1")
```

### Structure (12 bytes)

| Bytes | Content |
|---|---|
| 4 | Timestamp in seconds since the Unix epoch |
| 5 | Random value, unique per process (machine) |
| 3 | Incrementing counter, starting from a random value |

Because the leading bytes are a timestamp, ObjectIds created over time sort roughly by creation time and are generated without a central coordinator.

### Useful methods

```js
oid.toString()           // '65a1b2c3d4e5f6a7b8c9d0e1'
oid.toHexString()        // '65a1b2c3d4e5f6a7b8c9d0e1'
oid.getTimestamp()       // 2024-01-12T21:44:35.000Z
typeof oid               // 'object'
JSON.stringify({ id: oid })   // '{"id":"65a1b2c3d4e5f6a7b8c9d0e1"}'
ObjectId.isValid("65a1b2c3d4e5f6a7b8c9d0e1")   // true
ObjectId.isValid("xyz")                          // false
```

You can therefore find out **when** a document was created from its `_id`, without a separate `createdAt` field (second resolution only; do not rely on it for business logic).

### Comparing ObjectIds

```js
const a = new ObjectId(), b = new ObjectId()
a.equals(b)                              // false
a.equals(new ObjectId(a.toString()))     // true
```

Use `.equals()` in application code. Comparing with `==` compares object references, not values.

### Strings are not ObjectIds

```js
const id = db.t.insertOne({ a: 1 }).insertedId

db.t.countDocuments({ _id: id.toString() })   // 0   (string does not match the ObjectId)
db.t.countDocuments({ _id: id })              // 1
```

This is the most frequent cause of "my query returns nothing". When an id arrives from a URL (always a string), convert it: `new ObjectId(req.params.id)` in Node.js.

### Custom `_id`

Choose your own `_id` when there is a natural key; use `ObjectId` (default) otherwise.

| `_id` choice | Pros | Cons |
|---|---|---|
| ObjectId | Compact (12 bytes), time-ordered, no coordination | Reveals creation time; not human friendly |
| Integer | Small, easy to read | Needs a safe generator (counters) |
| String (slug, email) | Meaningful | Longer index; must stay unique and immutable |
| UUID | Globally unique, no coordination | 16 bytes, random order hurts index locality |

---

## 3. Strings

Strings are UTF-8.

```js
db.users.insertOne({ name: "Zoë", city: "München", note: "日本語" })
```

- Case sensitive: `"asha"` does not equal `"Asha"`.
- Comparison and sorting use **binary UTF-8 order** by default (all uppercase before lowercase). Use a **collation** for language-aware ordering and case-insensitive matching.

```js
// default
db.users.find({ name: "asha" })                                  // no match
// case-insensitive using collation strength 2
db.users.find({ name: "asha" }).collation({ locale: "en", strength: 2 })
// [ { _id: 1, name: 'Asha', ... } ]
```

### Numbers stored as strings sort differently

```js
db.sn.insertMany([{ v: "10" }, { v: "9" }, { v: 10 }, { v: 9 }])
db.sn.find({}, { _id: 0 }).sort({ v: 1 })
// 9, 10, "10", "9"
```

Numbers sort before strings, and strings sort character by character, so `"10"` comes before `"9"`. Store numbers as numbers.

### String size

A string is bounded by the 16 MiB document limit. Very long strings belong in GridFS or object storage.

---

## 4. Numbers: int, long, double and Decimal128

MongoDB has **four** numeric types.

| Type | Size | Range | Use |
|---|---|---|---|
| `int` (int32) | 4 bytes | -2,147,483,648 to 2,147,483,647 | Counters, small whole numbers |
| `long` (int64) | 8 bytes | about ±9.22 × 10^18 | Large whole numbers, ids, byte counts |
| `double` | 8 bytes | IEEE-754 floating point | Measurements, scientific values |
| `decimal` (Decimal128) | 16 bytes | 34 digits of precision | **Money** and exact decimals |

### What mongosh stores by default

```js
db.n.insertOne({
  _id: 1,
  a: 5,                              // whole number that fits 32 bits
  b: Int32(5),
  c: Long("9007199254740993"),
  d: 5.5,
  e: Decimal128("19.99"),
  f: NumberInt(7),
  g: NumberLong("8")
})

db.n.aggregate([{ $project: {
  a: { $type: "$a" }, b: { $type: "$b" }, c: { $type: "$c" },
  d: { $type: "$d" }, e: { $type: "$e" }, f: { $type: "$f" }, g: { $type: "$g" } } }])
// { _id: 1, a: 'int', b: 'int', c: 'long', d: 'double', e: 'decimal', f: 'int', g: 'long' }
```

So in `mongosh`:

- A whole number that fits 32 bits is stored as **int**.
- A number with a fractional part is a **double**.
- To force a type use `Int32()`, `Long("...")`, `Decimal128("...")`.

Document view:

```js
db.n.findOne()
// { _id: 1, a: 5, b: 5, c: Long('9007199254740993'), d: 5.5,
//   e: Decimal128('19.99'), f: 7, g: Long('8') }
```

In **Node.js** and **JavaScript** generally, every number is a double; integers are sent as int32 if they fit, otherwise as double (use `Long` for big integers). In **Python**, `int` becomes int32 or int64 depending on size, and `float` becomes double.

### Floating point precision

```js
0.1 + 0.2
// 0.30000000000000004
```

Summing doubles in the database has the same issue; summing `Decimal128` is exact:

```js
db.m.insertMany([{ _id: 1, p: Decimal128("0.1") }, { _id: 2, p: Decimal128("0.2") }])
db.m.aggregate([{ $group: { _id: null, t: { $sum: "$p" } } }])
// [ { _id: null, t: Decimal128('0.3') } ]

db.m.insertMany([{ _id: 3, p: 0.1 }, { _id: 4, p: 0.2 }])
db.m.aggregate([{ $match: { _id: { $in: [3, 4] } } }, { $group: { _id: null, t: { $sum: "$p" } } }])
// [ { _id: null, t: 0.30000000000000004 } ]
```

### Money

Two accepted approaches:

1. **Decimal128** for amounts (`Decimal128("199.99")`). Exact, but slightly larger and slower, and drivers return special objects.
2. **Integers of the smallest unit** (store 19999 paise or cents). Compact and exact; format when displaying.

Never store money as a plain double.

### Automatic type promotion in updates

```js
db.ov.insertOne({ _id: 1, v: Int32(2147483647) })
db.ov.updateOne({ _id: 1 }, { $inc: { v: 1 } })
db.ov.aggregate([{ $project: { v: 1, t: { $type: "$v" } } }])
// [ { _id: 1, v: Long('2147483648'), t: 'long' } ]
```

An `int` overflowing under `$inc` is promoted to `long`. Mixing in a double changes the type to double:

```js
db.ov.insertOne({ _id: 2, v: 5 })
db.ov.updateOne({ _id: 2 }, { $inc: { v: 1.5 } })
db.ov.findOne({ _id: 2 })
// { _id: 2, v: 6.5 }
```

### Large integers in JavaScript

A JavaScript number is exact only up to 2^53 (9,007,199,254,740,992).

```js
db.bl.insertOne({ _id: 1, v: 9007199254740993 })   // typed as a JS number
db.bl.findOne().v
// 9007199254740992       <- off by one, precision lost
```

Use `Long("9007199254740993")` (string argument) to keep full precision. Passing a number to `NumberLong(...)` prints a warning for exactly this reason.

### Comparisons across numeric types

All numeric types compare by **numeric value**: `{ v: 5 }` matches int 5, long 5 and double 5.0 alike. `$type` distinguishes them only when you ask.

---

## 5. Dates and Timestamps

### Date

A BSON `Date` is a 64-bit integer of milliseconds since 1970-01-01 UTC. It is always UTC internally; the shell prints it in ISO form.

```js
db.d.insertOne({
  _id: 1,
  a: new Date("2026-03-15T10:30:00Z"),
  b: new Date(2026, 2, 15),            // local time, months are 0-based!
  c: "2026-03-15",                      // a STRING, not a date
  e: ISODate("2026-03-15T10:30:00Z")
})

db.d.findOne()
// { _id: 1,
//   a: 2026-03-15T10:30:00.000Z,
//   b: 2026-03-14T18:30:00.000Z,       <- shifted by the machine's time zone (IST, +05:30)
//   c: '2026-03-15',
//   e: 2026-03-15T10:30:00.000Z }
```

Key points:

- `new Date("2026-03-15")` (date only) is interpreted as **UTC midnight**.
- `new Date(2026, 2, 15)` uses the **local time zone** and months from 0 (2 is March). Avoid it; prefer ISO strings with `Z`.
- Always store a real `Date`, not a string, so that range queries, sorting and date operators work.

```js
db.d.aggregate([{ $project: { a: { $type: "$a" }, c: { $type: "$c" } } }])
// [ { _id: 1, a: 'date', c: 'string' } ]
```

### Querying date ranges

Use `$gte` (inclusive start) and `$lt` (exclusive end):

```js
db.orders.find(
  { createdAt: { $gte: new Date("2026-02-01"), $lt: new Date("2026-03-01") } },
  { _id: 1 }
)
// [ { _id: 1002 } ]
```

The half-open interval `[start, end)` is the safest pattern: it never double-counts midnight.

### JavaScript Date methods

```js
const d = new Date("2026-03-15T10:30:00Z")
d.getUTCFullYear()   // 2026
d.getTime()          // 1773570600000   (milliseconds)
d.toISOString()      // '2026-03-15T10:30:00.000Z'
```

### Formatting in the database

```js
db.orders.aggregate([
  { $project: { m: { $dateToString: { format: "%Y-%m", date: "$createdAt" } } } },
  { $limit: 2 }
])
// [ { _id: 1001, m: '2026-01' }, { _id: 1002, m: '2026-02' } ]
```

Other helpers: `$year`, `$month`, `$dayOfWeek`, `$dateAdd`, `$dateDiff`, `$dateTrunc`, `$toDate`.

### Current time

```js
new Date()                                         // client clock
db.c.updateOne(f, { $currentDate: { updatedAt: true } })   // server clock
```

`$currentDate` uses the server time, which is good when client clocks may drift.

### Timestamp (internal type)

`Timestamp` is a special 64-bit value (seconds plus an ordinal counter) used internally, for example in the oplog. Do **not** use it for your own dates; use `Date`.

```js
Timestamp({ t: 1700000000, i: 1 }).toString()
// '7301444403200000001'
```

A field with `$currentDate: { ts: { $type: "timestamp" } }` stores this type.

---

## 6. Booleans

`true` and `false`.

```js
db.users.find({ active: false }, { name: 1 })
// [ { _id: 3, name: 'Meera' } ]
```

Tips:

- Only the boolean `true` equals `true`. The string `"true"` and the number `1` do not match `{ active: true }`.
- A missing field matches neither `{ active: true }` nor `{ active: false }`. If "missing means false", query with `{ active: { $ne: true } }`.
- Prefer a **status string** (`"active" | "suspended" | "deleted"`) over several booleans when states may grow.

---

## 7. Arrays

Arrays hold ordered values of any type, including other arrays and documents.

```js
db.products.find({ _id: 103 }, { tags: 1, ratings: 1 })
// [ { _id: 103, tags: [ 'office', 'wood' ], ratings: [ 5 ] } ]
```

### Arrays of embedded documents

```js
db.orders.findOne({ _id: 1001 }, { items: 1, _id: 0 })
// { items: [ { sku: 101, qty: 1, price: 55000 }, { sku: 105, qty: 1, price: 120 } ] }
```

### Facts to remember

- Arrays keep their order.
- They can contain mixed types (`[1, "a", null]`), though that is usually a design smell.
- Queries on a field automatically look **inside** arrays: `{ tags: "vip" }` matches documents whose `tags` array contains `"vip"`.
- You can index an array field: MongoDB creates a **multikey index** (one entry per element).
- Very large, ever-growing arrays are an anti-pattern (document size limit, slow updates). Model them as separate documents.
- Sorting by an array field uses the smallest element (ascending) or largest (descending):

```js
db.products.find({}, { _id: 1, ratings: 1 }).sort({ ratings: -1 })
// _id order: 101, 103, 105, 102, 104
```

The array operators (`$all`, `$elemMatch`, `$size`) are in the query operators note, and `$push`, `$pull`, `$addToSet` in the update operators note.

---

## 8. Embedded Documents

A value can itself be a document.

```js
db.users.findOne({ _id: 1 }, { address: 1 })
// { _id: 1, address: { city: 'Pune', zip: '411001' } }
```

### Dot notation reaches inside

```js
db.users.countDocuments({ "address.zip": "411001" })    // 1
```

### Matching the whole embedded document is exact and order-sensitive

```js
db.users.countDocuments({ address: { city: "Pune", zip: "411001" } })   // 1
db.users.countDocuments({ address: { zip: "411001", city: "Pune" } })   // 0  (field order differs)
db.users.countDocuments({ "address.zip": "411001" })                    // 1
```

An exact subdocument match requires identical fields **in the same order**. Use dot notation for flexible matching.

### Field order inside a document

MongoDB preserves the order of fields as written. Updating existing fields keeps their position; new fields are appended.

```js
db.fo.insertOne({ _id: 1, a: 1, b: 2 })
db.fo.updateOne({ _id: 1 }, { $set: { a: 9, z: 0 } })
db.fo.findOne()
// { _id: 1, a: 9, b: 2, z: 0 }
```

(`_id` is always first.)

### Nesting depth

Maximum 100 levels. Deep nesting makes updates and indexing awkward; usually two or three levels are plenty.

---

## 9. Null, Missing and Undefined

There are two different things: a field explicitly set to `null`, and a field that does not exist at all.

```js
db.nu.insertMany([{ _id: 1, a: null }, { _id: 2 }, { _id: 3, a: 0 }])
```

| Query | Matches `_id` | Why |
|---|---|---|
| `{ a: null }` | 1, 2 | Matches null **and** missing |
| `{ a: { $exists: true } }` | 1, 3 | Field present (even if null) |
| `{ a: { $type: "null" } }` | 1 | Only explicit null |
| `{ a: { $exists: false } }` | 2 | Missing only |

Real result:

```js
{
  eqNull:   [ 1, 2 ],
  exists:   [ 1, 3 ],
  typeNull: [ 1 ]
}
```

### Undefined

`undefined` is a deprecated BSON type. The shell converts it to `null` when saving:

```js
db.nu.insertOne({ _id: 4, a: undefined })
db.nu.findOne({ _id: 4 })
// { _id: 4, a: null }
```

Do not rely on `undefined`; drivers may drop or convert it. In Node.js, set `ignoreUndefined: true` when connecting if you want undefined fields omitted instead of stored as null.

### Design advice

- Decide per field: either omit it when unknown, or store `null`. Mixing both makes queries confusing.
- When you need to find documents where a field is missing, `$exists: false` is explicit and clear.

---

## 10. Binary Data

`Binary` (BSON type `binData`) stores raw bytes with a **subtype**.

| Subtype | Meaning |
|---|---|
| 0 | Generic binary |
| 4 | UUID |
| 5 | MD5 |
| 8 | Sensitive (e.g. keys for encryption) |
| 9 | Vector (embeddings) |

```js
db.bin.insertOne({ _id: 1, data: BinData(0, "SGVsbG8=") })     // base64 of "Hello"

const d = db.bin.findOne()
// { _id: 1, data: Binary.createFromBase64('SGVsbG8=', 0) }
d.data.toString("base64")     // 'SGVsbG8='
d.data.length()               // 5
```

Use binary for small payloads (hashes, tokens, thumbnails). The whole document must stay under 16 MiB; for large files use **GridFS** (see the special features note).

---

## 11. UUID

A UUID is stored as Binary subtype 4, 16 bytes.

```js
const u = UUID("0123e456-7e89-42d3-a456-426614174000")
db.uu.insertOne({ _id: u })

db.uu.findOne()
// { _id: UUID('0123e456-7e89-42d3-a456-426614174000') }

db.uu.aggregate([{ $project: { t: { $type: "$_id" } } }])
// [ { _id: UUID('0123e456-...'), t: 'binData' } ]

u.sub_type                // 4
u.toString("hex")         // '0123e4567e8942d3a456426614174000'
UUID()                    // a new random (v4) UUID
```

When to use UUIDs: ids generated by many systems with no coordination, ids that you must expose publicly without revealing creation time or sequence.

When not: they are random, so inserts scatter across the `_id` index (poor locality) and take 16 bytes versus 12 for ObjectId. Use UUID v7 (time-ordered) if your tooling supports it.

Caveat: some old drivers used different **legacy UUID subtypes** (subtype 3) with different byte orders, so the same UUID could appear differently. Prefer subtype 4 everywhere.

---

## 12. Other Types

### Regular expressions

```js
db.rx.insertOne({ _id: 1, r: /ab+c/i })
db.rx.findOne()
// { _id: 1, r: /ab+c/i }
```

Rarely stored; mostly used inside queries.

### Long, Decimal128, Int32 helpers

`Long`, `Int32`, `Double`, `Decimal128` constructors let you pick the exact type.

### MinKey and MaxKey

Special values that compare lower or higher than every other BSON value. Used internally, for example in sharding ranges.

```js
db.mk.insertMany([{ v: MaxKey() }, { v: 1 }, { v: MinKey() }])
db.mk.find({}, { _id: 0 }).sort({ v: 1 }).toArray().map(d => d.v.constructor.name)
// [ 'MinKey', 'Number', 'MaxKey' ]
```

### JavaScript code and Symbol

Deprecated; do not use.

### Geospatial data

GeoJSON objects are normal embedded documents with a `type` and `coordinates` that geospatial indexes understand:

```js
{ loc: { type: "Point", coordinates: [73.8567, 18.5204] } }   // [longitude, latitude]
```

---

## 13. Type Checks and Conversion

### The `$type` query operator

```js
db.users.countDocuments({ age: { $type: "number" } })      // 5 (any numeric type)
db.users.countDocuments({ age: { $type: "int" } })         // 5 (shell stored them as int32)
db.nu.find({ a: { $type: ["null", "double", "int"] } })    // several types at once
```

Find documents with wrongly typed data (very useful before adding an index or validation):

```js
db.users.find({ age: { $not: { $type: "number" } } })
```

### `$type` in aggregation (returns the type name)

```js
db.users.aggregate([{ $group: { _id: { $type: "$age" }, n: { $sum: 1 } } }])
// [ { _id: 'int', n: 5 } ]
```

A missing field reports the type `'missing'`.

### `$isNumber`

```js
db.n.aggregate([{ $project: { _id: 0, t: { $type: "$e" }, isNum: { $isNumber: "$e" } } }])
// [ { t: 'decimal', isNum: true } ]
```

### Converting types

```js
db.users.aggregate([
  { $project: {
      _id: 0,
      a: { $toString: "$age" },
      b: { $toDouble: "$age" },
      c: { $convert: { input: "abc", to: "int", onError: -1 } }
  } },
  { $limit: 1 }
])
// [ { a: '28', b: 28, c: -1 } ]
```

| Operator | Converts to |
|---|---|
| `$toInt`, `$toLong`, `$toDouble`, `$toDecimal` | numeric types |
| `$toString`, `$toBool`, `$toDate`, `$toObjectId` | other types |
| `$convert` | Any, with `onError` and `onNull` |

### Fixing a wrongly typed field in place

Turn string prices into numbers with a pipeline update:

```js
db.products.updateMany(
  { price: { $type: "string" } },
  [{ $set: { price: { $toDouble: "$price" } } }]
)
```

---

## 14. Comparison and Sort Order Across Types

When values of different types are compared (sorting or `$gt`), MongoDB uses this **BSON comparison order**, lowest to highest:

1. MinKey
2. Null (and missing, for sorting)
3. Numbers (int, long, double, decimal)
4. Symbol, String
5. Object
6. Array
7. BinData
8. ObjectId
9. Boolean
10. Date
11. Timestamp
12. Regular expression
13. MaxKey

Real result of sorting a mixed field ascending:

```js
db.mx.insertMany([{v:"b"},{v:2},{v:null},{v:true},{v:"a"},{v:1},{v:{x:1}},{v:[1]}])
db.mx.find({}, { _id: 0 }).sort({ v: 1 })
// null, 1, [1], 2, "a", "b", {x:1}, true
```

(The array `[1]` sorts by its smallest element, so it sits next to `1`.)

### Type bracketing in queries

A comparison operator only matches values of the **same type class**:

```js
db.mx.countDocuments({ v: { $gt: 1 } })
// 1     <- only the number 2; strings, booleans etc. are not "greater than 1"
```

So `{ price: { $gt: 100 } }` will never match a string price like `"250"`. Mixed types in one field silently hide documents from range queries.

---

## 15. Size Limits and Field Names

| Item | Limit |
|---|---|
| Document size | 16 MiB (`db.hello().maxBsonObjectSize` is `16777216`) |
| Nesting depth | 100 |
| Index key size | Practically small (about 1024 bytes in older versions; no strict hard limit since 4.2 but keep keys small) |
| `_id` | Any BSON type except array |
| Database name | 64 characters |
| Namespace (`db.collection`) | 255 bytes |

### Field names

- Must be strings; must not contain the null character.
- Dots and leading `$` are allowed in modern versions but are awkward:

```js
db.fd.insertOne({ "a.b": 1, "$c": 2 })
db.fd.findOne({}, { _id: 0 })
// { 'a.b': 1, '$c': 2 }
```

- Querying such fields needs special handling (`$getField`), and dot notation will not reach them. **Avoid dots and `$` in field names.** User-supplied keys (for example form data used as keys) can also cause injection problems.

### Keeping documents small

Short field names save space in every document, but readability matters more. Compress only when you have measured a real problem.

---

## 16. Pitfalls

| Pitfall | What happens | Fix |
|---|---|---|
| Querying `_id` with a string | Zero results | Convert to `ObjectId` |
| Dates stored as strings | Range queries compare text; no date operators | Store `Date` |
| `new Date(y, m, d)` | Local time zone, 0-based month | Use `new Date("YYYY-MM-DDTHH:mm:ssZ")` |
| Money as double | Rounding drift | `Decimal128` or integer minor units |
| JS integers above 2^53 | Silent precision loss | `Long("...")` |
| Mixed types in one field | `$gt`, `$lt`, sorting skip or reorder documents | Keep one type per field; validate |
| Numeric strings | Sort `"10" < "9"` | Store numbers |
| `{ a: null }` expecting only nulls | Also matches missing | Add `$type: "null"` or `$exists: true` |
| Exact subdocument query with different field order | No match | Use dot notation |
| Unbounded arrays | Document growth, slow updates, 16 MiB cap | Separate collection or bucket pattern |
| `undefined` values | Stored as null or dropped | Use `null` or omit |
| Relying on ObjectId for exact creation time | Only second resolution; clocks vary | Add `createdAt` |
| Dots in field names | Dot-notation conflicts | Use camelCase |
| Comparing ObjectIds with `==` | Always false for distinct instances | Use `.equals()` |

---

## Quick Cheat Sheet

```js
// Constructors
ObjectId("...")          Int32(5)         Long("123")
Decimal128("19.99")      new Date()       ISODate("2026-03-15T10:30:00Z")
UUID()                   BinData(0,"b64") Timestamp({t:..., i:1})

// ObjectId
oid.toString()  oid.getTimestamp()  oid.equals(other)  ObjectId.isValid(str)

// Type checking
db.c.find({ f: { $type: "string" } })
db.c.find({ f: { $type: ["int", "double"] } })
db.c.aggregate([{ $project: { t: { $type: "$f" } } }])

// Conversion
{ $toInt: "$f" } { $toDouble: "$f" } { $toString: "$f" } { $toDate: "$f" }
{ $convert: { input: "$f", to: "int", onError: -1 } }

// Null vs missing
{ f: null }                  // null or missing
{ f: { $type: "null" } }     // explicit null
{ f: { $exists: false } }    // missing
```

| Rule | Remember |
|---|---|
| Money | Decimal128 or integer cents |
| Dates | Real `Date`, UTC, `[start, end)` ranges |
| IDs from URLs | Convert string to ObjectId |
| Big integers in JS | Use `Long("...")` |
| Subdocument match | Order matters; prefer dot notation |
| Max document | 16 MiB |

---

## Practice Questions

1. What are the four numeric BSON types and which one should store money?
2. What type does `mongosh` assign to `5` and to `5.5`?
3. Why does `db.t.find({ _id: "65a1..." })` return nothing when the stored `_id` is an ObjectId?
4. What three pieces make up the 12 bytes of an ObjectId?
5. What is the difference between `{ a: null }` and `{ a: { $type: "null" } }`?
6. What does `new Date(2026, 2, 15)` produce, and why is it risky?
7. Why does sorting the strings `"10"` and `"9"` put `"10"` first?
8. What happens to an int32 field at 2147483647 when you `$inc` by 1?
9. Why does `{ price: { $gt: 100 } }` fail to match `{ price: "250" }`?
10. How can you fix documents whose `price` was stored as a string?

<details>
<summary>Answers</summary>

1. `int` (32-bit), `long` (64-bit), `double` and `decimal` (Decimal128). Use Decimal128 (or integer minor units) for money.
2. `5` is stored as `int` (32-bit); `5.5` as `double`.
3. A string is a different BSON type from ObjectId, so the equality does not match. Convert with `new ObjectId("65a1...")`.
4. A 4-byte timestamp (seconds), a 5-byte random value unique to the process, and a 3-byte incrementing counter.
5. `{ a: null }` matches fields that are null **or missing**. `{ a: { $type: "null" } }` matches only fields explicitly set to null.
6. It creates a date in the **local** time zone with a 0-based month (month 2 is March). On an IST machine it printed `2026-03-14T18:30:00.000Z`. Use an ISO string ending in `Z` for predictable UTC dates.
7. String comparison is character by character in binary order, and `"1"` comes before `"9"`. Numbers sort before strings and numerically, so store numbers as numbers.
8. It is promoted to a 64-bit `long` with value 2147483648.
9. Comparison operators are type-bracketed: a number comparison only matches numbers. The string `"250"` is a different type.
10. A pipeline update: `db.products.updateMany({ price: { $type: "string" } }, [{ $set: { price: { $toDouble: "$price" } } }])` (or `$toDecimal` for money).

</details>
