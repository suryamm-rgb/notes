# TypeScript Generics
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Why Generics?](#1-why-generics)
2. [Generic Functions](#2-generic-functions)
3. [Generic Interfaces and Types](#3-generic-interfaces-and-types)
4. [Generic Classes](#4-generic-classes)
5. [Constraints with extends](#5-constraints-with-extends)
6. [keyof and Indexed Access](#6-keyof-and-indexed-access)
7. [Default Type Parameters](#7-default-type-parameters)
8. [Generics in Practice](#8-generics-in-practice)
9. [Quick Cheat Sheet](#quick-cheat-sheet)
10. [Practice Questions](#practice-questions)

---

## 1. Why Generics?

Without generics you pick between duplicating code and losing type info.

```typescript
function first(arr: any[]): any { return arr[0]; }   // loses the type

const n = first([1, 2, 3]);   // any
```

A **generic** is a type placeholder, filled in per call.

```typescript
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

const n = first([1, 2, 3]);      // number | undefined
const s = first(["a", "b"]);     // string | undefined
```

---

## 2. Generic Functions

TypeScript usually **infers** `T`; you can also pass it explicitly.

```typescript
function identity<T>(value: T): T { return value; }

identity(5);               // T = number
identity<string>("hi");    // explicit

function pair<A, B>(a: A, b: B): [A, B] { return [a, b]; }
const p = pair("x", 1);    // [string, number]
```

Convention: `T`, `U`, `K`, `V`, or descriptive names like `TItem`.

---

## 3. Generic Interfaces and Types

```typescript
interface ApiResponse<T> {
  data: T;
  status: number;
  error?: string;
}

type User = { id: number; name: string };
const res: ApiResponse<User[]> = { data: [], status: 200 };

type Box<T> = { value: T };
type Maybe<T> = T | null | undefined;
```

---

## 4. Generic Classes

```typescript
class Stack<T> {
  private items: T[] = [];
  push(item: T) { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
  peek(): T | undefined { return this.items[this.items.length - 1]; }
}

const nums = new Stack<number>();
nums.push(1);
nums.push("a");   // Error
```

---

## 5. Constraints with extends

Limit what `T` may be so you can use its members.

```typescript
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}

longest("abc", "de");        // OK
longest([1, 2], [1]);        // OK
longest(10, 20);             // Error: number has no length
```

---

## 6. keyof and Indexed Access

```typescript
type User = { id: number; name: string; email: string };

type Keys = keyof User;            // "id" | "name" | "email"
type NameType = User["name"];      // string

function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user: User = { id: 1, name: "Ana", email: "a@x.com" };
getProp(user, "name");    // string
getProp(user, "age");     // Error: not a key of User
```

This pattern gives fully type-safe property access.

---

## 7. Default Type Parameters

```typescript
interface Paginated<T, Meta = { page: number; total: number }> {
  items: T[];
  meta: Meta;
}

const p: Paginated<string> = { items: [], meta: { page: 1, total: 0 } };
```

---

## 8. Generics in Practice

**Typed fetch helper:**

```typescript
async function getJson<T>(url: string): Promise<T> {
  const res = await fetch(url);
  return res.json() as Promise<T>;   // assertion: not validated at runtime
}

const users = await getJson<User[]>("/api/users");
```

**Typed event map:**

```typescript
type Events = { login: { user: string }; logout: void };

function on<K extends keyof Events>(name: K, cb: (payload: Events[K]) => void) {}

on("login", p => p.user);
```

**Built-in generics you already use:** `Array<T>`, `Promise<T>`, `Map<K, V>`, `Set<T>`, `Record<K, V>`.

---

## Quick Cheat Sheet

| Pattern | Example |
| --- | --- |
| Generic function | `function f<T>(x: T): T` |
| Generic type | `type Box<T> = { v: T }` |
| Generic class | `class Q<T> {}` |
| Constraint | `<T extends object>` |
| Key constraint | `<K extends keyof T>` |
| Default | `<T = string>` |
| Property type | `T[K]` |

---

## Practice Questions

**1. What problem do generics solve?**
<details><summary>Answer</summary>They let one piece of code work with many types while preserving type information.</details>

**2. How is `T` usually determined?**
<details><summary>Answer</summary>Inferred from the arguments; it can also be given explicitly with `<Type>`.</details>

**3. Write a generic function returning the last item of an array.**
<details><summary>Answer</summary>`function last<T>(a: T[]): T | undefined { return a[a.length - 1]; }`</details>

**4. What does `T extends { length: number }` mean?**
<details><summary>Answer</summary>`T` must be a type that has a numeric `length` property.</details>

**5. What does `keyof T` produce?**
<details><summary>Answer</summary>A union of the property names of `T`.</details>

**6. What is `T[K]`?**
<details><summary>Answer</summary>An indexed access type: the type of property `K` on `T`.</details>

**7. Why is `res.json() as Promise<T>` risky?**
<details><summary>Answer</summary>It is only an assertion; the real data is not checked against `T`.</details>

**8. Can a generic have a default?**
<details><summary>Answer</summary>Yes: `<T = string>`.</details>

**9. Name three built-in generic types.**
<details><summary>Answer</summary>`Array<T>`, `Promise<T>`, `Record<K, V>` (also `Map`, `Set`).</details>

**10. Why use `K extends keyof T` in `getProp`?**
<details><summary>Answer</summary>It restricts `key` to real property names and lets the return type be exactly `T[K]`.</details>
