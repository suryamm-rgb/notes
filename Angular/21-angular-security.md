# Angular Security

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Threat Model and Angular's Built-in Protections](#1-the-threat-model-and-angulars-built-in-protections)
2. [XSS Types and How Angular Stops Them](#2-xss-types-and-how-angular-stops-them)
3. [Sanitization and Security Contexts](#3-sanitization-and-security-contexts)
4. [innerHTML, DomSanitizer and bypassSecurityTrust](#4-innerhtml-domsanitizer-and-bypasssecuritytrust)
5. [Template Injection and Other Ways to Bypass Protection](#5-template-injection-and-other-ways-to-bypass-protection)
6. [CSRF and XSRF with HttpClient](#6-csrf-and-xsrf-with-httpclient)
7. [Content Security Policy and Nonces](#7-content-security-policy-and-nonces)
8. [Trusted Types](#8-trusted-types)
9. [Authentication Patterns](#9-authentication-patterns)
10. [OAuth2 and OIDC with PKCE](#10-oauth2-and-oidc-with-pkce)
11. [Authorization and Role-Based Guards](#11-authorization-and-role-based-guards)
12. [Secure Interceptors](#12-secure-interceptors)
13. [CORS](#13-cors)
14. [Clickjacking and Security Headers](#14-clickjacking-and-security-headers)
15. [Dependencies and Supply-Chain Security](#15-dependencies-and-supply-chain-security)
16. [Secrets and Environment Files](#16-secrets-and-environment-files)
17. [Server-Side Rendering Security](#17-server-side-rendering-security)
18. [Route Protection Pitfalls](#18-route-protection-pitfalls)
19. [Best-Practice Checklist](#19-best-practice-checklist)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. The Threat Model and Angular's Built-in Protections

An Angular app is code that **runs in the user's browser**, which is an environment the attacker controls. That has two consequences that shape everything in this note:

1. **Anything shipped to the browser is public** (code, constants, environment values). It can be read, modified and replayed.
2. **Any check done in the browser is advisory.** Real enforcement of authentication, authorization and validation must happen on the server.

What Angular protects you from by default:

| Threat | Built-in protection |
|---|---|
| Cross-site scripting (XSS) via template bindings | All values are treated as untrusted and are escaped or sanitized |
| XSS via `[innerHTML]`, `[href]`, `[style]` | Sanitized per security context |
| Template injection | AOT compilation, no runtime template building from strings |
| CSRF (when the server uses the cookie/header scheme) | `HttpClient` XSRF interceptor |
| Mixed approaches (inline script) | Compatible with strict CSP and Trusted Types |

What Angular does **not** protect you from: weak server APIs, insecure token storage, vulnerable dependencies, exposed secrets, misconfigured CORS, missing headers, broken authorization, or you explicitly bypassing sanitization.

The Angular team publishes a security guide, and reports vulnerabilities via Google's vulnerability reward process (not GitHub issues).

---

## 2. XSS Types and How Angular Stops Them

**XSS** lets an attacker run JavaScript in your page, in the context of your origin. It can then read everything the user can, call your API with the user's cookies or tokens, and rewrite the page.

| Type | How it works | Example |
|---|---|---|
| Stored (persistent) | Malicious input is saved on the server and later served to others | A comment containing `<script>` stored in a database |
| Reflected | Malicious input in a request is echoed back in the response | `?q=<script>...` shown on a search page |
| DOM-based | Client code reads an attacker-controlled source (URL fragment, `postMessage`) and writes it to a dangerous sink | `el.innerHTML = location.hash` |

Angular's defence is that **template bindings never treat data as HTML by default**:

```html
<!-- user() returns '<img src=x onerror=alert(1)>' -->
<p>{{ user().bio }}</p>              <!-- rendered as literal text: escaped -->
<p [innerHTML]="user().bio"></p>     <!-- parsed as HTML, but sanitized: onerror removed -->
```

For `{{ }}` interpolation the value is assigned as `textContent`, so no HTML is ever parsed. The danger returns when you use APIs that sidestep this (section 5).

---

## 3. Sanitization and Security Contexts

When a value is bound to a DOM property, Angular decides which **security context** applies:

| Context | Where | Behaviour |
|---|---|---|
| **HTML** | `[innerHTML]` | Parsed by the browser's inert parser, then dangerous elements and attributes are stripped (`<script>`, event handlers like `onerror`, `javascript:` URLs, etc.). Unsafe parts are removed, the safe remainder is rendered. A warning is logged in dev mode |
| **Style** | `[style]` | In current versions, style values are no longer sanitized (sanitization of style was removed in Angular 10 because modern browsers do not execute script via CSS). Still treat user-controlled CSS as a data exfiltration/UI redress risk |
| **URL** | `[href]`, `[src]` of links/images, `[attr.href]` | Unsafe schemes (`javascript:`, etc.) are prefixed with `unsafe:` and so neutralised. Safe: `http`, `https`, `mailto`, `tel`, `ftp`, relative URLs, and similar |
| **Resource URL** | `<iframe src>`, `<script src>`, `<embed src>`, `<object data>`, `<base href>` | **Never sanitized**. Binding a plain string throws an error. The value must be explicitly trusted with `bypassSecurityTrustResourceUrl` because loading a resource URL runs code |
| **Script** | `<script>` content | Cannot be bound at all |

```html
<a [href]="userUrl">link</a>                     <!-- javascript:alert(1) becomes unsafe:javascript:alert(1) -->
<iframe [src]="videoUrl"></iframe>               <!-- ERROR: unsafe value used in a resource URL context -->
```

Sanitization is **not** perfect protection from every kind of attack; it removes known-dangerous constructs from HTML. Combine it with CSP and Trusted Types for defence in depth.

Also covered: Angular sanitizes **attribute** bindings that are security-sensitive. For example `[attr.href]` goes through URL sanitization and `[attr.src]` for scripts/iframes is blocked or checked. Event handler attributes cannot be bound at all (`[attr.onclick]` is rejected: Angular errors when binding to `on*` attributes).

### Reading the dev-mode warning

```
WARNING: sanitizing HTML stripped some content, see https://g.co/ng/security#xss
```

This appears when sanitization changed the value. It is a signal that the data contained something unsafe or unusual.

---

## 4. innerHTML, DomSanitizer and bypassSecurityTrust

Sometimes you genuinely need to render HTML: a rich-text blog post, an embedded video, a trusted SVG.

### Default: let Angular sanitize

```ts
@Component({
  selector: 'app-post',
  template: `<article [innerHTML]="post().html"></article>`,
})
export class PostComponent { post = input.required<{ html: string }>(); }
```

Sanitization removes scripts and handlers but keeps things like `<b>`, `<a href>`, `<p>`. It will also strip `style` attributes, `<iframe>`, `<form>` etc. Angular's sanitizer is intentionally conservative and not configurable.

### Using DomSanitizer manually

```ts
import { DomSanitizer, SecurityContext } from '@angular/platform-browser';

private sanitizer = inject(DomSanitizer);

clean(html: string): string | null {
  return this.sanitizer.sanitize(SecurityContext.HTML, html);   // returns sanitized string
}
```

### The bypass methods

```ts
this.sanitizer.bypassSecurityTrustHtml(html);
this.sanitizer.bypassSecurityTrustStyle(css);
this.sanitizer.bypassSecurityTrustScript(js);
this.sanitizer.bypassSecurityTrustUrl(url);
this.sanitizer.bypassSecurityTrustResourceUrl(url);
```

They return a branded object (`SafeHtml`, `SafeUrl`, `SafeResourceUrl`, ...) that tells Angular "treat this as already safe, do not sanitize."

### The safe way to use them: build the value from a trusted base plus narrowly validated input

```ts
@Pipe({ name: 'safeYoutube' })
export class SafeYoutubePipe implements PipeTransform {
  private sanitizer = inject(DomSanitizer);

  transform(videoId: string): SafeResourceUrl {
    // Validate input strictly: only the expected ID characters
    if (!/^[\w-]{11}$/.test(videoId)) { throw new Error('Invalid video id'); }
    return this.sanitizer.bypassSecurityTrustResourceUrl(
      `https://www.youtube-nocookie.com/embed/${videoId}`,   // fixed origin, only the id varies
    );
  }
}
```

```html
<iframe [src]="id() | safeYoutube" title="Video" sandbox="allow-scripts allow-same-origin"></iframe>
```

### Why you should avoid bypass

- It disables the only defence between attacker-controlled data and the DOM. One call site that passes user data through is an XSS hole.
- The "Trust" in the name means **you** vouch for the value; Angular will not check it again.
- Easy to misuse in a **pipe** (`| safe`) that is then applied to any string. These generic `safe` pipes are all over blog posts; they turn every template into a potential vulnerability and are an anti-pattern.
- Safer alternatives:
  1. Sanitize with a vetted library on the server or client before storing (DOMPurify) and *still* keep Angular's sanitization in front.
  2. Render structured data (JSON/Markdown AST) with Angular components rather than raw HTML.
  3. Use a Markdown renderer that sanitizes output.
  4. For URLs, validate against an allowlist of origins/schemes.

### Security code review rule

Search the codebase for `bypassSecurityTrust` and `innerHTML`. Every occurrence should have a justification and the input should be either static, server-controlled and trusted, or strictly validated.

---

## 5. Template Injection and Other Ways to Bypass Protection

Angular's protections only apply when you go through Angular's bindings. These are the common ways developers (re)introduce XSS.

### 5.1 Direct DOM access

```ts
// DANGEROUS: bypasses Angular's sanitizer completely
this.el.nativeElement.innerHTML = userInput;
this.renderer.setProperty(el, 'innerHTML', userInput);     // also unsafe: Renderer2 does not sanitize
document.write(userInput);
el.insertAdjacentHTML('beforeend', userInput);
```

`ElementRef.nativeElement` and `Renderer2` talk straight to the DOM. The Angular docs explicitly warn against using `ElementRef` with untrusted data.

### 5.2 Template injection (building templates from strings)

```ts
// DANGEROUS: compiling templates at runtime from user data (JIT)
@Component({ template: userProvidedTemplate })  // not possible with AOT unless JIT is shipped
```

Angular's AOT compiler turns templates into code at build time, so there is no template parser in the browser to inject into. If you ship the JIT compiler (`@angular/compiler`) and compile templates built from user input (for example with `createComponent` on a dynamically composed component, or old `Compiler.compileModuleAndAllComponentsAsync`), user input becomes **template code**, which can execute expressions. Rules:

- Never concatenate user data into a template string.
- Do not use JIT in production.
- Never use `new Function`, `eval`, `setTimeout('string')`.

```ts
// Server-side template injection in SSR frameworks works the same way: do not build
// HTML with string concatenation on the server (e.g. Express res.send(`<div>${q}</div>`)).
```

### 5.3 Unsafe URL handling in code

```ts
window.location.href = params.get('returnUrl')!;   // open redirect / javascript: URL
```

Validate redirect targets (relative paths only, or an allowlist):

```ts
function safeReturnUrl(url: string | null): string {
  return url && url.startsWith('/') && !url.startsWith('//') ? url : '/';
}
```

### 5.4 Third-party libraries and `[innerHTML]`-like props

Rich text editors, chart tooltips, Markdown libraries and map libraries often write HTML directly. Configure them to sanitize, and update them.

### 5.5 `postMessage` and other DOM sources

```ts
window.addEventListener('message', e => {
  if (e.origin !== 'https://trusted.example.com') return;   // always check origin
  // validate e.data shape before use
});
```

### 5.6 Cross-origin storage

`localStorage`, `sessionStorage`, URL fragments and query strings are attacker-influenceable inputs; validate before using in sinks.

---

## 6. CSRF and XSRF with HttpClient

**CSRF (cross-site request forgery)**: a malicious site causes the victim's browser to send a request to your site, and the browser **automatically attaches cookies** (session cookies). The server cannot tell that the request was not intended by the user.

CSRF only matters when authentication is via **ambient credentials** (cookies, HTTP auth). If you send a token manually in an `Authorization: Bearer` header from JavaScript, a cross-site form post cannot add that header, so classic CSRF does not apply (but XSS then can steal the token).

### The cookie-to-header pattern Angular supports

1. The server sets a readable cookie (not HttpOnly) named `XSRF-TOKEN` with a random value on the first GET.
2. Angular's `HttpClient` reads it and adds the header `X-XSRF-TOKEN` to **mutating** requests (POST, PUT, DELETE, PATCH).
3. The server verifies that the header equals the cookie (a different origin cannot read your cookie, so it cannot set the header).

It works out of the box with `provideHttpClient()`:

```ts
// app.config.ts
import { provideHttpClient, withXsrfConfiguration, withNoXsrfProtection } from '@angular/common/http';

providers: [
  provideHttpClient(
    withXsrfConfiguration({ cookieName: 'MY-XSRF', headerName: 'X-MY-XSRF' }),   // customise names
  ),
]
// or disable (only if you use another mechanism):
provideHttpClient(withNoXsrfProtection())
```

Rules and gotchas:

1. The interceptor only adds the header for **relative URLs or same-origin** requests. It does not add it to absolute URLs to other origins (to avoid leaking the token). If your API is on another origin, you need a custom interceptor or a same-origin proxy.
2. It does not add the header on GET/HEAD requests.
3. The server must implement the verification; Angular only provides the client half. Backends: Spring Security, Django, ASP.NET Core antiforgery, `csurf` replacements for Express, etc.
4. Combine with cookie attribute **`SameSite=Lax` or `Strict`**, which on its own blocks most CSRF in modern browsers.
5. Older NgModule apps used `HttpClientXsrfModule.withOptions({...})`.

### Defence summary

| Defence | Where |
|---|---|
| `SameSite` cookies | Server (Set-Cookie) |
| Anti-CSRF token (double submit or synchronizer) | Server + Angular `withXsrfConfiguration` |
| Check `Origin`/`Referer` headers | Server |
| Custom header requirement + strict CORS | Server |
| Use `Authorization` header tokens instead of cookies | Architecture choice (trade-offs in section 9) |

---

## 7. Content Security Policy and Nonces

**CSP** is an HTTP response header that tells the browser which sources of script, style, images, frames, etc. are allowed. A strict CSP is the best second line of defence against XSS: even if an attacker injects markup, inline scripts will not run.

### A strict policy for Angular

```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-<RANDOM>';
  style-src 'self' 'nonce-<RANDOM>';
  img-src 'self' data: https:;
  connect-src 'self' https://api.example.com;
  frame-ancestors 'none';
  base-uri 'self';
  object-src 'none';
  form-action 'self';
```

Why Angular needs special care:

- The production build **inlines critical CSS** and may add small inline scripts, which a strict CSP would block.
- Angular adds `<style>` elements at runtime for component styles.

### ngCspNonce

Put the per-response nonce on the root element, and Angular applies it to the style (and script) tags it creates:

```html
<!-- index.html, with the server replacing the placeholder on every response -->
<app-root ngCspNonce="RANDOM_NONCE_FROM_SERVER"></app-root>
```

```ts
// alternatively provide it programmatically
import { CSP_NONCE } from '@angular/core';
bootstrapApplication(App, { providers: [{ provide: CSP_NONCE, useValue: myNonce }] });
```

The nonce must be **random per response and unpredictable**. A static nonce in `index.html` is useless; the server (or edge function) must inject it for every request. For purely static hosting that cannot template responses, you cannot use nonces; use hash-based CSP or the `autoCsp` build option below.

### Build options

```json
"build": {
  "options": {
    "optimization": { "styles": { "inlineCritical": true } },
    "security": { "autoCsp": true }
  }
}
```

- `security.autoCsp` (application builder) generates a hash-based strict CSP for the scripts in `index.html`, so static hosts can send a CSP without server-side nonces. In the 22.3 builder schema it is still described as experimental/preview and defaults to `false`; it also accepts `{ "unsafeEval": true }` (avoid). Verify its status before relying on it.
- If you disable critical-CSS inlining (`"inlineCritical": false`), you avoid the inline style requirement.

### Practical CSP tips

1. Start in **report-only** mode: `Content-Security-Policy-Report-Only` with a `report-to` endpoint.
2. Avoid `'unsafe-inline'` and `'unsafe-eval'`. AOT-compiled Angular does not need `unsafe-eval`.
3. Dev server (`ng serve`) injects scripts for live reload; test CSP on a production build.
4. Third-party scripts (analytics, chat widgets, fonts) each need to be allowed; prefer self-hosting.
5. Set CSP as an HTTP header, not just a `<meta>` tag (meta cannot do `frame-ancestors`, and reporting is limited).

---

## 8. Trusted Types

**Trusted Types** is a browser feature (Chromium-based browsers; Safari and Firefox support has been arriving, check current tables) that turns dangerous DOM sinks (`innerHTML`, `script.src`, `eval`) into functions that only accept special typed objects produced by a registered policy. It enforces, at run time, that raw strings are never written to those sinks.

Enable with CSP:

```
Content-Security-Policy:
  require-trusted-types-for 'script';
  trusted-types angular angular#bundler;
```

Angular creates its own policies:

| Policy | Used for |
|---|---|
| `angular` | Angular's own sanitized values written to the DOM |
| `angular#bundler` | Lazy chunk loading (script URLs created by the bundler) |
| `angular#unsafe-bypass` | Only used when you call `bypassSecurityTrust*` (add to the allow list only if you must) |

Notes:

- Angular itself is compatible with Trusted Types; the framework's own sinks go through its policies.
- Your code and your dependencies may not be. Anything writing `innerHTML` directly will throw `TypeError: This document requires 'TrustedHTML' assignment` once enforced. Use report-only first.
- Define your own policy for legitimate cases:

```ts
const policy = window.trustedTypes?.createPolicy('my-app', {
  createHTML: (s: string) => DOMPurify.sanitize(s),
});
el.innerHTML = policy ? policy.createHTML(input) as unknown as string : '';
```

- Allow-list policy names in the `trusted-types` directive: `trusted-types angular angular#bundler my-app`.

---

## 9. Authentication Patterns

Authentication proves who the user is. Authorization (section 11) decides what they may do. The frontend has to **store credentials** and **attach them to requests**; where it stores them is the key security decision.

### Options

| Approach | How | XSS risk | CSRF risk | Notes |
|---|---|---|---|---|
| **HttpOnly, Secure, SameSite cookie** (session ID or JWT) | Server sets cookie; browser sends it automatically | JavaScript cannot read it, so XSS cannot steal it (but XSS can still make authenticated requests from the page) | Yes, mitigate with SameSite + CSRF token | Generally recommended for first-party apps |
| **JWT in memory** (a variable in a service) | Access token kept in a signal/service, sent in `Authorization` | Not persisted, harder to steal after the fact, but XSS can read memory while the page runs | None for the header | Lost on refresh, so pair with a refresh mechanism (HttpOnly cookie) |
| **JWT in localStorage / sessionStorage** | Persisted, easy to use | **Readable by any script, including XSS and compromised dependencies** | None | Convenient but least safe; avoid for high-value apps |
| **Backend-for-Frontend (BFF)** | A server component does OAuth and holds tokens, Angular only has a session cookie | Tokens never reach the browser | Mitigate with SameSite/CSRF | The pattern increasingly recommended for SPAs |

### Typical secure design

```
Browser (Angular)                    Server / BFF                    API
   | ---- login (credentials) -----> |                                |
   | <-- Set-Cookie: sid=..;         |                                |
   |     HttpOnly; Secure;           |                                |
   |     SameSite=Lax -------------- |                                |
   | ---- GET /api (cookie) -------> | -- adds access token --------> |
```

### Angular side: auth service with signals

```ts
@Injectable({ providedIn: 'root' })
export class AuthService {
  private http = inject(HttpClient);

  private _user = signal<User | null>(null);
  readonly user = this._user.asReadonly();
  readonly isLoggedIn = computed(() => this._user() !== null);

  login(email: string, password: string) {
    return this.http
      .post<User>('/api/auth/login', { email, password })     // cookie set by the server
      .pipe(tap(u => this._user.set(u)));
  }

  logout() {
    return this.http.post('/api/auth/logout', {}).pipe(tap(() => this._user.set(null)));
  }

  /** Called on app start to restore the session from the cookie. */
  loadSession() {
    return this.http.get<User>('/api/auth/me').pipe(
      tap(u => this._user.set(u)),
      catchError(() => { this._user.set(null); return of(null); }),
    );
  }
}
```

```ts
// restore session before routing begins (Angular 19+ provideAppInitializer; older: APP_INITIALIZER)
provideAppInitializer(() => firstValueFrom(inject(AuthService).loadSession()))
```

### JWT in memory with refresh

```ts
@Injectable({ providedIn: 'root' })
export class TokenStore {
  private token = signal<string | null>(null);   // memory only
  get = () => this.token();
  set = (t: string | null) => this.token.set(t);
}
```

The refresh token should live in an HttpOnly, Secure, SameSite cookie scoped to the refresh endpoint (`Path=/auth/refresh`), with **rotation** (each use issues a new one and invalidates the old) and reuse detection.

### JWT facts to know

- A JWT's payload is **base64url encoded, not encrypted**. Never put secrets in it.
- The client can decode it for display (`exp`, roles) but must **never trust it for security decisions**; the server verifies the signature.
- Keep access tokens short-lived (5 to 15 minutes).
- Logout must also invalidate server-side state (refresh token revocation).

### Common mistakes

1. Storing tokens in `localStorage` and then having an XSS bug.
2. Not handling token expiry (users get 401s mid-session).
3. Handling 401 retry in a way that creates refresh storms (several parallel requests all try to refresh).
4. Using client-side-only logout (just deleting the token) without invalidating the server session.
5. Rolling your own crypto or session system.

---

## 10. OAuth2 and OIDC with PKCE

**OAuth 2.0** is an authorization framework (delegated access). **OpenID Connect (OIDC)** is an identity layer on top of it that gives an ID token. Browser-based apps are **public clients**: they cannot keep a client secret.

### The recommended flow: Authorization Code with PKCE

```
1. App creates code_verifier (random) and code_challenge = BASE64URL(SHA256(code_verifier)).
2. Redirect user to the IdP /authorize with response_type=code, client_id, redirect_uri,
   scope="openid profile email", state, nonce, code_challenge, code_challenge_method=S256.
3. User logs in at the IdP (and consents).
4. IdP redirects back to the app with ?code=...&state=...
5. App verifies state, POSTs to /token with code + code_verifier (no secret).
6. IdP returns access token (+ ID token, + refresh token if allowed).
7. App calls APIs with Authorization: Bearer <access_token>.
```

PKCE (Proof Key for Code Exchange, RFC 7636) ensures that whoever redeems the code is the app that started the flow, which defeats authorization code interception.

What to **not** use: the **Implicit flow** (tokens in the URL fragment) and the Resource Owner Password flow; both are deprecated for SPAs in current OAuth guidance (OAuth 2.1 and the "OAuth 2.0 for Browser-Based Apps" best current practice).

### Libraries (do not implement the protocol yourself)

| Library | Notes |
|---|---|
| `angular-oauth2-oidc` | Popular, full-featured, code flow + PKCE, silent refresh |
| `angular-auth-oidc-client` | Certified OIDC client, config-driven, standalone support |
| `@auth0/auth0-angular` | Auth0-specific SDK |
| MSAL Angular (`@azure/msal-angular`) | Microsoft Entra ID |
| Keycloak (`keycloak-angular`) | Keycloak adapter |
| Firebase / Supabase Auth SDKs | Vendor services |

A configuration sketch (names differ per library; I wrote this from memory of `angular-auth-oidc-client` and have not run it here):

```ts
provideAuth({
  config: {
    authority: 'https://idp.example.com',
    redirectUrl: window.location.origin + '/callback',
    postLogoutRedirectUri: window.location.origin,
    clientId: 'my-spa',
    scope: 'openid profile email offline_access',
    responseType: 'code',          // code flow with PKCE
    silentRenew: true,
    useRefreshToken: true,
  },
})
```

### Security details

- Validate `state` (CSRF for the redirect) and `nonce` (replay of ID token). Libraries do this.
- Use exact `redirect_uri` matching at the IdP; no wildcards.
- Refresh tokens in browsers: use rotation, short lifetimes, sender-constrained tokens (DPoP) where supported; or use a BFF to keep them off the browser.
- Validate ID token signature, `iss`, `aud`, `exp` (done by libraries; the API must validate the access token itself).
- Log out at the IdP too (end session endpoint), not only locally.

---

## 11. Authorization and Role-Based Guards

Route guards improve **user experience**: they hide pages the user cannot use. They are **not security** (section 18). The API enforces permissions.

### Functional guards (current style)

```ts
import { inject } from '@angular/core';
import { CanActivateFn, CanMatchFn, Router, UrlTree } from '@angular/router';

export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isLoggedIn()
    ? true
    : router.createUrlTree(['/login'], { queryParams: { returnUrl: state.url } });
};

export const roleGuard = (...allowed: string[]): CanActivateFn => () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  const roles = auth.user()?.roles ?? [];
  return allowed.some(r => roles.includes(r)) ? true : router.createUrlTree(['/forbidden']);
};
```

```ts
export const routes: Routes = [
  { path: 'login', component: LoginComponent },
  {
    path: 'admin',
    canMatch: [authGuard, roleGuard('admin')],       // canMatch prevents even loading the lazy chunk
    loadChildren: () => import('./admin/admin.routes').then(m => m.ADMIN_ROUTES),
  },
  { path: 'account', canActivate: [authGuard], component: AccountComponent },
  { path: 'forbidden', component: ForbiddenComponent },
];
```

| Guard | Runs when | Use |
|---|---|---|
| `canActivate` | Before activating a route | Auth check |
| `canActivateChild` | Before activating child routes | Protect a subtree |
| `canMatch` | While matching the route (before lazy loading) | Prevent the lazy chunk from being fetched by non-authorized users, and select among routes with the same path |
| `canDeactivate` | Before leaving | Unsaved changes |
| `resolve` | Before activation | Prefetch data |

(Class-based guards with `implements CanActivate` and `canLoad` are the older forms; `canLoad` is deprecated in favour of `canMatch`.)

Returning a `UrlTree` for a redirect is better than calling `router.navigate()` inside the guard.

### UI-level authorization

```html
@if (auth.hasRole('admin')) {
  <button (click)="deleteAll()">Delete all</button>
}
```

```ts
// a reusable structural-like helper with signals
readonly isAdmin = computed(() => this.auth.user()?.roles.includes('admin') ?? false);
```

Hiding a button is not protection; the server must reject the request with 403.

### Roles vs permissions vs claims

Prefer permission checks (`can('invoice:delete')`) over role checks (`isAdmin`) in code, and map roles to permissions on the server. This keeps the client simple when roles change.

---

## 12. Secure Interceptors

Functional interceptors attach credentials and handle auth errors centrally.

### Attach a bearer token (only to your own API)

```ts
import { HttpInterceptorFn, HttpErrorResponse } from '@angular/common/http';

const API = 'https://api.example.com';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(TokenStore).get();
  // IMPORTANT: only attach to your own API origin; never leak tokens to third parties
  if (token && req.url.startsWith(API)) {
    req = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
  }
  return next(req);
};
```

### Cookie-based auth across origins

```ts
export const credentialsInterceptor: HttpInterceptorFn = (req, next) =>
  next(req.url.startsWith(API) ? req.clone({ withCredentials: true }) : req);
```

`withCredentials: true` makes the browser send cookies on cross-origin XHR/fetch; the server must reply with `Access-Control-Allow-Credentials: true` and a specific (non-wildcard) `Access-Control-Allow-Origin`.

### Handling 401 and token refresh

```ts
export const refreshInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  return next(req).pipe(
    catchError((err: HttpErrorResponse) => {
      if (err.status === 401 && !req.url.includes('/auth/refresh')) {
        return auth.refresh().pipe(                      // must share one in-flight refresh (shareReplay)
          switchMap(() => next(req.clone({ setHeaders: { Authorization: `Bearer ${inject(TokenStore).get()}` } }))),
          catchError(e => { auth.logout(); return throwError(() => e); }),
        );
      }
      return throwError(() => err);
    }),
  );
};
```

Register in order:

```ts
provideHttpClient(withInterceptors([authInterceptor, refreshInterceptor]), withFetch())
```

### Security checklist for interceptors

1. Allowlist the origins that receive credentials.
2. Do not log tokens, bodies containing passwords, or full request headers.
3. Share one refresh request among concurrent 401s to avoid storms and race conditions.
4. Do not retry non-idempotent requests blindly.
5. Do not expose server error details (stack traces) to the user; show generic messages and log centrally.
6. Avoid putting tokens in URLs (they end up in logs, history, `Referer`).

---

## 13. CORS

**CORS (cross-origin resource sharing)** is a browser mechanism that lets a server say which other origins may read its responses. It is enforced **by the browser**, not by the server, and it protects the **user's** browser from other sites reading data, not your API from attackers using curl.

```
Browser at https://app.example.com  -->  https://api.example.com
  preflight: OPTIONS with Origin, Access-Control-Request-Method, -Headers
  server: Access-Control-Allow-Origin: https://app.example.com
          Access-Control-Allow-Methods: GET, POST
          Access-Control-Allow-Headers: Authorization, Content-Type
          Access-Control-Allow-Credentials: true      (only with specific origin)
```

Key points:

- It is a **server** configuration. You cannot fix a CORS error from Angular code.
- `Access-Control-Allow-Origin: *` cannot be combined with credentials.
- Reflecting any `Origin` header with credentials enabled is a vulnerability. Use an allowlist.
- Preflight (`OPTIONS`) is triggered by non-simple methods or custom headers such as `Authorization`.
- Development workaround: the dev server proxy, which makes browser requests same-origin:

```json
// proxy.conf.json
{ "/api": { "target": "http://localhost:3000", "secure": false, "changeOrigin": true } }
```

```bash
ng serve --proxy-config proxy.conf.json
```

(or `"proxyConfig": "proxy.conf.json"` in the `serve` options of `angular.json`).

- Never "solve" CORS by disabling web security in the browser or using public CORS proxies (they see your data).
- Same-origin deployment (serve API and app under one origin via a reverse proxy) removes CORS and eases cookie auth and CSRF.

---

## 14. Clickjacking and Security Headers

**Clickjacking**: an attacker frames your site in an invisible iframe and tricks users into clicking. Defence: forbid framing by other origins.

```
Content-Security-Policy: frame-ancestors 'none';        # or 'self'
X-Frame-Options: DENY                                    # legacy fallback
```

These are **response headers**; a `<meta>` tag cannot set them. Angular cannot set headers on a statically hosted build: set them at the web server, CDN or SSR server.

### A reasonable header set

| Header | Value (example) | Purpose |
|---|---|---|
| `Content-Security-Policy` | see section 7 | XSS mitigation, framing control |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` | Force HTTPS |
| `X-Content-Type-Options` | `nosniff` | Disable MIME sniffing |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Limit referrer leakage |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Disable unneeded features |
| `Cross-Origin-Opener-Policy` | `same-origin` | Isolation |
| `Cross-Origin-Resource-Policy` | `same-origin` | Prevent cross-origin embedding of resources |
| `X-Frame-Options` | `DENY` | Legacy clickjacking |

Nginx snippet:

```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
add_header Content-Security-Policy "default-src 'self'; frame-ancestors 'none'; ..." always;
```

Test your deployed headers with securityheaders.com or Mozilla Observatory.

Other UI-redress defence: `sandbox` attribute on iframes you embed, `rel="noopener noreferrer"` on `target="_blank"` links (modern browsers imply noopener, but be explicit).

---

## 15. Dependencies and Supply-Chain Security

A typical Angular project pulls in **thousands** of transitive npm packages. Any of them can be vulnerable or malicious, and build-time scripts (`postinstall`) run on your machine and CI.

### Audit

```bash
npm audit                     # report known vulnerabilities in the lockfile
npm audit --omit=dev          # production dependencies only
npm audit fix                 # apply semver-compatible fixes
npm audit signatures          # verify registry signatures and provenance
```

Many findings are in dev tooling and not reachable at run time; triage by whether the code ships to users.

### Practices

1. **Commit the lockfile** (`package-lock.json`) and install with `npm ci` in CI (exact, reproducible).
2. Keep Angular and dependencies current (`ng update`); security patches land in minor/patch releases and the Angular team supports the **active and LTS** majors only (older majors do not get security fixes).
3. Use Dependabot or Renovate to automate update PRs; review changelogs.
4. Minimise dependencies; prefer well-maintained packages; check download counts, maintainers and last release.
5. Beware of **typosquatting** (`angullar-material`) and dependency confusion for private package names (use scoped names and registry config).
6. Consider `npm install --ignore-scripts` and enabling scripts only for packages that need them; pnpm blocks lifecycle scripts of dependencies by default in newer versions.
7. Pin or review GitHub Actions by commit SHA; give CI tokens the least privilege.
8. Generate an SBOM (`npm sbom`) and run SCA scanners (Snyk, OSV-Scanner, GitHub code scanning).
9. Use subresource integrity (SRI) for any third-party script/stylesheet loaded from a CDN: `<script src integrity="sha384-..." crossorigin="anonymous">`. Angular's build can add SRI for its own bundles with `"subresourceIntegrity": true` in the build options (the `subresourceIntegrity` boolean exists in the 22.x application builder schema, default `false`).
10. Enable 2FA for npm publishing, and publish with provenance when releasing libraries.

---

## 16. Secrets and Environment Files

**Nothing in an Angular bundle is secret.** Environment files (`environment.ts`, `environment.prod.ts`), `import.meta.env`-style values and any constant compiled into the bundle can be read by anyone via DevTools or by downloading `main-*.js`.

| Safe to put in client config | Never put in the client |
|---|---|
| API base URL | Database passwords |
| Public/publishable keys (Stripe publishable key, Firebase web config, Google Maps key with referrer restrictions) | Private API keys, Stripe secret key, signing keys |
| Feature flags, public OIDC client ID | OAuth client secrets, JWT signing secrets |
| Build version | Admin credentials |

Guidelines:

- Keep secrets on the server (or a BFF) and expose a narrow endpoint that uses them on the user's behalf.
- If a "public" key is needed (maps, analytics), restrict it at the provider (allowed referrers/domains, quotas).
- Do not commit `.env` files or real secrets; `.gitignore` them. A secret that was committed is compromised even if later deleted; rotate it.
- Scan with git-secrets, gitleaks or GitHub secret scanning.
- Source maps in production reveal original code (not secrets, if you followed the above) and make reverse engineering easier; either do not publish them or upload them only to your error-tracking service (`"sourceMap": { "scripts": true, "hidden": true }` generates maps without referencing them in the bundle).
- Runtime configuration (a JSON fetched at startup) lets one build run in many environments but is equally public.

---

## 17. Server-Side Rendering Security

SSR (`@angular/ssr`) adds a Node.js server to your attack surface and brings server-only concerns.

1. **Host header and SSRF**: SSR builds absolute URLs from the incoming `Host`/`X-Forwarded-*` headers. Spoofed headers could poison caches or redirect requests. Angular has an allowlist for hosts: configure `allowedHosts` (verified in 22.x: `projects.<name>.architect.build.options.security.allowedHosts` in `angular.json`, or the `allowedHosts` option of `AngularAppEngine`); requests for unrecognised hosts get a 400 response.
2. **Relative-URL HttpClient calls on the server** resolve against the request origin; do not let user input choose the target of server-side requests (SSRF to internal services such as cloud metadata endpoints).
3. **State transfer**: `TransferState` serializes data into the HTML. Angular escapes it, but do not put secrets or per-user sensitive data in shared/cacheable pages.
4. **Cache poisoning and cross-user leakage**: server singletons (services with `providedIn: 'root'` are per-request in SSR, but module-level variables are shared across requests). Never store user data in module-level globals. Mark personalised responses `Cache-Control: private, no-store`.
5. **Cookies and tokens on the server**: access request cookies through the `REQUEST` token (`@angular/core`) / `REQUEST_CONTEXT` rather than globals, and forward them to your API deliberately. Do not forward all headers.
6. **Browser-only APIs**: guard `localStorage`/`document` access with `isPlatformBrowser` or `afterNextRender`; storing auth tokens in `localStorage` also means the server cannot see them, one more reason to use cookies.
7. **Hydration and XSS**: SSR output goes through the same sanitization, but any string you concatenate into the HTML yourself on the Express layer is yours to escape.
8. **Express hardening**: use `helmet`, rate limiting, body size limits, and keep the Node runtime patched.
9. Error pages must not leak stack traces in production.

---

## 18. Route Protection Pitfalls

> Client-side checks are not security. Everything the browser receives and every check it performs can be modified by the user.

Specifically:

1. **A guard only controls the Angular router.** The user can call your API directly with curl or Postman, or edit the guard in DevTools. Authorization must be enforced by the API on every request.
2. **Lazy loading is not access control.** `canMatch` prevents the chunk from being requested by the router, but the chunk is a static file anyone can fetch if they know its URL. Do not put secrets or privileged logic in client code, even in "admin" chunks.
3. **Hiding UI with `@if` is cosmetic.** The data still has to be protected at the endpoint.
4. **Decoding a JWT to get the role and trusting it** in `roleGuard` is fine for UX, but a forged token would pass the check on the client; the API verifies the signature.
5. **Race on startup**: guards run before the session is restored, so a logged-in user is redirected to login on refresh. Restore the session in `provideAppInitializer` or make the guard async and wait for it.
6. **Open redirect** via `returnUrl` after login (section 5.3).
7. **Guarding the wrong layer**: `canActivate` does not stop `router.navigate` from being attempted; it only blocks activation. `canActivateChild` or `canMatch` should cover every child route; a missing guard on one child is a common gap.
8. **Resolvers/data fetched before guards finish**: ensure guards run first; data loaded for unauthorised users should not be displayed or cached.
9. **Stale permissions**: after logout or role change, clear caches and state (signals, stores, HTTP caches) so the next user does not see previous data.
10. **Sensitive data in route params, query strings, or local storage** leaks through history, logs and `Referer`.

---

## 19. Best-Practice Checklist

**Templates and DOM**

- [ ] Use interpolation and property bindings; avoid `innerHTML` unless necessary.
- [ ] No `bypassSecurityTrust*` without a documented, validated, allowlisted input.
- [ ] No direct `nativeElement.innerHTML`, `document.write`, `eval`, `new Function`.
- [ ] Do not build templates or HTML from user input; no JIT in production.
- [ ] Validate redirects and `postMessage` origins.

**Transport and headers**

- [ ] HTTPS everywhere with HSTS.
- [ ] Strict CSP (nonce-based or hash-based), Trusted Types where possible.
- [ ] `frame-ancestors`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`.
- [ ] CORS allowlist; no wildcard with credentials.

**Authentication and authorization**

- [ ] Prefer HttpOnly, Secure, SameSite cookies (or a BFF); if bearer tokens, keep them in memory and short-lived.
- [ ] OIDC authorization code + PKCE via a vetted library; no implicit flow.
- [ ] CSRF protection for cookie auth (`withXsrfConfiguration`, SameSite, server verification).
- [ ] Guards for UX; real authorization on the API for every endpoint.
- [ ] Tokens attached only to your own origins; refresh requests de-duplicated.

**Supply chain and secrets**

- [ ] Lockfile committed, `npm ci` in CI, `npm audit` in the pipeline, automated update PRs.
- [ ] No secrets in the bundle or the repo; secret scanning.
- [ ] Keep Angular on a supported major (`ng update`).

**SSR**

- [ ] Host allowlist, no per-user data in shared caches, no SSRF through user-controlled URLs.

**Process**

- [ ] Threat-model new features; peer-review any security-sensitive code.
- [ ] Log security events on the server; do not log secrets.

---

## Quick Cheat Sheet

```text
DEFAULTS
  {{ }} escapes; [innerHTML] sanitizes; [href] neutralises javascript:; resource URLs must be trusted
  Contexts: HTML (sanitized), Style (not sanitized since v10), URL (sanitized), Resource URL (blocked), Script (not bindable)

DANGEROUS APIs
  DomSanitizer.bypassSecurityTrust{Html,Style,Script,Url,ResourceUrl}
  ElementRef.nativeElement.innerHTML, Renderer2.setProperty(el,'innerHTML'), document.write, eval, JIT templates

XSRF
  Server sets cookie XSRF-TOKEN; HttpClient sends header X-XSRF-TOKEN on mutating same-origin requests
  withXsrfConfiguration({cookieName, headerName}) / withNoXsrfProtection()
  + SameSite cookies

CSP
  script-src 'self' 'nonce-...'; <app-root ngCspNonce="..."> or CSP_NONCE token
  Trusted Types: require-trusted-types-for 'script'; trusted-types angular angular#bundler

AUTH
  Cookie HttpOnly+Secure+SameSite (or BFF) > in-memory JWT > localStorage JWT
  OIDC: authorization code + PKCE; state + nonce; no implicit flow
  Functional guards: CanActivateFn / CanMatchFn returning boolean | UrlTree
  Interceptor: attach tokens only to own API origin; share one refresh

NOT SECURITY: guards, @if hiding, lazy-loading, env files
SERVER ENFORCES: authN, authZ, validation, rate limiting, CORS, headers
SUPPLY CHAIN: npm ci, npm audit, lockfile, Dependabot/Renovate, SRI, ng update
SSR: allowedHosts, no module-level user state, no SSRF, Cache-Control private
```

---

## Practice Questions

**1. Why does `{{ value }}` not allow XSS even if `value` contains `<script>`?**

<details><summary>Answer</summary>

Interpolation assigns the value as text content, so the browser never parses it as HTML and special characters are shown literally. Angular treats all values as untrusted by default, and only sanitizes (rather than escapes) when HTML is explicitly bound with `[innerHTML]`.
</details>

**2. Name Angular's security contexts and how each is handled.**

<details><summary>Answer</summary>

HTML (`[innerHTML]`): parsed and dangerous parts stripped. URL (`[href]`, image `src`): unsafe schemes are prefixed with `unsafe:`. Resource URL (`iframe src`, `script src`): never sanitized; plain strings throw until explicitly trusted. Script: cannot be bound. Style: sanitization was removed in Angular 10, so treat user-controlled CSS carefully yourself.
</details>

**3. What does `bypassSecurityTrustHtml` do and why is a generic `safe` pipe an anti-pattern?**

<details><summary>Answer</summary>

It wraps a string in a `SafeHtml` object so Angular skips sanitization for it. A generic pipe applies this to any input, so every use with user data becomes an XSS hole. Safer options: sanitize with a vetted library, render structured data with components, or bypass only for values built from a fixed trusted base with strict validation (for example a YouTube-ID pipe that restricts characters and the origin).
</details>

**4. Which common coding patterns bypass Angular's protection entirely?**

<details><summary>Answer</summary>

Writing to the DOM directly: `nativeElement.innerHTML`, `Renderer2.setProperty(el, 'innerHTML', ...)`, `insertAdjacentHTML`, `document.write`; using `eval` or `new Function`; compiling templates built from user input (JIT); unvalidated redirects such as `location.href = param`; and third-party libraries that write HTML without sanitizing.
</details>

**5. How does Angular's XSRF protection work and what are its limits?**

<details><summary>Answer</summary>

The server sets a readable `XSRF-TOKEN` cookie; `HttpClient` copies it into the `X-XSRF-TOKEN` header on mutating (non-GET/HEAD) requests, and the server checks that they match. It only applies to relative or same-origin URLs, does nothing without server-side verification, and is relevant only for cookie-based authentication. Combine it with `SameSite` cookies. Names are configurable with `withXsrfConfiguration`, and it can be disabled with `withNoXsrfProtection()`.
</details>

**6. How do you make Angular work with a strict CSP?**

<details><summary>Answer</summary>

Avoid `unsafe-inline` and `unsafe-eval` (AOT does not need eval). Send a per-response random nonce in the CSP header and expose it to Angular with `<app-root ngCspNonce="...">` or the `CSP_NONCE` token so runtime-created style and script tags carry it. Alternatively use hash-based policies (the experimental `security.autoCsp` build option for static hosting; verify its status) or disable critical CSS inlining. Start with report-only mode and test a production build.
</details>

**7. Compare storing tokens in localStorage, in memory, and in HttpOnly cookies.**

<details><summary>Answer</summary>

localStorage is readable by any script, so XSS or a compromised dependency steals the token. In-memory storage is not persisted and is harder to exfiltrate later, but is lost on refresh and still readable by running script. HttpOnly, Secure, SameSite cookies cannot be read by JavaScript, but are sent automatically, so CSRF defences are needed. A backend-for-frontend that keeps tokens server-side is the strongest option for SPAs.
</details>

**8. Which OAuth2/OIDC flow should an Angular SPA use and why?**

<details><summary>Answer</summary>

Authorization Code with PKCE. The SPA is a public client with no secret; PKCE binds the authorization code to a per-request verifier so an intercepted code is useless. State and nonce protect the redirect and ID token. The implicit flow and password grant are deprecated for browser apps. Use a maintained library such as angular-auth-oidc-client or angular-oauth2-oidc rather than implementing it manually.
</details>

**9. Why are route guards not a security mechanism, and what is `canMatch` useful for?**

<details><summary>Answer</summary>

Guards run in the user's browser and can be altered or bypassed; the API can be called directly, so authorization must be enforced server-side on every request. `canMatch` prevents the router from matching (and downloading the lazy chunk for) a route when the check fails, and lets you select between routes with the same path, but the chunk is still a public static file, so it is a UX and efficiency feature, not access control.
</details>

**10. List the security concerns specific to SSR and the secret-handling rule for environment files.**

<details><summary>Answer</summary>

SSR concerns: validate allowed hosts (spoofed Host/X-Forwarded headers), avoid SSRF via user-controlled server-side request targets, do not store per-user data in module-level globals shared between requests, mark personalised responses non-cacheable, read cookies from the request token and forward only what is needed, and keep secrets and sensitive data out of `TransferState`. For environment files: anything in the bundle is public, so only non-secret configuration (API URLs, publishable keys restricted at the provider) belongs there; secrets stay on the server or BFF.
</details>
