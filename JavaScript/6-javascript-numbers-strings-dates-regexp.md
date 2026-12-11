# JavaScript Numbers, Strings, Dates & Regular Expressions
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Number Basics and Floating Point](#1-number-basics-and-floating-point)
2. [The Math Object](#2-the-math-object)
3. [BigInt](#3-bigint)
4. [Parsing and Converting Numbers](#4-parsing-and-converting-numbers)
5. [Intl.NumberFormat](#5-intlnumberformat)
6. [String Basics and Methods](#6-string-basics-and-methods)
7. [Template Literals](#7-template-literals)
8. [Unicode and normalize](#8-unicode-and-normalize)
9. [Dates and Timezone Pitfalls](#9-dates-and-timezone-pitfalls)
10. [Intl.DateTimeFormat](#10-intldatetimeformat)
11. [RegExp Basics and Flags](#11-regexp-basics-and-flags)
12. [Groups, Named Groups and Lookaround](#12-groups-named-groups-and-lookaround)
13. [matchAll, replace with a Function and Sticky Matching](#13-matchall-replace-with-a-function-and-sticky-matching)
14. [Quick Cheat Sheet](#quick-cheat-sheet)
15. [Practice Questions](#practice-questions)

---

## 1. Number Basics and Floating Point

JavaScript has **one** everyday numeric type for integers and decimals: `Number`. It is a 64-bit IEEE 754 double-precision floating point value.

```js
const age = 30;        // integer
const price = 19.99;   // decimal
const big = 1e6;       // 1000000 (exponent notation)
const hex = 0xff;      // 255
const bin = 0b1010;    // 10
const oct = 0o17;      // 15
const million = 1_000_000;   // numeric separators (readability only)

console.log(typeof 42);      // "number"
console.log(typeof 4.2);     // "number"
```

Special numeric values:

| Value | Meaning | Example |
|-------|---------|---------|
| `Infinity` / `-Infinity` | overflow or division by zero | `5 / 0` → `Infinity` |
| `NaN` | "Not a Number" (invalid math result) | `0 / 0`, `Number("abc")` |
| `-0` | negative zero | `-0 === 0` → `true` |

```js
console.log(5 / 0);          // Infinity
console.log(-5 / 0);         // -Infinity
console.log(0 / 0);          // NaN
console.log("abc" * 2);      // NaN
console.log(NaN === NaN);    // false  (NaN is never equal to anything, even itself)
console.log(Number.isNaN(NaN)); // true
```

> Warning: Always test for NaN with `Number.isNaN(x)` (or `Object.is(x, NaN)`), never with `===`.

### The famous floating point problem

Computers store numbers in binary. Many decimal fractions (like `0.1`) cannot be represented exactly in binary, so tiny errors appear.

```js
console.log(0.1 + 0.2);            // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);    // false
console.log((0.1).toFixed(20));    // "0.10000000000000000555"
```

This is **not a JavaScript bug**. Python, Java, C and others behave the same way with doubles.

Safe ways to compare decimals:

```js
// 1) Compare with a tolerance
function almostEqual(a, b, eps = Number.EPSILON) {
  return Math.abs(a - b) < eps;
}
console.log(almostEqual(0.1 + 0.2, 0.3));   // true

// 2) Work in integers (e.g. cents) and convert only for display
const cents = 10 + 20;                       // 30
console.log(cents / 100);                    // 0.3

// 3) Round for display only
console.log((0.1 + 0.2).toFixed(2));         // "0.30"  (a string!)
```

`toFixed` returns a **string** and uses the binary value, so surprising results happen:

```js
console.log((1234.5678).toFixed(2));  // "1234.57"
console.log((1.005).toFixed(2));      // "1.00"   (1.005 is really 1.00499999999999989...)
console.log(+(1.005).toFixed(2));     // 1        (convert back to a number)
```

Useful `Number` constants and checks:

```js
console.log(Number.MAX_SAFE_INTEGER);   // 9007199254740991   (2**53 - 1)
console.log(Number.MIN_SAFE_INTEGER);   // -9007199254740991
console.log(Number.MAX_VALUE);          // 1.7976931348623157e+308
console.log(Number.MIN_VALUE);          // 5e-324  (smallest POSITIVE number)
console.log(Number.EPSILON);            // 2.220446049250313e-16

console.log(Number.isInteger(5.0));     // true
console.log(Number.isInteger(5.5));     // false
console.log(Number.isSafeInteger(2 ** 53)); // false
console.log(Number.isFinite(Infinity)); // false
```

**Safe integer limits.** Above `2**53`, not every integer can be represented, so arithmetic silently loses precision.

```js
console.log(2 ** 53 === 2 ** 53 + 1);   // true  (!!)
console.log(9007199254740993);          // 9007199254740992
```

Use `BigInt` (section 3) for IDs and counters that can exceed `Number.MAX_SAFE_INTEGER`. Database 64-bit IDs sent as JSON numbers are a classic source of bugs - send them as strings.

**Negative zero.** `-0` exists because the sign bit is stored separately. `===` cannot tell them apart; `Object.is` can.

```js
console.log(-0 === 0);            // true
console.log(Object.is(-0, 0));    // false
console.log(1 / -0);              // -Infinity
console.log(String(-0));          // "0"   (toString hides the sign)
console.log(JSON.stringify(-0));  // "0"
```

**Bitwise operators convert to 32-bit integers.** This is why `| 0` truncates (and also why it breaks large values).

```js
console.log(5.9 | 0);             // 5
console.log(-5.9 | 0);            // -5
console.log(2 ** 32 | 0);         // 0   (wraps around: only 32 bits kept)
console.log(2 ** 31 | 0);         // -2147483648
console.log(1 << 31);             // -2147483648
console.log(-1 >>> 0);            // 4294967295 (unsigned right shift)
```

**Loose equality and coercion** with numbers is covered in the grammar and types note; just remember `"5" - 2` is `3` (subtraction coerces to number) while `"5" + 2` is `"52"` (addition prefers concatenation).

```js
console.log("5" - 2);   // 3
console.log("5" + 2);   // "52"
console.log(+"5" + 2);  // 7
```

---

## 2. The Math Object

`Math` is a built-in **namespace object** (not a constructor). You never write `new Math()`.

| Function | Purpose | Example | Result |
|----------|---------|---------|--------|
| `Math.round(x)` | nearest integer | `Math.round(4.5)` | `5` |
| `Math.floor(x)` | round down | `Math.floor(4.9)` | `4` |
| `Math.ceil(x)` | round up | `Math.ceil(4.1)` | `5` |
| `Math.trunc(x)` | drop fraction | `Math.trunc(-4.9)` | `-4` |
| `Math.abs(x)` | absolute value | `Math.abs(-7)` | `7` |
| `Math.max(...)` | largest | `Math.max(1, 9, 3)` | `9` |
| `Math.min(...)` | smallest | `Math.min(1, 9, 3)` | `1` |
| `Math.pow(a, b)` | power (prefer `**`) | `2 ** 10` | `1024` |
| `Math.sqrt(x)` | square root | `Math.sqrt(81)` | `9` |
| `Math.random()` | `[0, 1)` random | `Math.random()` | e.g. `0.8417...` |

```js
console.log(Math.PI);          // 3.141592653589793
console.log(Math.E);           // 2.718281828459045
console.log(Math.sqrt(16));    // 4
console.log(2 ** 3);           // 8
console.log(Math.max());       // -Infinity  (identity for max)
console.log(Math.min());       // Infinity
```

### Rounding rules

`Math.round` rounds **.5 toward positive infinity**, which differs from "round half away from zero".

```js
console.log(Math.round(2.5));    // 3
console.log(Math.round(-2.5));   // -2   (!)
console.log(Math.round(-2.6));   // -3

console.log(Math.floor(-4.7));   // -5
console.log(Math.ceil(-4.2));    // -4
console.log(Math.trunc(-4.7));   // -4
console.log(Math.sign(-3));      // -1
```

Random integers in a range:

```js
// integer in [min, max] inclusive
function randomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
console.log(randomInt(1, 6));   // e.g. 4  (a dice roll)
```

Spreading arrays into `Math.max`:

```js
const nums = [4, 9, 2];
console.log(Math.max(...nums));        // 9
console.log(Math.max.apply(null, nums)); // 9
// For huge arrays (100k+ items) spread can exceed the argument limit; use reduce:
console.log(nums.reduce((a, b) => Math.max(a, b), -Infinity)); // 9
```

Other useful functions:

```js
console.log(Math.hypot(3, 4));   // 5   (sqrt of sum of squares, avoids overflow)
console.log(Math.cbrt(27));      // 3
console.log(Math.log2(8));       // 3
console.log(Math.log10(1000));   // 3
console.log(Math.log(Math.E));   // 1   (natural log)
console.log(Math.clz32(1));      // 31  (leading zero bits in a 32-bit int)
console.log(Math.fround(5.5));   // 5.5 (nearest 32-bit float)
console.log(Math.fround(0.1));   // 0.10000000149011612
console.log(Math.expm1(0));      // 0   (exp(x) - 1, accurate near 0)
```

- `Math.random()` is **not cryptographically secure**. For tokens, passwords or anything security related use `crypto.getRandomValues()` or `crypto.randomUUID()`.

```js
const bytes = crypto.getRandomValues(new Uint8Array(4));
console.log(bytes);                 // e.g. Uint8Array(4) [ 201, 17, 88, 140 ]
console.log(crypto.randomUUID());   // e.g. "3b241101-e2bb-4255-8caf-4136c566a962"
```

- All `Math` functions work on `Number` only. Passing a `BigInt` throws `TypeError`.
- Rounding to N decimals properly (avoiding the `1.005` trap):

```js
function round(value, digits = 2) {
  const factor = 10 ** digits;
  return Math.round((value + Number.EPSILON) * factor) / factor;
}
console.log(round(1.005, 2));   // 1.01
console.log(round(2.345, 2));   // 2.35
```

For money, prefer integer cents or `Intl.NumberFormat` for display.

---

## 3. BigInt

`BigInt` represents **integers of arbitrary size**. Write a literal with a trailing `n`.

```js
const big = 123456789012345678901234567890n;
console.log(typeof big);        // "bigint"
console.log(2n ** 64n);         // 18446744073709551616n
console.log(10n * 10n);         // 100n
```

Rules you must remember:

```js
// 1) You cannot mix BigInt and Number in arithmetic
try {
  console.log(1n + 1);
} catch (e) {
  console.log(e.message);   // "Cannot mix BigInt and other types, use explicit conversions"
}
console.log(1n + BigInt(1));    // 2n
console.log(Number(1n) + 1);    // 2

// 2) Division truncates toward zero
console.log(5n / 2n);           // 2n
console.log(-5n / 2n);          // -2n
console.log(5n % 2n);           // 1n

// 3) Comparison works across types, strict equality does not
console.log(1n == 1);           // true
console.log(1n === 1);          // false
console.log(2n > 1);            // true
console.log([3n, 1, 2n].sort()); // [ 1, 2n, 3n ]  (default sort is string based; use a comparator for mixed)
```

Creating BigInts safely:

```js
console.log(BigInt(42));                       // 42n
console.log(BigInt("9007199254740993"));       // 9007199254740993n
console.log(BigInt(Number.MAX_SAFE_INTEGER) + 2n); // 9007199254740993n

try { BigInt(1.5); } catch (e) { console.log(e.name); }  // "RangeError"
try { BigInt("abc"); } catch (e) { console.log(e.name); } // "SyntaxError"
```

```js
// JSON does not support BigInt
try {
  JSON.stringify({ id: 1n });
} catch (e) {
  console.log(e.message);   // "Do not know how to serialize a BigInt"
}

// Option: provide a replacer or a toJSON
const json = JSON.stringify({ id: 1n }, (k, v) => typeof v === "bigint" ? v.toString() : v);
console.log(json);          // '{"id":"1"}'

// Math.* does not accept BigInt
try { Math.sqrt(4n); } catch (e) { console.log(e.name); }  // "TypeError"

// Unary plus is forbidden, but Number() is fine
try { +1n; } catch (e) { console.log(e.name); }            // "TypeError"
console.log(Number(2n ** 64n));   // 18446744073709552000 (precision lost)
```

Fixed-width wrapping and bit operations:

```js
console.log(BigInt.asUintN(8, 257n));   // 1n    (wraps to unsigned 8 bit)
console.log(BigInt.asIntN(8, 255n));    // -1n   (wraps to signed 8 bit)
console.log(1n << 70n);                 // 1180591620717411303424n
console.log(0xffn & 0x0fn);             // 15n
```

Performance and use cases:

- BigInt is slower than Number; use it only when you need exact large integers (cryptography, 64-bit IDs, factorials, financial smallest-unit counters).
- `typeof 1n === "bigint"`, and `BigInt` is a primitive, so `1n === 1n` is `true`.
- `0n` is falsy; every other BigInt is truthy.

```js
function factorial(n) {
  let result = 1n;
  for (let i = 2n; i <= n; i++) result *= i;
  return result;
}
console.log(factorial(25n));   // 15511210043330985984000000n
```

---

## 4. Parsing and Converting Numbers

Three common tools turn strings into numbers: `Number()`, `parseInt()`, `parseFloat()`.

```js
console.log(Number("42"));        // 42
console.log(parseInt("42"));      // 42
console.log(parseFloat("3.14"));  // 3.14
console.log(+"7");                // 7   (unary plus, same as Number)
```

### The differences

| Input | `Number(x)` | `parseInt(x)` | `parseFloat(x)` |
|-------|-------------|---------------|-----------------|
| `"42px"` | `NaN` | `42` | `42` |
| `"px42"` | `NaN` | `NaN` | `NaN` |
| `"3.99"` | `3.99` | `3` | `3.99` |
| `""` | `0` | `NaN` | `NaN` |
| `"  12  "` | `12` | `12` | `12` |
| `"1e3"` | `1000` | `1` | `1000` |
| `"0x1F"` | `31` | `31` | `0` |
| `"1_000"` | `NaN` | `1` | `1` |

`Number()` is **strict** (the whole string must be a number). `parseInt`/`parseFloat` are **lenient** (read as much as they can from the start).

```js
console.log(Number(null));        // 0
console.log(Number(undefined));   // NaN
console.log(Number(true));        // 1
console.log(Number([]));          // 0
console.log(Number([5]));         // 5
console.log(Number({}));          // NaN
console.log(Number(new Date(0))); // 0
```

Always pass a **radix** to `parseInt`:

```js
console.log(parseInt("101", 2));    // 5
console.log(parseInt("ff", 16));    // 255
console.log(parseInt("08"));        // 8   (modern engines; old ones treated it as octal)
console.log(parseInt("z", 36));     // 35
```

Converting numbers back to strings with a base:

```js
console.log((255).toString(16));    // "ff"
console.log((255).toString(2));     // "11111111"
console.log((0.5).toString(2));     // "0.1"
console.log((1234.5678).toFixed(1));       // "1234.6"
console.log((1234.5678).toPrecision(6));   // "1234.57"
console.log((12345).toExponential(2));     // "1.23e+4"
```

### Classic traps

```js
// 1) map(parseInt) passes (value, index, array); index is used as radix!
console.log(["1", "2", "3"].map(parseInt));   // [ 1, NaN, NaN ]
console.log(["1", "2", "3"].map(Number));     // [ 1, 2, 3 ]
console.log(["1", "2", "3"].map(s => parseInt(s, 10))); // [ 1, 2, 3 ]

// 2) parseInt stringifies its input first
console.log(parseInt(0.0000005));   // 5   (String(0.0000005) is "5e-7")
console.log(parseInt(1e21));        // 1   (String(1e21) is "1e+21")

// 3) global isNaN coerces, Number.isNaN does not
console.log(isNaN("abc"));          // true   (coerced to NaN first)
console.log(Number.isNaN("abc"));   // false  (it is a string, not the value NaN)
```

A robust "parse a user number" helper:

```js
function toNumber(input) {
  if (typeof input === "number") return Number.isFinite(input) ? input : null;
  if (typeof input !== "string" || input.trim() === "") return null;
  const n = Number(input.replace(/,/g, ""));   // allow "1,234.5"
  return Number.isFinite(n) ? n : null;
}
console.log(toNumber("1,234.5"));   // 1234.5
console.log(toNumber(""));          // null
console.log(toNumber("12abc"));     // null
console.log(toNumber(Infinity));    // null
```

---

## 5. Intl.NumberFormat

`Intl.NumberFormat` formats numbers using **locale** rules (separators, currency symbols, grouping) without manual string work.

```js
const n = 1234567.891;
console.log(n.toLocaleString("en-US"));   // "1,234,567.891"
console.log(n.toLocaleString("de-DE"));   // "1.234.567,891"
console.log(n.toLocaleString("en-IN"));   // "12,34,567.891"
```

### Currency, percent, units

```js
const usd = new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" });
console.log(usd.format(1234.5));          // "$1,234.50"

const eur = new Intl.NumberFormat("de-DE", { style: "currency", currency: "EUR" });
console.log(eur.format(1234.5));          // "1.234,50 €"

const pct = new Intl.NumberFormat("en-US", { style: "percent", maximumFractionDigits: 1 });
console.log(pct.format(0.256));           // "25.6%"

const speed = new Intl.NumberFormat("en-US", { style: "unit", unit: "kilometer-per-hour" });
console.log(speed.format(50));            // "50 km/h"

const fixed = new Intl.NumberFormat("en-US", { minimumFractionDigits: 2 });
console.log(fixed.format(5));             // "5.00"
```

Creating the formatter **once** and reusing it is faster than calling `toLocaleString` in a loop, because locale data lookup is done at construction.

```js
// Compact notation
const compact = new Intl.NumberFormat("en-US", { notation: "compact" });
console.log(compact.format(1234567));     // "1.2M"
console.log(compact.format(950));         // "950"

const compactLong = new Intl.NumberFormat("en-US", {
  notation: "compact",
  compactDisplay: "long",
});
console.log(compactLong.format(1234567)); // "1.2 million"

// Sign display and currency accounting style
const delta = new Intl.NumberFormat("en-US", { signDisplay: "exceptZero" });
console.log(delta.format(5));             // "+5"
console.log(delta.format(-5));            // "-5"
console.log(delta.format(0));             // "0"

const acct = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD",
  currencySign: "accounting",
});
console.log(acct.format(-12.5));          // "($12.50)"

// BigInt is supported
console.log(new Intl.NumberFormat("en-US").format(123456789012345678901234567890n));
// "123,456,789,012,345,678,901,234,567,890"

// Break the output into typed pieces for custom rendering
console.log(usd.formatToParts(1234.5).map(p => p.type));
// [ 'currency', 'integer', 'group', 'integer', 'decimal', 'fraction' ]
```

Related APIs: `Intl.PluralRules` (singular/plural categories), `Intl.ListFormat`, `Intl.RelativeTimeFormat`.

```js
const list = new Intl.ListFormat("en", { style: "long", type: "conjunction" });
console.log(list.format(["red", "green", "blue"]));   // "red, green, and blue"

const pr = new Intl.PluralRules("en", { type: "ordinal" });
console.log(pr.select(2));    // "two"
console.log(pr.select(3));    // "few"
```

---

## 6. String Basics and Methods

Strings are **immutable sequences of UTF-16 code units**. Every method returns a **new** string.

```js
const s = "Hello, World";
console.log(s.length);          // 12
console.log(s[0]);              // "H"
console.log(s.at(-1));          // "d"
console.log(s.toUpperCase());   // "HELLO, WORLD"
console.log(s.toLowerCase());   // "hello, world"
console.log(s.trim());          // "Hello, World"

s[0] = "J";                     // silently ignored (throws in strict mode)
console.log(s);                 // "Hello, World"
```

Quotes: `'single'`, `"double"` (same thing) and `` `backtick` `` (template literal).

### The method toolbox

Searching:

```js
const t = "the quick brown fox";
console.log(t.indexOf("quick"));      // 4
console.log(t.indexOf("cat"));        // -1
console.log(t.lastIndexOf("o"));      // 17
console.log(t.includes("brown"));     // true
console.log(t.startsWith("the"));     // true
console.log(t.endsWith("fox"));       // true
console.log(t.search(/b\w+/));        // 10
```

Extracting:

```js
const w = "JavaScript";
console.log(w.slice(0, 4));      // "Java"
console.log(w.slice(-6));        // "Script"     (negative counts from the end)
console.log(w.substring(4));     // "Script"
console.log(w.substring(-3));    // "JavaScript" (negative treated as 0 !)
console.log(w.slice(4, 2));      // ""           (start > end gives empty)
console.log(w.substring(4, 2));  // "va"         (substring swaps the arguments)
```

Prefer `slice` over `substring`; `substr` is deprecated.

Transforming:

```js
console.log("ab".repeat(3));              // "ababab"
console.log("5".padStart(3, "0"));        // "005"
console.log("abc".padEnd(6, "-"));        // "abc---"
console.log("  hi  ".trimStart());        // "hi  "
console.log("  hi  ".trimEnd());          // "  hi"
console.log("a-b-c".replace("-", "+"));   // "a+b-c"      (only the first)
console.log("a-b-c".replaceAll("-", "+")); // "a+b+c"
console.log("a,b,,c".split(","));         // [ 'a', 'b', '', 'c' ]
console.log("abc".split(""));             // [ 'a', 'b', 'c' ]
console.log("a-b-c".split("-", 2));       // [ 'a', 'b' ]
console.log(["x", "y"].join("/"));        // "x/y"
```

**Comparison and locale-aware sorting.** `<`, `>` and default `sort` compare UTF-16 code units, which is wrong for many languages.

```js
console.log("a" < "B");                    // false   ("a" is 97, "B" is 66)
console.log(["b", "a", "C", "ä"].sort());  // [ 'C', 'a', 'b', 'ä' ]
console.log(["b", "a", "C", "ä"].sort((x, y) => x.localeCompare(y)));
// [ 'a', 'ä', 'b', 'C' ]

// Case and accent insensitive compare
const eq = (a, b) => a.localeCompare(b, undefined, { sensitivity: "base" }) === 0;
console.log(eq("resume", "Résumé"));       // true

// Numeric-aware sorting
const files = ["file10", "file2", "file1"];
console.log(files.sort(new Intl.Collator(undefined, { numeric: true }).compare));
// [ 'file1', 'file2', 'file10' ]
```

**Case conversion is not always 1:1.**

```js
console.log("ß".toUpperCase());           // "SS"
console.log("İ".toLowerCase().length);    // 2   ("i" + combining dot above)
console.log("istanbul".toLocaleUpperCase("tr")); // "İSTANBUL"
```

**Raw strings and well-formedness.**

```js
console.log(String.raw`C:\new\table`);    // C:\new\table   (backslashes kept)
console.log("\uD800".isWellFormed());     // false  (lone surrogate, ES2024)
console.log("ok".isWellFormed());         // true
console.log("a\uD800".toWellFormed());    // "a\uFFFD"
```

**Strings in loops.** Concatenating with `+=` in a loop is fine in modern engines (they use ropes). Building very large output is still often clearer with an array and `join`.

```js
const parts = [];
for (let i = 1; i <= 3; i++) parts.push(`item${i}`);
console.log(parts.join(", "));            // "item1, item2, item3"
```

---

## 7. Template Literals

Backtick strings support **interpolation** and **multi-line text**.

```js
const name = "Asha";
const qty = 3;
console.log(`Hello, ${name}! You have ${qty * 2} items.`);
// Hello, Asha! You have 6 items.

const poem = `Roses are red,
Violets are blue`;
console.log(poem.split("\n").length);   // 2
```

Any expression is allowed inside `${}`:

```js
console.log(`${qty > 1 ? "items" : "item"}`);    // "items"
console.log(`Sum: ${[1, 2, 3].reduce((a, b) => a + b)}`);  // "Sum: 6"
console.log(`Nested: ${`inner ${qty}`}`);        // "Nested: inner 3"
```

- Values are converted with `String(value)`. Objects become `[object Object]` unless they define `toString`.
- `null` and `undefined` become the text `"null"` / `"undefined"`.
- Escape a backtick with `\`` and a placeholder with `\${`.

```js
console.log(`${{ a: 1 }}`);          // "[object Object]"
console.log(`${[1, 2, 3]}`);         // "1,2,3"
console.log(`${null} and ${undefined}`);  // "null and undefined"
console.log(`Cost: \${price}`);      // "Cost: ${price}"
console.log(`${JSON.stringify({ a: 1 })}`);  // '{"a":1}'
```

Building HTML/SQL by interpolation is **dangerous** (injection). Use escaping helpers or parameterised queries.

### Tagged templates

A **tag** is a function called with the string pieces and the interpolated values.

```js
function tag(strings, ...values) {
  console.log(strings);        // [ 'a ', ' b ', ' c' ]
  console.log(values);         // [ 1, 2 ]
  console.log(strings.raw);    // raw (unescaped) versions
  return "done";
}
console.log(tag`a ${1} b ${2} c`);   // "done"
```

Real use: safe HTML escaping.

```js
const escapeHtml = s => String(s).replace(/[&<>"']/g, c => ({
  "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;",
}[c]));

function html(strings, ...values) {
  return strings.reduce((out, str, i) =>
    out + str + (i < values.length ? escapeHtml(values[i]) : ""), "");
}

const userInput = '<script>alert("x")</script>';
console.log(html`<p>${userInput}</p>`);
// <p>&lt;script&gt;alert(&quot;x&quot;)&lt;/script&gt;</p>
```

Other facts:

- `String.raw` is a built-in tag that returns the raw text.
- The `strings` array is **frozen** and the same object is reused for every call from one call site (useful for caching).
- Libraries such as styled-components, lit-html and GraphQL `gql` are built on tagged templates.

---

## 8. Unicode and normalize

JavaScript strings use **UTF-16**. Common characters take one 16-bit unit; characters outside the Basic Multilingual Plane (many emoji, rare CJK) take **two** units, called a *surrogate pair*.

```js
console.log("A".length);       // 1
console.log("é".length);       // 1
console.log("😀".length);      // 2   (!)
console.log("😀".charCodeAt(0));   // 55357 (high surrogate)
console.log("😀".codePointAt(0));  // 128512 (the real code point U+1F600)
```

### Code units vs code points vs graphemes

| Level | Iteration | Example `"👨‍👩‍👧"` |
|-------|-----------|------------------|
| UTF-16 code units | `str.length`, `str[i]` | 8 |
| Code points | `[...str]`, `for...of` | 5 |
| Grapheme clusters (what users see) | `Intl.Segmenter` | 1 |

```js
const family = "👨‍👩‍👧";
console.log(family.length);              // 8
console.log([...family].length);         // 5   (3 people + 2 zero-width joiners)

const seg = new Intl.Segmenter("en", { granularity: "grapheme" });
console.log([...seg.segment(family)].length);   // 1

console.log(String.fromCodePoint(128512));      // "😀"
console.log("\u{1F600}" === "😀");              // true
console.log("😀".split(""));                    // [ '\ud83d', '\ude00' ] (broken in half)
console.log([..."😀"]);                         // [ '😀' ]
```

Reversing a string correctly:

```js
console.log("héllo 😀".split("").reverse().join(""));   // broken emoji
console.log([...("héllo 😀")].reverse().join(""));      // "😀 olléh"
```

### Normalization

The same visible character can be encoded in more than one way.

```js
const a = "\u00e9";        // "é"  one code point (precomposed)
const b = "e\u0301";       // "é"  "e" + combining acute accent
console.log(a === b);                 // false
console.log(a.length, b.length);      // 1 2
console.log(a === b.normalize());     // true   (default form is NFC)
```

Forms:

| Form | Meaning |
|------|---------|
| `NFC` (default) | canonical composition (shortest) |
| `NFD` | canonical decomposition (base + marks) |
| `NFKC` | compatibility composition (also folds look-alikes) |
| `NFKD` | compatibility decomposition |

```js
console.log("\u00e9".normalize("NFD").length);   // 2
console.log("ﬁ".normalize("NFKC"));              // "fi"
console.log("²".normalize("NFKC"));              // "2"
console.log("Ａ".normalize("NFKC"));             // "A"   (full-width A)
```

Practical recipes:

```js
// Remove accents (for search / slugs)
const stripAccents = s => s.normalize("NFD").replace(/\p{M}/gu, "");
console.log(stripAccents("Crème Brûlée"));       // "Creme Brulee"

// Always normalize before comparing or storing user-supplied identifiers
const same = (x, y) => x.normalize("NFC") === y.normalize("NFC");
console.log(same("\u00e9", "e\u0301"));          // true

// Case-insensitive, accent-insensitive search
const norm = s => s.normalize("NFD").replace(/\p{M}/gu, "").toLowerCase();
console.log(norm("RÉSUMÉ").includes("resume"));  // true
```

Other Unicode notes:

- Use the `u` (or `v`) RegExp flag so `.` and character classes work on code points, and `\p{...}` property escapes are available.
- Security: look-alike characters (Cyrillic "а" vs Latin "a") enable spoofing; `NFKC` does **not** fix cross-script homoglyphs.
- When counting characters for a user-facing limit (like a tweet), count graphemes, not `length`.

---

## 9. Dates and Timezone Pitfalls

A `Date` stores a single number: **milliseconds since 1970-01-01T00:00:00Z** (the Unix epoch). Timezone is only applied when you read or print it.

```js
const now = new Date();
console.log(typeof now.getTime());    // "number"
console.log(Date.now() === new Date().getTime());   // usually true (same millisecond)

const d = new Date("2024-03-15T10:30:00Z");
console.log(d.toISOString());         // "2024-03-15T10:30:00.000Z"
console.log(d.getTime());             // 1710498600000
console.log(d.getUTCFullYear());      // 2024
console.log(d.getUTCMonth());         // 2    (months are 0-based: 0 = January)
console.log(d.getUTCDate());          // 15
console.log(d.getUTCDay());           // 5    (0 = Sunday, so 5 = Friday)
```

### The classic pitfalls

**Pitfall 1: months are zero-based.**

```js
console.log(new Date(2024, 0, 15).getMonth());   // 0  (January)
console.log(new Date(2024, 12, 1).getFullYear()); // 2025 (month 12 rolls to next year)
```

**Pitfall 2: date-only ISO strings are parsed as UTC, date-time strings without offset as local time.**

```js
const a = new Date("2024-01-15");            // UTC midnight
const b = new Date("2024-01-15T00:00:00");   // LOCAL midnight

// In a UTC-5 timezone (US East):
console.log(a.toString());   // "Sun Jan 14 2024 19:00:00 GMT-0500 (Eastern Standard Time)"  <- previous day!
console.log(b.toString());   // "Mon Jan 15 2024 00:00:00 GMT-0500 (Eastern Standard Time)"
```

Rule of thumb: the output of `toString()`, `getHours()` etc. depends on the machine's timezone; `toISOString()` and `getUTC*()` do not.

**Pitfall 3: invalid dates do not throw.**

```js
const bad = new Date("not a date");
console.log(bad.toString());         // "Invalid Date"
console.log(bad.getTime());          // NaN
console.log(Number.isNaN(bad.getTime()));  // true  (the way to check validity)
// bad.toISOString() throws RangeError: Invalid time value
```

**Pitfall 4: mutation and overflow.** Setters mutate the date and roll over.

```js
const d = new Date(2024, 0, 31);     // Jan 31, 2024 (local)
d.setMonth(1);                       // February has only 29 days in 2024
console.log(d.getMonth(), d.getDate());   // 2 2   -> March 2!

const copy = new Date(d);            // always copy before mutating shared dates
copy.setDate(copy.getDate() + 30);
console.log(copy > d);               // true
```

**Pitfall 5: non-standard string formats are implementation-defined.**

```js
// Only the ISO format is guaranteed. Avoid these:
new Date("03/05/2024");       // March 5 or May 3? depends on the engine / locale
new Date("March 5, 2024");    // works in practice, but not specified
```

**Daylight Saving Time (DST) means a day is not always 24 hours.**

```js
// In America/New_York, 2024-03-10 only has 23 hours (clocks jump forward)
const msPerDay = 24 * 60 * 60 * 1000;
const start = new Date(2024, 2, 10);   // local midnight Mar 10
const end   = new Date(2024, 2, 11);   // local midnight Mar 11
console.log((end - start) / msPerDay); // 0.9583333333333334 in New York, 1 elsewhere
```

To count calendar days reliably, do the math in UTC:

```js
function diffDays(a, b) {
  const utcA = Date.UTC(a.getFullYear(), a.getMonth(), a.getDate());
  const utcB = Date.UTC(b.getFullYear(), b.getMonth(), b.getDate());
  return Math.round((utcB - utcA) / 86_400_000);
}
console.log(diffDays(new Date(2024, 2, 10), new Date(2024, 2, 11)));   // 1
```

**Timezone details.**

```js
console.log(Intl.DateTimeFormat().resolvedOptions().timeZone);  // e.g. "Europe/Berlin"
console.log(new Date().getTimezoneOffset());   // minutes; UTC+1 gives -60 (sign is inverted!)
```

- `Date` can only represent **the system timezone and UTC**. For other zones use `Intl.DateTimeFormat` with `timeZone`, or a library.
- Store and transmit **UTC timestamps / ISO strings with `Z`**; convert to local only for display.
- Local times that do not exist (spring forward) or occur twice (fall back) are resolved differently per engine.
- Arithmetic: `date2 - date1` gives milliseconds (subtraction coerces to numbers); `date1 + 1` concatenates strings (`Date` prefers string coercion for `+`).

```js
const t1 = new Date("2024-01-01T00:00:00Z");
const t2 = new Date("2024-01-02T12:00:00Z");
console.log(t2 - t1);            // 129600000
console.log((t2 - t1) / 36e5);   // 36  (hours)
console.log(typeof (t1 + 1));    // "string"
```

**JSON.** `JSON.stringify` calls `toJSON()` which returns an ISO string; `JSON.parse` does **not** turn it back into a Date.

```js
const payload = JSON.parse(JSON.stringify({ at: new Date(0) }));
console.log(payload.at);                 // "1970-01-01T00:00:00.000Z"  (string)
console.log(new Date(payload.at).getTime());  // 0
```

**Temporal.** A modern replacement (`Temporal.PlainDate`, `Temporal.ZonedDateTime`, `Temporal.Instant`) fixes most of the issues above with immutable objects and real timezone support. It is shipping in newer engines; check browser/Node support before relying on it, and use a polyfill or a library (date-fns, Luxon, Day.js) until then.

---

## 10. Intl.DateTimeFormat

Use `Intl.DateTimeFormat` (or `date.toLocaleDateString` / `toLocaleString`) to display dates for a locale and timezone without hand-written code.

```js
const d = new Date("2024-03-05T12:00:00Z");

console.log(d.toLocaleDateString("en-US", { timeZone: "UTC" }));   // "3/5/2024"
console.log(d.toLocaleDateString("en-GB", { timeZone: "UTC" }));   // "05/03/2024"
console.log(d.toLocaleDateString("de-DE", { timeZone: "UTC" }));   // "5.3.2024"
```

### Styles and options

```js
const d = new Date("2024-03-05T12:00:00Z");

console.log(new Intl.DateTimeFormat("en-US", { dateStyle: "full", timeZone: "UTC" }).format(d));
// "Tuesday, March 5, 2024"
console.log(new Intl.DateTimeFormat("en-US", { dateStyle: "medium", timeZone: "UTC" }).format(d));
// "Mar 5, 2024"
console.log(new Intl.DateTimeFormat("de-DE", { dateStyle: "long", timeZone: "UTC" }).format(d));
// "5. März 2024"

// Choose individual fields
console.log(new Intl.DateTimeFormat("en-US", {
  weekday: "short", month: "long", day: "numeric", timeZone: "UTC",
}).format(d));
// "Tue, March 5"

// Time in a specific zone
console.log(new Intl.DateTimeFormat("en-US", {
  timeStyle: "short", timeZone: "America/New_York",
}).format(d));
// "7:00 AM"     (12:00 UTC is 07:00 EST on this date)

console.log(new Intl.DateTimeFormat("en-US", {
  hour: "2-digit", minute: "2-digit", hour12: false, timeZone: "Asia/Tokyo",
}).format(d));
// "21:00"
```

Notes: `dateStyle`/`timeStyle` cannot be combined with individual fields like `month` or `hour`. Always set `timeZone` explicitly if the output must be deterministic (for example in tests).

```js
const d = new Date("2024-03-05T12:34:56Z");

// formatToParts for custom layouts
const parts = new Intl.DateTimeFormat("en-US", {
  year: "numeric", month: "2-digit", day: "2-digit", timeZone: "UTC",
}).formatToParts(d);
console.log(parts.map(p => `${p.type}:${p.value}`).join(" "));
// "month:03 literal:/ day:05 literal:/ year:2024"

// Build an ISO-like date string in a given zone
const get = (type) => parts.find(p => p.type === type).value;
console.log(`${get("year")}-${get("month")}-${get("day")}`);   // "2024-03-05"

// formatRange
const dtf = new Intl.DateTimeFormat("en-US", { dateStyle: "medium", timeZone: "UTC" });
console.log(dtf.formatRange(new Date("2024-03-05"), new Date("2024-03-09")));
// "Mar 5 – 9, 2024"

// Relative time
const rtf = new Intl.RelativeTimeFormat("en", { numeric: "auto" });
console.log(rtf.format(-1, "day"));    // "yesterday"
console.log(rtf.format(3, "day"));     // "in 3 days"
console.log(rtf.format(-2, "month"));  // "2 months ago"

// Which timezone and calendar is actually used?
const ro = new Intl.DateTimeFormat("en-US").resolvedOptions();
console.log(ro.locale, ro.calendar, ro.timeZone);   // e.g. "en-US gregory America/Chicago"
```

- Reuse formatter instances (construction is the slow part).
- Non-Gregorian calendars are available: `new Intl.DateTimeFormat("th-TH-u-ca-buddhist").format(d)`.
- `Intl.DateTimeFormat` handles DST correctly for IANA zones such as `"America/New_York"` - this is the standard way to show a time in another zone with plain `Date`.

---

## 11. RegExp Basics and Flags

A regular expression (regex) describes a **text pattern**. Two ways to create one:

```js
const re1 = /hello/i;                  // literal (compiled once)
const re2 = new RegExp("hello", "i");  // constructor (use for dynamic patterns)
console.log(re1.test("Say HELLO"));    // true
console.log("Say HELLO".match(re1));   // [ 'HELLO', index: 4, input: 'Say HELLO', groups: undefined ]
```

Core syntax:

| Syntax | Meaning |
|--------|---------|
| `.` | any char except newline |
| `\d` `\w` `\s` | digit, word char `[A-Za-z0-9_]`, whitespace |
| `\D` `\W` `\S` | the opposites |
| `[abc]` `[^abc]` `[a-z]` | class, negated class, range |
| `^` `$` | start / end of input (or line with `m`) |
| `\b` `\B` | word boundary / not boundary |
| `*` `+` `?` | 0+, 1+, 0 or 1 |
| `{n}` `{n,m}` | exact / range count |
| `a\|b` | alternation |
| `(...)` | capture group |
| `(?:...)` | non-capturing group |

```js
console.log(/^\d{3}-\d{4}$/.test("555-1234"));   // true
console.log(/colou?r/.test("color"));            // true
console.log("a1b22c333".match(/\d+/g));          // [ '1', '22', '333' ]
console.log("one two".split(/\s+/));             // [ 'one', 'two' ]
```

### Flags

| Flag | Name | Effect |
|------|------|--------|
| `g` | global | find all matches; enables `lastIndex` state |
| `i` | ignore case | case-insensitive |
| `m` | multiline | `^` and `$` match at line boundaries |
| `s` | dotAll | `.` also matches newline |
| `u` | unicode | code point matching, `\p{...}`, `\u{...}` |
| `v` | unicodeSets | superset of `u`; set operations and string properties (ES2024) |
| `y` | sticky | match only at exactly `lastIndex` |
| `d` | hasIndices | adds start/end indices to the result |

```js
console.log("Line1\nLine2".match(/^Line\d$/gm));   // [ 'Line1', 'Line2' ]
console.log(/a.b/.test("a\nb"));                   // false
console.log(/a.b/s.test("a\nb"));                  // true
console.log(/\p{Lu}/u.test("É"));                  // true  (uppercase letter)
console.log("Ab1".match(/\p{L}/gu));               // [ 'A', 'b' ]
console.log("😀".match(/./gu).length);             // 1   (without u it is 2)
```

**The `g` flag is stateful** - a classic bug when reusing a regex with `test` or `exec`:

```js
const re = /a/g;
console.log(re.test("aa"));   // true   (lastIndex becomes 1)
console.log(re.test("aa"));   // true   (lastIndex becomes 2)
console.log(re.test("aa"));   // false  (no more; lastIndex reset to 0)
console.log(re.lastIndex);    // 0
// Fix: do not use g with test(), or create a new regex each time
```

Greedy vs lazy:

```js
const html = "<b>x</b><b>y</b>";
console.log(html.match(/<b>.*<\/b>/)[0]);    // "<b>x</b><b>y</b>"  (greedy)
console.log(html.match(/<b>.*?<\/b>/)[0]);   // "<b>x</b>"          (lazy)
```

```js
// d flag: indices of matches and groups
const m = /(?<year>\d{4})/d.exec("in 2024!");
console.log(m.indices[0]);             // [ 3, 7 ]
console.log(m.indices.groups.year);    // [ 3, 7 ]

// v flag: set subtraction and intersection inside classes
console.log("Ab1é".match(/[\p{L}--[a-z]]/gv));   // [ 'A', 'é' ]
console.log("a1_".match(/[\w&&\D]/gv));          // [ 'a', '_' ]

// Backreferences
console.log(/(\w)\1/.exec("hello")[0]);          // "ll"
console.log(/(?<c>\w)\k<c>/.exec("hello")[0]);   // "ll"

// Escaping user input for a dynamic pattern
const escapeRe = s => s.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
const userText = "1+1=2?";
console.log(new RegExp(escapeRe(userText)).test("is 1+1=2? yes"));   // true
```

Newer engines also provide `RegExp.escape()`; the helper above works everywhere.

**Catastrophic backtracking (ReDoS).** Nested quantifiers on overlapping patterns can take exponential time on failing input.

```js
// DANGEROUS: do not run on long non-matching input
// /^(a+)+$/.test("aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa!");
```

Avoid nested quantifiers like `(a+)+`, `(.*)*`; use atomic-style rewrites, cap input length, or validate in code instead of one giant regex. Do not validate email addresses with a monster regex - use a simple check and send a confirmation email.

Other useful methods:

```js
console.log("a1b2c".split(/(\d)/));          // [ 'a', '1', 'b', '2', 'c' ]  (captures are kept)
console.log("2024-03-05".search(/\d{2}-/));  // 2
const sticky = /foo/y;
console.log(sticky.sticky, sticky.flags);    // true "y"
console.log(/a/gi.flags);                    // "gi"
console.log(/a/gi.source);                   // "a"
```

---

## 12. Groups, Named Groups and Lookaround

Parentheses create **capture groups**. Their text is available as `match[1]`, `match[2]`, ... (numbered from left parenthesis).

```js
const m = /(\d{4})-(\d{2})-(\d{2})/.exec("Date: 2024-03-05");
console.log(m[0]);       // "2024-03-05"  (entire match)
console.log(m[1]);       // "2024"
console.log(m[2]);       // "03"
console.log(m[3]);       // "05"
console.log(m.index);    // 6
```

Use `(?:...)` when you need grouping but not capturing (faster, keeps numbers tidy):

```js
console.log("abab".match(/(?:ab)+/)[0]);   // "abab"
```

### Named groups

Give groups a name with `(?<name>...)`; read them from `match.groups`.

```js
const re = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;
const { groups } = re.exec("Date: 2024-03-05");
console.log(groups.year);    // "2024"
console.log(groups.month);   // "03"

// Destructure directly
const { year, month, day } = "2024-03-05".match(re).groups;
console.log(`${day}/${month}/${year}`);   // "05/03/2024"

// Reuse the name later in the pattern
console.log(/(?<q>['"]).*?\k<q>/.exec(`say "hi" now`)[0]);   // '"hi"'

// Optional group that did not participate is undefined
console.log(/(a)?b/.exec("b"));   // [ 'b', undefined, index: 0, input: 'b', groups: undefined ]
```

### Lookahead and lookbehind

Lookarounds assert something about the surrounding text **without consuming it**.

| Syntax | Name | Meaning |
|--------|------|---------|
| `(?=...)` | positive lookahead | followed by ... |
| `(?!...)` | negative lookahead | NOT followed by ... |
| `(?<=...)` | positive lookbehind | preceded by ... |
| `(?<!...)` | negative lookbehind | NOT preceded by ... |

```js
console.log("50% of 20".match(/\d+(?=%)/)[0]);            // "50"
console.log("50% of 20".match(/\d+(?!%)\b/g));            // [ '20' ]   (see note below)
console.log("$42 and €17".match(/(?<=\$)\d+/)[0]);        // "42"
console.log("$42 and 17".match(/(?<!\$)\b\d+/g));         // [ '17' ]
```

> Note: `\d+(?!%)` alone would match `5` in `50%` (backtracking shortens the digits); adding `\b` forces the full number.

Practical patterns:

```js
// Thousands separators with a lookahead
console.log("1234567.89".replace(/\B(?=(\d{3})+(?!\d))/g, ","));
// "1,234,567.89"   (it would also touch the decimals in longer fractions; use Intl.NumberFormat in real code)

// Password rule check: at least 8 chars, one digit, one uppercase
const strong = /^(?=.*\d)(?=.*[A-Z]).{8,}$/;
console.log(strong.test("Passw0rdX"));   // true
console.log(strong.test("password"));    // false

// camelCase to snake_case
console.log("myVariableName".replace(/(?<=[a-z])(?=[A-Z])/g, "_").toLowerCase());
// "my_variable_name"
```

Lookbehind in JavaScript supports **variable length** patterns (unlike many other regex engines) and is evaluated right-to-left.

```js
console.log("USD 10, EUR 20".match(/(?<=USD |EUR )\d+/g));   // [ '10', '20' ]
```

Browser support note: lookbehind and named groups are supported in all current evergreen browsers and Node 10+ (old Safari lacked lookbehind until 16.4).

---

## 13. matchAll, replace with a Function and Sticky Matching

### Match vs matchAll

```js
const text = "a1 b22 c333";

console.log(text.match(/\d+/));    // first match only, with index/groups details
console.log(text.match(/\d+/g));   // [ '1', '22', '333' ]  (all, but no group info)
```

`matchAll` returns an **iterator of full match objects** (with groups and index). The regex **must** have the `g` flag, otherwise a `TypeError` is thrown.

```js
const matches = [...text.matchAll(/([a-z])(\d+)/g)];
console.log(matches.length);                 // 3
console.log(matches[1][0], matches[1][1], matches[1][2]);   // "b22" "b" "22"
console.log(matches[1].index);               // 3

for (const m of "k1=v1;k2=v2".matchAll(/(?<key>\w+)=(?<val>\w+)/g)) {
  console.log(m.groups.key, m.groups.val);
}
// k1 v1
// k2 v2
```

### Replace

`replace` accepts a string or a function as the second argument. Without the `g` flag only the **first** match is replaced.

```js
console.log("a-b-c".replace(/-/, "+"));      // "a+b-c"
console.log("a-b-c".replace(/-/g, "+"));     // "a+b+c"
console.log("a-b-c".replaceAll(/-/g, "+"));  // "a+b+c"   (replaceAll with a regex requires g)
```

Special replacement patterns in a string:

| Pattern | Inserts |
|---------|---------|
| `$&` | the whole match |
| `$1`...`$99` | numbered group |
| `$<name>` | named group |
| `` $` `` / `$'` | text before / after the match |
| `$$` | a literal `$` |

```js
console.log("John Smith".replace(/(\w+) (\w+)/, "$2, $1"));     // "Smith, John"
console.log("2024-03-05".replace(
  /(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})/, "$<d>/$<m>/$<y>"));    // "05/03/2024"
console.log("cost: 5".replace(/\d+/, "$$$&"));                    // "cost: $5"
```

### Replacer functions

The function receives `(match, p1, p2, ..., offset, string, groups)` and returns the replacement text.

```js
console.log("price: 10, 20".replace(/\d+/g, n => n * 2));     // "price: 20, 40"

// Named groups arrive as the LAST argument (an object)
const out = "2024-03-05".replace(
  /(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})/,
  (...args) => {
    const groups = args.at(-1);
    return `${groups.d}.${groups.m}.${groups.y}`;
  }
);
console.log(out);   // "05.03.2024"

// Template substitution with a lookup
const vars = { name: "Asha", city: "Pune" };
const tpl = "Hi {{name}} from {{city}}, {{missing}}!";
console.log(tpl.replace(/\{\{(\w+)\}\}/g, (m, key) => vars[key] ?? m));
// "Hi Asha from Pune, {{missing}}!"

// Title case
console.log("hello big world".replace(/\b\w/g, c => c.toUpperCase()));
// "Hello Big World"
```

Note: a function replacement does **not** interpret `$1` patterns in its return value; it is inserted literally.

### Sticky matching with the `y` flag

A sticky regex only matches **exactly at `lastIndex`**; it does not scan ahead. That makes it ideal for **tokenizers / lexers**.

```js
const re = /\d+/y;
re.lastIndex = 3;
console.log(re.exec("abc123")[0]);   // "123"
re.lastIndex = 0;
console.log(re.exec("abc123"));      // null  (there is no digit at index 0)
```

A tiny tokenizer:

```js
function tokenize(src) {
  const rules = [
    ["num", /\d+/y],
    ["op", /[+\-*/]/y],
    ["ws", /\s+/y],
  ];
  const tokens = [];
  let pos = 0;
  while (pos < src.length) {
    let matched = false;
    for (const [type, re] of rules) {
      re.lastIndex = pos;
      const m = re.exec(src);
      if (m) {
        if (type !== "ws") tokens.push([type, m[0]]);
        pos = re.lastIndex;
        matched = true;
        break;
      }
    }
    if (!matched) throw new SyntaxError(`Unexpected character at ${pos}: "${src[pos]}"`);
  }
  return tokens;
}

console.log(tokenize("12 + 3*4"));
// [ [ 'num', '12' ], [ 'op', '+' ], [ 'num', '3' ], [ 'op', '*' ], [ 'num', '4' ] ]
```

Summary of `lastIndex` behaviour:

| Flags | `exec` / `test` start at | After success | After failure |
|-------|--------------------------|---------------|---------------|
| none | always 0 | unchanged | unchanged |
| `g` | `lastIndex`, scanning ahead | end of match | reset to 0 |
| `y` | exactly `lastIndex` | end of match | reset to 0 |

`String.prototype.matchAll` and `replaceAll` clone the regex internally, so they are not affected by (and do not alter) your `lastIndex`.

---

## Quick Cheat Sheet

```text
NUMBERS
  0.1 + 0.2 !== 0.3            -> compare with tolerance / use integer cents
  Number.isNaN(x)              -> the only reliable NaN check
  Number.MAX_SAFE_INTEGER      -> 2**53 - 1; above it use BigInt
  Math.round(-2.5) === -2      -> rounds half toward +Infinity
  Number("12px") -> NaN        parseInt("12px") -> 12 (always give radix)
  ["1","2"].map(parseInt)      -> BUG; use map(Number)
  BigInt: 10n, no mixing with Number, no JSON, no Math.*
  Intl.NumberFormat(locale, { style, currency, notation: "compact" })

STRINGS
  immutable, UTF-16; length counts code units, [...s] counts code points
  slice(start,end) (negatives ok) > substring > substr (deprecated)
  replaceAll, at(-1), padStart, trim*, localeCompare, Intl.Collator
  `template ${expr}`, tagged: tag`a${b}`, String.raw
  s.normalize("NFC") before comparing; NFD + /\p{M}/gu strips accents
  Intl.Segmenter for user-visible characters (graphemes)

DATES
  Date = ms since epoch; months 0-based; getDay 0 = Sunday
  "2024-01-15" = UTC, "2024-01-15T00:00:00" = local
  invalid -> Number.isNaN(d.getTime())
  setters mutate + overflow; copy with new Date(d)
  store UTC/ISO "Z"; format with Intl.DateTimeFormat({ timeZone })
  day diff: use Date.UTC (DST days are 23/25 h)

REGEXP
  flags: g i m s u v y d
  g + test()/exec() is stateful (lastIndex)
  (?<name>...) -> m.groups.name       \k<name> backreference
  (?=..) (?!..) (?<=..) (?<!..)  lookaround
  matchAll needs g, returns iterator of full matches
  replace(re, fn) -> fn(match, ...groups, offset, string, namedGroups)
  y flag = match exactly at lastIndex (tokenizers)
  avoid nested quantifiers (ReDoS); escape user input before new RegExp
```

---

## Practice Questions

**1.** What does `console.log(0.1 + 0.2 === 0.3)` print, and what is a safe way to compare the two values?

**2.** What is the output of `["10", "10", "10"].map(parseInt)`?

**3.** What do `Math.round(-2.5)`, `Math.round(2.5)` and `Math.trunc(-2.5)` return?

**4.** Why does `1n + 1` throw, and how do you fix it?

**5.** What is the difference between `Number("12px")`, `parseInt("12px")` and `parseFloat("12.5px")`?

**6.** Given `const s = "😀a"`, what are `s.length` and `[...s].length`?

**7.** Why is `"\u00e9" === "e\u0301"` false, and how do you make the comparison return `true`?

**8.** In a UTC-5 timezone, what is the surprise when printing `new Date("2024-01-15")` with `toString()`?

**9.** What does the following print?
```js
const re = /a/g;
console.log(re.test("aa"), re.test("aa"), re.test("aa"));
```

**10.** Write a one-line expression that converts `"2024-03-05"` to `"05/03/2024"` using named groups and `replace`.

<details>
<summary>Answers</summary>

1. It prints `false` because the sums are stored in binary (`0.30000000000000004`). Compare with a tolerance: `Math.abs(a - b) < Number.EPSILON`, or work in integers (cents).

2. `[10, NaN, 2]`. `map` passes `(value, index)`, so the index is used as the radix: radix 0 is treated as 10, radix 1 is invalid (`NaN`), radix 2 parses `"10"` as binary 2. Use `map(Number)` or `map(s => parseInt(s, 10))`.

3. `Math.round(-2.5)` is `-2`, `Math.round(2.5)` is `3` (ties go toward positive infinity), `Math.trunc(-2.5)` is `-2` (drops the fraction).

4. BigInt and Number cannot be mixed in arithmetic (`TypeError`). Convert explicitly: `1n + BigInt(1)` gives `2n`, or `Number(1n) + 1` gives `2` (the latter can lose precision for huge values).

5. `Number("12px")` is `NaN` (strict, the whole string must be numeric); `parseInt("12px")` is `12` (reads leading integer digits); `parseFloat("12.5px")` is `12.5` (reads a leading decimal number).

6. `s.length` is `3` (the emoji is a surrogate pair of 2 units plus 1 for `a`); `[...s].length` is `2` (iterates by code point).

7. The first is the single precomposed code point U+00E9; the second is `e` plus the combining acute accent U+0301. Normalize both: `"\u00e9".normalize() === "e\u0301".normalize()` is `true` (NFC).

8. A date-only ISO string is parsed as UTC midnight, so in UTC-5 `toString()` shows `Sun Jan 14 2024 19:00:00 GMT-0500`, the previous day. Use `toISOString()` / `getUTC*()` or parse `"2024-01-15T00:00:00"` for local midnight.

9. `true true false`. The `g` flag keeps `lastIndex` state between calls: it becomes 1, then 2, then the third search fails and resets it to 0.

10. `"2024-03-05".replace(/(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})/, "$<d>/$<m>/$<y>")` returns `"05/03/2024"`.

</details>
