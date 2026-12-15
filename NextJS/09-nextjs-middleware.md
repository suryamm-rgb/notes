# Next.js Middleware

### Concepts explained step by step, from the basics to advanced

---

> Target: Next.js 15 App Router, React 19, TypeScript. Middleware runs code **before** a request is completed, so you can redirect, rewrite, modify headers or respond directly.

## Table of Contents

1. [What Middleware Is](#1-what-middleware-is)
2. [Creating middleware.ts](#2-creating-middlewarets)
3. [The matcher Config](#3-the-matcher-config)
4. [NextResponse: next, redirect, rewrite, json](#4-nextresponse-next-redirect-rewrite-json)
5. [Reading and Setting Headers and Cookies](#5-reading-and-setting-headers-and-cookies)
6. [Authentication Guards](#6-authentication-guards)
7. [Redirects vs Rewrites](#7-redirects-vs-rewrites)
8. [Geolocation, Locale and Internationalization](#8-geolocation-locale-and-internationalization)
9. [A/B Testing and Feature Flags](#9-ab-testing-and-feature-flags)
10. [Security Headers and CORS](#10-security-headers-and-cors)
11. [Rate Limiting](#11-rate-limiting)
12. [Edge Runtime Limits](#12-edge-runtime-limits)
13. [Node.js Runtime for Middleware in 15.x](#13-nodejs-runtime-for-middleware-in-15x)
14. [Composing Multiple Middlewares](#14-composing-multiple-middlewares)
15. [waitUntil, Background Work and Responding Directly](#15-waituntil-background-work-and-responding-directly)
16. [Order of Execution](#16-order-of-execution)
17. [Security Lessons: Middleware Is Not Your Only Guard](#17-security-lessons-middleware-is-not-your-only-guard)
18. [Debugging and Testing](#18-debugging-and-testing)
19. [Common Pitfalls](#19-common-pitfalls)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. What Middleware Is

Middleware is a function that runs **on the server before a request reaches a route** (a page, a Route Handler, a static asset if matched). It receives the incoming request and can:

- **Redirect** the browser to another URL.
- **Rewrite** the request to show different content while keeping the URL.
- **Modify** request or response headers and cookies.
- **Respond directly** (for example `401` JSON) without reaching a route.

Typical uses: authentication checks, locale detection, A/B tests, redirects for legacy URLs, bot blocking, security headers, simple rate limiting, feature flags.

What it is **not** for: heavy data fetching, database work, or rendering. It runs on **every matched request**, including prefetches, so it must be fast.

## 2. Creating middleware.ts

Create `middleware.ts` (or `.js`) at the **root of the project**, next to `app` (or inside `src/` if you use a `src` folder). There can be only **one** middleware file per project.

```ts
// middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  console.log("middleware:", request.method, request.nextUrl.pathname);
  return NextResponse.next(); // continue to the route
}

export const config = {
  matcher: "/dashboard/:path*",
};
```

- The function is named `middleware` (named export) or is the `default` export.
- It may be `async` if you need to `await`.
- It must return a `NextResponse` or `Response` (or `undefined`, which continues).

Heads up for future versions: Next.js 16 renames this convention to `proxy.ts` (function `proxy`). The concept is identical; the filename `middleware.ts` is the one in Next.js 15.

## 3. The matcher Config

By default middleware runs for **every route**, including `_next/static`, images and API routes. Use `config.matcher` to limit it.

```ts
export const config = {
  matcher: [
    "/dashboard/:path*",       // /dashboard and everything beneath it
    "/account",
    "/api/private/:path*",
  ],
};
```

### Path syntax

| Pattern | Matches |
|---|---|
| `/about` | `/about` only |
| `/blog/:slug` | `/blog/a` (one segment) |
| `/blog/:path*` | `/blog`, `/blog/a`, `/blog/a/b` (zero or more) |
| `/blog/:path+` | `/blog/a`, `/blog/a/b` (one or more) |
| `/blog/:path?` | `/blog`, `/blog/a` (zero or one) |
| `/(about\|contact)` | `/about` or `/contact` (regex group) |

### The usual "everything except static files" matcher

```ts
export const config = {
  matcher: [
    // skip Next.js internals and static files
    "/((?!api|_next/static|_next/image|favicon.ico|sitemap.xml|robots.txt).*)",
  ],
};
```

### Advanced matcher with conditions

```ts
export const config = {
  matcher: [
    {
      source: "/((?!api|_next/static|_next/image|favicon.ico).*)",
      missing: [
        { type: "header", key: "next-router-prefetch" },   // skip prefetches
        { type: "header", key: "purpose", value: "prefetch" },
      ],
    },
    {
      source: "/protected/:path*",
      has: [{ type: "cookie", key: "session" }],
    },
  ],
};
```

Matcher values must be **constants** (static analysis at build time). Matching happens on the path, not the full URL: query strings are not part of the matcher.

Alternatively filter inside the function:

```ts
export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  if (pathname.startsWith("/dashboard")) { /* ... */ }
  return NextResponse.next();
}
```

The matcher is preferred because non-matching requests skip the function invocation entirely.

## 4. NextResponse: next, redirect, rewrite, json

```ts
import { NextResponse, type NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const url = request.nextUrl.clone();

  // 1. Continue as normal
  // return NextResponse.next();

  // 2. Redirect (browser URL changes, status 307 by default)
  // url.pathname = "/login";
  // return NextResponse.redirect(url);

  // 3. Rewrite (browser URL stays, content from another path)
  // url.pathname = "/maintenance";
  // return NextResponse.rewrite(url);

  // 4. Respond directly
  // return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  // return new NextResponse("Blocked", { status: 403 });

  return NextResponse.next();
}
```

Tips:

- Clone `request.nextUrl` before changing it (`request.nextUrl.clone()`), then set `pathname` and `searchParams`.
- Redirect URLs must be absolute or built from `request.url`: `new URL("/login", request.url)`.
- A permanent redirect: `NextResponse.redirect(url, 308)`.
- For static, known redirects prefer `redirects()` in `next.config.ts`, which is cheaper than middleware.

## 5. Reading and Setting Headers and Cookies

### Request cookies and headers

```ts
export function middleware(request: NextRequest) {
  const token = request.cookies.get("session")?.value;
  const has = request.cookies.has("theme");
  const ua = request.headers.get("user-agent") ?? "";
  const ip = request.headers.get("x-forwarded-for")?.split(",")[0]?.trim();
  return NextResponse.next();
}
```

In Next.js 15 `request.ip` and `request.geo` no longer exist on `NextRequest`; use headers or platform helpers.

### Setting response cookies and headers

```ts
export function middleware(request: NextRequest) {
  const response = NextResponse.next();

  response.cookies.set("visited", "1", { path: "/", httpOnly: true, sameSite: "lax", maxAge: 60 * 60 });
  response.cookies.delete("old");
  response.headers.set("x-custom-header", "hello");

  return response;
}
```

### Passing data to the route: modifying request headers

Add headers to the **request** the route will see:

```ts
export function middleware(request: NextRequest) {
  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-user-id", "123");
  requestHeaders.set("x-pathname", request.nextUrl.pathname);

  return NextResponse.next({ request: { headers: requestHeaders } });
}
```

```tsx
// in a Server Component
import { headers } from "next/headers";
const h = await headers();
const pathname = h.get("x-pathname");
```

Important: always **overwrite** (never trust) any internal header you rely on, since a client could send its own `x-user-id`. Set it in middleware after deleting the incoming one, and never use such headers as the only proof of identity.

## 6. Authentication Guards

Middleware is a good first gate: redirect users without a session before any page work runs.

### Cookie-based session check (optimistic)

```ts
// middleware.ts
import { NextResponse, type NextRequest } from "next/server";

const PUBLIC_PATHS = ["/", "/login", "/signup"];
const AUTH_PAGES = ["/login", "/signup"];

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const session = request.cookies.get("session")?.value;

  const isPublic = PUBLIC_PATHS.includes(pathname);

  if (!session && !isPublic) {
    const loginUrl = new URL("/login", request.url);
    loginUrl.searchParams.set("callbackUrl", pathname);   // return after login
    return NextResponse.redirect(loginUrl);
  }

  if (session && AUTH_PAGES.includes(pathname)) {
    return NextResponse.redirect(new URL("/dashboard", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/((?!api|_next/static|_next/image|favicon.ico).*)"],
};
```

This only checks that a cookie **exists**. That is called an optimistic check. Verify the session for real where data is accessed (a DAL, Server Components, actions).

### Verifying a signed JWT in middleware

On the Edge runtime use a Web Crypto based library such as `jose` (not `jsonwebtoken`, which needs Node APIs).

```ts
import { jwtVerify } from "jose";
import { NextResponse, type NextRequest } from "next/server";

const secret = new TextEncoder().encode(process.env.JWT_SECRET);

export async function middleware(request: NextRequest) {
  const token = request.cookies.get("token")?.value;
  if (!token) return NextResponse.redirect(new URL("/login", request.url));

  try {
    const { payload } = await jwtVerify(token, secret);
    const res = NextResponse.next();
    res.headers.set("x-user-role", String(payload.role ?? "user"));
    return res;
  } catch {
    const res = NextResponse.redirect(new URL("/login", request.url));
    res.cookies.delete("token");
    return res;
  }
}

export const config = { matcher: ["/dashboard/:path*", "/admin/:path*"] };
```

### Role-based routing

```ts
if (pathname.startsWith("/admin") && payload.role !== "admin") {
  return NextResponse.rewrite(new URL("/403", request.url), { status: 403 });
}
```

### API requests: return 401 instead of redirecting

```ts
if (pathname.startsWith("/api/") && !session) {
  return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
}
```

### Libraries

Auth.js (NextAuth v5) and Clerk provide ready-made middleware helpers (for example `export { auth as middleware } from "@/auth"`). They face the same Edge limits, which is why session strategies are often JWT-based in middleware.

## 7. Redirects vs Rewrites

| | Redirect | Rewrite |
|---|---|---|
| Browser URL | Changes | Stays the same |
| Status | 307/308 (a round trip) | 200 (content swapped on the server) |
| Use for | Login gates, moved pages | Localization, A/B variants, proxying, multi-tenancy |
| API | `NextResponse.redirect(url)` | `NextResponse.rewrite(url)` |

Rewrite to an external origin works as a reverse proxy:

```ts
return NextResponse.rewrite(new URL(`https://api.example.com${pathname}`));
```

Multi-tenant subdomains:

```ts
export function middleware(request: NextRequest) {
  const host = request.headers.get("host") ?? "";
  const subdomain = host.split(".")[0];

  if (host.endsWith(".myapp.com") && subdomain !== "www") {
    const url = request.nextUrl.clone();
    url.pathname = `/tenants/${subdomain}${url.pathname}`;
    return NextResponse.rewrite(url);
  }
  return NextResponse.next();
}
```

## 8. Geolocation, Locale and Internationalization

### Country-based decisions

In Next.js 15 `request.geo` is gone. Hosting platforms provide geo via headers; on Vercel the header is `x-vercel-ip-country` (and `x-vercel-ip-city`, `x-vercel-ip-country-region`), or use `geolocation(request)` from `@vercel/functions`. Cloudflare sends `cf-ipcountry`.

```ts
export function middleware(request: NextRequest) {
  const country = request.headers.get("x-vercel-ip-country") ?? "US";

  if (country === "DE" && !request.nextUrl.pathname.startsWith("/de")) {
    const url = request.nextUrl.clone();
    url.pathname = `/de${url.pathname}`;
    return NextResponse.redirect(url);
  }
  return NextResponse.next();
}
```

In local development these headers are absent; supply defaults and test by sending the header manually:

```bash
curl -I http://localhost:3000/ -H "x-vercel-ip-country: DE"
```

### Locale detection from Accept-Language

```ts
const locales = ["en", "fr", "de"] as const;
const defaultLocale = "en";

function getLocale(request: NextRequest): string {
  const header = request.headers.get("accept-language") ?? "";
  const preferred = header.split(",").map((p) => p.split(";")[0].trim().slice(0, 2));
  return preferred.find((l) => (locales as readonly string[]).includes(l)) ?? defaultLocale;
}

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const hasLocale = locales.some((l) => pathname === `/${l}` || pathname.startsWith(`/${l}/`));
  if (hasLocale) return NextResponse.next();

  const locale = request.cookies.get("NEXT_LOCALE")?.value ?? getLocale(request);
  const url = request.nextUrl.clone();
  url.pathname = `/${locale}${pathname}`;
  return NextResponse.redirect(url);
}

export const config = { matcher: ["/((?!api|_next|.*\\..*).*)"] };
```

Pair it with an `app/[lang]/...` folder structure. For production use `next-intl` or similar, which ship middleware that handles this.

## 9. A/B Testing and Feature Flags

Assign each visitor to a bucket once (cookie), then rewrite to the variant. The URL stays the same, and the CDN can cache each variant separately.

```ts
// middleware.ts
import { NextResponse, type NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  if (request.nextUrl.pathname !== "/pricing") return NextResponse.next();

  let bucket = request.cookies.get("ab-pricing")?.value as "a" | "b" | undefined;
  const isNew = !bucket;
  if (!bucket) bucket = Math.random() < 0.5 ? "a" : "b";

  const url = request.nextUrl.clone();
  url.pathname = `/pricing/${bucket}`;          // app/pricing/a/page.tsx, app/pricing/b/page.tsx
  const response = NextResponse.rewrite(url);

  if (isNew) {
    response.cookies.set("ab-pricing", bucket, { path: "/", maxAge: 60 * 60 * 24 * 30 });
  }
  return response;
}

export const config = { matcher: ["/pricing"] };
```

Notes:

- Keep the assignment sticky with a cookie so a user sees the same variant.
- Variants are separate pages, so each can be statically generated. This avoids layout shift compared with client-side experiments.
- Feature flags: read a flag provider (edge-compatible SDKs, or an Edge Config store) and rewrite or set a header. Do not call slow APIs here.
- Make sure analytics record the bucket.

## 10. Security Headers and CORS

### Content Security Policy with a nonce

```ts
export function middleware(request: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString("base64");
  const csp = [
    "default-src 'self'",
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'`,
    `style-src 'self' 'nonce-${nonce}'`,
    "img-src 'self' blob: data:",
    "frame-ancestors 'none'",
  ].join("; ");

  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-nonce", nonce);
  requestHeaders.set("Content-Security-Policy", csp);

  const response = NextResponse.next({ request: { headers: requestHeaders } });
  response.headers.set("Content-Security-Policy", csp);
  return response;
}
```

Next.js reads the nonce from the request CSP header and applies it to its own scripts. Pages using nonces must be **dynamically rendered** (a nonce per request cannot be baked into static HTML).

For static headers that do not change per request, `headers()` in `next.config.ts` is simpler.

### CORS in middleware

```ts
const allowed = ["https://app.example.com"];

export function middleware(request: NextRequest) {
  const origin = request.headers.get("origin") ?? "";
  const isAllowed = allowed.includes(origin);

  if (request.method === "OPTIONS") {
    return new NextResponse(null, {
      status: 204,
      headers: {
        ...(isAllowed && { "Access-Control-Allow-Origin": origin }),
        "Access-Control-Allow-Methods": "GET,POST,PUT,DELETE,OPTIONS",
        "Access-Control-Allow-Headers": "Content-Type, Authorization",
        Vary: "Origin",
      },
    });
  }

  const res = NextResponse.next();
  if (isAllowed) res.headers.set("Access-Control-Allow-Origin", origin);
  res.headers.set("Vary", "Origin");
  return res;
}

export const config = { matcher: "/api/:path*" };
```

## 11. Rate Limiting

Because middleware runs before everything, it is a natural place for basic rate limits. The Edge runtime has **no shared memory between instances**, so a plain in-memory counter is only a rough, per-instance guard. For reliable limits use an external store with an HTTP client (Upstash Redis, Vercel KV).

### Quick per-instance limiter (development or small apps)

```ts
const hits = new Map<string, { count: number; reset: number }>();
const LIMIT = 30;
const WINDOW_MS = 60_000;

export function middleware(request: NextRequest) {
  if (!request.nextUrl.pathname.startsWith("/api/")) return NextResponse.next();

  const ip = request.headers.get("x-forwarded-for")?.split(",")[0]?.trim() ?? "unknown";
  const now = Date.now();
  const entry = hits.get(ip);

  if (!entry || entry.reset < now) {
    hits.set(ip, { count: 1, reset: now + WINDOW_MS });
    return NextResponse.next();
  }

  entry.count++;
  if (entry.count > LIMIT) {
    return NextResponse.json(
      { error: "Too many requests" },
      { status: 429, headers: { "Retry-After": String(Math.ceil((entry.reset - now) / 1000)) } }
    );
  }
  return NextResponse.next();
}
```

Caveats: the map is lost on restart and is not shared across instances; it can grow without bound unless you purge old keys.

### Production: Upstash Ratelimit

```ts
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";
import { NextResponse, type NextRequest } from "next/server";

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, "10 s"),
});

export async function middleware(request: NextRequest) {
  const ip = request.headers.get("x-forwarded-for")?.split(",")[0]?.trim() ?? "anonymous";
  const { success, limit, remaining, reset } = await ratelimit.limit(ip);

  if (!success) {
    return NextResponse.json({ error: "Rate limit exceeded" }, {
      status: 429,
      headers: {
        "X-RateLimit-Limit": String(limit),
        "X-RateLimit-Remaining": String(remaining),
        "X-RateLimit-Reset": String(reset),
      },
    });
  }
  return NextResponse.next();
}

export const config = { matcher: "/api/:path*" };
```

Rate limit sensitive routes (login, password reset) more strictly than general APIs. IP-based limits can be bypassed by rotating IPs or hurt users behind shared NATs; combine with account-based limits where possible.

## 12. Edge Runtime Limits

By default (Next.js 15) middleware runs on the **Edge runtime**, a lightweight V8 environment, on the CDN edge close to users. This gives very low latency but restricts what you can use.

Not available on Edge:

- Node.js built-ins: `fs`, `path` (partial), `net`, `child_process`, `crypto` module (use Web Crypto `crypto.subtle`, and `crypto.randomUUID()`), `Buffer` is available in Next's Edge, but many Node-only libraries still fail.
- Most database drivers and ORMs that need TCP connections (use HTTP-based drivers like Neon serverless, PlanetScale HTTP, Upstash, Turso).
- `eval` and `new Function` (dynamic code evaluation is disallowed).
- Long CPU time; there is a **bundle size limit** (1 MB to 4 MB depending on platform plan) and short execution limits.
- Native add-ons and big libraries (for example `jsonwebtoken`, `bcrypt`).

Available:

- Web standard APIs: `fetch`, `Request`, `Response`, `Headers`, `URL`, `URLPattern`, `TextEncoder`, `crypto.subtle`, `crypto.randomUUID`, `AbortController`, `ReadableStream`.
- `NextRequest` and `NextResponse` helpers.
- Environment variables via `process.env` (inlined at build for public ones, available at runtime in most hosts).

Practical rules:

1. Keep middleware small and fast; avoid importing large modules (they bloat every edge function).
2. No blocking database calls; at most one fast HTTP call to a key-value store.
3. Use `jose` for JWT, Web Crypto for hashing.
4. Do **not** do full session verification against a database in middleware; check cheap signals here and do real checks in the DAL.

If a dependency fails at build with messages like "The edge runtime does not support Node.js 'xxx' module", either replace it or move the logic out of middleware (see next section for the Node runtime option).

## 13. Node.js Runtime for Middleware in 15.x

Support for running middleware in the **Node.js runtime** has been added during the Next.js 15 line:

- **15.2**: introduced as an experimental feature (`experimental.nodeMiddleware: true`) and was only usable on canary releases; you opted in with `export const config = { runtime: "nodejs" }` in `middleware.ts`.
- **15.5**: Node.js middleware became **stable**. You set `runtime: "nodejs"` in the config and no experimental flag is needed (check your exact version's release notes, since this is version dependent).

```ts
// middleware.ts (Next.js 15.5+)
import { NextResponse, type NextRequest } from "next/server";
import { db } from "@/lib/db";              // Node-only ORM is now possible

export const config = {
  matcher: ["/dashboard/:path*"],
  runtime: "nodejs",
};

export async function middleware(request: NextRequest) {
  const token = request.cookies.get("session")?.value;
  const session = token ? await db.session.findUnique({ where: { token } }) : null;
  if (!session) return NextResponse.redirect(new URL("/login", request.url));
  return NextResponse.next();
}
```

Trade-offs:

| | Edge (default) | Node.js |
|---|---|---|
| Cold start and latency | Very low, runs near the user | Higher, region-bound |
| Node APIs and drivers | No | Yes |
| Package support | Limited | Full |
| Deploy targets | Vercel Edge, Cloudflare etc. | Node server, serverless Node |

Because middleware runs on **every** matched request, a database call there adds latency to all of them; the ability to use Node does not mean you should hit the database per request. Keep it light.

Version caveat: in Next.js 15.x before the stable release, specifying `runtime: "nodejs"` in middleware causes a build error. Next.js 16 replaces `middleware.ts` with `proxy.ts`, which runs on Node.js by default.

## 14. Composing Multiple Middlewares

Only **one** `middleware.ts` file is allowed, so combine features by composition.

### Chain of functions

```ts
// lib/middlewares/types.ts
import type { NextRequest, NextResponse } from "next/server";
export type MiddlewareFn = (req: NextRequest) => Promise<NextResponse | undefined> | NextResponse | undefined;
```

```ts
// lib/middlewares/compose.ts
import { NextResponse, type NextRequest } from "next/server";
import type { MiddlewareFn } from "./types";

export function compose(...fns: MiddlewareFn[]) {
  return async (request: NextRequest) => {
    for (const fn of fns) {
      const result = await fn(request);
      // First middleware that returns a non-"next" response ends the chain
      if (result && !result.headers.has("x-middleware-next")) return result;
    }
    return NextResponse.next();
  };
}
```

```ts
// middleware.ts
import { compose } from "@/lib/middlewares/compose";
import { withAuth } from "@/lib/middlewares/withAuth";
import { withLocale } from "@/lib/middlewares/withLocale";
import { withSecurityHeaders } from "@/lib/middlewares/withSecurityHeaders";

export default compose(withSecurityHeaders, withLocale, withAuth);

export const config = { matcher: ["/((?!api|_next/static|_next/image|favicon.ico).*)"] };
```

The `x-middleware-next` header is an internal marker that `NextResponse.next()` sets. A simpler, more explicit approach avoids relying on it: have each function return `Response | null`, where `null` means "continue".

### Higher-order wrapper (accumulating headers)

```ts
type Handler = (req: NextRequest, res: NextResponse) => Promise<NextResponse> | NextResponse;

export async function middleware(request: NextRequest) {
  let response = NextResponse.next();
  for (const step of [addSecurityHeaders, addRequestId]) {
    response = await step(request, response);
    if (response.status >= 300 && response.status < 400) return response; // redirect: stop
  }
  return response;
}

const addRequestId: Handler = (_req, res) => {
  res.headers.set("x-request-id", crypto.randomUUID());
  return res;
};

const addSecurityHeaders: Handler = (_req, res) => {
  res.headers.set("X-Content-Type-Options", "nosniff");
  res.headers.set("X-Frame-Options", "DENY");
  res.headers.set("Referrer-Policy", "strict-origin-when-cross-origin");
  return res;
};
```

### Path-based branching

```ts
export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  if (pathname.startsWith("/api/"))   return handleApi(request);
  if (pathname.startsWith("/admin"))  return handleAdmin(request);
  return handleDefault(request);
}
```

### Using matchers wisely

Each additional feature widens what runs on every request. Use a combined matcher and branch inside, or split the logic so the cheap checks run first.

## 15. waitUntil, Background Work and Responding Directly

`NextFetchEvent` exposes `waitUntil` so you can run work (analytics, logging) after the response is sent without delaying it.

```ts
import { NextResponse, type NextRequest, type NextFetchEvent } from "next/server";

export function middleware(request: NextRequest, event: NextFetchEvent) {
  event.waitUntil(
    fetch("https://analytics.example.com/hit", {
      method: "POST",
      body: JSON.stringify({ path: request.nextUrl.pathname, ts: Date.now() }),
    })
  );
  return NextResponse.next();
}
```

Responding directly (blocking bots, maintenance mode):

```ts
export function middleware(request: NextRequest) {
  if (process.env.MAINTENANCE === "1" && !request.nextUrl.pathname.startsWith("/maintenance")) {
    return NextResponse.rewrite(new URL("/maintenance", request.url), { status: 503 });
  }

  const ua = request.headers.get("user-agent") ?? "";
  if (/badbot|scrapy/i.test(ua)) {
    return new NextResponse("Forbidden", { status: 403 });
  }
  return NextResponse.next();
}
```

Limitations when responding directly: you cannot render React components; return plain bodies or rewrite to a page that does.

## 16. Order of Execution

For an incoming request, Next.js processes in this order:

1. `headers` from `next.config.ts`
2. `redirects` from `next.config.ts`
3. **Middleware** (rewrites, redirects, and so on)
4. `beforeFiles` rewrites from `next.config.ts`
5. Filesystem routes (`public/`, `_next/static`, `pages/`, `app/`, and so on)
6. `afterFiles` rewrites
7. Dynamic routes (`/blog/[slug]`)
8. `fallback` rewrites

Practical consequences: config redirects run before middleware, so middleware never sees those URLs; middleware runs even for static assets if the matcher includes them; and a middleware rewrite changes what the later steps match.

## 17. Security Lessons: Middleware Is Not Your Only Guard

In March 2025, **CVE-2025-29927** showed that an attacker could skip middleware entirely by sending a crafted `x-middleware-subrequest` header to self-hosted apps, bypassing any authorization performed only in middleware. It was patched (15.2.3, 14.2.25 and others) and platforms like Vercel were not affected, but the lesson holds:

1. **Defense in depth**: check authorization again in Server Components, Server Actions, Route Handlers or a data access layer, close to where data is read or written.
2. Treat middleware as an **optimistic redirect** layer (UX and cheap filtering), not the single source of truth.
3. Keep Next.js up to date.
4. On self-hosted setups behind a proxy, strip untrusted internal headers such as `x-middleware-subrequest` at the edge.

```ts
// Secure pattern: middleware redirects; the DAL enforces
// lib/dal.ts
import "server-only";
import { cache } from "react";
import { redirect } from "next/navigation";

export const requireUser = cache(async () => {
  const session = await getSession();   // verify signature or DB
  if (!session) redirect("/login");
  return session;
});
```

```tsx
// app/dashboard/page.tsx
export default async function Dashboard() {
  const user = await requireUser();     // enforced regardless of middleware
  return <h1>Hello {user.name}</h1>;
}
```

Also remember Server Actions can be invoked by POSTing to any path (they are not tied to the matcher), so each action needs its own check (note 07).

## 18. Debugging and Testing

- `console.log` inside middleware prints in the dev server terminal (or the platform's edge logs in production).
- Check what runs with `curl -I`:

```bash
curl -I http://localhost:3000/dashboard                         # expect 307 to /login
curl -I http://localhost:3000/dashboard -H "Cookie: session=x"  # expect 200
curl -I http://localhost:3000/ -H "x-vercel-ip-country: DE"
```

- Response headers `x-middleware-rewrite`, `x-middleware-next` and `location` reveal what middleware decided.
- Unit test with helper utilities from `next/experimental/testing/server` (`unstable_doesMiddlewareMatch`, `isRewrite`, `getRewrittenUrl`, `isRedirect`, `getRedirectUrl`) or by building a `NextRequest` yourself:

```ts
import { NextRequest } from "next/server";
import { middleware } from "./middleware";

test("redirects anonymous users", async () => {
  const req = new NextRequest("http://localhost:3000/dashboard");
  const res = await middleware(req);
  expect(res?.status).toBe(307);
  expect(res?.headers.get("location")).toBe("http://localhost:3000/login?callbackUrl=%2Fdashboard");
});
```

## 19. Common Pitfalls

| Pitfall | Why | Fix |
|---|---|---|
| Infinite redirect loop | Redirecting `/login` to `/login` because it also fails the auth check | Exclude auth pages from the guard |
| Middleware runs on images, `_next` | No matcher | Add a matcher that excludes static assets |
| Importing Node-only libs | Edge runtime | Use Edge-compatible alternatives or the Node runtime (15.5+) |
| Slow requests across the site | DB or remote API calls in middleware | Keep to cheap checks; use caching or KV |
| Cookie-only check treated as security | Cookie existence is not proof | Verify in DAL, Server Components and actions |
| Mutating `request.nextUrl` directly | Side effects | `clone()` first |
| Trusting custom headers set by clients | Spoofable | Overwrite in middleware, never use as sole proof |
| Using middleware for static redirects | Extra overhead | Use `redirects()` in `next.config.ts` |
| Expecting a single file per folder | Only one `middleware.ts` exists | Compose functions |
| Header name typos in matcher `has` | Silent mismatch | Test with curl |

## Quick Cheat Sheet

```ts
// middleware.ts (project root or src/)
import { NextResponse, type NextRequest, type NextFetchEvent } from "next/server";

export function middleware(request: NextRequest, event: NextFetchEvent) {
  const url = request.nextUrl.clone();
  const token = request.cookies.get("session")?.value;

  if (!token) { url.pathname = "/login"; return NextResponse.redirect(url); }   // URL changes
  // url.pathname = "/variant-b"; return NextResponse.rewrite(url);             // URL same
  // return NextResponse.json({ error: "Forbidden" }, { status: 403 });         // respond directly

  const res = NextResponse.next();                                              // continue
  res.headers.set("x-hello", "1");
  res.cookies.set("seen", "1");
  event.waitUntil(logHit(request));                                             // background
  return res;
}

export const config = {
  matcher: ["/((?!api|_next/static|_next/image|favicon.ico).*)"],              // constants only
  // runtime: "nodejs",                                                          // 15.5+ stable
};
```

Facts: one file, runs before routes; default Edge runtime (Web APIs only); order is config headers, config redirects, middleware, rewrites, filesystem; `request.geo`/`request.ip` removed in 15; Node runtime is stable in 15.5 (experimental in 15.2); Next 16 renames to `proxy.ts`; never rely on middleware alone for auth.

## Practice Questions

**1. Where does `middleware.ts` live and how many can you have?**

<details>
<summary>Answer</summary>

At the project root (next to `app`, or inside `src/`). Only one middleware file per project; combine features by composing functions.
</details>

**2. What is the difference between `NextResponse.redirect` and `NextResponse.rewrite`?**

<details>
<summary>Answer</summary>

A redirect sends the browser to a new URL (307/308) and the address bar changes. A rewrite serves content from a different path while the URL in the browser stays the same.
</details>

**3. Write a matcher that excludes API routes, Next.js static assets and the favicon.**

<details>
<summary>Answer</summary>

`export const config = { matcher: ["/((?!api|_next/static|_next/image|favicon.ico).*)"] };`
</details>

**4. Why is a cookie-existence check in middleware not sufficient for security?**

<details>
<summary>Answer</summary>

The cookie can be forged or expired, and middleware can even be bypassed (CVE-2025-29927 on self-hosted apps). It is an optimistic check for UX; verify the session and authorization in the data access layer, Server Components, Server Actions and Route Handlers.
</details>

**5. Which runtime does middleware use by default in Next.js 15, and what does that restrict?**

<details>
<summary>Answer</summary>

The Edge runtime. You only get Web APIs (no `fs`, most Node built-ins, TCP database drivers, no `eval`), with bundle size and execution time limits. Use `jose` instead of `jsonwebtoken` and HTTP-based data stores.
</details>

**6. How can middleware run on Node.js in Next.js 15.x?**

<details>
<summary>Answer</summary>

It was experimental in 15.2 (`experimental.nodeMiddleware`, canary only) and became stable in 15.5 by setting `runtime: "nodejs"` in `config`. Verify against your version; Next.js 16 uses `proxy.ts` on Node by default.
</details>

**7. How do you pass information (such as the pathname) from middleware to Server Components?**

<details>
<summary>Answer</summary>

Create a new `Headers` from the request, set your header, and call `NextResponse.next({ request: { headers } })`. Read it in a component with `(await headers()).get("x-pathname")`. Always overwrite such headers in middleware because clients can spoof them.
</details>

**8. How would you implement sticky A/B testing?**

<details>
<summary>Answer</summary>

Read a bucket cookie; if absent, pick randomly and set the cookie on the response. Rewrite to the variant path (for example `/pricing/a` or `/pricing/b`) so the URL stays the same and each variant can be statically generated.
</details>

**9. Why is an in-memory Map insufficient for production rate limiting in middleware?**

<details>
<summary>Answer</summary>

Edge and serverless instances do not share memory and are recycled, so counters reset and differ per instance. Use an external store such as Upstash Redis with a sliding-window limiter, return 429 with `Retry-After`, and combine IP and account based limits.
</details>

**10. Give the order in which `next.config` headers, redirects, middleware and filesystem routes run.**

<details>
<summary>Answer</summary>

Config `headers`, then config `redirects`, then middleware, then `beforeFiles` rewrites, then filesystem routes (public, pages, app), then `afterFiles` rewrites, dynamic routes, and finally `fallback` rewrites.
</details>
