# MongoDB Security

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Security Model at a Glance](#1-the-security-model-at-a-glance)
2. [Enabling Authentication](#2-enabling-authentication)
3. [Authentication Mechanisms: SCRAM, x509 and More](#3-authentication-mechanisms-scram-x509-and-more)
4. [Users and Roles: RBAC](#4-users-and-roles-rbac)
5. [Custom Roles](#5-custom-roles)
6. [Managing Users](#6-managing-users)
7. [TLS Encryption in Transit](#7-tls-encryption-in-transit)
8. [Network Binding and Firewall](#8-network-binding-and-firewall)
9. [Internal Authentication for Replica Sets and Clusters](#9-internal-authentication-for-replica-sets-and-clusters)
10. [Encryption at Rest](#10-encryption-at-rest)
11. [Client-Side Field Level Encryption and Queryable Encryption](#11-client-side-field-level-encryption-and-queryable-encryption)
12. [Auditing](#12-auditing)
13. [Injection Attacks: $where and Operator Injection](#13-injection-attacks-where-and-operator-injection)
14. [Hardening Checklist](#14-hardening-checklist)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

> Real outputs come from MongoDB 8.3.4 test instances on localhost. All passwords shown below are throw-away values for the lab; never reuse them. In production, take secrets from a secret manager, never from source control.

---

## 1. The Security Model at a Glance

Security in MongoDB has several layers. Each protects against a different problem:

| Layer | Question it answers | Feature |
|---|---|---|
| **Authentication** | Who are you? | SCRAM, x509, LDAP, Kerberos, OIDC |
| **Authorization** | What may you do? | Role-Based Access Control (RBAC) |
| **Transport encryption** | Can someone read the network traffic? | TLS |
| **Network exposure** | Who can even reach the port? | `bindIp`, firewalls, VPC, private endpoints |
| **Encryption at rest** | What if the disk or backup is stolen? | WiredTiger encryption, disk encryption |
| **Field encryption** | Can the DBA/cloud see this field? | CSFLE, Queryable Encryption |
| **Auditing** | Who did what and when? | Audit log |
| **Application safety** | Can a user trick my queries? | Input validation, no `$where` |

### The big historical lesson

By default, a freshly installed `mongod` has **no authentication**: anyone who can connect can read, change, or drop everything. Early MongoDB defaulted to listening on all interfaces, which led to thousands of internet-exposed databases being wiped or ransomed. Modern defaults bind to `127.0.0.1` only, but you must still **turn authentication on** before you let anything else connect.

---

## 2. Enabling Authentication

### Step 1: start without auth and create the first user

Authentication is enabled with `--auth` (or `security.authorization: enabled`). Before that, create an administrator through the **localhost exception**: while there are no users, a connection from localhost may create the first user.

```js
// mongosh --port 27150   (server started without --auth)
use admin
db.createUser({
  user: "root_admin",
  pwd: "Test-Only-1!",              // in real life: passwordPrompt()
  roles: [{ role: "root", db: "admin" }]
})
```

Output: `{ ok: 1 }`. (In scripts use `pwd: passwordPrompt()` so that the password does not appear in shell history.)

### Step 2: restart with authentication

```bash
mongod --port 27150 --dbpath s2 --bind_ip 127.0.0.1 --auth
```

Or in `mongod.conf`:

```yaml
security:
  authorization: enabled
```

### Step 3: verify that anonymous access is blocked

```js
db.getSiblingDB("shop").orders.find().toArray()
// MongoServerError: Unauthorized: Command find requires authentication

db.runCommand({ connectionStatus: 1 }).authInfo
// { authenticatedUsers: [], authenticatedUserRoles: [] }
```

Connecting is still allowed (an unauthenticated connection may run `hello`, `ping`, and `connectionStatus`) but all data commands are rejected.

### Step 4: authenticate

On the command line:

```bash
mongosh "mongodb://127.0.0.1:27150" -u root_admin --authenticationDatabase admin     # prompts for password
```

In a URI:

```
mongodb://root_admin:Test-Only-1%21@127.0.0.1:27150/admin
```

(Special characters in passwords must be URL-encoded: `!` becomes `%21`, `@` becomes `%40`, `/` becomes `%2F`, `:` becomes `%3A`.)

From inside mongosh:

```js
use admin
db.auth("root_admin", passwordPrompt())
```

### A wrong password

```
MongoServerError: Authentication failed.
```

The message is deliberately vague (it does not say whether the user or the password was wrong).

### Where is the user defined: `authSource`

A user is created in a particular database, and that database plus the name identifies the user. Users of application databases are often created in `admin` or in the application's database, and the connection must say where to find them with `authSource` / `--authenticationDatabase`.

```
mongodb://app_reader:secret@host/shop?authSource=shop
```

---

## 3. Authentication Mechanisms: SCRAM, x509 and More

| Mechanism | Edition | Typical use |
|---|---|---|
| **SCRAM-SHA-256** | All | Default for username/password (recommended) |
| SCRAM-SHA-1 | All | Legacy compatibility |
| **x509 certificates** | All | Client and member authentication with TLS certificates |
| LDAP (proxy) | Enterprise / Atlas | Corporate directory |
| Kerberos | Enterprise | Enterprise single sign-on |
| OIDC / OAuth 2.0 | Enterprise / Atlas | Workload and human identity federation |
| AWS IAM | Atlas | Applications on AWS use IAM roles |

### SCRAM (Salted Challenge Response Authentication Mechanism)

Why it is secure: the password is **never sent** over the wire. Instead:

1. The client sends its username and a random nonce.
2. The server returns a salt, an iteration count and its own nonce.
3. The client derives a key from the password using PBKDF2 (salted, many iterations), computes a proof and sends it.
4. The server verifies the proof against its stored (derived) key and proves its own identity back (mutual authentication).

The server stores only salted, iterated verifiers (`StoredKey`, `ServerKey`), not plaintext passwords.

My lab user supports both SCRAM variants:

```js
db.getSiblingDB("admin").runCommand({ usersInfo: 1 }).users[0].mechanisms
// [ 'SCRAM-SHA-1', 'SCRAM-SHA-256' ]
```

Force SHA-256 only when creating users:

```js
db.createUser({ user: "svc", pwd: passwordPrompt(), roles: [...], mechanisms: ["SCRAM-SHA-256"] })
```

The iteration count defaults to 15,000 for SCRAM-SHA-256 (configurable with `scramIterationCount`, `scramSHA256IterationCount`).

### x509 certificate authentication

The client presents a TLS certificate signed by a trusted CA; the certificate's **subject** (Distinguished Name) becomes the username, which lives in the `$external` database.

```js
// create the user (subject must match the certificate exactly)
db.getSiblingDB("$external").runCommand({
  createUser: "CN=appserver1,OU=Services,O=Acme,C=IN",
  roles: [{ role: "readWrite", db: "shop" }]
})
```

```bash
mongosh --tls --tlsCertificateKeyFile client.pem --tlsCAFile ca.pem \
        --authenticationDatabase '$external' --authenticationMechanism MONGODB-X509 \
        --host db1.example.com
```

Advantages: no passwords to rotate or leak; works well with automatic certificate issuance (Vault, cert-manager); also used for **internal member authentication** in clusters.

### Sessions and credentials in practice

- Give every application its **own** user with the minimum privilege.
- Never use the admin user in an application.
- Keep passwords in a secret manager; rotate them with `db.changeUserPassword()`.

---

## 4. Users and Roles: RBAC

**Role-Based Access Control** means you do not give privileges to users directly: you assign **roles**; a role is a named set of **privileges**; a privilege is *actions* on a *resource*.

```
User  ──has──►  Role(s)  ──grant──►  Privileges  = { resource, actions }
```

### Resource examples

```js
{ db: "shop", collection: "orders" }     // one collection
{ db: "shop", collection: "" }           // all collections in shop
{ db: "", collection: "" }               // every database and collection
{ cluster: true }                        // cluster-wide operations
```

### Actions examples

`find`, `insert`, `update`, `remove`, `createIndex`, `dropCollection`, `listCollections`, `collStats`, `killop`, `serverStatus`, `replSetGetStatus`, `shutdown`, ...

### Built-in roles

| Role | What it allows |
|---|---|
| `read` | Read all non-system collections of a database |
| `readWrite` | Read and write all non-system collections of a database |
| `dbAdmin` | Schema, indexing, stats tasks (no data read/write) |
| `userAdmin` | Create users and roles in a database (can grant itself any privilege there!) |
| `dbOwner` | `readWrite` + `dbAdmin` + `userAdmin` on that database |
| `readAnyDatabase`, `readWriteAnyDatabase` | Cross-database versions (defined in `admin`) |
| `userAdminAnyDatabase`, `dbAdminAnyDatabase` | Same idea |
| `clusterMonitor` | Read-only monitoring (used by monitoring tools) |
| `clusterManager` | Cluster management actions, sharding, replica set |
| `clusterAdmin` | Everything cluster-wide (manager + monitor + hostManager + clusterAdmin) |
| `backup` / `restore` | What `mongodump` / `mongorestore` need |
| `hostManager` | Server maintenance: shutdown, logRotate, killop |
| `root` | Superuser: all privileges on all resources |

### A useful setup: three typical users

```js
use admin
db.createUser({ user: "root_admin", pwd: passwordPrompt(), roles: [{ role: "root", db: "admin" }] })

use shop
db.createUser({ user: "app_rw", pwd: passwordPrompt(), roles: [{ role: "readWrite", db: "shop" }] })
db.createUser({ user: "app_ro", pwd: passwordPrompt(), roles: [{ role: "read", db: "shop" }] })

use admin
db.createUser({ user: "metrics", pwd: passwordPrompt(), roles: [{ role: "clusterMonitor", db: "admin" }] })
```

### Real lab check

I created `app_rw` and checked what the server reports:

```js
db.getSiblingDB("shop").getUsers().users.map(u => ({ user: u.user, roles: u.roles }))
```

```js
[
  { user: 'app_reader', roles: [ { role: 'orderReader', db: 'shop' } ] },
  { user: 'app_rw',     roles: [ { role: 'readWrite',   db: 'shop' } ] }
]
```

### Principle of least privilege

Grant only what is needed. A reporting service should not have `readWrite`. A migration tool should get `dbAdmin` only while running. Avoid `root` and the `*AnyDatabase` roles for applications.

---

## 5. Custom Roles

When the built-in roles are too broad, define your own.

### Step by step example: a role that can only read one collection

```js
use shop
db.createRole({
  role: "orderReader",
  privileges: [
    { resource: { db: "shop", collection: "orders" }, actions: ["find"] }
  ],
  roles: []                                    // roles it inherits from
})

db.createUser({
  user: "app_reader",
  pwd: passwordPrompt(),
  roles: ["orderReader"]
})
```

Inspect the role:

```js
db.getRole("orderReader", { showPrivileges: true }).privileges
// [ { resource: { db: 'shop', collection: 'orders' }, actions: [ 'find' ] } ]
```

### Test it as that user

```bash
mongosh "mongodb://app_reader:Test-Only-2%21@127.0.0.1:27150/shop"
```

```js
db.orders.find({}, { _id: 0 }).toArray()
// [ { item: 'pen', price: 5, secret: false } ]

db.orders.insertOne({ a: 1 })
// MongoServerError: Unauthorized: not authorized on shop to execute command { insert: "orders", ... }

db.runCommand({ connectionStatus: 1 }).authInfo
// { authenticatedUsers: [ { user: 'app_reader', db: 'shop' } ],
//   authenticatedUserRoles: [ { role: 'orderReader', db: 'shop' } ] }
```

Reads work; writes are rejected with `Unauthorized`.

### Role inheritance and combination

```js
db.createRole({
  role: "orderSupport",
  privileges: [
    { resource: { db: "shop", collection: "orders" }, actions: ["update"] }
  ],
  roles: [ "orderReader" ]            // inherits find
})
```

Roles are **additive only**. There is no "deny". If any role grants an action, the user can do it.

### Changing and dropping roles

```js
db.grantPrivilegesToRole("orderReader", [{ resource: { db: "shop", collection: "customers" }, actions: ["find"] }])
db.revokePrivilegesFromRole("orderReader", [{ resource: { db: "shop", collection: "customers" }, actions: ["find"] }])
db.grantRolesToUser("app_reader", [{ role: "read", db: "reports" }])
db.revokeRolesFromUser("app_reader", ["orderReader"])
db.dropRole("orderReader")
```

### Restricting by source address

Roles do not limit the network, but a user can have an **authentication restriction**:

```js
db.createUser({
  user: "batch", pwd: passwordPrompt(), roles: ["readWrite"],
  authenticationRestrictions: [{ clientSource: ["10.0.0.0/24"], serverAddress: ["10.0.0.5"] }]
})
```

### Field and document-level control

MongoDB RBAC does not go below the collection level. For row/field restrictions use **views**:

```js
// a view exposing only non-sensitive fields, and only rows of the "public" kind
db.createView("orders_public", "orders", [
  { $match: { secret: false } },
  { $project: { _id: 0, item: 1, price: 1 } }
])
// grant find on orders_public only, not on orders
```

---

## 6. Managing Users

| Task | Command |
|---|---|
| Create | `db.createUser({ user, pwd, roles })` |
| List users of this database | `db.getUsers()` or `db.runCommand({ usersInfo: 1 })` |
| One user with privileges | `db.runCommand({ usersInfo: "app_rw", showPrivileges: true })` |
| Change password | `db.changeUserPassword("app_rw", passwordPrompt())` |
| Update roles | `db.updateUser("app_rw", { roles: [...] })` |
| Add / remove roles | `db.grantRolesToUser(...)`, `db.revokeRolesFromUser(...)` |
| Drop | `db.dropUser("app_rw")` |
| All users in all DBs | `db.getSiblingDB("admin").system.users.find()` (needs privilege; stores verifiers, not passwords) |

Real output of `usersInfo` in my lab:

```js
db.getSiblingDB("admin").runCommand({ usersInfo: 1 }).users.map(u => ({ user: u.user, db: u.db, roles: u.roles, mechanisms: u.mechanisms }))
// [ { user: 'root_admin', db: 'admin', roles: [ { role: 'root', db: 'admin' } ],
//     mechanisms: [ 'SCRAM-SHA-1', 'SCRAM-SHA-256' ] } ]
```

Remember: the user is identified by **(name, database)**; `app` in `shop` and `app` in `admin` are different users.

---

## 7. TLS Encryption in Transit

Without TLS, usernames (SCRAM does not expose passwords, but data does), queries, and results cross the network in **plain text**: readable by anyone on the path.

### Step 1: create certificates (lab only)

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout ca.key -out ca.pem -days 2 -subj "/CN=TestCA"
openssl req -newkey rsa:2048 -nodes -keyout srv.key -out srv.csr -subj "/CN=localhost"
printf "subjectAltName=DNS:localhost,IP:127.0.0.1" > ext.cnf
openssl x509 -req -in srv.csr -CA ca.pem -CAkey ca.key -CAcreateserial -out srv.crt -days 2 -extfile ext.cnf
cat srv.key srv.crt > server.pem
```

The server certificate must contain the **hostname you connect to** as a Subject Alternative Name (SAN), or the client rejects it.

In production use a real CA (internal PKI, Vault, Let's Encrypt, cloud CA).

### Step 2: start `mongod` with TLS

```bash
mongod --port 27160 --dbpath s3 --bind_ip 127.0.0.1 \
  --tlsMode requireTLS \
  --tlsCertificateKeyFile server.pem \
  --tlsCAFile ca.pem \
  --tlsAllowConnectionsWithoutCertificates
```

Config file form:

```yaml
net:
  tls:
    mode: requireTLS
    certificateKeyFile: /etc/ssl/mongo/server.pem
    CAFile: /etc/ssl/mongo/ca.pem
    allowConnectionsWithoutCertificates: true
```

`tlsMode` values: `disabled`, `allowTLS`, `preferTLS`, `requireTLS`. Use `requireTLS` in production (use `preferTLS` only temporarily during migrations).

An important gotcha I hit in the lab: when `--tlsCAFile` is given, the server by default **requires every client to present a certificate too** (mutual TLS). Without `--tlsAllowConnectionsWithoutCertificates`, my connection was rejected, and the server log said:

```
SSL peer certificate validation failed; connection rejected
"No SSL certificate provided by peer"
```

### Step 3: test the three cases

```bash
# plain connection to a TLS-only server
mongosh --port 27160 --eval 'db.hello().ok'
# MongoServerSelectionError: connection <monitor> to 127.0.0.1:27160 closed
```

```bash
# TLS with the CA file: works
mongosh "mongodb://localhost:27160/?tls=true&tlsCAFile=ca.pem" --eval 'print("connected over TLS, ok=" + db.hello().ok)'
# connected over TLS, ok=1
```

```bash
# TLS without the CA (certificate not trusted): refused
mongosh "mongodb://localhost:27160/?tls=true" --eval 'db.hello().ok'
# MongoNetworkError: unable to get local issuer certificate
```

This shows exactly what TLS gives you: the server's **identity is verified** (certificate chain and hostname) and traffic is **encrypted**.

### Client options in URIs and drivers

| Option | Meaning |
|---|---|
| `tls=true` | Use TLS |
| `tlsCAFile=ca.pem` | CA used to verify the server |
| `tlsCertificateKeyFile=client.pem` | Client certificate (for x509 / mutual TLS) |
| `tlsAllowInvalidCertificates=true` | **Never in production** (disables verification) |
| `tlsAllowInvalidHostnames=true` | **Never in production** |

### Good practices

- TLS 1.2 or 1.3 only (`--tlsDisabledProtocols TLS1_0,TLS1_1`; modern versions disable the old ones already).
- Rotate certificates before expiry; MongoDB can reload certificates without restart (`rotateCertificates` command).
- Use TLS on **every** hop: client to server, between replica set members, between `mongos`, shards and config servers.

---

## 8. Network Binding and Firewall

### bindIp

`net.bindIp` controls which network interfaces `mongod` listens on.

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1,10.0.0.5        # localhost and one private address
```

- Default in packaged installs: `127.0.0.1` only (Homebrew config binds `127.0.0.1, ::1`).
- `0.0.0.0` listens on everything: **dangerous** unless a firewall protects the port.
- If you bind to non-localhost addresses, you **must** enable authentication, and you should enable TLS.

### Firewall rules

Allow the MongoDB port (27017 and shard/config ports) only from the application servers and other cluster members:

```bash
# Linux iptables example
iptables -A INPUT -p tcp -s 10.0.0.0/24 --dport 27017 -j ACCEPT
iptables -A INPUT -p tcp --dport 27017 -j DROP
```

Cloud equivalents: security groups, network ACLs, private subnets, VPC peering / private endpoints (PrivateLink). In Atlas use IP Access Lists and private endpoints; never use `0.0.0.0/0`.

### Other network-related settings

- Change the default port (27017): a tiny hurdle, only against casual scanners; not a security measure by itself.
- Disable the legacy HTTP interface / REST (removed in modern versions).
- Use a **bastion host** or VPN for administrators.
- Limit connections: `net.maxIncomingConnections`.
- The `localhostAuthenticationBypass` exception works only for creating the first user; disable it after: `--setParameter enableLocalhostAuthBypass=false`.

---

## 9. Internal Authentication for Replica Sets and Clusters

With authorization enabled on a replica set or sharded cluster, members must authenticate **to each other** too. There are two ways.

### Keyfile (simplest)

A shared secret file that every member has.

```bash
openssl rand -base64 756 > /etc/mongo/keyfile
chmod 400 /etc/mongo/keyfile
chown mongod:mongod /etc/mongo/keyfile
```

```yaml
security:
  keyFile: /etc/mongo/keyfile
  authorization: enabled        # keyFile implies authorization
replication:
  replSetName: rs0
```

Rules: same file on all members, permissions must not allow group/other access, length 6 to 1024 base64 characters.

### x509 (recommended for production)

Each member has its own certificate signed by the same CA, set with `--clusterAuthMode x509` (or `security.clusterAuthMode: x509`). Member certificates must have matching subject parts (O, OU, DC) so that members recognize one another. No shared secret to leak, and each member can be revoked individually.

### Steps for enabling auth on an existing replica set (rolling)

1. Create keyfile, distribute to all members.
2. Create an admin user on the primary (localhost exception, or while auth is off).
3. Restart secondaries one at a time with `keyFile`, then step down the primary and restart it.
4. Update application connection strings with credentials.

---

## 10. Encryption at Rest

Encryption in transit protects the wire. **Encryption at rest** protects the files on disk, snapshots and backups against someone who steals the disk or reads the volume.

### Options

| Option | Edition | How |
|---|---|---|
| Disk / volume encryption | Any | LUKS/dm-crypt on Linux, BitLocker, FileVault, EBS / GCP PD / Azure disk encryption |
| WiredTiger encrypted storage engine | Enterprise | AES-256-CBC (or GCM) of data files, keys held by a KMIP server or a local keyfile |
| Atlas | Atlas | Always encrypted at rest, optional customer-managed keys (AWS KMS, Azure Key Vault, GCP KMS) |

### Enterprise encrypted storage engine (how it works)

1. A **master key** is stored outside the database (KMIP server, HSM, or a local key file for tests).
2. Each database gets its own **database encryption key**, wrapped by the master key.
3. WiredTiger encrypts pages before writing to disk and the journal and oplog as well.

```bash
mongod --enableEncryption --kmipServerName kms.example.com --kmipPort 5696 \
       --kmipServerCAFile ca.pem --kmipClientCertificateFile client.pem
```

Key rotation: rotate the master key by restarting with `--kmipRotateMasterKey`.

Community edition does not include the encrypted storage engine: use **disk-level encryption** (LUKS, cloud volume encryption) and encrypt backups separately (for example `mongodump --archive | gpg ...` or encrypted object storage).

### What encryption at rest does NOT do

- It does not protect against a user who can log in to the running database (the data is decrypted for authorized clients, and administrators with access can read everything).
- It does not protect against a root user on a running host (keys are in memory).

For that, you need **field-level encryption** (next section).

---

## 11. Client-Side Field Level Encryption and Queryable Encryption

### The idea

With CSFLE, the **driver encrypts specific fields before sending them to the server**. The server, the DBAs, the cloud provider and the backups only ever see ciphertext. Only applications holding the keys can decrypt.

```
 App (has key access) ── encrypt(ssn) ──►  MongoDB  stores:  ssn: Binary(subtype 6, ciphertext)
                      ◄── decrypt ───────
```

### Components

| Piece | Role |
|---|---|
| **Customer Master Key (CMK)** | Lives in a KMS (AWS KMS, Azure Key Vault, GCP KMS, KMIP, or a local key for dev) and never leaves it |
| **Data Encryption Keys (DEK)** | Stored (wrapped by the CMK) in a **key vault collection** (`encryption.__keyVault`) |
| **Encryption library** | `mongocryptd` (an auxiliary process) or the `crypt_shared` library used by the driver |
| **Schema** | JSON Schema or `encryptedFields` that says which fields to encrypt and how |

### Algorithms (classic CSFLE)

| Algorithm | Property | Query support |
|---|---|---|
| **Deterministic** (`AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic`) | Same plaintext gives the same ciphertext | **Equality** matches work (`find({ssn: "123-45-6789"})`) but frequency analysis is possible |
| **Random** (`...-Random`) | Same plaintext gives different ciphertext | No queries; strongest |

### Queryable Encryption (MongoDB 7.0+, range queries in 8.0+)

An evolution of CSFLE: fields stay **encrypted on the server and in memory** but you can still run **equality** queries (and, since 8.0, **range** queries; prefix/suffix/substring in preview), using an encrypted index structure and a cryptographic protocol that is designed so the server does not learn which value you asked for.

```js
// encryptedFields definition, passed when creating the collection
{
  fields: [
    { path: "ssn",    bsonType: "string", queries: { queryType: "equality" } },
    { path: "salary", bsonType: "int",    queries: { queryType: "range", min: 0, max: 1000000 } },
    { path: "notes",  bsonType: "string" }          // encrypted, not queryable
  ]
}
```

```js
const client = new MongoClient(uri, {
  autoEncryption: {
    keyVaultNamespace: "encryption.__keyVault",
    kmsProviders: { aws: { accessKeyId, secretAccessKey } },
    encryptedFieldsMap: { "hr.employees": encryptedFields }
  }
});
await client.db("hr").collection("employees").insertOne({ name: "Asha", ssn: "123-45-6789", salary: 90000 });
await client.db("hr").collection("employees").find({ ssn: "123-45-6789" }).toArray();   // decrypted transparently
```

### When to use what

| Need | Choice |
|---|---|
| Lost-disk or stolen-backup protection | Encryption at rest |
| Protection from DBAs and the cloud provider for specific sensitive fields (PII, health, card data) | CSFLE or Queryable Encryption |
| Search on encrypted fields | Queryable Encryption (or deterministic CSFLE for equality) |
| Compliance (PCI, HIPAA, GDPR) | Often both |

Cost/limits: encrypted fields cannot be used in arbitrary operators (no regex, `$gt` etc. unless range queries), indexes on encrypted fields work only as described, and you must manage keys carefully: **if you lose the keys the data is lost forever**.

---

## 12. Auditing

Auditing records **who did what**: authentication events, DDL changes, user and role changes, and optionally CRUD operations. It is available in MongoDB Enterprise, Atlas (database auditing), and Percona Server for MongoDB.

### Enabling (Enterprise)

```bash
mongod --auditDestination file --auditFormat JSON --auditPath /var/log/mongodb/audit.json \
       --auditFilter '{ atype: { $in: ["authenticate","createUser","dropUser","createCollection","dropCollection"] } }'
```

```yaml
auditLog:
  destination: file
  format: JSON
  path: /var/log/mongodb/audit.json
  filter: '{ atype: { $in: ["authCheck"] }, "param.command": { $in: ["find","insert","update","delete"] } }'
setParameter:
  auditAuthorizationSuccess: true       # also record successful authorization checks
```

### A typical audit event

```json
{ "atype": "authenticate",
  "ts": { "$date": "2026-12-15T10:11:42.391+00:00" },
  "local":  { "ip": "10.0.0.5", "port": 27017 },
  "remote": { "ip": "10.0.0.17", "port": 51822 },
  "users":  [ { "user": "app_rw", "db": "shop" } ],
  "roles":  [ { "role": "readWrite", "db": "shop" } ],
  "param":  { "user": "app_rw", "db": "shop", "mechanism": "SCRAM-SHA-256" },
  "result": 0 }
```

`result: 0` means success; non-zero is an error code (for example `18` = authentication failed).

### Practical notes

- Filter carefully: recording every CRUD operation (`auditAuthorizationSuccess`) is expensive.
- Ship audit logs to a separate system (SIEM) and protect them from the DB admins (an auditor who can edit their own logs is useless).
- Community edition has no audit log: use the regular log with `systemLog.verbosity`, proxies, or the profiler for limited insight, and enable authentication logging (failed logins appear in the log: `"Authentication failed"`).
- Detect brute-force: alert on many failed `authenticate` events from the same IP.

---

## 13. Injection Attacks: $where and Operator Injection

MongoDB has no SQL, but **injection** still exists, because queries are data structures (BSON documents) and operators start with `$`.

### Operator injection (NoSQL injection)

A typical vulnerable login (Node/Express):

```js
app.post("/login", async (req, res) => {
  const user = await users.findOne({ user: req.body.user, pass: req.body.pass });   // VULNERABLE
  ...
});
```

The attacker sends JSON instead of strings:

```json
{ "user": "alice", "pass": { "$ne": null } }
```

The query becomes `{ user: "alice", pass: { $ne: null } }`: "alice with any password that is not null". It matches and the attacker is logged in without the password. The same trick works with URL-encoded bodies (`pass[$ne]=1`) because body parsers like `qs` build objects from bracket syntax.

Real output from my lab (collection with alice and bob):

```js
const attack = { user: "alice", pass: { $ne: null } };
users.countDocuments(attack)
// 1          <-- the attack matched
```

### Defenses

1. **Validate types**: require strings for string fields.

```js
const safe = v => { if (typeof v !== "string") throw new Error("expected string"); return v; };
users.countDocuments({ user: "alice", pass: safe(attack.pass) })
// Error: expected string          <-- blocked
```

2. Use a schema validation library (Zod, Joi, Ajv, Mongoose schemas with `strictQuery` / `sanitizeFilter: true`).
3. Strip keys starting with `$` and containing `.` from user input (for example `express-mongo-sanitize`), but do not rely on it alone.
4. **Never store plain passwords**: hash with bcrypt / argon2 and compare in code. The login query should fetch by username only, then compare the hash:

```js
const u = await users.findOne({ user: String(req.body.user) });
if (!u || !(await bcrypt.compare(String(req.body.pass), u.passHash))) return res.sendStatus(401);
```

5. Use `String(x)`, `Number(x)` conversions or explicit `$eq`: `{ pass: { $eq: value } }` forces literal comparison and cannot be turned into an operator document.

### `$where`, `mapReduce`, and server-side JavaScript

`$where` runs JavaScript **on the server for every document**:

```js
db.users.find({ $where: "this.user == 'alice'" })
```

Risks:

- **Injection**: if you build the string from user input (`"this.user == '" + input + "'"`), then input like `' || true || '` returns every document, or worse, runs expensive/infinite code (a denial of service).
- **Performance**: it cannot use indexes and runs a JavaScript engine per document.
- **Attack surface**: the server-side JS engine.

Real lab result: `$where: "this.user=='alice' || true"` returned both documents (2) - i.e. the injected condition changed the logic. Equivalent safe form that is indexable:

```js
users.find({ $expr: { $eq: ["$user", "alice"] } })      // 1 document (matches only alice)
users.find({ user: "alice" })                           // best
```

Recommendations:

- **Disable server-side JavaScript** if you do not use it: `security.javascriptEnabled: false` in `mongod.conf` (or `--noscripting`). This turns off `$where`, `$function`, `$accumulator`, `mapReduce`.
- Use aggregation operators (`$expr`, `$regexMatch`, `$function` only when really needed) instead of JS.

### Other injection-style problems

| Issue | Example | Defense |
|---|---|---|
| Regex DoS (ReDoS) | `{ name: { $regex: userInput } }` with `(a+)+$` | Escape user input, anchor patterns, set `maxTimeMS`, prefer text/Atlas Search |
| Sort / projection injection | Letting users choose `sort` or `projection` documents | Whitelist allowed fields |
| `$lookup` / pipeline injection | Accepting a whole pipeline from the client | Build pipelines server-side |
| Mass assignment | `updateOne({_id}, { $set: req.body })` lets a user set `isAdmin: true` | Pick allowed fields explicitly |
| Large input | Huge `$in` arrays, deep nesting | Limit request size and array length |
| Leaking errors | Returning raw driver errors to clients | Generic error messages |

---

## 14. Hardening Checklist

### Access control

- [ ] `security.authorization: enabled` on every `mongod` and `mongos`.
- [ ] Unique user per application/person; no shared accounts, no `root` in applications.
- [ ] Least privilege roles; custom roles for specific needs.
- [ ] SCRAM-SHA-256 (or x509 / OIDC / IAM) rather than SCRAM-SHA-1.
- [ ] Strong, rotated passwords from a secret manager.
- [ ] Cluster internal authentication (keyFile at least, x509 preferred).
- [ ] `localhostAuthenticationBypass` disabled after the first admin is created.

### Network

- [ ] `bindIp` restricted to needed interfaces (never `0.0.0.0` without a firewall).
- [ ] Firewall/security groups allow only application and cluster hosts.
- [ ] Databases in private subnets, administrators through VPN/bastion.
- [ ] TLS required (`requireTLS`) on all connections with valid certificates; no `tlsAllowInvalid*` options.

### Data

- [ ] Encryption at rest (disk encryption or encrypted storage engine), including backups.
- [ ] CSFLE / Queryable Encryption for the most sensitive fields.
- [ ] Backups tested and stored encrypted with restricted access.

### Server configuration

- [ ] Server-side JavaScript disabled if unused (`javascriptEnabled: false`).
- [ ] Run `mongod` as a dedicated non-root OS user; restrict file permissions on `dbPath`, keyfiles and logs (`chmod 600/400`).
- [ ] Keep MongoDB and drivers updated to supported, patched versions.
- [ ] Disable unneeded features and ports, no HTTP/REST interface.
- [ ] Set resource limits: `maxTimeMS`, connection limits, `ulimit`.

### Monitoring and response

- [ ] Auditing enabled (Enterprise/Atlas) and logs shipped to a SIEM.
- [ ] Alerts on failed logins, new users/roles, config changes, sudden traffic.
- [ ] Incident plan: how to rotate credentials, revoke certificates, restore from backup.

### Application

- [ ] Validate and type-check all input; reject objects where strings are expected.
- [ ] Hash passwords with bcrypt/argon2.
- [ ] Avoid `$where` and string-built queries; whitelist sort/projection fields.
- [ ] Do not expose raw database errors.

---

## Quick Cheat Sheet

```bash
# Start with auth, bound to localhost
mongod --auth --bind_ip 127.0.0.1 --dbpath data

# TLS
mongod --tlsMode requireTLS --tlsCertificateKeyFile server.pem --tlsCAFile ca.pem
mongosh "mongodb://host/?tls=true&tlsCAFile=ca.pem"

# Replica set internal auth
openssl rand -base64 756 > keyfile && chmod 400 keyfile
mongod --keyFile keyfile --replSet rs0 ...
```

```js
// First admin (localhost exception)
use admin
db.createUser({ user: "root_admin", pwd: passwordPrompt(), roles: ["root"] })

// App users
use shop
db.createUser({ user: "app_rw", pwd: passwordPrompt(), roles: [{ role: "readWrite", db: "shop" }] })

// Custom role
db.createRole({ role: "orderReader", privileges: [{ resource: { db: "shop", collection: "orders" }, actions: ["find"] }], roles: [] })

// Manage
db.getUsers(); db.getRole("orderReader", { showPrivileges: true })
db.changeUserPassword("app_rw", passwordPrompt())
db.grantRolesToUser("app_rw", ["read"]); db.revokeRolesFromUser("app_rw", ["read"])
db.dropUser("app_rw"); db.dropRole("orderReader")
db.runCommand({ connectionStatus: 1 }).authInfo
```

| Concept | One-liner |
|---|---|
| Authentication | Proving identity: SCRAM-SHA-256, x509, LDAP, Kerberos, OIDC |
| Authorization | RBAC: user -> roles -> privileges (resource + actions) |
| Built-in roles | `read`, `readWrite`, `dbAdmin`, `userAdmin`, `clusterMonitor`, `backup`, `root` |
| Custom role | `createRole` with precise privileges; roles are additive only |
| TLS | Encrypts traffic and verifies server identity; `requireTLS` |
| bindIp | Interfaces mongod listens on; default 127.0.0.1 |
| keyFile / x509 | Authentication between cluster members |
| Encryption at rest | Disk encryption or Enterprise encrypted storage engine |
| CSFLE / QE | Fields encrypted by the driver; server never sees plaintext |
| Audit | Enterprise / Atlas log of auth, DDL and optionally CRUD |
| Operator injection | `{ "$ne": null }` sent where a string is expected; validate types |
| `$where` | Server-side JS per document; slow and injectable; disable it |

---

## Practice Questions

**1. A new `mongod` is installed and started with defaults. Is it secure to expose it to the internet? What must you do first?**

<details>
<summary>Answer</summary>

No. By default authorization is disabled so anyone who can connect has full access. Create an admin user (via the localhost exception), start with `--auth` / `security.authorization: enabled`, restrict `bindIp`, put a firewall in front, and enable TLS. Never expose a database directly to the internet.

</details>

**2. What does SCRAM-SHA-256 do that makes it better than sending a password?**

<details>
<summary>Answer</summary>

The password never travels over the network. The client and server exchange nonces and a salt, the client proves it knows the password-derived key (PBKDF2 with iterations), the server verifies the proof against its stored verifier and also proves its identity to the client (mutual authentication). The server stores only salted verifiers, not plaintext passwords.

</details>

**3. Explain how RBAC works in MongoDB and why custom roles are useful. Give an example.**

<details>
<summary>Answer</summary>

Users get roles; a role is a set of privileges; a privilege is a resource (db/collection/cluster) plus actions. Built-in roles may be too broad. A custom role like `orderReader` with `{ resource: {db:"shop", collection:"orders"}, actions:["find"] }` allows exactly one action on one collection. In the lab a user with this role could `find` but got `Unauthorized` on `insertOne`. Roles are additive; there is no explicit deny.

</details>

**4. What does TLS give you, and what happened when I connected to the TLS-only server (a) without TLS, (b) with TLS but no CA file?**

<details>
<summary>Answer</summary>

TLS encrypts the traffic and authenticates the server (certificate chain and hostname), preventing eavesdropping and man-in-the-middle attacks. (a) A plain connection was closed by the server: `connection <monitor> to 127.0.0.1:27160 closed`. (b) With TLS but without the CA, the client could not verify the server certificate: `unable to get local issuer certificate`. With `tlsCAFile=ca.pem` it connected.

</details>

**5. Why is `bindIp: 0.0.0.0` dangerous, and what is the safe pattern?**

<details>
<summary>Answer</summary>

It makes `mongod` listen on every interface, including public ones, so anyone who can reach the port can attempt to connect (and, with no auth, take everything). Safe pattern: bind only to localhost and the private interface, protect with firewall/security groups so that only app servers and cluster members reach the port, require authentication and TLS, and use VPN or private endpoints for administration.

</details>

**6. What is the difference between encryption at rest and client-side field level encryption?**

<details>
<summary>Answer</summary>

Encryption at rest encrypts files on disk (data files, journal, snapshots): it protects against stolen disks or backups, but the running server and its administrators see plaintext. CSFLE/Queryable Encryption encrypts chosen fields in the driver before they leave the application, so the server, DBAs, cloud provider and backups only see ciphertext; only clients with the keys can decrypt. Queryable Encryption additionally allows equality (and range in 8.0+) queries on encrypted data. In classic CSFLE, deterministic encryption gives equal ciphertext for equal plaintext (equality queries possible, frequency analysis a risk) while random encryption is strongest but not queryable.

</details>

**7. Describe operator injection and demonstrate a defense.**

<details>
<summary>Answer</summary>

If the application passes request JSON straight into a query, an attacker can send an operator document instead of a string, e.g. `{ "user": "alice", "pass": { "$ne": null } }`, which matches without knowing the password (in the lab `countDocuments(attack)` returned 1). Defenses: type-check/validate input (`typeof v === "string"` else reject), use schema validation libraries or Mongoose `sanitizeFilter`, use `$eq`, strip `$`-prefixed keys, and never store plaintext passwords: look up by username and compare a bcrypt/argon2 hash in code.

</details>

**8. Why is `$where` considered dangerous, and how do you turn it off?**

<details>
<summary>Answer</summary>

It executes JavaScript on the server for each document: it cannot use indexes (slow), and building the string from user input allows injection (in the lab `this.user=='alice' || true` returned all documents). Disable server-side JavaScript with `security.javascriptEnabled: false` (or `--noscripting`) and use `$expr` or normal query operators instead.

</details>

**9. How do replica set members authenticate to each other when authorization is enabled?**

<details>
<summary>Answer</summary>

With a shared keyfile (`security.keyFile`, same file on every member, permissions 400, 6 to 1024 base64 characters) or with x509 certificates (`clusterAuthMode: x509`), where each member has its own certificate from the same CA. x509 is preferred in production because there is no shared secret and members can be revoked individually.

</details>

**10. Give five items from a MongoDB hardening checklist.**

<details>
<summary>Answer</summary>

Any five of: enable authentication and least-privilege RBAC; use SCRAM-SHA-256 or x509 and rotate secrets; restrict `bindIp` and firewall the port; require TLS (`requireTLS`) with valid certificates; encrypt data at rest and backups; use CSFLE/Queryable Encryption for sensitive fields; disable server-side JavaScript; run `mongod` as a non-root user with restrictive file permissions; keep software patched; enable auditing and alerting; validate application input and avoid `$where`.

</details>
