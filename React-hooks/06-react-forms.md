# React Forms

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Forms in React: The Big Picture](#1-forms-in-react-the-big-picture)
2. [Controlled Components](#2-controlled-components)
3. [Uncontrolled Components](#3-uncontrolled-components)
4. [Controlled vs Uncontrolled: Choosing](#4-controlled-vs-uncontrolled-choosing)
5. [Text Inputs and Textarea](#5-text-inputs-and-textarea)
6. [Select and Multiple Select](#6-select-and-multiple-select)
7. [Checkbox and Checkbox Groups](#7-checkbox-and-checkbox-groups)
8. [Radio Buttons](#8-radio-buttons)
9. [Handling Multiple Fields](#9-handling-multiple-fields)
10. [Submitting a Form](#10-submitting-a-form)
11. [Validation](#11-validation)
12. [File Inputs](#12-file-inputs)
13. [Other Input Types and Special Cases](#13-other-input-types-and-special-cases)
14. [Reset, Initial Values and Editing Existing Data](#14-reset-initial-values-and-editing-existing-data)
15. [Accessibility in Forms](#15-accessibility-in-forms)
16. [React 19 Form Actions Overview](#16-react-19-form-actions-overview)
17. [Reusable Form Components](#17-reusable-form-components)
18. [React Hook Form Intro](#18-react-hook-form-intro)
19. [Performance and Pitfalls](#19-performance-and-pitfalls)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. Forms in React: The Big Picture

HTML form elements (`input`, `textarea`, `select`) keep their own internal state in the DOM. React gives you two ways to deal with that:

- **Controlled**: React state is the single source of truth; the input displays whatever the state says.
- **Uncontrolled**: the DOM keeps the value; you read it when needed (on submit, or through a ref).

```jsx
// The smallest form
function Hello() {
  function handleSubmit(e) {
    e.preventDefault();
    const data = new FormData(e.currentTarget);
    alert(`Hello, ${data.get("name")}`);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        Name: <input name="name" />
      </label>
      <button type="submit">Say hello</button>
    </form>
  );
}
```

Recurring ideas in this guide:

- React props differ slightly: `className`, `htmlFor`, `defaultValue`, `defaultChecked`, `onChange` fires on every edit.
- Always wire the `<form onSubmit>` rather than `onClick` on the button.
- Validate on the client for UX, **and always on the server** for security.

---

## 2. Controlled Components

An input is **controlled** when you give it a `value` and an `onChange` handler tied to state.

```jsx
import { useState } from "react";

function NameForm() {
  const [name, setName] = useState("");

  return (
    <form>
      <label>
        Name:
        <input
          type="text"
          value={name}                           // what is displayed
          onChange={(e) => setName(e.target.value)} // how it changes
        />
      </label>
      <p>You typed: {name}</p>
    </form>
  );
}
```

### The cycle

1. User types a character.
2. `onChange` fires with the new `e.target.value`.
3. You call `setName`.
4. React re-renders; the input shows the new `value`.

If you never update the state, the input appears frozen (a common beginner bug):

```jsx
<input value="fixed" />  // read-only in practice; React warns without onChange
```

### Powers of controlled inputs

Because every keystroke goes through your code you can:

```jsx
// Transform input
onChange={(e) => setCode(e.target.value.toUpperCase())}

// Restrict input
onChange={(e) => setAge(e.target.value.replace(/\D/g, ""))}

// Limit length
onChange={(e) => setBio(e.target.value.slice(0, 160))}

// Disable button until valid
<button disabled={name.trim() === ""}>Save</button>

// Show live feedback
<p>{160 - bio.length} characters left</p>
```

### value must never be undefined or null

Switching from `undefined` to a defined value flips the input from uncontrolled to controlled, producing the warning "A component is changing an uncontrolled input to be controlled."

```jsx
// BAD: user.name may be undefined at first
<input value={user.name} onChange={...} />

// GOOD
<input value={user.name ?? ""} onChange={...} />
```

For `null` React warns too; use `""`.

### Cursor jumping

If you transform the value in a way that changes its length (formatting phone numbers), the cursor can jump to the end. Handle with careful formatting, or an input-mask library.

### Cost

Each keystroke re-renders the component that owns the state. For small forms this is negligible. For very large ones, see sections 17 to 19.

---

## 3. Uncontrolled Components

The DOM holds the value. You give an initial value with `defaultValue` (or `defaultChecked`) and read the current one when needed.

### With a ref

```jsx
import { useRef } from "react";

function UncontrolledName() {
  const inputRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log(inputRef.current.value);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={inputRef} defaultValue="Guest" />
      <button>Submit</button>
    </form>
  );
}
```

### With FormData (recommended for uncontrolled)

No refs and no state, give each field a `name`:

```jsx
function SignUp() {
  function handleSubmit(e) {
    e.preventDefault();
    const form = e.currentTarget;
    const data = new FormData(form);

    const email = data.get("email");
    const interests = data.getAll("interest");          // multiple values with the same name
    const everything = Object.fromEntries(data.entries()); // note: only last value per duplicate name

    console.log({ email, interests, everything });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" type="email" defaultValue="" />
      <label><input type="checkbox" name="interest" value="js" /> JS</label>
      <label><input type="checkbox" name="interest" value="css" /> CSS</label>
      <button>Join</button>
    </form>
  );
}
```

### value vs defaultValue

| Prop | Meaning |
| --- | --- |
| `value` | controlled: React decides the displayed value at all times |
| `defaultValue` | uncontrolled: initial value only, later changes to the prop do not update the input |
| `checked` / `defaultChecked` | same pair for checkboxes and radios |

Do not pass both `value` and `defaultValue` to the same input.

### File inputs are always uncontrolled

Browsers do not allow setting a file input's value from code (section 12).

---

## 4. Controlled vs Uncontrolled: Choosing

| Need | Controlled | Uncontrolled |
| --- | --- | --- |
| Validate on every change | yes | harder |
| Disable submit until valid | yes | harder |
| Format or restrict as the user types | yes | no |
| Dependent fields (one changes another) | yes | harder |
| Show a live preview | yes | no |
| Simple form, only need values on submit | possible | **simplest** |
| Integrate with non-React code / huge forms for speed | slower | **faster** |
| File inputs | impossible | required |

### Rule of thumb

- Small and interactive forms: controlled.
- Large forms where you mostly read at submit: uncontrolled with `FormData`, or a library like React Hook Form (uncontrolled under the hood, with a nice API).
- Mixing is fine; each field decides independently.

### Changing mode midway is a bug

An input must not switch between controlled and uncontrolled during its life. Decide at the start (`value` defined from the first render, or never).

---

## 5. Text Inputs and Textarea

### Input types

```jsx
<input type="text" />
<input type="email" />
<input type="password" />
<input type="number" />   // e.target.value is still a STRING
<input type="tel" />
<input type="url" />
<input type="search" />
<input type="date" />     // value format "YYYY-MM-DD"
<input type="time" />
<input type="range" min="0" max="100" />
<input type="color" />
```

### Numbers

```jsx
const [age, setAge] = useState("");  // keep as string while typing

<input
  type="number"
  value={age}
  onChange={(e) => setAge(e.target.value)}
/>

// Convert at use time
const ageNumber = age === "" ? null : Number(age);
// or e.target.valueAsNumber (NaN when empty)
```

Keeping the raw string avoids annoying problems like users being unable to type "1." or an empty field.

### Textarea

In HTML, textarea content is its children. In React it uses `value`, just like input.

```jsx
function Bio() {
  const [bio, setBio] = useState("Write something...");
  return (
    <textarea
      value={bio}
      onChange={(e) => setBio(e.target.value)}
      rows={4}
      maxLength={200}
    />
  );
}
```

### Trimming and normalising

Store what the user typed; normalise on submit:

```jsx
const clean = { name: name.trim(), email: email.trim().toLowerCase() };
```

### autoComplete, inputMode, name

```jsx
<input name="email" type="email" autoComplete="email" inputMode="email" />
<input name="otp" inputMode="numeric" autoComplete="one-time-code" pattern="[0-9]{6}" />
```

Correct `autoComplete` values help password managers and browsers autofill.

### Focus management

```jsx
const ref = useRef(null);
useEffect(() => { ref.current.focus(); }, []);   // or use the autoFocus prop

<input ref={ref} />
```

React 19 allows `ref` as a regular prop for function components (no `forwardRef` needed).

---

## 6. Select and Multiple Select

React uses a `value` prop on `<select>` (not `selected` on `<option>`).

```jsx
function FruitPicker() {
  const [fruit, setFruit] = useState("banana");

  return (
    <label>
      Choose a fruit:
      <select value={fruit} onChange={(e) => setFruit(e.target.value)}>
        <option value="apple">Apple</option>
        <option value="banana">Banana</option>
        <option value="cherry">Cherry</option>
      </select>
    </label>
  );
}
```

### Placeholder option

```jsx
<select value={country} onChange={(e) => setCountry(e.target.value)} required>
  <option value="" disabled>Select a country</option>
  {countries.map((c) => (
    <option key={c.code} value={c.code}>{c.name}</option>
  ))}
</select>
```

### Multiple select

Pass an **array** to `value`, and read selected options from the event:

```jsx
function MultiSelect() {
  const [selected, setSelected] = useState(["b"]);

  function handleChange(e) {
    const values = Array.from(e.target.selectedOptions, (o) => o.value);
    setSelected(values);
  }

  return (
    <select multiple value={selected} onChange={handleChange}>
      <option value="a">A</option>
      <option value="b">B</option>
      <option value="c">C</option>
    </select>
  );
}
```

### Option groups

```jsx
<select value={v} onChange={...}>
  <optgroup label="Fruit">
    <option value="apple">Apple</option>
  </optgroup>
  <optgroup label="Veg">
    <option value="carrot">Carrot</option>
  </optgroup>
</select>
```

### Values are strings

`e.target.value` is always a string. If your data uses numeric ids, convert: `Number(e.target.value)`. Or compare as strings.

### Custom selects

For search, tags, async options use a library (React Select, Downshift, Headless UI, Radix) instead of building comboboxes by hand, because accessibility is hard.

---

## 7. Checkbox and Checkbox Groups

Checkboxes use `checked` (not `value`) and read `e.target.checked`.

```jsx
function Terms() {
  const [accepted, setAccepted] = useState(false);

  return (
    <label>
      <input
        type="checkbox"
        checked={accepted}
        onChange={(e) => setAccepted(e.target.checked)}
      />
      I accept the terms
    </label>
  );
}
```

### Group of checkboxes (array state)

```jsx
const options = ["react", "vue", "svelte"];

function Frameworks() {
  const [chosen, setChosen] = useState([]);

  function toggle(value) {
    setChosen((prev) =>
      prev.includes(value) ? prev.filter((v) => v !== value) : [...prev, value]
    );
  }

  return (
    <fieldset>
      <legend>Frameworks you use</legend>
      {options.map((o) => (
        <label key={o}>
          <input
            type="checkbox"
            checked={chosen.includes(o)}
            onChange={() => toggle(o)}
          />
          {o}
        </label>
      ))}
      <p>Selected: {chosen.join(", ") || "none"}</p>
    </fieldset>
  );
}
```

### Select all / indeterminate

```jsx
const allChecked = chosen.length === options.length;
const someChecked = chosen.length > 0 && !allChecked;

<input
  type="checkbox"
  checked={allChecked}
  ref={(el) => { if (el) el.indeterminate = someChecked; }}
  onChange={() => setChosen(allChecked ? [] : options)}
/>
```

### Checkbox in uncontrolled forms

An unchecked checkbox is **not included** in `FormData`. A checked one submits its `value` (default `"on"`).

```jsx
<input type="checkbox" name="newsletter" value="yes" defaultChecked />
// data.get("newsletter") -> "yes" or null
const subscribed = data.get("newsletter") === "yes";
```

---

## 8. Radio Buttons

Radios in a group share the same `name`; only one can be selected. Control each with `checked={selected === value}`.

```jsx
function Size() {
  const [size, setSize] = useState("m");

  return (
    <fieldset>
      <legend>Size</legend>
      {["s", "m", "l"].map((s) => (
        <label key={s}>
          <input
            type="radio"
            name="size"
            value={s}
            checked={size === s}
            onChange={(e) => setSize(e.target.value)}
          />
          {s.toUpperCase()}
        </label>
      ))}
    </fieldset>
  );
}
```

### Notes

- `onChange` fires on the radio that **becomes** selected.
- You cannot unselect a radio by clicking it; add a "None" option or a clear button when needed.
- For uncontrolled: `defaultChecked={s === "m"}`.
- Reusable radio group component: pass `name`, `options`, `value`, `onChange`.
- Boolean values in radios are strings: `value="true"` compared with `=== "true"`.

```jsx
<input type="radio" name="subscribe" value="yes" checked={sub === true} onChange={() => setSub(true)} />
<input type="radio" name="subscribe" value="no"  checked={sub === false} onChange={() => setSub(false)} />
```

---

## 9. Handling Multiple Fields

### Option A: one state variable per field

```jsx
const [first, setFirst] = useState("");
const [last, setLast] = useState("");
```

Explicit but repetitive.

### Option B: a single object and one handler

```jsx
function Registration() {
  const [form, setForm] = useState({
    username: "",
    email: "",
    role: "user",
    subscribe: false,
  });

  function handleChange(e) {
    const { name, type, value, checked } = e.target;
    setForm((prev) => ({
      ...prev,
      [name]: type === "checkbox" ? checked : value,
    }));
  }

  return (
    <form>
      <input name="username" value={form.username} onChange={handleChange} />
      <input name="email" type="email" value={form.email} onChange={handleChange} />
      <select name="role" value={form.role} onChange={handleChange}>
        <option value="user">User</option>
        <option value="admin">Admin</option>
      </select>
      <label>
        <input name="subscribe" type="checkbox" checked={form.subscribe} onChange={handleChange} />
        Subscribe
      </label>
      <pre>{JSON.stringify(form, null, 2)}</pre>
    </form>
  );
}
```

The key ideas:

- `name` attribute must match the state key.
- Computed property `[name]: value`.
- Updater function so quick successive changes are not lost.
- Handle checkbox by `type`.

### Nested fields

```jsx
function handleNested(e) {
  const { name, value } = e.target;   // name like "address.city"
  const [group, key] = name.split(".");
  setForm((prev) => ({ ...prev, [group]: { ...prev[group], [key]: value } }));
}
```

### Dynamic lists of fields

```jsx
function Emails() {
  const [emails, setEmails] = useState([{ id: crypto.randomUUID(), value: "" }]);

  const update = (id, value) =>
    setEmails((prev) => prev.map((e) => (e.id === id ? { ...e, value } : e)));
  const add = () => setEmails((prev) => [...prev, { id: crypto.randomUUID(), value: "" }]);
  const remove = (id) => setEmails((prev) => prev.filter((e) => e.id !== id));

  return (
    <>
      {emails.map((e) => (
        <div key={e.id}>
          <input value={e.value} onChange={(ev) => update(e.id, ev.target.value)} />
          <button type="button" onClick={() => remove(e.id)}>Remove</button>
        </div>
      ))}
      <button type="button" onClick={add}>Add email</button>
    </>
  );
}
```

Use stable ids as keys (not index), so typed values stay with the right row.

### A custom hook for form state

```jsx
function useForm(initial) {
  const [values, setValues] = useState(initial);

  const handleChange = (e) => {
    const { name, type, value, checked } = e.target;
    setValues((v) => ({ ...v, [name]: type === "checkbox" ? checked : value }));
  };

  const reset = () => setValues(initial);

  return { values, handleChange, reset, setValues };
}
```

For anything beyond this, a form library is more productive (section 18).

---

## 10. Submitting a Form

### The standard pattern

```jsx
function ContactForm() {
  const [form, setForm] = useState({ name: "", message: "" });
  const [status, setStatus] = useState("idle"); // idle | submitting | success | error
  const [error, setError] = useState(null);

  async function handleSubmit(e) {
    e.preventDefault();                     // stop full page reload
    if (status === "submitting") return;    // prevent double submit

    setStatus("submitting");
    setError(null);

    try {
      const res = await fetch("/api/contact", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(form),
      });
      if (!res.ok) throw new Error(`Server responded ${res.status}`);
      setStatus("success");
      setForm({ name: "", message: "" });   // reset after success
    } catch (err) {
      setError(err.message);
      setStatus("error");
    }
  }

  if (status === "success") return <p role="status">Thanks! We will reply soon.</p>;

  return (
    <form onSubmit={handleSubmit} noValidate>
      <input
        name="name"
        value={form.name}
        onChange={(e) => setForm({ ...form, name: e.target.value })}
        disabled={status === "submitting"}
        required
      />
      <textarea
        name="message"
        value={form.message}
        onChange={(e) => setForm({ ...form, message: e.target.value })}
        disabled={status === "submitting"}
        required
      />
      <button disabled={status === "submitting"}>
        {status === "submitting" ? "Sending..." : "Send"}
      </button>
      {error && <p role="alert">{error}</p>}
    </form>
  );
}
```

### Notes

- Submitting by Enter in a text field triggers `onSubmit` when the form has a submit button (or only one input).
- `<button>` inside a form defaults to `type="submit"`; use `type="button"` for other buttons.
- Send as JSON, or as `FormData` for files:

```jsx
await fetch("/api/upload", { method: "POST", body: new FormData(e.currentTarget) });
// Do NOT set Content-Type manually: the browser adds the multipart boundary
```

### Which submitter

```jsx
function handleSubmit(e) {
  e.preventDefault();
  const action = e.nativeEvent.submitter?.value; // "save" or "draft"
}

<button type="submit" value="save">Save</button>
<button type="submit" value="draft">Save draft</button>
```

### Race conditions and cancellation

Use `AbortController` for requests that can be superseded, and disable submission while pending.

### Optimistic UI

Show the result immediately and roll back on failure. React 19 offers `useOptimistic` (section 16).

---

## 11. Validation

Two kinds of validation:

1. **Client-side**: quick feedback, better UX. Never trust it for security.
2. **Server-side**: authoritative. Always required.

### Built-in HTML validation

```jsx
<form onSubmit={handleSubmit}>
  <input name="email" type="email" required />
  <input name="age" type="number" min="18" max="120" />
  <input name="zip" pattern="\d{5}" title="5 digits" />
  <input name="user" minLength={3} maxLength={20} required />
  <button>Submit</button>
</form>
```

The browser blocks submit and shows bubbles. Add `noValidate` to the form to replace those with your own messages. You can still use the Constraint Validation API:

```jsx
const input = e.currentTarget.elements.email;
if (!input.checkValidity()) { /* input.validationMessage */ }
```

### Custom validation function

```jsx
function validate(values) {
  const errors = {};
  if (!values.username.trim()) errors.username = "Username is required";
  else if (values.username.length < 3) errors.username = "At least 3 characters";

  if (!/^\S+@\S+\.\S+$/.test(values.email)) errors.email = "Enter a valid email";

  if (values.password.length < 8) errors.password = "At least 8 characters";
  if (values.confirm !== values.password) errors.confirm = "Passwords do not match";
  return errors;
}
```

### When to validate: touched fields

Showing errors before the user touches a field is annoying. Track `touched`:

```jsx
function SignupForm() {
  const [values, setValues] = useState({ username: "", email: "", password: "", confirm: "" });
  const [touched, setTouched] = useState({});
  const [submitted, setSubmitted] = useState(false);

  const errors = validate(values);           // derived on each render, not stored
  const isValid = Object.keys(errors).length === 0;

  const handleChange = (e) => setValues((v) => ({ ...v, [e.target.name]: e.target.value }));
  const handleBlur = (e) => setTouched((t) => ({ ...t, [e.target.name]: true }));

  const show = (name) => (touched[name] || submitted) && errors[name];

  function handleSubmit(e) {
    e.preventDefault();
    setSubmitted(true);
    if (!isValid) return;
    console.log("valid, sending", values);
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <div>
        <label htmlFor="username">Username</label>
        <input
          id="username"
          name="username"
          value={values.username}
          onChange={handleChange}
          onBlur={handleBlur}
          aria-invalid={Boolean(show("username"))}
          aria-describedby={show("username") ? "username-error" : undefined}
        />
        {show("username") && <p id="username-error" role="alert">{errors.username}</p>}
      </div>
      {/* ...other fields, same pattern... */}
      <button disabled={submitted && !isValid}>Sign up</button>
    </form>
  );
}
```

Important design point: **errors are derived from values** (computed during render), not stored in state. That prevents them from drifting out of sync.

### Validation timing strategies

| Strategy | Feels like |
| --- | --- |
| On submit only | least intrusive; errors appear late |
| On blur, then on change | the common sweet spot ("reward early, punish late") |
| On every change | immediate; can be noisy |

### Async validation

Username availability, coupon codes, and so on: debounce and cancel in-flight checks.

```jsx
useEffect(() => {
  if (username.length < 3) return;
  const ctrl = new AbortController();
  const t = setTimeout(async () => {
    const res = await fetch(`/api/username?name=${username}`, { signal: ctrl.signal });
    setAvailable((await res.json()).available);
  }, 400);
  return () => { clearTimeout(t); ctrl.abort(); };
}, [username]);
```

### Schema validation with Zod

Define rules once and share between client and server:

```jsx
import { z } from "zod";

const schema = z
  .object({
    email: z.string().email("Invalid email"),
    password: z.string().min(8, "At least 8 characters"),
    confirm: z.string(),
  })
  .refine((d) => d.password === d.confirm, { path: ["confirm"], message: "Passwords do not match" });

const result = schema.safeParse(values);
if (!result.success) {
  const fieldErrors = result.error.flatten().fieldErrors; // { email: ["Invalid email"], ... }
}
```

### Server errors

Map server responses back to fields:

```jsx
const res = await fetch("/api/register", { method: "POST", body: JSON.stringify(values) });
if (res.status === 422) {
  const { errors } = await res.json();     // { email: "Already taken" }
  setServerErrors(errors);
}
```

Merge `serverErrors` into the displayed errors, and clear a field's server error when the user edits that field.

---

## 12. File Inputs

File inputs are **uncontrolled**: the browser does not let you set their value. Read the files from the event or a ref.

```jsx
function Avatar() {
  const [file, setFile] = useState(null);
  const [preview, setPreview] = useState(null);

  function handleChange(e) {
    const selected = e.target.files?.[0] ?? null;
    setFile(selected);
  }

  // Create and clean up a preview URL
  useEffect(() => {
    if (!file) { setPreview(null); return; }
    const url = URL.createObjectURL(file);
    setPreview(url);
    return () => URL.revokeObjectURL(url);   // avoid memory leak
  }, [file]);

  async function handleSubmit(e) {
    e.preventDefault();
    if (!file) return;
    const body = new FormData();
    body.append("avatar", file);
    await fetch("/api/avatar", { method: "POST", body });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input type="file" accept="image/*" onChange={handleChange} />
      {preview && <img src={preview} alt="Preview" width={120} />}
      <button disabled={!file}>Upload</button>
    </form>
  );
}
```

### Multiple files

```jsx
<input type="file" multiple onChange={(e) => setFiles([...e.target.files])} />
```

### Validate type and size

```jsx
const MAX = 2 * 1024 * 1024; // 2 MB
function validateFile(file) {
  if (!["image/png", "image/jpeg"].includes(file.type)) return "Only PNG or JPEG";
  if (file.size > MAX) return "File must be under 2 MB";
  return null;
}
```

`accept` is only a hint; always re-validate, and on the server too.

### Reset a file input

```jsx
<input key={resetCounter} type="file" />   // change the key to clear it
// or: inputRef.current.value = "";
```

### Reading file contents

```jsx
const text = await file.text();           // text files
const buffer = await file.arrayBuffer();  // binary
```

### Drag and drop and progress

For drop zones use `onDragOver`/`onDrop` (see the events notes). For upload progress use `XMLHttpRequest` (`upload.onprogress`) or a library; plain `fetch` does not report upload progress.

---

## 13. Other Input Types and Special Cases

### Range slider

```jsx
const [volume, setVolume] = useState(50);
<input type="range" min="0" max="100" value={volume} onChange={(e) => setVolume(Number(e.target.value))} />
<output>{volume}</output>
```

### Date

```jsx
const [date, setDate] = useState("");  // "2026-12-11"
<input type="date" value={date} onChange={(e) => setDate(e.target.value)} min="2026-01-01" />
```

Dates are strings in the `YYYY-MM-DD` format. Parse with care for time zones: `new Date("2026-12-11")` is interpreted as UTC.

### Hidden inputs

```jsx
<input type="hidden" name="csrf" value={token} />
```

### Disabled vs readOnly

| Prop | Focusable | Submitted in FormData |
| --- | --- | --- |
| `disabled` | no | **no** |
| `readOnly` | yes | yes |

### Fieldset disables everything inside

```jsx
<fieldset disabled={isSubmitting}>
  <input name="a" />
  <button>Save</button>
</fieldset>
```

### Enter key in forms

- With a submit button, Enter in a text field submits.
- Prevent an accidental submit from a specific input: `onKeyDown={(e) => e.key === "Enter" && e.preventDefault()}`.

### The `form` attribute and `FormData` from outside

```jsx
<button type="submit" form="my-form">Save</button>  // button outside the <form>
```

### Autosave and debouncing

```jsx
useEffect(() => {
  const t = setTimeout(() => save(values), 800);
  return () => clearTimeout(t);
}, [values]);
```

### Preventing data loss on leaving

```jsx
useEffect(() => {
  if (!dirty) return;
  const handler = (e) => { e.preventDefault(); e.returnValue = ""; };
  window.addEventListener("beforeunload", handler);
  return () => window.removeEventListener("beforeunload", handler);
}, [dirty]);
```

---

## 14. Reset, Initial Values and Editing Existing Data

### Reset

```jsx
const initial = { name: "", email: "" };
const [form, setForm] = useState(initial);
const reset = () => setForm(initial);

<button type="button" onClick={reset}>Clear</button>
// or a native reset button for uncontrolled forms:
<button type="reset">Reset</button>
```

In React 19, after a successful form **action** the uncontrolled fields reset automatically.

### Editing an existing record

Data often loads asynchronously. Do not initialise state from props that are not ready; wait to render the form until data exists, and key the form by the record:

```jsx
function EditUserPage({ id }) {
  const { data: user, isLoading } = useUser(id);
  if (isLoading) return <Spinner />;
  return <UserForm key={user.id} initial={user} />;
}

function UserForm({ initial }) {
  const [form, setForm] = useState(initial);    // initialised once with real data
  const dirty = JSON.stringify(form) !== JSON.stringify(initial);
  // ...
}
```

The `key` resets the form when you navigate to another user; no effect needed.

### Dirty tracking

Compare current values with initial ones, and enable "Save" only when dirty and valid.

### Optimistic concurrency

If another tab can edit the same record, send a version or `updatedAt` along with the form and handle conflicts on the server.

---

## 15. Accessibility in Forms

- Every control needs a **label**: `<label htmlFor="id">` or wrap the input in `<label>`.
- Group related controls (radios, checkboxes) with `<fieldset>` and `<legend>`.
- Mark required fields with `required` and a visible indicator, not just colour.
- Connect error messages with `aria-describedby`, set `aria-invalid`, and announce with `role="alert"`.
- Use proper `type` and `autoComplete`.
- Move focus to the first invalid field after a failed submit.
- Do not disable the submit button without explaining why; often better to allow submit and show errors.

```jsx
import { useId, useRef } from "react";

function Field({ label, error, ...props }) {
  const id = useId();                    // stable unique id, SSR safe
  const errorId = `${id}-error`;
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input
        id={id}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? errorId : undefined}
        {...props}
      />
      {error && <p id={errorId} role="alert">{error}</p>}
    </div>
  );
}
```

### Focus first error

```jsx
function handleSubmit(e) {
  e.preventDefault();
  const errs = validate(values);
  setErrors(errs);
  const firstKey = Object.keys(errs)[0];
  if (firstKey) e.currentTarget.elements[firstKey]?.focus();
}
```

Never hard-code `id`s that could collide when a component is reused; use `useId`.

---

## 16. React 19 Form Actions Overview

React 19 adds first-class support for **form actions**: pass a function to the `action` prop of `<form>` and React runs it on submit, handling the pending state and resetting uncontrolled fields.

### Basic action

```jsx
function Search() {
  // `formData` is a FormData built from the form fields
  async function search(formData) {
    const query = formData.get("query");
    console.log("searching", query);
  }

  return (
    <form action={search}>
      <input name="query" />
      <button>Search</button>
    </form>
  );
}
```

Notes:

- No `e.preventDefault()` needed: React handles it.
- Uncontrolled fields are reset automatically after the action succeeds.
- The action can be async; React wraps it in a transition.
- With a framework such as Next.js, the action can be a **Server Function** (`"use server"`) that runs on the server and works even before JavaScript loads (progressive enhancement).

### useFormStatus: pending state inside a form

Must be called from a component rendered **inside** the `<form>`.

```jsx
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();   // also: data, method, action
  return <button disabled={pending}>{pending ? "Saving..." : "Save"}</button>;
}

function ProfileForm({ saveAction }) {
  return (
    <form action={saveAction}>
      <input name="name" />
      <SubmitButton />
    </form>
  );
}
```

### useActionState: result and pending of an action

```jsx
import { useActionState } from "react";

async function signup(prevState, formData) {
  const email = formData.get("email");
  if (!email.includes("@")) {
    return { ok: false, error: "Enter a valid email", email };
  }
  await api.signup(email);
  return { ok: true, error: null, email: "" };
}

function SignupForm() {
  const [state, formAction, isPending] = useActionState(signup, { ok: false, error: null, email: "" });

  return (
    <form action={formAction}>
      <input name="email" type="email" defaultValue={state.email} />
      <button disabled={isPending}>Sign up</button>
      {state.error && <p role="alert">{state.error}</p>}
      {state.ok && <p role="status">Welcome!</p>}
    </form>
  );
}
```

- The action receives `(previousState, formData)`.
- Its return value becomes the new `state`.
- Because React resets uncontrolled inputs after an action, return the typed values and use them as `defaultValue` if you want to preserve them after a validation error.

### useOptimistic: instant feedback

```jsx
import { useOptimistic } from "react";

function Todos({ todos, addTodoOnServer }) {
  const [optimisticTodos, addOptimistic] = useOptimistic(
    todos,
    (current, newText) => [...current, { id: "temp", text: newText, sending: true }]
  );

  async function action(formData) {
    const text = formData.get("text");
    addOptimistic(text);                 // shows immediately
    await addTodoOnServer(text);         // when it settles, the real data replaces the optimistic one
  }

  return (
    <>
      <ul>
        {optimisticTodos.map((t) => (
          <li key={t.id} style={{ opacity: t.sending ? 0.5 : 1 }}>{t.text}</li>
        ))}
      </ul>
      <form action={action}>
        <input name="text" />
        <button>Add</button>
      </form>
    </>
  );
}
```

### Per-button actions

```jsx
<form>
  <button formAction={saveDraft}>Save draft</button>
  <button formAction={publish}>Publish</button>
</form>
```

### Binding extra arguments

```jsx
const updateWithId = updateUser.bind(null, user.id);
<form action={updateWithId}>...</form>
// updateUser(id, formData)
```

### The `use` API for promises and context

`use(promise)` reads a promise inside render (with Suspense); not form specific but often combined with actions for data display.

### Actions vs onSubmit

| Aspect | `onSubmit` | `action` |
| --- | --- | --- |
| preventDefault | manual | automatic |
| Pending state | manual state | `useFormStatus` / `useActionState` |
| Reset | manual | automatic for uncontrolled fields |
| Works without JS | no | yes with Server Functions in frameworks |
| Fully controlled forms | great | fine; mix with controlled state when needed |

Both remain valid. Use `onSubmit` when you need full control; actions when you want less boilerplate and server integration.

---

## 17. Reusable Form Components

### An Input component

```jsx
function TextField({ label, name, error, type = "text", ...rest }) {
  const id = useId();
  return (
    <div className="field">
      <label htmlFor={id}>{label}</label>
      <input id={id} name={name} type={type} aria-invalid={!!error} {...rest} />
      {error && <small role="alert">{error}</small>}
    </div>
  );
}

// React 19: ref is an ordinary prop, so `{ ref, ...rest }` just works.
// React 18: wrap with forwardRef(function TextField(props, ref) {...})
```

### Controlled-or-uncontrolled component

```jsx
function Toggle({ checked: controlled, defaultChecked = false, onChange }) {
  const isControlled = controlled !== undefined;
  const [internal, setInternal] = useState(defaultChecked);
  const checked = isControlled ? controlled : internal;

  function handleChange(e) {
    if (!isControlled) setInternal(e.target.checked);
    onChange?.(e.target.checked);
  }

  return <input type="checkbox" checked={checked} onChange={handleChange} />;
}
```

### Form context for deep trees

Pass values and handlers via Context to avoid prop drilling; form libraries do this for you (`FormProvider`, `useFormContext`).

### Splitting to limit re-renders

Keep state near the fields that use it: a search box with its own state does not need to re-render a heavy table on every key.

---

## 18. React Hook Form Intro

**React Hook Form (RHF)** manages forms with refs (uncontrolled inputs) so typing does not re-render the whole form. It handles values, validation, errors, touched/dirty state, and submit status with little code.

```bash
npm install react-hook-form
npm install zod @hookform/resolvers   # optional: schema validation
```

### Basic usage

```jsx
import { useForm } from "react-hook-form";

function LoginForm() {
  const {
    register,
    handleSubmit,
    reset,
    formState: { errors, isSubmitting, isDirty },
  } = useForm({
    defaultValues: { email: "", password: "" },
  });

  async function onSubmit(data) {          // called only when validation passes
    await api.login(data);                 // data = { email, password }
    reset();
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <input
        type="email"
        {...register("email", {
          required: "Email is required",
          pattern: { value: /^\S+@\S+\.\S+$/, message: "Invalid email" },
        })}
      />
      {errors.email && <p role="alert">{errors.email.message}</p>}

      <input
        type="password"
        {...register("password", {
          required: "Password is required",
          minLength: { value: 8, message: "Min 8 characters" },
        })}
      />
      {errors.password && <p role="alert">{errors.password.message}</p>}

      <button disabled={isSubmitting}>{isSubmitting ? "Signing in..." : "Sign in"}</button>
    </form>
  );
}
```

`register("email", rules)` returns `{ name, ref, onChange, onBlur }`, which you spread onto the input.

### Key API

| API | Purpose |
| --- | --- |
| `register(name, rules)` | connect an input and its validation rules |
| `handleSubmit(fn)` | validate, then call `fn(data)` |
| `formState` | `errors`, `isSubmitting`, `isDirty`, `isValid`, `touchedFields`, `dirtyFields` |
| `watch("field")` | subscribe to values (re-renders on change) |
| `getValues()` | read values without subscribing |
| `setValue(name, v)` | set value programmatically |
| `reset(values?)` | reset form (and default values) |
| `setError(name, err)` | set manual errors, for example from the server |
| `trigger()` | run validation on demand |
| `control` + `Controller` | integrate controlled UI components (MUI, custom selects) |
| `useFieldArray` | dynamic lists of fields |
| `mode` option | when validation runs: `onSubmit` (default), `onBlur`, `onChange`, `onTouched`, `all` |

### Schema validation with Zod

```jsx
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  email: z.string().email("Invalid email"),
  age: z.coerce.number().min(18, "Must be 18+"),
});

const { register, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(schema),
  mode: "onBlur",
});
```

### Controller for controlled components

```jsx
import { Controller } from "react-hook-form";

<Controller
  name="country"
  control={control}
  rules={{ required: "Choose a country" }}
  render={({ field, fieldState }) => (
    <>
      <CustomSelect {...field} options={countries} />
      {fieldState.error && <p>{fieldState.error.message}</p>}
    </>
  )}
/>
```

### Dynamic fields

```jsx
import { useFieldArray } from "react-hook-form";

const { fields, append, remove } = useFieldArray({ control, name: "emails" });

{fields.map((field, index) => (
  <div key={field.id}>   {/* use field.id, not index */}
    <input {...register(`emails.${index}.value`)} />
    <button type="button" onClick={() => remove(index)}>Remove</button>
  </div>
))}
<button type="button" onClick={() => append({ value: "" })}>Add</button>
```

### Server errors

```jsx
try {
  await api.register(data);
} catch (err) {
  setError("email", { type: "server", message: "Email already taken" });
}
```

### Alternatives

| Library | Notes |
| --- | --- |
| React Hook Form | performant, small, popular, uncontrolled approach |
| Formik | controlled, older, heavier |
| TanStack Form | type-safe, framework agnostic |
| Conform / native actions | progressive enhancement with Server Functions |

### When to use a library

Use one when forms are large, have many rules, dynamic fields, or you repeat the same plumbing everywhere. For one or two simple fields, plain React is enough.

---

## 19. Performance and Pitfalls

### Performance

- A controlled form re-renders the owning component on every keystroke. Usually fine.
- If a heavy child is slow, wrap it in `React.memo` and pass stable props, or move form state into a smaller component.
- Use `useDeferredValue` / `useTransition` for expensive derived views (filtering a big list from the input).
- Large forms: uncontrolled + `FormData`, or React Hook Form.

### Pitfalls

| Pitfall | Fix |
| --- | --- |
| Input frozen | `value` without `onChange`; add handler or use `defaultValue` |
| "Uncontrolled to controlled" warning | initial value `""`, not `undefined`/`null` |
| Number input values are strings | convert with `Number()` or `valueAsNumber` |
| Checkbox uses `value` instead of `checked` | use `checked` and `e.target.checked` |
| Unchecked checkbox missing from `FormData` | treat `null` as `false` |
| Page reloads on submit | `e.preventDefault()` or use `action` |
| Button submits unexpectedly | `type="button"` |
| `<label>` not connected | `htmlFor`/`id` or wrap |
| Stale data in edit form | `key` the form by record id |
| State initialised from async props | render form only after data loads |
| Setting `Content-Type` for multipart | let the browser set it |
| Lost keystrokes with rapid updates | functional `setForm(prev => ...)` |
| Trusting client validation | always validate on the server |
| Index keys in dynamic field lists | stable ids |
| Defining the form component inside another component | loses focus every keystroke (remounts); define at module level |

### The "focus lost on each keystroke" bug

```jsx
function Parent() {
  const [v, setV] = useState("");
  // BAD: Field is a NEW component type on every render, so React remounts the input
  const Field = () => <input value={v} onChange={(e) => setV(e.target.value)} />;
  return <Field />;
}

// GOOD: define Field outside, or render the input directly
```

---

## Quick Cheat Sheet

```jsx
// Controlled text
const [v, setV] = useState("");
<input value={v} onChange={(e) => setV(e.target.value)} />

// Checkbox
<input type="checkbox" checked={c} onChange={(e) => setC(e.target.checked)} />

// Radio
<input type="radio" name="g" value="a" checked={v === "a"} onChange={(e) => setV(e.target.value)} />

// Select (multiple: value is an array)
<select value={v} onChange={(e) => setV(e.target.value)}>...</select>

// Textarea uses value too
<textarea value={t} onChange={(e) => setT(e.target.value)} />

// Many fields, one handler
setForm((p) => ({ ...p, [e.target.name]: e.target.type === "checkbox" ? e.target.checked : e.target.value }))

// Uncontrolled
<input name="x" defaultValue="..." />
const data = Object.fromEntries(new FormData(e.currentTarget));

// Submit
<form onSubmit={(e) => { e.preventDefault(); ... }}>

// File
<input type="file" onChange={(e) => setFile(e.target.files[0])} />

// React 19 action
<form action={async (formData) => { ... }}>
const [state, formAction, isPending] = useActionState(fn, initial);
const { pending } = useFormStatus();   // inside the form
const [optimistic, add] = useOptimistic(list, reducer);

// React Hook Form
const { register, handleSubmit, formState: { errors } } = useForm();
<input {...register("email", { required: "Required" })} />
<form onSubmit={handleSubmit(onSubmit)}>
```

Rules of thumb:

- Controlled when you need live logic; uncontrolled/FormData when you do not.
- Never `undefined`/`null` as `value`; use `""`.
- Derive errors from values; do not store them.
- Always label inputs; always validate on the server.
- File inputs are uncontrolled.
- Prefer a library (React Hook Form) for large or complex forms.

---

## Practice Questions

**1. What is the difference between a controlled and an uncontrolled input?**

<details>
<summary>Answer</summary>

A controlled input gets its displayed value from React state (`value` + `onChange`), so React is the source of truth. An uncontrolled input keeps its value in the DOM; you give an initial `defaultValue` and read it with a ref or `FormData` when needed.

</details>

**2. Why does `<input value="hello" />` appear impossible to edit?**

<details>
<summary>Answer</summary>

Providing `value` makes the input controlled; with no `onChange` that updates state, React keeps resetting the displayed text to "hello". Either add an `onChange` that updates state or use `defaultValue`.

</details>

**3. What causes the warning "changing an uncontrolled input to be controlled", and how do you prevent it?**

<details>
<summary>Answer</summary>

The `value` prop started as `undefined` (uncontrolled) and later became defined (controlled). Initialise state with a defined value such as `""`, or use `value={x ?? ""}`.

</details>

**4. How do you read the selected values of a `<select multiple>`?**

<details>
<summary>Answer</summary>

Use `Array.from(e.target.selectedOptions, o => o.value)` in `onChange` and store the array in state. Pass that array to the select's `value` prop.

</details>

**5. How should a checkbox be wired, and how does an unchecked checkbox behave in `FormData`?**

<details>
<summary>Answer</summary>

Use `checked={state}` and `onChange={(e) => setState(e.target.checked)}`. In `FormData`, an unchecked checkbox is omitted entirely (`get()` returns `null`); a checked one submits its `value` (default `"on"`).

</details>

**6. Write one change handler that works for many text, select and checkbox fields.**

<details>
<summary>Answer</summary>

```jsx
function handleChange(e) {
  const { name, type, value, checked } = e.target;
  setForm((prev) => ({ ...prev, [name]: type === "checkbox" ? checked : value }));
}
```

Each input needs a `name` that matches a key in the state object.

</details>

**7. Why should validation errors usually be derived rather than stored in state?**

<details>
<summary>Answer</summary>

Errors are a function of the current values. Computing them during render (`const errors = validate(values)`) guarantees they never go stale or disagree with the inputs, and removes extra state to sync. Only UI concerns like `touched` or server-provided errors need their own state.

</details>

**8. Why can a file input not be controlled, and how do you handle the chosen file?**

<details>
<summary>Answer</summary>

Browsers forbid setting a file input's value programmatically for security reasons. Read `e.target.files` in `onChange` (or a ref/FormData at submit), keep the `File` object in state if needed, validate type/size, and upload with `FormData` without manually setting the Content-Type header.

</details>

**9. What do `useFormStatus`, `useActionState` and `useOptimistic` each do in React 19?**

<details>
<summary>Answer</summary>

`useFormStatus` returns the pending state (and data) of the parent `<form>`'s action, and must be used in a child component of the form. `useActionState(action, initial)` wraps an action and returns `[state, formAction, isPending]`, where the state is the action's last returned value. `useOptimistic` shows a temporary state immediately while an async action is in flight, then settles to the real data.

</details>

**10. When would you choose React Hook Form over plain `useState`, and what is its core idea?**

<details>
<summary>Answer</summary>

Choose it for large or complex forms (many fields, dynamic arrays, schema validation, touched/dirty tracking) where plain state would mean lots of boilerplate and re-renders. Its core idea is registering mostly uncontrolled inputs via refs (`register`), so typing does not re-render the whole form, with `handleSubmit` running validation and delivering the collected data, and `formState` exposing errors and status.

</details>
