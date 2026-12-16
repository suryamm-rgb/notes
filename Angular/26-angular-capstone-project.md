# Angular Capstone Project: TaskHub

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What We Are Building](#1-what-we-are-building)
2. [Project Setup](#2-project-setup)
3. [The Mock Backend](#3-the-mock-backend)
4. [Folder Structure](#4-folder-structure)
5. [App Config, Routes and Bootstrap](#5-app-config-routes-and-bootstrap)
6. [Auth Models and the Signal-Based AuthService](#6-auth-models-and-the-signal-based-authservice)
7. [HTTP Interceptors and Guards](#7-http-interceptors-and-guards)
8. [Reactive Forms: Login and Register](#8-reactive-forms-login-and-register)
9. [Task API and the Signals Store](#9-task-api-and-the-signals-store)
10. [The Task List Page with @for and @defer](#10-the-task-list-page-with-for-and-defer)
11. [Presentational Components and the CRUD Dialog](#11-presentational-components-and-the-crud-dialog)
12. [App Shell and Global Styles](#12-app-shell-and-global-styles)
13. [Error Handling](#13-error-handling)
14. [Testing the Key Pieces](#14-testing-the-key-pieces)
15. [Build and Deploy](#15-build-and-deploy)
16. [Verification Status and Next Steps](#16-verification-status-and-next-steps)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. What We Are Building

**TaskHub** is a small task manager with authentication. Each user registers or signs in, then creates, edits, completes, filters and deletes their own tasks.

Features and the Angular concepts they exercise:

| Feature | Concepts |
|---|---|
| Register and sign in | Reactive forms, validators, custom group validator, `HttpClient` |
| Session handling | Signals (`signal`, `computed`), `localStorage`, `provideAppInitializer` |
| Auth header + error handling | Functional HTTP interceptors |
| Route protection | Functional guards (`CanActivateFn`), `UrlTree` redirects |
| Lazy loading | `loadComponent`, `loadChildren`, route-level `providers` |
| Task list | `@for` with `track`, `@empty`, `@if`, signals store, optimistic updates |
| Create / edit task | `MatDialog`, reactive form in a dialog |
| Statistics widget | `@defer (on idle)` |
| UI | Angular Material |
| Quality | Vitest tests with `TestBed`, `HttpTestingController`, bundle build |

Architecture:

```
                     +--------------------- browser ----------------------+
                     |  App (shell: toolbar, router-outlet)                |
                     |   |                                                 |
                     |   +-- /login /register   (guestGuard, lazy)         |
                     |   +-- /tasks             (authGuard, lazy)          |
                     |         TasksPage (smart) -> TaskStore (signals)    |
                     |           |-> TaskCard (dumb)  TaskStats (@defer)   |
                     |           |-> TaskDialog (reactive form, MatDialog) |
                     |                                                     |
                     |  HttpClient -> authInterceptor -> errorInterceptor  |
                     +------------------------|----------------------------+
                                              | /api/*  (dev proxy)
                                    +---------v----------+
                                    | mock-api/server.mjs |  Express, in memory
                                    +---------------------+
```

The backend is a **tiny Express server kept in memory** (about 90 lines). It is deliberately simple so you can read it in full. It is not secure (plain-text passwords, tokens held in memory), so never reuse it outside learning.

---

## 2. Project Setup

Prerequisites: a current Node.js LTS (v22 was used here) and npm.

```bash
npx @angular/cli@latest new taskhub --style=css --routing --ssr=false --ai-config=none
cd taskhub
npm install @angular/material @angular/cdk
npm install --save-dev express
```

Notes about the generated project (Angular 22 defaults, as observed when scaffolding these notes):

- Standalone everything, `app.ts` with class `App` (no `Component` suffix).
- **Zoneless** change detection (no `zone.js` in `package.json`).
- Unit tests run with **Vitest** through `ng test` (`@angular/build:unit-test`).
- TypeScript 6.x.

If you use an older Angular version (before 21), the project will still work with minor differences: classes named `AppComponent`, `zone.js` present, and `ng test` running Karma/Jasmine. The code in this chapter avoids zone-specific features.

### Material theme

Add the prebuilt theme to the `styles` array of the `build` target in `angular.json`:

```json
"styles": [
  "@angular/material/prebuilt-themes/azure-blue.css",
  "src/styles.css"
]
```

(`ng add @angular/material` does this and more, but is interactive. Installing the packages and adding the theme manually is the same result for this app.)

### Dev proxy

The Angular dev server forwards `/api` to the mock backend, so the browser sees one origin and no CORS configuration is needed. Create `proxy.conf.json` at the project root:

```json
{
  "/api": {
    "target": "http://localhost:3000",
    "secure": false
  }
}
```

### npm scripts

In `package.json` `scripts`:

```json
"start": "ng serve --proxy-config proxy.conf.json",
"api": "node mock-api/server.mjs"
```

### Stricter template checking

In `tsconfig.json` under `angularCompilerOptions` add `"strictTemplates": true` so template mistakes fail the build.

Run the two processes in two terminals: `npm run api` and `npm start`, then open `http://localhost:4200`.

---

## 3. The Mock Backend

Create `mock-api/server.mjs`. It keeps users, sessions and tasks in memory, validates input, scopes tasks to the authenticated user, and adds 250 ms of latency so loading states are visible.

```js
// mock-api/server.mjs
import express from 'express';
import { randomUUID } from 'node:crypto';

const app = express();
app.use(express.json());
app.use((_req, _res, next) => setTimeout(next, 250)); // simulate latency

// ---- in-memory data (reset on every restart) ----
const users = [{ id: 1, name: 'Demo User', email: 'demo@example.com', password: 'demo1234' }];
const sessions = new Map(); // token -> userId
const tasks = [
  { id: 1, userId: 1, title: 'Read the signals chapter', notes: '', done: true, priority: 'medium', createdAt: new Date().toISOString() },
  { id: 2, userId: 1, title: 'Build the capstone app', notes: 'Start with auth', done: false, priority: 'high', createdAt: new Date().toISOString() },
];
let nextUserId = 2;
let nextTaskId = 3;

const publicUser = ({ id, name, email }) => ({ id, name, email });
const publicTask = ({ userId, ...task }) => task;
const PRIORITIES = ['low', 'medium', 'high'];

function requireAuth(req, res, next) {
  const header = req.get('Authorization') ?? '';
  const token = header.startsWith('Bearer ') ? header.slice(7) : '';
  const userId = sessions.get(token);
  if (!userId) return res.status(401).json({ message: 'Not authenticated' });
  req.userId = userId;
  next();
}

function newSession(user) {
  const token = randomUUID();
  sessions.set(token, user.id);
  return { token, user: publicUser(user) };
}

// ---- auth ----
app.post('/api/auth/register', (req, res) => {
  const { name, email, password } = req.body ?? {};
  if (!name || !email || !password) {
    return res.status(400).json({ message: 'name, email and password are required' });
  }
  if (users.some(u => u.email === email)) {
    return res.status(409).json({ message: 'That email is already registered' });
  }
  const user = { id: nextUserId++, name, email, password };
  users.push(user);
  res.status(201).json(newSession(user));
});

app.post('/api/auth/login', (req, res) => {
  const { email, password } = req.body ?? {};
  const user = users.find(u => u.email === email && u.password === password);
  if (!user) return res.status(401).json({ message: 'Wrong email or password' });
  res.json(newSession(user));
});

app.get('/api/auth/me', requireAuth, (req, res) => {
  res.json(publicUser(users.find(u => u.id === req.userId)));
});

// ---- tasks (all scoped to the signed-in user) ----
app.get('/api/tasks', requireAuth, (req, res) => {
  res.json(tasks.filter(t => t.userId === req.userId).map(publicTask).reverse());
});

app.post('/api/tasks', requireAuth, (req, res) => {
  const { title, notes = '', priority = 'medium' } = req.body ?? {};
  if (!title || title.trim().length < 3) return res.status(400).json({ message: 'Title needs at least 3 characters' });
  if (!PRIORITIES.includes(priority)) return res.status(400).json({ message: 'Invalid priority' });
  const task = { id: nextTaskId++, userId: req.userId, title: title.trim(), notes, done: false, priority, createdAt: new Date().toISOString() };
  tasks.push(task);
  res.status(201).json(publicTask(task));
});

app.patch('/api/tasks/:id', requireAuth, (req, res) => {
  const task = tasks.find(t => t.id === Number(req.params.id) && t.userId === req.userId);
  if (!task) return res.status(404).json({ message: 'Task not found' });
  for (const key of ['title', 'notes', 'priority', 'done']) {
    if (key in req.body) task[key] = req.body[key];
  }
  res.json(publicTask(task));
});

app.delete('/api/tasks/:id', requireAuth, (req, res) => {
  const index = tasks.findIndex(t => t.id === Number(req.params.id) && t.userId === req.userId);
  if (index === -1) return res.status(404).json({ message: 'Task not found' });
  tasks.splice(index, 1);
  res.status(204).end();
});

const port = process.env.PORT ?? 3000;
app.listen(port, () => console.log(`Mock API on http://localhost:${port}`));
```

Contract summary:

| Method and path | Auth | Body | Success |
|---|---|---|---|
| `POST /api/auth/register` | no | `{ name, email, password }` | 201 `{ token, user }` |
| `POST /api/auth/login` | no | `{ email, password }` | 200 `{ token, user }`, 401 on failure |
| `GET /api/auth/me` | Bearer | - | 200 `user` |
| `GET /api/tasks` | Bearer | - | 200 `Task[]` (newest first) |
| `POST /api/tasks` | Bearer | `{ title, notes?, priority? }` | 201 `Task` |
| `PATCH /api/tasks/:id` | Bearer | any of `title, notes, priority, done` | 200 `Task` |
| `DELETE /api/tasks/:id` | Bearer | - | 204 |

A seeded account exists for convenience: `demo@example.com` with password `demo1234` (a fake credential that exists only in this mock).

Alternative: `json-server` can serve CRUD from a JSON file, but it has no built-in token auth, so a custom Express file is clearer for this exercise.

---

## 4. Folder Structure

Feature-based layout (see `25-angular-architecture-and-best-practices.md`):

```
taskhub/
  mock-api/server.mjs
  proxy.conf.json
  src/
    main.ts  index.html  styles.css
    app/
      app.ts  app.config.ts  app.routes.ts  app.spec.ts  not-found.ts
      core/
        http-errors.ts
        auth/
          auth.models.ts  auth.service.ts  auth.service.spec.ts
          auth.interceptor.ts  error.interceptor.ts  auth.guard.ts  auth.guard.spec.ts
      features/
        auth/
          login-page.ts  login-page.spec.ts  register-page.ts
        tasks/
          tasks.routes.ts
          task.models.ts  task.api.ts  task.store.ts  task.store.spec.ts
          tasks-page.ts  task-card.ts  task-stats.ts  task-dialog.ts
```

`core/` holds app-wide infrastructure used once (auth, interceptors). `features/` holds one folder per business area and is loaded lazily by the router.

---

## 5. App Config, Routes and Bootstrap

`main.ts` is the generated standalone bootstrap and stays unchanged:

```ts
// src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig).catch(err => console.error(err));
```

The application config wires routing, HTTP with interceptors and the session restore:

```ts
// src/app/app.config.ts
import { ApplicationConfig, inject, provideAppInitializer, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';
import { AuthService } from './core/auth/auth.service';
import { authInterceptor } from './core/auth/auth.interceptor';
import { errorInterceptor } from './core/auth/error.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor, errorInterceptor])),
    // Before the first render: if a token is stored, load the user (or clear a stale token).
    provideAppInitializer(() => inject(AuthService).restore()),
  ],
};
```

Interceptor order: `authInterceptor` runs first on the way out (adds the header), `errorInterceptor` sees the response errors first on the way back in... precisely, in `withInterceptors([a, b])`, `a` wraps `b`, so requests pass `a` then `b`, and responses pass `b` then `a`.

Routes: public pages are protected by `guestGuard` (signed-in users are bounced to the app), the task area by `authGuard`. Everything is lazy loaded.

```ts
// src/app/app.routes.ts
import { Routes } from '@angular/router';
import { authGuard, guestGuard } from './core/auth/auth.guard';

export const routes: Routes = [
  { path: '', pathMatch: 'full', redirectTo: 'tasks' },
  {
    path: 'login',
    title: 'Sign in - TaskHub',
    canActivate: [guestGuard],
    loadComponent: () => import('./features/auth/login-page').then(m => m.LoginPage),
  },
  {
    path: 'register',
    title: 'Create account - TaskHub',
    canActivate: [guestGuard],
    loadComponent: () => import('./features/auth/register-page').then(m => m.RegisterPage),
  },
  {
    path: 'tasks',
    title: 'My tasks - TaskHub',
    canActivate: [authGuard],
    loadChildren: () => import('./features/tasks/tasks.routes').then(m => m.TASK_ROUTES),
  },
  { path: '**', loadComponent: () => import('./not-found').then(m => m.NotFound) },
];
```

```ts
// src/app/features/tasks/tasks.routes.ts
import { Routes } from '@angular/router';
import { TaskStore } from './task.store';
import { TasksPage } from './tasks-page';

export const TASK_ROUTES: Routes = [
  {
    path: '',
    component: TasksPage,
    providers: [TaskStore],   // route-scoped: created when the route activates, discarded with its injector
  },
];
```

Note on `providers: [TaskStore]` at route level: the store lives as long as the route's environment injector, so leaving and re-entering `/tasks` within the same session keeps the same instance (route injectors are created once per route config), which is why `load()` is called again when the page is created.

```ts
// src/app/not-found.ts
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-not-found',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [RouterLink],
  template: `
    <h1>Page not found</h1>
    <p><a routerLink="/">Back to your tasks</a></p>
  `,
})
export class NotFound {}
```

---

## 6. Auth Models and the Signal-Based AuthService

```ts
// src/app/core/auth/auth.models.ts
export interface User {
  id: number;
  name: string;
  email: string;
}

export interface Credentials {
  email: string;
  password: string;
}

export interface RegisterRequest extends Credentials {
  name: string;
}

export interface AuthResponse {
  token: string;
  user: User;
}
```

The `AuthService` is the single source of truth for "who is signed in". State lives in private writable signals and is exposed as read-only signals and a `computed`.

```ts
// src/app/core/auth/auth.service.ts
import { HttpClient } from '@angular/common/http';
import { Injectable, computed, inject, signal } from '@angular/core';
import { Router } from '@angular/router';
import { Observable, firstValueFrom, map, tap } from 'rxjs';
import { AuthResponse, Credentials, RegisterRequest, User } from './auth.models';

const TOKEN_KEY = 'taskhub.token';

@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly http = inject(HttpClient);
  private readonly router = inject(Router);

  private readonly _token = signal<string | null>(localStorage.getItem(TOKEN_KEY));
  private readonly _user = signal<User | null>(null);

  readonly token = this._token.asReadonly();
  readonly user = this._user.asReadonly();
  readonly isLoggedIn = computed(() => this._token() !== null);

  login(credentials: Credentials): Observable<User> {
    return this.http.post<AuthResponse>('/api/auth/login', credentials).pipe(
      tap(res => this.startSession(res)),
      map(res => res.user),
    );
  }

  register(request: RegisterRequest): Observable<User> {
    return this.http.post<AuthResponse>('/api/auth/register', request).pipe(
      tap(res => this.startSession(res)),
      map(res => res.user),
    );
  }

  logout(redirect = true): void {
    this._token.set(null);
    this._user.set(null);
    localStorage.removeItem(TOKEN_KEY);
    if (redirect) {
      void this.router.navigateByUrl('/login');
    }
  }

  /** Called once at startup (provideAppInitializer). Never rejects. */
  async restore(): Promise<void> {
    if (!this._token()) return;
    try {
      this._user.set(await firstValueFrom(this.http.get<User>('/api/auth/me')));
    } catch {
      this.logout(false);
    }
  }

  private startSession({ token, user }: AuthResponse): void {
    localStorage.setItem(TOKEN_KEY, token);
    this._token.set(token);
    this._user.set(user);
  }
}
```

Design notes:

- Signals hold synchronous state; HTTP calls remain Observables (cancellation, composition). They are bridged by `tap` or `firstValueFrom`.
- `isLoggedIn` is derived from the token, so guards work immediately on page reload, before `/me` returns. `user` fills in afterwards.
- Storing a token in `localStorage` is simple but readable by any script on the page (XSS). Production apps prefer an **HttpOnly, Secure, SameSite cookie** set by the server, which removes the token handling from JavaScript entirely (see `21-angular-security.md`).
- `localStorage` is used directly here because the app is client-only. With SSR you would wrap it behind a platform-safe service.

---

## 7. HTTP Interceptors and Guards

### Auth interceptor

Adds the bearer token to calls to **our** API only (never leak the token to third parties):

```ts
// src/app/core/auth/auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { AuthService } from './auth.service';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).token();
  if (!token || !req.url.startsWith('/api/')) {
    return next(req);
  }
  return next(req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }));
};
```

### Error interceptor

Handles cross-cutting HTTP failures once, then rethrows so call sites can still react:

```ts
// src/app/core/auth/error.interceptor.ts
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { MatSnackBar } from '@angular/material/snack-bar';
import { catchError, throwError } from 'rxjs';
import { AuthService } from './auth.service';

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const snackBar = inject(MatSnackBar);

  return next(req).pipe(
    catchError((error: unknown) => {
      if (error instanceof HttpErrorResponse) {
        if (error.status === 401 && auth.isLoggedIn()) {
          // token expired or revoked while signed in (a wrong password at login has no token yet)
          auth.logout();
          snackBar.open('Your session expired. Please sign in again.', 'OK', { duration: 4000 });
        } else if (error.status === 0 || error.status >= 500) {
          snackBar.open('The server is unreachable or failed. Try again.', 'OK', { duration: 4000 });
        }
      }
      return throwError(() => error);
    }),
  );
};
```

Note that `inject()` runs inside the interceptor function's injection context (synchronously at call time), which is why the dependencies are grabbed at the top, not inside `catchError`'s callback.

### Guards

```ts
// src/app/core/auth/auth.guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from './auth.service';

/** Only signed-in users. Others go to /login and come back afterwards. */
export const authGuard: CanActivateFn = (_route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isLoggedIn()
    ? true
    : router.createUrlTree(['/login'], { queryParams: { next: state.url } });
};

/** Only anonymous users: signed-in users are sent to the app. */
export const guestGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  return auth.isLoggedIn() ? inject(Router).createUrlTree(['/tasks']) : true;
};
```

Returning a `UrlTree` (instead of calling `router.navigate` and returning `false`) is the recommended way: the router cancels the current navigation and starts the redirect atomically.

Client-side guards are a UX feature only. The server must enforce authorization on every API call (our mock does, via `requireAuth` and the `userId` filter).

---

## 8. Reactive Forms: Login and Register

### Login page

`NonNullableFormBuilder` makes control types `string` instead of `string | null`, and `getRawValue()` returns the typed object.

```ts
// src/app/features/auth/login-page.ts
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import { NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { MatButtonModule } from '@angular/material/button';
import { MatCardModule } from '@angular/material/card';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatInputModule } from '@angular/material/input';
import { ActivatedRoute, Router, RouterLink } from '@angular/router';
import { messageOf } from '../../core/http-errors';
import { AuthService } from '../../core/auth/auth.service';

@Component({
  selector: 'app-login-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [ReactiveFormsModule, RouterLink, MatCardModule, MatFormFieldModule, MatInputModule, MatButtonModule],
  template: `
    <mat-card class="auth-card">
      <mat-card-header>
        <mat-card-title>Sign in</mat-card-title>
      </mat-card-header>
      <mat-card-content>
        <form [formGroup]="form" (ngSubmit)="submit()" class="auth-form">
          <mat-form-field appearance="outline">
            <mat-label>Email</mat-label>
            <input matInput type="email" formControlName="email" autocomplete="username" />
            @if (form.controls.email.hasError('required')) {
              <mat-error>Email is required</mat-error>
            } @else if (form.controls.email.hasError('email')) {
              <mat-error>Enter a valid email</mat-error>
            }
          </mat-form-field>

          <mat-form-field appearance="outline">
            <mat-label>Password</mat-label>
            <input matInput type="password" formControlName="password" autocomplete="current-password" />
            @if (form.controls.password.hasError('required')) {
              <mat-error>Password is required</mat-error>
            } @else if (form.controls.password.hasError('minlength')) {
              <mat-error>At least 6 characters</mat-error>
            }
          </mat-form-field>

          @if (error()) {
            <p class="form-error" role="alert">{{ error() }}</p>
          }

          <button mat-flat-button type="submit" [disabled]="form.invalid || loading()">
            {{ loading() ? 'Signing in...' : 'Sign in' }}
          </button>
        </form>
      </mat-card-content>
      <mat-card-actions>
        <a mat-button routerLink="/register">Create an account</a>
      </mat-card-actions>
    </mat-card>
  `,
})
export class LoginPage {
  private readonly auth = inject(AuthService);
  private readonly router = inject(Router);
  private readonly route = inject(ActivatedRoute);

  protected readonly loading = signal(false);
  protected readonly error = signal<string | null>(null);

  protected readonly form = inject(NonNullableFormBuilder).group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(6)]],
  });

  submit(): void {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }
    this.loading.set(true);
    this.error.set(null);

    this.auth.login(this.form.getRawValue()).subscribe({
      next: () => void this.router.navigateByUrl(this.nextUrl()),
      error: err => {
        this.error.set(messageOf(err, 'Could not sign in'));
        this.loading.set(false);
      },
    });
  }

  /** Only allow in-app absolute paths to avoid redirecting somewhere unexpected. */
  private nextUrl(): string {
    const next = this.route.snapshot.queryParamMap.get('next');
    return next && next.startsWith('/') && !next.startsWith('//') ? next : '/tasks';
  }
}
```

The `subscribe` here is safe without cleanup: an `HttpClient` observable completes after one response.

### Register page with a group validator

```ts
// src/app/features/auth/register-page.ts
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import { AbstractControl, NonNullableFormBuilder, ReactiveFormsModule, ValidationErrors, Validators } from '@angular/forms';
import { MatButtonModule } from '@angular/material/button';
import { MatCardModule } from '@angular/material/card';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatInputModule } from '@angular/material/input';
import { Router, RouterLink } from '@angular/router';
import { AuthService } from '../../core/auth/auth.service';
import { messageOf } from '../../core/http-errors';

/** Cross-field validator: password and confirmation must match. */
function passwordsMatch(group: AbstractControl): ValidationErrors | null {
  return group.get('password')?.value === group.get('confirm')?.value ? null : { mismatch: true };
}

@Component({
  selector: 'app-register-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [ReactiveFormsModule, RouterLink, MatCardModule, MatFormFieldModule, MatInputModule, MatButtonModule],
  template: `
    <mat-card class="auth-card">
      <mat-card-header>
        <mat-card-title>Create your account</mat-card-title>
      </mat-card-header>
      <mat-card-content>
        <form [formGroup]="form" (ngSubmit)="submit()" class="auth-form">
          <mat-form-field appearance="outline">
            <mat-label>Name</mat-label>
            <input matInput formControlName="name" autocomplete="name" />
            @if (form.controls.name.hasError('required')) {
              <mat-error>Name is required</mat-error>
            }
          </mat-form-field>

          <mat-form-field appearance="outline">
            <mat-label>Email</mat-label>
            <input matInput type="email" formControlName="email" autocomplete="username" />
            @if (form.controls.email.hasError('required')) {
              <mat-error>Email is required</mat-error>
            } @else if (form.controls.email.hasError('email')) {
              <mat-error>Enter a valid email</mat-error>
            }
          </mat-form-field>

          <mat-form-field appearance="outline">
            <mat-label>Password</mat-label>
            <input matInput type="password" formControlName="password" autocomplete="new-password" />
            @if (form.controls.password.hasError('minlength')) {
              <mat-error>At least 6 characters</mat-error>
            }
          </mat-form-field>

          <mat-form-field appearance="outline">
            <mat-label>Confirm password</mat-label>
            <input matInput type="password" formControlName="confirm" autocomplete="new-password" />
          </mat-form-field>
          @if (form.hasError('mismatch') && form.controls.confirm.touched) {
            <p class="form-error" role="alert">Passwords do not match</p>
          }

          @if (error()) {
            <p class="form-error" role="alert">{{ error() }}</p>
          }

          <button mat-flat-button type="submit" [disabled]="form.invalid || loading()">
            {{ loading() ? 'Creating...' : 'Create account' }}
          </button>
        </form>
      </mat-card-content>
      <mat-card-actions>
        <a mat-button routerLink="/login">I already have an account</a>
      </mat-card-actions>
    </mat-card>
  `,
})
export class RegisterPage {
  private readonly auth = inject(AuthService);
  private readonly router = inject(Router);

  protected readonly loading = signal(false);
  protected readonly error = signal<string | null>(null);

  protected readonly form = inject(NonNullableFormBuilder).group(
    {
      name: ['', Validators.required],
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(6)]],
      confirm: ['', Validators.required],
    },
    { validators: passwordsMatch },
  );

  submit(): void {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }
    this.loading.set(true);
    this.error.set(null);

    const { name, email, password } = this.form.getRawValue();
    this.auth.register({ name, email, password }).subscribe({
      next: () => void this.router.navigateByUrl('/tasks'),
      error: err => {
        this.error.set(messageOf(err, 'Could not create the account'));
        this.loading.set(false);
      },
    });
  }
}
```

A small helper extracts the server's message from an `HttpErrorResponse`:

```ts
// src/app/core/http-errors.ts
import { HttpErrorResponse } from '@angular/common/http';

