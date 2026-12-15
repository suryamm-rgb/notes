# TypeScript Async, Errors and Declaration Files
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Typing Promises and async/await](#1-typing-promises-and-asyncawait)
2. [Promise Combinators](#2-promise-combinators)
3. [Typing Errors](#3-typing-errors)
4. [Result Pattern](#4-result-pattern)
5. [Validating External Data at Runtime](#5-validating-external-data-at-runtime)
6. [Declaration Files (.d.ts)](#6-declaration-files-dts)
7. [DefinitelyTyped and @types](#7-definitelytyped-and-types)
8. [Declaring Untyped Modules and Globals](#8-declaring-untyped-modules-and-globals)
9. [Quick Cheat Sheet](#quick-cheat-sheet)
10. [Practice Questions](#practice-questions)

---

## 1. Typing Promises and async/await

An `async` function always returns a `Promise`.

```typescript
async function getUser(id: number): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return (await res.json()) as User;
}

const p: Promise<number> = new Promise((resolve) => resolve(1));
```

`Awaited<T>` unwraps promise types: `Awaited<Promise<string>>` is `string`.

---

## 2. Promise Combinators

```typescript
const [user, posts] = await Promise.all([getUser(1), getPosts(1)]);
// types: [User, Post[]] (tuple preserved)

const results = await Promise.allSettled([getUser(1), getUser(2)]);
for (const r of results) {
  if (r.status === "fulfilled") console.log(r.value);
  else console.error(r.reason);
}

const fastest = await Promise.race([getUser(1), timeout(1000)]);
```

---

## 3. Typing Errors

With `strict`, `catch (e)` gives `unknown`. Narrow before use.

```typescript
try {
  await getUser(1);
} catch (e) {
  if (e instanceof Error) console.error(e.message);
  else console.error("Unknown error", e);
}
```

Custom error classes:

```typescript
class HttpError extends Error {
  constructor(public status: number, message: string) {
    super(message);
    this.name = "HttpError";
  }
}

if (e instanceof HttpError && e.status === 404) { /* ... */ }
```

Functions cannot declare thrown types in TS; document them or use a Result type.

---

## 4. Result Pattern

Return errors as values so callers must handle them.

```typescript
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

async function safeGetUser(id: number): Promise<Result<User>> {
  try {
    return { ok: true, value: await getUser(id) };
  } catch (e) {
    return { ok: false, error: e instanceof Error ? e : new Error(String(e)) };
  }
}

const r = await safeGetUser(1);
if (r.ok) console.log(r.value.name);
else console.error(r.error.message);
```

---

## 5. Validating External Data at Runtime

`as User` does not verify anything. Use a schema library to validate and infer the type from one definition.

```typescript
import { z } from "zod";

const UserSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.string().email(),
});

type User = z.infer<typeof UserSchema>;

const user = UserSchema.parse(await res.json());   // throws if invalid
const safe = UserSchema.safeParse(data);           // { success, data | error }
```

Validate at every trust boundary: HTTP bodies, env vars, files, `localStorage`, message queues.

---

## 6. Declaration Files (.d.ts)

A `.d.ts` file holds **only types**, no runtime code. It describes JavaScript for the compiler.

```typescript
// math-lib.d.ts
export function add(a: number, b: number): number;
export const VERSION: string;
export interface Options { precise?: boolean }
```

Libraries ship these via `"types"` in `package.json`, generated with `declaration: true`.

---

## 7. DefinitelyTyped and @types

For JavaScript packages without bundled types, the community publishes typings under `@types/*`.

```bash
npm install express
npm install --save-dev @types/express @types/node
```

TS finds them automatically. Many modern packages (axios, zod, date-fns) include their own types, so no `@types` needed.

---

## 8. Declaring Untyped Modules and Globals

Quick escape hatch for a package with no types:

```typescript
// src/types/shims.d.ts
declare module "legacy-lib";                 // everything is any

declare module "legacy-lib" {                // or describe what you use
  export function run(input: string): number;
}

declare module "*.svg" {
  const url: string;
  export default url;
}

declare const __APP_VERSION__: string;       // a global injected by the build
```

Ensure the file is within `include` in `tsconfig.json`.

---

## Quick Cheat Sheet

| Task | Code |
| --- | --- |
| Async return | `Promise<T>` |
| Unwrap | `Awaited<T>` |
| Parallel | `Promise.all([...])` |
| Don't fail fast | `Promise.allSettled` |
| Catch variable | `unknown`, narrow with `instanceof` |
| Custom error | `class X extends Error` |
| Validate data | Zod `parse` / `safeParse` |
| Types for JS lib | `npm i -D @types/<pkg>` |
| Untyped module | `declare module "name";` |

---

## Practice Questions

**1. What type does an `async` function return?**
<details><summary>Answer</summary>`Promise<T>`, where `T` is the type of the returned value.</details>

**2. What is the type of `e` in `catch (e)` under strict mode?**
<details><summary>Answer</summary>`unknown`.</details>

**3. Why is `(await res.json()) as User` unsafe?**
<details><summary>Answer</summary>It is only a compile-time claim; the actual response could have any shape.</details>

**4. What is the benefit of a Result type?**
<details><summary>Answer</summary>Errors become part of the return type, so callers are forced to handle them.</details>

**5. What does `Promise.allSettled` return?**
<details><summary>Answer</summary>An array of `{status, value}` or `{status, reason}` for every promise, never rejecting.</details>

**6. What is a `.d.ts` file?**
<details><summary>Answer</summary>A declaration file containing only type information, describing JavaScript code.</details>

**7. What is `@types/node` and where do these packages come from?**
<details><summary>Answer</summary>Community typings from DefinitelyTyped for packages that do not ship their own types.</details>

**8. How do you quickly silence a missing-types error for a package?**
<details><summary>Answer</summary>`declare module "pkg";` in a `.d.ts` file (everything becomes `any`).</details>

**9. How does Zod help with TypeScript?**
<details><summary>Answer</summary>It validates data at runtime and infers the static type from the same schema via `z.infer`.</details>

**10. Can TypeScript express which errors a function throws?**
<details><summary>Answer</summary>No. Use documentation or return a Result type.</details>
