# MongoDB Notes

### Concepts explained step by step, from the basics to advanced

---

A roadmap of the MongoDB folder, grouped by learning stage. Each file is self-contained, ends with a cheat sheet and 10 practice questions, and uses one running sample dataset: a small online **shop** with `users`, `products` and `orders` collections (the seed script is in note 00). Examples were run in `mongosh` against a real `mongod` 8.x.

**Companion:** for using MongoDB from Express with an object-document mapper, read [../Express/10-express-mongodb-and-mongoose.md](../Express/10-express-mongodb-and-mongoose.md) alongside notes 07, 08 and 17 (Mongoose schemas, models and validation sit on top of the concepts here).

## Table of Contents

1. [How to Use These Notes](#1-how-to-use-these-notes)
2. [Stage 1: Getting Started](#2-stage-1-getting-started)
3. [Stage 2: Working with Data](#3-stage-2-working-with-data)
4. [Stage 3: Querying at Depth and Designing Schemas](#4-stage-3-querying-at-depth-and-designing-schemas)
5. [Stage 4: Reliability and Scale](#5-stage-4-reliability-and-scale)
6. [Stage 5: Operating in Production](#6-stage-5-operating-in-production)
7. [Stage 6: Real-Time and Special Features](#7-stage-6-real-time-and-special-features)
8. [Stage 7: Using MongoDB from Code](#8-stage-7-using-mongodb-from-code)
9. [Stage 8: Putting It All Together](#9-stage-8-putting-it-all-together)
10. [Suggested Learning Paths](#10-suggested-learning-paths)
11. [Quick Reference](#11-quick-reference)

---

## 1. How to Use These Notes

- Follow the numbers 00 to 19 in order the first time through; later notes assume earlier ones.
- Install MongoDB and `mongosh` (note 00), load the shop dataset, and **run every example**. Outputs are shown in comments so you can compare.
- Do the 10 practice questions at the end of each note before opening the answers.
- Use the cheat sheets for quick revision once you have read a note.
- Every note starts with a table of contents and ends with a `Quick Cheat Sheet` and `Practice Questions`.

---

## 2. Stage 1: Getting Started

| Note | What you learn |
|---|---|
| [00 - Introduction and Setup](00-mongodb-introduction-and-setup.md) | NoSQL versus SQL, the document model, BSON, databases/collections/documents, installation, `mongosh`, Atlas, Compass, architecture overview, and a SQL-to-MongoDB terminology map. |

## 3. Stage 2: Working with Data

| Note | What you learn |
|---|---|
| [01 - CRUD Operations](01-mongodb-crud-operations.md) | `insertOne/Many`, `find`, `findOne`, `updateOne/Many`, `replaceOne`, `deleteOne/Many`, upserts, `bulkWrite`, `findOneAndUpdate`, return values and write concern basics. |
| [02 - Data Types and BSON](02-mongodb-data-types-and-bson.md) | ObjectId, strings, int/long/double/Decimal128, dates, arrays, embedded documents, null versus missing, binary, UUID, type checks and common pitfalls. |
| [03 - Query Operators](03-mongodb-query-operators.md) | Comparison, logical, element, evaluation and array operators, regex, projection, sort/limit/skip, pagination, cursors, `distinct`, counting and dot notation. |
| [04 - Update Operators](04-mongodb-update-operators.md) | `$set`, `$unset`, `$inc`, `$mul`, `$min`, `$max`, `$rename`, `$currentDate`, array updates with modifiers, positional operators, `arrayFilters` and pipeline updates. |

## 4. Stage 3: Querying at Depth and Designing Schemas

| Note | What you learn |
|---|---|
| [05 - Indexes](05-mongodb-indexes.md) | How indexes work, single, compound, multikey, text, geospatial, TTL, partial and unique indexes, and reading query plans. |
| [06 - Aggregation Framework](06-mongodb-aggregation-framework.md) | Pipelines and stages such as `$match`, `$group`, `$project`, `$lookup`, `$unwind`, expressions, and reporting queries. |
| [07 - Data Modeling and Schema Design](07-mongodb-data-modeling-and-schema-design.md) | Embedding versus referencing, relationship patterns, common design patterns and anti-patterns. |
| [08 - Schema Validation](08-mongodb-schema-validation.md) | `$jsonSchema` validators, validation levels and actions, and evolving schemas safely. |

## 5. Stage 4: Reliability and Scale

| Note | What you learn |
|---|---|
| [09 - Transactions and ACID](09-mongodb-transactions-and-acid.md) | ACID guarantees, multi-document transactions, sessions, read and write concerns in transactions, and retry logic. |
| [10 - Replication](10-mongodb-replication.md) | Replica sets, elections and failover, the oplog, read preference, write concern and read concern. |
| [11 - Sharding](11-mongodb-sharding.md) | Horizontal scaling, shard keys, chunks, balancing, `mongos` routing and cluster architecture. |

## 6. Stage 5: Operating in Production

| Note | What you learn |
|---|---|
| [12 - Performance and Query Optimization](12-mongodb-performance-and-query-optimization.md) | `explain`, the profiler, index tuning, working set and memory, and diagnosing slow queries. |
| [13 - Security](13-mongodb-security.md) | Authentication, role-based access control, TLS, network hardening, encryption and auditing. |
| [14 - Backup, Restore and Administration](14-mongodb-backup-restore-and-administration.md) | `mongodump/mongorestore`, snapshots, point-in-time recovery, monitoring, upgrades and routine administration. |

## 7. Stage 6: Real-Time and Special Features

| Note | What you learn |
|---|---|
| [15 - Change Streams](15-mongodb-change-streams.md) | Watching data changes in real time, resume tokens and event-driven designs. |
| [16 - Time Series, GridFS and Special Features](16-mongodb-time-series-gridfs-and-special-features.md) | Time series collections, GridFS for large files, capped collections, views, geospatial and other specialised features. |

## 8. Stage 7: Using MongoDB from Code

| Note | What you learn |
|---|---|
| [17 - MongoDB with Node.js](17-mongodb-with-nodejs.md) | The official Node.js driver: connecting, CRUD, pooling, error handling and sessions. For an ODM, see the Mongoose companion in [../Express/10-express-mongodb-and-mongoose.md](../Express/10-express-mongodb-and-mongoose.md). |
| [18 - MongoDB with Python (PyMongo)](18-mongodb-with-python-pymongo.md) | PyMongo: connecting, CRUD, queries, aggregation, BSON types and good practices from Python. |

## 9. Stage 8: Putting It All Together

| Note | What you learn |
|---|---|
| [19 - Best Practices](19-mongodb-best-practices.md) | A consolidated checklist for schema design, indexing, queries, operations, security and application code. |

---

## 10. Suggested Learning Paths

| Goal | Read in this order |
|---|---|
| Learn MongoDB from zero | 00, 01, 02, 03, 04, then 05, 06, 07 |
| Build an app quickly with Node.js | 00, 01, 03, 04, 05, 17, then [Mongoose in Express](../Express/10-express-mongodb-and-mongoose.md) |
| Build an app quickly with Python | 00, 01, 03, 04, 05, 18 |
| Design a good schema | 02, 07, 08, 05, 19 |
| Reporting and analytics | 03, 06, 05, 12 |
| Prepare for production | 05, 09, 10, 12, 13, 14, 19 |
| Scale a large deployment | 05, 10, 11, 12, 14 |
| React to data changes | 10, 15, 17 |
| Interview revision | The Quick Cheat Sheet and Practice Questions of every note |

---

## 11. Quick Reference

### Shell basics

```js
use shop                          // switch database (interactive shell)
show collections
db.users.find({ city: "Pune" })   // read
db.users.insertOne({ ... })       // create
db.users.updateOne(filter, { $set: { ... } })
db.users.deleteOne(filter)
db.users.createIndex({ email: 1 })
db.users.aggregate([ ... ])
```

### Which note answers which question

| Question | Note |
|---|---|
| How do I install MongoDB and connect? | 00 |
| How do I insert, update and delete? | 01 |
| Which numeric type should I use for money? | 02 |
| How do I filter, sort and paginate? | 03 |
| How do I push to or modify an array? | 04 |
| Why is my query slow? | 05, 12 |
| How do I group, join or compute totals? | 06 |
| Should I embed or reference? | 07 |
| How do I enforce a document shape? | 08 |
| How do I update several documents atomically? | 09 |
| How do I get high availability? | 10 |
| How do I spread data across servers? | 11 |
| How do I secure and back up the database? | 13, 14 |
| How do I react to changes? | 15 |
| How do I use it from my language? | 17, 18 |

### Conventions used in the notes

- Sample data: `shop.users`, `shop.products`, `shop.orders`.
- `seed.js` in note 00 resets the dataset at any time.
- Code blocks are `mongosh` JavaScript unless marked otherwise.
- Outputs in comments are real results from `mongod` 8.x; `ObjectId` values and timestamps will differ on your machine.
