# JavaScript Objects & Classes
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Object Literals and Property Access](#1-object-literals-and-property-access)
2. [Computed Keys and Shorthand Syntax](#2-computed-keys-and-shorthand-syntax)
3. [Property Descriptors and defineProperty](#3-property-descriptors-and-defineproperty)
4. [Getters and Setters](#4-getters-and-setters)
5. [Freeze, Seal and preventExtensions](#5-freeze-seal-and-preventextensions)
6. [Enumerability and Ownership](#6-enumerability-and-ownership)
7. [Copying and Merging: Spread and Object.assign](#7-copying-and-merging-spread-and-objectassign)
8. [Optional Chaining and Nullish Handling](#8-optional-chaining-and-nullish-handling)
9. [Symbols as Keys](#9-symbols-as-keys)
10. [Classes: Constructor and Methods](#10-classes-constructor-and-methods)
11. [Static Members, Private Fields and Static Blocks](#11-static-members-private-fields-and-static-blocks)
12. [Class Accessors and new.target](#12-class-accessors-and-newtarget)
13. [Inheritance with extends and super](#13-inheritance-with-extends-and-super)
14. [Mixins](#14-mixins)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. Object Literals and Property Access

An **object** is a collection of **key-value pairs** (called *properties*). The easiest way to create one is an **object literal** using `{ }`.

```js
const user = {
  name: "Asha",
  age: 28,
  isAdmin: false,
};

console.log(user.name);      // Asha   (dot notation)
console.log(user["age"]);    // 28     (bracket notation)
```

You can add, change and delete properties at any time (unless the object is frozen, see section 5):

```js
user.email = "asha@example.com";   // add
user.age = 29;                      // update
delete user.isAdmin;                // remove

console.log(user);
// { name: 'Asha', age: 29, email: 'asha@example.com' }
```

| Syntax            | When to use                                              |
|-------------------|----------------------------------------------------------|
| `obj.key`         | The key is a valid identifier known at write time        |
| `obj["key"]`      | The key has spaces/dashes, or is stored in a variable    |

```js
const settings = { "dark-mode": true };
console.log(settings["dark-mode"]);   // true
// settings.dark-mode  -> would be parsed as settings.dark - mode

const field = "dark-mode";
console.log(settings[field]);         // true
```

> Common mistake: accessing a missing property does not throw. It returns `undefined`.

```js
console.log(user.phone);   // undefined
```

- Keys are always **strings or Symbols**. Numbers are converted to strings.
- Integer-like keys are ordered **ascending first**, then string keys in **insertion order**, then symbols.
- Objects are **reference types**: assigning copies the reference, not the object.
- `in` checks the whole prototype chain; `Object.hasOwn` checks only the object itself.

```js
const o = { b: 1, 2: "two", a: 2, 1: "one" };
console.log(Object.keys(o));   // [ '1', '2', 'b', 'a' ]

const p = { x: 1 };
const q = p;          // same object
q.x = 99;
console.log(p.x);     // 99

console.log("x" in p);              // true
console.log("toString" in p);       // true  (inherited from Object.prototype)
console.log(Object.hasOwn(p, "toString")); // false
```

Methods in object literals:

```js
const counter = {
  count: 0,
  inc() {            // method shorthand
    this.count++;
    return this;     // enables chaining
  },
};
console.log(counter.inc().inc().count);   // 2
```

- `this` inside a method depends on **how it is called**, not where it is defined. Detach the method and `this` is lost.
- Arrow functions as properties do **not** get their own `this`.
- `__proto__` inside a literal sets the prototype (`{ __proto__: other }`), but `Object.create` is clearer.

```js
const person = {
  name: "Ravi",
  hello() { return `Hi ${this.name}`; },
  helloArrow: () => `Hi ${this?.name}`,
};

console.log(person.hello());        // Hi Ravi
const fn = person.hello;
// fn();  -> in strict mode: TypeError (this is undefined)
console.log(person.helloArrow());   // Hi undefined  (this is NOT person)
```

- Duplicate keys in a literal are allowed; the last one wins.
- Objects compare by **identity**: `{} === {}` is `false`.

```js
console.log({ a: 1, a: 2 });   // { a: 2 }
console.log({} === {});        // false
```

---

## 2. Computed Keys and Shorthand Syntax

**Property shorthand:** when the variable name equals the key, write it once.

```js
const name = "Mira";
const age = 31;

const user = { name, age };      // same as { name: name, age: age }
console.log(user);               // { name: 'Mira', age: 31 }
```

**Computed keys:** put an expression in `[ ]` to build the key at runtime.

```js
const key = "color";
const car = { [key]: "red" };
console.log(car);   // { color: 'red' }
```

Computed keys can contain any expression:

```js
let i = 0;
const ids = {
  ["user_" + ++i]: "a",
  ["user_" + ++i]: "b",
  [`user_${++i}`]: "c",
};
console.log(ids);   // { user_1: 'a', user_2: 'b', user_3: 'c' }
```

Method shorthand, computed methods, and `get`/`set` all combine:

```js
const action = "save";
const api = {
  [action]() { return "saving..."; },
  [`${action}All`]() { return "saving all..."; },
};
console.log(api.save());      // saving...
console.log(api.saveAll());   // saving all...
```

A very common real-world pattern: dynamic updates in state (React-style reducers).

```js
const state = { name: "A", age: 1 };
function update(state, field, value) {
  return { ...state, [field]: value };
}
console.log(update(state, "age", 2));   // { name: 'A', age: 2 }
console.log(state);                     // { name: 'A', age: 1 }  (unchanged)
```

- Computed keys are evaluated **in order**, left to right, and converted with `ToPropertyKey` (string or symbol).
- Anonymous functions assigned to computed keys get a `name` derived from the key.
- Objects used as keys are converted using `toString()` (this is why `Map` exists).

```js
const k = { toString() { return "hello"; } };
const o = { [k]: 1 };
console.log(o);   // { hello: 1 }

const fnObj = { ["dyn" + "amic"]: function () {} };
console.log(fnObj.dynamic.name);   // dynamic

const m = {};
m[{}] = 1;
m[{ a: 1 }] = 2;           // both become "[object Object]"
console.log(Object.keys(m));   // [ '[object Object]' ]
```

---

## 3. Property Descriptors and defineProperty

Every property has hidden **attributes** that control its behaviour. A normal property you create with `=` has all of them set to `true`.

| Attribute      | Meaning                                              |
|----------------|------------------------------------------------------|
| `value`        | The stored value (data property)                     |
| `writable`     | Can the value be changed?                            |
| `enumerable`   | Does it show up in `for...in`, `Object.keys`, spread?|
| `configurable` | Can it be deleted or its attributes changed?         |

```js
const obj = { a: 1 };
console.log(Object.getOwnPropertyDescriptor(obj, "a"));
// { value: 1, writable: true, enumerable: true, configurable: true }
```

`Object.defineProperty(obj, key, descriptor)` creates or modifies a property. **Missing attributes default to `false`** when creating.

```js
const product = {};
Object.defineProperty(product, "id", {
  value: 101,
  writable: false,
  enumerable: true,
  configurable: false,
});

product.id = 202;               // silently ignored (throws TypeError in strict mode)
console.log(product.id);        // 101
delete product.id;              // false, not configurable
console.log(product.id);        // 101
```

Hidden (non-enumerable) property:

```js
const o = {};
Object.defineProperty(o, "secret", { value: 42 });   // enumerable defaults to false
console.log(o.secret);          // 42
console.log(Object.keys(o));    // []
console.log(JSON.stringify(o)); // {}
console.log(o);                 // {}
```

Define many at once with `Object.defineProperties`, or read all descriptors with `Object.getOwnPropertyDescriptors`.

```js
const x = Object.defineProperties({}, {
  a: { value: 1, enumerable: true },
  b: { value: 2 },
});
console.log(Object.getOwnPropertyDescriptors(x));
// {
//   a: { value: 1, writable: false, enumerable: true, configurable: false },
//   b: { value: 2, writable: false, enumerable: false, configurable: false }
// }
```

- A property is **either** a data property (`value`/`writable`) **or** an accessor (`get`/`set`). Mixing them throws `TypeError`.
- Once `configurable: false`, you can only: change `writable` from `true` to `false`, or change the value if still writable. You cannot re-enable anything.
- Strict mode (modules and classes are always strict) turns silent failures into `TypeError`.

```js
"use strict";
const o = {};
Object.defineProperty(o, "x", { value: 1 });

try { o.x = 2; } catch (e) { console.log(e.constructor.name); }   // TypeError
try { Object.defineProperty(o, "x", { value: 3 }); }
catch (e) { console.log(e.message); }   // Cannot redefine property: x

try {
  Object.defineProperty({}, "y", { value: 1, get() { return 1; } });
} catch (e) {
  console.log(e.constructor.name);      // TypeError
}
```

- `Object.defineProperty` is how libraries (Vue 2 reactivity, legacy polyfills) intercept access.
- Use `Object.fromEntries` + descriptors when you need to **clone with attributes preserved**: `Object.create(Object.getPrototypeOf(o), Object.getOwnPropertyDescriptors(o))`.

---

## 4. Getters and Setters

A **getter** runs a function when you *read* a property. A **setter** runs when you *assign* to it. They look like normal properties from the outside.

```js
const rect = {
  width: 4,
  height: 5,
  get area() {
    return this.width * this.height;
  },
};

console.log(rect.area);   // 20  (no parentheses!)
rect.width = 10;
console.log(rect.area);   // 50
```

```js
const person = {
  first: "Ada",
  last: "Lovelace",
  get fullName() { return `${this.first} ${this.last}`; },
  set fullName(value) {
    [this.first, this.last] = value.split(" ");
  },
};

person.fullName = "Grace Hopper";
console.log(person.first);      // Grace
console.log(person.fullName);   // Grace Hopper
```

- A getter without a setter is **read-only**: assignments are ignored (or throw in strict mode).
- Getters are great for **computed/derived values** and **validation** in setters.
- Getters are **not** copied as getters by spread or `Object.assign`: they are *evaluated* and the result is copied as a plain value.

```js
const temp = {
  _c: 25,
  get f() { return this._c * 9 / 5 + 32; },
  set f(v) {
    if (typeof v !== "number") throw new TypeError("Number required");
    this._c = (v - 32) * 5 / 9;
  },
};
temp.f = 212;
console.log(temp._c);   // 100

const copy = { ...temp };
console.log(Object.getOwnPropertyDescriptor(copy, "f"));
// { value: 212, writable: true, enumerable: true, configurable: true }
```

Using `defineProperty` for accessors:

```js
const acct = { _balance: 0 };
Object.defineProperty(acct, "balance", {
  get() { return this._balance; },
  set(v) { if (v < 0) throw new RangeError("negative"); this._balance = v; },
  enumerable: true,
});
acct.balance = 50;
console.log(acct.balance);   // 50
```

- Getters can be **lazy and memoized**: replace themselves with a data property on first access.
- The convention `_name` is only a convention; use `#private` fields in classes for true privacy.
- Accessors live on the prototype when defined in a class, so they are shared and not own properties of instances.

```js
const config = {
  get heavy() {
    console.log("computing...");
    const value = [1, 2, 3].reduce((a, b) => a + b);
    Object.defineProperty(this, "heavy", { value, enumerable: true });
    return value;
  },
};
console.log(config.heavy);   // computing...  then 6
console.log(config.heavy);   // 6  (no recompute)
```

---

## 5. Freeze, Seal and preventExtensions

Three levels of locking an object:

| Method                       | Add props | Delete props | Change values |
|------------------------------|:---------:|:------------:|:-------------:|
| `Object.preventExtensions`   | No        | Yes          | Yes           |
| `Object.seal`                | No        | No           | Yes           |
| `Object.freeze`              | No        | No           | No            |

```js
const settings = Object.freeze({ theme: "dark", size: 12 });
settings.theme = "light";    // ignored (TypeError in strict mode)
settings.newProp = 1;        // ignored
delete settings.size;        // ignored

console.log(settings);       // { theme: 'dark', size: 12 }
console.log(Object.isFrozen(settings));   // true
```

```js
const s = Object.seal({ a: 1 });
s.a = 2;          // OK
s.b = 3;          // ignored
delete s.a;       // ignored
console.log(s);   // { a: 2 }
console.log(Object.isSealed(s), Object.isFrozen(s));   // true false

const e = Object.preventExtensions({ x: 1 });
e.y = 2;                      // ignored
delete e.x;                   // allowed
console.log(e, Object.isExtensible(e));   // {} false
```

- All three are **shallow**. Nested objects remain mutable.

```js
const cfg = Object.freeze({ db: { host: "localhost" } });
cfg.db.host = "remote";
console.log(cfg.db.host);   // remote
```

Deep freeze with recursion:

```js
function deepFreeze(obj) {
  Reflect.ownKeys(obj).forEach((key) => {
    const value = obj[key];
    if (value && typeof value === "object") deepFreeze(value);
  });
  return Object.freeze(obj);
}

const c = deepFreeze({ db: { host: "localhost" }, list: [1, 2] });
c.db.host = "x";
console.log(c.db.host);   // localhost
try { "use strict"; c.list.push(3); } catch (e) { console.log(e.constructor.name); }
// TypeError: Cannot add property 2, object is not extensible
```

- Freezing an array makes `push`, `pop`, `sort` etc. throw `TypeError` (they use strict semantics internally).
- Frozen objects can be optimized by engines and make accidental mutation bugs loud in strict mode.
- `Object.freeze` on a `Map`/`Set` does **not** stop `.set()`/`.add()`: their data is internal, not properties.
- `structuredClone(obj)` creates a deep copy (not frozen status, and no functions).
- TypeScript's `as const` / `readonly` is compile-time only; `freeze` is runtime.

---

## 6. Enumerability and Ownership

- **Own** property: defined directly on the object.
- **Inherited** property: found through the prototype chain.
- **Enumerable**: appears in loops and `Object.keys`.

```js
const parent = { inherited: 1 };
const child = Object.create(parent);
child.own = 2;

for (const key in child) console.log(key);
// own
// inherited
```

`for...in` walks **own and inherited** enumerable **string** keys. That is usually not what you want.

| Method                              | Own | Inherited | Non-enumerable | Symbols | Returns         |
|-------------------------------------|:---:|:---------:|:--------------:|:-------:|-----------------|
| `for...in`                          | Yes | **Yes**   | No             | No      | keys (iteration)|
| `Object.keys(o)`                    | Yes | No        | No             | No      | string[]        |
| `Object.values(o)`                  | Yes | No        | No             | No      | values[]        |
| `Object.entries(o)`                 | Yes | No        | No             | No      | [key, value][]  |
| `Object.getOwnPropertyNames(o)`     | Yes | No        | **Yes**        | No      | string[]        |
| `Object.getOwnPropertySymbols(o)`   | Yes | No        | Yes            | Only    | symbol[]        |
| `Reflect.ownKeys(o)`                | Yes | No        | **Yes**        | **Yes** | (string/symbol)[]|

```js
const base = { fromBase: 1 };
const obj = Object.create(base);
obj.visible = "a";
Object.defineProperty(obj, "hidden", { value: "b", enumerable: false });
obj[Symbol("id")] = 7;

console.log(Object.keys(obj));                  // [ 'visible' ]
console.log(Object.entries(obj));               // [ [ 'visible', 'a' ] ]
console.log(Object.getOwnPropertyNames(obj));   // [ 'visible', 'hidden' ]
console.log(Object.getOwnPropertySymbols(obj)); // [ Symbol(id) ]
console.log(Reflect.ownKeys(obj));              // [ 'visible', 'hidden', Symbol(id) ]

const seen = [];
for (const k in obj) seen.push(k);
console.log(seen);                              // [ 'visible', 'fromBase' ]
```

Safe iteration:

```js
for (const [k, v] of Object.entries(obj)) console.log(k, v);   // visible a
// Or guard for...in:
for (const k in obj) if (Object.hasOwn(obj, k)) console.log(k);   // visible
```

- Prefer `Object.hasOwn(obj, key)` (ES2022) over `obj.hasOwnProperty(key)`: it works on objects with a `null` prototype or an overridden `hasOwnProperty`.
- Class methods are **non-enumerable**, which is why they do not show in `for...in` on instances.
- `JSON.stringify` uses own enumerable string keys only.

```js
const bare = Object.create(null);
bare.x = 1;
// bare.hasOwnProperty("x");  -> TypeError: not a function
console.log(Object.hasOwn(bare, "x"));   // true

class A { method() {} }
const a = new A();
a.field = 1;
console.log(Object.keys(a));                     // [ 'field' ]
console.log(Object.getOwnPropertyNames(A.prototype)); // [ 'constructor', 'method' ]
for (const k in a) console.log(k);               // field
```

Ordering rule (`OrdinaryOwnPropertyKeys`): integer indices ascending, then strings by creation order, then symbols by creation order.

```js
const o = { z: 1, 10: "a", 2: "b", [Symbol("s")]: 0, a: 2 };
console.log(Reflect.ownKeys(o));   // [ '2', '10', 'z', 'a', Symbol(s) ]
```

---

## 7. Copying and Merging: Spread and Object.assign

Both create a **shallow copy**.

```js
const original = { a: 1, b: 2 };
const copy1 = { ...original };
const copy2 = Object.assign({}, original);

copy1.a = 100;
console.log(original.a);   // 1
console.log(copy2);        // { a: 1, b: 2 }
```

Merge (later keys win):

```js
const defaults = { theme: "light", lang: "en" };
const user = { lang: "fr" };
console.log({ ...defaults, ...user });   // { theme: 'light', lang: 'fr' }
```

| Feature                          | Spread `{...a}`        | `Object.assign(t, a)`        |
|----------------------------------|------------------------|------------------------------|
| Creates new object               | Always                 | Only if target is `{}`       |
| Triggers **setters** on target   | No (defines properties)| **Yes** (uses `[[Set]]`)     |
| Copies own enumerable props      | Yes                    | Yes                          |
| Copies symbols                   | Yes                    | Yes                          |
| Copies inherited props           | No                     | No                           |
| Invokes source getters           | Yes                    | Yes                          |

- Both are **shallow**: nested objects are shared.
- `null`/`undefined` sources are ignored; primitives are boxed (strings spread into indexed keys).

```js
const a = { nested: { n: 1 } };
const b = { ...a };
b.nested.n = 2;
console.log(a.nested.n);   // 2  (shared!)

console.log({ ...null, ...undefined, ...{ x: 1 } });   // { x: 1 }
console.log({ ..."hi" });                              // { '0': 'h', '1': 'i' }
```

Deep copy options:

```js
const deep = structuredClone({ d: new Date(0), nested: { n: 1 }, set: new Set([1]) });
console.log(deep.nested, deep.set);   // { n: 1 } Set(1) { 1 }
// JSON.parse(JSON.stringify(x)) loses Dates (become strings), undefined, functions, Maps...
```

- `structuredClone` throws on functions and DOM nodes and does not preserve prototypes (class instances become plain objects).
- Spread **drops the prototype**: `{ ...instance }` is a plain object with only own enumerable props.
- To clone with prototype and descriptors:

```js
class Point { constructor(x) { this.x = x; } norm() { return Math.abs(this.x); } }
const p = new Point(-3);

const spread = { ...p };
console.log(spread instanceof Point);   // false
console.log(typeof spread.norm);        // undefined

const clone = Object.create(
  Object.getPrototypeOf(p),
  Object.getOwnPropertyDescriptors(p)
);
console.log(clone instanceof Point, clone.norm());   // true 3
```

- Merging with getters preserved: use `Object.defineProperties(target, Object.getOwnPropertyDescriptors(src))`.
- Object rest: `const { a, ...rest } = obj;` collects the remaining own enumerable props.

```js
const { id, ...others } = { id: 1, name: "x", role: "y" };
console.log(others);   // { name: 'x', role: 'y' }
```

---

## 8. Optional Chaining and Nullish Handling

Reading a property of `undefined`/`null` throws. **Optional chaining `?.`** stops and returns `undefined` instead.

```js
const user = { profile: { city: "Pune" } };

// console.log(user.address.city);   // TypeError: Cannot read properties of undefined
console.log(user.address?.city);     // undefined
console.log(user.profile?.city);     // Pune
```

Three forms:

```js
const obj = { list: [10, 20], greet() { return "hi"; } };

console.log(obj?.list?.[1]);        // 20     (bracket access)
console.log(obj.greet?.());         // hi     (call only if function exists)
console.log(obj.missing?.());       // undefined
console.log(obj.nope?.deep.chain);  // undefined  (short-circuits the WHOLE chain)
```

Combine with **nullish coalescing `??`** for defaults. `??` only replaces `null`/`undefined`, unlike `||` which replaces all falsy values.

```js
const cfg = { retries: 0, name: "" };
console.log(cfg.retries || 3);   // 3   (0 is falsy: probably a bug)
console.log(cfg.retries ?? 3);   // 0
console.log(cfg.name ?? "anon"); // ""
console.log(cfg.other ?? "n/a"); // n/a
```

Assignment variants:

```js
const o = { a: null, b: 0 };
o.a ??= "default";   // assign if null/undefined
o.b ||= 5;           // assign if falsy
o.c &&= 1;           // assign only if truthy (c is undefined so nothing happens)
console.log(o);      // { a: 'default', b: 5 }
```

- `?.` cannot be on the left side of an assignment: `a?.b = 1` is a `SyntaxError`.
- `?.` only checks `null`/`undefined`: `0?.x`, `""?.length` work normally.
- Overusing `?.` hides bugs: only use it where absence is **legitimately possible**.
- `delete a?.b` is valid; `new a?.()` is invalid.
- Mixing `??` with `||`/`&&` without parentheses is a `SyntaxError`.

```js
console.log(""?.length);       // 0
console.log(null?.length);     // undefined
// const bad = a ?? b || c;    // SyntaxError
const good = (null ?? 0) || 5;
console.log(good);             // 5
```

---

## 9. Symbols as Keys

A **Symbol** is a unique, immutable primitive. Two symbols are never equal, even with the same description. Used as keys, they cannot collide with string keys.

```js
const id1 = Symbol("id");
const id2 = Symbol("id");
console.log(id1 === id2);    // false

const user = { name: "Neel", [id1]: 123 };
console.log(user[id1]);      // 123
console.log(user);           // { name: 'Neel', [Symbol(id)]: 123 }
```

- Symbol keys are **skipped** by `for...in`, `Object.keys`, `Object.entries` and `JSON.stringify`.
- They are **included** by `Object.assign`, spread, `Object.getOwnPropertySymbols` and `Reflect.ownKeys`.
- `Symbol.for("key")` uses a **global registry**: the same key returns the same symbol.

```js
const s = Symbol("meta");
const o = { a: 1, [s]: "hidden" };

console.log(Object.keys(o));             // [ 'a' ]
console.log(JSON.stringify(o));          // {"a":1}
console.log({ ...o }[s]);                // hidden

console.log(Symbol.for("app") === Symbol.for("app"));   // true
console.log(Symbol.keyFor(Symbol.for("app")));          // app
console.log(s.description);                              // meta
```

### Well-known symbols

Well-known symbols let your objects hook into language behaviour.

| Symbol                  | Used by                                     |
|-------------------------|---------------------------------------------|
| `Symbol.iterator`       | `for...of`, spread, destructuring           |
| `Symbol.asyncIterator`  | `for await...of`                            |
| `Symbol.toPrimitive`    | Conversion to primitive (`+obj`, template)  |
| `Symbol.toStringTag`    | `Object.prototype.toString` label           |
| `Symbol.hasInstance`    | Customises `instanceof`                     |

```js
class Range {
  constructor(from, to) { this.from = from; this.to = to; }
  *[Symbol.iterator]() {
    for (let i = this.from; i <= this.to; i++) yield i;
  }
  get [Symbol.toStringTag]() { return "Range"; }
  [Symbol.toPrimitive](hint) {
    return hint === "number" ? this.to - this.from : `Range(${this.from}-${this.to})`;
  }
}

const r = new Range(1, 4);
console.log([...r]);            // [ 1, 2, 3, 4 ]
console.log(String(r));         // Range(1-4)
console.log(+r);                // 3
console.log(Object.prototype.toString.call(r));   // [object Range]
```

Symbols for **pseudo-private** metadata (not truly private: `getOwnPropertySymbols` reveals them). For hard privacy use `#fields`.

---

## 10. Classes: Constructor and Methods

A **class** is a blueprint for creating objects with shared behaviour.

```js
class Dog {
  constructor(name) {
    this.name = name;       // instance property
  }
  bark() {                  // method (shared on the prototype)
    return `${this.name} says woof`;
  }
}

const d = new Dog("Rex");
console.log(d.bark());      // Rex says woof
console.log(d instanceof Dog);   // true
```

Rules:
- `constructor` runs automatically with `new`. A class has at most one.
- Calling a class **without `new`** throws `TypeError: Class constructor Dog cannot be invoked without 'new'`.
- Class bodies run in **strict mode**.

**Class fields** declare instance properties directly:

```js
class Counter {
  count = 0;                      // public field
  step = 1;
  increment = () => {             // arrow field: `this` is bound to the instance
    this.count += this.step;
  };
  reset() { this.count = 0; }     // normal method: `this` depends on caller
}

const c = new Counter();
const inc = c.increment;
inc(); inc();
console.log(c.count);   // 2

const reset = c.reset;
// reset();  // TypeError: Cannot set properties of undefined
```

- Class declarations are **hoisted but not initialised** (temporal dead zone): using before the declaration line throws `ReferenceError`.
- Methods are **non-enumerable** and live on `Dog.prototype`; fields are **own** properties.
- `typeof Dog` is `"function"`: classes are special functions.

```js
console.log(typeof Dog);                         // function
console.log(Object.keys(d));                     // [ 'name' ]
console.log(Object.hasOwn(d, "bark"));           // false
console.log(Object.hasOwn(Dog.prototype, "bark"));  // true
```

- Class expressions can be anonymous or named: `const A = class Inner {}`; `Inner` is only visible inside.
- Class field initialisers run **before** the constructor body (in a base class) or right **after `super()`** returns (in a derived class).
- Methods can be computed and generators/async:

```js
const method = "dynamic";
class Svc {
  [method]() { return "ok"; }
  async fetchData() { return 1; }
  *ids() { yield 1; yield 2; }
  static async create() { return new Svc(); }
}
console.log(new Svc().dynamic());   // ok
console.log([...new Svc().ids()]);  // [ 1, 2 ]
```

- Returning an **object** from a constructor replaces `this`; returning a primitive is ignored.

```js
class Odd { constructor() { return { replaced: true }; } }
console.log(new Odd());   // { replaced: true }
```

---

## 11. Static Members, Private Fields and Static Blocks

**Static** members belong to the **class itself**, not to instances.

```js
class MathUtil {
  static PI = 3.14159;
  static square(n) { return n * n; }
}

console.log(MathUtil.PI);          // 3.14159
console.log(MathUtil.square(4));   // 16
// new MathUtil().square(4);       // TypeError: not a function
```

**Private fields** start with `#` and are only accessible inside the class body.

```js
class Account {
  #balance = 0;

  deposit(amount) {
    if (amount <= 0) throw new RangeError("Amount must be positive");
    this.#balance += amount;
    return this;
  }
  get balance() { return this.#balance; }
}

const acc = new Account().deposit(100);
console.log(acc.balance);    // 100
// console.log(acc.#balance);  // SyntaxError (outside the class)
console.log(acc);            // Account {}
```

Private methods, private static, and the `#x in obj` brand check:

```js
class Secret {
  static #count = 0;
  #value;

  constructor(v) { this.#value = v; Secret.#count++; }

  #mask() { return "*".repeat(String(this.#value).length); }   // private method
  show() { return this.#mask(); }

  static get created() { return Secret.#count; }
  static isSecret(obj) { return #value in obj; }   // ergonomic brand check
}

const s = new Secret("abcd");
console.log(s.show());              // ****
console.log(Secret.created);        // 1
console.log(Secret.isSecret(s));    // true
console.log(Secret.isSecret({}));   // false
```

- Static members are **inherited** by subclasses (`class B extends A` gives `B.staticMethod`).
- Inside a static method, `this` is the class (or subclass) on which it was called.
- Private names are **hard private**: not visible to `Object.keys`, `JSON.stringify`, proxies, or `Reflect.ownKeys`. They are not accessible from subclasses either.

```js
class Base { static create() { return new this(); } }
class Child extends Base {}
console.log(Child.create() instanceof Child);   // true  (this === Child)
```

### Static initialisation blocks

`static { ... }` runs once when the class is defined. Useful for complex static setup with try/catch or access to private statics.

```js
class Config {
  static #env;
  static values = {};

  static {
    try {
      Config.#env = "production";
      Config.values.debug = Config.#env !== "production";
    } catch {
      Config.#env = "unknown";
    }
  }

  static get env() { return Config.#env; }
}
console.log(Config.env);            // production
console.log(Config.values);         // { debug: false }
```

Design notes:
- Private fields are stored per-instance in an internal slot: they incur no prototype lookup but cannot be accessed via `obj[name]`.
- Accessing a private field on the wrong object throws `TypeError` (unlike public props returning `undefined`).
- Private fields + `Proxy`: a proxy does **not** have the target's private fields, so methods using `this.#x` called through a proxy throw. Bind methods to the target.
- Old convention `_name` and `WeakMap` private patterns are mostly replaced by `#`.

```js
class P { #x = 1; getX() { return this.#x; } }
const proxied = new Proxy(new P(), {});
try { proxied.getX(); } catch (e) { console.log(e.constructor.name); }   // TypeError
```

---

## 12. Class Accessors and new.target

`get` and `set` in a class define **accessor properties** on the prototype. Use them to validate or derive values.

```js
class Temperature {
  #celsius = 0;

  get fahrenheit() { return this.#celsius * 9 / 5 + 32; }
  set fahrenheit(f) { this.#celsius = (f - 32) * 5 / 9; }

  get celsius() { return this.#celsius; }
  set celsius(c) {
    if (c < -273.15) throw new RangeError("Below absolute zero");
    this.#celsius = c;
  }
}

const t = new Temperature();
t.fahrenheit = 212;
console.log(t.celsius);      // 100
try { t.celsius = -500; } catch (e) { console.log(e.message); }   // Below absolute zero
```

- Defining only a getter makes the property read-only (assignment throws in strict mode, which classes use).
- Accessors are on the prototype; they are **not** own properties of the instance and not copied by spread.
- Static accessors: `static get instance() {}`.

```js
class User {
  #name;
  constructor(n) { this.#name = n; }
  get name() { return this.#name; }
}
const u = new User("Kai");
try { u.name = "Zed"; } catch (e) { console.log(e.message); }
// Cannot set property name of #<User> which has only a getter
console.log({ ...u });   // {}   (accessor not copied)
```

### New.target

`new.target` is `undefined` in a normal call and refers to the constructor invoked with `new`. In an inherited constructor it is the **most derived class**.

```js
class Shape {
  constructor() {
    if (new.target === Shape) {
      throw new TypeError("Shape is abstract");
    }
    this.kind = new.target.name;
  }
}
class Circle extends Shape {}

console.log(new Circle().kind);   // Circle
try { new Shape(); } catch (e) { console.log(e.message); }   // Shape is abstract
```

Abstract-method enforcement and function usage:

```js
class Repo {
  constructor() {
    if (this.find === Repo.prototype.find) {
      // subclass did not override
      throw new Error(`${new.target.name} must implement find()`);
    }
  }
  find() {}
}
class UserRepo extends Repo { find() { return "found"; } }
class BadRepo extends Repo {}

console.log(new UserRepo().find());   // found
try { new BadRepo(); } catch (e) { console.log(e.message); }   // BadRepo must implement find()

function Legacy() {
  if (!new.target) return new Legacy();   // safe-call without new
  this.ok = true;
}
console.log(Legacy().ok);   // true
```

---

## 13. Inheritance with extends and super

`extends` creates a **subclass** that reuses (inherits) the parent's properties and methods. `super(...)` calls the parent constructor; `super.method()` calls the parent's version of a method.

```js
class Animal {
  constructor(name) { this.name = name; }
  speak() { return `${this.name} makes a sound`; }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);             // MUST come before using `this`
    this.breed = breed;
  }
  speak() {                  // override
    return `${super.speak()} - Woof!`;
  }
}

const d = new Dog("Rex", "Lab");
console.log(d.speak());                    // Rex makes a sound - Woof!
console.log(d instanceof Dog, d instanceof Animal);   // true true
```

- In a derived constructor you **must call `super()` before touching `this`**, otherwise `ReferenceError`.
- If you omit the constructor entirely, JavaScript generates `constructor(...args) { super(...args); }`.
- Static methods are inherited and can use `super.staticMethod()`.
- You can extend **built-ins**: `Array`, `Error`, `Map`, `Promise`.

```js
class Base { constructor() { this.a = 1; } }
class Bad extends Base {
  constructor() {
    // this.b = 2;   // ReferenceError: Must call super constructor first
    super();
    this.b = 2;
  }
}
console.log(new Bad());   // Bad { a: 1, b: 2 }

class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = "ValidationError";
    this.field = field;
  }
}
try { throw new ValidationError("Bad email", "email"); }
catch (e) {
  console.log(e instanceof Error, e.name, e.field);   // true ValidationError email
}

class Stack extends Array {
  peek() { return this[this.length - 1]; }
}
const st = Stack.from([1, 2, 3]);
console.log(st.peek(), st instanceof Array);   // 3 true
console.log(st.map((x) => x * 2) instanceof Stack);   // true (Symbol.species)
```

- Under the hood: `Dog.prototype.__proto__ === Animal.prototype` and `Dog.__proto__ === Animal` (so static members inherit). More in the prototypes note.
- `super` in object literal methods works too (via `[[HomeObject]]`).
- `extends` accepts **any expression** returning a constructor, including `null` (rare) or a mixin function call.
- Field initialisers of the subclass run **after** `super()` returns. Calling an overridable method from a base constructor is a classic bug:

```js
class A {
  constructor() { this.init(); }
  init() { console.log("A.init"); }
}
class B extends A {
  value = 42;
  init() { console.log("B.init, value =", this.value); }
}
new B();   // B.init, value = undefined   (field not yet initialised!)
```

- Prefer **composition** for "has-a" relationships; use inheritance for true "is-a".
- Deep hierarchies are brittle (fragile base class problem). Keep depth at 2 to 3.

```js
const base = { hi() { return "base hi"; } };
const derived = {
  __proto__: base,
  hi() { return super.hi() + " + derived"; },
};
console.log(derived.hi());   // base hi + derived
```

---

## 14. Mixins

JavaScript has **single inheritance**: a class can extend only one parent. A **mixin** is a way to add reusable behaviour from multiple sources.

Simplest form: copy methods onto a prototype.

```js
const canFly = { fly() { return `${this.name} flies`; } };
const canSwim = { swim() { return `${this.name} swims`; } };

class Duck { constructor(name) { this.name = name; } }
Object.assign(Duck.prototype, canFly, canSwim);

const d = new Duck("Donald");
console.log(d.fly());    // Donald flies
console.log(d.swim());   // Donald swims
```

### Subclass factory mixins

A mixin is a **function that takes a class and returns a subclass**. They compose cleanly and work with `super` and `instanceof` on the resulting chain.

```js
const Serializable = (Base) => class extends Base {
  serialize() { return JSON.stringify(this); }
};

const Timestamped = (Base) => class extends Base {
  createdAt = "2024-01-01";
  age() { return "old"; }
};

class Entity { constructor(id) { this.id = id; } }

class Post extends Serializable(Timestamped(Entity)) {
  constructor(id, title) { super(id); this.title = title; }
}

const p = new Post(1, "Hello");
console.log(p.serialize());   // {"id":1,"createdAt":"2024-01-01","title":"Hello"}
console.log(p.age());         // old
console.log(p instanceof Entity);   // true
```

- Name collisions: the **last applied** mixin wins; use `super.method()` inside mixins to cooperate.
- `instanceof` for a mixin itself does not work; add `Symbol.hasInstance` or a brand symbol if you need to check.
- Mixins that copy methods (`Object.assign`) do not copy accessors correctly and break `super`. Prefer the factory form.

```js
const Loud = (Base) => class extends Base {
  speak() { return super.speak().toUpperCase() + "!"; }
};
const Polite = (Base) => class extends Base {
  speak() { return "Please, " + super.speak(); }
};

class Person { speak() { return "hello"; } }
class Greeter extends Polite(Loud(Person)) {}
console.log(new Greeter().speak());   // Please, HELLO!

// Brand check for a mixin
const Brand = Symbol("Serializable");
const Ser = (B) => class extends B { get [Brand]() { return true; } };
const isSer = (o) => !!o?.[Brand];
console.log(isSer(new (Ser(Object))()), isSer({}));   // true false
```

- Tooling: deep mixin chains make stack traces and TypeScript typing harder. Consider **composition** (inject collaborators) when mixins grow.

---

## Quick Cheat Sheet

```js
// Objects
const o = { a, [key]: v, method() {}, get x() {}, set x(v) {} };
o.a; o["a"]; o?.a?.b; o.fn?.();
Object.keys(o); Object.values(o); Object.entries(o);
Object.fromEntries([["a", 1]]);
Object.hasOwn(o, "a");
Reflect.ownKeys(o);                    // everything, incl. symbols & hidden
Object.defineProperty(o, "k", { value: 1, writable: false, enumerable: false, configurable: false });
Object.freeze(o); Object.seal(o); Object.preventExtensions(o);
const copy = { ...o };  structuredClone(o);

// Classes
class A extends B {
  field = 1;  #priv = 2;
  static s = 3;  static #ps = 4;
  static { /* init */ }
  constructor() { super(); if (new.target === A) {} }
  get x() {}  set x(v) {}
  #secret() {}
  static create() { return new this(); }
}
const Mixin = (Base) => class extends Base { /* ... */ };
```

| Need                              | Use                                      |
|-----------------------------------|------------------------------------------|
| Loop own enumerable keys          | `Object.keys` / `Object.entries`         |
| Include hidden + symbols          | `Reflect.ownKeys`                        |
| Check own property                | `Object.hasOwn`                          |
| Shallow copy / merge              | `{ ...a, ...b }`                         |
| Deep copy                         | `structuredClone`                        |
| Immutable config                  | `Object.freeze` (or `deepFreeze`)        |
| True privacy                      | `#field`                                 |
| Default only for null/undefined   | `??`                                     |
| Abstract base class               | `new.target` check                       |
| Multiple behaviours               | Mixin factories / composition            |

Gotchas:
- Spread/assign are shallow; spread loses the prototype and turns getters into values.
- `for...in` includes inherited enumerable properties.
- In a derived class, call `super()` before `this`.
- Do not call overridable methods in constructors.
- Detached methods lose `this`; use arrow fields or `.bind`.

---

## Practice Questions

**1.** What does this print?
```js
const o = { b: 1, 2: "x", a: 2, 1: "y" };
console.log(Object.keys(o));
```
<details><summary>Answer</summary>

`[ '1', '2', 'b', 'a' ]`. Integer-like keys come first in ascending order, then string keys in insertion order.
</details>

**2.** What is the difference between `Object.keys(o)` and `Reflect.ownKeys(o)`?
<details><summary>Answer</summary>

`Object.keys` returns only own, enumerable, **string** keys. `Reflect.ownKeys` returns all own keys: strings, symbols, enumerable or not.
</details>

**3.** What is logged?
```js
const o = {};
Object.defineProperty(o, "x", { value: 1 });
o.x = 2;
console.log(o.x, Object.keys(o));
```
<details><summary>Answer</summary>

`1 []`. The property defaults to `writable: false` and `enumerable: false`. The assignment is silently ignored in sloppy mode (it would throw `TypeError` in strict mode).
</details>

**4.** Why does this log `2`?
```js
const a = Object.freeze({ inner: { n: 1 } });
a.inner.n = 2;
console.log(a.inner.n);
```
<details><summary>Answer</summary>

`Object.freeze` is **shallow**. The top-level object is locked, but `inner` is a separate object and remains mutable. Use a recursive `deepFreeze`.
</details>

**5.** Output?
```js
const cfg = { retries: 0 };
console.log(cfg.retries || 3, cfg.retries ?? 3);
```
<details><summary>Answer</summary>

`3 0`. `||` treats `0` as falsy; `??` only falls back for `null`/`undefined`.
</details>

**6.** What is the output and why?
```js
const base = { greet() { return "hi " + this.name; } };
const o = { name: "Ana", greet: base.greet };
const fn = o.greet;
console.log(o.greet());
try { console.log(fn()); } catch (e) { console.log(e.constructor.name); }
```
<details><summary>Answer</summary>

`hi Ana` then (in a module or strict mode) `TypeError`, because `fn()` is called with `this === undefined`. In sloppy mode, `this` would be `globalThis` and the result would be `hi undefined`.
</details>

**7.** What does this print?
```js
class A {
  constructor() { this.init(); }
  init() { console.log("A"); }
}
class B extends A {
  x = 5;
  init() { console.log("B", this.x); }
}
new B();
```
<details><summary>Answer</summary>

`B undefined`. Subclass fields are initialised only after `super()` returns, but the base constructor already called the overridden `init()`.
</details>

**8.** How do you prevent `new Shape()` but allow `new Circle()` where `Circle extends Shape`?
<details><summary>Answer</summary>

Check `new.target` in the base constructor:
```js
constructor() { if (new.target === Shape) throw new TypeError("abstract"); }
```
</details>

**9.** What will `{ ...instance }` lose compared with `instance`?
<details><summary>Answer</summary>

The prototype (so methods and `instanceof` stop working), accessors (they become plain values if own, or are skipped if on the prototype), non-enumerable properties, and private `#fields`.
</details>

**10.** Write a mixin `Countable` that adds a static-like counter of instances to any base class.
<details><summary>Answer</summary>

```js
const Countable = (Base) => class extends Base {
  static count = 0;
  constructor(...args) {
    super(...args);
    new.target.count++;
  }
};

class Item {}
class Product extends Countable(Item) {}
new Product(); new Product();
console.log(Product.count);   // 2
```
Note: `new.target.count++` reads the inherited static and creates an own static on the subclass at the first increment, so each subclass counts separately.
</details>
