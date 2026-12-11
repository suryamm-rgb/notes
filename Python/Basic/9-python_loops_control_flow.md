# Python Loops & Control Flow
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [What is a Loop?](#1-what-is-a-loop)
2. [while Loop](#2-while-loop)
3. [Counter Pattern](#3-counter-pattern)
4. [Working with Digits of a Number](#4-working-with-digits-of-a-number)
5. [Summation Logic](#5-summation-logic)
6. [Finding Max and Min](#6-finding-max-and-min)
7. [Infinite Loops](#7-infinite-loops)
8. [break Statement](#8-break-statement)
9. [continue Statement](#9-continue-statement)
10. [else with while](#10-else-with-while)
11. [for Loop](#11-for-loop)
12. [pass Statement](#12-pass-statement)
13. [match-case](#13-match-case)
14. [while vs for](#14-while-vs-for)
15. [Common Mistakes](#15-common-mistakes)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. What is a Loop?

A **loop** is used to **repeat statements** without writing them again and again.

Python has two loops:

| Loop         | Also known as    | Best used when                               |
|--------------|------------------|----------------------------------------------|
| `while` loop | sentinel loop    | you repeat **until a condition becomes False** (number of repeats unknown) |
| `for` loop   | for-each loop    | you repeat **for each item** in a collection or a fixed number of times |

Both can do the same repeating work. The choice is about which is more natural.

Three tools change how a loop behaves:

| Statement  | Effect                                              |
|------------|-----------------------------------------------------|
| `break`    | come **out** of the loop completely                 |
| `continue` | **skip** the rest of this round, go to the next     |
| `pass`     | **do nothing** (placeholder)                        |

- A loop body is a **block**: every statement indented under the header repeats.
- Loops can be **nested** (a loop inside a loop) and can contain `if` statements.
- Choose by the question you can answer up front: *"how many times / over what?"* → `for`; *"until what happens?"* → `while`.

- A `for` loop works on any **iterable**. Internally Python calls `iter()` once, then `next()` repeatedly until `StopIteration` is raised.
- A `while` loop just re-evaluates its condition each round (so the condition can contain function calls, which then run every time).
- Loops do **not** create a new scope: variables created inside stay visible after the loop (only functions, classes and comprehensions have their own scope).

```python
it = iter([10, 20])
print(next(it))   # 10
print(next(it))   # 20
# next(it) now raises StopIteration -> this is how a for loop knows to stop
```

---

## 2. while Loop

### Syntax

```python
while <condition>:
    statement 1
    statement 2
statement 3          # outside the loop (not indented)
```

> ✅ Indentation decides which statements are **inside** the loop.

### Control flow

1. Check the condition.
2. If **True** → run the loop body, then go back to step 1.
3. If **False** → leave the loop and run the next statement after it.

### Flow chart

```mermaid
flowchart TD
    A([Start]) --> B[Statement 1]
    B --> C{while condition?}
    C -- True --> D[Loop body statements]
    D --> C
    C -- False --> E[Statement after loop]
    E --> F([Stop])
```

Text version:

```
Start
  |
Statement 1
  |
  v
+-> while condition ---- False ---> Statement after loop --> Stop
|        |
|      True
|        |
+-- loop body
```

### Example: countdown

Without a loop you must repeat code:

```python
n = 5
print(n)
n = n - 1     # decrement the counter
print(n)
n = n - 1
```

With a loop:

```python
n = 5
while n > 0:
    print(n)
    n = n - 1
```

Output:

```
5
4
3
2
1
```

### Three things every while loop needs

| Part                | In the example   |
|---------------------|------------------|
| 1. Initialisation   | `n = 5`          |
| 2. Condition        | `n > 0`          |
| 3. Update           | `n = n - 1`      |

> ⚠️ If you forget the update, the condition never becomes False and you get an **infinite loop**.

### Shortcut operators

```python
n -= 1     # same as n = n - 1
i += 1     # same as i = i + 1
```

Loop until the user gives a **sentinel** value, and use compound conditions:

```python
total = 0
n = int(input("number (0 to stop): "))
while n != 0:
    total += n
    n = int(input("number (0 to stop): "))
print(total)

# compound condition
tries = 0
found = False
while tries < 3 and not found:
    tries += 1
    found = (tries == 2)
print(tries, found)       # 2 True
```

The **walrus operator** `:=` (Python 3.8+) assigns and tests in one step, removing the duplicated `input()` line:

```python
total = 0
while (n := int(input("number (0 to stop): "))) != 0:
    total += n
print(total)
```

- The condition is re-evaluated **every round**, so keep it cheap (compute `len(x)` once if `x` does not change).
- Don't mutate the thing you are looping over unless you intend to; `while stack:` (pop until empty) is a safe, idiomatic way to consume a list:

```python
stack = [1, 2, 3]
while stack:              # empty list is falsy
    print(stack.pop())    # 3 2 1
```

- In CPython, `for i in range(n)` is usually **faster** than a `while i < n: i += 1` counter loop, because the increment and comparison run in C instead of bytecode.
- Any `for` loop can be rewritten as `while`, but not always the other way round (e.g. "until the user quits").

---

## 3. Counter Pattern

A **counter** is a variable that counts how many times something happened. It starts at 0 and changes by a fixed step.

### Multiplication table

```python
n = 3
i = 0
while i < 10:
    i = i + 1
    print(n * i)
```

Output: `3 6 9 12 15 18 21 24 27 30`

> 📝 Your note had `print(n * 3)`, which would print `9` ten times. Use `n * i` to get a table.

Formatted version:

```python
n = 3
i = 1
while i <= 10:
    print(f"{n} x {i} = {n * i}")
    i += 1
```

Output: `3 x 1 = 3`, `3 x 2 = 6`, ... , `3 x 10 = 30`

A counter can also count **only items that meet a condition**, and can step by any amount:

```python
numbers = [4, 7, 10, 3, 8]
evens = 0
i = 0
while i < len(numbers):
    if numbers[i] % 2 == 0:
        evens += 1
    i += 1
print(evens)           # 3

i = 0
while i <= 20:         # step of 5
    print(i, end=" ")  # 0 5 10 15 20
    i += 5
```

- Counting occurrences of many items at once: `collections.Counter`.
- Use `sum(1 for ...)` to count matches without a manual counter.

```python
from collections import Counter

print(Counter("banana"))                       # Counter({'a': 3, 'n': 2, 'b': 1})
print(sum(1 for x in numbers if x % 2 == 0))   # 3
```

---

## 4. Working with Digits of a Number

### The two key operations

| Operation | Meaning                    | `2546` gives |
|-----------|----------------------------|--------------|
| `n % 10`  | **last digit**             | `6`          |
| `n // 10` | **remove** the last digit  | `254`        |

```python
n = 2546
r = n % 10     # 6
n = n // 10    # 254
```

### Print every digit (from the right)

```python
n = 4365
while n > 0:
    r = n % 10
    print(r)
    n = n // 10
```

Output: `5 6 3 4` (one per line)

### Challenge 1: Count the digits

```python
n = 2546
i = 0
while n > 0:
    i = i + 1
    n = n // 10
print(i)        # 4
```

### Challenge 2: Sum of the digits

```python
n = 1345
total = 0
while n > 0:
    r = n % 10
    total = total + r
    n = n // 10
print(total)    # 13
```

### Challenge 3: Reverse a number

```python
n = 1257
rev = 0
while n > 0:
    r = n % 10
    rev = rev * 10 + r
    n = n // 10
print(rev)      # 7521
```

**Trace table (n = 1257):**

| Step | r | rev            | n    |
|------|---|----------------|------|
| 1    | 7 | 0*10 + 7 = 7   | 125  |
| 2    | 5 | 7*10 + 5 = 75  | 12   |
| 3    | 2 | 75*10 + 2 = 752| 1    |
| 4    | 1 | 752*10 + 1 = 7521 | 0 |

### Challenge 4: Palindrome check

A palindrome reads the same forwards and backwards. Keep a **copy** of the original, because the loop destroys `n`.

```python
n = 1221
rev = 0
m = n            # copy of original
while n > 0:
    r = n % 10
    rev = rev * 10 + r
    n = n // 10

if rev == m:
    print("palindrome")
else:
    print("not a palindrome")
```

### Handling edge cases and Armstrong numbers

A digit loop must handle `0` and negatives. A "do-while" style loop (run once, then test) counts the digits of `0` correctly:

```python
n = -450
n = abs(n)
count = 0
while True:
    count += 1
    n //= 10
    if n == 0:
        break
print(count)        # 3
```

Armstrong number (each digit raised to the number of digits sums to the number):

```python
n = 153
power = len(str(n))        # 3 digits
m, total = n, 0
while m > 0:
    total += (m % 10) ** power
    m //= 10
print(total == n)          # True  (1 + 125 + 27 = 153)
```

- These loops work for **positive** numbers. For `n = 0` the loop never runs (so "count digits" gives `0`, but it should be `1`). For negative numbers use `n = abs(n)` first.
- Shortcut using `divmod`:

```python
n = 2546
while n > 0:
    n, r = divmod(n, 10)    # quotient and remainder together
    print(r)                # 6 4 5 2
```

- String approach (simple but uses memory):

```python
n = 12321
s = str(n)
print(len(s))               # 5      digit count
print(sum(int(d) for d in s))   # 9      digit sum
print(s == s[::-1])         # True   palindrome check
```

- Reversing digits is **O(d)** with `d` digits (about `log10(n)` rounds). Very large ints are fine: Python has no overflow, though `str(n)` of huge numbers has a conversion-size limit (default 4300 digits, Python 3.11+).

---

## 5. Summation Logic

Pattern: start with `total = 0`, then keep adding.

```python
total = 0
total = total + i
```

### Sum of the first n numbers

```python
n = 5
i = 0
total = 0
while i < n:
    i = i + 1
    total = total + i
print(total)     # 15  (1+2+3+4+5)
```

| Round | i | total |
|-------|---|-------|
| 1     | 1 | 1     |
| 2     | 2 | 3     |
| 3     | 3 | 6     |
| 4     | 4 | 10    |
| 5     | 5 | 15    |

> ⚠️ Avoid naming a variable `sum`, `max` or `min`. These are **built-in functions**, and your variable hides them. The notes above use `total`, `Max`, `Min` instead.

### Related patterns

```python
# product (factorial) - start with 1, NOT 0
n = 5
fact = 1
i = 1
while i <= n:
    fact *= i
    i += 1
print(fact)      # 120
```

Formula check: sum of 1..n = `n * (n + 1) // 2`.

Running total, average and conditional sums:

```python
numbers = [7, 41, 6, 64, 93]
total = 0
i = 0
while i < len(numbers):
    total += numbers[i]
    i += 1
print(total)                    # 211
print(total / len(numbers))     # 42.2  (average)

odd_total = 0
for x in numbers:
    if x % 2 == 1:
        odd_total += x
print(odd_total)                # 141  (7 + 41 + 93)
```

```python
from itertools import accumulate
import math

print(list(accumulate([1, 2, 3, 4, 5])))   # [1, 3, 6, 10, 15]  running totals
print(sum([0.1] * 10))                     # 0.9999999999999999  (float error adds up)
print(math.fsum([0.1] * 10))               # 1.0   (exact-rounded float sum)
print(sum(range(1, 101)))                  # 5050
```

- Prefer the built-in `sum()`: it is implemented in C and is much faster than a Python loop.
- Always initialise the accumulator with the right **identity**: `0` for `+`, `1` for `*`, `""` for string joining (but use `"".join(...)`, not repeated `+=`, for speed).

---

## 6. Finding Max and Min

### Idea

```
numbers = [7, 41, 6, 64, 93]
```

You need: how many elements, a counter, read each element, and compare it with the current max/min.

```python
if x > Max:
    Max = x
if x < Min:
    Min = x
```

### Find the maximum (reading input)

```python
n = 5
print("enter", n, "numbers")
i = 0
Max = float("-inf")       # smaller than any number
while i < n:
    i = i + 1
    x = int(input())
    if x > Max:
        Max = x
print("max element", Max)
```

### Find both max and min

```python
n = 5
print("enter", n, "numbers")
i = 0
Max = float("-inf")
Min = float("inf")
while i < n:
    i = i + 1
    x = int(input())
    if x > Max:
        Max = x
    if x < Min:
        Min = x
print("max element", Max)
print("min element", Min)
```

> ⚠️ **Bug in the original notes:** setting `Max = 0` fails when all numbers are negative (the answer would wrongly be `0`). Setting `Min = 0` after `Min = float("inf")` also ruins the min. Use `float("-inf")` / `float("inf")` and don't overwrite them.

### On a ready-made list

```python
numbers = [7, 41, 6, 64, 93]
Max = numbers[0]          # another safe start: first element
Min = numbers[0]
for x in numbers:
    if x > Max:
        Max = x
    if x < Min:
        Min = x
print(Max, Min)           # 93 6
```

Built-in shortcut: `max(numbers)`, `min(numbers)`.

### Position of the max, and ties

Track the **index** as well as the value:

```python
numbers = [7, 41, 6, 64, 93, 93]
Max = numbers[0]
pos = 0
for i in range(1, len(numbers)):
    if numbers[i] > Max:       # strict '>' keeps the FIRST maximum on ties
        Max = numbers[i]
        pos = i
print(Max, pos)                # 93 4
```

```python
words = ["kiwi", "banana", "fig"]
print(max(words, key=len))          # banana     (compare by a key function)
print(min(words))                   # banana     (alphabetical, no key)
print(max([], default=0))           # 0          (no ValueError on empty input)

import heapq
print(heapq.nlargest(2, [7, 41, 6, 64, 93]))   # [93, 64]
```

- `max()` / `min()` raise `ValueError` on an empty iterable unless you give `default=`.
- On ties, `max()` returns the **first** maximal item.
- Both make one pass: **O(n)** time, **O(1)** extra memory, and they work on generators too.

---

## 7. Infinite Loops

An **infinite loop** never stops because its condition never becomes False.

```python
while True:
    statement 1
    statement 2
```

### Examples

```python
# 1. while True
i = 0
while True:
    i = i + 1
    print(i)          # prints 1, 2, 3, ... forever

# 2. condition always true
i = 0
while i >= 0:
    i = i + 1         # i only grows, so i >= 0 stays True
    print(i)

# 3. forgot to change the variable
n = 10
while n == 10:
    print(n)          # n never changes -> prints 10 forever
```

### This one is NOT infinite

```python
i = 0
while i < 10:
    i = i + 1
    print(i)          # prints 1 to 10, then stops
```

> 🛑 To stop a running infinite loop in a terminal press **Ctrl + C**.

### Infinite loops on purpose

`while True` with a `break` is a very common, useful pattern (menus, input validation, servers, games).

```python
while True:
    password = input("Enter password: ")
    if password == "python123":
        print("Access granted")
        break
    print("Wrong, try again")
```

### How to avoid accidental infinite loops

1. Make sure the loop variable is **updated** in every path.
2. Make sure the update moves **towards** making the condition False.
3. Be careful with floats: `while x != 1.0: x += 0.1` may never be exactly `1.0`. Use `<` instead.
4. Add a safety counter while debugging.

```python
x = 0.0
safety = 0
while x != 1.0 and safety < 20:     # x never hits exactly 1.0 (float drift: 0.1 is not exact)
    x += 0.1
    safety += 1
print(safety, x)     # 20 2.0000000000000004  (loop ended only because of the safety counter)
```

5. In long-running programs add a timeout or a maximum number of retries (`for attempt in range(5):` is often safer than `while True`).

---

## 8. break Statement

`break` is used to **come out of the loop** immediately.

```python
while True:
    statement 1
    if <condition>:
        break
    statement 2
statement 3       # runs after break
```

### Example

```python
i = 0
while True:
    i = i + 1
    if i > 10:
        break
    print(i)
```

Output: `1 2 3 4 5 6 7 8 9 10`

When `i` becomes 11, `break` runs, so `print(i)` is skipped and the loop ends.

- `break` affects **only the innermost loop**.
- Code after `break` in the same round is skipped.
- Typical use: stop searching once the item is found.

```python
numbers = [4, 9, 15, 22, 30]
target = 15
i = 0
while i < len(numbers):
    if numbers[i] == target:
        print("found at index", i)
        break
    i += 1
# found at index 2
```

- `break` outside a loop is a `SyntaxError: 'break' outside loop`.
- To leave **nested** loops use a flag, or put the loops in a function and `return`:

```python
def find_pair(grid, target):
    for r, row in enumerate(grid):
        for c, val in enumerate(row):
            if val == target:
                return r, c          # leaves both loops at once
    return None

print(find_pair([[1, 2], [3, 4]], 3))   # (1, 0)
```

- `break` still runs `finally` blocks and `with` cleanup on the way out:

```python
for i in range(3):
    try:
        break
    finally:
        print("cleanup")     # printed once, even though we broke out
```

---

## 9. continue Statement

`continue` **skips the remaining statements of the current round** and jumps back to the loop condition.

```python
while <condition>:
    statement 1
    statement 2
    if <condition>:
        continue       # skip statement 3 for this round
    statement 3
```

### Example

```python
i = 0
while i < 10:
    i = i + 1
    if i % 3 == 0:
        continue
    print(i)
```

Output: `1 2 4 5 7 8 10` (3, 6 and 9 are skipped)

### Break vs continue

| Statement  | What happens                    | Loop continues? |
|------------|---------------------------------|-----------------|
| `break`    | leaves the loop                 | No              |
| `continue` | skips to the next round         | Yes             |

`continue` also affects only the **innermost** loop, and it is a good way to avoid deep nesting (a "guard clause"):

```python
for line in ["a", "", "b"]:
    if not line:
        continue              # skip blanks instead of wrapping the rest in an if
    print(line.upper())       # A  B
```

### Pitfall: continue in a while loop

Put the **update before** `continue`, otherwise you create an infinite loop.

```python
# WRONG - infinite loop when i == 3
i = 0
while i < 10:
    if i == 3:
        continue      # i never increases again
    i += 1

# RIGHT
i = 0
while i < 10:
    i += 1
    if i == 3:
        continue
    print(i)              # 1 2 4 5 6 7 8 9 10
```

In a `for` loop this pitfall does not exist, because the next item is fetched automatically. Another fix for `while` is to do the update in the header-like position of the body (as above) or to rewrite it as a `for`.

---

## 10. else with while

### Where `else` can be used

`else` works with `if`, `while`, `for` and `try`.

```python
if <condition>:
    statement 1
else:
    statement 2
```

### while-else syntax

```python
while <condition>:
    statement 1
    statement 2
else:
    statement 3        # runs when the loop ends normally
statement 4
```

### Rule

| How the loop ended                          | Does `else` run? |
|---------------------------------------------|------------------|
| Condition became **False** (normal finish)  | ✅ Yes           |
| Loop was stopped by **`break`**             | ❌ No            |

### Example

```python
i = 0
while i < 5:
    i = i + 1
    if i == 3:
        break
    print(i)
else:
    print("end of loop")
print("end of program")
```

Output:

```
1
2
end of program
```

`break` ran at `i == 3`, so the `else` part was skipped. Remove the `if i == 3: break` and the output becomes `1 2 3 4 5`, `end of loop`, `end of program`.

> 📝 The word is spelled `else` (the original notes had a typo `esle`).

### Equivalent code without `else`

`while-else` is the same as using a flag. Knowing both helps you read other people's code:

```python
i = 0
broke = False
while i < 5:
    i += 1
    if i == 3:
        broke = True
        break
if not broke:
    print("end of loop")    # same as the else block; not printed here
```

Also: if the condition is False the **first time**, the body never runs but `else` still runs.

```python
i = 10
while i < 5:
    print("body")
else:
    print("else ran")        # else ran
```

### The "search" pattern

`else` reads as "no break happened", which is perfect for "not found".

```python
n = 29
i = 2
while i < n:
    if n % i == 0:
        print("not prime")
        break
    i += 1
else:
    print("prime")        # loop finished without finding a divisor   -> prime
```

- `return`, an exception, `continue` (does not count) and normal exit: only `break` skips `else`.
- Many style guides suggest a comment such as `# no break` next to `else:` because the keyword reads confusingly.

---

## 11. for Loop

### For-each

A `for` loop goes through items **one by one**.

```python
for item in sequence:
    statement 1
    statement 2
```

```python
for ch in "hello":
    print(ch)                 # h e l l o

for x in [7, 5, 12]:
    print(x)                  # 7 5 12
```

### range()

| Form                     | Produces                | Example → values       |
|--------------------------|-------------------------|------------------------|
| `range(stop)`            | `0` to `stop-1`         | `range(5)` → 0 1 2 3 4 |
| `range(start, stop)`     | `start` to `stop-1`     | `range(2, 6)` → 2 3 4 5|
| `range(start, stop, step)` | stepping by `step`    | `range(2, 10, 3)` → 2 5 8 |
| negative step            | counts down             | `range(5, 0, -1)` → 5 4 3 2 1 |

> The **stop value is never included**.

```python
for i in range(1, 6):
    print(i)                  # 1 2 3 4 5
```

### The while examples written as for loops

```python
# sum of first n numbers
total = 0
for i in range(1, 6):
    total += i
print(total)                  # 15

# countdown
for n in range(5, 0, -1):
    print(n)
```

`break`, `continue` and `else` work in `for` too.

```python
for i in range(1, 11):
    if i % 3 == 0:
        continue
    print(i)                  # 1 2 4 5 7 8 10

for i in range(10):
    if i == 3:
        break
else:
    print("no break")         # skipped because of break
```

Useful helpers:

```python
names = ["Asha", "Ravi", "Meena"]

for index, name in enumerate(names, start=1):
    print(index, name)

ages = [21, 25, 30]
for name, age in zip(names, ages):
    print(name, age)

d = {"a": 1, "b": 2}
for key, value in d.items():
    print(key, value)
```

### Nested loops

```python
for i in range(1, 4):
    for j in range(1, i + 1):
        print("*", end=" ")
    print()
```

```
* 
* * 
* * * 
```

`break` inside the inner loop only exits the **inner** loop.

- `for` works on any **iterable** (list, tuple, string, dict, set, file, generator).
- Don't change a list's size while looping over it. Loop over a copy: `for x in lst[:]:`.
- Loop variable stays alive after the loop (`for i in range(3): pass` → `i` is `2`).
- List comprehension is a compact for loop: `[x*x for x in range(5) if x % 2 == 0]` → `[0, 4, 16]`.
- If the sequence is **empty** the loop variable is never created (`NameError` if you use it afterwards).
- Re-assigning the loop variable inside the body does **not** change the iteration; the next item is still fetched from the iterator.
- Removing items from a list while iterating it skips elements:

```python
lst = [2, 4, 6, 8]
for x in lst:
    lst.remove(x)
print(lst)             # [4, 8]   (not [])

lst = [2, 4, 6, 8]
for x in lst[:]:       # iterate over a copy
    lst.remove(x)
print(lst)             # []
```

- **Late binding** in closures: functions made in a loop all see the final value.

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])                  # [2, 2, 2]
funcs = [lambda i=i: i for i in range(3)]    # bind the current value
print([f() for f in funcs])                  # [0, 1, 2]
```

---

## 12. pass Statement

`pass` **does nothing**. Python needs at least one statement in every block, so `pass` is a placeholder.

```python
for i in range(5):
    pass                      # TODO: write later

while False:
    pass

if x > 10:
    pass                      # handle later
else:
    print("small")

def my_function():
    pass

class MyClass:
    pass
```

| Statement  | Effect                                       |
|------------|----------------------------------------------|
| `pass`     | nothing happens, execution continues normally|
| `continue` | skip to the next round of the loop           |
| `break`    | leave the loop                               |

```python
for i in range(5):
    if i == 2:
        pass          # does nothing, print still runs
    print(i)          # 0 1 2 3 4

for i in range(5):
    if i == 2:
        continue      # skips print for 2
    print(i)          # 0 1 3 4
```

- `pass` is a real statement; `...` (Ellipsis) and a docstring can also serve as a placeholder body.
- Use `pass` to create an empty custom exception or an empty branch you want to be explicit about.

```python
class MyError(Exception):
    pass

def todo():
    ...            # also valid placeholder

try:
    int("x")
except ValueError:
    pass           # deliberately ignore the error
```

- Silent `except: pass` hides bugs. Catch a **specific** exception and log it, or use `contextlib.suppress(ValueError)` to make the intent clear.
- `pass` produces no runtime effect, it only satisfies the grammar. Python still needs it, since an empty block is a `SyntaxError` (`IndentationError: expected an indented block`).
- In `match`, `case _: pass` explicitly means "ignore everything else".

---

## 13. match-case

> Requires **Python 3.10 or newer**. It is Python's structural pattern matching, similar to `switch` in other languages but more powerful.

```python
match value:
    case pattern1:
        statements
    case pattern2:
        statements
    case _:
        default statements
```

```python
day = 3

match day:
    case 1:
        print("Monday")
    case 2:
        print("Tuesday")
    case 3:
        print("Wednesday")
    case _:
        print("Other day")
```

Output: `Wednesday`

- `_` is the **wildcard** (default case, matches anything).
- Python tests cases **top to bottom** and runs the **first** match only.
- No `break` is needed and there is **no fall-through**.

**OR patterns** using `|`:

```python
status = 403

match status:
    case 200:
        print("OK")
    case 401 | 403:
        print("Not allowed")
    case 404:
        print("Not found")
    case _:
        print("Unknown")
```

**Guards** using `if`:

```python
n = 15

match n:
    case x if x < 0:
        print("negative")
    case 0:
        print("zero")
    case x if x % 2 == 0:
        print("positive even")
    case _:
        print("positive odd")
```

**Capture patterns** (a plain name binds the value):

```python
match command:
    case "quit":
        print("bye")
    case other:                 # catches everything and stores it in `other`
        print("unknown:", other)
```

**Sequence patterns**

```python
point = (0, 5)

match point:
    case (0, 0):
        print("origin")
    case (x, 0):
        print("on x-axis at", x)
    case (0, y):
        print("on y-axis at", y)
    case (x, y):
        print("point", x, y)
```

```python
match [1, 2, 3, 4]:
    case [first, *rest]:
        print(first, rest)      # 1 [2, 3, 4]
```

**Mapping (dict) patterns**

```python
data = {"type": "circle", "radius": 4}

match data:
    case {"type": "circle", "radius": r}:
        print("circle area", 3.14 * r * r)
    case {"type": "rect", "w": w, "h": h}:
        print("rect area", w * h)
```

**Class patterns**

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p = Point(0, 7)
match p:
    case Point(x=0, y=y):
        print("on y-axis at", y)
    case Point(x=x, y=0):
        print("on x-axis at", x)
```

**More patterns**

```python
# nested patterns, `as` binding, ignoring the rest with *_
match ("move", (3, 4), "fast"):
    case ("move", (x, y), speed) if speed == "fast":
        print("fast move to", x, y)        # fast move to 3 4

match 5:
    case (1 | 2 | 3) as small:
        print("small", small)
    case int() | float() as num:           # class pattern checks the type
        print("number", num)               # number 5

match [1, 2, 3, 4]:
    case [a, b, *_]:
        print(a, b)                        # 1 2

# mapping pattern with **rest
match {"id": 1, "name": "Asha", "age": 21}:
    case {"id": i, **rest}:
        print(i, rest)                     # 1 {'name': 'Asha', 'age': 21}
```

- A dataclass sets `__match_args__`, so you may write `case Point(0, y):` (positional). For ordinary classes define `__match_args__ = ("x", "y")` yourself.
- Sequence patterns match lists and tuples but **not** `str`, `bytes` or `bytearray` (use a literal or `case str():` for those).
- Performance is similar to an `if/elif` chain (cases are tried in order); put the most common case first.

**Gotchas**

- A bare name in a `case` is a **capture**, not a comparison. To compare with a constant, use a dotted name (`Color.RED`) or a literal.
- `case None`, `case True`, `case False` match by identity.
- The `_` case should be **last**, otherwise it hides everything below it. A bare capture (`case other:`) that is not last is a `SyntaxError` ("makes remaining patterns unreachable").

```python
RED = 1
# match 2:
#     case RED:        # captures 2 into a NEW variable RED; always matches (not a comparison)
#         ...
#     case _: ...      # SyntaxError: name capture 'RED' makes remaining patterns unreachable
```

### if-elif vs match

| Use                                        | Choose                   |
|--------------------------------------------|--------------------------|
| range checks (`x > 10`)                    | `if / elif`              |
| one value with many exact options          | `match`                  |
| structure of data (tuple, dict, class)     | `match`                  |

---

## 14. while vs for

| Feature                  | `while`                         | `for`                              |
|--------------------------|---------------------------------|------------------------------------|
| Typical use              | repeat **until a condition** fails | repeat **for each item / n times** |
| Number of rounds known?  | not necessarily                 | usually yes                        |
| Counter                  | you create and update it        | handled automatically              |
| Risk of infinite loop    | higher                          | very low                           |
| Example                  | read input until user types "q" | print every item in a list         |
| Supports break/continue/else | ✅                          | ✅                                 |

Same task written both ways:

```python
# for: sum 1..5
total = 0
for i in range(1, 6):
    total += i

# while: same result
total = 0
i = 1
while i <= 5:
    total += i
    i += 1
print(total)       # 15
```

Use `while` when the stopping point depends on something that happens **during** the loop (user input, a search, convergence, a queue becoming empty).

- `for` uses the iterator protocol (`iter` / `next`), so it also works on lazy sources such as files and generators without loading everything in memory.
- `for` over `range` avoids manual counter bugs and is faster in CPython.
- `while True` + `break` is the idiom for "loop-and-a-half" problems (read, test, then process) where neither loop reads cleanly.

---

## 15. Common Mistakes

| Mistake                              | Fix                                             |
|--------------------------------------|-------------------------------------------------|
| Forgetting the update (`i += 1`)     | add it inside the loop                          |
| Wrong indentation                    | indent everything that belongs in the loop      |
| `Max = 0` for finding the max        | use `float("-inf")` or the first element        |
| `continue` before the update         | update first, then `continue`                   |
| Using `=` instead of `==` in a condition | `while n == 10:`                            |
| Naming variables `sum`, `max`, `min` | use `total`, `Max`, `Min`                       |
| Forgetting the stop value is excluded in `range` | `range(1, n + 1)` to include `n`    |
| Digit loops with `n = 0` or negatives | handle those cases separately                  |

| Mistake                                           | Fix                                              |
|---------------------------------------------------|--------------------------------------------------|
| `break` only leaves the **inner** loop            | use a flag or a function with `return`           |
| Using `while x != 1.0` with floats                | use `<` / `<=` or `math.isclose`                 |
| Forgetting `else` runs when the loop never starts | remember: only `break` skips `else`              |
| Updating the counter after `continue`/`break`     | put the update before them                       |

| Mistake                                           | Fix                                              |
|---------------------------------------------------|--------------------------------------------------|
| Removing items while iterating a list             | iterate over a copy or build a new list          |
| Lambdas in a loop capture the variable, not the value | bind with a default argument (`lambda i=i: i`) |
| `case NAME:` in `match` treats NAME as a capture  | use a dotted name (`Color.RED`) or a literal     |
| Silent `except: pass` inside loops                | catch specific exceptions and log them           |
| Re-computing `len(x)` or an expensive call in the `while` condition | compute once before the loop        |

---

## Quick Cheat Sheet

```text
while cond:            repeat while cond is True (init, test, UPDATE)
for x in iterable:     repeat for each item;  range(stop) | range(start, stop[, step])
break                  leave the innermost loop (skips loop's else)
continue               jump to the next round (update first in a while!)
pass                   do nothing (placeholder)
loop ... else          else runs only if the loop did NOT end with break
while True + break     "loop until something happens" idiom
n % 10 / n // 10       last digit / drop last digit        divmod(n, 10) gives both
total = 0 / fact = 1   start values for sum / product
Max = float("-inf")    safe start for max;  Min = float("inf") for min
match x: case ...:     Python 3.10+; | = or, `if` = guard, _ = default, *rest, {**rest}
Ctrl + C               stop an infinite loop
```

---

## Practice Questions

Predict the output before running.

```python
# 1
i = 0
while i < 5:
    i += 1
    if i == 2:
        continue
    print(i)

# 2
for i in range(2, 10, 3):
    print(i)

# 3
i = 0
while i < 3:
    i += 1
else:
    print("done", i)

# 4
for i in range(5):
    if i == 3:
        break
else:
    print("finished")
print("end")

# 5
n = 1234
total = 0
while n:
    total += n % 10
    n //= 10
print(total)

# 6
x = 7
match x:
    case 1 | 2:
        print("small")
    case n if n > 5:
        print("big", n)
    case _:
        print("other")

# 7
for i in range(3):
    for j in range(3):
        if j == 1:
            break
        print(i, j)

# 8
i = 10
while i < 5:
    print("body")
else:
    print("else ran")

# 9
lst = [2, 4, 6, 8]
for x in lst:
    lst.remove(x)
print(lst)

# 10
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])
```

<details>
<summary>Answers</summary>

1. `1 3 4 5` (2 is skipped)
2. `2 5 8`
3. `done 3` (no break, so else runs)
4. `end` (break happened, so `finished` is not printed)
5. `10`
6. `big 7`
7. `0 0`, `1 0`, `2 0` (the inner `break` only ends the inner loop, at `j == 1`)
8. `else ran` (the condition is False at the start, so the body never runs, but `else` still does)
9. `[4, 8]` (removing while iterating skips every second item)
10. `[2, 2, 2]` (late binding: every lambda sees the final `i`)

</details>

### Mini challenges

1. Print the multiplication table of any number.
2. Count how many even numbers are in a list.
3. Check whether a number is an **Armstrong number** (e.g. 153 = 1³ + 5³ + 3³).
4. Print the Fibonacci series up to n terms.
5. Keep asking for a number until the user enters one between 1 and 10 (use `while True` + `break`).
6. Write a simple calculator using `match-case` for `+ - * /`.
