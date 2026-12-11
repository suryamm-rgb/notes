# JavaScript Loops & Iteration
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [The `for` Statement](#1-the-for-statement)
2. [The `do...while` Statement](#2-the-dowhile-statement)
3. [The `while` Statement](#3-the-while-statement)
4. [Labeled Statements](#4-labeled-statements)
5. [The `break` Statement](#5-the-break-statement)
6. [The `continue` Statement](#6-the-continue-statement)
7. [The `for...in` Statement](#7-the-forin-statement)
8. [The `for...of` Statement](#8-the-forof-statement)
9. [Closures in Loops (`var` vs `let`)](#9-closures-in-loops-var-vs-let)
10. [The Iteration Protocols](#10-the-iteration-protocols)
11. [`for await...of` (Async Iteration)](#11-for-awaitof-async-iteration)
12. [Array Methods vs. Loops](#12-array-methods-vs-loops)
13. [Quick Cheat Sheet](#quick-cheat-sheet)
14. [Practice Questions](#practice-questions)

---

## 1. The `for` Statement

Loops repeat an action a given number of times (possibly zero). JavaScript offers: `for`, `do...while`, `while`, labeled statements, `break`, `continue`, `for...in` and `for...of`.

The `for` loop repeats until a condition is `false`:

```js
for (initialization; condition; afterthought)
  statement
```

**Execution order:**
1. `initialization` runs **once** (can declare variables).
2. `condition` is checked. If `true`, run the loop; if omitted, it is treated as `true`.
3. `statement` executes (use `{ }` for multiple statements).
4. `afterthought` runs.
5. Back to step 2.

```js
for (let i = 0; i < 3; i++) {
  console.log(i);
}
// 0
// 1
// 2
```

```js
function countSelected(selectObject) {
  let numberSelected = 0;
  for (let i = 0; i < selectObject.options.length; i++) {
    if (selectObject.options[i].selected) numberSelected++;
  }
  return numberSelected;
}
```

- All three parts are optional: `for (;;) { ... }` is an infinite loop (exit with `break` or `return`).
- Multiple variables with the comma operator; counting down; custom steps:

```js
for (let i = 0, j = 10; i < j; i += 3, j -= 3) {
  console.log(i, j);
}
// 0 10
// 3 7

for (let i = 3; i > 0; i--) console.log(i); // 3 2 1
```

- Declare the counter with `let` so it is scoped to the loop; `var` leaks it into the surrounding function.

```js
for (var v = 0; v < 2; v++) {}
console.log(v); // 2

for (let l = 0; l < 2; l++) {}
// console.log(l); // ReferenceError: l is not defined
```

- With `let`, each iteration gets its **own copy** of the loop variable (see section 9).
- `for (const i = 0; i < 3; i++)` throws `TypeError: Assignment to constant variable.` on the first `i++`. `const` works in `for...of` / `for...in` because each iteration creates a new binding.
- Caching `arr.length` is not needed in modern engines; correctness matters more than micro-optimisation. When you **remove** items while looping forward you skip elements; loop backwards instead:

```js
const nums = [1, 2, 3, 4, 5, 6];
for (let i = nums.length - 1; i >= 0; i--) {
  if (nums[i] % 2 === 0) nums.splice(i, 1);
}
console.log(nums); // [ 1, 3, 5 ]
```

---

## 2. The `do...while` Statement

Runs the statement **at least once**, then repeats while the condition is `true` (the condition is checked **after** each pass).

```js
do
  statement
while (condition);
```

```js
let i = 0;
do {
  i += 1;
  console.log(i);
} while (i < 5);
// 1
// 2
// 3
// 4
// 5
```

The difference from `while` shows up when the condition is false from the start:

```js
let n = 10;
do {
  console.log("do-while runs once, n =", n); // do-while runs once, n = 10
} while (n < 5);

while (n < 5) {
  console.log("never runs");
}
```

Useful for "ask, then validate" patterns (prompt the user at least once, retry on invalid input).

- The trailing semicolon after `while (condition)` is optional because ASI inserts it; keep it for clarity.
- `continue` inside `do...while` jumps to the **condition check** (not to the top of the body), which matters when the counter is updated in the body:

```js
let k = 0;
do {
  k++;
  if (k === 2) continue; // goes to "k < 4" check
  console.log(k);
} while (k < 4);
// 1
// 3
// 4
```

---

## 3. The `while` Statement

Checks the condition **before** each execution.

```js
while (condition)
  statement
```

```js
let n = 0, x = 0;
while (n < 3) {
  n++;
  x += n;
}
console.log(n, x); // 3 6
// n=1,x=1 -> n=2,x=3 -> n=3,x=6 -> loop stops
```

> **Warning - infinite loops:** always ensure the condition can become `false`.

```js
while (true) {
  console.log("Hello, world!"); // never stops
}
```

`while (true)` with an explicit `break` is a common, readable pattern when the exit point is in the middle of the body:

```js
let attempts = 0;
while (true) {
  attempts++;
  if (attempts >= 3) break;
}
console.log(attempts); // 3
```

Typical uses: reading until a sentinel, retries, processing a queue:

```js
const queue = ["a", "b", "c"];
while (queue.length > 0) {
  console.log(queue.shift());
}
// a
// b
// c
```

- Assignment in the condition is legal and sometimes idiomatic (wrap in parentheses):

```js
const re = /\d+/g;
let match;
while ((match = re.exec("a1b22c333")) !== null) {
  console.log(match[0], match.index);
}
// 1 1
// 22 3
// 333 6
```

- A synchronous infinite loop **freezes the whole thread** (the page, or the Node process) because JavaScript is single-threaded; timers and events cannot run. Use `setTimeout` / `requestAnimationFrame` / `await` to yield for long-running work.

---

## 4. Labeled Statements

A label gives a statement an identifier that `break` and `continue` can refer to.

```js
label:
  statement
```

- `label` must be a valid identifier (not a reserved word).
- Labels are mostly used on **loops** to control nested loops.

```js
outer: for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    if (j === 1) continue outer;   // jump to next i
    console.log(i, j);
  }
}
// 0 0
// 1 0
// 2 0
```

- Labels live in their own namespace (they do not clash with variable names) and are scoped to the labeled statement.
- `break label` also works on a **non-loop block**, giving a structured "early exit":

```js
found: {
  console.log("before");  // before
  if (true) break found;
  console.log("skipped");
}
console.log("after");     // after
```

- `continue label` is only valid when the label is on a **loop**.
- Many style guides discourage labels; a helper function with `return` is often clearer.

---

## 5. The `break` Statement

Terminates a loop, `switch`, or labeled statement.

```js
break;        // terminates the innermost loop / switch
break label;  // terminates the specified labeled statement
```

```js
// Find index of theValue
const a = [4, 8, 15, 16];
const theValue = 15;
let found = -1;
for (let i = 0; i < a.length; i++) {
  if (a[i] === theValue) {
    found = i;
    break;
  }
}
console.log(found); // 2
```

### Breaking to a label

```js
let x = 0, z = 0;
labelCancelLoops: while (true) {
  x += 1;
  z = 1;
  while (true) {
    z += 1;
    if (z === 10 && x === 10) break labelCancelLoops;
    else if (z === 10) break;
  }
}
console.log(x, z); // 10 10
```

The plain `break` leaves only the inner loop (when `z === 10` and `x !== 10`); `break labelCancelLoops` leaves both.

- `break` cannot cross a **function boundary**. Inside `forEach` / `map` callbacks it is a `SyntaxError`; use `for...of`, or `some()` / `every()` / `find()` which can stop early:

```js
const items = [1, 2, 3, 4];
items.some((n) => {
  console.log(n);
  return n === 2;   // returning true stops the iteration
});
// 1
// 2
```

- Breaking out of a `for...of` calls the iterator's `return()` method so resources are released (see section 10).

---

## 6. The `continue` Statement

Skips to the **next iteration** of a loop instead of ending it entirely.

- In a `while` loop it jumps back to the **condition check**.
- In a `for` loop it jumps to the **afterthought** (increment) expression.

```js
continue;        // applies to the innermost loop
continue label;  // applies to the labeled loop
```

```js
let i = 0, n = 0;
while (i < 5) {
  i++;
  if (i === 3) continue; // skip when i is 3
  n += i;
  console.log(n);
}
// 1
// 3
// 7
// 12
```

### Labeled `continue`

`continue` inside `checkJ` only restarts the **inner** loop, not the outer `checkIandJ`:

```js
let a = 0, j = 10;
checkIandJ: while (a < 4) {
  a += 1;
  checkJ: while (j > 4) {
    j -= 1;
    if (j % 2 === 0) continue; // restarts checkJ
    console.log(j, "is odd.");
  }
}
// 9 is odd.
// 7 is odd.
// 5 is odd.
```

(To jump to the next iteration of the outer loop you would write `continue checkIandJ;`.)

- Danger in a `while` loop: if the counter update comes **after** `continue`, you get an infinite loop.

```js
let c = 0;
while (c < 3) {
  if (c === 1) { c++; continue; } // update BEFORE continue
  console.log(c);
  c++;
}
// 0
// 2
```

- In a `for` loop this is safe, because the afterthought still runs after `continue`.

---

## 7. The `for...in` Statement

Iterates a variable over all **enumerable property names (keys, as strings)** of an object.

```js
for (variable in object)
  statement
```

```js
function dumpProps(obj, objName) {
  let result = "";
  for (const i in obj) {
    result += `${objName}.${i} = ${obj[i]}\n`;
  }
  return result;
}
console.log(dumpProps({ a: 1, b: 2 }, "car"));
// car.a = 1
// car.b = 2
```

### Why not for arrays?

> **Caution with arrays:** `for...in` also returns **user-defined properties**, not just numeric indexes, and the keys are **strings**. Prefer a traditional `for` loop or `for...of` for arrays.

```js
const arr = [3, 5, 7];
arr.foo = "hello";
for (const i in arr) console.log(i, typeof i);
// 0 string
// 1 string
// 2 string
// foo string
```

- `for...in` also visits **inherited** enumerable properties (from the prototype chain). Filter with `Object.hasOwn` (ES2022; older: `hasOwnProperty`):

```js
const parent = { inherited: true };
const child = Object.create(parent);
child.own = 1;

for (const k in child) console.log("all:", k);
// all: own
// all: inherited

for (const k in child) {
  if (Object.hasOwn(child, k)) console.log("own only:", k);
}
// own only: own
```

- Order: integer-like keys ascending, then string keys in insertion order. Symbols are never visited.
- Usually better: `Object.keys(obj)`, `Object.values(obj)` or `Object.entries(obj)` (own enumerable properties only) combined with `for...of`.
- Do not add or delete properties of the object while iterating with `for...in`; behaviour for added properties is unspecified.

---

## 8. The `for...of` Statement

Iterates over the **values** of an **iterable** (`Array`, `String`, `Map`, `Set`, `arguments`, `NodeList`, generators, ...).

```js
for (variable of iterable)
  statement
```

**`for...of` vs `for...in`:**

```js
const arr = [3, 5, 7];
arr.foo = "hello";

for (const i in arr) console.log(i);
// "0" "1" "2" "foo"   <- property names, includes custom props

for (const i of arr) console.log(i);
// 3 5 7               <- values only
```

Combine with **destructuring**, e.g. iterating `Object.entries()`:

```js
const obj = { foo: 1, bar: 2 };
for (const [key, val] of Object.entries(obj)) {
  console.log(key, val);
}
// foo 1
// bar 2
```

Other iterables:

```js
for (const ch of "hi") console.log(ch);            // h  i

const map = new Map([["a", 1], ["b", 2]]);
for (const [k, v] of map) console.log(k, v);       // a 1  /  b 2

const set = new Set([1, 1, 2]);
for (const v of set) console.log(v);               // 1  2

for (const [i, v] of ["x", "y"].entries()) console.log(i, v); // 0 x  /  1 y
```

A plain object is **not** iterable:

```js
const plain = { a: 1 };
// for (const v of plain) {}   // TypeError: plain is not iterable
```

- Strings are iterated by **code point**, not UTF-16 unit, so emoji work:

```js
for (const ch of "a😀") console.log(ch);
// a
// 😀
```

- `for...of` supports `break`, `continue`, `return` and `await` inside (unlike `forEach`).
- Use `const` for the loop variable when you do not re-assign it; `let` if you do. You can also assign to an existing target: `for (x of arr)` or `for ([a, b] of pairs)`.
- Modifying an array during `for...of` is allowed but the iterator follows the live length, so pushing while iterating can loop forever:

```js
const q = [1];
for (const v of q) {
  if (v < 3) q.push(v + 1);
  console.log(v);
}
// 1
// 2
// 3
```

---

## 9. Closures in Loops (`var` vs `let`)

`var` has **one** variable for the whole loop; callbacks that run later all see its final value.

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// 3
// 3
// 3
```

`let` creates a **new binding per iteration**, so each callback keeps its own value.

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// 0
// 1
// 2
```

Pre-ES2015 fix (still seen in old code): wrap the body in an IIFE.

```js
for (var j = 0; j < 3; j++) {
  ((n) => setTimeout(() => console.log(n), 0))(j);
}
// 0
// 1
// 2
```

- How it works: for a `let` loop, the engine copies the current value into a fresh scope at the start of each iteration, **then** runs the afterthought on the new copy. The closure captures that iteration's copy, so incrementing later does not affect it.
- This applies to `for (let ...)`, `for (const x of ...)` and `for (const k in ...)`. A binding declared **outside** the loop is still shared:

```js
let shared = 0;
const fns = [];
for (let i = 0; i < 3; i++) {
  shared = i;
  fns.push(() => [i, shared]);
}
console.log(fns.map((f) => f())); // [ [ 0, 2 ], [ 1, 2 ], [ 2, 2 ] ]
```

---

## 10. The Iteration Protocols

An **iterable** is any object `for...of`, spread (`[...x]`), destructuring and `Array.from` can walk through. Built-ins (Array, String, Map, Set, ...) are already iterable.

```js
const [first, ...rest] = new Set([10, 20, 30]);
console.log(first, rest);        // 10 [ 20, 30 ]
console.log([..."abc"]);         // [ 'a', 'b', 'c' ]
console.log(Array.from(new Map([["a", 1]]))); // [ [ 'a', 1 ] ]
```

### Make your own iterable

Protocol:

- **Iterable**: has a method `[Symbol.iterator]()` returning an iterator.
- **Iterator**: has `next()` returning `{ value, done }`.

```js
const range = {
  from: 1,
  to: 3,
  [Symbol.iterator]() {
    let current = this.from;
    const last = this.to;
    return {
      next() {
        return current <= last
          ? { value: current++, done: false }
          : { value: undefined, done: true };
      },
    };
  },
};

console.log([...range]);          // [ 1, 2, 3 ]
for (const n of range) console.log(n); // 1 2 3
```

A **generator** writes the same thing far more simply:

```js
const range2 = {
  from: 1,
  to: 3,
  *[Symbol.iterator]() {
    for (let i = this.from; i <= this.to; i++) yield i;
  },
};
console.log([...range2]);         // [ 1, 2, 3 ]
```

- Iterators are **lazy**; generators can model infinite sequences safely with `break`:

```js
function* naturals() {
  let n = 1;
  while (true) yield n++;
}
for (const n of naturals()) {
  if (n > 3) break;
  console.log(n);
}
// 1
// 2
// 3
```

- **Early exit calls `return()`**: when a loop ends with `break`, `return` or an exception, the engine calls the iterator's optional `return()` method for cleanup (closing files, releasing locks):

```js
const tracked = {
  [Symbol.iterator]() {
    let i = 0;
    return {
      next: () => ({ value: i++, done: false }),
      return() {
        console.log("cleanup");
        return { done: true };
      },
    };
  },
};
for (const v of tracked) {
  if (v === 1) break;
}
// cleanup
```

- Built-in iterators (`arr.values()`, `map.entries()`, generator objects) are themselves iterable. Newer **iterator helpers** (`.map()`, `.filter()`, `.take()`, `.toArray()` directly on iterators) are available in recent engines: `naturals().take(3).toArray()` gives `[1, 2, 3]`.

---

## 11. `for await...of` (Async Iteration)

`for await...of` loops over **async iterables** (streams of values that arrive over time) and also over arrays of promises. It waits for each value before running the body, and can only be used inside an `async` function or at the top level of a module.

```js
async function* ticker() {
  yield "a";
  yield "b";
}

async function main() {
  for await (const v of ticker()) {
    console.log(v);
  }
}
main();
// a
// b
```

With an array of promises it awaits them in order:

```js
const delay = (ms, v) => new Promise((res) => setTimeout(() => res(v), ms));

async function run() {
  for await (const v of [delay(30, "slow"), delay(10, "fast")]) {
    console.log(v);
  }
}
run();
// slow
// fast     (order follows the array, not completion time)
```

Real-world uses: reading a `fetch` response body stream, Node.js readable streams and `readline`, paginated APIs.

```js
async function* pages() {
  for (let page = 1; page <= 2; page++) {
    yield [`item-${page}a`, `item-${page}b`]; // imagine fetch() here
  }
}
(async () => {
  for await (const items of pages()) console.log(items);
})();
// [ 'item-1a', 'item-1b' ]
// [ 'item-2a', 'item-2b' ]
```

- An object is **async iterable** if it has `[Symbol.asyncIterator]()` returning an object whose `next()` returns a **promise** of `{ value, done }`.
- Errors: a rejected promise or a thrown error inside the async generator surfaces as an exception in the loop and can be caught with `try/catch` around the loop.
- Sequential vs. parallel: `for await` / `await` inside a loop runs steps **one after another**. For independent work, start them together:

```js
// sequential: total time = sum of delays
for (const ms of [20, 20]) await delay(ms);          // (inside an async function / module)

// parallel: total time = max delay
const results = await Promise.all([20, 20].map((ms) => delay(ms, ms)));
console.log(results); // [ 20, 20 ]
```

- Top-level `for await` works in ES modules. See [10-javascript-asynchronous.md](./10-javascript-asynchronous.md) for more.

---

## 12. Array Methods vs. Loops

Many loops are clearer as **array methods** that say *what* you want:

| Task | Loop | Method |
|---|---|---|
| Do something for each item | `for...of` | `forEach` |
| Transform each item | `for` + `push` | `map` |
| Keep some items | `for` + `if` + `push` | `filter` |
| Combine into one value | `for` + accumulator | `reduce` |
| Is there a match? | `for` + `break` | `some` / `every` / `find` |

```js
const nums = [1, 2, 3, 4];
console.log(nums.map((n) => n * 2));              // [ 2, 4, 6, 8 ]
console.log(nums.filter((n) => n % 2 === 0));     // [ 2, 4 ]
console.log(nums.reduce((sum, n) => sum + n, 0)); // 10
console.log(nums.find((n) => n > 2));             // 3
console.log(nums.some((n) => n > 3));             // true
console.log(nums.every((n) => n > 3));            // false
```

### When a loop is better

| Need | Use |
|---|---|
| `break` / `continue` / `return` from the enclosing function | `for` / `for...of` |
| `await` each step in order | `for...of` with `await` |
| Iterate non-arrays (Map, Set, generators, strings) | `for...of` |
| Chain transformations declaratively | `map` / `filter` / `reduce` |

`forEach` cannot be stopped and **does not wait** for `async` callbacks:

```js
const wait = (ms) => new Promise((r) => setTimeout(r, ms));

[1, 2].forEach(async (n) => {
  await wait(10);
  console.log("forEach item", n);
});
console.log("after forEach");
// after forEach          (printed first: forEach did not wait)
// forEach item 1
// forEach item 2
```

- Array methods skip **holes** in sparse arrays; `for...of` visits them as `undefined`:

```js
const sparse = [1, , 3];
sparse.forEach((v) => console.log("forEach", v)); // forEach 1 / forEach 3
for (const v of sparse) console.log("for-of", v); // for-of 1 / for-of undefined / for-of 3
```

- Performance: classic `for` loops are marginally fastest in micro-benchmarks, but readability usually wins; profile before optimising. Chaining `filter().map()` creates intermediate arrays; for huge data use a single `reduce`, a loop, or lazy iterator helpers.
- Newer non-mutating methods: `toSorted`, `toReversed`, `with`, `findLast`, `Object.groupBy`.

```js
console.log([3, 1, 2].toSorted()); // [ 1, 2, 3 ]
console.log(Object.groupBy([1, 2, 3, 4], (n) => (n % 2 ? "odd" : "even")));
// [Object: null prototype] { odd: [ 1, 3 ], even: [ 2, 4 ] }
```

---

## Quick Cheat Sheet

| Statement | Checks condition | Iterates over | Notes |
|---|---|---|---|
| `for` | Before each pass | Counter-based | Classic C-style loop |
| `do...while` | After each pass | - | Always runs at least once |
| `while` | Before each pass | - | Watch for infinite loops |
| `for...in` | - | Property **names** (strings, incl. inherited) | Avoid for arrays; filter with `Object.hasOwn` |
| `for...of` | - | **Values** of any iterable | Supports `break`, `await` |
| `for await...of` | - | Values of async iterables | Needs `async` context / module |
| `break` | - | - | Exits loop / switch (optionally by label) |
| `continue` | - | - | Skips to next iteration (optionally by label) |
| Label | - | - | `name:` before a statement; `break name` / `continue name` |

Remember:
- Use `let` / `const` in loop heads, not `var` (fresh binding per iteration fixes closure bugs).
- `for...of` = values, `for...in` = keys.
- Iterable = has `[Symbol.iterator]()`; iterator = has `next()` returning `{ value, done }`.
- `forEach` cannot `break` and does not await; use `for...of` for that.

---

## Practice Questions

**1.** What does this print?

```js
for (let i = 0; i < 3; i++) {
  if (i === 1) continue;
  console.log(i);
}
```

<details><summary>Answer</summary>

`0` and `2`. When `i === 1`, `continue` skips the rest of the body, then the afterthought `i++` still runs.
</details>

**2.** Difference between `while` and `do...while`?

<details><summary>Answer</summary>

`while` checks the condition before each pass (may run zero times); `do...while` checks after each pass (always runs at least once).
</details>

**3.** What is the output, and why?

```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0);
```

<details><summary>Answer</summary>

`3 3 3`. `var` gives one shared variable, and the callbacks run after the loop finished (when `i` is 3). With `let` the output would be `0 1 2`.
</details>

**4.** What does this print?

```js
const arr = ["a", "b"];
arr.extra = "x";
for (const k in arr) console.log(k);
for (const v of arr) console.log(v);
```

<details><summary>Answer</summary>

First loop: `0`, `1`, `extra` (keys as strings, including the custom property). Second loop: `a`, `b`.
</details>

**5.** Why does this throw, and how do you fix it?

```js
const user = { name: "Ann", age: 30 };
for (const v of user) console.log(v);
```

<details><summary>Answer</summary>

`TypeError: user is not iterable`: plain objects have no `[Symbol.iterator]`. Use `Object.values(user)`, `Object.keys(user)` or `Object.entries(user)`.
</details>

**6.** How many times does the inner statement run and what is `count`?

```js
let count = 0;
outer: for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    if (j === 2) continue outer;
    count++;
  }
}
console.log(count);
```

<details><summary>Answer</summary>

`6`. For each of the 3 values of `i`, `j` runs `0` and `1` (increments `count`), then `continue outer` at `j === 2`.
</details>

**7.** Make this object iterable so `[...countdown]` gives `[3, 2, 1]`.

```js
const countdown = { from: 3 };
```

<details><summary>Answer</summary>

```js
const countdown = {
  from: 3,
  *[Symbol.iterator]() {
    for (let i = this.from; i >= 1; i--) yield i;
  },
};
console.log([...countdown]); // [ 3, 2, 1 ]
```
</details>

**8.** Why is `break` invalid here, and what can you use instead?

```js
[1, 2, 3].forEach((n) => {
  if (n === 2) break;
});
```

<details><summary>Answer</summary>

`break` cannot cross a function boundary (SyntaxError: Illegal break statement). Use a `for...of` loop with `break`, or `some()` / `every()` / `find()` which stop early.
</details>

**9.** What is the order of output?

```js
async function* gen() { yield 1; yield 2; }
(async () => {
  for await (const v of gen()) console.log(v);
  console.log("done");
})();
console.log("start");
```

<details><summary>Answer</summary>

`start`, `1`, `2`, `done`. The async IIFE runs synchronously until its first `await`, so `start` prints before the loop values arrive.
</details>

**10.** What is printed?

```js
let n = 10;
do { console.log("run", n); } while (n < 5);
```

<details><summary>Answer</summary>

`run 10` once. The body executes before the condition is checked, and the condition is then false.
</details>
