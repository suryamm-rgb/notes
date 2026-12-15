# MongoDB Time Series, GridFS, and Special Features

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Overview of the special features](#1-overview-of-the-special-features)
2. [Time series collections](#2-time-series-collections)
3. [Capped collections](#3-capped-collections)
4. [TTL indexes](#4-ttl-indexes)
5. [GridFS](#5-gridfs)
6. [Views](#6-views)
7. [On-demand materialized views](#7-on-demand-materialized-views)
8. [Geospatial queries](#8-geospatial-queries)
9. [Atlas Search overview](#9-atlas-search-overview)
10. [Atlas Vector Search overview](#10-atlas-vector-search-overview)
11. [Choosing the right feature](#11-choosing-the-right-feature)
12. [Common mistakes](#12-common-mistakes)
13. [Quick Cheat Sheet](#quick-cheat-sheet)
14. [Practice Questions](#practice-questions)

---

## 1. Overview of the special features

Besides regular collections, MongoDB ships several purpose-built tools. Each solves a specific problem that would otherwise need extra infrastructure.

| Feature | Problem it solves |
|---|---|
| Time series collections | Store huge volumes of timestamped measurements (metrics, IoT, prices) efficiently |
| Capped collections | Fixed-size, insertion-ordered buffers (logs, recent-items) |
| TTL indexes | Auto-delete documents after a time |
| GridFS | Store files larger than 16 MB (or any file) in the database |
| Views | Saved read-only queries, a security and simplicity layer |
| On-demand materialized views | Pre-computed aggregation results stored in a real collection |
| Geospatial | "Near me", "within this area", "which polygon contains this point" |
| Atlas Search | Full-text search with relevance scoring (Lucene-based) |
| Atlas Vector Search | Semantic similarity search over embeddings (AI/RAG) |

All examples below were run on MongoDB 8.3 (local mongod). Time series, capped, TTL, views, and geospatial work on any deployment; Atlas Search and Vector Search need Atlas (or a recent Community search deployment).

---

## 2. Time series collections

### 2.1 The idea

A **time series collection** is optimised for data that is written once and arrives with a timestamp: temperature readings, stock ticks, server metrics. Internally MongoDB groups many measurements into compact **buckets** by time range and by source. You still insert and query individual documents; the bucketing is invisible.

Benefits:

- Much smaller storage (columnar compression, often 3x to 10x smaller than regular collections).
- Faster range queries and aggregations over time.
- Automatic expiry of old data.

### 2.2 Creating one

```js
db.createCollection("temps", {
  timeseries: {
    timeField: "ts",          // required: a BSON date
    metaField: "sensor",      // optional: identifies the source (rarely changes)
    granularity: "minutes"    // seconds | minutes | hours
  },
  expireAfterSeconds: 86400   // optional: delete measurements older than 1 day
})
```

Option meanings:

| Option | Meaning |
|---|---|
| `timeField` | Field holding the timestamp of each measurement. Must be a date. |
| `metaField` | Field holding metadata that labels the series (device id, location). Can be a sub-document. Use it for things that rarely change. |
| `granularity` | Hint for how far apart measurements are; picks bucket span. |
| `expireAfterSeconds` | Automatic deletion age (TTL for time series). |
| `bucketMaxSpanSeconds` + `bucketRoundingSeconds` | (6.3+) Custom bucketing instead of `granularity`. |

Inspect what the server stored (real output):

```js
db.getCollectionInfos({ name: "temps" })[0].options
```

```
{
  expireAfterSeconds: Long('86400'),
  timeseries: {
    timeField: 'ts',
    metaField: 'sensor',
    granularity: 'minutes',
    bucketMaxSpanSeconds: 86400
  }
}
```

### 2.3 Inserting and querying

```js
db.temps.insertMany([
  { ts: new Date("2026-12-15T10:00:00Z"), sensor: { id: "A" }, temp: 20 },
  { ts: new Date("2026-12-15T10:01:00Z"), sensor: { id: "B" }, temp: 21 },
  { ts: new Date("2026-12-15T10:02:00Z"), sensor: { id: "A" }, temp: 22 },
  { ts: new Date("2026-12-15T10:03:00Z"), sensor: { id: "B" }, temp: 23 },
  { ts: new Date("2026-12-15T10:04:00Z"), sensor: { id: "A" }, temp: 24 },
  { ts: new Date("2026-12-15T10:05:00Z"), sensor: { id: "B" }, temp: 25 }
])

db.temps.find({ "sensor.id": "A", ts: { $gte: new Date("2026-12-15T10:00:00Z") } })
```

Queries look exactly like regular ones. Aggregation (real output):

```js
db.temps.aggregate([
  { $group: { _id: "$sensor.id", avg: { $avg: "$temp" }, max: { $max: "$temp" } } },
  { $sort: { _id: 1 } }
])
// [ { _id: 'A', avg: 22, max: 24 }, { _id: 'B', avg: 23, max: 25 } ]
```

### 2.4 Time bucketing with $dateTrunc

`$dateTrunc` rounds timestamps into bins, perfect for charts.

```js
db.temps.aggregate([
  { $group: {
      _id: { $dateTrunc: { date: "$ts", unit: "minute", binSize: 3 } },
      avg: { $avg: "$temp" }
  } },
  { $sort: { _id: 1 } }
])
// [ { _id: ISODate('2026-12-15T10:00:00Z'), avg: 21 },
//   { _id: ISODate('2026-12-15T10:03:00Z'), avg: 24 } ]
```

Related tools: `$setWindowFields` (moving averages), `$densify` and `$fill` (fill gaps in series), `$derivative`, `$integral`.

Moving average over the last 3 readings per sensor:

```js
db.temps.aggregate([
  { $setWindowFields: {
      partitionBy: "$sensor.id",
      sortBy: { ts: 1 },
      output: { movAvg: { $avg: "$temp", window: { documents: [-2, 0] } } }
  } }
])
```

### 2.5 Indexes on time series

A clustered index on `(metaField, timeField)` is created automatically. Add secondary indexes on the `metaField` sub-fields and on measurement fields as needed:

```js
db.temps.createIndex({ "sensor.id": 1, ts: -1 })
```

### 2.6 Rules and limits

- `timeField` and `metaField` cannot be changed after creation (you can change `granularity` upward, and `expireAfterSeconds` with `collMod`).
- Updates and deletes are supported since 5.0/7.0 but are restricted: deletes must match on `metaField` (older versions) and updates cannot change `metaField` or `timeField` values in general.
- Documents are **measurements**, so avoid storing large, rarely-queried nested data.
- Put only data that identifies the *series* in `metaField`. Never put a per-reading value there, or buckets multiply and compression suffers.
- Time series collections do not support `$out`/`$merge` as a target in older versions (8.0 added support in some cases) and cannot be capped.
- Insert in batches (`insertMany`) with ordered timestamps for best performance.

### 2.7 Modeling comparison

| Approach | Storage | Query speed | Effort |
|---|---|---|---|
| One document per reading in a regular collection | Large | Needs good indexes | Easy |
| Bucket pattern implemented by hand | Small | Good | Complex code |
| Time series collection | Small | Good | Declarative |

---

## 3. Capped collections

### 3.1 The idea

A **capped collection** has a fixed maximum size. It acts like a circular buffer: when it is full, the **oldest** documents are overwritten by new ones. Documents are always returned in insertion order, and the insertion order is guaranteed without sorting.

### 3.2 Creating one

```js
db.createCollection("log", { capped: true, size: 4096, max: 3 })
```

- `size` (bytes) is required. MongoDB rounds up to a multiple of 256.
- `max` (number of documents) is optional. Whichever limit is hit first wins.

Demo (real output): insert 5 documents into a cap of 3.

```js
for (let i = 1; i <= 5; i++) db.log.insertOne({ n: i })
db.log.find({}, { _id: 0 }).toArray()
// [ { n: 3 }, { n: 4 }, { n: 5 } ]
db.log.isCapped()
// true
```

The first two were pushed out automatically.

### 3.3 Reading newest first

```js
db.log.find().sort({ $natural: -1 }).limit(10)
```

`$natural` means disk (insertion) order; it is free on capped collections.

### 3.4 Tailable cursors

A **tailable cursor** stays open on a capped collection and returns new documents as they arrive, like `tail -f`.

```js
// Node driver
const cursor = db.collection("log").find({}, { tailable: true, awaitData: true });
for await (const doc of cursor) console.log(doc);
```

For anything new, prefer change streams (they are filterable and resumable) unless you need a standalone server.

### 3.5 Restrictions

- You cannot delete individual documents (`remove` fails; you can `drop()` or `emptyCapped`).
- Updates must not increase a document's size.
- No sharding.
- Not allowed in multi-document transactions for writes (older versions).
- Cannot be converted back to a normal collection except by copying the data.

Convert an existing collection:

```js
db.runCommand({ convertToCapped: "events", size: 1048576 })
```

### 3.6 When to use

Recent-activity feeds, rolling application logs, cache of last N events, replication-like buffers. For "delete after N days" use a TTL index instead (next section). For high-volume metrics use time series.

---

## 4. TTL indexes

### 4.1 The idea

A **TTL (time to live) index** is a single-field index on a date field with `expireAfterSeconds`. A background thread removes documents whose date is older than that many seconds. It is the easiest way to expire sessions, tokens, OTP codes, and temp data.

### 4.2 Creating

```js
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 60 })
```

Real output of listing indexes:

```
[ { name: '_id_', ttl: undefined }, { name: 'createdAt_1', ttl: 60 } ]
```

Insert with a date:

```js
db.sessions.insertOne({ user: "u1", createdAt: new Date() })   // disappears after ~60 s
```

### 4.3 Expire at a specific time

Set `expireAfterSeconds: 0` and store the exact expiry in the field:

```js
db.otp.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 })
db.otp.insertOne({ code: "123456", expiresAt: new Date(Date.now() + 5 * 60 * 1000) })
```

### 4.4 Rules

- The indexed field must be a **BSON date** (or an array of dates; the earliest counts). Strings or numbers never expire.
- Documents lacking the field never expire.
- The cleanup job runs every **60 seconds**, so deletion can be up to a minute (or more under load) late. Do not rely on TTL for exact-moment access control: also check `expiresAt` in queries.
- Only single-field TTL indexes; compound indexes ignore TTL.
- Cannot create TTL on `_id` or on capped collections.
- Change the duration without rebuilding:

```js
db.runCommand({ collMod: "sessions", index: { keyPattern: { createdAt: 1 }, expireAfterSeconds: 3600 } })
```

- Partial TTL: only expire some documents.

```js
db.logs.createIndex({ at: 1 }, { expireAfterSeconds: 604800, partialFilterExpression: { level: "debug" } })
```

- On replica sets, deletion happens on the primary and replicates; TTL deletes show up in change streams as `delete` events.

---

## 5. GridFS

### 5.1 The idea

BSON documents are limited to **16 MB**. **GridFS** is a specification (implemented by every driver) that stores larger files by splitting them into **chunks** (255 KB by default) across two collections:

| Collection | Contents |
|---|---|
| `fs.files` | One document per file: `_id`, `length`, `chunkSize`, `uploadDate`, `filename`, `metadata` |
| `fs.chunks` | The data pieces: `files_id`, `n` (chunk number), `data` (binary) |

You can use a different **bucket name** (e.g. `files` gives `files.files` and `files.chunks`).

```
big.bin (600,000 bytes)
   |
   +--> files.files   { _id, length: 600000, chunkSize: 261120, filename: "big.bin" }
   +--> files.chunks  { files_id, n: 0, data: <261120 bytes> }
                      { files_id, n: 1, data: <261120 bytes> }
                      { files_id, n: 2, data: <77760 bytes>  }
```

Real result of an upload with the Node driver:

```
[ { length: 600000, chunkSize: 261120, filename: 'big.bin', metadata: { owner: 'u1' } } ]
chunks: 3
downloaded 600000
```

### 5.2 Node.js example

```js
import { MongoClient, GridFSBucket } from "mongodb";
import fs from "node:fs";

const client = new MongoClient("mongodb://127.0.0.1:27017");
await client.connect();
const db = client.db("app");
const bucket = new GridFSBucket(db, { bucketName: "files" });

// upload (streaming)
fs.createReadStream("./video.mp4")
  .pipe(bucket.openUploadStream("video.mp4", { metadata: { owner: "u1", type: "video/mp4" } }))
  .on("finish", () => console.log("uploaded"));

// download by name (latest revision)
bucket.openDownloadStreamByName("video.mp4").pipe(fs.createWriteStream("./copy.mp4"));

// download by id
bucket.openDownloadStream(fileId).pipe(res);   // e.g. in Express

// list and delete
const files = await bucket.find({ "metadata.owner": "u1" }).toArray();
await bucket.delete(fileId);
```

### 5.3 Python example

```python
import gridfs
from pymongo import MongoClient

db = MongoClient()["app"]
fs = gridfs.GridFS(db)

file_id = fs.put(b"hello", filename="hello.txt", owner="u1")
data = fs.get(file_id).read()
fs.delete(file_id)
```

### 5.4 Range reads

Because data is chunked, you can stream partial content (video seeking):

```js
bucket.openDownloadStream(fileId, { start: 1_000_000, end: 2_000_000 })
```

### 5.5 Indexes

Drivers create `files_id + n` (unique) on chunks and `filename + uploadDate` on files automatically on first write. Index `metadata.*` fields you query.

### 5.6 When to use and when not to

Use GridFS when:

- Files exceed 16 MB.
- You want to read portions of a file without loading it all.
- You want files replicated, backed up, and access-controlled together with your data.

Prefer **object storage (S3, GCS, Azure Blob)** with only the URL in MongoDB when:

- Files are small and served directly to browsers (CDN, signed URLs).
- You need high download throughput at low cost.
- The database size would balloon and slow backups.

For files below 16 MB that are rarely accessed, storing them as a `Binary` field in a document works but is usually still worse than object storage.

---

## 6. Views

### 6.1 The idea

A **view** is a read-only, named, saved aggregation pipeline over a collection (or another view). Nothing is stored; the pipeline runs each time you query the view. Underlying data and indexes are used.

### 6.2 Creating

```js
db.createView("adults", "users", [
  { $match: { age: { $gte: 18 } } },
  { $project: { pw: 0 } }
])
```

Real output of `db.adults.find()` with users `a` (age 30) and `b` (age 15):

```
[ { _id: ObjectId('...'), n: 'a', email: 'a@x', age: 30 } ]
```

The minor is filtered out and the `pw` field is hidden.

### 6.3 Querying

```js
db.adults.find({ email: /@x$/ })
db.adults.aggregate([{ $count: "n" }])
```

You can use `find`, `aggregate`, and `countDocuments` on a view.

### 6.4 Uses

- **Hide sensitive fields** and grant users access to the view only (with RBAC) instead of the base collection.
- **Simplify** complex joins for analysts: `db.createView("orders_full", "orders", [ {$lookup...}, {$unwind...} ])`.
- **Stable API** for consumers while you refactor the schema.

### 6.5 Management

```js
db.getCollectionInfos({ type: "view" })
db.adults.drop()                          // drops the view only
db.runCommand({ collMod: "adults", viewOn: "users", pipeline: [ /* new */ ] })
```

### 6.6 Limitations

- Read-only: no inserts, updates, or deletes on a view.
- No indexes on a view itself; queries rely on indexes of the source collection (placing `$match` first in the pipeline lets it use them).
- Not allowed: `$out`, `$merge`, `$text` as first stage, `$geoNear` is allowed only as first stage in some versions.
- No `mapReduce`, and `$natural` sort is not allowed.
- Collation is fixed at creation.
- Every query re-runs the pipeline: heavy pipelines make slow views. Use a materialized view if needed (next section).

---

## 7. On-demand materialized views

### 7.1 The idea

A **materialized view** stores the **results** of an aggregation in a real collection, so reads are instant. MongoDB's version is **on-demand**: you refresh it by re-running the pipeline with `$merge` (or `$out`). It does not update itself.

### 7.2 Building with $merge

```js
db.sales.aggregate([
  { $group: { _id: "$p", total: { $sum: "$amt" } } },
  { $merge: { into: "sales_by_p", whenMatched: "replace", whenNotMatched: "insert" } }
])
```

Real output of `db.sales_by_p.find()` after sales `x:10, x:5, y:7`:

```
[ { _id: 'x', total: 15 }, { _id: 'y', total: 7 } ]
```

### 7.3 Incremental refresh

Only recompute what changed since the last run:

```js
const last = db.meta.findOne({ _id: "sales_by_day" })?.lastRun ?? new Date(0);
const now = new Date();

db.sales.aggregate([
  { $match: { at: { $gte: last, $lt: now } } },
  { $group: { _id: { $dateTrunc: { date: "$at", unit: "day" } }, total: { $sum: "$amt" } } },
  { $merge: {
      into: "sales_by_day",
      whenMatched: [{ $set: { total: { $add: ["$total", "$$new.total"] } } }],
      whenNotMatched: "insert"
  } }
]);

db.meta.updateOne({ _id: "sales_by_day" }, { $set: { lastRun: now } }, { upsert: true });
```

### 7.4 $merge vs $out

| | `$out` | `$merge` |
|---|---|---|
| Target exists | Replaced atomically | Merged, replaced, kept, failed, or custom pipeline |
| Can write to same collection | No | Yes |
| Sharded output | Limited | Yes |
| Incremental | No | Yes |

### 7.5 Scheduling

Run the refresh with cron, a Node scheduler, a worker, or an Atlas Trigger (scheduled). Or react to change streams to refresh when the source changes.

### 7.6 View vs materialized view

| | View | Materialized view |
|---|---|---|
| Data stored | No | Yes (a real collection) |
| Freshness | Always current | As fresh as the last refresh |
| Read speed | Same as the pipeline | Fast, can have its own indexes |
| Use when | Simple, cheap pipelines, security | Heavy aggregations, dashboards |

---

## 8. Geospatial queries

### 8.1 The idea

MongoDB can store points, lines, and polygons and answer questions like "what is within 5 km of me?" It supports two models:

- **2dsphere** (GeoJSON on a sphere, real Earth distances in meters). Use this for real-world coordinates.
- **2d** (flat plane, legacy coordinate pairs). Use for game maps and non-Earth planes.

### 8.2 Storing GeoJSON

Coordinates are **[longitude, latitude]** (longitude first!).

```js
db.places.insertMany([
  { name: "Cafe", loc: { type: "Point", coordinates: [77.5946, 12.9716] } },
  { name: "Park", loc: { type: "Point", coordinates: [77.6, 12.98] } },
  { name: "Far",  loc: { type: "Point", coordinates: [72.87, 19.07] } }
])
db.places.createIndex({ loc: "2dsphere" })
```

GeoJSON types: `Point`, `LineString`, `Polygon`, `MultiPoint`, `MultiLineString`, `MultiPolygon`, `GeometryCollection`.

### 8.3 $near: closest first, within a distance

```js
db.places.find({
  loc: { $near: {
      $geometry: { type: "Point", coordinates: [77.595, 12.972] },
      $maxDistance: 5000      // meters
  } }
}, { _id: 0, name: 1 })
// [ { name: 'Cafe' }, { name: 'Park' } ]
```

Results come sorted nearest first. `$near` requires a geospatial index. `$nearSphere` is the sibling for 2d indexes on a sphere.

### 8.4 $geoNear: nearest with distances

`$geoNear` is an aggregation stage and **must be the first stage**. It adds the distance:

```js
db.places.aggregate([
  { $geoNear: {
      near: { type: "Point", coordinates: [77.595, 12.972] },
      distanceField: "dist",
      spherical: true,
      maxDistance: 100000,
      query: { open: true }          // extra filter
  } },
  { $project: { _id: 0, name: 1, dist: { $round: ["$dist", 0] } } }
])
```

Real result without `maxDistance`:

```
[ { name: 'Cafe', dist: 62 }, { name: 'Park', dist: 1043 }, { name: 'Far', dist: 846210 } ]
```

Distances are in meters.

### 8.5 $geoWithin: inside a shape (no sorting)

```js
// circle, radius in radians = km / 6378.1
db.places.find({ loc: { $geoWithin: { $centerSphere: [[77.6, 12.97], 10 / 6378.1] } } })

// polygon
db.places.find({ loc: { $geoWithin: { $geometry: {
  type: "Polygon",
  coordinates: [[[77.5, 12.9], [77.7, 12.9], [77.7, 13.1], [77.5, 13.1], [77.5, 12.9]]]
} } } })
```

Polygons must be **closed** (first point equals last) and use counter-clockwise exterior rings.

### 8.6 $geoIntersects

Find shapes that touch or overlap another shape, e.g. which delivery zone contains a point:

```js
db.zones.find({ area: { $geoIntersects: { $geometry: { type: "Point", coordinates: [77.59, 12.97] } } } })
```

### 8.7 Which operator to use

| Need | Operator |
|---|---|
| Nearest first, with limit | `$near` (find) or `$geoNear` (aggregate) |
| Distance value in results | `$geoNear` |
| "Is it inside this shape?" | `$geoWithin` |
| "Which shapes contain / cross this?" | `$geoIntersects` |

### 8.8 Tips

- `$geoWithin` does not need an index but is faster with one.
- Compound indexes: `{ category: 1, loc: "2dsphere" }` supports "restaurants near me".
- Distances are great-circle (spherical) in meters for 2dsphere.
- Validate coordinates: longitude in [-180, 180], latitude in [-90, 90]; a swapped pair is the most common bug.
- Use `$jsonSchema` validators to enforce GeoJSON shape.

---

## 9. Atlas Search overview

### 9.1 The idea

Regular indexes answer exact or range lookups. **Atlas Search** embeds Apache Lucene next to your data so you get search-engine features without running Elasticsearch: full-text, relevance scoring, fuzzy matching, autocomplete, facets, highlighting, synonyms.

It is available on MongoDB Atlas (and as a search deployment for self-managed/Community in recent versions). You define a **search index** and query it with the `$search` aggregation stage.

### 9.2 Defining an index

Dynamic mapping indexes all fields; static mapping is more controlled:

```json
{
  "mappings": {
    "dynamic": false,
    "fields": {
      "title": { "type": "string" },
      "description": { "type": "string" },
      "name": [{ "type": "autocomplete" }, { "type": "string" }]
    }
  }
}
```

### 9.3 Querying

```js
db.movies.aggregate([
  { $search: {
      index: "default",
      text: { query: "space adventure", path: ["title", "plot"], fuzzy: { maxEdits: 1 } }
  } },
  { $limit: 10 },
  { $project: { title: 1, score: { $meta: "searchScore" } } }
])
```

### 9.4 Common operators

| Operator | Purpose |
|---|---|
| `text` | Analyzed text match, with `fuzzy` for typos |
| `phrase` | Words in order |
| `autocomplete` | Search-as-you-type |
| `compound` | `must`, `should`, `mustNot`, `filter` combos with scoring |
| `range` | Numbers and dates |
| `near` | Boost by closeness to a value or location |
| `moreLikeThis` | Similar documents |
| `wildcard`, `regex` | Pattern matching |
| `facet` | Counts per category (use `$searchMeta`) |

### 9.5 Compound example

```js
{ $search: { compound: {
    must:   [{ text: { query: "laptop", path: "title" } }],
    filter: [{ range: { path: "price", lte: 1500 } }],
    should: [{ text: { query: "ultralight", path: "description", score: { boost: { value: 3 } } } }]
} } }
```

### 9.6 Atlas Search vs `$text`

| | `$text` index | Atlas Search |
|---|---|---|
| Availability | Any MongoDB | Atlas / search deployment |
| Relevance, fuzzy, autocomplete | Basic | Rich |
| Facets, highlight | No | Yes |
| Languages/analyzers | Limited | Many, customizable |
| Indexes in | The database | Separate Lucene index (eventually consistent) |

Search indexes are eventually consistent with the collection, updated asynchronously from the oplog.

---

## 10. Atlas Vector Search overview

### 10.1 The idea

An **embedding** is a list of numbers (a vector) produced by an ML model that represents the meaning of text, images, or audio. Items with similar meaning have vectors close together. **Vector Search** finds the nearest vectors, which enables semantic search, recommendations, and retrieval-augmented generation (RAG) for LLMs.

Store the embedding next to your data:

```js
db.docs.insertOne({
  title: "How to reset a password",
  text: "Go to settings and choose reset password...",
  embedding: [0.012, -0.044, 0.31, /* ... 1536 numbers ... */]
})
```

### 10.2 Creating a vector index

```js
db.docs.createSearchIndex("vec_index", "vectorSearch", {
  fields: [
    { type: "vector", path: "embedding", numDimensions: 1536, similarity: "cosine" },
    { type: "filter", path: "lang" }
  ]
})
```

Similarity options: `cosine`, `euclidean`, `dotProduct`. `numDimensions` must match your embedding model.

### 10.3 Querying with $vectorSearch

```js
db.docs.aggregate([
  { $vectorSearch: {
      index: "vec_index",
      path: "embedding",
      queryVector: queryEmbedding,     // embed the user's question with the same model
      numCandidates: 200,              // ANN candidates examined
      limit: 5,
      filter: { lang: "en" }
  } },
  { $project: { title: 1, text: 1, score: { $meta: "vectorSearchScore" } } }
])
```

`numCandidates` trades recall for speed (aim for 10x to 20x `limit`). Search is **approximate nearest neighbour** (HNSW) unless you use `exact: true`.

### 10.4 RAG flow

```
1. Chunk documents  -> 2. Embed chunks (model)  -> 3. Store in MongoDB with embedding
4. User question    -> 5. Embed question        -> 6. $vectorSearch top-k chunks
7. Put chunks + question into the LLM prompt    -> 8. Answer grounded in your data
```

### 10.5 Hybrid search

Combine keyword (`$search`) and vector results, for example with reciprocal rank fusion using `$unionWith` and `$group`, or Atlas's `$rankFusion` (newer versions). Exact keywords (product codes) plus meaning gives the best relevance.

### 10.6 Practical notes

- Keep one embedding model per index; changing the model means re-embedding everything.
- Vector dimensions cost storage (1536 floats is about 6 KB per document); quantization options reduce it.
- Pre-filter with `filter` fields declared in the index; filtering after the search reduces results.
- Vector data is not exact; test recall for your use case.

---

## 11. Choosing the right feature

| Need | Use |
|---|---|
| Millions of readings per hour with timestamps | Time series collection |
| Keep only the last N log lines | Capped collection |
| Remove expired sessions and codes | TTL index |
| Store a 2 GB video in MongoDB | GridFS (or object storage + URL) |
| Hide fields from a team, simplify joins | View |
| Fast dashboard over heavy aggregations | Materialized view (`$merge`) |
| Stores near a user | Geospatial `2dsphere` + `$near` |
| Google-like search box | Atlas Search |
| "Find similar" and RAG | Vector Search |
| React to inserts in real time | Change streams (see `15-mongodb-change-streams.md`) |

---

## 12. Common mistakes

1. **Swapping latitude and longitude.** GeoJSON is `[lng, lat]`.
2. **Storing the TTL field as a string or number.** It must be a date, otherwise nothing is ever deleted.
3. **Expecting TTL to delete at the exact second.** The monitor runs about every 60 seconds.
4. **Putting changing values in a time series `metaField`.** This creates a bucket per value and ruins compression.
5. **Using a capped collection and trying to delete one document.** Not allowed; use TTL or a regular collection.
6. **Building a view over a heavy pipeline and querying it constantly.** Use `$merge` into a collection.
7. **Using GridFS for small public images.** Use object storage plus a CDN.
8. **Forgetting `$geoNear` must be the first stage.**
9. **Not matching `numDimensions` to the embedding model.** Index creation succeeds but inserts or queries fail or are ignored.
10. **Assuming Atlas Search is transactional.** Search indexes lag the data slightly.

---

## Quick Cheat Sheet

```js
// Time series
db.createCollection("m", { timeseries: { timeField: "ts", metaField: "src", granularity: "seconds" }, expireAfterSeconds: 604800 })

// Capped
db.createCollection("log", { capped: true, size: 1048576, max: 1000 })
db.log.find().sort({ $natural: -1 })

// TTL
db.s.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })
db.otp.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 })

// GridFS (Node)
const b = new GridFSBucket(db); fs.createReadStream(p).pipe(b.openUploadStream("name"))
b.openDownloadStreamByName("name").pipe(res)

// View
db.createView("v", "src", [{ $match: { ok: true } }, { $project: { secret: 0 } }])

// Materialized view
db.src.aggregate([{ $group: { _id: "$k", n: { $sum: 1 } } }, { $merge: { into: "src_counts", whenMatched: "replace" } }])

// Geo
db.p.createIndex({ loc: "2dsphere" })
db.p.find({ loc: { $near: { $geometry: { type: "Point", coordinates: [lng, lat] }, $maxDistance: 5000 } } })
db.p.aggregate([{ $geoNear: { near: pt, distanceField: "d", spherical: true } }])

// Search
{ $search: { text: { query: "q", path: "title" } } }
{ $vectorSearch: { index: "i", path: "embedding", queryVector: v, numCandidates: 200, limit: 5 } }
```

---

## Practice Questions

**1. What is the difference between `timeField` and `metaField` in a time series collection?**

<details>
<summary>Answer</summary>

`timeField` is the required date field holding each measurement's timestamp. `metaField` is an optional field (often a sub-document) that identifies the series source, like a device id or location. It should hold data that rarely changes, because documents with the same meta value are grouped into the same buckets.
</details>

**2. You insert 5 documents into a capped collection with `max: 3`. Which remain and in what order?**

<details>
<summary>Answer</summary>

The last three inserted (3, 4, 5), in insertion order. The oldest documents are overwritten automatically.
</details>

**3. Why might a TTL index not remove an expired document?**

<details>
<summary>Answer</summary>

The field may not be a BSON date, the field may be missing, the index may be compound (TTL needs a single-field index), or the 60-second background monitor has not run yet. It may also be a capped collection, which does not support TTL.
</details>

**4. How would you make a document expire at an exact time you choose per document?**

<details>
<summary>Answer</summary>

Create a TTL index with `expireAfterSeconds: 0` on an `expiresAt` date field and store the desired expiry date in each document.
</details>

**5. When is GridFS the right choice, and when is object storage better?**

<details>
<summary>Answer</summary>

GridFS fits files over 16 MB or when you want ranged reads and want files stored, replicated, and secured together with your data. Object storage (S3 and similar) with a URL in MongoDB is better for small or public files served through a CDN, for high-throughput downloads, and to keep database size and backups small.
</details>

**6. How does GridFS store a 600 KB file with default settings?**

<details>
<summary>Answer</summary>

It writes one document to `fs.files` (metadata: length, chunkSize, filename, uploadDate) and splits the data into chunks of 255 KB (261120 bytes) stored in `fs.chunks`, each with `files_id` and sequence `n`. 600,000 bytes becomes 3 chunks.
</details>

**7. What is the difference between a view and an on-demand materialized view?**

<details>
<summary>Answer</summary>

A view stores only the pipeline and recomputes it on every query, so it is always fresh but as slow as the pipeline. A materialized view stores results in a real collection (built with `$merge` or `$out`), so reads are fast and indexable but only as fresh as the last refresh you ran.
</details>

**8. Write a query for places within 5 km of a point, nearest first. What index is required and what is the coordinate order?**

<details>
<summary>Answer</summary>

Create `db.places.createIndex({ loc: "2dsphere" })` and query `{ loc: { $near: { $geometry: { type: "Point", coordinates: [lng, lat] }, $maxDistance: 5000 } } }`. GeoJSON coordinates are `[longitude, latitude]`, and distance is in meters.
</details>

**9. What is special about the `$geoNear` stage?**

<details>
<summary>Answer</summary>

It must be the first stage of an aggregation pipeline, requires a geospatial index, sorts results nearest first, and writes the computed distance into the field named by `distanceField` (meters when `spherical: true` with 2dsphere).
</details>

**10. Describe how a RAG application uses Atlas Vector Search.**

<details>
<summary>Answer</summary>

Documents are split into chunks, each embedded by a model, and stored with the embedding vector in MongoDB with a `vectorSearch` index. At question time the question is embedded with the same model, `$vectorSearch` returns the top-k nearest chunks (optionally pre-filtered), and those chunks are placed in the LLM prompt so the answer is grounded in your data.
</details>
