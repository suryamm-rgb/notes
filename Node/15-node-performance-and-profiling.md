# Node.js Performance and Profiling

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Performance mindset](#1-performance-mindset)
2. [How Node executes your code](#2-how-node-executes-your-code)
3. [Measuring time: console.time, hrtime and perf_hooks](#3-measuring-time-consoletime-hrtime-and-perf_hooks)
4. [Event loop lag](#4-event-loop-lag)
5. [Finding blocking code](#5-finding-blocking-code)
6. [The built-in profiler: --prof](#6-the-built-in-profiler---prof)
7. [CPU profiles with --cpu-prof and DevTools](#7-cpu-profiles-with---cpu-prof-and-devtools)
8. [Flamegraphs](#8-flamegraphs)
9. [Clinic.js and 0x](#9-clinicjs-and-0x)
10. [Memory basics and the garbage collector](#10-memory-basics-and-the-garbage-collector)
11. [Finding memory leaks](#11-finding-memory-leaks)
12. [Heap snapshots](#12-heap-snapshots)
13. [Tuning GC and heap flags](#13-tuning-gc-and-heap-flags)
14. [Caching](#14-caching)
15. [Streams for scale](#15-streams-for-scale)
16. [Concurrency and scaling](#16-concurrency-and-scaling)
17. [Database and network performance](#17-database-and-network-performance)
18. [Benchmarking](#18-benchmarking)
19. [Load testing](#19-load-testing)
20. [Optimization checklist](#20-optimization-checklist)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. Performance mindset

Three rules:

1. **Measure first.** Intuition about what is slow is wrong surprisingly often. Profile, then optimize the real bottleneck.
2. **Define the goal.** "Fast" means nothing. Use numbers: p95 latency under 200 ms at 500 requests per second, memory under 512 MB.
3. **Change one thing at a time** and measure again. Keep the change only if the numbers improve enough to justify its complexity.

Know what kind of problem you have:

| Symptom | Likely class | First tool |
|---|---|---|
| High CPU, slow responses | CPU bound or blocked event loop | CPU profile, flamegraph |
| Low CPU, slow responses | Waiting on I/O (database, API) | Tracing, query logs, timing |
| Memory climbing until crash | Leak | Heap snapshots |
| Spiky latency | GC pauses, event loop stalls, noisy neighbours | Event loop delay, GC traces |
| Works at low load only | Saturation: pool limits, queueing | Load test, metrics |

Premature optimization is wasteful, but **architecture level** choices (streaming vs buffering, caching, N+1 queries) matter early.

---

## 2. How Node executes your code

- One main thread runs your JavaScript. The **event loop** takes callbacks from queues (timers, I/O callbacks, `setImmediate`, close callbacks) and runs each to completion. Promise callbacks (microtasks) and `process.nextTick` run between them.
- While your JavaScript runs, **nothing else on that thread runs**. A 200 ms loop means every request waits 200 ms.
- I/O is done by the OS or the libuv thread pool (default 4 threads for fs, dns.lookup, crypto, zlib).
- V8 compiles JavaScript with a tiered JIT. Hot code becomes optimized machine code. Code that changes shape or types (**deoptimization**) slows down again.

Consequence: the key to Node performance is **keep the event loop free**. Do small chunks of synchronous work, push heavy CPU work to worker threads, and use asynchronous I/O everywhere.

V8 friendliness tips (they matter only in hot paths):

- Keep object shapes stable: create objects with all properties in the same order, do not add and delete properties dynamically.
- Keep arrays homogeneous (all numbers or all objects) and avoid holes.
- Avoid `delete obj.key` in hot code; set to `undefined` or use a `Map`.
- Prefer monomorphic functions (always called with the same types).

---

## 3. Measuring time: console.time, hrtime and perf_hooks

### console.time

```js
console.time('work');
doWork();
console.timeEnd('work');         // work: 12.345ms
console.timeLog('work', 'checkpoint');
```

### process.hrtime.bigint

Monotonic nanosecond clock (not affected by system clock changes):

```js
const t0 = process.hrtime.bigint();
doWork();
const ms = Number(process.hrtime.bigint() - t0) / 1e6;
```

### performance.now and marks

```js
import { performance, PerformanceObserver } from 'node:perf_hooks';

performance.mark('start');
await doAsyncWork();
performance.mark('end');
const m = performance.measure('work', 'start', 'end');
console.log(m.name, m.duration);
```

Verified: `performance.measure('m','a','b')` returns an entry named `m`.

Observe automatically:

```js
const obs = new PerformanceObserver((list) => {
  for (const e of list.getEntries()) console.log(e.name, e.duration.toFixed(2));
});
obs.observe({ entryTypes: ['measure', 'function', 'gc', 'http'] });
```

### timerify: time a function every time it is called

```js
const timed = performance.timerify(function parse() { /* ... */ });
obs.observe({ entryTypes: ['function'] });
timed();
```

Do not use `Date.now()` for measuring duration. It can jump. Also warm up first: the first runs are slower due to JIT compilation, so measure many iterations.

Memory snapshot in numbers:

```js
const m = process.memoryUsage();
console.log(Object.keys(m).join(', '));
// rss, heapTotal, heapUsed, external, arrayBuffers
```

| Field | Meaning |
|---|---|
| `rss` | Total memory held by the process (resident set) |
| `heapTotal` | V8 heap reserved |
| `heapUsed` | V8 heap in use |
| `external` | Memory of C++ objects tied to JS (Buffers) |
| `arrayBuffers` | Memory for ArrayBuffers and Buffers |

---

## 4. Event loop lag

**Event loop lag** (delay) is how late a timer fires compared with when it should. It is the best single health indicator for a Node service: if the loop is lagging, all requests are slowed.

### Measuring with perf_hooks

```js
import { monitorEventLoopDelay } from 'node:perf_hooks';

const h = monitorEventLoopDelay({ resolution: 10 });    // sample every 10 ms
h.enable();

setInterval(() => {
  console.log({
    mean: (h.mean / 1e6).toFixed(1) + 'ms',
    p99: (h.percentile(99) / 1e6).toFixed(1) + 'ms',
    max: (h.max / 1e6).toFixed(1) + 'ms',
  });
  h.reset();
}, 5000).unref();
```

Values are in nanoseconds. Healthy services show a mean of a few milliseconds and p99 below roughly 50 ms. Sustained p99 above 100 ms means something is blocking.

`performance.eventLoopUtilization()` returns the fraction of time the loop was busy (0 to 1):

```js
const before = performance.eventLoopUtilization();
// ...some time later
const elu = performance.eventLoopUtilization(before);
console.log(elu.utilization);    // 0.93 means 93 percent busy: near saturation
```

### Simple manual lag check

```js
let last = Date.now();
setInterval(() => {
  const now = Date.now();
  const lag = now - last - 100;     // expected interval 100 ms
  if (lag > 50) console.warn(`event loop lag ${lag}ms`);
  last = now;
}, 100).unref();
```

### Use lag for load shedding

When lag is too high, reject new work with `503` rather than queueing forever. Libraries: `under-pressure` (Fastify), `overload-protection`.

Common causes of lag: large `JSON.parse` or `JSON.stringify`, synchronous fs, regex backtracking, big array sorts or loops, `crypto` sync APIs, heavy template rendering, long garbage collection pauses.

---

## 5. Finding blocking code

Reproduce the problem to see the effect:

```js
import http from 'node:http';
http.createServer((req, res) => {
  if (req.url === '/block') {
    const end = Date.now() + 2000;
    while (Date.now() < end) {}        // blocks everyone for 2 s
  }
  res.end('ok');
}).listen(3000);
```

Techniques to find the culprit:

1. **Log slow requests** with their duration and route, to find which endpoint is slow.
2. **CPU profile** while under load (sections 6 to 9); the blocking function dominates the profile.
3. `--trace-sync-io` prints a stack trace whenever synchronous I/O is used after startup:

```bash
node --trace-sync-io app.js
```

4. In production code search for `*Sync` calls (`readFileSync`, `execSync`, `pbkdf2Sync`) outside startup code.

Fixes:

- Use asynchronous APIs.
- Break big loops into chunks and yield: `await new Promise((r) => setImmediate(r));` every N iterations.
- Stream instead of parse whole payloads (for example `stream-json`).
- Move CPU work to `worker_threads` (note 12).
- Replace backtracking regex.
- Precompute or cache.

Chunking example:

```js
async function processBig(items) {
  for (let i = 0; i < items.length; i++) {
    handle(items[i]);
    if (i % 1000 === 999) await new Promise((r) => setImmediate(r));   // let I/O run
  }
}
```

---

## 6. The built-in profiler: --prof

V8's sampling profiler logs where the program spends time. It ships with Node and needs no install.

Step by step:

```bash
# 1. Run with the profiler. It writes isolate-0x...-v8.log in the current directory.
node --prof app.js

# 2. Generate load while it runs (for example with autocannon)
npx autocannon -c 50 -d 20 http://localhost:3000/

# 3. Stop the app (Ctrl+C), then process the log into a readable report
node --prof-process isolate-0x*-v8.log > profile.txt
```

Reading `profile.txt`:

- **Summary** shows ticks by category: `JavaScript`, `C++`, `GC`, `Shared libraries`. A large `GC` share means allocation pressure. A large `Shared libraries` share often means native code such as crypto, zlib, or OpenSSL.
- **Bottom up (heavy) profile** lists the functions with the most ticks and, indented below each, their callers. Start from the top: it is your hot spot.
- A `ticks` column counts samples (one sample roughly every millisecond). `% parent` shows the share relative to its caller.

Example fragment (illustrative):

```text
 [Summary]:
   ticks  total  nonlib   name
   6450   78.2%   81.0%  JavaScript
   1020   12.4%   12.8%  C++
    800    9.7%          GC

 [Bottom up (heavy) profile]:
   ticks parent  name
   5120   62.0%  JS: *hashPassword /app/auth.js:14:22
   5100   99.6%    JS: ~login /app/routes.js:30:18
```

A `*` before a function name means it was optimized by TurboFan, `~` means interpreted (unoptimized).

Limits: the log files are large, and `--prof` has measurable overhead. Run profiling in a staging environment under realistic load, or in production only briefly.

Tip: `--prof` writes one log per isolate, and worker threads or child processes create more. Pick the biggest file.

---

## 7. CPU profiles with --cpu-prof and DevTools

A more convenient format is a `.cpuprofile` file that Chrome DevTools opens directly.

```bash
node --cpu-prof --cpu-prof-dir=./profiles app.js
```

The file is written when the process **exits normally** (`SIGINT` handler calling `process.exit`, or the script ends). Options: `--cpu-prof-name`, `--cpu-prof-interval` (microseconds, default 1000).

View it: open Chrome DevTools (any page), **Performance** or **JavaScript Profiler** tab, load the `.cpuprofile` file. You get:

- **Bottom-Up**: functions by self time.
- **Top-Down / Call tree**: where time goes along each call path.
- **Flame chart**: timeline view.

### Live, using the inspector

```bash
node --inspect app.js
```

Open `chrome://inspect`, click **inspect**, go to the **Profiler** (or Performance) tab, **Start**, send traffic, **Stop**. This is handy for a process you can reach.

### Programmatically with node:inspector

```js
import inspector from 'node:inspector/promises';
import { writeFileSync } from 'node:fs';

const session = new inspector.Session();
session.connect();
await session.post('Profiler.enable');
await session.post('Profiler.start');

await doWorkToProfile();

const { profile } = await session.post('Profiler.stop');
writeFileSync('./work.cpuprofile', JSON.stringify(profile));
```

Look at **self time** (time in the function itself, excluding callees) versus **total time**. High self time points at the function to fix. High total time with low self time points at what it calls.

---

## 8. Flamegraphs

A **flamegraph** visualizes sampled stacks. Each box is a function. **Width** is the share of samples where that function was on the stack (time). **Height** is stack depth: the callee sits on top of its caller (icicle graphs flip this).

How to read it:

1. Look for **wide boxes** near the top (the leaves). Those are where CPU time is actually spent.
2. A wide box low in the graph with narrow boxes above it means the time is distributed among many children. Look at which children are widest.
3. A flat "plateau" (wide with nothing above) is self time in that function, the best optimization target.
4. Colors usually carry no meaning apart from grouping (some tools color JS vs native vs GC).
5. The x axis is **not time order**. Samples are merged and sorted alphabetically.

What typical patterns tell you:

| Pattern | Meaning |
|---|---|
| Wide `JSON.parse` or `JSON.stringify` | Serialization cost, reduce payload or cache |
| Wide `RegExp` internals | Backtracking regex |
| Wide `(garbage collector)` | Too much allocation |
| Wide `pbkdf2`, `scrypt`, `bcrypt` | CPU bound hashing, move off the main flow |
| Wide `Buffer` or `String` concatenations | Inefficient string building |
| Deep recursion | Possible stack growth or algorithm issue |

Generating one:

```bash
npx 0x -- node app.js          # produces an interactive HTML flamegraph
npx clinic flame -- node app.js
```

Or convert `--cpu-prof` output with tools such as `speedscope` (`npx speedscope profile.cpuprofile`), which gives several views and works well with Node profiles.

Differential flamegraphs compare before and after an optimization, showing what got faster or slower.

---

## 9. Clinic.js and 0x

**Clinic.js** (from NearForm) is a suite for diagnosing Node problems.

```bash
npm i -g clinic autocannon
```

| Tool | Command | Finds |
|---|---|---|
| Doctor | `clinic doctor --autocannon [ / ] -- node app.js` | Overview: CPU, memory, event loop delay, active handles; recommends what to examine |
| Flame | `clinic flame --autocannon [ / ] -- node app.js` | CPU hot paths as a flamegraph |
| Bubbleprof | `clinic bubbleprof --autocannon [ / ] -- node app.js` | Async delays and where time passes between async operations |
| Heap Profiler | `clinic heapprofiler --autocannon [ / ] -- node app.js` | Allocation hot spots (flamegraph by allocated bytes) |

The workflow: run the tool, it starts your app, fires load with autocannon, stops, and opens an HTML report. Start with **Doctor**. If it suggests CPU, use **Flame**. If it suggests I/O or event loop issues, use **Bubbleprof**. If memory, use **Heap Profiler**.

Doctor charts four graphs:

1. **CPU %**: sustained 100 percent means CPU bound.
2. **Memory (heap and RSS)**: a staircase going steadily up suggests a leak.
3. **Event loop delay**: spikes mean blocking.
4. **Active handles**: growing counts mean leaked sockets or timers.

**0x** is a single purpose flamegraph generator: `npx 0x app.js`.

Other tools: **Node.js built-in `--cpu-prof`**, **Chrome DevTools**, **speedscope**, **perf** on Linux (`node --perf-basic-prof app.js` lets `perf` resolve JS function names), and commercial APM products (Datadog, New Relic, Dynatrace, Sentry profiling, Pyroscope for continuous profiling).

---

## 10. Memory basics and the garbage collector

V8 manages memory automatically with a **generational garbage collector**.

| Space | Contents | Collector |
|---|---|---|
| New space (young generation) | Newly allocated small objects (a few MB) | **Scavenge** (Minor GC): fast, copying, runs often |
| Old space | Objects that survived two scavenges | **Mark-Sweep-Compact** (Major GC), partly concurrent and incremental |
| Large object space | Very big objects | Mark-sweep |
| Code space | Compiled code | |

The idea: most objects die young. Collecting the small young space is cheap. Survivors are promoted to old space, which is collected less often but costs more.

Things to know:

- GC pauses stop JavaScript briefly (**stop-the-world**). V8 reduces this with incremental, concurrent, and parallel work, but major GCs can still pause for tens of milliseconds on large heaps.
- Heap size limit: default depends on system memory (about 2 to 4 GB for 64-bit on modern Node; Node 12+ sets it from available memory). Exceeding it crashes with `FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory`.
- **Buffers** and typed arrays live **off the V8 heap** (the `external` and `arrayBuffers` numbers). A process can use lots of RSS while `heapUsed` is small.
- Allocation is cheap, but high allocation rates mean more frequent GC. Reducing garbage in hot paths helps throughput.

Watching GC:

```bash
node --trace-gc app.js
```

Sample lines:

```text
[12345:0x...]   4120 ms: Scavenge 25.1 (29.0) -> 20.3 (30.0) MB, 1.2 / 0.0 ms ...
[12345:0x...]  23001 ms: Mark-Compact 480.5 (520.0) -> 310.2 (520.0) MB, 85.1 / 0.0 ms ...
```

Read `before -> after` heap sizes and the pause time. If Mark-Compact runs often and the "after" number keeps rising, you have a leak. Programmatic: observe `gc` entries with `PerformanceObserver`, or `v8.getHeapStatistics()` (verified: `used_heap_size` is a number).

```js
import v8 from 'node:v8';
const s = v8.getHeapStatistics();
console.log(s.used_heap_size, s.heap_size_limit);
```

---

## 11. Finding memory leaks

A **leak** in a garbage collected language means objects are still **reachable** (so not collectable) but no longer needed. Memory grows steadily and does not fall after GC.

Common causes in Node:

1. **Unbounded caches and maps**: `const cache = {}` that only grows.
2. **Global arrays or lists** that collect items (logs, request history, sessions).
3. **Event listeners that are never removed**, especially added per request on a long-lived emitter. Node warns: `MaxListenersExceededWarning: Possible EventEmitter memory leak detected`.
4. **Timers** (`setInterval`) never cleared, holding closures.
5. **Closures** retaining large variables unintentionally.
6. **Promises that never settle**, holding their context.
7. **Unclosed resources**: sockets, streams, file handles, database connections.
8. **Native or Buffer leaks**: growth in `rss` or `external` while the heap is flat.
9. Third party libraries holding references (metrics with high-cardinality labels, per-user loggers).

A leaky example:

```js
const cache = new Map();
http.createServer((req, res) => {
  cache.set(req.url + Math.random(), Buffer.alloc(10_000));   // never evicted
  res.end('ok');
}).listen(3000);
```

Fix with bounded structures:

```js
import { LRUCache } from 'lru-cache';
const cache = new LRUCache({ max: 1000, ttl: 60_000 });
```

Weak references allow collection: `WeakMap` and `WeakSet` (keys are weakly held), `WeakRef`, `FinalizationRegistry` (use sparingly).

Event listener leak:

```js
// BAD: adds a listener on every request
app.get('/', (req, res) => { bus.on('update', () => res.write('x')); });

// GOOD: remove on close
app.get('/', (req, res) => {
  const fn = () => res.write('x');
  bus.on('update', fn);
  res.on('close', () => bus.off('update', fn));
});
```

### Detecting a leak: method

1. **Watch memory over time** (`process.memoryUsage()` logged every minute, or a metric in Prometheus). Look at `heapUsed` **after GC**. Force GC for tests with `node --expose-gc` and `global.gc()`.
2. Confirm the trend under steady load: a sawtooth with a rising floor means a leak.
3. **Take heap snapshots** at two times and compare (next section).
4. Find the **retaining path** from a GC root to the leaked objects. That path shows what holds them.

Check whether the leak is in the JS heap (`heapUsed` growing) or native (`rss` and `external` growing, `heapUsed` flat). Native growth points to Buffers, streams, native addons, or memory fragmentation (consider `jemalloc` in containers).

---

## 12. Heap snapshots

A heap snapshot is a dump of all objects, their sizes, and references.

### Taking snapshots

1. **DevTools**: `node --inspect app.js`, open `chrome://inspect`, **Memory** tab, **Heap snapshot**, **Take snapshot**.
2. **From code**:

```js
import v8 from 'node:v8';
const file = v8.writeHeapSnapshot();          // writes Heap-<date>-<pid>.heapsnapshot in cwd
console.log('snapshot written to', file);
```

(`writeHeapSnapshot` was verified to exist as a function.)

3. **On a signal**: `node --heapsnapshot-signal=SIGUSR2 app.js`, then `kill -USR2 <pid>`.
4. **Near the heap limit**: `node --heapsnapshot-near-heap-limit=3 app.js` writes snapshots as memory approaches the limit, so you can analyze an out-of-memory crash.

**Warning:** taking a snapshot **pauses the process** and can use roughly twice the heap in memory. On a big production heap this can take many seconds and may crash a container. Take it on one replica removed from the load balancer.

### Analyzing: the three snapshot technique

1. Start the app, warm it up (let caches and lazy initialization settle).
2. Take **snapshot 1**.
3. Run the suspected leaking action many times (for example 1000 requests).
4. Take **snapshot 2**. Repeat the action again and take **snapshot 3**.
5. In DevTools choose snapshot 3 and **Comparison** view against snapshot 1 (or use the filter "Objects allocated between Snapshot 1 and Snapshot 2"). Sort by **# Delta** or **Size Delta**.
6. Look for classes with steady growth (for example `Array`, `Object`, `(string)`, `Buffer`, `Closure`, or your own class names).
7. Click an object and read the **Retainers** panel: the chain from a GC root explains why it is alive (for example `Map -> cache -> module scope`).

Terms in the snapshot view:

| Term | Meaning |
|---|---|
| Shallow size | Memory of the object itself |
| Retained size | Memory freed if this object were collected (includes things only it keeps alive) |
| Distance | Steps from a GC root |
| Detached | (Browser) removed from the DOM but still referenced |

Other memory tools: the **Allocation timeline** and **Allocation sampling** profiles in DevTools (where allocation happens), `clinic heapprofiler`, and `memlab` (Meta) for automated leak detection scenarios.

---

## 13. Tuning GC and heap flags

```bash
node --max-old-space-size=2048 app.js      # old generation limit in MB
node --max-semi-space-size=64 app.js       # larger young generation: fewer scavenges, good for allocation-heavy apps
node --trace-gc app.js                     # log GC events
node --expose-gc app.js                    # exposes global.gc() for testing
```

In containers, set the heap limit consistently with the container memory limit. A good rule: `--max-old-space-size` around 70 to 75 percent of the container limit, leaving room for Buffers, native memory, and the stack. Since Node 20, the default heap limit honors cgroup limits, but explicit configuration is clearer. A heap limit above the container limit leads to an OOM kill (exit code 137) instead of a clean error.

`--max-semi-space-size` can notably improve throughput (reports of 5 to 25 percent) in services that allocate many short lived objects, because fewer objects get promoted.

Avoid calling `global.gc()` in production. Fix allocation patterns instead:

- Reuse buffers and objects in hot loops (object pools, only when profiling shows it matters).
- Avoid building huge strings by repeated concatenation in loops (use arrays and `join`, or streams).
- Avoid copying large arrays (`slice`, spread) repeatedly.
- Process data in streams, not whole-file loads.

---

## 14. Caching

The fastest request is one you do not process. Caching trades memory and freshness for speed.

### Levels of caching

1. **Client and CDN**: HTTP caching headers.

```js
res.setHeader('Cache-Control', 'public, max-age=3600');
res.setHeader('ETag', etag);                       // conditional requests: 304 Not Modified
```

2. **Reverse proxy**: nginx `proxy_cache` for GET responses.
3. **Application in-memory cache**: per process, fastest, but each cluster worker or replica has its own copy and a restart empties it.
4. **Shared cache**: Redis or Memcached, shared across instances.
5. **Database level**: query cache, materialized views, indexes.

### In-memory cache done right

```js
import { LRUCache } from 'lru-cache';

const cache = new LRUCache({
  max: 5000,             // bound the size
  ttl: 30_000,           // expire entries
  ttlAutopurge: false,
});

async function getUser(id) {
  const hit = cache.get(id);
  if (hit) return hit;
  const user = await db.users.find(id);
  cache.set(id, user);
  return user;
}
```

### Preventing the stampede (thundering herd)

When a popular key expires, hundreds of requests all hit the database at once. Cache the **promise** so concurrent callers share one fetch:

```js
const inflight = new Map();
function getOnce(key, loader) {
  if (inflight.has(key)) return inflight.get(key);
  const p = loader().finally(() => inflight.delete(key));
  inflight.set(key, p);
  return p;
}
```

Other techniques: add random jitter to TTLs, `stale-while-revalidate` (serve the stale value while refreshing in the background), and negative caching (cache "not found" for a short time).

### Invalidation

"There are only two hard things in computer science: cache invalidation and naming things."

- Prefer **short TTLs** over precise invalidation when slight staleness is acceptable.
- Version keys (`user:42:v3`) to invalidate by changing the version.
- Delete or update the cache on writes (write-through or cache-aside with delete).
- Always measure the **hit ratio**. A cache with a low hit ratio costs more than it saves.

Memoization for pure functions:

```js
function memoize(fn) {
  const cache = new Map();
  return (arg) => {
    if (!cache.has(arg)) cache.set(arg, fn(arg));
    return cache.get(arg);
  };
}
```

(Bound the map or it becomes a leak.)

---

## 15. Streams for scale

Loading data fully into memory limits throughput and risks crashes. **Streams** process data in chunks with constant memory and apply **backpressure**: a slow consumer tells the producer to pause.

Compare serving a 2 GB file:

```js
// BAD: loads 2 GB into memory, for every concurrent request
const data = await fs.promises.readFile('big.bin');
res.end(data);

// GOOD: constant memory (about 64 KB chunks)
import { pipeline } from 'node:stream/promises';
await pipeline(fs.createReadStream('big.bin'), res);
```

Processing a huge CSV line by line:

```js
import readline from 'node:readline';
import { createReadStream } from 'node:fs';

const rl = readline.createInterface({ input: createReadStream('big.csv'), crlfDelay: Infinity });
let count = 0;
for await (const line of rl) {
  count += line.split(',').length;
}
```

Transform streams in a pipeline (gzip while copying):

```js
import { createGzip } from 'node:zlib';
import { createWriteStream } from 'node:fs';
await pipeline(createReadStream('in.log'), createGzip(), createWriteStream('in.log.gz'));
```

Async generators as stream sources and transforms:

```js
import { Readable } from 'node:stream';

async function* rows(db) {
  for await (const row of db.cursor('SELECT * FROM events')) yield JSON.stringify(row) + '\n';
}
await pipeline(Readable.from(rows(db)), res);      // stream a huge query result as NDJSON
```

Backpressure by hand: `write()` returns `false` when the internal buffer is full. Wait for `'drain'`:

```js
for (const chunk of chunks) {
  if (!writable.write(chunk)) await once(writable, 'drain');
}
```

`pipeline` handles this for you and also **destroys** all streams on error (plain `.pipe()` does not clean up on error, which leaks file descriptors).

Tuning: `highWaterMark` controls buffer size (default 16 KB for streams, 64 KB for fs read streams). Increase it (for example 256 KB) for large sequential disk or network transfers if profiling shows benefit.

Also stream HTTP request bodies to disk or object storage, use `fetch` response `body` streams, and use `res.write` for incremental JSON (NDJSON, SSE) instead of building a giant array.

---

## 16. Concurrency and scaling

Keep the single thread efficient, then scale **horizontally**.

1. **Parallelize independent I/O** with `Promise.all`, with a **concurrency limit** to avoid overloading databases and APIs:

```js
import pLimit from 'p-limit';
const limit = pLimit(10);
const results = await Promise.all(urls.map((u) => limit(() => fetch(u))));
```

2. **Use all cores**: cluster, pm2, or multiple container replicas (note 12).
3. **Offload CPU work** to worker threads with a pool.
4. **Queue slow jobs** (email, reports, video) in BullMQ, SQS, or similar, and answer the request immediately with `202 Accepted`.
5. **Connection pooling** for databases, and HTTP keep-alive agents for outbound calls.
6. **Load shedding and backpressure**: bounded queues, return 429 or 503 early when saturated.
7. **Horizontal scaling** with a load balancer, stateless instances (sessions and caches in Redis), and autoscaling on CPU or event loop utilization.

Sequential versus parallel awaits:

```js
// slow: 3 sequential round trips
const a = await getA(); const b = await getB(); const c = await getC();
// fast: concurrent
const [a2, b2, c2] = await Promise.all([getA(), getB(), getC()]);
```

Do not parallelize dependent operations, and remember `Promise.all` fails fast; use `allSettled` when you need every result.

---

## 17. Database and network performance

In most web services the database dominates latency.

- Add **indexes** for filtered and sorted columns. Check with `EXPLAIN ANALYZE`.
- Fix **N+1 queries** (one query per item in a loop). Use joins, `IN (...)`, or DataLoader batching.
- Select only needed columns, **paginate** (prefer keyset pagination over large OFFSET).
- Use **connection pools** sized sensibly (not larger than what the database can serve; for example 10 to 20 per instance).
- Use prepared statements and avoid fetching large result sets into memory (use cursors and streams).
- **Compress** responses (gzip or brotli, ideally at the proxy), and keep JSON small.
- Prefer **HTTP/2** or keep-alive for outbound requests; use `undici` `Pool` for high volume clients.
- Set **timeouts** everywhere so slow dependencies do not pile up requests.
- Serialization speed: `JSON.stringify` is fine for most, but for hot endpoints schema based serializers (`fast-json-stringify`, used by Fastify) are several times faster.
- Choose frameworks knowing the overhead: bare `http` > Fastify > Koa/Express in raw throughput, but business logic and I/O usually dominate.

---

## 18. Benchmarking

A **micro benchmark** compares small code alternatives. Done carelessly it lies, because of JIT warm up, dead code elimination, and noise.

### A simple benchmark

```js
import { performance } from 'node:perf_hooks';

function bench(name, fn, iterations = 1_000_000) {
  for (let i = 0; i < 10_000; i++) fn();              // warm up so JIT optimizes
  const t0 = performance.now();
  let sink = 0;
  for (let i = 0; i < iterations; i++) sink += fn();   // use the result to avoid dead code elimination
  const ms = performance.now() - t0;
  console.log(`${name}: ${(iterations / ms * 1000).toFixed(0)} ops/s`);
  return sink;
}
```

### Use a library

`tinybench` and `mitata` give statistics (mean, margin of error, percentiles) and handle warm up:

```js
import { Bench } from 'tinybench';

const bench = new Bench({ time: 1000 });
bench
  .add('for loop', () => { let s = 0; for (let i = 0; i < 1000; i++) s += i; return s; })
  .add('reduce', () => Array.from({ length: 1000 }, (_, i) => i).reduce((a, b) => a + b, 0));

await bench.run();
console.table(bench.table());
```

`benchmark.js` is the older classic.

### Benchmark rules

1. Warm up, then run many iterations, and run multiple times.
2. Benchmark on **realistic data sizes** and shapes.
3. Prevent dead code elimination by consuming results.
4. Close other heavy programs, use a quiet machine, and compare against a baseline in the same run.
5. Look at distributions (p50, p95, p99), not only averages.
6. A micro benchmark win may not matter in the real application. Confirm with the profile and an end to end load test.
7. Keep benchmarks in version control and run in CI to catch regressions (with tolerance, since CI is noisy).

---

## 19. Load testing

Load testing measures how a **running service** behaves under traffic.

```bash
npx autocannon -c 100 -d 30 -p 10 http://localhost:3000/
```

Meaning: 100 connections, 30 seconds, 10 pipelined requests each. It reports requests per second, latency percentiles, throughput, and error counts.

Typical output sections: **Latency** table (2.5%, 50%, 97.5%, 99%, average, max), **Req/Sec**, **Bytes/Sec**, and the totals.

Other tools: `k6` (scripted scenarios in JavaScript), `wrk`, `wrk2` (constant rate, avoids coordinated omission), `artillery`, `vegeta`, `locust`.

Method:

1. Test a **production-like** environment: same Node version, same CPU limits, realistic data.
2. Start with the **baseline**, then increase load stepwise (ramp) to find the **knee**: the point where latency rises sharply.
3. Watch **server side metrics** simultaneously: CPU, event loop delay, memory, GC, database connections.
4. Test **soak** (long duration, hours) for leaks and **spike** (sudden burst) for resilience.
5. Use realistic request mixes, not one URL.
6. Avoid load-testing from the same machine as the server, because the generator competes for CPU.
7. Beware **coordinated omission**: closed-loop tools that wait for each response hide the latency users would see under a fixed arrival rate. Prefer a fixed request rate tool for latency work.

Interpreting:

- Throughput plateaus and latency grows: a bottleneck (CPU saturated, pool exhausted, lock).
- Errors appear before CPU saturation: timeouts, limits (file descriptors, DB connections, `ulimit -n`).
- p99 far above p50: queueing or GC pauses.

---

## 20. Optimization checklist

1. Set a target and a measurement method (SLO and benchmark).
2. Check **event loop delay** and CPU. Is the loop blocked?
3. Take a **CPU profile** or flamegraph under load. Fix the widest self-time function.
4. Search for sync APIs, large JSON work, regex backtracking, heavy logging in hot paths (logging is expensive; use pino with async destinations and sensible levels).
5. Check **database** timing: slow queries, N+1, missing indexes, pool saturation.
6. Parallelize independent I/O with limits.
7. Add **caching** where the hit ratio justifies it, with stampede protection.
8. **Stream** large payloads. Compress responses at the edge.
9. Watch **memory** after GC over time. Snapshot if it rises.
10. Move CPU-heavy work to **workers** and slow work to **queues**.
11. Scale **horizontally** (processes or replicas) and keep services stateless.
12. Run production with `NODE_ENV=production` (frameworks skip debug work, template caching on), a current LTS Node version, and the right heap limit.
13. Re-measure, record the result, and add a regression benchmark or alert.

---

## Quick Cheat Sheet

```bash
node --prof app.js && node --prof-process isolate-*.log > profile.txt
node --cpu-prof --cpu-prof-dir=./profiles app.js       # open .cpuprofile in DevTools / speedscope
node --inspect app.js                                  # DevTools: Profiler, Memory
node --trace-gc app.js                                 # GC log
node --trace-sync-io app.js                            # sync I/O stack traces
node --max-old-space-size=1536 app.js                  # heap limit (MB)
node --heapsnapshot-signal=SIGUSR2 app.js              # snapshot on signal
node --heapsnapshot-near-heap-limit=3 app.js           # snapshots before OOM
npx clinic doctor --autocannon / -- node app.js
npx 0x app.js
npx autocannon -c 100 -d 30 http://localhost:3000
```

```js
import { monitorEventLoopDelay, performance } from 'node:perf_hooks';
const h = monitorEventLoopDelay(); h.enable();   // h.mean, h.percentile(99), h.max in ns
performance.eventLoopUtilization();               // 0..1 busy fraction
process.memoryUsage();                            // rss, heapUsed, external, arrayBuffers
v8.writeHeapSnapshot();                           // dump heap to a file
process.hrtime.bigint();                          // monotonic ns clock
```

| Problem | Tool | Typical fix |
|---|---|---|
| CPU hot spot | Flamegraph, `--cpu-prof` | Better algorithm, cache, worker thread |
| Blocked loop | `monitorEventLoopDelay`, `--trace-sync-io` | Async APIs, chunking, workers |
| Memory leak | Heap snapshot comparison | Bound caches, remove listeners, clear timers |
| Slow DB | `EXPLAIN`, query logs | Indexes, batching, pooling |
| Big payloads | Memory graphs | Streams with `pipeline` |
| Repeated work | Hit ratio metrics | Cache with TTL, stampede control |

---

## Practice Questions

**1. What is event loop lag and how do you measure it?**

<details>
<summary>Answer</summary>

It is the delay between when a timer should fire and when it actually runs, caused by synchronous work blocking the single thread. Measure with `perf_hooks.monitorEventLoopDelay()` (histogram in nanoseconds: mean, p99, max), `performance.eventLoopUtilization()`, or a timer that compares expected and actual intervals.
</details>

**2. Walk through using `--prof`.**

<details>
<summary>Answer</summary>

Run `node --prof app.js` under realistic load, stop it, and run `node --prof-process isolate-*.log > profile.txt`. Read the summary (JavaScript, C++, GC shares) and the bottom-up profile, whose top entries with the most ticks are the hot functions along with their callers.
</details>

**3. How do you read a flamegraph?**

<details>
<summary>Answer</summary>

Each box is a function; width is the proportion of samples where it was on the stack; the callee is drawn above (or below in icicle charts) its caller; the x axis is not chronological. Look for wide boxes at the top with nothing above (high self time) as optimization targets.
</details>

**4. What signs distinguish a memory leak from normal growth?**

<details>
<summary>Answer</summary>

After garbage collections the heap floor keeps rising under steady load (a sawtooth with an upward trend), `--trace-gc` shows Mark-Compact results that do not fall back, and memory never returns after load stops. Confirm with heap snapshot comparisons and inspect retainers.
</details>

**5. Describe the three snapshot technique.**

<details>
<summary>Answer</summary>

Warm up the app, take snapshot 1, perform the suspected leaking action repeatedly, take snapshot 2, repeat and take snapshot 3. Compare snapshot 3 to 1 (or objects allocated between 1 and 2 still alive in 3) to find types with growing counts, then check their retainer chains to see what holds them.
</details>

**6. Why does `heapUsed` stay flat while `rss` grows, and what does it suggest?**

<details>
<summary>Answer</summary>

The growth is outside the V8 heap: Buffers and ArrayBuffers (`external`, `arrayBuffers`), native addons, memory fragmentation, or thread stacks. Check those fields, stream instead of buffering, and consider an allocator such as jemalloc.
</details>

**7. What is a cache stampede and how do you prevent it?**

<details>
<summary>Answer</summary>

When a hot cache entry expires, many concurrent requests all miss and hit the backend simultaneously. Prevent by sharing one in-flight promise per key, adding TTL jitter, serving stale while revalidating, or pre-warming.
</details>

**8. Why use `stream.pipeline` instead of `.pipe()` for large data?**

<details>
<summary>Answer</summary>

`pipeline` propagates errors, handles backpressure, and destroys all streams when one fails or ends early, preventing leaked file descriptors and memory. `.pipe()` does not clean up on errors.
</details>

**9. What pitfalls make micro benchmarks misleading?**

<details>
<summary>Answer</summary>

JIT warm up (first runs are slow), dead code elimination when results are unused, unrealistic data sizes, noise from other processes, looking only at averages, and optimizing code that is not the real bottleneck. Use warm up, many iterations, a library like tinybench, and confirm in a profile or load test.
</details>

**10. How should `--max-old-space-size` relate to a container memory limit?**

<details>
<summary>Answer</summary>

Set it to roughly 70 to 75 percent of the container limit so the old generation limit triggers a clean JavaScript out-of-memory error rather than the kernel killing the process (exit 137), leaving headroom for Buffers, native memory, and stacks.
</details>
