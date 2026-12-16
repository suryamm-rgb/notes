# Python Strings and Text Processing

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What a String Is](#1-what-a-string-is)
2. [Creating Strings, Quotes and Multi-line](#2-creating-strings-quotes-and-multi-line)
3. [Indexing and Slicing](#3-indexing-and-slicing)
4. [Common String Methods](#4-common-string-methods)
5. [Searching, Splitting and Joining](#5-searching-splitting-and-joining)
6. [Raw Strings and Escape Sequences](#6-raw-strings-and-escape-sequences)
7. [f-strings and the Format Mini-Language](#7-f-strings-and-the-format-mini-language)
8. [Older Formatting: format() and %](#8-older-formatting-format-and-)
9. [Unicode, Encodings and bytes](#9-unicode-encodings-and-bytes)
10. [Regular Expressions with re: Basics](#10-regular-expressions-with-re-basics)
11. [Groups, Named Groups and Substitution](#11-groups-named-groups-and-substitution)
12. [Regex Flags, compile and Performance](#12-regex-flags-compile-and-performance)
13. [Greedy vs Lazy, Lookarounds and Regex Pitfalls](#13-greedy-vs-lazy-lookarounds-and-regex-pitfalls)
14. [textwrap and the string Module](#14-textwrap-and-the-string-module)
15. [Common Text Tasks](#15-common-text-tasks)
16. [Performance and Best Practices](#16-performance-and-best-practices)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. What a String Is

A `str` is an **immutable sequence of Unicode code points**. "Immutable" means every operation that seems to modify a string returns a new one.

```python
s = "hello"
print(type(s), len(s))      # <class 'str'> 5
t = s.upper()               # new string
print(s, t)                 # hello HELLO  (s unchanged)
```

Because strings are sequences, indexing, slicing, iteration, `len`, `in`, `+` and `*` work as they do for lists, but you cannot assign to an index. Python 3 strings are Unicode; `bytes` is the separate type for raw binary data (section 9).

---

## 2. Creating Strings, Quotes and Multi-line

```python
a = 'single quotes'
b = "double quotes"
c = "it's easy"            # other quote type needs no escape
d = 'say "hi"'
e = "it\'s"                # escape
f = """triple quoted
spans several lines"""
g = ("adjacent literals "
     "are joined at compile time")      # implicit concatenation
```

Triple-quoted strings keep newlines and indentation exactly as typed. Typical uses: docstrings, SQL, HTML, long messages.

```python
query = """
    SELECT id, name
    FROM users
    WHERE active = 1
"""
```

Use `textwrap.dedent` (section 14) to remove the common leading whitespace. For multi-line text with no newlines inside, use parentheses and implicit concatenation as in `g`.

Empty and single-character strings are both just `str`; there is no separate `char` type.

---

## 3. Indexing and Slicing

Indexes start at 0; negative indexes count from the end.

```
 H  e  l  l  o  ,     W  o  r  l  d
 0  1  2  3  4  5  6  7  8  9 10 11
-12                              -1
```

```python
s = "Hello, World"
print(s[0], s[-1])     # H d
print(s[0:5])          # Hello       start inclusive, stop exclusive
print(s[7:])           # World
print(s[:5])           # Hello
print(s[-5:])          # World
print(s[::2])          # Hlo ol      every second character
print(s[::-1])         # dlroW ,olleH  reversed
print(s[7:100])        # World       out-of-range slices are clipped, no error
```

General form `s[start:stop:step]`. An out-of-range **index** (`s[99]`) raises `IndexError`, but an out-of-range **slice** does not. `slice(1, 4)` objects can be stored and reused.

Slicing creates a new string (a copy), so slicing very large strings repeatedly is expensive.

---

## 4. Common String Methods

Real output below was produced with Python 3.9.6.

| Method | Example and result |
|---|---|
| `upper()`, `lower()`, `title()`, `capitalize()`, `swapcase()` | `"title case".title()` -> `Title Case` |
| `casefold()` | Aggressive lowercase for caseless comparison: `"Straße".casefold()` -> `strasse` |
| `strip()`, `lstrip()`, `rstrip()` | `"  x ".strip()` -> `x`; `strip("/")` removes given characters |
| `startswith()`, `endswith()` | Accept a tuple: `s.startswith(("He", "x"))` -> `True` |
| `removeprefix()`, `removesuffix()` (3.9+) | `"abc".removeprefix("a")` -> `bc` |
| `replace(old, new, count)` | `s.replace("l", "L", 1)` -> `HeLlo, World` |
| `zfill(n)` | `"abc".zfill(5)` -> `00abc` |
| `center(n, fill)`, `ljust`, `rjust` | `"Hello".center(11, "*")` -> `***Hello***` |
| `isdigit()`, `isalpha()`, `isalnum()`, `isspace()`, `isupper()`, `islower()`, `isidentifier()` | Boolean tests |
| `len(s)` | Number of code points |
| `translate()` + `str.maketrans()` | `"aabb".translate(str.maketrans("ab", "xy"))` -> `xxyy` |

```python
print("ß".upper())                 # SS  (real output): case mapping can change length
print("  padded  ".strip())
```

`str.isdigit()` is true for characters like `"²"` that `int()` cannot parse; for validating numbers, use `str.isdecimal()` or just try `int()`.

Comparison:

```python
print("abc" < "abd")              # True, lexicographic by code point
print(ord("é"), chr(233))         # 233 é
print("Python".lower() == "PYTHON".lower())
```

For user-facing sorting across languages, `str.lower` is not enough; use `locale` or the third-party `icu`/`babel` libraries.

---

## 5. Searching, Splitting and Joining

```python
s = "Hello, World"
s.find("o")        # 4    first index, -1 if missing
s.rfind("o")       # 8    last index
s.index("W")       # 7    like find, but raises ValueError when missing
s.count("l")       # 3
"lo" in s          # True
```

Real output: `4 8 7 3`.

### split and join

```python
print("a,b,,c".split(","))           # ['a', 'b', '', 'c']
print("  many   spaces ".split())     # ['many', 'spaces']   no argument: any whitespace, no empties
print("a-b-c".rsplit("-", 1))        # ['a-b', 'c']
print("x\ny\n".splitlines())          # ['x', 'y']
print("Hello, World".partition(", "))# ('Hello', ', ', 'World')

print(",".join(["a", "b"]))          # a,b
print(" ".join(str(n) for n in range(3)))   # 0 1 2
```

`join` is a method of the **separator** and requires strings: `",".join([1, 2])` raises `TypeError`; convert first with `map(str, ...)`.

Why `join` instead of `+=` in a loop: repeated concatenation may copy the growing string many times; `join` builds the result in one pass.

```python
parts = []
for i in range(5):
    parts.append(f"item{i}")
line = ", ".join(parts)     # item0, item1, item2, item3, item4
```

---

## 6. Raw Strings and Escape Sequences

| Escape | Meaning |
|---|---|
| `\n` `\t` `\r` | Newline, tab, carriage return |
| `\\` `\'` `\"` | Backslash and quotes |
| `\xhh` | Byte value in hex, `\x41` -> `A` |
| `\uXXXX` `\UXXXXXXXX` | Unicode code point |
| `\N{name}` | By Unicode name, `"\N{GREEK SMALL LETTER ALPHA}"` |

A **raw string** (`r"..."`) treats backslashes literally. Essential for regular expressions and Windows paths:

```python
print("a\tb")           # a    b   (tab)
print(r"C:\new\t")      # C:\new\t  (real output, nothing interpreted)
pattern = r"\d{3}-\d{4}"
```

A raw string cannot end in an odd number of backslashes (`r"abc\"` is a syntax error). For file paths prefer `pathlib.Path` (see `06-python-modules-packages-and-stdlib.md`).

---

## 7. f-strings and the Format Mini-Language

f-strings (3.6+) are the preferred formatting tool. Expressions inside `{}` are evaluated at run time.

```python
name = "Ada"
n = 3
print(f"{name} has {n} items")             # Ada has 3 items
print(f"{n * 2 + 1}")                      # 7
print(f"{name.upper()!r}")                 # 'ADA'
print(f"{n=}")                             # n=3   (3.8+ debugging form)
print(f"{{literal braces}}")               # {literal braces}
```

Conversions: `!s` (str), `!r` (repr), `!a` (ascii).

### Format spec: `{value:[[fill]align][sign][#][0][width][grouping][.precision][type]}`

Real output of these lines:

```python
name = "x"; w = 10
print(f"{name:>{w}}|")      #          x|   right-align, width from variable
print(f"{name:<{w}}|")      # x         |   left
print(f"{name:^{w}}|")      #     x     |   center
print(f"{name:*^9}")        # ****x****   custom fill
print(f"{42:05d}")          # 00042
print(f"{1234.5678:,.2f}")  # 1,234.57    thousands separator, 2 decimals
print(f"{255:b} {255:08b}") # 11111111 11111111
print(f"{255:x} {255:#x} {255:o}")   # ff 0xff 377
print(f"{0.5:.0%}")         # 50%
print(f"{1e6:e}")           # 1.000000e+06
print(f"{12:+d}")           # +12
print(f"{1_000_000:_}")     # 1_000_000
```

Types: `d` int, `f` fixed float, `e` scientific, `g` general, `%` percent, `s` string, `b o x X` binary/octal/hex, `c` character.

Dates use their own spec:

```python
from datetime import datetime
now = datetime(2024, 5, 17, 14, 30)
print(f"{now:%Y-%m-%d %H:%M}")      # 2024-05-17 14:30
```

Multi-line and nested:

```python
rows = [("apple", 1.5), ("kiwi", 12.25)]
for item, price in rows:
    print(f"{item:<10}{price:>8.2f}")
```

```text
apple          1.50
kiwi          12.25
```

Python 3.12 (PEP 701) lifted f-string restrictions: you can reuse the same quote type inside the expression and write multi-line expressions and comments. Before 3.12 this was a syntax error. Example (3.12+, unverified locally):

```python
songs = ["a", "b"]
print(f"{", ".join(songs)}")       # 3.12+: same quotes nested
```

Security note: never build SQL or shell commands with f-strings from user input. Use parameterized queries and `subprocess` argument lists. Also never pass user-controlled strings to `eval` or as a format template.

---

## 8. Older Formatting: format() and %

You will meet these in existing code.

```python
print("{0} {1} {0}".format("a", "b"))        # a b a
print("{n}".format(n=1))                      # 1
print("{:>8.2f}".format(3.14159))             #     3.14
print("%s is %d, %.1f" % ("a", 3, 2.55))      # a is 3, 2.5
print("%-5s|%5.1f" % ("ab", 3.14159))         # ab   |  3.1
```

Note `%.1f` of `2.55` gives `2.5` (real output): the float 2.55 is slightly below 2.55 in binary. This is not a formatting bug; use `Decimal` for exact rounding.

`str.format_map(mapping)` and `string.Template` (section 14) are useful when the template comes from configuration rather than code. Logging still uses `%`-style lazily: `logger.info("user %s", user_id)`.

---

## 9. Unicode, Encodings and bytes

- `str` = text (code points). `bytes` = raw bytes. They are different types and never mix implicitly.
- **Encoding** converts `str` to `bytes`; **decoding** converts `bytes` to `str`.
- **UTF-8** is the default for Python 3 source files and the web standard. Always state it explicitly when reading or writing files and network data.

```python
text = "héllo"
data = text.encode("utf-8")
print(data)                  # b'h\xc3\xa9llo'
print(len(text), len(data))  # 5 6        (é takes 2 bytes in UTF-8)
print(data.decode("utf-8"))  # héllo
print("é".encode("latin-1")) # b'\xe9'
print(list("é".encode()))    # [195, 169]
```

Errors and handlers:

```python
try:
    b"\xff".decode("utf-8")
except UnicodeDecodeError as e:
    print(e)    # 'utf-8' codec can't decode byte 0xff in position 0: invalid start byte

print(b"\xff".decode("utf-8", errors="replace"))   # the replacement character
print("é".encode("ascii", errors="ignore"))        # b''
```

Handlers: `strict` (default, raises), `ignore`, `replace`, `backslashreplace`, `xmlcharrefreplace`.

Typical causes of `UnicodeDecodeError`: decoding with the wrong codec (file saved as Windows-1252 or Latin-1), or decoding binary data. Mojibake like `Ã©` means UTF-8 bytes were decoded as Latin-1.

### Normalization and length

One visible character can be several code points. `len` counts code points, not what users see.

```python
import unicodedata
print(len("e\u0301"))                                      # 2  (e + combining accent)
print(unicodedata.normalize("NFC", "e\u0301") == "\u00e9") # True
print(len("😀"), len("😀".encode()))                       # 1 4
```

Normalize (NFC) before comparing or storing user text. Emoji with modifiers and flags are multiple code points; for grapheme counting use the third-party `regex` or `grapheme` packages.

### bytes and bytearray

```python
b = b"abc"                  # literal; only ASCII characters allowed
print(b[0], b[:2])          # 97 b'ab'   indexing bytes gives ints
ba = bytearray(b"abc"); ba[0] = 65; print(ba)   # bytearray(b'Abc')  mutable
print(bytes.fromhex("48 69"), b"Hi".hex())      # b'Hi' 4869
import base64; print(base64.b64encode(b"hi"))    # b'aGk='
```

Web relevance: HTTP bodies, files, sockets, hashes and cryptography use `bytes`; JSON text is `str` that you encode to UTF-8 when sending. `open(path)` in text mode decodes using a locale default unless `encoding=` is given (Python 3.15 is slated to make UTF-8 the default; until then pass it explicitly). `python -X utf8` (or `PYTHONUTF8=1`) enables UTF-8 mode.

---

## 10. Regular Expressions with re: Basics

A **regular expression** is a pattern language for matching text. Use the `re` module and **raw strings** for patterns.

Core syntax:

| Syntax | Meaning |
|---|---|
| `.` | Any character except newline |
| `\d` `\D` | Digit / non-digit |
| `\w` `\W` | Word character `[A-Za-z0-9_]` (Unicode aware for `str`) / non-word |
| `\s` `\S` | Whitespace / non-whitespace |
| `\b` | Word boundary |
| `^` `$` | Start / end of string (or line with `re.M`) |
| `[abc]` `[a-z]` `[^abc]` | Character class, range, negation |
| `*` `+` `?` | 0 or more, 1 or more, 0 or 1 |
| `{n}` `{n,m}` | Exactly n, between n and m |
| `\|` | Alternation |
| `( )` | Group |

Functions:

```python
import re

print(re.match(r"\d+", "123abc").group())      # 123      match only at the START
print(re.search(r"\d+", "abc 42 def").group()) # 42       first match anywhere
print(re.fullmatch(r"\d+", "12a"))             # None     whole string must match
print(re.findall(r"\w+@\w+\.com", "a@b.com c@d.com"))   # ['a@b.com', 'c@d.com']
print(re.split(r"[,;]\s*", "a, b;c"))          # ['a', 'b', 'c']
for m in re.finditer(r"a.", "a1 a2"):
    print(m.group(), m.span())                 # a1 (0, 2) / a2 (3, 5)
```

`match`, `search` and `fullmatch` return a **match object** or `None`, so check before using it:

```python
m = re.search(r"(\d+)-(\d+)", "tel 555-1234")
if m:
    print(m.group(0), m.group(1), m.groups())   # 555-1234 555 ('555', '1234')
```

Prefer simple string methods (`in`, `startswith`, `split`) when they are enough; use regex when the pattern is genuinely a pattern.

---

## 11. Groups, Named Groups and Substitution

```python
m = re.search(r"(?P<y>\d{4})-(?P<m>\d\d)", "on 2024-05-17")
print(m.group("y"), m.groupdict())    # 2024 {'y': '2024', 'm': '05'}   (real output)
```

- `(...)` capturing group, numbered from 1; `group(0)` is the whole match.
- `(?P<name>...)` named group; `(?P=name)` or `\1` back-reference inside a pattern.
- `(?:...)` non-capturing group (grouping without storing).
- With `findall`, one group returns that group's text; several groups return tuples:

```python
print(re.findall(r"(\w)(\d)", "a1 b2"))   # [('a', '1'), ('b', '2')]
```

### Substitution

```python
print(re.sub(r"\s+", " ", "a   b \n c"))              # a b c
print(re.sub(r"(\w+)@(\w+)", r"\2 at \1", "bob@site"))  # site at bob    (real output)
print(re.sub(r"\d+", lambda m: str(int(m.group()) * 2), "a1 b22"))   # a2 b44
print(re.sub(r"(?P<w>\w+)", r"<\g<w>>", "hi yo"))     # <hi> <yo>
print(re.subn(r"a", "b", "banana"))                   # ('bbnbnb', 3)
```

The replacement can be a template (with `\1`, `\g<name>`) or a **function** receiving the match object, which is the most flexible form. `count=` limits replacements.

---

## 12. Regex Flags, compile and Performance

Flags (combine with `|`):

| Flag | Short | Effect |
|---|---|---|
| `re.IGNORECASE` | `re.I` | Case-insensitive |
| `re.MULTILINE` | `re.M` | `^` and `$` match at each line |
| `re.DOTALL` | `re.S` | `.` also matches newline |
| `re.VERBOSE` | `re.X` | Allow whitespace and `#` comments in the pattern |
| `re.ASCII` | `re.A` | `\w`, `\d` match ASCII only |

`re.compile` builds a reusable pattern object. The module also caches recently used patterns, but compiling explicitly is clearer for patterns used repeatedly and lets you document them.

```python
EMAIL = re.compile(r"""
    (?P<user>[\w.]+)    # local part
    @
    (?P<dom>[\w.]+)     # domain
""", re.X | re.I)

m = EMAIL.search("mail Bob.S@Ex.com now")
print(m.span(), m.group("user"), m.start("dom"))   # (5, 17) Bob.S 11   (real output)
print(re.findall(r"^\w+", "a b\nc d", re.M))       # ['a', 'c']
print(re.escape("a.b*c"))                           # a\.b\*c  quote user text for a pattern
```

Always `re.escape` user-supplied text that you embed into a pattern.

---

## 13. Greedy vs Lazy, Lookarounds and Regex Pitfalls

Quantifiers are **greedy** by default: they match as much as possible. Add `?` for **lazy**.

```python
print(re.findall(r"<.+>", "<a><b>"))    # ['<a><b>']   greedy
print(re.findall(r"<.+?>", "<a><b>"))   # ['<a>', '<b>']  lazy (real output)
```

Lookarounds assert context without consuming it:

```python
print(re.search(r"(?<=\$)\d+", "cost $45").group())    # 45   lookbehind
print(re.findall(r"\d+(?=px)", "10px 20em 30px"))      # ['10', '30']  lookahead
print(re.findall(r"\b(?!the\b)\w+", "the cat"))        # ['cat']       negative lookahead
```

Pitfalls:

| Pitfall | Detail |
|---|---|
| Parsing HTML or JSON with regex | Use `html.parser`/BeautifulSoup and `json`. Regex cannot reliably handle nested structures |
| "Email validation" with one regex | A simple sanity pattern is fine; the real check is sending a confirmation email |
| Catastrophic backtracking (ReDoS) | Patterns like `(a+)+$` on long near-matches take exponential time. Avoid nested quantifiers on user input; limit input length |
| Forgetting raw strings | `"\d"` works with a warning in newer Pythons; `"\b"` is a backspace character in a normal string |
| `match` vs `search` | `match` anchors at the start only |
| Using `.` across lines | Needs `re.S` |
| Using the result unchecked | `re.search(...).group()` raises `AttributeError` on `None` |

Python 3.11 added possessive quantifiers (`a++`) and atomic groups `(?>...)` to the `re` module, which help avoid backtracking blow-ups (unverified locally). The third-party `regex` package offers more features.

---

## 14. textwrap and the string Module

### textwrap

```python
import textwrap

text = "the quick brown fox jumps over the lazy dog"
print(textwrap.fill(text, 20))
```

```text
the quick brown fox
jumps over the lazy
dog
```

(real output)

```python
print(textwrap.dedent("   a\n   b"))                          # removes common indentation
print(textwrap.indent("a\nb", "> "))                           # > a / > b
print(textwrap.shorten("hello world foo bar", width=14, placeholder="..."))   # hello world...
print(textwrap.wrap(text, 15))                                 # list of lines
```

### string module

```python
import string
print(string.ascii_lowercase)    # abcdefghijklmnopqrstuvwxyz
print(string.digits)             # 0123456789
print(string.punctuation)        # !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~
# also: ascii_uppercase, ascii_letters, hexdigits, octdigits, whitespace, printable

from string import Template
print(Template("Hi $name").substitute(name="Bo"))   # Hi Bo
```

`Template` is safer than `format` for templates supplied by non-developers because it only allows plain substitution (no attribute access). `string.capwords("hello world")` -> `Hello World`.

For secure random tokens combine with `secrets`:

```python
import secrets, string
alphabet = string.ascii_letters + string.digits
token = "".join(secrets.choice(alphabet) for _ in range(16))
```

---

## 15. Common Text Tasks

### Word frequency

```python
from collections import Counter
import re

text = "The cat and the dog. The end!"
words = re.findall(r"[a-z']+", text.lower())
print(Counter(words).most_common(2))     # [('the', 3), ('cat', 1)]
```

### Slugify

```python
import re, unicodedata

def slugify(value: str) -> str:
    value = unicodedata.normalize("NFKD", value).encode("ascii", "ignore").decode()
    value = re.sub(r"[^\w\s-]", "", value.lower())
    return re.sub(r"[-\s]+", "-", value).strip("-")

print(slugify("Héllo, Wörld! Python 3"))   # hello-world-python-3
```

### Validate and extract

```python
PHONE = re.compile(r"^\+?\d{1,3}[\s-]?\d{3}[\s-]?\d{4}$")
print(bool(PHONE.match("+1 555-1234")))

log = '127.0.0.1 - - [17/May/2024:14:30:00] "GET /index.html HTTP/1.1" 200 512'
m = re.search(r'"(?P<method>\w+) (?P<path>\S+) [^"]+" (?P<status>\d{3})', log)
print(m.groupdict())    # {'method': 'GET', 'path': '/index.html', 'status': '200'}
```

### Palindrome, reverse words, case conversion

```python
def is_palindrome(s: str) -> bool:
    cleaned = [c.lower() for c in s if c.isalnum()]
    return cleaned == cleaned[::-1]

print(is_palindrome("A man, a plan, a canal: Panama"))   # True
print(" ".join("one two three".split()[::-1]))            # three two one

def snake_to_camel(s):
    first, *rest = s.split("_")
    return first + "".join(w.title() for w in rest)

print(snake_to_camel("user_first_name"))                  # userFirstName
```

### Reading text files line by line

```python
with open("access.log", encoding="utf-8") as f:
    for line in f:                       # lazy: one line at a time
        if "ERROR" in line:
            print(line.rstrip())
```

### Templates and escaping for the web

Escape text before putting it into HTML to prevent XSS:

```python
import html
print(html.escape('<script>alert("x")</script>'))
# &lt;script&gt;alert(&quot;x&quot;)&lt;/script&gt;
```

Template engines such as Jinja2 do this automatically (autoescape). For URLs use `urllib.parse.quote`/`urlencode`.

---

## 16. Performance and Best Practices

- Build strings with `"".join(list_of_parts)` or an f-string, not repeated `+=` in a loop.
- Use `in` for substring tests; use `str.startswith`/`endswith` rather than slicing comparisons.
- Compile regexes used in hot paths once at module level.
- Use `io.StringIO` as an in-memory text file when many pieces are appended.
- Iterate files lazily rather than `read()` of huge files.
- Choose `casefold()` for case-insensitive comparison of user text.
- Always specify `encoding="utf-8"` on file operations.
- Do not use string concatenation to build SQL: use placeholders (see the database notes).
- Compare secrets with `hmac.compare_digest`, not `==`, to avoid timing attacks.
- Prefer `pathlib` over manual path strings; prefer `json`, `csv`, `urllib.parse` over hand-rolled parsing.

```python
import io
buf = io.StringIO()
for i in range(3):
    buf.write(f"line {i}\n")
print(buf.getvalue())
```

---

## Quick Cheat Sheet

```python
s.lower() s.upper() s.strip() s.split(",") ",".join(parts)
s.replace(a, b) s.find(x) s.startswith(x) s.endswith(x) s.count(x)
s[::-1]  s[a:b:c]  s.removeprefix(p)  s.zfill(5)  s.casefold()
f"{x:>10.2f}"  f"{n:,}"  f"{n:08b}"  f"{x=}"  f"{d:%Y-%m-%d}"
text.encode("utf-8")  data.decode("utf-8")
re.search(r"...", s)  re.findall  re.sub(pat, repl_or_fn, s)  re.compile(pat, flags)
m.group(1)  m.group("name")  m.groupdict()  m.span()
```

| Topic | Remember |
|---|---|
| Immutability | Methods return new strings |
| `str` vs `bytes` | Encode to bytes, decode to str, always give an encoding |
| Regex | Raw strings, `match` anchors at start, lazy with `?`, check for `None` |
| Escape | `re.escape`, `html.escape`, parameterized SQL |
| Join | `"".join(...)` beats `+=` |
| Unicode | `len` counts code points; normalize with NFC |

---

## Practice Questions

**1. Why does `s.upper()` not change `s`?**

<details><summary>Answer</summary>

Strings are immutable. `upper()` returns a new string; you must rebind (`s = s.upper()`) to keep it.

</details>

**2. What do `"Hello, World"[::-1]` and `"Hello, World"[7:100]` return?**

<details><summary>Answer</summary>

`'dlroW ,olleH'` (reversed) and `'World'` (out-of-range slice bounds are clipped; only out-of-range single indexes raise `IndexError`).

</details>

**3. Format `1234.5678` as `1,234.57` and `0.256` as `25.6%` with f-strings.**

<details><summary>Answer</summary>

`f"{1234.5678:,.2f}"` gives `1,234.57`, and `f"{0.256:.1%}"` gives `25.6%`.

</details>

**4. Explain the difference between `str` and `bytes`, and the length of `"héllo".encode("utf-8")`.**

<details><summary>Answer</summary>

`str` is Unicode text; `bytes` is raw binary data. `encode` turns text into bytes and `decode` reverses it. `"héllo"` has 5 characters but its UTF-8 encoding is 6 bytes (`b'h\xc3\xa9llo'`), because `é` uses two bytes.

</details>

**5. What is the difference between `re.match`, `re.search` and `re.fullmatch`?**

<details><summary>Answer</summary>

`match` tries only at the beginning of the string, `search` finds the first match anywhere, and `fullmatch` requires the whole string to match the pattern. All return a match object or `None`.

</details>

**6. What does `re.findall(r"<.+>", "<a><b>")` return and how do you get `['<a>', '<b>']`?**

<details><summary>Answer</summary>

`['<a><b>']`, because `.+` is greedy. Make it lazy: `re.findall(r"<.+?>", "<a><b>")`, or use a negated class `r"<[^>]+>"`.

</details>

**7. Why use raw strings for regex patterns?**

<details><summary>Answer</summary>

Regex uses backslashes (`\d`, `\b`, `\.`) that normal string literals also interpret as escapes. `"\b"` becomes a backspace character, for example. A raw string `r"\b"` passes the backslash through unchanged to the regex engine.

</details>

**8. Write one line that replaces every number in `"a1 b22"` with its double.**

<details><summary>Answer</summary>

`re.sub(r"\d+", lambda m: str(int(m.group()) * 2), "a1 b22")` returns `'a2 b44'`. The replacement function receives each match object.

</details>

**9. Why is `"".join(parts)` better than `+=` in a loop, and why does `",".join([1, 2])` fail?**

<details><summary>Answer</summary>

`join` computes the final size and builds the result once, avoiding repeated copying of growing strings. It fails because `join` accepts only strings; convert with `",".join(map(str, [1, 2]))` or a generator expression.

</details>

**10. What is catastrophic backtracking and how do you reduce the risk?**

<details><summary>Answer</summary>

Some patterns with nested or overlapping quantifiers (for example `(a+)+$`) make the engine try exponentially many ways to match a non-matching input, freezing a thread (a ReDoS vulnerability when applied to user input). Avoid nested quantifiers, make alternatives unambiguous, anchor patterns, limit input length, use atomic groups/possessive quantifiers (3.11+) or a linear-time engine such as `re2` bindings.

</details>
