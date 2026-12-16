# Angular Reactive Forms

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Reactive Forms Are](#1-what-reactive-forms-are)
2. [Setup and the Building Blocks](#2-setup-and-the-building-blocks)
3. [FormControl, FormGroup and Template Binding](#3-formcontrol-formgroup-and-template-binding)
4. [FormBuilder and NonNullableFormBuilder](#4-formbuilder-and-nonnullableformbuilder)
5. [Typed Forms](#5-typed-forms)
6. [Reading State: value, valueChanges, statusChanges](#6-reading-state-value-valuechanges-statuschanges)
7. [setValue, patchValue, reset and getRawValue](#7-setvalue-patchvalue-reset-and-getrawvalue)
8. [Validators: Built-in and Custom](#8-validators-built-in-and-custom)
9. [Cross-Field Validators](#9-cross-field-validators)
10. [Async Validators and Debounce](#10-async-validators-and-debounce)
11. [updateOn and Disabling Controls](#11-updateon-and-disabling-controls)
12. [Showing Errors and Accessibility](#12-showing-errors-and-accessibility)
13. [Nested Groups and FormArray](#13-nested-groups-and-formarray)
14. [Dynamic Forms](#14-dynamic-forms)
15. [ControlValueAccessor: Custom Form Controls](#15-controlvalueaccessor-custom-form-controls)
16. [Submission, Double Submit and HTTP](#16-submission-double-submit-and-http)
17. [Unsaved Changes Guard](#17-unsaved-changes-guard)
18. [File Upload](#18-file-upload)
19. [Signal Forms](#19-signal-forms)
20. [Testing Forms](#20-testing-forms)
21. [Common Mistakes](#21-common-mistakes)
22. [Quick Cheat Sheet](#quick-cheat-sheet)
23. [Practice Questions](#practice-questions)

---

## 1. What Reactive Forms Are

In reactive forms you build the form model **explicitly in the component class** and bind it to the template. The model is a tree of `AbstractControl` objects:

```
AbstractControl
 |- FormControl   a single value (an input)
 |- FormGroup     a fixed set of named controls (an object)
 |- FormArray     a dynamic list of controls (an array)
 `- FormRecord    a dynamic set of named controls of the same type (a map)
```

Properties that make them attractive for anything beyond a trivial form:

- **Synchronous** data flow: `control.value` is always current.
- **Immutable-feel streams**: `valueChanges` and `statusChanges` observables.
- **Typed** since Angular 14.
- Validators are plain functions, easy to compose and unit test.
- Dynamic structure is easy (add/remove controls at runtime).

Three form systems exist in current Angular: template-driven (`09-angular-template-driven-forms.md`), reactive (this file's main subject) and signal forms (section 19, introduced in Angular 21 and published in the 22.x API with `@publicApi 22.0` tags; see that section for status). Reactive forms are the long-established, most widely used system and will be found in nearly all existing code.

---

## 2. Setup and the Building Blocks

```ts
import { Component } from '@angular/core';
import { ReactiveFormsModule, FormControl, FormGroup, Validators } from '@angular/forms';

@Component({
  selector: 'app-signup',
  imports: [ReactiveFormsModule],
  templateUrl: './signup.component.html',
})
export class SignupComponent {
  form = new FormGroup({
    email: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.email] }),
    password: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.minLength(8)] }),
  });
}
```

Legacy note: with NgModules you import `ReactiveFormsModule` in the NgModule. Missing it gives `Can't bind to 'formGroup' since it isn't a known property of 'form'`.

---

## 3. FormControl, FormGroup and Template Binding

The four binding directives:

| Directive | Binds | Example |
|---|---|---|
| `[formControl]` | A standalone `FormControl` | `<input [formControl]="search">` |
| `[formGroup]` | A `FormGroup` to a form or container | `<form [formGroup]="form">` |
| `formControlName` | A child control by name inside a group | `<input formControlName="email">` |
| `formGroupName` | A nested group by name | `<div formGroupName="address">` |
| `formArrayName` | A `FormArray` by name | `<div formArrayName="tags">` |

A full example:

```html
<form [formGroup]="form" (ngSubmit)="onSubmit()">
  <label for="email">Email</label>
  <input id="email" type="email" formControlName="email" />

  <label for="password">Password</label>
  <input id="password" type="password" formControlName="password" />

  <button type="submit" [disabled]="form.invalid || saving()">Sign up</button>
</form>
```

Standalone control (no form, no group):

```ts
search = new FormControl('', { nonNullable: true });

constructor() {
  this.search.valueChanges
    .pipe(debounceTime(300), distinctUntilChanged(), takeUntilDestroyed())
    .subscribe((q) => this.load(q));
}
```

```html
<input [formControl]="search" placeholder="Search" />
```

`takeUntilDestroyed()` must be called in an injection context (a constructor or field initializer), or be passed a `DestroyRef`. Without it, subscriptions on `valueChanges` of controls owned by the component are usually garbage collected with the component, but streams outliving the control (a service's control, or `merge`d streams) leak.

You can also use `FormControl` with `ngModel`-less custom elements through `ControlValueAccessor` (section 15).

---

## 4. FormBuilder and NonNullableFormBuilder

`FormBuilder` reduces boilerplate: arrays like `['initial', validators]` replace `new FormControl(...)`.

```ts
import { Component, inject } from '@angular/core';
import { FormBuilder, NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

export class ProfileComponent {
  private fb = inject(FormBuilder);

  form = this.fb.group({
    name: ['', [Validators.required, Validators.minLength(2)]],
    age: [null as number | null, [Validators.min(0)]],
    address: this.fb.group({
      street: [''],
      city: ['', Validators.required],
    }),
    tags: this.fb.array<string>([]),
  });
}
```

Array shorthand: `[initialValue, syncValidators, asyncValidators]`.

`NonNullableFormBuilder` (also available as `fb.nonNullable`) creates controls with `nonNullable: true`, which affects what `reset()` does and removes `| null` from the types:

```ts
private fb = inject(NonNullableFormBuilder);

form = this.fb.group({
  name: ['', Validators.required],   // FormControl<string>, not FormControl<string | null>
  role: ['viewer' as 'viewer' | 'admin'],
});
```

Why this matters (details in section 5): a normal `FormControl<string>` created without `nonNullable` becomes `string | null`, because `reset()` sets it to `null`. A non-nullable control resets to its **initial value** instead. Use `NonNullableFormBuilder` by default; use plain `FormBuilder` only when `null` is a meaningful value (for example an empty number input).

---

## 5. Typed Forms

Since Angular 14, controls are generic and types are inferred from the initial values:

```ts
const c = new FormControl('hello');                          // FormControl<string | null>
const d = new FormControl('hello', { nonNullable: true });   // FormControl<string>
const n = new FormControl<number | null>(null);              // FormControl<number | null>

const form = new FormGroup({
  email: new FormControl('', { nonNullable: true }),
  age: new FormControl<number | null>(null),
});

form.value;           // Partial<{ email: string; age: number | null }>
form.getRawValue();   // { email: string; age: number | null }   (full type)
form.controls.email;  // FormControl<string>, no string key lookups, no `any`
```

Key points:

- `form.value` is `Partial<...>` because **disabled controls are omitted** from it. `getRawValue()` includes them and has the complete type.
- `form.controls.email` is strongly typed; `form.get('email')` returns `AbstractControl | null` (string path lookups are looser; prefer `controls.x`).
- Annotating a form type for use in services and inputs:

```ts
import { FormControl, FormGroup } from '@angular/forms';

type LoginForm = FormGroup<{
  email: FormControl<string>;
  password: FormControl<string>;
}>;

@Component({ /* ... */ })
class LoginFields {
  form = input.required<LoginForm>();
}
```

- Typed `FormRecord` is for a map of dynamic keys with the same control type:

```ts
const flags = new FormRecord<FormControl<boolean>>({
  email: new FormControl(true, { nonNullable: true }),
});
flags.addControl('sms', new FormControl(false, { nonNullable: true }));
```

- `UntypedFormGroup`, `UntypedFormControl`, `UntypedFormBuilder` exist as escape hatches (`any`-typed). The Angular 14 migration schematic converted old code to these. New code should not use them.

---

## 6. Reading State: value, valueChanges, statusChanges

Synchronous properties on every control:

| Property | Meaning |
|---|---|
| `value` | Current value (group: object of enabled children) |
| `status` | `'VALID' \| 'INVALID' \| 'PENDING' \| 'DISABLED'` |
| `valid`, `invalid`, `pending`, `disabled`, `enabled` | Boolean views of status |
| `errors` | `ValidationErrors \| null` for this control only |
| `pristine` / `dirty` | Changed by user or not |
| `touched` / `untouched` | Blurred or not |
| `parent`, `root` | Position in tree |

Observables:

```ts
this.form.controls.email.valueChanges.subscribe((v) => console.log('value', v));
this.form.statusChanges.subscribe((s) => console.log('status', s));
```

- `valueChanges` emits whenever the value changes (programmatic or user), **before** the parent value is fully recomputed for that tick; for a group it emits the whole group object when any child changes.
- `statusChanges` emits on validity changes, including `PENDING` during async validation.
- `emitEvent: false` on `setValue/patchValue/reset/disable/enable` suppresses these emissions. `onlySelf: true` stops propagation to ancestors.
- Neither observable emits on subscribe (they are not `BehaviorSubject`s). Use `startWith(control.value)`.
- Since Angular 18, every control has an `events` observable that emits typed events: `ValueChangeEvent`, `StatusChangeEvent`, `PristineChangeEvent`, `TouchedChangeEvent`, `FormSubmittedEvent`, `FormResetEvent`. It is the way to react to touched/pristine changes, which `valueChanges` does not cover.

```ts
import { TouchedChangeEvent } from '@angular/forms';

this.form.events
  .pipe(filter((e): e is TouchedChangeEvent => e instanceof TouchedChangeEvent))
  .subscribe((e) => console.log('touched ->', e.touched));
```

### Using forms with signals

Observables are not signals, but you can convert:

```ts
import { toSignal } from '@angular/core/rxjs-interop';
import { startWith } from 'rxjs';

readonly value = toSignal(this.form.valueChanges.pipe(startWith(this.form.value)));
readonly isValid = toSignal(this.form.statusChanges.pipe(startWith(this.form.status)), {
  initialValue: this.form.status,
});
```

Gotcha: `form.valid` and `form.value` are **plain properties**, not signals. Reading them in a `computed()` or an `effect()` does not create a dependency, so the signal never recomputes. Convert with `toSignal` as above. In a template, change detection (default or `OnPush` when the form event comes from the template) re-reads the properties, so `[disabled]="form.invalid"` works.

---

## 7. setValue, patchValue, reset and getRawValue

```ts
const form = new FormGroup({
  name: new FormControl('', { nonNullable: true }),
  address: new FormGroup({
    city: new FormControl('', { nonNullable: true }),
    zip: new FormControl('', { nonNullable: true }),
  }),
});

// setValue: must match the shape exactly, otherwise it throws
form.setValue({ name: 'Ada', address: { city: 'London', zip: 'N1' } });

// patchValue: partial; unknown keys ignored silently
form.patchValue({ address: { city: 'Paris' } });

// reset: value back to initial (non-nullable) or null (nullable); clears dirty/touched
form.reset();
form.reset({ name: 'Grace' });         // reset with specific values

// getRawValue: includes disabled controls and has the full type
const all = form.getRawValue();
```

| Method | Missing keys | Extra keys | Use when |
|---|---|---|---|
| `setValue` | throws | throws | You have a complete object (catches typos) |
| `patchValue` | ignored | ignored | Updating part, or the API shape differs slightly |

Other state methods: `markAsTouched()`, `markAllAsTouched()` (descendants too), `markAsDirty()`, `markAsPristine()`, `markAsUntouched()`, `markAsPending()`, `updateValueAndValidity()`, `setErrors({...})`, `setValidators()`, `addValidators()`, `removeValidators()`, `clearValidators()`.

Gotcha: after `setValidators`/`addValidators`/`clearValidators` you must call `updateValueAndValidity()` yourself, because changing the validator list does not re-run validation.

```ts
toggleRequiredPhone(required: boolean) {
  const c = this.form.controls.phone;
  required ? c.addValidators(Validators.required) : c.removeValidators(Validators.required);
  c.updateValueAndValidity();
}
```

(`addValidators` and `removeValidators` compare by function reference, so pass the same reference, such as `Validators.required`. Inline closures cannot be removed.)

Gotcha: `reset()` on a group that is bound inside a `<form>` also resets the `FormGroupDirective`'s `submitted` flag only when you call `formGroupDirective.resetForm()` (obtained through a template reference `#fgd="ngForm"` or `viewChild(FormGroupDirective)`). Calling `form.reset()` alone clears control state but `submitted` can stay `true`, and `ng-submitted` styling and submit-gated errors persist.

---

## 8. Validators: Built-in and Custom

The `Validators` class provides static functions:

| Validator | Error key | Error value |
|---|---|---|
| `Validators.required` | `required` | `true` |
| `Validators.requiredTrue` | `required` | `true` (value must be `true`) |
| `Validators.email` | `email` | `true` |
| `Validators.min(n)` / `max(n)` | `min` / `max` | `{ min, actual }` |
| `Validators.minLength(n)` / `maxLength(n)` | `minlength` / `maxlength` | `{ requiredLength, actualLength }` |
| `Validators.pattern(regex)` | `pattern` | `{ requiredPattern, actualValue }` |
| `Validators.nullValidator` | none | does nothing, useful in conditional lists |
| `Validators.compose([...])` | merged | combines several into one |

Note the error keys: `minlength` and `maxlength` are all lowercase for the **key**, while the function names are camel case (`minLength`). This trips people up in templates: `errors?.['minlength']`.

Custom sync validator: a function `(control: AbstractControl) => ValidationErrors | null`. Return `null` when valid, an object (error key to detail) when invalid.

```ts
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

// A validator factory: returns a configured validator
export function forbiddenWords(words: string[]): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = String(control.value ?? '').toLowerCase();
    const hit = words.find((w) => value.includes(w));
    return hit ? { forbiddenWords: { word: hit } } : null;
  };
}

// A plain validator
export const noWhitespaceOnly: ValidatorFn = (c) =>
  typeof c.value === 'string' && c.value.length > 0 && c.value.trim().length === 0
    ? { whitespace: true }
    : null;

form = this.fb.group({
  bio: ['', [Validators.required, forbiddenWords(['spam', 'casino']), noWhitespaceOnly]],
});
```

Behaviour worth knowing:

- Validators are only run when the value changes (or when you call `updateValueAndValidity`).
- All sync validators in the array run and their errors are merged into one `errors` object; the control is invalid if any returns non-null.
- Built-in `minLength`, `maxLength`, `pattern`, `email`, `min` and `max` treat an **empty** value as valid. Pair with `required` to forbid empty.
- `Validators.required` treats `''`, `null`, `undefined` and an empty array as missing. A string with only spaces passes, so add a trim-based custom validator if needed.
- A validator that depends on external state (a signal, a service) will not re-run when that state changes; call `updateValueAndValidity()` yourself, for example inside an `effect`.

---

## 9. Cross-Field Validators

A validator placed on a **group** sees all children. Its error appears on the group (`form.errors`), not on a child.

```ts
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export const passwordsMatch: ValidatorFn = (group: AbstractControl): ValidationErrors | null => {
  const pass = group.get('password')?.value;
  const confirm = group.get('confirm')?.value;
  return pass && confirm && pass !== confirm ? { passwordsMismatch: true } : null;
};

form = this.fb.group(
  {
    password: ['', [Validators.required, Validators.minLength(8)]],
    confirm: ['', Validators.required],
  },
  { validators: passwordsMatch },
);
```

Template:

```html
@if (form.errors?.['passwordsMismatch'] && form.controls.confirm.touched) {
  <p role="alert">Passwords do not match.</p>
}
```

Putting the error on a child instead: a group validator can set errors on children with `setErrors`, but that interferes with the child's own validators (the next child validation overwrites it). A more robust option is to attach the cross-field validator to the **child** and read the sibling through `control.parent`:

```ts
export function matchesField(other: string): ValidatorFn {
  return (control) => {
    const sibling = control.parent?.get(other);
    return sibling && control.value !== sibling.value ? { mismatch: true } : null;
  };
}
// Caveat: changing the sibling does not re-run this control's validator.
```

Hence, with the child approach, also subscribe to the sibling's `valueChanges` and call `control.updateValueAndValidity()`. The group validator does not have this problem, because group validators re-run whenever any child changes.

Another classic cross-field rule, date range:

```ts
export const dateRange: ValidatorFn = (g) => {
  const start = g.get('start')?.value as string | null;
  const end = g.get('end')?.value as string | null;
  return start && end && end < start ? { dateRange: true } : null;  // ISO strings compare lexically
};
```

Group-level async validators exist too: `new FormGroup(controls, { asyncValidators: [...] })`.

---

## 10. Async Validators and Debounce

An async validator returns an `Observable` or `Promise` of `ValidationErrors | null`. It runs only when all sync validators on that control pass.

```ts
import { inject, Injectable } from '@angular/core';
import { AbstractControl, AsyncValidatorFn, ValidationErrors } from '@angular/forms';
import { HttpClient } from '@angular/common/http';
import { catchError, map, Observable, of, switchMap, timer } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class UsernameValidator {
  private http = inject(HttpClient);

  unique(): AsyncValidatorFn {
    return (control: AbstractControl): Observable<ValidationErrors | null> => {
      if (!control.value) return of(null);
      return timer(400).pipe(                                     // debounce
        switchMap(() => this.http.get<{ taken: boolean }>('/api/users/exists', {
          params: { name: control.value },
        })),
        map((r) => (r.taken ? { usernameTaken: true } : null)),
        catchError(() => of(null)),                               // fail open on network error
      );
    };
  }
}

// use
username = new FormControl('', {
  nonNullable: true,
  validators: [Validators.required, Validators.minLength(3)],
  asyncValidators: [inject(UsernameValidator).unique()],
  updateOn: 'blur',               // optional: only validate when leaving the field
});
```

Details:

- While running, `status === 'PENDING'`; show a spinner with `control.pending`. Disable submit with `form.pending || form.invalid`.
- Angular **cancels** the previous async validation (unsubscribes) when the value changes, so `timer(400).pipe(switchMap(...))` gives you a debounce and cancels in-flight requests.
- The observable must complete. Angular uses the first emission with `first()` semantics for observables; `http.get` completes on its own.
- Never debounce with `debounceTime` operator **before** the validator logic through `control.valueChanges` inside the validator; `timer`+`switchMap` is the idiomatic approach.
- `updateOn: 'blur'` is the simplest way to avoid hammering the server.
- Alternatively, define an async validator as a class implementing `AsyncValidator` and provide it with `NG_ASYNC_VALIDATORS` for use as a directive (needed for template-driven forms).
- Async validator **errors thrown** (not caught) put the observable in error state, which surfaces as an unhandled error. Catch and map to `null` or a validation error.

---

## 11. updateOn and Disabling Controls

`updateOn` decides when a control's value and validity update from the UI:

| Value | Updates | Typical use |
|---|---|---|
| `'change'` (default) | On every input event | Instant feedback |
| `'blur'` | When the element loses focus | Async checks, noisy validation |
| `'submit'` | On form submit | Submit-only validation |

```ts
// per control
new FormControl('', { updateOn: 'blur' });

// whole group: children inherit unless they override
new FormGroup({ /* ... */ }, { updateOn: 'submit' });
```

Gotchas: with `updateOn: 'blur'`, `valueChanges` also emits only on blur, and `form.valid` is stale during typing. Programmatic `setValue` always updates immediately regardless of `updateOn`.

### Disabling controls

```ts
form.controls.email.disable();      // status DISABLED, excluded from parent value and validity
form.controls.email.enable();
form.disable({ emitEvent: false });

new FormControl({ value: 'fixed', disabled: true });       // initial disabled state
```

Rules:

- A disabled control is **excluded** from `group.value` and does not affect the group's `valid`. Use `getRawValue()` to include it.
- If **all** children are disabled the group is `DISABLED`.
- **Do not** bind `[disabled]="flag"` on an input that uses `formControlName`. Angular warns: "It looks like you're using the disabled attribute with a reactive form directive." Call `control.disable()` / `enable()` from code (for example from a `valueChanges` subscription) instead.
- Disabling inside a `valueChanges` subscription for the same control can cause recursion; pass `{ emitEvent: false }`.

Conditionally enabling a dependent field:

```ts
this.form.controls.shipSeparately.valueChanges
  .pipe(takeUntilDestroyed())
  .subscribe((on) => {
    const c = this.form.controls.shippingAddress;
    on ? c.enable() : c.disable();
  });
```

---

## 12. Showing Errors and Accessibility

### A reusable pattern with a getter or signal-friendly helper

```ts
get email() { return this.form.controls.email; }
```

```html
<label for="email">Email</label>
<input
  id="email"
  type="email"
  formControlName="email"
  [attr.aria-invalid]="email.invalid && email.touched"
  [attr.aria-describedby]="email.invalid && email.touched ? 'email-error' : null"
/>

@if (email.invalid && (email.touched || submitted())) {
  <div id="email-error" role="alert">
    @if (email.hasError('required')) { <p>Email is required.</p> }
    @else if (email.hasError('email')) { <p>Enter a valid email.</p> }
  </div>
}
```

`control.hasError('required')` and `control.getError('minlength')` are the methods, and both accept a path for nested controls: `form.hasError('required', ['address', 'city'])`.

### A reusable error component

```ts
import { Component, input } from '@angular/core';
import { AbstractControl } from '@angular/forms';

const MESSAGES: Record<string, (e: any) => string> = {
  required: () => 'This field is required.',
  email: () => 'Enter a valid email address.',
  minlength: (e) => `Minimum ${e.requiredLength} characters.`,
  maxlength: (e) => `Maximum ${e.requiredLength} characters.`,
  pattern: () => 'Invalid format.',
};

@Component({
  selector: 'app-field-error',
  template: `
    @if (control().invalid && (control().touched || control().dirty)) {
      <p class="error" role="alert">{{ message() }}</p>
    }
  `,
})
export class FieldErrorComponent {
  control = input.required<AbstractControl>();

  message() {
    const errors = this.control().errors ?? {};
    const key = Object.keys(errors)[0];
    return key ? (MESSAGES[key]?.(errors[key]) ?? 'Invalid value.') : '';
  }
}
```

`message()` is a method, called on each change detection. That works for a template that re-renders from user events, but note that touching state from code (`markAllAsTouched`) in a zoneless app needs a render trigger; user events and `async` pipes provide it, but a bare `setTimeout` does not.

### Accessibility checklist for errors

- Associate each message with its input: `aria-describedby` pointing at the error element id.
- Set `aria-invalid="true"` on invalid inputs (as attribute binding: `[attr.aria-invalid]`).
- Every input needs a `<label for>` or `aria-label`; a placeholder is not a label.
- Use `role="alert"` (or `aria-live="polite"`) so screen readers announce new messages. Keep the container in the DOM and change its content for the most reliable announcements.
- Do not rely on colour alone; include text or an icon.
- On failed submit, move focus to the first invalid control:

```ts
private focusFirstInvalid() {
  const el = this.host.nativeElement.querySelector<HTMLElement>('.ng-invalid[formControlName]');
  el?.focus();
}
```

- Use `autocomplete` attributes and the proper `type` (`email`, `tel`) to help assistive tech and browsers.
- Use `<fieldset><legend>` for radio groups and checkbox groups.

---

## 13. Nested Groups and FormArray

Nested groups mirror a nested object:

```ts
form = this.fb.group({
  name: [''],
  address: this.fb.group({ street: [''], city: ['', Validators.required] }),
});
```

```html
<form [formGroup]="form">
  <input formControlName="name" />
  <div formGroupName="address">
    <input formControlName="street" />
    <input formControlName="city" />
  </div>
</form>
```

Reading nested controls: `form.controls.address.controls.city`, or `form.get('address.city')` (untyped).

### FormArray: a dynamic list

```ts
import { FormArray, FormControl, FormGroup, NonNullableFormBuilder, Validators } from '@angular/forms';

export class OrderComponent {
  private fb = inject(NonNullableFormBuilder);

  form = this.fb.group({
    customer: ['', Validators.required],
    items: this.fb.array([this.newItem()], { validators: [minItems(1)] }),
  });

  get items() { return this.form.controls.items; }

  newItem() {
    return this.fb.group({
      sku: ['', Validators.required],
      qty: [1, [Validators.required, Validators.min(1)]],
    });
  }

  addItem() { this.items.push(this.newItem()); }
  removeItem(i: number) { this.items.removeAt(i); }
}

const minItems = (n: number): ValidatorFn => (c) =>
  (c as FormArray).length >= n ? null : { minItems: { required: n } };
```

```html
<form [formGroup]="form" (ngSubmit)="submit()">
  <div formArrayName="items">
    @for (item of items.controls; track item; let i = $index) {
      <div [formGroupName]="i">
        <input formControlName="sku" placeholder="SKU" />
        <input formControlName="qty" type="number" />
        <button type="button" (click)="removeItem(i)">Remove</button>
      </div>
    }
  </div>
  <button type="button" (click)="addItem()">Add item</button>
  <button type="submit">Place order</button>
</form>
```

Details:

- `track item` tracks by the control object identity, which is stable and correct. Tracking by `$index` would recycle DOM for different controls on removal and cause stale focus or animation glitches.
- `[formGroupName]="i"` uses the index as the key for array children. For an array of simple controls use `[formControlName]="i"`.
- Array methods: `push`, `insert(i, c)`, `removeAt(i)`, `setControl(i, c)`, `clear()`, `at(i)`, `length`.
- Replacing the whole list from server data: `items.clear(); data.forEach(d => items.push(this.newItem(d)))`, because `patchValue` on a `FormArray` **cannot create** missing controls; it only sets values of existing ones.
- An add button inside a form must be `type="button"`, otherwise it submits.

---

## 14. Dynamic Forms

When the fields come from metadata (a CMS, a backend schema), generate controls from a configuration:

```ts
type FieldConfig =
  | { key: string; label: string; type: 'text' | 'email'; required?: boolean }
  | { key: string; label: string; type: 'select'; options: string[]; required?: boolean };

@Component({
  selector: 'app-dynamic-form',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      @for (f of fields(); track f.key) {
        <label [for]="f.key">{{ f.label }}</label>
        @switch (f.type) {
          @case ('select') {
            <select [id]="f.key" [formControlName]="f.key">
              @for (o of f.options; track o) { <option [value]="o">{{ o }}</option> }
            </select>
          }
          @default {
            <input [id]="f.key" [type]="f.type" [formControlName]="f.key" />
          }
        }
      }
      <button>Send</button>
    </form>
  `,
})
export class DynamicFormComponent {
  fields = input.required<FieldConfig[]>();
  submitted = output<Record<string, unknown>>();

  form = new FormGroup<Record<string, FormControl>>({});

  constructor() {
    effect(() => {
      const group: Record<string, FormControl> = {};
      for (const f of this.fields()) {
        group[f.key] = new FormControl('', {
          nonNullable: true,
          validators: f.required ? [Validators.required] : [],
        });
      }
      this.form = new FormGroup(group);
    });
  }

  submit() { if (this.form.valid) this.submitted.emit(this.form.getRawValue()); }
}
```

Alternatives to rebuilding the entire group: `form.addControl(name, control)`, `removeControl`, `registerControl`, `setControl`, or a `FormRecord` for a keyed map. For a conditional section, `@if` hides DOM only; the control still exists and still affects validity. To exclude hidden fields from validation, **disable** or **remove** the control.

---

## 15. ControlValueAccessor: Custom Form Controls

`ControlValueAccessor` (CVA) is the interface that connects any component to `formControl`, `formControlName` and `ngModel`. Built-in accessors exist for inputs, selects, checkboxes and radios; you write one for a custom widget (star rating, date picker, tag input).

```
FormControl  <--writeValue(v)--  CVA  <--  your component's view
FormControl  --onChange(v)-->    CVA  -->  user interaction
```

Interface:

| Method | Called when | You do |
|---|---|---|
| `writeValue(v)` | Model to view (setValue, initial, reset) | Update your internal state/display |
| `registerOnChange(fn)` | Setup | Store `fn`; call it when the user changes the value |
| `registerOnTouched(fn)` | Setup | Store `fn`; call it on blur |
| `setDisabledState?(d)` | Control enabled/disabled | Reflect disabled state |

A star rating control with signals:

```ts
import { ChangeDetectionStrategy, Component, forwardRef, signal } from '@angular/core';
import { ControlValueAccessor, NG_VALUE_ACCESSOR } from '@angular/forms';

@Component({
  selector: 'app-star-rating',
  changeDetection: ChangeDetectionStrategy.OnPush,
  providers: [
    { provide: NG_VALUE_ACCESSOR, useExisting: forwardRef(() => StarRatingComponent), multi: true },
  ],
  template: `
    <div role="radiogroup" aria-label="Rating">
      @for (n of [1, 2, 3, 4, 5]; track n) {
        <button
          type="button"
          role="radio"
          [attr.aria-checked]="value() === n"
          [disabled]="disabled()"
          (click)="select(n)"
          (blur)="onTouched()"
        >{{ n <= value() ? '*' : '-' }}</button>
      }
    </div>
  `,
})
export class StarRatingComponent implements ControlValueAccessor {
  value = signal(0);
  disabled = signal(false);

  private onChange: (v: number) => void = () => {};
  onTouched: () => void = () => {};

  writeValue(v: number | null): void { this.value.set(v ?? 0); }
  registerOnChange(fn: (v: number) => void): void { this.onChange = fn; }
  registerOnTouched(fn: () => void): void { this.onTouched = fn; }
  setDisabledState(isDisabled: boolean): void { this.disabled.set(isDisabled); }

  select(n: number) {
    if (this.disabled()) return;
    this.value.set(n);
    this.onChange(n);   // tell the form
    this.onTouched();
  }
}
```

Usage: `<app-star-rating formControlName="rating" />`.

Notes:

- `forwardRef` is needed because the class is referenced in its own decorator before it is defined. In current Angular versions with `useExisting: forwardRef(() => X)` is still the documented pattern.
- Always call `onTouched` on blur, otherwise `touched` never becomes true and error gating on `touched` fails.
- Do not call `onChange` from `writeValue`; that would create a feedback loop.
- To add validation from inside the component, also provide `NG_VALIDATORS` and implement `Validator`.
- An alternative to providers: inject `NgControl` into the component and set `this.ngControl.valueAccessor = this` in the constructor. This gives access to the control (for error display) without the circular-dependency provider trick. Do not combine it with `NG_VALUE_ACCESSOR` providers.
- In signal forms, custom controls are simpler: implement `FormValueControl` with a `value = model()` (section 19). CVA components can still be used there for backward compatibility.

---

## 16. Submission, Double Submit and HTTP

`ngSubmit` is emitted by the `FormGroupDirective` on the form element. It prevents the browser's native submission.

```ts
import { Component, inject, signal } from '@angular/core';
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { finalize } from 'rxjs';

export class SignupComponent {
  private http = inject(HttpClient);
  private fb = inject(NonNullableFormBuilder);

  saving = signal(false);
  serverError = signal<string | null>(null);

  form = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  onSubmit() {
    if (this.saving()) return;                 // double submit guard
    if (this.form.invalid) {
      this.form.markAllAsTouched();            // reveal every error
      return;
    }

    this.saving.set(true);
    this.serverError.set(null);

    this.http
      .post<{ id: string }>('/api/signup', this.form.getRawValue())
      .pipe(finalize(() => this.saving.set(false)))
      .subscribe({
        next: () => this.form.reset(),
        error: (err: HttpErrorResponse) => {
          if (err.status === 422 && err.error?.fieldErrors) {
            // map server-side validation errors onto controls
            for (const [field, message] of Object.entries<string>(err.error.fieldErrors)) {
              this.form.get(field)?.setErrors({ server: message });
            }
          } else {
            this.serverError.set('Something went wrong. Try again.');
          }
        },
      });
  }
}
```

Template excerpt:

```html
<form [formGroup]="form" (ngSubmit)="onSubmit()">
  ...
  @if (serverError(); as msg) { <p role="alert">{{ msg }}</p> }
  <button type="submit" [disabled]="saving()">
    {{ saving() ? 'Saving...' : 'Sign up' }}
  </button>
</form>
```

Double submit protections, in layers:

1. A `saving` signal/flag checked in the handler (works even if Enter submits).
2. Disable the button while saving (visual feedback).
3. Make the API idempotent or send an idempotency key for critical writes.
4. Use `exhaustMap` with a `Subject` of submit events when using a stream style; it ignores new clicks while a request is in flight.

```ts
private submit$ = new Subject<void>();

constructor() {
  this.submit$
    .pipe(
      exhaustMap(() => this.http.post('/api/signup', this.form.getRawValue())),
      takeUntilDestroyed(),
    )
    .subscribe();
}
```

Notes on server errors: `setErrors` on a control is wiped by the next validation run (when the user edits the field). That is the desired behaviour for server errors: they clear when the user changes the field. To show a server-side error on the first non-hidden spot, check `control.hasError('server')`.

---

## 17. Unsaved Changes Guard

Warn users before navigating away from a dirty form. A functional `canDeactivate` guard works with any component exposing a method.

```ts
// guards/unsaved-changes.guard.ts
import { CanDeactivateFn } from '@angular/router';

export interface HasUnsavedChanges {
  hasUnsavedChanges(): boolean;
}

export const unsavedChangesGuard: CanDeactivateFn<HasUnsavedChanges> = (component) =>
  !component.hasUnsavedChanges() ||
  confirm('You have unsaved changes. Leave this page?');
```

```ts
// route
{ path: 'edit/:id', component: EditComponent, canDeactivate: [unsavedChangesGuard] }
```

```ts
// component
export class EditComponent implements HasUnsavedChanges {
  form = this.fb.group({ /* ... */ });
  private saved = false;

  hasUnsavedChanges() { return this.form.dirty && !this.saved; }

  async save() {
    await firstValueFrom(this.api.save(this.form.getRawValue()));
    this.saved = true;
    this.form.markAsPristine();
    this.router.navigate(['/list']);
  }
}
```

The router guard does **not** protect against closing the tab or reloading. For that, listen to `beforeunload`:

```ts
@HostListener('window:beforeunload', ['$event'])
onBeforeUnload(e: BeforeUnloadEvent) {
  if (this.hasUnsavedChanges()) e.preventDefault();   // browser shows a generic prompt
}
```

Use `markAsPristine()` after a successful save, otherwise navigation after saving still prompts.

---

## 18. File Upload

File inputs have **no built-in** value accessor for `File` objects, so `formControlName` on `<input type="file">` binds the string path and fails to give you the file (and `setValue` on it throws an `InvalidStateError`). Handle the `change` event and store the `File` in the control programmatically, or write a CVA.

```ts
form = this.fb.group({
  title: ['', Validators.required],
  file: new FormControl<File | null>(null, [Validators.required, maxSize(5 * 1024 * 1024)]),
});

onFileChange(event: Event) {
  const input = event.target as HTMLInputElement;
  const file = input.files?.[0] ?? null;
  this.form.controls.file.setValue(file);
  this.form.controls.file.markAsDirty();
}

upload() {
  const { title, file } = this.form.getRawValue();
  const fd = new FormData();
  fd.append('title', title);
  if (file) fd.append('file', file, file.name);
  this.http.post('/api/upload', fd).subscribe();   // do not set Content-Type manually
}
```

```html
<input type="file" accept="image/*" (change)="onFileChange($event)" />
<!-- do NOT add formControlName here -->
```

```ts
export const maxSize = (bytes: number): ValidatorFn => (c) =>
  c.value instanceof File && c.value.size > bytes ? { maxSize: { max: bytes, actual: c.value.size } } : null;
```

Notes: do not set `Content-Type` yourself for `FormData`; the browser adds the boundary. Validate type and size on the server too. Upload progress is covered in `12-angular-http-client.md`.

---

## 19. Signal Forms

Signal forms are the newer, signal-based form system in `@angular/forms/signals`. Verified status: the package types in Angular 22.3.3 mark the core API (`form`, `FormField`, `FormRoot`, `required`, `email`, `validate`, `submit`, ...) with `@publicApi 22.0`. They first appeared as experimental in Angular 21; whether the API was labelled stable at 22.0 should be checked against the release notes for your exact version (I confirmed the type tags, not the official stability announcement). A few parts remain explicitly `@experimental` (for example `provideExperimentalWebMcpForms`). Existing apps overwhelmingly use reactive forms, which are fully supported and not deprecated.

The model is a plain **writable signal**; the form is a tree of fields built **over** it, and the model stays the source of truth.

```ts
import { Component, signal } from '@angular/core';
import {
  form, FormField, FormRoot, required, email, minLength, validate, submit,
} from '@angular/forms/signals';

interface Login { email: string; password: string; }

@Component({
  selector: 'app-login',
  imports: [FormField, FormRoot],
  template: `
    <form [formRoot]="loginForm">
      <label>Email <input type="email" [formField]="loginForm.email" /></label>
      @if (loginForm.email().touched() && loginForm.email().invalid()) {
        @for (e of loginForm.email().errors(); track e) { <p role="alert">{{ e.message }}</p> }
      }

      <label>Password <input type="password" [formField]="loginForm.password" /></label>

      <button type="submit" [disabled]="loginForm().submitting()">Log in</button>
    </form>
  `,
})
export class LoginComponent {
  model = signal<Login>({ email: '', password: '' });

  loginForm = form(
    this.model,
    (p) => {
      required(p.email, { message: 'Email is required' });
      email(p.email, { message: 'Enter a valid email' });
      required(p.password);
      minLength(p.password, 8, { message: 'At least 8 characters' });
      validate(p.password, ({ value }) =>
        value() === 'password' ? { kind: 'weak', message: 'Too common' } : null,
      );
    },
    {
      submission: {
        action: async (f) => {
          await this.auth.login(f().value());
        },
      },
    },
  );
}
```

How it differs from reactive forms:

| Aspect | Reactive forms | Signal forms |
|---|---|---|
| Source of truth | Form object holds the value | Your model signal |
| State access | Properties/observables (`ctrl.value`, `valueChanges`) | Signals: `f.email().value()`, `.valid()`, `.touched()`, `.errors()` |
| Declaring rules | Validators passed to each control | A schema function with path-based rules (`required(p.email)`) |
| Binding | `formControlName` / `formControl` | `[formField]="form.path"` |
| Dynamic rules | `addValidators` + `updateValueAndValidity` | Rules receive signal logic, recompute automatically (for example `disabled(p.x, ({valueOf}) => ...)`) |
| Zoneless friendly | Needs change-detection triggers for programmatic changes | Native signals |
| Arrays | `FormArray` | Array in the model; `applyEach(p.items, itemSchema)` |

Other items exported by the package (verified in the type definitions): `disabled`, `hidden`, `readonly`, `min`, `max`, `maxLength`, `pattern`, `validateAsync`, `validateHttp`, `applyEach`, `apply`, `applyWhen`, `applyWhenValue`, `schema`, `debounce`, `metadata`, `FormValueControl`, `FormCheckboxControl`, `provideSignalFormsConfig`, and `compatForm` in `@angular/forms/signals/compat` for mixing in existing `FormControl`s. The directive was named `Field` / `[field]` in early Angular 21 previews and is `FormField` / `[formField]` in the 22 types; older tutorials may show the earlier name. The exact option shapes (for example the `message` option on validators and the callback argument of `validate`) are shown above from the documentation I know; I did not run this sample, so treat it as illustrative and check the typings in your version.

State per field (read by calling the field): `value`, `valid`, `invalid`, `pending`, `touched`, `dirty`, `disabled`, `hidden`, `readonly`, `errors`, `errorSummary`, `submitting`.

`submit(form, action)` runs the action only when valid (configurable with `ignoreValidators`), sets `submitting()` while it runs, **refuses concurrent submissions** (returns `false`), and lets the action return server errors that attach to specific fields. This gives built-in double-submit protection that reactive forms need to do by hand.

A custom control in signal forms is a component with a `model()` input named `value`:

```ts
import { Component, model } from '@angular/core';
import { FormValueControl } from '@angular/forms/signals';

@Component({
  selector: 'app-counter',
  template: `<button type="button" (click)="value.set(value() + 1)">{{ value() }}</button>`,
})
export class CounterComponent implements FormValueControl<number> {
  value = model(0);
}
// <app-counter [formField]="f.count" />
```

When to pick which for new code: signal forms for greenfield, signals-first or zoneless apps where you accept a newer API; reactive forms for existing code, the broadest library ecosystem (Angular Material, third-party CVAs) and maximum stability of examples and documentation.

---

## 20. Testing Forms

Reactive forms are testable in plain TypeScript, with no DOM:

```ts
import { FormControl, FormGroup, Validators } from '@angular/forms';
import { passwordsMatch } from './validators';

describe('passwordsMatch', () => {
  const make = (p: string, c: string) =>
    new FormGroup(
      { password: new FormControl(p), confirm: new FormControl(c) },
      { validators: passwordsMatch },
    );

  it('is valid when equal', () => expect(make('abc12345', 'abc12345').valid).toBeTrue());
  it('sets mismatch error', () =>
    expect(make('abc12345', 'xyz').errors).toEqual({ passwordsMismatch: true }));
});
```

(`toBeTrue()` is Jasmine; with Vitest, which is the default test runner in new CLI projects from v21 on, use `toBe(true)`.)

Component tests with the DOM:

```ts
import { ComponentFixture, TestBed } from '@angular/core/testing';

describe('SignupComponent', () => {
  let fixture: ComponentFixture<SignupComponent>;
  let component: SignupComponent;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [SignupComponent],
      providers: [provideHttpClient(), provideHttpClientTesting()],
    }).compileComponents();
    fixture = TestBed.createComponent(SignupComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('shows an error after blur on an empty required email', () => {
    const input: HTMLInputElement = fixture.nativeElement.querySelector('#email');
    input.dispatchEvent(new Event('blur'));
    fixture.detectChanges();
    expect(fixture.nativeElement.textContent).toContain('Email is required');
  });

  it('updates the control from user input', () => {
    const input: HTMLInputElement = fixture.nativeElement.querySelector('#email');
    input.value = 'a@b.com';
    input.dispatchEvent(new Event('input'));
    expect(component.form.controls.email.value).toBe('a@b.com');
  });

  it('does not submit when invalid', () => {
    const http = TestBed.inject(HttpTestingController);
    component.onSubmit();
    http.expectNone('/api/signup');
  });
});
```

Tips: dispatch `input` events (not `change`) for text inputs; dispatch `blur` to set `touched`; call `fixture.detectChanges()` after state changes; for async validators with `timer`, use `fakeAsync` + `tick(400)` and `flush()`; for custom CVAs test through a small host component with a `FormControl`.

---

## 21. Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Forgot `ReactiveFormsModule` in `imports` | `Can't bind to 'formGroup'` | Import it in the component |
| `formControlName` outside a `[formGroup]` | `formControlName must be used with a parent formGroup directive` | Wrap in the group, or use `[formControl]` |
| Missing control name in the group | `Cannot find control with name: 'x'` | Match keys in class and template |
| Using `[disabled]` attr with `formControlName` | Console warning, inconsistent state | `control.disable()` / `enable()` |
| `setValue` with partial object | Throws | `patchValue` or full object |
| Button without `type="button"` inside a form | Form submits on click | Add `type="button"` |
| Add/remove validators without `updateValueAndValidity()` | Stale validity | Call it afterwards |
| Using `form.value` for disabled controls | Missing fields | `getRawValue()` |
| `form.valid` inside `computed`/`effect` | Never updates | `toSignal(statusChanges)` |
| Untracked subscriptions to `valueChanges` in long-lived scopes | Memory leak, duplicate calls | `takeUntilDestroyed()` |
| Creating `new FormGroup` in a getter or template method | New instance every change detection, state lost | Create once in a field/constructor |
| `reset()` expecting initial value on nullable control | Becomes `null` | Use `nonNullable: true` |
| `track $index` in `@for` over `FormArray.controls` after removal | Wrong values or focus | `track control` (identity) |
| Async validator without debounce or cancellation | Request per keystroke | `timer` + `switchMap` or `updateOn: 'blur'` |
| `formControlName` on `<input type="file">` | File not captured | Handle `change`, `setValue(file)` |
| Mixing `ngModel` with `formControlName` | Deprecated, confusing | Use only one |
| Group validator error expected on a child | Not found on child | Check `form.errors`, not `child.errors` |
| `form.reset()` then errors still show after submit | `submitted` flag remains | `formGroupDirective.resetForm()` |

---

## Quick Cheat Sheet

```ts
// build (non-nullable)
private fb = inject(NonNullableFormBuilder);
form = this.fb.group({
  email: ['', [Validators.required, Validators.email]],
  address: this.fb.group({ city: [''] }),
  tags: this.fb.array<string>([]),
}, { validators: crossFieldFn });

// read
form.value; form.getRawValue(); form.valid; form.controls.email.errors;
control.hasError('required'); control.touched; control.dirty; control.pending;

// write
form.setValue({...}); form.patchValue({...}); form.reset(); form.disable();
control.setValidators([...]); control.updateValueAndValidity();
form.markAllAsTouched();

// observe
control.valueChanges / statusChanges / events
toSignal(form.valueChanges.pipe(startWith(form.value)))
```

```html
<form [formGroup]="form" (ngSubmit)="submit()">
  <input formControlName="email" />
  <div formGroupName="address"><input formControlName="city" /></div>
  <div formArrayName="tags">
    @for (c of tags.controls; track c; let i = $index) { <input [formControlName]="i" /> }
  </div>
</form>
```

| Task | API |
|---|---|
| Validate on blur | `{ updateOn: 'blur' }` |
| Async validator | `asyncValidators: [fn]` with `timer(ms)` + `switchMap` |
| Group validator | `fb.group(controls, { validators })` |
| Custom control | `NG_VALUE_ACCESSOR` + `ControlValueAccessor` |
| Unsaved changes | `canDeactivate` guard + `markAsPristine()` after save |
| Double submit | `saving` flag + `exhaustMap` |
| Signal forms | `form(signal)`, `[formField]`, `[formRoot]`, `@angular/forms/signals` |

---

## Practice Questions

**1. Why use `NonNullableFormBuilder` (or `nonNullable: true`)?**

<details><summary>Answer</summary>

By default a `FormControl<string>` is typed `string | null` because `reset()` sets the value to `null`. A non-nullable control resets to its initial value and its type has no `null`, which removes null checks and gives accurate types for `value` and `getRawValue()`.

</details>

**2. What is the difference between `form.value` and `form.getRawValue()`?**

<details><summary>Answer</summary>

`value` omits disabled controls and is typed `Partial<...>`. `getRawValue()` includes disabled controls and has the full type. Use `getRawValue()` when you need every field, such as when sending locked fields to an API.

</details>

**3. `setValue` vs `patchValue`: when does each throw or ignore?**

<details><summary>Answer</summary>

`setValue` requires the exact shape: missing or extra keys throw. `patchValue` accepts a partial object and silently ignores keys that do not exist. Neither can create new controls inside a `FormArray`; add them with `push`.

</details>

**4. A "passwords must match" rule: where do you place the validator and where does the error appear?**

<details><summary>Answer</summary>

On the parent `FormGroup` (`validators` option), which re-runs whenever any child changes. The error appears on the group (`form.errors?.['passwordsMismatch']`), not on a child control, so display it by checking the form's errors, typically along with the confirm control's `touched` state.

</details>

**5. How do you debounce an async username-uniqueness validator and cancel stale requests?**

<details><summary>Answer</summary>

Return `timer(400).pipe(switchMap(() => http.get(...)), map(...), catchError(() => of(null)))`. Angular unsubscribes from the previous validation observable when the value changes again, cancelling the pending timer or request. Alternatively set `updateOn: 'blur'`. Display progress with `control.pending`.

</details>

**6. What are the four methods of `ControlValueAccessor` and what does each do?**

<details><summary>Answer</summary>

`writeValue(v)` receives model values into the view, `registerOnChange(fn)` gives you the function to call when the user changes the value, `registerOnTouched(fn)` gives you the function to call on blur, and the optional `setDisabledState(d)` reflects disabled state. The component is registered with `NG_VALUE_ACCESSOR` and `multi: true`.

</details>

**7. Why should you not bind `[disabled]` on an input that has `formControlName`?**

<details><summary>Answer</summary>

The form model owns the disabled state. A template `disabled` attribute can desynchronise from the control, and Angular warns about it. Call `control.disable()` or `control.enable()` from the class, or create the control with `{ value, disabled: true }`.

</details>

**8. Why does `form.valid` not work inside a `computed()`, and what is the fix?**

<details><summary>Answer</summary>

`valid`, `value` and `status` are plain properties updated imperatively, so signals cannot track them. Convert the stream with `toSignal(form.statusChanges.pipe(startWith(form.status)), { initialValue: form.status })` (and likewise for `valueChanges`), or use signal forms where state is signals.

</details>

**9. How do you prevent double submission of a form?**

<details><summary>Answer</summary>

Use a `saving` flag checked at the start of the handler (because Enter can fire submit regardless of button state), disable the button while saving, clear the flag in `finalize`, and optionally use `exhaustMap` on a submit `Subject` or an idempotency key on the server. Signal forms' `submit()` refuses concurrent submissions on its own.

</details>

**10. What are the main differences between reactive forms and signal forms?**

<details><summary>Answer</summary>

Signal forms are built over a writable signal that stays the source of truth, expose all state as signals (`field().value()`, `.valid()`, `.touched()`, `.errors()`), declare rules in a schema function (`required(p.email)`), bind with `[formField]` (and `[formRoot]` on the form), and handle submission through `submit()`. Reactive forms hold the value inside `FormControl` objects, use properties and observables, and bind with `formControlName`. Signal forms live in `@angular/forms/signals`; reactive forms remain fully supported and are far more common in existing code.

</details>
