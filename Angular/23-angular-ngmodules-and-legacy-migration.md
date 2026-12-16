# Angular NgModules and Legacy Migration

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why NgModules Existed](#1-why-ngmodules-existed)
2. [Anatomy of an NgModule](#2-anatomy-of-an-ngmodule)
3. [Compilation Scope: Declarations, Imports and Exports](#3-compilation-scope-declarations-imports-and-exports)
4. [Bootstrapping an NgModule Application](#4-bootstrapping-an-ngmodule-application)
5. [Feature, Shared and Core Modules](#5-feature-shared-and-core-modules)
6. [Providers, forRoot and forChild](#6-providers-forroot-and-forchild)
7. [Lazy-Loaded Modules](#7-lazy-loaded-modules)
8. [NgModules vs Standalone: Mapping and Interop](#8-ngmodules-vs-standalone-mapping-and-interop)
9. [Migrating to Standalone with the Schematic](#9-migrating-to-standalone-with-the-schematic)
10. [Template Migrations: Control Flow and Self-Closing Tags](#10-template-migrations-control-flow-and-self-closing-tags)
11. [Migrating to inject() and the Signal APIs](#11-migrating-to-inject-and-the-signal-apis)
12. [Class-Based Guards, Resolvers and Interceptors to Functional](#12-class-based-guards-resolvers-and-interceptors-to-functional)
13. [Legacy Modules to Provider Functions](#13-legacy-modules-to-provider-functions)
14. [RxJS to Signals](#14-rxjs-to-signals)
15. [Zone.js to Zoneless](#15-zonejs-to-zoneless)
16. [AngularJS vs Angular](#16-angularjs-vs-angular)
17. [Upgrading Versions with ng update](#17-upgrading-versions-with-ng-update)
18. [Reading Old Codebases](#18-reading-old-codebases)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Why NgModules Existed

Before Angular 14, every component, directive and pipe had to belong to exactly one **NgModule**. The module told the template compiler two things: which other building blocks the template may use, and which injectors get which providers. Angular could not look at a component alone and know that `<mat-button>` or `*ngIf` was valid, so the module was the "scope" that made templates resolvable.

```
Old world                                   Modern world
---------                                   ------------
AppModule                                   bootstrapApplication(App, appConfig)
 |- declarations: [A, B, C]                  App            imports: [RouterOutlet, ...]
 |- imports: [BrowserModule, Http...]        B              imports: [DatePipe, ...]
 |- providers: [...]                         C              imports: [B]
 |- bootstrap: [AppComponent]                providers -> appConfig / route providers
```

Timeline (approximate, verify against the release notes for your exact version):

| Version | Milestone |
|---|---|
| 14 | Standalone components, directives, pipes introduced (developer preview) |
| 15 | Standalone APIs stable, functional guards, `provideRouter`, `provideHttpClient` |
| 16 | Signals preview, `inject()` everywhere, required inputs |
| 17 | New control flow (`@if`, `@for`), `@defer`, standalone becomes the default in `ng new` |
| 19 | `standalone: true` is the default; NgModule-declared classes need `standalone: false` |
| 20 | `NgIf`, `NgFor`, `NgSwitch` deprecated in favour of control flow; zoneless in developer preview then stable (20.2) |
| 21 | New projects are zoneless by default, Vitest is the default test runner |

NgModules are **not removed**. Millions of lines of production code still use them, Angular Material and many libraries still publish modules (usually alongside standalone exports), and you will read them for years. But all new code should be standalone.

---

## 2. Anatomy of an NgModule

```ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ReactiveFormsModule } from '@angular/forms';

@NgModule({
  declarations: [ProductListComponent, ProductCardComponent, PricePipe, HighlightDirective],
  imports: [CommonModule, ReactiveFormsModule, SharedModule],
  exports: [ProductCardComponent],
  providers: [ProductService],
  bootstrap: [],                // only the root module sets this
  schemas: [],                  // CUSTOM_ELEMENTS_SCHEMA / NO_ERRORS_SCHEMA
})
export class ProductsModule {}
```

| Property | Meaning |
|---|---|
| `declarations` | Components, directives and pipes that **belong** to this module. A class can be declared in exactly one module. |
| `imports` | Other NgModules (or standalone components/directives/pipes) whose **exported** things this module's templates may use. |
| `exports` | Subset of declarations and imported modules that **importers** of this module may use. |
| `providers` | Services registered in the module's injector (the root injector for eagerly imported modules). |
| `bootstrap` | Root component(s) to create on startup. Only in the root module. |
| `schemas` | Relax template element/property checking (see below). |
| `id` | Rarely used registration id. |

Removed or obsolete: `entryComponents` (needed before Ivy, v9; removed later). Components no longer have to be listed anywhere to be created dynamically.

### Schemas

```ts
@NgModule({
  declarations: [ChartHostComponent],
  schemas: [CUSTOM_ELEMENTS_SCHEMA], // allows <my-web-component some-prop="x"> with a dash in the tag
})
export class ChartModule {}
```

- `CUSTOM_ELEMENTS_SCHEMA`: any element with a dash and any property is allowed (for Web Components).
- `NO_ERRORS_SCHEMA`: disables **all** element/property checks. Dangerous; it hides typos. Common in old tests to avoid importing child components. Prefer importing the real dependencies or using a stub component.

---

## 3. Compilation Scope: Declarations, Imports and Exports

The key idea: **a template can only use what is in its declaring module's compilation scope.** That scope = the module's own declarations + everything exported by modules it imports.

```
                  SharedModule
                  declarations: [ButtonComponent, PricePipe]
                  exports:      [ButtonComponent, PricePipe, CommonModule]
                        ^
                        | imports
        +---------------+----------------+
   ProductsModule                    OrdersModule
   (can use <app-button>, | price)   (same)
```

Rules to memorise:

1. Imports are **not transitive**. If `A` imports `B` and `B` imports `C`, `A` cannot use `C`'s components unless `B` **exports** `C`.
2. A module can **re-export** a module it imports: `exports: [CommonModule, FormsModule]`.
3. A declared class not exported is private to its module.
4. Declaring one class in two modules is a compile error ("is declared in 2 modules").
5. Services (`providers`) do not follow compile-scope rules; they follow injector rules (section 6).

### The classic errors

```
'app-card' is not a known element:
  1. If 'app-card' is an Angular component, then verify that it is part of this module.
  2. If it is a standalone component, add it to the 'imports'.
```

Causes: the component is not declared anywhere, it is declared in a module you did not import, or it is declared but not exported.

```
Can't bind to 'ngModel' since it isn't a known property of 'input'.
```

Cause: `FormsModule` not imported into the module (or standalone component) that owns the template.

```
No pipe found with name 'async'.
```

Cause: `CommonModule` (or `AsyncPipe` for standalone) missing. `BrowserModule` re-exports `CommonModule` for the root module, but **feature modules need `CommonModule`**.

---

## 4. Bootstrapping an NgModule Application

```ts
// main.ts (legacy)
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';

platformBrowserDynamic()
  .bootstrapModule(AppModule)
  .catch(err => console.error(err));
```

```ts
// app.module.ts (legacy)
@NgModule({
  declarations: [AppComponent, HeaderComponent],
  imports: [BrowserModule, HttpClientModule, AppRoutingModule],
  providers: [{ provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true }],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

```ts
// app-routing.module.ts (legacy)
const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'admin', loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule) },
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule],
})
export class AppRoutingModule {}
```

The modern equivalent:

```ts
// main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { App } from './app/app';
import { appConfig } from './app/app.config';

bootstrapApplication(App, appConfig).catch(err => console.error(err));
```

```ts
// app.config.ts
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { routes } from './app.routes';
import { authInterceptor } from './auth.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor])),
  ],
};
```

Note the naming: new projects name the root class `App` in `app.ts` (v20+ style guide) while old projects use `AppComponent` in `app.component.ts`. Both work.

---

## 5. Feature, Shared and Core Modules

The community converged on a module taxonomy. When you read an old codebase you will see exactly these:

| Module kind | Purpose | Imported by | Contains |
|---|---|---|---|
| **Root** (`AppModule`) | Bootstrap and wire everything | nobody | `AppComponent`, root routing |
| **Feature** | One business area (orders, admin) | `AppModule` (eager) or router (lazy) | Feature components, its routing module |
| **Shared** | Reusable dumb UI pieces | every feature | Buttons, pipes, directives, re-exports of `CommonModule`, Material modules |
| **Core** | App-wide singletons used once | `AppModule` only | Header/footer, interceptors, auth service, guard against double import |
| **Routing** | Route config for one module | its module | `RouterModule.forChild(routes)` |

```ts
// shared.module.ts
@NgModule({
  declarations: [ButtonComponent, TruncatePipe, AutofocusDirective],
  imports: [CommonModule],
  exports: [CommonModule, FormsModule, ReactiveFormsModule, ButtonComponent, TruncatePipe, AutofocusDirective],
})
export class SharedModule {}
```

```ts
// core.module.ts with the classic "import once" guard
@NgModule({
  declarations: [HeaderComponent, FooterComponent],
  imports: [CommonModule, RouterModule],
  exports: [HeaderComponent, FooterComponent],
})
export class CoreModule {
  constructor(@Optional() @SkipSelf() parent: CoreModule) {
    if (parent) {
      throw new Error('CoreModule is already loaded. Import it in AppModule only.');
    }
  }
}
```

Standalone replacement: Shared module becomes an exported constant array (or just direct imports), Core module becomes `appConfig` providers plus a layout component, and the double-import guard disappears because nothing is "imported twice".

```ts
// shared/ui.ts (standalone replacement for a SharedModule)
export const SHARED_UI = [ButtonComponent, TruncatePipe, AutofocusDirective, ReactiveFormsModule] as const;

@Component({
  selector: 'app-profile',
  imports: [SHARED_UI],
  template: `<app-button>Save</app-button>`,
})
export class Profile {}
```

---

## 6. Providers, forRoot and forChild

Providers in an NgModule go to **an injector**, not to a "module scope":

- Eagerly imported modules: their providers are merged into the **root injector**. Everything sees one instance.
- Lazy-loaded modules: get a **child injector** with their own provider instances.
- Components: `providers`/`viewProviders` create element-level instances.

The gotcha that created `forRoot`:

```ts
// BAD (legacy): module-level provider listed in a shared module
@NgModule({ providers: [CartService] })
export class SharedModule {}
// If SharedModule is imported in AppModule AND in a lazy module,
// the lazy module gets a SECOND CartService instance.
```

Today the fix is `@Injectable({ providedIn: 'root' })` (tree-shakable, one instance, no module needed). Before that, libraries used the **forRoot** pattern: the module itself carries no providers, and a static method returns `ModuleWithProviders` for the root importer only.

```ts
@NgModule({ declarations: [ToastComponent], exports: [ToastComponent], imports: [CommonModule] })
export class ToastModule {
  static forRoot(config: ToastConfig = {}): ModuleWithProviders<ToastModule> {
    return {
      ngModule: ToastModule,
      providers: [
        { provide: TOAST_CONFIG, useValue: config },
        ToastService,
      ],
    };
  }
}

// AppModule:   imports: [ToastModule.forRoot({ duration: 3000 })]
// Lazy module: imports: [ToastModule]        // components only, no second service
```

`RouterModule` is the canonical example:

| Call | Registers |
|---|---|
| `RouterModule.forRoot(routes, options)` | Router service, `ROUTES`, location strategy, preloading. **Once**, in the root. |
| `RouterModule.forChild(routes)` | Only the route table for this feature. Never creates another Router. |

Modern libraries expose `provideToast(config)` returning `EnvironmentProviders` instead:

```ts
export function provideToast(config: ToastConfig = {}): EnvironmentProviders {
  return makeEnvironmentProviders([
    { provide: TOAST_CONFIG, useValue: config },
  ]);
}
```

---

## 7. Lazy-Loaded Modules

```ts
// Legacy: lazy module
const routes: Routes = [
  { path: 'admin', loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule) },
];

// admin-routing.module.ts
const adminRoutes: Routes = [
  { path: '', component: AdminShellComponent, children: [
    { path: 'users', component: UserListComponent },
  ]},
];
@NgModule({ imports: [RouterModule.forChild(adminRoutes)], exports: [RouterModule] })
export class AdminRoutingModule {}
```

Rules for lazy modules:

1. Never import the lazy module anywhere else (no `imports: [AdminModule]`). That drags it into the main bundle and defeats lazy loading.
2. Use `forChild`, never `forRoot`.
3. Its providers are isolated in a child injector (singleton per lazy boundary).
4. The string syntax `loadChildren: 'app/admin/admin.module#AdminModule'` was removed with Ivy. If you see it, the code is very old.

Standalone equivalents:

```ts
// lazy routes file (no module at all)
export const ADMIN_ROUTES: Routes = [
  { path: '', component: AdminShell, children: [{ path: 'users', component: UserList }] },
];

export const routes: Routes = [
  { path: 'admin', loadChildren: () => import('./admin/admin.routes').then(m => m.ADMIN_ROUTES) },
  // or lazy-load a single standalone component:
  { path: 'about', loadComponent: () => import('./about/about').then(m => m.About) },
];
```

Route-level providers replace lazy-module providers:

```ts
{ path: 'admin', providers: [AdminStore], loadChildren: () => import('./admin/admin.routes').then(m => m.ADMIN_ROUTES) }
```

Preloading (`withPreloading(PreloadAllModules)` or a custom strategy) works the same for both styles.

---

## 8. NgModules vs Standalone: Mapping and Interop

| NgModule concept | Standalone replacement |
|---|---|
| `declarations: [X]` | `@Component({ ... })` is standalone by default (v19+); on older versions add `standalone: true` |
| `imports: [FormsModule]` on the module | `imports: [FormsModule]` on each component that needs it |
| `exports: [X]` | Nothing: any standalone class can be imported directly |
| `CommonModule` | Import only what you use: `NgClass`, `AsyncPipe`, `DatePipe`, `NgOptimizedImage`, or use control flow (no import needed) |
| `providers` in module | `providedIn: 'root'`, `appConfig.providers`, route `providers`, component `providers` |
| `bootstrap: [App]` | `bootstrapApplication(App, config)` |
| `RouterModule.forRoot` | `provideRouter(routes, ...features)` |
| `HttpClientModule` | `provideHttpClient(...features)` |
| `BrowserAnimationsModule` | `provideAnimationsAsync()` (animations package is being phased toward CSS-based `animate.enter`/`animate.leave` in recent versions; check your version) |
| `forRoot()` | `provideX()` returning `EnvironmentProviders` |
| `TestBed` with `declarations` | `TestBed.configureTestingModule({ imports: [Cmp] })` |

### Mixed apps work

Migration can be gradual because the two worlds interoperate.

```ts
// A standalone component can import an NgModule (e.g. a library that has not migrated)
@Component({
  selector: 'app-form',
  imports: [LegacyChartModule, ReactiveFormsModule],
  template: `<legacy-chart [data]="data" />`,
})
export class Form {}

// An NgModule can import a standalone component (put it in imports, not declarations)
@NgModule({
  declarations: [OldPageComponent],
  imports: [CommonModule, NewStandaloneWidget],
})
export class OldFeatureModule {}
```

A standalone class in `declarations` is an error ("Component is standalone, and cannot be declared in an NgModule"). Likewise a non-standalone class cannot go into a standalone component's `imports`.

### Using NgModule providers in a standalone app

```ts
bootstrapApplication(App, {
  providers: [
    importProvidersFrom(LegacyAuthModule.forRoot({ clientId: 'abc' })),
  ],
});
```

`importProvidersFrom` extracts only the **providers** (and imported modules' providers) of the module. It is allowed only in environment-level provider lists (bootstrap, route `providers`, `EnvironmentInjector` creation), not in `Component.providers`.

### Starting a standalone app that still bootstraps a module

```ts
// A standalone app can also host legacy modules without bootstrapModule:
bootstrapApplication(App, { providers: [importProvidersFrom(AppModule)] });
```

Use this only as a transitional step.

---

## 9. Migrating to Standalone with the Schematic

The Angular CLI ships an automated migration. It must run in **three passes**, committing between them, because each pass depends on the previous result.

```bash
# 1. Convert all declarations to standalone (adds standalone / imports, removes them from modules)
ng generate @angular/core:standalone
#   prompts: choose "Convert all components, directives and pipes to standalone"
#   non-interactive: ng generate @angular/core:standalone --mode=convert-to-standalone --path=src/app

# 2. Remove unnecessary NgModule classes
ng generate @angular/core:standalone
#   choose "Remove unnecessary NgModule classes"   (--mode=prune-ng-modules)

# 3. Switch main.ts to bootstrapApplication
ng generate @angular/core:standalone
#   choose "Bootstrap the application using standalone APIs"   (--mode=standalone-bootstrap)
```

What each pass does:

| Pass | Mode | Effect |
|---|---|---|
| 1 | `convert-to-standalone` | Adds the correct `imports` array to every component by analysing its template, and moves what the module imported into each component. Updates `TestBed` usage and routes. |
| 2 | `prune-ng-modules` | Deletes modules that became empty (only declarations, no providers, no bootstrap, no `forRoot` usage). Leaves modules that still carry providers or are imported by tests. |
| 3 | `standalone-bootstrap` | Rewrites `main.ts` to `bootstrapApplication`, moves the root module providers into `app.config.ts`-style providers, converts `RouterModule.forRoot` and `HttpClientModule` imports to `provideRouter`/`provideHttpClient` where it can, and deletes `AppModule`. |

Tips for a smooth migration:

1. Work in a clean git state and commit after each pass; the diffs are large.
2. Run `ng build` and the tests after each pass. Fix leftovers by hand.
3. Migrate one folder at a time with `--path` for big monorepos.
4. If an upgrade to v19+ added `standalone: false` to existing declarations, that was intentional: they are explicitly "NgModule-style" until you convert them.
5. After conversion run the unused-imports cleanup (v19+) to remove imports the migration added conservatively:

```bash
ng generate @angular/core:cleanup-unused-imports
```

6. Optional: lazy routes can be migrated from `loadChildren: () => ...Module` to `loadComponent` with `ng generate @angular/core:route-lazy-loading` (available in recent versions; run `ng generate @angular/core:` and tab-complete to see which schematics your version has).

Before and after for one feature:

```ts
// BEFORE
@Component({ selector: 'app-user-list', templateUrl: './user-list.component.html' })
export class UserListComponent { /* ... */ }

@NgModule({
  declarations: [UserListComponent],
  imports: [CommonModule, RouterModule.forChild([{ path: '', component: UserListComponent }])],
})
export class UsersModule {}
```

```ts
// AFTER
@Component({
  selector: 'app-user-list',
  imports: [RouterLink, AsyncPipe],
  templateUrl: './user-list.component.html',
})
export class UserListComponent { /* ... */ }

export const USER_ROUTES: Routes = [{ path: '', component: UserListComponent }];
```

---

## 10. Template Migrations: Control Flow and Self-Closing Tags

### Built-in control flow

```bash
ng generate @angular/core:control-flow
# optional: --path src/app/orders   (limit to a folder)
```

It rewrites structural directives to block syntax:

```html
<!-- BEFORE -->
<div *ngIf="user; else guest">{{ user.name }}</div>
<ng-template #guest><p>Sign in</p></ng-template>

<li *ngFor="let t of tasks; trackBy: trackById; let i = index">{{ i }} {{ t.title }}</li>

<div [ngSwitch]="status">
  <span *ngSwitchCase="'ok'">OK</span>
  <span *ngSwitchDefault>Unknown</span>
</div>
```

```html
<!-- AFTER -->
@if (user) {
  <div>{{ user.name }}</div>
} @else {
  <p>Sign in</p>
}

@for (t of tasks; track t.id; let i = $index) {
  <li>{{ i }} {{ t.title }}</li>
}

@switch (status) {
  @case ('ok') { <span>OK</span> }
  @default { <span>Unknown</span> }
}
```

Details the migration must handle (and you should double check):

- `@for` **requires** `track`. The migration uses the `trackBy` function if present, otherwise `track $index`; review that default: `track $index` is a performance and correctness compromise for lists that reorder.
- `*ngFor` context aliases (`index`, `first`, `last`, `even`, `odd`, `count`) become `$index`, `$first`, `$last`, `$even`, `$odd`, `$count`.
- `@empty` replaces the "empty list" `*ngIf` pattern.
- `*ngIf="x | async as v"` becomes `@if (x | async; as v)`.
- After migrating, the `NgIf`, `NgFor`, `NgSwitch*` imports become unused; clean them up with `@angular/core:cleanup-unused-imports`.
- Control flow requires v17+; `NgIf`/`NgFor`/`NgSwitch` were deprecated in v20. Check your version's release notes for the removal schedule before assuming the old directives are still available long term.

### Self-closing tags

```bash
ng generate @angular/core:self-closing-tag
```

```html
<!-- BEFORE -->
<app-user-card [user]="u"></app-user-card>
<router-outlet></router-outlet>
<!-- AFTER (v15.1+ compiler supports it for components; the schematic targets v16+/17+) -->
<app-user-card [user]="u" />
<router-outlet />
```

Self-closing works for Angular components and custom elements registered as components; native void/non-void HTML tags like `<div />` are not valid and the migration does not touch them.

---

## 11. Migrating to inject() and the Signal APIs

### inject()

```bash
ng generate @angular/core:inject
```

```ts
// BEFORE
@Component({ /* ... */ })
export class OrdersComponent {
  constructor(private http: HttpClient, private route: ActivatedRoute, @Inject(API_URL) private api: string) {}
}

// AFTER
@Component({ /* ... */ })
export class OrdersComponent {
  private readonly http = inject(HttpClient);
  private readonly route = inject(ActivatedRoute);
  private readonly api = inject(API_URL);
}
```

Options (see `ng generate @angular/core:inject --help`) include keeping constructors with `super()` calls or backwards-compatible constructor signatures for library code. `@Optional()` becomes `inject(X, { optional: true })`, `@Self()`/`@SkipSelf()`/`@Host()` become flags on the same options object. Benefits: shorter classes, easier inheritance (no `super(a, b, c)` plumbing), usable in functions, and class fields initialised in the injection context.

### Signal inputs, outputs and queries

```bash
ng generate @angular/core:signal-input-migration
ng generate @angular/core:output-migration
ng generate @angular/core:signal-queries-migration
# or all together (plus inject) with the combined schematic:
ng generate @angular/core:signals
```

```ts
// BEFORE
@Input() name = '';
@Input({ required: true }) id!: number;
@Output() saved = new EventEmitter<string>();
@ViewChild('box') box!: ElementRef<HTMLDivElement>;
@ContentChildren(TabComponent) tabs!: QueryList<TabComponent>;

// AFTER
name = input('');
id = input.required<number>();
saved = output<string>();
box = viewChild.required<ElementRef<HTMLDivElement>>('box');
tabs = contentChildren(TabComponent);
```

Things the migration touches that you must review:

- Every **read** of `this.name` becomes `this.name()`; the migration rewrites TypeScript and templates, but it skips (and reports) inputs it cannot safely convert, such as inputs that are **assigned to** in the component, or accessed dynamically.
- `@Input() set value(v)` setters become `computed`, `effect` or `linkedSignal` usage by hand.
- `ngOnChanges` logic usually becomes `computed()`/`effect()`.
- `[(ngModel)]`-style two-way: `@Input() value` + `@Output() valueChange` becomes `model<string>()`.
- `QueryList` APIs (`.changes`, `.first`) disappear; results are signals of arrays or single values.
- Use `--best-effort-mode` and `--insert-todos` options where the schematic offers them to keep going and leave TODO comments for the unsafe spots (check `--help` in your version).

Signal inputs, outputs and queries are covered in `06-angular-signals.md` and `02-angular-components.md`.

---

## 12. Class-Based Guards, Resolvers and Interceptors to Functional

Class-based guards (`implements CanActivate`) and the guard interfaces were deprecated in v15.2 in favour of plain functions. Class-based `HttpInterceptor` is still supported but functional interceptors are the recommended style.

### Guards

```ts
// BEFORE
@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(private auth: AuthService, private router: Router) {}
  canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): boolean | UrlTree {
    return this.auth.isLoggedIn() ? true : this.router.createUrlTree(['/login'], { queryParams: { next: state.url } });
  }
}
// routes: { path: 'admin', canActivate: [AuthGuard], component: Admin }
```

```ts
// AFTER
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isLoggedIn() ? true : router.createUrlTree(['/login'], { queryParams: { next: state.url } });
};
// routes: { path: 'admin', canActivate: [authGuard], component: Admin }
```

Bridge helpers let you reuse a class without rewriting it immediately:

```ts
import { mapToCanActivate } from '@angular/router';
{ path: 'admin', canActivate: mapToCanActivate([AuthGuard]), component: Admin }
// also: mapToCanActivateChild, mapToCanDeactivate, mapToCanMatch, mapToResolve
```

Types: `CanActivateFn`, `CanActivateChildFn`, `CanDeactivateFn<T>`, `CanMatchFn`, `ResolveFn<T>`. Guards may return `boolean | UrlTree | RedirectCommand | Observable | Promise` (`RedirectCommand` is newer; check your version).

### Resolvers

```ts
// BEFORE
@Injectable({ providedIn: 'root' })
export class UserResolver implements Resolve<User> {
  constructor(private users: UserService) {}
  resolve(route: ActivatedRouteSnapshot) { return this.users.get(route.paramMap.get('id')!); }
}

// AFTER
export const userResolver: ResolveFn<User> = route =>
  inject(UserService).get(route.paramMap.get('id')!);
```

### Interceptors

```ts
// BEFORE
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private auth: AuthService) {}
  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    const token = this.auth.token();
    return next.handle(token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req);
  }
}
// providers: [{ provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true }]
// imports: [HttpClientModule]
```

```ts
// AFTER
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).token();
  return next(token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req);
};
// providers: [provideHttpClient(withInterceptors([authInterceptor]))]
```

Mixed mode: if some interceptors are still class-based, add `withInterceptorsFromDi()`:

```ts
provideHttpClient(withInterceptors([authInterceptor]), withInterceptorsFromDi());
```

Gotcha: forgetting `withInterceptorsFromDi()` after moving to `provideHttpClient` makes old `HTTP_INTERCEPTORS` providers silently stop running. Gotcha 2: injection with `inject()` in a functional guard/interceptor only works **synchronously during the call**; after an `await` or inside a `subscribe` callback you are outside the injection context (grab dependencies first, or use `runInInjectionContext`).

---

## 13. Legacy Modules to Provider Functions

| Legacy | Modern |
|---|---|
| `HttpClientModule` (deprecated v18) | `provideHttpClient()` |
| `HttpClientTestingModule` (deprecated) | `provideHttpClient()` + `provideHttpClientTesting()` |
| `RouterModule.forRoot(routes, opts)` | `provideRouter(routes, withComponentInputBinding(), withPreloading(...), ...)` |
| `RouterTestingModule` | `provideRouter([])` / `RouterTestingHarness` |
| `BrowserAnimationsModule` | `provideAnimationsAsync()` / `provideAnimations()`; newer releases move to native CSS animations, see `19-angular-animations.md` |
| `NoopAnimationsModule` | `provideNoopAnimations()` |
| `ServiceWorkerModule.register(...)` | `provideServiceWorker(...)` |
| `APP_INITIALIZER` token | `provideAppInitializer(() => ...)` (v19+) |
| `ReactiveFormsModule` | Still imported per component (it is a standalone-friendly module) |
| `TransferHttpCacheModule`, `ServerModule` | `provideClientHydration()`, `provideServerRendering()` |
| `ErrorHandler` override via provider | unchanged, plus `provideBrowserGlobalErrorListeners()` (v20) |

```ts
// APP_INITIALIZER migration
// BEFORE
{ provide: APP_INITIALIZER, multi: true, deps: [ConfigService], useFactory: (c: ConfigService) => () => c.load() }
// AFTER
provideAppInitializer(() => inject(ConfigService).load())
```

---

## 14. RxJS to Signals

Do not rewrite all RxJS. Signals are for synchronous state and the view; RxJS remains right for event streams, cancellation, debouncing, websockets, complex async composition.

| RxJS style | Signal style |
|---|---|
| `BehaviorSubject<T>` + `.value` + `.next()` | `signal<T>()` + `()` + `.set()/.update()` |
| `combineLatest([a$, b$]).pipe(map(...))` | `computed(() => f(a(), b()))` |
| `async` pipe in template | read `x()` in template |
| `tap` side effect on state change | `effect()` (sparingly) |
| `switchMap` HTTP on param change | `resource()` / `httpResource()` (Angular 19+ experimental, stabilising in later versions; check your version) or `toObservable` + `switchMap` + `toSignal` |
| `ngOnChanges` + `Subject` | `input()` + `computed()` |
| `@Input() set` + `Subject` | `input()` + `linkedSignal()` for writable derived state |

Interop functions from `@angular/core/rxjs-interop`:

```ts
import { toSignal, toObservable, takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({ /* ... */ })
export class SearchComponent {
  private http = inject(HttpClient);
  query = signal('');

  // signal -> observable -> operators -> signal
  results = toSignal(
    toObservable(this.query).pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap(q => this.http.get<Item[]>('/api/items', { params: { q } })),
    ),
    { initialValue: [] as Item[] },
  );

  constructor() {
    interval(1000).pipe(takeUntilDestroyed()).subscribe(n => console.log(n)); // auto-unsubscribe
  }
}
```

Migration recipe for a service:

```ts
// BEFORE
@Injectable({ providedIn: 'root' })
export class CartService {
  private items$ = new BehaviorSubject<Item[]>([]);
  readonly count$ = this.items$.pipe(map(i => i.length));
  add(item: Item) { this.items$.next([...this.items$.value, item]); }
}

// AFTER
@Injectable({ providedIn: 'root' })
export class CartService {
  private readonly _items = signal<Item[]>([]);
  readonly items = this._items.asReadonly();
  readonly count = computed(() => this._items().length);
  add(item: Item) { this._items.update(list => [...list, item]); }
}
```

Gotchas: `toSignal` subscribes immediately and needs an injection context (or `injector` option) and either `initialValue` or you accept `undefined`; signals dedupe equal values (`Object.is`) while observables do not, so mutating an object in place does not notify. More in `06-angular-signals.md`, `08-angular-rxjs-and-observables.md` and `14-angular-state-management.md`.

---

## 15. Zone.js to Zoneless

Zone.js patched browser APIs (timers, promises, events) and told Angular "something may have changed, run change detection". Zoneless removes that magic: Angular runs change detection only when it is **told** to.

```
Zone-based:  click -> zone sees async task done -> checks WHOLE tree (default strategy)
Zoneless:    click listener in template / signal set / markForCheck / async pipe -> schedules a check
```

Steps (APIs: `provideZonelessChangeDetection` stable in v20.2; new projects are zoneless by default from v21; verify your version's notes):

1. Make components `OnPush`-compatible: state read in templates must be **signals**, `async` pipe values, or changes triggered by template events. Plain field mutation (`this.count++` in a `setTimeout`) no longer updates the view.
2. Enable it:

```ts
export const appConfig: ApplicationConfig = {
  providers: [provideZonelessChangeDetection(), provideRouter(routes)],
};
```

3. Remove `zone.js` from `angular.json` polyfills (build and test targets) and from `package.json` if nothing else needs it.
4. Remove `NgZone.run`/`onStable` assumptions: `NgZone.isInAngularZone()` always returns false; use `afterNextRender`, `ApplicationRef.whenStable()` for timing.
5. Tests: `provideZonelessChangeDetection()` in TestBed, and `await fixture.whenStable()` instead of `fixture.detectChanges()` chains where needed.
6. For zone apps updated to v21 the CLI migration keeps them working by adding `provideZoneChangeDetection()` explicitly (check the update guide); that is a sign the default flipped, not that your app changed.

Libraries that depend on zone patching (some old third-party widgets) may not trigger updates; wrap callbacks with `signal.set` or call `ChangeDetectorRef.markForCheck()`.

Read `13-angular-change-detection-and-zoneless.md` for the full story.

---

## 16. AngularJS vs Angular

"AngularJS" is version 1.x (2010). "Angular" is version 2+ (2016), a complete rewrite in TypeScript. AngularJS reached end of life on **January 1, 2022**; there are no more security patches from Google.

| Aspect | AngularJS (1.x) | Angular (2+) |
|---|---|---|
| Language | JavaScript (ES5) | TypeScript |
| Architecture | MVC / scope | Components + DI |
| Data binding | `$scope`, two-way digest cycle | Property/event binding, signals, change detection |
| Directives | `ng-repeat`, `ng-if`, `ng-model` | `@for`, `@if`, `[(ngModel)]` |
| DI | String-named injection (`$http`) | Type/token-based `inject()` |
| Modules | `angular.module('app', [])` | NgModules, then standalone |
| Templates | HTML with `{{ }}` and `ng-*` | Compiled templates, AOT |
| Build | Script tags, Grunt/Gulp | Angular CLI, esbuild/Vite |
| Mobile | None | PWA, SSR, hydration |

Recognise AngularJS code by: `angular.module(...)`, `$scope`, `$http`, `ng-controller`, `.directive('...')`, `ng-app` on `<html>`.

Migration path (two options):

1. **Big-bang rewrite** (best for small apps).
2. **Incremental with ngUpgrade** (`@angular/upgrade/static`): run both frameworks in one page, downgrade Angular components for use in AngularJS templates (`downgradeComponent`) and upgrade AngularJS ones into Angular (`UpgradeComponent`), share services (`downgradeInjectable`). Steps: get AngularJS to the final 1.8 line and TypeScript, adopt component-style AngularJS (`.component`), add Angular bootstrapped in a hybrid app, migrate leaf components first, move routing last, then remove AngularJS. ngUpgrade support is maintained for migration only and is slow to run; treat it as temporary scaffolding.

---

## 17. Upgrading Versions with ng update

Angular releases a major version roughly every six months, each supported for about 18 months (6 months active, 12 months LTS). Upgrade **one major version at a time**; skipping majors is unsupported and migrations run in the wrong order.

```bash
# 1. clean git state, passing tests
git status

# 2. see what is available
ng update

# 3. update the framework and CLI together, one major at a time
ng update @angular/core@21 @angular/cli@21

# 4. then Material / CDK (and other libs) to the same major
ng update @angular/material@21
```

Useful flags:

| Flag | Use |
|---|---|
| `--next` | Move to a pre-release |
| `--force` | Proceed despite peer dependency conflicts (then fix by hand) |
| `--allow-dirty` | Run with uncommitted changes (avoid) |
| `--create-commits` (`-C`) | One commit per migration so you can review/bisect |
| `--migrate-only --from=20.0.0 --to=21.0.0 @angular/core` | Re-run migrations without changing package versions |
| `--verbose` | Show detail on failures |

Workflow that works:

1. Open the interactive **Angular Update Guide** at `update.angular.dev`, choose "from" and "to", and tick your app complexity to see manual steps.
2. Check compatible Node.js and TypeScript versions for the target (the update will tell you; each major raises the minimum).
3. Run `ng update`, review the migration commits, run `ng build`, unit tests and e2e.
4. Fix third-party libraries whose peer range does not yet include the new Angular (update, replace, or `--force` temporarily and test hard).
5. Only after the version is current, adopt new features (signals, control flow, zoneless) with the schematics from earlier sections.

Gotchas: do not mix `npm install @angular/core@latest` with CLI updates (migrations are skipped); lockfile conflicts from partial updates; `rxjs` and `zone.js` peer ranges; tests that relied on deprecated APIs (`HttpClientTestingModule`, `RouterTestingModule`) keep working but warn.

---

## 18. Reading Old Codebases

A field guide to interpreting legacy Angular quickly:

| You see | It means | Modern replacement |
|---|---|---|
| `@NgModule({ declarations: ... })` | Module-based app | standalone components |
| `*ngIf`, `*ngFor`, `[ngSwitch]` | Pre-17 structural directives | `@if`, `@for`, `@switch` |
| `constructor(private x: X)` | Constructor injection | `inject(X)` (both are valid) |
| `@Input() x`, `@Output() y = new EventEmitter()` | Decorator IO | `input()`, `output()` |
| `@ViewChild(...)` | Decorator query | `viewChild()` |
| `ngOnChanges`, `ngOnInit` heavy code | Lifecycle-driven state | `computed()`, `effect()`, `resource()` |
| `BehaviorSubject` services, `async` pipe | RxJS state | signals (optional) |
| `ngOnDestroy` + `Subject takeUntil` | Manual unsubscribe | `takeUntilDestroyed()` / `async` pipe |
| `HttpClientModule`, `HTTP_INTERCEPTORS` | Legacy HTTP wiring | `provideHttpClient(withInterceptors)` |
| `implements CanActivate` | Class guard | `CanActivateFn` |
| `NgZone.run`, `ChangeDetectorRef.detectChanges()` | Zone-era workarounds | signals, zoneless |
| `entryComponents`, `ComponentFactoryResolver` | Pre-Ivy dynamic components | `createComponent`, `ViewContainerRef.createComponent` |
| `tslint.json`, `protractor.conf.js`, `karma.conf.js` | Retired tooling | ESLint (`angular-eslint`), Playwright/Cypress, Vitest/Jest |
| `ng-container *ngTemplateOutlet` | Still valid | still valid |
| `moduleId: module.id` | Pre-CLI relics | remove |
| `platformBrowserDynamic().bootstrapModule` | Module bootstrap | `bootstrapApplication` |
| `@angular/flex-layout` | Deprecated/archived library | CSS flex/grid, Tailwind |
| `ReactiveFormsModule` + `FormBuilder` | Still current | still current (signal forms are the new experimental option) |

Strategy for taking over an old app:

1. Run `ng version`, `npm outdated` and note the Angular version, Node version, and abandoned dependencies.
2. Get it building and the tests green **before** touching code.
3. Map the module graph (`AppModule` -> lazy modules) and the route tree; this is the architecture.
4. Upgrade versions with `ng update` one major at a time.
5. Modernise by slices: standalone migration, then control flow, then `inject`, then signals, never all at once and always with tests.
6. Leave stable legacy code alone when it works; consistency inside a feature matters more than purity across the repo. Add an ESLint rule set (`@angular-eslint/prefer-standalone`, `prefer-inject`, `prefer-signals` style rules where available) to stop new legacy code from appearing.

Common mistakes:

- Running all three standalone passes without committing between them.
- Forgetting `withInterceptorsFromDi()` and losing old interceptors.
- Importing a lazy module into `AppModule`, destroying code splitting.
- Declaring the same component in two modules while "reusing" it (create a shared module or make it standalone).
- Leaving `NO_ERRORS_SCHEMA` in place and shipping template typos.
- Converting every `@Input` blindly and breaking components that assign to the input internally.

---

## Quick Cheat Sheet

| Task | Command or code |
|---|---|
| Convert to standalone | `ng generate @angular/core:standalone` (3 passes: convert, prune, bootstrap) |
| Remove unused imports | `ng generate @angular/core:cleanup-unused-imports` |
| Control flow | `ng generate @angular/core:control-flow` |
| `inject()` | `ng generate @angular/core:inject` |
| Signals bundle | `ng generate @angular/core:signals` (inputs, outputs, queries) |
| Self-closing tags | `ng generate @angular/core:self-closing-tag` |
| Upgrade | `ng update @angular/core@N @angular/cli@N`, one major at a time |
| Use module providers in standalone | `importProvidersFrom(SomeModule.forRoot())` |
| Reuse class guard | `canActivate: mapToCanActivate([AuthGuard])` |
| Mixed interceptors | `provideHttpClient(withInterceptors([fn]), withInterceptorsFromDi())` |
| Module vs standalone import | Standalone classes go in `imports`, never `declarations` |
| Zoneless | `provideZonelessChangeDetection()` and remove `zone.js` polyfill |
| RxJS interop | `toSignal`, `toObservable`, `takeUntilDestroyed` |
| `forRoot` modern form | `provideX(): EnvironmentProviders` using `makeEnvironmentProviders` |

---

## Practice Questions

**1. What is the compilation scope of a component declared in an NgModule?**

<details><summary>Answer</summary>

The declarations of its own module plus everything exported by the modules that module imports. Imports are not transitive: a module must re-export something for importers to see it.

</details>

**2. Why does `forRoot()` exist, and what replaced it?**

<details><summary>Answer</summary>

Providers listed in a module imported by both the root and a lazy module get duplicated in the lazy child injector. `forRoot()` returns `ModuleWithProviders` so only the root importer gets the providers, while others import the plain module. Today `providedIn: 'root'` and `provideX()` functions (returning `EnvironmentProviders` via `makeEnvironmentProviders`) replace it.

</details>

**3. In what order do you run the standalone migration passes, and why separately?**

<details><summary>Answer</summary>

`convert-to-standalone`, then `prune-ng-modules`, then `standalone-bootstrap`. Each pass depends on the output of the previous one (modules can only be pruned after declarations are converted; bootstrap rewrite needs a standalone root). Run `ng build` and commit between passes.

</details>

**4. How do you keep an old `HTTP_INTERCEPTORS` class working after switching to `provideHttpClient()`?**

<details><summary>Answer</summary>

Add `withInterceptorsFromDi()`: `provideHttpClient(withInterceptors([newFn]), withInterceptorsFromDi())`. Without it, DI-registered interceptors are ignored.

</details>

**5. Convert this guard to the modern form: a class `AuthGuard` that returns `this.auth.isLoggedIn()`.**

<details><summary>Answer</summary>

```ts
export const authGuard: CanActivateFn = () => inject(AuthService).isLoggedIn();
```

Use it as `canActivate: [authGuard]`. For a quick bridge you can keep the class and use `mapToCanActivate([AuthGuard])`.

</details>

**6. What does `ng generate @angular/core:control-flow` do with `*ngFor="let x of xs; trackBy: fn"`?**

<details><summary>Answer</summary>

It produces `@for (x of xs; track fn($index, x))`-style code using the existing track function (or `track $index` when there was none, which you should review). It also maps `index`, `first`, `last` aliases to `$index`, `$first`, `$last`.

</details>

**7. Why can't a standalone component be placed in an NgModule's `declarations`?**

<details><summary>Answer</summary>

Standalone components carry their own template scope via `imports`, so they are not "declared" in a module. They are added to the module's `imports` array instead. The compiler errors if a standalone class appears in `declarations`.

</details>

**8. When should you keep RxJS instead of converting to signals?**

<details><summary>Answer</summary>

For event streams and async composition: debouncing, cancellation with `switchMap`, websockets, retry logic, combining time-based sources. Signals model current state synchronously; bridge with `toSignal` and `toObservable`.

</details>

**9. What changes in a component when you go zoneless?**

<details><summary>Answer</summary>

Angular no longer detects changes via zone.js patching. View updates are driven by signals, the `async` pipe, template event handlers, `markForCheck`, and similar notifications. Plain property mutation in timers or promises will not refresh the view. You remove `zone.js` from polyfills and add `provideZonelessChangeDetection()`.

</details>

**10. Why must you upgrade Angular one major version at a time with `ng update`?**

<details><summary>Answer</summary>

Each version ships migrations written for the previous version's code and APIs. Skipping versions means migrations are skipped or run on code they did not expect, and peer dependencies (TypeScript, Node, RxJS) may be incompatible. Use `update.angular.dev` for the manual steps per version, and `--create-commits` to review each migration.

</details>
