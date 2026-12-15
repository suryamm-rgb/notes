# MongoDB Introduction and Setup

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What is MongoDB](#1-what-is-mongodb)
2. [SQL vs NoSQL](#2-sql-vs-nosql)
3. [The Document Model](#3-the-document-model)
4. [BSON](#4-bson)
5. [Databases, Collections and Documents](#5-databases-collections-and-documents)
6. [Installing MongoDB](#6-installing-mongodb)
7. [Running the MongoDB Server](#7-running-the-mongodb-server)
8. [mongosh, the MongoDB Shell](#8-mongosh-the-mongodb-shell)
9. [MongoDB Atlas](#9-mongodb-atlas)
10. [MongoDB Compass](#10-mongodb-compass)
11. [Connection Strings](#11-connection-strings)
12. [Architecture Overview](#12-architecture-overview)
13. [Terminology Mapping from SQL to MongoDB](#13-terminology-mapping-from-sql-to-mongodb)
14. [The Sample Shop Dataset](#14-the-sample-shop-dataset)
15. [Your First Session](#15-your-first-session)
16. [Common Mistakes](#16-common-mistakes)

- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

> All outputs in this note were produced by running the commands against a real `mongod` 8.3.4 using `mongosh`. Your `_id` values and timestamps will differ.

---

## 1. What is MongoDB

MongoDB is an open-source, **document-oriented database**. Instead of storing data in rows inside tables, it stores data in **documents** (JSON-like objects) inside **collections**.

```js
// One document describing a user
{
  _id: 1,
  name: "Asha",
  email: "asha@example.com",
  age: 28,
  tags: ["vip", "early"],
  address: { city: "Pune", zip: "411001" }
}
```

Key ideas:

- A document is a set of **field: value** pairs, like a JavaScript object or a Python dict.
- Values can be simple (string, number, date) or complex (arrays, nested documents).
- Documents in the same collection do **not** have to share the same fields (a flexible schema).
- Data that is read together is stored together, so many queries need no joins.
- It scales horizontally by splitting data across machines (sharding) and stays available through replica sets.

### Why people choose MongoDB

| Reason                              | Explanation                                                                                    |
| ----------------------------------- | ---------------------------------------------------------------------------------------------- |
| Natural fit for application objects | An object in your code maps directly to one document. No object-relational mapping gymnastics. |
| Flexible schema                     | Add a field to new documents without a migration of the whole table.                           |
| Rich queries                        | Filters, projections, aggregation pipelines, text search, geospatial queries, and more.        |
| Horizontal scaling                  | Built-in sharding spreads data and load across servers.                                        |
| High availability                   | Replica sets give automatic failover.                                                          |
| Developer experience                | JSON-like documents, a JavaScript-style shell, and drivers for every major language.           |

### When MongoDB is a good fit

- Content catalogues, product catalogues, user profiles.
- Event logs, IoT readings, time series data.
- Applications whose data shape changes often.
- Data that is naturally hierarchical (an order with its line items).

### When to think twice

- Workloads dominated by many-to-many relationships with heavy multi-table joins and complex reporting. A relational database may be simpler.
- Systems that need strict, enforced relational constraints everywhere (foreign keys). MongoDB has no foreign keys; you manage references yourself.

MongoDB does support multi-document ACID transactions (see the transactions note), so it is not limited to simple data. It is simply optimised for a different shape of data.

---

## 2. SQL vs NoSQL

**NoSQL** is an umbrella term ("not only SQL") for databases that do not use the relational table model. There are four main families:

| Family      | Idea                                            | Examples           |
| ----------- | ----------------------------------------------- | ------------------ |
| Document    | JSON-like documents in collections              | MongoDB, Couchbase |
| Key-value   | A key maps to an opaque value                   | Redis, DynamoDB    |
| Wide-column | Rows with dynamic columns grouped into families | Cassandra, HBase   |
| Graph       | Nodes and edges                                 | Neo4j              |

MongoDB is a **document database**.

### Side by side comparison

| Aspect          | Relational (SQL)                         | MongoDB                                                     |
| --------------- | ---------------------------------------- | ----------------------------------------------------------- |
| Data unit       | Row in a table                           | Document in a collection                                    |
| Schema          | Fixed, defined up front (`CREATE TABLE`) | Flexible; optional validation rules                         |
| Relationships   | Foreign keys and joins                   | Embedding or references; `$lookup` when needed              |
| Query language  | SQL                                      | Query documents and aggregation pipelines (JavaScript-like) |
| Scaling         | Mostly vertical; sharding is add-on      | Horizontal sharding built in                                |
| Transactions    | Core feature                             | Supported across documents, collections, shards             |
| Normalisation   | Strongly encouraged                      | Denormalise based on how data is read                       |
| Adding a column | `ALTER TABLE`                            | Just start writing the field                                |

### The same data in both worlds

An order with its line items in SQL needs two tables and a join:

```sql
-- SQL
SELECT o.id, o.total, i.sku, i.qty
FROM orders o
JOIN order_items i ON i.order_id = o.id
WHERE o.id = 1001;
```

In MongoDB the line items live **inside** the order document:

```js
{
  _id: 1001,
  userId: 1,
  status: "shipped",
  total: 55120,
  items: [
    { sku: 101, qty: 1, price: 55000 },
    { sku: 105, qty: 1, price: 120 }
  ],
  createdAt: ISODate("2026-01-10T00:00:00Z")
}
```

One read returns the whole order:

```js
db.orders.findOne({ _id: 1001 });
```

### Schema flexibility is a tool, not a free pass

"Schemaless" really means "the database does not force a schema by default". Your application still has a schema. In production you normally add **schema validation** rules to protect data quality (covered in a later note).

---

## 3. The Document Model

### A document

A document is an ordered set of field/value pairs. Field names are strings. Documents can nest as deeply as the 16 MB size limit allows (and the nesting depth limit of 100 levels).

```js
{
  _id: 101,
  name: "Laptop",
  price: 55000,
  category: "electronics",
  stock: 12,
  tags: ["computer", "work"],
  ratings: [5, 4, 4]
}
```

### The `_id` field

Every document has a unique `_id`. It is the primary key.

- If you do not supply one, the driver/server creates an `ObjectId`.
- It is automatically indexed (unique).
- It is immutable once the document is created.
- It can be any BSON type except an array.

### Embedding (denormalised)

Store related data inside the same document.

```js
{
  _id: 1,
  name: "Asha",
  address: { city: "Pune", zip: "411001" }
}
```

Good when the child data is read with the parent and belongs to it.

### Referencing (normalised)

Store the `_id` of another document and look it up when needed.

```js
// order points at a user
{ _id: 1001, userId: 1, total: 55120 }
```

Good when the data is shared by many documents or grows without bound. The data modelling note covers when to choose which.

### Documents in one collection can differ

```js
db.users.insertOne({ _id: 4, name: "John", age: 19 }); // no address
db.users.insertOne({ _id: 5, name: "Zoya", address: { city: "Delhi" } }); // has address
```

Both are valid in the same collection. Your queries must be written knowing a field may be absent.

### Document limits to remember

| Limit                  | Value                                                    |
| ---------------------- | -------------------------------------------------------- |
| Max BSON document size | 16 MiB (`16777216` bytes)                                |
| Max nesting depth      | 100 levels                                               |
| `_id`                  | Must be unique within the collection; cannot be an array |

You can confirm the size limit from the server:

```js
db.hello().maxBsonObjectSize;
// 16777216
```

---

## 4. BSON

MongoDB stores documents on disk and sends them over the network in **BSON** (Binary JSON). You write and read JSON-like syntax; the driver converts to and from BSON.

### Why not plain JSON?

| JSON                                                    | BSON                                                                                             |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Text                                                    | Binary, faster to scan and traverse                                                              |
| Few types: string, number, boolean, null, array, object | Many types: int32, int64, double, Decimal128, date, ObjectId, binary, regex, timestamp, and more |
| No native date type                                     | Native `Date`                                                                                    |
| Numbers are ambiguous                                   | Distinct integer and floating types                                                              |

### How big is a document?

The shell has a helper to measure the BSON size in bytes:

```js
bsonsize({ name: "Asha", age: 28 });
// 29

bsonsize(db.users.findOne({ _id: 1 }));
// 170
```

### Extended JSON

When BSON-only types must appear in text (for example `mongoexport` output or logs) MongoDB uses **Extended JSON**:

```json
{
  "_id": { "$oid": "65a1b2c3d4e5f6a7b8c9d0e1" },
  "createdAt": { "$date": "2026-01-10T00:00:00Z" }
}
```

The shell shows the friendlier forms `ObjectId("...")` and `ISODate("...")`.

The next note in the series, data types and BSON, goes deep on each type.

---

## 5. Databases, Collections and Documents

MongoDB is organised in three levels.

```
MongoDB deployment
  |-- database: shop
  |     |-- collection: users      --> documents
  |     |-- collection: products   --> documents
  |     |-- collection: orders     --> documents
  |-- database: blog
        |-- collection: posts
```

### Databases

A database is a container for collections. Each has its own files and permissions.

Special databases that exist on every server:

| Database | Purpose                                                   |
| -------- | --------------------------------------------------------- |
| `admin`  | Administrative commands, users with global roles          |
| `local`  | Replica set internals such as the oplog; never replicated |
| `config` | Internal data for sharded clusters and sessions           |

You can confirm which exist:

```js
db.adminCommand({ listDatabases: 1, nameOnly: true })
  .databases.map((d) => d.name)
  .sort();
// [ 'admin', 'config', 'lab', 'local', 'shop' ]
```

### Collections

A collection is a group of documents, roughly a table without a fixed schema.

```js
db.getCollectionNames();
// [ 'users', 'orders', 'products' ]
```

### Documents

The records themselves. They are stored in BSON.

### Implicit creation

Databases and collections are created **lazily**: the first time you write data.

```js
use lab                                  // switches context; nothing is on disk yet
db.notes.insertOne({ t: "hi" })
// { acknowledged: true, insertedId: ObjectId('6b210aa70d4f84fa9c1a04ea') }
```

After the insert, `lab` appears in the list of databases (see the output above). You can also create a collection explicitly when you need options such as validation, capped size, or time series:

```js
db.createCollection("logs", { capped: true, size: 1048576 });
```

### Naming rules

| Item            | Rules                                                                                              |
| --------------- | -------------------------------------------------------------------------------------------------- | ------------------------------- |
| Database name   | Case sensitive on most systems; cannot contain `/ \ . " $ \* < > :                                 | ?` or spaces; max 64 characters |
| Collection name | Cannot be empty, contain `$`, null char, or start with `system.`                                   |
| Field name      | Can contain most characters; avoid `.` and a leading `$` (they confuse dot notation and operators) |

Use short, lowercase, plural collection names (`users`, `orders`) and camelCase fields (`createdAt`).

---

## 6. Installing MongoDB

There are two ways to get a MongoDB: run it yourself (Community Server), or use the managed cloud service (Atlas, next sections).

### macOS (Homebrew)

```bash
brew tap mongodb/brew
brew install mongodb-community
brew install mongosh                 # the shell, if not bundled
```

Binaries are placed in `/opt/homebrew/bin` on Apple Silicon (`/usr/local/bin` on Intel).

Start it as a background service:

```bash
brew services start mongodb-community
brew services stop mongodb-community
```

### Ubuntu / Debian

Add the official MongoDB apt repository (see the docs for the current key and list file), then:

```bash
sudo apt-get update
sudo apt-get install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod        # start on boot
sudo systemctl status mongod
```

### Windows

Download the MSI installer from mongodb.com, choose "Complete", and leave "Install MongoDB as a Service" ticked. The service is named `MongoDB`.

### Docker

The quickest way to try a version without installing it:

```bash
docker run -d --name mongo -p 27017:27017 -v mongo-data:/data/db mongo:8
docker exec -it mongo mongosh
```

### Check the installation

```bash
mongod --version
mongosh --version
```

You can also ask a running server:

```js
db.version();
// 8.3.4
```

### Default locations

| Item           | Linux package                 | Homebrew (Apple Silicon)                  |
| -------------- | ----------------------------- | ----------------------------------------- |
| Config file    | `/etc/mongod.conf`            | `/opt/homebrew/etc/mongod.conf`           |
| Data directory | `/var/lib/mongodb`            | `/opt/homebrew/var/mongodb`               |
| Log file       | `/var/log/mongodb/mongod.log` | `/opt/homebrew/var/log/mongodb/mongo.log` |
| Default port   | 27017                         | 27017                                     |

---

## 7. Running the MongoDB Server

The server process is called **`mongod`** (the "d" is for daemon).

### Start it by hand

```bash
mkdir -p ~/mongo-data
mongod --dbpath ~/mongo-data --port 27017
```

Common options:

| Option           | Meaning                                                    |
| ---------------- | ---------------------------------------------------------- |
| `--dbpath`       | Folder that holds data files (must exist)                  |
| `--port`         | TCP port (default 27017)                                   |
| `--bind_ip`      | Interfaces to listen on (default localhost only)           |
| `--logpath`      | Write logs to a file instead of the terminal               |
| `--auth`         | Require authentication                                     |
| `--replSet name` | Start as a member of a replica set                         |
| `--fork`         | Run in the background (Linux only; not supported on macOS) |
| `--config file`  | Read options from a YAML config file                       |

On macOS, use a service manager or run in the background yourself:

```bash
nohup mongod --dbpath ~/mongo-data --port 27017 > mongod.log 2>&1 &
```

### A minimal config file

```yaml
# /etc/mongod.conf
storage:
  dbPath: /var/lib/mongodb
net:
  port: 27017
  bindIp: 127.0.0.1
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
security:
  authorization: enabled
```

Start with `mongod --config /etc/mongod.conf`.

### Security note

By default `mongod` binds only to `127.0.0.1` and has **no authentication**. Never expose a MongoDB with `--bind_ip 0.0.0.0` and no `--auth` to the internet. See the security note.

### Stopping cleanly

From the shell:

```js
use admin
db.shutdownServer()
```

Or send `SIGINT`/`SIGTERM` (Ctrl+C in the foreground). Avoid `kill -9`: it can leave the server needing recovery.

---

## 8. mongosh, the MongoDB Shell

`mongosh` is an interactive JavaScript (Node.js based) shell. It replaced the legacy `mongo` shell.

### Connecting

```bash
mongosh                                          # localhost:27017
mongosh --port 27111                             # custom port
mongosh "mongodb://localhost:27017/shop"         # connection string, opens the shop db
mongosh --quiet --eval 'db.version()'            # run one expression and exit
mongosh --quiet script.js                        # run a script file
```

### Basic shell commands

```js
show dbs                      // list databases
use shop                      // switch database (creates lazily)
db                            // current database name
show collections              // list collections
db.getName()                  // 'shop'
db.users.countDocuments()     // 5
help                          // help text
db.users.help()               // methods on a collection
exit                          // quit (or Ctrl+D)
```

### Because it is JavaScript

You can use variables, functions, loops, and modules:

```js
const names = db.users
  .find({}, { name: 1, _id: 0 })
  .toArray()
  .map((u) => u.name);
names;
// [ 'Asha', 'Ravi', 'Meera', 'John', 'Zoya' ]

for (let i = 0; i < 3; i++) {
  db.demo.insertOne({ n: i });
}
```

### Shell helpers vs scripts

| In the interactive shell only              | In scripts and `--eval`                                                                         |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| `show dbs`, `show collections`, `use shop` | Use `db.getSiblingDB("shop")`, `db.getCollectionNames()`, `db.adminCommand({listDatabases: 1})` |

`use` and `show` are shell conveniences, not JavaScript, so they do not work inside `.js` files.

```js
// works in a script
db = db.getSiblingDB("shop");
```

### Useful settings

```js
config.set("displayBatchSize", 50); // documents shown per page of results
it; // show the next batch of a cursor
cls; // clear the screen
load("seed.js"); // run another script
```

When a `find()` result has more than `displayBatchSize` (default 20) documents, the shell prints that many and waits for you to type `it`.

### Pretty output

`find()` output is already pretty-printed. To print compact JSON, or to build text output in scripts:

```js
print(JSON.stringify(db.users.findOne({ _id: 1 })));
printjson(db.users.findOne({ _id: 1 }));
```

### The `.mongoshrc.js` file

Put JavaScript in `~/.mongoshrc.js` and it runs on every start. Handy for defining helpers or a custom prompt.

---

## 9. MongoDB Atlas

**Atlas** is MongoDB's fully managed cloud database on AWS, Google Cloud and Azure. It handles provisioning, replication, backups, patching and monitoring.

### Typical steps to get started

1. Sign up at mongodb.com/atlas and create an organization and project.
2. Create a cluster. The free **M0** tier is enough for learning.
3. **Create a database user** (username and password) under Database Access.
4. **Allow your IP** under Network Access (add your current IP; avoid `0.0.0.0/0` outside of quick tests).
5. Click **Connect** and copy the connection string.
6. Connect with `mongosh`, Compass, or your application driver.

```bash
mongosh "mongodb+srv://cluster0.abcde.mongodb.net/shop" --username appUser
```

Never put the real password in source code; load it from an environment variable.

### What you get

| Feature                | Notes                                                |
| ---------------------- | ---------------------------------------------------- |
| Replica set by default | 3 nodes; automatic failover                          |
| Backups                | Snapshots and point-in-time restore (paid tiers)     |
| Monitoring             | Dashboards, slow query profiler, Performance Advisor |
| Atlas Search           | Lucene based full-text search                        |
| Vector Search          | Similarity search for embeddings                     |
| Data Explorer          | Browse and edit data in the browser                  |
| Scaling                | Change tier, add shards, auto-scaling                |

### Local vs Atlas

| Local mongod                    | Atlas                           |
| ------------------------------- | ------------------------------- |
| You manage everything           | Managed for you                 |
| Free; single node by default    | Free tier plus pay as you go    |
| Good for learning and CI        | Good for staging and production |
| Standalone is not a replica set | Always a replica set            |

---

## 10. MongoDB Compass

**Compass** is the official graphical client (desktop app).

What you can do:

- Connect to local servers, replica sets or Atlas using a connection string.
- Browse databases, collections and documents; edit documents in place.
- Build filters visually with the query bar (`{ age: { $gt: 30 } }`).
- Run and visualise **aggregation pipelines** stage by stage, with the intermediate output shown.
- View **schema analysis**: field types and value distributions per collection.
- Check **explain plans** to see if an index was used.
- Create and drop indexes; manage validation rules.
- Embedded `mongosh` panel at the bottom for typing commands.

### Using it

1. Open Compass and paste `mongodb://localhost:27017`.
2. Select `shop`, then `users`.
3. In the filter box enter `{ city: "Pune" }` and click **Find**.

Compass is for exploration. Code that goes into your application should be written and tested in `mongosh` or in your driver.

Other GUI options: the VS Code **MongoDB extension**, Studio 3T, and the Atlas Data Explorer.

---

## 11. Connection Strings

A connection string tells a client where the server is and how to connect.

### Standard format

```
mongodb://[user:password@]host1[:port1][,host2[:port2],...]/[database][?options]
```

Examples:

```text
mongodb://localhost:27017
mongodb://localhost:27017/shop
mongodb://appUser:s3cret@localhost:27017/shop?authSource=admin
mongodb://db1:27017,db2:27017,db3:27017/shop?replicaSet=rs0
```

### SRV format (Atlas)

````

```mongodb+srv://appUser

`mongodb+srv` looks up the host list and options through DNS, and enables TLS by default.

### Common options

| Option | Meaning |
|---|---|
| `replicaSet=rs0` | Name of the replica set |
| `authSource=admin` | Database where the user is defined |
| `retryWrites=true` | Retry safe writes once after transient errors |
| `w=majority` | Write concern (wait for a majority to acknowledge) |
| `readPreference=secondaryPreferred` | Where to read from |
| `maxPoolSize=50` | Max connections in the driver pool |
| `tls=true` | Use TLS |

### Special characters in passwords

If the password contains `@ : / ? # %`, percent-encode it (`p@ss` becomes `p%40ss`).

---

## 12. Architecture Overview

### The big picture

````

Application (driver)
|
v
+-----------+ a replica set = several mongod nodes
| mongod | <-- Primary (accepts writes)
| | Secondary (copies the primary's oplog)
+-----------+ Secondary
|
v
Storage engine (WiredTiger)
|
v
Data files, journal, indexes on disk

````

### Components

| Component | Role |
|---|---|
| **Driver** | Library in your language; builds BSON, manages the connection pool, retries |
| **mongod** | The database server process: query engine, storage, replication |
| **Storage engine (WiredTiger)** | Stores documents and indexes (B-tree structure) with compression, document-level concurrency, journaling |
| **Replica set** | A group of `mongod` nodes holding the same data; one primary and several secondaries; automatic election on failure |
| **mongos** | Query router used in a sharded cluster |
| **Config servers** | Store cluster metadata for sharding |
| **Shards** | Each holds a subset of the data (usually each a replica set) |

### Request path in plain words

1. The driver sends a command (`insert`, `find`, ...) over the wire protocol.
2. `mongod` parses it, picks a query plan, uses an index if one helps.
3. WiredTiger reads or writes data in memory cache; changes are written to the **journal** so they survive a crash.
4. For writes on a replica set, the operation is added to the **oplog**; secondaries replay it.
5. The server returns results (cursors return in batches).

### Durability and concurrency in short

- **Journal**: write-ahead log; protects from crashes between checkpoints.
- **Checkpoints**: WiredTiger writes a consistent snapshot to disk about every minute.
- **Document-level concurrency**: two operations on different documents run in parallel without locking the whole collection.
- **Compression**: Snappy by default for collections, prefix compression for indexes.

You can see the engine on your own server:

```js
db.serverStatus().storageEngine.name
// 'wiredTiger'
````

### Standalone vs replica set vs sharded cluster

| Deployment      | Use                                                                                          |
| --------------- | -------------------------------------------------------------------------------------------- |
| Standalone      | Learning, local dev, tests. No failover. Transactions and change streams need a replica set. |
| Replica set     | Production baseline: redundancy, failover, backups                                           |
| Sharded cluster | Datasets or throughput too large for one replica set                                         |

Later notes cover replication and sharding in detail.

---

## 13. Terminology Mapping from SQL to MongoDB

| SQL                      | MongoDB                                                  |
| ------------------------ | -------------------------------------------------------- |
| database                 | database                                                 |
| table                    | collection                                               |
| row / record             | document                                                 |
| column                   | field                                                    |
| primary key              | `_id` field (always present, unique)                     |
| index                    | index                                                    |
| foreign key              | reference (manual)                                       |
| `JOIN`                   | embedding, or `$lookup` in an aggregation                |
| `GROUP BY`               | `$group` stage in aggregation                            |
| view                     | view (read-only, defined by a pipeline)                  |
| `ALTER TABLE ADD COLUMN` | just write the new field (or backfill with `updateMany`) |
| transaction              | transaction (multi-document, on replica sets)            |

### Statement mapping

| SQL                                                     | MongoDB shell                                                  |
| ------------------------------------------------------- | -------------------------------------------------------------- |
| `INSERT INTO users (name, age) VALUES ('Asha', 28)`     | `db.users.insertOne({ name: "Asha", age: 28 })`                |
| `SELECT * FROM users`                                   | `db.users.find()`                                              |
| `SELECT name, age FROM users WHERE city = 'Pune'`       | `db.users.find({ city: "Pune" }, { name: 1, age: 1, _id: 0 })` |
| `SELECT * FROM users WHERE age > 30 AND city = 'Delhi'` | `db.users.find({ age: { $gt: 30 }, city: "Delhi" })`           |
| `SELECT * FROM users WHERE city IN ('Pune','Delhi')`    | `db.users.find({ city: { $in: ["Pune", "Delhi"] } })`          |
| `SELECT * FROM users ORDER BY age DESC LIMIT 3`         | `db.users.find().sort({ age: -1 }).limit(3)`                   |
| `SELECT COUNT(*) FROM users`                            | `db.users.countDocuments()`                                    |
| `SELECT DISTINCT city FROM users`                       | `db.users.distinct("city")`                                    |
| `UPDATE users SET age = 29 WHERE name = 'Asha'`         | `db.users.updateOne({ name: "Asha" }, { $set: { age: 29 } })`  |
| `DELETE FROM users WHERE age < 18`                      | `db.users.deleteMany({ age: { $lt: 18 } })`                    |
| `CREATE INDEX ix ON users(email)`                       | `db.users.createIndex({ email: 1 })`                           |
| `DROP TABLE users`                                      | `db.users.drop()`                                              |

### A real example of verifying the mapping

SQL: `SELECT city, COUNT(*) FROM users GROUP BY city ORDER BY city`

```js
db.users.aggregate([
  { $group: { _id: "$city", n: { $sum: 1 } } },
  { $sort: { _id: 1 } },
]);
// [ { _id: 'Delhi', n: 2 }, { _id: 'Mumbai', n: 1 }, { _id: 'Pune', n: 2 } ]
```

SQL join: orders with the user's name:

```js
db.orders.aggregate([
  { $match: { _id: 1001 } },
  {
    $lookup: {
      from: "users",
      localField: "userId",
      foreignField: "_id",
      as: "user",
    },
  },
  { $project: { total: 1, "user.name": 1 } },
]);
// [ { _id: 1001, total: 55120, user: [ { name: 'Asha' } ] } ]
```

Note that `$lookup` returns the joined documents as an **array** (`user`), even when only one matches.

---

## 14. The Sample Shop Dataset

The whole series uses one small dataset in a database called `shop`. Load it once and you can follow every example. Save this as `seed.js`:

```js
db = db.getSiblingDB("shop");
db.dropDatabase();

db.users.insertMany([
  {
    _id: 1,
    name: "Asha",
    email: "asha@example.com",
    age: 28,
    city: "Pune",
    tags: ["vip", "early"],
    active: true,
    address: { city: "Pune", zip: "411001" },
  },
  {
    _id: 2,
    name: "Ravi",
    email: "ravi@example.com",
    age: 35,
    city: "Delhi",
    tags: ["new"],
    active: true,
    address: { city: "Delhi", zip: "110001" },
  },
  {
    _id: 3,
    name: "Meera",
    email: "meera@example.com",
    age: 42,
    city: "Mumbai",
    tags: ["vip", "wholesale"],
    active: false,
    address: { city: "Mumbai", zip: "400001" },
  },
  {
    _id: 4,
    name: "John",
    email: "john@example.com",
    age: 19,
    city: "Pune",
    tags: [],
    active: true,
  },
  {
    _id: 5,
    name: "Zoya",
    email: "zoya@example.com",
    age: 31,
    city: "Delhi",
    tags: ["early", "new"],
    active: true,
    address: { city: "Delhi", zip: "110002" },
  },
]);

db.products.insertMany([
  {
    _id: 101,
    name: "Laptop",
    price: 55000,
    category: "electronics",
    stock: 12,
    tags: ["computer", "work"],
    ratings: [5, 4, 4],
  },
  {
    _id: 102,
    name: "Phone",
    price: 20000,
    category: "electronics",
    stock: 40,
    tags: ["mobile"],
    ratings: [4, 3],
  },
  {
    _id: 103,
    name: "Desk",
    price: 7500,
    category: "furniture",
    stock: 5,
    tags: ["office", "wood"],
    ratings: [5],
  },
  {
    _id: 104,
    name: "Chair",
    price: 3200,
    category: "furniture",
    stock: 0,
    tags: ["office"],
    ratings: [],
  },
  {
    _id: 105,
    name: "Notebook",
    price: 120,
    category: "stationery",
    stock: 300,
    tags: ["paper"],
    ratings: [3, 4, 5, 5],
  },
]);

db.orders.insertMany([
  {
    _id: 1001,
    userId: 1,
    status: "shipped",
    total: 55120,
    items: [
      { sku: 101, qty: 1, price: 55000 },
      { sku: 105, qty: 1, price: 120 },
    ],
    createdAt: new Date("2026-01-10"),
  },
  {
    _id: 1002,
    userId: 2,
    status: "pending",
    total: 20000,
    items: [{ sku: 102, qty: 1, price: 20000 }],
    createdAt: new Date("2026-02-05"),
  },
  {
    _id: 1003,
    userId: 1,
    status: "delivered",
    total: 10700,
    items: [
      { sku: 103, qty: 1, price: 7500 },
      { sku: 104, qty: 1, price: 3200 },
    ],
    createdAt: new Date("2026-03-15"),
  },
  {
    _id: 1004,
    userId: 3,
    status: "cancelled",
    total: 240,
    items: [{ sku: 105, qty: 2, price: 120 }],
    createdAt: new Date("2026-03-20"),
  },
]);
```

Run it with `mongosh --quiet seed.js` or paste it into the shell. Because it starts with `dropDatabase()`, you can re-run it at any time to reset your data.

Intentional design choices in the data:

- John (`_id: 4`) has **no `address`** to practise missing-field queries.
- John's `tags` is an **empty array** to practise `$size: 0`.
- The Chair has `stock: 0` and no ratings.
- Orders **reference** users by `userId` and **embed** their line `items`.

---

## 15. Your First Session

```js
use shop
```

### Count and read

```js
db.users.countDocuments();
// 5

db.users.findOne({ name: "Asha" });
// {
//   _id: 1, name: 'Asha', email: 'asha@example.com', age: 28, city: 'Pune',
//   tags: [ 'vip', 'early' ], active: true,
//   address: { city: 'Pune', zip: '411001' }
// }
```

### Project only the fields you need

```js
db.users.find({ city: "Pune" }, { name: 1, age: 1, _id: 0 });
// [ { name: 'Asha', age: 28 }, { name: 'John', age: 19 } ]
```

### Write a document

```js
db.getSiblingDB("lab").notes.insertOne({ t: "hi" });
// { acknowledged: true, insertedId: ObjectId('6b210aa70d4f84fa9c1a04ea') }
```

`acknowledged: true` means the server confirmed the write. `insertedId` is the generated `_id`.

### Look at server facts

```js
db.version(); // '8.3.4'
db.serverStatus().storageEngine.name; // 'wiredTiger'
db.hello().isWritablePrimary; // true on a standalone or primary
```

### Peek at how a query ran

```js
db.products.find({ _id: 101 }).explain().queryPlanner.winningPlan.stage;
// 'EXPRESS_IXSCAN'
```

A lookup by `_id` uses the automatic `_id` index (fast path). A filter on a field with no index shows `COLLSCAN` (reads every document).

### Clean up the scratch database

```js
db.getSiblingDB("lab").dropDatabase();
```

---

## 16. Common Mistakes

| Mistake                                                    | Fix                                                               |
| ---------------------------------------------------------- | ----------------------------------------------------------------- |
| Typing `show dbs` inside a `.js` script                    | Shell helpers only work interactively; use `db.adminCommand(...)` |
| Expecting `use mydb` to create the database                | It is created on first write                                      |
| Treating MongoDB as "no schema, no rules"                  | Design the document shape; add validation in production           |
| Copying SQL's fully normalised design                      | Embed data that is read together                                  |
| Exposing `mongod` to the internet without auth             | Enable authentication, bind to private interfaces, use TLS        |
| Running `mongod` with a data directory that does not exist | Create the directory first                                        |
| Forgetting that `find()` returns a cursor                  | Use `.toArray()` in scripts, or iterate                           |
| Using `kill -9` to stop the server                         | Use `db.shutdownServer()` or Ctrl+C                               |
| Using `--fork` on macOS                                    | Not supported; use `brew services` or `nohup ... &`               |
| Hard-coding the password in a connection string in code    | Use environment variables or a secrets manager                    |

---

## Quick Cheat Sheet

```text
MongoDB      Document database storing BSON documents in collections
Hierarchy    deployment > database > collection > document > field
_id          Unique primary key per document (ObjectId by default)
Limits       16 MiB per document, 100 nesting levels
Server       mongod            Shell: mongosh           GUI: Compass
Cloud        Atlas (M0 free tier)
Default      port 27017, bound to localhost, no auth
```

```js
// Shell
show dbs                          // interactive only
use shop
show collections
db.getSiblingDB("shop")           // use in scripts
db.version()
db.hello().maxBsonObjectSize
bsonsize(doc)

// Mapping
db.users.insertOne({...})         // INSERT
db.users.find(filter, projection) // SELECT
db.users.updateOne(f, {$set:{}})  // UPDATE
db.users.deleteMany(filter)       // DELETE
db.users.createIndex({email: 1})  // CREATE INDEX
db.users.aggregate([...])         // GROUP BY, JOIN ($lookup)
```

```bash
brew tap mongodb/brew && brew install mongodb-community   # macOS
mongod --dbpath ~/mongo-data --port 27017
mongosh "mongodb://localhost:27017/shop"
mongosh --quiet --eval 'db.version()'
```

---

## Practice Questions

1. What are the three levels of organisation in MongoDB, and what is each called in SQL terms?
2. Why does MongoDB store data as BSON instead of plain JSON?
3. When does a database or collection actually get created?
4. What is the maximum size of one document, and how can you check it from the shell?
5. Name the three special databases and what each is for.
6. Translate to MongoDB: `SELECT name FROM users WHERE age > 30 ORDER BY age DESC LIMIT 2`.
7. Why does `show dbs` fail inside a `.js` file, and what should you use?
8. What do the Database Access and Network Access steps in Atlas protect against?
9. What is the difference between embedding and referencing? Give an example from the shop dataset.
10. Why can't you run `mongod --fork` on macOS, and what can you do instead?

<details>
<summary>Answers</summary>

1. **Database** (same as a SQL database), **collection** (table) and **document** (row).
2. BSON is binary (faster to traverse) and adds types JSON lacks: dates, ObjectId, distinct int/long/double, Decimal128, binary data.
3. Lazily, on the first write (insert, or an upsert). `use shop` alone creates nothing on disk. Explicit `createCollection` also creates a collection.
4. 16 MiB (16,777,216 bytes). `db.hello().maxBsonObjectSize` returns it.
5. `admin` (administrative commands and global users), `local` (replica set internals like the oplog, not replicated), `config` (sharding metadata and sessions).
6. `db.users.find({ age: { $gt: 30 } }, { name: 1, _id: 0 }).sort({ age: -1 }).limit(2)`
7. `show` and `use` are interactive shell helpers, not JavaScript. In scripts use `db.getSiblingDB("shop")` and `db.getCollectionNames()` / `db.adminCommand({ listDatabases: 1 })`.
8. Database Access creates the user who may log in (authentication/authorisation); Network Access restricts which IP addresses may connect (network-level protection). Together they prevent anonymous or remote strangers from reaching your data.
9. Embedding stores related data inside the parent document (an order's `items` array). Referencing stores an `_id` pointing to another document (an order's `userId` pointing to a user).
10. The `--fork` mechanism is unsupported on macOS (`Server fork+exec via --fork ... is incompatible with macOS`). Use `brew services start mongodb-community`, or run with `nohup mongod ... &` / a separate terminal.

</details>
