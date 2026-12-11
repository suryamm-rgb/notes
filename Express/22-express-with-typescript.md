# Express with TypeScript

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why TypeScript with Express](#1-why-typescript-with-express)
2. [Project Setup](#2-project-setup)
3. [tsconfig.json Explained](#3-tsconfigjson-explained)
4. [Running in Development: tsx and ts-node](#4-running-in-development-tsx-and-ts-node)
5. [Typing Request, Response and Handlers](#5-typing-request-response-and-handlers)
6. [Extending the Request Object](#6-extending-the-request-object)
7. [Typed Middleware](#7-typed-middleware)
8. [Runtime Validation with Zod and Type Inference](#8-runtime-validation-with-zod-and-type-inference)
9. [Error Types and Error Handling](#9-error-types-and-error-handling)
10. [Typed Routers, Services and Dependency Injection](#10-typed-routers-services-and-dependency-injection)
11. [Typed Environment Configuration](#11-typed-environment-configuration)
12. [Project Layout](#12-project-layout)
13. [Build and Run](#13-build-and-run)
14. [Testing and Linting](#14-testing-and-linting)
15. [Common Pitfalls](#15-common-pitfalls)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. Why TypeScript with Express

Plain Express is flexible, but `req.body`, `req.params` and `req.query` are loosely typed and mistakes only show up at runtime.

```js
// JavaScript: typo goes unnoticed until a user hits the route
app.get('/users/:id', (req, res) => {
  res.json({ id: req.params.idd }); // undefined at runtime
});
```

```ts
// TypeScript: compile-time error when params are typed
app.get('/users/:id', (req, res) => {
  res.json({ id: req.params.idd });
  // error TS7053 / TS2339: Property 'idd' does not exist on type ...
});
```

Benefits:

- Catch typos, wrong argument types and missing fields before running.
- Autocomplete and safe refactoring across routes, services and models.
- Self-documenting code: handler signatures describe inputs and outputs.
- Shared types between validation, database and API responses.

Important limit: **types are erased at runtime**. TypeScript cannot check that an incoming JSON body actually matches your interface. You still need runtime validation (section 8).

---

## 2. Project Setup

### 2.1 Initialize

```bash
mkdir express-ts && cd express-ts
npm init -y
npm install express zod
npm install -D typescript tsx @types/node @types/express
npx tsc --init
```

For Express 5 (current default on npm), install `@types/express@5`. For Express 4, use `@types/express@4`. Keep the major versions aligned.

```bash
npm install express@5
npm install -D @types/express@5
```

### 2.2 package.json

```json
{
  "name": "express-ts",
  "version": "1.0.0",
  "type": "module",
  "engines": { "node": ">=22" },
  "scripts": {
    "dev": "tsx watch --env-file=.env src/server.ts",
    "build": "tsc -p tsconfig.build.json",
    "start": "node dist/server.js",
    "typecheck": "tsc --noEmit",
    "test": "vitest run"
  },
  "dependencies": {
    "express": "^5.0.0",
    "zod": "^3.23.0"
  },
  "devDependencies": {
    "@types/express": "^5.0.0",
    "@types/node": "^22.0.0",
    "tsx": "^4.19.0",
    "typescript": "^5.6.0"
  }
}
```

### 2.3 First file

```ts
// src/server.ts
import express, { type Request, type Response } from 'express';

const app = express();
app.use(express.json());

app.get('/', (req: Request, res: Response) => {
  res.json({ message: 'Hello TypeScript + Express' });
});

const PORT = Number(process.env.PORT ?? 3000);
app.listen(PORT, () => {
  console.log(`Listening on http://localhost:${PORT}`);
});
// Listening on http://localhost:3000
```

Note: with `"type": "module"` and `module: NodeNext`, relative imports must include the `.js` extension (see section 3.3).

---

## 3. tsconfig.json Explained

### 3.1 A solid modern config

```json
{
  "compilerOptions": {
    /* Language and output */
    "target": "ES2023",
    "lib": ["ES2023"],
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "dist",
    "rootDir": "src",

    /* Strictness (keep all of these on) */
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "exactOptionalPropertyTypes": false,

    /* Interop and safety */
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,

    /* Debugging */
    "sourceMap": true,
    "declaration": false
  },
  "include": ["src/**/*", "types/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### 3.2 Key options

| Option | Why |
|---|---|
| `target: ES2023` | Node 22 supports modern syntax natively; no downleveling needed |
| `module/moduleResolution: NodeNext` | Matches how Node resolves ESM/CJS |
| `strict` | Enables `strictNullChecks`, `noImplicitAny`, etc. The most valuable single flag |
| `noUncheckedIndexedAccess` | `arr[0]` and `obj[key]` become `T \| undefined`; forces checks |
| `skipLibCheck` | Faster builds, avoids errors from third-party `.d.ts` |
| `isolatedModules` | Required by tsx/esbuild style transpilers |
| `verbatimModuleSyntax` | Forces `import type` for type-only imports, so they are erased predictably |
| `outDir` / `rootDir` | Compiled JS goes to `dist`, mirroring `src` |

### 3.3 ESM import extensions

With `NodeNext` and ESM, write the emitted file extension in imports:

```ts
import { userRouter } from './routes/users.js'; // file is users.ts, but import ".js"
```

TypeScript maps `.js` to `.ts` during type checking. If you prefer not to write extensions, use a bundler (esbuild, tsup) and `moduleResolution: "Bundler"`, or use CommonJS (`"module": "CommonJS"` and no `"type": "module"`).

### 3.4 Separate build config

```json
// tsconfig.build.json
{
  "extends": "./tsconfig.json",
  "compilerOptions": { "noEmit": false },
  "exclude": ["node_modules", "dist", "**/*.test.ts", "tests"]
}
```

`tsconfig.json` (for editor and typecheck) includes tests; `tsconfig.build.json` leaves them out of `dist`.

### 3.5 Path aliases (optional)

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] }
  }
}
```

Caution: `tsc` does **not** rewrite alias paths in output. Plain `node dist/server.js` would fail on `@/...` imports. Use `tsc-alias`, a bundler (tsup), or Node's `package.json` `"imports"` field (`"#app/*": "./dist/*"`) if you need aliases. Relative imports avoid the problem entirely.

---

## 4. Running in Development: tsx and ts-node

### 4.1 tsx (recommended)

`tsx` runs TypeScript directly using esbuild, with fast startup and good ESM/CJS support. It does **not** type-check; run `tsc --noEmit` separately.

```bash
npx tsx src/server.ts            # run once
npx tsx watch src/server.ts      # restart on file change
npx tsx watch --env-file=.env src/server.ts
```

```
$ npm run dev
Listening on http://localhost:3000
```

### 4.2 ts-node

Older, slower, checks types by default.

```bash
npm i -D ts-node
npx ts-node src/server.ts                  # CommonJS
node --loader ts-node/esm src/server.ts    # ESM (experimental, fiddly)
npx ts-node --transpile-only src/server.ts # skip type-check for speed
```

### 4.3 Node's built-in type stripping

Node 22.6+ can run `.ts` files that use only erasable syntax:

```bash
node --experimental-strip-types src/server.ts    # Node 22.6+
node src/server.ts                               # Node 23.6+ / 24 enabled by default
```

Limitations: no `enum`, `namespace`, constructor parameter properties, or path aliases, and imports need the `.ts` extension (use `allowImportingTsExtensions` and `rewriteRelativeImportExtensions` on TS 5.7+). It does no type-checking. Good for small services; tsx remains more forgiving.

### 4.4 Comparison

| Tool | Type-checks | Speed | Notes |
|---|---|---|---|
| `tsx` | No | Very fast | Best dev experience |
| `ts-node` | Yes (default) | Slow | Legacy but works |
| `node --experimental-strip-types` | No | Fast, no dependency | Erasable syntax only |
| `tsc` then `node` | Yes | Build step | Production path |

A typical workflow: `tsx watch` in one terminal, and `tsc --noEmit --watch` in another (or rely on the editor and CI for type errors).

---

## 5. Typing Request, Response and Handlers

### 5.1 The basics

```ts
import type { Request, Response, NextFunction, RequestHandler } from 'express';

app.get('/hello', (req: Request, res: Response) => {
  res.send('hi');
});
```

Inline handlers passed directly to `app.get(...)` get contextual typing, so annotations are often unnecessary:

```ts
app.get('/hello', (req, res) => {
  req;  // Request<ParamsDictionary, any, any, ParsedQs, Record<string, any>>
  res.send('hi');
});
```

Annotate explicitly when the handler is defined separately:

```ts
const hello: RequestHandler = (req, res) => {
  res.send('hi');
};
app.get('/hello', hello);
```

### 5.2 The four generics of `Request`

```ts
Request<Params, ResBody, ReqBody, ReqQuery, Locals>
```

| Generic | What | Default |
|---|---|---|
| `Params` | `req.params` (route params) | `ParamsDictionary` (`{ [k: string]: string }`) |
| `ResBody` | Body type for `res.json/send` | `any` |
| `ReqBody` | `req.body` | `any` |
| `ReqQuery` | `req.query` | `ParsedQs` |
| `Locals` | `res.locals` | `Record<string, any>` |

### 5.3 Typed params, body and query

```ts
import type { Request, Response } from 'express';

interface UserParams { id: string }
interface CreateUserBody { name: string; email: string; age?: number }
interface UserResponse { id: string; name: string; email: string }
interface ListQuery { page?: string; limit?: string }

// Params and body
app.post(
  '/users',
  (req: Request<{}, UserResponse, CreateUserBody>, res: Response<UserResponse>) => {
    const { name, email } = req.body;       // typed
    res.status(201).json({ id: 'u_1', name, email });
    // res.json({ foo: 1 });  // error: not assignable to UserResponse
  }
);

app.get(
  '/users/:id',
  (req: Request<UserParams, UserResponse | { error: string }>, res: Response<UserResponse | { error: string }>) => {
    const { id } = req.params;              // string
    if (id === '0') return res.status(404).json({ error: 'Not found' });
    return res.json({ id, name: 'Ada', email: 'ada@example.com' });
  }
);

app.get('/users', (req: Request<{}, unknown, unknown, ListQuery>, res) => {
  const page = Number(req.query.page ?? 1);   // string | undefined -> number
  const limit = Number(req.query.limit ?? 20);
  res.json({ page, limit });
});
```

Honest warning: these annotations are **promises, not guarantees**. A client can send anything. Annotating `req.body` as `CreateUserBody` makes the compiler trust it. Validate with Zod and derive types from the schema (section 8).

### 5.4 Reusable handler type aliases

```ts
import type { Request, Response, NextFunction } from 'express';

export type Handler<
  P = {},
  ResBody = unknown,
  ReqBody = unknown,
  Q = {}
> = (
  req: Request<P, ResBody, ReqBody, Q>,
  res: Response<ResBody>,
  next: NextFunction
) => void | Promise<void>;

const createUser: Handler<{}, UserResponse, CreateUserBody> = async (req, res) => {
  res.status(201).json({ id: 'u_1', name: req.body.name, email: req.body.email });
};
```

### 5.5 Handler return types: Express 4 vs 5

- `Promise<void>` is the usual return type. Writing `return res.json(...)` returns the `Response` object, which can conflict with `void` return type in some typings. Either do not return the response, or use `res.json(...); return;`.
- **Express 5** natively handles rejected promises from async handlers (forwards to error middleware). In **Express 4**, an async handler that throws is not caught; wrap it:

```ts
import type { Request, Response, NextFunction, RequestHandler } from 'express';

export const asyncHandler =
  <P = {}, ResBody = any, ReqBody = any, Q = any>(
    fn: (req: Request<P, ResBody, ReqBody, Q>, res: Response<ResBody>, next: NextFunction) => Promise<unknown>
  ): RequestHandler<P, ResBody, ReqBody, Q> =>
  (req, res, next) => {
    fn(req, res, next).catch(next);
  };
```

### 5.6 `res.locals` typing

```ts
interface AuthLocals { userId: string }

const whoami = (req: Request, res: Response<unknown, AuthLocals>) => {
  res.json({ userId: res.locals.userId }); // string
};
```

### 5.7 Typing `req.params` with route string inference

`@types/express` infers params from the path string literal when the route is defined inline:

```ts
app.get('/posts/:postId/comments/:commentId', (req, res) => {
  req.params.postId;      // string
  req.params.commentId;   // string
  // req.params.nope;     // error
});
```

Inference is lost once the handler is separated from the route, so use the explicit generic there.

---

## 6. Extending the Request Object

A common need: auth middleware attaches `req.user`. Plain `req.user = ...` errors because `Request` has no `user`.

### 6.1 Declaration merging (global augmentation)

```ts
// src/types/express.d.ts
import type { JwtPayload } from '../auth/jwt.js';

declare global {
  namespace Express {
    interface Request {
      user?: JwtPayload;
      requestId: string;
    }
    interface Locals {
      startedAt: number;
    }
  }
}

export {}; // makes this file a module so `declare global` works
```

Make sure the file is included by `tsconfig.json` (`"include": ["src/**/*"]` covers `src/types/`). With `tsx`, the declaration is only needed for the type checker, not at runtime.

Use it:

```ts
import type { RequestHandler } from 'express';
import { verifyToken } from '../auth/jwt.js';

export const authenticate: RequestHandler = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) {
    res.status(401).json({ error: 'Missing token' });
    return;
  }
  try {
    req.user = verifyToken(token); // typed JwtPayload
    next();
  } catch {
    res.status(401).json({ error: 'Invalid token' });
  }
};

app.get('/me', authenticate, (req, res) => {
  res.json({ id: req.user?.sub });  // user is optional: must check
});
```

### 6.2 The optional-property problem

Because `user?` is optional on every request, every handler must check `req.user`. Two cleaner patterns:

**A. Assertion helper**

```ts
import type { Request } from 'express';

export function requireUser(req: Request): asserts req is Request & { user: JwtPayload } {
  if (!req.user) throw new HttpError(401, 'Unauthorized');
}

app.get('/me', authenticate, (req, res) => {
  requireUser(req);
  res.json({ id: req.user.sub });   // now non-optional
});
```

**B. Authenticated request type**

```ts
export type AuthedRequest<P = {}, ResBody = any, ReqBody = any, Q = any> =
  Request<P, ResBody, ReqBody, Q> & { user: JwtPayload };

export const authed =
  <P, ResBody, ReqBody, Q>(
    handler: (req: AuthedRequest<P, ResBody, ReqBody, Q>, res: Response<ResBody>, next: NextFunction) => unknown
  ): RequestHandler<P, ResBody, ReqBody, Q> =>
  (req, res, next) => {
    if (!req.user) {
      res.status(401).json({ error: 'Unauthorized' } as any);
      return;
    }
    return void handler(req as AuthedRequest<P, ResBody, ReqBody, Q>, res, next);
  };

app.get('/me', authenticate, authed((req, res) => {
  res.json({ id: req.user.sub });   // user is required here
}));
```

### 6.3 Using `res.locals` instead

`res.locals` is meant for per-request data and avoids global augmentation:

```ts
app.use((req, res: Response<unknown, { startedAt: number }>, next) => {
  res.locals.startedAt = Date.now();
  next();
});
```

Trade-off: types on `res.locals` must be repeated in each handler's `Response<..., Locals>` unless you augment `Express.Locals` globally.

### 6.4 Augmenting third-party types

For `express-session`:

```ts
import 'express-session';

declare module 'express-session' {
  interface SessionData {
    userId: string;
    cart: { sku: string; qty: number }[];
  }
}
```

---

## 7. Typed Middleware

### 7.1 Basic middleware

```ts
import type { Request, Response, NextFunction, RequestHandler } from 'express';

export const logger: RequestHandler = (req, res, next) => {
  const start = performance.now();
  res.on('finish', () => {
    console.log(`${req.method} ${req.originalUrl} ${res.statusCode} ${(performance.now() - start).toFixed(1)}ms`);
  });
  next();
};
// GET /users 200 3.2ms
```

### 7.2 Middleware factories (configurable)

```ts
export function requireRole(...roles: Array<'admin' | 'editor' | 'user'>): RequestHandler {
  return (req, res, next) => {
    if (!req.user || !roles.includes(req.user.role)) {
      res.status(403).json({ error: 'Forbidden' });
      return;
    }
    next();
  };
}

app.delete('/users/:id', authenticate, requireRole('admin'), deleteUser);
```

The literal union on `roles` stops `requireRole('adimn')` at compile time.

### 7.3 Generic validation middleware

```ts
import type { RequestHandler } from 'express';
import type { ZodSchema } from 'zod';

export function validateBody<T>(schema: ZodSchema<T>): RequestHandler<{}, unknown, T> {
  return (req, res, next) => {
    const result = schema.safeParse(req.body);
    if (!result.success) {
      res.status(400).json({ error: 'Validation failed', issues: result.error.flatten() });
      return;
    }
    req.body = result.data; // replaced with parsed (and transformed) data
    next();
  };
}
```

Using it in a route, the body type flows through:

```ts
import { z } from 'zod';

const CreateUser = z.object({ name: z.string().min(1), email: z.string().email() });
type CreateUser = z.infer<typeof CreateUser>;

app.post('/users', validateBody(CreateUser), (req, res) => {
  req.body.name;   // string  (typed from schema)
  req.body.email;  // string
  res.status(201).json({ ok: true });
});
```

This works because both the middleware and the final handler are typed with the same `ReqBody`; TypeScript infers it from the middleware argument in the overloaded `app.post`.

### 7.4 Error-handling middleware

Four parameters make it an error handler; TypeScript's `ErrorRequestHandler` gives the right types.

```ts
import type { ErrorRequestHandler } from 'express';

export const errorHandler: ErrorRequestHandler = (err, req, res, next) => {
  // `err` is `any` by definition of the type; narrow it before use
  console.error(err);
  res.status(500).json({ error: 'Internal Server Error' });
};

app.use(errorHandler); // register LAST
```

Details in section 9.

### 7.5 Middleware that adds typed data

```ts
export const requestId: RequestHandler = (req, res, next) => {
  req.requestId = (req.headers['x-request-id'] as string | undefined) ?? crypto.randomUUID();
  res.setHeader('x-request-id', req.requestId);
  next();
};
```

(`requestId` was declared in the global augmentation from section 6.)

### 7.6 Order matters

```ts
app.use(requestId);
app.use(logger);
app.use(express.json());
app.use('/api', apiRouter);
app.use(notFound);        // 404 handler
app.use(errorHandler);    // error handler last
```

---

## 8. Runtime Validation with Zod and Type Inference

TypeScript types vanish at compile time, so validate untrusted input at runtime. **Zod** lets you write the schema once and **infer** the TypeScript type from it, so there is a single source of truth.

### 8.1 Schema and inferred type

```ts
import { z } from 'zod';

export const CreateUserSchema = z.object({
  name: z.string().trim().min(1).max(100),
  email: z.string().email().toLowerCase(),
  age: z.number().int().min(0).max(130).optional(),
  role: z.enum(['user', 'editor', 'admin']).default('user'),
});

export type CreateUserInput = z.infer<typeof CreateUserSchema>;
// { name: string; email: string; age?: number | undefined; role: 'user' | 'editor' | 'admin' }
```

Note `z.infer` gives the **output** type (after defaults/transforms). Use `z.input<typeof S>` for the type before parsing.

```ts
type Raw = z.input<typeof CreateUserSchema>;   // role is optional here
```

### 8.2 Validating params, query and body together

```ts
import { z, type ZodTypeAny } from 'zod';
import type { RequestHandler } from 'express';

interface Schemas<P extends ZodTypeAny, Q extends ZodTypeAny, B extends ZodTypeAny> {
  params?: P;
  query?: Q;
  body?: B;
}

export function validate<
  P extends ZodTypeAny = z.ZodObject<{}>,
  Q extends ZodTypeAny = z.ZodObject<{}>,
  B extends ZodTypeAny = z.ZodUnknown
>(schemas: Schemas<P, Q, B>): RequestHandler<z.infer<P>, unknown, z.infer<B>, z.infer<Q>> {
  return (req, res, next) => {
    const errors: Record<string, unknown> = {};

    if (schemas.params) {
      const r = schemas.params.safeParse(req.params);
      if (r.success) req.params = r.data; else errors.params = r.error.flatten();
    }
    if (schemas.query) {
      const r = schemas.query.safeParse(req.query);
      // Express 5: req.query is a getter; store parsed data elsewhere (see note below)
      if (r.success) res.locals.query = r.data; else errors.query = r.error.flatten();
    }
    if (schemas.body) {
      const r = schemas.body.safeParse(req.body);
      if (r.success) req.body = r.data; else errors.body = r.error.flatten();
    }

    if (Object.keys(errors).length > 0) {
      res.status(400).json({ error: 'Validation failed', details: errors });
      return;
    }
    next();
  };
}
```

Express 5 note: `req.query` became a read-only getter, so you cannot assign to it. Keep parsed query data on `res.locals` (or a custom property), or parse again inside the handler.

### 8.3 Simpler: parse inside the handler

Often the most readable approach, and fully type-safe:

```ts
const ListQuery = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  search: z.string().optional(),
});

const IdParams = z.object({ id: z.string().uuid() });

app.get('/users', async (req, res) => {
  const { page, limit, search } = ListQuery.parse(req.query); // throws ZodError -> error middleware
  const users = await userService.list({ page, limit, search });
  res.json({ page, limit, data: users });
});

app.get('/users/:id', async (req, res) => {
  const { id } = IdParams.parse(req.params);
  res.json(await userService.get(id));
});
// GET /users?page=abc -> 400 { "error": "Validation failed", ... } via the error handler
```

`z.coerce.number()` turns query strings like `"2"` into numbers.

### 8.4 Response typing from schemas

```ts
const UserDto = z.object({ id: z.string().uuid(), name: z.string(), email: z.string().email() });
type UserDto = z.infer<typeof UserDto>;

app.get('/users/:id', async (req, res: Response<UserDto>) => {
  const user = await userService.get(req.params.id);
  res.json(UserDto.parse(user)); // strips extra fields like passwordHash
});
```

Parsing the output strips unknown keys by default, preventing accidental data leaks.

### 8.5 Zod v4 notes

Zod 4 keeps the same `z.object` / `z.infer` API; top-level formats are also available as `z.email()`, `z.uuid()`. Error formatting helpers changed (`z.treeifyError`, `z.flattenError`). Check the docs for the version you install.

### 8.6 Other options

`valibot`, `arktype`, `typebox` (JSON Schema, great with Fastify), and `class-validator` (decorators) fill the same role. The pattern is the same: runtime schema -> inferred static type.

---

## 9. Error Types and Error Handling

### 9.1 Custom error class hierarchy

```ts
// src/errors.ts
export class HttpError extends Error {
  constructor(
    public readonly status: number,
    message: string,
    public readonly code: string = 'HTTP_ERROR',
    public readonly details?: unknown
  ) {
    super(message);
    this.name = new.target.name;
    Error.captureStackTrace?.(this, new.target);
  }
}

export class NotFoundError extends HttpError {
  constructor(resource = 'Resource') {
    super(404, `${resource} not found`, 'NOT_FOUND');
  }
}

export class BadRequestError extends HttpError {
  constructor(message = 'Bad request', details?: unknown) {
    super(400, message, 'BAD_REQUEST', details);
  }
}

export class UnauthorizedError extends HttpError {
  constructor(message = 'Unauthorized') {
    super(401, message, 'UNAUTHORIZED');
  }
}

export class ForbiddenError extends HttpError {
  constructor(message = 'Forbidden') {
    super(403, message, 'FORBIDDEN');
  }
}

export class ConflictError extends HttpError {
  constructor(message = 'Conflict') {
    super(409, message, 'CONFLICT');
  }
}
```

Note: with `useDefineForClassFields` and parameter properties, ordering is fine on ES2022+ targets. If compiling to ES5, you would need `Object.setPrototypeOf(this, new.target.prototype)`.

### 9.2 Throwing from handlers

```ts
app.get('/users/:id', async (req, res) => {
  const user = await userService.find(req.params.id);
  if (!user) throw new NotFoundError('User'); // Express 5 forwards to error middleware
  res.json(user);
});
```

In Express 4, use `asyncHandler` or call `next(err)`.

### 9.3 Typed error middleware with narrowing

`catch` variables and middleware errors are `unknown`/`any`, so narrow them.

```ts
import type { ErrorRequestHandler } from 'express';
import { ZodError } from 'zod';
import { HttpError } from './errors.js';

interface ErrorBody {
  error: { code: string; message: string; details?: unknown; requestId?: string };
}

export const errorHandler: ErrorRequestHandler = (err: unknown, req, res: import('express').Response<ErrorBody>, next) => {
  if (res.headersSent) {
    next(err); // delegate to default handler if we already started responding
    return;
  }

  if (err instanceof ZodError) {
    res.status(400).json({
      error: { code: 'VALIDATION_ERROR', message: 'Invalid input', details: err.flatten(), requestId: req.requestId },
    });
    return;
  }

  if (err instanceof HttpError) {
    res.status(err.status).json({
      error: { code: err.code, message: err.message, details: err.details, requestId: req.requestId },
    });
    return;
  }

  // JSON body parse errors from express.json()
  if (isBodyParserError(err)) {
    res.status(400).json({ error: { code: 'INVALID_JSON', message: 'Malformed JSON body' } });
    return;
  }

  console.error('Unhandled error', { requestId: req.requestId, err });
  res.status(500).json({ error: { code: 'INTERNAL', message: 'Internal Server Error', requestId: req.requestId } });
};

function isBodyParserError(e: unknown): e is { type: string; status: number } {
  return typeof e === 'object' && e !== null && 'type' in e && (e as { type: unknown }).type === 'entity.parse.failed';
}
```

Example responses:

```
GET /users/999        -> 404 { "error": { "code": "NOT_FOUND", "message": "User not found" } }
POST /users {}        -> 400 { "error": { "code": "VALIDATION_ERROR", "message": "Invalid input", "details": {...} } }
POST /users (bad JSON)-> 400 { "error": { "code": "INVALID_JSON", "message": "Malformed JSON body" } }
```

### 9.4 `useUnknownInCatchVariables`

Under `strict`, `catch (e)` gives `e: unknown`. Narrow before use:

```ts
try {
  await risky();
} catch (e) {
  const message = e instanceof Error ? e.message : String(e);
  logger.error(message);
}
```

### 9.5 Result types as an alternative

For expected failures in services, returning a discriminated union avoids exceptions:

```ts
type Result<T, E = string> = { ok: true; value: T } | { ok: false; error: E };

async function findUser(id: string): Promise<Result<User, 'NOT_FOUND'>> {
  const u = await db.user.find(id);
  return u ? { ok: true, value: u } : { ok: false, error: 'NOT_FOUND' };
}

app.get('/users/:id', async (req, res) => {
  const r = await findUser(req.params.id);
  if (!r.ok) {
    res.status(404).json({ error: r.error });
    return;
  }
  res.json(r.value); // narrowed to User
});
```

### 9.6 404 handler and process-level errors

```ts
import type { RequestHandler } from 'express';

export const notFound: RequestHandler = (req, res) => {
  res.status(404).json({ error: { code: 'NOT_FOUND', message: `Cannot ${req.method} ${req.path}` } });
};

process.on('unhandledRejection', (reason: unknown) => {
  console.error('Unhandled rejection:', reason);
  process.exit(1);
});
```

---

## 10. Typed Routers, Services and Dependency Injection

### 10.1 Router per feature

```ts
// src/modules/users/users.routes.ts
import { Router } from 'express';
import { z } from 'zod';
import { authenticate } from '../../middleware/authenticate.js';
import { NotFoundError } from '../../errors.js';
import type { UserService } from './users.service.js';

const IdParams = z.object({ id: z.string().uuid() });
const CreateUser = z.object({ name: z.string().min(1), email: z.string().email() });

export function createUserRouter(service: UserService): Router {
  const router = Router();

  router.get('/', async (req, res) => {
    res.json(await service.list());
  });

  router.get('/:id', async (req, res) => {
    const { id } = IdParams.parse(req.params);
    const user = await service.get(id);
    if (!user) throw new NotFoundError('User');
    res.json(user);
  });

  router.post('/', authenticate, async (req, res) => {
    const input = CreateUser.parse(req.body);
    const user = await service.create(input);
    res.status(201).json(user);
  });

  return router;
}
```

### 10.2 Service layer with explicit types

```ts
// src/modules/users/users.service.ts
export interface User {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

export interface UserRepository {
  findAll(): Promise<User[]>;
  findById(id: string): Promise<User | null>;
  insert(data: { name: string; email: string }): Promise<User>;
}

export class UserService {
  constructor(private readonly repo: UserRepository) {}

  list(): Promise<User[]> {
    return this.repo.findAll();
  }

  get(id: string): Promise<User | null> {
    return this.repo.findById(id);
  }

  create(input: { name: string; email: string }): Promise<User> {
    return this.repo.insert(input);
  }
}
```

### 10.3 Wiring (composition root) and app factory

```ts
// src/app.ts
import express, { type Express } from 'express';
import { createUserRouter } from './modules/users/users.routes.js';
import { UserService } from './modules/users/users.service.js';
import { PgUserRepository } from './modules/users/users.repository.js';
import { errorHandler } from './middleware/errorHandler.js';
import { notFound } from './middleware/notFound.js';
import type { Pool } from 'pg';

export interface Deps {
  pool: Pool;
}

export function createApp({ pool }: Deps): Express {
  const app = express();
  app.use(express.json());

  const userService = new UserService(new PgUserRepository(pool));

  app.get('/healthz', (req, res) => { res.json({ status: 'ok' }); });
  app.use('/api/users', createUserRouter(userService));

  app.use(notFound);
  app.use(errorHandler);
  return app;
}
```

In tests, pass an in-memory `UserRepository` implementation; no DB or mocking library needed. This is why the `createApp` factory pattern pairs well with TypeScript interfaces.

### 10.4 Typing `app.locals` and settings

```ts
declare global {
  namespace Express {
    interface Locals {
      config: { appName: string };
    }
  }
}

app.locals.config = { appName: 'My API' };
```

---

## 11. Typed Environment Configuration

`process.env` values are `string | undefined`. Parse once, export a typed object.

```ts
// src/config.ts
import { z } from 'zod';

const EnvSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().positive().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  LOG_LEVEL: z.enum(['debug', 'info', 'warn', 'error']).default('info'),
});

export type Env = z.infer<typeof EnvSchema>;

const parsed = EnvSchema.safeParse(process.env);
if (!parsed.success) {
  console.error('Invalid environment variables:', parsed.error.flatten().fieldErrors);
  process.exit(1);
}

export const env: Readonly<Env> = Object.freeze(parsed.data);

// Usage elsewhere: env.PORT is `number`, env.NODE_ENV is a literal union
```

Optionally also type `process.env` globally so accidental direct reads are checked:

```ts
// src/types/env.d.ts
declare namespace NodeJS {
  interface ProcessEnv {
    NODE_ENV?: 'development' | 'test' | 'production';
    PORT?: string;
    DATABASE_URL?: string;
  }
}
```

Prefer the validated `env` object over `process.env` everywhere else.

---

## 12. Project Layout

### 12.1 Feature-based structure (scales well)

```
express-ts/
├── package.json
├── tsconfig.json
├── tsconfig.build.json
├── .env.example
├── Dockerfile
├── src/
│   ├── server.ts              # starts HTTP server, graceful shutdown
│   ├── app.ts                 # createApp(deps): builds Express app
│   ├── config.ts              # validated env
│   ├── errors.ts              # HttpError and subclasses
│   ├── db/
│   │   └── pool.ts
│   ├── middleware/
│   │   ├── authenticate.ts
│   │   ├── errorHandler.ts
│   │   ├── notFound.ts
│   │   ├── requestId.ts
│   │   └── validate.ts
│   ├── modules/
│   │   ├── users/
│   │   │   ├── users.routes.ts
│   │   │   ├── users.service.ts
│   │   │   ├── users.repository.ts
│   │   │   └── users.schemas.ts   # Zod schemas + inferred types
│   │   └── posts/
│   │       └── ...
│   ├── types/
│   │   └── express.d.ts       # Request augmentation
│   └── utils/
│       └── asyncHandler.ts
├── tests/
│   ├── users.test.ts
│   └── helpers/
└── dist/                      # compiled output (git-ignored)
```

### 12.2 Layer responsibilities

| Layer | Responsibility | Knows about HTTP? |
|---|---|---|
| Routes/controllers | Parse input, call service, shape response | Yes |
| Service | Business rules, orchestration | No |
| Repository | Database access | No |
| Schemas | Validation + types | No |
| Middleware | Cross-cutting concerns (auth, logging, errors) | Yes |

Services accept and return plain typed objects, never `Request`/`Response`. That keeps them testable and reusable (CLI, queue workers).

### 12.3 Separate `app.ts` from `server.ts`

```ts
// src/server.ts
import { createApp } from './app.js';
import { env } from './config.js';
import { pool } from './db/pool.js';

const app = createApp({ pool });

const server = app.listen(env.PORT, () => {
  console.log(`Server listening on :${env.PORT} (${env.NODE_ENV})`);
});

function shutdown(signal: NodeJS.Signals): void {
  console.log(`${signal} received, closing`);
  server.close(async () => {
    await pool.end();
    process.exit(0);
  });
  server.closeIdleConnections();
  setTimeout(() => process.exit(1), 25_000).unref();
}

process.on('SIGTERM', shutdown);
process.on('SIGINT', shutdown);
```

Tests import `createApp` and use Supertest without opening a port.

### 12.4 Shared types for the frontend

Export API types from a separate package or generate OpenAPI from Zod schemas (`zod-to-openapi`, `@asteasolutions/zod-to-openapi`) so frontend and backend never drift. Alternatively, `export type AppRouter` patterns with tRPC give end-to-end types.

---

## 13. Build and Run

### 13.1 Compile with tsc

```bash
npm run build          # tsc -p tsconfig.build.json
ls dist
# app.js  config.js  errors.js  server.js  modules/ middleware/ ...
npm start              # node dist/server.js
# Server listening on :3000 (production)
```

Type errors fail the build:

```
src/modules/users/users.routes.ts:14:31 - error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
Found 1 error.
```

Add `"prebuild": "rm -rf dist"` (or use `rimraf`) to avoid stale files.

### 13.2 Typecheck separately, fast

```bash
npx tsc --noEmit            # CI: fail on any type error
npx tsc --noEmit --watch    # dev: second terminal
```

### 13.3 Bundling with tsup or esbuild (optional)

```bash
npm i -D tsup
npx tsup src/server.ts --format esm --target node22 --clean --sourcemap
```

Bundling resolves path aliases, outputs a single file, and speeds up cold start. Keep dependencies external (default) so `node_modules` is still used in production.

### 13.4 Source maps for readable stack traces

Compile with `"sourceMap": true` and run:

```bash
node --enable-source-maps dist/server.js
```

Stack traces then show `.ts` file lines instead of compiled JS lines.

### 13.5 Dockerfile for TypeScript (multi-stage)

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY tsconfig*.json ./
COPY src ./src
RUN npm run build

FROM node:22-alpine AS prod-deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev

FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY --from=prod-deps --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --chown=node:node package.json ./
USER node
EXPOSE 3000
CMD ["node", "--enable-source-maps", "dist/server.js"]
```

The compiler (`typescript`) and `tsx` live in devDependencies and never reach the runtime image.

### 13.6 Do not run `tsx` or `ts-node` in production

They add startup cost and memory and widen the attack surface. Compile ahead of time and run plain JavaScript.

---

## 14. Testing and Linting

### 14.1 Vitest + Supertest

```bash
npm i -D vitest supertest @types/supertest
```

```ts
// tests/users.test.ts
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import { createApp } from '../src/app.js';
import { UserService, type User, type UserRepository } from '../src/modules/users/users.service.js';

class InMemoryRepo implements UserRepository {
  private users: User[] = [];
  async findAll() { return this.users; }
  async findById(id: string) { return this.users.find((u) => u.id === id) ?? null; }
  async insert(data: { name: string; email: string }) {
    const u: User = { id: crypto.randomUUID(), createdAt: new Date(), ...data };
    this.users.push(u);
    return u;
  }
}

describe('POST /api/users', () => {
  it('creates a user', async () => {
    const app = createApp({ userService: new UserService(new InMemoryRepo()) } as never);
    const res = await request(app).post('/api/users').send({ name: 'Ada', email: 'ada@example.com' });
    expect(res.status).toBe(201);
    expect(res.body).toMatchObject({ name: 'Ada', email: 'ada@example.com' });
  });

  it('rejects invalid input', async () => {
    const app = createApp({ userService: new UserService(new InMemoryRepo()) } as never);
    const res = await request(app).post('/api/users').send({ name: '' });
    expect(res.status).toBe(400);
  });
});
```

(Adjust `createApp` to accept the services you want to inject; the `as never` cast above only keeps the sample short.)

### 14.2 ESLint with typescript-eslint

```bash
npm i -D eslint typescript-eslint
```

```js
// eslint.config.mjs
import tseslint from 'typescript-eslint';

export default tseslint.config(
  ...tseslint.configs.recommendedTypeChecked,
  {
    languageOptions: { parserOptions: { projectService: true } },
    rules: {
      '@typescript-eslint/no-floating-promises': 'error',    // catches un-awaited async calls
      '@typescript-eslint/no-misused-promises': 'error',     // async handlers in wrong places
      '@typescript-eslint/consistent-type-imports': 'error',
    },
  }
);
```

`no-floating-promises` is especially valuable for Express 4 apps, where forgotten error handling in async handlers causes hung requests.

### 14.3 CI order

```bash
npm ci && npm run typecheck && npm run lint && npm test && npm run build
```

---

## 15. Common Pitfalls

| Pitfall | Explanation | Fix |
|---|---|---|
| `req.body` typed but unvalidated | Annotation is trust, not proof | Validate with Zod |
| `Not all code paths return a value` | `return res.json()` in some branches only | Use `res.json(...); return;` consistently |
| `Property 'user' does not exist on type 'Request'` | Missing augmentation | Add `declare global { namespace Express { interface Request {...} } }` and ensure the file is in `include` |
| Augmentation ignored | `.d.ts` not in `include`, or file lacks `export {}` | Fix tsconfig, add `export {}` |
| `Cannot find module './x'` after build | ESM needs `.js` extension in imports | Write `./x.js` |
| Mismatched `@types/express` major | Express 5 runtime with v4 types | Align versions |
| `any` leaking from `res.json` | `Response` default body is `any` | Use `Response<MyType>` for key endpoints |
| Async handler error not caught (Express 4) | No promise handling | `asyncHandler` or upgrade to Express 5 |
| Path aliases fail at runtime | `tsc` does not rewrite them | Relative imports, tsc-alias, or tsup |
| `req.query` assignment fails (Express 5) | Getter only | Store parsed data on `res.locals` |
| Enums with strip-types | Not erasable syntax | Use union literals or `as const` objects |
| Slow dev feedback with ts-node | Type-check on each start | Use `tsx`, run `tsc --noEmit` separately |

### 15.1 `as const` objects instead of enums

```ts
export const Roles = { User: 'user', Editor: 'editor', Admin: 'admin' } as const;
export type Role = (typeof Roles)[keyof typeof Roles]; // 'user' | 'editor' | 'admin'
```

### 15.2 `satisfies` for config objects

```ts
const routes = {
  users: '/api/users',
  posts: '/api/posts',
} satisfies Record<string, `/${string}`>;
// keeps literal types for routes.users while checking the shape
```

### 15.3 `import type`

```ts
import type { Request, Response } from 'express';   // erased in output
import express from 'express';                      // real runtime import
```

With `verbatimModuleSyntax`, importing a type without `type` is a compile error, which prevents accidental runtime imports.

---

## Quick Cheat Sheet

| Task | Snippet |
|---|---|
| Install | `npm i express zod` and `npm i -D typescript tsx @types/node @types/express` |
| Init config | `npx tsc --init` |
| Dev run | `tsx watch --env-file=.env src/server.ts` |
| Type-check only | `tsc --noEmit` |
| Build / run | `tsc -p tsconfig.build.json` then `node dist/server.js` |
| Typed handler | `(req: Request<Params, ResBody, ReqBody, Query>, res: Response<ResBody>) => {}` |
| Reusable handler type | `const h: RequestHandler = (req, res, next) => {}` |
| Error middleware | `const e: ErrorRequestHandler = (err, req, res, next) => {}` |
| Extend Request | `declare global { namespace Express { interface Request { user?: JwtPayload } } }` plus `export {}` |
| Zod type | `type T = z.infer<typeof Schema>` |
| Input type | `z.input<typeof Schema>` |
| Query coercion | `z.coerce.number()` |
| Custom error | `class NotFoundError extends HttpError {}` |
| Narrow unknown | `err instanceof HttpError` |
| ESM import path | `import x from './x.js'` |
| Type-only import | `import type { Request } from 'express'` |
| Source maps | `node --enable-source-maps dist/server.js` |
| Never in prod | `tsx`, `ts-node` |

Key reminders:

- Types are compile-time only; validate untrusted input with Zod and infer types from schemas.
- Keep `app.ts` (factory) separate from `server.ts` (listen) for testability.
- Keep `@types/express` major version aligned with Express.
- Build to `dist/` and run plain Node in production.

---

## Practice Questions

**1. Why isn't annotating `req.body` as `CreateUserBody` enough to make a route safe?**

<details>
<summary>Answer</summary>

Types are erased at runtime, so TypeScript only trusts the annotation; it does not check the incoming JSON. A client can send any shape. Use runtime validation (for example Zod `parse`/`safeParse`) and derive the type from the schema with `z.infer`.
</details>

**2. What are the five generic parameters of `Request` in order?**

<details>
<summary>Answer</summary>

`Request<Params, ResBody, ReqBody, ReqQuery, Locals>`: route params, response body type, request body type, query type, and `res.locals` type.
</details>

**3. How do you add a `user` property to `req` so that `req.user` type-checks everywhere?**

<details>
<summary>Answer</summary>

Declaration merging in a `.d.ts` (or any module) included by tsconfig: `declare global { namespace Express { interface Request { user?: JwtPayload } } }` followed by `export {}` so the file is treated as a module. The property is optional because not every request is authenticated; use an assertion function or an `AuthedRequest` type to get a non-optional version in protected routes.
</details>

**4. Difference between `tsx` and `ts-node`, and which can you use in production?**

<details>
<summary>Answer</summary>

`tsx` transpiles with esbuild and is very fast but does not type-check; `ts-node` type-checks by default and is slower. Neither should be used in production; compile with `tsc` (or a bundler) and run `node dist/server.js`.
</details>

**5. Why must imports end in `.js` in a `NodeNext` ESM project even though the source files are `.ts`?**

<details>
<summary>Answer</summary>

Node's ESM resolver requires full file extensions and TypeScript does not rewrite import specifiers. The emitted files are `.js`, so you write the output extension; TypeScript maps `./x.js` to `./x.ts` while type-checking.
</details>

**6. What is the difference between `z.infer` and `z.input`?**

<details>
<summary>Answer</summary>

`z.infer` (same as `z.output`) is the type after parsing, including defaults, coercions and transforms. `z.input` is the type accepted before parsing, in which fields with defaults are optional and coerced fields keep their raw type.
</details>

**7. How does Express 5 change async error handling compared with Express 4, and how does that affect typed handlers?**

<details>
<summary>Answer</summary>

Express 5 forwards rejected promises or thrown errors from async handlers to the error middleware automatically, so handlers can simply `throw new NotFoundError()`. Express 4 needs a wrapper like `asyncHandler` or `try/catch` with `next(err)`; without it the request hangs and the rejection goes unhandled.
</details>

**8. Why is separating `createApp()` from `server.ts` useful in TypeScript projects?**

<details>
<summary>Answer</summary>

The factory can be imported by tests (Supertest) without binding a port, and accepts typed dependencies (repositories, services) so test doubles can be injected. `server.ts` handles listening, signals and graceful shutdown.
</details>

**9. In an error middleware, why is `err` best treated as `unknown` and how do you handle it?**

<details>
<summary>Answer</summary>

Anything can be thrown (strings, objects, library errors), so the value has no guaranteed shape. Narrow it with `instanceof` checks (`ZodError`, `HttpError`) or type-guard functions, handle known cases with proper status codes, and fall back to a generic 500 for the rest.
</details>

**10. What goes wrong with path aliases such as `@/utils/x` when you build with `tsc` and run `node dist/server.js`, and what are the fixes?**

<details>
<summary>Answer</summary>

`tsc` type-checks aliases but leaves the import specifier unchanged in the emitted JavaScript, so Node cannot resolve `@/utils/x` at runtime. Fix by using relative imports, post-processing with `tsc-alias`, bundling with tsup/esbuild, or using Node's `package.json` `"imports"` map (`#` prefixed specifiers).
</details>
