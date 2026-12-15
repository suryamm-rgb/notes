# TypeScript Tooling and Best Practices
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Core Best Practices](#1-core-best-practices)
2. [Common Mistakes](#2-common-mistakes)
3. [ESLint with typescript-eslint](#3-eslint-with-typescript-eslint)
4. [Formatting with Prettier](#4-formatting-with-prettier)
5. [Testing](#5-testing)
6. [Build Tools](#6-build-tools)
7. [Migrating a JavaScript Project](#7-migrating-a-javascript-project)
8. [Type-Level Testing](#8-type-level-testing)
9. [Quick Cheat Sheet](#quick-cheat-sheet)
10. [Practice Questions](#practice-questions)

---

## 1. Core Best Practices

1. **Enable `strict`** from day one.
2. **Prefer `unknown` over `any`**, and narrow it.
3. **Let inference work** for locals; annotate function boundaries.
4. **Model states with discriminated unions** instead of many optional fields.
5. **Derive types from values** (`typeof`, `as const`, `z.infer`) to keep a single source of truth.
6. **Validate external data** at runtime.
7. **Use `readonly`** for data that should not change.
8. **Prefer union literals over enums** unless you need runtime enum objects.
9. **Avoid type assertions** (`as`); use narrowing or type guards.
10. **Keep types close to where they are used**; export only what others need.

Bad vs good state modeling:

```typescript
// Bad: impossible states are representable
type State = { loading: boolean; data?: User; error?: string };

// Good
type State =
  | { status: "loading" }
  | { status: "success"; data: User }
  | { status: "error"; error: string };
```

---

## 2. Common Mistakes

| Mistake | Better |
| --- | --- |
| `any` everywhere | `unknown` + narrowing, or generics |
| `as User` on API data | Runtime validation (Zod) |
| `!` non-null assertions | Check for null, or restructure |
| Giant `interface` with optional fields | Discriminated unions |
| `Object`, `Function`, `{}` types | `object`, specific function types, `Record` |
| Using `enum` by default | Literal unions / `as const` objects |
| `@ts-ignore` | `@ts-expect-error` with a comment (fails when fixed) |
| Duplicating types by hand | `Pick`, `Omit`, `ReturnType`, `typeof` |

---

## 3. ESLint with typescript-eslint

```bash
npm install --save-dev eslint typescript-eslint
```

`eslint.config.js` (flat config):

```javascript
import eslint from "@eslint/js";
import tseslint from "typescript-eslint";

export default tseslint.config(
  eslint.configs.recommended,
  ...tseslint.configs.recommendedTypeChecked,
  { languageOptions: { parserOptions: { projectService: true } } },
);
```

Useful rules: `no-explicit-any`, `no-floating-promises`, `no-unused-vars`, `consistent-type-imports`, `no-non-null-assertion`.

---

## 4. Formatting with Prettier

```bash
npm install --save-dev prettier
npx prettier --write .
```

Let Prettier handle formatting and ESLint handle correctness; do not make them fight over style.

---

## 5. Testing

**Vitest** works with TS out of the box:

```bash
npm install --save-dev vitest
```

```typescript
// sum.test.ts
import { describe, it, expect } from "vitest";
import { sum } from "./sum.js";

describe("sum", () => {
  it("adds numbers", () => {
    expect(sum(1, 2)).toBe(3);
  });
});
```

Run with `npx vitest`. Jest works with `ts-jest` or `@swc/jest`. Node also has a built-in test runner usable with `tsx --test`.

---

## 6. Build Tools

| Tool | Role |
| --- | --- |
| `tsc` | Type check and emit; best for libraries |
| `tsx` | Run TS directly in dev |
| `esbuild` / `swc` | Very fast transpile only (no type check) |
| `tsup` | Bundle libraries (ESM + CJS + `.d.ts`) |
| `vite` | Frontend dev server and bundler |

Typical pairing: a fast tool for building/running, plus `tsc --noEmit` in CI for type checking.

---

## 7. Migrating a JavaScript Project

1. `npm i -D typescript @types/node`, add `tsconfig.json` with `"allowJs": true`.
2. Start with `"strict": false`, then enable flags one by one.
3. Rename files `.js` to `.ts` gradually, starting with leaf modules (few imports).
4. Add `// @ts-check` to JS files you are not ready to rename.
5. Replace `any` over time; track with an ESLint rule.
6. Turn on `strict` when the error count is manageable.

---

## 8. Type-Level Testing

Check that your complex types behave as intended.

```typescript
type Equal<A, B> =
  (<T>() => T extends A ? 1 : 2) extends (<T>() => T extends B ? 1 : 2) ? true : false;

type Expect<T extends true> = T;

type _test1 = Expect<Equal<ReturnType<() => string>, string>>;
// compile error if the assertion is false
```

Libraries like `vitest`'s `expectTypeOf` and `tsd` provide this ready-made.

---

## Quick Cheat Sheet

| Goal | Tool |
| --- | --- |
| Type check in CI | `tsc --noEmit` |
| Lint | `typescript-eslint` |
| Format | Prettier |
| Unit tests | Vitest / Jest |
| Run TS in dev | `tsx watch` |
| Bundle a library | `tsup` |
| Suppress an error | `// @ts-expect-error reason` |
| Runtime validation | Zod |

---

## Practice Questions

**1. Why `@ts-expect-error` over `@ts-ignore`?**
<details><summary>Answer</summary>It errors if the suppressed line is later fixed, so stale suppressions do not linger.</details>

**2. Why model state as a discriminated union?**
<details><summary>Answer</summary>It makes impossible combinations unrepresentable and gives automatic narrowing.</details>

**3. Do `esbuild` and `swc` type check?**
<details><summary>Answer</summary>No. They only strip types; run `tsc --noEmit` for checking.</details>

**4. What is `no-floating-promises` for?**
<details><summary>Answer</summary>Catches promises that are neither awaited nor handled, a common source of silent bugs.</details>

**5. How do you start migrating a JS project gradually?**
<details><summary>Answer</summary>Enable `allowJs`, rename files one by one, and tighten strictness over time.</details>

**6. Why avoid the `Object` and `{}` types?**
<details><summary>Answer</summary>They accept almost any value, including primitives, so they give little safety.</details>

**7. How do you avoid duplicating a type that already exists?**
<details><summary>Answer</summary>Derive it using utilities like `Pick`, `Omit`, `ReturnType`, or `typeof`.</details>

**8. What should handle formatting vs correctness?**
<details><summary>Answer</summary>Prettier for formatting, ESLint for correctness and code-quality rules.</details>

**9. What is a good CI type check command?**
<details><summary>Answer</summary>`npx tsc --noEmit`.</details>

**10. Which tool bundles a library with `.d.ts` files?**
<details><summary>Answer</summary>`tsup` (or `tsc` with `declaration: true`).</details>
