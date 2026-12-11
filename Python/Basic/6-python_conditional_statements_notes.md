# Python Conditional Statements
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Why Do We Need Conditional Statements?](#1-why-do-we-need-conditional-statements)
2. [Relational (Comparison) Operators](#2-relational-comparison-operators)
3. [`if`, `elif` and `else`](#3-if-elif-and-else)
4. [Truthy and Falsy Values](#4-truthy-and-falsy-values)
5. [Compound Conditions and Logical Operators](#5-compound-conditions-and-logical-operators)
6. [Membership and Identity Checks (`in`, `is None`)](#6-membership-and-identity-checks-in-is-none)
7. [Conditional Expression (Ternary)](#7-conditional-expression-ternary)
8. [`match-case` (Python 3.10+)](#8-match-case-python-310)
9. [Writing Clean Conditionals](#9-writing-clean-conditionals)
10. [Bitwise Operators](#10-bitwise-operators)
11. [Operators Summary](#11-operators-summary)
12. [Quick Cheat Sheet](#12-quick-cheat-sheet)
13. [Practice Questions](#13-practice-questions)

---

## 1. Why Do We Need Conditional Statements?

Normally a program runs **line by line from top to bottom**. A **conditional statement** lets the program **make decisions**: it runs a block of code **only if a condition is true**.

Real-life example: *If it rains, take an umbrella; otherwise, wear sunglasses.*

A condition is built using **relational operators**, which compare values and give a **Boolean result** (`True` or `False`).

```
          condition
         /         \
      True         False
        |            |
   if-block      else-block
         \         /
       rest of program
```

---

## 2. Relational (Comparison) Operators

| Operator | Meaning | Example | Result |
|:--------:|---------|---------|:------:|
| `<` | less than | `4 < 5` | `True` |
| `<=` | less than or equal to | `4 <= 5` | `True` |
| `>` | greater than | `4 > 5` | `False` |
| `>=` | greater than or equal to | `5 >= 5` | `True` |
| `==` | equal to | `4 == 4` | `True` |
| `!=` | not equal to | `4 != 5` | `True` |

- The result is always a **Boolean value**: `True` or `False`.

```python
print(4 < 5)       # True
print(4 <= 5)      # True
print(4 <= 4)      # True
print(4 > 5)       # False
print(4 == 5)      # False
print(4 != 5)      # True
print(type(4 < 5)) # <class 'bool'>
```

> **Correction:** `4 <= -> True` in the original notes was incomplete. A full example is `4 <= 5` or `4 <= 4`.

### Important points

- **`=` is assignment, `==` is comparison.**

```python
a = 5        # assigns 5 to a
a == 5       # checks whether a is equal to 5 -> True
```

- Do **not** put a space inside an operator. `a > = 0` is a **SyntaxError**; write `a >= 0`.
- Relational operators work on numbers, strings and other types.

```python
print('apple' < 'banana')    # True  (compared alphabetically)
print('a' == 'A')            # False (case-sensitive)
print(10 == 10.0)            # True
```

**Chained comparison (Python special feature)**

```python
a = 5
print(0 < a < 10)      # True   (same as 0 < a and a < 10)
```

Strings are compared by **Unicode code point**, so uppercase letters come before lowercase ones:

```python
print('Z' < 'a')       # True   (90 < 97)
print('apple' < 'Banana')   # False ('a' is 97, 'B' is 66)
print('apple'.lower() < 'Banana'.lower())   # True
```

**Floating-point caution**

```python
print(0.1 + 0.2 == 0.3)    # False (tiny precision error)
```

Never compare floats with `==`. Compare with a tolerance instead:

```python
import math
print(math.isclose(0.1 + 0.2, 0.3))   # True
print(abs((0.1 + 0.2) - 0.3) < 1e-9)  # True
```

---

## 3. `if`, `elif` and `else`

### 3.1 Syntax

**`if` only**

```python
if <condition>:
    statement 1
    statement 2
```

**`if ... else`**

```python
if <condition>:
    statement 1
else:
    statement 2
```

**`if ... elif ... else`**

```python
if <condition1>:
    statement 1
elif <condition2>:
    statement 2
elif <condition3>:
    statement 3
else:
    statement 4
```

### 3.2 Rules

1. A **colon `:`** is required after `if <condition>`, `elif <condition>` and `else`.
2. The statements inside are **indented** (usually **4 spaces**). Indentation is how Python knows which statements belong to the block.
3. All statements in the **same block must have the same indentation**.
4. `else` has **no condition** and comes **last**. It runs when none of the earlier conditions are true.
5. `elif` (short for "else if") is used for **multiple conditions**; you can have as many as needed.
6. Only **one block** of an `if/elif/else` chain is executed.
7. `else` and `elif` are **optional**.

```python
a = 10
if a > 5:
print("big")      # IndentationError: expected an indented block
```

### 3.3 Program: Check whether a Number is Positive or Negative

```python
a = 10
if a >= 0:
    print("positive")
else:
    print("negative")
```
```
Output:
positive
```

With input from the user:

```python
a = int(input("Enter a number: "))
if a >= 0:
    print("positive")
else:
    print("negative")
```
```
Enter a number: 10
positive
```

> **Corrections:** `a > =0` must be `a >= 0` (no space in the operator). Also, 0 is neither positive nor negative; see the three-way check below.

**Three-way check using `elif`:**

```python
a = int(input("Enter a number: "))

if a > 0:
    print("positive")
elif a < 0:
    print("negative")
else:
    print("zero")
```

### 3.4 More Programs

**Even or odd**

```python
n = int(input("Enter a number: "))
if n % 2 == 0:
    print("even")
else:
    print("odd")
```

**Eligible to vote**

```python
age = int(input("Enter age: "))
if age >= 18:
    print("Eligible to vote")
else:
    print("Not eligible")
```

**Grade using `elif`**

```python
marks = int(input("Enter marks: "))

if marks >= 90:
    print("Grade A")
elif marks >= 75:
    print("Grade B")
elif marks >= 50:
    print("Grade C")
else:
    print("Fail")
```
```
Enter marks: 85
Grade B
```

> Conditions are checked **from top to bottom**; the first true one runs and the rest are skipped.

### 3.5 Indentation errors to recognise

```python
x = 5
if x > 3:
    print("a")
      print("b")     # IndentationError: unexpected indent

if x > 3:
    print("a")
  print("b")         # IndentationError: unindent does not match any outer indentation level
```

- Use **spaces only** (4 per level) and never mix tabs and spaces (`TabError`).
- A block cannot be empty. Use `pass` as a placeholder:

```python
if x > 3:
    pass             # do nothing for now
```

### 3.6 `elif` ladder vs separate `if` statements

In an `elif` chain only the **first** true block runs. Separate `if` statements are **all** checked independently.

```python
n = 15

if n % 3 == 0:
    print("div by 3")
elif n % 5 == 0:
    print("div by 5")
# Output: div by 3

if n % 3 == 0:
    print("div by 3")
if n % 5 == 0:
    print("div by 5")
# Output: div by 3
#         div by 5
```

### 3.7 Nested `if`

An `if` inside another `if`.

```python
age = 25
has_id = True

if age >= 18:
    if has_id:
        print("Entry allowed")
    else:
        print("ID required")
else:
    print("Under age")
# Entry allowed
```

(Nested `if` is covered in depth in the nested-if notes.)

### 3.8 `if` with `input()` safely

`input()` always returns a **string**. Convert before comparing:

```python
age = input("Age: ")       # user types 20
print(age >= 18)           # TypeError: '>=' not supported between 'str' and 'int'
print(int(age) >= 18)      # True
```

### 3.9 The condition can be any expression

Python evaluates the condition for its **truthiness**, so function calls, method calls, and assignment expressions (walrus `:=`, Python 3.8+) can be used:

```python
data = [3, 8, 1]

if (n := len(data)) > 2:
    print(f"{n} items")       # 3 items

name = "  Alice "
if name.strip():              # non-empty after stripping -> truthy
    print("has a name")       # has a name
```

---

## 4. Truthy and Falsy Values

Python does not need a literal `True`/`False` in an `if`. Every value is treated as **true** or **false** when used as a condition.

**Falsy values** (treated as `False`):

| Value | Type |
|-------|------|
| `False` | bool |
| `None` | NoneType |
| `0`, `0.0`, `0j` | numbers |
| `""` | empty string |
| `[]`, `()`, `{}`, `set()`, `range(0)` | empty collections |

**Everything else is truthy**, including `"0"`, `" "`, `"False"`, `[0]`, and negative numbers.

```python
print(bool(0))        # False
print(bool(""))       # False
print(bool([]))       # False
print(bool(-1))       # True
print(bool("False"))  # True  (non-empty string)
print(bool([0]))      # True  (non-empty list)
```

Use truthiness for short, readable checks:

```python
items = []
if items:                 # better than: if len(items) > 0
    print("has items")
else:
    print("empty")        # empty

name = ""
if not name:              # better than: if name == ""
    print("name required")   # name required
```

Your own classes can define truthiness with `__bool__` (or `__len__`):

```python
class Wallet:
    def __init__(self, money):
        self.money = money
    def __bool__(self):
        return self.money > 0

print(bool(Wallet(0)))     # False
print(bool(Wallet(50)))    # True
```

> **Pitfall:** `if x:` also rejects a valid `0`. If `0` is a legitimate value, test explicitly: `if x is not None:`.

---

## 5. Compound Conditions and Logical Operators

A **compound condition** combines **two or more conditions** into one using **logical operators**.

| Operator | Meaning | Example |
|:--------:|---------|---------|
| `and` | True only if **both** conditions are true | `a > 0 and a < 10` |
| `or` | True if **at least one** condition is true | `a < 0 or a > 100` |
| `not` | **Reverses** the result | `not a == 8` |

> **Correction:** In Python the logical operators are written in **lowercase**: `and`, `or`, `not`. Writing `And`, `OR` or `NOT` gives an error.

**Syntax**

```python
if <cond1> and <cond2>:
    ----
else:
    ----
```

> **Correction:** `if <cond1> <cond2>:` is not valid; the two conditions must be joined by a logical operator (`and` / `or`).

### 5.1 `and` Operator and Truth Table

Result is `True` **only when both** conditions are `True`.

| Cond 1 | Cond 2 | Cond1 `and` Cond2 |
|:------:|:------:|:-----------------:|
| T | T | **T** |
| T | F | F |
| F | T | F |
| F | F | F |

**Example: largest check**

```python
a = 5
b = 7
c = 3

print(a > b and a > c)      # False
```

```
a > b  ->  5 > 7  ->  False
a > c  ->  5 > 3  ->  True
False and True  ->  False
```

### 5.2 `or` Operator and Truth Table

Result is `True` when **at least one** condition is `True`.

| Cond 1 | Cond 2 | Cond1 `or` Cond2 |
|:------:|:------:|:----------------:|
| T | T | T |
| T | F | T |
| F | T | T |
| F | F | **F** |

```python
a = 5
print(a < 0 or a > 3)       # True   (second condition is true)
```

### 5.3 `not` Operator and Truth Table

Reverses the condition: `True` becomes `False` and `False` becomes `True`.

| Cond | `not` Cond |
|:----:|:----------:|
| T | F |
| F | T |

```python
if not <condition>:
    ----
else:
    ----
```

```python
a = 8
print(not a == 8)        # False
```

```
a == 8      ->  True
not True    ->  False
```

> **Correction:** `not a === 8` in the original notes is invalid; Python has only `==` (two equals signs).

### 5.4 Examples

```python
a = 8
print(a > 0 and a < 10)    # True  (T and T)
print(a > 0 or a > 100)    # True  (T or F)
print(not a == 8)          # False
print(a != 8)              # False (same as not a == 8)
```

### 5.5 Programs using Logical Operators

**Largest of three numbers**

```python
a = 5
b = 7
c = 3

if a > b and a > c:
    print("a is largest")
elif b > c:
    print("b is largest")
else:
    print("c is largest")
```
```
Output:
b is largest
```

**Number in range**

```python
a = int(input("Enter a number: "))
if a > 0 and a < 10:        # or: if 0 < a < 10:
    print("Between 1 and 9")
else:
    print("Out of range")
```

**Leap year**

A year is a leap year if it is divisible by 4 but not by 100, or it is divisible by 400.

```python
year = int(input("Enter year: "))
if (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0):
    print("Leap year")
else:
    print("Not a leap year")
```
```
2024 -> Leap year      1900 -> Not a leap year      2000 -> Leap year
```

**Login check**

```python
user = input("User: ")
pwd = input("Password: ")
if user == "admin" and pwd == "1234":
    print("Welcome")
else:
    print("Invalid login")
```

### 5.6 Precedence of Logical Operators

Order (highest to lowest): **`not`**, then **`and`**, then **`or`**. Relational operators are evaluated **before** all of them. Use parentheses for clarity.

```python
print(True or False and False)      # True   (and first: False and False = False; then True or False)
print((True or False) and False)    # False
```

Full precedence for conditions (high to low):

```
arithmetic  ( + - * / % )
bitwise     ( & ^ | )
comparison, in, not in, is, is not   ( < <= > >= == != )
not
and
or
```

### 5.7 Short-Circuit Evaluation

- In `A and B`, if **A is False**, Python does **not** check B (the answer is already False).
- In `A or B`, if **A is True**, Python does **not** check B.

```python
x = 0
print(x != 0 and 10 / x > 1)    # False  (no ZeroDivisionError, because 10/x is never evaluated)
```

Order your conditions so the "safe" check comes first:

```python
items = []
if items and items[0] > 5:      # items[0] is never evaluated when the list is empty
    print("big first item")
else:
    print("skip")               # skip
```

### 5.8 `and` / `or` return operands

`and` / `or` actually return one of the **operands**, not always `True`/`False`:

```python
print(0 or 5)            # 5
print(3 and 7)           # 7
print("" or "default")   # default
```

Rule: `A or B` returns A if A is truthy, otherwise B. `A and B` returns A if A is falsy, otherwise B.

```python
username = ""
display = username or "Guest"
print(display)           # Guest
```

### 5.9 Common logic traps

**Trap 1: `x == 1 or 2`**

```python
x = 5
if x == 1 or 2:          # parsed as (x == 1) or (2)  -> 2 is always truthy
    print("always runs")  # always runs  (wrong!)

if x == 1 or x == 2:     # correct
    print("1 or 2")
if x in (1, 2):          # cleaner
    print("1 or 2")
```

**Trap 2: `x != 1 or x != 2` is always True**

```python
x = 1
print(x != 1 or x != 2)    # True  (x can't equal both)
print(x != 1 and x != 2)   # False (correct "x is neither 1 nor 2")
```

**De Morgan's laws** let you rewrite negated conditions:

```
not (A and B)  ==  (not A) or (not B)
not (A or B)   ==  (not A) and (not B)
```

```python
age = 15
print(not (age >= 18 and age <= 60))      # True
print(age < 18 or age > 60)               # True  (same result)
```

**Trap 3: comparing with `True`/`False`**

```python
flag = True
if flag == True:        # works but redundant
    pass
if flag:                # preferred
    pass
```

---

## 6. Membership and Identity Checks (`in`, `is None`)

Membership operators check whether a value is **present in** a sequence or collection (string, list, tuple, set, dictionary).

| Operator | Meaning |
|:--------:|---------|
| `in` | True if the value **is found** |
| `not in` | True if the value **is not found** |

```python
nums = [10, 20, 30]
print(20 in nums)          # True
print(25 in nums)          # False
print(25 not in nums)      # True

print('a' in 'apple')      # True
print('z' not in 'apple')  # True

d = {'name': 'john', 'roll': 125}
print('name' in d)         # True  (checks keys)
print('john' in d)         # False
```

**Use in a condition**

```python
fruits = ["apple", "banana", "mango"]
item = input("Enter fruit: ")

if item in fruits:
    print("Available")
else:
    print("Not available")
```

```python
ch = input("Enter a letter: ")
if ch.lower() in "aeiou":
    print("Vowel")
else:
    print("Not a vowel")
```

`in` replaces long `or` chains:

```python
day = "sat"
if day == "sat" or day == "sun":
    print("weekend")        # weekend
if day in ("sat", "sun"):
    print("weekend")        # weekend
```

Substring check with strings, and values check on a dict:

```python
print("py" in "python")                      # True
print("john" in {'name': 'john'}.values())   # True
```

**`is None` / `is not None`**

`None` means "no value". Always test it with `is`, not `==`:

```python
result = None

if result is None:
    print("no result yet")      # no result yet

result = 0
if result is not None:
    print("has a value")        # has a value  (even though 0 is falsy)
```

- `in` on a **list** scans every item (O(n)); on a **set** or **dict** it is a fast hash lookup (about O(1)). For repeated membership tests on large data, convert to a set.
- `==` compares **values**; `is` compares **identity** (same object in memory). Use `is` only for `None`, `True`, `False` and sentinels.

```python
a = [1, 2]
b = [1, 2]
print(a == b)    # True   (same values)
print(a is b)    # False  (different objects)
```

---

## 7. Conditional Expression (Ternary)

**One-line `if-else`** returns a value:

```python
a = 10
result = "positive" if a >= 0 else "negative"
print(result)       # positive
```

Syntax: `value_if_true if condition else value_if_false`

```python
age = 20
status = "adult" if age >= 18 else "minor"
print(f"You are an {status}")      # You are an adult

n = 7
print("even" if n % 2 == 0 else "odd")    # odd
```

Ternaries can be chained, but keep them short; use `elif` when it gets hard to read:

```python
marks = 80
grade = "A" if marks >= 90 else "B" if marks >= 75 else "C" if marks >= 50 else "Fail"
print(grade)        # B
```

Only the chosen branch is evaluated:

```python
x = 0
print(10 / x if x != 0 else "n/a")      # n/a
```

---

## 8. `match-case` (Python 3.10+)

`match` compares one value against several **patterns**. It is an alternative to a long `if-elif` chain.

```python
command = "stop"

match command:
    case "start":
        print("Starting")
    case "stop" | "halt":          # | means OR between patterns
        print("Stopping")          # Stopping
    case _:                        # _ is the default (like else)
        print("Unknown")
```

```python
d = 3
match d:
    case 0: print("Zero")
    case 1: print("One")
    case _: print("Other")         # Other
```

> `match-case` needs **Python 3.10 or newer**. It does not "fall through" like `switch` in C; only one case runs.

**Guards** (`if` after a pattern) and **capture patterns**:

```python
n = -4
match n:
    case 0:
        print("zero")
    case x if x < 0:               # x captures the value; guard filters it
        print("negative", x)       # negative -4
    case _:
        print("positive")
```

**Sequence patterns:**

```python
point = (0, 5)
match point:
    case (0, 0):
        print("origin")
    case (0, y):
        print(f"on y-axis at {y}")     # on y-axis at 5
    case (x, 0):
        print(f"on x-axis at {x}")
    case _:
        print("somewhere else")
```

> **Pitfall:** a bare name in a `case` (like `case x:`) **captures** the value; it does not compare to an existing variable. To compare against a constant, use literals or dotted names (`case Color.RED:`).

---

## 9. Writing Clean Conditionals

### 9.1 Guard clauses and early return

Handle invalid or special cases **first** and return early. The main logic then stays un-nested.

```python
# Deeply nested (hard to read)
def can_vote(age, is_citizen):
    if age is not None:
        if age >= 18:
            if is_citizen:
                return "Yes"
            else:
                return "Not a citizen"
        else:
            return "Too young"
    else:
        return "Age missing"

# Guard clauses (flat and clear)
def can_vote(age, is_citizen):
    if age is None:
        return "Age missing"
    if age < 18:
        return "Too young"
    if not is_citizen:
        return "Not a citizen"
    return "Yes"

print(can_vote(None, True))   # Age missing
print(can_vote(16, True))     # Too young
print(can_vote(30, False))    # Not a citizen
print(can_vote(30, True))     # Yes
```

### 9.2 Avoiding deep nesting

- Combine conditions with `and` when the inner `if` has no `else` of its own.
- Use guard clauses / early `return` (or `continue` inside loops).
- Use `elif` ladders for independent alternatives.
- Move complex conditions into well-named variables or functions.

```python
# Before
if user:
    if user.is_active:
        print("ok")

# After
if user and user.is_active:
    print("ok")
```

Name complex conditions:

```python
age = 25
has_ticket = True
is_adult = age >= 18
can_enter = is_adult and has_ticket
if can_enter:
    print("Welcome")        # Welcome
```

### 9.3 Dictionary dispatch (replace long `elif` chains)

Map a value to a function or result instead of writing many branches:

```python
import operator

ops = {
    "+": operator.add,
    "-": operator.sub,
    "*": operator.mul,
    "/": operator.truediv,
}

op = "*"
func = ops.get(op)
if func is None:
    print("Invalid operator")
else:
    print(func(6, 3))       # 18
```

Lookup table for plain values:

```python
days = {1: "Monday", 2: "Tuesday", 3: "Wednesday"}
print(days.get(2, "Invalid"))     # Tuesday
print(days.get(9, "Invalid"))     # Invalid
```

### 9.4 Which tool to choose?

| Situation | Best choice |
|-----------|-------------|
| Two outcomes | `if / else` or ternary |
| Ranges (`>= 90`, `>= 75` ...) | `if / elif / else` |
| Many exact values | dict lookup or `match-case` |
| Match shapes of data (tuples, etc.) | `match-case` |
| Invalid input / special cases | guard clauses with early return |

---

## 10. Bitwise Operators

Work on the **individual bits** (binary digits) of integers.

| Operator | Name | Rule |
|:--------:|------|------|
| `&` | Bitwise AND | 1 only if **both** bits are 1 |
| `\|` | Bitwise OR | 1 if **at least one** bit is 1 |
| `^` | Bitwise XOR | 1 if the bits are **different** |
| `~` | Bitwise NOT | flips every bit (`~x = -(x+1)`) |
| `<<` | Left shift | shifts bits left (multiplies by 2 each shift) |
| `>>` | Right shift | shifts bits right (divides by 2 each shift) |

**Truth table (bits)**

| A | B | `A & B` | `A \| B` | `A ^ B` |
|:-:|:-:|:-------:|:--------:|:-------:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

```python
a = 5      # 101
b = 3      # 011

print(a & b)     # 1    (001)
print(a | b)     # 7    (111)
print(a ^ b)     # 6    (110)
print(~a)        # -6
print(a << 1)    # 10   (1010)
print(a >> 1)    # 2    (10)
```

> `and`/`or`/`not` work on **whole conditions** (True/False). `&`/`|`/`~` work on the **bits** of numbers.

**Precedence trap:** `&` and `|` bind **tighter** than comparison operators, so they are not a substitute for `and` / `or` in conditions:

```python
a = 50
print(a > 0 & a < 10)      # True  (wrong! parsed as a > (0 & a) < 10)
print(a > 0 and a < 10)    # False (correct)
```

Handy bit tricks in conditions:

```python
n = 6
print("odd" if n & 1 else "even")        # even   (last bit tells odd/even)

n = 16
print(n > 0 and n & (n - 1) == 0)        # True   (power of two)
```

---

## 11. Operators Summary

| Category | Operators | Result |
|----------|-----------|--------|
| Relational | `<  <=  >  >=  ==  !=` | `True` / `False` |
| Logical | `and  or  not` | `True` / `False` (or an operand) |
| Bitwise | `&  \|  ^  ~  <<  >>` | integer |
| Membership | `in  not in` | `True` / `False` |
| Identity | `is  is not` | `True` / `False` |

---

## 12. Quick Cheat Sheet

- Conditional statements make the program **decide** which block to run.
- Relational operators: `<  <=  >  >=  ==  !=`; the result is `True` or `False`.
- `=` assigns; `==` compares. No spaces inside operators (`>=`, not `> =`).
- Syntax: `if cond:` / `elif cond:` / `else:`, with a **colon** and **indented** block (4 spaces).
- Only **one** block in an `if-elif-else` chain runs; `else` has no condition and is last.
- Falsy: `False`, `None`, `0`, `0.0`, `""`, `[]`, `()`, `{}`, `set()`. Everything else is truthy.
- A **compound condition** joins conditions with `and`, `or`, `not` (lowercase).
- **`and`:** True only if both are True. **`or`:** False only if both are False. **`not`:** reverses.
- Precedence: relational, then `not`, then `and`, then `or`. Use parentheses.
- `and` / `or` use **short-circuit** evaluation and return an operand.
- Chained comparison: `0 < a < 10`.
- `x in (1, 2)` instead of `x == 1 or x == 2`; `x is None` instead of `x == None`.
- Ternary: `a if cond else b`.
- `match-case` (3.10+) for pattern matching; dict dispatch for lookup tables.
- Prefer guard clauses and early returns over deep nesting.
- Bitwise operators `& | ^ ~ << >>` work on bits; do not use them in place of `and` / `or`.

---

## 13. Practice Questions

1. What is the difference between `=` and `==`?
2. Which blocks run in an `if / elif / elif / else` chain when more than one condition is true?
3. Why does `if x == 1 or 2:` always run its block?
4. What is the output of `print(0 or "hi", 3 and 0)`?
5. Is `"0"` truthy or falsy? What about `[]`?
6. Rewrite using a ternary: `if n % 2 == 0: r = "even"` / `else: r = "odd"`.
7. What is the output of `print(True or False and False)`?
8. Write a condition that checks whether a character `ch` is a vowel (case-insensitive).
9. Why is `x is None` preferred over `x == None`?
10. Rewrite this nested code with a guard clause or `and`: `if user: if user.is_active: print("ok")`.

<details>
<summary>Show answers</summary>

1. `=` assigns a value to a variable; `==` compares two values and returns `True` or `False`.
2. Only the **first** block whose condition is true runs. The rest (including `else`) are skipped.
3. It parses as `(x == 1) or (2)`, and `2` is always truthy. Use `x == 1 or x == 2` or `x in (1, 2)`.
4. `hi 0` (`0 or "hi"` gives `"hi"`; `3 and 0` gives `0`).
5. `"0"` is a non-empty string, so it is **truthy**. `[]` is **falsy**.
6. `r = "even" if n % 2 == 0 else "odd"`
7. `True`, because `and` is evaluated first (`False and False` is `False`), then `True or False` is `True`.
8. `ch.lower() in "aeiou"` (for a single character).
9. `is` checks identity, and `None` is a singleton, so it is exact and cannot be fooled by a custom `__eq__`.
10. `if user and user.is_active: print("ok")` (or: `if not user or not user.is_active: return`, then continue).

</details>
