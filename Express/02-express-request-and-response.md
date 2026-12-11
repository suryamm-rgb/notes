# Express Request and Response

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The req and res Objects](#1-the-req-and-res-objects)
2. [Request URL and Method Properties](#2-request-url-and-method-properties)
3. [Request Headers](#3-request-headers)
4. [Request Body](#4-request-body)
5. [Cookies](#5-cookies)
6. [Client Information and Proxies](#6-client-information-and-proxies)
7. [Response Basics: send, json, end](#7-response-basics-send-json-end)
8. [Status Codes](#8-status-codes)
9. [Response Headers and Content Type](#9-response-headers-and-content-type)
10. [Redirects](#10-redirects)
11. [Rendering Views](#11-rendering-views)
12. [Sending Files and Downloads](#12-sending-files-and-downloads)
13. [Content Negotiation](#13-content-negotiation)
14. [Streaming Responses](#14-streaming-responses)
15. [res.locals and Passing Data](#15-reslocals-and-passing-data)
16. [Response Lifecycle and Pitfalls](#16-response-lifecycle-and-pitfalls)
17. [Common Mistakes](#17-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

Prerequisite: [01-express-routing.md](./01-express-routing.md). Node streams are covered in `../Node`.

---

## 1. The req and res Objects

Every handler receives `(req, res)`.

- `req` extends Node's `http.IncomingMessage` (a readable stream of the request).
- `res` extends Node's `http.ServerResponse` (a writable stream for the response).

Express adds helpers to both but you can still use all native Node members (`req.on('data')`, `res.write()`, `res.end()`, `res.statusCode`, `res.setHeader()`).

```js
app.get('/who', (req, res) => {
  res.json({
    isNodeReq: req instanceof (await import('node:http')).IncomingMessage,
  });
});
```

(Illustrative only; it simply confirms Express objects inherit from Node's classes.)

The request travels **in** through `req`; you build the answer through `res`. Exactly one response must be sent per request.

## 2. Request URL and Method Properties

Given `GET http://localhost:3000/api/users/5?active=true&tag=a&tag=b` handled by a router mounted at `/api`:

```js
const api = express.Router();
api.get('/users/:id', (req, res) => {
  res.json({
    method: req.method,            // 'GET'
    url: req.url,                  // '/users/5?active=true&tag=a&tag=b' (relative to mount)
    originalUrl: req.originalUrl,  // '/api/users/5?active=true&tag=a&tag=b'
    baseUrl: req.baseUrl,          // '/api'
    path: req.path,                // '/users/5'
    params: req.params,            // { id: '5' }
    query: req.query,              // { active: 'true', tag: ['a','b'] }
    protocol: req.protocol,        // 'http'
    secure: req.secure,            // false
    hostname: req.hostname,        // 'localhost'
    host: req.host,                // 'localhost:3000' in Express 5 (hostname only in 4)
    subdomains: req.subdomains,    // [] for localhost
    route: req.route?.path,        // '/users/:id'
  });
});
app.use('/api', api);
```

```bash
curl 'localhost:3000/api/users/5?active=true&tag=a&tag=b'
# {"method":"GET","url":"/users/5?active=true&tag=a&tag=b","originalUrl":"/api/users/5?active=true&tag=a&tag=b","baseUrl":"/api","path":"/users/5","params":{"id":"5"},"query":{"active":"true","tag":["a","b"]},"protocol":"http","secure":false,"hostname":"localhost","host":"localhost:3000","subdomains":[],"route":"/users/:id"}
```

Key distinctions:

| Property | Meaning | Changes when mounted |
| --- | --- | --- |
| `req.originalUrl` | Full URL as received | Never |
| `req.url` | URL relative to the current mount point | Yes (prefix stripped) |
| `req.baseUrl` | The mount prefix | Yes |
| `req.path` | Pathname only (no query) | Yes (relative) |

Use `originalUrl` for logging and redirects back to the user; use `path` for logic inside a router.

### Parsing the URL yourself

```js
const url = new URL(req.originalUrl, `${req.protocol}://${req.host}`);
url.searchParams.get('active'); // 'true'
```

### Method override

`req.method` is what the client sent. HTML forms can only send GET and POST; the `method-override` middleware maps a hidden `_method` field to PUT/DELETE if you use plain forms.

## 3. Request Headers

Node lowercases header names in `req.headers`.

```js
app.get('/headers', (req, res) => {
  res.json({
    all: req.headers,
    ua: req.get('User-Agent'),            // case-insensitive getter
    ct: req.get('content-type') ?? null,
    auth: req.header('Authorization') ?? null, // alias of req.get
  });
});
```

```bash
curl -H 'Authorization: Bearer abc' -H 'X-Request-Id: 42' localhost:3000/headers
# {"all":{"host":"localhost:3000","user-agent":"curl/8.7.1","accept":"*/*","authorization":"Bearer abc","x-request-id":"42"},"ua":"curl/8.7.1","ct":null,"auth":"Bearer abc"}
```

Useful header-driven helpers:

```js
req.is('json');            // checks Content-Type: 'application/json' -> 'json' | false | null
req.is('application/*');   // pattern match
req.accepts('json');       // content negotiation (section 13)
req.acceptsLanguages('en', 'fr');
req.fresh;                 // true if client cache is still valid (ETag / If-None-Match)
req.stale;                 // !fresh
req.xhr;                   // true if X-Requested-With: XMLHttpRequest
```

### Reading a bearer token

```js
function getBearerToken(req) {
  const header = req.get('Authorization') ?? '';
  const [scheme, token] = header.split(' ');
  return scheme?.toLowerCase() === 'bearer' ? token : null;
}
```

### Duplicate headers

Node joins repeated headers with `, ` (except `Set-Cookie`, which stays an array and cookies are request `Cookie`, a single header).

### Never trust headers

Clients control them. `X-Forwarded-For`, `Host`, `Origin`, `Referer` can all be forged unless set by your own trusted proxy. See section 6.

## 4. Request Body

Express does **not** parse request bodies by default. You register parsers (details in note 04).

```js
app.use(express.json());                         // application/json
app.use(express.urlencoded({ extended: true })); // application/x-www-form-urlencoded
app.use(express.text());                         // text/plain
app.use(express.raw({ type: 'application/octet-stream', limit: '5mb' }));
```

After a parser runs, the result is in `req.body`.

```js
app.post('/echo', (req, res) => {
  res.json({ contentType: req.get('content-type'), body: req.body });
});
```

```bash
# JSON
curl -X POST localhost:3000/echo -H 'Content-Type: application/json' -d '{"name":"Ada","age":36}'
# {"contentType":"application/json","body":{"name":"Ada","age":36}}

# Form
curl -X POST localhost:3000/echo -d 'name=Ada&age=36'
# {"contentType":"application/x-www-form-urlencoded","body":{"name":"Ada","age":"36"}}

# No Content-Type match / parser skipped
curl -X POST localhost:3000/echo -H 'Content-Type: text/plain' -d 'hello'
# {"contentType":"text/plain","body":undefined}   // omitted from JSON in Express 5; 'body' key missing
```

In Express 5, `req.body` is `undefined` if no parser handled the request. In Express 4 it was `{}`. Defensive code:

```js
const { name, age } = req.body ?? {};
```

### Bad JSON

```bash
curl -X POST localhost:3000/echo -H 'Content-Type: application/json' -d '{bad json'
# Express default error HTML: SyntaxError: Expected property name ...   (status 400)
```

The parser throws an error with `err.status === 400` and `err.type === 'entity.parse.failed'`. Catch it in an error handler to return friendly JSON (see note 05).

### Body size

The default limit is `100kb`. Larger bodies get `413 Payload Too Large`. Configure: `express.json({ limit: '1mb' })`.

### Reading the raw stream yourself

If you skip parsers, the request is a readable stream:

```js
app.post('/raw', async (req, res) => {
  const chunks = [];
  for await (const chunk of req) chunks.push(chunk);
  const text = Buffer.concat(chunks).toString('utf8');
  res.json({ length: text.length });
});
```

Do not do this after a body parser ran: the stream will already be consumed.

### Raw body for webhook signature verification

Stripe/GitHub verify an HMAC of the **exact bytes**. Parsed-then-restringified JSON will not match.

```js
app.post('/webhook', express.raw({ type: 'application/json' }), (req, res) => {
  // req.body is a Buffer here
  const signature = req.get('x-signature');
  // verify HMAC with req.body ...
  const event = JSON.parse(req.body.toString('utf8'));
  res.sendStatus(200);
});
```

Register this route **before** a global `express.json()`, or use the `verify` option of `express.json`.

### Multipart (file uploads)

Not handled by built-in parsers. Use `multer` or `busboy` (note 15).

## 5. Cookies

### Reading

Install `cookie-parser` to populate `req.cookies` and `req.signedCookies`:

```bash
npm install cookie-parser
```

```js
import cookieParser from 'cookie-parser';
app.use(cookieParser(process.env.COOKIE_SECRET)); // secret enables signed cookies

app.get('/read', (req, res) => {
  res.json({ cookies: req.cookies, signed: req.signedCookies });
});
```

```bash
curl -H 'Cookie: theme=dark; lang=en' localhost:3000/read
# {"cookies":{"theme":"dark","lang":"en"},"signed":{}}
```

Without `cookie-parser`, `req.cookies` is `undefined`; read the raw header with `req.get('cookie')`.

### Setting: res.cookie

```js
app.get('/login', (req, res) => {
  res.cookie('sid', 'abc123', {
    httpOnly: true,           // JavaScript cannot read it (blocks XSS theft)
    secure: true,             // HTTPS only
    sameSite: 'lax',          // 'strict' | 'lax' | 'none' (CSRF protection)
    maxAge: 1000 * 60 * 60,   // ms. 1 hour
    path: '/',
    // domain: '.example.com',
    // signed: true,          // HMAC-signed, needs cookieParser(secret)
  });
  res.send('cookie set');
});
```

```bash
curl -i localhost:3000/login
# HTTP/1.1 200 OK
# Set-Cookie: sid=abc123; Max-Age=3600; Path=/; Expires=Thu, 11 Dec 2026 11:00:00 GMT; HttpOnly; Secure; SameSite=Lax
# cookie set
```

| Option | Purpose |
| --- | --- |
| `httpOnly` | Hide from `document.cookie` |
| `secure` | Only sent over HTTPS (needs `trust proxy` behind a proxy) |
| `sameSite` | Limit cross-site sending. `'none'` requires `secure: true` |
| `maxAge` | Lifetime in **milliseconds** in Express (`Max-Age` header is seconds) |
| `expires` | Absolute `Date` |
| `signed` | Tamper-evident (not encrypted) |
| `partitioned` | CHIPS partitioned cookies |

Signed cookies:

```js
res.cookie('uid', '42', { signed: true });
req.signedCookies.uid; // '42', or false if tampered
```

### Clearing

```js
res.clearCookie('sid', { path: '/', httpOnly: true, secure: true, sameSite: 'lax' });
```

The options (path, domain) must match those used when setting, or the browser keeps the cookie. Cookies are covered in depth in note 12.

## 6. Client Information and Proxies

```js
app.get('/me', (req, res) => {
  res.json({
    ip: req.ip,        // client IP
    ips: req.ips,      // proxy chain when trust proxy is set
    protocol: req.protocol,
    secure: req.secure,
  });
});
```

Behind nginx/ALB without configuration:

```bash
# ip -> '::ffff:10.0.0.5' (proxy), protocol -> 'http'
```

Enable proxy trust:

```js
app.set('trust proxy', 1);                 // trust the first hop
// app.set('trust proxy', 'loopback');     // trust localhost proxy only
// app.set('trust proxy', ['10.0.0.0/8']); // trust a CIDR
```

Then `req.ip` comes from `X-Forwarded-For` and `req.protocol` from `X-Forwarded-Proto`. Never use `trust proxy: true` on a public server without a proxy that overwrites those headers, or clients can spoof their IP and bypass rate limits.

IPv4-mapped IPv6 addresses (`::ffff:127.0.0.1`) are common in Node; normalize when comparing.

## 7. Response Basics: send, json, end

### res.send

Sends a response and ends it. It picks `Content-Type` by body type:

| Argument | Content-Type | Notes |
| --- | --- | --- |
| string | `text/html; charset=utf-8` | HTML by default |
| Buffer | `application/octet-stream` | Raw bytes |
| object / array | `application/json` | Calls `res.json` |
| boolean / number | JSON | Numbers are NOT treated as status codes in v5 |

```js
app.get('/s1', (req, res) => res.send('<h1>Hi</h1>'));
app.get('/s2', (req, res) => res.send({ a: 1 }));
app.get('/s3', (req, res) => res.send(Buffer.from('bytes')));
```

```bash
curl -i localhost:3000/s1
# Content-Type: text/html; charset=utf-8
# <h1>Hi</h1>

curl -i localhost:3000/s2
# Content-Type: application/json; charset=utf-8
# {"a":1}
```

`res.send` also sets `Content-Length` and a weak `ETag`, and answers `304 Not Modified` if the client cache is fresh.

### res.json

```js
res.json({ ok: true, items: [] });
res.json(null);          // sends 'null'
res.json([1, 2, 3]);
```

Uses `JSON.stringify` honoring app settings `json replacer`, `json spaces`, `json escape`. Values that JSON cannot represent (`undefined`, functions, `BigInt` throws) need care:

```js
res.json({ id: 10n }); // TypeError: Do not know how to serialize a BigInt
res.json({ id: 10n.toString() }); // fine
```

Dates become ISO strings; `Map`/`Set` become `{}`; convert them first. Objects with a `toJSON()` method are respected.

### res.jsonp

Legacy JSONP support (`?callback=fn`). Avoid unless required; it enables cross-site script inclusion.

### res.end and res.write (Node-native)

```js
res.end();                 // end with no body
res.end('done');           // end with body
res.write('part1'); res.write('part2'); res.end();
```

`res.send` is preferred: it sets headers properly. Use `res.end()` for a bodyless response when you have already set status/headers.

### res.sendStatus

Sets the status and sends its standard text as body.

```js
app.get('/ok',   (req, res) => res.sendStatus(200)); // body: OK
app.get('/nf',   (req, res) => res.sendStatus(404)); // body: Not Found
app.delete('/x', (req, res) => res.sendStatus(204)); // no body
```

```bash
curl -i localhost:3000/nf
# HTTP/1.1 404 Not Found
# Content-Type: text/plain; charset=utf-8
# Not Found
```

## 8. Status Codes

`res.status(code)` sets the code and returns `res`, so it chains.

```js
res.status(201).json({ id: 7 });
res.status(204).end();
res.status(400).json({ error: 'Bad input' });
```

Common codes to use deliberately:

| Code | Name | When |
| --- | --- | --- |
| 200 | OK | Successful GET/PUT/PATCH with body |
| 201 | Created | POST created resource (add `Location`) |
| 202 | Accepted | Queued for async processing |
| 204 | No Content | Success with no body (DELETE, PUT) |
| 301/308 | Moved Permanently | Permanent redirect |
| 302/303/307 | Found / See Other / Temporary | Temporary redirects |
| 304 | Not Modified | Cache validation (Express does it automatically) |
| 400 | Bad Request | Malformed or invalid input |
| 401 | Unauthorized | Not authenticated |
| 403 | Forbidden | Authenticated but not allowed |
| 404 | Not Found | No such resource |
| 405 | Method Not Allowed | Path exists, method does not |
| 409 | Conflict | Duplicate, version conflict |
| 413 | Payload Too Large | Body over limit |
| 415 | Unsupported Media Type | Wrong content type |
| 422 | Unprocessable Content | Validation failure |
| 429 | Too Many Requests | Rate limited (`Retry-After`) |
| 500 | Internal Server Error | Unexpected failure |
| 502/503/504 | Gateway/Unavailable/Timeout | Upstream problems |

Express 5 throws for invalid status codes outside 100..999 or non-integers:

```js
res.status(20.5); // RangeError / TypeError
res.status('200'); // error in v5; pass a number
```

You can read the status back: `res.statusCode`.

## 9. Response Headers and Content Type

```js
app.get('/h', (req, res) => {
  res.set('X-Request-Id', 'abc');                   // single
  res.set({ 'Cache-Control': 'no-store', 'X-A': '1' }); // many
  res.append('Link', '</next>; rel="next"');        // add without replacing
  res.type('json');                                 // sets Content-Type: application/json
  res.send('{"manual":true}');
});
```

```bash
curl -i localhost:3000/h
# HTTP/1.1 200 OK
# X-Request-Id: abc
# Cache-Control: no-store
# X-A: 1
# Link: </next>; rel="next"
# Content-Type: application/json; charset=utf-8
# {"manual":true}
```

Other helpers:

```js
res.get('Content-Type');         // read a header you've set
res.removeHeader('X-Powered-By');
res.location('/users/5');        // sets Location header
res.links({ next: '/page/3', last: '/page/9' });
res.vary('Accept-Encoding');
res.attachment('report.pdf');    // Content-Disposition: attachment; filename="report.pdf"
res.format({...});               // content negotiation (section 13)
res.headersSent;                 // true once headers are flushed
```

`res.type('html' | 'json' | 'txt' | 'png' | 'application/pdf')` accepts an extension or a full MIME type.

### Caching headers

```js
app.get('/logo.png', (req, res) => {
  res.set('Cache-Control', 'public, max-age=86400, immutable');
  res.sendFile(path.join(import.meta.dirname, 'logo.png'));
});

app.get('/api/me', (req, res) => {
  res.set('Cache-Control', 'private, no-store'); // never cache personal data
  res.json({ name: 'Ada' });
});
```

### Security headers

Set them by hand or use helmet (note 04):

```js
res.set('X-Content-Type-Options', 'nosniff');
res.set('X-Frame-Options', 'DENY');
```

### Headers must come before the body

Once any body bytes are written (`res.write`, `res.send`), headers are frozen. Setting a header afterwards throws `ERR_HTTP_HEADERS_SENT`.

## 10. Redirects

```js
res.redirect('/login');            // 302 Found (default)
res.redirect(301, '/new-path');    // permanent
res.redirect(307, '/temp');        // temporary, keeps method and body
res.redirect(308, '/perm');        // permanent, keeps method and body
res.redirect('https://example.com');
res.redirect('..');                // relative to current URL
res.redirect('back');              // REMOVED in v5; use req.get('Referer') ?? '/'
```

Argument order in Express 5: `res.redirect(status, url)` (the `(url, status)` form was removed).

```js
app.get('/old', (req, res) => res.redirect(301, '/new'));
app.get('/new', (req, res) => res.send('new page'));
```

```bash
curl -i localhost:3000/old
# HTTP/1.1 301 Moved Permanently
# Location: /new

curl -L localhost:3000/old
# new page
```

Which status?

| Status | Permanent | Method preserved | Use |
| --- | --- | --- | --- |
| 301 | Yes | No (POST may become GET) | Old page moved |
| 302 | No | No | Default temporary |
| 303 | No | Forces GET | After POST (Post/Redirect/Get) |
| 307 | No | Yes | Temporary, keep method |
| 308 | Yes | Yes | Permanent, keep method |

### Open redirect vulnerability

Never redirect to a URL taken directly from user input:

```js
// vulnerable: /login?next=https://evil.com
res.redirect(req.query.next);

// safe: only allow local paths
const next = String(req.query.next ?? '/');
const safe = next.startsWith('/') && !next.startsWith('//') ? next : '/';
res.redirect(safe);
```

### Post/Redirect/Get

After a successful form POST, redirect with 303 so refreshing does not resubmit:

```js
app.post('/signup', (req, res) => {
  // create user ...
  res.redirect(303, '/welcome');
});
```

## 11. Rendering Views

`res.render(view, locals, callback)` renders a template with the configured view engine. Full coverage in note 06; a minimal example with EJS:

```bash
npm install ejs
```

```js
app.set('view engine', 'ejs');
app.set('views', path.join(import.meta.dirname, 'views'));

app.get('/profile', (req, res) => {
  res.render('profile', { name: 'Ada', skills: ['math', 'code'] });
});
```

`views/profile.ejs`

```html
<h1><%= name %></h1>
<ul><% skills.forEach(s => { %><li><%= s %></li><% }) %></ul>
```

```bash
curl localhost:3000/profile
# <h1>Ada</h1>
# <ul><li>math</li><li>code</li></ul>
```

With a callback you receive the HTML instead of sending it:

```js
res.render('email', { name: 'Ada' }, (err, html) => {
  if (err) return next(err);
  sendMail(html);
  res.sendStatus(202);
});
```

## 12. Sending Files and Downloads

### res.sendFile

Streams a file with correct `Content-Type`, `ETag`, `Last-Modified`, `Range` and conditional request support.

```js
import path from 'node:path';

app.get('/report', (req, res, next) => {
  res.sendFile(path.join(import.meta.dirname, 'files', 'report.pdf'), (err) => {
    if (err) next(err);
  });
});
```

`sendFile` requires an **absolute path** or a `root` option:

```js
res.sendFile('report.pdf', { root: path.join(import.meta.dirname, 'files') });
```

Useful options: `maxAge`, `headers`, `dotfiles: 'deny'`, `lastModified`, `cacheControl`.

#### Path traversal danger

```js
// DANGEROUS: /file?name=../../etc/passwd
res.sendFile(path.join(root, req.query.name));
```

Safe version: use the `root` option, which rejects `..` escapes, and validate:

```js
app.get('/files/:name', (req, res, next) => {
  res.sendFile(req.params.name, { root: FILES_DIR, dotfiles: 'deny' }, (err) => {
    if (err) return err.code === 'ENOENT' ? res.sendStatus(404) : next(err);
  });
});
```

Express rejects paths containing `..` unless `root` is given and the final path stays inside it (it returns a 403).

### res.download

Same as `sendFile` but forces a download with `Content-Disposition: attachment`.

```js
app.get('/download', (req, res, next) => {
  res.download(path.join(import.meta.dirname, 'files', 'report.pdf'), 'Q4-report.pdf', (err) => {
    if (err && !res.headersSent) next(err);
  });
});
```

```bash
curl -i localhost:3000/download
# HTTP/1.1 200 OK
# Content-Disposition: attachment; filename="Q4-report.pdf"
# Content-Type: application/pdf
# Content-Length: 48211
```

### Generating a download on the fly

```js
app.get('/export.csv', (req, res) => {
  res.attachment('users.csv');              // sets header and Content-Type text/csv
  res.send('id,name\n1,Ada\n2,Linus\n');
});
```

```bash
curl -i localhost:3000/export.csv
# Content-Disposition: attachment; filename="users.csv"
# Content-Type: text/csv; charset=utf-8
# id,name
# 1,Ada
# 2,Linus
```

### Range requests

`sendFile` supports `Range` out of the box, so video/audio seeking works:

```bash
curl -i -H 'Range: bytes=0-99' localhost:3000/video.mp4
# HTTP/1.1 206 Partial Content
# Content-Range: bytes 0-99/1048576
```

## 13. Content Negotiation

Clients say what they accept in `Accept`, `Accept-Language`, `Accept-Encoding`, `Accept-Charset`. Express helps pick.

```js
app.get('/user', (req, res) => {
  const user = { id: 1, name: 'Ada' };
  res.format({
    'application/json': () => res.json(user),
    'text/html': () => res.send(`<h1>${user.name}</h1>`),
    'text/plain': () => res.send(`${user.id}: ${user.name}`),
    default: () => res.status(406).send('Not Acceptable'),
  });
});
```

```bash
curl -H 'Accept: application/json' localhost:3000/user
# {"id":1,"name":"Ada"}

curl -H 'Accept: text/html' localhost:3000/user
# <h1>Ada</h1>

curl -H 'Accept: text/plain' localhost:3000/user
# 1: Ada

curl -i -H 'Accept: image/png' localhost:3000/user
# HTTP/1.1 406 Not Acceptable
```

`res.format` also adds `Vary: Accept` so caches store the variants separately.

### req.accepts family

```js
req.accepts('html');                     // 'html' or false
req.accepts(['json', 'html']);           // best match: 'json'
req.acceptsEncodings('gzip', 'br');      // 'gzip'
req.acceptsCharsets('utf-8');
req.acceptsLanguages('en', 'de');        // 'en'
```

Quality values are honored: `Accept: text/html;q=0.5, application/json;q=0.9` prefers JSON.

### Language-based response

```js
const messages = { en: 'Hello', fr: 'Bonjour', de: 'Hallo' };
app.get('/greet', (req, res) => {
  const lang = req.acceptsLanguages(Object.keys(messages)) || 'en';
  res.vary('Accept-Language').set('Content-Language', lang).send(messages[lang]);
});
```

```bash
curl -H 'Accept-Language: fr' localhost:3000/greet   # Bonjour
```

### Content-Type of the request

Validate what the client sends, not only what it wants:

```js
app.post('/import', (req, res, next) => {
  if (!req.is('application/json')) return res.status(415).json({ error: 'Send JSON' });
  next();
});
```

## 14. Streaming Responses

For large or incremental data, stream instead of buffering in memory.

### Piping a file

```js
import fs from 'node:fs';
import { pipeline } from 'node:stream/promises';

app.get('/big-file', async (req, res) => {
  res.type('text/plain');
  await pipeline(fs.createReadStream('big.log'), res); // handles errors and backpressure
});
```

`pipeline` destroys both streams if either fails; never use bare `.pipe()` in new code because it does not propagate errors.

### Chunked responses with res.write

```js
app.get('/ticker', async (req, res) => {
  res.setHeader('Content-Type', 'text/plain; charset=utf-8');
  for (let i = 1; i <= 5; i++) {
    res.write(`tick ${i}\n`);
    await new Promise((r) => setTimeout(r, 500));
    if (res.destroyed) return; // client went away
  }
  res.end('done\n');
});
```

```bash
curl -N localhost:3000/ticker
# tick 1
# tick 2
# tick 3
# tick 4
# tick 5
# done
```

(`-N` disables curl buffering; lines appear every half second. Express sets `Transfer-Encoding: chunked` automatically because there is no `Content-Length`.)

### Streaming JSON lines (NDJSON)

```js
app.get('/events.ndjson', async (req, res) => {
  res.type('application/x-ndjson');
  for await (const row of db.cursor('SELECT * FROM events')) {
    if (!res.write(JSON.stringify(row) + '\n')) {
      await new Promise((r) => res.once('drain', r)); // respect backpressure
    }
  }
  res.end();
});
```

`res.write` returns `false` when the internal buffer is full; wait for `'drain'` before writing more.

### Streaming a generated file with Readable.from

```js
import { Readable } from 'node:stream';

app.get('/numbers.txt', (req, res) => {
  async function* gen() { for (let i = 0; i < 1e5; i++) yield `${i}\n`; }
  res.type('text/plain');
  Readable.from(gen()).pipe(res);
});
```

### Proxying a remote response

```js
import { Readable } from 'node:stream';

app.get('/proxy', async (req, res) => {
  const upstream = await fetch('https://example.com/large.json');
  res.status(upstream.status);
  res.set('Content-Type', upstream.headers.get('content-type') ?? 'application/octet-stream');
  Readable.fromWeb(upstream.body).pipe(res);
});
```

(Do not blindly proxy user-supplied URLs: SSRF risk.)

### Server-Sent Events preview

```js
app.get('/sse', (req, res) => {
  res.set({
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
    Connection: 'keep-alive',
  });
  res.flushHeaders();
  const timer = setInterval(() => res.write(`data: ${Date.now()}\n\n`), 1000);
  req.on('close', () => clearInterval(timer));
});
```

SSE is covered fully in note 16.

### Compression and streaming

`compression` middleware buffers by default; call `res.flush()` after writes to push chunks through compressed streams.

### Detecting client disconnects

```js
req.on('close', () => { /* abort expensive work */ });
res.on('finish', () => { /* response fully sent */ });
```

Use an `AbortController` to cancel downstream work when the client aborts.

## 15. res.locals and Passing Data

`res.locals` is an object that lives for one request and is automatically available in templates. Middleware uses it (or `req.something`) to pass data forward.

```js
app.use((req, res, next) => {
  res.locals.requestId = crypto.randomUUID();
  res.locals.user = { name: 'Ada' };
  next();
});

app.get('/dash', (req, res) => {
  res.json({ id: res.locals.requestId, user: res.locals.user });
});
```

```bash
curl localhost:3000/dash
# {"id":"3b1d...","user":{"name":"Ada"}}
```

`app.locals` is the app-wide equivalent (site name, helper functions). In TypeScript you augment the `Locals` interface to type these.

## 16. Response Lifecycle and Pitfalls

### Only one response

```js
app.get('/bad', (req, res) => {
  res.send('first');
  res.send('second'); // Error [ERR_HTTP_HEADERS_SENT]: Cannot set headers after they are sent
});
```

Use `return` before every early response.

### Check before writing in async code

```js
app.get('/slow', async (req, res) => {
  const data = await slowQuery();
  if (res.headersSent) return; // e.g., timeout middleware already responded
  res.json(data);
});
```

### Handler that never ends

A handler that neither sends nor calls `next()` keeps the connection open. Configure `server.requestTimeout` and consider a timeout middleware.

### Event order

```js
app.use((req, res, next) => {
  const start = process.hrtime.bigint();
  res.on('finish', () => {
    const ms = Number(process.hrtime.bigint() - start) / 1e6;
    console.log(`${req.method} ${req.originalUrl} ${res.statusCode} ${ms.toFixed(1)}ms`);
  });
  next();
});
```

`finish`: all data handed to the OS. `close`: underlying connection closed (also fires on aborted requests).

### Chaining summary

Most `res` helpers return `res`, so you can chain: `res.status(201).set('X-A', '1').location('/x').json({})`. Terminal methods (`send`, `json`, `end`, `redirect`, `render`, `sendFile`, `download`, `sendStatus`) finish the response.

## 17. Common Mistakes

| Mistake | Result | Fix |
| --- | --- | --- |
| Forgetting `express.json()` | `req.body` undefined | Register before routes |
| Sending twice | `ERR_HTTP_HEADERS_SENT` | `return res.send(...)` |
| `res.send(404)` expecting a status | Sends body `404` (v5) | `res.sendStatus(404)` or `res.status(404).send(...)` |
| `res.json(status, body)` | Removed in v5 | `res.status(s).json(body)` |
| `res.redirect(url, 301)` | Removed in v5 | `res.redirect(301, url)` |
| Using `req.param('x')` | Removed | `req.params`/`req.query`/`req.body` |
| Cookie not cleared | Options mismatch | Use same `path`/`domain` as `res.cookie` |
| Cookie `secure: true` not set behind proxy | `req.secure` false | `trust proxy` |
| Passing user path to `sendFile` | Path traversal | Use `root` and validate |
| Redirecting to `req.query.next` | Open redirect | Allow only local paths |
| Buffering a huge file with `readFileSync` | Memory spikes | Stream with `pipeline` |
| Using `.pipe()` without error handling | Leaks on error | `stream/promises` `pipeline` |
| BigInt in `res.json` | TypeError | Convert to string |
| Relying on `req.hostname` for security | Spoofable `Host` header | Use an allowlist |

---

## Quick Cheat Sheet

```js
// Request
req.method  req.originalUrl  req.baseUrl  req.path  req.params  req.query
req.body            // after express.json()/urlencoded()
req.get('Header')   req.is('json')   req.accepts('html')
req.cookies         // cookie-parser
req.ip  req.protocol  req.secure  req.hostname  req.xhr  req.fresh

// Response
res.status(201).json({})        res.send('x')          res.sendStatus(204)
res.set('H', 'v')               res.append('H', 'v')   res.type('json')
res.cookie('n','v',{httpOnly:true,secure:true,sameSite:'lax',maxAge:3600000})
res.clearCookie('n')
res.redirect(303, '/x')         res.location('/x')
res.render('view', { data })
res.sendFile(abs, { root })     res.download(abs, 'name')   res.attachment('f.csv')
res.format({ json(){}, html(){}, default(){} })
res.write(chunk); res.end()     await pipeline(stream, res)
res.locals.x = 1
```

| Task | Snippet |
| --- | --- |
| Read bearer token | `req.get('Authorization')?.split(' ')[1]` |
| JSON error | `res.status(400).json({ error: 'msg' })` |
| Created | `res.status(201).location(url).json(obj)` |
| No content | `res.sendStatus(204)` |
| Download | `res.download('/abs/file.pdf', 'name.pdf')` |
| Stream file | `await pipeline(fs.createReadStream(p), res)` |
| Real client IP | `app.set('trust proxy', 1)` then `req.ip` |

## Practice Questions

1. What is the difference between `req.url`, `req.originalUrl`, `req.baseUrl` and `req.path`?

<details>
<summary>Answer</summary>

`originalUrl` is the full URL as received (path plus query). `url` is relative to the current mount point and includes the query. `baseUrl` is the mount prefix of the current router. `path` is the pathname part of `url`, without the query string.
</details>

2. Why might `req.body` be `undefined` in a POST handler, and what changed in Express 5?

<details>
<summary>Answer</summary>

No body parser (`express.json()`, `express.urlencoded()`) was registered before the route, the `Content-Type` did not match the parser, or the request had no body. In Express 4 it defaulted to `{}`; in Express 5 it is `undefined`.
</details>

3. How do you set a secure session cookie and what do `httpOnly`, `secure` and `sameSite` do?

<details>
<summary>Answer</summary>

`res.cookie('sid', value, { httpOnly: true, secure: true, sameSite: 'lax', maxAge: 3600000 })`. `httpOnly` hides it from JavaScript, `secure` sends it only over HTTPS, and `sameSite` restricts cross-site sending to mitigate CSRF.
</details>

4. What does `res.json()` do that `res.send()` with an object also does, and what values can break `res.json`?

<details>
<summary>Answer</summary>

Both serialize the object with `JSON.stringify` and set `Content-Type: application/json`. Values like `BigInt` throw a `TypeError`, circular references throw, and `undefined`, functions or symbols are dropped.
</details>

5. Write the Express 5 form of "send a 404 with a JSON body" and "redirect permanently to /new".

<details>
<summary>Answer</summary>

`res.status(404).json({ error: 'Not found' })` and `res.redirect(301, '/new')`.
</details>

6. How do you prevent an open redirect when using a `next` query parameter?

<details>
<summary>Answer</summary>

Only allow local paths: ensure the value starts with a single `/` and not `//` (or compare against an allowlist), otherwise redirect to a default such as `/`.
</details>

7. How does `sendFile` differ from `download`, and why should you use the `root` option?

<details>
<summary>Answer</summary>

`sendFile` displays/streams the file inline; `download` adds `Content-Disposition: attachment` to force a save dialog (optionally with a filename). `root` confines resolution to a directory and blocks `..` traversal, protecting against path traversal when the filename comes from the user.
</details>

8. How does `res.format` work and why does it add a `Vary` header?

<details>
<summary>Answer</summary>

It inspects the request `Accept` header, runs the handler for the best matching type (or `default`, else 406). It adds `Vary: Accept` so caches know the response depends on that header and store variants separately.
</details>

9. How do you stream a large file to the client safely and what is backpressure?

<details>
<summary>Answer</summary>

Use `await pipeline(fs.createReadStream(path), res)` from `node:stream/promises`, which handles errors and cleanup. Backpressure is the signal that the destination cannot accept more data yet (`res.write` returns `false`); the producer should pause until `'drain'`. `pipeline` does this automatically.
</details>

10. Why does `req.ip` show the proxy's address in production and how do you fix it safely?

<details>
<summary>Answer</summary>

Because the TCP connection comes from the proxy. Set `app.set('trust proxy', n)` with the exact number of trusted hops (or specific subnets) so Express reads `X-Forwarded-For` and `X-Forwarded-Proto`. Using `true` blindly lets clients forge these headers.
</details>
