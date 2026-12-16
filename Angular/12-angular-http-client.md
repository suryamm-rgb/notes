# Angular HTTP Client

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What HttpClient Is](#1-what-httpclient-is)
2. [Setup with provideHttpClient](#2-setup-with-providehttpclient)
3. [Making Requests: get, post, put, patch, delete](#3-making-requests-get-post-put-patch-delete)
4. [Typed Responses](#4-typed-responses)
5. [HttpParams and HttpHeaders](#5-httpparams-and-httpheaders)
6. [observe and responseType](#6-observe-and-responsetype)
7. [Error Handling and HttpErrorResponse](#7-error-handling-and-httperrorresponse)
8. [Retry, Timeout and Cancellation](#8-retry-timeout-and-cancellation)
9. [Interceptors](#9-interceptors)
10. [Auth Token Interceptor and Refresh Tokens](#10-auth-token-interceptor-and-refresh-tokens)
11. [Global Error Handling and Loading Indicators](#11-global-error-handling-and-loading-indicators)
12. [Caching](#12-caching)
13. [Progress Events and Uploads](#13-progress-events-and-uploads)
14. [JSONP and XSRF](#14-jsonp-and-xsrf)
15. [The Services Layer Pattern](#15-the-services-layer-pattern)
16. [httpResource and resource](#16-httpresource-and-resource)
17. [Transfer Cache for SSR](#17-transfer-cache-for-ssr)
18. [Testing with HttpTestingController](#18-testing-with-httptestingcontroller)
19. [Dev Proxy and CORS Explained](#19-dev-proxy-and-cors-explained)
20. [Common Mistakes](#20-common-mistakes)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. What HttpClient Is

`HttpClient` is Angular's service for talking to HTTP backends. Compared with raw `fetch`, it adds:

- **Typed** responses (generics).
- **RxJS observables**: cancellation by unsubscribing, composition with operators (`retry`, `switchMap`, `catchError`).
- **Interceptors** for cross-cutting concerns (auth headers, logging, errors).
- Automatic JSON serialization and parsing.
- XSRF protection support, progress events, and a test backend.
- Built-in integration with SSR (transfer cache) and zone/stability tracking.

Important property: an `HttpClient` call returns a **cold observable**. **Nothing is sent until you subscribe** (or use the `async` pipe, `toSignal`, `firstValueFrom`, or `httpResource`). Each subscription sends a separate request.

```ts
this.http.get('/api/users');                  // does nothing
this.http.get('/api/users').subscribe(...);   // sends a request
```

---

## 2. Setup with provideHttpClient

```ts
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { authInterceptor } from './auth.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withInterceptors([authInterceptor]),
    ),
  ],
};
```

`provideHttpClient(...features)` features: `withInterceptors([...])`, `withInterceptorsFromDi()` (legacy class interceptors), `withXsrfConfiguration()`, `withNoXsrfProtection()`, `withJsonpSupport()`, `withRequestsMadeViaParent()`, `withXhr()` and `withFetch()`.

Backend: Angular historically used `XMLHttpRequest` under the hood. `withFetch()` switched it to the `fetch` API and was recommended for SSR. In the Angular 22.3.3 type definitions, `withFetch()` is marked `@deprecated` with the note that it "is not required anymore" because `FetchBackend` is the default backend, and `withXhr()` exists to opt back into XHR. In older versions (up to roughly v20/v21) you add `withFetch()` explicitly; the default flipped at some version before 22.3 (I did not pin down which). Caveat of fetch: **no upload progress events** (use `withXhr()` for upload progress).

Legacy NgModule setup: `HttpClientModule` in `imports` (deprecated since v18 in favour of `provideHttpClient()`).

Inject it with `inject()`:

```ts
import { HttpClient } from '@angular/common/http';
private http = inject(HttpClient);
```

Forgetting `provideHttpClient()` gives `NullInjectorError: No provider for HttpClient!` (the class has no `providedIn`, so the provider is required).

---

## 3. Making Requests: get, post, put, patch, delete

```ts
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

export interface Todo { id: number; title: string; done: boolean; }

@Injectable({ providedIn: 'root' })
export class TodoApi {
  private http = inject(HttpClient);
  private base = '/api/todos';

  list(): Observable<Todo[]> {
    return this.http.get<Todo[]>(this.base);
  }

  get(id: number): Observable<Todo> {
    return this.http.get<Todo>(`${this.base}/${id}`);
  }

  create(todo: Omit<Todo, 'id'>): Observable<Todo> {
    return this.http.post<Todo>(this.base, todo);          // body serialized as JSON
  }

  replace(todo: Todo): Observable<Todo> {
    return this.http.put<Todo>(`${this.base}/${todo.id}`, todo);       // full update
  }

  update(id: number, changes: Partial<Todo>): Observable<Todo> {
    return this.http.patch<Todo>(`${this.base}/${id}`, changes);       // partial update
  }

  remove(id: number): Observable<void> {
    return this.http.delete<void>(`${this.base}/${id}`);
  }
}
```

Using the result in a component:

```ts
export class TodoListComponent {
  private api = inject(TodoApi);
  todos = toSignal(this.api.list(), { initialValue: [] });
}
```

```html
@for (t of todos(); track t.id) { <li>{{ t.title }}</li> }
```

Most methods share this shape: `http.method<T>(url, [body], options?)`. Body is ignored for `get` and `delete` (no body parameter). `http.request(method, url, options)` is the generic form, and `http.head`, `http.options` also exist.

Body handling: plain objects and arrays are JSON-stringified with `Content-Type: application/json`; `FormData` is sent as multipart (the browser sets the boundary); `URLSearchParams` as `application/x-www-form-urlencoded`; `Blob`/`ArrayBuffer` as binary; strings as `text/plain`.

---

## 4. Typed Responses

The generic `get<T>` is a **compile-time assertion only**. Angular does not validate that the JSON matches `T`. If the server changes shape, you get runtime errors later, not a typed failure at the HTTP call.

```ts
this.http.get<User>('/api/me');   // compile-time: User. runtime: whatever the server sent.
```

Validating at runtime (recommended for untrusted or evolving APIs) with a schema library:

```ts
import { z } from 'zod';
const UserSchema = z.object({ id: z.number(), name: z.string() });

getMe() {
  return this.http.get('/api/me').pipe(map((raw) => UserSchema.parse(raw)));
}
```

(Zod is a third-party library, shown as an example of the pattern.)

Mapping DTOs to domain models in the service keeps components independent of the wire format:

```ts
interface UserDto { id: number; first_name: string; last_name: string; }
interface User { id: number; fullName: string; }

getUser(id: number): Observable<User> {
  return this.http.get<UserDto>(`/api/users/${id}`).pipe(
    map((d) => ({ id: d.id, fullName: `${d.first_name} ${d.last_name}` })),
  );
}
```

---

## 5. HttpParams and HttpHeaders

Both are **immutable**: every `set`/`append`/`delete` returns a **new** instance. Ignoring the return value is the classic bug.

```ts
import { HttpHeaders, HttpParams } from '@angular/common/http';

// WRONG: params is unchanged
let params = new HttpParams();
params.set('q', 'angular');

// RIGHT
params = params.set('q', 'angular').set('page', 2).append('tag', 'a').append('tag', 'b');
// ?q=angular&page=2&tag=a&tag=b
```

Shortcuts: pass a plain object, which is simpler for most cases.

```ts
this.http.get<Page<Product>>('/api/products', {
  params: { q: 'angular', page: 2, tags: ['a', 'b'], active: true },
  headers: { 'X-Request-Id': crypto.randomUUID(), Accept: 'application/json' },
});
```

(Values can be `string | number | boolean` or arrays of those. `undefined` values are not allowed in the typed object; filter them out first.)

Building params conditionally:

```ts
let params = new HttpParams();
if (filter.q) params = params.set('q', filter.q);
if (filter.page != null) params = params.set('page', filter.page);
```

`HttpParams` encoding: the default encoder follows its own rules, which leaves characters like `+` unencoded (they are interpreted as spaces on many servers). For values that may contain `+`, `&`, `=`, `?`, pre-encode with `encodeURIComponent` or use a custom `HttpParameterCodec`. This is a known gotcha with emails like `a+b@x.com`.

Headers:

```ts
const headers = new HttpHeaders({ Authorization: `Bearer ${token}` }).set('X-App', 'web');
headers.get('Content-Type');        // case-insensitive
headers.getAll('Set-Cookie');
headers.keys();
headers.has('ETag');
```

**Do not set `Content-Type` manually** for `FormData`; the browser needs to add the multipart boundary.

Also supported per request: `withCredentials: true` (send cookies on cross-origin calls), `context` (`HttpContext`, section 9), `reportProgress`, `transferCache`, and in v22 types the request options also include `timeout`, `keepalive`, `cache`, `credentials`, `priority`, `mode`, `redirect`, `referrer`, `referrerPolicy`, `integrity` (these fetch-style options only apply to the fetch backend; verified in the type definitions, not tested at runtime).

---

## 6. observe and responseType

### observe: what you get back

| `observe` | Emits | Use |
|---|---|---|
| `'body'` (default) | The parsed body only | Normal |
| `'response'` | `HttpResponse<T>`: body, status, statusText, headers, url | Read headers (pagination `Link`, `ETag`, `Location`) or status |
| `'events'` | A stream of `HttpEvent`s (sent, progress, headers, response) | Upload/download progress |

```ts
this.http.get<Todo[]>('/api/todos', { observe: 'response' }).subscribe((res) => {
  const total = Number(res.headers.get('X-Total-Count'));
  const items = res.body ?? [];
  console.log(res.status, total, items.length);
});
```

Note: a cross-origin response only exposes **safelisted headers** unless the server sends `Access-Control-Expose-Headers`. Missing custom headers in `res.headers` is usually that.

### responseType: how the body is parsed

| `responseType` | Result type | Use |
|---|---|---|
| `'json'` (default) | parsed object | APIs |
| `'text'` | `string` | HTML, plain text, CSV |
| `'blob'` | `Blob` | File downloads, images |
| `'arraybuffer'` | `ArrayBuffer` | Binary data |

```ts
// Download a file
this.http.get('/api/report.pdf', { responseType: 'blob' }).subscribe((blob) => {
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = 'report.pdf'; a.click();
  URL.revokeObjectURL(url);
});

// Plain text response (a string, not JSON)
this.http.post('/api/echo', 'hello', { responseType: 'text' });
```

Gotcha: an endpoint that returns plain text but is called with the default `json` type fails with `HttpErrorResponse` status 200 and "Http failure during parsing". That error is a **parse** failure on a successful response; fix with `responseType: 'text'`. The same happens with an empty body on 200 for some JSON expectations (a 204 No Content is handled fine as `null`).

TypeScript overloads depend on literal option values; if the options object is built separately, declare it `as const` so `responseType: 'blob'` is not widened to `string`.

---

## 7. Error Handling and HttpErrorResponse

A failed request emits an `HttpErrorResponse` on the observable's error channel. It covers HTTP statuses outside 2xx, network failures and parse failures.

```ts
import { HttpErrorResponse } from '@angular/common/http';

this.http.get<User>('/api/me').pipe(
  catchError((err: HttpErrorResponse) => {
    if (err.status === 0) {
      // network error, CORS block, offline, aborted, or timed-out request
      return throwError(() => new Error('Cannot reach the server.'));
    }
    if (err.status === 401) { /* session expired */ }
    if (err.status === 404) return of(null);
    return throwError(() => new Error(err.error?.message ?? `Server error ${err.status}`));
  }),
);
```

Key properties:

| Property | Meaning |
|---|---|
| `status` | HTTP status code; `0` means no HTTP response (network failure, CORS, abort) |
| `statusText` | Status text |
| `error` | The response body (parsed), or an `ProgressEvent`/`ErrorEvent` for client-side/network failures |
| `message` | Angular-generated message |
| `url` | Request URL |
| `headers` | Response headers |
| `ok` | `false` |
| `name` | `'HttpErrorResponse'` |

Handling strategies:

1. **Per call** with `catchError` returning a fallback value (`of([])`) or rethrowing a friendlier error.
2. **In the service**: translate to domain errors so components never see HTTP details.
3. **Globally** in an interceptor (section 11) for cross-cutting concerns such as 401 redirects and toast messages.
4. **In `subscribe({ error })`** for the component's reaction.

Do not swallow errors silently with `catchError(() => of(null))` unless it is intentional. A typical production pattern is: interceptor handles auth and logging; service maps to domain errors; component shows state.

Mapping server validation errors (422) into a form is shown in `10-angular-reactive-forms.md`.

Errors from `httpResource` appear on the resource's `error()` signal (section 16).

---

## 8. Retry, Timeout and Cancellation

### retry

```ts
import { retry, timer } from 'rxjs';

this.http.get<Data>('/api/data').pipe(
  retry({
    count: 3,
    delay: (error: HttpErrorResponse, attempt) => {
      // retry only transient errors, with exponential backoff
      if (error.status !== 0 && error.status < 500) throw error;      // do not retry 4xx
      return timer(2 ** attempt * 300);                               // 600, 1200, 2400 ms
    },
  }),
);
```

Retry only **idempotent** requests (GET, PUT, DELETE). Retrying a POST can create duplicates. Never retry 4xx errors (except maybe 408/429 with a `Retry-After` delay).

### timeout

Two ways:

```ts
// 1. RxJS operator: errors with TimeoutError and cancels the request (unsubscribes)
this.http.get('/api/slow').pipe(timeout(5000));

// 2. The request option (present in the v22 types, `timeout?: number` in ms)
this.http.get('/api/slow', { timeout: 5000 });
```

I verified that `timeout` exists in the v22 request options type; I did not verify the exact error type it produces. The RxJS `timeout` operator works in all versions.

### Cancellation

Unsubscribing cancels the underlying request (`XHR.abort()` or the `AbortController` with fetch). The classic use is **`switchMap`**:

```ts
// type-ahead: each new term cancels the in-flight request for the previous term
results$ = this.term$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap((q) => (q.length < 2 ? of([]) : this.http.get<Item[]>('/api/search', { params: { q } }))),
);
```

| Operator | Behaviour on new source value | Use |
|---|---|---|
| `switchMap` | Cancel previous, start new | Search, load-by-id |
| `exhaustMap` | Ignore new while one is running | Submit buttons (stop double-submit) |
| `concatMap` | Queue them in order | Sequential saves |
| `mergeMap` | Run all concurrently | Independent parallel calls |

Automatic cancellation: `takeUntilDestroyed()` ends a subscription when the component is destroyed, which cancels any in-flight request.

```ts
this.http.get('/api/feed').pipe(takeUntilDestroyed(this.destroyRef)).subscribe(...);
```

`toSignal` unsubscribes automatically when the owning injection context is destroyed. The `async` pipe also unsubscribes on destroy.

---

## 9. Interceptors

An interceptor sits between your code and the backend. It can modify the outgoing request (headers, URL), modify or inspect the response, handle errors, retry, cache or short-circuit.

```
component -> http.get() -> [interceptor A] -> [interceptor B] -> backend
component <- response   <- [interceptor A] <- [interceptor B] <- backend
```

### Functional interceptors (current)

A function `(req, next) => Observable<HttpEvent>`, running in an injection context so you can use `inject()`.

```ts
import { HttpInterceptorFn } from '@angular/common/http';

export const loggingInterceptor: HttpInterceptorFn = (req, next) => {
  const started = performance.now();
  return next(req).pipe(
    tap({
      next: (event) => { if (event instanceof HttpResponse) console.log(req.method, req.url, event.status, performance.now() - started); },
      error: (e) => console.warn(req.method, req.url, 'failed', e.status),
    }),
  );
};
```

Register:

```ts
provideHttpClient(withInterceptors([loggingInterceptor, authInterceptor, errorInterceptor]));
```

### Requests are immutable: clone to modify

```ts
export const apiUrlInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.url.startsWith('/api/')) {
    req = req.clone({ url: environment.apiBase + req.url });
  }
  return next(req);
};
```

### Order

Interceptors run **in array order on the way out** and **in reverse order on the way back**.

```ts
withInterceptors([A, B, C])
// request:  A -> B -> C -> backend
// response: backend -> C -> B -> A
```

Put things that need the final request (logging, retry) wherever makes sense: typically `[urlInterceptor, authInterceptor, loggingInterceptor, errorInterceptor]`. Note an interceptor registered by `withInterceptorsFromDi()` runs in the position of that feature relative to the functional ones (the feature order in `provideHttpClient` determines the order, and DI interceptors and functional ones are not freely interleaved), so mixing both styles requires care.

### Per-request configuration with HttpContext

```ts
import { HttpContext, HttpContextToken } from '@angular/common/http';

export const SKIP_AUTH = new HttpContextToken<boolean>(() => false);

// in the interceptor
if (req.context.get(SKIP_AUTH)) return next(req);

// at the call site
this.http.get('/public/config', { context: new HttpContext().set(SKIP_AUTH, true) });
```

This is the clean way to opt a single request out of an interceptor (login calls, third-party URLs).

### Class-based (legacy) interceptors

```ts
@Injectable()
export class LegacyAuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    return next.handle(req.clone({ setHeaders: { 'X-A': '1' } }));
  }
}

provideHttpClient(withInterceptorsFromDi());
providers: [{ provide: HTTP_INTERCEPTORS, useClass: LegacyAuthInterceptor, multi: true }];
```

Without `withInterceptorsFromDi()`, class interceptors registered via `HTTP_INTERCEPTORS` are silently ignored. In NgModule apps using `HttpClientModule`, they just work. You can adapt a class to a function with `inject(LegacyAuthInterceptor).intercept(...)` but easier is to rewrite it.

### Beware

- Interceptors apply to **every** `HttpClient` request, including third-party URLs. Never attach your bearer token to a URL not owned by you; check the origin.
- Requests made with raw `fetch` bypass interceptors.
- `HttpBackend` injected directly bypasses interceptors (used to make a refresh-token call that must not be intercepted, or you can use the `HttpContext` flag).

---

## 10. Auth Token Interceptor and Refresh Tokens

### Attaching a token

```ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { AuthService } from './auth.service';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const token = auth.accessToken();                       // a signal or plain getter

  const isApi = req.url.startsWith('/api/') && !req.context.get(SKIP_AUTH);
  if (!token || !isApi) return next(req);

  return next(req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }));
};
```

If you use cookies for sessions (the safer default against XSS token theft), send them with `withCredentials: true` per request, or set it in an interceptor:

```ts
req = req.clone({ withCredentials: true });
```

### Refreshing an expired access token

Requirements: on a 401, call the refresh endpoint **once** even if several requests fail at the same time, then replay the failed requests with the new token. If refresh fails, log out.

```ts
import { HttpErrorResponse, HttpInterceptorFn, HttpRequest } from '@angular/common/http';
import { inject } from '@angular/core';
import { BehaviorSubject, catchError, filter, switchMap, take, throwError } from 'rxjs';

let refreshing = false;
const refreshed$ = new BehaviorSubject<string | null>(null);

const withToken = (req: HttpRequest<unknown>, token: string) =>
  req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });

export const refreshInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);

  return next(req).pipe(
    catchError((err: HttpErrorResponse) => {
      const refreshable = err.status === 401 && !req.url.includes('/auth/');
      if (!refreshable) return throwError(() => err);

      if (!refreshing) {
        refreshing = true;
        refreshed$.next(null);
        return auth.refresh().pipe(                       // returns Observable<string> (new access token)
          switchMap((token) => {
            refreshing = false;
            refreshed$.next(token);
            return next(withToken(req, token));           // replay the original request
          }),
          catchError((e) => {
            refreshing = false;
            auth.logout();                                // refresh failed: end session
            return throwError(() => e);
          }),
        );
      }

      // another request is already refreshing: wait for the new token, then replay
      return refreshed$.pipe(
        filter((t): t is string => t !== null),
        take(1),
        switchMap((token) => next(withToken(req, token))),
      );
    }),
  );
};
```

Rules and pitfalls:

- The refresh call must not itself be refreshed (exclude `/auth/` URLs, or use a context flag), otherwise infinite loop.
- Module-level `let refreshing` is shared state; in tests and SSR (where one process serves many requests) module-level state is dangerous. Put it in a service (`inject(AuthService)`) for SSR safety.
- Proactive alternative: decode the JWT `exp` and refresh shortly **before** it expires; fewer 401 round trips.
- Store tokens thoughtfully: `localStorage` is readable by any XSS; HttpOnly secure cookies are not readable by JavaScript. Prefer cookie-based sessions or refresh tokens in HttpOnly cookies when the architecture allows.
- Authorization in the UI (hiding buttons, route guards) is convenience; the server must enforce.

---

## 11. Global Error Handling and Loading Indicators

### Error interceptor

```ts
export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const toast = inject(ToastService);
  const router = inject(Router);

  return next(req).pipe(
    catchError((err: HttpErrorResponse) => {
      switch (true) {
        case err.status === 0:
          toast.error('Network problem. Check your connection.');
          break;
        case err.status === 403:
          router.navigate(['/forbidden']);
          break;
        case err.status >= 500:
          toast.error('Server error. Please try again later.');
          break;
      }
      return throwError(() => err);       // always rethrow so callers can still react
    }),
  );
};
```

Design advice: let the interceptor handle only what is truly global; leave 400/404/422 to the caller, which knows the context (a 404 might be "empty state" on one screen and an error on another). Allow opt-out through an `HttpContext` token (`SKIP_ERROR_TOAST`).

For errors outside HTTP, provide a custom `ErrorHandler` or use `provideBrowserGlobalErrorListeners()`; for failures inside templates/effects the global `ErrorHandler` is the fallback.

### Global loading indicator with a counter

```ts
@Injectable({ providedIn: 'root' })
export class LoadingService {
  private count = signal(0);
  readonly loading = computed(() => this.count() > 0);
  start() { this.count.update((c) => c + 1); }
  stop() { this.count.update((c) => Math.max(0, c - 1)); }
}

export const SKIP_LOADING = new HttpContextToken<boolean>(() => false);

export const loadingInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.context.get(SKIP_LOADING)) return next(req);
  const loading = inject(LoadingService);
  loading.start();
  return next(req).pipe(finalize(() => loading.stop()));     // runs on success, error AND cancellation
};
```

```html
@if (loadingService.loading()) { <div class="top-bar" role="progressbar" aria-label="Loading"></div> }
```

`finalize` is the right operator because it also fires when the request is cancelled by `switchMap`, which keeps the counter accurate. A counter, not a boolean, handles overlapping requests. Debounce the visible spinner slightly (show after 150 ms) to avoid flicker on fast calls.

Per-component loading state is usually better done with `httpResource` (`isLoading()`), a `loading` signal in a store, or `toSignal` with a manual state.

---

## 12. Caching

`HttpClient` itself does **not** cache (the browser's HTTP cache applies for GET if server headers allow). Options:

### 1. Browser HTTP cache

Server sends `Cache-Control`, `ETag`. The browser handles revalidation transparently. With the fetch backend you can pass `cache: 'no-store'` style options per request (v22 types).

### 2. `shareReplay` in a service (simple, in-memory)

```ts
@Injectable({ providedIn: 'root' })
export class CountriesApi {
  private http = inject(HttpClient);

  readonly countries$ = this.http.get<Country[]>('/api/countries').pipe(
    shareReplay({ bufferSize: 1, refCount: false }),    // one request, cached forever
  );
}
```

Caveats: it never expires or refreshes; with `refCount: false` the source keeps going; on error it caches the error unless you handle it (use `retry` before it, or reset the cached observable on failure).

### 3. Caching interceptor with a map

```ts
const cache = new Map<string, { at: number; res: HttpResponse<unknown> }>();
const TTL = 60_000;

export const cacheInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.method !== 'GET' || !req.url.startsWith('/api/static/')) return next(req);

  const hit = cache.get(req.urlWithParams);
  if (hit && Date.now() - hit.at < TTL) return of(hit.res.clone());

  return next(req).pipe(
    tap((event) => {
      if (event instanceof HttpResponse) cache.set(req.urlWithParams, { at: Date.now(), res: event });
    }),
  );
};
```

Use `req.urlWithParams` as the key so query strings differentiate entries. Invalidate on mutations (clear matching keys after POST/PUT/DELETE). Do not cache authenticated or per-user responses in a shared module-level `Map` if the same JS runtime serves several users (SSR).

### 4. Signal store or resource

Keep data in a signal store/`resource` keyed by parameters; refetch with `reload()`. Libraries such as TanStack Query for Angular provide full cache and invalidation semantics if you need them (third-party).

---

## 13. Progress Events and Uploads

Use `reportProgress: true` and `observe: 'events'` to get upload and download progress.

```ts
import { HttpEvent, HttpEventType, HttpRequest } from '@angular/common/http';

upload(file: File) {
  const fd = new FormData();
  fd.append('file', file, file.name);

  return this.http.post('/api/upload', fd, { reportProgress: true, observe: 'events' }).pipe(
    map((event: HttpEvent<unknown>) => {
      switch (event.type) {
        case HttpEventType.UploadProgress:
          return { state: 'uploading', percent: event.total ? Math.round((100 * event.loaded) / event.total) : 0 };
        case HttpEventType.Response:
          return { state: 'done', percent: 100, body: event.body };
        default:
          return { state: 'pending', percent: 0 };
      }
    }),
  );
}
```

`HttpEventType`: `Sent`, `UploadProgress`, `ResponseHeader`, `DownloadProgress`, `Response`, `User`.

Download progress works the same with `responseType: 'blob'` (`DownloadProgress` events; `total` is available only if the server sends `Content-Length`).

Important: **the fetch backend does not report upload progress** (the API note in the type definitions states that the Fetch API doesn't support upload progress reporting). If upload progress is required, configure `provideHttpClient(withXhr())` (or, in older versions where fetch is opt-in, do not call `withFetch()`).

Cancel an upload by unsubscribing from the observable (for example with a "Cancel" button calling `subscription.unsubscribe()`). Large files: send as `Blob` or `File` directly with `Content-Type` set to the file's type for a raw upload; use multipart for forms with metadata. Server-side limits (max body size) must be configured on the server.

---

## 14. JSONP and XSRF

### JSONP

JSONP loads data by injecting a `<script>` tag and passing a callback name; it was a pre-CORS workaround and only supports GET. Avoid it unless a legacy third-party API forces it. It executes remote code in your page, so only use trusted APIs.

```ts
provideHttpClient(withJsonpSupport());

this.http.jsonp<Result>('https://api.example.com/data', 'callback').subscribe(...);
```

The second argument is the name of the query parameter the server expects for the callback (often `callback`). Without `withJsonpSupport()` (or `HttpClientJsonpModule` in legacy code), calling `jsonp` throws.

### XSRF (CSRF) protection

Angular's built-in support implements the **cookie-to-header** pattern: the server sets a cookie (default name `XSRF-TOKEN`) readable by JavaScript; Angular reads it and copies its value into the `X-XSRF-TOKEN` header on **mutating** requests (anything except GET/HEAD) to **same-origin, relative** URLs. The server verifies they match.

```ts
provideHttpClient(
  withXsrfConfiguration({ cookieName: 'MY-CSRF', headerName: 'X-MY-CSRF' }),
);
// or disable
provideHttpClient(withNoXsrfProtection());
```

Notes:

- It works only if the server sets the cookie and validates the header.
- Angular does not add the header to absolute cross-origin URLs (`https://api.other.com/...`), so a separate API domain needs its own CSRF strategy (CORS with credentials plus a token you attach yourself).
- Apps that use a bearer token in the `Authorization` header (not cookies) are not CSRF-vulnerable in the same way, because the browser does not attach that header automatically.
- XSRF is separate from XSS; Angular's template sanitisation addresses XSS.

---

## 15. The Services Layer Pattern

Components should not build URLs or know HTTP. Put HTTP in injectable services (data layer), put state in stores or signals, and keep components presentational.

```
Component  ->  Facade/Store (state, signals)  ->  API service (HttpClient)  ->  Backend
```

```ts
// api layer
@Injectable({ providedIn: 'root' })
export class ProductApi {
  private http = inject(HttpClient);
  private base = inject(API_BASE);                       // InjectionToken<string>

  list(query: ProductQuery) {
    return this.http.get<Page<Product>>(`${this.base}/products`, { params: { ...query } });
  }
  create(p: NewProduct) { return this.http.post<Product>(`${this.base}/products`, p); }
}

// state layer with signals
@Injectable({ providedIn: 'root' })
export class ProductStore {
  private api = inject(ProductApi);

  private _items = signal<Product[]>([]);
  private _loading = signal(false);
  private _error = signal<string | null>(null);

  readonly items = this._items.asReadonly();
  readonly loading = this._loading.asReadonly();
  readonly error = this._error.asReadonly();
  readonly count = computed(() => this._items().length);

  load(query: ProductQuery) {
    this._loading.set(true);
    this._error.set(null);
    this.api.list(query).pipe(finalize(() => this._loading.set(false))).subscribe({
      next: (page) => this._items.set(page.items),
      error: () => this._error.set('Could not load products.'),
    });
  }

  async add(p: NewProduct) {
    const created = await firstValueFrom(this.api.create(p));
    this._items.update((list) => [created, ...list]);
  }
}
```

```ts
export const API_BASE = new InjectionToken<string>('API_BASE', { providedIn: 'root', factory: () => '/api' });
```

Guidelines:

- One service per resource/backend area; return observables (or promises) of **domain** types.
- Convert `HttpErrorResponse` into domain errors there.
- Keep base URLs in an `InjectionToken` or environment config, not hard-coded across files.
- Expose signals from the store; mutate only through methods.
- `firstValueFrom` converts a single-response observable to a Promise for `async/await` code (it throws if the observable completes without emitting).
- For GET data that depends on signals (route param, filters), `httpResource` (next section) replaces much of this boilerplate.

---

## 16. httpResource and resource

`resource` is Angular's signal-based async data primitive, and `httpResource` is the HTTP flavour built on `HttpClient` (so interceptors, testing and `HttpClient` features still apply). Status: introduced as experimental in Angular 19.2/20; in the Angular 22.3.3 type definitions the `httpResource` function appears alongside APIs tagged `@publicApi 22.0`, but I did not confirm the exact stability tag for `httpResource` itself or for `resource`. Check the release notes for your version before relying on it in production.

A resource **re-requests automatically when the signals read in its request function change** and cancels the previous request.

```ts
import { Component, computed, input, signal } from '@angular/core';
import { httpResource } from '@angular/common/http';

@Component({
  selector: 'app-user',
  template: `
    @if (user.isLoading()) { <p>Loading...</p> }
    @else if (user.error()) { <p role="alert">Failed. <button (click)="user.reload()">Retry</button></p> }
    @else if (user.hasValue()) { <h1>{{ user.value().name }}</h1> }
  `,
})
export class UserComponent {
  id = input.required<string>();

  user = httpResource<User>(() => `/api/users/${this.id()}`);   // re-runs when id() changes
}
```

Variations:

```ts
// full request object (method, params, headers, body)
results = httpResource<Item[]>(() => ({
  url: '/api/items',
  params: { q: this.query(), page: this.page() },
  headers: { 'X-Mode': 'fast' },
}));

// skip the request: return undefined (resource goes idle)
profile = httpResource<Profile>(() => (this.userId() ? `/api/profile/${this.userId()}` : undefined));

// other parse modes
readme   = httpResource.text(() => '/README.md');
logo     = httpResource.blob(() => '/logo.png');
buffer   = httpResource.arrayBuffer(() => '/data.bin');

// default value so value() is never undefined
list = httpResource<Todo[]>(() => '/api/todos', { defaultValue: [] });
```

Resource state (signals): `value()`, `status()` (`'idle' | 'loading' | 'reloading' | 'resolved' | 'error' | 'local'`), `isLoading()`, `error()`, `hasValue()`, `headers()`, `statusCode()`, `progress()`; methods `reload()`, `set()`, `update()`, `destroy()`. The value signal is writable for local overrides (optimistic UI).

Use `httpResource` for **reads** (GET) that depend on signals. For writes (POST/PUT/DELETE), use `HttpClient` directly, then `reload()` the resource or `set()` a local value. The generic `resource({ params, loader })` function (note: older docs call the option `request`, newer docs `params`) wraps any async loader (a `fetch`, a Promise, an SDK call) in the same signal API, and provides an `abortSignal` to the loader:

```ts
import { resource } from '@angular/core';

user = resource({
  params: () => ({ id: this.id() }),
  loader: ({ params, abortSignal }) =>
    fetch(`/api/users/${params.id}`, { signal: abortSignal }).then((r) => r.json() as Promise<User>),
});
```

Because I could not run these examples against a live app, the exact option names (`params` versus `request`, the `ResourceParamsContext` argument seen in the v22 types for `httpResource` URL functions) should be double-checked in your installed version.

Interceptors apply to `httpResource` requests, and the SSR transfer cache covers them too.

---

## 17. Transfer Cache for SSR

With server-side rendering the server fetches data to render HTML, and then the browser (after hydration) would fetch the same data again. The **HTTP transfer cache** stores server `HttpClient` responses in the HTML (`ngState` script) so the client reuses them for the first render instead of re-requesting.

```ts
import { provideClientHydration, withHttpTransferCacheOptions } from '@angular/platform-browser';

providers: [
  provideHttpClient(withFetch()),            // on older versions; the fetch backend is the default in 22
  provideClientHydration(
    withHttpTransferCacheOptions({
      includePostRequests: false,            // default: only GET and HEAD
      includeRequestsWithAuthHeaders: false, // default: skip requests with Authorization/Proxy-Authorization
      filter: (req) => !req.url.includes('/api/realtime'),
      includeHeaders: [],                    // response headers to include (none by default)
    }),
  ),
]
```

Details:

- Enabled automatically when you use `provideClientHydration()` and an HTTP client. Applies to **GET and HEAD** by default.
- Requests are matched by method, URL with params and body/params hash. A client request that matches a stored one is answered from the cache **once**, and the cache is cleared after the app stabilises (when the app becomes stable).
- Disable per request: `this.http.get(url, { transferCache: false })`; or enable with options: `{ transferCache: { includeHeaders: ['ETag'] } }` (the `transferCache` request option verified in the v22 types).
- Requests with auth headers are excluded by default, to avoid leaking private data into HTML.
- `HTTP_TRANSFER_CACHE_ORIGIN_MAP` maps internal server origins (the URL the server uses, such as `http://internal-api:8080`) to public origins (what the browser uses), so keys match when the server calls an internal URL but the browser calls the public one. It is exported from `@angular/common/http`.
- Do not put sensitive per-user data in cached responses rendered into public HTML pages.

---

## 18. Testing with HttpTestingController

The testing backend replaces the real network. You flush fake responses by hand.

```ts
import { TestBed } from '@angular/core/testing';
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';

describe('TodoApi', () => {
  let api: TodoApi;
  let http: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [provideHttpClient(), provideHttpClientTesting()],
    });
    api = TestBed.inject(TodoApi);
    http = TestBed.inject(HttpTestingController);
  });

  afterEach(() => http.verify());                       // fails if any unexpected/unflushed request remains

  it('lists todos', () => {
    let result: Todo[] | undefined;
    api.list().subscribe((r) => (result = r));

    const req = http.expectOne('/api/todos');
    expect(req.request.method).toBe('GET');
    req.flush([{ id: 1, title: 'a', done: false }]);

    expect(result?.length).toBe(1);
  });

  it('sends the body on create', () => {
    api.create({ title: 'x', done: false }).subscribe();
    const req = http.expectOne({ method: 'POST', url: '/api/todos' });
    expect(req.request.body).toEqual({ title: 'x', done: false });
    req.flush({ id: 2, title: 'x', done: false });
  });

  it('handles errors', () => {
    let status = 0;
    api.get(9).subscribe({ error: (e: HttpErrorResponse) => (status = e.status) });
    http.expectOne('/api/todos/9').flush('Not found', { status: 404, statusText: 'Not Found' });
    expect(status).toBe(404);
  });

  it('handles network failure', () => {
    let error: HttpErrorResponse | undefined;
    api.list().subscribe({ error: (e) => (error = e) });
    http.expectOne('/api/todos').error(new ProgressEvent('error'));
    expect(error?.status).toBe(0);
  });
});
```

Rules and tips:

- Order of providers: `provideHttpClient()` **before** `provideHttpClientTesting()`. Both are needed in standalone testing. (`HttpClientTestingModule` is deprecated.)
- `expectOne(urlOrPredicate | RequestMatch)`, `match(...)` for multiple, `expectNone(...)`, `verify()`.
- `flush(body, { status, statusText, headers })` for success or HTTP errors; `.error(ProgressEvent)` for network errors; `.event(...)` to simulate progress events.
- Interceptors are also exercised if you register them in `provideHttpClient(withInterceptors([...]))`, so test them via a real service call and inspect `req.request.headers`.
- Call `fixture.detectChanges()` / `await fixture.whenStable()` when testing components with the async pipe or resources.
- For `httpResource` in a test, the same controller sees its request; flush it and then flush effects: `TestBed.tick()` in recent versions (check your version) or `await fixture.whenStable()`.

---

## 19. Dev Proxy and CORS Explained

### The CORS problem

Browsers block a page at origin A (scheme+host+port) from reading responses from origin B unless B opts in with **CORS** headers. Origin = scheme + host + port, so `http://localhost:4200` calling `http://localhost:3000` is cross-origin.

```
Browser (localhost:4200)  --GET /users-->  API (localhost:3000)
                                          <-- no Access-Control-Allow-Origin
Browser: blocks JS from reading the response  ("CORS error"; Angular sees status 0)
```

Key facts:

- CORS is enforced **by the browser**, configured **on the server**. Angular cannot fix it from client code.
- "Simple" requests (GET/POST with basic headers) are sent directly and the response is checked. Others (custom headers like `Authorization`, JSON `Content-Type`, PUT/DELETE) trigger a **preflight** `OPTIONS` request first; the server must answer with `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`.
- Cookies on cross-origin requests need `withCredentials: true` on the client and `Access-Control-Allow-Credentials: true` plus a **specific** origin (not `*`) on the server.
- To read custom response headers: `Access-Control-Expose-Headers`.
- A failed CORS request appears in Angular as `HttpErrorResponse` with `status: 0`.

Server-side fix (Express example):

```ts
import cors from 'cors';
app.use(cors({ origin: 'https://app.example.com', credentials: true }));
```

### The dev proxy (avoid CORS in development)

The Angular dev server can forward `/api` requests to your backend, so the browser only talks to `localhost:4200` (same origin; no CORS).

```json
// proxy.conf.json (project root)
{
  "/api": {
    "target": "http://localhost:3000",
    "secure": false,
    "changeOrigin": true,
    "pathRewrite": { "^/api": "" },
    "logLevel": "debug"
  }
}
```

```json
// angular.json (serve options)
"serve": {
  "options": { "proxyConfig": "proxy.conf.json" }
}
```

Or run `ng serve --proxy-config proxy.conf.json`. Then code calls `this.http.get('/api/users')` (relative URL) and the dev server forwards it to `http://localhost:3000/users` because of `pathRewrite`. Restart `ng serve` after changing the proxy file. `proxy.conf.js` / `.mjs` allows dynamic config. Use `"secure": false` only for self-signed HTTPS targets. The proxy exists **only in development**; in production the same path must be handled by a reverse proxy (nginx, a CDN rule) or the API must send CORS headers. That is why using relative `/api/...` URLs everywhere and a reverse proxy in production is a clean setup (also friendly to XSRF cookies, which require same-origin).

---

## 20. Common Mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Not subscribing | No request is sent | `subscribe`, `async` pipe, `toSignal`, `firstValueFrom` |
| Subscribing twice to the same observable | Two requests | `shareReplay`, or subscribe once |
| Ignoring `HttpParams.set()` return value | Params missing | Reassign, or use object literal |
| Mutating the request in an interceptor | Error / ignored | `req.clone({...})` |
| `provideHttpClient()` missing | `NullInjectorError: No provider for HttpClient` | Add to app config |
| Class interceptors not running | Silently ignored | Add `withInterceptorsFromDi()` |
| Bearer token sent to third-party URLs | Token leak | Check URL prefix/origin in the interceptor |
| `get<User>` trusted as runtime validation | Runtime type errors | Validate with a schema |
| Retrying POST | Duplicate resources | Retry only idempotent requests |
| Nested subscribes | Leaks, ordering bugs | `switchMap`/`concatMap`/`forkJoin` |
| `forkJoin` with an observable that never completes | Never emits | Only completing sources (HTTP completes) |
| Setting `Content-Type` for `FormData` | Broken boundary, server cannot parse | Let the browser set it |
| Parsing error on 200 | `responseType` mismatch | `responseType: 'text'` or fix the server |
| `status: 0` treated as server error | Misleading message | It is network/CORS/abort |
| Mutating cached response bodies | Shared state corruption | Clone or treat as immutable |
| Putting secrets in client code | Exposed | Keep secrets on the server (BFF/proxy) |
| Module-level interceptor state under SSR | Cross-request leakage | Use injected services per request |
| Reading `res.headers.get('x-custom')` cross-origin and getting `null` | Header not exposed | `Access-Control-Expose-Headers` on the server |

---

## Quick Cheat Sheet

```ts
// setup
provideHttpClient(withInterceptors([authInterceptor, errorInterceptor]))
// add withXhr() if upload progress is needed (fetch is default in v22; withFetch() was needed earlier)

// requests
http.get<T>(url, { params, headers, observe: 'response', responseType: 'json', withCredentials })
http.post<T>(url, body) / put / patch / delete<T>(url)

// errors
catchError((e: HttpErrorResponse) => e.status === 0 ? ... : throwError(() => e))
retry({ count: 3, delay: (e, n) => timer(2 ** n * 300) })

// interceptor
export const i: HttpInterceptorFn = (req, next) => next(req.clone({ setHeaders: { 'X-A': '1' } }));

// cancel & dedupe
switchMap (latest wins) | exhaustMap (ignore while busy) | takeUntilDestroyed()

// signals
toSignal(http.get<T>(url), { initialValue })
httpResource<T>(() => `/api/x/${id()}`)   // reactive GET

// testing
provideHttpClient(), provideHttpClientTesting();
http.expectOne(url).flush(data); http.verify();
```

| Need | Use |
|---|---|
| Read response headers | `observe: 'response'` |
| Download file | `responseType: 'blob'` |
| Upload progress | `reportProgress: true, observe: 'events'` (XHR backend) |
| Opt out of interceptor | `HttpContext` token |
| Same-origin dev proxy | `proxy.conf.json` + `proxyConfig` |
| Cross-origin cookies | `withCredentials: true` + server CORS credentials |
| SSR double fetch | `provideClientHydration()` transfer cache |

---

## Practice Questions

**1. Why does `this.http.get('/api/users');` alone not send a request?**

<details><summary>Answer</summary>

`HttpClient` methods return cold observables; the request is made only when something subscribes (`subscribe`, the `async` pipe, `toSignal`, `firstValueFrom`, or an `httpResource`). Each subscription triggers a separate request.

</details>

**2. What is wrong with this code and how do you fix it? `const p = new HttpParams(); p.set('q', 'x'); this.http.get(url, { params: p });`**

<details><summary>Answer</summary>

`HttpParams` is immutable: `set` returns a new instance, so `p` stays empty. Reassign (`p = p.set('q', 'x')`) or pass a plain object: `params: { q: 'x' }`.

</details>

**3. Explain the order in which `withInterceptors([A, B, C])` run.**

<details><summary>Answer</summary>

Requests pass A, then B, then C, then the backend. Responses travel back in reverse: C, B, A. Each interceptor calls `next(req)` to continue; they must `clone` requests rather than mutate them.

</details>

**4. How do you prevent an interceptor from adding the auth header to one specific request?**

<details><summary>Answer</summary>

Define an `HttpContextToken<boolean>` (for example `SKIP_AUTH`), check `req.context.get(SKIP_AUTH)` in the interceptor, and pass `{ context: new HttpContext().set(SKIP_AUTH, true) }` at the call site. Also restrict the header to your own API origin or prefix.

</details>

**5. Design a refresh-token flow that avoids multiple refresh calls when several requests get 401 at once.**

<details><summary>Answer</summary>

On a 401, if no refresh is running, set a `refreshing` flag, call the refresh endpoint (excluded from the interceptor), publish the new token on a `BehaviorSubject`, and replay the failed request. Other 401s while `refreshing` wait for the subject to emit a non-null token (`filter`, `take(1)`) and then replay. If refresh fails, clear state and log out. State should live in an injected service rather than module scope to be SSR-safe.

</details>

**6. What does `status: 0` on an `HttpErrorResponse` mean?**

<details><summary>Answer</summary>

No HTTP response was received: network failure, offline, DNS error, a CORS block, a request aborted by the browser or a timeout. It is not a server error code, so show a connectivity message rather than a server-error message.

</details>

**7. When should you use `switchMap`, `exhaustMap`, `concatMap` for HTTP calls?**

<details><summary>Answer</summary>

`switchMap` for searches and loads where only the latest matters (it cancels the previous request); `exhaustMap` for submit actions where new triggers are ignored while one is running; `concatMap` when requests must run sequentially in order (queued saves). `mergeMap` runs them concurrently.

</details>

**8. Why does upload progress sometimes not report, and how do you fix it?**

<details><summary>Answer</summary>

The `fetch` API cannot report upload progress, so with the fetch backend `HttpEventType.UploadProgress` events do not arrive. Use the XHR backend through `provideHttpClient(withXhr())` (in versions where fetch is opt-in, simply do not use `withFetch()`), together with `reportProgress: true` and `observe: 'events'`.

</details>

**9. What problem does the SSR HTTP transfer cache solve, and what is excluded by default?**

<details><summary>Answer</summary>

It avoids the browser repeating requests the server already made during rendering: server responses are serialized into the page and reused on the client for the initial render. By default only GET and HEAD are cached, requests carrying `Authorization`/`Proxy-Authorization` headers are excluded, and the cache is cleared after the app becomes stable. Per-request control is available through the `transferCache` option, and `withHttpTransferCacheOptions` configures it globally.

</details>

**10. How do you avoid CORS errors in development, and does that fix production?**

<details><summary>Answer</summary>

Configure the Angular dev server proxy (`proxy.conf.json` referenced by `proxyConfig` in `angular.json`), forward `/api` to the backend and call relative URLs, so the browser sees one origin. It does not affect production: there you need a reverse proxy serving both under one origin, or the API must send proper CORS headers (`Access-Control-Allow-Origin`, preflight handling, credentials rules). CORS is enforced by browsers and configured on the server.

</details>
