# Python Data Types
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Classification of Data Types](#1-classification-of-data-types)
2. [`int` (Integer)](#2-int-integer)
3. [`float` (Floating-Point)](#3-float-floating-point)
4. [`bool` (Boolean)](#4-bool-boolean)
5. [`complex`](#5-complex)
6. [`None`, `bytes` and `bytearray`](#6-none-bytes-and-bytearray)
7. [Sequence Types (`list`, `tuple`, `str`)](#7-sequence-types-list-tuple-str)
8. [Set Type](#8-set-type)
9. [Dictionary Type](#9-dictionary-type)
10. [Mutable vs Immutable](#10-mutable-vs-immutable)
11. [Inspecting and Converting Types](#11-inspecting-and-converting-types)
12. [Summary Table of All Data Types](#12-summary-table-of-all-data-types)
13. [Quick Cheat Sheet](#13-quick-cheat-sheet)
14. [Practice Questions](#14-practice-questions)

---

## 1. Classification of Data Types

| Category | Types | Example |
|----------|-------|---------|
| **Numeric** | `int`, `float`, `bool`, `complex` | `10`, `10.4`, `True`, `7 + 9j` |
| **Sequence** | `list`, `tuple`, `str` | `[1,2,3]`, `(3,4,5)`, `'surya'` |
| **Set** | `set` | `{2,3,4,5}` |
| **Mapping (Dictionary)** | `dict` | `{'name': 'john', 'roll': 125}` |

- **Numeric types** store **a single value**, not a collection of values.
- **Sequence, set and dictionary types** store a **collection of values**.

```python
x = 10
print(type(x))     # <class 'int'>
```

A quick look at each category:

```python
# Numeric
x = 10          # int     -> integer value
y = 10.4        # float   -> floating-point value
z = True        # bool    -> True or False
c = 7 + 9j      # complex -> real + imaginary part

# Sequence: a collection of values that are index based (positions start from 0)
l = [1, 2, 3, 4]       # list   -> mutable
k = (3, 4, 5, 6)       # tuple  -> immutable
a = 'surya'            # string -> collection of characters (immutable)

# Set: no index, unordered, only unique values
s = {2, 3, 4, 5, 3, 2}
print(s)               # {2, 3, 4, 5}  (duplicates removed)

# Dictionary: (key, value) pairs
d = {'name': 'john', 'roll': 125, 'dept': 'cse'}
print(d['name'])       # john
```

> Keys of a dictionary must be written as valid values (usually strings in quotes). `{name: 'john'}` without quotes would make Python look for a variable called `name`.

Python is **dynamically typed**: a variable has no fixed type, the **object** it refers to has one. Declaration is not needed; creating the variable and giving it a value happen together.

```python
x = 10
print(type(x))     # <class 'int'>
x = "ten"          # same name, now refers to a str object
print(type(x))     # <class 'str'>
```

Other built-in types you will meet, beyond the four categories above:

| Type | Example | Notes |
|------|---------|-------|
| `NoneType` | `None` | the "no value" object |
| `bytes` / `bytearray` | `b'abc'` | raw binary data |
| `frozenset` | `frozenset({1, 2})` | immutable set |
| `range` | `range(5)` | lazy sequence of integers |

- **Everything in Python is an object**, including numbers, functions and classes. Every object has an **identity** (`id()`), a **type** (`type()`) and a **value**.
- `type` itself is a class, so `type(int)` is `<class 'type'>`.
- All types inherit from `object`; `bool` inherits from `int`.

```python
print(type(int))                 # <class 'type'>
print(isinstance(5, object))     # True
print(int.__mro__)               # (<class 'int'>, <class 'object'>)
print(bool.__mro__)              # (<class 'bool'>, <class 'int'>, <class 'object'>)
```

---

## 2. `int` (Integer)

- Whole numbers **without a decimal point**.
- Supports **positive and negative** values.

```python
x = 101
y = 101
z = -198
```

### Different number systems

```python
print(0b1010)     # binary  -> 10
print(0o17)       # octal   -> 15
print(0xFF)       # hex     -> 255
```

### `int` is immutable
The value of an int object **cannot be changed**. When we assign a new value, Python creates a **new object** and the variable points to it.

```python
x = 101
print(id(x))      # e.g. 140234...
x = 102
print(id(x))      # different id -> a new object was created
```

### Flexible data size
Python integers have **no fixed size limit**. The memory used grows with the size of the number (unlike C or Java, where `int` is fixed at 4 bytes).

```python
import sys

x = 101
y = 12345678901234567890       # a very large number

print(x)                       # 101
print(y)                       # 12345678901234567890
print(sys.getsizeof(x))        # 28 bytes
print(sys.getsizeof(y))        # 36 bytes (bigger number, more memory)
```

> Exact byte values depend on the Python version and system (the values above are for 64-bit CPython). `sys.getsizeof()` returns the size of an object in **bytes**.

### Integer operators

```python
print(7 / 2)       # 3.5   (true division always gives a float)
print(7 // 2)      # 3     (floor division)
print(-7 // 2)     # -4    (floor rounds toward negative infinity)
print(7 % 2)       # 1
print(-7 % 2)      # 1     (result takes the sign of the divisor)
print(2 ** 10)     # 1024
print(divmod(7, 2))  # (3, 1)
```

### Summary: `int`
- Created by assignment (no separate declaration)
- Positive and negative values
- Flexible data size (unlimited range)
- Memory size grows with the value
- Immutable

### Arbitrary precision

```python
print(2 ** 100)            # 1267650600228229401496703205376
print((2 ** 100).bit_length())   # 101
```

There is no overflow in Python integers. (Since Python 3.11, converting an int with more than 4300 digits to or from a `str` raises `ValueError` by default, to guard against denial-of-service. Change it with `sys.set_int_max_str_digits()`.)

### Small-integer caching (implementation detail)
CPython pre-creates the integers **-5 to 256**, so they are shared objects. Never rely on this; use `==` to compare values, not `is`.

```python
a = int('256'); b = int('256')
print(a is b)      # True   (cached)
a = int('1000'); b = int('1000')
print(a is b)      # False  (two separate objects)
print(a == b)      # True
```

### Useful conversions

```python
print(int('1010', 2))     # 10   (parse a string in base 2)
print(int(3.9))           # 3    (truncates toward zero)
print(int(-3.9))          # -3
print(bin(10), oct(10), hex(255))   # 0b1010 0o12 0xff
```

---

## 3. `float` (Floating-Point)

- Numbers **with a decimal point**.
- Used for fractional or real numbers.

```python
a = 29.56
b = 0.0774
print(type(a))     # <class 'float'>
```

- Python floats are 64-bit (double precision): `sys.getsizeof(a)` gives 24 bytes.

### Floating-point (scientific) representation

A float can also be written in **exponent form** using `E` (or `e`), meaning "times 10 to the power".

**Example 1: large number**

```
12500 = 125 x 100
      = 125 x 10^2
      = 125E2
```

```python
a = 125E2
print(a)       # 12500.0
```

**Example 2: decimal number**

```
23.45 = 2345 / 100
      = 2345 / 10^2
      = 2345 x 10^-2
      = 2345E-2
```

```python
b = 2345E-2
print(b)       # 23.45
```

| Normal form | Scientific form |
|-------------|-----------------|
| `12500.0` | `125E2` or `1.25e4` |
| `23.45` | `2345E-2` or `2.345e1` |
| `0.00052` | `5.2e-4` |

### Precision problem (important)

```python
print(0.1 + 0.2)           # 0.30000000000000004
print(0.1 + 0.2 == 0.3)    # False
```

Floats are stored in **binary**, so some decimals (like 0.1) cannot be represented exactly. Never compare floats with `==`; compare with a tolerance.

```python
import math

print(math.isclose(0.1 + 0.2, 0.3))    # True
print(round(0.1 + 0.2, 2))             # 0.3
```

### Rounding

```python
print(round(2.5))      # 2   (banker's rounding: ties go to the even number)
print(round(3.5))      # 4
print(round(3.14159, 2))   # 3.14
```

### `decimal` for exact decimal arithmetic (e.g. money)

```python
from decimal import Decimal

print(Decimal('0.1') + Decimal('0.2'))                    # 0.3
print(Decimal('0.1') + Decimal('0.2') == Decimal('0.3'))  # True
print(Decimal(0.1))   # 0.1000000000000000055511151231257827021181583404541015625
```

Always build a `Decimal` from a **string**, not from a float, otherwise you copy the float's error.

### `fractions` for exact rational numbers

```python
from fractions import Fraction

print(Fraction(1, 3) + Fraction(1, 6))   # 1/2
print(Fraction('0.25'))                  # 1/4
```

### Special float values

```python
inf = float('inf')
nan = float('nan')

print(inf > 10 ** 308)     # True
print(nan == nan)          # False  (NaN is not equal to anything, even itself)

import math
print(math.isnan(nan))     # True
print(1e308 * 10)          # inf    (float overflow gives inf, no exception)
```

### Float limits

```python
import sys
print(sys.float_info.max)      # 1.7976931348623157e+308
print(sys.float_info.epsilon)  # 2.220446049250313e-16
```

---

## 4. `bool` (Boolean)

- Has only **two values**: `True` and `False`.

```python
x = True
y = False
print(x)            # True
```

### Case-sensitive: first letter must be capital

```python
z = true     # wrong -> NameError: name 'true' is not defined
z = false    # wrong -> NameError: name 'false' is not defined
```

### Used in conditions
Boolean values come from comparison and logical operations, and are used in `if`, `while` and so on.

```python
a = 10
b = 5
print(a + b)     # 15
print(a > b)     # True
print(a == b)    # False

if a > b:
    print("a is greater")    # a is greater
```

### Integral values
`bool` is a **subclass of `int`**, so it has integer values:

| Boolean | Integer value |
|---------|---------------|
| `True` | `1` |
| `False` | `0` |

```python
x = True
y = False
print(x, y)         # True False
print(int(x))       # 1
print(int(y))       # 0
print(True + True)  # 2
```

### Truthy and Falsy values

| Falsy (treated as `False`) | Truthy (treated as `True`) |
|----------------------------|----------------------------|
| `0`, `0.0`, `0j` | any non-zero number |
| `''` (empty string) | any non-empty string |
| `[]`, `()`, `{}`, `set()` | non-empty collections |
| `None` | most other objects |

```python
print(bool(0))        # False
print(bool("hi"))     # True
print(bool([]))       # False
print(bool("False"))  # True  (a non-empty string is truthy, whatever it says)
```

```python
print(isinstance(True, int))     # True
print(issubclass(bool, int))     # True
print(True == 1)               # True   (equal values)
print(sum([True, False, True]))  # 2   (handy for counting matches)

d = {True: 'a'}
d[1] = 'b'                       # 1 and True are the same dict key
print(d)                         # {True: 'b'}
```

- `bool` cannot be subclassed (`class X(bool)` raises `TypeError`); `True` and `False` are the only two instances.
- Custom classes control truthiness with `__bool__` (or `__len__` if `__bool__` is missing).

---

## 5. `complex`

### Mathematics refresher

A complex number has the form:

```
a + ib
```

- `a` = **real** part
- `b` = **imaginary** part
- `i` = square root of -1 (the imaginary unit)

**Example:** 5 + √-9

```
5 + √-9
= 5 + √(-1 x 9)
= 5 + √-1 x √9
= 5 + i x 3
= 5 + 3i
```

### Complex numbers in Python

Python uses **`j`** instead of `i`, and the form is **`a + bj`** (the number comes before `j`).

```python
c = 7 + 9j          # correct
c = 7 + i9          # wrong
```

```python
c = 5 + 3j
print(c)             # (5+3j)
print(type(c))       # <class 'complex'>
print(c.real)        # 5.0
print(c.imag)        # 3.0
```

```python
c = 5 + 3j
print(c.conjugate()) # (5-3j)
print(abs(c))        # 5.830951894845301 (magnitude = sqrt(5**2 + 3**2))
```

Using the `complex()` function:

```python
c = complex(5, 3)    # (5+3j)
```

Arithmetic:

```python
a = 2 + 3j
b = 1 + 2j
print(a + b)     # (3+5j)
print(a * b)     # (-4+7j)
```

> Complex numbers are used in engineering, signal processing and scientific computing.

```python
import cmath

print(1j ** 2)                    # (-1+0j)
print(cmath.sqrt(-9))             # 3j
print(cmath.polar(1j))            # (1.0, 1.5707963267948966)
print(complex('3+4j'))            # (3+4j)  (no spaces allowed inside the string)

# math.sqrt(-9) raises ValueError; cmath works with complex results
# 1+2j < 3+4j raises TypeError: complex numbers cannot be ordered
```

- `real` and `imag` are always floats; complex numbers support `==` but not `<` or `>`.

---

## 6. `None`, `bytes` and `bytearray`

### `None`

`None` represents **"no value"**. It is the only value of type `NoneType`.

```python
result = None
print(result)           # None
print(type(result))     # <class 'NoneType'>
```

- Functions that do not `return` anything give back `None`.
- `None` is falsy.
- Compare with **`is`**, not `==`, because there is only one `None` object.

```python
def greet():
    print("hi")

r = greet()          # hi
print(r)             # None
print(r is None)     # True
print(bool(None))    # False
```

### `bytes` and `bytearray`: binary data

```python
b = b'abc'                 # bytes literal (immutable)
print(b)                   # b'abc'
print(b[0])                # 97   (indexing gives an int, not a character)
print(list(b))             # [97, 98, 99]

ba = bytearray(b'abc')     # mutable version
ba[0] = 65
print(ba)                  # bytearray(b'Abc')
```

```python
text = "héllo"
data = text.encode('utf-8')     # str -> bytes
print(data)                     # b'h\xc3\xa9llo'
print(len(text), len(data))     # 5 6
print(data.decode('utf-8'))     # héllo
```

- `str` holds **Unicode text**; `bytes` holds **raw bytes**. Convert between them with `encode()` / `decode()` and an encoding.
- `b'a' + 'a'` raises `TypeError`: bytes and str never mix implicitly.
- `None` is a singleton: `None is None` is always `True`, and it is a common default for optional arguments.

```python
def add_item(item, bucket=None):
    if bucket is None:       # avoids the shared mutable-default bug
        bucket = []
    bucket.append(item)
    return bucket
```

---

## 7. Sequence Types (`list`, `tuple`, `str`)

| Feature | `list` | `tuple` | `str` |
|---------|--------|---------|-------|
| Brackets | `[ ]` | `( )` | `' '` or `" "` |
| Mutable | Yes | No | No |
| Ordered / indexed | Yes | Yes | Yes |
| Duplicates | Allowed | Allowed | Allowed |
| Example | `[1,2,3]` | `(1,2,3)` | `'abc'` |

```python
l = [10, 20, 30]
print(l[0])        # 10   (index starts at 0)
print(l[-1])       # 30   (negative index = from the end)
l[1] = 99          # allowed: list is mutable
print(l)           # [10, 99, 30]

k = (10, 20, 30)
# k[1] = 99        # TypeError: tuple is immutable

s = 'surya'
print(s[0])        # s
print(s[1:4])      # ury  (slicing)
```

```python
single = (5,)      # a one-element tuple needs a trailing comma
not_tuple = (5)    # just the int 5
print(type(single), type(not_tuple))   # <class 'tuple'> <class 'int'>

print(len(l), 99 in l)                 # 3 True
print(l + [1], [0] * 3)                # [10, 99, 30, 1] [0, 0, 0]
print(s[::-1])                         # ayrus  (reverse with a slice)
```

- A tuple is only **shallowly** immutable: it can hold mutable objects, and those can still change.
- Immutable sequences (`str`, `tuple`) are **hashable** (if their items are), so they can be dict keys. Lists cannot.

```python
t = ([1, 2], 3)
t[0].append(99)
print(t)           # ([1, 2, 99], 3)

grid = [[0] * 2] * 2      # BUG: both rows are the same list
grid[0][0] = 1
print(grid)               # [[1, 0], [1, 0]]

grid = [[0] * 2 for _ in range(2)]   # correct
grid[0][0] = 1
print(grid)               # [[1, 0], [0, 0]]

print(hash((1, 2)))       # works (some integer)
# hash([1, 2])            # TypeError: unhashable type: 'list'
```

---

## 8. Set Type

```python
s = {2, 3, 4, 5}
s.add(6)           # add an item
s.remove(2)        # remove an item
print(s)           # {3, 4, 5, 6}

empty = set()      # {} creates an empty dict, not a set
```

- Unordered, so there is **no indexing** (`s[0]` gives an error).
- Elements must be **unique**.

- Elements must be **hashable** (immutable types such as numbers, strings, tuples).
- Supports set operations: union `|`, intersection `&`, difference `-`.

```python
a = {1, 2, 3}
b = {3, 4}
print(a | b)     # {1, 2, 3, 4}
print(a & b)     # {3}
print(a - b)     # {1, 2}
print(a ^ b)     # {1, 2, 4}   (symmetric difference)
print(3 in a)    # True        (fast membership test)
```

```python
# s = {[1, 2]}                 # TypeError: unhashable type: 'list'
fs = frozenset([1, 2, 3])      # immutable set, itself hashable
d = {fs: 'ok'}                 # can be used as a dict key

print(list(set([3, 1, 3, 2, 1])))   # e.g. [1, 2, 3]  (de-duplicate; order not guaranteed)
```

- Membership tests and `add` are on average **O(1)**, thanks to hashing.

---

## 9. Dictionary Type

```python
d = {'name': 'john', 'roll': 125, 'dept': 'cse'}

print(d['roll'])          # 125
d['dept'] = 'ece'         # update
d['city'] = 'delhi'       # add new pair
print(d.keys())           # dict_keys(['name', 'roll', 'dept', 'city'])
print(d.values())         # dict_values(['john', 125, 'ece', 'delhi'])
```

- Stores data as **key : value** pairs.
- Values can be of any type and can repeat.

- **Keys must be unique and immutable (hashable)** (str, int, tuple).
- Since Python 3.7, dictionaries remember insertion order.

```python
print(d.get('age'))              # None  (no KeyError)
print(d.get('age', 18))          # 18    (custom default)
for key, value in d.items():
    print(key, value)
# name john
# roll 125
# dept ece
# city delhi
```

```python
a = {'x': 1}
b = {'y': 2}
print({**a, **b})                # {'x': 1, 'y': 2}
print(a | b)                     # {'x': 1, 'y': 2}   (Python 3.9+)

squares = {n: n * n for n in range(4)}
print(squares)                   # {0: 0, 1: 1, 2: 4, 3: 9}

# d['missing']                   # KeyError
# {[1, 2]: 'x'}                  # TypeError: unhashable type: 'list'
```

- Lookup is on average **O(1)** (hash table).
- Do not change a dict's size while iterating over it (`RuntimeError`).

---

## 10. Mutable vs Immutable

| Mutable (can be changed after creation) | Immutable (cannot be changed) |
|------------------------------------------|-------------------------------|
| `list`, `set`, `dict`, `bytearray` | `int`, `float`, `bool`, `complex`, `str`, `tuple`, `bytes`, `frozenset`, `NoneType` |

Mutable objects change **in place** (same `id`); "changing" an immutable one really creates a **new object**.

```python
l = [1, 2]
print(id(l))
l.append(3)
print(id(l))        # same id -> same object modified

s = 'abc'
print(id(s))
s += 'd'
print(id(s))        # different id -> new object
```

Two names can refer to the **same** mutable object (aliasing). Copy when you need independence.

```python
a = [1, 2, 3]
b = a              # alias, not a copy
b.append(4)
print(a)           # [1, 2, 3, 4]

c = a.copy()       # shallow copy
c.append(5)
print(a, c)        # [1, 2, 3, 4] [1, 2, 3, 4, 5]

import copy
nested = [[1], [2]]
deep = copy.deepcopy(nested)    # copies the inner lists too
```

- Only **hashable** (effectively immutable) objects can be dict keys or set elements.
- Augmented assignment differs: `x += y` modifies a list in place but rebinds an int or str.

---

## 11. Inspecting and Converting Types

```python
x = 3.5
print(type(x))             # <class 'float'>
print(id(x))               # identity (a number)
import sys
print(sys.getsizeof(x))    # 24  (size in bytes)
```

**`isinstance()`** is the preferred way to check types, because it also accepts subclasses and tuples of types.

```python
print(isinstance(5, int))               # True
print(isinstance(5, (int, float)))      # True
print(isinstance(True, int))            # True   (bool is a subclass of int)
print(type(True) == int)                # False  (type() is exact)
```

Type conversion (casting):

```python
print(int('42'))        # 42
print(float('3.5'))     # 3.5
print(str(100))         # 100
print(list('abc'))      # ['a', 'b', 'c']
print(tuple([1, 2]))    # (1, 2)
print(set([1, 1, 2]))   # {1, 2}
print(dict([('a', 1)])) # {'a': 1}
# int('3.5')            # ValueError
# int('abc')            # ValueError
```

- `sys.getsizeof()` is **shallow**: it counts the container, not the objects inside.
- Type hints (`x: int = 5`) are not enforced at runtime.

```python
import sys
print(sys.getsizeof([]))               # e.g. 56  (empty list, varies by version)
print(sys.getsizeof([1, 2, 3]))        # larger than the empty list (exact value varies by version)
print(sys.getsizeof([[1] * 1000]))     # small: counts only the outer list

x: int = "not an int"                  # allowed at runtime
print(type(x))                         # <class 'str'>
```

---

## 12. Summary Table of All Data Types

| Type | Example | Ordered | Mutable | Duplicates |
|------|---------|---------|---------|------------|
| `int` | `10` | n/a | No | n/a |
| `float` | `10.4` | n/a | No | n/a |
| `bool` | `True` | n/a | No | n/a |
| `complex` | `7+9j` | n/a | No | n/a |
| `str` | `'abc'` | Yes | No | Yes |
| `list` | `[1,2,3]` | Yes | Yes | Yes |
| `tuple` | `(1,2,3)` | Yes | No | Yes |
| `set` | `{1,2,3}` | No | Yes | No |
| `dict` | `{'a':1}` | Yes (3.7+) | Yes | Keys: No, Values: Yes |
| `bytes` | `b'ab'` | Yes | No | Yes |
| `bytearray` | `bytearray(b'ab')` | Yes | Yes | Yes |
| `frozenset` | `frozenset({1})` | No | No | No |
| `NoneType` | `None` | n/a | No | n/a |

---

## 13. Quick Cheat Sheet

- Python data types: **numeric, sequence, set, dictionary** (plus `None`, `bytes`, `frozenset`, `range`).
- Numeric types hold a **single value**: `int`, `float`, `bool`, `complex`.
- `int` has unlimited size, supports positive and negative values, and is immutable.
- `float` has a decimal point, can be written in scientific form (`125E2`, `2345E-2`), and is inexact (`0.1 + 0.2 != 0.3`); use `math.isclose`, `decimal` or `fractions` when exactness matters.
- `bool` is `True` or `False` (capital first letter), is a subclass of `int` (values 1 and 0), and is used in conditions.
- `complex` is written as `a + bj` (use `j`, not `i`), with `.real` and `.imag` parts (both floats).
- `None` is the single "no value" object; test it with `is None`.
- `bytes` is immutable binary data, `bytearray` is its mutable twin.
- `list` is mutable, `tuple` and `str` are immutable; all three are indexed.
- `set` is unordered and unique with no index; `dict` stores key:value pairs; both need hashable keys/elements.
- Mutable: `list`, `set`, `dict`, `bytearray`. Everything else listed here is immutable.
- `type()` gives the exact type, `isinstance()` is preferred for checks, `id()` gives identity, `sys.getsizeof()` gives memory size (shallow).

---

## 14. Practice Questions

1. Name the four built-in numeric types and give an example literal of each.
2. What does `print(0.1 + 0.2 == 0.3)` print, and why? Give two ways to compare these numbers correctly.
3. What is the output of `print(True + True + 5)`, and why does it work?
4. What is the difference between `type(x) == int` and `isinstance(x, int)` when `x = True`?
5. Is `(5)` a tuple? How do you create a one-element tuple?
6. Which of these is invalid and why: `{[1, 2]: 'a'}`, `{(1, 2): 'a'}`, `{1, 2, 2}`?
7. After `a = [1, 2]; b = a; b.append(3)`, what is `a`? How do you make `b` an independent copy?
8. Why is `7 + i9` wrong for a complex number, and how should it be written?
9. What does `round(2.5)` return, and what does `-7 // 2` return?
10. How do you correctly test whether a variable is `None`, and what does a function without a `return` statement give back?

<details>
<summary>Answers</summary>

1. `int` (`10`), `float` (`10.4`), `bool` (`True`), `complex` (`7 + 9j`).
2. `False`. Floats are stored in binary, so `0.1 + 0.2` is `0.30000000000000004`. Use `math.isclose(0.1 + 0.2, 0.3)` or `Decimal('0.1') + Decimal('0.2') == Decimal('0.3')` (or `round(..., 2)`).
3. `7`. `bool` is a subclass of `int`, with `True == 1` and `False == 0`.
4. `type(True) == int` is `False` because the exact type is `bool`; `isinstance(True, int)` is `True` because `bool` is a subclass of `int`.
5. No, `(5)` is just the int `5`. Use a trailing comma: `(5,)`.
6. `{[1, 2]: 'a'}` is invalid: a list is unhashable and cannot be a dict key. The other two are valid (`{1, 2, 2}` becomes `{1, 2}`).
7. `a` is `[1, 2, 3]` because `b` is an alias. Use `b = a.copy()` (or `list(a)`, `a[:]`, `copy.deepcopy(a)` for nested data).
8. Python uses `j`, and the number must come before it: `7 + 9j`.
9. `round(2.5)` is `2` (ties go to the even number); `-7 // 2` is `-4` (floor division rounds down).
10. Use `x is None`. A function with no `return` gives back `None`.

</details>
