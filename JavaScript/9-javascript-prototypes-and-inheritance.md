# JavaScript Prototypes & Inheritance
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [What Is a Prototype?](#1-what-is-a-prototype)
2. [The Prototype Chain](#2-the-prototype-chain)
3. [`__proto__` vs `prototype`](#3-__proto__-vs-prototype)
4. [Object.create and Null-Prototype Objects](#4-objectcreate-and-null-prototype-objects)
5. [Constructor Functions](#5-constructor-functions)
6. [What `new` Does Internally](#6-what-new-does-internally)
7. [instanceof, isPrototypeOf and hasOwn](#7-instanceof-isprototypeof-and-hasown)
8. [Classes vs Prototypes (Desugaring)](#8-classes-vs-prototypes-desugaring)
9. [Method Shadowing and Property Assignment](#9-method-shadowing-and-property-assignment)
10. [Classical Inheritance with Prototypes](#10-classical-inheritance-with-prototypes)
11. [Object.setPrototypeOf and Performance](#11-objectsetprototypeof-and-performance)
12. [Composition vs Inheritance](#12-composition-vs-inheritance)
13. [Extending Built-in Prototypes: Dangers](#13-extending-built-in-prototypes-dangers)
14. [`this` Pitfalls with Prototypes](#14-this-pitfalls-with-prototypes)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. What Is a Prototype?

Every JavaScript object has a hidden link to another object called its **prototype**. When you read a property that the object does not have, JavaScript looks it up on the prototype instead. This is how objects **share behaviour**.

```js
const animal = {
  eats: true,
  walk() { return "walking"; },
};

const rabbit = Object.create(animal);   // rabbit's prototype is animal
rabbit.jumps = true;

console.log(rabbit.jumps);    // true      (own property)
console.log(rabbit.eats);     // true      (found on prototype)
console.log(rabbit.walk());   // walking   (method from prototype)
```

Even plain objects have a prototype: `Object.prototype`, which provides `toString`, `hasOwnProperty`, etc.

```js
const o = { a: 1 };
console.log(o.toString());   // [object Object]  (from Object.prototype)
```

- The internal link is called `[[Prototype]]`. You cannot access it by that name; use `Object.getPrototypeOf(obj)` and `Object.setPrototypeOf(obj, proto)`.
- Reading goes **up the chain**; writing (normally) goes to the **object itself**.
- Arrays, functions, dates, etc. all have their own prototypes: `Array.prototype`, `Function.prototype`, `Date.prototype`.

```js
const arr = [1, 2];
console.log(Object.getPrototypeOf(arr) === Array.prototype);   // true
console.log(Object.getPrototypeOf(Array.prototype) === Object.prototype);   // true
console.log(Object.getPrototypeOf(Object.prototype));   // null
```

- Prototype-based inheritance is **delegation**: the object does not copy methods, it **forwards lookups** to another live object. Changing the prototype later affects all objects linked to it.
- Primitives (strings, numbers) are temporarily wrapped in objects to access their prototype methods: `"abc".toUpperCase()` uses `String.prototype`.

```js
const proto = { greet() { return "hello"; } };
const obj = Object.create(proto);
console.log(obj.greet());   // hello

proto.greet = () => "changed";
console.log(obj.greet());   // changed   (live link)

String.prototype.shout = function () { return this.toUpperCase() + "!"; };
console.log("hey".shout());   // HEY!   (shown only for demonstration; see section 13)
delete String.prototype.shout;
```

---

## 2. The Prototype Chain

If a property is not on the object, JavaScript checks its prototype, then the prototype's prototype, and so on until it reaches `null`. That sequence is the **prototype chain**.

```js
const grandparent = { a: 1 };
const parent = Object.create(grandparent);
parent.b = 2;
const child = Object.create(parent);
child.c = 3;

console.log(child.c);   // 3  (own)
console.log(child.b);   // 2  (parent)
console.log(child.a);   // 1  (grandparent)
console.log(child.z);   // undefined (end of chain)
```

Chain: `child -> parent -> grandparent -> Object.prototype -> null`

Inspect the chain with a loop:

```js
function chain(obj) {
  const names = [];
  for (let o = obj; o !== null; o = Object.getPrototypeOf(o)) {
    names.push(o.constructor?.name ?? "(null-proto)");
  }
  return names.join(" -> ");
}

console.log(chain([]));          // Array -> Object
console.log(chain(function () {}));  // Function -> Object
console.log(chain(new Date()));  // Date -> Object
console.log(chain(Object.create(null)));  // (null-proto)
```

> `Object.create(null)` has no `constructor` property, so the `??` fallback label is used.

Lookup cost grows with chain length; engines use inline caches so typical lookups stay fast.

- Property **lookup** walks the chain; `in` operator walks it too; `Object.keys`, `hasOwn`, `JSON.stringify` do **not**.
- Cycles are forbidden: setting a prototype that would create a loop throws `TypeError`.
- The chain is checked at **read time**: adding a property to a prototype later makes it visible to all descendants immediately.

```js
const a = {};
const b = Object.create(a);
try { Object.setPrototypeOf(a, b); } catch (e) { console.log(e.message); }
// Cyclic __proto__ value

console.log("toString" in b);           // true
console.log(Object.hasOwn(b, "toString"));   // false
```

---

## 3. `__proto__` vs `prototype`

These two names confuse almost everyone.

| Name           | Where it lives             | What it is                                                    |
|----------------|----------------------------|---------------------------------------------------------------|
| `__proto__`    | **Every object**           | An accessor for the object's actual prototype link `[[Prototype]]` |
| `prototype`    | **Functions (constructors) only** | The object that will become the `[[Prototype]]` of instances created with `new` |

```js
function Person(name) { this.name = name; }
Person.prototype.hello = function () { return "Hi " + this.name; };

const p = new Person("Asha");

console.log(p.__proto__ === Person.prototype);   // true
console.log(Person.prototype.constructor === Person);   // true
console.log(p.prototype);   // undefined  (instances have no .prototype)
```

Mental model: **`__proto__` is "who is my parent?"; `prototype` is "what parent will my children get?"**

- `__proto__` is a legacy getter/setter defined on `Object.prototype`. It is standardised but discouraged. Prefer `Object.getPrototypeOf` / `Object.setPrototypeOf`.
- Objects with a null prototype do not have `__proto__`.
- Arrow functions and methods defined with shorthand have **no** `prototype` property and cannot be used with `new`.

```js
const arrow = () => {};
console.log(arrow.prototype);       // undefined
const o = { m() {} };
console.log(o.m.prototype);         // undefined

console.log(Object.getPrototypeOf(p) === Person.prototype);   // true

const bare = Object.create(null);
bare.__proto__ = 5;                 // just an ordinary property on a null-proto object
console.log(Object.keys(bare));     // [ '__proto__' ]
```

The full picture for a constructor function:

```js
function Foo() {}
const f = new Foo();

console.log(f.__proto__ === Foo.prototype);                    // true
console.log(Foo.prototype.__proto__ === Object.prototype);     // true
console.log(Foo.__proto__ === Function.prototype);             // true  (Foo is a function)
console.log(Function.prototype.__proto__ === Object.prototype);// true
console.log(Object.__proto__ === Function.prototype);          // true  (Object is a function too)
```

```
f --__proto__--> Foo.prototype --__proto__--> Object.prototype --__proto__--> null
Foo --__proto__--> Function.prototype --__proto__--> Object.prototype
```

- `__proto__` in an **object literal** (`{ __proto__: x }`) sets the prototype; `["__proto__"]: x` (computed) creates an ordinary own property. This is a deliberate quirk, and JSON parsing of `{"__proto__": ...}` creates an own property (not the prototype).
- **Prototype pollution** attacks abuse unsafe merges that write to `obj["__proto__"]` / `constructor.prototype`. Defend by validating keys, using `Object.create(null)`, `Map`, or `Object.hasOwn` checks, and freezing `Object.prototype` in sensitive environments.

```js
const evil = JSON.parse('{"__proto__": {"admin": true}}');
console.log(evil.admin);                       // undefined   (own prop, not prototype)
console.log(Object.keys(evil));                // [ '__proto__' ]

function unsafeMerge(target, src) {
  for (const k in src) {
    if (typeof src[k] === "object" && src[k] !== null) {
      target[k] ??= {};
      unsafeMerge(target[k], src[k]);   // when k === "__proto__", target[k] is Object.prototype!
    } else {
      target[k] = src[k];
    }
  }
  return target;
}
unsafeMerge({}, evil);
console.log({}.admin);     // true   -> every object is polluted!
delete Object.prototype.admin;   // cleanup
```

---

## 4. Object.create and Null-Prototype Objects

`Object.create(proto)` makes a new object whose prototype is `proto`.

```js
const vehicle = {
  wheels: 4,
  describe() { return `${this.name} has ${this.wheels} wheels`; },
};

const bike = Object.create(vehicle);
bike.name = "Bike";
bike.wheels = 2;

console.log(bike.describe());   // Bike has 2 wheels
console.log(Object.getPrototypeOf(bike) === vehicle);   // true
```

Second argument takes **property descriptors** (same shape as `defineProperties`):

```js
const point = Object.create(
  { toString() { return `(${this.x}, ${this.y})`; } },
  {
    x: { value: 1, enumerable: true },
    y: { value: 2, enumerable: true, writable: true },
  }
);
console.log(String(point));   // (1, 2)
console.log(point);           // { x: 1, y: 2 }
```

A **null-prototype** object is a clean dictionary: no inherited keys such as `toString` or `__proto__`.

```js
const dict = Object.create(null);
dict.apple = 1;

console.log("toString" in dict);   // false
console.log("toString" in {});     // true
console.log(Object.keys(dict));    // [ 'apple' ]
// String(dict);  -> TypeError: Cannot convert object to primitive value
```

- `Object.create` is the **cleanest way to implement prototypal inheritance** and underlies the old inheritance pattern (section 10).
- Polyfill idea (shows what it does):

```js
function myCreate(proto) {
  function F() {}
  F.prototype = proto;
  return new F();
}
const x = myCreate({ hi: "there" });
console.log(x.hi);   // there
```

- Use `Object.create(null)` or `Map` for **user-controlled keys** (counting words, caches) to avoid collisions with `constructor`, `__proto__`, etc.
- `Object.fromEntries(entries)` produces a normal object; to get null-prototype use `Object.assign(Object.create(null), Object.fromEntries(e))`.
- Using `Object.create(proto)` as a **cheap clone with overrides**: modifications to the new object do not touch the original (shadowing), but changes to the original are seen through the link.

```js
const base = { theme: "light", size: 10 };
const override = Object.create(base);
override.theme = "dark";
console.log(override.theme, override.size);   // dark 10
base.size = 20;
console.log(override.size);                   // 20
```

---

## 5. Constructor Functions

Before `class` existed, a **constructor function** (capitalised by convention) was used together with `new`.

```js
function Car(brand, year) {
  this.brand = brand;
  this.year = year;
}

Car.prototype.age = function (now) {
  return now - this.year;
};

const c1 = new Car("Toyota", 2015);
const c2 = new Car("Honda", 2020);

console.log(c1.age(2025));   // 10
console.log(c1.age === c2.age);   // true  (shared function on prototype)
```

- Put **data** (instance state) in the constructor with `this.x = ...`.
- Put **methods** on `Constructor.prototype`: one copy shared by every instance (saves memory).
- Methods defined inside the constructor are **per-instance copies**.

```js
function A() { this.method = function () {}; }
A.prototype.shared = function () {};

const a1 = new A(), a2 = new A();
console.log(a1.method === a2.method);   // false  (two function objects)
console.log(a1.shared === a2.shared);   // true
```

- Forgetting `new` in sloppy mode makes `this` the global object, polluting globals; in strict mode `this` is `undefined` and throws.

```js
function Safe(name) {
  if (!new.target) return new Safe(name);   // guard
  this.name = name;
}
console.log(Safe("x").name);   // x
```

- Every function with a `prototype` has `prototype.constructor` pointing back at it. If you **replace** `prototype` with a new object, you lose that link; restore it as non-enumerable.

```js
function Shape() {}
Shape.prototype = {
  area() { return 0; },
};
console.log(new Shape().constructor === Shape);    // false (it's Object)

Object.defineProperty(Shape.prototype, "constructor", {
  value: Shape, enumerable: false, writable: true, configurable: true,
});
console.log(new Shape().constructor === Shape);    // true
```

- Closures give **true privacy** (pre `#`), at the cost of per-instance functions:

```js
function Counter() {
  let count = 0;                    // private via closure
  this.inc = () => ++count;
}
const c = new Counter();
c.inc(); console.log(c.inc());      // 2
```

- Factory functions (no `new`, no `this`) are a popular alternative:

```js
const makeUser = (name) => ({ name, hello() { return "hi " + name; } });
console.log(makeUser("Z").hello());   // hi Z
```

---

## 6. What `new` Does Internally

When you write `new Foo(args)`, JavaScript does four things:

1. Creates a new empty object.
2. Links its prototype to `Foo.prototype`.
3. Runs `Foo` with `this` set to the new object.
4. Returns the new object (unless the constructor returns a different **object**).

```js
function Foo(x) { this.x = x; }
const f = new Foo(5);
console.log(f);   // Foo { x: 5 }
```

A hand-written version of `new`:

```js
function myNew(Constructor, ...args) {
  const obj = Object.create(Constructor.prototype);   // steps 1 & 2
  const result = Constructor.apply(obj, args);        // step 3
  return (typeof result === "object" && result !== null) || typeof result === "function"
    ? result
    : obj;                                            // step 4
}

function Person(name) { this.name = name; }
Person.prototype.hi = function () { return "hi " + this.name; };

const p = myNew(Person, "Lee");
console.log(p.hi());                 // hi Lee
console.log(p instanceof Person);    // true
```

Return value rules:

```js
function ReturnsObject() { this.a = 1; return { b: 2 }; }
function ReturnsPrimitive() { this.a = 1; return 42; }

console.log(new ReturnsObject());     // { b: 2 }
console.log(new ReturnsPrimitive());  // ReturnsPrimitive { a: 1 }
```

- Modern spec: `new F()` calls `F.[[Construct]]`, which sets `new.target = F` and creates `this` via `OrdinaryCreateFromConstructor` using `new.target.prototype` (not `F.prototype` directly: important for subclassing).
- `Reflect.construct(Target, args, NewTarget)` lets you create an instance with a **different** `new.target`, and hence a different prototype.
- In **derived classes**, `this` is not created by the derived constructor; the **base** constructor allocates it. That is why `super()` must run first.

```js
class A { constructor() { this.who = new.target.name; } }
class B extends A {}

console.log(new B().who);                              // B
console.log(Reflect.construct(A, [], B) instanceof B); // true  (A ran, but prototype is B.prototype)
console.log(Reflect.construct(A, [], B).who);          // B
```

- Built-ins like `Array`, `Error`, `Promise` rely on this mechanism so that subclassing returns **exotic objects** with the correct prototype.

---

## 7. instanceof, isPrototypeOf and hasOwn

`instanceof` checks whether a constructor's `prototype` appears anywhere in an object's chain.

```js
class Animal {}
class Dog extends Animal {}
const d = new Dog();

console.log(d instanceof Dog);      // true
console.log(d instanceof Animal);   // true
console.log(d instanceof Object);   // true
console.log([] instanceof Array);   // true
console.log("hi" instanceof String);   // false (primitive, not an object)
```

Related tools:

| Tool                                  | Checks                                                  |
|---------------------------------------|---------------------------------------------------------|
| `obj instanceof C`                    | Is `C.prototype` on `obj`'s chain?                      |
| `P.isPrototypeOf(obj)`                | Is object `P` on `obj`'s chain? (no constructor needed) |
| `prop in obj`                         | Property exists anywhere in the chain?                  |
| `Object.hasOwn(obj, prop)`            | Property exists **directly** on obj?                    |
| `Object.getPrototypeOf(obj) === P`    | Is `P` the **direct** prototype?                        |

```js
const proto = { x: 1 };
const o = Object.create(proto);
o.y = 2;

console.log(proto.isPrototypeOf(o));    // true
console.log("x" in o);                  // true
console.log(Object.hasOwn(o, "x"));     // false
console.log(Object.hasOwn(o, "y"));     // true
console.log(o instanceof Object);       // true
```

- `instanceof` is **fooled by**: changing `C.prototype` after creating objects, objects from other realms (iframes), and null-prototype objects.
- Cross-realm arrays: use `Array.isArray`, not `instanceof Array`.
- Customise with `static [Symbol.hasInstance]`.
- Duck typing (`typeof x.then === "function"`) is often more flexible.

```js
function F() {}
const before = new F();
F.prototype = {};                    // replace prototype
console.log(before instanceof F);    // false   (chain no longer contains new F.prototype)
console.log(new F() instanceof F);   // true

class Even {
  static [Symbol.hasInstance](n) { return Number.isInteger(n) && n % 2 === 0; }
}
console.log(4 instanceof Even, 5 instanceof Even);   // true false

console.log(Object.create(null) instanceof Object);   // false
```

---

## 8. Classes vs Prototypes (Desugaring)

`class` is **syntax sugar** over prototypes (with a few extra rules). These two are nearly the same:

```js
// Class syntax
class Person {
  constructor(name) { this.name = name; }
  greet() { return `Hi, ${this.name}`; }
  static species() { return "human"; }
}

// Prototype syntax
function PersonOld(name) { this.name = name; }
PersonOld.prototype.greet = function () { return `Hi, ${this.name}`; };
PersonOld.species = function () { return "human"; };

console.log(new Person("A").greet());      // Hi, A
console.log(new PersonOld("B").greet());   // Hi, B
```

### What class adds over functions

| Feature                        | Constructor function | `class`                      |
|--------------------------------|----------------------|------------------------------|
| Callable without `new`         | Yes (usually a bug)  | **No**: throws `TypeError`   |
| Hoisting                       | Function hoisted     | TDZ (like `let`)             |
| Strict mode                    | Only if requested    | Always                       |
| Methods enumerable             | **Yes**              | **No**                       |
| `extends` + `super`            | Manual               | Built-in                     |
| Private `#fields`              | No                   | Yes                          |
| Can subclass built-ins properly| Awkward              | Yes                          |

```js
class K { m() {} }
function F() {}
F.prototype.m = function () {};

console.log(Object.keys(K.prototype));   // []
console.log(Object.keys(F.prototype));   // [ 'm' ]
try { K(); } catch (e) { console.log(e.message); }
// Class constructor K cannot be invoked without 'new'
```

### Desugaring inheritance

```js
class Animal {
  constructor(name) { this.name = name; }
  speak() { return `${this.name} makes a sound`; }
}
class Dog extends Animal {
  constructor(name) { super(name); this.tricks = []; }
  speak() { return super.speak() + " (woof)"; }
}
```

is roughly:

```js
function Animal2(name) { this.name = name; }
Animal2.prototype.speak = function () { return this.name + " makes a sound"; };

function Dog2(name) {
  Animal2.call(this, name);          // super(name)  (approximation; classes use [[Construct]])
  this.tricks = [];
}
Object.setPrototypeOf(Dog2.prototype, Animal2.prototype);   // instance methods inherit
Object.setPrototypeOf(Dog2, Animal2);                       // static members inherit
Dog2.prototype.speak = function () {
  return Animal2.prototype.speak.call(this) + " (woof)";    // super.speak()
};

console.log(new Dog2("Rex").speak());   // Rex makes a sound (woof)
console.log(new Dog("Rex").speak());    // Rex makes a sound (woof)
```

Two chains are linked in a class hierarchy:

```
instance      --> Dog.prototype --> Animal.prototype --> Object.prototype
Dog (static)  --> Animal        --> Function.prototype
```

- `super.method()` is resolved using the method's **`[[HomeObject]]`**, not dynamically by `this`, which is why it cannot be faked perfectly by `.call` desugaring.
- Check with: `Object.getPrototypeOf(Dog) === Animal` -> `true`.

---

## 9. Method Shadowing and Property Assignment

If an object has its **own** property with the same name as one on the prototype, the own property **shadows** (hides) the inherited one.

```js
const proto = { greet() { return "proto hello"; } };
const obj = Object.create(proto);

console.log(obj.greet());   // proto hello

obj.greet = () => "own hello";
console.log(obj.greet());   // own hello
console.log(proto.greet()); // proto hello (untouched)

delete obj.greet;
console.log(obj.greet());   // proto hello (shadow removed)
```

### Assignment rules

`obj.x = v` does **not** always create an own property. Behaviour depends on what exists on the chain:

| `x` found on the chain as...         | Assignment `obj.x = v` does...                      |
|--------------------------------------|-----------------------------------------------------|
| Nothing                              | Creates own property                                |
| Writable data property (proto)       | Creates own property (shadows)                      |
| **Read-only** data property (proto)  | Fails (silent, or `TypeError` in strict mode)       |
| Setter (proto)                       | **Calls the setter** (no own property created)      |

```js
"use strict";   // (modules and classes are strict automatically)
const proto = {};
Object.defineProperty(proto, "locked", { value: 1, writable: false });
const child = Object.create(proto);

try { child.locked = 2; } catch (e) { console.log(e.constructor.name); }   // TypeError
console.log(child.locked);   // 1

const withSetter = {
  _v: 0,
  set v(x) { this._v = x; },
  get v() { return this._v; },
};
const kid = Object.create(withSetter);
kid.v = 10;                                    // setter runs with this === kid
console.log(Object.hasOwn(kid, "v"));          // false
console.log(Object.hasOwn(kid, "_v"));         // true
console.log(withSetter._v);                    // 0
```

### Shared mutable state gotcha

Mutating (not reassigning) a reference-type property on a prototype affects **everyone**:

```js
function Team() {}
Team.prototype.members = [];        // shared array!

const a = new Team();
const b = new Team();
a.members.push("Ann");
console.log(b.members);             // [ 'Ann' ]   <- surprise

a.members = ["own"];                // reassigning creates an own property (shadow)
console.log(b.members);             // [ 'Ann' ]
console.log(a.members);             // [ 'own' ]
```

Fix: initialise reference-type state per instance, in the constructor.

```js
function Team2() { this.members = []; }
```

Similarly, **calling a shadowed method on the parent explicitly**:

```js
const parent = { name() { return "parent"; } };
const kid2 = Object.create(parent);
kid2.name = function () { return "kid > " + parent.name.call(this); };
console.log(kid2.name());   // kid > parent
```

`Object.getPrototypeOf(this).name.call(this)` breaks in multi-level hierarchies (infinite recursion); that is why `super` exists.

---

## 10. Classical Inheritance with Prototypes

To make `Dog` inherit from `Animal` using functions, link `Dog.prototype` to `Animal.prototype`, and run the parent constructor on `this`.

```js
function Animal(name) { this.name = name; }
Animal.prototype.speak = function () { return this.name + " makes a sound"; };

function Dog(name) {
  Animal.call(this, name);               // 1) inherit instance properties
}
Dog.prototype = Object.create(Animal.prototype);   // 2) inherit methods
Dog.prototype.constructor = Dog;                   // 3) fix constructor

Dog.prototype.bark = function () { return this.name + " barks"; };

const d = new Dog("Rex");
console.log(d.speak());           // Rex makes a sound
console.log(d.bark());            // Rex barks
console.log(d instanceof Animal); // true
```

Common mistakes:

```js
// WRONG 1: shares the very same object, so Dog methods leak into Animal
// Dog.prototype = Animal.prototype;

// WRONG 2: runs Animal's constructor at definition time with no args
// Dog.prototype = new Animal();

// RIGHT: Object.create (or Object.setPrototypeOf(Dog.prototype, Animal.prototype))
```

Overriding and calling the parent:

```js
Dog.prototype.speak = function () {
  return Animal.prototype.speak.call(this) + " - woof";
};
console.log(new Dog("Max").speak());   // Max makes a sound - woof
```

Inherit statics too:

```js
Object.setPrototypeOf(Dog, Animal);   // Dog.__proto__ = Animal
Animal.create = function (n) { return new this(n); };
console.log(Dog.create("Z") instanceof Dog);   // true
```

### Delegation-only style (OLOO)

You can skip constructors altogether and link objects directly ("Objects Linking to Other Objects").

```js
const Animal = {
  init(name) { this.name = name; return this; },
  speak() { return this.name + " makes a sound"; },
};

const Dog = Object.create(Animal);
Dog.bark = function () { return this.name + " barks"; };

const rex = Object.create(Dog).init("Rex");
console.log(rex.speak(), "|", rex.bark());   // Rex makes a sound | Rex barks
```

- This removes `new`, `constructor`, and `.prototype` confusion; but `class` is more idiomatic and better tooled.
- Multi-level `super` calls work in `class` but are error-prone with manual `.call` chains.
- You can inspect hierarchy at runtime:

```js
class A {} class B extends A {} class C extends B {}
const lineage = [];
for (let k = C; k !== Function.prototype; k = Object.getPrototypeOf(k)) lineage.push(k.name);
console.log(lineage);   // [ 'C', 'B', 'A' ]
```

---

## 11. Object.setPrototypeOf and Performance

`Object.setPrototypeOf(obj, newProto)` changes an **existing** object's prototype.

```js
const a = { hello() { return "a"; } };
const b = { hello() { return "b"; } };
const o = {};

Object.setPrototypeOf(o, a);
console.log(o.hello());   // a
Object.setPrototypeOf(o, b);
console.log(o.hello());   // b
```

- Changing the prototype of an object that already exists is **slow and discouraged** (MDN warns about this). Engines optimise objects assuming a stable "shape" and fixed prototype; mutating it **deoptimises** code that touched the object.
- Prefer setting the prototype **at creation time**: `Object.create(proto)`, class `extends`, or `{ __proto__: proto }` in a literal.

```js
const proto0 = {};

// Good: prototype is fixed at creation
const fast = Object.create(proto0);
// Avoid in hot code: changing it later
// Object.setPrototypeOf(existing, otherProto);
```

- Hidden classes / shapes (V8 "maps") store property layout and the prototype pointer. Swapping the prototype invalidates inline caches for every site that saw that object, and also invalidates "prototype validity cells".
- Mutating a **prototype object itself** (adding methods after many instances exist) is also a deopt risk in hot paths; set up prototypes fully at load time.
- Acceptable uses: one-time setup in libraries, polyfills, test doubles, or when building the chain once at module load, not per object in a loop.
- Do not do this:

```js
// anti-pattern: re-parenting thousands of objects in a loop
for (const item of items) Object.setPrototypeOf(item, Template);
// Better: construct with the right prototype
const made = items.map((i) => Object.assign(Object.create(Template), i));
```

- `delete obj.prop` is another shape-changing operation; prefer setting to `undefined`/`null` in hot code or use `Map`.

---

## 12. Composition vs Inheritance

- **Inheritance** = "is-a" (`Dog` **is an** `Animal`).
- **Composition** = "has-a" / "can-do" (`Car` **has an** `Engine`; `Duck` **can** fly).

Deep inheritance trees become rigid. The classic example: what if you need a `RobotDog` that moves like a `Dog` but does not eat?

```js
// Composition: build behaviours from small functions
const canWalk = (state) => ({ walk: () => `${state.name} walks` });
const canBark = (state) => ({ bark: () => `${state.name} barks` });
const canEat  = (state) => ({ eat: () => `${state.name} eats` });

const makeDog = (name) => {
  const state = { name };
  return { ...canWalk(state), ...canBark(state), ...canEat(state) };
};
const makeRobotDog = (name) => {
  const state = { name };
  return { ...canWalk(state), ...canBark(state) };   // no eating
};

console.log(makeDog("Rex").eat());          // Rex eats
console.log(makeRobotDog("R2").walk());     // R2 walks
console.log("eat" in makeRobotDog("R2"));   // false
```

Class-based composition (**dependency injection**):

```js
class Logger {
  log(msg) { console.log(`[LOG] ${msg}`); }
}
class Mailer {
  send(to) { return `sent to ${to}`; }
}

class SignupService {
  #logger; #mailer;
  constructor({ logger, mailer }) { this.#logger = logger; this.#mailer = mailer; }
  signup(email) {
    this.#logger.log(`signup ${email}`);
    return this.#mailer.send(email);
  }
}

const svc = new SignupService({ logger: new Logger(), mailer: new Mailer() });
console.log(svc.signup("a@b.com"));
// [LOG] signup a@b.com
// sent to a@b.com
```

Benefits: swap parts for tests (fake mailer), no fragile base class, no forced hierarchy.

| Question                                              | Prefer           |
|-------------------------------------------------------|------------------|
| True subtype that must be substitutable (Liskov)      | Inheritance      |
| Sharing some behaviour among unrelated things         | Composition/mixins |
| Need to change behaviour at runtime                   | Composition      |
| Framework requires subclassing (e.g. `Error`, custom elements) | Inheritance |
| Many orthogonal capabilities                          | Composition      |

- **Fragile base class**: changing a parent can silently break children.
- **Gorilla/banana problem**: you wanted the banana, got the gorilla holding the banana and the whole jungle (inheriting more than needed).
- Delegation to a stored collaborator is the manual form of the prototype mechanism: forwarding calls.
- Guideline: "Favor object composition over class inheritance" (Gang of Four). Use `extends` for shallow, stable "is-a" relationships.

```js
// Delegation: explicit forwarding keeps a clear seam
class Stack {
  #items = [];
  push(x) { this.#items.push(x); return this; }
  pop() { return this.#items.pop(); }
  get size() { return this.#items.length; }
}
// vs. `class Stack extends Array`, which exposes shift(), splice()... breaking stack semantics.
const s = new Stack().push(1).push(2);
console.log(s.pop(), s.size);   // 2 1
```

---

## 13. Extending Built-in Prototypes: Dangers

You *can* add methods to built-in prototypes (monkey patching):

```js
Array.prototype.last = function () { return this[this.length - 1]; };
console.log([1, 2, 3].last());   // 3
delete Array.prototype.last;     // clean up
```

**It is strongly discouraged** in application and library code.

### Why it is dangerous

1. **Name collisions with future standards.** The famous example: libraries that added `Array.prototype.flatten` / `contains` broke the web when the standard picked different semantics. This is why the standard method became `flat` and `includes` ("SmooshGate").
2. **Enumerability leaks.** A method added by assignment is enumerable and shows up in `for...in`:

```js
Array.prototype.bad = function () {};
for (const i in [10, 20]) console.log(i);
// 0
// 1
// bad
delete Array.prototype.bad;
```

3. **Conflicts between libraries.** Two libraries defining the same name overwrite each other.
4. **Hard to debug**: behaviour changes globally; tests run in shared state.
5. **Performance**: modifying built-in prototypes can invalidate engine optimisations.

- If you must polyfill, do it **only when absent** and define it **non-enumerable**:

```js
if (!Array.prototype.at) {
  Object.defineProperty(Array.prototype, "at", {
    value: function (i) {
      const n = Math.trunc(i) || 0;
      return this[n < 0 ? this.length + n : n];
    },
    writable: true,
    configurable: true,
    enumerable: false,
  });
}
console.log([1, 2, 3].at(-1));   // 3
```

- Safer alternatives: helper functions (`last(arr)`), wrapper/subclass (`class MyArray extends Array`), or `Symbol`-keyed methods that cannot collide: `Array.prototype[Symbol("last")]`.
- `Object.prototype` pollution is the worst case: every object (including `{}` used as a dictionary) inherits the property, so `"x" in {}` changes and `for...in` yields it.
- Security hardening: `Object.freeze(Object.prototype)` (can break libraries that patch), Node's `--disable-proto=delete`, or `node --frozen-intrinsics`.
- Subclassing built-ins is safe by contrast: `class MyArr extends Array` leaves `Array.prototype` untouched.

---

## 14. `this` Pitfalls with Prototypes

`this` is decided by **how a function is called**, not where it lives. A method found on the prototype uses the object **before the dot** as `this`.

```js
const proto = {
  who() { return this.name; },
};
const a = Object.create(proto); a.name = "A";
const b = Object.create(proto); b.name = "B";

console.log(a.who());   // A   (this === a)
console.log(b.who());   // B
```

Losing `this` when passing methods around:

```js
class Button {
  label = "OK";
  click() { return this?.label; }
}
const btn = new Button();

const detached = btn.click;
console.log(detached());          // undefined   (this is undefined)

console.log(btn.click());         // OK
console.log([1].map(btn.click));  // [ undefined ]  (callback loses this)
```

Fixes:

```js
const bound = btn.click.bind(btn);
console.log(bound());                  // OK

class Button2 {
  label = "OK";
  click = () => this.label;            // arrow class field: per-instance, bound
}
const { click } = new Button2();
console.log(click());                  // OK
```

Trade-off: arrow fields create a new function per instance (not shared on the prototype), and cannot be overridden via `super.click()`.

- Arrow functions capture `this` lexically; they must **not** be used as prototype methods:

```js
function Timer() { this.secs = 0; }
Timer.prototype.tickBad = () => { this.secs++; };   // `this` is outer scope (module/global), not the instance
Timer.prototype.tickGood = function () { this.secs++; };

const t = new Timer();
t.tickGood(); t.tickGood();
console.log(t.secs);   // 2
```

- Callbacks inside methods: use arrows to preserve `this`.

```js
class Poller {
  count = 0;
  start() {
    [1, 2, 3].forEach(() => { this.count++; });   // arrow keeps this
    return this.count;
  }
}
console.log(new Poller().start());   // 3
```

- `super` property lookups and `this` are independent: `super.method()` finds the method on the parent prototype, but runs it with the **current** `this`.
- `call`, `apply`, `bind` explicitly set `this`; `bind` is permanent (a second `bind` cannot override it).
- In derived-class constructors accessing `this` before `super()` throws `ReferenceError`.
- `new` binding beats `bind` binding: `new (F.bind(obj))()` still creates a new object.

```js
function F() { this.v = 1; }
const BoundF = F.bind({ v: 99 });
console.log(new BoundF().v);   // 1  (new wins; bound this is ignored)
```

---

## Quick Cheat Sheet

```js
// Inspect / set prototype
Object.getPrototypeOf(obj);
Object.setPrototypeOf(obj, proto);       // avoid in hot code
Object.create(proto, descriptors?);
Object.create(null);                      // clean dictionary

// Checks
obj instanceof Ctor;                      // Ctor.prototype in chain?
proto.isPrototypeOf(obj);
"k" in obj;                               // own OR inherited
Object.hasOwn(obj, "k");                  // own only

// Constructor function pattern
function Parent(x) { this.x = x; }
Parent.prototype.m = function () {};
function Child(x, y) { Parent.call(this, x); this.y = y; }
Child.prototype = Object.create(Parent.prototype);
Child.prototype.constructor = Child;
Object.setPrototypeOf(Child, Parent);     // statics (optional)
```

| Concept                    | Remember                                                        |
|----------------------------|-----------------------------------------------------------------|
| `obj.__proto__`            | Actual prototype of `obj` (legacy accessor)                     |
| `Fn.prototype`             | Prototype given to objects made with `new Fn()`                 |
| `f.__proto__ === F.prototype` | True for `f = new F()`                                       |
| Read lookup                | Walks the chain up to `null`                                    |
| Write                      | Own property (except read-only proto prop or setter)            |
| `class`                    | Sugar over prototypes; methods non-enumerable; strict mode      |
| `new` steps                | create -> link prototype -> run with `this` -> return           |
| Prefer                     | `Object.create`, `class`, composition                           |
| Avoid                      | Extending built-ins, `setPrototypeOf` in loops, arrow prototype methods, reference types on prototype |

Gotchas:
- `Dog.prototype = Animal.prototype` and `new Animal()` as prototype are both wrong.
- Replacing `Fn.prototype` removes `constructor`; restore it.
- Shared arrays/objects on a prototype are shared by all instances.
- `for...in` includes inherited enumerable keys; filter with `Object.hasOwn`.
- Detached methods lose `this`.

---

## Practice Questions

**1.** What is the difference between `__proto__` and `prototype`?
<details><summary>Answer</summary>

`__proto__` (accessor for `[[Prototype]]`) exists on every object and points to its parent object. `prototype` exists on constructor functions/classes and is the object that becomes `__proto__` of instances created with `new`. For `f = new F()`: `f.__proto__ === F.prototype`.
</details>

**2.** What does this print?
```js
function A() {}
A.prototype.x = 1;
const a = new A();
a.x = 2;
console.log(a.x, A.prototype.x, Object.hasOwn(a, "x"));
```
<details><summary>Answer</summary>

`2 1 true`. The assignment creates an own property on `a` that shadows the prototype's `x`.
</details>

**3.** What is logged?
```js
function Team() {}
Team.prototype.members = [];
const t1 = new Team(), t2 = new Team();
t1.members.push("A");
console.log(t2.members);
```
<details><summary>Answer</summary>

`[ 'A' ]`. The array lives on the shared prototype and `push` mutates it; no own property is created. Fix by creating the array in the constructor.
</details>

**4.** List the four steps performed by `new Foo()`.
<details><summary>Answer</summary>

(1) Create an empty object, (2) set its `[[Prototype]]` to `Foo.prototype`, (3) call `Foo` with `this` bound to that object, (4) return the object, unless `Foo` returned another object, which then replaces it.
</details>

**5.** Output?
```js
function F() { this.a = 1; return 5; }
function G() { this.a = 1; return { b: 2 }; }
console.log(new F(), new G());
```
<details><summary>Answer</summary>

`F { a: 1 } { b: 2 }`. Returning a primitive is ignored; returning an object replaces the result.
</details>

**6.** Why is `Dog.prototype = Animal.prototype` wrong for inheritance?
<details><summary>Answer</summary>

Both constructors would share **the same prototype object**, so adding `Dog.prototype.bark` also adds `bark` to every `Animal`. Use `Dog.prototype = Object.create(Animal.prototype)` (and restore `constructor`).
</details>

**7.** What does this print and why?
```js
const parent = { set v(x) { this._v = x; } };
const child = Object.create(parent);
child.v = 5;
console.log(Object.hasOwn(child, "v"), Object.hasOwn(child, "_v"), parent._v);
```
<details><summary>Answer</summary>

`false true undefined`. Assigning to `v` finds the inherited **setter** and calls it with `this === child`, so `_v` is created on `child`. No own `v` is created and `parent` is untouched.
</details>

**8.** Why is `Array.prototype.myMethod = function () {}` a bad idea in a shared codebase? Give two reasons.
<details><summary>Answer</summary>

It is enumerable (appears in `for...in` over arrays), may collide with future standard methods or other libraries, changes behaviour globally, and can hamper engine optimisation. If you need it, check for existence first and use `Object.defineProperty` with `enumerable: false`, or write a helper function instead.
</details>

**9.** Why does this fail to update the seconds?
```js
function Timer() { this.secs = 0; }
Timer.prototype.tick = () => { this.secs++; };
const t = new Timer();
t.tick();
console.log(t.secs);
```
<details><summary>Answer</summary>

The arrow function captures `this` from the surrounding top-level scope, not from the call site. In an ES module that `this` is `undefined`, so `t.tick()` throws `TypeError`; in a CommonJS file `this` is `module.exports`, so `t.secs` stays `0` (the increment hits the wrong object). Either way `t` is never updated. Use a normal function.
</details>

**10.** Name two reasons to prefer composition over deep inheritance, and show a safe way to make a clean dictionary object.
<details><summary>Answer</summary>

Composition avoids the fragile base class problem and lets you mix capabilities without forcing a rigid hierarchy (also easier to test via injected collaborators). A clean dictionary with no inherited keys: `const dict = Object.create(null);` (or use a `Map`).
</details>
