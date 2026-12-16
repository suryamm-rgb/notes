# Python NoSQL, Redis and Caching

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What NoSQL Means and When to Use It](#1-what-nosql-means-and-when-to-use-it)
2. [MongoDB Concepts](#2-mongodb-concepts)
3. [PyMongo CRUD](#3-pymongo-crud)
4. [Queries, Indexes and Explain](#4-queries-indexes-and-explain)
5. [Aggregation Pipeline](#5-aggregation-pipeline)
6. [Async MongoDB: Motor and PyMongo Async](#6-async-mongodb-motor-and-pymongo-async)
7. [ODMs: Beanie, MongoEngine and Pydantic](#7-odms-beanie-mongoengine-and-pydantic)
8. [Redis Fundamentals](#8-redis-fundamentals)
9. [redis-py Usage and Expiry](#9-redis-py-usage-and-expiry)
10. [Pub/Sub and Streams](#10-pubsub-and-streams)
11. [Distributed Locks and Rate Limiting with Redis](#11-distributed-locks-and-rate-limiting-with-redis)
12. [Caching Strategies](#12-caching-strategies)
13. [functools.lru_cache vs Redis](#13-functoolslru_cache-vs-redis)
14. [HTTP Caching and Session Storage](#14-http-caching-and-session-storage)
15. [Redis in a Web Application](#15-redis-in-a-web-application)
16. [Choosing SQL vs NoSQL](#16-choosing-sql-vs-nosql)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. What NoSQL Means and When to Use It

"NoSQL" ("not only SQL") covers databases that do not use the relational table model. The main families:

| Family | Data model | Examples | Typical use |
|---|---|---|---|
| Document | JSON-like documents in collections | MongoDB, CouchDB | flexible entities: profiles, catalogs, CMS content |
| Key-value | key to opaque value | Redis, Memcached, DynamoDB | cache, sessions, counters, queues |
| Wide-column | rows with dynamic columns | Cassandra, ScyllaDB | huge write-heavy time series |
| Graph | nodes and edges | Neo4j | relationships, recommendations |
| Search | inverted index | Elasticsearch, OpenSearch | full-text search |

This note covers the two you will meet most often in Python web development: **MongoDB** (document store) and **Redis** (in-memory key-value store used for caching, sessions, rate limiting and messaging), plus caching strategies.

### Why not always SQL, and why not always NoSQL

Relational databases give you transactions, joins, constraints and a mature ecosystem; NoSQL stores trade some of that for flexible schemas, horizontal scaling or extreme speed. A good default for a web backend is PostgreSQL for the system of record, Redis for caching and ephemeral state, and a specialized store only when a real need appears. Section 18 gives a decision guide.

---

## 2. MongoDB Concepts

MongoDB stores **documents** (BSON, a binary superset of JSON) in **collections**, inside **databases**.

| SQL | MongoDB |
|---|---|
| database | database |
| table | collection |
| row | document |
| column | field |
| primary key | `_id` (auto `ObjectId` if you do not supply one) |
| JOIN | `$lookup` or embedding documents |
| schema | optional (schema-less by default; validation rules possible) |

A document:

```json
{
  "_id": {"$oid": "66b1..."},
  "name": "Ada",
  "age": 36,
  "tags": ["admin", "dev"],
  "address": {"city": "London", "zip": "N1"}
}
```

Documents in one collection can have different fields, and values can be nested objects and arrays. That makes it natural to **embed** related data that is always read together (an order with its line items) instead of joining tables. **Reference** (store another document's id) when data is shared, large or changes independently.

Design guideline: model data for how the application reads it. Embed one-to-few relationships; reference one-to-many that can grow without bound (comments on a viral post); avoid documents beyond 16 MB (the hard document size limit) and arrays that grow forever.

Setup used for the examples here: MongoDB running locally on `localhost:27017`, Python driver `pymongo` 4.18. Install the driver with `pip install pymongo`. For managed hosting use MongoDB Atlas with a `mongodb+srv://` connection string. Every output below was produced against a real local server, using throwaway databases (named `scratch_py_...`) that were dropped afterwards.

---

## 3. PyMongo CRUD

### Connecting

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017", serverSelectionTimeoutMS=3000)
db = client["myapp"]              # database (created lazily on first write)
users = db.users                  # collection (same as db["users"])
```

Create **one `MongoClient` per process** and reuse it; it is thread-safe and manages its own connection pool (default `maxPoolSize=100`). Creating a client per request is a common, costly mistake. `MongoClient` connects lazily, so a wrong URL only fails on the first operation (or after `serverSelectionTimeoutMS`); call `client.admin.command("ping")` at startup to fail fast.

### Create

```python
r = users.insert_one({"name": "Ada", "age": 36, "tags": ["admin", "dev"]})
print(type(r.inserted_id).__name__)          # ObjectId

r = users.insert_many([
    {"name": "Linus", "age": 28, "tags": ["dev"]},
    {"name": "Grace", "age": 45, "tags": ["ops"], "city": "NYC"},
])
print(len(r.inserted_ids))                   # 2
```

### Read

```python
print(users.find_one({"name": "Ada"}, {"_id": 0}))
# {'name': 'Ada', 'age': 36, 'tags': ['admin', 'dev']}

print([d["name"] for d in users.find({"age": {"$gt": 30}}).sort("age", -1)])
# ['Grace', 'Ada']

print([d["name"] for d in users.find({"tags": "dev"})])     # matches array containing "dev"
# ['Ada', 'Linus']
```

`find()` returns a lazy cursor; iterate it, or call `list(...)`. `find_one()` returns a dict or `None`. The second argument is a **projection** (`{"_id": 0}` hides the id; `{"name": 1}` returns only name and `_id`). Chain `.sort(field, direction)`, `.skip(n)`, `.limit(n)`.

Query operators:

| Operator | Meaning |
|---|---|
| `$eq`, `$ne` | equal, not equal |
| `$gt`, `$gte`, `$lt`, `$lte` | comparison |
| `$in`, `$nin` | in a list |
| `$and`, `$or`, `$nor`, `$not` | logic |
| `$exists`, `$type` | field presence and type |
| `$regex` | pattern match |
| `$elemMatch` | array element matching several conditions |
| `$all`, `$size` | array contents, length |

### Update

```python
u = users.update_one({"name": "Ada"}, {"$set": {"age": 37}, "$push": {"tags": "x"}})
print(u.matched_count, u.modified_count)          # 1 1

r = users.update_one({"name": "Zed"}, {"$set": {"age": 1}}, upsert=True)   # insert if missing
print(r.upserted_id is not None)                  # True
```

Update operators: `$set`, `$unset`, `$inc`, `$mul`, `$min`, `$max`, `$push`, `$addToSet` (no duplicates), `$pull`, `$pop`, `$rename`, `$currentDate`. **Forgetting an operator** (`update_one(filter, {"age": 5})`) raises an error, because a replacement document is only allowed with `replace_one`.

Atomic read-modify-write:

```python
from pymongo import ReturnDocument
d = db.users.find_one_and_update({"_id": 1}, {"$inc": {"logins": 1}}, return_document=ReturnDocument.AFTER)
# {'_id': 1, 'name': 'Ada', 'logins': 1}
```

`update_many`, `replace_one`, `find_one_and_delete`, and `bulk_write([UpdateOne(...), InsertOne(...)])` for batches (my bulk run with an upsert reported `upserted_count` of 1).

### Delete

```python
print(users.delete_many({"name": "Zed"}).deleted_count)    # 1
users.delete_one({"_id": some_id})
```

`delete_many({})` empties a collection; `collection.drop()` removes it.

### Counting and ids

```python
print(users.count_documents({}), users.estimated_document_count())   # 3 3
```

`count_documents(filter)` is accurate; `estimated_document_count()` uses metadata and is fast but takes no filter. To query by id from a string, convert: `from bson import ObjectId; users.find_one({"_id": ObjectId(s)})`. `ObjectId` is 12 bytes embedding a timestamp (`oid.generation_time`), a random value and a counter; it is globally unique and roughly time-ordered. Invalid strings raise `bson.errors.InvalidId`; validate user input first.

### Data type gotchas

- Python `datetime` is stored as UTC; PyMongo returns **naive** datetimes unless you create the client with `tz_aware=True`. Always use timezone-aware UTC (`datetime.now(timezone.utc)`).
- `ObjectId` and `datetime` are not JSON serializable directly; convert (`str(doc["_id"])`) before returning from an API. FastAPI needs a custom validator or `str` conversion.
- Dictionary key order matters in comparisons of embedded documents.
- Field names must be strings; avoid dots and leading `$`.
- Integers are 32 or 64-bit; `Decimal` needs `bson.Decimal128`.

---

## 4. Queries, Indexes and Explain

### Indexes

Without an index, MongoDB scans every document in the collection (a collection scan). Indexes (B-trees) speed up filters and sorts.

```python
from pymongo import ASCENDING

users.create_index([("name", ASCENDING)], unique=True)

from pymongo.errors import DuplicateKeyError
try:
    users.insert_one({"name": "Ada"})
except DuplicateKeyError as e:
    print("DuplicateKeyError", e.code)             # DuplicateKeyError 11000

print(sorted(users.index_information()))           # ['_id_', 'name_1']
```

`_id` is always indexed (`_id_`). Index names default to `field_direction`.

Index types and options:

| Index | Example | Use |
|---|---|---|
| Single field | `create_index("email")` | equality, range, sort |
| Compound | `create_index([("user_id", 1), ("created", -1)])` | multiple fields; field order matters (equality fields first, then sort, then range) |
| Unique | `unique=True` | enforce uniqueness |
| Partial | `partialFilterExpression={"active": True}` | index only some documents |
| Sparse | `sparse=True` | skip documents without the field |
| TTL | `create_index("created", expireAfterSeconds=3600)` | auto-delete old documents (sessions, logs); verified `expireAfterSeconds` of 3600 |
| Text | `create_index([("body", "text")])` | basic full-text search |
| Multikey | index on an array field | automatic when indexing arrays |
| 2dsphere | geospatial | location queries |

### Explain

```python
plan = users.find({"name": "Ada"}).explain()["queryPlanner"]["winningPlan"]
print(plan.get("stage"))
# EXPRESS_IXSCAN
```

On my server the query by the unique `name` index reported `EXPRESS_IXSCAN` (a fast-path index lookup in recent versions); you will commonly see `IXSCAN` for an index scan and `COLLSCAN` for a full collection scan, which signals a missing index. Use `explain("executionStats")` to compare `totalDocsExamined` with `nReturned`.

### Gotchas

- Index creation on a large collection takes time and resources; do it deliberately (migrations), not on app start for big data.
- Documents lacking the field count as `null`, so two documents without the field conflict unless the index is sparse or partial.
- Too many indexes slow writes. Remove unused ones (`$indexStats`).
- Unbounded `skip()` pagination is slow; use range queries on an indexed field (`{"_id": {"$gt": last_id}}`).
- Case-insensitive search needs a collation index or regex (regex without anchor cannot use an index well).

---

## 5. Aggregation Pipeline

The **aggregation pipeline** processes documents through stages, each feeding the next (like a Unix pipe). It does filtering, grouping, joins and reshaping on the server.

```python
print(list(users.aggregate([
    {"$unwind": "$tags"},
    {"$group": {"_id": "$tags", "n": {"$sum": 1}}},
    {"$sort": {"n": -1, "_id": 1}},
])))
# [{'_id': 'dev', 'n': 2}, {'_id': 'admin', 'n': 1}, {'_id': 'ops', 'n': 1}, {'_id': 'x', 'n': 1}]
```

Common stages:

| Stage | Purpose |
|---|---|
| `$match` | filter (put it **first** so it can use an index) |
| `$project` | choose, rename or compute fields |
| `$group` | group by a key with accumulators (`$sum`, `$avg`, `$min`, `$max`, `$push`, `$addToSet`, `$first`) |
| `$sort`, `$limit`, `$skip` | ordering and paging |
| `$unwind` | one output document per array element |
| `$lookup` | left outer join with another collection |
| `$addFields` / `$set` | add computed fields |
| `$facet`, `$bucket` | multiple sub-pipelines, histograms |
| `$out`, `$merge` | write results to a collection |

A join plus group, run against two collections (users and orders):

```python
list(db.orders.aggregate([
    {"$match": {"total": {"$gte": 5}}},
    {"$group": {"_id": "$user_id", "revenue": {"$sum": "$total"}, "n": {"$sum": 1}}},
    {"$lookup": {"from": "users", "localField": "_id", "foreignField": "_id", "as": "user"}},
    {"$unwind": "$user"},
    {"$project": {"_id": 0, "name": "$user.name", "revenue": 1, "n": 1}},
    {"$sort": {"revenue": -1}},
]))
# [{'revenue': 35, 'n': 2, 'name': 'Ada'}, {'revenue': 7, 'n': 1, 'name': 'Linus'}]
```

Tips: filter early, project early to reduce data, index the `$lookup` foreign field, remember each pipeline stage has a memory limit (100 MB, use `allowDiskUse=True` for big groupings), and prefer embedding over frequent `$lookup`s, since MongoDB joins are not as cheap as relational ones.

### Transactions

Multi-document ACID transactions exist (`with client.start_session() as s: with s.start_transaction(): ...`) but they require a **replica set** or sharded cluster. On my standalone local server the attempt raised `OperationFailure`, which is expected. Single-document operations are always atomic, which is why embedding related data is the idiomatic way to keep things consistent.

---

## 6. Async MongoDB: Motor and PyMongo Async

For async frameworks (FastAPI) you need an async driver so database waits do not block the event loop.

- **Motor** (`pip install motor`) is the long-standing async wrapper around PyMongo. MongoDB has announced that Motor is deprecated in favor of PyMongo's own native async API; treat Motor as legacy for new projects (check the Motor repository for the current support timeline, which I have not verified here).
- **PyMongo Async API** (`AsyncMongoClient`, PyMongo 4.9 and later) has the same methods as the sync client, but you `await` them.

Both ran against my local server:

```python
import asyncio
from pymongo import AsyncMongoClient

async def main():
    client = AsyncMongoClient("mongodb://localhost:27017", serverSelectionTimeoutMS=3000)
    try:
        col = client.myapp.items
        await col.insert_one({"a": 1})
        print(await col.find_one({}, {"_id": 0}))             # {'a': 1}
        print([d async for d in col.find({})][0]["a"])        # 1
    finally:
        await client.close()

asyncio.run(main())
```

```python
import motor.motor_asyncio as mm

mc = mm.AsyncIOMotorClient("mongodb://localhost:27017")
await mc.myapp.items.insert_one({"b": 2})
doc = await mc.myapp.items.find_one({}, {"_id": 0})           # {'b': 2}
```

Cursors are consumed with `async for`, or `await cursor.to_list(length=100)`. FastAPI usage: create the client in the lifespan handler, store it on `app.state`, close it at shutdown.

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request
from pymongo import AsyncMongoClient

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.mongo = AsyncMongoClient("mongodb://localhost:27017")
    yield
    await app.state.mongo.close()

app = FastAPI(lifespan=lifespan)

@app.get("/items")
async def items(request: Request):
    cursor = request.app.state.mongo.myapp.items.find({}, {"_id": 0}).limit(50)
    return [d async for d in cursor]
```

---

## 7. ODMs: Beanie, MongoEngine and Pydantic

An **ODM** (Object-Document Mapper) maps Python classes to documents, adding validation, typed fields and query helpers. The raw driver returns plain dicts, which is flexible but easy to get wrong in a large codebase. (The libraries in this section were not installed locally; the snippets follow their documentation.)

| ODM | Style | Notes |
|---|---|---|
| **Beanie** | async, built on Pydantic and Motor/PyMongo Async | the natural pairing with FastAPI |
| **MongoEngine** | sync, Django-like `Document` classes | older, mature, large user base |
| **ODMantic** | async, Pydantic based | smaller |
| **Pydantic + raw driver** | validate documents yourself | most control, least magic |

### Beanie

```python
from beanie import Document, Indexed, init_beanie
from pymongo import AsyncMongoClient
from pydantic import BaseModel

class Address(BaseModel):
    city: str

class User(Document):
    name: str
    email: Indexed(str, unique=True)
    age: int = 0
    address: Address | None = None

    class Settings:
        name = "users"                 # collection name

async def startup():
    client = AsyncMongoClient("mongodb://localhost:27017")
    await init_beanie(database=client.myapp, document_models=[User])

async def demo():
    user = User(name="Ada", email="ada@example.com", age=36)
    await user.insert()
    found = await User.find_one(User.email == "ada@example.com")
    adults = await User.find(User.age > 18).sort("-age").limit(10).to_list()
    await found.set({User.age: 37})
    await found.delete()
```

Beanie documents are Pydantic models, so you can return them from FastAPI handlers and get validation for free. It supports relations (`Link[...]`), migrations and aggregation helpers. Check the Beanie docs for which driver (Motor or PyMongo Async) your installed version expects, since this changed recently.

### MongoEngine

```python
from mongoengine import Document, StringField, IntField, connect

connect("myapp", host="mongodb://localhost:27017")

class User(Document):
    name = StringField(required=True, max_length=100)
    email = StringField(required=True, unique=True)
    age = IntField(default=0)

User(name="Ada", email="ada@example.com").save()
for u in User.objects(age__gte=18).order_by("-age"):
    print(u.name)
```

### Choosing

Use Beanie for new async FastAPI projects, MongoEngine for synchronous apps (or Django with `django-mongodb-backend`, the official project, or Djongo), and plain PyMongo plus Pydantic when you want explicit control. Whatever you pick, keep the document structure, indexes and validation in code review, since MongoDB itself will accept anything unless you add JSON Schema validation (`db.create_collection("users", validator={"$jsonSchema": {...}})`).

---

## 8. Redis Fundamentals

**Redis** is an in-memory data structure server. Data lives in RAM (so reads and writes take microseconds), and it can optionally persist to disk. It is single-threaded for command execution, so each command is **atomic**. Typical roles: cache, session store, rate limiter, counter, leaderboard, job queue backend, pub/sub broker, distributed lock.

Redis is not a replacement for your primary database: data can be lost on a crash depending on persistence settings, and it is limited by memory.

### Running it

```bash
docker run -d --name redis -p 6379:6379 redis:7         # quick local server
redis-cli ping                                          # PONG
brew install redis && brew services start redis         # macOS alternative
```

Redis was not installed on my machine, so I verified the redis-py command usage below with `fakeredis` (an in-memory emulation that implements most of the command set). Outputs quoted come from that run; exact timings and Lua-based features (locks, scripts) need a real server.

### Data types

| Type | What it is | Commands (examples) | Use |
|---|---|---|---|
| String | bytes/text/number | `SET`, `GET`, `INCR`, `SETEX` | cache values, counters, tokens |
| Hash | field-value map | `HSET`, `HGET`, `HGETALL`, `HINCRBY` | objects (a user profile), sessions |
| List | ordered, push/pop both ends | `LPUSH`, `RPUSH`, `LPOP`, `BLPOP`, `LRANGE` | simple queues, recent items |
| Set | unique unordered | `SADD`, `SMEMBERS`, `SISMEMBER`, `SINTER` | tags, unique visitors |
| Sorted set | unique members with a score | `ZADD`, `ZRANGE`, `ZREVRANGE`, `ZINCRBY` | leaderboards, time-ordered indexes, sliding windows |
| Stream | append-only log | `XADD`, `XREAD`, `XREADGROUP` | event streams (section 12) |
| Bitmap / HyperLogLog / Geo | specialized | `SETBIT`, `PFADD`, `GEOADD` | flags, approximate unique counts, locations |
| JSON, Search (modules) | Redis Stack | `JSON.SET` | JSON documents, secondary indexes |

Keys are binary-safe strings; use a naming convention with colons: `user:42:profile`, `cache:product:7`, `rl:ip:1.2.3.4`. Avoid huge keys and never use the blocking `KEYS *` in production; use `SCAN`.

### Connection

```python
import redis

r = redis.Redis(host="localhost", port=6379, db=0, decode_responses=True)
r.ping()
```

`decode_responses=True` returns `str` instead of `bytes`. Use a shared connection pool (the client has one built in; create the client once per process). Connection URL form: `redis.from_url("redis://:password@host:6379/0")`, with `rediss://` for TLS. Set socket timeouts (`socket_timeout=2`) so a hung Redis cannot hang your web workers.

---

## 9. redis-py Usage and Expiry

```bash
pip install redis
```

### Strings, expiry and atomic counters

```python
r.set("k", "v", ex=60, nx=True)       # ex = expire in 60 s; nx = only if key does not exist
print(r.get("k"), r.ttl("k"))          # v 60
print(r.set("k", "z", nx=True))        # None  (key exists, not set)

r.incr("hits"); r.incrby("hits", 4)
print(r.get("hits"))                   # 5   (INCR is atomic, safe under concurrency)
```

Expiry commands: `expire(key, seconds)`, `pexpire` (milliseconds), `ttl(key)` (`-1` no expiry, `-2` key missing), `persist(key)` (remove expiry), `set(..., ex=..., px=..., exat=...)`, `getex`. **Expired keys are removed lazily and by background sampling**; you never see an expired key in a read. A plain `SET` on an existing key **clears** its TTL (a classic bug: reset a cached value and it lives forever); pass `ex=` again or use `keepttl=True`.

### Hashes, lists, sets, sorted sets

```python
r.hset("user:1", mapping={"name": "Ada", "age": 36})
print(r.hgetall("user:1"))             # {'name': 'Ada', 'age': '36'}   (values are strings)

r.rpush("q", "a", "b")
print(r.lpop("q"), r.llen("q"))        # a 1

r.sadd("s", "x", "y")
print(sorted(r.smembers("s")))         # ['x', 'y']

r.zadd("lb", {"ada": 10, "bob": 7})
print(r.zrevrange("lb", 0, -1, withscores=True))   # [('ada', 10.0), ('bob', 7.0)]
```

Remember Redis stores strings, so numbers come back as text and you convert. Store structured values in a hash, or serialize to JSON (`r.set(k, json.dumps(obj))`), or use the JSON module of Redis Stack.

### Pipelines and transactions

A **pipeline** batches several commands into one network round trip.

```python
pipe = r.pipeline()                    # transaction=True by default: wraps in MULTI/EXEC
pipe.incr("a"); pipe.expire("a", 60); pipe.get("a")
results = pipe.execute()               # list of replies
```

Use `r.pipeline(transaction=False)` when you only want batching. For optimistic locking use `WATCH key` ... `MULTI` ... `EXEC` (redis-py's `pipe.watch`). For multi-step atomic logic use a **Lua script** (`r.register_script(...)`), which Redis runs atomically.

### Async client

```python
import redis.asyncio as redis

r = redis.from_url("redis://localhost:6379/0", decode_responses=True)
await r.set("k", "v", ex=60)
value = await r.get("k")
await r.aclose()            # redis-py 5.0.1+ (older versions: close())
```

Use the asyncio client inside `async def` handlers. A blocking sync client in an async handler stalls the loop.

### Persistence and eviction (configuration)

| Setting | Meaning |
|---|---|
| RDB snapshots | periodic dumps; fast restart, may lose the last minutes |
| AOF (append-only file) | log of every write; `appendfsync everysec` loses at most about 1 second |
| `maxmemory` + `maxmemory-policy` | what to do when memory is full: `allkeys-lru` (cache use), `volatile-lru`, `noeviction` (queues/data you cannot lose, writes then fail) |

Choose `allkeys-lru` or `allkeys-lfu` for a pure cache, and a persistent configuration plus `noeviction` when Redis holds data you cannot recompute (and use a separate instance for each role).

---

## 10. Pub/Sub and Streams

### Pub/Sub

Publishers send messages to a **channel**; every currently connected subscriber receives them. It is fire-and-forget: if nobody is listening, or a subscriber is disconnected, the message is lost.

```python
ps = r.pubsub()
ps.subscribe("ch")
ps.get_message(timeout=1)              # first message is the subscribe confirmation
r.publish("ch", "hi")
print(ps.get_message(timeout=1)["data"])     # hi
```

Typical uses: broadcasting cache invalidation across app servers, pushing live notifications to WebSocket workers, chat fan-out. Because delivery is at-most-once, use streams or a real broker for anything that must not be lost.

### Streams

A **stream** is an append-only log with ids (`1700000000000-0`), supporting history, multiple readers and **consumer groups** (competing consumers with acknowledgement), like a lightweight Kafka.

```python
r.xadd("events", {"type": "signup", "user": "1"}, maxlen=10000, approximate=True)
print(r.xread({"events": "0"}, count=1)[0][1][0][1])      # {'type': 'signup'}   (fields of the first entry)
```

Consumer group worker loop:

```python
try:
    r.xgroup_create("events", "workers", id="0", mkstream=True)
except redis.ResponseError:                               # BUSYGROUP: group already exists
    pass

while True:
    batches = r.xreadgroup("workers", "worker-1", {"events": ">"}, count=10, block=5000)
    for stream, messages in batches or []:
        for msg_id, fields in messages:
            handle(fields)
            r.xack("events", "workers", msg_id)          # acknowledge: otherwise it stays pending
```

Unacknowledged messages stay in the pending list and can be claimed by another consumer (`XAUTOCLAIM`) if a worker dies, giving at-least-once delivery, so handlers must be idempotent. Cap stream length (`maxlen`) so memory does not grow forever.

For background jobs in Python web apps, use a job library built on Redis rather than hand-rolling: **Celery**, **RQ**, **arq**, **Dramatiq**, or **Huey**.

---

## 11. Distributed Locks and Rate Limiting with Redis

### Locks

When several processes or servers must not do the same thing at once (run a cron job, process one payment), a Redis lock coordinates them. The basic safe primitive is `SET key token NX PX ttl`: set only if absent, with an expiry, so a crashed holder cannot block forever.

```python
import uuid

token = uuid.uuid4().hex
if r.set("lock:report", token, nx=True, px=30_000):       # acquired for up to 30 s
    try:
        run_report()
    finally:
        # release only if we still own it (compare-and-delete must be atomic -> Lua)
        script = "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end"
        r.eval(script, 1, "lock:report", token)
else:
    print("someone else is running it")
```

In my fakeredis check, the first `SET ... NX PX` returned `True` and the second `None`. redis-py wraps this in a helper:

```python
with r.lock("lock:report", timeout=30, blocking_timeout=5):    # needs a real Redis (uses Lua)
    run_report()
```

(fakeredis raised `unknown command 'evalsha'` for `r.lock` without Lua support, so run it against a real server.)

Caveats: the lock expires while the holder is still working if the work takes longer than the TTL, so the holder may overlap with the next one (use a watchdog extension, or make the operation safe anyway with fencing tokens or database constraints). Locks on a single Redis do not survive failover; the Redlock algorithm across several nodes is debated, and for correctness-critical work prefer database-level locks (`SELECT ... FOR UPDATE`, advisory locks) or idempotent operations.

### Rate limiting

**Fixed window counter** (simplest): count requests per key per time window.

```python
def allow(key: str, limit: int, window: int) -> bool:
    pipe = r.pipeline()
    pipe.incr(key)
    pipe.expire(key, window, nx=True)       # set TTL only on first hit (Redis 7+ for NX)
    count, _ = pipe.execute()
    return count <= limit

print([allow("rl:ip", 3, 60) for _ in range(5)])
# [True, True, True, False, False]
```

Use a key that includes the window or identity, for example `rl:{user_id}:{route}`. Weakness: a client can send `limit` requests at the end of one window and `limit` at the start of the next (double burst).

**Sliding window log** with a sorted set (exact but uses more memory):

```python
import time

def allow_sliding(key: str, limit: int, window: int) -> bool:
    now = time.time()
    pipe = r.pipeline()
    pipe.zremrangebyscore(key, 0, now - window)        # drop old entries
    pipe.zadd(key, {f"{now}-{uuid.uuid4().hex}": now})  # record this request
    pipe.zcard(key)
    pipe.expire(key, window)
    _, _, count, _ = pipe.execute()
    return count <= limit
```

**Token bucket** (allows bursts at a steady refill rate) is best done with a Lua script so the read and update are atomic; libraries such as `limits`, `slowapi` and `fastapi-limiter` implement these with Redis backends.

Return `429 Too Many Requests` with a `Retry-After` header when the limit is hit. Decide up front whether to **fail open** (allow requests if Redis is down) or **fail closed**; for most APIs failing open is the better default.

---

## 12. Caching Strategies

A **cache** stores the result of expensive work (a slow query, a remote API call, rendered HTML) so later requests reuse it. Done well, it cuts latency and database load; done badly, it serves stale or wrong data.

```
        read path with a cache
 client -> app -> [cache] --hit--> return
                     | miss
                     v
                  database / API -> store in cache -> return
```

Cache the things that are **read often, expensive to compute, and tolerant of slight staleness**. Do not cache highly personalized or rapidly changing data unless keys include the identity.

### Cache-aside (lazy loading)

The most common pattern. The application manages the cache:

1. Look in the cache. If found (a **hit**), return it.
2. If not (a **miss**), load from the database.
3. Put the value in the cache with a TTL, return it.

```python
import json

def get_user(uid: int) -> dict:
    key = f"user:{uid}"
    cached = r.get(key)
    if cached is not None:
        return json.loads(cached)
    user = db_get_user(uid)                     # slow path
    r.set(key, json.dumps(user), ex=300)        # TTL 5 minutes
    return user
```

I ran this with a counter in `db_get_user`: two calls triggered one database call, and the key's TTL was 300 seconds. On writes, **update the database first, then delete the cache key** (`r.delete(f"user:{uid}")`); the next read repopulates it. Deleting is safer than updating the cache in place, which can race with concurrent writers and leave stale data.

### Other patterns

| Pattern | How | Trade-off |
|---|---|---|
| **Cache-aside** | app reads/writes cache and DB separately | simple; first request is slow; staleness until TTL or invalidation |
| **Read-through** | cache layer loads from the DB itself on a miss | cleaner app code; needs cache-provider support |
| **Write-through** | each write updates cache and DB together | cache always fresh; writes are slower; caches data that may never be read |
| **Write-behind (write-back)** | write to cache, flush to DB asynchronously | very fast writes; risk of data loss if the cache dies |
| **Refresh-ahead** | refresh popular entries before they expire | no latency spikes; wasted work for unused keys |

### TTL (time to live)

Every cache entry should have an expiry so mistakes self-heal and memory stays bounded. Choose TTLs by how stale the data may be: seconds for counters and feeds, minutes for product pages, hours or days for rarely changing reference data. **Add random jitter** (for example TTL plus or minus 10 percent) so many keys written together do not expire in the same instant.

### Invalidation

"There are only two hard things in computer science: cache invalidation and naming things." Strategies:

- **TTL only**: simplest, accept staleness.
- **Explicit delete on write**: delete the key when the underlying data changes (must remember every write path).
- **Versioned keys**: include a version in the key (`product:7:v12`) and bump the version on change; old keys simply expire.
- **Tag/group invalidation**: keep a set of keys per entity (`SADD tag:user:1 key1 key2`) and delete them together.
- **Event-driven**: publish an invalidation event (Redis pub/sub, a message queue, database change capture) so all servers drop their local copies.

### Cache stampede (thundering herd)

When a hot key expires, hundreds of concurrent requests all miss and hit the database at once, which can overload it. Mitigations:

1. **Single-flight lock**: the first request takes a short lock and rebuilds the value; others wait or serve the stale value.

```python
def get_report(key: str):
    v = r.get(key)
    if v is not None:
        return json.loads(v)
    if r.set(f"lock:{key}", "1", nx=True, ex=10):        # only one rebuilder
        try:
            value = build_report()                        # expensive
            r.set(key, json.dumps(value), ex=300)
            return value
        finally:
            r.delete(f"lock:{key}")
    time.sleep(0.05)                                      # others briefly wait and re-check
    return get_report(key)                                # add a retry limit in real code
```

2. **Stale-while-revalidate**: keep a soft and a hard TTL; serve stale data past the soft TTL while one worker refreshes in the background.
3. **TTL jitter** and **refresh-ahead** for known hot keys.
4. **Negative caching**: cache "not found" results briefly (for example 30 s) to stop repeated lookups of missing ids (cache penetration), and use a Bloom filter for large id spaces.

### Other pitfalls

- Caching a value that includes per-user data under a shared key leaks data between users; put the user or tenant id in the key.
- Serialization: store JSON or MessagePack, not `pickle` (unsafe to load from a shared cache if it can be tampered with).
- Cache failures must degrade gracefully: wrap cache calls in try/except, set short timeouts, and fall back to the database.
- Do not cache errors (a transient failure becomes persistent).
- Measure the **hit ratio** (`INFO stats` keyspace_hits/misses); a cache with a low hit rate is just overhead.
- A cache adds a second source of truth; keep the database authoritative.

---

## 13. functools.lru_cache vs Redis

Python's standard library has an in-process cache for pure functions.

```python
import functools

@functools.lru_cache(maxsize=2)
def sq(n):
    print("compute", n)
    return n * n

sq(2); sq(2); sq(3); sq(4); sq(2)
print(sq.cache_info())
```

Real output:

```
compute 2
compute 3
compute 4
compute 2
CacheInfo(hits=1, misses=4, maxsize=2, currsize=2)
```

The second `sq(2)` was a hit; after `sq(3)` and `sq(4)` filled the two slots, `2` was the **least recently used** and was evicted, so the last `sq(2)` recomputed (LRU eviction). `sq.cache_clear()` empties it and `sq.cache_info()` reports statistics.

Variants and rules:

- `functools.cache` (3.9+) is an unbounded cache (`lru_cache(maxsize=None)`), the right tool for small, fixed domains.
- Arguments must be **hashable** (no lists or dicts).
- `lru_cache` on a method keeps `self` alive (memory leak) and caches per instance; prefer `functools.cached_property` for per-instance computed attributes.
- It has **no expiry** (no TTL) and no invalidation of single entries. For time-based expiry use `cachetools.TTLCache` (`pip install cachetools`).
- It does not work with `async def` functions directly (it would cache the coroutine object); use `async-lru` or cache the awaited result yourself.

### Which one to use

| | `lru_cache` / `cachetools` | Redis |
|---|---|---|
| Scope | one Python process | shared across processes and servers |
| Speed | nanoseconds (a dict lookup) | around 0.1 to 1 ms (network round trip) |
| Consistency | each worker has its own copy (4 workers = 4 caches, inconsistent) | single shared cache |
| Survives restart | no | optional persistence |
| Invalidation | local only | `DEL`, TTL, pub/sub for everyone |
| Value types | any Python object | serialized (JSON, bytes) |
| Memory | uses worker memory | separate server, bounded by `maxmemory` |
| Setup | none | a Redis service to run and monitor |

Use `lru_cache` for pure, deterministic, cheap-to-store computations (parsing a config, compiling a regex, a settings object: `@lru_cache def get_settings()`), and for reference data that is identical in every process. Use Redis when multiple workers or servers must share a cache, when you need TTL and explicit invalidation, or when the cached data is large and should not be duplicated in every worker. Combine them as a two-level cache: a tiny in-process cache with a few seconds TTL in front of Redis for the hottest keys.

Related libraries: `cachetools` (TTL, LFU), `aiocache` (async, Redis/memcached backends), `fastapi-cache2` (decorator for FastAPI endpoints), `django.core.cache` (Django's cache framework with Redis backend), `Flask-Caching`, `dogpile.cache`.

---

## 14. HTTP Caching and Session Storage

### HTTP caching recap

Caching can also happen outside your app, which is the cheapest cache of all: the browser or a CDN answers without touching your server. You control it with response headers.

```
Cache-Control: public, max-age=300           # browsers and CDNs may reuse for 5 minutes
Cache-Control: private, max-age=60           # only the user's browser
Cache-Control: no-store                      # sensitive data, never cache
ETag: "abc123"                               # validator; client sends If-None-Match, you reply 304
```

```python
from fastapi import FastAPI, Response

app = FastAPI()

@app.get("/catalog")
def catalog(response: Response):
    response.headers["Cache-Control"] = "public, max-age=300"
    return load_catalog()
```

Fingerprinted static assets (`app.3f9a2c.js`) can use `max-age=31536000, immutable`. Set `Vary` on headers that change the response (`Accept-Encoding`, `Accept-Language`, `Origin`). A CDN in front (Cloudflare, Fastly, CloudFront) can cache API GETs for anonymous traffic, with `s-maxage` for shared-cache lifetime and purge APIs for invalidation. Full details are in the HTTP note.

### Session storage

HTTP is stateless, so a login needs state somewhere. Options:

| Approach | Where state lives | Notes |
|---|---|---|
| **Signed cookie session** | in the cookie itself (signed, maybe encrypted) | no server storage; size-limited (about 4 KB); cannot be revoked before expiry. Flask default, Starlette `SessionMiddleware`, Django `signed_cookies` backend |
| **Server-side session in Redis** | cookie holds a random session id; data in Redis | fast, shared across servers, easy logout/revocation, TTL gives expiry |
| **Server-side session in database** | table of sessions | durable, slower; Django default (`django_session` table) |
| **JWT in header/cookie** | in the token | stateless; revocation is hard, keep short-lived, pair with refresh tokens |

A minimal Redis session store:

```python
import json, secrets

SESSION_TTL = 3600

def create_session(user_id: int) -> str:
    sid = secrets.token_urlsafe(32)                        # unguessable id
    r.set(f"sess:{sid}", json.dumps({"user_id": user_id}), ex=SESSION_TTL)
    return sid                                              # put in an HttpOnly, Secure, SameSite cookie

def load_session(sid: str) -> dict | None:
    key = f"sess:{sid}"
    data = r.get(key)
    if data is None:
        return None
    r.expire(key, SESSION_TTL)                              # sliding expiration
    return json.loads(data)

def destroy_session(sid: str) -> None:
    r.delete(f"sess:{sid}")                                 # instant logout / revocation
```

Practices: generate ids with `secrets`, never sequential; set cookies `HttpOnly; Secure; SameSite=Lax`; rotate the session id at login to prevent fixation; store only what you need (user id, not the whole profile); keep an index `user_sessions:{uid}` (a set) if you want "log out everywhere". Django: `SESSION_ENGINE = "django.contrib.sessions.backends.cache"` with a Redis cache backend (or `cached_db`) uses this pattern out of the box; `django-redis` and `redis` are needed.

---

## 15. Redis in a Web Application

Typical set of jobs Redis does for a full stack app, with client library choices:

| Job | Redis feature | Library |
|---|---|---|
| Cache | strings with TTL | redis-py, `django-redis`, `fastapi-cache2`, `aiocache` |
| Sessions | strings/hashes with TTL | Django cache sessions, `starsessions`, Flask-Session |
| Rate limiting | counters, sorted sets | `slowapi`, `fastapi-limiter`, `limits`, `django-ratelimit` |
| Background jobs | lists/streams | Celery, RQ, arq, Dramatiq |
| Real-time fan-out | pub/sub | WebSocket workers with `broadcaster`, Django Channels (`channels-redis`) |
| Leaderboards | sorted sets | redis-py |
| Distributed locks | `SET NX PX` | redis-py `lock`, `python-redis-lock` |
| Idempotency keys | `SET NX EX` | redis-py |
| Feature flags, config | hashes | redis-py |

### Idempotency key with Redis

```python
def claim(idempotency_key: str, ttl: int = 86400) -> bool:
    return bool(r.set(f"idem:{idempotency_key}", "in-progress", nx=True, ex=ttl))

# first request: claim() is True -> process, then r.set(key, json.dumps(result), ex=ttl)
# retry: claim() is False -> return the stored result (or 409 while still in progress)
```

### FastAPI dependency

```python
import redis.asyncio as redis
from fastapi import Depends, FastAPI, Request

app = FastAPI()

@app.on_event("startup")           # newer code uses a lifespan handler instead
async def startup():
    app.state.redis = redis.from_url("redis://localhost:6379/0", decode_responses=True)

def get_redis(request: Request) -> redis.Redis:
    return request.app.state.redis

@app.get("/hits")
async def hits(r: redis.Redis = Depends(get_redis)):
    return {"hits": await r.incr("hits")}
```

### Operating Redis safely

- Never expose Redis to the public internet; bind to localhost or a private network, require a password/ACL, and use TLS (`rediss://`) over untrusted networks.
- Set `maxmemory` and an eviction policy; monitor memory, hit rate, evictions, connected clients and slow commands (`SLOWLOG`).
- Avoid O(N) commands on big collections in production (`KEYS`, `SMEMBERS` on huge sets, `HGETALL` on big hashes); use `SCAN`, `SSCAN`, `HSCAN`.
- Namespace keys per environment/application, and keep large values small (a few KB, not megabytes).
- Use a managed service (ElastiCache, Upstash, Redis Cloud, Azure Cache) for production if you do not want to operate replication and failover (Redis Sentinel/Cluster). Note that Redis changed its license in 2024; **Valkey** is a compatible open-source fork, and redis-py generally works with both.

---

## 16. Choosing SQL vs NoSQL

| Question | Leans towards |
|---|---|
| Data has clear relationships, many joins and reports | SQL (PostgreSQL) |
| Need multi-row transactions and strong integrity | SQL |
| Schema changes often, documents are self-contained | MongoDB |
| Each read fetches one whole aggregate (an order with items) | MongoDB or JSONB in PostgreSQL |
| Need ad hoc queries and analytics by many dimensions | SQL |
| Temporary, fast-changing, expirable data | Redis |
| Write throughput beyond one server, simple access patterns | Cassandra/DynamoDB/sharded MongoDB |
| Full-text search and relevance ranking | Elasticsearch/OpenSearch (or PostgreSQL full-text) |
| Relationship traversal (friends of friends) | graph DB (or recursive SQL) |

Practical advice:

- **Start with PostgreSQL.** It handles relational data, JSONB documents, full-text search, arrays, queues (`SKIP LOCKED`), and scales well beyond what most applications need.
- Add Redis early for caching, sessions and rate limits; it is cheap and well understood.
- Choose MongoDB deliberately: when the data really is document-shaped, access patterns are known, and your team will handle schema discipline (validation, migrations of document shapes, indexes) that a relational database would otherwise enforce for you.
- "Schemaless" means the schema lives in your application code. Old documents with old shapes remain; handle versions (`schema_version` field) and write migration scripts.
- Polyglot persistence (several databases) multiplies operational cost: backups, monitoring, upgrades, consistency across stores. Add a store only when it removes a real problem.
- Consistency: SQL gives ACID across tables; MongoDB gives atomic single-document writes (multi-document transactions need a replica set); Redis commands are atomic individually. Systems combining stores need patterns such as the outbox, idempotency and eventual consistency.
- CAP in one line: during a network partition a distributed system must choose consistency or availability; many NoSQL systems default to availability with eventual consistency, a single-node PostgreSQL does not face the question.

Example architecture for a typical product:

```
 PostgreSQL ........ users, orders, payments (source of truth, transactions)
 Redis ............. cache, sessions, rate limits, job queue broker
 MongoDB (optional)  product catalog with varying attributes, activity feeds
 Object storage .... uploaded files (S3), with only metadata in the database
 Search (optional).. Elasticsearch/OpenSearch fed from the primary data
```

---

## Quick Cheat Sheet

```python
# PyMongo
client = MongoClient(url)                         # one per process
col = client.db.collection
col.insert_one(doc); col.insert_many([...])
col.find_one(filter, {"_id": 0}); col.find(filter).sort("f", -1).skip(n).limit(m)
col.update_one(filter, {"$set": {...}, "$inc": {...}, "$push": {...}}, upsert=True)
col.delete_one(filter); col.delete_many(filter)
col.find_one_and_update(f, upd, return_document=ReturnDocument.AFTER)
col.create_index([("f", 1)], unique=True); col.create_index("created", expireAfterSeconds=3600)
col.aggregate([{"$match": ...}, {"$group": ...}, {"$lookup": ...}, {"$sort": ...}])
col.find(f).explain()["queryPlanner"]["winningPlan"]
AsyncMongoClient(url)  # PyMongo 4.9+; await every call; async for on cursors

# redis-py
r = redis.Redis(decode_responses=True)
r.set(k, v, ex=60, nx=True); r.get(k); r.incr(k); r.expire(k, 60); r.ttl(k); r.delete(k)
r.hset(k, mapping={...}); r.hgetall(k); r.rpush(k, v); r.lpop(k); r.sadd(k, v); r.zadd(k, {m: score})
pipe = r.pipeline(); pipe.incr(k); pipe.expire(k, 60); pipe.execute()
r.publish(ch, msg); ps = r.pubsub(); ps.subscribe(ch)
r.xadd(stream, fields); r.xreadgroup(group, consumer, {stream: ">"}, block=5000); r.xack(...)
r.set("lock:x", token, nx=True, px=30000)         # lock primitive; release with a Lua compare-and-delete
```

| Topic | Remember |
|---|---|
| MongoDB model | embed what you read together, reference what grows unbounded |
| ObjectId / datetime | convert to str / use tz-aware UTC before JSON |
| Transactions | multi-document need a replica set; single-document ops are atomic |
| Redis TTL | `SET` without `ex` clears an existing TTL |
| Cache-aside | read cache, miss -> DB -> set with TTL; on write update DB then delete key |
| Stampede | single-flight lock, TTL jitter, stale-while-revalidate, negative caching |
| lru_cache | per process, no TTL, hashable args; Redis is shared and expirable |
| Sessions | cookie holds random id; data in Redis with TTL; rotate id at login |
| Rate limit | counter + expire (fixed window), sorted set (sliding), token bucket in Lua |
| Choice | PostgreSQL first, Redis for ephemeral state, MongoDB when data is truly document-shaped |

---

## Practice Questions

**1. When would you embed related data in a MongoDB document, and when reference it?**

<details><summary>Answer</summary>

Embed when the data is read together with its parent and the relationship is one-to-few and bounded (an order and its line items); this makes reads a single fast, atomic operation. Reference (store the other document's `_id`) when the related data is shared across documents, large, changes independently or can grow without limit (comments on a post), remembering the 16 MB document limit.
</details>

**2. What does `update_one({"name": "Ada"}, {"$set": {"age": 37}})` return, and what does `upsert=True` change?**

<details><summary>Answer</summary>

An `UpdateResult` with `matched_count` and `modified_count` (1 and 1 if a document matched and changed). With `upsert=True`, if nothing matches, MongoDB inserts a new document built from the filter and update, and `upserted_id` is set.
</details>

**3. Why are `MongoClient` instances created once per process, and what must you convert before putting a document into a JSON response?**

<details><summary>Answer</summary>

A client is thread-safe and owns a connection pool, so creating one per request wastes connections and time. `ObjectId` (and `datetime`, `Decimal128`) are not JSON serializable, so convert them, for example `str(doc["_id"])` and ISO-formatted datetimes, before returning the document.
</details>

**4. What does the `$lookup` stage do and what are its cost implications?**

<details><summary>Answer</summary>

It performs a left outer join from the pipeline's collection to another collection on `localField`/`foreignField`, adding matches as an array (often followed by `$unwind`). Joins are less efficient than in relational systems, so index the foreign field, filter with `$match` first, and prefer embedding data that is always read together.
</details>

**5. Explain cache-aside and how to handle writes.**

<details><summary>Answer</summary>

The application checks the cache first; on a miss it loads from the database, stores the value with a TTL and returns it. On a write, update the database and then delete (invalidate) the cache key so the next read repopulates it; deleting is safer than updating the cache in place because it avoids races that leave stale data.
</details>

**6. What is a cache stampede and name two mitigations.**

<details><summary>Answer</summary>

When a popular key expires, many concurrent requests miss simultaneously and all hit the database. Mitigate with a single-flight lock (one request rebuilds, others wait or serve stale), TTL jitter so keys do not expire together, stale-while-revalidate or refresh-ahead, and negative caching for missing items.
</details>

**7. Why might a plain `SET` bug cause a cached value to never expire?**

<details><summary>Answer</summary>

A `SET` on an existing key removes its TTL unless you pass `ex`/`px` again (or `keepttl=True`). If code refreshes a value with `r.set(key, value)` after the first cached write, the key becomes persistent.
</details>

**8. Compare `functools.lru_cache` with Redis for caching.**

<details><summary>Answer</summary>

`lru_cache` is an in-process, nanosecond-fast cache for pure functions with hashable arguments; it has no TTL, no selective invalidation, and every worker process holds its own copy. Redis is a network service (sub-millisecond to millisecond) shared by all workers and servers, with TTLs, explicit deletion and bounded memory. Use `lru_cache` for cheap per-process computations or settings, and Redis for shared, expirable data.
</details>

**9. How does Redis Pub/Sub differ from Streams in delivery guarantees?**

<details><summary>Answer</summary>

Pub/Sub is fire-and-forget: only subscribers connected at publish time receive the message, and nothing is stored, so it is at-most-once. Streams are an append-only log that stores entries, lets consumers read history and use consumer groups with acknowledgements (`XACK`), giving at-least-once delivery so handlers must be idempotent.
</details>

**10. Give a safe way to implement a Redis lock and its main limitation.**

<details><summary>Answer</summary>

Acquire with `SET lock:name <random token> NX PX <ttl>` so only one client succeeds and the lock expires if the holder crashes; release with an atomic Lua compare-and-delete that checks the token is still yours. The limitation is that if the work outlives the TTL another client may acquire the lock and overlap, and a single-node lock does not survive failover, so critical correctness should also rely on database constraints or idempotent operations.
</details>
