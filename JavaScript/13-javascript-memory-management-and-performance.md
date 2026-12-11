# JavaScript Memory Management and Performance
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Memory Life Cycle](#1-memory-life-cycle)
2. [Stack vs Heap](#2-stack-vs-heap)
3. [Garbage Collection and Mark-and-Sweep](#3-garbage-collection-and-mark-and-sweep)
4. [Common Memory Leaks](#4-common-memory-leaks)
5. [WeakMap, WeakRef and FinalizationRegistry](#5-weakmap-weakref-and-finalizationregistry)
6. [Profiling with DevTools](#6-profiling-with-devtools)
7. [Debounce and Throttle](#7-debounce-and-throttle)
8. [Avoiding Layout Thrashing](#8-avoiding-layout-thrashing)
9. [Big-O and Algorithmic Performance](#9-big-o-and-algorithmic-performance)
10. [Event Loop Blocking](#10-event-loop-blocking)
11. [Tooling and Best Practices](#11-tooling-and-best-practices)
12. [Quick Cheat Sheet](#quick-cheat-sheet)
13. [Practice Questions](#practice-questions)

---

## 1. Memory Life Cycle

JavaScript manages memory **automatically**. You do not call `malloc` or `free`. Every value goes through the same three stages:

1. **Allocate**: memory is reserved when you create a value.
2. **Use**: you read and write the value.
3. **Release**: when the value is no longer needed, the engine frees it (garbage collection).

```js
let name = "Asha";                 // allocate a string
const user = { id: 1, name };      // allocate an object
const nums = [1, 2, 3];            // allocate an array
function greet() {}                // allocate a function object

console.log(user.name);            // use

// release: happens automatically after nothing can reach the value any more
```

Things that allocate memory: variable declarations of objects/arrays/functions, string concatenation, `new` expressions, closures, DOM node creation, `Map`/`Set` entries, timers, and event listeners.

**"No longer needed" really means "no longer reachable".** The engine cannot know your intent. It only knows whether any live code can still reach a value through variables, properties, closures or other references from the **roots**.

```js
let data = { big: new Array(1_000_000).fill(0) };
console.log(data.big.length); // 1000000

data = null;   // the object is now unreachable -> eligible for collection
```

You can keep memory alive without realizing it:

```js
const cache = [];
function process(item) {
  cache.push(item);   // cache is reachable forever -> every item stays in memory
}
```

Rule of thumb: memory stays as long as **something reachable points to it**.

- Engines (V8, SpiderMonkey, JavaScriptCore) allocate objects on a managed **heap** divided into regions (V8: new space / young generation, old space, large object space, code space).
- Allocation in the young generation is very cheap (a pointer bump). Most objects die young, which is why short-lived temporary objects are cheap but **not free**: churn triggers more frequent minor GCs and can cause jank.
- Memory is measured as:
  - **Shallow size**: memory held by the object itself.
  - **Retained size**: memory that would be freed if the object were collected (it includes objects only it keeps alive).
- Check memory in the browser: `performance.memory` (Chrome only, coarse) or the more accurate `performance.measureUserAgentSpecificMemory()` (needs cross-origin isolation). In Node:

```js
const mb = (n) => (n / 1024 / 1024).toFixed(1) + " MB";
const m = process.memoryUsage();
console.log({ rss: mb(m.rss), heapUsed: mb(m.heapUsed), heapTotal: mb(m.heapTotal) });
// { rss: '38.2 MB', heapUsed: '4.9 MB', heapTotal: '6.1 MB' }   (values vary)
```

---

## 2. Stack vs Heap

JavaScript uses two kinds of memory:

| | Stack | Heap |
|---|-------|------|
| Stores | primitives (small values), function call frames, references | objects, arrays, functions, closures' captured variables, strings (large) |
| Size | small, fixed | large, dynamic |
| Speed | very fast | slower |
| Cleanup | automatic when a function returns | garbage collector |

Primitives: `number`, `string`, `boolean`, `null`, `undefined`, `bigint`, `symbol`. They are copied **by value**.

```js
let a = 10;
let b = a;     // copy of the value
b = 20;
console.log(a, b); // 10 20
```

Objects are stored on the heap and variables hold a **reference** (like an address). Assignment copies the reference, not the object.

```js
const x = { n: 1 };
const y = x;        // both point to the same object
y.n = 99;
console.log(x.n);   // 99
console.log(x === y); // true
```

The **call stack** holds one frame per active function call (arguments, local variables, return address).

```js
function a() { return b(); }
function b() { return c(); }
function c() { return 42; }
a();
// Stack while c runs (top first): c, b, a, global
```

Too many nested calls overflow the stack:

```js
function recurse() { return recurse(); }
try {
  recurse();
} catch (e) {
  console.log(e instanceof RangeError); // true  (Maximum call stack size exceeded)
}
```

Copying objects: shallow vs deep.

```js
const original = { name: "A", tags: ["x"], nested: { v: 1 } };

const shallow = { ...original };
shallow.tags.push("y");
console.log(original.tags);   // [ 'x', 'y' ]   (shared nested array!)

const deep = structuredClone(original);
deep.tags.push("z");
console.log(original.tags);   // [ 'x', 'y' ]   (unaffected)
```

Mutation through function parameters: references are passed **by value** (the reference is copied):

```js
function rename(obj) { obj.name = "B"; }       // mutates the caller's object
function reassign(obj) { obj = { name: "C" }; } // only changes the local variable

const o = { name: "A" };
rename(o);   console.log(o.name); // B
reassign(o); console.log(o.name); // B
```

- The "primitives on the stack, objects on the heap" model is a **teaching simplification**. Engines optimize freely: V8 stores small integers (Smis) inline in tagged pointers, may keep non-escaping objects in registers (escape analysis, scalar replacement), and stores strings on the heap with several representations (ropes, internalized strings).
- **Closures** keep the variables they capture alive in heap-allocated **context objects**, even after the outer function returned.

```js
function counter() {
  let count = 0;                 // lives in a heap context, not on the stack
  return () => ++count;
}
const next = counter();
console.log(next(), next()); // 1 2
```

- **Typed arrays and `ArrayBuffer`** give compact, contiguous memory (8 bytes per `number` in a regular array of doubles vs. exact element size in typed arrays) and are faster for numeric data:

```js
const big = new Float64Array(1_000_000);   // exactly 8 MB, contiguous
```

- **Hidden classes (shapes)**: objects created with the same property order share a shape and are fast. Adding properties in different orders, deleting properties (`delete obj.x`), or changing types of values can produce slower, dictionary-mode objects. Initialize all fields in the constructor in a consistent order.

```js
class Point {
  constructor(x, y) { this.x = x; this.y = y; }   // consistent shape
}
```

---

## 3. Garbage Collection and Mark-and-Sweep

The **garbage collector (GC)** finds values that your program can no longer reach and frees their memory.

Old idea: **reference counting**: count how many references point to each object; free at zero. It fails on **cycles**:

```js
function makeCycle() {
  const a = {};
  const b = { a };
  a.b = b;        // a -> b -> a  (each has a reference count of 1)
}
makeCycle();      // under pure reference counting this would leak
```

Modern engines use **reachability** (tracing) instead, so cycles are not a problem once nothing outside can reach them.

**Mark-and-sweep** algorithm:

1. Start from the **roots**: global object, currently executing functions' local variables and the stack, active closures, registered timers/listeners.
2. **Mark** every object reachable from the roots by following references recursively.
3. **Sweep**: anything not marked is garbage; its memory is reclaimed.

```
roots ──► A ──► B ──► C        marked (alive)
            └─► D              marked (alive)

        E ──► F  (only E and F point to each other)   unmarked -> swept
```

```js
let user = { name: "Ana", friend: { name: "Ben" } };
let friend = user.friend;
user = null;
// { name: "Ana" } is unreachable -> collected
// { name: "Ben" } is still reachable through `friend` -> kept
```

Modern engines (V8's **Orinoco**) use several techniques to avoid long pauses:

| Technique | Idea |
|-----------|------|
| **Generational GC** | Young generation (collected often, cheap) and old generation (collected rarely). Objects that survive a couple of young collections are **promoted** |
| **Scavenger** (minor GC) | Copying collector for the young generation; copies live objects, discards the rest |
| **Mark-sweep-compact** (major GC) | Old generation; compaction reduces fragmentation |
| **Incremental marking** | Marking is split into small steps interleaved with JS execution |
| **Concurrent marking** | Marking runs on helper threads while JS continues |
| **Parallel scavenging** | Several threads collect the young generation at once |
| **Lazy / concurrent sweeping** | Freed memory is returned in the background |
| **Write barriers** | Track pointer changes made by JS during concurrent marking |

Consequences for you:

- Collection timing is **non-deterministic**; you cannot force or time it (`global.gc()` exists only with `node --expose-gc`, for experiments).
- Excess allocation in hot paths (for example creating objects every animation frame) increases GC frequency and can cause dropped frames. Reuse objects and arrays when profiling shows GC pressure (**object pooling**).
- A GC pause is a short stop of the main thread; heavy heap growth makes pauses longer.
- Node tuning flags: `--max-old-space-size=4096` (MB) raises the old-space limit; `--trace-gc` logs collections.

```js
// Reuse a buffer instead of allocating in a hot loop
const scratch = new Float32Array(1024);
function processFrame(input) {
  for (let i = 0; i < scratch.length; i++) scratch[i] = input[i] * 0.5;
  return scratch;   // caller must consume before the next frame
}
```

---

## 4. Common Memory Leaks

A **memory leak** is memory your program no longer needs but that is still reachable, so the GC cannot free it. The symptom is memory use that **keeps growing** over time (slow tabs, crashes, Node `JavaScript heap out of memory`).

**Leak 1: accidental globals**

```js
function setup() {
  total = 0;           // forgot let/const -> creates a global (sloppy mode)
  this.cache = [];     // `this` is the global object in a plain function call
}
setup();
console.log(globalThis.total); // 0   (stays for the lifetime of the page)
```

Fix: use `"use strict"` (modules are strict by default) so assignments to undeclared variables throw `ReferenceError`; always declare with `const`/`let`.

**Leak 2: forgotten timers**

```js
const id = setInterval(() => {
  console.log("polling...");
}, 1000);

// when the component/page is done:
clearInterval(id);    // without this, the callback (and everything it references) lives forever
```

**Leak 3: event listeners that are never removed**

```js
function mountWidget() {
  const hugeData = new Array(1_000_000).fill("x");
  const onResize = () => console.log(hugeData.length);   // closure captures hugeData
  window.addEventListener("resize", onResize);
  // widget removed from the page, but window still holds onResize -> hugeData leaks
  return () => window.removeEventListener("resize", onResize);   // cleanup function
}

const unmount = mountWidget();
unmount();   // call it when done
```

Use `AbortController` for easy bulk cleanup:

```js
const ac = new AbortController();
window.addEventListener("resize", onResize, { signal: ac.signal });
document.addEventListener("keydown", onKey, { signal: ac.signal });
ac.abort();   // removes both
```

**Leak 4: closures holding large scopes**

```js
function createHandler() {
  const bigArray = new Array(1_000_000).fill(0);
  const smallInfo = bigArray.length;
  return () => smallInfo;      // modern engines usually capture only what is used,
}                              // but eval / many closures in one scope can retain bigArray
```

Mitigation: do not keep large objects in scope longer than necessary; set to `null` or move work into a separate function so the big object goes out of scope.

```js
function createHandler() {
  const smallInfo = compute();            // big data lives only inside compute()
  return () => smallInfo;
}
function compute() {
  const bigArray = new Array(1_000_000).fill(0);
  return bigArray.length;
}
```

**Leak 5: detached DOM nodes**

```js
const refs = [];
function addRow() {
  const row = document.createElement("div");
  document.body.append(row);
  refs.push(row);       // our own array keeps a reference
}
function clearRows() {
  document.body.replaceChildren();   // removed from the page...
  // ...but `refs` still points to them: "detached DOM" nodes remain in memory
  // Fix: refs.length = 0;
}
```

**Leak 6: unbounded caches and collections**

```js
const cache = new Map();
function getUser(id) {
  if (!cache.has(id)) cache.set(id, fetchUserSync(id));  // never evicted -> grows forever
  return cache.get(id);
}
```

Fixes: bounded **LRU** cache, TTL expiry, or `WeakMap` when keyed by objects (section 5).

```js
class LRU {
  constructor(max = 100) { this.max = max; this.map = new Map(); }
  get(key) {
    if (!this.map.has(key)) return undefined;
    const val = this.map.get(key);
    this.map.delete(key);
    this.map.set(key, val);              // mark as most recently used
    return val;
  }
  set(key, val) {
    this.map.delete(key);
    this.map.set(key, val);
    if (this.map.size > this.max) {
      this.map.delete(this.map.keys().next().value);   // evict oldest
    }
  }
}
const lru = new LRU(2);
lru.set("a", 1); lru.set("b", 2); lru.get("a"); lru.set("c", 3);
console.log([...lru.map.keys()]); // [ 'a', 'c' ]   ('b' evicted)
```

**Other leak sources**

| Source | Detail |
|--------|--------|
| Observers | `IntersectionObserver`, `MutationObserver`, `ResizeObserver` never disconnected |
| Pending promises / fetches | Long-lived promise chains holding data; cancel with `AbortController` |
| Subscriptions | EventEmitter / RxJS / store subscriptions without unsubscribe (Node warns: `MaxListenersExceededWarning`) |
| Web Workers / MessagePorts | Not `terminate()`d or closed |
| Object URLs | `URL.createObjectURL` without `revokeObjectURL` |
| Console logging | Objects logged in DevTools are retained while the console is open |
| Single-page app routes | Old page components still referenced by a router or global store |
| Caches in modules | Module-level `Map`/`Array` live as long as the module |

Pattern: **every `add`/`subscribe`/`start`/`open` needs a matching `remove`/`unsubscribe`/`stop`/`close`**. Group them in a `dispose()` method.

```js
class Widget {
  #cleanup = [];

  mount() {
    const ac = new AbortController();
    window.addEventListener("resize", () => this.layout(), { signal: ac.signal });
    const timer = setInterval(() => this.refresh(), 5000);
    const io = new IntersectionObserver(() => {});
    io.observe(document.body);

    this.#cleanup.push(() => ac.abort(), () => clearInterval(timer), () => io.disconnect());
  }

  dispose() {
    this.#cleanup.forEach((fn) => fn());
    this.#cleanup.length = 0;
  }

  layout() {}
  refresh() {}
}
```

---

## 5. WeakMap, WeakRef and FinalizationRegistry

A **weak reference** does not keep its target alive. If the only references left are weak ones, the object can be collected.

**`WeakMap`**: keys must be **objects** (or non-registered symbols). Entries disappear when the key object is collected. A `WeakSet` is the equivalent for a set of objects.

```js
const meta = new WeakMap();

let el = { id: "button1" };
meta.set(el, { clicks: 0 });

console.log(meta.get(el));   // { clicks: 0 }
console.log(meta.has(el));   // true

el = null;                   // key object unreachable
// the { clicks: 0 } entry will be garbage collected automatically
```

Compare with a normal `Map`, which would keep `el` alive forever (leak).

| | `Map` | `WeakMap` |
|---|-------|-----------|
| Key types | anything | objects / symbols only |
| Holds keys strongly | yes | no (weakly) |
| Iterable (`for...of`, `.size`, `.keys()`) | yes | **no** (non-deterministic contents) |
| Methods | `get set has delete clear` | `get set has delete` |

Good uses:

**1. Associate private/extra data with objects you do not own:**

```js
const cache = new WeakMap();

function expensive(obj) {
  if (cache.has(obj)) return cache.get(obj);
  const result = JSON.stringify(obj).length;   // pretend this is expensive
  cache.set(obj, result);
  return result;
}
```

**2. Truly private data (pre-`#private` pattern):**

```js
const secrets = new WeakMap();
class Account {
  constructor(pin) { secrets.set(this, { pin }); }
  check(p) { return secrets.get(this).pin === p; }
}
const acc = new Account(1234);
console.log(acc.check(1234)); // true
console.log(Object.keys(acc)); // []
```

**3. Tracking visited objects** in graph algorithms with a `WeakSet` (as in circular-reference-safe serializers).

**`WeakRef`** holds a weak reference to an object. `deref()` returns the object or `undefined` if it was collected.

```js
let big = { data: new Array(1_000_000).fill(1) };
const ref = new WeakRef(big);

big = null;   // no strong reference left

setTimeout(() => {
  const obj = ref.deref();
  console.log(obj ? "still alive" : "collected");   // non-deterministic
}, 1000);
```

A weakly referenced cache:

```js
class WeakCache {
  #map = new Map();   // key -> WeakRef(value)
  get(key) {
    const val = this.#map.get(key)?.deref();
    if (val === undefined) this.#map.delete(key);   // lazily drop dead entries
    return val;
  }
  set(key, value) {
    this.#map.set(key, new WeakRef(value));
  }
}
```

**`FinalizationRegistry`** registers a callback that **may** run after an object is collected, useful to clean up auxiliary resources (the `Map` entries above):

```js
const registry = new FinalizationRegistry((heldValue) => {
  console.log(`cleanup for ${heldValue}`);   // e.g. remove key from a Map
});

(function () {
  const obj = {};
  registry.register(obj, "temp-object");    // callback receives "temp-object"
})();
// later, after a GC cycle (not guaranteed): cleanup for temp-object
```

Important caveats (the spec says so explicitly):

- GC timing is unpredictable; callbacks may run late or **never** (for example when the page closes). Never rely on them for correctness, only for optimization or best-effort cleanup.
- `deref()` returning an object keeps it alive until the end of the current job (synchronous turn), so a check followed by use in the same turn is safe.
- Do not use them as a replacement for explicit `dispose()`/`close()`. Use `try/finally` or the explicit resource management syntax (`using` declarations with `Symbol.dispose`, available in recent engines).
- Prefer `WeakMap`/`WeakSet` when they suffice; reach for `WeakRef` only for caches and similar optimizations.

---

## 6. Profiling with DevTools

Do not guess. **Measure.** Open DevTools (F12 or Cmd+Option+I in Chrome/Edge). Main panels for performance work:

| Panel | Use |
|-------|-----|
| **Performance** | Record a timeline: JS execution, layout, paint, long tasks, frame rate |
| **Memory** | Heap snapshots, allocation instrumentation, allocation sampling |
| **Network** | Request sizes, timings, caching |
| **Lighthouse** | Automated audit with scores and suggestions |
| **Performance monitor** | Live graph of CPU, JS heap size, DOM nodes, listeners |

Quick measurements in code:

```js
console.time("sort");
const arr = Array.from({ length: 200_000 }, () => Math.random());
arr.sort((a, b) => a - b);
console.timeEnd("sort");       // sort: 38.2 ms   (varies)

const t0 = performance.now();
// ... work ...
console.log(`took ${(performance.now() - t0).toFixed(2)} ms`);

performance.mark("start");
// ... work ...
performance.mark("end");
performance.measure("my-task", "start", "end");
console.log(performance.getEntriesByName("my-task")[0].duration);
```

**Finding a memory leak (heap snapshot comparison):**

1. Open the **Memory** panel and choose **Heap snapshot**.
2. Click the trash icon to force a GC, then take **Snapshot 1** (baseline).
3. Perform the suspicious action several times (open and close a dialog, navigate between routes).
4. Force GC again and take **Snapshot 2**.
5. Select Snapshot 2 and change the view to **Comparison** (against Snapshot 1). Sort by **# Delta** or **Size Delta**.
6. Look for classes that keep growing: `(closure)`, `(string)`, `Detached HTMLDivElement`, your own class names.
7. Click an object and read the **Retainers** panel at the bottom: it shows the chain of references keeping it alive. Fix the link in that chain.

Tip: type **"Detached"** in the snapshot's class filter to find detached DOM trees.

**Allocation timeline:** the "Allocation instrumentation on timeline" option shows blue bars for allocations that are still alive; if bars persist after GC, they are suspects.

**Performance panel reading:**

- Red corner markers on the main thread flame chart denote **long tasks** (more than 50 ms).
- "Recalculate Style", "Layout" and "Paint" blocks reveal rendering cost; many purple Layout blocks inside JS functions signal layout thrashing.
- Enable **Memory** checkbox while recording to see the JS heap line: a **sawtooth** pattern (grows then drops) is healthy; a staircase that never drops back is a leak.

- **Bottom-up / Call tree / Event log** tabs help find hot functions by **Self time** (time in the function itself) vs **Total time**.
- **CPU throttling** (4x or 6x slowdown) and **network throttling** emulate low-end phones. Always test on realistic devices.
- **Core Web Vitals:** LCP (Largest Contentful Paint, loading), INP (Interaction to Next Paint, responsiveness), CLS (Cumulative Layout Shift, visual stability). Measure with the `web-vitals` library or `PerformanceObserver`:

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log("LCP candidate:", entry.startTime.toFixed(0), "ms", entry.element);
  }
}).observe({ type: "largest-contentful-paint", buffered: true });

new PerformanceObserver((list) => {
  for (const e of list.getEntries()) console.log("long task:", e.duration.toFixed(0), "ms");
}).observe({ type: "longtask", buffered: true });
```

- **Node.js profiling:**
  - `node --inspect app.js` then open `chrome://inspect` for the same DevTools.
  - `node --prof app.js` and `node --prof-process isolate*.log` for CPU profiles.
  - `node --heap-prof` writes a heap profile; `v8.writeHeapSnapshot()` writes a `.heapsnapshot` file at runtime.
  - Tools: `clinic.js` (doctor, flame, bubbleprof), `0x` flame graphs.

```js
// Node: take a snapshot on demand
import v8 from "node:v8";
const file = v8.writeHeapSnapshot();   // returns filename; load it in DevTools Memory panel
console.log("snapshot written to", file);
```

- **Benchmarking caveats:** microbenchmarks are easily fooled by JIT warm-up, dead-code elimination, and inline caching. Run many iterations, warm up first, and use a proper tool (`tinybench`, `mitata`, `benchmark.js`, `performance.now`). Optimize only measured hot spots.

---

## 7. Debounce and Throttle

Some events fire very often (`input`, `scroll`, `resize`, `mousemove`). Running expensive code on each one wastes CPU. Two tools limit how often your function runs:

| | Debounce | Throttle |
|---|----------|----------|
| Idea | wait until the events **stop** for N ms, then run once | run at most **once every N ms** while events keep coming |
| Typing in a search box | send the request after the user pauses | (less suitable) |
| Scrolling | update after scrolling ends | update position every 100 ms while scrolling |
| Analogy | elevator door waits until nobody enters | a tap that drips once per second |

**Debounce**

```js
function debounce(fn, delay = 300) {
  let timer;
  return function (...args) {
    clearTimeout(timer);                       // reset the countdown on every call
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}

const search = debounce((query) => console.log("searching for", query), 300);

search("j");
search("ja");
search("jav");
search("java");
// ...300 ms of silence...
// searching for java        (only one call)
```

Usage:

```js
input.addEventListener("input", debounce((e) => fetchSuggestions(e.target.value), 300));
window.addEventListener("resize", debounce(recalculateLayout, 200));
```

**Throttle**

```js
function throttle(fn, interval = 200) {
  let lastCall = 0;
  return function (...args) {
    const now = Date.now();
    if (now - lastCall >= interval) {
      lastCall = now;
      fn.apply(this, args);
    }
  };
}

const onScroll = throttle(() => console.log("scroll position", window.scrollY), 200);
window.addEventListener("scroll", onScroll, { passive: true });
```

**Debounce with `leading`, `trailing`, `cancel` and `flush`:**

```js
function debounce(fn, delay = 300, { leading = false, trailing = true } = {}) {
  let timer = null;
  let lastArgs = null;
  let lastThis = null;

  function invoke() {
    fn.apply(lastThis, lastArgs);
    lastArgs = lastThis = null;
  }

  function debounced(...args) {
    lastArgs = args;
    lastThis = this;
    const callNow = leading && timer === null;

    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = null;
      if (trailing && lastArgs) invoke();
    }, delay);

    if (callNow) invoke();       // run immediately on the first call of a burst
  }

  debounced.cancel = () => { clearTimeout(timer); timer = null; lastArgs = lastThis = null; };
  debounced.flush = () => {
    if (timer !== null && lastArgs) { clearTimeout(timer); timer = null; invoke(); }
  };
  return debounced;
}
```

**Throttle with trailing call** (so the final value is never lost):

```js
function throttle(fn, interval = 200) {
  let last = 0;
  let timer = null;
  let pendingArgs = null;

  return function (...args) {
    const now = Date.now();
    const remaining = interval - (now - last);

    if (remaining <= 0) {
      clearTimeout(timer);
      timer = null;
      last = now;
      fn.apply(this, args);
    } else {
      pendingArgs = args;
      if (!timer) {
        timer = setTimeout(() => {
          last = Date.now();
          timer = null;
          fn.apply(this, pendingArgs);
        }, remaining);
      }
    }
  };
}
```

Other points:

- For visual updates, prefer **`requestAnimationFrame`** throttling over time-based throttling.
- Combine debounce with **`AbortController`** to cancel stale requests (avoids race conditions where an old, slower response overwrites a newer one):

```js
let controller;
const suggest = debounce(async (q) => {
  controller?.abort();
  controller = new AbortController();
  try {
    const res = await fetch(`/api/suggest?q=${encodeURIComponent(q)}`, { signal: controller.signal });
    render(await res.json());
  } catch (e) {
    if (e.name !== "AbortError") throw e;
  }
}, 250);
```

- Create the debounced function **once** (not inside a render function or event handler), or each call gets its own timer and debouncing does nothing.
- Libraries: `lodash.debounce`/`throttle`, which implement `leading`/`trailing`/`maxWait`.

---

## 8. Avoiding Layout Thrashing

When the page changes, the browser goes through the **rendering pipeline**: Style, Layout (reflow: compute sizes and positions), Paint, Composite.

**Layout is expensive.** Changing sizes or positions of elements invalidates layout. The browser normally batches work and performs layout **once per frame**.

Properties that read layout and **force** the browser to calculate it immediately: `offsetWidth/offsetHeight/offsetTop`, `clientWidth/clientHeight`, `scrollTop/scrollHeight`, `getBoundingClientRect()`, `getComputedStyle(...)` (for layout values), `innerWidth`.

**Layout thrashing** (forced synchronous layout) means alternating **reads** and **writes** in a loop. Each read after a write forces a fresh layout.

```js
// BAD: read, write, read, write ... layout is recomputed on every iteration
const items = document.querySelectorAll(".item");
items.forEach((el) => {
  const width = el.parentElement.offsetWidth;   // READ  (forces layout)
  el.style.width = width / 2 + "px";            // WRITE (invalidates layout)
});
```

Fix: **batch all reads first, then all writes.**

```js
// GOOD: 1 layout instead of N
const widths = Array.from(items, (el) => el.parentElement.offsetWidth);   // all reads
items.forEach((el, i) => {
  el.style.width = widths[i] / 2 + "px";                                  // all writes
});
```

Other practical rules:

- Change **classes** instead of many individual style properties.
- Build DOM off-screen (`DocumentFragment`) and insert once.
- Use `display: none` (or `hidden`) while making many changes, then show.
- Animate `transform` and `opacity`, which usually skip layout and paint and run on the compositor.

```js
// Layout-triggering (slow)
el.style.left = x + "px";
// Compositor-friendly (fast)
el.style.transform = `translateX(${x}px)`;
```

**Read/write scheduling with `requestAnimationFrame`:** do reads at the start of the frame, writes after, in separate queues (the idea behind the `fastdom` library).

```js
const reads = [];
const writes = [];
let scheduled = false;

const measure = (fn) => { reads.push(fn); schedule(); };
const mutate = (fn) => { writes.push(fn); schedule(); };

function schedule() {
  if (scheduled) return;
  scheduled = true;
  requestAnimationFrame(() => {
    reads.splice(0).forEach((fn) => fn());    // all reads first
    writes.splice(0).forEach((fn) => fn());   // then all writes
    scheduled = false;
  });
}

measure(() => {
  const h = box.offsetHeight;
  mutate(() => { box.style.height = h * 2 + "px"; });
});
```

More techniques:

- **CSS containment** (`contain: layout paint style;` or `content-visibility: auto`) lets the browser skip rendering off-screen subtrees, a big win for long lists.
- **`will-change`** hints at upcoming transform/opacity animations; use sparingly because it consumes memory (it creates compositor layers).
- **Virtualize long lists**: only render rows near the viewport (libraries like `react-window`, or your own `IntersectionObserver` windowing). Rendering 50 DOM rows beats 50,000.
- Prefer `ResizeObserver` and `IntersectionObserver` over polling `getBoundingClientRect()` in scroll handlers.
- Use `Element.animate()` / CSS transitions rather than JS-driven per-frame style changes where possible.
- Measure: in the Performance panel, a warning "Forced reflow is a likely performance bottleneck" points at the thrashing line.

Cost reminder (typical order): reading layout when it is already clean is cheap; reading layout after a write is expensive; layout of a large DOM (tens of thousands of nodes) is very expensive; keep DOM size small (under roughly 1500 nodes is a common Lighthouse guideline).

---

## 9. Big-O and Algorithmic Performance

**Big-O notation** describes how an algorithm's time (or memory) grows with input size `n`. It ignores constants and focuses on the trend.

| Notation | Name | Example | n = 1,000,000 |
|----------|------|---------|---------------|
| O(1) | constant | array index, `Map.get`, `Set.has` | 1 step |
| O(log n) | logarithmic | binary search | ~20 steps |
| O(n) | linear | loop, `indexOf`, `includes` | 1,000,000 |
| O(n log n) | linearithmic | `Array.prototype.sort` | ~20,000,000 |
| O(n²) | quadratic | nested loops over the same list | 10¹² (too slow) |
| O(2ⁿ) | exponential | naive recursive subsets / Fibonacci | impossible |

```js
const arr = [5, 3, 8];
arr[1];                 // O(1)
arr.includes(8);        // O(n)
arr.forEach(console.log); // O(n)
```

**Pick the right data structure.** The most common optimization is replacing an array search with a `Map`/`Set`.

```js
// O(n * m): includes() scans the whole array each time
function commonSlow(a, b) {
  return a.filter((x) => b.includes(x));
}

// O(n + m): build a Set once, then O(1) lookups
function commonFast(a, b) {
  const set = new Set(b);
  return a.filter((x) => set.has(x));
}

console.log(commonFast([1, 2, 3, 4], [3, 4, 5])); // [ 3, 4 ]
```

**Two Sum** (classic): brute force O(n²) vs hash map O(n):

```js
function twoSum(nums, target) {
  const seen = new Map();                 // value -> index
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (seen.has(need)) return [seen.get(need), i];
    seen.set(nums[i], i);
  }
  return null;
}
console.log(twoSum([2, 7, 11, 15], 9)); // [ 0, 1 ]
```

Costs of common built-ins:

| Operation | Cost |
|-----------|------|
| `arr.push`, `arr.pop` | O(1) amortized |
| `arr.shift`, `arr.unshift`, `arr.splice` (middle) | O(n) |
| `arr.indexOf`, `includes`, `find` | O(n) |
| `arr.sort` | O(n log n) |
| `Map/Set` `get/set/has/delete` | O(1) average |
| `obj[key]` | O(1) average |
| string `+=` in a loop | usually fine (ropes); use `array.join` for very large builds |
| spread `[...a, x]` in a loop (reduce) | O(n²) overall |

```js
// Accidentally quadratic: spreading inside reduce
const slow = items.reduce((acc, x) => [...acc, x * 2], []);   // O(n^2)
// Linear
const fast = items.map((x) => x * 2);                         // O(n)
```

**Memoization** trades memory for time:

```js
function memoize(fn) {
  const cache = new Map();
  return (arg) => {
    if (cache.has(arg)) return cache.get(arg);
    const result = fn(arg);
    cache.set(arg, result);
    return result;
  };
}

const fib = memoize((n) => (n < 2 ? n : fib(n - 1) + fib(n - 2)));
console.log(fib(50)); // 12586269025   (naive recursion: O(2^n); memoized: O(n))
```

(An unbounded cache can leak; use an LRU or `WeakMap` for object keys.)

**Binary search** on sorted data, O(log n):

```js
function binarySearch(sorted, target) {
  let lo = 0, hi = sorted.length - 1;
  while (lo <= hi) {
    const mid = (lo + hi) >>> 1;
    if (sorted[mid] === target) return mid;
    sorted[mid] < target ? (lo = mid + 1) : (hi = mid - 1);
  }
  return -1;
}
console.log(binarySearch([1, 3, 5, 7, 9, 11], 7)); // 3
```

**Space complexity** also matters: building copies in loops, `arr.slice()` repeatedly, or storing intermediate arrays (`.map().filter().map()` creates three arrays). For big data use a single pass with `for...of`, `reduce`, or lazy iterators/generators.

```js
// three intermediate arrays
const r1 = data.map(f).filter(g).map(h);
// one pass, one output array
const r2 = [];
for (const d of data) {
  const a = f(d);
  if (g(a)) r2.push(h(a));
}
```

Practical advice:

- **Big-O is not everything.** For small `n`, an array scan can beat a `Map` due to constant factors and cache locality. Choose clarity first, measure, then optimize.
- Sort comparator must be consistent: `arr.sort((a, b) => a - b)`; the default sort compares as strings (`[10, 9, 1].sort()` gives `[1, 10, 9]`).
- Avoid `delete obj[key]` on hot objects (use `Map` or set to `undefined`/rebuild).
- Prefer `for` loops over callback-heavy chains only in proven hot paths; modern engines optimize `forEach`/`map` well.
- Use `Array.prototype.toSorted`, `toReversed` for copies (O(n) copy cost still applies).
- Typed arrays and `structuredClone`/`Object.assign` are faster than hand-rolled copying in numeric or bulk situations.

---

## 10. Event Loop Blocking

JavaScript runs your code on **one thread**. While a function runs, nothing else on that thread can happen: no clicks, no rendering, no timers. A long synchronous task **blocks** the page.

```js
button.addEventListener("click", () => {
  const start = Date.now();
  while (Date.now() - start < 3000) {}   // busy loop for 3 seconds
  console.log("done");
});
// During those 3 seconds the whole tab is frozen: no scrolling, clicking or animations.
```

In Node, a blocked event loop means **every request** waits.

The event loop, simplified:

1. Run the current **task** (a script, a callback) to completion.
2. Run all **microtasks** (promise `.then`, `queueMicrotask`, `await` continuations).
3. (Browser) maybe **render**: rAF callbacks, style, layout, paint.
4. Take the next **macrotask** from the queue (timer, event, I/O) and repeat.

```js
console.log("1 sync");
setTimeout(() => console.log("4 macrotask"), 0);
Promise.resolve().then(() => console.log("3 microtask"));
console.log("2 sync");
// 1 sync
// 2 sync
// 3 microtask
// 4 macrotask
```

Consequences:

- A **long task** (over about 50 ms) delays input handling; this hurts INP.
- Microtasks can **starve** rendering and timers if they keep scheduling more microtasks:

```js
function loop() { Promise.resolve().then(loop); }   // never lets the loop reach macrotasks or rendering
// loop();   // do NOT run: freezes the tab
```

- `async/await` does not make CPU work parallel. It only makes waiting for I/O non-blocking.

```js
async function bad() {
  const n = await Promise.resolve(1);
  for (let i = 0; i < 1e10; i++) {}   // still blocks the thread
}
```

**Solutions for heavy work:**

1. **Chunk the work** and yield back to the event loop between chunks.

```js
const yieldToMain = () =>
  "scheduler" in globalThis && scheduler.yield
    ? scheduler.yield()
    : new Promise((r) => setTimeout(r, 0));

async function processLarge(items, handle) {
  let deadline = performance.now() + 12;   // budget per slice, ms
  for (const item of items) {
    handle(item);
    if (performance.now() > deadline) {
      await yieldToMain();                 // let input and rendering happen
      deadline = performance.now() + 12;
    }
  }
}
```

2. **Move work off-thread**: Web Workers in the browser, `worker_threads` or child processes in Node.

```js
// Node
import { Worker, isMainThread, parentPort, workerData } from "node:worker_threads";

if (isMainThread) {
  const w = new Worker(new URL(import.meta.url), { workerData: 40 });
  w.on("message", (r) => console.log("fib(40) =", r));   // fib(40) = 102334155
  console.log("main stays responsive");
} else {
  const fib = (n) => (n < 2 ? n : fib(n - 1) + fib(n - 2));
  parentPort.postMessage(fib(workerData));
}
```

3. **Schedule low-priority work** with `requestIdleCallback` (fallback `setTimeout`) or `scheduler.postTask(fn, { priority: "background" })`.

4. **Use streaming/incremental processing**: async iterators over chunks, `ReadableStream`, pagination, virtualized lists.

5. In Node avoid sync APIs on request paths (`fs.readFileSync`, `crypto.pbkdf2Sync`, `JSON.parse` of huge payloads, catastrophic regex):

```js
// ReDoS: nested quantifiers can take exponential time and freeze the loop
/^(a+)+$/.test("aaaaaaaaaaaaaaaaaaaaaaaa!");   // extremely slow on failing input
```

**Detecting blocking**

```js
// Node: measure event loop delay
import { monitorEventLoopDelay } from "node:perf_hooks";
const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
setInterval(() => {
  console.log("p99 delay (ms):", (h.percentile(99) / 1e6).toFixed(1));
  h.reset();
}, 5000).unref();
```

```js
// Browser: simple frame-gap watchdog
let last = performance.now();
setInterval(() => {
  const now = performance.now();
  if (now - last > 150) console.warn(`main thread blocked ~${Math.round(now - last - 100)} ms`);
  last = now;
}, 100);
```

---

## 11. Tooling and Best Practices

A checklist to build good habits:

- Declare variables with `const`/`let`; use `"use strict"` or ES modules.
- Keep variables in the **smallest scope** that works.
- Remove event listeners, timers and subscriptions when finished.
- Do not keep references to large objects you no longer need (set to `null` or let the scope end).
- Avoid doing heavy work inside `scroll`, `resize` and `input` handlers; debounce or throttle.
- Load only what you need: split code and lazy-load big modules (`import()`), compress images, use `loading="lazy"`.
- Measure before optimizing.

**Loading performance**

| Technique | How |
|-----------|-----|
| Script loading | `<script type="module">` or `defer`; `async` for independent scripts |
| Code splitting | dynamic `import()`; bundler chunks per route |
| Tree shaking | ES modules with named exports and `"sideEffects": false` |
| Minify + compress | Terser/esbuild + Brotli/gzip |
| Caching | `Cache-Control` with hashed filenames (`app.3f9a1c.js`), service workers |
| Preload | `<link rel="preload">`, `<link rel="modulepreload">`, `<link rel="preconnect">` |
| Images | modern formats (WebP/AVIF), `srcset`, width/height attributes to avoid layout shift |
| Fonts | `font-display: swap`, subset fonts |

**Runtime performance**

- Keep the DOM small; virtualize long lists.
- Batch DOM updates; read before write.
- Use event delegation (fewer listeners).
- Use `Map`/`Set` for lookups; avoid O(n²) patterns.
- Offload CPU work to workers.
- Cache expensive pure computations (memoize with bounds).
- Avoid unnecessary JSON round-trips for cloning; use `structuredClone` or avoid cloning by treating data immutably.

**Code health tooling**

| Tool | Purpose |
|------|---------|
| ESLint | catches accidental globals (`no-undef`), unused vars, missing `await`, etc. |
| TypeScript / JSDoc types | prevents shape mistakes; helps engines indirectly through consistent object shapes |
| Prettier | formatting |
| Bundle analyzers (`source-map-explorer`, `webpack-bundle-analyzer`, `vite-bundle-visualizer`) | find heavy dependencies |
| Lighthouse / PageSpeed Insights / WebPageTest | audits and lab measurements |
| `web-vitals` + RUM | field data from real users |
| Performance budgets in CI (Lighthouse CI, `bundlesize`, `size-limit`) | prevent regressions |

**Engine-friendly code (apply only in measured hot paths):**

- Keep object **shapes stable**: initialize all properties in the constructor, same order; do not add/delete properties later.
- Keep arrays **monomorphic and dense**: avoid mixing types (`[1, "a", {}]`), holes (`new Array(100)` then sparse writes), and `arr[arr.length + 100] = x`.
- Keep function arguments the same types so inline caches stay monomorphic.
- Avoid `arguments` leaking and `try/catch` hot-loop concerns of the past (modern engines handle `try/catch` fine).
- Prefer `for...of`/array methods for readability; only hand-optimize with evidence.
- Use typed arrays for numeric work; `TextEncoder/TextDecoder` for bytes and strings.
- Avoid creating closures or temporary objects/arrays in innermost loops.

```js
// stable shapes
class Particle {
  constructor(x, y) {
    this.x = x;
    this.y = y;
    this.vx = 0;     // define every field up front
    this.vy = 0;
  }
}

// avoid holey arrays
const bad = new Array(5);          // holey
const good = Array.from({ length: 5 }, () => 0);   // packed
```

**WebAssembly** is an option for compute-heavy kernels (image processing, codecs, physics), called from JS after `WebAssembly.instantiateStreaming`.

**Resilience in production:** monitor memory in long-running Node services (`process.memoryUsage()` over time, heap snapshots in staging), set sensible `--max-old-space-size`, handle backpressure on streams, and add graceful shutdown that closes servers, timers and DB connections.

**Review checklist for a PR touching performance:**

1. Is there a benchmark or profile showing the problem?
2. Is the complexity still O(n) or better in the common path?
3. Are all listeners, timers, observers and subscriptions cleaned up?
4. Are caches bounded?
5. Does any synchronous work exceed about 50 ms on a mid-range device?
6. Does it avoid forced synchronous layouts?
7. Was the improvement re-measured after the change?

---

## Quick Cheat Sheet

| Topic | Remember |
|-------|----------|
| Life cycle | allocate, use, release (automatic GC) |
| Stack | primitives, call frames, references; fast, small |
| Heap | objects, arrays, functions, closure contexts; GC managed |
| Reachability | memory is freed when unreachable from roots, not when "unused" |
| Mark-and-sweep | mark from roots, sweep the rest; cycles are fine |
| Generational GC | young (scavenge, frequent) and old (mark-compact, rare) |
| Leak sources | globals, timers, listeners, closures, detached DOM, unbounded caches, observers |
| Cleanup rule | every add/subscribe/start needs remove/unsubscribe/stop |
| `WeakMap`/`WeakSet` | weak keys (objects only), not iterable, auto-cleaned |
| `WeakRef` / `FinalizationRegistry` | non-deterministic; optimization only |
| Heap snapshot | compare two snapshots, check Retainers, filter "Detached" |
| Debounce | run after events stop |
| Throttle | run at most once per interval |
| Layout thrashing | alternate read/write; batch reads then writes |
| Fast animations | animate `transform` and `opacity` |
| `Set`/`Map` lookup | O(1) vs array `includes` O(n) |
| Sort | O(n log n); pass `(a, b) => a - b` for numbers |
| Long task | over 50 ms blocks the main thread |
| Fix blocking | chunk and yield, Web Worker / `worker_threads`, idle callbacks |
| Golden rule | measure first, optimize the proven bottleneck |

```js
// cleanup template
const ac = new AbortController();
el.addEventListener("click", onClick, { signal: ac.signal });
const t = setInterval(tick, 1000);
const dispose = () => { ac.abort(); clearInterval(t); };
```

---

## Practice Questions

**1. What are the three stages of the memory life cycle, and who handles the last one in JavaScript?**

<details><summary>Answer</summary>

Allocate, use, release. The release stage is handled automatically by the garbage collector, which frees values that are no longer reachable.
</details>

**2. What does this print, and what does it show about stack vs heap values?**

```js
let a = { n: 1 };
let b = a;
b.n = 2;
let x = 5;
let y = x;
y = 6;
console.log(a.n, x);
```

<details><summary>Answer</summary>

`2 5`. Objects are references to heap data, so `a` and `b` share one object. Primitives are copied by value, so changing `y` does not affect `x`.
</details>

**3. Explain mark-and-sweep. Why is a circular reference between two otherwise unreachable objects not a leak?**

<details><summary>Answer</summary>

The GC marks everything reachable from the roots (globals, stack, active closures) and sweeps (frees) everything unmarked. Two objects referencing only each other are not reachable from any root, so they are unmarked and freed. (Pure reference counting would have leaked them.)
</details>

**4. Find the leak.**

```js
const handlers = [];
function init() {
  const big = new Array(1e6).fill("data");
  const fn = () => big.length;
  window.addEventListener("scroll", fn);
  handlers.push(fn);
}
setInterval(init, 1000);
```

<details><summary>Answer</summary>

Every second a new 1,000,000-element array is created and captured by a listener on `window` that is never removed, and `handlers` also keeps references. Memory grows without bound. Fix: do not call `init` repeatedly without cleanup; remove the previous listener (`removeEventListener` or `AbortController`), avoid the global `handlers` array, and clear the interval when done.
</details>

**5. When would you use a `WeakMap` instead of a `Map`? Why can't you loop over a `WeakMap`?**

<details><summary>Answer</summary>

Use `WeakMap` to attach metadata or cached results to objects you do not own without preventing their collection (for example per-DOM-element data). It is not iterable because its contents depend on garbage collection timing, which is non-deterministic.
</details>

**6. A user reports the tab gets slower the longer a dashboard is open. Describe how you would investigate with DevTools.**

<details><summary>Answer</summary>

Use the Performance monitor or a recording with Memory enabled to see if the JS heap and node/listener counts only climb. In the Memory panel take a heap snapshot, repeat the suspect action several times, force GC, take a second snapshot and view Comparison. Look for growing object types and "Detached" DOM nodes, then inspect the Retainers chain to find the reference (listener, timer, global cache) that keeps them alive, and fix it.
</details>

**7. Write a debounce function and explain how it differs from throttle.**

<details><summary>Answer</summary>

```js
const debounce = (fn, ms) => {
  let t;
  return (...args) => {
    clearTimeout(t);
    t = setTimeout(() => fn(...args), ms);
  };
};
```

Debounce waits until calls stop for `ms` and then runs once (search-as-you-type). Throttle runs at most once per interval while calls continue (scroll position updates).
</details>

**8. Why is this slow and how do you fix it?**

```js
boxes.forEach((b) => {
  const h = b.offsetHeight;
  b.style.height = h + 10 + "px";
});
```

<details><summary>Answer</summary>

It interleaves layout reads (`offsetHeight`) with style writes, forcing a synchronous layout on every iteration (layout thrashing). Read all heights first into an array, then write all new heights in a second loop (or batch with `requestAnimationFrame`).
</details>

**9. Reduce this from O(n * m) to O(n + m).**

```js
const result = listA.filter((id) => listB.includes(id));
```

<details><summary>Answer</summary>

```js
const setB = new Set(listB);
const result = listA.filter((id) => setB.has(id));
```
`Set.has` is O(1) on average, so building the set costs O(m) and the filter costs O(n).
</details>

**10. Why does `await` not fix a long CPU-bound loop, and what are two ways to keep the UI responsive?**

<details><summary>Answer</summary>

`await` only yields while waiting on an asynchronous operation; the loop itself still runs synchronously on the single main thread, blocking rendering and input. Options: (1) split the work into chunks and yield between them (`setTimeout`, `scheduler.yield()`, `requestIdleCallback`); (2) move the computation to a Web Worker (or `worker_threads` in Node).
</details>
