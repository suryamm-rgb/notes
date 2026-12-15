# TypeScript Learning Roadmap

### Concepts explained step by step, from the basics to advanced

---

## How to Use This Folder

Each note covers one concept and follows the same layout: a table of contents, numbered sections that move from the basic idea to the finer details, a quick cheat sheet, and 10 practice questions with answers hidden in collapsible blocks. Read the notes in order the first time; later, jump to whichever topic you need.

Code samples target **TypeScript 5.x** with `"strict": true`. Knowing [JavaScript](../JavaScript/0-javascript-overview.md) first helps a lot.

---

## Stage 1: Foundations

| # | Note | What you learn |
| --- | --- | --- |
| 00 | [Introduction and Setup](./00-typescript-introduction-and-setup.md) | What TS is, compile vs runtime, installing, running, inference, first `tsconfig.json` |
| 01 | [Basic Types](./01-typescript-basic-types.md) | Primitives, arrays, tuples, `any`/`unknown`/`never`, literals, enums, assertions |
| 02 | [Functions and Object Types](./02-typescript-functions-and-object-types.md) | Typed functions, overloads, interfaces, type aliases, index signatures |

## Stage 2: The Type System

| # | Note | What you learn |
| --- | --- | --- |
| 03 | [Unions, Intersections and Narrowing](./03-typescript-unions-intersections-and-narrowing.md) | Unions, discriminated unions, type guards, exhaustive checks, `satisfies` |
| 04 | [Classes](./04-typescript-classes.md) | Access modifiers, parameter properties, abstract classes, `implements`, `#private` |
| 05 | [Generics](./05-typescript-generics.md) | Generic functions/types/classes, constraints, `keyof`, defaults |
| 06 | [Utility, Mapped and Conditional Types](./06-typescript-utility-mapped-and-conditional-types.md) | `Partial`/`Pick`/`Omit`, mapped types, `infer`, template literal types |

## Stage 3: Real-World TypeScript

| # | Note | What you learn |
| --- | --- | --- |
| 07 | [Modules and tsconfig](./07-typescript-modules-and-tsconfig.md) | ES modules, resolution, `strict` flags, path aliases, project config |
| 08 | [Async, Errors and Declaration Files](./08-typescript-async-errors-and-declaration-files.md) | Promises, typing errors, Result pattern, Zod, `.d.ts`, `@types` |
| 09 | [Tooling and Best Practices](./09-typescript-tooling-and-best-practices.md) | ESLint, Prettier, Vitest, build tools, migrating JS, common mistakes |

---

## Related Notes

- [Express with TypeScript](../Express/22-express-with-typescript.md)
- [JavaScript notes](../JavaScript/0-javascript-overview.md)
- [Node.js notes](../Node/README.md)
