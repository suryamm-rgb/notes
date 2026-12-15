# Next.js Server Actions and Forms

### Concepts explained step by step, from the basics to advanced

---

> Target: Next.js 15 App Router, React 19, TypeScript. Server Actions are async functions that run on the server and can be called from forms or event handlers on the client.

## Table of Contents

1. [What Server Actions Are](#1-what-server-actions-are)
2. [The use server Directive](#2-the-use-server-directive)
3. [Forms with the action Prop](#3-forms-with-the-action-prop)
4. [Reading FormData](#4-reading-formdata)
5. [Calling Actions from Client Components](#5-calling-actions-from-client-components)
6. [Pending State with useFormStatus](#6-pending-state-with-useformstatus)
7. [Returning State with useActionState](#7-returning-state-with-useactionstate)
8. [Optimistic Updates with useOptimistic](#8-optimistic-updates-with-useoptimistic)
9. [Validation with Zod](#9-validation-with-zod)
10. [Revalidating After a Mutation](#10-revalidating-after-a-mutation)
11. [redirect and Navigation](#11-redirect-and-navigation)
12. [Binding Extra Arguments](#12-binding-extra-arguments)
13. [Cookies and Headers in Actions](#13-cookies-and-headers-in-actions)
14. [Security and Authorization in Actions](#14-security-and-authorization-in-actions)
15. [Progressive Enhancement](#15-progressive-enhancement)
16. [File Upload](#16-file-upload)
17. [Error Handling Patterns](#17-error-handling-patterns)
18. [Behind the Scenes](#18-behind-the-scenes)
19. [Limitations and Best Practices](#19-limitations-and-best-practices)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. What Server Actions Are

A **Server Action** is an asynchronous function marked to run only on the server. You call it like a normal function (or pass it to a form), and Next.js turns the call into an HTTP `POST` request behind the scenes. You write no API route, no `fetch`, no serialization code.

Typical uses: create, update and delete records, send email, handle form submissions, set cookies and sign in or out.

Not suited for: fetching data to render (use Server Components), public APIs for third parties (use Route Handlers), or webhooks.

## 2. The use server Directive

Two ways to define an action.

### Inline, inside a Server Component

```tsx
// app/notes/page.tsx
import { db } from "@/lib/db";
import { revalidatePath } from "next/cache";

export default function Page() {
  async function createNote(formData: FormData) {
    "use server";
    const text = String(formData.get("text") ?? "");
    await db.note.create({ data: { text } });
    revalidatePath("/notes");
  }

  return (
    <form action={createNote}>
      <input name="text" />
      <button type="submit">Add</button>
    </form>
  );
}
```

### In a separate file (needed for Client Components)

```ts
// app/actions.ts
"use server";

import { db } from "@/lib/db";
import { revalidatePath } from "next/cache";

export async function createNote(formData: FormData) {
  const text = String(formData.get("text") ?? "");
  await db.note.create({ data: { text } });
  revalidatePath("/notes");
}

export async function deleteNote(id: string) {
  await db.note.delete({ where: { id } });
  revalidatePath("/notes");
}
```

With `"use server"` at the top of a file, **every exported function** is a Server Action and becomes a public endpoint. Only export functions that you intend to expose; all exports must be async.

Client Components cannot define inline actions, they must import them from a `"use server"` file.

## 3. Forms with the action Prop

React 19 extends `<form>` so `action` can be a function, not only a URL string. Next.js extends this to run it on the server.

```tsx
import { createNote } from "./actions";

export default function NewNote() {
  return (
    <form action={createNote}>
      <label>
        Note
        <input name="text" required />
      </label>
      <button type="submit">Save</button>
    </form>
  );
}
```

What happens on submit:

1. The browser (or React) collects the form fields into a `FormData` object.
2. A `POST` request is sent to the current page URL with a special header identifying the action.
3. The server executes `createNote(formData)`.
4. If it called `revalidatePath` or `revalidateTag`, the server sends back the updated UI in the same response, and the client applies it without a full reload.

After the action finishes React also resets uncontrolled form fields automatically (React 19 behaviour for function actions).

You can also use `formAction` on individual buttons to give one form several actions:

```tsx
<form>
  <input name="title" />
  <button formAction={saveDraft}>Save draft</button>
  <button formAction={publish}>Publish</button>
</form>
```

## 4. Reading FormData

`FormData` values are `FormDataEntryValue` (string or File), so convert them:

```ts
"use server";

export async function signup(formData: FormData) {
  const email = formData.get("email");          // string | File | null
  const age = Number(formData.get("age"));
  const tags = formData.getAll("tags");         // multiple values
  const all = Object.fromEntries(formData);     // plain object

  if (typeof email !== "string") throw new Error("Invalid email");
}
```

Notes:

- Next.js adds internal fields starting with `$ACTION_`. `Object.fromEntries(formData)` includes them, so with validation libraries in strict mode you may prefer to pick fields explicitly.
- Checkboxes are present only when checked (value `"on"` by default).

## 5. Calling Actions from Client Components

You can call actions from event handlers, effects, or any client code.

```tsx
"use client";

import { useTransition } from "react";
import { deleteNote } from "./actions";

export function DeleteButton({ id }: { id: string }) {
  const [isPending, startTransition] = useTransition();

  return (
    <button
      disabled={isPending}
      onClick={() => startTransition(async () => { await deleteNote(id); })}
    >
      {isPending ? "Deleting..." : "Delete"}
    </button>
  );
}
```

`startTransition` (React 19 allows async functions in it) keeps the UI responsive and gives you `isPending`.

Server Actions are executed **sequentially** per client: Next.js queues them so one finishes before the next starts. If you need parallel reads, use Server Components or Route Handlers, not actions.

## 6. Pending State with useFormStatus

`useFormStatus` (from `react-dom`) reads the status of the **parent** `<form>`. It must be called from a component rendered **inside** the form.

```tsx
"use client";

import { useFormStatus } from "react-dom";

export function SubmitButton({ label = "Save" }: { label?: string }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending} aria-disabled={pending}>
      {pending ? "Saving..." : label}
    </button>
  );
}
```

```tsx
import { createNote } from "./actions";
import { SubmitButton } from "./SubmitButton";

export default function Page() {
  return (
    <form action={createNote}>
      <input name="text" />
      <SubmitButton />
    </form>
  );
}
```

The returned object also has `data` (the FormData being submitted), `method` and `action`.

Common mistake: calling `useFormStatus` in the same component that renders the `<form>`; it will always report `pending: false` because it only sees a parent form.

## 7. Returning State with useActionState

`useActionState` (React 19, imported from `react`; it replaces the older `useFormState` from `react-dom`) lets an action return a value, such as validation errors or a success message, and re-renders the form with it.

```ts
// app/signup/actions.ts
"use server";

export type SignupState = {
  message: string;
  errors?: { email?: string[]; password?: string[] };
};

export async function signup(prevState: SignupState, formData: FormData): Promise<SignupState> {
  const email = String(formData.get("email") ?? "");
  if (!email.includes("@")) {
    return { message: "Please fix the errors", errors: { email: ["Invalid email"] } };
  }
  // ...create the user
  return { message: "Account created" };
}
```

```tsx
// app/signup/form.tsx
"use client";

import { useActionState } from "react";
import { signup, type SignupState } from "./actions";

const initialState: SignupState = { message: "" };

export function SignupForm() {
  const [state, formAction, isPending] = useActionState(signup, initialState);

  return (
    <form action={formAction}>
      <input name="email" type="email" aria-describedby="email-error" />
      <p id="email-error" aria-live="polite">{state.errors?.email?.[0]}</p>

      <button disabled={isPending}>{isPending ? "Creating..." : "Sign up"}</button>
      <p aria-live="polite">{state.message}</p>
    </form>
  );
}
```

Points to note:

- The action receives the **previous state first**, then the `FormData`.
- It returns `[state, formAction, isPending]`: pass `formAction` to `<form action>`.
- Because `isPending` comes directly from the hook, you often do not need `useFormStatus` for the main submit button.
- Keep the returned state **serializable**: no class instances or functions.
- React 19 resets uncontrolled inputs after a successful action. To keep what the user typed after a validation error, return the submitted values in state and use `defaultValue`:

```tsx
<input name="email" defaultValue={state.values?.email} />
```

An optional third argument to `useActionState` is a **permalink** URL used for progressive enhancement (section 15).

## 8. Optimistic Updates with useOptimistic

Show the expected result immediately, then reconcile with the server's truth.

```tsx
"use client";

import { useOptimistic, useRef } from "react";
import { addTodo } from "./actions";

type Todo = { id: string; title: string; sending?: boolean };

export function Todos({ todos }: { todos: Todo[] }) {
  const formRef = useRef<HTMLFormElement>(null);

  const [optimisticTodos, addOptimistic] = useOptimistic(
    todos,
    (current: Todo[], newTitle: string): Todo[] => [
      ...current,
      { id: crypto.randomUUID(), title: newTitle, sending: true },
    ]
  );

  async function action(formData: FormData) {
    const title = String(formData.get("title"));
    addOptimistic(title);          // instant UI update
    formRef.current?.reset();
    await addTodo(title);          // real work; revalidatePath refreshes `todos`
  }

  return (
    <>
      <ul>
        {optimisticTodos.map((t) => (
          <li key={t.id} style={{ opacity: t.sending ? 0.5 : 1 }}>{t.title}</li>
        ))}
      </ul>
      <form ref={formRef} action={action}>
        <input name="title" />
        <button>Add</button>
      </form>
    </>
  );
}
```

How it works: `useOptimistic(state, reducer)` returns a copy of the state with optimistic changes applied while an async action is in progress. When the action completes (and the real `todos` prop updates after revalidation), the optimistic layer is discarded. If the action throws, the optimistic change disappears too, so the UI rolls back automatically.

`addOptimistic` must be called inside an action or a transition.

## 9. Validation with Zod

**Never trust client-side validation alone.** The action is a public endpoint; anyone can send arbitrary data. Validate on the server with a schema library such as Zod.

```bash
npm i zod
```

```ts
// app/posts/actions.ts
"use server";

import { z } from "zod";
import { revalidatePath } from "next/cache";
import { db } from "@/lib/db";

const PostSchema = z.object({
  title: z.string().trim().min(3, "Title must be at least 3 characters").max(100),
  content: z.string().trim().min(10, "Content is too short"),
  published: z.coerce.boolean().default(false),
});

export type PostState = {
  ok: boolean;
  message?: string;
  errors?: Record<string, string[] | undefined>;
  values?: { title?: string; content?: string };
};

export async function createPost(_prev: PostState, formData: FormData): Promise<PostState> {
  const raw = {
    title: formData.get("title"),
    content: formData.get("content"),
    published: formData.get("published") === "on",
  };

  const parsed = PostSchema.safeParse(raw);

  if (!parsed.success) {
    return {
      ok: false,
      message: "Validation failed",
      errors: parsed.error.flatten().fieldErrors,
      values: { title: String(raw.title ?? ""), content: String(raw.content ?? "") },
    };
  }

  await db.post.create({ data: parsed.data });
  revalidatePath("/posts");
  return { ok: true, message: "Post created" };
}
```

Notes:

- `safeParse` does not throw; it returns `{ success, data | error }`.
- `error.flatten().fieldErrors` gives `{ title: ["..."], content: ["..."] }`, ideal for rendering next to fields. (In Zod 4 you can also use `z.flattenError(error)`; both patterns exist, check your installed version.)
- `z.coerce.number()` converts the string `"42"` to a number. Be careful with `z.coerce.boolean()`: any non-empty string, including `"false"`, becomes `true`. For checkboxes compare to `"on"` explicitly.
- Share the same schema with the client form for instant feedback, but still re-validate on the server.
- Validate **all** inputs, including ids passed as bound arguments.

Rendering errors:

```tsx
"use client";
import { useActionState } from "react";
import { createPost, type PostState } from "./actions";

export function PostForm() {
  const [state, action, pending] = useActionState<PostState, FormData>(createPost, { ok: false });

  return (
    <form action={action}>
      <input name="title" defaultValue={state.values?.title} />
      {state.errors?.title && <p role="alert">{state.errors.title[0]}</p>}

      <textarea name="content" defaultValue={state.values?.content} />
      {state.errors?.content && <p role="alert">{state.errors.content[0]}</p>}

      <label><input type="checkbox" name="published" /> Publish</label>
      <button disabled={pending}>Create</button>
      {state.message && <p aria-live="polite">{state.message}</p>}
    </form>
  );
}
```

## 10. Revalidating After a Mutation

Changing data does not automatically update cached pages. Tell Next.js what is stale:

```ts
"use server";
import { revalidatePath, revalidateTag } from "next/cache";

export async function updateProfile(formData: FormData) {
  await saveProfile(formData);

  revalidatePath("/profile");        // refresh one route
  revalidatePath("/blog/[slug]", "page");
  revalidateTag("profile");          // refresh everything tagged with it
}
```

Effects (called from a Server Action):

- Invalidates the relevant server caches (Data Cache and Full Route Cache).
- Clears the client Router Cache for those paths, so the UI shows new data.
- The refreshed UI is returned in the same response as the action result, so there is no second round trip.

Setting or deleting a cookie in an action also invalidates the Router Cache.

If the page is fully dynamic and not cached, you may still call `revalidatePath` because it triggers the client to refetch the visible route's RSC payload.

See note 05 for details on caches.

## 11. redirect and Navigation

`redirect` from `next/navigation` works in Server Actions (and Server Components and Route Handlers).

```ts
"use server";
import { redirect } from "next/navigation";
import { revalidatePath } from "next/cache";

export async function createPost(formData: FormData) {
  const post = await db.post.create({ data: { title: String(formData.get("title")) } });

  revalidatePath("/posts");           // do this BEFORE redirect
  redirect(`/posts/${post.id}`);      // throws internally; nothing after it runs
}
```

Important details:

- `redirect()` works by **throwing** a special error, so never wrap it in `try/catch` that swallows it. Call it **outside** the `try` block, or rethrow:

```ts
export async function save(formData: FormData) {
  let id: string;
  try {
    id = await createItem(formData);
  } catch (e) {
    return { message: "Failed to save" };
  }
  redirect(`/items/${id}`);            // outside try/catch
}
```

- Default status is 307 (or 303 in actions with POST), use `permanentRedirect()` for 308.
- Call `revalidatePath`/`revalidateTag` before `redirect`, because code after the redirect does not run.
- On the client, use `useRouter().push()` instead, for example inside an effect that reacts to success state.

## 12. Binding Extra Arguments

Pass additional values (like an id) with `bind`, so they are encoded into the action call rather than as hidden inputs.

```tsx
// Server Component
import { updateUser } from "./actions";

export default function EditUser({ user }: { user: { id: string; name: string } }) {
  const updateUserWithId = updateUser.bind(null, user.id);

  return (
    <form action={updateUserWithId}>
      <input name="name" defaultValue={user.name} />
      <button>Save</button>
    </form>
  );
}
```

```ts
"use server";
export async function updateUser(userId: string, formData: FormData) {
  // userId first, then formData
}
```

Bound values in Server Components are encrypted by Next.js before being sent to the client, but **treat them as user input** regardless: always re-authorize and validate on the server. A hidden input `<input type="hidden" name="id" value="..." />` works too and is visible in the HTML.

## 13. Cookies and Headers in Actions

Actions are one of the places where cookies can be **written**.

```ts
"use server";
import { cookies, headers } from "next/headers";

export async function setTheme(theme: "light" | "dark") {
  const store = await cookies();
  store.set("theme", theme, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: 60 * 60 * 24 * 365,
  });
}

export async function logout() {
  (await cookies()).delete("session");
}

export async function whoAmI() {
  const h = await headers();
  return h.get("user-agent");
}
```

Both `cookies()` and `headers()` are async in Next.js 15.

## 14. Security and Authorization in Actions

Treat every Server Action as a **public HTTP endpoint**. Anyone can find its id in the network tab and call it with any payload, even if no button in your UI exposes it.

### Rules

1. **Authenticate and authorize inside every action.** Do not rely on the page or layout having checked the session, or on a hidden button.
2. **Validate inputs** with a schema (never trust `FormData`, or bound arguments).
3. **Check ownership**: verify the current user may modify the specific record.
4. **Do not return sensitive data** beyond what the caller needs.
5. **Rate limit** sensitive actions (login, password reset, email sending).
6. **Prefer a data access layer** (DAL) where every query takes the user into account.

```ts
// lib/auth.ts
import "server-only";
import { cookies } from "next/headers";
import { cache } from "react";

export const getSession = cache(async () => {
  const token = (await cookies()).get("session")?.value;
  if (!token) return null;
  return verifySessionToken(token); // returns { userId, role } or null
});
```

```ts
// app/posts/actions.ts
"use server";
import { z } from "zod";
import { revalidatePath } from "next/cache";
import { getSession } from "@/lib/auth";
import { db } from "@/lib/db";

const IdSchema = z.string().uuid();

export async function deletePost(rawId: string) {
  const session = await getSession();
  if (!session) throw new Error("Unauthorized");

  const id = IdSchema.parse(rawId);

  const post = await db.post.findUnique({ where: { id } });
  if (!post) throw new Error("Not found");
  if (post.authorId !== session.userId && session.role !== "admin") {
    throw new Error("Forbidden");
  }

  await db.post.delete({ where: { id } });
  revalidatePath("/posts");
}
```

### Built-in protections

- **Encrypted closure variables**: variables captured by inline actions are encrypted. Set a stable key across builds on multi-server deployments with `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`.
- **Dead code elimination**: unused actions are not exposed (their ids are removed from the client bundle) and ids are non-deterministic, periodically recalculated. Do not depend on this for security.
- **CSRF**: actions are only invoked with `POST`, and Next.js compares the `Origin` header with the `Host` (or `X-Forwarded-Host`). Mismatches are rejected. If you run behind proxies with different hosts, configure `experimental.serverActions.allowedOrigins`.

```ts
// next.config.ts
const nextConfig: NextConfig = {
  experimental: {
    serverActions: {
      allowedOrigins: ["app.example.com"],
      bodySizeLimit: "2mb", // default 1MB
    },
  },
};
```

- **Cookie `SameSite=lax`** on session cookies adds another layer.

### Middleware is not enough

Middleware can redirect unauthenticated users from pages, but actions can be posted to any matched path. Authorization checks must live in the action or the data layer (see note 09).

## 15. Progressive Enhancement

A form with a Server Action works **before JavaScript loads**, and even with JS disabled, as long as the action is used in a **Server Component** (or the form is hydrated later with a permalink).

- In a Server Component, `<form action={serverAction}>` renders as a standard HTML form that posts to the server. The browser submits it natively, the server runs the action and returns a new page.
- In a Client Component, the form is queued until hydration is complete when JavaScript is enabled; after that the same flow is enhanced with no full reload. Without JS the submit falls back to a native form post only if the action is passed in a way that React can encode (for `useActionState`, pass the permalink argument).

```tsx
"use client";
import { useActionState } from "react";
import { signup } from "./actions";

export function Form() {
  const [state, action] = useActionState(signup, { message: "" }, "/signup");
  return <form action={action}>{/* ... */}</form>;
}
```

Design for it: use real `<form>`, `name` attributes, `<button type="submit">`, and proper labels. Server-validated errors work either way.

Benefits: works on slow networks before hydration, accessible, resilient, and often simpler.

Things that do not progressively enhance: handlers that call actions inside `onClick` with `startTransition`, `useOptimistic` visual effects, and anything depending on client state.

## 16. File Upload

Files arrive in `FormData` as `File` objects. The form needs `encType` handled by React automatically when `action` is a function (you do not need to set it).

```tsx
// app/upload/page.tsx
import { uploadAvatar } from "./actions";

export default function Page() {
  return (
    <form action={uploadAvatar}>
      <input type="file" name="avatar" accept="image/png,image/jpeg" required />
      <button>Upload</button>
    </form>
  );
}
```

```ts
// app/upload/actions.ts
"use server";

import { writeFile, mkdir } from "node:fs/promises";
import path from "node:path";
import { randomUUID } from "node:crypto";

const MAX_BYTES = 2 * 1024 * 1024;
const ALLOWED = new Set(["image/png", "image/jpeg"]);

export async function uploadAvatar(formData: FormData) {
  const file = formData.get("avatar");

  if (!(file instanceof File) || file.size === 0) throw new Error("No file");
  if (!ALLOWED.has(file.type)) throw new Error("Unsupported type");
  if (file.size > MAX_BYTES) throw new Error("File too large");

  const bytes = Buffer.from(await file.arrayBuffer());
  const ext = file.type === "image/png" ? ".png" : ".jpg";
  const name = `${randomUUID()}${ext}`;          // never trust file.name

  const dir = path.join(process.cwd(), "uploads");
  await mkdir(dir, { recursive: true });
  await writeFile(path.join(dir, name), bytes);

  return { url: `/uploads/${name}` };
}
```

Important:

- **Body size limit**: Server Actions default to 1 MB. Raise with `experimental.serverActions.bodySizeLimit`, but for large files prefer **direct-to-storage uploads** (pre-signed URLs to S3 or R2) where the action only issues the signed URL.
- **Validate type and size** on the server. `file.type` is client-supplied; for strong checks inspect magic bytes.
- **Do not store on local disk** in serverless environments (ephemeral); use object storage.
- Never build paths from `file.name` (path traversal).
- Multiple files: `<input type="file" name="docs" multiple />` and `formData.getAll("docs")`.

## 17. Error Handling Patterns

### Expected errors: return them

Validation failures, "email already used", and similar should be **returned as state**, not thrown.

```ts
export async function register(_prev: State, formData: FormData): Promise<State> {
  try {
    await createUser(formData);
  } catch (e) {
    if (isUniqueViolation(e)) return { ok: false, message: "Email already registered" };
    return { ok: false, message: "Something went wrong" };
  }
  redirect("/welcome"); // after the try/catch
}
```

### Unexpected errors: throw

Uncaught exceptions bubble to the nearest `error.tsx` boundary. In production, Next.js hides the message and shows a generic one with a `digest` so secrets in error text are not leaked.

### Result type pattern

```ts
type Result<T> = { ok: true; data: T } | { ok: false; error: string; fieldErrors?: Record<string, string[]> };
```

Return a `Result` from actions and branch on `ok` in the UI. This gives consistent, typed handling.

### Logging

Log on the server with context (user id, action name). Do not return stack traces to the client.

## 18. Behind the Scenes

- Each action has a unique **action id**. The client posts to the current URL with header `Next-Action: <id>` and the arguments serialized by React.
- Arguments and return values use React's serialization (like Server Component props): primitives, plain objects, arrays, Date, Map, Set, FormData, Promises. Not functions or class instances.
- Actions run **sequentially** from the same client (a queue), and are not cached.
- The response contains the action result and, if you revalidated, the updated RSC payload of the current page.
- Actions inherit the route's runtime (Node.js by default).
- Server Actions use the **`POST`** method only.
- Next.js 15 also offers `after()` (stable since 15.1) to schedule work such as logging or analytics after the response is sent:

```ts
"use server";
import { after } from "next/server";

export async function checkout(formData: FormData) {
  const order = await createOrder(formData);
  after(async () => { await sendReceiptEmail(order.id); });
  return { orderId: order.id };
}
```

## 19. Limitations and Best Practices

Limitations:

- Only `POST`. Not for reading data to display. Not for public or third-party APIs.
- Sequential execution per client.
- Inline actions are not allowed in Client Components.
- Return values must be serializable.
- Large files hit the body limit.

Best practices:

1. Keep actions thin: validate, authorize, call a service function, revalidate, return or redirect.
2. Put business logic in plain functions in a DAL or service layer so it can be reused by Route Handlers and tested.
3. Use `useActionState` for forms with feedback; `useFormStatus` for reusable submit buttons; `useOptimistic` for instant UI.
4. Always revalidate what the mutation affects.
5. Always check authentication and ownership in the action itself.
6. Use `redirect` outside of `try/catch`.
7. Return expected errors, throw unexpected ones.
8. Use Server Actions for mutations from your own UI; use Route Handlers for external consumers.

## Quick Cheat Sheet

```ts
// actions.ts
"use server";
export async function act(prev: State, formData: FormData): Promise<State> { /* ... */ }
```

```tsx
// Form with state
const [state, formAction, isPending] = useActionState(act, initialState);
<form action={formAction}>...</form>

// Pending button (inside the form)
const { pending } = useFormStatus();           // from "react-dom"

// Optimistic
const [optimistic, addOptimistic] = useOptimistic(items, (cur, next) => [...cur, next]);

// Programmatic call
const [isPending, startTransition] = useTransition();
startTransition(async () => { await deleteItem(id); });

// Extra args
<form action={update.bind(null, id)}>
```

```ts
// After mutation
revalidatePath("/x"); revalidateTag("t"); redirect("/y");   // redirect last, outside try/catch

// Validate
const parsed = Schema.safeParse(Object.fromEntries(formData));
if (!parsed.success) return { errors: parsed.error.flatten().fieldErrors };

// Security checklist: authenticate, authorize, validate, rate limit, revalidate
```

Defaults: body limit 1 MB, POST only, sequential, exports of a `"use server"` file are all public.

## Practice Questions

**1. What does `"use server"` do at the top of a file versus inside a function?**

<details>
<summary>Answer</summary>

At the top of a file it marks every exported async function as a Server Action. Inside a function body (in a Server Component) it marks that single function as an action. Client Components must import actions from a `"use server"` file.
</details>

**2. What arguments does a function passed to `useActionState` receive?**

<details>
<summary>Answer</summary>

The previous state first and the `FormData` second: `(prevState, formData)`. The hook returns `[state, formAction, isPending]`.
</details>

**3. Why does `useFormStatus` report `pending: false` when called in the same component that renders the `<form>`?**

<details>
<summary>Answer</summary>

It reads the status of a parent form, so it must be called in a child component rendered inside the form.
</details>

**4. Why is client-side validation not enough, and how do you validate on the server?**

<details>
<summary>Answer</summary>

Actions are public POST endpoints; anyone can send arbitrary data. Parse the input with a schema such as Zod `safeParse`, return field errors as state, and re-validate everything, including ids passed with `bind`.
</details>

**5. Why must `redirect()` be called outside a `try/catch`, and why before or after revalidation?**

<details>
<summary>Answer</summary>

`redirect()` throws a special error to stop execution; a catch block would swallow it. Because nothing after it runs, call `revalidatePath` or `revalidateTag` first, then `redirect`.
</details>

**6. How does `useOptimistic` roll back on failure?**

<details>
<summary>Answer</summary>

The optimistic state exists only while the async action is pending. When the action ends (success or error) React discards the optimistic layer and shows the real state, so a failure naturally reverts the UI.
</details>

**7. List the security measures that every Server Action should implement.**

<details>
<summary>Answer</summary>

Authenticate the user, authorize the specific operation and record ownership, validate all inputs, rate limit sensitive actions, avoid leaking sensitive data in returns, and do not depend on the UI or middleware for protection. Next.js adds Origin versus Host CSRF checks and encrypted closures, but those are not substitutes.
</details>

**8. What is progressive enhancement for forms with Server Actions?**

<details>
<summary>Answer</summary>

Forms rendered by a Server Component using `action={serverAction}` work as native HTML form posts before JS loads or with JS disabled. After hydration React upgrades them into no-reload submissions. With `useActionState` in a Client Component you can pass a permalink as the third argument for the same effect.
</details>

**9. What are the main concerns when uploading files with a Server Action?**

<details>
<summary>Answer</summary>

The 1 MB default body limit (configurable via `serverActions.bodySizeLimit`), validating size and type server-side, not trusting `file.name`, ephemeral disks in serverless (use object storage), and preferring pre-signed direct uploads for large files.
</details>

**10. When should you use a Route Handler instead of a Server Action?**

<details>
<summary>Answer</summary>

When non-Next.js clients need the endpoint (mobile apps, third parties, webhooks), when you need other HTTP methods, custom responses (streaming, files, CORS), or cacheable GET endpoints. Actions are for mutations triggered by your own UI.
</details>
