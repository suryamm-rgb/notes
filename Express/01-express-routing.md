# Express Routing

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What is Routing](#1-what-is-routing)
2. [HTTP Methods](#2-http-methods)
3. [Route Paths](#3-route-paths)
4. [Route Parameters](#4-route-parameters)
5. [Query Strings](#5-query-strings)
6. [Wildcards and Regular Expressions](#6-wildcards-and-regular-expressions)
7. [Express 5 Path Syntax](#7-express-5-path-syntax)
8. [Route Handlers and Multiple Callbacks](#8-route-handlers-and-multiple-callbacks)
9. [Route Chaining with app.route](#9-route-chaining-with-approute)
10. [Route Order](#10-route-order)
11. [Handling 404 Not Found](#11-handling-404-not-found)
12. [Route Parameter Middleware with app.param](#12-route-parameter-middleware-with-appparam)
13. [Routing Settings](#13-routing-settings)
14. [Mounting Prefixes and Sub-apps](#14-mounting-prefixes-and-sub-apps)
15. [A Complete CRUD Example](#15-a-complete-crud-example)
16. [Common Mistakes](#16-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

Prerequisite: [00-express-introduction-and-setup.md](./00-express-introduction-and-setup.md) and HTTP basics from `../Node`.

---

## 1. What is Routing

Routing decides **which code runs for which request**. A route is defined by:

- an **HTTP method** (GET, POST, PUT, PATCH, DELETE, ...),
- a **path pattern** (`/users/:id`),
- one or more **handler functions**.

```js
app.METHOD(PATH, HANDLER);
```

```js
import express from 'express';
const app = express();

app.get('/', (req, res) => res.send('home'));
app.post('/users', (req, res) => res.status(201).send('created'));

app.listen(3000);
```

```bash
curl http://localhost:3000/
# home

curl -X POST http://localhost:3000/users -i
# HTTP/1.1 201 Created
# created
```

Express keeps routes in an ordered list. For each request it checks them from top to bottom and runs the first matching handler. If that handler calls `next()`, matching continues.

## 2. HTTP Methods

Express exposes one method per HTTP verb, lowercase.

| Method | Typical meaning | Has body | Idempotent |
| --- | --- | --- | --- |
| `app.get` | Read a resource | No | Yes |
| `app.post` | Create / trigger an action | Yes | No |
| `app.put` | Replace a resource | Yes | Yes |
| `app.patch` | Partially update | Yes | Not guaranteed |
| `app.delete` | Remove | Rare | Yes |
| `app.head` | Like GET without a body | No | Yes |
| `app.options` | Describe allowed methods (CORS preflight) | No | Yes |

```js
app.get('/items',        (req, res) => res.send('list'));
app.post('/items',       (req, res) => res.send('create'));
app.put('/items/1',      (req, res) => res.send('replace'));
app.patch('/items/1',    (req, res) => res.send('update'));
app.delete('/items/1',   (req, res) => res.send('delete'));
```

```bash
curl -X DELETE http://localhost:3000/items/1
# delete
```

### app.all: any method

```js
app.all('/secret', (req, res, next) => {
  console.log(`${req.method} /secret`);
  next(); // continue to later matching routes
});
```

### app.use is not a route

`app.use(path, fn)` mounts **middleware**: it matches any method and any path that **starts with** `path`, and strips the prefix from `req.url` inside the function. `app.get(path, fn)` matches the **whole** path and only for GET. This difference is the source of many bugs.

```js
app.use('/api', (req, res, next) => {
  console.log(req.url);       // '/users' when the request was /api/users
  console.log(req.originalUrl); // '/api/users'
  next();
});
```

### HEAD and OPTIONS automatically

- If you define `app.get('/x')`, Express automatically answers `HEAD /x` with the same headers and no body.
- Express automatically answers `OPTIONS` for a defined path with an `Allow` header.

```bash
curl -i -X OPTIONS http://localhost:3000/items
# HTTP/1.1 204 No Content
# Allow: GET,HEAD,POST
```

### Unsupported methods

If the path matches but the method does not, Express gives a plain 404 by default. Many APIs prefer `405 Method Not Allowed` with an `Allow` header. Do that with `app.route` (section 9) and `.all()` at the end.

### Less common methods

Any method Node knows is supported: `app.copy`, `app.lock`, `app.search`, `app.purge`, and more. A custom method can use the generic `app.METHOD` through `router.route(path)[method]`.

## 3. Route Paths

A path can be a string, a string pattern, an array, or a `RegExp`.

### 3.1 Exact string

```js
app.get('/about', (req, res) => res.send('about'));
```

```bash
curl localhost:3000/about     # about
curl localhost:3000/about/    # about   (trailing slash tolerated by default)
curl localhost:3000/ABOUT     # about   (case-insensitive by default)
curl localhost:3000/about/team # Cannot GET /about/team
```

By default routing is **case-insensitive** and **ignores a trailing slash**. See section 13 to change that.

### 3.2 Array of paths

One handler, several URLs:

```js
app.get(['/home', '/index', '/'], (req, res) => res.send('home page'));
```

### 3.3 Nested static segments

```js
app.get('/api/v1/health', (req, res) => res.json({ ok: true }));
```

### 3.4 RegExp objects

```js
app.get(/.*fly$/, (req, res) => res.send('ends with fly'));
```

```bash
curl localhost:3000/butterfly   # ends with fly
curl localhost:3000/dragonfly   # ends with fly
curl localhost:3000/flyaway     # Cannot GET /flyaway
```

RegExp matching is the same in Express 4 and 5. It is the escape hatch when the string syntax is not enough (see section 6).

### 3.5 Path is only the pathname

The query string is not part of the path match: `/users?role=admin` matches `app.get('/users')`.

## 4. Route Parameters

A segment starting with `:` captures a value into `req.params`.

```js
app.get('/users/:userId', (req, res) => {
  res.json(req.params);
});
```

```bash
curl localhost:3000/users/42
# {"userId":"42"}
```

**Params are always strings.** Convert them yourself:

```js
const id = Number(req.params.userId);
if (!Number.isInteger(id)) return res.status(400).json({ error: 'id must be an integer' });
```

### Multiple params

```js
app.get('/users/:userId/books/:bookId', (req, res) => {
  res.json(req.params);
});
```

```bash
curl localhost:3000/users/34/books/8989
# {"userId":"34","bookId":"8989"}
```

### Params separated by punctuation

The characters `-` and `.` are literal separators, so you can capture parts of a segment:

```js
app.get('/flights/:from-:to', (req, res) => res.json(req.params));
app.get('/files/:name.:ext', (req, res) => res.json(req.params));
```

```bash
curl localhost:3000/flights/LAX-SFO
# {"from":"LAX","to":"SFO"}

curl localhost:3000/files/report.pdf
# {"name":"report","ext":"pdf"}
```

### A param matches one segment only

`:id` matches characters up to the next `/`. `/users/1/2` does not match `/users/:id`.

### Params are URL-decoded

`/users/john%20doe` gives `req.params.userId === 'john doe'`. Malformed encodings like `%E0%A4%A` cause a 400 error from Express.

### Restricting params with a regex (Express 4 only)

Express 4 lets you restrict a param inline:

```js
// Express 4 only
app.get('/users/:id(\\d+)', handler);
```

**Express 5 removed this.** Validate inside the handler, or use `app.param`, or use a RegExp route (next sections):

```js
// Express 5: validate manually and fall through with next('route')
app.get('/users/:id', (req, res, next) => {
  if (!/^\d+$/.test(req.params.id)) return next('route');
  res.send(`user ${req.params.id}`);
});
app.get('/users/me', (req, res) => res.send('current user'));
```

### Optional params

```js
// Express 4: '/users/:id?'
// Express 5: braces
app.get('/users{/:id}', (req, res) => {
  res.json({ id: req.params.id ?? null });
});
```

```bash
curl localhost:3000/users      # {"id":null}
curl localhost:3000/users/7    # {"id":"7"}
```

### req.params is an object with null prototype features

Do not rely on `req.params.hasOwnProperty`. Use `Object.hasOwn(req.params, 'id')`.

## 5. Query Strings

The part after `?` is parsed into `req.query`.

```js
app.get('/search', (req, res) => {
  res.json(req.query);
});
```

```bash
curl 'localhost:3000/search?q=express&page=2'
# {"q":"express","page":"2"}

curl 'localhost:3000/search?tag=a&tag=b'
# {"tag":["a","b"]}
```

Rules:

- Values are **strings** (or arrays of strings when repeated). Never trust the type.
- Missing keys are `undefined`.
- A query string never affects which route matches.

### Safe parsing pattern

```js
app.get('/products', (req, res) => {
  const page  = Math.max(1, Number.parseInt(req.query.page, 10) || 1);
  const limit = Math.min(100, Number.parseInt(req.query.limit, 10) || 20);
  const sort  = ['price', 'name'].includes(req.query.sort) ? req.query.sort : 'name';
  res.json({ page, limit, sort });
});
```

```bash
curl 'localhost:3000/products?page=3&limit=500&sort=hack'
# {"page":3,"limit":100,"sort":"name"}
```

### Query parser setting (important in Express 5)

| Setting value | Parser | `?a[b]=1` becomes |
| --- | --- | --- |
| `'simple'` (Express 5 default) | Node `querystring` | `{"a[b]":"1"}` |
| `'extended'` (Express 4 default) | `qs` library | `{"a":{"b":"1"}}` |
| `false` | disabled | `{}` |
| function | custom | whatever you return |

```js
app.set('query parser', 'extended'); // restore nested object parsing
```

Be aware that `extended` parsing allows attackers to submit objects or arrays where you expected strings (`?name[$ne]=x`). Combined with MongoDB this is the classic NoSQL injection. Always validate types (see the validation note).

### Type confusion example

```js
// ?role=admin&role=user  -> req.query.role === ['admin','user']
if (req.query.role === 'admin') { /* skipped! array !== 'admin' */ }
```

Normalize: `const role = [].concat(req.query.role ?? [])[0];`

## 6. Wildcards and Regular Expressions

### Express 4 string patterns (legacy)

```js
app.get('/ab?cd',   h); // acd, abcd         (? = optional char)
app.get('/ab+cd',   h); // abcd, abbcd       (+ = one or more)
app.get('/ab*cd',   h); // abcd, abXYZcd     (* = anything)
app.get('/ab(cd)?e', h); // abe, abcde       (grouping)
```

These are **removed in Express 5**, where `? + * ( ) [ ]` are reserved characters. Use the replacements below.

### Express 5 replacements

| Express 4 | Express 5 | Matches |
| --- | --- | --- |
| `/ab?cd` | `/a{b}cd` | `acd`, `abcd` |
| `/ab(cd)?e` | `/ab{cd}e` | `abe`, `abcde` |
| `/ab*cd` | RegExp `/^\/ab.*cd$/` | `abcd`, `abXYZcd` |
| `*` | `/*splat` | any path |

Optional parts use braces: `{ ... }` wraps an optional section.

```js
app.get('/a{b}cd', (req, res) => res.send('ok'));    // /acd and /abcd
app.get('/ab{cd}e', (req, res) => res.send('ok'));   // /abe and /abcde
```

### Wildcard (splat) in Express 5

A wildcard must have a **name**: `*name`. It matches one or more segments and returns an **array** of segments in `req.params.name`.

```js
app.get('/files/*filepath', (req, res) => {
  res.json(req.params.filepath);
});
```

```bash
curl localhost:3000/files/docs/2026/report.pdf
# ["docs","2026","report.pdf"]

curl localhost:3000/files
# Cannot GET /files   (needs at least one segment after /files/)
```

To also match zero segments (the bare `/files`), make it optional:

```js
app.get('/files{/*filepath}', (req, res) => {
  res.json({ path: (req.params.filepath ?? []).join('/') });
});
```

```bash
curl localhost:3000/files               # {"path":""}
curl localhost:3000/files/a/b           # {"path":"a/b"}
```

### RegExp routes

For anything the string syntax cannot express, use a RegExp. Capture groups become `req.params[0]`, `req.params[1]`...

```js
app.get(/^\/users\/(\d+)$/, (req, res) => {
  res.json({ id: Number(req.params[0]) });
});
```

```bash
curl localhost:3000/users/42    # {"id":42}
curl localhost:3000/users/abc   # Cannot GET /users/abc
```

Named groups are supported:

```js
app.get(/^\/post\/(?<year>\d{4})\/(?<slug>[\w-]+)$/, (req, res) => {
  res.json(req.params);
});
```

```bash
curl localhost:3000/post/2026/hello-world
# {"year":"2026","slug":"hello-world"}
```

Beware of regexes vulnerable to catastrophic backtracking (ReDoS) when applied to attacker-controlled URLs. Keep patterns simple and anchored.

## 7. Express 5 Path Syntax

Express 5 uses **path-to-regexp v8**. Summary of the grammar:

| Syntax | Meaning | Example | Matches |
| --- | --- | --- | --- |
| `:name` | Named param, one segment | `/users/:id` | `/users/5` |
| `*name` | Wildcard, one or more segments, returns array | `/f/*rest` | `/f/a/b` |
| `{ ... }` | Optional group | `/users{/:id}` | `/users`, `/users/5` |
| `\\` | Escape reserved char | `/a\\(b\\)` | `/a(b)` |
| `"..."` | Quote param names with special chars | `/:"my-param"` | custom |

Reserved characters: `( ) [ ] ? + ! * { } : \`. If you need one literally, escape it with `\\` in a JS string.

```js
app.get('/literal\\?mark', (req, res) => res.send('has a question mark'));
```

Param names must be valid JavaScript identifiers (letters, digits, `_`, `$`), or quoted.

### Things that now throw at startup

```js
app.get('*', h);          // PathError: Missing parameter name at index 1
app.get('/users/:id?', h);// PathError: Unexpected ? 
app.get('/:id(\\d+)', h); // PathError: Unexpected ( 
```

Failing at startup (not at request time) is good: you find mistakes immediately.

### Quick conversion table

| Goal | Express 4 | Express 5 |
| --- | --- | --- |
| Catch-all route | `app.get('*')` | `app.get('/*splat')` |
| Catch-all including `/` | `app.get('*')` | `app.get('/{*splat}')` |
| Optional param | `/:id?` | `{/:id}` |
| Repeated segments | `/:path+` | `/*path` |
| Zero or more segments | `/:path*` | `{/*path}` |
| Param with regex | `/:id(\\d+)` | validate in handler / RegExp route |
| Optional char | `/colou?r` | `/colo{u}r` |

### Handling the dependency difference in shared code

If a library must support both versions, prefer RegExp routes or array paths, which behave identically.

## 8. Route Handlers and Multiple Callbacks

A handler is `(req, res, next) => ...`. You can pass several handlers, as arguments or arrays. They run in order; each must call `next()` to pass control on.

```js
const logIt = (req, res, next) => { console.log('log', req.url); next(); };
const auth  = (req, res, next) => {
  if (req.get('x-token') !== 'secret') return res.status(401).json({ error: 'unauthorized' });
  next();
};

app.get('/admin', logIt, auth, (req, res) => {
  res.send('welcome admin');
});
```

```bash
curl localhost:3000/admin
# {"error":"unauthorized"}

curl -H 'x-token: secret' localhost:3000/admin
# welcome admin
```

Arrays and mixing:

```js
const checks = [logIt, auth];
app.get('/admin/stats', checks, (req, res) => res.json({ users: 10 }));
app.get('/admin/logs', [logIt], auth, (req, res) => res.send('logs'));
```

### next('route') and next()

- `next()` goes to the next handler of the **same route**, or on to the next matching route.
- `next('route')` skips the remaining handlers of the **current route** and goes to the next route that matches. (Only works in handlers attached with `app.METHOD` or `router.METHOD`.)
- `next(err)` (anything else truthy except `'router'`) jumps to error-handling middleware.

```js
app.get('/user/:id',
  (req, res, next) => {
    if (req.params.id === '0') return next('route'); // skip below
    next();
  },
  (req, res) => res.send('regular user'));

app.get('/user/:id', (req, res) => res.send('special: id was 0'));
```

```bash
curl localhost:3000/user/5   # regular user
curl localhost:3000/user/0   # special: id was 0
```

### Async handlers

In Express 5, an `async` handler that throws is forwarded to the error handler automatically.

```js
app.get('/data', async (req, res) => {
  const data = await fetch('https://example.com/api').then((r) => r.json());
  res.json(data);
});
```

In Express 4, wrap in try/catch and call `next(err)`.

## 9. Route Chaining with app.route

When several methods share one path, `app.route(path)` avoids repeating it and avoids typos.

```js
app.route('/books')
  .get((req, res) => res.json([{ id: 1, title: 'Dune' }]))
  .post((req, res) => res.status(201).json({ id: 2 }));

app.route('/books/:id')
  .all((req, res, next) => {
    // runs for every method on this path
    req.bookId = Number(req.params.id);
    next();
  })
  .get((req, res) => res.json({ id: req.bookId }))
  .put((req, res) => res.json({ replaced: req.bookId }))
  .delete((req, res) => res.sendStatus(204));
```

```bash
curl localhost:3000/books
# [{"id":1,"title":"Dune"}]

curl -X DELETE -i localhost:3000/books/9
# HTTP/1.1 204 No Content
```

### 405 Method Not Allowed with route chaining

```js
app.route('/reports')
  .get((req, res) => res.json([]))
  .all((req, res) => {
    res.set('Allow', 'GET').status(405).json({ error: 'Method Not Allowed' });
  });
```

```bash
curl -i -X POST localhost:3000/reports
# HTTP/1.1 405 Method Not Allowed
# Allow: GET
# {"error":"Method Not Allowed"}
```

`.all()` placed **after** the specific methods only runs when none of them matched the method.

## 10. Route Order

Express checks layers in the order they were registered. **First match wins** (unless it calls `next`). Order matters in three situations.

### 10.1 Specific before general

```js
// wrong: the param route swallows /users/me
app.get('/users/:id', (req, res) => res.send(`user ${req.params.id}`));
app.get('/users/me',  (req, res) => res.send('current user'));
```

```bash
curl localhost:3000/users/me
# user me        <- not what you wanted
```

Fix by reordering:

```js
app.get('/users/me',  (req, res) => res.send('current user'));
app.get('/users/:id', (req, res) => res.send(`user ${req.params.id}`));
```

### 10.2 Middleware before the routes it should affect

```js
app.get('/public', (req, res) => res.send('no body parser here'));

app.use(express.json());           // too late for /public

app.post('/data', (req, res) => res.json(req.body)); // parsed
```

A middleware registered after a route only runs for requests that route did not already finish. Place `express.json()`, `cors()`, `helmet()`, and logging at the top.

### 10.3 Catch-all and 404 last

```js
app.get('/', ...);
app.use('/api', apiRouter);
// ... all real routes ...
app.use((req, res) => res.status(404).json({ error: 'Not found' })); // last
app.use(errorHandler); // error middleware after that
```

### Visualizing the stack

```
Request GET /users/me
  1. json parser        (middleware)    -> next()
  2. logger             (middleware)    -> next()
  3. GET /users/me      (route)         -> matches, sends response. STOP.
  4. GET /users/:id     (route)         not reached
  5. 404 handler        (middleware)    not reached
```

### Debugging route order

List registered routes (Express 5):

```js
function listRoutes(app) {
  const out = [];
  const walk = (stack, prefix = '') => {
    for (const layer of stack) {
      if (layer.route) {
        const methods = Object.keys(layer.route.methods).join(',').toUpperCase();
        out.push(`${methods} ${prefix}${layer.route.path}`);
      } else if (layer.name === 'router' && layer.handle.stack) {
        walk(layer.handle.stack, prefix); // prefix detection omitted for brevity
      }
    }
  };
  walk(app.router.stack);
  return out;
}
console.log(listRoutes(app));
```

In Express 5 the main router is at `app.router`; in Express 4 it is `app._router`. These are internals; use them for debugging only.

## 11. Handling 404 Not Found

If no route matches, Express's built-in final handler sends `Cannot GET /path` with status 404 as HTML. Replace it with a catch-all middleware **after all routes**.

```js
// Works the same in Express 4 and 5: no path pattern needed
app.use((req, res) => {
  res.status(404).json({
    error: 'Not Found',
    path: req.originalUrl,
    method: req.method,
  });
});
```

```bash
curl -i localhost:3000/nothing
# HTTP/1.1 404 Not Found
# Content-Type: application/json; charset=utf-8
# {"error":"Not Found","path":"/nothing","method":"GET"}
```

### Content-negotiated 404

```js
app.use((req, res) => {
  res.status(404);
  if (req.accepts('html')) return res.type('html').send('<h1>404 - Page not found</h1>');
  if (req.accepts('json')) return res.json({ error: 'Not found' });
  res.type('txt').send('Not found');
});
```

### 404 as an error (feeds the error handler)

```js
import createError from 'http-errors'; // npm i http-errors

app.use((req, res, next) => next(createError(404, `Cannot ${req.method} ${req.originalUrl}`)));

app.use((err, req, res, next) => {
  res.status(err.status ?? 500).json({ error: err.message });
});
```

### Per-router 404

A 404 handler inside a router only covers that router's prefix:

```js
const api = express.Router();
api.get('/ping', (req, res) => res.send('pong'));
api.use((req, res) => res.status(404).json({ error: 'API route not found' }));
app.use('/api', api);
```

Remember that **a 404 is not an error in Express's eyes**: it is simply the absence of a response. Error handlers are only invoked with `next(err)`, which is why the 404 middleware above is a normal `(req, res)` function.

### Do not reveal too much

In production avoid echoing user input unescaped in HTML 404 pages (XSS). JSON with `res.json` is escaped by serialization; HTML needs proper escaping.

## 12. Route Parameter Middleware with app.param

`app.param(name, fn)` runs once per request for any route that contains that parameter. Great for loading a resource or validating an id in one place.

```js
const users = new Map([['1', { id: '1', name: 'Ada' }], ['2', { id: '2', name: 'Linus' }]]);

app.param('userId', (req, res, next, value) => {
  const user = users.get(value);
  if (!user) return res.status(404).json({ error: `user ${value} not found` });
  req.user = user;
  next();
});

app.get('/users/:userId',        (req, res) => res.json(req.user));
app.get('/users/:userId/posts',  (req, res) => res.json({ owner: req.user.name, posts: [] }));
```

```bash
curl localhost:3000/users/1
# {"id":"1","name":"Ada"}

curl localhost:3000/users/99
# {"error":"user 99 not found"}
```

Notes:

- Callbacks are local to the router or app they are defined on (they do not fire for params in other routers mounted below).
- Called only once per request-response cycle, even if the param appears in multiple matching routes.
- In Express 5 an async param callback that rejects goes to the error handler.
- `app.param(fn)` (custom signature) was removed; use a plain function per name.

## 13. Routing Settings

```js
app.set('case sensitive routing', true);  // /Foo !== /foo
app.set('strict routing', true);          // /foo !== /foo/
```

```bash
# strict routing on
curl localhost:3000/about    # about
curl localhost:3000/about/   # Cannot GET /about/
```

Both default to `false`. For APIs with a canonical URL form, either enable strict routing or redirect:

```js
app.use((req, res, next) => {
  if (req.path.length > 1 && req.path.endsWith('/')) {
    const query = req.url.slice(req.path.length);
    return res.redirect(301, req.path.slice(0, -1) + query);
  }
  next();
});
```

Router-level equivalents are passed as options:

```js
const router = express.Router({ caseSensitive: true, strict: true, mergeParams: true });
```

`mergeParams: true` makes a child router see params from its parent mount path (section 14).

## 14. Mounting Prefixes and Sub-apps

`app.use(prefix, router)` mounts a group of routes under a prefix. Full coverage is in note 07; the essentials here.

```js
const users = express.Router();

users.get('/',    (req, res) => res.json([]));
users.get('/:id', (req, res) => res.json({ id: req.params.id }));

app.use('/api/users', users);
```

```bash
curl localhost:3000/api/users       # []
curl localhost:3000/api/users/9     # {"id":"9"}
```

### Params in the mount path

By default a child router cannot see `:orgId` from the parent. Enable `mergeParams`:

```js
const projects = express.Router({ mergeParams: true });
projects.get('/', (req, res) => res.json({ org: req.params.orgId, projects: [] }));

app.use('/orgs/:orgId/projects', projects);
```

```bash
curl localhost:3000/orgs/acme/projects
# {"org":"acme","projects":[]}
```

### Versioned APIs

```js
app.use('/api/v1', v1Router);
app.use('/api/v2', v2Router);
```

### Skipping out of a whole router

`next('router')` exits the current router and returns to the parent:

```js
const admin = express.Router();
admin.use((req, res, next) => {
  if (!req.get('x-admin')) return next('router'); // leave this router entirely
  next();
});
admin.get('/dashboard', (req, res) => res.send('admin dashboard'));

app.use('/admin', admin);
app.use('/admin', (req, res) => res.status(403).send('forbidden'));
```

## 15. A Complete CRUD Example

An in-memory REST resource using everything so far.

```js
import express from 'express';

const app = express();
app.use(express.json());

let nextId = 3;
const todos = [
  { id: 1, title: 'Learn routing', done: true },
  { id: 2, title: 'Learn middleware', done: false },
];

// list with optional filter + pagination
app.get('/todos', (req, res) => {
  const { done, page = '1', limit = '10' } = req.query;
  let result = todos;
  if (done === 'true' || done === 'false') {
    result = result.filter((t) => t.done === (done === 'true'));
  }
  const p = Math.max(1, Number.parseInt(page, 10) || 1);
  const l = Math.min(50, Number.parseInt(limit, 10) || 10);
  res.json({ page: p, total: result.length, data: result.slice((p - 1) * l, p * l) });
});

// load :id once
app.param('id', (req, res, next, value) => {
  const id = Number(value);
  const todo = todos.find((t) => t.id === id);
  if (!Number.isInteger(id) || !todo) return res.status(404).json({ error: 'todo not found' });
  req.todo = todo;
  next();
});

app.post('/todos', (req, res) => {
  const title = req.body?.title;
  if (typeof title !== 'string' || !title.trim()) {
    return res.status(400).json({ error: 'title is required' });
  }
  const todo = { id: nextId++, title: title.trim(), done: false };
  todos.push(todo);
  res.status(201).location(`/todos/${todo.id}`).json(todo);
});

app.route('/todos/:id')
  .get((req, res) => res.json(req.todo))
  .patch((req, res) => {
    if (typeof req.body?.done === 'boolean') req.todo.done = req.body.done;
    if (typeof req.body?.title === 'string') req.todo.title = req.body.title;
    res.json(req.todo);
  })
  .delete((req, res) => {
    todos.splice(todos.indexOf(req.todo), 1);
    res.sendStatus(204);
  });

app.use((req, res) => res.status(404).json({ error: 'Not Found' }));

app.listen(3000);
```

Try it:

```bash
curl localhost:3000/todos
# {"page":1,"total":2,"data":[{"id":1,"title":"Learn routing","done":true},{"id":2,"title":"Learn middleware","done":false}]}

curl 'localhost:3000/todos?done=false'
# {"page":1,"total":1,"data":[{"id":2,"title":"Learn middleware","done":false}]}

curl -i -X POST localhost:3000/todos -H 'Content-Type: application/json' -d '{"title":"Ship it"}'
# HTTP/1.1 201 Created
# Location: /todos/3
# {"id":3,"title":"Ship it","done":false}

curl -X PATCH localhost:3000/todos/3 -H 'Content-Type: application/json' -d '{"done":true}'
# {"id":3,"title":"Ship it","done":true}

curl -i -X DELETE localhost:3000/todos/3
# HTTP/1.1 204 No Content

curl localhost:3000/todos/3
# {"error":"todo not found"}

curl -X POST localhost:3000/todos -H 'Content-Type: application/json' -d '{}'
# {"error":"title is required"}
```

## 16. Common Mistakes

| Mistake | Result | Fix |
| --- | --- | --- |
| `app.get('*')` in Express 5 | Startup `PathError` | `'/*splat'` or `app.use` |
| `/users/:id?` in Express 5 | Startup `PathError` | `/users{/:id}` |
| `/users/:id` before `/users/me` | `me` captured as id | Put specific routes first |
| Treating `req.params.id` as a number | `'5' + 1 === '51'` | `Number(...)` and validate |
| Reading `req.query.x` as a string only | Array/object injection | Validate type |
| 404 handler placed before routes | Everything 404s | Put it last |
| Using `app.use('/path', fn)` for an exact route | Also matches `/path/anything` | Use `app.get` / `app.all` |
| Forgetting `return` after `res.send` | `ERR_HTTP_HEADERS_SENT` | `return res...` |
| Not registering `express.json()` before routes | `req.body` undefined | Register at top |
| Child router can't read parent params | `undefined` | `Router({ mergeParams: true })` |
| Inline param regex in v5 | `PathError` | Validate manually |

---

## Quick Cheat Sheet

```js
// methods
app.get('/x', h);  app.post('/x', h);  app.put('/x', h);
app.patch('/x', h); app.delete('/x', h); app.all('/x', h);

// params and query
app.get('/users/:id/posts/:postId', (req, res) => req.params); // strings
req.query.q;   // ?q=...

// optional and wildcard (Express 5)
app.get('/users{/:id}', h);
app.get('/files/*path', h);      // req.params.path is an array
app.get('/{*splat}', h);         // everything incl. '/'
app.get(/^\/id\/(\d+)$/, h);     // RegExp, req.params[0]

// several handlers, skip route
app.get('/a', mw1, mw2, final);
next();  next('route');  next('router');  next(err);

// chaining
app.route('/books').get(list).post(create);
app.route('/books/:id').get(one).put(replace).delete(remove);

// param hook
app.param('id', (req, res, next, val) => next());

// settings
app.set('case sensitive routing', true);
app.set('strict routing', true);
app.set('query parser', 'extended');

// 404 last
app.use((req, res) => res.status(404).json({ error: 'Not Found' }));
```

| Concept | Remember |
| --- | --- |
| Order | First match wins; specific before general |
| `app.use` vs `app.get` | prefix match + any method vs exact match + one method |
| Params and query | Always strings, validate |
| 404 | Final `app.use` without error argument |
| 405 | `.route().get(...).all(405 handler)` |
| Express 5 | Named wildcards, `{}` optional, no inline regex |

## Practice Questions

1. Why does `app.get('/users/:id')` registered before `app.get('/users/me')` break the second route?

<details>
<summary>Answer</summary>

Express uses the first matching route. `/users/me` matches `/users/:id` with `id = 'me'`, and that handler sends a response, so the later route is never reached. Register static routes before parameterized ones.
</details>

2. What is the type of `req.params.id` for `/users/42` and how should you handle it?

<details>
<summary>Answer</summary>

It is the string `'42'`. Convert with `Number()` or `parseInt` and validate (for example `Number.isInteger`) before using it.
</details>

3. Convert these Express 4 paths to Express 5: `'*'`, `'/files/:id?'`, `'/:path+'`.

<details>
<summary>Answer</summary>

`'/*splat'` (or `'/{*splat}'`), `'/files{/:id}'`, `'/*path'`.
</details>

4. How do you capture the remaining path segments in Express 5 and what type is the value?

<details>
<summary>Answer</summary>

Use a named wildcard, such as `app.get('/files/*filepath', ...)`. `req.params.filepath` is an array of segments, for example `['docs','a.pdf']`.
</details>

5. What is the difference between `next()`, `next('route')` and `next(err)`?

<details>
<summary>Answer</summary>

`next()` moves to the next handler or matching route. `next('route')` skips the remaining handlers of the current route and continues with the next matching route. `next(err)` skips all normal handlers and goes to the error-handling middleware.
</details>

6. When would you use `app.route('/books/:id')`?

<details>
<summary>Answer</summary>

When multiple HTTP methods share one path. It avoids repeating the path string (fewer typos), lets you share `.all()` logic, and supports a trailing `.all()` to return 405 for unsupported methods.
</details>

7. How do you write a JSON 404 handler and where must it be placed?

<details>
<summary>Answer</summary>

`app.use((req, res) => res.status(404).json({ error: 'Not Found' }))`, placed after all routes and routers but before the error-handling middleware.
</details>

8. What does `app.param('userId', fn)` do and when does it run?

<details>
<summary>Answer</summary>

It registers a callback invoked once per request for any route in that app/router containing `:userId`, before the route handler. It is useful for loading a record or validating the param and attaching the result to `req`.
</details>

9. Why can `req.query.role === 'admin'` be a security bug, and how do you mitigate it?

<details>
<summary>Answer</summary>

Query values can be arrays (`?role=a&role=b`) or objects (with the extended parser), so type and equality checks may not behave as expected, and objects can enable injection attacks. Validate and normalize types (for example with a schema validator) and keep the `simple` query parser unless you need nesting.
</details>

10. Why does a child router not see `:orgId` in `app.use('/orgs/:orgId/projects', projects)` by default and how do you fix it?

<details>
<summary>Answer</summary>

Each router has its own `req.params` scope. Create the child with `express.Router({ mergeParams: true })` so params from the parent mount path are merged into `req.params`.
</details>
