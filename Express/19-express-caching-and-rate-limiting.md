# Express Caching and Rate Limiting

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Cache and Why Limit](#1-why-cache-and-why-limit)
2. [HTTP Caching Basics: Cache-Control](#2-http-caching-basics-cache-control)
3. [Validation Caching: ETag and Last-Modified](#3-validation-caching-etag-and-last-modified)
4. [Caching Static Files and API Responses in Express](#4-caching-static-files-and-api-responses-in-express)
5. [In-Memory Caching](#5-in-memory-caching)
6. [Redis Cache-Aside](#6-redis-cache-aside)
7. [Cache Invalidation](#7-cache-invalidation)
8. [Cache Stampede and Other Pitfalls](#8-cache-stampede-and-other-pitfalls)
9. [Rate Limiting with express-rate-limit](#9-rate-limiting-with-express-rate-limit)
10. [Redis Store for Distributed Rate Limiting](#10-redis-store-for-distributed-rate-limiting)
11. [Rate Limiting Algorithms](#11-rate-limiting-algorithms)
12. [Throttling and Slowing Down](#12-throttling-and-slowing-down)
13. [Designing Limits for Real APIs](#13-designing-limits-for-real-apis)
14. [Putting It Together](#14-putting-it-together)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. Why Cache and Why Limit

**Caching** stores the result of expensive work so repeated requests are cheap: faster responses, lower database and CPU load, lower cost, better resilience under traffic spikes.

**Rate limiting** restricts how many requests a client may make in a time window: protects against abuse, brute-force login attempts, scraping, accidental client loops, and noisy neighbours, and keeps costs predictable.

They are related: both shield your backend from load. They live at several layers:

```
Browser cache -> CDN / reverse proxy cache -> Express (in-memory / Redis cache) -> Database
          Rate limit at: CDN/WAF -> reverse proxy -> Express middleware -> per-user/per-key business limits
```

The best place to do each is **as early (as close to the client) as possible**, with Express middleware as the application-aware layer.

The old joke: *there are only two hard things in computer science: cache invalidation and naming things.* This note spends time on invalidation for a reason.

---

## 2. HTTP Caching Basics: Cache-Control

HTTP has caching built in. Browsers, CDNs and proxies obey response headers, and a correct header can eliminate requests entirely.

### 2.1 Cache-Control directives

```http
Cache-Control: public, max-age=3600
```

| Directive | Meaning |
|---|---|
| `max-age=N` | Fresh for N seconds in any cache; no need to ask the server |
| `s-maxage=N` | Like `max-age` but only for shared caches (CDNs/proxies); overrides `max-age` there |
| `public` | May be stored by shared caches (CDN) |
| `private` | Only the end user's browser may store it (user-specific data) |
| `no-cache` | May be stored, but must be **revalidated** with the server before each reuse |
| `no-store` | Never store at all (sensitive data) |
| `must-revalidate` | Once stale, must revalidate; do not serve stale |
| `immutable` | Will never change during its freshness lifetime; do not revalidate on reload |
| `stale-while-revalidate=N` | May serve stale for N seconds while refreshing in the background |
| `stale-if-error=N` | May serve stale for N seconds if the origin is erroring |

Common mix-ups: `no-cache` does **not** mean "do not cache" (that is `no-store`). It means "cache but always revalidate".

### 2.2 Setting headers in Express

```js
import express from 'express';

const app = express();

app.get('/api/products', async (req, res) => {
  const products = await listProducts();
  res.set('Cache-Control', 'public, max-age=60, stale-while-revalidate=300');
  res.json(products);
});

app.get('/api/me', requireAuth, (req, res) => {
  res.set('Cache-Control', 'private, no-cache');   // user-specific; revalidate each time
  res.json(req.user);
});

app.get('/api/account/statement', requireAuth, (req, res) => {
  res.set('Cache-Control', 'no-store');            // sensitive
  res.json(statement);
});
```

Output header check:

```bash
$ curl -I localhost:3000/api/products
HTTP/1.1 200 OK
Cache-Control: public, max-age=60, stale-while-revalidate=300
ETag: W/"3a2-5Zr1..."
Content-Type: application/json; charset=utf-8
```

### 2.3 A small helper middleware

```js
export const cacheControl = (value) => (req, res, next) => {
  if (req.method === 'GET' || req.method === 'HEAD') res.set('Cache-Control', value);
  next();
};

app.use('/api/catalog', cacheControl('public, max-age=300'));
app.use('/api/account', cacheControl('private, no-store'));
```

### 2.4 The Vary header

If the response depends on a request header (language, encoding, auth), tell caches via `Vary`, otherwise a CDN might serve a French page to an English user.

```js
res.vary('Accept-Language');          // appends to the Vary header
res.vary('Accept-Encoding');
// Vary: Accept-Language, Accept-Encoding
```

Avoid `Vary: Cookie` on public caches, it fragments the cache. Mark personalised responses `private`.

### 2.5 Defaults to know

- Express sets `ETag` automatically (weak ETags) for most `res.send`/`res.json` responses.
- Express does **not** set `Cache-Control` for dynamic responses. Browsers may then apply heuristic caching based on `Last-Modified`. Always set explicit headers for anything that matters.
- Responses to POST/PUT/DELETE are not cached by default.

### 2.6 Cache busting for static assets

Fingerprint filenames (`app.3f9c2e.js`), then cache them for a year with `immutable`. A new deploy changes the filename, so a new URL gets fetched. HTML pages that reference them should use short or `no-cache` policies.

---

## 3. Validation Caching: ETag and Last-Modified

When a cached copy is stale (or `no-cache`), the client can ask "has it changed?" instead of downloading everything. The server answers `304 Not Modified` with no body if unchanged.

### 3.1 The flow

1. First request: server returns `200`, a body and `ETag: "abc123"`.
2. Later request: browser sends `If-None-Match: "abc123"`.
3. Server compares: same -> `304 Not Modified` (no body); different -> `200` with the new body and ETag.

```
GET /api/products                    -> 200  ETag: W/"3a2-5Zr1"  (body 12 KB)
GET /api/products  If-None-Match: W/"3a2-5Zr1"  -> 304  (no body)
```

`Last-Modified` / `If-Modified-Since` works the same way with timestamps (one-second resolution), while ETags are content-based and more precise.

### 3.2 Express does ETag for you

`res.send()` and `res.json()` compute a hash of the body and add `ETag`. If the request has a matching `If-None-Match`, Express automatically responds `304`. The saving is bandwidth, **not** server work: the handler still ran and built the body to hash it.

```js
app.set('etag', 'strong');    // 'weak' (default), 'strong', false, or a custom function
// app.set('etag', false);    // disable

app.set('etag', (body, encoding) => customHash(body));  // custom function
```

Test:

```bash
$ curl -i localhost:3000/api/products
HTTP/1.1 200 OK
ETag: W/"2f3-8bD..."

$ curl -i -H 'If-None-Match: W/"2f3-8bD..."' localhost:3000/api/products
HTTP/1.1 304 Not Modified
ETag: W/"2f3-8bD..."
```

### 3.3 Cheaper conditional requests: skip the work

To avoid doing the expensive work, derive the ETag from something cheap (a version number or `updated_at`) **before** building the body, and use `req.fresh`:

```js
app.get('/api/articles/:id', async (req, res) => {
  const meta = await db.article.findUnique({
    where: { id: Number(req.params.id) },
    select: { updatedAt: true },
  });
  if (!meta) return res.sendStatus(404);

  res.set({
    'Cache-Control': 'public, max-age=0, must-revalidate',
    'Last-Modified': meta.updatedAt.toUTCString(),
    ETag: `"article-${req.params.id}-${meta.updatedAt.getTime()}"`,
  });

  if (req.fresh) return res.status(304).end();   // checks If-None-Match / If-Modified-Since against those headers

  const article = await db.article.findUnique({ where: { id: Number(req.params.id) }, include: { author: true } });
  res.json(article);
});
```

`req.fresh` is true when the client's cache is still valid based on the response headers you already set on `res`. Only a cheap query ran for the 304 case.

### 3.4 Conditional requests for writes (optimistic concurrency)

ETags also prevent lost updates. The client sends `If-Match` with PUT; if the resource changed meanwhile, respond `412 Precondition Failed`.

```js
app.put('/api/articles/:id', express.json(), async (req, res) => {
  const current = await db.article.findUnique({ where: { id: Number(req.params.id) } });
  const currentTag = `"v${current.version}"`;

  if (req.get('If-Match') && req.get('If-Match') !== currentTag) {
    return res.status(412).json({ error: 'Resource changed; refetch and retry' });
  }
  // update and bump version...
});
```

### 3.5 Compression interaction

When compression is on, ETags are computed on the uncompressed body; many servers add a suffix (`-gzip`) for compressed variants. Use `Vary: Accept-Encoding` (the `compression` middleware does this).

---

## 4. Caching Static Files and API Responses in Express

### 4.1 `express.static` options

```js
import path from 'node:path';

app.use(express.static(path.join(import.meta.dirname, 'public'), {
  maxAge: '1y',            // Cache-Control: public, max-age=31536000
  immutable: true,         // adds immutable
  etag: true,
  lastModified: true,
  index: false,
  setHeaders(res, filePath) {
    if (filePath.endsWith('.html')) {
      res.setHeader('Cache-Control', 'no-cache');   // HTML must revalidate
    }
  },
}));
```

Typical policy:

| Asset | Header |
|---|---|
| Fingerprinted JS/CSS/images (`app.3f9c.js`) | `public, max-age=31536000, immutable` |
| HTML pages | `no-cache` (revalidate each time) |
| Un-fingerprinted images | `public, max-age=86400` |
| API (public read-only lists) | `public, max-age=30, stale-while-revalidate=120` |
| API (user-specific) | `private, no-cache` |
| Auth endpoints, statements | `no-store` |

### 4.2 CDN in front

Set `s-maxage` for CDN lifetime separately from browsers:

```js
res.set('Cache-Control', 'public, max-age=60, s-maxage=600, stale-while-revalidate=60');
```

CDNs such as Cloudflare, CloudFront and Fastly can then absorb most of the read traffic. Purge/invalidate through their APIs when data changes, or version URLs.

### 4.3 What not to cache publicly

- Responses with `Set-Cookie` or personalised data.
- Anything behind `Authorization` unless explicitly `private` for the browser.
- Error responses (or only with very short lifetimes).

---

## 5. In-Memory Caching

Store computed values in your process's memory. It is the fastest cache (no network), but it is **per process**: each instance has its own copy, and it dies on restart.

### 5.1 A bare-bones Map with TTL

```js
class TtlCache {
  #store = new Map();

  constructor(defaultTtlMs = 60_000, maxEntries = 1000) {
    this.defaultTtlMs = defaultTtlMs;
    this.maxEntries = maxEntries;
  }

  get(key) {
    const entry = this.#store.get(key);
    if (!entry) return undefined;
    if (entry.expires <= Date.now()) {
      this.#store.delete(key);
      return undefined;
    }
    // refresh recency for LRU (Map preserves insertion order)
    this.#store.delete(key);
    this.#store.set(key, entry);
    return entry.value;
  }

  set(key, value, ttlMs = this.defaultTtlMs) {
    if (this.#store.size >= this.maxEntries) {
      const oldest = this.#store.keys().next().value;   // evict least recently used
      this.#store.delete(oldest);
    }
    this.#store.set(key, { value, expires: Date.now() + ttlMs });
  }

  delete(key) { this.#store.delete(key); }
  clear() { this.#store.clear(); }
  get size() { return this.#store.size; }
}

export const cache = new TtlCache(30_000, 500);
```

Without a size bound a Map is a memory leak waiting to happen. Always cap entries and set TTLs.

### 5.2 Caching middleware for GET responses

```js
export function cacheResponse(ttlMs = 30_000) {
  return (req, res, next) => {
    if (req.method !== 'GET') return next();

    const key = `${req.originalUrl}`;     // include anything the response varies by (user id, language)
    const hit = cache.get(key);
    if (hit) {
      res.set('X-Cache', 'HIT');
      return res.status(hit.status).set(hit.headers).send(hit.body);
    }

    // Capture the response body
    const originalJson = res.json.bind(res);
    res.json = (body) => {
      if (res.statusCode === 200) {
        cache.set(key, { status: 200, headers: { 'Content-Type': 'application/json; charset=utf-8' }, body: JSON.stringify(body) }, ttlMs);
      }
      res.set('X-Cache', 'MISS');
      return originalJson(body);
    };
    next();
  };
}

app.get('/api/products', cacheResponse(30_000), async (req, res) => {
  res.json(await listProducts());
});
```

```
$ curl -i localhost:3000/api/products | grep X-Cache
X-Cache: MISS
$ curl -i localhost:3000/api/products | grep X-Cache
X-Cache: HIT
```

**Include the user in the key** for personalised responses (`${req.user.id}:${req.originalUrl}`), otherwise users see each other's data, a serious leak.

### 5.3 Libraries

| Library | Notes |
|---|---|
| `lru-cache` | The standard LRU with TTL, max size, size calculation, `fetchMethod` (built-in stampede protection) |
| `node-cache` | Simple TTL cache |
| `memoizee`, `p-memoize` | Function memoisation |
| `quick-lru` | Small LRU |

```js
import { LRUCache } from 'lru-cache';

const userCache = new LRUCache({
  max: 500,                      // entries
  ttl: 60_000,                   // ms
  allowStale: false,
  updateAgeOnGet: false,
  fetchMethod: async (id, staleValue, { signal }) => {
    return db.user.findUnique({ where: { id: Number(id) } });   // called on miss, deduplicates concurrent calls
  },
});

app.get('/api/users/:id', async (req, res) => {
  const user = await userCache.fetch(req.params.id);   // concurrent misses share one DB call
  if (!user) return res.sendStatus(404);
  res.json(user);
});
```

### 5.4 When in-memory is right (and wrong)

Good for: small, hot, rarely-changing data (config, feature flags, country lists), per-request memoisation, a first-level (L1) cache in front of Redis.

Problems:

- **Inconsistency across instances**: invalidating on instance A does not affect B.
- **Cold starts**: every deploy or restart empties it.
- **Memory pressure**: competes with your app's heap, causes GC pauses.
- **No sharing** between cluster workers.

For multi-instance deployments, use Redis (next section), perhaps with a short-lived in-memory L1 in front.

---

## 6. Redis Cache-Aside

**Cache-aside** (lazy loading) is the most common pattern:

1. Look in the cache.
2. **Hit**: return it.
3. **Miss**: load from the database, **store** in the cache with a TTL, return it.

The application owns the logic; the cache is a dumb key-value store.

### 6.1 Setup

```bash
npm install redis
```

```js
// src/redis.js
import { createClient } from 'redis';

export const redis = createClient({ url: process.env.REDIS_URL ?? 'redis://localhost:6379' });
redis.on('error', (err) => console.error('Redis error', err.message));   // required, or errors crash the process
await redis.connect();
```

(`ioredis` is a popular alternative with a similar API.)

### 6.2 Basic cache-aside

```js
import { redis } from './redis.js';

async function getProduct(id) {
  const key = `product:${id}`;

  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);              // HIT

  const product = await db.product.findUnique({ where: { id } });   // MISS
  if (product) {
    await redis.set(key, JSON.stringify(product), { EX: 300 });     // TTL 300 s
  }
  return product;
}

app.get('/api/products/:id', async (req, res) => {
  const product = await getProduct(Number(req.params.id));
  if (!product) return res.sendStatus(404);
  res.json(product);
});
```

Redis CLI view:

```
127.0.0.1:6379> GET product:17
"{\"id\":17,\"name\":\"Lamp\",\"price\":2999}"
127.0.0.1:6379> TTL product:17
(integer) 287
```

### 6.3 A reusable helper

```js
export async function cached(key, ttlSeconds, loader) {
  try {
    const hit = await redis.get(key);
    if (hit !== null) return JSON.parse(hit);
  } catch (err) {
    logger.warn({ err, key }, 'cache read failed, falling back to source');   // cache must never take the app down
  }

  const value = await loader();

  if (value !== undefined) {
    redis.set(key, JSON.stringify(value), { EX: ttlSeconds }).catch((err) =>
      logger.warn({ err, key }, 'cache write failed'));        // do not await: don't slow the response
  }
  return value;
}

// usage
const top = await cached('products:top10', 120, () => db.product.findMany({ orderBy: { sales: 'desc' }, take: 10 }));
```

Key principle: **the cache is an optimisation, never a dependency**. If Redis is down, fall back to the database (watch that the database can handle the load, or use a circuit breaker).

### 6.4 Negative caching

Cache "not found" briefly so repeated lookups of missing ids do not hit the database each time (also prevents cache-penetration attacks):

```js
const NULL_SENTINEL = '__null__';

const raw = await redis.get(key);
if (raw === NULL_SENTINEL) return null;
if (raw) return JSON.parse(raw);

const row = await db.product.findUnique({ where: { id } });
await redis.set(key, row ? JSON.stringify(row) : NULL_SENTINEL, { EX: row ? 300 : 30 });   // short TTL for misses
```

### 6.5 Key design

- Namespaced and readable: `app:env:entity:id:variant`, for example `shop:prod:product:17:v2`.
- Include everything the value depends on: `user:42:cart`, `products:list:page=2&sort=price`.
- Version the schema: bump `v2` when the cached shape changes, so old entries are ignored.
- Hash long or unordered query strings: `products:list:${sha1(JSON.stringify(sortedQuery))}`.
- Keep values reasonably small (KBs). Large blobs hurt Redis latency.

### 6.6 Other data structures

```js
// Hash: partial updates without re-serialising
await redis.hSet('user:42', { name: 'Asha', plan: 'pro' });
await redis.hGetAll('user:42');            // { name: 'Asha', plan: 'pro' }
await redis.expire('user:42', 600);

// Counters
await redis.incr('stats:views:article:9');

// Sorted set leaderboards, sets for tags, lists for queues, streams for events

// Pipelining many gets
const values = await redis.mGet(['product:1', 'product:2', 'product:3']);
```

### 6.7 Other caching strategies

| Strategy | How | Good for | Risk |
|---|---|---|---|
| **Cache-aside** | App reads cache, loads on miss | General purpose | Stale data until TTL/invalidation |
| **Read-through** | Cache layer loads from DB itself | Libraries like `lru-cache` fetchMethod | Needs a smart cache |
| **Write-through** | Write to cache and DB together | Read-heavy, need fresh cache | Write latency; caches never-read data |
| **Write-behind (write-back)** | Write to cache, flush to DB asynchronously | High write throughput (counters) | Data loss if cache dies |
| **Refresh-ahead** | Refresh hot keys before they expire | Predictable hot data | Wasted work on unused keys |

### 6.8 Redis configuration for caching

Set a memory limit and an eviction policy so Redis does not run out of memory:

```
maxmemory 512mb
maxmemory-policy allkeys-lru     # evict least recently used keys when full (use volatile-lru if only keys with TTL may be evicted)
```

Never rely on Redis as the only copy of important data when used as a cache.

---

## 7. Cache Invalidation

Strategies, from simplest to most precise.

### 7.1 TTL only

Accept staleness up to N seconds. Simple and robust: pick TTLs based on how stale users can tolerate (seconds for prices, minutes for catalogues, hours for static reference data). Add **jitter** so many keys do not expire at the same moment:

```js
const ttl = 300 + Math.floor(Math.random() * 60);   // 300 to 359 seconds
```

### 7.2 Delete on write (the default advice)

After you change data, delete the cache entry; the next read repopulates it.

```js
app.put('/api/products/:id', requireAdmin, express.json(), async (req, res) => {
  const id = Number(req.params.id);
  const product = await db.product.update({ where: { id }, data: req.body });

  await redis.del(`product:${id}`);              // invalidate the entity
  await redis.del('products:top10');             // and any list that includes it
  res.json(product);
});
```

Prefer **delete over update** of the cached value: updating risks races and storing a differently-shaped value than readers produce.

### 7.3 Race condition to know

Sequence: reader misses and loads old value; writer updates DB and deletes key; reader (slow) writes the old value to the cache. Result: stale data until TTL. Mitigations: keep TTLs finite, use versioned keys, or do a delayed second delete ("double delete") after a short wait, or compare versions on write.

### 7.4 Tags and key groups

Lists depend on many entities. Track which keys belong to a group:

```js
async function cacheWithTags(key, value, ttl, tags) {
  const multi = redis.multi();
  multi.set(key, JSON.stringify(value), { EX: ttl });
  for (const tag of tags) {
    multi.sAdd(`tag:${tag}`, key);
    multi.expire(`tag:${tag}`, ttl + 60);
  }
  await multi.exec();
}

async function invalidateTag(tag) {
  const keys = await redis.sMembers(`tag:${tag}`);
  if (keys.length) await redis.del(keys);
  await redis.del(`tag:${tag}`);
}

// usage
await cacheWithTags('products:category=lamps', list, 300, ['products', 'category:lamps']);
await invalidateTag('category:lamps');       // when a lamp changes
```

### 7.5 Namespace versioning (cheap bulk invalidation)

Put a version number in the key. Bumping the version orphans every old key (they expire by TTL):

```js
async function nsKey(ns, rest) {
  const v = (await redis.get(`ver:${ns}`)) ?? '1';
  return `${ns}:v${v}:${rest}`;
}
async function invalidateNamespace(ns) {
  await redis.incr(`ver:${ns}`);
}

const key = await nsKey('products', 'list:page=1');
// after any product change: await invalidateNamespace('products');
```

### 7.6 Avoid `KEYS` in production

`KEYS pattern` blocks Redis while scanning everything. Use `SCAN` with `MATCH` and `COUNT`, or better, the tag/namespace techniques above:

```js
for await (const key of redis.scanIterator({ MATCH: 'product:*', COUNT: 200 })) {
  await redis.del(key);
}
```

### 7.7 Event-driven invalidation

In microservices, publish "product changed" events (Redis Pub/Sub, Kafka, SNS); each service evicts its own caches (including per-instance in-memory ones):

```js
// Publisher
await redis.publish('cache:invalidate', JSON.stringify({ type: 'product', id }));

// Every instance
const sub = redis.duplicate();
await sub.connect();
await sub.subscribe('cache:invalidate', (message) => {
  const { type, id } = JSON.parse(message);
  localCache.delete(`${type}:${id}`);
});
```

### 7.8 HTTP-level invalidation

Browsers cannot be purged; rely on short `max-age` with revalidation (`ETag`), or fingerprinted URLs. For CDNs, call the purge API or use surrogate keys/tags (`Surrogate-Key`/`Cache-Tag` headers) to purge groups.

---

## 8. Cache Stampede and Other Pitfalls

### 8.1 Stampede (thundering herd)

When a hot key expires, hundreds of concurrent requests all miss and hit the database simultaneously.

**Fix 1: in-process request coalescing** (share the in-flight promise):

```js
const inflight = new Map();

export function coalesce(key, loader) {
  if (inflight.has(key)) return inflight.get(key);
  const p = loader().finally(() => inflight.delete(key));
  inflight.set(key, p);
  return p;
}

const value = await coalesce(`product:${id}`, () => cached(`product:${id}`, 300, () => loadProduct(id)));
```

**Fix 2: distributed lock** so only one instance recomputes:

```js
async function cachedWithLock(key, ttl, loader) {
  const hit = await redis.get(key);
  if (hit) return JSON.parse(hit);

  const lockKey = `lock:${key}`;
  const token = crypto.randomUUID();
  const gotLock = await redis.set(lockKey, token, { NX: true, PX: 10_000 });   // only one wins, auto-expires

  if (gotLock) {
    try {
      const value = await loader();
      await redis.set(key, JSON.stringify(value), { EX: ttl });
      return value;
    } finally {
      // release only if we still own it (compare token)
      await redis.eval(
        "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end",
        { keys: [lockKey], arguments: [token] },
      );
    }
  }

  // Others wait briefly and re-check the cache
  for (let i = 0; i < 20; i++) {
    await new Promise((r) => setTimeout(r, 50));
    const v = await redis.get(key);
    if (v) return JSON.parse(v);
  }
  return loader();   // fallback
}
```

**Fix 3: stale-while-revalidate in the app**: store a soft TTL inside the value, serve stale data and refresh in the background. Also TTL jitter and refresh-ahead for known-hot keys.

### 8.2 Other pitfalls

| Pitfall | Description | Fix |
|---|---|---|
| Caching personalised data under a shared key | One user sees another's data | Include user/tenant in the key; use `private` headers |
| Caching errors | A transient 500 gets cached | Only cache successful results |
| Unbounded keys | Query-string permutations create endless entries (cache pollution/DoS) | Whitelist/normalise query params; cap size; eviction policy |
| Serialising big objects | JSON.parse cost dominates | Cache smaller projections, compress, or cache rendered response |
| Stale reads after write | User updates then sees old data | Delete on write; read-your-writes bypass for the author |
| Cache as source of truth | Data loss when evicted | Always have a backing store |
| No metrics | Cannot tell if cache helps | Track hit ratio, latency, evictions |
| Dates/BigInt in JSON | `JSON.parse` returns strings | Revive types after parsing |

### 8.3 Measure hit ratio

```js
import client from 'prom-client';

const cacheOps = new client.Counter({ name: 'cache_operations_total', help: 'Cache hits and misses', labelNames: ['cache', 'result'] });

// in the helper
cacheOps.inc({ cache: 'redis', result: hit ? 'hit' : 'miss' });
```

Hit ratio = hits / (hits + misses). Below about 70% for a read cache usually means poor keys, short TTLs or data that should not be cached. (Metrics are in note 18.)

---

## 9. Rate Limiting with express-rate-limit

```bash
npm install express-rate-limit
```

### 9.1 A global limiter

```js
import express from 'express';
import { rateLimit } from 'express-rate-limit';

const app = express();
app.set('trust proxy', 1);       // IMPORTANT behind nginx/ALB/Cloudflare, otherwise everyone shares the proxy's IP

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,      // 15 minutes
  limit: 100,                    // max requests per window per key (v7+: `limit`; older: `max`)
  standardHeaders: 'draft-7',    // sends RateLimit and RateLimit-Policy headers
  legacyHeaders: false,          // disable X-RateLimit-* headers
  message: { error: 'Too many requests, please try again later.' },
});

app.use(limiter);
```

Responses:

```
HTTP/1.1 200 OK
RateLimit-Policy: 100;w=900
RateLimit: limit=100, remaining=99, reset=899

... after 100 requests ...

HTTP/1.1 429 Too Many Requests
Retry-After: 540
RateLimit: limit=100, remaining=0, reset=540
{"error":"Too many requests, please try again later."}
```

### 9.2 Per-route limiters

Sensitive endpoints deserve tight limits:

```js
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5,
  skipSuccessfulRequests: true,        // only failed attempts count (brute force protection)
  standardHeaders: 'draft-7',
  legacyHeaders: false,
  message: { error: 'Too many login attempts. Try again in 15 minutes.' },
});

const apiLimiter = rateLimit({ windowMs: 60_000, limit: 60, standardHeaders: 'draft-7', legacyHeaders: false });

app.post('/auth/login', loginLimiter, loginHandler);
app.post('/auth/forgot-password', rateLimit({ windowMs: 60 * 60_000, limit: 3 }), forgotHandler);
app.use('/api', apiLimiter);
```

### 9.3 Choosing the key

The default key is the client IP (`req.ip`). Better keys when available:

```js
import { rateLimit, ipKeyGenerator } from 'express-rate-limit';

const userLimiter = rateLimit({
  windowMs: 60_000,
  limit: (req) => (req.user?.plan === 'pro' ? 600 : 60),            // dynamic limits per plan
  keyGenerator: (req) => req.user?.id ?? ipKeyGenerator(req.ip),    // user id if logged in, else IP (handles IPv6 subnets)
  skip: (req) => req.path === '/healthz',                           // exempt routes
  handler: (req, res, next, options) => {
    req.log?.warn({ key: req.user?.id ?? req.ip }, 'rate limit exceeded');
    res.status(options.statusCode).json({
      error: 'rate_limited',
      message: 'Too many requests',
      retryAfterSeconds: Math.ceil(options.windowMs / 1000),
    });
  },
});
```

Notes:

- Use `ipKeyGenerator` (v8) for IPv6 so one user with a /64 block cannot rotate addresses to dodge limits.
- For API keys: `keyGenerator: (req) => req.get('X-Api-Key')`.
- Limit by IP **and** by account for login (to stop both single-source and distributed attacks).

### 9.4 The trust proxy gotcha

Behind a proxy `req.ip` is the proxy unless you set `trust proxy`. If misconfigured, either all users share one bucket (everyone blocked) or attackers spoof `X-Forwarded-For` to evade the limit. Set the exact number of proxy hops (`app.set('trust proxy', 1)`) rather than `true`. express-rate-limit v7+ even validates this and logs warnings.

### 9.5 Default store is per-process memory

The built-in `MemoryStore` counts within one Node process. With multiple instances or restarts, limits are inconsistent (N instances allow N times the limit). Use a shared store for production (next section).

### 9.6 Rate limit headers for clients

Well-behaved APIs tell clients their budget:

| Header | Meaning |
|---|---|
| `RateLimit-Limit` / `RateLimit` | Request quota |
| `RateLimit-Remaining` | Remaining in window |
| `RateLimit-Reset` | Seconds until reset |
| `Retry-After` | Seconds to wait (on 429) |

Clients should back off using `Retry-After` and exponential delay with jitter.

---

## 10. Redis Store for Distributed Rate Limiting

```bash
npm install rate-limit-redis redis
```

```js
import { rateLimit } from 'express-rate-limit';
import { RedisStore } from 'rate-limit-redis';
import { redis } from './redis.js';

export const apiLimiter = rateLimit({
  windowMs: 60_000,
  limit: 100,
  standardHeaders: 'draft-7',
  legacyHeaders: false,
  store: new RedisStore({
    sendCommand: (...args) => redis.sendCommand(args),   // node-redis v4/v5
    prefix: 'rl:api:',
  }),
  passOnStoreError: true,       // fail OPEN if Redis is down (availability over strictness); default is fail closed
});

app.use('/api', apiLimiter);
```

With `ioredis`:

```js
store: new RedisStore({ sendCommand: (command, ...args) => ioredis.call(command, ...args) })
```

Important details:

- Give **each limiter its own store instance and prefix**. Sharing one store between limiters mixes counters.
- Decide **fail-open vs fail-closed** when Redis is unavailable. Public APIs generally fail open (`passOnStoreError: true`) but login throttling may fail closed.
- Counters use `INCR` plus `PEXPIRE`, atomic in a Lua script, so they are accurate across instances.
- Redis keys expire automatically at the end of the window.
- Latency: each request adds a Redis round trip (sub-millisecond on the same network). Put the limiter **after** cheap rejections (health, static) and **before** expensive work (body parsing of large uploads, auth DB lookups, handlers).
- For very high throughput, combine a local in-memory limiter (cheap first gate) with Redis (accurate second gate).

Order of middleware:

```js
app.use(requestId);
app.use(helmet());
app.use('/api', apiLimiter);          // before body parsing and auth so abusive traffic is cheap to reject
app.use(express.json({ limit: '100kb' }));
app.use('/api', authenticate);
app.use('/api', userLimiter);         // second limiter by user after auth identifies them
```

---

## 11. Rate Limiting Algorithms

`express-rate-limit` implements a **fixed window** counter. Others trade complexity for smoother behaviour.

### 11.1 Fixed window

Count requests in discrete windows (for example each minute). Reset the counter at the boundary.

```
window 12:00:00-12:00:59: limit 100
```

- Simple, cheap (one counter per key).
- **Boundary burst problem**: 100 requests at 12:00:59 and 100 more at 12:01:00 means 200 in two seconds, double the intended rate.

Redis implementation:

```js
async function fixedWindow(key, limit, windowSec) {
  const bucket = `${key}:${Math.floor(Date.now() / 1000 / windowSec)}`;
  const count = await redis.incr(bucket);
  if (count === 1) await redis.expire(bucket, windowSec);
  return { allowed: count <= limit, remaining: Math.max(0, limit - count) };
}
```

### 11.2 Sliding window log

Store a timestamp for each request; count those within the last N seconds.

```
now = 12:00:30  -> count requests since 11:59:30
```

- Exact, no boundary burst.
- Memory heavy: O(requests) per key.

Redis sorted-set implementation (atomic with a Lua script):

```js
const SLIDING_LOG = `
  local key = KEYS[1]
  local now = tonumber(ARGV[1])
  local window = tonumber(ARGV[2])
  local limit = tonumber(ARGV[3])
  local member = ARGV[4]

  redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
  local count = redis.call('ZCARD', key)
  if count < limit then
    redis.call('ZADD', key, now, member)
    redis.call('PEXPIRE', key, window)
    return {1, limit - count - 1}
  end
  return {0, 0}
`;

async function slidingLog(key, limit, windowMs) {
  const now = Date.now();
  const [allowed, remaining] = await redis.eval(SLIDING_LOG, {
    keys: [`rl:log:${key}`],
    arguments: [String(now), String(windowMs), String(limit), `${now}:${crypto.randomUUID()}`],
  });
  return { allowed: allowed === 1, remaining };
}
```

### 11.3 Sliding window counter (approximation)

Keep counters for the current and previous fixed windows and weight the previous one by how much of it still overlaps:

```
estimated = current + previous * (1 - elapsedFractionOfCurrentWindow)
```

Example: limit 100/min; previous minute had 80 requests, current has 30, we are 25% into the current minute: `30 + 80 * 0.75 = 90` so allow.

- Very cheap (two counters), smooths the boundary problem, about 99% accurate in practice (Cloudflare uses this).

```js
async function slidingCounter(key, limit, windowSec) {
  const nowSec = Date.now() / 1000;
  const current = Math.floor(nowSec / windowSec);
  const elapsed = (nowSec % windowSec) / windowSec;

  const [prev, curr] = await redis.mGet([`${key}:${current - 1}`, `${key}:${current}`]);
  const estimated = Number(curr ?? 0) + Number(prev ?? 0) * (1 - elapsed);

  if (estimated >= limit) return { allowed: false };

  const count = await redis.incr(`${key}:${current}`);
  if (count === 1) await redis.expire(`${key}:${current}`, windowSec * 2);
  return { allowed: true, remaining: Math.floor(limit - estimated - 1) };
}
```

### 11.4 Token bucket

A bucket holds up to `capacity` tokens; tokens refill at `rate` per second; each request consumes one. Allows **bursts** up to the capacity while enforcing a long-term average rate.

```
capacity 10, refill 2/sec: a client can burst 10 requests, then ~2/sec.
```

Atomic Redis implementation:

```js
const TOKEN_BUCKET = `
  local key = KEYS[1]
  local capacity = tonumber(ARGV[1])
  local refillPerSec = tonumber(ARGV[2])
  local now = tonumber(ARGV[3])      -- milliseconds
  local cost = tonumber(ARGV[4])

  local data = redis.call('HMGET', key, 'tokens', 'ts')
  local tokens = tonumber(data[1]) or capacity
  local ts = tonumber(data[2]) or now

  local elapsed = math.max(0, now - ts) / 1000
  tokens = math.min(capacity, tokens + elapsed * refillPerSec)

  local allowed = 0
  if tokens >= cost then
    tokens = tokens - cost
    allowed = 1
  end

  redis.call('HSET', key, 'tokens', tokens, 'ts', now)
  redis.call('PEXPIRE', key, math.ceil(capacity / refillPerSec * 1000) * 2)
  return {allowed, math.floor(tokens)}
`;

export async function tokenBucket(key, capacity, refillPerSec, cost = 1) {
  const [allowed, remaining] = await redis.eval(TOKEN_BUCKET, {
    keys: [`rl:tb:${key}`],
    arguments: [String(capacity), String(refillPerSec), String(Date.now()), String(cost)],
  });
  return { allowed: allowed === 1, remaining };
}
```

Used by AWS API Gateway, Stripe (variants) and many others. Different endpoints can have different `cost` values (expensive endpoints cost more tokens).

### 11.5 Leaky bucket

Requests enter a queue (bucket) that drains at a **constant rate**. If the queue is full, reject. Output is perfectly smooth, good to protect a downstream with a fixed capacity, but adds queueing latency and no bursts.

### 11.6 Concurrency limiting

Rate (requests per time) differs from **concurrency** (requests in flight). A slow endpoint can overwhelm resources even at a low rate. Limit in-flight requests per user or per route:

```js
export function concurrencyLimit(max) {
  const inFlight = new Map();
  return (req, res, next) => {
    const key = req.user?.id ?? req.ip;
    const n = inFlight.get(key) ?? 0;
    if (n >= max) return res.status(429).json({ error: 'Too many concurrent requests' });

    inFlight.set(key, n + 1);
    const done = () => {
      const left = (inFlight.get(key) ?? 1) - 1;
      left <= 0 ? inFlight.delete(key) : inFlight.set(key, left);
    };
    res.once('finish', done);
    res.once('close', done);   // aborted requests
    next();
  };
}

app.post('/reports', concurrencyLimit(2), buildReport);
```

### 11.7 Comparison

| Algorithm | Memory per key | Accuracy | Bursts | Notes |
|---|---|---|---|---|
| Fixed window | O(1) | Low at boundaries | Up to 2x at edges | Simplest; default in express-rate-limit |
| Sliding window log | O(requests) | Exact | Controlled | Expensive at high limits |
| Sliding window counter | O(1) | Approx | Smoothed | Great price/performance |
| Token bucket | O(1) | Exact avg rate | Allows controlled bursts | Most flexible; common in APIs |
| Leaky bucket | O(queue) | Smooth output | None | Traffic shaping |

Library option: `rate-limiter-flexible` implements most of these with memory, Redis, Mongo and Postgres backends, including penalties and blocking:

```js
import { RateLimiterRedis } from 'rate-limiter-flexible';

const limiter = new RateLimiterRedis({
  storeClient: ioredis,
  keyPrefix: 'rlf',
  points: 10,            // 10 points
  duration: 1,           // per second
  blockDuration: 60,     // block for 60 s when exceeded
});

app.use(async (req, res, next) => {
  try {
    const result = await limiter.consume(req.ip);            // consume 1 point
    res.set('X-RateLimit-Remaining', result.remainingPoints);
    next();
  } catch (rej) {
    if (rej instanceof Error) return next(rej);               // Redis failure
    res.set('Retry-After', Math.ceil(rej.msBeforeNext / 1000));
    res.status(429).json({ error: 'Too Many Requests' });
  }
});
```

---

## 12. Throttling and Slowing Down

**Rate limiting rejects** excess requests (429). **Throttling** (slowing down) **delays** them, which is friendlier for legitimate bursts and discourages abuse without hard errors.

### 12.1 express-slow-down

```bash
npm install express-slow-down
```

```js
import { slowDown } from 'express-slow-down';

const speedLimiter = slowDown({
  windowMs: 15 * 60 * 1000,
  delayAfter: 50,                                  // first 50 requests in the window are full speed
  delayMs: (used) => (used - 50) * 100,            // each extra request is delayed 100ms more than the previous
  maxDelayMs: 5000,                                // cap at 5s
});

app.use('/api', speedLimiter);   // typically combined with a hard rate limiter
```

Use both: slow down first (gentle), then reject at a higher limit:

```js
app.use('/api', speedLimiter, rateLimit({ windowMs: 15 * 60_000, limit: 300 }));
```

Caveat: delayed requests hold open connections and memory, so slow-down is not a defence against large floods. Cap delays and combine with connection limits at the proxy.

### 12.2 Queueing work with limited concurrency

For outbound or heavy work, use a queue with a concurrency limit rather than rejecting users:

```js
import PQueue from 'p-queue';

const pdfQueue = new PQueue({ concurrency: 2, timeout: 30_000, throwOnTimeout: true });

app.post('/invoices/:id/pdf', async (req, res, next) => {
  if (pdfQueue.size > 50) return res.status(503).set('Retry-After', '10').json({ error: 'Busy, retry shortly' });
  try {
    const pdf = await pdfQueue.add(() => renderPdf(req.params.id));
    res.type('pdf').send(pdf);
  } catch (err) {
    next(err);
  }
});
```

For durable background jobs use BullMQ (Redis-backed), returning `202 Accepted` and a status URL.

### 12.3 Throttling outgoing calls (client side)

When your server calls a third-party API with its own limits, throttle yourself:

```js
import pThrottle from 'p-throttle';

const throttle = pThrottle({ limit: 10, interval: 1000 });          // 10 calls per second
const throttledFetch = throttle((url, opts) => fetch(url, opts));
```

Also honour upstream `429` with `Retry-After`, and use exponential backoff with jitter:

```js
async function fetchWithRetry(url, opts = {}, retries = 4) {
  for (let attempt = 0; ; attempt++) {
    const res = await fetch(url, opts);
    if (res.status !== 429 && res.status < 500) return res;
    if (attempt >= retries) return res;

    const retryAfter = Number(res.headers.get('retry-after'));
    const delay = retryAfter ? retryAfter * 1000 : Math.min(10_000, 2 ** attempt * 250) * (0.5 + Math.random() / 2);
    await new Promise((r) => setTimeout(r, delay));
  }
}
```

### 12.4 Debounce and throttle (functions)

Distinct from HTTP limiting: **debounce** waits for quiet (search-as-you-type), **throttle** allows at most once per interval. On the server these are used for coalescing writes (for example update `last_seen` at most once every 60 seconds per user).

```js
const lastSeenWritten = new Map();
function touchUser(userId) {
  const last = lastSeenWritten.get(userId) ?? 0;
  if (Date.now() - last < 60_000) return;
  lastSeenWritten.set(userId, Date.now());
  db.user.update({ where: { id: userId }, data: { lastSeenAt: new Date() } }).catch(() => {});
}
```

---

## 13. Designing Limits for Real APIs

### 13.1 Tiers of limits

| Layer | Purpose | Example |
|---|---|---|
| CDN/WAF | Volumetric abuse, bots, DDoS | Cloudflare rate rules, AWS WAF |
| Reverse proxy | Connection and request floods | nginx `limit_req` / `limit_conn` |
| Express global | Safety net per IP | 300 requests / minute |
| Express per-route | Protect sensitive/expensive endpoints | login 5 per 15 min, search 30 per min |
| Per-user/plan | Business policy | free 60/min, pro 600/min |
| Concurrency | Heavy endpoints | 2 concurrent report builds per user |
| Quotas | Long-term usage | 10,000 calls per month |

nginx example:

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=conn:10m;

server {
  location /api/ {
    limit_req zone=api burst=20 nodelay;
    limit_conn conn 20;
    limit_req_status 429;
    proxy_pass http://app;
  }
}
```

### 13.2 Response conventions

- Status `429 Too Many Requests` (use `503` for overload/shedding).
- `Retry-After` header; standard `RateLimit-*` headers.
- A clear JSON body with an error code and, optionally, docs link.
- Do not leak whether an account exists via different rate-limit responses (login).
- Log and metric every rejection (spikes signal attacks or client bugs).

### 13.3 Specific protections

- **Login / OTP / password reset**: limit per IP **and** per account identifier; increase delays after failures (`skipSuccessfulRequests`), consider CAPTCHA and lockout.
- **Search/expensive queries**: lower limits, cache results.
- **Signup / email sending**: strict (cost and abuse).
- **Webhooks from providers**: exempt (verify signatures instead) or generous per source.
- **File uploads**: limit count and bytes per user per day (note 15).
- **WebSocket messages**: per-socket event limits (note 16).

### 13.4 Testing limiters

```js
import request from 'supertest';

it('returns 429 after the limit and sets Retry-After', async () => {
  const app = buildApp({ limit: 3, windowMs: 60_000 });

  for (let i = 0; i < 3; i++) await request(app).get('/api/ping').expect(200);

  const res = await request(app).get('/api/ping').expect(429);
  expect(res.headers['retry-after']).toBeDefined();
  expect(res.body.error).toBeDefined();
});
```

Create a fresh limiter/store per test (or reset keys) to avoid cross-test counting. Use `limiter.resetKey(ip)` on the middleware when needed.

---

## 14. Putting It Together

A catalogue API combining HTTP caching, Redis cache-aside, invalidation, stampede protection, and layered rate limits.

```js
// src/app.js
import express from 'express';
import helmet from 'helmet';
import compression from 'compression';
import { rateLimit, ipKeyGenerator } from 'express-rate-limit';
import { slowDown } from 'express-slow-down';
import { RedisStore } from 'rate-limit-redis';
import { LRUCache } from 'lru-cache';
import { redis } from './redis.js';
import { db } from './db.js';

const app = express();
app.set('trust proxy', 1);
app.disable('x-powered-by');
app.use(helmet());
app.use(compression());

// ---------- rate limiting ----------
const store = (prefix) => new RedisStore({ sendCommand: (...a) => redis.sendCommand(a), prefix });

const globalLimiter = rateLimit({
  windowMs: 60_000, limit: 300, standardHeaders: 'draft-7', legacyHeaders: false,
  store: store('rl:global:'), passOnStoreError: true,
  skip: (req) => req.path === '/healthz',
});

const searchLimiter = rateLimit({
  windowMs: 60_000, limit: 30, standardHeaders: 'draft-7', legacyHeaders: false,
  store: store('rl:search:'), passOnStoreError: true,
  keyGenerator: (req) => req.user?.id ?? ipKeyGenerator(req.ip),
});

app.use('/api', globalLimiter);
app.use('/api/search', slowDown({ windowMs: 60_000, delayAfter: 15, delayMs: (used) => (used - 15) * 200, maxDelayMs: 3000 }));

app.use(express.json({ limit: '100kb' }));

// ---------- two-level cache: L1 in memory (5s), L2 Redis (5min) ----------
const l1 = new LRUCache({ max: 500, ttl: 5_000 });
const inflight = new Map();

async function getProduct(id) {
  const key = `shop:v1:product:${id}`;

  const local = l1.get(key);
  if (local !== undefined) return local;

  if (inflight.has(key)) return inflight.get(key);          // coalesce concurrent misses

  const p = (async () => {
    try {
      const raw = await redis.get(key).catch(() => null);   // cache failure must not break the request
      if (raw) {
        const value = raw === '__null__' ? null : JSON.parse(raw);
        l1.set(key, value);
        return value;
      }

      const row = await db.product.findUnique({ where: { id } });
      const ttl = row ? 300 + Math.floor(Math.random() * 60) : 30;   // jitter; short negative TTL
      redis.set(key, row ? JSON.stringify(row) : '__null__', { EX: ttl }).catch(() => {});
      l1.set(key, row);
      return row;
    } finally {
      inflight.delete(key);
    }
  })();

  inflight.set(key, p);
  return p;
}

// ---------- routes ----------
app.get('/api/products/:id', async (req, res) => {
  const id = Number(req.params.id);
  if (!Number.isInteger(id)) return res.status(400).json({ error: 'invalid id' });

  const product = await getProduct(id);
  if (!product) return res.sendStatus(404);

  res.set('Cache-Control', 'public, max-age=30, stale-while-revalidate=120');   // browsers/CDN
  res.json(product);                                                            // Express adds ETag, handles 304
});

app.get('/api/search', searchLimiter, async (req, res) => {
  const q = String(req.query.q ?? '').trim().toLowerCase().slice(0, 100);        // normalise to improve hit ratio
  const results = await cachedJson(`shop:v1:search:${q}`, 60, () => db.product.search(q));
  res.set('Cache-Control', 'public, max-age=30');
  res.json(results);
});

app.put('/api/products/:id', requireAdmin, async (req, res) => {
  const id = Number(req.params.id);
  const product = await db.product.update({ where: { id }, data: req.body });

  await redis.del(`shop:v1:product:${id}`);          // invalidate on write
  l1.delete(`shop:v1:product:${id}`);                // this instance's L1 (others expire in 5s)
  await redis.publish('cache:invalidate', JSON.stringify({ key: `shop:v1:product:${id}` }));   // other instances' L1
  res.json(product);
});

export default app;
```

What a client observes:

```
GET /api/products/17          200  Cache-Control: public, max-age=30...  ETag: W/"..."
GET /api/products/17 (again)  served from browser cache (no request) for 30s
... after 30s, revalidate:    304 Not Modified
... 301st request in a minute: 429 {"error":"Too many requests..."} with Retry-After
```

---

## Quick Cheat Sheet

```js
// HTTP caching
res.set('Cache-Control', 'public, max-age=60, stale-while-revalidate=300');  // shared + browser
res.set('Cache-Control', 'private, no-cache');                               // user data, revalidate
res.set('Cache-Control', 'no-store');                                        // sensitive
res.vary('Accept-Language');
app.set('etag', 'strong');                                                   // ETag mode
if (req.fresh) return res.status(304).end();                                 // after setting ETag/Last-Modified
express.static(dir, { maxAge: '1y', immutable: true });                      // fingerprinted assets

// Redis cache-aside
const hit = await redis.get(key); if (hit) return JSON.parse(hit);
const value = await load(); await redis.set(key, JSON.stringify(value), { EX: 300 });
await redis.del(key);                                                        // invalidate on write

// In-memory
new LRUCache({ max: 500, ttl: 60_000 });

// Rate limit
app.set('trust proxy', 1);
rateLimit({ windowMs: 60_000, limit: 100, standardHeaders: 'draft-7', legacyHeaders: false, store: new RedisStore({ sendCommand }) });
rateLimit({ ..., skipSuccessfulRequests: true, keyGenerator: (req) => req.user?.id ?? ipKeyGenerator(req.ip) });
slowDown({ windowMs, delayAfter: 50, delayMs: (used) => (used - 50) * 100 });
// 429 + Retry-After; fail open or closed on store error (passOnStoreError)
```

| Concept | Remember |
|---|---|
| `no-cache` vs `no-store` | no-cache = store but revalidate; no-store = never store |
| `public` vs `private` | Shared caches/CDN vs browser only |
| ETag/304 | Saves bandwidth; handler still runs unless you check `req.fresh` early |
| Cache-aside | Read cache, miss -> DB -> set with TTL; delete on write |
| Keys | Namespaced, versioned, include user/tenant/variant |
| Stampede | Coalesce, lock, jitter TTLs, stale-while-revalidate |
| In-memory | Per instance; bound size and TTL |
| Fixed vs sliding vs token bucket | Simple/boundary burst vs smooth/exact vs allows bursts |
| Multi-instance limits | Use Redis store, own prefix per limiter |
| trust proxy | Set the hop count or all clients share an IP |
| 429 | Send `Retry-After` and `RateLimit-*` headers |
| Cache and limits are optimisations | Redis outage must not take the API down (decide fail-open vs closed) |

---

## Practice Questions

**1. What is the difference between `Cache-Control: no-cache` and `no-store`?**

<details>
<summary>Answer</summary>

`no-cache` lets caches store the response but requires revalidation with the origin (for example via `If-None-Match`) before reuse. `no-store` forbids storing the response anywhere, used for sensitive data.
</details>

**2. How do ETags and `304 Not Modified` work, and what do they not save?**

<details>
<summary>Answer</summary>

The server sends an `ETag` identifying the representation; the client later sends `If-None-Match` with it. If unchanged, the server returns `304` with no body, saving bandwidth. By default Express still runs the handler to build the body before hashing it, so server work is not saved unless you compute a cheap validator first and return early with `req.fresh`.
</details>

**3. When should you use `private` instead of `public` in `Cache-Control`?**

<details>
<summary>Answer</summary>

When the response is user-specific (profile, cart, account data). `private` allows only the end user's browser cache, preventing CDNs and proxies from serving one user's response to others. Use `public` only for content identical for all users.
</details>

**4. Describe the cache-aside pattern with Redis.**

<details>
<summary>Answer</summary>

On a read, check Redis for the key. On a hit return the parsed value. On a miss, query the database, store the result in Redis with a TTL, and return it. On writes, update the database and delete (invalidate) the key. The cache is only an optimisation, so Redis failures should fall back to the database.
</details>

**5. Why prefer deleting a cache key over updating it when data changes, and what race still exists?**

<details>
<summary>Answer</summary>

Deleting avoids storing a value built differently from what readers produce and avoids write-write races; the next read repopulates from the source of truth. A race remains where a slow reader loaded the old value before the write and sets it after the delete. Mitigate with finite TTLs, versioned keys or a delayed second delete.
</details>

**6. What is a cache stampede and name two mitigations.**

<details>
<summary>Answer</summary>

When a hot key expires, many concurrent requests miss and hit the database at once. Mitigations include request coalescing (sharing one in-flight promise), a distributed lock so one instance recomputes, TTL jitter, serving stale while revalidating in the background, and refresh-ahead.
</details>

**7. Why is the default in-memory store of `express-rate-limit` unsuitable for production clusters, and how do you fix it?**

<details>
<summary>Answer</summary>

Counters live per process, so with N instances a client effectively gets N times the limit, and counts reset on restart. Use a shared store such as Redis through `rate-limit-redis`, with a distinct prefix per limiter, and decide fail-open or fail-closed on store errors.
</details>

**8. What goes wrong if you forget `app.set('trust proxy', ...)` behind a load balancer?**

<details>
<summary>Answer</summary>

`req.ip` becomes the proxy's address, so all clients share one rate-limit bucket (legitimate users get blocked). If you set `trust proxy` to `true` carelessly, attackers can spoof `X-Forwarded-For` to evade limits. Set the exact number of trusted hops.
</details>

**9. Compare fixed window, sliding window counter and token bucket.**

<details>
<summary>Answer</summary>

Fixed window counts per discrete interval; it is cheap but allows up to double the rate around boundaries. Sliding window counter weights the previous window's count by overlap, smoothing the boundary with O(1) memory and approximate accuracy. Token bucket refills tokens at a steady rate up to a capacity, allowing controlled bursts while enforcing an average rate; it supports different request costs.
</details>

**10. How does throttling (slowing down) differ from rate limiting, and why use both?**

<details>
<summary>Answer</summary>

Rate limiting rejects excess requests with 429; throttling delays them (for example `express-slow-down` adds increasing delay after a threshold). Delaying is gentler for legitimate bursts and discourages abuse, while the hard limit still caps total load. Because delayed requests hold connections, a hard limit and proxy-level connection limits are still required.
</details>
