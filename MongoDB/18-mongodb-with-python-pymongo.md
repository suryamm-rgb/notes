# MongoDB with Python (PyMongo)

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [PyMongo overview](#1-pymongo-overview)
2. [Installing](#2-installing)
3. [MongoClient and connecting](#3-mongoclient-and-connecting)
4. [Databases and collections](#4-databases-and-collections)
5. [Create: insert_one and insert_many](#5-create-insert_one-and-insert_many)
6. [Read: find and find_one](#6-read-find-and-find_one)
7. [Query operators](#7-query-operators)
8. [Update operations and update operators](#8-update-operations-and-update-operators)
9. [Delete operations](#9-delete-operations)
10. [Cursors, sorting, pagination](#10-cursors-sorting-pagination)
11. [Aggregation](#11-aggregation)
12. [Indexes](#12-indexes)
13. [Bulk writes](#13-bulk-writes)
14. [Transactions](#14-transactions)
15. [BSON types: ObjectId, datetime, Decimal128](#15-bson-types-objectid-datetime-decimal128)
16. [Error handling](#16-error-handling)
17. [Change streams](#17-change-streams)
18. [Motor: async MongoDB](#18-motor-async-mongodb)
19. [Patterns: repository, FastAPI, and Flask](#19-patterns-repository-fastapi-and-flask)
20. [Common pitfalls](#20-common-pitfalls)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. PyMongo overview

**PyMongo** is the official synchronous Python driver for MongoDB. Documents are plain Python `dict`s, and the API mirrors mongosh closely: `find`, `$set`, aggregation pipelines are the same, only the method names use `snake_case` (`insert_one`, `find_one_and_update`).

Related libraries:

| Library | Purpose |
|---|---|
| `pymongo` | Official sync driver (also contains the async API in recent versions) |
| `motor` | Async wrapper (asyncio/Tornado), used with FastAPI |
| `mongoengine` | ODM (schemas, like Mongoose) |
| `beanie` | Async ODM built on Pydantic and Motor |
| `bson` | Comes with pymongo: `ObjectId`, `Decimal128`, `Binary` |

All outputs in this note are from real runs with pymongo 4.18 and motor 3.7 on Python 3.9 against MongoDB 8.3.

---

## 2. Installing

Use a virtual environment so dependencies stay isolated.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install pymongo
pip install "pymongo[srv]"         # for mongodb+srv:// URIs on older versions
pip install motor                  # async
pip freeze > requirements.txt
```

Check:

```python
import pymongo
print(pymongo.version)             # 4.18.3
```

Do **not** install the separate `bson` package from PyPI; it conflicts with the one bundled in pymongo.

---

## 3. MongoClient and connecting

```python
from pymongo import MongoClient

client = MongoClient("mongodb://127.0.0.1:27017/?replicaSet=rs0")
print(client.admin.command("ping"))
# {'ok': 1.0, '$clusterTime': {...}, 'operationTime': Timestamp(...)}
```

Options as keyword arguments:

```python
client = MongoClient(
    "mongodb://127.0.0.1:27017",
    maxPoolSize=20,
    minPoolSize=2,
    serverSelectionTimeoutMS=5000,
    connectTimeoutMS=5000,
    socketTimeoutMS=45000,
    retryWrites=True,
    appName="shop-api",
    tz_aware=True,            # return timezone-aware datetimes
)
```

Key points:

- `MongoClient()` is **lazy**: it returns immediately and connects in the background. Errors appear on the first operation. Force an early check with `client.admin.command("ping")`.
- It is **thread-safe** and holds a connection pool. Create **one per process** and share it.
- **Fork safety**: do not create the client before `fork()` (gunicorn prefork, multiprocessing) and use it in children. Create it after the fork, in each worker.
- Close with `client.close()` or use it as a context manager:

```python
with MongoClient(uri) as client:
    ...
```

Atlas:

```python
client = MongoClient("mongodb+srv://user:pass@cluster0.abc.mongodb.net/?retryWrites=true&w=majority")
```

Percent-encode special characters in passwords:

```python
from urllib.parse import quote_plus
uri = f"mongodb://{quote_plus('user')}:{quote_plus('p@ss/word')}@host/?authSource=admin"
```

Read the URI from an environment variable:

```python
import os
client = MongoClient(os.environ["MONGODB_URI"])
```

---

## 4. Databases and collections

```python
db = client["shop"]          # or client.shop
users = db["users"]          # or db.users
```

Both access styles are lazy: databases and collections are created on the first write. Use bracket syntax when names contain dashes or clash with attributes.

```python
client.list_database_names()
db.list_collection_names()
db.create_collection("logs", capped=True, size=1_000_000)
client.drop_database("scratch")
users.drop()
```

---

## 5. Create: insert_one and insert_many

```python
r = users.insert_one({"name": "Asha", "email": "a@x.com", "age": 30, "tags": ["x"]})
print(r.inserted_id, type(r.inserted_id).__name__)
# 6b210b9d38257d92da694fcf ObjectId

r = users.insert_many([
    {"name": "Ben", "email": "b@x.com", "age": 25},
    {"name": "Cy", "email": "c@x.com", "age": 41},
])
print(len(r.inserted_ids))
# 2
```

Notes:

- PyMongo **adds `_id`** to the dict you pass in (it mutates it). Re-inserting the same dict raises `DuplicateKeyError`. Use `dict(doc)` copies if you reuse data.
- `insert_many(docs, ordered=False)` continues after errors.
- Keys must be strings and cannot start with `$` or contain `.` in older server versions.
- Python types map to BSON: `dict` to document, `list` to array, `datetime` to date, `int` to int32/int64, `float` to double, `bytes` to binary, `None` to null, `bool` to bool.

---

## 6. Read: find and find_one

```python
users.find_one({"email": "b@x.com"}, {"_id": 0, "name": 1, "age": 1})
# {'name': 'Ben', 'age': 25}

users.find_one({"email": "nobody"})
# None

list(users.find({"age": {"$gte": 30}}, {"_id": 0, "name": 1}).sort("age", -1).limit(5))
# [{'name': 'Cy'}, {'name': 'Asha'}]
```

- `find()` returns a **cursor**, not a list. Wrap in `list()` or iterate with `for`.
- The second argument is the **projection**: `{"field": 1}` includes, `{"field": 0}` excludes. Do not mix include and exclude (except `_id`).
- `find_one` returns a dict or `None`. Always handle `None`.

Counting and distinct:

```python
users.count_documents({"age": {"$gt": 20}})   # 3 (exact)
users.estimated_document_count()              # fast, whole collection
users.distinct("age")                         # [26, 30, 42]
```

Check existence cheaply:

```python
exists = users.find_one({"email": "a@x.com"}, {"_id": 1}) is not None
```

---

## 7. Query operators

Operators are dictionary keys starting with `$`.

```python
users.find({"age": {"$gt": 20, "$lt": 40}})           # range
users.find({"name": {"$in": ["Asha", "Ben"]}})        # membership
users.find({"name": {"$nin": ["Cy"]}})
users.find({"age": {"$ne": 30}})
users.find({"$or": [{"age": {"$lt": 18}}, {"tags": "vip"}]})
users.find({"$and": [{"age": {"$gt": 18}}, {"active": True}]})
users.find({"phone": {"$exists": False}})
users.find({"age": {"$type": "int"}})
users.find({"name": {"$regex": "^a", "$options": "i"}})
users.find({"tags": {"$all": ["a", "b"]}})
users.find({"tags": {"$size": 2}})
users.find({"items": {"$elemMatch": {"sku": "A1", "qty": {"$gt": 1}}}})
users.find({"address.city": "Pune"})                  # dotted path into subdocuments
users.find({"$expr": {"$gt": ["$spent", "$budget"]}}) # compare two fields
```

Regular expressions with Python's `re`:

```python
import re
users.find({"name": re.compile("^a", re.IGNORECASE)})
```

Escape user input before using it in a regex:

```python
users.find({"name": re.compile(re.escape(user_input), re.I)})
```

Never build a filter by merging untrusted JSON directly: a payload such as `{"password": {"$ne": null}}` becomes an operator injection. Validate types (for example require `str`) before querying.

---

## 8. Update operations and update operators

```python
r = users.update_one({"name": "Ben"}, {"$set": {"age": 26}, "$inc": {"logins": 1}})
print(r.matched_count, r.modified_count)     # 1 1

users.update_many({}, {"$set": {"active": True}}).modified_count   # 3
users.replace_one({"name": "Dee"}, {"name": "Dee", "age": 20})
```

Method overview:

| Method | Behaviour |
|---|---|
| `update_one(filter, update)` | First match |
| `update_many(filter, update)` | All matches |
| `replace_one(filter, doc)` | Replace the whole doc (keeps `_id`) |
| `find_one_and_update(...)` | Update and return the document |
| `find_one_and_replace`, `find_one_and_delete` | Same idea |

### 8.1 Field operators

| Operator | Effect | Example |
|---|---|---|
| `$set` | Set field values | `{"$set": {"age": 31}}` |
| `$unset` | Remove a field | `{"$unset": {"temp": ""}}` |
| `$inc` | Add a number | `{"$inc": {"views": 1}}` |
| `$mul` | Multiply | `{"$mul": {"price": 1.1}}` |
| `$min`, `$max` | Keep lower or higher | `{"$max": {"best": 99}}` |
| `$rename` | Rename a field | `{"$rename": {"nm": "name"}}` |
| `$currentDate` | Set to now | `{"$currentDate": {"updatedAt": True}}` |
| `$setOnInsert` | Only when upsert inserts | `{"$setOnInsert": {"createdAt": now}}` |

### 8.2 Array operators

| Operator | Effect |
|---|---|
| `$push` | Append (use `$each`, `$slice`, `$sort` modifiers) |
| `$addToSet` | Append if not present |
| `$pull` | Remove matching elements |
| `$pop` | Remove first (`-1`) or last (`1`) |
| `$pullAll` | Remove several values |
| `$` | Positional: the first matched element |
| `$[]` | All elements |
| `$[name]` | Elements matching an `array_filters` condition |

```python
users.update_one({"name": "Asha"}, {"$push": {"tags": "y"}})
users.update_one({"name": "Asha"}, {"$addToSet": {"tags": "x"}})
print(users.find_one({"name": "Asha"})["tags"])      # ['x', 'y']

users.update_one({"name": "Asha"}, {"$push": {"scores": {"$each": [90, 85], "$slice": -5}}})  # keep last 5
users.update_one({"items.sku": "A1"}, {"$set": {"items.$.qty": 5}})
users.update_one(
    {"_id": oid},
    {"$set": {"items.$[e].qty": 0}},
    array_filters=[{"e.qty": {"$lt": 0}}],
)
```

**Conflict rule**: do not touch the same path with two operators in one update. This real attempt failed:

```python
users.update_one({"name": "Asha"}, {"$push": {"tags": "y"}, "$addToSet": {"tags": "x"}})
# pymongo.errors.WriteError: Updating the path 'tags' would create a conflict at 'tags'
```

Split it into two updates, or use a pipeline update.

### 8.3 Upsert

```python
r = users.update_one(
    {"email": "d@x.com"},
    {"$set": {"lastSeen": datetime.now(timezone.utc)}, "$setOnInsert": {"name": "Dee"}},
    upsert=True,
)
print(r.upserted_id)       # ObjectId on first run, None afterwards
```

### 8.4 find_one_and_update

```python
from pymongo import ReturnDocument

doc = users.find_one_and_update(
    {"name": "Cy"},
    {"$inc": {"age": 1}},
    return_document=ReturnDocument.AFTER,
    projection={"_id": 0},
)
# {'name': 'Cy', 'email': 'c@x.com', 'age': 42, 'active': True}
```

The default returns the document **before** the update. This operation is atomic, so it is perfect for counters, queues, and job claiming:

```python
job = jobs.find_one_and_update(
    {"status": "queued"},
    {"$set": {"status": "running", "startedAt": datetime.now(timezone.utc)}},
    sort=[("priority", -1), ("_id", 1)],
    return_document=ReturnDocument.AFTER,
)
```

### 8.5 Pipeline updates

```python
users.update_many({}, [{"$set": {"full": {"$concat": ["$first", " ", "$last"]}}}])
```

---

## 9. Delete operations

```python
users.delete_one({"email": "d@x.com"}).deleted_count
users.delete_many({"active": False}).deleted_count
users.find_one_and_delete({"name": "Ben"})        # returns the deleted dict
users.drop()
```

`delete_many({})` empties the collection but keeps its indexes. Run a `find` with the same filter first when you want to preview what would be removed.

---

## 10. Cursors, sorting, pagination

```python
cur = users.find({"age": {"$gte": 20}})
for doc in cur:                 # streams in batches
    print(doc["name"])

cur = users.find().sort([("age", 1), ("name", -1)]).skip(20).limit(10)
```

- Sort accepts a field name and direction (`"age", -1`) or a list of tuples for compound sorts. Direction constants: `pymongo.ASCENDING (1)`, `pymongo.DESCENDING (-1)`.
- Chaining methods (`sort`, `skip`, `limit`) must happen before iteration.
- Tuning: `.batch_size(500)`, `.max_time_ms(2000)`, `.hint("email_1")`, `.allow_disk_use(True)`, `.collation({"locale": "en", "strength": 2})`.
- A cursor is single-use. Close it (`cur.close()`) if you stop early, or use `with users.find() as cur:`.
- Cursors time out after 10 minutes of inactivity on the server.

### Pagination

Offset (simple, fine for small data):

```python
def page(n, size=20):
    return list(users.find().sort("_id", 1).skip(n * size).limit(size))
```

Keyset (fast for large data, consistent while data changes):

```python
def after(last_id, size=20):
    q = {"_id": {"$gt": last_id}} if last_id else {}
    return list(users.find(q).sort("_id", 1).limit(size))
```

Return the last `_id` to the client as the cursor for the next page.

---

## 11. Aggregation

```python
pipeline = [
    {"$group": {"_id": "$active", "n": {"$sum": 1}, "avg": {"$avg": "$age"}}},
]
print(list(users.aggregate(pipeline)))
# [{'_id': True, 'n': 3, 'avg': 32.666666666666664}]
```

A fuller example (revenue per customer with join):

```python
top = list(db.orders.aggregate([
    {"$match": {"status": "paid"}},
    {"$group": {"_id": "$userId", "total": {"$sum": "$amount"}, "orders": {"$sum": 1}}},
    {"$sort": {"total": -1}},
    {"$limit": 5},
    {"$lookup": {"from": "users", "localField": "_id", "foreignField": "_id", "as": "user"}},
    {"$unwind": "$user"},
    {"$project": {"_id": 0, "name": "$user.name", "total": 1, "orders": 1}},
], allowDiskUse=True, maxTimeMS=10_000))
```

Faceted counts, date bucketing, and `$merge`:

```python
list(db.events.aggregate([
    {"$group": {"_id": {"$dateTrunc": {"date": "$at", "unit": "day"}}, "n": {"$sum": 1}}},
    {"$sort": {"_id": 1}},
]))

db.sales.aggregate([
    {"$group": {"_id": "$p", "total": {"$sum": "$amt"}}},
    {"$merge": {"into": "sales_by_p", "whenMatched": "replace"}},
])    # remember to consume or just call; $merge returns nothing
```

Tips:

- `$match` and `$sort` first can use indexes.
- Build the pipeline as a list of dicts; assemble conditionally in code:

```python
pipe = [{"$match": {"status": status}}]
if min_amount:
    pipe.append({"$match": {"amount": {"$gte": min_amount}}})
pipe += [{"$sort": {"createdAt": -1}}, {"$limit": 20}]
```

- `explain`: `db.command("explain", {"aggregate": "orders", "pipeline": pipe, "cursor": {}}, verbosity="queryPlanner")`.

---

## 12. Indexes

```python
from pymongo import ASCENDING, DESCENDING, TEXT, IndexModel

users.create_index([("email", ASCENDING)], unique=True)                    # 'email_1'
users.create_index([("last", ASCENDING), ("first", ASCENDING)])            # compound
users.create_index("createdAt", expireAfterSeconds=3600)                    # TTL
users.create_index([("status", 1)], partialFilterExpression={"active": True})
users.create_index([("title", TEXT), ("body", TEXT)])
users.create_index([("loc", "2dsphere")])
users.create_indexes([IndexModel([("a", 1)]), IndexModel([("b", -1)], name="b_desc")])

print([i["name"] for i in users.list_indexes()])
# ['_id_', 'email_1']

users.drop_index("email_1")
```

Check a query plan:

```python
plan = users.find({"email": "c@x.com"}).explain()
print(plan["queryPlanner"]["winningPlan"]["stage"])
# EXPRESS_IXSCAN

stats = users.find({"age": {"$gt": 20}}).explain()["executionStats"]
print(stats["totalDocsExamined"], stats["nReturned"])
```

`create_index` is idempotent for identical definitions, so calling it at startup is safe. A COLLSCAN in the plan for a frequent query means you need an index.

---

## 13. Bulk writes

```python
from pymongo import InsertOne, UpdateOne, UpdateMany, DeleteOne, ReplaceOne

res = users.bulk_write([
    InsertOne({"name": "E", "email": "e@x.com", "age": 50}),
    UpdateOne({"name": "E"}, {"$set": {"age": 51}}),
    ReplaceOne({"name": "F"}, {"name": "F", "age": 1}, upsert=True),
    DeleteOne({"name": "Ben"}),
], ordered=False)

print(res.inserted_count, res.modified_count, res.deleted_count, res.upserted_count)
```

Partial failures raise `BulkWriteError`:

```python
from pymongo.errors import BulkWriteError

try:
    users.bulk_write(
        [InsertOne({"email": "a@x.com"}), InsertOne({"email": "z@x.com"})],
        ordered=False,
    )
except BulkWriteError as e:
    print(e.details["nInserted"], len(e.details["writeErrors"]))
    # 1 1   (the unique-email duplicate failed, the other was inserted)
```

Chunk big imports:

```python
def chunks(it, n):
    buf = []
    for x in it:
        buf.append(x)
        if len(buf) == n:
            yield buf
            buf = []
    if buf:
        yield buf

for batch in chunks(rows, 1000):
    users.insert_many(batch, ordered=False)
```

---

## 14. Transactions

Need a replica set. Use `with_transaction`, which retries transient failures automatically.

```python
def transfer(src, dst, amount):
    with client.start_session() as session:
        def txn(s):
            debit = accounts.update_one(
                {"_id": src, "bal": {"$gte": amount}},
                {"$inc": {"bal": -amount}},
                session=s,
            )
            if debit.modified_count == 0:
                raise ValueError("insufficient funds")
            accounts.update_one({"_id": dst}, {"$inc": {"bal": amount}}, session=s)

        session.with_transaction(txn)

transfer("A", "B", 60)
try:
    transfer("A", "B", 60)
except ValueError as e:
    print("rolled back:", e)
print(list(accounts.find()))
# [{'_id': 'A', 'bal': 40}, {'_id': 'B', 'bal': 60}]
```

Rules:

- Pass `session=s` to **every** operation in the transaction.
- The callback can run several times; avoid side effects like emails inside it.
- Exceptions inside the callback abort and re-raise.
- Keep it short (60-second default limit).
- Manual mode:

```python
with client.start_session() as s:
    with s.start_transaction():
        accounts.update_one(..., session=s)
        accounts.update_one(..., session=s)
    # leaving the block commits; an exception aborts
```

- If a single document update is enough, skip transactions: single-document writes are already atomic.

---

## 15. BSON types: ObjectId, datetime, Decimal128

### 15.1 ObjectId

```python
from bson import ObjectId

oid = ObjectId()
print(oid)                         # 6b210ba70e48244837778c64
print(oid.generation_time)         # 2026-12-15 09:43:03+00:00
print(ObjectId.is_valid("zzz"))    # False
print(str(ObjectId("6b210acfdb6ffd6856779bfb")))

users.find_one({"_id": ObjectId(user_id)})      # convert strings from URLs
```

`ObjectId(bad_string)` raises `bson.errors.InvalidId`. Validate first.

For JSON responses convert it: `str(doc["_id"])`, or use `bson.json_util`:

```python
from bson import json_util
json_util.dumps(doc)            # handles ObjectId, datetime, Decimal128
json.loads(json_util.dumps(doc))
```

### 15.2 datetime and timezones

MongoDB stores dates as **UTC milliseconds**. PyMongo's default behaviour surprises people (real output):

```python
db.ev.insert_one({
    "at": datetime(2026, 12, 15, 10, 0, tzinfo=ZoneInfo("Asia/Kolkata")),
    "naive": datetime(2026, 12, 15, 10, 0),
})
db.ev.find_one({}, {"_id": 0})
# {'at': datetime.datetime(2026, 12, 15, 4, 30), 'naive': datetime.datetime(2026, 12, 15, 10, 0)}
```

- An **aware** datetime is converted to UTC on insert (10:00 IST becomes 04:30 UTC).
- A **naive** datetime is assumed to already be UTC.
- By default reads return **naive UTC** datetimes (no tzinfo).

Recommended: always write aware UTC datetimes and read with `tz_aware=True`:

```python
from datetime import datetime, timezone
from bson.codec_options import CodecOptions

now = datetime.now(timezone.utc)                       # not datetime.utcnow()

client = MongoClient(uri, tz_aware=True)               # all reads are aware (UTC)

coll = db.ev.with_options(codec_options=CodecOptions(tz_aware=True, tzinfo=timezone.utc))
coll.find_one({}, {"_id": 0})
# {'at': datetime.datetime(2026, 12, 15, 4, 30, tzinfo=datetime.timezone.utc), ...}
```

Convert for display in the app layer, never store local times.

Mongo stores milliseconds, so microseconds are truncated.

Date-only values: use `datetime(2026, 12, 15)` (not `date`); PyMongo cannot encode `datetime.date`.

### 15.3 Decimal128 for money

```python
from bson.decimal128 import Decimal128
from decimal import Decimal

db.items.insert_one({"price": Decimal128("19.99")})
price = db.items.find_one()["price"].to_decimal()      # Decimal('19.99')
```

Floats cannot represent 0.1 exactly. Use `Decimal128` or integer cents for money. Aggregation operators (`$sum`, `$multiply`) work with `Decimal128`.

To get `Decimal` automatically, use `TypeRegistry` with a `TypeDecoder`.

### 15.4 Other types

| Python | BSON |
|---|---|
| `int` (fits 32 bits) | int32 |
| `int` (larger) | int64 (`bson.int64.Int64` to force) |
| `float` | double |
| `str` | string |
| `bytes` | binData (`bson.Binary`) |
| `uuid.UUID` | binData subtype 4 (set `uuidRepresentation="standard"`) |
| `re.Pattern` | regex |
| `bson.Timestamp` | internal timestamp |

Set `uuidRepresentation="standard"` on the client to store UUIDs interoperably across languages.

---

## 16. Error handling

All driver exceptions inherit from `pymongo.errors.PyMongoError`.

| Exception | Cause |
|---|---|
| `ServerSelectionTimeoutError` | No server reachable within the timeout |
| `ConnectionFailure` | Network problems (parent of the previous) |
| `AutoReconnect` | Transient failure; operation may be retried |
| `DuplicateKeyError` | Unique index violated (code 11000) |
| `BulkWriteError` | Partial bulk failure |
| `WriteError`, `WriteConcernError` | Server rejected a write |
| `OperationFailure` | Generic server error (has `.code`, `.details`) |
| `ExecutionTimeout` | `maxTimeMS` exceeded |
| `InvalidDocument` | Python value cannot be encoded to BSON |
| `InvalidId` (`bson.errors`) | Bad ObjectId string |

```python
from pymongo import errors

try:
    users.insert_one({"email": "a@x.com"})
except errors.DuplicateKeyError as e:
    print(e.code, e.details["keyValue"])       # 11000 {'email': 'a@x.com'}
except errors.ServerSelectionTimeoutError:
    print("database unreachable")
except errors.PyMongoError as e:
    print("other mongo error", e)
```

Startup check with a short timeout:

```python
client = MongoClient(uri, serverSelectionTimeoutMS=3000)
try:
    client.admin.command("ping")
except errors.PyMongoError as e:
    raise SystemExit(f"MongoDB not reachable: {e}")
```

Retries: with `retryWrites` and `retryReads` (both default true) the driver retries once automatically for transient errors. Add your own retry only for `AutoReconnect` outside those cases, with backoff.

---

## 17. Change streams

Requires a replica set. See `15-mongodb-change-streams.md` for depth.

```python
pipeline = [{"$match": {"operationType": {"$in": ["insert", "update"]}}}]

with db.orders.watch(pipeline, full_document="updateLookup") as stream:
    for change in stream:
        print(change["operationType"], change["documentKey"])
        save_token(stream.resume_token)

# resume later
db.orders.watch(pipeline, resume_after=saved_token)
```

Non-blocking:

```python
with db.orders.watch() as stream:
    while stream.alive:
        change = stream.try_next()
        if change is None:
            continue
        handle(change)
```

---

## 18. Motor: async MongoDB

PyMongo blocks the thread during I/O. In `asyncio` apps (FastAPI, aiohttp), blocking calls freeze the event loop. **Motor** provides the same API with `await`.

```bash
pip install motor
```

```python
import asyncio
import motor.motor_asyncio as m

async def main():
    client = m.AsyncIOMotorClient("mongodb://127.0.0.1:27017/?replicaSet=rs0")
    col = client.pydemo.users

    await col.insert_one({"name": "Asha"})
    n = await col.count_documents({})
    names = [d.get("name") async for d in col.find({}, {"name": 1}).sort("name")]
    print(n, names)
    # 4 [None, 'Asha', 'Cy', 'E']       (real output; None is a doc without 'name')

    doc = await col.find_one({"name": "Asha"})
    await col.update_one({"name": "Asha"}, {"$set": {"age": 31}})

    async with await client.start_session() as s:
        await s.with_transaction(lambda s: col.insert_one({"x": 1}, session=s))

    async with col.watch() as stream:
        async for change in stream:
            ...

asyncio.run(main())
```

Differences from PyMongo:

| PyMongo | Motor |
|---|---|
| `col.find_one(...)` | `await col.find_one(...)` |
| `for d in col.find()` | `async for d in col.find()` |
| `list(col.find())` | `await col.find().to_list(length=100)` |
| `col.aggregate(p)` returns a cursor | `col.aggregate(p)` returns a cursor, use `async for` or `to_list` |

Notes:

- `find()` itself is not awaited (returns a cursor); the iteration is.
- `to_list(length)` needs a number (or `None` for all, mind the memory).
- Create **one** client at app startup, reuse it.
- Motor is a wrapper over PyMongo's thread pool in the past; newer PyMongo versions (4.9+) include a native async API (`pymongo.AsyncMongoClient`), and MongoDB recommends migrating to it:

```python
from pymongo import AsyncMongoClient

client = AsyncMongoClient(uri)
doc = await client.shop.users.find_one({"name": "Asha"})
await client.close()
```

Pick one async stack per project; both have the same method names.

---

## 19. Patterns: repository, FastAPI, and Flask

### 19.1 Project layout

```
app/
  main.py               # FastAPI or Flask app
  config.py             # settings from environment
  db.py                 # client and database singletons
  repositories/
    users.py
  services/
    checkout.py
scripts/
  seed.py
  ensure_indexes.py
tests/
requirements.txt
.env
```

### 19.2 db.py

```python
import os
from pymongo import MongoClient

_client = None

def get_client():
    global _client
    if _client is None:
        _client = MongoClient(os.environ["MONGODB_URI"], maxPoolSize=20, tz_aware=True)
    return _client

def get_db():
    return get_client()[os.environ.get("DB_NAME", "shop")]

def ensure_indexes():
    db = get_db()
    db.users.create_index("email", unique=True)
    db.orders.create_index([("userId", 1), ("createdAt", -1)])
```

### 19.3 Repository

```python
from datetime import datetime, timezone
from bson import ObjectId
from pymongo.errors import DuplicateKeyError
from app.db import get_db

class UserRepo:
    def __init__(self, db=None):
        self.col = (db or get_db()).users

    def create(self, data: dict) -> dict:
        doc = {**data, "createdAt": datetime.now(timezone.utc)}
        try:
            self.col.insert_one(doc)
        except DuplicateKeyError:
            raise ValueError("email already registered")
        return doc

    def get(self, user_id: str):
        if not ObjectId.is_valid(user_id):
            return None
        return self.col.find_one({"_id": ObjectId(user_id)})

    def list(self, after: str | None = None, limit: int = 20):
        q = {"_id": {"$gt": ObjectId(after)}} if after else {}
        return list(self.col.find(q).sort("_id", 1).limit(limit))
```

(The `str | None` syntax needs Python 3.10+. On older versions use `Optional[str]`.)

### 19.4 FastAPI with Motor

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, HTTPException
from motor.motor_asyncio import AsyncIOMotorClient
from bson import ObjectId

@asynccontextmanager
async def lifespan(app):
    app.state.client = AsyncIOMotorClient(os.environ["MONGODB_URI"])
    app.state.db = app.state.client.shop
    await app.state.db.users.create_index("email", unique=True)
    yield
    app.state.client.close()

app = FastAPI(lifespan=lifespan)

@app.get("/users/{user_id}")
async def get_user(user_id: str):
    if not ObjectId.is_valid(user_id):
        raise HTTPException(400, "bad id")
    doc = await app.state.db.users.find_one({"_id": ObjectId(user_id)})
    if not doc:
        raise HTTPException(404, "not found")
    doc["_id"] = str(doc["_id"])
    return doc
```

### 19.5 Flask with PyMongo

```python
from flask import Flask, jsonify, abort
from pymongo import MongoClient

app = Flask(__name__)
client = MongoClient(os.environ["MONGODB_URI"], connect=False)   # connect=False is fork-safe

@app.get("/users/<user_id>")
def get_user(user_id):
    doc = client.shop.users.find_one({"_id": ObjectId(user_id)}, {"password": 0})
    if not doc:
        abort(404)
    doc["_id"] = str(doc["_id"])
    return jsonify(doc)
```

### 19.6 Data validation with Pydantic

```python
from pydantic import BaseModel, EmailStr, Field

class UserIn(BaseModel):
    name: str = Field(min_length=1)
    email: EmailStr
    age: int | None = None

doc = UserIn(**payload).model_dump()
users.insert_one(doc)
```

Validating with Pydantic (or server-side `$jsonSchema`) keeps garbage out of the collection.

### 19.7 Seeding and scripts

```python
# scripts/seed.py
from app.db import get_db, ensure_indexes

db = get_db()
db.users.delete_many({})
db.users.insert_many([{"name": f"user{i}", "email": f"u{i}@x.com", "age": 20 + i} for i in range(100)])
ensure_indexes()
```

### 19.8 Testing

- Use a dedicated test database (`shop_test`) and drop it between tests.
- `mongomock` fakes a MongoDB in memory for simple unit tests, but it does not support everything (transactions, many aggregation stages). Prefer a real `mongod` in CI (Docker service).

---

## 20. Common pitfalls

1. **Forgetting `ObjectId(...)`** when querying by `_id` from a URL string.
2. **Treating `find()` as a list.** It is a cursor: single pass, lazy.
3. **`find_one` returns `None`.** Not checking it gives `TypeError: 'NoneType' object is not subscriptable`.
4. **Naive datetimes.** Without `tz_aware=True`, reads lose timezone info; writing local naive times stores wrong UTC values.
5. **Using `datetime.utcnow()`.** It returns a naive object (and is deprecated). Use `datetime.now(timezone.utc)`.
6. **Mutated documents.** `insert_one(doc)` adds `_id`; inserting the same dict again raises `DuplicateKeyError`.
7. **Two operators on the same field** in one update causes a conflict error (see section 8).
8. **Blocking PyMongo in async code.** Use Motor or `AsyncMongoClient` within asyncio apps.
9. **Creating the client before fork.** Gunicorn preload or multiprocessing: build the client in each worker (or use `connect=False`).
10. **Serializing documents with `json.dumps`.** `ObjectId` and `datetime` are not JSON serializable; convert or use `bson.json_util`.
11. **Float money.** Use `Decimal128` or integer cents.
12. **Operator injection.** Validate types of user input; never pass raw request JSON as a filter.
13. **Unbounded `list(col.find())`.** Page the data.

---

## Quick Cheat Sheet

```python
from pymongo import MongoClient, ASCENDING, DESCENDING, ReturnDocument
from pymongo import InsertOne, UpdateOne, DeleteOne
from pymongo.errors import DuplicateKeyError, PyMongoError
from bson import ObjectId
from datetime import datetime, timezone

client = MongoClient(uri, tz_aware=True, maxPoolSize=20)
col = client["app"]["things"]

col.insert_one({"a": 1});  col.insert_many([{"a": 2}, {"a": 3}])
col.find_one({"_id": ObjectId(s)})
list(col.find({"a": {"$gt": 1}}, {"_id": 0}).sort("a", DESCENDING).limit(10))
col.update_one({"a": 1}, {"$set": {"b": 2}}, upsert=True)
col.find_one_and_update(f, u, return_document=ReturnDocument.AFTER)
col.delete_many({"a": {"$lt": 0}})
col.count_documents({});  col.distinct("a")
list(col.aggregate([{"$group": {"_id": "$k", "n": {"$sum": 1}}}]))
col.bulk_write([InsertOne(d), UpdateOne(f, u), DeleteOne(f2)], ordered=False)
col.create_index([("k", ASCENDING)], unique=True)

with client.start_session() as s:
    s.with_transaction(lambda s: col.update_one(f, u, session=s))

with col.watch() as stream:
    for change in stream: ...

now = datetime.now(timezone.utc)
```

| Task | Method |
|---|---|
| One / many insert | `insert_one`, `insert_many` |
| One / many query | `find_one`, `find` |
| Update | `update_one`, `update_many`, `replace_one` |
| Atomic read-modify-write | `find_one_and_update` |
| Async | `motor` or `AsyncMongoClient`, with `await` and `async for` |

---

## Practice Questions

**1. Why is `MongoClient(...)` not enough to know the database is reachable, and how do you check?**

<details>
<summary>Answer</summary>

The client connects lazily in the background, so construction never fails for an unreachable server. Run `client.admin.command("ping")` (optionally with a small `serverSelectionTimeoutMS`) and catch `ServerSelectionTimeoutError` to fail fast at startup.
</details>

**2. What does `find()` return and how is it different from `find_one()`?**

<details>
<summary>Answer</summary>

`find()` returns a lazy, single-use `Cursor` that you iterate or wrap with `list()`. `find_one()` returns a single dict or `None` when nothing matches, so you must handle `None`.
</details>

**3. What happens when you store `datetime(2026,12,15,10,0, tzinfo=ZoneInfo("Asia/Kolkata"))` and read it back with default settings?**

<details>
<summary>Answer</summary>

It is converted to UTC on insert and returned as a naive datetime `datetime(2026, 12, 15, 4, 30)`. Use `tz_aware=True` (client option or `CodecOptions`) to get aware UTC datetimes, and always write `datetime.now(timezone.utc)`.
</details>

**4. Why does `{"$push": {"tags": "y"}, "$addToSet": {"tags": "x"}}` fail?**

<details>
<summary>Answer</summary>

Two update operators target the same path (`tags`), so the server reports "would create a conflict at 'tags'". Do the updates in two calls or use an aggregation-pipeline update.
</details>

**5. How do you make an atomic counter or claim a queued job?**

<details>
<summary>Answer</summary>

Use `find_one_and_update` with `$inc` (or `$set` on status) and `return_document=ReturnDocument.AFTER`. The read and write happen atomically in one server operation, so two workers cannot claim the same job.
</details>

**6. How do you handle a duplicate email on insert?**

<details>
<summary>Answer</summary>

Create a unique index on `email` and catch `pymongo.errors.DuplicateKeyError`. `e.details["keyValue"]` shows which value conflicted; return HTTP 409 or a friendly message.
</details>

**7. What is the right way to run a multi-document transaction in PyMongo?**

<details>
<summary>Answer</summary>

On a replica set, create a session and call `session.with_transaction(callback)`. Pass `session=s` to every operation in the callback. It retries transient errors automatically, aborts if the callback raises, and commits otherwise.
</details>

**8. Why should you use Decimal128 or integer cents for money?**

<details>
<summary>Answer</summary>

Binary floats cannot represent many decimal fractions exactly (0.1 + 0.2 != 0.3), causing rounding errors. `Decimal128` stores exact decimals, and integer cents avoid fractions altogether.
</details>

**9. When should you use Motor or AsyncMongoClient rather than PyMongo?**

<details>
<summary>Answer</summary>

In asyncio-based applications such as FastAPI or aiohttp. Blocking PyMongo calls would stall the event loop; the async clients expose the same API with `await` and `async for`. Create a single client at startup.
</details>

**10. Why can creating a MongoClient at import time cause trouble with gunicorn or multiprocessing?**

<details>
<summary>Answer</summary>

The client holds background threads and sockets that are not safe to copy across `fork()`. Create the client after the fork, inside each worker (or pass `connect=False`), so every process owns its own pool.
</details>
