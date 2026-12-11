# JavaScript Grammar, Variables, Data Types & Literals
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Basic Syntax](#1-basic-syntax)
2. [Comments](#2-comments)
3. [Variable Declarations](#3-variable-declarations)
4. [Scope](#4-scope)
5. [Hoisting & the Temporal Dead Zone](#5-hoisting--the-temporal-dead-zone)
6. [Constants](#6-constants)
7. [Data Types](#7-data-types)
8. [Type Conversion & Coercion](#8-type-conversion--coercion)
9. [Array & Boolean Literals](#9-array--boolean-literals)
10. [Numeric Literals & BigInt](#10-numeric-literals--bigint)
11. [Object Literals](#11-object-literals)
12. [String Literals, Template Literals & Escapes](#12-string-literals-template-literals--escapes)
13. [Nullish Values: `null`, `undefined`, `??` and `?.`](#13-nullish-values-null-undefined--and-)
14. [Quick Cheat Sheet](#quick-cheat-sheet)
15. [Practice Questions](#practice-questions)

---

## 1. Basic Syntax

- Syntax is borrowed mostly from **Java, C and C++**; also influenced by Awk, Perl and Python.
- JavaScript is **case-sensitive** and uses **Unicode** (`Früh` is not the same as `früh`).
- Instructions are called **statements** and are separated by semicolons (`;`).
- Source text is scanned left to right into tokens, control characters, line terminators, comments and whitespace.

```js
let Früh = 1;
let früh = 2;
console.log(Früh, früh); // 1 2
```

Semicolons are optional at the end of a line thanks to **ASI (Automatic Semicolon Insertion)**, but **best practice: always write them** (or use a formatter such as Prettier consistently).

Classic ASI trap: `return` followed by a newline.

```js
function bad() {
  return
    42;
}
console.log(bad()); // undefined  (ASI inserted "return;")

function good() {
  return 42;
}
console.log(good()); // 42
```

- ASI does **not** insert a semicolon before a line starting with `(`, `[`, `` ` ``, `+`, `-` or `/`. This silently joins two statements:

```js
const a = 1
const b = 2
;[a, b].forEach((n) => console.log(n)) // 1  2   (the leading ";" is a defensive habit)
```

- Without that `;`, `2[a, b]` would be parsed as property access and throw.
- Add `"use strict";` (or use modules / classes, which are always strict) to turn silent mistakes into errors, e.g. assigning to an undeclared variable.

---

## 2. Comments

```js
// one-line comment

/* multi-line
 * comment
 */
```

- Comments behave like whitespace.

- **Block comments cannot be nested** (a stray `*/` ends the comment). Escape it as `*\/`.

```js
/* outer /* inner */ still-a-comment? NO, this part is now code */
```

The line above is a syntax error: the first `*/` closes the comment, leaving ` still-a-comment? ...` as code.

- **Hashbang** comment at the very start of a file: `#!/usr/bin/env node`. It tells Unix which engine runs the file; JavaScript treats it as a comment (standardised in ES2023).
- Use **JSDoc** comments (`/** @param {number} n */`) for editor intellisense and type checking without TypeScript.

---

## 3. Variable Declarations

| Keyword | Meaning |
|---|---|
| `var` | Declares a variable (**function** / global scoped), optional initializer |
| `let` | **Block**-scoped variable, optional initializer, can be re-assigned |
| `const` | **Block**-scoped, cannot be re-assigned, **must** be initialized |
| `using` | Like `const`, synchronously disposed at end of scope (newer, explicit resource management) |
| `await using` | Like `const`, asynchronously disposed |

**Identifier rules**

- Start with a letter, `_` or `$`; later characters may also be digits.
- Unicode letters are allowed (`å`, `ü`).
- Valid: `Number_hits`, `temp99`, `$credit`, `_name`. Invalid: `9lives`, `my-var`, reserved words such as `class`.

**Declaration vs. initialization**

```js
let x = 42;   // `let x` is the declaration, `= 42` is the initializer
let y;        // no initializer -> value is undefined
console.log(y); // undefined

// const z;   // SyntaxError: Missing initializer in const declaration
```

**Modern rule of thumb:** use `const` by default, `let` when you must re-assign, and avoid `var`.

- Assigning to an undeclared variable creates an **accidental global** in sloppy mode and throws a `ReferenceError` in strict mode.

```js
"use strict";
function oops() {
  count = 5; // ReferenceError: count is not defined
}
oops();
```

- **Destructuring** declares several variables at once:

```js
const foo = { bar: 1, baz: 2 };
const { bar } = foo;
console.log(bar); // 1

const [first, second = "default"] = ["a"];
console.log(first, second); // a default
```

- Multiple declarations: `let a = 1, b = 2;`. Re-declaring with `let` / `const` in the same scope is a `SyntaxError`; `var` allows it.

- `using` / `await using` call `[Symbol.dispose]()` / `[Symbol.asyncDispose]()` automatically when the block exits (like `with` / `try...finally` cleanup in other languages). They are a recent addition (ES2026-era); check your runtime support before use.

```js
{
  using res = getResource();   // res[Symbol.dispose]() runs when the block ends
  // ...work with res...
}
```

- A `var` at the top level of a classic script becomes a property of the global object; `let` / `const` do **not**.

```js
var a = 1;
let b = 2;
console.log(globalThis.a); // 1   (classic script in a browser)
console.log(globalThis.b); // undefined
```

---

## 4. Scope

Scope decides **where a variable can be seen**.

| Scope | Created by | Variables |
|---|---|---|
| Global | Top level of a script | `var`, `let`, `const`, functions |
| Module | Top level of an ES module | All declarations are private to the module |
| Function | Function body | `var`, `let`, `const` |
| Block | `{ ... }` of `if`, `for`, `while`, bare block | `let`, `const` only (and `class`) |

`let` / `const` are block-scoped. **`var` is not**: it leaks out of blocks into the enclosing function or global scope.

```js
if (true) { var x = 5; }
console.log(x); // 5

if (Math.random() > 0.5) { const y = 5; }
console.log(y); // ReferenceError: y is not defined
```

- An inner scope can read outer variables (**lexical scoping**), and an inner variable with the same name **shadows** the outer one.

```js
const level = "outer";
{
  const level = "inner";
  console.log(level); // inner
}
console.log(level);   // outer
```

- Global variables are properties of the **global object**: `window` in browsers, `global` in older Node, and **`globalThis`** everywhere. Across frames you may see `parent.phoneNumber`.

- Scope is **lexical** (decided by where code is written, not where it is called). Functions remember their defining scope: that is a **closure**.

```js
function counter() {
  let n = 0;
  return () => ++n;
}
const c = counter();
console.log(c(), c(), c()); // 1 2 3
```

- Function declarations inside blocks have legacy, browser-specific "Annex B" behaviour in sloppy mode. In strict mode they are block-scoped. Prefer `const fn = () => {}` inside blocks.

---

## 5. Hoisting & the Temporal Dead Zone

**Hoisting**: declarations are processed before code runs, so a name can be "seen" earlier in its scope than where it is written.

| Declaration | Behaviour before its line runs |
|---|---|
| `var` | Declaration hoisted, **value is not** -> reads as `undefined` |
| `let` / `const` / `class` | Hoisted but in the **temporal dead zone (TDZ)** -> `ReferenceError` |
| Function declaration | Hoisted **entirely** (name and body); callable anywhere in scope |

```js
console.log(a); // undefined
var a = 10;

// console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 20;

sayHi();           // "hi" (function declarations are fully hoisted)
function sayHi() { console.log("hi"); }
```

Best practice: declare variables at the top of their scope (and prefer `let` / `const`).

- The **TDZ** is the span from the start of the block until the declaration line executes. Even `typeof` throws inside it:

```js
{
  // typeof x;   // ReferenceError (TDZ)
  let x = 1;
}
console.log(typeof neverDeclared); // "undefined"  (undeclared name is safe with typeof)
```

- Function **expressions** are not hoisted like declarations:

```js
// notHoisted();                // TypeError: notHoisted is not a function  (var is undefined)
var notHoisted = function () {};

// arrowFn();                   // ReferenceError (const is in the TDZ)
const arrowFn = () => {};
```

- Why `let` is "hoisted but in TDZ": the binding is created when the scope is entered, but stays **uninitialized** until the declaration is evaluated. This is why a closure referencing a later `let` works if it runs after initialization:

```js
const show = () => console.log(late);
let late = "ok";
show(); // ok
```

- When a name is declared twice, function declarations win over `var` initially, but any later assignment overrides:

```js
console.log(typeof f); // "function"
var f = 1;
function f() {}
console.log(typeof f); // "number"
```

---

## 6. Constants

- `const PI = 3.14;` creates a **read-only binding**: it cannot be re-assigned or re-declared in the same scope.
- It cannot share a name with a function or variable in the same scope.

```js
const PI = 3.14;
// PI = 3;   // TypeError: Assignment to constant variable.
```

**`const` prevents re-assignment, not mutation.**

```js
const MY_OBJECT = { key: "value" };
MY_OBJECT.key = "otherValue";      // OK
console.log(MY_OBJECT.key);        // otherValue

const MY_ARRAY = ["HTML", "CSS"];
MY_ARRAY.push("JAVASCRIPT");       // OK
console.log(MY_ARRAY);             // [ 'HTML', 'CSS', 'JAVASCRIPT' ]
```

- For real immutability use `Object.freeze` (shallow) and freeze nested objects recursively if needed. In strict mode writes to a frozen object throw.

```js
"use strict";
const cfg = Object.freeze({ port: 80, nested: { debug: false } });
// cfg.port = 81;          // TypeError: Cannot assign to read only property 'port'
cfg.nested.debug = true;   // allowed: freeze is shallow
console.log(cfg.nested.debug); // true
```

- `for (const x of arr)` is valid because a **fresh binding** is created each iteration; `for (const i = 0; i < 3; i++)` throws on `i++`.

---

## 7. Data Types

**Seven primitives + Object** (functions are a kind of object).

| Type | Notes | Example |
|---|---|---|
| Boolean | `true`, `false` | `true` |
| null | Null keyword (case-sensitive) | `null` |
| undefined | Value not defined | `undefined` |
| Number | Integer or floating point (64-bit double) | `42`, `3.14159` |
| BigInt | Arbitrary-precision integer | `9007199254740992n` |
| String | Text (immutable, UTF-16) | `"Howdy"` |
| Symbol | Unique and immutable | `Symbol("id")` |
| Object | Named containers for values (arrays, functions, dates, ...) | `{ a: 1 }` |

### `typeof`

```js
console.log(typeof 42);           // "number"
console.log(typeof "hi");         // "string"
console.log(typeof true);         // "boolean"
console.log(typeof undefined);    // "undefined"
console.log(typeof 10n);          // "bigint"
console.log(typeof Symbol());     // "symbol"
console.log(typeof {});           // "object"
console.log(typeof [] );          // "object"
console.log(typeof function () {}); // "function"
console.log(typeof class {});     // "function"
console.log(typeof null);         // "object"   <- historical bug, kept for compatibility
console.log(typeof NaN);          // "number"
```

Better checks:

```js
console.log(Array.isArray([]));                        // true
console.log(Object.prototype.toString.call(null));     // [object Null]
console.log(Number.isNaN(NaN));                        // true
```

### Primitive vs. reference

- Primitives are **immutable** and compared **by value**; objects are compared **by reference**.

```js
console.log("a" === "a");        // true
console.log({} === {});          // false (two different objects)

const o1 = { n: 1 };
const o2 = o1;                   // same reference
o2.n = 99;
console.log(o1.n);               // 99
```

- Primitives have temporary **wrapper objects** (`String`, `Number`, `Boolean`) so `"abc".length` and `(5).toFixed(2)` work. Do not create wrappers with `new`.

### Number precision, BigInt, Symbol

```js
console.log(0.1 + 0.2);                      // 0.30000000000000004
console.log(Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON); // true
console.log(Number.MAX_SAFE_INTEGER);        // 9007199254740991
console.log(9007199254740992 === 9007199254740993); // true  (precision lost)
console.log(Number.isSafeInteger(2 ** 53));  // false
```

**BigInt** (ES2020) holds integers of any size; cannot be mixed with `Number` in arithmetic.

```js
console.log(2n ** 64n);          // 18446744073709551616n
console.log(5n / 2n);            // 2n   (integer division)
console.log(typeof 1n);          // "bigint"
// console.log(1n + 1);          // TypeError: Cannot mix BigInt and other types, use explicit conversions
console.log(1n + BigInt(1));     // 2n
console.log(1n < 2);             // true  (comparison across types is allowed)
console.log(1n == 1);            // true
console.log(1n === 1);           // false
```

**Symbol**: unique, immutable, often used as hidden property keys and for well-known protocols (`Symbol.iterator`).

```js
const s1 = Symbol("id");
const s2 = Symbol("id");
console.log(s1 === s2);                       // false
console.log(Symbol.for("k") === Symbol.for("k")); // true  (global registry)
console.log(s1.description);                  // id

const user = { name: "Ann", [s1]: 123 };
console.log(Object.keys(user));               // [ 'name' ]   (symbols are skipped)
console.log(user[s1]);                        // 123
```

**Strings are UTF-16**: some characters take two code units.

```js
console.log("😀".length);        // 2
console.log([..."😀"].length);   // 1  (spread iterates by code point)
```

---

## 8. Type Conversion & Coercion

JavaScript is **dynamically typed**: you do not declare types, and values convert automatically when needed.

- `+` with a string and a number -> **string concatenation**:

```js
console.log("The answer is " + 42); // The answer is 42
console.log("37" + 7);              // 377
```

- Other arithmetic operators convert operands to **numbers**:

```js
console.log("37" - 7);  // 30
console.log("37" * 7);  // 259
```

**Strings to numbers:** `parseInt()`, `parseFloat()`, `Number()`, or unary `+`.

```js
console.log(parseInt("101", 2));  // 5   always pass the radix
console.log(parseInt("42px"));    // 42
console.log(parseFloat("3.14abc")); // 3.14
console.log(Number("42px"));      // NaN (Number is strict)
console.log(+"3.5");              // 3.5
console.log((+"1.1") + (+"1.1")); // 2.2
```

`parseInt` returns whole numbers only; **always pass the radix**.

### The conversion tables

| Value | `Number(v)` | `String(v)` | `Boolean(v)` |
|---|---|---|---|
| `""` | `0` | `""` | `false` |
| `" 12 "` | `12` | `" 12 "` | `true` |
| `"abc"` | `NaN` | `"abc"` | `true` |
| `null` | `0` | `"null"` | `false` |
| `undefined` | `NaN` | `"undefined"` | `false` |
| `true` / `false` | `1` / `0` | `"true"` / `"false"` | itself |
| `[]` | `0` | `""` | `true` |
| `[5]` | `5` | `"5"` | `true` |
| `{}` | `NaN` | `"[object Object]"` | `true` |

Everything is truthy **except**: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.

Loose equality (`==`) vs. strict equality (`===`):

```js
console.log(1 == "1");           // true   (coerces)
console.log(1 === "1");          // false
console.log(null == undefined);  // true
console.log(null === undefined); // false
console.log(null == 0);          // false  (null only equals undefined)
console.log("" == 0);            // true
console.log("0" == false);       // true
console.log(NaN == NaN);         // false
console.log([] == false);        // true   (surprising!)
```

Rule of thumb: **use `===` and `!==`**; use `== null` only deliberately to test `null` or `undefined`.

### How coercion really works

- Objects are converted via **ToPrimitive**: it calls `[Symbol.toPrimitive](hint)` if present, otherwise `valueOf()` / `toString()` (order depends on hint `"number"`, `"string"` or `"default"`).

```js
const money = {
  amount: 5,
  [Symbol.toPrimitive](hint) {
    return hint === "string" ? `$${this.amount}` : this.amount;
  },
};
console.log(`${money}`);  // $5
console.log(money * 2);   // 10
console.log(money + 1);   // 6   ("default" hint returns the number here)
```

- Famous quirks (explained by ToPrimitive on arrays/objects):

```js
console.log([] + []);      // ""
console.log([] + {});      // "[object Object]"
console.log(1 + null);     // 1
console.log(1 + undefined);// NaN
console.log(true + true);  // 2
console.log(["1", "2", "3"].map(parseInt)); // [ 1, NaN, NaN ]  (map passes index as the radix)
```

- `Object.is` fixes two `===` oddities:

```js
console.log(NaN === NaN);            // false
console.log(Object.is(NaN, NaN));    // true
console.log(0 === -0);               // true
console.log(Object.is(0, -0));       // false
```

- Global `isNaN("abc")` coerces first (`true`); `Number.isNaN("abc")` does not (`false`). Prefer the `Number.` versions.

---

## 9. Array & Boolean Literals

```js
const coffees = ["French Roast", "Colombian", "Kona"];
console.log(coffees.length); // 3
```

- A **new array** is created each time the literal is evaluated (e.g. on every function call).
- `true` and `false` are Boolean literals. Do not confuse them with the `Boolean` **object** wrapper.

### Extra commas

Extra commas create **empty slots** (holes). A hole is not the same as `undefined`: methods such as `forEach` / `map` skip holes, but `arr[i]` still reads `undefined`.

```js
const a = ["Lion", , "Angel"];
console.log(a.length);   // 3
console.log(a[1]);       // undefined
console.log(1 in a);     // false  (a real hole)

const b = ["home", , "school", ,];  // trailing comma is ignored
console.log(b.length);   // 4
```

- Trailing commas keep git diffs clean; for clarity declare missing items explicitly as `undefined` or add a comment.

```js
const wrapped = new Boolean(false);
console.log(Boolean(wrapped)); // true   (any object is truthy)
console.log(wrapped == false); // true   (valueOf() is false)
console.log(wrapped === false);// false  (object vs primitive)
```

- Array holes make arrays "holey" internally, which can be slower; avoid `new Array(n)` for data and prefer `Array.from({ length: n }, (_, i) => i)`:

```js
console.log(Array.from({ length: 3 }, (_, i) => i * 2)); // [ 0, 2, 4 ]
```

---

## 10. Numeric Literals & BigInt

Numeric literals are **unsigned** per the spec: `-123.4` is the unary `-` operator applied to `123.4`.

| Base | Prefix | Example | Value |
|---|---|---|---|
| Decimal | none | `117` | 117 |
| Octal | `0o` (or legacy `0`) | `0o777` | 511 |
| Hex | `0x` | `0x1123` | 4387 |
| Binary | `0b` | `0b11` | 3 |
| BigInt | trailing `n` | `123n`, `0o123n` | arbitrary size |

Legacy leading-zero octal like `0123n` is **not allowed** for BigInt (and `0123` is forbidden in strict mode).

**Floating-point:** `[digits].[digits][(E|e)[(+|-)]digits]`

```js
console.log(3.1415926);  // 3.1415926
console.log(.123456789); // 0.123456789
console.log(3.1E+12);    // 3100000000000
console.log(.1e-23);     // 1e-24
```

### Numeric separators (ES2021)

Use `_` to make long numbers readable. It does not change the value.

```js
console.log(1_000_000);        // 1000000
console.log(0xFF_FF);          // 65535
console.log(0b1010_0001);      // 161
console.log(1_000.50_5);       // 1000.505
```

Rules: not at the start/end, not doubled, not next to `.`, `e` or a prefix.

- Special numeric values: `Infinity`, `-Infinity`, `NaN`, `-0`.

```js
console.log(1 / 0);      // Infinity
console.log(-1 / 0);     // -Infinity
console.log(0 / 0);      // NaN
console.log(Number.MAX_VALUE * 2); // Infinity
console.log(Object.is(-0, 0 * -1)); // true
```

- BigInt literals work with the usual operators (not unsigned right shift `>>>`) and cannot be passed to `Math.*` functions. Convert JSON-incompatible BigInts yourself (`JSON.stringify(1n)` throws a `TypeError`).

---

## 11. Object Literals

```js
const car = { myCar: "Saturn", getCar: carTypes("Honda"), special: sales };
const nested = { manyCars: { a: "Saab", b: "Jeep" }, 7: "Mazda" };
console.log(nested.manyCars.b); // Jeep
console.log(nested[7]);         // Mazda
```

(`carTypes` and `sales` stand for any function call / variable defined elsewhere.)

- **Do not start a statement with an object literal**: `{` is parsed as a block.

```js
// { a: 1 }.a;    // SyntaxError (parsed as a block with a label)
console.log(({ a: 1 }).a); // 1  (parentheses make it an expression)
```

### Unusual property names

Property names can be any string. Non-identifier names need quotes and **bracket access**:

```js
const o = { "": "empty", "!": "Bang!" };
console.log(o[""]);  // empty
console.log(o["!"]); // Bang!
```

Integer-like keys are always listed first in ascending order:

```js
console.log(Object.keys({ b: 1, 2: 1, a: 1, 1: 1 })); // [ '1', '2', 'b', 'a' ]
```

### Enhanced object literals

Shorthand features: `__proto__` at construction, `foo` for `foo: foo`, method definitions, `super` calls, computed property names, getters/setters, spread.

```js
const theProtoObj = { toString() { return "proto"; } };
const handler = () => "handled";

const obj = {
  __proto__: theProtoObj,
  handler,                                   // shorthand for handler: handler
  toString() { return `d ${super.toString()}`; },
  ["prop_" + (() => 42)()]: 42,              // computed name
  get double() { return this.prop_42 * 2; }, // getter
};
console.log(obj.handler());     // handled
console.log(String(obj));       // d proto
console.log(obj.prop_42);       // 42
console.log(obj.double);        // 84

const merged = { ...{ a: 1, b: 2 }, b: 3, c: 4 }; // later keys win
console.log(merged);            // { a: 1, b: 3, c: 4 }
```

---

## 12. String Literals, Template Literals & Escapes

- Single or double quotes (must match): `'foo'`, `"bar"`.
- Prefer **string primitives over `String` objects**; methods and `.length` work through a temporary wrapper.
- A **RegExp literal** is written between slashes: `const re = /ab+c/;`

```js
const re = /ab+c/;
console.log(re.test("xabbbcx")); // true
```

**Template literals** (backticks) allow interpolation and multiple lines:

```js
const name = "Ann", time = "today";
console.log(`Hello ${name}, how are you ${time}?`); // Hello Ann, how are you today?
console.log(`multi
line`);
// multi
// line
console.log(`2 + 3 = ${2 + 3}`); // 2 + 3 = 5
```

### Special characters

| Char | Meaning |
|---|---|
| `\0` | Null byte |
| `\b` | Backspace |
| `\f` | Form feed |
| `\n` | New line |
| `\r` | Carriage return |
| `\t` | Tab |
| `\v` | Vertical tab |
| `\'` `\"` | Quotes |
| `\\` | Backslash |
| `\XXX` | Latin-1 char via up to 3 octal digits (0-377) (legacy) |
| `\xXX` | Latin-1 char via 2 hex digits (00-FF) |
| `\uXXXX` | Unicode char via 4 hex digits |
| `\u{XXXXX}` | Unicode code point escape |

```js
console.log("He read \"The Cremation of Sam McGee\""); // He read "The Cremation of Sam McGee"
console.log("c:\\temp");        // c:\temp
console.log("\x41\u0042\u{43}");// ABC
console.log("\u{1F600}");       // 😀
```

- A backslash before an unlisted character is ignored (**deprecated**).
- A backslash + line break continues a string across lines (both are removed from the value):

```js
const long = "one \
two";
console.log(long); // one two
```

### Tagged templates

A function name before a template literal calls the function with `(segments, ...args)`. It is a cleaner alternative to formatter functions. `` tag`a${1}b` `` is equivalent to `tag(["a", "b"], 1)` (the strings array also has a `.raw` property).

```js
function tag(strings, name, age) {
  return strings[0] + name.toUpperCase() + strings[1] + age + strings[2];
}
console.log(tag`Hi ${"bob"}, you are ${30}!`); // Hi BOB, you are 30!

console.log(String.raw`C:\new\table`);         // C:\new\table  (escapes not processed)
```

- Strings are **immutable**; operations return new strings.
- Escapes `\u{...}` reach characters beyond the BMP, which are stored as surrogate pairs.
- Tagged templates power libraries such as styled-components, `graphql-tag` and safe SQL builders (the tag can escape the interpolated values, avoiding injection).
- Template literal with nested template: `` `a ${cond ? `b ${x}` : "c"}` `` works because `${}` holds a full expression.

---

## 13. Nullish Values: `null`, `undefined`, `??` and `?.`

- `undefined`: a variable that was declared but not given a value, a missing property, or a function with no `return`.
- `null`: an explicit "no value" that you assign yourself.

```js
let a;
console.log(a);           // undefined
const o = {};
console.log(o.missing);   // undefined
const empty = null;
console.log(empty);       // null
```

**Nullish coalescing `??` (ES2020)** returns the right side only when the left is `null` or `undefined` (unlike `||`, which triggers on every falsy value).

```js
console.log(0 || 5);        // 5
console.log(0 ?? 5);        // 0
console.log("" ?? "x");     // ""
console.log(null ?? "x");   // x
console.log(undefined ?? "x"); // x
```

**Optional chaining `?.`** short-circuits to `undefined` instead of throwing:

```js
const user = { profile: { name: "Ann" } };
console.log(user?.profile?.name);    // Ann
console.log(user?.address?.city);    // undefined
console.log(user.getAge?.());        // undefined (method may not exist)
console.log(user.list?.[0]);         // undefined
// console.log(user.address.city);   // TypeError: Cannot read properties of undefined (reading 'city')
```

- Logical assignment (ES2021): `a ||= b`, `a &&= b`, `a ??= b`.

```js
let cfg = { retries: 0, name: null };
cfg.retries ||= 3;   // 0 is falsy -> becomes 3
cfg.name ??= "none"; // null -> "none"
console.log(cfg);    // { retries: 3, name: 'none' }
```

- `??` cannot be mixed with `||` or `&&` without parentheses (SyntaxError): write `(a || b) ?? c`.
- `?.` only guards the part to its left; `a?.b.c` still throws if `a.b` is `undefined`. It cannot be used on the left of an assignment.
- Pitfall: `typeof null === "object"`; check with `value === null`, and test both with `value == null` (the one accepted use of `==`).

---

## Quick Cheat Sheet

| Topic | Remember |
|---|---|
| Declarations | `const` by default, `let` if re-assigned, avoid `var` |
| Scope | `var` = function scope; `let` / `const` = block scope |
| Hoisting | `var` -> `undefined`; `let` / `const` -> TDZ `ReferenceError`; functions fully hoisted |
| `const` | Binding is constant, object contents are not (use `Object.freeze`) |
| Primitives | `boolean`, `null`, `undefined`, `number`, `bigint`, `string`, `symbol` |
| `typeof null` | `"object"` (historical bug) |
| `+` operator | If either side is a string -> concatenation; others -> numbers |
| Falsy | `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN` |
| Equality | Prefer `===`; `Object.is` for `NaN` / `-0` |
| `parseInt` | Always pass the radix; `Number()` is stricter |
| BigInt | `123n`; cannot mix with Number in arithmetic |
| Separators | `1_000_000` |
| `??` vs `\|\|` | `??` only for `null` / `undefined` |
| `?.` | Safe property / method / index access |
| Templates | `` `${expr}` ``; tagged: `` tag`...` `` |
| Number bases | `0b` binary, `0o` octal, `0x` hex |

---

## Practice Questions

**1.** What is printed?

```js
console.log(a);
var a = 5;
```

<details><summary>Answer</summary>

`undefined`. The `var` declaration is hoisted and initialized with `undefined`; the assignment stays in place.
</details>

**2.** What happens here?

```js
console.log(b);
let b = 5;
```

<details><summary>Answer</summary>

`ReferenceError: Cannot access 'b' before initialization`. `b` is in the temporal dead zone.
</details>

**3.** Is this allowed? Why?

```js
const list = [1, 2];
list.push(3);
```

<details><summary>Answer</summary>

Yes. `const` forbids re-assigning the variable, not mutating the array it points to. `list = []` would throw a `TypeError`.
</details>

**4.** Predict the output.

```js
console.log("5" + 3);
console.log("5" - 3);
console.log(typeof null);
console.log(typeof NaN);
```

<details><summary>Answer</summary>

`"53"`, `2`, `"object"`, `"number"`.
</details>

**5.** What is the difference between these two lines?

```js
console.log(0 || 10);
console.log(0 ?? 10);
```

<details><summary>Answer</summary>

`10` and `0`. `||` falls back on any falsy value, while `??` falls back only on `null` or `undefined`.
</details>

**6.** What does this print and why?

```js
console.log(0.1 + 0.2 === 0.3);
console.log(Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON);
```

<details><summary>Answer</summary>

`false`, then `true`. Binary floating point cannot represent 0.1 and 0.2 exactly, so compare with a tolerance.
</details>

**7.** What is the result?

```js
console.log(["1", "2", "3"].map(parseInt));
```

<details><summary>Answer</summary>

`[ 1, NaN, NaN ]`. `map` calls `parseInt(value, index)`, so the index is used as the radix: radix 1 and radix 2 are invalid for `"2"` and `"3"`.
</details>

**8.** Fix this function so it returns `42`.

```js
function answer() {
  return
    42;
}
```

<details><summary>Answer</summary>

Put the value on the same line as `return` (`return 42;`). ASI inserts a semicolon after a bare `return` followed by a newline, which returns `undefined`.
</details>

**9.** What is printed?

```js
console.log(2n ** 10n);
console.log(1n == 1, 1n === 1);
try { console.log(1n + 1); } catch (e) { console.log(e.name); }
```

<details><summary>Answer</summary>

`1024n`, then `true false`, then `TypeError`. BigInt and Number cannot be mixed in arithmetic.
</details>

**10.** Why does the second line throw but the third does not?

```js
const user = {};
console.log(user.address.city);   // line 2
console.log(user.address?.city);  // line 3
```

<details><summary>Answer</summary>

`user.address` is `undefined`, and reading a property of `undefined` throws a `TypeError`. Optional chaining (`?.`) stops and returns `undefined` when the left side is `null` or `undefined`.
</details>