/** Turn any thrown value into a user-safe message. */
export function messageOf(error: unknown, fallback: string): string {
  if (error instanceof HttpErrorResponse) {
    const body = error.error as { message?: unknown } | null;
    if (body && typeof body.message === 'string') return body.message;
    if (error.status === 0) return 'Cannot reach the server';
  }
  return fallback;
}
```

If your Angular version includes signal forms (introduced as experimental in v21, in `@angular/forms/signals`), the same pages can be written with them; reactive forms remain fully supported and are what existing codebases use, so this chapter uses them.

---

## 9. Task API and the Signals Store

### Models and API service

```ts
// src/app/features/tasks/task.models.ts
export type Priority = 'low' | 'medium' | 'high';

export interface Task {
  readonly id: number;
  readonly title: string;
  readonly notes: string;
  readonly done: boolean;
  readonly priority: Priority;
  readonly createdAt: string;
}

/** What the create/edit dialog produces. */
export type TaskInput = Pick<Task, 'title' | 'notes' | 'priority'>;

export type TaskPatch = Partial<TaskInput & Pick<Task, 'done'>>;

export type TaskFilter = 'all' | 'open' | 'done';
```

The API matches the UI model here to keep the example short. In a larger app you would map DTOs to domain models (see section 8 of `25-angular-architecture-and-best-practices.md`).

```ts
// src/app/features/tasks/task.api.ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';
import { Task, TaskInput, TaskPatch } from './task.models';

