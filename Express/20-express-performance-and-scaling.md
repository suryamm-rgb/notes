# Express Performance and Scaling

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Performance Mindset](#1-performance-mindset)
2. [Compression](#2-compression)
3. [Async Best Practices](#3-async-best-practices)
4. [Caching Responses](#4-caching-responses)
5. [Connection Pooling](#5-connection-pooling)
6. [Statelessness](#6-statelessness)
7. [Clustering](#7-clustering)
8. [PM2 Process Manager](#8-pm2-process-manager)
9. [Horizontal Scaling and Load Balancing](#9-horizontal-scaling-and-load-balancing)
10. [Profiling and Finding Bottlenecks](#10-profiling-and-finding-bottlenecks)
11. [Background Jobs and Queues with BullMQ](#11-background-jobs-and-queues-with-bullmq)
12. [CDN and Static Assets](#12-cdn-and-static-assets)
13. [Load Testing](#13-load-testing)
14. [Quick Cheat Sheet](#quick-cheat-sheet)
15. [Practice Questions](#practice-questions)

---

## 1. Performance Mindset

Before optimizing, understand what "slow" means. Two numbers matter:

- **Latency**: how long one request takes (ms). Often reported as p50, p95, p99.
- **Throughput**: how many requests per second (RPS) the server handles.

Node.js runs your JavaScript on a **single thread** with an **event loop**. I/O (network, disk, DB) is handled asynchronously by libuv, so one thread can juggle thousands of connections, as long as you never block it.

```
Request -> Event loop -> (async I/O offloaded) -> callback/promise resolves -> Response
              ^
              |  if you run heavy CPU work here, EVERY other request waits
```

### 1.1 The golden rules

1. Never block the event loop (no sync I/O, no huge loops, no heavy JSON parsing of giant payloads).
2. Keep the app stateless so you can run many copies.
3. Measure first. Optimize the real bottleneck, not what you guess.
4. Move slow work out of the request cycle (queues).
5. Cache what is expensive and rarely changes.

### 1.2 Typical bottlenecks, in order of likelihood

| Bottleneck | Symptom | Fix |
|---|---|---|
| Database queries | High latency, DB CPU high | Indexes, pooling, caching, fewer queries |
| Blocking code | Latency spikes for all routes | Worker threads, queues |
| Large payloads | High bandwidth, slow clients | Compression, pagination |
| Single process | One CPU core at 100% | Cluster / PM2 / more instances |
| External API calls | Slow endpoints | Timeouts, parallel calls, caching |

---

## 2. Compression

Compressing text responses (JSON, HTML, CSS, JS) with gzip or brotli commonly cuts payload size by 70-90%.

### 2.1 Basic usage with the `compression` middleware

```bash
npm install compression
```

```js
import express from 'express';
import compression from 'compression';

const app = express();

// Register BEFORE routes so every response can be compressed
app.use(compression());

app.get('/big', (req, res) => {
  const data = Array.from({ length: 5000 }, (_, i) => ({ id: i, name: `item-${i}` }));
  res.json(data);
});

app.listen(3000);
```

Check it:

```bash
curl -s -H "Accept-Encoding: gzip" -o /dev/null -w "%{size_download}\n" http://localhost:3000/big
# 21034   (compressed)
curl -s -o /dev/null -w "%{size_download}\n" http://localhost:3000/big
# 172893  (uncompressed)
```

The client sends `Accept-Encoding: gzip, deflate, br`; the server replies with `Content-Encoding: gzip`.

### 2.2 Options

```js
app.use(
  compression({
    level: 6,          // zlib level 0-9. 6 is the default balance of speed/size
    threshold: 1024,   // skip responses smaller than 1 KB (not worth the CPU)
    filter: (req, res) => {
      // allow clients to opt out
      if (req.headers['x-no-compression']) return false;
      // fall back to the default filter (compressible MIME types only)
      return compression.filter(req, res);
    },
  })
);
```

### 2.3 Gotchas

- Do not compress already-compressed formats (JPEG, PNG, MP4, ZIP). The default filter handles this.
- Server-Sent Events need `res.flush()` after each write when compression is on.
- Compression costs CPU. In production, it is often better to let **nginx** or a **CDN** do it, freeing Node to run JavaScript.

```nginx
# nginx handles gzip so Node does not have to
gzip on;
gzip_types application/json text/css application/javascript text/plain;
gzip_min_length 1024;
```

- Brotli gives better ratios than gzip but costs more CPU at high levels; pre-compress static assets at build time.

---

## 3. Async Best Practices

### 3.1 Never use synchronous APIs in request handlers

```js
import fs from 'node:fs';
import { readFile } from 'node:fs/promises';

// BAD: blocks the event loop for every user while reading
app.get('/bad', (req, res) => {
  const data = fs.readFileSync('./big.json', 'utf8');
  res.send(data);
});

// GOOD: non-blocking
app.get('/good', async (req, res) => {
  const data = await readFile('./big.json', 'utf8');
  res.type('json').send(data);
});
```

Other sync offenders: `bcrypt.hashSync`, `crypto.pbkdf2Sync`, `JSON.parse` on huge strings, `zlib.gzipSync`, regexes with catastrophic backtracking.

### 3.2 Run independent work in parallel

```js
// SLOW: sequential, total = a + b + c
app.get('/dashboard-slow', async (req, res) => {
  const user = await getUser(req.userId);       // 50 ms
  const orders = await getOrders(req.userId);   // 80 ms
  const stats = await getStats(req.userId);     // 70 ms
  res.json({ user, orders, stats });            // ~200 ms
});

// FAST: parallel, total = max(a, b, c)
app.get('/dashboard', async (req, res) => {
  const [user, orders, stats] = await Promise.all([
    getUser(req.userId),
    getOrders(req.userId),
    getStats(req.userId),
  ]);
  res.json({ user, orders, stats });            // ~80 ms
});
```

Use `Promise.allSettled` when one failure must not fail the whole response:

```js
const results = await Promise.allSettled([getUser(id), getRecommendations(id)]);
const user = results[0].status === 'fulfilled' ? results[0].value : null;
const recs = results[1].status === 'fulfilled' ? results[1].value : [];
```

### 3.3 Always set timeouts on outbound calls

A hung upstream will pile up requests and exhaust memory.

```js
app.get('/weather', async (req, res, next) => {
  try {
    const r = await fetch('https://api.example.com/weather', {
      signal: AbortSignal.timeout(3000), // abort after 3 seconds (Node 18+)
    });
    res.json(await r.json());
  } catch (err) {
    if (err.name === 'TimeoutError') return res.status(504).json({ error: 'Upstream timeout' });
    next(err);
  }
});
```

### 3.4 Handle async errors (Express 4 vs 5)

- **Express 5**: rejected promises from async handlers go to the error middleware automatically.
- **Express 4**: you must catch and call `next(err)`, or use a wrapper.

```js
// Express 4 helper
const asyncHandler = (fn) => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

app.get('/users/:id', asyncHandler(async (req, res) => {
  const user = await db.user.findById(req.params.id);
  if (!user) return res.status(404).json({ error: 'Not found' });
  res.json(user);
}));
```

An unhandled rejection in Node 15+ crashes the process by default, so this matters for uptime.

### 3.5 Offload CPU-heavy work to worker threads

For work that is CPU-bound (image resize, large parsing, hashing many items), use `worker_threads`.

```js
// worker.js
import { parentPort, workerData } from 'node:worker_threads';

function fib(n) { return n < 2 ? n : fib(n - 1) + fib(n - 2); }
parentPort.postMessage(fib(workerData.n));
```

```js
// server.js
import { Worker } from 'node:worker_threads';

function runFib(n) {
  return new Promise((resolve, reject) => {
    const w = new Worker(new URL('./worker.js', import.meta.url), { workerData: { n } });
    w.once('message', resolve);
    w.once('error', reject);
  });
}

app.get('/fib/:n', async (req, res) => {
  const result = await runFib(Number(req.params.n));
  res.json({ n: Number(req.params.n), result });
});
// GET /fib/40 -> { "n": 40, "result": 102334155 }   (event loop stays free)
```

For production, use a pool (for example the `piscina` package) instead of spawning a worker per request.

### 3.6 Stream large data instead of buffering

```js
import { createReadStream } from 'node:fs';
import { pipeline } from 'node:stream/promises';

app.get('/download', async (req, res, next) => {
  try {
    res.setHeader('Content-Type', 'text/csv');
    await pipeline(createReadStream('./huge.csv'), res); // constant memory use
  } catch (err) {
    next(err);
  }
});
```

### 3.7 Paginate lists

Never return unbounded result sets.

```js
app.get('/posts', async (req, res) => {
  const limit = Math.min(Number(req.query.limit) || 20, 100);
  const cursor = req.query.cursor;
  const posts = await db.post.findMany({
    take: limit + 1,
    ...(cursor && { cursor: { id: cursor }, skip: 1 }),
    orderBy: { id: 'asc' },
  });
  const hasMore = posts.length > limit;
  res.json({ data: posts.slice(0, limit), nextCursor: hasMore ? posts[limit - 1].id : null });
});
```

Cursor pagination stays fast on huge tables; large `OFFSET` values get slower and slower.

---

## 4. Caching Responses

### 4.1 HTTP caching headers (free performance)

```js
// Static assets with hashed filenames: cache for a year
app.use(
  '/assets',
  express.static('public/assets', {
    maxAge: '1y',
    immutable: true,
  })
);

// API response that is safe to cache for 60 seconds by browsers and CDNs
app.get('/api/products', async (req, res) => {
  res.set('Cache-Control', 'public, max-age=60, stale-while-revalidate=30');
  res.json(await getProducts());
});
```

Express generates **ETags** by default, so conditional requests (`If-None-Match`) return `304 Not Modified` with an empty body.

### 4.2 In-memory cache (single process)

```js
const cache = new Map();

function cached(ttlMs, keyFn = (req) => req.originalUrl) {
  return (req, res, next) => {
    const key = keyFn(req);
    const hit = cache.get(key);
    if (hit && hit.expires > Date.now()) {
      res.set('X-Cache', 'HIT');
      return res.json(hit.body);
    }
    const originalJson = res.json.bind(res);
    res.json = (body) => {
      cache.set(key, { body, expires: Date.now() + ttlMs });
      res.set('X-Cache', 'MISS');
      return originalJson(body);
    };
    next();
  };
}

app.get('/api/top-products', cached(30_000), async (req, res) => {
  res.json(await db.product.topSellers());
});
// 1st call: X-Cache: MISS   2nd call within 30s: X-Cache: HIT
```

Problem: each process (and each server) has its own cache, which is inconsistent and wasteful when scaled out. Use Redis for a shared cache.

### 4.3 Shared cache with Redis

```bash
npm install redis
```

```js
import { createClient } from 'redis';

const redis = createClient({ url: process.env.REDIS_URL });
redis.on('error', (e) => console.error('Redis error', e));
await redis.connect();

function redisCache(ttlSeconds) {
  return async (req, res, next) => {
    const key = `cache:${req.originalUrl}`;
    try {
      const hit = await redis.get(key);
      if (hit) {
        res.set('X-Cache', 'HIT');
        return res.type('json').send(hit);
      }
    } catch {
      // if Redis is down, fall through to the origin (fail open)
    }
    const originalJson = res.json.bind(res);
    res.json = (body) => {
      redis.set(key, JSON.stringify(body), { EX: ttlSeconds }).catch(() => {});
      res.set('X-Cache', 'MISS');
      return originalJson(body);
    };
    next();
  };
}

app.get('/api/products', redisCache(60), async (req, res) => {
  res.json(await getProducts());
});
```

### 4.4 Cache invalidation

Hardest problem in computing. Practical strategies:

- **TTL only**: simple, accept slightly stale data.
- **Write-through invalidation**: delete the key when the data changes.
- **Cache stampede protection**: when a hot key expires, many requests hit the DB at once. Mitigate with a short lock, request coalescing, or `stale-while-revalidate`.

```js
app.put('/api/products/:id', async (req, res) => {
  await db.product.update(req.params.id, req.body);
  await redis.del(['cache:/api/products', `cache:/api/products/${req.params.id}`]);
  res.status(204).end();
});
```

---

## 5. Connection Pooling

Opening a new database connection per request is expensive (TCP + TLS + auth, often 20-100 ms). A **pool** keeps a set of open connections and lends them out.

```
Request A --\                    /-- conn 1 --\
Request B ---+--> [ Pool (max 10) ] -- conn 2 --+--> Database
Request C --/                    \-- conn 3 --/
```

### 5.1 PostgreSQL with `pg`

```js
import pg from 'pg';

// Create ONCE at startup, share across the app
export const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,                       // max connections in this process
  idleTimeoutMillis: 30_000,     // close idle connections after 30 s
  connectionTimeoutMillis: 2_000 // fail fast if the pool is exhausted
});

app.get('/users/:id', async (req, res, next) => {
  try {
    const { rows } = await pool.query('SELECT id, name FROM users WHERE id = $1', [req.params.id]);
    res.json(rows[0] ?? null);
  } catch (err) {
    next(err);
  }
});
```

### 5.2 Transactions need a dedicated client

```js
app.post('/transfer', async (req, res, next) => {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    await client.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [100, 1]);
    await client.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [100, 2]);
    await client.query('COMMIT');
    res.json({ ok: true });
  } catch (err) {
    await client.query('ROLLBACK');
    next(err);
  } finally {
    client.release(); // ALWAYS release, or the pool leaks and the app hangs
  }
});
```

### 5.3 Sizing the pool

- The total connections = `instances x processes x pool.max`. Postgres defaults to `max_connections = 100`.
- Example: 4 servers x 4 cluster workers x 10 = 160 connections, which exceeds 100. Use a smaller `max` or an external pooler such as **PgBouncer**.
- A bigger pool is not always faster; the DB has finite CPU. Start small (5-20 per process) and measure.

### 5.4 Other drivers

```js
// MongoDB (Mongoose): pool is built in
await mongoose.connect(process.env.MONGO_URL, { maxPoolSize: 20 });

// MySQL2
import mysql from 'mysql2/promise';
const mysqlPool = mysql.createPool({ uri: process.env.MYSQL_URL, connectionLimit: 10 });

// Prisma: pool configured in the connection string
// DATABASE_URL="postgresql://user:pass@host/db?connection_limit=10&pool_timeout=10"
```

Reuse HTTP connections to other services too:

```js
import { Agent, setGlobalDispatcher } from 'undici';
setGlobalDispatcher(new Agent({ keepAliveTimeout: 10_000, connections: 50 }));
// Node's built-in fetch now reuses sockets
```

---

## 6. Statelessness

A **stateless** server keeps no per-user data in its own memory between requests. Any instance can serve any request. This is the single most important prerequisite for scaling out.

### 6.1 What breaks when you scale

```js
// STATEFUL (breaks with 2+ instances)
const sessions = {};                 // lives only in this process's RAM
app.post('/login', (req, res) => {
  sessions[req.body.user] = { loggedIn: true };
  res.send('ok');
});
// Next request hits instance #2, which has no idea the user logged in -> 401
```

Common hidden state to remove:

| Stateful thing | Stateless replacement |
|---|---|
| In-memory sessions (`MemoryStore`) | Redis session store or JWT |
| Uploaded files on local disk | Object storage (S3, GCS) |
| In-memory cache | Redis |
| In-memory rate limit counters | Redis-backed rate limiter |
| WebSocket rooms in memory | Redis adapter (Socket.IO) |
| Cron jobs in each instance | One scheduler or a queue with repeatable jobs |

### 6.2 Sessions in Redis

```js
import session from 'express-session';
import { RedisStore } from 'connect-redis';

app.set('trust proxy', 1);
app.use(
  session({
    store: new RedisStore({ client: redis, prefix: 'sess:' }),
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: { httpOnly: true, secure: true, sameSite: 'lax', maxAge: 1000 * 60 * 60 * 24 },
  })
);
```

### 6.3 JWT (self-contained token)

```js
import jwt from 'jsonwebtoken';

app.post('/login', async (req, res) => {
  const user = await verifyCredentials(req.body);
  const token = jwt.sign({ sub: user.id, role: user.role }, process.env.JWT_SECRET, { expiresIn: '15m' });
  res.json({ token });
});

function requireAuth(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid token' });
  }
}
```

Trade-off: JWTs cannot be revoked easily before expiry. Keep them short-lived and pair with refresh tokens.

### 6.4 Rate limiting across instances

```js
import rateLimit from 'express-rate-limit';
import { RedisStore as RateStore } from 'rate-limit-redis';

app.use(
  rateLimit({
    windowMs: 60_000,
    limit: 100,
    standardHeaders: 'draft-7',
    store: new RateStore({ sendCommand: (...args) => redis.sendCommand(args) }),
  })
);
// All instances share one counter in Redis
```

### 6.5 Config and twelve-factor rules

- Config from environment variables, not files baked per server.
- Logs to stdout, not to local files.
- Processes are disposable: start fast, stop gracefully, can be killed at any time.

---

## 7. Clustering

One Node process uses one CPU core. A 8-core machine running a single Node process uses about 12% of its capacity. The **cluster** module forks several worker processes that **share the same port**.

```
              +--> Worker 1 (core 1)
Port 3000 --> Primary --> Worker 2 (core 2)
  (round-robin)  +--> Worker 3 (core 3)
              +--> Worker 4 (core 4)
```

### 7.1 Minimal cluster

```js
// cluster.js
import cluster from 'node:cluster';
import os from 'node:os';
import process from 'node:process';
import express from 'express';

const numCPUs = os.availableParallelism(); // Node 18.14+, respects container limits

if (cluster.isPrimary) {
  console.log(`Primary ${process.pid} starting ${numCPUs} workers`);
  for (let i = 0; i < numCPUs; i++) cluster.fork();

  cluster.on('exit', (worker, code, signal) => {
    console.warn(`Worker ${worker.process.pid} died (code=${code}, signal=${signal}). Restarting...`);
    cluster.fork(); // self-healing
  });
} else {
  const app = express();
  app.get('/', (req, res) => res.send(`Handled by worker ${process.pid}\n`));
  app.listen(3000, () => console.log(`Worker ${process.pid} listening`));
}
// Output:
// Primary 4101 starting 4 workers
// Worker 4102 listening
// Worker 4103 listening
// Worker 4104 listening
// Worker 4105 listening
```

Repeated `curl localhost:3000` will show different PIDs.

### 7.2 Important facts

- Workers are **separate processes with separate memory**. Everything in section 6 applies: no shared in-memory state.
- On Linux the primary distributes connections round-robin by default. On Windows it leaves it to the OS.
- Cluster only helps if you are CPU-limited. If the DB is the bottleneck, more workers will not help and may hurt (more connections).
- In containers, many teams run **one process per container** and let the orchestrator (Kubernetes, ECS) scale containers instead of using cluster.

### 7.3 Graceful worker restart (rolling)

```js
if (cluster.isPrimary) {
  for (let i = 0; i < numCPUs; i++) cluster.fork();

  process.on('SIGUSR2', async () => {
    // Replace workers one by one so capacity never drops to zero
    for (const worker of Object.values(cluster.workers)) {
      const replacement = cluster.fork();
      await new Promise((resolve) => replacement.once('listening', resolve));
      worker.disconnect(); // stops accepting; finishes in-flight requests
    }
  });
}
```

---

## 8. PM2 Process Manager

PM2 gives you clustering, restart on crash, log management, and monitoring without writing cluster code.

```bash
npm install -g pm2
pm2 start server.js -i max          # cluster mode, one worker per core
pm2 start server.js -i 4 --name api # exactly 4 workers
pm2 list
pm2 logs api
pm2 monit
pm2 reload api                      # zero-downtime reload
pm2 restart api                     # hard restart
pm2 stop api
pm2 delete api
pm2 save                            # remember process list
pm2 startup                         # generate boot script (systemd, etc.)
```

Example `pm2 list` output:

```
┌────┬────────┬─────────┬──────┬───────┬────────┬─────────┬────────┐
│ id │ name   │ mode    │ ↺    │ status│ cpu    │ mem     │ uptime │
├────┼────────┼─────────┼──────┼───────┼────────┼─────────┼────────┤
│ 0  │ api    │ cluster │ 0    │ online│ 0%     │ 58.2mb  │ 2m     │
│ 1  │ api    │ cluster │ 0    │ online│ 0%     │ 57.9mb  │ 2m     │
└────┴────────┴─────────┴──────┴───────┴────────┴─────────┴────────┘
```

### 8.1 Ecosystem file

```js
// ecosystem.config.cjs
module.exports = {
  apps: [
    {
      name: 'api',
      script: './dist/server.js',
      instances: 'max',
      exec_mode: 'cluster',
      max_memory_restart: '500M',     // restart a leaking worker
      kill_timeout: 10000,            // ms to wait after SIGINT before SIGKILL
      wait_ready: true,               // wait for process.send('ready')
      listen_timeout: 10000,
      env: { NODE_ENV: 'development', PORT: 3000 },
      env_production: { NODE_ENV: 'production', PORT: 3000 },
    },
  ],
};
```

```bash
pm2 start ecosystem.config.cjs --env production
```

### 8.2 Tell PM2 the app is ready (for true zero-downtime reload)

```js
const server = app.listen(PORT, () => {
  if (process.send) process.send('ready'); // PM2 now routes traffic to this worker
});

process.on('SIGINT', () => {
  server.close(() => process.exit(0)); // finish in-flight requests then exit
});
```

### 8.3 PM2 inside Docker

Use `pm2-runtime` (stays in the foreground, forwards signals):

```dockerfile
CMD ["pm2-runtime", "ecosystem.config.cjs", "--env", "production"]
```

But if you scale with containers, a plain `node dist/server.js` per container is simpler.

---

## 9. Horizontal Scaling and Load Balancing

- **Vertical scaling**: bigger machine (more CPU/RAM). Simple, has a ceiling, single point of failure.
- **Horizontal scaling**: more machines/containers behind a load balancer. Needs statelessness, gives redundancy.

```
                      +--> App instance 1
Clients --> Load Balancer --> App instance 2 --> Database / Redis
                      +--> App instance 3
```

### 9.1 Load balancing algorithms

| Algorithm | How it picks | Good for |
|---|---|---|
| Round robin | Next server in order | Uniform requests |
| Least connections | Server with fewest active connections | Variable request duration |
| IP hash | Hash of client IP | Poor man's sticky sessions |
| Weighted | Bigger servers get more traffic | Mixed hardware |

### 9.2 nginx as a load balancer

```nginx
upstream express_app {
    least_conn;
    server 10.0.0.11:3000 max_fails=3 fail_timeout=10s;
    server 10.0.0.12:3000 max_fails=3 fail_timeout=10s;
    server 10.0.0.13:3000 backup;      # used only if others are down
    keepalive 64;                       # reuse upstream connections
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://express_app;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 9.3 Health checks

The balancer needs to know which instances are healthy.

```js
let shuttingDown = false;

// Liveness: is the process alive?
app.get('/healthz', (req, res) => res.status(200).json({ status: 'ok' }));

// Readiness: can it serve traffic right now?
app.get('/readyz', async (req, res) => {
  if (shuttingDown) return res.status(503).json({ status: 'shutting down' });
  try {
    await pool.query('SELECT 1');
    await redis.ping();
    res.json({ status: 'ready' });
  } catch (err) {
    res.status(503).json({ status: 'not ready', reason: err.message });
  }
});
```

### 9.4 Sticky sessions (only when unavoidable)

WebSocket libraries with HTTP long-polling fallback (Socket.IO) may need the same client to hit the same server.

```nginx
upstream socket_nodes {
    ip_hash;
    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
}
```

Better: use the Redis adapter so any node can serve any client.

```js
import { createAdapter } from '@socket.io/redis-adapter';
const pub = redis.duplicate();
const sub = redis.duplicate();
await Promise.all([pub.connect(), sub.connect()]);
io.adapter(createAdapter(pub, sub));
```

### 9.5 Autoscaling

On AWS ECS/Kubernetes/Render, define a rule such as "keep average CPU near 60%; min 2, max 10 instances". Always keep at least 2 instances for availability. Scale on CPU, memory, request count, or queue depth.

### 9.6 Scaling the data layer

The app tier is easy to scale; the database is usually the limit.

- Add indexes and fix slow queries first (`EXPLAIN ANALYZE`).
- Add **read replicas** and route read-only queries to them.
- Cache hot reads in Redis.
- Eventually: partitioning / sharding.

```js
const writePool = new pg.Pool({ connectionString: process.env.DB_PRIMARY_URL });
const readPool = new pg.Pool({ connectionString: process.env.DB_REPLICA_URL });

app.get('/reports', async (req, res) => res.json((await readPool.query('SELECT ...')).rows));
app.post('/orders', async (req, res) => res.json((await writePool.query('INSERT ...')).rows[0]));
```

Replicas lag slightly behind the primary, so read your own writes from the primary when freshness matters.

---

## 10. Profiling and Finding Bottlenecks

Measure before changing anything.

### 10.1 Simple request timing middleware

```js
app.use((req, res, next) => {
  const start = process.hrtime.bigint();
  res.on('finish', () => {
    const ms = Number(process.hrtime.bigint() - start) / 1e6;
    console.log(`${req.method} ${req.originalUrl} ${res.statusCode} ${ms.toFixed(1)}ms`);
  });
  next();
});
// GET /api/products 200 42.7ms
```

The `Server-Timing` header surfaces timings in browser devtools:

```js
res.set('Server-Timing', `db;dur=${dbMs}, render;dur=${renderMs}`);
```

### 10.2 Event loop lag

If the event loop is blocked, everything is slow. Measure it:

```js
import { monitorEventLoopDelay } from 'node:perf_hooks';

const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();

setInterval(() => {
  console.log(`event loop p99: ${(h.percentile(99) / 1e6).toFixed(1)} ms, max: ${(h.max / 1e6).toFixed(1)} ms`);
  h.reset();
}, 10_000);
// event loop p99: 12.4 ms, max: 38.1 ms    (healthy: single digits to low tens)
```

### 10.3 CPU profiling with the built-in profiler

```bash
node --prof dist/server.js
# run load (autocannon), then stop the server
node --prof-process isolate-0x*.log > processed.txt
```

### 10.4 Flame graphs with Chrome DevTools

```bash
node --inspect dist/server.js
# open chrome://inspect -> inspect -> Performance / Profiler tab -> record while loading the app
```

Wide bars in the flame graph are where CPU time goes.

### 10.5 `clinic.js`

```bash
npm install -g clinic autocannon
clinic doctor -- node dist/server.js        # diagnoses CPU, I/O, event loop, memory issues
clinic flame  -- node dist/server.js        # flame graph
clinic bubbleprof -- node dist/server.js    # async flow analysis
```

### 10.6 Memory leaks

Symptoms: memory climbs steadily and never drops after GC; eventually OOM kill.

```js
setInterval(() => {
  const m = process.memoryUsage();
  console.log(`rss=${(m.rss / 1e6).toFixed(0)}MB heapUsed=${(m.heapUsed / 1e6).toFixed(0)}MB`);
}, 30_000);
```

Common causes: unbounded global arrays/maps used as caches, event listeners added per request and never removed, closures holding large objects, timers never cleared. Take heap snapshots in DevTools (`--inspect`, Memory tab) and compare two snapshots over time.

Use `lru-cache` for bounded in-memory caches:

```js
import { LRUCache } from 'lru-cache';
const cache = new LRUCache({ max: 500, ttl: 60_000 });
```

### 10.7 APM tools

For production visibility: OpenTelemetry (vendor neutral), Datadog, New Relic, Sentry Performance, Elastic APM. Track p95/p99 latency, error rate, throughput, event loop lag, DB query time.

---

## 11. Background Jobs and Queues with BullMQ

If a request triggers slow work (sending email, generating PDFs, resizing images, calling slow APIs), do not make the user wait. Put a job on a **queue** and respond immediately with `202 Accepted`. A separate **worker** process handles the job.

```
Client -> Express API -> [Redis queue] -> Worker process -> email / PDF / etc.
            |                                  |
        202 Accepted                    retries, backoff, concurrency
```

### 11.1 Setup

```bash
npm install bullmq ioredis
```

BullMQ uses Redis and requires `maxRetriesPerRequest: null` on worker connections.

```js
// queue.js
import { Queue } from 'bullmq';
import IORedis from 'ioredis';

export const connection = new IORedis(process.env.REDIS_URL, { maxRetriesPerRequest: null });

export const emailQueue = new Queue('email', {
  connection,
  defaultJobOptions: {
    attempts: 5,
    backoff: { type: 'exponential', delay: 2000 }, // 2s, 4s, 8s, 16s...
    removeOnComplete: { age: 3600, count: 1000 },
    removeOnFail: { age: 24 * 3600 },
  },
});
```

### 11.2 Producer (Express route)

```js
import { emailQueue } from './queue.js';

app.post('/signup', async (req, res, next) => {
  try {
    const user = await createUser(req.body);
    const job = await emailQueue.add('welcome', { userId: user.id, email: user.email });
    res.status(202).json({ message: 'Account created', jobId: job.id });
  } catch (err) {
    next(err);
  }
});
// POST /signup -> 202 { "message": "Account created", "jobId": "1" }   (returns in ms)
```

### 11.3 Worker (separate process)

```js
// worker.js
import { Worker } from 'bullmq';
import { connection } from './queue.js';

const worker = new Worker(
  'email',
  async (job) => {
    if (job.name === 'welcome') {
      await sendWelcomeEmail(job.data.email);   // may throw -> BullMQ retries
      await job.updateProgress(100);
      return { sent: true };
    }
  },
  { connection, concurrency: 10 }
);

worker.on('completed', (job) => console.log(`Job ${job.id} done`));
worker.on('failed', (job, err) => console.error(`Job ${job?.id} failed: ${err.message}`));

process.on('SIGTERM', async () => {
  await worker.close(); // finish current jobs before exit
  process.exit(0);
});
// Job 1 done
```

Run the worker as its own deployment (`node worker.js`) so you can scale API and workers independently.

### 11.4 Delayed, scheduled and repeatable jobs

```js
await emailQueue.add('reminder', { userId: 7 }, { delay: 24 * 60 * 60 * 1000 }); // in 24 h

await emailQueue.upsertJobScheduler(
  'daily-digest',
  { pattern: '0 8 * * *' },                  // cron: every day at 08:00
  { name: 'digest', data: {} }
);
```

Because jobs live in Redis, a repeatable scheduler runs once across all instances, unlike a naive `setInterval` or `node-cron` in every process.

### 11.5 Job status endpoint

```js
app.get('/jobs/:id', async (req, res) => {
  const job = await emailQueue.getJob(req.params.id);
  if (!job) return res.status(404).json({ error: 'Job not found' });
  res.json({
    id: job.id,
    state: await job.getState(),   // waiting | active | completed | failed | delayed
    progress: job.progress,
    result: job.returnvalue,
    failedReason: job.failedReason,
  });
});
```

### 11.6 Design guidelines for jobs

- Make jobs **idempotent**: running twice must not double-charge or double-send. Use a unique business key (for example `jobId: \`welcome-${user.id}\``) to dedupe.
- Keep payloads small: pass IDs, not whole objects.
- Set sensible retry limits; send permanently failed jobs to a dead letter review.
- Monitor queue depth. Growing backlog means you need more workers. Bull Board gives a dashboard:

```js
import { createBullBoard } from '@bull-board/api';
import { BullMQAdapter } from '@bull-board/api/bullMQAdapter';
import { ExpressAdapter } from '@bull-board/express';

const serverAdapter = new ExpressAdapter();
serverAdapter.setBasePath('/admin/queues');
createBullBoard({ queues: [new BullMQAdapter(emailQueue)], serverAdapter });
app.use('/admin/queues', requireAdmin, serverAdapter.getRouter()); // protect it!
```

---

## 12. CDN and Static Assets

A **CDN** (Cloudflare, CloudFront, Fastly, Bunny) caches content at edge locations close to users. It cuts latency, offloads bandwidth, and absorbs traffic spikes and some attacks.

```
User (Tokyo) -> CDN edge (Tokyo) --cache hit--> response in ~20 ms
                      | cache miss
                      v
                Origin (Express, Virginia)
```

### 12.1 Do not serve heavy static files from Node

```js
// Acceptable for small apps and development
app.use(express.static('public', { maxAge: '1d', etag: true }));
```

In production, put static files on object storage + CDN (S3 + CloudFront) or let nginx serve them.

### 12.2 Cache-friendly assets: fingerprinting

Build tools produce filenames with content hashes (`app.3f9a1c.js`). Because the name changes when content changes, you can cache forever:

```
Cache-Control: public, max-age=31536000, immutable
```

HTML entry pages should be revalidated: `Cache-Control: no-cache` (still allows 304 responses).

### 12.3 Cache API responses at the CDN

```js
app.get('/api/catalog', async (req, res) => {
  // s-maxage applies to shared caches (CDN); max-age applies to browsers
  res.set('Cache-Control', 'public, max-age=0, s-maxage=300, stale-while-revalidate=60');
  res.set('Vary', 'Accept-Encoding');
  res.json(await getCatalog());
});
```

Never let a CDN cache personalized responses publicly. Use `Cache-Control: private` or `no-store` for user-specific data, and be careful with `Vary`.

### 12.4 Purge on change

When content changes before TTL, call the CDN purge API (for example CloudFront invalidation, Cloudflare purge by tag) from the write path or a queue job.

### 12.5 Offload uploads

Do not stream user uploads through your Express servers if you can avoid it. Issue a **pre-signed URL** so the browser uploads straight to S3:

```js
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

const s3 = new S3Client({ region: process.env.AWS_REGION });

app.post('/uploads/sign', requireAuth, async (req, res) => {
  const key = `uploads/${req.user.sub}/${crypto.randomUUID()}.jpg`;
  const url = await getSignedUrl(
    s3,
    new PutObjectCommand({ Bucket: process.env.BUCKET, Key: key, ContentType: 'image/jpeg' }),
    { expiresIn: 60 }
  );
  res.json({ url, key });
});
```

---

## 13. Load Testing

Test with realistic traffic before launch, and after every significant change.

### 13.1 autocannon

```bash
npx autocannon -c 100 -d 20 http://localhost:3000/api/products
# -c 100 connections, -d 20 seconds
```

Sample output:

```
Running 20s test @ http://localhost:3000/api/products
100 connections

┌─────────┬──────┬──────┬───────┬──────┬─────────┬─────────┬───────┐
│ Stat    │ 2.5% │ 50%  │ 97.5% │ 99%  │ Avg     │ Stdev   │ Max   │
├─────────┼──────┼──────┼───────┼──────┼─────────┼─────────┼───────┤
│ Latency │ 3 ms │ 5 ms │ 12 ms │ 18ms │ 5.7 ms  │ 3.1 ms  │ 95 ms │
└─────────┴──────┴──────┴───────┴──────┴─────────┴─────────┴───────┘
Req/Sec: avg 17,200   |   344k requests in 20.02s
```

### 13.2 k6 (scripted scenarios)

```js
// load.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 50 },   // ramp up
    { duration: '1m', target: 50 },    // hold
    { duration: '10s', target: 0 },    // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<300'],  // 95% under 300 ms
    http_req_failed: ['rate<0.01'],    // under 1% errors
  },
};

export default function () {
  const res = http.get('http://localhost:3000/api/products');
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

```bash
k6 run load.js
```

### 13.3 Load test tips

- Test against a production-like environment (same DB size, same network hops).
- Watch the whole system: app CPU, event loop lag, DB connections, Redis, memory.
- Look for the **knee**: the load at which latency suddenly rises. That is your capacity.
- Run a soak test (hours at moderate load) to catch memory leaks.

### 13.4 Production setup checklist

```js
import express from 'express';
import compression from 'compression';
import helmet from 'helmet';

const app = express();
app.disable('x-powered-by');
app.set('trust proxy', 1);
app.set('etag', 'strong');

app.use(helmet());
app.use(compression());
app.use(express.json({ limit: '100kb' }));   // cap body size to bound memory and CPU
// NODE_ENV=production enables view caching and less verbose errors in Express
```

Always run with `NODE_ENV=production`; in Express this enables view template caching and makes error output terser, and many libraries switch to faster code paths.

---

## Quick Cheat Sheet

| Goal | Tool / Technique | Snippet |
|---|---|---|
| Smaller responses | compression / nginx gzip | `app.use(compression())` |
| Do not block loop | async APIs, worker threads | `await readFile()` |
| Parallel I/O | Promise.all | `await Promise.all([a(), b()])` |
| Outbound timeouts | AbortSignal | `fetch(url, { signal: AbortSignal.timeout(3000) })` |
| Browser/CDN caching | Cache-Control, ETag | `res.set('Cache-Control','public, max-age=60')` |
| Shared cache | Redis | `redis.set(k, v, { EX: 60 })` |
| DB speed | Pool + indexes | `new pg.Pool({ max: 10 })` |
| Release clients | finally block | `client.release()` |
| Stateless app | Redis sessions, S3, JWT | `new RedisStore({ client })` |
| Use all cores | cluster / PM2 | `pm2 start app.js -i max` |
| Zero-downtime reload | PM2 reload | `pm2 reload api` |
| Scale out | Load balancer + replicas | nginx `upstream` |
| Health probes | /healthz, /readyz | return 200 / 503 |
| Slow work | BullMQ queue | `queue.add('job', data)` -> `202` |
| Static assets | CDN + immutable | `max-age=31536000, immutable` |
| Profile | clinic, --inspect, event loop delay | `clinic doctor -- node app.js` |
| Load test | autocannon, k6 | `npx autocannon -c 100 -d 20 URL` |

Rules of thumb:

- Measure, then optimize the biggest bottleneck.
- Stateless app + shared Redis/DB = easy horizontal scaling.
- Total DB connections = instances x workers x pool size.
- Always `release()` pooled clients and always set timeouts.

---

## Practice Questions

**1. Why is `fs.readFileSync` inside a route handler harmful, even though it works in testing?**

<details>
<summary>Answer</summary>

It blocks the single-threaded event loop while the file is read. During that time no other request can be processed, so latency rises for every user under concurrency. Use `fs.promises.readFile` (or streams) instead.
</details>

**2. What is the difference between latency and throughput?**

<details>
<summary>Answer</summary>

Latency is the time one request takes to complete; throughput is the number of requests completed per unit time. A system can have high throughput with poor tail latency, so track both along with percentiles (p95/p99).
</details>

**3. Why can't you store sessions in a plain JavaScript object when you run the app with cluster or behind a load balancer?**

<details>
<summary>Answer</summary>

Each worker or instance has its own memory, so a session created in one is invisible to the others, and the next request may land elsewhere. Use a shared store such as Redis, or stateless tokens such as JWT.
</details>

**4. You run 4 servers, each with 4 cluster workers and a pg pool of `max: 10`. Postgres allows 100 connections. What goes wrong and how do you fix it?**

<details>
<summary>Answer</summary>

Potential connections = 4 x 4 x 10 = 160, which exceeds 100, causing "too many clients" errors. Reduce `max` (for example to 5, giving 80), raise the database limit, or place PgBouncer in front to multiplex connections.
</details>

**5. When does clustering NOT improve performance?**

<details>
<summary>Answer</summary>

When the bottleneck is not CPU in the Node process, for example a slow database, a slow external API, or network bandwidth. More workers add more DB connections and can make things worse. Profile first.
</details>

**6. How does `pm2 reload` differ from `pm2 restart`?**

<details>
<summary>Answer</summary>

`reload` (cluster mode) restarts workers one at a time, starting a new one before killing the old, so there is no downtime. `restart` kills and starts all processes, causing a brief outage.
</details>

**7. Why return `202 Accepted` and use a queue for sending emails after signup?**

<details>
<summary>Answer</summary>

The request does not need to wait for slow, failure-prone work. A queue gives fast responses, automatic retries with backoff, concurrency control, and survives crashes because jobs are persisted in Redis. The worker can be scaled independently.
</details>

**8. What makes a background job idempotent, and why does it matter?**

<details>
<summary>Answer</summary>

Running it multiple times has the same effect as running once. Retries and at-least-once delivery mean a job may execute more than once; without idempotency you could send duplicate emails or charge twice. Use unique job IDs or check state before acting.
</details>

**9. Explain `Cache-Control: public, max-age=0, s-maxage=300, stale-while-revalidate=60`.**

<details>
<summary>Answer</summary>

Browsers must revalidate immediately (`max-age=0`), but shared caches such as a CDN may serve the response for 300 seconds (`s-maxage`). After expiry the CDN may serve a stale copy for up to 60 more seconds while it refreshes in the background.
</details>

**10. How do you detect that the event loop is being blocked in production?**

<details>
<summary>Answer</summary>

Measure event loop delay with `perf_hooks.monitorEventLoopDelay` (export p99/max to metrics), watch for latency spikes across all routes simultaneously, and use CPU profiles or flame graphs (`--inspect`, clinic flame) to find the synchronous code responsible.
</details>
