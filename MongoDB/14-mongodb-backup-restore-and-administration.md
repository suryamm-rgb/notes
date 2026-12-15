# MongoDB Backup, Restore and Administration

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Backups and What Types Exist](#1-why-backups-and-what-types-exist)
2. [mongodump and mongorestore](#2-mongodump-and-mongorestore)
3. [Restoring Data in Practice](#3-restoring-data-in-practice)
4. [mongoexport and mongoimport](#4-mongoexport-and-mongoimport)
5. [Filesystem Snapshots](#5-filesystem-snapshots)
6. [Atlas Backups and Point-in-Time Recovery](#6-atlas-backups-and-point-in-time-recovery)
7. [Point-in-Time Recovery for Self-Managed Deployments](#7-point-in-time-recovery-for-self-managed-deployments)
8. [Backing Up Replica Sets and Sharded Clusters](#8-backing-up-replica-sets-and-sharded-clusters)
9. [The Configuration File mongod.conf](#9-the-configuration-file-mongodconf)
10. [Logs and Log Rotation](#10-logs-and-log-rotation)
11. [mongostat and mongotop](#11-mongostat-and-mongotop)
12. [Database and Collection Statistics](#12-database-and-collection-statistics)
13. [User Management and Maintenance Tasks](#13-user-management-and-maintenance-tasks)
14. [compact and Storage Reclamation](#14-compact-and-storage-reclamation)
15. [Upgrades](#15-upgrades)
16. [Routine Administration Checklist](#16-routine-administration-checklist)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

> Outputs were produced with MongoDB Database Tools and mongosh against MongoDB 8.3.4 on a laptop. The test collection `perf.users` held 100,000 documents (about 8.4 MB of data).

---

## 1. Why Backups and What Types Exist

**A replica set is not a backup.** Replication copies mistakes too: a wrong `deleteMany`, a dropped collection or ransomware is replicated to all members within milliseconds. A backup is an **independent, point-in-time copy**, stored somewhere else, that you have **tested restoring**.

### Two numbers define your plan

| Term | Question | Example |
|---|---|---|
| **RPO** (Recovery Point Objective) | How much data can we afford to lose? | 5 minutes |
| **RTO** (Recovery Time Objective) | How long can we be down? | 1 hour |

### Backup methods compared

| Method | What it copies | Speed on big data | Consistent? | Point-in-time? | Typical use |
|---|---|---|---|---|---|
| `mongodump` / `mongorestore` | Logical: BSON documents + index definitions | Slow for large DBs (reads everything, rebuilds indexes on restore) | With `--oplog` on replica sets | With `--oplog` / `--oplogReplay` | Small and medium DBs, migrations, partial restores |
| `mongoexport` / `mongoimport` | JSON / CSV documents | Slow | No | No | Data exchange, small extracts. **Not** a backup tool |
| **Filesystem / volume snapshots** | The raw data files | Very fast | Yes with journaling on the same volume (or `fsyncLock`) | With oplog archive | Large deployments |
| **Cloud snapshots / Atlas backups** | Volume snapshots managed for you | Fast | Yes | Yes (continuous cloud backup) | Atlas and cloud VMs |
| Ops Manager / Cloud Manager / Percona Backup for MongoDB | Snapshots + continuous oplog | Fast | Yes, incl. sharded clusters | Yes | Self-managed enterprise |
| Delayed secondary | A live lagging copy | n/a | n/a | Short window | Fast fix for human error, not a backup |

### The 3-2-1 rule

Keep **3** copies of the data, on **2** different media, with **1** off-site (or in another region/account). Encrypt backups, restrict who can delete them, and **test restores regularly**. An untested backup is a hope, not a backup.

---

## 2. mongodump and mongorestore

`mongodump` reads data from a running `mongod` and writes it as **BSON files** plus **metadata** (index definitions). `mongorestore` reads them back.

### Check your tools

```bash
mongodump --version
mongorestore --version
```

Located in `/opt/homebrew/bin` on my Mac (installed with `brew install mongodb-database-tools`).

### Basic dump of one database

```bash
mongodump --port 27100 --db perf --out bk/dump1
```

Real output (shortened):

```
writing `perf.users` to `bk/dump1/perf/users.bson`
done dumping `perf.users` (100000 documents)
```

The directory:

```
bk/dump1/perf/
  prelude.json           (dump format info)
  users.bson             8,768,890 bytes  - the documents
  users.metadata.json    467 bytes        - collection options and indexes
```

`users.metadata.json` stores index definitions so `mongorestore` can rebuild them. The BSON file itself contains no indexes, only documents. Each index is **rebuilt** on restore, which is the slow part for large collections.

### Compressed archive in one file

```bash
mongodump --port 27100 --db perf --collection users --gzip --archive=bk/perf.gz
```

```
writing `perf.users` to "archive `bk/perf.gz`"
done dumping `perf.users` (100000 documents)
```

Size: **1.1 MB** compressed versus 8.8 MB raw. An archive can also be streamed:

```bash
mongodump --uri="mongodb://host/db" --archive --gzip | ssh backup-host 'cat > /backups/db-$(date +%F).gz'
mongodump --uri="mongodb://source/db" --archive | mongorestore --uri="mongodb://target" --archive     # copy DB live
```

### Important options of mongodump

| Option | Meaning |
|---|---|
| `--uri` / `--host --port` | Where to connect |
| `-u -p --authenticationDatabase` | Credentials |
| `--db`, `--collection` | Limit the scope |
| `--excludeCollection`, `--excludeCollectionsWithPrefix` | Skip collections |
| `--query '{...}'` | Filter documents (needs `--collection`; extended JSON) |
| `--out` / `--archive` | Directory or single archive file |
| `--gzip` | Compress the output |
| `--oplog` | Also capture the oplog during the dump (consistent point-in-time; replica sets, all databases only) |
| `--readPreference secondary` | Dump from a secondary to spare the primary |
| `--numParallelCollections` | Dump N collections in parallel (default 4) |
| `--forceTableScan` | Scan with natural order instead of `_id` index |
| `--dumpDbUsersAndRoles` | Include users and roles of the database |

### Consistent dump of a replica set: `--oplog`

Without `--oplog`, a dump taken while writes occur mixes different moments of time. With it, `mongodump` records the oplog entries generated *during* the dump, and `mongorestore --oplogReplay` replays them, so the result equals one single point in time (the end of the dump).

```bash
mongodump --port 27113 --oplog --out bk/rsdump
```

```
done dumping `shop.orders` (3 documents)
writing captured oplog to
        dumped 1 oplog entry
```

```
bk/rsdump/
  admin/ ...
  shop/ ...
  oplog.bson          <- the captured oplog
  prelude.json
```

`--oplog` cannot be combined with `--db` (it applies to the whole instance) and requires a replica set (the oplog must exist).

### Dumping with authentication

```bash
mongodump --uri="mongodb://backup_user:****@host:27017/?authSource=admin&replicaSet=rs0" --gzip --archive=full.gz
```

Give the user the `backup` role. Prefer `--uri` with the password prompted or read from a secret rather than on the command line (visible in `ps`).

### Impact on the server

`mongodump` reads **all data through the normal query path**: it pollutes the WiredTiger cache with cold data and can slow the application. Mitigate by running it on a secondary or hidden member, off-peak, with `--numParallelCollections 1` or 2.

---

## 3. Restoring Data in Practice

### Restore a whole dump into a (possibly different) server

```bash
mongorestore --port 27100 bk/dump1
```

### Restore under a different name (rename on the fly)

Real run: restore `perf.*` into `perfcopy.*` from the directory dump.

```bash
mongorestore --port 27100 --nsFrom 'perf.*' --nsTo 'perfcopy.*' bk/dump1
```

```
... index: &idx.IndexDocument{Options:bson.M{"name":"age_1_city_1", "v":2}, Key:bson.D{...
100000 document(s) restored successfully. 0 document(s) failed to restore.
```

I then counted the new database:

```js
db.getSiblingDB("perfcopy").users.countDocuments()    // 100000
```

The indexes were recreated automatically (the log lines show the index definitions being replayed).

### Disaster scenario: someone deleted data

```js
db.getSiblingDB("perf").users.deleteMany({ age: 30 })
db.getSiblingDB("perf").users.countDocuments()          // 98333   (1,667 documents lost)
```

Restore from the compressed archive, replacing the collection:

```bash
mongorestore --port 27100 --drop --gzip --archive=bk/perf.gz
```

```
100000 document(s) restored successfully. 0 document(s) failed to restore.
```

```js
db.getSiblingDB("perf").users.countDocuments()          // 100000   back to normal
```

`--drop` drops each collection **before** restoring it. Without `--drop`, `mongorestore` inserts documents and **skips** documents whose `_id` already exists (it reports duplicate key errors, it does not overwrite). So a restore without `--drop` over existing data only fills the gaps.

### Restoring only part of the data

```bash
mongorestore --nsInclude 'perf.users' dump/                    # one collection
mongorestore --nsInclude 'shop.*' --nsExclude 'shop.logs' dump/
mongorestore --db newname --collection users dump/perf/users.bson     # single BSON file into a new namespace
```

### Useful mongorestore options

| Option | Meaning |
|---|---|
| `--drop` | Drop collections before restoring |
| `--nsInclude` / `--nsExclude` | Choose namespaces (wildcards allowed) |
| `--nsFrom` / `--nsTo` | Rename namespaces |
| `--gzip`, `--archive=file` | For compressed or archive dumps |
| `--oplogReplay` | Replay `oplog.bson` after the data (point-in-time restore) |
| `--oplogLimit <ts>` | Stop replay at this timestamp |
| `--noIndexRestore` | Do not recreate indexes (then build them later) |
| `--numInsertionWorkersPerCollection` | Parallel inserts, speeds up large restores |
| `--maintainInsertionOrder` | Insert in file order (slower, default is parallel) |
| `--stopOnError` | Stop at the first error |
| `--restoreDbUsersAndRoles` | Restore users and roles |
| `--writeConcern '{w:"majority"}'` | Write concern for the restore |
| `--bypassDocumentValidation` | Skip schema validation on insert |

### Restore checklist

1. Restore to a **scratch server first** and validate counts and sample queries.
2. Stop the application writes (or restore into a new database name and then switch).
3. Use `--drop` only when you mean to replace.
4. Check index builds finished and run `db.collection.validate()`.
5. For a replica set: restore on the primary; secondaries replicate the data automatically.
6. Document the exact commands and rehearse the whole procedure.

---

## 4. mongoexport and mongoimport

These tools use **JSON, extended JSON or CSV** instead of BSON. They are meant for **moving data in human-readable form**: spreadsheets, other systems, small seed files. They are not a good backup: BSON types can be lost or approximated (although extended JSON keeps most), indexes are not exported, and large exports are slow.

### Export to JSON (one document per line)

```bash
mongoexport --port 27100 -d perf -c users --query '{"age":30,"city":"Mumbai"}' --limit 2 --fields name,age --type=json
```

Real output:

```
{"_id":12,"name":"user12","age":30}
{"_id":72,"name":"user72","age":30}
```

`_id` is included unless you exclude it (not possible with `--fields`; filter it later).

### Export to CSV

```bash
mongoexport --port 27100 -d perf -c users --type=csv --fields name,age,city --limit 3
```

```
name,age,city
user0,18,Pune
user1,19,Delhi
user2,20,Mumbai
```

`--type=csv` requires `--fields` (or `--fieldFile`) because CSV needs a fixed set of columns. Add `--noHeaderLine` to omit the header.

### Export to a file and import it into another collection

```bash
mongoexport --port 27100 -d perf -c users --limit 2 -o bk/u.json
mongoimport --port 27100 -d restore -c users_copy --file bk/u.json
```

```
2 document(s) imported successfully. 0 document(s) failed to import.
```

### Import options

| Option | Meaning |
|---|---|
| `--type` (json, csv or tsv) | Input format (default JSON) |
| `--headerline` | First CSV line holds the field names |
| `--fields` / `--fieldFile` | Field names for CSV without a header |
| `--columnsHaveTypes` | Use `name.string(),age.int32()` style typed headers |
| `--mode` (insert, upsert, merge or delete) | What to do with existing `_id`s |
| `--upsertFields a,b` | Match fields for upsert / merge |
| `--drop` | Drop the collection first |
| `--jsonArray` | File is one JSON array instead of one document per line |
| `--ignoreBlanks` | Skip empty CSV fields |
| `--stopOnError` | Stop at the first failure |
| `--numInsertionWorkers` | Parallelism |

Example CSV import with types:

```bash
mongoimport -d shop -c products --type csv --headerline --columnsHaveTypes \
  --file products.csv     # header: sku.string(),price.double(),stock.int32()
```

### mongoexport vs mongodump

| | mongodump | mongoexport |
|---|---|---|
| Format | BSON (exact types) | JSON/CSV (extended JSON, lossy for CSV) |
| Indexes | Saved in metadata | Not saved |
| Speed | Faster | Slower |
| Human readable | No (`bsondump` to read) | Yes |
| Purpose | Backup and restore | Data exchange |

`bsondump` converts BSON to JSON for inspection:

```bash
bsondump bk/dump1/perf/users.bson | head -2
```

---

## 5. Filesystem Snapshots

Copying the raw data files (the `dbPath` directory) is the **fastest** backup and restore method for large databases, because there is no logical reading and no index rebuild: you just get the files back.

### Why you cannot just `cp` the files of a running server

The files change while you copy them, so the copy would be an inconsistent mix of different times.

### Consistent approaches

**Option A: a snapshot with journaling on the same volume (best)**

With WiredTiger and journaling enabled (the default), a **volume snapshot** taken atomically (LVM snapshot, EBS snapshot, ZFS, Azure disk snapshot, GCP persistent disk snapshot) is crash-consistent: when restored, MongoDB runs recovery with the journal as after a power failure. Requirement: the data files **and the journal** are on the **same volume** (or a snapshot of multiple volumes taken atomically).

```bash
# LVM example
lvcreate --size 1G --snapshot --name mdb-snap /dev/vg0/mongodb
mount /dev/vg0/mdb-snap /mnt/snap
tar czf /backups/mongo-$(date +%F).tgz -C /mnt/snap .
umount /mnt/snap && lvremove -f /dev/vg0/mdb-snap
```

**Option B: `fsyncLock` + file copy (when snapshots are not atomic)**

```js
db.fsyncLock()      // flushes everything to disk and blocks all writes
```

```bash
cp -a /var/lib/mongodb /backups/mongo-$(date +%F)     # or rsync
```

```js
db.fsyncUnlock()    // writes resume
```

During the lock, **writes wait** (reads still work). Take this from a secondary/hidden member so the application is not affected. Always make sure `fsyncUnlock()` runs (use try/finally in scripts; remember that the lock counts, call it as many times as you locked).

**Option C: stop the `mongod`** on a secondary, copy the files, start it again (it catches up from the oplog). Make sure the oplog window is long enough to cover the downtime.

### Restoring a snapshot

1. Stop `mongod` on the target.
2. Replace the contents of `dbPath` with the snapshot files (including `journal`).
3. Start `mongod` (same version or newer minor, same storage engine configuration).
4. For a replica set member: it will catch up from others, or if all members are restored, use the procedure in the docs to re-initialize the replica set configuration (`rs.initiate` with the restored data and the right members, or remove `local` database and reconfigure when changing hostnames).

### Pros and cons

| Pros | Cons |
|---|---|
| Very fast backup and restore | Whole deployment (no per-collection restore without extra steps) |
| Includes indexes (no rebuild) | Tied to MongoDB version and storage engine |
| Minimal load on the server | Needs coordination for sharded clusters |
| Works with cloud snapshot features | Raw files are bigger than a gzipped logical dump |

---

## 6. Atlas Backups and Point-in-Time Recovery

On **MongoDB Atlas** (the managed service) backups are built in:

| Feature | What it is |
|---|---|
| **Cloud Backup** | Snapshots through the cloud provider's snapshot features (AWS, Azure, GCP). Scheduled (hourly/daily/weekly/monthly) with retention policies |
| **Continuous Cloud Backup (point-in-time recovery)** | Snapshots + continuous oplog capture, allows restoring to **any second** within a window (up to 7 days, configurable) |
| **Cross-region copy** | Copy snapshots to another region for DR |
| **Queryable backups** | Mount a snapshot and query it (dedicated clusters, legacy) |
| **Restore options** | To the same cluster, a new cluster, another project, or download the data files |
| **Online Archive** | Move cold data to cheap object storage but keep it queryable |

How to restore (UI steps in outline):

1. Atlas console -> your cluster -> **Backup** tab.
2. Pick a **snapshot**, or choose **Point in Time** and enter a timestamp (or oplog timestamp).
3. Choose the target: new cluster is the **safest** (compare data, then switch the app or copy back documents).
4. Wait for the restore; update the connection string if you restored to a new cluster.

Atlas CLI example:

```bash
atlas backups snapshots list myCluster --projectId <id>
atlas backups restores start pointInTime --clusterName myCluster \
      --targetClusterName myCluster-restored --pointInTimeUTCMillis 1797327600000
```

(The `atlascli` entries you may notice in `mongotop` output are the Atlas CLI's local deployment helper database.)

Free and shared tiers (M0, M2, M5) do **not** have Cloud Backup; use `mongodump` for those.

Costs and tips: snapshots are incremental; storage is billed; test restores into a scratch cluster quarterly; protect against account-level deletion by copying snapshots cross-region and limiting who can delete backups.

---

## 7. Point-in-Time Recovery for Self-Managed Deployments

**Scenario:** at 14:03 someone dropped a collection. Last night's backup is 14 hours old. You want the state at 14:02:59.

### Approach with `mongodump --oplog` plus `--oplogReplay`

1. A base backup taken with `mongodump --oplog` has `oplog.bson` covering the time until the dump finished.
2. Additionally you periodically archive the oplog (for example every 5 minutes: dump `local.oplog.rs` for new entries).
3. To restore to a given time T:

```bash
mongorestore --oplogReplay --oplogLimit "1797327781:1" dump/
```

`--oplogLimit` takes a BSON timestamp `<seconds since epoch>:<increment>`; entries at or after that timestamp are **not** applied. Find the timestamp of the offending command (the `drop`) in the oplog:

```js
use local
db.oplog.rs.find({ op: "c", "o.drop": "orders" }).sort({ ts: -1 }).limit(1)
// ts: Timestamp({ t: 1797327782, i: 1 })     <- restore up to just before this
```

### Approach with snapshots + oplog archive

1. Restore the latest snapshot to a temporary server (standalone, same version).
2. Replay archived oplog slices up to just before the incident (`mongorestore --oplogReplay` with a directory that contains an `oplog.bson` of the slice).
3. Extract the lost data (`mongodump` of that collection) and `mongorestore` it into production, or switch to the recovered server.

Tools that automate this: **Percona Backup for MongoDB (PBM)**, **MongoDB Ops Manager**, **Atlas Continuous Cloud Backup**.

Alternative quick fix for small mistakes: a **delayed hidden secondary** (see the replication note) still has the data for the length of its delay. Stop its replication (`rs.freeze`, or stop it and start it standalone), query the data, and copy it back.

---

## 8. Backing Up Replica Sets and Sharded Clusters

### Replica set

- Back up from a **secondary** (or a hidden member) so the primary stays free.
- For snapshots, lock or snapshot a single member (it is a complete copy).
- Ensure the oplog window is longer than the backup duration.

### Sharded cluster

Each shard and the **config server replica set** hold part of the state; the cluster metadata and chunk locations must match the data.

Safe procedure for self-managed clusters:

1. **Stop the balancer** (`sh.stopBalancer()`) and wait for running migrations to finish (`sh.isBalancerRunning()` returns false).
2. Back up the config servers and **each shard** (snapshot of one member each) at about the same time, or use a coordinated tool.
3. Restart the balancer (`sh.startBalancer()`).

For a truly consistent cluster-wide point in time use Ops Manager / Cloud Manager / Atlas / PBM: plain `mongodump` through `mongos` is not guaranteed to be consistent across shards while writes are happening.

---

## 9. The Configuration File mongod.conf

`mongod` reads settings from the command line **or** from a YAML config file passed with `--config` / `-f`. Use the config file in production: it is documented, versionable and the same for restarts.

```bash
mongod --config /etc/mongod.conf
```

### The Homebrew default on this Mac (`/opt/homebrew/etc/mongod.conf`)

```yaml
systemLog:
  destination: file
  path: /opt/homebrew/var/log/mongodb/mongo.log
  logAppend: true
storage:
  dbPath: /opt/homebrew/var/mongodb
net:
  bindIp: 127.0.0.1, ::1
  ipv6: true
```

### A production-style example

```yaml
# /etc/mongod.conf
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true
  logRotate: reopen              # use with logrotate / SIGUSR1

storage:
  dbPath: /var/lib/mongodb
  directoryPerDB: true
  wiredTiger:
    engineConfig:
      cacheSizeGB: 8             # default: 50% of (RAM - 1GB)
    collectionConfig:
      blockCompressor: snappy    # snappy | zstd | zlib | none
    indexConfig:
      prefixCompression: true

net:
  port: 27017
  bindIp: 127.0.0.1,10.0.0.5
  maxIncomingConnections: 20000
  tls:
    mode: requireTLS
    certificateKeyFile: /etc/ssl/mongo/server.pem
    CAFile: /etc/ssl/mongo/ca.pem

security:
  authorization: enabled
  keyFile: /etc/mongo/keyfile
  javascriptEnabled: false

replication:
  replSetName: rs0
  oplogSizeMB: 10240

operationProfiling:
  mode: slowOp
  slowOpThresholdMs: 100

processManagement:
  fork: true                     # Linux only; not supported on macOS
  pidFilePath: /var/run/mongodb/mongod.pid
  timeZoneInfo: /usr/share/zoneinfo

setParameter:
  enableLocalhostAuthBypass: false
```

### Common sections

| Section | Typical keys |
|---|---|
| `systemLog` | `destination`, `path`, `logAppend`, `verbosity`, `component` |
| `storage` | `dbPath`, `journal`, `directoryPerDB`, `wiredTiger.engineConfig.cacheSizeGB`, `wiredTiger.collectionConfig.blockCompressor` |
| `net` | `port`, `bindIp`, `maxIncomingConnections`, `tls`, `compression` |
| `security` | `authorization`, `keyFile`, `clusterAuthMode`, `javascriptEnabled` |
| `replication` | `replSetName`, `oplogSizeMB` |
| `sharding` | `clusterRole` (`configsvr` or `shardsvr`), `configDB` (for `mongos`) |
| `operationProfiling` | `mode`, `slowOpThresholdMs` |
| `processManagement` | `fork`, `pidFilePath` |
| `setParameter` | Any server parameter |

### See the active options at runtime

```js
db.adminCommand({ getCmdLineOpts: 1 }).parsed
```

Output for my lab server (started with command-line flags):

```js
{
  net: { bindIp: '127.0.0.1', port: 27100 },
  operationProfiling: { slowOpThresholdMs: 50 },
  storage: { dbPath: '/private/tmp/.../s1' },
  systemLog: { destination: 'file', path: '/private/tmp/.../log/s1.log' }
}
```

`parsed` shows the merged result of command line and file.

Changing options at runtime (those that support it):

```js
db.adminCommand({ setParameter: 1, logLevel: 1 })
db.adminCommand({ getParameter: "*" })           // all parameters and values
```

Most settings (storage, net, security) require a **restart**. For a replica set, restart members one by one (secondaries first, then step down the primary).

### Platform note

On macOS and in Windows the `fork` option is not supported:

```
BadValue: Server fork+exec via `--fork` or `processManagement.fork` is incompatible with macOS
```

Use `brew services start mongodb-community` (launchd) or run in a terminal / with `nohup`. On Linux use systemd (`systemctl start mongod`).

---

## 10. Logs and Log Rotation

### Log format

Since MongoDB 4.4 logs are **structured JSON**, one JSON object per line:

```json
{"t":{"$date":"2026-12-15T15:09:52.484+05:30"},"s":"I","c":"ELECTION","id":21450,"ctx":"ReplCoord-7",
 "msg":"Election succeeded, assuming primary role","attr":{"term":3}}
```

| Field | Meaning |
|---|---|
| `t` | Timestamp |
| `s` | Severity: `F` fatal, `E` error, `W` warning, `I` info, `D1`-`D5` debug |
| `c` | Component: `COMMAND`, `NETWORK`, `ELECTION`, `REPL`, `STORAGE`, `CONTROL`, `ACCESS`... |
| `id` | Unique message id (stable across versions: good for alerts) |
| `ctx` | Thread / connection |
| `msg` | Message text |
| `attr` | Structured attributes |

### Reading logs with jq

```bash
# errors only
jq -c 'select(.s=="E" or .s=="F")' mongod.log

# slow queries with duration
jq -c 'select(.msg=="Slow query") | {ns:.attr.ns, ms:.attr.durationMillis, plan:.attr.planSummary}' mongod.log

# elections
jq -c 'select(.c=="ELECTION") | {t:.t."$date", msg}' mongod.log

# failed authentication
jq -c 'select(.c=="ACCESS" and (.msg|test("fail";"i")))' mongod.log
```

In my replica set test, these two messages came from the log of the new primary:

```
"Starting an election due to step up request"
"Election succeeded, assuming primary role","attr":{"term":3}
```

### Verbosity

```js
db.setLogLevel(1)                            // global
db.setLogLevel(2, "query")                   // component specific
db.adminCommand({ getParameter: 1, logComponentVerbosity: 1 })
db.adminCommand({ getLog: "global" })        // read recent lines from memory (last ~1024 lines)
```

Raise verbosity temporarily; high levels create huge logs.

### Rotation

The log file grows forever unless rotated.

```js
db.adminCommand({ logRotate: 1 })            // returns { ok: 1 }
```

Real: `db.adminCommand({ logRotate: 1 }).ok` returned `1`.

Two behaviors (`systemLog.logRotate`):

- `rename` (default): the current file is renamed with a timestamp suffix and a new file is started.
- `reopen`: close and re-open the same file; use it with Linux `logrotate` so that logrotate does the renaming:

```
# /etc/logrotate.d/mongod
/var/log/mongodb/mongod.log {
  daily
  rotate 14
  compress
  missingok
  notifempty
  sharedscripts
  postrotate
    /bin/kill -SIGUSR1 $(cat /var/run/mongodb/mongod.pid)
  endscript
}
```

Also send logs to syslog (`systemLog.destination: syslog`) or ship them to a central system (ELK, Loki, Datadog) for search and alerts.

---

## 11. mongostat and mongotop

Two small command-line tools that show **live activity**. Both need the `clusterMonitor` role when authentication is on.

### mongostat

```bash
mongostat --port 27100 -n 2        # 2 samples, 1 second apart
```

Real output (idle server):

```
insert query update delete getmore command dirty used flushes vsize  res qrw arw net_in net_out conn                time
    *0    *0     *0     *0       0     0|0  1.3% 1.3%       0  415G 191M 0|0 0|0   110b    141k    3 Dec 15 15:10:56.359
    *0    *0     *0     *0       0     1|0  1.3% 1.3%       0  415G 187M 0|0 0|0   112b    142k    3 Dec 15 15:10:57.357
```

How to read it:

| Column | Meaning | Watch for |
|---|---|---|
| insert, query, update, delete, getmore, command | Operations per second | Sudden spikes or drops |
| `*0` | The `*` marks replicated operations (on secondaries) | |
| dirty | % of WiredTiger cache that is dirty | > 20% |
| used | % of WiredTiger cache in use | pinned at 80-95% |
| flushes | Checkpoints per interval | |
| vsize, res | Virtual and resident memory | `res` is real RAM use |
| qrw | Queued readers/writers | Persistent non-zero |
| arw | Active readers/writers | |
| net_in, net_out | Network bytes | |
| conn | Open connections | Approaching limit |

Useful options: `--rowcount`, `--discover` (all members of a replica set/shard), `-o` for custom columns, `--json`, `--all`.

### mongotop

```bash
mongotop --port 27100 2            # every 2 seconds
```

```
                    ns    total    read    write    2026-12-15T15:11:00+05:30
        admin.atlascli      0ms     0ms      0ms
    config.collections      0ms     0ms      0ms
config.system.sessions      0ms     0ms      0ms
```

Shows, for each namespace, time spent reading/writing in the interval. Use it to find which collection is busiest. Press Ctrl+C to stop: if you pipe it into `head` it keeps running in the background and must be killed, as I found out.

### Other live inspection tools

```js
db.currentOp({ active: true, secs_running: { $gte: 3 } })     // long running ops
db.killOp(opid)                                               // terminate one
db.serverStatus()                                             // everything about the server
db.hostInfo()                                                 // host, memory, CPU
db.adminCommand({ top: 1 })                                   // per-collection usage (what mongotop uses)
```

---

## 12. Database and Collection Statistics

### db.stats()

```js
db.getSiblingDB("perf").stats({ scale: 1024 * 1024 })      // values in MB
```

Real output:

```js
{
  db: 'perf',
  collections: Long('2'),
  views: Long('0'),
  objects: Long('100016'),
  avgObjSize: 87.82905735082387,
  dataSize: 8.377371788024902,        // uncompressed data (MB)
  storageSize: 2.515625,              // on-disk size after compression (MB)
  indexes: Long('4'),
  indexSize: 3.265625,
  totalSize: 5.78125,
  scaleFactor: Long('1048576'),
  fsUsedSize: 219287.52734375,        // disk used (MB)
  fsTotalSize: 233752.4375,
  ok: 1
}
```

How to read:

- `dataSize` 8.4 MB versus `storageSize` 2.5 MB: WiredTiger's **snappy compression** reduced the data about 3.3 times.
- `indexSize` 3.3 MB for 4 indexes.
- `avgObjSize` about 88 bytes.
- `fsUsedSize / fsTotalSize` tells you the disk fullness (about 94% on this laptop).

### Collection statistics

```js
db.users.stats()                    // collStats
db.users.totalSize()                // data + indexes
db.users.totalIndexSize()
db.users.dataSize()
db.users.storageSize()
db.users.estimatedDocumentCount()   // metadata-based, instant
db.users.aggregate([{ $collStats: { storageStats: {} } }])
```

### Other administration queries

```js
db.adminCommand({ listDatabases: 1, nameOnly: true }).databases.map(d => d.name)
// [ 'admin', 'config', 'local', 'perf', 'restore' ]

db.version()                                          // '8.3.4'
db.adminCommand({ getParameter: 1, featureCompatibilityVersion: 1 }).featureCompatibilityVersion
// { version: '8.3' }

db.users.validate().valid                             // true  (checks data and index consistency)
db.hostInfo()
db.serverBuildInfo()
db.getSiblingDB("perf").getCollectionInfos()
```

`validate()` is read-intensive; use `{ full: true }` only in maintenance windows.

### Measuring size per collection (a handy loop)

```js
db.getCollectionNames().map(n => {
  const s = db.getCollection(n).stats();
  return { name: n, docs: s.count, dataMB: +(s.size / 1048576).toFixed(2), idxMB: +(s.totalIndexSize / 1048576).toFixed(2) };
})
```

---

## 13. User Management and Maintenance Tasks

### User management (brief; details in the security note)

```js
use admin
db.createUser({ user: "backup_user", pwd: passwordPrompt(), roles: [{ role: "backup", db: "admin" }] })
db.createUser({ user: "restore_user", pwd: passwordPrompt(), roles: [{ role: "restore", db: "admin" }] })
db.createUser({ user: "monitor", pwd: passwordPrompt(), roles: [{ role: "clusterMonitor", db: "admin" }] })

db.getUsers()
db.changeUserPassword("monitor", passwordPrompt())
db.grantRolesToUser("monitor", [{ role: "read", db: "local" }])
db.dropUser("restore_user")
```

Recommended practice: separate users for backup, restore, monitoring, application, and humans; restore operations use a more powerful user that exists only when needed.

### Index maintenance

```js
db.users.getIndexes()
db.users.createIndex({ city: 1 })           // builds with minimal locking
db.users.hideIndex("city_1")                // test the effect of dropping it, still maintained
db.users.dropIndex("city_1")
db.users.reIndex()                          // rarely needed (deprecated for most uses)
```

### Collection and database maintenance

```js
db.orders.renameCollection("orders_2026")
db.runCommand({ collMod: "orders", validator: {...} })
db.getSiblingDB("old").dropDatabase()
db.runCommand({ dbHash: 1 })                // compare data checksums between members
```

### Killing long operations and shutting down

```js
db.currentOp({ secs_running: { $gt: 30 } }).inprog.forEach(op => printjson({ opid: op.opid, ns: op.ns, secs: op.secs_running }))
db.killOp(12345)
db.adminCommand({ shutdown: 1 })            // or db.shutdownServer()
```

Prefer a **clean shutdown** (`shutdownServer()` or SIGTERM) over `kill -9`: it flushes data and, on a replica set primary, steps down to a secondary first. On my lab set, a normal kill of the primary caused a clean hand-over election with no data loss.

### Rolling maintenance of a replica set

1. Restart/patch **secondaries** one at a time; wait until each is SECONDARY and caught up.
2. `rs.stepDown()` the primary, then maintain the old primary.
3. Never take down more members than the replica set can tolerate.

### Regular tasks calendar

| Frequency | Task |
|---|---|
| Daily | Check backups succeeded, check disk space, alerts |
| Weekly | Review slow queries, replication lag, index usage |
| Monthly | Review users/roles, rotate credentials, patch |
| Quarterly | **Restore test**, failover test (`rs.stepDown()`), capacity review |
| Before upgrades | Backup, read release notes, test on staging |

---

## 14. compact and Storage Reclamation

When documents are deleted or shrink, WiredTiger **reuses** the free space inside the file for new data but does not return it to the operating system automatically. So `storageSize` stays high after big deletes.

### compact

```js
db.getSiblingDB("perf").runCommand({ compact: "users" })
```

Real result on the lab:

```js
{ bytesFreed: 0, ok: 1 }
```

`bytesFreed: 0` because there was no large amount of free space inside the collection (I had only deleted 1.7% and then restored the data). After a massive deletion, `compact` frees the space to the OS.

Notes on `compact`:

- It rewrites/reorganizes the data files of the collection and releases unused blocks. Since MongoDB 4.4 it does not block reads and writes on the database (in older versions it locked the database), but it can still use I/O and CPU and block some operations on that collection, so run it off-peak.
- On a replica set, `compact` runs per member: do secondaries first, step down the primary, then compact the old primary. It is **not replicated**.
- It can also take `{ freeSpaceTargetMB: 100 }` to reclaim at least that amount, `{ force: true }` on a primary (needed in older versions).
- Check how much is reclaimable before:

```js
db.users.stats().wiredTiger["block-manager"]["file bytes available for reuse"]
```

### Other ways to reclaim space

| Approach | When |
|---|---|
| `compact` | A big collection that had massive deletes |
| **Initial sync** of a member (empty its `dbPath` and let it re-sync) | Reclaims space for all collections on that member; do on secondaries, rolling |
| `mongodump` + drop + `mongorestore` | Small databases, can be offline |
| Drop the collection | When you can recreate the data; drops free space immediately |
| TTL indexes / Online Archive | Prevent growth from old data |
| Use `zstd` block compressor | Better compression ratio for new collections |

---

## 15. Upgrades

MongoDB releases a **major version** about once a year (7.0, 8.0, ...). Minor/patch releases (8.0.1, 8.0.2, ...) are drop-in. Only upgrade through **supported versions one at a time** (for example 6.0 -> 7.0 -> 8.0), not skipping majors.

### Feature Compatibility Version (FCV)

Each cluster has an FCV that controls which new features are on. After the binaries are upgraded, you raise the FCV to enable new features. While the FCV is still the old version, you can still **downgrade** the binaries.

```js
db.adminCommand({ getParameter: 1, featureCompatibilityVersion: 1 })
// { featureCompatibilityVersion: { version: '8.3' }, ok: 1 }

db.adminCommand({ setFeatureCompatibilityVersion: "8.0", confirm: true })
```

### Rolling upgrade of a replica set (no downtime), step by step

1. **Read the release notes** and compatibility changes (removed commands, driver versions).
2. **Take and verify a backup.**
3. Make sure the current FCV equals the current version.
4. Upgrade **secondaries**, one at a time: stop `mongod`, replace the binaries (package manager), start it, wait until `SECONDARY` and caught up.
5. `rs.stepDown()` the primary, wait for a new primary to be elected, upgrade the old primary the same way.
6. Check that the application works on the new version.
7. Set the FCV: `db.adminCommand({ setFeatureCompatibilityVersion: "8.0", confirm: true })`.

### Sharded cluster

Order: disable the balancer -> upgrade config servers (rolling, same as a replica set) -> upgrade each shard (replica set procedure) -> upgrade `mongos` instances -> set FCV through `mongos` -> re-enable the balancer.

### Other upgrade advice

- Test in staging with production-like data.
- Upgrade drivers *before* the server if the new server removes old protocol features.
- Keep the old binaries and a backup until you are sure.
- Check for deprecated syntax: `mongosh` vs legacy `mongo` shell (the legacy shell is no longer shipped), `slaveDelay` vs `secondaryDelaySecs`, `isMaster` vs `hello`.
- For Homebrew: `brew upgrade mongodb-community` (it replaces binaries; stop the service first and check the data directory compatibility).
- Downgrade is only supported across a major version if the FCV was not raised yet.

### Atlas

Atlas upgrades major versions on request (rolling, automatic) and applies patch versions automatically in the maintenance window.

---

## 16. Routine Administration Checklist

**Backups**

- [ ] Automated backup running (dump, snapshot, or Atlas) and alerting on failure.
- [ ] Backups stored off the host, encrypted, access-controlled.
- [ ] Restore tested to a scratch server in the last quarter; time measured vs RTO.
- [ ] Oplog window longer than backup duration (and than the maximum outage).

**Health**

- [ ] Disk below 80% (`fsUsedSize / fsTotalSize`), growth projected.
- [ ] Replication lag small, no recent unplanned elections.
- [ ] No long-running operations, no queued readers/writers.
- [ ] Logs rotated, retained, shipped, errors reviewed.

**Config and security**

- [ ] `mongod.conf` under version control; no drift between members.
- [ ] Authentication, TLS and firewall in place (see the security note).
- [ ] Users reviewed; unused ones dropped.

**Lifecycle**

- [ ] Running a supported version; patch plan exists.
- [ ] FCV matches the binary version after upgrades.
- [ ] Capacity plan: RAM vs working set, disk, connections.

---

## Quick Cheat Sheet

```bash
# Logical backup / restore
mongodump --uri="mongodb://host/db" --gzip --archive=db.gz
mongodump --db shop --out dump/
mongodump --oplog --out dump/                       # replica set, consistent
mongorestore --drop --gzip --archive=db.gz
mongorestore --nsFrom 'perf.*' --nsTo 'copy.*' dump/
mongorestore --oplogReplay --oplogLimit "<secs>:<inc>" dump/

# JSON / CSV
mongoexport -d db -c coll --query '{"a":1}' --fields a,b --type=csv -o out.csv
mongoimport -d db -c coll --type csv --headerline --file in.csv
bsondump dump/db/coll.bson

# Monitoring
mongostat --port 27017 5
mongotop  --port 27017 5
```

```js
// Snapshot consistency
db.fsyncLock(); /* copy files */ db.fsyncUnlock()

// Stats and admin
db.stats({ scale: 1024 * 1024 })
db.coll.stats(); db.coll.totalSize(); db.coll.validate()
db.runCommand({ compact: "coll" })
db.adminCommand({ logRotate: 1 })
db.adminCommand({ getCmdLineOpts: 1 }).parsed
db.adminCommand({ getParameter: 1, featureCompatibilityVersion: 1 })
db.adminCommand({ setFeatureCompatibilityVersion: "8.0", confirm: true })
db.currentOp({ active: true }); db.killOp(opid)
db.shutdownServer()
```

| Concept | One-liner |
|---|---|
| Replication != backup | Mistakes replicate instantly |
| RPO / RTO | Acceptable data loss / acceptable downtime |
| mongodump | Logical BSON backup, `--oplog` for consistency, `--gzip --archive` |
| mongorestore | `--drop` to replace, `--nsFrom/--nsTo` to rename, `--oplogReplay` for PITR |
| mongoexport/import | JSON/CSV exchange, not a backup |
| Snapshots | Fastest for big data; journal on same volume or `fsyncLock` |
| Atlas | Cloud Backup + continuous PITR |
| PITR (self-managed) | Base backup + oplog replay to a timestamp |
| `mongod.conf` | YAML: systemLog, storage, net, security, replication |
| Log | JSON lines; `logRotate`; `jq` to analyze |
| mongostat / mongotop | Live ops/sec, cache, conns / time per namespace |
| `compact` | Returns free space to the OS; per member |
| FCV | Raise only after all binaries are upgraded |
| Rolling upgrade | Secondaries first, step down, then primary, then FCV |

---

## Practice Questions

**1. Why is a replica set not a replacement for backups?**

<details>
<summary>Answer</summary>

Replication copies every change, including mistakes: a `dropDatabase`, a bad `deleteMany`, corruption caused by the application, or ransomware replicates to all members within milliseconds. A backup is an independent, point-in-time copy kept elsewhere, ideally encrypted and with tested restores. A delayed member only gives a short window.

</details>

**2. What are the differences between `mongodump` and `mongoexport`?**

<details>
<summary>Answer</summary>

`mongodump` writes BSON (all types exact) with a metadata file holding indexes, is faster and designed for backup/restore. `mongoexport` writes JSON or CSV, which is human readable but lossy for some types and CSV, does not save indexes and is meant for data exchange. In the lab, a dump of 100,000 documents produced `users.bson` and `users.metadata.json`, while `mongoexport` printed readable lines like `{"_id":12,"name":"user12","age":30}`.

</details>

**3. How does `mongodump --oplog` help and how do you use it at restore?**

<details>
<summary>Answer</summary>

While the dump runs, data changes; the captured `oplog.bson` contains the operations performed during the dump. At restore, `mongorestore --oplogReplay` applies them after loading the data, yielding a consistent snapshot as of the end of the dump. With `--oplogLimit <seconds>:<inc>` you can stop at an earlier point. It requires a replica set and applies to the entire instance (not with `--db`).

</details>

**4. Someone ran `deleteMany({age: 30})` on production, deleting 1,667 documents. You have a gzip archive from last night. What do you do?**

<details>
<summary>Answer</summary>

Restore the archive into a scratch location first (or with `--nsFrom/--nsTo` into a different namespace), verify, and then merge or replace. If replacing the collection is acceptable: `mongorestore --drop --gzip --archive=perf.gz`. In the lab, this brought the count from 98,333 back to 100,000. To keep the newer data written since the backup, restore to a temporary namespace and copy just the missing documents (or use point-in-time recovery with oplog replay up to just before the delete).

</details>

**5. What happens if you run `mongorestore` without `--drop` over a collection that already has the same `_id`s?**

<details>
<summary>Answer</summary>

It does not overwrite: it tries to insert the documents, and those whose `_id` already exists fail with duplicate key errors and are skipped, while missing ones are inserted. So the data is only filled in, not reverted. Use `--drop` if you want the collection replaced by the backup content.

</details>

**6. Explain two ways to take a consistent filesystem backup of a running mongod.**

<details>
<summary>Answer</summary>

(1) An atomic volume snapshot (LVM, EBS, ZFS, cloud disk) with the data files and the journal on the same volume: WiredTiger recovers from the journal when the snapshot is restored, like after a crash. (2) `db.fsyncLock()` to flush and block writes, copy the files with `cp`/`rsync`, then `db.fsyncUnlock()`. Taking it from a secondary avoids impacting the application. A third option is shutting down a secondary, copying, and restarting it.

</details>

**7. How would you perform a point-in-time recovery on a self-managed replica set to just before a collection was dropped at 14:03?**

<details>
<summary>Answer</summary>

Restore the latest base backup (snapshot or `mongodump --oplog`) into a temporary server, find the timestamp of the drop command in the archived/live oplog (`db.oplog.rs.find({op:"c","o.drop":"orders"})`), and replay oplog entries up to just before it using `mongorestore --oplogReplay --oplogLimit "<secs>:<inc>"`. Then either switch to the recovered server or dump the lost collection and restore it to production. Tools such as PBM, Ops Manager, and Atlas continuous backup automate it.

</details>

**8. In `mongostat` which columns do you check for cache pressure and contention?**

<details>
<summary>Answer</summary>

`dirty` and `used` show how full the WiredTiger cache is and how much of it is dirty (the lab was idle at 1.3% each; sustained values above about 80% used or 20% dirty signal pressure). `qrw` (queued readers/writers) shows contention, `arw` shows active operations, `conn` the connections, and `res` real memory.

</details>

**9. When would you run `compact`, and what did it report in the lab?**

<details>
<summary>Answer</summary>

After massive deletions that leave large free space inside the collection's file, when you need to return that space to the operating system. It is not replicated, so run it on each member (secondaries first, then step down the primary), off-peak. In the lab, `db.runCommand({compact: "users"})` returned `{ bytesFreed: 0, ok: 1 }` because there was almost no free space to release.

</details>

**10. Describe a safe rolling upgrade of a 3-member replica set from one major version to the next.**

<details>
<summary>Answer</summary>

Read release notes, take and verify a backup, confirm the FCV equals the current version. Upgrade one secondary at a time (stop, replace binaries, start, wait for SECONDARY and catch-up), then `rs.stepDown()` the primary, wait for the election and upgrade the old primary. Verify the application, then raise the FCV with `setFeatureCompatibilityVersion` to enable new features (this makes downgrade harder, so do it only after validation). Do not skip major versions.

</details>
