# Python Functions
### Concepts explained step by step, from the basics to advanced

**Topics:** What are functions · How to write functions · Positional vs keyword arguments · Default arguments · Positional-only and keyword-only arguments · Variable-length arguments · Iterators and generators · Local vs global variables · Built-in functions · Modules

> **How these notes are organised:** Parts 1–7 cover your notes in full detail. Parts 8–12 cover the remaining topics from your list (variable-length arguments, local/global variables, iterators and generators, built-in functions, modules) at a solid introductory level.

---

## Table of Contents

**Part A: Writing and calling functions**
1. [What are Functions?](#1-what-are-functions)
2. [How to Write a Function](#2-how-to-write-a-function)
3. [Positional vs Keyword Arguments](#3-positional-vs-keyword-arguments)
4. [Default Arguments](#4-default-arguments)
5. [Positional-Only Arguments (`/`)](#5-positional-only-arguments-)
6. [Keyword-Only Arguments (`*`)](#6-keyword-only-arguments-)
7. [Combining All Argument Kinds](#7-combining-all-argument-kinds)

**Part B: More about functions**
8. [Variable-Length Arguments (`*args`, `**kwargs`)](#8-variable-length-arguments-args-kwargs)
9. [Local vs Global Variables](#9-local-vs-global-variables)
10. [Iterators and Generators](#10-iterators-and-generators)
11. [Built-in Functions](#11-built-in-functions)
12. [Modules](#12-modules)

**Part C: Going further**
13. [Advanced Topics](#13-advanced-topics)
14. [Mini Programs](#14-mini-programs)
15. [Quick Cheat Sheet](#15-quick-cheat-sheet)
16. [Common Mistakes](#16-common-mistakes)
17. [Practice Questions](#17-practice-questions)

---

# PART A: WRITING AND CALLING FUNCTIONS

## 1. What are Functions?

A **function** is a **named block of code that performs a specific task**. You write it **once** and **use it many times**.

```python
def volume(length, breadth, height):      # define once
    return length * breadth * height

print(volume(2, 3, 4))                    # use ...      24
print(volume(5, 10, 3))                   # ... again    150
```

### Why use functions?

| Benefit                         | Explanation                                                              |
|---------------------------------|--------------------------------------------------------------------------|
| **Performs a specific task**    | each function does one clear job                                         |
| **Reusable**                    | write once, use many times                                               |
| **Divide and conquer**          | a **large problem is broken into smaller functions**, each easy to write and test |
| **Team development**            | different people can write different functions of one project            |
| **Input → output**              | takes input as **parameters**, gives output with **`return`**            |
| **Easier to read and fix**      | a bug is fixed in one place                                              |

### Two kinds of functions

| Kind              | Meaning                                  | Examples                                  |
|-------------------|------------------------------------------|-------------------------------------------|
| **Built-in**      | already provided by Python               | `print()`, `len()`, `max()`, `range()`    |
| **User-defined**  | written by you with `def`                | `volume()`, `is_prime()`                  |

### Idea: a function is a machine

```
  inputs (parameters)  ──►  [ function: processing ]  ──►  output (return value)
     2, 3, 4                  length * breadth * height           24
```

### Breaking a big program into functions

```python
def read_marks():
    ...                      # read the data

def calculate_average(marks):
    ...                      # compute

def show_result(avg):
    ...                      # display

marks = read_marks()
show_result(calculate_average(marks))
```

> 📝 In your notes the examples `def range(start, stop, step)` and `def fun1(<parameter>)` show the **shape** of a function. The real `range` is built into Python; do not redefine built-in names such as `range`, `list`, `sum`, `max` in your own code (it hides the built-in).

Functions are **first-class objects**: they can be passed to, and returned from, other functions. A function that takes or returns a function is called a **higher-order function**.

```python
def apply_twice(f, x):
    return f(f(x))

def add3(n):
    return n + 3

print(apply_twice(add3, 10))                  # 16
print(callable(add3), type(add3))             # True <class 'function'>
```

Related words: a **method** is a function defined inside a class (it gets `self`); a **procedure-style** function simply returns `None`; a **pure** function depends only on its inputs.

`def` is an **executable statement**: when Python runs it, a function object is created and bound to the name. So a function can be defined conditionally, redefined, or created in a loop. The object carries its own metadata:

```python
def greet(name, punct='!'):
    """Say hello."""
    return 'hi ' + name + punct

print(greet.__name__, greet.__doc__)          # greet Say hello.
print(greet.__defaults__)                     # ('!',)
print(greet.__code__.co_varnames)             # ('name', 'punct')
print(greet.__code__.co_argcount)             # 2

greet.calls = 0                               # functions accept attributes too
print(greet.calls)                            # 0
```

---

## 2. How to Write a Function

### Syntax

```python
def function_name(parameter_list):
    statement 1
    statement 2
    return value
```

| Part                 | Meaning                                                              |
|----------------------|----------------------------------------------------------------------|
| `def`                | **keyword** that starts a function definition                        |
| `function_name`      | the name (same rules as variable names; use `lower_case_with_underscores`) |
| `(parameter_list)`   | the **input** names (can be empty `()`)                              |
| `:`                  | colon ends the **header**                                            |
| indented **body**    | the statements that run when the function is called                  |
| `return value`       | sends the **output** back to the caller                              |

The four ingredients: **Header · Parameters · Return · Calling**.

### Example

```python
def volume(length, breadth, height):      # Header with 3 parameters
    vol = length * breadth * height
    return vol                            # Return

print(volume(2, 3, 4))                    # Calling -> 24
```

### Parameters vs arguments

| Term          | Where                    | In the example                  |
|---------------|--------------------------|---------------------------------|
| **Parameter** | in the **definition**    | `length`, `breadth`, `height`   |
| **Argument**  | in the **call**          | `2`, `3`, `4`                   |

### Calling a function

```python
v = volume(2, 3, 4)       # store the returned value
print(v)                  # 24
print(volume(1, 1, 1))    # use it directly -> 1
```

Writing the name **without brackets** does not call it:

```python
print(volume)             # <function volume at 0x...>   just the function object
```

### `return` vs `print`

```python
def add_print(a, b):
    print(a + b)          # shows the result, returns None

def add_return(a, b):
    return a + b          # hands the result back

x = add_print(2, 3)       # prints 5
print(x)                  # None
y = add_return(2, 3)      # prints nothing
print(y + 10)             # 15  (the value can be reused)
```

**Rule:** use `return` when the result will be used again; use `print` only to show something.

### More about `return`

```python
def f():
    pass                  # no return statement
print(f())                # None   (every function returns something; the default is None)
```

`return` ends the function **immediately**:

```python
def check(n):
    if n < 0:
        return 'negative'         # function stops here
    return 'not negative'

print(check(-5))                  # negative
```

**Returning several values** (really one tuple):

```python
def min_max(L):
    return min(L), max(L)

result = min_max([4, 9, 1])
print(result)                     # (1, 9)
lo, hi = min_max([4, 9, 1])       # unpack
print(lo, hi)                     # 1 9
```

### Docstring (documentation)

```python
def volume(l, b, h):
    """Return the volume of a cuboid."""
    return l * b * h

help(volume)                      # shows the docstring
print(volume.__doc__)             # Return the volume of a cuboid.
```

### Define before you call

```python
print(hello())                    # ❌ NameError: name 'hello' is not defined
def hello():
    return 'hi'
```

Python must have run the `def` line before the call.

### Functions are objects

```python
def square(x):
    return x * x

f = square                        # another name for the same function
print(f(4))                       # 16
print(list(map(square, [1, 2, 3])))   # [1, 4, 9]   (passed as an argument)

ops = [square, abs, str]          # stored in a list
print([g(-3) for g in ops])       # [9, 3, '-3']
```

### Recursion: a function calling itself

```python
def fact(n):
    if n <= 1:                    # base case (stops the recursion)
        return 1
    return n * fact(n - 1)        # recursive case

print(fact(5))                    # 120
```

Every recursive function needs a **base case**, otherwise it ends with `RecursionError` (default depth about 1000).

### Lambda: a tiny one-line function

```python
square = lambda x: x * x
print(square(5))                  # 25
print(sorted(['fig', 'apple', 'kiwi'], key=lambda w: len(w)))    # ['fig', 'kiwi', 'apple']
```

```python
def divide(a, b):
    """Return (quotient, remainder), or None for division by zero."""
    if b == 0:
        return None                        # guard clause: handle the special case first
    return a // b, a % b

q = divide(17, 5)
print(q)                                   # (3, 2)
print(divide(1, 0))                        # None

def log(msg: str, level: str = 'INFO') -> None:     # annotations document types (not enforced)
    print(f'[{level}] {msg}')

log('started')                             # [INFO] started
```

- Put a **docstring** as the first statement; the first line is a short summary.
- A function should do **one thing** and be named with a verb (`calculate_total`, `is_prime`).
- `lambda` can only hold **one expression**: no statements, no assignments.

- **Recursion has no tail-call optimisation.** The limit is `sys.getrecursionlimit()` (1000 by default). Convert deep recursion into a loop, or cache with `functools.cache`.
- **`return` inside `try`/`finally`**: the `finally` block still runs, and a `return` in `finally` overrides the earlier return (and even swallows exceptions), so avoid it.

```python
def f():
    try:
        return 'try'
    finally:
        print('cleanup runs first')       # printed before the value is returned

print(f())                                # cleanup runs first / try
```

- **Annotations** are stored in `f.__annotations__` and never checked at run time. Tools such as `mypy` read them.

```python
def area(w: float, h: float = 1.0) -> float:
    return w * h

print(area.__annotations__)               # {'w': <class 'float'>, 'h': <class 'float'>, 'return': <class 'float'>}
print(area.__defaults__)                  # (1.0,)
```

- Python passes **references** to objects ("pass by assignment"): see section 9.

---

## 3. Positional vs Keyword Arguments

There are two ways to **pass arguments** in a call.

### Positional arguments: matched by **position (order)**

```python
def volume(l, b, h):
    return l * b * h

v = volume(5, 10, 3)       # 5 -> l, 10 -> b, 3 -> h   (same order as the parameters)
print(v)                   # 150
```

The order matters. `volume(3, 5, 10)` is a different call (it happens to give the same product here, but for other functions the result changes).

### Keyword arguments: matched by **name**

```python
v = volume(l=10, b=20, h=30)
print(v)                   # 6000

v = volume(h=30, l=10, b=20)     # any order
print(v)                   # 6000
```

| Positional                   | Keyword                          |
|------------------------------|----------------------------------|
| matched by **order**         | matched by **name**              |
| must keep the same order     | **any order**                    |
| shorter to write             | clearer to read                  |

Keyword arguments make calls self-explanatory: `connect(host='x', port=80, timeout=5)` is clearer than `connect('x', 80, 5)`.

### Mixed: positional first, keyword after

```python
v = volume(10, 5, h=3)
print(v)                   # 150
```

**Rules**
1. **Positional on the left, keyword on the right.**
2. Each parameter gets a value **exactly once**: either positionally or by keyword, **not both**.

```python
volume(l=10, 5, 3)         # ❌ SyntaxError: positional argument follows keyword argument
volume(10, l=5, b=3)       # ❌ TypeError: volume() got multiple values for argument 'l'
```

> 📝 In your notes the function was written as `def value(l, b, h)` but called as `volume(...)` and `volumne(...)`. The definition name and the call name must be **exactly the same**.

### Common call errors

```python
volume(10, 5)              # ❌ TypeError: volume() missing 1 required positional argument: 'h'
volume(1, 2, 3, 4)         # ❌ TypeError: volume() takes 3 positional arguments but 4 were given
volume(1, 2, 3, x=4)       # ❌ TypeError: volume() got an unexpected keyword argument 'x'
```

Unpack a sequence or dictionary into arguments when **calling**:

```python
def volume(l, b, h):
    return l * b * h

dims = [2, 3, 4]
opts = {'b': 3, 'h': 4}

print(volume(*dims))                  # 24     same as volume(2, 3, 4)
print(volume(2, **opts))              # 24     same as volume(2, b=3, h=4)
print(volume(*[2, 3], h=4))           # 24     mixing is fine (positional first)

try:
    volume(2, 3, 4, **{'h': 5})
except TypeError as e:
    print(e)                          # volume() got multiple values for argument 'h'
```

Use keywords for **boolean flags and optional values**: `sorted(items, reverse=True)` is self-documenting.

How Python binds a call to a signature:

1. Positional arguments fill parameters **left to right**.
2. Keyword arguments are matched **by name**; a name that was already filled is an error.
3. Missing parameters take their **defaults**; if one has none, `TypeError`.
4. Extras go to `*args` / `**kwargs` if they exist, otherwise `TypeError`.

Arguments are evaluated **left to right before** the call. You can see the binding with `inspect`:

```python
import inspect

def volume(l, b, h=1):
    return l * b * h

sig = inspect.signature(volume)
print(sig)                                    # (l, b, h=1)
bound = sig.bind(2, b=3)
bound.apply_defaults()
print(bound.arguments)                        # {'l': 2, 'b': 3, 'h': 1}

order = []
def tag(x):
    order.append(x); return x
volume(tag(1), b=tag(2), h=tag(3))
print(order)                                  # [1, 2, 3]
```

---

## 4. Default Arguments

### Idea

A parameter can have a **default value**. If the caller does not pass that argument, the default is used.

Many built-in functions work this way. For example `list.index(element, start, end)`: `start` and `end` are optional.

```python
L1 = [10, 20, 30, 20, 40]
print(L1.index(20))           # 1     start and end use their defaults
print(L1.index(20, 2))        # 3     search from index 2
print(L1.index(20, 2, 4))     # 3     search in L1[2:4]
```

> 📝 With `L1 = [10, 20, 30, 40, 50]`, `L1.index(20, 2)` would raise `ValueError` because there is no 20 at or after index 2. The list above has a second 20.

### Writing a function with defaults

```python
def volume(l=1, b=1, h=1):
    v = l * b * h
    return v

print(volume(10, 5, 3))       # 150   all three given
print(volume(10, 5))          # 50    h = 1
print(volume(10))             # 10    b = 1, h = 1
print(volume())               # 1     all defaults
print(volume(h=4))            # 4     only h given, by keyword
```

### Rule: defaults are filled from the **right side**

Parameters **without** a default cannot come **after** parameters **with** a default.

```python
def fun(a, b=2, c=3):         # ✅
    print(a, b, c)

def fun(a=1, b, c=3):         # ❌ SyntaxError: non-default argument follows default argument
    ...
```

```python
def fun(a, b, c):
    print(a, b, c)

fun(5, 10, 15)                # 5 10 15
```

### ⚠️ The mutable default argument trap

The default value is created **once**, when the function is **defined**, not each time it is called.

```python
def fun(l=[1, 2, 3]):
    l.append(len(l))
    print(l)

fun()          # [1, 2, 3, 3]
fun()          # [1, 2, 3, 3, 4]      ← the SAME list was reused and grew!
```

**Correct pattern:** use `None` and create the list inside.

```python
def fun(l=None):
    if l is None:
        l = [1, 2, 3]             # a new list on every call
    l.append(len(l))
    print(l)

fun()          # [1, 2, 3, 3]
fun()          # [1, 2, 3, 3]     ✅
fun([7])       # [7, 1]
```

> Defaults that are **immutable** (numbers, strings, tuples, `None`) are safe. Be careful with lists, dictionaries and sets.

### Defaults are evaluated at definition time

```python
x = 10
def show(a=x):
    print(a)

x = 99
show()                        # 10   (the value 10 was captured when def ran)
```

Defaults can be **expressions**, but they are computed **once**, at definition time. This is a classic trap with "current" values:

```python
import time

def stamp(t=time.time()):                 # ❌ evaluated once when def runs
    return t

a = stamp()
time.sleep(0.01)
print(stamp() == a)                       # True    the "current" time never changes

def stamp2(t=None):                       # ✅ compute inside
    return time.time() if t is None else t
print(stamp2() == a)                      # False
```

Rule: default = an **immutable constant** (`0`, `''`, `None`, `()`, `True`), or `None` plus "create inside".

- Defaults live in `f.__defaults__` (positional) and `f.__kwdefaults__` (keyword-only). The tuple holds **references**, which is exactly why a mutable default is shared between calls.

```python
def add(item, bucket=[]):
    bucket.append(item)
    return bucket

add(1); add(2)
print(add.__defaults__)                   # ([1, 2],)    the "default" list has been mutated

def f(a, *, b=2): ...
print(f.__kwdefaults__)                   # {'b': 2}
```

- **`None` is not always usable as "not given"** (when `None` is a legal value): use a private sentinel, `_MISSING = object()` (see Advanced Topics).
- The shared default can be used **on purpose** (a cache): `def fib(n, _memo={0: 0, 1: 1})`, but a decorator such as `functools.cache` is clearer.
- In dataclasses use `field(default_factory=list)` for the same reason.

---

## 5. Positional-Only Arguments (`/`)

### Normal parameters accept both styles

```python
def fun(a, b, c, d):
    print(a, b, c, d)

fun(5, 10, 15, 20)                     # positional
fun(a=5, b=10, c=60, d=3)              # keyword  ✅ works for a normal def
```

### The `/` marker

In the parameter list, every parameter **before `/`** is **positional-only**: it **cannot** be passed by name.

```python
def fun(a, b, /, c, d):
    print(a, b, c, d)
```

| Parameter | Kind                                             |
|-----------|--------------------------------------------------|
| `a`, `b`  | **positional-only** (before `/`)                 |
| `c`, `d`  | **positional-or-keyword** (after `/`, normal)    |

> 📝 Your notes say "c, d also positional only". That is not correct: only the parameters **before the `/`** are positional-only; `c` and `d` can be given by position **or** by keyword.

```python
fun(5, 10, 15, 20)                     # ✅ all positional
fun(5, 10, 15, d=20)                   # ✅ a, b positional; c positional; d by keyword
fun(5, 10, c=15, d=20)                 # ✅ c and d by keyword
fun(a=10, b=10, c=15, d=20)            # ❌ TypeError: fun() got some positional-only arguments
                                       #    passed as keyword arguments: 'a, b'
```

### All positional-only

```python
def fun(a, b, c, d, /):
    print(a, b, c, d)

fun(5, 10, 15, 20)                     # ✅
fun(5, 10, 15, d=20)                   # ❌ TypeError
```

### Why use `/`?

- The parameter **name is not part of the public interface**, so you can rename it later without breaking callers.
- The name does not clash with `**kwargs`.
- Many built-ins work this way:

```python
print(len([1, 2, 3]))                  # 3
len(obj=[1, 2, 3])                     # ❌ TypeError: len() takes no keyword arguments
import inspect
print(inspect.signature(len))             # (obj, /)   the / marks positional-only parameters
```

> Positional-only parameters need **Python 3.8 or newer**. The `/` cannot be the first item: `def f(/, a)` is a `SyntaxError`.

Positional-only parameters are useful when the name is meaningless or may change:

```python
def distance(x1, y1, x2, y2, /):
    return ((x2 - x1) ** 2 + (y2 - y1) ** 2) ** 0.5

print(distance(0, 0, 3, 4))               # 5.0
```

Built-ins use `/` too. You can ask Python:

```python
import inspect
print(inspect.signature(len))             # (obj, /)
print(inspect.signature(divmod))          # (x, y, /)
```

`/` lets a function keep a **parameter name and a `**kwargs` key apart**:

```python
def f(a, /, **kwargs):
    return a, kwargs

print(f(1, a=2))                          # (1, {'a': 2})    'a' (keyword) goes to kwargs, not to the parameter a
```

- It also makes the name **private to the implementation**: renaming `a` to `value` later breaks nobody.
- Pure-Python functions could not do this before Python 3.8 (it mirrored C functions); libraries targeting older versions must avoid the syntax.
- Methods in a subclass can freely rename positional-only parameters when overriding.
- `inspect.Parameter.kind` reports `POSITIONAL_ONLY`, `POSITIONAL_OR_KEYWORD`, `KEYWORD_ONLY`, `VAR_POSITIONAL`, `VAR_KEYWORD` (see section 7).

---

## 6. Keyword-Only Arguments (`*`)

### The `*` marker

Every parameter **after a bare `*`** is **keyword-only**: it **must** be passed by name.

```python
def fun(a, b, *, c, d):
    print(a, b, c, d)
```

| Parameter | Kind                                              |
|-----------|---------------------------------------------------|
| `a`, `b`  | **positional-or-keyword** (before `*`, normal)    |
| `c`, `d`  | **keyword-only** (after `*`)                      |

```python
fun(5, 10, c=18, d=50)                 # ✅
fun(a=10, b=20, c=30, d=40)            # ✅ a, b by keyword is fine too
fun(5, 10, 15, d=20)                   # ❌ TypeError: fun() takes 2 positional arguments but 3
                                       #    positional arguments (and 1 keyword-only argument) were given
fun(5, 10, 15, 20)                     # ❌ same kind of error
```

### All keyword-only

```python
def fun(*, a, b, c, d):
    print(a, b, c, d)

fun(a=1, b=2, c=3, d=4)                # ✅
fun(1, 2, 3, 4)                        # ❌ TypeError: fun() takes 0 positional arguments but 4 were given
```

### Invalid: `*` at the end

```python
def fun(a, b, c, d, *):                # ❌ SyntaxError: named arguments must follow bare *
    ...
```

The `*` must be followed by **at least one named parameter**. (Without a name after it the `*` would mean nothing.)

### Keyword-only parameters and defaults

Keyword-only parameters may have defaults, and the "defaults go to the right" rule does **not** apply to them:

```python
def connect(host, *, port=80, secure=False):
    print(host, port, secure)

connect('example.com')                         # example.com 80 False
connect('example.com', secure=True)            # example.com 80 True
connect('example.com', 8080)                   # ❌ TypeError (port must be named)

def f(*, a=1, b):                              # ✅ allowed for keyword-only
    print(a, b)
f(b=2)                                         # 1 2
```

### Why use `*`?

- It forces **clear calls** for options and flags: `sort(items, reverse=True)` instead of the unclear `sort(items, True)`.
- Prevents mistakes with many similar parameters.
- Built-ins use it: `sorted(iterable, *, key=None, reverse=False)`, `print(*objects, sep=' ', end='\n', file=None, flush=False)`.

```python
sorted([3, 1, 2], reverse=True)        # ✅ [3, 2, 1]
sorted([3, 1, 2], True)                # ❌ TypeError: sorted expected 1 argument, got 2   (wording varies by Python version)
```

Typical "options" style, plus a missing keyword-only argument error:

```python
def sort_words(words, *, key=None, reverse=False):
    return sorted(words, key=key, reverse=reverse)

print(sort_words(['pear', 'fig'], key=len, reverse=True))     # ['pear', 'fig']

def need(a, *, b):
    return a, b

try:
    need(1)
except TypeError as e:
    print(e)                               # need() missing 1 required keyword-only argument: 'b'
```

`*args` also acts as the bare `*`: everything after it is keyword-only.

```python
def f(*args, sep=','):
    return sep.join(map(str, args))

print(f(1, 2, 3), f(1, 2, 3, sep='-'))     # 1,2,3 1-2-3
```

- Keyword-only parameters without a default are **required keywords**, and are stored for defaults in `f.__kwdefaults__`.
- They are the standard way to **add options to a public API later** without breaking existing positional calls.
- Dataclasses (Python 3.10+) offer `@dataclass(kw_only=True)` for the same idea on classes.
- A `*` followed by `**kwargs` only is **invalid**: `def f(*, **kw)` is a `SyntaxError`; you need at least one named keyword-only parameter after a bare `*`.

```python
import inspect

def f(a, /, b, *, c=3): ...
for p in inspect.signature(f).parameters.values():
    print(p.name, p.kind.name)
# a POSITIONAL_ONLY
# b POSITIONAL_OR_KEYWORD
# c KEYWORD_ONLY
```

---

## 7. Combining All Argument Kinds

### The full parameter list layout

```
def f( a, b,   /,   c, d,   *,   e, f ):
       └────┘       └───┘        └───┘
    positional-    positional-    keyword-
       only        or-keyword       only
     (before /)    (the middle)   (after *)
```

| Zone                  | Passed by position? | Passed by keyword? |
|-----------------------|:-------------------:|:------------------:|
| before `/`            | ✅                  | ❌                 |
| between `/` and `*`   | ✅                  | ✅                 |
| after `*`             | ❌                  | ✅                 |

### Example: positional-only plus normal

```python
def fun(a, b, c, d, e, f):             # plain: everything allowed
    print(a, b, c, d, e, f)

def fun(a, b, /, c, d, e, f):          # a, b positional-only
    print(a, b, c, d, e, f)

fun(5, 20, c=15, d=20, e=2, f=4)       # ✅
fun(5, 10, 15, d=20, e=40, f=40)       # ✅
fun(5, 10, 15, 20, 2, f=3)             # ✅
fun(a=5, b=20, c=15, d=20, e=2, f=4)   # ❌ a, b cannot be keywords
```

### Example: all three zones

```python
def f(a, b, /, c, d, *, e, f):
    print(a, b, c, d, e, f)

f(1, 2, 3, 4, e=5, f=6)                # ✅
f(1, 2, c=3, d=4, e=5, f=6)            # ✅
f(1, 2, 3, d=4, e=5, f=6)              # ✅
f(1, 2, 3, 4, 5, 6)                    # ❌ TypeError: f() takes 4 positional arguments but 6 were given
f(a=1, b=2, c=3, d=4, e=5, f=6)        # ❌ a, b are positional-only
```

### Complete order of everything (including `*args` and `**kwargs`)

```python
def f(pos_only, /, normal, *args, kw_only, **kwargs):
    ...
```

```
positional-only  /  normal(with defaults at the right)  *args or *  keyword-only  **kwargs
```

### Which one should I use?

| Situation                                                | Use                              |
|----------------------------------------------------------|----------------------------------|
| Simple function with 1–3 obvious parameters              | plain parameters                 |
| Flags/options (`reverse=True`, `verbose=False`)          | keyword-only (after `*`)         |
| Parameter names are unimportant or may change            | positional-only (before `/`)     |
| Many optional settings                                   | defaults + keyword-only          |

A well-designed signature example, with valid and invalid calls:

```python
def request(url, /, method='GET', *, timeout=10, **headers):
    return url, method, timeout, headers

print(request('x.com'))                                  # ('x.com', 'GET', 10, {})
print(request('x.com', 'POST', timeout=5, Accept='*/*')) # ('x.com', 'POST', 5, {'Accept': '*/*'})

try:
    request('x.com', 'POST', 5)                          # timeout must be named
except TypeError as e:
    print(e)                                             # request() takes from 1 to 2 positional arguments but 3 were given
```

A **forwarding wrapper** accepts anything and passes it on unchanged. This is the core of decorators:

```python
def forward(func):
    def wrapper(*args, **kwargs):
        print('calling', func.__name__, args, kwargs)
        return func(*args, **kwargs)
    return wrapper

@forward
def add(a, b=0, *, scale=1):
    return (a + b) * scale

print(add(1, 2, scale=3))
# calling add (1, 2) {'scale': 3}
# 9
```

- The full parameter order is: **positional-only, `/`, normal (defaults to the right), `*args` or bare `*`, keyword-only, `**kwargs`**.
- At most **one** `*args` and **one** `**kwargs`; `**kwargs` must be last.
- `inspect.signature(f).bind(...)` tells you whether a call would be valid without running the function.

---

# PART B: MORE ABOUT FUNCTIONS

## 8. Variable-Length Arguments (`*args`, `**kwargs`)

### `*args`: any number of positional arguments → a **tuple**

```python
def total(*nums):
    print(type(nums), nums)
    return sum(nums)

print(total())               # <class 'tuple'> ()          0
print(total(1, 2, 3))        # <class 'tuple'> (1, 2, 3)   6
print(total(5, 10, 15, 20))  # 50
```

(`args` is just a conventional name; the `*` is what matters.)

### `**kwargs`: any number of keyword arguments → a **dictionary**

```python
def show(**info):
    print(info)
    for k, v in info.items():
        print(k, '=', v)

show(name='Asha', age=21)
# {'name': 'Asha', 'age': 21}
# name = Asha
# age = 21
```

### Together

```python
def f(a, b=2, *args, c=3, **kwargs):
    print(a, b, args, c, kwargs)

f(1)                           # 1 2 () 3 {}
f(1, 9, 8, 7, c=0, z=5)        # 1 9 (8, 7) 0 {'z': 5}
```

### Unpacking when **calling**

```python
nums = [1, 2, 3]
print(total(*nums))            # 6          (same as total(1, 2, 3))

def volume(l, b, h):
    return l * b * h

dims = {'l': 2, 'b': 3, 'h': 4}
print(volume(**dims))          # 24         (same as volume(l=2, b=3, h=4))
```

### Typical uses

```python
def log(message, *args):
    print(message % args)

log('%s scored %d', 'Asha', 90)        # Asha scored 90

print(max(3, 9, 2))                    # built-ins such as max() accept *args
```

More unpacking tricks:

```python
a, b = [1, 2], [3, 4]
print(*a, *b)                          # 1 2 3 4        several * in one call
print([*a, *b], {**{'x': 1}, **{'y': 2}})   # [1, 2, 3, 4] {'x': 1, 'y': 2}

first, *rest = [10, 20, 30, 40]        # extended unpacking
print(first, rest)                     # 10 [20, 30, 40]
*init, last = 'abc'
print(init, last)                      # ['a', 'b'] c

print('x', 'y', 'z', sep='-')          # x-y-z    print uses *objects and keyword-only sep/end
try:
    print(**{'a': 1}, **{'a': 2})
except TypeError as e:
    print(e)                           # print() got multiple values for keyword argument 'a'
```

- `**kwargs` preserves the **order of the call** (PEP 468, Python 3.6+).
- A new `tuple` and a new `dict` are created for every call: modifying `kwargs` does **not** affect the caller's dictionary.

```python
def f(**kw):
    kw['x'] = 99
    return kw

d = {'x': 1}
print(f(**d), d)                       # {'x': 99} {'x': 1}
```

- Type hints apply per element: `*args: int` means every extra argument is an `int`, `**kwargs: str` means every value is a `str`. Python 3.12 adds `**kwargs: Unpack[TypedDict]` (PEP 692) for precise keyword types.
- Always pass `*args, **kwargs` through in wrappers, and call `functools.wraps` so the wrapper keeps the original name and docstring (see Advanced Topics).
- **Positional-only vs `**kwargs`**: see section 5.

---

## 9. Local vs Global Variables

### Scope

The **scope** of a variable is the part of the program where it can be used.

| Kind       | Created                          | Visible                       | Lives until              |
|------------|----------------------------------|-------------------------------|--------------------------|
| **Local**  | **inside** a function            | only inside that function     | the function returns     |
| **Global** | **outside** all functions        | everywhere (can be read inside)| the program ends        |

```python
x = 10                       # global

def f():
    y = 5                    # local
    print(x, y)              # 10 5     (reads global x and local y)

f()
print(x)                     # 10
print(y)                     # ❌ NameError: name 'y' is not defined
```

### A local variable can have the same name as a global one

```python
x = 10

def f():
    x = 5                    # a NEW local x (the global is untouched)
    print(x)                 # 5

f()
print(x)                     # 10
```

### Changing a global needs the `global` keyword

```python
count = 0

def inc():
    count += 1               # ❌ UnboundLocalError: cannot access local variable 'count'
                             #    where it is not associated with a value
```

Python sees an assignment, so `count` is treated as **local**. Declare it:

```python
count = 0

def inc():
    global count
    count += 1

inc(); inc()
print(count)                 # 2
```

> Good practice: avoid globals. **Pass values in as parameters and return results** instead.

### Mutable objects can be changed without `global`

```python
data = []

def add(x):
    data.append(x)           # modifies the object, does not rebind the name

add(1); add(2)
print(data)                  # [1, 2]
```

### `nonlocal`: variables of the enclosing function

```python
def make_counter():
    n = 0
    def inc():
        nonlocal n           # refer to n of make_counter
        n += 1
        return n
    return inc

c = make_counter()
c(); c()
print(c())                   # 3
```

### The LEGB rule (how Python looks up a name)

```
L  Local          → inside the current function
E  Enclosing      → inside outer functions (for nested functions)
G  Global         → the module level
B  Built-in       → names such as len, print, max
```

### Parameters and "pass by object reference"

```python
def change(n, L):
    n = n + 1                # rebinding a local name: the caller's n is NOT affected
    L.append(4)              # mutating the shared list: the caller SEES it

a = 5
b = [1, 2, 3]
change(a, b)
print(a, b)                  # 5 [1, 2, 3, 4]
```

Reading the global is fine; **assigning** creates a local. Check which variables a function considers local, and beware of "late binding" in loops:

```python
x = 10
def f():
    print(x)              # reads the global: fine
f()                       # 10

def g():
    print(locals())       # {}      no local names yet
    y = 1
    print(locals())       # {'y': 1}
g()

funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])               # [2, 2, 2]   ❌ all see the final i
funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])               # [0, 1, 2]   ✅ default captures the value now
```

- **Scope is decided at compile time.** If a name is assigned anywhere in a function, it is local for the **whole** function; that is why reading it before the assignment gives `UnboundLocalError` (not the global value).
- A closure captures the **variable** (a cell), not its value at that moment, which explains the `[2, 2, 2]` result above.

```python
def outer():
    n = 5
    def inner():
        return n
    return inner

f = outer()
print(f.__closure__[0].cell_contents)     # 5
print(f.__code__.co_freevars)             # ('n',)
```

- `nonlocal` requires the name to already exist in an enclosing **function** scope; `global` refers to the module scope.
- `locals()` inside a function returns a **snapshot**: assigning to it does not create variables.
- Comprehensions and generator expressions have their own scope; **class bodies** are not enclosing scopes for the methods inside them.
- `globals()` is a real dict of the module namespace; avoid editing it directly.

---

## 10. Iterators and Generators

### Iterable vs iterator

| Term         | Meaning                                                       | Examples                       |
|--------------|---------------------------------------------------------------|--------------------------------|
| **Iterable** | an object you can loop over (has `__iter__()`)                | list, tuple, str, dict, set, range |
| **Iterator** | an object that gives the **next item** each time (has `__next__()`) | `iter([1, 2])`, generator  |

```python
it = iter([10, 20])         # get an iterator from an iterable
print(next(it))             # 10
print(next(it))             # 20
print(next(it))             # ❌ StopIteration  (no more items)
```

### How a `for` loop works

```python
for x in [10, 20]:
    print(x)

# is the same as:
it = iter([10, 20])
while True:
    try:
        x = next(it)
    except StopIteration:
        break
    print(x)
```

### Writing your own iterator (a class)

```python
class Countdown:
    def __init__(self, start):
        self.n = start
    def __iter__(self):
        return self
    def __next__(self):
        if self.n <= 0:
            raise StopIteration
        self.n -= 1
        return self.n + 1

print(list(Countdown(3)))        # [3, 2, 1]
```

### Generators: the easy way

A **generator function** uses **`yield`** instead of `return`. It **produces values one at a time** and **remembers where it stopped**.

```python
def squares(n):
    for i in range(n):
        yield i * i

g = squares(4)
print(next(g))          # 0
print(next(g))          # 1
print(list(g))          # [4, 9]      the remaining values
print(list(g))          # []          a generator can be used only once
```

| `return`                         | `yield`                                    |
|----------------------------------|--------------------------------------------|
| ends the function                | **pauses** the function                    |
| sends back one value             | sends back a value and **resumes later**   |

### Why generators?

- **Memory efficient:** values are made **on demand**; a list would hold everything.
- Can represent **infinite sequences**.

```python
def fib():
    a, b = 0, 1
    while True:                  # infinite!
        yield a
        a, b = b, a + b

from itertools import islice
print(list(islice(fib(), 8)))    # [0, 1, 1, 2, 3, 5, 8, 13]
```

### Generator expressions

```python
g = (x * x for x in range(5))
print(sum(g))                    # 30
print(sum(x * x for x in range(1000000)))     # no huge list is built
```

### `yield from`

```python
def chain(a, b):
    yield from a
    yield from b

print(list(chain([1, 2], 'xy')))     # [1, 2, 'x', 'y']
```

Generators compose into **lazy pipelines**, and `iter(callable, sentinel)` turns "call until a stop value" into an iterator:

```python
def numbers():
    n = 0
    while True:
        yield n
        n += 1

def evens(it):
    return (x for x in it if x % 2 == 0)

def squared(it):
    return (x * x for x in it)

from itertools import islice
print(list(islice(squared(evens(numbers())), 5)))     # [0, 4, 16, 36, 64]

import io
f = io.StringIO('a\nb\n\nc\n')
print(list(iter(f.readline, '')))                     # ['a\n', 'b\n', '\n', 'c\n']
```

A class can be **re-iterable** if `__iter__` returns a *new* iterator (a generator method is the simplest way):

```python
class Range3:
    def __iter__(self):
        yield from (1, 2, 3)

r = Range3()
print(list(r), list(r))                               # [1, 2, 3] [1, 2, 3]
```

Generators are **coroutines** in disguise: you can send values in, throw exceptions in, close them, and return a final value.

```python
def averager():
    total, count = 0, 0
    avg = None
    while True:
        x = yield avg                    # receives the value passed to send()
        total += x
        count += 1
        avg = total / count

g = averager()
next(g)                                  # "prime" the generator: run to the first yield
print(g.send(10), g.send(20), g.send(30))    # 10.0 15.0 20.0
g.close()                                # raises GeneratorExit inside; generator ends

def sub():
    yield 1
    return 'done'                        # becomes StopIteration.value

def outer():
    result = yield from sub()            # yield from also receives the return value
    print('sub returned', result)
    yield 2

print(list(outer()))
# sub returned done
# [1, 2]

import inspect
g = averager()
print(inspect.getgeneratorstate(g))      # GEN_CREATED
```

- A generator is **single-use** and holds its local state until exhausted or closed.
- `async def` + `await` builds on the same idea (coroutines), and `async for` iterates **asynchronous generators**.
- Generator functions return immediately with a generator object; the body does not run until the first `next()`.

---

## 11. Built-in Functions

Python ships with about **70 built-in functions** that are always available (no import needed). See them with `dir(__builtins__)` and read about one with `help(len)`.

### Common ones

| Group              | Functions                                                          |
|--------------------|--------------------------------------------------------------------|
| Input / output     | `print()`, `input()`, `open()`, `format()`, `repr()`               |
| Type conversion    | `int()`, `float()`, `str()`, `bool()`, `list()`, `tuple()`, `set()`, `dict()`, `complex()` |
| Type checking      | `type()`, `isinstance()`, `issubclass()`, `callable()`             |
| Numbers            | `abs()`, `round()`, `pow()`, `divmod()`, `sum()`, `min()`, `max()` |
| Sequences          | `len()`, `range()`, `enumerate()`, `zip()`, `reversed()`, `sorted()`, `slice()` |
| Functional style   | `map()`, `filter()`, `any()`, `all()`, `iter()`, `next()`          |
| Characters / bases | `ord()`, `chr()`, `bin()`, `oct()`, `hex()`                        |
| Objects            | `id()`, `hash()`, `dir()`, `vars()`, `getattr()`, `setattr()`, `hasattr()` |
| Help               | `help()`, `dir()`                                                  |

### Examples

```python
print(len('hello'))                       # 5
print(type(5), isinstance(5, int))        # <class 'int'> True

print(abs(-7))                            # 7
print(round(3.14159, 2))                  # 3.14
print(round(2.5), round(3.5))             # 2 4     (ties go to the even number)
print(pow(2, 10), pow(2, 10, 1000))       # 1024 24   (the 3rd argument is a modulus)
print(divmod(17, 5))                      # (3, 2)    quotient and remainder

print(sum(range(1, 6)))                   # 15
print(max([3, 9, 2]), min([3, 9, 2]))     # 9 2
print(max(['apple', 'fig', 'kiwi'], key=len))    # apple
print(min([], default=0))                 # 0      (avoids ValueError on empty input)

print(sorted(['b', 'A', 'c'], key=str.lower))    # ['A', 'b', 'c']
print(list(reversed([1, 2, 3])))          # [3, 2, 1]
print(list(zip([1, 2], ['a', 'b'])))      # [(1, 'a'), (2, 'b')]
print(list(enumerate('ab', start=1)))     # [(1, 'a'), (2, 'b')]

print(list(map(int, ['1', '2', '3'])))                 # [1, 2, 3]
print(list(filter(lambda x: x % 2 == 0, range(10))))   # [0, 2, 4, 6, 8]
print(any([0, 0, 1]), all([1, 2, 0]))     # True False

print(ord('A'), chr(97))                  # 65 a
print(bin(10), oct(8), hex(255))          # 0b1010 0o10 0xff
print(int('1010', 2), int('ff', 16))      # 10 255
print(callable(len), callable(5))         # True False
```

### Never shadow a built-in

```python
list = [1, 2, 3]            # ❌ now the name list is your variable
list('abc')                 # TypeError: 'list' object is not callable
```

Avoid using `list`, `str`, `sum`, `max`, `min`, `len`, `input`, `type`, `id`, `set`, `dict` as variable names.

More built-ins you will use constantly:

```python
print(sum([0.1] * 3, 1))                          # 1.3000000000000003    second argument is the start value
print(round(1234.567, -2), round(1234.567, 1))     # 1200.0 1234.6
print(isinstance(5, (int, float)))                 # True    a tuple of types is allowed
print(list(map(lambda a, b: a + b, [1, 2], [10, 20])))   # [11, 22]   map with two iterables
print(sorted(['bb', 'a', 'ccc'], key=len, reverse=True)) # ['ccc', 'bb', 'a']
print(next(iter([]), 'empty'))                     # empty      next() with a default avoids StopIteration
print(max('a', 'b', 'c'), min(3, 1, 2))            # c 1
print(vars(type('T', (), {'x': 1})()))             # {}        instance dict (empty here)
```

- `all([])` is `True` and `any([])` is `False`. `any`/`all` **short-circuit**, and work lazily with generator expressions.
- `sorted` is **stable** (equal keys keep their original order, which allows multi-pass sorting) and `reversed()` returns an iterator.
- `round` uses **banker's rounding** and is affected by binary floats: `round(2.675, 2)` is `2.67`.
- `sum` of floats accumulates error; use `math.fsum` for exact results.
- `map` and `filter` return **lazy iterators** (Python 3), unlike Python 2.
- `eval`/`exec` run arbitrary code; never use them on untrusted input (`ast.literal_eval` is the safe option for literals).

```python
import math
from functools import reduce
print(all([]), any([]))                            # True False
print(round(2.675, 2), round(0.5), round(1.5))     # 2.67 0 2
print(sum([0.1] * 10) == 1.0, math.fsum([0.1] * 10) == 1.0)   # False True
print(reduce(lambda a, b: a * b, range(1, 6)))     # 120
print(sorted([('b', 1), ('a', 1), ('c', 0)], key=lambda t: t[1]))   # [('c', 0), ('b', 1), ('a', 1)]   stable
```

---

## 12. Modules

### What is a module?

A **module** is a **Python file (`.py`)** that contains functions, variables and classes you can **reuse**. A **package** is a folder of modules. Python's **standard library** has hundreds of ready-made modules.

### Importing

| Form                              | Use as                          |
|-----------------------------------|---------------------------------|
| `import math`                     | `math.sqrt(16)`                 |
| `import math as m`                | `m.sqrt(16)`                    |
| `from math import sqrt, pi`       | `sqrt(16)`, `pi`                |
| `from math import sqrt as root`   | `root(16)`                      |
| `from math import *`              | everything (avoid: pollutes names) |

```python
import math

print(math.sqrt(16))            # 4.0
print(math.pi)                  # 3.141592653589793
print(math.floor(2.7), math.ceil(2.1))      # 2 3
print(math.gcd(12, 18))         # 6
print(math.factorial(5))        # 120
print(math.isqrt(17))           # 4
print(math.hypot(3, 4))         # 5.0
```

### Exploring a module

```python
print(dir(math))                # list of all names inside the module
help(math.sqrt)                 # documentation of one function
```

### Useful standard modules

| Module        | Purpose                                              | Example                                           |
|---------------|------------------------------------------------------|---------------------------------------------------|
| `math`        | maths functions                                      | `math.sqrt(9)`                                    |
| `random`      | random numbers                                       | `random.randint(1, 6)`, `random.choice(L)`, `random.shuffle(L)` |
| `datetime`    | dates and times                                      | see below                                         |
| `statistics`  | mean, median...                                      | `statistics.mean([1, 2, 3, 4])` → `2.5`           |
| `collections` | `Counter`, `defaultdict`, `deque`, `namedtuple`      | `Counter('banana')`                               |
| `itertools`   | iterator tools                                       | `itertools.islice`, `product`, `permutations`     |
| `functools`   | `lru_cache`, `partial`, `reduce`                     |                                                   |
| `os`, `sys`   | operating system, interpreter                        | `os.getcwd()`, `sys.argv`                         |
| `json`        | read/write JSON                                      | `json.dumps(d)`                                   |
| `re`          | regular expressions                                  | `re.findall(...)`                                 |

```python
import datetime
d = datetime.date(2024, 5, 17)
print(d.strftime('%d/%m/%Y'))                       # 17/05/2024
print(d + datetime.timedelta(days=30))              # 2024-06-16

import random
print(random.randint(1, 6))                         # a number from 1 to 6
```

### Creating your own module

**File `mymath.py`:**

```python
PI = 3.14159

def area(r):
    return PI * r * r

def circumference(r):
    return 2 * PI * r

if __name__ == '__main__':          # runs only when this file is executed directly
    print(area(2))
```

**File `main.py`** (in the same folder):

```python
import mymath

print(mymath.area(1))               # 3.14159
print(mymath.PI)                    # 3.14159

from mymath import circumference
print(circumference(1))             # 6.28318
```

### `__name__ == '__main__'`

- When you **run** a file directly, Python sets `__name__` to `'__main__'`.
- When the file is **imported**, `__name__` is the module's name (`'mymath'`).
- So the `if __name__ == '__main__':` block holds test or demo code that should **not run on import**.

### Where does Python look for modules?

In order: the current folder, the folders in the `PYTHONPATH` variable, then the standard library and installed packages. See the list with:

```python
import sys
print(sys.path)
```

### Installing outside packages

```
pip install requests
```

```python
import requests
```

### Good practice

- Put imports at the **top** of the file.
- Prefer `import module` or `from module import name` to `from module import *`.
- Do not name your own file the same as a standard module (a file named `random.py` would hide the real `random`).

- **A module is executed once** on first import and cached in `sys.modules`; later imports reuse it (so modules behave like singletons).
- **Packages** are folders of modules. `__init__.py` (optional since Python 3.3 for "namespace packages", but recommended) runs when the package is imported; `__all__` lists the names exported by `from pkg import *`.
- **Relative imports** inside a package: `from . import helpers`, `from ..utils import tool`.
- **Virtual environments** keep project dependencies separate: `python -m venv .venv`, then `pip install ...` inside it.

```python
import sys
import math
print('math' in sys.modules)               # True
import math as m2
print(m2 is math)                          # True    same cached module object

import importlib
mod = importlib.import_module('json')      # import by name (a string)
print(mod.dumps({'a': 1}))                 # {"a": 1}
```

- **Import mechanism:** `import x` asks each *finder* in `sys.meta_path` for a *spec*; a *loader* creates and runs the module. `x.__spec__` and `x.__file__` describe where it came from. Compiled bytecode is cached in `__pycache__`.
- `importlib.reload(mod)` re-executes a module (existing references to old objects are **not** updated).
- **Circular imports**: module A imports B which imports A. The second import sees a partially initialised module; fix by moving the import inside a function, or restructuring.
- Run a module as a script with `python -m package.module` (then `__name__ == '__main__'` and relative imports work). A package can provide `__main__.py` to be runnable with `python -m package`.
- Import cost matters for start-up time: heavy imports can be done lazily inside the function that needs them.
- A module is an **object**: you can inspect (`vars(mod)`), pass it around, and monkey-patch it in tests (`unittest.mock.patch`).

```python
import math, types
print(isinstance(math, types.ModuleType))  # True
print(math.__spec__.name, math.__name__)   # math math
print(__name__)                            # __main__   (when this code runs as a script)
```

---

# PART C: GOING FURTHER

## 13. Advanced Topics

**1. Pure functions and side effects**

A **pure function** depends only on its inputs and changes nothing outside. It is easy to test and reuse. Functions that print, change globals or modify their arguments have **side effects**; keep them few and obvious.

```python
def add_item_pure(items, x):
    return items + [x]               # returns a new list, the argument is untouched

def add_item_impure(items, x):
    items.append(x)                  # modifies the caller's list (a side effect)

a = [1]
print(add_item_pure(a, 2), a)        # [1, 2] [1]
```

**2. Early returns (guard clauses)**

```python
def divide(a, b):
    if b == 0:
        return None              # handle the special case first
    return a / b

print(divide(6, 3), divide(1, 0))    # 2.0 None
```

**3. Recursion limits**

```python
import sys
print(sys.getrecursionlimit())   # 1000 by default
```

For deep recursion, convert to a loop or use memoization.

**4. Type hints and annotations**

```python
def volume(l: float, b: float, h: float = 1.0) -> float:
    """Return the volume."""
    return l * b * h

print(volume(2, 3))              # 6.0
```

Hints document the code and help tools; Python does **not** enforce them.

**5. Closures**

An inner function that **remembers** variables of the outer function.

```python
def multiplier(n):
    def times(x):
        return x * n
    return times

double = multiplier(2)
triple = multiplier(3)
print(double(5), triple(5))      # 10 15
```

**6. Decorators**

A function that **wraps** another function to add behaviour.

```python
def shout(func):
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)
        return result.upper()
    return wrapper

@shout
def greet(name):
    return 'hello ' + name

print(greet('asha'))             # HELLO ASHA
```

`@shout` above `def greet` is the same as `greet = shout(greet)`.

**7. `functools`**

```python
from functools import lru_cache, partial

@lru_cache(maxsize=None)         # remembers results (memoization)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(50))                   # 12586269025  (instantly)

def power(base, exp):
    return base ** exp
square = partial(power, exp=2)   # fix one argument
print(square(7))                 # 49
```

**8. Inspecting a function**

```python
import inspect

def f(a, b=2, *args, c, **kw): ...
print(inspect.signature(f))      # (a, b=2, *args, c, **kw)
print(f.__name__)                # f
```

**9. A sentinel for "no value given"**

When `None` is itself a valid argument:

```python
_missing = object()

def get(d, key, default=_missing):
    if key in d:
        return d[key]
    if default is _missing:
        raise KeyError(key)
    return default

print(get({'a': None}, 'a'), get({}, 'b', default=0))    # None 0
```

**10. Always use `functools.wraps` in decorators**

Without it the wrapper hides the real name, docstring and signature.

```python
import functools

def plain(func):
    def wrapper(*a, **k):
        return func(*a, **k)
    return wrapper

def good(func):
    @functools.wraps(func)
    def wrapper(*a, **k):
        return func(*a, **k)
    return wrapper

@plain
def f1(): "doc one"
@good
def f2(): "doc two"

print(f1.__name__, f1.__doc__)       # wrapper None
print(f2.__name__, f2.__doc__)       # f2 doc two
print(f2.__wrapped__ is not None)    # True   wraps() also records the original function
```

**11. `singledispatch`: overloading by the type of the first argument**

```python
from functools import singledispatch

@singledispatch
def describe(x):
    return f'object {x!r}'

@describe.register
def _(x: int):
    return f'int {x}'

@describe.register(list)
def _(x):
    return f'list of {len(x)}'

print(describe(5), describe([1, 2]), describe('s'))   # int 5 list of 2 object 's'
```

**12. Context managers from generator functions**

```python
from contextlib import contextmanager

@contextmanager
def tag(name):
    print(f'<{name}>')
    try:
        yield
    finally:
        print(f'</{name}>')

with tag('b'):
    print('text')
# <b>
# text
# </b>
```

**13. Callable objects, `Callable` hints and `partial`**

```python
from collections.abc import Callable

class Adder:
    def __init__(self, n): self.n = n
    def __call__(self, x): return x + self.n    # instances behave like functions

def apply(f: Callable[[int], int], x: int) -> int:
    return f(x)

print(apply(Adder(10), 5), callable(Adder(1)))   # 15 True
```

**14. Python 3.10+ features**

- **Structural pattern matching** with `match`/`case` often replaces long `if/elif` chains in functions:

```python
def handle(cmd):
    match cmd.split():
        case ['go', direction]:
            return f'going {direction}'
        case ['quit' | 'exit']:
            return 'bye'
        case _:
            return 'unknown'

print(handle('go north'), handle('exit'), handle('dance'))   # going north bye unknown
```

- **Union types in hints** use `|`: `def parse(x: int | str) -> int | None: ...` (3.10+; on older versions write `Union[int, str]`).
- **`ParamSpec`** (3.10) lets decorators keep the wrapped function's signature for type checkers.
- Better error messages: "did you mean" hints for typos in names and attributes (3.10+), and the clearer `UnboundLocalError: cannot access local variable ...` text (3.11+).

**15. Async functions**

```python
import asyncio

async def fetch(n):
    await asyncio.sleep(0.01)         # stand-in for I/O
    return n * 2

async def main():
    print(await asyncio.gather(fetch(1), fetch(2), fetch(3)))   # [2, 4, 6]

asyncio.run(main())
```

Calling an `async def` returns a **coroutine object**; nothing runs until it is awaited or scheduled.

---

## 14. Mini Programs

**1. Volume with defaults**

```python
def volume(l=1, b=1, h=1):
    return l * b * h

print(volume(10, 5, 3), volume(10, 5), volume(10), volume())    # 150 50 10 1
```

**2. Prime check**

```python
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

print([n for n in range(1, 30) if is_prime(n)])
# [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
```

**3. Factorial and GCD**

```python
def fact(n):
    r = 1
    for i in range(2, n + 1):
        r *= i
    return r

def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

print(fact(5), gcd(12, 18))      # 120 6
```

**4. Palindrome**

```python
def is_palindrome(s):
    s = s.lower().replace(' ', '')
    return s == s[::-1]

print(is_palindrome('Never odd or even'))      # True
```

**5. Statistics returning several values**

```python
def stats(*nums):
    return min(nums), max(nums), sum(nums) / len(nums)

print(stats(4, 8, 6))            # (4, 8, 6.0)
```

**6. Temperature converter with a keyword-only option**

```python
def convert(temp, *, to='F'):
    if to == 'F':
        return temp * 9 / 5 + 32
    return (temp - 32) * 5 / 9

print(convert(100))              # 212.0
print(convert(212, to='C'))      # 100.0
```

**7. Flatten with a generator**

```python
def flatten(L):
    for x in L:
        if isinstance(x, list):
            yield from flatten(x)
        else:
            yield x

print(list(flatten([1, [2, [3, 4]], 5])))      # [1, 2, 3, 4, 5]
```

**8. Count calls with a global (and the better alternative)**

```python
calls = 0
def hello():
    global calls
    calls += 1
    return 'hi'

hello(); hello()
print(calls)                     # 2
```

**9. Menu-driven calculator with a dictionary of functions**

```python
def add(a, b): return a + b
def sub(a, b): return a - b
def mul(a, b): return a * b

ops = {'+': add, '-': sub, '*': mul}
print(ops['*'](6, 7))            # 42
```

**10. Using your own module**

```python
# mymath.py defines area(r)
import mymath
print(mymath.area(2))
```

**11. Compose functions**

```python
from functools import reduce

def compose(*funcs):
    return lambda x: reduce(lambda acc, f: f(acc), funcs, x)

inc = lambda x: x + 1
dbl = lambda x: x * 2
print(compose(inc, dbl)(5))              # 12    (5 + 1) * 2
```

**12. Timing decorator that keeps the function's name**

```python
import functools, time

def timed(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        t = time.perf_counter()
        result = func(*args, **kwargs)
        print(f'{func.__name__} took {time.perf_counter() - t:.4f}s')
        return result
    return wrapper

@timed
def work(n):
    """Sum squares."""
    return sum(i * i for i in range(n))

print(work(100000), work.__name__, work.__doc__)
# work took 0.00xxs   (time varies)
# 333328333350000 work Sum squares.
```

**13. Decorator with arguments (retry)**

```python
import functools

def retry(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except ValueError as e:
                    print(f'attempt {attempt} failed: {e}')
            raise RuntimeError('all attempts failed')
        return wrapper
    return decorator

calls = {'n': 0}

@retry(3)
def flaky():
    calls['n'] += 1
    if calls['n'] < 3:
        raise ValueError('boom')
    return 'ok'

print(flaky())
# attempt 1 failed: boom
# attempt 2 failed: boom
# ok
```

**14. Generator pipeline for a big file (constant memory)**

```python
def read_lines(lines):
    for line in lines:
        yield line.strip()

def non_empty(it):
    return (x for x in it if x)

def to_int(it):
    return (int(x) for x in it)

data = ['10\n', '\n', '20\n', '30\n']
print(sum(to_int(non_empty(read_lines(data)))))      # 60
```

**15. A running-total coroutine with `send`**

```python
def running_total():
    total = 0
    while True:
        value = yield total
        total += value

rt = running_total()
next(rt)
print(rt.send(5), rt.send(10), rt.send(-3))          # 5 15 12
```

---

## 15. Quick Cheat Sheet

```text
DEFINE      def name(params):            body ... return value        (no return → None)
CALL        name(args)                   name without () is just the function object
PARAMETER   in the definition            ARGUMENT   in the call

ARGUMENTS   positional   f(1, 2, 3)      matched by ORDER
            keyword      f(a=1, b=2)     matched by NAME, any order
            mixed        f(1, 2, c=3)    positional first, keyword after; each parameter ONCE
DEFAULTS    def f(a, b=1, c=2)           non-default parameters must come first
            never use a mutable default: use None and create inside

ZONES       def f( a, b, /, c, d, *, e, f ):
                   └ positional-only   └ normal   └ keyword-only
            /  → before it: positional only          *  → after it: keyword only
            def f(a, *)  is INVALID (a name must follow the bare *)

VARIABLE    *args → tuple       **kwargs → dict        f(*list)  f(**dict) to unpack
SCOPE       local (inside) · global (outside, needs `global` to assign) · nonlocal (outer function)
            lookup order: Local → Enclosing → Global → Built-in (LEGB)
GENERATOR   def g(): yield value        next(g)   list(g)   used once; lazy
BUILT-INS   len print type max min sum sorted range enumerate zip map filter any all abs round ...
MODULES     import m   import m as x   from m import a, b      __name__ == '__main__'
```

```text
INTERMEDIATE
  f(*seq, **mapping)             unpack at the call            first, *rest = seq
  closure: inner func + nonlocal   late binding: lambda i=i: i
  @decorator  ==  f = decorator(f);   use functools.wraps;   @lru_cache / @cache;   partial(f, x=1)
  generator: yield, yield from, send(), close();   (x for x in it) lazy;   iter(callable, sentinel)
  sentinel = object() when None is a valid argument
  python -m venv .venv;   from . import mod;   modules run once (sys.modules)
```

```text
ADVANCED
  def runs at run time: f.__defaults__  f.__kwdefaults__  f.__annotations__  f.__code__  f.__closure__
  binding: positional left-to-right -> keywords by name -> defaults -> *args/**kwargs -> else TypeError
  scope is fixed at compile time (UnboundLocalError);  LEGB;  locals() is a snapshot
  no tail-call optimisation;  sys.setrecursionlimit is a last resort
  singledispatch, contextmanager, ParamSpec, Callable[[int], int], __call__ objects
  match/case (3.10+),  X | Y in hints (3.10+),  async def / await returns a coroutine
  inspect.signature(f).bind(*a, **k) checks a call without running it
```

---

## 16. Common Mistakes

| Mistake                                              | Fix                                                        |
|------------------------------------------------------|------------------------------------------------------------|
| Definition and call names differ (`value`, `volume`, `volumne`) | use exactly the same name                         |
| Using `print` instead of `return`                    | `return` the value, print it where needed                  |
| Forgetting `return` (function gives `None`)          | add `return result`                                        |
| Calling `f` instead of `f()`                         | add the brackets                                           |
| Missing colon or indentation after `def`             | `def f(x):` and indent the body                            |
| Positional argument after a keyword argument         | positional first, keyword last                             |
| Passing the same parameter twice (`f(10, l=5)`)      | each parameter gets one value                              |
| Non-default parameter after a default one            | put defaults on the right                                  |
| Mutable default `def f(l=[])`                        | `def f(l=None): if l is None: l = []`                      |
| Believing `c, d` in `def f(a, b, /, c, d)` are positional-only | only `a, b` (before the `/`) are                 |
| `def f(a, b, c, d, *)`                               | a name must follow the bare `*`                            |
| Passing positional arguments to keyword-only parameters | name them: `f(5, 10, c=18, d=50)`                       |
| Positional-only parameters passed by name            | pass them by position                                      |
| Changing a global without `global`                   | declare `global x` (or better, pass and return values)     |
| Using a local variable outside its function          | return it, or define it at the right level                 |
| Naming variables `list`, `sum`, `max`, `str`, `input`| choose other names                                         |
| Recursion without a base case                        | add the stopping condition                                 |
| `return` inside a loop returning too early           | place it after the loop when you need all iterations       |
| Reusing a generator (second `list(g)` is empty)      | create a new generator                                     |
| `from module import *`                               | import only the names you need                             |
| Naming your file like a standard module (`random.py`)| rename it                                                  |

| Mistake                                              | Why / Fix                                                          |
|------------------------------------------------------|--------------------------------------------------------------------|
| `lambda: i` created in a loop                        | all share the last `i`; use `lambda i=i: i`                        |
| Decorator without `functools.wraps`                  | wrapper hides `__name__` and `__doc__`; add `@functools.wraps(func)` |
| Calling a generator function and expecting a list    | it returns a generator; use `list(g())` or loop over it            |
| Forgetting `next(g)` before `g.send(x)`              | `TypeError`: use `next(g)` first or `g.send(None)`                 |
| Editing a list/dict parameter                        | caller's object changes; copy it, or return a new one              |
| `from mod import *` in your own package              | hides origin of names and can shadow others; import names explicitly |

| Mistake                                              | Why / Fix                                                          |
|------------------------------------------------------|--------------------------------------------------------------------|
| Default `time.time()` / `datetime.now()`             | evaluated once at `def`; use `None` and compute inside             |
| `return` inside `finally`                            | swallows exceptions and overrides earlier returns                  |
| Circular imports (`a` imports `b`, `b` imports `a`)  | move one import into the function or restructure                   |
| Expecting `importlib.reload` to update old references | names bound earlier still point to the old objects                 |
| Deep recursion (e.g. 10,000 levels)                  | `RecursionError`; rewrite as a loop or use an explicit stack       |
| Decorating methods with a decorator that ignores `self` | accept `*args, **kwargs` and pass them all through                |
| Mutable object in `lru_cache` arguments              | arguments must be hashable (`TypeError: unhashable type`)          |

---

## 17. Practice Questions

Ten questions, grouped by level. Try each before opening the answer.

1. What is the difference between a parameter and an argument?
2. What does a function return if it has no `return` statement?
3. Which of these calls is valid for `def f(a, b=2, *, c):`? `f(1, 2, 3)`, `f(1, c=3)`, `f(a=1, b=2)`

4. Why does this print `[1, 1]` and how do you fix it?

```python
def add(x, bucket=[]):
    bucket.append(x)
    return bucket

add(1)
print(add(1))
```

5. What do `*args` and `**kwargs` contain inside the function?
6. What is printed?

```python
fs = [lambda: i for i in range(3)]
print([f() for f in fs])
```

7. What does `@decorator` mean, and why use `functools.wraps`?

8. Why does `count += 1` inside a function raise `UnboundLocalError` even though a global `count` exists?
9. What is the difference between `return` and `yield`, and what is printed?

```python
def g():
    yield 1
    return 'end'

it = g()
print(next(it))
try:
    next(it)
except StopIteration as e:
    print(e.value)
```

10. Why are keyword-only and positional-only parameters useful in an API? Give the signature of a function that has both.

<details>
<summary>Answers</summary>

1. A **parameter** is the name in the definition (`def f(x)`); an **argument** is the value passed in the call (`f(5)`).
2. `None`.
3. Only `f(1, c=3)`. `c` is keyword-only, so `f(1, 2, 3)` fails; `f(a=1, b=2)` is missing the required `c`.
4. `[1, 1]`. The default list is created once and shared. Fix: `def add(x, bucket=None): if bucket is None: bucket = []`.
5. `args` is a **tuple** of the extra positional arguments; `kwargs` is a **dict** of the extra keyword arguments.
6. `[2, 2, 2]`: the lambdas capture the variable `i`, not its value; use `lambda i=i: i` to get `[0, 1, 2]`.
7. `@decorator` above `def f` equals `f = decorator(f)`. `functools.wraps(func)` copies the original name, docstring and other metadata onto the wrapper.
8. Because the name is assigned in the function, Python decides **at compile time** that `count` is local; the read in `count += 1` happens before any local value exists. Declare `global count` (or better, pass and return values).
9. `return` ends the function; `yield` pauses it and can resume. Output: `1` then `end` (the return value is carried by `StopIteration`).
10. They make call sites clear and let you evolve the API. Example: `def request(url, /, method='GET', *, timeout=10)`: `url` cannot be named (so it can be renamed freely), `timeout` must be named (so call sites read clearly).

</details>

### Extra drills: predict the output


Predict the output first.

```python
# 1
def add(a, b=10):
    return a + b
print(add(5), add(5, 1), add(b=2, a=1))

# 2
def f(a, b, /, c):
    return a + b + c
print(f(1, 2, c=3))
print(f(a=1, b=2, c=3))

# 3
def g(*, x):
    return x
print(g(x=5))
print(g(5))

# 4
def f(l=[]):
    l.append(1)
    return l
f(); f()
print(f())

# 5
def f():
    pass
print(f())

# 6
x = 10
def f():
    x = 20
f()
print(x)

# 7
def f(*a, **k):
    print(a, k)
f(1, 2, x=3)

# 8
def sq(n):
    for i in range(n):
        yield i * i
print(list(sq(4)))

# 9
def f(a, b=2, *args):
    print(a, b, args)
f(1, 2, 3, 4)

# 10
def f(x):
    x.append(4)
L = [1, 2, 3]
f(L)
print(L)

# 11
def f(x):
    x = x + 1
n = 5
f(n)
print(n)

# 12
def f(a, b):
    return a, b
r = f(1, 2)
print(type(r), r)

# 13
count = 0
def inc():
    count += 1
inc()

# 14
def outer():
    n = 0
    def inner():
        nonlocal n
        n += 1
        return n
    return inner
c = outer()
c(); c()
print(c())

# 15
f = lambda x, y=2: x ** y
print(f(3), f(3, 3))

# 16
print(divmod(17, 5), pow(2, 5), round(2.5), round(3.5))

# 17
it = iter([1, 2])
next(it); next(it)
next(it)

# 18
def f(a, b, /, c, d, *, e):
    return a, b, c, d, e
print(f(1, 2, 3, d=4, e=5))
```

<details>
<summary>Answers</summary>

1. `15 6 3`
2. `6`, then `TypeError` (`a` and `b` are positional-only)
3. `5`, then `TypeError: g() takes 0 positional arguments but 1 was given`
4. `[1, 1, 1]` (the default list is shared between calls)
5. `None`
6. `10` (the `x` inside the function is a separate local variable)
7. `(1, 2) {'x': 3}`
8. `[0, 1, 4, 9]`
9. `1 2 (3, 4)`
10. `[1, 2, 3, 4]` (the list is mutated in place)
11. `5` (the integer is rebound only inside the function)
12. `<class 'tuple'> (1, 2)`
13. `UnboundLocalError` (`count` is treated as local because it is assigned)
14. `3`
15. `9 27`
16. `(3, 2) 32 2 4`
17. `StopIteration`
18. `(1, 2, 3, 4, 5)`

</details>

### Mini challenges

1. Write `volume(l=1, b=1, h=1)` and call it using positional, keyword and mixed arguments.
2. Write a function `power(base, exp=2)` and a keyword-only version `power(base, *, exp=2)`; compare how they are called.
3. Write a function with positional-only, normal and keyword-only parameters, and list which calls are valid.
4. Write `average(*nums)` that returns `0` for no arguments.
5. Write `describe(**info)` that prints each key and value in a table.
6. Write a recursive function for the nth Fibonacci number, then speed it up with `functools.lru_cache`.
7. Write a generator `primes()` that yields primes forever, and use `islice` to print the first 15.
8. Write a function `count_calls` using a closure (`nonlocal`) that counts how many times it has been called.
9. Create your own module `shapes.py` with `area_circle`, `area_rectangle` and a test block under `if __name__ == '__main__':`, then import it.
10. Use `map`, `filter` and `sorted` with a `lambda` to process a list of dictionaries (students and marks).
