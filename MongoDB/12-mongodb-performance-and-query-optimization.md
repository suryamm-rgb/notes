# MongoDB Performance and Query Optimization

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How to Think About Performance](#1-how-to-think-about-performance)
2. [The Lab Data Set](#2-the-lab-data-set)
3. [explain and executionStats](#3-explain-and-executionstats)
4. [Reading a Query Plan](#4-reading-a-query-plan)
5. [COLLSCAN vs IXSCAN](#5-collscan-vs-ixscan)
6. [Covered Queries and Projection](#6-covered-queries-and-projection)
7. [Sorting and the Index Prefix Rule](#7-sorting-and-the-index-prefix-rule)
8. [The Query Planner and Plan Cache](#8-the-query-planner-and-plan-cache)
9. [The Database Profiler](#9-the-database-profiler)
10. [The Slow Query Log](#10-the-slow-query-log)
11. [Working Set and the WiredTiger Cache](#11-working-set-and-the-wiredtiger-cache)
12. [Connection Pooling](#12-connection-pooling)
13. [Pagination Strategies: Range vs Skip](#13-pagination-strategies-range-vs-skip)
14. [Bulk Operations](#14-bulk-operations)
15. [Monitoring Metrics](#15-monitoring-metrics)
16. [Performance Checklist](#16-performance-checklist)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

> Real outputs in this note come from MongoDB 8.3.4 with mongosh 2.9.2 on a laptop, with a 100,000-document collection. Millisecond numbers will vary on your machine, but the ratios (documents examined, keys examined) are exact and are what matter.

---

## 1. How to Think About Performance

Most MongoDB performance problems come from the same few causes:

1. **A query that reads far more documents than it returns** (missing or wrong index).
2. **Too much data pulled over the network** (no projection, huge documents, no pagination).
3. **The working set does not fit in RAM**, so the disk is hit constantly.
4. **Too many connections** or one connection per request.
5. **A schema that forces expensive operations** (huge arrays, unbounded growth, many `$lookup`s).
6. **Slow writes**: too many indexes, no bulk batching, a weak write concern strategy for the workload.

The workflow every time:

```
 measure  ->  find the slow queries (profiler / slow log)
 explain  ->  see how MongoDB executes each (explain executionStats)
 fix      ->  index, rewrite query, projection, schema
 verify   ->  explain again and compare the numbers
```

The golden ratio you are looking for:

```
   totalDocsExamined  ~=  nReturned      (and totalKeysExamined close to it as well)
```

If MongoDB examines 100,000 documents to return 10, you have a problem.

---

## 2. The Lab Data Set

All examples use this collection (100,000 documents):

```js
use perf
let docs = [];
for (let i = 0; i < 100000; i++) {
  docs.push({
    _id: i,
    name: "user" + i,
    age: 18 + (i % 60),
    city: ["Pune", "Delhi", "Mumbai", "Chennai", "Kolkata"][i % 5],
    score: i % 1000,
    created: new Date(1700000000000 + i * 1000)
  });
}
db.users.insertMany(docs);
db.users.countDocuments()   // 100000
```

Only `_id` is indexed at the start.

---

## 3. explain and executionStats

`explain()` shows how MongoDB plans (and optionally executes) a query.

### Three verbosity modes

| Mode | What it does |
|---|---|
| `"queryPlanner"` (default) | Shows the **winning plan** and rejected plans. Does **not** run the query. |
| `"executionStats"` | Runs the winning plan to completion and reports real numbers. |
| `"allPlansExecution"` | Also reports partial execution stats for the rejected candidate plans. |

```js
db.users.find({ age: 30, city: "Mumbai" }).explain("executionStats")
db.users.explain("executionStats").find({ age: 30, city: "Mumbai" })   // same; works for update/delete/aggregate too
db.users.aggregate([...], { explain: true })                           // aggregation
```

Note: `explain("executionStats")` on `update` or `delete` really executes the plan but, through `db.coll.explain()`, does **not** modify data.

### The numbers that matter

Inside `executionStats`:

| Field | Meaning |
|---|---|
| `nReturned` | Documents returned |
| `totalKeysExamined` | Index entries scanned |
| `totalDocsExamined` | Documents loaded from the collection |
| `executionTimeMillis` | Total time |
| `executionStages` | Tree of stages with their own counters |

And in `queryPlanner`:

| Field | Meaning |
|---|---|
| `winningPlan` | The plan MongoDB chose (a tree of stages) |
| `rejectedPlans` | Other candidates |
| `indexFilterSet` | Whether an index filter forced the plan |
| `planCacheKey`, `queryHash` | Identify the query shape |

---

## 4. Reading a Query Plan

A plan is a **tree of stages**. Data flows **from the leaves (bottom) up** to the root.

### Common stages

| Stage | Meaning | Good or bad |
|---|---|---|
| `COLLSCAN` | Scans every document of the collection | Bad on big collections |
| `IXSCAN` | Scans a range of an index | Good |
| `FETCH` | Loads full documents using ids from IXSCAN | Normal |
| `PROJECTION_COVERED` | Returns only index fields, no FETCH | Excellent |
| `PROJECTION_SIMPLE` / `PROJECTION_DEFAULT` | Applies a projection to fetched documents | Normal |
| `SORT` | In-memory sort | Bad on big results (100 MB default limit w/o disk use) |
| `SORT_MERGE` | Merging sorted index scans (for `$or`) | OK |
| `LIMIT`, `SKIP` | Apply limit and skip | Skip can be costly |
| `OR` | Union of plans | OK |
| `COUNT_SCAN` | Count answered from the index | Good |
| `DISTINCT_SCAN` | Distinct values from the index | Good |
| `SHARD_MERGE` / `SINGLE_SHARD` | Sharded plans | See the sharding note |
| `TEXT_MATCH`, `GEO_NEAR_2DSPHERE` | Special indexes | |

### Example plan (index + fetch)

```js
db.users.find({ age: 30, city: "Mumbai" }).explain("executionStats").queryPlanner.winningPlan
```

```js
{
  isCached: false,
  stage: 'FETCH',
  inputStage: {
    stage: 'IXSCAN',
    keyPattern: { age: 1, city: 1 },
    indexName: 'age_1_city_1',
    isMultiKey: false,
    isUnique: false, isSparse: false, isPartial: false,
    indexVersion: 2,
    direction: 'forward',
    indexBounds: {
      age:  [ '[30, 30]' ],
      city: [ '["Mumbai", "Mumbai"]' ]
    }
  }
}
```

Reading it from the bottom: the `IXSCAN` uses index `age_1_city_1` with tight bounds on both fields (`[30, 30]` and `["Mumbai","Mumbai"]`), then `FETCH` loads the matching documents.

### How to judge `indexBounds`

- Tight bounds on all fields = good.
- `[MinKey, MaxKey]` on a field means the index could not narrow on that field (the field is scanned in full).
- If the first field of the index has loose bounds, the whole scan is wide.

### The checklist when you read a plan

1. Is there a `COLLSCAN` on a large collection? Add an index.
2. Is `totalDocsExamined` far larger than `nReturned`? The index is not selective, or the filter fields are not all in the index.
3. Is there a `SORT` stage? Make an index that provides the order.
4. Is `totalKeysExamined` far larger than `nReturned`? The index prefix is weak (for example filter on the second field only).
5. Could this be covered? Consider adding fields to the index and use a projection.

---

## 5. COLLSCAN vs IXSCAN

### Step 1: no index (COLLSCAN)

```js
db.users.find({ age: 30, city: "Mumbai" }).explain("executionStats")
```

Real numbers:

```js
{ nReturned: 1667, keysExamined: 0, docsExamined: 100000, ms: 31 }
```

Plan: `COLLSCAN`. To return 1,667 documents, MongoDB read **all 100,000**. This grows linearly with the collection size.

### Step 2: create a compound index

```js
db.users.createIndex({ age: 1, city: 1 })
```

### Step 3: the same query

```js
{ nReturned: 1667, keysExamined: 1667, docsExamined: 1667, ms: 8 }
```

Plan: `FETCH` -> `IXSCAN`. The index points MongoDB straight to the 1,667 matches: 60 times fewer documents examined. Time falls from 31 ms to 8 ms, and the more data you have, the bigger the gap becomes (index lookups are logarithmic; scans are linear).

### Compound index rules (ESR)

Order the fields of a compound index by the **ESR rule**:

1. **E**quality fields first (`age: 30`).
2. **S**ort fields next.
3. **R**ange fields last (`score: { $gt: 10 }`).

The leftmost-prefix rule: an index `{ a: 1, b: 1, c: 1 }` supports queries on `a`, `a+b`, `a+b+c`, but not efficiently on `b` or `c` alone.

### When a COLLSCAN is fine

- Tiny collections (a few thousand documents).
- A query that returns a large part of the collection anyway (for example 50% of the documents): the index scan with random fetches can be slower than a sequential scan. The planner decides this per query.

### Index costs

Every index:

- Uses RAM and disk (in my lab, `{age, city}` took 573,440 bytes and `{created}` took 1,019,904 bytes; `_id` took 4,096).
- Slows every insert, delete, and update of indexed fields.

```js
db.users.stats().indexSizes
// { _id_: 4096, age_1_city_1: 573440, created_1: 1019904 }
```

Keep only the indexes you use. Find unused ones:

```js
db.users.aggregate([{ $indexStats: {} }, { $project: { name: 1, "accesses.ops": 1, "accesses.since": 1 } }])
```

In my lab the new indexes show `accesses.ops: 0` because they were never used by an actual query in that observation. An index with `ops: 0` after weeks in production is a candidate to drop (hide it first with `db.users.hideIndex("name")` to test the effect safely, then drop).

---

## 6. Covered Queries and Projection

### Projection

A **projection** limits the fields returned. It saves network, memory, and sometimes disk reads.

```js
db.users.find({ age: 30 }, { name: 1, city: 1, _id: 0 })   // inclusion
db.users.find({ age: 30 }, { created: 0 })                 // exclusion
```

Rules: do not mix inclusion and exclusion (except `_id`).

Always project only what the application needs. Returning a 50 KB document when you need two fields wastes bandwidth and cache.

### Covered query

A query is **covered** when:

1. All fields in the **filter** are in one index, and
2. All fields **returned** are in the **same** index, and
3. `_id` is excluded (`_id: 0`) unless it is in the index (it always is in a `_id` index only), and
4. No field is an array (multikey fields cannot cover) or an embedded document path conflict.

MongoDB then answers from the index alone, without ever touching the documents.

```js
db.users.find({ age: 30, city: "Mumbai" }, { _id: 0, age: 1, city: 1 }).explain("executionStats")
```

Real numbers:

```js
{ nReturned: 1667, keysExamined: 1667, docsExamined: 0, ms: 0 }
```

`docsExamined: 0`: **no documents were read at all**. The real plan:

```js
{
  stage: 'PROJECTION_COVERED',
  transformBy: { _id: 0, age: 1, city: 1 },
  inputStage: {
    stage: 'IXSCAN',
    keyPattern: { age: 1, city: 1 },
    indexName: 'age_1_city_1',
    indexBounds: { age: [ '[30, 30]' ], city: [ '["Mumbai", "Mumbai"]' ] }
  }
}
```

There is no `FETCH` stage. Compare the three:

| Plan | keysExamined | docsExamined | time |
|---|---|---|---|
| COLLSCAN | 0 | 100,000 | 31 ms |
| IXSCAN + FETCH | 1,667 | 1,667 | 8 ms |
| Covered | 1,667 | **0** | ~0 ms |

### Practical advice

- Covered queries are ideal for hot, small, read-mostly lookups (autocomplete lists, id lookups, counters).
- Do not bloat an index just to cover a rare query: indexes cost memory and write speed.
- If `_id: 0` is forgotten, the query is not covered (the `_id` is not in the `{age, city}` index) and it does a FETCH.

---

## 7. Sorting and the Index Prefix Rule

A sort can be satisfied in two ways:

1. **Using an index order** (no extra work).
2. **In memory** (a `SORT` stage), limited to **100 MB** per stage unless `allowDiskUse` is on (it is on by default in 6.0+ for most cases).

### Without a supporting index

```js
db.users.find({ score: { $gt: 990 } }).sort({ name: 1 }).explain("executionStats")
```

Real:

```js
{ nReturned: 900, keysExamined: 0, docsExamined: 100000, ms: 24 }
// stages: SORT -> COLLSCAN
```

Two costs: a full collection scan and an in-memory sort.

### With an index that supports filter and sort

```js
db.users.createIndex({ score: 1, name: 1 })
```

The index returns entries already ordered by `score` then `name`, so the `SORT` stage disappears.

### Rules

- A sort uses an index when the sort keys are a prefix of the index (or follow equality fields on the leading keys).
- Directions must match, or be entirely reversed: `{a:1,b:-1}` serves `sort({a:1,b:-1})` and `sort({a:-1,b:1})`, but not `sort({a:1,b:1})`.
- Combine with `limit()`: a top-K sort needs just K items in memory.
- Sort on a non-indexed field over a big set and you will see `SORT` plus the "Sort exceeded memory limit" error when `allowDiskUse` is false.

---

## 8. The Query Planner and Plan Cache

When several indexes could serve a query, MongoDB runs the candidates **in parallel for a short trial** and keeps the one that returns results fastest (the "winning plan"). The winner is stored in the **plan cache** for that **query shape** (same filter structure, sort and projection, different values).

In my lab, after creating `{age:1, score:1}` next to `{age:1, city:1}`:

```js
const e = db.users.find({ age: 30, city: "Mumbai" }).explain("allPlansExecution");
e.queryPlanner.rejectedPlans.length       // 1
e.queryPlanner.winningPlan.inputStage.indexName   // 'age_1_city_1'
```

One rejected plan (`age_1_score_1`) lost, because `age_1_city_1` could narrow both fields.

### Useful commands

```js
db.users.getPlanCache().list()           // cached plans
db.users.getPlanCache().clear()          // clear them
db.users.find({...}).hint({ age: 1, city: 1 })   // force an index (use with care)
db.users.find({...}).hint({ $natural: 1 })       // force a COLLSCAN (to compare)
```

Plans can be evicted when indexes change, the collection changes a lot, or the server restarts. Use `hint` only for debugging or as a last resort; hints are brittle if the index is renamed or dropped.

---

## 9. The Database Profiler

The **profiler** records details about operations in a capped collection `system.profile` **per database**.

### Levels

| Level | Records |
|---|---|
| `0` | Nothing (default) |
| `1` | Only operations slower than `slowms` |
| `2` | **All** operations (very heavy, short debugging sessions only) |

### Step by step

```js
use perf
db.setProfilingLevel(1, { slowms: 5 })
db.getProfilingStatus()
// { was: 1, slowms: 5, slowinprogms: Long('5000'), sampleRate: 1, ok: 1 }
```

Run some queries, then read the profile:

```js
db.users.find({ name: "user99999" }).toArray()
db.users.find({ score: { $gt: 990 } }).sort({ name: 1 }).toArray()

db.system.profile.find(
  {},
  { op: 1, ns: 1, millis: 1, planSummary: 1, keysExamined: 1, docsExamined: 1, nreturned: 1, _id: 0 }
).toArray()
```

Real output (these ran before I added indexes on `name` and `score`):

```js
[
  { op: 'query', ns: 'perf.users', keysExamined: 0, docsExamined: 100000, nreturned: 1,   millis: 20, planSummary: 'COLLSCAN' },
  { op: 'query', ns: 'perf.users', keysExamined: 0, docsExamined: 100000, nreturned: 101, millis: 25, planSummary: 'COLLSCAN' }
]
```

The first query examined 100,000 documents to return 1: a perfect candidate for an index on `name`. (The `nreturned: 101` is the first batch of a cursor that has 900 results: the default first batch is 101 documents.)

### Useful profiler queries

```js
// slowest operations
db.system.profile.find().sort({ millis: -1 }).limit(5)

// operations that scan a lot to return a little
db.system.profile.find({ $expr: { $gt: ["$docsExamined", { $multiply: ["$nreturned", 100] }] } })

// all COLLSCANs
db.system.profile.find({ planSummary: "COLLSCAN" })

// by command shape
db.system.profile.aggregate([
  { $group: { _id: "$queryHash", n: { $sum: 1 }, avgMs: { $avg: "$millis" } } },
  { $sort: { avgMs: -1 } }
])
```

Fields worth knowing in a profile document: `op`, `ns`, `command`, `keysExamined`, `docsExamined`, `nreturned`, `millis`, `planSummary`, `queryHash`, `ts`, `client`, `appName`, `user`, `locks`, `flowControl`, `responseLength`, `cursorExhausted`, `hasSortStage`.

### Notes

- The profile collection is **capped (1 MB by default)**: recent operations only. To keep more history, drop it and recreate a larger capped collection (profiler must be level 0 first).
- On a replica set the profiler is per member (it is not replicated).
- Level 2 hurts performance; use sampling (`sampleRate: 0.1`) with level 1/2 on busy servers.
- Atlas uses the **Performance Advisor** and **Query Profiler** UI built on the same data.

---

## 10. The Slow Query Log

Even without the profiler, `mongod` writes operations slower than **`slowOpThresholdMs`** (default 100 ms) to its **log file** as structured JSON lines, with message `Slow query`.

### Set the threshold

At startup:

```bash
mongod --slowms 50
```

Or in `mongod.conf`:

```yaml
operationProfiling:
  slowOpThresholdMs: 50
  mode: slowOp          # off | slowOp | all
```

At runtime:

```js
db.setProfilingLevel(0, { slowms: 50 })         // changes the threshold for logging (level 0 = log only)
```

The `slowms` setting is **shared** by the log and by profiler level 1, so a single threshold controls both. My lab server was started with `--slowms 50`; `getCmdLineOpts` confirms it:

```js
db.adminCommand({ getCmdLineOpts: 1 }).parsed.operationProfiling
// { slowOpThresholdMs: 50 }
```

### Reading a slow query log line

```json
{"t":{"$date":"2026-12-15T15:10:56.123+05:30"},"s":"I","c":"COMMAND","id":51803,"ctx":"conn12",
 "msg":"Slow query","attr":{"type":"command","ns":"perf.users",
 "command":{"find":"users","filter":{"name":"user99999"},"$db":"perf"},
 "planSummary":"COLLSCAN","keysExamined":0,"docsExamined":100000,"nreturned":1,
 "durationMillis":120,"queryHash":"A1B2C3D4"}}
```

Filter and analyze with `jq`:

```bash
grep '"Slow query"' mongod.log | jq -c '.attr | {ns, durationMillis, planSummary, docsExamined, nreturned}'
grep '"Slow query"' mongod.log | jq -r '.attr.durationMillis' | sort -n | tail
```

The log is the cheapest, always-on way to find slow queries. The profiler is better when you want to query the data with MQL.

---

## 11. Working Set and the WiredTiger Cache

### What is the working set?

The **working set** is the data and indexes your application touches **regularly** (not the whole database). For good performance, the working set (especially the **indexes**) should fit in RAM.

When it does not fit, MongoDB reads from disk constantly (page faults at the OS level / cache misses in WiredTiger): latency jumps from microseconds to milliseconds.

### WiredTiger cache

WiredTiger (the default storage engine) keeps its own cache of uncompressed pages:

- Default size: **the larger of 50% of (RAM - 1 GB), or 256 MB**.
- The rest of RAM is used by the operating system file cache (holding compressed on-disk data), connections, sorts, aggregations.
- Configure it with `--wiredTigerCacheSizeGB` or `storage.wiredTiger.engineConfig.cacheSizeGB`.

My laptop's `mongod` configured:

```js
db.serverStatus().wiredTiger.cache["maximum bytes configured"]
// Long('8053063680')   ~ 7.5 GB
```

### Reading cache health

```js
const c = db.serverStatus().wiredTiger.cache;
({
  max:        c["maximum bytes configured"],
  inCache:    c["bytes currently in the cache"],
  dirty:      c["tracked dirty bytes in the cache"],
  readInto:   c["pages read into cache"],
  writtenFrom:c["pages written from cache"]
})
```

Warning signs:

- `bytes currently in the cache` close to `maximum bytes configured` **and** `pages read into cache` growing fast: the working set does not fit.
- Dirty bytes over ~20% of the cache: writes are not being flushed fast enough (eviction pressure).
- The `mongostat` columns `used` and `dirty`: in my lab, `dirty 1.3%`, `used 1.3%`, i.e. an almost idle cache.

### How to reduce the working set

1. Remove unused indexes (`$indexStats`).
2. Use **partial** indexes (only the subset of documents you query) and **sparse** indexes.
3. Use **projection** and smaller documents (short field names matter at scale, bucket patterns).
4. Archive old data (TTL indexes, separate cold collection, Atlas Online Archive).
5. Keep **indexes small**: index fields of small types, avoid indexing big strings (use hashes if you only need equality).
6. Add RAM, or **shard**.

### Document size and structure

- Max BSON document: **16 MB**; but keep documents small (a few KB is ideal).
- Unbounded arrays make documents grow and move; use the bucket pattern or reference.
- Updates that grow documents cost more than in-place updates.

---

## 12. Connection Pooling

Opening a connection (TCP + TLS + authentication) takes milliseconds and the server dedicates resources to each. Creating a connection per request is a classic performance killer.

### The rule

Create **one `MongoClient` per application process** at startup and reuse it everywhere. The driver keeps a **pool** of connections per server.

```js
// GOOD: one client, created once
const client = new MongoClient(uri, { maxPoolSize: 50, minPoolSize: 5, maxIdleTimeMS: 60000 });
await client.connect();
app.get("/users", async (req, res) => {
  res.json(await client.db("perf").collection("users").find().limit(10).toArray());
});

// BAD: a new client for each request
app.get("/users", async (req, res) => {
  const c = await new MongoClient(uri).connect();   // expensive, leaks connections
  ...
});
```

### Pool settings (driver options / URI)

| Option | Meaning | Default |
|---|---|---|
| `maxPoolSize` | Max connections per server | 100 |
| `minPoolSize` | Connections kept open | 0 |
| `maxIdleTimeMS` | Close idle connections after this long | 0 (no limit) |
| `waitQueueTimeoutMS` | How long a request waits for a free connection | no limit (driver specific) |
| `maxConnecting` | Parallel connection establishments | 2 |
| `connectTimeoutMS` | Timeout while opening a connection | 10 s |
| `socketTimeoutMS` | Timeout for an operation on a socket | 0 |

```
mongodb://host/db?maxPoolSize=50&minPoolSize=5&maxIdleTimeMS=60000&waitQueueTimeoutMS=5000
```

### Sizing

Server side limit: `net.maxIncomingConnections` (default 65536, limited by OS file descriptors). Real constraint: total connections = (app instances) x (maxPoolSize) x (number of servers it connects to) must stay reasonable.

Example: 40 pods x `maxPoolSize` 100 = 4,000 connections per mongod. Each connection uses roughly 1 MB of RAM for the thread stack and buffers. Lower `maxPoolSize` to what you really need (a few dozen is typical). Check what the server sees:

```js
db.serverStatus().connections
// { current: 4, available: 209711, totalCreated: 8, active: 2, rejected: 0, threaded: 4, ... }
```

Meaning: `current` open connections, `available` how many more are allowed, `totalCreated` all-time, `active` doing work right now. If `totalCreated` grows very fast relative to `current`, your app is opening connections in a loop (no pooling).

### Serverless / lambda

Create the client **outside** the handler so warm invocations reuse it, keep `maxPoolSize` small (1 to 5), and consider Atlas connection limits.

### Many `mongos` / sharded cluster

Each application connection to `mongos` fans out into connections to shards. Tune `ShardingTaskExecutorPoolMaxSize` only after measuring.

---

## 13. Pagination Strategies: Range vs Skip

### Skip/limit pagination (offset-based)

```js
db.users.find().sort({ created: 1 }).skip(90000).limit(10)
```

It is simple, and supports "jump to page 9001". But `skip(N)` has to **walk past N entries every time**.

Real numbers (index `{ created: 1 }` exists):

```js
{ nReturned: 10, keysExamined: 90010, docsExamined: 10, ms: 27 }
```

MongoDB scanned **90,010 index keys** to return 10 documents. Page 9,000 costs 9,000 times more than page 1. On a collection with millions of documents, deep pages become very slow, and when items are inserted or deleted between page requests, you also see duplicate or missing items.

### Range pagination (keyset / cursor-based)

Remember the **last value** of the sort key from the previous page and ask for "the next items after it".

```js
// page 1
db.users.find().sort({ created: 1 }).limit(10)
// the client remembers last.created, e.g. ISODate("2023-11-15T01:..."), then
db.users.find({ created: { $gt: lastCreated } }).sort({ created: 1 }).limit(10)
```

Real numbers for the equivalent of page 9,000:

```js
{ nReturned: 10, keysExamined: 10, docsExamined: 10, ms: 0 }
```

Only **10 keys** were examined. Cost is constant, no matter how deep you are.

| | Skip/limit | Range (keyset) |
|---|---|---|
| Keys examined at page 9,000 | 90,010 | **10** |
| Time | 27 ms | ~0 ms |
| Jump to arbitrary page | Yes | No (next/previous only) |
| Stable when data changes | No | Yes |
| Needs an index on the sort key | Helps | Required |

### Handling non-unique sort keys

If many documents share the same value of the sort key, using `$gt` would skip some of them. Add a **unique tiebreaker** (usually `_id`) to both the sort and the filter:

```js
// index: { score: 1, _id: 1 }
db.users.find({
  $or: [
    { score: { $gt: lastScore } },
    { score: lastScore, _id: { $gt: lastId } }
  ]
}).sort({ score: 1, _id: 1 }).limit(10)
```

### Pagination for descending lists and "previous" pages

- Descending: use `$lt` with `sort({ created: -1 })`.
- "Previous page": query with the opposite operator and sort, then reverse the array in the application.

### Total counts

`countDocuments(filter)` has to count all matches. For large collections avoid showing "page 1 of 8,502". Show "next" only, or use `estimatedDocumentCount()` (metadata, instant, for whole collection only), or cache counts.

---

## 14. Bulk Operations

Sending many writes one at a time costs one network round-trip each. Batch them.

### insertMany

```js
db.users.insertMany(docs)                                 // ordered by default
db.users.insertMany(docs, { ordered: false })             // continue after errors, can parallelize
```

- `ordered: true` (default): stops at the first error; operations run in order.
- `ordered: false`: the server may reorder and continues on errors, usually faster.
- The driver splits batches (max 100,000 operations or 48 MB, whichever first); you do not need to chunk yourself, but chunking at around 1,000 to 10,000 documents keeps memory under control.

### bulkWrite

Mix different operations in one request:

```js
db.users.bulkWrite([
  { insertOne:  { document: { _id: 200001, name: "new", age: 25, city: "Pune" } } },
  { updateOne:  { filter: { _id: 1 }, update: { $inc: { score: 5 } } } },
  { updateMany: { filter: { city: "Delhi" }, update: { $set: { tier: "A" } } } },
  { replaceOne: { filter: { _id: 2 }, replacement: { name: "replaced", age: 40 } } },
  { deleteOne:  { filter: { _id: 3 } } },
  { deleteMany: { filter: { age: { $gt: 70 } } } }
], { ordered: false })
```

The result summarizes everything: `insertedCount`, `matchedCount`, `modifiedCount`, `deletedCount`, `upsertedCount`.

Since MongoDB 8.0, `db.adminCommand({ bulkWrite: 1, ... })` can send operations to multiple collections and databases in one request (client-level bulk write in drivers).

### Server-side updates instead of read-modify-write

Bad (two round-trips and a race condition):

```js
const u = db.users.findOne({ _id: 1 }); u.score += 5; db.users.replaceOne({ _id: 1 }, u);
```

Good (one atomic operation):

```js
db.users.updateOne({ _id: 1 }, { $inc: { score: 5 } })
```

Update with an aggregation pipeline for computed updates:

```js
db.users.updateMany({}, [{ $set: { ratio: { $divide: ["$score", 1000] } } }])
```

### Write performance tips

- Fewer indexes mean faster writes. Each insert updates every index.
- Load big data **before** creating secondary indexes, then build the indexes (faster in total).
- Use `w: 1` with a majority-confirmed final batch for bulk imports (only if you can retry the load); otherwise keep `w: "majority"`.
- Use `ordered: false` unless order matters.
- Avoid very large `$in` lists and very large transactions (60 s default lifetime, and keep them under a few hundred operations).
- Put time series data into a **time series collection** (see the special features note).

---

## 15. Monitoring Metrics

### Command line tools

```bash
mongostat --port 27100 -n 2
```

Real output (idle lab server):

```
insert query update delete getmore command dirty used flushes vsize  res qrw arw net_in net_out conn                time
    *0    *0     *0     *0       0     0|0  1.3% 1.3%       0  415G 191M 0|0 0|0   110b    141k    3 Dec 15 15:10:56.359
    *0    *0     *0     *0       0     1|0  1.3% 1.3%       0  415G 187M 0|0 0|0   112b    142k    3 Dec 15 15:10:57.357
```

(A `*` before a number means the operation was replicated, i.e. it is a secondary reporting replicated operations.)

| Column | Meaning |
|---|---|
| insert/query/update/delete/getmore/command | Operations per second |
| dirty / used | % of the WiredTiger cache that is dirty / in use |
| qrw / arw | Queued / active readers and writers |
| net_in / net_out | Network bytes per second |
| conn | Open connections |

`mongotop` shows time spent reading and writing per collection:

```bash
mongotop --port 27100 2
```

```
                    ns    total    read    write    2026-12-15T15:11:00+05:30
        admin.atlascli      0ms     0ms      0ms
    config.collections      0ms     0ms      0ms
config.system.sessions      0ms     0ms      0ms
```

### Server status counters

```js
db.serverStatus().opcounters
// { insert: 300002, query: 21, update: 0, delete: 1, getmore: 3, command: 275 }

db.serverStatus().connections
db.serverStatus().mem
db.serverStatus().globalLock
db.serverStatus().wiredTiger.cache
db.serverStatus().metrics.queryExecutor      // scanned, scannedObjects
db.serverStatus().metrics.document           // returned / inserted / updated / deleted
```

A useful ratio: `metrics.queryExecutor.scannedObjects / metrics.document.returned`. A large value means many queries scan far more than they return.

### Current operations

```js
db.currentOp({ active: true, secs_running: { $gte: 5 } })      // long-running operations
db.killOp(<opid>)                                               // stop a runaway query
```

Set limits so runaway queries cannot hurt you: `maxTimeMS` on operations.

```js
db.users.find({...}).maxTimeMS(2000)
```

### Metrics to watch in production

| Metric | Why | Warning sign |
|---|---|---|
| Operation latency (reads/writes) | User-visible speed | Rising p95/p99 |
| `scannedObjects / returned` | Index efficiency | > 10 sustained |
| Slow queries/min | Regressions | Sudden increase |
| Connections: current vs available | Pool leaks | `current` approaching limit |
| WiredTiger cache used, dirty, evictions | Memory pressure | Used at max, high evictions |
| Page faults / disk IOPS / queue length | Disk bound | Sustained high |
| Queued readers/writers (`qrw`) | Contention | Non-zero for long |
| Replication lag | Stale secondaries | Seconds and growing |
| Oplog window | Safe outage length | Hours falling |
| CPU / RAM / disk free | Capacity | Disk > 80% |
| Index sizes vs RAM | Working set | Index bigger than RAM |
| Ticket availability (concurrent transactions) | Saturation | Zero available tickets |

In Atlas these come built-in with alerts. For self-managed deployments use Prometheus with the MongoDB exporter, Percona Monitoring and Management (PMM), Datadog, or Ops Manager.

---

## 16. Performance Checklist

1. Turn on the **slow query log** with a sensible threshold (50 to 100 ms), look at it weekly.
2. For each slow query, run `explain("executionStats")` and compare `nReturned` with `totalDocsExamined`.
3. Eliminate `COLLSCAN`s on large collections and in-memory `SORT`s using compound indexes following ESR.
4. Use **projection**; use covered queries for hot paths.
5. Replace skip-based deep pagination with **range pagination**.
6. Reuse one `MongoClient`, size the pool, add `maxTimeMS`.
7. Batch writes with `insertMany`/`bulkWrite`; use atomic update operators.
8. Remove unused or redundant indexes (`$indexStats`, `hideIndex`).
9. Keep the working set (indexes first) in RAM; add RAM or shard when it no longer fits.
10. Keep documents small and arrays bounded; use the right schema patterns.
11. Monitor cache, connections, queues, lag, oplog window; set alerts.
12. Re-measure after every change. Never guess.

---

## Quick Cheat Sheet

```js
// Explain
db.c.find(q).explain("executionStats")
db.c.find(q).explain("allPlansExecution")
// look at: nReturned, totalKeysExamined, totalDocsExamined, winningPlan stages

// Indexes
db.c.createIndex({ eq: 1, sort: 1, range: 1 })     // ESR
db.c.aggregate([{ $indexStats: {} }])
db.c.hideIndex("name"); db.c.unhideIndex("name")
db.c.stats().indexSizes
db.c.find(q).hint({ field: 1 })

// Covered
db.c.find({ a: 1 }, { _id: 0, a: 1, b: 1 })       // index {a:1, b:1}

// Profiler / slow log
db.setProfilingLevel(1, { slowms: 50 })
db.system.profile.find().sort({ millis: -1 }).limit(5)
db.getProfilingStatus()

// Pagination (range)
db.c.find({ created: { $gt: last } }).sort({ created: 1 }).limit(20)

// Bulk
db.c.insertMany(docs, { ordered: false })
db.c.bulkWrite([...], { ordered: false })

// Monitor
db.serverStatus().connections / opcounters / wiredTiger.cache
db.currentOp({ active: true, secs_running: { $gte: 5 } })
db.c.find(q).maxTimeMS(2000)
```

```bash
mongostat --port 27017 5
mongotop  --port 27017 5
```

| Concept | One-liner |
|---|---|
| `executionStats` | Runs the query and reports real numbers |
| Good ratio | `docsExamined` close to `nReturned` |
| COLLSCAN | Read the whole collection: bad when big |
| IXSCAN + FETCH | Index finds ids, then fetch documents |
| Covered query | Answer from the index only (`docsExamined: 0`) |
| ESR | Equality, Sort, Range for compound index order |
| Profiler | `system.profile`, levels 0/1/2, per database |
| Slow log | Default 100 ms, JSON lines with "Slow query" |
| Working set | Data + indexes used regularly: should fit in RAM |
| WiredTiger cache | 50% of (RAM - 1 GB) by default |
| Pooling | One MongoClient per process, size `maxPoolSize` |
| Skip pagination | Cost grows with the offset |
| Range pagination | Constant cost, uses last seen key + tiebreaker |
| Bulk | `insertMany`, `bulkWrite`, `ordered: false` |

---

## Practice Questions

**1. What is the single most important ratio to look at in `explain("executionStats")` output?**

<details>
<summary>Answer</summary>

`totalDocsExamined` (and `totalKeysExamined`) compared with `nReturned`. A well-indexed query examines roughly as many documents as it returns. In the lab, the COLLSCAN examined 100,000 documents to return 1,667; with a compound index it examined 1,667.

</details>

**2. What do `COLLSCAN`, `IXSCAN`, `FETCH` and `PROJECTION_COVERED` mean?**

<details>
<summary>Answer</summary>

`COLLSCAN` reads every document in the collection. `IXSCAN` scans an index range. `FETCH` loads the full documents for the ids found by the index. `PROJECTION_COVERED` returns data straight from the index keys with no `FETCH`, so `totalDocsExamined` is 0.

</details>

**3. When is a query covered, and what is a common mistake that prevents it?**

<details>
<summary>Answer</summary>

When all filter fields and all returned fields are in one index, and no indexed field is an array. A common mistake is forgetting `_id: 0` in the projection: `_id` is not part of a secondary index like `{age, city}`, so MongoDB has to fetch documents to return it.

</details>

**4. Explain the ESR rule and design an index for `find({ status: "A", price: { $gt: 10 } }).sort({ date: -1 })`.**

<details>
<summary>Answer</summary>

Equality fields first, then Sort fields, then Range fields. So the index is `{ status: 1, date: -1, price: 1 }`: equality on `status`, then the sort key `date` so that the index order matches the sort (no SORT stage), and the range on `price` last (it can be checked inside the index while scanning).

</details>

**5. What is the difference between profiler level 1 and level 2, and how does the slow query log relate to them?**

<details>
<summary>Answer</summary>

Level 1 records only operations slower than `slowms`, level 2 records everything (heavy). Level 0 records nothing in `system.profile`. The slow query log (the `mongod` log, message "Slow query") uses the same `slowms` threshold (default 100 ms) and is always on even with the profiler at level 0.

</details>

**6. What is the working set and how does the WiredTiger cache relate to it?**

<details>
<summary>Answer</summary>

The working set is the data and indexes accessed regularly by the application. WiredTiger's internal cache (default 50% of RAM minus 1 GB) holds uncompressed pages; if the working set (particularly all the indexes) fits in it plus the OS cache, reads are served from memory. If not, pages are constantly evicted and re-read from disk, causing high latency. Remedies: fewer or smaller indexes, projection, archiving, more RAM, sharding.

</details>

**7. Why should an application create one `MongoClient` per process instead of per request?**

<details>
<summary>Answer</summary>

A client owns a connection pool and monitoring threads. Creating a client (TCP, TLS, authentication, topology discovery) per request is slow and can exhaust the server's connections. Reusing one client lets requests borrow connections from the pool; `maxPoolSize` bounds the total. In the lab's `serverStatus().connections`, a high `totalCreated` relative to `current` reveals the anti-pattern.

</details>

**8. Why does `skip(90000).limit(10)` get slower the deeper you go? What is the alternative?**

<details>
<summary>Answer</summary>

MongoDB must walk past all the skipped entries each time: in the lab it examined 90,010 index keys to return 10 documents. The alternative is range (keyset) pagination: remember the last sort-key value and query `{ created: { $gt: last } }` with the same sort and a limit. It examined only 10 keys and cost remains constant. Add `_id` as a tiebreaker when the sort key is not unique.

</details>

**9. How do `ordered: false` and `bulkWrite` improve write throughput?**

<details>
<summary>Answer</summary>

Batching reduces network round-trips: many operations are sent in one request. With `ordered: false` the server is free to process operations in any order, continues after an error, and can execute in parallel, which is usually faster than stopping at the first failure. `bulkWrite` additionally mixes inserts, updates, replaces and deletes in one call.

</details>

**10. A dashboard is slow. List the steps you would take to find and fix the cause.**

<details>
<summary>Answer</summary>

1) Look at the slow query log or enable profiler level 1 to find the slow operations. 2) Run `explain("executionStats")` and compare `nReturned` with docs/keys examined, check for `COLLSCAN` and `SORT`. 3) Create a compound index following ESR; consider projection or a covered query. 4) Replace deep `skip` with range pagination, add `maxTimeMS`. 5) Check `mongostat`, `serverStatus` for cache pressure, connections and queues. 6) Re-run `explain` and compare. Repeat until the ratios are good.

</details>
