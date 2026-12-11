# Express JWT and OAuth

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why tokens](#1-why-tokens)
2. [JWT structure](#2-jwt-structure)
3. [Signing algorithms](#3-signing-algorithms)
4. [Creating and verifying JWTs](#4-creating-and-verifying-jwts)
5. [Access and refresh tokens](#5-access-and-refresh-tokens)
6. [Refresh token rotation](#6-refresh-token-rotation)
7. [Where to store tokens](#7-where-to-store-tokens)
8. [Verification middleware](#8-verification-middleware)
9. [A complete JWT auth API](#9-a-complete-jwt-auth-api)
10. [Revocation and logout](#10-revocation-and-logout)
11. [JWT pitfalls](#11-jwt-pitfalls)
12. [OAuth 2.0 concepts](#12-oauth-20-concepts)
13. [Authorization code flow with PKCE](#13-authorization-code-flow-with-pkce)
14. [OpenID Connect](#14-openid-connect)
15. [Google login with Passport](#15-google-login-with-passport)
16. [Google login without Passport](#16-google-login-without-passport)
17. [Linking accounts and sessions after OAuth](#17-linking-accounts-and-sessions-after-oauth)
18. [Choosing between sessions and JWT](#18-choosing-between-sessions-and-jwt)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Why tokens

In note 12 the server remembered users with **sessions**. A **token** approach is stateless: the server issues a signed token, and later only verifies the signature. There is no session store lookup.

Where tokens help:

- APIs consumed by mobile apps and SPAs on other domains
- Microservices that must verify identity without sharing a session store
- Delegated access (letting a third-party app act for a user), which is **OAuth**

Cost: a token cannot be revoked easily before it expires (the server holds no state to delete). The patterns in this note (short lifetimes, refresh tokens, rotation, deny lists) address that.

---

## 2. JWT structure

A **JSON Web Token (JWT)** is three Base64URL parts joined by dots:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI3Iiwicm9sZSI6InVzZXIiLCJleHAiOjE3MzQwMDAwMDB9.Xq1...signature
   header                             payload                                                    signature
```

Decoded:

```json
// header
{ "alg": "HS256", "typ": "JWT" }

// payload (claims)
{ "sub": "7", "role": "user", "iat": 1733996400, "exp": 1733997300, "iss": "my-api", "aud": "my-web" }
```

Signature: `HMAC_SHA256(base64url(header) + "." + base64url(payload), secret)`.

Registered claims:

| Claim | Meaning                            |
| ----- | ---------------------------------- |
| `iss` | Issuer                             |
| `sub` | Subject (user id)                  |
| `aud` | Intended audience                  |
| `exp` | Expiration time (seconds since epoch) |
| `nbf` | Not valid before                   |
| `iat` | Issued at                          |
| `jti` | Unique token id                    |

**Important**: the payload is only **encoded**, not encrypted. Anyone can decode it:

```js
const payload = JSON.parse(Buffer.from(token.split('.')[1], 'base64url').toString());
console.log(payload); // { sub: '7', role: 'user', ... }
```

Never put passwords, secrets, or sensitive personal data in a JWT. The signature only guarantees the content was not modified. (JWE is the encrypted variant, rarely needed.)

---

## 3. Signing algorithms

| Algorithm | Type        | Key                          | Typical use                           |
| --------- | ----------- | ---------------------------- | ------------------------------------- |
| HS256     | Symmetric (HMAC) | One shared secret       | Single service signs and verifies     |
| RS256     | Asymmetric (RSA) | Private key signs, public key verifies | Many services verify; identity providers |
| ES256     | Asymmetric (ECDSA) | EC key pair            | Smaller and faster than RSA           |
| EdDSA     | Asymmetric  | Ed25519 key pair             | Modern, fast                          |

Symmetric: whoever can verify can also forge. Fine when only your API does both. Asymmetric: publish the public key (often as a **JWKS** endpoint at `/.well-known/jwks.json`) so other services verify tokens but cannot create them.

Generate keys:

```bash
# HS256 secret
node -e "console.log(require('crypto').randomBytes(64).toString('base64url'))"

# ES256 key pair
openssl ecparam -name prime256v1 -genkey -noout -out private.pem
openssl ec -in private.pem -pubout -out public.pem
```

**Never** accept `alg: none` and never let the token's header pick the algorithm. Always pin the allowed algorithms on verification (the library option `algorithms: ['HS256']`).

---

## 4. Creating and verifying JWTs

Two good libraries: `jsonwebtoken` (most common) and `jose` (modern, standards complete, works in all runtimes). Examples with `jsonwebtoken`:

```bash
npm install jsonwebtoken
```

```js
import jwt from 'jsonwebtoken';

const SECRET = process.env.JWT_SECRET; // 32+ random bytes

const token = jwt.sign(
  { sub: '7', role: 'user' },
  SECRET,
  { algorithm: 'HS256', expiresIn: '15m', issuer: 'my-api', audience: 'my-web' }
);
console.log(token);
// eyJhbGciOiJIUzI1NiIs...

try {
  const claims = jwt.verify(token, SECRET, {
    algorithms: ['HS256'],     // pin the algorithm
    issuer: 'my-api',
    audience: 'my-web',
  });
  console.log(claims);
  // { sub: '7', role: 'user', iat: 1733996400, exp: 1733997300, aud: 'my-web', iss: 'my-api' }
} catch (err) {
  console.log(err.name, err.message);
  // TokenExpiredError jwt expired
  // JsonWebTokenError invalid signature
  // NotBeforeError jwt not active
}
```

`jwt.decode(token)` only decodes without verifying. Never trust it for authentication.

Same thing with `jose` (async, Web Crypto based):

```js
import { SignJWT, jwtVerify } from 'jose';

const key = new TextEncoder().encode(process.env.JWT_SECRET);

const token = await new SignJWT({ role: 'user' })
  .setProtectedHeader({ alg: 'HS256' })
  .setSubject('7')
  .setIssuedAt()
  .setIssuer('my-api')
  .setAudience('my-web')
  .setExpirationTime('15m')
  .sign(key);

const { payload } = await jwtVerify(token, key, { issuer: 'my-api', audience: 'my-web', algorithms: ['HS256'] });
console.log(payload.sub); // '7'
```

Verifying tokens from an identity provider through JWKS:

```js
import { createRemoteJWKSet, jwtVerify } from 'jose';

const JWKS = createRemoteJWKSet(new URL('https://example.auth0.com/.well-known/jwks.json'));
const { payload } = await jwtVerify(token, JWKS, { issuer: 'https://example.auth0.com/', audience: 'my-api' });
```

The `kid` (key id) header selects the right key from the set, and keys are cached and refreshed automatically.

---

## 5. Access and refresh tokens

A single long-lived JWT is dangerous: if stolen, it works until it expires and cannot be revoked. The standard pattern uses two tokens:

| Token         | Lifetime        | Purpose                          | Sent to                    |
| ------------- | --------------- | -------------------------------- | -------------------------- |
| Access token  | Short (5 to 15 min) | Authorize API calls          | Every API request          |
| Refresh token | Long (days to weeks) | Obtain new access tokens    | Only the token endpoint    |

Flow:

```
1. POST /login            -> { accessToken (15m), refreshToken (7d) }
2. GET /api/data   Authorization: Bearer <accessToken>        -> 200
3. ... 15 minutes later ...
4. GET /api/data   (expired)                                   -> 401
5. POST /refresh   { refreshToken }                            -> { new accessToken, new refreshToken }
6. Retry request with new access token                         -> 200
```

Benefits: a stolen access token is useful for minutes only. The refresh token is exposed rarely (one endpoint) and, being stored server-side as a record or hash, can be revoked.

Refresh tokens can be either JWTs or **opaque random strings** stored in a database. Opaque tokens are preferred: simple, revocable, and nothing to decode.

```js
import crypto from 'node:crypto';
const refreshToken = crypto.randomBytes(48).toString('base64url');
const hash = crypto.createHash('sha256').update(refreshToken).digest('hex');
// Store `hash` (never the raw token), plus userId, expiresAt, familyId, revokedAt
```

Hashing with SHA-256 (not bcrypt) is fine here because the token already has high entropy.

---

## 6. Refresh token rotation

**Rotation** means each refresh request returns a **new** refresh token and invalidates the old one. This limits the use of a stolen token and enables **reuse detection**.

Data model:

```sql
CREATE TABLE refresh_tokens (
  id          SERIAL PRIMARY KEY,
  user_id     INTEGER NOT NULL,
  family_id   UUID NOT NULL,        -- all tokens descended from one login
  token_hash  TEXT NOT NULL UNIQUE,
  expires_at  TIMESTAMPTZ NOT NULL,
  used_at     TIMESTAMPTZ,          -- set when exchanged
  revoked_at  TIMESTAMPTZ
);
```

Algorithm on `POST /auth/refresh`:

1. Hash the presented token and look it up.
2. Not found, expired, or revoked: respond 401.
3. If it was **already used** (`used_at` is set): someone is replaying an old token, so either the client or a thief has it. **Revoke the entire family** and respond 401. The legitimate user must log in again.
4. Otherwise mark it used, create a new token in the same family, and return a new access token and refresh token.

```js
app.post('/auth/refresh', async (req, res) => {
  const presented = req.cookies.refresh_token;
  if (!presented) return res.status(401).json({ error: 'No refresh token' });

  const hash = sha256(presented);
  const row = await db.refreshTokens.findByHash(hash);

  if (!row || row.expiresAt < new Date() || row.revokedAt) {
    return res.status(401).json({ error: 'Invalid refresh token' });
  }
  if (row.usedAt) {
    await db.refreshTokens.revokeFamily(row.familyId);       // reuse detected
    return res.status(401).json({ error: 'Token reuse detected' });
  }

  // Atomically mark as used (guard against two parallel refreshes with the same token)
  const claimed = await db.refreshTokens.markUsed(row.id);    // UPDATE ... WHERE id=$1 AND used_at IS NULL
  if (!claimed) return res.status(401).json({ error: 'Invalid refresh token' });

  const user = await db.users.findById(row.userId);
  const tokens = await issueTokens(user, row.familyId);       // creates new row in same family
  setRefreshCookie(res, tokens.refreshToken);
  res.json({ accessToken: tokens.accessToken });
});
```

Practical wrinkle: multiple browser tabs may refresh at the same instant with the same token and trip reuse detection. Mitigate with a short **grace window** (accept the previous token again for a few seconds) or coordinate refreshes in the client (a single in-flight refresh promise).

Also set an **absolute lifetime** on a family (for example 30 days), so rotation cannot extend a session forever.

---

## 7. Where to store tokens

On the client the options are:

| Storage                       | XSS risk                     | CSRF risk                 | Notes                              |
| ----------------------------- | ---------------------------- | ------------------------- | ---------------------------------- |
| `localStorage` / `sessionStorage` | **High**: any script can read it | None (not automatic) | Simple, but a single XSS leaks everything |
| In-memory JS variable         | Lower (lost on refresh, but XSS can still call the API) | None | Pair with a refresh cookie       |
| `HttpOnly; Secure; SameSite` cookie | JS cannot read it     | Needs CSRF defenses       | Best for browser apps              |
| Mobile secure storage (Keychain, Keystore) | n/a             | n/a                       | For native apps                    |

A widely recommended pattern for browser SPAs:

- **Access token**: returned in the JSON response, kept **in memory** only, sent in the `Authorization` header.
- **Refresh token**: set as an `HttpOnly; Secure; SameSite` cookie scoped to the refresh path.

```js
function setRefreshCookie(res, token) {
  res.cookie('refresh_token', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',                 // or 'lax'; use 'none' only for cross-site
    path: '/auth',                      // only sent to /auth/* endpoints
    maxAge: 7 * 24 * 60 * 60 * 1000,
  });
}
```

On page load the SPA calls `POST /auth/refresh` (cookie sent automatically) to obtain an access token. Because the refresh endpoint is cookie-authenticated, protect it from CSRF (`SameSite`, Origin check, or require a custom header). The API endpoints are not CSRF-prone since they need the bearer header.

An XSS attacker can still use the in-memory token while your page is open, so XSS prevention (CSP, escaping) remains essential. Tokens in cookies simply avoid wholesale theft for later use.

---

## 8. Verification middleware

```js
// src/middleware/auth.js
import jwt from 'jsonwebtoken';

export function authenticate(req, res, next) {
  const header = req.get('authorization') ?? '';
  const [scheme, token] = header.split(' ');

  if (scheme !== 'Bearer' || !token) {
    return res.status(401).set('WWW-Authenticate', 'Bearer').json({ error: 'Missing bearer token' });
  }

  try {
    const claims = jwt.verify(token, process.env.JWT_SECRET, {
      algorithms: ['HS256'],
      issuer: 'my-api',
      audience: 'my-web',
    });
    req.auth = { userId: claims.sub, role: claims.role };
    next();
  } catch (err) {
    const expired = err.name === 'TokenExpiredError';
    return res
      .status(401)
      .set('WWW-Authenticate', `Bearer error="invalid_token"${expired ? ', error_description="expired"' : ''}`)
      .json({ error: expired ? 'Token expired' : 'Invalid token' });
  }
}

export const requireRole = (...roles) => (req, res, next) =>
  roles.includes(req.auth?.role) ? next() : res.status(403).json({ error: 'Forbidden' });
```

Usage:

```js
app.get('/api/profile', authenticate, (req, res) => res.json({ userId: req.auth.userId }));
app.delete('/api/users/:id', authenticate, requireRole('admin'), deleteUser);
```

The client reacts to the specific 401 for "expired" by refreshing once and retrying:

```js
// browser fetch wrapper
let accessToken = null;
let refreshing = null;

async function api(path, opts = {}) {
  const doFetch = () => fetch(path, { ...opts, headers: { ...opts.headers, Authorization: `Bearer ${accessToken}` } });
  let res = await doFetch();
  if (res.status === 401) {
    refreshing ??= fetch('/auth/refresh', { method: 'POST', credentials: 'include' })
      .then(r => r.ok ? r.json() : Promise.reject(new Error('login required')))
      .then(d => { accessToken = d.accessToken; })
      .finally(() => { refreshing = null; });   // one refresh shared by concurrent calls
    await refreshing;
    res = await doFetch();
  }
  return res;
}
```

Keep claims minimal. If a user's role changes, an access token carrying the old role stays valid until expiry (at most 15 minutes). For sensitive routes, re-check the role in the database.

---

## 9. A complete JWT auth API

```js
// src/auth.js
import express from 'express';
import cookieParser from 'cookie-parser';
import jwt from 'jsonwebtoken';
import bcrypt from 'bcrypt';
import crypto from 'node:crypto';
import { authenticate } from './middleware/auth.js';

const router = express.Router();
router.use(cookieParser());

const sha256 = (s) => crypto.createHash('sha256').update(s).digest('hex');
const DUMMY_HASH = await bcrypt.hash('dummy-password', 12);

function signAccessToken(user) {
  return jwt.sign({ role: user.role }, process.env.JWT_SECRET, {
    algorithm: 'HS256', expiresIn: '15m', subject: String(user.id),
    issuer: 'my-api', audience: 'my-web',
  });
}

async function issueTokens(user, familyId = crypto.randomUUID()) {
  const refreshToken = crypto.randomBytes(48).toString('base64url');
  await db.refreshTokens.insert({
    userId: user.id, familyId, tokenHash: sha256(refreshToken),
    expiresAt: new Date(Date.now() + 7 * 864e5),
  });
  return { accessToken: signAccessToken(user), refreshToken, familyId };
}

router.post('/login', async (req, res) => {
  const { email, password } = req.body ?? {};
  const user = typeof email === 'string' ? await db.users.findByEmail(email.toLowerCase()) : null;
  const ok = await bcrypt.compare(String(password ?? ''), user?.passwordHash ?? DUMMY_HASH);
  if (!user || !ok) return res.status(401).json({ error: 'Invalid credentials' });

  const { accessToken, refreshToken } = await issueTokens(user);
  setRefreshCookie(res, refreshToken);
  res.json({ accessToken, expiresIn: 900, user: { id: user.id, email: user.email, role: user.role } });
});
// 200 { "accessToken": "eyJ...", "expiresIn": 900, "user": { ... } }
// Set-Cookie: refresh_token=...; Path=/auth; HttpOnly; Secure; SameSite=Strict

router.post('/logout', async (req, res) => {
  const token = req.cookies.refresh_token;
  if (token) await db.refreshTokens.revokeByHash(sha256(token)); // or the whole family
  res.clearCookie('refresh_token', { path: '/auth' });
  res.status(204).end();
});

router.get('/me', authenticate, async (req, res) => {
  const user = await db.users.findById(req.auth.userId);
  res.json({ id: user.id, email: user.email, role: user.role });
});

export default router;
```

Mounted as `app.use('/auth', authRouter)`. The `/refresh` handler is the one from section 6.

Handy cleanup job: delete rows with `expires_at < now()` daily.

---

## 10. Revocation and logout

Pure JWTs cannot be revoked server-side, because the server holds no per-token state. Options:

1. **Short access token lifetime** (the main defense). Logout deletes the refresh token and the client discards the access token; remaining exposure is the access token's remaining minutes.
2. **Deny list** (blocklist) of `jti` values in Redis with TTL equal to the token's remaining life. Checking Redis on every request brings back state, but it is tiny.

```js
// on logout or compromise
const ttl = claims.exp - Math.floor(Date.now() / 1000);
await redis.set(`jwt:deny:${claims.jti}`, '1', { EX: ttl });

// in authenticate
if (await redis.exists(`jwt:deny:${claims.jti}`)) return res.status(401).end();
```

3. **Token version / `tokensValidAfter`** per user: store a counter or timestamp on the user row and embed it in the token. Increment to invalidate every token at once (password change, "log out everywhere"). Requires one lookup per request, which is often already happening.

```js
if (claims.iat < user.tokensValidAfter) return res.status(401).json({ error: 'Token revoked' });
```

4. Revoke the refresh token family (limits new access tokens).

If you need instant revocation on every request, a server session (note 12) is simpler and often the better choice.

---

## 11. JWT pitfalls

1. **Accepting `alg: none`** or trusting the header's algorithm. Pin algorithms.
2. **Algorithm confusion**: a server expecting RS256 that accepts HS256 might treat the public key as an HMAC secret. Pinning `algorithms` prevents it.
3. **Weak HS256 secrets** (`"secret"`, `"password"`). Brute-forceable offline. Use 256+ bits of randomness.
4. **No expiry (`exp`)**. Always set one.
5. **Not validating `iss` and `aud`**, allowing tokens meant for another service.
6. **Sensitive data in the payload**. It is readable.
7. **Storing tokens in `localStorage`** in apps vulnerable to XSS.
8. **Using JWTs as sessions with long lifetimes** and no way to revoke.
9. **Using `jwt.decode`** where `jwt.verify` is required.
10. **Putting the token in URLs** (logged in history, referrers, proxies).
11. **Putting large payloads** in tokens; they are sent with every request.
12. **Clock skew**: allow a few seconds of tolerance (`clockTolerance: 5`).
13. **Same secret across environments**. A leaked staging secret then forges production tokens.
14. **Comparing secrets or signatures manually** with `===`. Use the library.

---

## 12. OAuth 2.0 concepts

**OAuth 2.0** is a framework for **delegated authorization**: a user lets an application access some of their resources at another service without giving that application their password. ("Let this app read my Google Calendar.")

Roles:

| Role                | Example                                         |
| ------------------- | ----------------------------------------------- |
| Resource Owner      | The user                                        |
| Client              | Your Express app (or SPA, or mobile app)        |
| Authorization Server | Google's login and consent screens, token endpoint |
| Resource Server     | Google Calendar API                             |

Key terms:

- **Scope**: the permissions requested (`openid email profile`, `calendar.readonly`).
- **Access token**: credential the client sends to the resource server.
- **Refresh token**: obtain more access tokens (usually needs `access_type=offline` at Google).
- **Redirect URI**: where the authorization server sends the user back; must be pre-registered and matched exactly.
- **Client ID / Client secret**: identify your app. A secret can only be kept by a **confidential client** (a server). SPAs and mobile apps are **public clients**, which have no secret and rely on PKCE.
- **`state`**: random value to bind the request to the user's browser and prevent CSRF.

Grant types today:

| Grant                          | Use                                              |
| ------------------------------ | ------------------------------------------------ |
| **Authorization Code + PKCE**  | Anything with a user: web apps, SPAs, mobile     |
| Client Credentials             | Machine to machine (no user)                     |
| Device Code                    | TVs and CLIs                                     |
| Refresh Token                  | Renew access                                     |
| ~~Implicit~~, ~~Password~~     | **Deprecated/removed** in OAuth 2.1; do not use  |

---

## 13. Authorization code flow with PKCE

```
 User/Browser            Your Express app                Google (auth server)
     |  click "Login with Google"  |                              |
     |---------------------------->| generate state, code_verifier|
     |<-- 302 to Google -----------| (code_challenge = S256(verifier))
     |  GET /authorize?client_id&redirect_uri&scope&state&code_challenge
     |------------------------------------------------------------>|
     |            user logs in and consents                        |
     |<-- 302 redirect_uri?code=XYZ&state=... ---------------------|
     |---------------------------->| verify state                  |
     |                             | POST /token (code, code_verifier, client_secret)
     |                             |------------------------------>|
     |                             |<-- access_token, id_token, refresh_token
     |                             | create local session/JWT      |
     |<-- Set-Cookie: sid=...  ----|                               |
```

Why the code exchange? The browser only ever sees a short-lived, single-use **code**; the real tokens are obtained over a back channel between your server and the provider.

**PKCE** (Proof Key for Code Exchange, "pixie"): the client creates a random `code_verifier`, sends `code_challenge = BASE64URL(SHA256(verifier))` in the first request, and proves possession of the verifier during the token exchange. An attacker who steals the code cannot redeem it. PKCE is now recommended for **all** clients, including confidential ones.

```js
import crypto from 'node:crypto';

const verifier = crypto.randomBytes(32).toString('base64url');
const challenge = crypto.createHash('sha256').update(verifier).digest('base64url');
const state = crypto.randomBytes(16).toString('base64url');
```

Checks the client must perform on the callback:

1. `state` matches what was stored in the user's session.
2. Exchange the code with the exact same `redirect_uri`.
3. Validate the ID token (signature, `iss`, `aud` equals your client id, `exp`, `nonce`).

---

## 14. OpenID Connect

OAuth 2.0 answers "may this app access that API?", not "who is the user?". **OpenID Connect (OIDC)** is an identity layer on top of OAuth 2.0 that adds:

- The `openid` scope
- An **ID token**: a JWT describing the authentication event and user
- A **UserInfo endpoint** for profile claims
- Discovery at `/.well-known/openid-configuration`

ID token claims (decoded):

```json
{
  "iss": "https://accounts.google.com",
  "sub": "110169484474386276334",
  "aud": "YOUR_CLIENT_ID.apps.googleusercontent.com",
  "email": "asha@gmail.com",
  "email_verified": true,
  "name": "Asha",
  "picture": "https://...",
  "iat": 1733996400,
  "exp": 1734000000,
  "nonce": "n-0S6_WzA2Mj"
}
```

Rules:

- Identify users by the pair (`iss`, `sub`). `sub` is stable and never reused; **emails can change** and may be unverified.
- Only trust `email` when `email_verified` is `true` (important when auto-linking accounts).
- The ID token is for **your app** (audience = your client id). Do not send it to APIs as an access token.
- `nonce` ties the ID token to the original request, preventing replay.

Discovery lets libraries configure themselves:

```bash
curl https://accounts.google.com/.well-known/openid-configuration
# { "issuer": "https://accounts.google.com",
#   "authorization_endpoint": "...", "token_endpoint": "...", "jwks_uri": "..." ... }
```

The `openid-client` package handles discovery, PKCE, state, nonce, and ID token validation for you (section 16).

---

## 15. Google login with Passport

Setup in Google Cloud Console: create OAuth credentials (type Web application), add authorized redirect URI `http://localhost:3000/auth/google/callback`, and copy client id and secret into `.env`.

```bash
npm install passport passport-google-oauth20 express-session
```

```js
import express from 'express';
import session from 'express-session';
import passport from 'passport';
import { Strategy as GoogleStrategy } from 'passport-google-oauth20';

const app = express();

app.use(session({
  name: 'sid', secret: process.env.SESSION_SECRET,
  resave: false, saveUninitialized: false,
  cookie: { httpOnly: true, sameSite: 'lax', secure: process.env.NODE_ENV === 'production' },
}));
app.use(passport.initialize());
app.use(passport.session());

passport.use(new GoogleStrategy(
  {
    clientID: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    callbackURL: '/auth/google/callback',   // relative: set app.set('trust proxy', 1) behind proxies
    scope: ['openid', 'email', 'profile'],
    state: true,                             // enable CSRF protection via state
  },
  async (accessToken, refreshToken, profile, done) => {
    try {
      const email = profile.emails?.find(e => e.verified)?.value;
      // 1. Find by provider identity (stable)
      let user = await db.users.findByProvider('google', profile.id);
      if (!user) {
        // 2. Optionally link by verified email, or create new
        user = await db.users.create({
          provider: 'google',
          providerId: profile.id,
          email,
          name: profile.displayName,
          avatar: profile.photos?.[0]?.value,
        });
      }
      done(null, user);
    } catch (err) {
      done(err);
    }
  }
));

passport.serializeUser((user, done) => done(null, user.id));
passport.deserializeUser(async (id, done) => {
  try { done(null, await db.users.findById(id)); } catch (e) { done(e); }
});

// 1. Send the user to Google
app.get('/auth/google', passport.authenticate('google'));
// -> 302 https://accounts.google.com/o/oauth2/v2/auth?response_type=code&redirect_uri=...&scope=openid email profile&state=...

// 2. Google redirects back here with ?code=...&state=...
app.get('/auth/google/callback',
  passport.authenticate('google', { failureRedirect: '/login?error=google', session: true }),
  (req, res) => res.redirect('/dashboard')
);

app.get('/me', (req, res) => req.user ? res.json(req.user) : res.status(401).json({ error: 'Login required' }));

app.post('/logout', (req, res, next) => {
  req.logout((err) => (err ? next(err) : res.redirect('/')));
});

app.listen(3000);
```

The Passport strategy exchanges the code for tokens and fetches the profile. Passport then serializes the local user into the session, so everything from note 12 about session cookies applies.

Notes:

- `passport-google-oauth20` implements OAuth 2.0 for Google. For generic OIDC providers use `passport-openid-connect` or `openid-client`'s strategy.
- Passport with `state: true` requires a session (it stores the state there).
- Do **not** store the provider's access token unless you need to call Google APIs later. If you do, encrypt it at rest.
- Requesting refresh tokens from Google requires `accessType: 'offline'` and (first time) `prompt: 'consent'` in the authenticate options.

For an API issuing JWTs instead of sessions, use `session: false` and create tokens in the callback:

```js
app.get('/auth/google/callback',
  passport.authenticate('google', { session: false, failureRedirect: '/login' }),
  async (req, res) => {
    const { refreshToken } = await issueTokens(req.user);
    setRefreshCookie(res, refreshToken);          // HttpOnly cookie
    res.redirect(`${process.env.FRONTEND_URL}/auth/done`); // SPA then calls /auth/refresh
  }
);
```

Never put tokens in the redirect URL query string.

---

## 16. Google login without Passport

Using `openid-client` (a certified OpenID Connect library) shows the underlying steps.

```bash
npm install openid-client
```

```js
import * as client from 'openid-client';

const config = await client.discovery(
  new URL('https://accounts.google.com'),
  process.env.GOOGLE_CLIENT_ID,
  process.env.GOOGLE_CLIENT_SECRET
);

const redirectUri = `${process.env.BASE_URL}/auth/google/callback`;

app.get('/auth/google', async (req, res) => {
  const codeVerifier = client.randomPKCECodeVerifier();
  const codeChallenge = await client.calculatePKCECodeChallenge(codeVerifier);
  const state = client.randomState();
  const nonce = client.randomNonce();

  req.session.oauth = { codeVerifier, state, nonce };   // keep server-side

  const url = client.buildAuthorizationUrl(config, {
    redirect_uri: redirectUri,
    scope: 'openid email profile',
    code_challenge: codeChallenge,
    code_challenge_method: 'S256',
    state, nonce,
  });
  res.redirect(url.href);
});

app.get('/auth/google/callback', async (req, res, next) => {
  try {
    const saved = req.session.oauth;
    if (!saved) return res.status(400).send('Missing login state');
    delete req.session.oauth;

    const currentUrl = new URL(req.originalUrl, process.env.BASE_URL);
    const tokens = await client.authorizationCodeGrant(config, currentUrl, {
      pkceCodeVerifier: saved.codeVerifier,
      expectedState: saved.state,
      expectedNonce: saved.nonce,
    });                                         // validates state, nonce, signature, iss, aud, exp

    const claims = tokens.claims();             // verified ID token claims
    if (!claims.email_verified) return res.status(403).send('Email not verified');

    const user = await db.users.upsertFromProvider('google', claims.sub, {
      email: claims.email, name: claims.name,
    });

    req.session.regenerate((err) => {
      if (err) return next(err);
      req.session.userId = user.id;
      res.redirect('/dashboard');
    });
  } catch (err) {
    next(err);
  }
});
```

Mapping to the concepts: PKCE verifier, `state` and `nonce` live in the server session, the library builds the URL and validates everything, and your code decides how to establish a **local** login.

---

## 17. Linking accounts and sessions after OAuth

Design decisions after the provider confirms identity:

- **Keep an identities table** keyed by (`provider`, `provider_user_id`), separate from users, so one user can link Google, GitHub, and a password.

```sql
CREATE TABLE identities (
  user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  provider TEXT NOT NULL,
  provider_user_id TEXT NOT NULL,
  PRIMARY KEY (provider, provider_user_id)
);
```

- **Auto-linking by email** is a classic account takeover vector: if provider B does not verify emails, an attacker registers there with the victim's email and gets linked into the victim's account. Only link on `email_verified: true` from a trusted provider, or require the user to log in to the existing account first and then click "connect Google".
- After callback, issue **your own** session or JWT. Do not use the provider's access token as your app's login credential.
- Request the **minimum scopes**.
- Handle denial: the provider redirects with `?error=access_denied`; show a friendly page.
- Allow users to unlink providers only if another login method remains.
- Treat the callback endpoint as untrusted input: validate `state`, never reflect query parameters unescaped, and never redirect to a `redirect` parameter without validating it against an allowlist.

The same pattern works for GitHub (`passport-github2`), Microsoft, Apple, and enterprise IdPs (Okta, Auth0, Keycloak). Hosted services such as Auth0, Clerk, Supabase Auth, or Keycloak can run this whole stack for you; consider them when you need MFA, social logins, and compliance without building everything.

---

## 18. Choosing between sessions and JWT

| Concern                 | Server sessions                 | JWT access + refresh                      |
| ----------------------- | ------------------------------- | ----------------------------------------- |
| Revocation              | Instant (delete the record)     | Delayed (until expiry) unless deny list   |
| Server state            | Store lookup per request        | None for access tokens; store for refresh |
| Scaling                 | Needs shared store (Redis)      | Any server can verify                     |
| Browser web app         | Excellent default               | Works, more moving parts                  |
| Mobile and third-party API | Awkward                      | Natural                                   |
| Microservices           | Needs shared store or gateway   | Natural (JWKS verification)               |
| CSRF                    | Must handle (cookie)            | Not an issue for bearer header            |
| XSS token theft         | HttpOnly cookie protects        | Depends on storage choice                 |
| Complexity              | Low                             | Higher (rotation, reuse detection)        |

Practical guidance: for a first-party server-rendered or SPA web app on one domain, **use sessions**. Choose JWT when you have mobile clients, multiple independent services, or third-party API consumers, and keep access tokens short-lived.

---

## Quick Cheat Sheet

```js
// Sign / verify
jwt.sign({ role }, secret, { algorithm: 'HS256', expiresIn: '15m', subject: id, issuer, audience });
jwt.verify(token, secret, { algorithms: ['HS256'], issuer, audience });

// Middleware
const [scheme, token] = req.get('authorization').split(' ');   // "Bearer <token>"

// Tokens
access:  JWT, 5-15 min, memory, Authorization header
refresh: opaque random, 7-30 d, HttpOnly Secure SameSite cookie, hash stored in DB, rotate on use

// Refresh reuse detected -> revoke the whole token family

// OAuth code flow
/auth/google  -> state + PKCE -> 302 provider
/callback     -> check state -> exchange code (+verifier) -> validate ID token -> local session/JWT
```

| Item        | Rule                                                             |
| ----------- | ---------------------------------------------------------------- |
| JWT payload | Readable by anyone; no secrets                                   |
| Algorithms  | Pin them; never accept `none`                                    |
| User id     | Use `sub` (and `iss`), not email                                 |
| OAuth       | Authorization Code + PKCE; always validate `state`               |
| Logout      | Revoke refresh token; short access TTL; optional deny list       |
| Storage     | Avoid `localStorage` for long-lived tokens                       |

---

## Practice Questions

1. Name the three parts of a JWT and what each contains.

<details><summary>Answer</summary>

Header (algorithm and type), payload (claims such as `sub`, `exp`, `role`), and signature (cryptographic proof computed over the first two parts). The first two parts are only Base64URL-encoded, not encrypted.
</details>

2. Why can you not safely store a password in a JWT payload even though the token is signed?

<details><summary>Answer</summary>

Signing provides integrity, not confidentiality. Anyone holding the token can decode the payload and read its contents.
</details>

3. Why use a short-lived access token with a refresh token instead of one long-lived JWT?

<details><summary>Answer</summary>

A stolen access token is only useful for minutes, and the refresh token is exposed rarely, stored server-side, and revocable. A single long-lived JWT cannot be revoked and stays dangerous until it expires.
</details>

4. What is refresh token rotation and what does reuse detection do?

<details><summary>Answer</summary>

Each refresh issues a new refresh token and invalidates the old one. If an already-used token is presented again, it implies theft or replay, so the server revokes the whole token family and forces re-login.
</details>

5. Compare storing the access token in `localStorage` versus keeping it in memory with a refresh cookie.

<details><summary>Answer</summary>

`localStorage` is readable by any injected script, so XSS can steal a reusable token. Memory storage disappears on reload and is harder to exfiltrate for later use, while the refresh token sits in an `HttpOnly` cookie that scripts cannot read. The cookie-based refresh endpoint then needs CSRF protection.
</details>

6. What is algorithm confusion and how do you prevent it?

<details><summary>Answer</summary>

An attacker changes the header algorithm (for example from RS256 to HS256 and signs with the public key, or uses `none`) hoping the verifier follows the header. Prevent it by passing an explicit `algorithms` allowlist to `verify` and using separate key types.
</details>

7. What problem does PKCE solve in the authorization code flow?

<details><summary>Answer</summary>

It prevents an attacker who intercepts the authorization code from redeeming it. The client proves it started the flow by presenting the original `code_verifier` that matches the earlier `code_challenge`.
</details>

8. What is the difference between OAuth 2.0 and OpenID Connect?

<details><summary>Answer</summary>

OAuth 2.0 is delegated authorization (access tokens for APIs). OpenID Connect adds authentication on top of it: the `openid` scope, an ID token with user identity claims, a UserInfo endpoint, and discovery.
</details>

9. Why identify OAuth users by `sub` rather than by email?

<details><summary>Answer</summary>

`sub` is a stable, unique identifier at the provider, whereas emails can change, be reused, or be unverified. Linking by unverified email enables account takeover.
</details>

10. What is the purpose of the `state` parameter?

<details><summary>Answer</summary>

It is a random value stored in the user's session and echoed back by the provider. Verifying it on the callback ensures the response belongs to a login the user initiated, preventing login CSRF and code injection attacks.
</details>
