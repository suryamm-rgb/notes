# Python Variables and Data Types
### Concepts explained step by step, from the basics to advanced

**Topics:** What is a program, Variables, Dynamic typing, Basic data types, Naming rules, Literals, Type conversion, Object identity, Mutability, Memory management, Type hints

---

## Table of Contents
1. [What is a Program?](#1-what-is-a-program)
2. [What is a Variable?](#2-what-is-a-variable)
3. [Multiple Assignments](#3-multiple-assignments)
4. [Statically Typed vs Dynamically Typed](#4-statically-typed-vs-dynamically-typed)
5. [Checking the Type: `type()`](#5-checking-the-type-type)
6. [Basic (Numeric) Data Types](#6-basic-numeric-data-types)
7. [Rules for Naming Variables (Identifiers)](#7-rules-for-naming-variables-identifiers)
8. [Literals](#8-literals)
9. [Type Conversion (Casting)](#9-type-conversion-casting)
10. [Identity, Interning & Mutability](#10-identity-interning--mutability)
11. [Deleting Variables, Reference Counting & Garbage Collection](#11-deleting-variables-reference-counting--garbage-collection)
12. [Input, Walrus Operator & Type Hints](#12-input-walrus-operator--type-hints)
13. [Quick Cheat Sheet](#13-quick-cheat-sheet)
14. [Practice Questions](#14-practice-questions)

---

## 1. What is a Program?

- A program is a **step-by-step procedure** for performing a particular task.
- It is a **set of instructions** that the computer can understand.
- A program is made of **data + instructions**.

```
Program = Data + Instructions
```

To work with data, we need a way to store it and refer to it. That is where **variables** come in.

---

## 2. What is a Variable?

- A variable is a **name given to data** so that we can use that name to access the data in our program.
- A variable **occupies memory**. It does not hold the data itself; it is a **reference** to the data stored in memory.

```python
length = 15
```

| Part | Meaning |
|------|---------|
| `length` | Variable (the name), created by declaration |
| `15` | Data (the value), given by initialization |
| `=` | Assignment operator |

> In Python, declaration and initialization happen together in one step: the variable is created when a value is first assigned to it.

### Variable holds a reference

```
length  ------>  [ 15 ]   (object in memory)
```

### Types of data

```python
length = 15         # int    (integer)
price  = 12.75      # float  (decimal)
name   = "John"     # str    (string)
```

### Names, objects and references

In Python a variable is a **name bound to an object**; it is not a box that contains a value. Assignment never copies the object, it only makes the name point to it.

```python
a = [1, 2, 3]
b = a              # b now refers to the SAME list
b.append(4)
print(a)           # [1, 2, 3, 4]  (change visible through both names)
print(a is b)      # True
```

Rebinding a name does not affect the object or other names:

```python
x = 10
y = x
x = 20             # x now points to a different object
print(x, y)        # 20 10
```

### Namespaces and scope

Names live in **namespaces** (dictionaries mapping names to objects). Lookup follows the **LEGB** rule: Local, Enclosing, Global, Built-in.

```python
count = 0                 # global

def increment():
    global count          # needed to rebind the global name
    count += 1

increment()
print(count)              # 1
print('count' in globals())   # True
```

```python
def outer():
    total = 0
    def inner():
        nonlocal total    # rebind a name from the enclosing function
        total += 5
    inner()
    return total

print(outer())            # 5
```

---

## 3. Multiple Assignments

### (a) Different values to different variables

```python
name, price, qty = 'soap', 12.75, 5
print(name, price, qty)      # soap 12.75 5
```

### (b) Same value using tuple-unpacking style

```python
a, b, c = 1, 1, 1
print(id(a), id(b), id(c))   # all three ids are the same
```

`id()` returns the memory address (identity) of the object in CPython. All three variables point to the **same object** `1`, because Python reuses small integers (see [section 10](#10-identity-interning--mutability)).

### (c) Chained assignment

```python
a = b = c = 1
print(a, b, c)               # 1 1 1
```

### Storing a list

```python
prices = [10, 7, 5, 6, 4]
print(prices)                # [10, 7, 5, 6, 4]
```

### Swapping two variables (bonus)

```python
x, y = 10, 20
x, y = y, x
print(x, y)     # 20 10
```

### Unpacking

The number of names must match the number of values, unless you use `*` to collect the rest.

```python
first, *middle, last = [1, 2, 3, 4, 5]
print(first, middle, last)   # 1 [2, 3, 4] 5

a, b = "hi"                  # any iterable can be unpacked
print(a, b)                  # h i

(p, q), r = (1, 2), 3        # nested unpacking
print(p, q, r)               # 1 2 3

_, value = ("ignore", 42)    # _ is a convention for "unused"
print(value)                 # 42
```

```python
try:
    a, b = 1, 2, 3
except ValueError as e:
    print(e)                 # too many values to unpack (expected 2)
```

### Chained assignment with mutable objects

`a = b = []` creates **one** list shared by both names, which is a classic bug.

```python
a = b = []
a.append(1)
print(b)                     # [1]  (same object)

c, d = [], []                # two separate lists
c.append(1)
print(d)                     # []
```

The right-hand side is fully evaluated before any name is bound, which is why the swap `x, y = y, x` works.

---

## 4. Statically Typed vs Dynamically Typed

### Statically typed languages
- The **data type must be declared** before using the variable.
- The type of a variable is fixed and cannot change.
- Examples: **C, C++, Java**

```c
int a = 15;
float b = 12.74;
```

### Dynamically typed languages
- You **do not need to declare the type** beforehand.
- The type is decided at **runtime**, based on the value assigned.
- The same variable can hold different types at different times.
- Examples: **Python, JavaScript**

```python
a = 144       # a is int
a = 12.75     # now a is float
a = "hello"   # now a is str
```

| Statically Typed | Dynamically Typed |
|------------------|-------------------|
| Type declared explicitly | Type inferred from value |
| Type cannot change | Type can change |
| Errors caught at compile time | Errors appear at runtime |
| C, C++, Java | Python, JavaScript |

> **Remember:** In Python, **everything is an object**. Even numbers, strings and functions are objects.

### Dynamic does not mean weak

Python is **dynamically typed** (types belong to objects, checked at runtime) and **strongly typed** (it does not silently convert unrelated types).

```python
x = 5
print(type(x))        # <class 'int'>
x = "five"            # the NAME is untyped; the OBJECT carries the type
print(type(x))        # <class 'str'>

try:
    print("5" + 5)
except TypeError as e:
    print(e)          # can only concatenate str (not "int") to str
```

### Duck typing

Python cares about what an object **can do**, not what class it is.

```python
def total_length(items):
    return sum(len(i) for i in items)    # works for any objects that support len()

print(total_length(["ab", [1, 2, 3], (4,)]))   # 6
```

Use `isinstance(obj, cls)` for explicit checks (it respects inheritance, unlike `type(obj) == cls`).

---

## 5. Checking the Type: `type()`

```python
a = 15
print(type(a))       # <class 'int'>

b = 15.45
print(type(b))       # <class 'float'>

c = 'John'
print(type(c))       # <class 'str'>

d = [10, 12, 13]
print(type(d))       # <class 'list'>
```

### `isinstance()`

```python
print(isinstance(15, int))              # True
print(isinstance(True, int))            # True  (bool is a subclass of int)
print(isinstance(15, (int, float)))     # True  (tuple = any of these)
print(type(True) == int)                # False (exact type is bool)
```

### Types are objects too

```python
print(type(int))             # <class 'type'>
print(type(type))            # <class 'type'>
print(int.__mro__)           # (<class 'int'>, <class 'object'>)
print(isinstance(10, object))  # True  (everything inherits from object)
```

---

## 6. Basic (Numeric) Data Types

| Type | Description | Example |
|------|-------------|---------|
| `int` | Whole numbers (any size) | `10`, `-5`, `0` |
| `float` | Decimal numbers | `12.75`, `-0.5` |
| `complex` | Real + imaginary part | `3 + 4j` |
| `bool` | Truth values | `True`, `False` |
| `str` | Text | `"hello"` |

```python
x = 10          # int
y = 3.14        # float
z = 2 + 5j      # complex
flag = True     # bool

print(type(z))       # <class 'complex'>
print(z.real)        # 2.0
print(z.imag)        # 5.0
```

> `bool` is a subtype of `int`: `True == 1` and `False == 0`.

### Numeric behaviour

```python
print(10 ** 30)              # 1000000000000000000000000000000  (int has unlimited size)
print(True + True)           # 2
print(1_000_000)             # 1000000  (underscores improve readability)

print(0.1 + 0.2)             # 0.30000000000000004
print(0.1 + 0.2 == 0.3)      # False  (binary floating-point rounding)

import math
print(math.isclose(0.1 + 0.2, 0.3))   # True
```

### Precision and size

```python
from decimal import Decimal
from fractions import Fraction
import sys

print(Decimal("0.1") + Decimal("0.2"))   # 0.3
print(Fraction(1, 3) + Fraction(1, 6))   # 1/2
print(sys.float_info.max)                # 1.7976931348623157e+308
print(float("inf"), float("-inf"))       # inf -inf
print(float("nan") == float("nan"))      # False  (nan is never equal to itself)
print(sys.getsizeof(1))                  # 28  (an int is a full object, size varies by build)
```

---

## 7. Rules for Naming Variables (Identifiers)

1. Should be **meaningful**.
2. Can contain only **letters, digits and underscore** (alphanumeric + `_`).
3. Must **start with a letter or underscore** (not a digit).
4. Must **not be a keyword** (reserved word).
5. Are **case-sensitive**.
6. Cannot contain **spaces or special characters** such as `-`, `@`, `$`.

### Meaningful names

```python
prod_id = 154
price = 23.45
cust_city = 'new york'
```

### Alphanumeric and underscore only

```python
a1 = 10                    # valid
cust_name = 'james'        # valid
# cust-name = 'james'      # invalid (hyphen is treated as minus)
# cust name = 'james'      # invalid (space not allowed)
```

### Must start with a letter or underscore

```python
address1 = 'delhi'         # valid
_address = 'delhi'         # valid
# 1address = 'delhi'       # invalid (starts with a digit)
```

### Must not be a keyword

**Keywords** (reserved words) have a special meaning in Python, so we cannot use them as variable names.

```python
price = 19         # valid
# if = 20          # invalid (if is a keyword)
# None = 'delhi'   # invalid (None is a keyword)
# False = 'yes'    # invalid (False is a keyword)
false = 'yes'      # valid (lowercase 'false' is NOT a keyword)
```

To see all keywords:

```python
import keyword
print(keyword.kwlist)
print(keyword.iskeyword('if'))      # True
print(keyword.iskeyword('false'))   # False
```

Some common keywords: `if`, `else`, `elif`, `for`, `while`, `def`, `class`, `return`, `import`, `True`, `False`, `None`, `and`, `or`, `not`, `in`, `is`, `try`, `except`.

### Python is case-sensitive

```python
price = 18
Price = 50
PRICE = 199.99
# three different variables
print(price, Price, PRICE)    # 18 50 199.99
```

> **Note:** Use `=` for assignment. `==` is the comparison operator.

### Naming conventions (PEP 8)

| Kind | Convention | Example |
|------|-----------|---------|
| Variables, functions, methods | `snake_case` | `cust_name`, `get_total()` |
| Constants (by convention) | `UPPER_CASE` | `PI = 3.14`, `MAX_RETRIES = 3` |
| Classes | `PascalCase` | `CustomerAccount` |
| Modules / packages | short `lowercase` | `utils`, `mypackage` |
| "Internal use" name | single leading underscore | `_helper` |
| Avoid keyword clash | trailing underscore | `class_`, `type_` |
| Name mangling (in classes) | double leading underscore | `__secret` |
| Special "dunder" names | double both sides (reserved for Python) | `__init__`, `__name__` |

Other tips:
- Avoid single letters `l`, `O`, `I` (they look like `1` and `0`).
- Do not shadow built-ins such as `list`, `str`, `sum`, `max`, `id`, `type`:

```python
list = [1, 2, 3]            # legal but harmful: hides the built-in list()
# list("abc")               # TypeError: 'list' object is not callable
del list                    # removes the shadowing name; built-in list is visible again
print(list("abc"))          # ['a', 'b', 'c']
```

- Python has **no real constants**: `UPPER_CASE` is only a convention that tells others not to reassign it.

### Unicode identifiers and soft keywords

```python
café = 5               # valid: identifiers may contain Unicode letters
π = 3.14159
print(café, π)         # 5 3.14159
```

- Identifiers are normalised with NFKC, so visually similar characters can map to the same name; keep names ASCII in shared code.
- **Soft keywords** (`match`, `case`, `_`, and `type` in 3.12+) are keywords only in specific contexts, so they can still be used as variable names.
- `__name__`, `__file__` and similar module-level dunder names are created by Python.

---

## 8. Literals

A **literal** is a fixed value written directly in the code.

| Literal Type | Example |
|--------------|---------|
| Integer | `10`, `-3`, `0b101` (binary), `0o17` (octal), `0xFF` (hex) |
| Float | `12.75`, `1.5e3` |
| Complex | `3 + 4j` |
| String | `'hello'`, `"world"`, `'''multi-line'''` |
| Boolean | `True`, `False` |
| Special | `None` |
| Collection | `[1, 2]`, `(1, 2)`, `{1, 2}`, `{'a': 1}` |

```python
age = 25            # 25 is an integer literal
name = "Asha"       # "Asha" is a string literal
```

### Seeing literal values

```python
print(0b101, 0o17, 0xFF)     # 5 15 255
print(1.5e3)                 # 1500.0
print(type(None))            # <class 'NoneType'>
print(type((1,)), type((1))) # <class 'tuple'> <class 'int'>  (a one-item tuple needs the comma)
print(type({}), type({1}))   # <class 'dict'> <class 'set'>   ({} is an empty dict, not a set)
```

```python
text = """line one
line two"""
print(text)
# line one
# line two

print(r"C:\new\table")       # C:\new\table  (raw string: backslashes kept)
print(f"{age} years old")    # 25 years old  (f-string, uses 'age' defined above)
```

### `None` is a singleton

```python
x = None
print(x is None)             # True  (use 'is' to test for None, not ==)
print(bool(None))            # False
print(None is None)          # True  (there is exactly one None object)
```

---

## 9. Type Conversion (Casting)

Converting a value from one data type to another.

### Implicit conversion (done automatically by Python)

```python
a = 10        # int
b = 2.5       # float
c = a + b     # int is converted to float automatically
print(c, type(c))   # 12.5 <class 'float'>
```

### Explicit conversion (done by the programmer)

| Function | Converts to |
|----------|-------------|
| `int()` | integer |
| `float()` | float |
| `str()` | string |
| `bool()` | boolean |
| `complex()` | complex |

```python
print(int(12.9))        # 12  (decimal part is dropped, not rounded)
print(float(5))         # 5.0
print(str(100) + "%")   # 100%
print(int("25") + 5)    # 30
print(bool(0))          # False
print(bool("hi"))       # True
```

> `int("abc")` raises a `ValueError` because it is not a valid number.

### Rules and surprises

```python
print(int(-3.99))             # -3   (truncates toward zero)
print(round(2.5), round(3.5)) # 2 4  (banker's rounding: ties go to the even number)
print(int("  42 "))           # 42   (surrounding whitespace is allowed)
# int("12.5")                 # ValueError (use int(float("12.5")))
print(int(float("12.5")))     # 12
print(int("ff", 16), int("101", 2))   # 255 5  (string in a given base)
print(bin(5), oct(8), hex(255))       # 0b101 0o10 0xff
print(complex("1+2j"))        # (1+2j)
```

**Truthiness** with `bool()`: these are **falsy**: `0`, `0.0`, `0j`, `""`, `[]`, `()`, `{}`, `set()`, `None`, `False`. Everything else is truthy.

```python
print(bool("False"))          # True  (non-empty string!)
print(bool([]), bool([0]))    # False True
print(int(True), int(False))  # 1 0
```

Implicit promotion order: `bool` -> `int` -> `float` -> `complex`.

```python
print(True + 1.5)             # 2.5
print(type(1 + 2j + 1.5))     # <class 'complex'>
```

### Safe conversion and custom types

```python
def to_int(text, default=None):
    try:
        return int(text)
    except (ValueError, TypeError):
        return default

print(to_int("25"))       # 25
print(to_int("abc", 0))   # 0
print(to_int(None, -1))   # -1
```

- `str(obj)` calls `obj.__str__()`, `int(obj)` calls `obj.__int__()` (or `__index__`), and `bool(obj)` uses `__bool__` or `__len__`. Your own classes can define these.
- Converting between `str` and `bytes` needs an encoding: `"é".encode("utf-8")` gives `b'\xc3\xa9'`.

---

## 10. Identity, Interning & Mutability

### `id()`, `is` and `==`

- `id(obj)` returns a unique integer identity for the object during its lifetime (in CPython it is the memory address).
- `is` compares **identity** (same object); `==` compares **value** (equal contents).

```python
a = [1, 2]
b = [1, 2]
c = a
print(a == b)            # True   (equal values)
print(a is b)            # False  (different objects)
print(a is c)            # True
print(id(a) == id(c))    # True
```

### Small-integer caching

CPython pre-creates the integers **-5 to 256**, so every use of them is the same object.

```python
a = 256
b = 256
print(a is b)            # True

x = int("257")
y = int("257")
print(x is y)            # False  (outside the cache, built at runtime)
print(x == y)            # True
```

> Never rely on `is` for numbers or strings. Use `==`. Use `is` only for singletons: `None`, `True`, `False`.

### String interning

CPython may reuse identical strings, mainly identifier-like literals. You can force it with `sys.intern`.

```python
import sys
s1 = sys.intern("hello world")
s2 = sys.intern("hello world")
print(s1 is s2)          # True
```

### Mutable vs immutable

| Immutable (cannot change in place) | Mutable (can change in place) |
|------------------------------------|-------------------------------|
| `int`, `float`, `complex`, `bool` | `list` |
| `str`, `bytes` | `dict` |
| `tuple`, `frozenset` | `set`, `bytearray` |
| `None` | most user-defined class instances |

```python
s = "abc"
# s[0] = "x"            # TypeError: 'str' object does not support item assignment
old_id = id(s)
s += "d"                # creates a NEW string and rebinds s
print(id(s) == old_id)  # False

nums = [1, 2]
old_id = id(nums)
nums += [3]             # modifies the same list in place
print(id(nums) == old_id)   # True
print(nums)             # [1, 2, 3]
```

Immutable objects are **hashable** (can be dict keys or set members); mutable ones are not.

```python
d = {(1, 2): "tuple key ok"}
print(d[(1, 2)])        # tuple key ok
# {[1, 2]: "x"}         # TypeError: unhashable type: 'list'
```

### Aliasing, copying and function arguments

Python passes **object references** ("pass by assignment"). Mutating a mutable argument is visible to the caller; rebinding is not.

```python
def modify(lst):
    lst.append(99)       # mutates the caller's list
    lst = [0]            # rebinds the local name only

data = [1]
modify(data)
print(data)              # [1, 99]
```

Copies:

```python
import copy

orig = [[1], [2]]
alias = orig                     # same object
shallow = orig.copy()            # new outer list, SAME inner lists
deep = copy.deepcopy(orig)       # fully independent

orig[0].append(9)
print(alias)                     # [[1, 9], [2]]
print(shallow)                   # [[1, 9], [2]]  (inner list is shared)
print(deep)                      # [[1], [2]]
```

An immutable container can still hold a mutable item:

```python
t = (1, [2])
t[1].append(3)
print(t)                         # (1, [2, 3])
```

Mutable default arguments are created **once**, a common trap:

```python
def add_item(item, bucket=[]):
    bucket.append(item)
    return bucket

print(add_item(1))    # [1]
print(add_item(2))    # [1, 2]   <- surprise: same default list reused

def add_item_safe(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket

print(add_item_safe(1))   # [1]
print(add_item_safe(2))   # [2]
```

---

## 11. Deleting Variables, Reference Counting & Garbage Collection

### Deleting a variable

```python
x = 10
del x       # x no longer exists
```

### What `del` really does

`del name` removes the **name**, not necessarily the object. The object is freed only when nothing else refers to it.

```python
a = [1, 2, 3]
b = a
del a                    # removes the name 'a' only
print(b)                 # [1, 2, 3]  (object still alive through b)

try:
    print(a)
except NameError as e:
    print(e)             # name 'a' is not defined
```

`del` also works on list items, slices and dict keys:

```python
nums = [10, 20, 30, 40]
del nums[0]
print(nums)              # [20, 30, 40]
del nums[1:]
print(nums)              # [20]

d = {"a": 1, "b": 2}
del d["a"]
print(d)                 # {'b': 2}
```

### Reference counting and the garbage collector

- CPython keeps a **reference count** on every object; at zero the memory is freed immediately.
- A separate **cyclic garbage collector** (`gc` module) finds objects that reference each other but are unreachable.

```python
import sys, gc

x = []
print(sys.getrefcount(x))   # 2  (the name x + the temporary argument)
y = x
print(sys.getrefcount(x))   # 3
del y
print(sys.getrefcount(x))   # 2
```

```python
import gc

class Node:
    def __init__(self):
        self.other = None

n1, n2 = Node(), Node()
n1.other, n2.other = n2, n1     # reference cycle: counts never reach zero by themselves
del n1, n2
print(gc.collect() >= 0)        # True  (the collector reclaims the cycle; returns count found)
```

Weak references do not increase the count:

```python
import weakref

class Thing:
    pass

t = Thing()
r = weakref.ref(t)
print(r() is t)     # True
del t
print(r())          # None  (object was freed)
```

---

## 12. Input, Walrus Operator & Type Hints

### Taking input (always returns a string)

```python
name = input("Enter name: ")
age = int(input("Enter age: "))
print(name, age)
```

### The walrus operator `:=` (Python 3.8+)

An **assignment expression**: assigns and returns the value in one expression.

```python
data = [1, 2, 3, 4, 5]
if (n := len(data)) > 3:
    print(f"list is long ({n} items)")     # list is long (5 items)

# Typical use: avoid computing twice
values = [y for x in range(5) if (y := x * x) > 3]
print(values)                              # [4, 9, 16]
```

```python
# while loop with the walrus (typical for reading chunks or lines)
queue = ["a", "b", "c"]
while (item := queue.pop(0) if queue else None) is not None:
    print(item)        # a  b  c  (one per line)
```

> Plain `x := 5` as a statement is not allowed; wrap it in parentheses: `(x := 5)`.

### Type hints (annotations)

Annotations document the expected types. Python **does not enforce them at runtime**; tools like `mypy` and IDEs use them.

```python
age: int = 25
name: str = "Asha"
prices: list[float] = [9.99, 12.5]        # list[float] needs Python 3.9+
scores: dict[str, int] = {"a": 1}

def greet(user: str, times: int = 1) -> str:
    return (f"Hello {user}! ") * times

print(greet("Ravi", 2))                   # Hello Ravi! Hello Ravi!

age = "not an int"                        # no error at runtime, but mypy would warn
print(age)                                # not an int
```

```python
from typing import Optional, Final

nickname: Optional[str] = None            # str or None  (3.10+: str | None)
MAX_USERS: Final = 100                    # tells type checkers: do not reassign

print(__annotations__)   # {'age': <class 'int'>, 'name': <class 'str'>, ...}
```

- A bare annotation `count: int` declares the type **without** creating the variable (using it raises `NameError`).
- `typing.Final` and `UPPER_CASE` are conventions checked only by tools, not by the interpreter.

---

## 13. Quick Cheat Sheet

| Topic | Key point |
|-------|-----------|
| Program | Data + instructions |
| Variable | A **name bound to an object** (a reference), not a box holding a value |
| Assignment | `x = 5`; multiple: `a, b = 1, 2`; chained: `a = b = 1`; swap: `a, b = b, a` |
| Typing | Dynamic and strong; the object has the type, the name does not |
| Check type | `type(x)`, `isinstance(x, int)` |
| Core types | `int`, `float`, `complex`, `bool`, `str` (`bool` is a subtype of `int`) |
| Naming | Letters/digits/`_`, no leading digit, not a keyword, case-sensitive |
| PEP 8 | `snake_case` vars, `UPPER_CASE` constants, `PascalCase` classes |
| Identity | `id(x)`, `is` (same object) vs `==` (equal value) |
| Small ints | -5 to 256 are cached in CPython |
| Mutability | Immutable: `int`, `float`, `str`, `tuple`, `frozenset`; mutable: `list`, `dict`, `set` |
| Delete | `del name` removes the name; the object dies when its ref count hits 0 |
| Conversion | `int()` truncates; `round()` uses banker's rounding; `bool("False")` is `True` |
| Walrus | `(n := len(x)) > 3` assigns inside an expression |
| Type hints | `x: int = 5`; not enforced at runtime |
| Input | `input()` always returns `str` |

---

## 14. Practice Questions

1. What is the difference between a variable in Python and a variable in C?
2. Predict the output:
   ```python
   a = [1, 2]
   b = a
   b.append(3)
   print(a)
   ```
3. Which of these are invalid variable names and why: `2nd_place`, `_total`, `my-var`, `class`, `False`, `false`, `Total`?
4. What does `int(-7.9)` return? What does `round(2.5)` return?
5. Why does `0.1 + 0.2 == 0.3` return `False`, and how do you compare floats safely?
6. What is the difference between `is` and `==`? Why is `x is y` unreliable for large integers?
7. Which are mutable: `str`, `list`, `tuple`, `dict`, `set`, `int`?
8. What does `del a` do when `a` and `b` refer to the same list?
9. What is printed?
   ```python
   a = b = []
   a.append(1)
   print(b)
   ```
10. What does `if (n := len(items)) > 3:` do, and what is the type-hint equivalent of "a string that may be `None`"?

<details>
<summary>Answers</summary>

1. In C a variable is a typed memory box that holds the value; in Python a variable is an untyped **name** that refers to an object, and the object carries the type.
2. `[1, 2, 3]`. `b` and `a` are the same list.
3. `2nd_place` (starts with a digit), `my-var` (hyphen), `class` (keyword), `False` (keyword). `_total`, `false` and `Total` are valid.
4. `-7` (truncation toward zero); `2` (banker's rounding rounds ties to the even number).
5. Binary floating-point cannot store 0.1 and 0.2 exactly, so the sum is `0.30000000000000004`. Use `math.isclose(a, b)` or the `decimal` module.
6. `==` compares values, `is` compares identity (same object). CPython caches only small ints (-5 to 256), so equal large ints created at runtime are different objects.
7. Mutable: `list`, `dict`, `set`. Immutable: `str`, `tuple`, `int`.
8. It removes only the name `a`; the list survives because `b` still refers to it.
9. `[1]`, because both names point to the same single list.
10. It assigns `len(items)` to `n` and tests it in one expression (walrus operator, Python 3.8+). The hint is `Optional[str]` (or `str | None` in Python 3.10+).

</details>
