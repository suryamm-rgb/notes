# Express Built-in and Third-Party Middleware

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Overview and Installation](#1-overview-and-installation)
2. [express.json](#2-expressjson)
3. [express.urlencoded](#3-expressurlencoded)
4. [express.text and express.raw](#4-expresstext-and-expressraw)
5. [express.static](#5-expressstatic)
6. [cors](#6-cors)
7. [helmet](#7-helmet)
8. [morgan](#8-morgan)
9. [compression](#9-compression)
10. [cookie-parser](#10-cookie-parser)
11. [express-rate-limit](#11-express-rate-limit)
12. [Other Handy Middleware](#12-other-handy-middleware)
13. [A Production Baseline Stack](#13-a-production-baseline-stack)
14. [Choosing and Vetting Middleware](#14-choosing-and-vetting-middleware)
15. [Common Mistakes](#15-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

Prerequisite: [03-express-middleware.md](./03-express-middleware.md).

---

## 1. Overview and Installation

Built-in (no install, part of `express`): `express.json`, `express.urlencoded`, `express.text`, `express.raw`, `express.static`.

Third-party (install separately):

```bash
npm install cors helmet morgan compression cookie-parser express-rate-limit
```

All are plain middleware used with `app.use(...)`. Order matters (see note 03). This note covers their options and behavior.

## 2. express.json

Parses bodies with `Content-Type: application/json` and puts the result in `req.body`. Built on `body-parser`.

```js
app.use(express.json());

app.post('/users', (req, res) => {
  res.status(201).json({ received: req.body });
});
```

```bash
curl -X POST localhost:3000/users -H 'Content-Type: application/json' -d '{"name":"Ada"}'
# {"received":{"name":"Ada"}}
```

### Options

| Option | Default | Meaning |
| --- | --- | --- |
| `limit` | `'100kb'` | Max body size (bytes or string like `'1mb'`) |
| `strict` | `true` | Accept only objects and arrays at the top level |
| `type` | `'application/json'` | Which content types to parse (string, array, or function) |
| `inflate` | `true` | Accept compressed (gzip/deflate) request bodies |
| `reviver` | none | Passed to `JSON.parse` |
| `verify` | none | `(req, res, buf, encoding)`; throw to reject. Gives access to the raw bytes |

```js
app.use(express.json({
  limit: '1mb',
  type: ['application/json', 'application/vnd.api+json'],
  verify: (req, res, buf) => { req.rawBody = buf; }, // keep raw bytes for HMAC
}));
```

### Errors it can produce

| Situation | Status | `err.type` |
| --- | --- | --- |
| Invalid JSON | 400 | `entity.parse.failed` |
| Body too large | 413 | `entity.too.large` |
| Wrong charset | 415 | `charset.unsupported` |
| Unsupported encoding | 415 | `encoding.unsupported` |
| Aborted request | 400 | `request.aborted` |

```bash
curl -i -X POST localhost:3000/users -H 'Content-Type: application/json' -d '{oops'
# HTTP/1.1 400 Bad Request
# (HTML error page with SyntaxError)
```

Friendly handling:

```js
app.use((err, req, res, next) => {
  if (err.type === 'entity.parse.failed') {
    return res.status(400).json({ error: 'Invalid JSON body' });
  }
  if (err.type === 'entity.too.large') {
    return res.status(413).json({ error: 'Payload too large' });
  }
  next(err);
});
```

### Per-route limits

A global small limit with a bigger one for a specific route:

```js
app.post('/import', express.json({ limit: '10mb' }), importHandler); // registered BEFORE the global parser
app.use(express.json({ limit: '100kb' }));
```

If the global parser runs first, it already rejected the large body. A body is parsed only once: later parsers see `req._body` set and skip.

### Notes

- With `strict: true`, a body of `"hello"` or `42` is rejected (400). Set `strict: false` to allow primitives.
- Empty body with JSON content type results in `{}` in Express 4 and `undefined`/no parse in Express 5.
- Prototype pollution keys like `__proto__` are parsed as own properties by `JSON.parse`; do not deep-merge request bodies into objects blindly.

## 3. express.urlencoded

Parses HTML form submissions (`application/x-www-form-urlencoded`).

```js
app.use(express.urlencoded({ extended: true }));

app.post('/login', (req, res) => res.json(req.body));
```

```bash
curl -X POST localhost:3000/login -d 'user=ada&pass=secret&tags=a&tags=b'
# {"user":"ada","pass":"secret","tags":["a","b"]}
```

### extended

| `extended` | Library | Example `a[b]=1&a[c]=2` |
| --- | --- | --- |
| `false` | `querystring` | `{"a[b]":"1","a[c]":"2"}` |
| `true` | `qs` | `{"a":{"b":"1","c":"2"}}` |

Express 4 required you to pass `extended` explicitly (it warned if missing); Express 5 defaults it to `false`. Choose `true` only if you need nested objects.

Other options: `limit` (default `100kb`), `parameterLimit` (default `1000`), `type`, `inflate`, `verify`, `depth` (qs nesting depth, default 32).

```js
app.use(express.urlencoded({ extended: true, limit: '50kb', parameterLimit: 100 }));
```

`parameterLimit` and `limit` protect against a denial of service by huge forms.

### HTML form example

```html
<form method="post" action="/contact">
  <input name="email"><textarea name="message"></textarea><button>Send</button>
</form>
```

```js
app.post('/contact', (req, res) => {
  const { email, message } = req.body ?? {};
  res.send(`Thanks ${email}`);
});
```

File inputs (`enctype="multipart/form-data"`) are **not** handled here; use `multer` (note 15).

## 4. express.text and express.raw

### express.text

Parses `text/plain` into a string.

```js
app.post('/note', express.text({ type: 'text/plain', limit: '10kb' }), (req, res) => {
  res.json({ length: req.body.length });
});
```

```bash
curl -X POST localhost:3000/note -H 'Content-Type: text/plain' -d 'hello world'
# {"length":11}
```

### express.raw

Gives a `Buffer`. Required for webhooks that verify signatures over exact bytes, and for binary payloads.

```js
import crypto from 'node:crypto';

app.post('/stripe-webhook', express.raw({ type: 'application/json' }), (req, res) => {
  const sig = req.get('x-signature') ?? '';
  const expected = crypto.createHmac('sha256', process.env.WEBHOOK_SECRET)
    .update(req.body) // Buffer
    .digest('hex');
  const ok = sig.length === expected.length &&
    crypto.timingSafeEqual(Buffer.from(sig), Buffer.from(expected));
  if (!ok) return res.sendStatus(401);
  const event = JSON.parse(req.body.toString('utf8'));
  res.json({ received: event.type });
});
```

Options match `express.json` (`limit`, `type`, `inflate`, `verify`), with `type` default `'application/octet-stream'` for raw and `'text/plain'` for text. Mount raw routes **before** a global `express.json()`.

## 5. express.static

Serves files from a directory with proper MIME types, ETags, `Last-Modified`, range requests, and conditional requests.

```
project/
|-- public/
|   |-- index.html
|   |-- css/style.css
|   `-- img/logo.png
`-- src/server.js
```

```js
import path from 'node:path';

const publicDir = path.join(import.meta.dirname, '..', 'public');
app.use(express.static(publicDir));
```

```bash
curl -i localhost:3000/css/style.css
# HTTP/1.1 200 OK
# Content-Type: text/css; charset=utf-8
# Cache-Control: public, max-age=0
# ETag: W/"2a-18c..."
# Last-Modified: Mon, 01 Dec 2026 09:00:00 GMT

curl localhost:3000/
# <html>... (serves index.html for directory requests)
```

The folder name (`public`) is **not** part of the URL.

### Virtual prefix

```js
app.use('/assets', express.static(publicDir));
// /assets/css/style.css
```

### Multiple directories (first match wins, falls through if missing)

```js
app.use(express.static('public'));
app.use(express.static('uploads'));
```

### Options

| Option | Default | Meaning |
| --- | --- | --- |
| `dotfiles` | `'ignore'` | `'allow'`, `'deny'` (403), `'ignore'` (404) |
| `etag` | `true` | Generate ETags |
| `extensions` | `false` | Try these extensions: `['html','htm']` so `/about` serves `about.html` |
| `fallthrough` | `true` | If file missing call `next()`; `false` sends 404 error |
| `immutable` | `false` | Adds `immutable` to `Cache-Control` (with `maxAge`) |
| `index` | `'index.html'` | Directory index file, or `false` |
| `lastModified` | `true` | Send `Last-Modified` |
| `maxAge` | `0` | Cache lifetime (ms or string like `'1d'`) |
| `redirect` | `true` | Redirect `/dir` to `/dir/` |
| `setHeaders` | none | `(res, filePath, stat)` to set custom headers |

### Production caching strategy

Fingerprinted assets (`app.4f3a9c.js`) can be cached forever; HTML must be revalidated.

```js
app.use(express.static(publicDir, {
  maxAge: '1y',
  immutable: true,
  setHeaders(res, filePath) {
    if (filePath.endsWith('.html')) {
      res.setHeader('Cache-Control', 'no-cache');
    }
  },
}));
```

```bash
curl -I localhost:3000/assets/app.4f3a9c.js
# Cache-Control: public, max-age=31536000, immutable
```

### Single-page app fallback

```js
app.use(express.static(publicDir));
app.get('/{*splat}', (req, res) => {          // Express 5 syntax; v4: app.get('*', ...)
  res.sendFile(path.join(publicDir, 'index.html'));
});
```

Register API routes **before** the fallback so `/api/*` is not swallowed.

### Security

- Never serve the project root; you would expose `.env` and source.
- `dotfiles: 'ignore'` (default) keeps `.git` and `.env` hidden.
- For user uploads, serve from a separate directory and consider a different origin or `Content-Disposition: attachment` to prevent stored XSS via uploaded HTML.
- For heavy traffic, let nginx or a CDN serve static files.

## 6. cors

Browsers block cross-origin requests from JavaScript unless the server opts in with CORS headers. `cors` sets them.

```js
import cors from 'cors';

app.use(cors()); // allow all origins (Access-Control-Allow-Origin: *)
```

```bash
curl -i -H 'Origin: https://app.example.com' localhost:3000/api/data
# Access-Control-Allow-Origin: *
```

### Realistic configuration

```js
const allowed = ['https://app.example.com', 'https://admin.example.com'];

app.use(cors({
  origin(origin, callback) {
    // requests without Origin (curl, server-to-server) have origin === undefined
    if (!origin || allowed.includes(origin)) return callback(null, true);
    callback(new Error('Not allowed by CORS'));
  },
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  exposedHeaders: ['X-Request-Id', 'X-Total-Count'],
  credentials: true,    // allow cookies / Authorization with fetch credentials: 'include'
  maxAge: 86400,        // cache preflight for a day
}));
```

### Options

| Option | Meaning |
| --- | --- |
| `origin` | `true` (reflect), `false`, string, RegExp, array, or function |
| `methods` | `Access-Control-Allow-Methods` (default `GET,HEAD,PUT,PATCH,POST,DELETE`) |
| `allowedHeaders` | `Access-Control-Allow-Headers` (default: reflect request headers) |
| `exposedHeaders` | Headers JS may read from the response |
| `credentials` | Adds `Access-Control-Allow-Credentials: true` |
| `maxAge` | Preflight cache seconds |
| `preflightContinue` | Pass `OPTIONS` on to next handler |
| `optionsSuccessStatus` | Status for preflight (default 204) |

### Preflight

Non-simple requests (JSON `Content-Type`, custom headers, PUT/DELETE) trigger an `OPTIONS` preflight first.

```bash
curl -i -X OPTIONS localhost:3000/api/data \
  -H 'Origin: https://app.example.com' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: content-type,authorization'
# HTTP/1.1 204 No Content
# Access-Control-Allow-Origin: https://app.example.com
# Access-Control-Allow-Methods: GET,POST,PUT,PATCH,DELETE
# Access-Control-Allow-Headers: Content-Type,Authorization
# Access-Control-Allow-Credentials: true
# Access-Control-Max-Age: 86400
# Vary: Origin
```

`app.use(cors())` already answers preflight for all routes. For per-route CORS use `app.get('/x', cors(opts), handler)`, and enable preflight with `app.options('/x', cors(opts))`.

### Rules to remember

- With `credentials: true`, `origin` cannot be `*`; the browser rejects it. Use an explicit origin (the `cors` package reflects the matching one).
- CORS is enforced by **browsers**, not by the server. It does not protect your API from curl or other servers; use authentication.
- Place `cors()` before routes and before auth middleware, otherwise a 401 response lacks CORS headers and the browser reports a confusing CORS error.
- CORS is not CSRF protection; cookies still get sent with simple requests, so use `SameSite` and CSRF tokens.

## 7. helmet

Sets a collection of HTTP response headers that harden the app against common web attacks (XSS, clickjacking, MIME sniffing, protocol downgrade).

```js
import helmet from 'helmet';

app.use(helmet());
```

```bash
curl -i localhost:3000/
# Content-Security-Policy: default-src 'self';base-uri 'self';font-src 'self' https: data:;form-action 'self';frame-ancestors 'self';img-src 'self' data:;object-src 'none';script-src 'self';script-src-attr 'none';style-src 'self' https: 'unsafe-inline';upgrade-insecure-requests
# Cross-Origin-Opener-Policy: same-origin
# Cross-Origin-Resource-Policy: same-origin
# Origin-Agent-Cluster: ?1
# Referrer-Policy: no-referrer
# Strict-Transport-Security: max-age=31536000; includeSubDomains
# X-Content-Type-Options: nosniff
# X-DNS-Prefetch-Control: off
# X-Download-Options: noopen
# X-Frame-Options: SAMEORIGIN
# X-Permitted-Cross-Domain-Policies: none
# X-XSS-Protection: 0
```

`X-Powered-By` is removed as well.

### What each header does

| Header | Purpose |
| --- | --- |
| `Content-Security-Policy` | Restrict where scripts, styles, images may load from (main XSS defense) |
| `Strict-Transport-Security` | Force HTTPS for future visits |
| `X-Content-Type-Options: nosniff` | Stop MIME sniffing |
| `X-Frame-Options` | Anti-clickjacking (also `frame-ancestors` in CSP) |
| `Referrer-Policy` | Control the `Referer` header |
| `Cross-Origin-*-Policy` | Isolation from other origins |
| `X-XSS-Protection: 0` | Disables the buggy legacy XSS auditor |

### Customizing

```js
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", 'https://cdn.example.com'],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", 'data:', 'https://images.example.com'],
      connectSrc: ["'self'", 'https://api.example.com'],
    },
  },
  crossOriginResourcePolicy: { policy: 'cross-origin' }, // if other sites embed your images
  hsts: { maxAge: 63072000, includeSubDomains: true, preload: true },
  frameguard: { action: 'deny' },
}));

// disable one piece
app.use(helmet({ contentSecurityPolicy: false }));
```

### Pure JSON APIs

An API returning only JSON does not need a strict CSP, but the rest of helmet's defaults are still harmless and useful. Use report-only mode to test a policy safely:

```js
helmet({ contentSecurityPolicy: { reportOnly: true, directives: { defaultSrc: ["'self'"], reportUri: '/csp-report' } } })
```

HSTS only matters over HTTPS; browsers ignore it over HTTP. Be careful with `preload` because it is hard to undo.

## 8. morgan

HTTP request logger. Logs one line per request when the response finishes.

```js
import morgan from 'morgan';

app.use(morgan('dev'));
```

```bash
curl localhost:3000/users/5
# console: GET /users/5 200 3.214 ms - 24
```

### Predefined formats

| Format | Example output |
| --- | --- |
| `dev` | `GET /users 200 3.2 ms - 24` (colored by status) |
| `tiny` | `GET /users 200 24 - 3.2 ms` |
| `short` | `::1 GET /users HTTP/1.1 200 24 - 3.2 ms` |
| `common` | Apache common log: `::1 - - [11/Dec/2026:10:00:00 +0000] "GET /users HTTP/1.1" 200 24` |
| `combined` | `common` plus referrer and user-agent (use in production) |

### Custom format and tokens

```js
morgan.token('id', (req) => req.id);
morgan.token('user', (req) => req.user?.id ?? 'anon');

app.use(morgan(':id :user :method :url :status :res[content-length] - :response-time ms'));
// 6f1c.. 42 GET /orders 200 512 - 4.8 ms
```

Built-in tokens: `:method :url :status :response-time :total-time :remote-addr :remote-user :date :http-version :referrer :user-agent :req[header] :res[header]`.

### Write to a file or a logger

```js
import fs from 'node:fs';

const stream = fs.createWriteStream(path.join(import.meta.dirname, 'access.log'), { flags: 'a' });
app.use(morgan('combined', { stream }));

// route through a structured logger (pino, winston)
app.use(morgan('tiny', { stream: { write: (msg) => logger.info(msg.trim()) } }));
```

### Skip some requests

```js
app.use(morgan('combined', {
  skip: (req, res) => req.path === '/health' || res.statusCode < 400, // log only errors
}));
```

### JSON logs

```js
app.use(morgan((tokens, req, res) => JSON.stringify({
  method: tokens.method(req, res),
  url: tokens.url(req, res),
  status: Number(tokens.status(req, res)),
  ms: Number(tokens['response-time'](req, res)),
  ip: req.ip,
})));
```

### Notes

- Put morgan **early** so that it times the whole chain, but after any middleware that sets values you log (request id).
- `immediate: true` logs on request instead of response (no status available).
- For production observability prefer structured loggers such as `pino-http` (note 18).
- Never log request bodies, tokens or passwords.

## 9. compression

Compresses response bodies (gzip, deflate, and brotli in newer versions) to reduce bandwidth.

```js
import compression from 'compression';

app.use(compression());
```

```bash
curl -i -H 'Accept-Encoding: gzip' localhost:3000/big-json
# HTTP/1.1 200 OK
# Content-Encoding: gzip
# Vary: Accept-Encoding
# Transfer-Encoding: chunked

curl -s -H 'Accept-Encoding: gzip' localhost:3000/big-json --output - | gunzip | head -c 100
```

### Options

| Option | Default | Meaning |
| --- | --- | --- |
| `threshold` | `1kb` | Do not compress smaller bodies |
| `level` | zlib default (-1, about 6) | 0 (none) to 9 (max) |
| `filter` | checks `Content-Type` compressibility | `(req, res) => boolean` |
| `memLevel`, `chunkSize`, `windowBits`, `strategy` | zlib defaults | Fine tuning |
| `brotli` | enabled in v1.8+ | `{ params: {...} }` |

```js
app.use(compression({
  threshold: 512,
  level: 6,
  filter: (req, res) => {
    if (req.headers['x-no-compression']) return false;
    return compression.filter(req, res); // default behavior
  },
}));
```

### Notes

- Only compress compressible types (text, JSON, JS, CSS, SVG). Images and video are already compressed, and the default filter skips them.
- Compression costs CPU. At scale, terminate compression at nginx or a CDN and skip it in Node.
- For SSE or streaming responses, skip compression or call `res.flush()` after each write, otherwise data is buffered:

```js
app.get('/stream', (req, res) => {
  res.set('Content-Type', 'text/event-stream');
  res.write('data: hi\n\n');
  res.flush(); // provided by compression
});
```

- Compressing responses that mix secrets and attacker-controlled input can enable BREACH-style attacks; use CSRF token masking for HTML forms.

## 10. cookie-parser

Parses the `Cookie` header into `req.cookies` and verifies signed cookies into `req.signedCookies`.

```js
import cookieParser from 'cookie-parser';

app.use(cookieParser(process.env.COOKIE_SECRET));
```

```js
app.get('/set', (req, res) => {
  res.cookie('theme', 'dark', { maxAge: 900000, httpOnly: true });
  res.cookie('uid', '42', { signed: true, httpOnly: true });
  res.send('ok');
});

app.get('/get', (req, res) => {
  res.json({ cookies: req.cookies, signed: req.signedCookies });
});
```

```bash
curl -c jar.txt localhost:3000/set
# ok
curl -b jar.txt localhost:3000/get
# {"cookies":{"theme":"dark"},"signed":{"uid":"42"}}
```

### Details

| Feature | Behavior |
| --- | --- |
| Secret | A string or an array (rotate: first signs, all verify) |
| Signed cookie | Stored as `s:42.<signature>`; tampering yields `false` in `req.signedCookies` |
| JSON cookies | Values starting with `j:` are parsed as JSON |
| Decoding | Values are URI-decoded |

```js
app.use(cookieParser(['newSecret', 'oldSecret'])); // secret rotation
```

Signed does **not** mean encrypted: users can read the value, just not forge it. Do not store secrets in cookies.

If you use `express-session`, you do not need `cookie-parser` (session reads its own cookie), and loading both with different secrets causes confusion.

## 11. express-rate-limit

Limits repeated requests from the same client to protect against brute force and abuse.

```js
import { rateLimit } from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,   // 15 minutes
  limit: 100,                 // each IP: 100 requests per window (named `max` in older versions)
  standardHeaders: 'draft-7', // RateLimit-* headers
  legacyHeaders: false,       // disable X-RateLimit-*
  message: { error: 'Too many requests, try again later.' },
});

app.use(limiter);
```

```bash
curl -i localhost:3000/
# HTTP/1.1 200 OK
# RateLimit: limit=100, remaining=99, reset=900
# RateLimit-Policy: 100;w=900

# after 100 hits
# HTTP/1.1 429 Too Many Requests
# Retry-After: 812
# {"error":"Too many requests, try again later."}
```

### Options

| Option | Meaning |
| --- | --- |
| `windowMs` | Window length in ms |
| `limit` (`max`) | Max hits per window; may be a function |
| `message` | Body on limit (string, object or function) |
| `statusCode` | Default 429 |
| `standardHeaders` | `'draft-6'`, `'draft-7'`, `'draft-8'` or `false` |
| `legacyHeaders` | `X-RateLimit-*` headers |
| `keyGenerator` | `(req, res) => string`; default is the IP |
| `skip` | `(req, res) => boolean` to bypass |
| `skipSuccessfulRequests` | Count only failures (great for login) |
| `handler` | Custom response function |
| `store` | Where counters live (default: in memory) |

### Stricter limit on sensitive routes

```js
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5,
  skipSuccessfulRequests: true,
  keyGenerator: (req) => `${req.ip}:${req.body?.email ?? ''}`,
});

app.post('/login', express.json(), loginLimiter, loginHandler);
```

### Shared store for multiple instances

The default memory store is per process; behind a load balancer or with the cluster module each process counts separately. Use Redis:

```js
import { RedisStore } from 'rate-limit-redis';
import { createClient } from 'redis';

const client = createClient({ url: process.env.REDIS_URL });
await client.connect();

app.use(rateLimit({
  windowMs: 60_000,
  limit: 60,
  store: new RedisStore({ sendCommand: (...args) => client.sendCommand(args) }),
}));
```

### Behind a proxy

If `trust proxy` is not set, every user shares the proxy IP and everyone is limited together:

```js
app.set('trust proxy', 1);
```

The library warns about this misconfiguration at startup (`ERR_ERL_UNEXPECTED_X_FORWARDED_FOR`). More patterns in note 19.

## 12. Other Handy Middleware

| Package | Use | Snippet |
| --- | --- | --- |
| `express-session` | Server sessions | `app.use(session({ secret, resave: false, saveUninitialized: false }))` |
| `multer` | multipart uploads | `upload.single('avatar')` |
| `http-errors` | Create errors | `next(createError(404))` |
| `method-override` | PUT/DELETE from forms | `app.use(methodOverride('_method'))` |
| `response-time` | `X-Response-Time` header | `app.use(responseTime())` |
| `connect-timeout` | Request timeout | `app.use(timeout('5s'))` |
| `hpp` | HTTP parameter pollution protection | `app.use(hpp())` |
| `express-mongo-sanitize` | Strip `$` keys (NoSQL injection) | `app.use(mongoSanitize())` |
| `csrf-csrf` | CSRF tokens (double-submit) | cookie-based tokens |
| `express-validator`, `zod` | Validation | route-level |
| `pino-http` | Structured request logs | `app.use(pinoHttp())` |
| `swagger-ui-express` | API docs | `app.use('/docs', swaggerUi.serve, swaggerUi.setup(spec))` |
| `serve-index` | Directory listings | `app.use('/files', serveIndex('files'))` |
| `vhost` | Subdomain routing | `app.use(vhost('api.example.com', apiApp))` |

## 13. A Production Baseline Stack

```js
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';
import morgan from 'morgan';
import compression from 'compression';
import cookieParser from 'cookie-parser';
import { rateLimit } from 'express-rate-limit';

const app = express();

app.disable('x-powered-by');
app.set('trust proxy', 1);

app.use(helmet());
app.use(cors({ origin: process.env.CORS_ORIGIN?.split(','), credentials: true }));
if (process.env.NODE_ENV !== 'test') app.use(morgan('combined'));
app.use(compression());
app.use(rateLimit({ windowMs: 60_000, limit: 120, standardHeaders: 'draft-7', legacyHeaders: false }));

app.use(express.json({ limit: '100kb' }));
app.use(express.urlencoded({ extended: false, limit: '100kb' }));
app.use(cookieParser(process.env.COOKIE_SECRET));

app.use(express.static('public', { maxAge: '1d' }));

app.get('/health', (req, res) => res.json({ status: 'ok' }));
// app.use('/api', apiRouter);

app.use((req, res) => res.status(404).json({ error: 'Not Found' }));
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  const status = err.status ?? err.statusCode ?? 500;
  res.status(status).json({ error: status === 500 ? 'Internal Server Error' : err.message });
});

export default app;
```

```bash
curl -i localhost:3000/health
# HTTP/1.1 200 OK
# Strict-Transport-Security: max-age=31536000; includeSubDomains
# RateLimit: limit=120, remaining=119, reset=60
# Content-Type: application/json; charset=utf-8
# {"status":"ok"}
```

Why this order: helmet and cors first so all responses (including errors and 429s) carry their headers; logging before throttling so rejected requests are recorded; rate limit before body parsing so abusive clients cannot make you parse big payloads; parsers before routes.

## 14. Choosing and Vetting Middleware

Questions to ask before adding a package:

1. Is it maintained (recent releases, open security issues)? Check `npm audit` and the repo.
2. Does it support Express 5 and your Node version?
3. What does it do on **every** request (performance overhead)?
4. Does it touch sensitive data (cookies, bodies, headers)?
5. Can native Node or Express do it in ten lines instead?

Measuring overhead:

```js
app.use((req, res, next) => {
  const start = performance.now();
  res.on('finish', () => console.log('total', (performance.now() - start).toFixed(2)));
  next();
});
```

Pin versions (lockfile), run `npm audit` in CI, and prefer small, focused packages over omnibus ones.

## 15. Common Mistakes

| Mistake | Result | Fix |
| --- | --- | --- |
| `cors()` after routes | Missing CORS headers | Register before routes |
| `origin: '*'` with `credentials: true` | Browser blocks | Explicit origin list |
| Trusting CORS as auth | API open to non-browser clients | Authenticate and authorize |
| `express.json()` after a webhook route needing raw body | Signature mismatch | Mount `express.raw` for that route first |
| Parsing body twice | Second parser skipped silently | One parser per content type |
| Rate limiter without `trust proxy` | All users share one bucket | `app.set('trust proxy', 1)` |
| In-memory rate limit with multiple instances | Limits not enforced globally | Redis store |
| Serving project root as static | `.env` and source exposed | Serve only `public/` |
| Compressing SSE without `flush()` | Events delayed | Disable or call `res.flush()` |
| Logging full bodies in morgan | Secrets in logs | Log metadata only |
| Overly strict CSP breaking the app | Blank pages, blocked scripts | Start with `reportOnly` |
| Using default 100kb limit for uploads | `413` errors | Raise per-route limit or use multer |
| Adding `cookie-parser` secret mismatch with session | Cookies unreadable | Single source of secrets |

---

## Quick Cheat Sheet

```js
app.use(express.json({ limit: '1mb' }));                  // JSON bodies
app.use(express.urlencoded({ extended: false }));         // form bodies
app.use(express.text());                                  // text/plain
app.use(express.raw({ type: 'application/json' }));       // Buffer (webhooks)
app.use('/assets', express.static('public', { maxAge: '1y', immutable: true }));

app.use(helmet());
app.use(cors({ origin: ['https://app.example.com'], credentials: true }));
app.use(morgan('combined'));                              // or 'dev'
app.use(compression({ threshold: 1024 }));
app.use(cookieParser(process.env.COOKIE_SECRET));
app.use(rateLimit({ windowMs: 15 * 60_000, limit: 100, standardHeaders: 'draft-7', legacyHeaders: false }));
```

| Middleware | Key options | Default gotcha |
| --- | --- | --- |
| `express.json` | `limit`, `strict`, `type`, `verify` | 100kb limit; `req.body` undefined if skipped (v5) |
| `express.urlencoded` | `extended`, `limit`, `parameterLimit` | `extended` false in v5 |
| `express.static` | `maxAge`, `immutable`, `index`, `extensions`, `dotfiles`, `fallthrough` | `maxAge` 0 |
| `cors` | `origin`, `credentials`, `methods`, `maxAge` | `*` origin |
| `helmet` | `contentSecurityPolicy`, `hsts`, `frameguard` | Strict CSP may break inline scripts |
| `morgan` | format, `skip`, `stream` | Logs on response finish |
| `compression` | `threshold`, `level`, `filter` | Buffers SSE |
| `cookie-parser` | secret(s) | `req.cookies` undefined without it |
| `express-rate-limit` | `windowMs`, `limit`, `store`, `keyGenerator` | Memory store per process |

## Practice Questions

1. What is the default body size limit of `express.json()` and what happens when it is exceeded?

<details>
<summary>Answer</summary>

`100kb`. Larger bodies cause a `413 Payload Too Large` error (`err.type === 'entity.too.large'`) which you can handle in the error middleware, or raise with the `limit` option.
</details>

2. What does `extended` do in `express.urlencoded`, and what is the default in Express 5?

<details>
<summary>Answer</summary>

`false` uses Node's `querystring` (flat keys); `true` uses the `qs` library, which supports nested objects and arrays like `a[b]=1`. In Express 5 the default is `false`.
</details>

3. How do you verify a webhook signature when you also use a global `express.json()`?

<details>
<summary>Answer</summary>

Either mount `express.raw({ type: 'application/json' })` on the webhook route before the global JSON parser so `req.body` is a Buffer, or use the `verify` option of `express.json` to save `req.rawBody`. Then compute an HMAC over the exact bytes and compare using `crypto.timingSafeEqual`.
</details>

4. How would you serve fingerprinted assets with long caching but HTML revalidated?

<details>
<summary>Answer</summary>

Use `express.static(dir, { maxAge: '1y', immutable: true, setHeaders })` and in `setHeaders` set `Cache-Control: no-cache` for `.html` files.
</details>

5. Why does `cors({ origin: '*', credentials: true })` fail, and what is the fix?

<details>
<summary>Answer</summary>

Browsers refuse credentialed requests when `Access-Control-Allow-Origin` is `*`. Provide an explicit origin or allowlist (the `cors` package then echoes the request origin and adds `Vary: Origin`).
</details>

6. Does CORS protect your API from unauthorized clients?

<details>
<summary>Answer</summary>

No. CORS is enforced only by browsers to restrict cross-origin JavaScript. Non-browser clients (curl, servers) ignore it, so you still need authentication and authorization.
</details>

7. Name four headers helmet sets and the threat each addresses.

<details>
<summary>Answer</summary>

`Content-Security-Policy` (XSS and injection), `Strict-Transport-Security` (HTTPS downgrade), `X-Content-Type-Options: nosniff` (MIME sniffing), `X-Frame-Options`/`frame-ancestors` (clickjacking). Also `Referrer-Policy` and Cross-Origin policies.
</details>

8. How do you make morgan write JSON lines into your logger and skip health checks?

<details>
<summary>Answer</summary>

Pass a function format returning `JSON.stringify({...})` with tokens, set `stream: { write: (m) => logger.info(m.trim()) }`, and `skip: (req) => req.path === '/health'`.
</details>

9. Why can compression break Server-Sent Events, and how do you fix it?

<details>
<summary>Answer</summary>

Compression buffers output until enough data accumulates, delaying events. Skip compression for the SSE route using the `filter` option, or call `res.flush()` after each write.
</details>

10. Your rate limiter blocks everyone at once behind nginx, and counts differ between two Node instances. What are the two fixes?

<details>
<summary>Answer</summary>

Set `app.set('trust proxy', 1)` so `req.ip` is the real client from `X-Forwarded-For` rather than the proxy, and use a shared store such as Redis (`rate-limit-redis`) so all instances count against the same counters.
</details>
