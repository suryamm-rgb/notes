# TypeScript Essentials for Angular

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Angular Needs TypeScript](#1-why-angular-needs-typescript)
2. [Basic Types and Type Inference](#2-basic-types-and-type-inference)
3. [Interfaces and Type Aliases](#3-interfaces-and-type-aliases)
4. [Union, Intersection and Literal Types](#4-union-intersection-and-literal-types)
5. [Enums and Const Objects](#5-enums-and-const-objects)
6. [Classes and Access Modifiers](#6-classes-and-access-modifiers)
7. [Generics](#7-generics)
8. [Strict Mode, Null Safety, Optional Chaining and Nullish Coalescing](#8-strict-mode-null-safety-optional-chaining-and-nullish-coalescing)
9. [Type Guards and Narrowing](#9-type-guards-and-narrowing)
10. [Utility Types](#10-utility-types)
11. [readonly, as const and satisfies](#11-readonly-as-const-and-satisfies)
12. [Template Literal Types and Mapped Types](#12-template-literal-types-and-mapped-types)
13. [Decorators and How Angular Uses Them](#13-decorators-and-how-angular-uses-them)
14. [Modules, Imports and Path Aliases](#14-modules-imports-and-path-aliases)
15. [Async Code: Promises, async/await and Observables](#15-async-code-promises-asyncawait-and-observables)
16. [Common Mistakes](#16-common-mistakes)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. Why Angular Needs TypeScript

Angular is written in TypeScript and its APIs are designed around it. TypeScript adds a **static type system** on top of JavaScript. Types exist only at compile time; the compiler erases them and the browser runs plain JavaScript.

What Angular specifically takes from TypeScript:

| TypeScript feature | Angular usage |
|---|---|
| Classes | Components, services, directives, pipes are classes |
| Decorators | `@Component`, `@Injectable`, `@Input` and others attach metadata |
| Interfaces and types | Shape of API data, models, component contracts |
| Generics | `HttpClient.get<User[]>()`, `signal<number>()`, `InjectionToken<T>` |
| Strict null checks | Catches `undefined` bugs, type-checks templates |
| ES modules | `import`/`export` with the bundler, lazy loading with `import()` |
| Access modifiers | `private`, `protected`, `readonly` on injected services and state |

Example showing most of them at once:

```ts
import { Injectable, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';

export interface User {
  id: number;
  name: string;
  email?: string;
}

@Injectable({ providedIn: 'root' })
export class UserService {
  private readonly http = inject(HttpClient);
  readonly users = signal<User[]>([]);

  load(): void {
    this.http.get<User[]>('/api/users').subscribe((list) => this.users.set(list));
  }
}
```

Everything on this page is checked by the compiler (`tsc` behind `ng build`) and by the Angular Language Service in your editor.

---

## 2. Basic Types and Type Inference

Primitive types:

```ts
const name: string = 'Ada';
const age: number = 36;
const active: boolean = true;
const big: bigint = 10n;
const id: symbol = Symbol('id');
let nothing: null = null;
let notSet: undefined = undefined;
```

Arrays, tuples, objects:

```ts
const ids: number[] = [1, 2, 3];
const names: Array<string> = ['a', 'b'];       // same thing
const pair: [string, number] = ['age', 30];    // tuple: fixed length and positions
const user: { id: number; name: string } = { id: 1, name: 'Ada' };
```

Special types:

| Type | Meaning | Use |
|---|---|---|
| `any` | Turns off checking | Avoid. It spreads silently. |
| `unknown` | Safe "anything"; must narrow before use | Data from outside (JSON, `catch` errors) |
| `void` | A function returns nothing | Event handlers, `ngOnInit(): void` |
| `never` | A value that never occurs | Exhaustive checks, functions that always throw |
| `object` | Any non-primitive | Rare |

**Type inference.** You rarely need to annotate everything; TypeScript infers types from values.

```ts
let count = 0;            // number
count = 'x';              // error

const items = ['a', 'b']; // string[]
const point = { x: 1, y: 2 }; // { x: number; y: number }

function double(n: number) {   // return type inferred as number
  return n * 2;
}
```

Guideline: annotate **function parameters, public API return types and class members that are not initialised with an obvious value**; let inference handle local variables.

```ts
// parameters need types; return type is good documentation
function total(prices: number[]): number {
  return prices.reduce((sum, p) => sum + p, 0);
}
```

Function types and optional or default parameters:

```ts
type Formatter = (value: number, currency?: string) => string;

function format(value: number, currency = 'USD'): string {
  return `${currency} ${value.toFixed(2)}`;
}

function log(message: string, ...tags: string[]): void {
  console.log(message, tags);
}
```

Typing `unknown` safely:

```ts
function parse(json: string): unknown {
  return JSON.parse(json);
}

const data = parse('{"id":1}');
// data.id            // error: 'data' is of type 'unknown'
if (typeof data === 'object' && data !== null && 'id' in data) {
  console.log(data.id);   // OK after narrowing
}
```

---

## 3. Interfaces and Type Aliases

Both describe the shape of data. You will write models for API responses constantly.

```ts
interface Product {
  id: number;
  name: string;
  price: number;
  description?: string;        // optional
  readonly sku: string;        // cannot be reassigned
  tags: string[];
}

type ProductId = number;

type Point = { x: number; y: number };
```

Extending:

```ts
interface Entity {
  id: number;
}

interface Customer extends Entity {
  name: string;
}

type Admin = Customer & { permissions: string[] };  // intersection
```

Index signatures and dictionaries:

```ts
interface Dictionary<T> {
  [key: string]: T;
}

const stock: Record<string, number> = { apple: 3, pear: 0 };
```

Method signatures and call signatures:

```ts
interface Repository<T> {
  getAll(): T[];
  getById(id: number): T | undefined;
  save(item: T): void;
}

interface Comparer<T> {
  (a: T, b: T): number;
}
```

Interface vs type alias:

| Feature | `interface` | `type` |
|---|---|---|
| Object shapes | Yes | Yes |
| Extending | `extends` | `&` intersection |
| Declaration merging | Yes (same name merges) | No |
| Unions, tuples, primitives, mapped types | No | Yes |
| Can be `implements`ed by a class | Yes | Yes (for object types) |

Practical rule: use `interface` for object shapes and public contracts, `type` for unions, tuples and computed types. Many teams pick one for object shapes and stay consistent.

Interfaces vanish at runtime. You cannot use an interface as a DI token or in `instanceof`. Use a class or an `InjectionToken` when you need a runtime value:

```ts
import { InjectionToken } from '@angular/core';

export interface AppConfig {
  apiUrl: string;
}

export const APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');
```

---

## 4. Union, Intersection and Literal Types

A **union** (`A | B`) is "one of these". A **literal type** is an exact value. Together they model states precisely and replace many enums.

```ts
type Status = 'idle' | 'loading' | 'success' | 'error';
type Id = number | string;

function setStatus(s: Status) { /* ... */ }
setStatus('loading');
setStatus('done');      // error: not assignable
```

Nullable values are unions with `null` or `undefined`:

```ts
let selected: User | null = null;
let maybeName: string | undefined;
```

**Discriminated unions** give a state machine the compiler understands. This pattern is excellent for request state in components:

```ts
type LoadState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };

function render(state: LoadState<User[]>): string {
  switch (state.status) {
    case 'idle':    return '';
    case 'loading': return 'Loading...';
    case 'success': return `${state.data.length} users`;   // data is available here
    case 'error':   return state.message;                  // message available here
  }
}
```

Exhaustive checking with `never`:

```ts
function assertNever(x: never): never {
  throw new Error('Unexpected: ' + JSON.stringify(x));
}

function label(s: Status): string {
  switch (s) {
    case 'idle': return 'Idle';
    case 'loading': return 'Loading';
    case 'success': return 'Done';
    case 'error': return 'Failed';
    default: return assertNever(s);   // compile error if a new Status is added and unhandled
  }
}
```

Intersection combines types:

```ts
type WithTimestamps = { createdAt: Date; updatedAt: Date };
type TimestampedUser = User & WithTimestamps;
```

In a template, the same discriminated union narrows inside `@if`:

```html
@if (state().status === 'success') { ... }
```

(Narrowing in templates works for `@if` conditions on the same expression; see the templates note.)

---

## 5. Enums and Const Objects

A TypeScript `enum` creates a real runtime object.

```ts
enum Role {
  Admin,       // 0
  Editor,      // 1
  Viewer,      // 2
}

enum Direction {
  Up = 'UP',
  Down = 'DOWN',
}

const r: Role = Role.Admin;
const d: Direction = Direction.Up;
```

Numeric enums have reverse mapping (`Role[0] === 'Admin'`) and accept any number, which is a known weakness. String enums are safer and are usually preferred when you need an enum at all.

Using an enum in a template needs a class field, because templates can only see class members:

```ts
@Component({ /* ... */ template: `@if (role === Role.Admin) { <p>Admin area</p> }` })
export class Panel {
  protected readonly Role = Role;   // expose the enum to the template
  role: Role = Role.Admin;
}
```

A modern alternative is a **const object plus a derived union type**. It has no extra runtime machinery and works with `isolatedModules`:

```ts
export const ROLE = {
  Admin: 'admin',
  Editor: 'editor',
  Viewer: 'viewer',
} as const;

export type Role = (typeof ROLE)[keyof typeof ROLE];   // 'admin' | 'editor' | 'viewer'

const r: Role = ROLE.Admin;
```

| Option | Runtime object | Type safety | Template use |
|---|---|---|---|
| Numeric enum | Yes | Weak | Expose a field |
| String enum | Yes | Good | Expose a field |
| `const enum` | No (inlined) | Good | Avoid: problematic with `isolatedModules` |
| Union of literals | No | Good | Direct string comparison |
| `as const` object + type | Yes (plain object) | Good | Expose the object |

Avoid `const enum` in Angular projects. Angular's build uses `isolatedModules`, where `const enum` across files is not reliable.

---

## 6. Classes and Access Modifiers

Angular components and services are classes. TypeScript classes extend JavaScript classes with types and modifiers.

```ts
class Account {
  readonly id: number;
  private balance = 0;
  protected owner: string;
  static count = 0;

  constructor(id: number, owner: string) {
    this.id = id;
    this.owner = owner;
    Account.count++;
  }

  deposit(amount: number): void {
    if (amount <= 0) throw new Error('Invalid amount');
    this.balance += amount;
  }

  get total(): number {      // accessor
    return this.balance;
  }
}
```

| Modifier | Accessible from |
|---|---|
| `public` (default) | Anywhere |
| `protected` | The class and subclasses |
| `private` | The class only (compile-time; `#field` is truly private at runtime) |
| `readonly` | Assignable only at declaration or in the constructor |
| `static` | The class itself, not instances |
| `abstract` | Must be implemented by subclasses |

**Parameter properties** declare and assign a field from the constructor parameter. You will see them in legacy Angular code for injected services:

```ts
class Cart {
  constructor(private readonly items: string[], public owner: string) {}
  // equivalent to declaring the fields and assigning them
}

// Legacy Angular constructor injection
@Component({ /* ... */ })
export class OrdersComponent {
  constructor(private http: HttpClient, private route: ActivatedRoute) {}
}
```

Modern Angular uses `inject()` in a field initialiser instead:

```ts
export class Orders {
  private readonly http = inject(HttpClient);
  private readonly route = inject(ActivatedRoute);
}
```

Inheritance and interfaces:

```ts
interface Disposable {
  dispose(): void;
}

abstract class Shape {
  abstract area(): number;
  describe(): string {
    return `Area: ${this.area()}`;
  }
}

class Circle extends Shape implements Disposable {
  constructor(private r: number) { super(); }
  override area(): number {            // `override` required under noImplicitOverride
    return Math.PI * this.r ** 2;
  }
  dispose(): void {}
}
```

Angular components implement lifecycle interfaces to get compiler help:

```ts
import { OnInit, OnDestroy } from '@angular/core';

export class Widget implements OnInit, OnDestroy {
  ngOnInit(): void {}
  ngOnDestroy(): void {}
}
```

**Visibility and templates.** Templates can read `public` and `protected` members (since Angular 14) but not `private` ones. In modern code, make template-used members `protected` and keep the public surface for things other components must call or bind (inputs, outputs).

```ts
export class Counter {
  protected readonly count = signal(0);      // used by template only
  private readonly step = 1;                 // template cannot see this
  increment(): void { this.count.update((c) => c + this.step); }
}
```

Class field gotcha: a field initialiser runs before the constructor body and cannot reference constructor parameter properties in some configurations. Initialise fields that depend on `inject()` carefully; `inject()` works in field initialisers because they run in the injection context.

---

## 7. Generics

Generics let a function, class or interface work with many types while staying type safe. The type is a parameter written in angle brackets.

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}

const n = first([1, 2, 3]);        // number | undefined
const s = first(['a', 'b']);       // string | undefined
```

Generic interfaces and classes:

```ts
interface ApiResponse<T> {
  data: T;
  total: number;
}

class Store<T> {
  private items: T[] = [];
  add(item: T): void { this.items.push(item); }
  all(): readonly T[] { return this.items; }
}

const userStore = new Store<User>();
```

Constraints with `extends`:

```ts
function byId<T extends { id: number }>(items: T[], id: number): T | undefined {
  return items.find((i) => i.id === id);
}

function pluck<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

pluck({ id: 1, name: 'Ada' }, 'name');   // string
pluck({ id: 1, name: 'Ada' }, 'nope');   // error
```

Defaults:

```ts
interface Page<T = unknown> {
  items: T[];
  page: number;
}
```

Where you meet generics in Angular:

```ts
// HttpClient: you tell it what the body looks like (this is an assertion, not validation)
this.http.get<User[]>('/api/users');
this.http.post<User>('/api/users', body);

// Signals
const count = signal<number>(0);
const user = signal<User | null>(null);
const doubled = computed(() => count() * 2);       // Signal<number>

// Signal inputs and outputs
name = input.required<string>();
selected = output<User>();

// Injection tokens
const API_URL = new InjectionToken<string>('API_URL');

// ViewChild/viewChild queries
box = viewChild.required<ElementRef<HTMLDivElement>>('box');

// Reactive forms (typed)
form = new FormGroup({ email: new FormControl('', { nonNullable: true }) });

// Observables
users$: Observable<User[]>;
```

Important: `http.get<User[]>()` does not check the response at runtime. If the server returns something else, TypeScript will not notice. Validate untrusted data (a schema library) if correctness matters.

A reusable generic service:

```ts
export abstract class CrudService<T extends { id: number }> {
  protected readonly http = inject(HttpClient);
  protected abstract readonly url: string;

  getAll() { return this.http.get<T[]>(this.url); }
  getOne(id: number) { return this.http.get<T>(`${this.url}/${id}`); }
  create(item: Omit<T, 'id'>) { return this.http.post<T>(this.url, item); }
  update(item: T) { return this.http.put<T>(`${this.url}/${item.id}`, item); }
  remove(id: number) { return this.http.delete<void>(`${this.url}/${id}`); }
}

@Injectable({ providedIn: 'root' })
export class ProductService extends CrudService<Product> {
  protected readonly url = '/api/products';
}
```

---

## 8. Strict Mode, Null Safety, Optional Chaining and Nullish Coalescing

`"strict": true` in `tsconfig.json` is a bundle of flags. The most important:

| Flag | Effect |
|---|---|
| `strictNullChecks` | `null` and `undefined` are not assignable to other types |
| `noImplicitAny` | Variables and parameters need a type if it cannot be inferred |
| `strictPropertyInitialization` | Class fields must be assigned in the constructor or initialiser |
| `strictFunctionTypes` | Stricter checking of function parameter types |
| `useUnknownInCatchVariables` | `catch (e)` gives `e: unknown` |
| `noImplicitThis` | `this` must have a known type |

Angular adds template checking in `angularCompilerOptions`:

```json
{
  "compilerOptions": { "strict": true },
  "angularCompilerOptions": { "strictTemplates": true }
}
```

(Check your own `tsconfig.json`; a freshly generated Angular 22.3 project from `ng new --defaults` did not include `"strict": true` in the base file I inspected, so confirm and enable it. See the setup note.)

### strictPropertyInitialization and Angular

```ts
export class UserCard {
  user: User;                // error: not definitely assigned
  nick?: string;             // OK: optional, may be undefined
  items: string[] = [];      // OK: initialised
  token!: string;            // definite assignment assertion: "trust me"
}
```

`!` after a field name tells the compiler you will assign it later. It is used for legacy `@Input() user!: User;` and `@ViewChild('x') x!: ElementRef`. Signal inputs avoid the need:

```ts
user = input.required<User>();          // no `!` needed
nick = input<string>();                 // InputSignal<string | undefined>
```

### Optional chaining `?.`

Stops at `null`/`undefined` and returns `undefined`:

```ts
const city = user?.address?.city;          // string | undefined
const first = list?.[0];
const result = callback?.(42);             // call only if defined
```

### Nullish coalescing `??` and assignment `??=`

`??` supplies a fallback only for `null` or `undefined`, unlike `||` which replaces any falsy value (`0`, `''`, `false`).

```ts
const port = config.port ?? 3000;          // port 0 stays 0
const wrong = config.port || 3000;         // port 0 becomes 3000 (bug)

cache.value ??= computeExpensive();        // assign only if null/undefined
```

Both operators also exist in Angular templates:

```html
<p>{{ user?.address?.city ?? 'Unknown' }}</p>
```

### Non-null assertion `!`

`value!` removes `null` and `undefined` from the type without any runtime check. It is a promise to the compiler.

```ts
const el = document.getElementById('app')!;   // will throw later if it is actually null
```

Prefer a real check:

```ts
const el = document.getElementById('app');
if (!el) throw new Error('#app missing');
```

Also usable in templates: `{{ user()!.name }}`. Overuse defeats the point of strict mode.

### Type assertions

```ts
const input = document.querySelector('input') as HTMLInputElement;
const data = JSON.parse(text) as User;       // no validation, just a claim
const el = <HTMLInputElement>node;           // older syntax, not usable in .tsx
```

Prefer narrowing or generics to assertions. `as unknown as T` is a last resort.

---

## 9. Type Guards and Narrowing

Narrowing is how TypeScript refines a union inside a branch.

```ts
function show(value: string | number | null) {
  if (value === null) return;               // narrowed to string | number
  if (typeof value === 'string') {
    value.toUpperCase();                    // string
  } else {
    value.toFixed(2);                       // number
  }
}
```

Built-in narrowing tools:

| Tool | Example |
|---|---|
| `typeof` | `typeof x === 'string'` |
| `instanceof` | `err instanceof HttpErrorResponse` |
| `in` | `'email' in user` |
| Equality | `x === null`, `x === 'a'` |
| Truthiness | `if (user) { ... }` |
| Discriminant property | `state.status === 'success'` |
| Array check | `Array.isArray(x)` |

Common Angular case, error handling:

```ts
this.http.get<User[]>('/api/users').subscribe({
  next: (u) => (this.users = u),
  error: (err: unknown) => {
    if (err instanceof HttpErrorResponse) {
      this.message = `HTTP ${err.status}: ${err.statusText}`;
    } else {
      this.message = 'Unknown error';
    }
  },
});
```

**User-defined type guards** use a return type predicate:

```ts
interface Cat { meow(): void }
interface Dog { bark(): void }

function isCat(pet: Cat | Dog): pet is Cat {
  return 'meow' in pet;
}

function isUser(v: unknown): v is User {
  return typeof v === 'object' && v !== null
    && typeof (v as User).id === 'number'
    && typeof (v as User).name === 'string';
}
```

Filtering arrays with a guard removes `undefined` from the type:

```ts
const values: (string | undefined)[] = ['a', undefined, 'b'];
const strings = values.filter((v): v is string => v !== undefined);   // string[]
```

Assertion functions:

```ts
function assertDefined<T>(v: T | null | undefined, msg: string): asserts v is T {
  if (v == null) throw new Error(msg);
}
```

Narrowing does not survive across callbacks or `await` for mutable properties:

```ts
if (this.user) {
  setTimeout(() => this.user.name, 0);   // error: possibly null; narrowing lost in callback
}
```

Copy to a `const` first.

---

## 10. Utility Types

Built-in generic types that transform other types. You use them for DTOs, forms and update payloads.

| Utility | Meaning | Example |
|---|---|---|
| `Partial<T>` | All properties optional | `Partial<User>` for patches |
| `Required<T>` | All properties required | |
| `Readonly<T>` | All properties readonly | |
| `Pick<T, K>` | Keep only keys K | `Pick<User, 'id' \| 'name'>` |
| `Omit<T, K>` | Remove keys K | `Omit<User, 'id'>` for create payload |
| `Record<K, V>` | Object with keys K and values V | `Record<Status, string>` |
| `Exclude<U, X>` | Remove members from a union | `Exclude<Status, 'idle'>` |
| `Extract<U, X>` | Keep matching union members | |
| `NonNullable<T>` | Remove `null` and `undefined` | |
| `ReturnType<F>` | Return type of a function | |
| `Parameters<F>` | Tuple of parameter types | |
| `Awaited<T>` | Unwrap a Promise | `Awaited<Promise<User>>` is `User` |
| `InstanceType<C>` | Instance type of a class | |

```ts
interface User { id: number; name: string; email: string; role: 'admin' | 'user' }

type NewUser = Omit<User, 'id'>;
type UserPatch = Partial<Omit<User, 'id'>>;
type UserPreview = Pick<User, 'id' | 'name'>;
type RoleLabels = Record<User['role'], string>;

const labels: RoleLabels = { admin: 'Administrator', user: 'Member' };

function patch(id: number, changes: UserPatch) { /* ... */ }
patch(1, { email: 'new@example.com' });
```

Practical Angular examples:

```ts
// Immutable state updates with signals
this.user.update((u) => ({ ...u, name: 'Grace' }));

// Component options
type ButtonVariant = 'primary' | 'secondary' | 'danger';
variantClass: Record<ButtonVariant, string> = {
  primary: 'btn-primary',
  secondary: 'btn-secondary',
  danger: 'btn-danger',
};

// Derive a type from a function
type LoginResult = Awaited<ReturnType<AuthService['login']>>;
```

Indexed access and `keyof`/`typeof`:

```ts
type UserKeys = keyof User;             // 'id' | 'name' | 'email' | 'role'
type Role = User['role'];               // 'admin' | 'user'
const defaults = { page: 1, size: 20 };
type Defaults = typeof defaults;        // { page: number; size: number }
```

---

## 11. readonly, as const and satisfies

### readonly

```ts
interface Settings {
  readonly theme: string;
  readonly features: readonly string[];
}

const ids: readonly number[] = [1, 2, 3];
ids.push(4);                // error
const copy = [...ids, 4];   // OK: make a new array
```

`readonly` is compile-time only. It does not freeze the object at runtime (use `Object.freeze` for that). Use `readonly` on injected services and signals so you cannot accidentally reassign them:

```ts
private readonly http = inject(HttpClient);
protected readonly items = signal<Item[]>([]);   // you update the signal, never reassign the field
```

### as const

Makes literals exact and everything readonly:

```ts
const routes = ['home', 'about', 'contact'] as const;
type RouteName = (typeof routes)[number];         // 'home' | 'about' | 'contact'

const config = { env: 'prod', retries: 3 } as const;
// type: { readonly env: 'prod'; readonly retries: 3 }
```

### satisfies

`satisfies` (TypeScript 4.9) checks a value against a type **without widening** its inferred type. This is ideal for configuration objects such as route tables or lookup maps.

```ts
type Theme = Record<string, string | number[]>;

const palette = {
  red: [255, 0, 0],
  green: '#00ff00',
} satisfies Theme;

palette.red.map((n) => n * 2);       // OK: still known to be number[]
palette.green.toUpperCase();         // OK: still known to be string
// With `: Theme` annotation both would be string | number[] and these calls would error
```

In Angular:

```ts
export const routes = [
  { path: '', component: Home },
  { path: 'about', component: About },
] satisfies Routes;
```

and

```ts
export const appConfig = {
  providers: [provideRouter(routes)],
} satisfies ApplicationConfig;
```

Comparison:

| Technique | Checks against type | Keeps narrow inferred type |
|---|---|---|
| `const x: T = v` | Yes | No (widened to T) |
| `v as T` | Not really (assertion) | No |
| `v satisfies T` | Yes | Yes |
| `v as const` | No | Yes, literal and readonly |

---

## 12. Template Literal Types and Mapped Types

**Template literal types** build string types from other types:

```ts
type Entity = 'user' | 'order';
type Action = 'created' | 'deleted';

type EventName = `${Entity}:${Action}`;
// 'user:created' | 'user:deleted' | 'order:created' | 'order:deleted'

type CssSize = `${number}px` | `${number}rem`;
const w: CssSize = '12px';
const bad: CssSize = '12em';      // error

type ApiUrl = `/api/${string}`;
```

Built-in string helpers: `Uppercase<T>`, `Lowercase<T>`, `Capitalize<T>`, `Uncapitalize<T>`.

```ts
type Getter<T extends string> = `get${Capitalize<T>}`;
type G = Getter<'name'>;          // 'getName'
```

**Mapped types** transform every property of a type:

```ts
type Optional<T> = { [K in keyof T]?: T[K] };           // how Partial works
type Nullable<T> = { [K in keyof T]: T[K] | null };

type Setters<T> = {
  [K in keyof T as `set${Capitalize<string & K>}`]: (value: T[K]) => void;
};

interface Form { name: string; age: number }
type FormSetters = Setters<Form>;
// { setName: (value: string) => void; setAge: (value: number) => void }
```

**Conditional types** choose a type based on a condition:

```ts
type IsArray<T> = T extends unknown[] ? true : false;
type ElementOf<T> = T extends (infer U)[] ? U : never;

type A = ElementOf<string[]>;     // string
```

Practical example, typed event bus for a service:

```ts
type Events = {
  'user:login': { id: number };
  'user:logout': undefined;
};

@Injectable({ providedIn: 'root' })
export class EventBus {
  private listeners: { [K in keyof Events]?: ((p: Events[K]) => void)[] } = {};

  on<K extends keyof Events>(name: K, fn: (payload: Events[K]) => void) {
    (this.listeners[name] ??= []).push(fn);
  }

  emit<K extends keyof Events>(name: K, payload: Events[K]) {
    this.listeners[name]?.forEach((fn) => fn(payload));
  }
}
```

---

## 13. Decorators and How Angular Uses Them

A **decorator** is a function that attaches metadata to, or modifies, a class or class member. It is written as `@name` or `@name(args)` directly above its target. Angular reads the metadata at compile time (AOT) to generate the code that creates components, injects dependencies and wires bindings.

Angular's build enables `"experimentalDecorators": true` in tsconfig, which uses TypeScript's classic decorator implementation (not the TC39 standard decorators). The Angular compiler transforms the decorators during compilation, so you generally do not write your own decorators in application code.

### The four kinds

```ts
// 1. Class decorator
@Component({ selector: 'app-hero', template: '<h2>{{ name }}</h2>' })
export class Hero { name = 'Ada'; }

// 2. Property decorator
export class Child {
  @Input() title = '';                       // legacy input
  @Output() closed = new EventEmitter<void>(); // legacy output
  @ViewChild('box') box!: ElementRef;        // legacy query
  @HostBinding('class.active') active = true;
}

// 3. Method decorator
export class Panel {
  @HostListener('window:resize', ['$event'])
  onResize(event: UIEvent) {}
}

// 4. Parameter decorator (legacy constructor injection)
export class Legacy {
  constructor(@Inject(APP_CONFIG) private config: AppConfig, @Optional() private logger?: Logger) {}
}
```

### Angular's decorators at a glance

| Decorator | Target | Purpose | Modern replacement |
|---|---|---|---|
| `@Component` | class | Component metadata | (still used) |
| `@Directive` | class | Directive metadata | (still used) |
| `@Pipe` | class | Pipe metadata | (still used) |
| `@Injectable` | class | Service, `providedIn` | (still used) |
| `@NgModule` | class | Module | Standalone components |
| `@Input()` | property | Input from parent | `input()` / `input.required()` |
| `@Output()` | property | Event to parent | `output()` |
| `@Input` + `@Output` pair for two-way | property | `[(x)]` | `model()` |
| `@ViewChild`/`@ViewChildren` | property | Query the view | `viewChild()` / `viewChildren()` |
| `@ContentChild`/`@ContentChildren` | property | Query projected content | `contentChild()` / `contentChildren()` |
| `@HostBinding` | property | Bind a host property | `host: { ... }` in metadata |
| `@HostListener` | method | Listen to host events | `host: { '(event)': 'handler()' }` |
| `@Inject(TOKEN)` | parameter | Inject by token | `inject(TOKEN)` |
| `@Optional`, `@Self`, `@SkipSelf`, `@Host` | parameter | DI modifiers | `inject(X, { optional: true, self: true })` |

The signal-based functions (`input()`, `output()`, `model()`, `viewChild()`, `contentChild()`) were introduced as developer preview in v17 and v18 and became stable in v19 (as I recall; confirm on angular.dev). Both styles still work; new code should use the functions. Understand the decorators to read older code.

```ts
// Legacy
@Input() name = '';
@Output() saved = new EventEmitter<string>();

// Modern
name = input('');
saved = output<string>();
```

### How a decorator works (so it is not magic)

A class decorator is a function receiving the class. This is a toy version:

```ts
function Logged(target: Function) {
  console.log('Defined class', target.name);
}

@Logged
class Demo {}
```

A property decorator and a method decorator, written with the classic signatures:

```ts
function ReadOnlyProp(target: object, key: string) {
  Object.defineProperty(target, key, { writable: false });
}

function Measure(target: object, key: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = function (...args: unknown[]) {
    const t = performance.now();
    const result = original.apply(this, args);
    console.log(`${key} took`, performance.now() - t, 'ms');
    return result;
  };
  return descriptor;
}

class Calc {
  @Measure
  sum(a: number, b: number) { return a + b; }
}
```

A decorator factory returns the decorator and takes arguments (`@Component({...})` is a factory):

```ts
function Tag(name: string) {
  return function (target: Function) {
    (target as any).tag = name;
  };
}

@Tag('widget')
class W {}
```

Custom decorators are rare in Angular apps. For cross-cutting needs prefer a service, a directive, an interceptor, or a function.

### Metadata is required at compile time

The Angular compiler needs to **statically analyse** the decorator argument. That is why `@Component({ selector: 'app-' + name })` (computed in a way the compiler cannot resolve) or using non-static values for `imports` fails. Keep metadata as literal objects and static references.

Order of decoration evaluation: property/method/parameter decorators run before the class decorator. This does not usually matter in application code.

### @Injectable

```ts
@Injectable({ providedIn: 'root' })        // one app-wide instance, tree-shakable
export class AuthService {}
```

`@Injectable` is needed on a class that receives injected dependencies **in its constructor** and on services registered with `providedIn`. Components, directives and pipes already carry their own decorators.

---

## 14. Modules, Imports and Path Aliases

TypeScript uses **ES modules**: any file with a top-level `import` or `export` is a module.

```ts
// models/user.ts
export interface User { id: number; name: string }
export const DEFAULT_USER: User = { id: 0, name: 'Guest' };
export default class Helper {}

// somewhere else
import Helper from './models/helper';
import { User, DEFAULT_USER } from './models/user';
import type { User as U } from './models/user';     // type-only: erased completely
import * as models from './models';
export { User } from './models/user';                // re-export
```

Notes:

- Prefer **named exports** in Angular. Default exports make refactoring and auto-import harder (the router's `loadComponent` accepts either, see below).
- `import type` (or `import { type User }`) guarantees the import disappears at runtime. Under `isolatedModules`, re-exporting a type requires `export type { User } from ...`.
- Circular imports between files cause `undefined` at runtime in odd places. Break the cycle by moving shared types to a third file.

### Barrel files

```ts
// features/users/index.ts
export * from './user';
export * from './user.service';
```

Barrels are convenient, but large barrels can hurt tree-shaking and build speed and create cycles. Use them per feature, not for the whole app.

### Dynamic import (lazy loading)

```ts
// returns a Promise; bundler splits this into its own chunk
const { Admin } = await import('./admin/admin');
```

```ts
export const routes: Routes = [
  { path: 'admin', loadComponent: () => import('./admin/admin').then((m) => m.Admin) },
  { path: 'shop', loadChildren: () => import('./shop/shop.routes').then((m) => m.SHOP_ROUTES) },
];
```

### Path aliases

Defined in `tsconfig.json` and understood by the Angular build:

```json
{
  "compilerOptions": {
    "paths": {
      "@app/*": ["./src/app/*"],
      "@shared/*": ["./src/app/shared/*"],
      "@env/*": ["./src/environments/*"]
    }
  }
}
```

```ts
import { UserService } from '@app/core/user.service';
import { Button } from '@shared/button/button';
```

Older TypeScript versions need `"baseUrl": "."` alongside `paths`; check what your TypeScript version expects (TypeScript 6 deprecates `baseUrl`; I did not test every combination). Restart the editor's TS server after changing paths. Aliases only affect compile and bundle time; they do not change how libraries are published.

Module resolution settings you may see: `"moduleResolution": "bundler"` (or `"module": "preserve"` as in the current scaffold) lets TypeScript follow bundler rules, including extensionless relative imports.

---

## 15. Async Code: Promises, async/await and Observables

### Promises and async/await

```ts
async function loadUser(id: number): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return (await res.json()) as User;
}

async function main() {
  try {
    const user = await loadUser(1);
    console.log(user.name);
  } catch (e: unknown) {
    console.error(e instanceof Error ? e.message : e);
  } finally {
    console.log('done');
  }
}

// parallel
const [a, b] = await Promise.all([loadUser(1), loadUser(2)]);
```

An `async` function always returns a `Promise`. `await` is only valid inside `async` functions (and at the top level of ES modules).

Lifecycle hooks can be `async` but Angular will not wait for them. An `ngOnInit` that is `async` returns a Promise that Angular ignores, so errors become unhandled rejections and the first render happens before the awaited work finishes.

```ts
async ngOnInit() {           // works, but Angular does not await it
  this.user = await loadUser(1);
}
```

### Observables (RxJS)

Angular's `HttpClient`, router events and reactive form value changes return **Observables**: lazy streams that can emit many values over time.

|  | Promise | Observable |
|---|---|---|
| Values | One | Zero, one or many |
| Eager or lazy | Eager (starts immediately) | Lazy (starts on subscribe) |
| Cancellable | No | Yes (unsubscribe) |
| Operators | `then`/`catch` | `map`, `filter`, `switchMap`, ... |

```ts
import { Observable, of, from, firstValueFrom } from 'rxjs';
import { map, filter } from 'rxjs/operators';

const nums$: Observable<number> = of(1, 2, 3, 4);

nums$
  .pipe(filter((n) => n % 2 === 0), map((n) => n * 10))
  .subscribe({
    next: (v) => console.log(v),       // 20, 40
    error: (e) => console.error(e),
    complete: () => console.log('done'),
  });

// Bridge to a Promise (RxJS 7+): `toPromise()` is deprecated
const first = await firstValueFrom(nums$);
```

Conventions: Observable variables end with `$` (`users$`). Always unsubscribe from long-lived streams, or use the `async` pipe, `takeUntilDestroyed()`, or convert to a signal with `toSignal()`:

```ts
import { toSignal, takeUntilDestroyed } from '@angular/core/rxjs-interop';

export class Users {
  private readonly http = inject(HttpClient);
  protected readonly users = toSignal(this.http.get<User[]>('/api/users'), { initialValue: [] });

  constructor() {
    interval(1000).pipe(takeUntilDestroyed()).subscribe(console.log);   // unsubscribes on destroy
  }
}
```

(`takeUntilDestroyed()` without arguments must be called in an injection context such as a constructor or field initialiser; elsewhere pass a `DestroyRef`.)

Typing generics with Observables:

```ts
getUser(id: number): Observable<User> {
  return this.http.get<User>(`/api/users/${id}`);
}

search(term: string): Observable<User[]> {
  return this.http.get<User[]>('/api/users', { params: { q: term } });
}
```

---

## 16. Common Mistakes

| Mistake | Why it is a problem | Fix |
|---|---|---|
| Using `any` to silence errors | Loses all safety; spreads through the code | Use `unknown` and narrow, or define an interface |
| Overusing `!` non-null assertion | Runtime `TypeError` the compiler would have caught | Check for `null`, use `?.` and `??`, or `input.required()` |
| Trusting `http.get<User>()` types | Generics there are assertions, not validation | Validate untrusted data or handle missing fields |
| `||` instead of `??` | Replaces `0`, `''`, `false` | Use `??` for null/undefined only |
| Using `const enum` | Breaks with `isolatedModules` | Use string enum or `as const` object |
| Template cannot see a field | It is `private` | Make it `protected` or `public` |
| `readonly` array but mutating with `push` | Compile error | Create a new array, `signal.update(list => [...list, x])` |
| Forgetting `implements OnInit` | Typos like `ngOnInIt` go unnoticed | Implement the interface so the compiler checks the name |
| Assuming types exist at runtime | Interfaces are erased | Use classes or `InjectionToken` for DI and `instanceof` |
| Passing a method as callback losing `this` | `this` becomes undefined | Arrow functions or class field arrow methods |
| Mutating objects held in signals | Signal does not notice | Replace the value with a new object or array |
| Async `ngOnInit` expecting Angular to wait | It does not | Use signals/Observables and let the template react |
| Decorator metadata computed dynamically | AOT compiler cannot analyse | Use static literals |
| Mixing numeric enums with arbitrary numbers | Any number is assignable | Prefer string unions |

---

## Quick Cheat Sheet

```ts
// Types
let a: string | number;  let b: string[];  let c: [string, number];
type Status = 'idle' | 'loading';
interface User { id: number; name?: string; readonly sku: string }

// Null safety
user?.address?.city;   value ?? 'default';   x ??= 1;   el!;   (v as T)

// Narrowing
typeof x === 'string';  x instanceof Error;  'key' in obj;  v is User

// Generics
function id<T>(x: T): T { return x; }     class Box<T extends { id: number }> {}

// Utility
Partial<T>  Required<T>  Readonly<T>  Pick<T,K>  Omit<T,K>  Record<K,V>
ReturnType<F>  Awaited<T>  NonNullable<T>  Exclude<U,X>  Extract<U,X>

// Const tricks
const x = { a: 1 } as const;    const y = { a: 1 } satisfies Record<string, number>;

// Classes
class A { private x = 1; protected y = 2; readonly z = 3; static s = 4 }

// Angular decorators and modern replacements
@Component  @Directive  @Pipe  @Injectable            // still used
@Input() -> input()      @Output() -> output()          // signal APIs
@ViewChild -> viewChild() @HostBinding/@HostListener -> host: {}
constructor(private s: S) {} -> private s = inject(S)
```

| Concept | Rule of thumb |
|---|---|
| `unknown` vs `any` | Prefer `unknown` and narrow |
| `interface` vs `type` | Interfaces for object shapes, `type` for unions and computed types |
| Enums | Prefer string unions or `as const` objects |
| `satisfies` | Validate without losing literal types |
| Observables | Name with `$`, avoid manual subscriptions, bridge with `toSignal` |
| Decorators | Angular reads them statically; keep arguments literal |
| Path aliases | `paths` in `tsconfig.json`, restart the TS server |

---

## Practice Questions

1. What is the difference between `unknown` and `any`, and which should you use for an error caught in `catch`?

<details><summary>Answer</summary>

`any` disables type checking entirely. `unknown` accepts any value but you must narrow it (with `typeof`, `instanceof`, a type guard) before using it. Under `strict`, `catch (e)` gives `e: unknown`, so narrow with `e instanceof Error` or `e instanceof HttpErrorResponse` before reading properties.

</details>

2. Why does `const port = config.port || 3000` have a bug when `port` can legitimately be `0`, and how do you fix it?

<details><summary>Answer</summary>

`||` replaces any falsy value (`0`, `''`, `false`, `NaN`) with the fallback, so `0` becomes `3000`. Use nullish coalescing: `config.port ?? 3000`, which only substitutes for `null` or `undefined`.

</details>

3. Write a discriminated union for request state and explain why it is useful.

<details><summary>Answer</summary>

```ts
type LoadState<T> =
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };
```

The `status` property is the discriminant. When you check `state.status === 'success'`, TypeScript narrows the type so `data` is available, and in the `'error'` branch `message` is available. It makes impossible states unrepresentable and supports exhaustive `switch` checks with `never`.

</details>

4. What does `satisfies` do that a type annotation does not?

<details><summary>Answer</summary>

`value satisfies T` verifies that the value is compatible with `T` but keeps the value's narrower inferred type. An annotation `const v: T = value` widens the type to `T`. For example, with `satisfies Record<string, string | number[]>`, a property inferred as `number[]` can still call `.map` without further narrowing.

</details>

5. Why can't you use an `interface` as a dependency injection token, and what do you use instead?

<details><summary>Answer</summary>

Interfaces are erased during compilation, so nothing exists at runtime for the injector to use as a key. Use a class (which exists at runtime) or an `InjectionToken<T>`: `export const APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');` and `inject(APP_CONFIG)`.

</details>

6. Name the legacy decorators and their modern signal-based or function-based replacements.

<details><summary>Answer</summary>

`@Input()` becomes `input()` or `input.required()`; `@Output()` with `EventEmitter` becomes `output()`; a two-way input/output pair becomes `model()`; `@ViewChild`/`@ViewChildren` become `viewChild()`/`viewChildren()`; `@ContentChild`/`@ContentChildren` become `contentChild()`/`contentChildren()`; `@HostBinding` and `@HostListener` become entries in the `host` metadata; constructor parameter decorators like `@Inject` become `inject(TOKEN)` with options for `optional`, `self`, `skipSelf`, `host`. `@Component`, `@Directive`, `@Pipe` and `@Injectable` remain.

</details>

7. What does the `!` in `@Input() user!: User;` mean, and why is it not needed with `input.required<User>()`?

<details><summary>Answer</summary>

It is a definite assignment assertion, telling the compiler the property will be assigned before use even though it is not initialised (needed under `strictPropertyInitialization`). It performs no runtime check. `input.required<User>()` creates a signal that Angular guarantees is set when read, and the compiler errors if the parent does not bind it, so no assertion is needed.

</details>

8. Why does Angular require `experimentalDecorators` and static decorator metadata?

<details><summary>Answer</summary>

Angular's compiler uses TypeScript's classic decorator form and analyses decorator arguments at build time (AOT) to generate component factories, DI info and template bindings. Because it reads them statically, the arguments must be literal or statically resolvable; dynamically computed metadata cannot be analysed.

</details>

9. Given `interface User { id: number; name: string; email: string }`, write types for a create payload (no id) and for a patch (any subset of fields except id).

<details><summary>Answer</summary>

```ts
type NewUser = Omit<User, 'id'>;
type UserPatch = Partial<Omit<User, 'id'>>;
```

`Omit` removes the key, and `Partial` makes all remaining properties optional.

</details>

10. Why should you not rely on `this.http.get<User[]>(url)` to guarantee the response shape, and what is the Promise-bridging function recommended instead of `toPromise()`?

<details><summary>Answer</summary>

The generic argument only tells the compiler what type to assume; no runtime validation happens, so a server returning a different shape still passes through typed as `User[]`. Validate untrusted data if it matters. To convert an Observable to a Promise in RxJS 7+, use `firstValueFrom(obs$)` (or `lastValueFrom`), since `toPromise()` is deprecated.

</details>
