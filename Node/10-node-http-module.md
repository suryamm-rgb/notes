# Node.js HTTP Module

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What the http module is](#1-what-the-http-module-is)
2. [Your first server with http.createServer](#2-your-first-server-with-httpcreateserver)
3. [The request object](#3-the-request-object)
4. [The response object](#4-the-response-object)
5. [Status codes](#5-status-codes)
6. [Headers](#6-headers)
7. [Routing by hand](#7-routing-by-hand)
8. [Parsing query strings and URLs](#8-parsing-query-strings-and-urls)
9. [Body parsing](#9-body-parsing)
10. [Streaming responses and files](#10-streaming-responses-and-files)
11. [Making requests with http.request](#11-making-requests-with-httprequest)
12. [Making requests with fetch](#12-making-requests-with-fetch)
13. [Keep-alive and connection reuse](#13-keep-alive-and-connection-reuse)
14. [HTTPS](#14-https)
15. [Timeouts](#15-timeouts)
16. [Graceful shutdown](#16-graceful-shutdown)
17. [Putting it together: a tiny JSON API](#17-putting-it-together-a-tiny-json-api)
18. [Common mistakes](#18-common-mistakes)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. What the http module is

`node:http` is the built-in module that lets Node speak HTTP. Every web framework you have heard of (Express, Fastify, Koa, NestJS) is a layer on top of it. Learning it directly shows you what those frameworks are really doing.

```js
import http from 'node:http';      // ESM
// const http = require('node:http');  // CommonJS
```

Key points:

- HTTP is a text protocol on top of TCP. A client sends a request (method, path, headers, optional body). The server sends a response (status, headers, optional body).
- Node's `http` module parses that text for you and gives you JavaScript objects.
- The module is **low level**: it does not parse JSON bodies, does not know about routes, and does not set CORS headers. You do that yourself, or you use a framework.
- It is built on streams. The request is a **Readable** stream and the response is a **Writable** stream. This matters for large uploads and downloads.

The main classes:

| Class | What it is |
|---|---|
| `http.Server` | The listening server, an `EventEmitter` (extends `net.Server`) |
| `http.IncomingMessage` | The `req` on the server, and the `res` on the client. A Readable stream |
| `http.ServerResponse` | The `res` on the server. A Writable stream |
| `http.ClientRequest` | What `http.request()` returns. A Writable stream |
| `http.Agent` | Manages connection pooling and keep-alive for clients |

Notice that `IncomingMessage` is used on both sides: it represents "the message that came in to me".

---

## 2. Your first server with http.createServer

```js
import http from 'node:http';

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain; charset=utf-8');
  res.end('Hello from Node\n');
});

server.listen(3000, () => {
  console.log('Listening on http://localhost:3000');
});
```

Step by step:

1. `createServer(handler)` creates a server. The handler is attached to the `'request'` event.
2. For every incoming HTTP request, Node calls `handler(req, res)`.
3. You must finish the response by calling `res.end()`. If you never call it, the client hangs until a timeout.
4. `server.listen(port)` binds a TCP port and starts accepting connections.

Equivalent event-based form:

```js
const server = http.createServer();
server.on('request', (req, res) => res.end('ok'));
server.listen(3000);
```

Listening options:

```js
server.listen(3000);                       // all interfaces, port 3000
server.listen(3000, '127.0.0.1');          // loopback only (safer in development)
server.listen(0);                          // random free port, great for tests
server.listen({ port: 3000, host: '::' }); // object form
server.listen('/tmp/app.sock');            // Unix domain socket
```

After `listening`, `server.address()` returns `{ address, family, port }`. This is how you discover the port when you used `0`:

```js
server.listen(0, () => {
  const { port } = server.address();
  console.log('port is', port);
});
```

Server events you will meet:

| Event | When |
|---|---|
| `'request'` | Every HTTP request |
| `'listening'` | After `listen` succeeds |
| `'error'` | e.g. `EADDRINUSE` (port taken) |
| `'close'` | After `server.close()` and all connections ended |
| `'connection'` | New TCP connection (before any request) |
| `'clientError'` | Malformed request from a client |
| `'upgrade'` | Client asked for protocol upgrade (WebSocket) |

Always handle `'error'` on the server, because a port conflict otherwise crashes the process with an unhandled `'error'` event:

```js
server.on('error', (err) => {
  if (err.code === 'EADDRINUSE') {
    console.error('Port already in use');
    process.exit(1);
  }
  throw err;
});
```

---

## 3. The request object

`req` is an `http.IncomingMessage`.

```js
http.createServer((req, res) => {
  console.log(req.method);        // 'GET', 'POST', ...
  console.log(req.url);           // '/hello?name=Ann' (path + query only)
  console.log(req.httpVersion);   // '1.1'
  console.log(req.headers);       // { host: 'localhost:3000', 'user-agent': ... }
  console.log(req.socket.remoteAddress);  // client IP
  res.end();
});
```

Important details:

- `req.method` is upper case.
- `req.url` is **not** a full URL. It is only the path and query string, exactly as the client sent it. To parse it, build a `URL` with a base (see section 8).
- `req.headers` keys are always **lower case**: `req.headers['content-type']`, never `Content-Type`.
- If a header is repeated, Node joins values with `, ` for most headers. `set-cookie` is always an array. `req.rawHeaders` keeps the original casing and order as a flat array.
- `req.socket.remoteAddress` is the direct peer. Behind a reverse proxy it is the proxy's IP. The real client IP is in `X-Forwarded-For`, which you should trust only if your proxy sets it.

Because `req` is a Readable stream, you can read the body from it (section 9).

---

## 4. The response object

`res` is an `http.ServerResponse`, a Writable stream.

```js
res.statusCode = 201;
res.statusMessage = 'Created';           // optional, defaults from the code
res.setHeader('Content-Type', 'application/json');
res.write('{"part":');                   // may be called many times
res.end('1}');                           // finishes the response
```

Alternatively, set status and headers in one call with `writeHead`:

```js
res.writeHead(200, {
  'Content-Type': 'application/json',
  'Cache-Control': 'no-store',
});
res.end(JSON.stringify({ ok: true }));
```

Rules to remember:

1. Headers must be set **before** the first `write` or `end`. After the first byte of the body is sent, Node has already flushed headers. Setting a header then throws `ERR_HTTP_HEADERS_SENT`.
2. `res.end(data)` is the same as `res.write(data); res.end()`.
3. `res.headersSent` tells you whether the headers already went out. Use it in error handlers:

```js
function sendError(res, status, message) {
  if (res.headersSent) {
    res.destroy();       // too late to change status; drop the connection
    return;
  }
  res.writeHead(status, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ error: message }));
}
```

4. `res.writeHead` merges with headers set earlier through `setHeader`. `writeHead` values win on conflict.
5. Useful methods: `getHeader`, `getHeaders`, `hasHeader`, `removeHeader`, `flushHeaders`, `writeContinue`, `writeEarlyHints`, `setTimeout`.

Events on `res`:

- `'finish'` : all data was handed to the OS.
- `'close'` : underlying connection closed (also fires if the client left early).

Detecting a client that left early:

```js
res.on('close', () => {
  if (!res.writableFinished) console.log('client aborted');
});
```

---

## 5. Status codes

`http.STATUS_CODES` is a lookup table:

```js
console.log(http.STATUS_CODES[404]);   // 'Not Found'
```

The families:

| Range | Meaning | Common codes |
|---|---|---|
| 1xx | Informational | 100 Continue, 101 Switching Protocols |
| 2xx | Success | 200 OK, 201 Created, 202 Accepted, 204 No Content |
| 3xx | Redirection | 301 Moved Permanently, 302 Found, 304 Not Modified, 307/308 redirects |
| 4xx | Client error | 400, 401, 403, 404, 405, 409, 413, 415, 422, 429 |
| 5xx | Server error | 500, 502, 503, 504 |

Choosing the right one:

- `200` for a successful read, `201` for a created resource (add a `Location` header), `204` when there is nothing to send back (no body allowed).
- `400` malformed request, `401` not authenticated, `403` authenticated but not allowed, `404` not found, `405` method not allowed (send an `Allow` header), `409` conflict, `413` payload too large, `415` unsupported media type, `422` valid syntax but failed validation, `429` rate limited.
- `500` unexpected server bug, `502` bad gateway (upstream returned garbage), `503` temporarily unavailable (use during shutdown, with `Retry-After`), `504` upstream timeout.

A response with status `204` or `304`, or to a `HEAD` request, must not have a body. Node enforces that by discarding it.

Redirect example:

```js
res.writeHead(301, { Location: '/new-path' });
res.end();
```

---

## 6. Headers

Headers are metadata. The ones you will set most:

| Header | Purpose |
|---|---|
| `Content-Type` | Format of the body: `application/json`, `text/html; charset=utf-8` |
| `Content-Length` | Body size in bytes. Not in characters |
| `Cache-Control` | `no-store`, `max-age=3600`, `public` |
| `Set-Cookie` | Creates cookies. Pass an array to set several |
| `Location` | Redirect target or created resource URL |
| `Access-Control-Allow-Origin` | CORS permission |
| `ETag`, `Last-Modified` | Validators for conditional requests |

```js
res.setHeader('Set-Cookie', [
  'sid=abc123; HttpOnly; Secure; SameSite=Lax; Path=/',
  'theme=dark; Path=/',
]);
```

### Content-Length versus chunked

If you know the body size, set `Content-Length`. If you do not set it and you stream data with `write()`, Node automatically uses `Transfer-Encoding: chunked`. Beware that `Content-Length` must be the **byte** length:

```js
const body = 'héllo';
console.log(body.length);                 // 5 characters
console.log(Buffer.byteLength(body));     // 6 bytes
res.setHeader('Content-Length', Buffer.byteLength(body));
```

A wrong length causes truncated or hung responses.

### Reading headers from the client

```js
const type = req.headers['content-type'] ?? '';
if (!type.startsWith('application/json')) {
  res.writeHead(415).end();   // writeHead returns res, so this chains
  return;
}
const auth = req.headers.authorization;      // 'Bearer xyz'
```

### CORS by hand

A browser on another origin first sends a **preflight** `OPTIONS` request. You must answer it:

```js
function cors(req, res) {
  res.setHeader('Access-Control-Allow-Origin', 'https://app.example.com');
  res.setHeader('Vary', 'Origin');
  if (req.method === 'OPTIONS') {
    res.writeHead(204, {
      'Access-Control-Allow-Methods': 'GET,POST,PUT,DELETE',
      'Access-Control-Allow-Headers': 'Content-Type, Authorization',
      'Access-Control-Max-Age': '600',
    });
    res.end();
    return true;          // handled
  }
  return false;
}
```

Never reflect `*` together with credentials. Use a fixed allow-list of origins.

### Security headers

Set at least these on HTML responses:

```js
res.setHeader('X-Content-Type-Options', 'nosniff');
res.setHeader('X-Frame-Options', 'DENY');
res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
res.setHeader('Content-Security-Policy', "default-src 'self'");
```

---

## 7. Routing by hand

A framework's router is conceptually just a lookup on method and path. Doing it manually:

```js
import http from 'node:http';

const users = [{ id: 1, name: 'Ann' }, { id: 2, name: 'Bob' }];

function json(res, status, data) {
  const body = JSON.stringify(data);
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body),
  });
  res.end(body);
}

const server = http.createServer((req, res) => {
  const { pathname } = new URL(req.url, `http://${req.headers.host}`);

  if (req.method === 'GET' && pathname === '/') {
    return json(res, 200, { status: 'ok' });
  }
  if (req.method === 'GET' && pathname === '/users') {
    return json(res, 200, users);
  }
  const match = pathname.match(/^\/users\/(\d+)$/);
  if (req.method === 'GET' && match) {
    const user = users.find((u) => u.id === Number(match[1]));
    return user ? json(res, 200, user) : json(res, 404, { error: 'not found' });
  }
  json(res, 404, { error: 'route not found' });
});
```

This works but gets messy. A small route table scales better:

```js
const routes = [];
function route(method, pattern, handler) {
  // turn '/users/:id' into a regex with named groups
  const regex = new RegExp('^' + pattern.replace(/:(\w+)/g, '(?<$1>[^/]+)') + '$');
  routes.push({ method, regex, handler });
}

route('GET', '/users/:id', (req, res, params) => json(res, 200, { id: params.id }));
route('GET', '/health', (req, res) => json(res, 200, { ok: true }));

function dispatch(req, res) {
  const { pathname } = new URL(req.url, 'http://x');
  const allowed = new Set();
  for (const r of routes) {
    const m = pathname.match(r.regex);
    if (!m) continue;
    if (r.method === req.method) return r.handler(req, res, m.groups ?? {});
    allowed.add(r.method);
  }
  if (allowed.size) {                       // path exists but wrong method
    res.writeHead(405, { Allow: [...allowed].join(', ') });
    return res.end();
  }
  json(res, 404, { error: 'not found' });
}
```

Notes:

- Distinguish 404 (no such path) from 405 (path exists, method not supported).
- Decode path params with `decodeURIComponent` before using them, and validate them.
- Wrap handlers in try/catch so one bad request returns a 500 instead of crashing the process. For `async` handlers, a thrown error becomes a rejected promise, which is *not* caught by a surrounding synchronous try/catch. Await it:

```js
const server = http.createServer(async (req, res) => {
  try {
    await dispatch(req, res);
  } catch (err) {
    console.error(err);
    if (!res.headersSent) json(res, 500, { error: 'internal error' });
    else res.destroy();
  }
});
```

### Middleware, the idea

Express-style middleware is just functions called in order, each deciding whether to call the next:

```js
function compose(middlewares) {
  return (req, res) => {
    let i = 0;
    const next = (err) => {
      if (err) { res.statusCode = 500; return res.end('error'); }
      const fn = middlewares[i++];
      if (fn) fn(req, res, next);
    };
    next();
  };
}
```

---

## 8. Parsing query strings and URLs

Use the WHATWG `URL` class (global in Node). The base is required because `req.url` is relative:

```js
const url = new URL('/search?q=node&tag=a&tag=b', 'http://localhost');
console.log(url.pathname);                 // '/search'
console.log(url.searchParams.get('q'));    // 'node'
console.log(url.searchParams.getAll('tag')); // [ 'a', 'b' ]
console.log(Object.fromEntries(url.searchParams)); // { q: 'node', tag: 'b' } (last wins)
```

Gotchas:

- Query values are always strings. Convert and validate: `Number(url.searchParams.get('page') ?? 1)`.
- Building the base from `req.headers.host` is fine for parsing, but never use it as a trusted origin, because a client can send any `Host` header.
- The legacy `url.parse()` and `querystring` module still work but are discouraged. `URLSearchParams` handles encoding for you.

Building query strings safely:

```js
const qs = new URLSearchParams({ q: 'a b&c', page: 2 });
console.log(qs.toString());    // q=a+b%26c&page=2
```

---

## 9. Body parsing

Node does **not** read the body for you. A POST body arrives as a stream of `Buffer` chunks.

### Basic: collect chunks

```js
function readBody(req) {
  return new Promise((resolve, reject) => {
    const chunks = [];
    req.on('data', (c) => chunks.push(c));
    req.on('end', () => resolve(Buffer.concat(chunks)));
    req.on('error', reject);
  });
}
```

### Modern: async iteration

`req` is async iterable, so this is shorter:

```js
async function readBody(req) {
  const chunks = [];
  for await (const chunk of req) chunks.push(chunk);
  return Buffer.concat(chunks);
}

async function readJson(req) {
  const raw = (await readBody(req)).toString('utf8');
  return raw ? JSON.parse(raw) : {};
}
```

Verified output when calling `POST /echo` with body `{"a":1}` and replying with status 201: the client sees `201 {"got":{"a":1}}`.

### Safe: limit the size

Without a limit, a client can send gigabytes and exhaust memory. Count bytes as they arrive and abort:

```js
async function readBodyLimited(req, limit = 1_000_000) {
  const declared = Number(req.headers['content-length'] ?? 0);
  if (declared > limit) throw Object.assign(new Error('too large'), { status: 413 });

  const chunks = [];
  let size = 0;
  for await (const chunk of req) {
    size += chunk.length;
    if (size > limit) throw Object.assign(new Error('too large'), { status: 413 });
    chunks.push(chunk);
  }
  return Buffer.concat(chunks);
}
```

Declared `Content-Length` can lie, which is why you also count actual bytes.

### Handling errors from JSON.parse

```js
async function parseJsonBody(req, res) {
  try {
    return await readJson(req);
  } catch (err) {
    const status = err.status ?? (err instanceof SyntaxError ? 400 : 500);
    json(res, status, { error: err.message });
    return null;
  }
}
```

### Other content types

| Content-Type | How to parse |
|---|---|
| `application/json` | `JSON.parse` |
| `application/x-www-form-urlencoded` | `new URLSearchParams(text)` |
| `multipart/form-data` | Use a streaming parser such as `busboy`, or `await new Response(stream, { headers }).formData()` |
| `text/plain` | `buffer.toString()` |

Form example:

```js
const params = new URLSearchParams(rawText);
const name = params.get('name');
```

Streaming uploads straight to disk avoids loading the whole file in memory:

```js
import { createWriteStream } from 'node:fs';
import { pipeline } from 'node:stream/promises';

await pipeline(req, createWriteStream('/tmp/upload.bin'));
res.writeHead(201).end();
```

Always validate the parsed data (shape, types, ranges) before using it. A schema library such as zod or ajv is the usual choice.

---

## 10. Streaming responses and files

Because `res` is a Writable, `pipeline` connects any Readable to it and handles backpressure and errors:

```js
import { createReadStream } from 'node:fs';
import { stat } from 'node:fs/promises';
import { pipeline } from 'node:stream/promises';

async function serveFile(res, path, type) {
  try {
    const info = await stat(path);
    res.writeHead(200, { 'Content-Type': type, 'Content-Length': info.size });
    await pipeline(createReadStream(path), res);
  } catch (err) {
    if (err.code === 'ENOENT') { res.writeHead(404).end('not found'); }
    else if (!res.headersSent) { res.writeHead(500).end(); }
    else res.destroy(err);
  }
}
```

Never build a file path directly from user input. This is **path traversal** (see the security note):

```js
import path from 'node:path';
const root = path.resolve('./public');
const target = path.resolve(root, '.' + pathname);
if (!target.startsWith(root + path.sep)) { res.writeHead(403).end(); return; }
```

### Server-Sent Events (SSE)

A long-lived response that pushes text events:

```js
if (pathname === '/events') {
  res.writeHead(200, {
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
    Connection: 'keep-alive',
  });
  const timer = setInterval(() => res.write(`data: ${Date.now()}\n\n`), 1000);
  req.on('close', () => clearInterval(timer));   // clean up on disconnect
}
```

### Compression

```js
import zlib from 'node:zlib';
const accepts = req.headers['accept-encoding'] ?? '';
if (accepts.includes('gzip')) {
  res.writeHead(200, { 'Content-Encoding': 'gzip', Vary: 'Accept-Encoding' });
  await pipeline(createReadStream('big.json'), zlib.createGzip(), res);
}
```

In production, let nginx or a CDN do compression.

---

## 11. Making requests with http.request

Node can also be an HTTP **client**. `http.request` is the low level API and returns a `ClientRequest` (a Writable).

```js
import http from 'node:http';

const req = http.request(
  { hostname: 'localhost', port: 3000, path: '/users', method: 'GET' },
  (res) => {                       // res is an IncomingMessage (Readable)
    console.log(res.statusCode);
    let data = '';
    res.setEncoding('utf8');
    res.on('data', (c) => (data += c));
    res.on('end', () => console.log(JSON.parse(data)));
  },
);
req.on('error', (err) => console.error('request failed', err.code));
req.end();                          // you MUST call end(), even for GET
```

Convenience: `http.get(url, cb)` is `request` with method GET and `end()` called for you. A verified run against a local server printed `http.get 200 hi world`.

POST with a body:

```js
const payload = JSON.stringify({ name: 'Cy' });
const req = http.request(
  {
    hostname: 'localhost', port: 3000, path: '/users', method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Content-Length': Buffer.byteLength(payload),
    },
  },
  (res) => res.resume(),            // consume the body so the socket is freed
);
req.write(payload);
req.end();
```

Wrapping into a promise:

```js
function request(options, body) {
  return new Promise((resolve, reject) => {
    const req = http.request(options, async (res) => {
      const chunks = [];
      for await (const c of res) chunks.push(c);
      resolve({ status: res.statusCode, headers: res.headers, body: Buffer.concat(chunks).toString() });
    });
    req.on('error', reject);
    if (body) req.write(body);
    req.end();
  });
}
```

Important: **always consume or `resume()` the response body**, even if you do not care. Otherwise the socket stays occupied and a pooled connection leaks.

Common client error codes:

| Code | Meaning |
|---|---|
| `ECONNREFUSED` | Nothing listening on that port |
| `ECONNRESET` | Peer closed the connection abruptly |
| `ETIMEDOUT` | Connect or socket timeout |
| `ENOTFOUND` | DNS lookup failed |
| `EAI_AGAIN` | Temporary DNS failure |

---

## 12. Making requests with fetch

Since Node 18, the web standard `fetch` is a global (built on undici). It is the easiest option for most client work:

```js
const res = await fetch('http://localhost:3000/hello?name=Ann');
console.log(res.status, res.ok);              // 200 true
console.log(res.headers.get('x-test'));
console.log(await res.text());
```

Verified against a local test server, output was: `200 1 hi Ann` (status, a custom header, body) and `404 nope` for an unknown route.

JSON POST:

```js
const res = await fetch('http://localhost:3000/echo', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ a: 1 }),
});
if (!res.ok) throw new Error(`HTTP ${res.status}`);
const data = await res.json();
```

Key behaviours that surprise beginners:

1. `fetch` only rejects on **network** failures (DNS, refused, abort). A 404 or 500 resolves normally. Check `res.ok` yourself.
2. A body can be read only once (`text()` or `json()`, not both). Use `res.clone()` if you need both.
3. Network errors are `TypeError: fetch failed` with the real reason in `err.cause` (for example `err.cause.code === 'ECONNREFUSED'`).
4. There is no default timeout. Add one with `AbortSignal`:

```js
try {
  const res = await fetch(url, { signal: AbortSignal.timeout(5000) });
} catch (err) {
  if (err.name === 'TimeoutError') console.log('took too long');
  else throw err;
}
```

5. Combine several abort sources with `AbortSignal.any([userSignal, AbortSignal.timeout(5000)])`.

Streaming a response body:

```js
const res = await fetch(url);
for await (const chunk of res.body) process.stdout.write(chunk);
```

Retrying with exponential backoff (only for idempotent requests such as GET):

```js
async function fetchRetry(url, tries = 3) {
  for (let attempt = 0; ; attempt++) {
    try {
      const res = await fetch(url, { signal: AbortSignal.timeout(3000) });
      if (res.status < 500) return res;
      throw new Error(`HTTP ${res.status}`);
    } catch (err) {
      if (attempt + 1 >= tries) throw err;
      await new Promise((r) => setTimeout(r, 2 ** attempt * 200));
    }
  }
}
```

`fetch` versus `http.request`:

| Need | Choose |
|---|---|
| Simple API calls, modern syntax | `fetch` |
| Low level control, custom agent, raw sockets | `http.request` |
| Pooling and HTTP/2 tuning, many requests | `undici` directly (`Pool`, `Agent`) |

---

## 13. Keep-alive and connection reuse

Opening a TCP (and TLS) connection for every request is slow. **Keep-alive** reuses a connection for many requests. HTTP/1.1 does this by default.

### Server side

```js
console.log(server.keepAliveTimeout);   // 5000 ms by default
console.log(server.headersTimeout);     // 60000 ms
console.log(server.requestTimeout);     // 300000 ms
```

After a response, the server waits `keepAliveTimeout` ms for the next request on the same socket and then closes it.

A classic production bug: your server sits behind a load balancer (AWS ALB has a 60 second idle timeout, nginx has its own). If Node closes an idle connection a split second before the proxy reuses it, the proxy sees a reset and returns **502**. Fix: make Node's timeout **longer** than the proxy's:

```js
server.keepAliveTimeout = 65_000;   // above a 60s load balancer timeout
server.headersTimeout = 66_000;     // must be greater than keepAliveTimeout
```

### Client side

Node 19 and newer enable keep-alive on the global agent by default. For older code, or to tune it, create an agent:

```js
const agent = new http.Agent({
  keepAlive: true,
  keepAliveMsecs: 1000,
  maxSockets: 50,          // max concurrent sockets per host
  maxFreeSockets: 10,      // idle sockets kept in the pool
  timeout: 30_000,
});

http.get({ hostname: 'api.example.com', path: '/', agent }, (res) => res.resume());
```

`maxSockets` is a built-in throttle. If you fire 1000 requests at once with `maxSockets: 50`, 950 wait in a queue.

Remember to `agent.destroy()` on shutdown so idle sockets do not hold the process open.

---

## 14. HTTPS

`node:https` has the same API as `http` but runs over TLS. A server needs a private key and certificate.

Create a self-signed certificate for local development:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem \
  -days 365 -subj "/CN=localhost"
```

```js
import https from 'node:https';
import { readFileSync } from 'node:fs';

const server = https.createServer(
  {
    key: readFileSync('key.pem'),
    cert: readFileSync('cert.pem'),
    minVersion: 'TLSv1.2',
  },
  (req, res) => {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('secure hello\n');
  },
);
server.listen(8443);
```

Client side:

```js
https.get('https://localhost:8443', { ca: readFileSync('cert.pem') }, (res) => {
  res.pipe(process.stdout);
});
```

Rules:

- Never set `rejectUnauthorized: false` in production. It disables certificate checks and defeats the purpose of TLS. For a self-signed dev certificate, pass it as `ca` instead.
- In production, you normally do **not** terminate TLS in Node. Put nginx, Caddy, or a cloud load balancer in front, and let it manage certificates (Let's Encrypt).
- For HTTP/2 use `node:http2` (`http2.createSecureServer`). Browsers only speak HTTP/2 over TLS.
- Certificates can be reloaded without restart with `server.setSecureContext({ key, cert })`.

Redirect plain HTTP to HTTPS:

```js
http.createServer((req, res) => {
  res.writeHead(301, { Location: `https://${req.headers.host}${req.url}` });
  res.end();
}).listen(80);
```

---

## 15. Timeouts

An HTTP server without timeouts is vulnerable to **slowloris** attacks (clients that open connections and send one byte per minute). Node 18+ has sensible defaults. Know the knobs:

| Setting | Default (Node 22) | Meaning |
|---|---|---|
| `server.headersTimeout` | 60000 | Max time to receive the full request headers |
| `server.requestTimeout` | 300000 | Max time to receive the whole request (headers and body) |
| `server.keepAliveTimeout` | 5000 | Idle time before closing a keep-alive socket |
| `server.timeout` | 0 (none) | Socket inactivity timeout, legacy |
| `server.maxRequestsPerSocket` | 0 (unlimited) | Requests allowed per connection |
| `server.maxHeadersCount` | 2000 | Limit on header count |

The defaults were verified by printing them from a live server: keepAliveTimeout 5000, headersTimeout 60000, requestTimeout 300000, timeout 0.

Tighten them for an API that only gets small requests:

```js
server.requestTimeout = 30_000;
server.headersTimeout = 10_000;
```

### Timeouts for your own handlers

The server will not abort slow **handlers** for you. If a database call hangs, the client waits forever. Add a deadline:

```js
const server = http.createServer((req, res) => {
  const timer = setTimeout(() => {
    if (!res.headersSent) {
      res.writeHead(503, { 'Content-Type': 'application/json' });
      res.end('{"error":"timeout"}');
    }
  }, 10_000);
  res.on('close', () => clearTimeout(timer));
  handle(req, res);
});
```

A cleaner pattern gives your downstream calls an `AbortSignal`:

```js
const ac = new AbortController();
res.on('close', () => ac.abort());                    // client left
const data = await fetch(upstream, { signal: AbortSignal.any([ac.signal, AbortSignal.timeout(5000)]) });
```

### Timeouts for the client

```js
const req = http.request(options, cb);
req.setTimeout(5000, () => req.destroy(new Error('timeout')));
req.on('error', (err) => console.error(err.message));
```

Note that `setTimeout` on a request measures **socket inactivity**, not total time. For a total deadline use `AbortSignal.timeout` via `{ signal }` in options (supported by `http.request`).

---

## 16. Graceful shutdown

When you deploy, scale down, or press Ctrl+C, the OS sends `SIGTERM` or `SIGINT`. A naive `process.exit()` kills in-flight requests, and users see errors. A **graceful** shutdown:

1. Stops accepting new connections.
2. Lets in-flight requests finish (with a deadline).
3. Closes other resources (database, queues).
4. Exits with code 0.

```js
import http from 'node:http';

const server = http.createServer((req, res) => {
  setTimeout(() => res.end('done\n'), 2000);   // simulate slow work
});
server.listen(3000);

let shuttingDown = false;

function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(`${signal} received, closing`);

  server.close((err) => {          // fires when all connections have ended
    // close DB pools here
    process.exit(err ? 1 : 0);
  });

  server.closeIdleConnections();   // drop keep-alive sockets with no active request

  setTimeout(() => {               // safety net
    console.error('forced shutdown');
    server.closeAllConnections();  // Node 18.2+
    process.exit(1);
  }, 10_000).unref();
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

Details that matter:

- `server.close()` stops new connections but **does not** close existing keep-alive connections. Without `closeIdleConnections()`, the callback may wait up to `keepAliveTimeout`. (From Node 19, `close()` calls `closeIdleConnections()` itself, but being explicit is harmless.)
- `closeAllConnections()` is the hammer: it kills active requests too. Use it only after the grace period.
- `.unref()` on the timer lets the process exit naturally if everything finished sooner.
- Tell your load balancer first. During shutdown, a readiness endpoint should return 503 so the balancer stops routing traffic (see health checks in the deployment note). Optionally sleep a few seconds before `server.close()` to let that propagate.
- Respond with `Connection: close` for requests that arrive mid-shutdown:

```js
if (shuttingDown) res.setHeader('Connection', 'close');
```

In Kubernetes the default grace period is 30 seconds (`terminationGracePeriodSeconds`). Keep your own deadline below that.

---

## 17. Putting it together: a tiny JSON API

A complete, runnable example combining routing, body parsing with size limit, error handling, and graceful shutdown.

```js
import http from 'node:http';
import { randomUUID } from 'node:crypto';

const todos = new Map();

const send = (res, status, data) => {
  const body = data === undefined ? '' : JSON.stringify(data);
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body),
  });
  res.end(body);
};

async function readJson(req, limit = 100_000) {
  let size = 0;
  const chunks = [];
  for await (const c of req) {
    size += c.length;
    if (size > limit) throw Object.assign(new Error('Payload too large'), { status: 413 });
    chunks.push(c);
  }
  const text = Buffer.concat(chunks).toString();
  try { return text ? JSON.parse(text) : {}; }
  catch { throw Object.assign(new Error('Invalid JSON'), { status: 400 }); }
}

async function handler(req, res) {
  const { pathname } = new URL(req.url, 'http://localhost');
  const parts = pathname.split('/').filter(Boolean);       // ['todos', ':id']

  if (parts[0] !== 'todos') return send(res, 404, { error: 'not found' });

  if (parts.length === 1) {
    if (req.method === 'GET') return send(res, 200, [...todos.values()]);
    if (req.method === 'POST') {
      const { title } = await readJson(req);
      if (typeof title !== 'string' || !title.trim()) {
        return send(res, 422, { error: 'title is required' });
      }
      const todo = { id: randomUUID(), title: title.trim(), done: false };
      todos.set(todo.id, todo);
      res.setHeader('Location', `/todos/${todo.id}`);
      return send(res, 201, todo);
    }
    res.setHeader('Allow', 'GET, POST');
    return send(res, 405, { error: 'method not allowed' });
  }

  const todo = todos.get(parts[1]);
  if (!todo) return send(res, 404, { error: 'no such todo' });
  if (req.method === 'GET') return send(res, 200, todo);
  if (req.method === 'DELETE') { todos.delete(todo.id); return send(res, 204); }
  res.setHeader('Allow', 'GET, DELETE');
  send(res, 405, { error: 'method not allowed' });
}

const server = http.createServer((req, res) => {
  handler(req, res).catch((err) => {
    const status = err.status ?? 500;
    if (status === 500) console.error(err);
    if (res.headersSent) return res.destroy();
    send(res, status, { error: status === 500 ? 'internal error' : err.message });
  });
});

server.listen(3000, () => console.log('http://localhost:3000'));
for (const sig of ['SIGTERM', 'SIGINT']) {
  process.on(sig, () => server.close(() => process.exit(0)));
}
```

Try it:

```bash
curl -i -X POST localhost:3000/todos -H 'content-type: application/json' -d '{"title":"learn http"}'
curl localhost:3000/todos
```

Notes on the design: the error mapping is centralized, the internal message is hidden from clients for 500s, and every route has a distinct 404 or 405 path.

---

## 18. Common mistakes

1. **Forgetting `res.end()`.** The request hangs until the client times out.
2. **Calling `res.end()` twice or writing after it.** Causes `ERR_STREAM_WRITE_AFTER_END`. Guard with `return` after every response.
3. **Setting headers after writing the body.** `ERR_HTTP_HEADERS_SENT`. Always check `res.headersSent` in error handlers.
4. **Not catching errors in async handlers.** An unhandled rejection can crash the process on Node 15 and newer.
5. **Unbounded body reading.** Always set a size limit.
6. **Using `body.length` for `Content-Length`.** Use `Buffer.byteLength`.
7. **Trusting `req.url` or `Host`.** Normalize and validate. Defend against path traversal.
8. **Not draining client responses.** Leaks sockets. Call `res.resume()`.
9. **Assuming `fetch` throws on 404.** It does not. Check `res.ok`.
10. **Ignoring `keepAliveTimeout` behind a proxy.** Leads to sporadic 502s.
11. **Disabling TLS verification** (`rejectUnauthorized: false`) in production.
12. **Calling `process.exit()` in the middle of requests** instead of shutting down gracefully.

---

## Quick Cheat Sheet

```js
// Server
const server = http.createServer(async (req, res) => { ... });
server.listen(port, host, cb);
server.address();                          // { port }
server.close(cb); server.closeIdleConnections(); server.closeAllConnections();

// Request
req.method; req.url; req.headers['content-type']; req.socket.remoteAddress;
for await (const chunk of req) chunks.push(chunk);
const url = new URL(req.url, `http://${req.headers.host}`);

// Response
res.statusCode = 200; res.setHeader(k, v); res.writeHead(status, headers);
res.write(x); res.end(x); res.headersSent; http.STATUS_CODES[404];

// Client
http.get(url, cb); http.request(opts, cb).end(body);
await fetch(url, { method, headers, body, signal: AbortSignal.timeout(5000) });
if (!res.ok) throw new Error(res.status);

// Timeouts
server.headersTimeout = 10_000; server.requestTimeout = 30_000;
server.keepAliveTimeout = 65_000;          // above the load balancer

// Shutdown
process.on('SIGTERM', () => server.close(() => process.exit(0)));
```

| Status | Use |
|---|---|
| 200 / 201 / 204 | OK / created / no content |
| 301 / 302 / 304 | moved / found / not modified |
| 400 / 401 / 403 / 404 | bad request / unauthenticated / forbidden / missing |
| 405 / 409 / 413 / 422 / 429 | wrong method / conflict / too large / validation / rate limit |
| 500 / 502 / 503 / 504 | bug / bad upstream / unavailable / upstream timeout |

---

## Practice Questions

**1. Why must you pass a base to `new URL(req.url, base)`?**

<details>
<summary>Answer</summary>

`req.url` is only the path and query (for example `/users?id=1`), not an absolute URL. The `URL` constructor needs a base to resolve a relative reference. The base only serves parsing; do not treat it as a trusted origin.
</details>

**2. What happens if you never call `res.end()`?**

<details>
<summary>Answer</summary>

The response never completes. The client waits until its own timeout or the server's socket timeouts fire, and the connection stays occupied, which can exhaust resources under load.
</details>

**3. How do you read a JSON body, and what protections do you add?**

<details>
<summary>Answer</summary>

Collect chunks with `for await (const chunk of req)`, `Buffer.concat` them, then `JSON.parse` in a try/catch (400 on a `SyntaxError`). Protect with a maximum byte count (413 when exceeded), check `Content-Type`, and validate the parsed shape.
</details>

**4. Why does `fetch('/missing')` not throw on a 404?**

<details>
<summary>Answer</summary>

`fetch` rejects only when the request cannot complete (network error, DNS failure, abort). An HTTP error status is a valid response, so check `res.ok` or `res.status` yourself.
</details>

**5. What is the difference between 401 and 403, and between 404 and 405?**

<details>
<summary>Answer</summary>

401 means the caller is not authenticated (missing or bad credentials); 403 means authenticated but not permitted. 404 means the resource or path does not exist; 405 means the path exists but not for that method, and the response should include an `Allow` header.
</details>

**6. Why might a Node server behind a load balancer return sporadic 502 errors, and how do you fix it?**

<details>
<summary>Answer</summary>

Node's default `keepAliveTimeout` is 5 seconds, shorter than the balancer's idle timeout. Node can close an idle socket just as the balancer tries to reuse it. Set `server.keepAliveTimeout` higher than the balancer's timeout and `headersTimeout` higher than that.
</details>

**7. Why is `Content-Length: body.length` risky?**

<details>
<summary>Answer</summary>

`length` counts UTF-16 code units, not bytes. For non-ASCII text the byte length is larger, so the declared length is wrong and responses are truncated or hang. Use `Buffer.byteLength(body)`.
</details>

**8. Describe the steps of a graceful shutdown.**

<details>
<summary>Answer</summary>

On SIGTERM: mark the app as shutting down (readiness returns 503), call `server.close()` to stop new connections, close idle keep-alive connections, wait for in-flight requests, close databases and other resources, then exit 0. Add a hard deadline timer that forces exit (using `closeAllConnections()`) if draining takes too long.
</details>

**9. What is the danger of `rejectUnauthorized: false`?**

<details>
<summary>Answer</summary>

It disables certificate validation, so a man-in-the-middle can impersonate the server and read or modify traffic. For private or self-signed certificates, supply the trusted certificate through the `ca` option instead.
</details>

**10. Why must you consume the response body of an `http.request` even if you ignore it?**

<details>
<summary>Answer</summary>

Unread data keeps the socket busy, so it cannot return to the agent's pool and the connection leaks. Calling `res.resume()` discards the data and frees the socket.
</details>