@Injectable({ providedIn: 'root' })
export class TaskApi {
  private readonly http = inject(HttpClient);
  private readonly base = '/api/tasks';

  list(): Observable<Task[]> {
    return this.http.get<Task[]>(this.base);
  }

  create(input: TaskInput): Observable<Task> {
    return this.http.post<Task>(this.base, input);
  }

  update(id: number, patch: TaskPatch): Observable<Task> {
    return this.http.patch<Task>(`${this.base}/${id}`, patch);
  }

  remove(id: number): Observable<void> {
    return this.http.delete<void>(`${this.base}/${id}`);
  }
}
```

### The store

Signals hold the state, `computed` derives the visible list and stats, and mutations are applied **optimistically** for toggling (update the UI first, roll back if the server rejects).

```ts
// src/app/features/tasks/task.store.ts
import { Injectable, computed, inject, signal } from '@angular/core';
import { MatSnackBar } from '@angular/material/snack-bar';
import { firstValueFrom } from 'rxjs';
import { TaskApi } from './task.api';
import { Task, TaskFilter, TaskInput } from './task.models';

export type LoadStatus = 'idle' | 'loading' | 'loaded' | 'error';

@Injectable() // provided at the route level in tasks.routes.ts
export class TaskStore {
  private readonly api = inject(TaskApi);
  private readonly snackBar = inject(MatSnackBar);

