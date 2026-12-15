# TypeScript Modules and tsconfig
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [ES Modules in TypeScript](#1-es-modules-in-typescript)
2. [Type-Only Imports and Exports](#2-type-only-imports-and-exports)
3. [Namespaces and Global Scripts](#3-namespaces-and-global-scripts)
4. [Module Resolution](#4-module-resolution)
5. [Important tsconfig Options](#5-important-tsconfig-options)
6. [The strict Family](#6-the-strict-family)
7. [Path Aliases](#7-path-aliases)
8. [Project References and Extending Configs](#8-project-references-and-extending-configs)
9. [Quick Cheat Sheet](#quick-cheat-sheet)
10. [Practice Questions](#practice-questions)

---

## 1. ES Modules in TypeScript

Any file with a top-level `import` or `export` is a **module**; otherwise it is a global script.

```typescript
// math.ts
export const PI = 3.14;
export function add(a: number, b: number) { return a + b; }
export default class Calculator {}

// app.ts
import Calculator, { PI, add as sum } from "./math.js";
import * as math from "./math.js";
```

With `NodeNext` module settings, relative imports need the **`.js` extension** (even though the source is `.ts`), because that is the file Node will load.

---

## 2. Type-Only Imports and Exports

Types vanish at runtime. Mark them so bundlers and the compiler can drop the import safely.

```typescript
import type { User } from "./types.js";
import { type Order, createOrder } from "./orders.js";

export type { User };
```

Enable `"verbatimModuleSyntax": true` to enforce this explicitly.

---

## 3. Namespaces and Global Scripts

**Namespaces** are an older, pre-ES-modules feature. Prefer modules in new code.

```typescript
namespace Utils {
  export function log(m: string) { console.log(m); }
}
Utils.log("hi");
```

To add global types, use a `.d.ts` file or `declare global` inside a module:

```typescript
export {};
declare global {
  interface Window { analytics: unknown }
}
```

---

## 4. Module Resolution

How TS finds the file behind `import "x"`.

| Setting | Use for |
| --- | --- |
| `"module": "NodeNext"` + `"moduleResolution": "NodeNext"` | Node.js apps and libraries (respects `package.json` `type` and `exports`) |
| `"module": "ESNext"` + `"moduleResolution": "Bundler"` | Vite, webpack, esbuild projects |
| `"moduleResolution": "node"` | Legacy CommonJS (older projects) |

---

## 5. Important tsconfig Options

| Option | Purpose |
| --- | --- |
| `target` | JS version to emit (`ES2022`) |
| `lib` | Built-in type definitions to include (`["ES2022", "DOM"]`) |
| `module` | Module system of output |
| `outDir` / `rootDir` | Where output goes / where sources live |
| `include` / `exclude` | Which files are part of the project |
| `sourceMap` | Emit `.map` files for debugging |
| `declaration` | Emit `.d.ts` files (for libraries) |
| `noEmit` | Type check only |
| `esModuleInterop` | Smoother default imports of CommonJS packages |
| `skipLibCheck` | Skip checking `.d.ts` files; faster builds |
| `resolveJsonModule` | Allow `import data from "./x.json"` |
| `isolatedModules` | Ensure each file can be transpiled alone (needed by many tools) |
| `allowJs` / `checkJs` | Mix in and check JavaScript files |

---

## 6. The strict Family

`"strict": true` turns on all of these:

| Flag | Catches |
| --- | --- |
| `noImplicitAny` | Variables/params with no inferable type |
| `strictNullChecks` | `null`/`undefined` misuse |
| `strictFunctionTypes` | Unsafe function parameter variance |
| `strictBindCallApply` | Wrong args to `bind`/`call`/`apply` |
| `strictPropertyInitialization` | Uninitialized class fields |
| `noImplicitThis` | Untyped `this` |
| `useUnknownInCatchVariables` | `catch (e)` is `unknown`, not `any` |
| `alwaysStrict` | Emits `"use strict"` |

Worth adding on top: `noUncheckedIndexedAccess` (array/object index returns `T | undefined`), `noImplicitReturns`, `noFallthroughCasesInSwitch`, `noImplicitOverride`.

---

## 7. Path Aliases

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] }
  }
}
```

```typescript
import { db } from "@/lib/db";
```

Important: `paths` only affects **type checking**. The runtime or bundler must also resolve the alias (Vite/webpack aliases, `tsc-alias`, or Node `imports` in `package.json`).

---

## 8. Project References and Extending Configs

Share a base config:

```json
// tsconfig.json
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": { "outDir": "dist" },
  "include": ["src"]
}
```

Split large repos with **project references** (`composite: true`, `"references": [{ "path": "../shared" }]`) and build with `tsc -b` for incremental builds.

---

## Quick Cheat Sheet

| Task | Do this |
| --- | --- |
| Import only a type | `import type { T } from "./x.js"` |
| Node ESM project | `module` and `moduleResolution` = `NodeNext` |
| Bundler project | `moduleResolution: "Bundler"` |
| Max safety | `strict` + `noUncheckedIndexedAccess` |
| Type check only | `tsc --noEmit` |
| Library output | `declaration: true` |
| Share config | `"extends"` |

---

## Practice Questions

**1. What makes a file a module?**
<details><summary>Answer</summary>A top-level `import` or `export`.</details>

**2. Why write `./math.js` when the file is `math.ts`?**
<details><summary>Answer</summary>In NodeNext mode, imports reference the emitted JS filename that Node will load.</details>

**3. What does `import type` do?**
<details><summary>Answer</summary>Imports only a type; the import is erased from the JavaScript output.</details>

**4. What is `skipLibCheck`?**
<details><summary>Answer</summary>Skips type checking of declaration files, speeding up compilation and avoiding third-party type conflicts.</details>

**5. Do `paths` aliases work at runtime automatically?**
<details><summary>Answer</summary>No. They only affect type checking; the bundler or runtime must resolve them too.</details>

**6. Name three flags enabled by `strict`.**
<details><summary>Answer</summary>`noImplicitAny`, `strictNullChecks`, `strictPropertyInitialization` (also others).</details>

**7. What does `noUncheckedIndexedAccess` do?**
<details><summary>Answer</summary>Makes `arr[i]` and index-signature reads include `undefined` in their type.</details>

**8. When should you set `declaration: true`?**
<details><summary>Answer</summary>When publishing a library so consumers get `.d.ts` type files.</details>

**9. What does `extends` in tsconfig do?**
<details><summary>Answer</summary>Inherits settings from another config file, which you can then override.</details>

**10. Namespaces or modules for new code?**
<details><summary>Answer</summary>ES modules.</details>
