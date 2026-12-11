# JavaScript Expressions & Operators
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Expressions vs Statements](#1-expressions-vs-statements)
2. [Arithmetic Operators](#2-arithmetic-operators)
3. [Assignment Operators](#3-assignment-operators)
4. [Logical Operators (`&&`, `||`, `!`, `??`) and Logical Assignment](#4-logical-operators-----and-logical-assignment)
5. [Comparison Operators](#5-comparison-operators)
6. [Equality: `==`, `===`, `Object.is`](#6-equality---objectis)
7. [Type Coercion Table](#7-type-coercion-table)
8. [Ternary (Conditional) Operator](#8-ternary-conditional-operator)
9. [Comma Operator](#9-comma-operator)
10. [`typeof`, `instanceof`, `in`, `delete`, `void`](#10-typeof-instanceof-in-delete-void)
11. [Optional Chaining (`?.`)](#11-optional-chaining-)
12. [Nullish Coalescing (`??`)](#12-nullish-coalescing-)
13. [Spread and Rest (`...`)](#13-spread-and-rest-)
14. [Destructuring](#14-destructuring)
15. [Operator Precedence & Associativity](#15-operator-precedence--associativity)
16. [Short-Circuit Evaluation](#16-short-circuit-evaluation)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. Expressions vs Statements

- An **expression** produces a **value**: `2 + 3`, `"hi"`, `x > 5`, `fn()`.
- A **statement** performs an **action** and does not produce a value you can use: `if`, `for`, `let x = 1;`, `return`.
- Anywhere JavaScript expects a value, you can put an expression.

```javascript
let total = 2 + 3;      // "2 + 3" is an expression; the whole line is a statement
console.log(total * 2); // 10  (total * 2 is an expression used as an argument)
```

An **expression statement** is an expression used as a statement, e.g. `fn();` or `x = 5;`.

```javascript
let a;
console.log(a = 5);   // 5   (assignment is an expression: it evaluates to the assigned value)
```

You cannot put a statement where an expression is required:

```javascript
// const x = if (true) { 1 };   // SyntaxError: 'if' is a statement
const x = true ? 1 : 2;         // use the ternary expression instead
```

- Function **declarations** are statements; function **expressions** are values (see the functions note).
- A line starting with `{` is parsed as a **block**, not an object literal. Wrap in parentheses to force an expression:

```javascript
// { a: 1 }              // parsed as a block with a label "a:" -> not an object
const o = ({ a: 1 });    // parenthesised: object literal expression
console.log(o);          // { a: 1 }
```

---

## 2. Arithmetic Operators

| Operator | Name           | Example   | Result |
|----------|----------------|-----------|--------|
| `+`      | addition       | `5 + 2`   | `7`    |
| `-`      | subtraction    | `5 - 2`   | `3`    |
| `*`      | multiplication | `5 * 2`   | `10`   |
| `/`      | division       | `5 / 2`   | `2.5`  |
| `%`      | remainder      | `5 % 2`   | `1`    |
| `**`     | exponentiation | `2 ** 3`  | `8`    |
| `++`     | increment      | `x++`     | x + 1  |
| `--`     | decrement      | `x--`     | x - 1  |

```javascript
console.log(10 / 3);    // 3.3333333333333335
console.log(10 % 3);    // 1
console.log(2 ** 10);   // 1024
```

> JavaScript has **one** number type for ordinary numbers (64-bit float). `5 / 2` is `2.5`, not `2`. Use `Math.trunc(5 / 2)` or `Math.floor` for integer division.

**Prefix vs postfix** increment:

```javascript
let i = 5;
console.log(i++);   // 5  (returns old value, then increments)
console.log(i);     // 6
console.log(++i);   // 7  (increments first, then returns new value)
```

**`+` is overloaded**: if either operand is a string, it concatenates. Other arithmetic operators convert to numbers.

```javascript
console.log("5" + 2);    // "52"
console.log("5" - 2);    // 3
console.log("5" * "2");  // 10
console.log(1 + 2 + "3"); // "33"  (left to right: 3 + "3")
console.log("1" + 2 + 3); // "123"
```

**`%` keeps the sign of the dividend** (left operand) - it is a remainder, not a mathematical modulo:

```javascript
console.log(-7 % 3);              // -1
console.log(7 % -3);              // 1
const mod = (n, m) => ((n % m) + m) % m;
console.log(mod(-7, 3));          // 2
```

**Floating point precision:**

```javascript
console.log(0.1 + 0.2);                          // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);                  // false
console.log(Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON); // true
```

**Special numeric values:**

```javascript
console.log(1 / 0);       // Infinity
console.log(-1 / 0);      // -Infinity
console.log(0 / 0);       // NaN
console.log("abc" * 2);   // NaN
console.log(NaN === NaN); // false
console.log(Number.isNaN(NaN)); // true
```

- `**` is **right associative**: `2 ** 3 ** 2` is `2 ** (3 ** 2)` = `512`.
- A unary operator directly before `**` is a `SyntaxError`; use parentheses: `(-2) ** 2` is `4`, `-(2 ** 2)` is `-4`.
- **BigInt** uses the same operators but cannot be mixed with `Number`:

```javascript
console.log(2 ** 3 ** 2);       // 512
// console.log(-2 ** 2);        // SyntaxError
console.log((-2) ** 2);         // 4

const big = 9007199254740993n;
console.log(big + 1n);          // 9007199254740994n
// console.log(big + 1);        // TypeError: Cannot mix BigInt and other types
console.log(7n / 2n);           // 3n  (BigInt division truncates)
console.log(Number.MAX_SAFE_INTEGER); // 9007199254740991
```

- Unary `+` is the shortest way to convert to number: `+"42"` is `42`, `+""` is `0`, `+"abc"` is `NaN`.
- Bitwise operators (`& | ^ ~ << >> >>>`) convert operands to **32-bit integers**:

```javascript
console.log(5 & 3);     // 1   (0101 & 0011)
console.log(5 | 3);     // 7
console.log(5 ^ 3);     // 6
console.log(~5);        // -6
console.log(1 << 4);    // 16
console.log(-16 >> 2);  // -4  (sign-preserving)
console.log(-16 >>> 28); // 15 (zero-fill)
console.log(3.7 | 0);   // 3   (truncate trick)
```

---

## 3. Assignment Operators

`=` stores a value in a variable. Compound operators combine an operation with assignment.

| Operator | Same as        | Operator | Same as          |
|----------|----------------|----------|------------------|
| `x += y` | `x = x + y`    | `x **= y`| `x = x ** y`     |
| `x -= y` | `x = x - y`    | `x <<= y`| `x = x << y`     |
| `x *= y` | `x = x * y`    | `x >>= y`| `x = x >> y`     |
| `x /= y` | `x = x / y`    | `x &= y` | `x = x & y`      |
| `x %= y` | `x = x % y`    | `x \|= y`| `x = x \| y`     |

```javascript
let score = 10;
score += 5;   // 15
score *= 2;   // 30
score -= 3;   // 27
score %= 10;  // 7
console.log(score); // 7
```

- Assignment is an **expression** returning the assigned value, so it can be **chained** (right to left):

```javascript
let a, b, c;
a = b = c = 7;
console.log(a, b, c); // 7 7 7
```

- Declaring `let a = b = 5` makes `b` an **implicit global** (sloppy mode) or a `ReferenceError` (strict mode / modules). Avoid it.
- `const` prevents **reassignment**, not mutation:

```javascript
const arr = [1, 2];
arr.push(3);          // OK
console.log(arr);     // [1, 2, 3]
// arr = [];          // TypeError: Assignment to constant variable.
```

- Assignment targets can be **destructuring patterns** (section 14) and **property accesses**.
- Compound assignment evaluates the left reference **once**: `obj[next()] += 1` calls `next()` one time.
- Logical assignment operators (ES2021) are covered in the next section.

```javascript
let x = 1;
x += x++ + ++x;   // x = 1 + (1 + 3) = 5
console.log(x);   // 5
```

---

## 4. Logical Operators (`&&`, `||`, `!`, `??`) and Logical Assignment

| Operator | Name | Meaning                         |
|----------|------|---------------------------------|
| `&&`     | AND  | true if **both** are truthy     |
| `\|\|`   | OR   | true if **at least one** is truthy |
| `!`      | NOT  | flips truthiness                |
| `??`     | nullish coalescing | right side only if left is `null`/`undefined` |

```javascript
console.log(true && false);  // false
console.log(true || false);  // true
console.log(!true);          // false
```

**Falsy values** (everything else is truthy):

```
false, 0, -0, 0n, "" (empty string), null, undefined, NaN
```

```javascript
console.log(Boolean("0"));    // true  (non-empty string)
console.log(Boolean([]));     // true  (arrays are objects)
console.log(Boolean({}));     // true
console.log(Boolean("false"));// true
```

`&&` and `||` do **not** return booleans; they return **one of their operands**.

- `a || b` returns `a` if `a` is truthy, else `b`.
- `a && b` returns `a` if `a` is falsy, else `b`.

```javascript
console.log("hi" || "default");   // "hi"
console.log("" || "default");     // "default"
console.log(0 || 10);             // 10   (0 is falsy - may be unwanted!)
console.log(1 && "yes");          // "yes"
console.log(0 && "yes");          // 0
console.log(null && null.x);      // null (no error, short-circuited)
```

`!!value` converts to a real boolean:

```javascript
console.log(!!"text");   // true
console.log(!!0);        // false
```

**`||` vs `??`**: `||` treats every falsy value as "missing"; `??` only treats `null` and `undefined` as missing.

```javascript
const count = 0;
console.log(count || 10);  // 10  (bug: 0 is a valid count)
console.log(count ?? 10);  // 0
```

**Logical assignment operators (ES2021)** assign only when a condition holds, and they **short-circuit** (no assignment, and no setter call, if the condition fails).

| Operator | Equivalent            | Assigns when left is |
|----------|-----------------------|----------------------|
| `a \|\|= b` | `a \|\| (a = b)`   | falsy                |
| `a &&= b`   | `a && (a = b)`     | truthy               |
| `a ??= b`   | `a ?? (a = b)`     | `null` / `undefined` |

```javascript
const opts = { retries: 0, name: "", user: null };

opts.retries ||= 3;      // 0 is falsy -> becomes 3
opts.name    ??= "anon"; // "" is not nullish -> stays ""
opts.user    ??= "guest";// null -> "guest"
opts.token   &&= opts.token.trim(); // token is undefined -> nothing happens

console.log(opts); // { retries: 3, name: "", user: "guest" }
```

Typical uses:

```javascript
// default only when missing, keep 0 and ""
config.port ??= 8080;

// lazy-initialise a cache entry
cache[key] ??= computeExpensive(key);

// transform only when present
user.email &&= user.email.toLowerCase();
```

**Mixing `??` with `&&` / `||`** without parentheses is a `SyntaxError` (forces you to be explicit):

```javascript
// const v = a || b ?? c;       // SyntaxError
const v = (a || b) ?? c;        // OK
```

`!` double-negation precedence: `!` binds tighter than `&&`/`||`, so `!a && b` is `(!a) && b`.

---

## 5. Comparison Operators

| Operator | Meaning                  | Example    | Result  |
|----------|--------------------------|------------|---------|
| `<`      | less than                | `3 < 5`    | `true`  |
| `<=`     | less than or equal       | `5 <= 5`   | `true`  |
| `>`      | greater than             | `3 > 5`    | `false` |
| `>=`     | greater than or equal    | `4 >= 5`   | `false` |

Comparison operators always return a boolean.

```javascript
console.log(10 > 3);   // true
console.log(2 >= 2);   // true
```

- If **both operands are strings**, comparison is **lexicographic** by UTF-16 code unit.
- Otherwise operands are converted to **numbers**.

```javascript
console.log("apple" < "banana"); // true
console.log("Z" < "a");          // true  (90 < 97)
console.log("10" < "9");         // true  (string comparison: "1" < "9")
console.log("10" < 9);           // false (one is a number -> numeric: 10 < 9)
console.log(null >= 0);          // true  (null -> 0)
console.log(undefined > 0);      // false (undefined -> NaN)
console.log(NaN < 1);            // false (any comparison with NaN is false)
console.log(NaN >= 1);           // false
```

- Objects are converted to primitives through `Symbol.toPrimitive`, then `valueOf()`, then `toString()` (hint `"number"` for relational operators).
- Dates compare by timestamp:

```javascript
const d1 = new Date("2024-01-01");
const d2 = new Date("2025-01-01");
console.log(d1 < d2);     // true
console.log(d1 == d1);    // true (same reference)
console.log(d1 === new Date("2024-01-01")); // false (different objects)
console.log(+d1 === +new Date("2024-01-01")); // true (compare timestamps)
```

- For locale-aware string ordering use `localeCompare` or `Intl.Collator`:

```javascript
console.log(["b", "a", "C"].sort());                       // [ 'C', 'a', 'b' ]
console.log(["b", "a", "C"].sort((x, y) => x.localeCompare(y))); // [ 'a', 'b', 'C' ]
```

- Custom class with `valueOf`:

```javascript
class Money {
  constructor(v) { this.v = v; }
  valueOf() { return this.v; }
}
console.log(new Money(5) < new Money(10)); // true
console.log(new Money(5) == new Money(5)); // false (== on two objects compares references)
```

---

## 6. Equality: `==`, `===`, `Object.is`

| Operator       | Name             | Behaviour                                   |
|----------------|------------------|---------------------------------------------|
| `===`          | strict equality  | same type **and** same value, no coercion   |
| `!==`          | strict inequality| opposite of `===`                           |
| `==`           | loose equality   | converts types first (coercion)             |
| `!=`           | loose inequality | opposite of `==`                            |

```javascript
console.log(5 === 5);     // true
console.log(5 === "5");   // false (different types)
console.log(5 == "5");    // true  (string coerced to number)
```

> **Rule of thumb:** use `===` and `!==` by default. Use `== null` only deliberately (it matches `null` **and** `undefined`).

**Loose equality algorithm (simplified):**

1. Same type -> behaves like `===`.
2. `null == undefined` is `true`; `null`/`undefined` equal nothing else.
3. Number vs string -> string converted to number.
4. Boolean vs anything -> boolean converted to number first.
5. Object vs primitive -> object converted to primitive.
6. BigInt vs number/string -> compared by mathematical value.

```javascript
console.log(null == undefined);  // true
console.log(null == 0);          // false
console.log(null == false);      // false
console.log("" == 0);            // true
console.log("0" == false);       // true  (false -> 0, "0" -> 0)
console.log([] == false);        // true  ([] -> "" -> 0; false -> 0)
console.log([1] == 1);           // true  ([1] -> "1" -> 1)
console.log(NaN == NaN);         // false
console.log(1n == 1);            // true
console.log(1n === 1);           // false
```

**Objects compare by reference:**

```javascript
console.log({} === {});            // false
const a = { x: 1 };
const b = a;
console.log(a === b);              // true
console.log([1, 2] === [1, 2]);    // false
```

**Deep equality** needs a helper (`structuredClone` + `JSON.stringify` is fragile; use a library or write a recursive function).

**`Object.is(a, b)`** uses the **SameValue** algorithm. It differs from `===` in exactly two cases:

| Expression              | `===`   | `Object.is` |
|-------------------------|---------|-------------|
| `NaN, NaN`              | `false` | `true`      |
| `+0, -0`                | `true`  | `false`     |
| everything else         | same    | same        |

```javascript
console.log(NaN === NaN);           // false
console.log(Object.is(NaN, NaN));   // true
console.log(0 === -0);              // true
console.log(Object.is(0, -0));      // false
console.log(Object.is("a", "a"));   // true
console.log(Object.is({}, {}));     // false
```

Other equality algorithms in the spec:

| Algorithm            | Used by                                      | NaN equals NaN | +0 equals -0 |
|----------------------|----------------------------------------------|----------------|--------------|
| IsStrictlyEqual      | `===`                                        | no             | yes          |
| IsLooselyEqual       | `==`                                         | no             | yes          |
| SameValue            | `Object.is`                                  | yes            | no           |
| SameValueZero        | `Map` keys, `Set`, `Array.prototype.includes`| yes            | yes          |

```javascript
console.log([NaN].includes(NaN));   // true  (SameValueZero)
console.log([NaN].indexOf(NaN));    // -1    (strict equality)
console.log(new Set([NaN, NaN]).size); // 1
```

---

## 7. Type Coercion Table

**Coercion** is the automatic conversion of a value from one type to another. JavaScript does this with operators such as `+`, `==`, `if`.

### Conversion to Boolean

| Value                              | `Boolean(value)` |
|------------------------------------|------------------|
| `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN` | `false` |
| everything else (`"0"`, `"false"`, `[]`, `{}`, `function(){}`, `Infinity`, `-1`) | `true` |

### Conversion to Number and String

| Value         | `Number(v)` | `String(v)`     | `Boolean(v)` |
|---------------|-------------|-----------------|--------------|
| `""`          | `0`         | `""`            | `false`      |
| `" "`         | `0`         | `" "`           | `true`       |
| `"42"`        | `42`        | `"42"`          | `true`       |
| `"4px"`       | `NaN`       | `"4px"`         | `true`       |
| `"0"`         | `0`         | `"0"`           | `true`       |
| `true`        | `1`         | `"true"`        | `true`       |
| `false`       | `0`         | `"false"`       | `false`      |
| `null`        | `0`         | `"null"`        | `false`      |
| `undefined`   | `NaN`       | `"undefined"`   | `false`      |
| `[]`          | `0`         | `""`            | `true`       |
| `[5]`         | `5`         | `"5"`           | `true`       |
| `[1, 2]`      | `NaN`       | `"1,2"`         | `true`       |
| `{}`          | `NaN`       | `"[object Object]"` | `true`   |
| `NaN`         | `NaN`       | `"NaN"`         | `false`      |
| `Infinity`    | `Infinity`  | `"Infinity"`    | `true`       |

**Famous puzzles explained:**

```javascript
console.log([] + []);        // ""          ([] -> "" and "" + "" = "")
console.log([] + {});        // "[object Object]"
console.log({} + []);        // "[object Object]" (in an expression context)
console.log(true + true);    // 2
console.log("3" + 4 + 5);    // "345"
console.log(3 + 4 + "5");    // "75"
console.log("5" - - "2");    // 7   ("5" - (-2))
console.log([] == ![]);      // true  (![] is false; [] -> "" -> 0; false -> 0)
console.log(null + 1);       // 1
console.log(undefined + 1);  // NaN
console.log("b" + "a" + +"a" + "a"); // "baNaNa"
```

**Explicit conversion is clearer than implicit:**

```javascript
Number("42");        // 42
parseInt("42px", 10);// 42   (stops at first invalid char)
parseFloat("3.14abc");// 3.14
String(123);         // "123"
(123).toString(2);   // "1111011"
Boolean("x");        // true
```

**ToPrimitive** converts objects using a **hint** (`"string"`, `"number"`, or `"default"`):

1. If the object has `[Symbol.toPrimitive](hint)`, call it.
2. Hint `"string"`: try `toString()` then `valueOf()`.
3. Hint `"number"`/`"default"`: try `valueOf()` then `toString()`.

Operators using hint: `+` and `==` use `"default"`, relational/arithmetic use `"number"`, template literals and property keys use `"string"`.

```javascript
const temp = {
  celsius: 25,
  [Symbol.toPrimitive](hint) {
    if (hint === "number") return this.celsius;
    if (hint === "string") return `${this.celsius}°C`;
    return `${this.celsius} degrees`; // default
  },
};

console.log(+temp);         // 25
console.log(`${temp}`);     // "25°C"
console.log(temp + "");     // "25 degrees"
console.log(temp > 20);     // true
```

`Date` is special: its default hint is `"string"`, so `date + 1` concatenates but `date - 1` subtracts.

`Symbol` cannot be implicitly converted: `"" + Symbol("x")` throws `TypeError`; use `String(sym)`.

---

## 8. Ternary (Conditional) Operator

The only operator with **three** operands: `condition ? valueIfTrue : valueIfFalse`.

```javascript
const age = 20;
const status = age >= 18 ? "adult" : "minor";
console.log(status); // "adult"
```

Ternaries can be **nested** (right associative), but keep them readable:

```javascript
const score = 72;
const grade =
  score >= 90 ? "A" :
  score >= 80 ? "B" :
  score >= 70 ? "C" : "F";
console.log(grade); // "C"
```

Great for inline values (template literals, JSX, arguments), poor for side-effects:

```javascript
const n = 1;
console.log(`You have ${n} item${n === 1 ? "" : "s"}`); // "You have 1 item"
```

- The ternary is an **expression**, `if/else` is a **statement**. Use ternary where a value is required (e.g. `const`, return, arrow function body).
- Only the selected branch is evaluated (short-circuit):

```javascript
const r = true ? "ok" : (() => { throw new Error("never"); })();
console.log(r); // "ok"
```

- Precedence is low (just above assignment), so parenthesise when combining with `||`/`??` for clarity: `a ?? (b ? c : d)`.

---

## 9. Comma Operator

The comma operator evaluates **each operand left to right** and returns the **last** value.

```javascript
const x = (1, 2, 3);
console.log(x); // 3
```

Do not confuse it with commas that **separate** items in arrays, objects, function arguments, and `let a = 1, b = 2`.

Most common legitimate use: multiple updates in a `for` loop header.

```javascript
for (let i = 0, j = 5; i < j; i++, j--) {
  console.log(i, j);
}
// 0 5
// 1 4
// 2 3
```

- Indirect call trick: `(0, obj.method)()` calls the function **without** `this` binding to `obj`:

```javascript
const obj = {
  name: "o",
  who() { return this === obj ? "obj" : "other"; },
};
console.log(obj.who());        // "obj"
console.log((0, obj.who)());   // "other"
```

- Minifiers use it to compress code: `a(), b(), c()`. Avoid in hand-written code unless needed.

---

## 10. `typeof`, `instanceof`, `in`, `delete`, `void`

### `typeof`

Returns a **string** describing the type of an operand.

| Expression                | Result        |
|---------------------------|---------------|
| `typeof 42`               | `"number"`    |
| `typeof "hi"`             | `"string"`    |
| `typeof true`             | `"boolean"`   |
| `typeof undefined`        | `"undefined"` |
| `typeof Symbol()`         | `"symbol"`    |
| `typeof 10n`              | `"bigint"`    |
| `typeof {}`               | `"object"`    |
| `typeof []`               | `"object"`    |
| `typeof null`             | `"object"` (historic bug) |
| `typeof function(){}`     | `"function"`  |
| `typeof class {}`         | `"function"`  |
| `typeof notDeclaredAnywhere` | `"undefined"` (no error) |

```javascript
console.log(typeof 42);              // "number"
console.log(typeof null);            // "object"
console.log(typeof undeclaredVar);   // "undefined"
console.log(Array.isArray([]));      // true  (correct way to detect arrays)
```

> Accessing a `let`/`const` in its temporal dead zone **does** throw, even with `typeof`.

### `instanceof` and `in`

**`instanceof`** checks whether a constructor's `prototype` appears in the object's prototype chain.

```javascript
class Animal {}
class Dog extends Animal {}
const d = new Dog();

console.log(d instanceof Dog);     // true
console.log(d instanceof Animal);  // true
console.log(d instanceof Object);  // true
console.log([] instanceof Array);  // true
console.log("s" instanceof String);// false (primitive)
```

**`in`** checks whether a **property key** exists (own **or** inherited).

```javascript
const user = { name: "Ana", age: 0 };
console.log("name" in user);        // true
console.log("toString" in user);    // true  (inherited)
console.log("email" in user);       // false
console.log(Object.hasOwn(user, "toString")); // false (own properties only, ES2022)
console.log(1 in ["a", "b"]);       // true  (index 1 exists)
console.log("a" in ["a", "b"]);     // false (checks keys/indexes, not values)
```

Since ES2022, `#priv in obj` checks for a private field (brand check):

```javascript
class Box {
  #secret = 1;
  static isBox(o) { return #secret in o; }
}
console.log(Box.isBox(new Box())); // true
console.log(Box.isBox({}));        // false
```

### `delete` and `void`

**`delete`** removes an **own property** from an object. Returns `true` on success.

```javascript
const car = { brand: "Ford", year: 2020 };
console.log(delete car.year);  // true
console.log(car);              // { brand: 'Ford' }
console.log(delete car.nope);  // true  (nothing to delete is still "true")
```

- It does **not** delete variables, and it does not free memory directly.
- Deleting a non-configurable property returns `false` (sloppy mode) or throws `TypeError` (strict mode).
- Deleting array elements leaves a **hole**; use `splice` instead.

```javascript
const arr = [1, 2, 3];
delete arr[1];
console.log(arr);         // [ 1, <1 empty item>, 3 ]
console.log(arr.length);  // 3
```

**`void`** evaluates an expression and returns `undefined`.

```javascript
console.log(void 0);         // undefined
console.log(void "hello");   // undefined
// <a href="javascript:void(0)">  - historic usage, avoid today
```

- Customise `instanceof` with `Symbol.hasInstance`:

```javascript
class Even {
  static [Symbol.hasInstance](n) { return Number.isInteger(n) && n % 2 === 0; }
}
console.log(4 instanceof Even);  // true
console.log(5 instanceof Even);  // false
```

- `instanceof` fails across realms (iframes), so prefer `Array.isArray`.
- A robust type check: `Object.prototype.toString.call(value)`:

```javascript
const tag = (v) => Object.prototype.toString.call(v).slice(8, -1);
console.log(tag([]));        // "Array"
console.log(tag(null));      // "Null"
console.log(tag(new Date()));// "Date"
console.log(tag(/x/));       // "RegExp"
```

- `void` is useful to discard a promise or return value deliberately: `void fetchData();` (signals to linters that you meant to ignore the promise).

---

## 11. Optional Chaining (`?.`)

`?.` stops and returns `undefined` if the value before it is `null` or `undefined`, instead of throwing a `TypeError`.

```javascript
const user = { profile: { name: "Ana" } };

console.log(user.profile.name);        // "Ana"
console.log(user.address?.city);       // undefined (no error)
// console.log(user.address.city);     // TypeError: Cannot read properties of undefined
```

Three forms:

```javascript
const data = {
  list: [10, 20],
  greet() { return "hi"; },
};

console.log(data?.list);           // [10, 20]          property
console.log(data.list?.[1]);       // 20                 bracket / index
console.log(data.greet?.());       // "hi"               method call
console.log(data.missing?.());     // undefined          method does not exist
console.log(data.missing?.[0]);    // undefined
```

Combine with `??` for defaults:

```javascript
const city = user.address?.city ?? "Unknown";
console.log(city); // "Unknown"
```

- **Short-circuits the whole chain**: once it hits `null`/`undefined`, the rest of the chain is **not evaluated**.

```javascript
let n = 0;
const o = null;
o?.foo(n++);
console.log(n); // 0  (argument never evaluated)
```

- Only checks for `null`/`undefined`, not other falsy values:

```javascript
console.log(0?.toString());   // "0"
console.log("".length);       // 0
```

- Cannot be used on the **left side of an assignment**: `obj?.a = 1` is a `SyntaxError`.
- Using it on a variable that is not declared still throws `ReferenceError`.
- `delete obj?.prop` is allowed and returns `true` if `obj` is nullish.
- Do not overuse it: it can hide bugs where a value should always exist.

---

## 12. Nullish Coalescing (`??`)

`a ?? b` returns `b` only when `a` is `null` or `undefined`; otherwise returns `a`.

```javascript
console.log(null ?? "default");       // "default"
console.log(undefined ?? "default");  // "default"
console.log(0 ?? "default");          // 0
console.log("" ?? "default");         // ""
console.log(false ?? "default");      // false
```

Typical use: defaults for options that may legitimately be `0`, `""`, or `false`.

```javascript
function setVolume(options) {
  const volume = options.volume ?? 50;
  const muted  = options.muted ?? false;
  return { volume, muted };
}
console.log(setVolume({ volume: 0 }));  // { volume: 0, muted: false }
console.log(setVolume({}));             // { volume: 50, muted: false }
```

Compare the three default techniques:

| Technique                | `0`     | `""`    | `false` | `null`/`undefined` |
|--------------------------|---------|---------|---------|--------------------|
| `x \|\| d`               | `d`     | `d`     | `d`     | `d`                |
| `x ?? d`                 | `0`     | `""`    | `false` | `d`                |
| default parameter `(x = d)` | `0`  | `""`    | `false` | `d` (only `undefined`; `null` stays `null`) |

- `??` short-circuits: the right side is evaluated only if needed.
- It cannot be mixed with `&&`/`||` without parentheses (SyntaxError).
- Precedence is very low (just above `?:`), lower than `||` in terms of grouping rules, so parenthesise.
- `??=` provides in-place default assignment (see section 4).

```javascript
const getDefault = () => { console.log("computed"); return 1; };
console.log(5 ?? getDefault());   // 5   (getDefault never runs)
console.log(null ?? getDefault());// logs "computed", then 1
```

---

## 13. Spread and Rest (`...`)

The same `...` syntax has two roles depending on where it appears.

- **Spread** *expands* an iterable/object into individual elements (in calls, array literals, object literals).
- **Rest** *collects* remaining elements into an array/object (in function parameters and destructuring).

### Spread

```javascript
const a = [1, 2, 3];
const b = [0, ...a, 4];
console.log(b);               // [0, 1, 2, 3, 4]

console.log(Math.max(...a));  // 3   (spread into function arguments)

const copy = [...a];          // shallow copy
console.log(copy === a);      // false
```

Object spread:

```javascript
const defaults = { theme: "light", size: 12 };
const custom   = { size: 16, bold: true };
const merged   = { ...defaults, ...custom };
console.log(merged); // { theme: 'light', size: 16, bold: true }  (later wins)
```

### Rest

```javascript
function sum(...nums) {          // rest parameter
  return nums.reduce((t, n) => t + n, 0);
}
console.log(sum(1, 2, 3, 4));    // 10

const [first, ...others] = [10, 20, 30];
console.log(first, others);      // 10 [20, 30]

const { id, ...props } = { id: 1, a: 2, b: 3 };
console.log(id, props);          // 1 { a: 2, b: 3 }
```

- Array spread works on **any iterable** (strings, Sets, Maps, generators). Object spread works on **own enumerable** properties.
- Both are **shallow**.

```javascript
console.log([..."hey"]);                // ['h', 'e', 'y']
console.log([...new Set([1, 1, 2])]);   // [1, 2]
console.log([...new Map([["a", 1]])]);  // [['a', 1]]

const state = { user: { name: "Ana" }, count: 1 };
const next  = { ...state, count: 2 };
console.log(next.user === state.user);  // true (nested object is shared!)

// immutable updates
const nested = { ...state, user: { ...state.user, name: "Bo" } };
console.log(nested.user.name, state.user.name); // Bo Ana
```

Concatenate and insert without mutating:

```javascript
const arr = [1, 2, 4];
const inserted = [...arr.slice(0, 2), 3, ...arr.slice(2)];
console.log(inserted); // [1, 2, 3, 4]
```

- Rest element must be **last**: `[...a, b]` as a pattern is a `SyntaxError`.
- Spreading `null`/`undefined` in an **object** is fine (`{...null}` is `{}`), but in an **array** or call it throws (they are not iterable).
- Spreading a plain object into an array throws:

```javascript
console.log({ ...null });        // {}
// console.log([...null]);       // TypeError: null is not iterable
// console.log([...{ a: 1 }]);   // TypeError: object is not iterable
console.log([...Object.entries({ a: 1 })]); // [['a', 1]]
```

- Spread copies **getters as values** (invokes them) and ignores prototypes; use `Object.getOwnPropertyDescriptors` for faithful clones.
- For a **deep copy** use `structuredClone(obj)` (ES2022 runtimes), which handles Dates, Maps, Sets, cycles; but not functions.
- Large spreads into function calls (`Math.max(...hugeArray)`) can overflow the argument limit; use `reduce` in that case.

---

## 14. Destructuring

### Arrays

Unpack values **by position**.

```javascript
const [x, y] = [10, 20];
console.log(x, y);          // 10 20

const [first, , third] = ["a", "b", "c"];  // skip with empty slot
console.log(first, third);  // a c

// swap without a temp variable
let p = 1, q = 2;
[p, q] = [q, p];
console.log(p, q);          // 2 1
```

### Objects

Unpack values **by property name**.

```javascript
const person = { name: "Ana", age: 30 };
const { name, age } = person;
console.log(name, age);     // Ana 30
```

**Default values** apply only when the value is `undefined`:

```javascript
const { role = "guest", age: years = 18 } = { age: undefined };
console.log(role, years);   // guest 18

const [m = 1, n = 2] = [undefined, null];
console.log(m, n);          // 1 null
```

**Renaming** with `key: newName`:

```javascript
const { name: userName } = { name: "Ana" };
console.log(userName);      // Ana
```

**Nested** destructuring:

```javascript
const res = { data: { items: [{ id: 7 }, { id: 8 }] }, status: 200 };
const { data: { items: [, second] }, status } = res;
console.log(second, status); // { id: 8 } 200
```

**In function parameters** (very common for option objects):

```javascript
function connect({ host = "localhost", port = 80, ...rest } = {}) {
  return `${host}:${port} ${JSON.stringify(rest)}`;
}
console.log(connect({ port: 3000, tls: true })); // localhost:3000 {"tls":true}
console.log(connect());                          // localhost:80 {}
```

**In loops**:

```javascript
const users = [{ id: 1, tag: "a" }, { id: 2, tag: "b" }];
for (const { id, tag } of users) console.log(id, tag);
// 1 a
// 2 b

for (const [key, value] of Object.entries({ k1: 1, k2: 2 })) {
  console.log(key, value);
}
// k1 1
// k2 2
```

- **Computed keys:** `const { [key]: value } = obj;`

```javascript
const key = "color";
const { [key]: c } = { color: "red" };
console.log(c); // red
```

- **Assigning to existing variables** with an object pattern needs parentheses:

```javascript
let a, b;
({ a, b } = { a: 1, b: 2 });
console.log(a, b); // 1 2
```

- Destructuring any **iterable**: strings, Sets, Maps, generators.

```javascript
const [ch1, ch2] = "hi";
console.log(ch1, ch2); // h i
const [[k, v]] = new Map([["x", 1]]);
console.log(k, v);     // x 1
```

- Destructuring `null`/`undefined` throws `TypeError`. Provide a fallback: `const { a } = obj ?? {};`.
- Destructure array-likes/properties: `const { length } = "hello";` -> `5`; `const { 0: head, length: len } = [9, 8];`.
- Defaults are evaluated **lazily**, can reference earlier bindings:

```javascript
const [w = 5, h = w * 2] = [];
console.log(w, h); // 5 10
```

- Destructuring assignment can target object properties:

```javascript
const target = {};
[target.a, target.b] = [1, 2];
console.log(target); // { a: 1, b: 2 }
```

---

## 15. Operator Precedence & Associativity

**Precedence** decides which operator runs first (like `*` before `+` in maths). **Associativity** decides the order for operators with the same precedence. When unsure, use **parentheses**.

```javascript
console.log(2 + 3 * 4);     // 14
console.log((2 + 3) * 4);   // 20
```

### Precedence table (highest to lowest, simplified)

| Level | Operators                                        | Associativity |
|-------|--------------------------------------------------|---------------|
| 18    | grouping `( )`                                   | n/a           |
| 17    | member `a.b`, `a[b]`, call `f()`, `new X()`, optional chaining `?.` | left-to-right |
| 15    | postfix `x++`, `x--`                             | n/a           |
| 14    | prefix `++x --x`, `!`, `~`, unary `+ -`, `typeof`, `void`, `delete`, `await` | right-to-left |
| 13    | `**`                                             | right-to-left |
| 12    | `*` `/` `%`                                      | left-to-right |
| 11    | `+` `-`                                          | left-to-right |
| 10    | `<<` `>>` `>>>`                                  | left-to-right |
| 9     | `<` `<=` `>` `>=` `in` `instanceof`              | left-to-right |
| 8     | `==` `!=` `===` `!==`                            | left-to-right |
| 7     | `&`                                              | left-to-right |
| 6     | `^`                                              | left-to-right |
| 5     | `\|`                                             | left-to-right |
| 4     | `&&`                                             | left-to-right |
| 3     | `\|\|`, `??`                                     | left-to-right |
| 2     | `? :` (ternary), `=` and compound assignments (`+=`, `&&=`, ...), `=>`, `yield`, `...` | right-to-left |
| 1     | `,` (comma)                                      | left-to-right |

> `??` has the same level as `||` in the table, but mixing them without parentheses is disallowed.

```javascript
console.log(1 + 2 * 3 ** 2);      // 19   (3**2=9, 2*9=18, 1+18)
console.log(!true || true);       // true ((!true) || true)
console.log(5 > 3 > 1);           // false ((5 > 3) -> true; true > 1 -> 1 > 1 -> false)
console.log(1 < 2 < 3);           // true  (true < 3 -> 1 < 3)
console.log(3 > 2 > 1);           // false (JavaScript has NO chained comparison like Python)
console.log(typeof 1 + 1);        // "number1"  (typeof binds tighter than +)
console.log(typeof (1 + 1));      // "number"
```

Right associativity of assignment, `**` and ternary:

```javascript
let a, b;
a = b = 3;                    // a = (b = 3)
console.log(2 ** 2 ** 3);     // 256   (2 ** (2 ** 3))
```

- `a && b || c` is `(a && b) || c` since `&&` binds tighter than `||`.
- `new Foo().bar()` is `(new Foo()).bar()`; `new Foo.bar()` is `new (Foo.bar)()`.
- `await` and `typeof` are prefix unary operators: `await x ** 2` is a SyntaxError-prone pattern; parenthesise.
- **Evaluation order is always left to right** for operands, even if precedence causes a different grouping:

```javascript
const log = (v) => { console.log("eval", v); return v; };
const r = log(1) + log(2) * log(3);
// eval 1
// eval 2
// eval 3
console.log(r); // 7
```

- Precedence affects **grouping**, not evaluation order: `f() + g() * h()` still calls `f` first.

---

## 16. Short-Circuit Evaluation

`&&`, `||`, `??` (and `?.`, `?:`, logical assignment) **stop evaluating as soon as the result is known**. The right operand may never run.

```javascript
const t = () => { console.log("t called"); return true; };
const f = () => { console.log("f called"); return false; };

f() && t();   // logs "f called" only  (false && ... is already false)
t() || f();   // logs "t called" only  (true || ... is already true)
t() && f();   // logs "t called", "f called"
```

Practical patterns:

```javascript
// guard: run only if the value exists
user && user.save();
user?.save();                       // modern equivalent

// default value
const name = input || "Anonymous";  // use ?? if 0 / "" are valid

// conditional rendering style
const message = isLoggedIn && `Welcome ${user.name}`;  // false if not logged in

// safe property access (old style)
const city = user && user.address && user.address.city;
```

Pitfalls:

```javascript
const list = [];
console.log(list.length && "has items");   // 0   (not false or "")
console.log(list.length > 0 && "has items");// false
```

- Short-circuiting is why `x != null && x.y` is safe and why `a ||= expensive()` is lazy.
- You can use `&&`/`||` as control flow, but **prefer `if`** when the right side has side effects (readability).
- Truth table of returned operands:

| Expression         | Returns |
|--------------------|---------|
| `A && B`           | `A` if `A` is falsy, else `B` |
| `A \|\| B`         | `A` if `A` is truthy, else `B` |
| `A ?? B`           | `A` if `A` is not nullish, else `B` |
| `A && B && C`      | first falsy operand, else the last |
| `A \|\| B \|\| C`  | first truthy operand, else the last |

```javascript
console.log(1 && 2 && 3);          // 3
console.log(1 && 0 && 3);          // 0
console.log(0 || "" || null);      // null (all falsy -> last)
console.log(0 || "" || "found");   // "found"
console.log(null ?? undefined ?? 0); // 0
```

- Short-circuit also protects against expensive/erroring operations:

```javascript
function lengthOrZero(s) {
  return (typeof s === "string" && s.length) || 0;
}
console.log(lengthOrZero("abc")); // 3
console.log(lengthOrZero(42));    // 0
```

---

## Quick Cheat Sheet

| Topic | Remember |
|-------|----------|
| `+` | string if any operand is a string, else numeric add |
| `-  *  /  %  **` | always numeric; `**` right-associative; `%` takes sign of left operand |
| `/` | always float division; integer division -> `Math.trunc(a / b)` |
| `x++` vs `++x` | postfix returns old value, prefix returns new value |
| Falsy | `false 0 -0 0n "" null undefined NaN` |
| `\|\|` vs `??` | `\|\|` replaces any falsy, `??` only `null`/`undefined` |
| `&&=  \|\|=  ??=` | assign only if truthy / falsy / nullish; short-circuit |
| `===` | strict, no coercion - the default choice |
| `== null` | true for both `null` and `undefined` |
| `NaN` | not equal to itself; use `Number.isNaN` or `Object.is` |
| `Object.is` | like `===` but `NaN` equals `NaN` and `+0` differs from `-0` |
| Objects | compare by reference, not content |
| `typeof null` | `"object"` (historic quirk); arrays -> use `Array.isArray` |
| `instanceof` | prototype chain check; `in` checks key existence (inherited too) |
| `delete obj.k` | removes own property; leaves holes in arrays |
| `void expr` | evaluates, returns `undefined` |
| `a?.b`, `a?.[i]`, `a?.()` | stop at nullish, return `undefined` |
| Spread `...x` | expands (calls, arrays, objects); shallow |
| Rest `...x` | collects remaining (params, destructuring); must be last |
| Destructuring defaults | only used for `undefined` |
| Ternary | `cond ? a : b`; only chosen branch runs |
| Comma | evaluates all, returns last |
| Precedence | unary > `**` > `* / %` > `+ -` > relational > equality > `&&` > `\|\|`/`??` > `?:`/assignment > `,` |
| Mixing `??` with `&&`/`\|\|` | needs parentheses |
| No chained comparison | `1 < 2 < 3` is `(1 < 2) < 3` |

---

## Practice Questions

**Q1.** What does each line print?
```javascript
console.log("5" + 3);
console.log("5" - 3);
console.log(1 + 2 + "3");
```
<details><summary>Answer</summary>

`"53"`, `2`, `"33"`. `+` concatenates when a string is involved; `-` converts to numbers; the third expression evaluates left to right: `3 + "3"`.
</details>

**Q2.** What is the difference between `x || 10` and `x ?? 10` when `x = 0`?
<details><summary>Answer</summary>

`0 || 10` is `10` because `0` is falsy. `0 ?? 10` is `0` because `0` is not `null`/`undefined`.
</details>

**Q3.** Predict the final value of `opts`:
```javascript
const opts = { a: 0, b: "", c: null };
opts.a ||= 1;
opts.b ??= "x";
opts.c ??= "y";
opts.d &&= 5;
```
<details><summary>Answer</summary>

`{ a: 1, b: "", c: "y" }`. `a` was falsy so assigned; `b` is `""` (not nullish) so kept; `c` was `null` so assigned; `d` is `undefined` (falsy) so `&&=` does nothing and `d` is not created.
</details>

**Q4.** Evaluate: `NaN === NaN`, `Object.is(NaN, NaN)`, `0 === -0`, `Object.is(0, -0)`.
<details><summary>Answer</summary>

`false`, `true`, `true`, `false`.
</details>

**Q5.** Why is `[] == ![]` true?
<details><summary>Answer</summary>

`![]` is `false` (arrays are truthy). Then `[] == false`: boolean becomes `0`; `[]` becomes `""` via `toString`, then `0`. So `0 == 0` is `true`.
</details>

**Q6.** What are the results?
```javascript
console.log(typeof null);
console.log(typeof [] );
console.log(typeof undeclared);
console.log(typeof (() => {}));
```
<details><summary>Answer</summary>

`"object"`, `"object"`, `"undefined"`, `"function"`.
</details>

**Q7.** Rewrite using optional chaining and nullish coalescing:
```javascript
const city = user && user.address && user.address.city ? user.address.city : "N/A";
```
<details><summary>Answer</summary>

```javascript
const city = user?.address?.city ?? "N/A";
```
(Note: the original also treats an empty-string city as missing; `??` keeps `""`. Use `||` if that is desired.)
</details>

**Q8.** What is logged?
```javascript
const { a, b = a * 2, ...rest } = { a: 4, c: 1, d: 2 };
console.log(a, b, rest);
```
<details><summary>Answer</summary>

`4 8 { c: 1, d: 2 }`. `b` defaults to `a * 2` since it is `undefined`; the rest collects the remaining properties.
</details>

**Q9.** What does this print and why?
```javascript
console.log(2 ** 3 ** 2);
console.log(1 < 2 < 3, 3 > 2 > 1);
```
<details><summary>Answer</summary>

`512` (right associative: `2 ** 9`). Then `true false`: `1 < 2 < 3` is `true < 3` -> `1 < 3` -> `true`; `3 > 2 > 1` is `true > 1` -> `1 > 1` -> `false`.
</details>

**Q10.** Swap `a` and `b` without a temporary variable, then copy an object `o` and override its `x` property to `99` without mutating `o`.
<details><summary>Answer</summary>

```javascript
let a = 1, b = 2;
[a, b] = [b, a];           // a = 2, b = 1

const o = { x: 1, y: 2 };
const copy = { ...o, x: 99 };
console.log(o, copy);      // { x: 1, y: 2 } { x: 99, y: 2 }
```
</details>
