# Python Authentication and Web Security

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Authentication vs Authorization and the Threat Model](#1-authentication-vs-authorization-and-the-threat-model)
2. [Password Hashing](#2-password-hashing)
3. [Sessions vs Tokens](#3-sessions-vs-tokens)
4. [JWT Structure, Signing and Validation](#4-jwt-structure-signing-and-validation)
5. [Access Tokens, Refresh Tokens and Revocation](#5-access-tokens-refresh-tokens-and-revocation)
6. [JWT Pitfalls](#6-jwt-pitfalls)
7. [OAuth2 and OpenID Connect](#7-oauth2-and-openid-connect)
8. [Authorization Code Flow with PKCE in Python](#8-authorization-code-flow-with-pkce-in-python)
9. [Social Login](#9-social-login)
10. [API Keys](#10-api-keys)
11. [Authorization: RBAC and Permissions](#11-authorization-rbac-and-permissions)
12. [Multi-Factor Authentication and TOTP](#12-multi-factor-authentication-and-totp)
13. [Secure Cookies, CSRF and CORS](#13-secure-cookies-csrf-and-cors)
14. [Injection: SQL Injection, XSS and Command Injection](#14-injection-sql-injection-xss-and-command-injection)
15. [SSRF, Path Traversal and Insecure Deserialization](#15-ssrf-path-traversal-and-insecure-deserialization)
16. [Input Validation, Rate Limiting and Brute-Force Defense](#16-input-validation-rate-limiting-and-brute-force-defense)
17. [Secrets, HTTPS/HSTS, Security Headers and Dependencies](#17-secrets-httpshsts-security-headers-and-dependencies)
18. [OWASP Top 10 Mapped to Python](#18-owasp-top-10-mapped-to-python)
19. [Audit Logging and a Hardening Checklist](#19-audit-logging-and-a-hardening-checklist)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

Verification note: the hashing, JWT and TOTP examples in this file were run locally on Python 3.9.6 with `argon2-cffi 25.1.0`, `bcrypt 5.1.0`, `PyJWT 2.15.1` and `PyOTP 2.11.2`; the outputs quoted are real. Framework examples (FastAPI, Flask, Django), Authlib and Python 3.12-only syntax were not run locally and are marked unverified-locally.

## 1. Authentication vs Authorization and the Threat Model

- **Authentication (authn)**: who are you? Proving identity (password, token, certificate, MFA).
- **Authorization (authz)**: what are you allowed to do? Deciding access once identity is known.
- **Accounting/audit**: what did you do? Logging security-relevant actions.

Most real breaches are authorization bugs (an authenticated user reading someone else's record), not broken cryptography.

```
Client ---- credentials ----> Server: authenticate -> identity (user 42)
Client ---- request + proof -> Server: authorize(identity, action, resource) -> allow/deny
```

Core principles used throughout this note:

| Principle | Meaning |
|---|---|
| Never trust client input | Headers, cookies, JSON bodies, file names, JWT claims before verification are attacker-controlled |
| Defense in depth | Several independent layers: validation, parameterization, least privilege, headers |
| Least privilege | DB users, IAM roles, tokens and users get only what they need |
| Fail closed | On error, deny |
| Don't roll your own crypto | Use vetted libraries and framework features |
| Secure by default | Framework defaults (Django's auto-escaping, CSRF middleware) are your friend; do not disable them casually |

## 2. Password Hashing

Never store passwords in plain text, with reversible encryption, or with fast general-purpose hashes (MD5, SHA-1, SHA-256 alone). If your database leaks, attackers run offline guessing at billions of hashes per second on GPUs.

A password hash must be:

1. **One-way**: you can verify a guess, not recover the password.
2. **Salted**: a unique random value per password, so identical passwords produce different hashes and rainbow tables are useless.
3. **Slow and memory-hard (tunable)**: costs the attacker time and RAM per guess.

Real output from this machine showing why fast hashes are wrong and why salt matters:

```python
import hashlib
from argon2 import PasswordHasher

pw = "correct horse battery staple"
print("md5   :", hashlib.md5(pw.encode()).hexdigest())
print("sha256:", hashlib.sha256(pw.encode()).hexdigest())
ph = PasswordHasher()
h1, h2 = ph.hash(pw), ph.hash(pw)
print(h1)
print(h2)
print("same?", h1 == h2)
```

```
md5   : 9cc2ae8a1ba7a93da39b46fc1019c481
sha256: c4bbcb1fbec99d65bf59d85c8cb62ee2db963f0fe106f483d9afa73bd4e39a8a
$argon2id$v=19$m=65536,t=3,p=4$qyYqlx3ww3LPD0SwP7fCqA$tGU3TxGxbjHwu1vEz8EWmDSNBLq7YOUHqJN4JS3STRk
same? False
```

MD5/SHA-256 are deterministic: the same password always yields the same digest, so a precomputed table cracks them. The Argon2 hashes for the same password differ (random salt) and the encoded string carries everything needed to verify: algorithm (`argon2id`), version, memory cost `m=65536` KiB, time cost `t=3`, parallelism `p=4`, salt, and hash.

### Argon2 (recommended default)

```bash
pip install argon2-cffi
```

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher()           # argon2id with library defaults (RFC 9106 low-memory profile)
stored = ph.hash("s3cret-pass")

try:
    ph.verify(stored, "s3cret-pass")   # returns True
    ph.verify(stored, "wrong")         # raises
except VerifyMismatchError:
    print("mismatch")                  # printed for the wrong password (verified)

print(ph.check_needs_rehash(stored))   # False; True when parameters were raised later
```

`check_needs_rehash` supports **upgrading parameters over time**: on successful login, if it returns True, re-hash the plain password you just received and store the new hash.

```python
def login(user, password):
    try:
        ph.verify(user.password_hash, password)
    except VerifyMismatchError:
        return False
    if ph.check_needs_rehash(user.password_hash):
        user.password_hash = ph.hash(password)
        user.save()
    return True
```

### bcrypt

```python
import bcrypt

h = bcrypt.hashpw(b"correct horse battery staple", bcrypt.gensalt(rounds=12))
print(h)                                     # b'$2b$12$m4ybKg2eLBtsZNzh.tZWI.2XZvDKbFi9Qra4nQUC.GXnt4v4u9uWW'
print(bcrypt.checkpw(b"correct horse battery staple", h))  # True
print(bcrypt.checkpw(b"x", h))                             # False
```

Gotcha: bcrypt only uses the first **72 bytes** of the password; longer input is truncated (newer versions of the library raise an error for longer input instead). Some systems pre-hash with SHA-256 + base64 for long passphrases; if you do this, be careful about NUL bytes and use the encoded (base64) digest.

### Other options

| Algorithm | Notes |
|---|---|
| argon2id | Winner of the Password Hashing Competition; memory-hard; first choice for new systems |
| scrypt | Memory-hard; `hashlib.scrypt` exists in builds with OpenSSL support (it was missing in this Python 3.9.6 macOS build: `AttributeError: module 'hashlib' has no attribute 'scrypt'`) |
| bcrypt | Old, well-tested, widely supported; 72-byte limit |
| PBKDF2-HMAC | Stdlib `hashlib.pbkdf2_hmac`; FIPS-friendly; not memory-hard; needs a high iteration count (OWASP suggests 600,000 for PBKDF2-HMAC-SHA256) |
| MD5, SHA-1, plain SHA-256, unsalted anything | Never for passwords |

Stdlib PBKDF2 (works anywhere, verified):

```python
import hashlib, hmac, os

salt = os.urandom(16)
digest = hashlib.pbkdf2_hmac("sha256", b"pw", salt, 600_000, dklen=32)
# store salt + iterations + digest; compare with a constant-time function:
ok = hmac.compare_digest(digest, hashlib.pbkdf2_hmac("sha256", b"pw", salt, 600_000, dklen=32))
```

Use `hmac.compare_digest` (or `secrets.compare_digest`) for comparing secrets to avoid timing side channels; never `==`.

### Pepper and password policy

- A **pepper** is a secret key (kept outside the DB, e.g. in a secrets manager) mixed in before hashing (for example HMAC the password with the pepper first). It protects against a DB-only leak. It complicates rotation; it is optional hardening, not a substitute for a slow hash.
- Modern guidance (NIST SP 800-63B): require a minimum length (8, better 12+), allow long passphrases and all characters, check against breached-password lists (Have I Been Pwned k-anonymity API), do not force periodic rotation or arbitrary composition rules.

### Framework helpers

- **Django**: `make_password`, `check_password`, `PASSWORD_HASHERS`. Default is PBKDF2-SHA256; to use Argon2 install `django[argon2]` and put `Argon2PasswordHasher` first in `PASSWORD_HASHERS`. Old hashes are upgraded on login automatically. (Unverified locally.)
- **FastAPI**: use `pwdlib` (`PasswordHash.recommended()`, Argon2) or `argon2-cffi` directly. `passlib` is common in older tutorials but is unmaintained and has compatibility problems with bcrypt 4.1+; prefer the alternatives for new code.
- **Flask**: `werkzeug.security.generate_password_hash` / `check_password_hash` (scrypt by default in recent Werkzeug).

### Common mistakes

- Logging passwords (request bodies in debug logs).
- Different error messages for "unknown user" and "wrong password" (user enumeration); also timing differences. Hash a dummy password when the user is missing.
- Truncating or silently normalizing passwords inconsistently between signup and login.
- Resetting by emailing the old password (proof you stored it recoverably).

## 3. Sessions vs Tokens

After login the server must recognize the client on later requests. Two main models:

```
Server-side session                         Stateless token (JWT)
-------------------                         ---------------------
login -> server stores session in           login -> server signs a token
 Redis/DB, sends random session id           containing claims, sends it
 in a cookie                                 
request -> cookie id -> server looks up     request -> token -> server verifies
 session state (user, expiry)                signature locally, reads claims
logout -> delete session = instant          logout -> token valid until expiry
                                             unless you keep a denylist
```

| Aspect | Server session (cookie) | JWT bearer token |
|---|---|---|
| State | Server stores it | Client holds it |
| Revocation | Immediate (delete row) | Hard (expiry, denylist, token versioning) |
| Scaling | Needs shared store (Redis) | Verification needs only the key |
| Browser storage | HttpOnly cookie: JS cannot read it | Often put in localStorage (XSS-stealable) or a cookie |
| CSRF | Cookie is auto-sent: need CSRF protection | Authorization header is not auto-sent: immune to classic CSRF |
| Mobile / third-party API | Awkward | Natural |
| Size | Small id | Larger payload on every request |

Practical advice: for a classic browser app talking to its own backend, **server-side sessions in an HttpOnly, Secure, SameSite cookie are the simplest and safest default** (Django and Flask-Login do this out of the box). Use tokens when clients are not browsers, when many independent services must verify identity without a central store, or when you delegate to an identity provider. "JWT everywhere" is a frequent over-engineering.

### A minimal server-side session sketch (FastAPI + Redis, unverified locally)

```python
import json, secrets
import redis
from fastapi import FastAPI, Response, Request, HTTPException

r = redis.Redis()
app = FastAPI()
SESSION_TTL = 60 * 60 * 8

@app.post("/login")
def login(response: Response):
    # ... verify password first ...
    sid = secrets.token_urlsafe(32)               # 256 bits of randomness
    r.setex(f"sess:{sid}", SESSION_TTL, json.dumps({"user_id": 42}))
    response.set_cookie("sid", sid, httponly=True, secure=True,
                        samesite="lax", max_age=SESSION_TTL, path="/")
    return {"ok": True}

def current_user(request: Request) -> dict:
    sid = request.cookies.get("sid")
    data = sid and r.get(f"sess:{sid}")
    if not data:
        raise HTTPException(401, "Not authenticated")
    return json.loads(data)

@app.post("/logout")
def logout(request: Request, response: Response):
    sid = request.cookies.get("sid")
    if sid:
        r.delete(f"sess:{sid}")
    response.delete_cookie("sid")
    return {"ok": True}
```

Important details: generate IDs with `secrets` (not `random`), **rotate the session ID on login** (prevents session fixation), set an idle and absolute timeout, and delete the server record on logout.

## 4. JWT Structure, Signing and Validation

A JSON Web Token (RFC 7519) is three Base64URL parts joined by dots: `header.payload.signature`.

```python
import time, json, base64, jwt   # pip install pyjwt

secret = "s" * 32
now = int(time.time())
tok = jwt.encode(
    {"sub": "42", "role": "admin", "iat": now, "exp": now + 900,
     "iss": "api.example.com", "aud": "web"},
    secret, algorithm="HS256")
print(tok)
```

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0MiIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTc5NzM1MTc3NCwiZXhwIjoxNzk3MzUyNjc0LCJpc3MiOiJhcGkuZXhhbXBsZS5jb20iLCJhdWQiOiJ3ZWIifQ.zzYTWJLqWlTNSGyuoAekqXBpdcJhUkQNK3nQn6GpXME
```

Decoding the first two parts shows they are only **encoded, not encrypted**; anyone can read them:

```python
dec = lambda s: json.loads(base64.urlsafe_b64decode(s + "=" * (-len(s) % 4)))
hdr, pl, sig = tok.split(".")
print(dec(hdr), dec(pl))
```

```
{'alg': 'HS256', 'typ': 'JWT'} {'sub': '42', 'role': 'admin', 'iat': 1797351774, 'exp': 1797352674, 'iss': 'api.example.com', 'aud': 'web'}
```

Never put secrets or sensitive PII in a JWT payload.

### Registered claims

| Claim | Meaning |
|---|---|
| `sub` | Subject (user id) |
| `iss` | Issuer |
| `aud` | Intended audience |
| `exp` | Expiry (NumericDate, seconds) |
| `nbf` | Not before |
| `iat` | Issued at |
| `jti` | Unique token id (useful for revocation) |

### Verifying correctly

```python
payload = jwt.decode(tok, secret, algorithms=["HS256"],
                     audience="web", issuer="api.example.com")
print(payload)
```

Real failure modes (all verified locally):

```python
import jwt

# expired token
bad = jwt.encode({"sub": "1", "exp": now - 10}, secret, algorithm="HS256")
jwt.decode(bad, secret, algorithms=["HS256"])
# ExpiredSignatureError: Signature has expired

# wrong key
jwt.decode(tok, "wrong" * 8, algorithms=["HS256"], audience="web")
# InvalidSignatureError: Signature verification failed

# wrong audience
jwt.decode(tok, secret, algorithms=["HS256"], audience="other")
# InvalidAudienceError: Audience doesn't match

# the classic alg=none attack: attacker forges an unsigned token
none_tok = jwt.encode({"sub": "1"}, None, algorithm="none")
jwt.decode(none_tok, secret, algorithms=["HS256"])
# InvalidAlgorithmError: The specified alg value is not allowed
```

The last one is why you **always pass an explicit `algorithms=[...]` list**. Never trust the `alg` in the token header to choose the verification method.

### Symmetric vs asymmetric signing

- **HS256** (HMAC): one shared secret signs and verifies. Fine when one service both issues and verifies. Use a random secret of at least 32 bytes.
- **RS256 / ES256 / EdDSA**: private key signs, public key verifies. Use when many services verify but only one issues, or when an identity provider publishes a JWKS endpoint.

```python
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.hazmat.primitives import serialization
import jwt, time

key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
priv = key.private_bytes(serialization.Encoding.PEM,
                         serialization.PrivateFormat.PKCS8,
                         serialization.NoEncryption())
pub = key.public_key().public_bytes(serialization.Encoding.PEM,
                                    serialization.PublicFormat.SubjectPublicKeyInfo)

t = jwt.encode({"sub": "1", "exp": int(time.time()) + 60}, priv,
               algorithm="RS256", headers={"kid": "k1"})
print(jwt.get_unverified_header(t))     # {'alg': 'RS256', 'kid': 'k1', 'typ': 'JWT'}
print(jwt.decode(t, pub, algorithms=["RS256"]))   # {'sub': '1', 'exp': ...}
```

The `kid` header selects which public key to use during key rotation. With PyJWT you can fetch keys from a JWKS URL using `jwt.PyJWKClient(url).get_signing_key_from_jwt(token)` (unverified locally; needs network).

## 5. Access Tokens, Refresh Tokens and Revocation

Because a JWT cannot be recalled once issued, keep access tokens **short-lived** (5 to 15 minutes) and pair them with a **refresh token** that can be revoked.

```
login -> access token (15 min, stateless) + refresh token (days, stored server-side)
API call -> Authorization: Bearer <access>
access expired -> POST /auth/refresh with refresh token
               -> new access token + NEW refresh token (rotation); old one invalidated
logout -> delete the refresh token record
```

### Refresh token rotation with reuse detection

Each refresh token is single-use. If an already-used refresh token is presented again, someone stole it: revoke the whole token family and force re-login.

```python
import hashlib, secrets, time
from dataclasses import dataclass

@dataclass
class RefreshRecord:
    user_id: int
    family: str
    expires_at: float
    used: bool = False

DB: dict[str, RefreshRecord] = {}   # key = sha256 of the token; use a real table in production

def _h(t: str) -> str:
    return hashlib.sha256(t.encode()).hexdigest()

def issue_refresh(user_id: int, family: str | None = None) -> str:
    token = secrets.token_urlsafe(48)
    DB[_h(token)] = RefreshRecord(user_id, family or secrets.token_hex(8),
                                  time.time() + 30 * 86400)
    return token

def rotate(token: str) -> tuple[int, str]:
    rec = DB.get(_h(token))
    if rec is None or rec.expires_at < time.time():
        raise PermissionError("invalid refresh token")
    if rec.used:                                  # reuse detected
        for k in [k for k, v in DB.items() if v.family == rec.family]:
            del DB[k]                             # kill the whole family
        raise PermissionError("refresh token reuse detected")
    rec.used = True
    return rec.user_id, issue_refresh(rec.user_id, rec.family)

t1 = issue_refresh(42)
uid, t2 = rotate(t1)          # ok
try:
    rotate(t1)                # replay of the old token
except PermissionError as e:
    print(e)                  # refresh token reuse detected
```

(Pure Python, written to run on 3.9+ with `from __future__ import annotations` if needed for the `str | None` hint; the `X | Y` annotation needs 3.10+ at runtime, so it is unverified on 3.9.) Store only a **hash** of the refresh token, exactly like a password, so a DB leak does not leak usable tokens (a fast SHA-256 is fine here because the token is high-entropy random, not a human password).

### Revocation strategies for access tokens

| Strategy | How | Cost |
|---|---|---|
| Short expiry only | Accept that a stolen token works up to 15 min | Simplest |
| Denylist by `jti` | Store revoked `jti` in Redis with TTL equal to remaining lifetime | A lookup per request (partly defeats statelessness) |
| Token version / `password_changed_at` | Include a version claim; compare to the user's current value | A user lookup (often cached) |
| Rotate signing key | Invalidates all tokens | Nuclear option |

### Where the browser keeps tokens

- `localStorage`/`sessionStorage`: readable by any JS, so an XSS bug leaks tokens.
- **HttpOnly Secure SameSite cookie**: not readable by JS; needs CSRF consideration. For first-party browser apps, putting the access or refresh token in an HttpOnly cookie (or using plain sessions) is generally safer than localStorage.
- In memory (a JS variable) plus a refresh token in an HttpOnly cookie is a common compromise for SPAs.

### FastAPI dependency using PyJWT (unverified locally)

```python
import os, jwt
from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer

SECRET = os.environ["JWT_SECRET"]
bearer = HTTPBearer()
app = FastAPI()

def current_user(cred: HTTPAuthorizationCredentials = Depends(bearer)) -> dict:
    try:
        return jwt.decode(cred.credentials, SECRET, algorithms=["HS256"],
                          audience="web", issuer="api.example.com",
                          options={"require": ["exp", "sub", "iat"]})
    except jwt.ExpiredSignatureError:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Token expired",
                            headers={"WWW-Authenticate": "Bearer"})
    except jwt.InvalidTokenError:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid token",
                            headers={"WWW-Authenticate": "Bearer"})

@app.get("/me")
def me(user: dict = Depends(current_user)):
    return {"id": user["sub"]}
```

`options={"require": [...]}` makes PyJWT reject tokens missing those claims (otherwise a token without `exp` never expires).

## 6. JWT Pitfalls

| Pitfall | Fix |
|---|---|
| `alg: none` or algorithm confusion (RS256 public key used as an HS256 secret) | Pass an explicit `algorithms=[...]` list that matches your key type |
| Skipping `exp`, `aud`, `iss` checks | Validate all; require `exp` |
| Weak HS256 secret (`"secret"`) brute-forced offline | 32+ random bytes from `secrets.token_urlsafe(32)` or a KMS |
| Treating the payload as secret | It is only Base64URL; use JWE or keep data server-side |
| Long-lived access tokens | 5 to 15 minutes + refresh rotation |
| Decoding with `verify_signature=False` and then trusting it | Only for inspecting headers (`get_unverified_header`), never for authorization |
| Storing roles in the token and never refreshing them | Role changes apply only after the token expires; keep TTL short or look up permissions |
| Using the ID token as an API access token | ID tokens are for the client; APIs should validate access tokens with their own audience |
| `kid` header used in file paths or SQL | Treat as untrusted input; look up in an allowlist |
| Sensitive data in URLs (token in query string) | Leaks in logs and Referer; use the Authorization header or cookie |

## 7. OAuth2 and OpenID Connect

**OAuth 2.0** (RFC 6749) is a framework for *delegated authorization*: a user lets an application access their resources on another service without sharing the password. **OpenID Connect (OIDC)** is an identity layer on top of OAuth2 that adds an **ID token** (a JWT describing who the user is) and a standard `userinfo` endpoint. "Log in with Google" is OIDC.

Roles:

| Role | Example |
|---|---|
| Resource owner | The user |
| Client | Your web app |
| Authorization server | Google, Auth0, Keycloak, Okta, Entra ID |
| Resource server | The API that accepts access tokens |

Tokens:

| Token | Purpose | Audience |
|---|---|---|
| Access token | Call an API | The resource server |
| Refresh token | Get new access tokens | The authorization server |
| ID token (OIDC) | Tell the client who logged in | The client (`aud` = client_id) |

Grant types you should know:

| Flow | Use |
|---|---|
| **Authorization Code + PKCE** | Web apps, SPAs, mobile apps. The recommended default (OAuth 2.1 requires PKCE for all clients) |
| Client Credentials | Machine to machine; no user |
| Device Code | TVs and CLIs without a browser |
| Implicit | Legacy and removed in OAuth 2.1; do not use |
| Resource Owner Password | Legacy and removed in OAuth 2.1; do not use |

### Authorization Code flow

```
User        Browser/Client App            Authorization Server         API
 |  click login   |                              |                        |
 |--------------->| 1. redirect to /authorize    |                        |
 |                |  ?response_type=code         |                        |
 |                |  &client_id&redirect_uri     |                        |
 |                |  &scope=openid email         |                        |
 |                |  &state=xyz                  |                        |
 |                |  &code_challenge=...&method=S256
 |                |----------------------------->| 2. user logs in + consents
 |                |<-- 3. redirect_uri?code=abc&state=xyz
 |                | 4. POST /token  code + code_verifier (+ client secret if confidential)
 |                |----------------------------->|
 |                |<-- access_token, id_token, refresh_token
 |                | 5. Authorization: Bearer access_token ---------->|
```

Security parameters:

- `state`: random value stored in the user's session before redirect and compared on return. Prevents login CSRF.
- `nonce` (OIDC): random value placed into the ID token; the client checks it matches. Prevents ID token replay.
- **PKCE** (RFC 7636): client creates a random `code_verifier`, sends `code_challenge = BASE64URL(SHA256(verifier))`, and later proves it by sending the verifier. A stolen authorization code is useless without the verifier.
- Register exact `redirect_uri` values; the server must do exact string matching (open redirectors enable code theft).

## 8. Authorization Code Flow with PKCE in Python

Computing the PKCE pair by hand (verified locally):

```python
import base64, hashlib, secrets

verifier = secrets.token_urlsafe(64)            # 43-128 chars allowed by the RFC
challenge = base64.urlsafe_b64encode(
    hashlib.sha256(verifier.encode()).digest()).rstrip(b"=").decode()
print(len(verifier), len(challenge))             # 86 43
state = secrets.token_urlsafe(16)
```

### Using Authlib with Starlette/FastAPI (unverified locally)

```python
# pip install authlib httpx itsdangerous
import os
from authlib.integrations.starlette_client import OAuth
from fastapi import FastAPI, Request
from starlette.middleware.sessions import SessionMiddleware

app = FastAPI()
app.add_middleware(SessionMiddleware, secret_key=os.environ["SESSION_SECRET"],
                   https_only=True, same_site="lax")

oauth = OAuth()
oauth.register(
    name="google",
    server_metadata_url="https://accounts.google.com/.well-known/openid-configuration",
    client_id=os.environ["GOOGLE_CLIENT_ID"],
    client_secret=os.environ["GOOGLE_CLIENT_SECRET"],
    client_kwargs={"scope": "openid email profile", "code_challenge_method": "S256"},
)

@app.get("/login")
async def login(request: Request):
    return await oauth.google.authorize_redirect(request, request.url_for("auth_callback"))

@app.get("/auth/callback", name="auth_callback")
async def auth_callback(request: Request):
    token = await oauth.google.authorize_access_token(request)  # checks state, exchanges code, validates ID token
    info = token["userinfo"]            # verified claims: sub, email, email_verified, name
    request.session["user"] = {"sub": info["sub"], "email": info["email"]}
    return {"hello": info["email"]}
```

`server_metadata_url` points at the OIDC **discovery document** (`/.well-known/openid-configuration`), which lists endpoints and the JWKS URI, so you do not hard-code URLs.

Rules when validating ID tokens yourself: check signature against the provider's JWKS, `iss` equals the issuer, `aud` contains your client_id, `exp` not passed, and `nonce` matches. Libraries like Authlib do this; hand-rolling it is error-prone.

For Django use `django-allauth` or `social-auth-app-django` (unverified locally); for Flask use Authlib's Flask integration.

## 9. Social Login

Flow: user clicks "Continue with Google/GitHub", you run OIDC/OAuth, then map the external identity to a local user.

Design that avoids account-takeover bugs:

1. Key external identities by the provider's immutable `sub` (user id), not by email: `(provider, provider_user_id)` unique.
2. Only auto-link to an existing local account by email if the provider says `email_verified` is true. Otherwise an attacker registers an unverified email at a lax provider and takes over the victim's account on your site.
3. Request the minimum scopes (`openid email profile`).
4. Provide a way to unlink and to set a local password (or require at least one remaining login method).
5. After the callback, create your own session; do not keep using the provider's tokens as your app session unless you need to call its API.

```python
from sqlalchemy import UniqueConstraint
# models (SQLAlchemy 2.0 style, unverified locally)
class SocialAccount(Base):
    __tablename__ = "social_accounts"
    __table_args__ = (UniqueConstraint("provider", "provider_user_id"),)
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    provider: Mapped[str]
    provider_user_id: Mapped[str]
```

GitHub is plain OAuth2 (not OIDC): there is no ID token, so you call `https://api.github.com/user` and `/user/emails` with the access token and check which email is `verified` and `primary`.

Alternatively delegate everything to a hosted identity provider (Keycloak, Auth0, Clerk, Supabase Auth, Cognito, Entra ID): your API then only validates their JWTs through a JWKS URL.

## 10. API Keys

API keys identify an *application or developer* (not an interactive user) and suit machine-to-machine access and public APIs.

Rules:

- Generate with `secrets.token_urlsafe(32)` or similar; add a readable prefix (`sk_live_`, like Stripe) so leaked keys are greppable and secret scanners can detect them.
- Show the full key **once** at creation. Store only a hash (SHA-256 is enough for high-entropy random keys) plus a short non-secret prefix for lookup.
- Support multiple keys per account, scopes, expiry, last-used timestamp and one-click revocation.
- Send in a header (`Authorization: Bearer ...` or `X-API-Key`), never in query strings.
- Compare with `hmac.compare_digest`.

```python
import hashlib, hmac, secrets

def create_api_key() -> tuple[str, str, str]:
    prefix = secrets.token_hex(4)
    secret = secrets.token_urlsafe(32)
    full = f"sk_live_{prefix}_{secret}"
    return full, prefix, hashlib.sha256(full.encode()).hexdigest()

full, prefix, stored_hash = create_api_key()   # persist prefix + stored_hash only

def verify_api_key(presented: str, prefix: str, stored_hash: str) -> bool:
    return hmac.compare_digest(hashlib.sha256(presented.encode()).hexdigest(), stored_hash)
```

FastAPI integration (unverified locally):

```python
from fastapi import Security, HTTPException
from fastapi.security import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)

async def require_key(key: str | None = Security(api_key_header)):
    if not key or not lookup_and_verify(key):   # your DB lookup by prefix, then hash compare
        raise HTTPException(401, "Invalid API key")
```

## 11. Authorization: RBAC and Permissions

Authentication says who; now decide what. Models:

| Model | Idea | Example |
|---|---|---|
| RBAC | Users have roles; roles have permissions | `editor` can `post:update` |
| ABAC | Decisions use attributes of user, resource, context | Owner or same department and business hours |
| ReBAC | Based on relationships (Google Zanzibar, OpenFGA) | Member of the team that owns the doc |
| Ownership checks | Object-level rule | `post.author_id == user.id` |

Two layers are needed: **function-level** (may this role call the endpoint?) and **object-level** (may this user touch *this* record?). Missing object-level checks are called BOLA/IDOR and are the number one API vulnerability (OWASP API Security Top 10).

Vulnerable vs correct:

```python
# VULNERABLE: any logged-in user can read any order by guessing ids
@app.get("/orders/{order_id}")
def get_order(order_id: int, user=Depends(current_user), db=Depends(get_db)):
    return db.get(Order, order_id)

# CORRECT: scope the query to the owner; return 404 (not 403) to avoid leaking existence
@app.get("/orders/{order_id}")
def get_order(order_id: int, user=Depends(current_user), db=Depends(get_db)):
    order = db.scalar(select(Order).where(Order.id == order_id, Order.user_id == user.id))
    if order is None:
        raise HTTPException(404)
    return order
```

A small reusable permission layer (pure Python, runs anywhere):

```python
from enum import Enum
from functools import wraps

class Role(str, Enum):
    VIEWER = "viewer"
    EDITOR = "editor"
    ADMIN = "admin"

PERMISSIONS = {
    Role.VIEWER: {"post:read"},
    Role.EDITOR: {"post:read", "post:create", "post:update"},
    Role.ADMIN: {"post:read", "post:create", "post:update", "post:delete", "user:manage"},
}

def can(role: Role, perm: str) -> bool:
    return perm in PERMISSIONS.get(role, set())

def require(perm: str):
    def deco(fn):
        @wraps(fn)
        def wrapper(user, *a, **kw):
            if not can(user["role"], perm):
                raise PermissionError(f"missing {perm}")
            return fn(user, *a, **kw)
        return wrapper
    return deco

@require("post:delete")
def delete_post(user, post_id):
    return f"deleted {post_id}"

print(delete_post({"role": Role.ADMIN}, 7))         # deleted 7
try:
    delete_post({"role": Role.EDITOR}, 7)
except PermissionError as e:
    print(e)                                         # missing post:delete
```

FastAPI as a dependency factory:

```python
def require_perm(perm: str):
    def dep(user=Depends(current_user)):
        if not can(Role(user["role"]), perm):
            raise HTTPException(403, "Forbidden")
        return user
    return dep

@app.delete("/posts/{post_id}")
def delete(post_id: int, user=Depends(require_perm("post:delete"))): ...
```

Django ships users, groups and permissions (`user.has_perm("blog.delete_post")`, `@permission_required`, `PermissionRequiredMixin`) and DRF has permission classes (`IsAuthenticated`, `DjangoModelPermissions`, custom `BasePermission.has_object_permission`). Libraries such as `django-guardian` add per-object permissions, and `Casbin`/`OpenFGA` provide policy engines. Also note:

- Mass assignment: never bind request JSON straight to a model with an `is_admin` field; use explicit input schemas (Pydantic models, DRF serializers with `fields`/`read_only_fields`).
- Default deny, and centralize checks instead of scattering `if user.role == "admin"` everywhere.
- 401 means unauthenticated, 403 means authenticated but forbidden.

## 12. Multi-Factor Authentication and TOTP

MFA requires two or more of: something you know (password), have (phone, hardware key), are (biometrics). **TOTP** (RFC 6238) derives a 6-digit code from a shared secret and the current 30-second time window; authenticator apps (Google Authenticator, Authy, 1Password) compute it offline.

```bash
pip install pyotp qrcode
```

Verified locally:

```python
import pyotp

secret = pyotp.random_base32()          # 32 base32 chars; store encrypted per user
print(len(secret))                      # 32

totp = pyotp.TOTP("JBSWY3DPEHPK3PXP")   # fixed demo secret
print(totp.at(0), totp.at(59))          # 282760 996554  (code for a given unix time)
print(totp.verify(totp.now()))          # True
print(totp.provisioning_uri(name="alice@example.com", issuer_name="MyApp"))
# otpauth://totp/MyApp:alice%40example.com?secret=JBSWY3DPEHPK3PXP&issuer=MyApp
```

Render the provisioning URI as a QR code (the `qrcode` package) and let the user scan it.

Enrollment and login flow:

1. User enables MFA: server generates a secret, shows the QR code. The secret is **not active** until the user submits a valid code (proves the app is set up).
2. Show 8 to 10 single-use **recovery codes** once; store only their hashes.
3. At login: password first, then the TOTP code. Use `totp.verify(code, valid_window=1)` to tolerate one step of clock drift.
4. Prevent replay: remember the last accepted time step per user and reject a code for a step already used.
5. Rate limit the verify endpoint (6 digits is only a million possibilities) and lock out after repeated failures.
6. Encrypt TOTP secrets at rest (for example with `cryptography.fernet.Fernet`) because the server must read them back.

```python
def verify_totp(user, code: str) -> bool:
    totp = pyotp.TOTP(user.totp_secret)
    step = totp.timecode(__import__("datetime").datetime.now())
    if step <= user.last_totp_step:
        return False                       # replay
    if totp.verify(code, valid_window=1):
        user.last_totp_step = step
        return True
    return False
```

Stronger than TOTP: **WebAuthn / passkeys** (phishing-resistant; Python server libraries: `webauthn` by Duo Labs, `fido2`). SMS codes are weakest (SIM swap). Django: `django-otp`, `django-two-factor-auth`; allauth has built-in MFA in recent versions.

## 13. Secure Cookies, CSRF and CORS

### Cookie attributes

| Attribute | Effect |
|---|---|
| `HttpOnly` | JavaScript (`document.cookie`) cannot read it: defeats cookie theft via XSS |
| `Secure` | Sent only over HTTPS |
| `SameSite=Lax` | Not sent on cross-site subrequests (images, fetch, form POSTs); sent on top-level GET navigations. Modern browser default |
| `SameSite=Strict` | Never sent on cross-site requests (even following a link) |
| `SameSite=None; Secure` | Sent cross-site (needed for third-party embeds, cross-site SPAs) |
| `Max-Age`/`Expires` | Lifetime; omit for a session cookie |
| `Path`, `Domain` | Scope; avoid broad `Domain` (shares with all subdomains) |
| `__Host-` prefix | Cookie name prefix forcing Secure, Path=/, no Domain; strong against subdomain overwrite |

```python
# Flask
app.config.update(
    SESSION_COOKIE_SECURE=True,
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
    PERMANENT_SESSION_LIFETIME=3600 * 8,
)
```

```python
# Django settings.py
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True        # default True
SESSION_COOKIE_SAMESITE = "Lax"       # default Lax
CSRF_COOKIE_SECURE = True
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
```

```python
# FastAPI/Starlette
response.set_cookie("sid", value, httponly=True, secure=True, samesite="lax",
                    max_age=28800, path="/")
```

(These settings are well-known API names; not executed locally.)

### CSRF (Cross-Site Request Forgery)

Attack: while you are logged in at `bank.com`, a page at `evil.com` makes your browser submit `POST bank.com/transfer`. The browser attaches your cookie automatically, so the server thinks it is you.

Defenses:

1. `SameSite=Lax` (or Strict) cookies: blocks most cross-site POSTs. Do not rely on it alone (subdomain and older-browser gaps, and Lax still allows GET navigations, so GET must never change state).
2. **Synchronizer token**: a random per-session token embedded in forms and verified on state-changing requests. Django: `{% csrf_token %}` and `CsrfViewMiddleware` (on by default). Flask: `Flask-WTF` `CSRFProtect`. FastAPI/Starlette: `starlette-csrf` or a custom double-submit-cookie check.
3. **Double-submit cookie** for SPAs: server sets a readable `csrftoken` cookie; the JS copies it into an `X-CSRFToken` header; server compares header to cookie.
4. Verify `Origin`/`Referer` headers on unsafe methods.
5. APIs authenticated purely with an `Authorization: Bearer` header (not cookies) are not CSRF-vulnerable, since browsers do not attach that header automatically.

Never exempt views from CSRF (`@csrf_exempt`) unless they use a different authentication scheme (webhooks with signature verification, bearer APIs).

### CORS (Cross-Origin Resource Sharing)

CORS is a browser mechanism that relaxes the Same-Origin Policy. It is **not** server-side access control: curl ignores it. A misconfiguration lets hostile sites read authenticated responses.

```python
# FastAPI: explicit allowlist (unverified locally)
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],   # exact origins
    allow_credentials=True,                      # only with explicit origins
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    max_age=600,
)
```

Misconfigurations to avoid:

| Mistake | Why dangerous |
|---|---|
| `Access-Control-Allow-Origin: *` together with credentials | Browsers refuse `*` with credentials, but people "fix" it by reflecting the request Origin... |
| Reflecting any `Origin` header and sending `Allow-Credentials: true` | Any website can read the logged-in user's data |
| Regex allowlist `.*example.com` | Matches `evilexample.com` |
| Allowing `null` origin | Sandboxed iframes and `file://` pages can send `Origin: null` |
| Wildcard on internal services | Browsers on the internal network become a bridge |

Use `*` only for truly public, credential-free resources. Django: `django-cors-headers` with `CORS_ALLOWED_ORIGINS`. Flask: `flask-cors`.

## 14. Injection: SQL Injection, XSS and Command Injection

### SQL injection

Occurs when user input is concatenated into SQL, so input is interpreted as code. Verified demonstration with `sqlite3`:

```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (id INTEGER, name TEXT, secret TEXT)")
db.executemany("INSERT INTO users VALUES (?,?,?)", [(1, "alice", "a-secret"), (2, "bob", "b-secret")])

name = "x' OR '1'='1"
# VULNERABLE
q = f"SELECT * FROM users WHERE name = '{name}'"
print(q)
print(db.execute(q).fetchall())
# SAFE: parameterized
print(db.execute("SELECT * FROM users WHERE name = ?", (name,)).fetchall())
```

Output when run:

```
SELECT * FROM users WHERE name = 'x' OR '1'='1'
[(1, 'alice', 'a-secret'), (2, 'bob', 'b-secret')]
[]
```

The vulnerable form returned every row; the parameterized form treated the input as a plain string. Rules:

- Always use bound parameters: `cursor.execute(sql, params)` (placeholders are `?` in sqlite3, `%s` in psycopg/MySQLdb; **do not** use `%` string formatting yourself).
- ORMs (SQLAlchemy, Django ORM) parameterize automatically. Danger zones: `text(f"...{x}")`, Django `.raw(f"...")`, `.extra()`, `RawSQL`, `cursor.execute(f"...")`. Use `text("... WHERE id = :id")` with `.params(id=x)` or Django `.raw(sql, [x])`.
- Identifiers (table/column names, `ORDER BY`) cannot be parameters: map user input through an **allowlist** (`{"name": User.name, "created": User.created}[sort_key]`).
- Least privilege: the app's DB user should not be superuser or own the schema; do migrations with a separate role.

### Cross-Site Scripting (XSS)

Attacker-controlled data is rendered into HTML as markup, running JavaScript in victims' browsers (steal data, perform actions). Escaping converts special characters (verified):

```python
import html
print(html.escape('<script>alert(1)</script>'))
# &lt;script&gt;alert(1)&lt;/script&gt;
```

- Jinja2 in Flask autoescapes `.html` templates; Django templates autoescape by default. XSS appears when you bypass it: Jinja `{{ x|safe }}`, `Markup(user_input)`, Django `{{ x|safe }}`, `mark_safe(user_input)`, `{% autoescape off %}`, or building HTML with f-strings.
- If you must allow rich text, sanitize with an allowlist library (`nh3` or `bleach`), not regexes.
- `json` data embedded into `<script>`: use Jinja's `|tojson` filter or Django's `json_script`.
- Do not put untrusted data into `href="javascript:..."`; validate URL schemes (`http`, `https`).
- JSON APIs: serve `Content-Type: application/json` and `X-Content-Type-Options: nosniff`; the React/Angular/Vue frontends escape by default (watch `dangerouslySetInnerHTML`, `v-html`, `[innerHTML]`).
- A **Content-Security-Policy** header is the safety net (section 17).

### Command injection

```python
import subprocess

filename = "report.pdf; rm -rf ~"
# VULNERABLE: shell=True interprets the ; metacharacter
subprocess.run(f"convert {filename} out.png", shell=True)

# SAFE: argument list, no shell
subprocess.run(["convert", filename, "out.png"], check=True, timeout=30)
```

Prefer pure-Python libraries over shelling out; if you must, use argument lists, never `shell=True` with user input, and an allowlist for values. `os.system`, `os.popen`, `eval`, `exec` and `compile` on user input are all remote code execution.

### Other injection types

- NoSQL injection: `{"$ne": null}` objects in Mongo queries; validate types (Pydantic) so a string field cannot be a dict.
- Template injection (SSTI): never pass user input as the *template source* (`Template(user_input).render()` in Jinja2 allows code execution). Use `jinja2.sandbox.SandboxedEnvironment` if you must.
- Header injection / log injection: strip CR/LF from user values placed in headers or log lines.
- LDAP, XPath, XML (XXE): use `defusedxml` instead of the stdlib XML parsers on untrusted XML.

## 15. SSRF, Path Traversal and Insecure Deserialization

### SSRF (Server-Side Request Forgery)

If your server fetches a URL supplied by the user (webhook, image import, link preview), an attacker points it at internal resources: `http://localhost:6379`, `http://169.254.169.254/latest/meta-data/` (cloud metadata credentials), or internal admin services.

Mitigations (apply together):

1. Allowlist schemes (`https`) and, where possible, hostnames.
2. Resolve DNS yourself and reject private, loopback, link-local and reserved addresses. Verified helper:

```python
import ipaddress, socket
from urllib.parse import urlparse

def is_safe_url(url: str) -> bool:
    p = urlparse(url)
    if p.scheme not in ("http", "https") or not p.hostname:
        return False
    try:
        infos = socket.getaddrinfo(p.hostname, p.port or (443 if p.scheme == "https" else 80))
    except socket.gaierror:
        return False
    for info in infos:
        ip = ipaddress.ip_address(info[4][0])
        if ip.is_private or ip.is_loopback or ip.is_link_local or ip.is_reserved or ip.is_multicast:
            return False
    return True

print(ipaddress.ip_address("169.254.169.254").is_link_local)   # True
print(ipaddress.ip_address("127.0.0.1").is_loopback)           # True
print(ipaddress.ip_address("10.1.2.3").is_private)             # True
print(is_safe_url("http://127.0.0.1:6379"))                    # False
print(is_safe_url("file:///etc/passwd"))                       # False
```

3. Defeat DNS rebinding (the name resolves to a public IP at check time, a private one at connect time): connect to the checked IP, or use an egress proxy.
4. Disable or re-validate redirects (`follow_redirects=False` in httpx, `allow_redirects=False` in requests).
5. Set timeouts and response size limits.
6. Network layer: egress firewall; on AWS require IMDSv2 and block metadata access from app containers.

### Path traversal

User-supplied file names like `../../etc/passwd` escape the intended directory.

```python
from pathlib import Path

BASE = Path("/srv/uploads").resolve()

def safe_path(user_name: str) -> Path:
    p = (BASE / user_name).resolve()
    if not p.is_relative_to(BASE):        # Python 3.9+
        raise ValueError("path traversal blocked")
    return p

print(safe_path("a/b.txt"))               # /srv/uploads/a/b.txt (on this machine)
try:
    safe_path("../../etc/passwd")
except ValueError as e:
    print(e)                              # path traversal blocked
```

Also: never trust `UploadFile.filename`; generate your own stored name (`uuid4().hex` plus an extension from an allowlist). `werkzeug.utils.secure_filename` helps in Flask. Starlette `StaticFiles` and Flask `send_from_directory` already guard traversal, while `open(request_param)` does not. Zip extraction: validate member names (zip slip) before `extractall`; `tarfile` in Python 3.12+ supports `filter="data"` (3.14 makes it the default).

### Insecure deserialization

`pickle.loads` on untrusted bytes executes arbitrary code. Demonstration (harmless payload, verified):

```python
import pickle

class Evil:
    def __reduce__(self):
        return (print, ("code executed during unpickling!",))

blob = pickle.dumps(Evil())
pickle.loads(blob)         # prints: code executed during unpickling!
```

An attacker would substitute `os.system`. Rules:

- Never unpickle data from users, from caches an attacker can write to, or from message queues that are not fully trusted. Same for `marshal`, `shelve`, `joblib.load`, `torch.load` (use `weights_only=True`), and `numpy.load(allow_pickle=True)`.
- Use JSON, MessagePack, Protobuf or Pydantic-validated data. Celery: keep `task_serializer="json"` and `accept_content=["json"]`.
- YAML: `yaml.load(data)` without a safe Loader can construct arbitrary objects. Use `yaml.safe_load`.

```python
import yaml
print(yaml.safe_load("a: 1\nb: [2, 3]"))   # {'a': 1, 'b': [2, 3]}
# yaml.safe_load("!!python/object/apply:os.system ['id']") raises ConstructorError
```

(`yaml` needs `pip install pyyaml`; this snippet was not run locally.) If you must sign pickled cache entries, use HMAC with a secret key (Django's signing framework / `itsdangerous`), but moving to JSON is better.

## 16. Input Validation, Rate Limiting and Brute-Force Defense

### Validate at the boundary

Validate type, length, range, format and allowed values on the server, whatever the frontend does. Pydantic gives this declaratively:

```python
from pydantic import BaseModel, EmailStr, Field, field_validator   # EmailStr needs pip install "pydantic[email]"

class SignUp(BaseModel):
    email: EmailStr
    password: str = Field(min_length=12, max_length=128)
    age: int = Field(ge=13, le=120)
    username: str = Field(pattern=r"^[a-z0-9_]{3,20}$")

    @field_validator("password")
    @classmethod
    def not_common(cls, v):
        if v.lower() in {"password1234", "123456789012"}:
            raise ValueError("too common")
        return v
```

Principles: allowlist over denylist; reject, do not "clean" silently; cap request body size and JSON depth (at the proxy and in the framework); set `extra="forbid"` to reject unexpected fields (stops mass assignment); validate again for business rules (the order belongs to this user). Validation is not escaping: still use parameterized queries and output escaping.

File uploads: check size, check actual content type with magic bytes (`python-magic`/`filetype`) not the client header, restrict extensions, store outside the web root with random names, serve with `Content-Disposition: attachment` where appropriate, and scan if needed.

### Rate limiting

Protects login, password reset, OTP verification, sign-up and expensive endpoints from brute force and abuse.

| Algorithm | Idea |
|---|---|
| Fixed window | Count requests per calendar window; simple, allows bursts at boundaries |
| Sliding window | Smoother; log or weighted counter |
| Token bucket | Tokens refill at a rate; allows controlled bursts |

A runnable in-memory token bucket (verified logic):

```python
import time

class TokenBucket:
    def __init__(self, rate: float, capacity: int):
        self.rate, self.capacity = rate, capacity
        self.tokens, self.last = float(capacity), time.monotonic()

    def allow(self) -> bool:
        now = time.monotonic()
        self.tokens = min(self.capacity, self.tokens + (now - self.last) * self.rate)
        self.last = now
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False

b = TokenBucket(rate=1, capacity=3)
print([b.allow() for _ in range(5)])    # [True, True, True, False, False]
```

In production, in-process counters break with multiple workers; use a shared store. Redis fixed window:

```python
def hit(r, key: str, limit: int, window: int) -> bool:
    n = r.incr(key)
    if n == 1:
        r.expire(key, window)
    return n <= limit
```

Libraries (unverified locally): `slowapi` (FastAPI/Starlette), `Flask-Limiter`, `django-ratelimit`, DRF throttling (`DEFAULT_THROTTLE_RATES`). Return `429 Too Many Requests` with a `Retry-After` header. Behind a proxy, take the client IP from a **trusted** `X-Forwarded-For` hop only (otherwise attackers spoof it). Also rate limit per account (not only per IP) to resist distributed credential stuffing, and apply progressive delays, CAPTCHA, or temporary lockout (be careful that lockout enables denial of service against a victim account).

## 17. Secrets, HTTPS/HSTS, Security Headers and Dependencies

### Secrets management

- Never commit secrets (API keys, DB passwords, `SECRET_KEY`, JWT keys). Read them from environment variables or a secrets manager (AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, HashiCorp Vault, Doppler, 1Password).
- Keep `.env` in `.gitignore`; commit a `.env.example` with fake values.
- Load config with typed settings:

```python
# pip install pydantic-settings (unverified locally)
from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env")
    database_url: SecretStr
    jwt_secret: SecretStr

settings = Settings()                       # fails fast at startup if missing
print(settings.jwt_secret)                  # **********  (SecretStr hides the value in logs)
key = settings.jwt_secret.get_secret_value()
```

- Generate strong secrets with `python -c "import secrets; print(secrets.token_urlsafe(32))"`.
- If a secret leaks into git, **rotate it**; deleting the commit does not help. Add pre-commit scanners (`gitleaks`, `detect-secrets`, `trufflehog`) and enable GitHub secret scanning.
- Use different secrets per environment; rotate on a schedule; give each service least privilege credentials.
- Django: never run with `DEBUG=True` in production (it exposes settings and tracebacks); keep `SECRET_KEY` out of the repo; run `python manage.py check --deploy`.
- `random` is not cryptographically secure; use `secrets` / `os.urandom` for tokens, reset links and keys.

### HTTPS and HSTS

Terminate TLS at a reverse proxy/load balancer (nginx, Caddy, cloud LB) with certificates from Let's Encrypt. Redirect HTTP to HTTPS. **HSTS** (`Strict-Transport-Security: max-age=31536000; includeSubDomains`) tells browsers to use HTTPS only, defeating downgrade/strip attacks; add `preload` only when you are sure all subdomains support HTTPS. When a proxy terminates TLS, the app must trust `X-Forwarded-Proto` (Django `SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")`, uvicorn `--proxy-headers --forwarded-allow-ips`) or it will think requests are plain HTTP and build wrong redirect URLs.

### Security headers

| Header | Purpose |
|---|---|
| `Strict-Transport-Security` | Force HTTPS |
| `Content-Security-Policy` | Restrict script/style/image sources; strongest XSS mitigation (e.g. `default-src 'self'; script-src 'self'; frame-ancestors 'none'`) |
| `X-Content-Type-Options: nosniff` | Stop MIME sniffing |
| `X-Frame-Options: DENY` or CSP `frame-ancestors` | Clickjacking protection |
| `Referrer-Policy: strict-origin-when-cross-origin` | Limit Referer leakage |
| `Permissions-Policy` | Disable unused browser features (camera, geolocation) |
| `Cross-Origin-Opener-Policy` / `Cross-Origin-Resource-Policy` | Isolate browsing context and resources |

A tiny Starlette/FastAPI middleware (unverified locally):

```python
from starlette.middleware.base import BaseHTTPMiddleware

class SecurityHeaders(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        resp = await call_next(request)
        resp.headers["X-Content-Type-Options"] = "nosniff"
        resp.headers["X-Frame-Options"] = "DENY"
        resp.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
        resp.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
        resp.headers["Content-Security-Policy"] = "default-src 'self'; frame-ancestors 'none'"
        return resp

app.add_middleware(SecurityHeaders)
```

Django: `SecurityMiddleware` with `SECURE_HSTS_SECONDS`, `SECURE_CONTENT_TYPE_NOSNIFF`, `SECURE_REFERRER_POLICY`, and `django-csp` for CSP. Flask: `flask-talisman`. Check your site with securityheaders.com or Mozilla Observatory. Also hide stack traces and versions (`Server` header) and return generic errors to clients.

### Dependency security

- Pin and lock dependencies (`uv.lock`, `poetry.lock`, `pip-compile` with hashes) for reproducible builds.
- Scan: `pip-audit` (checks against the PyPI advisory database), `safety`, GitHub Dependabot/Renovate, `osv-scanner`. Static analysis: `bandit` (flags `pickle`, `eval`, `shell=True`, weak hashes, hardcoded passwords), `semgrep`, `ruff` with `S` (flake8-bandit) rules.
- Defend against **typosquatting** and dependency confusion: verify package names, use a private index with care (`--index-url` vs `--extra-index-url` risk), install with `--require-hashes` in CI where feasible.
- Keep Python, the base image and OS packages patched; use minimal base images.
- Keep the dependency count small, review new ones, and run CI audits on a schedule, since new CVEs appear against old code.

```bash
pip install pip-audit bandit
pip-audit -r requirements.txt
bandit -r app/
ruff check --select S app/
```

(Commands are standard CLIs; not run locally.)

## 18. OWASP Top 10 Mapped to Python

OWASP Top 10 (2021 edition, the current stable list at the time of writing) with Python-specific examples:

| # | Category | Python example | Mitigation |
|---|---|---|---|
| A01 | Broken Access Control | Missing object-level checks (IDOR), `is_admin` mass assignment, forced browsing to `/admin` | Owner-scoped queries, deny by default, centralized permissions, explicit schemas |
| A02 | Cryptographic Failures | MD5 passwords, `random` for tokens, plain HTTP, hard-coded keys | Argon2/bcrypt, `secrets`, TLS + HSTS, KMS |
| A03 | Injection | f-string SQL, `shell=True`, `eval`, SSTI, XSS via `\|safe` | Parameterized queries, argument lists, autoescaping, validation |
| A04 | Insecure Design | No rate limit on password reset, business-logic flaws | Threat modelling, abuse cases, limits and quotas |
| A05 | Security Misconfiguration | `DEBUG=True`, default credentials, open CORS, verbose errors, exposed `/docs` in admin tools | `manage.py check --deploy`, config review, env-specific settings |
| A06 | Vulnerable and Outdated Components | Old Django/Pillow/requests with known CVEs | `pip-audit`, Dependabot, lock files |
| A07 | Identification and Authentication Failures | Weak passwords, no MFA, session fixation, JWT `alg=none` | Strong hashing, MFA, session rotation, explicit JWT algorithms |
| A08 | Software and Data Integrity Failures | `pickle.loads` on untrusted data, unsigned updates, unpinned CI actions | JSON, signed artifacts, hash-pinned deps, pinned GitHub Actions |
| A09 | Security Logging and Monitoring Failures | No login failure logs, secrets in logs | Structured audit log, alerts, redaction |
| A10 | Server-Side Request Forgery | `requests.get(user_url)` | URL allowlist, IP checks, no redirects, egress rules |

OWASP also publishes an **API Security Top 10** (2023), where the top items are Broken Object Level Authorization, Broken Authentication, Broken Object Property Level Authorization (mass assignment and excessive data exposure: return only fields you intend, use response models), Unrestricted Resource Consumption (rate limits, pagination caps), and Broken Function Level Authorization.

Excessive data exposure example in FastAPI (unverified locally): always declare a response model so internal fields cannot leak.

```python
class UserOut(BaseModel):
    id: int
    email: str                  # no password_hash, no is_admin

@app.get("/users/{uid}", response_model=UserOut)
def get_user(uid: int, user=Depends(current_user), db=Depends(get_db)):
    ...
```

## 19. Audit Logging and a Hardening Checklist

### Audit logging

Record who did what, when, from where, and the outcome, for security-sensitive events: logins (success and failure), logouts, password and MFA changes, role/permission changes, token and API-key creation/revocation, data export, admin actions, access-denied events.

```python
import json, logging, sys, time

audit = logging.getLogger("audit")
audit.setLevel(logging.INFO)
h = logging.StreamHandler(sys.stdout)
h.setFormatter(logging.Formatter("%(message)s"))
audit.addHandler(h)

def audit_event(action: str, user_id, ip: str, outcome: str, **extra):
    audit.info(json.dumps({"ts": round(time.time(), 3), "action": action,
                           "user_id": user_id, "ip": ip, "outcome": outcome, **extra}))

audit_event("login", 42, "203.0.113.9", "failure", reason="bad_password")
```

Example output (the timestamp varies):

```
{"ts": 1797351790.123, "action": "login", "user_id": 42, "ip": "203.0.113.9", "outcome": "failure", "reason": "bad_password"}
```

Guidelines: structured (JSON) records; **never log** passwords, tokens, API keys, full card numbers or session ids; sanitize newlines in user-controlled values (log forging); append-only or shipped to a separate system the app cannot rewrite; synchronized clocks; retention policy; alert on anomalies (many failures, impossible travel, privilege changes). Add a request/correlation id to tie events together. Django has `django-auditlog`/`django-simple-history`.

### Hardening checklist

Authentication
- [ ] Passwords hashed with Argon2id (or bcrypt/scrypt/PBKDF2 at modern cost), salted, upgradeable
- [ ] Uniform login errors, rate limiting and lockout/backoff
- [ ] MFA available (TOTP/WebAuthn) with recovery codes
- [ ] Session ids from `secrets`, rotated at login, expired idle and absolute
- [ ] JWT: explicit algorithms, `exp`/`aud`/`iss` validated, short TTL, refresh rotation

Authorization
- [ ] Deny by default; checks on every endpoint and every object
- [ ] Response models/schemas to avoid data over-exposure; input schemas to avoid mass assignment

Data and input
- [ ] Parameterized queries only; allowlists for identifiers
- [ ] Output escaping on; no `|safe`/`mark_safe` on user data
- [ ] No pickle/unsafe YAML on untrusted data; `defusedxml` for XML
- [ ] URL fetching guarded against SSRF; file paths guarded against traversal
- [ ] Upload limits, content checks and random file names

Transport and browser
- [ ] HTTPS everywhere, HSTS, trusted proxy headers configured
- [ ] Cookies `HttpOnly; Secure; SameSite`; CSRF protection on cookie-authenticated routes
- [ ] CORS allowlist of exact origins
- [ ] CSP, nosniff, frame-ancestors, Referrer-Policy

Operations
- [ ] Secrets in env/secret manager, none in git, rotation plan, secret scanning
- [ ] `DEBUG` off, generic error pages, no stack traces to clients
- [ ] Dependencies locked, audited (`pip-audit`), minimal container, non-root user
- [ ] Least-privilege DB user and cloud IAM roles
- [ ] Audit logging, alerting, backups tested
- [ ] Security tests in CI (`bandit`, `ruff S`, `pip-audit`) and periodic review

## Quick Cheat Sheet

| Topic | Do | Don't |
|---|---|---|
| Passwords | `argon2.PasswordHasher().hash/verify`, `check_needs_rehash` | MD5/SHA-256/plain, `==` compare |
| Random tokens | `secrets.token_urlsafe(32)` | `random`, `uuid1`, timestamps |
| Compare secrets | `hmac.compare_digest` | `==` |
| Sessions | HttpOnly+Secure+SameSite cookie, rotate id on login | Put session id in URL |
| JWT | `jwt.decode(t, key, algorithms=["HS256"], audience=..., issuer=...)`, short TTL, `options={"require": ["exp"]}` | Trust header `alg`, skip `exp`, store secrets in payload |
| Refresh tokens | Hash at rest, rotate, detect reuse | Long-lived reusable bearer |
| OAuth2/OIDC | Auth Code + PKCE, `state`, `nonce`, exact redirect URIs | Implicit or password grant |
| Social login | Key by provider `sub`; link only verified emails | Link on unverified email |
| API keys | Prefix + hash, show once, revocable | Store plaintext, send in query string |
| Authz | Object-level checks, default deny, 404 for others' objects | Only role checks, trust client-sent ids |
| TOTP | `pyotp.TOTP(secret).verify(code, valid_window=1)`, recovery codes, rate limit | SMS only, unlimited attempts |
| CSRF | SameSite + CSRF tokens; no state change on GET | `csrf_exempt` on cookie-auth views |
| CORS | Exact origin allowlist | Reflect Origin + credentials, `*` with cookies |
| SQL | `execute(sql, params)`, ORM, allowlist identifiers | f-string/`%` SQL |
| XSS | Autoescape, `nh3` for rich text, CSP | `\|safe`, `mark_safe` on user input |
| Shell | `subprocess.run([...])` | `shell=True`, `os.system`, `eval` |
| SSRF | Scheme+IP checks, no redirects, egress firewall | Fetch arbitrary user URLs |
| Paths | `resolve()` + `is_relative_to(base)` | `open(base + user_input)` |
| Serialization | JSON, `yaml.safe_load` | `pickle.loads`, `yaml.load` on untrusted |
| Rate limit | Redis counters, 429 + Retry-After, per-account too | In-memory counters across workers |
| Headers | HSTS, CSP, nosniff, frame-ancestors, Referrer-Policy | Leave defaults |
| Deps | Lock + `pip-audit` + `bandit` | Unpinned, never updated |
| Logs | Structured audit events, redact secrets | Log passwords/tokens |

## Practice Questions

**1. Why is `hashlib.sha256(password).hexdigest()` unacceptable for storing passwords, and what three properties must a password hash have?**

<details>
<summary>Answer</summary>

SHA-256 is fast and, used alone, unsalted and deterministic, so attackers can test billions of guesses per second and use precomputed tables, and identical passwords produce identical hashes. A password hash must be one-way, salted with a unique random salt per password, and deliberately slow (and ideally memory-hard) with tunable cost. Use Argon2id (`argon2-cffi`), bcrypt, scrypt or high-iteration PBKDF2.

</details>

**2. You call `ph.hash("pw")` twice with argon2-cffi and get different strings. Is something wrong? How does `verify` still work?**

<details>
<summary>Answer</summary>

Nothing is wrong. Each hash uses a fresh random salt, so the outputs differ. The encoded string contains the algorithm, version, cost parameters, salt and hash (`$argon2id$v=19$m=65536,t=3,p=4$salt$hash`), so `verify(stored, password)` re-derives the hash with the embedded salt and parameters and compares in constant time.

</details>

**3. List four checks that must happen when validating a JWT, and explain why `algorithms=[...]` must be passed explicitly.**

<details>
<summary>Answer</summary>

Verify the signature with the right key, `exp` (and `nbf`), `iss` and `aud`; also require that critical claims are present. The algorithm list must be explicit because otherwise an attacker could set `alg` to `none` or switch RS256 to HS256 (using the public key as an HMAC secret) and forge tokens. PyJWT rejects `alg=none` tokens with `InvalidAlgorithmError` when `algorithms=["HS256"]` is given, as verified.

</details>

**4. Why use short-lived access tokens with rotating refresh tokens, and what does "reuse detection" do?**

<details>
<summary>Answer</summary>

JWT access tokens cannot be revoked statelessly, so a short lifetime limits damage if one is stolen. Refresh tokens are stored (hashed) server-side so they can be revoked. With rotation each refresh token is single-use; if an already-used one is presented, it indicates theft or replay, so the server invalidates the whole token family and forces re-authentication.

</details>

**5. Describe the Authorization Code flow with PKCE and say what `state` and `nonce` protect against.**

<details>
<summary>Answer</summary>

The client redirects the user to the authorization server with a `code_challenge` (BASE64URL of SHA-256 of a random `code_verifier`), `state` and optionally `nonce`. After login and consent the server redirects back with a `code`; the client sends the `code` plus the `code_verifier` to the token endpoint and receives tokens. PKCE means a stolen code is useless without the verifier. `state` ties the callback to the browser session that started it (prevents login CSRF); `nonce` is embedded in the ID token and checked to prevent ID token replay.

</details>

**6. A request to `GET /invoices/17` returns another customer's invoice when you change the ID. What class of bug is this and how do you fix it in a SQLAlchemy/FastAPI endpoint?**

<details>
<summary>Answer</summary>

Broken object level authorization (IDOR/BOLA, OWASP A01 and API1). Scope the query by owner: `select(Invoice).where(Invoice.id == invoice_id, Invoice.user_id == user.id)` and return 404 if not found, so ownership is enforced server-side and existence is not leaked. Add a test that user A cannot read user B's objects.

</details>

**7. What is the difference between an injection-safe query and an escaped one, and how do you handle a dynamic `ORDER BY` column?**

<details>
<summary>Answer</summary>

Parameterized queries send SQL and values separately, so values can never become SQL syntax (`cursor.execute("... WHERE name = ?", (name,))`; locally the payload `x' OR '1'='1` returned all rows with f-string SQL and none with a parameter). Identifiers like column names cannot be bound parameters, so map the user's choice through an allowlist dictionary of known columns and reject anything else.

</details>

**8. Explain how CSRF works and which cookie attribute and which additional mechanism defend against it. Why are pure Bearer-header APIs not vulnerable?**

<details>
<summary>Answer</summary>

A malicious site makes the victim's browser send a state-changing request to your site, and the browser attaches the victim's cookies automatically. `SameSite=Lax/Strict` stops most cross-site sends, and synchronizer or double-submit CSRF tokens (plus Origin checks) ensure the request originated from your pages. Bearer APIs are safe because the browser does not automatically attach an `Authorization` header to cross-site requests; JavaScript must add it, and cross-origin JavaScript is restricted by the same-origin policy.

</details>

**9. Why is `pickle.loads(user_data)` dangerous, and what should you use instead? Give the YAML equivalent.**

<details>
<summary>Answer</summary>

Unpickling can call arbitrary callables via `__reduce__`, giving remote code execution (the demo executed `print` during `pickle.loads`; an attacker would use `os.system`). Use JSON, MessagePack or Protobuf validated with Pydantic; in Celery keep the JSON serializer. For YAML use `yaml.safe_load` instead of `yaml.load` with a full loader.

</details>

**10. Design a login endpoint's defenses against brute force and credential stuffing.**

<details>
<summary>Answer</summary>

Use Argon2id so each guess is expensive; return the same error and similar timing for unknown user and wrong password; rate limit per IP and per account with a shared store (Redis) returning 429 with `Retry-After`; apply progressive backoff or CAPTCHA rather than permanent lockout (which allows account DoS); check passwords against breached lists at signup; offer MFA and rate limit the TOTP step too; log failures to the audit log and alert on spikes; and take the client IP only from a trusted proxy header.

</details>
