# Express Introduction and Setup

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What is Express](#1-what-is-express)
2. [Why Use Express](#2-why-use-express)
3. [Prerequisites and Environment](#3-prerequisites-and-environment)
4. [Installing Express](#4-installing-express)
5. [Hello World](#5-hello-world)
6. [How the Hello World Works](#6-how-the-hello-world-works)
7. [Auto Restart with nodemon and node --watch](#7-auto-restart-with-nodemon-and-node---watch)
8. [Project Layout](#8-project-layout)
9. [Configuration with Environment Variables](#9-configuration-with-environment-variables)
10. [ESM vs CJS](#10-esm-vs-cjs)
11. [Express 4 vs Express 5](#11-express-4-vs-express-5)
12. [The app Object and Settings](#12-the-app-object-and-settings)
13. [Starting and Stopping the Server Properly](#13-starting-and-stopping-the-server-properly)
14. [Separating app from server](#14-separating-app-from-server)
15. [Common Mistakes](#15-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

Prerequisite: the notes in `../Node` (modules, the event loop, the `http` module, npm).

---

## 1. What is Express

Express is a minimal, unopinionated web framework for Node.js. It sits on top of Node's built-in `http` module and gives you a nicer API for the three things every web server does:

1. Match an incoming request (method + URL) to a handler. This is **routing**.
2. Run shared logic before the handler (parsing bodies, logging, auth). This is **middleware**.
3. Build a response (status, headers, body). This is the **response helpers**.

Without Express, a Node server looks like this:

```js
import http from 'node:http';

const server = http.createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/') {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Hello');
  } else if (req.method === 'GET' && req.url === '/about') {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('About');
  } else {
    res.writeHead(404);
    res.end('Not found');
  }
});

server.listen(3000);
```

That works, but it gets painful: no param parsing, no body parsing, no routing table, no middleware chain. Express provides all of that in a thin layer. Express does not hide Node: `req` and `res` in Express are the same Node `IncomingMessage` and `ServerResponse` objects, extended with extra methods.

Key idea: an Express app is just a **function** `(req, res, next)` that you pass to `http.createServer`. That is why you can mount it anywhere, test it with supertest, or wrap it in serverless adapters.

```js
import http from 'node:http';
import express from 'express';

const app = express();
http.createServer(app).listen(3000); // equivalent to app.listen(3000)
```

## 2. Why Use Express

- **Tiny core, huge ecosystem.** Thousands of middleware packages (auth, CORS, validation, sessions).
- **Unopinionated.** You choose your database, template engine, folder layout.
- **Mature and stable.** Used in production since 2010. Most Node tutorials, jobs and libraries assume Express.
- **Easy to learn.** Routing plus middleware is the whole mental model.
- **Foundation for other frameworks.** NestJS can run on top of Express. Many tools expose Express-compatible middleware.

Trade-offs to know:

| Aspect | Express | Alternatives |
| --- | --- | --- |
| Structure | You design it | NestJS/AdonisJS impose it |
| Speed | Good, not the fastest | Fastify, Hono are faster in benchmarks |
| Validation, schemas | Bring your own | Fastify has built-in JSON schema |
| Types | Via `@types/express` | Hono/Fastify are TS-first |
| Async error handling | Native in v5, manual in v4 | Fastify handles promises natively |

Express is a great choice for learning, for REST APIs, for BFFs (backend-for-frontend) and for most CRUD apps.

## 3. Prerequisites and Environment

You need Node.js. This note targets **Node 22** (the current LTS line at time of writing is 22, with 24 also available). Check:

```bash
node --version
# v22.11.0

npm --version
# 10.9.0
```

Node 22 gives you:

- Stable `node --watch` (no nodemon needed for simple cases).
- `node --env-file=.env` to load environment variables with no `dotenv` package.
- Full ESM support, top-level `await`, built-in `fetch`.
- Built-in test runner (`node --test`).

Express 5 requires Node 18 or newer. Express 4 works on older Node but you should not start new projects on end-of-life Node versions.

## 4. Installing Express

Create a project:

```bash
mkdir my-api && cd my-api
npm init -y
npm install express
```

`npm install express` installs the latest tagged version. As of Express 5.1 the `latest` tag on npm points to **Express 5**. To pin a major version explicitly:

```bash
npm install express@5     # Express 5.x
npm install express@4     # Express 4.x (legacy but still widely deployed)
```

Check what you got:

```bash
npm ls express
# my-api@1.0.0 /path/my-api
# `-- express@5.1.0
```

Your `package.json` now has:

```json
{
  "name": "my-api",
  "version": "1.0.0",
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

The caret `^5.1.0` means: accept any 5.x.y at or above 5.1.0, never 6.

Dev tools are installed separately as dev dependencies, because they are not needed in production:

```bash
npm install --save-dev nodemon
```

## 5. Hello World

Make `index.js`:

```js
import express from 'express';

const app = express();
const PORT = process.env.PORT ?? 3000;

app.get('/', (req, res) => {
  res.send('Hello, Express!');
});

app.listen(PORT, () => {
  console.log(`Listening on http://localhost:${PORT}`);
});
```

Add `"type": "module"` to `package.json` so `import` works (see section 10):

```json
{
  "type": "module",
  "scripts": {
    "start": "node index.js"
  }
}
```

Run it:

```bash
npm start
# Listening on http://localhost:3000
```

Test with curl:

```bash
curl -i http://localhost:3000/
# HTTP/1.1 200 OK
# X-Powered-By: Express
# Content-Type: text/html; charset=utf-8
# Content-Length: 15
# ETag: W/"f-..."
# Date: Thu, 11 Dec 2026 10:00:00 GMT
# Connection: keep-alive
#
# Hello, Express!
```

Note the headers Express added for free: `Content-Type`, `Content-Length`, `ETag`, and `X-Powered-By` (you should disable that one in production, see section 12).

An unknown route:

```bash
curl -i http://localhost:3000/nope
# HTTP/1.1 404 Not Found
# Content-Type: text/html; charset=utf-8
#
# <pre>Cannot GET /nope</pre>
```

That default 404 page is generated by Express's built-in final handler.

### A JSON version

```js
app.get('/api/hello', (req, res) => {
  res.json({ message: 'Hello', time: new Date().toISOString() });
});
```

```bash
curl http://localhost:3000/api/hello
# {"message":"Hello","time":"2026-12-11T10:00:00.000Z"}
```

## 6. How the Hello World Works

Line by line:

```js
import express from 'express';
```

The package's default export is a **factory function**. It also carries static members such as `express.json`, `express.static`, `express.Router`.

```js
const app = express();
```

Creates an application object. `app` is a function with methods attached (`get`, `post`, `use`, `listen`, `set`, ...). Internally it holds a **router** (the stack of layers) and a **settings table**.

```js
app.get('/', handler);
```

Registers a **layer** in the router stack: "for GET requests whose path matches `/`, call `handler`".

```js
app.listen(PORT, cb);
```

A shortcut for:

```js
import http from 'node:http';
const server = http.createServer(app);
server.listen(PORT, cb);
```

`app.listen` returns that `http.Server`, which you need for graceful shutdown.

### What happens per request

```
Client                         Node http.Server                    Express app
  | GET / ------------------->  parses HTTP into req/res  ----->   app(req, res)
  |                                                                  | walk layers in order
  |                                                                  | first match runs handler
  | <---------- 200 "Hello" <----------- res.send() ------------------+
```

1. Node parses the raw HTTP bytes and creates `req` and `res`.
2. Express adds its prototype methods (`req.params`, `res.json`, ...).
3. Express walks the layers in registration order, running those whose method and path match.
4. A handler ends the cycle by sending a response (`res.send`, `res.json`, `res.end`, ...).
5. If no handler responds, Express falls through to the default 404.

A handler that never responds and never calls `next()` leaves the client hanging until a timeout.

## 7. Auto Restart with nodemon and node --watch

Node does not reload code when files change. Restarting by hand is tedious, so use a watcher.

### Option A: node --watch (built in, Node 18.11+, stable in 22)

```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js"
  }
}
```

```bash
npm run dev
# (node:1234) Listening on http://localhost:3000
# edit index.js and save...
# Restarting 'index.js'
# Listening on http://localhost:3000
```

Useful flags:

```bash
node --watch-path=./src --watch-path=./config index.js   # watch specific dirs
node --watch --watch-preserve-output index.js            # don't clear the console
node --watch --env-file=.env index.js                    # combine with env file
```

### Option B: nodemon

```bash
npm install -D nodemon
```

```json
{
  "scripts": {
    "dev": "nodemon index.js"
  }
}
```

Configure with `nodemon.json`:

```json
{
  "watch": ["src", "config"],
  "ext": "js,mjs,json",
  "ignore": ["tests", "node_modules"],
  "delay": 250,
  "env": { "NODE_ENV": "development" }
}
```

Manually restart by typing `rs` + Enter in the terminal.

### Which to choose

| | `node --watch` | nodemon |
| --- | --- | --- |
| Install | None | devDependency |
| Config | CLI flags | `nodemon.json` |
| TypeScript | Needs a loader or Node's type stripping | `ext: ts` with `ts-node`/`tsx` |
| Extra features | Minimal | Delay, events, custom exec |

For plain JS on Node 22 prefer `node --watch`. For TypeScript use `tsx watch src/index.ts` (see the TypeScript note).

Remember: a watcher restarts the process, so in-memory state (arrays, caches, sessions in MemoryStore) is lost on each save. That is normal in development.

## 8. Project Layout

Express has no required structure. Here is a layout that scales from small to medium projects:

```
my-api/
|-- package.json
|-- .env                  (never commit)
|-- .env.example          (commit this)
|-- .gitignore
|-- src/
|   |-- server.js         (starts listening)
|   |-- app.js            (builds and exports the app)
|   |-- config/
|   |   `-- index.js      (reads env, validates)
|   |-- routes/
|   |   |-- index.js      (mounts all routers)
|   |   `-- users.routes.js
|   |-- controllers/
|   |   `-- users.controller.js
|   |-- services/
|   |   `-- users.service.js   (business logic, DB calls)
|   |-- middleware/
|   |   |-- error-handler.js
|   |   `-- not-found.js
|   `-- utils/
`-- test/
    `-- users.test.js
```

Responsibilities:

- **routes**: map URL + method to a controller function. No logic.
- **controllers**: read from `req`, call a service, write to `res`.
- **services**: business rules and database access. No `req`/`res` here, so they are easy to test.
- **middleware**: cross-cutting concerns.
- **config**: the only place that touches `process.env`.

The details of routers and structure are in note 07. For now, a tiny three-file version:

`src/app.js`

```js
import express from 'express';

export const app = express();

app.use(express.json());

app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});
```

`src/server.js`

```js
import { app } from './app.js';

const PORT = Number(process.env.PORT) || 3000;
app.listen(PORT, () => console.log(`http://localhost:${PORT}`));
```

`package.json` scripts:

```json
{
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch --env-file=.env src/server.js"
  }
}
```

`.gitignore`:

```
node_modules
.env
```

## 9. Configuration with Environment Variables

Hard-coded ports and secrets are a bug waiting to happen. Read configuration from the environment.

### Node 22 built-in env file loader

`.env`:

```
PORT=4000
NODE_ENV=development
DATABASE_URL=postgres://localhost/mydb
```

```bash
node --env-file=.env src/server.js
```

`process.env.PORT` is now `'4000'`. Remember: **env values are always strings**. Convert them:

```js
const PORT = Number(process.env.PORT ?? 3000);
const DEBUG = process.env.DEBUG === 'true';
```

### dotenv alternative

```bash
npm install dotenv
```

```js
import 'dotenv/config'; // must run before you read process.env
```

### A tiny config module

```js
// src/config/index.js
const required = (name) => {
  const v = process.env[name];
  if (!v) throw new Error(`Missing required env var: ${name}`);
  return v;
};

export const config = {
  env: process.env.NODE_ENV ?? 'development',
  port: Number(process.env.PORT ?? 3000),
  databaseUrl: required('DATABASE_URL'),
};
```

Failing fast at startup is better than failing on the first request in production.

### NODE_ENV

`NODE_ENV=production` changes Express behavior:

- View templates are cached.
- Less verbose error messages (stack traces are hidden by the default error handler).
- Some middleware tune themselves (for example, caching decisions).

Express docs report meaningful performance gains in production mode, so always set it on deployed servers. Read it with `app.get('env')`, which defaults to `'development'`.

## 10. ESM vs CJS

Node supports two module systems. You must know which one your project uses.

### CommonJS (CJS), the older style

```js
const express = require('express');
const { join } = require('node:path');

module.exports = { something };
```

Used when `package.json` has no `"type"` field (or `"type": "commonjs"`), or the file ends in `.cjs`.

### ES Modules (ESM), the standard

```js
import express from 'express';
import { join } from 'node:path';

export const something = 1;
export default app;
```

Used when `package.json` has `"type": "module"`, or the file ends in `.mjs`.

### Comparison

| Feature | CJS | ESM |
| --- | --- | --- |
| Syntax | `require` / `module.exports` | `import` / `export` |
| Loading | Synchronous | Asynchronous, statically analyzable |
| `__dirname`, `__filename` | Available | Not available (see below) |
| Top-level `await` | No | Yes |
| File extension in imports | Optional | **Required** for relative imports (`./app.js`) |
| JSON import | `require('./x.json')` | `import data from './x.json' with { type: 'json' }` |
| Default | Legacy default | Recommended for new code |

### ESM gotchas

1. **Relative imports need extensions**: `import { app } from './app.js'`, not `'./app'`.
2. **No `__dirname`.** Use `import.meta`:

```js
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const __dirname = path.dirname(fileURLToPath(import.meta.url));

// Node 20.11+ / 22: simpler
const dir = import.meta.dirname;
const file = import.meta.filename;
```

3. **`require` is not defined.** If you need it (rare), use `createRequire`:

```js
import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);
```

4. **Mixing**: ESM can import CJS packages (Express itself is CJS and works fine with `import express from 'express'`). CJS cannot `require()` an ESM-only package on older Node; Node 22.12+ supports `require(esm)` for synchronous ESM graphs without top-level await.

### Top-level await example (ESM only)

```js
import express from 'express';
import { connect } from './db.js';

const db = await connect(); // no wrapper function needed
const app = express();
app.get('/users', async (req, res) => res.json(await db.users.all()));
app.listen(3000);
```

Pick ESM for new projects. The rest of these notes use ESM; a CJS translation is just replacing `import x from 'y'` with `const x = require('y')`.

## 11. Express 4 vs Express 5

Express 5.0 was released in late 2024 after a decade in development, and 5.1 became the npm `latest` tag in 2025. Most of the API is the same. Here are the differences that matter.

### 11.1 Async errors are handled automatically (the big one)

Express 4: a rejected promise in a handler is **not** caught. The request hangs and Node may log an unhandled rejection.

```js
// Express 4
app.get('/user', async (req, res) => {
  const u = await db.find(); // if this throws, nothing handles it
  res.json(u);
});
// you needed: try/catch + next(err), or express-async-errors, or a wrapper
```

Express 5: if a handler or middleware returns a rejected promise (or throws in an async function), Express calls `next(err)` for you.

```js
// Express 5
app.get('/user', async (req, res) => {
  const u = await db.find(); // throws -> goes to the error handler
  res.json(u);
});
```

### 11.2 Path matching syntax changed (path-to-regexp v8)

| Intent | Express 4 | Express 5 |
| --- | --- | --- |
| Match anything | `app.get('*', h)` | `app.get('/*splat', h)` |
| Match anything incl. root | `'*'` | `'/{*splat}'` |
| Optional segment | `'/users/:id?'` | `'/users{/:id}'` |
| Regex in path | `'/ab(cd)?e'` | Not supported; use arrays or a RegExp object |
| Wildcard `+`, `*` modifiers | `'/:file+'` | Use named wildcard `'/*file'` |

Reserved characters `( ) [ ] ? + ! *` need escaping in v5 paths. Details in note 01.

### 11.3 Removed or renamed methods

| Removed in 5 | Use instead |
| --- | --- |
| `app.del()` | `app.delete()` |
| `req.param('name')` | `req.params.name`, `req.body.name`, `req.query.name` |
| `res.json(status, obj)` | `res.status(status).json(obj)` |
| `res.send(status, body)` | `res.status(status).send(body)` |
| `res.send(status)` | `res.sendStatus(status)` |
| `res.redirect(url, status)` | `res.redirect(status, url)` |
| `res.sendfile()` | `res.sendFile()` |
| `app.router` (v3 leftover) | Create a `Router` explicitly |
| `req.host` stripping the port | `req.host` now includes the port |

### 11.4 Body parser defaults

- `req.body` is **`undefined`** (not `{}`) when no body parser ran or no body was sent. Code like `const { name } = req.body` crashes if you forgot `express.json()`. Guard with `req.body ?? {}`.
- `express.urlencoded()` defaults `extended` to **false** in v5.

### 11.5 Other behavior changes

- `req.query` is now a **getter** (re-parsed on access) and the default query parser is `"simple"` (Node `querystring`), not `"extended"` (qs). So `?a[b]=1` is no longer parsed into nested objects unless you set `app.set('query parser', 'extended')`.
- `res.status()` only accepts integers 100 to 999; invalid codes throw.
- `res.clearCookie()` ignores user-provided `maxAge` and `expires`.
- `express.static` dotfiles: the `dotfiles` option defaults to `"ignore"` and a leading dot directory is blocked unless configured.
- `app.listen` callback receives an error argument if listening fails (before, the error was an event only).
- Promise-aware `Router.param`.
- Requires Node 18+.

### 11.6 Check which version is running

```js
import { createRequire } from 'node:module';
const { version } = createRequire(import.meta.url)('express/package.json');
console.log(version); // 5.1.0
```

### 11.7 Migration approach

1. Upgrade: `npm install express@5`.
2. Run the official codemods: `npx @expressjs/codemod upgrade`.
3. Fix wildcard routes and optional params.
4. Replace `req.param()`, `res.send(status, body)` style calls.
5. Delete try/catch wrappers and `express-async-errors` (optional, they still work).
6. Re-test anything relying on `req.query` nested parsing or `req.body` being `{}`.

These notes show Express 5 syntax by default and flag Express 4 differences where they matter.

## 12. The app Object and Settings

`app.set(name, value)` and `app.get(name)` manage settings. (Note `app.get` with a single string argument reads a setting; with a path and handler it defines a route.)

```js
app.set('port', 3000);
console.log(app.get('port')); // 3000
```

Important built-in settings:

| Setting | Default | Meaning |
| --- | --- | --- |
| `env` | `process.env.NODE_ENV` or `'development'` | Environment name |
| `x-powered-by` | `true` | Sends `X-Powered-By: Express` header. Disable in production |
| `trust proxy` | `false` | Trust `X-Forwarded-*` headers (needed behind nginx, load balancers) |
| `etag` | `'weak'` | ETag generation for responses (`false`, `'strong'`, function) |
| `json spaces` | undefined | Pretty-print JSON, e.g. `2` |
| `json replacer` | undefined | Replacer for `JSON.stringify` |
| `query parser` | `'simple'` (v5) | `'simple'`, `'extended'`, `false`, or a function |
| `case sensitive routing` | `false` | `/Foo` vs `/foo` |
| `strict routing` | `false` | `/foo` vs `/foo/` |
| `views` | `process.cwd() + '/views'` | Template directory |
| `view engine` | undefined | Default template engine |
| `subdomain offset` | `2` | For `req.subdomains` |

Typical production tweaks:

```js
app.disable('x-powered-by');        // do not advertise Express
app.set('trust proxy', 1);          // one proxy in front (nginx, Heroku, ALB)
app.set('json spaces', 2);          // dev only: readable JSON
```

Without `trust proxy`, behind a proxy `req.ip` is the proxy's IP and `req.protocol` is always `http`. Setting it wrongly (`true`) lets clients spoof their IP via the `X-Forwarded-For` header, so prefer the exact number of hops.

Other useful app members:

```js
app.locals.siteName = 'My Site';   // available in all templates
app.mountpath;                      // where a sub-app is mounted
app.enable('x'); app.enabled('x');  // boolean helpers
app.disable('x'); app.disabled('x');
```

## 13. Starting and Stopping the Server Properly

### Handle listen errors

```js
const server = app.listen(PORT, (err) => {
  if (err) {
    console.error('Failed to start', err);
    process.exit(1);
  }
  console.log(`Listening on ${PORT}`);
});

server.on('error', (err) => {
  if (err.code === 'EADDRINUSE') {
    console.error(`Port ${PORT} is already in use`);
  }
  process.exit(1);
});
```

`EADDRINUSE` is the classic "Error: listen EADDRINUSE: address already in use :::3000". Another process (often your previous dev server) holds the port. Find it:

```bash
lsof -i :3000
kill <PID>
```

### Graceful shutdown

When you deploy, the platform sends `SIGTERM`. A good server stops accepting new connections, finishes in-flight requests, closes DB pools, then exits.

```js
const server = app.listen(PORT);

function shutdown(signal) {
  console.log(`${signal} received, closing server`);
  server.close((err) => {
    if (err) {
      console.error(err);
      process.exit(1);
    }
    // close db connections here
    process.exit(0);
  });

  // force exit if connections hang
  setTimeout(() => process.exit(1), 10_000).unref();
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

Node 19+ closes idle keep-alive connections on `server.close()`. For stubborn ones use `server.closeIdleConnections()` or `server.closeAllConnections()`.

### Server timeouts

```js
server.keepAliveTimeout = 65_000;  // slightly above typical load balancer idle timeout (60s)
server.headersTimeout = 66_000;    // must be greater than keepAliveTimeout
server.requestTimeout = 30_000;    // max time to receive the whole request
```

These avoid mysterious 502 errors from load balancers that reuse connections your server has already closed.

## 14. Separating app from server

Export the app without calling `listen`. Benefits:

- Tests can import `app` and call it without opening a port.
- You can start the server in different ways (cluster, serverless).

```js
// src/app.js
import express from 'express';
export const app = express();
app.get('/ping', (req, res) => res.send('pong'));
```

```js
// src/server.js
import { app } from './app.js';
app.listen(3000);
```

Testing with the built-in Node test runner and `fetch`:

```js
// test/ping.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { app } from '../src/app.js';

test('GET /ping', async () => {
  const server = app.listen(0); // port 0 = random free port
  const { port } = server.address();

  const res = await fetch(`http://localhost:${port}/ping`);
  assert.equal(res.status, 200);
  assert.equal(await res.text(), 'pong');

  server.close();
});
```

```bash
node --test
# ok 1 - GET /ping
```

## 15. Common Mistakes

| Mistake | Symptom | Fix |
| --- | --- | --- |
| Forgot `"type": "module"` while using `import` | `SyntaxError: Cannot use import statement outside a module` | Add the field or use `.mjs` |
| Missing `.js` in relative ESM import | `ERR_MODULE_NOT_FOUND` | `import './app.js'` |
| `require` in ESM file | `ReferenceError: require is not defined` | Use `import` or `createRequire` |
| Handler never responds | Browser/curl hangs | Always `res.send`/`json`/`end` or call `next()` |
| Sending twice | `ERR_HTTP_HEADERS_SENT` | `return res.json(...)` after sending, avoid double response |
| `req.body` undefined | `TypeError: Cannot destructure property` | Add `app.use(express.json())` before routes |
| Wildcard `*` route in v5 | `PathError: Missing parameter name` | Use `/*splat` |
| Port in use | `EADDRINUSE` | Kill old process or change port |
| `.env` committed | Secrets leaked | `.gitignore`, rotate keys |
| Leaving `X-Powered-By` | Information disclosure | `app.disable('x-powered-by')` or helmet |
| Calling `listen` inside the module the tests import | Tests hang | Separate app from server |
| String port compared with number | Subtle bugs | `Number(process.env.PORT)` |

Example of the double-send mistake:

```js
app.get('/user/:id', (req, res) => {
  if (!req.params.id) {
    res.status(400).json({ error: 'id required' }); // missing return!
  }
  res.json({ ok: true }); // runs too -> Error [ERR_HTTP_HEADERS_SENT]
});

// fixed
app.get('/user/:id', (req, res) => {
  if (!req.params.id) {
    return res.status(400).json({ error: 'id required' });
  }
  res.json({ ok: true });
});
```

---

## Quick Cheat Sheet

```bash
# setup
npm init -y && npm i express
npm pkg set type=module                       # enable ESM
npm pkg set scripts.dev="node --watch --env-file=.env src/server.js"
npm pkg set scripts.start="node src/server.js"
```

```js
import express from 'express';
const app = express();

app.disable('x-powered-by');
app.set('trust proxy', 1);          // behind one proxy
app.use(express.json());            // parse JSON bodies

app.get('/', (req, res) => res.send('Hello'));
app.get('/api/ping', (req, res) => res.json({ ok: true }));

const server = app.listen(Number(process.env.PORT ?? 3000));
process.on('SIGTERM', () => server.close(() => process.exit(0)));
```

| Need | Use |
| --- | --- |
| Auto restart | `node --watch` or `nodemon` |
| Load `.env` | `node --env-file=.env` or `dotenv` |
| `__dirname` in ESM | `import.meta.dirname` (Node 20.11+) |
| Catch-all route (v5) | `app.use((req,res)=>...)` or `'/*splat'` |
| Optional param (v5) | `'/users{/:id}'` |
| Async error handling | Native in v5, wrapper in v4 |
| Production flag | `NODE_ENV=production` |
| Export app for tests | `export const app = express()` in its own file |

Express 5 reminders: Node 18+, `req.body` can be `undefined`, no `app.del`, no `req.param()`, new path syntax, rejected promises reach the error handler.

## Practice Questions

1. What are the three core things Express adds on top of Node's `http` module?

<details>
<summary>Answer</summary>

Routing (matching method and path to handlers), middleware (a chain of functions that process the request), and response/request helpers (`res.json`, `req.params`, and so on).
</details>

2. What does `app.listen(3000)` do under the hood?

<details>
<summary>Answer</summary>

It calls `http.createServer(app)` and then `server.listen(3000)`, and returns the `http.Server`. `app` is itself a `(req, res, next)` function that Node's HTTP server invokes for every request.
</details>

3. Why should you set `"type": "module"` in `package.json` and what must change in relative imports?

<details>
<summary>Answer</summary>

It makes `.js` files load as ES modules so `import`/`export` and top-level `await` work. In ESM, relative imports must include the file extension, such as `./app.js`.
</details>

4. How do you get `__dirname` in an ES module on Node 22?

<details>
<summary>Answer</summary>

Use `import.meta.dirname` (and `import.meta.filename`), or the older approach `path.dirname(fileURLToPath(import.meta.url))`.
</details>

5. What is the most important behavioral change in Express 5 regarding async handlers?

<details>
<summary>Answer</summary>

If an async handler or middleware throws or returns a rejected promise, Express 5 automatically passes the error to `next(err)`, so it reaches your error-handling middleware. In Express 4 the request would hang unless you caught the error yourself.
</details>

6. Rewrite the Express 4 route `app.get('*', handler)` and `app.get('/users/:id?', handler)` for Express 5.

<details>
<summary>Answer</summary>

`app.get('/*splat', handler)` (or `'/{*splat}'` to also match `/`) and `app.get('/users{/:id}', handler)`.
</details>

7. Why can `const { name } = req.body` crash in Express 5, and how do you prevent it?

<details>
<summary>Answer</summary>

In Express 5 `req.body` is `undefined` when no body parser ran or the request had no body. Register `express.json()` before the routes and/or use `req.body ?? {}`.
</details>

8. What are the benefits of `node --watch` over nodemon, and when might you still use nodemon?

<details>
<summary>Answer</summary>

`node --watch` is built into Node, needs no dependency and no config. Nodemon is still useful for rich configuration (delay, ignore lists, custom exec commands, events) or older Node versions.
</details>

9. Why does `app.set('trust proxy', 1)` matter behind a load balancer?

<details>
<summary>Answer</summary>

Without it, `req.ip` is the proxy's address and `req.protocol` is `http`. With it, Express reads `X-Forwarded-For` and `X-Forwarded-Proto` from the one trusted hop, giving the real client IP and protocol (important for rate limiting and secure cookies). Using the exact hop count prevents spoofing.
</details>

10. Why separate `app.js` from `server.js`, and how do you gracefully shut down?

<details>
<summary>Answer</summary>

Exporting the app without calling `listen` lets tests import it and bind to a random port, and allows different startup strategies. For graceful shutdown, handle `SIGTERM`/`SIGINT`, call `server.close()` to stop accepting new connections and finish in-flight ones, close resources such as DB pools, then exit, with a timeout fallback to force exit.
</details>
