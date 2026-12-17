# Astro Actions and Forms

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Actions Exist](#1-why-actions-exist)
2. [Your First Action](#2-your-first-action)
3. [Input Validation with Zod](#3-input-validation-with-zod)
4. [Calling Actions from the Client](#4-calling-actions-from-the-client)
5. [HTML Forms and Progressive Enhancement](#5-html-forms-and-progressive-enhancement)
6. [Handling Validation Errors](#6-handling-validation-errors)
7. [ActionError and Error Codes](#7-actionerror-and-error-codes)
8. [Calling Actions from the Server](#8-calling-actions-from-the-server)
9. [getActionContext and Redirect After Post](#9-getactioncontext-and-redirect-after-post)
10. [Context Cookies Sessions and Authentication](#10-context-cookies-sessions-and-authentication)
11. [File Uploads](#11-file-uploads)
12. [Validation Patterns](#12-validation-patterns)
13. [Security CSRF and Origin Checks](#13-security-csrf-and-origin-checks)
14. [Actions vs API Endpoints](#14-actions-vs-api-endpoints)
15. [Organising Actions in Larger Apps](#15-organising-actions-in-larger-apps)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

> **Version notes.** Verified with **astro 7.5.2** (Node 22.22.3 was rejected: Astro 7 needs Node 22.23.4 or newer, and the tests ran on Node 24.16) and `@astrojs/node` 11.2.1. Actions became stable in Astro 5.0 (they were experimental in 4.x, and old posts show `experimental.actions` and `import { z } from 'astro:schema'`). In this version: import Zod from **`astro/zod`** (`astro:schema` still works but is deprecated and will be removed in Astro 8); actions need **on-demand rendering** (an adapter and at least one non-prerendered route; with a static-only project Astro raises an error); `security.actionBodySizeLimit` (5.18.0) limits request bodies to 1 MB by default. Validation uses Zod 4 (`zod/v4`), so messages look like `Invalid input: expected number, received string`.

---

## 1. Why Actions Exist

Before actions, a form submission or button click that changed data on the server needed a hand-written endpoint: define a route, parse the body, validate it, shape the errors, write a `fetch` call, and keep types in sync by hand.

**Astro Actions** replace that with typed server functions:

- You write a function with an input schema in `src/actions/index.ts`.
- Astro creates the HTTP endpoint (`/_actions/<name>`).
- You call it from the client like a normal async function, or from an HTML `<form>`.
- Input is validated with Zod, errors are typed, and results are serialised with `devalue` (so `Date`, `Map`, `Set`, `URL`, `BigInt` and more survive the trip).

| Concern | Hand-written endpoint | Action |
|---|---|---|
| URL and method | You choose | Automatic: `POST /_actions/<name>` |
| Validation | Manual | Zod schema, automatic 400 with field errors |
| Types for the client | Manual duplication | Inferred from the action |
| Form support without JavaScript | Manual | Built in (`<form method="POST" action={actions.x}>`) |
| Error handling | Ad hoc | `ActionError` with HTTP-like codes |
| Public API for third parties | Yes | Not intended (internal RPC) |

Use actions for your **own** UI. Use endpoints for public APIs, webhooks and file downloads (section 14).

---

## 2. Your First Action

Create `src/actions/index.ts` and export an object named `server`:

```ts
// src/actions/index.ts
import { defineAction, ActionError } from 'astro:actions';
import { z } from 'astro/zod';

export const server = {
  add: defineAction({
    input: z.object({ a: z.number(), b: z.number() }),
    handler: async ({ a, b }, ctx) => {
      if (a < 0) throw new ActionError({ code: 'BAD_REQUEST', message: 'a must be >= 0' });
      return { sum: a + b, rid: ctx.locals.requestId };
    },
  }),
};
```

Actions need on-demand rendering. A project with `output: 'server'` (or a static project with an adapter and at least one non-prerendered route) works:

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';
import node from '@astrojs/node';

export default defineConfig({
  output: 'server',
  adapter: node({ mode: 'standalone' }),
});
```

### What Astro generates

Each action is reachable at `POST /_actions/<name>` (nested actions use dots, like `/_actions/user.rename`). The real response to a successful call:

```bash
curl -si -X POST http://localhost:4402/_actions/add -H 'content-type: application/json' -d '{"a":1,"b":2}'
```

```text
HTTP/1.1 200 OK
content-type: application/json+devalue

[{"sum":1,"rid":2},3,"f9451d96"]
```

The body is **devalue** format (a compact way to serialise rich values), not plain JSON. You never parse it yourself because the generated client does it.

### The handler

| Argument | Meaning |
|---|---|
| First (`input`) | The validated and typed input (after Zod parsing, including defaults and transforms) |
| Second (`context`) | A subset of `APIContext`: `request`, `url`, `cookies`, `locals`, `session`, `clientAddress`, `params`, `site`, `routePattern`, `currentLocale`, `preferredLocale`, `isPrerendered`... |

The handler can return any value that devalue can serialise. Return only what the client needs.

### Where actions live

- `src/actions/index.ts` (or `src/actions/index.js`) is the only entry. It must export `server`.
- You can split code into other files and re-export; only the object under `server` is exposed.
- Everything in `src/actions/` runs on the server only; the client receives a generated proxy.

### Common mistakes

- Exporting under a name other than `server`.
- Using actions in a purely static project: Astro reports that actions require a server output.
- Returning non-serialisable data (class instances, functions, streams).

---

## 3. Input Validation with Zod

The `input` option takes a Zod schema. Astro validates the incoming data **before** your handler runs. If validation fails, the handler is not called and the client receives an `ActionInputError` with a `400` status.

Real response when `a` was the string `"x"`:

```text
{"type":"AstroActionInputError","issues":[{"expected":"number","code":"invalid_type","path":["a"],"message":"Invalid input: expected number, received string"}],"fields":{"a":["Invalid input: expected number, received string"]}}
```

`fields` maps each failing field to its messages, ready for display. `issues` is the raw Zod issue list.

### Choosing the accepted format

| `accept` | Input arrives as | Schema type | When |
|---|---|---|---|
| `'json'` (default) | JSON body (`application/json`) | `z.object({...})` or any Zod type | Calls from client scripts |
| `'form'` | `FormData` (`multipart/form-data` or urlencoded) | `z.object({...})`; Astro converts the form fields | HTML forms |

Sending the wrong content type is rejected: posting `text/plain` to a JSON action returned `415` (`UNSUPPORTED_MEDIA_TYPE`), and posting an empty JSON body gave:

```text
{"type":"AstroActionInputError","issues":[{"expected":"object","code":"invalid_type","path":[],"message":"Invalid input: expected object, received undefined"}],"fields":{}} [400]
```

### Form input conversion

With `accept: 'form'`, Astro parses `FormData` into an object according to your schema. Everything in a form is a string, so coerce numbers and dates yourself:

```ts
subscribe: defineAction({
  accept: 'form',
  input: z.object({
    email: z.string().email(),
    age: z.coerce.number().min(18),
    newsletter: z.boolean().optional(), // checkbox: present means true
  }),
  handler: async ({ email, age }) => ({ ok: true, email, age }),
}),
```

Astro's form conversion helps with the types it recognises in the schema:

| Schema | Form field handling |
|---|---|
| `z.string()` | The field value |
| `z.number()` | Parsed as a number (empty means missing) |
| `z.boolean()` | Checkbox: checked is `true`, unchecked is `false` |
| `z.instanceof(File)` | An uploaded file |
| `z.array(...)` | All fields with the same name (for multi-select and repeated inputs) |
| `z.object(...)` nested | Fields named `parent.child` |
| Optional or nullable | Missing or empty field becomes `undefined` or `null` |

You can also pass a `z.discriminatedUnion` or `z.union` for forms that vary by a field.

### Schemas and `.refine`

Zod's full toolbox is available:

```ts
const signup = z.object({
  email: z.string().trim().toLowerCase().email(),
  password: z.string().min(12, 'Use at least 12 characters'),
  confirm: z.string(),
}).refine((v) => v.password === v.confirm, { message: 'Passwords differ', path: ['confirm'] });
```

For `accept: 'form'` the `input` must be an object-like schema (it can be wrapped in refinements and transforms).

### Actions without input

```ts
logout: defineAction({
  handler: async (_input, ctx) => {
    ctx.cookies.delete('token', { path: '/' });
    return { ok: true };
  },
}),
```

With no schema the first argument is unvalidated (`any`) and the generated client accepts an optional input.

### Common mistakes

- Forgetting `z.coerce.number()` for form numbers.
- Expecting unchecked checkboxes to appear as `false` without a `z.boolean()` in the schema.
- Declaring `accept: 'form'` and then calling the action from JavaScript with a plain object (it must be a `FormData`).

---

## 4. Calling Actions from the Client

Import the generated `actions` object from `astro:actions` in any client code: `<script>` tags, framework islands, or custom elements.

```astro
<button id="add">Add 1 + 2</button>
<output id="out"></output>

<script>
  import { actions } from 'astro:actions';

  document.getElementById('add')!.addEventListener('click', async () => {
    const { data, error } = await actions.add({ a: 1, b: 2 });
    document.getElementById('out')!.textContent = error ? error.message : String(data.sum);
  });
</script>
```

### The result shape

Calling an action never throws for expected failures. It returns:

```ts
type SafeResult<TInput, TOutput> =
  | { data: TOutput; error: undefined }
  | { data: undefined; error: ActionError<TInput> };
```

Always check `error` first. TypeScript narrows `data` accordingly.

### orThrow

If you prefer exceptions (for example inside a try/catch or a data-fetching library), use `.orThrow`:

```ts
import { actions, isActionError } from 'astro:actions';

try {
  const result = await actions.add.orThrow({ a: 1, b: 2 });
  console.log(result.sum);
} catch (e) {
  if (isActionError(e)) console.error(e.code, e.message);
  else throw e;
}
```

### Type safety

The input parameter type comes from the Zod schema (`z.input`), and the return type from the handler. Renaming a field in the schema produces TypeScript errors at every call site. The generated types live in `.astro/actions.d.ts`.

### Calling from a framework island

```tsx
// src/components/LikeButton.tsx (React)
import { actions } from 'astro:actions';
import { useState } from 'react';

export function LikeButton({ postId }: { postId: string }) {
  const [likes, setLikes] = useState<number | null>(null);
  return (
    <button
      onClick={async () => {
        const { data, error } = await actions.like({ postId });
        if (!error) setLikes(data.likes);
      }}
    >
      Like {likes ?? ''}
    </button>
  );
}
```

React 19 also supports actions as form `action` functions; Astro documents using `useActionState` with `withState()` from `@astrojs/react/actions` for that integration (not covered locally).

### Under the hood

`actions.add(...)` sends `POST /_actions/add` with `content-type: application/json`, then deserialises the devalue response. HTTP errors are converted back into `ActionError` objects, so the client sees `error.code` such as `BAD_REQUEST` or `UNAUTHORIZED`.

### Calling actions from a prerendered page

The page itself can be static; the client script talks to the server at runtime. This is the typical pattern for "mostly static page with one dynamic interaction".

### Using the router

With `<ClientRouter />`, remember that bundled scripts run once. Wrap listeners in `astro:page-load` or use a custom element as the view-transition notes explain.

### Common mistakes

- Not checking `error` and reading `data` when it is `undefined`.
- Treating `error.message` as safe to display for server errors; show a friendly message for unexpected failures.
- Calling `actions.something()` during server rendering of a page (use `Astro.callAction`, section 8).

---

## 5. HTML Forms and Progressive Enhancement

Actions with `accept: 'form'` work in a plain `<form>` **with JavaScript disabled**. Set the form's `action` to the action itself:

```astro
---
import { actions } from 'astro:actions';
---
<form method="POST" action={actions.subscribe}>
  <label>Email <input type="email" name="email" required /></label>
  <label>Age <input type="number" name="age" /></label>
  <button>Subscribe</button>
</form>
```

The rendered HTML contains a query-string action URL (real output):

```html
<form method="POST" action="?_action=subscribe"><input name="email"><input name="age"></form>
```

The browser posts the form to the **current page** with `?_action=subscribe`. Astro intercepts the request, runs the action, stores the result, and renders the same page again so you can read it with `Astro.getActionResult()`.

### Reading the result in the page

```astro
---
import { actions, isInputError } from 'astro:actions';

const result = Astro.getActionResult(actions.subscribe);
const errors = isInputError(result?.error) ? result.error.fields : {};
---
<form method="POST" action={actions.subscribe}>
  <input name="email" />
  {errors.email && <p class="error">{errors.email.join(', ')}</p>}
  <input name="age" />
  {errors.age && <p class="error">{errors.age.join(', ')}</p>}
  <button>Subscribe</button>
</form>
{result?.data && <p class="ok">Thanks, {result.data.email}!</p>}
```

Verified results (real, from curl against the built server):

| Submission | Response |
|---|---|
| `email=bad&age=3` | `HTTP/1.1 400 AstroActionInputError`, page re-rendered with `errs={"email":["Invalid email address"],"age":["Too small: expected number to be >=18"]}` and `status=BAD_REQUEST` |
| `email=a@b.co&age=20` | page re-rendered with `result={"ok":true,"email":"a@b.co","age":20}` and no errors |

Note the status text `AstroActionInputError` on the error response: error responses use a 4xx status, so the HTML page is returned with that status, which search engines and proxies see.

### Keeping form values after an error

On the no-JavaScript path the page is re-rendered by Astro after the action consumed the request body, so the submitted values are not available to the page automatically (do not try to re-read `Astro.request.formData()` there). Either enhance with JavaScript so the form is never reloaded, or return the values you need from your own middleware flow with `getActionContext()` (section 9), for example by storing them in the session or a short-lived cookie before calling `next()`.

### Progressive enhancement with JavaScript

You can keep the form working without JavaScript and enhance it with JavaScript:

```astro
<form id="sub" method="POST" action={actions.subscribe}>...</form>

<script>
  import { actions } from 'astro:actions';

  const form = document.getElementById('sub') as HTMLFormElement;
  form.addEventListener('submit', async (e) => {
    e.preventDefault();                                   // JS available: use fetch
    const { data, error } = await actions.subscribe(new FormData(form));
    if (error) { /* show error.message or field errors */ return; }
    form.reset();
    alert(`Subscribed ${data.email}`);
  });
</script>
```

Without JavaScript, the browser posts the form and the page re-renders. With JavaScript, no page reload happens. Because the same action handles both, there is one validation path.

### Using `<ClientRouter />`

Under the view-transition router, form submissions are intercepted automatically and the result page is swapped in, giving a SPA-like feel with zero extra script. Opt out with `data-astro-reload`.

### Several actions on one page

Each `<form>` points at its own action (`action={actions.publish}`, `action={actions.remove}`), and `Astro.getActionResult(actions.publish)` returns only the result of the action that was actually called. Pass identifiers with hidden inputs (`<input type="hidden" name="id" value={post.id} />`). Use `getActionPath(actions.publish)` (exported from `astro:actions`) when you need the action URL as a string.

### Common mistakes

- Putting the action on a form with `method="GET"` (actions need POST).
- Using `action={actions.x}` for an action with `accept: 'json'`. HTML forms cannot send JSON; set `accept: 'form'`.
- Forgetting `name` attributes on inputs.
- Not showing field errors, leaving users with a reloaded page and no explanation.

---

## 6. Handling Validation Errors

There are two families of errors:

| Error | Class | Raised when | Has |
|---|---|---|---|
| Input error | `ActionInputError` | Zod validation fails | `fields`, `issues`, `code: 'BAD_REQUEST'` |
| Action error | `ActionError` | Your handler throws it, or something else maps to a code | `code`, `message`, `status` |

`isInputError(error)` is the type guard that unlocks `error.fields`, typed from your schema:

```ts
const { data, error } = await actions.subscribe(new FormData(form));

if (isInputError(error)) {
  // error.fields.email is string[] | undefined, error.fields.age likewise
  showFieldErrors(error.fields);
} else if (error) {
  // Any other ActionError, e.g. UNAUTHORIZED or a custom error
  showBanner(error.message);
}
```

### Showing errors in a client script

```astro
<form id="f" method="POST" action={actions.subscribe}>
  <input name="email" /><p data-error-for="email"></p>
  <input name="age" /><p data-error-for="age"></p>
  <button>Go</button>
</form>

<script>
  import { actions, isInputError } from 'astro:actions';
  const form = document.getElementById('f') as HTMLFormElement;

  form.addEventListener('submit', async (e) => {
    e.preventDefault();
    form.querySelectorAll('[data-error-for]').forEach((el) => (el.textContent = ''));

    const { error } = await actions.subscribe(new FormData(form));
    if (isInputError(error)) {
      for (const [field, messages] of Object.entries(error.fields)) {
        const el = form.querySelector(`[data-error-for="${field}"]`);
        if (el) el.textContent = (messages as string[]).join(', ');
      }
    }
  });
</script>
```

Use `textContent`, not `innerHTML`, when displaying messages.

### Nested errors and form-level errors

From the runtime source: `fields` is keyed by the **first segment** of each issue's path. For `z.object({ user: z.object({ name: z.string() }) })` an error on `user.name` appears under `fields.user` (its full path stays in `error.issues`). An issue with an empty path (for example a `.refine` on the whole object without `path`) is not placed in `fields` at all, so give refinements a `path` (as the password example does) or read `error.issues` for form-level messages.

### Customising messages

```ts
input: z.object({
  email: z.string({ error: 'Email is required' }).email('Enter a valid email'),
  age: z.coerce.number({ error: 'Age must be a number' }).min(18, 'You must be at least 18'),
}),
```

In Zod 4 the `error` option replaces the older `required_error` and `invalid_type_error`.

### Common mistakes

- Reading `error.fields` without `isInputError`.
- Showing the raw `error.message` of internal failures to users.
- Not distinguishing validation errors (the user can fix) from server errors (they cannot).

---

## 7. ActionError and Error Codes

Throw `ActionError` from a handler to return a controlled failure:

```ts
import { ActionError, defineAction } from 'astro:actions';

secret: defineAction({
  handler: async (_, ctx) => {
    if (!ctx.locals.user) throw new ActionError({ code: 'UNAUTHORIZED' });
    return { user: ctx.locals.user };
  },
}),
```

Real responses from the built server:

| Situation | Response |
|---|---|
| Handler throws `BAD_REQUEST` with a message | `{"type":"AstroActionError","code":"BAD_REQUEST","status":400,"message":"a must be >= 0"}` (HTTP 400) |
| `secret` called while logged out | `{"type":"AstroActionError","code":"UNAUTHORIZED","status":401,"message":""}` (HTTP 401) |
| Content type not accepted | `code: "UNSUPPORTED_MEDIA_TYPE"`, HTTP 415 |
| Action name does not exist | `code: "NOT_FOUND"`, HTTP 404 |
| Body over the size limit (2 MB upload with default limit) | `{"type":"AstroActionError","code":"CONTENT_TOO_LARGE","status":413,"message":"Request body exceeds 1048576 bytes"}` |

Also observed: `GET /_actions/add` is not an action call. It fell through to the normal 404 page.

### Available codes

The `code` values follow HTTP status names: `BAD_REQUEST` (400), `UNAUTHORIZED` (401), `PAYMENT_REQUIRED` (402), `FORBIDDEN` (403), `NOT_FOUND` (404), `METHOD_NOT_ALLOWED` (405), `NOT_ACCEPTABLE`, `REQUEST_TIMEOUT`, `CONFLICT` (409), `GONE`, `LENGTH_REQUIRED`, `PRECONDITION_FAILED`, `CONTENT_TOO_LARGE` (413), `URI_TOO_LONG`, `UNSUPPORTED_MEDIA_TYPE` (415), `UNPROCESSABLE_CONTENT` (422), `LOCKED`, `TOO_EARLY`, `PRECONDITION_REQUIRED`, `TOO_MANY_REQUESTS` (429), `INTERNAL_SERVER_ERROR` (500), `NOT_IMPLEMENTED`, `BAD_GATEWAY`, `SERVICE_UNAVAILABLE` (503), `GATEWAY_TIMEOUT` and several more. The full mapping is exported as `codeToStatusMap` from the actions runtime.

### Unexpected exceptions

If the handler throws something that is not an `ActionError` (a database failure, a bug), the client receives `INTERNAL_SERVER_ERROR` and the real error is logged on the server. Do not rely on error messages from unexpected exceptions for UX; catch known failures and convert them:

```ts
try {
  await db.insert(users).values({ email });
} catch (e) {
  if (isUniqueViolation(e)) {
    throw new ActionError({ code: 'CONFLICT', message: 'That email is already registered.' });
  }
  throw e; // unknown problem, becomes INTERNAL_SERVER_ERROR
}
```

### Checking errors on the client

```ts
const { error } = await actions.secret();
if (error?.code === 'UNAUTHORIZED') location.href = '/login';
if (error?.code === 'TOO_MANY_REQUESTS') showToast('Slow down');
```

### Type guards

| Helper | Use |
|---|---|
| `isActionError(e)` | Narrow unknown caught values (with `orThrow`) to `ActionError` |
| `isInputError(e)` | Narrow to `ActionInputError` with `fields` |

### Common mistakes

- Using `UNAUTHORIZED` for permission failures after login (use `FORBIDDEN`).
- Leaking sensitive details in `message`.
- Catching errors in the handler and returning `{ ok: false }` when an `ActionError` would give the client a typed code.

---

## 8. Calling Actions from the Server

Actions are plain server logic, so you can call them from other server code without HTTP.

### From a page: Astro.callAction

```astro
---
import { actions, isActionError, isInputError } from 'astro:actions';

const ok = await Astro.callAction(actions.add, { a: 2, b: 3 });
const bad = await Astro.callAction(actions.add, { a: -1, b: 3 });

let thrown = '';
try {
  await Astro.callAction(actions.add.orThrow, { a: -1, b: 1 });
} catch (e) {
  thrown = isActionError(e) ? `${e.code}:${e.message}` : 'other';
}
const invalid = await Astro.callAction(actions.user.rename, { name: 'x' });
---
```

Real output from that page:

```json
{
  "ok": { "sum": 5, "rid": "7250800b" },
  "badCode": "BAD_REQUEST",
  "thrown": "BAD_REQUEST:a must be >= 0",
  "invIsInput": true,
  "fields": { "name": ["Too small: expected string to have >=2 characters"] },
  "qs": "?_action=add"
}
```

`callAction` runs validation, the handler and error handling, with the **current request's context** (so `locals`, `cookies` and `session` work). It returns the same `{ data, error }` object, or throws when you pass `.orThrow`.

### In endpoints and middleware

```ts
export const POST: APIRoute = async (context) => {
  const { data, error } = await context.callAction(actions.add, { a: 1, b: 2 });
  if (error) return Response.json({ error: error.code }, { status: error.status });
  return Response.json(data);
};
```

### queryString

`actions.add.queryString` is `?_action=add`. Use it to build custom form URLs or to post forms to another page:

```astro
<form method="POST" action={`/thanks${actions.subscribe.queryString}`}>
```

### Calling the handler logic directly

Because the interesting code often belongs in a plain module, put it in `src/lib/` and call it from both the action and other code:

```ts
// src/lib/newsletter.ts
export async function subscribe(email: string) { /* write to DB */ }

// src/actions/index.ts
subscribe: defineAction({
  accept: 'form',
  input: z.object({ email: z.string().email() }),
  handler: async ({ email }) => { await subscribe(email); return { ok: true }; },
}),
```

### Common mistakes

- Calling `actions.add(...)` (the client form) inside frontmatter. It works only in the browser; on the server use `Astro.callAction`.
- Forgetting that `callAction` inherits the request context.
- Duplicating logic between actions and endpoints rather than sharing library code.

---

## 9. getActionContext and Redirect After Post

When a form action succeeds, the page re-renders at the same URL. If the user refreshes, the browser asks to **resubmit the form**, which repeats the action. The standard fix is **Post/Redirect/Get**: after a successful POST, redirect (303) to a normal page.

Astro lets you do this centrally in middleware using `getActionContext()`:

```ts
// src/middleware.ts
import { defineMiddleware, sequence } from 'astro:middleware';
import { getActionContext } from 'astro:actions';

const prg = defineMiddleware(async (context, next) => {
  const { action, setActionResult, serializeActionResult } = getActionContext(context);

  if (action?.calledFrom === 'form') {
    const result = await action.handler();                       // run the action ourselves
    setActionResult(action.name, serializeActionResult(result)); // make it visible to the page

    if (!result.error) {
      context.cookies.set('flash', 'saved', { path: '/' });
      return context.redirect(context.url.pathname, 303);        // PRG on success
    }
  }
  return next();
});

export const onRequest = sequence(prg);
```

Real behaviour:

```text
POST /contact?_action=subscribe  (valid data)
  -> HTTP/1.1 303 See Other
     location: /contact
     set-cookie: flash=saved; Path=/

POST /contact?_action=subscribe  (invalid data)
  -> HTTP/1.1 400 AstroActionInputError, page re-rendered with field errors
```

On success the browser follows the redirect and shows a clean URL; on failure the page is re-rendered with errors and the form data still in the request.

### What `getActionContext` returns

| Property | Meaning |
|---|---|
| `action` | `undefined` for normal requests; otherwise `{ calledFrom: 'rpc' or 'form', name, handler }` |
| `action.handler()` | Runs the action and returns a `SafeResult` |
| `setActionResult(name, serialized)` | Makes the result available to `Astro.getActionResult()` (disables Astro's default result handling) |
| `serializeActionResult(result)` | Serialise a result for storage |
| `deserializeActionResult(serialized)` | The reverse, for results stored elsewhere |

### Preserving results across the redirect

After the redirect the success data is gone unless you stored it. Common storage choices:

| Storage | When |
|---|---|
| A short-lived cookie (as above: a flash message) | Small messages |
| The session (`context.session?.set('flash', ...)`) | Larger or private data |
| A query string (`/thanks?ok=1`) | Safe, simple flags |

Reading a flash:

```astro
---
const flash = Astro.cookies.get('flash')?.value;
if (flash) Astro.cookies.delete('flash', { path: '/' });
---
{flash && <p class="notice">Saved!</p>}
```

### Redirecting inside the action

Handlers cannot return a redirect, but you can redirect from the client after `actions.x()` succeeds with `navigate('/thanks')` (from `astro:transitions/client`) or `location.href`. For plain HTML forms, use the middleware approach above.

### Common mistakes

- Using 302 instead of 303 after a POST.
- Forgetting to call `setActionResult` when you run `action.handler()` yourself, so `Astro.getActionResult()` is empty.
- Setting the flash cookie on the redirect response and then caching the page in a shared cache.

---

## 10. Context Cookies Sessions and Authentication

The handler's second argument gives the request context, so actions can read the logged-in user and change cookies.

```ts
user: {
  rename: defineAction({
    input: z.object({ name: z.string().min(2) }),
    handler: async ({ name }, ctx) => {
      ctx.cookies.set('display', name, { path: '/' });
      return { name };
    },
  }),
},
```

Real result of `POST /_actions/user.rename` with `{"name":"Zoe"}`: `HTTP/1.1 200 OK` and `set-cookie: display=Zoe; Path=/`. Cookies set through `ctx.cookies` are attached to the response.

### Authentication

Middleware typically authenticates the request and fills `locals.user`; actions then **authorise**:

```ts
function requireUser(ctx: ActionAPIContext) {
  if (!ctx.locals.user) throw new ActionError({ code: 'UNAUTHORIZED' });
  return ctx.locals.user;
}

deletePost: defineAction({
  input: z.object({ id: z.string() }),
  handler: async ({ id }, ctx) => {
    const user = requireUser(ctx);
    const post = await db.posts.find(id);
    if (!post) throw new ActionError({ code: 'NOT_FOUND' });
    if (post.authorId !== user.id && user.role !== 'admin') {
      throw new ActionError({ code: 'FORBIDDEN' });
    }
    await db.posts.delete(id);
    return { deleted: id };
  },
}),
```

Real result for an unauthenticated call to an action that checks `locals.user`: `401` with `{"type":"AstroActionError","code":"UNAUTHORIZED",...}`.

**Never rely on hiding a button.** Every action is a public HTTP endpoint; check permissions inside every handler (or a shared wrapper).

### Wrapper pattern for repeated checks

```ts
import { defineAction, type ActionAPIContext } from 'astro:actions';

type Handler<I, O> = (input: I, ctx: ActionAPIContext & { user: User }) => Promise<O>;

export function authedAction<S extends z.ZodType, O>(input: S, handler: Handler<z.infer<S>, O>) {
  return defineAction({
    input,
    handler: async (data, ctx) => {
      if (!ctx.locals.user) throw new ActionError({ code: 'UNAUTHORIZED' });
      return handler(data, { ...ctx, user: ctx.locals.user });
    },
  });
}
```

### Sessions in actions

```ts
addToCart: defineAction({
  input: z.object({ sku: z.string() }),
  handler: async ({ sku }, ctx) => {
    const cart = (await ctx.session?.get('cart')) ?? [];
    cart.push(sku);
    ctx.session?.set('cart', cart);
    return { count: cart.length };
  },
}),
```

Remember to declare `cart` in `App.SessionData` for typing.

### Common mistakes

- Checking authentication only in the page and not in the action.
- Trusting a `userId` sent in the input. Take the user from `locals`/session.
- Returning internal records (password hashes, internal ids) from handlers.

---

## 11. File Uploads

Use `accept: 'form'` and `z.instanceof(File)`:

```ts
upload: defineAction({
  accept: 'form',
  input: z.object({
    file: z
      .instanceof(File)
      .refine((f) => f.size <= 5 * 1024 * 1024, 'Max 5 MB')
      .refine((f) => ['image/png', 'image/jpeg'].includes(f.type), 'Only PNG or JPEG'),
    caption: z.string().max(140).optional(),
  }),
  handler: async ({ file, caption }) => ({ name: file.name, size: file.size, caption }),
}),
```

```astro
<form method="POST" enctype="multipart/form-data" action={actions.upload}>
  <input type="file" name="file" accept="image/png,image/jpeg" required />
  <input name="caption" />
  <button>Upload</button>
</form>
```

`enctype="multipart/form-data"` is required for file inputs.

Real result of uploading a 6-byte file with curl:

```text
POST /_actions/upload (multipart, file f.txt)
[{"name":1,"size":2},"f.txt",6]
```

That is the devalue encoding of `{ name: "f.txt", size: 6 }`.

### Size limits (verified)

| Upload | Result |
|---|---|
| 500,000 bytes | `200`, `[{"name":1,"size":2},"med.bin",500000]` |
| 2,000,000 bytes (default limit) | `413`, `{"type":"AstroActionError","code":"CONTENT_TOO_LARGE","status":413,"message":"Request body exceeds 1048576 bytes"}` |

The default action body limit is 1 MB (`security.actionBodySizeLimit`, 5.18.0). Raise it intentionally:

```js
export default defineConfig({
  security: { actionBodySizeLimit: 10 * 1024 * 1024 }, // 10 MB
});
```

The Node adapter has its own `bodySizeLimit` (1 GB default) and platforms impose limits too (serverless request body caps are often a few MB). Keep Zod's `.refine` for a friendly message and the config for hard protection.

### Where to put the file

| Strategy | Notes |
|---|---|
| Object storage (S3, R2, GCS) | Read `await file.arrayBuffer()` and upload, or return a presigned URL (below) |
| Database blob | Small files only |
| Local disk | Only on a single long-running server with persistent storage, not serverless |

```ts
const bytes = new Uint8Array(await file.arrayBuffer());
await s3.send(new PutObjectCommand({ Bucket, Key: `uploads/${crypto.randomUUID()}`, Body: bytes, ContentType: file.type }));
```

### Presigned uploads for big files

For files over a few MB, do not pass them through the action. Use two steps: an action returns a short-lived **presigned URL** (after checking auth and the declared size and type), and the browser uploads directly to storage. Then a second action records the metadata.

### Validate files seriously

- Never trust `file.name` or `file.type` (clients control them). Generate your own key and sniff magic bytes if the content matters.
- Limit size and count of files.
- Scan or re-encode images if you display them to others (the image pipeline can re-encode).

### Common mistakes

- Missing `enctype`, so the file arrives as a name string and validation fails.
- Forgetting that the default limit is 1 MB.
- Storing uploads in `public/` on a serverless host.

---

## 12. Validation Patterns

### Reuse schemas between client and server

Export schemas from a shared module so the browser can validate before submitting:

```ts
// src/lib/schemas.ts
import { z } from 'astro/zod';

export const commentSchema = z.object({
  postId: z.string().uuid(),
  body: z.string().trim().min(3, 'Too short').max(2000),
});
```

```ts
// src/actions/index.ts
import { commentSchema } from '../lib/schemas';
addComment: defineAction({ input: commentSchema, handler: async (c, ctx) => { /* ... */ } }),
```

```astro
<script>
  import { commentSchema } from '../lib/schemas';
  // quick client-side feedback; the server still validates
  const r = commentSchema.safeParse({ postId, body });
</script>
```

Client validation is only a convenience; the server schema is the real gate.

### Transforms and defaults

```ts
input: z.object({
  page: z.coerce.number().int().min(1).default(1),
  tags: z.string().transform((s) => s.split(',').map((t) => t.trim()).filter(Boolean)),
  date: z.coerce.date(),
}),
```

### Unions and variants

```ts
input: z.discriminatedUnion('kind', [
  z.object({ kind: z.literal('email'), address: z.string().email() }),
  z.object({ kind: z.literal('sms'), phone: z.string().regex(/^\+\d{8,15}$/) }),
]),
```

### Business rules in the handler

Zod checks **shape**; the handler checks **state**:

```ts
handler: async ({ couponCode }, ctx) => {
  const coupon = await db.coupons.find(couponCode);
  if (!coupon || coupon.expiresAt < new Date()) {
    throw new ActionError({ code: 'BAD_REQUEST', message: 'This coupon is invalid or expired.' });
  }
  ...
}
```

### Idempotency and double submits

Disable the submit button while a request is in flight, and make the server side idempotent for operations that matter (payments): accept an idempotency key (a UUID generated when the form renders) and store it.

### Rate limiting

Return `TOO_MANY_REQUESTS` when a limit is hit. A sliding window per IP or user can live in a KV store or Redis. An in-memory `Map` works for a single Node process only (see the middleware notes for the basics).

```ts
const hits = new Map<string, number[]>();
function limited(key: string, max = 5, windowMs = 60_000) {
  const now = Date.now();
  const recent = (hits.get(key) ?? []).filter((t) => now - t < windowMs);
  recent.push(now);
  hits.set(key, recent);
  return recent.length > max;
}
// in a handler:
if (limited(ctx.clientAddress)) throw new ActionError({ code: 'TOO_MANY_REQUESTS' });
```

### Honeypot and CAPTCHA

For public forms, add a hidden field that real users leave empty and reject non-empty values, or verify a CAPTCHA token (Turnstile, hCaptcha) inside the handler with a secret from `astro:env/server`.

### Common mistakes

- Trusting client validation.
- Putting business-rule checks in Zod (hard to test, and cannot access the database).
- Double-submitted payments because the button stayed enabled.

---

## 13. Security CSRF and Origin Checks

### Built-in CSRF protection

For on-demand routes, Astro checks that form-like POST requests come from the same origin (`security.checkOrigin`, default `true`). Actions go through the same check. From the real source, the rule is:

- Applies to unsafe methods (`POST`, `PUT`, `PATCH`, `DELETE`) with `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain` content types, or no content type.
- If `Sec-Fetch-Site` is `same-origin` or `none` it passes; any other value is blocked.
- Otherwise, if `Origin` differs from the request origin it is blocked; with neither header it passes.

Verified results:

| Request | Result |
|---|---|
| Form POST to an action with `Sec-Fetch-Site: cross-site` | `403 Cross-site POST form submissions are forbidden` |
| Form POST to a route with `Origin: http://evil.com` | `403` |
| JSON action call (`application/json`) with `Origin: http://evil.com` and `Sec-Fetch-Site: cross-site` | **`200`**: JSON requests are not subject to the check |

The last row is by design: a cross-site page cannot send `application/json` without a CORS preflight, and your server does not answer preflights with permissive headers. But it means **JSON actions rely on CORS, not on `checkOrigin`**. Keep these rules:

1. Never add `Access-Control-Allow-Origin: *` with credentials to action routes or your whole site.
2. Authenticate with cookies set `SameSite=Lax` (or `Strict`) and `HttpOnly`; this blocks cross-site cookie sending on most requests.
3. For extra safety on state-changing JSON calls, verify a custom header or token in middleware.

The source includes a note that checking every unsafe request regardless of content type is planned for Astro 8.

### Host configuration behind proxies

`checkOrigin` compares against **Astro's idea of the site origin**. In the scratch server it was `http://localhost:4402`, so a form with `Origin: http://127.0.0.1:4402` was rejected. If every legitimate form fails behind a proxy, configure `security.allowedDomains` with your public hostname(s) and forward the host headers (see the SSR notes).

### Other limits and protections

| Protection | Setting |
|---|---|
| Body size | `security.actionBodySizeLimit` (default 1 MB) |
| Auth | Check in every handler |
| Input | Zod schemas with max lengths and strict objects (`z.strictObject`) |
| Output | Return only needed fields |
| Errors | Do not echo internal messages |
| Logging | Log `ctx.clientAddress` and user id for audits, never passwords |

### Do not disable `checkOrigin`

Turning it off removes CSRF protection for forms. Fix host configuration instead.

### Common mistakes

- Assuming JSON actions are protected by `checkOrigin`.
- Trusting `Origin` headers set by non-browser clients (they can be forged, which is fine for CSRF because forging needs the victim's cookies, but not fine for authorisation).
- Using GET for state-changing operations.

---

## 14. Actions vs API Endpoints

| Aspect | Action | Endpoint (`src/pages/api/*.ts`) |
|---|---|---|
| URL | `/_actions/<name>` (internal) | Any URL you choose |
| Methods | POST only | Any |
| Input validation | Built in (Zod) | Manual |
| Client function | Generated, typed | Manual `fetch` |
| Error format | `ActionError` with codes | Anything |
| Works without JS in HTML forms | Yes (`action={actions.x}`) | Yes, but manual parsing and result display |
| Result format | devalue (rich types) | Whatever you return |
| Third-party consumers | Not intended | Yes |
| Webhooks, OAuth callbacks, file downloads, streams | No | Yes |
| Caching | POST, so no | GET endpoints can be cached |

### Rules of thumb

- **Your own UI mutates data:** action.
- **Anything external calls you** (Stripe webhooks, mobile apps, other servers): endpoint.
- **Reads that should be cacheable and linkable:** page or GET endpoint.
- **Non-JSON responses** (CSV, images, redirects to third parties): endpoint.

### Using both

Share the logic in `src/lib/` and expose it twice if needed:

```ts
// src/lib/orders.ts
export async function createOrder(userId: string, items: Item[]) { /* ... */ }

// action for the UI
checkout: defineAction({ input: orderSchema, handler: (i, ctx) => createOrder(ctx.locals.user!.id, i.items) }),

// endpoint for partners
// src/pages/api/v1/orders.ts: POST with API key auth calls createOrder(...)
```

### When not to use actions

- Pure read-only data for a page: fetch in the frontmatter.
- Fire-and-forget analytics: a tiny endpoint (or `navigator.sendBeacon`).
- Public API contracts: endpoints with versioned URLs.

---

## 15. Organising Actions in Larger Apps

### Nested groups

```ts
// src/actions/index.ts
import { user } from './user';
import { cart } from './cart';
import { admin } from './admin';

export const server = { user, cart, admin };
```

```ts
// src/actions/user.ts
import { defineAction } from 'astro:actions';
import { z } from 'astro/zod';

export const user = {
  rename: defineAction({
    input: z.object({ name: z.string().min(2) }),
    handler: async ({ name }) => ({ name }),
  }),
};
```

Nested actions are called as `actions.user.rename(...)` and reached at `/_actions/user.rename` (verified: the nested action returned `200` and set the cookie).

### Folder layout

```text
src/
  actions/
    index.ts          exports server = { user, cart, admin }
    user.ts
    cart.ts
    admin.ts
    guards.ts         requireUser(), requireAdmin()
  lib/
    schemas.ts        shared Zod schemas
    db.ts             server-only
  middleware.ts       authenticates, fills locals.user
```

### Testing

Unit test the handlers' logic (the `src/lib` functions) with Vitest. For integration, build the app and call `/_actions/<name>` with `fetch` or curl, as done in these notes. Astro also exposes a Container API for rendering components in tests (not needed for actions).

### Observability

Log failures with the action name and user id in a wrapper (`defineAction` is a normal function, so a thin helper can add logging, timing and auth in one place).

### Typing the context

`ActionAPIContext` (exported as a type from `astro:actions`) is the type of the second argument; use it for helpers shared by several actions.

### Checklist for each new action

1. Does it need authentication or authorisation? Check in the handler.
2. Are all inputs constrained (lengths, ranges, enums)?
3. Is the response limited to safe fields?
4. Are expected failures mapped to `ActionError` codes?
5. Is there a fallback when JavaScript is off (for forms)?
6. Is the body-size limit correct for the use case?
7. Does it need rate limiting?

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Define | `export const server = { name: defineAction({ input, handler }) }` in `src/actions/index.ts` |
| Zod import | `import { z } from 'astro/zod'` |
| Form action | `accept: 'form'`, `<form method="POST" action={actions.name}>` |
| JSON action (default) | `accept` omitted or `'json'` |
| Client call | `const { data, error } = await actions.name(input)` |
| Throw-style call | `await actions.name.orThrow(input)` |
| Validation errors | `isInputError(error)` then `error.fields` |
| Any action error | `isActionError(e)`, `error.code`, `error.message` |
| Throw from handler | `throw new ActionError({ code: 'UNAUTHORIZED', message })` |
| Server call | `await Astro.callAction(actions.name, input)` or `context.callAction` |
| Result in page | `Astro.getActionResult(actions.name)` |
| Post/Redirect/Get | middleware with `getActionContext`, `setActionResult`, `serializeActionResult`, `redirect(url, 303)` |
| Context in handler | second argument: `locals`, `cookies`, `session`, `request`, `clientAddress` |
| Upload | `accept: 'form'`, `z.instanceof(File)`, `enctype="multipart/form-data"` |
| Body limit | `security: { actionBodySizeLimit: bytes }` (default 1 MB) |
| Origin check | `security.checkOrigin` (default true; form-like POSTs only) |
| Query string of an action | `actions.name.queryString` gives `?_action=name` |
| Nested | `server = { user: { rename } }` becomes `actions.user.rename`, `/_actions/user.rename` |

| Real response | Meaning |
|---|---|
| `200` `application/json+devalue` | Success |
| `400` `AstroActionInputError` with `fields` | Zod validation failed |
| `401` `UNAUTHORIZED` | Handler rejected the user |
| `404` `NOT_FOUND` | Unknown action |
| `413` `CONTENT_TOO_LARGE` | Over `actionBodySizeLimit` |
| `415` `UNSUPPORTED_MEDIA_TYPE` | Wrong content type for the action's `accept` |
| `403` plain text | `checkOrigin` rejected a cross-site form post |

---

## Practice Questions

**1. Where do you define actions, what must you export, and how do the generated endpoints look?**

<details>
<summary>Answer</summary>

In `src/actions/index.ts`, exporting an object named `server` whose properties are `defineAction()` results (nesting is allowed). Astro exposes each at `POST /_actions/<name>` (nested names use dots, such as `/_actions/user.rename`) and generates a typed `actions` client in `astro:actions`. Actions require on-demand rendering (an adapter), and success responses use `application/json+devalue`.
</details>

**2. What is the difference between `accept: 'json'` and `accept: 'form'`, and what happens if the wrong content type is sent?**

<details>
<summary>Answer</summary>

`'json'` (default) expects a JSON body and is called from JavaScript with a plain object. `'form'` expects `FormData` (multipart or urlencoded), is what an HTML `<form action={actions.x}>` sends, and requires an object-like schema; numbers need `z.coerce.number()` and files use `z.instanceof(File)`. A mismatched content type returns `415 UNSUPPORTED_MEDIA_TYPE` (verified with `text/plain`), and an empty JSON body fails validation with `AstroActionInputError`.
</details>

**3. How do you display per-field validation errors both for a no-JavaScript form and for a scripted form?**

<details>
<summary>Answer</summary>

No JavaScript: the browser posts to `?_action=name` on the current page, Astro runs the action and re-renders the page (status 400 on error); the page calls `Astro.getActionResult(actions.name)` and, if `isInputError(result?.error)`, shows `result.error.fields.email` and so on. Scripted: `const { data, error } = await actions.name(new FormData(form))`, then `isInputError(error)` gives typed `error.fields` to render, with `textContent` rather than `innerHTML`. The same action and schema serve both paths.
</details>

**4. What is the difference between `actions.add(...)`, `actions.add.orThrow(...)` and `Astro.callAction(actions.add, ...)`?**

<details>
<summary>Answer</summary>

`actions.add(input)` (client side) never throws for expected failures and returns `{ data, error }`. `.orThrow` returns the data directly and throws an `ActionError` (use `isActionError` in the catch). `Astro.callAction` (or `context.callAction`) is the server-side equivalent that runs validation and the handler in the current request context and returns the same result object (also accepting `.orThrow`); the scratch page showed `ok.sum = 5`, `badCode = BAD_REQUEST` and `invIsInput = true`.
</details>

**5. After a successful form action the user refreshes and the browser asks to resubmit. How do you fix this?**

<details>
<summary>Answer</summary>

Use Post/Redirect/Get in middleware. Call `getActionContext(context)`; when `action?.calledFrom === 'form'`, run `await action.handler()`, pass the result to `setActionResult(action.name, serializeActionResult(result))` so `Astro.getActionResult()` still works, and on success return `context.redirect(url, 303)`; on error call `next()` to re-render with errors. Store any success message in a flash cookie, the session or the query string, since the result is gone after the redirect.
</details>

**6. A handler needs to reject unauthenticated users and users who lack permission. Which codes do you use and where do you get the user?**

<details>
<summary>Answer</summary>

Authenticate in middleware (fill `context.locals.user` from a session or token) and read it in the handler through `ctx.locals`. Throw `new ActionError({ code: 'UNAUTHORIZED' })` when there is no user (401, verified) and `FORBIDDEN` when the user lacks permission. Never take the user id from the action input, and check permissions inside every action, because each action is a public HTTP endpoint that anyone can call without your UI.
</details>

**7. What limits and checks apply to file uploads through actions?**

<details>
<summary>Answer</summary>

Use `accept: 'form'`, `z.instanceof(File)` with `.refine` for size and MIME type, and `enctype="multipart/form-data"` on the form. The request body is capped by `security.actionBodySizeLimit` (default 1 MB): a 2 MB upload returned `413 CONTENT_TOO_LARGE` with `Request body exceeds 1048576 bytes`, while 500 KB succeeded. Raise it deliberately, and for large files return a presigned URL so the browser uploads directly to object storage. Never trust the client file name or type, and do not store uploads on ephemeral serverless disks.
</details>

**8. Does `security.checkOrigin` protect JSON actions? Explain what protects them.**

<details>
<summary>Answer</summary>

No. The check applies to unsafe requests with form-like content types (urlencoded, multipart, text/plain) or none; JSON requests are skipped, and the scratch server returned 200 for a JSON action call carrying `Origin: http://evil.com`. They are protected because browsers must send a CORS preflight for `application/json` cross-site requests, which your server does not approve, and because auth cookies should be `SameSite=Lax` or `Strict`. Do not add permissive CORS headers, consider an additional token or custom header for sensitive JSON actions, and note that form posts are still checked (a form with `Sec-Fetch-Site: cross-site` got 403).
</details>

**9. When should you use an API endpoint instead of an action?**

<details>
<summary>Answer</summary>

When something outside your own pages must call it or when the response is not a typed JSON result: webhooks, OAuth callbacks, public or versioned APIs, mobile clients, file downloads, streaming, redirects to third parties, or cacheable GET reads. Actions are internal POST-only RPC with built-in validation, typed client calls, `ActionError` codes and HTML form support. Share the business logic in `src/lib` so both can call it.
</details>

**10. Why might every form submission return `403 Cross-site POST form submissions are forbidden` only in production?**

<details>
<summary>Answer</summary>

Because `checkOrigin` compares the browser's `Origin` or `Sec-Fetch-Site` with the origin Astro believes it is serving, and behind a proxy, CDN or alias that origin can differ (in the scratch run Astro reported `http://localhost:4402`, so `Origin: http://127.0.0.1:4402` was rejected while `http://localhost:4402` was accepted). Fix it by setting `security.allowedDomains` to your public hostnames and having the proxy forward the host and protocol headers. Disabling `checkOrigin` would remove CSRF protection and is the wrong fix.
</details>
