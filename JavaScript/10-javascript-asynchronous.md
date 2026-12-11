# JavaScript Asynchronous Programming
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Synchronous vs Asynchronous](#1-synchronous-vs-asynchronous)
2. [The Event Loop and Call Stack](#2-the-event-loop-and-call-stack)
3. [Task Queue vs Microtask Queue](#3-task-queue-vs-microtask-queue)
4. [setTimeout and setInterval](#4-settimeout-and-setinterval)
5. [Callbacks and Callback Hell](#5-callbacks-and-callback-hell)
6. [Promises Basics](#6-promises-basics)
7. [Promise Chaining](#7-promise-chaining)
8. [Error Handling in Promises](#8-error-handling-in-promises)
9. [Promise Combinators: all, allSettled, race, any](#9-promise-combinators-all-allsettled-race-any)
10. [async and await](#10-async-and-await)
11. [Parallel vs Sequential Execution](#11-parallel-vs-sequential-execution)
12. [fetch API](#12-fetch-api)
13. [Cancellation with AbortController](#13-cancellation-with-abortcontroller)
14. [Top-Level await](#14-top-level-await)
15. [Async Iterators and Generators](#15-async-iterators-and-generators)
16. [Unhandled Rejections](#16-unhandled-rejections)
17. [Ordering Puzzles](#17-ordering-puzzles)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Synchronous vs Asynchronous

**Synchronous** code runs line by line; each line must finish before the next starts. **Asynchronous** code starts a task (a timer, a network request, a file read) and lets the rest of the program continue; the result is delivered **later**.

```js
console.log("1: start");
setTimeout(() => console.log("2: timer done"), 1000);   // starts a timer, does NOT wait
console.log("3: end");

// 1: start
// 3: end
// 2: timer done   (about 1 second later)
```

Why it matters: JavaScript runs your code on a **single thread**. If a slow operation blocked that thread, the whole page (or server) would freeze.

```js
// BLOCKING (synchronous busy-wait): freezes everything for 2 seconds
function blockFor(ms) {
  const end = Date.now() + ms;
  while (Date.now() < end) {}
}
// blockFor(2000);  // UI cannot repaint or respond while this runs
```

- Async does **not** mean multi-threaded. Your JS runs on one thread; the **environment** (browser / Node.js) does the waiting (timers, network, disk) in the background and hands the result back.
- True parallel JavaScript requires **Web Workers** / `worker_threads` (separate threads with separate memory, communicating by messages).
- A function that returns "later" cannot `return` the value directly; it must use a **callback**, a **Promise**, or `async/await`.

```js
function getDataBad() {
  let result;
  setTimeout(() => { result = 42; }, 100);
  return result;            // undefined: runs BEFORE the timeout fires
}
console.log(getDataBad());  // undefined
```

- Sync vs async is about **when the result is available** relative to the current call stack, not about speed.
- Asynchronous APIs should be **consistently** async: a function that sometimes calls its callback synchronously and sometimes asynchronously (nicknamed "releasing Zalgo") creates hard-to-reason-about bugs. Promises guarantee `then` callbacks are always async.

```js
const p = Promise.resolve("done");
p.then((v) => console.log("then:", v));
console.log("after then");
// after then
// then: done      (even though the promise was already resolved)
```

- CPU-heavy work (big loops, parsing, image processing) blocks the event loop regardless of async syntax; offload it to a worker or chunk it.

---

## 2. The Event Loop and Call Stack

Key players:

| Part                | Role                                                                        |
|---------------------|-----------------------------------------------------------------------------|
| **Call stack**      | Where functions currently running are stacked (last in, first out)          |
| **Web / Node APIs** | Timers, network, DOM events: handled outside the JS thread                  |
| **Task (callback) queue** | Callbacks ready to run (timer fired, click happened)                  |
| **Microtask queue** | Promise callbacks and `queueMicrotask`: higher priority                     |
| **Event loop**      | Moves the next callback onto the stack **only when the stack is empty**     |

```js
function a() { b(); }
function b() { c(); }
function c() { console.log("in c"); }
a();
// Stack grows: a -> b -> c (prints) then unwinds: c, b, a
```

Follow this program:

```js
console.log("A");

setTimeout(() => console.log("B (timeout 0)"), 0);

console.log("C");

// A
// C
// B (timeout 0)
```

Step by step:
1. `console.log("A")` runs on the stack and prints.
2. `setTimeout` hands the callback to the timer API and returns immediately.
3. `console.log("C")` prints.
4. The stack is now empty, so the event loop takes the timer callback from the task queue and runs it.

> `setTimeout(fn, 0)` does **not** mean "now". It means "as soon as possible **after** the current code and microtasks finish" (and browsers clamp nested timers to at least ~4 ms).

A simplified model of one loop iteration:

```
loop forever:
  1. take ONE task (macrotask) from the task queue and run it to completion
  2. run ALL microtasks until the microtask queue is empty (including newly added ones)
  3. (browser) render if needed: requestAnimationFrame callbacks, style, layout, paint
  4. go to 1
```

- JavaScript is **run-to-completion**: a running function cannot be interrupted by another callback. That is why you rarely need locks.
- A long task blocks rendering and input (the page "janks"). Keep tasks under ~50 ms; split long work:

```js
async function processInChunks(items, handle, chunk = 100) {
  for (let i = 0; i < items.length; i += chunk) {
    items.slice(i, i + chunk).forEach(handle);
    await new Promise((r) => setTimeout(r, 0));   // yield to the event loop
  }
}
```

- **Node.js** has additional phases (timers, pending callbacks, poll, check for `setImmediate`, close) and extra queues (`process.nextTick` runs before promise microtasks).
- **Stack overflow:** unbounded recursion throws `RangeError: Maximum call stack size exceeded`. Async recursion via `setTimeout`/promises does not grow the stack.

```js
function recurse() { recurse(); }
try { recurse(); } catch (e) { console.log(e.constructor.name); }   // RangeError
```

---

## 3. Task Queue vs Microtask Queue

There are two waiting lines for callbacks:

- **Task (macrotask) queue**: `setTimeout`, `setInterval`, DOM events, I/O callbacks.
- **Microtask queue**: Promise `.then/.catch/.finally` callbacks, `await` continuations, `queueMicrotask`, `MutationObserver`.

**Rule:** after the current code finishes, **all microtasks run before the next macrotask**.

```js
setTimeout(() => console.log("timeout"), 0);       // macrotask
Promise.resolve().then(() => console.log("promise")); // microtask
console.log("sync");

// sync
// promise
// timeout
```

Microtasks queued by microtasks run in the **same** drain. They can starve the event loop if they never stop:

```js
Promise.resolve().then(() => {
  console.log("micro 1");
  Promise.resolve().then(() => console.log("micro 2 (queued by micro 1)"));
});
setTimeout(() => console.log("macro"), 0);

// micro 1
// micro 2 (queued by micro 1)
// macro
```

```js
// DANGER: this never lets timers, input or rendering run
// function loop() { Promise.resolve().then(loop); }
// loop();
```

`queueMicrotask` schedules a microtask without a promise:

```js
queueMicrotask(() => console.log("microtask"));
console.log("sync");
// sync
// microtask
```

- Node.js order for "run soon" APIs: `process.nextTick` queue, then promise microtasks, then (after the current phase) `setImmediate` / timers. In the main module, `setTimeout(0)` vs `setImmediate` order is nondeterministic; inside an I/O callback `setImmediate` always fires first.

```js
// Node.js
process.nextTick(() => console.log("nextTick"));
Promise.resolve().then(() => console.log("promise"));
console.log("sync");
// sync
// nextTick
// promise
```

- In browsers, `requestAnimationFrame` runs before the next paint; `requestIdleCallback` runs when the browser is idle.
- `await x` schedules the continuation as a microtask (one tick for a native promise; see section 17 for subtleties).
- Practical use: batch updates in a microtask, and keep tasks short so microtask drains stay short.

```js
let scheduled = false;
const pending = [];
function enqueue(item) {
  pending.push(item);
  if (!scheduled) {
    scheduled = true;
    queueMicrotask(() => {
      scheduled = false;
      console.log("flush", pending.splice(0));
    });
  }
}
enqueue(1); enqueue(2); enqueue(3);
// flush [ 1, 2, 3 ]
```

---

## 4. setTimeout and setInterval

```js
// Run once after a delay
const id = setTimeout(() => console.log("hello after 1s"), 1000);

// Run repeatedly
let n = 0;
const timer = setInterval(() => {
  n++;
  console.log("tick", n);
  if (n === 3) clearInterval(timer);   // stop it
}, 500);
// tick 1, tick 2, tick 3 (every 500 ms)

// Cancel a timeout before it fires
clearTimeout(id);
```

Both return an id (a number in browsers, a `Timeout` object in Node). Always keep it if you need to cancel.

- The delay is a **minimum**, not a guarantee. If the stack is busy, the callback waits.
- Extra arguments are passed to the callback: `setTimeout(fn, ms, a, b)`.
- Classic loop bug with `var` vs `let`:

```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log("var", i), 0);
// var 3, var 3, var 3   (one shared i, loop already finished)

for (let j = 0; j < 3; j++) setTimeout(() => console.log("let", j), 0);
// let 0, let 1, let 2   (new binding per iteration)

setTimeout((a, b) => console.log(a + b), 10, 2, 3);   // 5
```

- `this` inside a `setTimeout` callback is lost for normal functions; use arrows.

A **promise-based sleep** helper (very common):

```js
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

async function demo() {
  console.log("a");
  await sleep(1000);
  console.log("b (1s later)");
}
demo();
```

- `setInterval` does **not** wait for your callback to finish; if work takes longer than the interval, runs queue up or collapse. Prefer **recursive `setTimeout`** for polling so the next run starts after the previous one finishes.

```js
function poll(fn, ms) {
  let stopped = false;
  (async function loop() {
    while (!stopped) {
      await fn();
      await sleep(ms);       // gap measured AFTER the work finishes
    }
  })();
  return () => { stopped = true; };
}
const stop = poll(async () => console.log("polling..."), 1000);
// later: stop();
```

- Timers drift; measure with `performance.now()` and correct, or use `requestAnimationFrame` for animation.
- Background tabs throttle timers (often to 1/sec or worse).
- Node: `timer.unref()` stops a timer from keeping the process alive; `timers/promises` offers `await setTimeout(ms)`.
- Delays above `2^31 - 1` ms (about 24.8 days) overflow and fire immediately.

```js
// Node.js
import { setTimeout as delay } from "node:timers/promises";
await delay(500);
```

---

## 5. Callbacks and Callback Hell

A **callback** is a function you pass to another function to be called when work finishes.

```js
function getUser(id, callback) {
  setTimeout(() => callback({ id, name: "Asha" }), 500);
}

getUser(1, (user) => {
  console.log(user);   // { id: 1, name: 'Asha' }
});
```

### Error-first convention (Node.js)

Callbacks receive `(err, result)`. Always check `err` first.

```js
function readConfig(path, cb) {
  setTimeout(() => {
    if (!path) return cb(new Error("path required"));
    cb(null, { path, ok: true });
  }, 100);
}

readConfig("", (err, cfg) => {
  if (err) return console.error("Failed:", err.message);   // Failed: path required
  console.log(cfg);
});
```

**Callback hell** (the "pyramid of doom") appears when async steps depend on each other:

```js
getUser(1, (user) => {
  getOrders(user.id, (orders) => {
    getItems(orders[0].id, (items) => {
      getPrice(items[0].id, (price) => {
        console.log(price);          // deeply nested, error handling repeated at each level
      });
    });
  });
});
```

Problems: hard to read, error handling duplicated, hard to run steps in parallel, and **inversion of control** (you trust the other function to call your callback exactly once, with the right arguments, at the right time).

Ways out of the pyramid:

1. **Named functions** (flatten):

```js
function handleUser(user) { getOrders(user.id, handleOrders); }
function handleOrders(orders) { /* ... */ }
getUser(1, handleUser);
```

2. **Promises / async-await** (best; see next sections).
3. **Promisify** callback APIs:

```js
function promisify(fn) {
  return (...args) =>
    new Promise((resolve, reject) => {
      fn(...args, (err, result) => (err ? reject(err) : resolve(result)));
    });
}

const readConfigP = promisify(readConfig);
readConfigP("/etc/app").then((c) => console.log(c));
// { path: '/etc/app', ok: true }

// Node has this built in: import { promisify } from "node:util";
```

Callback pitfalls to know: calling a callback twice, never calling it, calling it synchronously sometimes, swallowing thrown exceptions, and losing `this`.

---

## 6. Promises Basics

A **Promise** is an object that represents a value that will be available **later**. It has three states:

| State         | Meaning                       |
|---------------|-------------------------------|
| **pending**   | Initial: not finished yet     |
| **fulfilled** | Finished successfully (value) |
| **rejected**  | Failed (reason/error)         |

Once settled (fulfilled or rejected) a promise **never changes again**.

```js
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    const ok = true;
    if (ok) resolve("data loaded");
    else reject(new Error("failed"));
  }, 500);
});

promise
  .then((value) => console.log(value))    // data loaded
  .catch((err) => console.log(err.message))
  .finally(() => console.log("cleanup"));  // cleanup
```

- The function passed to `new Promise` (the **executor**) runs **synchronously** and immediately.
- Only the **first** call to `resolve`/`reject` counts; the rest are ignored.
- If the executor throws, the promise is rejected.
- Shortcuts: `Promise.resolve(v)`, `Promise.reject(e)`, `Promise.withResolvers()` (ES2024).

```js
const p = new Promise((resolve, reject) => {
  console.log("executor runs now");
  resolve(1);
  resolve(2);               // ignored
  reject(new Error("x"));   // ignored
});
console.log("after constructor");
p.then((v) => console.log("value:", v));

// executor runs now
// after constructor
// value: 1

const { promise: pr, resolve } = Promise.withResolvers();
setTimeout(() => resolve("later"), 100);
pr.then(console.log);   // later
```

A function that returns a promise:

```js
function wait(ms, value) {
  return new Promise((resolve) => setTimeout(() => resolve(value), ms));
}
wait(200, "hi").then(console.log);   // hi
```

- A promise that is **resolved with another promise** (thenable) *adopts* its state (it "locks in" to it). So `resolve(otherPromise)` does not fulfil with the promise object itself; it follows it.
- **Thenables**: any object with a `.then` method is treated as a promise by `Promise.resolve` and `await`.

```js
const thenable = {
  then(resolve) { setTimeout(() => resolve("from thenable"), 50); },
};
Promise.resolve(thenable).then(console.log);   // from thenable
(async () => console.log(await thenable))();   // from thenable
```

- Promises are **eager**: the work starts when the promise is created, not when `.then` is called. To make it lazy, wrap in a function.
- Promises are **not cancellable** by themselves (use `AbortController`, section 13).
- Sub-classing and `Symbol.species` exist, but are rarely needed.
- The Promise constructor anti-pattern: wrapping an existing promise in `new Promise`.

```js
// BAD: unnecessary wrapper
const bad = () => new Promise((res, rej) => fetchSomething().then(res).catch(rej));
// GOOD:
const good = () => fetchSomething();
function fetchSomething() { return Promise.resolve(1); }
```

---

## 7. Promise Chaining

`.then()` returns a **new promise**, so you can chain steps in a flat list instead of nesting.

```js
Promise.resolve(1)
  .then((n) => n + 1)       // 2
  .then((n) => n * 10)      // 20
  .then((n) => console.log(n));   // 20
```

If a `.then` callback **returns a promise**, the chain waits for it:

```js
const delay = (ms, v) => new Promise((r) => setTimeout(() => r(v), ms));

delay(100, "user")
  .then((u) => delay(100, u + " -> orders"))
  .then((o) => delay(100, o + " -> items"))
  .then(console.log);   // user -> orders -> items
```

Rules of chaining:

1. Whatever you **return** from `then` becomes the next promise's value.
2. Return a promise: the chain adopts its result.
3. **Forgetting `return`** gives `undefined` to the next step (very common bug).
4. **Throwing** inside `then` rejects the next promise.
5. `.then(a, b)` vs `.then(a).catch(b)`: with the second form `catch` also handles errors thrown by `a`.

```js
Promise.resolve(5)
  .then((n) => { n * 2; })              // forgot return
  .then((n) => console.log(n));         // undefined

Promise.resolve(1)
  .then((n) => { throw new Error("boom"); })
  .then(() => console.log("skipped"))
  .catch((e) => { console.log("caught", e.message); return "recovered"; })
  .then((v) => console.log(v));
// caught boom
// recovered
```

Flat chain replacing the callback pyramid:

```js
getUserP(1)
  .then((user) => getOrdersP(user.id))
  .then((orders) => getItemsP(orders[0].id))
  .then((items) => console.log(items))
  .catch((err) => console.error("one handler for all steps:", err));

function getUserP(id) { return delay(10, { id }); }
function getOrdersP() { return delay(10, [{ id: 7 }]); }
function getItemsP() { return delay(10, ["pen"]); }
```

- **Nesting when needed**: if a later step needs earlier values, nest just that part or use async/await.

```js
getUserP(1).then((user) =>
  getOrdersP(user.id).then((orders) => ({ user, orders }))
).then(({ user, orders }) => console.log(user.id, orders.length));   // 1 1
```

- `then` callbacks always run **asynchronously** as microtasks, in registration order for the same promise.
- Passing a non-function to `.then()` is ignored (value passes through): `Promise.resolve(1).then(2).then(console.log)` prints `1`.
- Branching: calling `.then` twice on the same promise creates **two independent branches**.

```js
const base = Promise.resolve(10);
base.then((v) => console.log("branch A", v + 1));   // branch A 11
base.then((v) => console.log("branch B", v + 2));   // branch B 12
```

- A promise chain that is returned lets the caller attach more `then`s; one that is **not returned** is "floating" and its errors can become unhandled rejections.

---

## 8. Error Handling in Promises

Use `.catch()` to handle a rejection and `.finally()` for cleanup that runs either way.

```js
fetchUser()
  .then((u) => console.log(u))
  .catch((err) => console.log("Error:", err.message))   // Error: not found
  .finally(() => console.log("done"));                  // done

function fetchUser() { return Promise.reject(new Error("not found")); }
```

- A rejection skips every `.then` until the next `.catch`.
- `.catch()` **returns a promise**; if it returns normally, the chain continues as **fulfilled**.
- To pass the error on, **rethrow**.
- `finally` has no arguments and does not change the value (unless it throws or returns a rejecting promise).

```js
Promise.reject(new Error("A"))
  .catch((e) => { console.log("handled", e.message); throw new Error("B"); })
  .catch((e) => console.log("second handler:", e.message))
  .finally(() => console.log("finally"))
  .then(() => console.log("continues fulfilled"));

// handled A
// second handler: B
// finally
// continues fulfilled

Promise.resolve("value")
  .finally(() => "ignored")
  .then((v) => console.log(v));   // value
```

Throwing synchronously vs. rejecting: inside a promise callback or `async` function, a `throw` becomes a rejection. **Outside**, a plain function that both throws and returns promises is confusing; make it consistently `async`.

```js
function risky(x) {
  if (x < 0) throw new Error("neg");       // sync throw: try/catch needed
  return Promise.resolve(x);
}
async function safer(x) {
  if (x < 0) throw new Error("neg");       // becomes a rejected promise
  return x;
}
safer(-1).catch((e) => console.log(e.message));   // neg
```

- Error handling with **specific recovery**: check the error type/code and rethrow what you cannot handle.

```js
class NotFoundError extends Error {}

function load() { return Promise.reject(new NotFoundError("missing")); }

load()
  .catch((e) => {
    if (e instanceof NotFoundError) return { fallback: true };
    throw e;                          // unknown: let it propagate
  })
  .then((v) => console.log(v));       // { fallback: true }
```

- **Error `cause`** (ES2022) to preserve context:

```js
Promise.reject(new Error("db timeout"))
  .catch((e) => { throw new Error("could not load profile", { cause: e }); })
  .catch((e) => console.log(e.message, "<-", e.cause.message));
// could not load profile <- db timeout
```

- A `.catch` placed in the **middle** of a chain only covers steps above it; put it at the end to cover all, or at multiple places for local recovery.
- **Retry with backoff**:

```js
async function retry(fn, tries = 3, base = 100) {
  for (let attempt = 1; ; attempt++) {
    try { return await fn(); }
    catch (err) {
      if (attempt >= tries) throw err;
      await sleep(base * 2 ** (attempt - 1));   // 100, 200, 400...
    }
  }
}
function sleep(ms) { return new Promise((r) => setTimeout(r, ms)); }
```

- Errors thrown inside a **callback-style** API inside a promise executor (e.g., inside a later `setTimeout`) are **not** caught by the promise; they crash/uncaught-exception. Always `reject` explicitly there.

```js
new Promise((resolve, reject) => {
  setTimeout(() => {
    try { JSON.parse("{bad"); } catch (e) { reject(e); }   // must reject manually
  }, 0);
}).catch((e) => console.log(e.name));   // SyntaxError
```

---

## 9. Promise Combinators: all, allSettled, race, any

They take an **iterable of promises** and return one promise.

| Combinator               | Fulfils when                     | Rejects when                 | Result                              |
|--------------------------|----------------------------------|------------------------------|-------------------------------------|
| `Promise.all`            | **All** fulfil                   | **Any** rejects (first)      | Array of values (input order)       |
| `Promise.allSettled`     | **All** settle                   | Never                        | Array of `{status, value/reason}`   |
| `Promise.race`           | First to **settle** (either way) | First to settle is rejection | Value/reason of the first           |
| `Promise.any`            | **First fulfilment**             | **All** reject               | First value; else `AggregateError`  |

```js
const p1 = delay(300, "A");
const p2 = delay(100, "B");
const p3 = delay(200, "C");

Promise.all([p1, p2, p3]).then(console.log);   // [ 'A', 'B', 'C' ]  (input order, after ~300ms)
Promise.race([p1, p2, p3]).then(console.log);  // B                  (fastest)
```

```js
const ok = delay(50, "ok");
const fail = Promise.reject(new Error("nope"));

Promise.all([ok, fail]).catch((e) => console.log("all:", e.message));   // all: nope

Promise.allSettled([ok, fail]).then((results) => console.log(results));
// [
//   { status: 'fulfilled', value: 'ok' },
//   { status: 'rejected', reason: Error: nope ... }
// ]

Promise.any([fail, delay(30, "winner")]).then((v) => console.log("any:", v));   // any: winner

Promise.any([Promise.reject(1), Promise.reject(2)]).catch((e) => {
  console.log(e.constructor.name, e.errors);   // AggregateError [ 1, 2 ]
});
```

When to use what:
- `all`: all results needed, fail fast (load page data).
- `allSettled`: independent tasks; report each outcome (batch jobs, bulk uploads).
- `race`: timeouts, first response wins.
- `any`: redundant sources/mirrors, take the first success.

Timeout using `race`:

```js
const timeout = (ms) =>
  new Promise((_, reject) => setTimeout(() => reject(new Error("timeout")), ms));

Promise.race([delay(500, "slow"), timeout(100)])
  .catch((e) => console.log(e.message));   // timeout
```

- Non-promise values in the iterable are treated as already-resolved: `Promise.all([1, Promise.resolve(2)])` gives `[1, 2]`.
- `Promise.all([])` fulfils with `[]`; `Promise.race([])` **never settles**; `Promise.any([])` rejects with `AggregateError`.
- `Promise.all` rejecting does **not** cancel the other promises; they keep running (and their later rejections are handled/ignored by `all`).
- Limit concurrency (don't fire 10,000 requests at once):

```js
async function mapLimit(items, limit, fn) {
  const results = new Array(items.length);
  let next = 0;
  async function worker() {
    while (next < items.length) {
      const i = next++;
      results[i] = await fn(items[i], i);
    }
  }
  await Promise.all(Array.from({ length: Math.min(limit, items.length) }, worker));
  return results;
}

mapLimit([1, 2, 3, 4, 5], 2, async (n) => { await sleep(50); return n * n; })
  .then(console.log);   // [ 1, 4, 9, 16, 25 ]
```

- `Promise.allSettled` results are easy to split:

```js
const settled = await Promise.allSettled([delay(10, 1), Promise.reject("x"), delay(10, 3)]);
const values = settled.filter((r) => r.status === "fulfilled").map((r) => r.value);
const errors = settled.filter((r) => r.status === "rejected").map((r) => r.reason);
console.log(values, errors);   // [ 1, 3 ] [ 'x' ]
```

- `Promise.try(fn)` (newer) wraps sync-or-async functions uniformly; `Promise.withResolvers()` exposes `resolve`/`reject` externally.

---

## 10. async and await

`async` and `await` are syntax that makes promise code **look synchronous**.

- An `async` function **always returns a Promise**.
- `await` **pauses that function** (not the whole program) until the promise settles, then gives you the value.
- `await` can only be used inside an `async` function (or at the top level of a module).

```js
const delay = (ms, v) => new Promise((r) => setTimeout(() => r(v), ms));

async function main() {
  console.log("start");
  const value = await delay(500, "result");
  console.log(value);
  return "finished";
}

main().then(console.log);
console.log("sync after main()");

// start
// sync after main()
// result            (after 500 ms)
// finished
```

Error handling with `try / catch / finally`:

```js
async function load() {
  try {
    const user = await Promise.reject(new Error("network down"));
    console.log(user);
  } catch (err) {
    console.log("caught:", err.message);   // caught: network down
    return "fallback";
  } finally {
    console.log("cleanup");                // cleanup
  }
}
load().then(console.log);   // fallback
```

The same flow vs chaining:

```js
// promise chain
getUserP(1).then((u) => getOrdersP(u.id)).then((o) => console.log(o));

// async/await
async function run() {
  const user = await getUserP(1);
  const orders = await getOrdersP(user.id);   // earlier variables stay in scope
  console.log(orders);
}
function getUserP(id) { return Promise.resolve({ id }); }
function getOrdersP(id) { return Promise.resolve([id, "order"]); }
```

Gotchas:
- `await` on a non-promise just wraps it: `await 5` is `5` (still yields a microtask tick).
- Forgetting `await` gives you a **pending promise** instead of a value.
- `return await` matters inside `try/catch`; plain `return promise` would skip the local catch.
- `array.forEach(async ...)` does **not** wait; use `for...of` or `Promise.all(map)`.

```js
async function forgot() {
  const p = delay(10, "val");      // no await
  console.log(p);                  // Promise { <pending> }
  console.log(await p);            // val
}
forgot();

async function a() {
  try { return Promise.reject(new Error("x")); }       // escapes the try
  catch { return "never"; }
}
async function b() {
  try { return await Promise.reject(new Error("x")); } // caught here
  catch { return "caught"; }
}
a().catch(() => console.log("a: rejected"));   // a: rejected
b().then((v) => console.log("b:", v));         // b: caught
```

- `async` functions are roughly generator + promise driver; `await` suspends, then resumes as a **microtask**.
- Arrow, method, and class-method forms: `async () => {}`, `async method() {}`, `static async create() {}`. Constructors cannot be async: use a static factory.
- Async errors and **stack traces**: modern engines provide "async stack traces".
- `await` in loops serialises work. Use deliberately (ordering, rate limits) or avoid (see next section).
- `for await...of` consumes async iterables (section 15).

```js
class Db {
  constructor(conn) { this.conn = conn; }
  static async connect(url) {
    const conn = await delay(10, `conn:${url}`);
    return new Db(conn);
  }
}
Db.connect("pg://x").then((db) => console.log(db.conn));   // conn:pg://x
```

- An `async` function runs **synchronously until its first `await`**:

```js
async function f() {
  console.log("1 inside f (sync part)");
  await null;
  console.log("3 after await (microtask)");
}
f();
console.log("2 after calling f");
// 1 inside f (sync part)
// 2 after calling f
// 3 after await (microtask)
```

---

## 11. Parallel vs Sequential Execution

Awaiting one after another is **sequential**: total time is the **sum**. Starting all first and then waiting is **parallel (concurrent)**: total time is the **longest**.

```js
const delay = (ms, v) => new Promise((r) => setTimeout(() => r(v), ms));

async function sequential() {
  console.time("seq");
  const a = await delay(300, "A");
  const b = await delay(300, "B");
  console.timeEnd("seq");          // seq: ~600ms
  return [a, b];
}

async function parallel() {
  console.time("par");
  const [a, b] = await Promise.all([delay(300, "A"), delay(300, "B")]);
  console.timeEnd("par");          // par: ~300ms
  return [a, b];
}
```

Use **sequential** when step 2 needs step 1's result; use **parallel** when tasks are independent.

```js
// Independent: start both, await later
async function load() {
  const userP = delay(200, { id: 1 });     // started immediately
  const postsP = delay(200, ["p1", "p2"]); // started immediately
  const user = await userP;
  const posts = await postsP;
  return { user, posts };                  // total ~200ms
}

// Dependent: must be sequential
async function dependent() {
  const user = await delay(100, { id: 1 });
  const posts = await delay(100, [user.id, "post"]);
  return posts;
}
```

Loops:

```js
const ids = [1, 2, 3];
const fetchOne = (id) => delay(100, `item${id}`);

// Sequential (~300ms): preserves order, one at a time
const seq = [];
for (const id of ids) seq.push(await fetchOne(id));

// Parallel (~100ms)
const par = await Promise.all(ids.map(fetchOne));

// BUG: forEach ignores the returned promises
ids.forEach(async (id) => { await fetchOne(id); });
console.log("forEach finished immediately, work still pending");
```

- **Unhandled rejection trap:** starting several promises and awaiting them one by one means a later one might reject while you are still waiting on an earlier one, with no handler attached yet.

```js
async function risky() {
  const slow = delay(500, "slow");
  const fast = Promise.reject(new Error("fast fail"));  // rejects before anyone awaits it
  await slow;                                           // fast has no handler for 500ms -> warning / crash
  await fast;
}
// Safer: Promise.all([slow, fast]) or attach handlers immediately.
```

- Concurrency is bounded by resources (connections, rate limits). Use `mapLimit` (section 9), or `p-limit`.
- **Pipeline/streaming**: process results as they arrive instead of waiting for all.

```js
const tasks = [delay(300, "c"), delay(100, "a"), delay(200, "b")];
// Process in completion order:
const wrapped = tasks.map((p, i) => p.then((v) => ({ i, v })));
const pending = new Set(wrapped);
while (pending.size) {
  const done = await Promise.race(pending);
  pending.delete(wrapped[done.i]);
  console.log(done.v);   // a, b, c (in order of completion)
}
```

- Sequential reduce:

```js
const results = await [1, 2, 3].reduce(
  async (accP, n) => [...(await accP), await delay(10, n * 2)],
  Promise.resolve([])
);
console.log(results);   // [ 2, 4, 6 ]
```

---

## 12. fetch API

`fetch(url)` makes an HTTP request and returns a **Promise** of a `Response`. Reading the body is a **second** async step.

```js
async function getTodo() {
  const response = await fetch("https://jsonplaceholder.typicode.com/todos/1");
  const data = await response.json();    // parse JSON body (also async)
  console.log(data);
  // { userId: 1, id: 1, title: 'delectus aut autem', completed: false }
}
getTodo();
```

**Important:** `fetch` only rejects on **network failure** (DNS, offline, CORS block). A `404` or `500` is **still a fulfilled promise**. Check `response.ok`.

```js
async function getJson(url) {
  const res = await fetch(url);
  if (!res.ok) {
    throw new Error(`HTTP ${res.status} ${res.statusText}`);
  }
  return res.json();
}

try {
  await getJson("https://jsonplaceholder.typicode.com/todos/99999");
} catch (e) {
  console.log(e.message);   // HTTP 404 Not Found
}
```

Sending data:

```js
const res = await fetch("https://jsonplaceholder.typicode.com/posts", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "hello", body: "world", userId: 1 }),
});
console.log(res.status);            // 201
console.log(await res.json());      // { title: 'hello', body: 'world', userId: 1, id: 101 }
```

Body readers (each can be used **once**): `.json()`, `.text()`, `.blob()`, `.arrayBuffer()`, `.formData()`. Use `res.clone()` to read twice.

- Query strings: build with `URL` / `URLSearchParams` (handles encoding).

```js
const url = new URL("https://api.example.com/search");
url.searchParams.set("q", "js & promises");
url.searchParams.set("page", 2);
console.log(url.href);   // https://api.example.com/search?q=js+%26+promises&page=2
```

- **Parallel requests**:

```js
const [user, posts] = await Promise.all([
  getJson("https://jsonplaceholder.typicode.com/users/1"),
  getJson("https://jsonplaceholder.typicode.com/posts?userId=1"),
]);
```

- **Streaming** a response body with `res.body.getReader()` or `for await (const chunk of res.body)` (in Node 18+/modern browsers).
- No built-in timeout or retries: use `AbortSignal.timeout(ms)` (next section) and a retry helper.
- Browser specifics: CORS rules, `credentials: "include"` for cookies, `mode`, `cache`.
- Node 18+ includes global `fetch` (undici). Handle `res.headers.get("content-type")` before `json()` when APIs may return HTML error pages.
- Wrap it once in your app (`api.js`) for base URL, auth headers, error mapping, and retries.

---

## 13. Cancellation with AbortController

Promises cannot be cancelled, but many APIs (like `fetch`) accept an **AbortSignal**. Create an `AbortController`, pass its `signal`, and call `abort()` to cancel.

```js
const controller = new AbortController();

fetch("https://jsonplaceholder.typicode.com/todos/1", { signal: controller.signal })
  .then((r) => r.json())
  .then(console.log)
  .catch((err) => {
    if (err.name === "AbortError") console.log("request cancelled");
    else console.log("other error", err);
  });

controller.abort();   // cancels the in-flight request
// request cancelled
```

- `AbortSignal.timeout(ms)` gives a signal that aborts automatically (reason `TimeoutError`).
- `AbortSignal.any([s1, s2])` combines signals.
- `controller.abort(reason)` lets you provide a reason; read it through `signal.reason`.
- Typical use: cancel the **previous** request when the user types again (search-as-you-type), or on component unmount.

```js
try {
  const res = await fetch("https://httpbin.org/delay/5", { signal: AbortSignal.timeout(1000) });
  console.log(res.status);
} catch (e) {
  console.log(e.name);   // TimeoutError
}

let current;
async function search(q) {
  current?.abort();                         // cancel the previous request
  current = new AbortController();
  try {
    const res = await fetch(`/api/search?q=${encodeURIComponent(q)}`, { signal: current.signal });
    return await res.json();
  } catch (e) {
    if (e.name !== "AbortError") throw e;   // ignore our own cancellations
  }
}
```

Make your **own** async functions cancellable:

```js
function sleep(ms, { signal } = {}) {
  return new Promise((resolve, reject) => {
    if (signal?.aborted) return reject(signal.reason);
    const id = setTimeout(() => { signal?.removeEventListener("abort", onAbort); resolve(); }, ms);
    function onAbort() {
      clearTimeout(id);
      reject(signal.reason);
    }
    signal?.addEventListener("abort", onAbort, { once: true });
  });
}

const ac = new AbortController();
sleep(5000, { signal: ac.signal }).catch((e) => console.log(e.name));   // AbortError
ac.abort();
```

- `signal.throwIfAborted()` is a handy guard inside long loops.
- Event listeners also accept `{ signal }` to remove themselves on abort: `el.addEventListener("click", fn, { signal })`.
- An aborted `fetch` rejects with `DOMException` named `AbortError` (not an `Error` subclass in some runtimes: check `e.name`).
- Cancellation is **cooperative**: the callee must observe the signal.

---

## 14. Top-Level await

In **ES modules** you can use `await` directly at the top of the file, without wrapping it in an `async` function.

```js
// app.mjs  (or <script type="module">)
const res = await fetch("https://jsonplaceholder.typicode.com/todos/1");
const todo = await res.json();
console.log(todo.title);
```

It does **not** work in classic scripts or CommonJS (`require`). In Node use `.mjs` or `"type": "module"` in `package.json`.

- A module with top-level `await` makes every module that **imports** it wait until it finishes. Sibling modules without dependency on each other can still load in parallel.
- Good for: loading config, opening a DB connection, dynamic imports, conditional polyfills.

```js
// config.mjs
export const config = await fetch("/config.json").then((r) => r.json());

// main.mjs
import { config } from "./config.mjs";   // main waits until config is ready
console.log(config);

// dynamic import + fallback
const { default: chalk } = await import("chalk").catch(() => ({ default: (s) => s }));
```

- If the awaited promise **rejects**, the module fails to load and importers get the error.
- **Circular imports + TLA** can deadlock; avoid.
- Slow top-level awaits hurt startup time of everything that imports them; keep them fast or lazy-load via function.
- Not allowed in `.cjs`; `require()` of an ESM graph with TLA throws in older Node versions.
- A safer lazy-init pattern avoids blocking imports:

```js
let _db;
export function getDb() {
  return (_db ??= connect());   // cache the PROMISE so concurrent callers share one connection
}
async function connect() { return { connected: true }; }
```

---

## 15. Async Iterators and Generators

A normal `for...of` works on sync iterables. For data that arrives **over time** (pages, streams, events) use **`for await...of`** with async iterables.

```js
const delay = (ms, v) => new Promise((r) => setTimeout(() => r(v), ms));

async function* countdown(n) {      // async generator
  while (n > 0) {
    await delay(200, null);
    yield n--;
  }
}

for await (const x of countdown(3)) console.log(x);
// 3
// 2
// 1
```

- `async function*` returns an **async generator** object, which has `[Symbol.asyncIterator]`.
- `for await` also accepts a plain array of promises: values are awaited one by one.
- Practical use: **paginated APIs**.

```js
async function* paginate(fetchPage) {
  let page = 1;
  while (true) {
    const items = await fetchPage(page++);
    if (items.length === 0) return;
    yield* items;                   // yield each item
  }
}

const fakeApi = async (p) => (p <= 2 ? [`item${p}a`, `item${p}b`] : []);
for await (const item of paginate(fakeApi)) console.log(item);
// item1a, item1b, item2a, item2b

for await (const v of [delay(50, "x"), "y", delay(10, "z")]) console.log(v);   // x y z
```

Custom async iterable:

```js
const ticker = {
  async *[Symbol.asyncIterator]() {
    for (let i = 1; i <= 3; i++) { await delay(100); yield i; }
  },
};
for await (const t of ticker) console.log("tick", t);   // tick 1, tick 2, tick 3
```

- Breaking out of `for await` calls the iterator's `return()`, so `finally` blocks in the generator run (cleanup of resources).

```js
async function* withCleanup() {
  try {
    yield 1; yield 2; yield 3;
  } finally {
    console.log("cleanup");
  }
}
for await (const v of withCleanup()) {
  console.log(v);
  if (v === 2) break;
}
// 1
// 2
// cleanup
```

- Node streams (`Readable`) and `fetch` response bodies are async iterable:

```js
// Node.js
import { createReadStream } from "node:fs";
import readline from "node:readline";
const rl = readline.createInterface({ input: createReadStream("big.txt") });
for await (const line of rl) { /* process line by line, constant memory */ }
```

- Async generators process **one item at a time** (back-pressure friendly); combine with `Promise.all` batches for throughput.
- Newer: `Array.fromAsync(asyncIterable)` collects into an array; async iterator helpers (`.map`, `.filter`, `.take`) are arriving in newer engines.
- Calling `next()` concurrently on an async generator queues the requests: they are still processed in order.

---

## 16. Unhandled Rejections

A rejected promise with **no `.catch`** (and no `try/catch` around an `await`) is an **unhandled rejection**.

```js
Promise.reject(new Error("nobody handles me"));
// Node:    crashes the process (since v15) with the error
// Browser: logs "Uncaught (in promise) Error: nobody handles me"
```

Fix: always handle rejections at the end of a chain.

```js
Promise.reject(new Error("handled")).catch((e) => console.log(e.message));   // handled
```

Global hooks (last-resort logging, not control flow):

```js
// Browser
window.addEventListener("unhandledrejection", (event) => {
  console.error("Unhandled:", event.reason);
  event.preventDefault();       // suppress default console error
});
window.addEventListener("rejectionhandled", () => console.log("handled late"));

// Node.js
process.on("unhandledRejection", (reason, promise) => {
  console.error("Unhandled Rejection:", reason);
  // log, flush metrics, then exit: state may be inconsistent
  process.exit(1);
});
```

The event fires if a rejection has no handler by the time the microtask queue drains (in browsers/Node, at the end of the current turn), so attaching a handler **later** can be too late.

```js
const p = Promise.reject(new Error("late"));
setTimeout(() => p.catch(() => {}), 0);   // too late: unhandledrejection was already reported
```

Common causes:
- Calling an `async` function without `await` / `.catch`.
- A "floating" promise inside an event handler or `forEach`.
- Not returning the inner promise in a `.then`.
- Throwing inside an async callback passed to `setTimeout`/`EventEmitter`.

- Node's default (`--unhandled-rejections=throw`) turns it into an uncaught exception. Don't just swallow it with a global handler; fix the root cause.
- Fire-and-forget tasks should still have a catch:

```js
function fireAndForget(promise) {
  promise.catch((err) => console.error("background task failed:", err));
}
fireAndForget(Promise.reject(new Error("background")));
```

- Lint rules: `@typescript-eslint/no-floating-promises`, `no-misused-promises` catch most of these.
- `async` event handlers: the framework ignores the returned promise, so wrap the body in `try/catch`.

```js
button.addEventListener("click", async () => {
  try { await save(); }
  catch (e) { showToast(e.message); }
});
```

- In `Promise.all`, after the first rejection the others' later rejections are handled internally (no extra unhandled warnings), but side effects still occur.
- Always **attach handlers synchronously** after creating a promise you will await later (see section 11).

---

## 17. Ordering Puzzles

Work through the logic: **sync code first, then all microtasks, then one macrotask, then microtasks again...**

### Puzzle 1: the classic

```js
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
```
Output: `1`, `4`, `3`, `2`.

### Puzzle 2: nested microtasks and timers

```js
setTimeout(() => console.log("timeout 1"), 0);

Promise.resolve()
  .then(() => {
    console.log("promise 1");
    setTimeout(() => console.log("timeout 2 (from promise)"), 0);
  })
  .then(() => console.log("promise 2"));

setTimeout(() => console.log("timeout 3"), 0);
console.log("sync");
```
Output:
```
sync
promise 1
promise 2
timeout 1
timeout 3
timeout 2 (from promise)
```
Reason: sync first; microtasks `promise 1`, `promise 2`; then timers in the order they were registered (timeout 1, timeout 3, then the one registered during `promise 1`).

### Puzzle 3: async/await ordering

```js
async function async1() {
  console.log("async1 start");
  await async2();
  console.log("async1 end");
}
async function async2() {
  console.log("async2");
}

console.log("script start");
setTimeout(() => console.log("setTimeout"), 0);
async1();
new Promise((resolve) => {
  console.log("promise1");
  resolve();
}).then(() => console.log("promise2"));
console.log("script end");
```
Output:
```
script start
async1 start
async2
promise1
script end
async1 end
promise2
setTimeout
```
Reason: `async2()` returns an already-resolved native promise, so `await` continues after **one** microtask tick; `async1 end` was queued before `promise2`.

### Puzzle 4: `then` vs returning a promise (extra ticks)

```js
Promise.resolve()
  .then(() => { console.log(0); return Promise.resolve("a"); })   // returning a promise costs extra ticks
  .then((v) => console.log(v));

Promise.resolve()
  .then(() => console.log(1))
  .then(() => console.log(2))
  .then(() => console.log(3))
  .then(() => console.log(4));
```
Output: `0`, `1`, `2`, `3`, `a`, `4`.

Reason: resolving a `then` callback with a **promise** takes about **two extra microtask ticks** (the engine schedules a job to call `.then` on the returned promise). The second chain advances in the meantime.

### Puzzle 5: `await` of a thenable and errors

```js
(async () => {
  try {
    await Promise.reject(new Error("e1"));
    console.log("not reached");
  } catch (e) {
    console.log("caught", e.message);
  } finally {
    console.log("finally");
  }
  console.log("after");
})();
console.log("sync end");
```
Output: `sync end`, `caught e1`, `finally`, `after`.

### Puzzle 6: `setTimeout` order with different delays

```js
setTimeout(() => console.log("A"), 10);
setTimeout(() => console.log("B"), 0);
setTimeout(() => console.log("C"), 5);
setTimeout(() => console.log("D"), 0);
```
Output: `B`, `D`, `C`, `A` (sorted by delay, ties by registration order).

### Puzzle 7: `finally` and `return`

```js
Promise.resolve("x")
  .finally(() => { console.log("fin"); return "ignored"; })
  .then((v) => console.log("value", v));
```
Output: `fin`, `value x`.

### Debugging recipe
1. Mark every line as **sync**, **microtask** (`then`, `await` continuation, `queueMicrotask`), or **macrotask** (`setTimeout`, I/O, events).
2. Run all sync code. 3. Drain microtasks in FIFO order (new ones go to the end of the same drain). 4. Run one macrotask. 5. Repeat from step 3.
6. `await p` continues after `p` settles plus one tick; returning a promise from `then` adds about two more ticks.

---

## Quick Cheat Sheet

```js
// Timers
const t = setTimeout(fn, ms, ...args);  clearTimeout(t);
const i = setInterval(fn, ms);          clearInterval(i);
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

// Promise
new Promise((resolve, reject) => { /* executor runs synchronously */ });
p.then(onOk, onErr)  p.catch(onErr)  p.finally(cleanup);
Promise.resolve(v)  Promise.reject(e)  Promise.withResolvers();

// Combinators
Promise.all([...])         // all values, or first rejection
Promise.allSettled([...])  // always fulfils: [{status, value|reason}]
Promise.race([...])        // first to settle
Promise.any([...])         // first fulfilment, or AggregateError

// async / await
async function f() {
  try { const x = await p; return x; }
  catch (e) { /* handle */ }
  finally { /* cleanup */ }
}
await Promise.all(items.map(fn));         // parallel
for (const x of items) await fn(x);       // sequential
for await (const chunk of asyncIterable) {}

// Cancel / timeout
const ac = new AbortController();
fetch(url, { signal: ac.signal });  ac.abort();
fetch(url, { signal: AbortSignal.timeout(3000) });

// fetch
const res = await fetch(url);
if (!res.ok) throw new Error(res.status);
const data = await res.json();
```

| Topic                     | Remember                                                          |
|---------------------------|-------------------------------------------------------------------|
| Event loop order          | sync, then **all** microtasks, then **one** macrotask, repeat     |
| Microtasks                | `then/catch/finally`, `await` continuations, `queueMicrotask`     |
| Macrotasks                | timers, I/O, UI events                                            |
| `setTimeout(fn, 0)`       | After current code and microtasks, never immediately              |
| `async` function          | Always returns a Promise; sync until the first `await`            |
| `fetch`                   | Rejects only on network errors; check `res.ok`                    |
| `forEach(async ...)`      | Does not wait; use `for...of` or `Promise.all(map)`               |
| Independent tasks         | Start together, then `await Promise.all`                          |
| Cancellation              | Cooperative, via `AbortSignal`                                    |
| Unhandled rejections      | Always `catch` or `try/await`; handle at the end of chains        |

---

## Practice Questions

**1.** What is the output?
```js
console.log("a");
setTimeout(() => console.log("b"), 0);
Promise.resolve().then(() => console.log("c"));
console.log("d");
```
<details><summary>Answer</summary>

`a`, `d`, `c`, `b`. Sync logs first; the promise callback is a microtask and runs before the timer's macrotask.
</details>

**2.** Why does this print `3 3 3`, and how do you fix it?
```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0);
```
<details><summary>Answer</summary>

`var` creates one shared binding; by the time the timers fire, the loop has ended and `i === 3`. Use `let` (new binding per iteration) or pass `i` as an argument: `setTimeout(console.log, 0, i)`.
</details>

**3.** What is the difference between `Promise.all` and `Promise.allSettled`?
<details><summary>Answer</summary>

`all` rejects as soon as any input rejects (fail-fast) and otherwise returns an array of values. `allSettled` never rejects; it waits for every promise and returns `{status: "fulfilled", value}` or `{status: "rejected", reason}` objects.
</details>

**4.** What does this log?
```js
async function f() {
  console.log(1);
  await null;
  console.log(2);
}
f();
console.log(3);
```
<details><summary>Answer</summary>

`1`, `3`, `2`. The function body runs synchronously up to the first `await`; the rest resumes later as a microtask.
</details>

**5.** Will this print "Not found"? Explain.
```js
const res = await fetch("https://example.com/does-not-exist");
console.log(res.ok ? "OK" : "Not found");
try { await fetch("https://example.com/does-not-exist"); } catch { console.log("rejected"); }
```
<details><summary>Answer</summary>

Yes, it prints `Not found` (status 404) and never prints `rejected`. `fetch` only rejects on network-level failures; HTTP error statuses still fulfil, so you must check `res.ok`.
</details>

**6.** Rewrite so the two requests run in parallel:
```js
const a = await getA();
const b = await getB();
```
<details><summary>Answer</summary>

```js
const [a, b] = await Promise.all([getA(), getB()]);
```
(or start both promises first and `await` them afterwards, being careful with unhandled rejections).
</details>

**7.** What is wrong with this code?
```js
async function run(ids) {
  ids.forEach(async (id) => {
    await save(id);
  });
  console.log("all saved");
}
```
<details><summary>Answer</summary>

`forEach` ignores the promises returned by the callback, so `"all saved"` prints before saving finishes and errors become unhandled rejections. Use `await Promise.all(ids.map(save))` for parallel, or `for (const id of ids) await save(id);` for sequential.
</details>

**8.** What does this print?
```js
Promise.reject(new Error("A"))
  .catch((e) => { console.log("1", e.message); })
  .then(() => console.log("2"))
  .finally(() => console.log("3"));
```
<details><summary>Answer</summary>

`1 A`, `2`, `3`. `catch` handled the error and returned normally (`undefined`), so the chain continues in the fulfilled state, and `finally` always runs.
</details>

**9.** How do you implement a 2-second timeout for any promise `p`?
<details><summary>Answer</summary>

```js
const withTimeout = (p, ms) =>
  Promise.race([
    p,
    new Promise((_, rej) => setTimeout(() => rej(new Error("timeout")), ms)),
  ]);
```
Note this does not cancel `p`; for `fetch` use `AbortSignal.timeout(2000)` instead. Clear the timer when `p` wins to avoid keeping the process alive.
</details>

**10.** Predict the order:
```js
setTimeout(() => console.log("T"), 0);
(async () => {
  console.log("A");
  await Promise.resolve();
  console.log("B");
})();
Promise.resolve().then(() => console.log("C"));
console.log("D");
```
<details><summary>Answer</summary>

`A`, `D`, `B`, `C`, `T`. `A` prints synchronously inside the async function; `D` follows. Microtasks run in the order queued: the `await` continuation (`B`) was queued before the `.then` callback (`C`). The timer (macrotask) runs last.
</details>
