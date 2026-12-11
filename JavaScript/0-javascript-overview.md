# JavaScript Overview, Standards & Learning Roadmap
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [What is JavaScript?](#1-what-is-javascript)
2. [Where JavaScript Runs](#2-where-javascript-runs)
3. [Dynamic Capabilities](#3-dynamic-capabilities)
4. [Standards: ECMAScript, TC39 and Versions](#4-standards-ecmascript-tc39-and-versions)
5. [JavaScript vs. Java](#5-javascript-vs-java)
6. [Your First Script & Tooling](#6-your-first-script--tooling)
7. [Documentation Areas & Reference Categories](#7-documentation-areas--reference-categories)
8. [Learning Roadmap (Files in This Folder)](#8-learning-roadmap-files-in-this-folder)
9. [Quick Cheat Sheet](#quick-cheat-sheet)
10. [Practice Questions](#practice-questions)

---

## 1. What is JavaScript?

JavaScript (JS) is a **lightweight, interpreted / JIT-compiled** programming language with **first-class functions**. It is best known as the scripting language of web pages: HTML gives a page its structure, CSS styles it, and JavaScript makes it **interactive**.

Key properties:

- **Prototype-based** – objects inherit directly from other objects.
- **Garbage-collected** – you do not free memory by hand.
- **Dynamic** – variables have no fixed type; types are checked at run time.
- **Multi-paradigm** – supports **imperative, functional and object-oriented** styles.
- **Single-threaded** with an event loop (long tasks block; asynchronous APIs avoid blocking).

```js
const name = "World";
console.log(`Hello, ${name}!`); // Hello, World!
```

- "Interpreted" is a simplification. Modern engines (V8, SpiderMonkey, JavaScriptCore) parse the source, run it in a fast bytecode interpreter, then **JIT-compile hot code** to machine code. You never run a separate compile step yourself.
- "First-class functions" means a function is a value: it can be stored in a variable, passed as an argument, and returned from another function.

```js
const double = (n) => n * 2;
const apply = (fn, value) => fn(value);
console.log(apply(double, 21)); // 42
```

- Execution model: one **call stack**, plus a task queue (macrotasks) and a **microtask queue** (promise callbacks). The event loop runs the stack to empty, drains microtasks, then takes the next macrotask. This is why `Promise.then` callbacks run before `setTimeout(..., 0)` callbacks.

```js
setTimeout(() => console.log("timeout"), 0);
Promise.resolve().then(() => console.log("microtask"));
console.log("sync");
// sync
// microtask
// timeout
```

- True parallelism is available through **Web Workers / worker threads**, which have separate heaps and communicate by message passing.

---

## 2. Where JavaScript Runs

JavaScript started in the browser but now runs almost everywhere:

| Environment | Typical use |
|---|---|
| Browsers (Chrome, Firefox, Safari) | Web page scripting, DOM, Web APIs |
| **Node.js** (also Deno, Bun) | Servers, CLIs, build tools |
| **Apache CouchDB** | Database views / map-reduce functions |
| **Adobe Acrobat** | PDF form scripting |
| Embedded / desktop / mobile runtimes | Electron, React Native, etc. |

The **language** (ECMAScript) is the same everywhere; the **host environment** adds its own APIs.

| Part | Examples | Available in |
|---|---|---|
| Core language | `Array`, `Map`, `Promise`, `JSON`, `Math` | Everywhere |
| Browser APIs | `document`, `window`, `fetch`, `localStorage` | Browsers |
| Node APIs | `fs`, `path`, `process` | Node.js |

`fetch`, `URL`, `setTimeout` and `console` exist in both browsers and modern Node, but they are **host APIs, not part of ECMA-262**.

- The global object differs by host (`window`, `self`, `global`). Use **`globalThis`** for portable code.
- Module systems differ: browsers use ES modules (`<script type="module">`); Node supports both ES modules and legacy CommonJS (`require`).

```js
console.log(typeof globalThis); // "object"
```

---

## 3. Dynamic Capabilities

JavaScript is very flexible at run time. It can:

- **Construct objects at runtime** (add or remove properties any time)
- Accept **variable parameter lists** (rest parameters, `arguments`)
- Treat **functions as variables**
- **Create scripts dynamically** (`eval`, `new Function`)
- **Introspect objects** (`for...in`, `Object.keys`, `Object.entries`)
- **Recover function source** through `toString()`

```js
const obj = {};
obj.language = "JavaScript";          // runtime property creation
console.log(Object.keys(obj));        // [ 'language' ]

function sum(...nums) {               // variable parameter list
  return nums.reduce((a, b) => a + b, 0);
}
console.log(sum(1, 2, 3, 4));         // 10

function hello() { return "hi"; }
console.log(hello.toString());        // function hello() { return "hi"; }
```

- `eval("1 + 2")` evaluates a string as code and returns `3`. **Avoid `eval`**: it is a security risk (code injection), prevents engine optimisations and is forbidden by strict Content Security Policies.
- Prefer safer tools: `JSON.parse` for data, bracket access `obj[key]` for dynamic property names, `Function` constructor only when truly needed.

```js
console.log(eval("1 + 2"));            // 3
console.log(new Function("a", "b", "return a * b")(3, 4)); // 12
```

- **Metaprogramming**: `Proxy` and `Reflect` intercept property access; `Symbol.iterator` and other well-known symbols customise language behaviour.
- `Function.prototype.toString()` returns the exact source text for user-defined functions, and a `[native code]` placeholder for built-ins.

```js
console.log(Math.max.toString()); // function max() { [native code] }

const logged = new Proxy({ a: 1 }, {
  get(target, key) {
    console.log("read", key);
    return target[key];
  },
});
logged.a; // read a
```

---

## 4. Standards: ECMAScript, TC39 and Versions

| Standard | What it defines |
|---|---|
| **ECMA-262** | The ECMAScript Language Specification (the language itself) |
| **ECMA-402** | The ECMAScript Internationalization API (`Intl`) |

"JavaScript" is the most popular implementation of **ECMAScript**.

Since **ES2015 (ES6)** a new edition ships **every year**. Notable additions:

| Edition | Highlights |
|---|---|
| ES2015 | `let` / `const`, arrow functions, classes, template literals, destructuring, modules, `Promise`, `Map` / `Set`, `Symbol`, generators |
| ES2016–2017 | `**`, `Array.prototype.includes`, `async` / `await`, `Object.entries` |
| ES2018–2019 | Object rest/spread, `Promise.finally`, async iteration, `flat` / `flatMap`, optional catch binding |
| ES2020 | `BigInt`, `?.`, `??`, `globalThis`, `Promise.allSettled`, dynamic `import()` |
| ES2021–2022 | `??=` / `\|\|=` / `&&=`, numeric separators, `replaceAll`, class fields, `#private`, top-level `await`, `Array.prototype.at`, `Object.hasOwn`, `Error` `cause` |
| ES2023–2024 | `toSorted` / `toReversed` / `with`, `findLast`, `Object.groupBy`, `Promise.withResolvers` |

- Language evolution is driven by **TC39**. A proposal moves through stages: **0 (idea) → 1 → 2 → 2.7 → 3 (candidate) → 4 (finished, included in the next edition)**.
- New features are often documented and shipped in browsers while at **Stage 3 to Stage 4**, i.e. before the official spec text is published, so check compatibility tables (MDN, caniuse) before relying on them.
- Newer features such as `using` / `await using` (explicit resource management) arrive in engines gradually; verify your target runtime.
- Use **Babel / TypeScript / bundlers** to transpile when you must support old runtimes.

---

## 5. JavaScript vs. Java

- **They are not related** despite the name. JavaScript is **not** "interpreted Java".
- "Java" and "JavaScript" are both trademarks of **Oracle** in the US and other countries.
- Different syntax, semantics and use cases.

| Aspect | JavaScript | Java |
|---|---|---|
| Typing | Dynamic, weak | Static, strong |
| Inheritance | Prototype-based (classes are syntax sugar) | Class-based |
| Execution | Engine JIT, usually shipped as source | Compiled to bytecode, runs on JVM |
| Concurrency | Event loop + async | Threads |
| Main habitat | Browser, Node.js | Backend, Android, enterprise |

Syntax was borrowed from C-family languages (including Java) for familiarity, but the **object model comes from Self** and **functions/closures from Scheme**. That is why code that looks like Java often behaves very differently (e.g. `this`, equality, scoping).

---

## 6. Your First Script & Tooling

In a browser:

```html
<script>
  console.log("Hello from the browser"); // Hello from the browser
</script>
```

In Node.js, save `hello.js` and run `node hello.js`:

```js
console.log("Hello from Node"); // Hello from Node
```

You can also type code into the **browser DevTools console** or the Node REPL (`node`).

- Use `<script src="app.js" defer></script>` so the script runs after the HTML is parsed.
- Use `<script type="module">` to enable `import` / `export`; module scripts are deferred by default and always in strict mode.
- Enable **strict mode** with `"use strict";` at the top of a script or function (modules and classes are strict automatically).

- A **hashbang** line (`#!/usr/bin/env node`) at the top of a file lets Unix run it as an executable script.
- Typical toolchain: package manager (npm / pnpm), linter (ESLint), formatter (Prettier), test runner (Vitest / Jest / `node --test`), bundler (Vite / esbuild), optional TypeScript.

---

## 7. Documentation Areas & Reference Categories

Two main documentation areas:

1. **JavaScript Guide** – detailed guide for people with prior programming experience.
2. **JavaScript Reference** – the full language reference (look things up here).

Reference categories:

| Category | Examples |
|---|---|
| Standard objects | `Array`, `Boolean`, `Error`, `Function`, `JSON`, `Math`, `Number`, `Object`, `RegExp`, `String`, `Map`, `Set`, `WeakMap`, `WeakSet` |
| Expressions & operators | `instanceof`, `typeof`, `new`, `this`, operator precedence |
| Statements & declarations | `do-while`, `for-in`, `for-of`, `try-catch`, `let`, `var`, `const`, `if-else`, `switch` |
| Functions | Working with JS functions |
| Classes | Object-oriented programming in JS |

Specialised topics worth reading once you are comfortable:

- **Equality comparisons** – `===` (strict), `==` (loose), `Object.is()`
- **Enumerability & ownership of properties** – how property-visiting methods behave
- **Closures** – a function combined with its lexical environment
- **Inheritance & the prototype chain**
- **Memory management** – life cycle and garbage collection

---

## 8. Learning Roadmap (Files in This Folder)

Start here and go in order. Each file builds on the previous one.

| # | File | What you learn |
|---|---|---|
| 0 | `0-javascript-overview.md` (this file) | What JS is, standards, roadmap |
| 1 | [Grammar and Types](./1-javascript-grammar-and-types.md) | Syntax, `var`/`let`/`const`, data types, literals |
| 2 | [Control Flow and Error Handling](./2-javascript-control-flow-and-error-handling.md) | `if`, `switch`, `try...catch`, `throw` |
| 3 | [Loops and Iteration](./3-javascript-loops-and-iteration.md) | `for`, `while`, `for...of`, `for...in`, labels |
| 4 | [Expressions and Operators](./4-javascript-expressions-and-operators.md) | Operators, precedence, coercion in expressions |
| 5 | [Functions](./5-javascript-functions.md) | Declarations, arrows, closures, `this` |

| # | File | What you learn |
|---|---|---|
| 6 | [Numbers, Strings, Dates, RegExp](./6-javascript-numbers-strings-dates-regexp.md) | Built-in value types and text processing |
| 7 | [Arrays and Collections](./7-javascript-arrays-and-collections.md) | Arrays, `Map`, `Set`, typed arrays |
| 8 | [Objects and Classes](./8-javascript-objects-and-classes.md) | Object model, classes, private fields |
| 9 | [Prototypes and Inheritance](./9-javascript-prototypes-and-inheritance.md) | Prototype chain, `Object.create`, `extends` |
| 10 | [Asynchronous JavaScript](./10-javascript-asynchronous.md) | Callbacks, promises, `async` / `await`, event loop |

| # | File | What you learn |
|---|---|---|
| 11 | [Modules, JSON, Iterators, Generators](./11-javascript-modules-json-iterators-generators.md) | ES modules, serialisation, iteration protocols |
| 12 | [DOM and Web APIs](./12-javascript-dom-and-web-apis.md) | Working with the page, events, `fetch`, storage |
| 13 | [Memory Management and Performance](./13-javascript-memory-management-and-performance.md) | GC, leaks, profiling, optimisation |

**Suggested study loop:** read a file, type every example yourself in the console, then answer its Practice Questions without looking.

---

## Quick Cheat Sheet

| Topic | Remember |
|---|---|
| What it is | Dynamic, prototype-based, garbage-collected, multi-paradigm, event-loop based |
| Runs in | Browsers, Node.js, Deno, Bun, CouchDB, Acrobat, ... |
| Spec | **ECMA-262** (language), **ECMA-402** (`Intl`) |
| Release cycle | One ECMAScript edition per year since ES2015 |
| Proposals | TC39 stages 0 → 4; Stage 4 = ships in the next edition |
| Java? | Unrelated language; both names are Oracle trademarks |
| Portable global | `globalThis` |
| Avoid | `eval`, accidental globals, relying on Stage < 3 features |
| Prefer | `const` / `let`, strict equality `===`, modules |

---

## Practice Questions

**1.** Is JavaScript related to Java?

<details><summary>Answer</summary>

No. They are different languages with different syntax, semantics and use cases. The name was a marketing decision, and both are Oracle trademarks.
</details>

**2.** Which documents define the language and the internationalization API?

<details><summary>Answer</summary>

ECMA-262 (ECMAScript Language Specification) and ECMA-402 (ECMAScript Internationalization API).
</details>

**3.** What is the output order?

```js
setTimeout(() => console.log("A"), 0);
Promise.resolve().then(() => console.log("B"));
console.log("C");
```

<details><summary>Answer</summary>

`C`, `B`, `A`. Synchronous code runs first, then microtasks (promise callbacks), then macrotasks (timers).
</details>

**4.** Name three environments other than the browser that run JavaScript.

<details><summary>Answer</summary>

Node.js (also Deno, Bun), Apache CouchDB and Adobe Acrobat.
</details>

**5.** What does "first-class functions" mean?

<details><summary>Answer</summary>

Functions are values: they can be assigned to variables, passed as arguments, returned from functions and stored in data structures.
</details>

**6.** Why should you avoid `eval`?

<details><summary>Answer</summary>

It executes arbitrary strings as code (injection risk), blocks engine optimisations and is blocked by strict Content Security Policies. Use `JSON.parse`, bracket notation or proper functions instead.
</details>

**7.** What does reaching TC39 Stage 4 mean?

<details><summary>Answer</summary>

The proposal is finished and has at least two compatible implementations; it will be included in the next yearly ECMAScript edition.
</details>

**8.** What is the portable way to reach the global object in any environment?

<details><summary>Answer</summary>

`globalThis` (instead of `window`, `self` or `global`).
</details>

**9.** What is the output?

```js
function hello() { return "hi"; }
console.log(typeof hello.toString());
```

<details><summary>Answer</summary>

`"string"`. `toString()` returns the function's source text as a string.
</details>

**10.** Which two things make `fetch` and `document` different from `Array` and `Promise`?

<details><summary>Answer</summary>

`fetch` and `document` are **host APIs** supplied by the environment (browser, Node, ...) and are not part of ECMA-262. `Array` and `Promise` are core language features available in every compliant engine.
</details>
