# Python Nested Loops & Pattern Programs
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [What is a Nested Loop?](#1-what-is-a-nested-loop)
2. [How Nested Loops Execute](#2-how-nested-loops-execute)
3. [Printing Styles (end, sep, f-strings)](#3-printing-styles-end-sep-f-strings)
4. [Prime Numbers from 1 to 100](#4-prime-numbers-from-1-to-100)
5. [Pattern Programs: The Method](#5-pattern-programs-the-method)
6. [Star Patterns](#6-star-patterns)
7. [Number and Alphabet Patterns](#7-number-and-alphabet-patterns)
8. [break and continue in Nested Loops](#8-break-and-continue-in-nested-loops)
9. [More Nested Loop Programs](#9-more-nested-loop-programs)
10. [Advanced Topics](#10-advanced-topics)
11. [Common Mistakes](#11-common-mistakes)
12. [Quick Cheat Sheet](#12-quick-cheat-sheet)
13. [Practice Questions](#13-practice-questions)

---

## 1. What is a Nested Loop?

A **nested loop** is a **loop inside another loop**.

- The first loop is the **outer loop**.
- The loop inside it is the **inner loop**.

A single loop:

```python
for i in range(1, 4):
    print(i)
```

```
1
2
3
```

A nested loop:

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(i, '-', j)
```

```
1 - 1
1 - 2
1 - 3
2 - 1
2 - 2
2 - 3
3 - 1
3 - 2
3 - 3
```

### Golden rule

> For **every one round** of the outer loop, the inner loop runs **completely** (all its rounds).

Total rounds = outer rounds x inner rounds = 3 x 3 = **9**.

The inner loop does not have to be a `range`. Any iterable works, and the inner range may depend on the outer variable.

```python
for word in ["hi", "yo"]:
    for ch in word:
        print(word, ch)
# hi h
# hi i
# yo y
# yo o

for i in range(1, 4):
    for j in range(i):          # inner rounds = i (1, then 2, then 3)
        print(i, j)
# 1 0
# 2 0
# 2 1
# 3 0
# 3 1
# 3 2
```

Rounds are **outer x inner** only when the inner size is fixed. Otherwise add up the inner sizes: 1 + 2 + 3 = 6 above.

- Python has **no block scope**: loop variables stay alive after the loops finish.

```python
for i in range(3):
    for j in range(2):
        pass
print(i, j)      # 2 1   (both still exist)
```

- If the inner iterable is **empty**, the inner body never runs, but the outer loop still does.
- Total work is the **sum of the inner sizes**, which is why `O(n * m)` is the usual estimate for two loops (see section 10).

---

## 2. How Nested Loops Execute

### Flow chart

```mermaid
flowchart TD
    A([Start]) --> B{Outer loop: more i?}
    B -- Yes --> C{Inner loop: more j?}
    C -- Yes --> D[Run inner body]
    D --> C
    C -- No --> B
    B -- No --> E([Stop])
```

### Trace table

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(i, '-', j)
```

| Outer `i` | Inner `j` values   | Printed                  |
|-----------|--------------------|--------------------------|
| 1         | 1, 2, 3            | `1-1`, `1-2`, `1-3`      |
| 2         | 1, 2, 3            | `2-1`, `2-2`, `2-3`      |
| 3         | 1, 2, 3            | `3-1`, `3-2`, `3-3`      |

Think of a **clock**: the minute hand (inner) goes all the way round for every single step of the hour hand (outer).

### Indentation decides everything

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(j, end=' ')     # inside inner loop
    print()                   # inside outer loop only (after inner finishes)
print("done")                 # outside both loops
```

The expression after `in` is evaluated **once per entry into that loop**. So the inner `range(...)` is rebuilt for every outer round.

```python
for i in range(1, 4):
    print("outer", i)
    for j in range(i):          # new range(i) each time
        print("  inner", j)
# outer 1
#   inner 0
# outer 2
#   inner 0
#   inner 1
# outer 3
#   inner 0
#   inner 1
#   inner 2
```

Reassigning the loop variable inside the body does **not** change how many times the loop runs; the next round takes the next value from the iterator.

```python
for i in range(3):
    i = 10                  # overwritten, but the loop still runs 3 times
    print(i, end=' ')
# 10 10 10
```

Each `for` creates an **iterator** (`iter(range(...))`) and calls `next()` on it. For a nested loop there is one live iterator per loop level. Never add or remove items of a list you are looping over; iterate over a copy (`for x in lst[:]`) if you must change it.

---

## 3. Printing Styles (end, sep, f-strings)

By default `print()` ends with a **new line**. Use `end` to change that.

### Print each row on one line

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(i, ',', j, end=' ')
    print('')                 # moves to the next line after each row
```

```
1 , 1 1 , 2 1 , 3
2 , 1 2 , 2 2 , 3
3 , 1 3 , 2 3 , 3
```

> 📝 Your note had `end=')` which is a syntax error. It must be `end=' '` (a space) or `end=''` (nothing).

### Cleaner alternatives

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(i, j, sep=',', end='  ')     # 1,1  1,2  1,3
    print()

for i in range(1, 4):
    for j in range(1, 4):
        print(f"({i},{j})", end=' ')       # (1,1) (1,2) (1,3)
    print()
```

| Option    | Meaning                                   | Default |
|-----------|-------------------------------------------|---------|
| `end=`    | what to print **after** the output        | `'\n'`  |
| `sep=`    | what to put **between** multiple values   | `' '`   |

`print('')` and `print()` both just print a new line.

Unpack a list into `print` with `*`, and align columns with format specs.

```python
row = [1, 2, 3]
print(*row)                      # 1 2 3
print(*row, sep=', ')            # 1, 2, 3
print(' '.join(map(str, row)))   # 1 2 3

for i in range(1, 4):
    for j in range(1, 4):
        print(f"{i * j:>3}", end='')     # width 3, right aligned
    print()
#   1  2  3
#   2  4  6
#   3  6  9
```

Many tiny `print` calls are slow. Build each row as one string and print once, or write to `sys.stdout`.

```python
import sys

for i in range(1, 4):
    print(''.join(str(i * j).rjust(3) for j in range(1, 4)))   # one print per row

sys.stdout.write("no automatic newline")
sys.stdout.write("\n")
print("progress", end='', flush=True)   # flush=True forces the text out now
```

- `end=''` output may stay in the buffer until a newline; use `flush=True` for progress bars.
- `print(..., file=sys.stderr)` sends the text to the error stream instead.

---

## 4. Prime Numbers from 1 to 100

### Idea

A prime has **exactly 2 factors** (1 and itself). For **each number** `n` from 1 to 100 (outer loop), **count its factors** (inner loop).

### Correct program

```python
for n in range(1, 101):          # outer loop: each number
    count = 0                    # reset for every number
    for i in range(1, n + 1):    # inner loop: test each divisor
        if n % i == 0:
            count += 1
    if count == 2:
        print(n, end=' ')
```

Output:

```
2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 53 59 61 67 71 73 79 83 89 97
```

(25 primes below 100.)

### What was wrong in the draft notes?

```python
n = 100
count = 0
for i in range(1, n+1)
    for n % i == 0:        # ❌
        count += 1
if count == 2
    print(n)
```

| Problem                                   | Fix                                        |
|-------------------------------------------|--------------------------------------------|
| Only checked the single number `100`      | add an **outer loop** `for n in range(1, 101)` |
| `for n % i == 0:` is not valid            | use **`if`** `n % i == 0:`                 |
| `count` set only once                     | **reset `count = 0`** for each `n`         |
| Missing colons after `for` and `if`       | add `:`                                    |

**Using `break` and `for-else`:**

```python
for n in range(2, 101):
    for i in range(2, n):
        if n % i == 0:
            break
    else:
        print(n, end=' ')       # runs only if no divisor found
# 2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 53 59 61 67 71 73 79 83 89 97
```

`for-else`: the `else` block runs only when the loop finished **without** hitting `break`.

**Checking only up to the square root** (a composite number always has a divisor <= its square root):

```python
import math

for n in range(2, 101):
    for i in range(2, math.isqrt(n) + 1):
        if n % i == 0:
            break
    else:
        print(n, end=' ')
# 2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 53 59 61 67 71 73 79 83 89 97
```

| Method                  | Inner-loop work for each n |
|-------------------------|----------------------------|
| Count all factors       | n rounds                   |
| break at first divisor  | up to n - 2 rounds         |
| square-root limit       | about √n rounds            |

**Sieve of Eratosthenes** (the fastest simple method for a whole range): cross out multiples of each prime.

```python
limit = 100
is_prime = [True] * (limit + 1)
is_prime[0] = is_prime[1] = False
for i in range(2, math.isqrt(limit) + 1):
    if is_prime[i]:
        for j in range(i * i, limit + 1, i):      # start at i*i, step i
            is_prime[j] = False
print([n for n, p in enumerate(is_prime) if p])
# [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]
```

(Add `import math` at the top.) The sieve is roughly `O(n log log n)`, against about `O(n * sqrt(n))` for the square-root method.

---

## 5. Pattern Programs: The Method

### The universal rule

```
Outer loop  ->  controls the ROWS
Inner loop  ->  controls the COLUMNS (what to print in each row)
print()     ->  after the inner loop, moves to the NEXT ROW
```

### Template

```python
for i in range(1, rows + 1):        # each row
    for j in range(1, cols + 1):    # each column in that row
        print('*', end='')
    print()                         # new line after each row
```

### How to solve any pattern (4 questions)

1. How many **rows**? (outer loop range)
2. In row `i`, how many **spaces**?
3. In row `i`, how many **stars / numbers**?
4. Do you print a **new line** after each row?

Every pattern is a **rule on `(i, j)`**: print the character when the rule is true, a space otherwise.

```python
n = 4
for i in range(1, n + 1):
    for j in range(1, n + 1):
        print('*' if j <= i else ' ', end='')    # rule: column <= row
    print()
# *
# **
# ***
# ****
```

Spaces and stars are two separate counts per row. Work them out in a small table (row -> spaces, stars) **before** writing code.

Wrap a pattern in a function with `n` as a parameter, and let string methods do the padding.

```python
def pyramid(n):
    for i in range(1, n + 1):
        print(('*' * (2 * i - 1)).center(2 * n - 1).rstrip())

pyramid(3)
#   *
#  ***
# *****
```

Prefer building one string per row (`' ' * a + '*' * b`) to printing character by character: it is shorter and faster. Keep the inner-loop version when the rule depends on **both** `i` and `j` (hollow shapes, checkerboards).

---

## 6. Star Patterns

All examples use 5 rows. Beginner: basic shapes. Intermediate: aligned shapes and pyramids. Advanced: diamond, hollow shapes.

### Pattern 1: Square

```python
for i in range(1, 6):
    for j in range(1, 6):
        print('*', end='')
    print('')
```

```
*****
*****
*****
*****
*****
```

Add a space (`end=' '`) to make it look more square: `* * * * *`.

### Pattern 2: Right-angled triangle (increasing)

Print `*` only when the column `j` is **not greater than** the row `i`.

```python
for i in range(1, 6):
    for j in range(1, 6):
        if i >= j:
            print('*', end='')
    print('')
```

```
*
**
***
****
*****
```

**Better version:** let the inner loop run only `i` times.

```python
for i in range(1, 6):
    for j in range(1, i + 1):
        print('*', end='')
    print()
# *
# **
# ***
# ****
# *****
```

**Shortcut using string repetition** (no inner loop needed):

```python
for i in range(1, 6):
    print('*' * i)
# same output as above
```

> 📝 Your note had `print('*', * i )`, which is invalid. The correct form is `print('*' * i)`.

| Row `i` | Stars |
|---------|-------|
| 1       | 1     |
| 2       | 2     |
| 3       | 3     |
| 4       | 4     |
| 5       | 5     |

### Pattern 3: Inverted right triangle

Row 1 has 5 stars, row 2 has 4, ... row 5 has 1. So row `i` has `6 - i` stars, which is `6 - (i - 1) - 1 + 1` → the inner range ends at `6 - (i - 1)`.

```python
for i in range(1, 6):
    for j in range(1, 6 - (i - 1)):
        print('*', end='')
    print('')
```

```
*****
****
***
**
*
```

Simplified: `for j in range(1, 7 - i)` or `print('*' * (6 - i))`.

| Row `i` | Inner range              | Stars |
|---------|--------------------------|-------|
| 1       | `range(1, 6)`            | 5     |
| 2       | `range(1, 5)`            | 4     |
| 3       | `range(1, 4)`            | 3     |
| 4       | `range(1, 3)`            | 2     |
| 5       | `range(1, 2)`            | 1     |

### Pattern 4: Right-aligned inverted triangle (with spaces)

Row `i` needs `i - 1` spaces, then `6 - i` stars.

```python
for i in range(1, 6):
    print(" " * (i - 1) + "*" * (6 - i))
```

```
*****
 ****
  ***
   **
    *
```

> 📝 Your note had `" " * (i-6)`. A **negative** repeat count gives an empty string (no spaces at all). The spaces must be `(i - 1)` here. Also the line must be one `print(...)` with the correct brackets and a `+` between the spaces and the stars.

In the same two-loop style:

```python
for i in range(1, 6):
    for s in range(1, i):            # i - 1 spaces
        print(' ', end='')
    for j in range(1, 6 - (i - 1)):  # 6 - i stars
        print('*', end='')
    print()
# *****
#  ****
#   ***
#    **
#     *
```

### Pattern 5: Right-aligned triangle (increasing)

Row `i` needs `5 - i` spaces, then `i` stars.

```python
for i in range(1, 6):
    print(" " * (5 - i) + "*" * i)
```

```
    *
   **
  ***
 ****
*****
```

### Pattern 6: Pyramid

Row `i` needs `5 - i` spaces and `2i - 1` stars.

```python
for i in range(1, 6):
    print(" " * (5 - i) + "*" * (2 * i - 1))
```

```
    *
   ***
  *****
 *******
*********
```

### Pattern 7: Inverted pyramid

Row `i` needs `i - 1` spaces and `11 - 2i` stars.

```python
for i in range(1, 6):
    print(" " * (i - 1) + "*" * (11 - 2 * i))
```

```
*********
 *******
  *****
   ***
    *
```

### Pattern 8: Diamond

Pyramid on top, then an inverted pyramid **without repeating the middle row**.

```python
n = 5
for i in range(1, n + 1):
    print(" " * (n - i) + "*" * (2 * i - 1))
for i in range(n - 1, 0, -1):
    print(" " * (n - i) + "*" * (2 * i - 1))
```

```
    *
   ***
  *****
 *******
*********
 *******
  *****
   ***
    *
```

### Pattern 9: Hollow square

Print `*` only on the **border** (first/last row or first/last column).

```python
n = 5
for i in range(1, n + 1):
    for j in range(1, n + 1):
        if i == 1 or i == n or j == 1 or j == n:
            print('*', end=' ')
        else:
            print(' ', end=' ')
    print()
```

```
* * * * * 
*       * 
*       * 
*       * 
* * * * * 
```

### Hollow pyramid

Only the first and last star of each row (and the whole last row) are printed.

```python
n = 5
for i in range(1, n + 1):
    row = [' '] * (n - i)                       # left padding
    for j in range(2 * i - 1):
        row.append('*' if i == n or j in (0, 2 * i - 2) else ' ')
    print(''.join(row))
#     *
#    * *
#   *   *
#  *     *
# *********
```

### Formula summary (n = number of rows)

| Pattern                    | Spaces in row `i` | Stars in row `i` |
|----------------------------|-------------------|------------------|
| Square                     | 0                 | `n`              |
| Right triangle             | 0                 | `i`              |
| Inverted triangle          | 0                 | `n - i + 1`      |
| Right-aligned triangle     | `n - i`           | `i`              |
| Right-aligned inverted     | `i - 1`           | `n - i + 1`      |
| Pyramid                    | `n - i`           | `2i - 1`         |
| Inverted pyramid           | `i - 1`           | `2(n - i) + 1`   |

---

## 7. Number and Alphabet Patterns

### Numbers 1 to i in each row

```python
for i in range(1, 6):
    for j in range(1, i + 1):
        print(j, end=' ')
    print()
```

```
1 
1 2 
1 2 3 
1 2 3 4 
1 2 3 4 5 
```

### Row number repeated

```python
for i in range(1, 6):
    for j in range(1, i + 1):
        print(i, end=' ')
    print()
```

```
1 
2 2 
3 3 3 
4 4 4 4 
5 5 5 5 5 
```

### Floyd's triangle (running counter)

```python
num = 1
for i in range(1, 6):
    for j in range(1, i + 1):
        print(num, end=' ')
        num += 1
    print()
```

```
1 
2 3 
4 5 6 
7 8 9 10 
11 12 13 14 15 
```

### Alphabet triangle

```python
for i in range(1, 6):
    for j in range(i):
        print(chr(65 + j), end=' ')     # 65 is 'A'
    print()
```

```
A 
A B 
A B C 
A B C D 
A B C D E 
```

### Multiplication table grid

```python
for i in range(1, 6):
    for j in range(1, 6):
        print(f"{i * j:3}", end='')     # width 3 for alignment
    print()
```

```
  1  2  3  4  5
  2  4  6  8 10
  3  6  9 12 15
  4  8 12 16 20
  5 10 15 20 25
```

### Mirrored number pyramid (1 2 1 style)

```python
n = 4
for i in range(1, n + 1):
    left = ''.join(str(j) for j in range(1, i + 1))        # 1..i
    right = ''.join(str(j) for j in range(i - 1, 0, -1))   # i-1..1
    print(' ' * (n - i) + left + right)
#    1
#   121
#  12321
# 1234321
```

This works while the numbers are single digits (up to 9). Beyond that, use `str(j).rjust(width)` or separate the numbers with spaces.

### Pascal's triangle with the previous row

```python
row = [1]
for _ in range(5):
    print(' '.join(map(str, row)).center(20).rstrip())
    row = [a + b for a, b in zip([0] + row, row + [0])]
#         1
#        1 1
#       1 2 1
#      1 3 3 1
#     1 4 6 4 1
```

Each new row is the sum of neighbouring pairs of the previous row, padded with zeros at both ends.

---

## 8. break and continue in Nested Loops

### `break` exits only the inner loop

```python
for i in range(1, 4):
    for j in range(1, 4):
        if j == 2:
            break
        print(i, j)
```

```
1 1
2 1
3 1
```

The inner loop stops at `j == 2`, but the **outer loop carries on**.

### `continue` skips one inner round

```python
for i in range(1, 4):
    for j in range(1, 4):
        if j == 2:
            continue
        print(i, j)
```

```
1 1
1 3
2 1
2 3
3 1
3 3
```

### Exit BOTH loops

**Option 1: flag variable**

```python
found = False
for i in range(1, 5):
    for j in range(1, 5):
        if i * j == 6:
            print(i, j)          # 2 3
            found = True
            break
    if found:
        break
```

**Option 2: put the loops in a function and `return`**

```python
def find_pair():
    for i in range(1, 5):
        for j in range(1, 5):
            if i * j == 6:
                return i, j

print(find_pair())     # (2, 3)
```

**Option 3: `for-else` trick** (trickier to read, best saved for when you know it well)

```python
for i in range(1, 5):
    for j in range(1, 5):
        if i * j == 6:
            print(i, j)
            break
    else:
        continue      # inner loop did NOT break -> keep going
    break             # inner loop broke -> break the outer loop too
# 2 3
```

Remember: `else` after a loop runs when the loop was **not** stopped by `break`.

**Flatten the loops with `itertools.product`:** one loop means one `break`.

```python
from itertools import product

for i, j in product(range(1, 5), repeat=2):
    if i * j == 6:
        print(i, j)       # 2 3
        break
```

**Get the first match with `next()` and a generator:**

```python
pair = next(((i, j) for i in range(1, 5) for j in range(1, 5) if i * j == 6), None)
print(pair)               # (2, 3)
```

**Use an exception** (useful when the exit happens deep inside several loops or calls):

```python
class Found(Exception):
    pass

try:
    for i in range(1, 5):
        for j in range(1, 5):
            if i * j == 6:
                raise Found((i, j))
except Found as e:
    print(e.args[0])      # (2, 3)
```

Choose a **function with `return`** in most cases: it is the easiest to read. Avoid `goto`-style tricks; Python has no labelled `break`.


---

## 9. More Nested Loop Programs

### Work with a 2D list (matrix)

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
]

for row in matrix:
    for value in row:
        print(value, end=' ')
    print()
# 1 2 3
# 4 5 6
# 7 8 9

total = 0
for row in matrix:
    for value in row:
        total += value
print(total)              # 45
```

### Unique pairs (inner range depends on outer variable)

```python
for i in range(1, 5):
    for j in range(i + 1, 5):
        print((i, j), end=' ')
# (1, 2) (1, 3) (1, 4) (2, 3) (2, 4) (3, 4)
```

### Count how many times the inner body runs

```python
count = 0
for i in range(1, 6):
    for j in range(1, i + 1):
        count += 1
print(count)       # 15  ->  1+2+3+4+5 = n(n+1)/2
```

### Index-based access and transpose

```python
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
for r in range(len(matrix)):
    for c in range(len(matrix[r])):
        print(matrix[r][c], end=' ')
    print()
# 1 2 3
# 4 5 6
# 7 8 9

transpose = [[matrix[r][c] for r in range(3)] for c in range(3)]
print(transpose)          # [[1, 4, 7], [2, 5, 8], [3, 6, 9]]
```

### Armstrong / perfect-number style search between 1 and 1000 (idea)

Outer loop picks the number, inner loop (or a `while` loop) tests it, just like the prime example.

### Idioms for 2D data

```python
print(sum(map(sum, matrix)))                       # 45
print([v for row in matrix for v in row])          # [1, 2, 3, 4, 5, 6, 7, 8, 9]
print(list(zip(*matrix)))                          # [(1, 4, 7), (2, 5, 8), (3, 6, 9)]  (transpose)
```

### Gotcha: building a grid

```python
grid = [[0] * 3] * 3          # ❌ three names for the SAME row
grid[0][0] = 1
print(grid)                   # [[1, 0, 0], [1, 0, 0], [1, 0, 0]]

grid = [[0] * 3 for _ in range(3)]    # ✅ a new row each time
grid[0][0] = 1
print(grid)                   # [[1, 0, 0], [0, 0, 0], [0, 0, 0]]
```

### Three levels deep

```python
triples = [(a, b, c) for c in range(1, 21) for b in range(1, c) for a in range(1, b) if a*a + b*b == c*c]
print(triples)                # [(3, 4, 5), (6, 8, 10), (5, 12, 13), (9, 12, 15), (8, 15, 17), (12, 16, 20)]
```

---

## 10. Advanced Topics

### Never reuse the same variable name

```python
for i in range(3):
    for i in range(3):      # ❌ overwrites the outer i
        print(i, end=' ')
# 0 1 2 0 1 2 0 1 2
```

The outer loop still runs 3 times (it takes its value from its own iterator), but the inner `i` hides it, which makes the code confusing.

### Nested `while` and mixed loops

```python
i = 1
while i <= 3:
    for j in range(1, 4):
        print(i * j, end=' ')
    print()
    i += 1
# 1 2 3
# 2 4 6
# 3 6 9
```

### Nested comprehension

```python
pairs = [(i, j) for i in range(1, 4) for j in range(1, 4)]
table = [[i * j for j in range(1, 6)] for i in range(1, 6)]
print(pairs[:4])      # [(1, 1), (1, 2), (1, 3), (2, 1)]
print(table[1])       # [2, 4, 6, 8, 10]
```

The **order** in the comprehension matches the nested `for` order (outer first).

### `itertools.product` replaces nested loops

```python
from itertools import product

for i, j in product(range(1, 4), range(1, 4)):
    print(i, j)
# 1 1
# 1 2
# ...
# 3 3
```

### Time cost grows fast

| Nesting depth | Rounds (n = 1000) |
|---------------|-------------------|
| 1 loop        | 1,000             |
| 2 nested      | 1,000,000         |
| 3 nested      | 1,000,000,000     |

Two nested loops are **O(n²)**, three are **O(n³)**. Avoid deep nesting on big data when a better method exists (sets, dictionaries, math formulas).

```python
a = [3, 8, 1, 9]
b = [5, 1, 7]

# O(len(a) * len(b)): nested loops
common = [x for x in a for y in b if x == y]

# O(len(a) + len(b)): a set lookup replaces the inner loop
common = [x for x in a if x in set(b)]      # build set(b) once outside for large data
print(common)         # [1]
```

### `combinations` for unique pairs

```python
from itertools import combinations

print(list(combinations(range(1, 5), 2)))
# [(1, 2), (1, 3), (1, 4), (2, 3), (2, 4), (3, 4)]
```

This is the same result as the "unique pairs" nested loop in section 9.

### Measuring

```python
import timeit
print(timeit.timeit("[i*j for i in range(100) for j in range(100)]", number=100))  # seconds (varies)
```

Comprehensions usually beat the equivalent loop with `append` by a modest margin; measure before optimising.

---

## 11. Common Mistakes

| Mistake                                      | Fix                                          |
|----------------------------------------------|----------------------------------------------|
| `for n % i == 0:`                            | use `if n % i == 0:`                         |
| `print()` placed inside the inner loop       | put it **after** the inner loop (outer level)|
| Missing `end=''` so everything prints vertically | add `end=''` or `end=' '`               |
| `print('*', * i)`                            | `print('*' * i)`                             |
| `end=')`                                     | `end=' '`                                    |
| Typos `rnage`, `pirnt`                       | `range`, `print`                             |
| Missing colon or wrong indentation           | every `for`/`if`/`else` ends with `:`, indent consistently |
| Off-by-one with `range`                      | stop value is excluded: use `range(1, n + 1)`|

| Mistake                                      | Fix                                          |
|----------------------------------------------|----------------------------------------------|
| Forgetting to reset `count = 0` for each number | put `count = 0` **inside** the outer loop |
| `" " * (i - 6)` (negative count)             | gives `''`; use the correct positive count   |
| Using the same variable in both loops        | use different names (`i`, `j`, `k`)          |
| `break` expected to leave both loops         | it leaves only the inner one; use a flag, function or `for-else` |

| Mistake                                      | Fix                                          |
|----------------------------------------------|----------------------------------------------|
| `[[0] * 3] * 3` to build a grid              | `[[0] * 3 for _ in range(3)]`                |
| Changing a list while looping over it        | loop over a copy: `for x in lst[:]`          |
| Deep nesting over big data                   | use sets/dicts, `itertools`, or a better algorithm |
| Using a trailing `else` without understanding it | `else` runs only when no `break` happened |

---

## 12. Quick Cheat Sheet

| Need                         | Code                                           |
|------------------------------|------------------------------------------------|
| Rows then columns            | `for i in range(1, n+1): for j in range(1, n+1): ...; print()` |
| Stay on the same line        | `print(x, end=' ')`                            |
| New line after each row      | `print()` after the inner loop                 |
| Stars in row `i`             | `'*' * i`                                      |

| Need                         | Code                                           |
|------------------------------|------------------------------------------------|
| Inner depends on outer       | `for j in range(i)` or `range(i + 1, n)`       |
| Leave both loops             | flag + `break`, or function + `return`         |
| Aligned numbers              | `f"{x:>3}"`                                    |
| Total rounds, triangle       | `n(n+1)/2`                                     |

| Need                         | Code                                           |
|------------------------------|------------------------------------------------|
| Flatten nested loops         | `itertools.product(a, b)`                      |
| Unique pairs                 | `itertools.combinations(seq, 2)`               |
| Prime test                   | check divisors up to `math.isqrt(n)`, or a sieve |
| Pyramid row                  | `(' ' * (n-i)) + '*' * (2*i-1)`                |
| Grid of rows                 | `[[0]*c for _ in range(r)]`                    |
| Transpose                    | `list(zip(*matrix))`                           |

---

## 13. Practice Questions

Predict the output before running.

```python
# 1
for i in range(1, 4):
    for j in range(1, 3):
        print(i * j, end=' ')

# 2
count = 0
for i in range(3):
    for j in range(4):
        count += 1
print(count)

# 3
for i in range(1, 4):
    for j in range(i):
        print(j, end=' ')
    print()

# 4
print(" " * -3 == "")
```

```python
# 5
for i in range(3):
    for j in range(3):
        if i == j:
            continue
        print(i, j, end='; ')

# 6
count = 0
for i in range(1, 6):
    for j in range(i, 6):
        count += 1
print(count)

# 7
for i in range(3):
    for j in range(3):
        if j == 1:
            break
        print(i, j, end='; ')

# 8
print(len([(i, j) for i in range(4) for j in range(i)]))
```

```python
# 9
grid = [[0] * 2] * 2
grid[0][0] = 1
print(grid)

# 10
for i in range(2, 6):
    for j in range(2, i):
        if i % j == 0:
            break
    else:
        print(i, end=' ')
```

<details>
<summary>Answers</summary>

1. `1 2 2 4 3 6`
2. `12` (3 x 4)
3. Three lines:
   ```
   0
   0 1
   0 1 2
   ```
4. `True` (a negative repeat count gives an empty string)
5. `0 1; 0 2; 1 0; 1 2; 2 0; 2 1;`
6. `15` (5 + 4 + 3 + 2 + 1)
7. `0 0; 1 0; 2 0;` (the inner loop breaks at `j == 1`)
8. `6` (0 + 1 + 2 + 3)
9. `[[1, 0], [1, 0]]` (both rows are the same list object)
10. `2 3 5` (the `else` runs only when no divisor was found)

</details>

### Mini challenges

1. Print the multiplication tables from 1 to 10 using nested loops.
2. Print the hollow right-angled triangle.
3. Print this number pyramid:

```
    1
   121
  12321
 1234321
```

4. Print this pattern:

```
1 2 3 4 5
1 2 3 4
1 2 3
1 2
1
```

5. Print all pairs `(i, j)` where `i + j == 10` and both are between 1 and 9.
6. Print all prime numbers between 1 and 500 using the square-root method.
7. Print Pascal's triangle for 5 rows.
