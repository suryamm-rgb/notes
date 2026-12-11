# JavaScript Modules, JSON, Iterators, Generators, Proxy & Symbols
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [ES Modules: import and export](#1-es-modules-import-and-export)
2. [Default Exports, Re-exports and Dynamic import()](#2-default-exports-re-exports-and-dynamic-import)
3. [CommonJS vs ES Modules](#3-commonjs-vs-es-modules)
4. [JSON: parse and stringify](#4-json-parse-and-stringify)
5. [JSON Reviver, Replacer and toJSON](#5-json-reviver-replacer-and-tojson)
6. [Iteration Protocols](#6-iteration-protocols)
7. [Custom Iterables](#7-custom-iterables)
8. [Generators](#8-generators)
9. [yield\* and Lazy Sequences](#9-yield-and-lazy-sequences)
10. [Async Iterators and Async Generators](#10-async-iterators-and-async-generators)
11. [Symbols and Well-Known Symbols](#11-symbols-and-well-known-symbols)
12. [Proxy](#12-proxy)
13. [Reflect](#13-reflect)
14. [Quick Cheat Sheet](#quick-cheat-sheet)
15. [Practice Questions](#practice-questions)

---

## 1. ES Modules: import and export

A **module** is a JavaScript file that has its own scope and can share values with other files. Without modules, every `<script>` shares one global scope, which causes name collisions. Modules fix that.

- Variables declared in a module are **private** to it unless you `export` them.
- Other files use `import` to bring exported values in.

```js
// math.js
export const PI = 3.14159;

export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}
```

```js
// main.js
import { PI, add } from "./math.js";

console.log(PI);        // 3.14159
console.log(add(2, 3)); // 5
```

To use modules in a browser:

```html
<script type="module" src="main.js"></script>
```

In Node.js, use the `.mjs` extension or set `"type": "module"` in `package.json`.

> Common mistake: forgetting the file extension. In the browser and in native Node ESM, write `./math.js`, not `./math`.

Ways to export:

```js
// 1. Inline named exports
export const a = 1;
export function f() {}
export class User {}

// 2. Export list at the bottom
const x = 10;
const y = 20;
export { x, y };

// 3. Rename on export
export { x as ex, y as why };
```

Ways to import:

```js
import { a, f } from "./lib.js";            // named
import { a as alpha } from "./lib.js";      // rename
import * as lib from "./lib.js";            // namespace object
console.log(lib.a, lib.f);

import "./side-effect.js";                  // run the file only, import nothing
```

Key properties of ES modules:

| Property | Behaviour |
|----------|-----------|
| Strict mode | Always on automatically |
| Executed once | A module is evaluated one time, then cached |
| Top-level `this` | `undefined` (not `window`) |
| Static structure | `import`/`export` must be at top level, so tools can analyse them |
| Deferred | `type="module"` scripts behave like `defer` |
| Top-level `await` | Allowed in modules |

```js
// top-level await (modules only)
const res = await fetch("/api/config.json");
export const config = await res.json();
```

**Live bindings.** An import is not a copy. It is a read-only *view* of the exporting module's variable.

```js
// counter.js
export let count = 0;
export function inc() { count++; }

// main.js
import { count, inc } from "./counter.js";
console.log(count); // 0
inc();
console.log(count); // 1   (the binding is live)
// count = 5;       // TypeError: Assignment to constant variable (imports are read-only)
```

**Circular dependencies** work because of live bindings, but accessing a binding before its module has evaluated throws a `ReferenceError` (temporal dead zone for `let`/`const`/`class`). Function declarations are hoisted and available early.

**Module phases:** (1) parse and build the module graph, (2) link (create bindings), (3) evaluate in dependency order. Because the graph is static, bundlers can do **tree shaking** (drop unused exports).

**Import maps** let browsers resolve bare specifiers:

```html
<script type="importmap">
{ "imports": { "lodash": "/vendor/lodash.js" } }
</script>
<script type="module">
  import _ from "lodash";
</script>
```

---

## 2. Default Exports, Re-exports and Dynamic import()

A module can have **one default export**. The importer picks any name and does not use braces.

```js
// logger.js
export default function log(msg) {
  console.log(`[LOG] ${msg}`);
}
```

```js
// main.js
import log from "./logger.js";       // any local name works
import myLogger from "./logger.js";  // same function
log("hello");                        // [LOG] hello
```

A file can mix default and named exports:

```js
// api.js
export default class Client {}
export const VERSION = "1.0";
```

```js
import Client, { VERSION } from "./api.js";
```

**Default vs named exports**

| Aspect | Named | Default |
|--------|-------|---------|
| Count per module | many | one |
| Import syntax | `{ name }` | any name |
| Rename-safety | name must match (or use `as`) | importer can name anything |
| Tooling / refactoring | better auto-import and rename | easier to drift between files |

Many teams prefer **named exports** for consistency.

**Re-exports** build "barrel" files:

```js
// utils/index.js
export { add, multiply } from "./math.js";
export * from "./strings.js";                  // re-export all named exports
export { default as logger } from "./logger.js";
export * as dates from "./dates.js";           // namespace re-export
```

Note: `export *` does **not** re-export the default export.

**Dynamic `import()`** loads a module at runtime and returns a **Promise** of the module namespace object. It can be used anywhere, including inside functions and conditions.

```js
async function openEditor() {
  const { Editor } = await import("./editor.js");
  return new Editor();
}

button.addEventListener("click", async () => {
  const mod = await import("./heavy-chart.js");
  mod.render();
});
```

Typical uses:

- **Code splitting / lazy loading** to shrink the initial bundle.
- **Conditional loading** (polyfills, locale files).
- **Computed paths**: `await import(`./lang/${locale}.js`)`.
- Loading ESM from CommonJS in Node (`require` cannot load ESM synchronously in older versions, but `import()` always works).

The default export lives on `.default`:

```js
const mod = await import("./logger.js");
mod.default("hi");   // [LOG] hi
```

`import.meta` exposes module metadata:

```js
console.log(import.meta.url);   // file:///.../main.js   (or the page URL path)
// Node 20+: import.meta.dirname, import.meta.filename
```

Error handling: a failed dynamic import rejects, so use `try/catch` or `.catch()`.

```js
try {
  await import("./missing.js");
} catch (err) {
  console.log(err.name); // TypeError (browser) / Error (Node, ERR_MODULE_NOT_FOUND)
}
```

---

## 3. CommonJS vs ES Modules

**CommonJS (CJS)** is Node's original module system. **ES Modules (ESM)** is the official JavaScript standard.

```js
// CommonJS
// math.cjs
function add(a, b) { return a + b; }
module.exports = { add };

// main.cjs
const { add } = require("./math.cjs");
console.log(add(1, 2)); // 3
```

```js
// ESM
// math.mjs
export function add(a, b) { return a + b; }

// main.mjs
import { add } from "./math.mjs";
console.log(add(1, 2)); // 3
```

| Feature | CommonJS | ES Modules |
|---------|----------|-----------|
| Syntax | `require` / `module.exports` | `import` / `export` |
| Loading | Synchronous | Asynchronous (static graph) |
| Where allowed | Anywhere (it is a function call) | Top level (static); `import()` for dynamic |
| Values | **Copy** of exports object at require time | **Live binding** |
| `this` at top | `module.exports` | `undefined` |
| `__dirname`, `__filename` | Available | Not available (use `import.meta`) |
| Top-level `await` | No | Yes |
| Tree shaking | Hard | Easy |
| Browser support | Needs a bundler | Native |

```js
// CJS exports are values copied at require time
// counter.cjs
let count = 0;
module.exports = { count, inc: () => { count++; } };
// main.cjs
const c = require("./counter.cjs");
c.inc();
console.log(c.count); // 0   (copy, not live)
```

**Interop in Node:**

- ESM can `import` CommonJS: `module.exports` becomes the default import; named imports work only when Node can statically detect them.
- CJS cannot `require()` ESM in older Node versions (use `await import()`); recent Node versions add limited `require(esm)` support for modules without top-level `await`.
- `package.json` controls the type:

```json
{
  "type": "module",
  "exports": {
    ".": { "import": "./dist/index.mjs", "require": "./dist/index.cjs" }
  }
}
```

- Libraries often ship a **dual package** (both builds) via the `exports` field.
- Recreate `__dirname` in ESM:

```js
import { fileURLToPath } from "node:url";
import { dirname } from "node:path";
const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
```

---

## 4. JSON: parse and stringify

**JSON** (JavaScript Object Notation) is a text format for data exchange. It looks like JS object literals but is stricter.

JSON rules:

- Keys must be **double-quoted strings**.
- Strings use **double quotes** only.
- Allowed values: object, array, string, number, `true`, `false`, `null`.
- No comments, no trailing commas, no `undefined`, no functions.

```js
const text = '{"name":"Asha","age":30,"skills":["js","css"]}';

const obj = JSON.parse(text);       // string -> value
console.log(obj.name);              // Asha
console.log(obj.skills[1]);         // css

const back = JSON.stringify(obj);   // value -> string
console.log(back);                  // {"name":"Asha","age":30,"skills":["js","css"]}
```

Pretty printing with the third argument:

```js
console.log(JSON.stringify(obj, null, 2));
// {
//   "name": "Asha",
//   "age": 30,
//   "skills": [
//     "js",
//     "css"
//   ]
// }
```

Invalid JSON throws `SyntaxError`. Always guard parsing of untrusted input.

```js
function safeParse(text, fallback = null) {
  try {
    return JSON.parse(text);
  } catch (err) {
    console.log(err.name);   // SyntaxError
    return fallback;
  }
}

console.log(safeParse("{bad json}", {})); // {}   (after logging SyntaxError)
console.log(safeParse('"hi"'));           // hi
```

What `JSON.stringify` does to different values:

| Input | Result |
|-------|--------|
| `undefined`, function, symbol as object property | property **omitted** |
| `undefined`, function, symbol in an array | becomes `null` |
| `NaN`, `Infinity`, `-Infinity` | `null` |
| `Date` | ISO string (via `toJSON`) |
| `Map`, `Set` | `{}` (data lost) |
| `BigInt` | throws `TypeError` |
| circular reference | throws `TypeError` |

```js
console.log(JSON.stringify({ a: undefined, b: () => 1, c: NaN, d: [undefined] }));
// {"c":null,"d":[null]}

console.log(JSON.stringify(new Date(0)));   // "1970-01-01T00:00:00.000Z"
console.log(JSON.stringify(new Map([[1, 2]]))); // {}
```

Quick deep clone (limited): `JSON.parse(JSON.stringify(x))`. Prefer `structuredClone(x)`, which handles `Date`, `Map`, `Set` and cycles.

```js
const o = { when: new Date(0) };
console.log(JSON.parse(JSON.stringify(o)).when); // "1970-01-01T00:00:00.000Z"  (string!)
console.log(structuredClone(o).when instanceof Date); // true
```

- JSON is **not** a strict subset of old JS in edge cases, but since ES2019 U+2028/U+2029 are allowed in strings, so JSON is a subset of modern JS.
- `JSON.parse` creates an own property for key `"__proto__"` (it does not set the prototype), which is safe, but merging such objects with naive code can cause **prototype pollution**. Validate input shapes.
- Large integers lose precision when parsed as numbers:

```js
console.log(JSON.parse("12345678901234567890")); // 12345678901234567000
```

  Send big IDs as strings.
- `JSON.stringify` of a number-like key order: integer-like keys come first in ascending order, then string keys in insertion order.
- `JSON.rawJSON` / `source` text access (newer engines) help with exact big numbers; check support before using.

---

## 5. JSON Reviver, Replacer and toJSON

`JSON.stringify(value, replacer, space)` has an optional **replacer**.

As an **array**, it is a whitelist of keys:

```js
const user = { id: 1, name: "Ravi", password: "secret", role: "admin" };
console.log(JSON.stringify(user, ["id", "name"]));
// {"id":1,"name":"Ravi"}
```

As a **function**, the replacer is called for every key/value pair (first with key `""` for the root). Return the new value, or `undefined` to drop it.

```js
const json = JSON.stringify(user, (key, value) => {
  if (key === "password") return undefined;   // drop
  if (typeof value === "string") return value.toUpperCase();
  return value;                                // keep (also needed for root and nested objects)
});
console.log(json);
// {"id":1,"name":"RAVI","role":"ADMIN"}
```

`JSON.parse(text, reviver)` takes a **reviver** that transforms values on the way in. It is called bottom-up (children first, root last).

```js
const text = '{"title":"Launch","when":"2025-01-15T10:00:00.000Z"}';

const evt = JSON.parse(text, (key, value) => {
  if (key === "when") return new Date(value);
  return value;
});
console.log(evt.when instanceof Date); // true
console.log(evt.when.getUTCFullYear()); // 2025
```

**`toJSON`**: if a value has a `toJSON` method, `stringify` calls it first.

```js
class Money {
  constructor(amount, currency) {
    this.amount = amount;
    this.currency = currency;
  }
  toJSON() {
    return `${this.amount} ${this.currency}`;
  }
}
console.log(JSON.stringify({ price: new Money(10, "USD") }));
// {"price":"10 USD"}
```

**Serializing Map and Set** with a replacer and reviver pair:

```js
function replacer(key, value) {
  if (value instanceof Map) return { __type: "Map", data: [...value] };
  if (value instanceof Set) return { __type: "Set", data: [...value] };
  return value;
}
function reviver(key, value) {
  if (value && value.__type === "Map") return new Map(value.data);
  if (value && value.__type === "Set") return new Set(value.data);
  return value;
}

const state = { tags: new Set(["a", "b"]), scores: new Map([["x", 1]]) };
const text = JSON.stringify(state, replacer);
console.log(text);
// {"tags":{"__type":"Set","data":["a","b"]},"scores":{"__type":"Map","data":[["x",1]]}}

const restored = JSON.parse(text, reviver);
console.log(restored.tags.has("a"));    // true
console.log(restored.scores.get("x"));  // 1
```

**BigInt** needs custom handling:

```js
const text2 = JSON.stringify({ n: 10n }, (k, v) => typeof v === "bigint" ? v.toString() : v);
console.log(text2); // {"n":"10"}
```

**Circular references**: track visited objects with a `WeakSet` in the replacer, or use a library.

```js
function safeStringify(obj) {
  const seen = new WeakSet();
  return JSON.stringify(obj, (k, v) => {
    if (typeof v === "object" && v !== null) {
      if (seen.has(v)) return "[Circular]";
      seen.add(v);
    }
    return v;
  });
}
const a = { name: "a" };
a.self = a;
console.log(safeStringify(a)); // {"name":"a","self":"[Circular]"}
```

(This simple version also flags repeated non-circular references as circular; fine for logging.)

---

## 6. Iteration Protocols

Many things can be looped with `for...of`: arrays, strings, `Map`, `Set`, `arguments`, NodeLists. They are all **iterable**.

```js
for (const ch of "hey") console.log(ch); // h e y
for (const n of [10, 20]) console.log(n); // 10 20
for (const [k, v] of new Map([["a", 1]])) console.log(k, v); // a 1
```

Plain objects are **not** iterable:

```js
// for (const x of { a: 1 }) {}  // TypeError: {(intermediate value)} is not iterable
```

Things that consume iterables: `for...of`, spread `[...x]`, destructuring, `Array.from`, `new Set(x)`, `new Map(x)`, `Promise.all(x)`, `Object.fromEntries(x)`.

There are two protocols.

**Iterable protocol:** an object is iterable if it has a method at `[Symbol.iterator]` that returns an iterator.

**Iterator protocol:** an iterator is an object with a `next()` method returning `{ value, done }`.

```js
const arr = ["a", "b"];
const it = arr[Symbol.iterator]();

console.log(it.next()); // { value: 'a', done: false }
console.log(it.next()); // { value: 'b', done: false }
console.log(it.next()); // { value: undefined, done: true }
console.log(it.next()); // { value: undefined, done: true }  (stays finished)
```

What `for...of` does internally:

```js
// for (const x of iterable) { body }  is roughly:
const iterator = iterable[Symbol.iterator]();
let result = iterator.next();
while (!result.done) {
  const x = result.value;
  // body
  result = iterator.next();
}
```

Built-in iterator helpers on collections:

```js
const m = new Map([["a", 1], ["b", 2]]);
console.log([...m.keys()]);    // [ 'a', 'b' ]
console.log([...m.values()]);  // [ 1, 2 ]
console.log([...m.entries()]); // [ [ 'a', 1 ], [ 'b', 2 ] ]
console.log([..."hi"].length); // 2
```

- An iterator may also implement `return()` (called on early exit such as `break`, `throw` or incomplete destructuring) and `throw()`. Use `return()` to **clean up** resources.
- Iterators produced by built-ins and generators are themselves iterable (they return `this` from `[Symbol.iterator]`), so you can pass an iterator to `for...of`.
- Array destructuring pulls only as many values as it needs:

```js
const [first, second] = (function* () {
  yield 1; yield 2; yield 3;
})();
console.log(first, second); // 1 2
```

- Modern engines provide **iterator helpers** on `Iterator.prototype` (`map`, `filter`, `take`, `drop`, `flatMap`, `reduce`, `toArray`, `some`, `every`, `find`, `forEach`). They are lazy:

```js
function* naturals() { let n = 1; while (true) yield n++; }

const result = naturals()
  .filter(n => n % 2 === 0)
  .map(n => n * n)
  .take(3)
  .toArray();
console.log(result); // [ 4, 16, 36 ]
```

  (Requires a runtime that supports iterator helpers, such as current Chrome and Node 22+. Otherwise write the helpers yourself; see section 9.)

---

## 7. Custom Iterables

Make your own object work in `for...of` by adding `[Symbol.iterator]()` that returns an object with `next()`.

```js
const countdown = {
  from: 3,
  [Symbol.iterator]() {
    let current = this.from;
    return {
      next() {
        return current >= 1
          ? { value: current--, done: false }
          : { value: undefined, done: true };
      },
    };
  },
};

for (const n of countdown) console.log(n); // 3 2 1
console.log([...countdown]);                // [ 3, 2, 1 ]
```

A reusable **Range** class. Each call to `[Symbol.iterator]()` returns a **fresh** iterator, so it can be looped many times.

```js
class Range {
  constructor(start, end, step = 1) {
    this.start = start;
    this.end = end;
    this.step = step;
  }

  [Symbol.iterator]() {
    let value = this.start;
    const { end, step } = this;
    return {
      next: () => {
        if (value > end) return { value: undefined, done: true };
        const current = value;
        value += step;
        return { value: current, done: false };
      },
    };
  }
}

const r = new Range(1, 10, 3);
console.log([...r]);        // [ 1, 4, 7, 10 ]
console.log([...r]);        // [ 1, 4, 7, 10 ]  (re-iterable)
console.log(Math.max(...r)); // 10
```

Writing the same thing with a generator is much shorter:

```js
class Range2 {
  constructor(start, end) { this.start = start; this.end = end; }
  *[Symbol.iterator]() {
    for (let i = this.start; i <= this.end; i++) yield i;
  }
}
console.log([...new Range2(1, 4)]); // [ 1, 2, 3, 4 ]
```

**One-shot iterator vs re-iterable iterable.** If an object returns `this` from `[Symbol.iterator]()`, it is itself an iterator and can be consumed only once.

```js
const once = [1, 2, 3][Symbol.iterator]();
console.log([...once]); // [ 1, 2, 3 ]
console.log([...once]); // []   (exhausted)
```

**Cleanup with `return()`:**

```js
const resource = {
  [Symbol.iterator]() {
    let i = 0;
    return {
      next: () => ({ value: i++, done: i > 5 }),
      return: () => {
        console.log("cleanup");
        return { done: true };
      },
    };
  },
};

for (const n of resource) {
  if (n === 2) break;   // triggers return()
}
// cleanup
```

**Tree traversal** is a classic custom iterable use:

```js
class Tree {
  constructor(value, left = null, right = null) {
    Object.assign(this, { value, left, right });
  }
  *[Symbol.iterator]() {          // in-order
    if (this.left) yield* this.left;
    yield this.value;
    if (this.right) yield* this.right;
  }
}
const t = new Tree(2, new Tree(1), new Tree(3));
console.log([...t]); // [ 1, 2, 3 ]
```

---

## 8. Generators

A **generator function** is declared with `function*`. Calling it does not run the body; it returns a **generator object** (an iterator). Each `next()` runs the body until the next `yield`, then pauses.

```js
function* greet() {
  console.log("start");
  yield "hello";
  console.log("middle");
  yield "world";
  console.log("end");
}

const g = greet();         // nothing printed yet
console.log(g.next());     // start
                           // { value: 'hello', done: false }
console.log(g.next());     // middle
                           // { value: 'world', done: false }
console.log(g.next());     // end
                           // { value: undefined, done: true }
```

Generators work directly with `for...of` and spread:

```js
function* abc() { yield "a"; yield "b"; yield "c"; }
console.log([...abc()]); // [ 'a', 'b', 'c' ]
```

**`return` in a generator** sets the final value with `done: true`. `for...of` and spread ignore it.

```js
function* f() {
  yield 1;
  return 99;
}
const it = f();
console.log(it.next()); // { value: 1, done: false }
console.log(it.next()); // { value: 99, done: true }
console.log([...f()]);  // [ 1 ]
```

**Two-way communication:** `next(arg)` sends a value that becomes the result of the paused `yield` expression. The argument of the very first `next()` is ignored.

```js
function* adder() {
  let total = 0;
  while (true) {
    const n = yield total;   // receives value from next(n)
    if (n === undefined) return total;
    total += n;
  }
}

const a = adder();
a.next();             // start; run to first yield
console.log(a.next(5));  // { value: 5, done: false }
console.log(a.next(10)); // { value: 15, done: false }
console.log(a.next());   // { value: 15, done: true }
```

**Generator methods and syntax:**

```js
const obj = {
  *items() { yield 1; yield 2; },
};
class Bag {
  *[Symbol.iterator]() { yield "x"; }
}
```

Arrow functions cannot be generators.

**`return(value)` and `throw(err)`** let the caller end the generator or inject an exception at the paused `yield`. `finally` blocks run.

```js
function* worker() {
  try {
    yield 1;
    yield 2;
  } catch (e) {
    console.log("caught", e);
    yield "recovered";
  } finally {
    console.log("finally");
  }
}

const w = worker();
console.log(w.next());          // { value: 1, done: false }
console.log(w.throw("boom"));   // caught boom
                                // { value: 'recovered', done: false }
console.log(w.return("bye"));   // finally
                                // { value: 'bye', done: true }
console.log(w.next());          // { value: undefined, done: true }
```

**Generators as state machines / coroutines:** they make a function resumable without callbacks. This is the idea behind early `co`-style async code (and why `async/await` was built on similar machinery).

```js
function* trafficLight() {
  while (true) {
    yield "green";
    yield "yellow";
    yield "red";
  }
}
const light = trafficLight();
console.log(light.next().value); // green
console.log(light.next().value); // yellow
console.log(light.next().value); // red
console.log(light.next().value); // green
```

**Unique ID generator:**

```js
function* idGen(prefix = "id") {
  let n = 1;
  while (true) yield `${prefix}-${n++}`;
}
const ids = idGen("user");
console.log(ids.next().value); // user-1
console.log(ids.next().value); // user-2
```

---

## 9. yield\* and Lazy Sequences

`yield*` **delegates** to another iterable, yielding each of its values.

```js
function* inner() { yield 2; yield 3; }

function* outer() {
  yield 1;
  yield* inner();   // yields 2, 3
  yield 4;
}
console.log([...outer()]); // [ 1, 2, 3, 4 ]
```

It works with any iterable:

```js
function* chars() {
  yield* "hi";
  yield* [1, 2];
}
console.log([...chars()]); // [ 'h', 'i', 1, 2 ]
```

The **value of the `yield*` expression** is the delegate generator's `return` value.

```js
function* child() {
  yield "a";
  return "child-done";
}
function* parent() {
  const r = yield* child();
  console.log("child returned:", r);
  yield "b";
}
console.log([...parent()]);
// child returned: child-done
// [ 'a', 'b' ]
```

**Recursive generators** with `yield*`: flatten nested arrays.

```js
function* flatten(arr) {
  for (const item of arr) {
    if (Array.isArray(item)) yield* flatten(item);
    else yield item;
  }
}
console.log([...flatten([1, [2, [3, [4]], 5]])]); // [ 1, 2, 3, 4, 5 ]
```

**Lazy sequences.** A generator computes values **on demand**, so it can represent infinite sequences and avoid building large intermediate arrays.

```js
function* naturals(start = 1) {
  let n = start;
  while (true) yield n++;
}

function* map(iter, fn) {
  for (const x of iter) yield fn(x);
}
function* filter(iter, pred) {
  for (const x of iter) if (pred(x)) yield x;
}
function* take(iter, n) {
  if (n <= 0) return;
  for (const x of iter) {
    yield x;
    if (--n <= 0) return;   // return triggers cleanup of upstream via for...of
  }
}

const pipeline = take(
  filter(map(naturals(), x => x * x), x => x % 2 === 1),
  4
);
console.log([...pipeline]); // [ 1, 9, 25, 49 ]
```

Nothing is computed until `[...pipeline]` pulls values, and each value flows through the whole chain one at a time.

**Fibonacci:**

```js
function* fib() {
  let [a, b] = [0, 1];
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}
console.log([...take(fib(), 10)]); // [ 0, 1, 1, 2, 3, 5, 8, 13, 21, 34 ]
```

**Chunking and pagination:**

```js
function* chunk(iter, size) {
  let buf = [];
  for (const x of iter) {
    buf.push(x);
    if (buf.length === size) { yield buf; buf = []; }
  }
  if (buf.length) yield buf;
}
console.log([...chunk([1, 2, 3, 4, 5], 2)]); // [ [ 1, 2 ], [ 3, 4 ], [ 5 ] ]
```

Trade-offs: generators are single-pass, slightly slower than plain loops for tiny data, and cannot be indexed. Use them when data is large, infinite, or expensive to compute.

---

## 10. Async Iterators and Async Generators

An **async generator** is declared with `async function*`. It can use both `await` and `yield`. Consume it with `for await...of`.

```js
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

async function* ticker(n) {
  for (let i = 1; i <= n; i++) {
    await sleep(100);
    yield i;
  }
}

(async () => {
  for await (const t of ticker(3)) {
    console.log("tick", t);
  }
})();
// tick 1
// tick 2
// tick 3   (about 100ms apart)
```

The **async iteration protocol**: an object with `[Symbol.asyncIterator]()` returning an object whose `next()` returns a **Promise** of `{ value, done }`.

```js
const stream = {
  async *[Symbol.asyncIterator]() {
    yield "first";
    await sleep(50);
    yield "second";
  },
};

(async () => {
  for await (const chunk of stream) console.log(chunk);
})();
// first
// second
```

`for await...of` also accepts plain iterables, awaiting each value:

```js
(async () => {
  for await (const v of [Promise.resolve(1), 2, Promise.resolve(3)]) {
    console.log(v); // 1 2 3
  }
})();
```

Wrapping paginated APIs:

```js
async function* fetchPages(url) {
  let next = url;
  while (next) {
    const res = await fetch(next);
    const data = await res.json();
    yield data.items;
    next = data.nextPage;          // null ends the loop
  }
}

// for await (const items of fetchPages("/api/users?page=1")) { render(items); }
```

- Reading a `fetch` body as a stream: `response.body` is a `ReadableStream`, which is async-iterable in modern runtimes.

```js
async function readLines(url) {
  const res = await fetch(url);
  const decoder = new TextDecoder();
  let buffer = "";
  for await (const chunk of res.body) {
    buffer += decoder.decode(chunk, { stream: true });
    const lines = buffer.split("\n");
    buffer = lines.pop();          // keep the partial last line
    for (const line of lines) console.log(line);
  }
  if (buffer) console.log(buffer);
}
```

- Node.js streams (`fs.createReadStream`, `readline`) are async iterable.
- **Back-pressure:** `for await` pulls the next value only after the loop body finishes, so a slow consumer naturally slows the producer.
- Errors thrown inside the async generator reject the pending `next()` promise and surface in `for await` as a normal exception; use `try/catch` around the loop.
- Early `break` calls the generator's `return()` so its `finally` block runs, which is the right place to close sockets or file handles.
- Calls to `next()` on an async generator are **queued**, so concurrent calls resolve in order.

```js
async function* withCleanup() {
  try {
    yield 1;
    yield 2;
  } finally {
    console.log("closed");
  }
}
(async () => {
  for await (const x of withCleanup()) {
    console.log(x);   // 1
    break;
  }
})();
// 1
// closed
```

---

## 11. Symbols and Well-Known Symbols

A **Symbol** is a unique, immutable primitive often used as a property key that can never collide with other keys.

```js
const id1 = Symbol("id");
const id2 = Symbol("id");
console.log(id1 === id2);         // false  (always unique)
console.log(id1.toString());      // Symbol(id)
console.log(id1.description);     // id

const user = { name: "Mia", [id1]: 123 };
console.log(user[id1]);           // 123
console.log(Object.keys(user));   // [ 'name' ]   (symbols are skipped)
console.log(JSON.stringify(user)); // {"name":"Mia"}
```

- Symbol-keyed properties are skipped by `for...in`, `Object.keys`, `Object.entries` and `JSON.stringify`. Retrieve them with `Object.getOwnPropertySymbols(obj)` or `Reflect.ownKeys(obj)`.
- **Global registry:** `Symbol.for(key)` returns the same symbol for the same key across realms (iframes, modules). `Symbol.keyFor(sym)` reverses it.

```js
console.log(Symbol.for("app") === Symbol.for("app")); // true
console.log(Symbol.keyFor(Symbol.for("app")));        // app
console.log(Symbol.keyFor(Symbol("local")));          // undefined

console.log(Object.getOwnPropertySymbols(user)); // [ Symbol(id) ]
console.log(Reflect.ownKeys(user));              // [ 'name', Symbol(id) ]
```

Symbols cannot be implicitly converted to strings: `"" + Symbol()` throws `TypeError`. Use `String(sym)` or `.toString()`.

Symbols are not truly private (they can be discovered), but they avoid accidental collisions. For real privacy use `#private` fields.

**Well-known symbols** let you hook into language behaviour.

| Symbol | Customizes |
|--------|-----------|
| `Symbol.iterator` | `for...of`, spread |
| `Symbol.asyncIterator` | `for await...of` |
| `Symbol.toPrimitive` | conversion to primitive (`+obj`, template strings) |
| `Symbol.toStringTag` | `Object.prototype.toString` output |
| `Symbol.hasInstance` | `instanceof` |
| `Symbol.isConcatSpreadable` | behaviour in `Array.prototype.concat` |
| `Symbol.species` | constructor used by derived-collection methods |
| `Symbol.match`, `replace`, `search`, `split` | string method delegation to regex-like objects |
| `Symbol.unscopables` | properties excluded from `with` |

```js
// toPrimitive
const temp = {
  celsius: 25,
  [Symbol.toPrimitive](hint) {
    if (hint === "number") return this.celsius;
    if (hint === "string") return `${this.celsius}°C`;
    return this.celsius;             // "default"
  },
};
console.log(+temp);          // 25
console.log(`${temp}`);      // 25°C
console.log(temp + 5);       // 30

// toStringTag
class Foo { get [Symbol.toStringTag]() { return "Foo"; } }
console.log(String(new Foo()));  // [object Foo]

// hasInstance
class Even {
  static [Symbol.hasInstance](n) { return Number.isInteger(n) && n % 2 === 0; }
}
console.log(4 instanceof Even);  // true
console.log(3 instanceof Even);  // false

// isConcatSpreadable
const fake = { length: 2, 0: "a", 1: "b", [Symbol.isConcatSpreadable]: true };
console.log([1].concat(fake));   // [ 1, 'a', 'b' ]
```

---

## 12. Proxy

A **Proxy** wraps an object and lets you intercept operations such as reading, writing and deleting properties. You provide a **handler** with functions called **traps**.

```js
const target = { name: "Neo", age: 30 };

const proxy = new Proxy(target, {
  get(obj, prop) {
    console.log(`reading ${String(prop)}`);
    return obj[prop];
  },
  set(obj, prop, value) {
    console.log(`writing ${String(prop)} = ${value}`);
    obj[prop] = value;
    return true;      // must return true in strict mode or a TypeError is thrown
  },
});

proxy.name;           // reading name
proxy.age = 31;       // writing age = 31
console.log(target.age); // 31  (the target is modified)
```

Common traps:

| Trap | Intercepts |
|------|-----------|
| `get(target, prop, receiver)` | `obj.prop`, `obj[prop]` |
| `set(target, prop, value, receiver)` | `obj.prop = v` |
| `has(target, prop)` | `prop in obj` |
| `deleteProperty(target, prop)` | `delete obj.prop` |
| `ownKeys(target)` | `Object.keys`, `for...in`, `Reflect.ownKeys` |
| `getOwnPropertyDescriptor` | `Object.getOwnPropertyDescriptor`, `Object.keys` filtering |
| `defineProperty` | `Object.defineProperty` |
| `apply(target, thisArg, args)` | function call |
| `construct(target, args, newTarget)` | `new fn()` |
| `getPrototypeOf`, `setPrototypeOf` | prototype operations |

**Validation:**

```js
const person = new Proxy({}, {
  set(obj, prop, value) {
    if (prop === "age") {
      if (!Number.isInteger(value)) throw new TypeError("age must be an integer");
      if (value < 0) throw new RangeError("age must be >= 0");
    }
    obj[prop] = value;
    return true;
  },
});

person.age = 20;
console.log(person.age); // 20
// person.age = "x";     // TypeError: age must be an integer
```

**Default values and negative array indices:**

```js
const withDefault = new Proxy({}, {
  get: (obj, prop) => (prop in obj ? obj[prop] : 0),
});
withDefault.apples++;
console.log(withDefault.apples); // 1

function negArray(arr) {
  return new Proxy(arr, {
    get(t, p, r) {
      const i = Number(p);
      if (Number.isInteger(i) && i < 0) return t[t.length + i];
      return Reflect.get(t, p, r);
    },
  });
}
const a = negArray([10, 20, 30]);
console.log(a[-1]); // 30
```

**Hiding private-looking keys:**

```js
const hidden = new Proxy({ _secret: 1, shown: 2 }, {
  has: (t, p) => !p.startsWith("_") && p in t,
  ownKeys: (t) => Reflect.ownKeys(t).filter((k) => !String(k).startsWith("_")),
  get: (t, p, r) => (String(p).startsWith("_") ? undefined : Reflect.get(t, p, r)),
});
console.log(Object.keys(hidden)); // [ 'shown' ]
console.log("_secret" in hidden); // false
```

**Reactive state** (the idea behind Vue 3's reactivity):

```js
function reactive(target, onChange) {
  return new Proxy(target, {
    get(t, p, r) {
      const v = Reflect.get(t, p, r);
      return typeof v === "object" && v !== null ? reactive(v, onChange) : v; // deep
    },
    set(t, p, value, r) {
      const old = t[p];
      const ok = Reflect.set(t, p, value, r);
      if (old !== value) onChange(p, value, old);
      return ok;
    },
  });
}

const state = reactive({ user: { name: "A" }, count: 0 }, (k, v, o) =>
  console.log(`${String(k)}: ${o} -> ${v}`)
);
state.count++;          // count: 0 -> 1
state.user.name = "B";  // name: A -> B
```

**Function proxies** (`apply`) for logging, memoization, or timing:

```js
const slowSquare = (n) => n * n;
const cache = new Map();
const memo = new Proxy(slowSquare, {
  apply(fn, thisArg, args) {
    const key = args[0];
    if (cache.has(key)) return cache.get(key);
    const result = Reflect.apply(fn, thisArg, args);
    cache.set(key, result);
    return result;
  },
});
console.log(memo(9)); // 81
console.log(memo(9)); // 81 (from cache)
```

**Invariants and pitfalls:**

- A proxy must respect target invariants (for example it cannot report a non-configurable, non-writable property as having a different value). Violations throw `TypeError`.
- `Proxy.revocable(target, handler)` returns `{ proxy, revoke }`; after `revoke()`, any operation throws.
- Proxies are slower than plain objects. Avoid them in hot loops.
- Proxies do not forward **internal slots**: `new Proxy(new Map(), {}).get("x")` throws `TypeError: Method Map.prototype.get called on incompatible receiver`. Bind methods to the target in a `get` trap.
- Private `#fields` also fail through a proxy for the same reason.
- `proxy === target` is `false`, and identity matters for `WeakMap` keys and equality checks.
- Cannot be polyfilled fully in old browsers.

---

## 13. Reflect

`Reflect` is a built-in object whose static methods mirror the Proxy traps. It provides the **default behaviour** as clean functions.

```js
const obj = { a: 1 };

console.log(Reflect.has(obj, "a"));          // true  (same as "a" in obj)
console.log(Reflect.get(obj, "a"));          // 1
console.log(Reflect.set(obj, "b", 2));       // true  (returns success boolean)
console.log(Reflect.ownKeys(obj));           // [ 'a', 'b' ]
console.log(Reflect.deleteProperty(obj, "a")); // true
console.log(obj);                            // { b: 2 }
```

Why use `Reflect` instead of the old operators?

- Methods **return booleans** instead of throwing (`Reflect.defineProperty`, `Reflect.set`), which is easier for trap implementations.
- Functional form of operators (`in`, `delete`, `new`) is easier to pass around.
- Correct handling of `receiver`, which matters with getters and inheritance.

```js
class Point {
  constructor(x, y) { this.x = x; this.y = y; }
}
const p = Reflect.construct(Point, [1, 2]);
console.log(p); // Point { x: 1, y: 2 }

console.log(Reflect.apply(Math.max, null, [3, 9, 4])); // 9
console.log(Reflect.getPrototypeOf(p) === Point.prototype); // true
console.log(Reflect.defineProperty(p, "z", { value: 3 }));  // true
```

**Always forward with Reflect and pass the receiver** in proxy traps so getters see the correct `this`:

```js
const base = {
  _v: 5,
  get double() { return this._v * 2; },
};

const logged = new Proxy(base, {
  get(target, prop, receiver) {
    console.log("get", String(prop));
    return Reflect.get(target, prop, receiver);   // receiver = the proxy
  },
});

console.log(logged.double);
// get double
// get _v          (the getter's `this` is the proxy, so the access is also traced)
// 10
```

With `target[prop]` instead, the getter would run with `this = target` and `_v` would not be logged.

A full "observable with logging" pattern:

```js
const traced = (obj) =>
  new Proxy(obj, {
    get: (t, p, r) => (console.log("GET", String(p)), Reflect.get(t, p, r)),
    set: (t, p, v, r) => (console.log("SET", String(p), v), Reflect.set(t, p, v, r)),
    deleteProperty: (t, p) => (console.log("DEL", String(p)), Reflect.deleteProperty(t, p)),
    has: (t, p) => (console.log("HAS", String(p)), Reflect.has(t, p)),
  });

const t = traced({ n: 1 });
t.n;            // GET n
t.n = 2;        // SET n 2
"n" in t;       // HAS n
delete t.n;     // DEL n
```

---

## Quick Cheat Sheet

| Topic | Remember |
|-------|----------|
| Named export | `export const x`, import with `{ x }` |
| Default export | one per file, `import anything from "./f.js"` |
| Namespace import | `import * as ns from "./f.js"` |
| Dynamic import | `const m = await import("./f.js")`, default at `m.default` |
| Modules in HTML | `<script type="module">`, always strict, deferred |
| Live bindings | ESM imports are read-only live views; CJS exports are copies |
| `__dirname` in ESM | derive from `import.meta.url` |
| JSON keys/strings | double quotes only, no comments, no trailing commas |
| `JSON.stringify` drops | `undefined`, functions, symbols (in objects); `NaN` becomes `null` |
| Pretty JSON | `JSON.stringify(v, null, 2)` |
| Replacer | array whitelist or `(key, value) => ...` |
| Reviver | `JSON.parse(text, (key, value) => ...)`, bottom-up |
| Deep clone | `structuredClone(x)` |
| Iterable | has `[Symbol.iterator]()` returning an iterator |
| Iterator | has `next()` returning `{ value, done }` |
| Generator | `function*`, `yield`, pauses and resumes, returns iterator |
| `yield*` | delegate to another iterable; evaluates to its return value |
| Async generator | `async function*` consumed with `for await...of` |
| Symbol | unique primitive; `Symbol.for` shares globally |
| Well-known | `iterator`, `asyncIterator`, `toPrimitive`, `toStringTag`, `hasInstance` |
| Proxy | `new Proxy(target, { get, set, has, deleteProperty, apply, ... })` |
| Reflect | default behaviour for traps; use with `receiver` |

```js
// Mini template: lazy pipeline over any iterable
const pipe = (iter, ...fns) => fns.reduce((it, fn) => fn(it), iter);
```

---

## Practice Questions

**1. Why does `import { x } from "./a"` often fail in the browser, and what is the fix?**

<details><summary>Answer</summary>

Browsers do not guess file extensions. You must write the full specifier, `"./a.js"`. Node's native ESM has the same rule (CommonJS `require` is more lenient).
</details>

**2. What does this print, and why?**

```js
// counter.js
export let n = 0;
export const inc = () => { n++; };
// main.js
import { n, inc } from "./counter.js";
inc();
console.log(n);
```

<details><summary>Answer</summary>

`1`. ES module imports are live bindings to the original variable, so changes made inside the exporting module are visible. In CommonJS the same pattern would print `0` if the number was copied into the exports object.
</details>

**3. How do you load a module only when a button is clicked?**

<details><summary>Answer</summary>

Use dynamic import, which returns a promise:

```js
btn.addEventListener("click", async () => {
  const { render } = await import("./chart.js");
  render();
});
```
</details>

**4. What is the output?**

```js
console.log(JSON.stringify({ a: undefined, b: [undefined, () => 1], c: NaN, d: new Date(0) }));
```

<details><summary>Answer</summary>

`{"b":[null,null],"c":null,"d":"1970-01-01T00:00:00.000Z"}`

`a` is omitted; `undefined` and functions inside arrays become `null`; `NaN` becomes `null`; `Date` uses `toJSON`.
</details>

**5. Write a reviver that turns every ISO date string value into a `Date`.**

<details><summary>Answer</summary>

```js
const iso = /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d+)?Z$/;
const data = JSON.parse(text, (k, v) =>
  typeof v === "string" && iso.test(v) ? new Date(v) : v
);
```
</details>

**6. What are the two protocols behind `for...of`? Make a plain object `{ from: 1, to: 3 }` iterable.**

<details><summary>Answer</summary>

Iterable (`[Symbol.iterator]()` returns an iterator) and iterator (`next()` returns `{ value, done }`).

```js
const range = {
  from: 1, to: 3,
  *[Symbol.iterator]() { for (let i = this.from; i <= this.to; i++) yield i; },
};
console.log([...range]); // [ 1, 2, 3 ]
```
</details>

**7. What does this print?**

```js
function* g() {
  const x = yield 1;
  console.log("got", x);
  const y = yield x * 2;
  return y;
}
const it = g();
console.log(it.next("ignored"));
console.log(it.next(10));
console.log(it.next(7));
```

<details><summary>Answer</summary>

```
{ value: 1, done: false }
got 10
{ value: 20, done: false }
{ value: 7, done: true }
```
The argument to the first `next()` is ignored.
</details>

**8. Explain the difference between `yield` and `yield*`, and what `yield*` evaluates to.**

<details><summary>Answer</summary>

`yield v` emits a single value. `yield* iterable` emits every value of the iterable in turn. The `yield*` expression itself evaluates to the **return value** of the delegated generator (or `undefined` for ordinary iterables).
</details>

**9. Why does a `Proxy` around a `Map` fail on `proxy.get("k")`, and how do you fix it?**

<details><summary>Answer</summary>

`Map` methods require the real `Map` as `this` (internal slots). The call runs with `this` = proxy and throws. Fix by binding functions to the target in the `get` trap:

```js
const p = new Proxy(new Map(), {
  get(t, prop) {
    const v = Reflect.get(t, prop, t);
    return typeof v === "function" ? v.bind(t) : v;
  },
});
```
</details>

**10. Which well-known symbol makes `4 instanceof Even` work for a class `Even`, and which controls what `${obj}` produces?**

<details><summary>Answer</summary>

`Symbol.hasInstance` (a static method on the class) controls `instanceof`. `Symbol.toPrimitive` (with hint `"string"`) controls template-literal conversion; `toString()` is the fallback when `toPrimitive` is absent.
</details>
