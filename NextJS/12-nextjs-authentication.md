# Next.js Authentication

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Authentication vs Authorization](#1-authentication-vs-authorization)
2. [Sessions vs JWT](#2-sessions-vs-jwt)
3. [Cookies Done Right](#3-cookies-done-right)
4. [Building a Minimal Session by Hand](#4-building-a-minimal-session-by-hand)
5. [Sign Up and Login with Server Actions](#5-sign-up-and-login-with-server-actions)
6. [Protecting Routes with Middleware](#6-protecting-routes-with-middleware)
7. [Checks in Server Components and Server Actions](#7-checks-in-server-components-and-server-actions)
8. [The Data Access Layer Pattern](#8-the-data-access-layer-pattern)
9. [Roles and Permissions](#9-roles-and-permissions)
10. [Auth.js (NextAuth) and OAuth](#10-authjs-nextauth-and-oauth)
11. [CSRF and Other Attacks](#11-csrf-and-other-attacks)
12. [Clerk, Supabase and Other Providers](#12-clerk-supabase-and-other-providers)
13. [Auth Checklist and Pitfalls](#13-auth-checklist-and-pitfalls)
14. [Quick Cheat Sheet](#quick-cheat-sheet)
15. [Practice Questions](#practice-questions)

---

## 1. Authentication vs Authorization

| Term | Question it answers | Example |
|---|---|---|
| **Authentication** (authN) | Who are you? | Log in with email and password, or Google |
| **Session management** | Is this the same user as before? | Cookie that identifies the logged-in user |
| **Authorization** (authZ) | What are you allowed to do? | Only admins can delete posts; only the owner can edit a profile |

Three layers need to be implemented:

1. **Sign in / sign up** to verify credentials and create a session.
2. **Session management** to keep users logged in across requests, and to log out.
3. **Authorization checks** on every route, page, action, and data read.

In Next.js the App Router adds a twist: there are many entry points into your server code (pages, layouts, route handlers, Server Actions, middleware). Auth must be checked **close to the data**, not only in one place at the edge. This idea drives the "data access layer" pattern in section 8.

### Where code runs

| Place | Runtime | Notes |
|---|---|---|
| `middleware.ts` | Edge (by default, Node in newer versions) | Runs before routes. Good for cheap optimistic redirects. |
| Server Components | Node | Can read cookies and DB directly. |
| Server Actions | Node | Mutation endpoints; must verify auth. |
| Route Handlers | Node or Edge | API endpoints; must verify auth. |
| Client Components | Browser | Never trusted for security. |

---

## 2. Sessions vs JWT

Both answer "how does the server recognize a returning user?" The difference is **where the state lives**.

### Database (stateful) sessions

1. User logs in.
2. Server creates a row in a `sessions` table with a random id and expiry.
3. Server sends the id in a cookie.
4. On each request the server looks up the id in the DB.

Pros:
- Instant revocation (delete the row, "log out everywhere").
- Small cookie; data stays on the server.
- Easy to list active devices.

Cons:
- A DB (or Redis) hit on each authenticated request.

### JWT (stateless) sessions

1. User logs in.
2. Server creates a signed token containing claims (`userId`, `role`, `exp`).
3. Token is stored in a cookie.
4. On each request the server verifies the signature; no DB read.

Pros:
- No lookup on each request; works on the edge/middleware.
- Easy to scale across services.

Cons:
- Hard to revoke before expiry (you need a denylist, which brings state back).
- Data in the token can go stale (a demoted admin keeps the old role until expiry).
- Larger cookies; cookie limit is about 4 KB.

### JWT anatomy

`header.payload.signature` (each base64url). The payload is **readable by anyone**: signed, not encrypted. Never put secrets inside. To hide content, use encrypted tokens (JWE).

### Which to choose?

| Situation | Choice |
|---|---|
| Typical web app with a database | Database sessions (or a hybrid) |
| Need instant logout/ban | Database sessions |
| Edge middleware must read the session cheaply | Short-lived signed/encrypted cookie |
| Microservices, third-party API consumers | JWT access tokens |

A common hybrid: a short-lived stateless cookie (for fast optimistic checks in middleware) backed by a database session for the sensitive checks.

### Do not roll your own crypto

Use well-tested libraries: `jose` for JWT/JWE in Next.js, `bcrypt`/`argon2` for password hashing. The next sections show a hand-built example for learning; for production, prefer Auth.js, Clerk, Better Auth, Lucia-style patterns, or a managed provider.

---

## 3. Cookies Done Right

The session id or token lives in a cookie. Security flags matter more than anything else.

| Flag | Purpose |
|---|---|
| `HttpOnly` | JavaScript cannot read it (blocks theft through XSS) |
| `Secure` | Sent only over HTTPS |
| `SameSite=Lax` | Not sent on cross-site subrequests (basic CSRF defense) |
| `SameSite=Strict` | Not sent on any cross-site navigation |
| `Path=/` | Scope of the cookie |
| `Expires` / `Max-Age` | Lifetime |
| `__Host-` prefix | Forces `Secure`, `Path=/`, no `Domain` (strongest binding) |

### Using the cookies API (Next.js 15)

`cookies()` is **async** in Next.js 15.

```ts
import { cookies } from "next/headers";

// Read
const store = await cookies();
const token = store.get("session")?.value;

// Write (only in Server Actions and Route Handlers)
store.set("session", token, {
  httpOnly: true,
  secure: process.env.NODE_ENV === "production",
  sameSite: "lax",
  path: "/",
  expires: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
});

// Delete
store.delete("session");
```

You cannot set cookies while rendering a Server Component, because headers are already sent when streaming begins. Set them in a Server Action, route handler, or middleware.

Using `cookies()` (or `headers()`) opts the route into **dynamic rendering**.

---

## 4. Building a Minimal Session by Hand

This demonstrates the mechanics with `jose` (stateless encrypted/signed cookie). Install: `npm i jose bcryptjs` (and `@types/bcryptjs` if needed).

```ts
// lib/session.ts
import "server-only";
import { SignJWT, jwtVerify } from "jose";
import { cookies } from "next/headers";

const secretKey = process.env.SESSION_SECRET; // generate: openssl rand -base64 32
const encodedKey = new TextEncoder().encode(secretKey);

export type SessionPayload = {
  userId: string;
  role: "user" | "admin";
  expiresAt: Date;
};

export async function encrypt(payload: SessionPayload) {
  return new SignJWT({ ...payload })
    .setProtectedHeader({ alg: "HS256" })
    .setIssuedAt()
    .setExpirationTime("7d")
    .sign(encodedKey);
}

export async function decrypt(session: string | undefined = "") {
  try {
    const { payload } = await jwtVerify(session, encodedKey, {
      algorithms: ["HS256"],
    });
    return payload as unknown as SessionPayload;
  } catch {
    return null; // invalid or expired
  }
}

export async function createSession(userId: string, role: "user" | "admin") {
  const expiresAt = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000);
  const session = await encrypt({ userId, role, expiresAt });
  const store = await cookies();

  store.set("session", session, {
    httpOnly: true,
    secure: true,
    expires: expiresAt,
    sameSite: "lax",
    path: "/",
  });
}

export async function deleteSession() {
  const store = await cookies();
  store.delete("session");
}
```

`import "server-only"` makes the build fail if this file is imported into a Client Component, so the secret cannot leak (see note 13).

### Session in the database (stateful variant)

```ts
// Sketch using Prisma
import { randomBytes, createHash } from "crypto";

export async function createDbSession(userId: string) {
  const token = randomBytes(32).toString("hex"); // goes into the cookie
  const tokenHash = createHash("sha256").update(token).digest("hex"); // stored in DB
  const expiresAt = new Date(Date.now() + 1000 * 60 * 60 * 24 * 7);

  await db.session.create({ data: { id: tokenHash, userId, expiresAt } });

  const store = await cookies();
  store.set("session", token, { httpOnly: true, secure: true, sameSite: "lax", path: "/", expires: expiresAt });
}
```

Store only the **hash** of the token in the DB, so a database leak does not hand out valid sessions.

### Refreshing (sliding expiration)

Extend `expires` on use, but only when the session is near expiry to avoid writing the cookie on every request. Cookie writes in Server Components are not allowed, so do it in middleware or a Server Action.

---

## 5. Sign Up and Login with Server Actions

Server Actions are the natural place to handle forms: they run on the server, receive `FormData`, and can set cookies and redirect.

### Validation schema

```ts
// lib/definitions.ts
import { z } from "zod";

export const SignupSchema = z.object({
  name: z.string().min(2, "Name must be at least 2 characters").trim(),
  email: z.string().email("Enter a valid email").trim().toLowerCase(),
  password: z
    .string()
    .min(8, "At least 8 characters")
    .regex(/[a-zA-Z]/, "Include a letter")
    .regex(/[0-9]/, "Include a number")
    .trim(),
});

export type FormState =
  | { errors?: { name?: string[]; email?: string[]; password?: string[] }; message?: string }
  | undefined;
```

### Signup action

```ts
// app/actions/auth.ts
"use server";

import bcrypt from "bcryptjs";
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { createSession, deleteSession } from "@/lib/session";
import { SignupSchema, type FormState } from "@/lib/definitions";

export async function signup(prevState: FormState, formData: FormData): Promise<FormState> {
  const parsed = SignupSchema.safeParse({
    name: formData.get("name"),
    email: formData.get("email"),
    password: formData.get("password"),
  });

  if (!parsed.success) {
    return { errors: parsed.error.flatten().fieldErrors };
  }

  const { name, email, password } = parsed.data;

  const existing = await db.user.findUnique({ where: { email } });
  if (existing) {
    return { errors: { email: ["Email already in use"] } };
  }

  const hashed = await bcrypt.hash(password, 12);
  const user = await db.user.create({
    data: { name, email, password: hashed },
    select: { id: true, role: true },
  });

  await createSession(user.id, user.role);
  redirect("/dashboard");
}

export async function login(prevState: FormState, formData: FormData): Promise<FormState> {
  const email = String(formData.get("email") ?? "").toLowerCase();
  const password = String(formData.get("password") ?? "");

  const user = await db.user.findUnique({ where: { email } });
  // Same message for unknown email and wrong password: prevents user enumeration
  const ok = user && (await bcrypt.compare(password, user.password));
  if (!ok) {
    return { message: "Invalid email or password" };
  }

  await createSession(user.id, user.role);
  redirect("/dashboard");
}

export async function logout() {
  await deleteSession();
  redirect("/login");
}
```

Notes:

- `redirect()` throws internally; never wrap it in `try/catch` that swallows the error.
- Hash passwords with a slow algorithm: bcrypt (cost 10-12), argon2id (recommended), or scrypt. Never SHA-256 or MD5 for passwords.
- Rate limit login attempts (for example with Upstash Ratelimit or a table of attempts) to blunt brute force.
- Never reveal whether an email exists in login errors.

### Form component with useActionState (React 19)

```tsx
// app/signup/page.tsx
"use client";

import { useActionState } from "react";
import { signup } from "@/app/actions/auth";

export default function SignupPage() {
  const [state, action, pending] = useActionState(signup, undefined);

  return (
    <form action={action}>
      <label>
        Name
        <input name="name" />
      </label>
      {state?.errors?.name && <p>{state.errors.name[0]}</p>}

      <label>
        Email
        <input name="email" type="email" />
      </label>
      {state?.errors?.email && <p>{state.errors.email[0]}</p>}

      <label>
        Password
        <input name="password" type="password" />
      </label>
      {state?.errors?.password && (
        <ul>
          {state.errors.password.map((e) => (
            <li key={e}>{e}</li>
          ))}
        </ul>
      )}

      <button disabled={pending}>{pending ? "Creating..." : "Sign up"}</button>
    </form>
  );
}
```

`useActionState` replaces the older `useFormState` from `react-dom`. The action receives the previous state as its first argument.

### Logout button

```tsx
import { logout } from "@/app/actions/auth";

export function LogoutButton() {
  return (
    <form action={logout}>
      <button>Log out</button>
    </form>
  );
}
```

Use a POST form (Server Action), never a GET link, for logout. GET requests can be triggered by images or prefetching.

---

## 6. Protecting Routes with Middleware

Middleware runs before a request reaches a route. It is excellent for **fast, optimistic** redirects: "no session cookie, send to login". It is not a complete authorization layer (section 7).

```ts
// middleware.ts (project root or src/)
import { NextRequest, NextResponse } from "next/server";
import { decrypt } from "@/lib/session";

const protectedRoutes = ["/dashboard", "/settings"];
const publicOnlyRoutes = ["/login", "/signup"];

export default async function middleware(req: NextRequest) {
  const path = req.nextUrl.pathname;
  const isProtected = protectedRoutes.some((r) => path === r || path.startsWith(`${r}/`));
  const isPublicOnly = publicOnlyRoutes.includes(path);

  const cookie = req.cookies.get("session")?.value;
  const session = await decrypt(cookie);

  if (isProtected && !session?.userId) {
    const url = new URL("/login", req.nextUrl);
    url.searchParams.set("callbackUrl", path);
    return NextResponse.redirect(url);
  }

  if (isPublicOnly && session?.userId) {
    return NextResponse.redirect(new URL("/dashboard", req.nextUrl));
  }

  return NextResponse.next();
}

export const config = {
  // Skip API routes, Next internals and static files
  matcher: ["/((?!api|_next/static|_next/image|.*\\.png$|.*\\.svg$|favicon.ico).*)"],
};
```

### Important notes

- `lib/session.ts` above imports `server-only` and `next/headers`. Middleware runs on the Edge runtime where `jose` works but `cookies()` from `next/headers` is not the right API. Split verification (pure, uses `jose`) from cookie writing so middleware imports only the pure part:

```ts
// lib/session-verify.ts (edge-safe)
import { jwtVerify } from "jose";
const key = new TextEncoder().encode(process.env.SESSION_SECRET);
export async function verify(token?: string) {
  if (!token) return null;
  try { return (await jwtVerify(token, key, { algorithms: ["HS256"] })).payload; }
  catch { return null; }
}
```

- Avoid database calls in middleware when it runs on the Edge (most drivers are not edge-compatible, and it adds latency to every request including prefetches). Do the optimistic cookie check only.
- Middleware also runs for **prefetch** requests and for every matched asset; use `matcher` to narrow.
- Do not treat middleware as your only guard. A 2025 vulnerability (CVE-2025-29927) showed that an attacker could skip middleware by crafting an `x-middleware-subrequest` header on self-hosted apps running unpatched versions. Keep Next.js updated, and always re-check authorization in the data layer.
- In recent versions the file may be called `proxy.ts` (Next.js 16 renamed middleware to proxy). The concept is the same.

### Redirect back after login

```ts
// in login action after success
const callbackUrl = String(formData.get("callbackUrl") ?? "/dashboard");
// Validate: only allow same-origin relative paths (prevents open redirect)
const safe = callbackUrl.startsWith("/") && !callbackUrl.startsWith("//") ? callbackUrl : "/dashboard";
redirect(safe);
```

---

## 7. Checks in Server Components and Server Actions

Middleware cannot see everything, and layouts do not re-render on every navigation (they are cached and **partial rendering** means a layout check will not run when moving between child pages). So check auth where data is accessed.

### In a Server Component page

```tsx
// app/dashboard/page.tsx
import { redirect } from "next/navigation";
import { getSession } from "@/lib/dal";

export default async function DashboardPage() {
  const session = await getSession();
  if (!session) redirect("/login");

  return <h1>Welcome, user {session.userId}</h1>;
}
```

### In a Server Action

Server Actions are public HTTP endpoints (POST) behind the scenes. Anyone can call them with crafted requests, even if no button in your UI calls them for that user. **Always re-check auth and authorization inside each action**:

```ts
"use server";

import { revalidatePath } from "next/cache";
import { getSession } from "@/lib/dal";

export async function deletePost(postId: string) {
  const session = await getSession();
  if (!session) throw new Error("Unauthorized");

  const post = await db.post.findUnique({ where: { id: postId } });
  if (!post || post.authorId !== session.userId) {
    throw new Error("Forbidden");
  }

  await db.post.delete({ where: { id: postId } });
  revalidatePath("/posts");
}
```

Never trust IDs or roles coming from the client. Derive the user from the session, and load the resource to check ownership.

### In a Route Handler

```ts
// app/api/posts/route.ts
import { NextResponse } from "next/server";
import { getSession } from "@/lib/dal";

export async function GET() {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  // ...
}
```

Use `401` for "not authenticated", `403` for "authenticated but not allowed".

### Layout checks are not enough

```tsx
// app/dashboard/layout.tsx
// This runs on the first load, but NOT on every client navigation between child pages.
// Use it for UI (show the user's name), not as your security boundary.
```

### Conditional UI vs. enforcement

Hiding the "Delete" button for non-admins is UX. The action itself must still enforce the rule.

### Client Components

Pass only what is needed (a user name, a boolean `isAdmin`) to Client Components. Never pass the whole user record with password hashes or tokens. The data you pass as props becomes part of the HTML/RSC payload that the browser sees.

---

## 8. The Data Access Layer Pattern

The Next.js team recommends a **Data Access Layer (DAL)**: one module that performs all data reads and performs the auth check. Components and actions never touch the database directly.

```ts
// lib/dal.ts
import "server-only";
import { cache } from "react";
import { cookies } from "next/headers";
import { redirect } from "next/navigation";
import { decrypt } from "@/lib/session";
import { db } from "@/lib/db";

// cache(): dedupes within a single request render pass
export const verifySession = cache(async () => {
  const cookie = (await cookies()).get("session")?.value;
  const session = await decrypt(cookie);

  if (!session?.userId) {
    redirect("/login");
  }
  return { isAuth: true as const, userId: session.userId, role: session.role };
});

export const getSession = cache(async () => {
  const cookie = (await cookies()).get("session")?.value;
  return decrypt(cookie);
});

export const getUser = cache(async () => {
  const session = await verifySession();

  const user = await db.user.findUnique({
    where: { id: session.userId },
    select: { id: true, name: true, email: true }, // never select the password hash
  });
  return user;
});
```

### Why this works

1. **One place** to audit security.
2. `verifySession` is called by every data function, so forgetting a check in a component does not expose data.
3. `cache()` means calling it ten times in one render costs one cookie decode.
4. Combined with DTOs (see note 13) it controls exactly which fields leave the server.

### Using it

```tsx
// app/dashboard/page.tsx
import { getUser } from "@/lib/dal";

export default async function Page() {
  const user = await getUser();
  return <p>Hello {user?.name}</p>;
}
```

```ts
// Auth-aware queries
export async function getMyOrders() {
  const { userId } = await verifySession();
  return db.order.findMany({ where: { userId }, orderBy: { createdAt: "desc" } });
}
```

Notice the query is scoped by `userId` from the session. This eliminates a whole class of IDOR bugs (insecure direct object references).

### Three layers of defence

| Layer | Purpose |
|---|---|
| Middleware | Optimistic redirect for unauthenticated users |
| Page / layout | UI decisions based on the session |
| DAL and Server Actions | Real enforcement before data is read or changed |

---

## 9. Roles and Permissions

### Simple role-based access control (RBAC)

Store a `role` on the user (`user`, `editor`, `admin`) and include it in the session (or load it from the DB for sensitive operations).

```ts
// lib/permissions.ts
import "server-only";
import { verifySession } from "@/lib/dal";

export type Role = "user" | "editor" | "admin";

export async function requireRole(...allowed: Role[]) {
  const session = await verifySession();
  if (!allowed.includes(session.role)) {
    throw new Error("Forbidden");
  }
  return session;
}
```

```ts
"use server";
export async function banUser(userId: string) {
  await requireRole("admin");
  await db.user.update({ where: { id: userId }, data: { banned: true } });
}
```

```tsx
// app/admin/page.tsx
import { notFound } from "next/navigation";
import { verifySession } from "@/lib/dal";

export default async function AdminPage() {
  const session = await verifySession();
  if (session.role !== "admin") notFound(); // hides the existence of the page
  return <h1>Admin</h1>;
}
```

### Role staleness

If the role is stored in a JWT, a demoted admin keeps access until the token expires. Mitigations: short expiry plus refresh, re-load the role from the DB in the DAL for sensitive actions, or use database sessions.

### Resource-level (ownership) checks

Roles say "what kind of user"; ownership says "is this your thing?". Combine them:

```ts
function canEdit(session: { userId: string; role: Role }, post: { authorId: string }) {
  return session.role === "admin" || post.authorId === session.userId;
}
```

### Beyond RBAC

- **Permissions list**: `["post:create", "post:delete"]` attached to roles.
- **ABAC / policy libraries**: CASL, Casbin, or Cerbos for complex rules.
- **Multi-tenant**: always scope queries by `organizationId` from the session.

### Typing the session role in Auth.js

Extend the module types (see section 10) so `session.user.role` is typed.

---

## 10. Auth.js (NextAuth) and OAuth

Auth.js (formerly NextAuth.js, version 5 is built for the App Router) handles providers, sessions, and callbacks so you do not hand-build them.

```bash
npm install next-auth@beta
npx auth secret   # writes AUTH_SECRET to .env.local
```

(Version 5 is distributed under the `beta` tag at the time of writing for many setups; check the Auth.js docs for the current tag.)

### Configuration

```ts
// auth.ts (project root)
import NextAuth from "next-auth";
import GitHub from "next-auth/providers/github";
import Google from "next-auth/providers/google";
import Credentials from "next-auth/providers/credentials";
import { PrismaAdapter } from "@auth/prisma-adapter";
import bcrypt from "bcryptjs";
import { db } from "@/lib/db";

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(db),
  session: { strategy: "jwt" }, // required if using Credentials
  pages: { signIn: "/login" },
  providers: [
    GitHub, // reads AUTH_GITHUB_ID and AUTH_GITHUB_SECRET
    Google, // reads AUTH_GOOGLE_ID and AUTH_GOOGLE_SECRET
    Credentials({
      credentials: { email: {}, password: {} },
      authorize: async (creds) => {
        const user = await db.user.findUnique({ where: { email: String(creds.email) } });
        if (!user?.password) return null;
        const ok = await bcrypt.compare(String(creds.password), user.password);
        return ok ? { id: user.id, name: user.name, email: user.email, role: user.role } : null;
      },
    }),
  ],
  callbacks: {
    // Runs when the JWT is created/updated: copy fields into the token
    jwt({ token, user }) {
      if (user) {
        token.id = user.id;
        token.role = (user as { role?: string }).role ?? "user";
      }
      return token;
    },
    // Shape what the app sees in session
    session({ session, token }) {
      session.user.id = token.id as string;
      session.user.role = token.role as string;
      return session;
    },
    // Used by middleware to allow or deny
    authorized({ auth, request }) {
      const isLoggedIn = !!auth?.user;
      const onDashboard = request.nextUrl.pathname.startsWith("/dashboard");
      if (onDashboard) return isLoggedIn;
      return true;
    },
  },
});
```

```ts
// app/api/auth/[...nextauth]/route.ts
import { handlers } from "@/auth";
export const { GET, POST } = handlers;
```

```ts
// middleware.ts
export { auth as middleware } from "@/auth";

export const config = {
  matcher: ["/((?!api|_next/static|_next/image|favicon.ico).*)"],
};
```

### Types

```ts
// types/next-auth.d.ts
import type { DefaultSession } from "next-auth";

declare module "next-auth" {
  interface User { role?: string }
  interface Session {
    user: { id: string; role: string } & DefaultSession["user"];
  }
}
declare module "next-auth/jwt" {
  interface JWT { id?: string; role?: string }
}
```

### Using the session

```tsx
// Server Component
import { auth } from "@/auth";

export default async function Page() {
  const session = await auth();
  if (!session?.user) redirect("/login");
  return <p>Hello {session.user.name}</p>;
}
```

```tsx
// Sign in / out with Server Actions
import { signIn, signOut } from "@/auth";

export function SignInButton() {
  return (
    <form
      action={async () => {
        "use server";
        await signIn("github", { redirectTo: "/dashboard" });
      }}
    >
      <button>Sign in with GitHub</button>
    </form>
  );
}

export function SignOutButton() {
  return (
    <form
      action={async () => {
        "use server";
        await signOut({ redirectTo: "/" });
      }}
    >
      <button>Sign out</button>
    </form>
  );
}
```

```tsx
// Client Component: wrap with SessionProvider only if you need useSession
"use client";
import { SessionProvider, useSession } from "next-auth/react";
```

Prefer `await auth()` on the server; use `useSession` only when client UI must react to the session.

### How OAuth works (Authorization Code flow with PKCE)

1. User clicks "Sign in with GitHub".
2. Your app redirects to GitHub's authorize URL with `client_id`, `redirect_uri`, `scope`, `state` (random, anti-CSRF) and PKCE `code_challenge`.
3. User approves; GitHub redirects back to `/api/auth/callback/github?code=...&state=...`.
4. Your server verifies `state`, exchanges `code` (+ `code_verifier`) for tokens using the client secret.
5. Your server fetches the profile, creates or links a user, and sets your session cookie.

You register an OAuth app with the provider and set the callback URL, for example `http://localhost:3000/api/auth/callback/github` in dev and your real domain in production.

### Adapters

An adapter stores users, accounts (provider links) and optionally sessions/verification tokens in your database. Official adapters exist for Prisma, Drizzle, MongoDB, Supabase and others. With an adapter you can use `strategy: "database"` (not with the Credentials provider by default).

### Credentials provider caution

Auth.js discourages email/password via Credentials because you take on password storage and defense. It also forces JWT sessions. Prefer OAuth, magic links (Email provider), or passkeys where possible.

### Edge compatibility split

Database adapters often cannot run on the edge, so Auth.js recommends splitting the config: `auth.config.ts` (edge-safe: pages, `authorized` callback, no adapter) used by middleware, and `auth.ts` (full: adapter, providers) used elsewhere.

```ts
// auth.config.ts
import type { NextAuthConfig } from "next-auth";
export const authConfig = {
  pages: { signIn: "/login" },
  providers: [],
  callbacks: { authorized: ({ auth }) => !!auth?.user },
} satisfies NextAuthConfig;

// middleware.ts
import NextAuth from "next-auth";
import { authConfig } from "./auth.config";
export default NextAuth(authConfig).auth;
```

---

## 11. CSRF and Other Attacks

### CSRF (Cross-Site Request Forgery)

A malicious site makes the victim's browser send a request to your site; the browser attaches your cookies automatically.

Defenses in Next.js:

- **Server Actions** only accept `POST`, and Next.js compares the `Origin` header with the `Host` (or `X-Forwarded-Host`) header. A mismatch aborts the request. You can allow extra origins:

```ts
// next.config.ts
const nextConfig = {
  experimental: {
    serverActions: { allowedOrigins: ["my-proxy.example.com", "*.example.com"] },
  },
};
```

- **SameSite=Lax** cookies are not sent on cross-site POSTs.
- **Route Handlers** are not covered by the Server Actions origin check. For state-changing handlers, verify the `Origin` header yourself or use a CSRF token (double-submit cookie or synchronizer token).
- Never change state with a `GET`.
- Auth.js includes its own CSRF token for its endpoints.

```ts
// app/api/transfer/route.ts
export async function POST(req: Request) {
  const origin = req.headers.get("origin");
  if (origin !== process.env.NEXT_PUBLIC_SITE_URL) {
    return new Response("Bad origin", { status: 403 });
  }
  // ...
}
```

### XSS (Cross-Site Scripting)

React escapes interpolated values by default. Dangers: `dangerouslySetInnerHTML`, `href={userInput}` (`javascript:` URLs), and injecting untrusted JSON into scripts. HttpOnly cookies keep stolen scripts from reading your session cookie, but XSS can still act as the user. Use a Content Security Policy.

### Session fixation and hijacking

- Create a **new** session id at login (never reuse a pre-login id).
- Rotate on privilege change.
- Use HTTPS, `Secure`, `HttpOnly`.

### Brute force and enumeration

- Rate limit login, signup, password reset, and OTP endpoints.
- Generic error messages.
- Use constant-time comparison for tokens (`crypto.timingSafeEqual`).

### Open redirect

Validate `callbackUrl` / `next` parameters: only allow relative paths starting with a single `/` or a known allowlist of hosts.

### Password reset

- Generate random tokens (32 bytes), store the hash, expire in 15-60 minutes, single use.
- Always respond "If the email exists we sent a link".

### Multi-factor and passkeys

Offer TOTP or WebAuthn passkeys (SimpleWebAuthn library) for stronger security.

### Secrets

`SESSION_SECRET`, `AUTH_SECRET`, OAuth client secrets belong in environment variables on the server only (no `NEXT_PUBLIC_` prefix; see note 15).

---

## 12. Clerk, Supabase and Other Providers

Building auth yourself is educational but risky. Managed options trade control for speed and security.

### Clerk

Hosted auth with prebuilt UI (sign-in, user profile, organizations, MFA).

```bash
npm install @clerk/nextjs
```

```ts
// middleware.ts
import { clerkMiddleware, createRouteMatcher } from "@clerk/nextjs/server";

const isProtected = createRouteMatcher(["/dashboard(.*)"]);

export default clerkMiddleware(async (auth, req) => {
  if (isProtected(req)) await auth.protect();
});

export const config = {
  matcher: ["/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)", "/(api|trpc)(.*)"],
};
```

```tsx
// app/layout.tsx
import { ClerkProvider, SignedIn, SignedOut, SignInButton, UserButton } from "@clerk/nextjs";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <ClerkProvider>
      <html lang="en">
        <body>
          <SignedOut><SignInButton /></SignedOut>
          <SignedIn><UserButton /></SignedIn>
          {children}
        </body>
      </html>
    </ClerkProvider>
  );
}
```

```tsx
// Server side
import { auth, currentUser } from "@clerk/nextjs/server";
const { userId } = await auth();
```

Sync Clerk users to your DB with webhooks (verify the signature).

### Supabase Auth

Open-source backend with Postgres, auth, storage. Use `@supabase/ssr` for cookie-based sessions in the App Router:

```bash
npm install @supabase/supabase-js @supabase/ssr
```

```ts
// lib/supabase/server.ts
import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";

export async function createClient() {
  const cookieStore = await cookies();
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll: () => cookieStore.getAll(),
        setAll: (list) => {
          try {
            list.forEach(({ name, value, options }) => cookieStore.set(name, value, options));
          } catch {
            // called from a Server Component: ignore; middleware refreshes the session
          }
        },
      },
    }
  );
}
```

On the server use `supabase.auth.getUser()` (it validates the token with Supabase) rather than `getSession()` (which only reads the cookie and can be spoofed). Pair it with **Row Level Security (RLS)** in Postgres so the database itself enforces who can read which rows.

### Others

| Option | Notes |
|---|---|
| Better Auth | Modern TypeScript library, plugins for orgs/2FA, self-hosted |
| Lucia (guide) | Now a learning resource for session patterns rather than a library |
| Firebase Auth | Google ecosystem, client SDK heavy |
| Auth0 / WorkOS / Kinde / Stytch | Enterprise SSO, SAML |
| Passkeys | SimpleWebAuthn |

### Choosing

| Priority | Pick |
|---|---|
| Fastest, polished UI | Clerk |
| Own your data, already on Postgres | Supabase, Better Auth, Auth.js |
| Enterprise SSO | WorkOS, Auth0 |
| Maximum control and learning | Hand-built sessions with `jose` |

---

## 13. Auth Checklist and Pitfalls

### Checklist

- [ ] Passwords hashed with argon2id/bcrypt; never logged.
- [ ] Session cookie: `HttpOnly`, `Secure`, `SameSite=Lax`, sensible expiry.
- [ ] Secret in env, 32+ random bytes, not in git.
- [ ] Middleware: optimistic redirects only.
- [ ] DAL: `verifySession()` called in every data function.
- [ ] Every Server Action and Route Handler checks auth and ownership.
- [ ] Return 401/403 correctly; hide existence with 404 where useful.
- [ ] Rate limiting on auth endpoints.
- [ ] Validate input with Zod on the server.
- [ ] Generic login errors.
- [ ] Log out invalidates the session (delete DB row and cookie).
- [ ] Safe `callbackUrl` handling.
- [ ] Keep Next.js and auth libraries up to date.
- [ ] CSP header configured.
- [ ] DTO: never send password hashes or tokens to the client.

### Pitfalls

1. **Checking auth only in a layout.** Layouts do not re-render on child navigation.
2. **Trusting client input** for `userId` or `role`.
3. **Forgetting Server Actions are public endpoints.**
4. **Using `getSession()` from the cookie for decisions in Supabase** instead of `getUser()`.
5. **Reading `cookies()` in a function that you want static.** It opts the whole route into dynamic rendering.
6. **Putting `redirect()` inside `try/catch`.**
7. **Large JWTs.** Cookies over about 4 KB are dropped; store ids, not objects.
8. **Missing `await`** on `cookies()` or `headers()` in Next.js 15.
9. **Different cookie domains** between local and production causing "works locally" bugs.
10. **Hand-rolling crypto** instead of using `jose` / a vetted library.

---

## Quick Cheat Sheet

| Topic | Remember |
|---|---|
| authN vs authZ | Who you are vs what you may do |
| DB session | Random id in cookie, row in DB, revocable, one lookup per request |
| JWT session | Signed token in cookie, stateless, hard to revoke, payload is readable |
| Cookie flags | `httpOnly`, `secure`, `sameSite: "lax"`, `path: "/"`, expiry |
| `cookies()` | Async in Next 15; set only in Actions/Route Handlers/middleware |
| Hash passwords | argon2id or bcrypt (cost 12) |
| Login errors | Same generic message for unknown email and bad password |
| Middleware | Optimistic cookie check + redirect; no DB; narrow `matcher` |
| Server Actions | Public POST endpoints: check session + ownership every time |
| Layouts | Not a security boundary (no re-render on child navigation) |
| DAL | `server-only` + `cache()` + `verifySession()` in every query |
| Status codes | 401 unauthenticated, 403 forbidden |
| RBAC | Role in session; reload from DB for sensitive actions |
| Auth.js | `auth.ts` exports `{ handlers, auth, signIn, signOut }`; route at `/api/auth/[...nextauth]` |
| OAuth | Authorization Code + PKCE + `state`; callback URL registered with provider |
| CSRF | Actions check Origin vs Host; SameSite cookies; verify Origin in route handlers |
| Clerk | `clerkMiddleware` + `ClerkProvider` + `auth()` |
| Supabase | `@supabase/ssr`, use `getUser()`, enable RLS |

---

## Practice Questions

**1. What is the difference between authentication and authorization? Give a Next.js example of each.**

<details>
<summary>Answer</summary>

Authentication verifies identity (login action that checks the password and creates a session). Authorization decides permissions (a `deletePost` action that checks the logged-in user owns the post or is an admin).
</details>

**2. Compare database sessions with JWT sessions. When would you prefer each?**

<details>
<summary>Answer</summary>

Database sessions store state on the server, can be revoked instantly, and keep the cookie small but cost a lookup per request. JWTs are stateless and verifiable without a DB, good for edge and distributed services, but are hard to revoke and may carry stale claims; their payload is readable. Prefer DB sessions for typical apps needing logout-everywhere or bans; prefer short-lived JWTs where stateless verification matters, often combined with a refresh mechanism.
</details>

**3. Which cookie flags should a session cookie have and why?**

<details>
<summary>Answer</summary>

`HttpOnly` (not readable by JavaScript, limits XSS theft), `Secure` (HTTPS only), `SameSite=Lax` (blocks cross-site POST cookies, mitigating CSRF), `Path=/`, and an expiry. The `__Host-` prefix adds extra binding.
</details>

**4. Why is middleware alone not enough to protect data?**

<details>
<summary>Answer</summary>

Middleware is meant for fast optimistic checks and typically cannot hit the database on the edge. It may be bypassed by misconfigured matchers, framework vulnerabilities (such as CVE-2025-29927), or does not cover every entry point such as Server Actions called directly. Real enforcement must happen in the data layer, actions and route handlers.
</details>

**5. Why is a check in `layout.tsx` not a secure boundary?**

<details>
<summary>Answer</summary>

Layouts are preserved during navigation between child routes (partial rendering), so the check does not run again on every page transition. Also, a page can be reached through other entry points. Check in each page or, better, in the DAL functions that fetch data.
</details>

**6. Why must every Server Action re-verify authentication?**

<details>
<summary>Answer</summary>

A Server Action compiles to a public POST endpoint. Anyone can invoke it with a crafted request regardless of what your UI shows. The action must get the user from the session, validate input, and check authorization on the specific resource.
</details>

**7. What is the data access layer pattern and what does `cache` add?**

<details>
<summary>Answer</summary>

A server-only module that centralizes data reads and calls `verifySession()` before returning data, returning only safe fields (DTOs). `cache()` from React memoizes the session check per request so many calls in the same render decode the cookie once.
</details>

**8. Describe the OAuth Authorization Code flow as used by Auth.js.**

<details>
<summary>Answer</summary>

Redirect to the provider with client id, scopes, redirect URI, `state` and PKCE challenge; the user consents; provider redirects back with a code; the server verifies `state`, exchanges the code (plus verifier and client secret) for tokens, fetches the profile, creates or links the user, then sets its own session cookie.
</details>

**9. How does Next.js protect Server Actions from CSRF, and what is not covered?**

<details>
<summary>Answer</summary>

Actions only use POST and Next.js compares the `Origin` header to the `Host`/`X-Forwarded-Host`, rejecting mismatches (extra origins via `serverActions.allowedOrigins`). SameSite cookies add defense. Route Handlers are not covered by this check, so you must verify the origin or use CSRF tokens for state-changing handlers.
</details>

**10. A demoted admin can still open admin pages for hours. What likely causes this and how do you fix it?**

<details>
<summary>Answer</summary>

The role is cached inside a long-lived JWT. Fix by shortening token life, refreshing regularly, re-loading the role from the database in the DAL for sensitive operations, or using database sessions that can be updated or revoked immediately.
</details>
