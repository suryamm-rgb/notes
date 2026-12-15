# MongoDB Schema Validation

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Schema Validation](#1-why-schema-validation)
2. [Your First Validator](#2-your-first-validator)
3. [The $jsonSchema Operator](#3-the-jsonschema-operator)
4. [bsonType and Type Keywords](#4-bsontype-and-type-keywords)
5. [required, enum and Constraints on Values](#5-required-enum-and-constraints-on-values)
6. [Strings and Patterns](#6-strings-and-patterns)
7. [Nested Objects and Arrays](#7-nested-objects-and-arrays)
8. [additionalProperties and Conditional Rules](#8-additionalproperties-and-conditional-rules)
9. [Query-Operator Validators and $expr](#9-query-operator-validators-and-expr)
10. [validationLevel and validationAction](#10-validationlevel-and-validationaction)
11. [Adding and Changing Validation with collMod](#11-adding-and-changing-validation-with-collmod)
12. [Reading Validation Errors](#12-reading-validation-errors)
13. [Migrating Existing Data](#13-migrating-existing-data)
14. [Bypassing, Limits and Best Practices](#14-bypassing-limits-and-best-practices)
15. [A Complete Example for the Shop](#15-a-complete-example-for-the-shop)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. Why Schema Validation

MongoDB is **schema-flexible**: by default any collection accepts any document shape. That flexibility is useful in early development and for evolving data, but in production it lets bugs write garbage: a missing email, an age stored as `"28"` (string), a negative price.

**Schema validation** lets you define rules **on the server**, per collection, that every insert and update must satisfy. This gives:

- **Data quality**: required fields, correct types, allowed ranges and values.
- **A single source of truth** for all applications and scripts that write to the collection (not just one codebase).
- **Documentation**: the validator describes the intended shape.
- **Flexibility is kept**: you choose how strict to be (only some fields, or the entire document).

Validation happens when documents are **inserted or updated**. It does not scan the existing documents when you add it (unless you ask), and it does not validate reads.

Remember that validation is complementary to application-level validation (which gives friendly errors) and to indexes (like unique indexes, which validation cannot replace).

All outputs below come from MongoDB 8.3.4 in mongosh, using the shop database with `users`, `products`, and `orders`.

---

## 2. Your First Validator

A validator is set when you create the collection:

```js
db.createCollection("customers", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email", "age"],
      properties: {
        name:  { bsonType: "string", minLength: 2, description: "must be a string" },
        email: { bsonType: "string", pattern: "^.+@.+\\..+$" },
        age:   { bsonType: "int", minimum: 18, maximum: 120 }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
})
```

Test it:

```js
db.customers.insertOne({ name: "Asha", email: "a@x.com", age: NumberInt(28) })
// OK

db.customers.insertOne({ name: "Asha", email: "a@x.com" })
// MongoServerError: Document failed validation        (missing age)

db.customers.insertOne({ name: "Asha", email: "a@x.com", age: "28" })
// Document failed validation                          (age is a string)

db.customers.insertOne({ name: "Kid", email: "k@x.com", age: NumberInt(12) })
// Document failed validation                          (below minimum 18)
```

Updates are validated too:

```js
db.customers.updateOne({ name: "Asha" }, { $set: { age: NumberInt(5) } })
// MongoServerError: Plan executor error during update :: caused by :: Document failed validation
```

The three parts of validation configuration:

| Option | Purpose |
|--------|---------|
| `validator` | The rules (`$jsonSchema` and/or query operators) |
| `validationLevel` | **Which** documents are checked: `strict` or `moderate` |
| `validationAction` | **What happens** on failure: `error` (reject) or `warn` (log and allow) |

---

## 3. The $jsonSchema Operator

`$jsonSchema` accepts a subset of **JSON Schema (draft 4)** extended with MongoDB's `bsonType`. It describes what a valid document looks like.

Structure:

```js
{
  $jsonSchema: {
    bsonType: "object",                 // the document itself is an object
    required: [ "field1", "field2" ],   // fields that must exist
    properties: {                       // rules per field
      field1: { bsonType: "string" },
      field2: { bsonType: "int", minimum: 0 }
    },
    additionalProperties: true          // whether other fields are allowed (default true)
  }
}
```

Key points:

- Only fields listed in `properties` are validated; **other fields are allowed** unless `additionalProperties: false`.
- A property rule applies only if the field is **present**. To make a field mandatory use `required`.
- `description` and `title` are documentation only; they appear in error messages.
- Rules can be nested: an object property can have its own `required` and `properties`.
- You can use `$jsonSchema` anywhere a query accepts it, not only in validators. That is useful to **find invalid documents** (section 13):

```js
db.users.find({ $jsonSchema: { required: ["email"] } })           // documents that satisfy the schema
db.users.find({ $nor: [ { $jsonSchema: { required: ["email"] } } ] })   // documents that violate it
```

Supported keywords (most used):

| Category | Keywords |
|----------|----------|
| Type | `bsonType`, `type` |
| Object | `required`, `properties`, `additionalProperties`, `patternProperties`, `minProperties`, `maxProperties`, `dependencies` |
| Array | `items`, `minItems`, `maxItems`, `uniqueItems`, `additionalItems` |
| Number | `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf` |
| String | `minLength`, `maxLength`, `pattern` |
| Generic | `enum`, `allOf`, `anyOf`, `oneOf`, `not`, `title`, `description` |

Not supported: `$ref`, `$schema`, `default`, `definitions`, `format`, and remote references.

---

## 4. bsonType and Type Keywords

`bsonType` uses MongoDB's BSON type names (or aliases). The plain JSON Schema `type` keyword also works but has fewer choices (`"number"`, `"string"`, `"object"`, `"array"`, `"boolean"`, `"null"`), so prefer `bsonType`.

| bsonType | Matches |
|----------|---------|
| `"string"` | Text |
| `"int"` | 32-bit integer |
| `"long"` | 64-bit integer |
| `"double"` | Floating point |
| `"decimal"` | Decimal128 (money) |
| `"number"` | Any of int, long, double, decimal |
| `"bool"` | Boolean |
| `"date"` | Date |
| `"objectId"` | ObjectId |
| `"object"` | Embedded document |
| `"array"` | Array |
| `"null"` | null |
| `"binData"` | Binary |
| `"timestamp"` | Internal timestamp |
| `"regex"` | Regular expression |

Multiple types are given as an array: `bsonType: ["string", "null"]` means a string or null.

### 4.1 The int vs double trap

JavaScript numbers are floating point. If a schema requires `bsonType: "int"`, then a value like `28.5` fails, and values that your driver sends as doubles may fail too. In mongosh, whole-number literals that fit in 32 bits are stored as `int`, but in other drivers (or `Number` in Node.js) integers can be sent as doubles. Check what you have:

```js
db.customers.aggregate([{ $project: { t: { $type: "$age" } } }])
// { t: 'int' }
```

Results with `{ age: { bsonType: "int" } }`:

```js
db.customers.insertOne({ age: 28.5 })
// MongoServerError: Document failed validation
```

If you only care that the value is numeric, use `"number"`:

```js
db.runCommand({ collMod: "customers",
  validator: { $jsonSchema: { bsonType: "object", properties: { age: { bsonType: "number" } } } } })
db.customers.insertOne({ age: 28.5 }).acknowledged      // true
```

Rules of thumb: use `"number"` unless you really need an integer type; use `"decimal"` for money; use `"date"` for dates (not strings).

---

## 5. required, enum and Constraints on Values

### 5.1 required

```js
required: ["name", "email", "age"]
```

A field is "present" if it exists, even with value `null` (add a type rule to forbid null). `required` goes at the level of the object it applies to (top level or inside a nested object).

### 5.2 enum

`enum` restricts a value to a fixed list.

```js
status: { enum: ["active", "blocked"] }

db.customers.insertOne({ name: "Bo", email: "b@x.com", age: NumberInt(30), status: "gone" })
// Document failed validation
```

You can combine with a type: `{ bsonType: "string", enum: ["pending","shipped","delivered","cancelled"] }`.

### 5.3 Numeric ranges

```js
age:   { bsonType: "int",    minimum: 18, maximum: 120 }
price: { bsonType: "number", minimum: 0, exclusiveMinimum: false }
qty:   { bsonType: "int",    minimum: 1 }
rating:{ bsonType: "number", minimum: 1, maximum: 5, multipleOf: 0.5 }
```

### 5.4 Type unions and null

```js
phone: { bsonType: ["string", "null"] }
```

### 5.5 Combining rules: allOf, anyOf, oneOf, not

```js
// either email or phone must be present
{ anyOf: [ { required: ["email"] }, { required: ["phone"] } ] }

// price must be a number and non-negative
{ allOf: [ { bsonType: "number" }, { minimum: 0 } ] }

// must not be the empty string
{ not: { enum: [""] } }
```

| Keyword | Meaning |
|---------|---------|
| `allOf` | All sub-schemas must match |
| `anyOf` | At least one must match |
| `oneOf` | Exactly one must match |
| `not` | The sub-schema must NOT match |

---

## 6. Strings and Patterns

```js
name:  { bsonType: "string", minLength: 2, maxLength: 80 }
email: { bsonType: "string", pattern: "^.+@.+\\..+$" }
sku:   { bsonType: "string", pattern: "^[A-Z]{2}-[0-9]{3}$" }       // KB-100
zip:   { bsonType: "string", pattern: "^[0-9]{6}$" }
```

Notes about `pattern`:

- It uses PCRE (the same engine as `$regex`).
- It is **not anchored** automatically; use `^` and `$` to match the entire value.
- Remember to escape backslashes in JavaScript strings: `"\\."` for a literal dot.
- `pattern` only applies to strings; other types are ignored for this keyword unless you also set `bsonType: "string"`.
- Do not rely on regex alone for strict email validation; a simple shape check plus verification email is typical.

Failing example:

```js
db.customers.insertOne({ name: "A", email: "nope", age: NumberInt(30) })
// name fails minLength, email fails pattern
```

---

## 7. Nested Objects and Arrays

### 7.1 Nested objects

Nested rules repeat the same structure: `bsonType: "object"`, `required`, and `properties` inside a property.

```js
address: {
  bsonType: "object",
  required: ["city"],
  properties: {
    city: { bsonType: "string" },
    zip:  { bsonType: "string", pattern: "^[0-9]{6}$" }
  }
}

db.customers.insertOne({ name: "Bo", email: "b@x.com", age: NumberInt(30),
                         address: { city: "Pune", zip: "12" } })
// Document failed validation   (zip does not match the 6 digit pattern)
```

Use dot notation in updates and the validator still applies to the whole resulting document.

### 7.2 Arrays

```js
tags: {
  bsonType: "array",
  items: { bsonType: "string" },     // every element must be a string
  uniqueItems: true,                 // no duplicates
  minItems: 0,
  maxItems: 5
}

db.customers.insertOne({ name: "Bo", email: "b@x.com", age: NumberInt(30), tags: ["a", "a"] })
// Document failed validation   (duplicate)
```

### 7.3 Arrays of objects (order items)

```js
items: {
  bsonType: "array",
  minItems: 1,
  items: {
    bsonType: "object",
    required: ["productId", "qty", "price"],
    properties: {
      productId: { bsonType: "int" },
      qty:       { bsonType: "int", minimum: 1 },
      price:     { bsonType: "number", minimum: 0 }
    }
  }
}
```

A positional form `items: [ schemaForFirst, schemaForSecond ]` validates by position (tuple) and is rarely used.

---

## 8. additionalProperties and Conditional Rules

### 8.1 Closing the schema

By default extra fields are allowed. To forbid unknown fields:

```js
db.createCollection("strictdocs", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["a"],
    properties: { a: { bsonType: "string" } },
    additionalProperties: false
  } }
})

db.strictdocs.insertOne({ a: "x" })
// Document failed validation
// details: additionalProperties: ["_id"]
```

Important: with `additionalProperties: false`, `_id` counts as an additional property unless you list it in `properties` (even `_id: {}` or `_id: { bsonType: "objectId" }`). The error above shows `"additionalProperties":["_id"]`. Always add `_id` to `properties` when you close a schema.

### 8.2 patternProperties

Validate fields whose names match a pattern:

```js
patternProperties: { "^attr_": { bsonType: "string" } }
```

### 8.3 Conditional validation with oneOf / anyOf (polymorphic collections)

Different rules per document type (see the Polymorphic pattern in the data modeling note):

```js
db.createCollection("catalog2", { validator: { $jsonSchema: {
  bsonType: "object",
  required: ["type"],
  oneOf: [
    { properties: { type: { enum: ["book"] },   pages: { bsonType: "int" } }, required: ["pages"] },
    { properties: { type: { enum: ["laptop"] }, ramGb: { bsonType: "int" } }, required: ["ramGb"] }
  ]
} } })

db.catalog2.insertOne({ type: "book", pages: NumberInt(10) })   // OK
db.catalog2.insertOne({ type: "book" })                         // Document failed validation
```

`dependencies` can express "if field A exists then field B must exist":

```js
dependencies: { creditCard: ["billingAddress"] }
```

---

## 9. Query-Operator Validators and $expr

A validator does not have to use `$jsonSchema`. It can be any query expression, and you can combine both with `$and`.

```js
db.createCollection("items", {
  validator: { $and: [
    { price: { $gte: 0 } },                          // query operator
    { $expr: { $lte: ["$salePrice", "$price"] } }    // compare two fields
  ] }
})

db.items.insertOne({ price: 10, salePrice: 8 })     // OK
db.items.insertOne({ price: 10, salePrice: 12 })    // Document failed validation
```

When to use which:

| Need | Use |
|------|-----|
| Types, required fields, enums, patterns, nested structure | `$jsonSchema` |
| Comparing fields to each other (`endDate > startDate`) | `$expr` |
| Simple value checks | Query operators like `$gte` |
| Both | `$and: [ { $jsonSchema: ... }, { $expr: ... } ]` |

Note: `$jsonSchema` cannot compare one field to another; that is the main reason to add `$expr`. Validators cannot use `$near`, `$nearSphere`, `$text`, or `$where`.

---

## 10. validationLevel and validationAction

### 10.1 validationLevel: which operations and documents are checked

| Level | Behaviour |
|-------|-----------|
| `strict` (default) | Validate **all** inserts and **all** updates |
| `moderate` | Validate inserts, and updates only on documents that **already satisfy** the rules. Existing invalid documents can be updated freely. |
| `off` | No validation |

### 10.2 validationAction: what happens when validation fails

| Action | Behaviour |
|--------|-----------|
| `error` (default) | Reject the write with a validation error |
| `warn` | Allow the write, but write a warning to the server log |

### 10.3 How they combine

| | `error` | `warn` |
|---|---------|--------|
| `strict` | Reject any invalid insert or update | Allow, log a warning |
| `moderate` | Reject invalid inserts; reject updates that make a valid doc invalid; allow updating already-invalid docs | Same but only log warnings |

Moderate is exactly what you need when adding validation to a collection that already has bad data (section 13): new data must be clean while legacy documents can still be edited and gradually fixed.

Observed behaviour:

```js
// warn: insert is allowed even though it is invalid
db.runCommand({ collMod: "customers", validationLevel: "moderate", validationAction: "warn" })
db.customers.insertOne({ name: "W", email: "w", age: NumberInt(1) })     // OK (a warning is logged)
```

A good rollout order for a new validator on a live collection:

1. `validationAction: "warn"` to find violations from the logs without breaking writes.
2. Fix the writers or the data.
3. Switch to `validationAction: "error"` with `validationLevel: "moderate"`.
4. After old data is cleaned, move to `strict`.

---

## 11. Adding and Changing Validation with collMod

`collMod` modifies the validator of an existing collection.

```js
db.runCommand({
  collMod: "users",
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["name", "email"],
    properties: { email: { bsonType: "string", pattern: "^.+@.+\\..+$" } }
  } },
  validationLevel: "moderate",
  validationAction: "error"
})
```

Things to know:

- `collMod` **replaces** the whole validator; it does not merge with the old one. Always send the full new validator.
- Changing the validator does **not** re-check existing documents.
- The options can be changed independently, for example only the level:

```js
db.runCommand({ collMod: "users", validationLevel: "strict" })
```

- Remove a validator by sending an empty one:

```js
db.runCommand({ collMod: "customers", validator: {} })
db.getCollectionInfos({ name: "customers" })[0].options
// { validationLevel: 'moderate', validationAction: 'warn' }     <- no "validator" key anymore
```

- Inspect the current rules:

```js
db.getCollectionInfos({ name: "users" })[0].options
// or: db.runCommand({ listCollections: 1, filter: { name: "users" } })
```

```js
{
  validator: { '$jsonSchema': { bsonType: 'object', properties: { age: { bsonType: 'number' } } } },
  validationLevel: 'strict',
  validationAction: 'error'
}
```

- Permissions: requires the `collMod` privilege (for example the `dbAdmin` role).
- Collections can also be created with the validator in `createCollection`, as in section 2.
- Validation on `system.*` collections and in `admin`, `local`, `config` databases is not allowed.

---

## 12. Reading Validation Errors

A failed insert returns code 121 (`DocumentValidationFailure`) with `errInfo` explaining exactly which rule failed.

```js
try {
  db.customers.insertOne({ name: "A", email: "nope", age: NumberInt(30) })
} catch (e) {
  printjson(e.errInfo.details.schemaRulesNotSatisfied)
}
```

Output:

```json
[
  {
    "operatorName": "properties",
    "propertiesNotSatisfied": [
      {
        "propertyName": "name",
        "description": "must be a string",
        "details": [
          { "operatorName": "minLength",
            "specifiedAs": { "minLength": 2 },
            "reason": "specified string length was not satisfied",
            "consideredValue": "A" }
        ]
      },
      {
        "propertyName": "email",
        "details": [
          { "operatorName": "pattern",
            "specifiedAs": { "pattern": "^.+@.+\\..+$" },
            "reason": "regular expression did not match",
            "consideredValue": "nope" }
        ]
      }
    ]
  }
]
```

This tells you the field, the rule, the value MongoDB saw, and your `description` text. Use descriptive `description` strings so errors are readable for developers. In applications, catch error code `121` and map the details to a user-friendly message.

Bulk writes: with `ordered: true` (default) the first invalid document stops the batch; with `ordered: false` valid documents are inserted and each failure is reported.

---

## 13. Migrating Existing Data

Adding validation to a collection that already contains data is a common real-world task. Follow these steps.

### 13.1 Step 1: find the documents that would violate the rules

Use `$jsonSchema` in a query with `$nor`:

```js
const schema = {
  bsonType: "object",
  required: ["name", "email"],
  properties: { email: { bsonType: "string", pattern: "^.+@.+\\..+$" } }
}

db.users.insertOne({ _id: 100, name: "X", email: "bad" })      // legacy bad record

db.users.find({ $nor: [ { $jsonSchema: schema } ] }, { name: 1, email: 1 })
// [ { _id: 100, name: 'X', email: 'bad' } ]
```

Or count them: `db.users.countDocuments({ $nor: [ { $jsonSchema: schema } ] })`. Group by the kind of problem (missing field, wrong type) with `$type` checks:

```js
db.users.aggregate([{ $group: { _id: { $type: "$age" }, n: { $sum: 1 } } }])    // e.g. 'int', 'string', 'missing'
```

### 13.2 Step 2: add the validator in a safe mode

```js
db.runCommand({ collMod: "users", validator: { $jsonSchema: schema },
                validationLevel: "moderate", validationAction: "error" })
```

Check what happens now:

```js
// updating an already invalid document is allowed (moderate)
db.users.updateOne({ _id: 100 }, { $set: { name: "Y" } })       // OK

// but a valid document cannot be made invalid
db.users.updateOne({ _id: 1 }, { $set: { email: "bad" } })
// Document failed validation

// and new invalid documents are rejected
db.users.insertOne({ _id: 101, name: "Z", email: "bad" })
// Document failed validation
```

Under `moderate`, `{ _id: 100 }` remains invalid after the update because it still has the bad email (we only changed its name). It stays editable so you can repair it step by step.

### 13.3 Step 3: fix the legacy data

Fix in batches. Example to coerce string ages to integers and set defaults:

```js
db.users.updateMany(
  { age: { $type: "string" } },
  [ { $set: { age: { $toInt: "$age" } } } ]
)

db.users.updateMany(
  { email: { $exists: false } },
  { $set: { email: "unknown@example.com" } }
)
```

For documents that cannot be repaired, move them to a quarantine collection:

```js
db.users.aggregate([
  { $match: { $nor: [ { $jsonSchema: schema } ] } },
  { $merge: { into: "users_invalid" } }
])
db.users.deleteMany({ $nor: [ { $jsonSchema: schema } ] })
```

### 13.4 Step 4: verify and tighten

```js
db.users.countDocuments({ $nor: [ { $jsonSchema: schema } ] })    // 0
db.runCommand({ collMod: "users", validationLevel: "strict" })
```

### 13.5 Migration checklist

1. Write the schema and test it with `$nor` queries before enforcing.
2. Start with `warn` or `moderate` + `error`.
3. Fix writers (the application) first so no new bad data appears.
4. Repair or quarantine old documents in batches.
5. Switch to `strict` when `$nor` returns nothing.
6. Use `schemaVersion` fields if the shape is changing (see the data modeling note) so the validator can accept both versions during migration (`anyOf` of two schemas).

During a shape migration the validator can accept both versions:

```js
validator: { $jsonSchema: { bsonType: "object", anyOf: [
  { required: ["name"],               properties: { schemaVersion: { enum: [1] } } },
  { required: ["firstName","lastName"], properties: { schemaVersion: { enum: [2] } } }
] } }
```

---

## 14. Bypassing, Limits and Best Practices

### 14.1 Bypassing validation

Users with the `bypassDocumentValidation` privilege can skip validation per operation (for restores, migrations):

```js
db.users.insertOne({ _id: 102, name: "B", email: "bad" }, { bypassDocumentValidation: true })    // OK
```

Use it only in controlled maintenance tasks, because it defeats the guarantee. Other bypass routes: `mongorestore` and the replication of oplog entries do not re-validate.

### 14.2 What validation does NOT do

- It does not enforce **uniqueness** (use unique indexes) or **foreign keys** (references between collections are not checked).
- It does not validate **existing data** when added.
- It does not run on reads.
- It cannot validate across documents.
- It does not set **defaults** or convert types (do that in the application or an update pipeline).
- Time-series collections and some special collections have restrictions.

### 14.3 Performance

Validation runs on every insert and update, so very complex schemas (many `oneOf` branches, heavy regex) add a small overhead. Keep rules simple, and benchmark when throughput is critical.

### 14.4 Best practices

1. Validate **critical** fields: required identifiers, types, enums, ranges. You do not need to describe every field.
2. Leave `additionalProperties` open (default) unless you truly need a closed schema, and then declare `_id`.
3. Prefer `"number"` over `"int"` or `"double"` unless the specific type matters.
4. Write `description` text on important rules for readable errors.
5. Roll out with `warn` then `moderate`, then `strict`.
6. Keep the schema in source control and apply it with migration scripts via `collMod`.
7. Match validation with application validation (the same rules in both places), so users get friendly messages and the database is the last line of defence.
8. Use `schemaVersion` plus `anyOf` for gradual changes.
9. Test with both valid and invalid documents, including edge cases such as `null`, empty strings, and wrong types.

---

## 15. A Complete Example for the Shop

A validated `orders` collection that matches the dataset:

```js
db.createCollection("orders_validated", {
  validator: { $jsonSchema: {
    bsonType: "object",
    title: "Order",
    required: ["userId", "status", "createdAt", "items", "total"],
    properties: {
      _id:       { bsonType: ["int", "objectId"] },
      userId:    { bsonType: "int", description: "reference to users._id" },
      status:    { enum: ["pending", "shipped", "delivered", "cancelled"] },
      createdAt: { bsonType: "date" },
      items: {
        bsonType: "array",
        minItems: 1,
        items: {
          bsonType: "object",
          required: ["productId", "qty", "price"],
          properties: {
            productId: { bsonType: "int" },
            qty:       { bsonType: "int", minimum: 1 },
            price:     { bsonType: "number", minimum: 0 }
          }
        }
      },
      total: { bsonType: "number", minimum: 0 }
    }
  } },
  validationLevel: "strict",
  validationAction: "error"
})

db.orders_validated.insertOne({
  userId: 1, status: "delivered", createdAt: new Date("2024-05-01"),
  items: [ { productId: 1, qty: 1, price: 80 } ], total: 80
})                                                                       // OK

db.orders_validated.insertOne({
  userId: 1, status: "refunded", createdAt: new Date(),
  items: [], total: -5
})                                                                       // Document failed validation
```

A cross-field rule (the total must equal the sum of the lines) is a good use of `$expr`:

```js
validator: { $and: [
  { $jsonSchema: { /* the schema above */ } },
  { $expr: { $eq: [ "$total",
      { $sum: { $map: { input: "$items", as: "i", in: { $multiply: ["$$i.qty", "$$i.price"] } } } } ] } }
] }
```

Check the validator that is active:

```js
db.getCollectionInfos({ name: "orders_validated" })[0].options.validationLevel      // 'strict'
```

---

## Quick Cheat Sheet

```js
// create with validator
db.createCollection("c", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["a", "b"],
    properties: {
      a: { bsonType: "string", minLength: 2, pattern: "^[A-Z]" },
      b: { bsonType: "number", minimum: 0 },
      s: { enum: ["x", "y"] },
      n: { bsonType: "object", required: ["k"], properties: { k: { bsonType: "string" } } },
      t: { bsonType: "array", items: { bsonType: "string" }, uniqueItems: true }
    }
  } },
  validationLevel: "strict",      // strict | moderate | off
  validationAction: "error"       // error | warn
})

// change / remove
db.runCommand({ collMod: "c", validator: { ... }, validationLevel: "moderate" })
db.runCommand({ collMod: "c", validator: {} })

// find violators
db.c.find({ $nor: [ { $jsonSchema: schema } ] })

// inspect
db.getCollectionInfos({ name: "c" })[0].options
```

| Concept | Remember |
|---------|----------|
| `$jsonSchema` | JSON Schema draft 4 subset plus `bsonType` |
| Only listed properties are checked | Extra fields allowed unless `additionalProperties: false` |
| `additionalProperties: false` | Also declare `_id` in `properties` |
| `bsonType: "int"` | Rejects 28.5; use `"number"` to accept any numeric |
| `strict` vs `moderate` | Moderate lets already invalid docs be updated |
| `error` vs `warn` | Reject vs log only |
| `collMod` | Replaces the whole validator; does not revalidate old data |
| Cross-field rules | `$expr` in the validator |
| Error code | 121, details in `errInfo.details` |
| Not covered | Uniqueness, foreign keys, defaults |
| Bypass | `bypassDocumentValidation: true` (privileged) |

---

## Practice Questions

**1.** Does adding a validator to a collection check the documents already stored?

<details>
<summary>Answer</summary>

No. The validator only applies to later inserts and updates. To find existing violators run `db.c.find({ $nor: [ { $jsonSchema: schema } ] })` and fix them.
</details>

**2.** What is the difference between `validationLevel: "strict"` and `"moderate"`?

<details>
<summary>Answer</summary>

`strict` validates all inserts and updates. `moderate` validates inserts and updates to documents that already satisfy the rules; already-invalid documents can be updated without being re-validated. Moderate suits introducing validation on a collection with legacy data.
</details>

**3.** What does `validationAction: "warn"` do?

<details>
<summary>Answer</summary>

It lets the invalid write succeed but records a warning in the server log, which is useful to discover violations before switching to `error`.
</details>

**4.** Write a validator requiring `name` (string, at least 2 characters) and `age` (integer 18 to 120).

<details>
<summary>Answer</summary>

```js
{ $jsonSchema: {
    bsonType: "object",
    required: ["name", "age"],
    properties: {
      name: { bsonType: "string", minLength: 2 },
      age:  { bsonType: "int", minimum: 18, maximum: 120 }
    } } }
```
</details>

**5.** Why might `{ age: 28.5 }` or a Node.js integer fail a rule `bsonType: "int"`, and what is the fix?

<details>
<summary>Answer</summary>

`28.5` is a double, not an int, so it fails. Some drivers send whole JavaScript numbers as doubles, which also fail `int`. Use `bsonType: "number"` (any numeric type), or make the driver send `Int32` explicitly (`NumberInt` in mongosh).
</details>

**6.** You set `additionalProperties: false` and every insert starts failing, mentioning `_id`. Why?

<details>
<summary>Answer</summary>

`_id` is treated as an additional property when it is not listed in `properties`. Add `_id: { bsonType: "objectId" }` (or the type you use) to `properties`.
</details>

**7.** How do you enforce that `salePrice <= price`?

<details>
<summary>Answer</summary>

`$jsonSchema` cannot compare fields. Use `$expr` in the validator: `{ validator: { $expr: { $lte: ["$salePrice", "$price"] } } }`, optionally combined with `$jsonSchema` via `$and`.
</details>

**8.** How do you remove a validator from a collection?

<details>
<summary>Answer</summary>

`db.runCommand({ collMod: "c", validator: {} })`. The `validationLevel` and `validationAction` remain stored, but without a validator nothing is checked. Alternatively set `validationLevel: "off"`.
</details>

**9.** Give a safe plan to add validation to a live collection with messy data.

<details>
<summary>Answer</summary>

Find violators with `$nor` + `$jsonSchema`; add the validator via `collMod` with `moderate` and first `warn` (or directly `error`); fix writers; repair or quarantine legacy documents in batches; verify the `$nor` count is 0; then switch to `strict`.
</details>

**10.** Where do you find out why a document failed validation?

<details>
<summary>Answer</summary>

In the error (code 121, `DocumentValidationFailure`), under `e.errInfo.details.schemaRulesNotSatisfied`. It names the property, the operator (for example `minLength` or `pattern`), what was specified, the reason, and the considered value.
</details>
