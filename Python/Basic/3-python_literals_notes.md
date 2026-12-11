# Python Literals and Constants
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [What are Literals?](#1-what-are-literals)
2. [Integer Literals](#2-integer-literals)
3. [Float Literals](#3-float-literals)
4. [Boolean Literals](#4-boolean-literals)
5. [Complex Literals](#5-complex-literals)
6. [String Literals](#6-string-literals)
7. [Special / Singleton Literals: `None`](#7-special--singleton-literals-none)
8. [Collection Literals](#8-collection-literals)
9. [Quick Cheat Sheet](#9-quick-cheat-sheet)
10. [Practice Questions](#10-practice-questions)

---

## 1. What are Literals?

A **literal** is a **fixed value written directly in the program**. It is also called a **constant value**, because the value itself never changes.

```python
a = 10                      # 10 is a literal
b = 5                       # 5 is a literal
c = a + b                   # a, b, c are variables (not literals)
d = input('Enter name: ')   # 'Enter name: ' is a string literal
```

- The direct values used in the program (`10`, `5`, `'Enter name: '`) are called **literals**.
- Variables (`a`, `b`, `c`, `d`) are **names** that refer to data. They are not literals.

### Types of Literals

| Literal Type | Example |
|--------------|---------|
| Integer | `201`, `-15`, `0b1010` |
| Float | `9.75`, `12E2` |
| Boolean | `True`, `False` |
| Complex | `4 + 5j` |
| String | `"Alexa"`, `'Alexa'` |
| Special | `None` |
| Collection | `[1, 2]`, `(1, 2)`, `{1, 2}`, `{'a': 1}` |

### Literal vs Variable vs Constant

| Term | Meaning | Example |
|------|---------|---------|
| Literal | A fixed value written directly in code | `10`, `'hello'` |
| Variable | A name that refers to data; the value can change | `age = 10` |
| Constant | A value that should not change | `PI = 3.14` |

> **Note:** Python has **no built-in constant keyword** (unlike `const` in C++/JavaScript or `final` in Java). By convention, constants are written in **UPPERCASE** names (`PI = 3.14159`, `MAX_SIZE = 100`), and programmers agree not to change them.

- Each literal, when executed, produces an **object** of a specific type. Check it with `type()`.
- A negative number such as `-15` is technically the unary minus operator applied to the literal `15`.

```python
print(type(10))        # <class 'int'>
print(type(10.0))      # <class 'float'>
print(type('10'))      # <class 'str'>
print(type(5j))        # <class 'complex'>
print(type(None))      # <class 'NoneType'>
print(type(b'10'))     # <class 'bytes'>
```

- Python's compiler may **fold constants**: `2 * 3` is computed at compile time and stored as `6`.
- Immutable literals may be **shared** by the interpreter (small ints, short strings), while a mutable literal such as `[]` creates a **new object every time** it is evaluated.

```python
print([] is [])        # False  (two different lists)
print({} == {})        # True   (equal, but still two different dicts)
```

- Use `ast.literal_eval()` to safely turn a string that holds a literal into a real object, without the danger of `eval()`:

```python
import ast

print(ast.literal_eval("[1, 2, {'a': 3}]"))    # [1, 2, {'a': 3}]
print(ast.literal_eval("0x1F"))                # 31
# ast.literal_eval("__import__('os')")         # ValueError: malformed node or string
```

---

## 2. Integer Literals

Whole numbers, positive or negative, with no decimal point.

```python
a = 201
b = 13524198
c = 13_342_2412     # underscore used for readability
```

### Underscore rules
- The underscore `_` can be used **between digits** to make long numbers readable.
- Python ignores the underscores.
- It **cannot** come at the **start** or **end** of a number, or be doubled (`1__0`).

```python
c = 13_342_2412     # valid  -> 133422412
d = 234_            # wrong  -> SyntaxError (underscore at the end)
e = _342            # wrong  -> treated as a variable name, gives NameError
```

```python
print(1_000_000)    # 1000000
```

### Integer literal formats (number systems)

An integer literal can be written in **four forms**: decimal, binary, octal and hexadecimal.

| Number System | Base | Digits Allowed | Prefix | Example (for 10) |
|---------------|------|----------------|--------|------------------|
| **Decimal** | 10 | `0` to `9` | none | `10` |
| **Binary** | 2 | `0, 1` | `0b` or `0B` | `0b1010` |
| **Octal** | 8 | `0` to `7` | `0o` or `0O` | `0o12` |
| **Hexadecimal** | 16 | `0-9` and `A-F` | `0x` or `0X` | `0xA` |

```python
a = 10        # decimal
b = 0b1010    # binary
c = 0o12      # octal
d = 0xA       # hexadecimal

print(a, b, c, d)    # 10 10 10 10   (Python always prints in decimal)
```

All four literals above represent the **same value**, 10.

### Digits in each system

- **Decimal** = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
- **Binary** = {0, 1}
- **Octal** = {0, 1, 2, 3, 4, 5, 6, 7}
- **Hexadecimal** = {0-9, A, B, C, D, E, F}, where A=10, B=11, C=12, D=13, E=14, F=15

### Invalid examples

```python
a = 0b102     # wrong: binary allows only 0 and 1
b = 0o18      # wrong: octal allows only 0 to 7
c = 0xG5      # wrong: G is not a hex digit
d = 012       # wrong in Python 3: use 0o12
```

### Conversion table (0 to 17)

| Decimal | Binary | Octal | Hexadecimal |
|:-------:|:------:|:-----:|:-----------:|
| 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 |
| 2 | 10 | 2 | 2 |
| 3 | 11 | 3 | 3 |
| 4 | 100 | 4 | 4 |
| 5 | 101 | 5 | 5 |
| 6 | 110 | 6 | 6 |
| 7 | 111 | 7 | 7 |
| 8 | 1000 | 10 | 8 |
| 9 | 1001 | 11 | 9 |
| 10 | 1010 | 12 | A |
| 11 | 1011 | 13 | B |
| 12 | 1100 | 14 | C |
| 13 | 1101 | 15 | D |
| 14 | 1110 | 16 | E |
| 15 | 1111 | 17 | F |
| 16 | 10000 | 20 | 10 |
| 17 | 10001 | 21 | 11 |

> **Correction:** In the original notes, `17 -> 1001` was written for binary. The correct binary of 17 is **10001** (`1001` is 9). Octal of 17 is **21**, which was correct.

### How to convert decimal to another base
Divide repeatedly by the base and read the remainders **from bottom to top**.

**Example: 17 to binary**

```
17 / 2 = 8  remainder 1
 8 / 2 = 4  remainder 0
 4 / 2 = 2  remainder 0
 2 / 2 = 1  remainder 0
 1 / 2 = 0  remainder 1
```
Reading from bottom to top: **10001**

**Example: 17 to octal** (divide by 8): 17 / 8 = 2 remainder 1, then 2 / 8 = 0 remainder 2, so **21**

**Example: 17 to hex** (divide by 16): 17 / 16 = 1 remainder 1, then 1 / 16 = 0 remainder 1, so **11**

### Converting using built-in functions

```python
x = 10
print(bin(x))     # 0b1010
print(oct(x))     # 0o12
print(hex(x))     # 0xa

print(int('1010', 2))    # 10  (binary string to decimal)
print(int('12', 8))      # 10
print(int('A', 16))      # 10
```

### More underscore and prefix details

```python
print(0xFF_FF)          # 65535
print(0b1111_0000)      # 240    (group bits in fours)
print(0x_ff)            # 255    (an underscore is allowed right after the base prefix)
print(0xff == 0XFF)     # True   (prefix and digits are case-insensitive)
print(0)                # 0
print(00)               # 0      (zeros only is allowed; 007 is a SyntaxError)
```

### Formatting numbers in other bases

```python
n = 255
print(f"{n:b}")       # 11111111
print(f"{n:o}")       # 377
print(f"{n:x}")       # ff
print(f"{n:#x}")      # 0xff
print(f"{n:08b}")     # 11111111
print(f"{5:08b}")     # 00000101
print(f"{1234567:,}") # 1,234,567
```

### Integers are objects, and size is unlimited

```python
print(12345678901234567890 * 98765432109876543210)
# 1219326311370217952237463801111263526900
print((255).bit_length())    # 8
print(10 .bit_length())      # 4   (a space, or parentheses, is needed: 10.bit_length() is a SyntaxError)
```

---

## 3. Float Literals

Numbers **with a decimal point**, or written in **exponent (scientific) form**.

```python
a = 9.75
b = 15.0
c = 12E2          # 12 x 10^2    = 1200.0
d = 125.5e-2      # 125.5 x 10^-2 = 1.255
e = 12_5.6_8      # underscores for readability -> 125.68
```

> **Correction:** `125.5e-2` equals **1.255** (not 0.125). It means 125.5 x 10^-2 = 125.5 / 100 = 1.255.

### Exponent form

```
12E2     = 12 x 10^2    = 1200.0
125.5e-2 = 125.5 x 10^-2 = 1.255
```

- `E` or `e` both work.
- The result of an exponent literal is always a **float** (`12E2` is `1200.0`, not `1200`).

### Underscore rules for floats

```python
e = 12_5.6_8      # valid
f = 5_._6         # wrong -> underscore cannot be next to the decimal point
g = 5._6          # wrong
h = 5_.6          # wrong
```

Underscores are allowed **only between digits**.

### Shorthand forms

```python
print(.5)          # 0.5   (leading zero can be omitted)
print(5.)          # 5.0   (trailing zero can be omitted)
print(1e3)         # 1000.0
print(1_000.000_1) # 1000.0001
print(2e-3)        # 0.002
print(type(1e3))   # <class 'float'>
```

```python
print(0.1 + 0.2)          # 0.30000000000000004  (a float literal is stored in binary, so it is approximate)
print(1e400)              # inf   (too big for a float: becomes infinity)
print(1.5e300 * 1e10)     # 1.5e+310 is too big -> inf
print(float('inf'), float('nan'))   # inf nan   (inf and nan have no literal; build them with float())
print(1_0e1_0)            # 100000000000.0  (underscores also work inside the exponent)
```

- Float literals are always **base 10**. Binary/octal/hex forms exist for `int` only (`0b1.1` is invalid).
- `float.hex()` shows the exact binary value: `(0.1).hex()` gives `'0x1.999999999999ap-4'`.
- For exact decimals, use `decimal.Decimal('0.1')` with a **string**, not the float literal `0.1`.

---

## 4. Boolean Literals

Only two values: **`True`** and **`False`** (first letter must be capital).

```python
a = True
b = False

a = true       # wrong -> NameError
b = Flalse     # wrong -> NameError (spelling mistake and wrong case)
b = false      # wrong -> NameError
```

- `True` has the integer value `1`, and `False` has the integer value `0`.

```python
print(True + 1)      # 2
print(False + 5)     # 5
```

- `True` and `False` are **keywords**, so they cannot be assigned to (`True = 5` is a SyntaxError).
- They are literals of type `bool`, a subclass of `int`.

```python
print(type(True))            # <class 'bool'>
print(isinstance(True, int)) # True
print(True * 10)             # 10
print(sum([True, True, False]))   # 2
```

- `True` and `False` are **singletons**: there are only ever two `bool` objects, so `x is True` works (although `if x:` is the usual style).
- `True == 1` but `True is not 1`: equal in value, different objects. Do not mix them as dict keys, because `True` and `1` collide.

```python
d = {1: 'one'}
d[True] = 'bool'
print(d)           # {1: 'bool'}
print(1 == True)   # True
```

---

## 5. Complex Literals

Written in the form **`a + bj`**, where `a` is the real part and `b` is the imaginary part.

```python
a = 4 + 5j
b = 12 + 14j
c = 1_2 + 1_4j        # underscores allowed
d = 1.4 + 2.5j        # float parts allowed

print(a, b, c, d)
# (4+5j) (12+14j) (12+14j) (1.4+2.5j)
```

> **Correction:** `12 + 14 j` (with a space before `j`) is a **SyntaxError**. The `j` must be attached to the number: `14j`.

- Use `j` (or `J`), not `i`.

- Technically, only `5j` is the literal (an imaginary literal). `4 + 5j` is an expression that adds an integer and an imaginary number to produce a complex number.
- Both parts are stored as floats internally.

```python
print(a.real)    # 4.0
print(a.imag)    # 5.0
```

```python
print(type(5j))        # <class 'complex'>
print(5j * 5j)         # (-25+0j)
print(2.5J)            # 2.5j
print(1e2j)            # 100j   (exponent form works for the imaginary part)
print(1_0j)            # 10j
print(complex(4, 5) == 4 + 5j)   # True
# 5i                   # SyntaxError: there is no 'i' suffix
# 0b1j                 # SyntaxError: only decimal digits before j
```

- A bare variable name cannot be used as the imaginary part: `x = 5; x j` is invalid, use `complex(0, x)` or `x * 1j`.

---

## 6. String Literals

A sequence of characters enclosed in **quotes**.

```python
name = "Alexa"       # double quotes
name = 'Alexa'       # single quotes
name = '''Alexa'''   # triple quotes
```

| Quotes | Use |
|--------|-----|
| `' '` | Single-line string |
| `" "` | Single-line string (useful when text contains `'`) |
| `''' '''` or `""" """` | **Multi-line** strings and docstrings |

```python
msg = "It's a nice day"          # a single quote inside double quotes

para = '''This is line one.
This is line two.
This is line three.'''
print(para)
# This is line one.
# This is line two.
# This is line three.
```

### Escape sequences

| Sequence | Meaning |
|----------|---------|
| `\n` | New line |
| `\t` | Tab |
| `\\` | Backslash |
| `\'` | Single quote |
| `\"` | Double quote |

```python
print("Hello\nWorld")
# Hello
# World
```

### Raw strings and f-strings

```python
path = r"C:\new\test"          # raw string: backslashes are not treated as escapes
name = "Alexa"
print(f"Hello, {name}")         # f-string -> Hello, Alexa
```

### More escape sequences

| Sequence | Meaning |
|----------|---------|
| `\r` | Carriage return |
| `\0` | Null character |
| `\xhh` | Character with hex value `hh` (`'\x41'` is `'A'`) |
| `\uXXXX` | Unicode character, 4 hex digits (`'\u00e9'` is `'é'`) |
| `\UXXXXXXXX` | Unicode character, 8 hex digits |
| `\N{name}` | Unicode character by name (`'\N{GREEK SMALL LETTER ALPHA}'` is `'α'`) |

```python
print('\x41\u00e9')                     # Aé
print('Name:\tAlexa')                   # Name:	Alexa
print(len('a\nb'))                      # 3   (\n counts as one character)
print('\N{GREEK SMALL LETTER ALPHA}')   # α
```

### Raw strings in more detail

```python
print(r"C:\new\test")      # C:\new\test
print("C:\new\test")       # C:
                           # ew	est   (\n and \t were treated as escapes)
print(r"\d+\.\d+")         # \d+\.\d+   (handy for regular expressions)
```

A raw string **cannot end with a single backslash**:

```python
# s = r"C:\folder\"        # SyntaxError: the \" escapes the quote
s = r"C:\folder" "\\"      # workaround
print(s)                   # C:\folder\
```

### f-strings

```python
x = 3.14159
name = "Alexa"
print(f"{name} has {len(name)} letters")   # Alexa has 5 letters
print(f"{x:.2f}")                          # 3.14
print(f"{name!r}")                         # 'Alexa'
print(f"{1 + 2}")                          # 3   (any expression works)
```

### Triple-quoted strings

```python
text = """Line 1
  Line 2"""
print(text)
# Line 1
#   Line 2
print(repr(text))      # 'Line 1\n  Line 2'   (newline and indent are kept)
```

### String literal prefixes

| Prefix | Kind | Example |
|--------|------|---------|
| none / `u` | normal `str` (Unicode) | `'abc'`, `u'abc'` |
| `r` / `R` | raw string | `r'\n'` |
| `f` / `F` | formatted string | `f'{x}'` |
| `b` / `B` | `bytes` | `b'abc'` |
| `rb`, `br`, `fr`, `rf` | combinations (any order, any case) | `rb'\x00'`, `fr'{x}\d'` |

```python
x = 5
print(fr"\d{x}")           # \d5      (raw + f-string)
print(rb"\n")              # b'\\n'   (raw bytes: backslash and n)
```

### Bytes literals

```python
b = b'abc'
print(b)           # b'abc'
print(b[0])        # 97
print(b'\x41\x42') # b'AB'
# b'é'             # SyntaxError: bytes can only contain ASCII literal characters
print('é'.encode('utf-8'))   # b'\xc3\xa9'
```

### Implicit concatenation

Adjacent string literals are joined at compile time (no `+` needed). This only works for **literals**, not for variables.

```python
s = 'Hello, ' 'World'
print(s)                     # Hello, World

long_text = (
    "This is a long sentence "
    "split across several lines "
    "inside parentheses."
)
print(long_text)             # This is a long sentence split across several lines inside parentheses.

# a = 'x'; a 'y'            # SyntaxError: variables cannot be juxtaposed
```

A common bug: forgetting a comma in a list joins the neighbouring strings.

```python
items = ['a', 'b' 'c', 'd']
print(items)                 # ['a', 'bc', 'd']
```

### Line continuation inside a string

```python
s = 'abc\
def'
print(s)                     # abcdef   (backslash at the end of the line removes the newline)
```

### Other details

- Strings are **immutable** and Unicode (`str`); a 1-character string is still a `str` (there is no `char` type).
- Unrecognised escapes such as `'\d'` still work, but give a `SyntaxWarning` in recent Python (3.12+, earlier a `DeprecationWarning`). Use a raw string.
- Since Python 3.12, f-strings may reuse the same quote type inside the braces; before that, use a different quote type: `f"{d['key']}"`.
- Debug form: `f"{x=}"` prints `x=5`.

```python
x = 5
print(f"{x=}")               # x=5
print('ab' * 2)              # abab
print('a' 'b' * 2)           # abab   (concatenated first to 'ab', then repeated)
```

---

## 7. Special / Singleton Literals: `None`

`None` represents **"no value"** or "nothing".

```python
result = None
print(result)           # None
print(type(result))     # <class 'NoneType'>
```

- `None` is a **keyword**, so it cannot be reassigned.
- It is falsy, and a function without `return` gives back `None`.
- Test with `is None` (not `== None`).

```python
def nothing():
    pass

print(nothing())            # None
print(bool(None))           # False
print(result is None)       # True
# None = 5                  # SyntaxError: cannot assign to None
```

`None`, `True`, `False` and `...` (Ellipsis) are **singletons**: only one object of each exists in a program.

```python
print(None is None)          # True
print(type(...))             # <class 'ellipsis'>
print(...)                   # Ellipsis
print(... is Ellipsis)       # True

def todo():
    ...                      # placeholder body, like pass
```

- `NotImplemented` is a related built-in singleton used by operator methods (it is a built-in constant, not a literal).
- Because `None` is a singleton, `is` is both correct and faster than `==`.

---

## 8. Collection Literals

```python
l = [1, 2, 3]                 # list literal
t = (1, 2, 3)                 # tuple literal
s = {1, 2, 3}                 # set literal
d = {'a': 1, 'b': 2}          # dictionary literal
```

```python
print(type([]), type(()), type({}), type({1}))
# <class 'list'> <class 'tuple'> <class 'dict'> <class 'set'>

empty_set = set()             # {} is an empty dict, so use set() for an empty set
single = (1,)                 # one-element tuple needs a comma
no_paren = 1, 2, 3            # parentheses are optional: this is a tuple
print(no_paren)               # (1, 2, 3)
print({1, 2, 2, 3})           # {1, 2, 3}  (duplicates are dropped)
```

Literals can be nested, unpacked and built with comprehensions:

```python
a = [1, 2]
b = [0, *a, 3]                       # unpack into a list literal
print(b)                             # [0, 1, 2, 3]

d1 = {'x': 1}
d2 = {**d1, 'y': 2}                  # unpack into a dict literal
print(d2)                            # {'x': 1, 'y': 2}

data = {'ids': [1, 2], 'pos': (3, 4), 'tags': {'a', 'b'}}
print(data['pos'][1])                # 4

print({x * x for x in range(4)})     # {0, 1, 4, 9}  (set comprehension)
print([x * 2 for x in range(3)])     # [0, 2, 4]
```

- Mutable collection literals (`[]`, `{}`, `{1}`) create a **new object each time** they are evaluated; the empty tuple `()` is a shared immutable object in CPython.
- Set elements and dict keys must be hashable: `{[1], 2}` raises `TypeError`.

```python
def bad(x, bucket=[]):      # the [] literal is evaluated once, at definition time
    bucket.append(x)
    return bucket

print(bad(1), bad(2))       # [1, 2] [1, 2]   (same list shared by both calls)
```

---

## 9. Quick Cheat Sheet

- A **literal** is a fixed value written directly in the code (`10`, `9.75`, `True`, `4+5j`, `'Alexa'`).
- Types: integer, float, boolean, complex, string, bytes, `None`, plus collections.
- Integer literals come in four forms: **decimal, binary (`0b`), octal (`0o`) and hexadecimal (`0x`)**.
- 10 in different forms: `10`, `0b1010`, `0o12`, `0xA`.
- 17 in binary is `10001`, in octal `21`, and in hex `11`.
- Leading zeros (`012`) are a SyntaxError in Python 3.
- Underscores (`_`) can be used **between digits only** (and right after a base prefix), to make numbers readable.
- Float literals support exponent form: `12E2 = 1200.0` and `125.5e-2 = 1.255`; `.5` and `5.` are valid.
- Boolean literals are `True` and `False` (capital first letter); they behave as `1` and `0`.
- Complex literals use `j` attached to the number: `4 + 5j`.
- Strings can use `' '`, `" "` or `''' '''`; prefixes: `r` raw, `f` formatted, `b` bytes.
- Adjacent string literals are concatenated automatically: `'a' 'b'` is `'ab'`.
- `None`, `True`, `False` and `...` are singletons; test `None` with `is`.
- `[]`, `()`, `{}`: list, tuple and dict; an empty set needs `set()`.
- Python has no true constants; by convention, UPPERCASE names are used for them.

---

## 10. Practice Questions

1. Which of these are literals: `a`, `10`, `'hi'`, `a + b`, `None`?
2. Write the number 10 as a binary, an octal and a hexadecimal literal.
3. What is the value of `0b1111_0000`, and why are underscores allowed?
4. Why is each invalid: `0b102`, `012`, `234_`, `12 + 14 j`?
5. What is `125.5e-2`, and what is its type? What does `12E2` print?
6. What does `print(r"a\nb")` display compared with `print("a\nb")`?
7. Why does `r"C:\folder\"` cause a SyntaxError, and how can you fix it?
8. What is the value of `['a', 'b' 'c']`?
9. How do you write an empty set literal and a one-element tuple?
10. Why does `print(bad(1), bad(2))` give `[1, 2] [1, 2]` for `def bad(x, bucket=[]): bucket.append(x); return bucket`?

<details>
<summary>Answers</summary>

1. `10`, `'hi'` and `None` are literals. `a` is a variable name and `a + b` is an expression.
2. `0b1010`, `0o12`, `0xA` (all equal to 10).
3. `240`. Underscores are ignored by Python and only make long numbers easier to read; they are allowed between digits (and right after the base prefix).
4. `0b102`: binary allows only 0 and 1. `012`: leading zeros are not allowed in Python 3 (use `0o12`). `234_`: underscore at the end. `12 + 14 j`: the `j` must be attached to the number (`14j`).
5. `1.255`, a `float`. `12E2` prints `1200.0`.
6. The raw string prints `a\nb` literally; the normal string prints `a` and `b` on two lines.
7. The final `\"` escapes the quote, so the string never ends. Fix: `r"C:\folder" "\\"`, or use a normal string `"C:\\folder\\"`.
8. `['a', 'bc']`, because adjacent string literals are concatenated (the comma is missing).
9. `set()` (since `{}` is an empty dict) and `(1,)`.
10. The default `[]` is created once when the function is defined, so both calls append to the same list. Use `bucket=None` and create a new list inside the function.

</details>
