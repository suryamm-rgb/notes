# Express Middleware

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What is Middleware](#1-what-is-middleware)
2. [The next Function](#2-the-next-function)
3. [Order of Execution](#3-order-of-execution)
4. [Application-Level Middleware](#4-application-level-middleware)
5. [Router-Level Middleware](#5-router-level-middleware)
6. [Built-in Middleware](#6-built-in-middleware)
7. [Third-Party Middleware](#7-third-party-middleware)
8. [Error-Handling Middleware](#8-error-handling-middleware)
9. [Writing Custom Middleware](#9-writing-custom-middleware)
10. [Configurable Middleware Factories](#10-configurable-middleware-factories)
11. [Async Middleware](#11-async-middleware)
12. [Passing Data Between Middleware](#12-passing-data-between-middleware)
13. [Conditional and Per-Route Middleware](#13-conditional-and-per-route-middleware)
14. [The Request Lifecycle](#14-the-request-lifecycle)
15. [Wrapping and Intercepting the Response](#15-wrapping-and-intercepting-the-response)
16. [Practical Middleware Recipes](#16-practical-middleware-recipes)
17. [Debugging Middleware](#17-debugging-middleware)
18. [Common Mistakes](#18-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

Prerequisite: [01-express-routing.md](./01-express-routing.md) and [02-express-request-and-response.md](./02-express-request-and-response.md).

---

## 1. What is Middleware

Middleware is a function that sits **between** the incoming request and the final response. It receives `(req, res, next)` and can:

1. Run any code.
2. Read or modify `req` and `res`.
3. End the request-response cycle (send a response).
4. Call `next()` to hand control to the next middleware.

```js
function logger(req, res, next) {
  console.log(`${req.method} ${req.originalUrl}`);
  next();
}

app.use(logger);
app.get('/', (req, res) => res.send('hi'));
```

```bash
curl localhost:3000/
# hi
# (server console) GET /
```

An Express application is essentially a **pipeline of middleware functions**. Even route handlers are middleware that happen to end the cycle. Think of an assembly line: each station inspects or decorates the item, and any station may reject it.

```
request --> [logger] --> [json parser] --> [auth] --> [route handler] --> response
                                             |
                                    (may respond 401 and stop here)
```

Why this design is powerful: cross-cutting concerns (logging, parsing, auth, CORS, compression, rate limiting) are written once and plugged in anywhere.

## 2. The next Function

`next` tells Express "I'm done, continue".

| Call | Effect |
| --- | --- |
| `next()` | Continue to the next matching middleware or route |
| `next('route')` | Skip remaining handlers of the current route, jump to next matching route |
| `next('router')` | Leave the current router, continue in the parent |
| `next(err)` | Skip to the next **error-handling** middleware |

A middleware has exactly three outcomes:

```js
function example(req, res, next) {
  if (req.query.stop) return res.status(403).send('stopped'); // 1. respond (end)
  if (req.query.fail) return next(new Error('boom'));         // 2. error
  next();                                                     // 3. continue
}
```

If it does none of those, the request **hangs**.

```bash
curl 'localhost:3000/?stop=1'
# stopped
curl 'localhost:3000/?fail=1'
# Error: boom ... (default error handler, status 500)
```

Note: `next()` returns immediately. Code after `next()` runs after the downstream chain's **synchronous** portion, which is why `return next()` is the safe habit.

```js
app.use((req, res, next) => {
  console.log('before');
  next();
  console.log('after (runs when downstream sync code returns, not when response finished)');
});
```

## 3. Order of Execution

Middleware runs in the order it is registered. Position matters.

```js
app.use((req, res, next) => { console.log('A'); next(); });
app.use((req, res, next) => { console.log('B'); next(); });
app.get('/', (req, res) => { console.log('C'); res.send('done'); });
app.use((req, res, next) => { console.log('D (never for GET /)'); next(); });
```

```bash
curl localhost:3000/
# done
# console: A B C
```

### Typical recommended order

```js
app.use(helmet());               // 1. security headers
app.use(cors());                 // 2. CORS (before routes, answers preflight early)
app.use(requestId());            // 3. correlation id
app.use(morgan('combined'));     // 4. logging
app.use(compression());          // 5. compression
app.use(rateLimiter);            // 6. throttle abuse before expensive work
app.use(express.json());         // 7. body parsers
app.use(cookieParser());         // 8. cookies
app.use(session(...));           // 9. sessions
app.use('/static', express.static('public')); // 10. static files (often earlier)
app.use('/api', apiRouter);      // 11. routes
app.use(notFound);               // 12. 404
app.use(errorHandler);           // 13. errors (always last)
```

Rule of thumb: security and cheap rejecters first, parsers before anything that reads the body, 404 then error handler at the very end.

### Mount paths

```js
app.use('/admin', adminAuth);   // runs for /admin and /admin/anything, any method
app.use(adminAuth);             // runs for every request
```

With a mount path, `req.url` has the prefix stripped within that middleware, while `req.originalUrl` stays intact.

## 4. Application-Level Middleware

Bound to the `app` object with `app.use()` or `app.METHOD()`.

```js
// every request
app.use((req, res, next) => {
  req.requestTime = Date.now();
  next();
});

// only /user/:id, any method
app.use('/user/:id', (req, res, next) => {
  console.log('Request type:', req.method);
  next();
});

// only GET /user/:id
app.get('/user/:id', (req, res, next) => {
  res.send(`USER ${req.params.id}`);
});
```

Multiple functions and arrays:

```js
app.use('/user/:id',
  (req, res, next) => { console.log('URL', req.originalUrl); next(); },
  (req, res, next) => { console.log('Type', req.method); next(); },
);
```

Skipping the rest with `next('route')`:

```js
app.get('/user/:id',
  (req, res, next) => (req.params.id === '0' ? next('route') : next()),
  (req, res) => res.send('regular'));
app.get('/user/:id', (req, res) => res.send('special'));
```

## 5. Router-Level Middleware

Identical to app-level but bound to an `express.Router()` instance. Great for protecting a group of routes.

```js
const router = express.Router();

router.use((req, res, next) => {
  if (!req.get('x-api-key')) return res.status(401).json({ error: 'API key required' });
  next();
});

router.get('/status', (req, res) => res.json({ ok: true }));
router.get('/users', (req, res) => res.json([]));

app.use('/api', router);
```

```bash
curl localhost:3000/api/status
# {"error":"API key required"}

curl -H 'x-api-key: k' localhost:3000/api/status
# {"ok":true}
```

Routers can be nested and have their own error handlers. More in note 07.

## 6. Built-in Middleware

Express ships only a handful (everything else was extracted into separate packages in 4.x):

| Middleware | Purpose |
| --- | --- |
| `express.json()` | Parse JSON bodies |
| `express.urlencoded()` | Parse HTML form bodies |
| `express.text()` | Parse `text/plain` bodies |
| `express.raw()` | Parse bodies into a `Buffer` |
| `express.static()` | Serve files from a directory |
| `express.Router()` | Create a mini app (not middleware itself, but a middleware-capable router) |

```js
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(express.static('public'));
```

Details and options are in [04-express-built-in-and-third-party-middleware.md](./04-express-built-in-and-third-party-middleware.md).

## 7. Third-Party Middleware

Install from npm, `app.use()` them.

| Package | Purpose |
| --- | --- |
| `cors` | Cross-Origin Resource Sharing headers |
| `helmet` | Secure HTTP headers |
| `morgan` | HTTP request logging |
| `compression` | gzip/deflate responses |
| `cookie-parser` | Parse `Cookie` header |
| `express-session` | Server-side sessions |
| `express-rate-limit` | Throttle requests |
| `multer` | multipart/form-data and file uploads |
| `passport` | Authentication strategies |
| `express-validator` / `zod` | Input validation |
| `http-errors` | Create HTTP errors |
| `serve-favicon`, `method-override`, `response-time`, `connect-timeout` | Utilities |

```js
import cors from 'cors';
import helmet from 'helmet';
import morgan from 'morgan';

app.use(helmet());
app.use(cors({ origin: 'https://app.example.com' }));
app.use(morgan('dev'));
```

Always check maintenance status, download counts, and open advisories (`npm audit`) before adding middleware: it runs on every request and sees all data.

## 8. Error-Handling Middleware

Error middleware has **four** parameters `(err, req, res, next)`. Express identifies it by arity (`fn.length === 4`), so you must declare all four even if `next` is unused.

```js
app.get('/boom', (req, res, next) => {
  next(new Error('Something broke'));
});

app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status ?? 500).json({ error: err.message });
});
```

```bash
curl -i localhost:3000/boom
# HTTP/1.1 500 Internal Server Error
# {"error":"Something broke"}
```

Rules:

- Define error handlers **after** routes and other middleware.
- Errors thrown **synchronously** in a handler are caught automatically.
- Errors from **async** code: Express 5 catches rejected promises automatically; Express 4 requires `next(err)` (see section 11).
- Calling `next(err)` skips all non-error middleware until an error handler.
- Several error handlers chain by calling `next(err)` again.
- If headers are already sent, delegate to the default handler: `if (res.headersSent) return next(err);`

```js
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  // ...
});
```

Full treatment in note 05.

## 9. Writing Custom Middleware

A custom middleware is a plain function. Start simple, then grow.

### Request timer

```js
export function timer(req, res, next) {
  const start = process.hrtime.bigint();
  res.on('finish', () => {
    const ms = Number(process.hrtime.bigint() - start) / 1e6;
    console.log(`${req.method} ${req.originalUrl} -> ${res.statusCode} (${ms.toFixed(2)} ms)`);
  });
  next();
}

app.use(timer);
```

```bash
curl localhost:3000/
# console: GET / -> 200 (1.84 ms)
```

### Adding a header to every response

```js
app.use((req, res, next) => {
  res.set('X-Served-By', 'api-1');
  next();
});
```

Set headers **before** the response is sent; a middleware that runs after the route would be too late.

### Request ID

```js
import { randomUUID } from 'node:crypto';

export function requestId(req, res, next) {
  const id = req.get('x-request-id') ?? randomUUID();
  req.id = id;
  res.set('X-Request-Id', id);
  next();
}
```

```bash
curl -i localhost:3000/
# X-Request-Id: 6f1c2b1e-....
```

### API key guard

```js
export function requireApiKey(req, res, next) {
  const key = req.get('x-api-key');
  if (key !== process.env.API_KEY) {
    return res.status(401).json({ error: 'Invalid API key' });
  }
  next();
}

app.use('/admin', requireApiKey);
```

Prefer constant-time comparison for secrets:

```js
import { timingSafeEqual } from 'node:crypto';
const safeEqual = (a, b) => {
  const A = Buffer.from(a ?? ''); const B = Buffer.from(b ?? '');
  return A.length === B.length && timingSafeEqual(A, B);
};
```

### Anatomy checklist

1. Signature `(req, res, next)`.
2. Do a **small** job.
3. Always one of: respond, `next()`, `next(err)`.
4. `return` after responding or forwarding.
5. Never block the event loop with heavy synchronous work.

## 10. Configurable Middleware Factories

Return a function from a function to accept options (this is how `cors()`, `morgan('dev')` work).

```js
export function requireRole(...roles) {
  return function (req, res, next) {
    if (!req.user) return res.status(401).json({ error: 'Login required' });
    if (!roles.includes(req.user.role)) return res.status(403).json({ error: 'Forbidden' });
    next();
  };
}

app.delete('/users/:id', requireRole('admin'), deleteUser);
app.get('/reports', requireRole('admin', 'analyst'), listReports);
```

A simple in-memory rate limiter factory:

```js
export function rateLimit({ windowMs = 60_000, max = 5 } = {}) {
  const hits = new Map();
  setInterval(() => hits.clear(), windowMs).unref();

  return (req, res, next) => {
    const count = (hits.get(req.ip) ?? 0) + 1;
    hits.set(req.ip, count);
    res.set('X-RateLimit-Remaining', String(Math.max(0, max - count)));
    if (count > max) return res.status(429).json({ error: 'Too many requests' });
    next();
  };
}

app.use('/login', rateLimit({ max: 3 }));
```

```bash
for i in 1 2 3 4; do curl -s -o /dev/null -w "%{http_code} " localhost:3000/login; done
# 200 200 200 429
```

(In production use `express-rate-limit` with a shared store such as Redis; an in-memory Map does not work across processes.)

Factories keep options in a **closure**, so each instance is independent.

## 11. Async Middleware

### Express 5

Async functions are supported natively: a thrown error or rejected promise becomes `next(err)`.

```js
app.use(async (req, res, next) => {
  const token = req.get('authorization')?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'No token' });
  req.user = await verifyToken(token); // throws -> error handler
  next();
});

app.get('/me', async (req, res) => {
  const profile = await db.users.findById(req.user.id); // errors handled
  res.json(profile);
});
```

### Express 4

A rejected promise is **not** handled, causing a hung request and an `unhandledRejection`. Use a wrapper:

```js
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

app.get('/me', asyncHandler(async (req, res) => {
  res.json(await db.users.findById(req.user.id));
}));
```

Or `npm i express-async-errors` (patches Express 4 at import). The wrapper still works fine in Express 5 and is harmless.

### Pitfalls

- Mixing callbacks and promises: calling `next()` both from a callback and after `await` runs the chain twice.
- `await` inside a loop in a middleware makes each request slower; use `Promise.all` for independent calls.
- Do not make middleware `async` unless it awaits something. It is allowed but adds a microtask.
- Errors thrown inside `setTimeout`, event emitters, or un-awaited promises are **not** caught by Express in either version. Await everything, or attach `.catch(next)`.

```js
app.get('/bad', (req, res) => {
  setTimeout(() => { throw new Error('crashes the process'); }, 10);
  res.send('sent');
});
```

### Timeout middleware

```js
export function timeout(ms = 5000) {
  return (req, res, next) => {
    const timer = setTimeout(() => {
      if (!res.headersSent) res.status(503).json({ error: 'Request timed out' });
    }, ms);
    res.on('finish', () => clearTimeout(timer));
    res.on('close', () => clearTimeout(timer));
    next();
  };
}
```

Remember the handler keeps running after the timeout; use `AbortController` to cancel real work.

## 12. Passing Data Between Middleware

Three common places:

1. `req.something` for request-scoped data (user, id, parsed values).
2. `res.locals.something` for data meant for templates.
3. Closures/factories for configuration.

```js
app.use(async (req, res, next) => {
  req.user = await loadUser(req);      // attach
  res.locals.user = req.user;          // expose to views
  next();
});

app.get('/profile', (req, res) => res.json({ hello: req.user?.name }));
```

Avoid overwriting built-in properties (`req.body`, `req.query`, `req.params`, `req.url`). Namespace custom properties to prevent collisions (`req.ctx = {}`), and in TypeScript augment the `Request` interface.

Unlike globals, data on `req` is **per request**, so concurrent requests never share it. Never store per-request data in module-level variables.

```js
let currentUser; // BUG: shared across concurrent requests
app.use((req, res, next) => { currentUser = req.user; next(); });
```

For deep call stacks without passing `req`, use `AsyncLocalStorage`:

```js
import { AsyncLocalStorage } from 'node:async_hooks';
export const als = new AsyncLocalStorage();

app.use((req, res, next) => als.run({ requestId: req.id }, next));

// anywhere in the call chain
export const currentRequestId = () => als.getStore()?.requestId;
```

## 13. Conditional and Per-Route Middleware

### Attach to specific routes

```js
const auth = (req, res, next) => (req.user ? next() : res.sendStatus(401));

app.get('/public', (req, res) => res.send('open'));
app.get('/private', auth, (req, res) => res.send('secret'));
app.post('/items', auth, express.json({ limit: '10kb' }), createItem);
```

### Skip middleware conditionally

```js
const unless = (paths, mw) => (req, res, next) =>
  paths.includes(req.path) ? next() : mw(req, res, next);

app.use(unless(['/health', '/login'], auth));
```

### Environment-based

```js
if (process.env.NODE_ENV !== 'production') {
  app.use(morgan('dev'));
}
```

### Method-based and content-type based

```js
app.use((req, res, next) => {
  if (['POST', 'PUT', 'PATCH'].includes(req.method) && !req.is('json')) {
    return res.status(415).json({ error: 'JSON required' });
  }
  next();
});
```

### Multiple middleware as a reusable stack

```js
const protect = [requireLogin, requireRole('admin'), auditLog];
app.use('/admin', protect, adminRouter);
```

## 14. The Request Lifecycle

Step by step, what happens for `POST /api/users` with a JSON body:

```
1. TCP + HTTP parse (Node http module)         -> req, res created
2. Express adds helpers (setPrototypeOf)       -> req.query, res.json, ...
3. app.handle(req, res) walks the layer stack:
   a. helmet()           sets security headers      -> next()
   b. cors()             adds CORS headers          -> next()
   c. morgan()           hooks res 'finish' event   -> next()
   d. express.json()     reads stream, req.body     -> next()
   e. auth middleware    verifies token, req.user   -> next()
   f. router /api        matches '/api' prefix
        POST /users      validate -> controller     -> res.status(201).json(...)
4. Response ends. 'finish' event fires: morgan prints the log line
5. If any step called next(err): jump to error handlers, send an error response
6. If nothing responded: final handler sends 404
```

Visual of the two chains (normal and error):

```
normal:   mw1 -> mw2 -> mw3 -> route ----> response
                    \
          next(err)  \---------------> errorMw1 -> errorMw2 -> response
```

A concrete demonstration:

```js
const app = express();

app.use((req, res, next) => { console.log('1 start'); next(); console.log('1 end'); });
app.use((req, res, next) => { console.log('2 start'); next(); console.log('2 end'); });
app.get('/', (req, res) => { console.log('3 handler'); res.send('ok'); });
app.use((err, req, res, next) => { console.log('error mw'); res.sendStatus(500); });
```

```bash
curl localhost:3000/
# ok
# console: 1 start / 2 start / 3 handler / 2 end / 1 end
```

The `end` logs appear in reverse (onion model) for synchronous chains. Express is not Koa, so `await next()` does not wait for downstream async work; use `res.on('finish')` to run code after the response completes.

### Where lifecycle events live

| Need | Hook |
| --- | --- |
| Before handler | Normal middleware order |
| After response sent | `res.on('finish')` |
| Connection dropped | `req.on('close')` / `res.on('close')` |
| Error | Error middleware |
| Server shutdown | `server.close()` |

## 15. Wrapping and Intercepting the Response

Sometimes middleware needs to modify what a later handler sends. Express has no built-in "after" hook, so you wrap `res` methods.

```js
export function envelope(req, res, next) {
  const originalJson = res.json.bind(res);
  res.json = (body) => originalJson({ success: res.statusCode < 400, data: body });
  next();
}

app.use(envelope);
app.get('/user', (req, res) => res.json({ id: 1 }));
```

```bash
curl localhost:3000/user
# {"success":true,"data":{"id":1}}
```

Add headers right before the headers are flushed with the `on-headers` package (used by `response-time`):

```js
import onHeaders from 'on-headers';

app.use((req, res, next) => {
  const start = Date.now();
  onHeaders(res, () => res.set('X-Response-Time', `${Date.now() - start}ms`));
  next();
});
```

Use wrapping sparingly: it hides behavior and can break error responses (which might not go through `res.json`).

## 16. Practical Middleware Recipes

### Auth (token)

```js
import jwt from 'jsonwebtoken';

export function authenticate(req, res, next) {
  const token = req.get('authorization')?.replace(/^Bearer /i, '');
  if (!token) return res.status(401).json({ error: 'Missing token' });
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid or expired token' });
  }
}
```

### Validation

```js
export const validate = (schema) => (req, res, next) => {
  const result = schema.safeParse(req.body); // zod
  if (!result.success) return res.status(422).json({ errors: result.error.flatten() });
  req.body = result.data;
  next();
};
```

### Cache control

```js
export const noStore = (req, res, next) => { res.set('Cache-Control', 'no-store'); next(); };
```

### Maintenance mode

```js
app.use((req, res, next) => {
  if (process.env.MAINTENANCE === '1' && req.path !== '/health') {
    return res.status(503).set('Retry-After', '120').send('Down for maintenance');
  }
  next();
});
```

### Slow-request logger

```js
app.use((req, res, next) => {
  const t = performance.now();
  res.on('finish', () => {
    const ms = performance.now() - t;
    if (ms > 1000) console.warn(`SLOW ${req.method} ${req.originalUrl} ${ms.toFixed(0)}ms`);
  });
  next();
});
```

### Trim strings in body

```js
const trim = (v) => typeof v === 'string' ? v.trim()
  : Array.isArray(v) ? v.map(trim)
  : v && typeof v === 'object' ? Object.fromEntries(Object.entries(v).map(([k, x]) => [k, trim(x)]))
  : v;
app.use((req, res, next) => { if (req.body) req.body = trim(req.body); next(); });
```

## 17. Debugging Middleware

### Log the stack of middleware

```js
app.use((req, res, next) => { console.log('>> mw1', req.method, req.url); next(); });
```

### Use the DEBUG variable

Express uses the `debug` package internally:

```bash
DEBUG=express:* node src/server.js
# express:router dispatching GET /users +0ms
# express:router query  : /users +1ms
# express:router expressInit  : /users +0ms
# express:router logger  : /users +0ms
```

Narrow: `DEBUG=express:router`, `DEBUG=express:application`.

### Name your functions

Anonymous arrow functions show as `<anonymous>` in debug output and stack traces. Use named functions: `function requireAuth(req, res, next) {}`.

### Find where a request hangs

If a request never completes, some middleware neither responded nor called `next()`. Insert logs, or add a temporary timeout middleware that logs the path.

## 18. Common Mistakes

| Mistake | Symptom | Fix |
| --- | --- | --- |
| Forgetting `next()` | Request hangs | Respond or call `next()` |
| Calling `next()` after responding | `ERR_HTTP_HEADERS_SENT` | `return` after response |
| Error handler with 3 params | Treated as normal middleware | Use 4 params |
| Error handler registered before routes | Never receives route errors | Register last |
| Body parser after routes | `req.body` undefined | Register early |
| Async errors in Express 4 not forwarded | Hang or crash | `asyncHandler` or upgrade |
| Throwing inside callbacks/timers | Process crash | Wrap in try/catch and `next(err)` |
| Storing per-request data in module variables | Data leaks between users | Use `req`/`res.locals`/AsyncLocalStorage |
| Heavy sync work in middleware | Event loop blocked | Offload to workers |
| `app.use(path)` where exact match needed | Matches subpaths too | `app.get`/`app.all` |
| CORS after routes | Missing headers | Put `cors()` before routes |
| Multiple `next()` calls | Handlers run twice | One exit path, `return next()` |

---

## Quick Cheat Sheet

```js
// shape
(req, res, next) => { /* work */ next(); }              // normal
(err, req, res, next) => { res.status(500).json({}); }  // error (4 args)

// mounting
app.use(mw);                  // all requests
app.use('/api', mw);          // prefix
app.get('/x', mw1, mw2, h);   // per route
router.use(mw);               // router-level

// flow
next();  next('route');  next('router');  next(err);

// factory
const withOpts = (opts) => (req, res, next) => next();

// async (Express 5 handles rejections; Express 4 needs this)
const wrap = (fn) => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

// after-response hook
res.on('finish', () => {});   res.on('close', () => {});

// data passing
req.user = user;   res.locals.title = 'x';
```

Order cheat: `helmet, cors, logger, compression, rate limit, body parsers, cookies/session, static, routes, 404, error handler`.

## Practice Questions

1. What are the three things a middleware function can do, and what happens if it does none?

<details>
<summary>Answer</summary>

It can end the cycle by sending a response, call `next()` to continue, or call `next(err)` to jump to error handling. If it does none, the request hangs until the client or server times out.
</details>

2. How does Express know a function is error-handling middleware?

<details>
<summary>Answer</summary>

By its arity: it declares four parameters `(err, req, res, next)`. With fewer than four parameters it is treated as ordinary middleware.
</details>

3. Why does order matter? Give an example that breaks.

<details>
<summary>Answer</summary>

Layers run in registration order. If `express.json()` is registered after a route, that route sees `req.body` as `undefined`. Similarly a 404 handler placed before routes answers everything with 404.
</details>

4. What is the difference between `next()`, `next('route')` and `next('router')`?

<details>
<summary>Answer</summary>

`next()` goes to the next middleware/route; `next('route')` skips the remaining handlers of the current route and tries the next matching route; `next('router')` exits the current router entirely and resumes in the parent.
</details>

5. Write a middleware factory `requireHeader(name)` that responds 400 if the header is missing.

<details>
<summary>Answer</summary>

```js
const requireHeader = (name) => (req, res, next) =>
  req.get(name) ? next() : res.status(400).json({ error: `Missing header ${name}` });
```
</details>

6. How do async errors differ between Express 4 and 5?

<details>
<summary>Answer</summary>

Express 5 forwards thrown errors and rejected promises from async handlers/middleware to the error handler automatically. Express 4 does not, so you need try/catch with `next(err)`, a wrapper such as `asyncHandler`, or `express-async-errors`.
</details>

7. Why should you avoid module-level variables for per-request data and what are the alternatives?

<details>
<summary>Answer</summary>

Node serves many requests concurrently in one process, so shared variables are overwritten by other requests and leak data between users. Use properties on `req`, `res.locals`, or `AsyncLocalStorage`.
</details>

8. How do you run code after the response has been sent, such as logging the status code and duration?

<details>
<summary>Answer</summary>

Register `res.on('finish', cb)` (and optionally `'close'`) inside a middleware before calling `next()`. Code after `next()` is not reliable because Express does not await downstream async work.
</details>

9. Order these: error handler, body parser, helmet, routes, 404 handler.

<details>
<summary>Answer</summary>

helmet, body parser, routes, 404 handler, error handler.
</details>

10. How can you intercept `res.json` to wrap all responses in an envelope, and what is the downside?

<details>
<summary>Answer</summary>

Override `res.json` in a middleware, keeping the original bound (`const orig = res.json.bind(res)`) and calling it with the transformed body. Downsides: hidden behavior, double wrapping risk, and error responses or other send methods may bypass it, so use it sparingly.
</details>
