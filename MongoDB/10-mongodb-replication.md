# MongoDB Replication

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is Replication and Why Do We Need It](#1-what-is-replication-and-why-do-we-need-it)
2. [Replica Set Architecture](#2-replica-set-architecture)
3. [Member Types: Primary, Secondary and Arbiter](#3-member-types-primary-secondary-and-arbiter)
4. [Starting a Local Replica Set](#4-starting-a-local-replica-set)
5. [The Oplog](#5-the-oplog)
6. [Elections and Failover](#6-elections-and-failover)
7. [Read Preference](#7-read-preference)
8. [Write Concern, w and j](#8-write-concern-w-and-j)
9. [Read Concern and Causal Consistency](#9-read-concern-and-causal-consistency)
10. [Rollbacks](#10-rollbacks)
11. [Hidden and Delayed Members](#11-hidden-and-delayed-members)
12. [Priority, Votes and Tags](#12-priority-votes-and-tags)
13. [The rs Commands](#13-the-rs-commands)
14. [Connection Strings and Drivers](#14-connection-strings-and-drivers)
15. [Common Problems and Best Practices](#15-common-problems-and-best-practices)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

> All outputs in this note were produced on a real local 3-node replica set (MongoDB 8.3.4, mongosh 2.9.2) on ports 27113, 27123 and 27133.

---

## 1. What Is Replication and Why Do We Need It

**Replication** means keeping the same data on several MongoDB servers at the same time.

Imagine you run a single `mongod`. If its disk dies, the machine is rebooted for a patch, or the data center loses power, your application is down, and maybe your data is gone.

With replication:

- **High availability**: if one server fails, another takes over automatically.
- **Data redundancy**: several copies of every write exist on different machines.
- **Read scaling** (limited): some reads can be served by other copies.
- **Maintenance without downtime**: restart members one at a time (rolling upgrade).
- **Special copies**: a delayed copy to recover from human mistakes, a hidden copy for reporting or backups.

A group of `mongod` processes that hold the same data is called a **replica set**.

Important: replication is **not** the same as sharding. Replication copies the *same* data to many nodes. Sharding *splits* data across nodes (see the sharding note). Production sharded clusters use both: every shard is itself a replica set.

Replication is **not a backup**. If you run `db.orders.drop()` on the primary, the drop is replicated to every secondary within milliseconds. You still need backups (see the backup note).

---

## 2. Replica Set Architecture

```
                 writes + reads (default)
   Client  ─────────────────────────────►  PRIMARY
                                              │
                                              │  oplog (async by default)
                          ┌───────────────────┼───────────────────┐
                          ▼                                       ▼
                     SECONDARY                               SECONDARY
                          ▲                                       ▲
                          └────────────── heartbeats ─────────────┘
                              (every 2 s, between all members)
```

Key facts:

- A replica set has **one primary** and any number of **secondaries**. Only one primary exists at a time (per term).
- Only the primary accepts writes. This is how MongoDB keeps a single order of operations.
- Members exchange **heartbeats** every 2 seconds (`heartbeatIntervalMillis`).
- A replica set can have up to **50 members**, but at most **7 voting members**.
- Every set has a name, given with `--replSet rs0` or `replication.replSetName` in the config file.
- Use an **odd number of voting members** (3, 5, 7). A 2-member set cannot elect a primary if either node is lost, because a majority of 2 is 2.

The defaults, read from my running set with `rs.conf().settings`:

```js
{
  chainingAllowed: true,
  heartbeatIntervalMillis: 2000,
  heartbeatTimeoutSecs: 10,
  electionTimeoutMillis: 10000,
  catchUpTimeoutMillis: -1,
  catchUpTakeoverDelayMillis: 30000,
  getLastErrorModes: {},
  getLastErrorDefaults: { w: 1, wtimeout: 0 },
  replicaSetId: ObjectId('6b210aa4b311c71727acd078')
}
```

`chainingAllowed: true` means a secondary may sync from another secondary rather than directly from the primary, which saves bandwidth.

---

## 3. Member Types: Primary, Secondary and Arbiter

### Primary

- Receives all write operations.
- Records every change in its **oplog**.
- By default also serves reads (read preference `primary`).

### Secondary

- Copies the primary's oplog and applies the operations to its own data set.
- Can serve reads if the client asks for it (read preference `secondary`).
- Can become primary through an election.
- Is **eventually consistent**: it may lag behind the primary by milliseconds to seconds (or more under load).

### Arbiter

- Holds **no data**. It only votes in elections.
- Used when you need an odd number of votes but cannot afford a third data-bearing node (a PSA set: Primary, Secondary, Arbiter).
- Downsides: it cannot help with write concern `majority` (it has no data to acknowledge with), and with only one data-bearing secondary, if that secondary is down, `w: "majority"` writes cannot be acknowledged. Prefer a third data-bearing member in production.
- Add one with `rs.addArb("host:port")`.

Rule of thumb: **Primary + Secondary + Secondary (PSS)** is the recommended minimum. PSA is a budget compromise.

### Other member flavours

| Flavour | Data? | Votes? | Can be primary? | Purpose |
|---|---|---|---|---|
| Regular secondary | yes | yes | yes | Standard member |
| Priority 0 | yes | yes | no | Standby in another data center |
| Hidden | yes | yes (can be) | no | Reporting, backups, invisible to clients |
| Delayed | yes | yes (can be) | no | Rollback window for human errors |
| Arbiter | no | yes | no | Tie-breaker vote only |

---

## 4. Starting a Local Replica Set

Steps (these are exactly what I ran):

**Step 1 - create data directories.**

```bash
mkdir -p r1 r2 r3
```

**Step 2 - start three `mongod` processes with the same `--replSet` name.**

```bash
mongod --replSet rs0 --port 27113 --dbpath r1 --bind_ip 127.0.0.1 --oplogSize 100
mongod --replSet rs0 --port 27123 --dbpath r2 --bind_ip 127.0.0.1 --oplogSize 100
mongod --replSet rs0 --port 27133 --dbpath r3 --bind_ip 127.0.0.1 --oplogSize 100
```

Note: on macOS, `--fork` is not supported. Running `mongod --fork` prints:

```
BadValue: Server fork+exec via `--fork` or `processManagement.fork` is incompatible with macOS
```

Run it in another terminal, with `nohup ... &`, or as a Homebrew service instead.

**Step 3 - initiate the set from one member.**

```js
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "127.0.0.1:27113", priority: 2 },
    { _id: 1, host: "127.0.0.1:27123" },
    { _id: 2, host: "127.0.0.1:27133" }
  ]
})
```

Output:

```js
{ ok: 1, '$clusterTime': {...}, operationTime: Timestamp({ t: 1797327524, i: 1 }) }
```

**Step 4 - watch the members settle.** Immediately after `rs.initiate`, every member shows as SECONDARY while the first election runs:

```js
[ '127.0.0.1:27113 SECONDARY', '127.0.0.1:27123 SECONDARY', '127.0.0.1:27133 SECONDARY' ]
```

A few seconds later:

```js
rs.status().members.map(m => m.name + " " + m.stateStr)
// 127.0.0.1:27113 PRIMARY
// 127.0.0.1:27123 SECONDARY
// 127.0.0.1:27133 SECONDARY
```

Node 27113 won because I gave it `priority: 2`.

**Step 5 - check from the point of view of a client.**

```js
db.hello()
// { setName: 'rs0', isWritablePrimary: true, primary: '127.0.0.1:27113',
//   hosts: [ '127.0.0.1:27113', '127.0.0.1:27123', '127.0.0.1:27133' ],
//   me: '127.0.0.1:27113', ... }
```

`hello` replaces the old `isMaster`. Drivers use it to discover the topology.

**Step 6 - write on the primary and read from a secondary.**

```js
db.getSiblingDB("shop").orders.insertMany(
  [{ item: "pen", qty: 1 }, { item: "book", qty: 2 }],
  { writeConcern: { w: "majority", j: true } }
)
```

Connecting directly to a secondary (27123): modern `mongosh` allows reads from it directly, and `db.hello().secondary` returns `true`. Older shells required `rs.slaveOk()` / `rs.secondaryOk()`.

---

## 5. The Oplog

The **oplog** (operations log) is a special **capped collection** named `oplog.rs` in the `local` database. It is the heart of replication.

How replication works, step by step:

1. A client writes to the primary.
2. The primary applies the write to its data **and** writes an entry to its oplog, in one atomic operation.
3. Each secondary continuously **tails** a sync source's oplog (the primary, or another secondary).
4. The secondary applies each entry **in order** to its own data and its own oplog.
5. The secondary reports its progress back through heartbeats and replication progress updates.

### Reading the oplog

```js
use local
db.oplog.rs.find({ ns: "shop.orders" }).sort({ $natural: -1 }).limit(1)
```

Real output for an insert:

```js
{
  op: 'i',
  ns: 'shop.orders',
  o: { _id: ObjectId('6b210ab9b311c71727acd07a'), x: 1 },
  ts: Timestamp({ t: 1797327545, i: 3 })
}
```

Fields:

| Field | Meaning |
|---|---|
| `ts` | Timestamp (seconds + counter), unique and ordered |
| `op` | `i` insert, `u` update, `d` delete, `c` command, `n` no-op |
| `ns` | namespace `db.collection` |
| `o` | the operation document |
| `o2` | for updates, the filter (`_id`) of the target document |

Real output after `updateOne({item:"pen"},{$set:{qty:10}})`:

```js
{
  op: 'u',
  o:  { '$v': 2, diff: { u: { qty: 10 } } },
  o2: { _id: ObjectId('6b210ab91d779efd0b95a890') }
}
```

Notice the oplog stores the **result diff** (`qty` becomes 10), not the original `$set` command. Oplog entries are **idempotent**: applying them twice gives the same result. This is what makes replication and recovery safe. Also, `$inc` is stored as the final value (`$set`), not "add 1". Multi-document `updateMany` becomes one entry per modified document. Multiple inserts in a batch may be grouped, so do not expect a perfect 1:1 match between client calls and oplog lines.

### Oplog size and the replication window

Since the oplog is capped, old entries are overwritten. The time span between its oldest and newest entry is the **replication window**.

```js
rs.printReplicationInfo()
```

```
actual oplog size       '100 MB'
configured oplog size   '100 MB'
log length start to end '21 secs (0.01 hrs)'
oplog first event time  'Tue Dec 15 2026 15:08:44 GMT+0530 (India Standard Time)'
oplog last event time   'Tue Dec 15 2026 15:09:05 GMT+0530 (India Standard Time)'
```

If a secondary is offline longer than the window, the oplog has rolled over and it cannot catch up. It then needs an **initial sync** (full copy of data from another member). So size the oplog so the window covers your longest expected outage, typically 24-72 hours.

Change the size online:

```js
db.adminCommand({ replSetResizeOplog: 1, size: 2048 })   // MB
```

By default WiredTiger sets the oplog to 5% of free disk (min 990 MB, max 50 GB). I used `--oplogSize 100` only to keep my test small.

### Replication lag

```js
rs.printSecondaryReplicationInfo()   // lag per secondary
rs.status().members.map(m => ({ name: m.name, optime: m.optimeDate }))
```

Real output (secondaries were a few seconds behind the primary right after a write burst):

```js
{ name: '127.0.0.1:27113', state: 'PRIMARY',   optimeDate: ISODate('2026-12-15T09:39:11.000Z') },
{ name: '127.0.0.1:27123', state: 'SECONDARY', optimeDate: ISODate('2026-12-15T09:39:05.000Z') },
{ name: '127.0.0.1:27133', state: 'SECONDARY', optimeDate: ISODate('2026-12-15T09:39:05.000Z') }
```

Causes of lag: slow disk or network on the secondary, heavy write load, long-running operations on the secondary, a delayed member (intentional), or a missing index on the secondary that makes applying updates slow.

### Initial sync

When you add a brand new member (or a member falls off the oplog window), it performs an **initial sync**:

1. Clone all databases and collections from a sync source.
2. Build indexes.
3. Apply the oplog entries that happened during the copy.
4. Transition to SECONDARY once caught up.

You can speed it up by seeding the new member from a filesystem snapshot or a `mongodump --oplog` of another member instead.

---

## 6. Elections and Failover

### Why elections?

If the primary becomes unreachable, the remaining members must choose a new one. Otherwise nobody can write.

### How an election works, step by step

1. A secondary does not hear a heartbeat from the primary within **`electionTimeoutMillis`** (default 10 s).
2. It becomes a **candidate**, increments the **term** number, and votes for itself.
3. It asks all other voting members for a vote (`replSetRequestVotes`).
4. A member grants its vote if the candidate's data is at least as up to date as its own, the term is valid, and it has not already voted in this term.
5. If the candidate collects votes from a **majority of voting members**, it becomes primary.
6. The new primary tells everyone via heartbeats; clients rediscover it via `hello`.

The majority is of the **configured** voting members, not of the currently alive ones:

| Voting members | Majority needed | Failures tolerated |
|---|---|---|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

That is why 2 and 4 members are no better than 1 and 3.

### The term

Every election increments the **term**. In my test the set started at term 1, then after a manual step-down became term 2, then term 3 after the next hand-over.

```js
rs.status().term   // Long('3')
```

A node that sees a higher term steps down immediately, which prevents two primaries from living side by side (split brain).

### Triggering a controlled failover: `rs.stepDown()`

```js
rs.stepDown(30, 5)   // step down for 30 s, wait up to 5 s for a secondary to catch up
```

What I observed: priority-2 node 27113 stepped down, and node 27123 became PRIMARY (term 2). The shell connection is dropped when the primary steps down, so `rs.stepDown()` in a script normally throws a network error. That is expected.

```js
[ '127.0.0.1:27113 SECONDARY', '127.0.0.1:27123 PRIMARY', '127.0.0.1:27133 SECONDARY' ]
```

During the election window (typically 1-12 s) there is **no primary** and writes fail with `NotWritablePrimary` errors. Drivers with retryable writes (the default) retry once automatically after finding the new primary.

### Failover on shutdown

I then sent `SIGTERM` (a normal `kill`) to the current primary 27123. A graceful `mongod` shutdown first **steps down and hands the primary role over** to a caught-up eligible secondary. The log shows:

```
"Starting an election due to step up request"
"Election succeeded, assuming primary role", "term": 3
```

Because 27113 has the highest priority, it was elected. After I restarted 27123 it rejoined as a SECONDARY and synced from the oplog by itself:

```js
[ '127.0.0.1:27113 PRIMARY', '127.0.0.1:27123 SECONDARY', '127.0.0.1:27133 SECONDARY' ]
```

A hard crash (`kill -9`, power loss) skips the hand-over; the secondaries then wait for the election timeout before electing.

### Priority takeover

If a higher-priority secondary is caught up while a lower-priority node is primary, the higher-priority node calls an election to take over. Use priorities to keep the primary in your preferred data center.

### Sticking points

- **No majority, no primary.** If a 3-member set loses 2 nodes, the survivor steps down to SECONDARY and the set becomes read-only (for secondary reads). Fix by restoring members or, as an emergency, `rs.reconfig(cfg, {force: true})`.
- **Network partitions.** The side with the majority elects a primary; the minority side stays secondary. This is why spreading members over 3 sites is common: 2 + 2 + 1 (the 1 can be an arbiter or a small data-bearing node).

---

## 7. Read Preference

A **read preference** tells the driver *which member to read from*. It is set on the client (connection string, driver option, or per operation). Reads default to the primary.

| Mode | Behavior |
|---|---|
| `primary` (default) | Read only from the primary. Error if no primary. |
| `primaryPreferred` | Primary if available, otherwise a secondary |
| `secondary` | Only from secondaries |
| `secondaryPreferred` | Secondary if available, otherwise the primary |
| `nearest` | Member with the lowest network latency (primary or secondary) |

### Setting it

In the connection string:

```
mongodb://127.0.0.1:27113,127.0.0.1:27123,127.0.0.1:27133/?replicaSet=rs0&readPreference=secondary
```

I connected with exactly that URI, and mongosh reported:

```js
db.getMongo().getReadPref()
// ReadPreference { mode: 'secondary', tags: undefined, hedge: undefined, maxStalenessSeconds: undefined }
```

and `db.getSiblingDB("shop").orders.countDocuments()` returned `3`.

In mongosh, per query:

```js
db.orders.find().readPref("secondaryPreferred")
db.getMongo().setReadPref("nearest")
```

### Tag sets and maxStalenessSeconds

You can label members and target reads:

```js
// Member config: tags: { dc: "mumbai", use: "analytics" }
db.orders.find().readPref("secondary", [{ use: "analytics" }])
```

`maxStalenessSeconds` (minimum 90) tells the driver to skip secondaries that lag more than N seconds:

```
...&readPreference=secondaryPreferred&maxStalenessSeconds=120
```

### When to use secondary reads

Good:

- Analytics/reporting queries you do not want on the primary.
- Geographically close reads where slightly stale data is fine (`nearest`).

Bad:

- Read-your-own-writes patterns (you may read stale data).
- Using secondaries to "scale reads" without capacity planning: when one node fails, the others must take its read load too. Also, secondaries apply all writes, so they are as busy with writes as the primary. For real read scaling, use **sharding**.

---

## 8. Write Concern, w and j

**Write concern** states how many members must confirm a write before the server tells the client "success".

```js
{ w: <number|"majority"|tag>, j: <bool>, wtimeout: <ms> }
```

### The `w` option

| Value | Meaning |
|---|---|
| `w: 0` | Fire and forget. No acknowledgement at all. |
| `w: 1` | Primary has applied the write in memory (older default). |
| `w: 2` (or N) | The primary and N-1 secondaries confirmed. |
| `w: "majority"` | A majority of voting data-bearing members confirmed. **Default since MongoDB 5.0** |
| `w: "<tag>"` | Satisfy a custom mode defined in `settings.getLastErrorModes` |

Confirm the cluster default:

```js
db.adminCommand({ getDefaultRWConcern: 1 }).defaultWriteConcern
// { w: 'majority', wtimeout: 0 }
```

### The `j` option

`j: true` means the write has been written to the **on-disk journal** of the node(s) before acknowledging. Without journaling confirmation, a crash right after the acknowledgement could lose the write on that node.

- With `w: "majority"`, MongoDB already waits for the write to be journaled on the majority (when journaling is enabled, which is the default since 6.x), so `j` adds little.
- With `w: 1`, `j: true` forces a journal flush on the primary only.

### `wtimeout`

How long to wait for the requested acknowledgement. If it expires, you get a **write concern error**, but **the write is not rolled back**. It may still be applied on the primary and replicate later. Always handle this as "unknown outcome".

Real result on my 3-node set for a write concern that cannot be met:

```js
db.getSiblingDB("shop").runCommand({
  insert: "orders", documents: [{ x: 1 }],
  writeConcern: { w: 5, wtimeout: 1000 }
}).writeConcernError
// MongoWriteConcernError: Not enough data-bearing nodes
```

Here the server fails immediately because `w: 5` is impossible with 3 members. A satisfiable `w: 3` with a slow member would instead wait until `wtimeout`.

### Specifying it

Per operation:

```js
db.orders.insertOne({ item: "pen" }, { writeConcern: { w: "majority", j: true, wtimeout: 5000 } })
```

In the URI:

```
mongodb://.../?replicaSet=rs0&w=majority&journal=true&wtimeoutMS=5000
```

Cluster-wide default:

```js
db.adminCommand({ setDefaultRWConcern: 1, defaultWriteConcern: { w: "majority" } })
```

### Which should I choose?

| Need | Use |
|---|---|
| Payments, orders, anything important | `w: "majority"` (the default) |
| High-volume logs where losing a few is fine | `w: 1` |
| Metrics, fire-and-forget | `w: 0` (rarely a good idea) |

`w: "majority"` is what protects you from **rollbacks** (next sections): a write acknowledged by a majority will survive any failover.

---

## 9. Read Concern and Causal Consistency

**Read concern** controls the *consistency and isolation* of the data a read sees.

| Level | Meaning |
|---|---|
| `local` | Returns the node's latest data; it may later be rolled back. Default for primary reads. |
| `available` | Like local, but on sharded clusters may return orphaned documents. Default for secondary reads. |
| `majority` | Returns data acknowledged by a majority; it will not be rolled back. |
| `linearizable` | Reflects all majority-acknowledged writes completed before the read started. Primary only, slowest. |
| `snapshot` | Used inside multi-document transactions, a consistent point-in-time view. |

```js
db.orders.find().readConcern("majority")
```

**Causal consistency** guarantees that within a session, reads see your own earlier writes and follow monotonic order, even across members:

```js
const s = db.getMongo().startSession({ causalConsistency: true });
const orders = s.getDatabase("shop").orders;
orders.insertOne({ item: "lamp" }, { writeConcern: { w: "majority" } });
orders.find({ item: "lamp" }).readPref("secondary").readConcern("majority");   // sees the lamp
s.endSession();
```

Recipe for "read from secondaries without surprises": use sessions with `readConcern: majority` and `writeConcern: majority`.

---

## 10. Rollbacks

A **rollback** reverts writes on a member that were never replicated to a majority before a failover.

### How it happens, step by step

1. Primary A accepts writes W1, W2, W3. Only W1 reached secondaries; W2 and W3 exist only on A (with `w: 1`, A already told the client "success").
2. A is partitioned from the others (or crashes).
3. The others elect B as the new primary, which does not have W2 and W3, and B accepts new writes W4, W5.
4. A comes back, finds its oplog diverges from B's at W1, and realises W2 and W3 are not in the history of the new primary.
5. A **rolls back**: it undoes W2 and W3 and then replays B's history.
6. MongoDB saves the rolled-back data in a **rollback directory** as BSON files:

```
<dbpath>/rollback/<db.collection>/removed.<timestamp>.bson
```

You can inspect them with `bsondump` and, if desired, manually re-apply them with `mongorestore`.

### How to avoid rollbacks

- Use **`w: "majority"`**. Majority-acknowledged writes can never be rolled back, because any newly elected primary is guaranteed to have them.
- Use `readConcern: "majority"` for reads that must not see data that might disappear.
- Keep replication lag small.
- Do not use arbiters in a way that allows a "majority" made of nodes that don't hold the data.

### Limits

Modern versions can roll back an unlimited amount of data (before 4.0 it was 300 MB / 30 minutes). If the rollback cannot proceed (for example the member's data diverges too far), the member goes into the **RECOVERING** or **ROLLBACK** state and may need a resync.

A rollback is logged:

```
"msg":"Rollback"  ... "Starting rollback due to fatal error"
```

I did not engineer a rollback in my local test: it needs a partition while accepting `w:1` writes on the old primary, which is non-trivial locally. The graceful shutdown I tested hands the role over after the secondaries have caught up, so it produces no rollback.

---

## 11. Hidden and Delayed Members

### Hidden members

A **hidden** member:

- Has `priority: 0` (must), so it can never become primary.
- Is **invisible** to clients: it does not appear in `hello().hosts`, so drivers never route reads to it.
- Still replicates data and can vote (unless `votes: 0`).
- Perfect for reporting queries, long backups, or heavy analytics that should not disturb application traffic.

### Delayed members

A **delayed** member applies oplog entries after a fixed time delay, set with `secondaryDelaySecs` (before 5.0 called `slaveDelay`).

- A mistake (a bad `deleteMany`, a dropped collection) on the primary becomes visible on the delayed node only after N seconds/hours, which gives you a window to copy the data back.
- Must be `priority: 0` and should be `hidden: true`.
- The oplog window must be longer than the delay, otherwise the delayed node will fall off the oplog.
- Delayed members are not a replacement for backups.

### What I ran

I turned node 27133 into a hidden, one-hour delayed member:

```js
cfg = rs.conf();
cfg.members[2].priority = 0;
cfg.members[2].hidden = true;
cfg.members[2].secondaryDelaySecs = 3600;
rs.reconfig(cfg)    // returns ok: 1
```

Result:

```js
rs.conf().members.map(m => ({ host: m.host, priority: m.priority, hidden: m.hidden,
                              secondaryDelaySecs: m.secondaryDelaySecs, votes: m.votes }))
[
  { host: '127.0.0.1:27113', priority: 2, hidden: false, secondaryDelaySecs: Long('0'),    votes: 1 },
  { host: '127.0.0.1:27123', priority: 1, hidden: false, secondaryDelaySecs: Long('0'),    votes: 1 },
  { host: '127.0.0.1:27133', priority: 0, hidden: true,  secondaryDelaySecs: Long('3600'), votes: 1 }
]
```

Clients now see only two hosts, even though the set still has three voting members:

```js
db.hello().hosts
// [ '127.0.0.1:27113', '127.0.0.1:27123' ]
```

Note the hidden node keeps `votes: 1`, so the set still tolerates one failure.

Trap: a delayed member still counts toward the majority, but it acknowledges writes only after its delay. With only 3 members, a `w: "majority"` write needs 2 acknowledgements, so in practice both non-delayed members must be alive, otherwise the write waits for the delayed node. For this reason, delayed members are best used in sets of 5 or more members, or given `votes: 0` (which requires `priority: 0`, already true here) so they do not take part in the majority calculation.

---

## 12. Priority, Votes and Tags

### priority

- Range 0 to 1000, default 1.
- Higher priority nodes are preferred as primary (via priority takeover).
- `priority: 0` makes a member **never** eligible for primary.

### votes

- Each member has 0 or 1 vote. Maximum 7 voting members.
- A non-voting member (`votes: 0`) must also have `priority: 0`.
- Use `votes: 0` for the 8th+ member in large sets.

### tags

Free-form labels on members. Used for:

- Read preference tag sets (route analytics to a certain node).
- Custom write concern modes: require acknowledgement from two different data centers.

```js
cfg.members[0].tags = { dc: "mumbai" };
cfg.members[1].tags = { dc: "delhi" };
cfg.members[2].tags = { dc: "chennai" };
cfg.settings.getLastErrorModes = { multiDC: { dc: 2 } };
rs.reconfig(cfg);

db.orders.insertOne({ a: 1 }, { writeConcern: { w: "multiDC" } });   // two distinct dc values must acknowledge
```

### Reconfiguration rules

- Run `rs.reconfig(cfg)` against the **primary**.
- Since 4.4, only **one voting member can be added or removed at a time** (use `rs.add()`/`rs.remove()` or change votes one at a time).
- Always modify the config you fetched with `rs.conf()` (it carries the version number) and then call `rs.reconfig(cfg)`.
- `{ force: true }` is for disaster recovery only (when there is no primary). It can cause rollbacks.

---

## 13. The rs Commands

| Command | Purpose |
|---|---|
| `rs.initiate(cfg)` | Create the replica set (run once, on one node) |
| `rs.status()` | State of every member: stateStr, health, optime, uptime, syncSource |
| `rs.conf()` / `rs.config()` | Current configuration document |
| `rs.reconfig(cfg)` | Apply a modified config |
| `rs.add("host:port")` | Add a member (also accepts a config document) |
| `rs.addArb("host:port")` | Add an arbiter |
| `rs.remove("host:port")` | Remove a member |
| `rs.stepDown(secs, catchUpSecs)` | Primary steps down and cannot be re-elected for `secs` |
| `rs.freeze(secs)` | A secondary refuses to become primary for `secs` (0 unfreezes) |
| `rs.syncFrom("host:port")` | Change the sync source of this member temporarily |
| `rs.printReplicationInfo()` | Oplog size and window (on this member) |
| `rs.printSecondaryReplicationInfo()` | How far behind each secondary is |
| `rs.hello()` / `db.hello()` | Topology as seen by this node |
| `rs.isMaster()` | Legacy name for `hello` |

### Reading `rs.status()`

Most useful fields:

```js
rs.status().members.map(m => ({
  name: m.name,
  state: m.stateStr,      // PRIMARY, SECONDARY, ARBITER, RECOVERING, STARTUP2, ROLLBACK, DOWN ...
  health: m.health,       // 1 = up, 0 = down
  optimeDate: m.optimeDate,
  syncSourceHost: m.syncSourceHost,
  pingMs: m.pingMs
}))
```

Real output from my set (health and state):

```js
[
  { name: '127.0.0.1:27113', state: 'PRIMARY',   health: 1 },
  { name: '127.0.0.1:27123', state: 'SECONDARY', health: 1 },
  { name: '127.0.0.1:27133', state: 'SECONDARY', health: 1 }
]
```

### Member states you will meet

| State | Meaning |
|---|---|
| STARTUP / STARTUP2 | Starting, or doing initial sync |
| PRIMARY | Accepts writes |
| SECONDARY | Replicating |
| RECOVERING | Not ready (catching up after rollback / maintenance); not electable |
| ARBITER | Voting only |
| DOWN | Unreachable from this member's point of view |
| ROLLBACK | Rolling back |
| REMOVED | Removed from the config |

### Typical operations, step by step

**Add a new member**

1. Start `mongod --replSet rs0 --port 27143 --dbpath r4`.
2. On the primary: `rs.add("host4:27143")`.
3. Watch `STARTUP2` then `SECONDARY` in `rs.status()`.

**Maintenance on a secondary**

1. Shut it down (`db.shutdownServer()`).
2. Do the work (patch, disk upgrade).
3. Restart with the same `--replSet`; it catches up by oplog (if the downtime < oplog window).

**Maintenance on the primary**

1. `rs.stepDown(120)` and let a secondary take over.
2. Do the maintenance on the old primary as in the secondary case.

**Rolling upgrade**: upgrade secondaries one at a time, then step down the primary and upgrade it, then raise `featureCompatibilityVersion`.

---

## 14. Connection Strings and Drivers

### Standard format

```
mongodb://[user:pass@]host1:port1,host2:port2,host3:port3/[database][?options]
```

For a replica set always:

1. List **several members** (a seed list), not just one.
2. Add `replicaSet=<name>`. Without it, the driver treats the single server as standalone/direct.

```
mongodb://127.0.0.1:27113,127.0.0.1:27123,127.0.0.1:27133/shop?replicaSet=rs0
```

The driver connects to any seed, calls `hello`, and learns the full member list (excluding hidden nodes). It then monitors every member continuously and reroutes after a failover. **You never need to change the connection string when the primary changes.**

### SRV format (used by Atlas)

```
mongodb+srv://user:pass@cluster0.abcde.mongodb.net/shop?retryWrites=true&w=majority
```

- A DNS `SRV` record provides the host list and ports.
- A DNS `TXT` record provides options like `replicaSet` and `authSource`.
- TLS is turned on automatically.

### Common options

| Option | Meaning |
|---|---|
| `replicaSet=rs0` | Name of the set |
| `readPreference=secondaryPreferred` | Read routing |
| `readPreferenceTags=use:analytics` | Tag set |
| `maxStalenessSeconds=120` | Skip stale secondaries |
| `w=majority` | Write concern |
| `journal=true` | Same as `j: true` |
| `wtimeoutMS=5000` | Write concern timeout |
| `retryWrites=true` | Retry a failed write once (default) |
| `retryReads=true` | Retry a failed read once (default) |
| `readConcernLevel=majority` | Read concern |
| `serverSelectionTimeoutMS=30000` | How long to wait for a suitable server |
| `connectTimeoutMS` | Initial connection timeout |
| `directConnection=true` | Talk to this one node only (ignore the set) |
| `authSource=admin` | Database that holds the user |
| `appName=orders-api` | Appears in logs and `currentOp`, useful for tracing |

### What happens in your app during a failover

1. The primary dies. In-flight operations fail with a network error.
2. The driver's monitor marks the node unknown.
3. For `retryWrites=true` writes, the driver waits for server selection and retries once.
4. After the new primary is elected (a few seconds) the app continues without restart.
5. If no primary is found within `serverSelectionTimeoutMS`, the call throws `MongoServerSelectionError`.

### Node.js example

```js
const { MongoClient } = require("mongodb");

const uri = "mongodb://127.0.0.1:27113,127.0.0.1:27123,127.0.0.1:27133/?replicaSet=rs0";
const client = new MongoClient(uri, {
  readPreference: "secondaryPreferred",
  writeConcern: { w: "majority" },
  retryWrites: true,
  serverSelectionTimeoutMS: 15000
});

await client.connect();
await client.db("shop").collection("orders").insertOne({ item: "mug" });
```

### Why `localhost` and replica sets can be a trap

The hostnames in `rs.conf()` are what the driver connects to after discovery. If the set was initiated with `localhost` or an internal hostname that remote clients cannot resolve, clients will connect to the seed and then fail to reach the discovered members. Always use resolvable, stable DNS names in the config.

---

## 15. Common Problems and Best Practices

### Problems and fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| `NotWritablePrimary` | No primary or you are on a secondary | Use the replica set URI; wait for election |
| `MongoServerSelectionError` | No eligible member, wrong `replicaSet`, firewall | Check `rs.status()`, network and URI |
| Set stuck without primary | Majority lost | Bring nodes back; emergency force reconfig |
| Secondary in RECOVERING / too stale | Fell off the oplog | Resync (delete dbpath and restart, or restore from snapshot) |
| `w: majority` writes timing out | A voting node down / arbiter-only majority | Restore a data node; avoid PSA |
| Lag keeps growing | Slow disk, unindexed updates on secondary, big batch jobs | Faster storage, indexes, throttle writes |
| `rs.initiate()` says "already initialized" | Existing config on disk | Use `rs.status()`; to redo, wipe dbpath |
| Hostnames not resolvable by clients | Config uses `localhost` | `rs.reconfig` with real DNS names |

### Best practices checklist

- At least 3 data-bearing voting members, on separate hosts (and ideally separate racks/availability zones).
- Odd number of votes. Avoid arbiters in production.
- Keep the same hardware on all members that can become primary.
- Use `w: "majority"` and `retryWrites=true`.
- Size the oplog for your longest outage.
- Monitor replication lag, member health and election count.
- Enable authentication and use a **keyFile** or x509 for internal member authentication (see the security note).
- Never rely on replication as a backup; take backups from a hidden or secondary node.
- Test failover regularly (`rs.stepDown()`) before you need it.
- Use DNS names, not IPs, in the config.

---

## Quick Cheat Sheet

```js
// Create
rs.initiate({ _id: "rs0", members: [
  { _id: 0, host: "h1:27017", priority: 2 },
  { _id: 1, host: "h2:27017" },
  { _id: 2, host: "h3:27017" } ] })

// Inspect
rs.status()                      // members, states, health
rs.conf()                        // config document
db.hello()                       // topology as clients see it
rs.printReplicationInfo()        // oplog size + window
rs.printSecondaryReplicationInfo() // lag

// Change
rs.add("h4:27017")               // add data member
rs.addArb("h5:27017")            // add arbiter
rs.remove("h4:27017")
cfg = rs.conf(); cfg.members[2].hidden = true; cfg.members[2].priority = 0; rs.reconfig(cfg)
cfg.members[2].secondaryDelaySecs = 3600         // delayed member

// Failover
rs.stepDown(60)                  // primary steps down for 60 s
rs.freeze(120)                   // this secondary won't stand for election

// Oplog
use local; db.oplog.rs.find().sort({ $natural: -1 }).limit(1)
db.adminCommand({ replSetResizeOplog: 1, size: 2048 })
```

| Concept | One-liner |
|---|---|
| Replica set | Group of `mongod` processes with the same data |
| Primary | The only writable member |
| Secondary | Replicates from the oplog |
| Arbiter | Votes, holds no data |
| Oplog | Capped collection `local.oplog.rs`, idempotent entries |
| Election | Majority of voting members picks a new primary; term increases |
| Majority of 3 | 2 |
| `w: "majority"` | Acknowledged by most members, survives failover, default since 5.0 |
| `j: true` | Journaled to disk before acknowledgement |
| Read preference | primary, primaryPreferred, secondary, secondaryPreferred, nearest |
| Hidden | priority 0, invisible to clients |
| Delayed | `secondaryDelaySecs`, protects from human error |
| Rollback | Un-replicated writes of an old primary are reverted and saved to BSON |
| URI | List several seeds plus `replicaSet=name` |

---

## Practice Questions

**1. Why is a 2-member replica set (without an arbiter) not fault tolerant?**

<details>
<summary>Answer</summary>

A majority of 2 voting members is 2. If either one fails, the survivor cannot reach a majority, so it steps down to secondary and the set has no primary. Two data nodes give you redundancy of data, but not automatic failover. Use 3 members.

</details>

**2. What is the oplog and why are oplog entries idempotent?**

<details>
<summary>Answer</summary>

The oplog is the capped collection `local.oplog.rs` in which the primary records every data change. Secondaries tail it and replay it. Entries store results (for example `$set: {qty: 10}` instead of `$inc`), so applying the same entry multiple times produces the same state. That makes replay, initial sync and crash recovery safe.

</details>

**3. A secondary was down for 3 days and the oplog window is 20 hours. What will happen when it starts?**

<details>
<summary>Answer</summary>

It is too stale: the oldest entry on the sync source is newer than the secondary's last applied entry, so it cannot catch up through the oplog. It ends up in RECOVERING and needs an initial sync (empty dbpath and restart, or restore from a recent snapshot). To prevent this, size the oplog for the longest outage you expect with `replSetResizeOplog`.

</details>

**4. Describe what happens during an election, step by step.**

<details>
<summary>Answer</summary>

1) A secondary misses the primary's heartbeats for `electionTimeoutMillis` (10 s default). 2) It becomes a candidate, increments the term, votes for itself. 3) It requests votes from the other voting members. 4) Members vote yes if the candidate's oplog is at least as fresh as theirs and they have not voted in this term. 5) With a majority of votes the candidate becomes primary. 6) Others discover it by heartbeats; drivers find it via `hello` and retry writes.

</details>

**5. What is the difference between `w: 1`, `w: "majority"` and `j: true`?**

<details>
<summary>Answer</summary>

`w: 1` acknowledges after only the primary applied the write. `w: "majority"` waits until a majority of voting data-bearing members have it (so a failover cannot roll it back), and it is the default since 5.0. `j: true` additionally requires that the write has been flushed to the on-disk journal on the node(s) acknowledging it, so it survives a crash of that node.

</details>

**6. Your application needs to read its own writes but you set `readPreference=secondary`. What can go wrong and what are the options?**

<details>
<summary>Answer</summary>

Secondaries lag, so a read right after a write may return stale or no data. Options: read from the primary; or use causally consistent sessions with `writeConcern: majority` and `readConcern: majority`, which make reads wait until the secondary has caught up to the session's last write.

</details>

**7. How does a hidden member differ from a delayed member, and can one be both?**

<details>
<summary>Answer</summary>

A hidden member is simply invisible to client routing (priority 0, not in `hello().hosts`); it replicates in real time and is used for reporting/backups. A delayed member applies the oplog `secondaryDelaySecs` seconds late to offer a rollback window against human mistakes. A member can be both and delayed members should be hidden and priority 0. This was done in the lab: priority 0, hidden true, secondaryDelaySecs 3600.

</details>

**8. When does a rollback occur and how do you make sure your important writes never get rolled back?**

<details>
<summary>Answer</summary>

When a primary accepted writes that were not replicated to a majority before it lost the primary role; after rejoining, it reverts those writes (saved as BSON under `rollback/`) to match the new primary's history. Use `w: "majority"`: such writes are guaranteed to be on any newly elected primary and therefore can never be rolled back. Reads that must not see rollbackable data use `readConcern: "majority"`.

</details>

**9. Why should a replica set connection string list multiple hosts and `replicaSet=name`?**

<details>
<summary>Answer</summary>

The host list is a seed list so the driver can still find the set if one seed is down. `replicaSet=name` tells the driver to run in replica set discovery mode: it calls `hello`, learns all members, tracks the current primary and automatically reroutes on a failover. Without it, the driver may treat the host as a standalone/direct connection and fail when that host is not the primary.

</details>

**10. In a PSA (primary, secondary, arbiter) set, the secondary goes down. What breaks?**

<details>
<summary>Answer</summary>

Elections still work (primary plus arbiter are 2 of 3 votes), and the primary stays primary. But only one data-bearing member is left, so a `w: "majority"` write (needs 2 data-bearing acknowledgements out of a data majority of 2) cannot be acknowledged and times out, the majority commit point cannot advance (which can bloat cache), and there is no redundancy. That is why a 3-data-node PSS set is recommended.

</details>
