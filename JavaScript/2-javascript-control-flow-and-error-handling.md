# JavaScript Control Flow & Error Handling
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Block Statement](#1-block-statement)
2. [Conditional Statements (`if...else`)](#2-conditional-statements-ifelse)
3. [Truthy and Falsy Values](#3-truthy-and-falsy-values)
4. [The `switch` Statement](#4-the-switch-statement)
5. [Throwing Exceptions (`throw`)](#5-throwing-exceptions-throw)
6. [`try...catch`](#6-trycatch)
7. [The `finally` Block](#7-the-finally-block)
8. [Error Objects & Built-in Error Types](#8-error-objects--built-in-error-types)
9. [Custom Errors, `cause` & Rethrowing](#9-custom-errors-cause--rethrowing)
10. [Asynchronous Errors (Promises & `async`/`await`)](#10-asynchronous-errors-promises--asyncawait)
11. [Quick Cheat Sheet](#quick-cheat-sheet)
12. [Practice Questions](#practice-questions)

---

## 1. Block Statement

JavaScript has a compact set of control flow statements. Statements are separated by semicolons (`;`), and **any expression is also a statement**.

A **block** groups statements with curly braces `{ }`. It is most often used with `if`, `for` and `while`.

```js
let x = 0;
while (x < 10) {
  x++;
}
console.log(x); // 10
```

> **Gotcha:** `var` is **not block-scoped**: it is scoped to the function/script, so effects persist after the block. Use `let` or `const`.

```js
var x = 1;
{
  var x = 2;   // same variable!
}
console.log(x); // 2  (would be 1 in C or Java)

let y = 1;
{
  let y = 2;   // a new, separate variable
}
console.log(y); // 1
```

- A bare block can be labelled and exited early with `break label` (see the Loops note).
- A block creates a fresh lexical scope each time it runs, which is why `let` in a loop body gives every iteration its own variable (important for closures).
- A statement beginning with `{` is a block, not an object literal: `{ a: 1 }` is a block with a label `a`.

---

## 2. Conditional Statements (`if...else`)

```js
if (condition1) {
  statement1;
} else if (condition2) {
  statement2;
} else {
  statementLast;
}
```

- Only the **first** true condition runs; the rest are skipped.
- `else if` is optional and repeatable; `else` is optional and handles everything else.

```js
const score = 72;
if (score >= 90) {
  console.log("A");
} else if (score >= 70) {
  console.log("B");
} else {
  console.log("C");
}
// B
```

**Best practices**

- Always use block statements `{ }`, especially when nesting.
- Avoid assignments as conditions (`if (x = y)`); if you really mean it, wrap in extra parentheses: `if ((m = re.exec(s)))`.

```js
let x = 0;
if (x = 5) {              // assignment, not comparison! always truthy here
  console.log("runs", x); // runs 5
}
```

- An `else` belongs to the **nearest** `if` (the "dangling else"). Braces prevent mistakes:

```js
if (true)
  if (false) console.log("inner");
  else console.log("belongs to the inner if");
// belongs to the inner if
```

- **Ternary operator** for expressions: `condition ? a : b`.

```js
const age = 20;
const label = age >= 18 ? "adult" : "minor";
console.log(label); // adult
```

- **Guard clauses** (early `return`) flatten nested ifs:

```js
function area(w, h) {
  if (typeof w !== "number" || typeof h !== "number") return NaN;
  if (w < 0 || h < 0) return NaN;
  return w * h;
}
console.log(area(2, 3));   // 6
console.log(area("2", 3)); // NaN
```

- Short-circuit operators can replace small `if`s, but keep readability first:

```js
const user = { name: "Ann" };
user.name && console.log(user.name); // Ann
const displayName = user.nick ?? user.name ?? "Anonymous";
console.log(displayName);            // Ann
```

- Replace long `if / else if` chains over one value with a **lookup table**:

```js
const handlers = {
  add: (a, b) => a + b,
  sub: (a, b) => a - b,
};
const op = "sub";
console.log((handlers[op] ?? (() => NaN))(5, 3)); // 2
```

- Use `Object.hasOwn(handlers, op)` rather than `op in handlers` when `op` is user input, to avoid inherited keys like `"toString"`.

---

## 3. Truthy and Falsy Values

In a condition, any value is converted to a Boolean. These evaluate to **`false`** (they are *falsy*):

| Value | Note |
|---|---|
| `false` | |
| `undefined` | |
| `null` | |
| `0` | also `-0` |
| `NaN` | |
| `""` (empty string) | also `''` (and an empty template literal) |
| `0n` | BigInt zero |

**Everything else is truthy**, including all objects.

```js
console.log(Boolean("0"));     // true   (non-empty string)
console.log(Boolean("false")); // true
console.log(Boolean([]));      // true   (empty array)
console.log(Boolean({}));      // true
console.log(Boolean(-1));      // true
console.log(Boolean(0));       // false
```

Beware the `Boolean` **object**: any object is truthy, even `new Boolean(false)`.

```js
const b = new Boolean(false);
if (b) { console.log("runs: object is truthy"); } // runs: object is truthy
if (b == true) { console.log("never"); }          // does NOT run (false == true is false)
```

Truthiness is not equality:

```js
if ([]) console.log("[] is truthy");     // [] is truthy
console.log([] == false);                // true
console.log(!![] , !!"");                // true false
```

Typical bug: treating `0` or `""` as "missing".

```js
function setPort(port) {
  port = port || 3000;      // BUG: setPort(0) gives 3000
  return port;
}
console.log(setPort(0));    // 3000

function setPortFixed(port) {
  return port ?? 3000;
}
console.log(setPortFixed(0)); // 0
```

- `!!value` and `Boolean(value)` are equivalent conversions.
- The legacy `document.all` is an object that is falsy (`typeof` is `"undefined"`) - a spec quirk for old-browser compatibility.
- Conditions use the abstract operation **ToBoolean**; `==` uses different rules, so `if (x)` and `if (x == true)` can disagree:

```js
console.log("2" == true);  // false  ("2" -> 2, true -> 1)
if ("2") console.log("still truthy"); // still truthy
```

---

## 4. The `switch` Statement

```js
switch (expression) {
  case label1:
    statements1;
    break;
  case label2:
    statements2;
    break;
  default:
    statementsDefault;
}
```

- Matches the expression to a `case` label and runs its statements.
- No match -> runs `default` (if present); otherwise continues after the `switch`.
- `default` is conventionally last, but does not have to be.
- **`break`** exits the `switch`. **If omitted, execution falls through** to the next `case`.

```js
const day = 3;
switch (day) {
  case 1:
    console.log("Mon");
    break;
  case 3:
    console.log("Wed");
    break;
  default:
    console.log("Other");
}
// Wed
```

### Pitfalls

1. **Fall-through** when `break` is forgotten:

```js
switch (1) {
  case 1:
    console.log("one");
  case 2:
    console.log("two");   // also runs!
    break;
  case 3:
    console.log("three");
}
// one
// two
```

2. Matching uses **strict equality (`===`)**, so no type coercion:

```js
switch ("1") {
  case 1:
    console.log("number");
    break;
  default:
    console.log("no match"); // no match
}
```

3. **Grouping cases** is the intentional use of fall-through:

```js
const month = "feb";
switch (month) {
  case "jan":
  case "feb":
  case "dec":
    console.log("winter"); // winter
    break;
  default:
    console.log("other");
}
```

4. All `case` clauses share **one block scope**. Declaring `let` / `const` directly in a case can clash or hit the TDZ; add braces:

```js
switch (2) {
  case 1: {
    const msg = "one";
    console.log(msg);
    break;
  }
  case 2: {
    const msg = "two";   // OK: separate block
    console.log(msg);    // two
    break;
  }
}
```

- `switch (true)` lets you use ranges (cases are compared with `=== true`, so each must evaluate to exactly `true`):

```js
const n = 15;
switch (true) {
  case n < 10:
    console.log("small");
    break;
  case n < 20:
    console.log("medium"); // medium
    break;
  default:
    console.log("large");
}
```

- `default` in the middle still only runs when **no** case matches, but fall-through continues in source order:

```js
switch (9) {
  default:
    console.log("default");  // default
  case 1:
    console.log("one");      // one  (fall-through from default)
}
```

- `case` expressions are evaluated **in order, lazily**, so they may contain function calls (side effects included). `NaN` never matches any case (`NaN !== NaN`).
- Alternatives: object lookup tables, `Map`, polymorphism, or a function with `return` in each case (no `break` needed).

```js
function dayName(d) {
  switch (d) {
    case 0: return "Sun";
    case 6: return "Sat";
    default: return "Weekday";
  }
}
console.log(dayName(6)); // Sat
```

---

## 5. Throwing Exceptions (`throw`)

`throw` raises an exception and stops normal execution until a `catch` handles it. You can throw **any expression** (string, number, boolean, object):

```js
// throw "Error2";   // String
// throw 42;         // Number
// throw true;       // Boolean
throw new Error("Invalid month code"); // best: an Error object
```

Better to throw dedicated types: **ECMAScript exceptions** (e.g. `Error`) or **`DOMException`**.

- Throwing an `Error` captures a **stack trace** (`e.stack`), which strings and numbers do not give you.
- Validate inputs and throw early:

```js
function getMonthName(mo) {
  const months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];
  if (mo < 1 || mo > 12) {
    throw new RangeError("Invalid month code: " + mo);
  }
  return months[mo - 1];
}
console.log(getMonthName(2)); // Feb
```

- `throw` is a **statement**, not an expression, so it cannot appear inside e.g. `a ?? throw ...` (a "throw expressions" proposal exists). Use a helper function:

```js
const fail = (msg) => { throw new Error(msg); };
const input = null;
try {
  const value = input ?? fail("input is required");
  console.log(value);
} catch (e) {
  console.log(e.message); // input is required
}
```

- Throwing non-`Error` values makes debugging and `instanceof` checks harder; linters (`no-throw-literal`) flag it.
- Uncaught exceptions: browsers log them and fire a global `error` event (`window.onerror`); Node.js crashes the process unless `process.on("uncaughtException")` is used (as a last resort only).

---

## 6. `try...catch`

- **`try`** block: statements to attempt.
- **`catch`** block: runs if an exception is thrown in `try` (or in any function called from it); skipped otherwise.

```js
let monthName;
try {
  monthName = getMonthName(15);   // throws (see section 5)
} catch (e) {
  monthName = "unknown";
  console.error(e.message);       // Invalid month code: 15
}
console.log(monthName);           // unknown
```

### The catch binding

```js
catch (exception) {
  statements
}
```

- The identifier holds the thrown value and exists **only within the `catch` block**.
- Use **`console.error()`** (not `console.log()`) for logging errors; it goes to the error stream and is highlighted in tools.
- **Optional catch binding (ES2019):** omit the parameter when you do not need it.

```js
function parseJSON(text) {
  try {
    return JSON.parse(text);
  } catch {              // no (e) needed
    return null;
  }
}
console.log(parseJSON('{"a":1}')); // { a: 1 }
console.log(parseJSON("{bad"));    // null
```

- `catch (e)` can use destructuring: `catch ({ name, message }) { ... }`.

- **Only synchronous code** inside `try` is protected. Callbacks that run later are *not* caught (see section 10).
- **Selective catching**: handle expected errors, rethrow the rest.

```js
function safeParse(text) {
  try {
    return JSON.parse(text);
  } catch (e) {
    if (e instanceof SyntaxError) return undefined; // expected
    throw e;                                          // unexpected: let it bubble up
  }
}
console.log(safeParse("oops")); // undefined
```

- **Nesting**: an inner `try` without a `catch` **must** have a `finally`. If the inner block throws, the enclosing `try...catch`'s `catch` block is then checked for a match.

```js
try {
  try {
    throw new Error("inner problem");
  } finally {
    console.log("inner cleanup");
  }
} catch (e) {
  console.log("outer caught:", e.message);
}
// inner cleanup
// outer caught: inner problem
```

- `try/catch` has no meaningful performance cost in modern engines, but avoid using exceptions for normal control flow (e.g. as a replacement for `if`).

---

## 7. The `finally` Block

- Runs **whether or not an exception is thrown**, even if no `catch` handles it.
- Ideal for releasing resources (closing files, connections, timers, spinners).

```js
openMyFile();
try {
  writeMyFile(theData);
} catch (e) {
  handleError(e);
} finally {
  closeMyFile(); // always runs
}
```

(`openMyFile`, `writeMyFile`, `handleError` and `closeMyFile` stand for your own functions.)

### `finally` and `return`

`finally` runs **before** the function actually returns, even after a `return` in `try`:

```js
function g() {
  try {
    return "from try";
  } finally {
    console.log("cleanup runs first");
  }
}
console.log(g());
// cleanup runs first
// from try
```

> **Gotcha:** A `return` in `finally` **overrides** any `return` or `throw` from `try` / `catch`.

```js
function f() {
  try {
    throw "bogus";
  } catch (e) {
    throw e;          // suspended...
  } finally {
    return false;     // ...and overwritten by this
  }
}
console.log(f()); // false (the throw is swallowed)
```

- A `throw` in `finally` replaces the original exception (the original is lost). Avoid `return`, `break`, `continue` or `throw` inside `finally` unless you fully intend it (`no-unsafe-finally` in ESLint).
- `finally` runs even when leaving the `try` via `break` / `continue` in a loop:

```js
for (const n of [1, 2, 3]) {
  try {
    if (n === 2) continue;
    console.log("body", n);
  } finally {
    console.log("finally", n);
  }
}
// body 1
// finally 1
// finally 2
// body 3
// finally 3
```

- `finally` does **not** run if the process is terminated (`process.exit()`, crash) or on infinite loops.
- `Promise.prototype.finally` is the asynchronous analogue (see section 10).
- Modern alternative for cleanup: `using` declarations (`Symbol.dispose`), where supported.

---

## 8. Error Objects & Built-in Error Types

Use `new Error("message")` for your own exceptions. An error object has:

- **`name`**: general class of error (`Error`, `TypeError`, `DOMException`, ...).
- **`message`**: concise human-readable description.

```js
try {
  doSomethingErrorProne();
} catch (e) {
  console.error(e.name);    // 'ReferenceError' (function is not defined here)
  console.error(e.message); // 'doSomethingErrorProne is not defined'
}
```

### Built-in types

| Type | Thrown when | Example |
|---|---|---|
| `Error` | Generic base class | `new Error("x")` |
| `TypeError` | Wrong type / calling a non-function / property of `null` | `null.foo` |
| `ReferenceError` | Variable does not exist (or is in the TDZ) | `undeclared` |
| `RangeError` | Value outside the allowed range | `new Array(-1)` |
| `SyntaxError` | Code or `JSON.parse` input is not valid | `JSON.parse("{")` |
| `URIError` | Bad `encodeURI` / `decodeURI` input | `decodeURIComponent("%")` |
| `EvalError` | Legacy; essentially unused today | - |
| `AggregateError` | Several errors at once (`Promise.any`) | see section 10 |

```js
const tests = [
  () => null.foo,
  () => undeclaredVariable,
  () => new Array(-1),
  () => JSON.parse("{bad"),
  () => decodeURIComponent("%"),
  () => (void 0)(),
];
for (const t of tests) {
  try {
    t();
  } catch (e) {
    console.log(e.name);
  }
}
// TypeError
// ReferenceError
// RangeError
// SyntaxError
// URIError
// TypeError
```

(Messages differ between engines; rely on `name` / `instanceof`, not on message text.)

- `e.stack` is non-standard but available in all major engines; useful for logs.
- `String(error)` gives `"Name: message"`:

```js
const err = new TypeError("bad type");
console.log(String(err));              // TypeError: bad type
console.log(err instanceof TypeError); // true
console.log(err instanceof Error);     // true
console.log(err.name);                 // TypeError
```

- Errors from different realms (iframes) fail `instanceof`; `Error.isError(e)` (newer) or checking `e?.name` helps.
- Browsers also throw **`DOMException`** (e.g. `QuotaExceededError`, `AbortError`) with a `name` property you test.

---

## 9. Custom Errors, `cause` & Rethrowing

Create your own error class by extending `Error`:

```js
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = "ValidationError";
  }
}

try {
  throw new ValidationError("Age must be positive");
} catch (e) {
  console.log(e.name);                       // ValidationError
  console.log(e.message);                    // Age must be positive
  console.log(e instanceof ValidationError); // true
  console.log(e instanceof Error);           // true
}
```

### `cause` (ES2022)

Wrap a low-level error while keeping the original:

```js
function loadConfig(text) {
  try {
    return JSON.parse(text);
  } catch (err) {
    throw new Error("Config is invalid", { cause: err });
  }
}

try {
  loadConfig("{oops");
} catch (e) {
  console.log(e.message);               // Config is invalid
  console.log(e.cause instanceof SyntaxError); // true
}
```

- Add extra fields for programmatic handling and branch on them:

```js
class HttpError extends Error {
  constructor(status, message, options) {
    super(message, options);
    this.name = "HttpError";
    this.status = status;
  }
}

function handle(e) {
  if (e instanceof HttpError && e.status === 404) return "not found";
  throw e; // unknown: rethrow
}

try {
  throw new HttpError(404, "Missing");
} catch (e) {
  console.log(handle(e)); // not found
}
```

- Set `name` on the **prototype** (or `this.name = new.target.name`) so subclasses report correctly:

```js
class AppError extends Error {
  constructor(message, options) {
    super(message, options);
    this.name = new.target.name;
  }
}
class DbError extends AppError {}
console.log(new DbError("x").name); // DbError
```

- Prefer error *codes* (`e.code = "E_TIMEOUT"`) over parsing messages; messages are for humans and can change.

---

## 10. Asynchronous Errors (Promises & `async`/`await`)

> This is only a pointer; the full treatment lives in [10-javascript-asynchronous.md](./10-javascript-asynchronous.md).

A plain `try...catch` **cannot** catch errors thrown later from a callback:

```js
try {
  setTimeout(() => {
    throw new Error("too late");   // thrown after the try block has finished
  }, 0);
} catch (e) {
  console.log("never reached");
}
// (uncaught Error: too late, reported later)
```

Use `.catch()` with promises, or `try/catch` with `await` inside an `async` function:

```js
const failing = () => Promise.reject(new Error("network down"));

failing()
  .catch((e) => console.log("catch():", e.message))
  .finally(() => console.log("finally()"));
// catch(): network down
// finally()

async function run() {
  try {
    await failing();
  } catch (e) {
    console.log("await caught:", e.message);
  } finally {
    console.log("done");
  }
}
run();
// await caught: network down
// done
```

(The two examples are interleaved asynchronously when run together; each prints its own lines in order.)

- `throw` inside a `.then` callback or an `async` function **rejects** the returned promise instead of throwing synchronously.
- A forgotten `await` loses the error to an **unhandled rejection** (`unhandledrejection` event in browsers, `process.on("unhandledRejection")` in Node, where recent versions terminate the process by default).

```js
async function bad() {
  failing();            // missing await: rejection not handled by try/catch below
}
async function demo() {
  try {
    await bad();        // resolves normally
    console.log("no error seen here");
  } catch {
    console.log("not reached");
  }
}
// demo() prints "no error seen here" and then an unhandled rejection is reported.
```

- `Promise.allSettled` collects every outcome; `Promise.any` rejects with an **`AggregateError`** whose `.errors` array lists all failures:

```js
Promise.any([Promise.reject(new Error("a")), Promise.reject(new Error("b"))]).catch((e) => {
  console.log(e.name, e.errors.length); // AggregateError 2
});
```

- `forEach(async ...)` does not wait or propagate errors; use `for...of` with `await` or `Promise.all(arr.map(...))`.

---

## Quick Cheat Sheet

| Statement | Purpose |
|---|---|
| `{ }` | Group statements (block scope for `let` / `const`) |
| `if...else` | Run code based on a condition; only the first true branch runs |
| `cond ? a : b` | Conditional expression |
| `switch` | Match a value (strict `===`) against cases; remember `break` |
| `throw` | Raise an exception (prefer `new Error(...)` or subclass) |
| `try...catch` | Handle exceptions; `catch {}` binding optional |
| `finally` | Cleanup code that always runs; `return` there overrides everything |

| Falsy values | `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN` |
|---|---|
| **Everything else** | truthy (including `[]`, `{}`, `"0"`, `"false"`, `new Boolean(false)`) |

| Error type | Typical cause |
|---|---|
| `TypeError` | Wrong type, `undefined.x`, calling a non-function |
| `ReferenceError` | Unknown variable / TDZ |
| `RangeError` | Number or length out of range |
| `SyntaxError` | Bad code / bad JSON |
| `AggregateError` | Multiple failures (`Promise.any`) |

Remember:
- `try/catch` is for **synchronous** code (and `await`).
- Use `cause` to chain errors, `instanceof` to branch, and rethrow what you cannot handle.

---

## Practice Questions

**1.** Which block runs?

```js
const n = 0;
if (n) {
  console.log("A");
} else if (n === 0) {
  console.log("B");
} else {
  console.log("C");
}
```

<details><summary>Answer</summary>

`B`. `0` is falsy so the first branch is skipped; `n === 0` is true.
</details>

**2.** What is printed?

```js
switch (2) {
  case 1: console.log("one");
  case 2: console.log("two");
  case 3: console.log("three");
  default: console.log("default");
}
```

<details><summary>Answer</summary>

`two`, `three`, `default`. Without `break`, execution falls through every following clause, including `default`.
</details>

**3.** Does this match?

```js
switch ("5") {
  case 5: console.log("number five"); break;
  default: console.log("no match");
}
```

<details><summary>Answer</summary>

Prints `no match`. `switch` uses strict equality, and `"5" !== 5`.
</details>

**4.** Which of these are truthy: `[]`, `{}`, `"0"`, `0n`, `NaN`, `"false"`, `-1`, `new Boolean(false)`?

<details><summary>Answer</summary>

Truthy: `[]`, `{}`, `"0"`, `"false"`, `-1`, `new Boolean(false)`. Falsy: `0n`, `NaN`.
</details>

**5.** What does this function return?

```js
function f() {
  try {
    return "try";
  } finally {
    console.log("finally");
  }
}
console.log(f());
```

<details><summary>Answer</summary>

It logs `finally` first, then `try`. The `finally` block runs before the function returns, but does not change the return value.
</details>

**6.** What does this return?

```js
function f() {
  try {
    throw new Error("boom");
  } catch (e) {
    return "catch";
  } finally {
    return "finally";
  }
}
console.log(f());
```

<details><summary>Answer</summary>

`"finally"`. A `return` in `finally` overrides the `return` from `catch`.
</details>

**7.** Why is `"never reached"` never printed, and what is the fix?

```js
try {
  setTimeout(() => { throw new Error("x"); }, 0);
} catch (e) {
  console.log("never reached");
}
```

<details><summary>Answer</summary>

The callback runs after the `try...catch` has already finished, so the exception is not on its stack. Put the `try...catch` inside the callback, or use promises with `.catch()` / `async`-`await`.
</details>

**8.** Write a `NotFoundError` class that extends `Error` and check it with `instanceof`.

<details><summary>Answer</summary>

```js
class NotFoundError extends Error {
  constructor(message, options) {
    super(message, options);
    this.name = "NotFoundError";
  }
}
const e = new NotFoundError("no such user");
console.log(e instanceof NotFoundError, e instanceof Error); // true true
console.log(String(e));                                      // NotFoundError: no such user
```
</details>

**9.** What is the output?

```js
try {
  try {
    throw new Error("a");
  } finally {
    console.log("1");
  }
} catch (e) {
  console.log("2", e.message);
}
```

<details><summary>Answer</summary>

`1` then `2 a`. The inner `finally` runs, then the error propagates to the outer `catch`.
</details>

**10.** What is the difference between `catch (e)` and `catch` with no binding?

<details><summary>Answer</summary>

They behave identically except the optional catch binding (ES2019) does not create a variable for the thrown value. Use it when you do not need to inspect the error.
</details>
