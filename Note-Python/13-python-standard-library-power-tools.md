# Python Standard Library Power Tools

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Batteries Included: How to Use the Standard Library](#1-batteries-included-how-to-use-the-standard-library)
2. [datetime, zoneinfo and Time Zones](#2-datetime-zoneinfo-and-time-zones)
3. [timedelta, Parsing and Formatting Dates](#3-timedelta-parsing-and-formatting-dates)
4. [collections in Depth](#4-collections-in-depth)
5. [functools: partial, reduce, singledispatch, total_ordering](#5-functools-partial-reduce-singledispatch-total_ordering)
6. [itertools Recap and operator](#6-itertools-recap-and-operator)
7. [heapq and bisect](#7-heapq-and-bisect)
8. [random vs secrets](#8-random-vs-secrets)
9. [hashlib and hmac](#9-hashlib-and-hmac)
10. [uuid and base64](#10-uuid-and-base64)
11. [struct: Working with Binary Data](#11-struct-working-with-binary-data)
12. [decimal for Money, plus statistics and math](#12-decimal-for-money-plus-statistics-and-math)
13. [textwrap, shlex and pprint](#13-textwrap-shlex-and-pprint)
14. [subprocess Safely](#14-subprocess-safely)
15. [Command-Line Interfaces: argparse, click and typer](#15-command-line-interfaces-argparse-click-and-typer)
16. [sched, signal and atexit](#16-sched-signal-and-atexit)
17. [tempfile, glob, fnmatch and platform](#17-tempfile-glob-fnmatch-and-platform)
18. [contextvars](#18-contextvars)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Batteries Included: How to Use the Standard Library

Python's standard library ships with the interpreter: no `pip install` needed. Learning its key modules saves dependencies and gives you code that is stable, documented and available everywhere. This file collects the modules a backend developer reaches for constantly.

How to explore:

```python
import json
help(json.dumps)          # built-in documentation
dir(json)                 # names in a module
```

Online docs: `docs.python.org/3/library/`. Third-party packages are added with `pip` (file on environments and packaging); prefer the standard library when it does the job, and a well-maintained package when the standard version is clumsy (for example `httpx` instead of `urllib.request`).

Note on verification: examples here were run on Python 3.9.6 where possible; features from newer versions are labeled and unverified locally.

---

## 2. datetime, zoneinfo and Time Zones

### The core types

| Type | Meaning | Example |
|---|---|---|
| `date` | calendar date | `date(2025, 1, 31)` |
| `time` | time of day | `time(14, 30)` |
| `datetime` | date and time | `datetime(2025, 1, 31, 14, 30)` |
| `timedelta` | duration | `timedelta(days=1, hours=2)` |
| `timezone` | fixed UTC offset | `timezone.utc`, `timezone(timedelta(hours=5, minutes=30))` |
| `ZoneInfo` | IANA time zone with DST rules (3.9+) | `ZoneInfo("America/New_York")` |

### Naive vs aware

A **naive** datetime has no time zone (`tzinfo is None`): it is just numbers on a clock and you do not know which instant it is. An **aware** datetime carries a `tzinfo`. You cannot compare or subtract naive and aware datetimes (`TypeError: can't compare offset-naive and offset-aware datetimes`).

```python
from datetime import datetime, timezone

naive = datetime.now()                  # local time, naive: avoid in servers
aware = datetime.now(timezone.utc)      # current instant in UTC, aware: preferred
```

Avoid `datetime.utcnow()` and `datetime.utcfromtimestamp()`: they return **naive** datetimes and are deprecated since Python 3.12. Use `datetime.now(timezone.utc)` and `datetime.fromtimestamp(ts, timezone.utc)`.

### The golden rule: store UTC, convert at the edges

1. Accept input, attach or convert to a time zone immediately.
2. Store and compute in **UTC** (database column `TIMESTAMP WITH TIME ZONE` in PostgreSQL, ISO strings with `Z` or `+00:00`, or Unix timestamps).
3. Convert to the user's zone only for display.

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

u = datetime(2025, 3, 9, 12, 0, tzinfo=timezone.utc)
ny = u.astimezone(ZoneInfo("America/New_York"))
print(ny.isoformat(), ny.utcoffset())
# 2025-03-09T08:00:00-04:00 -1 day, 20:00:00        (verified; offset is -4 h, shown as a timedelta)
```

That instant falls just after US daylight saving began (March 9, 2025), so the offset is -04:00 rather than -05:00. This is why you must use named zones, not hard-coded offsets, for user-facing local times.

### Creating an aware datetime in a named zone

```python
meeting = datetime(2025, 6, 1, 9, 0, tzinfo=ZoneInfo("Europe/Berlin"))
meeting.astimezone(timezone.utc)        # 2025-06-01 07:00 UTC
```

With `zoneinfo` you attach `tzinfo=` directly (unlike the third-party `pytz`, which required `localize()`; do not use `pytz` in new code). On Windows and minimal containers install `tzdata` (`pip install tzdata`) because the system may lack the IANA database.

### DST pitfalls

- **Non-existent times**: 02:30 on the spring-forward day does not exist.
- **Ambiguous times**: 01:30 on the fall-back day happens twice. `fold=0` is the first occurrence, `fold=1` the second (PEP 495); verified `datetime(2025, 11, 2, 1, 30, tzinfo=ZoneInfo("America/New_York")).fold` is `0`.
- Adding `timedelta(days=1)` to an aware datetime keeps the **wall clock time** in the same zone, not 24 real hours. For exact elapsed time do arithmetic in UTC, then convert back.

```python
u + timedelta(days=1, hours=2)           # 2025-03-10T14:00:00+00:00 in UTC (no DST surprises)
```

### Timestamps

```python
now = datetime.now(timezone.utc)
ts = now.timestamp()                              # seconds since 1970-01-01 UTC (float)
datetime.fromtimestamp(ts, timezone.utc)
datetime(2025, 3, 9, 12, 0, tzinfo=timezone.utc).timestamp()   # 1741521600.0 (verified)
```

For measuring durations in code use `time.perf_counter()` (high resolution, monotonic) or `time.monotonic()`, never `datetime.now()` (it can jump when the clock is adjusted).

### Django, SQLAlchemy and APIs

Django: `USE_TZ = True` and use `django.utils.timezone.now()`. SQLAlchemy: `DateTime(timezone=True)`. JSON APIs: send ISO 8601 with offset (`2025-03-09T12:00:00Z`). Pydantic parses ISO strings into `datetime` and can validate awareness (`AwareDatetime`).

---

## 3. timedelta, Parsing and Formatting Dates

### timedelta

```python
from datetime import timedelta, date

d = timedelta(days=1, hours=2, minutes=30)
d.total_seconds()                      # 95400.0
timedelta(hours=26).total_seconds()    # 93600.0  (verified)
date(2025, 1, 31) - date(2024, 12, 25) # timedelta(days=37) printed as "37 days, 0:00:00" (verified)
datetime.now(timezone.utc) + timedelta(minutes=15)   # token expiry
```

`timedelta` stores only days, seconds and microseconds: it has no "months" or "years" because they vary in length. For month arithmetic use `dateutil.relativedelta` (third-party) or compute with `calendar.monthrange`.

### Parsing and formatting

```python
from datetime import datetime

datetime.fromisoformat("2025-01-02T03:04:05+00:00")        # works well; 3.11 accepts most ISO 8601 forms, including "Z"
datetime.strptime("02/01/2025 14:30", "%d/%m/%Y %H:%M")    # parse with a format
dt.strftime("%Y-%m-%d %H:%M:%S")                           # format
dt.isoformat()                                             # '2025-01-02T03:04:05+00:00'
f"{dt:%B %d, %Y}"                                          # 'January 02, 2025'
```

Common codes: `%Y` year, `%m` month, `%d` day, `%H` 24-hour, `%I` 12-hour, `%M` minute, `%S` second, `%f` microseconds, `%z` offset, `%Z` zone name, `%a`/`%A` weekday, `%b`/`%B` month name, `%j` day of year. Month/weekday names depend on the **locale**; for user-facing localized dates use the `babel` package.

Before 3.11, `fromisoformat` did not accept the trailing `Z`; replace it (`s.replace("Z", "+00:00")`) or use Pydantic/`dateutil.parser.isoparse`.

### Calendar helpers

```python
import calendar
calendar.monthrange(2025, 2)           # (weekday of 1st, days in month) -> (5, 28)
calendar.isleap(2024)                  # True
date.today().isoweekday()              # 1 = Monday ... 7 = Sunday
```

### Time helpers

`time.time()` (epoch seconds), `time.sleep(s)`, `time.perf_counter()`, `time.monotonic()`, `time.strftime`. For retry delays and rate limits use monotonic clocks.

---

## 4. collections in Depth

### Counter

Counts hashable items.

```python
from collections import Counter

c = Counter("abracadabra")
print(c.most_common(2))        # [('a', 5), ('b', 2)]   (verified)
c["a"], c["z"]                 # 5, 0 (missing keys give 0, no KeyError)
c.update("aaa"); c.subtract("b")
Counter(a=3) + Counter(a=1, b=2)   # arithmetic; drops non-positive counts
sum(c.values()); c.total()     # total() is 3.10+
```

Typical use: word frequencies, counting status codes in logs, finding duplicates.

### defaultdict

A dict that creates missing values with a factory:

```python
from collections import defaultdict

groups = defaultdict(list)
for user in users:
    groups[user.country].append(user)       # no "if key not in" check

totals = defaultdict(int)
for sale in sales:
    totals[sale.product] += sale.qty
```

Reading a missing key **inserts** it, so use `.get()` or `in` for lookups without side effects. Convert with `dict(d)` before serializing.

### deque

Double-ended queue with O(1) appends/pops on both ends (a list is O(n) at the left).

```python
from collections import deque

dq = deque(maxlen=2)
dq.extend([1, 2, 3])
print(dq)                       # deque([2, 3], maxlen=2)   (verified; oldest dropped)
q = deque(); q.append(1); q.appendleft(0); q.pop(); q.popleft(); q.rotate(1)
```

Use for queues (BFS), sliding windows ("last 100 events"), and bounded history. `deque` has no fast indexing in the middle; use a list for that. Appends and pops are thread-safe.

### namedtuple and ChainMap

```python
from collections import namedtuple, ChainMap

Point = namedtuple("Point", "x y")
p = Point(1, 2)
p.x, p[1], p._asdict(), p._replace(x=5)         # {'x': 1, 'y': 2}  (verified)

defaults = {"theme": "light", "debug": False}
overrides = {"debug": True}
cfg = ChainMap(overrides, defaults)              # lookups search left to right
cfg["debug"], cfg["theme"]                       # True 'light'
```

`ChainMap` layers config sources (CLI args over env over defaults) without copying; `typing.NamedTuple` is the typed class-syntax version of `namedtuple`.

### OrderedDict and others

Since Python 3.7 normal dicts keep insertion order. `OrderedDict` still helps for `move_to_end()` and `popitem(last=False)` (an LRU cache building block), and equality that considers order. `UserDict`, `UserList`, `UserString` are base classes for custom containers (safer to subclass than `dict`/`list` directly). `collections.abc` holds abstract types such as `Mapping`, `Sequence`, `Iterable`, `Callable`.

| Need | Use |
|---|---|
| frequency counts | `Counter` |
| grouping into lists/sets | `defaultdict(list)` / `defaultdict(set)` |
| queue/sliding window | `deque` |
| lightweight record | `namedtuple` / `NamedTuple` / `dataclass` |
| layered settings | `ChainMap` |
| LRU behavior | `OrderedDict.move_to_end` or `functools.lru_cache` |

---

## 5. functools: partial, reduce, singledispatch, total_ordering

### partial

Pre-fill some arguments of a function, producing a new callable.

```python
from functools import partial

binary = partial(int, base=2)
binary("101")                              # 5   (verified)

import logging
log_db = partial(logging.getLogger, "myapp.db")
send = partial(requests.post, timeout=5, headers={"X-Api": "k"})
```

Use `partial` instead of a lambda when you just bind arguments (it is picklable, so works with multiprocessing, and has readable `repr`). `partialmethod` does the same for methods.

### reduce

Fold an iterable into a single value:

```python
from functools import reduce
import operator

reduce(operator.mul, [1, 2, 3, 4])         # 24   (verified)
reduce(lambda acc, x: acc + x, [1, 2, 3], 10)   # 16 with initial value
```

Often a clearer alternative exists: `sum`, `math.prod`, `max`, `any`, `all`, `"".join`. Use `reduce` when none fits (merging dicts, composing functions).

### singledispatch: overloading by type

```python
from functools import singledispatch

@singledispatch
def render(value):                          # fallback
    return f"object: {value}"

@render.register
def _(value: int):                          # annotation selects the type (3.7+)
    return f"int: {value}"

@render.register(list)
def _(value):
    return "[" + ", ".join(render(v) for v in value) + "]"

render(1), render("x"), render([1, "a"])
# ('int: 1', 'object: x', '[int: 1, object: a]')
```

(Verified: `show(1)` gave `int` and `show("a")` gave `obj`.) Dispatch happens on the type of the **first argument** only. `singledispatchmethod` does this for methods. It is a clean alternative to `isinstance` chains, e.g. serializing different types.

### total_ordering

Define `__eq__` and one ordering method; the rest are generated (see file 09). It is slightly slower than writing all comparisons, and dataclasses with `order=True` are often simpler.

### Others worth knowing

`lru_cache`, `cache`, `cached_property`, `wraps` (file 10); `cmp_to_key` (adapt old two-argument comparison functions for `sorted(key=...)`); `reduce`; `partial`; `Placeholder` (3.14).

---

## 6. itertools Recap and operator

`itertools` (details in file 10) supplies lazy building blocks: `chain`, `islice`, `groupby`, `product`, `permutations`, `combinations`, `accumulate`, `zip_longest`, `takewhile`, `tee`, `pairwise` (3.10), `batched` (3.12).

```python
from itertools import chain, islice, groupby, accumulate, product
list(accumulate([1, 2, 3, 4]))            # [1, 3, 6, 10]
list(islice(chain([1], [2, 3]), 2))       # [1, 2]
```

### operator: functions for operators

`operator` exposes Python's operators as functions, faster than lambdas and useful as `key=` arguments.

```python
import operator
from functools import reduce

rows = [("bob", 25), ("ann", 30), ("cy", 25)]
sorted(rows, key=operator.itemgetter(1))                  # by age
sorted(rows, key=operator.itemgetter(1, 0))               # by age then name
operator.attrgetter("name")(user)                         # user.name
operator.attrgetter("address.city")(user)                 # dotted path
reduce(operator.add, [1, 2, 3])                           # 6
operator.methodcaller("strip")("  x ")                    # 'x'
```

Other functions: `add`, `mul`, `eq`, `lt`, `contains`, `getitem`, `setitem`, `not_`, `truth`, `concat`. `sorted(users, key=attrgetter("last_name", "first_name"))` is the idiomatic multi-key sort.

---

## 7. heapq and bisect

### heapq: priority queue

`heapq` implements a **min-heap** on a plain list: the smallest item is always at index 0, push/pop are O(log n).

```python
import heapq

h = [5, 1, 3]
heapq.heapify(h)                        # in place, O(n)
heapq.heappush(h, 0)
print(heapq.heappop(h))                 # 0 (smallest)
heapq.nlargest(2, [5, 1, 3, 9])         # [9, 5]   (verified)
heapq.nsmallest(2, [5, 1, 3, 9])        # [1, 3]
heapq.merge([1, 4], [2, 3])             # lazily merge sorted inputs
```

Priority tasks: push tuples `(priority, counter, task)`. The counter breaks ties so Python never has to compare the task objects (which may not be orderable):

```python
import itertools, heapq
counter = itertools.count()
queue = []
heapq.heappush(queue, (2, next(counter), "send email"))
heapq.heappush(queue, (1, next(counter), "charge card"))
priority, _, task = heapq.heappop(queue)        # 'charge card'
```

For a max-heap push negated priorities. For thread-safe priority queues use `queue.PriorityQueue`. Use cases: scheduling, top-k problems, merging sorted streams, Dijkstra.

### bisect: binary search on sorted lists

```python
import bisect

data = [1, 3, 5, 7]
bisect.bisect_left(data, 4)             # 2: position where 4 would be inserted   (verified)
bisect.insort(data, 4)                  # keeps list sorted: [1, 3, 4, 5, 7]

# grade lookup table
def grade(score, cuts=(60, 70, 80, 90), letters="FDCBA"):
    return letters[bisect.bisect(cuts, score)]
grade(85)                                # 'B'
```

`bisect_left` returns the leftmost insertion point, `bisect_right`/`bisect` the rightmost. Since 3.10 both accept `key=`. Search is O(log n), but `insort` is O(n) due to list shifting; for large dynamic datasets consider `sortedcontainers`.

---

## 8. random vs secrets

### random: for simulations, games, sampling (NOT security)

```python
import random

random.seed(1)                           # reproducible sequence
random.random()                          # float in [0, 1)
random.randint(1, 10)                    # inclusive both ends
random.choice(["a", "b", "c"])
random.choices(items, weights=[5, 1], k=3)   # with replacement
random.sample(range(100), 5)             # without replacement
random.shuffle(my_list)                  # in place
random.uniform(1.5, 3.5); random.gauss(0, 1)
rng = random.Random(42)                  # independent generator instance, good for tests
```

`random` uses the Mersenne Twister: fast and reproducible but **predictable**; after observing enough outputs an attacker can predict the rest. Never use it for passwords, tokens, session ids, OTP codes, password-reset links or anything an attacker would benefit from guessing.

### secrets: cryptographically secure values

```python
import secrets

secrets.token_hex(16)                    # 32 hex chars
secrets.token_urlsafe(32)                # URL-safe base64 string, ~43 chars (16 bytes gives 22 chars, verified)
secrets.token_bytes(32)
secrets.choice("abcdefghijklmnopqrstuvwxyz0123456789")
secrets.randbelow(10**6)                 # for 6-digit OTP: f"{secrets.randbelow(10**6):06d}"
secrets.compare_digest(a, b)             # constant-time comparison
```

Use `secrets.compare_digest` (or `hmac.compare_digest`) to compare tokens and signatures so response time does not leak how many characters matched. Use at least 32 bytes (256 bits) for API keys and session tokens. `uuid.uuid4()` is also random but is meant for identifiers, not secrets; prefer `token_urlsafe` for tokens. Never hash passwords with plain SHA; use bcrypt/argon2/scrypt (next section).

---

## 9. hashlib and hmac

### hashlib: digests

```python
import hashlib

hashlib.sha256(b"abc").hexdigest()
# 'ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad'  (prefix ba7816bf8f01cfea verified)

h = hashlib.sha256()
for chunk in chunks:               # large inputs, incremental
    h.update(chunk)
h.hexdigest()
```

Use cases and algorithm choice:

| Goal | Use |
|---|---|
| file integrity / content address / ETag | SHA-256 (or `blake2b` for speed) |
| cache keys | `blake2b`, `sha256`, truncated if needed |
| quick non-security checksums | `zlib.crc32` |
| **passwords** | not plain hashes: use `hashlib.scrypt`, `hashlib.pbkdf2_hmac`, or libraries `argon2-cffi` / `bcrypt` (via `passlib` or `pwdlib`) |
| avoid | MD5 and SHA-1 for security (collisions); fine only for non-security fingerprints (`usedforsecurity=False`) |

Password hashing example with the standard library:

```python
import hashlib, os, hmac

def hash_password(password: str) -> str:
    salt = os.urandom(16)
    dk = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1)
    return salt.hex() + "$" + dk.hex()

def verify_password(password: str, stored: str) -> bool:
    salt_hex, dk_hex = stored.split("$")
    dk = hashlib.scrypt(password.encode(), salt=bytes.fromhex(salt_hex), n=2**14, r=8, p=1)
    return hmac.compare_digest(dk, bytes.fromhex(dk_hex))
```

In real projects prefer a maintained library (argon2-cffi or bcrypt) that handles parameters and upgrades.

### hmac: keyed hash for authenticity

An HMAC proves a message was produced by someone who knows the secret key and was not altered. Webhook signatures (Stripe, GitHub), signed cookies and API request signing use it.

```python
import hmac, hashlib

secret = b"server-secret-key"
msg = b"user_id=42&exp=1735689600"
sig = hmac.new(secret, msg, hashlib.sha256).hexdigest()

def verify(msg: bytes, signature: str) -> bool:
    expected = hmac.new(secret, msg, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)      # constant-time
```

Verify webhook signatures on the **raw request body** (before JSON parsing) and check a timestamp to defeat replay. For JWTs use `PyJWT` rather than hand-rolling.

---

## 10. uuid and base64

### uuid

A 128-bit identifier, practically unique without central coordination.

```python
import uuid

uuid.uuid4()                  # random, the usual choice: UUID('...')
uuid.uuid4().version          # 4  (verified)
str(uuid.uuid4())             # '3f2b8c1e-...'
uuid.UUID("12345678123456781234567812345678")      # parse; str() gives the dashed form
uuid.uuid5(uuid.NAMESPACE_DNS, "example.com")      # deterministic: same input, same id
# 3.14 adds uuid7 (time-ordered) and others; unverified locally
```

| Version | Basis | Notes |
|---|---|---|
| 1 | MAC address + time | leaks host info, avoid |
| 3 / 5 | hash of namespace + name (MD5 / SHA-1) | deterministic ids |
| 4 | random | default, good for public ids |
| 7 | timestamp + random (RFC 9562) | sortable; better database index locality; `uuid.uuid7()` in 3.14 (or a library earlier) |

Using UUIDs as primary keys avoids exposing sequential ids and allows client-side generation, but random v4 keys fragment B-tree indexes; v7 or ULIDs mitigate this. A UUID is **not** a secret; do not use it as a password-reset token (use `secrets.token_urlsafe`). Store in PostgreSQL's `uuid` type, not as text.

### base64

Encodes bytes as ASCII text (about 33% larger) for transport in JSON, URLs, headers and emails. It is **encoding, not encryption**.

```python
import base64

base64.b64encode(b"hello")            # b'aGVsbG8='
base64.b64decode("aGVsbG8=")          # b'hello'
base64.urlsafe_b64encode(b"\xff\xfe") # b'__4='   uses - and _ instead of + and /   (verified)
base64.b32encode(b"x"); base64.b16encode(b"x")
```

Things to remember:

- Functions take and return **bytes**; call `.decode("ascii")` for a `str`.
- URL-safe variant for tokens and JWT segments; JWTs strip the `=` padding, so restore it before decoding: `s + "=" * (-len(s) % 4)`.
- HTTP Basic auth header: `"Basic " + base64.b64encode(f"{user}:{password}".encode()).decode()`. Use only over HTTPS.
- Embedding small images: `f"data:image/png;base64,{b64}"`.
- `binascii.hexlify` / `bytes.hex()` / `bytes.fromhex()` for hex.

---

## 11. struct: Working with Binary Data

`struct` converts between Python values and packed bytes following a C-like layout. It is used for binary protocols, file formats, network packets and embedded devices.

```python
import struct

data = struct.pack("<I H", 1, 2)
print(data)                         # b'\x01\x00\x00\x00\x02\x00'   (verified)
print(struct.unpack("<I", b"\x01\x00\x00\x00"))     # (1,)  always returns a tuple
print(struct.calcsize("<IH"))       # 6
```

Format string: first character is **byte order and alignment**:

| Char | Meaning |
|---|---|
| `<` | little-endian, standard sizes, no padding |
| `>` | big-endian (network order; also `!`) |
| `=` | native order, standard sizes |
| `@` | native order, native sizes and alignment (default; avoid for portable formats) |

Common type codes: `b/B` (1 byte signed/unsigned), `h/H` (2), `i/I` (4), `q/Q` (8), `f` (4-byte float), `d` (8-byte double), `s` (bytes, e.g. `10s`), `?` (bool), `x` (padding byte).

```python
# header: magic (4 bytes), version (u8), payload length (u32), big-endian
HEADER = struct.Struct(">4sBI")     # compile once, reuse
raw = HEADER.pack(b"DATA", 1, 5) + b"hello"
magic, version, length = HEADER.unpack_from(raw)
payload = raw[HEADER.size : HEADER.size + length]
```

Related: `int.from_bytes(b, "big")` / `int.to_bytes(4, "little")` for single integers, `memoryview` for zero-copy slices, `array` for homogeneous numeric arrays, and `ctypes.Structure`. For schema-based formats use Protocol Buffers or MessagePack.

---

## 12. decimal for Money, plus statistics and math

### Why not float for money

Binary floating point cannot represent most decimal fractions exactly:

```python
print(0.1 + 0.2)                            # 0.30000000000000004   (verified)
from decimal import Decimal
print(Decimal("0.1") + Decimal("0.2"))      # 0.3                    (verified)
```

For currency use `decimal.Decimal` (or integer cents). **Always construct from strings or integers**, never from floats (`Decimal(0.1)` captures the float's binary error).

```python
from decimal import Decimal, ROUND_HALF_UP, getcontext

price = Decimal("19.99")
qty = 3
total = price * qty                                   # Decimal('59.97')
tax = (total * Decimal("0.0825")).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

Decimal("2.675").quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)   # Decimal('2.68')
round(2.675, 2)                                       # 2.67  float surprise   (both verified)
```

| Topic | Detail |
|---|---|
| Precision | `getcontext().prec` (default 28 significant digits); use `localcontext()` to change temporarily |
| Rounding modes | `ROUND_HALF_EVEN` (default, banker's rounding), `ROUND_HALF_UP`, `ROUND_DOWN`, `ROUND_UP`, ... |
| Quantizing | `.quantize(Decimal("0.01"))` rounds to 2 places |
| Mixing with float | `Decimal + float` raises `TypeError`; convert explicitly via `str` |
| JSON | not serializable by default; send as strings (file 07) or use Pydantic |
| Databases | `NUMERIC(12, 2)` columns map to `Decimal` in psycopg and SQLAlchemy; SQLite has no real decimal type |

Alternatives: store **integer minor units** (cents) in the database and API (`amount_cents: int`), the simplest and safest approach; `fractions.Fraction` for exact rational arithmetic; libraries such as `py-moneyed` for currency-aware amounts. Never add amounts in different currencies, and keep the currency code with the amount.

### statistics

```python
import statistics as st

st.mean([1, 2, 3, 4])           # 2.5
st.median([1, 3, 2])            # 2
st.mode(["a", "b", "a"])        # 'a'
st.stdev([1, 2, 3, 4])          # 1.291... (sample)    pstdev = population
st.quantiles(data, n=4)         # quartile cut points
st.correlation(x, y)            # 3.10
```

Good for quick summaries in scripts (response-time percentiles); use NumPy/pandas for large data. `st.fmean` is a faster float mean.

### math

```python
import math

math.sqrt(16); math.pow(2, 3); math.ceil(1.2); math.floor(-1.5)    # floor(-1.5) is -2
math.gcd(12, 18); math.lcm(4, 6)           # lcm 3.9+
math.comb(5, 2); math.perm(5, 2); math.factorial(5); math.prod([2, 3])   # 10 and 6 verified
math.isclose(0.1 + 0.2, 0.3)               # True: compare floats with tolerance, never ==
math.inf, math.nan, math.isnan(x), math.isfinite(x)
math.log(x, base); math.log2; math.log10; math.exp; math.sin; math.pi; math.tau
math.hypot(3, 4); math.dist(p, q); math.isqrt(17)
```

`round()` uses banker's rounding for exact halves (`round(0.5)` is 0, `round(1.5)` is 2). `//` floors toward negative infinity; `int()` truncates toward zero. For integer ceiling division use `-(-a // b)`.

---

## 13. textwrap, shlex and pprint

### textwrap

```python
import textwrap

print(textwrap.fill("The quick brown fox jumps over the lazy dog", 20))
# The quick brown fox
# jumps over the lazy
# dog                              (verified)

textwrap.wrap(text, width=40)            # list of lines
textwrap.shorten("Hello   world, this is long", width=15, placeholder="...")
textwrap.indent("a\nb", "> ")            # prefix each line
textwrap.dedent("""\
    SELECT *
      FROM users
""")                                      # removes common leading whitespace
```

`dedent` lets you write multi-line strings (SQL, help texts, e-mail bodies) indented inside functions without carrying the indentation into the data.

### shlex

Tokenizes strings like a POSIX shell and safely quotes arguments.

```python
import shlex

shlex.split("ls -l 'my file'")           # ['ls', '-l', 'my file']   (verified)
shlex.quote("a b; rm -rf /")             # "'a b; rm -rf /'"
shlex.join(["echo", "a b"])              # "echo 'a b'"      (3.8+)
```

Use `shlex.split` to turn a command string into the list form that `subprocess` needs; `shlex.quote` only if you truly must build a shell command string (prefer lists, next section).

### pprint

```python
from pprint import pprint, pformat

pprint({"a": [1, 2, 3], "b": {"c": "x" * 10}}, width=20)
# {'a': [1, 2, 3],
#  'b': {'c': 'xxxxxxxxxx'}}               (verified)
pprint(obj, indent=2, sort_dicts=False, depth=3, compact=True)
text = pformat(obj)                        # as a string, for logging
```

Great for inspecting nested JSON in the REPL and debugging. In logs prefer JSON (`json.dumps(obj, indent=2)`) or `%r`.

---

## 14. subprocess Safely

`subprocess` runs external programs (git, ffmpeg, pandoc, shell tools). It replaced `os.system` and `os.popen`.

### The right default: `subprocess.run` with a list

```python
import subprocess

result = subprocess.run(
    ["git", "log", "-1", "--format=%H"],      # list: no shell, no quoting problems
    capture_output=True,                      # stdout and stderr captured
    text=True,                                # decode to str
    check=True,                               # raise CalledProcessError on non-zero exit
    timeout=10,                               # raise TimeoutExpired, kill the child
    cwd="/path/to/repo",
    env={**os.environ, "LC_ALL": "C"},
)
print(result.stdout.strip(), result.returncode)
```

Verified with `["echo", "hi"]`: stdout `hi`, return code `0`; with `["false"]` and `check=True` a `CalledProcessError` carried `returncode` `1`.

```python
try:
    subprocess.run(["ffmpeg", "-i", src, dst], check=True, capture_output=True, timeout=300)
except subprocess.CalledProcessError as e:
    log.error("ffmpeg failed: %s", e.stderr.decode(errors="replace"))
except subprocess.TimeoutExpired:
    log.error("ffmpeg timed out")
except FileNotFoundError:
    log.error("ffmpeg not installed")
```

### Command injection: never `shell=True` with untrusted input

```python
# DANGEROUS: filename = "x; rm -rf ~" executes the second command
subprocess.run(f"convert {filename} out.png", shell=True)

# SAFE: arguments are passed directly to the program, never interpreted by a shell
subprocess.run(["convert", filename, "out.png"], check=True)
```

Additional hardening:

- Validate or allow-list user-supplied values; pass `--` before positional arguments so a name starting with `-` is not treated as an option (`["rm", "--", filename]`).
- Use absolute paths or `shutil.which("tool")` to avoid `PATH` hijacking.
- Pass a minimal `env`; do not leak secrets via the inherited environment.
- If you need pipes or globbing, do that in Python (`glob`, `pathlib`) rather than via a shell.
- `shell=True` is acceptable only for fixed strings you control entirely (and still avoid it).

### Streaming and interaction: Popen

```python
with subprocess.Popen(["ping", "-c", "3", "localhost"], stdout=subprocess.PIPE, text=True) as p:
    for line in p.stdout:                  # stream as it is produced
        print(line.rstrip())
    p.wait()

out = subprocess.run(["sort"], input="b\na\n", capture_output=True, text=True).stdout   # 'a\nb\n'
```

Pitfalls: reading `stdout` and `stderr` sequentially with `Popen` can deadlock when a pipe buffer fills (use `communicate()` or `run`); a missing `timeout` can hang a web worker forever; zombie processes if you never `wait()`.

### In async code

Use `asyncio.create_subprocess_exec(*args, stdout=PIPE)` and `await proc.communicate()` (file 12) so the event loop is not blocked. For web requests that run long external tools, push the work to a task queue.

---

## 15. Command-Line Interfaces: argparse, click and typer

CLIs power management commands (`manage.py`), data migration scripts, admin tools and deployment helpers.

### sys.argv: the raw way

```python
import sys
print(sys.argv)          # ['script.py', 'arg1', '--flag']
```

### argparse (standard library)

```python
import argparse

def main(argv=None):
    parser = argparse.ArgumentParser(description="Import users from a CSV file")
    parser.add_argument("path", help="CSV file to import")                         # positional
    parser.add_argument("-n", "--count", type=int, default=100, help="max rows")   # option
    parser.add_argument("--dry-run", action="store_true", help="do not write")     # flag
    parser.add_argument("--mode", choices=["fast", "safe"], default="safe")
    parser.add_argument("-v", "--verbose", action="count", default=0)               # -vv
    args = parser.parse_args(argv)
    print(args)

if __name__ == "__main__":
    main()
```

Verified parse of `["bob", "-n", "3", "--verbose"]` against a similar parser: `Namespace(name='bob', count=3, verbose=True)`. `--help` is generated automatically, wrong usage exits with status 2 and a message. Sub-commands:

```python
sub = parser.add_subparsers(dest="command", required=True)
add = sub.add_parser("add"); add.add_argument("name")
rm = sub.add_parser("remove"); rm.add_argument("id", type=int)
```

Passing `argv` into `main()` makes the CLI easy to unit test.

### click

Decorator-based library (very popular; Flask's CLI uses it).

```python
import click

@click.group()
def cli(): ...

@cli.command()
@click.argument("path", type=click.Path(exists=True))
@click.option("--count", "-n", default=100, show_default=True, help="Max rows")
@click.option("--dry-run", is_flag=True)
def import_users(path, count, dry_run):
    """Import users from PATH."""
    click.echo(f"importing {count} rows from {path}")

if __name__ == "__main__":
    cli()
```

Strengths: nested commands, prompts (`click.prompt`, `confirmation_option`), colors, progress bars, environment variable support (`envvar="API_KEY"`), testing helper `CliRunner`.

### typer

Built on click, driven by **type hints** (same author as FastAPI):

```python
import typer

app = typer.Typer()

@app.command()
def import_users(
    path: str,
    count: int = typer.Option(100, "--count", "-n", help="Max rows"),
    dry_run: bool = False,
):
    """Import users from PATH."""
    typer.echo(f"importing {count} rows from {path} (dry_run={dry_run})")

if __name__ == "__main__":
    app()
```

(click and typer examples are unverified locally; these packages were not installed.) Typer infers argument types, generates help and shell completion from annotations, and supports `Annotated[int, typer.Option(...)]` style.

| | argparse | click | typer |
|---|---|---|---|
| Dependency | none | yes | yes (click + rich optional) |
| Style | imperative | decorators | type hints |
| Best for | small scripts, no dependencies | complex CLIs | quick modern CLIs, FastAPI users |

Also: `if __name__ == "__main__":` guards, exit codes (`sys.exit(0)` success, non-zero failure), reading passwords with `getpass.getpass()` (never as a command-line argument, which shows up in `ps`), packaging a CLI with `[project.scripts]` in `pyproject.toml`.

---

## 16. sched, signal and atexit

### sched: simple event scheduler

```python
import sched, time

s = sched.scheduler(time.monotonic, time.sleep)
s.enter(1, 1, print, argument=("after 1 second",))     # delay, priority, action
s.enter(2, 1, print, argument=("after 2 seconds",))
s.run()                                                # blocks until all events have run
```

It runs in one thread and is blocking: suitable for small scripts. For recurring jobs in applications use APScheduler, Celery beat, cron, or your platform's scheduler; for periodic async tasks loop with `await asyncio.sleep`. The `threading.Timer` class runs a function once after a delay.

### signal: reacting to the OS

```python
import signal, sys, time

running = True

def handle(signum, frame):
    global running
    print(f"received {signal.Signals(signum).name}, shutting down")
    running = False

signal.signal(signal.SIGTERM, handle)     # sent by docker stop, Kubernetes, systemd
signal.signal(signal.SIGINT, handle)      # Ctrl+C

while running:
    do_work()
    time.sleep(1)
cleanup()
```

(Verified: `signal.Signals.SIGTERM.value` is `15` and `signal.SIGINT` prints as `Signals.SIGINT`.)

Rules:

- Signal handlers run in the **main thread** only, between bytecode instructions; keep them tiny (set a flag), as most library calls are not safe there.
- `SIGKILL` and `SIGSTOP` cannot be caught.
- Containers send `SIGTERM` and wait (30 s by default in Docker/Kubernetes) before `SIGKILL`: handle it to finish requests and close resources (**graceful shutdown**). Gunicorn/Uvicorn already do this for web workers.
- `signal.alarm(seconds)` (Unix) can enforce timeouts; Windows supports few signals.
- In asyncio use `loop.add_signal_handler(signal.SIGTERM, callback)` (Unix).
- `SIGUSR1` with `faulthandler.register` dumps stack traces for debugging.

### atexit

Register functions to run at normal interpreter exit (in reverse order of registration):

```python
import atexit

def flush_metrics():
    print("flushing metrics")

atexit.register(flush_metrics)            # also usable as a decorator
atexit.register(print, "bye")             # extra args are allowed
```

(Verified: the registered `print("bye")` ran at exit.) It does **not** run on `os._exit()`, on fatal signals such as `SIGKILL`, or after a hard crash; it does run after an unhandled exception and `sys.exit()`. Prefer context managers or `try/finally` for resource cleanup when you can; `atexit` is for last-chance flushes (logging, buffered writers).

---

## 17. tempfile, glob, fnmatch and platform

### tempfile (recap)

`TemporaryDirectory`, `NamedTemporaryFile`, `SpooledTemporaryFile` and `mkstemp` are covered in file 07 (never build temp paths by hand; let the module create unique names with safe permissions).

```python
import tempfile
with tempfile.TemporaryDirectory() as tmp:
    ...                                     # removed with its contents on exit
```

### glob and fnmatch

```python
import glob, fnmatch

glob.glob("logs/*.log")                         # list of matching paths
glob.glob("src/**/*.py", recursive=True)        # ** needs recursive=True
glob.iglob("*.txt")                             # lazy iterator
glob.escape("file[1].txt")                      # treat special characters literally

fnmatch.fnmatch("a.py", "*.py")                 # True   (verified)
fnmatch.filter(["a.py", "b.txt"], "*.py")       # ['a.py']
```

Wildcards: `*` any characters (not across `/` in glob), `?` one character, `[abc]` a set, `[!abc]` negated. `glob` returns paths in arbitrary order (sort them). `fnmatch.fnmatch` normalizes case per OS; `fnmatchcase` is always case sensitive. `pathlib.Path.glob/rglob` offers the same with objects (file 07). Do not pass user-supplied patterns to `glob` on sensitive directories, and ignore hidden files explicitly if needed (glob skips dotfiles for `*`).

### platform and sys

```python
import platform, sys, os

platform.system()          # 'Linux', 'Darwin', 'Windows'   (Darwin verified)
platform.machine()         # 'x86_64', 'arm64'
platform.python_version()  # '3.12.3'
platform.platform()        # long description
sys.version_info >= (3, 12)
sys.platform               # 'linux', 'darwin', 'win32'
sys.executable             # path of the interpreter
os.cpu_count()
sys.getsizeof(obj); sys.getrecursionlimit(); sys.path; sys.modules
```

Branch on features rather than platform where possible (`hasattr(os, "fork")`). `sys.version_info` comparisons are the standard way to support several Python versions:

```python
if sys.version_info >= (3, 11):
    import tomllib
else:
    import tomli as tomllib
```

Related: `shutil.which("git")` to locate executables, `getpass.getuser()`, `socket.gethostname()`, `locale`, `sysconfig`, `importlib.metadata.version("package")` for installed package versions (the way to expose `__version__`).

---

## 18. contextvars

`contextvars` provides **context-local state**: a variable that holds a different value per logical execution context. It is what `threading.local` could not do for asyncio: in an async server, thousands of requests interleave on one thread, so thread-locals would mix their data. A `ContextVar` follows the flow of each task.

```python
import contextvars

request_id = contextvars.ContextVar("request_id", default="-")

token = request_id.set("abc123")     # returns a Token for restoring
print(request_id.get())              # abc123
request_id.reset(token)              # restore previous value
print(request_id.get())              # -                (verified)
```

How it behaves:

- Each `asyncio.Task` gets a **copy** of the current context when created. Changes made inside a task are not visible outside it, and tasks do not affect each other.
- `asyncio.to_thread` and `loop.run_in_executor` with `contextvars.copy_context().run` propagate the context into threads (`to_thread` does it automatically); plain `ThreadPoolExecutor.submit` does **not**, so wrap: `ctx = contextvars.copy_context(); pool.submit(ctx.run, func, arg)`.
- `ctx = copy_context(); ctx.run(func, ...)` runs a function in a copy.
- Create `ContextVar` objects at module level (not inside functions or per request) so they can be garbage collected correctly.

### Real-world: request ids in logs

```python
import contextvars, logging, uuid
from fastapi import FastAPI, Request

request_id_var = contextvars.ContextVar("request_id", default="-")

class RequestIdFilter(logging.Filter):
    def filter(self, record):
        record.request_id = request_id_var.get()
        return True

app = FastAPI()

@app.middleware("http")
async def add_request_id(request: Request, call_next):
    token = request_id_var.set(request.headers.get("x-request-id", uuid.uuid4().hex))
    try:
        return await call_next(request)
    finally:
        request_id_var.reset(token)
```

Every log line emitted while handling that request (with `%(request_id)s` in the format) now carries the same id, with no parameter passing. Other uses: current user, tenant id, database session per request, tracing spans (OpenTelemetry stores its span context in a ContextVar), per-request caches. Django 3.0+ and Starlette use `contextvars` internally; Flask's `g`/`request` proxies are context-local too.

Decimal's `getcontext()` and `asyncio`'s current task also rely on contextvars. Do not use `ContextVar` as general global state; it is for values that must differ per request or task.

---

## Quick Cheat Sheet

```python
# time
datetime.now(timezone.utc); dt.astimezone(ZoneInfo("Europe/Paris")); dt.isoformat()
datetime.fromisoformat(s); datetime.strptime(s, fmt); dt.strftime(fmt); timedelta(hours=1)
# store UTC, convert at the edges; avoid utcnow() (deprecated 3.12)

# collections
Counter(xs).most_common(3); defaultdict(list); deque(maxlen=n); namedtuple("P", "x y"); ChainMap(a, b)

# functools / operator
partial(f, k=1); reduce(op, xs); @singledispatch; sorted(xs, key=itemgetter(1))

# heap / bisect
heappush(h, x); heappop(h); nlargest(k, xs); bisect_left(a, x); insort(a, x)

# random / secrets
random.choice/shuffle/sample/seed        # NOT for security
secrets.token_urlsafe(32); secrets.compare_digest(a, b)

# hash / sign / ids / encode
hashlib.sha256(b).hexdigest(); hmac.new(key, msg, hashlib.sha256); hmac.compare_digest
uuid.uuid4(); base64.b64encode(b); base64.urlsafe_b64encode(b)
struct.pack("<IH", 1, 2); struct.unpack("<I", b)

# numbers
Decimal("19.99"); .quantize(Decimal("0.01"), rounding=ROUND_HALF_UP); math.isclose(a, b)
statistics.mean/median/stdev

# processes and CLI
subprocess.run([...], capture_output=True, text=True, check=True, timeout=10)   # never shell=True with user input
argparse.ArgumentParser(); click.command(); typer.run(fn)
signal.signal(signal.SIGTERM, handler); atexit.register(fn)

# misc
contextvars.ContextVar("name", default=...); glob.glob("**/*.py", recursive=True)
textwrap.dedent(s); shlex.split(cmd); pprint.pprint(obj); platform.system()
```

| Rule | Why |
|---|---|
| UTC in storage, zones for display | avoids DST and ambiguity bugs |
| naive datetimes are bugs in servers | cannot compare with aware ones |
| `Decimal("0.1")`, never `Decimal(0.1)` | floats carry binary error |
| `random` is not secure | use `secrets` for tokens, OTPs, keys |
| hash passwords with scrypt/argon2/bcrypt | plain SHA is too fast |
| compare secrets with `compare_digest` | timing attacks |
| list args for subprocess, `timeout`, `check=True` | injection, hangs, silent failure |
| signal handlers stay tiny | async-signal limits |
| use `ContextVar`, not `threading.local`, in async apps | tasks share a thread |

---

## Practice Questions

**1. Why does Python raise `TypeError` for `datetime.now() < datetime.now(timezone.utc)` and what is the recommended policy for storing times?**

<details><summary>Answer</summary>

The first value is naive (no time zone) and the second is aware, and Python refuses to compare them because the naive one does not identify a specific instant. Policy: always create aware datetimes, store and compute in UTC (for example `datetime.now(timezone.utc)` and a timezone-aware database column), and convert to the user's zone with `astimezone(ZoneInfo(...))` only for display. Avoid `utcnow()`, which returns a naive value and is deprecated in 3.12.
</details>

**2. Adding `timedelta(days=1)` to an aware datetime in `America/New_York` across a DST change does not always equal 24 hours elapsed. Why, and what is the safe approach?**

<details><summary>Answer</summary>

Arithmetic on a datetime with a named zone keeps the same local wall-clock time on the next calendar day, so on the day clocks change the real elapsed time is 23 or 25 hours. For exact durations convert to UTC (or use timestamps), add the `timedelta` there, then convert back to the local zone if needed.
</details>

**3. What are `Counter`, `defaultdict` and `deque` each best at? Give a one-line use for each.**

<details><summary>Answer</summary>

`Counter` counts frequencies (`Counter(words).most_common(10)`); `defaultdict` removes missing-key checks when grouping or accumulating (`defaultdict(list)` to group users by country); `deque` is a double-ended queue with O(1) operations at both ends and an optional `maxlen`, ideal for queues and sliding windows such as "the last 100 events".
</details>

**4. Why use `heapq` with `(priority, counter, task)` tuples?**

<details><summary>Answer</summary>

`heapq` compares tuples element by element. If two entries have equal priority Python would compare the tasks themselves, which may not be orderable and would raise `TypeError`. A monotonically increasing counter breaks ties deterministically (and gives FIFO order within a priority) so the task objects are never compared.
</details>

**5. When must you use `secrets` instead of `random`, and why is `==` not used to compare tokens?**

<details><summary>Answer</summary>

Use `secrets` for anything an attacker could benefit from predicting: session ids, API keys, password-reset tokens, one-time codes. `random` (Mersenne Twister) is predictable from its outputs. Token comparison with `==` can return as soon as a character differs, leaking timing information; `secrets.compare_digest` / `hmac.compare_digest` take constant time regardless of where the difference is.
</details>

**6. Why should you not store user passwords with `hashlib.sha256`, and what should you use?**

<details><summary>Answer</summary>

SHA-256 is designed to be fast, so attackers can test billions of guesses per second, and an unsalted hash allows precomputed tables and reveals identical passwords. Use a deliberately slow, salted, memory-hard password hashing function: argon2 (`argon2-cffi`), bcrypt, or `hashlib.scrypt`/`pbkdf2_hmac` from the standard library, verified with a constant-time comparison.
</details>

**7. What is the result of `0.1 + 0.2` in Python and how do you handle currency calculations correctly?**

<details><summary>Answer</summary>

It is `0.30000000000000004` because binary floats cannot represent 0.1 or 0.2 exactly. For money use `decimal.Decimal` built from strings (`Decimal("0.1") + Decimal("0.2")` gives `0.3`), quantize with an explicit rounding mode (`.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)`), or store integer minor units (cents) throughout. Never build a `Decimal` from a float.
</details>

**8. Why is `subprocess.run(f"convert {name} out.png", shell=True)` dangerous, and what is the safe version?**

<details><summary>Answer</summary>

With `shell=True` the string is interpreted by the shell, so a user-controlled `name` such as `x; rm -rf ~` or `$(...)` runs arbitrary commands (command injection). Pass a list: `subprocess.run(["convert", name, "out.png"], check=True, timeout=30)`; arguments go straight to the program without shell interpretation. Also validate names and use `--` or absolute paths so a value beginning with `-` is not read as an option.
</details>

**9. What should a long-running service do when it receives `SIGTERM`, and what limits what a handler can do?**

<details><summary>Answer</summary>

It should stop accepting new work, finish or cancel in-flight work, flush buffers, close connections and exit before the orchestrator sends `SIGKILL` (typically 30 seconds in Docker/Kubernetes). Python signal handlers run only in the main thread between bytecodes, so keep them minimal (set a flag or call `loop.stop`/set an `Event`) and do the real cleanup in normal code. `SIGKILL` cannot be caught.
</details>

**10. Why can't `threading.local` carry a per-request id in an asyncio server, and what replaces it?**

<details><summary>Answer</summary>

All coroutines of an asyncio server run on the same thread, so a thread-local value would be shared and overwritten by interleaved requests. `contextvars.ContextVar` stores values per execution context: each task gets a copy of the context at creation, so `request_id_var.set(...)` in a request's task is invisible to others, and the value survives across `await` points. Set it in middleware, reset with the returned token, and read it from logging filters; propagate it into threads with `asyncio.to_thread` or `copy_context().run`.
</details>
