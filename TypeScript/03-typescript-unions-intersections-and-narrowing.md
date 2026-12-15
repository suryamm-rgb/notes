# TypeScript Unions, Intersections and Narrowing
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Union Types](#1-union-types)
2. [Intersection Types](#2-intersection-types)
3. [Narrowing Basics](#3-narrowing-basics)
4. [typeof, instanceof and in](#4-typeof-instanceof-and-in)
5. [Discriminated Unions](#5-discriminated-unions)
6. [Exhaustive Checks with never](#6-exhaustive-checks-with-never)
7. [Custom Type Guards](#7-custom-type-guards)
8. [Assertion Functions](#8-assertion-functions)
9. [The satisfies Operator](#9-the-satisfies-operator)
10. [Quick Cheat Sheet](#quick-cheat-sheet)
11. [Practice Questions](#practice-questions)

---

## 1. Union Types

A value that can be **one of** several types.

```typescript
let id: string | number;
id = "abc";
id = 42;
id = true;   // Error

function printId(id: string | number) {
  id.toUpperCase();   // Error: not valid for number
}
```

You can only use members common to **all** types in the union until you narrow it.

---

## 2. Intersection Types

A value that is **all** the types at once.

```typescript
type Named = { name: string };
type Aged = { age: number };
type Person = Named & Aged;   // { name: string; age: number }
```

---

## 3. Narrowing Basics

**Narrowing** is how TS refines a broad type to a specific one inside a branch.

```typescript
function len(x: string | string[] | null) {
  if (x === null) return 0;          // x: string | string[]
  if (typeof x === "string") return x.length;   // x: string
  return x.length;                   // x: string[]
}
```

Truthiness, equality (`===`), and optional checks also narrow.

---

## 4. typeof, instanceof and in

```typescript
// typeof: primitives
function f(x: string | number) {
  if (typeof x === "string") x.toUpperCase();
  else x.toFixed(2);
}

// instanceof: classes
function g(e: Error | string) {
  if (e instanceof Error) console.log(e.message);
}

// in: property existence
type Cat = { meow(): void };
type Dog = { bark(): void };
function h(pet: Cat | Dog) {
  if ("meow" in pet) pet.meow();
  else pet.bark();
}
```

---

## 5. Discriminated Unions

Give every variant a shared literal field (the **discriminant**). Checking it narrows the whole object.

```typescript
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; size: number }
  | { kind: "rect"; w: number; h: number };

function area(s: Shape): number {
  switch (s.kind) {
    case "circle": return Math.PI * s.radius ** 2;
    case "square": return s.size ** 2;
    case "rect":   return s.w * s.h;
  }
}
```

Great for state machines and API results:

```typescript
type Result<T> = { ok: true; value: T } | { ok: false; error: string };
```

---

## 6. Exhaustive Checks with never

Make the compiler warn you when a new variant is added but not handled.

```typescript
function assertNever(x: never): never {
  throw new Error("Unexpected: " + JSON.stringify(x));
}

function area2(s: Shape): number {
  switch (s.kind) {
    case "circle": return Math.PI * s.radius ** 2;
    case "square": return s.size ** 2;
    case "rect":   return s.w * s.h;
    default:       return assertNever(s);   // error if a case is missing
  }
}
```

---

## 7. Custom Type Guards

A function returning `x is T` teaches TS how to narrow.

```typescript
function isString(x: unknown): x is string {
  return typeof x === "string";
}

interface Fish { swim(): void }
interface Bird { fly(): void }

function isFish(p: Fish | Bird): p is Fish {
  return (p as Fish).swim !== undefined;
}
```

Useful with `filter`:

```typescript
const mixed: (string | null)[] = ["a", null, "b"];
const strings = mixed.filter((x): x is string => x !== null);   // string[]
```

---

## 8. Assertion Functions

```typescript
function assert(cond: unknown, msg: string): asserts cond {
  if (!cond) throw new Error(msg);
}

function process(x: string | undefined) {
  assert(x !== undefined, "x required");
  x.toUpperCase();   // x is string from here on
}
```

---

## 9. The satisfies Operator

Checks a value against a type **without widening** its inferred type.

```typescript
type Colors = Record<string, string | number[]>;

const palette = {
  red: [255, 0, 0],
  green: "#00ff00",
} satisfies Colors;

palette.red.map(n => n);        // still number[]
palette.green.toUpperCase();    // still string
```

With a plain annotation `: Colors`, both would have become `string | number[]`.

---

## Quick Cheat Sheet

| Goal | Tool |
| --- | --- |
| Primitive check | `typeof x === "string"` |
| Class check | `x instanceof Date` |
| Property check | `"prop" in x` |
| Null check | `x != null` |
| Variant check | `x.kind === "..."` |
| Custom narrowing | `x is T` |
| Compile-time exhaustive | `never` |
| Validate, keep literal | `satisfies` |

---

## Practice Questions

**1. What is a union type?**
<details><summary>Answer</summary>A type that can be any one of several listed types, written `A | B`.</details>

**2. What is narrowing?**
<details><summary>Answer</summary>Refining a wider type to a more specific one using runtime checks the compiler understands.</details>

**3. What makes a union "discriminated"?**
<details><summary>Answer</summary>Each member has a common literal-typed property (like `kind`) used to tell them apart.</details>

**4. How do you ensure a `switch` handles all variants?**
<details><summary>Answer</summary>Add a `default` branch that assigns the value to `never`.</details>

**5. What does `x is string` mean as a return type?**
<details><summary>Answer</summary>A type predicate: if the function returns true, TS treats `x` as `string`.</details>

**6. `A & B` where both have property `id` of different types?**
<details><summary>Answer</summary>The property type becomes the intersection, which may be `never` if incompatible.</details>

**7. How does `typeof null` behave in narrowing?**
<details><summary>Answer</summary>`typeof null === "object"`, so check `=== null` explicitly.</details>

**8. When is `in` narrowing useful?**
<details><summary>Answer</summary>When union members differ by which properties exist.</details>

**9. What does `satisfies` do that `:` annotation does not?**
<details><summary>Answer</summary>It validates against a type while keeping the more precise inferred type.</details>

**10. What does `asserts cond` do?**
<details><summary>Answer</summary>Tells TS that after the call returns, `cond` is truthy, narrowing following code.</details>
