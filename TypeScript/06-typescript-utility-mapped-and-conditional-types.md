# TypeScript Utility, Mapped and Conditional Types
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Built-in Utility Types](#1-built-in-utility-types)
2. [Mapped Types](#2-mapped-types)
3. [Key Remapping and Template Literal Types](#3-key-remapping-and-template-literal-types)
4. [Conditional Types](#4-conditional-types)
5. [infer](#5-infer)
6. [Distributive Conditional Types](#6-distributive-conditional-types)
7. [typeof and Deriving Types from Values](#7-typeof-and-deriving-types-from-values)
8. [Building Your Own Utilities](#8-building-your-own-utilities)
9. [Quick Cheat Sheet](#quick-cheat-sheet)
10. [Practice Questions](#practice-questions)

---

## 1. Built-in Utility Types

All examples use:

```typescript
interface User { id: number; name: string; email: string; age?: number }
```

| Utility | Result |
| --- | --- |
| `Partial<User>` | All props optional |
| `Required<User>` | All props required |
| `Readonly<User>` | All props readonly |
| `Pick<User, "id" \| "name">` | Only those props |
| `Omit<User, "email">` | All except those props |
| `Record<string, number>` | Object with string keys, number values |
| `Exclude<"a" \| "b", "a">` | `"b"` (remove from union) |
| `Extract<"a" \| "b", "a">` | `"a"` (keep from union) |
| `NonNullable<string \| null>` | `string` |
| `ReturnType<typeof fn>` | Function's return type |
| `Parameters<typeof fn>` | Tuple of parameter types |
| `Awaited<Promise<string>>` | `string` |

```typescript
function updateUser(id: number, changes: Partial<Omit<User, "id">>) {}
updateUser(1, { name: "New" });   // OK
```

---

## 2. Mapped Types

Create a new type by looping over the keys of another.

```typescript
type Optional<T> = { [K in keyof T]?: T[K] };           // like Partial
type Mutable<T> = { -readonly [K in keyof T]: T[K] };   // remove readonly
type Concrete<T> = { [K in keyof T]-?: T[K] };          // remove optional

type Flags<T> = { [K in keyof T]: boolean };
type UserFlags = Flags<User>;   // { id: boolean; name: boolean; ... }
```

`+` and `-` add or remove the `readonly` and `?` modifiers.

---

## 3. Key Remapping and Template Literal Types

```typescript
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type UserGetters = Getters<{ name: string; age: number }>;
// { getName: () => string; getAge: () => number }

type Event = `on${"Click" | "Hover"}`;   // "onClick" | "onHover"
```

Filter keys with `as` returning `never`:

```typescript
type OnlyStrings<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};
```

---

## 4. Conditional Types

A type-level `if`: `T extends U ? X : Y`.

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<"hi">;   // true
type B = IsString<42>;     // false

type Flatten<T> = T extends any[] ? T[number] : T;
type C = Flatten<string[]>;   // string
type D = Flatten<number>;     // number
```

---

## 5. infer

`infer` captures a type inside a conditional's pattern.

```typescript
type ElementOf<T> = T extends (infer U)[] ? U : never;
type E = ElementOf<number[]>;   // number

type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
type F = MyReturnType<() => string>;   // string

type Unwrap<T> = T extends Promise<infer U> ? U : T;
```

---

## 6. Distributive Conditional Types

When `T` is a **naked** type parameter and a union is passed, the condition applies to each member separately.

```typescript
type ToArray<T> = T extends any ? T[] : never;
type G = ToArray<string | number>;   // string[] | number[]

// Wrap in a tuple to prevent distribution
type ToArrayNonDist<T> = [T] extends [any] ? T[] : never;
type H = ToArrayNonDist<string | number>;   // (string | number)[]
```

This is how `Exclude<T, U>` works: `T extends U ? never : T`.

---

## 7. typeof and Deriving Types from Values

```typescript
const config = { host: "localhost", port: 3000 };
type Config = typeof config;   // { host: string; port: number }

const routes = ["home", "about"] as const;
type Route = (typeof routes)[number];   // "home" | "about"

function makeUser() { return { id: 1, name: "Ana" }; }
type MadeUser = ReturnType<typeof makeUser>;
```

Single source of truth: define the value once and derive the type.

---

## 8. Building Your Own Utilities

```typescript
// Make selected keys optional
type PartialBy<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>;

// Deep readonly
type DeepReadonly<T> = {
  readonly [K in keyof T]: T[K] extends object ? DeepReadonly<T[K]> : T[K];
};

// Values of an object type
type ValueOf<T> = T[keyof T];
```

---

## Quick Cheat Sheet

| Goal | Tool |
| --- | --- |
| Make props optional | `Partial<T>` |
| Select props | `Pick<T, K>` |
| Remove props | `Omit<T, K>` |
| Dictionary | `Record<K, V>` |
| Function result | `ReturnType<typeof f>` |
| Unwrap promise | `Awaited<T>` |
| Loop over keys | `{ [K in keyof T]: ... }` |
| Type-level if | `T extends U ? X : Y` |
| Capture a type | `infer R` |

---

## Practice Questions

**1. Difference between `Pick` and `Omit`?**
<details><summary>Answer</summary>`Pick` keeps the listed keys; `Omit` removes the listed keys.</details>

**2. What does `Partial<T>` do?**
<details><summary>Answer</summary>Makes every property of `T` optional.</details>

**3. Write `Required<T>` yourself.**
<details><summary>Answer</summary>`type Req<T> = { [K in keyof T]-?: T[K] }`</details>

**4. What does `infer` do?**
<details><summary>Answer</summary>Declares a type variable inside a conditional type that TS fills in by pattern matching.</details>

**5. What is `Exclude<"a" | "b" | "c", "a">`?**
<details><summary>Answer</summary>`"b" | "c"`.</details>

**6. What is a distributive conditional type?**
<details><summary>Answer</summary>A conditional type on a naked type parameter that is applied to each member of a union separately.</details>

**7. How do you get the type of a function's return value?**
<details><summary>Answer</summary>`ReturnType<typeof fn>`.</details>

**8. How do you get a union of an `as const` array's values?**
<details><summary>Answer</summary>`(typeof arr)[number]`.</details>

**9. What does `-readonly` do in a mapped type?**
<details><summary>Answer</summary>Removes the `readonly` modifier from each property.</details>

**10. Give a use of template literal types.**
<details><summary>Answer</summary>Generating string unions like `` `on${Capitalize<Event>}` `` or typed route/event names.</details>
