# TypeScript Basic Types
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Primitive Types](#1-primitive-types)
2. [Arrays](#2-arrays)
3. [Tuples](#3-tuples)
4. [any, unknown, never, void](#4-any-unknown-never-void)
5. [null and undefined](#5-null-and-undefined)
6. [Literal Types](#6-literal-types)
7. [Enums](#7-enums)
8. [Type Assertions](#8-type-assertions)
9. [Quick Cheat Sheet](#quick-cheat-sheet)
10. [Practice Questions](#practice-questions)

---

## 1. Primitive Types

```typescript
let name: string = "Ana";
let age: number = 30;          // all numbers: int and float
let active: boolean = true;
let big: bigint = 123n;
let id: symbol = Symbol("id");
```

Use lowercase `string`, `number`, `boolean`. The capitalized `String`, `Number` are wrapper objects and should be avoided.

---

## 2. Arrays

```typescript
const nums: number[] = [1, 2, 3];
const names: Array<string> = ["a", "b"];   // generic form, same thing
const readonlyNums: readonly number[] = [1, 2];

readonlyNums.push(3); // Error: push does not exist on readonly array
```

---

## 3. Tuples

A **tuple** is an array with a fixed length and known type at each position.

```typescript
let user: [number, string] = [1, "Ana"];
user[0];  // number
user[1];  // string

let point: [x: number, y: number] = [10, 20];   // labeled
let maybe: [string, number?] = ["a"];           // optional element
```

Common use: returning multiple values, like React's `useState` returns `[value, setter]`.

---

## 4. any, unknown, never, void

| Type | Meaning | Use |
| --- | --- | --- |
| `any` | Turns off type checking | Avoid; last resort |
| `unknown` | Could be anything, must be checked before use | Safe replacement for `any` |
| `never` | A value that never occurs | Functions that throw/loop forever, exhaustive checks |
| `void` | No return value | Functions that return nothing |

```typescript
let a: any = "hi";
a.foo.bar();              // no error, crashes at runtime

let u: unknown = "hi";
u.toUpperCase();          // Error: 'u' is of type 'unknown'
if (typeof u === "string") {
  u.toUpperCase();        // OK, narrowed to string
}

function fail(msg: string): never {
  throw new Error(msg);
}

function log(msg: string): void {
  console.log(msg);
}
```

---

## 5. null and undefined

With `"strict": true` (specifically `strictNullChecks`), `null` and `undefined` are separate types and are **not** assignable to everything.

```typescript
let name: string = null;            // Error under strict
let maybe: string | null = null;    // OK

function len(s: string | undefined) {
  return s.length;                  // Error: possibly undefined
  return s?.length;                 // OK: optional chaining
  return s ?? "default";            // nullish coalescing
}
```

The **non-null assertion** `value!` tells the compiler "trust me, it is not null". Use sparingly.

---

## 6. Literal Types

A type can be an exact value.

```typescript
let direction: "up" | "down" | "left" | "right";
direction = "up";      // OK
direction = "north";   // Error

type Status = 200 | 404 | 500;
```

`as const` freezes a value to its narrowest literal type:

```typescript
const config = { mode: "dark", retries: 3 } as const;
// { readonly mode: "dark"; readonly retries: 3 }
```

---

## 7. Enums

```typescript
enum Role {
  Admin,    // 0
  User,     // 1
  Guest,    // 2
}

enum Color {
  Red = "RED",
  Blue = "BLUE",
}

const r: Role = Role.Admin;
```

Enums generate real JavaScript code. Many teams prefer a **union of string literals** or an `as const` object instead:

```typescript
const Role = { Admin: "admin", User: "user" } as const;
type Role = (typeof Role)[keyof typeof Role];   // "admin" | "user"
```

---

## 8. Type Assertions

Tell the compiler you know more than it does. This does **not** change runtime behavior.

```typescript
const el = document.getElementById("app") as HTMLDivElement;
const input = <HTMLInputElement>document.querySelector("input"); // not allowed in .tsx

const x = "hello" as unknown as number;  // double assertion; a red flag
```

Prefer narrowing (`typeof`, `instanceof`, checks) over assertions.

---

## Quick Cheat Sheet

| Need | Type |
| --- | --- |
| Text / number / flag | `string` / `number` / `boolean` |
| List | `T[]` or `Array<T>` |
| Fixed list | `[string, number]` |
| Unknown input | `unknown` |
| No return | `void` |
| Never returns | `never` |
| One of a few values | `"a" \| "b"` |
| Nullable | `T \| null` |
| Freeze literal | `as const` |

---

## Practice Questions

**1. What is the difference between `any` and `unknown`?**
<details><summary>Answer</summary>`any` disables checks. `unknown` accepts any value but forces you to narrow it before use.</details>

**2. Write a type for a pair of a number and a string.**
<details><summary>Answer</summary>`[number, string]`</details>

**3. When is `never` used?**
<details><summary>Answer</summary>For functions that never return (throw or infinite loop) and for exhaustive checks in unions.</details>

**4. What does `let x: string | null` allow?**
<details><summary>Answer</summary>Either a string or `null`.</details>

**5. What does `as const` do?**
<details><summary>Answer</summary>Makes the value readonly and infers the narrowest literal types.</details>

**6. Why do many prefer string literal unions over enums?**
<details><summary>Answer</summary>They produce no extra runtime code and work naturally with plain strings.</details>

**7. Does `value as string` convert the value?**
<details><summary>Answer</summary>No. It only changes what the compiler believes; runtime is unchanged.</details>

**8. How do you make an array read-only?**
<details><summary>Answer</summary>`readonly number[]` or `ReadonlyArray<number>`.</details>

**9. What is optional chaining?**
<details><summary>Answer</summary>`a?.b` returns `undefined` instead of throwing if `a` is null or undefined.</details>

**10. What does `!` after a value do?**
<details><summary>Answer</summary>Non-null assertion: tells TS the value is not null/undefined. It is unchecked, so use carefully.</details>
