# Node.js Async Patterns

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Asynchronous Means](#1-what-asynchronous-means)
2. [Callbacks and Error-First Convention](#2-callbacks-and-error-first-convention)
3. [Callback Hell and How to Tame It](#3-callback-hell-and-how-to-tame-it)
4. [Promises](#4-promises)
5. [Async and Await](#5-async-and-await)
6. [Sequential vs Parallel Execution](#6-sequential-vs-parallel-execution)
7. [Promise Combinators](#7-promise-combinators)
8. [Converting Callbacks with util.promisify](#8-converting-callbacks-with-utilpromisify)
9. [Controlling Concurrency](#9-controlling-concurrency)
10. [Async Iterators and Generators](#10-async-iterators-and-generators)
11. [Timeouts](#11-timeouts)
12. [Retries and Backoff](#12-retries-and-backoff)
13. [Cancellation with AbortSignal](#13-cancellation-with-abortsignal)
14. [Error Handling Patterns](#14-error-handling-patterns)
15. [Advanced Patterns](#15-advanced-patterns)
16. [Pitfalls and Best Practices](#16-pitfalls-and-best-practices)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. What Asynchronous Means

Synchronous code runs line by line; each line finishes before the next starts. **Asynchronous** code starts an operation (read a file, call an API) and continues, letting the result arrive later.

```js
console.log('1');
setTimeout(() => console.log('2 (later)'), 100);
console.log('3');
// 1, 3, 2 (later)
```

Node offers three generations of async style:

| Style | Era | Example |
|---|---|---|
| Callbacks | original | `fs.readFile(p, cb)` |
| Promises | ES2015 | `fsp.readFile(p).then(...)` |
| async/await | ES2017 | `await fsp.readFile(p)` |

All three are the same machinery underneath. Modern code uses `async/await` almost everywhere, but understanding callbacks and promises is required, because libraries and the platform still expose all of them.

---

## 2. Callbacks and Error-First Convention

### 2.1 The callback

A callback is a function you pass to be called later.

```js
function fetchUser(id, callback) {
  setTimeout(() => callback(null, { id, name: 'Ann' }), 10);
}

fetchUser(1, (err, user) => {
  if (err) return console.error(err);
  console.log(user.name);
});
```

### 2.2 Error-first convention

Node's rule: the **first argument is the error** (or `null`), the rest are results. The callback is the **last** parameter.

```js
function divide(a, b, cb) {
  if (b === 0) return cb(new Error('divide by zero'));   // return to stop!
  cb(null, a / b);
}
```

Always `return` after calling the callback on error, otherwise the function continues and may call it twice.

### 2.3 Rules for well-behaved callback APIs

1. Call the callback **exactly once**.
2. Be **consistently async** (never sometimes sync, sometimes async). Use `process.nextTick(cb, ...)` or `queueMicrotask` to defer a sync result.
3. Pass an `Error` object, not a string.
4. Do not throw from inside the callback expecting the caller to catch it.

### 2.4 Why try/catch does not work

```js
try {
  fs.readFile('missing.txt', (err, data) => {
    throw new Error('boom');           // thrown later, from a different stack
  });
} catch (e) {
  console.log('never reached');
}
```

An exception thrown in a callback becomes an `uncaughtException` and crashes the process unless handled. That is why errors are passed as values in the first argument.

### 2.5 Event-style callbacks

Not all callbacks fire once: `stream.on('data', cb)`, `server.on('request', cb)` fire repeatedly. Those use `EventEmitter` (see the events note), not the error-first pattern.

---

## 3. Callback Hell and How to Tame It

### 3.1 The pyramid

```js
getUser(1, (err, user) => {
  if (err) return handle(err);
  getOrders(user.id, (err, orders) => {
    if (err) return handle(err);
    getItems(orders[0].id, (err, items) => {
      if (err) return handle(err);
      console.log(items);
    });
  });
});
```

Problems: deep nesting, repeated error handling, hard to run steps in parallel, hard to reuse.

### 3.2 Technique: name the functions

```js
function onUser(err, user) { if (err) return handle(err); getOrders(user.id, onOrders); }
function onOrders(err, orders) { if (err) return handle(err); getItems(orders[0].id, onItems); }
function onItems(err, items) { if (err) return handle(err); console.log(items); }
getUser(1, onUser);
```

Flat, but the flow is hard to read.

### 3.3 The real fix

Promises and `async/await`, covered next.

---

## 4. Promises

### 4.1 Definition

A `Promise` is an object representing a value that will exist later. States:

- **pending**: initial.
- **fulfilled**: finished with a value.
- **rejected**: failed with a reason.

A promise settles **once** and stays that way.

### 4.2 Creating

```js
const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const p = new Promise((resolve, reject) => {
  const ok = Math.random() > 0.5;
  ok ? resolve('yay') : reject(new Error('nay'));
});
```

The executor runs **synchronously**. Throwing inside it rejects the promise.

### 4.3 Consuming

```js
p.then((value) => console.log(value))
 .catch((err) => console.error(err.message))
 .finally(() => console.log('cleanup'));
```

### 4.4 Chaining

`.then` returns a **new promise**. Whatever you return becomes the next value; returning a promise waits for it.

```js
getUser(1)
  .then((user) => getOrders(user.id))        // returns a promise: waited for
  .then((orders) => orders.length)           // returns a plain value
  .then((n) => console.log(n))
  .catch(handle);                            // catches any error above
```

### 4.5 Error propagation

A rejection skips `.then` handlers until a `.catch`. A `.catch` that returns normally **recovers**, and the chain continues in fulfilled state.

```js
Promise.reject(new Error('x'))
  .catch(() => 'fallback')
  .then((v) => console.log(v));      // fallback
```

### 4.6 Common mistake: forgetting to return

```js
getUser(1).then((user) => {
  getOrders(user.id);                // BUG: not returned, chain does not wait
}).then((orders) => console.log(orders));   // undefined
```

### 4.7 Promise executors and sync throws

```js
new Promise(() => { throw new Error('sync'); }).catch((e) => console.log(e.message));  // sync
```

### 4.8 Helpers

```js
Promise.resolve(42);                 // already fulfilled
Promise.reject(new Error('x'));      // already rejected
const { promise, resolve, reject } = Promise.withResolvers();   // Node 22
setTimeout(resolve, 10, 'done');
await promise;
```

`withResolvers` exposes the settle functions outside the executor: handy for bridging event-based APIs.

### 4.9 Timing: promises are microtasks

`.then` callbacks always run asynchronously, after the current script, before timers (see the event loop note).

### 4.10 Unhandled rejections

If a promise rejects and nobody handles it, Node (since v15) **crashes the process** with `ERR_UNHANDLED_REJECTION`.

```js
Promise.reject(new Error('nobody listens'));   // process exits with code 1
```

Last-resort logging (do not use it to hide bugs):

```js
process.on('unhandledRejection', (reason, promise) => {
  console.error('unhandled', reason);
  process.exit(1);
});
```

---

## 5. Async and Await

### 5.1 Syntax

`async` makes a function return a promise. `await` pauses **that function** until a promise settles (other code keeps running).

```js
async function load(id) {
  const user = await getUser(id);
  const orders = await getOrders(user.id);
  return orders.length;
}

load(1).then(console.log);
```

The pyramid from section 3 becomes:

```js
try {
  const user = await getUser(1);
  const orders = await getOrders(user.id);
  const items = await getItems(orders[0].id);
  console.log(items);
} catch (err) {
  handle(err);
}
```

### 5.2 Rules

- `await` works only inside `async` functions (and at the top level of ES modules).
- `async` functions **always** return a promise; returned values are wrapped, thrown errors become rejections.
- `await` accepts any value; non-promises are wrapped (`await 5` still yields to the microtask queue).

```js
async function f() { return 1; }
f();            // Promise { 1 }
async function g() { throw new Error('x'); }
g();            // Promise { <rejected> }
```

### 5.3 Top-level await

In ESM (`.mjs` or `"type": "module"`):

```js
const config = JSON.parse(await fsp.readFile('config.json', 'utf8'));
```

Not available in CommonJS; wrap in an async IIFE:

```js
(async () => {
  await main();
})().catch((e) => { console.error(e); process.exitCode = 1; });
```

### 5.4 `return await` in try/catch

```js
async function a() {
  try {
    return await risky();       // errors caught here
  } catch { return 'fallback'; }
}
async function b() {
  try {
    return risky();             // NOT caught: promise returned un-awaited
  } catch { return 'fallback'; }
}
```

### 5.5 Execution order with await (verified)

```js
async function a() { console.log('a1'); await b(); console.log('a2'); }
async function b() { console.log('b'); }
console.log('s');
a();
console.log('e');
// s, a1, b, e, a2
```

Code before the first `await` is synchronous. The rest runs later as a microtask.

### 5.6 Await in loops

```js
for (const id of ids) {
  const u = await getUser(id);          // sequential: one at a time
}
```

`forEach` does **not** wait for async callbacks:

```js
ids.forEach(async (id) => { await getUser(id); });   // fire and forget, errors unhandled
console.log('runs before any user is loaded');
```

Use `for...of` (sequential) or `Promise.all(ids.map(...))` (parallel).

### 5.7 Async methods, arrows, class methods

```js
const fn = async () => {};
class Repo { async find(id) { return await db.get(id); } }
const obj = { async load() {} };
```

Constructors cannot be async. Use a static factory: `static async create() { ... }`.

---

## 6. Sequential vs Parallel Execution

### 6.1 Sequential: when each step needs the previous result

```js
const a = await step1();
const b = await step2(a);
```

### 6.2 Accidental sequential: independent work

```js
const user = await getUser();         // 100 ms
const posts = await getPosts();       // 100 ms
// total ~200 ms although they are independent
```

### 6.3 Parallel with `Promise.all`

```js
const [user, posts] = await Promise.all([getUser(), getPosts()]);
// total ~100 ms
```

Or start first, await later:

```js
const userP = getUser();
const postsP = getPosts();
const user = await userP;
const posts = await postsP;
```

Caution: if the first await throws, `postsP` may later reject unhandled. `Promise.all` handles this properly.

### 6.4 Measuring (verified)

```js
import { setTimeout as sleep } from 'node:timers/promises';
console.time('seq');   await sleep(50); await sleep(50);              console.timeEnd('seq');   // ~100ms
console.time('par');   await Promise.all([sleep(50), sleep(50)]);     console.timeEnd('par');   // ~50ms
```

### 6.5 Mapping a list in parallel

```js
const users = await Promise.all(ids.map((id) => getUser(id)));
```

Order of results matches the input order, regardless of completion order.

### 6.6 Sequential mapping

```js
const out = [];
for (const id of ids) out.push(await getUser(id));
```

or with `reduce` to build a chain (less readable):

```js
await ids.reduce((p, id) => p.then(() => work(id)), Promise.resolve());
```

### 6.7 When sequential is required

- Operations depend on each other.
- Rate-limited APIs.
- Writing to the same file or row in order.
- Ordering of side effects matters.

### 6.8 Unbounded parallelism is dangerous

`Promise.all` over 100,000 items starts 100,000 operations at once. See section 9.

---

## 7. Promise Combinators

All take an iterable of promises (or values).

### 7.1 `Promise.all`: all must succeed

```js
const results = await Promise.all([p1, p2, p3]);   // array, same order
```

Rejects **immediately** on the first rejection (the rest keep running but their results are ignored; there is no cancellation).

### 7.2 `Promise.allSettled`: never rejects

```js
const r = await Promise.allSettled([Promise.resolve(1), Promise.reject(new Error('x'))]);
// [ { status: 'fulfilled', value: 1 },
//   { status: 'rejected',  reason: Error: x } ]
const ok = r.filter((x) => x.status === 'fulfilled').map((x) => x.value);
```

Use when you want every outcome (batch jobs, health checks).

### 7.3 `Promise.race`: first to settle (success or failure)

```js
const winner = await Promise.race([
  slowCall(),
  new Promise((_, rej) => setTimeout(rej, 1000, new Error('timeout'))),
]);
```

### 7.4 `Promise.any`: first to **fulfill**

```js
const fastest = await Promise.any([mirror1(), mirror2(), mirror3()]);
```

If all reject: `AggregateError` with `.errors`:

```js
try { await Promise.any([Promise.reject(1)]); }
catch (e) { console.log(e.constructor.name, e.errors); }   // AggregateError [ 1 ]
```

### 7.5 Comparison

| Combinator | Resolves when | Rejects when |
|---|---|---|
| `all` | all fulfilled | any rejects (first) |
| `allSettled` | all settled | never |
| `race` | first settles | first settles with rejection |
| `any` | first fulfills | all reject (AggregateError) |

### 7.6 Empty arrays

`Promise.all([])` resolves to `[]`; `Promise.race([])` never settles; `Promise.any([])` rejects with an AggregateError.

### 7.7 Other useful statics

```js
Promise.try?.(fn);                                   // newer: run fn, wrap result/throw as promise
const { promise, resolve } = Promise.withResolvers();
await Array.fromAsync(asyncIterable);                // Node 22: collect an async iterable into an array
```

---

## 8. Converting Callbacks with util.promisify

### 8.1 Basic use

```js
import { promisify } from 'node:util';
import { randomBytes } from 'node:crypto';

const randomBytesP = promisify(randomBytes);
const buf = await randomBytesP(8);
```

Works on any function whose **last parameter** is an error-first callback.

### 8.2 Manual promise wrapper

When the function does not follow the convention (events, multiple results):

```js
function once(emitter, ok, bad) {
  return new Promise((resolve, reject) => {
    emitter.once(ok, resolve);
    emitter.once(bad, reject);
  });
}
```

Node's `events.once(emitter, 'name')` already does this (see the events note).

### 8.3 Built-in promise APIs

`fs/promises`, `timers/promises`, `stream/promises`, `dns/promises`, `readline/promises`.

```js
import { setTimeout as sleep } from 'node:timers/promises';
await sleep(100);
```

### 8.4 Mixing callback code into async/await

```js
function legacyApi(opts, cb) { /* ... */ }

const result = await new Promise((resolve, reject) => {
  legacyApi({ a: 1 }, (err, data) => (err ? reject(err) : resolve(data)));
});
```

### 8.5 The reverse

`util.callbackify(asyncFn)` makes a callback-style function from an async function.

---

## 9. Controlling Concurrency

Between "one at a time" and "everything at once" lies **bounded concurrency**: at most N operations in flight.

### 9.1 Why

- Avoid `EMFILE` (too many open files).
- Respect API rate limits and connection pools.
- Avoid memory spikes.

### 9.2 Simple worker-pool implementation

```js
async function mapLimit(items, limit, fn) {
  const results = new Array(items.length);
  let next = 0;
  async function worker() {
    while (true) {
      const i = next++;
      if (i >= items.length) return;
      results[i] = await fn(items[i], i);
    }
  }
  await Promise.all(Array.from({ length: Math.min(limit, items.length) }, worker));
  return results;
}

const pages = await mapLimit(urls, 5, (u) => fetch(u).then((r) => r.text()));
```

`next++` is safe because JavaScript is single threaded: no two workers read the same index.

### 9.3 Batches (simpler but less efficient)

```js
for (let i = 0; i < items.length; i += 10) {
  await Promise.all(items.slice(i, i + 10).map(work));   // waits for slowest of each batch
}
```

The worker pool keeps all slots busy; batching idles on the slowest item.

### 9.4 Semaphore

```js
class Semaphore {
  #free; #waiters = [];
  constructor(n) { this.#free = n; }
  async acquire() {
    if (this.#free > 0) { this.#free--; return; }
    await new Promise((r) => this.#waiters.push(r));
  }
  release() {
    const next = this.#waiters.shift();
    if (next) next(); else this.#free++;
  }
}

const sem = new Semaphore(3);
async function limited(task) {
  await sem.acquire();
  try { return await task(); } finally { sem.release(); }
}
```

### 9.5 Libraries

`p-limit`, `p-queue`, `async` (`mapLimit`), `bottleneck` (rate limiting with time windows).

### 9.6 Rate limiting by time

```js
import { setTimeout as sleep } from 'node:timers/promises';
for (const item of items) {
  await work(item);
  await sleep(200);          // at most ~5 per second
}
```

---

## 10. Async Iterators and Generators

### 10.1 Idea

An **async iterable** produces values over time. Consume it with `for await...of`.

```js
async function* countdown(n) {
  while (n > 0) {
    await sleep(100);
    yield n--;
  }
}

for await (const v of countdown(3)) console.log(v);   // 3 2 1
```

### 10.2 Who produces async iterables

- Readable streams: `for await (const chunk of stream)`.
- `readline` interfaces: `for await (const line of rl)`.
- `events.on(emitter, 'x')`.
- `fs.opendir`, `fsp.watch`, `fsp.glob`.
- `timers/promises.setInterval`.
- Your own `async function*`.

### 10.3 Pagination as an async generator

```js
async function* allUsers() {
  let page = 1;
  while (true) {
    const { data, hasMore } = await fetchPage(page++);
    yield* data;                       // yield each item
    if (!hasMore) return;
  }
}

for await (const user of allUsers()) {
  if (user.banned) break;              // break stops fetching more pages
}
```

Consumers pull one item at a time, giving natural **backpressure**: no further page is fetched until the loop asks.

### 10.4 Early exit cleanup

`break`, `return` or a thrown error inside `for await` calls the iterator's `return()`, running `finally` blocks in generators:

```js
async function* withConn() {
  const c = await open();
  try { while (true) yield await c.next(); }
  finally { await c.close(); }         // runs even on break
}
```

### 10.5 Collecting

```js
const arr = await Array.fromAsync(countdown(3));    // [3, 2, 1]
```

### 10.6 Composing

```js
async function* map(iter, fn) { for await (const x of iter) yield fn(x); }
async function* filter(iter, fn) { for await (const x of iter) if (await fn(x)) yield x; }

for await (const line of filter(map(rl, (l) => l.trim()), (l) => l.length)) { /* ... */ }
```

Node streams also have `readable.map()`, `.filter()`, `.take()`, `.toArray()`.

### 10.7 Parallel consumption is not automatic

`for await` handles one item at a time. For concurrent processing of items use a worker pool pattern or `stream.Readable.from(iter).map(fn, { concurrency: 4 })`.

---

## 11. Timeouts

### 11.1 With `AbortSignal.timeout`

```js
try {
  const res = await fetch(url, { signal: AbortSignal.timeout(3000) });
} catch (e) {
  if (e.name === 'TimeoutError') console.log('too slow');
  else throw e;
}
```

### 11.2 Generic wrapper with `Promise.race`

```js
function withTimeout(promise, ms, message = 'timeout') {
  let timer;
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error(message)), ms);
  });
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer));
}

await withTimeout(slowOperation(), 2000);
```

Important: `race` does **not cancel** the slow operation; it keeps running in the background. Pass an `AbortSignal` to the operation when possible.

### 11.3 `timers/promises` with a signal

```js
import { setTimeout as sleep } from 'node:timers/promises';
const ac = new AbortController();
const p = sleep(10_000, null, { signal: ac.signal });
ac.abort();
await p.catch((e) => console.log(e.name));    // AbortError
```

### 11.4 Always clear timers

A forgotten timer keeps the process alive and wastes memory: `clearTimeout` in `finally`, or `.unref()`.

---

## 12. Retries and Backoff

### 12.1 Simple retry

```js
async function retry(fn, { retries = 3, delay = 200 } = {}) {
  let lastErr;
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      return await fn(attempt);
    } catch (err) {
      lastErr = err;
      if (attempt < retries) await sleep(delay);
    }
  }
  throw lastErr;
}
```

### 12.2 Exponential backoff with jitter

Fixed retry intervals cause many clients to hammer a recovering service at the same moment. Back off exponentially and add randomness.

```js
async function retry(fn, {
  retries = 5,
  base = 100,
  max = 5000,
  shouldRetry = () => true,
  signal,
} = {}) {
  for (let attempt = 0; ; attempt++) {
    try {
      return await fn({ attempt, signal });
    } catch (err) {
      if (attempt >= retries || !shouldRetry(err) || signal?.aborted) throw err;
      const exp = Math.min(max, base * 2 ** attempt);
      const wait = Math.random() * exp;                 // "full jitter"
      await sleep(wait, null, { signal });
    }
  }
}

const data = await retry(
  ({ signal }) => fetchJson(url, { signal }),
  {
    retries: 4,
    shouldRetry: (e) => e.status >= 500 || e.code === 'ECONNRESET',
    signal: AbortSignal.timeout(30_000),
  },
);
```

### 12.3 Rules for retrying

1. Only retry **transient** errors (network resets, 429, 5xx, timeouts). Never retry 400, 401, 404 or validation errors.
2. Only retry **idempotent** operations, or use idempotency keys (a retried payment must not charge twice).
3. Cap attempts and total time.
4. Respect `Retry-After` headers.
5. Add jitter.
6. Log each failure with attempt number.

### 12.4 Circuit breaker (concept)

After N consecutive failures stop calling the dependency for a cool-down period and fail fast; then probe with a single request. Libraries: `opossum`.

---

## 13. Cancellation with AbortSignal

### 13.1 Passing a signal down

```js
async function download(url, signal) {
  const res = await fetch(url, { signal });
  const text = await res.text();
  signal.throwIfAborted();                 // check between steps
  return text;
}

const ac = new AbortController();
const p = download('https://example.com', ac.signal);
setTimeout(() => ac.abort(new Error('user cancelled')), 50);
await p;
```

### 13.2 Combining signals

```js
const signal = AbortSignal.any([userSignal, AbortSignal.timeout(5000)]);
```

### 13.3 Supporting signals in your own function

```js
function sleep(ms, signal) {
  return new Promise((resolve, reject) => {
    signal?.throwIfAborted();
    const t = setTimeout(() => { cleanup(); resolve(); }, ms);
    const onAbort = () => { clearTimeout(t); reject(signal.reason); };
    const cleanup = () => signal?.removeEventListener('abort', onAbort);
    signal?.addEventListener('abort', onAbort, { once: true });
  });
}
```

### 13.4 Cancel a group

One controller shared by many operations cancels them all:

```js
const ac = new AbortController();
await Promise.all(urls.map((u) => fetch(u, { signal: ac.signal }))).catch(() => ac.abort());
```

### 13.5 Cancellation in loops and iterators

```js
for await (const chunk of stream) {
  if (signal.aborted) break;
}
```

`stream.pipeline(a, b, { signal })` and `events.on(em, 'x', { signal })` end cleanly on abort.

### 13.6 Telling abort from failure

```js
catch (e) {
  if (e.name === 'AbortError') return;      // expected, not an error
  throw e;
}
```

---

## 14. Error Handling Patterns

### 14.1 try/catch/finally

```js
let conn;
try {
  conn = await db.connect();
  return await conn.query(sql);
} catch (err) {
  throw new Error(`query failed: ${err.message}`, { cause: err });
} finally {
  await conn?.release();
}
```

`cause` preserves the original error chain.

### 14.2 Handling per-item errors in a batch

```js
const results = await Promise.allSettled(ids.map(load));
const failures = results.filter((r) => r.status === 'rejected');
if (failures.length) console.warn(`${failures.length} failed`, failures[0].reason);
```

### 14.3 Go-style tuples (use sparingly)

```js
const to = (p) => p.then((v) => [null, v], (e) => [e]);
const [err, user] = await to(getUser(1));
if (err) return handle(err);
```

### 14.4 Operational vs programmer errors

- **Operational** (ENOENT, timeouts, 503): expected at runtime; handle, retry or report.
- **Programmer** (TypeError, undefined access): a bug; fail fast, log, let the process supervisor restart.

### 14.5 Global safety nets

```js
process.on('unhandledRejection', (reason) => { log(reason); process.exit(1); });
process.on('uncaughtException', (err) => { log(err); process.exit(1); });
```

After an uncaught exception the process state is unreliable; log and exit.

### 14.6 Do not swallow

```js
try { await risky(); } catch {}       // silent failures are the hardest bugs
```

At least log with context.

### 14.7 Fire-and-forget safely

```js
sendAnalytics(event).catch((e) => log.warn('analytics failed', e));
```

Never leave a promise floating without a `catch` (or `void` plus a handler), or you risk crashing on unhandled rejection. A linter rule (`@typescript-eslint/no-floating-promises`) catches this.

---

## 15. Advanced Patterns

### 15.1 Memoizing async calls (deduplicate in-flight requests)

```js
const inflight = new Map();
function cached(key, loader) {
  if (!inflight.has(key)) {
    const p = loader(key).finally(() => inflight.delete(key));
    inflight.set(key, p);
  }
  return inflight.get(key);
}
// 100 concurrent calls for the same key trigger one real request
```

### 15.2 Async queue (serialize tasks)

```js
class Queue {
  #tail = Promise.resolve();
  add(task) {
    const run = this.#tail.then(task);
    this.#tail = run.catch(() => {});       // keep going after a failure
    return run;
  }
}
const q = new Queue();
q.add(() => writeToFile('a'));
q.add(() => writeToFile('b'));              // runs after a finishes
```

### 15.3 Producer-consumer with an async iterator

```js
import { on, EventEmitter } from 'node:events';
const ee = new EventEmitter();
setTimeout(() => { ee.emit('job', 1); ee.emit('job', 2); }, 10);

const ac = new AbortController();
setTimeout(() => ac.abort(), 50);
try {
  for await (const [job] of on(ee, 'job', { signal: ac.signal })) {
    console.log('job', job);
  }
} catch (e) { if (e.name !== 'AbortError') throw e; }
```

### 15.4 Lazy initialization (singleton promise)

```js
let dbPromise;
const getDb = () => (dbPromise ??= connect());
```

All callers share one connection attempt. If it fails, reset `dbPromise` so later calls can retry.

### 15.5 Parallel with early exit on first error and cancel the rest

```js
async function allOrCancel(tasks) {
  const ac = new AbortController();
  try {
    return await Promise.all(tasks.map((t) => t(ac.signal)));
  } catch (e) {
    ac.abort();
    throw e;
  }
}
```

### 15.6 Debounce and throttle for async handlers

```js
function debounce(fn, ms) {
  let t;
  return (...a) => { clearTimeout(t); t = setTimeout(() => fn(...a), ms); };
}
```

### 15.7 `AsyncLocalStorage` for request context

```js
import { AsyncLocalStorage } from 'node:async_hooks';
const als = new AsyncLocalStorage();

http.createServer((req, res) => {
  als.run({ reqId: crypto.randomUUID() }, async () => {
    await handle(req, res);               // anywhere deeper: als.getStore().reqId
  });
});
```

Carries context across `await`s without passing parameters.

### 15.8 Event to promise bridging

```js
import { once } from 'node:events';
const [value] = await once(emitter, 'ready');
```

### 15.9 Thenables

Any object with a `then(resolve, reject)` method can be awaited. Libraries such as query builders use this. Be careful that returning a thenable from an async function triggers its `then`.

---

## 16. Pitfalls and Best Practices

1. Prefer `async/await`; use promises directly for combinators; callbacks only where unavoidable.
2. Parallelize independent work with `Promise.all`; do not `await` in a loop unless order matters.
3. Bound concurrency for large lists.
4. Never leave promises floating; always `await` or attach `.catch`.
5. `forEach(async ...)` does not wait; use `for...of` or `Promise.all(map())`.
6. `Promise.race` does not cancel losers: pass an `AbortSignal`.
7. `Promise.all` fails fast; use `allSettled` when you need every result.
8. Use `return await` inside `try` blocks when you need to catch rejections.
9. Retry only transient errors on idempotent operations with backoff and jitter.
10. Use `AbortSignal.timeout()` for time limits on fetch and other APIs.
11. Callback APIs: always error-first, always once, never sometimes-sync.
12. Wrap errors with `cause` to keep context.
13. Do not use `async` where nothing is awaited; it only adds overhead and wraps throws.
14. Keep async generators' cleanup in `finally`.
15. Avoid mixing styles in one function (half `.then`, half `await`).

---

## Quick Cheat Sheet

```js
// callbacks
fn(arg, (err, result) => { if (err) return handle(err); /* ... */ });

// promises
new Promise((resolve, reject) => {});
p.then(onOk).catch(onErr).finally(onDone);
const { promise, resolve, reject } = Promise.withResolvers();

// async/await
const x = await p;        try { await p } catch (e) {} finally {}

// combinators
await Promise.all([a, b]);          // all or fail fast
await Promise.allSettled([a, b]);   // every outcome
await Promise.race([a, b]);         // first settle
await Promise.any([a, b]);          // first success

// convert
promisify(cbFn);  callbackify(asyncFn);  once(emitter, 'evt');

// iterate
for await (const x of asyncIterable) {}
await Array.fromAsync(asyncIterable);

// time and cancel
AbortSignal.timeout(ms);   AbortSignal.any([a, b]);   signal.throwIfAborted();
await sleep(ms, null, { signal });
```

| Need | Use |
|---|---|
| independent calls | `Promise.all` |
| many items, limited | worker pool / `p-limit` |
| partial failures OK | `allSettled` |
| fastest mirror | `any` |
| deadline | `AbortSignal.timeout` |
| flaky network | retry + backoff + jitter |
| paginated data | async generator |
| serialize writes | promise queue |
| per-request context | `AsyncLocalStorage` |

---

## Practice Questions

**1. What does the error-first callback convention say?**

<details><summary>Answer</summary>

The callback is the last argument, its first parameter is an error (or `null` on success), followed by result values: `cb(err, data)`. It must be called exactly once and consistently asynchronously.
</details>

**2. Why does `try { fs.readFile(p, cb) } catch {}` not catch errors thrown inside `cb`?**

<details><summary>Answer</summary>

The callback runs later from the event loop with a fresh call stack; the `try` block has already finished. Errors must be passed as values or handled inside the callback.
</details>

**3. What is wrong with this code and how do you fix it?**

```js
ids.forEach(async (id) => { await save(id); });
console.log('done');
```

<details><summary>Answer</summary>

`forEach` ignores the returned promises, so `done` prints before saves complete and errors become unhandled rejections. Use `await Promise.all(ids.map(save))` (parallel) or `for (const id of ids) await save(id)` (sequential).
</details>

**4. Total time of these two snippets, with each `sleep(100)`?**

```js
await sleep(100); await sleep(100);
await Promise.all([sleep(100), sleep(100)]);
```

<details><summary>Answer</summary>

About 200 ms for the first (sequential) and about 100 ms for the second (parallel).
</details>

**5. Difference between `Promise.all`, `allSettled`, `race` and `any`?**

<details><summary>Answer</summary>

`all` fulfills with all values or rejects on the first rejection; `allSettled` never rejects and reports each outcome; `race` settles with the first settled promise; `any` fulfills with the first fulfillment and rejects with `AggregateError` only if all reject.
</details>

**6. Does `Promise.race([op, timeout])` stop `op` when the timeout wins?**

<details><summary>Answer</summary>

No. The slower promise keeps running. To really cancel, pass an `AbortSignal` (for example `AbortSignal.timeout(ms)`) to the underlying operation.
</details>

**7. Why add jitter to exponential backoff?**

<details><summary>Answer</summary>

Without randomness, many clients retry at exactly the same times (thundering herd) and keep overloading a recovering service. Jitter spreads retries out.
</details>

**8. What happens to an unhandled promise rejection in Node 22?**

<details><summary>Answer</summary>

The process emits `unhandledRejection`; with no handler it throws and exits with code 1 (default `--unhandled-rejections=throw`).
</details>

**9. Why does `return risky()` inside `try/catch` in an async function fail to catch rejections, while `return await risky()` does?**

<details><summary>Answer</summary>

Without `await` the promise is returned to the caller and the function exits the `try` block before it settles, so the `catch` is bypassed. `await` suspends inside the `try`, so a rejection is thrown there.
</details>

**10. How do you process a paginated API lazily and stop early?**

<details><summary>Answer</summary>

Write an `async function*` that fetches a page, `yield*`s its items and loops; consume it with `for await` and `break` when done. `break` calls the generator's `return()`, so no more pages are fetched and `finally` cleanup runs.
</details>
