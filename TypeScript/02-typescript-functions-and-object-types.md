# TypeScript Functions and Object Types
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Typing Functions](#1-typing-functions)
2. [Optional, Default and Rest Parameters](#2-optional-default-and-rest-parameters)
3. [Function Types and Callbacks](#3-function-types-and-callbacks)
4. [Overloads](#4-overloads)
5. [Object Types](#5-object-types)
6. [Interfaces](#6-interfaces)
7. [Type Aliases](#7-type-aliases)
8. [Interface vs Type](#8-interface-vs-type)
9. [Index Signatures and Excess Property Checks](#9-index-signatures-and-excess-property-checks)
10. [Quick Cheat Sheet](#quick-cheat-sheet)
11. [Practice Questions](#practice-questions)

---

## 1. Typing Functions

```typescript
function add(a: number, b: number): number {
  return a + b;
}

const multiply = (a: number, b: number): number => a * b;

function log(msg: string): void {
  console.log(msg);
}
```

Return types can be inferred, but writing them on exported functions makes errors show up at the function, not at the caller.

---

## 2. Optional, Default and Rest Parameters

```typescript
function greet(name: string, title?: string) {     // optional: string | undefined
  return title ? `${title} ${name}` : name;
}

function pow(base: number, exp: number = 2) {      // default
  return base ** exp;
}

function sum(...nums: number[]) {                  // rest
  return nums.reduce((a, b) => a + b, 0);
}
```

Optional parameters must come after required ones.

---

## 3. Function Types and Callbacks

```typescript
type Operation = (a: number, b: number) => number;

const subtract: Operation = (a, b) => a - b;   // param types inferred

function apply(a: number, b: number, fn: Operation) {
  return fn(a, b);
}

function onDone(cb: (err: Error | null, data?: string) => void) {}
```

`this` can be typed as a fake first parameter:

```typescript
function show(this: { name: string }) {
  console.log(this.name);
}
```

---

## 4. Overloads

Describe several call signatures for one function.

```typescript
function format(value: string): string;
function format(value: number, decimals: number): string;
function format(value: string | number, decimals?: number): string {
  return typeof value === "string" ? value : value.toFixed(decimals);
}
```

The last signature (the implementation) is not visible to callers.

---

## 5. Object Types

```typescript
let user: { name: string; age: number; email?: string; readonly id: number } = {
  id: 1,
  name: "Ana",
  age: 30,
};

user.id = 2;   // Error: readonly
```

---

## 6. Interfaces

```typescript
interface User {
  id: number;
  name: string;
  email?: string;
  greet(): string;
}

interface Admin extends User {
  permissions: string[];
}

const a: Admin = {
  id: 1,
  name: "Ana",
  permissions: ["all"],
  greet() { return "hi"; },
};
```

Interfaces with the same name **merge** (declaration merging), which is useful for extending third-party types:

```typescript
interface Window { myAppVersion: string }
```

---

## 7. Type Aliases

```typescript
type ID = string | number;
type Point = { x: number; y: number };
type Handler = (event: Event) => void;
type Admin = User & { permissions: string[] };   // intersection
```

---

## 8. Interface vs Type

| | `interface` | `type` |
| --- | --- | --- |
| Object shapes | Yes | Yes |
| Unions, tuples, primitives | No | Yes |
| Extending | `extends` | `&` intersection |
| Declaration merging | Yes | No |
| Classes can `implements` | Yes | Yes (object types) |

Simple guideline: use `interface` for public object shapes and class contracts, and `type` for everything else (unions, utilities, function types). Pick one convention and stay consistent.

---

## 9. Index Signatures and Excess Property Checks

An **index signature** describes objects with arbitrary keys:

```typescript
interface Scores {
  [player: string]: number;
}
const s: Scores = { ana: 10, bo: 7 };
```

Or use the built-in `Record<string, number>`.

**Excess property check**: object literals are checked strictly.

```typescript
interface Opts { width: number }
const o: Opts = { width: 1, height: 2 };   // Error: 'height' does not exist

const extra = { width: 1, height: 2 };
const ok: Opts = extra;                    // OK: not a fresh literal
```

---

## Quick Cheat Sheet

| Need | Syntax |
| --- | --- |
| Optional param | `(x?: number)` |
| Default param | `(x = 5)` |
| Rest | `(...args: T[])` |
| Function type | `(a: A) => R` |
| Optional prop | `name?: string` |
| Readonly prop | `readonly id: number` |
| Extend interface | `interface B extends A {}` |
| Combine types | `A & B` |
| Dictionary | `Record<string, T>` |

---

## Practice Questions

**1. How do you mark a parameter optional?**
<details><summary>Answer</summary>Add `?` after the name: `(name?: string)`. It becomes `string | undefined`.</details>

**2. What is declaration merging?**
<details><summary>Answer</summary>Multiple `interface` declarations with the same name combine into one.</details>

**3. Can a `type` alias be a union?**
<details><summary>Answer</summary>Yes. Interfaces cannot represent unions.</details>

**4. Write a type for a function taking a string and returning a number.**
<details><summary>Answer</summary>`(s: string) => number`</details>

**5. What does `readonly` do on a property?**
<details><summary>Answer</summary>Prevents reassignment after creation (compile-time only).</details>

**6. What are overloads for?**
<details><summary>Answer</summary>Giving one function multiple call signatures with different argument/return type combinations.</details>

**7. How do you type an object with unknown string keys and number values?**
<details><summary>Answer</summary>`Record<string, number>` or `{ [key: string]: number }`.</details>

**8. Why does `{ width: 1, height: 2 }` fail for type `{ width: number }` as a literal?**
<details><summary>Answer</summary>Excess property checking applies to fresh object literals.</details>

**9. How do you combine two object types?**
<details><summary>Answer</summary>Intersection `A & B`, or `interface C extends A, B`.</details>

**10. What does `void` mean as a return type?**
<details><summary>Answer</summary>The function's return value is not meant to be used.</details>
