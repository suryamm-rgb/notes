# React with TypeScript

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why TypeScript with React](#1-why-typescript-with-react)
2. [Project Setup and tsconfig](#2-project-setup-and-tsconfig)
3. [Typing Components and Props](#3-typing-components-and-props)
4. [Typing Children](#4-typing-children)
5. [Typing useState](#5-typing-usestate)
6. [Typing Events](#6-typing-events)
7. [Typing Refs](#7-typing-refs)
8. [Typing useReducer](#8-typing-usereducer)
9. [Typing Context](#9-typing-context)
10. [Typing Other Hooks and Custom Hooks](#10-typing-other-hooks-and-custom-hooks)
11. [Generic Components](#11-generic-components)
12. [Utility Types for React](#12-utility-types-for-react)
13. [Discriminated Unions and Polymorphic Components](#13-discriminated-unions-and-polymorphic-components)
14. [Typing Data Fetching and API Responses](#14-typing-data-fetching-and-api-responses)
15. [Common Patterns and Pitfalls](#15-common-patterns-and-pitfalls)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. Why TypeScript with React

TypeScript adds a static type system on top of JavaScript. For React it gives you:

- Autocomplete for props, state and hook return values.
- Compile-time errors when you pass a wrong prop, forget a required prop, or misuse an event.
- Safer refactors: rename a prop and the compiler shows every place that must change.
- Living documentation: the props type of a component is its contract.

```tsx
// Without types: nothing stops a typo or a wrong value at build time
function Badge({ label, color }) {
  return <span style={{ color }}>{label}</span>;
}

// With types: <Badge lable="x" /> is a compile error
type BadgeProps = {
  label: string;
  color?: string; // optional
};

function Badge({ label, color = "black" }: BadgeProps) {
  return <span style={{ color }}>{label}</span>;
}
```

Important idea: types exist only at compile time. They are erased in the output JavaScript, so they cost nothing at runtime, but they also do not validate data that arrives at runtime (API responses, URL params). That needs runtime validation (see section 14).

---

## 2. Project Setup and tsconfig

### Creating a project

```bash
# Vite (recommended for SPAs)
npm create vite@latest my-app -- --template react-ts

# Next.js (TypeScript is offered during setup)
npx create-next-app@latest my-app --typescript
```

### File extensions

- `.ts` for files without JSX (utilities, hooks that return no JSX, types).
- `.tsx` for files containing JSX (components).

### Typical tsconfig for a React app

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "skipLibCheck": true,
    "isolatedModules": true,
    "noEmit": true,
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] }
  },
  "include": ["src"]
}
```

Key options:

| Option | Why it matters |
|---|---|
| `strict: true` | Turns on `strictNullChecks`, `noImplicitAny`, etc. Always enable it. |
| `jsx: "react-jsx"` | Modern JSX transform; you do not need `import React` in every file. |
| `noUncheckedIndexedAccess` | `arr[0]` becomes `T or undefined`, which forces you to handle missing items. |
| `isolatedModules` | Required by Vite/Babel/SWC; each file must be compilable alone. |
| `paths` | Enables import aliases such as `@/components/Button`. |

### Installing types

React itself ships no types. Install them as dev dependencies:

```bash
npm install -D typescript @types/react @types/react-dom
```

---

## 3. Typing Components and Props

### Plain function with a props type (recommended)

```tsx
type GreetingProps = {
  name: string;
  age?: number;                 // optional: type is number | undefined
  onGreet: (name: string) => void;
};

function Greeting({ name, age, onGreet }: GreetingProps) {
  return (
    <button onClick={() => onGreet(name)}>
      Hello {name}
      {age !== undefined && ` (${age})`}
    </button>
  );
}
```

The return type is inferred as `JSX.Element`. You usually do not need to annotate it.

### `type` vs `interface`

Both work for props.

```tsx
interface CardProps {
  title: string;
}

type CardProps2 = {
  title: string;
};
```

Rules of thumb:

- Use `type` by default: it supports unions, intersections, mapped types.
- Use `interface` when you want declaration merging or class-style `extends`.
- Be consistent inside a codebase.

### Extending props

```tsx
type BaseProps = { id: string };

// Intersection
type UserCardProps = BaseProps & { name: string };

// Interface extends
interface AdminCardProps extends BaseProps {
  permissions: string[];
}
```

### Typing function props (callbacks)

```tsx
type SearchBoxProps = {
  onSearch: (query: string) => void;                 // returns nothing
  onValidate: (query: string) => boolean;            // returns boolean
  onSubmit?: (event: React.FormEvent<HTMLFormElement>) => void;
};
```

### Default values

```tsx
type ButtonProps = {
  variant?: "primary" | "secondary";
  size?: "sm" | "md" | "lg";
};

function Button({ variant = "primary", size = "md" }: ButtonProps) {
  // variant is narrowed to "primary" | "secondary" (never undefined) inside the body
  return <button className={`btn btn-${variant} btn-${size}`}>Click</button>;
}
```

### Avoid `React.FC` by default

You may see `const Comp: React.FC<Props> = ...`. It was popular, but plain functions are preferred today:

- Since React 18 types, `React.FC` no longer adds implicit `children`.
- It makes generic components awkward and defaultProps typing confusing.
- A plain function with typed parameter is simpler and just as safe.

```tsx
// Works, but not preferred
const Title: React.FC<{ text: string }> = ({ text }) => <h1>{text}</h1>;

// Preferred
function Title({ text }: { text: string }) {
  return <h1>{text}</h1>;
}
```

### Literal unions instead of strings

```tsx
type Status = "idle" | "loading" | "success" | "error";

function StatusDot({ status }: { status: Status }) {
  // status === "loadin" would be a compile error
  return <span data-status={status} />;
}
```

---

## 4. Typing Children

### `React.ReactNode` (most common)

`ReactNode` accepts anything React can render: elements, strings, numbers, `null`, `undefined`, booleans, arrays and fragments.

```tsx
type PanelProps = {
  title: string;
  children: React.ReactNode;
};

function Panel({ title, children }: PanelProps) {
  return (
    <section>
      <h2>{title}</h2>
      {children}
    </section>
  );
}

<Panel title="Hi">text</Panel>;                  // ok
<Panel title="Hi"><p>para</p></Panel>;           // ok
<Panel title="Hi">{null}</Panel>;                // ok
```

### `PropsWithChildren`

A helper that adds `children?: ReactNode` to your props type.

```tsx
import type { PropsWithChildren } from "react";

type CardProps = PropsWithChildren<{ title: string }>;

function Card({ title, children }: CardProps) {
  return (
    <div>
      <h3>{title}</h3>
      {children}
    </div>
  );
}
```

### Restricting children

```tsx
// Only a single React element (not text, not arrays)
type WrapperProps = { children: React.ReactElement };

// Only a string
type LabelProps = { children: string };

// A render-prop function as children
type MouseTrackerProps = {
  children: (pos: { x: number; y: number }) => React.ReactNode;
};

function MouseTracker({ children }: MouseTrackerProps) {
  const [pos, setPos] = React.useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={(e) => setPos({ x: e.clientX, y: e.clientY })}>
      {children(pos)}
    </div>
  );
}

<MouseTracker>{({ x, y }) => <p>{x},{y}</p>}</MouseTracker>;
```

### Inspecting the difference

| Type | Accepts |
|---|---|
| `ReactNode` | Almost anything renderable (widest) |
| `ReactElement` | A JSX element only (`<div />`) |
| `JSX.Element` | The result of a JSX expression (same idea as `ReactElement`) |
| `string` | Text only |

---

## 5. Typing useState

### Inference works for simple values

```tsx
const [count, setCount] = useState(0);        // number
const [name, setName] = useState("");         // string
const [open, setOpen] = useState(false);      // boolean

setCount("5"); // error: string is not assignable to number
```

### Provide a generic when the initial value is not representative

```tsx
type User = { id: number; name: string };

// null initially, User later
const [user, setUser] = useState<User | null>(null);

// Empty array would be inferred as never[], so be explicit
const [users, setUsers] = useState<User[]>([]);

// Union for finite states
const [status, setStatus] = useState<"idle" | "loading" | "error">("idle");
```

### Narrowing before use

```tsx
function Profile() {
  const [user, setUser] = useState<User | null>(null);

  if (!user) return <p>Loading...</p>;   // narrowing: user is User after this line

  return <h1>{user.name}</h1>;
}
```

### Functional updates are typed too

```tsx
setCount((prev) => prev + 1);                  // prev: number
setUsers((prev) => [...prev, newUser]);        // prev: User[]
```

### Lazy initialiser

```tsx
const [data, setData] = useState<Config>(() => readConfigFromStorage());
// The function runs only on the first render
```

### Complex state shape

```tsx
type FormState = {
  email: string;
  password: string;
  remember: boolean;
};

const [form, setForm] = useState<FormState>({
  email: "",
  password: "",
  remember: false,
});

// Updating one field with a generic key helper
function setField<K extends keyof FormState>(key: K, value: FormState[K]) {
  setForm((prev) => ({ ...prev, [key]: value }));
}

setField("email", "a@b.com"); // ok
setField("remember", "yes");  // error: string is not boolean
```

The helper uses `keyof` and indexed access types so that the value type is tied to the key. This is one of the most useful TypeScript patterns in React.

---

## 6. Typing Events

React wraps native events in synthetic events. Their types live in the `React` namespace and take the element type as a generic.

### Common event types

| Event | Type |
|---|---|
| Click | `React.MouseEvent<HTMLButtonElement>` |
| Input change | `React.ChangeEvent<HTMLInputElement>` |
| Select change | `React.ChangeEvent<HTMLSelectElement>` |
| Textarea change | `React.ChangeEvent<HTMLTextAreaElement>` |
| Form submit | `React.FormEvent<HTMLFormElement>` |
| Key press | `React.KeyboardEvent<HTMLInputElement>` |
| Focus / Blur | `React.FocusEvent<HTMLInputElement>` |
| Drag | `React.DragEvent<HTMLDivElement>` |
| Clipboard | `React.ClipboardEvent<HTMLInputElement>` |

### Inline handlers infer automatically

```tsx
<input onChange={(e) => console.log(e.target.value)} />
// e is inferred as React.ChangeEvent<HTMLInputElement>
```

### Extracted handlers need explicit types

```tsx
function SignupForm() {
  const [email, setEmail] = useState("");

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setEmail(e.target.value);              // e.target.value is string
  };

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();                    // stop the browser reload
    console.log("submit", email);
  };

  const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === "Escape") setEmail("");
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={email} onChange={handleChange} onKeyDown={handleKeyDown} />
      <button type="submit">Join</button>
    </form>
  );
}
```

### Handler type aliases

Instead of naming the event, you can type the handler as a whole.

```tsx
const handleClick: React.MouseEventHandler<HTMLButtonElement> = (e) => {
  console.log(e.currentTarget.name);   // currentTarget is the button
};

const handleChange: React.ChangeEventHandler<HTMLInputElement> = (e) => {
  setEmail(e.target.value);
};
```

### `target` vs `currentTarget`

- `e.currentTarget` is the element the handler is attached to; its type is the generic you gave (`HTMLButtonElement`).
- `e.target` is whatever element was actually clicked and is typed as `EventTarget` (for generic mouse events) or the element type for change events.

```tsx
function List() {
  const onClick = (e: React.MouseEvent<HTMLUListElement>) => {
    const li = (e.target as HTMLElement).closest("li"); // cast needed for target
    console.log(li?.dataset.id);
  };
  return (
    <ul onClick={onClick}>
      <li data-id="1">One</li>
    </ul>
  );
}
```

### Props that accept handlers

```tsx
type SearchProps = {
  onChange: (value: string) => void;   // simpler API: pass the value, not the event
};

function Search({ onChange }: SearchProps) {
  return <input onChange={(e) => onChange(e.target.value)} />;
}
```

Passing the value instead of the event keeps the child API independent of the DOM.

---

## 7. Typing Refs

### DOM refs with `useRef`

Pass the element type and `null` as the initial value. The ref is `RefObject<T>` with `current: T | null` (React 19 types: `RefObject<T | null>`).

```tsx
function FocusInput() {
  const inputRef = useRef<HTMLInputElement>(null);

  useEffect(() => {
    inputRef.current?.focus();            // current may be null before mount
  }, []);

  return <input ref={inputRef} />;
}
```

Common element types: `HTMLDivElement`, `HTMLButtonElement`, `HTMLInputElement`, `HTMLFormElement`, `HTMLCanvasElement`, `HTMLVideoElement`.

### Mutable value refs

When the initial value is not `null`, the ref holds a mutable box that does not trigger renders.

```tsx
function Timer() {
  const idRef = useRef<number | undefined>(undefined);
  const renders = useRef(0);               // MutableRefObject<number>

  renders.current += 1;                    // allowed because it is a value ref

  useEffect(() => {
    idRef.current = window.setInterval(() => console.log("tick"), 1000);
    return () => clearInterval(idRef.current);
  }, []);

  return null;
}
```

### Forwarding refs

React 19 lets function components receive `ref` as a normal prop.

```tsx
// React 19
type FancyInputProps = React.ComponentPropsWithRef<"input"> & { label: string };

function FancyInput({ label, ref, ...rest }: FancyInputProps) {
  return (
    <label>
      {label}
      <input ref={ref} {...rest} />
    </label>
  );
}
```

For React 18 and older, use `forwardRef`:

```tsx
const FancyInput18 = React.forwardRef<HTMLInputElement, { label: string }>(
  function FancyInput18({ label }, ref) {
    return (
      <label>
        {label}
        <input ref={ref} />
      </label>
    );
  }
);
```

### Exposing an imperative handle

```tsx
type ModalHandle = {
  open: () => void;
  close: () => void;
};

const Modal = React.forwardRef<ModalHandle, { children: React.ReactNode }>(
  function Modal({ children }, ref) {
    const [show, setShow] = useState(false);

    useImperativeHandle(ref, () => ({
      open: () => setShow(true),
      close: () => setShow(false),
    }));

    return show ? <div role="dialog">{children}</div> : null;
  }
);

function App() {
  const modalRef = useRef<ModalHandle>(null);
  return (
    <>
      <button onClick={() => modalRef.current?.open()}>Open</button>
      <Modal ref={modalRef}>Hello</Modal>
    </>
  );
}
```

---

## 8. Typing useReducer

Model the state and actions, then the reducer. A discriminated union for actions gives exhaustive checking.

```tsx
type State = {
  items: string[];
  loading: boolean;
};

type Action =
  | { type: "add"; item: string }
  | { type: "remove"; index: number }
  | { type: "loading"; value: boolean }
  | { type: "reset" };

const initialState: State = { items: [], loading: false };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "add":
      return { ...state, items: [...state.items, action.item] };  // action is narrowed
    case "remove":
      return { ...state, items: state.items.filter((_, i) => i !== action.index) };
    case "loading":
      return { ...state, loading: action.value };
    case "reset":
      return initialState;
    default: {
      // Exhaustiveness check: if you add a new action and forget a case,
      // `action` is no longer `never` and this line fails to compile.
      const _exhaustive: never = action;
      return state;
    }
  }
}

function Shopping() {
  const [state, dispatch] = useReducer(reducer, initialState);

  dispatch({ type: "add", item: "milk" });   // ok
  dispatch({ type: "add" });                 // error: item is missing
  dispatch({ type: "explode" });             // error: not in the union

  return <p>{state.items.length}</p>;
}
```

Tip: `dispatch` has the type `React.Dispatch<Action>`; use that when passing it as a prop.

```tsx
type ToolbarProps = { dispatch: React.Dispatch<Action> };
```

---

## 9. Typing Context

### The null default problem

`createContext` needs a default value. If you have no sensible default, using `null` forces consumers to check for it. A custom hook that throws gives a clean, non-null API.

```tsx
import { createContext, useContext, useState, type ReactNode } from "react";

type Theme = "light" | "dark";

type ThemeContextValue = {
  theme: Theme;
  toggle: () => void;
};

// 1. Create the context with null as default
const ThemeContext = createContext<ThemeContextValue | null>(null);

// 2. Provider component
export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");

  const value: ThemeContextValue = {
    theme,
    toggle: () => setTheme((t) => (t === "light" ? "dark" : "light")),
  };

  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}

// 3. Consumer hook that guarantees non-null
export function useTheme(): ThemeContextValue {
  const ctx = useContext(ThemeContext);
  if (ctx === null) {
    throw new Error("useTheme must be used inside <ThemeProvider>");
  }
  return ctx;                        // narrowed to ThemeContextValue
}
```

Usage:

```tsx
function ThemeButton() {
  const { theme, toggle } = useTheme();   // never null for the caller
  return <button onClick={toggle}>Current: {theme}</button>;
}
```

### Context with a reducer

```tsx
type CartContextValue = {
  state: State;
  dispatch: React.Dispatch<Action>;
};

const CartContext = createContext<CartContextValue | null>(null);

export function CartProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(reducer, initialState);
  // memoize to avoid re-rendering all consumers on unrelated parent renders
  const value = useMemo(() => ({ state, dispatch }), [state]);
  return <CartContext.Provider value={value}>{children}</CartContext.Provider>;
}
```

### React 19 note

In React 19 you can render `<ThemeContext value={value}>` directly, without `.Provider`. Types are the same.

---

## 10. Typing Other Hooks and Custom Hooks

### useMemo and useCallback

Return types are inferred from the function. Annotate only when inference is not enough.

```tsx
const total = useMemo(() => items.reduce((s, i) => s + i.price, 0), [items]); // number

const sorted = useMemo<Item[]>(() => [...items].sort(byName), [items]);

const onSelect = useCallback((id: number) => {
  console.log(id);
}, []);   // (id: number) => void
```

### useEffect

Effects return `void` or a cleanup function. Do not make the callback `async` directly.

```tsx
useEffect(() => {
  let cancelled = false;

  async function load() {
    const res = await fetch("/api/user");
    const data: User = await res.json();
    if (!cancelled) setUser(data);
  }
  load();

  return () => {
    cancelled = true;       // cleanup function
  };
}, []);

// Wrong: async callback returns a Promise, which is not allowed
// useEffect(async () => { ... }, []);
```

### useTransition and useDeferredValue

```tsx
const [isPending, startTransition] = useTransition(); // [boolean, (cb) => void]
const deferred = useDeferredValue(query);             // same type as query
```

### Custom hook returning a tuple

By default a returned array literal is inferred as `(A | B)[]`, which is wrong. Use `as const` or an explicit tuple type.

```tsx
// Wrong inference: (boolean | (() => void))[]
function useToggleBad(initial = false) {
  const [on, setOn] = useState(initial);
  return [on, () => setOn((v) => !v)];
}

// Correct: as const gives a readonly tuple
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn((v) => !v), []);
  return [on, toggle] as const;     // readonly [boolean, () => void]
}

