# Astro Middleware, Authentication and Security

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Middleware Is](#1-what-middleware-is)
2. [defineMiddleware and the Context](#2-definemiddleware-and-the-context)
3. [sequence and Execution Order](#3-sequence-and-execution-order)
4. [Typing locals](#4-typing-locals)
5. [Redirects Rewrites and Short-Circuiting](#5-redirects-rewrites-and-short-circuiting)
6. [Authentication Strategies Overview](#6-authentication-strategies-overview)
7. [Signed Cookie Sessions Built by Hand](#7-signed-cookie-sessions-built-by-hand)
8. [Server Sessions and Auth Libraries](#8-server-sessions-and-auth-libraries)
9. [Protecting Routes Endpoints and Actions](#9-protecting-routes-endpoints-and-actions)
10. [Security Configuration checkOrigin allowedDomains and Limits](#10-security-configuration-checkorigin-alloweddomains-and-limits)
11. [Content Security Policy](#11-content-security-policy)
12. [Security Headers](#12-security-headers)
13. [XSS and the Danger of set:html](#13-xss-and-the-danger-of-sethtml)
14. [Secrets and Configuration Hygiene](#14-secrets-and-configuration-hygiene)
15. [Rate Limiting Basics](#15-rate-limiting-basics)
16. [Security Checklist and Common Mistakes](#16-security-checklist-and-common-mistakes)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

> **Version notes.** Everything was run against **astro 7.5.2** and `@astrojs/node` 11.2.1 on Node 24.16. Astro 7 requires Node 22.23.4 or newer; the installed Node 22.22.3 was rejected by the CLI (`Node.js v22.22.3 is not supported by Astro!`). Feature versions from the installed config reference: `security.checkOrigin` 4.9.0 (default `true`), `security.allowedDomains` 5.14.2, `security.actionBodySizeLimit` 5.18.0, `security.serverIslandBodySizeLimit` 6.0.0, `security.csp` 6.0.0 (hash `kind` entries 7.1), sessions 5.7.0, route caching 7.0.0. The `output: 'hybrid'` mode no longer exists. For auth libraries the landscape changes quickly, so the library names in sections 6 and 8 are pointers (not exercised locally) and the hand-built code in section 7 is what was actually run.

---

## 1. What Middleware Is

Middleware is code that runs **before** a route renders and can inspect or change the request and the response. It is Astro's single choke point for cross-cutting concerns:

- Authentication (who is this?) and coarse authorisation (may they enter this area?).
- Setting `locals` (per-request data shared with pages, endpoints and actions).
- Logging, request ids, timing.
- Adding security headers to every response.
- Redirects, rewrites and rate limiting.

Create `src/middleware.ts` (or `src/middleware/index.ts`). Export `onRequest`:

```ts
// src/middleware.ts
import { defineMiddleware } from 'astro:middleware';

export const onRequest = defineMiddleware(async (context, next) => {
  const started = performance.now();
  const response = await next();            // run the rest of the chain and the route
  response.headers.set('server-timing', `app;dur=${(performance.now() - started).toFixed(1)}`);
  return response;
});
```

### Where it runs

| Route kind | Middleware runs |
|---|---|
| On-demand pages, endpoints, actions | On every request |
| Prerendered pages | **At build time**, once per page, with no real request |
| Rewrites | Again for the rewritten route (when invoked through `next()` or `rewrite()`) |
| Static asset files | No (served by the static handler before Astro) |

The second row is a classic surprise. A real warning from the scratch build, caused by middleware that read cookies for every route:

```text
[WARN] `Astro.request.headers` was used when rendering the route `src/pages/static.astro'`. `Astro.request.headers` is not available on prerendered pages.
```

Guard request-dependent code with `context.isPrerendered`:

```ts
if (context.isPrerendered) return next();
```

After adding that guard the warning disappeared from the build.

### Middleware vs other layers

| Layer | Good for |
|---|---|
| Reverse proxy or CDN | TLS, compression, coarse rate limits, WAF, static headers |
| Astro middleware | Per-request app logic: auth, locals, headers, redirects |
| Page or endpoint | Route-specific logic and authorisation |
| Action handler | Operation-level authorisation and validation |

Use defence in depth: middleware gates areas, but every sensitive endpoint and action still checks permissions itself.

---

## 2. defineMiddleware and the Context

`defineMiddleware` is an identity helper that gives you types. A middleware is `(context, next) => Response | Promise<Response>` (or void/undefined to continue).

### The context

It is the same `APIContext` seen by endpoints:

| Property | Typical use in middleware |
|---|---|
| `request`, `url` | Read headers, method, path, query |
| `cookies` | Read or write cookies |
| `locals` | Attach data for later code |
| `redirect(path, status)` | Return a redirect Response |
| `rewrite(path)` | Serve other content at the same URL |
| `session` | Server-side session (when configured) |
| `clientAddress` | IP address (adapter dependent) |
| `params`, `routePattern` | Which route matched |
| `isPrerendered` | `true` during static build |
| `cache` | Route-cache controls |
| `csp` | Add CSP directives for this response |
| `site`, `generator`, `currentLocale`, `preferredLocale` | Config and i18n info |

### next()

`next()` calls the next middleware (or the route) and resolves to the `Response`. You can:

- **Pass through**: `return next();`
- **Modify the response**: `const res = await next(); res.headers.set(...); return res;`
- **Short-circuit**: return your own `Response` and never call `next()`.
- **Rewrite**: `return next('/other-path')` or `return next(new Request(...))` reruns the route matching for the new target.

### Reading and modifying the response body

```ts
export const onRequest = defineMiddleware(async (context, next) => {
  const response = await next();
  const contentType = response.headers.get('content-type') ?? '';
  if (!contentType.includes('text/html')) return response;

  const html = await response.text();
  return new Response(html.replace('</body>', '<!-- served by astro --></body>'), {
    status: response.status,
    headers: response.headers,
  });
});
```

Reading the body disables streaming for that response (you wait for all of it), so avoid it for large or slow pages.

### Real example: request id and security headers

```ts
const logger = defineMiddleware(async (context, next) => {
  context.locals.requestId = crypto.randomUUID().slice(0, 8);
  const res = await next();
  res.headers.set('x-request-id', context.locals.requestId);
  res.headers.set('x-content-type-options', 'nosniff');
  res.headers.set('referrer-policy', 'strict-origin-when-cross-origin');
  return res;
});
```

Real response headers from the built server for `GET /api/hello`:

```text
referrer-policy: strict-origin-when-cross-origin
x-content-type-options: nosniff
x-request-id: 144c4289
```

These headers appeared on pages, endpoints, redirects and action responses, which is the point of doing it in middleware.

### Common mistakes

- Forgetting to `return` the response of `next()`.
- Calling `next()` twice.
- Modifying `locals` after calling `next()` and expecting the page to see it (the route already ran).
- Reading cookies on prerendered pages.

---

## 3. sequence and Execution Order

Combine several middleware with `sequence()`. Export the combined function as `onRequest`.

```ts
import { defineMiddleware, sequence } from 'astro:middleware';

const first = defineMiddleware(async (ctx, next) => {
  console.log('first: before');
  const res = await next();
  console.log('first: after');
  return res;
});
const second = defineMiddleware(async (ctx, next) => {
  console.log('second: before');
  const res = await next();
  console.log('second: after');
  return res;
});

export const onRequest = sequence(first, second);
```

Order for a request:

```text
first: before
second: before
  ... route renders ...
second: after
first: after
```

Requests go **down** the list in order, and responses come back **up** in reverse. So:

- Put cheap, always-needed middleware first (request id, logging).
- Put rate limiting before authentication so you do not do expensive verification for abusive clients.
- Put authentication before authorisation checks and before anything that reads `locals.user`.
- Put response decorators (security headers) first, so they wrap everything including early returns from later middleware.

The scratch project used this order and it worked as designed:

```ts
export const onRequest = sequence(logger, rateLimit, auth, prg);
```

A request blocked by `rateLimit` still got the headers from `logger`, because `logger` awaits `next()` and then decorates whatever came back.

### Splitting into files

```text
src/
  middleware/
    index.ts        export const onRequest = sequence(...)
    logger.ts
    auth.ts
    security-headers.ts
```

### Integrations can add middleware

Integrations can inject middleware with `addMiddleware({ entrypoint, order: 'pre' | 'post' })`. `'pre'` runs before your middleware and `'post'` after. i18n routing also contributes its own middleware.

### Actions and middleware

Actions are handled by Astro's own middleware, which runs after yours. To implement Post/Redirect/Get for form actions, call `getActionContext(context)` in your middleware (see the actions notes).

### Common mistakes

- Exporting more than one `onRequest`.
- Expecting later middleware to run after an earlier one returned early.
- Putting heavy middleware first when many requests could be rejected cheaply.

---

## 4. Typing locals

`context.locals` is an empty object per request, typed through the global `App.Locals` interface. Declare it once:

```ts
// src/env.d.ts
declare namespace App {
  interface Locals {
    user?: { id: string; role: 'admin' | 'user' };
    requestId: string;
  }
  interface SessionData {
    cartCount: number;
  }
}
```

Now `context.locals.user` is typed in middleware, pages (`Astro.locals.user`), endpoints and action handlers (`ctx.locals`).

### Rules

| Rule | Why |
|---|---|
| Put only per-request data in `locals` | It lives for one request |
| Keep values serialisable when you can | Some platforms (Cloudflare) attach runtime objects too |
| Set values in middleware, read them elsewhere | One source of truth |
| Do not store secrets you do not need | `locals` can leak through logging of the context |
| Mark optional values with `?` | They are absent for anonymous visitors |

Real use in the scratch project: the middleware set `locals.user` from a cookie and `locals.requestId`; the dashboard page printed `Dashboard for u-ana (user)` and an action returned `rid` from `ctx.locals.requestId`.

### Narrowing helper

```ts
// src/lib/guards.ts
import type { APIContext } from 'astro';

export function requireUser(locals: APIContext['locals']) {
  if (!locals.user) throw new Response('Unauthorized', { status: 401 });
  return locals.user;
}
```

### Locals with the Node middleware mode

When Astro runs inside Express, the fourth argument of the handler becomes the initial `locals` (verified: a value `{ fromExpress: 'express-user' }` appeared as `Astro.locals.fromExpress`). Type those in `App.Locals` as well.

### Prerendered pages and locals

During the static build, `locals` is an empty object that your middleware may fill with build-time data. Do not put user data there for pages that are prerendered, since the output is shared by everyone.

---

## 5. Redirects Rewrites and Short-Circuiting

### Redirect (the browser sees a new URL)

```ts
if (context.url.pathname.startsWith('/dashboard') && !context.locals.user) {
  return context.redirect('/login?next=' + encodeURIComponent(context.url.pathname));
}
```

Real result:

```text
GET /dashboard (no cookie)
HTTP/1.1 302 Found
location: /login?next=%2Fdashboard
```

### Return a Response directly

```ts
if (context.url.pathname.startsWith('/api/private') && !context.locals.user) {
  return new Response(JSON.stringify({ error: 'unauthorized' }), {
    status: 401,
    headers: { 'content-type': 'application/json' },
  });
}
```

Real result: `401` with `{"error":"unauthorized"}` for the API and a redirect for HTML pages. APIs should answer 401 rather than redirecting to a login page that a `fetch` client cannot use.

### Rewrite (URL stays, content changes)

```ts
if (context.url.pathname === '/old-about') return context.rewrite('/about');
```

Verified: `GET /old-about` returned `200` with the About page content. In middleware you can also pass a rewrite to `next('/about')`.

### The `next` parameter after login

Whenever you redirect to a login page with a return URL, validate it on the way back to avoid open redirects:

```ts
function safeNext(value: string | null) {
  // only allow same-site absolute paths, not //evil.com or https://evil.com
  return value && value.startsWith('/') && !value.startsWith('//') ? value : '/dashboard';
}
return redirect(safeNext(url.searchParams.get('next')), 303);
```

### Redirect status codes

| Status | Use |
|---|---|
| 301 / 308 | Permanent (cached heavily) |
| 302 / 307 | Temporary |
| 303 | After a POST, so the browser performs a GET |

### Common mistakes

- Redirect loops: do not guard `/login` itself.
- Returning HTML redirects for JSON clients.
- Building the redirect target from `?next=` without validation.

---

## 6. Authentication Strategies Overview

Authentication answers "who is this request from?". Pick a strategy first; libraries come second.

| Strategy | State stored | Revocation | Fits |
|---|---|---|---|
| **Server session** (random id in an `HttpOnly` cookie, data in DB/Redis/KV) | Server | Immediate (delete the record) | Most full-stack apps, the safest default |
| **Signed cookie token** (a JWT-like payload signed with HMAC, in an `HttpOnly` cookie) | Client (stateless) | Hard until expiry (needs a denylist) | Small apps, short-lived sessions |
| **Opaque API tokens / API keys** in `Authorization` header | Server (hashed) | Immediate | Machine clients, mobile apps |
| **OAuth/OIDC login** (Google, GitHub...) | Usually creates a server session | Via your session | Social login, SSO |
| **Hosted auth** (Clerk, Auth0, Supabase Auth, Firebase) | Provider | Provider dashboard | When you do not want to run auth yourself |
| **Passkeys / WebAuthn** | Server stores public keys | Immediate | Modern passwordless |

Library pointers (names as of writing; verify current status before adopting, none was run locally):

| Option | Notes |
|---|---|
| Auth.js (`auth-astro` community adapter) | OAuth and credentials, many providers |
| Better Auth | TypeScript-first, framework agnostic, has an Astro integration guide |
| Clerk (`@clerk/astro`) | Hosted users, prebuilt UI components, middleware helper |
| Supabase Auth, Firebase Auth | Tied to those platforms, cookie handling through their SSR helpers |
| Lucia | The library was wound down in favour of a learning resource; its patterns (session table, hashed session ids) remain a good blueprint for hand-built sessions |
| Astro's own session API | A building block for server sessions (section 8) |

### General rules for any strategy

1. **Never roll your own cryptography.** Hash passwords with a slow, salted algorithm (Argon2id, scrypt, bcrypt, or PBKDF2 with a high iteration count). Use well-reviewed libraries when possible.
2. Session cookies: `HttpOnly`, `Secure` (in production), `SameSite=Lax` or stricter, a limited `maxAge`, `path=/`.
3. Do not put access tokens in `localStorage` (XSS can read it).
4. Use constant-time comparison for tokens and signatures.
5. Rotate or regenerate the session id at login and privilege changes.
6. Return the same error for "unknown user" and "wrong password".
7. Rate limit login and password-reset endpoints.
8. Store only hashes of long-lived API keys and reset tokens.

### Where authentication happens in Astro

```text
request -> middleware: read cookie/header, verify, set locals.user
        -> route (page, endpoint, action): read locals.user, authorise
```

Verify credentials in middleware **once**, then everything else trusts `locals.user`.

---

## 7. Signed Cookie Sessions Built by Hand

This section shows a complete, runnable flow using only Web Crypto, so it works on Node, Vercel, Netlify and Cloudflare. It is an educational reference: for production prefer a vetted library, but understanding it makes every library easier to evaluate.

### Token helpers

```ts
// src/lib/auth.ts
const enc = new TextEncoder();
const b64url = (buf: ArrayBuffer | Uint8Array) =>
  Buffer.from(buf instanceof Uint8Array ? buf : new Uint8Array(buf)).toString('base64url');

async function hmacKey(secret: string) {
  return crypto.subtle.importKey('raw', enc.encode(secret), { name: 'HMAC', hash: 'SHA-256' }, false, ['sign', 'verify']);
}

export async function signToken(payload: Record<string, unknown>, secret: string, ttlSec = 3600) {
  const body = b64url(enc.encode(JSON.stringify({ ...payload, exp: Math.floor(Date.now() / 1000) + ttlSec })));
  const sig = b64url(await crypto.subtle.sign('HMAC', await hmacKey(secret), enc.encode(body)));
  return `${body}.${sig}`;
}

export async function verifyToken(token: string, secret: string) {
  const [body, sig] = token.split('.');
  if (!body || !sig) return null;
  const ok = await crypto.subtle.verify('HMAC', await hmacKey(secret), Buffer.from(sig, 'base64url'), enc.encode(body));
  if (!ok) return null;                       // crypto.subtle.verify compares in constant time
  const payload = JSON.parse(Buffer.from(body, 'base64url').toString());
  return payload.exp > Date.now() / 1000 ? payload : null;
}

export async function hashPassword(password: string, salt = crypto.getRandomValues(new Uint8Array(16))) {
  const key = await crypto.subtle.importKey('raw', enc.encode(password), 'PBKDF2', false, ['deriveBits']);
  const bits = await crypto.subtle.deriveBits({ name: 'PBKDF2', hash: 'SHA-256', salt, iterations: 100_000 }, key, 256);
  return `${b64url(salt)}.${b64url(bits)}`;
}
```

(`Buffer` is available on Node; on Workers enable Node compatibility or use `btoa` helpers. For production password storage, use more PBKDF2 iterations than shown or a memory-hard function.)

### The secret

Declare it with the type-safe env schema and read it at runtime:

```js
// astro.config.mjs
env: { schema: { SESSION_SECRET: envField.string({ context: 'server', access: 'secret', min: 8 }) }, validateSecrets: true }
```

Use at least 32 random bytes in production (`openssl rand -base64 32`).

### Login endpoint

```ts
// src/pages/auth/login.ts
import type { APIRoute } from 'astro';
import { SESSION_SECRET } from 'astro:env/server';
import { signToken, checkPassword, hashPassword } from '../../lib/auth';

// Demo store; in real life query your database
const USERS = { ana: { id: 'u-ana', role: 'user', hash: await hashPassword('correct horse') } };

export const POST: APIRoute = async ({ request, cookies, redirect }) => {
  const form = await request.formData();
  const user = USERS[String(form.get('username')) as keyof typeof USERS];
  if (!user || !(await checkPassword(String(form.get('password')), user.hash))) {
    return new Response('Invalid credentials', { status: 401 });   // same message either way
  }
  const token = await signToken({ sub: user.id, role: user.role }, SESSION_SECRET, 3600);
  cookies.set('sid', token, { httpOnly: true, secure: true, sameSite: 'lax', path: '/', maxAge: 3600 });
  return redirect('/dashboard', 303);
};
```

(In the scratch test `secure` was `false` because the server ran on plain HTTP; use `true` in production.)

### Verification in middleware

```ts
const auth = defineMiddleware(async (context, next) => {
  if (context.isPrerendered) return next();
  const signed = context.cookies.get('sid')?.value;
  if (signed) {
    const p = await verifyToken(signed, SESSION_SECRET);
    if (p) context.locals.user = { id: p.sub, role: p.role };
  }
  if (context.url.pathname.startsWith('/dashboard') && !context.locals.user) {
    return context.redirect('/login?next=' + encodeURIComponent(context.url.pathname));
  }
  return next();
});
```

### Real results

| Step | Result |
|---|---|
| Login with a wrong password | `HTTP/1.1 401 Unauthorized` |
| Login with the right password | `HTTP/1.1 303 See Other`, `location: /dashboard`, `set-cookie: sid=eyJzdWIiOiJ1LWFuYSIs...; Max-Age=3600; Path=/; HttpOnly; SameSite=Lax` |
| `GET /dashboard` with the cookie | `<h1>Dashboard for u-ana (user)</h1>` |
| Same cookie with the last character of the signature changed | `302` to `/login?next=%2Fdashboard` (rejected) |
| Forged payload with `role: admin` and the old signature | `302` (rejected: the signature no longer matches the body) |

The token is base64url JSON plus an HMAC. Anyone can **read** the payload, so never put secrets in it. Only the server can **create** a valid one.

### Weaknesses of this stateless design

- **No revocation**: stealing the cookie works until `exp`. Mitigate with short lifetimes and a server-side denylist, or use a server session.
- **Rotating the secret** logs everybody out (which is also the emergency lever).
- **Role changes** are not reflected until the token expires; re-read roles from the database for sensitive operations.
- JWT libraries add standard claims (`iss`, `aud`, `nbf`) and algorithm negotiation; the classic JWT bug is accepting `alg: none` or the wrong algorithm. Pin the algorithm when you use a JWT library such as `jose`.

### Logout

```ts
export const POST: APIRoute = ({ cookies, redirect }) => {
  cookies.delete('sid', { path: '/' });      // same path as when it was set
  return redirect('/', 303);
};
```

Use POST for logout (a GET could be triggered by prefetching or an image tag).

### Common mistakes

- Comparing signatures with `===` (use constant-time verify).
- Not checking `exp`.
- Putting the user's email or roles in a token and trusting them forever.
- Setting cookies without `httpOnly`.

---

## 8. Server Sessions and Auth Libraries

A server session stores the data on the server and puts only a random id in the cookie. Astro provides a session API (5.7.0) you can use as the storage layer.

### Using Astro's session API for login state

```ts
// src/env.d.ts
declare namespace App {
  interface SessionData {
    user?: { id: string; role: 'admin' | 'user' };
  }
}
```

```ts
// src/pages/auth/login.ts (variant)
export const POST: APIRoute = async ({ request, session, redirect }) => {
  const form = await request.formData();
  const user = await verifyCredentials(String(form.get('email')), String(form.get('password')));
  if (!user) return new Response('Invalid credentials', { status: 401 });

  await session!.regenerate();                  // new id after login (prevents fixation)
  session!.set('user', { id: user.id, role: user.role });
  return redirect('/dashboard', 303);
};
```

```ts
// middleware
const auth = defineMiddleware(async (context, next) => {
  if (!context.isPrerendered) {
    const user = await context.session?.get('user');
    if (user) context.locals.user = user;
  }
  return next();
});
```

```ts
// logout
export const POST: APIRoute = ({ session, redirect }) => {
  session!.destroy();
  return redirect('/', 303);
};
```

From the scratch server, the session behaviour that matters here:

| Operation | Observed |
|---|---|
| `set` then read in a later request | Same value, same session id |
| `regenerate()` | New session id, data preserved |
| `destroy()` | Next request starts with a new empty session and new id |
| Default cookie | `astro-session`, `HttpOnly`, `Secure`, `SameSite=Lax` |

The Node adapter uses filesystem storage by default (suitable for one server), Netlify uses Netlify Blobs, Cloudflare a KV binding. Elsewhere, configure `session.driver` with a shared store (Redis, Upstash, a database through `db0`). Keep `ttl` modest.

### Library integrations (not run locally)

Typical wiring for any library is the same:

```ts
// middleware sketch for a library that exposes getSession(request)
const auth = defineMiddleware(async (context, next) => {
  const session = await lib.getSession(context.request.headers);
  context.locals.user = session?.user;
  return next();
});
```

Plus a catch-all route for the library's handler (OAuth callbacks, sign-in/out):

```ts
// src/pages/api/auth/[...all].ts
export const prerender = false;
export const ALL: APIRoute = ({ request }) => lib.handler(request);
```

| Library | Integration style |
|---|---|
| Better Auth | Mount its handler at `/api/auth/[...all]`, read the session in middleware |
| Auth.js via `auth-astro` | Integration adds routes; call its `getSession(request)` |
| Clerk `@clerk/astro` | Integration adds `clerkMiddleware()`, use `Astro.locals.auth()` and components |
| Supabase | Create a server client from cookies in middleware, refresh tokens on each request |

Always read the current docs of the library for exact function names; they change between majors.

### OAuth flow in short

1. `GET /auth/github` redirects to the provider with a random `state` stored in a short-lived cookie (and a PKCE verifier).
2. Provider redirects to `/auth/github/callback?code=...&state=...`.
3. Verify `state` equals the cookie, exchange the code for tokens, fetch the profile.
4. Find or create the user, create a server session, redirect to the app.

Skipping the `state` check enables login CSRF.

### Common mistakes

- Using the default filesystem session driver on serverless or multi-instance deployments.
- Forgetting `regenerate()` after login.
- Storing OAuth access tokens in cookies or `locals` longer than needed.
- Trusting the profile email without checking that the provider verified it.

---

## 9. Protecting Routes Endpoints and Actions

Protection happens at several levels. Each answers a different question.

| Level | Question | Tool |
|---|---|---|
| Area gate | May anyone anonymous enter `/dashboard/*`? | Middleware redirect or 401 |
| Page | May **this** user see **this** resource? | Check in the page frontmatter |
| Endpoint | May this caller perform this method? | Check in the handler |
| Action | May this user run this operation? | Check in the handler |

### Area gate in middleware

```ts
const PROTECTED = ['/dashboard', '/account'];
const ADMIN = ['/admin'];

const gate = defineMiddleware((context, next) => {
  const { pathname } = context.url;
  const user = context.locals.user;

  if (ADMIN.some((p) => pathname.startsWith(p)) && user?.role !== 'admin') {
    return user ? new Response('Forbidden', { status: 403 }) : context.redirect('/login');
  }
  if (PROTECTED.some((p) => pathname.startsWith(p)) && !user) {
    return context.redirect('/login?next=' + encodeURIComponent(pathname));
  }
  return next();
});
```

Distinguish **401** (not authenticated) from **403** (authenticated but not allowed).

### Pages: resource-level checks

```astro
---
// src/pages/orders/[id].astro
export const prerender = false;
const user = Astro.locals.user;
if (!user) return Astro.redirect('/login');

const order = await getOrder(Astro.params.id!);
if (!order) return new Response(null, { status: 404 });
if (order.userId !== user.id) return new Response(null, { status: 404 }); // do not reveal existence
---
```

Returning 404 (instead of 403) for resources a user must not know exist avoids leaking ids.

### Endpoints

```ts
// src/pages/api/private/me.ts
export const GET: APIRoute = ({ locals }) => Response.json(locals.user);
```

Real behaviour: anonymous `GET /api/private/me` returned `401 {"error":"unauthorized"}` (from middleware). With a valid cookie it returned `{"id":"u1","role":"admin"}`.

### Actions

Every action is a public endpoint. Check inside the handler (see the actions notes):

```ts
handler: async (_, ctx) => {
  if (!ctx.locals.user) throw new ActionError({ code: 'UNAUTHORIZED' });
  ...
}
```

A path-prefix gate in middleware does **not** cover `/_actions/...` or server-island URLs unless you add them to the list. Do not depend on URL-pattern gates alone for sensitive operations.

### Prerendered pages cannot be protected

A prerendered page is a static file served to anyone. If a page needs authentication it must be on-demand (`export const prerender = false`), otherwise the middleware gate does not run per request. This is a frequent mistake in `output: 'static'` projects with an adapter.

### Cache safety for protected pages

Add `Cache-Control: private, no-store` to authenticated responses (in middleware, based on `locals.user`) so CDNs and shared caches never store them:

```ts
const res = await next();
if (context.locals.user) res.headers.set('cache-control', 'private, no-store');
return res;
```

### Server islands

Server islands (`server:defer`) are separate requests to a `/_server-islands/...` route; check in your own setup that your middleware also runs for them, and do not assume the page's `locals` are carried over.

### CSRF for authenticated actions

Cookie-based auth means the browser attaches the cookie on cross-site requests unless `SameSite` blocks it. `SameSite=Lax` plus Astro's origin check on form posts (see the next section) covers the normal cases.

### Common mistakes

- Protecting only the UI (hiding links) but not the endpoint.
- Prefix gates that miss `/api` or `/_actions`.
- Using 403 for unknown resources, revealing which ids exist.
- Forgetting `prerender = false` on authenticated pages.

---

## 10. Security Configuration checkOrigin allowedDomains and Limits

All of these live under `security` in `astro.config.mjs`.

```js
export default defineConfig({
  security: {
    checkOrigin: true,                       // default
    allowedDomains: [{ hostname: '**.example.com', protocol: 'https' }],
    actionBodySizeLimit: 1024 * 1024,        // default 1 MB
    serverIslandBodySizeLimit: 1024 * 1024,  // default 1 MB
    csp: false,                              // see next section
  },
});
```

### checkOrigin (CSRF for forms)

Verified rules from the installed source and tests:

| Request | Result |
|---|---|
| `POST` form (urlencoded or multipart) with `Origin: http://evil.com` | `403 Cross-site POST form submissions are forbidden` |
| `POST` form with `Sec-Fetch-Site: cross-site` | `403` |
| `POST` form with `Sec-Fetch-Site: same-origin` | allowed |
| `POST` form with neither header (curl) | allowed |
| `POST` with `Content-Type: application/json` | **not checked** (protected by CORS rules instead) |
| `GET`, `HEAD`, `OPTIONS` | never checked (keep them side-effect free) |
| Prerendered routes | never checked |

The check runs only for on-demand routes, and the source marks "check every unsafe request regardless of content type" as a planned change for Astro 8. Until then do not rely on `checkOrigin` for JSON endpoints: use `SameSite` cookies, restrictive CORS, and tokens for sensitive APIs.

### The host problem

`checkOrigin` compares the browser's `Origin` with Astro's computed origin for the request. In the scratch Node server Astro reported `http://localhost:4402` for requests addressed to `127.0.0.1:4402`, so `Origin: http://127.0.0.1:4402` was rejected while `Origin: http://localhost:4402` passed. Behind a proxy, a mismatch breaks all forms. Fix with `allowedDomains`:

```js
security: {
  allowedDomains: [
    { hostname: 'app.example.com', protocol: 'https' },
    { hostname: '**.staging.example.com', protocol: 'https' },
  ],
}
```

How it works (from the config reference): when set, Astro validates `X-Forwarded-Host` against these patterns; a non-matching header is **ignored** and the original host used; `X-Forwarded-Port` is trusted only when it matches a pattern's `port`. Without the option, forwarded host headers are not trusted at all. `*.example.com` matches one subdomain level and `**.example.com` any depth. An empty object (`[{}]`) allows any domain: only use it when you fully control a proxy that overwrites the header, since it enables host-header injection into `Astro.url` (password-reset links, canonical URLs).

### Size limits

| Option | Default | Protects |
|---|---|---|
| `actionBodySizeLimit` | 1 MB | Action request bodies (verified: a 2 MB upload returned `413 CONTENT_TOO_LARGE`) |
| `serverIslandBodySizeLimit` | 1 MB | Server island request bodies |
| Node adapter `bodySizeLimit` | 1 GB | Any request body the Node adapter handles |

Lower the Node adapter limit for public apps that do not accept large uploads.

### Dev toolbar and dev server

The dev server is not hardened for the public internet. Do not expose `astro dev` beyond localhost (`server.host: true` exposes it on the network).

### Common mistakes

- Disabling `checkOrigin` to silence a proxy problem.
- Using `allowedDomains: [{}]` on a server reachable directly from the internet.
- Assuming the 1 GB adapter default is acceptable for public forms.

---

## 11. Content Security Policy

CSP is a response header (or meta tag) that tells the browser which scripts, styles, images and connections are allowed. Its main purpose is to limit the damage of XSS. Astro (6.0.0 and later) has built-in support, off by default:

```js
export default defineConfig({
  security: {
    csp: {
      algorithm: 'SHA-256',                 // SHA-256 (default), SHA-384 or SHA-512
      directives: [
        "default-src 'self'",
        "img-src 'self' https://images.example.com",
      ],
      // scriptDirective / styleDirective: { resources, hashes } for extra sources and hashes
    },
  },
});
```

`csp: true` enables it with defaults. Astro computes **hashes** of every script and style it emits and writes them into `script-src` and `style-src`, so inline code it generated is allowed without `'unsafe-inline'`.

### What it produced (verified)

**Static (prerendered) page**: a `<meta http-equiv="content-security-policy">` in `<head>`:

```html
<meta http-equiv="content-security-policy" content="default-src 'self';img-src 'self' https://images.example.com; script-src 'self' 'sha256-bUFc...' 'sha256-xIb/...' ...; style-src 'self' 'sha256-KJ/E...';">
```

**On-demand page** (Node adapter): a real **HTTP header**, with directives added at request time through `Astro.csp.insertDirective`:

```astro
---
export const prerender = false;
Astro.csp.insertDirective("connect-src 'self' https://api.example.com");
---
```

```text
content-security-policy: default-src 'self';img-src 'self' https://images.example.com;connect-src 'self' https://api.example.com; script-src 'self' 'sha256-lnlUrmSz...' 'sha256-9YDh8vLS...' ...; style-src 'self' 'sha256-f/t4Dy+x...' 'sha256-sBnJf5oc...';
```

The bundled script on that page was emitted as `<script type="module">console.log(`bundled`);</script>` and its hash was one of the listed values.

### The per-request API

`context.csp` / `Astro.csp` offers `insertDirective`, `insertScriptResource`, `insertScriptHash`, `insertStyleResource` and `insertStyleHash`. Use them for third-party scripts that only some pages load:

```astro
---
Astro.csp.insertScriptResource('https://js.stripe.com');
Astro.csp.insertDirective("frame-src https://js.stripe.com");
---
```

### Limitations stated in the config reference (7.5.2)

1. **External scripts and styles** are not supported out of the box: add their hashes or origins yourself.
2. **`<ClientRouter />` view transitions are not supported** with Astro's CSP; consider the browser-native View Transitions API instead.
3. **Shiki** syntax highlighting uses inline styles that cannot work; use Prism.
4. Including `'unsafe-inline'` in a directive makes Astro stop emitting hashes for it (browsers ignore `'unsafe-inline'` when hashes exist), reducing security to that level.
5. CSP does not apply in `astro dev`; test with `build` plus the real server or `preview`.

### Hand-written CSP (alternative)

If you cannot use Astro's CSP, send a header from middleware. Without hashes you will need nonces or `'unsafe-inline'`, which defeats much of the protection for inline scripts:

```ts
res.headers.set('content-security-policy', "default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'");
```

Because Astro bundles scripts into external files or small inline modules, `script-src 'self'` with Astro's built hashes is usually workable.

### Roll out safely

1. Start with `Content-Security-Policy-Report-Only` and a reporting endpoint.
2. Fix violations (third-party tags, inline handlers).
3. Switch to enforcing.

### Common mistakes

- Enabling CSP and then wondering why `<ClientRouter />` or an analytics snippet breaks.
- Whitelisting `*` or `https:` in `script-src`.
- Forgetting `frame-ancestors` (clickjacking) and `object-src 'none'`.

---

## 12. Security Headers

Set a baseline of headers in one middleware (or in your CDN/proxy). The scratch project set two and the built server returned them on every response type.

```ts
const securityHeaders = defineMiddleware(async (_context, next) => {
  const res = await next();
  const h = res.headers;
  h.set('X-Content-Type-Options', 'nosniff');
  h.set('Referrer-Policy', 'strict-origin-when-cross-origin');
  h.set('X-Frame-Options', 'DENY');                       // or use CSP frame-ancestors
  h.set('Permissions-Policy', 'camera=(), microphone=(), geolocation=()');
  h.set('Cross-Origin-Opener-Policy', 'same-origin');
  if (!h.has('Strict-Transport-Security')) {
    h.set('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  }
  return res;
});
```

| Header | Purpose |
|---|---|
| `X-Content-Type-Options: nosniff` | Stops MIME sniffing (script execution of uploaded files) |
| `Referrer-Policy` | Limits URL leakage to other sites |
| `X-Frame-Options` / CSP `frame-ancestors` | Clickjacking protection |
| `Permissions-Policy` | Disables browser features you do not use |
| `Strict-Transport-Security` | Forces HTTPS on later visits (set once HTTPS works everywhere) |
| `Cross-Origin-Opener-Policy` | Isolates the browsing context group |
| `Content-Security-Policy` | Previous section |
| `Cache-Control: private, no-store` | For authenticated pages |

### Prerendered files

Static files are served by the platform's file server or CDN, so middleware headers do not apply to them in production (middleware only runs at build time for those routes). Configure headers there: `_headers` on Netlify and Cloudflare, `vercel.json` headers on Vercel, nginx `add_header`. Astro's CSP for static pages is emitted as a `<meta>` tag, so it works even when you cannot set headers.

### CORS

Only add CORS headers where cross-origin access is intended, and never `Access-Control-Allow-Origin: *` together with credentials:

```ts
const allowed = new Set(['https://app.example.com']);
export const GET: APIRoute = ({ request }) => {
  const origin = request.headers.get('origin') ?? '';
  const headers = new Headers({ 'Content-Type': 'application/json', Vary: 'Origin' });
  if (allowed.has(origin)) headers.set('Access-Control-Allow-Origin', origin);
  return new Response(JSON.stringify({ ok: true }), { headers });
};
```

### Cookies as security headers

All the `Set-Cookie` attributes in section 7 count as security configuration. Use the `__Host-` prefix for session cookies where possible (`__Host-sid` requires `Secure`, `Path=/`, and no `Domain`).

---

## 13. XSS and the Danger of set:html

Cross-site scripting (XSS) means attacker-controlled markup runs in your visitors' browsers. Astro helps by default and gives you ways to disable that help.

### Default: automatic escaping

Expressions in templates are HTML-escaped. Verified with `GET /xss?q=<script>alert(1)</script>`:

```astro
<p id="safe">{q}</p>
```

```html
<p id="safe">&lt;script&gt;alert(1)&lt;/script&gt;</p>
```

### set:html: no escaping

```astro
<div id="danger" set:html={q}></div>
```

```html
<div id="danger"><script>alert(1)</script></div>
```

The attacker's script is now in the page. `set:html` is for HTML **you trust or have sanitised**: Markdown rendered by your own pipeline, CMS content from a trusted editor, SVG from your repo.

### Safer use

| Situation | Do |
|---|---|
| Rendering Markdown from users | Use a Markdown renderer plus a sanitiser (for example `sanitize-html` or DOMPurify on the server) |
| CMS rich text | Sanitise on the server before `set:html`, or render a structured format (portable text, blocks) with components |
| JSON in a `<script>` for the client | `set:html={JSON.stringify(data).replace(/</g, '\\u003c')}` to prevent `</script>` breakouts |
| Inline `<style>` with data | Do not interpolate user input into CSS |

```astro
---
import sanitizeHtml from 'sanitize-html';
const clean = sanitizeHtml(post.bodyHtml, { allowedTags: ['p', 'a', 'strong', 'em', 'ul', 'ol', 'li', 'code', 'pre', 'h2', 'h3'], allowedAttributes: { a: ['href'] } });
---
<article set:html={clean} />
```

### URLs in attributes are not safe by default

Escaping does not stop dangerous URL schemes. The same test page rendered:

```html
<a href="javascript:alert(1)">link</a>
```

for `?q=javascript:alert(1)`. Validate URLs from users:

```ts
function safeHref(value: string) {
  try {
    const u = new URL(value, 'https://example.com');
    return ['http:', 'https:', 'mailto:'].includes(u.protocol) ? value : '#';
  } catch { return '#'; }
}
```

### Other XSS sources

- `define:vars` and JSON blobs serialised into the page.
- `innerHTML`, `insertAdjacentHTML` and `document.write` in client scripts (use `textContent` or `createElement`).
- Framework escape hatches (`dangerouslySetInnerHTML` in React, `v-html` in Vue, `{@html}` in Svelte).
- Markdown with raw HTML enabled and untrusted input.
- Uploaded SVG or HTML files served from your origin (serve user uploads from a separate domain or with `Content-Disposition: attachment` and `nosniff`).
- Open redirects that end in `javascript:` URLs.

### Defence in depth

1. Escape by default (stay away from `set:html`).
2. Sanitise rich text on the server.
3. Use a strict CSP (section 11).
4. `HttpOnly` cookies, so injected scripts cannot read session cookies.
5. `nosniff`.

### Common mistakes

- Using `set:html` with query-string or form data.
- Sanitising on the client only.
- Allowing `style` and `on*` attributes in the sanitiser allow-list.
- Trusting "internal" content that is actually user-editable.

---

## 14. Secrets and Configuration Hygiene

### Declare secrets, do not scatter `import.meta.env`

```js
env: {
  schema: {
    SESSION_SECRET: envField.string({ context: 'server', access: 'secret', min: 32 }),
    DATABASE_URL:   envField.string({ context: 'server', access: 'secret', url: true }),
    PUBLIC_SITE_NAME: envField.string({ context: 'client', access: 'public', default: 'My site' }),
  },
  validateSecrets: true,
}
```

- `client` + `secret` is not allowed, so a secret cannot be wired into browser code by mistake.
- Importing `astro:env/server` from client code is a build error.
- `validateSecrets: true` fails the build (and the dev server) when a secret is missing or invalid. Verified: a build with a too-short `SESSION_SECRET` and an out-of-range number failed with an `EnvInvalidVariables` error that named each constraint.
- At runtime, a missing secret yields a 500 for requests that use it (`SESSION_SECRET is missing`).

### Never ship secrets to the browser

- Anything prefixed `PUBLIC_` (or declared `client`) is public.
- Props passed to hydrated framework components are serialised into the HTML.
- `define:vars` writes values into the page.
- Source maps: do not publish server source maps publicly.

Search the build output for leaks before deploying:

```bash
grep -rn "sk_live_\|BEGIN PRIVATE KEY" dist/client || echo "no obvious secrets in client output"
```

### Operational hygiene

| Practice | Why |
|---|---|
| `.env` in `.gitignore`, `.env.example` committed | No credentials in git history |
| Separate secrets per environment | Preview deploys never touch production data |
| Rotate on a schedule and after any exposure | Limits the blast radius |
| Least-privilege database users and API tokens | A leaked token does less damage |
| Secret scanning in CI (gitleaks, GitHub secret scanning) | Catches mistakes early |
| Do not log request bodies, cookies or `Authorization` headers | Logs are widely readable |
| Run the server as a non-root user in containers | Limits compromise |

### Dependencies

Run `npm audit` and keep Astro and adapters updated: security fixes ship regularly (several of the options in this file, such as `allowedDomains`, exist because of reported issues). Lock dependency versions in the lockfile and review new packages before adding them.

### Server-side request forgery (SSRF)

Whenever the server fetches a URL influenced by users (image proxies, webhooks, link previews), restrict it: allow-list hosts, block private IP ranges, set timeouts. Astro's image optimiser only fetches remote hosts you list in `image.domains` or `remotePatterns`, and re-checks redirect destinations, which is the same principle.

### Common mistakes

- Committing `.env`.
- Reusing production keys in preview.
- Logging the full `Request` or headers object.
- Using a client-visible `PUBLIC_` variable for a secret key "temporarily".

---

## 15. Rate Limiting Basics

Rate limiting slows brute force logins, credential stuffing, scraping and expensive endpoints. Apply it at the edge when you can (CDN or WAF), and add app-level limits for sensitive routes.

### In-memory limiter (single Node process)

This was run against the real server (5 requests per minute per address on `/auth/*`):

```ts
const hits = new Map<string, number[]>();

const rateLimit = defineMiddleware((context, next) => {
  if (context.isPrerendered || !context.url.pathname.startsWith('/auth/')) return next();

  const key = context.clientAddress;
  const now = Date.now();
  const recent = (hits.get(key) ?? []).filter((t) => now - t < 60_000);
  recent.push(now);
  hits.set(key, recent);

  if (recent.length > 5) {
    return new Response('Too many requests', { status: 429, headers: { 'Retry-After': '60' } });
  }
  return next();
});
```

Result after two earlier login calls plus six rapid attempts with bad credentials:

```text
401 401 401 429 429 429
```

The first three of the six were still allowed (earlier requests already consumed two of the five slots), then 429s began. Notes:

- The map grows without bound: prune old keys periodically or use an LRU.
- It exists **per process**. With several instances or serverless functions each has its own counters, so the effective limit multiplies. Use Redis, Upstash or a platform KV with atomic increments for shared limits.
- Memory resets on restart.

### Choosing the key

| Key | Pros | Cons |
|---|---|---|
| `clientAddress` | Simple | Behind a proxy it is the proxy's address (verified: `X-Forwarded-For` sent directly did not change it); NAT shares one IP |
| Trusted forwarded header | Real client IP | Must be set/overwritten by your proxy, or clients can spoof it |
| User id or email | Precise for logged-in routes | Does not stop distributed attacks against many accounts |
| Combination (IP plus account) | Best for login | More state |

For login forms use both: limit per IP and per target account, with exponential back-off, and consider a CAPTCHA after repeated failures.

### Better algorithms

Fixed windows allow bursts at window edges; token bucket or sliding window smooths them. Libraries such as `@upstash/ratelimit` implement these on Redis and work in serverless and edge runtimes.

### Response conventions

Return `429 Too Many Requests` with a `Retry-After` header, a small body, and no hints about which rule matched. Log blocked attempts.

### Combine with other defences

- Account lockout with unlock by email (beware denial of service).
- Slow password hashing (cost increases the price of every guess).
- Generic error messages and constant-time paths for login.
- Monitoring for spikes and alerts.

### Common mistakes

- Rate limiting after authentication work instead of before it.
- Trusting `X-Forwarded-For` from clients.
- In-memory limiter on serverless, giving a false sense of security.

---

## 16. Security Checklist and Common Mistakes

### Before launch

1. HTTPS everywhere, HSTS set.
2. Session cookies `HttpOnly`, `Secure`, `SameSite=Lax` or `Strict`; session id regenerated at login; logout destroys the session.
3. Authentication in middleware, authorisation in every endpoint, action and resource lookup.
4. All authenticated pages are on-demand (`prerender = false`) and sent with `Cache-Control: private, no-store`.
5. `security.checkOrigin` left on; `security.allowedDomains` set for your hosts when behind a proxy.
6. JSON endpoints that change state protected by `SameSite` cookies plus restrictive CORS (and tokens where needed).
7. CSP enabled (and compatible with your third-party scripts), or an equivalent header.
8. No untrusted data in `set:html`; user URLs validated; rich text sanitised.
9. Secrets declared with `access: 'secret'`, `validateSecrets: true` in CI; no secrets in `PUBLIC_` variables or client props.
10. Rate limits on login, signup, password reset and expensive endpoints.
11. Body size limits set deliberately (`actionBodySizeLimit`, adapter `bodySizeLimit`).
12. Dependencies audited and updated; `astro dev` never exposed publicly.
13. Error pages do not leak stack traces; logs do not contain secrets.

### Quick diagnostics

| Symptom | Likely cause |
|---|---|
| Warning about `Astro.request.headers` on a static route | Middleware touches the request for prerendered pages; add an `isPrerendered` guard |
| All form posts return 403 in production only | Origin mismatch behind a proxy; configure `allowedDomains` and forward host headers |
| Logged-in users see other users' pages | Authenticated page cached publicly or prerendered |
| `locals.user` is undefined in a page | Middleware not exporting `onRequest`, wrong order in `sequence`, or the page is prerendered |
| Login works but `/_actions/...` is open | Path-prefix gate does not cover actions; check inside handlers |
| CSP blocks the router | `<ClientRouter />` is not supported with Astro's CSP |
| 500 mentioning a missing secret | Runtime environment lacks the variable (the built server does not read `.env`) |

### Common mistakes (summary)

| Mistake | Fix |
|---|---|
| Doing authorisation only in middleware | Re-check in handlers and resource loaders |
| Using `set:html` with user input | Escape by default or sanitise |
| `SameSite=None` without need | Use `Lax` or `Strict` |
| Storing JWTs in `localStorage` | `HttpOnly` cookie |
| Long-lived stateless tokens with no revocation | Short expiry or server sessions |
| Unlimited login attempts | Rate limit per IP and per account |
| Treating `Origin` checks as complete CSRF defence for JSON | Add SameSite, CORS discipline and tokens |

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Create middleware | `export const onRequest = defineMiddleware(async (context, next) => { ... })` in `src/middleware.ts` |
| Chain | `export const onRequest = sequence(logger, rateLimit, auth)` (down in order, back up in reverse) |
| Continue / decorate | `const res = await next(); res.headers.set('x', 'y'); return res;` |
| Short-circuit | `return new Response('Forbidden', { status: 403 })` |
| Redirect / rewrite | `context.redirect('/login', 302)` / `context.rewrite('/about')` or `next('/about')` |
| Skip build-time runs | `if (context.isPrerendered) return next();` |
| Type locals | `declare namespace App { interface Locals { user?: User } }` in `src/env.d.ts` |
| Read cookie / set cookie | `context.cookies.get('sid')?.value` / `cookies.set(name, value, { httpOnly: true, secure: true, sameSite: 'lax', path: '/' })` |
| Astro sessions | `await session.get(k)`, `session.set(k, v)`, `await session.regenerate()`, `session.destroy()` |
| Return 401 for APIs | `new Response(JSON.stringify({ error: 'unauthorized' }), { status: 401 })` |
| Origin check | `security.checkOrigin` (default true, form-like POSTs only) |
| Trust a proxy host | `security.allowedDomains: [{ hostname, protocol }]` |
| Limits | `security.actionBodySizeLimit`, `security.serverIslandBodySizeLimit` |
| CSP | `security.csp: true` or `{ directives: [...] }`; per request `Astro.csp.insertDirective(...)` |
| Safe HTML | `{value}` escapes; `set:html` does not (sanitise first) |
| Secret env var | `envField.string({ context: 'server', access: 'secret' })` + `validateSecrets: true` |
| Rate limit | Count hits per key in the window; return `429` with `Retry-After` |

| Code | Meaning |
|---|---|
| 401 | Not authenticated |
| 403 | Authenticated but forbidden (also CSRF origin rejection) |
| 404 | Unknown, or resource hidden on purpose |
| 429 | Rate limited |

---

## Practice Questions

**1. What does `sequence(a, b, c)` do, and in what order do requests and responses pass through the middleware?**

<details>
<summary>Answer</summary>

It composes middleware into one `onRequest`. The request runs `a`, then `b`, then `c`, then the route; the response returns through `c`, `b`, `a` in reverse (each one resumes after its `await next()`). Put decorators such as request id and security headers first so they wrap early returns from later middleware (verified: a rate-limited 429 still carried the headers), and put rate limiting before authentication to avoid doing expensive verification for abusive clients.
</details>

**2. Why did a middleware that reads cookies produce a warning at build time, and how do you fix it?**

<details>
<summary>Answer</summary>

Middleware also runs when Astro prerenders static pages, but there is no real request then, so `Astro.request.headers` and cookies are unavailable and Astro warns (`Astro.request.headers was used when rendering the route ... not available on prerendered pages`). Guard the request-dependent part with `if (context.isPrerendered) return next();`. After adding the guard the warning disappeared.
</details>

**3. How do you type `Astro.locals` and who should write to it?**

<details>
<summary>Answer</summary>

Declare the shape in `src/env.d.ts` with `declare namespace App { interface Locals { user?: {...}; requestId: string } }`. Middleware writes to `context.locals` (for example after verifying a cookie), and pages, endpoints and action handlers only read it. `locals` is per request, so it cannot carry state between requests (use sessions or a database for that).
</details>

**4. An authenticated page is protected by a middleware path prefix but marked `prerender = true`. What is wrong?**

<details>
<summary>Answer</summary>

A prerendered page is built once into a static file and served to everyone by the file server, so the per-request middleware gate never runs in production (middleware only runs at build time for it). Authenticated pages must be on demand (`export const prerender = false`), and should also send `Cache-Control: private, no-store` so CDNs do not cache a user's page. Also authorise inside the page, endpoint or action, not only by URL prefix.
</details>

**5. Compare server sessions and signed-cookie tokens, and name two protections the hand-built signed cookie provided in the scratch run.**

<details>
<summary>Answer</summary>

A server session stores data server-side and puts only a random id in an `HttpOnly` cookie; it can be revoked immediately and holds arbitrary data, but needs a shared store (Redis, KV, DB) when running several instances. A signed token (HMAC over a JSON payload with an `exp`) is stateless and simple but cannot be revoked before expiry and exposes its payload to the client. In the scratch run, a cookie with the last signature character altered was rejected (302 to `/login`) and a forged payload claiming `role: admin` with the old signature was also rejected, because the HMAC no longer matched; expired tokens fail the `exp` check. Use `regenerate()` or a fresh token at login and short lifetimes.
</details>

**6. What exactly does `security.checkOrigin` check, and why do JSON actions still need other protections?**

<details>
<summary>Answer</summary>

For on-demand routes it rejects unsafe methods with form-like content types (urlencoded, multipart, text/plain) or none when `Sec-Fetch-Site` is anything other than `same-origin` or `none`, or, lacking that, when `Origin` differs from the request origin; with neither header the request passes. It does not check `application/json` requests (the scratch server answered 200 to a JSON action call with `Origin: http://evil.com`), because browsers need a CORS preflight for them. So protect JSON endpoints with `SameSite` cookies, no permissive CORS, and tokens or custom headers for sensitive operations.
</details>

**7. After deploying behind nginx, every form POST returns 403 `Cross-site POST form submissions are forbidden`. What is the cause and fix?**

<details>
<summary>Answer</summary>

Astro compares the browser's `Origin` with the origin it computes for the request, and by default it does not trust `Host` or `X-Forwarded-Host`; in the scratch server it reported `http://localhost:4402` even for requests to `127.0.0.1`, so a matching public origin was rejected. Fix by configuring `security.allowedDomains` with the public hostnames and protocol, and make the proxy forward `Host`/`X-Forwarded-Host` and `X-Forwarded-Proto`. Do not set `checkOrigin: false`, and avoid `allowedDomains: [{}]` unless a trusted proxy overwrites the header.
</details>

**8. What does Astro's CSP support produce for static pages versus on-demand pages, and what are its main limitations in this version?**

<details>
<summary>Answer</summary>

With `security.csp` enabled Astro hashes the scripts and styles it emits and builds `script-src`/`style-src` plus your `directives`. Static pages get a `<meta http-equiv="content-security-policy">` tag; on-demand pages get a real `Content-Security-Policy` header (verified), and `Astro.csp.insertDirective()`/`insertScriptResource()` add per-request entries. Limitations: external scripts and styles need your own hashes or origins, `<ClientRouter />` view transitions are unsupported, Shiki's inline styles do not work, adding `'unsafe-inline'` makes Astro omit hashes for that directive, and it does not apply in dev mode.
</details>

**9. What is the difference between `{value}` and `set:html={value}`, and what else can still lead to XSS even when text is escaped?**

<details>
<summary>Answer</summary>

`{value}` HTML-escapes the string (the test rendered `&lt;script&gt;alert(1)&lt;/script&gt;`), while `set:html` inserts raw HTML (the same input became a live `<script>` element), so it must only receive trusted or server-sanitised markup. Escaping does not prevent dangerous URLs: `<a href={q}>` rendered `href="javascript:alert(1)"` unchanged, so validate schemes. Other sources include `innerHTML` in client scripts, framework escape hatches (`dangerouslySetInnerHTML`, `v-html`, `{@html}`), JSON blobs that can contain `</script>`, raw HTML in untrusted Markdown, and user-uploaded SVG or HTML served from your origin. A strict CSP, `HttpOnly` cookies and `nosniff` limit the damage.
</details>

**10. How would you rate limit a login endpoint and what are the limits of an in-memory approach?**

<details>
<summary>Answer</summary>

Add middleware (before authentication) that counts attempts per key within a window and returns `429 Too Many Requests` with `Retry-After` when the limit is exceeded; the scratch version allowed five requests per minute per `clientAddress` for `/auth/*` and produced `401 401 401 429 429 429`. Key by IP and by target account, combine with slow password hashing and generic error messages. An in-memory `Map` is per process, is lost on restart, grows unboundedly unless pruned, and is ineffective on serverless or multi-instance deployments (use Redis or a platform KV with atomic increments, or limit at the CDN). Behind a proxy `clientAddress` is the proxy address unless you read a trusted forwarded header (a client-supplied `X-Forwarded-For` did not change it in the Node adapter).
</details>
