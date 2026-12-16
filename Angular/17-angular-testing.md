# Angular Testing

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Testing Strategy and the Pyramid](#1-testing-strategy-and-the-pyramid)
2. [Test Runners Karma Jasmine Vitest and Jest](#2-test-runners-karma-jasmine-vitest-and-jest)
3. [Running Tests and Configuration](#3-running-tests-and-configuration)
4. [TestBed Basics](#4-testbed-basics)
5. [ComponentFixture and Change Detection in Tests](#5-componentfixture-and-change-detection-in-tests)
6. [Testing Components Inputs Outputs and the DOM](#6-testing-components-inputs-outputs-and-the-dom)
7. [Testing Services](#7-testing-services)
8. [Testing Pipes and Directives](#8-testing-pipes-and-directives)
9. [Mocking Dependencies](#9-mocking-dependencies)
10. [Testing HTTP with HttpTestingController](#10-testing-http-with-httptestingcontroller)
11. [Testing the Router](#11-testing-the-router)
12. [Testing Forms](#12-testing-forms)
13. [Asynchronous Tests](#13-asynchronous-tests)
14. [Signals Effects and Zoneless in Tests](#14-signals-effects-and-zoneless-in-tests)
15. [Component Harnesses](#15-component-harnesses)
16. [Testing RxJS with Marbles](#16-testing-rxjs-with-marbles)
17. [Testing Deferred Blocks](#17-testing-deferred-blocks)
18. [Code Coverage](#18-code-coverage)
19. [End-to-End Testing](#19-end-to-end-testing)
20. [Testing Library](#20-testing-library)
21. [Best Practices and Common Errors](#21-best-practices-and-common-errors)
22. [Quick Cheat Sheet](#quick-cheat-sheet)
23. [Practice Questions](#practice-questions)

---

## 1. Testing Strategy and the Pyramid

Tests give confidence that code works and keep it working while you change it. A balanced suite has many fast, focused tests and fewer slow, broad ones.

```
          /\
         /e2e\          few: real browser, whole app, slow, brittle but realistic
        /------\
       /integr. \       some: component + template + child components + real services
      /----------\
     /   unit     \     many: pure functions, services, pipes, reducers, single components
    /--------------\
```

| Level | What it tests | Tools | Speed |
| --- | --- | --- | --- |
| Unit | One class/function in isolation (service, pipe, util, reducer) | Test runner + `TestBed` (often not even needed) | Milliseconds |
| Component (integration-ish) | Component class plus its template, with real or stubbed children | `TestBed`, `ComponentFixture`, harnesses | Tens of ms |
| Integration | Several parts together (component + store + router + HTTP mock) | `TestBed`, `RouterTestingHarness`, `HttpTestingController` | Tens to hundreds of ms |
| End-to-end (e2e) | Whole app in a real browser against a backend or mocks | Playwright, Cypress | Seconds |

Guidelines:

- **Test behavior, not implementation.** Assert what the user sees or what the public API returns, not private methods or internal field names.
- Put business logic in plain services/functions (easy to unit test) and keep components thin.
- Use the real template in component tests; that is where most Angular bugs hide (wrong bindings, missing imports).
- Mock at **boundaries** (HTTP, timers, browser APIs, third-party services), not everything.
- Each test must be independent: `TestBed` resets between tests automatically.

---

## 2. Test Runners Karma Jasmine Vitest and Jest

### History

For many years Angular CLI projects used **Jasmine** (the test framework: `describe`, `it`, `expect`, `jasmine.createSpy`) running in real Chrome through **Karma** (the test runner and browser launcher). Karma is no longer actively developed, and the Angular team moved the default away from it.

### What the current CLI uses

I verified this by reading the installed v22.3 packages:

- The `ng new` schematic option `--test-runner` accepts `vitest` or `karma` and its default is **`vitest`**. The schema marks the option as deprecated with the note that new projects will only be configured with Vitest in a future version.
- The generated `tsconfig.spec.json` uses `types: ["vitest/globals"]` for Vitest (and `jasmine` for Karma projects), so `describe`, `it`, `expect`, `vi` are available as globals.
- The test builder is **`@angular/build:unit-test`**, with a `runner` option (`vitest` default, or `karma`).
- Without `browsers` configured, the Vitest runner executes tests in **Node.js** using **`happy-dom`** if installed, otherwise **`jsdom`**. With `browsers` set (for example `ChromiumHeadless` with the Playwright provider) tests run in a real browser through Vitest browser mode.

Timeline (from the Angular release notes as I remember them; treat the version numbers as approximate): the Vitest-based unit-test builder was experimental in v20, and became the default for new projects in v21. Existing Karma+Jasmine projects keep working and can migrate gradually (a `ng generate` migration schematic exists for Jasmine-to-Vitest syntax conversion in recent CLIs; I did not verify its exact name, so check `ng generate --help`).

| Runner | Status | Notes |
| --- | --- | --- |
| **Vitest** (via `@angular/build:unit-test`) | Default for new projects | Fast, Vite based, watch mode, Node (jsdom/happy-dom) or real-browser mode |
| **Karma + Jasmine** | Supported, legacy default | Real Chrome; `ng test` with `@angular/build:karma` or the unit-test builder with `runner: karma` |
| **Jest** | Not an official Angular builder | Community: `jest-preset-angular`, `@angular-builders/jest`; works with zone.js or zoneless setups. Choose only if the team already standardises on Jest |
| **Web Test Runner** | Experimental/third-party | Rarely used |

### Syntax differences you will meet

| Task | Jasmine | Vitest (and Jest-like) |
| --- | --- | --- |
| Spy/mock function | `jasmine.createSpy('x')` | `vi.fn()` |
| Spy on method | `spyOn(obj, 'm').and.returnValue(1)` | `vi.spyOn(obj, 'm').mockReturnValue(1)` |
| Spy object | `jasmine.createSpyObj('Svc', ['a','b'])` | `{ a: vi.fn(), b: vi.fn() }` |
| Was called | `expect(spy).toHaveBeenCalledWith(1)` | same |
| Fake timers | `jasmine.clock().install()` | `vi.useFakeTimers()` |
| Async wrapper | `fakeAsync`, `waitForAsync`, `done` | `async`/`await`, `vi.useFakeTimers()` (**`fakeAsync` needs zone.js and is not usable with the Vitest runner**: the `tick` doc in v22 says so) |
| Setup | `beforeEach`, `afterEach` | same |

Examples below use `vi` (Vitest) and mention Jasmine equivalents where relevant. Most TestBed code is identical in both.

---

## 3. Running Tests and Configuration

```bash
ng test                       # watch mode (default in a terminal)
ng test --no-watch            # single run (CI)
ng test --coverage            # with coverage
ng test --include='**/cart/**/*.spec.ts'   # limit spec files
ng test --filter="adds item"  # filter by test name (option listed in the unit-test schema)
```

`angular.json`:

```json
"test": {
  "builder": "@angular/build:unit-test",
  "options": {
    "runner": "vitest",
    "buildTarget": "::development",
    "tsConfig": "tsconfig.spec.json"
  }
}
```

Options from the v22 `unit-test` schema that I verified exist: `buildTarget`, `tsConfig`, `runner`, `runnerConfig`, `runnerArgs`, `browsers`, `browserViewport`, `include`, `exclude`, `filter`, `watch`, `headless`, `debug`, `ui`, `isolate`, `quiet`, `coverage`, `coverageInclude`, `coverageExclude`, `coverageReporters`, `coverageThresholds`, `coverageWatermarks`, `reporters`, `outputFile`, `providersFile`, `polyfills`, `setupFiles`, `progress`, `listTests`.

### Customising Vitest

`runnerConfig: true` (or a path) makes the builder look for a Vitest config file for advanced options and plugins (the schema mentions `vitest-base.config.mts` as an example default; the Angular team does not support third-party plugin contents):

```json
"options": { "runner": "vitest", "runnerConfig": "vitest-base.config.mts" }
```

Global test setup:

- `setupFiles`: files executed before tests (polyfills, global mocks, custom matchers).
- `providersFile`: a file exporting default providers added to every TestBed (handy for `provideZonelessChangeDetection()`, translation setup, or a fake `HttpClient`).

Run in a real browser instead of jsdom:

```bash
npm i -D playwright @vitest/browser-playwright
ng test --browsers=ChromiumHeadless
```

### Using Jest instead (community)

```bash
npm i -D jest jest-preset-angular @types/jest
```

with a `jest.config.ts` using `preset: 'jest-preset-angular'` and a `setup-jest.ts` that calls `setupZonelessTestEnv()` (zoneless) or `setupZoneTestEnv()` from `jest-preset-angular/setup-env/...` (the exact import path depends on the package version; I did not verify it, check the package README). Run with `npx jest`. Note: the Angular CLI does not manage this builder.

---

## 4. TestBed Basics

`TestBed` creates a small Angular environment for tests: a dependency injector, and the ability to compile and instantiate components.

```ts
import { TestBed } from '@angular/core/testing';

describe('GreetingComponent', () => {
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [GreetingComponent],               // standalone component goes in imports
      providers: [{ provide: ApiService, useValue: fakeApi }],
    }).compileComponents();                       // needed only when templateUrl/styleUrl are not inlined (CLI builds usually do it)
  });
  // ...
});
```

| Method | Use |
| --- | --- |
| `TestBed.configureTestingModule({ imports, declarations, providers })` | Configure the test module before creating anything. |
| `TestBed.createComponent(Cmp)` | Create a component and return a `ComponentFixture`. |
| `TestBed.inject(Token)` | Get a service/token (replaces the old `TestBed.get`). |
| `TestBed.overrideComponent(Cmp, { set/add/remove: {...} })` | Swap a component's `imports`, `providers`, `template`, etc. |
| `TestBed.overrideProvider(Token, { useValue })` | Replace a provider (must be before the first inject/create). |
| `TestBed.runInInjectionContext(fn)` | Run code that calls `inject()` (functional guards, helpers). |
| `TestBed.tick()` | Run pending change detection and effects (v20+; replaces the deprecated `flushEffects()`). |
| `TestBed.resetTestingModule()` | Done automatically between tests. |

### Standalone versus NgModule era

```ts
// Standalone (current): the component brings its own imports
TestBed.configureTestingModule({ imports: [CartComponent] });

// Legacy NgModule component: it was declared in a module
TestBed.configureTestingModule({
  declarations: [CartComponent],
  imports: [FormsModule, SharedModule],
  schemas: [NO_ERRORS_SCHEMA],     // old trick to ignore unknown elements (hides real errors: avoid)
});
```

Do not use `NO_ERRORS_SCHEMA`/`CUSTOM_ELEMENTS_SCHEMA` to silence template errors in standalone components; instead import the real child component, or override the component's `imports` with a stub.

### Providing the usual infrastructure

```ts
TestBed.configureTestingModule({
  imports: [OrdersPage],
  providers: [
    provideRouter([]),
    provideHttpClient(),
    provideHttpClientTesting(),
    provideZonelessChangeDetection(),       // if the app is zoneless
  ],
});
```

---

## 5. ComponentFixture and Change Detection in Tests

`TestBed.createComponent()` returns a `ComponentFixture<T>`:

| Member | Meaning |
| --- | --- |
| `fixture.componentInstance` | The component class instance. |
| `fixture.componentRef` | The `ComponentRef` (use `setInput`). |
| `fixture.nativeElement` | The host DOM element. |
| `fixture.debugElement` | `DebugElement` wrapper with `query`, `queryAll`, `triggerEventHandler`. |
| `fixture.detectChanges()` | Run change detection once now (and `checkNoChanges` in dev). |
| `fixture.autoDetectChanges()` | Keep change detection running automatically after events/state changes. |
| `fixture.whenStable()` | Promise that resolves when pending async work and scheduled CD are done. |
| `fixture.isStable()` | Sync check. |
| `fixture.destroy()` | Destroys the component (checks cleanup code). |

### Why you must call `detectChanges()` (zone-based style)

Creating a component does **not** render bindings. Until the first change detection runs, the template is empty of data. So the classic test begins with `fixture.detectChanges()`.

```ts
const fixture = TestBed.createComponent(CounterComponent);
fixture.detectChanges();                                  // ngOnInit runs, bindings rendered
expect(fixture.nativeElement.textContent).toContain('0');

fixture.componentInstance.count.set(5);
fixture.detectChanges();                                  // re-render
expect(fixture.nativeElement.textContent).toContain('5');
```

The CLI's component test template in v22 (which I read) is zoneless-aware: it calls `await fixture.whenStable()` instead of `fixture.detectChanges()` when the project is zoneless:

```ts
fixture = TestBed.createComponent(MyComponent);
await fixture.whenStable();   // zoneless projects; zone-based projects use fixture.detectChanges()
```

### autoDetect

```ts
TestBed.configureTestingModule({
  imports: [Cmp],
  providers: [{ provide: ComponentFixtureAutoDetect, useValue: true }],
});
```

or `fixture.autoDetectChanges()`. With auto-detection the fixture runs change detection after events and signal changes; you then `await fixture.whenStable()` instead of calling `detectChanges()` repeatedly. In a zoneless app, `ComponentFixture` behaves like the real app: it is auto-detecting, and calling `detectChanges()` manually can mask bugs (it forces a check that the real app would not have performed), so prefer `await fixture.whenStable()`.

### OnPush components in tests

An OnPush component is only checked by `fixture.detectChanges()` the first time (and after being marked dirty). Setting a plain field and calling `detectChanges()` again will not update the view:

```ts
fixture.componentInstance.name = 'New';   // plain field on an OnPush component
fixture.detectChanges();                  // view NOT updated (component not dirty)
```

Fix by using signals/inputs (`fixture.componentRef.setInput('name', 'New')` marks it dirty), or by calling `markForCheck()` through the component's `ChangeDetectorRef` in the test. Testing OnPush correctly through inputs is closest to real usage.

---

## 6. Testing Components Inputs Outputs and the DOM

### A component to test

```ts
@Component({
  selector: 'app-todo-item',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <label>
      <input type="checkbox" [checked]="todo().done" (change)="toggled.emit(todo().id)" />
      <span class="title" [class.done]="todo().done">{{ todo().title }}</span>
    </label>
    <button type="button" (click)="removed.emit(todo().id)">Delete</button>
  `,
})
export class TodoItemComponent {
  todo = input.required<{ id: number; title: string; done: boolean }>();
  toggled = output<number>();
  removed = output<number>();
}
```

### Setting inputs with `setInput`

Signal inputs are read-only from outside, and for `@Input()` it is best to use the same path as a template binding. Use `fixture.componentRef.setInput(name, value)`:

```ts
describe('TodoItemComponent', () => {
  let fixture: ComponentFixture<TodoItemComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({ imports: [TodoItemComponent] }).compileComponents();
    fixture = TestBed.createComponent(TodoItemComponent);
    fixture.componentRef.setInput('todo', { id: 1, title: 'Buy milk', done: false });
    fixture.detectChanges();           // or: await fixture.whenStable()
  });

  it('renders the title', () => {
    const title = fixture.nativeElement.querySelector('.title') as HTMLElement;
    expect(title.textContent).toBe('Buy milk');
  });
});
```

`setInput` fails with an error if the input does not exist (and respects `transform` and `alias`), and it marks OnPush components dirty.

### Testing outputs

```ts
it('emits removed with the id when Delete is clicked', () => {
  const emitted: number[] = [];
  fixture.componentInstance.removed.subscribe(id => emitted.push(id));   // OutputEmitterRef is subscribable

  const button = fixture.nativeElement.querySelector('button') as HTMLButtonElement;
  button.click();

  expect(emitted).toEqual([1]);
});
```

Or spy: `const spy = vi.fn(); component.removed.subscribe(spy); ... expect(spy).toHaveBeenCalledWith(1);`.

### Querying the DOM

Two styles:

```ts
// 1) Native DOM (simple, framework independent)
const el: HTMLElement = fixture.nativeElement;
el.querySelector('button')!.click();
el.querySelectorAll('li').length;

// 2) DebugElement + By (Angular specific, can query by directive/component type)
import { By } from '@angular/platform-browser';

const btn = fixture.debugElement.query(By.css('button'));
btn.triggerEventHandler('click', null);                    // calls the template listener directly
btn.nativeElement.click();                                 // real DOM event (also bubbles)

fixture.debugElement.queryAll(By.directive(TodoItemComponent));
fixture.debugElement.query(By.css('app-child')).componentInstance;   // child component instance
```

Differences: `triggerEventHandler('click', event)` only invokes Angular listeners registered for that event on that element (no bubbling, no default browser behavior); `nativeElement.click()` dispatches a real DOM event. Prefer real DOM events (closer to what users do), and use `triggerEventHandler` when you need to pass a fake event object.

Typing into inputs:

```ts
const input = fixture.nativeElement.querySelector('input') as HTMLInputElement;
input.value = 'hello';
input.dispatchEvent(new Event('input'));    // required so ngModel / formControl / (input) handlers fire
fixture.detectChanges();
```

### Assertions on the template

```ts
expect(fixture.nativeElement.querySelector('.error')).toBeNull();
expect(fixture.nativeElement.textContent).toContain('Total: 30');
expect(button.disabled).toBe(true);
expect(el.querySelector('.title')!.classList).toContain('done');
```

### Child components

Real child components are rendered by default (good for integration). To isolate a component from a heavy child, override its imports with a stub:

```ts
@Component({ selector: 'app-chart', template: '' })
class ChartStub { readonly data = input<number[]>([]); }

TestBed.overrideComponent(DashboardComponent, {
  remove: { imports: [ChartComponent] },
  add: { imports: [ChartStub] },
});
```

### Projected content and host components

To test `ng-content`, inputs bound in templates, or directives, create a small **test host** component:

```ts
@Component({
  imports: [CardComponent],
  template: `<app-card [title]="title"><p class="body">Hi</p></app-card>`,
})
class HostComponent { title = 'T'; }
```

---

## 7. Testing Services

A service with no Angular dependencies is a plain class:

```ts
class PriceCalculator {
  total(items: { price: number; qty: number }[]) { return items.reduce((s, i) => s + i.price * i.qty, 0); }
}

it('totals items', () => {
  expect(new PriceCalculator().total([{ price: 2, qty: 3 }])).toBe(6);
});
```

A service using `inject()` or DI is created through `TestBed`:

```ts
@Injectable({ providedIn: 'root' })
export class CartService {
  private logger = inject(LoggerService);
  private items = signal<CartItem[]>([]);
  count = computed(() => this.items().length);
  add(i: CartItem) { this.items.update(l => [...l, i]); this.logger.log('added'); }
}

describe('CartService', () => {
  let service: CartService;
  let logger: { log: ReturnType<typeof vi.fn> };

  beforeEach(() => {
    logger = { log: vi.fn() };
    TestBed.configureTestingModule({
      providers: [{ provide: LoggerService, useValue: logger }],
    });
    service = TestBed.inject(CartService);
  });

  it('adds items and logs', () => {
    service.add({ id: 1, name: 'Pen', price: 2 });
    expect(service.count()).toBe(1);
    expect(logger.log).toHaveBeenCalledWith('added');
  });
});
```

Functions that use `inject()` (functional guards, resolvers, interceptors) can run through `TestBed.runInInjectionContext(() => authGuard(route, state))`.

Services that return Observables: subscribe in the test, or use `firstValueFrom(service.data$)`, or marble tests (section 16).

---

## 8. Testing Pipes and Directives

### Pipes

Pure pipes are plain classes:

```ts
describe('InitialsPipe', () => {
  const pipe = new InitialsPipe();
  it('returns uppercase initials', () => expect(pipe.transform('ada lovelace')).toBe('AL'));
  it('handles empty input', () => expect(pipe.transform('')).toBe(''));
});
```

If the pipe injects services, use `TestBed.runInInjectionContext(() => new MyPipe())`. To test a pipe in a template, use a host component.

### Attribute directives

```ts
@Directive({ selector: '[appHighlight]', host: { '[style.backgroundColor]': 'color()' } })
export class HighlightDirective {
  appHighlight = input('yellow');
  color = computed(() => this.appHighlight());
}

@Component({
  imports: [HighlightDirective],
  template: `<p appHighlight="red">a</p><p>b</p>`,
})
class HostComponent {}

it('applies the colour', () => {
  const fixture = TestBed.createComponent(HostComponent);
  fixture.detectChanges();
  const [first, second] = fixture.debugElement.queryAll(By.css('p'));
  expect(first.nativeElement.style.backgroundColor).toBe('red');
  expect(second.nativeElement.style.backgroundColor).toBe('');
  expect(fixture.debugElement.queryAll(By.directive(HighlightDirective)).length).toBe(1);
});
```

Structural directives: same pattern, with a host template and assertions about created/removed DOM.

---

## 9. Mocking Dependencies

Ways to isolate a unit from collaborators:

| Technique | How | When |
| --- | --- | --- |
| **Provider override with a fake** | `{ provide: ApiService, useValue: fake }` or `useClass: FakeApi` | Most cases |
| **Spy object** | Object with `vi.fn()` members (Jasmine: `createSpyObj`) | Verify calls and control returns |
| **Spy on real instance** | `vi.spyOn(service, 'load').mockReturnValue(of(data))` | Partial mocking |
| **`overrideProvider`** | `TestBed.overrideProvider(ApiService, { useValue: fake })` | For `providedIn: 'root'` services before first use |
| **`overrideComponent`** | Replace component imports/providers/template | Stub child components or component-level providers |
| **HTTP mocking** | `provideHttpClientTesting()` | Network calls (section 10) |
| **Fake timers/clock** | `vi.useFakeTimers()` | Debounce, timeouts |

```ts
const api = { getUsers: vi.fn().mockReturnValue(of([{ id: 1, name: 'Ada' }])) };

await TestBed.configureTestingModule({
  imports: [UsersComponent],
  providers: [{ provide: UserApi, useValue: api }],
}).compileComponents();

const fixture = TestBed.createComponent(UsersComponent);
await fixture.whenStable();
expect(fixture.nativeElement.textContent).toContain('Ada');
expect(api.getUsers).toHaveBeenCalledOnce();
```

Mocking a signal-based store or facade:

```ts
const storeStub = {
  visible: signal([{ id: 1, title: 'a', done: false }]),
  toggle: vi.fn(),
};
providers: [{ provide: TodosStore, useValue: storeStub }]

storeStub.visible.set([]);       // drive the component from the test
```

Component-level providers (`providers: [...]` inside `@Component`) are not affected by module-level `providers` in TestBed; override them with `TestBed.overrideComponent(Cmp, { set: { providers: [...] } })`.

Mocking browser APIs and globals: `vi.stubGlobal('matchMedia', ...)`, or inject them through an `InjectionToken` (`WINDOW`, `LOCAL_STORAGE`) so tests provide a fake, which is a major reason to wrap globals in tokens.

---

## 10. Testing HTTP with HttpTestingController

Never hit the real network in unit tests. `provideHttpClientTesting()` replaces the HTTP backend with a controllable one.

```ts
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';

@Injectable({ providedIn: 'root' })
export class ProductApi {
  private http = inject(HttpClient);
  get(id: number) { return this.http.get<Product>(`/api/products/${id}`); }
  create(p: NewProduct) { return this.http.post<Product>('/api/products', p); }
}

describe('ProductApi', () => {
  let api: ProductApi;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [provideHttpClient(), provideHttpClientTesting()],   // order matters: client first
    });
    api = TestBed.inject(ProductApi);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => httpMock.verify());       // fails if there are unexpected/unflushed requests

  it('GETs a product', () => {
    let result: Product | undefined;
    api.get(7).subscribe(p => (result = p));

    const req = httpMock.expectOne('/api/products/7');
    expect(req.request.method).toBe('GET');
    req.flush({ id: 7, name: 'Pen' });                 // respond

    expect(result).toEqual({ id: 7, name: 'Pen' });
  });

  it('POSTs a new product with the body', () => {
    api.create({ name: 'Ink' }).subscribe();
    const req = httpMock.expectOne(r => r.method === 'POST' && r.url === '/api/products');
    expect(req.request.body).toEqual({ name: 'Ink' });
    req.flush({ id: 1, name: 'Ink' }, { status: 201, statusText: 'Created' });
  });

  it('surfaces server errors', () => {
    let error: HttpErrorResponse | undefined;
    api.get(1).subscribe({ error: e => (error = e) });
    httpMock.expectOne('/api/products/1').flush('Not found', { status: 404, statusText: 'Not Found' });
    expect(error?.status).toBe(404);
  });

  it('surfaces network errors', () => {
    let error: HttpErrorResponse | undefined;
    api.get(1).subscribe({ error: e => (error = e) });
    httpMock.expectOne('/api/products/1').error(new ProgressEvent('error'));
    expect(error).toBeTruthy();
  });
});
```

Methods on the controller: `expectOne(urlOrPredicate)`, `match(...)` (multiple), `expectNone(...)`, `verify()`. On `TestRequest`: `flush(body, opts)`, `error(event, opts)`, `request` (the `HttpRequest`: method, url, body, headers, params), `cancelled`.

Testing interceptors: configure `provideHttpClient(withInterceptors([authInterceptor]))` plus `provideHttpClientTesting()`, make a request, and assert on `req.request.headers.get('Authorization')`.

Testing `httpResource`/`resource`: provide the testing backend the same way, set input signals, then `TestBed.tick()` or `await fixture.whenStable()` and flush the request.

Legacy: `HttpClientTestingModule` (NgModule) did the same; `provideHttpClientTesting()` is the current form.

---

## 11. Testing the Router

### Using `RouterTestingHarness`

Best for routing integration tests: it navigates and renders the routed component in a real router outlet.

```ts
import { provideRouter } from '@angular/router';
import { RouterTestingHarness } from '@angular/router/testing';

describe('routing', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideRouter([
          { path: '', component: HomePage },
          { path: 'users/:id', component: UserPage, canActivate: [authGuard] },
        ]),
      ],
    });
  });

  it('navigates to the user page and binds the param', async () => {
    const harness = await RouterTestingHarness.create();
    const page = await harness.navigateByUrl('/users/42', UserPage);   // returns the routed component instance
    expect(page.id()).toBe('42');                                       // needs withComponentInputBinding() if bound as input
    expect(harness.routeNativeElement?.textContent).toContain('User 42');
  });

  it('redirects unauthenticated users', async () => {
    TestBed.overrideProvider(AuthService, { useValue: { isLoggedIn: () => false } });
    const harness = await RouterTestingHarness.create();
    await harness.navigateByUrl('/users/1');
    expect(TestBed.inject(Router).url).toBe('/login');
  });
});
```

`harness.navigateByUrl(url)` returns the activated component (pass a type to assert it); `harness.detectChanges()` re-renders; `harness.routeDebugElement` and `routeNativeElement` expose the routed DOM. If you use `withComponentInputBinding()` in the app, add it to the test providers too.

### Functional guards and resolvers

```ts
it('allows when logged in', () => {
  TestBed.configureTestingModule({
    providers: [{ provide: AuthService, useValue: { isLoggedIn: () => true } }, provideRouter([])],
  });
  const result = TestBed.runInInjectionContext(() => authGuard({} as any, {} as any));
  expect(result).toBe(true);
});
```

### Components with `routerLink` or `Router`

Provide `provideRouter([])`. To assert navigation without a real route, spy: `const navigate = vi.spyOn(TestBed.inject(Router), 'navigate').mockResolvedValue(true)`.

Legacy: `RouterTestingModule.withRoutes(...)` (deprecated; replace with `provideRouter`).

---

## 12. Testing Forms

### Reactive forms

Mostly unit-test the model and validators; test the template for wiring.

```ts
@Component({
  selector: 'app-login',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <input formControlName="email" />
      @if (form.controls.email.touched && form.controls.email.errors?.['required']) {
        <small class="error">Email required</small>
      }
      <button [disabled]="form.invalid">Login</button>
    </form>
  `,
})
export class LoginComponent {
  submitted = output<{ email: string }>();
  form = new FormGroup({
    email: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.email] }),
  });
  submit() { if (this.form.valid) this.submitted.emit(this.form.getRawValue()); }
}

it('disables the button when invalid and shows errors after touch', async () => {
  const fixture = TestBed.createComponent(LoginComponent);
  await fixture.whenStable();
  const el: HTMLElement = fixture.nativeElement;
  const button = el.querySelector('button')!;
  expect(button.disabled).toBe(true);

  const input = el.querySelector('input')!;
  input.dispatchEvent(new Event('blur'));        // mark touched
  await fixture.whenStable();
  expect(el.querySelector('.error')?.textContent).toContain('Email required');
});

it('emits the value on valid submit', async () => {
  const fixture = TestBed.createComponent(LoginComponent);
  const emitted: unknown[] = [];
  fixture.componentInstance.submitted.subscribe(v => emitted.push(v));

  const input = fixture.nativeElement.querySelector('input') as HTMLInputElement;
  input.value = 'a@b.com';
  input.dispatchEvent(new Event('input'));
  await fixture.whenStable();

  fixture.nativeElement.querySelector('form').dispatchEvent(new Event('submit'));
  expect(emitted).toEqual([{ email: 'a@b.com' }]);
});
```

Validator functions are plain functions: `expect(strongPassword(new FormControl('abc'))).toEqual({ weak: true })`. Async validators: use fake timers or return `of(...)`.

### Template-driven forms (`ngModel`)

`ngModel` writes asynchronously: after changing the model, `await fixture.whenStable()` (or `fakeAsync` + `tick()` in zone-based tests) before reading the DOM or the control.

### Signal Forms

Angular introduced signal-based forms as experimental in v21. The tests follow the same DOM-driven pattern (set the input value, dispatch `input`, await stability) and can also assert directly on the form's signals. Because the API was still evolving, check the docs of your version before relying on specific test helpers (I did not verify them).

---

## 13. Asynchronous Tests

| Tool | Works in | Use |
| --- | --- | --- |
| `async`/`await` + `fixture.whenStable()` | Everything (zone or zoneless; Vitest and Jasmine) | Default for modern tests |
| `done` callback | Jasmine and Vitest (Vitest: prefer promises; `done` is deprecated in newer Vitest) | Old callback style |
| `fakeAsync` + `tick`/`flush`/`flushMicrotasks` | **Requires zone.js** (`zone.js/testing`); **not usable with the Vitest runner** (documented in the v22 typings) | Control virtual time in Karma/Jest-with-zone suites |
| `waitForAsync` | Requires zone.js | Wait for all async work to finish; legacy |
| Vitest fake timers `vi.useFakeTimers()` / `vi.advanceTimersByTime()` | Vitest | Debounce/timeouts in zoneless or Vitest suites |
| Jasmine clock `jasmine.clock().install()` | Jasmine | Same idea |

### async/await

```ts
it('loads users', async () => {
  const fixture = TestBed.createComponent(UsersComponent);
  await fixture.whenStable();                   // waits for HTTP mocks flushed, signals settled
  expect(fixture.nativeElement.querySelectorAll('li').length).toBe(2);
});
```

### fakeAsync (zone.js suites)

```ts
it('debounces search input', fakeAsync(() => {
  const fixture = TestBed.createComponent(SearchComponent);
  fixture.detectChanges();

  const input = fixture.nativeElement.querySelector('input') as HTMLInputElement;
  input.value = 'ang';
  input.dispatchEvent(new Event('input'));

  tick(299);
  expect(searchSpy).not.toHaveBeenCalled();
  tick(1);                                       // 300 ms elapsed
  expect(searchSpy).toHaveBeenCalledWith('ang');

  flush();                                       // run any remaining timers
}));
```

Rules: `fakeAsync` fails at the end if periodic timers remain (`discardPeriodicTasks()`), or pending timers remain (`flush()`). `tick(ms)` advances virtual time and drains microtasks. `flushMicrotasks()` drains only microtasks.

### Fake timers with Vitest

```ts
it('debounces', async () => {
  vi.useFakeTimers();
  // ... trigger input
  await vi.advanceTimersByTimeAsync(300);
  expect(searchSpy).toHaveBeenCalledWith('ang');
  vi.useRealTimers();
});
```

Use `afterEach(() => vi.useRealTimers())` to avoid leaks.

### Testing observables simply

```ts
const value = await firstValueFrom(service.user$);
```

or collect emissions with `toArray()` after completing the source.

---

## 14. Signals Effects and Zoneless in Tests

Signals are synchronous to read, but **effects and template refresh are scheduled**. To observe them:

```ts
it('computed updates', () => {
  const store = TestBed.inject(CounterStore);
  store.inc();
  expect(store.double()).toBe(2);          // computed: synchronous, no CD needed
});

it('effect runs after tick', () => {
  const log: number[] = [];
  TestBed.runInInjectionContext(() => {
    const count = signal(0);
    effect(() => log.push(count()));
    TestBed.tick();                          // run effects now (replaces deprecated flushEffects)
    count.set(1);
    TestBed.tick();
    expect(log).toEqual([0, 1]);
  });
});
```

Component tests: after `fixture.componentRef.setInput(...)` or a click, `await fixture.whenStable()` lets the zoneless scheduler render. `fixture.detectChanges()` is still allowed.

### Running tests zoneless

```ts
TestBed.configureTestingModule({
  providers: [provideZonelessChangeDetection()],
});
```

(or put it in `providersFile` so every test uses it, matching a zoneless app). If your app runs zoneless and your tests use zone-based `fakeAsync` they are testing a different environment than production.

If the app is zone-based and tests still load `zone.js/testing` through the builder's `polyfills`, `fakeAsync` works with Karma/Jasmine setups; with the Vitest runner use fake timers instead.

Testing `resource()`: set the params signal, `TestBed.tick()` or `await fixture.whenStable()`, then flush the HTTP request via `HttpTestingController`.

---

## 15. Component Harnesses

A **component harness** is a test API that models a component's UI semantics (click a button, read a value) so tests do not depend on CSS classes or DOM structure. Angular CDK defines the harness infrastructure and Angular Material ships harnesses for all its components.

```ts
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { MatButtonHarness } from '@angular/material/button/testing';
import { MatInputHarness } from '@angular/material/input/testing';

describe('LoginComponent with Material', () => {
  let loader: HarnessLoader;

  beforeEach(async () => {
    await TestBed.configureTestingModule({ imports: [LoginComponent] }).compileComponents();
    const fixture = TestBed.createComponent(LoginComponent);
    loader = TestbedHarnessEnvironment.loader(fixture);
  });

  it('types and submits', async () => {
    const input = await loader.getHarness(MatInputHarness.with({ placeholder: 'Email' }));
    await input.setValue('a@b.com');
    expect(await input.getValue()).toBe('a@b.com');

    const button = await loader.getHarness(MatButtonHarness.with({ text: 'Login' }));
    expect(await button.isDisabled()).toBe(false);
    await button.click();
  });
});
```

Harness methods are **async** (they auto-run change detection and wait for stability). Use `loader.getHarness`, `getAllHarnesses`, `getHarnessOrNull`, and `locatorFor(...)`.

### Writing your own harness

```ts
import { ComponentHarness, HarnessPredicate } from '@angular/cdk/testing';

export class TodoItemHarness extends ComponentHarness {
  static hostSelector = 'app-todo-item';

  private title = this.locatorFor('.title');
  private deleteBtn = this.locatorFor('button');

  static with(options: { title?: string } = {}) {
    return new HarnessPredicate(TodoItemHarness, options)
      .addOption('title', options.title, (h, t) => HarnessPredicate.stringMatches(h.getTitle(), t));
  }

  async getTitle() { return (await this.title()).text(); }
  async remove() { return (await this.deleteBtn()).click(); }
}
```

Environments: `TestbedHarnessEnvironment` (unit tests), `ProtractorHarnessEnvironment`/Selenium (older e2e), and community Playwright/Cypress adapters. Benefits: tests survive markup refactors, and library authors can ship harnesses for their components.

---

## 16. Testing RxJS with Marbles

Marble tests describe streams over virtual time using `TestScheduler` from `rxjs/testing`. Good for debounce, retry, `switchMap`, timers.

```ts
import { TestScheduler } from 'rxjs/testing';
import { debounceTime, map } from 'rxjs';

describe('streams', () => {
  let scheduler: TestScheduler;
  beforeEach(() => {
    scheduler = new TestScheduler((actual, expected) => expect(actual).toEqual(expected));
  });

  it('debounces: only the last value of a burst is emitted', () => {
    scheduler.run(({ hot, expectObservable }) => {
      const input = hot('a-b-c------|');
      const result = input.pipe(debounceTime(3));
      //   c is at frame 4, debounce 3 frames -> emitted at frame 7
      expectObservable(result).toBe('-------c---|');
    });
  });

  it('maps values over time', () => {
    scheduler.run(({ cold, expectObservable }) => {
      const source = cold('a-b-c|', { a: 1, b: 2, c: 3 });
      const result = source.pipe(map(n => n * 10));
      expectObservable(result).toBe('a-b-c|', { a: 10, b: 20, c: 30 });
    });
  });
});
```

Marble syntax:

| Symbol | Meaning |
| --- | --- |
| `-` | One frame (1 ms of virtual time) |
| `a`, `b`... | Emission of a value (looked up in the values object) |
| `\|` | Completion |
| `#` | Error |
| `^` | Subscription point (hot) |
| `!` | Unsubscription point |
| `(ab)` | Synchronous group |
| `a 10ms b` | Time progression syntax |

Helpers inside `run`: `cold`, `hot`, `expectObservable`, `expectSubscriptions`, `flush`, `time`. Inside `run()` all RxJS time-based operators use the virtual scheduler automatically, and `delay`/`debounceTime` become instantaneous in real time.

Alternatives to marbles: `fakeAsync`/fake timers with a `Subject`, or the `subscribe` + array collection approach. NgRx provides `provideMockActions` for effects, and effects can be tested with marbles or plain `of(...)` streams.

---

## 17. Testing Deferred Blocks

`@defer` blocks load lazily and, by default in tests, are **not** triggered automatically as in production. The `ComponentFixture` exposes them:

```ts
import { DeferBlockState } from '@angular/core/testing';

it('renders the reviews when the defer block completes', async () => {
  const fixture = TestBed.createComponent(ProductPage);
  await fixture.whenStable();

  const [block] = await fixture.getDeferBlocks();
  await block.render(DeferBlockState.Placeholder);
  expect(fixture.nativeElement.textContent).toContain('Loading reviews placeholder');

  await block.render(DeferBlockState.Complete);
  expect(fixture.nativeElement.querySelector('app-reviews')).not.toBeNull();
});
```

States: `Placeholder`, `Loading`, `Complete`, `Error`. `getDeferBlocks()` exists on the fixture (I saw it in the v22 testing types). To make deferred dependencies load in tests the way they do in production use `TestBed.configureTestingModule({ deferBlockBehavior: DeferBlockBehavior.Playthrough })` (the default is `Manual`, where you drive states yourself).

---

## 18. Code Coverage

```bash
ng test --no-watch --coverage
```

Output is in `coverage/` (HTML report: open `coverage/<app>/index.html`). With the Vitest runner, coverage uses `@vitest/coverage-v8` (listed in the CLI's dependency versions; the `istanbul` provider is also listed). Configure with schema options `coverageInclude`, `coverageExclude`, `coverageReporters`, `coverageThresholds`, `coverageWatermarks`.

```json
"options": {
  "coverage": true,
  "coverageThresholds": { "statements": 80, "branches": 70, "functions": 80, "lines": 80 },
  "coverageExclude": ["**/*.routes.ts", "**/main.ts", "**/*.config.ts"]
}
```

(The structure of `coverageThresholds` is from the schema key name; confirm its exact shape in your version.)

Karma coverage: `karma-coverage` and the `reporters`/`coverageReporter` settings in `karma.conf.js`.

Guidance: coverage shows **what is not tested**, not that the tests are good. A high number with weak assertions is worthless. Use thresholds in CI as a floor, focus on logic-heavy code, and do not chase 100 percent by testing trivial getters or framework glue.

---

## 19. End-to-End Testing

E2E tests drive a real browser against a running app, covering routing, auth flows, and integration with a (real or mocked) backend. The Angular CLI no longer ships a default e2e tool (`ng e2e` asks you to pick one; Protractor was removed after being deprecated).

### Playwright (popular choice)

```bash
npm init playwright@latest
```

```ts
// e2e/login.spec.ts
import { test, expect } from '@playwright/test';

test('user can log in and sees the dashboard', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('a@b.com');
  await page.getByLabel('Password').fill('secret');
  await page.getByRole('button', { name: 'Login' }).click();

  await expect(page).toHaveURL(/dashboard/);
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});

test('shows an error for bad credentials (mocked API)', async ({ page }) => {
  await page.route('**/api/login', route => route.fulfill({ status: 401, json: { message: 'Invalid' } }));
  await page.goto('/login');
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page.getByText('Invalid')).toBeVisible();
});
```

Config: `playwright.config.ts` with `webServer: { command: 'npm start', url: 'http://localhost:4200', reuseExistingServer: true }` starts the app for you. Playwright auto-waits for elements and supports multiple browsers, traces and screenshots.

### Cypress

```bash
ng add @cypress/schematic       # adds config and an `ng e2e` target
```

```ts
describe('login', () => {
  it('logs in', () => {
    cy.visit('/login');
    cy.get('input[name=email]').type('a@b.com');
    cy.contains('button', 'Login').click();
    cy.url().should('include', '/dashboard');
  });
});
```

### E2E good practice

- Select by role, label or `data-testid`, not CSS classes or DOM position.
- Keep e2e focused on critical user journeys (login, checkout), not every field validation.
- Seed data or mock network deterministically; avoid fixed `sleep`.
- With SSR/hydration, wait for the app to be interactive before clicking (assert something that appears after hydration, or use Playwright's auto-wait on actionable elements).
- Run in CI headless with traces/screenshots on failure.

---

## 20. Testing Library

`@testing-library/angular` wraps TestBed with a user-centric API: find elements the way users do (role, label, text) and interact through realistic events.

```bash
npm i -D @testing-library/angular @testing-library/user-event @testing-library/jest-dom
```

```ts
import { render, screen } from '@testing-library/angular';
import userEvent from '@testing-library/user-event';

it('increments the counter', async () => {
  const user = userEvent.setup();
  await render(CounterComponent, { inputs: { start: 2 } });

  expect(screen.getByText('Count: 2')).toBeTruthy();
  await user.click(screen.getByRole('button', { name: /increment/i }));
  expect(await screen.findByText('Count: 3')).toBeTruthy();
});
```

`render(Component, { inputs, providers, imports, routes })` configures TestBed, creates the component and returns helpers (`fixture`, `rerender`, `detectChanges`). Query priority recommended by Testing Library: `getByRole` > `getByLabelText` > `getByPlaceholderText` > `getByText` > `getByTestId`. `findBy*` waits (async); `queryBy*` returns null for absence assertions. The `inputs` option and Vitest compatibility depend on the library version; consult its docs (I did not verify them against v22).

---

## 21. Best Practices and Common Errors

### Best practices

1. **Arrange, Act, Assert** in every test; one behavior per test, descriptive names (`it('disables Save when the form is invalid')`).
2. Prefer **user-observable assertions** (DOM text, emitted outputs, navigations) over internal state.
3. **Do not test the framework** (that `@if` works) or private methods; test through the public API.
4. Use **real templates**, stub only heavy or external children and services.
5. Keep **test data builders/factories** (`makeUser({ name: 'A' })`) to avoid noisy fixtures.
6. Avoid **shared mutable state** between tests; create fresh objects in `beforeEach`.
7. For zoneless apps, test zoneless: `provideZonelessChangeDetection()` and `await fixture.whenStable()`.
8. Use **harnesses** for UI libraries; role/label queries for your own components.
9. Run tests in CI with `--no-watch` and coverage thresholds; keep the suite fast (parallel, no real timers or network).
10. Co-locate specs (`x.component.spec.ts` beside `x.component.ts`).

### Common errors

| Error / symptom | Cause | Fix |
| --- | --- | --- |
| `NullInjectorError: No provider for HttpClient` | Missing providers in TestBed | Add `provideHttpClient()` (+ `provideHttpClientTesting()`) |
| `NullInjectorError: No provider for ActivatedRoute` / `Router` | Component uses router, none provided | Add `provideRouter([])` |
| `NG0303`/`NG0304`: "'app-x' is not a known element" or "Can't bind to 'x' since it isn't a known property" | Child component/directive not in `imports` | Import it (or a stub) in the component/TestBed |
| `NG0100: ExpressionChangedAfterItHasBeenChecked` in a test | State changed after `detectChanges()` during the same cycle | Set inputs before the first `detectChanges`; fix data flow in the component |
| View does not update after changing a field on an OnPush component | Component not dirty | Use `setInput`/signals; do not mutate fields |
| Template shows no data | Forgot `fixture.detectChanges()` / `await fixture.whenStable()` | Trigger change detection |
| `Expected one matching request ... found none` | Request fired later, different URL/params, or not subscribed | Check URL string vs predicate, subscribe to the observable, trigger CD for `resource` |
| `Expected no open requests, found 1` (`verify()`) | An unflushed or unexpected request | `flush` it or `expectNone`/fix code |
| `fakeAsync` error: "1 timer(s) still in the queue" | Pending timers at test end | `flush()`, `tick(ms)`, `discardPeriodicTasks()` |
| `Zone is not defined` / `fakeAsync` unusable | zone.js not loaded (zoneless/Vitest) | Use `await fixture.whenStable()` and fake timers |
| "ReferenceError: window/document is not defined" | Node environment without DOM | Ensure jsdom/happy-dom is installed or run in a browser (`--browsers`) |
| Tests pass alone but fail together | Shared state, leaked timers/singletons, module-level variables | Isolate state; reset in `beforeEach`; avoid `providedIn: 'root'` state shared via module vars |
| Test never finishes / times out | Unresolved promise/observable or awaiting `whenStable` with an endless timer | Complete streams, use fake timers, run intervals outside the zone |
| `spyOn` errors "already been spied" (Jasmine) | Spying twice on the same method | Spy once in `beforeEach` or restore after each |
| Cannot override provider after injection | `overrideProvider` called after first `TestBed.inject`/`createComponent` | Call overrides before creating anything |

### Gotchas

- Component-level `providers` shadow module-level test providers; use `overrideComponent`.
- `TestBed.inject` of a `providedIn: 'root'` service returns a fresh instance per test (the injector resets), so state does not leak unless it is module-level.
- When asserting on text, `textContent` includes whitespace; use `.trim()` or `toContain`.
- A `button.click()` on a disabled button does nothing, which is a valid assertion.
- Destroy is automatic after each test, but verify cleanup explicitly with `fixture.destroy()` if the component registers global listeners.

---

## Quick Cheat Sheet

```
Runner (v22):   ng new -> Vitest (builder @angular/build:unit-test, runner: vitest, Node + jsdom/happy-dom)
                Karma + Jasmine still selectable; Jest = community (jest-preset-angular)
Run:            ng test | ng test --no-watch --coverage | --include=... | --browsers=ChromiumHeadless
TestBed:        configureTestingModule({ imports:[Cmp], providers:[...] }); createComponent; inject
Fixture:        detectChanges() | await whenStable() | autoDetectChanges() | componentRef.setInput(n, v)
Query:          nativeElement.querySelector | debugElement.query(By.css/By.directive) | triggerEventHandler
Events:         el.click() | input.value=..; input.dispatchEvent(new Event('input'))
Outputs:        component.out.subscribe(spy)
Mock:           { provide: X, useValue: fake } | vi.fn() / vi.spyOn | TestBed.overrideComponent/Provider
HTTP:           provideHttpClient(), provideHttpClientTesting(); expectOne(url).flush(body); verify()
Router:         provideRouter(routes); RouterTestingHarness.create().navigateByUrl(url, Cmp)
Async:          async/await + whenStable | fakeAsync/tick/flush (zone.js only, not Vitest) | vi.useFakeTimers()
Signals:        TestBed.tick() runs effects; provideZonelessChangeDetection() in providers/providersFile
Harness:        TestbedHarnessEnvironment.loader(fixture); loader.getHarness(MatButtonHarness.with({text}))
Marbles:        new TestScheduler(assert).run(({ cold, hot, expectObservable }) => ...)
Defer:          await fixture.getDeferBlocks(); block.render(DeferBlockState.Complete)
Coverage:       ng test --coverage ; coverageThresholds ; coverageExclude
E2E:            Playwright (npm init playwright) | Cypress (ng add @cypress/schematic)
```

---

## Practice Questions

**1. Which test runner does a freshly generated Angular project use today, and how is it different from the older default?**

<details>
<summary>Answer</summary>

In the v22 CLI, `ng new` defaults to Vitest (the `@angular/build:unit-test` builder, `runner: vitest`), running in Node with happy-dom or jsdom unless browsers are configured. Older projects used Jasmine as the framework with Karma launching real Chrome. Karma and Jasmine are still supported, and Jest is a community option, not an official builder.

</details>

**2. Why does a freshly created component render no data until you do something? What are the options?**

<details>
<summary>Answer</summary>

`TestBed.createComponent` does not run change detection, so bindings and `ngOnInit` effects are not applied. Call `fixture.detectChanges()` (zone-based style) or `await fixture.whenStable()` (zoneless-style, the CLI's v22 template for zoneless projects), or enable `autoDetectChanges()`.

</details>

**3. How do you set an input on a component under test and why not just assign the property?**

<details>
<summary>Answer</summary>

Use `fixture.componentRef.setInput('name', value)`. It works for signal inputs (which are read-only), respects aliases and transforms, mirrors how a template binding sets the value, and marks OnPush components dirty so the view updates. Assigning a field directly bypasses these and may leave an OnPush view stale.

</details>

**4. Write a test that checks an output emits when a button is clicked.**

<details>
<summary>Answer</summary>

```ts
it('emits removed with the id', () => {
  const spy = vi.fn();
  fixture.componentInstance.removed.subscribe(spy);
  fixture.nativeElement.querySelector('button').click();
  expect(spy).toHaveBeenCalledWith(1);
});
```

`output()` emitters are subscribable, and `click()` dispatches a real DOM event that triggers the template listener.

</details>

**5. Show how to test a service that calls `HttpClient.get` and handle verification.**

<details>
<summary>Answer</summary>

Provide `provideHttpClient()` and `provideHttpClientTesting()`, inject the service and `HttpTestingController`, call the method and subscribe, then `const req = httpMock.expectOne('/api/x'); expect(req.request.method).toBe('GET'); req.flush(data);` and assert on the received value. In `afterEach` call `httpMock.verify()` to ensure no unexpected or unflushed requests remain. Use `req.flush(body, { status: 404, statusText: 'Not Found' })` or `req.error(new ProgressEvent('error'))` for failures.

</details>

**6. What is `RouterTestingHarness` and when do you use it instead of mocking Router?**

<details>
<summary>Answer</summary>

It creates a host with a router outlet so you can `await harness.navigateByUrl('/users/42', UserPage)` and get the real routed component instance, then assert on its DOM, params, guards and redirects. Use it for routing integration tests with `provideRouter(routes)`; mock or spy on `Router` only for isolated component tests where you merely need to verify a call to `navigate`.

</details>

**7. When can you use `fakeAsync`, and what do you use otherwise to test a debounced search?**

<details>
<summary>Answer</summary>

`fakeAsync` with `tick`/`flush` requires zone.js (`zone.js/testing`), so it works in Karma/Jasmine or zone-based Jest suites but not with the Vitest runner, as noted in the v22 typings, and not in zoneless setups without zone. Otherwise use `vi.useFakeTimers()` with `vi.advanceTimersByTimeAsync(300)` (or `jasmine.clock()`), or `async`/`await` with `fixture.whenStable()` when the work is promise or HTTP based.

</details>

**8. What problem do component harnesses solve and how do you use one?**

<details>
<summary>Answer</summary>

They decouple tests from DOM structure and CSS by exposing semantic operations (click, getValue, isDisabled). Create a loader with `TestbedHarnessEnvironment.loader(fixture)`, then `await loader.getHarness(MatButtonHarness.with({ text: 'Save' }))` and call async methods like `click()`. Harness calls handle change detection and stability automatically; you can write custom harnesses by extending `ComponentHarness` with a `hostSelector` and `locatorFor`.

</details>

**9. How do you test a component that uses `@defer`?**

<details>
<summary>Answer</summary>

Get the blocks with `await fixture.getDeferBlocks()` and drive them: `await block.render(DeferBlockState.Placeholder | Loading | Complete | Error)` and assert on the DOM after each state. The default behavior in tests is manual control; `deferBlockBehavior: DeferBlockBehavior.Playthrough` in `configureTestingModule` makes blocks behave like production.

</details>

**10. Name three kinds of mistakes that cause flaky or misleading Angular tests and how to avoid them.**

<details>
<summary>Answer</summary>

(1) Relying on real time or network: use fake timers and `HttpTestingController`. (2) Testing implementation details (private fields, CSS classes) instead of user-visible behavior: use role/text queries, harnesses and outputs. (3) Wrong change detection setup, such as forgetting `detectChanges`/`whenStable`, mutating fields of OnPush components, or testing a zoneless app with zone-based `fakeAsync`: use `setInput`, signals, `provideZonelessChangeDetection()` and `await fixture.whenStable()`. Also avoid shared mutable state and hiding template errors with `NO_ERRORS_SCHEMA`.

</details>
