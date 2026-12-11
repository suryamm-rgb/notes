# Node.js Crypto and Security

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Security mindset and the crypto module](#1-security-mindset-and-the-crypto-module)
2. [Hashing](#2-hashing)
3. [HMAC](#3-hmac)
4. [Password hashing: scrypt, bcrypt and argon2](#4-password-hashing-scrypt-bcrypt-and-argon2)
5. [Secure random values](#5-secure-random-values)
6. [Symmetric encryption with AES](#6-symmetric-encryption-with-aes)
7. [Asymmetric keys, signing and verifying](#7-asymmetric-keys-signing-and-verifying)
8. [Key derivation and key management](#8-key-derivation-and-key-management)
9. [Timing attacks and constant-time comparison](#9-timing-attacks-and-constant-time-comparison)
10. [TLS in Node](#10-tls-in-node)
11. [Tokens: sessions and JWT](#11-tokens-sessions-and-jwt)
12. [Common web vulnerabilities](#12-common-web-vulnerabilities)
13. [Prototype pollution](#13-prototype-pollution)
14. [Denial of service and resource limits](#14-denial-of-service-and-resource-limits)
15. [Dependency security](#15-dependency-security)
16. [Secrets and configuration](#16-secrets-and-configuration)
17. [The permission model](#17-the-permission-model)
18. [Security checklist](#18-security-checklist)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Security mindset and the crypto module

Two rules guide everything here:

1. **Never invent your own cryptography.** Use well known algorithms through trusted libraries and the built-in `node:crypto`.
2. **Treat all input as hostile** and assume secrets will leak somewhere, so limit the damage.

`node:crypto` wraps OpenSSL. It provides hashes, HMAC, ciphers, key derivation, signatures, random numbers, and key exchange.

```js
import crypto from 'node:crypto';          // or require('node:crypto')
import { webcrypto } from 'node:crypto';   // Web Crypto, also the global `crypto`
```

Vocabulary:

| Term | Meaning |
|---|---|
| Hash | One-way fingerprint of data (cannot be reversed) |
| HMAC | Hash combined with a secret key, proves integrity and authenticity |
| Encryption | Reversible scrambling with a key, gives confidentiality |
| Signature | Proof that the holder of a private key produced a message |
| Salt | Random value added before hashing so identical inputs give different hashes |
| Nonce / IV | Value that must be unique per encryption operation |

---

## 2. Hashing

A hash function turns any input into a fixed length digest. The same input always gives the same output, a tiny change gives a completely different output, and you cannot go backwards.

```js
import crypto from 'node:crypto';

const h = crypto.createHash('sha256').update('hello').digest('hex');
console.log(h);
// 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
```

Verified: the SHA-256 of `hello` is exactly the string above.

Output encodings: `'hex'`, `'base64'`, `'base64url'`, or no argument for a `Buffer`.

Hashing large files with streams (constant memory):

```js
import { createReadStream } from 'node:fs';
import { pipeline } from 'node:stream/promises';

async function fileHash(path) {
  const hash = crypto.createHash('sha256');
  await pipeline(createReadStream(path), hash);
  return hash.digest('hex');
}
```

One-shot helper (Node 21.7+, 20.12+): `crypto.hash('sha256', 'hello')` is faster for small inputs.

Which algorithm:

| Algorithm | Status | Use for |
|---|---|---|
| MD5, SHA-1 | Broken for security | Only legacy checksums, never signatures or passwords |
| SHA-256, SHA-384, SHA-512 | Good | Integrity, fingerprints, content addressing |
| SHA-3, BLAKE2 (`blake2b512`) | Good | Modern alternatives |

List supported ones with `crypto.getHashes()`.

Important: **plain hashes are not suitable for passwords.** SHA-256 is designed to be fast, so an attacker can try billions of guesses per second. See section 4.

Typical legitimate uses: ETags, cache keys, checksums for downloads, deduplication, Git style content ids.

---

## 3. HMAC

An HMAC mixes a **secret key** into the hash. Only someone with the key can create or verify the tag. It protects against tampering.

```js
const tag = crypto.createHmac('sha256', 'secret-key').update('hello').digest('hex');
console.log(tag);
// 406e4b43f87095aa86ca6299d25e875921fefa180f02043bb29bec5681c0c2d0  (for key "k")
```

Use cases:

- Verifying **webhooks** (GitHub, Stripe send an HMAC of the body in a header).
- Signing cookies and tokens.
- API request signing (AWS style).

Verifying a webhook correctly:

```js
function verifyWebhook(rawBody, signatureHeader, secret) {
  const expected = crypto.createHmac('sha256', secret).update(rawBody).digest();
  const given = Buffer.from(signatureHeader.replace('sha256=', ''), 'hex');
  return given.length === expected.length && crypto.timingSafeEqual(given, expected);
}
```

Two details: compute the HMAC over the **raw bytes** of the body (not re-serialized JSON), and compare with `timingSafeEqual` (section 9).

Keys should be long random values (32 bytes or more), not human passwords.

---

## 4. Password hashing: scrypt, bcrypt and argon2

Passwords need a hash that is **deliberately slow and memory hungry**, with a **unique salt** per user. Then stolen hashes are expensive to crack.

| Algorithm | Notes |
|---|---|
| **argon2id** | Current recommendation (winner of the Password Hashing Competition). Package `argon2`. Node 24 adds `crypto.argon2` |
| **scrypt** | Built into Node, memory hard, a solid choice with no dependency |
| **bcrypt** | Older but widely used (package `bcrypt` or `bcryptjs`). Truncates passwords at 72 bytes |
| **PBKDF2** | Built in, FIPS friendly, needs very high iteration counts (600,000 or more for SHA-256) |

### scrypt (built in)

```js
import crypto from 'node:crypto';
import { promisify } from 'node:util';
const scrypt = promisify(crypto.scrypt);

export async function hashPassword(password) {
  const salt = crypto.randomBytes(16);
  const key = await scrypt(password, salt, 64);               // async: runs in the libuv pool
  return `scrypt$${salt.toString('hex')}$${key.toString('hex')}`;
}

export async function verifyPassword(password, stored) {
  const [, saltHex, keyHex] = stored.split('$');
  const expected = Buffer.from(keyHex, 'hex');
  const actual = await scrypt(password, Buffer.from(saltHex, 'hex'), expected.length);
  return crypto.timingSafeEqual(actual, expected);
}
```

Defaults are `N=16384, r=8, p=1`. For new systems raise cost, for example `{ N: 2 ** 17, r: 8, p: 1, maxmem: 256 * 1024 * 1024 }`, and store the parameters with the hash so you can upgrade later.

A verified run of `scryptSync('pw', salt, 32)` returns a deterministic key for the same salt and a different one if the salt changes.

### bcrypt

```js
import bcrypt from 'bcrypt';

const hash = await bcrypt.hash(password, 12);   // cost 12: about 250ms; format includes salt and cost
const ok = await bcrypt.compare(password, hash);
```

### argon2

```js
import argon2 from 'argon2';

const hash = await argon2.hash(password, { type: argon2.argon2id, memoryCost: 2 ** 16, timeCost: 3 });
const ok = await argon2.verify(hash, password);
```

Practices:

- Always use the **async** versions. The sync versions block the event loop for 100+ ms.
- Tune cost so one hash takes roughly 100 to 500 ms on your server.
- The hash string should carry algorithm, parameters, and salt, so you can **rehash on login** when parameters get stale.
- Consider a **pepper**: a secret from an environment variable (or HSM) mixed in via HMAC before hashing. A database leak alone is then not enough.
- Rate limit login attempts and add lockout or delays, since slow hashing also lets attackers burn your CPU.
- Hashing is CPU work that uses the libuv pool (4 threads by default). Heavy login traffic can saturate it. Raise `UV_THREADPOOL_SIZE` or put authentication on separate workers.
- Reject extremely long passwords (for example over 1024 characters) to prevent DoS.

---

## 5. Secure random values

`Math.random()` is **not** secure. It is predictable. For tokens, ids, keys, salts, and nonces use `crypto`:

```js
crypto.randomBytes(32).toString('hex');   // 64 hex chars token
crypto.randomUUID();                      // '3b9c...-4...' (v4, 36 chars)
crypto.randomInt(100);                    // 0..99 unbiased
crypto.randomInt(1000, 2000);             // 1000..1999
crypto.getRandomValues(new Uint8Array(16));   // web style
```

Verified: `randomUUID()` returns 36 characters and `randomInt(10)` is always below 10.

Do not do `crypto.randomBytes(4).readUInt32BE() % n` (modulo bias); use `randomInt`.

URL safe tokens: `crypto.randomBytes(32).toString('base64url')`.

How long: session ids and API keys need at least 128 bits (16 bytes) of randomness; 256 bits is comfortable.

For a "forgot password" token, store only a **hash** of the token in the database, so a database leak cannot be used to reset accounts:

```js
const token = crypto.randomBytes(32).toString('base64url');         // sent by email
const stored = crypto.createHash('sha256').update(token).digest('hex');   // saved in the DB
```

(A fast hash is fine here, because the token already has high entropy.)

---

## 6. Symmetric encryption with AES

Symmetric encryption uses the **same key** to encrypt and decrypt. The standard cipher is **AES**. Use an **authenticated** mode, **AES-256-GCM**, which provides both confidentiality and tamper detection. Avoid ECB (patterns leak) and unauthenticated CBC or CTR (attackers can flip bits).

```js
import crypto from 'node:crypto';

const key = crypto.randomBytes(32);     // 256-bit key (store securely, not in code)

export function encrypt(plaintext, key) {
  const iv = crypto.randomBytes(12);                              // 96-bit nonce, unique per message
  const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
  const enc = Buffer.concat([cipher.update(plaintext, 'utf8'), cipher.final()]);
  const tag = cipher.getAuthTag();                                // 16 bytes
  return Buffer.concat([iv, tag, enc]).toString('base64');        // pack iv + tag + ciphertext
}

export function decrypt(payload, key) {
  const buf = Buffer.from(payload, 'base64');
  const iv = buf.subarray(0, 12);
  const tag = buf.subarray(12, 28);
  const enc = buf.subarray(28);
  const decipher = crypto.createDecipheriv('aes-256-gcm', key, iv);
  decipher.setAuthTag(tag);
  return Buffer.concat([decipher.update(enc), decipher.final()]).toString('utf8');   // throws if tampered
}

const token = encrypt('secret', key);
console.log(decrypt(token, key));         // secret
```

A round trip of `'secret'` was verified and printed `secret`.

Rules:

1. **Never reuse an IV with the same key** in GCM. Doing so breaks security completely. Generate a random 12-byte IV for every message.
2. The IV is not secret, so store it next to the ciphertext.
3. `decipher.final()` throws `Unsupported state or unable to authenticate data` when the data or tag was modified. Treat that as an attack or corruption.
4. **Additional authenticated data**: `cipher.setAAD(Buffer.from('user:42'))` binds unencrypted context so ciphertext cannot be moved to another record.
5. The key must be exactly 32 bytes for AES-256. Derive it from a password with scrypt (section 8), never use the password directly.
6. Encrypting more than about 2^32 messages with one random-IV key risks collision; rotate keys.
7. Chacha20-Poly1305 (`chacha20-poly1305`) is a good alternative with similar usage.

Encrypting streams is also possible: `createCipheriv` returns a stream you can `pipeline` through, but then GCM's tag is only available at the end, so decrypting stream data before verifying the tag is risky. For big files consider chunked formats.

Encryption does **not** replace access control, and **encryption at rest** by your app only helps if keys are kept apart from the data (KMS, vault).

---

## 7. Asymmetric keys, signing and verifying

Asymmetric cryptography has a **public key** (share freely) and a **private key** (keep secret).

- **Signatures**: private key signs, public key verifies. Proves who wrote a message and that it was not changed.
- **Encryption / key exchange**: public key encrypts or agrees on a secret, private key opens it.

### Signing with Ed25519 (modern, small, fast)

```js
const { publicKey, privateKey } = crypto.generateKeyPairSync('ed25519');

const message = Buffer.from('pay 10 to bob');
const signature = crypto.sign(null, message, privateKey);       // null: algorithm is implied
console.log(signature.length);                                   // 64
console.log(crypto.verify(null, message, publicKey, signature)); // true
console.log(crypto.verify(null, Buffer.from('pay 99 to bob'), publicKey, signature)); // false
```

Verified: signature length 64, verification `true`.

### RSA and ECDSA

```js
const { publicKey, privateKey } = crypto.generateKeyPairSync('rsa', { modulusLength: 3072 });

const signer = crypto.createSign('sha256').update(data).end();
const sig = signer.sign(privateKey);
const ok = crypto.createVerify('sha256').update(data).end().verify(publicKey, sig);
```

Prefer `ed25519` or `ec` with `prime256v1` where compatible. RSA needs at least 2048 bits (3072 recommended).

### Exporting and importing keys

```js
const pem = publicKey.export({ type: 'spki', format: 'pem' });
const priv = privateKey.export({ type: 'pkcs8', format: 'pem' });
const imported = crypto.createPublicKey(pem);
```

Private keys can be encrypted when exported: `{ type: 'pkcs8', format: 'pem', cipher: 'aes-256-cbc', passphrase }`.

### Key exchange: ECDH

Two parties derive the same shared secret without transmitting it:

```js
const alice = crypto.createECDH('prime256v1'); alice.generateKeys();
const bob = crypto.createECDH('prime256v1'); bob.generateKeys();
const s1 = alice.computeSecret(bob.getPublicKey());
const s2 = bob.computeSecret(alice.getPublicKey());
console.log(s1.equals(s2));                       // true
```

Run the shared secret through a KDF (HKDF) before using it as a key. Authenticate the public keys (signatures or certificates), otherwise a man in the middle can substitute theirs.

### Encrypting with public keys

`crypto.publicEncrypt` (RSA-OAEP) works only for small payloads. The standard pattern is **hybrid**: generate a random AES key, encrypt the data with it, encrypt the AES key with the recipient's RSA public key.

---

## 8. Key derivation and key management

A **KDF** turns one secret into one or more keys.

```js
// From a password: slow, salted (scrypt)
const key = crypto.scryptSync(passphrase, salt, 32);

// From a strong secret into several purpose keys: HKDF (fast)
const master = crypto.randomBytes(32);
const encKey = Buffer.from(crypto.hkdfSync('sha256', master, salt, 'encryption', 32));
const macKey = Buffer.from(crypto.hkdfSync('sha256', master, salt, 'authentication', 32));
```

Never use the same key for two purposes (signing and encrypting).

Key management practices:

- Do not hard-code keys or commit them. Load from environment variables, a secrets manager (AWS Secrets Manager, Vault, GCP Secret Manager), or a KMS.
- With a **KMS**, use **envelope encryption**: the KMS holds a master key; your app asks it to wrap and unwrap small data keys.
- **Rotate** keys regularly and support multiple active keys: tag each ciphertext with a key id (`kid`) so old data still decrypts.
- Limit who and what can read keys (least privilege), and log access.
- Use `KeyObject` (`crypto.createSecretKey`) when passing keys around. The raw bytes are less likely to leak into logs, and `key.export()` is explicit.
- Zero buffers after use where practical (`buf.fill(0)`), although JavaScript gives no hard guarantee.

---

## 9. Timing attacks and constant-time comparison

A normal comparison with `===` stops at the first differing character. An attacker measuring response times can discover a secret one character at a time.

```js
// BAD
if (providedToken === expectedToken) { ... }

// GOOD
const a = Buffer.from(providedToken);
const b = Buffer.from(expectedToken);
if (a.length === b.length && crypto.timingSafeEqual(a, b)) { ... }
```

`timingSafeEqual` throws if the buffers have different lengths, so check lengths first (the length itself is not secret in most designs). A neat trick is to compare hashes of both values, which always have equal length:

```js
const safeEqual = (x, y) =>
  crypto.timingSafeEqual(
    crypto.createHash('sha256').update(x).digest(),
    crypto.createHash('sha256').update(y).digest(),
  );
```

Use it for API keys, HMAC signatures, session tokens, and password reset tokens. Password hash verification functions (`bcrypt.compare`, `argon2.verify`) already do this.

A related login issue: do not tell the user whether the **username** or the **password** was wrong ("invalid credentials" only), and do a dummy hash when the user does not exist so response times match.

---

## 10. TLS in Node

TLS (the "S" in HTTPS) provides encryption, server authentication via certificates, and integrity for network traffic. Node's `node:tls` module is what `https` builds upon.

Server:

```js
import tls from 'node:tls';
import { readFileSync } from 'node:fs';

const server = tls.createServer(
  { key: readFileSync('key.pem'), cert: readFileSync('cert.pem'), minVersion: 'TLSv1.2' },
  (socket) => {
    console.log('client authorized:', socket.authorized, socket.getProtocol());
    socket.end('hello over TLS\n');
  },
);
server.listen(8443);
```

Client:

```js
const socket = tls.connect({ host: 'example.com', port: 443, servername: 'example.com' }, () => {
  console.log(socket.authorized, socket.getPeerCertificate().subject);
});
```

Guidelines:

- Minimum version **TLS 1.2**, prefer 1.3 (`minVersion: 'TLSv1.2'`). Node 22 defaults to 1.2 as minimum.
- Never set `rejectUnauthorized: false` (or `NODE_TLS_REJECT_UNAUTHORIZED=0`) in production. It disables certificate validation and enables man in the middle attacks. Add a private CA with the `ca` option or `NODE_EXTRA_CA_CERTS=/path/ca.pem` instead.
- **Mutual TLS (mTLS)**: set `requestCert: true, rejectUnauthorized: true, ca: [...]` on the server so clients must present a certificate. Common for service to service traffic.
- **Certificate pinning**: compare `socket.getPeerCertificate().fingerprint256` to an expected value for highly sensitive clients, or pass `checkServerIdentity`.
- Terminate TLS at a reverse proxy (nginx, Caddy, cloud load balancer) in most deployments, and keep certificates renewed automatically (Let's Encrypt and ACME clients).
- Use HSTS (`Strict-Transport-Security`) so browsers never use plain HTTP.
- `tls.getCiphers()` lists ciphers. Do not hand-pick ciphers unless you must; the defaults are sensible.

Local development certificates: `mkcert` creates a trusted local CA and certificates for `localhost`.

---

## 11. Tokens: sessions and JWT

### Server side sessions

The server stores session data (Redis or DB) and sends the browser an opaque random id in a cookie:

```js
res.setHeader('Set-Cookie',
  `sid=${sessionId}; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400`);
```

| Flag | Purpose |
|---|---|
| `HttpOnly` | JavaScript cannot read it (limits XSS damage) |
| `Secure` | Sent over HTTPS only |
| `SameSite=Lax` or `Strict` | Mitigates CSRF |
| `__Host-` prefix | Requires Secure, Path=/, no Domain: stricter |

Sessions are easy to revoke. Regenerate the id after login (prevents session fixation).

### JWT (JSON Web Tokens)

A JWT is `header.payload.signature` (each base64url). The signature (HMAC or asymmetric) proves the issuer. **The payload is only encoded, not encrypted**, so never store secrets in it.

Manual HS256 sketch showing the principle:

```js
const b64 = (o) => Buffer.from(JSON.stringify(o)).toString('base64url');
const header = b64({ alg: 'HS256', typ: 'JWT' });
const payload = b64({ sub: '42', exp: Math.floor(Date.now() / 1000) + 900 });
const sig = crypto.createHmac('sha256', secret).update(`${header}.${payload}`).digest('base64url');
const jwt = `${header}.${payload}.${sig}`;
```

In real projects use `jose` (modern and standards complete) or `jsonwebtoken`. Verification rules:

1. **Pin the algorithm** you expect (`algorithms: ['HS256']`). Never trust the token's `alg` header (the `none` algorithm and RS to HS confusion attacks).
2. Check `exp`, `nbf`, `iss`, and `aud`.
3. Keep access tokens short lived (5 to 15 minutes) and use rotating refresh tokens.
4. JWTs cannot be revoked easily before expiry. Keep a deny list or use sessions when you need instant revocation.
5. Store them in `HttpOnly` cookies rather than `localStorage` when possible.

---

## 12. Common web vulnerabilities

The OWASP Top 10 applies fully to Node servers.

### Injection

**SQL injection**: never concatenate input into queries. Use parameters.

```js
// BAD
db.query(`SELECT * FROM users WHERE email = '${email}'`);
// GOOD
db.query('SELECT * FROM users WHERE email = $1', [email]);
```

**NoSQL injection**: an attacker sends JSON `{"email": {"$ne": null}}` to a Mongo query. Validate types (`typeof email === 'string'`) and use a schema validator.

**Command injection**: see `exec` versus `execFile` (note 12). **Code injection**: never pass user input to `eval`, `new Function`, `vm`, or dynamic `require`.

### Cross-site scripting (XSS)

Untrusted data rendered as HTML runs attacker JavaScript in victims' browsers. Defend with output encoding (template engines escape by default), a **Content-Security-Policy**, `HttpOnly` cookies, and sanitizers such as DOMPurify for rich text.

```js
const escapeHtml = (s) => s.replace(/[&<>"']/g, (c) =>
  ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
```

### CSRF

A malicious site makes the victim's browser send an authenticated request. Defend with `SameSite` cookies, CSRF tokens for form posts, and checking `Origin` headers on state changing requests.

### Path traversal

```js
const root = path.resolve('./public');
const target = path.resolve(root, '.' + decodeURIComponent(urlPath));
if (!target.startsWith(root + path.sep)) throw new Error('forbidden');
```

Inputs such as `../../etc/passwd` or encoded `%2e%2e%2f` must not escape the root. Also beware symlinks (`fs.realpath`).

### SSRF (server side request forgery)

If your server fetches a URL supplied by users, an attacker can target internal services (`http://169.254.169.254/` cloud metadata, `localhost` admin ports). Resolve the host, block private and link-local IP ranges, restrict schemes to http and https, limit redirects, and use an egress allow list.

### Open redirect

Validate redirect targets against an allow list. Never redirect to a raw `?next=` parameter.

### ReDoS (regular expression denial of service)

Patterns such as `/^(a+)+$/` take exponential time on crafted input and freeze the event loop. Avoid nested quantifiers, bound input length, use `safe-regex` checks or a linear-time engine (`re2`).

### Broken authentication and access control

Check **authorization on every request, on the server**, including object level checks (does this user own order 17?). Hiding a button is not security.

### Mass assignment

```js
// BAD: lets the client set { isAdmin: true }
await User.update(req.body);
// GOOD
const { name, email } = req.body;
await User.update({ name, email });
```

### Security headers and CORS

Use `helmet` for Express or set headers manually (note 10). Configure CORS with a strict allow list.

### File uploads

Limit size and count, check the real content type (magic bytes) and not only the extension, generate your own file names, store outside the web root or in object storage, and scan if needed.

### Rate limiting

Throttle login, signup, password reset, and expensive endpoints (`express-rate-limit`, `rate-limiter-flexible`, or at the proxy). Use a shared store such as Redis when running multiple instances.

### Information leakage

Do not return stack traces, SQL errors, framework versions (`X-Powered-By`), or "user not found" distinctions.

---

## 13. Prototype pollution

JavaScript objects inherit from `Object.prototype`. **Prototype pollution** happens when an attacker can set properties on `Object.prototype` (via `__proto__`, `constructor.prototype`), which then appear on **every** object in the process. Consequences range from bypassing checks (`user.isAdmin` is suddenly true) to remote code execution through gadgets in libraries.

### How it happens

Unsafe recursive merge, clone, or "set by path":

```js
function merge(target, source) {
  for (const key in source) {
    if (typeof source[key] === 'object' && source[key] !== null) {
      target[key] = merge(target[key] ?? {}, source[key]);
    } else {
      target[key] = source[key];
    }
  }
  return target;
}

const payload = JSON.parse('{"__proto__": {"isAdmin": true}}');
merge({}, payload);
console.log({}.isAdmin);           // true  <- every object is now "admin"
```

Details worth knowing (verified on Node 22): `JSON.parse('{"__proto__":{"x":1}}')` creates an **own property** named `__proto__`, so `JSON.parse(...).x` is `undefined` and nothing is polluted yet. The pollution occurs when a vulnerable function like the `merge` above copies that key with `target['__proto__'] = ...`, which hits the prototype setter and recursion then writes into `Object.prototype`. Even a plain `Object.assign({}, payload)` changed the **target's** prototype (`t.polluted` was `1`) without polluting the global `Object.prototype`, which is a milder variant.

### Defenses

1. **Block dangerous keys** in any merge or path-setting code:

```js
const BAD = new Set(['__proto__', 'constructor', 'prototype']);
for (const key of Object.keys(source)) {
  if (BAD.has(key)) continue;
  ...
}
```

2. Use objects without a prototype for dictionaries, or `Map`:

```js
const dict = Object.create(null);
const map = new Map();
```

3. Use `Object.hasOwn(obj, key)` rather than `key in obj` or `obj.key` for lookups.
4. **Freeze the prototype**: `Object.freeze(Object.prototype)` at startup (can break poorly written libraries) or run Node with `--disable-proto=delete` (removes `__proto__` accessor) or `--disable-proto=throw`.
5. Validate input with a **schema** that rejects unknown keys (zod `.strict()`, ajv `additionalProperties: false`).
6. Keep libraries (lodash, minimist, qs, merge utilities) patched. Past CVEs hit `lodash.merge`, `set-value`, `minimist`, and others.
7. Test: `JSON.parse('{"__proto__":{"polluted":1}}')` against your merge endpoints, then assert `({}).polluted === undefined`.

---

## 14. Denial of service and resource limits

A single Node process is easy to knock over because one slow operation blocks everyone.

- **Limit request body size** (note 10), header size (`--max-http-header-size`), and number of connections.
- **Timeouts** on everything: server timeouts, database, outbound HTTP.
- **Avoid synchronous heavy work** in handlers: `JSON.parse` of huge bodies, `*Sync` file calls, large `bcrypt` cost with the sync API, catastrophic regex.
- **Back pressure**: use streams and bounded queues; reject (429 or 503) instead of buffering unboundedly.
- **Zip bombs and decompression bombs**: limit the size after decompression (`maxOutputLength` in zlib).
- **Algorithmic complexity**: hash collision style attacks on large user supplied objects, deep recursion in JSON (`JSON.parse` has no depth cap but `RangeError` can happen elsewhere).
- Put rate limiting and a WAF or CDN in front.
- Run with memory limits so a leak crashes one replica, not the host.

---

## 15. Dependency security

Most Node code in production is **other people's code**. A typical app has hundreds of transitive packages. The **supply chain** is a major attack path.

Everyday defenses:

1. **Audit** regularly: `npm audit` (add `--omit=dev` for production), `npm audit fix`. Run it in CI and fail on high severity.
2. **Use the lock file** (`package-lock.json`) and install with `npm ci` in CI and Docker. This installs exactly the locked versions and checks integrity hashes.
3. **Keep updated**: Dependabot or Renovate pull requests, with tests to catch breaks.
4. **Minimize dependencies**. Every package is attack surface. Prefer the standard library (`fetch`, `crypto.randomUUID`, `node:test`, `util.parseArgs`).
5. **Typosquatting**: check the exact package name before installing (`reqeust`, `lodahs` style attacks). Look at downloads, maintainers, and repository link.
6. **Install scripts** (`preinstall`, `postinstall`) run arbitrary code. Use `npm ci --ignore-scripts` where possible, and allow scripts only for packages that need them (`pnpm` blocks by default in recent versions).
7. **Pin or limit ranges** for critical packages. Avoid `*` and `latest`.
8. Review what changed in updates for sensitive packages (`npm diff --diff=pkg@1.0.0 --diff=pkg@1.0.1`).
9. **Provenance and signatures**: `npm audit signatures` verifies registry signatures and provenance attestations. Publish with provenance (`npm publish --provenance`) from CI.
10. Use **2FA** for your npm account, and scoped automation tokens with the least privilege. Revoke old tokens.
11. Use a private registry or proxy cache (Verdaccio, Artifactory) for control, and scoped packages to avoid **dependency confusion** (an attacker publishes a public package with the name of your private one; claim your scope).
12. Scan with tools: Snyk, Socket, OSV-Scanner, GitHub code scanning, `npm audit`. Generate an **SBOM** (`npm sbom`) for compliance.
13. Keep **Node itself** updated. Use an active LTS release. Old versions stop receiving security fixes.
14. Run containers as a non-root user with a minimal base image (`node:22-slim`, distroless).

Reading an audit report: identify whether the vulnerable code path is reachable in your app, whether it is a dev dependency only, and whether a patched version exists. Do not blindly ignore, but triage.

---

## 16. Secrets and configuration

- Never commit secrets. Add `.env` to `.gitignore`, and commit a `.env.example` with fake values.
- Load config from environment variables (Node 20.6+ reads `.env` files natively: `node --env-file=.env app.js`).
- Scan history and commits for leaked keys (`gitleaks`, `trufflehog`, GitHub secret scanning). If a secret leaks, **rotate it**; deleting the commit is not enough.
- In production use a secrets manager and inject at runtime. Avoid putting secrets in Docker image layers (`ENV` and `COPY .env` persist in the image history). Use build secrets (`--mount=type=secret`).
- Do not log secrets, tokens, or full request bodies. Use redaction.
- Validate configuration at startup and **fail fast** if a required secret is missing.
- Different secrets per environment, and per service.

---

## 17. The permission model

Node 20 introduced an experimental **permission model**, which restricts what a process may do. It is **opt-in**: enable it with `--permission`, then grant specific abilities.

```bash
node --permission app.js                                   # denies everything beyond reading the entry script
node --permission --allow-fs-read=/app --allow-fs-write=/app/tmp app.js
node --permission --allow-child-process --allow-worker app.js
```

(In Node 22.13 and later the flag is `--permission`; earlier 20.x and 22.x releases call it `--experimental-permission`. Check `node --help` for your version. Network restrictions such as `--allow-net` exist only in newer releases.)

What it controls:

| Flag | Allows |
|---|---|
| `--allow-fs-read=<path>` | Reading files (use `*` for all) |
| `--allow-fs-write=<path>` | Writing files |
| `--allow-child-process` | Spawning processes |
| `--allow-worker` | Creating worker threads |
| `--allow-addons` | Native addons |
| `--allow-wasi` | WASI |

When something is denied, Node throws an error with `code: 'ERR_ACCESS_DENIED'`. Verified: running `node --permission --allow-fs-read=/private/tmp -e "require('fs').readFileSync('/etc/hosts')"` fails with `ERR_ACCESS_DENIED`.

Runtime checks:

```js
if (process.permission?.has('fs.write', '/tmp')) { /* ... */ }
```

Limitations to remember: it is a **seat belt, not a sandbox**. It does not stop a compromised dependency from doing things you allowed, it does not isolate memory, and it relies on correct path configuration (symlinks are a known caveat). For untrusted code use OS level isolation: containers, gVisor, seccomp, or separate VMs.

Other hardening flags and practices:

- `--disable-proto=delete` (prototype pollution defense, section 13).
- `--frozen-intrinsics` (experimental) freezes built-ins.
- `--no-experimental-fetch` or network egress rules in Kubernetes network policies.
- Run as a **non-root user**, read-only root filesystem, drop Linux capabilities, set `NODE_ENV=production`.
- `process.binding` and `vm` are **not** security boundaries. Never run untrusted code with `vm` alone.

---

## 18. Security checklist

Before shipping a Node service:

- [ ] Input validated by schema (types, lengths, ranges, unknown keys rejected)
- [ ] Parameterized queries only; no string built SQL or shell
- [ ] Passwords hashed with argon2id, scrypt, or bcrypt; unique salt; async API
- [ ] Secrets only from environment or a secrets manager; none in git or logs
- [ ] HTTPS everywhere, HSTS, minimum TLS 1.2, no `rejectUnauthorized: false`
- [ ] Cookies `HttpOnly`, `Secure`, `SameSite`; CSRF protection for cookie auth
- [ ] Authorization checked on the server for every resource
- [ ] Body size, timeouts, and rate limits in place
- [ ] Security headers (helmet) and strict CORS
- [ ] Error responses generic, no stack traces; full details only in logs
- [ ] `npm ci`, lock file, `npm audit` in CI, Dependabot or Renovate
- [ ] Non-root container, minimal base image, up to date LTS Node
- [ ] Prototype pollution safe merges; ReDoS reviewed regexes
- [ ] Logging and alerting on auth failures and anomalies

---

## Quick Cheat Sheet

```js
import crypto from 'node:crypto';

crypto.createHash('sha256').update(data).digest('hex');
crypto.createHmac('sha256', key).update(data).digest('hex');
crypto.randomBytes(32).toString('base64url');   crypto.randomUUID();   crypto.randomInt(n);
await promisify(crypto.scrypt)(password, salt16, 64);                    // password hash
crypto.timingSafeEqual(bufA, bufB);                                      // equal lengths only

// AES-256-GCM: new 12-byte IV every time, store iv + tag + ciphertext
const c = crypto.createCipheriv('aes-256-gcm', key32, iv12);
const d = crypto.createDecipheriv('aes-256-gcm', key32, iv12); d.setAuthTag(tag);

// Signatures
const { publicKey, privateKey } = crypto.generateKeyPairSync('ed25519');
crypto.sign(null, data, privateKey);  crypto.verify(null, data, publicKey, sig);
```

```bash
node --permission --allow-fs-read=/app app.js
node --disable-proto=delete app.js
node --env-file=.env app.js
npm ci --ignore-scripts && npm audit --omit=dev && npm audit signatures
```

| Need | Use |
|---|---|
| Integrity fingerprint | SHA-256 |
| Authenticity with shared secret | HMAC-SHA256 + `timingSafeEqual` |
| Store passwords | argon2id, scrypt, bcrypt (never plain SHA) |
| Confidentiality | AES-256-GCM or ChaCha20-Poly1305 |
| Authenticity with public keys | Ed25519 signatures |
| Random tokens | `crypto.randomBytes`, never `Math.random` |
| Transport | TLS 1.2+ (usually at the proxy) |

---

## Practice Questions

**1. Why must passwords not be stored using plain SHA-256?**

<details>
<summary>Answer</summary>

SHA-256 is fast and unsalted by default, so attackers can test billions of guesses per second and use precomputed tables. Password hashing algorithms (argon2id, scrypt, bcrypt) are intentionally slow, memory hard, and salted, making each guess expensive.
</details>

**2. What is the difference between a hash and an HMAC?**

<details>
<summary>Answer</summary>

A hash has no key, so anyone can compute it; it only detects accidental change if the hash is delivered safely. An HMAC mixes in a secret key, so only holders of the key can create or verify the tag, which provides authenticity as well as integrity.
</details>

**3. Why is `Math.random()` unsuitable for tokens, and what should you use?**

<details>
<summary>Answer</summary>

Its output is predictable (not a cryptographically secure generator), so attackers can guess future or past values. Use `crypto.randomBytes`, `crypto.randomUUID`, or `crypto.randomInt`.
</details>

**4. In AES-GCM, what happens if you reuse an IV with the same key, and where do you store the IV and tag?**

<details>
<summary>Answer</summary>

Reuse destroys confidentiality and authenticity guarantees (an attacker can recover plaintext relationships and forge messages). Generate a fresh random 12-byte IV for each message. IV and auth tag are not secret; store them with the ciphertext (for example `iv || tag || ciphertext`).
</details>

**5. Why use `crypto.timingSafeEqual` instead of `===` for secrets?**

<details>
<summary>Answer</summary>

`===` returns as soon as a difference is found, so response time leaks how many leading characters matched, enabling a timing attack. `timingSafeEqual` takes constant time for equal length inputs (check lengths first, since it throws otherwise).
</details>

**6. Explain prototype pollution and two defenses.**

<details>
<summary>Answer</summary>

An attacker uses keys like `__proto__` or `constructor.prototype` in input that a vulnerable merge or set-by-path function copies, which adds properties to `Object.prototype` so every object inherits them (for example `isAdmin: true`). Defenses: skip dangerous keys, use `Map` or `Object.create(null)`, validate with strict schemas, `Object.hasOwn`, run with `--disable-proto=delete`, and keep libraries patched.
</details>

**7. How do you protect against SQL injection, and what is the NoSQL equivalent risk?**

<details>
<summary>Answer</summary>

Use parameterized queries or an ORM that binds parameters, never string concatenation. In NoSQL databases attackers send objects with operators such as `{ "$ne": null }`; validate that fields are the expected primitive types before building queries.
</details>

**8. What does `--permission` do and what is it not?**

<details>
<summary>Answer</summary>

It enables Node's permission model, denying file system access, child processes, workers, and addons unless granted with flags such as `--allow-fs-read`. Violations throw `ERR_ACCESS_DENIED`. It is a safety restriction for trusted code, not a full sandbox; use containers or VMs for untrusted code.
</details>

**9. List four practices that reduce npm supply chain risk.**

<details>
<summary>Answer</summary>

Commit the lock file and use `npm ci`; run `npm audit` and automated update tools; minimize dependencies and check package names for typosquatting; disable or restrict install scripts (`--ignore-scripts`); use 2FA, scoped tokens and provenance; claim your private scope to avoid dependency confusion.
</details>

**10. A JWT verification library accepts the `alg` from the token header. Why is this dangerous?**

<details>
<summary>Answer</summary>

Attackers can set `alg` to `none` or switch RS256 to HS256 and sign with the public key as the HMAC secret, forging valid tokens. Always specify the allowed algorithms on the server (for example `algorithms: ['RS256']`), and validate `exp`, `iss`, and `aud`.
</details>