const [open, toggleOpen] = useToggle();
```

Or return an object for more than two values, which is easier to extend:

```tsx
function useCounter(initial = 0) {
  const [count, setCount] = useState(initial);
  return {
    count,
    increment: () => setCount((c) => c + 1),
    decrement: () => setCount((c) => c - 1),
    reset: () => setCount(initial),
  };
}
```

### Generic custom hook

```tsx
function useLocalStorage<T>(key: string, initial: T) {
  const [value, setValue] = useState<T>(() => {
    const raw = localStorage.getItem(key);
    return raw ? (JSON.parse(raw) as T) : initial;   // JSON.parse returns any: cast on purpose
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}

const [theme, setTheme] = useLocalStorage<"light" | "dark">("theme", "light");
const [ids, setIds] = useLocalStorage("ids", [] as number[]);
```

### Hook with options object and return type

```tsx
type UseFetchResult<T> =
  | { status: "loading"; data: undefined; error: undefined }
  | { status: "success"; data: T; error: undefined }
  | { status: "error"; data: undefined; error: Error };

function useFetch<T>(url: string): UseFetchResult<T> {
  const [state, setState] = useState<UseFetchResult<T>>({
    status: "loading",
    data: undefined,
    error: undefined,
  });

  useEffect(() => {
    const controller = new AbortController();
    fetch(url, { signal: controller.signal })
      .then((r) => {
        if (!r.ok) throw new Error(`HTTP ${r.status}`);
        return r.json() as Promise<T>;
      })
      .then((data) => setState({ status: "success", data, error: undefined }))
      .catch((error: Error) => {
        if (error.name !== "AbortError") {
          setState({ status: "error", data: undefined, error });
        }
      });
    return () => controller.abort();
  }, [url]);

  return state;
}
```

The discriminated union means that checking `status === "success"` narrows `data` to `T`.

---

## 11. Generic Components

Generics let a component work with many data shapes while keeping the relationship between props.

### A typed list

```tsx
type ListProps<T> = {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  getKey: (item: T) => string | number;
};

function List<T>({ items, renderItem, getKey }: ListProps<T>) {
  return (
    <ul>
      {items.map((item) => (
        <li key={getKey(item)}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}

// T is inferred as { id: number; name: string }
<List
  items={[{ id: 1, name: "Ann" }]}
  getKey={(u) => u.id}
  renderItem={(u) => <b>{u.name}</b>}   // u is typed
/>;
```

### Constraining the generic

```tsx
type Identifiable = { id: string | number };

type TableProps<T extends Identifiable> = {
  rows: T[];
  columns: { header: string; render: (row: T) => React.ReactNode }[];
};

function Table<T extends Identifiable>({ rows, columns }: TableProps<T>) {
  return (
    <table>
      <thead>
        <tr>{columns.map((c) => <th key={c.header}>{c.header}</th>)}</tr>
      </thead>
      <tbody>
        {rows.map((row) => (
          <tr key={row.id}>                          {/* row.id is guaranteed */}
            {columns.map((c) => <td key={c.header}>{c.render(row)}</td>)}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

### Generic select with key-of

```tsx
type SelectProps<T, K extends keyof T> = {
  options: T[];
  valueKey: K;                       // must be a real key of T
  labelKey: keyof T;
  onChange: (value: T[K]) => void;
};

function Select<T, K extends keyof T>({
  options, valueKey, labelKey, onChange,
}: SelectProps<T, K>) {
  return (
    <select onChange={(e) => onChange(options[e.target.selectedIndex][valueKey])}>
      {options.map((o, i) => (
        <option key={i}>{String(o[labelKey])}</option>
      ))}
    </select>
  );
}
```

### Generic arrow components in `.tsx`

In a `.tsx` file `<T>` can be mistaken for JSX. Use a trailing comma or `extends`:

```tsx
const Box = <T,>(props: { value: T }) => <div>{String(props.value)}</div>;
const Box2 = <T extends unknown>(props: { value: T }) => <div>{String(props.value)}</div>;
```

Function declarations avoid the problem entirely.

---

## 12. Utility Types for React

TypeScript's built-in utility types are heavily used with props.

### Partial, Required, Pick, Omit

```tsx
type User = { id: number; name: string; email: string; avatar?: string };

type UserPreview = Pick<User, "id" | "name">;         // only these keys
type UserWithoutEmail = Omit<User, "email">;          // everything except email
type UserDraft = Partial<User>;                       // all optional
type FullUser = Required<User>;                       // all required, avatar included

function EditUser({ initial, onSave }: {
  initial: User;
  onSave: (changes: Partial<User>) => void;           // send only changed fields
}) { /* ... */ return null; }
```

### Record

```tsx
type Role = "admin" | "editor" | "viewer";

const roleLabel: Record<Role, string> = {
  admin: "Administrator",
  editor: "Editor",
  viewer: "Viewer",
};
// Missing a role is a compile error
```

### Readonly, ReturnType, Parameters, Awaited

```tsx
type Config = Readonly<{ apiUrl: string }>;

function makeStore() { return { count: 0, inc() {} }; }
type Store = ReturnType<typeof makeStore>;

type FetchArgs = Parameters<typeof fetch>;            // [input, init?]

async function getUser() { return { id: 1, name: "A" }; }
type UserResult = Awaited<ReturnType<typeof getUser>>; // { id: number; name: string }
```

### Extract and Exclude

```tsx
type Events = "click" | "hover" | "focus";
type Pointer = Extract<Events, "click" | "hover">;     // "click" | "hover"
type NotFocus = Exclude<Events, "focus">;              // "click" | "hover"
type Defined = NonNullable<string | null | undefined>; // string
```

### React specific helpers

| Type | Purpose |
|---|---|
| `React.ComponentProps<typeof Comp>` | Get the props type of any component |
| `React.ComponentProps<"button">` | Props of a native element (includes `ref` in older types) |
| `React.ComponentPropsWithoutRef<"button">` | Native props without `ref` |
| `React.ComponentPropsWithRef<"input">` | Native props including `ref` |
| `React.ElementType` | Any component or tag name (used for polymorphism) |
| `React.CSSProperties` | Type of the inline `style` object |
| `React.ReactNode` | Anything renderable |
| `React.Dispatch<React.SetStateAction<T>>` | Type of a `setState` function |

### Wrapping a native element

```tsx
type ButtonProps = React.ComponentPropsWithoutRef<"button"> & {
  variant?: "primary" | "ghost";
};

function Button({ variant = "primary", className, ...rest }: ButtonProps) {
  return <button className={`btn ${variant} ${className ?? ""}`} {...rest} />;
}

<Button type="submit" disabled onClick={(e) => console.log(e.currentTarget)}>
  Save
</Button>;
```

All native button attributes (`type`, `disabled`, `aria-*`, handlers) are supported for free.

### Overriding native props

When your prop has the same name as a native prop but a different type, use `Omit`:

```tsx
type InputProps = Omit<React.ComponentPropsWithoutRef<"input">, "onChange" | "value"> & {
  value: string;
  onChange: (value: string) => void;       // simpler signature than the native one
};

function TextField({ value, onChange, ...rest }: InputProps) {
  return <input {...rest} value={value} onChange={(e) => onChange(e.target.value)} />;
}
```

### Passing setState as a prop

```tsx
type CounterControlsProps = {
  setCount: React.Dispatch<React.SetStateAction<number>>;
};

function CounterControls({ setCount }: CounterControlsProps) {
  return <button onClick={() => setCount((c) => c + 1)}>+</button>;
}
```

---

## 13. Discriminated Unions and Polymorphic Components

### Prop variants that depend on each other

Sometimes one prop determines which other props are allowed.

```tsx
type AlertProps =
  | { kind: "info"; message: string }
  | { kind: "error"; message: string; onRetry: () => void };

function Alert(props: AlertProps) {
  if (props.kind === "error") {
    // narrowed: onRetry exists here
    return <div role="alert">{props.message}<button onClick={props.onRetry}>Retry</button></div>;
  }
  return <div role="status">{props.message}</div>;
}

<Alert kind="error" message="Oops" />;                       // error: onRetry is required
<Alert kind="info" message="Saved" onRetry={() => {}} />;    // error: onRetry not allowed
```

Note: do not destructure props before narrowing if you rely on the discriminant narrowing the others in older TypeScript versions; modern TypeScript (4.6+) can narrow destructured discriminated unions in many cases.

### Mutually exclusive props

```tsx
type LinkOrButton =
  | { href: string; onClick?: never }
  | { onClick: () => void; href?: never };

function Action(props: LinkOrButton) {
  return "href" in props && props.href
    ? <a href={props.href}>Go</a>
    : <button onClick={props.onClick}>Go</button>;
}
```

### The `as` prop (polymorphic component)

A component that can render as any HTML tag or another component, with the right props for that tag.

```tsx
type TextProps<E extends React.ElementType> = {
  as?: E;
  children: React.ReactNode;
} & Omit<React.ComponentPropsWithoutRef<E>, "as" | "children">;

function Text<E extends React.ElementType = "span">({
  as,
  children,
  ...rest
}: TextProps<E>) {
  const Component = as ?? "span";
  return <Component {...rest}>{children}</Component>;
}

<Text>default span</Text>;
<Text as="a" href="/home">link</Text>;       // href allowed because as="a"
<Text as="button" type="submit">Go</Text>;   // type allowed
<Text as="span" href="/x">bad</Text>;        // error: href not valid on span
```

### Exhaustive switch helper

```tsx
function assertNever(x: never): never {
  throw new Error(`Unexpected value: ${JSON.stringify(x)}`);
}

function Icon({ name }: { name: "home" | "user" | "cog" }) {
  switch (name) {
    case "home": return <HomeIcon />;
    case "user": return <UserIcon />;
    case "cog":  return <CogIcon />;
    default:     return assertNever(name);   // adding a new name breaks the build here
  }
}
```

---

## 14. Typing Data Fetching and API Responses

### Do not trust `as`

`res.json()` returns `any` (or `unknown` in some wrappers). Casting with `as User` silences the compiler but does not check the data. If the server changes, the types lie.

```tsx
const data = (await res.json()) as User;   // compiles, but no runtime guarantee
```

### Validate at the boundary with Zod

```bash
npm install zod
```

```tsx
import { z } from "zod";

const UserSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.string().email(),
  avatar: z.string().url().optional(),
});

// Derive the TypeScript type from the schema: one source of truth
type User = z.infer<typeof UserSchema>;

async function getUser(id: number): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return UserSchema.parse(await res.json());   // throws if the shape is wrong
}
```

### Typed TanStack Query

```tsx
import { useQuery } from "@tanstack/react-query";

function UserName({ id }: { id: number }) {
  const { data, isPending, error } = useQuery({
    queryKey: ["user", id],
    queryFn: () => getUser(id),         // data is inferred as User | undefined
  });

  if (isPending) return <p>Loading</p>;
  if (error) return <p>{error.message}</p>;
  return <p>{data.name}</p>;            // narrowed: data is User
}
```

### Typing form data with the same schema

```tsx
const LoginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});
type LoginValues = z.infer<typeof LoginSchema>;

function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
  e.preventDefault();
  const raw = Object.fromEntries(new FormData(e.currentTarget));
  const result = LoginSchema.safeParse(raw);
  if (!result.success) {
    console.log(result.error.flatten().fieldErrors);
    return;
  }
  const values: LoginValues = result.data;   // safe and typed
  console.log(values.email);
}
```

### Typed API client helper

```tsx
async function api<T>(path: string, init?: RequestInit): Promise<T> {
  const res = await fetch(`/api${path}`, {
    headers: { "Content-Type": "application/json" },
    ...init,
  });
  if (!res.ok) throw new Error(`Request failed: ${res.status}`);
  return (await res.json()) as T;
}

const users = await api<User[]>("/users");
```

---

## 15. Common Patterns and Pitfalls

### 1. Prefer `unknown` over `any`

```tsx
try {
  doSomething();
} catch (err: unknown) {                // catch variable is unknown with strict
  const message = err instanceof Error ? err.message : "Unknown error";
  setError(message);
}
```

### 2. The non-null assertion `!` is a promise, not a check

```tsx
const el = document.getElementById("root")!;   // OK for the real root element
inputRef.current!.focus();                      // risky: crashes if null
inputRef.current?.focus();                      // safe
```

### 3. `satisfies` keeps literal types while checking shape

```tsx
const routes = {
  home: "/",
  profile: "/profile",
} satisfies Record<string, string>;

type RouteName = keyof typeof routes;   // "home" | "profile"
```

### 4. `as const` for literal config

```tsx
const TABS = ["overview", "billing", "team"] as const;
type Tab = (typeof TABS)[number];       // "overview" | "billing" | "team"

function Tabs({ active }: { active: Tab }) {
  return (
    <nav>
      {TABS.map((t) => (
        <a key={t} aria-current={t === active}>{t}</a>
      ))}
    </nav>
  );
}
```

### 5. Type guards

```tsx
type Cat = { meow: () => void };
type Dog = { bark: () => void };

function isCat(pet: Cat | Dog): pet is Cat {
  return "meow" in pet;
}

function Pet({ pet }: { pet: Cat | Dog }) {
  if (isCat(pet)) pet.meow();   // narrowed to Cat
  else pet.bark();              // narrowed to Dog
  return null;
}
```

### 6. Typing `style`, `className`, data attributes

```tsx
const style: React.CSSProperties = { display: "flex", gap: 8 };

// Custom CSS variables need a cast
const vars = { "--accent": "tomato" } as React.CSSProperties;
```

### 7. Typing `key`-like and optional chains

`key` and `ref` are not part of your props type; do not add `key` to props.

### 8. Event handler props named `onX`

Convention: props start with `on` (`onSelect`), the internal handler starts with `handle` (`handleSelect`).

### 9. Module declarations for assets

```ts
// src/vite-env.d.ts
/// <reference types="vite/client" />      // gives types for *.svg, *.png, import.meta.env
```

### 10. Environment variable typing (Vite)

```ts
interface ImportMetaEnv {
  readonly VITE_API_URL: string;
}
interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

### 11. Avoid over-typing

If TypeScript can infer a type, do not annotate it. Annotate: component props, exported function signatures, state with ambiguous initial values, and API boundaries. Let inference handle local variables and callbacks.

### 12. Pitfall: union state with optional fields

```tsx
// Hard to use safely
type Bad = { loading: boolean; data?: User; error?: Error };

// Better: impossible states are unrepresentable
type Good =
  | { status: "loading" }
  | { status: "success"; data: User }
  | { status: "error"; error: Error };
```

### 13. Pitfall: `useState` with an object that may be `undefined`

`useState<User>()` gives `User | undefined`. Prefer `useState<User | null>(null)` to make the empty value explicit.

### 14. Pitfall: stale `any` from `JSON.parse`

Wrap `JSON.parse` in a typed helper or schema parser so `any` does not leak through your app.

---

## Quick Cheat Sheet

```tsx
// Props
type Props = { a: string; b?: number; onX: (v: string) => void; children?: React.ReactNode };
function C({ a, b = 0, onX, children }: Props) { /* ... */ }

// Native element wrapper
type BtnProps = React.ComponentPropsWithoutRef<"button"> & { variant?: "a" | "b" };

// State
useState<User | null>(null);
useState<string[]>([]);

// Events
React.ChangeEvent<HTMLInputElement>   React.FormEvent<HTMLFormElement>
React.MouseEvent<HTMLButtonElement>   React.KeyboardEvent<HTMLInputElement>
React.ChangeEventHandler<HTMLInputElement>

// Refs
useRef<HTMLInputElement>(null)        // DOM ref, current may be null
useRef<number>(0)                     // mutable value ref

// Reducer
type Action = { type: "a" } | { type: "b"; payload: number };
useReducer(reducer, initialState); React.Dispatch<Action>

// Context
createContext<Value | null>(null) + custom hook that throws if null

// Custom hook tuple
return [value, setter] as const;

// Generic component
function List<T>({ items }: { items: T[] }) { /* ... */ }

// Utility types
Partial  Required  Pick  Omit  Record  Readonly  ReturnType  Awaited  NonNullable

// Derive types
type Tab = (typeof TABS)[number];        // from `as const` array
type User = z.infer<typeof UserSchema>;  // from a Zod schema
```

| Task | Tool |
|---|---|
| Accept any renderable children | `React.ReactNode` |
| Wrap `<input>` and keep its props | `React.ComponentPropsWithoutRef<"input">` |
| Props depend on each other | Discriminated union |
| Component works for many shapes | Generic `<T>` |
| Validate API data at runtime | Zod `safeParse` |
| Exhaustive switch | `never` assertion |

---

## Practice Questions

1. Why is `React.FC` no longer the recommended way to type components?
2. How do you type `useState` so it can hold a `User` object or nothing yet?
3. What is the correct type for the `onChange` event of an `<input>` and how do you read the value?
4. What is the difference between `React.ReactNode` and `React.ReactElement`?
5. Why does a custom hook returning `[value, setValue]` need `as const`?
6. How do you make a context consumer hook return a non-null value even though the context default is `null`?
7. How do you build a props type for a `Button` component that accepts all native button attributes plus a custom `variant`?
8. Why is `res.json() as User` not a real guarantee, and what is a better approach?
9. How would you make a `List<T>` component whose `renderItem` callback receives the correctly typed item?
10. How do you derive a union type `"a" | "b" | "c"` from `const KEYS = ["a", "b", "c"]`?

<details>
<summary>Answers</summary>

1. Since the React 18 types it no longer gives implicit `children`, it makes generic components awkward, and a plain function with a typed props parameter is simpler and equally safe.
2. `useState<User | null>(null)`; narrow with `if (!user) return ...` before reading its fields.
3. `React.ChangeEvent<HTMLInputElement>`; read `e.target.value` (a `string`). You can also type the handler as `React.ChangeEventHandler<HTMLInputElement>`.
4. `ReactNode` is the widest type: elements, strings, numbers, `null`, arrays, fragments. `ReactElement` is only a JSX element object. Use `ReactNode` for `children`.
5. Without it, TypeScript infers an array type such as `(boolean | (() => void))[]`, so destructuring loses the individual types. `as const` makes it a readonly tuple with a fixed type per position.
6. Create the context with `createContext<Value | null>(null)` and write `useX()` that calls `useContext`, throws an error if the result is `null`, and otherwise returns the narrowed value.
7. `type ButtonProps = React.ComponentPropsWithoutRef<"button"> & { variant?: "primary" | "ghost" }`, then spread `...rest` onto the `<button>`.
8. `as` is a compile-time assertion only; if the server returns another shape, the program continues with wrong data. Validate with a runtime schema such as Zod (`UserSchema.parse(json)`) and derive the type with `z.infer`.
9. `function List<T>({ items, renderItem }: { items: T[]; renderItem: (item: T) => React.ReactNode })`; T is inferred from `items`, so `renderItem` gets that type.
10. `const KEYS = ["a", "b", "c"] as const; type Key = (typeof KEYS)[number];`

</details>
