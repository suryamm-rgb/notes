# Angular Architecture and Best Practices

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Official Style Guide Principles](#1-official-style-guide-principles)
2. [Naming Conventions](#2-naming-conventions)
3. [Folder Structures](#3-folder-structures)
4. [Smart vs Presentational Components](#4-smart-vs-presentational-components)
5. [The Container Pattern and the Facade Pattern](#5-the-container-pattern-and-the-facade-pattern)
6. [Designing Services](#6-designing-services)
7. [API Layer Design](#7-api-layer-design)
8. [Typing API Models and DTO Mapping](#8-typing-api-models-and-dto-mapping)
9. [Environment and Config Management](#9-environment-and-config-management)
10. [Error Handling Strategy and Logging](#10-error-handling-strategy-and-logging)
11. [DRY and Reuse](#11-dry-and-reuse)
12. [Anti-Patterns to Avoid](#12-anti-patterns-to-avoid)
13. [Scalability: Libraries, Boundaries and Monorepos](#13-scalability-libraries-boundaries-and-monorepos)
14. [Accessibility and Performance Checklist](#14-accessibility-and-performance-checklist)
15. [Linting, Formatting and Commit Conventions](#15-linting-formatting-and-commit-conventions)
16. [Documentation and Storybook](#16-documentation-and-storybook)
17. [Feature Flags](#17-feature-flags)
18. [Code Review Checklist](#18-code-review-checklist)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Official Style Guide Principles

The official Angular style guide (angular.dev/style-guide) is intentionally short in recent versions. The enduring ideas, which older versions called "John Papa's guide", are:

| Principle | Meaning in practice |
|---|---|
| **Single responsibility** | One concept per file: one component, one service, one pipe. Keep files small (a few hundred lines at most). |
| **Consistency** | The code looks like it was written by one person. Automated by linter and formatter. |
| **LIFT** | Locate code quickly, Identify code at a glance, keep the Flattest structure possible, Try to be DRY. |
| **Group by feature, not by type** | `orders/` holds its components, services, routes, not `components/`, `services/` at the root. |
| **Small functions and focused classes** | Easy to read, test, and reuse. |
| **Prefer `inject()` and standalone** | Less boilerplate, better inheritance and composition. |
| **Expose less** | `private`/`protected`/`readonly`; templates bind only to what they need (`protected` members are accessible from templates). |
| **Keep templates simple** | No heavy logic; use `computed()` or pipes. |

Modern defaults worth adopting (Angular 17-22 era, verify per version):

- Standalone components, directives and pipes everywhere.
- `ChangeDetectionStrategy.OnPush` as default (and zoneless in new projects from v21).
- Signals for state; `input()`, `output()`, `model()`, `viewChild()`.
- New control flow (`@if`, `@for` with `track`).
- Functional guards, resolvers and interceptors.
- Strict TypeScript and `strictTemplates`.
- Use `host: {}` metadata instead of `@HostBinding`/`@HostListener` decorators.
- Use `class`/`style` bindings instead of `ngClass`/`ngStyle` for simple cases.

```ts
@Component({
  selector: 'app-task-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  host: { class: 'task-card', '[class.done]': 'task().done' },
  template: `<h3>{{ task().title }}</h3>`,
})
export class TaskCard {
  readonly task = input.required<Task>();
  protected readonly dueSoon = computed(() => isDueSoon(this.task()));
}
```

---

## 2. Naming Conventions

| Item | Convention | Example |
|---|---|---|
| File names | `kebab-case`; dots separate the role | `task-list.ts` or `task-list.component.ts` |
| Class names | `PascalCase` | `TaskList` / `TaskListComponent` |
| Selector (component) | Prefix + `kebab-case` element | `app-task-list`, `shop-cart` |
| Selector (directive) | Prefix + `camelCase` attribute | `appHighlight` |
| Pipe name | `camelCase` | `{{ x \| timeAgo }}` |
| Services | Noun, often `*Service` or `*Store`/`*Api` | `AuthService`, `TaskStore`, `TaskApi` |
| Signals | Plain noun; derived reads like a noun | `tasks`, `selectedTask`, `visibleTasks` |
| Observables | Trailing `$` (optional, common) | `tasks$` |
| Private fields | `private`/`#`; underscore for writable backing signal | `_items` + `items = this._items.asReadonly()` |
| Event handlers | `on` + event for handlers, `verb` for outputs | `(click)="onSave()"`, `saved = output()` |
| Outputs | Event name in past tense or verb, no `on` prefix | `saved`, `closed`, `selectionChange` |
| Booleans | `is`, `has`, `can`, `should` | `isLoading`, `hasError` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_TASKS`, `API_URL` token |
| Tokens | `InjectionToken` named `UPPER_SNAKE` | `APP_CONFIG` |
| Interfaces/types | No `I` prefix | `Task`, `TaskDto` |
| Route files | `*.routes.ts` exporting `UPPER_SNAKE` | `TASK_ROUTES` |
| Guards, interceptors | camelCase function with role suffix | `authGuard`, `authInterceptor` |

About suffixes: older style guides required `.component.ts`, `.service.ts`, `.directive.ts` and class names ending in `Component`. Starting in v20 the CLI generates files and classes without these suffixes by default for components, directives and services (`user-profile.ts`, class `UserProfile`), and the updated style guide recommends names that describe the thing. Either is valid; what matters is **one convention per repo**. You can restore suffixes through `angular.json` `schematics` defaults (for example the `type` option) in versions that support it. Verify against your version's CLI.

Prefix rule: set a project prefix in `angular.json` (`"prefix": "app"` or a short feature/company prefix for libraries), and enforce with `@angular-eslint/component-selector`.

---

## 3. Folder Structures

### 3.1 Feature-based (recommended default)

```
src/app/
  app.ts  app.config.ts  app.routes.ts
  core/                         # singletons and app-wide infrastructure (once)
    auth/ (auth.service.ts, auth.interceptor.ts, auth.guard.ts)
    http/ (error.interceptor.ts, api-config.ts)
    layout/ (shell.ts, header.ts)
    logging/ (logger.ts)
  shared/                       # reusable, feature-agnostic, NO business knowledge
    ui/ (button/, modal/, empty-state/)
    pipes/  directives/  utils/  models/
  features/
    tasks/
      tasks.routes.ts
      data-access/ (task.api.ts, task.store.ts, task.model.ts, task.mapper.ts)
      pages/ (task-list-page/, task-detail-page/)       # routed (container) components
      ui/ (task-card/, task-form/, task-filters/)        # presentational
      util/ (task-sorting.ts)
    notes/
    settings/
```

Rules:

1. A feature can depend on `core` and `shared`, **never on another feature** (share through `shared` or a lib).
2. `shared` never imports from `features`.
3. Each feature exposes a **public entry** (its routes file); other code lazy-loads it, nothing reaches into its internals.
4. Co-locate tests (`*.spec.ts`), styles and templates next to the component.
5. Keep `core` small; it is not a junk drawer.

### 3.2 Layered by type (small apps only)

```
components/  services/  models/  pipes/
```

Fine for under ~10 components, but becomes unmaintainable because everything related to one feature is scattered.

### 3.3 Domain-driven (DDD-flavoured)

For large products group by **business domain/bounded context**, each domain with internal layers:

```
domains/
  billing/
    feature/    # smart components, routes
    ui/         # dumb components
    data-access/# api, store, mappers, DTOs
    domain/     # entities, pure business rules, no Angular
    util/
  catalog/
  identity/
```

Pure `domain/` code has no Angular imports, so it is trivially unit-testable and reusable (even on a Node backend).

### 3.4 Monorepo with libraries (Nx or Angular workspace)

```
apps/
  shop/ admin/
libs/
  shared/ui/  shared/util/
  catalog/feature-list/  catalog/data-access/  catalog/ui/  catalog/util/
  billing/...
```

Library types (Nx naming): `feature` (smart, routed), `ui` (presentational), `data-access` (state, API), `util` (pure helpers). Tags and lint rules (`@nx/enforce-module-boundaries`) restrict who may import whom, e.g. `ui` may only depend on `util`/`ui`; `feature` may depend on `data-access`/`ui`/`util`; a `scope:billing` lib cannot import `scope:catalog`.

| Structure | Best for | Weakness |
|---|---|---|
| Layered by type | Prototypes, tiny apps | Scatter, merge conflicts |
| Feature folders | Most apps | Needs discipline on cross-feature imports |
| DDD domains | Large teams/domains | More ceremony |
| Monorepo libs | Multiple apps, shared code, strict boundaries | Tooling cost (Nx/workspaces) |

Use path aliases (`tsconfig.json` `paths`: `@app/core/*`, `@shared/*`) to avoid `../../../..` imports, but do not alias inside a feature.

---

## 4. Smart vs Presentational Components

| | Smart (container, page) | Presentational (dumb, UI) |
|---|---|---|
| Knows about | Services, store, router, API | Only its inputs and outputs |
| Data | Fetches/derives from state | Receives via `input()` |
| Side effects | Yes (navigation, dispatch) | None: emits outputs |
| Change detection | OnPush | OnPush |
| Reuse | Low (route specific) | High |
| Tests | Integration-ish, with fakes | Simple, input/output |
| Dependencies | Many `inject()` calls | Rarely any (maybe `DestroyRef`) |

```ts
// ui/task-list.ts: presentational
@Component({
  selector: 'app-task-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [TaskCard],
  template: `
    @for (t of tasks(); track t.id) {
      <app-task-card [task]="t" (toggle)="toggled.emit(t.id)" (remove)="removed.emit(t.id)" />
    } @empty {
      <p>No tasks yet.</p>
    }
  `,
})
export class TaskList {
  readonly tasks = input.required<readonly Task[]>();
  readonly toggled = output<string>();
  readonly removed = output<string>();
}
```

```ts
// pages/tasks-page.ts: smart
@Component({
  selector: 'app-tasks-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [TaskList, TaskFilters],
  template: `
    <app-task-filters [filter]="store.filter()" (filterChange)="store.setFilter($event)" />
    <app-task-list [tasks]="store.visible()" (toggled)="store.toggle($event)" (removed)="store.remove($event)" />
  `,
})
export class TasksPage {
  protected readonly store = inject(TaskStore);
}
```

Heuristic: if a component imports `HttpClient`, `Router`, or a store, it is smart. Keep the count of smart components low; push logic to services and keep UI pieces reusable and cheap to render. Do not over-split: a three-line wrapper component that only forwards inputs is noise.

---

## 5. The Container Pattern and the Facade Pattern

### Container pattern

A container owns data loading and state and composes presentational children; a **routed page** is the usual container. Variation: **layout containers** (shell with sidenav) and **feature containers** (orchestrate forms + lists).

### Facade pattern

A **facade** is a service that gives components a small, task-oriented API over several lower-level services (API, store, router, notifications). Components then inject one facade rather than five services.

```
Component  ->  TaskFacade  ->  TaskApi (HTTP)
                          ->  TaskStore (state)
                          ->  NotificationService
                          ->  Router
```

```ts
@Injectable({ providedIn: 'root' })
export class TaskFacade {
  private api = inject(TaskApi);
  private store = inject(TaskStore);
  private notify = inject(NotificationService);

  // read model
  readonly tasks = this.store.visible;
  readonly loading = this.store.loading;

  // commands
  async load() {
    this.store.setLoading(true);
    try { this.store.setAll(await firstValueFrom(this.api.list())); }
    catch (e) { this.notify.error('Could not load tasks'); }
    finally { this.store.setLoading(false); }
  }

  async create(input: NewTask) {
    const created = await firstValueFrom(this.api.create(input));
    this.store.add(created);
    this.notify.success('Task created');
  }
}
```

When to use a facade: several components of a feature share the same orchestration, or you want to swap the state library behind the facade without touching components. When not: simple CRUD where a single store service already offers the right API; an extra layer then only adds indirection. A facade should not become a **god service** (section 12).

---

## 6. Designing Services

1. **Single responsibility.** Split by role:
   - **API service** (`TaskApi`): HTTP only, returns typed DTOs/Observables, no state.
   - **Store/state service** (`TaskStore`): signals, selectors, updates, no HTTP.
   - **Facade/orchestrator**: wires them.
   - **Utility/domain**: pure functions, no DI when possible.
2. `providedIn: 'root'` for app-wide singletons; component-level `providers` for per-instance state (a form wizard store); route `providers` for feature-scoped state.
3. Expose **readonly signals**, keep writers private:

```ts
@Injectable({ providedIn: 'root' })
export class TaskStore {
  private readonly _tasks = signal<readonly Task[]>([]);
  private readonly _filter = signal<TaskFilter>('all');

  readonly tasks = this._tasks.asReadonly();
  readonly filter = this._filter.asReadonly();
  readonly visible = computed(() => {
    const f = this._filter();
    return f === 'all' ? this._tasks() : this._tasks().filter(t => (f === 'done') === t.done);
  });
  readonly openCount = computed(() => this._tasks().filter(t => !t.done).length);

  setAll(tasks: readonly Task[]) { this._tasks.set(tasks); }
  add(t: Task) { this._tasks.update(l => [...l, t]); }
  toggle(id: string) { this._tasks.update(l => l.map(t => (t.id === id ? { ...t, done: !t.done } : t))); }
  setFilter(f: TaskFilter) { this._filter.set(f); }
}
```

4. Immutable updates (new references) so OnPush and signal equality work.
5. No services depending on components or the DOM; use tokens (`DOCUMENT`, custom `WINDOW`).
6. Services must not hold per-request mutable state in SSR: a singleton on the server is shared across requests. Use request-scoped providers or keep state keyed by request.
7. Constructor logic should be minimal; heavy initialisation goes to `provideAppInitializer` or an explicit `load()`.
8. Name by responsibility, not by technology (`TaskApi`, not `HttpTaskService`).

---

## 7. API Layer Design

Layers:

```
Component  ->  Facade/Store  ->  Api service  ->  HttpClient  ->  interceptors  ->  server
                                   |
                              mappers (DTO <-> domain)
```

```ts
// core/http/api-config.ts
export const API_URL = new InjectionToken<string>('API_URL');

// features/tasks/data-access/task.api.ts
@Injectable({ providedIn: 'root' })
export class TaskApi {
  private http = inject(HttpClient);
  private base = `${inject(API_URL)}/tasks`;

  list(params?: { q?: string; done?: boolean }): Observable<Task[]> {
    let httpParams = new HttpParams();
    if (params?.q) httpParams = httpParams.set('q', params.q);
    if (params?.done !== undefined) httpParams = httpParams.set('done', params.done);
    return this.http.get<TaskDto[]>(this.base, { params: httpParams }).pipe(map(dtos => dtos.map(toTask)));
  }

  get(id: string) { return this.http.get<TaskDto>(`${this.base}/${id}`).pipe(map(toTask)); }
  create(t: NewTask) { return this.http.post<TaskDto>(this.base, toCreateDto(t)).pipe(map(toTask)); }
  update(id: string, patch: Partial<NewTask>) { return this.http.patch<TaskDto>(`${this.base}/${id}`, patch).pipe(map(toTask)); }
  remove(id: string) { return this.http.delete<void>(`${this.base}/${id}`); }
}
```

Design principles:

- **One place** knows URLs and wire formats. Components never see `HttpClient`.
- Base URL from config, not hard-coded or environment imports scattered through code.
- Cross-cutting concerns in **interceptors**: auth header, base URL prefix, retry with backoff for idempotent calls, error mapping, loading indicators, caching, correlation id.
- Return Observables from API classes (cancellation, `switchMap`); convert to signals/promises at the edge (`toSignal`, `firstValueFrom`, `httpResource`).
- Model pagination, filtering and sorting as typed query objects, and the response as a typed envelope:

```ts
export interface Page<T> { items: T[]; total: number; page: number; pageSize: number }
```

- Idempotency and retry: retry only GET/PUT/DELETE and only network or 5xx, never blindly POST.
- Cancel stale requests (`switchMap`, `takeUntilDestroyed`, or `resource` aborts).
- Consider generating the client from OpenAPI (`openapi-generator`, `orval`, `ng-openapi-gen`) so DTO types cannot drift from the backend.

---

## 8. Typing API Models and DTO Mapping

Separate the **wire format (DTO)** from the **domain model** used in the UI. The backend may return snake_case, strings for dates, nullable fields and numeric status codes; your UI wants camelCase, `Date`, discriminated unions.

```ts
// task.dto.ts: exactly what the API sends/accepts
export interface TaskDto {
  id: string;
  title: string;
  description: string | null;
  due_date: string | null;        // ISO string
  status: 'open' | 'done';
  created_at: string;
}

// task.model.ts: what the app uses
export interface Task {
  readonly id: string;
  readonly title: string;
  readonly description: string;     // never null in UI
  readonly dueDate: Date | null;
  readonly done: boolean;
  readonly createdAt: Date;
}

// task.mapper.ts
export const toTask = (d: TaskDto): Task => ({
  id: d.id,
  title: d.title,
  description: d.description ?? '',
  dueDate: d.due_date ? new Date(d.due_date) : null,
  done: d.status === 'done',
  createdAt: new Date(d.created_at),
});

export const toCreateDto = (t: NewTask): Omit<TaskDto, 'id' | 'created_at'> => ({
  title: t.title,
  description: t.description || null,
  due_date: t.dueDate ? t.dueDate.toISOString() : null,
  status: 'open',
});
```

Why map: backend changes touch **one file**, not every template; you get real `Date` objects; invalid states become unrepresentable.

Type-safety techniques:

| Technique | Example |
|---|---|
| `readonly` + immutable updates | `readonly tasks: readonly Task[]` |
| Union types instead of enums/strings | `type Status = 'open' \| 'done'` |
| Discriminated unions for async state | `{ status: 'loading' } \| { status: 'error'; error: string } \| { status: 'ok'; data: T }` |
| Utility types | `Omit<Task, 'id'>`, `Partial<NewTask>`, `Pick` |
| Branded IDs | `type TaskId = string & { __brand: 'TaskId' }` |
| Runtime validation at the boundary | Zod/Valibot parse of API responses for untrusted backends |
| Generated types | OpenAPI codegen |
| `unknown` over `any` | Narrow with guards |
| `strict`, `noImplicitAny`, `noUncheckedIndexedAccess` | In `tsconfig.json` |

TypeScript types disappear at runtime: `http.get<TaskDto[]>` does **not** validate anything; it only asserts. Validate if the server is not fully trusted.

---

## 9. Environment and Config Management

Three kinds of configuration:

1. **Build-time** (differs per build): production flag, feature switches compiled in. Use file replacement environments or build configurations.
2. **Deploy-time / runtime**: API URL, auth authority, analytics keys. The **same build artifact** should run in dev, staging and prod; load config at startup.
3. **Secrets**: never in the frontend bundle. Anything shipped to the browser is public.

### Build-time environments

```bash
ng generate environments      # creates src/environments/environment.ts and environment.development.ts
```

```ts
// environment.ts (production default)
export const environment = { production: true, apiUrl: '/api' };
```

`angular.json` `fileReplacements` swaps `environment.ts` for `environment.development.ts` in the development configuration. Use sparingly: baking URLs into the build means one build per environment.

### Runtime config (build once, deploy many)

```ts
// public/config.json (served by the host, changed per environment without rebuilding)
{ "apiUrl": "https://api.example.com", "sentryDsn": "", "features": { "newDashboard": false } }
```

```ts
export interface AppConfig { apiUrl: string; features: Record<string, boolean> }
export const APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');

@Injectable({ providedIn: 'root' })
export class ConfigService {
  private cfg?: AppConfig;
  async load() {
    this.cfg = await (await fetch('/config.json', { cache: 'no-store' })).json();
  }
  get value(): AppConfig {
    if (!this.cfg) throw new Error('Config not loaded');
    return this.cfg;
  }
}

// app.config.ts
providers: [
  provideAppInitializer(() => inject(ConfigService).load()),
  { provide: API_URL, useFactory: () => inject(ConfigService).value.apiUrl },
]
```

`provideAppInitializer` (v19+; earlier `APP_INITIALIZER`) blocks bootstrap until the promise resolves, so every later `inject(API_URL)` sees the loaded value. Do not do this for slow endpoints: it delays first render.

Rules: validate config at load; type it; never read `environment.*` directly in deep code, expose it through a token so tests can override it; mark secrets as server-side only.

---

## 10. Error Handling Strategy and Logging

Layers of defence:

| Layer | Handles | Mechanism |
|---|---|---|
| Component/service | Expected, recoverable (validation, "not found") | `catchError`, try/catch, error state in the store |
| HTTP interceptor | Cross-cutting HTTP concerns (401 redirect, retry, mapping to `AppError`) | `HttpInterceptorFn` |
| Router | Failed navigation, guards | `withNavigationErrorHandler`, redirect pages |
| Global `ErrorHandler` | Anything unexpected | `ErrorHandler` + `provideBrowserGlobalErrorListeners()` |
| Error boundary UI | Show fallback instead of a blank page | Shell shows an error state from a signal |

Practice:

- Distinguish **expected errors** (part of the domain; show inline) from **bugs** (log and show a generic message).
- Model async state explicitly instead of throwing into the template:

```ts
type Loadable<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'loaded'; data: T }
  | { status: 'error'; message: string };
```

- Normalise errors into one `AppError` shape with a user-safe `message`, a machine `code`, and the original error for logs.
- Always rethrow in interceptors after side effects so callers can react.
- Never swallow errors silently (`catchError(() => EMPTY)` without logging).
- Do not leak stack traces or server messages to users.

### Logging

```ts
export abstract class LogSink { abstract write(level: LogLevel, message: string, ctx?: unknown): void }

@Injectable({ providedIn: 'root' })
export class Logger {
  private sinks = inject(LOG_SINKS, { optional: true }) ?? [];
  private level = inject(LOG_LEVEL, { optional: true }) ?? 'warn';

  debug(msg: string, ctx?: unknown) { this.emit('debug', msg, ctx); }
  info(msg: string, ctx?: unknown) { this.emit('info', msg, ctx); }
  warn(msg: string, ctx?: unknown) { this.emit('warn', msg, ctx); }
  error(msg: string, ctx?: unknown) { this.emit('error', msg, ctx); }

  private emit(level: LogLevel, msg: string, ctx?: unknown) {
    if (rank[level] < rank[this.level]) return;
    this.sinks.forEach(s => s.write(level, msg, ctx));
  }
}
```

- Inject the logger; do not scatter `console.log`. Lint with `no-console` (allow `warn`/`error`).
- Production sinks: Sentry, Application Insights, Datadog, or your backend; attach release/version, user id (not PII), route, correlation id.
- Strip debug logs in production through log level config.

---

## 11. DRY and Reuse

Reuse in Angular, from lightest to heaviest. Reach for the lightest tool that works:

| Need | Tool |
|---|---|
| Repeated logic (pure) | Plain function in `util/` |
| Repeated template formatting | Pure pipe |
| Repeated behaviour on elements | Attribute directive (or `hostDirectives`) |
| Repeated markup with inputs | Presentational component |
| Repeated markup, variable pieces | `ng-content` slots or `ng-template` + `ngTemplateOutlet` |
| Repeated stateful logic | Injectable service (per-component via `providers`) |
| Repeated stateful signal logic | Function returning signals (a "composable"): `function useDebounced<T>(src: Signal<T>, ms: number) { ... }` |
| Cross-cutting HTTP | Interceptor |
| Cross-cutting route rules | Guard/resolver function factory |
| Shared validation | Validator functions / `ValidatorFn` factories |
| Shared host behaviour | `hostDirectives: [Tooltip]` |

```ts
// guard factory: one function, many roles
export const hasRole = (role: Role): CanActivateFn => () =>
  inject(AuthService).roles().includes(role) || inject(Router).createUrlTree(['/forbidden']);

{ path: 'admin', canActivate: [hasRole('admin')], loadChildren: () => import('./admin/admin.routes') }
```

```ts
// reusable validator
export const sameAs = (other: string): ValidatorFn => group =>
  group.get(other)?.value === group.value ? null : { sameAs: true };
```

Prefer **composition over inheritance**: base component classes make templates and DI fragile. Reuse via small services/directives instead. Do not abstract until the third occurrence (rule of three): a wrong abstraction costs more than duplication. Duplicated **knowledge** (business rules, URLs, constants) is the real DRY violation.

---

## 12. Anti-Patterns to Avoid

| Anti-pattern | Why it hurts | Do this instead |
|---|---|---|
| **Logic in templates** (`{{ items.filter(...).length }}`, method calls) | Re-runs every change detection, hard to test | `computed()`, pure pipe, precomputed field |
| **`subscribe` inside `subscribe`** | Leaks, race conditions, no cancellation | `switchMap`/`concatMap`/`mergeMap`, `forkJoin`, `combineLatest` |
| **Manual `subscribe` without cleanup** | Memory leaks | `async` pipe, `toSignal`, `takeUntilDestroyed()` |
| **God service** (one `DataService` with 60 methods) | Untestable, coupled | Split API/store/facade by feature |
| **Direct DOM access** (`document.querySelector`, `nativeElement.innerHTML`) | Breaks SSR, XSS risk, bypasses Angular | Bindings, `Renderer2`, `afterNextRender`, `DomSanitizer` rules |
| **`any`** | Loses type safety | Real types, `unknown` + narrowing, generics |
| **Mutating state** (`items.push`) | OnPush/pure pipes/signals miss changes | Immutable updates |
| **Missing/`$index` `track`** on dynamic lists | DOM churn, lost input state | `track item.id` |
| **Giant components** (1000-line `.ts`) | Hard to reason about | Split smart/dumb, extract services |
| **Business logic in components** | Not reusable, hard to test | Move to services/pure functions |
| **Shared mutable singletons** | Hidden coupling | Scoped providers, readonly signals |
| **Cross-feature imports** | Spaghetti dependencies | Shared lib or events/router state |
| **`ngOnChanges` with giant switch** | Hard to follow | Signal inputs + `computed` |
| **Effects that set signals** (state sync via `effect`) | Loops and glitches | `computed`/`linkedSignal` for derived state |
| **Barrel files everywhere** | Circular imports, slow builds | Targeted public APIs per lib/feature only |
| **Using `ngClass`/`ngStyle` for single values** | Extra directive | `[class.x]`, `[style.x]` |
| **Template-driven + reactive forms mixed** | Confusion | Choose one per form |
| **Hard-coded URLs/strings** | Duplication | Tokens, constants, generated clients |
| **Ignoring `strict`** | Latent bugs | Enable strict TS and `strictTemplates` |
| **Premature NgRx** | Boilerplate for little gain | Signals + service store first |

```ts
// ANTI: nested subscribe
this.route.params.subscribe(p => {
  this.api.get(p['id']).subscribe(u => { this.user = u; });
});

// BETTER
user = toSignal(
  this.route.paramMap.pipe(map(p => p.get('id')!), switchMap(id => this.api.get(id))),
);
// or with router input binding: id = input.required<string>() and resource({ params: () => this.id(), loader: ... })
```

---

## 13. Scalability: Libraries, Boundaries and Monorepos

How growth hurts: build time, merge conflicts, accidental coupling, slow tests, unclear ownership. Counter-measures:

1. **Lazy-load by route** (`loadComponent`/`loadChildren`) so bundle size does not grow with features.
2. **Enforce boundaries**: ESLint (`@nx/enforce-module-boundaries`, or `eslint-plugin-boundaries`, or `no-restricted-imports`) so `features/a` cannot import `features/b`.
3. **Extract libraries** once reuse is real: `ui`, `util`, `data-access`. In Nx, only affected projects build and test (`nx affected`), plus remote caching.
4. **Code ownership**: `CODEOWNERS` per folder.
5. **Stable public APIs**: each lib exports via an `index.ts`; internals are private.
6. **Design system** as its own library (tokens, components, Storybook).
7. **Strong typing and contracts** between teams (OpenAPI, shared model lib).
8. **Incremental adoption of tech**: schematics and lint rules for migrations (see `23-angular-ngmodules-and-legacy-migration.md`).
9. **Micro-frontends** only when team autonomy needs independent deploys (see `24-angular-advanced-topics.md`).
10. **CI**: lint, unit tests, build, bundle-size budgets (`angular.json` `budgets`), e2e smoke, visual regression, dependency audit.

Bundle budgets catch regressions:

```json
"budgets": [
  { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" },
  { "type": "anyComponentStyle", "maximumWarning": "4kB", "maximumError": "8kB" }
]
```

---

## 14. Accessibility and Performance Checklist

### Accessibility (a11y)

- [ ] Use semantic HTML (`button`, `nav`, `main`, `ul`, `label`), not clickable `div`s.
- [ ] Every form control has a visible `<label>` or `aria-label`; errors linked with `aria-describedby`; `aria-invalid` bound to state.
- [ ] Keyboard: all interactions reachable and operable; visible focus; logical tab order; no keyboard traps.
- [ ] Route changes: move focus to the new page heading or announce via live region (the router does not do this for you by default; `CDK LiveAnnouncer` helps).
- [ ] Dialogs trap focus and restore it (`MatDialog`/CDK handle it); `Escape` closes.
- [ ] Colour contrast AA; do not use colour alone to convey meaning.
- [ ] Images have `alt`; decorative ones `alt=""`.
- [ ] Respect `prefers-reduced-motion` in animations.
- [ ] `[attr.aria-*]` bindings use `attr.`, not property binding.
- [ ] Test with axe (DevTools, `jest-axe`, Playwright axe), Lighthouse, and a screen reader.
- [ ] Lint with `@angular-eslint/template` accessibility rules (`click-events-have-key-events`, `interactive-supports-focus`, `alt-text`, `label-has-associated-control`).

See `20-angular-i18n-and-accessibility.md` for depth.

### Performance

- [ ] OnPush (or zoneless + signals) for all components.
- [ ] `@for` with stable `track`; virtual scrolling (`cdk-virtual-scroll-viewport`) for long lists.
- [ ] Lazy-load routes; `@defer` below-the-fold or heavy widgets.
- [ ] No method calls or heavy getters in templates; use `computed`/pure pipes.
- [ ] `NgOptimizedImage` for images (`ngSrc`, `width`/`height`, `priority` for LCP).
- [ ] SSR/hydration where SEO or first paint matters; incremental hydration for big pages.
- [ ] Tree-shakable imports (import specific Material/RxJS operators, avoid whole libraries like all of lodash).
- [ ] Bundle budgets and `ng build --stats-json` analysis.
- [ ] Debounce inputs, cancel stale requests, cache GETs, avoid refetch on every navigation.
- [ ] Unsubscribe/cleanup (`DestroyRef`, `takeUntilDestroyed`).
- [ ] Preload strategies for likely next routes.
- [ ] Measure Web Vitals (LCP, INP, CLS), profile with Angular DevTools.

See `15-angular-performance-optimization.md`.

---

## 15. Linting, Formatting and Commit Conventions

### ESLint

Angular CLI no longer ships TSLint (retired); use **angular-eslint** (`ng add angular-eslint`, which creates `eslint.config.js` flat config).

```js
// eslint.config.js (shape; check generated file for your version)
import tseslint from 'typescript-eslint';
import angular from 'angular-eslint';

export default tseslint.config(
  {
    files: ['**/*.ts'],
    extends: [
      ...tseslint.configs.recommended,
      ...tseslint.configs.stylistic,
      ...angular.configs.tsRecommended,
    ],
    processor: angular.processInlineTemplates,
    rules: {
      '@angular-eslint/directive-selector': ['error', { type: 'attribute', prefix: 'app', style: 'camelCase' }],
      '@angular-eslint/component-selector': ['error', { type: 'element', prefix: 'app', style: 'kebab-case' }],
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/explicit-member-accessibility': ['error', { accessibility: 'no-public' }],
      'no-console': ['warn', { allow: ['warn', 'error'] }],
      'rxjs/no-nested-subscribe': 'error',          // with eslint-plugin-rxjs
    },
  },
  {
    files: ['**/*.html'],
    extends: [...angular.configs.templateRecommended, ...angular.configs.templateAccessibility],
    rules: { '@angular-eslint/template/no-call-expression': 'warn' },
  },
);
```

Useful rule families: `prefer-standalone`, `prefer-on-push-component-change-detection`, `prefer-inject`, `prefer-signals` and `prefer-output-readonly` (availability varies by version), `no-empty-lifecycle-method`, `use-lifecycle-interface`, `template/prefer-control-flow`, `template/no-negated-async`, `template/eqeqeq`.

### Formatting

Prettier for TS/HTML/SCSS, with `.editorconfig`; do not lint formatting with ESLint (avoid conflicts).

### Git hooks and CI

`husky` + `lint-staged`: run ESLint and Prettier on staged files; run `tsc --noEmit`/affected tests in pre-push; heavier checks in CI.

### Commit conventions

**Conventional Commits** gives readable history, automated changelogs and semantic versioning:

```
<type>(<scope>): <summary in imperative mood>

[optional body: what and why]

[optional footer: BREAKING CHANGE: ..., Closes #123]
```

| Type | Use |
|---|---|
| `feat` | New feature (minor release) |
| `fix` | Bug fix (patch) |
| `refactor`, `perf`, `style` | Non-behavioural changes |
| `test`, `docs`, `build`, `ci`, `chore` | Supporting |
| `!` or `BREAKING CHANGE:` | Major release |

Examples: `feat(tasks): add due date filter`, `fix(auth): refresh token on 401`. Enforce with `commitlint` in a `commit-msg` hook. The Angular repo itself uses this style with scopes like `core`, `router`, `forms`.

Branching: short-lived branches, small PRs, squash merge with a conventional title.

---

## 16. Documentation and Storybook

What to document:

| Where | What |
|---|---|
| `README.md` | Setup, scripts, architecture overview, how to run tests/build/deploy |
| `docs/adr/NNNN-title.md` | **Architecture Decision Records**: context, decision, consequences (why signals store over NgRx, etc.) |
| TSDoc comments | Public APIs of shared libs and components (`/** ... */` on inputs/outputs) |
| `CONTRIBUTING.md` | Branching, commit style, review process |
| Compodoc | Generates browsable docs from code: `npx compodoc -p tsconfig.json` |
| Storybook | Interactive component catalogue and visual tests |

TSDoc on inputs shows in editors and Storybook docs:

```ts
/** Task to display. Required. */
readonly task = input.required<Task>();
/** Emits the task id when the checkbox is toggled. */
readonly toggle = output<string>();
```

### Storybook

```bash
npx storybook@latest init       # detects Angular and sets up
```

```ts
// task-card.stories.ts
import type { Meta, StoryObj } from '@storybook/angular';
import { TaskCard } from './task-card';

const meta: Meta<TaskCard> = {
  title: 'UI/TaskCard',
  component: TaskCard,
  tags: ['autodocs'],
  args: { task: { id: '1', title: 'Write notes', done: false } as Task },
};
export default meta;
type Story = StoryObj<TaskCard>;

export const Open: Story = {};
export const Done: Story = { args: { task: { id: '2', title: 'Ship', done: true } as Task } };
```

Benefits: build and review presentational components in isolation (this is why they are input/output-only), living documentation for a design system, visual regression testing (Chromatic, Playwright), accessibility checks via the a11y addon, and interaction tests. Stories for smart components require mocking providers (`applicationConfig({ providers: [...] })` decorator).

---

## 17. Feature Flags

Feature flags let you ship code dark, roll out gradually, A/B test, and kill misbehaving features without redeploying.

```ts
@Injectable({ providedIn: 'root' })
export class FeatureFlags {
  private flags = signal<Record<string, boolean>>({});

  async load() {                 // from runtime config, a flag service (LaunchDarkly, Unleash, GrowthBook) or your API
    this.flags.set(await firstValueFrom(inject(HttpClient).get<Record<string, boolean>>('/api/flags')));
  }
  isEnabled(name: string): Signal<boolean> { return computed(() => this.flags()[name] ?? false); }
}
```

Use in routes (guard), templates and logic:

```ts
export const featureGuard = (flag: string): CanMatchFn => () => inject(FeatureFlags).isEnabled(flag)();

{ path: 'beta', canMatch: [featureGuard('newDashboard')], loadChildren: () => import('./beta/beta.routes') }
```

```ts
@Directive({ selector: '[appFeature]' })
export class FeatureDirective {
  private tpl = inject(TemplateRef);
  private vcr = inject(ViewContainerRef);
  private flags = inject(FeatureFlags);
  appFeature = input.required<string>();

  constructor() {
    effect(() => {
      this.vcr.clear();
      if (this.flags.isEnabled(this.appFeature())()) this.vcr.createEmbeddedView(this.tpl);
    });
  }
}
```

```html
<app-new-widget *appFeature="'newWidget'" />
```

Practices: default to off; load flags before first render when they affect routes (`provideAppInitializer`); keep flag names in a typed union; **delete flags** after rollout (flag debt); remember frontend flags are visible to users, so never use them for security (enforce on the server); `canMatch` keeps unreleased lazy chunks from loading.

---

## 18. Code Review Checklist

**Correctness and design**
- [ ] Does it do what the ticket says; edge cases (empty, error, loading, offline)?
- [ ] Right layer for the logic (component vs service vs util)?
- [ ] Smart vs presentational split respected; no cross-feature imports?
- [ ] State is immutable; signals read-only outside the store?

**Angular specifics**
- [ ] Standalone, OnPush, signal inputs/outputs; `inject()` used.
- [ ] `@for` has meaningful `track`; no method calls in templates.
- [ ] Subscriptions cleaned up (`async`, `toSignal`, `takeUntilDestroyed`); no nested subscribes.
- [ ] No direct DOM access; SSR-safe (no raw `window`/`document`).
- [ ] Forms: validation, error messages, disabled while submitting.
- [ ] Routes lazy-loaded; guards are functions; titles set.
- [ ] Interceptors and error handling follow the project strategy.

**Types and quality**
- [ ] No `any`, no `!` without justification, DTO mapped to model.
- [ ] Naming follows conventions; files small and cohesive.
- [ ] No dead code, console logs, commented-out blocks, or leftover TODOs without tickets.

**Tests**
- [ ] New behaviour covered (unit for logic, component tests for UI states, e2e for critical flow).
- [ ] Tests assert behaviour, not implementation details; no flaky timers.

**Non-functional**
- [ ] Accessible (labels, keyboard, contrast); i18n-ready strings if the app is localised.
- [ ] Performance: bundle impact, large lists, images.
- [ ] Security: no `bypassSecurityTrust*` without review, no secrets, auth on the server.
- [ ] Docs/ADR/changelog updated; conventional commit title.

---

## Quick Cheat Sheet

| Topic | Rule |
|---|---|
| Structure | Group by feature; `core` (once), `shared` (dumb, generic), `features/*` (no cross-imports) |
| Components | Standalone + OnPush + signals; smart pages, dumb UI |
| Services | API (HTTP), store (signals), facade (orchestration); `providedIn: 'root'` by default |
| Models | DTO at the edge, mapper to domain model, readonly types |
| Config | Build once, runtime `config.json` via `provideAppInitializer`; no secrets in bundle |
| Errors | Expected -> inline state; HTTP -> interceptor; unexpected -> `ErrorHandler` + logger |
| Naming | Kebab-case files, PascalCase classes, `app-` prefix, `is/has` booleans, `$` observables |
| Avoid | Template logic, nested subscribe, god services, DOM access, `any`, mutation |
| Lint | angular-eslint + Prettier + husky/lint-staged + commitlint |
| Commits | Conventional Commits (`feat(scope): ...`) |
| Docs | README, ADRs, TSDoc, Storybook |
| Flags | Typed, default off, `canMatch` for routes, remove after rollout |
| Scale | Lazy routes, libs with enforced boundaries, budgets, `affected` CI |

---

## Practice Questions

**1. Why do style guides recommend "group by feature" over "group by type"?**

<details><summary>Answer</summary>

Everything related to one feature lives together, so changes touch one folder, features can be lazy-loaded and owned by a team, and dependencies are visible. Type-based folders scatter one feature across many directories and encourage coupling.

</details>

**2. What distinguishes a smart component from a presentational one, and why does it matter?**

<details><summary>Answer</summary>

A smart (container/page) component talks to services, stores and the router; a presentational component only receives `input()`s and emits `output()`s. Presentational components are reusable, cheap with OnPush, trivial to test and to put in Storybook, so you keep as much UI as possible presentational.

</details>

**3. When is a facade worthwhile and when is it overhead?**

<details><summary>Answer</summary>

Worthwhile when several components need the same orchestration across API, store, router and notifications, or when you want to hide a state library behind a stable API. Overhead when a single store service already exposes the needed API; the facade then just forwards calls.

</details>

**4. Why map DTOs to domain models?**

<details><summary>Answer</summary>

It isolates the UI from wire-format details (snake_case, string dates, nulls), so backend changes touch one mapper, templates get proper types like `Date`, and invalid states can be excluded. Generic `http.get<T>()` only asserts the type; it does not validate.

</details>

**5. How do you build once and deploy to many environments with different API URLs?**

<details><summary>Answer</summary>

Load a `config.json` at startup (served by the host) in `provideAppInitializer`, expose values through an `InjectionToken`, and avoid baking URLs into `environment.ts`. Secrets must never be in the frontend config because it is public.

</details>

**6. Rewrite nested subscribes that fetch a user by route id.**

<details><summary>Answer</summary>

Use a flattening operator: `route.paramMap.pipe(map(p => p.get('id')!), switchMap(id => api.get(id)))` and convert with `toSignal` or the `async` pipe. `switchMap` also cancels the previous request, and cleanup is automatic.

</details>

**7. What is wrong with `{{ getVisible().length }}` in a template?**

<details><summary>Answer</summary>

The method runs on every change detection pass and may allocate a new array each time, wasting work and confusing OnPush/pure pipes. Use `computed(() => this.visible().length)` or precompute the value.

</details>

**8. How can you prevent one feature from importing another?**

<details><summary>Answer</summary>

Enforce module boundaries with lint rules (`@nx/enforce-module-boundaries`, `eslint-plugin-boundaries`, or `no-restricted-imports`) and organise code into libraries with tags and public `index.ts` APIs. Shared code moves to `shared` or a dedicated lib.

</details>

**9. Why should feature flags not be used for security?**

<details><summary>Answer</summary>

Flags and all frontend code are visible and modifiable in the browser. They control UX and rollout only; authorization must be enforced by the server.

</details>

**10. What does Conventional Commits give a team, and what does the `!`/BREAKING CHANGE footer mean?**

<details><summary>Answer</summary>

A consistent, parsable history that drives automated changelogs and semantic versioning (`feat` -> minor, `fix` -> patch). `!` after the type/scope or a `BREAKING CHANGE:` footer signals an incompatible change and triggers a major version bump. Enforce with `commitlint` and a commit-msg hook.

</details>
