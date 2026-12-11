# Node.js Event Loop

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why an Event Loop](#1-why-an-event-loop)
2. [The Call Stack](#2-the-call-stack)
3. [Node Architecture: V8, libuv, Thread Pool](#3-node-architecture-v8-libuv-thread-pool)
4. [Phases of the Event Loop](#4-phases-of-the-event-loop)
5. [Timers Phase](#5-timers-phase)
6. [Pending Callbacks, Idle and Prepare](#6-pending-callbacks-idle-and-prepare)
7. [The Poll Phase](#7-the-poll-phase)
8. [The Check Phase and setImmediate](#8-the-check-phase-and-setimmediate)
9. [Close Callbacks](#9-close-callbacks)
10. [process.nextTick and Microtasks](#10-processnexttick-and-microtasks)
11. [setTimeout vs setImmediate vs nextTick](#11-settimeout-vs-setimmediate-vs-nexttick)
12. [The Thread Pool](#12-the-thread-pool)
13. [Blocking the Event Loop](#13-blocking-the-event-loop)
14. [Keeping the Process Alive: ref and unref](#14-keeping-the-process-alive-ref-and-unref)
15. [Ordering Puzzles](#15-ordering-puzzles)
16. [Measuring the Loop](#16-measuring-the-loop)
17. [Pitfalls and Best Practices](#17-pitfalls-and-best-practices)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. Why an Event Loop

JavaScript runs your code on **one thread**. A server must still handle thousands of connections. The trick: do not wait. When code asks for something slow (disk, network, timer), Node hands the job to the operating system or a helper thread and keeps running other code. When the result is ready, a **callback** is queued, and the **event loop** runs it when the main thread is free.

```js
console.log('start');
setTimeout(() => console.log('timer'), 1000);
console.log('end');
// start
// end
// timer   (one second later)
```

Analogy: a single waiter (the thread) takes orders from many tables, passes them to the kitchen (OS and thread pool) and delivers dishes as they are ready, rather than standing at one table until its meal is cooked.

Key consequences:

- Node is great at **I/O-bound** work (many waits).
- Node is weak at **CPU-bound** work in the main thread (it blocks everyone).
- Your JavaScript is never run in parallel with other JavaScript (in one thread); data races inside plain JS do not happen.

---

## 2. The Call Stack

The **call stack** records which function is currently running. Calling a function pushes a frame; returning pops it. JavaScript runs one frame at a time to completion ("run-to-completion").

```js
function c() { console.log('c'); }
function b() { c(); }
function a() { b(); }
a();
```

Stack over time:

```
[a]            a() called
[a, b]         b() called
[a, b, c]      c() called, logs 'c'
[a, b]         c returns
[a]            b returns
[]             a returns, stack empty
```

Only when the stack is **empty** can the event loop pick the next callback. That is why a long synchronous function freezes timers, requests and everything else.

### 2.1 Stack overflow

```js
function recurse() { recurse(); }
recurse();      // RangeError: Maximum call stack size exceeded
```

### 2.2 Tasks and the stack

Every callback (timer, I/O completion, event handler) starts with an empty stack, runs to completion, and returns. Throwing an uncaught error from a callback therefore cannot be caught by a surrounding `try/catch` that has already returned:

```js
try {
  setTimeout(() => { throw new Error('late'); }, 0);
} catch (e) {
  console.log('never runs');        // try block finished long ago
}
```

---

## 3. Node Architecture: V8, libuv, Thread Pool

```
Your JavaScript
      |
     V8 engine (runs JS, call stack, heap, microtask queue)
      |
 Node bindings (C++)  -- fs, net, crypto, zlib, dns ...
      |
   libuv  -- event loop, thread pool, async I/O abstraction
      |
 Operating system  (epoll on Linux, kqueue on macOS, IOCP on Windows)
```

- **V8** executes JavaScript and manages memory.
- **libuv** implements the event loop and cross-platform async I/O.
- **Network I/O** (sockets, HTTP) uses OS facilities (epoll/kqueue/IOCP): non-blocking, **no threads**.
- **File system, DNS lookup (`getaddrinfo`), crypto, zlib** use the **libuv thread pool** (default 4 threads).

So "Node is single threaded" really means: your JS runs on one thread, but Node itself uses other threads internally.

---

## 4. Phases of the Event Loop

Each pass through the loop is called a **tick** (or iteration). It cycles through ordered phases, each with a FIFO queue of callbacks.

```
   ┌───────────────────────────┐
┌─>│          timers           │  setTimeout / setInterval callbacks due
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │  deferred system-level callbacks (e.g. some TCP errors)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │  internal only
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐        incoming:
│  │           poll            │<─────  connections, data, file I/O results
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │  setImmediate callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │  socket.on('close'), etc.
   └───────────────────────────┘
```

Between **every individual callback** (in Node 11+) Node drains `process.nextTick` queue and then the promise microtask queue. These are not phases; they run "in between".

The loop keeps going while there is pending work (active handles such as timers, sockets, servers, or requests). When none remain, the process exits.

---

## 5. Timers Phase

### 5.1 What it does

Runs callbacks of expired `setTimeout`/`setInterval` timers, in order of expiry time.

```js
setTimeout(() => console.log('A'), 10);
setTimeout(() => console.log('B'), 5);
// B, then A
```

### 5.2 The delay is a **minimum**

A timer says "run no earlier than N ms from now". The actual time depends on when the loop reaches the timers phase and how long other callbacks take.

```js
const start = Date.now();
setTimeout(() => console.log('fired after', Date.now() - start, 'ms'), 50);
while (Date.now() - start < 200) {}    // busy loop for 200 ms
// fired after ~200 ms, not 50
```

### 5.3 Minimum resolution

`setTimeout(fn, 0)` is coerced to 1 ms. Delays larger than 2^31-1 ms (about 24.8 days) are set to 1 ms with a warning.

### 5.4 Same delay, insertion order

Timers with the same duration are kept in a list and fire in the order created.

### 5.5 `setInterval` drift

An interval is scheduled relative to when the previous callback **started**, but never overlaps; if a callback runs longer than the interval, the next run is delayed. For tasks that must not overlap use recursive `setTimeout`:

```js
async function loop() {
  await doWork();
  setTimeout(loop, 1000);     // next run 1s AFTER work finishes
}
loop();
```

### 5.6 Cancelling

```js
const t = setTimeout(fn, 1000);
clearTimeout(t);
const i = setInterval(fn, 1000);
clearInterval(i);
```

In Node, `setTimeout` returns a `Timeout` object (not a number as in browsers) with `ref()`, `unref()`, `refresh()`, `hasRef()`.

```js
t.refresh();            // restart the timer countdown
```

### 5.7 Timers use a priority structure

Node keeps timers in lists grouped by duration, and a priority queue by next expiry; adding thousands of timers with the same delay is cheap.

---

## 6. Pending Callbacks, Idle and Prepare

- **Pending callbacks**: executes I/O callbacks deferred from the previous iteration, for example some `ECONNREFUSED` errors reported by TCP sockets on certain systems.
- **Idle, prepare**: used internally by libuv. You cannot schedule anything here.

For day-to-day coding these phases are invisible. Know their names for interviews, then focus on timers, poll and check.

---

## 7. The Poll Phase

The poll phase has two jobs:

1. Calculate how long it should **block and wait** for I/O.
2. Process events in the **poll queue** (completed file reads, incoming sockets, data arriving).

### 7.1 Behaviour when the queue is not empty

Run callbacks one by one until the queue is empty or a system-dependent limit is reached.

### 7.2 Behaviour when the queue is empty

- If `setImmediate` callbacks are scheduled: end the poll phase and move on to **check**.
- If not: wait for new I/O events, but only until the nearest timer is due, then wrap around to the timers phase.
- If there are no timers, no immediates and no active handles: nothing is left; the loop (and process) ends.

### 7.3 Why this matters

When Node is idle, it sleeps in the poll phase (using almost no CPU), woken by the OS when data arrives or a timer is due. That is how an idle server uses ~0% CPU.

### 7.4 Example: poll waits for timers

```js
setTimeout(() => console.log('timer at 100ms'), 100);
// poll phase blocks up to ~100ms, then loop returns to timers
```

### 7.5 What counts as I/O callbacks here

- A TCP socket received data (`'data'` event).
- A new connection to a server (`'connection'`).
- A `fs.readFile` callback (the thread pool signals completion, libuv delivers it in poll).
- HTTP request handlers.

---

## 8. The Check Phase and setImmediate

`setImmediate(fn)` queues `fn` to run in the **check** phase, right after poll.

```js
fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
});
// ALWAYS: immediate, then timeout   (inside an I/O callback)
```

Why: we are in the poll phase; the next phase is check (immediate), and only after wrapping around does the timers phase run.

### 8.1 From the main module: nondeterministic

```js
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
```

The order depends on process performance: if the loop starts and 1 ms has already elapsed, the timer runs first; otherwise immediate first. Do not rely on it.

### 8.2 When to use `setImmediate`

- Yield to the loop so I/O can proceed, splitting long CPU work into chunks (see section 13).
- Run something after the current I/O callbacks complete.

### 8.3 Cancelling

```js
const im = setImmediate(fn);
clearImmediate(im);
```

### 8.4 Recursive `setImmediate` vs `nextTick`

Recursive `setImmediate` does not starve I/O: each new immediate is processed in the next loop iteration. Recursive `process.nextTick` **does** starve it (section 10).

---

## 9. Close Callbacks

Callbacks for closed resources run here: `socket.on('close')`, `server.close(cb)`, handles destroyed with `uv_close`.

```js
const net = require('node:net');
const srv = net.createServer().listen(0, () => {
  srv.close(() => console.log('server closed'));
});
```

`process.on('exit')` is separate: fires when the loop ends, and only synchronous work is allowed inside.

---

## 10. process.nextTick and Microtasks

Two special queues are drained **between** callbacks, before the loop proceeds.

### 10.1 The nextTick queue

`process.nextTick(fn)` runs `fn` right after the current operation completes, before anything else, even before promises.

### 10.2 The microtask queue (V8)

Holds promise reactions (`.then`, `.catch`, `.finally`, continuation after `await`) and `queueMicrotask` callbacks.

### 10.3 Priority

After the current JavaScript finishes (stack empty), Node does:

1. Drain **all** `process.nextTick` callbacks (including ones added meanwhile).
2. Drain **all** microtasks (including new ones).
3. If new nextTicks were queued by microtasks, repeat from step 1.
4. Continue with the event loop.

```js
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));
console.log('sync');
// sync
// nextTick
// promise
```

(In ES modules the main code itself runs inside a promise job, so there the promise callback may come before nextTick. Run it as CommonJS to see this order.)

### 10.4 Verified detailed ordering

```js
process.nextTick(() => {
  console.log('tick A');
  Promise.resolve().then(() => console.log('promise from tick'));
  process.nextTick(() => console.log('tick B'));
});
Promise.resolve().then(() => {
  console.log('promise A');
  process.nextTick(() => console.log('tick from promise'));
});
// tick A
// tick B             (nextTick queue fully drained first)
// promise A
// promise from tick  (microtask queue drained fully before ticks it created)
// tick from promise
```

### 10.5 Starvation

Both queues are drained completely, so endless recursion in them blocks the loop forever:

```js
function spin() { process.nextTick(spin); }
spin();                          // timers and I/O never run
setTimeout(() => console.log('never'), 0);
```

The same applies to a never-ending chain of promise `.then`s.

### 10.6 Why `nextTick` exists

To let an API be **consistently asynchronous**, and to give callers a chance to attach handlers after construction:

```js
class Thing extends EventEmitter {
  constructor() {
    super();
    // emitting right here would fire before the caller attached listeners
    process.nextTick(() => this.emit('ready'));
  }
}
new Thing().on('ready', () => console.log('got it'));
```

Callbacks should be **either always sync or always async** ("do not release Zalgo"):

```js
function maybeAsync(cached, cb) {
  if (cached) return cb(null, cached);             // sync sometimes: BAD
  fs.readFile('x', cb);                            // async other times
}
// fix: if (cached) return process.nextTick(cb, null, cached);
```

### 10.7 Which to choose

- Prefer `queueMicrotask` or promises in modern code.
- Use `process.nextTick` mainly in library code for emit-after-construct or error reporting.
- Use `setImmediate` when you want to let I/O run first.

### 10.8 `await` and microtasks

`await x` schedules the rest of the function as a microtask when `x` settles.

```js
async function a() { console.log('a1'); await b(); console.log('a2'); }
async function b() { console.log('b'); }
console.log('s');
setTimeout(() => console.log('t'), 0);
a();
new Promise(r => { console.log('p'); r(); }).then(() => console.log('then'));
console.log('e');
// s, a1, b, p, e, a2, then, t
```

Code before the first `await` runs synchronously; `a2` and `then` are microtasks (in order queued); the timer comes last.

---

## 11. setTimeout vs setImmediate vs nextTick

| API | Runs | Notes |
|---|---|---|
| `process.nextTick` | right after current operation, before promises | can starve loop |
| `Promise.then`/`queueMicrotask` | after nextTick, before next phase | can starve loop |
| `setImmediate` | check phase of this iteration | friendly to I/O |
| `setTimeout(fn, 0)` | timers phase, next iteration (min 1 ms) | order vs immediate unclear in main module |

Mnemonic by name: `nextTick` really means "this tick, as soon as possible" and `setImmediate` really means "next tick". The names are historically swapped, but renaming would break the ecosystem.

---

## 12. The Thread Pool

### 12.1 What uses it

| Uses the thread pool | Does not (OS async or main thread) |
|---|---|
| most `fs` operations | TCP/UDP/HTTP sockets |
| `dns.lookup` (getaddrinfo) | `dns.resolve*` (c-ares) |
| `crypto.pbkdf2`, `scrypt`, `randomBytes`, `randomFill` | pipes, TTY mostly |
| `zlib` | timers |
| some `child_process` internals | JS code itself |

### 12.2 Size

Default **4** threads. Change before the pool is first used:

```bash
UV_THREADPOOL_SIZE=8 node app.js      # max 1024
```

or at the very top of the entry file: `process.env.UV_THREADPOOL_SIZE = 8` (only works before the first pool use; setting it from the command line is more reliable).

### 12.3 Demonstration

```js
const crypto = require('node:crypto');
const t = Date.now();
for (let i = 0; i < 6; i++) {
  crypto.pbkdf2('p', 's', 200000, 64, 'sha512', () => {
    console.log(i, Date.now() - t, 'ms');
  });
}
```

With a pool of 2 you see results arrive in waves of 2 (observed: roughly 49ms, 52ms, 96ms, ...). With 4 threads on a machine with enough cores, 4 finish together, then the remaining 2. Jobs beyond the pool size **queue**.

### 12.4 Consequences

- A slow `fs` or `crypto` workload can delay **other** pool users, such as DNS lookups, making unrelated HTTP calls slow.
- Hashing passwords with `pbkdf2Sync` blocks the main thread; the async version uses the pool.
- More threads than CPU cores does not speed up CPU-bound pool work.

### 12.5 Beyond the pool: worker_threads

For your **own** CPU-heavy JavaScript use `worker_threads`, a separate V8 isolate with its own event loop:

```js
const { Worker, isMainThread, parentPort, workerData } = require('node:worker_threads');

if (isMainThread) {
  const w = new Worker(__filename, { workerData: 40 });
  w.on('message', (v) => console.log('fib =', v));
} else {
  const fib = (n) => (n < 2 ? n : fib(n - 1) + fib(n - 2));
  parentPort.postMessage(fib(workerData));
}
```

Alternatives: `child_process` for separate processes, `cluster` to use multiple cores for servers, or a native addon.

### 12.6 Rule of thumb

- Waiting on network: event loop, cheap, scales to tens of thousands of connections.
- Waiting on disk, DNS, crypto, zlib: thread pool, limited to pool size.
- Computing in JS: **only one at a time** unless you add workers.

---

## 13. Blocking the Event Loop

### 13.1 What blocking means

If a callback runs for 2 seconds, nothing else (timers, requests, other callbacks) can run for 2 seconds.

```js
const http = require('node:http');
http.createServer((req, res) => {
  if (req.url === '/slow') {
    const end = Date.now() + 5000;
    while (Date.now() < end) {}            // everyone waits
    return res.end('done');
  }
  res.end('fast');
}).listen(3000);
// while /slow runs, /fast is also stuck
```

### 13.2 Typical culprits

| Culprit | Better |
|---|---|
| `fs.readFileSync` in a handler | `fs/promises` |
| `JSON.parse` / `JSON.stringify` of huge payloads | stream/parse in chunks, limit body size |
| Heavy loops (sorting millions, image resizing) | worker thread or separate service |
| Catastrophic regex (ReDoS) | safe regex, input length limits, `re2` |
| `crypto.pbkdf2Sync`, `zlib.gzipSync` | async versions |
| Synchronous `child_process.execSync` | `spawn`/`exec` async |
| `for` loop over a giant array with `await` inside nothing | chunking |

### 13.3 Catastrophic regex example

```js
/^(a+)+$/.test('a'.repeat(30) + 'b');     // exponential time, hangs the process
```

### 13.4 Chunking CPU work

Split work and yield with `setImmediate` so the loop can handle I/O between chunks:

```js
function processAll(items, handle, done) {
  let i = 0;
  function chunk() {
    const end = Math.min(i + 1000, items.length);
    for (; i < end; i++) handle(items[i]);
    if (i < items.length) setImmediate(chunk);   // let I/O run
    else done();
  }
  chunk();
}
```

Promise version:

```js
import { setImmediate as yieldToLoop } from 'node:timers/promises';

for (let i = 0; i < items.length; i++) {
  handle(items[i]);
  if (i % 1000 === 0) await yieldToLoop();
}
```

Note: `await Promise.resolve()` does **not** yield to I/O; it only yields to microtasks. Use `setImmediate` (or `setTimeout`).

### 13.5 Move to a worker

For genuinely heavy work use `worker_threads` or a pool library (`piscina`).

### 13.6 Detecting blocks

```js
let last = Date.now();
setInterval(() => {
  const now = Date.now();
  const lag = now - last - 100;
  if (lag > 50) console.warn(`event loop lag ${lag} ms`);
  last = now;
}, 100).unref();
```

or `perf_hooks.monitorEventLoopDelay` (section 16).

### 13.7 Do not confuse async with parallel

```js
async function heavy() {
  for (let i = 0; i < 1e9; i++) {}      // still blocks, async keyword changes nothing
}
```

`async` functions run synchronously until the first `await`. Only genuinely asynchronous operations (I/O, timers) free the thread.

### 13.8 Many small tasks can also hurt

A flood of microtasks or a huge `Promise.all` of CPU-light callbacks can still monopolize the thread. Measure.

---

## 14. Keeping the Process Alive: ref and unref

The process exits when the loop has nothing "alive" left: no active timers, sockets, servers, child processes or pending requests.

```js
setTimeout(() => console.log('x'), 1000);   // keeps process alive for 1 s
```

### 14.1 `unref`

An unref'd handle does not keep the loop alive:

```js
const iv = setInterval(() => console.log('tick'), 1000);
iv.unref();                  // if nothing else is pending, process exits
```

Verified: `t.hasRef()` is `true` by default; `iv.unref()` makes it false. `ref()` restores.

Good for housekeeping timers (metrics flush, cache cleanup) that should not block shutdown.

### 14.2 Why a script "hangs"

Common causes: an open server or socket, a `setInterval` left running, an unclosed `readline`, a database pool, a worker thread, `process.stdin` listening. Find culprits with:

```js
process.getActiveResourcesInfo();    // ['TTYWrap', 'Timeout', 'TCPServerWrap', ...]
```

### 14.3 Exit events

```js
process.on('beforeExit', () => { /* loop empty; may schedule more work */ });
process.on('exit', (code) => { /* sync only */ });
```

`beforeExit` can schedule async work that restarts the loop; `exit` cannot.

### 14.4 Graceful shutdown

```js
process.on('SIGTERM', () => {
  server.close(() => process.exit(0));       // stop accepting, finish in-flight
  setTimeout(() => process.exit(1), 10_000).unref();   // force after 10 s
});
```

---

## 15. Ordering Puzzles

Work them out yourself first, then read the answers. All outputs were run on Node 22 as CommonJS.

### Puzzle 1: the classics

```js
console.log('1 sync');
setTimeout(() => console.log('6 timeout0'), 0);
setImmediate(() => console.log('7 immediate'));
process.nextTick(() => console.log('3 nextTick'));
Promise.resolve().then(() => console.log('4 promise'));
queueMicrotask(() => console.log('5 microtask'));
console.log('2 sync end');
```

Output (numbers show order): 1, 2, 3, 4, 5, then timeout0 and immediate. The last two can swap (main module, nondeterministic).

### Puzzle 2: inside an I/O callback

```js
fs.readFile(__filename, () => {
  setTimeout(() => console.log('io timeout'), 0);
  setImmediate(() => console.log('io immediate'));
  process.nextTick(() => console.log('io tick'));
  Promise.resolve().then(() => console.log('io promise'));
});
```

```
io tick
io promise
io immediate
io timeout
```

Tick and microtasks right after the callback; immediate is in the next phase (check); the timer waits for the next loop iteration.

### Puzzle 3: async/await

```js
console.log('A');
(async () => {
  console.log('B');
  await null;
  console.log('C');
})();
Promise.resolve().then(() => console.log('D'));
process.nextTick(() => console.log('E'));
console.log('F');
```

Answer: `A B F E C D`. `A`, `B` and `F` are sync. `E` (nextTick) first, then microtasks in queue order: the continuation `C` was queued before `D`.

### Puzzle 4: nested timers

```js
setTimeout(() => {
  console.log('t1');
  Promise.resolve().then(() => console.log('m1'));
}, 0);
setTimeout(() => console.log('t2'), 0);
```

Answer: `t1 m1 t2`. Since Node 11, microtasks run **between** individual timer callbacks (before Node 11, `t1 t2 m1`).

### Puzzle 5: setImmediate vs timers in a loop

```js
setImmediate(() => {
  console.log('i1');
  setImmediate(() => console.log('i3'));
  process.nextTick(() => console.log('tick in i1'));
});
setImmediate(() => console.log('i2'));
```

Answer: `i1`, `tick in i1`, `i2`, `i3`. Immediates queued during the check phase run in the **next** iteration, so `i3` follows `i2`.

### Puzzle 6: unexpected delay

```js
const s = Date.now();
setTimeout(() => console.log('timer', Date.now() - s), 10);
while (Date.now() - s < 100) {}
```

Prints `timer ~100`, not 10.

### Puzzle 7: promise executor is sync

```js
console.log(1);
new Promise((resolve) => { console.log(2); resolve(); console.log(3); })
  .then(() => console.log(4));
console.log(5);
```

Answer: `1 2 3 5 4`. The executor body (including code after `resolve()`) runs synchronously.

### Puzzle 8: `then` chains interleave

```js
Promise.resolve().then(() => console.log('a1')).then(() => console.log('a2'));
Promise.resolve().then(() => console.log('b1')).then(() => console.log('b2'));
```

Answer: `a1 b1 a2 b2`. Each `.then` schedules the next step only when the previous one finishes, so chains alternate.

### Puzzle 9: ESM vs CJS

In an `.mjs` file:

```js
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('tick'));
```

Answer in ESM: `promise` then `tick`, because the module itself is evaluated inside a microtask. In CommonJS: `tick`, `promise`.

---

## 16. Measuring the Loop

### 16.1 Event loop delay histogram

```js
const { monitorEventLoopDelay } = require('node:perf_hooks');
const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();

setTimeout(() => {
  h.disable();
  console.log('mean ms', (h.mean / 1e6).toFixed(2));
  console.log('p99  ms', (h.percentile(99) / 1e6).toFixed(2));
  console.log('max  ms', (h.max / 1e6).toFixed(2));
}, 2000);
```

Values are in nanoseconds. In production export p99 delay as a metric; sustained values above ~100 ms indicate blocking.

### 16.2 Event loop utilization

```js
const { performance } = require('node:perf_hooks');
const a = performance.eventLoopUtilization();
// ... later
const b = performance.eventLoopUtilization(a);
console.log(b.utilization);      // 0..1, share of time not idle
```

### 16.3 Profiling

```bash
node --cpu-prof app.js            # writes .cpuprofile, open in Chrome DevTools
node --inspect app.js             # attach DevTools
node --prof app.js && node --prof-process isolate*.log
```

Tools such as `clinic doctor` and `0x` also visualize blockages.

### 16.4 Tracing async resources

```js
const ah = require('node:async_hooks');
// AsyncLocalStorage uses this machinery to carry request context across awaits
const { AsyncLocalStorage } = ah;
const als = new AsyncLocalStorage();
als.run({ id: 1 }, () => setTimeout(() => console.log(als.getStore()), 10));   // { id: 1 }
```

---

## 17. Pitfalls and Best Practices

1. Never run long synchronous work in a request handler. Offload or chunk it.
2. Avoid `*Sync` APIs after start-up (`readFileSync`, `execSync`, `pbkdf2Sync`).
3. Do not assume `setTimeout(fn, 0)` runs before `setImmediate` in the main module.
4. Do not recurse with `process.nextTick` or promise chains unboundedly; use `setImmediate` to yield.
5. `await` does not yield to I/O by itself when the awaited value is already resolved.
6. Make callbacks consistently async; use `process.nextTick` or `queueMicrotask` to defer a cached sync result.
7. Remember the thread pool is 4 by default and shared by fs, dns.lookup, crypto, zlib.
8. Use `worker_threads` for CPU-heavy JavaScript; use `cluster` or multiple processes to use all cores for servers.
9. `unref()` background timers; clear intervals on shutdown.
10. Bound regex and payload sizes to avoid denial-of-service.
11. Monitor event loop delay in production.
12. Timers are minimums, not guarantees; do not use them for precise scheduling.
13. Handle errors in async callbacks: they cannot be caught by an outer `try/catch`.
14. When code "hangs" at the end, look at `process.getActiveResourcesInfo()`.

---

## Quick Cheat Sheet

```
Call stack empty
   |
   +-> process.nextTick queue (all)
   +-> microtask queue (promises, queueMicrotask) (all)   [repeat until both empty]
   |
Loop iteration:
   timers  ->  pending  ->  idle/prepare  ->  poll  ->  check  ->  close
   (setTimeout)             (I/O callbacks)   (setImmediate)
 (between each callback: nextTick, then microtasks)
```

| Question | Answer |
|---|---|
| Who runs JS? | one main thread |
| Who does network I/O? | OS (epoll/kqueue/IOCP) via libuv, no threads |
| Who does fs, dns.lookup, crypto, zlib? | libuv thread pool (4 default, `UV_THREADPOOL_SIZE`) |
| Fastest queue? | `process.nextTick`, then microtasks |
| Inside an I/O callback, immediate vs timeout? | immediate first, always |
| In main module, timeout 0 vs immediate? | undefined order |
| Does `async` make code non-blocking? | no |
| How to yield to I/O? | `await setImmediate()` from `timers/promises` |
| CPU work? | `worker_threads` |
| Process won't exit? | `process.getActiveResourcesInfo()` |
| Timer should not keep process alive? | `timer.unref()` |

```js
setTimeout(fn, ms);          setImmediate(fn);
process.nextTick(fn);        queueMicrotask(fn);
timer.unref();               clearTimeout(t);
performance.eventLoopUtilization();
monitorEventLoopDelay().enable();
```

---

## Practice Questions

**1. Name the phases of the Node event loop in order.**

<details><summary>Answer</summary>

timers, pending callbacks, idle/prepare, poll, check, close callbacks. After close callbacks it loops back to timers if work remains.
</details>

**2. What prints?**

```js
setTimeout(() => console.log('timeout'), 0);
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('tick'));
console.log('sync');
```

<details><summary>Answer</summary>

`sync`, `tick`, `promise`, `timeout` (CommonJS). Sync code first, then the nextTick queue, then microtasks, then the timers phase.
</details>

**3. Inside a `fs.readFile` callback you schedule `setTimeout(0)` and `setImmediate`. Which runs first and why?**

<details><summary>Answer</summary>

`setImmediate`, always. The callback runs in the poll phase; the check phase follows immediately, while the timers phase only comes on the next loop iteration.
</details>

**4. Why can `process.nextTick` recursion freeze a server but recursive `setImmediate` does not?**

<details><summary>Answer</summary>

The nextTick queue is drained completely before the loop continues, so a callback that keeps adding ticks never lets the loop advance. A recursive `setImmediate` schedules into the next iteration, allowing timers and I/O to run in between.
</details>

**5. What is the default size of the libuv thread pool and which operations use it?**

<details><summary>Answer</summary>

Four threads (`UV_THREADPOOL_SIZE`, up to 1024). Used by most fs operations, `dns.lookup`, `crypto` (pbkdf2, scrypt, randomBytes), and `zlib`. Network sockets do not use it.
</details>

**6. A timer set for 50 ms fires after 200 ms. Explain.**

<details><summary>Answer</summary>

Timer delays are minimums. If synchronous code (a 200 ms busy loop, for example) occupies the stack, the loop cannot reach the timers phase until it finishes.
</details>

**7. Does marking a function `async` stop it from blocking the loop?**

<details><summary>Answer</summary>

No. An async function runs synchronously until its first `await`. CPU-heavy loops inside still block; only real async operations (I/O, timers) or moving work to a worker help.
</details>

**8. What prints?**

```js
console.log(1);
new Promise((r) => { console.log(2); r(); }).then(() => console.log(3));
console.log(4);
```

<details><summary>Answer</summary>

`1 2 4 3`. The executor runs synchronously; the `.then` callback is a microtask that runs after the current script.
</details>

**9. How do you let a timer or interval exist without preventing process exit?**

<details><summary>Answer</summary>

Call `timer.unref()`. The process exits if only unref'd handles remain. `ref()` restores the default, and `hasRef()` reports the state.
</details>

**10. How can you detect and measure event loop blocking in production?**

<details><summary>Answer</summary>

Use `perf_hooks.monitorEventLoopDelay()` for a delay histogram (mean, p99, max in nanoseconds) and `performance.eventLoopUtilization()` for utilization; or compare expected vs actual interval times. Profile with `--cpu-prof` or `--inspect` to find the blocking code.
</details>
