# Python Introduction, Execution Model & Ecosystem
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Introduction to Python](#1-introduction-to-python)
2. [Programming Languages](#2-programming-languages)
3. [Compiler vs Interpreter](#3-compiler-vs-interpreter)
4. [Python is a Hybrid Language (Execution Model)](#4-python-is-a-hybrid-language-execution-model)
5. [Platform Independence & Python Implementations](#5-platform-independence--python-implementations)
6. [Programming Paradigms](#6-programming-paradigms)
7. [Python Libraries / Modules](#7-python-libraries--modules)
8. [Virtual Environments & pip](#8-virtual-environments--pip)
9. [Writing Pythonic Code: PEP 8 & the Zen of Python](#9-writing-pythonic-code-pep-8--the-zen-of-python)
10. [The GIL & Memory Management](#10-the-gil--memory-management)
11. [Quick Cheat Sheet](#11-quick-cheat-sheet)
12. [Practice Questions](#12-practice-questions)

---

## 1. Introduction to Python

- Python is a **programming language**, like C++, Java and JavaScript.
- It is **simple and easy to learn**, with clean, readable syntax.
- It is a **scripting language** with **dynamic data types** (no need to declare the type of a variable; the type is decided at runtime).
- It is a **hybrid language**: both compiled and interpreted.
- It is **platform independent** and **portable**: the same code runs on Windows, macOS and Linux.
- It is a **general-purpose language**, not limited to one special purpose.
- It is **data-centric**, which makes it very popular in data-related fields.
- It is an **open-source**, **high-level** language with a very large standard library and community.

### Where is Python used?

- Desktop applications
- Web applications
- Games
- Data Science
- Machine Learning and AI
- Automation and scripting

### Example

```python
name = "Python"      # str
version = 3          # int (dynamic typing: no type declaration needed)
print(name, version) # Python 3
```

### Running Python and checking the version

```bash
python3 --version        # e.g. Python 3.12.4
python3 first.py         # run a script file
python3                  # start the interactive REPL
python3 -c "print(2+2)"  # run a one-liner  -> 4
```

```python
import sys
print(sys.version_info >= (3, 8))   # True on any modern installation
print(sys.executable)               # path of the interpreter currently running
```

> Python is **dynamically typed** but also **strongly typed**: `"5" + 5` raises a `TypeError` instead of silently converting.

```python
try:
    print("5" + 5)
except TypeError as e:
    print(e)    # can only concatenate str (not "int") to str
```

### Python is a specification, not just a program

- "Python" is a language **specification**; **CPython** (written in C) is the reference implementation that you download from python.org.
- Language changes are proposed through **PEPs** (Python Enhancement Proposals).
- Python 2 reached end of life on 1 January 2020; always use **Python 3**.

---

## 2. Programming Languages

Programming languages are divided into two main levels:

### Low-Level Languages
- **Machine language**: binary (0s and 1s), directly understood by the CPU.
- **Assembly language**: uses mnemonics (e.g., `MOV`, `ADD`); needs an assembler to convert it to machine code.

### High-Level Languages
Human-readable languages that need translation into machine code.

| Type | Translator | Examples |
|------|-----------|----------|
| Compiled | Compiler | C, C++ |
| Interpreted | Interpreter | JavaScript, PHP |
| Hybrid | Compiler + Interpreter | Java, Python |

### Typing and level are different ideas

| Idea | Question it answers | Python |
|------|--------------------|--------|
| Level (low / high) | How close to the hardware? | High-level |
| Translation (compiled / interpreted) | How is it turned into something runnable? | Compiled to bytecode, then interpreted |
| Typing (static / dynamic) | When are types checked? | Dynamic (at runtime) |

---

## 3. Compiler vs Interpreter

**Analogy:** You have a recipe written in English, but the cook only understands Chinese.

- **Compiler**: translates the *whole* recipe into Chinese **once**, then the cook prepares the dish using the translated copy.
- **Interpreter**: translates the recipe **line by line**, and the cook prepares the dish *while* the translation happens.
- If there is an error in the recipe:
  - **Compiler**: nothing is prepared (no translation is produced).
  - **Interpreter**: preparation continues *partially* until the line with the error.

### Comparison Table

| Compiler | Interpreter |
|----------|-------------|
| One-time translation | Translation happens every time (n times) |
| Produces a file in machine code | File remains in source code |
| Execution happens **after** translation | Execution happens **while** translating |
| Independent execution (no extra software needed) | Execution needs a runtime environment |
| If there is an error, compilation fails and nothing runs | Partial execution until the error is reached |
| Faster execution | Slower execution |
| Examples: C, C++ | Examples: JavaScript, PHP |

### Syntax errors vs runtime errors in Python

Python compiles the **whole file** to bytecode first, so a **syntax error** stops the program before any line runs. A **runtime error** only appears when execution reaches that line.

```python
# File: demo.py
print("Hello")      # never printed if the file has a SyntaxError below
# print("oops"     # <- an unclosed bracket here would stop everything at compile time
```

```python
print("Start")      # Start
print(10 / 0)       # ZeroDivisionError: division by zero (raised at runtime)
print("End")        # never reached
```

> So the statement "interpreter runs partially until the error" is true for **runtime** errors, not for syntax errors.

---

## 4. Python is a Hybrid Language (Execution Model)

- Python uses **both a compiler and an interpreter**.
- The compiler converts source code into **bytecode**.
- The interpreter (PVM) then executes the bytecode.

### Execution Flow

```
first.py  -->  Compiler  -->  first.pyc (bytecode / intermediate language)  -->  Interpreter (PVM)  -->  Output
```

- `first.py`: source code
- `first.pyc`: Python bytecode (intermediate language), stored in the `__pycache__` folder
- **PVM (Python Virtual Machine)**: the interpreter loop that executes the bytecode instructions (ultimately running machine code of the interpreter itself on the CPU)

### Where `.pyc` files live

- When you **import** a module, CPython caches its bytecode in `__pycache__/` as `name.cpython-312.pyc` (the name includes the Python version).
- The cache is reused if the source file has not changed, which makes imports faster.
- The **main script** you run directly (`python first.py`) is compiled in memory and is **not** cached; only imported modules are cached.
- You can compile manually:

```bash
python3 -m py_compile first.py      # creates __pycache__/first.cpython-3XX.pyc
python3 -B first.py                 # run without writing .pyc files
```

### Inspecting bytecode with `dis`

CPython is a **stack-based virtual machine**. The `dis` module shows the instructions.

```python
import dis

def add(a, b):
    return a + b

dis.dis(add)
# Output differs between Python versions. On 3.12 it looks like:
#   RESUME        0
#   LOAD_FAST     0 (a)
#   LOAD_FAST     1 (b)
#   BINARY_OP     0 (+)
#   RETURN_VALUE
```

```python
code = compile("x = 1 + 2", "<string>", "exec")   # compile source to a code object
print(code.co_consts)    # (3, None)  <- constant folding: 1 + 2 was computed at compile time
exec(code)
print(x)                 # 3
```

Key points:
- Bytecode is **CPython-specific and version-specific**; it is not a stable format.
- Compile time work includes parsing, building an AST, optimisation such as constant folding, then bytecode generation.
- Python 3.11+ has a **specialising adaptive interpreter** that speeds up hot bytecode; 3.13 adds an experimental JIT.

---

## 5. Platform Independence & Python Implementations

- `first.py` is compiled into `first.pyc` (bytecode).
- The bytecode is not tied to any specific OS or hardware.
- The same bytecode can run on **Windows, macOS and Linux**, as long as a **PVM** is installed on that system.
- Only the PVM is platform specific; the bytecode is universal.

> Write once, run anywhere.

In practice the easiest way to be portable is to share the **`.py` source**: bytecode is tied to the Python **version** (and implementation) that produced it.

### Platform-specific code still exists

```python
import sys
import os
import platform

print(sys.platform)          # e.g. 'darwin', 'linux', 'win32'
print(platform.system())     # e.g. 'Darwin', 'Linux', 'Windows'
print(os.sep)                # '/' on macOS/Linux, '\\' on Windows
```

Use `pathlib` or `os.path.join` rather than hard-coding path separators so code stays portable.

### Implementations of Python

| Implementation | Written in | Notes |
|----------------|-----------|-------|
| **CPython** | C | Reference implementation, the one you normally use |
| **PyPy** | RPython | Has a JIT compiler; often much faster for long-running pure-Python code |
| **Jython** | Java | Runs on the JVM (Python 2 era, limited support) |
| **IronPython** | C# | Runs on .NET |
| **MicroPython** | C | For microcontrollers |

---

## 6. Programming Paradigms

A **programming paradigm** is a style or approach to writing programs.

1. Procedural programming
2. Object-oriented programming
3. Modular programming
4. Functional programming

### 6.1 Monolithic Program
- A program with tens or hundreds of instructions written as a **single piece or single body**.
- Hard to read, debug, maintain and reuse.

### 6.2 Procedural Programming
- A set of instructions that performs a **smaller task or a complete task** is written as a **function** (procedure).
- A bigger application is broken down into many functions.
- Functions are stored inside **modules** and grouped together, which leads to modular programming.
- Example languages: C, Python.

### 6.3 Modular Programming
- The program is developed in the form of **pieces (modules)**.
- To **update or upgrade** a feature, only that particular module needs to change.
- To **replace** a feature, just replace the module.
- Advantages: reusability, easy maintenance, easy testing, teamwork.

### OOP and Functional programming

### 6.4 Object-Oriented Programming (OOP)
- Focuses on **data and the operations (functions) together**.
- We define a **class**, then create **objects** of that class and use them.
- A class is a **blueprint** containing the data (attributes) and functions (methods).
- Main concepts: **Class, Object, Encapsulation, Inheritance, Polymorphism, Abstraction**.

```python
class Car:
    def __init__(self, brand):
        self.brand = brand      # data

    def start(self):            # operation
        print(self.brand, "started")

c1 = Car("Toyota")              # object
c1.start()                      # Toyota started
```

### 6.5 Functional Programming
- Based on **mathematical functions**.
- Functions take input and return output, avoiding changing shared data (no side effects).
- Python supports it through `lambda`, `map()`, `filter()` and `reduce()`.

```python
square = lambda x: x * x
print(square(5))    # 25
```

### Multi-paradigm in practice

> **Note:** Python is a **multi-paradigm** language and supports all of the above.

```python
from functools import reduce

nums = [1, 2, 3, 4, 5]
print(list(map(lambda n: n * n, nums)))            # [1, 4, 9, 16, 25]
print(list(filter(lambda n: n % 2 == 0, nums)))    # [2, 4]
print(reduce(lambda a, b: a + b, nums))            # 15

# The same ideas in the more "Pythonic" comprehension style
print([n * n for n in nums])                       # [1, 4, 9, 16, 25]
print([n for n in nums if n % 2 == 0])             # [2, 4]
print(sum(nums))                                   # 15
```

- Functions are **first-class objects**: they can be stored in variables, passed as arguments and returned.
- `reduce` lives in `functools` (it is not a built-in in Python 3).
- Python also supports **dataclasses**, **generators**, **decorators** and **async/await** for other styles.

---

## 7. Python Libraries / Modules

A **library** (or module) is a collection of pre-written code that we can reuse.

| Area | Libraries |
|------|-----------|
| Desktop applications | Tkinter, PySide |
| Web applications | Flask, Django |
| Games | Pygame, Panda3D |
| Database programming | PyMySQL, SQLite (`sqlite3`) |
| Data Science | NumPy, Pandas |
| Machine Learning | TensorFlow, Scikit-learn |

```python
import math
print(math.sqrt(16))   # 4.0
```

### Ways to import

```python
import math                       # use as math.pi
from math import pi, sqrt         # use directly: pi, sqrt(...)
import math as m                  # alias
from math import floor as fl      # alias for one name

print(m.pi)         # 3.141592653589793
print(sqrt(9))      # 3.0
print(fl(2.7))      # 2
```

- **Standard library** ("batteries included"): `os`, `sys`, `math`, `random`, `datetime`, `json`, `re`, `collections`, `itertools`, `pathlib` and more; no installation needed.
- **Third-party libraries** are installed with `pip` from PyPI (the Python Package Index).
- Avoid `from module import *` because it pollutes the namespace.

### How Python finds modules

```python
import sys
print(sys.path)               # list of folders searched, in order
print('math' in sys.modules)  # True once math has been imported (cache of loaded modules)
```

Search order: the script's folder, `PYTHONPATH`, the standard library, then `site-packages`. A file of your own named like a library (e.g. `random.py`) **shadows** the real one and causes confusing errors.

```python
# Run-as-script guard: code below runs only when the file is executed directly
def main():
    print("running as a script")

if __name__ == "__main__":
    main()            # running as a script
```

---

## 8. Virtual Environments & pip

A **virtual environment** is an isolated folder with its own Python interpreter and installed packages, so different projects can use different versions of the same library.

```bash
python3 -m venv .venv                 # create the environment in the .venv folder
source .venv/bin/activate             # activate (macOS/Linux)
.venv\Scripts\activate                # activate (Windows)

pip install requests                  # install a package
pip install requests==2.31.0          # install an exact version
pip list                              # show installed packages
pip freeze > requirements.txt         # save exact versions
pip install -r requirements.txt       # recreate the environment elsewhere
pip uninstall requests                # remove a package
deactivate                            # leave the environment
```

- Add `.venv/` to `.gitignore`; commit `requirements.txt` instead.
- Use `python3 -m pip ...` to be sure `pip` belongs to the interpreter you expect.

- Dependencies and project metadata can be declared in `pyproject.toml` (the modern standard, PEP 517/518/621).
- Tools such as `pipx` (install command-line apps in isolation), `poetry`, `uv` and `conda` build on the same ideas.
- Inside a venv, `sys.prefix` differs from `sys.base_prefix`:

```python
import sys
print(sys.prefix != sys.base_prefix)   # True inside a virtual environment, False outside
```

---

## 9. Writing Pythonic Code: PEP 8 & the Zen of Python

### PEP 8 style essentials

- Use **4 spaces** per indentation level (never mix tabs and spaces).
- Lines up to about **79 characters**.
- `snake_case` for variables and functions, `PascalCase` for classes, `UPPER_CASE` for constants.
- Two blank lines around top-level functions and classes.
- Imports at the top of the file, one per line, grouped: standard library, third party, local.
- Spaces around operators: `x = a + b`, but no spaces inside brackets: `f(x)`.

Python uses **indentation** to define blocks (there are no braces):

```python
age = 20
if age >= 18:
    print("adult")     # adult
else:
    print("minor")
```

Comments and docstrings:

```python
# This is a single-line comment

def area(r):
    """Return the area of a circle of radius r."""   # docstring
    return 3.14159 * r * r

print(area.__doc__)    # Return the area of a circle of radius r.
```

### The Zen of Python (PEP 20)

```python
import this
# The Zen of Python, by Tim Peters
#
# Beautiful is better than ugly.
# Explicit is better than implicit.
# Simple is better than complex.
# Readability counts.
# ... (19 aphorisms in total)
```

- Tools that enforce style and quality: `black` / `ruff format` (formatting), `flake8` / `ruff` (linting), `mypy` (type checking).
- "Pythonic" means using idioms such as comprehensions, `enumerate`, unpacking and context managers (`with`).

---

## 10. The GIL & Memory Management

### Memory is managed for you

- Python allocates and frees memory automatically; you do not call `malloc`/`free`.
- CPython uses **reference counting**: each object tracks how many names refer to it, and is freed when the count reaches zero. A **cyclic garbage collector** handles reference cycles.

```python
import sys
a = [1, 2, 3]
print(sys.getrefcount(a))   # 2  (the name 'a' + the temporary argument to getrefcount)
b = a
print(sys.getrefcount(a))   # 3
```

### The Global Interpreter Lock (GIL)

- The **GIL** is a mutex in CPython that lets only **one thread execute Python bytecode at a time**.
- It keeps reference counting simple and safe, but means **CPU-bound** code gains nothing from multiple threads.
- **I/O-bound** work (network, files) still benefits from threads or `asyncio`, because the GIL is released while waiting.
- For CPU-bound work use **multiprocessing** (separate processes, each with its own GIL) or native extensions such as NumPy.
- Python 3.13 introduced an experimental **free-threaded** build without the GIL (PEP 703).

| Workload | Best tool |
|----------|-----------|
| I/O-bound (web requests, files) | `threading`, `asyncio` |
| CPU-bound (number crunching) | `multiprocessing`, NumPy, native code |

---

## 11. Quick Cheat Sheet

| Topic | Key point |
|-------|-----------|
| Nature | High-level, general-purpose, dynamically and strongly typed, multi-paradigm |
| Execution | Source `.py` -> bytecode (`.pyc` in `__pycache__`) -> run by the PVM |
| Hybrid | Compiled to bytecode **and** interpreted by the PVM |
| Portability | Bytecode is OS independent; the PVM is platform specific |
| Reference implementation | CPython (written in C) |
| Paradigms | Procedural, modular, object-oriented, functional |
| Libraries | Standard library + PyPI packages via `pip` |
| Isolation | `python3 -m venv .venv` then activate |
| Style | PEP 8 (4 spaces, `snake_case`), Zen of Python (`import this`) |
| Concurrency | GIL: threads for I/O-bound, multiprocessing for CPU-bound |
| Memory | Reference counting + cyclic garbage collector |
| Inspect bytecode | `import dis; dis.dis(func)` |

---

## 12. Practice Questions

1. Is Python compiled or interpreted? Explain.
2. What is bytecode and where is it stored?
3. What does the PVM do?
4. Why is Python called platform independent, and what part is platform specific?
5. Give two differences between a compiler and an interpreter.
6. What is the difference between a syntax error and a runtime error in Python, and which one stops the whole program before any line runs?
7. What is the difference between a module and a virtual environment?
8. Write the commands to create, activate and later recreate a virtual environment's packages on another machine.
9. What is the GIL and when does it limit performance?
10. Which paradigms does Python support? Give a one-line Python example of the functional style.

<details>
<summary>Answers</summary>

1. Both. Source is compiled to bytecode, and the PVM interprets the bytecode, so it is a hybrid language.
2. Bytecode is the intermediate instruction set produced by the compiler. For imported modules it is cached in the `__pycache__` folder as `.pyc` files.
3. The Python Virtual Machine reads and executes bytecode instructions one by one.
4. Bytecode does not depend on the OS or hardware; only the PVM (interpreter) is built for each platform.
5. A compiler translates everything once and produces a machine-code file, while an interpreter translates and runs while executing; compiled programs are generally faster, interpreted programs can run partially until an error.
6. A syntax error is found during compilation and nothing runs; a runtime error (such as `ZeroDivisionError`) happens only when that line executes, after earlier lines have already run.
7. A module is a reusable file of code that you import; a virtual environment is an isolated Python installation with its own packages.
8. `python3 -m venv .venv`, `source .venv/bin/activate`, `pip freeze > requirements.txt`; on the other machine create and activate a new venv and run `pip install -r requirements.txt`.
9. The Global Interpreter Lock lets only one thread run Python bytecode at a time, so it limits CPU-bound multi-threaded programs; use multiprocessing for those.
10. Procedural, modular, object-oriented and functional (multi-paradigm). Example: `list(map(lambda x: x * x, [1, 2, 3]))` gives `[1, 4, 9]`.

</details>