  private readonly _tasks = signal<readonly Task[]>([]);
  private readonly _status = signal<LoadStatus>('idle');

  // UI state the page binds to directly
  readonly filter = signal<TaskFilter>('all');
  readonly search = signal('');

  // read model
  readonly tasks = this._tasks.asReadonly();
  readonly status = this._status.asReadonly();

  readonly visible = computed(() => {
    const filter = this.filter();
    const query = this.search().trim().toLowerCase();
    return this._tasks().filter(
      t =>
        (filter === 'all' || (filter === 'done') === t.done) &&
        (query === '' || t.title.toLowerCase().includes(query)),
    );
  });

  readonly stats = computed(() => {
    const all = this._tasks();
    const done = all.filter(t => t.done).length;
    return { total: all.length, done, open: all.length - done };
  });

  async load(): Promise<void> {
    this._status.set('loading');
    try {
      this._tasks.set(await firstValueFrom(this.api.list()));
      this._status.set('loaded');
    } catch {
      this._status.set('error');
    }
  }

  async create(input: TaskInput): Promise<void> {
    try {
      const created = await firstValueFrom(this.api.create(input));
      this._tasks.update(list => [created, ...list]);
    } catch {
      this.notify('Could not create the task');
    }
  }

  async edit(id: number, input: TaskInput): Promise<void> {
    try {
      const saved = await firstValueFrom(this.api.update(id, input));
      this.replace(saved);
    } catch {
      this.notify('Could not save the task');
    }
  }

  async toggle(task: Task): Promise<void> {
    const previous = this._tasks();
    this.replace({ ...task, done: !task.done });          // optimistic
    try {
      this.replace(await firstValueFrom(this.api.update(task.id, { done: !task.done })));
    } catch {
      this._tasks.set(previous);                            // roll back
      this.notify('Could not update the task');
    }
  }

  async remove(id: number): Promise<void> {
    const previous = this._tasks();
    this._tasks.update(list => list.filter(t => t.id !== id)); // optimistic
    try {
      await firstValueFrom(this.api.remove(id));
    } catch {
      this._tasks.set(previous);
      this.notify('Could not delete the task');
    }
  }

  private replace(task: Task): void {
    this._tasks.update(list => list.map(t => (t.id === task.id ? task : t)));
  }

