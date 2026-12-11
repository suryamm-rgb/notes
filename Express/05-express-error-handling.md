# Express Error Handling

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Error Handling Matters](#1-why-error-handling-matters)
2. [Errors in Synchronous Code](#2-errors-in-synchronous-code)
3. [The Error-Handling Middleware Signature](#3-the-error-handling-middleware-signature)
4. [Errors in Asynchronous Code](#4-errors-in-asynchronous-code)
5. [Express 5 and Promise Handling](#5-express-5-and-promise-handling)
6. [The asyncHandler Wrapper for Express 4](#6-the-asynchandler-wrapper-for-express-4)
7. [HTTP Status Codes for Errors](#7-http-status-codes-for-errors)
8. [Custom Error Classes](#8-custom-error-classes)
9. [A Centralized Error Handler](#9-a-centralized-error-handler)
10. [Handling 404 Not Found](#10-handling-404-not-found)
11. [Production versus Development Behavior](#11-production-versus-development-behavior)
12. [Translating Library Errors](#12-translating-library-errors)
13. [Process-Level Errors and Graceful Shutdown](#13-process-level-errors-and-graceful-shutdown)
14. [Logging Errors](#14-logging-errors)
15. [Testing Error Paths](#15-testing-error-paths)
16. [Common Mistakes](#16-common-mistakes)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. Why Error Handling Matters

Every real application fails sometimes: a user sends bad JSON, a database goes down, a file is missing, a third party API times out. What matters is what your server does next.

Without a plan you get:

- Stack traces leaked to the browser (a security problem).
- Requests that hang forever because no response was sent.
- Crashed processes because of an uncaught exception.
- Inconsistent error formats that frontends cannot parse.

A good Express error strategy has four parts:

1. **Throw or forward** errors from route handlers and middleware.
2. **Classify** them (is it the client's fault, or ours?).
3. **Handle** them in one central place.
4. **Respond** with a consistent, safe JSON body and the correct status code.

What Express gives you for free: if you do nothing, Express has a built-in default error handler. It returns the stack trace in development and only the status text (like `Internal Server Error`) when `NODE_ENV=production`.

```js
import express from 'express';
const app = express();

app.get('/', (req, res) => {
  throw new Error('Boom');
});

app.listen(3000);
```

```bash
curl -i http://localhost:3000/
# HTTP/1.1 500 Internal Server Error
# Content-Type: text/html; charset=utf-8
#
# <pre>Error: Boom
#     at /app/index.js:5:9
#     at Layer.handle [as handle_request] ...</pre>
```

That is fine for a first test, but not for a production API. The rest of this note builds a proper system.

---

## 2. Errors in Synchronous Code

Synchronous code means code that runs to completion without waiting (no callbacks, no promises). If a synchronous route handler or middleware throws, Express catches it for you and passes it to the error-handling pipeline.

```js
app.get('/sync', (req, res) => {
  throw new Error('Something went wrong synchronously');
});

app.get('/parse', (req, res) => {
  const data = JSON.parse('{ not valid json');   // throws SyntaxError
  res.json(data);
});
```

```bash
curl -i http://localhost:3000/parse
# HTTP/1.1 500 Internal Server Error
# ... SyntaxError: Expected property name or '}' in JSON at position 2
```

You do not need `try/catch` here. Express wraps each handler call in its own `try/catch` and calls `next(err)` on your behalf.

### Using try/catch deliberately

Sometimes you want to handle an error locally and continue:

```js
app.get('/config', (req, res) => {
  let config;
  try {
    config = JSON.parse(process.env.APP_CONFIG ?? '{}');
  } catch {
    config = {};   // fall back to defaults, no error response needed
  }
  res.json(config);
});
```

### Calling next(err) manually

You can pass an error to Express yourself. Any non-falsy argument passed to `next()` (except the special string `'route'` or `'router'`) is treated as an error.

```js
app.get('/users/:id', (req, res, next) => {
  const id = Number(req.params.id);
  if (Number.isNaN(id)) {
    const err = new Error('id must be a number');
    err.status = 400;
    return next(err);        // skip all normal middleware, jump to error handlers
  }
  res.json({ id });
});
```

Note the `return`. Without it, the code after `next(err)` still runs and you may try to send a second response ("Cannot set headers after they are sent").

How skipping works: Express keeps a stack of layers. When `next(err)` is called, it walks forward and ignores every normal layer (those with 0 to 3 parameters), running only layers with exactly 4 parameters.

---

## 3. The Error-Handling Middleware Signature

An error handler is a middleware function with **four** parameters, in this exact order:

```js
function errorHandler(err, req, res, next) {
  // ...
}
```

Express decides it is an error handler purely by checking `fn.length === 4`. That means:

- You **must** declare all four parameters even if you do not use `next`.
- Do not use default values or rest parameters in the signature; they change `fn.length`.
- Do not strip the unused `next` to satisfy a linter without a disable comment.

```js
// WRONG: only 3 params, Express treats it as normal middleware, never called on errors
app.use((err, req, res) => {
  res.status(500).json({ error: err.message });
});

// RIGHT
app.use((err, req, res, next) => {
  res.status(500).json({ error: err.message });
});
```

If you use ESLint:

```js
// eslint-disable-next-line no-unused-vars
app.use((err, req, res, next) => { ... });
```

### Order matters

Error handlers must be registered **after** all routes and other middleware. Express runs layers in registration order.

```js
app.use(express.json());
app.use('/api', apiRouter);

app.use(notFoundHandler);   // 404
app.use(errorHandler);      // errors last
```

### Multiple error handlers

You can chain them. Each can handle the error or pass it along by calling `next(err)`.

```js
app.use(logErrors);
app.use(clientErrorHandler);
app.use(finalErrorHandler);

function logErrors(err, req, res, next) {
  console.error(err.stack);
  next(err);                 // forward to the next error handler
}

function clientErrorHandler(err, req, res, next) {
  if (req.xhr) {
    return res.status(500).json({ error: 'Something failed' });
  }
  next(err);
}

function finalErrorHandler(err, req, res, next) {
  res.status(500).send('Server error');
}
```

### Headers already sent

If a response has started streaming and then an error occurs, you cannot send a new status code. You must delegate to the default Express handler, which closes the connection.

```js
app.use((err, req, res, next) => {
  if (res.headersSent) {
    return next(err);        // let Express close the socket
  }
  res.status(500).json({ error: 'Internal Server Error' });
});
```

This `res.headersSent` check is a standard guard that belongs in every final handler.

---

## 4. Errors in Asynchronous Code

This is where beginners get burned. In **Express 4**, errors thrown inside asynchronous callbacks or rejected promises are **not** caught automatically.

### Callbacks

```js
import fs from 'node:fs';

app.get('/file', (req, res) => {
  fs.readFile('/nope.txt', 'utf8', (err, data) => {
    if (err) throw err;      // BAD: thrown in a callback, outside Express's try/catch
    res.send(data);          //      crashes the process
  });
});
```

Fix: pass the error to `next`.

```js
app.get('/file', (req, res, next) => {
  fs.readFile('/nope.txt', 'utf8', (err, data) => {
    if (err) return next(err);   // GOOD
    res.send(data);
  });
});
```

### Promises with .then

```js
app.get('/users', (req, res, next) => {
  db.query('SELECT * FROM users')
    .then(rows => res.json(rows))
    .catch(next);                 // shorthand for .catch(err => next(err))
});
```

### async/await in Express 4

```js
// Express 4: this hangs the request and logs an unhandledRejection!
app.get('/users', async (req, res) => {
  const rows = await db.query('SELECT * FROM users');  // rejects
  res.json(rows);
});
```

The async function returns a rejected promise. Express 4 ignores the return value, so nothing calls `next(err)`. The client waits until timeout.

Fix with try/catch:

```js
app.get('/users', async (req, res, next) => {
  try {
    const rows = await db.query('SELECT * FROM users');
    res.json(rows);
  } catch (err) {
    next(err);
  }
});
```

This works but repeats in every handler, which is why wrappers (section 6) and Express 5 (section 5) exist.

### Errors in timers and event emitters

`setTimeout`, `setImmediate`, streams and event emitters also escape Express's catch.

```js
app.get('/later', (req, res, next) => {
  setTimeout(() => {
    try {
      riskyWork();
      res.send('done');
    } catch (err) {
      next(err);
    }
  }, 100);
});
```

For streams, listen to the `error` event:

```js
app.get('/download', (req, res, next) => {
  const stream = fs.createReadStream('/missing.zip');
  stream.on('error', next);
  stream.pipe(res);
});
```

---

## 5. Express 5 and Promise Handling

Express 5 (stable since late 2024, the `latest` npm tag) natively supports promises in route handlers and middleware. If a handler returns a promise (which every `async` function does) and that promise rejects, Express calls `next(err)` for you.

```bash
npm install express@5
```

```js
import express from 'express';
const app = express();

app.get('/users/:id', async (req, res) => {
  const user = await db.users.findById(req.params.id);  // if this rejects...
  if (!user) throw new NotFoundError('User not found'); // ...or this throws
  res.json(user);                                       // Express catches both
});

app.use((err, req, res, next) => {
  res.status(err.status ?? 500).json({ error: err.message });
});
```

No try/catch, no wrapper. This applies to:

- Route handlers (`app.get`, `router.post`, etc.)
- Regular middleware (`app.use(async (req, res, next) => ...)`)
- Error-handling middleware that return rejecting promises

### What Express 5 does not catch

- Errors thrown inside callbacks (`fs.readFile(cb)`), timers, or event handlers. Those are still outside the promise chain.
- Promises you create but do not `return` or `await` (floating promises).

```js
app.get('/floating', async (req, res) => {
  doSomethingAsync();        // not awaited: its rejection is NOT tied to this request
  res.send('ok');
});
```

Lint rule to prevent this: `@typescript-eslint/no-floating-promises` or `no-floating-promise`.

### Other Express 5 changes affecting errors

- `res.status()` now only accepts integers from 100 to 999; passing something else throws.
- `req.body` is `undefined` (not `{}`) when no body parser matched, so guard for that.
- Path syntax changed (`/*` becomes `/*splat`), so a bad route pattern throws at startup with a `path-to-regexp` error, not at request time.
- `app.router` and several deprecated methods were removed.

### Express 4 versus 5 at a glance

| Situation                          | Express 4                      | Express 5                |
| ---------------------------------- | ------------------------------ | ------------------------ |
| `throw` in sync handler            | Caught                         | Caught                   |
| `throw` in async handler           | Not caught (hang/crash)        | Caught, goes to handler  |
| Rejected promise returned          | Ignored                        | Passed to `next(err)`    |
| Need `asyncHandler` wrapper        | Yes                            | No                       |

Example showing a 5 failure end to end:

```bash
curl -i http://localhost:3000/users/999
# HTTP/1.1 500 Internal Server Error
# {"error":"User not found"}   <- if you used a plain Error; use a custom class for a 404 (section 8)
```

---

## 6. The asyncHandler Wrapper for Express 4

If you must stay on Express 4, write a tiny higher-order function that turns a rejected promise into a `next(err)` call.

```js
// utils/asyncHandler.js
export const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);
```

How it works step by step:

1. `asyncHandler(fn)` returns a new function with the standard `(req, res, next)` signature.
2. That function calls your handler `fn`.
3. `Promise.resolve(...)` makes sure the result is a promise even if `fn` is sync or throws synchronously inside an async function.
4. `.catch(next)` forwards any rejection to Express.

Usage:

```js
import { asyncHandler } from './utils/asyncHandler.js';

app.get('/users', asyncHandler(async (req, res) => {
  const rows = await db.query('SELECT * FROM users');
  res.json(rows);
}));
```

### Handling a sync throw inside the wrapper

If `fn` is a regular (non-async) function that throws synchronously, `Promise.resolve(fn(...))` never runs because the throw happens first. Express's own try/catch still catches it, so it is fine. To be bulletproof:

```js
export const asyncHandler = (fn) => (req, res, next) => {
  try {
    const result = fn(req, res, next);
    if (result && typeof result.catch === 'function') result.catch(next);
  } catch (err) {
    next(err);
  }
};
```

### Wrapping a whole router automatically

Instead of wrapping every handler, you can patch with `express-async-errors` (Express 4 only) or the more explicit `express-async-handler` package:

```bash
npm install express-async-handler
```

```js
import asyncHandler from 'express-async-handler';

router.get('/', asyncHandler(async (req, res) => {
  res.json(await service.list());
}));
```

`express-async-errors` monkey-patches Express's Layer to catch promises globally. It is convenient but magical, and unnecessary on Express 5.

### TypeScript version

```ts
import type { Request, Response, NextFunction, RequestHandler } from 'express';

export const asyncHandler =
  <P = any, ResBody = any, ReqBody = any, ReqQuery = any>(
    fn: (
      req: Request<P, ResBody, ReqBody, ReqQuery>,
      res: Response<ResBody>,
      next: NextFunction
    ) => Promise<unknown>
  ): RequestHandler<P, ResBody, ReqBody, ReqQuery> =>
  (req, res, next) => {
    fn(req, res, next).catch(next);
  };
```

---

## 7. HTTP Status Codes for Errors

The status code tells clients (and caches, proxies, monitoring tools) who is at fault.

- **4xx**: the client made a mistake; retrying the same request will not help.
- **5xx**: the server failed; retrying later might work.

| Code | Name                   | When to use                                                       |
| ---- | ---------------------- | ----------------------------------------------------------------- |
| 400  | Bad Request            | Malformed syntax, invalid JSON, failed validation (simple cases)  |
| 401  | Unauthorized           | Missing or invalid credentials (really means "unauthenticated")   |
| 403  | Forbidden              | Authenticated, but not allowed                                    |
| 404  | Not Found              | Resource or route does not exist                                  |
| 405  | Method Not Allowed     | Route exists but not for this HTTP method                         |
| 409  | Conflict               | Duplicate resource, version conflict                              |
| 410  | Gone                   | Resource was permanently removed                                  |
| 413  | Payload Too Large      | Body exceeds limit                                                |
| 415  | Unsupported Media Type | Wrong `Content-Type`                                              |
| 422  | Unprocessable Content  | Syntax OK but semantically invalid (common for validation)        |
| 429  | Too Many Requests      | Rate limit hit (send `Retry-After`)                               |
| 500  | Internal Server Error  | Unexpected bug                                                    |
| 502  | Bad Gateway            | Upstream service returned garbage                                 |
| 503  | Service Unavailable    | Overloaded or shutting down                                       |
| 504  | Gateway Timeout        | Upstream did not respond in time                                  |

Rules of thumb:

- Never return 200 with `{ "error": ... }` in the body. Use a real status.
- Prefer 401 vs 403 correctly: 401 = "who are you?", 403 = "I know you, but no".
- Use 404 instead of 403 when you do not want to reveal that a resource exists.
- Default unknown errors to 500 and hide the details.

### Errors Express and its middleware set themselves

Some built-in middleware attach `err.status` / `err.statusCode`:

```js
app.use(express.json({ limit: '1kb' }));
```

```bash
curl -i -X POST http://localhost:3000/echo \
  -H 'Content-Type: application/json' -d '{bad json'
# HTTP/1.1 400 Bad Request   (err.type === 'entity.parse.failed')

curl -i -X POST http://localhost:3000/echo \
  -H 'Content-Type: application/json' -d "$(python3 -c 'print("{\"a\":\""+"x"*5000+"\"}")')"
# HTTP/1.1 413 Payload Too Large   (err.type === 'entity.too.large')
```

Your central handler should respect `err.status` / `err.statusCode` from such libraries (see section 9).

---

## 8. Custom Error Classes

Plain `Error` objects carry only a message. A custom hierarchy lets you attach a status code, a machine-readable code, and extra details, and lets the central handler distinguish expected failures from bugs.

### The base class

```js
// errors/AppError.js
export class AppError extends Error {
  constructor(message, { status = 500, code = 'INTERNAL_ERROR', details, cause } = {}) {
    super(message, { cause });          // `cause` support is built into modern Error
    this.name = this.constructor.name;
    this.status = status;
    this.code = code;
    this.details = details;
    this.isOperational = true;          // expected error, safe to show message to client
    Error.captureStackTrace?.(this, this.constructor);
  }
}
```

Key ideas:

- `this.name = this.constructor.name` makes logs readable (`NotFoundError` instead of `Error`).
- `isOperational` distinguishes **operational errors** (bad input, missing record, upstream down: predictable) from **programmer errors** (undefined is not a function: bugs). Operational errors get their message shown to the client; bugs get a generic message.
- `Error.captureStackTrace` excludes the constructor frame from the stack.

### Specific subclasses

```js
// errors/index.js
import { AppError } from './AppError.js';

export class BadRequestError extends AppError {
  constructor(message = 'Bad request', details) {
    super(message, { status: 400, code: 'BAD_REQUEST', details });
  }
}

export class UnauthorizedError extends AppError {
  constructor(message = 'Authentication required') {
    super(message, { status: 401, code: 'UNAUTHORIZED' });
  }
}

export class ForbiddenError extends AppError {
  constructor(message = 'You do not have permission') {
    super(message, { status: 403, code: 'FORBIDDEN' });
  }
}

export class NotFoundError extends AppError {
  constructor(resource = 'Resource') {
    super(`${resource} not found`, { status: 404, code: 'NOT_FOUND' });
  }
}

export class ConflictError extends AppError {
  constructor(message = 'Conflict', details) {
    super(message, { status: 409, code: 'CONFLICT', details });
  }
}

export class ValidationError extends AppError {
  constructor(details, message = 'Validation failed') {
    super(message, { status: 422, code: 'VALIDATION_ERROR', details });
  }
}

export class TooManyRequestsError extends AppError {
  constructor(retryAfterSeconds = 60) {
    super('Too many requests', { status: 429, code: 'RATE_LIMITED', details: { retryAfterSeconds } });
  }
}
```

### Using them

```js
import { NotFoundError, ConflictError } from './errors/index.js';

app.get('/users/:id', async (req, res) => {          // Express 5; wrap with asyncHandler on 4
  const user = await userService.findById(req.params.id);
  if (!user) throw new NotFoundError('User');
  res.json(user);
});

app.post('/users', async (req, res) => {
  const existing = await userService.findByEmail(req.body.email);
  if (existing) throw new ConflictError('Email already registered', { field: 'email' });
  res.status(201).json(await userService.create(req.body));
});
```

### Why classes beat ad-hoc properties

- `err instanceof NotFoundError` lets code react to specific cases.
- Throw sites stay short and intention-revealing.
- Status codes live in one place, not scattered across controllers.
- Services (which should not know about HTTP) can still throw domain errors that map to HTTP in the handler.

### Keeping services HTTP-agnostic

For purist architectures, services throw domain errors without status codes and the handler maps them:

```js
class DomainError extends Error {}
class UserNotFound extends DomainError {}
class EmailTaken extends DomainError {}

const statusMap = new Map([
  [UserNotFound, 404],
  [EmailTaken, 409],
]);

function statusFor(err) {
  for (const [Cls, status] of statusMap) if (err instanceof Cls) return status;
  return 500;
}
```

Either style works; the subclass-with-status approach is simpler and common.

---

## 9. A Centralized Error Handler

One handler at the end of the stack formats every error. Controllers never build error responses themselves.

```js
// middleware/errorHandler.js
import { AppError } from '../errors/AppError.js';

export function errorHandler(err, req, res, next) {
  // 1. Delegate if the response is already in progress
  if (res.headersSent) return next(err);

  // 2. Normalize the error
  const normalized = normalizeError(err);

  // 3. Log (full detail, server side only)
  logError(err, req, normalized);

  // 4. Respond (safe, consistent shape)
  const isProd = process.env.NODE_ENV === 'production';

  res.status(normalized.status).json({
    error: {
      code: normalized.code,
      message: normalized.expose ? normalized.message : 'Internal Server Error',
      ...(normalized.details && { details: normalized.details }),
      requestId: req.id,
      ...(!isProd && { stack: err.stack }),
    },
  });
}

function normalizeError(err) {
  if (err instanceof AppError) {
    return { status: err.status, code: err.code, message: err.message,
             details: err.details, expose: true };
  }

  // Errors from body-parser and other http-errors based libraries
  const status = err.status ?? err.statusCode;
  if (Number.isInteger(status) && status >= 400 && status < 500) {
    return { status, code: err.type?.toUpperCase().replace(/\./g, '_') ?? 'CLIENT_ERROR',
             message: err.message, expose: true };
  }

  // Everything else is an unexpected bug
  return { status: 500, code: 'INTERNAL_ERROR', message: err.message, expose: false };
}

function logError(err, req, normalized) {
  const entry = {
    level: normalized.status >= 500 ? 'error' : 'warn',
    requestId: req.id,
    method: req.method,
    url: req.originalUrl,
    status: normalized.status,
    code: normalized.code,
    message: err.message,
    stack: normalized.status >= 500 ? err.stack : undefined,
  };
  console[entry.level === 'error' ? 'error' : 'warn'](JSON.stringify(entry));
}
```

Design notes:

- 4xx errors are logged at `warn` without stacks (they are client issues and noisy). 5xx go to `error` with stack.
- `expose` controls whether the original message may be shown. Bugs never leak messages like `Cannot read properties of undefined`.
- A request id (from middleware such as `crypto.randomUUID()`) ties client reports to log lines.

### Request id middleware

```js
import { randomUUID } from 'node:crypto';

app.use((req, res, next) => {
  req.id = req.get('x-request-id') ?? randomUUID();
  res.set('X-Request-Id', req.id);
  next();
});
```

### Wiring it all together

```js
// app.js
import express from 'express';
import { errorHandler } from './middleware/errorHandler.js';
import { notFound } from './middleware/notFound.js';
import usersRouter from './routes/users.js';

export const app = express();

app.use(requestId);
app.use(express.json({ limit: '100kb' }));

app.use('/api/users', usersRouter);

app.use(notFound);        // any request that got here has no route
app.use(errorHandler);    // must be last
```

### Sample responses

```bash
curl -i http://localhost:3000/api/users/42
# HTTP/1.1 404 Not Found
# X-Request-Id: 7f1b0b4e-0f64-4c9d-9c53-0a3d8f5a2d11
# Content-Type: application/json; charset=utf-8
#
# {"error":{"code":"NOT_FOUND","message":"User not found","requestId":"7f1b0b4e-0f64-4c9d-9c53-0a3d8f5a2d11","stack":"NotFoundError: User not found\n    at ..."}}
# (stack present only when NODE_ENV is not production)

curl -i -X POST http://localhost:3000/api/users \
  -H 'Content-Type: application/json' -d '{"email":"a@b.com"}'
# HTTP/1.1 409 Conflict
# {"error":{"code":"CONFLICT","message":"Email already registered","details":{"field":"email"},"requestId":"..."}}

curl -i -X POST http://localhost:3000/api/users \
  -H 'Content-Type: application/json' -d '{oops'
# HTTP/1.1 400 Bad Request
# {"error":{"code":"ENTITY_PARSE_FAILED","message":"Expected property name or '}' in JSON at position 1 ...","requestId":"..."}}
```

### Consistent error body (recommended)

Pick one shape and keep it everywhere:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [{ "field": "email", "message": "Invalid email" }],
    "requestId": "7f1b0b4e-..."
  }
}
```

Alternatively follow RFC 9457 "Problem Details" with `Content-Type: application/problem+json`:

```js
res.status(status).type('application/problem+json').json({
  type: 'https://api.example.com/problems/not-found',
  title: 'Not Found',
  status,
  detail: message,
  instance: req.originalUrl,
});
```

---

## 10. Handling 404 Not Found

A 404 is not an error in Express's eyes: it simply means no middleware or route responded. Express has a default 404 handler that says `Cannot GET /path`. Replace it with a catch-all placed after all routes but before the error handler.

```js
// middleware/notFound.js
import { NotFoundError } from '../errors/index.js';

export function notFound(req, res, next) {
  next(new NotFoundError(`Route ${req.method} ${req.originalUrl}`));
}
```

Because it forwards to `next(err)`, the central handler formats the response.

```bash
curl -i http://localhost:3000/nothing-here
# HTTP/1.1 404 Not Found
# {"error":{"code":"NOT_FOUND","message":"Route GET /nothing-here not found","requestId":"..."}}
```

### Express 5 wildcard syntax

In Express 5, an unnamed wildcard must have a name:

```js
// Express 4
app.all('*', notFound);

// Express 5
app.all('/*splat', notFound);
```

Using `app.use(notFound)` with no path works in both versions and is the simplest.

### 404 versus empty resource

Distinguish these:

- `GET /users/42` where user 42 does not exist: 404.
- `GET /users?role=admin` returning no matches: **200 with `[]`**, not 404.

### Separate 404 for API and pages

If one server serves both HTML and JSON:

```js
app.use('/api', (req, res, next) => next(new NotFoundError('API route')));

app.use((req, res) => {
  res.status(404).render('404', { url: req.originalUrl });   // HTML page for browsers
});
```

### 405 Method Not Allowed

When a path exists but the method does not:

```js
router.route('/users/:id')
  .get(getUser)
  .put(updateUser)
  .all((req, res) => {
    res.set('Allow', 'GET, PUT').status(405).json({
      error: { code: 'METHOD_NOT_ALLOWED', message: `${req.method} not allowed` },
    });
  });
```

---

## 11. Production versus Development Behavior

Environment differences are about **what you reveal**, not about whether you handle errors.

| Aspect                | Development                        | Production                                   |
| --------------------- | ---------------------------------- | -------------------------------------------- |
| Stack trace in body   | Yes, helps debugging               | Never                                        |
| 5xx message           | Real message                       | Generic "Internal Server Error"              |
| 4xx message           | Real message                       | Real message (it is meant for the client)    |
| Logging               | Pretty console                     | Structured JSON to a log service             |
| Error tracking        | Optional                           | Sentry / Datadog / OpenTelemetry             |
| `NODE_ENV`            | `development`                      | `production`                                 |

Setting `NODE_ENV=production` also makes Express itself faster (view caching, less verbose errors).

```bash
NODE_ENV=production node server.js
```

```js
const isProd = process.env.NODE_ENV === 'production';

app.use((err, req, res, next) => {
  const status = err.status ?? 500;
  res.status(status).json({
    message: status >= 500 && isProd ? 'Internal Server Error' : err.message,
    ...(isProd ? {} : { stack: err.stack }),
  });
});
```

### Why hiding matters

A leaked stack trace reveals file paths, library versions, SQL fragments or secrets in messages. Attackers use that to plan exploits. Also disable the framework banner:

```js
app.disable('x-powered-by');    // or use helmet()
```

### Dev-only extras

```js
if (!isProd) {
  app.get('/debug/crash', () => { throw new Error('Deliberate crash'); });
}
```

### Typical outputs

```bash
# development
curl -s localhost:3000/api/crash
# {"error":{"code":"INTERNAL_ERROR","message":"Cannot read properties of undefined (reading 'id')","stack":"TypeError: Cannot read ..."}}

# production
curl -s localhost:3000/api/crash
# {"error":{"code":"INTERNAL_ERROR","message":"Internal Server Error","requestId":"b3e9..."}}
```

---

## 12. Translating Library Errors

Databases and validation libraries throw their own errors. Convert known ones into your `AppError` types inside the central handler or in the service layer so clients get 4xx instead of a generic 500.

### Mongoose

```js
function translateMongoose(err) {
  if (err.name === 'ValidationError') {
    const details = Object.values(err.errors).map(e => ({ field: e.path, message: e.message }));
    return new ValidationError(details);
  }
  if (err.name === 'CastError') {
    return new BadRequestError(`Invalid ${err.path}: ${err.value}`);
  }
  if (err.code === 11000) {                       // duplicate key
    const field = Object.keys(err.keyValue)[0];
    return new ConflictError(`${field} already exists`, { field });
  }
  return err;
}
```

### Postgres (pg)

```js
function translatePg(err) {
  switch (err.code) {
    case '23505': return new ConflictError('Duplicate value', { constraint: err.constraint });
    case '23503': return new BadRequestError('Referenced record does not exist');
    case '23502': return new BadRequestError(`Missing required field: ${err.column}`);
    case '22P02': return new BadRequestError('Invalid input syntax');
    default: return err;
  }
}
```

### JWT (jsonwebtoken)

```js
function translateJwt(err) {
  if (err.name === 'TokenExpiredError') return new UnauthorizedError('Token expired');
  if (err.name === 'JsonWebTokenError') return new UnauthorizedError('Invalid token');
  return err;
}
```

### Plugging translators into the handler

```js
const translators = [translateMongoose, translatePg, translateJwt];

function toAppError(err) {
  if (err instanceof AppError) return err;
  for (const t of translators) {
    const out = t(err);
    if (out !== err) return out;
  }
  return err;
}

export function errorHandler(rawErr, req, res, next) {
  if (res.headersSent) return next(rawErr);
  const err = toAppError(rawErr);
  // ... continue as in section 9
}
```

### Multer file upload errors

```js
import multer from 'multer';

if (err instanceof multer.MulterError) {
  return res.status(400).json({ error: { code: err.code, message: err.message } });
}
```

---

## 13. Process-Level Errors and Graceful Shutdown

Express handlers cover request-time errors. Errors that happen outside a request (startup, background jobs, forgotten promises) hit Node's process-level events.

```js
process.on('unhandledRejection', (reason) => {
  console.error('Unhandled rejection:', reason);
  // Node 15+ would crash by default; make shutdown graceful
  shutdown(1);
});

process.on('uncaughtException', (err) => {
  console.error('Uncaught exception:', err);
  shutdown(1);          // state may be corrupt: do not keep running
});
```

### Why exit instead of continuing

After an `uncaughtException` your process may be in an unknown state (half-written data, leaked locks). The widely accepted advice is: log, finish what you can, then exit and let a supervisor (systemd, Docker, Kubernetes, PM2) restart it.

### Graceful shutdown

```js
const server = app.listen(3000);

let shuttingDown = false;
function shutdown(code = 0) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log('Shutting down...');

  server.close(async () => {                // stop accepting new connections
    try {
      await db.close();                     // release resources
    } finally {
      process.exit(code);
    }
  });

  setTimeout(() => process.exit(code || 1), 10_000).unref();   // hard deadline
}

process.on('SIGTERM', () => shutdown(0));   // sent by Docker/Kubernetes
process.on('SIGINT', () => shutdown(0));    // Ctrl+C
```

Node 22 note: `server.closeIdleConnections()` and `server.closeAllConnections()` help drain keep-alive sockets faster.

### Reject requests while shutting down

```js
app.use((req, res, next) => {
  if (shuttingDown) {
    res.set('Connection', 'close');
    return res.status(503).json({ error: { code: 'SHUTTING_DOWN', message: 'Server is restarting' } });
  }
  next();
});
```

---

## 14. Logging Errors

Handling an error and recording it are separate jobs. Your handler should do both.

Guidelines:

- Log on the **server**, respond briefly to the **client**.
- Include: request id, method, URL, user id (if any), status, error code, stack for 5xx.
- Never log passwords, tokens, or full request bodies containing secrets. Redact.
- Log once. Avoid logging in both the service and the handler for the same error.
- Use structured (JSON) logs so tools can query them.

### With pino

```bash
npm install pino pino-http
```

```js
import pino from 'pino';
import pinoHttp from 'pino-http';

const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: ['req.headers.authorization', 'req.headers.cookie'],
});

app.use(pinoHttp({ logger }));

export function errorHandler(err, req, res, next) {
  if (res.headersSent) return next(err);
  const status = err.status ?? 500;
  req.log[status >= 500 ? 'error' : 'warn']({ err }, err.message);
  res.status(status).json({ error: { message: status >= 500 ? 'Internal Server Error' : err.message } });
}
```

### Reporting to an error tracker (Sentry example)

```js
import * as Sentry from '@sentry/node';

Sentry.init({ dsn: process.env.SENTRY_DSN });

// ... routes ...

Sentry.setupExpressErrorHandler(app);   // before your own error handler
app.use(errorHandler);
```

Report only 5xx (and unexpected) errors; do not spam the tracker with 404s and validation failures.

---

## 15. Testing Error Paths

Error behavior should be covered by tests, just like happy paths. Export `app` separately from `listen` (see the router and project-structure note) and use Node's built-in test runner with `supertest`.

```bash
npm install -D supertest
```

```js
// tests/errors.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import request from 'supertest';
import { app } from '../src/app.js';

test('unknown route returns JSON 404', async () => {
  const res = await request(app).get('/nope');
  assert.equal(res.status, 404);
  assert.equal(res.body.error.code, 'NOT_FOUND');
});

test('malformed JSON returns 400', async () => {
  const res = await request(app)
    .post('/api/users')
    .set('Content-Type', 'application/json')
    .send('{bad');
  assert.equal(res.status, 400);
});

test('unexpected error hides details in production', async () => {
  process.env.NODE_ENV = 'production';
  const res = await request(app).get('/api/crash');
  assert.equal(res.status, 500);
  assert.equal(res.body.error.message, 'Internal Server Error');
  assert.equal(res.body.error.stack, undefined);
});
```

```bash
node --test
# ✔ unknown route returns JSON 404 (12ms)
# ✔ malformed JSON returns 400 (5ms)
# ✔ unexpected error hides details in production (4ms)
# ℹ tests 3
# ℹ pass 3
```

Test-only throwing routes can be mounted conditionally when `NODE_ENV === 'test'`.

---

## 16. Common Mistakes

1. **Three-parameter error handler.** Express will not treat it as an error handler. Always four parameters.
2. **Registering the handler before routes.** It will never see their errors.
3. **Forgetting `return` before `next(err)` or `res.send`.** Leads to "Cannot set headers after they are sent to the client" (`ERR_HTTP_HEADERS_SENT`).
4. **Async handlers on Express 4 without a wrapper.** Requests hang and the process logs unhandled rejections.
5. **Throwing inside callbacks or timers.** Use `next(err)` or promisify the API.
6. **Returning 200 for errors.** Breaks clients, caches, and monitoring.
7. **Leaking stacks or SQL messages in production.**
8. **Using 500 for everything.** Client mistakes deserve 4xx.
9. **Swallowing errors with empty `catch {}`.** At least log.
10. **Sending a response in the error handler after headers were sent.** Check `res.headersSent`.
11. **Catching an error and then not responding.** The request hangs; always respond or call `next`.
12. **Not handling `unhandledRejection`/`uncaughtException`.** Silent failures or zombie processes.
13. **Treating 404 for an empty list.** Return `200 []`.
14. **Inconsistent shapes.** Some endpoints return `{message}`, others `{error}`, others plain text.

### Debugging checklist when a request hangs

- Is the handler `async` on Express 4 with no try/catch or wrapper?
- Did a branch forget to call `res.send` / `next`?
- Is a floating promise rejecting somewhere?
- Is a middleware waiting on an event that never fires (stream error)?

---

## Quick Cheat Sheet

```js
// Error handler: 4 params, registered LAST
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  res.status(err.status ?? 500).json({ error: { message: err.message } });
});

// Forward an error
next(new Error('boom'));         // callbacks, middleware, Express 4 async catch

// Express 5: async just works
app.get('/x', async (req, res) => { throw new NotFoundError('X'); });

// Express 4 wrapper
const asyncHandler = fn => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

// 404 catch-all (after routes, before error handler)
app.use((req, res, next) => next(new NotFoundError('Route')));

// Custom error
class AppError extends Error {
  constructor(msg, status = 500, code = 'INTERNAL') { super(msg); this.status = status; this.code = code; }
}
```

| Topic                    | Remember                                                       |
| ------------------------ | -------------------------------------------------------------- |
| Handler signature        | `(err, req, res, next)`: Express checks `fn.length === 4`      |
| Sync throw               | Caught automatically                                           |
| Async throw (Express 4)  | Not caught: use try/catch, `.catch(next)` or `asyncHandler`    |
| Async throw (Express 5)  | Rejected promises forwarded automatically                      |
| Callbacks/timers         | Use `next(err)`; throws there are not caught                   |
| 4xx vs 5xx               | Client fault vs server fault                                   |
| Production               | No stacks, generic 5xx messages, structured logs               |
| `res.headersSent`        | If true, call `next(err)` to let Express close the connection  |
| Process errors           | Log, shutdown gracefully, let supervisor restart               |
| Error order              | Routes, then 404, then error handler                           |

---

## Practice Questions

**1. How does Express know a middleware function is an error handler?**

<details>
<summary>Answer</summary>

By its arity: the function must declare exactly four parameters `(err, req, res, next)`. Express checks `fn.length === 4`. A three-parameter function is treated as ordinary middleware and will be skipped when an error occurs.
</details>

**2. What happens when an `async` route handler throws in Express 4? In Express 5?**

<details>
<summary>Answer</summary>

Express 4 ignores the returned promise, so the rejection is not forwarded: the request hangs and Node logs an unhandled rejection (and may crash depending on settings). Express 5 detects returned promises and calls `next(err)` on rejection, so the error reaches your error handler automatically.
</details>

**3. Write an `asyncHandler` wrapper for Express 4 and explain each part.**

<details>
<summary>Answer</summary>

```js
const asyncHandler = fn => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);
```

It returns a standard middleware. It invokes your handler, wraps the result with `Promise.resolve` so non-promise returns are safe, and attaches `.catch(next)` so any rejection becomes `next(err)`.
</details>

**4. Why must the error handler be registered last, and where does the 404 handler go?**

<details>
<summary>Answer</summary>

Express runs layers in registration order, and `next(err)` only reaches error handlers registered after the point of failure. So routes and middleware come first, then the 404 catch-all (a normal middleware that calls `next(new NotFoundError())`), then the error handler at the very end.
</details>

**5. What is `res.headersSent` for, and what should you do when it is true?**

<details>
<summary>Answer</summary>

It reports whether the response headers were already sent. If true you cannot change the status or send a new body, so call `next(err)` and let Express's default handler close the connection instead of trying to respond again (which would throw `ERR_HTTP_HEADERS_SENT`).
</details>

**6. Difference between operational errors and programmer errors? How should each be handled?**

<details>
<summary>Answer</summary>

Operational errors are expected runtime problems (invalid input, record not found, upstream timeout). They map to specific status codes and their messages can be shown to clients. Programmer errors are bugs (TypeError, undefined access). They should return a generic 500, be logged with stack traces and reported to monitoring, and in severe cases (uncaught exceptions) trigger a graceful restart.
</details>

**7. Which status code would you return for: missing token, valid token but not an admin, duplicate email, rate limit exceeded, invalid body fields?**

<details>
<summary>Answer</summary>

Missing token: 401. Not an admin: 403. Duplicate email: 409. Rate limit: 429 (with `Retry-After`). Invalid body fields: 400 or 422 (422 is common when the JSON parses but fails semantic validation).
</details>

**8. How should the response differ between development and production?**

<details>
<summary>Answer</summary>

Development may include `err.stack` and the real message for 5xx errors. Production must hide stacks and replace 5xx messages with a generic `Internal Server Error`, while still showing safe 4xx messages. Detailed information goes to logs and error trackers instead, tied together with a request id.
</details>

**9. Why does `fs.readFile(path, cb)` with `throw err` inside the callback crash the app, and how do you fix it?**

<details>
<summary>Answer</summary>

The callback runs later from the event loop, outside the `try/catch` that Express wraps around the handler, so the exception becomes an uncaught exception. Fix by calling `return next(err)` inside the callback, or by using `fs.promises.readFile` with `await` in an async handler (caught by Express 5 or a wrapper).
</details>

**10. What should you do in an `uncaughtException` handler and why?**

<details>
<summary>Answer</summary>

Log the error, stop accepting new connections (`server.close`), release resources, and exit with a non-zero code, with a timeout as a hard deadline. After an uncaught exception the process state is unreliable, so continuing is unsafe. A process manager (Docker, Kubernetes, systemd, PM2) should restart it.
</details>
