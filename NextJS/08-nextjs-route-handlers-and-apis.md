# Next.js Route Handlers and APIs

### Concepts explained step by step, from the basics to advanced

---

> Target: Next.js 15 App Router, React 19, TypeScript. Route Handlers are the App Router replacement for Pages Router API routes (`pages/api`).

## Table of Contents

1. [What Route Handlers Are](#1-what-route-handlers-are)
2. [Creating route.ts](#2-creating-routets)
3. [Supported HTTP Methods](#3-supported-http-methods)
4. [Request, Response and NextRequest](#4-request-response-and-nextrequest)
5. [NextResponse Helpers](#5-nextresponse-helpers)
6. [Dynamic Route Params](#6-dynamic-route-params)
7. [Query Strings](#7-query-strings)
8. [Reading Request Bodies](#8-reading-request-bodies)
9. [Cookies and Headers](#9-cookies-and-headers)
10. [Validation and Error Handling](#10-validation-and-error-handling)
11. [Streaming Responses](#11-streaming-responses)
12. [CORS](#12-cors)
13. [Caching of GET Handlers](#13-caching-of-get-handlers)
14. [Webhooks](#14-webhooks)
15. [Authentication in Route Handlers](#15-authentication-in-route-handlers)
16. [Redirects, Files and Non-JSON Responses](#16-redirects-files-and-non-json-responses)
17. [Runtime, Limits and Config](#17-runtime-limits-and-config)
18. [Route Handlers vs Server Actions vs Server Components](#18-route-handlers-vs-server-actions-vs-server-components)
19. [Testing and Organizing Handlers](#19-testing-and-organizing-handlers)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. What Route Handlers Are

A **Route Handler** is a function in a `route.ts` file that handles an HTTP request using the Web standard `Request` and `Response` APIs. Use them when you need an HTTP endpoint: a JSON API for a mobile app, a webhook receiver, a file download, a feed (RSS), an OAuth callback, or a streaming endpoint.

They live in the `app` directory and are **not** part of the React tree; they only return responses.

## 2. Creating route.ts

```ts
// app/api/hello/route.ts   -> GET /api/hello
export async function GET() {
  return Response.json({ message: "Hello from Next.js" });
}
```

Rules:

- The file must be named `route.ts` (or `route.js`).
- It lives in a route segment folder. URL = folder path (`app/api/hello/route.ts` is `/api/hello`).
- A folder **cannot** have both `route.ts` and `page.tsx` at the same level, because both would claim the same URL. Put API handlers in a separate segment (commonly `app/api/...`, but the name `api` is only a convention).
- Route Handlers are not affected by layouts or templates.

Try it:

```bash
curl http://localhost:3000/api/hello
# {"message":"Hello from Next.js"}
```

## 3. Supported HTTP Methods

Export an async function named after the method:

```ts
// app/api/todos/route.ts
type Todo = { id: number; title: string; done: boolean };
let todos: Todo[] = [{ id: 1, title: "Learn Route Handlers", done: false }];

export async function GET() {
  return Response.json(todos);
}

export async function POST(request: Request) {
  const body = (await request.json()) as { title?: string };
  if (!body.title) {
    return Response.json({ error: "title is required" }, { status: 400 });
  }
  const todo: Todo = { id: Date.now(), title: body.title, done: false };
  todos.push(todo);
  return Response.json(todo, { status: 201 });
}
```

Supported: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`.

- If `OPTIONS` is not defined, Next.js implements it automatically, setting the `Allow` header from your exports.
- Unsupported methods return `405 Method Not Allowed`.
- `HEAD` is auto-implemented from `GET` if not defined.

In-memory arrays as shown reset on every server restart (and are not shared between serverless instances); use a real database for anything beyond a demo.

## 4. Request, Response and NextRequest

Handlers receive a standard `Request` (Fetch API). Next.js provides `NextRequest`, an extension with convenience helpers.

```ts
import { NextRequest, NextResponse } from "next/server";

export async function GET(request: NextRequest) {
  const url = request.nextUrl;                    // URL with extras
  const pathname = url.pathname;
  const q = url.searchParams.get("q");
  const token = request.cookies.get("token")?.value;
  const ua = request.headers.get("user-agent");

  return NextResponse.json({ pathname, q, token: Boolean(token), ua });
}
```

| `NextRequest` member | Description |
|---|---|
| `request.nextUrl` | Extended `URL` (pathname, searchParams, basePath, locale helpers) |
| `request.cookies` | Read cookies: `get`, `getAll`, `has` (and `set`, `delete` mutate for the outgoing request) |
| `request.headers` | Standard `Headers` |
| `request.method` | HTTP method |
| `request.json()`, `.text()`, `.formData()`, `.arrayBuffer()`, `.blob()` | Body readers (one only; the body can be read once) |
| `request.signal` | `AbortSignal` that fires when the client disconnects |

In Next.js 15 the `geo` and `ip` properties were **removed** from `NextRequest`. Read them from headers, for example `x-forwarded-for`, or from your platform (Vercel exposes `geolocation()` and `ipAddress()` from `@vercel/functions`).

You can always just use the plain `Request` and `Response` if you do not need the extras.

## 5. NextResponse Helpers

```ts
import { NextResponse } from "next/server";

NextResponse.json({ ok: true });                                   // 200 JSON
NextResponse.json({ error: "Bad" }, { status: 400 });              // with status
NextResponse.json(data, { headers: { "Cache-Control": "no-store" } });
NextResponse.redirect(new URL("/login", request.url));             // 307
NextResponse.redirect(new URL("/new", request.url), 308);          // permanent
NextResponse.rewrite(new URL("/proxy", request.url));              // mostly used in middleware
NextResponse.next();                                               // middleware: continue
```

Setting cookies on a response:

```ts
const res = NextResponse.json({ ok: true });
res.cookies.set("session", "abc", { httpOnly: true, secure: true, sameSite: "lax", path: "/", maxAge: 3600 });
res.cookies.delete("old");
return res;
```

`Response.json()` (static method) is the web-standard equivalent of `NextResponse.json()` and works in Node 18+.

## 6. Dynamic Route Params

Use bracket folders: `app/api/users/[id]/route.ts`. In Next.js 15 the second argument is a context object whose `params` is a **Promise**.

```ts
// app/api/users/[id]/route.ts
import { NextRequest } from "next/server";

type Ctx = { params: Promise<{ id: string }> };

export async function GET(_req: NextRequest, { params }: Ctx) {
  const { id } = await params;
  const user = await getUser(id);
  if (!user) return Response.json({ error: "Not found" }, { status: 404 });
  return Response.json(user);
}

export async function PATCH(req: NextRequest, { params }: Ctx) {
  const { id } = await params;
  const patch = await req.json();
  const updated = await updateUser(id, patch);
  return Response.json(updated);
}

export async function DELETE(_req: NextRequest, { params }: Ctx) {
  const { id } = await params;
  await deleteUser(id);
  return new Response(null, { status: 204 });
}
```

Other segment types:

```text
app/api/files/[...path]/route.ts        catch-all   /api/files/a/b/c   params.path = ["a","b","c"]
app/api/files/[[...path]]/route.ts      optional catch-all (also matches /api/files)
```

Next.js 15 also generates a global type helper so you can write `RouteContext<"/api/users/[id]">` in recent 15.x versions after running `next typegen`; if it is not available in your version, type the context manually as shown.

## 7. Query Strings

```ts
// GET /api/search?q=next&page=2&tag=a&tag=b
import { NextRequest } from "next/server";

export async function GET(request: NextRequest) {
  const sp = request.nextUrl.searchParams;
  const q = sp.get("q") ?? "";
  const page = Number(sp.get("page") ?? "1");
  const tags = sp.getAll("tag");

  const results = await search({ q, page, tags });
  return Response.json({ q, page, tags, results });
}
```

Plain `Request` works too: `new URL(request.url).searchParams`.

Using `request.nextUrl.searchParams` (or any part of the request object) in a GET handler makes it **dynamic** (not statically evaluated at build).

## 8. Reading Request Bodies

```ts
export async function POST(request: Request) {
  const contentType = request.headers.get("content-type") ?? "";

  if (contentType.includes("application/json")) {
    const data = await request.json();
    return Response.json({ kind: "json", data });
  }

  if (contentType.includes("multipart/form-data") || contentType.includes("application/x-www-form-urlencoded")) {
    const form = await request.formData();
    const name = form.get("name");
    const file = form.get("file");
    return Response.json({ kind: "form", name, hasFile: file instanceof File });
  }

  const text = await request.text();
  return Response.json({ kind: "text", text });
}
```

- The body stream can be consumed only once. Use `request.clone()` if you need to read it twice (for example, to verify a webhook signature on the raw text and then parse).
- Invalid JSON makes `request.json()` throw; catch it and return `400`.

```ts
let body: unknown;
try {
  body = await request.json();
} catch {
  return Response.json({ error: "Invalid JSON" }, { status: 400 });
}
```

## 9. Cookies and Headers

Two styles. Using `next/headers` (async in 15):

```ts
import { cookies, headers } from "next/headers";

export async function GET() {
  const cookieStore = await cookies();
  const headerList = await headers();

  const theme = cookieStore.get("theme")?.value ?? "light";
  const auth = headerList.get("authorization");

  cookieStore.set("visited", "1", { path: "/", httpOnly: true });
  return Response.json({ theme, hasAuth: Boolean(auth) });
}
```

Or from `NextRequest` / `NextResponse` directly (see section 5). Setting a header on the response:

```ts
return new Response("ok", {
  status: 200,
  headers: {
    "Content-Type": "text/plain; charset=utf-8",
    "X-Request-Id": crypto.randomUUID(),
    "Set-Cookie": "a=b; Path=/; HttpOnly",
  },
});
```

Using `cookies()` or `headers()` makes the handler dynamic.

## 10. Validation and Error Handling

Never trust request data. Validate with Zod and return structured errors.

```ts
// app/api/posts/route.ts
import { NextRequest, NextResponse } from "next/server";
import { z } from "zod";

const CreatePost = z.object({
  title: z.string().min(3).max(100),
  body: z.string().min(1),
});

export async function POST(request: NextRequest) {
  let json: unknown;
  try {
    json = await request.json();
  } catch {
    return NextResponse.json({ error: "Invalid JSON" }, { status: 400 });
  }

  const parsed = CreatePost.safeParse(json);
  if (!parsed.success) {
    return NextResponse.json(
      { error: "Validation failed", details: parsed.error.flatten().fieldErrors },
      { status: 422 }
    );
  }

  try {
    const post = await createPost(parsed.data);
    return NextResponse.json(post, { status: 201, headers: { Location: `/api/posts/${post.id}` } });
  } catch (err) {
    console.error("createPost failed", err);
    return NextResponse.json({ error: "Internal Server Error" }, { status: 500 });
  }
}
```

Status code reminders:

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Malformed request |
| 401 | Not authenticated |
| 403 | Authenticated but not allowed |
| 404 | Not found |
| 405 | Method not allowed |
| 409 | Conflict |
| 422 | Validation failed |
| 429 | Too many requests |
| 500 | Server error |

A reusable wrapper reduces repetition:

```ts
// lib/api.ts
import { NextResponse } from "next/server";

export class ApiError extends Error {
  constructor(public status: number, message: string) { super(message); }
}

export function handle<A extends unknown[]>(fn: (...args: A) => Promise<Response>) {
  return async (...args: A) => {
    try {
      return await fn(...args);
    } catch (e) {
      if (e instanceof ApiError) return NextResponse.json({ error: e.message }, { status: e.status });
      console.error(e);
      return NextResponse.json({ error: "Internal Server Error" }, { status: 500 });
    }
  };
}
```

```ts
export const GET = handle(async () => {
  const data = await load();
  if (!data) throw new ApiError(404, "Not found");
  return Response.json(data);
});
```

## 11. Streaming Responses

A `Response` can take a `ReadableStream` body, so data is sent as it is produced.

### Plain streaming

```ts
// app/api/stream/route.ts
export const dynamic = "force-dynamic";

export async function GET() {
  const encoder = new TextEncoder();

  const stream = new ReadableStream({
    async start(controller) {
      for (let i = 1; i <= 5; i++) {
        controller.enqueue(encoder.encode(`chunk ${i}\n`));
        await new Promise((r) => setTimeout(r, 500));
      }
      controller.close();
    },
  });

  return new Response(stream, { headers: { "Content-Type": "text/plain; charset=utf-8" } });
}
```

Test with `curl -N http://localhost:3000/api/stream`.

### Server-Sent Events (SSE)

```ts
// app/api/events/route.ts
export const dynamic = "force-dynamic";

export async function GET(request: Request) {
  const encoder = new TextEncoder();
  let timer: ReturnType<typeof setInterval>;

  const stream = new ReadableStream({
    start(controller) {
      let n = 0;
      timer = setInterval(() => {
        controller.enqueue(encoder.encode(`data: ${JSON.stringify({ n: ++n, t: Date.now() })}\n\n`));
      }, 1000);

      request.signal.addEventListener("abort", () => {
        clearInterval(timer);
        controller.close();
      });
    },
    cancel() {
      clearInterval(timer);
    },
  });

  return new Response(stream, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache, no-transform",
      Connection: "keep-alive",
    },
  });
}
```

Client:

```tsx
"use client";
import { useEffect, useState } from "react";

export function Ticker() {
  const [n, setN] = useState(0);
  useEffect(() => {
    const es = new EventSource("/api/events");
    es.onmessage = (e) => setN(JSON.parse(e.data).n);
    return () => es.close();
  }, []);
  return <p>Tick {n}</p>;
}
```

### Streaming AI-style responses

Pipe an upstream stream straight through:

```ts
export async function POST(request: Request) {
  const { prompt } = await request.json();
  const upstream = await fetch("https://api.example.com/v1/stream", {
    method: "POST",
    headers: { "Content-Type": "application/json", Authorization: `Bearer ${process.env.API_KEY}` },
    body: JSON.stringify({ prompt }),
  });
  return new Response(upstream.body, {
    headers: { "Content-Type": upstream.headers.get("Content-Type") ?? "text/event-stream" },
  });
}
```

Notes:

- Deployment platforms and proxies may buffer. On nginx add `X-Accel-Buffering: no`. Serverless functions have time limits (`export const maxDuration = 60`).
- Handle `request.signal` aborts to stop work when the client leaves.
- Compression (`compress: true` by default in Next.js self-hosting) can buffer small chunks; set `Cache-Control: no-transform` for SSE, or disable compression if chunks do not arrive promptly.

## 12. CORS

By default, browsers block cross-origin calls to your API. Same-origin requests from your own Next.js pages need nothing. If other origins call your handler, send CORS headers and handle `OPTIONS` (the preflight request).

```ts
// app/api/public/route.ts
const ALLOWED_ORIGINS = new Set(["https://app.example.com", "https://admin.example.com"]);

function corsHeaders(origin: string | null): HeadersInit {
  const allowed = origin && ALLOWED_ORIGINS.has(origin) ? origin : "";
  return {
    "Access-Control-Allow-Origin": allowed,
    "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
    "Access-Control-Allow-Headers": "Content-Type, Authorization",
    "Access-Control-Max-Age": "86400",
    Vary: "Origin",
  };
}

export async function OPTIONS(request: Request) {
  return new Response(null, { status: 204, headers: corsHeaders(request.headers.get("origin")) });
}

export async function GET(request: Request) {
  return Response.json({ hello: "world" }, { headers: corsHeaders(request.headers.get("origin")) });
}
```

Remember:

- `Access-Control-Allow-Origin: *` cannot be combined with credentials (cookies). For credentialed requests use an explicit origin and `Access-Control-Allow-Credentials: true`.
- Always add `Vary: Origin` when you echo the origin so caches do not mix variants.
- Alternatively set headers for a path pattern in `next.config.ts`:

```ts
const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: "/api/public/:path*",
        headers: [
          { key: "Access-Control-Allow-Origin", value: "https://app.example.com" },
          { key: "Access-Control-Allow-Methods", value: "GET,POST,OPTIONS" },
          { key: "Access-Control-Allow-Headers", value: "Content-Type, Authorization" },
        ],
      },
    ];
  },
};
```

- Or apply CORS centrally in middleware (note 09).
- CORS is a browser protection, not authentication. Server-to-server calls ignore it.

## 13. Caching of GET Handlers

**Next.js 15 change**: `GET` Route Handlers are **not cached by default** (in Next.js 14 they were). A GET handler is evaluated per request unless you opt in.

Opt in to static caching:

```ts
// app/api/config/route.ts
export const dynamic = "force-static";   // evaluated at build time and cached

export async function GET() {
  const data = await fetch("https://api.example.com/config").then((r) => r.json());
  return Response.json(data);
}
```

With time-based revalidation:

```ts
export const revalidate = 60;    // seconds; implies static with ISR for GET
```

Behaviours:

- Cached only for `GET` and only when the handler does not use the `Request` object, `cookies()`, `headers()`, or other dynamic APIs.
- Other methods (`POST`, `PUT`, ...) are never cached.
- `fetch` calls inside the handler follow the Data Cache rules separately (`cache`, `next.revalidate`, `next.tags` options; see note 05).
- Revalidate with `revalidatePath("/api/config")` or `revalidateTag`.
- Set HTTP caching headers for browsers and CDNs yourself:

```ts
return Response.json(data, {
  headers: { "Cache-Control": "public, s-maxage=60, stale-while-revalidate=300" },
});
```

Check with `next build`: static handlers appear with the `○` symbol, dynamic with `ƒ`.

Handlers are **not memoized** like fetch inside components, since request memoization is only for the React tree.

## 14. Webhooks

A webhook is an HTTP POST from another service (Stripe, GitHub, a CMS) telling you something happened. Requirements: fast response, signature verification, idempotency.

```ts
// app/api/webhooks/github/route.ts
import crypto from "node:crypto";
import { revalidateTag } from "next/cache";

export const runtime = "nodejs"; // node:crypto is available

export async function POST(request: Request) {
  const raw = await request.text();                    // raw body needed for the signature
  const signature = request.headers.get("x-hub-signature-256") ?? "";

  const expected =
    "sha256=" + crypto.createHmac("sha256", process.env.GITHUB_WEBHOOK_SECRET!).update(raw).digest("hex");

  const a = Buffer.from(signature);
  const b = Buffer.from(expected);
  if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) {
    return new Response("Invalid signature", { status: 401 });
  }

  const event = request.headers.get("x-github-event");
  const payload = JSON.parse(raw);

  if (event === "push") {
    revalidateTag("repo-data");
  }

  return new Response("ok", { status: 200 });          // acknowledge quickly
}
```

Best practices:

1. **Verify the signature** on the **raw** body (use `request.text()` before parsing). Use `timingSafeEqual`.
2. **Respond fast** (2xx), and do slow work with `after()` or a queue so the sender does not time out and retry.
3. **Be idempotent**: providers retry, so store event ids and ignore duplicates.
4. **Do not rely on ordering**.
5. Use a secret from environment variables; never commit it.
6. Exclude webhook paths from auth middleware.

Using `after()`:

```ts
import { after } from "next/server";

export async function POST(request: Request) {
  const event = await request.json();
  after(async () => { await processEvent(event); });   // runs after response is sent
  return new Response("ok");
}
```

Stripe note: use `await request.text()` for the body and `stripe.webhooks.constructEvent(raw, sig, secret)`.

## 15. Authentication in Route Handlers

Route Handlers are public by default. Check credentials inside each one.

```ts
// lib/auth.ts
import "server-only";
import { cookies, headers } from "next/headers";

export async function getUserFromRequest() {
  const auth = (await headers()).get("authorization");
  if (auth?.startsWith("Bearer ")) return verifyJwt(auth.slice(7));
  const token = (await cookies()).get("session")?.value;
  return token ? verifySession(token) : null;
}
```

```ts
// app/api/me/route.ts
import { getUserFromRequest } from "@/lib/auth";

export async function GET() {
  const user = await getUserFromRequest();
  if (!user) return Response.json({ error: "Unauthorized" }, { status: 401 });
  return Response.json({ id: user.id, name: user.name });
}
```

Tips:

- 401 means "who are you", 403 means "you may not do that".
- Return minimal data, never the full user row.
- Cookie-based sessions need CSRF consideration for state-changing methods; use `SameSite=Lax` or `Strict`, and check the `Origin` header on mutations. (Server Actions do this check for you; Route Handlers do not.)
- Rate limit login and expensive endpoints (note 09, section on rate limiting).
- Middleware can be a first layer but is not sufficient.

## 16. Redirects, Files and Non-JSON Responses

```ts
// Redirect
import { redirect } from "next/navigation";
export async function GET() { redirect("/new-location"); }       // 307

// Plain text
export async function GET() { return new Response("pong"); }

// XML (sitemap / RSS)
export async function GET() {
  const xml = `<?xml version="1.0"?><rss version="2.0"><channel><title>Feed</title></channel></rss>`;
  return new Response(xml, { headers: { "Content-Type": "application/xml" } });
}

// File download
import { readFile } from "node:fs/promises";
export async function GET() {
  const file = await readFile("private/report.pdf");
  return new Response(file, {
    headers: {
      "Content-Type": "application/pdf",
      "Content-Disposition": 'attachment; filename="report.pdf"',
    },
  });
}

// Image generated on the fly
import { ImageResponse } from "next/og";
export async function GET() {
  return new ImageResponse(<div style={{ fontSize: 64 }}>Hello</div>, { width: 1200, height: 630 });
}
```

(For `ImageResponse` JSX the file must be `route.tsx`.)

Special files `sitemap.ts`, `robots.ts`, `manifest.ts` and `opengraph-image.tsx` are built-in metadata route handlers, so prefer them over hand-written routes for those purposes.

## 17. Runtime, Limits and Config

Segment config exports for `route.ts`:

```ts
export const runtime = "nodejs";        // default; or "edge"
export const dynamic = "auto";          // "force-dynamic" | "force-static" | "error"
export const revalidate = false;        // seconds for static GET
export const maxDuration = 30;          // platform dependent
export const preferredRegion = "auto";
```

- **Node.js runtime** (default): full Node APIs (`fs`, `crypto`, database drivers).
- **Edge runtime**: Web APIs only, fast cold starts, limited libraries (no `fs`, many ORMs unsupported).
- Request body size is not limited for Route Handlers by Next.js itself, but your host may limit it (for example, a serverless platform's payload cap). For large uploads use presigned URLs.
- Route Handlers cannot render React Server Components output directly; if you need HTML, build a string or use a page.
- Be careful with module-level mutable state (like the in-memory array earlier): it is per instance and lost on redeploy.

## 18. Route Handlers vs Server Actions vs Server Components

| Need | Best tool |
|---|---|
| Read data to render a page | Server Component (fetch or DB directly) |
| Mutation from your own form or button | Server Action |
| Public JSON API for mobile or third parties | Route Handler |
| Webhook receiver | Route Handler |
| OAuth callback, file download, RSS, SSE or streaming | Route Handler |
| Cacheable GET endpoint for a CDN | Route Handler (with `force-static` or `revalidate`) |
| Client-side polling endpoint for SWR or TanStack Query | Route Handler |
| Progressive-enhanced form | Server Action |

Rules of thumb:

- Do not call your own Route Handler from a Server Component with `fetch("/api/...")`. It adds an extra network hop and needs an absolute URL. Call the shared function (DAL or service) directly.
- Share logic: write `lib/posts.ts` with `createPost`, and call it from both a Server Action and a Route Handler.
- Server Actions use POST and are tied to your Next.js client. Route Handlers are standard HTTP, usable by anything.

## 19. Testing and Organizing Handlers

Folder layout:

```text
app/
  api/
    posts/
      route.ts            GET list, POST create
      [id]/
        route.ts          GET one, PATCH, DELETE
    webhooks/
      stripe/route.ts
lib/
  posts.ts                shared service (used by route handlers and server actions)
  api.ts                  helpers (handle, ApiError)
```

Test quickly with curl:

```bash
curl -i http://localhost:3000/api/posts
curl -i -X POST http://localhost:3000/api/posts -H "Content-Type: application/json" -d '{"title":"Hi there","body":"x"}'
curl -i -X OPTIONS http://localhost:3000/api/public -H "Origin: https://app.example.com"
```

Unit test handlers by calling the exported function with a constructed `Request`:

```ts
import { GET } from "@/app/api/hello/route";

test("GET returns hello", async () => {
  const res = await GET();
  expect(res.status).toBe(200);
  expect(await res.json()).toEqual({ message: "Hello from Next.js" });
});
```

For handlers with params, pass `new Request("http://localhost/api/users/1")` and `{ params: Promise.resolve({ id: "1" }) }`.

## Quick Cheat Sheet

```ts
// app/api/items/[id]/route.ts
import { NextRequest, NextResponse } from "next/server";

export async function GET(req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const q = req.nextUrl.searchParams.get("q");
  return NextResponse.json({ id, q });
}

export async function POST(req: Request)   { const body = await req.json(); return Response.json(body, { status: 201 }); }
export async function DELETE()             { return new Response(null, { status: 204 }); }
export async function OPTIONS()            { return new Response(null, { status: 204, headers: { "Access-Control-Allow-Origin": "*" } }); }
```

```ts
export const dynamic = "force-static";   // opt in to caching a GET
export const revalidate = 60;
export const runtime = "nodejs";

const c = await cookies();  const h = await headers();       // async in 15
new Response(stream, { headers: { "Content-Type": "text/event-stream" } });
after(() => doLater());                                      // after the response is sent
```

Facts: Next 15 GET handlers are uncached by default; one `route.ts` per segment, cannot coexist with `page.tsx`; body is readable once; verify webhook signatures on the raw body; handlers are public, so authenticate in each; CORS needs OPTIONS.

## Practice Questions

**1. Why can a folder not contain both `page.tsx` and `route.ts`?**

<details>
<summary>Answer</summary>

Both would handle the same URL. A segment can serve either a UI page or an HTTP handler, so place API handlers in a separate segment such as `app/api/...`.
</details>

**2. How are dynamic route params accessed in a Next.js 15 Route Handler?**

<details>
<summary>Answer</summary>

Via the second argument: `{ params }: { params: Promise<{ id: string }> }` and `const { id } = await params;`. In 15 `params` is a Promise.
</details>

**3. What changed about GET Route Handler caching in Next.js 15?**

<details>
<summary>Answer</summary>

They are no longer cached by default. To opt in use `export const dynamic = "force-static"` or `export const revalidate = n`. Only GET without request-dependent APIs can be cached.
</details>

**4. How do you stream data from a Route Handler and detect that the client disconnected?**

<details>
<summary>Answer</summary>

Return `new Response(readableStream, { headers })` and listen to `request.signal.addEventListener("abort", ...)` to clean up timers and close the controller. For SSE use `Content-Type: text/event-stream` and `Cache-Control: no-cache, no-transform`.
</details>

**5. What is needed for a cross-origin browser call to succeed against your handler?**

<details>
<summary>Answer</summary>

CORS response headers (`Access-Control-Allow-Origin`, methods, headers) and an `OPTIONS` handler for the preflight. For credentials you need an explicit origin (not `*`) plus `Access-Control-Allow-Credentials: true`, and `Vary: Origin`.
</details>

**6. Outline a secure webhook handler.**

<details>
<summary>Answer</summary>

Read the raw body with `request.text()`, compute an HMAC with the shared secret, compare with the signature header using `timingSafeEqual`, reject mismatches with 401, respond quickly with 2xx (do slow work in `after()` or a queue), make processing idempotent via event ids, and exclude the path from auth middleware.
</details>

**7. Why should a Server Component not `fetch("/api/...")` its own Route Handler?**

<details>
<summary>Answer</summary>

It adds an unnecessary network hop, needs an absolute URL, and can complicate caching. Extract the logic into a shared function and call it directly from both places.
</details>

**8. When would you choose a Route Handler over a Server Action?**

<details>
<summary>Answer</summary>

For external consumers (mobile, third parties), webhooks, non-POST methods, streaming, file downloads, custom headers or CORS, or cacheable GET endpoints. Server Actions are for mutations from your own UI.
</details>

**9. What properties were removed from `NextRequest` in Next.js 15?**

<details>
<summary>Answer</summary>

`geo` and `ip`. Use headers such as `x-forwarded-for` or platform helpers (for example Vercel's `geolocation()` and `ipAddress()`).
</details>

**10. The body of a request was read with `request.json()` and then you need the raw text for a signature check. What is the issue and the fix?**

<details>
<summary>Answer</summary>

The body stream can be consumed only once, so the second read fails. Read the raw text first (`await request.text()`), verify, then `JSON.parse` it, or use `request.clone()` before reading.
</details>
