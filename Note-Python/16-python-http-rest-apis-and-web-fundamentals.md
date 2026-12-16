# Python HTTP, REST APIs and Web Fundamentals

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How the Web Works for a Backend Developer](#1-how-the-web-works-for-a-backend-developer)
2. [HTTP Requests and Responses](#2-http-requests-and-responses)
3. [HTTP Methods and Idempotency](#3-http-methods-and-idempotency)
4. [Status Codes](#4-status-codes)
5. [Headers, Cookies and Content Negotiation](#5-headers-cookies-and-content-negotiation)
6. [CORS](#6-cors)
7. [Caching Headers](#7-caching-headers)
8. [A Simple HTTP Server with http.server](#8-a-simple-http-server-with-httpserver)
9. [JSON in Python](#9-json-in-python)
10. [requests and httpx](#10-requests-and-httpx)
11. [REST Design Principles](#11-rest-design-principles)
12. [Pagination, Filtering, Sorting and Versioning](#12-pagination-filtering-sorting-and-versioning)
13. [Building REST APIs with a Framework](#13-building-rest-apis-with-a-framework)
14. [WSGI vs ASGI](#14-wsgi-vs-asgi)
15. [The Production Web Server Stack](#15-the-production-web-server-stack)
16. [OpenAPI and Swagger](#16-openapi-and-swagger)
17. [GraphQL Introduction with Strawberry](#17-graphql-introduction-with-strawberry)
18. [Consuming Third-Party APIs](#18-consuming-third-party-apis)
19. [API Keys, Authentication and Rate Limits](#19-api-keys-authentication-and-rate-limits)
20. [Webhooks and Idempotency Keys](#20-webhooks-and-idempotency-keys)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. How the Web Works for a Backend Developer

When a user opens a page or a mobile app loads data, this chain happens:

```
 Browser / app            Internet                 Your servers
 +----------+  1. DNS lookup (api.example.com -> 203.0.113.5)
 |  Client  |-------------------------------------------+
 +----------+  2. TCP connection (+ TLS handshake for https)
      |        3. HTTP request  ---------------------->  reverse proxy (nginx)
      |                                                       |
      |                                              app server (gunicorn/uvicorn)
      |                                                       |
      |                                              your Python app (FastAPI/Django)
      |                                                       |
      |                                                  database / cache / APIs
      |        4. HTTP response <----------------------------+
```

1. **DNS** turns a hostname into an IP address.
2. A **TCP** connection is opened. For `https`, **TLS** encrypts it (certificate proves the server identity).
3. The client sends an **HTTP request**.
4. The server returns an **HTTP response**; the client renders or uses it.

HTTP is a **stateless request/response protocol**: every request carries everything needed to process it, and the server keeps no memory of previous requests unless you add it (cookies, tokens, sessions, section 5). HTTP/1.1 sends text; HTTP/2 multiplexes many requests on one connection in a binary format; HTTP/3 runs over QUIC (UDP). Your Python code usually sees the same request/response model whichever version the proxy speaks.

A **URL** has parts:

```
https://api.example.com:443/v1/users/42?include=posts&limit=10#section
|       |               |   |           |                      |
scheme  host            port path       query string           fragment (never sent to the server)
```

The backend's job is to turn requests into responses: parse the request, authenticate, validate, run logic against a database, and serialize a response.

---

## 2. HTTP Requests and Responses

A raw HTTP/1.1 request:

```
POST /items HTTP/1.1
Host: api.example.com
Content-Type: application/json
Content-Length: 22
Authorization: Bearer eyJhbGciOi...

{"name": "Keyboard"}
```

Structure: **request line** (method, path, version), **headers** (`Name: value`), a blank line, and an optional **body**.

A response:

```
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 22
Location: /items/17

{"id": 17, "name": "Keyboard"}
```

Structure: **status line** (version, code, reason), headers, blank line, body.

### Seeing it with real tools

I started a tiny Python server (section 8) and used `curl -si`. Real output:

```
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.9.6
Date: Tue, 15 Dec 2026 16:26:15 GMT
Content-Type: application/json
Content-Length: 16

{"status": "ok"}
```

Useful curl flags: `-i` (show response headers), `-v` (show both directions), `-X POST`, `-H "Header: value"`, `-d '{"a":1}'` (body), `--json '{"a":1}'` (newer curl; sets JSON headers), `-L` (follow redirects), `-u user:pass` (basic auth), `-o file`.

### Where data travels in a request

| Place | Example | Typical use |
|---|---|---|
| Path | `/users/42` | identify a resource |
| Query string | `?page=2&sort=name` | filtering, sorting, pagination |
| Headers | `Authorization`, `Accept` | metadata, auth |
| Body | JSON, form data, file upload | the data to create or change |
| Cookies | `Cookie: sid=abc` | browser sessions |

Query strings are visible in logs and browser history; never put passwords or tokens there.

### Content types for bodies

| Content-Type | Body |
|---|---|
| `application/json` | JSON text |
| `application/x-www-form-urlencoded` | `a=1&b=2` (HTML form default) |
| `multipart/form-data` | file uploads plus fields |
| `text/plain`, `text/html` | text |
| `application/octet-stream` | raw bytes |

---

## 3. HTTP Methods and Idempotency

| Method | Meaning | Body | Safe | Idempotent |
|---|---|---|---|---|
| `GET` | read a resource | no | yes | yes |
| `HEAD` | like GET, headers only | no | yes | yes |
| `POST` | create / run an action | yes | no | **no** |
| `PUT` | replace a resource entirely | yes | no | yes |
| `PATCH` | partially modify | yes | no | not guaranteed |
| `DELETE` | remove | optional | no | yes |
| `OPTIONS` | ask what is allowed (CORS preflight) | no | yes | yes |

- **Safe** means the request does not change server state, so crawlers and prefetchers may send it freely. Never change state in a `GET` handler (a link prefetch would delete data).
- **Idempotent** means doing it N times has the same effect on the server as doing it once. `PUT /users/5` with the same body twice leaves the same state. `DELETE /users/5` twice: first deletes, second finds nothing (returns 404 or 204, the server state is the same). `POST /orders` twice creates two orders, so retrying a timed-out POST is dangerous. Section 20 covers idempotency keys, the fix.

`PUT` vs `PATCH`: PUT sends the full new representation (missing fields get reset), PATCH sends only changes (`{"email": "new@x.com"}`).

---

## 4. Status Codes

The first digit is the class.

| Range | Class | Meaning |
|---|---|---|
| 1xx | Informational | rarely seen (101 Switching Protocols for WebSockets) |
| 2xx | Success | request worked |
| 3xx | Redirection | look elsewhere |
| 4xx | Client error | the request is at fault |
| 5xx | Server error | your server is at fault |

Codes you must know:

| Code | Name | When |
|---|---|---|
| 200 | OK | successful GET/PUT/PATCH with a body |
| 201 | Created | POST created something; send a `Location` header |
| 202 | Accepted | queued for background processing |
| 204 | No Content | success with no body (DELETE, some PUT) |
| 301 / 308 | Moved Permanently / Permanent Redirect | URL changed forever |
| 302 / 307 | Found / Temporary Redirect | temporary redirect |
| 304 | Not Modified | cached copy is still valid (section 7) |
| 400 | Bad Request | malformed request |
| 401 | Unauthorized | **not authenticated** (missing or bad credentials) |
| 403 | Forbidden | authenticated but not allowed |
| 404 | Not Found | resource does not exist |
| 405 | Method Not Allowed | wrong verb for the URL |
| 409 | Conflict | state conflict (duplicate, version mismatch) |
| 410 | Gone | permanently deleted |
| 415 | Unsupported Media Type | wrong Content-Type |
| 422 | Unprocessable Content | syntactically valid but fails validation (FastAPI default) |
| 429 | Too Many Requests | rate limited; send `Retry-After` |
| 500 | Internal Server Error | unhandled bug |
| 502 | Bad Gateway | proxy got an invalid response from upstream |
| 503 | Service Unavailable | overloaded or in maintenance |
| 504 | Gateway Timeout | upstream took too long |

Gotchas:

- `401` vs `403` confuse many developers: 401 = "who are you?", 403 = "I know you, but no".
- Returning `200` with `{"error": ...}` breaks clients, caches and monitoring. Use the right status code.
- Return `404` instead of `403` when revealing a resource's existence would leak information.
- Never leak stack traces in 500 responses; log them and return a generic message.

Python helpers: `http.HTTPStatus.NOT_FOUND` (an `IntEnum` with `.phrase`), so `HTTPStatus(404).phrase == "Not Found"`.

---

## 5. Headers, Cookies and Content Negotiation

### Important request headers

| Header | Purpose |
|---|---|
| `Host` | which site (virtual hosting) |
| `Authorization` | credentials: `Bearer <token>`, `Basic <base64>` |
| `Content-Type` | format of the request body |
| `Accept` | formats the client wants back (`application/json`) |
| `Accept-Language`, `Accept-Encoding` | language, compression (`gzip`, `br`) |
| `User-Agent` | client identification |
| `Origin` | where a cross-origin request came from (CORS) |
| `X-Forwarded-For`, `X-Forwarded-Proto` | original client IP and scheme behind a proxy |
| `If-None-Match`, `If-Modified-Since` | conditional requests |

### Important response headers

| Header | Purpose |
|---|---|
| `Content-Type`, `Content-Length` | body format and size |
| `Location` | URL of a created resource or redirect target |
| `Set-Cookie` | store a cookie |
| `Cache-Control`, `ETag`, `Last-Modified` | caching |
| `WWW-Authenticate` | how to authenticate (sent with 401) |
| `Retry-After` | wait time after 429/503 |
| `Access-Control-*` | CORS |
| `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options` | security hardening |

Header names are case-insensitive. Unknown custom headers used to be prefixed `X-`; that convention is deprecated but still common.

### Content negotiation

The client states preferences in `Accept` (and `Accept-Language`, `Accept-Encoding`); the server picks a representation and says which in `Content-Type`. If it cannot satisfy the request, it may reply `406 Not Acceptable`.

```
GET /report HTTP/1.1
Accept: application/json;q=0.9, text/csv;q=0.5
```

`q` values rank preferences. In practice most APIs only serve JSON, and a few endpoints support CSV or PDF via `Accept` or a file extension. Compression (`Accept-Encoding: gzip` and `Content-Encoding: gzip`) is usually handled by the proxy or a middleware (`GZipMiddleware` in Starlette/FastAPI).

### Cookies

A cookie is a small piece of state the server sets and the browser returns on every matching request.

```
Set-Cookie: sid=abc123; Max-Age=3600; Path=/; HttpOnly; Secure; SameSite=Lax
```

| Attribute | Effect |
|---|---|
| `HttpOnly` | JavaScript cannot read it (protects against XSS theft) |
| `Secure` | only sent over HTTPS |
| `SameSite=Lax/Strict/None` | limits cross-site sending (CSRF defense); `None` requires `Secure` |
| `Max-Age` / `Expires` | lifetime; absent means a session cookie |
| `Domain`, `Path` | scope |

Cookies suit browser apps (session id cookie, with CSRF protection). Mobile apps and API clients typically use `Authorization: Bearer` tokens. Never store sensitive data in a cookie unsigned.

---

## 6. CORS

**Same-origin policy**: browsers stop JavaScript on `https://app.example.com` from reading responses of `https://api.example.com` (different origin = different scheme, host or port). **CORS** (Cross-Origin Resource Sharing) is how the API opts in.

Flow for a "simple" request: the browser sends `Origin: https://app.example.com`; the API replies `Access-Control-Allow-Origin: https://app.example.com`; if absent or different, the browser blocks the JS from seeing the response.

For requests with custom headers (like `Authorization`) or methods like PUT/DELETE/JSON POST, the browser first sends a **preflight**:

```
OPTIONS /items HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: authorization, content-type

HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: authorization, content-type
Access-Control-Max-Age: 600
```

FastAPI example:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],   # explicit list in production
    allow_credentials=True,                       # allow cookies / auth
    allow_methods=["*"],
    allow_headers=["*"],
)
```

Flask uses `flask-cors`, Django uses `django-cors-headers`.

Key points and mistakes:

- CORS is enforced by the **browser**, not the server. `curl` and Python scripts ignore it, so it is not a security control against other clients.
- `allow_origins=["*"]` cannot be combined with credentials; browsers reject it. List origins explicitly.
- A CORS error in the browser console often hides a real 4xx/5xx from the server; check the Network tab and server logs.
- The preflight must succeed without authentication; make sure auth middleware does not reject `OPTIONS`.
- CORS errors are for browser-based frontends only; server-to-server calls never have them.

---

## 7. Caching Headers

HTTP caching saves bandwidth and server load. The server tells browsers, proxies and CDNs how long a response may be reused.

```
Cache-Control: public, max-age=3600
Cache-Control: private, max-age=60          # only the user's browser, not shared caches
Cache-Control: no-store                      # never cache (sensitive data)
Cache-Control: no-cache                      # may store but must revalidate before reuse
Cache-Control: max-age=31536000, immutable   # fingerprinted static assets
```

### Validation with ETag

After the max-age expires the client revalidates instead of re-downloading.

```
Response 1:   200 OK
              ETag: "v42"
Request 2:    GET /items/7
              If-None-Match: "v42"
Response 2:   304 Not Modified          (no body, client reuses its copy)
```

`Last-Modified` / `If-Modified-Since` works the same with timestamps. `ETag` is also used for **optimistic concurrency** on writes: the client sends `If-Match: "v42"` with its PUT, and the server answers `412 Precondition Failed` if someone else changed the resource in the meantime.

```python
import hashlib
from fastapi import FastAPI, Request, Response

app = FastAPI()

@app.get("/items/7")
def item(request: Request, response: Response):
    body = '{"id":7,"name":"Keyboard"}'
    etag = '"' + hashlib.md5(body.encode()).hexdigest() + '"'
    if request.headers.get("if-none-match") == etag:
        return Response(status_code=304, headers={"ETag": etag})
    response.headers["ETag"] = etag
    response.headers["Cache-Control"] = "private, max-age=0, must-revalidate"
    return {"id": 7, "name": "Keyboard"}
```

(`md5` is fine here because it is not used for security; in production the JSON bytes should be the exact response bytes.)

The `Vary` header names request headers that affect the response (`Vary: Accept-Encoding, Origin`), so caches store separate variants. Forgetting `Vary: Origin` with per-origin CORS headers is a classic cache bug. Do not cache responses that depend on the user (`Authorization`) in a shared cache unless marked `private`.

Application-level caching (Redis, `lru_cache`) is covered in the caching note.

---

## 8. A Simple HTTP Server with http.server

Python's standard library can serve HTTP without any framework. It is not for production (no concurrency tuning, minimal security) but it shows what frameworks do for you.

```python
# srv.py
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

class Handler(BaseHTTPRequestHandler):
    def _send(self, status, payload):
        body = json.dumps(payload).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        if self.path == "/health":
            self._send(200, {"status": "ok"})
        else:
            self._send(404, {"error": "not found"})

    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        data = json.loads(self.rfile.read(length) or b"{}")
        self._send(201, {"received": data})

if __name__ == "__main__":
    ThreadingHTTPServer(("127.0.0.1", 8765), Handler).serve_forever()
```

Run it and call it (this is the exact code I ran):

```bash
python srv.py &
curl -si localhost:8765/health
curl -si -X POST -d '{"a":1}' localhost:8765/x
```

Real output of the POST:

```
HTTP/1.0 201 Created
Server: BaseHTTP/0.6 Python/3.9.6
Content-Type: application/json
Content-Length: 22

{"received": {"a": 1}}
```

What to notice:

- You read `self.path`, `self.headers`, `self.rfile` (request body) and write to `self.wfile` (response). Each HTTP verb is a `do_<METHOD>` method.
- You must set `Content-Length` (or close the connection) yourself.
- There is no routing, validation, auth or error handling; invalid JSON raises an exception and the connection drops.
- By default it speaks HTTP/1.0; `ThreadingHTTPServer` handles each request in a thread.
- `python -m http.server 8000` serves the current directory as static files, handy for quick sharing during development.

This is exactly the layer frameworks automate. Real applications use a framework on top of a WSGI or ASGI server (section 14).

---

## 9. JSON in Python

JSON is the dominant API data format: objects, arrays, strings, numbers, booleans and `null`.

| JSON | Python |
|---|---|
| object | `dict` |
| array | `list` |
| string | `str` |
| number | `int` / `float` |
| true / false | `True` / `False` |
| null | `None` |

```python
import json

data = {"name": "Ada", "age": 36, "tags": ["a", "b"], "active": True, "boss": None}

text = json.dumps(data)                    # dict -> str
text = json.dumps(data, indent=2, sort_keys=True, ensure_ascii=False)
back = json.loads(text)                    # str -> dict

with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f)                     # to file
with open("data.json", encoding="utf-8") as f:
    data = json.load(f)                    # from file
```

`dumps`/`loads` work with strings, `dump`/`load` with files (the "s" means string).

### Types JSON cannot represent

`datetime`, `Decimal`, `UUID`, `set`, `bytes` and custom classes raise `TypeError: Object of type X is not JSON serializable`. Provide a converter:

```python
import json
from datetime import datetime, date
from decimal import Decimal
from uuid import UUID

def default(o):
    if isinstance(o, (datetime, date)):
        return o.isoformat()
    if isinstance(o, Decimal):
        return str(o)               # keep exactness; money should not become float
    if isinstance(o, UUID):
        return str(o)
    if isinstance(o, set):
        return sorted(o)
    raise TypeError(f"{type(o).__name__} is not serializable")

print(json.dumps({"at": datetime(2026, 1, 1, 12, 0), "price": Decimal("9.99")}, default=default))
```

Web frameworks do this for you: FastAPI's `jsonable_encoder` and Pydantic serialize datetimes (ISO 8601), UUIDs and Decimals; Django has `DjangoJSONEncoder`.

### Gotchas

- Dictionary keys become strings: `json.dumps({1: "a"})` gives `{"1": "a"}` and round trips with a string key.
- `NaN` and `Infinity` are not valid JSON; Python emits them by default (`allow_nan=True`) which other parsers may reject.
- Large integers lose precision in JavaScript (above 2^53). Send big IDs as strings.
- Use ISO 8601 for dates (`2026-01-01T12:00:00Z`) and store UTC.
- `json.loads` on untrusted input is safe (unlike `pickle`), but check size limits to avoid memory abuse.
- Faster third-party libraries: `orjson`, `ujson`, `msgspec`.

---

## 10. requests and httpx

To **call** other HTTP APIs from Python you use an HTTP client library. `requests` is the classic synchronous one; `httpx` has a nearly identical API plus async support and HTTP/2.

```bash
pip install requests httpx
```

### Basic use

```python
import requests

r = requests.get("http://127.0.0.1:8765/health", timeout=5)
r.status_code        # 200
r.headers["content-type"]
r.json()             # parsed body {'status': 'ok'}
r.text               # body as str
r.content            # body as bytes
r.raise_for_status() # raise on 4xx/5xx

r = requests.post(url, json={"name": "x"})            # sets Content-Type, serializes
r = requests.get(url, params={"page": 2, "q": "a b"}) # builds the query string and encodes it
r = requests.post(url, data={"user": "ada"})          # form encoded
r = requests.get(url, headers={"Authorization": "Bearer TOKEN"})
r = requests.post(url, files={"file": open("a.png", "rb")})
```

`httpx` equivalents (what I ran):

```python
import httpx

r = httpx.get("http://127.0.0.1:8765/health", timeout=5)
print(r.status_code, r.headers["content-type"], r.json())
# 200 application/json {'status': 'ok'}

r = httpx.post("http://127.0.0.1:8765/items", json={"n": 1})
print(r.status_code, r.json())
# 201 {'received': {'n': 1}}
```

### Always set a timeout

`requests` has **no default timeout**: a hung server blocks your code forever. Always pass `timeout=`. In `httpx` the default is 5 seconds, and you can tune the phases:

```python
httpx.Timeout(10.0, connect=2.0)         # 10 s overall default, 2 s to connect
requests.get(url, timeout=(3.05, 10))    # (connect, read) tuple in requests
```

### Handling errors

```python
import requests

try:
    r = requests.get("http://127.0.0.1:8765/nope", timeout=5)
    r.raise_for_status()
except requests.HTTPError as e:
    print("HTTPError", e)
# HTTPError 404 Client Error: Not Found for url: http://127.0.0.1:8765/nope
except requests.Timeout:
    ...
except requests.ConnectionError:
    ...
```

In httpx the status error is `httpx.HTTPStatusError` (with `e.response.status_code`), base class `httpx.HTTPError`, and `httpx.TimeoutException`, `httpx.ConnectError` for network problems. All outputs above were produced by running the code.

### Sessions and Clients

A **Session** (`requests.Session`) or **Client** (`httpx.Client`) reuses TCP connections (keep-alive, big speedup for many calls), and shares headers, cookies, auth and base URL.

```python
import httpx

with httpx.Client(
    base_url="https://api.example.com",
    headers={"Authorization": "Bearer TOKEN"},
    timeout=10.0,
) as client:
    users = client.get("/users").json()
    me = client.get("/me").json()
```

Without a client, each `requests.get` opens a new connection. Create one client per process or service object and close it (context manager).

### Retries

Network calls fail transiently. Retry only **idempotent** requests (GET, PUT, DELETE) or POSTs carrying an idempotency key (section 20), with exponential backoff and jitter, and retry only on connection errors, timeouts, 429 and 502/503/504, never on 400/401/404.

`httpx` retries connection failures only:

```python
transport = httpx.HTTPTransport(retries=2)       # connect errors only
client = httpx.Client(transport=transport, timeout=httpx.Timeout(5.0, connect=2.0))
```

`requests` with urllib3's `Retry`:

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

retry = Retry(
    total=3,
    backoff_factor=0.5,                          # 0.5, 1, 2 seconds
    status_forcelist=[429, 502, 503, 504],
    allowed_methods=["GET", "PUT", "DELETE"],    # idempotent only
    respect_retry_after_header=True,
)
s = requests.Session()
s.mount("https://", HTTPAdapter(max_retries=retry))
```

For richer policies use `tenacity` (`@retry(stop=stop_after_attempt(3), wait=wait_exponential(...))`) or `stamina`.

### Async httpx

```python
import asyncio
import httpx

async def main():
    async with httpx.AsyncClient(base_url="http://127.0.0.1:8765") as client:
        responses = await asyncio.gather(*[client.get("/health") for _ in range(3)])
        print([r.status_code for r in responses])      # [200, 200, 200]

asyncio.run(main())
```

Use `AsyncClient` inside async frameworks (FastAPI handlers) so one slow upstream call does not block the event loop. **Never** call blocking `requests.get` inside an `async def` handler; it freezes every other request on that worker. Limit concurrency with `asyncio.Semaphore` or `httpx.Limits(max_connections=...)`.

### Streaming and downloads

```python
with httpx.stream("GET", "https://example.com/big.zip") as r:
    with open("big.zip", "wb") as f:
        for chunk in r.iter_bytes():
            f.write(chunk)
```

### Testing HTTP clients

`httpx.MockTransport` fakes the server in-process (verified):

```python
def handler(request):
    return httpx.Response(200, json={"mock": True})

client = httpx.Client(transport=httpx.MockTransport(handler))
print(client.get("http://x/").json())       # {'mock': True}
```

For `requests`, use the `responses` library; for `httpx` also `respx`. Do not hit real third-party APIs in unit tests.

---

## 11. REST Design Principles

**REST** (Representational State Transfer) is an architectural style for HTTP APIs. In practice "REST API" means: resources identified by URLs, manipulated through standard HTTP methods, with stateless requests and JSON representations.

### Resources and URLs

Model **nouns**, not verbs. The method is the verb.

```
GET    /users              list users
POST   /users              create a user
GET    /users/42           read one
PUT    /users/42           replace
PATCH  /users/42           partial update
DELETE /users/42           delete
GET    /users/42/orders    nested collection (a user's orders)
GET    /orders/7           the same orders are also directly addressable
```

Conventions:

- Plural nouns for collections (`/users`), lowercase, hyphens (`/order-items`), no trailing verbs (`/getUser` is wrong).
- Limit nesting to about two levels; beyond that expose the resource at the top level with filters (`/orders?user_id=42`).
- For actions that are not CRUD, use a sub-resource verb sparingly (`POST /orders/7/cancel`, `POST /users/42/password-reset`) or model the action as a resource (`POST /payments`).
- Use `201 Created` with a `Location` header on POST, `204 No Content` on DELETE.
- Stateless: no server-side session needed to interpret a request; authentication travels with each request.
- Consistent shapes: same field names, `snake_case` or `camelCase` throughout, ISO 8601 timestamps, string IDs.

### Response shapes

```json
{
  "id": 42,
  "email": "ada@example.com",
  "created_at": "2026-01-01T12:00:00Z",
  "links": {"orders": "/users/42/orders"}
}
```

Never expose internal fields (`password_hash`) by returning raw ORM objects. Use explicit response schemas (Pydantic models, `response_model` in FastAPI, serializers in DRF).

### Richardson maturity and HATEOAS

Level 0: one endpoint tunnelling everything (RPC over POST). Level 1: resources. Level 2: proper HTTP verbs and status codes (where most real APIs sit). Level 3: **HATEOAS** (Hypermedia As The Engine Of Application State), where responses include links telling the client what it can do next:

```json
{"id": 7, "status": "pending", "_links": {"self": "/orders/7", "cancel": "/orders/7/cancel", "pay": "/orders/7/pay"}}
```

HATEOAS is theoretically part of strict REST but rarely implemented in practice; useful links (pagination `next`, `Location` headers) are a pragmatic subset. Do not worry about it for typical product APIs.

### REST versus alternatives

| Style | Use |
|---|---|
| REST/JSON | default for public and internal web APIs |
| GraphQL | clients need flexible queries across many entities (section 17) |
| gRPC | internal service to service, binary, streaming, strong schemas |
| WebSockets / SSE | server-pushed real-time updates |
| RPC-style JSON (JSON-RPC) | simple procedure calls |

---

## 12. Pagination, Filtering, Sorting and Versioning

### Pagination

Never return an unbounded list. Two main schemes:

**Offset/limit (or page/size)**

```
GET /items?limit=20&offset=40
```

Simple and allows jumping to a page, but slow for large offsets (`OFFSET 100000` still scans 100000 rows) and unstable if rows are inserted while paging (duplicates or gaps).

**Cursor (keyset) pagination**

```
GET /items?limit=20&after=eyJpZCI6IDYwfQ
```

The cursor encodes the last seen sort key (for example `id` or `(created_at, id)`) and the query becomes `WHERE id > :last ORDER BY id LIMIT 20`, which uses an index and is stable. Cannot jump to page N, but is the right choice for feeds and large tables.

Response format:

```json
{
  "items": [ ... ],
  "limit": 20,
  "next_cursor": "eyJpZCI6IDgwfQ",
  "total": 1234
}
```

`total` requires a `COUNT(*)`, expensive on huge tables; offer it optionally. Alternatively use `Link` headers (`Link: <...?page=3>; rel="next"`). Enforce a maximum `limit` (for example 100).

FastAPI sketch:

```python
from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/items")
def list_items(limit: int = Query(20, ge=1, le=100), offset: int = Query(0, ge=0)):
    ...
```

### Filtering and sorting

```
GET /orders?status=paid&created_after=2026-01-01&min_total=50
GET /orders?sort=-created_at,total        (minus means descending)
GET /orders?fields=id,status              (sparse fieldsets)
GET /orders?q=keyboard                    (search)
```

Whitelist the sortable and filterable fields; never interpolate user input into SQL or column names (SQL injection).

### Versioning

APIs outlive clients, so changes must not break existing callers. Non-breaking (additive) changes need no new version: adding a response field, adding an optional parameter, adding a new endpoint. Breaking changes (removing or renaming fields, changing types or semantics) need a new version.

| Strategy | Example | Notes |
|---|---|---|
| URL path | `/v1/users` | most common, explicit, easy to route and cache |
| Header | `Accept: application/vnd.example.v2+json` | clean URLs, harder to test |
| Query | `/users?version=2` | simple, less common |

Practice: use `/v1/` from day one, keep old versions for a deprecation window, announce with `Deprecation` and `Sunset` headers, and document a changelog. In FastAPI, mount routers with prefixes: `app.include_router(v1_router, prefix="/v1")`.

### Error format

Return errors in one consistent shape. RFC 9457 "Problem Details" (obsoleting RFC 7807) defines `application/problem+json`:

```json
{
  "type": "https://api.example.com/errors/validation",
  "title": "Validation failed",
  "status": 422,
  "detail": "email must be a valid address",
  "instance": "/users",
  "errors": [{"field": "email", "message": "invalid"}]
}
```

FastAPI's default validation error is `{"detail": [{"loc": [...], "msg": "...", "type": "missing"}]}` (I observed `type == "missing"` for an absent field with status 422), and `HTTPException(404, "not found")` yields `{"detail": "not found"}`. Install custom exception handlers to convert everything to your standard envelope, including unhandled errors (log and return a generic 500 with a request id).

---

## 13. Building REST APIs with a Framework

A minimal FastAPI service that shows the principles in code (the OpenAPI part below was run):

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI(title="Demo", version="1.0")

class ItemIn(BaseModel):
    name: str

class ItemOut(ItemIn):
    id: int

db: dict[int, ItemOut] = {}

@app.post("/v1/items", status_code=status.HTTP_201_CREATED, response_model=ItemOut)
def create(item: ItemIn):
    new = ItemOut(id=len(db) + 1, **item.model_dump())
    db[new.id] = new
    return new

@app.get("/v1/items/{item_id}", response_model=ItemOut)
def read(item_id: int):
    if item_id not in db:
        raise HTTPException(status_code=404, detail="item not found")
    return db[item_id]

@app.delete("/v1/items/{item_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete(item_id: int):
    db.pop(item_id, None)
```

What the framework does for you: routing by method and path, path/query/body parsing, validation (422 on failure), serialization with `response_model` (filters out fields not in the model), status codes, and OpenAPI docs. Flask and Django REST Framework provide similar features with different styles (decorators plus manual validation, or serializers and viewsets).

The request lifecycle inside a framework: middleware (logging, CORS, auth) wraps the router; the router matches a handler; dependencies/validators run; the handler returns a value; the framework serializes it into a response.

---

## 14. WSGI vs ASGI

Python web frameworks need a standard interface to the server, otherwise each framework would need its own server.

### WSGI (PEP 3333): synchronous

A WSGI application is a callable receiving `environ` (request data) and `start_response`, returning an iterable of bytes. Verified minimal example:

```python
def wsgi_app(environ, start_response):
    body = f"path={environ['PATH_INFO']}".encode()
    start_response("200 OK", [("Content-Type", "text/plain"),
                              ("Content-Length", str(len(body)))])
    return [body]
```

Called with a test environ for path `/hi`, it returned `b'path=/hi'`. Flask and Django are WSGI applications (Django also supports ASGI). Servers: Gunicorn, uWSGI, Waitress, mod_wsgi. Each worker handles one request at a time per thread, so concurrency comes from multiple processes/threads. WSGI cannot do WebSockets or long-lived connections well.

### ASGI: asynchronous

An ASGI application is an `async` callable `app(scope, receive, send)`; it can handle HTTP, WebSockets and lifespan events (startup/shutdown) in one interface and runs on an event loop. Verified minimal example:

```python
async def asgi_app(scope, receive, send):
    await send({"type": "http.response.start", "status": 200,
                "headers": [(b"content-type", b"text/plain")]})
    await send({"type": "http.response.body", "body": b"hello asgi"})
```

Called through Starlette's `TestClient`, a GET returned `hello asgi`. FastAPI, Starlette, Quart, Litestar and Django (async mode) are ASGI. Servers: Uvicorn, Hypercorn, Daphne, Granian.

| | WSGI | ASGI |
|---|---|---|
| Model | synchronous, one request per worker thread | async, many concurrent connections per worker |
| Protocols | HTTP | HTTP, WebSocket, lifespan |
| Frameworks | Flask, Django, Pyramid | FastAPI, Starlette, Django async, Quart |
| Servers | Gunicorn, uWSGI, Waitress | Uvicorn, Hypercorn, Daphne |
| Good at | CPU or blocking work with many workers | many I/O-bound and long-lived connections |

Bridging: `a2wsgi` or `asgiref.wsgi.WsgiToAsgi` adapt a WSGI app for an ASGI server; Starlette's `WSGIMiddleware` mounts Flask inside an ASGI app.

Async is not "faster" by itself: it lets one worker wait on many slow I/O operations at once. A blocking call (sync DB driver, `requests`, `time.sleep`) inside an `async def` handler stalls the whole event loop. FastAPI runs plain `def` handlers in a thread pool so they do not block; use `def` for blocking code and `async def` only when you `await` async libraries.

---

## 15. The Production Web Server Stack

In production you rarely run `python app.py`. A typical stack:

```
Internet -> [Load balancer / CDN] -> [nginx: TLS, static files, buffering, rate limit]
         -> [Gunicorn (process manager) + Uvicorn workers]  -> your app -> PostgreSQL / Redis
```

| Layer | Role |
|---|---|
| nginx / Caddy / Traefik (reverse proxy) | terminates TLS, serves static files and media, compresses, buffers slow clients, rate limits, routes to the app, load balances |
| Gunicorn | pre-fork process manager: starts N worker processes, restarts crashed ones, graceful reloads (WSGI) |
| Uvicorn | ASGI server (event loop, uvloop, httptools) |
| Your app | FastAPI / Django / Flask |

### Commands

```bash
# WSGI (Flask/Django), 4 worker processes
gunicorn -w 4 -b 0.0.0.0:8000 myproject.wsgi:application

# ASGI (FastAPI): Gunicorn managing Uvicorn workers
gunicorn -k uvicorn.workers.UvicornWorker -w 4 -b 0.0.0.0:8000 myapi.main:app
# (the newer separate uvicorn-worker package provides UvicornWorker too)

# Uvicorn alone also supports multiple processes
uvicorn myapi.main:app --host 0.0.0.0 --port 8000 --workers 4
uvicorn myapi.main:app --reload                  # development only
```

Worker count: for sync workers about `2 * CPU cores + 1` is the classic guess; for async workers start with the number of cores and measure. Python's GIL means one process uses roughly one core for Python code, so you scale with processes (the free-threaded 3.13 build changes this, but is still experimental).

Keep the worker count times the DB pool size under the database's connection limit.

### nginx as reverse proxy

```nginx
server {
    listen 443 ssl http2;
    server_name api.example.com;
    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    location /static/ { alias /srv/app/static/; expires 30d; }

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
```

(Template, not run here.) Behind a proxy your app must trust the forwarded headers to know the client IP and scheme: `uvicorn --proxy-headers --forwarded-allow-ips="..."`, `FORWARDED_ALLOW_IPS` for gunicorn, `SECURE_PROXY_SSL_HEADER` in Django. Only trust them from your proxy, otherwise clients can spoof IPs.

WebSocket proxying needs `proxy_set_header Upgrade $http_upgrade; proxy_set_header Connection "upgrade";`. In containers, the common pattern is one process type per container, with a platform load balancer (or Kubernetes ingress) in place of nginx. Deployment details belong to the deployment note.

---

## 16. OpenAPI and Swagger

**OpenAPI** is the standard, machine-readable description of an HTTP API (a JSON/YAML document listing paths, methods, parameters, request/response schemas and auth). **Swagger** is the older name of the spec; **Swagger UI** and **ReDoc** are tools that render it as interactive documentation. Current versions are OpenAPI 3.0 and 3.1 (3.1 aligns schemas with JSON Schema 2020-12).

Why it matters: documentation that cannot go stale, client SDK generation (`openapi-generator`, `openapi-python-client`), request/response validation, contract testing (Schemathesis fuzzes your API from the spec), and import into Postman.

FastAPI generates it automatically from your code. I inspected the real output for a small app:

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient
from pydantic import BaseModel

app = FastAPI(title="Demo", version="1.0")

class Item(BaseModel):
    name: str

@app.post("/items", status_code=201)
def create(i: Item): return i

spec = TestClient(app).get("/openapi.json").json()
print(spec["openapi"], list(spec["paths"]), list(spec["components"]["schemas"]))
# 3.1.0 ['/items'] ['HTTPValidationError', 'Item', 'ValidationError']
```

Running the app exposes `/docs` (Swagger UI), `/redoc` and `/openapi.json`. Improve the docs with `summary`, `description`, `tags`, `response_model`, `responses={404: {"description": "Not found"}}`, and field examples (`Field(examples=[...])`). Disable the docs in production if the API is private (`FastAPI(docs_url=None, redoc_url=None, openapi_url=None)`).

Other frameworks: Django REST Framework with `drf-spectacular`, Flask with `flask-smorest` or `apispec`, `flask-openapi3`. API-first teams write the spec first and generate server stubs and clients.

A tiny hand-written fragment, to recognise the format:

```yaml
openapi: 3.1.0
info: {title: Demo, version: "1.0"}
paths:
  /items/{id}:
    get:
      parameters:
        - {name: id, in: path, required: true, schema: {type: integer}}
      responses:
        "200": {description: OK, content: {application/json: {schema: {$ref: "#/components/schemas/Item"}}}}
        "404": {description: Not found}
```

---

## 17. GraphQL Introduction with Strawberry

**GraphQL** is a query language and runtime for APIs with one endpoint (`POST /graphql`). The client sends a query describing exactly the fields it wants, and the server returns just that shape.

```graphql
query {
  user(id: 42) {
    name
    orders(first: 2) { id total }
  }
}
```

Compared to REST:

| | REST | GraphQL |
|---|---|---|
| Endpoints | many, one per resource | one |
| Response shape | fixed by the server | chosen by the client |
| Over/under-fetching | common (multiple round trips or extra fields) | avoided |
| Caching | HTTP caching works naturally | harder (POST); needs persisted queries / client caches |
| Typing | via OpenAPI (optional) | built-in schema |
| Complexity | lower | higher (N+1 resolvers, query cost limits, auth per field) |

Operations: **queries** (read), **mutations** (write), **subscriptions** (real-time over WebSocket).

Strawberry is a Python GraphQL library built on type hints and dataclasses, with FastAPI, Django, Flask and ASGI integrations.

```bash
pip install "strawberry-graphql[fastapi]"
```

```python
import strawberry
from fastapi import FastAPI
from strawberry.fastapi import GraphQLRouter

@strawberry.type
class User:
    id: int
    name: str

@strawberry.type
class Query:
    @strawberry.field
    def user(self, id: int) -> User:
        return User(id=id, name="Ada")

@strawberry.type
class Mutation:
    @strawberry.mutation
    def rename(self, id: int, name: str) -> User:
        return User(id=id, name=name)

schema = strawberry.Schema(query=Query, mutation=Mutation)

app = FastAPI()
app.include_router(GraphQLRouter(schema), prefix="/graphql")
```

(Strawberry code is unverified locally; the library was not installed.) Visiting `/graphql` in a browser opens the GraphiQL explorer.

Pitfalls: the **N+1 problem** (a list of 50 users each resolving `orders` runs 51 queries) is solved with a DataLoader (`strawberry.dataloader.DataLoader`) that batches lookups; guard against abusive deeply nested queries with depth and cost limits; disable introspection in production if needed; handle authorization per field. Use REST unless you have a real need for flexible client-driven queries.

---

## 18. Consuming Third-Party APIs

Most backends call payment providers, email services, maps, AI APIs and more. Wrap each in a small client class so the rest of your code never touches raw HTTP.

```python
import httpx

class GeoClient:
    def __init__(self, api_key: str, client: httpx.Client | None = None):
        self._client = client or httpx.Client(
            base_url="https://api.geo.example.com",
            headers={"Authorization": f"Bearer {api_key}"},
            timeout=httpx.Timeout(10.0, connect=3.0),
        )

    def lookup(self, address: str) -> dict:
        r = self._client.get("/v1/geocode", params={"q": address})
        if r.status_code == 429:
            raise RateLimited(retry_after=int(r.headers.get("Retry-After", "1")))
        r.raise_for_status()
        return r.json()
```

Passing the `client` in makes tests trivial (inject `httpx.Client(transport=httpx.MockTransport(...))`).

Checklist for robust integrations:

- Timeouts on every call; bounded retries with backoff for transient errors only.
- Validate the response with Pydantic rather than trusting its shape (`Geo.model_validate(r.json())`), because providers change fields.
- Handle pagination from the provider (follow `next` links or cursors).
- Respect the provider's rate limits (section 19), cache responses where allowed.
- Log request ids and status codes, never secrets or full personal data.
- Use a **circuit breaker** (stop calling a failing service for a while) in critical paths, and fall back gracefully.
- Do external calls outside database transactions; a slow API should not hold a DB connection open.
- For slow or unreliable work, do it in a background job (Celery, RQ, arq) and report status to the user later.
- Pin or record the provider API version (`Stripe-Version`, `/v2/`).
- Many providers publish official Python SDKs (`stripe`, `boto3`, `twilio`, `anthropic`, `openai`), which handle auth, retries and types; prefer them when available.

### Calling blocking APIs from async code

`await asyncio.to_thread(sync_call, ...)` (3.9+) runs a blocking function in a thread so it does not freeze the loop.

---

## 19. API Keys, Authentication and Rate Limits

### API keys and secrets

An API key is a secret string identifying the calling application. Rules:

- Keep keys in environment variables or a secrets manager, never in source control. Load with `os.environ["KEY"]` or `pydantic-settings`.
- Send them in a header (`Authorization: Bearer ...` or `X-API-Key`), never in the URL (URLs are logged).
- Give keys minimal scopes, rotate them, and support multiple active keys for zero-downtime rotation.
- When issuing keys from your own API, store only a **hash** (like passwords) and show the key once at creation.

```python
from fastapi import Depends, FastAPI, HTTPException, Security
from fastapi.security import APIKeyHeader
import hmac, os

api_key_header = APIKeyHeader(name="X-API-Key")
app = FastAPI()

def require_key(key: str = Security(api_key_header)):
    expected = os.environ["SERVICE_API_KEY"]
    if not hmac.compare_digest(key, expected):          # constant-time compare
        raise HTTPException(status_code=401, detail="invalid api key")

@app.get("/data", dependencies=[Depends(require_key)])
def data():
    return {"ok": True}
```

Full user authentication (sessions, JWT, OAuth2) is a separate topic; API keys suit service-to-service access.

### Rate limiting

A server limits requests per client to protect itself. Common algorithms:

| Algorithm | Idea |
|---|---|
| Fixed window | N requests per minute, counter resets on the boundary (bursts at the edge) |
| Sliding window | smoother, counts requests in the last N seconds |
| Token bucket | tokens refill at a steady rate, each request spends one; allows bursts |
| Leaky bucket | requests drain at a constant rate |

Responses to a limited client: status `429 Too Many Requests`, header `Retry-After: 30`, and often `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (or the newer standard-track `RateLimit` headers). Implementations store counters in Redis (shared across workers), see the caching note. Libraries: `slowapi` (Starlette/FastAPI), `django-ratelimit`, `flask-limiter`; or enforce at nginx or an API gateway.

### As a client

Read `Retry-After` on 429 and wait; apply backoff with jitter; throttle yourself (a token bucket in your client) to stay below the quota; spread work with a queue. Retrying immediately in a loop makes things worse and can get a key banned.

---

## 20. Webhooks and Idempotency Keys

### Webhooks

A **webhook** is a reverse API call: instead of you polling a provider ("is the payment done?"), the provider sends an HTTP POST to a URL you registered when an event happens (payment succeeded, repository pushed).

```
 Provider (Stripe, GitHub)  --POST /webhooks/stripe-->  your endpoint
```

Requirements for a receiving endpoint:

1. **Verify the signature.** Anyone can POST to your public URL. Providers sign the raw body with a shared secret (HMAC) and send the signature in a header; recompute and compare in constant time. Use the **raw bytes** of the body, not re-serialized JSON.
2. **Respond quickly** with a 2xx (within seconds), then process asynchronously via a queue. Slow responses cause retries.
3. **Be idempotent.** Providers retry on failure and may deliver the same event more than once, and not necessarily in order. Store the event id and skip duplicates.
4. Return non-2xx only when you want a retry.

```python
import hashlib, hmac, os
from fastapi import FastAPI, Header, HTTPException, Request

app = FastAPI()
SECRET = os.environ.get("WEBHOOK_SECRET", "dev-secret").encode()
seen_events: set[str] = set()          # use a DB unique constraint or Redis in production

@app.post("/webhooks/provider")
async def webhook(request: Request, x_signature: str = Header(...)):
    raw = await request.body()
    expected = hmac.new(SECRET, raw, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, x_signature):
        raise HTTPException(status_code=401, detail="bad signature")
    event = await request.json()
    if event["id"] in seen_events:
        return {"status": "duplicate"}
    seen_events.add(event["id"])
    # enqueue the real work here
    return {"status": "accepted"}
```

(The HMAC logic uses only the standard library; the endpoint itself is unverified locally.) Providers often also include a timestamp inside the signed payload so you can reject replayed old requests (for example older than 5 minutes). For local development, tunnel tools (`ngrok`, `cloudflared`) expose your localhost to the provider.

If you send webhooks to others: sign the payload, retry with exponential backoff, include a unique event id, set short timeouts, and let customers see delivery logs.

### Idempotency keys

Because `POST` is not idempotent, a timeout leaves the client unsure whether the payment was created; retrying could charge twice. An **idempotency key** fixes this. The client generates a unique value (a UUID) per logical operation and sends it in a header:

```
POST /payments
Idempotency-Key: 8f1c0a6e-5b0e-4c1d-9b2e-0e3c5a9a7d11
```

The server stores the key together with the response of the first request; a repeat with the same key returns the **stored response** instead of running the operation again.

```python
from fastapi import FastAPI, Header

app = FastAPI()
store: dict[str, dict] = {}            # Redis with TTL, or a DB table with a unique key, in production

@app.post("/payments", status_code=201)
def pay(amount: int, idempotency_key: str = Header(...)):
    if idempotency_key in store:
        return store[idempotency_key]            # replay the first result
    result = {"payment_id": len(store) + 1, "amount": amount}
    store[idempotency_key] = result
    return result
```

Production details: make the check-and-insert atomic (a unique constraint on the key, or Redis `SET key value NX EX 86400`) so two concurrent retries cannot both proceed; store a request fingerprint and return `422`/`409` if the same key arrives with a different body; keep keys for a limited time (24 hours is common); record in-progress state so a retry during processing gets `409` instead of a duplicate. Stripe popularized this pattern and many APIs use `Idempotency-Key` (an IETF draft standardizes the header).

As a client, generate the key once per operation (`uuid.uuid4()`) and reuse it across retries of that operation.

---

## Quick Cheat Sheet

```text
Methods:   GET read (safe, idempotent) | POST create (not idempotent) | PUT replace (idem) |
           PATCH modify | DELETE remove (idem) | OPTIONS preflight
Status:    200 OK  201 Created  204 No Content  301/302/307/308 redirect  304 Not Modified
           400 bad request  401 not authenticated  403 forbidden  404 not found  409 conflict
           422 validation  429 rate limited  500 server bug  502/503/504 upstream/overload
Caching:   Cache-Control: max-age | no-store | no-cache | private ; ETag + If-None-Match -> 304
CORS:      browser-enforced; Access-Control-Allow-Origin/Methods/Headers; preflight = OPTIONS
Cookies:   HttpOnly; Secure; SameSite=Lax; Max-Age
```

```python
import json, httpx, requests
json.dumps(obj, default=fn); json.loads(text)             # str <-> Python
requests.get(url, params={}, timeout=5).raise_for_status()
with httpx.Client(base_url=..., timeout=10) as c: c.get("/x").json()
async with httpx.AsyncClient() as c: await c.get(url)
httpx.HTTPTransport(retries=2)                             # connect retries only
httpx.MockTransport(handler)                               # fake server for tests
```

| Topic | Remember |
|---|---|
| REST URLs | plural nouns, method is the verb, `/v1/` prefix |
| Pagination | limit + offset for simple, cursor/keyset for large or live data |
| Errors | one consistent JSON shape, correct status codes |
| WSGI | sync `app(environ, start_response)`: Flask, Django, Gunicorn |
| ASGI | async `app(scope, receive, send)`: FastAPI, Uvicorn |
| Stack | nginx -> gunicorn/uvicorn workers -> app |
| OpenAPI | `/openapi.json`, `/docs`, `/redoc` come free with FastAPI |
| Webhook | verify HMAC on raw body, ack fast, dedupe by event id |
| Idempotency key | client UUID header, server stores first response, atomic check |
| Client rules | timeout always, retry idempotent calls only, backoff, never block the event loop |

---

## Practice Questions

**1. What is the difference between 401 and 403?**

<details><summary>Answer</summary>

401 means the request is not authenticated (credentials missing or invalid), so the client should authenticate. 403 means the server knows who you are but you lack permission for this resource.
</details>

**2. Which HTTP methods are idempotent, and why does it matter for retries?**

<details><summary>Answer</summary>

GET, HEAD, PUT, DELETE and OPTIONS are idempotent (repeating them leaves the same server state); POST is not, and PATCH is not guaranteed to be. A client can safely auto-retry idempotent requests after a timeout, but retrying a POST may create duplicates unless an idempotency key is used.
</details>

**3. A browser app gets a CORS error but `curl` to the same API works. Why, and how do you fix it?**

<details><summary>Answer</summary>

CORS is enforced by browsers, not servers or other clients. The API response lacks `Access-Control-Allow-Origin` for the app's origin (or the preflight `OPTIONS` fails). Fix by adding CORS middleware that explicitly lists the allowed origins, methods and headers (and does not use `*` with credentials), and ensure auth middleware does not reject preflights.
</details>

**4. Why should every `requests` call have a `timeout`?**

<details><summary>Answer</summary>

`requests` has no default timeout, so a server that never answers blocks the calling thread forever, which can exhaust workers. A timeout (and handling `requests.Timeout`) bounds the wait; `httpx` defaults to 5 seconds but should still be tuned.
</details>

**5. Compare offset pagination with cursor pagination.**

<details><summary>Answer</summary>

Offset/limit is simple and allows jumping to any page, but large offsets are slow and results can duplicate or skip rows when data changes during paging. Cursor (keyset) pagination remembers the last seen sort key and queries `WHERE key > last ORDER BY key LIMIT n`, which uses an index, performs well at any depth and stays stable, at the cost of not allowing random page jumps.
</details>

**6. What is the difference between WSGI and ASGI, and why does blocking inside an `async def` handler hurt?**

<details><summary>Answer</summary>

WSGI is a synchronous interface (`app(environ, start_response)`) for HTTP only; ASGI is an asynchronous interface (`app(scope, receive, send)`) that also supports WebSockets and lifespan events. In an ASGI app many requests share one event loop; a blocking call such as `requests.get` or `time.sleep` inside `async def` stops the loop and delays every other request on that worker. Use `await` with async libraries or plain `def` handlers (run in a thread pool by FastAPI).
</details>

**7. What roles do nginx and Gunicorn play in front of a Python app?**

<details><summary>Answer</summary>

nginx is the reverse proxy: it terminates TLS, serves static files, buffers slow clients, applies limits and forwards requests. Gunicorn is the application server/process manager that starts several worker processes (with Uvicorn workers for ASGI), restarts them if they crash and hands requests to the app. The app trusts the proxy's `X-Forwarded-*` headers only from the proxy's address.
</details>

**8. How do you verify an incoming webhook, and how do you handle duplicates?**

<details><summary>Answer</summary>

Compute an HMAC (usually SHA-256) of the raw request body with the shared secret and compare it to the signature header using a constant-time comparison (`hmac.compare_digest`); optionally reject old timestamps to prevent replays. Respond with 2xx quickly and process asynchronously. Because providers retry, store each event id (unique constraint or Redis) and ignore ones already processed.
</details>

**9. Explain how an idempotency key makes a POST safe to retry.**

<details><summary>Answer</summary>

The client generates a unique key per logical operation and sends it in an `Idempotency-Key` header, reusing it on every retry. The server atomically records the key with the result of the first execution; later requests with the same key return the stored response without performing the action again. A different body under the same key should be rejected, and keys expire after a retention period.
</details>

**10. What does OpenAPI provide, and how does FastAPI relate to it?**

<details><summary>Answer</summary>

OpenAPI is a standard machine-readable description of an HTTP API (paths, methods, parameters, schemas, auth). It enables interactive docs (Swagger UI, ReDoc), client SDK generation and contract tests. FastAPI generates the spec automatically from route signatures and Pydantic models and serves it at `/openapi.json`, with `/docs` and `/redoc` UIs.
</details>
