# Python Full Stack Integration and Frontend

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Big Picture: Ways to Connect Python to a Frontend](#1-the-big-picture-ways-to-connect-python-to-a-frontend)
2. [Server-Rendered Pages with Jinja2 and Django Templates](#2-server-rendered-pages-with-jinja2-and-django-templates)
3. [HTMX and Alpine.js: Dynamic UI Without an SPA](#3-htmx-and-alpinejs-dynamic-ui-without-an-spa)
4. [SSR vs SPA Trade-offs](#4-ssr-vs-spa-trade-offs)
5. [A Python API for a React, Angular or Next.js Frontend](#5-a-python-api-for-a-react-angular-or-nextjs-frontend)
6. [CORS, Dev Proxy and Environment Config](#6-cors-dev-proxy-and-environment-config)
7. [Cookies and Authentication Across Origins](#7-cookies-and-authentication-across-origins)
8. [The Authentication Flow End to End](#8-the-authentication-flow-end-to-end)
9. [OpenAPI and Client Generation](#9-openapi-and-client-generation)
10. [Forms and Validation Shared Across Layers](#10-forms-and-validation-shared-across-layers)
11. [Error Format and Mapping to the UI](#11-error-format-and-mapping-to-the-ui)
12. [Pagination in the UI](#12-pagination-in-the-ui)
13. [File Upload UX](#13-file-upload-ux)
14. [Real-Time Updates in the UI](#14-real-time-updates-in-the-ui)
15. [Static Files and Serving the Frontend](#15-static-files-and-serving-the-frontend)
16. [Monorepo Layout](#16-monorepo-layout)
17. [Deployment Topologies](#17-deployment-topologies)
18. [API Versioning and the BFF Pattern](#18-api-versioning-and-the-bff-pattern)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

Verification note: the FastAPI, CORS preflight, validation-error mapping, OpenAPI `operationId` and Jinja2 autoescape examples marked "verified" were run locally (Python 3.9.6, FastAPI 0.128.8, Starlette 0.49.3, Pydantic 2.13.5, Jinja2 3.1.6) and the outputs shown are real. Frontend code (React, Angular, Next.js, HTMX, orval, openapi-typescript), Django and nginx/Docker snippets were not run locally.

## 1. The Big Picture: Ways to Connect Python to a Frontend

A "full stack" Python application has a browser UI and a Python backend. The central choice is **who builds the HTML**.

```
A) Server-rendered (MPA)           B) SPA + JSON API               C) Hybrid / SSR frontend
-----------------------            ---------------------           ------------------------
Browser <-HTML- Python             Browser <-static JS- CDN        Browser <-HTML- Next.js (Node)
(Django/Flask/Jinja2)              Browser <-JSON- Python API             |-JSON- Python API
                                   (FastAPI/DRF)
```

| Approach | Python role | Frontend | Good for |
|---|---|---|---|
| Server-rendered templates | Routing, data, HTML | Little or no JS; optional HTMX/Alpine | Admin tools, content sites, CRUD apps, small teams |
| SPA (React, Vue, Angular) + JSON API | Pure API | Separate app built and deployed independently | Rich, highly interactive apps, mobile reuse of the API |
| SSR/meta framework (Next.js, Nuxt, SvelteKit) + Python API | Pure API | Node server renders HTML, calls Python | SEO-sensitive and highly interactive apps |
| Python-only UI frameworks (Streamlit, NiceGUI, Reflex, Django + HTMX) | Everything | Generated | Internal tools, dashboards, prototypes |

Neither is "better": choose by team skills, interactivity needs, SEO, and how many clients (web, mobile, partners) consume the same API. Many successful products are Django plus server-rendered pages with HTMX sprinkles. Other sections cover each approach and the glue: CORS, auth, generated clients, errors, pagination, uploads, realtime and deployment.

## 2. Server-Rendered Pages with Jinja2 and Django Templates

The server merges data with a template and returns finished HTML. Jinja2 is used by Flask and available in FastAPI (`Jinja2Templates`); Django has its own template language with similar syntax.

Jinja2 standalone, verified locally, including the crucial autoescaping:

```python
from jinja2 import Environment, DictLoader

env = Environment(loader=DictLoader({"t": "<li>{{ name }}</li>"}), autoescape=True)
print(env.get_template("t").render(name="<b>x</b>"))
# <li>&lt;b&gt;x&lt;/b&gt;</li>
```

User data is HTML-escaped, which prevents XSS. Use `|safe` only on content you generated and sanitized.

### FastAPI with Jinja2 (unverified locally)

```python
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse
from fastapi.staticfiles import StaticFiles
from fastapi.templating import Jinja2Templates

app = FastAPI()
app.mount("/static", StaticFiles(directory="static"), name="static")
templates = Jinja2Templates(directory="templates")

@app.get("/", response_class=HTMLResponse)
def home(request: Request):
    posts = [{"id": 1, "title": "Hello"}, {"id": 2, "title": "World"}]
    return templates.TemplateResponse(request, "home.html", {"posts": posts})
```

```html
<!-- templates/base.html -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{% block title %}My Site{% endblock %}</title>
  <link rel="stylesheet" href="{{ url_for('static', path='site.css') }}">
</head>
<body>
  <nav><a href="/">Home</a></nav>
  {% block content %}{% endblock %}
</body>
</html>

<!-- templates/home.html -->
{% extends "base.html" %}
{% block title %}Posts{% endblock %}
{% block content %}
  <h1>Posts</h1>
  <ul>
  {% for p in posts %}
    <li><a href="/posts/{{ p.id }}">{{ p.title }}</a></li>
  {% else %}
    <li>No posts yet.</li>
  {% endfor %}
  </ul>
{% endblock %}
```

(In recent Starlette versions `TemplateResponse(request, name, context)` is the preferred signature; older docs use `TemplateResponse(name, {"request": request, ...})`.)

### Django templates

```python
# views.py
from django.shortcuts import render, get_object_or_404
from .models import Post

def post_list(request):
    return render(request, "blog/post_list.html", {"posts": Post.objects.order_by("-created")[:20]})
```

```django
{% extends "base.html" %}
{% block content %}
  {% for post in posts %}
    <h2><a href="{% url 'post_detail' post.pk %}">{{ post.title }}</a></h2>
  {% empty %}
    <p>No posts.</p>
  {% endfor %}
{% endblock %}
```

Django escapes by default; `{% csrf_token %}` must be inside every POST form, and `{% url %}` / `{% static %}` generate links so paths are not hard-coded.

### Forms: the classic round trip

```
GET  /signup  -> render form
POST /signup  -> validate -> invalid: re-render with errors + submitted values
                          -> valid:   save, then REDIRECT (303/302) to a GET page
```

The redirect after a successful POST (Post/Redirect/Get) prevents double submission on refresh. Django `forms.Form`/`ModelForm` and Flask-WTF/WTForms handle validation and error display; FastAPI uses `Form(...)` parameters (needs `python-multipart`) or Pydantic models.

Strengths of this approach: one codebase and language, SEO and fast first paint by default, built-in session auth and CSRF, no API versioning problem, minimal JS. Limits: each interaction is a full page load unless you add HTMX or JS, and rich client-side state (drag and drop editors, offline mode) is awkward.

## 3. HTMX and Alpine.js: Dynamic UI Without an SPA

**HTMX** extends HTML with attributes so any element can issue AJAX requests and swap the **HTML fragment** the server returns into the page. You keep server-side templates and logic, and avoid writing JavaScript. **Alpine.js** adds small client-side behaviours (toggles, dropdowns, local state) declaratively in markup.

```html
<script src="https://unpkg.com/htmx.org@2.0.4"></script>
<script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>
```

(Pin versions and consider self-hosting; adding Subresource Integrity attributes is good practice.)

### Live search with HTMX (FastAPI + Jinja2, unverified locally)

```html
<!-- templates/products.html -->
<input type="search" name="q" placeholder="Search"
       hx-get="/products/search"
       hx-trigger="input changed delay:300ms, search"
       hx-target="#results"
       hx-indicator="#spinner">
<span id="spinner" class="htmx-indicator">Loading...</span>
<div id="results">{% include "partials/product_rows.html" %}</div>
```

```html
<!-- templates/partials/product_rows.html -->
{% for p in products %}
  <div class="row">{{ p.name }} - ${{ p.price }}</div>
{% else %}
  <p>No matches.</p>
{% endfor %}
```

```python
@app.get("/products/search", response_class=HTMLResponse)
def search(request: Request, q: str = ""):
    products = repo.search(q)
    return templates.TemplateResponse(request, "partials/product_rows.html", {"products": products})
```

The endpoint returns only the fragment. The same partial is reused for the full page and the update.

Key attributes:

| Attribute | Purpose |
|---|---|
| `hx-get`, `hx-post`, `hx-put`, `hx-delete` | HTTP method and URL |
| `hx-target` | Element to update (CSS selector; `this`, `closest tr`) |
| `hx-swap` | How: `innerHTML` (default), `outerHTML`, `beforeend`, `afterbegin`, `delete`, `none` |
| `hx-trigger` | Event: `click`, `input changed delay:300ms`, `every 5s` (polling), `load`, `revealed` (infinite scroll) |
| `hx-boost="true"` | Turn normal links/forms into AJAX navigation |
| `hx-indicator` | Show a spinner while requesting |
| `hx-confirm` | Browser confirm dialog |
| `hx-vals`, `hx-headers`, `hx-include` | Add data to requests |

Server side helpers: HTMX sends `HX-Request: true`, so a view can return a fragment for HTMX and a full page otherwise. The server can respond with headers like `HX-Redirect`, `HX-Trigger` (fire client events, for example show a toast) and `HX-Retarget`. For Django use `django-htmx`; for FastAPI/Flask check `request.headers.get("HX-Request")`.

### Delete a row and update inline

```html
<tr id="todo-{{ t.id }}">
  <td>{{ t.title }}</td>
  <td><button hx-delete="/todos/{{ t.id }}" hx-target="closest tr" hx-swap="outerHTML swap:200ms"
              hx-confirm="Delete this item?">Delete</button></td>
</tr>
```

```python
@app.delete("/todos/{todo_id}", response_class=HTMLResponse)
def delete_todo(todo_id: int):
    repo.delete(todo_id)
    return HTMLResponse("")         # empty body: the row is replaced by nothing
```

### CSRF with HTMX

Cookie-authenticated HTMX POSTs need the CSRF token, e.g. in Django:

```html
<body hx-headers='{"X-CSRFToken": "{{ csrf_token }}"}'>
```

### Alpine.js for local state

```html
<div x-data="{ open: false }">
  <button @click="open = !open">Menu</button>
  <ul x-show="open" x-transition @click.outside="open = false">
    <li><a href="/profile">Profile</a></li>
  </ul>
</div>
```

Division of labour: HTMX for server round trips, Alpine for purely client-side UI state. Combining them covers most CRUD UIs. Limits: complex client-side state, offline use, and very high-frequency interactions suit a real SPA; and HTMX fragments are not a public API for other clients (add a JSON API separately if you also need mobile apps).

## 4. SSR vs SPA Trade-offs

| Factor | Server-rendered (Python templates) | SPA (client-side rendering) | Next.js-style SSR + Python API |
|---|---|---|---|
| First paint / SEO | Excellent | Blank until JS loads (needs prerendering) | Excellent |
| Interactivity | Page-based, HTMX for fragments | Excellent | Excellent |
| Complexity | Low | Higher: API, state management, build tooling | Highest: three tiers to run |
| Team shape | Full-stack Python devs | Separate frontend and backend skills | Same as SPA, plus Node ops |
| Auth | Cookie sessions, simple | Tokens or cookies across origins | BFF-style cookies possible |
| API reuse (mobile) | Needs a separate API | API is the product | API is the product |
| Hosting | One Python service | Static host/CDN + API | Node server + API |
| Caching | Page/fragment caching in Python or a CDN | Static assets cache forever; API caches per call | ISR/CDN caching in Next.js |

Decision hints:

- Content-heavy, SEO critical, small team: Django/Flask templates (+ HTMX).
- Complex app UI (dashboards, editors) with a dedicated frontend team: SPA + FastAPI/DRF.
- Need SEO and rich UI and already use React: Next.js (App Router) calling the Python API, or a BFF.
- Start simple. Moving from server-rendered to an API-backed SPA later is a rewrite of the UI layer, but a well-factored service layer in Python (business logic separate from views) keeps that option open.

## 5. A Python API for a React, Angular or Next.js Frontend

The Python side exposes a JSON API (FastAPI or DRF); the frontend is a separate project calling it with `fetch`/axios/Angular `HttpClient`.

A complete small FastAPI backend (the CORS and validation parts were run locally):

```python
from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse
from pydantic import BaseModel, Field

app = FastAPI(title="Demo", version="1.0.0")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

class ItemIn(BaseModel):
    name: str = Field(min_length=2)

@app.post("/items", operation_id="createItem", status_code=201)
def create(item: ItemIn):
    return {"id": 1, "name": item.name}
```

Matching consumers:

```tsx
// React (TypeScript) - src/api.ts
const BASE = import.meta.env.VITE_API_URL ?? "";   // Vite exposes VITE_* env vars

export async function createItem(name: string) {
  const res = await fetch(`${BASE}/items`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    credentials: "include",            // send cookies cross-origin (needs CORS credentials)
    body: JSON.stringify({ name }),
  });
  if (!res.ok) throw await res.json();
  return res.json() as Promise<{ id: number; name: string }>;
}
```

```ts
// Angular service
@Injectable({ providedIn: "root" })
export class ItemsService {
  constructor(private http: HttpClient) {}
  create(name: string) {
    return this.http.post<{ id: number; name: string }>(
      `${environment.apiUrl}/items`, { name }, { withCredentials: true });
  }
}
```

```tsx
// Next.js (App Router) - a Server Component fetching on the server, no CORS involved
export default async function Items() {
  const res = await fetch(`${process.env.API_URL}/items`, { cache: "no-store" });
  const items: { id: number; name: string }[] = await res.json();
  return <ul>{items.map((i) => <li key={i.id}>{i.name}</li>)}</ul>;
}
```

Notice that in Next.js server-side fetches are server to server (no browser, no CORS, can use internal network URLs and secrets), whereas client-side fetches run in the browser and need CORS or a proxy.

Design tips for a frontend-friendly API:

- Stable, documented JSON shapes and an OpenAPI spec (section 9).
- Consistent error format (section 11) and pagination envelope (section 12).
- Use `snake_case` in Python and either keep it end to end or configure aliases (Pydantic `alias_generator=to_camel`, DRF camel-case renderers) deliberately; do not mix both by accident.
- ISO 8601 UTC datetimes (`2025-01-31T12:00:00Z`) and explicit time zones; money as integer minor units or strings, never floats.
- Version the API (section 18) and keep responses additive.

## 6. CORS, Dev Proxy and Environment Config

**Origin** = scheme + host + port. `http://localhost:3000` (React dev server) and `http://localhost:8000` (FastAPI) are different origins, so the browser blocks the frontend from reading the API's responses unless the API sends CORS headers (or you avoid cross-origin by proxying).

Real preflight behaviour from the demo app above (verified locally):

```
OPTIONS /items  Origin: http://localhost:3000, Access-Control-Request-Method: POST
-> 200 {'access-control-allow-methods': 'DELETE, GET, HEAD, OPTIONS, PATCH, POST, PUT',
        'access-control-max-age': '600',
        'access-control-allow-credentials': 'true',
        'access-control-allow-origin': 'http://localhost:3000'}

OPTIONS /items  Origin: http://evil.com
-> 400 Disallowed CORS origin
```

A browser sends a **preflight** `OPTIONS` request before "non-simple" requests (JSON `Content-Type`, `Authorization` header, methods other than GET/HEAD/POST). The server must answer with allowed origin, methods and headers. Remember CORS is enforced by the browser only and is a relaxation, not a security gate (see the security note, file 23).

### Option A: configure CORS (above)

Allow exact origins from environment variables so dev/staging/prod differ without code changes:

```python
import os
origins = [o.strip() for o in os.getenv("CORS_ORIGINS", "http://localhost:3000").split(",")]
app.add_middleware(CORSMiddleware, allow_origins=origins, allow_credentials=True,
                   allow_methods=["*"], allow_headers=["*"])
```

### Option B: dev proxy (avoids CORS entirely in development)

The frontend dev server forwards `/api/*` to the backend, so the browser only ever talks to one origin.

Vite (`vite.config.ts`):

```ts
import { defineConfig } from "vite";
export default defineConfig({
  server: {
    proxy: {
      "/api": { target: "http://localhost:8000", changeOrigin: true },
    },
  },
});
```

Next.js (`next.config.js`):

```js
module.exports = {
  async rewrites() {
    return [{ source: "/api/:path*", destination: "http://localhost:8000/:path*" }];
  },
};
```

Angular (`proxy.conf.json`, used by `ng serve --proxy-config proxy.conf.json`):

```json
{ "/api": { "target": "http://localhost:8000", "secure": false, "pathRewrite": { "^/api": "" } } }
```

Create React App used a `"proxy"` field in `package.json`; modern Vite/Next setups use the configs above.

Mirror the same layout in production with a reverse proxy: serve the frontend at `/` and route `/api` to Python, so frontend code always calls relative `/api/...` and **no CORS is needed anywhere** (and cookies are first-party). This same-origin deployment is the simplest and most secure setup.

```nginx
server {
  listen 443 ssl;
  server_name app.example.com;

  location /api/ {
    proxy_pass http://api:8000/;          # trailing slash strips the /api prefix
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
  location / {
    root /usr/share/nginx/html;           # built React/Angular assets
    try_files $uri /index.html;           # SPA fallback for client-side routes
  }
}
```

(When stripping a prefix, tell FastAPI via `FastAPI(root_path="/api")` or `uvicorn --root-path /api` so generated docs and URLs are right; unverified locally.)

### Environment configuration

| Where | Variable | Notes |
|---|---|---|
| Backend | `DATABASE_URL`, `SECRET_KEY`, `CORS_ORIGINS`, `COOKIE_DOMAIN` | Read at runtime (12-factor); see the deployment note, file 27 |
| Vite | `VITE_API_URL` | **Baked at build time** into the JS; anything `VITE_*` is public |
| Next.js | `NEXT_PUBLIC_API_URL` (browser), `API_URL` (server only) | `NEXT_PUBLIC_*` is inlined at build; others stay on the server |
| Angular | `environment.ts` / `environment.prod.ts` | Build-time replacement |

Frontend env vars are **public**: never put secrets in them. For one build deployed to many environments, use a relative `/api` base URL or load a runtime `config.json` at startup.

## 7. Cookies and Authentication Across Origins

Two deployment shapes give different cookie behaviour:

| Shape | Example | Cookie behaviour |
|---|---|---|
| Same origin (reverse proxy) | `app.example.com` serves UI and `/api` | First-party; `SameSite=Lax` works; no CORS; simplest |
| Same site, different origin | `app.example.com` and `api.example.com` | Same *site* (registrable domain `example.com`), so `SameSite=Lax` cookies are still sent on fetch; needs CORS with credentials; cookie `Domain=.example.com` if shared |
| Cross site | `myapp.vercel.app` and `myapi.onrender.com` | Third-party cookies: need `SameSite=None; Secure`; browsers increasingly block or partition third-party cookies, so this is fragile. Avoid by proxying or using a custom domain for both |

Requirements for cookie auth across origins:

1. Server: `Access-Control-Allow-Origin` is the **exact** origin (not `*`) and `Access-Control-Allow-Credentials: true`.
2. Client: `fetch(url, { credentials: "include" })` or Axios `withCredentials: true` or Angular `withCredentials: true`.
3. Cookie attributes appropriate for the shape (above) plus `HttpOnly; Secure`.
4. CSRF protection for state-changing requests (SameSite plus a CSRF token or custom header check) since the browser attaches cookies automatically.

Token-in-header alternative: the SPA keeps an access token in memory and sends `Authorization: Bearer ...`; this avoids CSRF but needs a safe place for the refresh token (an HttpOnly cookie scoped to the refresh endpoint is a good one). Storing long-lived tokens in `localStorage` exposes them to XSS (see file 23).

## 8. The Authentication Flow End to End

A robust flow for a SPA with a Python API (cookie based; unverified locally):

```
1. Login:   POST /api/auth/login {email, password}
            -> 200, Set-Cookie: session=...; HttpOnly; Secure; SameSite=Lax
               (or access token in body + refresh cookie)
2. Load:    GET /api/auth/me  (cookie sent automatically)
            -> 200 {id, email, roles} -> frontend stores user in state
               -> 401 -> show login page
3. Requests: every API call includes credentials
4. Expiry:  API returns 401 -> frontend tries POST /api/auth/refresh ONCE
            -> success: retry original request
            -> failure: clear state, redirect to /login
5. Logout:  POST /api/auth/logout -> server deletes session, clears cookie
            -> frontend clears state and caches, navigates to /login
```

Backend sketch with a refresh-cookie design:

```python
from fastapi import APIRouter, Depends, HTTPException, Response, Request

router = APIRouter(prefix="/auth")

@router.post("/login")
def login(body: LoginIn, response: Response, db=Depends(get_db)):
    user = authenticate(db, body.email, body.password)     # Argon2 verify, uniform errors
    if not user:
        raise HTTPException(401, "Invalid credentials")
    access = create_access_token(user.id, minutes=15)
    refresh = create_refresh_token(db, user.id)             # stored hashed, rotated
    response.set_cookie("refresh_token", refresh, httponly=True, secure=True,
                        samesite="strict", max_age=14 * 86400, path="/api/auth/refresh")
    return {"access_token": access, "token_type": "bearer", "user": UserOut.model_validate(user)}

@router.post("/refresh")
def refresh(request: Request, response: Response, db=Depends(get_db)):
    old = request.cookies.get("refresh_token")
    user_id, new_refresh = rotate_refresh_token(db, old)    # raises 401 on reuse
    response.set_cookie("refresh_token", new_refresh, httponly=True, secure=True,
                        samesite="strict", max_age=14 * 86400, path="/api/auth/refresh")
    return {"access_token": create_access_token(user_id, minutes=15)}

@router.post("/logout", status_code=204)
def logout(request: Request, response: Response, db=Depends(get_db)):
    revoke_refresh_token(db, request.cookies.get("refresh_token"))
    response.delete_cookie("refresh_token", path="/api/auth/refresh")
```

Frontend wrapper that refreshes once on 401 and de-duplicates concurrent refreshes:

```ts
let accessToken: string | null = null;          // memory only, not localStorage
let refreshing: Promise<boolean> | null = null;

async function refresh(): Promise<boolean> {
  refreshing ??= fetch("/api/auth/refresh", { method: "POST", credentials: "include" })
    .then(async (r) => {
      if (!r.ok) return false;
      accessToken = (await r.json()).access_token;
      return true;
    })
    .finally(() => { refreshing = null; });
  return refreshing;
}

export async function api(path: string, init: RequestInit = {}, retry = true): Promise<Response> {
  const res = await fetch(`/api${path}`, {
    ...init,
    credentials: "include",
    headers: { ...init.headers, ...(accessToken && { Authorization: `Bearer ${accessToken}` }) },
  });
  if (res.status === 401 && retry && (await refresh())) return api(path, init, false);
  if (res.status === 401) { accessToken = null; window.location.assign("/login"); }
  return res;
}
```

Practical details:

- On page load the in-memory token is gone, so call `/auth/refresh` (the refresh cookie survives) before the first request.
- Route guards: frontend guards (React Router loaders, Angular guards, Next.js middleware) are UX only; **the API must authorize every request**.
- Next.js with a Python API: keep the session cookie on the Next.js domain, read it in Server Components/route handlers, and forward the token to Python server-side (BFF-style, section 18); middleware can redirect unauthenticated users before rendering.
- Show `403` as "not allowed" (UI), `401` as "log in again".
- OAuth/social login in a SPA: use the Authorization Code + PKCE flow; the typical secure design has the Python backend perform the code exchange and set its own session cookie (see file 23).

## 9. OpenAPI and Client Generation

FastAPI generates an OpenAPI 3 document automatically at `/openapi.json` (with interactive docs at `/docs` and `/redoc`). DRF can generate one with `drf-spectacular`. This spec is the contract that frontends can generate typed clients from, so request and response types never drift out of sync.

Verified locally: giving the route an `operation_id` becomes the operation name used by generators.

```python
c = TestClient(app)
op = c.get("/openapi.json").json()["paths"]["/items"]["post"]
print(list(op.keys())[:4], op["operationId"])
# ['summary', 'operationId', 'requestBody', 'responses'] createItem
```

Default auto-generated operation ids look like `create_items_post`, which produce ugly client method names. Set explicit ones, or use a custom `generate_unique_id_function`:

```python
from fastapi.routing import APIRoute

def custom_id(route: APIRoute) -> str:
    return f"{route.tags[0]}-{route.name}" if route.tags else route.name

app = FastAPI(generate_unique_id_function=custom_id)
```

### openapi-typescript (types only)

```bash
npx openapi-typescript http://localhost:8000/openapi.json -o src/api/schema.d.ts
npm i openapi-fetch
```

```ts
import createClient from "openapi-fetch";
import type { paths } from "./schema";

const client = createClient<paths>({ baseUrl: "/api", credentials: "include" });

const { data, error } = await client.POST("/items", { body: { name: "Book" } });
// `body`, `data` and `error` are all typed from the Python Pydantic models
```

### orval (generates typed functions and React Query/SWR/Angular hooks)

```ts
// orval.config.ts
import { defineConfig } from "orval";
export default defineConfig({
  api: {
    input: "http://localhost:8000/openapi.json",
    output: { target: "src/api/generated.ts", client: "react-query", mode: "single" },
  },
});
```

```bash
npx orval
```

Other generators: `@hey-api/openapi-ts`, OpenAPI Generator (`openapi-generator-cli generate -i openapi.json -g typescript-angular`), `swagger-typescript-api`.

Workflow:

```
Pydantic models + FastAPI routes
        |  (export at build time:  python -c "import json; from app.main import app; print(json.dumps(app.openapi()))" > openapi.json)
        v
openapi.json  --committed or generated in CI-->  generator  --> typed TS client
        |                                                          |
 contract tests / diff checks (oasdiff) in CI              frontend compile fails if API changed
```

Tips: export `openapi.json` from the app object in CI (no server needed), commit it or regenerate in a pre-build step, and add a CI check that the generated client is up to date. Breaking changes then surface as TypeScript compile errors rather than runtime bugs. Mark response models explicitly (`response_model=`) so the spec reflects what you really return, and tag routes for grouping.

## 10. Forms and Validation Shared Across Layers

Validation must run on the server regardless; the frontend repeats the cheap checks for fast feedback. The goal is a **single source of truth** so the layers agree.

Approaches:

1. **Server-rendered forms**: Django forms/WTForms render fields and errors; the rules live only in Python. Add HTML5 attributes (`required`, `maxlength`, `pattern`, `type="email"`) automatically from the form definition (Django does this).
2. **OpenAPI to Zod/Yup schemas**: Pydantic constraints (`min_length`, `ge`, `pattern`, `Literal`/enum) appear in the OpenAPI schema (`minLength`, `minimum`, `pattern`, `enum`). Generators such as orval (`client` with `zod` output), `openapi-zod-client` or `@hey-api/openapi-ts` plugins turn them into client-side validators, which can drive form libraries (React Hook Form, Angular reactive forms).
3. **JSON Schema forms**: render forms directly from the schema (`react-jsonschema-form`).
4. **Server as the arbiter for complex rules**: uniqueness (`email already taken`), cross-field and permission rules can only be decided by the server; show those errors from the API response, mapped to fields (next section).

Pydantic model that produces a rich schema:

```python
from typing import Literal
from pydantic import BaseModel, EmailStr, Field

class SignUp(BaseModel):
    email: EmailStr
    password: str = Field(min_length=12, max_length=128)
    plan: Literal["free", "pro"] = "free"
    age: int = Field(ge=13, le=120)
```

The OpenAPI output includes `minLength: 12`, `maximum: 120`, `enum: ["free", "pro"]`, `format: email`, which a generator turns into matching client checks.

Front-end side with React Hook Form + Zod (the schema generated or hand-mirrored):

```tsx
const schema = z.object({
  email: z.string().email(),
  password: z.string().min(12).max(128),
  plan: z.enum(["free", "pro"]),
  age: z.number().int().min(13).max(120),
});
const form = useForm({ resolver: zodResolver(schema) });
```

Rules of thumb: never skip server validation; do not duplicate complex business rules by hand in two languages (call the server, debounce, show the result); keep error messages consistent; on submit disable the button and prevent double submission, and support server-side field errors on the same inputs.

## 11. Error Format and Mapping to the UI

Pick one error shape for the whole API and convert framework defaults into it. FastAPI's default 422 body is a list of `{loc, msg, type}`; DRF returns field-keyed dicts. Normalize them so the frontend handles one format. A consistent design (a flattened variant of RFC 9457 "problem details"):

```json
{
  "code": "validation_error",
  "message": "Some fields are invalid",
  "fields": { "email": ["Already registered"], "password": ["Too short"] },
  "request_id": "8f1c..."
}
```

Real output of the handler below, verified locally (`name="x"` violates `min_length=2`):

```python
@app.exception_handler(RequestValidationError)
async def ve(request: Request, exc: RequestValidationError):
    errs = {}
    for e in exc.errors():
        errs.setdefault(".".join(str(x) for x in e["loc"][1:]), []).append(e["msg"])
    return JSONResponse(status_code=422, content={"code": "validation_error", "fields": errs})
```

```
{'code': 'validation_error', 'fields': {'name': ['String should have at least 2 characters']}}
```

(`loc` is `("body", "name")`; slicing off the first element drops the `body` location prefix. Nested fields join as `address.zip`; list items include the index.)

A domain error base class mapping to HTTP statuses:

```python
class AppError(Exception):
    status = 400
    code = "app_error"
    def __init__(self, message: str, **extra):
        self.message, self.extra = message, extra

class NotFound(AppError):  status, code = 404, "not_found"
class Conflict(AppError):  status, code = 409, "conflict"

@app.exception_handler(AppError)
async def app_error(request: Request, exc: AppError):
    return JSONResponse(status_code=exc.status,
                        content={"code": exc.code, "message": exc.message, **exc.extra})
```

Status code mapping for the UI:

| Status | Meaning | Typical UI reaction |
|---|---|---|
| 400 / 422 | Invalid input | Show field errors under inputs |
| 401 | Not authenticated or expired | Try refresh, else redirect to login |
| 403 | Forbidden | "You do not have access" page or message |
| 404 | Not found | Not-found view |
| 409 | Conflict (duplicate, stale version) | Explain and offer a fix |
| 413 / 415 | Upload too large or wrong type | Message at the file input |
| 429 | Rate limited | Respect `Retry-After`, show a delay message |
| 5xx | Server problem | Generic toast and retry, send details to Sentry with `request_id` |
| Network failure | No response | "Offline/try again" state |

Frontend mapping helper:

```ts
type ApiError = { code: string; message?: string; fields?: Record<string, string[]> };

async function handle(res: Response) {
  if (res.ok) return res.json();
  const err: ApiError = await res.json().catch(() => ({ code: "unknown" }));
  throw Object.assign(new Error(err.message ?? res.statusText), { status: res.status, ...err });
}

// in a form submit handler (React Hook Form)
try { await createUser(values); }
catch (e: any) {
  if (e.status === 422 && e.fields) {
    for (const [name, msgs] of Object.entries(e.fields)) form.setError(name as any, { message: msgs[0] });
  } else toast.error("Something went wrong. Reference: " + (e.request_id ?? "n/a"));
}
```

Never leak stack traces or SQL in error bodies; log them server-side with a request id and return that id to the client so users can quote it to support.

## 12. Pagination in the UI

Never return unbounded lists. Two server strategies:

| Strategy | Request | Pros | Cons |
|---|---|---|---|
| Offset/limit (page numbers) | `?page=3&page_size=20` or `?offset=40&limit=20` | Jump to page N, simple | Slow on huge tables (large OFFSET), duplicates or skips when data changes |
| Cursor/keyset | `?limit=20&after=<opaque cursor>` | Fast and stable at any depth | No random page jumps; cursor encodes the last seen sort key |

Envelope the frontend can depend on:

```json
{
  "items": [ ... ],
  "total": 1234,
  "page": 3,
  "page_size": 20
}
```

or for cursors:

```json
{ "items": [ ... ], "next_cursor": "eyJpZCI6IDQyfQ", "has_more": true }
```

FastAPI offset version (unverified locally):

```python
from fastapi import Query
from pydantic import BaseModel
from typing import Generic, TypeVar

T = TypeVar("T")

class Page(BaseModel, Generic[T]):
    items: list[T]
    total: int
    page: int
    page_size: int

@app.get("/posts", response_model=Page[PostOut])
def list_posts(page: int = Query(1, ge=1), page_size: int = Query(20, ge=1, le=100), db=Depends(get_db)):
    total = db.scalar(select(func.count()).select_from(Post))
    rows = db.scalars(select(Post).order_by(Post.id.desc()).offset((page - 1) * page_size).limit(page_size)).all()
    return Page(items=rows, total=total, page=page, page_size=page_size)
```

Always apply a stable `ORDER BY` (with a unique tiebreaker such as `id`) or pages will shuffle. Cap `page_size` (`le=100`). DRF has `PageNumberPagination`, `LimitOffsetPagination` and `CursorPagination`; `fastapi-pagination` is a popular add-on.

UI patterns:

- **Numbered pages**: need `total`; store `page` in the URL query string so refresh and sharing work.
- **Infinite scroll / "Load more"**: cursor based; React Query `useInfiniteQuery`, or HTMX `hx-trigger="revealed"` on the last row:

```html
<tr hx-get="/posts?after={{ next_cursor }}" hx-trigger="revealed" hx-swap="afterend">
  <td>Loading more...</td>
</tr>
```

- Keep search/sort/filter state in the URL; reset to page 1 when filters change; show empty and loading states; prefetch the next page; for large totals, display approximate counts (`COUNT(*)` is slow on big tables).

## 13. File Upload UX

Combine the server practices from the background jobs note (file 24) with a good client experience:

1. Validate client-side first (type, size) for instant feedback; the server re-validates.
2. Show a progress bar. `fetch` cannot report upload progress; use `XMLHttpRequest` or axios `onUploadProgress`.
3. Allow cancel (`AbortController`) and retry; show per-file status for multiple files.
4. For big files use **direct-to-storage presigned uploads** (browser to S3) and then tell the API the upload completed.
5. Show image previews via `URL.createObjectURL(file)` and revoke the URL afterwards.
6. Handle server errors (413, 415, 422) next to the input.

```tsx
function upload(file: File, onProgress: (pct: number) => void): Promise<{ file: string }> {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.open("POST", "/api/avatar");
    xhr.withCredentials = true;
    xhr.upload.onprogress = (e) => e.lengthComputable && onProgress(Math.round((e.loaded / e.total) * 100));
    xhr.onload = () => (xhr.status < 300 ? resolve(JSON.parse(xhr.responseText)) : reject(JSON.parse(xhr.responseText)));
    xhr.onerror = () => reject(new Error("network"));
    const form = new FormData();
    form.append("file", file);                 // do NOT set Content-Type yourself; the browser adds the multipart boundary
    xhr.send(form);
  });
}
```

Common mistake: manually setting `Content-Type: multipart/form-data` on `fetch`/axios, which drops the required boundary parameter and makes the server fail to parse the body.

Server-rendered equivalent: a normal `<form method="post" enctype="multipart/form-data">`; HTMX supports it with `hx-encoding="multipart/form-data"` and progress events (`htmx:xhr:progress`).

## 14. Real-Time Updates in the UI

Choose the simplest technique that meets the need (details and server code are in file 24):

| Need | UI technique | Python side |
|---|---|---|
| Job status, occasional refresh | Polling every few seconds (`hx-trigger="every 3s"`, React Query `refetchInterval`) | Plain GET endpoint |
| Server push (notifications, progress, streamed text) | `EventSource` (SSE) | `StreamingResponse` / `sse-starlette` |
| Two-way (chat, collaboration) | `WebSocket` | FastAPI websockets, Django Channels |
| Update cached data when something changes | Invalidate queries on events | Event stream or WebSocket |

React hook consuming SSE (unverified locally):

```tsx
function useJobProgress(jobId: string) {
  const [pct, setPct] = useState(0);
  useEffect(() => {
    const es = new EventSource(`/api/jobs/${jobId}/events`, { withCredentials: true });
    es.addEventListener("progress", (e) => setPct(JSON.parse((e as MessageEvent).data).done * 10));
    es.addEventListener("complete", () => es.close());
    es.onerror = () => es.close();           // EventSource auto-reconnects; close if you do not want that
    return () => es.close();                 // cleanup on unmount or id change
  }, [jobId]);
  return pct;
}
```

HTMX has an SSE extension (`hx-ext="sse" sse-connect="/events" sse-swap="message"`) and a WebSocket extension, so server-rendered UIs can be live too. Authentication for `EventSource` and `WebSocket` uses cookies or a short-lived ticket; proxies must disable buffering and allow upgrades. Always provide a polling fallback and a manual refresh for critical data, and show connection state in the UI.

## 15. Static Files and Serving the Frontend

Three kinds of assets:

| Kind | Examples | Served by |
|---|---|---|
| Your app's static files | CSS, JS, images for server-rendered pages | Framework static handling in dev; WhiteNoise, nginx, or a CDN in production |
| Built frontend bundle | `dist/` or `build/` from Vite/Angular/CRA | Static host/CDN, nginx, or the Python app |
| User uploads | Avatars, documents | Object storage (S3) + CDN or signed URLs |

### FastAPI/Starlette

```python
from fastapi import FastAPI
from fastapi.staticfiles import StaticFiles

app = FastAPI()
# API routes first (register under /api) ...
app.mount("/", StaticFiles(directory="frontend/dist", html=True), name="spa")   # html=True serves index.html for "/"
```

`StaticFiles(html=True)` serves `index.html` for directory paths but does not fall back to `index.html` for unknown client-side routes like `/dashboard/settings`. Add a catch-all or a 404 handler that returns `index.html` for non-API paths:

```python
from fastapi.responses import FileResponse, JSONResponse
from starlette.exceptions import HTTPException as StarletteHTTPException

@app.exception_handler(StarletteHTTPException)
async def spa_fallback(request, exc):
    if exc.status_code == 404 and not request.url.path.startswith("/api"):
        return FileResponse("frontend/dist/index.html")
    return JSONResponse({"detail": exc.detail}, status_code=exc.status_code)
```

(Unverified locally.) Serving a SPA from Python is fine for small deployments; at scale put static assets on a CDN or nginx, because Python workers are an expensive way to ship files.

### Django static files

```python
# settings.py
STATIC_URL = "static/"
STATIC_ROOT = BASE_DIR / "staticfiles"          # collectstatic output
MIDDLEWARE.insert(1, "whitenoise.middleware.WhiteNoiseMiddleware")   # right after SecurityMiddleware
STORAGES = {"staticfiles": {"BACKEND": "whitenoise.storage.CompressedManifestStaticFilesStorage"}}
```

```bash
python manage.py collectstatic --noinput
```

WhiteNoise serves compressed, hashed (cache-busting) static files directly from the Python process with far-future caching, which is enough for many sites, ideally behind a CDN. Django can serve a built SPA by pointing a `TemplateView` at its `index.html` and routing unknown paths to it (a catch-all `re_path(r"^(?!api/|admin/).*$", ...)` placed last).

### Caching rules for a built frontend

- Fingerprinted assets (`app.3f9a1c.js`): `Cache-Control: public, max-age=31536000, immutable`.
- `index.html`: `no-cache` (so users get new bundles on deploy).
- API responses: usually `no-store` or short caching with ETags, and careful `Vary: Cookie/Authorization` when cached by proxies.

## 16. Monorepo Layout

One repository holding backend, frontend and infrastructure simplifies cross-cutting changes (API change plus UI change in one pull request) and CI.

```
myapp/
  backend/
    pyproject.toml          # uv/poetry project
    app/
      main.py
      api/ routers/ models/ schemas/ services/
    tests/
    alembic/ or migrations/
    Dockerfile
  frontend/
    package.json
    src/
    Dockerfile (or built into nginx image)
  shared/
    openapi.json            # exported contract (optional)
  infra/
    docker-compose.yml
    nginx.conf
  .github/workflows/
    backend.yml
    frontend.yml
  Makefile                  # make dev, make test, make gen-client
  README.md
```

Practices:

- **Path-filtered CI**: GitHub Actions `on.push.paths: ["backend/**"]` so frontend-only changes do not run Python tests (and vice versa); one workflow can also detect changed paths.
- One `docker compose up` brings up Postgres, Redis, API and frontend dev server for newcomers.
- A `Makefile` or `justfile` standardizes commands: `make api` (uvicorn --reload), `make web` (npm run dev), `make client` (regenerate TS client from OpenAPI), `make test`.
- Keep the contract in sync: `make client` runs the OpenAPI export and generator; CI fails if the generated code is out of date.
- Separate dependency management (`uv` for Python, `pnpm`/`npm` for JS); tools such as Nx, Turborepo, or Pants/Bazel are optional for large monorepos.
- Alternatively use separate repos with a published OpenAPI contract when teams are independent; the monorepo advantage is atomic changes, the cost is coupling and larger CI.

## 17. Deployment Topologies

```
1. Single container / single service        2. Reverse proxy, two services
------------------------------------        -------------------------------
Python app serves API + static build        nginx/Caddy
(WhiteNoise or StaticFiles)                   /      -> static frontend (or CDN)
Simplest, fewer moving parts                  /api   -> Python (gunicorn/uvicorn)
                                            Same origin: no CORS, first-party cookies

3. Split hosting                            4. SSR frontend + API
---------------                             ---------------------
Frontend on Vercel/Netlify/Cloudflare       Next.js server (Node) + Python API
API on Render/Fly/ECS/Cloud Run             Next.js calls Python server-to-server
Cross-origin: CORS + SameSite/cookie care   Browser talks only to Next.js (BFF)
Use custom domains app./api. to stay        Add a CDN in front
same-site
```

| Topology | Pros | Cons |
|---|---|---|
| Monolith serving everything | One deploy, one origin | Python workers serve static files; frontend and backend release together |
| Reverse proxy + CDN | Same origin, fast static, independent scaling | Needs proxy config |
| Split hosting (Vercel + API host) | Great frontend DX, preview deploys per PR | CORS/cookie complexity; per-PR API previews needed |
| BFF / Next.js in front | Hide API from the browser, server-side token handling | Extra tier to operate |

Whichever you choose: HTTPS everywhere, environment-specific config (`CORS_ORIGINS`, cookie domain, API base URL), health endpoints (`/healthz`), and preview environments per pull request when possible. The Docker, compose and CI details live in the deployment note (file 27).

## 18. API Versioning and the BFF Pattern

### API versioning

A web frontend deployed with the API can change together, but mobile apps, partner integrations and cached frontends call old versions. Strategies:

| Strategy | Example | Notes |
|---|---|---|
| URL path | `/api/v1/orders`, `/api/v2/orders` | Most common and visible; easy routing and docs |
| Header | `Accept: application/vnd.example.v2+json` or `X-API-Version: 2` | Cleaner URLs; harder to test in a browser |
| Query parameter | `/orders?version=2` | Simple but easy to cache wrongly |

FastAPI makes path versioning straightforward (unverified locally):

```python
from fastapi import APIRouter, FastAPI

v1 = APIRouter(prefix="/api/v1")
v2 = APIRouter(prefix="/api/v2")

@v1.get("/users/{uid}")
def user_v1(uid: int): return {"id": uid, "name": "Ada Lovelace"}

@v2.get("/users/{uid}")
def user_v2(uid: int): return {"id": uid, "first_name": "Ada", "last_name": "Lovelace"}

app = FastAPI()
app.include_router(v1)
app.include_router(v2)
```

DRF offers `URLPathVersioning` and `AcceptHeaderVersioning`.

Guidelines: prefer **additive, backward-compatible changes** within a version (new optional fields, new endpoints); breaking changes (removing or renaming fields, changing types or semantics) need a new version; announce deprecations with the `Deprecation`/`Sunset` headers and a changelog; share business logic between versions by keeping thin versioned schemas over one service layer; run `oasdiff` in CI to detect accidental breaking changes; avoid supporting more than two or three versions.

### The BFF (Backend for Frontend) pattern

A BFF is a thin server tailored to one frontend that sits between the browser and your backend services.

```
Browser  <--cookie session-->  BFF (Next.js route handlers / a small FastAPI)  --Bearer/service creds-->  Core Python API(s)
```

Why use it:

- **Keep tokens out of the browser**: the BFF holds access/refresh tokens server-side and gives the browser only an HttpOnly session cookie, removing the XSS token-theft risk and the cross-origin cookie problems (everything is same-origin to the browser).
- **Aggregate calls**: one request to the BFF fans out to several microservices and returns exactly the shape the screen needs (fewer round trips on mobile networks).
- **Shape responses per client**: separate BFFs for web and mobile.
- **Hide internals** and secrets, and apply cross-cutting policy (rate limits, caching).
- **Handle OAuth** for the SPA (the BFF is a confidential client performing the code exchange).

Minimal Next.js route handler acting as a proxy that attaches the token (unverified locally):

```ts
// app/api/[...path]/route.ts
import { cookies } from "next/headers";
import { NextRequest } from "next/server";

async function proxy(req: NextRequest, { params }: { params: Promise<{ path: string[] }> }) {
  const { path } = await params;
  const token = (await cookies()).get("access_token")?.value;     // set at login, HttpOnly
  const upstream = await fetch(`${process.env.API_URL}/${path.join("/")}${req.nextUrl.search}`, {
    method: req.method,
    headers: { "Content-Type": req.headers.get("content-type") ?? "application/json",
               ...(token && { Authorization: `Bearer ${token}` }) },
    body: ["GET", "HEAD"].includes(req.method) ? undefined : await req.text(),
  });
  return new Response(upstream.body, { status: upstream.status, headers: upstream.headers });
}
export { proxy as GET, proxy as POST, proxy as PUT, proxy as DELETE };
```

Trade-offs: another service to build, secure, deploy and keep consistent with the API; risk of becoming a second API with duplicated logic. A BFF is worth it when you have an SSR frontend, multiple backend services, or strict token-handling requirements; for a single SPA and a single API behind one reverse proxy, a same-origin proxy and cookie sessions already deliver most of the benefit.

## Quick Cheat Sheet

| Task | Do |
|---|---|
| Choose rendering | Content/CRUD, small team: Django/Flask templates + HTMX. Rich UI: SPA + API. SEO + rich UI: Next.js + Python API |
| Jinja2 | `Environment(autoescape=True)`; `Jinja2Templates(directory=...)`; `\|safe` only for sanitized HTML |
| HTMX | `hx-get/post`, `hx-target`, `hx-swap`, `hx-trigger="input changed delay:300ms"`; return fragments; send CSRF token via `hx-headers` |
| Alpine | `x-data`, `@click`, `x-show` for local UI state |
| CORS | Exact origins, `allow_credentials=True` only with explicit origins; `fetch(..., {credentials: "include"})` |
| Avoid CORS | Dev: Vite/Next/Angular proxy. Prod: reverse proxy so `/` is frontend and `/api` is Python |
| Cross-origin cookies | Same site (`app.` and `api.` subdomains) preferred; cross-site needs `SameSite=None; Secure` and is fragile |
| Auth flow | login -> `/me` on load -> 401 -> refresh once -> retry -> else login; logout clears server session and client state |
| Env | `VITE_*`/`NEXT_PUBLIC_*` are public and build-time; secrets stay server-side |
| Typed client | FastAPI `/openapi.json` + `operation_id`s -> openapi-typescript/orval/hey-api; regenerate in CI |
| Errors | One JSON shape: `code`, `message`, `fields`, `request_id`; map 401/403/404/409/422/429/5xx to UI states |
| Pagination | Offset with `total` for page numbers; cursor for infinite scroll; cap page size; stable ordering |
| Uploads | Validate both sides; progress via XHR; never set multipart Content-Type manually; presigned direct upload for big files |
| Realtime | Poll, SSE (`EventSource`), or WebSocket; fallback and reconnection |
| Static | WhiteNoise/StaticFiles/nginx/CDN; fingerprinted assets cached for a year; `index.html` no-cache |
| Repo | `backend/`, `frontend/`, `infra/`, path-filtered CI, Makefile |
| Versioning | `/api/v1`, additive changes, deprecation headers |
| BFF | Cookie session to browser, tokens server-side, aggregate and shape responses |

## Practice Questions

**1. What makes `http://localhost:3000` calling `http://localhost:8000` a cross-origin request, and name two ways to make it work in development.**

<details>
<summary>Answer</summary>

An origin is scheme + host + port, so the differing port makes them different origins and the browser blocks reading the response unless CORS headers allow it. Fixes: add CORS middleware on the API allowing `http://localhost:3000`, or configure the frontend dev server proxy (Vite `server.proxy`, Next.js rewrites, Angular `proxy.conf.json`) so the browser calls a single origin.

</details>

**2. Why can you not combine `Access-Control-Allow-Origin: *` with cookie-based credentials, and what must the server do instead?**

<details>
<summary>Answer</summary>

Browsers reject a wildcard origin on credentialed requests. The server must echo an explicit allowed origin from an allowlist, send `Access-Control-Allow-Credentials: true`, and the client must use `credentials: "include"`. The origin value must be an exact match, never reflected blindly.

</details>

**3. Describe the end-to-end login/refresh/logout flow for a SPA with a Python API, including where tokens live.**

<details>
<summary>Answer</summary>

Login posts credentials and receives a short-lived access token (kept in memory) and a rotating refresh token in an HttpOnly Secure SameSite cookie scoped to the refresh path (or a server session cookie). On load the app calls `/auth/me` or refreshes to restore state. A 401 triggers one de-duplicated refresh and a retry; failure redirects to login. Logout calls the API to revoke the refresh token/session and clears client state and caches. The API authorizes every request; frontend guards are only UX.

</details>

**4. What does HTMX return from the server and how does it differ from a JSON API?**

<details>
<summary>Answer</summary>

The server returns HTML fragments (rendered by the same templates) which HTMX swaps into the page at `hx-target` using `hx-swap`. A JSON API returns data that client-side JavaScript must render. HTMX keeps logic and templates on the server and needs little JS, but the fragments are not a reusable public API for other clients.

</details>

**5. How do you get typed TypeScript clients from a FastAPI backend, and why set `operation_id`?**

<details>
<summary>Answer</summary>

FastAPI publishes `/openapi.json`; run a generator (openapi-typescript with openapi-fetch, orval, hey-api, or OpenAPI Generator) against it, ideally exporting the spec from `app.openapi()` in CI. Operation ids become the generated function/method names, and the auto-generated ones (like `create_items_post`) are ugly, so set explicit ones, as with `operation_id="createItem"` (confirmed in the generated spec).

</details>

**6. Your React app posts a file with `fetch` and the server cannot parse it. You had set `headers: {"Content-Type": "multipart/form-data"}`. What is wrong?**

<details>
<summary>Answer</summary>

Setting the header manually omits the multipart `boundary` parameter, which the browser would generate automatically when you pass a `FormData` body and no Content-Type. Remove the header and let the browser set it.

</details>

**7. Compare offset and cursor pagination and say which suits infinite scroll.**

<details>
<summary>Answer</summary>

Offset pagination (`page`, `page_size`) allows jumping to any page and returns totals, but large offsets are slow and results can shift when rows are inserted or deleted. Cursor (keyset) pagination uses the last seen sort key, is fast at any depth and stable, but cannot jump to arbitrary pages. Infinite scroll and feeds suit cursors; admin tables with page numbers suit offset. Both need a deterministic order with a unique tiebreaker.

</details>

**8. Why is a same-origin reverse-proxy deployment (`/` frontend, `/api` Python) often the best topology?**

<details>
<summary>Answer</summary>

The browser sees one origin, so CORS is unnecessary, cookies are first-party (SameSite works, no third-party cookie blocking), the API is not directly exposed, and static files can be served and cached efficiently by nginx or a CDN while Python handles only API traffic. It also keeps frontend code on relative URLs across environments.

</details>

**9. What is a BFF, and what two problems does it solve for an SPA or Next.js frontend using a Python API?**

<details>
<summary>Answer</summary>

A Backend for Frontend is a thin server dedicated to one frontend. It keeps tokens server-side and gives the browser only an HttpOnly session cookie (removing XSS token theft and cross-origin cookie problems), and it aggregates and reshapes calls to downstream services so the client makes fewer round trips and receives screen-specific data. The cost is another component to run and keep in sync.

</details>

**10. A frontend developer says "we validate everything in React, so the API does not need to." Respond, and suggest how to keep the rules consistent.**

<details>
<summary>Answer</summary>

Client-side validation is only UX; attackers and other clients bypass it, so the server must validate everything and own authorization and uniqueness rules. To avoid drift, define constraints once in Pydantic models so they appear in OpenAPI (`minLength`, `maximum`, `enum`), generate client schemas (Zod) from the spec, and map server field errors in a consistent error format back onto the form inputs.

</details>
