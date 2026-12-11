# Express REST API Design

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What REST Is](#1-what-rest-is)
2. [Resources and Naming](#2-resources-and-naming)
3. [HTTP Methods and CRUD](#3-http-methods-and-crud)
4. [Status Codes for APIs](#4-status-codes-for-apis)
5. [Safety and Idempotency](#5-safety-and-idempotency)
6. [Building a Complete CRUD API](#6-building-a-complete-crud-api)
7. [Request and Response Design](#7-request-and-response-design)
8. [Pagination](#8-pagination)
9. [Filtering, Sorting and Field Selection](#9-filtering-sorting-and-field-selection)
10. [Versioning](#10-versioning)
11. [Error Format](#11-error-format)
12. [Caching and Conditional Requests](#12-caching-and-conditional-requests)
13. [HATEOAS and Hypermedia](#13-hateoas-and-hypermedia)
14. [Security Essentials for APIs](#14-security-essentials-for-apis)
15. [Documenting with OpenAPI and Swagger](#15-documenting-with-openapi-and-swagger)
16. [Long Running Operations and Bulk Actions](#16-long-running-operations-and-bulk-actions)
17. [Common Mistakes](#17-common-mistakes)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. What REST Is

**REST** (Representational State Transfer) is an architectural style for networked APIs, described by Roy Fielding in 2000. A "RESTful" API exposes **resources** (things) identified by URLs and manipulated through standard HTTP methods, exchanging **representations** (usually JSON).

### The constraints

| Constraint            | Meaning                                                                              |
| --------------------- | ------------------------------------------------------------------------------------ |
| Client-server         | UI and data storage concerns are separated                                           |
| Stateless             | Each request carries everything needed (auth token, params); no server session memory |
| Cacheable             | Responses declare whether they can be cached                                         |
| Uniform interface     | Resource URLs, standard methods, self-descriptive messages, hypermedia               |
| Layered system        | Proxies, gateways and CDNs can sit between client and server transparently           |
| Code on demand        | (optional) server can send executable code                                           |

In everyday practice, "REST API" means: JSON over HTTP, nouns in URLs, verbs as HTTP methods, meaningful status codes, and statelessness. Fully hypermedia-driven REST is rarer (see section 13).

### Statelessness in practice

Instead of a server-side session, the client sends a token with every request:

```bash
curl -H 'Authorization: Bearer eyJhbGciOi...' https://api.example.com/v1/orders
```

Any server instance can answer, so you can scale horizontally behind a load balancer.

### A Richardson maturity view

- Level 0: one URL, one method, everything is an RPC call.
- Level 1: multiple resource URLs.
- Level 2: correct HTTP verbs and status codes. **Most good APIs stop here.**
- Level 3: hypermedia controls (HATEOAS).

---

## 2. Resources and Naming

A **resource** is any noun your API cares about: a user, an order, a product. A resource has an identifier and a URL.

### Naming rules

1. **Use nouns, not verbs.** The HTTP method is the verb.
2. **Use plural nouns** for collections: `/users`, `/orders`.
3. **Use lowercase and hyphens** for multi-word names: `/order-items`, not `/orderItems` or `/Order_Items`.
4. **Identify instances by ID in the path:** `/users/42`.
5. **Express hierarchy with nesting** but keep it shallow: `/users/42/orders`.
6. **No file extensions or trailing slashes** in URLs. Use the `Accept` header for format.
7. **Query string for filters, sort, pagination**, not path segments.

| Bad                              | Good                                       |
| -------------------------------- | ------------------------------------------ |
| `GET /getUsers`                  | `GET /users`                               |
| `POST /createUser`               | `POST /users`                              |
| `GET /user/42`                   | `GET /users/42`                            |
| `DELETE /deleteUser?id=42`       | `DELETE /users/42`                         |
| `GET /users/42/getOrders`        | `GET /users/42/orders`                     |
| `GET /users.json`                | `GET /users` with `Accept: application/json` |
| `GET /orders/byStatus/shipped`   | `GET /orders?status=shipped`               |

### Collections and items

```
/users              the collection of users
/users/42           one user
/users/42/orders    orders belonging to user 42
/orders/1001        one order (also addressable directly)
/orders/1001/items  line items of that order
```

### Actions that do not fit CRUD

Sometimes an operation is not a simple state change: "send password reset", "cancel order", "publish article". Options:

1. **Model it as a sub-resource or state change** (preferred):
   ```
   POST /orders/1001/cancellation      creates a cancellation
   PUT  /articles/7/publication        set published state
   PATCH /articles/7  { "status": "published" }
   ```
2. **Use a controller-style endpoint with a verb** when nothing else is natural:
   ```
   POST /users/42/send-password-reset
   POST /auth/login
   POST /orders/1001/refund
   ```

Be pragmatic: a clear verb endpoint beats a contorted noun.

### IDs

- Use opaque, non-guessable IDs where enumeration is a concern (UUID v4/v7, ULID, nanoid). Sequential ints leak counts and invite scraping.
- Treat IDs as strings in the API contract even if the database uses integers.
- Never expose internal database details in URLs.

### Express route skeleton following these rules

```js
router.get('/users', listUsers);
router.post('/users', createUser);
router.get('/users/:id', getUser);
router.put('/users/:id', replaceUser);
router.patch('/users/:id', updateUser);
router.delete('/users/:id', deleteUser);
router.get('/users/:id/orders', listUserOrders);
```

---

## 3. HTTP Methods and CRUD

| Method  | CRUD       | Typical use                               | Has body (request) | Safe | Idempotent |
| ------- | ---------- | ----------------------------------------- | ------------------ | ---- | ---------- |
| GET     | Read       | Retrieve a resource or collection         | No                 | Yes  | Yes        |
| POST    | Create     | Create in a collection, or trigger action | Yes                | No   | No         |
| PUT     | Replace    | Replace the entire resource (or create at known URL) | Yes     | No   | Yes        |
| PATCH   | Update     | Partially modify a resource               | Yes                | No   | Not guaranteed |
| DELETE  | Delete     | Remove a resource                         | Usually no         | No   | Yes        |
| HEAD    | Read meta  | Same as GET without a body                | No                 | Yes  | Yes        |
| OPTIONS | Discovery  | Allowed methods, CORS preflight           | No                 | Yes  | Yes        |

### GET

Never changes server state. Cacheable. Parameters go in the URL.

```bash
curl localhost:3000/api/v1/users/1
# {"id":"1","name":"Asha","email":"asha@example.com"}
```

### POST

Creates a new resource under a collection; the server assigns the ID. Return `201 Created` with a `Location` header and the created representation.

```bash
curl -i -X POST localhost:3000/api/v1/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"Ravi","email":"ravi@example.com"}'
# HTTP/1.1 201 Created
# Location: /api/v1/users/2
# {"id":"2","name":"Ravi","email":"ravi@example.com"}
```

### PUT versus PATCH

- **PUT** replaces the whole resource. Fields you omit are reset or removed. Send the full representation.
- **PATCH** applies partial changes. Send only changed fields (simple merge) or a patch document (JSON Patch RFC 6902, JSON Merge Patch RFC 7396).

```bash
curl -X PUT localhost:3000/api/v1/users/2 -H 'Content-Type: application/json' \
  -d '{"name":"Ravi K","email":"ravi@example.com"}'
# {"id":"2","name":"Ravi K","email":"ravi@example.com"}

curl -X PATCH localhost:3000/api/v1/users/2 -H 'Content-Type: application/json' \
  -d '{"name":"Ravi Kumar"}'
# {"id":"2","name":"Ravi Kumar","email":"ravi@example.com"}
```

### DELETE

Removes the resource. Return `204 No Content` (or `200` with a body). Repeating the delete returns `404` (the state is the same: it is gone), and is still considered idempotent.

```bash
curl -i -X DELETE localhost:3000/api/v1/users/2
# HTTP/1.1 204 No Content
```

### OPTIONS and HEAD in Express

Express answers `HEAD` using your `GET` handlers automatically and `OPTIONS` with an `Allow` header listing the methods registered for the path.

```bash
curl -i -X OPTIONS localhost:3000/api/v1/users
# HTTP/1.1 200 OK
# Allow: GET,HEAD,POST
```

### Method override and tunneling

Avoid tunneling everything through POST. If clients (old browsers/forms) cannot send PUT/DELETE, use `method-override` as a bridge rather than designing your API around it.

---

## 4. Status Codes for APIs

Use the status line to communicate the outcome; the body adds details.

### Success (2xx)

| Code | Name         | Use                                                                 |
| ---- | ------------ | ------------------------------------------------------------------- |
| 200  | OK           | Successful GET, PUT, PATCH, or action with a response body          |
| 201  | Created      | POST created a resource; include `Location`                         |
| 202  | Accepted     | Request accepted for asynchronous processing                        |
| 204  | No Content   | Success with no body (DELETE, PUT/PATCH when not returning entity)  |

### Redirection (3xx)

| Code | Use                                                    |
| ---- | ------------------------------------------------------ |
| 301  | Resource moved permanently (old URL scheme)            |
| 304  | Not Modified (conditional GET matched ETag)            |
| 307/308 | Temporary/permanent redirect that preserves the method |

### Client errors (4xx)

| Code | Name                    | Use                                                   |
| ---- | ----------------------- | ----------------------------------------------------- |
| 400  | Bad Request             | Malformed request, invalid JSON, invalid query params |
| 401  | Unauthorized            | Authentication missing/invalid                        |
| 403  | Forbidden               | Authenticated but not permitted                       |
| 404  | Not Found               | Resource does not exist                               |
| 405  | Method Not Allowed      | Wrong method for the path (send `Allow`)              |
| 406  | Not Acceptable          | Cannot produce the requested `Accept` type            |
| 409  | Conflict                | Duplicate, version conflict, invalid state transition |
| 410  | Gone                    | Deliberately removed permanently                      |
| 412  | Precondition Failed     | `If-Match` ETag did not match                         |
| 415  | Unsupported Media Type  | Wrong `Content-Type`                                  |
| 422  | Unprocessable Content   | Well-formed but semantically invalid data             |
| 428  | Precondition Required   | Server requires conditional request                   |
| 429  | Too Many Requests       | Rate limited                                          |

### Server errors (5xx)

| Code | Use                                                         |
| ---- | ----------------------------------------------------------- |
| 500  | Unexpected failure                                          |
| 501  | Not implemented                                             |
| 502  | Bad upstream response                                       |
| 503  | Temporarily unavailable (maintenance/overload), `Retry-After` |
| 504  | Upstream timeout                                            |

### Decision hints

- **400 vs 422**: pick one convention for validation errors and apply it everywhere. Many APIs use 400 for malformed syntax and 422 for validation; others use 400 for both.
- **401 vs 403**: 401 means "I do not know who you are"; 403 means "I know, and the answer is no".
- **404 for hidden resources**: if the user may not even know it exists, return 404 not 403.
- **PUT/PATCH success**: 200 with the updated resource is friendly; 204 is acceptable.
- **POST that is not creation** (search, trigger): 200 or 202.
- **Never** return 200 with an error payload.

---

## 5. Safety and Idempotency

### Definitions

- **Safe** method: does not modify server state (GET, HEAD, OPTIONS). Clients, crawlers and prefetchers may call them freely.
- **Idempotent** method: making the same request N times leaves the server in the same state as making it once (GET, PUT, DELETE, HEAD, OPTIONS). The response may differ (DELETE: 204 then 404).

Why it matters: networks fail. If a client gets a timeout it does not know if the request succeeded. For idempotent methods it can safely **retry**. For POST, retrying may create duplicates.

### Examples

```
PUT /users/5 {"name":"A"}     x3  -> same final state       idempotent
DELETE /users/5               x3  -> deleted (404 after first)   idempotent
POST /orders {...}            x3  -> three orders           NOT idempotent
PATCH /counter {"op":"inc"}   x3  -> incremented thrice     not idempotent
PATCH /users/5 {"name":"A"}   x3  -> same state             idempotent in practice
```

### Making POST safe to retry: Idempotency-Key

Payment APIs (Stripe style) let clients send a unique key; the server stores the first result and replays it for repeats.

```js
// middleware/idempotency.js
const store = new Map();   // use Redis with a TTL in production

export function idempotency(ttlMs = 24 * 60 * 60 * 1000) {
  return async (req, res, next) => {
    const key = req.get('Idempotency-Key');
    if (!key) return next();

    const scope = `${req.user?.id ?? 'anon'}:${req.method}:${req.originalUrl}:${key}`;
    const cached = store.get(scope);

    if (cached?.status === 'done') {
      res.set('Idempotent-Replayed', 'true');
      return res.status(cached.statusCode).json(cached.body);
    }
    if (cached?.status === 'processing') {
      return res.status(409).json({ error: { code: 'REQUEST_IN_PROGRESS', message: 'Original request still processing' } });
    }

    store.set(scope, { status: 'processing' });
    setTimeout(() => store.delete(scope), ttlMs).unref();

    const originalJson = res.json.bind(res);
    res.json = (body) => {
      store.set(scope, { status: 'done', statusCode: res.statusCode, body });
      return originalJson(body);
    };
    next();
  };
}
```

```js
router.post('/payments', idempotency(), createPayment);
```

```bash
curl -i -X POST localhost:3000/api/v1/payments \
  -H 'Idempotency-Key: 7c9e6679-7425-40de-944b-e07fc1f90ae7' \
  -H 'Content-Type: application/json' -d '{"amount":500,"currency":"USD"}'
# HTTP/1.1 201 Created
# {"id":"pay_1","amount":500,"currency":"USD"}

# same request again:
# HTTP/1.1 201 Created
# Idempotent-Replayed: true
# {"id":"pay_1","amount":500,"currency":"USD"}     (no second payment)
```

A production version must store the key atomically (for example Redis `SET NX`) and also compare the request body hash to reject reuse of a key with different data (422).

### Optimistic concurrency with ETag and If-Match

Prevent lost updates when two clients edit the same resource:

```js
router.put('/documents/:id', async (req, res) => {
  const doc = await docs.find(req.params.id);
  if (!doc) throw new NotFoundError('Document');

  const ifMatch = req.get('If-Match');
  if (!ifMatch) return res.status(428).json({ error: { code: 'PRECONDITION_REQUIRED', message: 'If-Match header required' } });
  if (ifMatch !== `"${doc.version}"`) return res.status(412).json({ error: { code: 'VERSION_CONFLICT', message: 'Document changed' } });

  const updated = await docs.update(doc.id, { ...req.body, version: doc.version + 1 });
  res.set('ETag', `"${updated.version}"`).json(updated);
});
```

```bash
curl -i localhost:3000/api/v1/documents/9
# ETag: "3"

curl -i -X PUT localhost:3000/api/v1/documents/9 -H 'If-Match: "2"' \
  -H 'Content-Type: application/json' -d '{"title":"New"}'
# HTTP/1.1 412 Precondition Failed
```

---

## 6. Building a Complete CRUD API

A small, runnable books API in a single file to see all the pieces. Express 5, Node 22, ESM. (Real projects split this per the router and structure note.)

```js
// server.js
import express from 'express';
import { randomUUID } from 'node:crypto';

const app = express();
app.use(express.json());

// ---- in-memory store ----
const books = new Map();

const toBook = (b) => ({ id: b.id, title: b.title, author: b.author, year: b.year,
                         createdAt: b.createdAt, updatedAt: b.updatedAt });

// ---- errors ----
class HttpError extends Error {
  constructor(status, code, message, details) {
    super(message);
    Object.assign(this, { status, code, details });
  }
}

// ---- routes ----
const router = express.Router();

router.get('/books', (req, res) => {
  res.json({ data: [...books.values()].map(toBook) });
});

router.post('/books', (req, res) => {
  const { title, author, year } = req.body ?? {};
  if (typeof title !== 'string' || !title.trim()) {
    throw new HttpError(422, 'VALIDATION_ERROR', 'title is required', [{ field: 'title', message: 'Required' }]);
  }
  const now = new Date().toISOString();
  const book = { id: randomUUID(), title: title.trim(), author, year, createdAt: now, updatedAt: now };
  books.set(book.id, book);
  res.status(201).location(`/api/v1/books/${book.id}`).json(toBook(book));
});

router.get('/books/:id', (req, res) => {
  const book = books.get(req.params.id);
  if (!book) throw new HttpError(404, 'NOT_FOUND', 'Book not found');
  res.json(toBook(book));
});

router.put('/books/:id', (req, res) => {
  const existing = books.get(req.params.id);
  if (!existing) throw new HttpError(404, 'NOT_FOUND', 'Book not found');
  const { title, author, year } = req.body ?? {};
  if (typeof title !== 'string' || !title.trim()) {
    throw new HttpError(422, 'VALIDATION_ERROR', 'title is required');
  }
  const updated = { ...existing, title, author, year, updatedAt: new Date().toISOString() };
  books.set(existing.id, updated);
  res.json(toBook(updated));
});

router.patch('/books/:id', (req, res) => {
  const existing = books.get(req.params.id);
  if (!existing) throw new HttpError(404, 'NOT_FOUND', 'Book not found');
  const allowed = ['title', 'author', 'year'];
  const patch = Object.fromEntries(Object.entries(req.body ?? {}).filter(([k]) => allowed.includes(k)));
  const updated = { ...existing, ...patch, updatedAt: new Date().toISOString() };
  books.set(existing.id, updated);
  res.json(toBook(updated));
});

router.delete('/books/:id', (req, res) => {
  if (!books.delete(req.params.id)) throw new HttpError(404, 'NOT_FOUND', 'Book not found');
  res.status(204).end();
});

app.use('/api/v1', router);

// ---- 404 and error handler ----
app.use((req, res, next) => next(new HttpError(404, 'NOT_FOUND', `Route ${req.method} ${req.originalUrl} not found`)));

app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  const status = err.status ?? 500;
  res.status(status).json({
    error: {
      code: err.code ?? 'INTERNAL_ERROR',
      message: status >= 500 ? 'Internal Server Error' : err.message,
      ...(err.details && { details: err.details }),
    },
  });
});

app.listen(3000, () => console.log('http://localhost:3000'));
```

### Walkthrough

```bash
# create
curl -i -X POST localhost:3000/api/v1/books -H 'Content-Type: application/json' \
  -d '{"title":"Dune","author":"Frank Herbert","year":1965}'
# HTTP/1.1 201 Created
# Location: /api/v1/books/5f6e7c0a-6a41-4d8e-9d6e-1d7f8e0f4c11
# {"id":"5f6e7c0a-...","title":"Dune","author":"Frank Herbert","year":1965,"createdAt":"...","updatedAt":"..."}

# list
curl localhost:3000/api/v1/books
# {"data":[{"id":"5f6e7c0a-...","title":"Dune", ...}]}

# partial update
curl -X PATCH localhost:3000/api/v1/books/5f6e7c0a-... -H 'Content-Type: application/json' -d '{"year":1966}'
# {"id":"5f6e7c0a-...","title":"Dune","author":"Frank Herbert","year":1966, ...}

# validation error
curl -i -X POST localhost:3000/api/v1/books -H 'Content-Type: application/json' -d '{"author":"X"}'
# HTTP/1.1 422 Unprocessable Content
# {"error":{"code":"VALIDATION_ERROR","message":"title is required","details":[{"field":"title","message":"Required"}]}}

# delete then get
curl -i -X DELETE localhost:3000/api/v1/books/5f6e7c0a-...
# HTTP/1.1 204 No Content
curl -i localhost:3000/api/v1/books/5f6e7c0a-...
# HTTP/1.1 404 Not Found
# {"error":{"code":"NOT_FOUND","message":"Book not found"}}
```

---

## 7. Request and Response Design

### Content negotiation

- Clients send `Content-Type` for the body they send and `Accept` for what they want back.
- Express helpers: `req.is('json')`, `req.accepts(['json', 'html'])`, `res.format()`.
- Return `415` for unsupported request types and `406` when you cannot satisfy `Accept`.

```js
app.use('/api', (req, res, next) => {
  if (['POST', 'PUT', 'PATCH'].includes(req.method) && req.get('Content-Length') !== '0' && !req.is('application/json')) {
    return res.status(415).json({ error: { code: 'UNSUPPORTED_MEDIA_TYPE', message: 'Use application/json' } });
  }
  next();
});
```

### Response envelope or not

Two common styles:

```json
// A. bare resource (simple, common)
{ "id": "1", "name": "Asha" }

// B. envelope with metadata (useful for collections)
{ "data": [ { "id": "1" } ], "meta": { "page": 1, "total": 42 }, "links": { "next": "/users?page=2" } }
```

Recommendation: bare objects for single resources, an envelope with `data`/`meta`/`links` for collections. Whatever you choose, be consistent.

### JSON conventions

- Use `camelCase` keys (matches JavaScript) or `snake_case`; pick one.
- Dates in ISO 8601 UTC: `"2026-12-11T10:30:00Z"`.
- Money as integer minor units (`amountCents: 1999`) plus `currency`, never floats.
- Booleans are `true`/`false`, not `"yes"`. Use `null` explicitly for unknown values.
- Use strings for large integers (JavaScript loses precision above 2^53).
- Do not expose internal fields (`passwordHash`, `__v`, `_id` leaking Mongo details).
- Empty collections: `[]`, not `null` and not 404.

### Setting response headers

```js
res.status(201)
   .location(`/api/v1/books/${book.id}`)       // where the new resource lives
   .set('Cache-Control', 'no-store')
   .json(toBook(book));
```

### Express settings for APIs

```js
app.set('json spaces', process.env.NODE_ENV === 'production' ? 0 : 2);   // pretty print in dev
app.set('etag', 'strong');
app.disable('x-powered-by');
```

### Large and streaming responses

```js
import { pipeline } from 'node:stream/promises';

router.get('/exports/users.ndjson', async (req, res) => {
  res.type('application/x-ndjson');
  for await (const row of db.stream('SELECT * FROM users')) {
    if (!res.write(JSON.stringify(row) + '\n')) {
      await new Promise((r) => res.once('drain', r));   // respect backpressure
    }
  }
  res.end();
});
```

---

## 8. Pagination

Never return an unbounded list. Pagination keeps responses fast and protects the server.

### Offset (page) pagination

Simplest. Query: `?page=2&limit=20` or `?offset=20&limit=20`.

```js
router.get('/books', async (req, res) => {
  const page = Math.max(1, Number.parseInt(req.query.page, 10) || 1);
  const limit = Math.min(100, Math.max(1, Number.parseInt(req.query.limit, 10) || 20));   // cap!
  const offset = (page - 1) * limit;

  const [items, total] = await Promise.all([
    db.books.list({ limit, offset }),
    db.books.count(),
  ]);

  const totalPages = Math.ceil(total / limit);
  const base = `${req.baseUrl}${req.path}`;

  res.set('X-Total-Count', String(total)).json({
    data: items,
    meta: { page, limit, total, totalPages },
    links: {
      self: `${base}?page=${page}&limit=${limit}`,
      first: `${base}?page=1&limit=${limit}`,
      prev: page > 1 ? `${base}?page=${page - 1}&limit=${limit}` : null,
      next: page < totalPages ? `${base}?page=${page + 1}&limit=${limit}` : null,
      last: `${base}?page=${totalPages}&limit=${limit}`,
    },
  });
});
```

```bash
curl 'localhost:3000/api/v1/books?page=2&limit=2'
# {"data":[{"id":"3",...},{"id":"4",...}],
#  "meta":{"page":2,"limit":2,"total":5,"totalPages":3},
#  "links":{"self":"/api/v1/books?page=2&limit=2","first":"/api/v1/books?page=1&limit=2",
#           "prev":"/api/v1/books?page=1&limit=2","next":"/api/v1/books?page=3&limit=2","last":"/api/v1/books?page=3&limit=2"}}
```

Pros: easy, supports jumping to any page. Cons: `OFFSET N` gets slow for large N (database scans and discards rows), and results can shift (duplicates or skipped items) when rows are inserted during paging.

### Cursor (keyset) pagination

Query: `?limit=20&after=<cursor>`. The cursor encodes the last item's sort key. Fast at any depth and stable under concurrent inserts.

```js
router.get('/events', async (req, res) => {
  const limit = Math.min(100, Number(req.query.limit) || 20);
  const after = req.query.after
    ? JSON.parse(Buffer.from(String(req.query.after), 'base64url').toString())
    : null;

  // WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT limit+1
  const rows = await db.events.listAfter(after, limit + 1);

  const hasMore = rows.length > limit;
  const items = hasMore ? rows.slice(0, limit) : rows;
  const last = items.at(-1);
  const nextCursor = hasMore
    ? Buffer.from(JSON.stringify({ createdAt: last.createdAt, id: last.id })).toString('base64url')
    : null;

  res.json({ data: items, meta: { limit, hasMore }, links: { next: nextCursor && `/events?limit=${limit}&after=${nextCursor}` } });
});
```

SQL for the keyset condition:

```sql
SELECT * FROM events
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 21;
```

Fetching `limit + 1` rows is a neat trick to know whether another page exists without a COUNT query. The sort must be deterministic: always add a unique tiebreaker (id).

### Choosing

| Need                              | Choose                |
| --------------------------------- | --------------------- |
| Admin tables with page numbers    | Offset                |
| Feeds, timelines, infinite scroll | Cursor                |
| Huge datasets                     | Cursor                |
| Total counts displayed            | Offset (count is costly on big tables; consider estimates) |

### The Link header (RFC 8288)

Some APIs (GitHub) put navigation in the `Link` header:

```js
res.links({
  next: `${base}?page=${page + 1}`,
  last: `${base}?page=${totalPages}`,
});
// Link: </books?page=3>; rel="next", </books?page=9>; rel="last"
```

Express has `res.links()` built in.

---

## 9. Filtering, Sorting and Field Selection

All go in the query string and apply to collection GETs.

### Filtering

```
GET /books?author=Herbert
GET /books?year=1965
GET /books?year[gte]=1960&year[lte]=1970
GET /books?status=published,draft         (comma list = OR)
GET /books?q=dune                         (free text search)
GET /books?createdAfter=2026-01-01
```

Express parses nested query strings. In Express 5 the default query parser is `simple` (Node's `querystring`), so `year[gte]=1960` is **not** turned into an object. To get nested parsing back:

```js
app.set('query parser', 'extended');   // uses qs; Express 4 default
```

Safer approach: whitelist allowed filter fields explicitly and validate their types (see the validation note).

```js
const FILTERABLE = new Set(['author', 'year', 'status']);

function buildFilters(query) {
  const filters = {};
  for (const [key, value] of Object.entries(query)) {
    if (FILTERABLE.has(key)) filters[key] = value;
  }
  return filters;
}
```

Never pass `req.query` straight into a database query: attackers can inject operators (for example `?role[$ne]=x` in MongoDB) or unsupported columns.

### Sorting

Convention: `sort=field` ascending, `sort=-field` descending, comma separated.

```
GET /books?sort=-year,title
```

```js
const SORTABLE = { title: 'title', year: 'year', created: 'created_at' };

function parseSort(sortParam = '-created') {
  return String(sortParam).split(',').map((token) => {
    const desc = token.startsWith('-');
    const field = desc ? token.slice(1) : token;
    const column = SORTABLE[field];
    if (!column) throw new BadRequestError(`Cannot sort by "${field}"`);
    return `${column} ${desc ? 'DESC' : 'ASC'}`;      // column from whitelist, safe to interpolate
  }).join(', ');
}
// parseSort('-year,title') -> 'year DESC, title ASC'
```

Never interpolate raw user input into `ORDER BY`; map through a whitelist.

### Field selection (sparse fieldsets)

```
GET /books?fields=id,title,author
```

```js
function pick(obj, fields) {
  if (!fields) return obj;
  const set = new Set(String(fields).split(','));
  return Object.fromEntries(Object.entries(obj).filter(([k]) => set.has(k)));
}

res.json({ data: items.map((b) => pick(b, req.query.fields)) });
```

### Expanding related resources

```
GET /orders/1001?expand=customer,items
```

Gives clients one round trip instead of several, at the cost of more complex server code. Limit depth and whitelist expandable relations.

### Searching

For small data, `ILIKE` queries. For real search use PostgreSQL full-text search, OpenSearch/Elasticsearch, Meilisearch or Typesense; expose `GET /search?q=` or `GET /books?q=`.

### Combined example

```bash
curl 'localhost:3000/api/v1/books?author=Herbert&sort=-year&fields=id,title,year&limit=2'
# {"data":[{"id":"7","title":"Children of Dune","year":1976},{"id":"6","title":"Dune Messiah","year":1969}],
#  "meta":{"page":1,"limit":2,"total":3,"totalPages":2}}
```

---

## 10. Versioning

APIs evolve. Versioning lets you introduce breaking changes without breaking existing clients.

### What is a breaking change

- Removing or renaming a field or endpoint.
- Changing a field's type or meaning.
- Adding a required request parameter.
- Changing status codes or error shapes that clients depend on.

Non-breaking (backward compatible): adding optional fields, new endpoints, new optional query parameters. Clients must be written to ignore unknown fields (the robustness principle).

### Strategies

| Strategy              | Example                                           | Pros                         | Cons                          |
| --------------------- | ------------------------------------------------- | ---------------------------- | ----------------------------- |
| URI path              | `/api/v1/users`                                   | Obvious, cacheable, simple   | URL changes; "not pure REST"  |
| Header                | `Accept: application/vnd.example.v2+json`         | Clean URLs                   | Harder to test in a browser   |
| Custom header         | `X-API-Version: 2`  or `API-Version: 2026-12-01`  | Simple, date versions (Stripe style) | Hidden from URL        |
| Query parameter       | `/users?version=2`                                | Easy                         | Pollutes caches/URLs          |

The URI-path approach is the most common and easiest to operate.

### Express implementation with path versions

```js
// routes/v1/index.js
import { Router } from 'express';
import usersV1 from './users.routes.js';
const v1 = Router();
v1.use('/users', usersV1);
export default v1;

// routes/v2/index.js
import usersV2 from './users.routes.js';
const v2 = Router();
v2.use('/users', usersV2);
v2.use('/orders', ordersV2);   // new in v2
export default v2;

// app.js
app.use('/api/v1', v1);
app.use('/api/v2', v2);
```

Reuse services across versions and only version the HTTP layer (controllers, serializers). A v2 response mapper can adapt the same service result:

```js
const toUserV1 = (u) => ({ id: u.id, name: u.fullName });
const toUserV2 = (u) => ({ id: u.id, firstName: u.firstName, lastName: u.lastName });
```

### Header-based version selection

```js
function versionRouter(routers, fallback = '1') {
  return (req, res, next) => {
    const v = req.get('API-Version') ?? fallback;
    const router = routers[v];
    if (!router) {
      return res.status(400).json({ error: { code: 'UNSUPPORTED_VERSION', message: `Version ${v} not supported` } });
    }
    router(req, res, next);
  };
}

app.use('/api', versionRouter({ 1: v1, 2: v2 }));
```

### Deprecation and sunset

Warn clients before removal using standard headers:

```js
v1.use((req, res, next) => {
  res.set('Deprecation', 'true');                       // RFC 9745: use a timestamp as per spec if known
  res.set('Sunset', 'Wed, 30 Jun 2027 23:59:59 GMT');   // RFC 8594
  res.set('Link', '</api/v2/docs>; rel="successor-version"');
  next();
});
```

Practices: version only major breaking changes, support at most two or three versions, publish a changelog and a deprecation timeline, and monitor which clients still call old versions.

---

## 11. Error Format

Clients need a predictable error body. Agree on one format and use it for every error, including 404s and 500s.

### A simple custom format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      { "field": "email", "message": "Must be a valid email" },
      { "field": "age", "message": "Must be at least 18" }
    ],
    "requestId": "7f1b0b4e-0f64-4c9d-9c53-0a3d8f5a2d11"
  }
}
```

- `code`: stable, machine-readable string clients can switch on.
- `message`: human-readable, safe to show.
- `details`: optional, structured (per-field errors).
- `requestId`: correlates with server logs.

### Standard: RFC 9457 Problem Details

Media type `application/problem+json`:

```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation failed",
  "status": 422,
  "detail": "2 fields are invalid",
  "instance": "/api/v1/users",
  "errors": [
    { "pointer": "/email", "detail": "Must be a valid email" }
  ]
}
```

```js
export function problem(res, { status, title, detail, type = 'about:blank', ...extra }) {
  res.status(status)
     .type('application/problem+json')
     .json({ type, title, status, detail, instance: res.req.originalUrl, ...extra });
}
```

```bash
curl -i localhost:3000/api/v1/users/999
# HTTP/1.1 404 Not Found
# Content-Type: application/problem+json; charset=utf-8
# {"type":"about:blank","title":"Not Found","status":404,"detail":"User 999 not found","instance":"/api/v1/users/999"}
```

### Rules

- Same shape for every error path (validation, auth, not found, server).
- Do not leak stack traces, SQL, or internals in production.
- Return all validation errors at once, not one at a time.
- Document the list of `code` values in your OpenAPI spec.
- Include `Retry-After` for 429 and 503.

Details on implementing the central handler are in the error handling note.

---

## 12. Caching and Conditional Requests

GET responses can be cached by browsers, proxies and CDNs when you say so.

```js
router.get('/countries', (req, res) => {
  res.set('Cache-Control', 'public, max-age=86400');
  res.json(countries);
});

router.get('/me', requireAuth, (req, res) => {
  res.set('Cache-Control', 'private, no-store');
  res.json(req.user);
});
```

Express adds a weak `ETag` to `res.json`/`res.send` bodies and replies `304 Not Modified` when `If-None-Match` matches.

```bash
curl -i localhost:3000/api/v1/countries
# HTTP/1.1 200 OK
# Cache-Control: public, max-age=86400
# ETag: W/"1f4-Zx1..."

curl -i localhost:3000/api/v1/countries -H 'If-None-Match: W/"1f4-Zx1..."'
# HTTP/1.1 304 Not Modified
```

Add `Vary: Accept-Encoding, Accept-Language, Authorization` when responses differ by those headers (Express `res.vary('Authorization')`).

Do not let shared caches store per-user data: use `private` or `no-store`.

---

## 13. HATEOAS and Hypermedia

**HATEOAS** (Hypermedia As The Engine Of Application State) is the top REST maturity level: responses include links that tell the client what it can do next, so clients navigate the API by following links rather than hard-coding URLs.

```json
{
  "id": "1001",
  "status": "pending",
  "total": 4999,
  "_links": {
    "self":     { "href": "/api/v1/orders/1001" },
    "customer": { "href": "/api/v1/users/42" },
    "items":    { "href": "/api/v1/orders/1001/items" },
    "cancel":   { "href": "/api/v1/orders/1001/cancellation", "method": "POST" },
    "pay":      { "href": "/api/v1/orders/1001/payment", "method": "POST" }
  }
}
```

Key idea: the available links depend on state. A shipped order has no `cancel` link, so the client does not need to duplicate business rules.

```js
function orderLinks(order) {
  const links = {
    self: { href: `/api/v1/orders/${order.id}` },
    items: { href: `/api/v1/orders/${order.id}/items` },
  };
  if (order.status === 'pending') {
    links.cancel = { href: `/api/v1/orders/${order.id}/cancellation`, method: 'POST' };
    links.pay = { href: `/api/v1/orders/${order.id}/payment`, method: 'POST' };
  }
  return links;
}

res.json({ ...order, _links: orderLinks(order) });
```

Formats: HAL (`application/hal+json`), JSON:API, Siren, Hydra. Pagination links (`next`, `prev`) from section 8 are the most commonly adopted piece.

A pragmatic stance: most public APIs implement pagination links and the `Location` header, but skip full HATEOAS because clients are usually written against documentation (OpenAPI) rather than discovering the API dynamically. Know the concept; adopt it where discoverability matters.

---

## 14. Security Essentials for APIs

Brief checklist; each deserves its own note.

- **HTTPS only**; redirect HTTP and use HSTS (helmet).
- **Authentication**: short-lived JWT access tokens or opaque tokens/sessions; OAuth 2.0 / OIDC for third parties. Hash passwords with argon2 or bcrypt.
- **Authorization**: check ownership on every resource access (prevents IDOR / BOLA). Do not rely on hidden IDs.
- **Rate limiting**: `express-rate-limit`, per IP and per user, return 429 with `Retry-After`.
- **Input validation**: validate every body, param, query (see the validation note).
- **CORS**: allow only known origins.
- **Body size limits**: `express.json({ limit: '100kb' })`.
- **Helmet** for security headers.
- **Do not trust headers** like `X-Forwarded-For` unless `trust proxy` is configured properly.
- **No secrets in URLs** (they are logged); use headers.
- **Mass assignment**: whitelist writable fields, never `Object.assign(model, req.body)`.

```js
import rateLimit from 'express-rate-limit';
import helmet from 'helmet';
import cors from 'cors';

app.use(helmet());
app.use(cors({ origin: ['https://app.example.com'], methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'] }));
app.use('/api', rateLimit({ windowMs: 15 * 60 * 1000, limit: 300, standardHeaders: 'draft-7', legacyHeaders: false }));
```

```bash
# after exceeding the limit
curl -i localhost:3000/api/v1/books
# HTTP/1.1 429 Too Many Requests
# RateLimit: limit=300, remaining=0, reset=540
# Retry-After: 540
```

---

## 15. Documenting with OpenAPI and Swagger

**OpenAPI** (formerly Swagger) is the standard, machine-readable description of a REST API (YAML or JSON). **Swagger UI** renders it as interactive docs. Benefits: always-up-to-date docs, client SDK generation, request validation, mock servers, contract testing.

### A minimal OpenAPI 3.1 document

```yaml
# openapi.yaml
openapi: 3.1.0
info:
  title: Books API
  version: 1.0.0
  description: A tiny example API
servers:
  - url: http://localhost:3000/api/v1
paths:
  /books:
    get:
      summary: List books
      operationId: listBooks
      tags: [Books]
      parameters:
        - in: query
          name: page
          schema: { type: integer, minimum: 1, default: 1 }
        - in: query
          name: limit
          schema: { type: integer, minimum: 1, maximum: 100, default: 20 }
      responses:
        '200':
          description: A page of books
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items: { $ref: '#/components/schemas/Book' }
    post:
      summary: Create a book
      operationId: createBook
      tags: [Books]
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/NewBook' }
      responses:
        '201':
          description: Created
          headers:
            Location: { schema: { type: string } }
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Book' }
        '422':
          $ref: '#/components/responses/ValidationError'
  /books/{id}:
    parameters:
      - in: path
        name: id
        required: true
        schema: { type: string, format: uuid }
    get:
      summary: Get a book
      operationId: getBook
      tags: [Books]
      responses:
        '200':
          description: The book
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Book' }
        '404':
          $ref: '#/components/responses/NotFound'
    delete:
      summary: Delete a book
      operationId: deleteBook
      tags: [Books]
      security: [{ bearerAuth: [] }]
      responses:
        '204': { description: Deleted }
        '404': { $ref: '#/components/responses/NotFound' }
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    NewBook:
      type: object
      required: [title]
      properties:
        title: { type: string, minLength: 1 }
        author: { type: string }
        year: { type: integer }
    Book:
      allOf:
        - $ref: '#/components/schemas/NewBook'
        - type: object
          required: [id]
          properties:
            id: { type: string, format: uuid }
            createdAt: { type: string, format: date-time }
    Error:
      type: object
      properties:
        error:
          type: object
          properties:
            code: { type: string }
            message: { type: string }
  responses:
    NotFound:
      description: Resource not found
      content:
        application/json:
          schema: { $ref: '#/components/schemas/Error' }
    ValidationError:
      description: Validation failed
      content:
        application/json:
          schema: { $ref: '#/components/schemas/Error' }
```

### Serving Swagger UI in Express

```bash
npm install swagger-ui-express yaml
```

```js
import swaggerUi from 'swagger-ui-express';
import fs from 'node:fs';
import YAML from 'yaml';

const spec = YAML.parse(fs.readFileSync(new URL('./openapi.yaml', import.meta.url), 'utf8'));

app.use('/docs', swaggerUi.serve, swaggerUi.setup(spec));
app.get('/openapi.json', (req, res) => res.json(spec));
```

```bash
curl -s localhost:3000/openapi.json | head -c 100
# {"openapi":"3.1.0","info":{"title":"Books API","version":"1.0.0","description":"A tiny example API"},...
# Open http://localhost:3000/docs in a browser for the interactive UI
```

Do not expose the docs UI publicly if the API is private, or protect it with auth in production.

### Two workflows

1. **Design first (contract first)**: write `openapi.yaml`, review it with consumers, then generate server stubs/clients and validate requests against it (for example with `express-openapi-validator`).
2. **Code first**: generate the spec from code. Options: `swagger-jsdoc` (JSDoc comments), or schema libraries that emit OpenAPI (`zod-to-openapi`, `@asteasolutions/zod-to-openapi`, `fastify`-style plugins).

### Validating requests against the spec

```bash
npm install express-openapi-validator
```

```js
import * as OpenApiValidator from 'express-openapi-validator';

app.use(OpenApiValidator.middleware({
  apiSpec: './openapi.yaml',
  validateRequests: true,
  validateResponses: process.env.NODE_ENV !== 'production',   // great for catching drift in dev/test
}));

// its errors carry err.status and err.errors; handle them in your error handler
```

### Generating clients

```bash
npx openapi-typescript openapi.yaml -o src/api-types.ts       # TypeScript types
npx @openapitools/openapi-generator-cli generate -i openapi.yaml -g typescript-fetch -o ./client
```

### Documentation checklist

- Every endpoint: summary, parameters, request body, all response codes with schemas.
- Examples for requests and responses.
- Authentication scheme and scopes.
- Error codes catalog.
- Pagination, filtering and rate limit conventions described once in the info section.
- A changelog and deprecation policy.

---

## 16. Long Running Operations and Bulk Actions

### Asynchronous jobs

If work takes longer than a few seconds (report generation, video encoding), do not hold the HTTP request. Accept it and expose a status resource.

```js
router.post('/reports', async (req, res) => {
  const job = await jobs.enqueue('generate-report', req.body);
  res.status(202)
     .location(`/api/v1/jobs/${job.id}`)
     .json({ id: job.id, status: 'queued' });
});

router.get('/jobs/:id', async (req, res) => {
  const job = await jobs.get(req.params.id);
  if (!job) throw new NotFoundError('Job');
  if (job.status === 'done') {
    return res.status(303).location(job.resultUrl).end();     // See Other: go fetch the result
  }
  res.set('Retry-After', '5').json({ id: job.id, status: job.status, progress: job.progress });
});
```

```bash
curl -i -X POST localhost:3000/api/v1/reports -H 'Content-Type: application/json' -d '{"type":"sales"}'
# HTTP/1.1 202 Accepted
# Location: /api/v1/jobs/j_81
# {"id":"j_81","status":"queued"}

curl -i localhost:3000/api/v1/jobs/j_81
# HTTP/1.1 200 OK
# Retry-After: 5
# {"id":"j_81","status":"running","progress":40}
```

Alternatively notify with webhooks, WebSockets or Server-Sent Events.

### Bulk operations

```
POST /users/batch    { "items": [ {...}, {...} ] }
```

Return `207 Multi-Status` style per-item results (or 200 with a results array) so one bad item does not hide the others:

```json
{
  "results": [
    { "index": 0, "status": 201, "id": "u_1" },
    { "index": 1, "status": 422, "error": { "code": "VALIDATION_ERROR", "message": "email invalid" } }
  ]
}
```

Cap the batch size (for example 100 items).

### Soft delete and restore

`DELETE /users/42` sets `deletedAt` (hidden from lists); `POST /users/42/restore` clears it. Permanent purge can be a separate admin action.

### File uploads

Use `multipart/form-data` with `multer` (small files) or **presigned URLs** to upload directly to object storage (large files), then `POST` the resulting metadata.

---

## 17. Common Mistakes

1. **Verbs in URLs** (`/getUsers`, `/createOrder`).
2. **Wrong status codes**: 200 for errors, 500 for validation errors, 404 for empty lists.
3. **Using GET for state changes.** Prefetchers and crawlers will trigger them.
4. **No pagination cap**: `limit=1000000` takes down the server. Enforce a maximum.
5. **Interpolating `sort` or filter fields into SQL** without a whitelist.
6. **Returning internal fields** (password hashes, internal IDs, `__v`).
7. **Inconsistent naming and casing** across endpoints.
8. **Breaking changes without a version bump.**
9. **PUT used as partial update**, wiping missing fields unexpectedly.
10. **No `Location` header on 201.**
11. **Ignoring authorization on nested resources** (`/users/:id/orders` must verify the caller may see user :id).
12. **Deep nesting** (`/a/1/b/2/c/3/d`).
13. **Different error shapes** per endpoint.
14. **Trusting `req.query` types.** `?id=1&id=2` produces an array; validate and coerce.
15. **No idempotency for payment-like POSTs** leading to double charges on retries.
16. **Documentation drifting from code.** Generate or validate against OpenAPI.
17. **Storing state in server memory** (sessions, counters), breaking statelessness and horizontal scaling.

---

## Quick Cheat Sheet

| Action          | Method + URL                  | Success             | Common errors            |
| --------------- | ----------------------------- | ------------------- | ------------------------ |
| List            | `GET /books?page=1&limit=20`  | 200 (+ meta/links)  | 400 bad params           |
| Read one        | `GET /books/:id`              | 200                 | 404                      |
| Create          | `POST /books`                 | 201 + `Location`    | 400/422, 409             |
| Replace         | `PUT /books/:id`              | 200 or 204          | 404, 422                 |
| Partial update  | `PATCH /books/:id`            | 200 or 204          | 404, 422                 |
| Delete          | `DELETE /books/:id`           | 204                 | 404                      |
| Async start     | `POST /reports`               | 202 + `Location`    | 422                      |

```
Naming:   plural nouns, kebab-case, nesting <= 2 levels, no verbs
Safe:     GET HEAD OPTIONS         Idempotent: GET PUT DELETE HEAD OPTIONS
Query:    ?page&limit  ?sort=-field  ?fields=a,b  ?status=x  (whitelist everything)
Version:  /api/v1  (breaking changes only), Deprecation + Sunset headers
Errors:   { error: { code, message, details, requestId } } or RFC 9457 problem+json
Docs:     openapi.yaml + swagger-ui-express at /docs, validate with express-openapi-validator
Retry:    Idempotency-Key for POST; If-Match/ETag for concurrent updates
```

---

## Practice Questions

**1. What are the main constraints of REST and what does "stateless" imply for an Express API?**

<details>
<summary>Answer</summary>

Client-server, stateless, cacheable, uniform interface, layered system (and optional code on demand). Stateless means each request must contain all information needed (for example a bearer token), and the server keeps no per-client session state between requests, so any instance behind a load balancer can serve any request.
</details>

**2. Fix these URLs: `GET /getAllUsers`, `POST /user/create`, `DELETE /removeOrder?id=5`, `GET /users/5/getOrders`.**

<details>
<summary>Answer</summary>

`GET /users`, `POST /users`, `DELETE /orders/5`, `GET /users/5/orders`. Use plural nouns, put the verb in the HTTP method, and identify items by path segment.
</details>

**3. Explain the difference between PUT and PATCH, and why PUT is idempotent.**

<details>
<summary>Answer</summary>

PUT replaces the whole resource with the supplied representation; PATCH sends only the changes. Repeating the same PUT yields the same final state, so it is idempotent. A PATCH like "set name to A" is idempotent in effect, but an operation like "increment" is not, so PATCH is not guaranteed idempotent.
</details>

**4. Which status codes would you use: creating a resource, deleting successfully, validation failure, unauthenticated, forbidden, duplicate email, rate limited, accepted for background processing?**

<details>
<summary>Answer</summary>

201 (with `Location`), 204, 422 (or 400), 401, 403, 409, 429 (with `Retry-After`), 202.
</details>

**5. What does "idempotent" mean, and how would you make `POST /payments` safe to retry?**

<details>
<summary>Answer</summary>

Repeating the request has the same effect on server state as sending it once. For POST, require an `Idempotency-Key` header: store the key (scoped per user and route) and the first response atomically; on repeats replay the stored response instead of charging again, and reject concurrent duplicates or key reuse with different payloads.
</details>

**6. Compare offset and cursor pagination. When would you choose each?**

<details>
<summary>Answer</summary>

Offset (`page`/`limit`) is simple and allows jumping to page N but becomes slow at deep offsets and can skip or duplicate rows when data changes. Cursor (keyset) pagination uses the last item's sort key (`WHERE (created_at,id) < cursor`), is fast at any depth and stable, but supports only next/previous navigation. Use offset for small admin tables; cursor for feeds, large datasets and infinite scroll.
</details>

**7. How do you implement safe sorting and filtering from query parameters?**

<details>
<summary>Answer</summary>

Whitelist permitted fields, map public names to internal column names, validate and coerce types, cap `limit`, and never interpolate raw query values into SQL or pass `req.query` objects straight to a database driver (operator injection). Use parameterized queries for values.
</details>

**8. Name three API versioning strategies and one benefit and drawback of URI versioning.**

<details>
<summary>Answer</summary>

URI path (`/v1/`), header-based (`API-Version` or media-type versions), and query parameter. URI versioning is explicit, easy to route, test and cache, but changes resource URLs between versions and is considered less "pure" REST. Use deprecation headers (`Deprecation`, `Sunset`) and a changelog for transitions.
</details>

**9. What is HATEOAS and what is a pragmatic way to adopt it?**

<details>
<summary>Answer</summary>

Hypermedia As The Engine Of Application State: responses include links to related resources and the actions currently allowed, so clients follow links instead of hardcoding URLs. A pragmatic step is to include `self`, pagination links (`next`/`prev`) and the `Location` header on creation, and optionally state-dependent action links, without committing to a full hypermedia format.
</details>

**10. How do OpenAPI and Swagger UI fit into an Express project, and how can you keep docs and code in sync?**

<details>
<summary>Answer</summary>

OpenAPI is a machine-readable contract (`openapi.yaml`); `swagger-ui-express` serves it as interactive docs at `/docs`. Keep it in sync by designing contract-first and validating requests (and, in dev/test, responses) with `express-openapi-validator`, or by generating the spec from code with schema libraries (for example zod-to-openapi or swagger-jsdoc), and by running contract tests in CI.
</details>
