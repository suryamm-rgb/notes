# JavaScript Arrays & Collections
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Array Creation and Access](#1-array-creation-and-access)
2. [Mutating Arrays](#2-mutating-arrays)
3. [Iteration Methods](#3-iteration-methods)
4. [Searching and Testing: find, some, every, includes](#4-searching-and-testing-find-some-every-includes)
5. [flat and flatMap](#5-flat-and-flatmap)
6. [Sorting and Its Pitfalls](#6-sorting-and-its-pitfalls)
7. [at, toSorted, toReversed, toSpliced and with](#7-at-tosorted-toreversed-tospliced-and-with)
8. [Copying: Shallow vs Deep and structuredClone](#8-copying-shallow-vs-deep-and-structuredclone)
9. [Array-likes and Iterables](#9-array-likes-and-iterables)
10. [Typed Arrays](#10-typed-arrays)
11. [Map](#11-map)
12. [Set](#12-set)
13. [WeakMap and WeakSet](#13-weakmap-and-weakset)
14. [WeakRef and FinalizationRegistry](#14-weakref-and-finalizationregistry)
15. [Choosing a Data Structure](#15-choosing-a-data-structure)
16. [Complexity Table](#16-complexity-table)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. Array Creation and Access

An **array** is an ordered list of values. Elements can be of any type and are accessed by a zero-based index.

```js
const fruits = ["apple", "banana", "cherry"];

console.log(fruits[0]);          // "apple"
console.log(fruits[2]);          // "cherry"
console.log(fruits[5]);          // undefined   (out of range, no error)
console.log(fruits.length);      // 3
console.log(fruits[fruits.length - 1]);  // "cherry"
console.log(Array.isArray(fruits));      // true
console.log(typeof fruits);              // "object"   (so use Array.isArray)
```

Arrays can mix types and nest:

```js
const mixed = [1, "two", true, null, { a: 1 }, [3, 4]];
console.log(mixed[5][1]);        // 4
const matrix = [[1, 2], [3, 4]];
console.log(matrix[1][0]);       // 3
```

### Creating arrays

```js
console.log([]);                         // []
console.log(new Array(3));               // [ <3 empty items> ]   (sparse!)
console.log(new Array(3).fill(0));       // [ 0, 0, 0 ]
console.log(Array.of(3));                // [ 3 ]    (new Array(3) would make 3 empty slots)
console.log(Array.from("abc"));          // [ 'a', 'b', 'c' ]
console.log(Array.from({ length: 3 }, (_, i) => i * 2));   // [ 0, 2, 4 ]
console.log([...Array(3).keys()]);       // [ 0, 1, 2 ]
console.log(Array.from(new Set([1, 1, 2])));   // [ 1, 2 ]
console.log("a,b,c".split(","));         // [ 'a', 'b', 'c' ]
```

**Pitfall: `fill` with an object shares one reference.**

```js
const bad = new Array(3).fill([]);
bad[0].push("x");
console.log(bad);       // [ [ 'x' ], [ 'x' ], [ 'x' ] ]   (all the same array!)

const good = Array.from({ length: 3 }, () => []);
good[0].push("x");
console.log(good);      // [ [ 'x' ], [], [] ]
```

Destructuring and spread:

```js
const [first, second = "none", ...rest] = [10, undefined, 30, 40];
console.log(first, second, rest);     // 10 "none" [ 30, 40 ]

let x = 1, y = 2;
[x, y] = [y, x];
console.log(x, y);                    // 2 1

console.log([...[1, 2], ...[3]]);     // [ 1, 2, 3 ]
```

### Length, holes and array internals

`length` is writable and is always (highest index + 1).

```js
const arr = [1, 2, 3, 4, 5];
arr.length = 2;                  // truncates
console.log(arr);                // [ 1, 2 ]
arr.length = 0;                  // fastest way to empty an array in place
console.log(arr);                // []

const sparse = [1, , 3];         // a hole at index 1
console.log(sparse);             // [ 1, <1 empty item>, 3 ]
console.log(1 in sparse);        // false
sparse[6] = 7;
console.log(sparse.length);      // 7
```

Holes behave inconsistently:

```js
const h = [1, , 3];
h.forEach(v => console.log(v));          // 1, 3                (hole skipped)
console.log(h.map(v => v * 2));          // [ 2, <1 empty item>, 6 ]  (hole preserved)
console.log([...h]);                     // [ 1, undefined, 3 ]  (iteration yields undefined)
console.log(Object.keys(h));             // [ '0', '2' ]
console.log(h.includes(undefined));      // true
console.log(h.indexOf(undefined));       // -1
```

Avoid holes: they can make V8 fall back to slower "holey" element kinds and confuse methods. Use `Array.from({ length: n })` or `fill`.

Arrays are objects with special `length` behaviour; extra properties are allowed but ignored by array methods:

```js
const a = [1, 2];
a.label = "demo";
console.log(a.length);        // 2
console.log(Object.keys(a));  // [ '0', '1', 'label' ]
```

---

## 2. Mutating Arrays

| Method | Effect | Returns |
|--------|--------|---------|
| `push(...items)` | add to end | new length |
| `pop()` | remove last | the removed item |
| `unshift(...items)` | add to start | new length |
| `shift()` | remove first | the removed item |
| `splice(start, deleteCount, ...items)` | remove/insert anywhere | array of removed items |
| `reverse()` | reverse in place | the same array |
| `sort()` | sort in place | the same array |
| `fill(v, start, end)` | overwrite range | the same array |
| `copyWithin(t, s, e)` | copy part onto itself | the same array |

```js
const a = [1, 2, 3];
console.log(a.push(4, 5));    // 5      (new length)
console.log(a);               // [ 1, 2, 3, 4, 5 ]
console.log(a.pop());         // 5
console.log(a.shift());       // 1
console.log(a.unshift(0));    // 4
console.log(a);               // [ 0, 2, 3, 4 ]
```

### Splice

`splice` is the Swiss army knife: it can remove, insert, and replace.

```js
const arr = [1, 2, 3, 4, 5];

console.log(arr.splice(1, 2));            // [ 2, 3 ]        (removed)
console.log(arr);                         // [ 1, 4, 5 ]

arr.splice(1, 0, "x", "y");               // insert at 1, delete nothing
console.log(arr);                         // [ 1, 'x', 'y', 4, 5 ]

arr.splice(2, 1, "Z");                    // replace one element
console.log(arr);                         // [ 1, 'x', 'Z', 4, 5 ]

arr.splice(-2);                           // remove the last two
console.log(arr);                         // [ 1, 'x', 'Z' ]
```

Non-mutating counterparts you should know:

```js
const base = [1, 2, 3, 4, 5];
console.log(base.slice(1, 3));            // [ 2, 3 ]   (end index exclusive)
console.log(base.slice(-2));              // [ 4, 5 ]
console.log(base.concat([6], 7));         // [ 1, 2, 3, 4, 5, 6, 7 ]
console.log([...base, 6]);                // [ 1, 2, 3, 4, 5, 6 ]
console.log(base.join("-"));              // "1-2-3-4-5"
console.log(base);                        // [ 1, 2, 3, 4, 5 ]  (unchanged)
```

**Removing items while iterating** is a common bug because indexes shift.

```js
const nums = [1, 2, 3, 4, 5, 6];

// BUG: skips elements
for (let i = 0; i < nums.length; i++) {
  if (nums[i] % 2 === 0) nums.splice(i, 1);
}
console.log(nums);   // [ 1, 3, 5 ] here, but fails for adjacent matches like [2, 4, 6]

// Better: go backwards, or build a new array
const evens = [2, 4, 6, 7];
for (let i = evens.length - 1; i >= 0; i--) {
  if (evens[i] % 2 === 0) evens.splice(i, 1);
}
console.log(evens);                       // [ 7 ]

const kept = [2, 4, 6, 7].filter(n => n % 2 !== 0);   // usually the cleanest
console.log(kept);                        // [ 7 ]
```

**Performance.** `push`/`pop` are amortized O(1). `shift`/`unshift`/`splice` near the front are O(n) because every element must move (engines optimize some cases, but do not rely on it). For queues with many items use a head index, a linked structure, or a deque.

```js
// Simple queue with a head pointer (O(1) dequeue)
class Queue {
  #items = [];
  #head = 0;
  enqueue(v) { this.#items.push(v); }
  dequeue() {
    if (this.#head >= this.#items.length) return undefined;
    const v = this.#items[this.#head++];
    if (this.#head > 1000 && this.#head * 2 > this.#items.length) {   // compact occasionally
      this.#items = this.#items.slice(this.#head);
      this.#head = 0;
    }
    return v;
  }
  get size() { return this.#items.length - this.#head; }
}
const q = new Queue();
q.enqueue(1); q.enqueue(2);
console.log(q.dequeue(), q.size);   // 1 1
```

Other points:

- `const arr = []` prevents reassigning `arr` but **not** mutating it. Use `Object.freeze(arr)` for shallow immutability (writes then silently fail, or throw in strict mode).
- Pushing very large numbers of arguments with `arr.push(...huge)` can exceed the engine's argument limit; use a loop or `concat`.

---

## 3. Iteration Methods

| Goal | Tool |
|------|------|
| Do something for each item | `for...of`, `forEach` |
| Transform each item | `map` |
| Keep some items | `filter` |
| Boil down to one value | `reduce` |

```js
const nums = [1, 2, 3, 4, 5];

for (const n of nums) console.log(n);           // 1 2 3 4 5
nums.forEach((n, i) => console.log(i, n));      // 0 1 / 1 2 / ...

console.log(nums.map(n => n * 10));             // [ 10, 20, 30, 40, 50 ]
console.log(nums.filter(n => n % 2 === 1));     // [ 1, 3, 5 ]
console.log(nums.reduce((sum, n) => sum + n, 0)); // 15
```

Callbacks receive `(element, index, array)`.

### Map, filter, reduce in depth

```js
const users = [
  { name: "Asha", age: 31, role: "dev" },
  { name: "Ben",  age: 17, role: "intern" },
  { name: "Chen", age: 45, role: "dev" },
];

// Chain: adults -> names
console.log(users.filter(u => u.age >= 18).map(u => u.name));   // [ 'Asha', 'Chen' ]

// reduce to an object (group counts)
const counts = users.reduce((acc, u) => {
  acc[u.role] = (acc[u.role] ?? 0) + 1;
  return acc;
}, {});
console.log(counts);     // { dev: 2, intern: 1 }

// reduce to the max
const oldest = users.reduce((a, b) => (a.age >= b.age ? a : b));
console.log(oldest.name);   // "Chen"
```

`reduce` details:

```js
// Always provide the initial value; without it an empty array throws
try {
  [].reduce((a, b) => a + b);
} catch (e) {
  console.log(e.message);       // "Reduce of empty array with no initial value"
}
console.log([].reduce((a, b) => a + b, 0));      // 0

console.log([1, 2, 3].reduceRight((acc, n) => acc + n, ""));   // "321"
```

`forEach` vs `for...of`:

- `forEach` cannot be stopped with `break`/`return` (return only exits the callback) and does **not** wait for `await`.
- `for...of` supports `break`, `continue`, `return` and `await`.

```js
const sleep = ms => new Promise(r => setTimeout(r, ms));

async function runSequential(items) {
  for (const item of items) {
    await sleep(10);
    console.log("done", item);
  }
}

async function runParallel(items) {
  await Promise.all(items.map(async item => {
    await sleep(10);
    console.log("done", item);
  }));
}
// forEach(async ...) would fire all callbacks and NOT wait for them - a classic bug.
```

```js
// map with index/array arguments and thisArg
console.log(["a", "b"].map((v, i, arr) => `${i}/${arr.length}:${v}`));   // [ '0/2:a', '1/2:b' ]

// Pass a function reference carefully (see parseInt trap)
console.log(["1", "2", "3"].map(Number));       // [ 1, 2, 3 ]
console.log(["1", "2", "3"].map(parseInt));     // [ 1, NaN, NaN ]

// filter(Boolean) removes all falsy values (including 0 and "")
console.log([0, 1, "", "a", null, undefined, NaN, false].filter(Boolean));   // [ 1, 'a' ]

// Iterating keys/values/entries
for (const [i, v] of ["x", "y"].entries()) console.log(i, v);   // 0 x / 1 y
console.log([...["x", "y"].keys()]);            // [ 0, 1 ]

// The array is "live": elements appended during forEach are NOT visited,
// but changes to not-yet-visited elements ARE seen.
const live = [1, 2, 3];
live.forEach((v, i) => { if (i === 0) live[2] = 99; console.log(v); });   // 1 2 99
```

Composition tips:

- `map().filter()` creates intermediate arrays. For huge data use a single `reduce`, a `for...of` loop, or iterator helpers (`Iterator.prototype.map/filter/take`, available in newer engines):

```js
const firstTwoEvenSquares = [1, 2, 3, 4, 5, 6]
  .values()
  .filter(n => n % 2 === 0)
  .map(n => n * n)
  .take(2)
  .toArray();
console.log(firstTwoEvenSquares);   // [ 4, 16 ]
```

- Group by (ES2024):

```js
const grouped = Object.groupBy(users, u => u.role);
console.log(grouped);   // [Object: null prototype] { dev: [ {...}, {...} ], intern: [ {...} ] }

const byRole = Map.groupBy(users, u => u.role);
console.log(byRole.get("dev").length);   // 2
```

---

## 4. Searching and Testing: find, some, every, includes

```js
const nums = [5, 12, 8, 130, 44];

console.log(nums.includes(8));           // true
console.log(nums.indexOf(8));            // 2
console.log(nums.indexOf(999));          // -1
console.log(nums.find(n => n > 10));     // 12          (first match, or undefined)
console.log(nums.findIndex(n => n > 10)); // 1          (or -1)
console.log(nums.some(n => n > 100));    // true        (at least one)
console.log(nums.every(n => n > 0));     // true        (all)
```

| Method | Returns | When nothing matches |
|--------|---------|----------------------|
| `find(fn)` | first matching element | `undefined` |
| `findIndex(fn)` | index | `-1` |
| `findLast(fn)` | last matching element (ES2023) | `undefined` |
| `findLastIndex(fn)` | index of last match (ES2023) | `-1` |
| `filter(fn)` | array of all matches | `[]` |
| `some(fn)` | boolean | `false` |
| `every(fn)` | boolean | `true` for an empty array |

```js
const items = [{ id: 1, ok: true }, { id: 2, ok: false }, { id: 3, ok: true }];

console.log(items.find(i => i.id === 2));        // { id: 2, ok: false }
console.log(items.findLast(i => i.ok));          // { id: 3, ok: true }
console.log(items.findLastIndex(i => i.ok));     // 2

console.log([].every(x => false));               // true  (vacuous truth)
console.log([].some(x => true));                 // false
```

`some` and `every` **short-circuit**: they stop as soon as the answer is known.

```js
[1, 2, 3, 4].some(n => { console.log("check", n); return n === 2; });
// check 1
// check 2
```

`includes` vs `indexOf` use different equality rules:

```js
console.log([NaN].includes(NaN));     // true   (SameValueZero)
console.log([NaN].indexOf(NaN));      // -1     (strict equality)
console.log([0].includes(-0));        // true
console.log([{ a: 1 }].includes({ a: 1 }));   // false  (objects compare by reference)
```

Searching sorted data faster with binary search (O(log n)):

```js
function binarySearch(sorted, target) {
  let lo = 0, hi = sorted.length - 1;
  while (lo <= hi) {
    const mid = (lo + hi) >>> 1;
    if (sorted[mid] === target) return mid;
    if (sorted[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;
}
console.log(binarySearch([1, 3, 5, 7, 9, 11], 7));    // 3
console.log(binarySearch([1, 3, 5, 7, 9, 11], 4));    // -1
```

For repeated lookups by key, convert once to a `Map` or `Set` instead of calling `find`/`includes` in a loop (that would be O(n*m)):

```js
const allowed = new Set(["admin", "editor"]);
const requests = ["admin", "guest", "editor"];
console.log(requests.filter(r => allowed.has(r)));    // [ 'admin', 'editor' ]
```

---

## 5. flat and flatMap

`flat` flattens nested arrays by one level by default.

```js
console.log([1, [2, 3], [4, [5]]].flat());         // [ 1, 2, 3, 4, [ 5 ] ]
console.log([1, [2, 3], [4, [5]]].flat(2));        // [ 1, 2, 3, 4, 5 ]
console.log([1, [2, [3, [4]]]].flat(Infinity));    // [ 1, 2, 3, 4 ]
console.log([1, , 3].flat());                      // [ 1, 3 ]   (holes are removed)
```

`flatMap(fn)` is `map(fn).flat(1)` in a single pass. It is perfect for **one-to-many** transformations and for filtering + mapping at once.

```js
const sentences = ["hello world", "foo bar baz"];
console.log(sentences.map(s => s.split(" ")));       // [ [ 'hello', 'world' ], [ 'foo', 'bar', 'baz' ] ]
console.log(sentences.flatMap(s => s.split(" ")));   // [ 'hello', 'world', 'foo', 'bar', 'baz' ]

// map + filter in one go: return [] to drop, [x] to keep
const parsed = ["1", "x", "3"].flatMap(s => {
  const n = Number(s);
  return Number.isNaN(n) ? [] : [n];
});
console.log(parsed);   // [ 1, 3 ]

// duplicate items
console.log([1, 2].flatMap(n => [n, n * 10]));       // [ 1, 10, 2, 20 ]
```

- `flatMap` only flattens **one** level; deeper nesting needs `.map(...).flat(n)`.
- Strings are **not** flattened (they are not arrays).
- Cartesian product and combinations are natural uses:

```js
const colors = ["red", "blue"];
const sizes = ["S", "M"];
const variants = colors.flatMap(c => sizes.map(s => `${c}-${s}`));
console.log(variants);    // [ 'red-S', 'red-M', 'blue-S', 'blue-M' ]

console.log(["ab", ["cd"]].flat());     // [ 'ab', 'cd' ]   (the string "ab" stays whole)

// Recursive flatten (what flat(Infinity) does) for reference
const deepFlat = a => a.reduce((acc, v) => Array.isArray(v) ? acc.concat(deepFlat(v)) : acc.concat(v), []);
console.log(deepFlat([1, [2, [3, [4]]]]));   // [ 1, 2, 3, 4 ]
```

- `flat(Infinity)` recurses and can overflow the stack on pathologically deep input; an explicit stack loop is safer for untrusted data.

---

## 6. Sorting and Its Pitfalls

`sort()` sorts **in place** and returns the same array.

```js
const words = ["pear", "apple", "fig"];
words.sort();
console.log(words);        // [ 'apple', 'fig', 'pear' ]
```

### The default is string order!

Without a comparator, elements are converted to **strings** and compared by UTF-16 code units.

```js
console.log([10, 9, 1, 2].sort());          // [ 1, 10, 2, 9 ]   (!!)
console.log([10, 9, 1, 2].sort((a, b) => a - b));   // [ 1, 2, 9, 10 ]
console.log([10, 9, 1, 2].sort((a, b) => b - a));   // [ 10, 9, 2, 1 ]
```

Comparator contract: return a **negative** number if `a` goes first, **positive** if `b` goes first, `0` if equal.

```js
// WRONG: boolean comparator (returns true/false = 1/0, never negative)
console.log([3, 1, 2].sort((a, b) => a > b));   // unreliable: may stay [ 3, 1, 2 ] depending on the engine
// RIGHT:
console.log([3, 1, 2].sort((a, b) => a - b));   // [ 1, 2, 3 ]
```

Sorting objects and multiple keys:

```js
const people = [
  { name: "Ben", age: 30 },
  { name: "Asha", age: 30 },
  { name: "Chen", age: 25 },
];

people.sort((a, b) => a.age - b.age || a.name.localeCompare(b.name));
console.log(people.map(p => p.name));    // [ 'Chen', 'Asha', 'Ben' ]
```

Text: use `localeCompare` (or `Intl.Collator`) rather than `<`:

```js
console.log(["é", "e", "z", "a"].sort());                         // [ 'a', 'e', 'z', 'é' ]
console.log(["é", "e", "z", "a"].sort((a, b) => a.localeCompare(b)));   // [ 'a', 'e', 'é', 'z' ]
console.log(["item10", "item2"].sort(new Intl.Collator(undefined, { numeric: true }).compare));
// [ 'item2', 'item10' ]
```

Rules and gotchas:

- Since ES2019 `sort` is **stable**: items that compare equal keep their original relative order (so multi-pass sorting works: sort by secondary key first, then primary).
- `undefined` values are always moved to the end without calling the comparator; holes are removed to the end.
- Mutates the original array. To keep the original use `toSorted` (next section) or `[...arr].sort()`.
- A comparator that is inconsistent (for example `() => Math.random() - 0.5`) gives implementation-defined, biased results. For a real shuffle use Fisher-Yates:

```js
function shuffle(array) {
  const a = [...array];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}
console.log(shuffle([1, 2, 3, 4]));   // e.g. [ 3, 1, 4, 2 ]
```

- `a - b` can misbehave with `Infinity` / `NaN` or overflow when values are mixed (`Infinity - Infinity` is `NaN`). Use explicit comparisons for such data:

```js
const cmp = (a, b) => (a < b ? -1 : a > b ? 1 : 0);
console.log([Infinity, 1, -Infinity].sort(cmp));   // [ -Infinity, 1, Infinity ]
```

- Decorate-sort-undecorate when the key is expensive to compute (compute each key once):

```js
const files = ["b.txt", "a.png", "c.js"];
const sorted = files
  .map(f => ({ f, key: f.split(".").pop() }))    // compute key once
  .sort((x, y) => x.key.localeCompare(y.key))
  .map(x => x.f);
console.log(sorted);   // [ 'c.js', 'a.png', 'b.txt' ]
```

- Typed arrays sort **numerically** by default (unlike regular arrays): `new Int8Array([10, 9, 1]).sort()` gives `Int8Array [1, 9, 10]`.

---

## 7. at, toSorted, toReversed, toSpliced and with

### At()

`at(index)` supports **negative indexes** (counted from the end).

```js
const a = [10, 20, 30, 40];
console.log(a.at(0));      // 10
console.log(a.at(-1));     // 40
console.log(a.at(-2));     // 30
console.log(a.at(10));     // undefined
console.log(a[-1]);        // undefined   (bracket notation treats -1 as a property name)
console.log("hello".at(-1));   // "o"      (strings have at() too)
```

### Non-mutating "copy" methods (ES2023)

These methods return a **new array** and leave the original untouched. They are ideal for React/Redux style immutable updates.

| Mutating | Non-mutating equivalent |
|----------|-------------------------|
| `sort()` | `toSorted()` |
| `reverse()` | `toReversed()` |
| `splice()` | `toSpliced()` |
| `arr[i] = v` | `with(i, v)` |

```js
const nums = [3, 1, 2];

console.log(nums.toSorted());              // [ 1, 2, 3 ]
console.log(nums.toSorted((a, b) => b - a)); // [ 3, 2, 1 ]
console.log(nums.toReversed());            // [ 2, 1, 3 ]
console.log(nums.with(1, 99));             // [ 3, 99, 2 ]
console.log(nums.toSpliced(1, 1, "a", "b")); // [ 3, 'a', 'b', 2 ]
console.log(nums);                         // [ 3, 1, 2 ]   (never changed)
```

- `with` throws `RangeError` for out-of-range indexes (unlike plain assignment, which silently extends the array); negative indexes are allowed.
- The copy methods turn holes into `undefined` (they never produce sparse results).
- They also exist on typed arrays (`toSorted`, `toReversed`, `with`).
- Support: Node 20+, Chrome 110+, Safari 16+, Firefox 115+. For older targets use `[...arr].sort()` or a polyfill (core-js).

```js
try {
  [1, 2, 3].with(5, 0);
} catch (e) {
  console.log(e.name);        // "RangeError"
}
console.log([1, 2, 3].with(-1, 0));   // [ 1, 2, 0 ]

const sparse = [1, , 3];
console.log(sparse.toReversed());     // [ 3, undefined, 1 ]
```

Immutable update patterns (the old way vs the new):

```js
const state = { todos: [{ id: 1, done: false }, { id: 2, done: false }] };

// Toggle todo with id 2 without mutation
const next = {
  ...state,
  todos: state.todos.map(t => (t.id === 2 ? { ...t, done: true } : t)),
};
console.log(state.todos[1].done);   // false
console.log(next.todos[1].done);    // true
console.log(next.todos[0] === state.todos[0]);   // true  (unchanged items are shared)
```

---

## 8. Copying: Shallow vs Deep and structuredClone

Assigning an array to another variable copies only the **reference**.

```js
const a = [1, 2, 3];
const b = a;
b.push(4);
console.log(a);           // [ 1, 2, 3, 4 ]   (same array!)
console.log(a === b);     // true
```

Make an actual copy:

```js
const copy1 = [...a];
const copy2 = a.slice();
const copy3 = Array.from(a);
const copy4 = a.concat();
console.log(copy1 === a);   // false
```

### Shallow copy limitation

These copies are **shallow**: nested objects/arrays are still shared.

```js
const original = [{ n: 1 }, [2, 3]];
const shallow = [...original];

shallow[0].n = 999;
shallow[1].push(4);
console.log(original);    // [ { n: 999 }, [ 2, 3, 4 ] ]   (nested data changed too!)

shallow.push("new");      // top level is independent
console.log(original.length);   // 2
```

### Deep copies

**`structuredClone`** (Node 17+, all modern browsers) is the standard deep copy.

```js
const data = {
  when: new Date("2024-01-01T00:00:00Z"),
  tags: new Set(["a", "b"]),
  lookup: new Map([["k", { deep: true }]]),
  list: [1, [2, [3]]],
  re: /x/gi,
  big: 10n,
};
data.self = data;                         // circular reference

const clone = structuredClone(data);
console.log(clone.when instanceof Date);        // true
console.log(clone.tags instanceof Set);         // true
console.log(clone.lookup.get("k") === data.lookup.get("k"));   // false  (deep)
console.log(clone.self === clone);              // true  (cycles preserved)
console.log(clone.list[1] === data.list[1]);    // false
```

What it **cannot** clone:

```js
try {
  structuredClone({ fn() {} });
} catch (e) {
  console.log(e.name);        // "DataCloneError"   (functions are not cloneable)
}

class Point { constructor(x) { this.x = x; } get double() { return this.x * 2; } }
const p = structuredClone(new Point(2));
console.log(p instanceof Point);   // false   (prototype is lost: plain object)
console.log(p.x, p.double);        // 2 undefined
```

Also: DOM nodes, symbols as values, and property descriptors (getters become plain values) are not preserved. Errors, typed arrays, `ArrayBuffer`, `Blob` and others are supported.

Comparison of deep-copy techniques:

| Technique | Dates | Map/Set | undefined | Cycles | Functions |
|-----------|-------|---------|-----------|--------|-----------|
| `JSON.parse(JSON.stringify(x))` | become strings | become `{}` | dropped (or `null` in arrays) | throws | dropped |
| `structuredClone(x)` | kept | kept | kept | kept | throws |
| Hand-written / lodash `cloneDeep` | configurable | configurable | kept | handled | copied by reference |

```js
const viaJson = JSON.parse(JSON.stringify({ d: new Date(0), u: undefined, n: NaN, s: new Set([1]) }));
console.log(viaJson);     // { d: '1970-01-01T00:00:00.000Z', n: null, s: {} }
```

Immutability alternative: instead of copying everything, **update only the path you change** (structural sharing, as in section 7) or use `Object.freeze` / libraries like Immer.

---

## 9. Array-likes and Iterables

An **array-like** is an object with a numeric `length` and indexed items, but **without** array methods (for example the old `arguments` object, DOM `NodeList`, and strings). An **iterable** is anything usable in `for...of` (arrays, strings, `Set`, `Map`, generators, `NodeList`).

```js
const arrayLike = { 0: "a", 1: "b", 2: "c", length: 3 };
console.log(arrayLike.length);           // 3
console.log(typeof arrayLike.map);       // "undefined"
console.log(Array.isArray(arrayLike));   // false
```

### Converting

```js
console.log(Array.from(arrayLike));                       // [ 'a', 'b', 'c' ]
console.log(Array.from(arrayLike, c => c.toUpperCase())); // [ 'A', 'B', 'C' ]
console.log(Array.from("héllo"));                         // [ 'h', 'é', 'l', 'l', 'o' ]
console.log(Array.from(new Set([1, 2, 2])));              // [ 1, 2 ]
console.log(Array.from(new Map([["a", 1]])));             // [ [ 'a', 1 ] ]
console.log(Array.from({ length: 3 }));                   // [ undefined, undefined, undefined ]

// Spread requires an ITERABLE (arrayLike above is not iterable)
// console.log([...arrayLike]);     // TypeError: arrayLike is not iterable
console.log([..."abc"]);            // [ 'a', 'b', 'c' ]

// Borrowing array methods
console.log(Array.prototype.map.call("abc", c => c + c));   // [ 'aa', 'bb', 'cc' ]
console.log(Array.prototype.slice.call(arrayLike, 1));      // [ 'b', 'c' ]
```

In the browser:

```js
// const links = document.querySelectorAll("a");     // NodeList (iterable, has forEach, no map)
// const hrefs = Array.from(links, a => a.href);
```

In modern code prefer rest parameters over `arguments`:

```js
function sum(...nums) {            // nums is a real array
  return nums.reduce((a, b) => a + b, 0);
}
console.log(sum(1, 2, 3));         // 6
```

### The iteration protocol

An object is iterable if it has a `[Symbol.iterator]()` method returning an iterator (an object with `next()` that returns `{ value, done }`).

```js
const range = {
  from: 1,
  to: 4,
  *[Symbol.iterator]() {
    for (let i = this.from; i <= this.to; i++) yield i;
  },
};

console.log([...range]);             // [ 1, 2, 3, 4 ]
console.log(Array.from(range, n => n * n));   // [ 1, 4, 9, 16 ]
console.log(Math.max(...range));     // 4
const [first, ...others] = range;
console.log(first, others);          // 1 [ 2, 3, 4 ]
```

Iterators are **lazy** and may be infinite - arrays are eager and finite:

```js
function* naturals() {
  let n = 1;
  while (true) yield n++;
}
const firstFive = [];
for (const n of naturals()) {
  if (n > 5) break;
  firstFive.push(n);
}
console.log(firstFive);   // [ 1, 2, 3, 4, 5 ]
```

`for...in` iterates **keys** (including inherited ones, as strings) and is the wrong tool for arrays; use `for...of`.

```js
const arr = ["a", "b"];
for (const k in arr) console.log(typeof k, k);   // string 0 / string 1
for (const v of arr) console.log(v);             // a / b
```

---

## 10. Typed Arrays

Typed arrays are **fixed-length, fixed-type arrays of numbers** backed by raw binary memory. They are used for binary data, files, WebGL, audio, networking and performance-critical numeric code.

| Constructor | Element type | Bytes per element | Range |
|-------------|--------------|-------------------|-------|
| `Int8Array` | signed 8-bit | 1 | -128..127 |
| `Uint8Array` | unsigned 8-bit | 1 | 0..255 |
| `Uint8ClampedArray` | unsigned 8-bit, clamped | 1 | 0..255 |
| `Int16Array` / `Uint16Array` | 16-bit | 2 | |
| `Int32Array` / `Uint32Array` | 32-bit | 4 | |
| `Float32Array` | 32-bit float | 4 | |
| `Float64Array` | 64-bit float | 8 | |
| `BigInt64Array` / `BigUint64Array` | 64-bit BigInt | 8 | |

```js
const u8 = new Uint8Array(4);
console.log(u8);                       // Uint8Array(4) [ 0, 0, 0, 0 ]
u8[0] = 255;
u8[1] = 256;                           // wraps: 256 % 256
u8[2] = -1;                            // wraps to 255
console.log(u8);                       // Uint8Array(4) [ 255, 0, 255, 0 ]
console.log(Uint8Array.BYTES_PER_ELEMENT);   // 1
console.log(new Float32Array([1.5, 2.5]).length);   // 2
```

### Buffers and views

A typed array is a **view** onto an `ArrayBuffer`. Several views can share the same memory.

```js
const buffer = new ArrayBuffer(8);        // 8 raw bytes
const bytes = new Uint8Array(buffer);
const words = new Uint16Array(buffer);    // same memory, 16-bit view

bytes[0] = 1;
bytes[1] = 2;
console.log(words[0]);                    // 513   (little-endian machine: 1 + 2*256)
console.log(buffer.byteLength);           // 8
console.log(words.length);                // 4

// Clamped array: for image data, values saturate instead of wrapping
console.log(new Uint8ClampedArray([300, -5, 1.5]));   // Uint8ClampedArray(3) [ 255, 0, 2 ]
```

`subarray` shares memory; `slice` copies:

```js
const base = new Uint8Array([1, 2, 3, 4]);
const view = base.subarray(1, 3);
const copy = base.slice(1, 3);
view[0] = 99;
console.log(base);   // Uint8Array(4) [ 1, 99, 3, 4 ]   (changed through the view)
console.log(copy);   // Uint8Array(2) [ 2, 3 ]          (independent)
```

Typed arrays have most array methods (`map`, `filter`, `reduce`, `find`, `sort`, ...) but **not** `push`/`pop`/`splice` (fixed length), and they sort numerically by default.

```js
console.log(new Int8Array([10, 9, 1]).sort());        // Int8Array(3) [ 1, 9, 10 ]
console.log(Array.from(new Uint8Array([1, 2, 3])));   // [ 1, 2, 3 ]  (convert to regular array)
console.log(new Uint8Array([1, 2, 3]).map(n => n * 100));   // Uint8Array(3) [ 100, 200, 44 ]
```

### DataView, endianness, text and resizing

`DataView` lets you read/write with explicit **byte order** - essential for file formats and network protocols (network order is big-endian).

```js
const buf = new ArrayBuffer(4);
const dv = new DataView(buf);

dv.setUint16(0, 258);                  // big-endian by default: bytes 0x01 0x02
console.log(new Uint8Array(buf));      // Uint8Array(4) [ 1, 2, 0, 0 ]

dv.setUint16(2, 258, true);            // little-endian
console.log(new Uint8Array(buf));      // Uint8Array(4) [ 1, 2, 2, 1 ]
console.log(dv.getUint16(0));          // 258
console.log(dv.getUint16(0, true));    // 513
```

Strings and bytes:

```js
const encoded = new TextEncoder().encode("héy");
console.log(encoded);                              // Uint8Array(4) [ 104, 195, 169, 121 ]  (UTF-8)
console.log(new TextDecoder().decode(encoded));    // "héy"
```

Precision effect of `Float32Array`:

```js
const f = new Float32Array(1);
f[0] = 0.1;
console.log(f[0]);        // 0.10000000149011612   (stored as 32-bit)
```

Other points:

- Indexes outside the range are ignored (no growth): `u8[100] = 1` does nothing on a length-4 array.
- `ArrayBuffer` can be **transferred** to a Worker without copying (`postMessage(buf, [buf])`) and `SharedArrayBuffer` + `Atomics` allow shared-memory threading (requires cross-origin isolation in browsers).
- Newer engines support **resizable** buffers: `new ArrayBuffer(8, { maxByteLength: 16 })` then `buf.resize(12)`.
- Typed arrays have no holes, are dense, and are much more memory-efficient than `number[]` for large numeric data.
- Endianness of multi-byte typed array views follows the **platform** (almost always little-endian); use `DataView` when the format is fixed.

---

## 11. Map

A `Map` stores **key-value pairs** where keys can be **any type** and insertion order is preserved.

```js
const m = new Map();
m.set("name", "Asha");
m.set(42, "answer");
m.set(true, "yes");

console.log(m.get("name"));    // "Asha"
console.log(m.get(42));        // "answer"
console.log(m.has(true));      // true
console.log(m.get("nope"));    // undefined
console.log(m.size);           // 3
m.delete(42);
console.log(m.size);           // 2
m.clear();
console.log(m.size);           // 0
```

`set` is chainable and the constructor accepts an iterable of pairs:

```js
const scores = new Map([["Asha", 90], ["Ben", 75]]);
scores.set("Chen", 82).set("Dev", 60);
console.log(scores);   // Map(4) { 'Asha' => 90, 'Ben' => 75, 'Chen' => 82, 'Dev' => 60 }
```

### Iteration and conversion

```js
for (const [name, score] of scores) console.log(name, score);   // entries (default)
for (const name of scores.keys()) console.log(name);
for (const score of scores.values()) console.log(score);
scores.forEach((value, key) => console.log(key, value));         // note (value, key) order!

console.log([...scores.entries()][0]);           // [ 'Asha', 90 ]
console.log(Math.max(...scores.values()));       // 90

// Map <-> Object / Array
const obj = Object.fromEntries(scores);
console.log(obj);                                // { Asha: 90, Ben: 75, Chen: 82, Dev: 60 }
console.log(new Map(Object.entries(obj)).size);  // 4
console.log(new Map([...scores].filter(([, s]) => s >= 80)));   // Map(2) { 'Asha' => 90, 'Chen' => 82 }
console.log(new Map([...scores].sort((a, b) => b[1] - a[1])).keys().next().value);   // "Asha"
```

Typical use: counting and grouping.

```js
const text = "to be or not to be";
const freq = new Map();
for (const w of text.split(" ")) freq.set(w, (freq.get(w) ?? 0) + 1);
console.log(freq);   // Map(4) { 'to' => 2, 'be' => 2, 'or' => 1, 'not' => 1 }
```

### Map vs Object

| Feature | `Map` | Plain object |
|---------|-------|--------------|
| Key types | any (objects, functions, NaN...) | strings and symbols only |
| Order | insertion order guaranteed | integer-like keys first (ascending), then insertion order |
| Size | `m.size` O(1) | `Object.keys(o).length` O(n) |
| Prototype keys | none (`"toString"` is safe) | inherited keys can collide (`"constructor"`) |
| Iteration | directly iterable | `Object.entries()` needed |
| Frequent add/delete | optimized | slower, can degrade to dictionary mode |
| JSON | not serializable by default | yes |
| Best for | dynamic dictionaries, caches | fixed-shape records, JSON data |

Key equality uses **SameValueZero**: `NaN` equals `NaN`, `+0` equals `-0`, objects are compared by identity.

```js
const k = new Map();
k.set(NaN, "nan");
console.log(k.get(NaN));            // "nan"

const keyObj = { id: 1 };
k.set(keyObj, "object key");
console.log(k.get(keyObj));         // "object key"
console.log(k.get({ id: 1 }));      // undefined  (a different object)

const o = {};
o[{ a: 1 }] = "x";                  // key is converted to the string "[object Object]"
console.log(Object.keys(o));        // [ '[object Object]' ]
```

Modifying a Map during iteration is allowed: deleted entries not yet reached are skipped, entries added are visited.

Serializing a Map to JSON:

```js
const m2 = new Map([["a", 1], ["b", 2]]);
console.log(JSON.stringify(m2));                      // "{}"
console.log(JSON.stringify([...m2]));                 // '[["a",1],["b",2]]'
console.log(JSON.stringify(Object.fromEntries(m2)));  // '{"a":1,"b":2}'
```

A simple **LRU cache** using Map's insertion-order guarantee:

```js
class LRU {
  #max; #map = new Map();
  constructor(max) { this.#max = max; }
  get(key) {
    if (!this.#map.has(key)) return undefined;
    const value = this.#map.get(key);
    this.#map.delete(key);          // move to "most recent"
    this.#map.set(key, value);
    return value;
  }
  set(key, value) {
    this.#map.delete(key);
    this.#map.set(key, value);
    if (this.#map.size > this.#max) {
      const oldest = this.#map.keys().next().value;
      this.#map.delete(oldest);
    }
  }
}
const cache = new LRU(2);
cache.set("a", 1); cache.set("b", 2);
cache.get("a");           // "a" becomes most recent
cache.set("c", 3);        // evicts "b"
console.log(cache.get("b"), cache.get("a"));   // undefined 1
```

---

## 12. Set

A `Set` stores **unique values** in insertion order.

```js
const s = new Set([1, 2, 2, 3, 3, 3]);
console.log(s);           // Set(3) { 1, 2, 3 }
console.log(s.size);      // 3

s.add(4).add(1);          // adding an existing value changes nothing
console.log(s.has(4));    // true
s.delete(2);
console.log([...s]);      // [ 1, 3, 4 ]

// De-duplicate an array
console.log([...new Set(["a", "b", "a", "c"])]);   // [ 'a', 'b', 'c' ]
```

Uniqueness uses **SameValueZero**: primitives by value, `NaN` equals `NaN`, objects by reference.

```js
console.log(new Set([NaN, NaN]).size);                // 1
console.log(new Set([0, -0]).size);                   // 1
console.log(new Set([{ a: 1 }, { a: 1 }]).size);      // 2   (different objects)
console.log(new Set("hello"));                        // Set(4) { 'h', 'e', 'l', 'o' }
```

Unique objects by a key:

```js
const people = [{ id: 1, n: "A" }, { id: 2, n: "B" }, { id: 1, n: "A2" }];
const uniqueById = [...new Map(people.map(p => [p.id, p])).values()];
console.log(uniqueById);   // [ { id: 1, n: 'A2' }, { id: 2, n: 'B' } ]   (last one wins)
```

Classic set algebra with arrays/Sets:

```js
const A = new Set([1, 2, 3]);
const B = new Set([2, 3, 4]);

const union = new Set([...A, ...B]);
const intersection = new Set([...A].filter(x => B.has(x)));
const difference = new Set([...A].filter(x => !B.has(x)));
console.log([...union]);          // [ 1, 2, 3, 4 ]
console.log([...intersection]);   // [ 2, 3 ]
console.log([...difference]);     // [ 1 ]
```

### Built-in set methods (ES2025)

Recent engines (Node 22+, Chrome 122+, Safari 17+, Firefox 127+) provide these directly:

```js
const A = new Set([1, 2, 3]);
const B = new Set([2, 3, 4]);

console.log(A.union(B));                 // Set(4) { 1, 2, 3, 4 }
console.log(A.intersection(B));          // Set(2) { 2, 3 }
console.log(A.difference(B));            // Set(1) { 1 }
console.log(A.symmetricDifference(B));   // Set(2) { 1, 4 }
console.log(new Set([2]).isSubsetOf(A)); // true
console.log(A.isSupersetOf(new Set([1, 2])));   // true
console.log(A.isDisjointFrom(new Set([9])));    // true
```

They return **new** Sets and accept any "set-like" object (with `size`, `has`, `keys`). Use the array-based fallbacks above for older runtimes.

Further notes:

- `has` is O(1) on average, which makes a Set the right tool for membership tests; `array.includes` is O(n).
- Iteration order is insertion order. Re-adding an existing value does **not** move it.
- A Set is not index-addressable (`s[0]` is `undefined`); convert with `[...s]` or `Array.from(s)`.
- `Set` of objects retains strong references, so items are never garbage collected while in the set (see `WeakSet` below).

```js
// Remove duplicates while preserving the order of first appearance
const seen = new Set();
const uniq = [3, 1, 3, 2, 1].filter(n => !seen.has(n) && seen.add(n));
console.log(uniq);   // [ 3, 1, 2 ]
```

---

## 13. WeakMap and WeakSet

`WeakMap` and `WeakSet` are like `Map` and `Set` with two differences:

1. **Keys / values must be objects** (or non-registered symbols), never primitives such as strings or numbers.
2. They hold their entries **weakly**: if nothing else references the key object, it can be garbage collected, and its entry disappears automatically.

```js
const wm = new WeakMap();
let user = { name: "Asha" };

wm.set(user, { visits: 3 });
console.log(wm.get(user));     // { visits: 3 }
console.log(wm.has(user));     // true

try {
  wm.set("text", 1);
} catch (e) {
  console.log(e.name);         // "TypeError"  (Invalid value used as weak map key)
}

user = null;                   // the object (and its WeakMap entry) can now be collected
```

### What you can do

| API | `WeakMap` | `WeakSet` |
|-----|-----------|-----------|
| add / set | `set(key, value)` | `add(obj)` |
| read | `get(key)` | - |
| test | `has(key)` | `has(obj)` |
| remove | `delete(key)` | `delete(obj)` |
| iterate / `size` / `clear` | **not available** | **not available** |

Not being iterable is by design: GC timing is non-deterministic, so exposing the contents would make program behavior unpredictable.

Use cases:

```js
// 1) Attach metadata / cache to objects you do not own - without leaks
const cache = new WeakMap();
function expensive(obj) {
  if (cache.has(obj)) return cache.get(obj);
  const result = Object.keys(obj).length * 1000;     // pretend this is slow
  cache.set(obj, result);
  return result;
}
const cfg = { a: 1, b: 2 };
console.log(expensive(cfg));   // 2000 (computed)
console.log(expensive(cfg));   // 2000 (cached; entry vanishes when cfg is collected)

// 2) Track "already processed" objects (e.g. to handle cycles)
const visited = new WeakSet();
function walk(node) {
  if (visited.has(node)) return;
  visited.add(node);
  for (const child of node.children ?? []) walk(child);
}
const a = { children: [] };
const b = { children: [a] };
a.children.push(b);        // cycle
walk(a);
console.log(visited.has(b));   // true
```

### Private data and caveats

Before `#private` fields, WeakMaps were the way to get truly private state:

```js
const priv = new WeakMap();
class Account {
  constructor(balance) { priv.set(this, { balance }); }
  deposit(n) { priv.get(this).balance += n; }
  get balance() { return priv.get(this).balance; }
}
const acc = new Account(10);
acc.deposit(5);
console.log(acc.balance);     // 15
console.log(Object.keys(acc)); // []   (nothing exposed)
```

Modern code should use `#balance` instead, but the pattern still appears in libraries and in cases where you must attach data to objects you do not own (DOM nodes, third-party instances).

Caveats:

- A WeakMap entry holds its **value strongly as long as the key is alive**. If the value references the key, the key stays alive only if something else does - JS engines handle this "ephemeron" case correctly, so a value pointing back to its own key does not leak.
- Primitives cannot be keys; for string keys use a `Map` (or a cache with an eviction policy such as LRU).
- Symbols can be keys only if they are not registered (`Symbol.for` symbols are not allowed).
- You cannot inspect, count or clear them; for a "clear" replace the whole WeakMap.

---

## 14. WeakRef and FinalizationRegistry

A normal variable is a **strong reference**: it keeps the object alive. A `WeakRef` holds an object **without** keeping it alive.

```js
let big = { data: new Array(1000).fill("x") };
const ref = new WeakRef(big);

console.log(ref.deref() === big);   // true   (while the object is alive)

big = null;                         // drop the strong reference
// later, after a garbage collection (timing not predictable):
console.log(ref.deref());           // either the object (not collected yet) or undefined
```

`deref()` returns the target or `undefined` if it was collected. Always handle both cases and **keep the result in a local variable** while using it:

```js
function useIfAlive(weak) {
  const obj = weak.deref();
  if (obj === undefined) return "gone";
  return `alive with ${obj.data.length} items`;
}
console.log(useIfAlive(ref));
```

A typical use is a cache that allows the engine to reclaim memory under pressure:

```js
class WeakCache {
  #map = new Map();           // key -> WeakRef(value)
  get(key, create) {
    let value = this.#map.get(key)?.deref();
    if (value === undefined) {
      value = create(key);
      this.#map.set(key, new WeakRef(value));
    }
    return value;
  }
}
const wc = new WeakCache();
const r1 = wc.get("a", k => ({ key: k }));
const r2 = wc.get("a", k => ({ key: k }));
console.log(r1 === r2);       // true   (still alive, reused)
```

### FinalizationRegistry and warnings

`FinalizationRegistry` lets you run a callback **after** an object is collected (for example to clean the dead `WeakRef` entries out of the `Map` above).

```js
const registry = new FinalizationRegistry(key => {
  console.log(`object for ${key} was collected`);
  // e.g. map.delete(key) if the entry's WeakRef is dead
});

(function () {
  const temp = { name: "temporary" };
  registry.register(temp, "temp-key");   // (target, heldValue[, unregisterToken])
})();
// Callback may run much later, or never (for example when the process exits).
```

Rules of thumb:

- GC timing is **non-deterministic** and varies between engines, flags and memory pressure. Never build correctness on `WeakRef` / `FinalizationRegistry`, only memory optimizations.
- Within one synchronous job (until the next `await` or the end of the task), a `deref()`'d object is guaranteed to stay alive and repeated `deref()` calls give the same result.
- Callbacks are not guaranteed to run at all; do **not** use them to release scarce resources such as file handles or locks. Use explicit `close()`, `try/finally` or `using` (explicit resource management, newer engines).
- The held value passed to the registry must **not** reference the target strongly, otherwise the target is never collected.
- Prefer `WeakMap`/`WeakSet` when you simply need "data attached to an object"; use `WeakRef` only when you need to hold an object optionally.

---

## 15. Choosing a Data Structure

Ask three questions: Do I need **order and duplicates**? Do I look things up by **key**? Do I need **uniqueness**?

| Need | Use |
|------|-----|
| Ordered list, duplicates allowed, access by position | `Array` |
| Unique values, fast membership test | `Set` |
| Key to value lookup, any key type, frequent add/remove | `Map` |
| Fixed record with known property names (and JSON) | plain object / class |
| Large block of numbers / binary data | typed array |

### Decision table

| Situation | Best choice | Why |
|-----------|-------------|-----|
| List of items to render or sort | `Array` | ordered, rich methods |
| "Have I seen this ID?" | `Set` | O(1) `has` |
| Counting words, grouping | `Map` (or `Object.groupBy`) | arbitrary keys, size |
| Config / JSON payload | object | serializes naturally |
| Cache keyed by object identity | `WeakMap` | no memory leak |
| Mark objects as processed | `WeakSet` | no memory leak |
| Cache that the GC may reclaim | `Map` + `WeakRef` | optional retention |
| Image pixels, audio samples, file bytes | `Uint8Array`, `Float32Array` | compact, fast |
| FIFO queue with many items | custom queue / linked list | `shift()` is O(n) |
| Priority queue | binary heap (implement or library) | no built-in |
| Sorted collection with fast inserts | sorted array + binary search, or tree (library) | no built-in |
| Immutable updates | array/object copies, `toSorted`, `with`, Immer | avoid mutation bugs |

Example refactor - turning an O(n*m) lookup into O(n+m):

```js
const orders = [{ userId: 1, total: 20 }, { userId: 2, total: 35 }, { userId: 1, total: 5 }];
const users  = [{ id: 1, name: "Asha" }, { id: 2, name: "Ben" }];

// Slow: users.find inside orders.map (O(n * m))
const slow = orders.map(o => ({ ...o, name: users.find(u => u.id === o.userId).name }));

// Fast: index users once
const byId = new Map(users.map(u => [u.id, u]));
const fast = orders.map(o => ({ ...o, name: byId.get(o.userId).name }));
console.log(fast[2]);   // { userId: 1, total: 5, name: 'Asha' }
```

- **Engine detail:** V8 stores arrays with different "elements kinds" (packed smi, packed double, packed generic, holey variants). Mixing types or creating holes moves an array to a slower kind (and it never goes back). Keep arrays homogeneous and dense in hot code.
- **Objects as dictionaries:** objects with many dynamic keys switch to a slower "dictionary mode". Use `Map` for dynamic key sets and `Object.create(null)` if you must use an object without prototype keys.
- **Memory:** a `Map`/`Set` entry costs more memory than an array slot. For millions of small numbers, typed arrays win by a large factor.
- **Ordering guarantees:** `Map`/`Set` keep insertion order; object keys do not behave simply (integer-like keys are sorted first).
- **Serialization:** only arrays and plain objects round-trip through JSON. Convert `Map`/`Set` explicitly (`[...map]`, `[...set]`) and rebuild on parse. `structuredClone` and `postMessage` handle them natively.
- **Immutability:** `Object.freeze` is shallow; for deep immutability freeze recursively or use a library. Persistent data structures (Immutable.js, Immer drafts) provide cheap copies for large state.
- **Do not over-engineer:** for under a few hundred items, an array and `find` is fine. Measure before optimizing.

---

## 16. Complexity Table

`n` is the number of elements. "Amortized" means averaged over many operations (an occasional resize is expensive).

### Array

| Operation | Complexity | Notes |
|-----------|-----------|-------|
| Index read / write `a[i]` | O(1) | |
| `push`, `pop` | O(1) amortized | |
| `shift`, `unshift` | O(n) | all elements move (engines may optimize) |
| `splice` | O(n) | |
| `slice`, `concat`, spread copy | O(n) | |
| `indexOf`, `includes`, `find`, `some`, `every` | O(n) | `some`/`every`/`find` can stop early |
| `map`, `filter`, `forEach`, `reduce` | O(n) | |
| `sort`, `toSorted` | O(n log n) | stable (TimSort in V8) |
| `reverse`, `toReversed` | O(n) | |
| `flat(d)` | O(total elements) | |
| `join` | O(n) | |
| `length = 0` | O(1) to O(n) | frees elements |

### Map and Set

| Operation | Average | Worst case notes |
|-----------|---------|------------------|
| `get` / `has` | O(1) | hash collisions degrade slightly |
| `set` / `add` | O(1) amortized | rehash on growth |
| `delete` | O(1) | |
| `size` | O(1) | |
| Iterate all | O(n) | insertion order |
| `union`, `intersection`... (ES2025) | O(n + m) | roughly |

### Others

| Structure / operation | Complexity |
|-----------------------|-----------|
| `WeakMap` / `WeakSet` `get`, `set`, `has`, `delete` | O(1) average |
| Typed array index access | O(1) |
| Typed array `subarray` | O(1) (shares memory) |
| Typed array `slice` | O(n) copy |
| `structuredClone` | O(size of the object graph) |
| Object property access | O(1) average (hash / inline cache) |
| String concatenation in a loop | amortized fine in modern engines |

Practical rule: if you search the same collection repeatedly, **build a Map or Set once** (O(n)) and then query it in O(1) instead of scanning an array each time.

---

## Quick Cheat Sheet

```text
CREATE        [], Array.of(3), Array.from({length:n}, fn), new Array(n).fill(0)
              fill([]) shares ONE array -> use Array.from(..., () => [])
ACCESS        a[i], a.at(-1), a.length, Array.isArray(a)
MUTATE        push pop shift unshift splice reverse sort fill copyWithin
COPY (new)    slice concat [...a] toSorted toReversed toSpliced with
ITERATE       for...of (await/break ok)   forEach (no await/break)
              map  filter  reduce(fn, INITIAL)  find findLast  some  every
              flat(depth)  flatMap = map + flat(1)
SORT          default = STRING order -> [10,9,1].sort() = [1,10,9]
              numbers: (a,b)=>a-b      text: localeCompare / Intl.Collator
              stable since ES2019; mutates; prefer toSorted
COPYING       shallow: [...a] / slice      deep: structuredClone(x)
              (keeps Date/Map/Set/cycles; throws on functions; loses class prototypes)
ARRAY-LIKE    Array.from(x), [...iterable], Array.prototype.map.call(x, fn)
TYPED         Uint8Array, Float32Array...  view on ArrayBuffer; DataView for endianness
MAP           any key type, ordered, .size, get/set/has/delete, Object.fromEntries(map)
SET           unique values, SameValueZero, [...new Set(arr)], union/intersection (ES2025)
WEAKMAP/SET   object keys only, no iteration/size, no leaks
WEAKREF       deref() may be undefined; GC timing unpredictable; optimization only
COMPLEXITY    index O(1) | push/pop O(1) | shift/splice O(n) | includes O(n)
              Map/Set get/has/add/delete O(1) | sort O(n log n)
```

---

## Practice Questions

**1.** What does this print and why?
```js
const grid = new Array(2).fill([]);
grid[0].push(1);
console.log(grid);
```

**2.** What is the output of `[10, 9, 1, 2].sort()`, and how do you sort the numbers in ascending order?

**3.** What is the difference between `slice` and `splice`?

**4.** What does `[1, 2, 3].reduce((a, b) => a + b, 10)` return, and what happens with `[].reduce((a, b) => a + b)`?

**5.** Why does `arr.forEach(async x => { await save(x); })` not wait for the saves, and what should you use instead?

**6.** Show two ways to get a sorted copy of `nums` without modifying `nums`.

**7.** What is the difference between `[1, [2, [3]]].flat()` and `[1, [2, [3]]].flat(Infinity)`? When is `flatMap` better than `map().flat()`?

**8.** After `const b = structuredClone(a)`, which of these values would **not** survive: a `Date`, a `Set`, a function, a circular reference?

**9.** Why can a `Map` do things a plain object cannot (name three), and when would you still pick an object?

**10.** What is the main reason to use a `WeakMap` instead of a `Map` for caching data per object, and why can't you loop over a `WeakMap`?

<details>
<summary>Answers</summary>

1. `[ [ 1 ], [ 1 ] ]`. `fill` puts the **same** array reference into both slots, so pushing through `grid[0]` is visible at `grid[1]`. Use `Array.from({ length: 2 }, () => [])` for independent rows.

2. `[ 1, 10, 2, 9 ]` because the default sort converts items to strings. Use `nums.sort((a, b) => a - b)` for `[ 1, 2, 9, 10 ]`.

3. `slice(start, end)` is non-mutating and returns a shallow copy of the selected range. `splice(start, deleteCount, ...items)` mutates the array in place (removing/inserting) and returns the removed items.

4. The first returns `16` (10 + 1 + 2 + 3). The second throws `TypeError: Reduce of empty array with no initial value`; always pass an initial value.

5. `forEach` ignores the promises returned by the async callback, so it returns immediately and the saves run concurrently, unobserved. Use `for (const x of arr) await save(x)` for sequential work, or `await Promise.all(arr.map(save))` for parallel work.

6. `nums.toSorted((a, b) => a - b)` (ES2023) or `[...nums].sort((a, b) => a - b)` (also `nums.slice().sort(...)`).

7. `flat()` flattens one level giving `[ 1, 2, [ 3 ] ]`; `flat(Infinity)` flattens fully giving `[ 1, 2, 3 ]`. `flatMap` is better for one-to-many transforms or map-and-filter in one pass (return `[]` to drop an item) and avoids building an intermediate array.

8. The function (throws `DataCloneError`). Dates, Sets and circular references are all cloned correctly. (Class instances also lose their prototype and become plain objects.)

9. A Map allows any key type (objects, `NaN`, functions), guarantees insertion order and has an O(1) `size`, and has no inherited prototype keys that can collide. Choose a plain object for fixed-shape records, JSON serialization, and when keys are known strings, as objects are simpler and serialize natively.

10. A `WeakMap` holds its keys weakly, so when the key object is no longer referenced anywhere else the entry can be garbage collected and no memory leaks. It cannot be iterated (and has no `size`/`clear`) because GC timing is non-deterministic, so exposing its contents would make program behavior unpredictable.

</details>