  private notify(message: string): void {
    this.snackBar.open(message, 'OK', { duration: 3000 });
  }
}
```

Why this shape:

- Writers are private; the page reads `tasks`, `visible`, `stats`, `status` and may set the two small UI signals `filter` and `search`.
- Immutable updates (`map`, spread, new arrays) give new references only where something changed, which keeps `@for` rows stable (structural sharing).
- HTTP errors are converted to state (`status = 'error'`) or a notification; they never leak into templates as exceptions.
- An alternative for loading is the experimental `resource()`/`httpResource()` APIs, but this explicit store is easier to follow and to test.

---

## 10. The Task List Page with @for and @defer

`TasksPage` is the **smart** (container) component: it injects the store and dialog, and delegates rendering to presentational components.

```ts
// src/app/features/tasks/tasks-page.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { MatButtonModule } from '@angular/material/button';
import { MatButtonToggleModule } from '@angular/material/button-toggle';
import { MatDialog } from '@angular/material/dialog';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatInputModule } from '@angular/material/input';
import { MatProgressBarModule } from '@angular/material/progress-bar';
import { firstValueFrom } from 'rxjs';
import { Task, TaskInput } from './task.models';
import { TaskCard } from './task-card';
import { TaskDialog } from './task-dialog';
import { TaskStats } from './task-stats';
import { TaskStore } from './task.store';

@Component({
  selector: 'app-tasks-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [
    MatButtonModule, MatButtonToggleModule, MatFormFieldModule, MatInputModule, MatProgressBarModule,
    TaskCard, TaskStats,
  ],
  template: `
    <header class="toolbar">
      <h1>My tasks</h1>
      <button mat-flat-button (click)="openCreate()">New task</button>
    </header>

    <section class="filters">
      <mat-form-field appearance="outline" class="search">
        <mat-label>Search</mat-label>
        <input matInput #query [value]="store.search()" (input)="store.search.set(query.value)" />
      </mat-form-field>

      <mat-button-toggle-group
        aria-label="Filter tasks"
        [value]="store.filter()"
        (change)="store.filter.set($event.value)">
        <mat-button-toggle value="all">All</mat-button-toggle>
        <mat-button-toggle value="open">Open</mat-button-toggle>
        <mat-button-toggle value="done">Done</mat-button-toggle>
      </mat-button-toggle-group>
    </section>

    @switch (store.status()) {
      @case ('loading') {
        <mat-progress-bar mode="indeterminate" />
      }
      @case ('error') {
        <p class="form-error" role="alert">
          Could not load your tasks.
          <button mat-button (click)="store.load()">Retry</button>
        </p>
      }
      @default {
        <ul class="task-list">
          @for (task of store.visible(); track task.id) {
            <li>
              <app-task-card
                [task]="task"
                (toggle)="store.toggle(task)"
                (edit)="openEdit(task)"
                (remove)="store.remove(task.id)" />
            </li>
          } @empty {
            <li class="empty">
              {{ store.tasks().length === 0 ? 'No tasks yet. Create your first one.' : 'No tasks match your filters.' }}
            </li>
          }
        </ul>
      }
    }

    @defer (on idle) {
      <app-task-stats [stats]="store.stats()" />
    } @placeholder {
      <div class="stats-placeholder"></div>
    } @loading (minimum 300ms) {
      <p>Loading statistics...</p>
    }
  `,
})
export class TasksPage {
  protected readonly store = inject(TaskStore);
  private readonly dialog = inject(MatDialog);

  constructor() {
    void this.store.load();
  }

  async openCreate(): Promise<void> {
    const result = await this.openDialog(null);
    if (result) await this.store.create(result);
  }

  async openEdit(task: Task): Promise<void> {
    const result = await this.openDialog(task);
    if (result) await this.store.edit(task.id, result);
  }

  private openDialog(task: Task | null): Promise<TaskInput | undefined> {
    return firstValueFrom(
      this.dialog.open<TaskDialog, Task | null, TaskInput>(TaskDialog, { data: task, width: '440px' }).afterClosed(),
    );
  }
}
```

What to notice:

- `@for (task of store.visible(); track task.id)`: stable identity means that toggling one task re-renders only that row. `@empty` replaces the old "if list empty" `*ngIf` branch.
- `@switch` models the four load states without nested ifs. In the `@default` branch (idle or loaded) the list renders.
- `@defer (on idle)` loads `TaskStats` (and its Material progress-bar code) in a separate chunk once the browser is idle. `@placeholder` reserves space to avoid layout shift, `@loading (minimum 300ms)` prevents flicker for fast loads. The deferred component must be standalone and **only referenced in the `@defer` block** (otherwise it is bundled eagerly; here it is listed in `imports`, which is correct: Angular extracts it into the lazy chunk because every template usage is inside `@defer`).
- The search input uses a template reference (`#query`) and a signal write instead of `ngModel`; `[value]` keeps the input in sync with the signal.
- `openDialog` returns a Promise from `afterClosed()`; closing with Cancel yields `undefined`.

---

## 11. Presentational Components and the CRUD Dialog

### TaskCard

