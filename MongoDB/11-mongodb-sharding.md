# MongoDB Sharding

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is Sharding and Why Do We Need It](#1-what-is-sharding-and-why-do-we-need-it)
2. [Sharded Cluster Architecture](#2-sharded-cluster-architecture)
3. [Shard Keys](#3-shard-keys)
4. [Ranged Sharding](#4-ranged-sharding)
5. [Hashed Sharding](#5-hashed-sharding)
6. [Chunks and the Balancer](#6-chunks-and-the-balancer)
7. [Query Routing, Targeted Queries and Scatter-Gather](#7-query-routing-targeted-queries-and-scatter-gather)
8. [Choosing a Good Shard Key](#8-choosing-a-good-shard-key)
9. [Zones](#9-zones)
10. [Jumbo Chunks](#10-jumbo-chunks)
11. [Changing a Shard Key: Refining and Resharding](#11-changing-a-shard-key-refining-and-resharding)
12. [Setting Up a Sharded Cluster Step by Step](#12-setting-up-a-sharded-cluster-step-by-step)
13. [The sh Commands](#13-the-sh-commands)
14. [Operational Notes and Limitations](#14-operational-notes-and-limitations)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

> This note is explained conceptually; I did not build a cluster. The shell commands are standard `mongosh` helpers (verified against MongoDB 8.x behavior) and the `mongos` binary is available at `/opt/homebrew/bin/mongos` if you want to try the lab in section 12 yourself.

---

## 1. What Is Sharding and Why Do We Need It

**Sharding** is MongoDB's way of **horizontal scaling**: splitting one big collection into pieces and spreading the pieces across several servers (called **shards**).

Two ways to handle growth:

| Approach | How | Limit |
|---|---|---|
| **Vertical scaling** (scale up) | Buy a bigger machine: more RAM, CPU, faster disks | Hardware ceiling, cost grows faster than capacity, single point of failure |
| **Horizontal scaling** (scale out) | Add more ordinary machines, split the data | Needs a way to decide where each document lives |

### When should you shard?

Shard when one replica set can no longer cope with:

- **Data size**: the data (and indexes) no longer fit on one server's disk, or the *working set* no longer fits in RAM.
- **Write throughput**: a single primary cannot absorb the writes per second. Replication cannot help here: only the primary accepts writes.
- **Read throughput** that cannot be solved with indexes, caching or secondary reads.
- **Geographic requirements**: data for EU users must physically live in the EU (zones).

### When should you NOT shard?

- The data is below a few hundred GB and fits on a normal replica set.
- A missing index or a poor query is the real problem (fix this first, see the performance note).
- You do not have a good shard key. A bad shard key is very hard to fix and can make performance **worse** than no sharding.

Sharding adds operational complexity (more servers, config servers, routers, balancer, distributed queries). Do it when you need it, not "just in case".

### Replication versus sharding

| | Replication | Sharding |
|---|---|---|
| Purpose | Availability, redundancy | Scale (size and throughput) |
| Data on each node | The **same** data | A **different subset** |
| Writes | One primary | One primary **per shard** (writes spread out) |
| Fault tolerance | Yes | No by itself, so each shard is a replica set |

A production sharded cluster = **N shards, each a replica set** + a config server replica set + one or more `mongos` routers.

---

## 2. Sharded Cluster Architecture

```
                         Application / drivers
                                  │
                ┌─────────────────┼─────────────────┐
                ▼                 ▼                 ▼
            mongos 1          mongos 2          mongos 3      (routers, stateless)
                │                 │                 │
                └──────── reads cluster metadata ───┘
                                  │
                         ┌────────▼────────┐
                         │ Config servers  │  replica set (CSRS), 3 members
                         │ chunk map,      │  holds the "config" database
                         │ shard list...   │
                         └────────┬────────┘
              ┌───────────────────┼───────────────────┐
              ▼                   ▼                   ▼
        Shard A (rs)        Shard B (rs)        Shard C (rs)
       P + S + S           P + S + S           P + S + S
```

### The three components

**1. Shards**

- Each shard holds a subset of the sharded data (and, for unsharded collections, possibly a whole collection).
- In production every shard is a **replica set** (see the replication note).
- A database has a **primary shard** that stores all its *unsharded* collections.

**2. `mongos` (query router)**

- A lightweight process that applications connect to instead of connecting to shards.
- It does **not store data**. It caches the cluster metadata, determines which shard(s) own the relevant data, forwards the operation, and merges results.
- Stateless: run many of them behind a load balancer, or one next to each application server.
- Default port 27017.

**3. Config servers**

- A replica set (CSRS, Config Server Replica Set) that stores the **metadata**: which chunk (range of shard key values) lives on which shard, shard list, zone definitions, balancer settings.
- The metadata lives in the `config` database. Important collections:

```js
use config
db.shards.find()          // list of shards and their hosts
db.databases.find()       // sharded database -> primary shard
db.collections.find()     // sharded collections and their shard keys
db.chunks.find()          // chunk ranges and owning shard
db.settings.find()        // balancer settings, chunk size
db.tags.find()            // zone ranges
db.changelog.find()       // history: splits, migrations
```

- Losing the config servers makes the cluster unable to route or rebalance. Always run a 3-member replica set and back it up.
- Since MongoDB 8.0 you can use a **config shard** (embedded config server): the config server replica set also stores user data, which saves hardware in small clusters (`sh.transitionFromDedicatedConfigServer()` / `sh.transitionToDedicatedConfigServer()`).

### How the pieces talk

1. App connects to `mongos` using a normal connection string.
2. `mongos` looks at its cached routing table (chunk ranges to shards).
3. It sends the query to the right shard(s).
4. Shards return results; `mongos` merges, sorts, and returns them.

---

## 3. Shard Keys

The **shard key** is the one or more fields of your documents that MongoDB uses to decide **which shard** stores each document. It is the single most important decision in a sharded design.

### Rules

- The shard key is **chosen per collection** when you call `sh.shardCollection()`.
- The collection must have an index that **starts with** the shard key (MongoDB can create it if the collection is empty).
- Every document must contain the shard key fields (before 4.4 the key was immutable; now, missing values are treated as `null`, and the values themselves can be updated with restrictions).
- Shard key values can be changed on a document since 4.2 (with a transaction or retryable write), but the shard key itself can only be changed by **refining** (adding suffix fields, 4.4) or **resharding** (5.0+).
- The shard key index can be a compound index.

### Example

```js
{ _id: ObjectId(...), customerId: 4821, country: "IN", orderDate: ISODate(...), total: 250 }
```

You could shard on `{ customerId: 1 }`, `{ customerId: "hashed" }`, or `{ country: 1, customerId: 1 }`.

### Shard key properties (what makes it good)

1. **Cardinality**: many distinct values. A key with only 5 distinct values (like `country`) gives at most 5 chunks that can never be split further.
2. **Frequency**: values should be evenly spread. If one value covers 40% of the documents (a super-popular customer), one shard will always be too hot.
3. **Monotonicity**: avoid keys that only increase (timestamps, ObjectIds, auto-increment): all new inserts go to the *last* chunk on one shard.
4. **Query isolation**: the most important queries should include the shard key so they hit one shard.

Sections 4, 5 and 8 show how to balance these.

---

## 4. Ranged Sharding

In **ranged** sharding, shard key values are divided into **contiguous ranges** (chunks), and each range lives on one shard.

```js
sh.shardCollection("shop.orders", { customerId: 1 })
```

```
chunk 1: customerId  [MinKey ,  1000)   -> shard A
chunk 2: customerId  [1000   ,  5000)   -> shard B
chunk 3: customerId  [5000   ,  9000)   -> shard C
chunk 4: customerId  [9000   ,  MaxKey)-> shard A
```

### Advantages

- **Range queries are targeted.** `customerId: { $gte: 1200, $lt: 1800 }` is answered by a single shard because those values are adjacent.
- Documents with similar key values are stored together (good locality for sorting and for related data).
- Works with any data type that is comparable.

### Disadvantage: hot spots with monotonic keys

If the key keeps increasing (timestamp, ObjectId, sequence):

```
 inserts -> always the highest range -> always the same shard
```

```
Shard A  [MinKey ... 2024]      idle
Shard B  [2024 ... 2025]        idle
Shard C  [2025 ... MaxKey)  <== all inserts land here
```

The chunk is split again and again and the balancer migrates the older ones away, but the single shard that owns `MaxKey` still takes 100% of the writes. Ranged sharding on a monotonically increasing field defeats the purpose of sharding for write scaling.

---

## 5. Hashed Sharding

In **hashed** sharding, MongoDB computes a hash of the key value and uses the *hash* to assign ranges. Hashes are uniformly spread and unrelated to the original order, so consecutive values land on different shards.

```js
sh.shardCollection("shop.events", { userId: "hashed" })
```

### Advantages

- **Even write distribution**, even for monotonic keys (such as `_id` ObjectIds): inserts spread across all shards.
- Pre-splitting is easy: with an empty collection you can ask MongoDB to create the initial chunks up front.

```js
sh.shardCollection("shop.events", { userId: "hashed" }, false, { numInitialChunks: 8 })
```

(For hashed keys, `numInitialChunks` creates and distributes empty chunks to avoid initial migrations.)

### Disadvantages

- **Range queries become scatter-gather.** `userId: { $gt: 100, $lt: 200 }` cannot be targeted: the matching values hash to arbitrary places, so every shard is asked.
- Equality queries on the key (`userId: 4821`) are still **targeted** to one shard.
- Hashed indexes cannot be used for sorting by the original value, and they do not support multikey (array) fields.
- Hashed on floating point values truncates to integer first (a known gotcha: 2.3 and 2.9 hash identically).

### Compound hashed shard keys (MongoDB 7.2+)

```js
sh.shardCollection("shop.orders", { customerId: 1, orderId: "hashed" })
sh.shardCollection("shop.orders", { region: 1, orderId: "hashed" })
```

You can use one hashed field inside a compound key. This lets you keep targeted queries on the prefix (all orders of one customer live together) while still spreading writes by hashing the suffix.

### Ranged vs hashed at a glance

| | Ranged | Hashed |
|---|---|---|
| Range queries | Targeted (one or few shards) | Scatter-gather |
| Equality queries | Targeted | Targeted |
| Monotonic keys | Hot shard | Even spread |
| Data locality | Good | None |
| Initial pre-splitting | Manual | Automatic with `numInitialChunks` |
| Typical use | Customers, tenants, geo, time-bucketed with a prefix | `_id`, userId, device id, event streams |

---

## 6. Chunks and the Balancer

### Chunks

A **chunk** is a contiguous range of shard key values that currently lives on one shard. It is the unit MongoDB moves around.

- The first chunk of a new ranged collection is `[MinKey, MaxKey)`.
- Default maximum chunk size: **128 MB** (since MongoDB 6.0; was 64 MB before). Configurable from 1 to 1024 MB.

```js
use config
db.settings.updateOne({ _id: "chunksize" }, { $set: { value: 64 } }, { upsert: true })
```

Since MongoDB 6.0 the balancer works mainly on **data size per shard** rather than the number of chunks, and chunk size is mostly relevant to how fine-grained moves are.

### Chunk splitting

When a chunk grows past the maximum size (because of inserts and updates), the shard that owns it **splits** it in two at a median shard key value. Splits are a metadata change only (cheap): no data moves. After a split, the two chunks still live on the same shard.

```
[1, 1000) 130MB  -> split at 500 -> [1, 500) 65MB  +  [500, 1000) 65MB
```

You can only split between *different* shard key values. A chunk where all documents share one key value cannot be split: that becomes a **jumbo chunk** (see section 10).

### The balancer

The **balancer** is a background process on the config server primary. It makes the cluster **even** by migrating chunks from shards that hold more data to shards that hold less.

Step by step, a chunk migration:

1. Balancer decides: move chunk X from Shard A to Shard B.
2. Shard B (recipient) **clones** the documents of the chunk from Shard A.
3. Writes to those documents continue on Shard A; changes during the copy are recorded and then **applied to B** (catch-up).
4. A short **critical section**: writes to the chunk are paused briefly.
5. The config server's chunk metadata is updated: the chunk now belongs to B.
6. Shard A **deletes** the old documents in the background (the "range deleter").

Clients keep reading and writing during almost the whole process.

### Controlling the balancer

```js
sh.getBalancerState()           // true if enabled
sh.isBalancerRunning()          // true if a balancing round is in progress right now
sh.stopBalancer()               // disable and wait for the current migration
sh.startBalancer()              // enable
sh.status()                     // overall cluster view, includes balancer info
```

Run it only in a quiet window (so migrations do not compete with production traffic):

```js
use config
db.settings.updateOne(
  { _id: "balancer" },
  { $set: { activeWindow: { start: "02:00", stop: "05:00" } } },
  { upsert: true }
)
```

Disable balancing for **one collection** only:

```js
sh.disableBalancing("shop.orders")
sh.enableBalancing("shop.orders")
```

Stop the balancer during backups of the cluster (a filesystem snapshot taken while a chunk migration is in flight can be inconsistent) and while doing maintenance on the config servers.

### Autosplit and autobalance (modern behavior)

Since 6.0.3 the **balancer** also takes care of splitting ("auto-merger", "defragmentation"): small adjacent chunks on the same shard are merged, so you rarely manage chunks by hand. You normally never run `sh.splitAt()` unless you are pre-splitting.

### Orphaned documents

After a migration or a crash, a shard may briefly hold **orphaned documents**: documents in a range it no longer owns. Queries through `mongos` filter them out automatically (read concern `local` on shards could see them if you connect directly to a shard, which you should not do). `cleanupOrphaned` and the range deleter remove them.

---

## 7. Query Routing, Targeted Queries and Scatter-Gather

`mongos` decides which shard(s) to contact based on the **filter** of the query and the shard key.

### Targeted query

The filter contains the shard key (or a prefix of a compound shard key):

```js
// shard key: { customerId: 1 }
db.orders.find({ customerId: 4821 })
```

`mongos` looks at the chunk table, finds the single shard that owns 4821, and sends the query there. Fast and scalable.

### Scatter-gather (broadcast) query

The filter does **not** include the shard key:

```js
db.orders.find({ status: "PENDING" })
```

`mongos` must ask **every shard**, wait for all, and merge the results. Cost grows with the number of shards. Occasional scatter-gather is fine; your hot-path queries should not do it.

You can see it in `explain()`:

```js
db.orders.find({ customerId: 4821 }).explain().queryPlanner.winningPlan
// { stage: "SINGLE_SHARD", shards: [ { shardName: "shardB", ... } ] }

db.orders.find({ status: "PENDING" }).explain().queryPlanner.winningPlan
// { stage: "SHARD_MERGE", shards: [ {shardName:"shardA"...}, {shardName:"shardB"...}, {shardName:"shardC"...} ] }
```

Plan stages to know: `SINGLE_SHARD`, `SHARD_MERGE`, `SHARD_MERGE_SORT` (when a sort is requested, each shard sorts and `mongos` does a merge sort), `SHARDING_FILTER` (drops orphans on the shard).

### Writes

- `insertOne` must include the full shard key. It goes to exactly one shard.
- `updateOne`, `deleteOne`, `replaceOne` must include the **full shard key** or `_id` (in older versions) in the filter. Since 8.0, `updateOne` / `deleteOne` without the shard key are supported through a broadcast ("without shard key" write path), but are slower.
- `updateMany` / `deleteMany` without the shard key broadcast to all shards.
- `insertMany` batches are split by shard.

### Aggregation

`$match` on the shard key is pushed down and targeted. Many stages (`$group`, `$sort`) run partially on each shard and are merged on one shard or in `mongos`. `$lookup` on sharded collections works since 5.1 (the "from" collection may now be sharded), but cross-shard joins are expensive.

### Counts and uniqueness

- `countDocuments()` uses aggregation and is accurate.
- **Unique indexes** on a sharded collection must contain the shard key as a prefix (otherwise MongoDB cannot enforce uniqueness across shards cheaply). So `email` can be unique across the whole collection only when the shard key is the ranged key `{ email: 1 }` (a hashed shard key cannot back a unique index). Otherwise use a unique compound index `{ shardKey..., email }`, which only guarantees uniqueness *within* each shard key value, or keep a separate "email index" collection.
- `_id` uniqueness is only per shard unless `_id` is the shard key or part of it, but ObjectId/UUID make collisions unrealistic.

---

## 8. Choosing a Good Shard Key

### The checklist

| Property | Question to ask | Bad example |
|---|---|---|
| Cardinality | Are there many distinct values? | `status`, `country`, boolean |
| Frequency | Is the distribution even? | `tenantId` where one tenant owns 60% of the data |
| Monotonicity | Does the value only increase? | `createdAt`, `ObjectId`, sequence `orderNo` |
| Query isolation | Do the main queries contain it? | key = `productId` but everything queries by `customerId` |
| Immutability (practically) | Does it rarely change? | `status` that changes every day |
| Write distribution | Do writes spread across the whole key range? | Timestamps |

### Common choices and their trade-offs

**1. `{ _id: "hashed" }`**

- Perfect write distribution.
- Equality on `_id` is targeted, everything else is scatter-gather.
- Good for event/log/IoT ingestion where queries are always done via other paths (or with a secondary store).

**2. `{ customerId: 1 }` (ranged on a natural field)**

- All data of one customer on one shard, queries by customer are targeted.
- Risk: one huge customer becomes a jumbo "chunk".

**3. `{ customerId: 1, orderDate: 1 }` (compound, ranged)**

- The prefix gives targeting; the suffix allows chunks for a heavy customer to be split by date.
- The most common production pattern. Great cardinality.

**4. `{ tenantId: 1, _id: 1 }` for multi-tenant apps**

- Tenants stay together; large tenants can still be split via `_id`.

**5. `{ deviceId: 1, ts: 1 }` for IoT / time series**

- Never use `{ ts: 1 }` alone (monotonic hot shard).
- Time series collections can be sharded on `metaField` and optionally `timeField` (5.1+).

**6. Hashed compound `{ region: 1, orderId: "hashed" }`** (7.2+)

- Region queries are targeted; writes inside a region are spread.

### Anti-pattern walkthrough

Suppose you shard `logs` on `{ timestamp: 1 }`:

1. Every new log has the largest timestamp, so it belongs to the **last chunk** `[T, MaxKey)`.
2. That chunk lives on one shard: that shard handles 100% of inserts.
3. The chunk splits, the balancer moves old chunks away, which makes the hot shard *also* busy with migrations.
4. Adding shards gives no extra write throughput.

Fix: `{ deviceId: 1, timestamp: 1 }`, or `{ timestamp: "hashed" }` if you never range-scan time, or a bucketing scheme `{ hourBucket: 1, _id: "hashed" }`.

### Analyzing a candidate key (before you shard)

MongoDB 7.0+ can **analyze** a key for you on a live collection:

```js
db.orders.configureQueryAnalyzer({ mode: "full", samplesPerSecond: 5 })   // sample real queries
// ...let it run for a few hours/days
db.adminCommand({
  analyzeShardKey: "shop.orders",
  key: { customerId: 1, orderDate: 1 },
  keyCharacteristics: true,      // cardinality, frequency, monotonicity
  readWriteDistribution: true    // how queries and writes would spread
})
```

The result reports cardinality, the most common values, monotonicity and what share of sampled reads/writes would be single-shard or scatter-gather.

### Rules of thumb

- Design the shard key around your **most frequent and most latency-sensitive queries**.
- Prefer **compound** keys: a field you query by, plus a high-cardinality tiebreaker.
- Do not shard on a boolean or on a field with a handful of values.
- Test with realistic data and queries; measure distribution with `db.collection.getShardDistribution()`.

```js
db.orders.getShardDistribution()
// Shard shardA at shardA/h1:27018,...
//  data : 41.8GiB docs : 52112345 chunks : 340
//  estimated data per chunk : 125MiB
//  ...
// Totals
//  data : 120GiB docs : 150000000 chunks : 970
//  Shard shardA contains 34.8% data, 34.7% docs in cluster
```

---

## 9. Zones

**Zones** (formerly "tag-aware sharding") let you pin ranges of shard key values to specific shards. You associate shards with a zone name and shard key ranges with the same zone; the balancer then keeps those ranges inside the zone's shards.

### Why?

- **Data locality / compliance**: EU customers' data stays on EU shards (GDPR).
- **Latency**: Indian users on Mumbai shards, European users on Frankfurt shards.
- **Hardware tiers**: hot recent data on SSD shards, old data on cheap HDD shards (archival).
- **Isolating a tenant** on dedicated shards.

### The shard key must include the zone field as a prefix

For a collection with `{ country: 1, customerId: 1 }` as shard key:

### Step by step

```js
// 1. Label the shards
sh.addShardToZone("shardIN", "IN")
sh.addShardToZone("shardEU", "EU")

// 2. Define ranges and which zone they belong to (min inclusive, max exclusive)
sh.updateZoneKeyRange("shop.customers",
  { country: "IN", customerId: MinKey },
  { country: "IN", customerId: MaxKey },
  "IN")

sh.updateZoneKeyRange("shop.customers",
  { country: "DE", customerId: MinKey },
  { country: "DE", customerId: MaxKey },
  "EU")

// 3. Shard the collection (or it was already)
sh.shardCollection("shop.customers", { country: 1, customerId: 1 })
```

The balancer migrates chunks to satisfy the zone ranges, and keeps new data in the right zone.

### Removing and inspecting

```js
sh.removeRangeFromZone("shop.customers", { country: "DE", customerId: MinKey }, { country: "DE", customerId: MaxKey })
sh.removeShardFromZone("shardEU", "EU")
sh.status()                    // shows shard tags and zone ranges
db.getSiblingDB("config").tags.find()
```

### Notes

- Zone ranges may not overlap.
- Documents outside any zone range can live on any shard.
- For hashed shard keys zones can be defined on the hashed value ranges, but this is rare. Prefer a ranged compound key with a zone prefix.
- Since 7.2 you can also use `{ country: 1, userId: "hashed" }` to keep zones while distributing evenly.

---

## 10. Jumbo Chunks

A chunk that exceeds the maximum chunk size and **cannot be split** (all of its documents have the same shard key value) is marked **jumbo**.

### Why it happens

- Low-cardinality key: for example shard key `{ country: 1 }` and 80 GB of documents with `country: "IN"`.
- A very hot value: one customer with millions of orders and shard key `{ customerId: 1 }`.

### Consequences

- The balancer **will not migrate** it automatically (older versions) because moving that much data is expensive.
- That shard becomes bigger and busier than the others: a **hot shard**, and the cluster is unbalanced.

### Diagnosis

```js
use config
db.chunks.find({ jumbo: true })      // pre-6.0 and 6.0+ with the field
sh.status()                          // marks jumbo chunks
```

### Fixes

1. **Best: refine the shard key** by adding a suffix field to give more distinct values: `{ customerId: 1, orderId: 1 }` (see section 11). The chunk can then be split.
2. **Reshard** the collection to a better key (5.0+).
3. In older clusters, manually clear the flag after fixing the key: `sh.clearJumboFlag("shop.orders", { customerId: 123 })`, and the balancer will try again.
4. Prevent: choose a high-cardinality key and avoid monotonic values.

Since 6.0.3 the balancer is capable of moving jumbo chunks once they can be split (after refinement), and the "jumbo" status is less of a dead end than before, but the root cause is always a weak shard key.

---

## 11. Changing a Shard Key: Refining and Resharding

Historically the shard key was immutable. Modern MongoDB gives you options.

### Refining the shard key (4.4+)

Add **suffix fields** to the existing key. Existing documents stay valid (missing new fields are treated as `null`).

```js
// Existing key: { customerId: 1 }
db.orders.createIndex({ customerId: 1, orderId: 1 })       // must exist first
db.adminCommand({
  refineCollectionShardKey: "shop.orders",
  key: { customerId: 1, orderId: 1 }
})
```

- Purpose: make chunks splittable (more cardinality) and fix jumbo chunks.
- It is a metadata-only operation (fast), no data movement.
- You cannot remove fields or change the prefix.

### Resharding (5.0+)

Change the shard key completely, **online**, with the collection still available for reads and writes.

```js
sh.reshardCollection("shop.orders", { customerId: "hashed" })
// or
db.adminCommand({ reshardCollection: "shop.orders", key: { region: 1, orderId: 1 } })
```

How it works, step by step:

1. MongoDB creates a **temporary collection** on the shards using the new key and chooses a new chunk layout.
2. It **copies** the data from the old collection, in the new layout.
3. It continuously applies new writes (via the oplog) to keep both in sync.
4. When the lag is small, it takes a brief **critical section** (writes blocked for about 2 seconds by default; adjustable) and swaps the namespaces.
5. The old collection is dropped.

Requirements and cost:

- You need free disk space of roughly **1.2 x** the collection size on the shards (old plus new data exist at the same time) and spare I/O capacity.
- Writes are blocked during the final commit. Plan to run it in a quiet period.
- You can monitor and abort:

```js
db.getSiblingDB("admin").aggregate([{ $currentOp: { allUsers: true, localOps: false } },
  { $match: { type: "op", "originatingCommand.reshardCollection": "shop.orders" } }])
sh.abortReshardCollection("shop.orders")
```

- Before 7.1 there were restrictions with certain operations running at the same time (for example, some index builds and DDL). Check the release notes.

### Related operations (8.0+)

```js
db.adminCommand({ moveCollection: "shop.audit", toShard: "shardB" })   // move an unsharded collection
db.adminCommand({ unshardCollection: "shop.small", toShard: "shardA" }) // turn a sharded collection back to unsharded
sh.shardCollection("shop.newcoll", { _id: "hashed" })
```

Since 8.0, `reshardCollection` can also use `forceRedistribution: true` to redistribute data with the same key (for example after adding new zones or when data skew exists).

### Pre-5.0 approach (for old clusters)

Create a new sharded collection with the right key, copy data with `$out` / `$merge` or `mongodump` + `mongorestore`, then switch the application over. Slow and needs downtime.

---

## 12. Setting Up a Sharded Cluster Step by Step

A minimal local lab (all on localhost; for learning only). Ports: config 26001 to 26003, shards 27018/27019, mongos 27017 (change if already used).

### Step 1: start the config server replica set

```bash
mongod --configsvr --replSet cfgRS --port 26001 --dbpath cfg1 --bind_ip 127.0.0.1
mongod --configsvr --replSet cfgRS --port 26002 --dbpath cfg2 --bind_ip 127.0.0.1
mongod --configsvr --replSet cfgRS --port 26003 --dbpath cfg3 --bind_ip 127.0.0.1
```

```js
// mongosh --port 26001
rs.initiate({ _id: "cfgRS", configsvr: true, members: [
  { _id: 0, host: "127.0.0.1:26001" },
  { _id: 1, host: "127.0.0.1:26002" },
  { _id: 2, host: "127.0.0.1:26003" } ] })
```

### Step 2: start each shard as a replica set

```bash
mongod --shardsvr --replSet shardA --port 27018 --dbpath a1 --bind_ip 127.0.0.1
mongod --shardsvr --replSet shardB --port 27019 --dbpath b1 --bind_ip 127.0.0.1
```

```js
// mongosh --port 27018
rs.initiate({ _id: "shardA", members: [{ _id: 0, host: "127.0.0.1:27018" }] })
// mongosh --port 27019
rs.initiate({ _id: "shardB", members: [{ _id: 0, host: "127.0.0.1:27019" }] })
```

(One member per shard is fine for a lab. In production use three.)

### Step 3: start `mongos`

```bash
mongos --configdb cfgRS/127.0.0.1:26001,127.0.0.1:26002,127.0.0.1:26003 --port 27017 --bind_ip 127.0.0.1
```

Note: `mongos` has no `--dbpath`, it does not store data.

### Step 4: add the shards (connect to `mongos`)

```js
// mongosh --port 27017
sh.addShard("shardA/127.0.0.1:27018")
sh.addShard("shardB/127.0.0.1:27019")
sh.status()
```

### Step 5: enable sharding and shard a collection

```js
sh.enableSharding("shop")                       // optional in 6.0+: sharding is available per collection
db.getSiblingDB("shop").orders.createIndex({ customerId: "hashed" })
sh.shardCollection("shop.orders", { customerId: "hashed" })
```

### Step 6: insert data and look at the distribution

```js
const o = db.getSiblingDB("shop").orders;
for (let i = 0; i < 200000; i++) o.insertOne({ customerId: i, total: i % 500 });
o.getShardDistribution()
sh.status()
```

You should see the data split roughly 50/50 between the shards.

### Production notes for setup

- Add **keyFile** or x509 internal authentication on every member (see the security note).
- Run at least 2 `mongos`, close to the application servers.
- Config servers on separate hosts from shards if you can.
- Use the same MongoDB version everywhere, and upgrade in the documented order (config servers, shards, then `mongos`).

---

## 13. The sh Commands

Run these on a `mongos`.

| Command | Purpose |
|---|---|
| `sh.status()` | Whole-cluster overview: shards, databases, chunks, balancer, zones |
| `sh.addShard("rs/host:port")` | Add a shard (replica set) to the cluster |
| `sh.enableSharding("db")` | Enable sharding for a database (needed before 6.0) |
| `sh.shardCollection("db.coll", key, unique, opts)` | Shard a collection |
| `sh.reshardCollection("db.coll", newKey)` | Online change of shard key (5.0+) |
| `sh.abortReshardCollection("db.coll")` | Cancel a resharding in progress |
| `sh.moveChunk("db.coll", query, "shardName")` | Manually move a chunk |
| `sh.splitAt("db.coll", middleDoc)` | Split a chunk at a given key |
| `sh.splitFind("db.coll", query)` | Split the chunk containing the document at its median |
| `sh.getBalancerState()` | Is the balancer enabled? |
| `sh.isBalancerRunning()` | Is a round active? |
| `sh.startBalancer()` / `sh.stopBalancer()` | Enable/disable the balancer |
| `sh.enableBalancing("db.coll")` / `sh.disableBalancing("db.coll")` | Per-collection control |
| `sh.setBalancerState(bool)` | Set the state |
| `sh.addShardToZone("shard", "zone")` | Tag a shard with a zone |
| `sh.removeShardFromZone("shard","zone")` | Remove the tag |
| `sh.updateZoneKeyRange(ns, min, max, "zone")` | Assign a key range to a zone |
| `sh.removeRangeFromZone(ns, min, max)` | Remove a range |
| `sh.clearJumboFlag(ns, query)` | Clear the jumbo flag after fixing the key |
| `sh.commitReshardCollection(ns)` | Force the final commit of a resharding |
| `sh.balancerCollectionStatus("db.coll")` | Shows whether the collection is balanced |
| `db.coll.getShardDistribution()` | Data and chunks per shard |
| `db.coll.getShardVersion()` | Shard version for the collection |
| `db.adminCommand({ removeShard: "shardB" })` | Start draining a shard (run repeatedly until `completed`) |
| `db.adminCommand({ movePrimary: "shop", to: "shardA" })` | Change the primary shard of a database |
| `db.adminCommand({ flushRouterConfig: 1 })` | Refresh the routing cache of a `mongos` |

### Removing a shard

1. `db.adminCommand({ removeShard: "shardB" })`: it begins **draining** (the balancer moves all chunks away).
2. Repeat the command to check progress: `state: "ongoing"`, `remaining: { chunks: ... }`.
3. If the shard is the **primary shard** of a database, move that database with `movePrimary`.
4. When `state: "completed"`, the shard is removed.

### Reading `sh.status()`

```
shardingVersion: { _id: 1, clusterId: ObjectId(...) }
shards:
  { _id: 'shardA', host: 'shardA/127.0.0.1:27018', state: 1 }
  { _id: 'shardB', host: 'shardB/127.0.0.1:27019', state: 1 }
active mongoses: [ { '8.0.4': 2 } ]
autosplit: { 'Currently enabled': 'yes' }
balancer: { 'Currently enabled': 'yes', 'Currently running': 'no',
            'Failed balancer rounds in last 5 attempts': 0 }
databases:
  shop  primary: shardA
    shop.orders
      shard key: { customerId: 'hashed' }
      unique: false
      balancing: true
      chunks: shardA 2, shardB 2
```

---

## 14. Operational Notes and Limitations

### Transactions

- Multi-document transactions work across shards (4.2+), but cross-shard transactions use two-phase commit and are slower. Design so common transactions touch **one** shard (same shard key prefix).

### Indexes

- Each shard builds and holds the indexes of its chunks. A shard key index must exist.
- Unique indexes must include the shard key (section 7).
- Index builds run on all shards in parallel.

### Backup

- Back up each shard replica set **and** the config server replica set consistently, with the balancer stopped, or use Atlas / Ops Manager / Cloud Manager which coordinate a cluster-wide snapshot (see the backup note).

### Monitoring

- Watch chunk/data distribution across shards, migration frequency, `mongos` connection counts, shard replication lag, balancer failures, and scatter-gather query ratio.
- `db.serverStatus().sharding` on `mongos`.
- `db.getSiblingDB("config").changelog.find().sort({ time: -1 }).limit(10)` shows recent splits and migrations.

### Common mistakes

| Mistake | Result |
|---|---|
| Shard key = timestamp / ObjectId (ranged) | One hot shard |
| Shard key = low-cardinality field | Jumbo chunks, imbalance |
| Sharding too early | Complexity with no benefit |
| Queries without the shard key on hot paths | Scatter-gather across all shards |
| Connecting apps directly to shards | Missing orphan filtering, inconsistent view |
| Running the balancer during peak load | Latency spikes |
| Ignoring config server health | Cluster unable to route or balance |

### What you cannot shard / limits

- Capped collections cannot be sharded.
- Some commands behave differently on sharded collections; check the docs for your version.
- The shard key (up to 512 bytes of index key in old versions; modern versions are more relaxed) must be indexed; array values are not allowed in shard key fields.
- Collections can be sharded only if the size is under a (very large) limit at the time of first sharding based on the chunk size and key size; this is rarely a problem.

---

## Quick Cheat Sheet

```js
// Cluster
sh.addShard("shardA/h1:27018,h2:27018,h3:27018")
sh.status()

// Shard a collection
sh.shardCollection("db.coll", { key: 1 })                 // ranged
sh.shardCollection("db.coll", { key: "hashed" })          // hashed
sh.shardCollection("db.coll", { a: 1, b: "hashed" })      // compound hashed (7.2+)

// Balancer
sh.getBalancerState(); sh.stopBalancer(); sh.startBalancer()
sh.disableBalancing("db.coll")

// Zones
sh.addShardToZone("shardIN", "IN")
sh.updateZoneKeyRange("db.coll", { country: "IN", id: MinKey }, { country: "IN", id: MaxKey }, "IN")

// Fix keys
db.adminCommand({ refineCollectionShardKey: "db.coll", key: { a: 1, b: 1 } })
sh.reshardCollection("db.coll", { newKey: 1 })

// Look
db.coll.getShardDistribution()
db.coll.find({ key: 1 }).explain().queryPlanner.winningPlan.stage   // SINGLE_SHARD or SHARD_MERGE
```

| Concept | One-liner |
|---|---|
| Shard | A replica set holding part of the data |
| `mongos` | Stateless router, apps connect to it |
| Config servers | Replica set storing chunk map and cluster metadata |
| Shard key | Field(s) deciding data placement |
| Ranged | Contiguous ranges: great for range queries, hot-spot risk |
| Hashed | Even distribution, range queries scatter |
| Chunk | Contiguous range of shard key values (max 128 MB default) |
| Balancer | Moves chunks so shards hold similar amounts of data |
| Targeted query | Filter has shard key, hits one shard |
| Scatter-gather | No shard key in filter, hits all shards |
| Zone | Pins shard key ranges to specific shards |
| Jumbo chunk | Cannot be split (single key value too big) |
| Refine | Add suffix fields to the key (4.4+) |
| Reshard | Change the key online (5.0+) |
| Good key | High cardinality, even frequency, non-monotonic, matches queries |

---

## Practice Questions

**1. What is the difference between replication and sharding?**

<details>
<summary>Answer</summary>

Replication keeps identical copies of the same data on several servers for availability and durability, with a single primary taking writes. Sharding splits the data into disjoint subsets across several servers (shards) to scale data size and write throughput. Production clusters use both: each shard is a replica set.

</details>

**2. What are the roles of `mongos`, the config servers and the shards?**

<details>
<summary>Answer</summary>

Shards store the data (each is a replica set). Config servers (a replica set) store the metadata: which chunk range lives on which shard, the shards list, zones and balancer settings. `mongos` is a stateless router: it caches the metadata, forwards operations to the relevant shards and merges the results. Applications talk only to `mongos`.

</details>

**3. Why is `{ createdAt: 1 }` a bad ranged shard key for a logging collection, and what would you use instead?**

<details>
<summary>Answer</summary>

Timestamps are monotonically increasing, so all new inserts fall into the highest range, i.e. one chunk on one shard: a hot shard that takes every write. Better: `{ deviceId: 1, createdAt: 1 }` (compound, high cardinality, still supports per-device range queries), or `{ createdAt: "hashed" }` / `{ _id: "hashed" }` when range queries by time are not needed.

</details>

**4. Compare targeted queries with scatter-gather queries. How can you check which one you get?**

<details>
<summary>Answer</summary>

A targeted query includes the shard key (or its prefix) so `mongos` sends it to one or a few shards. A scatter-gather query lacks it, so `mongos` must contact every shard and merge the results, which costs more as shards are added. Check with `explain()`: the winning plan shows `SINGLE_SHARD` for targeted and `SHARD_MERGE` (or `SHARD_MERGE_SORT`) for broadcast.

</details>

**5. What is a chunk? What triggers a split and what triggers a migration?**

<details>
<summary>Answer</summary>

A chunk is a contiguous range of shard key values stored on one shard (default max 128 MB). A split is triggered when a chunk exceeds the maximum size: it is divided at a median key value (metadata only). A migration is performed by the balancer when shards hold uneven amounts of data: it moves chunks from the fullest to the emptiest shard (clone, catch-up, brief critical section, metadata update, delete from the source).

</details>

**6. What is a jumbo chunk, how does it arise, and how do you fix it?**

<details>
<summary>Answer</summary>

A chunk larger than the maximum size that cannot be split because all its documents share the same shard key value. It arises from low-cardinality keys or very hot values. Fixes: refine the shard key by adding a suffix field (`refineCollectionShardKey`), or reshard to a better key; after that the chunk can be split and moved, and the flag can be cleared with `sh.clearJumboFlag()`.

</details>

**7. When do you choose a hashed shard key over a ranged one?**

<details>
<summary>Answer</summary>

When the key is monotonic (like ObjectId or timestamps) or you want evenly distributed writes and your main access is by equality on the key. The cost is that range queries become scatter-gather and you lose data locality. If you also need targeting by a prefix field, use a compound key like `{ region: 1, orderId: "hashed" }` (7.2+).

</details>

**8. What are zones and give two use cases.**

<details>
<summary>Answer</summary>

Zones associate shard key ranges with sets of shards (`sh.addShardToZone`, `sh.updateZoneKeyRange`), and the balancer keeps those ranges on those shards. Use cases: data residency (EU customers on EU shards), latency-based placement (Mumbai users on Mumbai shards), tiered hardware (recent data on SSD shards, archive on cheaper ones), dedicating shards to a tenant.

</details>

**9. How can you change a shard key on an existing collection?**

<details>
<summary>Answer</summary>

Refine it by adding suffix fields with `refineCollectionShardKey` (4.4+, metadata-only, needs a supporting index) to raise cardinality; or reshard it with `sh.reshardCollection()` (5.0+) which copies the data online into a new layout and swaps in a short critical section, requiring about 1.2x of the collection's size in free space. Before 5.0, you had to create a new collection and migrate the data manually.

</details>

**10. Why must a unique index on a sharded collection include the shard key, and what can you do for a globally unique field such as `email`?**

<details>
<summary>Answer</summary>

Each shard only checks uniqueness locally, so to guarantee global uniqueness the unique index must contain the shard key as a prefix: equal values for the unique field always land on the same shard. For `email` either use it as (or inside) the shard key, for instance the ranged key `{ email: 1 }` (unique indexes are not allowed on hashed keys), or maintain a separate small unsharded or lookup collection keyed on email whose `_id` guarantees uniqueness, and insert there first.

</details>
