# TypeScript Introduction and Setup
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [What Is TypeScript?](#1-what-is-typescript)
2. [Why Use It?](#2-why-use-it)
3. [How It Works: Compile Time vs Runtime](#3-how-it-works-compile-time-vs-runtime)
4. [Installing and Running](#4-installing-and-running)
5. [Your First Program](#5-your-first-program)
6. [Type Inference](#6-type-inference)
7. [Project Setup with tsconfig.json](#7-project-setup-with-tsconfigjson)
8. [Quick Cheat Sheet](#quick-cheat-sheet)
9. [Practice Questions](#practice-questions)

---

## 1. What Is TypeScript?

**TypeScript (TS)** is JavaScript plus a **static type system**. Every valid JavaScript program is also valid TypeScript. You add *type annotations* that describe what shape your data has, and the compiler checks them before the code runs.

```typescript
function add(a: number, b: number): number {
  return a + b;
}

add(1, 2);     // OK
add("1", 2);   // Error: Argument of type 'string' is not assignable to parameter of type 'number'
```

Browsers and Node.js cannot run TypeScript directly. It is **compiled (transpiled)** to plain JavaScript, and all the types are erased.

---

## 2. Why Use It?

- **Catch bugs early**: typos, wrong argument types, and `undefined` access are flagged in the editor, not in production.
- **Better tooling**: autocomplete, go-to-definition, safe rename and refactor.
- **Self-documenting code**: a function signature tells you what goes in and what comes out.
- **Safer refactoring** in large codebases and teams.
- **Gradual adoption**: you can convert a JavaScript project one file at a time.

Trade-offs: a build step, extra syntax to learn, and types that must be kept accurate.

---

## 3. How It Works: Compile Time vs Runtime

```
 .ts source  --->  tsc (type check + transpile)  --->  .js output  --->  Node / browser
```

| | Compile time | Runtime |
| --- | --- | --- |
| Who | `tsc` compiler, your editor | Node.js, browser |
| Sees types? | Yes | **No** (erased) |
| Catches | Type errors | Runtime errors |

Important consequence: types do **not** validate data at runtime. Data from an API, a file, or user input still needs runtime validation (for example with a library like Zod).

---

## 4. Installing and Running

Install TypeScript as a dev dependency in a project:

```bash
npm init -y
npm install --save-dev typescript @types/node
npx tsc --version
```

Ways to run `.ts` files:

| Tool | Command | Notes |
| --- | --- | --- |
| `tsc` | `npx tsc` then `node dist/index.js` | Official compiler, produces JS |
| `tsx` | `npx tsx src/index.ts` | Fast runner, no type check |
| `ts-node` | `npx ts-node src/index.ts` | Older runner |
| Node 22+ | `node --experimental-strip-types src/index.ts` | Strips types only |

Use `npx tsc --noEmit` to **type check only** (common in CI).

---

## 5. Your First Program

`src/index.ts`:

```typescript
const name: string = "Ana";
let age: number = 30;
const isAdmin: boolean = false;

function greet(user: string): string {
  return `Hello, ${user}!`;
}

console.log(greet(name));
```

Compile and run:

```bash
npx tsc src/index.ts
node src/index.js
```

---

## 6. Type Inference

TypeScript often figures out the type for you, so you do not annotate everything.

```typescript
let count = 10;          // inferred: number
const title = "Notes";   // inferred: "Notes" (literal type, because const)
const nums = [1, 2, 3];  // inferred: number[]

count = "ten";           // Error
```

Rule of thumb: **annotate function parameters and public return types; let inference handle local variables.**

When there is nothing to infer from, the type is `any` (unsafe) unless you annotate:

```typescript
let x;            // implicit any (error under "strict")
let y: string;    // explicit, fine
```

---

## 7. Project Setup with tsconfig.json

Generate a starter config:

```bash
npx tsc --init
```

A sensible modern config:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "sourceMap": true
  },
  "include": ["src"]
}
```

Add scripts to `package.json`:

```json
{
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "tsx watch src/index.ts",
    "typecheck": "tsc --noEmit"
  }
}
```

---

## Quick Cheat Sheet

| Task | Command / syntax |
| --- | --- |
| Install | `npm i -D typescript @types/node` |
| Init config | `npx tsc --init` |
| Compile | `npx tsc` |
| Type check only | `npx tsc --noEmit` |
| Watch mode | `npx tsc --watch` |
| Annotate | `let x: number = 1` |
| Function | `(a: number): string => ...` |
| Always turn on | `"strict": true` |

---

## Practice Questions

**1. What happens to type annotations after compilation?**
<details><summary>Answer</summary>They are erased. The output is plain JavaScript with no type information.</details>

**2. Can Node.js run a `.ts` file directly?**
<details><summary>Answer</summary>Not traditionally. You compile with `tsc` or use a runner like `tsx`/`ts-node`. Newer Node versions can strip types with a flag.</details>

**3. What does `tsc --noEmit` do?**
<details><summary>Answer</summary>Type checks the project without writing any JavaScript files.</details>

**4. Why is `strict: true` recommended?**
<details><summary>Answer</summary>It enables a group of strict checks (like `noImplicitAny` and `strictNullChecks`) that catch many more bugs.</details>

**5. What is the inferred type of `const x = "hi"`?**
<details><summary>Answer</summary>The literal type `"hi"`. With `let x = "hi"` it would be `string`.</details>

**6. Does TypeScript check API response data at runtime?**
<details><summary>Answer</summary>No. Types exist only at compile time; use runtime validation for external data.</details>

**7. Is plain JavaScript valid TypeScript?**
<details><summary>Answer</summary>Yes. TS is a superset of JS, though strict mode may flag some JS patterns.</details>

**8. Where should you add explicit annotations?**
<details><summary>Answer</summary>On function parameters and exported function return types; let inference handle most locals.</details>

**9. What is `@types/node` for?**
<details><summary>Answer</summary>It provides type declarations for Node's built-in APIs like `fs`, `path`, and `process`.</details>

**10. What does `outDir` control?**
<details><summary>Answer</summary>The folder where compiled JavaScript files are written.</details>