```ts
// src/app/features/tasks/task-card.ts
import { ChangeDetectionStrategy, Component, input, output } from '@angular/core';
import { MatButtonModule } from '@angular/material/button';
import { MatCardModule } from '@angular/material/card';
import { MatCheckboxModule } from '@angular/material/checkbox';
import { Task } from './task.models';

@Component({
  selector: 'app-task-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [MatCardModule, MatCheckboxModule, MatButtonModule],
  template: `
    <mat-card appearance="outlined" [class.done]="task().done">
      <mat-card-content class="row">
        <mat-checkbox [checked]="task().done" (change)="toggle.emit()">
          <span class="title">{{ task().title }}</span>
        </mat-checkbox>
        <span class="priority" [attr.data-priority]="task().priority">{{ task().priority }}</span>
      </mat-card-content>
      @if (task().notes) {
        <mat-card-content class="notes">{{ task().notes }}</mat-card-content>
      }
      <mat-card-actions align="end">
        <button mat-button (click)="edit.emit()">Edit</button>
        <button mat-button (click)="remove.emit()">Delete</button>
      </mat-card-actions>
    </mat-card>
  `,
  styles: `
    .row { display: flex; align-items: center; justify-content: space-between; gap: 1rem; }
    .done .title { text-decoration: line-through; opacity: 0.6; }
    .priority { font-size: 0.75rem; text-transform: uppercase; padding: 2px 8px; border-radius: 999px; background: #e0e0e0; }
    .priority[data-priority='high'] { background: #ffcdd2; }
    .priority[data-priority='low'] { background: #c8e6c9; }
    .notes { color: #555; }
  `,
})
export class TaskCard {
  readonly task = input.required<Task>();
  readonly toggle = output<void>();
  readonly edit = output<void>();
  readonly remove = output<void>();
}
```

It knows nothing about stores or HTTP: only an input and three outputs. That makes it trivial to test and to show in Storybook.

### TaskStats (deferred)

```ts
// src/app/features/tasks/task-stats.ts
import { ChangeDetectionStrategy, Component, computed, input } from '@angular/core';
import { MatProgressBarModule } from '@angular/material/progress-bar';

@Component({
  selector: 'app-task-stats',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [MatProgressBarModule],
  template: `
    <section class="stats" aria-label="Task statistics">
      <p>{{ stats().done }} of {{ stats().total }} done ({{ stats().open }} open)</p>
      <mat-progress-bar mode="determinate" [value]="percent()" />
    </section>
  `,
})
export class TaskStats {
  readonly stats = input.required<{ total: number; done: number; open: number }>();
  protected readonly percent = computed(() => {
    const { total, done } = this.stats();
    return total === 0 ? 0 : Math.round((done / total) * 100);
  });
}
```

### TaskDialog: reactive form for create and edit

One dialog serves both Create and Edit: the injected `MAT_DIALOG_DATA` is `null` for create and the task for edit. It closes with a `TaskInput` or `undefined`.

```ts
// src/app/features/tasks/task-dialog.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { MatButtonModule } from '@angular/material/button';
import { MAT_DIALOG_DATA, MatDialogModule, MatDialogRef } from '@angular/material/dialog';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatInputModule } from '@angular/material/input';
import { MatSelectModule } from '@angular/material/select';
import { Priority, Task, TaskInput } from './task.models';

@Component({
  selector: 'app-task-dialog',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [ReactiveFormsModule, MatDialogModule, MatFormFieldModule, MatInputModule, MatSelectModule, MatButtonModule],
  template: `
    <h2 mat-dialog-title>{{ data ? 'Edit task' : 'New task' }}</h2>
    <form [formGroup]="form" (ngSubmit)="save()">
      <mat-dialog-content>
        <mat-form-field appearance="outline" class="full">
          <mat-label>Title</mat-label>
          <input matInput formControlName="title" />
          @if (form.controls.title.hasError('required')) {
            <mat-error>Title is required</mat-error>
          } @else if (form.controls.title.hasError('minlength')) {
            <mat-error>At least 3 characters</mat-error>
          }
        </mat-form-field>

        <mat-form-field appearance="outline" class="full">
          <mat-label>Notes</mat-label>
          <textarea matInput rows="3" formControlName="notes"></textarea>
          <mat-hint align="end">{{ form.controls.notes.value.length }}/200</mat-hint>
          @if (form.controls.notes.hasError('maxlength')) {
            <mat-error>Notes are too long</mat-error>
          }
        </mat-form-field>

        <mat-form-field appearance="outline" class="full">
          <mat-label>Priority</mat-label>
          <mat-select formControlName="priority">
            @for (p of priorities; track p) {
              <mat-option [value]="p">{{ p }}</mat-option>
            }
          </mat-select>
        </mat-form-field>
      </mat-dialog-content>

      <mat-dialog-actions align="end">
        <button mat-button type="button" mat-dialog-close>Cancel</button>
        <button mat-flat-button type="submit" [disabled]="form.invalid">Save</button>
      </mat-dialog-actions>
    </form>
  `,
  styles: `.full { width: 100%; }`,
})
export class TaskDialog {
  protected readonly data = inject<Task | null>(MAT_DIALOG_DATA);
  private readonly dialogRef = inject<MatDialogRef<TaskDialog, TaskInput>>(MatDialogRef);

  protected readonly priorities: readonly Priority[] = ['low', 'medium', 'high'];

  protected readonly form = inject(NonNullableFormBuilder).group({
    title: [this.data?.title ?? '', [Validators.required, Validators.minLength(3)]],
    notes: [this.data?.notes ?? '', Validators.maxLength(200)],
    priority: [this.data?.priority ?? ('medium' as Priority)],
  });

  save(): void {
    if (this.form.invalid) return;
    this.dialogRef.close(this.form.getRawValue());
  }
}
```

CRUD mapping in the finished app:

| Operation | UI | Store method | HTTP |
|---|---|---|---|
| Create | "New task" -> dialog | `create` | `POST /api/tasks` |
| Read | page load, filters | `load`, `visible` | `GET /api/tasks` |
| Update (edit) | "Edit" -> dialog | `edit` | `PATCH /api/tasks/:id` |
| Update (complete) | checkbox | `toggle` (optimistic) | `PATCH /api/tasks/:id` |
| Delete | "Delete" | `remove` (optimistic) | `DELETE /api/tasks/:id` |

A production app would ask for confirmation before deleting (a small `MatDialog` confirm) or offer **undo** through the snack bar. That is left as an exercise.

---

## 12. App Shell and Global Styles

```ts
// src/app/app.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { MatButtonModule } from '@angular/material/button';
import { MatToolbarModule } from '@angular/material/toolbar';
import { RouterLink, RouterOutlet } from '@angular/router';
import { AuthService } from './core/auth/auth.service';

@Component({
  selector: 'app-root',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [RouterOutlet, RouterLink, MatToolbarModule, MatButtonModule],
  template: `
    <mat-toolbar color="primary">
      <a routerLink="/" class="brand">TaskHub</a>
      <span class="spacer"></span>
      @if (auth.user(); as user) {
        <span class="greeting">{{ user.name }}</span>
        <button mat-button type="button" (click)="auth.logout()">Sign out</button>
      } @else {
        <a mat-button routerLink="/login">Sign in</a>
      }
    </mat-toolbar>

    <main class="page">
      <router-outlet />
    </main>
  `,
  styles: `
    .brand { color: inherit; text-decoration: none; font-weight: 600; }
    .spacer { flex: 1 1 auto; }
    .greeting { margin-right: 0.5rem; }
  `,
})
export class App {
  protected readonly auth = inject(AuthService);
}
```

Delete the generated `src/app/app.html` and `src/app/app.css` (the template is now inline).

```css
/* src/styles.css */
html, body { height: 100%; margin: 0; font-family: Roboto, 'Helvetica Neue', sans-serif; }
.page { max-width: 760px; margin: 0 auto; padding: 1.5rem 1rem; }

.toolbar { display: flex; align-items: center; justify-content: space-between; }
.filters { display: flex; flex-wrap: wrap; gap: 1rem; align-items: center; }
.filters .search { flex: 1 1 220px; }
.task-list { list-style: none; padding: 0; margin: 1rem 0; display: grid; gap: 0.75rem; }
.empty { text-align: center; color: #666; padding: 2rem 0; }
.stats-placeholder { min-height: 64px; }

.auth-card { max-width: 420px; margin: 2rem auto; }
.auth-form { display: flex; flex-direction: column; gap: 0.5rem; padding-top: 1rem; }
.form-error { color: #b3261e; margin: 0 0 0.5rem; }
```

Material fonts: add the Roboto font link in `src/index.html` `<head>` if you want the default look (`<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500&display=swap" rel="stylesheet">`). Not required for the app to work.

---

## 13. Error Handling

Where each failure is handled in TaskHub:

| Failure | Where | Result |
|---|---|---|
| Wrong password (401 at login) | `LoginPage` error callback + `messageOf` | Inline error text under the form |
| Validation errors | Reactive form validators | `mat-error` next to the field, disabled submit |
| Duplicate email (409) | `RegisterPage` error callback | Inline server message |
| Token expired while using the app (401) | `errorInterceptor` | Logout, redirect to `/login`, snack bar |
| Server down / 5xx | `errorInterceptor` | Snack bar; store sets `status = 'error'` with Retry button |
| Failed toggle or delete | Store `catch` | State rolled back, snack bar |
| Unexpected exception (bug) | Angular `ErrorHandler` (+ `provideBrowserGlobalErrorListeners()`) | Logged to the console by default |

To route unexpected errors to a reporting service, replace the default handler in `app.config.ts`:

```ts
// optional addition to src/app/app.config.ts providers
{ provide: ErrorHandler, useClass: ReportingErrorHandler }
```

```ts
// src/app/core/reporting-error-handler.ts (optional)
import { ErrorHandler, Injectable } from '@angular/core';

@Injectable()
export class ReportingErrorHandler implements ErrorHandler {
  handleError(error: unknown): void {
    console.error('Unhandled error', error);   // replace with Sentry/AppInsights call
  }
}
```

Principles reflected in the code: expected errors become state or messages, interceptors rethrow, nothing swallows errors silently, and user-facing text never includes stack traces.

---

## 14. Testing the Key Pieces

The generated project runs tests with `ng test` (Vitest in recent versions; Jasmine/Karma in older ones). The tests below use only `describe`, `it`, `expect`, `beforeEach` and `afterEach`, which exist in both runners, and hand-written fakes instead of `vi.fn`/`jasmine.createSpy`.

### AuthService with HttpTestingController

```ts
// src/app/core/auth/auth.service.spec.ts
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { AuthService } from './auth.service';

describe('AuthService', () => {
  let service: AuthService;
  let http: HttpTestingController;

  beforeEach(() => {
    localStorage.clear();
    TestBed.configureTestingModule({
      providers: [provideHttpClient(), provideHttpClientTesting(), provideRouter([])],
    });
    service = TestBed.inject(AuthService);
    http = TestBed.inject(HttpTestingController);
  });

  afterEach(() => http.verify()); // fails if a request was not expected or handled

  it('stores the token and user after login', () => {
    service.login({ email: 'a@b.co', password: 'secret1' }).subscribe();

    const req = http.expectOne('/api/auth/login');
    expect(req.request.method).toBe('POST');
    req.flush({ token: 't1', user: { id: 1, name: 'Ann', email: 'a@b.co' } });

    expect(service.isLoggedIn()).toBe(true);
    expect(service.user()?.name).toBe('Ann');
    expect(localStorage.getItem('taskhub.token')).toBe('t1');
  });

  it('clears the session on logout', () => {
    service.login({ email: 'a@b.co', password: 'secret1' }).subscribe();
    http.expectOne('/api/auth/login').flush({ token: 't1', user: { id: 1, name: 'Ann', email: 'a@b.co' } });

    service.logout(false);

    expect(service.isLoggedIn()).toBe(false);
    expect(service.user()).toBeNull();
    expect(localStorage.getItem('taskhub.token')).toBeNull();
  });
});
```

### Guard

Functional guards are plain functions, so you run them inside an injection context:

```ts
// src/app/core/auth/auth.guard.spec.ts
import { provideHttpClient } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { ActivatedRouteSnapshot, RouterStateSnapshot, UrlTree, provideRouter } from '@angular/router';
import { authGuard } from './auth.guard';

describe('authGuard', () => {
  beforeEach(() => {
    localStorage.clear();
    TestBed.configureTestingModule({
      providers: [provideHttpClient(), provideHttpClientTesting(), provideRouter([])],
    });
  });

  it('redirects anonymous users to /login with the target URL', () => {
    const result = TestBed.runInInjectionContext(() =>
      authGuard({} as ActivatedRouteSnapshot, { url: '/tasks' } as RouterStateSnapshot),
    );
    expect(result instanceof UrlTree).toBe(true);
    expect((result as UrlTree).toString()).toBe('/login?next=%2Ftasks');
  });

  it('allows users that have a token', () => {
    localStorage.setItem('taskhub.token', 't1');
    // AuthService reads localStorage when first created, which happens inside the guard call
    const result = TestBed.runInInjectionContext(() =>
      authGuard({} as ActivatedRouteSnapshot, { url: '/tasks' } as RouterStateSnapshot),
    );
    expect(result).toBe(true);
  });
});
```

### Store with a fake API

```ts
// src/app/features/tasks/task.store.spec.ts
import { TestBed } from '@angular/core/testing';
import { MatSnackBar } from '@angular/material/snack-bar';
import { of, throwError } from 'rxjs';
import { TaskApi } from './task.api';
import { Task } from './task.models';
import { TaskStore } from './task.store';

const tasks: Task[] = [
  { id: 1, title: 'Write notes', notes: '', done: false, priority: 'high', createdAt: '' },
  { id: 2, title: 'Read docs', notes: '', done: true, priority: 'low', createdAt: '' },
];

function setup(api: Partial<TaskApi>): TaskStore {
  TestBed.configureTestingModule({
    providers: [
      TaskStore,
      { provide: TaskApi, useValue: api },
      { provide: MatSnackBar, useValue: { open: () => undefined } },
    ],
  });
  return TestBed.inject(TaskStore);
}

describe('TaskStore', () => {
  it('loads tasks and computes stats', async () => {
    const store = setup({ list: () => of(tasks) });
    await store.load();

    expect(store.status()).toBe('loaded');
    expect(store.tasks().length).toBe(2);
    expect(store.stats()).toEqual({ total: 2, done: 1, open: 1 });
  });

  it('filters by status and search text', async () => {
    const store = setup({ list: () => of(tasks) });
    await store.load();

    store.filter.set('done');
    expect(store.visible().map(t => t.id)).toEqual([2]);

    store.filter.set('all');
    store.search.set('write');
    expect(store.visible().map(t => t.id)).toEqual([1]);
  });

  it('rolls back an optimistic toggle when the API fails', async () => {
    const store = setup({
      list: () => of(tasks),
      update: () => throwError(() => new Error('boom')),
    });
    await store.load();

    await store.toggle(tasks[0]);

    expect(store.tasks()[0].done).toBe(false); // restored
  });

  it('enters the error state when loading fails', async () => {
    const store = setup({ list: () => throwError(() => new Error('down')) });
    await store.load();
    expect(store.status()).toBe('error');
  });
});
```

### Component test through the DOM

```ts
// src/app/features/auth/login-page.spec.ts
import { provideHttpClient } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { LoginPage } from './login-page';

describe('LoginPage', () => {
  function type(el: HTMLInputElement, value: string): void {
    el.value = value;
    el.dispatchEvent(new Event('input'));
  }

  it('enables submit only when the form is valid', async () => {
    TestBed.configureTestingModule({
      imports: [LoginPage],
      providers: [provideHttpClient(), provideHttpClientTesting(), provideRouter([])],
    });
    const fixture = TestBed.createComponent(LoginPage);
    await fixture.whenStable();

    const root = fixture.nativeElement as HTMLElement;
    const submit = root.querySelector('button[type="submit"]') as HTMLButtonElement;
    expect(submit.disabled).toBe(true);

    type(root.querySelector('input[type="email"]') as HTMLInputElement, 'a@b.co');
    type(root.querySelector('input[type="password"]') as HTMLInputElement, 'secret1');
    await fixture.whenStable();

    expect(submit.disabled).toBe(false);
  });
});
```

### App shell test (replace the generated one)

```ts
// src/app/app.spec.ts
import { provideHttpClient } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { App } from './app';

describe('App', () => {
  it('renders the brand and a sign-in link for anonymous users', async () => {
    localStorage.clear();
    TestBed.configureTestingModule({
      imports: [App],
      providers: [provideHttpClient(), provideHttpClientTesting(), provideRouter([])],
    });
    const fixture = TestBed.createComponent(App);
    await fixture.whenStable();

    const text = (fixture.nativeElement as HTMLElement).textContent ?? '';
    expect(text).toContain('TaskHub');
    expect(text).toContain('Sign in');
  });
});
```

Testing strategy summary: unit-test logic (store, service, guard) without the DOM, test one or two components through the DOM for important states, and cover the sign-in-then-create-task flow with an end-to-end tool (Playwright or Cypress) against the running app and mock API. Zoneless tests use `await fixture.whenStable()` instead of manual `detectChanges()` loops.

---

## 15. Build and Deploy

### Build

```bash
ng build
```

Output: `dist/taskhub/browser/` with hashed bundles. The production configuration enables AOT, tree shaking, minification and the default **budgets** in `angular.json` (fail the build if the initial bundle exceeds the error threshold; raise or tune them consciously).

Lazy loading shows up in the build report as separate chunks: the login, register, tasks routes, and `TaskStats` (from `@defer`).

### Serving a single-page app

The app uses the HTML5 `pushState` URL strategy, so the host must return `index.html` for unknown paths (`/tasks`, `/login`) instead of a 404. And `/api` must reach the real backend: in production replace the dev proxy with a reverse proxy rule or an absolute API URL from runtime config.

Nginx example:

```nginx
server {
  listen 80;
  root /usr/share/nginx/html;
  index index.html;

  location /api/ {
    proxy_pass http://backend:3000;       # your real API
  }

  location / {
    try_files $uri $uri/ /index.html;     # SPA fallback
  }
}
```

Docker (multi-stage):

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/taskhub/browser /usr/share/nginx/html
```

Static hosts: Netlify (`_redirects`: `/* /index.html 200`), Firebase Hosting (`rewrites` to `/index.html`), Vercel (`rewrites`), GitHub Pages (needs a `404.html` copy of `index.html` or hash routing and a `--base-href`), S3 + CloudFront (custom error response mapping 403/404 to `/index.html`).

Pre-deploy checklist: replace the mock API with a real one (hashed passwords, expiring tokens, HTTPS), prefer an HttpOnly cookie session over `localStorage` tokens, set security headers (CSP, `X-Content-Type-Options`), run `ng build` in CI with tests and lint, and cache hashed assets long-term while serving `index.html` with `no-cache`. See `22-angular-build-config-and-deployment.md`.

---

## 16. Verification Status and Next Steps

**Verification status.** The code in this chapter was extracted from this document into a scratch project scaffolded with Angular CLI 22.3 (Angular 22.3, Material 22, Vitest 5, TypeScript 6) and checked as follows: `ng build` succeeded with `strictTemplates` enabled (lazy chunks produced for `login-page`, `register-page`, `tasks-routes`, `not-found` and `task-stats`), and `ng test` passed all 10 tests in 5 spec files. The mock API was started and exercised with `curl` (login, list, create with validation, patch, 401 without a token, 401 on wrong password). **Not verified:** the app was not driven in a browser (no manual or end-to-end UI run of the dev server with the proxy), and the deployment snippets (nginx, Dockerfile, host rewrites) were not executed. If port 3000 is already in use on your machine, start the API with `PORT=3999 npm run api` and change the `target` in `proxy.conf.json` to match.

Ideas to extend the project (each maps to an earlier note):

1. Replace the dialog form with **signal forms** if your version has them (`06-angular-signals.md`, `10-angular-reactive-forms.md`).
2. Add server-side pagination with `Page<T>` and `@defer (on viewport)` infinite scroll (`15-angular-performance-optimization.md`).
3. Add due dates with a Material datepicker and a custom date pipe.
4. Add a confirm-delete dialog and an **undo** snack bar action.
5. Convert the store to **NgRx SignalStore** (`14-angular-state-management.md`).
6. Add SSR and hydration (`16-angular-ssr-ssg-and-hydration.md`) and wrap `localStorage` behind a platform-safe service.
7. Add i18n and an accessibility audit (`20-angular-i18n-and-accessibility.md`).
8. Make it a PWA with `@angular/service-worker` (`24-angular-advanced-topics.md`).
9. Add Playwright end-to-end tests for register, sign in, create, edit, complete, delete.

---

## Quick Cheat Sheet

| Step | Command or file |
|---|---|
| Scaffold | `npx @angular/cli@latest new taskhub --style=css --routing --ssr=false` |
| Add UI libs | `npm i @angular/material @angular/cdk` and the prebuilt theme in `angular.json` `styles` |
| Run | `npm run api` (mock backend, port 3000) and `npm start` (dev server with proxy, port 4200) |
| Demo login | `demo@example.com` / `demo1234` (mock only) |
| Config | `provideRouter`, `provideHttpClient(withInterceptors([...]))`, `provideAppInitializer` |
| Auth state | Private signals + `asReadonly()` + `computed(isLoggedIn)` |
| Token header | `authInterceptor` adds `Authorization` for `/api/` URLs only |
| 401 handling | `errorInterceptor` logs out when a signed-in user gets 401 |
| Guards | `authGuard` and `guestGuard` return `true` or a `UrlTree` |
| Lazy loading | `loadComponent` for pages, `loadChildren` + route `providers` for the feature |
| Forms | `NonNullableFormBuilder`, `Validators`, group validator, `getRawValue()` |
| List | `@for (...; track task.id)` + `@empty`; `@switch` for load states |
| Defer | `@defer (on idle) { ... } @placeholder { ... } @loading (minimum 300ms) { ... }` |
| Store | `signal` + `computed` + optimistic update with rollback |
| Tests | `TestBed`, `HttpTestingController`, `runInInjectionContext`, `await fixture.whenStable()` |
| Build | `ng build` -> `dist/taskhub/browser`; add SPA fallback and `/api` proxy on the host |

---

## Practice Questions

**1. Why does `isLoggedIn` derive from the token rather than from `user`?**

<details><summary>Answer</summary>

The token is available synchronously at startup from `localStorage`, so guards decide correctly on page reload. `user` is only known after the `/me` request returns. Deriving `isLoggedIn` from the token lets the router proceed immediately while `restore()` fills in the user (and signs out if the token turns out to be invalid).

</details>

**2. What is the order in which `withInterceptors([authInterceptor, errorInterceptor])` run, and why does it matter here?**

<details><summary>Answer</summary>

Requests go through `authInterceptor` first, then `errorInterceptor`; responses travel back in reverse (error handling first, then auth). It matters because the error interceptor needs to see failures of requests that already carry the token (to distinguish an expired token from a failed login).

</details>

**3. Why return a `UrlTree` from a guard instead of calling `router.navigate` and returning `false`?**

<details><summary>Answer</summary>

Returning a `UrlTree` lets the router cancel the current navigation and start the redirect as a single, coordinated operation, avoiding race conditions and extra history entries. It is also easy to unit test because the result is just a value.

</details>

**4. How does `@defer (on idle)` change the bundle, and what must be true of the deferred component?**

<details><summary>Answer</summary>

The deferred standalone component (`TaskStats` with its Material progress bar) is split into its own chunk and fetched when the browser becomes idle. It must be standalone and referenced only inside the `@defer` block in that template, otherwise it is also used eagerly and cannot be split out. `@placeholder` and `@loading` control what the user sees meanwhile.

</details>

**5. Explain the optimistic toggle in `TaskStore.toggle` and how failure is handled.**

<details><summary>Answer</summary>

The store saves the current list, immediately replaces the task with `done` flipped (the UI updates instantly), then sends the PATCH. On success it replaces the task with the server's version; on failure it restores the saved list and shows a snack bar. Because updates are immutable, rolling back is just assigning the previous array.

</details>

**6. Why are the store's writable signals private and exposed through `asReadonly()`?**

<details><summary>Answer</summary>

So only the store can change state, which keeps all mutations in one place with consistent rules (immutable updates, rollback). Components get read-only signals and `computed` selectors, which cannot be set accidentally.

</details>

**7. Why is the token only attached to URLs starting with `/api/`?**

<details><summary>Answer</summary>

Attaching the bearer token to every request would leak it to third-party hosts (CDNs, analytics, other APIs). Restricting by URL prefix or an allow-list of API hosts limits the token to the backend that issued it.

</details>

**8. What are the trade-offs of storing the token in `localStorage`, and what is the more secure alternative?**

<details><summary>Answer</summary>

`localStorage` is simple but readable by any JavaScript on the page, so an XSS bug exposes the token. An `HttpOnly`, `Secure`, `SameSite` cookie set by the server cannot be read from JavaScript, so it is generally safer, though it requires CSRF protection (SameSite and/or tokens) and the server to manage sessions.

</details>

**9. How do you test a functional guard that uses `inject()`?**

<details><summary>Answer</summary>

Configure `TestBed` with the needed providers and call the guard inside `TestBed.runInInjectionContext(() => guard(route, state))`, passing minimal casted snapshots. Assert on the returned `true`/`UrlTree`.

</details>

**10. The app works with `ng serve` but every refresh on `/tasks` returns 404 after deployment. What is wrong?**

<details><summary>Answer</summary>

The static host does not implement the single-page-app fallback. Deep links are resolved by the Angular router on the client, so the server must serve `index.html` for unknown paths (nginx `try_files ... /index.html`, Netlify/Firebase rewrites, CloudFront error mappings). Also ensure `/api` is proxied to the backend.

</details>
