# Astro Testing

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What to Test in an Astro Project](#1-what-to-test-in-an-astro-project)
2. [Setting Up Vitest with getViteConfig](#2-setting-up-vitest-with-getviteconfig)
3. [Unit Testing Plain TypeScript Utilities](#3-unit-testing-plain-typescript-utilities)
4. [The Container API: Rendering Astro Components in Tests](#4-the-container-api-rendering-astro-components-in-tests)
5. [Container API Options: Props, Slots, Requests and Params](#5-container-api-options-props-slots-requests-and-params)
6. [Testing Framework Islands with the Container and Testing Library](#6-testing-framework-islands-with-the-container-and-testing-library)
7. [Testing API Endpoints](#7-testing-api-endpoints)
8. [Testing Astro Actions](#8-testing-astro-actions)
9. [Testing Middleware](#9-testing-middleware)
10. [Content Collections in Tests](#10-content-collections-in-tests)
11. [Mocking Network and Environment](#11-mocking-network-and-environment)
12. [End-to-End Tests with Playwright](#12-end-to-end-tests-with-playwright)
13. [Type Checking and Linting as Tests](#13-type-checking-and-linting-as-tests)
14. [Testing in CI](#14-testing-in-ci)
15. [Test Strategy, Coverage and Common Mistakes](#15-test-strategy-coverage-and-common-mistakes)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. What to Test in an Astro Project

An Astro site is mostly rendered HTML plus a few islands, so the testing pyramid looks slightly different from a pure React app.

| Layer | What it checks | Tool | Speed |
|---|---|---|---|
| Static analysis | Types in `.astro`, `.ts`, `.tsx` files | `astro check` | seconds |
| Unit | Pure functions in `src/lib` (formatting, slugs, pricing) | Vitest | milliseconds |
| Component (server) | The HTML an `.astro` component renders for given props/slots | Vitest + Container API | milliseconds |
| Component (client) | Behavior of a React/Vue/Svelte island | Vitest + jsdom + Testing Library | tens of ms |
| Integration | Endpoints, actions, middleware as functions | Vitest | milliseconds |
| End-to-end | Real browser against the built site | Playwright | seconds |

The advice that follows from that table: put business logic in plain TypeScript modules, keep `.astro` files thin, and use a handful of end-to-end tests for the critical journeys (login, contact form, checkout).

All examples in this note are from the capstone project (note 19) and were run on `astro@7.5.2`, `vitest@5.1.2`, `@testing-library/react@16.3.3`, `jsdom@31.3.0` and `@playwright/test@1.66.0` with Node 24.16.0. (`astro@7.5.2` refuses to start on Node 22.22.3 because its engines field requires `>=22.23.4`.)

---

## 2. Setting Up Vitest with getViteConfig

Astro uses Vite, and Vitest reuses the Vite pipeline. The problem is that your code imports things plain Vite cannot resolve: `.astro` files, `astro:content`, `astro:env/server`, `astro:actions` and your integrations' transforms. `getViteConfig` from `astro/config` solves it: it loads your `astro.config.mjs`, registers the Astro plugins and hands you a normal Vite config you can extend with a `test` key.

```bash
npm i -D vitest @testing-library/react @testing-library/jest-dom jsdom
```

```ts
// vitest.config.ts
/// <reference types="vitest/config" />
import { getViteConfig } from "astro/config";

export default getViteConfig({
  test: {
    include: ["tests/**/*.test.{ts,tsx}"],
    environment: "node",
    setupFiles: ["./tests/setup.ts"],
  },
});
```

```ts
// tests/setup.ts
import { afterEach } from "vitest";
import { cleanup } from "@testing-library/react";
import "@testing-library/jest-dom/vitest";

afterEach(() => cleanup());
```

```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```

Key points:

- Default `environment: "node"` is right for Astro server code. Switch to `jsdom` **per file** for client components (section 6).
- `getViteConfig` also accepts a second argument with inline Astro config, for example `getViteConfig({ test: {} }, { site: "https://example.com" })`.
- Because `getViteConfig` starts the Astro integrations, you will see `[@astrojs/node] Enabling sessions with filesystem storage` in the test output when the Node adapter is configured. It is only a log line.

First run of the capstone's initial test suite:

```text
 RUN  v5.1.2 /private/tmp/.../cap

 Test Files  5 passed (5)
      Tests  11 passed (11)
   Start at  17:27:25
   Duration  2.57s
```

### TypeScript path of the tests

The `tsconfig.json` from `astro/tsconfigs/strict` includes `**/*`, so `astro check` type-checks the test files as well. That is useful (tests stay in sync with types) but it also means test helper casts matter (see section 9).

### Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Using `defineConfig` from `vitest/config` only | `Failed to resolve import "astro:content"` | Wrap with `getViteConfig` |
| Importing `.astro` in a plain Vite config | `Unknown file extension ".astro"` | Same |
| Running tests in `jsdom` globally | Slow, and Node-only APIs break | Use `// @vitest-environment jsdom` per file |

---

## 3. Unit Testing Plain TypeScript Utilities

The cheapest, fastest tests. The capstone keeps its logic in `src/lib/format.ts`:

```ts
// src/lib/format.ts
export function formatDate(date: Date, locale = "en-US"): string {
  return new Intl.DateTimeFormat(locale, {
    year: "numeric", month: "short", day: "numeric", timeZone: "UTC",
  }).format(date);
}

export function slugify(input: string): string {
  return input.toLowerCase().trim().replace(/[^a-z0-9]+/g, "-").replace(/^-+|-+$/g, "");
}

export function readingTime(text: string, wpm = 200): number {
  const words = text.trim().split(/\s+/).filter(Boolean).length;
  return Math.max(1, Math.round(words / wpm));
}
```

```ts
// tests/format.test.ts
import { describe, expect, it } from "vitest";
import { formatDate, readingTime, slugify } from "../src/lib/format";

describe("format helpers", () => {
  it("formats dates in UTC", () => {
    expect(formatDate(new Date("2026-01-10T00:00:00Z"))).toBe("Jan 10, 2026");
  });
  it("slugifies titles", () => {
    expect(slugify("  Hello, Astro World!  ")).toBe("hello-astro-world");
  });
  it("never returns less than one minute", () => {
    expect(readingTime("short")).toBe(1);
    expect(readingTime("word ".repeat(450))).toBe(2);
  });
});
```

Real result (verbose reporter):

```text
 ✓ tests/format.test.ts > format helpers > formats dates in UTC 16ms
 ✓ tests/format.test.ts > format helpers > slugifies titles 0ms
 ✓ tests/format.test.ts > format helpers > never returns less than one minute 0ms
```

Real-world tips:

- **Always pass a `timeZone`** when formatting dates in tests; otherwise the test passes on your laptop and fails on a CI server in another zone. That is why the helper hard-codes `timeZone: "UTC"`.
- Use `vi.useFakeTimers()` and `vi.setSystemTime(...)` for code that depends on "now".
- Table-driven tests keep many cases short: `it.each([["A b", "a-b"], ["  x ", "x"]])("slugify(%s)", (input, expected) => { expect(slugify(input)).toBe(expected); })`.

---

## 4. The Container API: Rendering Astro Components in Tests

Unit tests cannot import an `.astro` file and call it; it needs the Astro renderer. The **Container API** (`astro/container`) renders a component to a string or a `Response`, without a dev server or a build.

In `astro@7.5.2` the class is still exported under its experimental name, so you import it with an alias:

```ts
import { experimental_AstroContainer as AstroContainer } from "astro/container";
```

(The installed type declarations export `experimental_AstroContainer`. If a later release stabilizes the name, only this import changes.)

### First test

```astro
---
// src/components/Footer.astro
import { SITE_NAME } from "astro:env/client";
---
<footer><small>&copy; 2026 {SITE_NAME}. <a href="/rss.xml">RSS</a></small></footer>
```

```ts
// tests/container.test.ts
import { experimental_AstroContainer as AstroContainer } from "astro/container";
import { expect, it } from "vitest";
import Footer from "../src/components/Footer.astro";

it("renders the footer", async () => {
  const container = await AstroContainer.create();
  const html = await container.renderToString(Footer);
  expect(html).toContain("RSS");
  expect(html).toContain("/rss.xml");
});
```

It passed in about 16 ms, including the `astro:env/client` import. Components render as **partials** by default: you get the component's markup, not a full `<!DOCTYPE html>` document.

### Methods

| Method | Returns | Use |
|---|---|---|
| `AstroContainer.create(options?)` | `Promise<AstroContainer>` | Build a container (async) |
| `container.renderToString(Component, options?)` | `Promise<string>` | Assert on HTML text |
| `container.renderToResponse(Component, options?)` | `Promise<Response>` | Assert on status/headers (also for endpoints) |
| `container.addServerRenderer({ name, renderer })` | `void` | Register a framework renderer manually |
| `container.addClientRenderer({ name, entrypoint })` | `void` | Client entry for hydration scripts |
| `container.insertPageRoute(path, component, params?)` | `void` | Register a route so `Astro.rewrite` or redirects to it can resolve |

`renderToResponse` is real: the verified test printed `200 text/html`.

### Create options

```ts
const container = await AstroContainer.create({
  astroConfig: { site: "https://example.com", trailingSlash: "always" }, // Astro user config subset
  renderers,         // framework renderers (section 6)
  streaming: false,  // render without streaming (AstroContainerOptions.streaming)
});
```

`AstroContainerOptions` (installed types) has `streaming`, `renderers`, `astroConfig`, `resolve` and `manifest`. `astroConfig` is the Astro user config minus `integrations` and `adapter`. Integrations are not run in the container; you pass renderers explicitly.

---

## 5. Container API Options: Props, Slots, Requests and Params

`renderToString` takes `ContainerRenderOptions` (verified in the installed types): `slots`, `request`, `params`, `locals`, `routeType`, `props` and `partial`.

### Props and the request URL

The capstone's `SEO.astro` builds a canonical URL from `Astro.url.pathname` and `Astro.site`:

```ts
import SEO from "../src/components/SEO.astro";

it("renders SEO tags with a canonical URL", async () => {
  const container = await AstroContainer.create({ astroConfig: { site: "https://example.com" } });
  const html = await container.renderToString(SEO, {
    props: { title: "T", description: "D", type: "website", noindex: true },
    request: new Request("https://example.com/blog/x/"),
  });
  expect(html).toContain('<link rel="canonical" href="https://example.com/blog/x/">');
  expect(html).toContain('content="noindex, nofollow"');
});
```

It passed. Note the two things the test had to provide:

- `astroConfig.site`: without it `new URL(Astro.url.pathname, Astro.site)` throws `TypeError: Invalid URL` (a real failure from an earlier attempt that rendered a page without `site`).
- `request`: sets `Astro.url` and `Astro.request`.

### Slots

```ts
const html = await container.renderToString(Card, {
  slots: {
    default: "Body text",
    footer: "<a href='/more/'>More</a>",
  },
});
```

Slot values are strings (HTML allowed) keyed by slot name; `default` is the unnamed slot.

### Dynamic params and locals

```ts
await container.renderToString(PostPage, { params: { slug: "hello" }, locals: { user: { name: "admin" } } });
```

`params` populates `Astro.params`; `locals` populates `Astro.locals` without running middleware.

### Rendering a full page

Pass `partial: false` to get a `<!DOCTYPE html>` document with `<head>` handling, like a real page. For layouts with `<ClientRouter />` or head slots this is the more faithful option.

### Testing a layout with slots

```ts
import BaseLayout from "../src/layouts/BaseLayout.astro";

it("wraps content in the layout", async () => {
  const container = await AstroContainer.create({ astroConfig: { site: "https://example.com" } });
  const html = await container.renderToString(BaseLayout, {
    props: { title: "Home" },
    slots: { default: "<h1>Hi</h1>" },
    request: new Request("https://example.com/"),
    partial: false,
  });
  expect(html).toContain("<title>Home | ");
  expect(html).toContain("<h1>Hi</h1>");
});
```

This test was run and passed. The output began `<!DOCTYPE html><html lang="en"><head><meta charset="utf-8">...`, confirming `partial: false` yields a full document even though the layout imports `astro:transitions` and `astro:env/client`.

### Snapshots

`expect(html).toMatchSnapshot()` is convenient but brittle: Astro adds scoped class attributes like `data-astro-cid-lcdefpme` whose hash depends on file content. Prefer targeted assertions, or normalize the HTML before snapshotting:

```ts
const normalize = (html: string) => html.replace(/data-astro-cid-[a-z0-9]+/g, "");
```

### What the Container API does not do

| Limitation | Evidence/Advice |
|---|---|
| Does not run integrations or the adapter | You supply `renderers` yourself |
| Does not run your `src/middleware.ts` unless you exercise it separately | Test middleware directly (section 9) |
| Content collections are empty | Real warning: `The collection "blog" does not exist or is empty` (section 10) |
| No client-side behavior | Islands render their SSR HTML only; use jsdom or Playwright for behavior |

---

## 6. Testing Framework Islands with the Container and Testing Library

Islands need two kinds of tests: server-render output (does the SSR HTML look right and carry the hydration markup) and client behavior (does clicking work).

### 6a. Server output through the Container

A page or component that contains a React island needs the React **server renderer** registered:

```ts
import { experimental_AstroContainer as AstroContainer } from "astro/container";
import { getContainerRenderer } from "@astrojs/react/container-renderer";
import { loadRenderers } from "astro:container";
```

`getContainerRenderer` must be imported from `@astrojs/react/container-renderer`. Importing it from `@astrojs/react` still works in `@astrojs/react@7.1.0` but prints this real warning:

```text
[@astrojs/react] Importing `getContainerRenderer` from `@astrojs/react` is deprecated. Import it from `@astrojs/react/container-renderer` instead.
```

`loadRenderers` comes from the virtual module `astro:container`, which exists only under `getViteConfig`.

Create a small fixture component so the test does not depend on a whole page:

```astro
---
// tests/fixtures/Island.astro
import LikeButton from "../../src/components/LikeButton.tsx";
---
<section><LikeButton client:load initial={4} /></section>
```

```ts
// tests/container-island.test.ts
import { experimental_AstroContainer as AstroContainer } from "astro/container";
import { getContainerRenderer } from "@astrojs/react/container-renderer";
import { loadRenderers } from "astro:container";
import { expect, it } from "vitest";
import Island from "./fixtures/Island.astro";

it("renders a React island to HTML", async () => {
  const renderers = await loadRenderers([getContainerRenderer()]);
  const container = await AstroContainer.create({ renderers });
  const html = await container.renderToString(Island);
  expect(html).toContain("<astro-island");
  // React inserts <!-- --> text separators, strip them before asserting
  expect(html.replaceAll("<!-- -->", "")).toContain('<button type="button">Like (4)</button>');
});
```

Real failure along the way, worth remembering: the first version asserted `toContain("Like (4)")` and failed because React renders `Like (<!-- -->4<!-- -->)` (comment nodes separate adjacent text). The fixed assertion strips `<!-- -->`.

Without the renderer, rendering throws:

```text
NoMatchingRenderer: Unable to render `LikeButton`.
No valid renderer was found for the `.tsx` file extension.
```

### 6b. Client behavior with Testing Library

For clicks and state, test the component as a normal React component in jsdom. The `// @vitest-environment jsdom` comment switches the environment for this file only.

```tsx
// src/components/LikeButton.tsx
import { useState } from "react";

export default function LikeButton({ initial = 0 }: { initial?: number }) {
  const [count, setCount] = useState(initial);
  const [busy, setBusy] = useState(false);

  async function like() {
    setBusy(true);
    try {
      const res = await fetch("/api/like", { method: "POST" });
      const data = (await res.json()) as { likes: number };
      setCount(data.likes);
    } finally {
      setBusy(false);
    }
  }

  return (
    <button type="button" onClick={like} disabled={busy}>
      Like ({count})
    </button>
  );
}
```

```tsx
// tests/LikeButton.test.tsx
// @vitest-environment jsdom
import { fireEvent, render, screen, waitFor } from "@testing-library/react";
import { expect, it, vi } from "vitest";
import LikeButton from "../src/components/LikeButton";

it("increments using the API response", async () => {
  vi.stubGlobal("fetch", vi.fn().mockResolvedValue({ json: async () => ({ likes: 6 }) }));
  render(<LikeButton initial={5} />);
  fireEvent.click(screen.getByRole("button", { name: /like \(5\)/i }));
  await waitFor(() => expect(screen.getByRole("button")).toHaveTextContent("Like (6)"));
  expect(fetch).toHaveBeenCalledWith("/api/like", { method: "POST" });
});
```

Result: `✓ tests/LikeButton.test.tsx > increments using the API response 63ms`.

Why this split works: the container proves that Astro can render and hydrate-mark the island; Testing Library proves the island logic. Neither needs a real browser.

Tips:

- Query by role and accessible name (`getByRole("button", { name })`), not by CSS class. That also checks accessibility.
- `@testing-library/user-event` gives more realistic input than `fireEvent` (install it if you test typing).
- Clean up with `afterEach(cleanup)` (done in `tests/setup.ts`); otherwise earlier renders leak into later tests.
- For Vue use `@testing-library/vue`, for Svelte `@testing-library/svelte`; the container renderer functions are `getContainerRenderer` from the matching `@astrojs/*/container-renderer`.

---

## 7. Testing API Endpoints

An endpoint is just an exported function (`GET`, `POST`) that returns a `Response`. Call it directly.

```ts
// src/pages/api/like.ts
import type { APIRoute } from "astro";
import { stats } from "../../lib/stats";

export const prerender = false;

export const POST: APIRoute = () => {
  stats.likes += 1;
  return Response.json({ likes: stats.likes });
};
```

```ts
// tests/endpoints.test.ts
import { beforeEach, expect, it } from "vitest";
import { GET } from "../src/pages/api/stats";
import { POST } from "../src/pages/api/like";
import { stats } from "../src/lib/stats";

beforeEach(() => { stats.likes = 0; stats.messages = []; });

it("POST /api/like increments", async () => {
  const res = await (POST as any)({});
  expect(await res.json()).toEqual({ likes: 1 });
});

it("GET /api/stats reflects the store", async () => {
  stats.likes = 3;
  const res = await (GET as any)({});
  expect(res.headers.get("content-type")).toContain("application/json");
  expect(await res.json()).toEqual({ likes: 3, messages: 0 });
});
```

Both passed. The `as any` cast exists because `APIRoute` expects a full `APIContext`. For endpoints that read `request`, `params`, `cookies` or `locals`, build a minimal context object or use the container's `renderToResponse(Endpoint, { routeType: "endpoint", request })`:

```ts
import * as statsEndpoint from "../src/pages/api/stats";

const container = await AstroContainer.create();
const res = await container.renderToResponse(statsEndpoint as any, {
  routeType: "endpoint",
  request: new Request("http://localhost/api/stats"),
});
// res.status === 200, await res.text() === '{"likes":0,"messages":0}'  (real output)
```

### What to assert

| Aspect | Example |
|---|---|
| Status | `expect(res.status).toBe(201)` |
| Headers | `expect(res.headers.get("cache-control")).toContain("s-maxage")` |
| Body | `await res.json()` |
| Errors | Send bad input and expect 400 with a message |
| Auth | Pass a context without a session, expect 401/redirect |

### Reset module state

The capstone's `stats` object is a module singleton. Tests must reset it in `beforeEach`; otherwise test order changes results. For databases use a transaction per test or a throwaway schema.

---

## 8. Testing Astro Actions

Actions are defined with `defineAction`, which wraps your handler with input parsing (Zod) and error handling. The returned function is **not** meant to be called directly from tests: calling it without an Astro context throws.

Real error when calling `server.login.handler(...)` (there is no public `handler` property) is `TypeError: server.login.handler is not a function`. Calling the action as a plain function throws:

```text
ActionCalledFromServerError: Action called from a server-rendered page or endpoint without using `Astro.callAction()`.
```

There are two good strategies.

### Strategy 1 (recommended): move the logic into plain functions

```ts
// src/lib/contact.ts
export async function saveMessage(input: { name: string; email: string; message: string }) {
  stats.messages.push(input);
  return { ok: true, count: stats.messages.length };
}
```

```ts
// src/actions/index.ts
handler: async (input) => saveMessage(input),
```

Unit-test `saveMessage` like any function and test the validation schema separately by exporting it. The action stays a thin adapter.

### Strategy 2: call the action with a fake context

The action runtime checks the context for a registry symbol. Verified on `astro@7.5.2`: `Symbol.for("astro.actionAPIContext")`. Because this is an internal detail, isolate it in one helper:

```ts
// tests/actions.test.ts
import { beforeEach, expect, it } from "vitest";
import { server } from "../src/actions";
import { stats } from "../src/lib/stats";

beforeEach(() => { stats.messages = []; });

const ACTION_CONTEXT = Symbol.for("astro.actionAPIContext");
function makeContext() {
  const set: unknown[][] = [];
  const ctx = { [ACTION_CONTEXT]: true, params: {}, cookies: { set: (...a: unknown[]) => set.push(a) } } as any;
  return { ctx, set };
}
function form(fields: Record<string, string>) {
  const fd = new FormData();
  for (const [k, v] of Object.entries(fields)) fd.set(k, v);
  return fd;
}

it("contact stores a valid message", async () => {
  const { ctx } = makeContext();
  const { data, error } = await server.contact.call(ctx, form({ name: "Ada", email: "ada@example.com", message: "Hello there, long enough" }));
  expect(error).toBeUndefined();
  expect(data).toEqual({ ok: true, count: 1 });
});

it("contact reports field errors for invalid input", async () => {
  const { ctx } = makeContext();
  const { data, error } = await server.contact.call(ctx, form({ name: "A", email: "bad", message: "short" }));
  expect(data).toBeUndefined();
  expect(error?.code).toBe("BAD_REQUEST");
  expect((error as any).fields.email[0]).toMatch(/email/i);
});

it("login rejects a wrong password and does not set a cookie", async () => {
  const { ctx, set } = makeContext();
  const { error } = await server.login.call(ctx, form({ password: "nope" }));
  expect(error?.code).toBe("UNAUTHORIZED");
  expect(set).toHaveLength(0);
});

it("login sets the session cookie for the default password", async () => {
  const { ctx, set } = makeContext();
  const { data } = await server.login.call(ctx, form({ password: "letmein" }));
  expect(data).toEqual({ ok: true });
  expect(set[0].slice(0, 2)).toEqual(["session", "ok"]);
});
```

All four passed. Details learned:

- A `accept: "form"` action requires a `FormData` argument; passing a plain object gives `UNSUPPORTED_MEDIA_TYPE`.
- Validation failures come back as `{ data: undefined, error }` with `error.code === "BAD_REQUEST"` and `error.fields` (per-field messages). The action throws `ActionInputError`; the safe wrapper converts it.
- `.orThrow` (`server.login.orThrow.call(ctx, fd)`) throws instead of returning `{ error }`.
- `astro:env/server` secrets such as `ADMIN_PASSWORD` resolve in tests; the capstone defines a default (`letmein`) in `envField.string({ default })` so tests are deterministic. In your own project, set test values in `.env.test` or `process.env`.

### The HTTP layer of actions

For a true integration test of an action over HTTP (origin checks, cookies, status codes), use the built server and `fetch`/`curl`. The capstone did this and observed:

```text
POST /_actions/contact/  (invalid) -> HTTP/1.1 400 Bad Request, {"type":"AstroActionInputError", ...,"fields":{"name":["Name is too short"], ...}}
POST /_actions/contact/  (valid)   -> HTTP/1.1 200 OK, [{"ok":1,"count":2},true,1]
POST /_actions/login/    (wrong)   -> HTTP/1.1 401 Unauthorized, {"type":"AstroActionError","code":"UNAUTHORIZED",...}
POST /_actions/login/    (right)   -> HTTP/1.1 200 OK, set-cookie: session=ok; Max-Age=3600; Path=/; HttpOnly; SameSite=Lax
```

The success body `[{"ok":1,"count":2},true,1]` is Astro's `devalue` serialization: object values are indexes into the array (`ok` -> index 1 -> `true`, `count` -> index 2 -> `1`). Do not parse it by hand; use the Astro client (`actions.contact(...)`) or `devalue.parse`.

When calling from `curl`, remember the cross-origin check: a `POST` with a form-like content type and an `Origin` header that does not match the server's own origin is rejected with `Cross-site POST form submissions are forbidden` (HTTP 403). In the capstone run, the Node server bound to `127.0.0.1` computed its origin as `http://localhost:4403`, so `Origin: http://127.0.0.1:4403` was rejected, `Origin: http://localhost:4403` was accepted, and a request with no `Origin` header (plain curl) was accepted. If your tests fail with 403, check the `Origin` and `security.allowedDomains`.

---

## 9. Testing Middleware

Middleware is a function `(context, next) => Response`. Test it with a fake context and a fake `next`.

```ts
// src/middleware.ts
import { defineMiddleware, sequence } from "astro:middleware";

const logger = defineMiddleware(async (_context, next) => {
  const start = performance.now();
  const response = await next();
  response.headers.set("Server-Timing", `app;dur=${(performance.now() - start).toFixed(1)}`);
  return response;
});

const auth = defineMiddleware(async (context, next) => {
  const { pathname } = context.url;
  const isAdmin = pathname.startsWith("/admin") && !pathname.startsWith("/admin/login");
  if (isAdmin) {
    const session = context.cookies.get("session")?.value;
    if (session !== "ok") return context.redirect("/admin/login/");
    context.locals.user = { name: "admin" };
  }
  return next();
});

export const onRequest = sequence(logger, auth);
```

```ts
// tests/middleware.test.ts
import { expect, it, vi } from "vitest";
import { onRequest as handler } from "../src/middleware";

// onRequest is typed as returning void | Response; in practice it always returns a Response
const onRequest = (c: any, next: () => Promise<Response>) => handler(c, next as any) as Promise<Response>;

function ctx(path: string, session?: string) {
  const redirect = vi.fn((to: string) => new Response(null, { status: 302, headers: { location: to } }));
  return {
    url: new URL(`http://localhost${path}`),
    cookies: { get: () => (session ? { value: session } : undefined) },
    locals: {} as Record<string, unknown>,
    redirect,
  } as any;
}

it("redirects anonymous visitors away from /admin", async () => {
  const next = vi.fn(async () => new Response("ok"));
  const res = await onRequest(ctx("/admin/"), next);
  expect(res.status).toBe(302);
  expect(res.headers.get("location")).toBe("/admin/login/");
  expect(next).not.toHaveBeenCalled();
});

it("lets a signed-in user through and sets locals", async () => {
  const c = ctx("/admin/", "ok");
  const res = await onRequest(c, async () => new Response("secret"));
  expect(await res.text()).toBe("secret");
  expect(c.locals.user).toEqual({ name: "admin" });
});

it("does not guard public pages", async () => {
  const res = await onRequest(ctx("/blog/"), async () => new Response("public"));
  expect(res.headers.get("Server-Timing")).toMatch(/^app;dur=/);
});
```

All three passed. Notes from the real run:

- `astro check` initially reported four errors in this file: `Property 'status' does not exist on type 'void | Response'`. The `MiddlewareHandler` type allows returning `void`, so the helper above narrows it once, in the test only.
- `sequence(logger, auth)` ran both functions; the `Server-Timing` header proves the `logger` wrapper ran around `auth`.
- Test the **ordering** and **short-circuit** behavior: when `auth` returns a redirect without calling `next`, no page code runs.

### Testing through a real server

A black-box check of the same middleware against the running server:

```text
$ curl -si http://127.0.0.1:4403/admin/ | head -3
HTTP/1.1 302 Found
location: /admin/login/
server-timing: app;dur=0.1
```

---

## 10. Content Collections in Tests

`getCollection()` reads the content layer data store, which exists only when Astro has synced content (dev server, build or `astro sync`). In the Container API/Vitest environment the data store is not populated. Real warning when a page that calls `getCollection("blog")` was rendered through the container:

```text
[WARN] [content] The collection "blog" does not exist or is empty. Please check your content config file for errors.
```

and the test then failed for an unrelated reason because the page's data was empty. Options:

| Approach | Use it when |
|---|---|
| Move query logic into a function that **accepts the entries** (`buildIndex(entries)`), test that function with fake entries | Always the best first step |
| Test pages end to end (Playwright against `preview`/`start`) | You want to verify real content |
| Validate content with `astro check` and a build | Schema errors surface at build time anyway |
| Test your Zod schema directly: import the schema and call `schema.parse(...)` | Frontmatter rules |

```ts
// src/lib/posts.ts
export function publishedSorted<T extends { data: { draft: boolean; pubDate: Date } }>(entries: T[]): T[] {
  return entries.filter((e) => !e.data.draft).sort((a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf());
}
```

```ts
it("hides drafts and sorts newest first", () => {
  const out = publishedSorted([
    { id: "a", data: { draft: false, pubDate: new Date("2026-01-01") } },
    { id: "b", data: { draft: true, pubDate: new Date("2026-03-01") } },
    { id: "c", data: { draft: false, pubDate: new Date("2026-02-01") } },
  ]);
  expect(out.map((e) => e.id)).toEqual(["c", "a"]);
});
```

(Illustrative; the capstone applies the same logic inline.)

---

## 11. Mocking Network and Environment

### fetch

```ts
vi.stubGlobal("fetch", vi.fn().mockResolvedValue(Response.json({ items: [] })));
// ...
vi.unstubAllGlobals(); // in afterEach
```

For richer scenarios (status codes, delays, many endpoints) use Mock Service Worker (`msw/node`); it works in the node environment and is not Astro specific (not run in these notes).

### Environment variables

`astro:env` values come from the schema in `astro.config.mjs`. In tests either rely on schema defaults (deterministic) or set variables before the process starts:

```bash
ADMIN_PASSWORD=test-secret npx vitest run
```

For `import.meta.env.X` use `vi.stubEnv("X", "value")`, and `vi.unstubAllEnvs()` after.

### Time and randomness

`vi.useFakeTimers()`, `vi.setSystemTime(new Date("2026-01-01"))`, and inject a random generator instead of calling `Math.random()` inside logic.

### Modules

`vi.mock("../src/lib/db", () => ({ getPosts: vi.fn().mockResolvedValue([]) }))` replaces your data layer. Prefer **dependency injection** (pass the data in) over module mocking when you can; it is less brittle.

---

## 12. End-to-End Tests with Playwright

Component tests cannot prove that the browser, the server, the cookies, the form POST and the redirects work together. Playwright drives a real browser against the production build.

```bash
npm i -D @playwright/test
npx playwright install chromium
```

```ts
// playwright.config.ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "tests/e2e",
  use: { baseURL: "http://localhost:4403" },
  webServer: {
    command: "npm run build && HOST=127.0.0.1 PORT=4403 node dist/server/entry.mjs",
    url: "http://localhost:4403/api/health",
    reuseExistingServer: !process.env.CI,
  },
});
```

```ts
// tests/e2e/site.spec.ts
import { expect, test } from "@playwright/test";

test("home lists posts and the like button hydrates", async ({ page }) => {
  await page.goto("/");
  await expect(page.getByRole("heading", { name: /build things with Astro/i })).toBeVisible();
  await page.getByRole("button", { name: /like/i }).click();
  await expect(page.getByRole("button", { name: /like \(1\)/i })).toBeVisible();
});

test("admin requires login", async ({ page }) => {
  await page.goto("/admin/");
  await expect(page).toHaveURL(/\/admin\/login\//);
  await page.getByLabel("Password").fill("letmein");
  await page.getByRole("button", { name: "Sign in" }).click();
  await expect(page.getByRole("heading", { name: "Dashboard" })).toBeVisible();
});
```

Real result (both tests passed against the freshly built Node server):

```text
Running 2 tests using 1 worker

  ✓  1 tests/e2e/site.spec.ts:3:1 › home lists posts and the like button hydrates (491ms)
  ✓  2 tests/e2e/site.spec.ts:10:1 › admin requires login (299ms)

  2 passed (8.1s)
```

The first test proves hydration: the button was server-rendered with `Like (0)`, then after JavaScript loaded a click changed it to `Like (1)` (this needs the `/api/like` POST to work, so it covers the origin check too).

### The honest part: a browser mismatch I hit

The first run failed with:

```text
Error: browserType.launch: Executable doesn't exist at .../ms-playwright/chromium_headless_shell-1259/chrome-headless-shell-mac-arm64/chrome-headless-shell
Looks like Playwright was just installed or updated. Please run: npx playwright install
```

`@playwright/test@1.66.0` expects browser build 1259, but only older builds (1243 and 1248) existed in the cache from other projects. Downloading browsers was out of scope, so the test was run with an override that points Playwright at the older, already installed headless shell:

```ts
// pw.local.config.ts (temporary, not committed)
import base from "./playwright.config";
import { defineConfig } from "@playwright/test";
export default defineConfig({ ...base, use: { ...base.use, launchOptions: { executablePath: process.env.CHROME } } });
```

```bash
CHROME=~/Library/Caches/ms-playwright/chromium_headless_shell-1248/chrome-headless-shell-mac-arm64/chrome-headless-shell \
  npx playwright test -c pw.local.config.ts
```

In your project and in CI, simply run `npx playwright install --with-deps chromium` after `npm ci`, so the browser always matches the package version.

### Playwright tips for Astro

| Tip | Why |
|---|---|
| Test the production build (`build` then `start`/`preview`) | `astro dev` has HMR scripts, the toolbar and different timing |
| Wait for hydration by asserting on an effect (the changed label), not with `waitForTimeout` | Islands hydrate asynchronously (`client:visible`, `idle`) |
| For `client:visible` islands, `scrollIntoViewIfNeeded()` first | Hydration only starts when visible |
| Use `getByRole`/`getByLabel` | Resilient and accessibility-oriented |
| Isolate state | The capstone's in-memory counters persist across tests; reset through an endpoint or start a fresh server per run |
| With `<ClientRouter />`, navigations are not full page loads | Assert on content or use `page.waitForURL`; page scripts re-run on `astro:page-load` |
| Reuse login with `storageState` | Faster suites |

### Visual and accessibility checks (not run here)

`expect(page).toHaveScreenshot()` for visual regression and `@axe-core/playwright` for accessibility audits plug into the same tests.

---

## 13. Type Checking and Linting as Tests

`astro check` type-checks `.astro` files (via the Astro language server), TypeScript and content collection schemas. Install `@astrojs/check` and `typescript` first; without them `astro check` prompts for installation and can hang in a non-interactive shell (that happened during these notes).

```bash
npm i -D @astrojs/check typescript
npx astro check
```

Real output on the capstone:

```text
Result (38 files):
- 0 errors
- 0 warnings
- 0 hints
```

Earlier runs caught real problems:

| Finding | Meaning |
|---|---|
| `Property 'fields' does not exist on type 'ActionError<...>'` | Use `isInputError(error)` from `astro:actions` before reading `error.fields` |
| `z.string().email()` is deprecated | Zod 4 (bundled via `astro/zod`) prefers `z.email()` and `z.url()` |
| unused parameter hints | Prefix with `_` or remove |
| `void \| Response` in middleware tests | Narrow in the test helper |

Add ESLint with `eslint-plugin-astro` and Prettier with `prettier-plugin-astro` for style; they are not run in these notes.

---

## 14. Testing in CI

A GitHub Actions job running the whole pyramid (the workflow file ships with the capstone; GitHub Actions itself was **not run locally**):

```yaml
name: CI
on:
  push: { branches: [main] }
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - run: npx astro check
      - run: npm test
      - run: npm run build
      - run: npx playwright install --with-deps chromium
      - run: npm run test:e2e
```

Notes:

- Use a Node version that satisfies Astro's `engines`. For `astro@7.5.2` that is `>=22.23.4`; `node-version: 24` is a safe choice. `node-version: 22` resolves to the latest 22.x which also satisfies it on a fresh runner, but a stale cached 22.22.x would not.
- `npm ci` requires a committed `package-lock.json`.
- Cache Playwright browsers keyed on the Playwright version to save about 30 seconds.
- Upload `playwright-report/` and `test-results/` as artifacts on failure.
- Run e2e against the **built** server (the `webServer` block builds it). On CI `reuseExistingServer` is false so a stale server is never reused.

Parallelism: Vitest runs files in parallel worker threads by default; Playwright runs spec files in parallel workers. Keep tests independent so ordering does not matter.

Coverage (not run here): `npm i -D @vitest/coverage-v8` then `vitest run --coverage`. Coverage of `.astro` files is limited because the frontmatter is compiled; focus coverage on `src/lib`.

---

## 15. Test Strategy, Coverage and Common Mistakes

### A pragmatic split for the capstone

| Concern | Test | Count |
|---|---|---|
| Date/slug helpers | Unit | 3 |
| SEO tags, footer | Container | 2 |
| React island SSR markup | Container + `loadRenderers` | 2 |
| Island behavior | Testing Library | 1 |
| Endpoints | Direct function calls | 2 |
| Actions | Fake context | 4 |
| Middleware | Fake context | 3 |
| Critical journeys | Playwright | 2 |
| Types | `astro check` | whole project |

Final verified totals: `Test Files 7 passed (7)`, `Tests 17 passed (17)` (Vitest), `2 passed` (Playwright), `0 errors` (astro check).

### Common mistakes

| Mistake | Fix |
|---|---|
| Testing `astro dev` in e2e | Test the built output |
| Giant snapshot of full page HTML | Targeted assertions or normalized snapshot |
| Asserting on `Like (4)` when React adds `<!-- -->` | Strip comments or use Testing Library |
| Depending on the current date/timezone | Fixed time zone and fake timers |
| Sharing mutable module state between tests | Reset in `beforeEach` |
| Rendering pages that call `getCollection` in the container | Extract logic or use e2e |
| Calling an action function directly | Use a context helper or extract the logic |
| `sleep(1000)` to wait for hydration | Assert on an observable effect |
| Testing the framework instead of your code | Do not assert that Astro renders `<h1>` correctly; test your logic |
| Skipping `astro check` | Many bugs in `.astro` files only appear there |

### Debugging tips

- `console.log(await container.renderToString(...))` to see the HTML.
- `vitest --ui` (needs `@vitest/ui`) or `--reporter=verbose`.
- `npx playwright test --headed --debug`, and `npx playwright show-trace trace.zip` for failed runs.
- `page.pause()` stops the browser for manual inspection.

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Vitest config | `export default getViteConfig({ test: { ... } })` from `astro/config` |
| Per-file jsdom | First line: `// @vitest-environment jsdom` |
| Import the container | `import { experimental_AstroContainer as AstroContainer } from "astro/container"` |
| Render component | `await (await AstroContainer.create()).renderToString(Comp, { props, slots, request, params, locals })` |
| Set site in tests | `AstroContainer.create({ astroConfig: { site: "https://example.com" } })` |
| Render a Response | `container.renderToResponse(Comp)` |
| Full document | `{ partial: false }` |
| React renderer | `loadRenderers([getContainerRenderer()])` from `astro:container` and `@astrojs/react/container-renderer` |
| Strip React comments | `html.replaceAll("<!-- -->", "")` |
| Client component test | `render(<C />)`, `screen.getByRole(...)`, `fireEvent.click` |
| Endpoint test | `await POST(ctx)` then `res.json()` |
| Action test | `server.action.call(fakeCtx, formData)` or test extracted logic |
| Middleware test | Fake `context` + fake `next` |
| E2E | `playwright.config.ts` `webServer` runs `build` then the server |
| Install browsers | `npx playwright install --with-deps chromium` |
| Type check | `npx astro check` (needs `@astrojs/check` and `typescript`) |
| CI order | `npm ci`, `astro check`, `vitest run`, `build`, `playwright test` |

---

## Practice Questions

**Q1. Why do you wrap the Vitest config with `getViteConfig` from `astro/config`?**

<details><summary>Answer</summary>

Because test files import things plain Vite does not understand: `.astro` components, `astro:content`, `astro:env/*`, `astro:actions`, `astro:container` and framework transforms. `getViteConfig` loads `astro.config.mjs`, registers the Astro Vite plugins and returns a normal Vite config that you extend with a `test` section.

</details>

**Q2. How do you render an `.astro` component in a test, and what must you add to render one that contains a React island?**

<details><summary>Answer</summary>

Use the Container API: `const container = await AstroContainer.create(); const html = await container.renderToString(Component, { props, slots, request })`, importing `experimental_AstroContainer as AstroContainer` from `astro/container`. For a React island create the container with `renderers` obtained from `loadRenderers([getContainerRenderer()])` (`astro:container` and `@astrojs/react/container-renderer`); otherwise it throws `NoMatchingRenderer`.

</details>

**Q3. Your assertion `toContain("Like (4)")` fails even though the button says Like (4). Why, and what are two fixes?**

<details><summary>Answer</summary>

React's server renderer inserts `<!-- -->` comments between adjacent text nodes, so the HTML is `Like (<!-- -->4<!-- -->)`. Fixes: remove the comments before asserting (`html.replaceAll("<!-- -->", "")`), or test the island's behavior with Testing Library in jsdom, which works on the DOM text.

</details>

**Q4. A component test throws `TypeError: Invalid URL` inside `SEO.astro`. What is missing?**

<details><summary>Answer</summary>

`Astro.site` is undefined in the container because no `site` was configured, so `new URL(Astro.url.pathname, Astro.site)` fails. Provide `AstroContainer.create({ astroConfig: { site: "https://example.com" } })` and a `request` with an absolute URL.

</details>

**Q5. Why can't you call a defined action like a normal function in a test, and what are two ways around it?**

<details><summary>Answer</summary>

`defineAction` returns a function that requires an Astro action API context as `this`; without one it throws `ActionCalledFromServerError`. Either extract the handler logic into a plain function and test that (recommended), or call the action with `.call(fakeContext, formData)` where the fake context carries the internal `Symbol.for("astro.actionAPIContext")` marker (verified on 7.5.2, but internal and subject to change). Form actions need a `FormData` argument.

</details>

**Q6. How do you unit-test middleware that uses `sequence()`?**

<details><summary>Answer</summary>

Import `onRequest`, build a fake context (`url`, `cookies.get`, `locals`, `redirect`) and a fake `next` function that returns a `Response`, call `onRequest(context, next)` and assert on the returned response (status, `location` header, custom headers) and on whether `next` was called. Because `MiddlewareHandler` can return `void`, narrow the type in a test helper to satisfy `astro check`.

</details>

**Q7. Why do pages that call `getCollection()` fail or return empty data under Vitest with the Container API?**

<details><summary>Answer</summary>

The content layer data store is generated by Astro's sync/build/dev process and is not populated in the container environment (the warning is `The collection "blog" does not exist or is empty`). Move the filtering/sorting logic to functions that receive entries as arguments and unit-test those, validate schemas directly with Zod, and cover real content with a build and Playwright.

</details>

**Q8. What are the differences between testing with the Container API and with Playwright?**

<details><summary>Answer</summary>

The container renders server output only, in milliseconds, with no browser, no JavaScript execution, no real routing, cookies or middleware. Playwright drives a real browser against the production build and verifies hydration, navigation, forms, cookies, redirects and middleware together, but is slower and more sensitive to state. Use many container/unit tests and a few Playwright tests for critical journeys.

</details>

**Q9. Playwright fails with `Executable doesn't exist ... chromium_headless_shell-1259`. What does it mean and what is the correct fix in CI?**

<details><summary>Answer</summary>

The installed `@playwright/test` version expects a specific browser build that has not been downloaded on that machine (other builds may exist from older projects). In CI run `npx playwright install --with-deps chromium` after `npm ci` so the browser matches the package version. Locally you can do the same, or point `launchOptions.executablePath` at an installed browser as a stopgap.

</details>

**Q10. Which Node version rule should your CI follow for Astro 7.5.2, and what happens otherwise?**

<details><summary>Answer</summary>

Use a Node version satisfying the package `engines` field, `>=22.23.4`; Node 24 is a safe choice. On an older Node such as 22.22.3 the Astro CLI prints `Node.js v22.22.3 is not supported by Astro!` and exits without building, so all later pipeline steps fail.

</details>
