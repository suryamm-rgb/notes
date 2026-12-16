# Python Syntax, Variables and Data Types

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Syntax Basics and Indentation](#1-syntax-basics-and-indentation)
2. [Comments and Docstrings](#2-comments-and-docstrings)
3. [Variables and Naming](#3-variables-and-naming)
4. [Dynamic Typing](#4-dynamic-typing)
5. [Integers and Floats](#5-integers-and-floats)
6. [Complex, Decimal and Fraction](#6-complex-decimal-and-fraction)
7. [Booleans and Truthiness](#7-booleans-and-truthiness)
8. [None](#8-none)
9. [Strings Basics](#9-strings-basics)
10. [Type Conversion](#10-type-conversion)
11. [Operators](#11-operators)
12. [Walrus Operator and Operator Precedence](#12-walrus-operator-and-operator-precedence)
13. [Input and Output](#13-input-and-output)
14. [Object Identity and Mutability](#14-object-identity-and-mutability)
15. [The Memory Model and Integer Caching](#15-the-memory-model-and-integer-caching)
16. [Constants](#16-constants)
17. [Common Mistakes and Gotchas](#17-common-mistakes-and-gotchas)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Syntax Basics and Indentation

Python uses **indentation** instead of braces to define blocks. A line ending in `:` opens a block; the block is every following line indented further.

```python
age = 20
if age >= 18:
    print("adult")        # inside the if block
    print("can vote")
print("always runs")      # back at the outer level
```

Rules:

- Use **4 spaces** per level (PEP 8). Never mix tabs and spaces (`TabError`).
- All lines in one block must have the same indentation.
- A statement ends at the end of the line. No semicolons are needed (`a = 1; b = 2` is legal but discouraged).
- Long statements continue inside brackets `()`, `[]`, `{}` automatically, or with a trailing backslash (avoid the backslash).

```python
total = (1 + 2
         + 3 + 4)

names = [
    "ada",
    "grace",
    "linus",
]
```

- Blocks cannot be empty. Use `pass` as a placeholder:

```python
def todo():
    pass
```

- Python is **case sensitive**: `name` and `Name` are different.
- Statements: assignments, `if`, `for`, `def`, `import`... Expressions produce values (`2 + 3`, `len(x)`). A statement cannot be used where an expression is required, except via tools like the walrus operator.

Common errors:

| Error | Cause |
|---|---|
| `IndentationError: expected an indented block` | Block after `:` has no indented line |
| `IndentationError: unindent does not match any outer indentation level` | Inconsistent indentation |
| `SyntaxError: invalid syntax` | Typo, missing colon, unbalanced bracket |
| `TabError` | Tabs and spaces mixed |

---

## 2. Comments and Docstrings

```python
# This is a comment: from # to end of line
x = 10  # inline comment (two spaces before #, per PEP 8)

"""A triple-quoted string that is not assigned
is evaluated and discarded. It is not a comment,
although people sometimes use it as one."""
```

**Docstrings** are string literals placed as the first statement of a module, class or function. They are stored in `__doc__` and used by `help()` and documentation tools.

```python
def area(width: float, height: float) -> float:
    """Return the area of a rectangle.

    Args:
        width: Horizontal size.
        height: Vertical size.
    """
    return width * height

print(area.__doc__.splitlines()[0])   # Return the area of a rectangle.
help(area)
```

Comment well: explain **why**, not what. Remove commented-out code (version control remembers it). Special comment forms: `# type: ignore`, `# noqa`, `# TODO:`, and the encoding/shebang lines at the top of files.

---

## 3. Variables and Naming

A variable is a **name bound to an object**. Assignment does not copy data into a box; it attaches a label.

```python
count = 10          # bind name `count` to the int object 10
name = "Ada"
count = count + 1   # rebinding: count now refers to a different int object 11
```

Multiple assignment forms:

```python
a = b = c = 0               # all three names bound to the same object
x, y = 1, 2                 # tuple unpacking
x, y = y, x                 # swap without a temporary
first, *rest = [1, 2, 3, 4] # rest == [2, 3, 4]
n = 5
n += 1                      # augmented assignment
del n                       # remove the name binding
```

Naming rules:

- Letters, digits, underscore; cannot start with a digit; no spaces. Unicode letters are allowed (`naïve`), but stay with ASCII in shared code.
- Cannot be a keyword. List them with `import keyword; keyword.kwlist` (`if`, `for`, `class`, `lambda`, `None`, `True`, `async`, `await`...). `match`, `case` and `type` are **soft keywords** (usable as names outside their statements).
- Avoid shadowing built-ins: `list = [1]`, `str = "x"`, `id = 5`, `input = ...` break later calls like `list("abc")`.

Naming conventions (PEP 8):

| Kind | Style | Example |
|---|---|---|
| Variable, function, module | `snake_case` | `user_name`, `get_user()` |
| Class | `PascalCase` | `UserAccount` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_RETRIES` |
| Internal use | `_name` | `_cache` |
| Name-mangled in classes | `__name` | `__secret` |
| Dunder (special methods) | `__name__` | `__init__` |
| Throwaway value | `_` | `for _ in range(3):` |

---

## 4. Dynamic Typing

Variables have no declared type; **objects** carry the type. The same name can be rebound to objects of different types.

```python
x = 10
print(type(x))        # <class 'int'>
x = "ten"
print(type(x))        # <class 'str'>
```

Python is also **strongly typed**: it does not implicitly convert incompatible types.

```python
try:
    "1" + 1
except TypeError as e:
    print(e)          # can only concatenate str (not "int") to str
```

Type checks:

```python
type(5) is int             # exact type
isinstance(5, int)         # True, also accepts subclasses (preferred)
isinstance(True, int)      # True: bool is a subclass of int
isinstance(5, (int, float))# tuple of types
```

**Type hints** (3.5+) document intent and are checked by tools such as mypy and pyright, not by the interpreter:

```python
age: int = 30
names: list[str] = ["a", "b"]       # built-in generics: 3.9+
maybe: int | None = None            # union syntax: 3.10+

def double(n: int) -> int:
    return n * 2

double("x")   # still runs at run time (returns "xx"); a type checker would flag it
```

Hints are covered further in the functions and typing notes. They matter for full stack work: FastAPI and Pydantic read them at run time to validate requests.

---

## 5. Integers and Floats

### int

Integers have **arbitrary precision**: they grow as large as memory allows, so there is no overflow.

```python
print(2 ** 100)        # 1267650600228229401496703205376
print(type(10 ** 30))  # <class 'int'>
big = 1_000_000        # underscores for readability (3.6+)
print(0b101, 0o17, 0xFF)   # 5 15 255 (binary, octal, hex literals)
```

Arithmetic:

```python
7 / 2     # 3.5   true division, always float
7 // 2    # 3     floor division
-7 // 2   # -4    floors toward negative infinity
7 % 2     # 1     remainder
-7 % 2    # 1     result takes the sign of the divisor
2 ** 3    # 8     power
divmod(17, 5)   # (3, 2)
abs(-5), pow(2, 10, 1000)   # 5, 24  (modular exponentiation)
```

Real output: `7/2 -> 3.5`, `-7//2 -> -4`, `-7%2 -> 1`, `divmod(17,5) -> (3, 2)`.

`int.bit_length()`, `int.to_bytes()`, `int.from_bytes()` help with binary data. Python 3.11 added a default limit of 4300 digits when converting between huge ints and strings (security measure against denial of service); change it with `sys.set_int_max_str_digits`.

### float

A float is a 64-bit IEEE 754 double. It cannot represent most decimal fractions exactly.

```python
print(0.1 + 0.2)           # 0.30000000000000004
print(0.1 + 0.2 == 0.3)    # False

import math
print(math.isclose(0.1 + 0.2, 0.3))   # True
```

Specials and rounding:

```python
float("inf"), float("-inf"), float("nan")
float("nan") == float("nan")   # False; use math.isnan(x)
round(2.5)   # 2    banker's rounding: ties go to the even neighbour
round(3.5)   # 4
round(3.14159, 2)   # 3.14
int(-3.9)    # -3   int() truncates toward zero
import sys
sys.float_info.max   # 1.7976931348623157e+308
1e3, 1.5e-3          # 1000.0, 0.0015
```

Never compare floats with `==` and never use them for money (see Decimal below).

---

## 6. Complex, Decimal and Fraction

### complex

```python
z = complex(1, 2)        # or 1 + 2j
print(z * 1j)            # (-2+1j)
print(abs(3 + 4j))       # 5.0
print(z.real, z.imag, z.conjugate())
```

Rarely needed in web work, but part of the core numeric tower.

### Decimal: exact decimal arithmetic

```python
from decimal import Decimal, getcontext, ROUND_HALF_UP

print(Decimal("0.1") + Decimal("0.2"))      # 0.3   (real output)
price = Decimal("19.99")
tax = (price * Decimal("0.0825")).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
print(tax)                                  # 1.65
getcontext().prec = 28                      # default precision
```

Always build `Decimal` from **strings** (or ints). `Decimal(0.1)` captures the float's binary error. Use it for **money**; databases map it to `NUMERIC`/`DECIMAL`.

### Fraction: exact rationals

```python
from fractions import Fraction

print(Fraction(1, 3) + Fraction(1, 6))   # 1/2   (real output)
print(Fraction("0.75"))                  # 3/4
print(float(Fraction(1, 8)))             # 0.125
```

Choosing a number type:

| Need | Type |
|---|---|
| Counting, IDs, indexes | `int` |
| Measurements, science, speed | `float` |
| Money, exact decimals | `Decimal` (or integer cents) |
| Exact ratios | `Fraction` |
| Signal processing, math | `complex` |

Mixed arithmetic promotes in the order `int` -> `float` -> `complex`. `Decimal` and `float` cannot be added directly (`TypeError`).

---

## 7. Booleans and Truthiness

`bool` has two values, `True` and `False`, and is a subclass of `int` (`True == 1`, `False == 0`).

```python
print(True + True)             # 2
print(isinstance(True, int))   # True
```

Every object has a **truth value**. These are **falsy**:

| Falsy values |
|---|
| `False`, `None` |
| `0`, `0.0`, `0j`, `Decimal(0)`, `Fraction(0)` |
| `""`, `[]`, `()`, `{}`, `set()`, `range(0)` |
| Objects whose `__bool__` returns False or whose `__len__` returns 0 |

Everything else is truthy, including `"0"`, `"False"`, `" "`, `[0]` and `[None]`.

```python
items = []
if not items:
    print("empty")      # idiomatic emptiness check

print(bool("False"))    # True: any non-empty string is truthy
```

Logical operators return **one of their operands**, not just a bool, and short-circuit:

```python
print(3 and 0)       # 0
print(0 or "x")      # x
print(None or [])    # []
name = user_input or "guest"          # default if empty
value = config.get("x") and config["x"].strip()
```

Real output: `3 and 0 -> 0`, `0 or 'x' -> x`, `None or [] -> []`.

`all(iterable)` and `any(iterable)` reduce a sequence to a bool:

```python
all([1, 2, 3])        # True
any(x > 2 for x in [1, 2, 3])   # True
all([])               # True  (vacuous truth)
any([])               # False
```

---

## 8. None

`None` is the single object of type `NoneType`. It represents "no value".

```python
result = None
print(type(None))          # <class 'NoneType'>
print(result is None)      # True; compare with `is`, never ==
```

- A function without `return` (or with bare `return`) returns `None`.
- Methods that mutate in place usually return `None`: `sorted_list = my_list.sort()` leaves `sorted_list` as `None`. This is a classic bug.
- `None` is falsy, but `if x:` also catches `0` and `""`. Use `if x is None:` when you mean "missing".
- Use `None` as the default for optional and mutable parameters (see the functions note).

```python
def find(users, name):
    for u in users:
        if u == name:
            return u
    # falls off the end: returns None

print(find(["a"], "z"))   # None
```

Type hint for "maybe a string": `str | None` (3.10+) or `Optional[str]`.

---

## 9. Strings Basics

A `str` is an **immutable** sequence of Unicode code points. Full treatment is in `02-python-strings-and-text-processing.md`; the basics:

```python
a = 'single'
b = "double"
c = """multi
line"""
print(len("héllo"))          # 5
print("py" + "thon")         # python
print("ab" * 3)              # ababab
print("Hello"[0], "Hello"[-1], "Hello"[1:3])   # H o el
print("hello".upper(), " x ".strip())
name, n = "Ada", 3
print(f"{name} has {n} items")
```

Strings cannot be changed in place:

```python
s = "hello"
try:
    s[0] = "J"
except TypeError as e:
    print(e)     # 'str' object does not support item assignment
s = "J" + s[1:]  # build a new string instead
```

Escape sequences: `\n` newline, `\t` tab, `\\` backslash, `\'`, `\"`, `\u00e9` Unicode. Prefix with `r` for raw strings (`r"C:\new"`).

---

## 10. Type Conversion

Python converts explicitly with constructor functions (casting).

```python
int("42")          # 42
int("ff", 16)      # 255
int(3.99)          # 3   truncates
float("3.5")       # 3.5
str(10)            # '10'
bool("")           # False
list("abc")        # ['a', 'b', 'c']
tuple([1, 2])      # (1, 2)
set([1, 1, 2])     # {1, 2}
dict([("a", 1)])   # {'a': 1}
bin(10), hex(255), oct(8)   # '0b1010', '0xff', '0o10'
chr(65), ord("A")  # 'A', 65
```

Failures raise `ValueError`:

```python
try:
    int("abc")
except ValueError as e:
    print(e)      # invalid literal for int() with base 10: 'abc'
```

`int("3.5")` also raises `ValueError`; use `int(float("3.5"))`.

Implicit conversion happens only between numeric types (`1 + 2.0 == 3.0`) and in boolean context.

Safe parsing helper, useful for user input and query strings:

```python
def to_int(text: str, default: int | None = None) -> int | None:
    try:
        return int(text.strip())
    except (ValueError, AttributeError):
        return default

print(to_int(" 42 "), to_int("x", 0), to_int("4.2"))   # 42 0 None
```

Note: `repr()` gives an unambiguous developer view, `str()` a readable one: `repr("a\n")` is `'a\n'` with quotes and escape; `str("a\n")` is the actual newline text.

---

## 11. Operators

### Arithmetic

`+ - * / // % **` and unary `-`. Also `@` (matrix multiplication, used by NumPy). `+` and `*` also work on sequences (concatenate, repeat).

### Comparison

`== != < > <= >=`. They can be **chained**:

```python
x = 5
print(1 < x < 10)       # True, equivalent to 1 < x and x < 10
print(1 < x > 3 != 4)   # True
```

`==` compares values (`__eq__`), `is` compares identity.

### Logical

`and`, `or`, `not`. Precedence: `not` > `and` > `or`. Short-circuit: the right side is evaluated only if needed.

### Bitwise (integers)

```python
a, b = 5, 3          # 0b101, 0b011
print(a & b)         # 1   AND
print(a | b)         # 7   OR
print(a ^ b)         # 6   XOR
print(~a)            # -6  NOT (two's complement: -(a+1))
print(1 << 4)        # 16  left shift
print(16 >> 2)       # 4   right shift
```

Real output matches. Uses: flags/permissions, masks, hashing. On sets, `&`, `|`, `^`, `-` mean intersection, union, symmetric difference, difference. In Python 3.9+ `|` merges dicts.

### Identity

`is`, `is not`: same object? Use for `None`, `True`, `False` and sentinels.

### Membership

`in`, `not in`: works on strings (substring), lists, tuples, sets, dicts (keys), ranges.

```python
print("a" in "abc")          # True
print(3 in [1, 2, 3])        # True
print("k" in {"k": 1})       # True (keys)
```

Membership in a `set` or `dict` is O(1) on average; in a `list` it is O(n).

### Assignment forms

`=`, `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=`, `&=`, `|=`, `^=`, `<<=`, `>>=`, and `:=`. Augmented assignment on a **mutable** object may modify it in place (`lst += [1]` extends the same list), while on an immutable one it rebinds (`s += "x"`).

```python
a = [1]; b = a
a += [2]
print(b)     # [1, 2]  same object mutated
t = (1,); u = t
t += (2,)
print(u)     # (1,)    new tuple created
```

---

## 12. Walrus Operator and Operator Precedence

The assignment expression `:=` (3.8+) assigns **and** returns a value inside an expression.

```python
if (n := len("hello")) > 3:
    print(n)              # 5   (real output)

print(f"{n=}")            # n=5  (self-documenting f-string, 3.8+)

# read in chunks until empty
while (chunk := file.read(1024)):
    process(chunk)

# avoid computing twice in a comprehension
results = [y for x in data if (y := expensive(x)) is not None]
```

Parenthesise it (`(n := ...)`) outside simple cases; it cannot be used as a bare statement `n := 5`.

Operator precedence, highest to lowest (summary):

| Level | Operators |
|---|---|
| 1 | `(...)`, `[...]`, `{...}`, attribute `.x`, call `f()`, subscript `x[i]` |
| 2 | `**` (right associative) |
| 3 | unary `+x`, `-x`, `~x` |
| 4 | `*`, `/`, `//`, `%`, `@` |
| 5 | `+`, `-` |
| 6 | `<<`, `>>` |
| 7 | `&` then `^` then `\|` |
| 8 | comparisons, `in`, `not in`, `is`, `is not` |
| 9 | `not` |
| 10 | `and` |
| 11 | `or` |
| 12 | `if else` ternary, `lambda`, `:=` |

`-2 ** 2` is `-4` because `**` binds tighter than unary minus. When unsure, add parentheses.

---

## 13. Input and Output

### Output with print

```python
print("a", "b")                 # a b
print("a", "b", sep="-")        # a-b
print("no newline", end="")
print("x", file=sys.stderr)     # needs: import sys
print(f"{3.14159:.2f}")         # 3.14
```

`print` writes to `sys.stdout`; output may be buffered when piped. Use `flush=True` or `python -u` when you need immediate output (for logs in containers, for instance). In real apps, prefer the `logging` module over `print`.

### Input

`input(prompt)` reads a line from stdin and **always returns a string**.

```python
name = input("Name: ")
age = int(input("Age: "))       # convert explicitly
```

Robust loop:

```python
while True:
    raw = input("Age: ").strip()
    try:
        age = int(raw)
        if age < 0:
            raise ValueError
        break
    except ValueError:
        print("Enter a non-negative whole number")
```

Other input sources for programs: command-line arguments (`sys.argv`, `argparse`), environment variables (`os.environ`), files, stdin pipes (`sys.stdin`), and in web apps, HTTP requests. Treat all external input as untrusted text that must be validated.

### File I/O preview

```python
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("hello\n")
with open("notes.txt", encoding="utf-8") as f:
    print(f.read())
```

`with` closes the file automatically. Always pass `encoding="utf-8"` explicitly for portable behaviour.

---

## 14. Object Identity and Mutability

Every object has an **identity** (`id(obj)`, its address in CPython), a **type** and a **value**.

```python
a = [1, 2]
b = a             # same object
c = [1, 2]        # equal value, different object
print(a is b)     # True
print(a is c)     # False
print(a == c)     # True
```

**Mutable** objects can change in place; **immutable** ones cannot.

| Immutable | Mutable |
|---|---|
| `int`, `float`, `complex`, `bool`, `str`, `bytes`, `tuple`, `frozenset`, `None` | `list`, `dict`, `set`, `bytearray`, most user-defined class instances |

Aliasing consequences:

```python
x = [1, 2]
y = x
y.append(3)
print(x)          # [1, 2, 3]  (real output); both names see the change

def add_item(lst):
    lst.append("new")      # mutates the caller's list

t = (1, [2])
try:
    t[0] = 3               # TypeError: 'tuple' object does not support item assignment
except TypeError as e:
    print(e)
t[1].append(99)            # allowed: the tuple holds a reference to a mutable list
print(t)                   # (1, [2, 99])
```

Immutability applies to the object itself; a tuple of lists is "shallowly" immutable. Only **hashable** objects (generally immutable) can be dict keys or set members:

```python
d = {(1, 2): "ok"}
# {[1, 2]: "no"}  -> TypeError: unhashable type: 'list'
```

Copy semantics are covered in the data structures note: `list(x)`, `x[:]`, `x.copy()` are shallow; `copy.deepcopy(x)` is deep.

Python passes arguments by **object reference** ("call by sharing"): the function receives a new name bound to the same object. Mutating it is visible to the caller; rebinding the parameter is not.

---

## 15. The Memory Model and Integer Caching

CPython memory management:

```
names (in namespaces)  ---references--->  objects on the heap
```

- Each object has a **reference count**. When it drops to zero the object is freed immediately.
- A **cyclic garbage collector** (`gc` module) handles reference cycles (a list that contains itself).
- `sys.getrefcount(obj)` returns the count (one higher than you expect, because the argument itself is a reference). `sys.getsizeof(obj)` returns the object's own size in bytes (real output on 3.9.6: `getsizeof(1)` is 28 and `getsizeof('a')` is 50; sizes vary by version and platform).
- `del name` removes a binding, not necessarily the object.

```python
import sys
x = []
print(sys.getrefcount(x))    # typically 2
y = x
print(sys.getrefcount(x))    # typically 3
```

### Small integer cache and interning

CPython preallocates the integers **-5 to 256** and reuses them, and interns many short identifier-like strings. This is an **implementation detail**, not a language guarantee.

```python
a = 256; b = 256
print(a is b)          # True   (cached)

a = int("1000"); b = int("1000")
print(a is b)          # False  (real output; separate objects)
print(a == b)          # True
```

Constants within one compiled code block may also be merged, so `x = 1000; y = 1000; x is y` can be `True` in a script and `False` in the REPL. Python 3.8+ emits a `SyntaxWarning` for `is` with a literal (seen locally: `"is" with a literal. Did you mean "=="?`).

Rule: **use `==` for values; use `is` only for `None`, `True`, `False` and sentinel objects.**

String interning can be forced with `sys.intern(s)`, which speeds up comparing many repeated strings.

Memory tips:

- Generators and iterators avoid building large lists.
- `__slots__` shrinks instances of classes with many objects.
- `tracemalloc` shows where memory is allocated; `sys.getsizeof` does not count referenced objects (no deep size).

---

## 16. Constants

Python has **no true constants**. By convention, `UPPER_SNAKE_CASE` marks a name that must not be rebound:

```python
MAX_RETRIES = 3
PI = 3.14159
BASE_URL = "https://api.example.com"
```

Ways to enforce intent:

```python
from typing import Final
TIMEOUT: Final = 30          # type checkers flag reassignment (3.8+)

from enum import Enum
class Status(Enum):
    ACTIVE = "active"
    DISABLED = "disabled"

# immutable collections for fixed data
ALLOWED_METHODS = ("GET", "POST")
ROLES = frozenset({"admin", "user"})

from types import MappingProxyType
CONFIG = MappingProxyType({"debug": False})   # read-only view of a dict
```

`Final` is enforced only by type checkers, not at run time. Built-in constants: `True`, `False`, `None`, `Ellipsis` (`...`), `NotImplemented`, `__debug__`. The `math` module provides `math.pi`, `math.e`, `math.inf`, `math.nan`, `math.tau`.

In web apps put configuration in environment variables or a settings module, not scattered literals.

---

## 17. Common Mistakes and Gotchas

| Mistake | Fix |
|---|---|
| `if x == None:` | `if x is None:` |
| `0.1 + 0.2 == 0.3` | `math.isclose` or `Decimal` |
| Using `is` for numbers or strings | `==` |
| `a = b = []` thinking they are independent | Create separate lists: `a, b = [], []` |
| `lst = lst.sort()` yields `None` | `lst.sort()` in place, or `lst = sorted(lst)` |
| `input()` returns `str` | Convert with `int()`/`float()` |
| Naming a variable `list`, `str`, `id`, `max`, `sum` | Choose different names |
| Using float for money | `Decimal` or integer cents |
| Integer division surprise from Python 2 habits | `/` is always true division; `//` floors |
| Mutable object shared through assignment | `copy.copy` / `copy.deepcopy` |
| `bool("False")` is `True` | Parse explicitly: `s.lower() in {"true", "1", "yes"}` |
| Forgetting `:` or indentation | Read the traceback line number and the line above it |

---

## Quick Cheat Sheet

```python
x = 10; y = 3.5; s = "hi"; ok = True; nothing = None
type(x); isinstance(x, int)
7 / 2   # 3.5      7 // 2  # 3      7 % 2  # 1      2 ** 10  # 1024
int("5"), float("1.5"), str(3), bool(0), list("ab")
a, b = b, a                      # swap
first, *rest = [1, 2, 3]
1 < x < 10                       # chained comparison
x is None; x is not None         # identity
"a" in "abc"                     # membership
if (n := len(s)) > 2: ...        # walrus (3.8+)
name = input("Name: ")           # always str
print(a, b, sep=", ", end="\n")
```

| Concept | Rule |
|---|---|
| Typing | Dynamic and strong |
| Falsy | `False None 0 0.0 "" [] () {} set()` |
| `==` vs `is` | Value vs identity |
| Immutable | int, float, str, tuple, frozenset, bytes, bool, None |
| Mutable | list, dict, set, bytearray, custom objects |
| Money | `Decimal`, built from strings |
| Constants | `UPPER_CASE` convention, `Final` for type checkers |
| Small int cache | -5..256 in CPython (implementation detail) |

---

## Practice Questions

**1. What does `print(0.1 + 0.2 == 0.3)` print and why? How do you compare correctly?**

<details><summary>Answer</summary>

It prints `False`. Floats are binary IEEE 754 doubles and cannot represent 0.1 or 0.2 exactly; the sum is `0.30000000000000004`. Use `math.isclose(0.1 + 0.2, 0.3)` or use `Decimal("0.1") + Decimal("0.2")`, which gives exactly `0.3`.

</details>

**2. What is the output of the following and why?**

```python
a = [1, 2]
b = a
b.append(3)
print(a)
```

<details><summary>Answer</summary>

`[1, 2, 3]`. Assignment binds a second name to the same list object, and `append` mutates that object in place, so both names see the change. Use `b = a.copy()` for an independent shallow copy.

</details>

**3. List the falsy values in Python and say what `bool("False")` returns.**

<details><summary>Answer</summary>

Falsy: `False`, `None`, zero of any numeric type, and empty containers or strings (`""`, `[]`, `()`, `{}`, `set()`, `range(0)`), plus objects whose `__bool__` returns False or `__len__` returns 0. `bool("False")` is `True` because it is a non-empty string.

</details>

**4. What does `-7 // 2` evaluate to, and what about `-7 % 2`?**

<details><summary>Answer</summary>

`-4` and `1`. Floor division rounds toward negative infinity, and the modulo result has the sign of the divisor so that `(a // b) * b + a % b == a`: `(-4 * 2) + 1 == -7`.

</details>

**5. Why should you use `is None` instead of `== None`?**

<details><summary>Answer</summary>

`None` is a singleton, so identity is the exact and fastest test. `==` can be overridden by a class's `__eq__` (for example by NumPy arrays or ORM expressions) and give a non-boolean or wrong result. `is None` cannot be overridden.

</details>

**6. What is the result of `3 and 0`, `0 or "x"` and `None or []`?**

<details><summary>Answer</summary>

`0`, `"x"` and `[]`. `and` returns the first falsy operand (or the last one if all are truthy); `or` returns the first truthy operand (or the last one if all are falsy). They return operands, not necessarily booleans.

</details>

**7. Why does this raise an error, and why is `t[1].append(99)` allowed?**

```python
t = (1, [2])
t[0] = 3
```

<details><summary>Answer</summary>

Tuples are immutable, so item assignment raises `TypeError: 'tuple' object does not support item assignment`. The tuple only holds references; the list inside it is a separate mutable object, so `t[1].append(99)` works and the tuple becomes `(1, [2, 99])`.

</details>

**8. Explain the small integer cache. Is it safe to rely on `a is b` for equal integers?**

<details><summary>Answer</summary>

CPython preallocates and reuses the integer objects from -5 to 256, so two names bound to such values often share one object. This is an implementation detail; larger ints may or may not be shared (`int("1000") is int("1000")` was `False` locally). Never rely on `is` for numbers or strings; use `==`.

</details>

**9. When would you choose `Decimal` over `float`, and how should you construct it?**

<details><summary>Answer</summary>

Use `Decimal` for money and any case that requires exact decimal arithmetic and controlled rounding. Construct it from strings or integers (`Decimal("0.1")`), because `Decimal(0.1)` copies the float's binary representation error. Round with `quantize` and an explicit rounding mode.

</details>

**10. What does the walrus operator do? Show a use that avoids computing a value twice.**

<details><summary>Answer</summary>

`:=` (Python 3.8+) assigns a value to a name as part of an expression and yields that value. Example: `if (n := len(items)) > 10: print(f"too many: {n}")`, or in a comprehension `[y for x in data if (y := f(x)) is not None]`, where `f(x)` is called once per element instead of twice.

</details>
