# Base Conversion and Type Conversion in Python
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Number Systems](#1-number-systems)
2. [Base Conversion Functions (`bin`, `oct`, `hex`, `int(str, base)`)](#2-base-conversion-functions-bin-oct-hex-intstr-base)
3. [What is Type Conversion?](#3-what-is-type-conversion)
4. [`int()` — Convert to Integer](#4-int--convert-to-integer)
5. [`float()` — Convert to Float](#5-float--convert-to-float)
6. [`bool()` — Convert to Boolean (Truthiness)](#6-bool--convert-to-boolean-truthiness)
7. [`complex()` — Convert to Complex](#7-complex--convert-to-complex)
8. [`str()` — Convert to String](#8-str--convert-to-string)
9. [Conversion Summary Matrix](#9-conversion-summary-matrix)
10. [Collection Conversions (`list`, `tuple`, `set`, `dict`)](#10-collection-conversions-list-tuple-set-dict)
11. [Error Handling & Round-Trip Pitfalls](#11-error-handling--round-trip-pitfalls)
12. [Quick Cheat Sheet](#12-quick-cheat-sheet)
13. [Practice Questions](#13-practice-questions)

---

## 1. Number Systems

| Number System | Base | Digits | Prefix | Example (10) |
|---------------|:----:|--------|:------:|:------------:|
| Decimal | 10 | 0-9 | none | `10` |
| Binary | 2 | 0, 1 | `0b` | `0b1010` |
| Octal | 8 | 0-7 | `0o` | `0o12` |
| Hexadecimal | 16 | 0-9, A-F | `0x` | `0xA` |

- **Base** = the number of digits available in that number system.
- Humans normally use **decimal**; computers work in **binary**.

### Writing numbers in other bases (literals)

The prefixes also work when you **type** a number in your code. The value is still a normal `int`.

```python
a = 0b1010      # binary literal
b = 0o12        # octal literal
c = 0xA         # hex literal (0xa is the same)

print(a, b, c)          # 10 10 10
print(type(a))          # <class 'int'>
print(a == b == c)      # True
```

---

## 2. Base Conversion Functions (`bin`, `oct`, `hex`, `int(str, base)`)

| Function | Converts | Returns |
|----------|----------|---------|
| `bin(int)` | integer to **binary** | string, prefix `0b` |
| `oct(int)` | integer to **octal** | string, prefix `0o` |
| `hex(int)` | integer to **hexadecimal** | string, prefix `0x` |
| `int(str, base)` | string of any base to **decimal** | integer |

> **Important:** `bin()`, `oct()` and `hex()` return a **string**, not a number.

```python
print(bin(10))     # 0b1010
print(oct(10))     # 0o12
print(hex(10))     # 0xa
```

> **Correction:** `hex(10)` gives `'0xa'` in **lowercase**, not `0xA`. Python's output for hex digits is always lowercase.

### Example: decimal number to other bases

```python
a = 10                  # decimal number

binary = bin(a)
octal = oct(a)
hexa = hex(a)

print(binary)           # 0b1010
print(octal)            # 0o12
print(hexa)             # 0xa

print(type(binary))     # <class 'str'>  -> result is a string
```

### Converting a string to decimal: `int(str, base)`

`int()` can convert a **string** written in any base (2 to 36) into a **decimal integer**. The second argument is the **base** of the string.

```python
print(int('1010', 2))        # 10   (binary string)
print(int('12', 8))          # 10   (octal string)
print(int('A', 16))          # 10   (hex string)

# the prefix is also accepted if it matches the base
print(int('0b1010', 2))      # 10
print(int('0o12', 8))        # 10
print(int('0xA', 16))        # 10
```

- If no base is given, the default base is **10**.
- If the string has a prefix and you pass **base 0**, Python detects the base automatically.

```python
print(int('0b1010', 0))      # 10
print(int('0xff', 0))        # 255
```

### Round trip

```python
n = 25
b = bin(n)                   # '0b11001'
print(int(b, 2))             # 25  -> back to decimal
```

### Removing the prefix

```python
a = 10
print(bin(a)[2:])       # 1010   (slice off '0b')
print(oct(a)[2:])       # 12
print(hex(a)[2:])       # a

# using format()
print(format(a, 'b'))   # 1010
print(format(a, 'o'))   # 12
print(format(a, 'x'))   # a
print(format(a, 'X'))   # A  (uppercase hex)
```

### Negative numbers

```python
print(bin(-10))     # -0b1010
print(hex(-255))    # -0xff
```

The sign is kept in front of the prefix; Python does not show two's-complement bits.

### Works only with integers

```python
bin(10.5)           # TypeError: 'float' object cannot be interpreted as an integer
```

### Formatting, padding and bases above 16

```python
n = 255

# padding with zeros to a fixed width
print(format(10, '08b'))     # 00001010   (8-bit binary)
print(f"{n:x}")              # ff
print(f"{n:#x}")             # 0xff       ('#' keeps the prefix)
print(f"{n:#b}")             # 0b11111111
print(f"{n:o}")              # 377

# bases 2..36 are allowed in int(); digits then use letters a-z
print(int('z', 36))          # 35
print(int('ff', 16))         # 255
print(int('FF', 16))         # 255   (case does not matter)
```

Invalid digits for the chosen base raise `ValueError`:

```python
int('12', 2)         # ValueError: '2' is not a valid binary digit
int('0xff')          # ValueError: no base given, so base 10 is assumed
```

Python has no built-in function for bases other than 2, 8, 16. A tiny helper does it:

```python
def to_base(n, base):
    digits = "0123456789abcdefghijklmnopqrstuvwxyz"
    if n == 0:
        return "0"
    sign = "-" if n < 0 else ""
    n = abs(n)
    out = []
    while n:
        n, r = divmod(n, base)
        out.append(digits[r])
    return sign + "".join(reversed(out))

print(to_base(255, 2))     # 11111111
print(to_base(255, 16))    # ff
print(to_base(-35, 36))    # -z
```

---

## 3. What is Type Conversion?

Converting a value from **one data type to another**.

| Kind | Meaning | Example |
|------|---------|---------|
| **Implicit** | Python converts automatically | `10 + 2.5` gives `12.5` (int becomes float) |
| **Explicit** (type casting) | The programmer converts using a function | `int(16.59)` |

### Conversion functions

| Function | Converts to | Data type |
|----------|-------------|-----------|
| `int()` | Integer | `int` |
| `float()` | Floating-point | `float` |
| `bool()` | Boolean | `bool` |
| `complex()` | Complex | `complex` |
| `str()` | String | `str` |

> **Warning:** Never name a variable `str`, `int`, `float`, etc. (for example `str = 'Alexa'`). It hides the built-in function, and later calls like `str(10)` or `int(str)` will fail.

### Implicit conversion (type promotion)

When numeric types are mixed in an arithmetic expression, Python **promotes** to the "wider" type automatically:

```
bool  ->  int  ->  float  ->  complex
```

```python
print(10 + 2.5)         # 12.5          int   -> float
print(True + 1)         # 2             bool  -> int
print(2.5 + (1+2j))     # (3.5+2j)      float -> complex
print(type(5 / 1))      # <class 'float'>   '/' always gives float
print(type(5 // 1))     # <class 'int'>
print(type(5 // 1.0))   # <class 'float'>
```

> **Python never converts to or from `str` implicitly.** Mixing a string and a number raises `TypeError`; you must convert explicitly.

```python
print("5" + 5)          # TypeError: can only concatenate str (not "int") to str
print("5" + str(5))     # 55    (string concatenation)
print(int("5") + 5)     # 10    (numeric addition)
```

### What really happens

- Explicit conversion functions are **constructors** of the types: `int(x)` calls `x.__int__()` (or `__index__` / `__trunc__`), `float(x)` calls `x.__float__()`, `str(x)` calls `x.__str__()`, `bool(x)` uses `x.__bool__()` then `x.__len__()`.
- Conversion creates a **new object**; the original value is not changed.
- `isinstance(True, int)` is `True` because `bool` is a **subclass** of `int`.

```python
x = 3.7
y = int(x)
print(x, y)                   # 3.7 3     (x is unchanged)
print(isinstance(True, int))  # True
print(type(True + True))      # <class 'int'>
```

---

## 4. `int()` — Convert to Integer

| From | Example | Result | Note |
|------|---------|--------|------|
| float | `int(16.59)` | `16` | decimal part is **truncated** (not rounded) |
| bool | `int(True)` | `1` | `True` = 1, `False` = 0 |
| str | `int('125')` | `125` | string must contain a valid integer |
| str (other base) | `int('0b1010', 2)` | `10` | give the base |
| str (other base) | `int('0xA', 16)` | `10` | give the base |
| complex | `int(3+4j)` | **TypeError** | not allowed |

```python
f = 16.48
x = int(f)
print(x)                # 16

print(int(-16.59))      # -16  (truncates towards zero)

b = True
x = int(b)
print(x)                # 1

print(int('125'))       # 125
print(int(' 125 '))     # 125  (spaces around are ignored)
```

### Invalid conversions

```python
int('Alexa')       # ValueError: invalid literal for int()
int('12.5')        # ValueError: a float string cannot go directly to int
int(3+4j)          # TypeError: complex cannot be converted to int
```

To convert `'12.5'` to int, convert in two steps: `int(float('12.5'))` gives `12`.

### Truncation vs rounding

`int()` **truncates toward zero**; use `round()`, `math.floor()` or `math.ceil()` for other behaviour.

```python
import math

x = -3.7
print(int(x))           # -3   (toward zero)
print(math.floor(x))    # -4   (toward -infinity)
print(math.ceil(x))     # -3   (toward +infinity)
print(round(x))         # -4   (nearest)
print(int(-0.5))        # 0
```

`round()` uses **banker's rounding** (ties go to the nearest even number):

```python
print(round(2.5))       # 2
print(round(3.5))       # 4
print(round(-3.5))      # -4
print(round(3.14159, 2))   # 3.14
print(round(1234, -2))     # 1200
```

Underscores and whitespace in strings:

```python
print(int('1_000'))     # 1000  (underscores between digits are allowed)
print(int(' 1_0 '))     # 10
int('1e3')              # ValueError (exponent form is for float, not int)
```

### Special floats and very large numbers

```python
print(int(1e20))                # 100000000000000000000   (Python ints have no size limit)

int(float('nan'))               # ValueError: cannot convert float NaN to integer
int(float('inf'))               # OverflowError: cannot convert float infinity to integer
```

Float imprecision can surprise you before conversion even happens:

```python
print((0.1 + 0.7) * 10)         # 7.999999999999999
print(int((0.1 + 0.7) * 10))    # 7   (not 8!)
print(round((0.1 + 0.7) * 10))  # 8
```

---

## 5. `float()` — Convert to Float

| From | Example | Result |
|------|---------|--------|
| int | `float(125)` | `125.0` |
| bool | `float(True)` | `1.0` |
| str | `float('12.45')` | `12.45` |
| complex | `float(3+4j)` | **TypeError** |

```python
print(float(125))         # 125.0
print(float(True))        # 1.0
print(float(False))       # 0.0
print(float('12.45'))     # 12.45
print(float('10'))        # 10.0
print(float('1e3'))       # 1000.0
```

```python
float('abc')      # ValueError
```

### Accepted string forms

```python
print(float(' 1.5 '))          # 1.5    (whitespace around is fine)
print(float('-.5'))            # -0.5
print(float('1_0.5'))          # 10.5   (underscores allowed between digits)
print(float('inf'))            # inf
print(float('-inf'))           # -inf
print(float('nan'))            # nan
```

```python
float('1,5')                   # ValueError (comma decimal separator not accepted)
float('1.2.3')                 # ValueError
```

### Floating-point precision

Floats are stored in binary (IEEE 754), so many decimal fractions cannot be stored exactly.

```python
print(0.1 + 0.2)               # 0.30000000000000004
print(0.1 + 0.2 == 0.3)        # False
print(10 / 3)                  # 3.3333333333333335
```

Use a tolerance or exact decimals for comparisons / money:

```python
import math
from decimal import Decimal

print(math.isclose(0.1 + 0.2, 0.3))                  # True
print(Decimal('0.1') + Decimal('0.2'))               # 0.3
print(Decimal('0.1') + Decimal('0.2') == Decimal('0.3'))   # True
```

> Always build a `Decimal` from a **string** (`Decimal('0.1')`), not from a float (`Decimal(0.1)` carries the float error).

`float` is only 64-bit, so a huge `int` may not fit:

```python
float(10 ** 400)    # OverflowError: int too large to convert to float
```

---

## 6. `bool()` — Convert to Boolean (Truthiness)

Rule: **zero and empty values give `False`; everything else gives `True`.**

| From | Example | Result |
|------|---------|--------|
| int | `bool(10)` | `True` |
| int | `bool(0)` | `False` |
| float | `bool(-1.23)` | `True` (negative is non-zero) |
| float | `bool(0.0)` | `False` |
| bool | `bool(True)` | `True` |
| complex | `bool(3+4j)` | `True` |
| complex | `bool(0j)` | `False` |
| str | `bool("False")` | **`True`** (non-empty string) |
| str | `bool("")` | `False` (empty string) |

```python
print(bool(10))         # True
print(bool(-1.23))      # True
print(bool(True))       # True
print(bool(3+4j))       # True
print(bool("False"))    # True  <- surprising! the string is not empty
print(bool(""))         # False
print(bool(0))          # False
```

> **Remember:** `bool("False")` is `True` because any **non-empty string** is truthy. The text inside does not matter.

### Falsy values in Python
`0`, `0.0`, `0j`, `False`, `None`, `''`, `[]`, `()`, `{}`, `set()`

### Truthiness in conditions

`if` and `while` automatically apply `bool()` to the condition, so you rarely need to write it yourself.

```python
items = []
if not items:
    print("empty list")        # empty list

name = input("Name: ") or "Guest"   # empty input -> "Guest"
```

Surprising truthy values:

```python
print(bool(" "))               # True   (a space is a character)
print(bool("0"))               # True
print(bool([0]))               # True   (list is not empty)
print(bool(float('nan')))      # True
print(bool(None))              # False
```

To really convert text like `"False"` to a boolean, compare explicitly:

```python
text = "False"
flag = text.strip().lower() == "true"
print(flag)                    # False
```

### Custom truthiness

For your own classes Python checks `__bool__()` first, then `__len__()`; if neither exists the object is always `True`.

```python
class Basket:
    def __init__(self, items):
        self.items = items
    def __len__(self):
        return len(self.items)

print(bool(Basket([])))        # False  (len 0)
print(bool(Basket([1])))       # True
```

---

## 7. `complex()` — Convert to Complex

| From | Example | Result |
|------|---------|--------|
| int | `complex(10)` | `(10+0j)` |
| float | `complex(-12.5)` | `(-12.5+0j)` |
| bool | `complex(True)` | `(1+0j)` |
| bool | `complex(False)` | `0j` |
| str | `complex('3+4j')` | `(3+4j)` |
| two numbers | `complex(3, 4)` | `(3+4j)` |

```python
print(complex(10))        # (10+0j)
print(complex(-12.5))     # (-12.5+0j)
print(complex(True))      # (1+0j)
print(complex(False))     # 0j
print(complex('3+4j'))    # (3+4j)
print(complex(3, 4))      # (3+4j)  -> real, imaginary
```

- The imaginary part is `0` when only one value is given.
- A string must be written **without spaces** around `+`: `complex('3 + 4j')` raises `ValueError`.
- Use `j`, not `i`: `3+4i` is invalid.

### Working with the parts

```python
z = complex(3, 4)
print(z.real)           # 3.0
print(z.imag)           # 4.0
print(abs(z))           # 5.0     (magnitude)
print(z.conjugate())    # (3-4j)
```

Complex numbers cannot be ordered or turned into `int`/`float`:

```python
3+4j < 5+1j             # TypeError: '<' not supported between instances of 'complex' and 'complex'
float(3+4j)             # TypeError
```

---

## 8. `str()` — Convert to String

Any value can be converted into a string.

| From | Example | Result |
|------|---------|--------|
| int | `str(10)` | `'10'` |
| float | `str(-12E-3)` | `'-0.012'` |
| bool | `str(False)` | `'False'` |
| complex | `str(3+4j)` | `'(3+4j)'` |
| str | `str('Alexa')` | `'Alexa'` (unchanged) |

```python
print(str(10))          # 10
print(str(-12E-3))      # -0.012
print(str(False))       # False
print(str(3+4j))        # (3+4j)
print(str('Alexa'))     # Alexa

print(type(str(10)))    # <class 'str'>
```

> **Correction:** `-12E-3` means -12 x 10^-3 = **-0.012** (not -0.0012).

Why `str()` matters: you cannot join a string and a number directly.

```python
age = 25
print("Age: " + age)         # TypeError
print("Age: " + str(age))    # Age: 25
```

### `str()` vs `repr()` and f-strings

```python
print(str(None))             # None
print(str([1, 'a']))         # [1, 'a']
print(str('hi'))             # hi
print(repr('hi'))            # 'hi'     (shows the quotes; meant for developers)
print(f"Age: {age}")         # Age: 25  (f-string converts automatically)
```

### Character codes

```python
print(ord('A'))              # 65     character -> code point (int)
print(chr(97))               # a      code point -> character
print(str(1/3))              # 0.3333333333333333
```

`str()` is **one-way for display**: `str([1, 2])` gives the text `'[1, 2]'`, not something you can convert back with `list()` (that would split it into characters). Use `ast.literal_eval` or `json` for safe parsing:

```python
import ast
print(list("[1, 2]")[:3])            # ['[', '1', ',']   (not what you want)
print(ast.literal_eval("[1, 2]"))    # [1, 2]
```

---

## 9. Conversion Summary Matrix

| From \ To | `int()` | `float()` | `bool()` | `complex()` | `str()` |
|-----------|:-------:|:---------:|:--------:|:-----------:|:-------:|
| **int** | n/a | Yes | Yes | Yes | Yes |
| **float** | Yes (truncates) | n/a | Yes | Yes | Yes |
| **bool** | Yes | Yes | n/a | Yes | Yes |
| **complex** | **No** | **No** | Yes | n/a | Yes |
| **str** | Only if valid integer text | Only if valid number text | Yes (non-empty = True) | Only if valid complex text | n/a |

---

## 10. Collection Conversions (`list`, `tuple`, `set`, `dict`)

These constructors accept any **iterable** (something you can loop over).

| Call | Result |
|------|--------|
| `list('abc')` | `['a', 'b', 'c']` |
| `list((1, 2, 3))` | `[1, 2, 3]` |
| `tuple([1, 2, 3])` | `(1, 2, 3)` |
| `set([1, 2, 2, 3])` | `{1, 2, 3}` (duplicates removed) |
| `list(range(3))` | `[0, 1, 2]` |
| `dict([('a', 1), ('b', 2)])` | `{'a': 1, 'b': 2}` |
| `dict(zip('ab', [1, 2]))` | `{'a': 1, 'b': 2}` |
| `list({'a': 1, 'b': 2})` | `['a', 'b']` (keys only) |

```python
print(list('abc'))                 # ['a', 'b', 'c']
print(tuple([1, 2, 3]))            # (1, 2, 3)
print(set([1, 2, 2, 3]))           # {1, 2, 3}

d = {'a': 1, 'b': 2}
print(list(d))                     # ['a', 'b']
print(list(d.values()))            # [1, 2]
print(list(d.items()))             # [('a', 1), ('b', 2)]
print(dict(zip('ab', [1, 2])))     # {'a': 1, 'b': 2}
```

Common use: remove duplicates and keep a list.

```python
nums = [3, 1, 3, 2, 1]
print(sorted(set(nums)))           # [1, 2, 3]
print(list(dict.fromkeys(nums)))   # [3, 1, 2]   (removes duplicates, keeps order)
```

### What to watch for

```python
print(len(set('hello')))           # 4   (set of characters; 'l' repeated)
print(str(set()))                  # set()      (an empty set is NOT {})
print(type({}))                    # <class 'dict'>

set([[1, 2], [3]])                 # TypeError: unhashable type: 'list'
dict([1, 2])                       # TypeError: items must be pairs
int([1, 2])                        # TypeError
```

- Sets and dict keys need **hashable** (immutable) items; convert inner lists to tuples first: `set([(1, 2), (3,)])`.
- A set has **no guaranteed order**, so `list(set(...))` may come out in any order; use `sorted()` when order matters.
- `list(x)` makes a **shallow copy**: inner objects are shared.

---

## 11. Error Handling & Round-Trip Pitfalls

### `ValueError` vs `TypeError`

| Error | When it happens | Example |
|-------|-----------------|---------|
| `ValueError` | right type, **bad content** | `int('abc')`, `float('1,5')` |
| `TypeError` | **type not supported** for that conversion | `int(3+4j)`, `int([1])`, `int(None)` |
| `OverflowError` | number too big/infinite | `int(float('inf'))` |

Handle bad user input with `try / except`:

```python
text = "12.5"
try:
    n = int(text)
except ValueError:
    print("Not a valid integer")     # Not a valid integer
```

A reusable safe converter:

```python
def to_int(text, default=None):
    try:
        return int(text)
    except (ValueError, TypeError):
        return default

print(to_int("42"))        # 42
print(to_int("4.2"))       # None
print(to_int(None, 0))     # 0
```

Safe way to read a number that may be written as `12` or `12.5`:

```python
value = float("12.5")
print(int(value) if value.is_integer() else value)    # 12.5
```

### Round-trip pitfalls

A conversion is a **round trip** when converting back should give the original. It often does not:

```python
print(int(float('12.5')))      # 12       (information lost: .5)
print(int(str(3.99)))          # ValueError  ('3.99' is not an int string)
print(float(str(0.1)) == 0.1)  # True     (repr of a float round-trips exactly)
print(str(float(10)))          # 10.0     (not '10')
print(bool(str(False)))        # True     (str(False) is 'False', a non-empty string)
print(list(str([1, 2]))[:3])   # ['[', '1', ',']
print(int('3.5'.split('.')[0]))# 3        (take the integer part of the text)
```

Summary of dangerous conversions:

| Conversion | Problem |
|------------|---------|
| `int(float_value)` | truncates, loses decimal part |
| `int('3.5')` | `ValueError`; go through `float` first |
| `bool('False')` / `bool('0')` | `True` (non-empty string) |
| float arithmetic then `int()` | tiny errors can truncate down (`int((0.1+0.7)*10)` is `7`) |
| `str(float)` | may show many digits (`0.30000000000000004`) |
| `set` / `dict` conversion | drops duplicates; set loses order |

---

## 12. Quick Cheat Sheet

- **Bases:** decimal 10, binary 2, octal 8, hexadecimal 16.
- `bin()`, `oct()`, `hex()` convert an **integer** to a **string** with the prefix `0b`, `0o`, `0x`.
- `bin(10)` is `'0b1010'`, `oct(10)` is `'0o12'`, `hex(10)` is `'0xa'` (lowercase).
- `int(string, base)` converts a string in any base (2-36) back to a decimal integer: `int('1010', 2)` is `10`; base `0` auto-detects the prefix.
- `format(n, '08b')` / `f"{n:#x}"` give padded or prefixed output.
- **Implicit** conversion: `bool -> int -> float -> complex`. Never to/from `str`.
- Type conversion functions: `int()`, `float()`, `bool()`, `complex()`, `str()`.
- `int(16.59)` is `16` (truncates toward zero); `int(True)` is `1`; `round()` uses banker's rounding.
- `int('Alexa')` and `int('12.5')` give `ValueError`; use `int(float('12.5'))`.
- `complex` cannot be converted to `int` or `float` (TypeError).
- `bool()` gives `False` only for zero or empty values (`0`, `0.0`, `0j`, `None`, `''`, `[]`, `()`, `{}`, `set()`); `bool("False")` is `True`.
- `complex(10)` is `(10+0j)`; `complex(False)` is `0j`.
- `str()` works on everything; `str(3+4j)` gives `'(3+4j)'`.
- `list()`, `tuple()`, `set()`, `dict()` convert between collections; `set()` drops duplicates.
- Handle bad input with `try / except ValueError`.
- `0.1 + 0.2 != 0.3`; use `math.isclose()` or `Decimal`.
- Do not use built-in names like `str` as variable names.

---

## 13. Practice Questions

1. What are `bin(10)`, `oct(10)` and `hex(255)`? What type do they return?
2. Convert the binary string `'1101'` and the hex string `'1F'` to decimal.
3. What is `int(-7.9)`? How is it different from `math.floor(-7.9)`?
4. Why does `int('12.5')` fail, and how do you fix it?
5. What does `bool("False")` return, and why?
6. List six falsy values in Python.
7. What is the result of `True + 2.5`, and what type is it?
8. What is `round(2.5)`? What is `round(3.5)`?
9. Write `list(set([3, 1, 3, 2]))`. Can you rely on the order of the result?
10. Why is `int((0.1 + 0.7) * 10)` equal to `7`?

<details>
<summary>Answers</summary>

1. `'0b1010'`, `'0o12'`, `'0xff'`; all return **strings** (`str`).
2. `int('1101', 2)` is `13`; `int('1F', 16)` is `31`.
3. `int(-7.9)` is `-7` (truncates toward zero); `math.floor(-7.9)` is `-8` (toward negative infinity).
4. `int()` cannot parse a decimal point in text (`ValueError`). Use `int(float('12.5'))`, which gives `12`.
5. `True`, because it is a **non-empty string**; the text inside does not matter.
6. Any six of: `0`, `0.0`, `0j`, `False`, `None`, `''`, `[]`, `()`, `{}`, `set()`.
7. `3.5`, type `float` (bool -> int -> float promotion).
8. `2` and `4` (banker's rounding: ties go to the nearest even integer).
9. It gives `[1, 2, 3]` here, but a set has no guaranteed order; use `sorted(set(...))` when order matters.
10. `(0.1 + 0.7) * 10` is `7.999999999999999` because of binary floating-point error, and `int()` truncates it to `7`. Use `round()` instead.

</details>
