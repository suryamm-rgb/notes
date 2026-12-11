# Express Sessions and Cookies Authentication

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Authentication versus authorization](#1-authentication-versus-authorization)
2. [HTTP is stateless](#2-http-is-stateless)
3. [Cookies basics](#3-cookies-basics)
4. [Cookie attributes](#4-cookie-attributes)
5. [Signed cookies with cookie-parser](#5-signed-cookies-with-cookie-parser)
6. [How server sessions work](#6-how-server-sessions-work)
7. [express-session](#7-express-session)
8. [Session stores and Redis](#8-session-stores-and-redis)
9. [Password hashing](#9-password-hashing)
10. [Register, login, and logout flow](#10-register-login-and-logout-flow)
11. [Protecting routes](#11-protecting-routes)
12. [Session fixation and regeneration](#12-session-fixation-and-regeneration)
13. [CSRF attacks and defenses](#13-csrf-attacks-and-defenses)
14. [Passport local strategy](#14-passport-local-strategy)
15. [Production configuration](#15-production-configuration)
16. [Brute force and account safety](#16-brute-force-and-account-safety)
17. [Testing the auth flow](#17-testing-the-auth-flow)
18. [Common pitfalls](#18-common-pitfalls)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Authentication versus authorization

- **Authentication (authn)**: proving *who you are* (login with email and password).
- **Authorization (authz)**: deciding *what you may do* (only admins can delete users).

This note focuses on authentication using **cookie-based sessions**, the classic and still very solid approach for web apps where the browser and server share a site. Note 13 covers tokens (JWT) and OAuth. Note 14 covers authorization.

The typical flow:

1. User submits credentials.
2. Server verifies them against a stored password **hash**.
3. Server creates a **session** (server-side record) and sends back a **session id** in a cookie.
4. The browser automatically attaches the cookie on later requests.
5. Server looks up the session id and knows who the user is.
6. Logout destroys the session.

---

## 2. HTTP is stateless

Each HTTP request is independent; the server does not remember the previous one. To "remember" a logged-in user we need to attach an identifier to each request. Two common ways:

| Approach       | Where state lives                       | Identifier sent as          |
| -------------- | --------------------------------------- | --------------------------- |
| Server session | On the server (memory, Redis, DB)       | Cookie containing random id |
| Token (JWT)    | In the token itself (client holds it)   | `Authorization` header or cookie |

Server sessions make revocation easy (delete the record) and keep sensitive data off the client. The cost is a lookup per request and a shared store when you run multiple servers.

---

## 3. Cookies basics

A cookie is a small piece of data the server asks the browser to store and send back with every request to the same site.

Server sets a cookie with the `Set-Cookie` response header; the browser returns it with the `Cookie` request header:

```
HTTP/1.1 200 OK
Set-Cookie: theme=dark; Max-Age=3600; Path=/; HttpOnly

GET /dashboard HTTP/1.1
Cookie: theme=dark
```

In Express:

```js
import express from 'express';
import cookieParser from 'cookie-parser';

const app = express();
app.use(cookieParser());

app.get('/set', (req, res) => {
  res.cookie('theme', 'dark', { maxAge: 60 * 60 * 1000, httpOnly: true });
  res.send('cookie set');
});

app.get('/read', (req, res) => {
  res.json(req.cookies);
  // { "theme": "dark" }
});

app.get('/clear', (req, res) => {
  res.clearCookie('theme'); // must use the same path/domain as when set
  res.send('cleared');
});

app.listen(3000);
```

Note: `res.cookie`'s `maxAge` is in **milliseconds** (Express converts it to seconds for `Max-Age`), while `Max-Age` in the raw header is in seconds. This trips people up.

Limits: about 4 KB per cookie and roughly 50 per domain. Cookies are sent on every request, so keep them small. Never store secrets or user data in plain cookies, because the user can read and edit them.

---

## 4. Cookie attributes

Attributes tell the browser how to treat a cookie.

| Attribute  | Purpose                                                                 |
| ---------- | ----------------------------------------------------------------------- |
| `HttpOnly` | JavaScript (`document.cookie`) cannot read it. Mitigates XSS token theft |
| `Secure`   | Only sent over HTTPS                                                    |
| `SameSite` | `Strict`, `Lax`, or `None`: controls cross-site sending (CSRF defense)  |
| `Max-Age` / `Expires` | Lifetime. Without them it is a **session cookie** (deleted when browser closes) |
| `Domain`   | Which hosts receive it. Omit to restrict to the exact host              |
| `Path`     | URL prefix for which it is sent (default: current path directory)       |
| `Partitioned` | CHIPS: separate storage per top-level site, for embedded third-party contexts |
| Prefixes `__Host-`, `__Secure-` | Browser-enforced guarantees          |

**SameSite** in detail:

- `Strict`: never sent on cross-site requests, even when clicking a link from another site (the user would appear logged out on arrival).
- `Lax` (browser default today): sent on cross-site top-level navigations using safe methods (GET link clicks), not on cross-site POSTs, images, or fetches. A good default for sessions.
- `None`: always sent cross-site; requires `Secure`. Needed for true cross-site embedding or APIs on another site.

"Same site" means same registrable domain (`app.example.com` and `api.example.com` are the **same site**, though different origins). A SPA at `app.example.com` calling `api.example.com` can use `SameSite=Lax` cookies.

The `__Host-` prefix is a strong hardening: the cookie must be `Secure`, have `Path=/`, and no `Domain`. This prevents a sibling subdomain from overwriting it.

```js
res.cookie('__Host-sid', value, {
  httpOnly: true,
  secure: true,
  sameSite: 'lax',
  path: '/',
  maxAge: 1000 * 60 * 60 * 24,
});
// Set-Cookie: __Host-sid=...; Max-Age=86400; Path=/; Expires=...; HttpOnly; Secure; SameSite=Lax
```

Recommended defaults for an auth cookie: `HttpOnly; Secure; SameSite=Lax; Path=/`, with a finite lifetime.

Inspect cookies in DevTools: Application tab, Cookies. In `curl`:

```bash
curl -i -c jar.txt -X POST localhost:3000/login -d '...'   # save cookies
curl -b jar.txt localhost:3000/me                           # send cookies
```

---

## 5. Signed cookies with cookie-parser

A **signed cookie** carries an HMAC signature so tampering is detected. The value is still readable (not encrypted).

```js
app.use(cookieParser(process.env.COOKIE_SECRET)); // secret enables signing

app.get('/visit', (req, res) => {
  const count = Number(req.signedCookies.visits ?? 0) + 1;
  res.cookie('visits', String(count), { signed: true, httpOnly: true });
  res.json({ visits: count });
});
// Set-Cookie: visits=s%3A1.Zq3...signature
```

If the client changes the value, `req.signedCookies.visits` becomes `false`. Secret rotation: pass an array, newest first: `cookieParser(['newSecret', 'oldSecret'])`.

Signing proves integrity, not secrecy. Never put sensitive data in it. For anything identity-related, store an opaque random id and keep the data on the server (sessions).

---

## 6. How server sessions work

```
Browser                         Server                        Store
  | POST /login (email, pw)       |                              |
  |------------------------------>| verify password              |
  |                               | create session {userId: 7}   |
  |                               |----------------------------->| sess:abc123 = {...}
  |<------------------------------| Set-Cookie: sid=abc123       |
  |                                                              |
  | GET /me   Cookie: sid=abc123  |                              |
  |------------------------------>| lookup abc123 ------------->|
  |                               |<----------- {userId: 7}      |
  |<------------------------------| 200 { id: 7 }                |
```

Key properties:

- The cookie holds only a **random, unguessable identifier** (at least 128 bits of entropy).
- Real data (user id, cart, flash messages) stays on the server.
- Deleting the server record logs the user out instantly, everywhere that session exists.

---

## 7. express-session

Install:

```bash
npm install express express-session cookie-parser bcrypt
```

Basic setup:

```js
import express from 'express';
import session from 'express-session';

const app = express();
app.use(express.json());

app.use(session({
  name: 'sid',                       // cookie name (default 'connect.sid' leaks the stack)
  secret: process.env.SESSION_SECRET, // used to sign the session id cookie
  resave: false,                     // don't re-save unmodified sessions
  saveUninitialized: false,          // don't create sessions for anonymous visitors
  cookie: {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production', // HTTPS only in prod
    sameSite: 'lax',
    maxAge: 1000 * 60 * 60 * 24 * 7, // 7 days
  },
}));

app.get('/counter', (req, res) => {
  req.session.views = (req.session.views ?? 0) + 1;
  res.json({ views: req.session.views, id: req.sessionID });
});
// 1st call -> { "views": 1, "id": "Vf0..." } (+ Set-Cookie: sid=s%3A...)
// 2nd call with cookie -> { "views": 2, ... }
```

Options explained:

| Option              | Meaning                                                                 |
| ------------------- | ----------------------------------------------------------------------- |
| `secret`            | Signs the cookie. Array allowed for rotation (first signs, all verify)   |
| `resave`            | Force save even if unchanged. Keep `false` unless store needs touch      |
| `saveUninitialized` | Save brand-new, unmodified sessions. Use `false` (privacy, storage, GDPR)|
| `rolling`           | Reset cookie expiry on every response (sliding expiration)               |
| `unset`             | `'destroy'` or `'keep'` when `req.session` is deleted                    |
| `proxy`             | Trust `X-Forwarded-Proto` (needed with `secure` cookies behind a proxy)  |

Behind a reverse proxy or load balancer (Nginx, Heroku, AWS), Express sees plain HTTP, so it refuses to set `Secure` cookies unless you trust the proxy:

```js
app.set('trust proxy', 1); // trust the first proxy hop
```

Session API:

```js
req.session.userId = 7;            // write
req.sessionID;                     // the id
req.session.cookie.maxAge;         // remaining ms
req.session.regenerate(cb);        // new id, empty session
req.session.save(cb);              // force persist now
req.session.touch();               // reset idle timer
req.session.reload(cb);            // re-read from store
req.session.destroy(cb);           // delete
```

The default **MemoryStore** leaks memory, loses sessions on restart, and does not work with more than one process. It is only for development. Use a real store in production.

---

## 8. Session stores and Redis

Stores persist session data. Common choices:

| Store                    | Notes                                         |
| ------------------------ | --------------------------------------------- |
| MemoryStore (default)    | Dev only                                      |
| `connect-redis`          | Most common in production: fast, TTL built in |
| `connect-mongo`          | If you already use MongoDB                    |
| `connect-pg-simple`      | PostgreSQL                                    |
| `better-sqlite3-session-store` | Small apps                              |

Redis setup:

```bash
docker run -d --name redis -p 6379:6379 redis:7
npm install redis connect-redis
```

```js
import session from 'express-session';
import { RedisStore } from 'connect-redis';
import { createClient } from 'redis';

const redisClient = createClient({ url: process.env.REDIS_URL ?? 'redis://localhost:6379' });
redisClient.on('error', (err) => console.error('Redis error', err));
await redisClient.connect();

app.use(session({
  store: new RedisStore({
    client: redisClient,
    prefix: 'sess:',
    ttl: 60 * 60 * 24 * 7, // seconds; defaults to cookie.maxAge when set
  }),
  name: 'sid',
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { httpOnly: true, secure: true, sameSite: 'lax', maxAge: 7 * 24 * 3600 * 1000 },
}));
```

Look at what is stored:

```bash
redis-cli KEYS 'sess:*'
# 1) "sess:Vf0kQ..."
redis-cli GET sess:Vf0kQ...
# {"cookie":{"originalMaxAge":604800000,"expires":"...","httpOnly":true,...},"userId":7}
```

Benefits of Redis: shared by all app instances (horizontal scaling without sticky sessions), automatic expiry, survives app restarts.

Ideas to go further:

- Store only a minimal payload (`userId`, maybe `role`), and load the full user per request when needed so role changes apply immediately.
- To "log out everywhere", keep an index of session ids per user (a Redis set `user:7:sessions`) and delete them all.
- Make Redis failure a conscious decision: with a dead store, requests that need sessions fail. Monitor it.

---

## 9. Password hashing

Never store plaintext passwords, and never use fast hashes (MD5, SHA-256) alone. Use a deliberately **slow, salted, adaptive** algorithm so that stolen hashes are expensive to crack.

| Algorithm | Notes                                                                  |
| --------- | ---------------------------------------------------------------------- |
| **argon2id** | Current OWASP first choice; memory-hard, resists GPU attacks        |
| **bcrypt**   | Battle-tested; cost factor; input limited to 72 bytes               |
| scrypt       | Memory-hard, built into Node `crypto`                               |
| PBKDF2       | Acceptable where FIPS compliance is needed                          |

### bcrypt

```bash
npm install bcrypt
```

```js
import bcrypt from 'bcrypt';

const hash = await bcrypt.hash('hunter2-long-passphrase', 12); // cost 12
console.log(hash);
// $2b$12$Qy3nBq8V0Xw3...  (algorithm $2b, cost $12, 22-char salt, 31-char hash)

console.log(await bcrypt.compare('hunter2-long-passphrase', hash)); // true
console.log(await bcrypt.compare('wrong', hash));                   // false
```

The salt and cost are embedded in the hash string, so you store a single column. Each `hash` call generates a new random salt, so hashing the same password twice gives different strings.

Cost factor: each +1 doubles the time. Pick the highest that keeps login around 250 ms on your hardware (10 to 12 is typical today; use 12+). bcrypt silently truncates passwords at **72 bytes**; enforce a max length (for example 72, or pre-hash).

### argon2

```bash
npm install argon2
```

```js
import argon2 from 'argon2';

const hash = await argon2.hash('hunter2-long-passphrase', {
  type: argon2.argon2id,
  memoryCost: 19456, // KiB (19 MiB), OWASP minimum config
  timeCost: 2,
  parallelism: 1,
});
// $argon2id$v=19$m=19456,t=2,p=1$...salt...$...hash...

await argon2.verify(hash, 'hunter2-long-passphrase'); // true
argon2.needsRehash(hash, { memoryCost: 19456, timeCost: 2 }); // false
```

Upgrading hash parameters over time: on successful login, if `needsRehash` is true, rehash the plaintext you just verified and save it.

Rules of thumb:

1. Hash on the **server**, never trust client-side hashing as a substitute.
2. Use the library's constant-time compare (`compare`/`verify`), not `===`.
3. Enforce a reasonable length policy (minimum 8, prefer 12+, allow long passphrases, max 64 to 128). Check against breached-password lists (HIBP k-anonymity API). Avoid arbitrary composition rules.
4. Hashing is CPU heavy and async in these libraries (it runs in the thread pool), but rate-limit login to avoid CPU exhaustion DoS.
5. Optional **pepper**: a server-side secret HMAC'd with the password before hashing, stored outside the database.

---

## 10. Register, login, and logout flow

User table (SQL or Mongo; here using a simple repository abstraction):

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,
  role TEXT NOT NULL DEFAULT 'user'
);
```

Complete example with an in-memory array to focus on auth logic:

```js
// src/app.js
import express from 'express';
import session from 'express-session';
import bcrypt from 'bcrypt';

export const app = express();
app.set('trust proxy', 1);
app.use(express.json());
app.use(session({
  name: 'sid',
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { httpOnly: true, secure: process.env.NODE_ENV === 'production', sameSite: 'lax', maxAge: 864e5 },
}));

const users = []; // replace with a real database

// A dummy hash so that unknown-email logins take as long as real ones (timing safety)
const DUMMY_HASH = await bcrypt.hash('not-a-real-password', 12);

app.post('/register', async (req, res) => {
  const { email, password } = req.body ?? {};
  if (typeof email !== 'string' || typeof password !== 'string' ||
      password.length < 8 || password.length > 72) {
    return res.status(400).json({ error: 'Invalid input' });
  }
  const normalized = email.trim().toLowerCase();
  if (users.some(u => u.email === normalized)) {
    return res.status(409).json({ error: 'Email already registered' });
  }
  const user = {
    id: users.length + 1,
    email: normalized,
    passwordHash: await bcrypt.hash(password, 12),
    role: 'user',
  };
  users.push(user);
  res.status(201).json({ id: user.id, email: user.email });
});

app.post('/login', async (req, res, next) => {
  const { email, password } = req.body ?? {};
  if (typeof email !== 'string' || typeof password !== 'string') {
    return res.status(400).json({ error: 'Invalid input' });
  }
  const user = users.find(u => u.email === email.trim().toLowerCase());
  // Always run compare, even for unknown users, so response time doesn't reveal if the email exists
  const ok = await bcrypt.compare(password, user?.passwordHash ?? DUMMY_HASH);
  if (!user || !ok) {
    return res.status(401).json({ error: 'Invalid credentials' }); // same message for both
  }

  // Prevent session fixation: issue a fresh session id on privilege change
  req.session.regenerate((err) => {
    if (err) return next(err);
    req.session.userId = user.id;
    req.session.save((err2) => {
      if (err2) return next(err2);
      res.json({ id: user.id, email: user.email });
    });
  });
});
// POST /login {"email":"a@x.com","password":"correct horse"}
// 200 {"id":1,"email":"a@x.com"}   Set-Cookie: sid=s%3A...; HttpOnly; SameSite=Lax

app.get('/me', requireAuth, (req, res) => {
  res.json({ id: req.user.id, email: req.user.email, role: req.user.role });
});

app.post('/logout', (req, res, next) => {
  req.session.destroy((err) => {
    if (err) return next(err);
    res.clearCookie('sid');   // same name (and path/options) as the session cookie
    res.status(204).end();
  });
});

function requireAuth(req, res, next) {
  const user = users.find(u => u.id === req.session.userId);
  if (!user) return res.status(401).json({ error: 'Not authenticated' });
  req.user = user;
  next();
}
```

Security details embedded above:

- **Generic error message** (`Invalid credentials`) so attackers cannot enumerate accounts. (Registration still reveals duplicates; for high-privacy apps respond identically and email the owner instead.)
- **Constant-time work** with the dummy hash to reduce timing leaks.
- **Regenerate** the session at login.
- **Destroy** the session and clear the cookie at logout. Logout should be a `POST` (or `DELETE`), not a `GET`, so that an image tag on another site cannot log users out.
- Normalize email (trim, lowercase) consistently on register and login.

Do not use `req.session.user = userObject`; store only the id so data stays fresh and the session stays small.

---

## 11. Protecting routes

Authentication middleware gates access:

```js
function requireAuth(req, res, next) {
  if (!req.session.userId) return res.status(401).json({ error: 'Login required' });
  next();
}

app.get('/dashboard', requireAuth, (req, res) => res.json({ secret: 'data' }));

// Protect an entire router
import { Router } from 'express';
const adminRouter = Router();
adminRouter.use(requireAuth);
adminRouter.get('/stats', (req, res) => res.json({}));
app.use('/admin', adminRouter);
```

Load the user once per request and attach it:

```js
app.use(async (req, res, next) => {
  if (req.session.userId) {
    req.user = await db.users.findById(req.session.userId); // may be null if deleted
    if (!req.user) return req.session.destroy(() => next());
  }
  next();
});
```

401 versus 403:

- **401 Unauthorized**: not authenticated (no or invalid credentials).
- **403 Forbidden**: authenticated, but not allowed.

For HTML apps redirect to `/login` instead of returning JSON:

```js
if (!req.session.userId) return res.redirect(`/login?next=${encodeURIComponent(req.originalUrl)}`);
```

When honoring a `next` redirect target after login, validate that it is a relative path on your own site to avoid **open redirects**:

```js
const safe = typeof next === 'string' && next.startsWith('/') && !next.startsWith('//');
res.redirect(safe ? next : '/');
```

---

## 12. Session fixation and regeneration

**Session fixation**: an attacker obtains a valid (anonymous) session id, tricks the victim into using it (for example by planting the cookie or a URL parameter), and waits. When the victim logs in, the server attaches the identity to that **same** session id, which the attacker already knows. The attacker is now logged in as the victim.

```
1. Attacker visits site -> gets sid=AAA (anonymous)
2. Attacker plants sid=AAA in victim's browser (via subdomain cookie, XSS, shared computer)
3. Victim logs in: server sets session AAA .userId = victim
4. Attacker uses sid=AAA -> authenticated as victim
```

Defense: **regenerate the session id whenever privilege changes** (login, logout, role elevation, password change).

```js
req.session.regenerate((err) => {
  if (err) return next(err);
  req.session.userId = user.id;
  req.session.save(() => res.json({ ok: true }));
});
```

`regenerate` destroys the old session and issues a new id and cookie. Additional defenses:

- Never accept session ids from URLs or request bodies (express-session reads only the cookie).
- Use `__Host-` cookie prefix to stop sibling subdomains from planting cookies.
- Set `saveUninitialized: false` so anonymous sessions are not even created unnecessarily.
- Absolute session lifetime plus idle timeout. Example: store `createdAt` and reject if older than 12 hours regardless of activity.

```js
app.use((req, res, next) => {
  const s = req.session;
  if (s.userId && Date.now() - s.createdAt > 12 * 3600 * 1000) {
    return s.destroy(() => res.status(401).json({ error: 'Session expired' }));
  }
  next();
});
// set s.createdAt = Date.now() during login
```

Also consider binding the session to loose client traits (like user agent) to detect theft, but avoid IP binding because mobile users change IPs.

---

## 13. CSRF attacks and defenses

**CSRF (Cross-Site Request Forgery)**: because browsers attach cookies automatically, a malicious site can cause a victim's browser to send an authenticated request to your site.

```html
<!-- On evil.com, victim is logged into bank.com -->
<form action="https://bank.com/transfer" method="POST" id="f">
  <input name="to" value="attacker"><input name="amount" value="1000">
</form>
<script>document.getElementById('f').submit()</script>
```

The browser sends the bank cookie along; the server thinks it is a legitimate request. CSRF only affects **cookie-based** auth (or any credential the browser adds automatically). It does not work against `Authorization` headers that JavaScript adds manually, since the attacker cannot read or set them cross-origin.

Layers of defense:

1. **SameSite cookies**: `Lax` blocks cookies on cross-site POSTs (modern browsers). Strong baseline, but do not rely on it alone (older browsers, subdomain attacks, same-site attackers).
2. **Never change state with GET**. `Lax` allows cookies on top-level GET navigations.
3. **CSRF tokens** (synchronizer token pattern): a random token tied to the session, required on every state-changing request.
4. **Check `Origin` / `Referer`** headers for unsafe methods.
5. **Custom header requirement** for APIs (for example `X-Requested-With`), which forces a CORS preflight that the attacker's origin fails. Requires correct CORS configuration (no wildcard with credentials).

Maintained packages: `csrf-csrf` (double-submit cookie) and `csrf-sync` (synchronizer). The old `csurf` package is **deprecated and archived**, so avoid it.

Synchronizer token with `csrf-sync`:

```bash
npm install csrf-sync
```

```js
import { csrfSync } from 'csrf-sync';

const { csrfSynchronisedProtection, generateToken } = csrfSync({
  getTokenFromRequest: (req) => req.headers['x-csrf-token'] ?? req.body?._csrf,
});

app.use(csrfSynchronisedProtection); // after session middleware; checks POST/PUT/PATCH/DELETE

app.get('/csrf-token', (req, res) => {
  res.json({ token: generateToken(req) }); // token stored in session, returned to the page
});

// Client
// const { token } = await (await fetch('/csrf-token')).json();
// fetch('/transfer', { method:'POST', headers: { 'x-csrf-token': token, 'content-type':'application/json' }, body: ... })

// Missing/invalid token -> 403 "invalid csrf token"
```

Hand-rolled equivalent to understand the idea:

```js
import crypto from 'node:crypto';

app.use((req, res, next) => {
  req.session.csrf ??= crypto.randomBytes(32).toString('hex');
  res.locals.csrfToken = req.session.csrf;
  next();
});

function verifyCsrf(req, res, next) {
  if (['GET', 'HEAD', 'OPTIONS'].includes(req.method)) return next();
  const sent = Buffer.from(req.get('x-csrf-token') ?? '');
  const real = Buffer.from(req.session.csrf);
  if (sent.length !== real.length || !crypto.timingSafeEqual(sent, real)) {
    return res.status(403).json({ error: 'Bad CSRF token' });
  }
  next();
}
app.use(verifyCsrf);
```

Server-rendered forms include it as a hidden input:

```html
<form method="post" action="/transfer">
  <input type="hidden" name="_csrf" value="<%= csrfToken %>">
</form>
```

Origin check (simple and effective extra layer):

```js
const ALLOWED = new Set(['https://app.example.com']);
app.use((req, res, next) => {
  if (['POST', 'PUT', 'PATCH', 'DELETE'].includes(req.method)) {
    const origin = req.get('origin');
    if (origin && !ALLOWED.has(origin)) return res.status(403).json({ error: 'Bad origin' });
  }
  next();
});
```

Login CSRF also exists (attacker logs the victim into the attacker's account); protect the login form too.

---

## 14. Passport local strategy

**Passport** is middleware that standardizes authentication with pluggable **strategies** (local, Google, GitHub, JWT, and hundreds more). The **local** strategy verifies username and password.

```bash
npm install passport passport-local
```

Complete setup:

```js
import express from 'express';
import session from 'express-session';
import passport from 'passport';
import { Strategy as LocalStrategy } from 'passport-local';
import bcrypt from 'bcrypt';

const app = express();
app.use(express.json());
app.use(session({
  name: 'sid', secret: process.env.SESSION_SECRET,
  resave: false, saveUninitialized: false,
  cookie: { httpOnly: true, sameSite: 'lax', secure: process.env.NODE_ENV === 'production' },
}));
app.use(passport.initialize());
app.use(passport.session()); // restores req.user from the session on each request

// 1. How to verify credentials
passport.use(new LocalStrategy(
  { usernameField: 'email', passwordField: 'password' }, // map body field names
  async (email, password, done) => {
    try {
      const user = await db.users.findByEmail(email.toLowerCase());
      const ok = await bcrypt.compare(password, user?.passwordHash ?? DUMMY_HASH);
      if (!user || !ok) return done(null, false, { message: 'Invalid credentials' });
      return done(null, user);       // success
    } catch (err) {
      return done(err);              // server error
    }
  }
));

// 2. What to store in the session (keep it tiny)
passport.serializeUser((user, done) => done(null, user.id));

// 3. How to turn the stored value back into req.user on every request
passport.deserializeUser(async (id, done) => {
  try {
    done(null, (await db.users.findById(id)) ?? false);
  } catch (err) {
    done(err);
  }
});

// Login route
app.post('/login', (req, res, next) => {
  passport.authenticate('local', (err, user, info) => {
    if (err) return next(err);
    if (!user) return res.status(401).json({ error: info?.message ?? 'Login failed' });
    req.logIn(user, (err2) => {          // passport 0.6+ regenerates the session here
      if (err2) return next(err2);
      res.json({ id: user.id, email: user.email });
    });
  })(req, res, next);
});

// Protected route
const ensureAuth = (req, res, next) =>
  req.isAuthenticated() ? next() : res.status(401).json({ error: 'Login required' });

app.get('/me', ensureAuth, (req, res) => res.json({ id: req.user.id, email: req.user.email }));

// Logout (passport 0.6+ requires a callback)
app.post('/logout', (req, res, next) => {
  req.logout((err) => {
    if (err) return next(err);
    req.session.destroy(() => {
      res.clearCookie('sid');
      res.status(204).end();
    });
  });
});
```

How it fits together:

- `passport.authenticate('local')` runs the verify callback.
- `serializeUser` is called once at login; its output goes into `req.session.passport.user`.
- `deserializeUser` is called on **every** request that has a session, populating `req.user`. This is an extra database lookup per request; cache if needed.
- `req.isAuthenticated()` tells whether `req.user` exists.

Since passport 0.6, `req.logout` is asynchronous and `req.logIn` regenerates the session (protection against fixation). With Express 4 or 5 both work.

If you do not need the plugin ecosystem, the hand-written flow from section 10 is perfectly fine and has fewer moving parts. Passport shines when you add multiple login methods (local plus Google plus GitHub), which is covered in note 13.

---

## 15. Production configuration

```js
import helmet from 'helmet';

const isProd = process.env.NODE_ENV === 'production';

if (isProd) app.set('trust proxy', 1);
app.use(helmet());
app.use(session({
  store: new RedisStore({ client: redisClient }),
  name: isProd ? '__Host-sid' : 'sid',      // __Host- requires Secure, Path=/, no Domain
  secret: [process.env.SESSION_SECRET, process.env.SESSION_SECRET_OLD].filter(Boolean),
  resave: false,
  saveUninitialized: false,
  rolling: true,                             // sliding idle timeout
  cookie: {
    httpOnly: true,
    secure: isProd,
    sameSite: 'lax',
    maxAge: 30 * 60 * 1000,                  // 30 minutes idle
  },
}));
```

Checklist:

- Secret: long (32+ random bytes), from environment or a secrets manager, rotated with the array form.
- `secure: true` plus `trust proxy` correctly configured, or the cookie will silently never be set.
- Redis (or other) store, not MemoryStore.
- Idle timeout (`rolling` with short `maxAge`) plus an absolute max lifetime.
- Different cookie names per app on the same domain to avoid collisions.
- CORS with credentials: if your SPA is on another origin you need `credentials: true`, a specific (non-wildcard) origin, and the client must send `credentials: 'include'`. And for cross-site (not just cross-origin) setups, `SameSite=None; Secure`.
- Terminate TLS everywhere; add HSTS (helmet does this).

Generate a secret:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
```

---

## 16. Brute force and account safety

Add rate limiting on login routes:

```js
import rateLimit from 'express-rate-limit';

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,                    // 10 attempts per IP per window
  standardHeaders: 'draft-7',
  legacyHeaders: false,
  message: { error: 'Too many attempts, try later' },
});
app.post('/login', loginLimiter, loginHandler);
// After 10 requests: 429 { "error": "Too many attempts, try later" }
```

IP limits alone are weak against distributed attacks. Also:

- Limit per account (identifier), with progressive delays or temporary lockout. Be careful that lockout can be abused to lock out real users; prefer throttling plus notifications.
- Offer multi-factor authentication (TOTP, WebAuthn passkeys).
- Notify users of new logins and password changes.
- Password reset: use a random single-use token (store only its hash), a short expiry, and invalidate all sessions after reset.
- Re-authenticate (ask for password again) before sensitive actions such as changing email or password.
- On password change, destroy other sessions for that user.

Reset token example:

```js
import crypto from 'node:crypto';

const token = crypto.randomBytes(32).toString('base64url');           // send in email link
const tokenHash = crypto.createHash('sha256').update(token).digest('hex'); // store this
// save { userId, tokenHash, expiresAt: Date.now() + 15*60*1000 }
```

---

## 17. Testing the auth flow

With Supertest, an `agent` keeps cookies between requests:

```js
import request from 'supertest';
import { app } from '../src/app.js';
import { test } from 'node:test';
import assert from 'node:assert/strict';

test('login, access protected route, logout', async () => {
  const agent = request.agent(app);

  await agent.post('/register').send({ email: 'a@x.com', password: 'correct horse battery' }).expect(201);
  await agent.get('/me').expect(401);                                  // not logged in yet

  const res = await agent.post('/login').send({ email: 'a@x.com', password: 'correct horse battery' }).expect(200);
  assert.match(res.headers['set-cookie'][0], /HttpOnly/);

  await agent.get('/me').expect(200);                                  // cookie reused automatically
  await agent.post('/logout').expect(204);
  await agent.get('/me').expect(401);
});
```

Run with `node --test`. Also test: wrong password gives 401 with the same message as unknown email, session id changes after login, and cookies carry the expected flags.

---

## 18. Common pitfalls

1. **Using MemoryStore in production**. Memory leak, no scaling.
2. **Hard-coded or weak secrets** committed to git.
3. **Forgetting `trust proxy`** so `secure` cookies are never set behind a load balancer.
4. **Not regenerating the session on login** (fixation).
5. **Storing the whole user object in the session**. Stale data and bloat.
6. **Logout via GET**, or forgetting to clear the cookie.
7. **Fast hashes (SHA-256, MD5)** for passwords.
8. **Different messages for unknown email vs wrong password**.
9. **Skipping CSRF protection** on cookie-authenticated state-changing routes.
10. **`SameSite=None` without need**, or `cors({ origin: '*', credentials: true })` (browsers reject it, and a reflected origin is dangerous).
11. **Storing sensitive data in plain or only-signed cookies**.
12. **`clearCookie` options mismatch**: path or domain must match those used to set the cookie.
13. **Long-lived sessions without absolute expiry**.
14. **bcrypt on passwords over 72 bytes** silently truncating.

---

## Quick Cheat Sheet

```js
// Cookie
res.cookie('name', 'value', { httpOnly: true, secure: true, sameSite: 'lax', maxAge: ms });
res.clearCookie('name');

// Session
app.use(session({ name, secret, resave: false, saveUninitialized: false,
  store, cookie: { httpOnly: true, secure: true, sameSite: 'lax', maxAge } }));
req.session.userId = id;
req.session.regenerate(cb);   // on login
req.session.destroy(cb);      // on logout (+ clearCookie)

// Password
await bcrypt.hash(pw, 12);  await bcrypt.compare(pw, hash);
await argon2.hash(pw);      await argon2.verify(hash, pw);

// Passport
passport.use(new LocalStrategy(verify));
passport.serializeUser / deserializeUser
req.logIn / req.logout(cb) / req.isAuthenticated()
```

| Threat             | Defense                                             |
| ------------------ | --------------------------------------------------- |
| XSS cookie theft   | `HttpOnly`, CSP, output escaping                    |
| Sniffing           | `Secure`, HTTPS, HSTS                               |
| CSRF               | `SameSite`, CSRF tokens, Origin check, no GET writes |
| Session fixation   | `regenerate` on login                               |
| Brute force        | Rate limit, throttle, MFA                           |
| DB leak            | argon2id or bcrypt with salt                        |
| Account enumeration| Generic errors, constant-time compare               |

---

## Practice Questions

1. What is the difference between a session cookie and a persistent cookie?

<details><summary>Answer</summary>

A session cookie has no `Max-Age` or `Expires`, so the browser deletes it when the browser closes. A persistent cookie has an expiry and survives restarts until that time. Do not confuse either with a server-side "session", which is the stored data keyed by the id in the cookie.
</details>

2. What do `HttpOnly`, `Secure`, and `SameSite=Lax` each protect against?

<details><summary>Answer</summary>

`HttpOnly` stops JavaScript from reading the cookie (limits XSS theft). `Secure` ensures it is only sent over HTTPS (prevents sniffing). `SameSite=Lax` withholds it from most cross-site requests such as cross-site POSTs (reduces CSRF).
</details>

3. Why is the default MemoryStore unsuitable for production?

<details><summary>Answer</summary>

It leaks memory over time, loses all sessions when the process restarts, and is not shared between multiple processes or servers. Use Redis or another persistent shared store.
</details>

4. Why use bcrypt or argon2 instead of SHA-256 for passwords?

<details><summary>Answer</summary>

SHA-256 is extremely fast, so attackers can test billions of guesses per second. bcrypt and argon2 are deliberately slow, salted per password, and tunable (argon2 is also memory-hard), which makes cracking stolen hashes far more expensive.
</details>

5. Explain session fixation and how to prevent it in express-session.

<details><summary>Answer</summary>

An attacker makes a victim authenticate under a session id the attacker already knows. Prevent it by calling `req.session.regenerate()` at login (and other privilege changes) so a fresh, unknown id is issued, and by not accepting session ids from URLs.
</details>

6. Why does CSRF not affect an API that authenticates with an `Authorization: Bearer` header set by JavaScript?

<details><summary>Answer</summary>

Browsers do not automatically attach that header to cross-site requests; the attacker's page cannot read or set it for your origin. CSRF exploits credentials the browser sends automatically, like cookies.
</details>

7. Why should login return the same error for an unknown email and a wrong password?

<details><summary>Answer</summary>

Different messages (or response times) let attackers enumerate which emails have accounts. A generic message plus a dummy hash comparison keeps behavior indistinguishable.
</details>

8. What do `serializeUser` and `deserializeUser` do in Passport?

<details><summary>Answer</summary>

`serializeUser` decides what small value (usually the user id) is stored in the session at login. `deserializeUser` runs on every authenticated request to turn that value back into the full user object assigned to `req.user`.
</details>

9. Your cookies work locally but are never set in production behind Nginx. What is the likely cause?

<details><summary>Answer</summary>

`secure: true` cookies are not set because Express sees plain HTTP from the proxy. Set `app.set('trust proxy', 1)` and ensure the proxy forwards `X-Forwarded-Proto: https`.
</details>

10. How should logout be implemented, and why not as a GET?

<details><summary>Answer</summary>

Use POST (or DELETE), destroy the server session with `req.session.destroy`, and clear the cookie with the same options used to set it. GET requests can be triggered cross-site by images or links (forced logout) and may be prefetched or cached.
</details>
