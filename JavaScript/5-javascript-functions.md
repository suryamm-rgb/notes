# JavaScript Functions
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Function Declarations & Expressions](#1-function-declarations--expressions)
2. [Arrow Functions](#2-arrow-functions)
3. [Parameters, Defaults & Rest](#3-parameters-defaults--rest)
4. [The `arguments` Object](#4-the-arguments-object)
5. [Return Values](#5-return-values)
6. [Scope & Hoisting](#6-scope--hoisting)
7. [Closures in Depth](#7-closures-in-depth)
8. [IIFE (Immediately Invoked Function Expressions)](#8-iife-immediately-invoked-function-expressions)
9. [Callbacks](#9-callbacks)
10. [Higher-Order Functions](#10-higher-order-functions)
11. [`this` Binding Rules, `call`, `apply`, `bind`](#11-this-binding-rules-call-apply-bind)
12. [Currying & Partial Application](#12-currying--partial-application)
13. [Recursion](#13-recursion)
14. [Pure Functions & Side Effects](#14-pure-functions--side-effects)
15. [Generators (Pointer)](#15-generators-pointer)
16. [Memoization](#16-memoization)
17. [Function Composition](#17-function-composition)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Function Declarations & Expressions

A **function** is a reusable block of code that can take inputs (**parameters**), do work, and give back an output (**return value**). In JavaScript, functions are **first-class values**: you can store them in variables, pass them as arguments, and return them from other functions.

**Function declaration:**

```javascript
function greet(name) {
  return "Hello, " + name + "!";
}

console.log(greet("Ana")); // "Hello, Ana!"
```

**Function expression** (a function assigned to a variable):

```javascript
const greet2 = function (name) {
  return `Hello, ${name}!`;
};
console.log(greet2("Bo")); // "Hello, Bo!"
```

Terms:

| Term       | Meaning                                         |
|------------|-------------------------------------------------|
| Parameter  | variable name in the definition: `name`         |
| Argument   | actual value passed in the call: `"Ana"`        |
| Call       | `greet("Ana")` - runs the function              |
| Reference  | `greet` (no parentheses) - the function itself  |

```javascript
console.log(typeof greet);   // "function"
console.log(greet.name);     // "greet"
console.log(greet.length);   // 1  (number of declared params before default/rest)
```

**Key differences:**

| Feature            | Declaration                  | Expression                          |
|--------------------|------------------------------|-------------------------------------|
| Hoisted (usable before definition) | yes, fully     | variable hoisted, value is not (`let`/`const` -> TDZ) |
| Needs a name       | yes                          | no (anonymous allowed)              |
| Is a statement     | yes                          | no, it is a value                   |

```javascript
console.log(add(2, 3));       // 5  (declaration hoisted)
function add(a, b) { return a + b; }

// console.log(mul(2, 3));    // ReferenceError: Cannot access 'mul' before initialization
const mul = function (a, b) { return a * b; };
```

**Named function expressions** have a name visible only **inside** the function - great for recursion and stack traces:

```javascript
const fact = function inner(n) {
  return n <= 1 ? 1 : n * inner(n - 1);
};
console.log(fact(5));            // 120
console.log(typeof inner);       // "undefined" (name not visible outside)
```

**Methods** in objects and classes:

```javascript
const calc = {
  total: 0,
  add(n) { this.total += n; return this; },   // method shorthand
};
console.log(calc.add(5).add(10).total);        // 15
```

- Functions are **objects**: they have properties (`name`, `length`) and can hold your own.

```javascript
function counter() { return ++counter.count; }
counter.count = 0;
console.log(counter(), counter()); // 1 2
```

- **Block-level function declarations** in strict mode are block scoped; in sloppy mode they have legacy "hoist to function scope" semantics. Prefer `const fn = () => {}` inside blocks.
- **Constructor functions** (called with `new`) are the pre-class way to create objects; `class` is syntax sugar over them:

```javascript
function Person(name) { this.name = name; }
Person.prototype.hi = function () { return `hi ${this.name}`; };
console.log(new Person("Ana").hi()); // "hi Ana"
```

- `new Function("a", "b", "return a + b")` builds a function from a string (like `eval`): avoid it (security, no closure access to local scope).
- **Getter/setter** methods and **async** / **generator** functions are other function kinds: `async function f(){}`, `function* g(){}`, `async function* ag(){}`.

---

## 2. Arrow Functions

Arrow functions (ES2015) are a **shorter syntax** for function expressions.

```javascript
const add = (a, b) => {
  return a + b;
};

const addShort = (a, b) => a + b;     // implicit return (single expression)
const square   = n => n * n;          // one param: parentheses optional
const hello    = () => "hello";       // no params: parentheses required

console.log(add(1, 2));       // 3
console.log(addShort(1, 2));  // 3
console.log(square(4));       // 16
console.log(hello());         // "hello"
```

Returning an **object literal** needs parentheses (otherwise `{}` is a block):

```javascript
const makeUser = (name) => ({ name, active: true });
console.log(makeUser("Ana")); // { name: 'Ana', active: true }

const wrong = (name) => { name, active: true };   // block with labels -> returns undefined
console.log(wrong("Ana"));    // undefined
```

Most common use: short callbacks.

```javascript
const nums = [1, 2, 3, 4];
console.log(nums.map(n => n * 2));          // [2, 4, 6, 8]
console.log(nums.filter(n => n % 2 === 0)); // [2, 4]
console.log(nums.reduce((s, n) => s + n, 0)); // 10
```

**Arrow functions do NOT have their own:**

| Missing feature | Consequence |
|-----------------|-------------|
| `this`          | uses `this` of the surrounding (lexical) scope |
| `arguments`     | use rest parameters `(...args)` instead |
| `prototype` / `new` | cannot be used as constructors (`new` throws `TypeError`) |
| `super`, `new.target` | inherited lexically |

```javascript
const timer = {
  seconds: 0,
  startBad() {
    setTimeout(function () {
      console.log(this.seconds);   // undefined (this = globalThis / undefined in strict mode)
    }, 0);
  },
  startGood() {
    setTimeout(() => {
      console.log(this.seconds);   // 0  (arrow keeps this of startGood)
    }, 0);
  },
};
timer.startBad();
timer.startGood();
```

**Do not use arrows for:**

- object methods that need `this` to be the object,
- prototype methods,
- constructors,
- event handlers that need `this` to be the element (use the `event.currentTarget` instead if you do use arrows),
- functions that rely on `arguments`.

```javascript
const obj = {
  name: "obj",
  arrow: () => typeof this,        // 'this' is the module/global scope, not obj
  method() { return this.name; },
};
console.log(obj.method());         // "obj"
```

**Class field arrow functions** give auto-bound methods (each instance gets its own copy):

```javascript
class Button {
  label = "OK";
  onClick = () => console.log(this.label); // always bound to the instance
}
const { onClick } = new Button();
onClick(); // "OK"  (works even when detached)
```

- `call`, `apply`, `bind` **cannot change** an arrow's `this` (they can still pass arguments).
- Arrow functions can be `async`: `const f = async () => { await x; }`.

---

## 3. Parameters, Defaults & Rest

JavaScript does **not** check the number of arguments:

- missing arguments become `undefined`,
- extra arguments are ignored (but available via `arguments` or rest).

```javascript
function show(a, b) {
  console.log(a, b);
}
show(1);          // 1 undefined
show(1, 2, 3);    // 1 2
```

**Default parameters (ES2015):**

```javascript
function greet(name = "Guest", greeting = "Hello") {
  return `${greeting}, ${name}!`;
}
console.log(greet());              // "Hello, Guest!"
console.log(greet("Ana"));         // "Hello, Ana!"
console.log(greet("Ana", "Hi"));   // "Hi, Ana!"
```

Defaults apply **only for `undefined`** (not `null`, `0`, `""`, `false`):

```javascript
function f(x = 10) { return x; }
console.log(f(undefined)); // 10
console.log(f(null));      // null
console.log(f(0));         // 0
```

Defaults are evaluated **at call time**, can use earlier parameters, and can call functions:

```javascript
function box(w, h = w, area = w * h) { return area; }
console.log(box(3));      // 9
console.log(box(3, 4));   // 12

let calls = 0;
function stamp(id = ++calls) { return id; }
console.log(stamp(), stamp(), stamp(50)); // 1 2 50
```

> Unlike Python, a default like `[]` or `{}` is created **fresh on each call**, so the mutable-default bug does not exist.

**Rest parameters (`...args`)** collect the remaining arguments into a **real array**:

```javascript
function sum(first, ...rest) {
  console.log(first, rest);
  return rest.reduce((t, n) => t + n, first);
}
console.log(sum(1, 2, 3, 4)); // logs: 1 [2, 3, 4]  then prints 10
```

Rules: only one rest parameter, and it must be **last**.

**Required parameter trick:**

```javascript
const required = (name) => { throw new TypeError(`${name} is required`); };
function connect(host = required("host")) { return host; }
// connect();  // TypeError: host is required
```

**Destructured parameters** simulate named arguments:

```javascript
function createUser({ name, age = 18, roles = [] } = {}) {
  return { name, age, roles };
}
console.log(createUser({ name: "Ana" })); // { name: 'Ana', age: 18, roles: [] }
console.log(createUser());                // { name: undefined, age: 18, roles: [] }
```

**Parameter scope:** when any parameter has a default/destructuring/rest, the parameters get their **own scope**, separate from the function body. `function.length` counts only parameters **before** the first default or rest:

```javascript
console.log(((a, b) => {}).length);          // 2
console.log(((a, b = 1, c) => {}).length);   // 1
console.log(((a, ...r) => {}).length);       // 1
```

- Functions with non-simple parameters cannot contain a `"use strict"` directive.
- **Spread at call site** is the inverse of rest: `Math.max(...[1, 5, 3])` -> `5`.
- Arguments are passed **by value**, but object values are references (the reference is copied):

```javascript
function mutate(o) { o.x = 99; o = { x: 0 }; }
const obj = { x: 1 };
mutate(obj);
console.log(obj.x); // 99  (property mutated, reassignment only changed the local copy)
```

---

## 4. The `arguments` Object

Inside a **non-arrow** function, `arguments` is an **array-like** object holding every passed argument.

```javascript
function total() {
  let sum = 0;
  for (let i = 0; i < arguments.length; i++) sum += arguments[i];
  return sum;
}
console.log(total(1, 2, 3)); // 6
```

- It has `length` and indexes but **no array methods** (`map`, `filter`...).
- Convert it to a real array:

```javascript
function demo() {
  const a1 = Array.from(arguments);
  const a2 = [...arguments];
  const a3 = Array.prototype.slice.call(arguments);
  return a1.map(x => x * 2);
}
console.log(demo(1, 2, 3)); // [2, 4, 6]
```

- **Arrow functions do not have `arguments`** (they see the enclosing function's):

```javascript
function outer() {
  const inner = () => arguments[0];
  return inner("ignored");
}
console.log(outer("from outer")); // "from outer"
```

- In **sloppy mode** with simple parameters, `arguments[i]` and the named parameter are **linked** (aliased). In strict mode or with default/rest/destructured parameters they are **not**.

```javascript
function sloppy(a) {
  arguments[0] = 99;
  return a;
}
console.log(sloppy(1)); // 99 in sloppy mode scripts; 1 in strict mode / modules
```

- `arguments.callee` is deprecated and forbidden in strict mode.
- **Prefer rest parameters** (`...args`): they are real arrays, work in arrows, and are self-documenting.

---

## 5. Return Values

`return` ends the function and sends a value to the caller. A function without `return` (or with a bare `return;`) gives `undefined`.

```javascript
function double(n) { return n * 2; }
function noReturn() { /* nothing */ }

console.log(double(4));    // 8
console.log(noReturn());   // undefined
```

Code after `return` never runs:

```javascript
function f() {
  return 1;
  console.log("never");    // unreachable
}
```

**Return multiple values** using an array or object, then destructure:

```javascript
function minMax(arr) {
  return { min: Math.min(...arr), max: Math.max(...arr) };
}
const { min, max } = minMax([4, 9, 2]);
console.log(min, max); // 2 9

function divide(a, b) {
  return [Math.trunc(a / b), a % b];
}
const [q, r] = divide(17, 5);
console.log(q, r);     // 3 2
```

**Early return** (guard clauses) reduces nesting:

```javascript
function discount(user) {
  if (!user) return 0;
  if (!user.isMember) return 0;
  return user.years > 5 ? 0.2 : 0.1;
}
console.log(discount({ isMember: true, years: 6 })); // 0.2
```

**Automatic Semicolon Insertion trap:** a line break right after `return` ends the statement.

```javascript
function bad() {
  return
  {
    ok: true
  };
}
console.log(bad()); // undefined

function good() {
  return {
    ok: true,
  };
}
console.log(good()); // { ok: true }
```

- Constructors called with `new` return the new object, unless they explicitly return **another object** (primitives are ignored).
- `async` functions always return a **Promise**; a returned value is wrapped, a thrown error becomes a rejection.
- `try { return x } finally { ... }`: the `finally` block runs before returning, and a `return` inside `finally` overrides.

```javascript
function t() {
  try { return "try"; }
  finally { console.log("cleanup"); }
}
console.log(t()); // logs "cleanup" then "try"
```

---

## 6. Scope & Hoisting

**Scope** decides where a variable can be accessed.

| Scope     | Created by                      | Variables                  |
|-----------|---------------------------------|----------------------------|
| Global    | top level of a script           | `var`, `let`, `const`, functions |
| Function  | each function                   | `var`, `let`, `const`, params |
| Block     | `{ }` (if, for, while, plain)   | `let`, `const`, `class` (not `var`) |
| Module    | each ES module file             | top-level bindings are private to the file |

```javascript
function demo() {
  var a = 1;
  let b = 2;
  if (true) {
    var c = 3;     // function scoped
    let d = 4;     // block scoped
  }
  console.log(a, b, c);  // 1 2 3
  // console.log(d);     // ReferenceError: d is not defined
}
demo();
```

### Lexical scope & scope chain

JavaScript uses **lexical (static) scope**: a function's accessible variables are determined by **where it is written**, not where it is called. Lookup walks **outward** through the scope chain.

```javascript
const x = "global";

function outer() {
  const x = "outer";
  function inner() {
    return x;          // finds 'outer' first
  }
  return inner();
}
console.log(outer());  // "outer"

function show() { return x; }
function caller() {
  const x = "caller";
  return show();       // still "global": show was written in global scope
}
console.log(caller()); // "global"
```

**Shadowing:** an inner variable hides an outer one with the same name.

```javascript
let v = 1;
{
  let v = 2;
  console.log(v); // 2
}
console.log(v);   // 1
```

### Hoisting

**Hoisting:** declarations are processed **before** code runs.

| Declaration           | Hoisted? | Initial value before its line |
|-----------------------|----------|-------------------------------|
| `function f(){}`      | yes      | the full function (usable)    |
| `var x`               | yes      | `undefined`                   |
| `let` / `const`       | yes (but uninitialised) | **TDZ** - `ReferenceError` |
| `class C {}`          | yes (but uninitialised) | **TDZ**                  |
| function expression / arrow assigned to `var` | variable only | `undefined` -> calling gives `TypeError` |

```javascript
console.log(a);          // undefined (var hoisted, not its value)
var a = 5;

// console.log(b);       // ReferenceError: Cannot access 'b' before initialization (TDZ)
let b = 5;

hoisted();               // "works"
function hoisted() { console.log("works"); }

// notYet();             // TypeError: notYet is not a function
var notYet = function () {};
```

- The **Temporal Dead Zone (TDZ)** is the period from entering the scope until the `let`/`const` line executes.
- The classic `var` in loop bug versus `let`:

```javascript
const fns1 = [];
for (var i = 0; i < 3; i++) fns1.push(() => i);
console.log(fns1.map(f => f())); // [3, 3, 3]   (one shared i)

const fns2 = [];
for (let j = 0; j < 3; j++) fns2.push(() => j);
console.log(fns2.map(f => f())); // [0, 1, 2]   (new j per iteration)
```

- A function declaration and a `var` with the same name: the function wins at start; later assignment overwrites.
- `var` at global script level creates a property on `globalThis`; `let`/`const` do not.
- Under the hood: each scope is an **Environment Record**; closures keep a reference to their **outer environment**.
- **Strict mode** (`"use strict"`, automatic in modules and classes) turns silent mistakes into errors: no implicit globals, `this` is `undefined` in plain function calls.

---

## 7. Closures in Depth

A **closure** is a function that **remembers the variables of the scope where it was created**, even after that outer function has finished.

```javascript
function makeCounter() {
  let count = 0;            // private to makeCounter's scope
  return function () {
    count++;
    return count;
  };
}

const c1 = makeCounter();
console.log(c1()); // 1
console.log(c1()); // 2

const c2 = makeCounter();   // independent closure with its own count
console.log(c2()); // 1
```

**What is captured:** the **variables** (bindings), not copies of their values at creation time.

```javascript
function demo() {
  let msg = "before";
  const show = () => msg;
  msg = "after";
  return show();
}
console.log(demo()); // "after"
```

**Use case 1 - Data privacy (encapsulation):**

```javascript
function createAccount(initial) {
  let balance = initial;                       // cannot be accessed directly
  return {
    deposit(n)  { balance += n; return balance; },
    withdraw(n) {
      if (n > balance) throw new Error("Insufficient funds");
      balance -= n;
      return balance;
    },
    get balance() { return balance; },
  };
}
const acct = createAccount(100);
console.log(acct.deposit(50)); // 150
console.log(acct.balance);     // 150
console.log(acct.balance = 0, acct.balance); // 0 150  (no setter, assignment ignored)
```

**Use case 2 - Function factories:**

```javascript
const multiplier = (factor) => (n) => n * factor;
const double = multiplier(2);
const triple = multiplier(3);
console.log(double(5), triple(5)); // 10 15
```

**Use case 3 - Preserving state in callbacks / event handlers:**

```javascript
function delayedGreeting(name, ms) {
  setTimeout(() => console.log(`Hello ${name}`), ms); // closure over name
}
delayedGreeting("Ana", 10);
```

**Use case 4 - `once` and `debounce` helpers:**

```javascript
function once(fn) {
  let done = false, result;
  return function (...args) {
    if (!done) { done = true; result = fn.apply(this, args); }
    return result;
  };
}
const init = once(() => { console.log("init!"); return 42; });
console.log(init()); // logs "init!" then 42
console.log(init()); // 42 (no log)

function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
```

**Closures in loops** (classic interview question):

```javascript
for (var i = 1; i <= 3; i++) {
  setTimeout(() => console.log("var:", i), 0);
}
// var: 4 (printed three times, the shared i is 4 when timers fire)

for (let j = 1; j <= 3; j++) {
  setTimeout(() => console.log("let:", j), 0);
}
// let: 1, let: 2, let: 3

// pre-ES6 fix with an IIFE
for (var k = 1; k <= 3; k++) {
  (function (copy) {
    setTimeout(() => console.log("iife:", copy), 0);
  })(k);
}
// iife: 1, iife: 2, iife: 3
```

**Memory:** a closure keeps the **entire captured environment** alive while the function is reachable. Large captured objects or detached DOM nodes can leak:

```javascript
function leaky() {
  const huge = new Array(1e6).fill("x");
  return () => huge.length;      // keeps 'huge' alive as long as the returned fn lives
}
```

Mitigation: null out references you no longer need (`huge = null`, using `let`), avoid capturing large objects, remove event listeners.

**Module pattern** (pre-ES modules) = IIFE + closure:

```javascript
const Counter = (() => {
  let count = 0;
  const privateLog = () => console.log("count is", count);
  return {
    inc() { count++; privateLog(); },
    reset() { count = 0; },
  };
})();
Counter.inc(); // count is 1
Counter.inc(); // count is 2
```

Modern alternatives for privacy: **private class fields** (`#x`), ES modules (file-scoped variables), `WeakMap`.

**Closures and `this`:** closures capture variables, but `this` is not a variable (except in arrows, which capture it lexically). Use `const self = this` or an arrow function.

---

## 8. IIFE (Immediately Invoked Function Expressions)

An **IIFE** is a function that is **defined and executed at once**. The wrapping parentheses turn the declaration into an expression.

```javascript
(function () {
  console.log("runs immediately");
})();
// runs immediately

(() => {
  console.log("arrow IIFE");
})();
// arrow IIFE
```

Why use them:

1. Create a **private scope** (avoid polluting globals; mainly pre-ES modules).
2. Create **closures** that hold private state (module pattern).
3. Run **one-off initialisation** code.

```javascript
const result = (function (a, b) {
  const secret = 10;           // not visible outside
  return a + b + secret;
})(1, 2);
console.log(result); // 13
```

Alternative syntaxes (the leading operator makes it an expression):

```javascript
(function () { /* ... */ }());     // parentheses wrap the call as well
!function () { /* ... */ }();
void function () { /* ... */ }();
```

- **Async IIFE** - top-level `await` substitute in scripts (not needed in ES modules):

```javascript
(async () => {
  const data = await Promise.resolve("loaded");
  console.log(data); // "loaded"
})();
```

- Use a leading semicolon defensively when concatenating files: `;(function () {})();`.
- Today, **block scope** (`{ let x }`) and **ES modules** replace most IIFE use cases.

```javascript
{
  const temp = 42;       // scoped to the block, no IIFE needed
  console.log(temp);
}
```

---

## 9. Callbacks

A **callback** is a function passed as an argument to another function, to be called later.

```javascript
function greetUser(name, callback) {
  console.log("Hello " + name);
  callback();
}
greetUser("Ana", function () {
  console.log("Callback executed");
});
// Hello Ana
// Callback executed
```

Pass the function itself, not its result:

```javascript
setTimeout(() => console.log("later"), 100);   // correct
// setTimeout(console.log("now"), 100);        // wrong: calls console.log immediately
```

**Synchronous callbacks** run immediately (array methods); **asynchronous callbacks** run later (timers, events, I/O).

```javascript
[1, 2, 3].forEach(n => console.log(n));   // sync

console.log("start");
setTimeout(() => console.log("timeout"), 0);   // async
console.log("end");
// start
// end
// timeout
```

**Error-first callbacks** (Node.js convention): `callback(error, result)`.

```javascript
function readData(id, cb) {
  setTimeout(() => {
    if (id < 0) return cb(new Error("Invalid id"));
    cb(null, { id, name: "item" + id });
  }, 10);
}
readData(1, (err, data) => {
  if (err) return console.error(err.message);
  console.log(data);  // { id: 1, name: 'item1' }
});
```

**Callback hell** (pyramid of doom) makes nested async code hard to read and handle errors in:

```javascript
getUser(1, (e1, user) => {
  getOrders(user.id, (e2, orders) => {
    getItems(orders[0].id, (e3, items) => {
      // ...
    });
  });
});
```

Solutions: named functions, **Promises**, and **async/await**:

```javascript
const wait = (ms) => new Promise(resolve => setTimeout(resolve, ms));

async function run() {
  await wait(10);
  return "done";
}
run().then(console.log);   // "done"
```

Other concerns:

- **Inversion of control:** you trust the other function to call your callback once, with the right args, at the right time.
- Never mix sync and async calling of the same callback ("releasing Zalgo"): always be consistently async.
- Use `util.promisify` (Node.js) to convert error-first callbacks into promises.

---

## 10. Higher-Order Functions

A **higher-order function (HOF)** is a function that **takes** a function as an argument and/or **returns** a function.

```javascript
function repeat(n, action) {
  for (let i = 0; i < n; i++) action(i);
}
repeat(3, i => console.log("run", i));
// run 0
// run 1
// run 2
```

### The built-in array HOFs

```javascript
const people = [
  { name: "Ana", age: 31 },
  { name: "Bo",  age: 17 },
  { name: "Cy",  age: 45 },
];

console.log(people.map(p => p.name));              // ['Ana', 'Bo', 'Cy']
console.log(people.filter(p => p.age >= 18).length); // 2
console.log(people.find(p => p.age > 40));         // { name: 'Cy', age: 45 }
console.log(people.some(p => p.age < 18));         // true
console.log(people.every(p => p.age > 10));        // true
console.log(people.reduce((sum, p) => sum + p.age, 0)); // 93

console.log([...people].sort((a, b) => a.age - b.age).map(p => p.name)); // ['Bo', 'Ana', 'Cy']
```

Chain them:

```javascript
const total = [1, 2, 3, 4, 5, 6]
  .filter(n => n % 2 === 0)
  .map(n => n * n)
  .reduce((a, b) => a + b, 0);
console.log(total); // 56  (4 + 16 + 36)
```

### Writing your own

**Functions that return functions (wrappers/decorators):**

```javascript
function withLogging(fn) {
  return function (...args) {
    console.log(`calling ${fn.name}(${args.join(", ")})`);
    const result = fn.apply(this, args);
    console.log(`=> ${result}`);
    return result;
  };
}
function add(a, b) { return a + b; }
const loggedAdd = withLogging(add);
loggedAdd(2, 3);
// calling add(2, 3)
// => 5

const negate = (pred) => (...args) => !pred(...args);
const isEven = n => n % 2 === 0;
console.log([1, 2, 3, 4].filter(negate(isEven))); // [1, 3]
```

**Implementing `map` and `reduce` yourself:**

```javascript
const myMap = (arr, fn) => {
  const out = [];
  for (let i = 0; i < arr.length; i++) out.push(fn(arr[i], i, arr));
  return out;
};
const myReduce = (arr, fn, init) => {
  let acc = init;
  for (const x of arr) acc = fn(acc, x);
  return acc;
};
console.log(myMap([1, 2, 3], x => x + 1));          // [2, 3, 4]
console.log(myReduce([1, 2, 3], (a, b) => a + b, 0)); // 6
```

**Common pitfall - `parseInt` with `map`:**

```javascript
console.log(["1", "2", "3"].map(parseInt));          // [1, NaN, NaN]  (index is passed as radix)
console.log(["1", "2", "3"].map(s => parseInt(s, 10))); // [1, 2, 3]
console.log(["1", "2", "3"].map(Number));            // [1, 2, 3]
```

More modern helpers: `flatMap`, `Object.entries/fromEntries`, `Array.prototype.toSorted` (ES2023, non-mutating), `Object.groupBy` (ES2024).

---

## 11. `this` Binding Rules, `call`, `apply`, `bind`

`this` is a special keyword whose value depends on **how the function is called** (not where it is defined) - except for arrow functions.

```javascript
const person = {
  name: "Ana",
  hello() { return "Hi, I am " + this.name; },
};
console.log(person.hello()); // "Hi, I am Ana"   (this = person)
```

### The four binding rules (plus arrows)

Priority from highest to lowest:

| # | Rule | Call form | `this` is |
|---|------|-----------|-----------|
| 1 | **`new` binding** | `new Foo()` | the newly created object |
| 2 | **Explicit binding** | `fn.call(obj)`, `fn.apply(obj)`, `fn.bind(obj)()` | `obj` |
| 3 | **Implicit binding** | `obj.fn()` | `obj` (object left of the dot) |
| 4 | **Default binding** | `fn()` | `globalThis` (sloppy) or `undefined` (strict / modules / classes) |
| - | **Arrow function** | any | `this` of the enclosing scope (lexical, cannot be changed) |

```javascript
"use strict";
function whoAmI() { return this; }

console.log(whoAmI());                    // undefined (default binding, strict)
const o = { whoAmI };
console.log(o.whoAmI() === o);            // true      (implicit)
console.log(whoAmI.call(42));             // 42        (explicit; strict keeps primitives)
function Foo() { this.created = true; }
console.log(new Foo());                   // Foo { created: true }  (new)
```

**Losing `this` (the most common bug):**

```javascript
const user = {
  name: "Ana",
  greet() { return `Hi ${this.name}`; },
};
const fn = user.greet;                   // detached from the object
// fn();                                 // TypeError (strict) / "Hi undefined" (sloppy)
console.log(user.greet());               // "Hi Ana"

setTimeout(user.greet, 0);               // loses this
setTimeout(() => user.greet(), 0);       // fix 1: wrapper arrow
setTimeout(user.greet.bind(user), 0);    // fix 2: bind
```

### `call`, `apply`, `bind`

| Method | Calls now? | Arguments | Returns |
|--------|-----------|-----------|---------|
| `fn.call(thisArg, a, b)` | yes | listed individually | function result |
| `fn.apply(thisArg, [a, b])` | yes | as an array | function result |
| `fn.bind(thisArg, a)` | no | partial arguments pre-filled | **new bound function** |

```javascript
function intro(greeting, punct) {
  return `${greeting}, I am ${this.name}${punct}`;
}
const ana = { name: "Ana" };

console.log(intro.call(ana, "Hello", "!"));     // "Hello, I am Ana!"
console.log(intro.apply(ana, ["Hi", "."]));     // "Hi, I am Ana."

const boundIntro = intro.bind(ana, "Hey");      // partial application
console.log(boundIntro("?"));                   // "Hey, I am Ana?"
```

Borrowing methods:

```javascript
const nums = [5, 1, 9];
console.log(Math.max.apply(null, nums));   // 9   (modern: Math.max(...nums))

function listArgs() {
  return Array.prototype.map.call(arguments, x => x * 2);
}
console.log(listArgs(1, 2, 3)); // [2, 4, 6]
```

- **`bind` is permanent:** a bound function ignores later `call`/`apply`/`bind` for `this` (but `new` on a bound function still creates a new object and ignores the bound `this`).

```javascript
function who() { return this.name; }
const b1 = who.bind({ name: "first" });
console.log(b1.call({ name: "second" })); // "first"
```

- **Sloppy-mode boxing:** `fn.call(5)` makes `this` a `Number` object; `call(null)` / `call(undefined)` gives `globalThis`. In strict mode they stay as given.
- **Callbacks in `forEach`/`map`** accept an optional `thisArg` as the second parameter:

```javascript
const counter = { step: 2, scale(n) { return n * this.step; } };
console.log([1, 2, 3].map(counter.scale, counter)); // [2, 4, 6]
```

- **Classes:** methods are not auto-bound; extracted methods lose `this` (class bodies are strict, so it is `undefined`).

```javascript
class Logger {
  prefix = "[log]";
  log = (m) => console.log(this.prefix, m);   // bound via arrow field
  plain(m) { console.log(this.prefix, m); }   // not bound
}
const { log, plain } = new Logger();
log("works");                                  // [log] works
// plain("breaks");                            // TypeError: Cannot read properties of undefined
```

- **Event handlers:** in `addEventListener("click", function () {})`, `this` is the element; in arrows it is lexical.
- A minimal `bind` polyfill:

```javascript
Function.prototype.myBind = function (ctx, ...preset) {
  const fn = this;
  return function (...later) {
    return fn.apply(ctx, [...preset, ...later]);
  };
};
console.log(intro.myBind(ana, "Yo")("~")); // "Yo, I am Ana~"
```

- **Optional chaining and method calls:** `obj.method?.()` keeps `this = obj`, but `(obj.method)()` also keeps it while `(0, obj.method)()` does not.

---

## 12. Currying & Partial Application

**Currying** transforms a function that takes multiple arguments into a chain of functions that each take **one** argument: `f(a, b, c)` becomes `f(a)(b)(c)`.

```javascript
const add = (a) => (b) => a + b;
console.log(add(2)(3)); // 5

const add10 = add(10);
console.log(add10(5));  // 15
```

**Partial application** fixes **some** arguments now and supplies the rest later (not necessarily one at a time). `bind` does it natively.

```javascript
const partial = (fn, ...preset) => (...later) => fn(...preset, ...later);

const volume = (l, w, h) => l * w * h;
const withBase = partial(volume, 2, 3);
console.log(withBase(4)); // 24

// bind version
const withBase2 = volume.bind(null, 2, 3);
console.log(withBase2(5)); // 30
```

**Generic `curry`:**

```javascript
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return (...more) => curried.apply(this, [...args, ...more]);
  };
}

const sum3 = (a, b, c) => a + b + c;
const c = curry(sum3);
console.log(c(1)(2)(3));   // 6
console.log(c(1, 2)(3));   // 6
console.log(c(1)(2, 3));   // 6
console.log(c(1, 2, 3));   // 6
```

- `curry` relies on `fn.length`; it does not work with default/rest parameters (they are not counted).
- **Practical uses:** configuration reuse, point-free pipelines, event handlers.

```javascript
const log = curry((level, ts, msg) => `[${level}] ${ts}: ${msg}`);
const error = log("ERROR");
const errorNow = error("12:00");
console.log(errorNow("disk full")); // "[ERROR] 12:00: disk full"

const prop = (key) => (obj) => obj[key];
const users = [{ name: "Ana" }, { name: "Bo" }];
console.log(users.map(prop("name"))); // ['Ana', 'Bo']

const by = (key) => (a, b) => (a[key] > b[key]) - (a[key] < b[key]);
console.log([{ n: 3 }, { n: 1 }, { n: 2 }].sort(by("n"))); // [ { n: 1 }, { n: 2 }, { n: 3 } ]
```

- Currying works best when **data comes last** (so the configuration arguments come first). That is why library functions like Ramda's are data-last.
- **Currying vs partial:** curried functions always take unary steps; partial application takes any number of arguments.

---

## 13. Recursion

A **recursive** function calls **itself**. It needs:

1. a **base case** (stops the recursion),
2. a **recursive case** that moves toward the base case.

```javascript
function factorial(n) {
  if (n <= 1) return 1;          // base case
  return n * factorial(n - 1);   // recursive case
}
console.log(factorial(5)); // 120

function countdown(n) {
  if (n === 0) { console.log("Liftoff!"); return; }
  console.log(n);
  countdown(n - 1);
}
countdown(3);
// 3
// 2
// 1
// Liftoff!
```

Naturally recursive problems: trees, nested structures, divide and conquer.

```javascript
// sum of a nested array
const deepSum = (arr) =>
  arr.reduce((t, x) => t + (Array.isArray(x) ? deepSum(x) : x), 0);
console.log(deepSum([1, [2, [3, 4]], 5])); // 15

// flatten (built in: arr.flat(Infinity))
const flatten = (arr) =>
  arr.flatMap(x => Array.isArray(x) ? flatten(x) : x);
console.log(flatten([1, [2, [3, [4]]]])); // [1, 2, 3, 4]

// walk a tree
const tree = { v: 1, children: [{ v: 2, children: [] }, { v: 3, children: [{ v: 4, children: [] }] }] };
const values = (n) => [n.v, ...n.children.flatMap(values)];
console.log(values(tree)); // [1, 2, 3, 4]
```

**Naive Fibonacci** is exponential `O(2^n)`; fix with memoization (section 16):

```javascript
const fib = (n) => (n < 2 ? n : fib(n - 1) + fib(n - 2));
console.log(fib(10)); // 55
```

**Stack overflow:** every call uses a stack frame. Very deep recursion throws `RangeError: Maximum call stack size exceeded` (typically around 10,000 - 12,000 frames in V8, varies).

```javascript
function forever(n) { return forever(n + 1); }
try { forever(0); } catch (e) { console.log(e instanceof RangeError); } // true
```

**Tail recursion:** the recursive call is the **last** operation. ES2015 specifies tail-call optimisation, but only Safari (JavaScriptCore) implements it, so **do not rely on it**.

```javascript
const sumTo = (n, acc = 0) => (n === 0 ? acc : sumTo(n - 1, acc + n));
console.log(sumTo(100)); // 5050
```

**Convert to a loop** (safe for large input) or use a **trampoline**:

```javascript
const sumLoop = (n) => { let s = 0; for (let i = 1; i <= n; i++) s += i; return s; };
console.log(sumLoop(1e6)); // 500000500000

const trampoline = (fn) => (...args) => {
  let result = fn(...args);
  while (typeof result === "function") result = result();
  return result;
};
const sumT = trampoline(function s(n, acc = 0) {
  return n === 0 ? acc : () => s(n - 1, acc + n);
});
console.log(sumT(100000)); // 5000050000
```

**Mutual recursion:**

```javascript
const isEven = (n) => (n === 0 ? true : isOdd(n - 1));
const isOdd  = (n) => (n === 0 ? false : isEven(n - 1));
console.log(isEven(10)); // true
```

---

## 14. Pure Functions & Side Effects

A **pure function**:

1. always returns the **same output for the same input**, and
2. has **no side effects** (does not change anything outside itself).

```javascript
// pure
const add = (a, b) => a + b;

// impure: depends on external state and modifies it
let total = 0;
function addToTotal(n) { total += n; return total; }
```

**Side effects** include: mutating arguments or outer variables, I/O (`console.log`, network, files, DOM), randomness (`Math.random`), time (`Date.now`), throwing exceptions.

```javascript
// impure: mutates its argument
function addItemBad(cart, item) { cart.push(item); return cart; }

// pure: returns a new array
const addItem = (cart, item) => [...cart, item];

const cart = ["apple"];
const next = addItem(cart, "pear");
console.log(cart);  // ['apple']
console.log(next);  // ['apple', 'pear']
```

Benefits: easier to **test**, **cache** (memoize), **parallelise**, and **reason about**.

Prefer non-mutating array methods:

| Mutating (avoid in pure code) | Non-mutating alternative |
|-------------------------------|--------------------------|
| `push`, `pop`, `shift`, `unshift` | spread / `concat` |
| `splice`                      | `slice` + spread, `toSpliced` (ES2023) |
| `sort`, `reverse`             | `toSorted`, `toReversed` (ES2023) |
| `arr[i] = x`                  | `with(i, x)` (ES2023), `map` |

- **Referential transparency:** a call can be replaced by its result without changing the program.
- **Shallow immutability:** `Object.freeze` freezes one level only. Use a deep freeze or immutable libraries (Immer) for nested state.

```javascript
const state = Object.freeze({ user: { name: "Ana" }, n: 1 });
state.n = 2;                 // ignored (TypeError in strict mode)
state.user.name = "Bo";      // allowed: nested object not frozen
console.log(state);          // { user: { name: 'Bo' }, n: 1 }
```

- Real programs need side effects: the goal is to **isolate** them at the edges (functional core, imperative shell).
- Dependency injection keeps impure things testable:

```javascript
const makeId = (now = Date.now, rand = Math.random) => `${now()}-${rand()}`;
console.log(makeId(() => 1000, () => 0.5)); // "1000-0.5"
```

---

## 15. Generators (Pointer)

A **generator function** (`function*`) can **pause** with `yield` and **resume** later, producing a sequence of values lazily. It returns an iterator object.

```javascript
function* count(limit) {
  for (let i = 1; i <= limit; i++) yield i;
}

const it = count(3);
console.log(it.next());   // { value: 1, done: false }
console.log(it.next());   // { value: 2, done: false }
console.log(it.next());   // { value: 3, done: false }
console.log(it.next());   // { value: undefined, done: true }

console.log([...count(4)]); // [1, 2, 3, 4]
```

Quick facts:

- `yield` pauses; `next(value)` resumes (and can send a value **into** the generator).
- `yield*` delegates to another iterable/generator.
- Great for **lazy/infinite sequences**, custom iteration (`[Symbol.iterator]`), and the foundation of **async iteration** (`async function*`, `for await...of`).
- See the dedicated iterators & generators note for full coverage.

```javascript
function* naturals() { let n = 1; while (true) yield n++; }
const firstFive = [];
for (const n of naturals()) { if (n > 5) break; firstFive.push(n); }
console.log(firstFive); // [1, 2, 3, 4, 5]
```

---

## 16. Memoization

**Memoization** caches the result of a function for given arguments, so repeated calls return the stored value instead of recomputing. Works only for **pure** functions.

```javascript
const cache = {};
function slowSquare(n) {
  if (n in cache) return cache[n];
  console.log("computing", n);
  return (cache[n] = n * n);
}
console.log(slowSquare(4)); // logs "computing 4" then 16
console.log(slowSquare(4)); // 16 (from cache)
```

A reusable `memoize` using a **closure** and a `Map`:

```javascript
function memoize(fn) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

const slowAdd = (a, b) => { console.log("work"); return a + b; };
const fastAdd = memoize(slowAdd);
console.log(fastAdd(1, 2)); // logs "work" then 3
console.log(fastAdd(1, 2)); // 3
```

Memoized Fibonacci:

```javascript
const fib = memoize((n) => (n < 2 ? n : fib(n - 1) + fib(n - 2)));
console.log(fib(50)); // 12586269025  (instant; naive version would take very long)
```

- `JSON.stringify` keys fail for functions, `undefined`, cyclic objects, and treat `{a:1,b:2}` and `{b:2,a:1}` differently. Provide a custom `keyFn` for such cases.
- For **object arguments** use a `WeakMap` so cached entries can be garbage collected:

```javascript
function memoizeByRef(fn) {
  const cache = new WeakMap();
  return (obj) => {
    if (!cache.has(obj)) cache.set(obj, fn(obj));
    return cache.get(obj);
  };
}
const sizeOf = memoizeByRef((o) => { console.log("scan"); return Object.keys(o).length; });
const data = { a: 1, b: 2 };
console.log(sizeOf(data)); // logs "scan" then 2
console.log(sizeOf(data)); // 2
```

- **Unbounded caches leak memory:** add an LRU/size limit or TTL.
- **Async memoization:** cache the **promise**, so concurrent callers share one request.

```javascript
const memoAsync = (fn) => {
  const cache = new Map();
  return (key) => {
    if (!cache.has(key)) cache.set(key, fn(key));
    return cache.get(key);
  };
};
```

- Memoization trades **memory for time**. It is pointless for cheap functions or functions rarely called with repeated input.

---

## 17. Function Composition

**Composition** combines small functions into a bigger one, feeding the output of one into the next.

```javascript
const trim  = (s) => s.trim();
const upper = (s) => s.toUpperCase();
const exclaim = (s) => s + "!";

console.log(exclaim(upper(trim("  hello  ")))); // "HELLO!"
```

**`compose`** runs **right to left**; **`pipe`** runs **left to right** (easier to read).

```javascript
const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);
const pipe    = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);

const shout = compose(exclaim, upper, trim);
const shout2 = pipe(trim, upper, exclaim);
console.log(shout("  hi  "));   // "HI!"
console.log(shout2("  hi  "));  // "HI!"
```

Works best with **unary** (one-argument) functions, which is why currying helps:

```javascript
const add = (a) => (b) => a + b;
const mul = (a) => (b) => a * b;

const calc = pipe(add(1), mul(10), add(5));   // ((x + 1) * 10) + 5
console.log(calc(2)); // 35
```

- **Async pipe** (each step may return a promise):

```javascript
const pipeAsync = (...fns) => (x) =>
  fns.reduce((p, fn) => p.then(fn), Promise.resolve(x));

const fetchUser = async (id) => ({ id, name: "Ana" });
const getName   = (u) => u.name;
const shoutAsync = pipeAsync(fetchUser, getName, upper);
shoutAsync(1).then(console.log); // "ANA"
```

- **Point-free style:** defining functions without mentioning their arguments. Use it when it improves clarity, not as a goal.

```javascript
const words = (s) => s.split(" ");
const countWords = pipe(words, (a) => a.length);
console.log(countWords("one two three")); // 3
```

- **Debugging a pipeline** with a `tap` helper:

```javascript
const tap = (fn) => (x) => { fn(x); return x; };
const traced = pipe(
  trim,
  tap((v) => console.log("after trim:", v)),
  upper,
);
console.log(traced("  go ")); // logs "after trim: go" then "GO"
```

- Composition + currying + pure functions are the core of **functional programming** in JavaScript. A proposal for a native **pipeline operator** (`|>`) exists but is not yet standard.
- Method chaining (`arr.filter().map()`) is also a form of composition for arrays.

---

## Quick Cheat Sheet

| Topic | Remember |
|-------|----------|
| Declaration | `function f() {}` - fully hoisted |
| Expression | `const f = function () {}` - not usable before the line (TDZ) |
| Arrow | `(a, b) => a + b`; lexical `this`; no `arguments`, not constructible |
| Return object from arrow | `() => ({ k: v })` |
| Defaults | apply only for `undefined`; evaluated each call; can use earlier params |
| Rest vs spread | rest collects (`function f(...a)`), spread expands (`f(...arr)`) |
| `arguments` | array-like, not in arrows; prefer rest |
| `fn.length` | params before first default/rest |
| Return | no `return` -> `undefined`; never break line after `return` |
| Scope | global / function / block / module; lexical (decided where written) |
| Hoisting | function declarations: yes; `var`: `undefined`; `let`/`const`/`class`: TDZ |
| Closure | function + remembered outer variables; captures variables, not values |
| `var` in loops | one shared binding; `let` creates one per iteration |
| IIFE | `(() => { ... })()` - private scope; replaced by blocks/modules |
| Callback | function passed to be called later; sync (`map`) or async (`setTimeout`) |
| HOF | takes and/or returns functions (`map`, `filter`, `reduce`, decorators) |
| `this` priority | `new` > `call/apply/bind` > `obj.fn()` > default (`globalThis`/`undefined`) |
| `call` / `apply` / `bind` | call now (args list) / call now (args array) / return new function |
| Arrow `this` | fixed lexically; cannot be rebound |
| Currying | `f(a)(b)(c)`; partial application fixes some args |
| Recursion | base case + progress; beware stack depth; no reliable TCO |
| Pure function | same input -> same output, no side effects |
| Generator | `function*` + `yield` + `.next()`; lazy sequences |
| Memoize | cache by args (`Map`); only for pure functions; limit cache size |
| Compose / pipe | right-to-left / left-to-right combination of unary functions |

---

## Practice Questions

**Q1.** What is printed?
```javascript
console.log(typeof a, typeof b);
function a() {}
var b = function () {};
```
<details><summary>Answer</summary>

`"function" "undefined"`. The declaration `a` is fully hoisted; `var b` is hoisted with value `undefined` until its assignment line runs.
</details>

**Q2.** Why does this arrow function return `undefined`, and how do you fix it?
```javascript
const make = (n) => { value: n };
```
<details><summary>Answer</summary>

The braces are parsed as a function **block** with a label `value:`, not an object. Wrap the object in parentheses: `const make = (n) => ({ value: n });`.
</details>

**Q3.** What does each call return?
```javascript
function f(a, b = a * 2, c = 5) { return [a, b, c]; }
f(1);
f(1, undefined, 9);
f(1, null);
```
<details><summary>Answer</summary>

`[1, 2, 5]`, `[1, 2, 9]`, `[1, null, 5]`. Defaults trigger only for `undefined`; `null` is kept.
</details>

**Q4.** Predict the output:
```javascript
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0);
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j), 0);
```
<details><summary>Answer</summary>

`3 3 3 0 1 2`. `var` has one shared binding which equals `3` when the timers run; `let` creates a fresh binding per iteration.
</details>

**Q5.** Write `makeCounter()` returning an object with `inc()`, `dec()`, and `value()` where the count cannot be modified directly.
<details><summary>Answer</summary>

```javascript
function makeCounter(start = 0) {
  let count = start;
  return {
    inc: () => ++count,
    dec: () => --count,
    value: () => count,
  };
}
const c = makeCounter();
c.inc(); c.inc(); c.dec();
console.log(c.value()); // 1
```
The variable `count` lives in the closure and is not reachable from outside.
</details>

**Q6.** What does `this` refer to in each call (strict mode)?
```javascript
"use strict";
const o = { name: "o", f() { return this; }, g: () => this };
const f = o.f;
// A: o.f()
// B: f()
// C: o.g()
// D: f.call(5)
```
<details><summary>Answer</summary>

A: `o` (implicit binding). B: `undefined` (default binding in strict mode). C: the outer/module-level `this` (not `o`; arrows are lexical; `undefined` in an ES module, `{}`/`module.exports` in CommonJS). D: `5` (explicit binding, no boxing in strict mode).
</details>

**Q7.** Fix the bug so `this.name` works inside the timeout in two different ways:
```javascript
const p = { name: "Ana", later() { setTimeout(function () { console.log(this.name); }, 0); } };
```
<details><summary>Answer</summary>

```javascript
// 1: arrow function (lexical this)
later() { setTimeout(() => console.log(this.name), 0); }

// 2: bind
later() { setTimeout(function () { console.log(this.name); }.bind(this), 0); }
```
Both log `"Ana"`.
</details>

**Q8.** Implement `curry` so that `curry((a, b, c) => a + b + c)(1)(2)(3)` is `6` and `(1, 2)(3)` also works.
<details><summary>Answer</summary>

```javascript
const curry = (fn) => function curried(...args) {
  return args.length >= fn.length
    ? fn(...args)
    : (...more) => curried(...args, ...more);
};
console.log(curry((a, b, c) => a + b + c)(1, 2)(3)); // 6
```
</details>

**Q9.** Why is `["1", "2", "3"].map(parseInt)` equal to `[1, NaN, NaN]`, and what is the fix?
<details><summary>Answer</summary>

`map` passes `(value, index, array)`, so `parseInt` receives the **index as the radix**: `parseInt("1", 0)` -> `1` (radix 0 treated as 10), `parseInt("2", 1)` -> `NaN` (invalid radix), `parseInt("3", 2)` -> `NaN` (3 is not a binary digit). Fix: `.map(Number)` or `.map(s => parseInt(s, 10))`.
</details>

**Q10.** Write `memoize` and `pipe`, then use them so that `slowSquare` runs only once per input.
<details><summary>Answer</summary>

```javascript
const memoize = (fn, cache = new Map()) => (x) => {
  if (!cache.has(x)) cache.set(x, fn(x));
  return cache.get(x);
};
const pipe = (...fns) => (x) => fns.reduce((acc, f) => f(acc), x);

let runs = 0;
const slowSquare = memoize((n) => { runs++; return n * n; });
const compute = pipe(slowSquare, (n) => n + 1);

console.log(compute(4), compute(4)); // 17 17
console.log(runs);                   // 1
```
</details>
