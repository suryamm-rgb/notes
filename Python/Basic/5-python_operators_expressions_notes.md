# Python Operators and Expressions
### Concepts explained step by step, from the basics to advanced

**Topics:** Types of operators, Arithmetic operators, Assignment & augmented assignment, Expressions, Operator precedence, Associativity, Parentheses, Evaluation order, Input from keyboard, Programs using formulas (area, unit conversion, displacement, cuboid, quadratic roots)

---

## Table of Contents
1. [What is an Operator?](#1-what-is-an-operator)
2. [Types of Operators in Python](#2-types-of-operators-in-python)
3. [Arithmetic Operators](#3-arithmetic-operators)
4. [Assignment & Augmented Assignment](#4-assignment--augmented-assignment)
5. [Expressions](#5-expressions)
6. [Precedence of Operators](#6-precedence-of-operators)
7. [Associativity of Operators](#7-associativity-of-operators)
8. [Importance of Parentheses `( )`](#8-importance-of-parentheses--)
9. [Order of Evaluation](#9-order-of-evaluation)
10. [Input from the Keyboard](#10-input-from-the-keyboard)
11. [Programs Using Formulas](#11-programs-using-formulas)
12. [Formula Summary](#12-formula-summary)
13. [Quick Cheat Sheet](#13-quick-cheat-sheet)
14. [Practice Questions](#14-practice-questions)

---

## 1. What is an Operator?

```python
a = 10
b = 20
c = a + b
```

- `a` and `b` are called **operands** (the values the operator works on).
- `+` is called the **operator** (the symbol that performs the operation).
- `c = a + b` is a statement; `a + b` is an **expression**.

### Classification by number of operands

| Kind    | Operands | Example            |
| ------- | :------: | ------------------ |
| Unary   |    1     | `-a`               |
| Binary  |    2     | `a + b`            |
| Ternary |    3     | `x if cond else y` |

```python
a = 7
print(-a)                              # -7        unary
print(a + 3)                           # 10        binary
print("odd" if a % 2 else "even")      # odd       ternary (conditional expression)
```

### Operators are method calls

Behind the scenes, `a + b` calls `a.__add__(b)`. The `operator` module exposes each operator as a function, and your own classes can define operators (operator overloading).

```python
import operator

print(operator.add(2, 3))      # 5
print(operator.mul(4, 5))      # 20
print((2).__add__(3))          # 5

class Vec:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __add__(self, other):
        return Vec(self.x + other.x, self.y + other.y)
    def __repr__(self):
        return f"Vec({self.x}, {self.y})"

print(Vec(1, 2) + Vec(3, 4))   # Vec(4, 6)
```

---

## 2. Types of Operators in Python

| #   | Type                        | Operators                                           | Purpose                                               |
| --- | --------------------------- | --------------------------------------------------- | ----------------------------------------------------- |
| 1   | **Arithmetic**              | `+  -  *  /  //  %  **`                             | Mathematical calculations                             |
| 2   | **Assignment**              | `=  +=  -=  *=  /=  //=  %=  **=`                   | Assign / update values                                |
| 3   | **Unary minus**             | `-`                                                 | Change the sign of a number                           |
| 4   | **Relational** (comparison) | `==  !=  >  <  >=  <=`                              | Compare values, result is `True`/`False`              |
| 5   | **Logical**                 | `and  or  not`                                      | Combine conditions                                    |
| 6   | **Bitwise**                 | `&  \|  ^  ~  <<  >>`                               | Work on individual bits                               |
| 7   | **Membership**              | `in  not in`                                        | Check whether a value is present in a collection      |
| 8   | **Identity**                | `is  is not`                                        | Check whether two names refer to the same object      |
| 9   | **Special**                 | (identity and membership are commonly grouped here) | Special-purpose checks                                |
| 10  | **Mathematical**            | `math` module functions                             | `sqrt()`, `pow()`, `floor()`, `ceil()`, `factorial()` |

### Quick examples of each type

```python
# Assignment
x = 10
x += 5            # x = x + 5  -> 15

# Unary minus
a = 7
print(-a)         # -7

# Relational
print(10 > 5)     # True
print(10 == 5)    # False

# Logical
print(10 > 5 and 3 < 1)    # False
print(10 > 5 or 3 < 1)     # True
print(not True)            # False

# Bitwise
print(5 & 3)      # 1   (101 & 011 = 001)
print(5 | 3)      # 7   (101 | 011 = 111)
print(5 << 1)     # 10  (shift left)

# Membership
print(3 in [1, 2, 3])        # True
print('a' not in 'hello')    # True

# Identity
p = [1, 2]
q = p
print(p is q)     # True (same object)

# Mathematical (math module)
import math
print(math.sqrt(16))      # 4.0
print(math.factorial(5))  # 120
```

> Relational, logical, bitwise, membership and identity operators are covered in detail separately (see `8-python_comparison_operators.md`). This note focuses on **arithmetic operators** and **expressions**.

### Bitwise basics (pointer to file 8)

Bitwise operators work on the binary form of integers. Quick reference (full coverage in `8-python_comparison_operators.md`):

```python
print(5 & 3)     # 1    AND
print(5 | 3)     # 7    OR
print(5 ^ 3)     # 6    XOR
print(~5)        # -6   NOT  (~x == -x - 1)
print(5 << 1)    # 10   shift left  (x * 2)
print(5 >> 1)    # 2    shift right (x // 2)
```

---

## 3. Arithmetic Operators

| Operator | Name                   | Example   | Result |
| :------: | ---------------------- | --------- | :----: |
|   `+`    | Addition               | `10 + 20` |  `30`  |
|   `-`    | Subtraction            | `20 - 10` |  `10`  |
|   `*`    | Multiplication         | `10 * 20` | `200`  |
|   `/`    | Division               | `14 / 4`  | `3.5`  |
|   `//`   | Floor division         | `14 // 4` |  `3`   |
|   `%`    | Modulus (remainder)    | `14 % 4`  |  `2`   |
|   `**`   | Exponentiation (power) | `2 ** 5`  |  `32`  |

### 3.1 Addition, Subtraction, Multiplication

```python
a = 10
b = 20

print(a + b)    # 30
print(a - b)    # -10
print(a * b)    # 200
```

All three follow the same pattern: `a` and `b` are the operands and the symbol is the operator.

### 3.2 Division `/`

- Always returns a **float**, even if the result is a whole number.

```python
print(14 / 4)     # 3.5
print(10 / 2)     # 5.0   (float, not 5)
```

### 3.3 Floor Division `//` and Modulus `%`

```python
a = 14
b = 4

print(a / b)     # 3.5   true division (with decimal part)
print(a // b)    # 3     floor division (quotient only, decimal part dropped)
print(a % b)     # 2     modulus (remainder)
```

**How it works:** 14 = (4 x 3) + 2, so the **quotient is 3** and the **remainder is 2**.

```
a = (b x a//b) + (a % b)
14 = (4 x 3) + 2
```

- `//` gives the quotient rounded **down** (towards negative infinity).
- `%` gives the remainder.

```python
print(7.5 // 2)     # 3.0   (works with floats, result is float)
print(-14 // 4)     # -4    (rounds down, not towards zero)
print(-14 % 4)      # 2
print(divmod(14, 4))   # (3, 2)  -> quotient and remainder together
```

**Common uses of `%`:**

```python
print(10 % 2 == 0)     # True  -> even number check
print(17 % 5)          # 2
print(1234 % 10)       # 4     -> last digit of a number
```

### 3.4 Exponentiation (Power) `**`

```python
print(2 ** 5)      # 32   -> 2 x 2 x 2 x 2 x 2
print(5 ** 2)      # 25
print(9 ** 0.5)    # 3.0  -> square root
print(2 ** -1)     # 0.5
```

### 3.5 Division by zero

```python
print(10 / 0)      # ZeroDivisionError
print(10 // 0)     # ZeroDivisionError
print(10 % 0)      # ZeroDivisionError
```

### Negatives, floats and `divmod`

Python's `//` always **floors** (rounds toward negative infinity), and `%` always takes the **sign of the right operand (divisor)**. The identity `a == (a // b) * b + (a % b)` always holds.

| Expression  | Result | Why |
|-------------|:------:|-----|
| `14 // 4`   | `3`    | floor(3.5) |
| `-14 // 4`  | `-4`   | floor(-3.5) |
| `14 // -4`  | `-4`   | floor(-3.5) |
| `-14 // -4` | `3`    | floor(3.5) |
| `14 % 4`    | `2`    | |
| `-14 % 4`   | `2`    | -14 = 4 x (-4) + 2 |
| `14 % -4`   | `-2`   | 14 = (-4) x (-4) + (-2) |
| `-14 % -4`  | `-2`   | -14 = (-4) x 3 + (-2) |

```python
print(-14 // 4, -14 % 4)         # -4 2
print(14 // -4, 14 % -4)         # -4 -2
print(divmod(-14, 4))            # (-4, 2)

import math
print(math.fmod(-14, 4))         # -2.0   (C-style remainder: sign of the dividend)
print(int(-14 / 4))              # -3     (truncation toward zero, differs from //)
```

Floats work too:

```python
print(7.5 % 2)       # 1.5
print(-7.5 // 2)     # -4.0
print(7 // 2.0)      # 3.0
```

`%` is great for wrap-around (clock, cyclic index) and digit tricks:

```python
print((10 + 5) % 12)        # 3     clock arithmetic
print(1234 // 10)           # 123   remove last digit
print(divmod(125, 60))      # (2, 5)   125 minutes -> 2 h 5 min
```

`**` details:

```python
print(2 ** 10)               # 1024
print(0 ** 0)                # 1
print(-2 ** 2)               # -4    (unary minus is applied AFTER **)
print((-2) ** 2)             # 4
print(2 ** 0.5)              # 1.4142135623730951
print(pow(2, 10, 1000))      # 24    pow(base, exp, mod) = (2**10) % 1000, efficient
```

### Precision, big numbers and operators on other types

**Integers have no size limit; floats are approximate.**

```python
print(2 ** 100)              # 1267650600228229401496703205376
print(0.1 + 0.2)             # 0.30000000000000004
print(10 / 3)                # 3.3333333333333335

import math
print(math.isclose(0.1 + 0.2, 0.3))    # True
```

A negative base with a fractional power gives a **complex** number (no error):

```python
print((-8) ** (1 / 3))       # (1.0000000000000002+1.7320508075688772j)
0 ** -1                      # ZeroDivisionError
```

Booleans take part in arithmetic as `0` / `1`; mixed numeric types are promoted (`bool -> int -> float -> complex`):

```python
print(True + True)           # 2
print(3 + 4j + 1)            # (4+4j)
print(5 // 2, 5 / 2)         # 2 2.5
```

### 3.6 Operators with strings and lists

The same symbols behave differently depending on the type (**operator overloading**).

```python
print("Hello " + "World")    # Hello World  (concatenation)
print("Hi" * 3)              # HiHiHi       (repetition)

print([1, 2] + [3])          # [1, 2, 3]
print([0] * 3)               # [0, 0, 0]
print((1, 2) + (3,))         # (1, 2, 3)
print("ab" * 0)              # ''  (empty string)
print("Hi %s" % "Sam")       # Hi Sam   (% is string formatting on a str)
```

Not allowed:

```python
"a" + 1          # TypeError: can only concatenate str (not "int") to str
"5" * "2"        # TypeError: can't multiply sequence by non-int of type 'str'
"abc" - "a"      # TypeError
```

Pitfall: repeating a list of lists copies the **reference**, not the inner list:

```python
m = [[0] * 2] * 2
m[0][0] = 1
print(m)                     # [[1, 0], [1, 0]]   both rows changed!

m = [[0] * 2 for _ in range(2)]
m[0][0] = 1
print(m)                     # [[1, 0], [0, 0]]   correct
```

---

## 4. Assignment & Augmented Assignment

`=` stores a value in a variable. **Augmented assignment** combines an operation with assignment.

```python
x = 10
x += 5       # x = x + 5   -> 15
x -= 3       # x = x - 3   -> 12
x *= 2       # x = x * 2   -> 24
x /= 4       # x = x / 4   -> 6.0   (becomes float)
x //= 4      # x = x // 4  -> 1.0
x %= 1       # x = x % 1   -> 0.0
x = 3
x **= 2      # x = x ** 2  -> 9
```

Chained assignment (right to left) and swapping:

```python
a = b = c = 5     # c = 5 first, then b = c, then a = b
a, b = 1, 2
a, b = b, a       # swap
print(a, b)       # 2 1
```

### All augmented forms

`+=  -=  *=  /=  //=  %=  **=` plus the bitwise forms `&=  |=  ^=  <<=  >>=`.

```python
n = 6
n &= 3        # 6 & 3 = 2
n <<= 2       # 2 << 2 = 8
print(n)      # 8
```

`x += 1` is not the same as `x = x + 1` for every type. There is **no** `++` or `--` in Python; use `x += 1`.

### In-place vs new object, and the walrus operator

For **mutable** types (lists), `+=` modifies the object **in place**; for **immutable** types (str, tuple, int) it creates a new object.

```python
a = [1, 2]
b = a
a += [3]            # in place: the same list is extended
print(b)            # [1, 2, 3]

a = a + [4]         # creates a NEW list; b is unaffected
print(a)            # [1, 2, 3, 4]
print(b)            # [1, 2, 3]

s = 'a'
t = s
s += 'b'            # new string
print(s, t)         # ab a
```

**Walrus operator `:=` (Python 3.8+)** — assigns a value **inside an expression**.

```python
if (n := len("hello")) > 3:
    print(n)                     # 5

data = [1, 2, 3, 4]
while (item := data.pop()) > 2:
    print(item)                  # 4  then  3
```

```python
x := 5           # SyntaxError (not allowed as a bare statement)
(x := 5)         # allowed, wrapped in parentheses
```

---

## 5. Expressions

An **expression** is a combination of **operands and operators** that Python **evaluates to produce a value**.

```python
10 + 20          # expression -> 30
a * b - 5        # expression
x = a + b * c    # assignment statement containing the expression a + b * c
```

When an expression has **more than one operator**, Python needs rules to decide the order:

1. **Precedence** of operators: which operator is done first
2. **Associativity** of operators: the direction when operators have the same precedence
3. **Parentheses** `()`: used to force the order we want

### Expression vs statement

| | Expression | Statement |
|---|---|---|
| Produces a value? | **Yes** | No (it performs an action) |
| Can sit on the right of `=` or inside `print()`? | Yes | No |
| Examples | `3 + 4`, `x > 5`, `f(2)`, `"a" if c else "b"`, `[i for i in range(3)]` | `x = 5`, `import math`, `if ...:`, `for ...:`, `def f():`, `return x` |

```python
n = 7
label = "even" if n % 2 == 0 else "odd"     # conditional EXPRESSION
print(label)                                 # odd

x = (y = 5)       # SyntaxError: assignment is a statement, not an expression
```

An expression on its own line is also a valid statement (an *expression statement*): `print("hi")`.

### Evaluating text as an expression

```python
print(eval("2 + 3 * 4"))     # 14
```

`eval()` runs any expression in a string. Never use it on untrusted input; use `ast.literal_eval()` for literals only.

---

## 6. Precedence of Operators

Operators with **higher precedence** are evaluated **first**.

|  Priority   |      Operator       | Name                                              |   Associativity   | Rank (from notes) |
| :---------: | :-----------------: | ------------------------------------------------- | :---------------: | :---------------: |
| 1 (highest) |        `( )`        | Parentheses                                       |   Left to Right   |        18         |
|      2      |        `**`         | Exponentiation                                    | **Right to Left** |        14         |
|      3      | `*`, `/`, `//`, `%` | Multiplication, division, floor division, modulus |   Left to Right   |        11         |
| 4 (lowest)  |      `+`, `-`       | Addition, subtraction                             |   Left to Right   |        10         |

> The "rank" numbers (18, 14, 11, 10) come from your course notes; they only show relative order. A bigger number means higher precedence.
>
> Note: the unary minus (`-x`) sits **below** `**` but **above** `*` and `/`. So `-2 ** 2` is `-(2 ** 2)` = `-4`.

### Example 1

```python
x = 2 + 3 * 5
```

```
= 2 + (3 * 5)        multiplication first
= 2 + 15
= 17
```

### Example 2

```python
x = 5 + 2 * 3 - 8 / 2
```

```
Step 1: 2 * 3 = 6        (multiplication)
Step 2: 8 / 2 = 4.0      (division)
Step 3: 5 + 6 = 11       (left to right)
Step 4: 11 - 4.0 = 7.0   (left to right)
```

```python
print(x)    # 7.0
```

> **Correction:** In your original notes, `10 - 4 = 6` was written, but `5 + 6` is **11**, not 10. So the correct answer is **7.0**. It is a float (`7.0`, not `7`) because `/` always returns a float.

### The full precedence table (high to low)

| Level | Operators | Associativity |
|:-----:|-----------|:-------------:|
| 1 | `( )` grouping, `x[i]`, `x.attr`, `f()` | left to right |
| 2 | `**` | **right to left** |
| 3 | `+x`, `-x`, `~x` (unary) | right to left |
| 4 | `*`, `/`, `//`, `%`, `@` | left to right |
| 5 | `+`, `-` | left to right |
| 6 | `<<`, `>>` | left to right |
| 7 | `&` | left to right |
| 8 | `^` | left to right |
| 9 | `\|` | left to right |
| 10 | `==  !=  <  <=  >  >=  is  is not  in  not in` (all comparisons, chainable) | left to right (chained) |
| 11 | `not x` | right to left |
| 12 | `and` | left to right |
| 13 | `or` | left to right |
| 14 | `x if c else y` | right to left |
| 15 | `lambda` | |
| 16 (lowest) | `:=` | |

Examples that follow from the table:

```python
print(2 + 3 * 4 ** 2)        # 50    4**2=16, 3*16=48, 2+48
print(-3 ** 2)               # -9    -(3**2)
print(2 ** -1)               # 0.5   unary minus on the right of ** binds first
print(1 + 2 << 3)            # 24    (1+2) << 3 ; arithmetic is above shifts
print(5 & 1 == 1)            # True  (5 & 1) == 1 ; in Python & is above ==
print(not 1 == 2)            # True  not (1 == 2)
print(True or False and False)   # True   and is above or
print(1 < 2 + 3 < 10)        # True  arithmetic first, then the chained comparison
```

### Tips

- `and` binds tighter than `or`: `a or b and c` means `a or (b and c)`.
- `not` is **lower** than comparisons, so `not a == b` means `not (a == b)`.
- Bitwise operators sit **above** comparisons in Python (unlike C), but mixing them with `and`/`or` is still confusing: parenthesise.
- When in doubt, add parentheses. Readable code beats memorising the table.

---

## 7. Associativity of Operators

When two operators have the **same precedence**, **associativity** decides the direction of evaluation.

| Associativity     | Operators                             |
| ----------------- | ------------------------------------- |
| **Left to Right** | `*  /  //  %  +  -` (and most others) |
| **Right to Left** | `**`, assignment `=`, unary operators |

### Left to right example

```python
x = 20 - 5 - 3
# (20 - 5) - 3 = 12     (NOT 20 - (5 - 3) = 18)

y = 100 / 10 * 2
# (100 / 10) * 2 = 20.0
```

### Right to left example: exponentiation

```python
x = 2 ** 3 ** 2
```

```
= 2 ** (3 ** 2)      right to left: do 3 ** 2 first
= 2 ** 9
= 512
```

```python
print(2 ** 3 ** 2)        # 512
print((2 ** 3) ** 2)      # 64  (parentheses change the result)
```

### Right to left example: assignment

```python
a = b = c = 5     # c = 5 first, then b = c, then a = b
```

### Same precedence, order matters

```python
print(100 / 10 / 2)       # 5.0    (100/10)/2, not 100/(10/2)=20.0
print(100 // 7 * 7)       # 98     (100//7)*7 = 14*7
print(100 * 7 // 100)     # 7      (100*7)//100
print(2 ** 2 ** 3)        # 256    2 ** (2 ** 3)
print(-2 ** 2 ** 2)       # -16    -(2 ** (2 ** 2))
```

Comparison operators are special: they **chain** rather than group (`1 < x < 10` means `1 < x and x < 10`). See `8-python_comparison_operators.md`.

### `/` and `*` are order-sensitive

Because `/` and `*` have equal precedence and are left-associative, forgetting brackets in a denominator is a classic bug:

```python
a = 4
print(12 / 2 * a)        # 24.0   (12/2)*a
print(12 / (2 * a))      # 1.5    12 / (2*a)
```

---

## 8. Importance of Parentheses `( )`

- Parentheses have the **highest precedence**.
- They **override** the default order and make the expression **easier to read**.

```python
x = (5 + 2) * (6 - 4) / 2
```

```
Step 1: (5 + 2) = 7
Step 2: (6 - 4) = 2
Step 3: 7 * 2   = 14
Step 4: 14 / 2  = 7.0
```

```python
print(x)    # 7.0
```

**Without vs with parentheses:**

```python
print(2 + 3 * 4)       # 14
print((2 + 3) * 4)     # 20
```

> **Tip:** Even when not required, use parentheses to make the intention clear. Nested parentheses are evaluated from the **innermost** outwards.

### Nested parentheses

```python
print(((2 + 3) * (4 - 1)) ** 2)    # 225   ((5*3))**2 = 15**2
print(2 * (3 + (4 - 1) * 2))       # 18    inner (4-1)=3 -> 3*2=6 -> 3+6=9 -> 2*9
```

### Parentheses are not always grouping

```python
t = (5)          # just the int 5
t = (5,)         # a tuple with one element (the comma makes the tuple)
print(type((5)), type((5,)))    # <class 'int'> <class 'tuple'>
```

---

## 9. Order of Evaluation

### Precedence is not execution order

Precedence decides **grouping**; operands are still evaluated **left to right**.

```python
def f(x):
    print("f called with", x)
    return x

result = f(1) + f(2) * f(3)
# f called with 1
# f called with 2
# f called with 3
print(result)        # 7   -> 1 + (2 * 3)
```

### Subtle cases

In an assignment, the **right side is evaluated first**, then targets are assigned **left to right**:

```python
i = 0
a = [0, 0]
i, a[i] = 1, 5      # RHS (1, 5) first; then i = 1; then a[i] -> a[1] = 5
print(i, a)         # 1 [0, 5]
```

`and` / `or` **short-circuit** (the right side may never run), but arithmetic operators do not:

```python
print(0 and 1 / 0)       # 0   (right side skipped, no error)
print(1 or 1 / 0)        # 1
print(1 / 0 and 0)       # ZeroDivisionError
```

See `8-python_comparison_operators.md` for short-circuit evaluation in detail.

---

## 10. Input from the Keyboard

### The `input()` function

```python
x = input("Enter Data: ")
print(x)
```

- `input()` shows the message (prompt), waits for the user to type, and returns the typed value.
- **`input()` always returns a string**, even if the user types a number.

```python
x = input("Enter a number: ")     # user types 25
print(type(x))                    # <class 'str'>
print(x * 2)                      # 2525   (string repetition, not 50!)
```

### Converting the input to a number

Wrap `input()` with `int()` or `float()`:

```python
x = int(input("Enter a number: "))      # user types 25
print(x * 2)                            # 50
```

### Reading several values

```python
a, b = map(int, input("Enter two numbers: ").split())
print(a + b)
```

```
Enter two numbers: 10 20
30
```

```python
nums = list(map(float, input("Enter numbers: ").split()))
print(sum(nums) / len(nums))            # average   (input 2 4 9 -> 5.0)
```

### Validating input

`int()` raises `ValueError` if the text is not a number (see `4-python_base_type_conversion_notes.md`). Ask again until it is valid:

```python
while True:
    text = input("Enter an integer: ")
    try:
        n = int(text)
        break
    except ValueError:
        print("Invalid, try again")
print("You entered", n)
```

---

## 11. Programs Using Formulas

**Steps to solve any formula-based program:**

1. Read the input values (or assign fixed values).
2. Write the formula as a Python expression (use `*` for multiplication and **brackets** to keep the order right).
3. Print the result.

### 11.1 Area of a Rectangle

Formula: `area = length x breadth`

**With fixed values**

```python
length = 15
breadth = 5
area = length * breadth
print("Area", area)
```

```
Output:
Area 75
```

**With input from the user**

```python
length = int(input("Enter length: "))
breadth = int(input("Enter breadth: "))
area = length * breadth
print("Area:", area)
```

```
Enter length: 15
Enter breadth: 5
Area: 75
```

> **Corrections:** `legth` is a misspelling of `length` (Python would raise `NameError`, because variable names must match exactly), and no semicolon `;` is needed at the end of a line.

---

### 11.2 Area of a Triangle

Formula: `area = 1/2 x base x height`, or `(base x height) / 2`

```python
b = 10
h = 5
area = b * h / 2
print("Area", area)
```

```
Output:
Area 25.0
```

With input:

```python
b = float(input("Enter base: "))
h = float(input("Enter height: "))
area = (b * h) / 2
print("Area:", area)
```

> The result is `25.0` (a float) because `/` always returns a float. Use `//` only if you want a whole number.

---

### 11.3 Area of a Trapezium

A **trapezium** is a four-sided figure with **one pair of parallel sides** (`a` and `b`). `h` is the **perpendicular distance** between them.

Formula: `area = 1/2 x (a + b) x h`

```python
a = 10          # first parallel side
b = 6           # second parallel side
h = 4           # height

area = 1/2 * (a + b) * h
print("Area", area)
```

```
Output:
Area 32.0
```

```
Step by step:  (a + b) = 16
               1/2 * 16 = 8.0
               8.0 * 4  = 32.0
```

> The brackets around `(a + b)` are essential. Without them, `1/2 * a + b * h` would give a completely different (wrong) result, because `*` is done before `+`.

---

### 11.4 Area of a Circle

Formula: `area = pi x r^2`, where `pi = 3.14159` (approx.)

**Using a fixed value of pi**

```python
pi = 3.14159
r = 5
area = pi * r ** 2
print("Area", area)        # Area 78.53975
```

**Using the `math` module (more accurate)**

```python
import math

r = 5
area = math.pi * r ** 2
print("Area", area)        # Area 78.53981633974483
```

> **Correction:** The formula in your notes, `math.pi ** r * r`, is wrong. That calculates (pi to the power r) x r. The correct versions are:
>
> - `math.pi * r ** 2`
> - `math.pi * r * r`
>
> `**` has higher precedence than `*`, so `r ** 2` is done first and then multiplied by pi.

**Extra:** circumference = `2 * math.pi * r`

```python
import math
r = float(input("Enter radius: "))
print("Area:", math.pi * r ** 2)
print("Circumference:", 2 * math.pi * r)
```

---

### 11.5 Kilometres to Miles

Conversion factors:

```
1 mile = 1.60934 km
1 km   = 0.621371 miles
```

Formula: `miles = 0.621371 x km`

```python
km = 15
miles = 0.621371 * km
print("Miles:", miles)           # Miles: 9.320565
```

With input and tidy output:

```python
km = float(input("Enter distance in km: "))
miles = 0.621371 * km
print("Miles:", round(miles, 2))
```

```
Enter distance in km: 15
Miles: 9.32
```

**Reverse (miles to km):**

```python
miles = 10
km = 1.60934 * miles
print("Km:", km)                 # Km: 16.0934
```

---

### 11.6 Displacement (Distance Moved from Start to End)

**Displacement** is how far an object moves from its **start position to its end position**.

Using the equation of motion `v^2 = u^2 + 2as`, we get:

```
s = (v x v - u x u) / (2 x a)
```

| Symbol | Meaning                  |
| :----: | ------------------------ |
|  `u`   | initial velocity (start) |
|  `v`   | final velocity (end)     |
|  `a`   | acceleration (constant)  |
|  `s`   | displacement             |

```python
u = 4
v = 6
a = 3

d = (v * v - u * u) / (2 * a)
print("Displacement:", d)
```

```
Output:
Displacement: 3.3333333333333335
```

```
Step by step:  v*v = 36,  u*u = 16
               36 - 16 = 20
               2 * a = 6
               20 / 6 = 3.3333...
```

> **Corrections:**
>
> - Write the denominator as `(2 * a)` **with brackets**. `... / 2 * a` would divide by 2 first and then **multiply** by `a`, which is wrong because `/` and `*` have equal precedence and go left to right.
> - Python is case-sensitive: `A` and `a` are different variables. Use the same case everywhere.
> - This formula is valid only for **constant acceleration**.

---

### 11.7 Total Surface Area of a Cuboid

**What is a cuboid?**
A **cuboid** is a **three-dimensional (3D)** solid figure with:

- **6 rectangular faces**
- 12 edges and 8 vertices
- Three measurements: **length (l), breadth (b) and height (h)**
- **Opposite faces are equal** in area (like a box or a brick)

**Total surface area** = the sum of the areas of all six faces.

The six faces form **three pairs** of equal faces:

| Pair of faces                     | Area of each | Total for the pair |
| --------------------------------- | :----------: | :----------------: |
| Front and back (length x height)  |   `l * h`    |    `2 * l * h`     |
| Top and bottom (length x breadth) |   `l * b`    |    `2 * l * b`     |
| Left and right (breadth x height) |   `b * h`    |    `2 * b * h`     |

**Formula:**

```
Total surface area = 2*l*h + 2*l*b + 2*b*h
                   = 2 * (l*h + l*b + b*h)
```

```python
length = 10
breadth = 5
height = 7

area = 2 * (length * height + length * breadth + breadth * height)
print("Total surface area:", area)
```

```
Output:
Total surface area: 310
```

```
Step by step:  l*h = 70,  l*b = 50,  b*h = 35
               70 + 50 + 35 = 155
               2 * 155 = 310
```

**Related formulas:**

```python
volume = length * breadth * height                      # 350
lateral_area = 2 * height * (length + breadth)          # 210 (four side faces only)
```

---

### 11.8 More Practice Programs

**Simple interest**: `SI = (P x R x T) / 100`

```python
p = float(input("Principal: "))
r = float(input("Rate: "))
t = float(input("Time (years): "))
si = (p * r * t) / 100
print("Simple Interest:", si)       # P=1000, R=5, T=2 -> 100.0
```

**Celsius to Fahrenheit**: `F = (C x 9/5) + 32`

```python
c = float(input("Celsius: "))
f = (c * 9 / 5) + 32
print("Fahrenheit:", f)             # c=37 -> 98.6
```

**Swap two numbers**

```python
a = int(input("a: "))
b = int(input("b: "))
a, b = b, a
print(a, b)
```

**Minutes to hours and minutes** (uses `divmod`)

```python
total = 135
h, m = divmod(total, 60)
print(h, "h", m, "min")             # 2 h 15 min
```

---

### 11.9 Roots of a Quadratic Equation

A **quadratic equation** has the form:

```
a x^2 + b x + c = 0        (a is not 0)
```

The two roots are given by the **quadratic formula**:

```
x = ( -b  ±  sqrt(b^2 - 4ac) ) / (2a)
```

which gives two roots:

```
r1 = ( -b + sqrt(b^2 - 4ac) ) / (2a)
r2 = ( -b - sqrt(b^2 - 4ac) ) / (2a)
```

`b^2 - 4ac` is called the **discriminant (D)**.

In Python we use `math.sqrt()` for the square root:

```python
import math

a = 1
b = -3
c = 2

r1 = (-b + math.sqrt(b ** 2 - 4 * a * c)) / (2 * a)
r2 = (-b - math.sqrt(b ** 2 - 4 * a * c)) / (2 * a)

print("Root 1:", r1)
print("Root 2:", r2)
```

```
Output:
Root 1: 2.0
Root 2: 1.0
```

```
Step by step (a=1, b=-3, c=2):
D = (-3)^2 - 4*1*2 = 9 - 8 = 1
sqrt(D) = 1
r1 = (3 + 1) / 2 = 2.0
r2 = (3 - 1) / 2 = 1.0
```

**With input from the user:**

```python
import math

a = float(input("Enter a: "))
b = float(input("Enter b: "))
c = float(input("Enter c: "))

d = b ** 2 - 4 * a * c
r1 = (-b + math.sqrt(d)) / (2 * a)
r2 = (-b - math.sqrt(d)) / (2 * a)

print("Roots:", r1, r2)
```

> **Corrections to the formula in your notes:**
>
> - Both roots use **`±`**: one with `+` and one with `-`. The line `x = -b + ...` only gives one root.
> - The multiplication sign is required: `4 * a * c`, not `4 * a c`.
> - **Brackets are essential:** the whole top part `(-b + math.sqrt(...))` and the bottom `(2 * a)` must each be in brackets. Without them, `-b + math.sqrt(...) / 2 * a` gives a wrong answer because of precedence.

**Things to remember (the discriminant):**

| Discriminant `D = b^2 - 4ac` | Roots                                                                |
| ---------------------------- | -------------------------------------------------------------------- |
| `D > 0`                      | Two different real roots                                             |
| `D = 0`                      | Two equal real roots                                                 |
| `D < 0`                      | Complex roots (`math.sqrt()` gives `ValueError`; use `cmath.sqrt()`) |

```python
import cmath
print(cmath.sqrt(-4))      # 2j
```

**A complete version that handles every case:**

```python
import cmath

def roots(a, b, c):
    if a == 0:
        raise ValueError("a must not be 0 (not a quadratic equation)")
    s = cmath.sqrt(b * b - 4 * a * c)
    return (-b + s) / (2 * a), (-b - s) / (2 * a)

print(roots(1, -3, 2))     # ((2+0j), (1+0j))
print(roots(1, 2, 5))      # ((-1+2j), (-1-2j))
```

---

## 12. Formula Summary

| Program                   | Formula                     | Python expression                        |
| ------------------------- | --------------------------- | ---------------------------------------- |
| Rectangle area            | l x b                       | `length * breadth`                       |
| Triangle area             | (b x h) / 2                 | `b * h / 2`                              |
| Trapezium area            | 1/2 (a + b) h               | `1/2 * (a + b) * h`                      |
| Circle area               | pi r^2                      | `math.pi * r ** 2`                       |
| Circle circumference      | 2 pi r                      | `2 * math.pi * r`                        |
| Km to miles               | 0.621371 x km               | `0.621371 * km`                          |
| Miles to km               | 1.60934 x miles             | `1.60934 * miles`                        |
| Displacement              | (v^2 - u^2) / 2a            | `(v*v - u*u) / (2*a)`                    |
| Cuboid total surface area | 2(lh + lb + bh)             | `2 * (l*h + l*b + b*h)`                  |
| Cuboid volume             | l x b x h                   | `l * b * h`                              |
| Quadratic roots           | (-b ± sqrt(b^2 - 4ac)) / 2a | `(-b + math.sqrt(b**2 - 4*a*c)) / (2*a)` |
| Simple interest           | PRT / 100                   | `p * r * t / 100`                        |

---

## 13. Quick Cheat Sheet

- **Operator** performs an operation; **operands** are the values it works on.
- Kinds by operand count: unary (`-a`), binary (`a + b`), ternary (`x if c else y`).
- Types: arithmetic, assignment, unary minus, relational, logical, bitwise, membership, identity, special and mathematical.
- Arithmetic operators: `+  -  *  /  //  %  **`.
- `/` always gives a **float**: `14 / 4 = 3.5`.
- `//` gives the **quotient** (floored): `14 // 4 = 3`, `-14 // 4 = -4`.
- `%` gives the **remainder** (sign of the divisor): `14 % 4 = 2`, `-14 % 4 = 2`, `14 % -4 = -2`.
- `divmod(a, b)` returns `(a // b, a % b)`.
- `**` is power: `2 ** 5 = 32`; `-2 ** 2 = -4`; `2 ** -1 = 0.5`.
- `x += 1` is augmented assignment; there is no `++`. `+=` on a list works in place.
- `:=` (walrus, 3.8+) assigns inside an expression.
- `+` and `*` also work on strings, lists and tuples (concatenate / repeat); `"a" + 1` is a `TypeError`.
- An **expression** produces a value; a **statement** performs an action (`x = 5`, `if`, `import`).
- **Precedence** (high to low): `( )`, `**`, unary `+ - ~`, `* / // % @`, `+ -`, `<< >>`, `&`, `^`, `|`, comparisons, `not`, `and`, `or`, `if-else`, `:=`.
- **Associativity:** left to right for most operators; **right to left for `**` and assignment**.
- `2 ** 3 ** 2 = 512` (not 64).
- `5 + 2 * 3 - 8 / 2 = 7.0` (not 6).
- Precedence decides grouping, not the order operands are evaluated (that is left to right).
- Use **parentheses** to force the order, especially around the numerator and denominator in formulas.
- `input()` always returns a **string**; use `int()` or `float()` to convert it.
- Circle area is `math.pi * r ** 2` (not `math.pi ** r * r`).
- Displacement is `(v*v - u*u) / (2*a)`; the denominator needs brackets.
- Cuboid total surface area is `2 * (l*h + l*b + b*h)`.
- Quadratic roots use `±`: one root with `+`, one with `-`, and brackets around both the numerator and `(2*a)`; use `cmath` when `D < 0`.

---

## 14. Practice Questions

1. What are `14 // 4`, `14 % 4` and `14 / 4`?
2. Evaluate `-14 // 4` and `-14 % 4`. Why are they not `-3` and `-2`?
3. What is `2 ** 3 ** 2`? What is `(2 ** 3) ** 2`?
4. What is `-3 ** 2`? How do you get `9`?
5. Evaluate `5 + 2 * 3 - 8 / 2` step by step.
6. What does `divmod(135, 60)` return?
7. After `a = [1, 2]; b = a; a += [3]`, what is `b`? What if you wrote `a = a + [3]` instead?
8. What is the difference between an expression and a statement? Is `x = 5` an expression?
9. What does `"ab" * 3 + "c"` give? Why is `"a" + 1` an error?
10. Write the correct Python expression for the displacement `s = (v^2 - u^2) / 2a`.

<details>
<summary>Answers</summary>

1. `3`, `2` and `3.5`.
2. `-4` and `2`. `//` rounds toward **negative infinity** (floor of -3.5 is -4), and `%` keeps the identity `a == (a // b) * b + a % b`: `-14 == 4 * (-4) + 2`.
3. `512` (right to left: `2 ** 9`); `64`.
4. `-9`, because `**` binds tighter than unary minus. Use `(-3) ** 2` to get `9`.
5. `2 * 3 = 6`, `8 / 2 = 4.0`, `5 + 6 = 11`, `11 - 4.0 = 7.0`.
6. `(2, 15)`.
7. With `a += [3]` the list is extended **in place**, so `b` is `[1, 2, 3]`. With `a = a + [3]` a **new** list is created and `b` stays `[1, 2]`.
8. An expression **produces a value** (`3 + 4`); a statement **performs an action** (`x = 5`, `if`, `import`). `x = 5` is a statement, not an expression.
9. `'ababab' + 'c'` gives `'abababc'`. `"a" + 1` is a `TypeError` because Python never converts between `str` and `int` implicitly; use `"a" + str(1)`.
10. `s = (v * v - u * u) / (2 * a)`. The brackets around `(2 * a)` are required.

</details>
