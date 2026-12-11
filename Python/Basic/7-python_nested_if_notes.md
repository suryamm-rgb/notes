# Python Nested `if`, `if-elif` Ladder and Challenges
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Recap: Types of Conditional Structures](#1-recap-types-of-conditional-structures)
2. [Nested `if`](#2-nested-if)
3. [`if-elif` Ladder](#3-if-elif-ladder)
4. [Temperature Check](#4-temperature-check)
5. [Generating a Discounted Bill](#5-generating-a-discounted-bill)
6. [Converting a Number to a Name](#6-converting-a-number-to-a-name)
7. [Leap Year](#7-leap-year)
8. [Real-World Examples](#8-real-world-examples)
9. [Challenges and Common Mistakes](#9-challenges-and-common-mistakes)
10. [Quick Cheat Sheet](#10-quick-cheat-sheet)
11. [Practice Questions](#11-practice-questions)

---

## 1. Recap: Types of Conditional Structures

| Structure | Use |
|-----------|-----|
| `if` | Run a block only when a condition is true |
| `if ... else` | Choose between **two** paths |
| `if ... elif ... else` (ladder) | Choose between **many** paths |
| **Nested `if`** | A decision **inside** another decision |

---

## 2. Nested `if`

A **nested if** is an `if` statement placed **inside** another `if` (or `else`) block. The inner condition is checked **only if** the outer condition allows it.

### Syntax 1: `if` inside `if`

```python
if <condition1>:
    if <condition2>:
        statement A
    else:
        statement B
else:
    statement C
```

### Syntax 2: `if` inside `else`

```python
if <condition1>:
    statement A
else:
    if <condition2>:
        statement B
    else:
        statement C
```

### Example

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
```
```
Output:
Entry allowed
```

> **Note:** Indentation decides which `if`/`else` belongs together. Each level of nesting adds **4 more spaces**.

### Flowchart of the example

```
              age >= 18 ?
              /         \
           True         False
            |             |
        has_id ?      "Under age"
        /      \
     True      False
      |          |
 "Entry       "ID required"
  allowed"
```

### Tracing different inputs

```python
def entry(age, has_id):
    if age >= 18:
        if has_id:
            return "Entry allowed"
        else:
            return "ID required"
    else:
        return "Under age"

print(entry(25, True))     # Entry allowed
print(entry(25, False))    # ID required
print(entry(15, True))     # Under age
print(entry(15, False))    # Under age   (inner check is never reached)
```

### `else` belongs to the nearest `if` at the same indentation

```python
x = 5
y = 0

if x > 0:
    if y > 0:
        print("both positive")
else:
    print("x not positive")      # NOT printed: this else pairs with "if x > 0"
# (no output, since x > 0 is True and y > 0 is False, and the inner if has no else)
```

Moving the `else` to the inner level changes the meaning:

```python
if x > 0:
    if y > 0:
        print("both positive")
    else:
        print("y not positive")  # y not positive
```

### Flattening nested `if` with `and`

If the inner `if` has **no `else` of its own**, a nested `if` is the same as one `if` with `and`:

```python
# Nested
if age >= 18:
    if has_id:
        print("Entry allowed")

# Flattened
if age >= 18 and has_id:
    print("Entry allowed")
```

Keep nesting only when each level needs a **different** message / action.

### Flattening with guard clauses

Reject bad cases first and return early; the main path stays un-indented:

```python
def entry(age, has_id):
    if age < 18:
        return "Under age"
    if not has_id:
        return "ID required"
    return "Entry allowed"

print(entry(25, True))     # Entry allowed
print(entry(25, False))    # ID required
print(entry(15, True))     # Under age
```

> Rule of thumb: more than **3 levels** of nesting usually means the code should be flattened (guard clauses, `and`, `elif`, or a helper function).

---

## 3. `if-elif` Ladder

When there are **many mutually exclusive choices**, use a ladder instead of deep nesting.

```python
if <condition1>:
    ...
elif <condition2>:
    ...
elif <condition3>:
    ...
else:
    ...
```

- Conditions are checked **from top to bottom**.
- The **first true condition** runs, and the **rest are skipped**.
- `else` runs only if **none** are true (it is optional).

### Nested if vs elif ladder

| Nested if | elif ladder |
|-----------|-------------|
| Inner decision depends on the outer one | Choices are **independent alternatives** |
| Code moves deeper (more indentation) | Code stays flat and readable |
| Example: "adult? then has ID?" | Example: "grade A, B, C or fail" |

> `else if` is **not** Python. Write **`elif`** (one word).

### A nested `else: if` is just an `elif`

```python
# Nested
if temp == 25:
    print("Normal")
else:
    if temp < 25:
        print("Cold")
    else:
        print("Hot")

# Same thing, flatter
if temp == 25:
    print("Normal")
elif temp < 25:
    print("Cold")
else:
    print("Hot")
```

### Order matters

Because the **first true** condition wins, put the **most specific / largest** condition first:

```python
marks = 95

# Wrong order: everything >= 50 stops at the first test
if marks >= 50:
    print("Pass")            # Pass   (even for 95!)
elif marks >= 90:
    print("Distinction")     # never reached

# Right order
if marks >= 90:
    print("Distinction")     # Distinction
elif marks >= 50:
    print("Pass")
else:
    print("Fail")
```

Because earlier conditions have already failed, later ones can be **simpler**:

```python
if marks >= 90:
    grade = "A"
elif marks >= 75:          # no need to write "marks >= 75 and marks < 90"
    grade = "B"
else:
    grade = "C"
```

### `elif` ladder vs separate `if`s

Separate `if` statements are all checked, so more than one block may run. Use a ladder when only one outcome is allowed.

---

## 4. Temperature Check

**Problem:** If the temperature is 25, print `normal`; below 25, print `cold`; above 25, print `hot`.

```
temp == 25  ->  normal
temp <  25  ->  cold
temp >  25  ->  hot
```

### Program (if-elif ladder)

```python
temp = float(input("Enter temperature: "))

if temp == 25:
    print("Normal")
elif temp < 25:
    print("Cold")
else:
    print("Hot")
```
```
Enter temperature: 18
Cold
```

### Same program using nested if

```python
temp = float(input("Enter temperature: "))

if temp == 25:
    print("Normal")
else:
    if temp < 25:
        print("Cold")
    else:
        print("Hot")
```

> **Corrections to the original code:**
> - `input("enter temperature')` has **mismatched quotes**; use the same quote at both ends: `input("Enter temperature: ")`.
> - `el if` must be written **`elif`** (no space).
> - The `print()` statements must be **indented** inside each block.
> - `print('hot")` also has mismatched quotes.
> - `else` needs no condition, because "hot" is the only case left.

Wrap it in a function so it is easy to test:

```python
def describe(temp):
    if temp == 25:
        return "Normal"
    elif temp < 25:
        return "Cold"
    else:
        return "Hot"

print(describe(25))     # Normal
print(describe(18))     # Cold
print(describe(31.5))   # Hot
```

A three-way comparison can also be done by index (compact but less readable, so use it carefully):

```python
temp = 18
print(["Cold", "Normal", "Hot"][(temp > 25) - (temp < 25) + 1])   # Cold
```

`(temp > 25) - (temp < 25)` is `-1`, `0` or `1` (Booleans act as `0`/`1`); adding 1 gives the list index.

---

## 5. Generating a Discounted Bill

**Discount** = a percentage reduction in the amount.

```
discount   = amount x discount_percent / 100
final bill = amount - discount
```

### Fixed 15% discount

```python
amount = 1000
amount = amount - amount * 0.15
print("Bill amount:", amount)
```
```
Output:
Bill amount: 850.0
```

```
amount * 0.15 = 1000 * 0.15 = 150.0
1000 - 150.0 = 850.0
```

Shorter: `amount *= 0.85` (pay 85% of the amount).

> **Correction:** variable names in the original notes were mixed (`almutn`, `almount`). Python needs the **same name** everywhere, so use `amount`.

### Discount depending on the amount (if-elif ladder)

> The slabs below are an example; change them as the question requires.

```python
amount = float(input("Enter bill amount: "))

if amount >= 5000:
    discount = 0.20
elif amount >= 3000:
    discount = 0.15
elif amount >= 1000:
    discount = 0.10
else:
    discount = 0

final = amount - amount * discount
print("Discount:", amount * discount)
print("Final bill:", final)
```
```
Enter bill amount: 3500
Discount: 525.0
Final bill: 2975.0
```

> **Order matters:** the **largest** slab is checked first. If `amount >= 1000` were first, every large amount would match it and stop there.

Money should be rounded to 2 decimals, and extra rules can be nested (for example, an extra member discount only on larger bills):

```python
amount = 3500
is_member = True

if amount >= 3000:
    rate = 0.15
    if is_member:             # nested: extra 5% only for members on big bills
        rate += 0.05
elif amount >= 1000:
    rate = 0.10
else:
    rate = 0

final = round(amount * (1 - rate), 2)
print(f"Rate: {rate:.0%}, Final bill: {final}")   # Rate: 20%, Final bill: 2800.0
```

> For exact money calculations in real applications, use `decimal.Decimal` instead of `float` to avoid rounding errors.

---

## 6. Converting a Number to a Name

All three programs use an **if-elif ladder**.

### 6.1 Day number to day name

```python
day = int(input("Enter day number (1-7): "))

if day == 1:
    print("Monday")
elif day == 2:
    print("Tuesday")
elif day == 3:
    print("Wednesday")
elif day == 4:
    print("Thursday")
elif day == 5:
    print("Friday")
elif day == 6:
    print("Saturday")
elif day == 7:
    print("Sunday")
else:
    print("Invalid day number")
```
```
Enter day number (1-7): 3
Wednesday
```

### 6.2 Month number to month name

```python
month = int(input("Enter month number (1-12): "))

if month == 1:
    print("January")
elif month == 2:
    print("February")
elif month == 3:
    print("March")
elif month == 4:
    print("April")
elif month == 5:
    print("May")
elif month == 6:
    print("June")
elif month == 7:
    print("July")
elif month == 8:
    print("August")
elif month == 9:
    print("September")
elif month == 10:
    print("October")
elif month == 11:
    print("November")
elif month == 12:
    print("December")
else:
    print("Invalid month number")
```

### 6.3 Digit to words

```python
d = int(input("Enter a digit (0-9): "))

if d == 0:
    print("Zero")
elif d == 1:
    print("One")
elif d == 2:
    print("Two")
elif d == 3:
    print("Three")
elif d == 4:
    print("Four")
elif d == 5:
    print("Five")
elif d == 6:
    print("Six")
elif d == 7:
    print("Seven")
elif d == 8:
    print("Eight")
elif d == 9:
    print("Nine")
else:
    print("Not a single digit")
```

### Shorter alternative: using a list

```python
months = ["January", "February", "March", "April", "May", "June",
          "July", "August", "September", "October", "November", "December"]
m = int(input("Month number: "))
if 1 <= m <= 12:
    print(months[m - 1])
else:
    print("Invalid month number")
```
```
Month number: 3
March
```

### Using `match-case` (Python 3.10+)

```python
d = 1
match d:
    case 0: print("Zero")
    case 1: print("One")      # One
    case _: print("Other")
```

### Using a dictionary

```python
digits = {0: "Zero", 1: "One", 2: "Two", 3: "Three", 4: "Four",
          5: "Five", 6: "Six", 7: "Seven", 8: "Eight", 9: "Nine"}

d = 7
print(digits.get(d, "Not a single digit"))     # Seven
print(digits.get(42, "Not a single digit"))    # Not a single digit
```

Use a ladder when conditions are **ranges**; use a list, dict or `match-case` when they are **exact values**.

---

## 7. Leap Year

### 7.1 What is a leap year?

- A normal year has **365 days** and February has **28 days**.
- A **leap year** has **366 days**, and February has **29 days**.
- The extra day (29 February) is called the **leap day**.

### 7.2 Leap year rule (Gregorian)

A year is a **leap year** if:
- it is **divisible by 4**, **and not divisible by 100**, **or**
- it is **divisible by 400**.

| Year | Divisible by 4? | by 100? | by 400? | Leap year? |
|:----:|:---------------:|:-------:|:-------:|:----------:|
| 2024 | Yes | No | n/a | **Yes** |
| 2023 | No | n/a | n/a | No |
| 1900 | Yes | Yes | No | **No** |
| 2000 | Yes | Yes | Yes | **Yes** |
| 2100 | Yes | Yes | No | **No** |
| 1600 | Yes | Yes | Yes | **Yes** |

### 7.3 Program 1: if-elif ladder (check 100 first)

```python
year = int(input("Enter year: "))

if year % 100 == 0:
    if year % 400 == 0:
        print("Leap year")
    else:
        print("Not a leap year")
elif year % 4 == 0:
    print("Leap year")
else:
    print("Not a leap year")
```

**How it works:**
1. If the year is a **century year** (divisible by 100), it is a leap year only if divisible by 400.
2. Otherwise, if divisible by 4, it is a leap year.
3. Otherwise, it is not.

> **Corrections to the original code:**
> - `==` is comparison; `=` is assignment (`year % 400 = = 0` is invalid).
> - `===` does not exist in Python; use `==`.
> - `el if` must be `elif`.
> - `print()` statements must be indented, and quotes must match: `print("Leap year")`.
> - `"leap here"` and `"not a lipe year"` were typos.

### 7.4 Program 2: nested if (check 4 first)

```python
year = int(input("Enter year: "))

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not a leap year")
    else:
        print("Leap year")
else:
    print("Not a leap year")
```

### 7.5 Program 3: one compound condition

```python
year = int(input("Enter year: "))

if (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0):
    print("Leap year")
else:
    print("Not a leap year")
```

```
2024 -> Leap year       1900 -> Not a leap year
2000 -> Leap year       2023 -> Not a leap year
```

All three programs give the same result for every year.

### Why leap years exist

### 7.6 Why do we need leap years?

The Earth takes about **365.2422 days** (roughly **365.242**) to go once around the Sun. A calendar year of exactly 365 days is therefore **short by about 0.2422 day (almost 6 hours) every year**. Without correction, the calendar would slowly drift away from the seasons.

### 7.7 Julian calendar

- Introduced by **Julius Caesar** (45 BC).
- Rule: **every 4th year is a leap year**.
- Average year length: `365 + 1/4 = 365.25` days (one extra day every 4 years: 365 x 4 + 1 = 1461 days, so 1461 / 4 = 365.25).

```python
if year % 4 == 0:      # Julian rule
    print("leap year")
```

**Problem:** 365.25 is slightly **more than** the real 365.2422, so the Julian calendar gains about **11 minutes per year** (about **1 day in 128 years**). By the 1500s the calendar was about **10 days** ahead of the seasons.

### 7.8 Gregorian calendar

- Introduced by **Pope Gregory XIII** in **1582**, and used almost everywhere today.
- It keeps the 4-year rule but adds **two exceptions** to remove the extra days:

| Rule | Effect | Adjustment |
|------|--------|:----------:|
| Divisible by **4** | leap year | `+ 1/4` |
| Divisible by **100** | **not** a leap year (century years) | `- 1/100` |
| Divisible by **400** | **is** a leap year again | `+ 1/400` |

**Average year length:**

```
365 + 1/4 - 1/100 + 1/400
= 365 + 0.25 - 0.01 + 0.0025
= 365.2425 days
```

This is very close to the real value, **365.2422**.

> **Corrections to the original notes:** the starting number must be **365** (not 364): `365 + 1/4 - 1/100 + 1/400`. Also `1/400 = 0.0025` (not 0.02). The correct total is **365.2425**.

**Check with 400 years:** there are `100 - 4 + 1 = 97` leap years in 400 years, so the days are `400 x 365 + 97 = 146097`, and `146097 / 400 = 365.2425`.

### 7.9 Verify the three programs agree

Wrap each program in a function and compare them over many years:

```python
def leap1(y):
    if y % 100 == 0:
        return y % 400 == 0
    elif y % 4 == 0:
        return True
    else:
        return False

def leap2(y):
    if y % 4 == 0:
        if y % 100 == 0:
            if y % 400 == 0:
                return True
            else:
                return False
        else:
            return True
    else:
        return False

def leap3(y):
    return (y % 4 == 0 and y % 100 != 0) or (y % 400 == 0)

print(all(leap1(y) == leap2(y) == leap3(y) for y in range(1, 3001)))   # True
```

### 7.10 Using the standard library

```python
import calendar

print(calendar.isleap(2024))          # True
print(calendar.isleap(1900))          # False
print(calendar.monthrange(2024, 2))   # (3, 29)   -> (weekday of day 1, number of days)
print(calendar.monthrange(2023, 2)[1])# 28
```

### 7.11 Applying it: days in a month

```python
def days_in_month(month, year):
    if month in (1, 3, 5, 7, 8, 10, 12):
        return 31
    elif month in (4, 6, 9, 11):
        return 30
    elif month == 2:
        if (year % 4 == 0 and year % 100 != 0) or year % 400 == 0:
            return 29
        return 28
    else:
        return None          # invalid month

print(days_in_month(2, 2024))   # 29
print(days_in_month(2, 1900))   # 28
print(days_in_month(4, 2023))   # 30
print(days_in_month(13, 2023))  # None
```

---

## 8. Real-World Examples

### 8.1 Largest of three numbers

**Using nested `if`:**

```python
a, b, c = 5, 7, 3

if a > b:
    if a > c:
        print("a is largest")
    else:
        print("c is largest")
else:
    if b > c:
        print("b is largest")
    else:
        print("c is largest")
# b is largest
```

**Using `and` (flat):**

```python
a, b, c = 5, 7, 3

if a >= b and a >= c:
    print("a is largest")
elif b >= c:
    print("b is largest")
else:
    print("c is largest")
# b is largest
```

> Use `>=` so that ties are handled correctly (for example `a = b = 9`, `c = 3`).

**Shortcut:** `print(max(a, b, c))` gives `7`.

### 8.2 Grading with eligibility (nested vs flat)

Rule: a student must have at least **75% attendance** to be graded; then grade by marks.

```python
def grade(marks, attendance):
    if attendance >= 75:                 # nested version
        if marks >= 90:
            return "A"
        elif marks >= 75:
            return "B"
        elif marks >= 50:
            return "C"
        else:
            return "Fail"
    else:
        return "Not eligible"

print(grade(92, 80))   # A
print(grade(60, 80))   # C
print(grade(92, 60))   # Not eligible
```

**Flat version using a guard clause:**

```python
def grade(marks, attendance):
    if attendance < 75:
        return "Not eligible"
    if marks >= 90:
        return "A"
    if marks >= 75:
        return "B"
    if marks >= 50:
        return "C"
    return "Fail"

print(grade(80, 90))   # B
print(grade(30, 90))   # Fail
```

### 8.3 ATM withdrawal (nested, then flattened)

**Nested version:**

```python
balance = 5000
pin_ok = True
amount = 2000

if pin_ok:
    if amount > 0:
        if amount <= balance:
            if amount % 100 == 0:
                balance -= amount
                print(f"Withdrawn {amount}. Balance: {balance}")
            else:
                print("Enter an amount in multiples of 100")
        else:
            print("Insufficient balance")
    else:
        print("Invalid amount")
else:
    print("Invalid PIN")
# Withdrawn 2000. Balance: 3000
```

**Flattened with an `elif` ladder of failure checks:**

```python
balance = 5000
pin_ok = True
amount = 2000

if not pin_ok:
    print("Invalid PIN")
elif amount <= 0:
    print("Invalid amount")
elif amount > balance:
    print("Insufficient balance")
elif amount % 100 != 0:
    print("Enter an amount in multiples of 100")
else:
    balance -= amount
    print(f"Withdrawn {amount}. Balance: {balance}")
# Withdrawn 2000. Balance: 3000
```

**As a function with guard clauses:**

```python
def withdraw(balance, amount, pin_ok):
    if not pin_ok:
        return balance, "Invalid PIN"
    if amount <= 0:
        return balance, "Invalid amount"
    if amount > balance:
        return balance, "Insufficient balance"
    if amount % 100 != 0:
        return balance, "Enter an amount in multiples of 100"
    return balance - amount, "Success"

print(withdraw(5000, 2000, True))    # (3000, 'Success')
print(withdraw(5000, 9000, True))    # (5000, 'Insufficient balance')
print(withdraw(5000, 250, True))     # (5000, 'Enter an amount in multiples of 100')
print(withdraw(5000, 500, False))    # (5000, 'Invalid PIN')
```

---

## 9. Challenges and Common Mistakes

### Solved challenges

### Solved challenge 1: Simple calculator (if-elif with nested if)

```python
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))
op = input("Enter operator (+ - * /): ")

if op == '+':
    print(a + b)
elif op == '-':
    print(a - b)
elif op == '*':
    print(a * b)
elif op == '/':
    if b != 0:                       # nested if
        print(a / b)
    else:
        print("Cannot divide by zero")
else:
    print("Invalid operator")
```

### Solved challenge 2: Nature of roots of a quadratic equation

```python
a = float(input("a: "))
b = float(input("b: "))
c = float(input("c: "))

d = b ** 2 - 4 * a * c          # discriminant

if d > 0:
    print("Two different real roots")
elif d == 0:
    print("Two equal real roots")
else:
    print("Complex roots")
```

> This assumes `a != 0`. For a robust program, check `if a == 0:` first and report that the equation is not quadratic.

### Solved challenge 3: Type of triangle from its sides

```python
a = int(input("Side 1: "))
b = int(input("Side 2: "))
c = int(input("Side 3: "))

if a == b and b == c:
    print("Equilateral")
elif a == b or b == c or a == c:
    print("Isosceles")
else:
    print("Scalene")
```

### Practice problems (try these yourself)

1. Check whether a number is **positive, negative or zero**.
2. Find the **largest of three numbers** (use nested `if`, then `and`).
3. Find the **smallest of three numbers**.
4. Check whether a triangle is **valid** (sum of any two sides must be greater than the third).
5. Grade calculator from marks (A, B, C, D, Fail).
6. **BMI category:** BMI = weight(kg) / height(m)^2, then print underweight, normal, overweight or obese.
7. Check whether a character is a **vowel, consonant, digit or special character**.
8. **Electricity bill** with slab rates (first 100 units at one rate, next 100 at another, and so on).
9. Input a date (day, month, year) and check if it is **valid** (use the leap year check for February).
10. Number of **days in a given month** (use the leap year check for February).
11. Convert a **marks percentage** to a class: Distinction, First, Second, Pass, Fail.
12. Check whether a number is **divisible by both 3 and 5**.

### Common mistakes to avoid

| Mistake | Correct |
|---------|---------|
| `el if`, `else if` | `elif` |
| `if x = 5:` | `if x == 5:` |
| `x === 5` | `x == 5` |
| Missing colon `:` | `if x > 5:` |
| Mismatched quotes `'hot"` | `"hot"` or `'hot'` |
| Statements not indented | Indent 4 spaces inside every block |
| `else` with a condition | `else:` has no condition |
| Wrong order of conditions in a ladder | Put the most specific / largest condition first |
| Comparing `input()` text to a number | Convert first: `int(input(...))` |
| 4+ levels of nesting | Flatten with `and`, `elif`, guard clauses or a function |

---

## 10. Quick Cheat Sheet

- **Nested if:** an `if` inside another `if` or `else`; the inner condition is checked only when the outer one allows it.
- **if-elif ladder:** many mutually exclusive choices; the **first true** condition runs and the rest are skipped.
- Use **`elif`**, not `else if` or `el if`; `else` has no condition and comes last.
- Indentation (4 spaces per level) decides which block each statement belongs to; an `else` pairs with the `if` at the same indentation.
- Nested `if` with no inner `else` can be flattened: `if a and b:`. An `else: if` is an `elif`.
- Guard clauses (check bad cases first, then return) keep code flat.
- Order of ladder conditions matters: put the largest / most specific first.
- Temperature check: `==` 25 normal, `<` 25 cold, otherwise hot.
- Discounted bill: `amount = amount - amount * 0.15`; the largest slab is checked first.
- Day, month and digit to name programs use a ladder of `==` checks, with `else` for invalid input; lists, dicts and `match-case` are shorter.
- **Leap year:** Earth takes about 365.2422 days to orbit the Sun.
- Julian calendar: every 4th year is a leap year, giving an average of 365.25 days.
- Gregorian calendar (1582): `365 + 1/4 - 1/100 + 1/400 = 365.2425` days.
- Leap year rule: **divisible by 4 and not by 100, or divisible by 400**.
- 2024 and 2000 are leap years; 1900, 2100 and 2023 are not.

---

## 11. Practice Questions

1. What is a nested `if`, and when is the inner condition checked?
2. How many blocks of an `if-elif-else` ladder can run? Which one?
3. Flatten this using `and`: `if a > 0:` / `if b > 0:` / `print("both")`.
4. Why is `elif marks >= 90` after `if marks >= 50` a bug?
5. Which `if` does an `else` belong to?
6. List the three conditions of the Gregorian leap year rule and say whether 1900 and 2000 are leap years.
7. What is the average Gregorian year length, and how do you check it using 400 years?
8. Rewrite the nested temperature program using `elif`.
9. Write a guard-clause version of: if age < 18 print "Under age", else if no ID print "ID required", else "Entry allowed".
10. Why does the calculator program need a nested `if` inside the `'/'` branch?

<details>
<summary>Show answers</summary>

1. An `if` placed inside another `if` or `else` block. The inner condition is checked only when the outer condition allows it (its block is entered).
2. At most **one**: the first block whose condition is true (or `else` if none are).
3. `if a > 0 and b > 0: print("both")`
4. Every mark of 50 or more (including 95) matches the first test, so the distinction branch is never reached. Check the larger value first.
5. The nearest preceding `if` at the **same indentation level**.
6. Divisible by 4 (leap), divisible by 100 (not leap), divisible by 400 (leap again). 1900 is **not** a leap year (divisible by 100, not 400); 2000 **is** (divisible by 400).
7. `365 + 1/4 - 1/100 + 1/400 = 365.2425`. In 400 years there are `100 - 4 + 1 = 97` leap years, so `(400 x 365 + 97) / 400 = 146097 / 400 = 365.2425`.
8. `if temp == 25: print("Normal")` / `elif temp < 25: print("Cold")` / `else: print("Hot")`
9. ```python
   if age < 18:
       print("Under age")
   elif not has_id:
       print("ID required")
   else:
       print("Entry allowed")
   ```
10. Division is the only operation that can fail for some inputs (`b == 0`), so it needs its own extra check for the divisor before dividing.

</details>
