# Python Files, I/O and Serialization

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How Python Talks to Files](#1-how-python-talks-to-files)
2. [open(), with and Modes](#2-open-with-and-modes)
3. [Text vs Binary and Encodings](#3-text-vs-binary-and-encodings)
4. [Reading and Writing Patterns](#4-reading-and-writing-patterns)
5. [pathlib in Depth](#5-pathlib-in-depth)
6. [os, os.path and shutil](#6-os-ospath-and-shutil)
7. [Temporary Files and Directories](#7-temporary-files-and-directories)
8. [CSV Files](#8-csv-files)
9. [JSON and Custom Encoders](#9-json-and-custom-encoders)
10. [pickle and Why It Is Unsafe](#10-pickle-and-why-it-is-unsafe)
11. [YAML and TOML (tomllib)](#11-yaml-and-toml-tomllib)
12. [configparser and INI Files](#12-configparser-and-ini-files)
13. [Environment Variables and .env Files](#13-environment-variables-and-env-files)
14. [zip, gzip and tarfile](#14-zip-gzip-and-tarfile)
15. [Streaming Large Files](#15-streaming-large-files)
16. [File Uploads in Web Apps: Security Concerns](#16-file-uploads-in-web-apps-security-concerns)
17. [sqlite3: A Database in the Standard Library](#17-sqlite3-a-database-in-the-standard-library)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. How Python Talks to Files

Every program eventually reads or writes data outside memory: config files, logs, uploads, exports, caches, databases. Python wraps the operating system's file API in **file objects** (also called stream objects). A file object is an iterator over lines, a context manager and a handle with methods such as `read`, `write`, `seek` and `close`.

```
your code  ->  file object (buffered, decoding)  ->  OS file descriptor  ->  disk
```

There are three layers in the `io` module, and `open()` builds them for you:

| Layer | Class | What it does |
|---|---|---|
| Raw | `io.FileIO` | Unbuffered bytes, directly on the OS file descriptor |
| Buffered | `io.BufferedReader` / `BufferedWriter` | Adds a memory buffer so many small reads/writes become few system calls |
| Text | `io.TextIOWrapper` | Decodes bytes to `str` (and encodes back), translates newlines |

Which one `open()` returns depends on the mode: `"r"` gives a `TextIOWrapper`, `"rb"` gives a `BufferedReader`, and `"rb", buffering=0` gives a `FileIO`.

In web applications you meet files in four places: configuration (`.env`, TOML), data exchange (JSON, CSV), user uploads and generated downloads, and local databases (SQLite). This file covers all of them.

---

## 2. open(), with and Modes

### The basic call

```python
f = open("notes.txt", "w", encoding="utf-8")
f.write("first line\n")
f.close()
```

If an exception happens between `open` and `close`, the file is never closed. The fix is the **`with` statement**, which guarantees `close()` (and a flush) even on errors:

```python
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("first line\n")
# file is closed here, even if write() raised
```

Always use `with`. Chapter 10 of this folder explains how context managers work; for now, treat it as "automatic cleanup".

### Mode strings

| Mode | Meaning | If file missing | If file exists |
|---|---|---|---|
| `"r"` | read text (default) | `FileNotFoundError` | read from start |
| `"w"` | write text | create | **truncate to empty** |
| `"a"` | append text | create | write at the end |
| `"x"` | exclusive create | create | `FileExistsError` |
| `"r+"` | read and write | error | no truncation, position 0 |
| `"w+"` | read and write | create | truncate |
| `"a+"` | read and append | create | writes always go to the end |
| add `"b"` | binary (`bytes`) instead of text (`str`) | | e.g. `"rb"`, `"wb"`, `"ab"` |

`"x"` is the safe way to say "create this, but never overwrite":

```python
try:
    with open("report.csv", "x", encoding="utf-8") as f:
        f.write("id,name\n")
except FileExistsError:
    print("report.csv already exists, not overwriting")
```

### Important `open()` parameters

```python
open(file, mode="r", buffering=-1, encoding=None, errors=None,
     newline=None, closefd=True, opener=None)
```

- `encoding`: always pass it for text files (see next section).
- `errors`: what to do on bad bytes: `"strict"` (default, raises), `"replace"`, `"ignore"`, `"backslashreplace"`.
- `newline`: controls newline translation. `newline=""` is required when using the `csv` module (section 8). `newline="\n"` writes `\n` on every OS.
- `buffering`: `-1` default; `0` only for binary; `1` line buffered (text only).

### File object attributes and methods

```python
with open("notes.txt", "rb") as f:
    print(f.name, f.mode, f.closed)   # notes.txt rb False
    print(f.read(3), f.tell())        # first 3 bytes, position 3
    f.seek(0)                         # back to start
    f.seek(0, 2)                      # to end (whence: 0 start, 1 current, 2 end)
```

A real run (Python 3.9.6) of reading a UTF-8 file in binary:

```python
with open(p, "rb") as f:
    print(f.read(3), f.tell())
# b'h\xc3\xa9' 3
```

The three bytes are `h` and the two-byte UTF-8 encoding of `é`. That leads to the next topic.

### Common errors

| Exception | Typical cause |
|---|---|
| `FileNotFoundError` | wrong path or wrong working directory |
| `PermissionError` | no rights, or the path is a directory |
| `IsADirectoryError` / `NotADirectoryError` | path type mismatch |
| `FileExistsError` | `"x"` mode, or `mkdir` on existing dir |
| `UnicodeDecodeError` | file bytes not valid for the chosen encoding |
| `OSError` | base class of all of the above; `e.errno` gives the code (2 = ENOENT) |

All of these are subclasses of `OSError`, so `except OSError` catches them all. Relative paths resolve against the **current working directory**, not the script's folder. To anchor a path to the script use `Path(__file__).parent`.

---

## 3. Text vs Binary and Encodings

### Text is str, binary is bytes

A computer stores only bytes. A `str` is a sequence of Unicode code points. An **encoding** maps between them.

```python
s = "héllo"
b = s.encode("utf-8")      # b'h\xc3\xa9llo'  (6 bytes)
print(len(s), len(b))      # 5 6
print(b.decode("utf-8"))   # héllo
```

| Mode | Reads/writes | Use for |
|---|---|---|
| text (`"r"`, `"w"`) | `str` | `.txt`, `.json`, `.csv`, source code, logs |
| binary (`"rb"`, `"wb"`) | `bytes` | images, PDFs, zip, pickle, anything not text, and anything you hash or upload as-is |

Writing a `str` to a binary file (or `bytes` to a text file) raises `TypeError`.

### Always specify the encoding

If you omit `encoding`, Python uses the **locale's preferred encoding**: UTF-8 on most Linux/macOS, but often `cp1252` on Windows. The same code then behaves differently across machines. Python 3.10 added `EncodingWarning` (enabled with `-X warn_default_encoding`) to find such calls. Python 3.15 is planned to make UTF-8 the default (PEP 686); you can opt in earlier with `-X utf8` or `PYTHONUTF8=1`. Until then, be explicit:

```python
open("data.txt", encoding="utf-8")
```

### Useful encodings and options

| Encoding | Notes |
|---|---|
| `utf-8` | the standard for the web and APIs |
| `utf-8-sig` | UTF-8 with a BOM; use this to read files saved by Excel/Notepad, and to write CSV that Excel opens correctly |
| `latin-1` / `cp1252` | legacy Western European; `latin-1` never fails to decode (every byte maps to a char) |
| `utf-16` | Windows-ish; includes BOM |

```python
# Reading a file that contains undecodable bytes without crashing
with open("legacy.txt", encoding="utf-8", errors="replace") as f:
    text = f.read()   # bad bytes become U+FFFD
```

### Newline handling

In text mode, on reading, `\r\n` and `\r` are translated to `\n` ("universal newlines"). On writing, `\n` is translated to `os.linesep` unless you set `newline`. For byte-exact output use `newline="\n"` or binary mode.

### Detecting a mojibake bug

If you see `Ã©` where `é` should be, someone decoded UTF-8 bytes as Latin-1. The fix is to decode with the right encoding at the boundary where bytes enter your program, not to patch strings later.

---

## 4. Reading and Writing Patterns

### Reading

```python
from pathlib import Path

with open("data.txt", encoding="utf-8") as f:
    whole = f.read()          # entire file as one str (careful with big files)

with open("data.txt", encoding="utf-8") as f:
    first = f.readline()      # one line, including trailing "\n"
    rest = f.readlines()      # list of the remaining lines (loads everything)

with open("data.txt", encoding="utf-8") as f:
    for line in f:            # best: lazy, one line at a time
        print(line.rstrip("\n"))

text = Path("data.txt").read_text(encoding="utf-8")   # one-liner for small files
raw = Path("data.bin").read_bytes()
```

Iterating over the file object itself is the idiomatic, memory-efficient way to process text line by line.

### Writing

```python
with open("out.txt", "w", encoding="utf-8") as f:
    f.write("one\n")                       # returns number of characters written
    f.writelines(["two\n", "three\n"])     # does NOT add newlines for you
    print("four", file=f)                  # print adds the newline

Path("out.txt").write_text("replaced\n", encoding="utf-8")
```

### Appending a log line

```python
from datetime import datetime, timezone

def append_event(msg: str) -> None:
    ts = datetime.now(timezone.utc).isoformat()
    with open("events.log", "a", encoding="utf-8") as f:
        f.write(f"{ts} {msg}\n")
```

### Reading and writing in the same session

```python
with open("counter.txt", "r+", encoding="utf-8") as f:
    n = int(f.read() or 0)
    f.seek(0)
    f.truncate()          # discard old content
    f.write(str(n + 1))
```

This is **not** safe under concurrency (two processes can read the same number). Use a database or a lock for shared counters.

### Atomic writes (do not corrupt files on a crash)

If your process dies halfway through `open(path, "w")`, you are left with a truncated file. For config and state files, write to a temp file in the same directory and then atomically replace:

```python
import os, tempfile
from pathlib import Path

def atomic_write_text(path: Path, data: str) -> None:
    path = Path(path)
    fd, tmp = tempfile.mkstemp(dir=path.parent, prefix=path.name, suffix=".tmp")
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as f:
            f.write(data)
            f.flush()
            os.fsync(f.fileno())      # force data to disk
        os.replace(tmp, path)         # atomic on POSIX and Windows
    except BaseException:
        os.unlink(tmp)
        raise
```

`os.replace` is atomic when source and destination are on the same filesystem, which is why the temp file is created in the destination directory.

### File locking

For multiple processes writing one file, use an OS lock (`fcntl.flock` on Unix, `msvcrt.locking` on Windows) or a library such as `filelock`. The simplest robust answer for web apps is: do not share mutable files between workers; use a database.

### Reading from stdin / writing to stdout

```python
import sys
for line in sys.stdin:
    sys.stdout.write(line.upper())
sys.stderr.write("done\n")
```

### In-memory files

`io.StringIO` and `io.BytesIO` behave like files but live in memory. They are handy for tests and for building a response body without touching disk:

```python
import io
buf = io.StringIO()
buf.write("hello\n")
print(repr(buf.getvalue()))   # 'hello\n'
```

---

## 5. pathlib in Depth

`pathlib` (since Python 3.4) represents paths as objects instead of strings. It is cross-platform and the recommended modern API.

### Building paths

```python
from pathlib import Path

base = Path("/srv/app")
cfg = base / "config" / "settings.toml"     # / operator joins
print(Path("a") / "b" / "c.txt")            # a/b/c.txt
print(Path.home(), Path.cwd())
here = Path(__file__).resolve().parent       # folder of the current script
```

Class hierarchy: `PurePath` (no I/O, can be used on any OS) and `Path` (does I/O). `Path()` becomes `PosixPath` or `WindowsPath` automatically.

### Path components

```python
p = Path("/data/reports/2025/summary.final.tar.gz")
p.name        # 'summary.final.tar.gz'
p.stem        # 'summary.final.tar'
p.suffix      # '.gz'
p.suffixes    # ['.final', '.tar', '.gz']
p.parent      # PosixPath('/data/reports/2025')
p.parents[1]  # PosixPath('/data/reports')
p.parts       # ('/', 'data', 'reports', '2025', 'summary.final.tar.gz')
p.anchor      # '/'
p.is_absolute()
```

Real output from a quick run: for `a.txt`, `suffix` is `.txt`, `stem` is `a`, and `with_suffix(".md").name` is `a.md`.

### Modifying paths (returns a new path, original unchanged)

```python
p.with_name("other.txt")
p.with_suffix(".csv")
p.with_stem("renamed")        # 3.9+
p.relative_to("/data")        # reports/2025/summary.final.tar.gz
p.is_relative_to("/data")     # 3.9+
```

### Querying the filesystem

```python
p.exists(); p.is_file(); p.is_dir(); p.is_symlink()
p.stat().st_size          # bytes
p.stat().st_mtime         # modified timestamp
p.resolve()               # absolute, symlinks resolved, ".." removed
p.expanduser()            # "~/x" -> "/home/you/x"
```

`Path("/a/b/../c").resolve()` returns `/a/c` (verified).

### Reading and writing shortcuts

```python
p.read_text(encoding="utf-8")
p.write_text("hi", encoding="utf-8")      # returns characters written
p.read_bytes(); p.write_bytes(b"...")
with p.open("a", encoding="utf-8") as f: ...
```

### Creating, moving, deleting

```python
d = Path("out/2025/01")
d.mkdir(parents=True, exist_ok=True)      # like mkdir -p
f = d / "x.txt"
f.touch()                                 # create empty file / update mtime
f.rename(d / "y.txt")                     # returns new Path (3.8+)
f.replace(d / "z.txt")                    # overwrite silently if destination exists
f.unlink(missing_ok=True)                 # delete file (missing_ok since 3.8)
d.rmdir()                                 # only if empty; use shutil.rmtree otherwise
```

### Listing and searching

```python
for child in Path(".").iterdir():         # direct children only, arbitrary order
    print(child.name)

list(Path("src").glob("*.py"))            # non-recursive
list(Path("src").rglob("*.py"))           # recursive (same as glob("**/*.py"))
sorted(Path("src").glob("test_*.py"))     # sort for deterministic order
```

Python 3.12 added `Path.walk()` (like `os.walk`) and `glob(..., case_sensitive=...)`; 3.13 added `Path.full_match()` and `Path.from_uri()`. These are unverified locally.

```python
# 3.12+
for dirpath, dirnames, filenames in Path("src").walk():
    print(dirpath, filenames)
```

### Why pathlib beats string paths

| Task | String way | pathlib way |
|---|---|---|
| join | `os.path.join(a, "b")` | `a / "b"` |
| extension | `os.path.splitext(p)[1]` | `p.suffix` |
| read | `open(p).read()` | `p.read_text(encoding="utf-8")` |
| make dirs | `os.makedirs(p, exist_ok=True)` | `p.mkdir(parents=True, exist_ok=True)` |
| list | `os.listdir(p)` | `p.iterdir()` |

Most APIs accept `os.PathLike`, so a `Path` can go straight into `open()`, `shutil`, `sqlite3.connect`, `subprocess`. Convert with `str(p)` or `os.fspath(p)` only when a library demands a string.

### Gotcha: absolute right operand wins

```python
Path("/base") / "/etc/passwd"   # PosixPath('/etc/passwd')  -- the base is discarded!
```

This matters for security (section 16): never join a base directory with an untrusted absolute path without validating.

---

## 6. os, os.path and shutil

`os` is the older, lower-level interface to the operating system. You still need it for environment variables, process info, `os.walk` (before 3.12), `os.replace`, `os.scandir` and permissions.

### Common os functions

```python
import os

os.getcwd()                       # current directory
os.chdir("/tmp")                  # change it (affects the whole process)
os.listdir(".")                   # names only
os.makedirs("a/b/c", exist_ok=True)
os.remove("file")                 # delete a file (same as os.unlink)
os.rmdir("empty_dir")
os.rename("old", "new")
os.replace("old", "new")          # overwrites destination atomically
os.cpu_count()
os.getpid()
os.name                           # 'posix' or 'nt'
os.sep, os.linesep
```

### Walking a tree

```python
for dirpath, dirnames, filenames in os.walk("project"):
    dirnames[:] = [d for d in dirnames if d != ".git"]   # prune in place
    for name in filenames:
        print(os.path.join(dirpath, name))
```

For large directories `os.scandir()` is faster than `listdir` because it returns `DirEntry` objects with cached file type information:

```python
with os.scandir(".") as it:
    for entry in it:
        if entry.is_file() and entry.name.endswith(".py"):
            print(entry.name, entry.stat().st_size)
```

### os.path

`os.path.join`, `split`, `splitext`, `basename`, `dirname`, `exists`, `isfile`, `isdir`, `abspath`, `getsize`, `expanduser`, `normpath`, `commonpath`. Everything here has a `pathlib` equivalent; you will mainly see it in older code.

### shutil: high-level file operations

| Function | Purpose |
|---|---|
| `shutil.copy(src, dst)` | copy file content and permission bits |
| `shutil.copy2(src, dst)` | also copy metadata (timestamps) |
| `shutil.copyfile(src, dst)` | content only, `dst` must be a file path |
| `shutil.copyfileobj(fsrc, fdst)` | copy between open file objects in chunks |
| `shutil.copytree(src, dst, dirs_exist_ok=True)` | recursive copy (`dirs_exist_ok` since 3.8) |
| `shutil.move(src, dst)` | move, works across filesystems |
| `shutil.rmtree(path)` | delete a directory tree (irreversible) |
| `shutil.make_archive(base, "zip", root_dir)` | create zip/tar archive of a directory |
| `shutil.unpack_archive(file, dest)` | extract an archive |
| `shutil.disk_usage(path)` | total, used, free bytes |
| `shutil.which("git")` | find an executable on `PATH` |

```python
import shutil

shutil.copytree("static", "build/static", dirs_exist_ok=True,
                ignore=shutil.ignore_patterns("*.pyc", "__pycache__"))
total, used, free = shutil.disk_usage("/")
print(f"free: {free // 2**30} GiB")
```

`shutil.rmtree` has no undo and no confirmation. Double check the path variable (never feed it user input directly).

---

## 7. Temporary Files and Directories

Use `tempfile` for scratch data. It picks a safe location, creates unique names and cleans up.

```python
import tempfile
from pathlib import Path

# Temporary directory, deleted with all contents on exit
with tempfile.TemporaryDirectory() as tmp:
    p = Path(tmp) / "work.txt"
    p.write_text("scratch", encoding="utf-8")
    print(p.exists())          # True
print(Path(tmp).exists())      # False

# Temporary file object
with tempfile.NamedTemporaryFile("w+", suffix=".json", delete=True, encoding="utf-8") as f:
    f.write("{}")
    f.flush()
    print(f.name)              # usable by other code while open (on POSIX)
```

| API | Notes |
|---|---|
| `TemporaryFile` | anonymous file, no name on POSIX; deleted on close |
| `NamedTemporaryFile` | has a path; on Windows it cannot be reopened by name while open unless `delete=False` (3.12 added `delete_on_close`) |
| `SpooledTemporaryFile(max_size=...)` | stays in memory until it exceeds `max_size`, then spills to disk; good for uploads |
| `TemporaryDirectory` | directory removed recursively on exit |
| `mkstemp()` / `mkdtemp()` | low level; you must delete them yourself |
| `tempfile.gettempdir()` | where temp data goes (`TMPDIR` env var overrides) |

Never build temp names by hand like `"/tmp/" + name`: predictable names enable symlink attacks and collisions between requests. `mkstemp` creates the file atomically with mode `0600`.

In tests, prefer pytest's `tmp_path` fixture.

---

## 8. CSV Files

CSV looks simple and is not: fields can contain commas, quotes and newlines. Never parse it with `line.split(",")`. Use the `csv` module.

### Reading

```python
import csv

with open("users.csv", newline="", encoding="utf-8") as f:   # newline="" is required
    reader = csv.reader(f)
    header = next(reader)
    for row in reader:             # row is a list of str
        print(row)

with open("users.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):  # row is a dict keyed by header
        print(row["name"], int(row["age"]))
```

All values are strings. Convert types yourself (or use Pydantic, see file 11).

### Writing

```python
rows = [{"id": 1, "name": 'Ann "AJ" Lee'}, {"id": 2, "name": "Bob, Jr."}]
with open("out.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=["id", "name"])
    w.writeheader()
    w.writerows(rows)
```

Verified output for one row with an awkward value:

```python
w.writerow({"a": 1, "b": 'x,"y"'})
# 'a,b\r\n1,"x,""y"""\r\n'
```

Notice the default line terminator `\r\n` (RFC 4180) and quote doubling. The `newline=""` argument prevents Python from translating those line endings a second time.

### Dialects and options

```python
csv.reader(f, delimiter=";", quotechar='"')           # European Excel style
csv.writer(f, quoting=csv.QUOTE_ALL)
csv.Sniffer().sniff(sample).delimiter                 # guess the delimiter
```

### CSV injection

A cell beginning with `=`, `+`, `-` or `@` is executed as a formula when opened in Excel. When exporting user-controlled text, prefix such cells with `'` or a space.

### Streaming a CSV download from a web endpoint

```python
import csv, io

def csv_lines(rows):
    buf = io.StringIO()
    w = csv.writer(buf)
    for row in rows:                 # rows may be a generator over DB results
        w.writerow(row)
        yield buf.getvalue()
        buf.seek(0); buf.truncate(0)
```

A framework streaming response (FastAPI `StreamingResponse`, Django `StreamingHttpResponse`) can consume this generator and keep memory flat.

For heavy analysis use `pandas.read_csv`, which is far faster and handles dtypes, but for web backends the stdlib is usually enough.

---

## 9. JSON and Custom Encoders

JSON is the lingua franca of web APIs. The `json` module maps types like this:

| Python | JSON |
|---|---|
| `dict` | object |
| `list`, `tuple` | array |
| `str` | string |
| `int`, `float` | number |
| `True` / `False` | `true` / `false` |
| `None` | `null` |

A round trip turns tuples into lists and non-string dict keys into strings.

### Functions

```python
import json

s = json.dumps({"name": "Ann", "tags": ["a", "b"]}, indent=2, sort_keys=True)
data = json.loads(s)                         # str/bytes -> Python

with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)             # to file object
with open("data.json", encoding="utf-8") as f:
    data = json.load(f)                      # from file object
```

Mnemonic: the **s** in `dumps`/`loads` stands for string.

### Useful options

```python
json.dumps(obj, indent=2)                    # pretty print
json.dumps(obj, separators=(",", ":"))       # compact, no spaces
json.dumps(obj, ensure_ascii=False)          # keep é as é
json.dumps(obj, sort_keys=True)              # stable output (good for hashing/diffs)
```

Verified:

```python
json.dumps({"é": 1})                      # '{"\\u00e9": 1}'
json.dumps({"é": 1}, ensure_ascii=False)  # '{"é": 1}'
```

### Gotchas

```python
json.dumps({1: "a", None: 2, True: 3})
# '{"1": 3, "null": 2}'   keys are stringified; True == 1 collides with 1 in the dict itself
```

- `json.dumps({"s": {1}})` raises `TypeError: Object of type set is not JSON serializable`.
- `datetime`, `Decimal`, `UUID`, `Path`, `Enum`, `bytes` and dataclasses are not serializable by default.
- `NaN` and `Infinity` are emitted by default, which is **not valid JSON** and breaks strict parsers. Use `allow_nan=False` to raise instead.
- Floats lose nothing but big integers can lose precision in JavaScript clients (above 2^53).
- `json.loads` raises `json.JSONDecodeError` (subclass of `ValueError`) with line and column.

### Custom encoders

Method 1: subclass `JSONEncoder` and override `default`, which is called only for objects JSON cannot handle.

```python
import json
from datetime import datetime, date
from decimal import Decimal
from uuid import UUID

class AppEncoder(json.JSONEncoder):
    def default(self, o):
        if isinstance(o, (datetime, date)):
            return o.isoformat()
        if isinstance(o, Decimal):
            return str(o)               # keep exactness; floats would round
        if isinstance(o, UUID):
            return str(o)
        return super().default(o)       # raises TypeError for unknown types

print(json.dumps({"t": datetime(2025, 1, 2, 3, 4), "p": Decimal("1.10")}, cls=AppEncoder))
# {"t": "2025-01-02T03:04:00", "p": "1.10"}   (verified)
```

Method 2: pass a `default` function:

```python
json.dumps(obj, default=str)    # quick and dirty: str() anything unknown
```

### Custom decoding

`object_hook` receives each decoded dict; `parse_float=Decimal` keeps money exact:

```python
from decimal import Decimal
data = json.loads('{"price": 19.99}', parse_float=Decimal)   # Decimal('19.99')

def revive(d):
    if "__date__" in d:
        return date.fromisoformat(d["__date__"])
    return d
json.loads(text, object_hook=revive)
```

### Dataclasses and Pydantic

```python
from dataclasses import dataclass, asdict

@dataclass
class User:
    id: int
    name: str

json.dumps(asdict(User(1, "Ann")))     # '{"id": 1, "name": "Ann"}'
```

Pydantic v2 models use `model.model_dump_json()` and `Model.model_validate_json(text)`, which are faster and validate while parsing (file 11).

### JSON Lines (NDJSON)

One JSON object per line; ideal for logs and streaming large datasets because each line is independent:

```python
with open("events.jsonl", "a", encoding="utf-8") as f:
    f.write(json.dumps({"event": "login", "user": 7}) + "\n")

with open("events.jsonl", encoding="utf-8") as f:
    for line in f:
        record = json.loads(line)
```

### Never use `eval` to parse JSON

`eval` runs arbitrary code. Use `json.loads` (or `ast.literal_eval` for Python literals).

---

## 10. pickle and Why It Is Unsafe

`pickle` serializes almost any Python object (functions by reference, classes, nested structures, cycles) to bytes.

```python
import pickle

blob = pickle.dumps({"a": [1, 2], "b": (3, 4)})
print(pickle.loads(blob))            # {'a': [1, 2], 'b': (3, 4)}  (tuples preserved, unlike JSON)

with open("state.pkl", "wb") as f:
    pickle.dump(obj, f, protocol=pickle.HIGHEST_PROTOCOL)
with open("state.pkl", "rb") as f:
    obj = pickle.load(f)
```

### The security problem

Unpickling **executes code**. A pickle can instruct the loader to call any importable callable, such as `os.system`, via `__reduce__`:

```python
import pickle, os

class Evil:
    def __reduce__(self):
        return (os.system, ("echo pwned",))

payload = pickle.dumps(Evil())
# pickle.loads(payload)  -> runs "echo pwned". Do NOT run this on untrusted data.
```

Rules:

- **Never** unpickle data from users, the network, a shared cache anyone can write to, or a file you did not create.
- Signing with HMAC (section on hmac in file 13) only helps when the key stays secret and you verify before loading.
- Pickle is Python-specific and version-sensitive: it is a poor storage format. Prefer JSON, MessagePack, Protocol Buffers or a database.
- Legitimate uses: `multiprocessing` internals, caching your own computed objects on a private disk, ML model files (and even those carry risk; prefer formats like `safetensors`).
- `pickle.Unpickler.find_class` can be overridden to allow-list classes, but this is hard to get right.

### Related: `shelve`, `marshal`

`shelve` is a persistent dict built on pickle (same risks). `marshal` is internal to `.pyc` files; do not use it for data.

---

## 11. YAML and TOML (tomllib)

### TOML: the standard for Python configuration

TOML is a typed, readable config format used by `pyproject.toml`. Python 3.11 added `tomllib` to the standard library for **reading** only. It requires a file opened in **binary** mode:

```toml
# config.toml
title = "My API"
debug = false

[database]
host = "localhost"
port = 5432
pool_size = 10

[[servers]]
name = "alpha"
ip = "10.0.0.1"

[[servers]]
name = "beta"
ip = "10.0.0.2"
```

```python
import tomllib                       # 3.11+ (unverified locally; this machine runs 3.9)

with open("config.toml", "rb") as f:   # note "rb"
    cfg = tomllib.load(f)

cfg["database"]["port"]      # 5432 (int, types preserved)
cfg["servers"][1]["name"]    # 'beta'
tomllib.loads('a = 1')       # {'a': 1}  parse a str
```

For older Pythons install `tomli` (same API). To **write** TOML use the third-party `tomli-w` (`tomli_w.dumps(dict)`).

### YAML

YAML is popular for Docker Compose, Kubernetes, GitHub Actions and app configs. It is not in the standard library; install PyYAML (`pip install pyyaml`):

```yaml
# config.yaml
app:
  name: demo
  debug: true
  hosts: [a.example.com, b.example.com]
```

```python
import yaml

with open("config.yaml", encoding="utf-8") as f:
    cfg = yaml.safe_load(f)          # ALWAYS safe_load

print(yaml.safe_dump(cfg, sort_keys=False))
```

Safety: `yaml.load(f)` with the full loader can construct arbitrary Python objects (code execution). Use `yaml.safe_load` for any file that is not fully trusted, which in practice means always.

YAML gotchas (the "Norway problem"): in YAML 1.1, `no`, `off`, `yes`, `on` parse as booleans and `NO` (the country code) becomes `False`. Quote ambiguous strings. Also, `1.10` is a float and loses its trailing zero, and tabs are illegal for indentation.

| Format | Stdlib | Comments | Types | Best for |
|---|---|---|---|---|
| JSON | yes | no | few | APIs, machine data |
| TOML | read (3.11+) | yes | rich (dates, ints) | app/tool config |
| YAML | no | yes | rich, ambiguous | infra, human-edited config |
| INI | yes (`configparser`) | yes | all strings | simple legacy config |
| `.env` | no | yes | all strings | secrets, per-environment values |

---

## 12. configparser and INI Files

INI files group `key = value` pairs under `[sections]`. All values are strings; `configparser` offers typed getters.

```ini
; settings.ini
[db]
host = localhost
port = 5432
debug = yes

[paths]
base = /srv/app
logs = %(base)s/logs
```

```python
import configparser

cfg = configparser.ConfigParser()
cfg.read("settings.ini", encoding="utf-8")        # silently ignores missing files; returns list read

db = cfg["db"]
db["host"]                       # 'localhost'
db.getint("port")                # 5432
db.getboolean("debug")           # True  (yes/true/on/1)
db.getfloat("timeout", fallback=3.0)
cfg.get("paths", "logs")         # '/srv/app/logs' (basic %(base)s interpolation)
```

Verified with `read_string("[db]\nport=5432\ndebug=yes\n")`: `getint` gave `5432` and `getboolean` gave `True`.

Writing back:

```python
cfg["db"]["port"] = "5433"       # values must be str
with open("settings.ini", "w", encoding="utf-8") as f:
    cfg.write(f)
```

Notes: option names are lowercased by default (`optionxform`), a literal `%` in a value must be written `%%` with default interpolation (or use `interpolation=None`), and a `[DEFAULT]` section provides fallbacks for all sections.

---

## 13. Environment Variables and .env Files

The twelve-factor approach puts configuration that varies by environment (database URLs, secrets, feature flags) in **environment variables**, not in code.

### Reading them

```python
import os

os.environ["HOME"]                       # KeyError if missing
os.environ.get("DEBUG", "false")         # default if missing
os.getenv("PORT", "8000")                # same as environ.get
```

Verified: `os.environ.get("NOPE", "default")` returns `'default'`.

Everything is a **string**. A classic bug is `if os.getenv("DEBUG"):`, which is truthy for the string `"false"`. Parse explicitly:

```python
def env_bool(name: str, default: bool = False) -> bool:
    val = os.getenv(name)
    if val is None:
        return default
    return val.strip().lower() in {"1", "true", "yes", "on"}

PORT = int(os.getenv("PORT", "8000"))
DATABASE_URL = os.environ["DATABASE_URL"]     # required: fail fast at startup
```

Setting variables only affects the current process and its children:

```python
os.environ["TZ"] = "UTC"
```

From a shell: `DEBUG=1 python app.py` (Unix) or `export DATABASE_URL=...`.

### .env files and python-dotenv

During development you keep variables in a `.env` file next to the project and load them at start:

```
# .env  (never commit this file)
DATABASE_URL=postgresql://app:secret@localhost:5432/app
SECRET_KEY=change-me
DEBUG=true
```

```python
# pip install python-dotenv
from dotenv import load_dotenv, dotenv_values, find_dotenv
import os

load_dotenv()                               # loads .env from cwd or parents into os.environ
load_dotenv(find_dotenv(), override=False)  # override=False: real env vars win (default)
print(os.environ["DATABASE_URL"])

values = dotenv_values(".env")              # dict, does not touch os.environ
```

Good practice:

- Add `.env` to `.gitignore`; commit a `.env.example` with fake values.
- In production set real environment variables (container orchestrator, platform secrets manager) and do not ship a `.env`.
- Keep different files per environment (`.env.dev`, `.env.test`) or pass `dotenv_path`.
- Validate configuration once at startup, ideally with `pydantic-settings` (file 11), which reads environment variables and `.env`, converts types and fails with a clear message.
- Never log secrets, never put them in URLs of error pages, rotate them if leaked (git history keeps them forever).

---

## 14. zip, gzip and tarfile

| Module | Handles | Notes |
|---|---|---|
| `gzip` | one compressed stream (`.gz`) | no file container; compresses a single file |
| `zipfile` | archive with many files (`.zip`) | random access, per-file compression |
| `tarfile` | archive (`.tar`, `.tar.gz`, `.tar.bz2`, `.tar.xz`) | Unix standard |
| `bz2`, `lzma` | other compressors | `lzma` compresses better but slower |

### gzip

```python
import gzip, shutil

with gzip.open("log.txt.gz", "wt", encoding="utf-8") as f:   # "wt" = text mode
    f.write("hello" * 3)

with gzip.open("log.txt.gz", "rt", encoding="utf-8") as f:
    print(f.read())                                            # hellohellohello

# compress an existing file without loading it in memory
with open("big.log", "rb") as src, gzip.open("big.log.gz", "wb") as dst:
    shutil.copyfileobj(src, dst)

blob = gzip.compress(b"payload")
gzip.decompress(blob)
```

### zipfile

```python
import zipfile
from pathlib import Path

with zipfile.ZipFile("bundle.zip", "w", compression=zipfile.ZIP_DEFLATED) as z:
    z.write("a.txt", arcname="docs/a.txt")      # arcname is the path inside the zip
    z.writestr("hello.txt", "text from memory")

with zipfile.ZipFile("bundle.zip") as z:
    print(z.namelist())                          # ['docs/a.txt', 'hello.txt']
    for info in z.infolist():
        print(info.filename, info.file_size, info.compress_size)
    with z.open("hello.txt") as f:               # stream one member
        print(f.read().decode())
    z.extractall("out")                          # DANGEROUS with untrusted zips, see below
```

### Zip safety (zip slip and zip bombs)

- **Zip slip**: a member named `../../etc/cron.d/x` can escape the target directory. `ZipFile.extract` sanitizes some cases, but do your own check for untrusted archives: resolve the destination and confirm it is inside the target.
- **Zip bomb**: a small archive that expands to terabytes. Check `info.file_size` totals and member counts before extracting, and cap decompressed bytes when streaming.
- `tarfile.extractall` on untrusted data was historically unsafe. Python 3.12 added the `filter` argument (`filter="data"`) and 3.14 makes `"data"` the default. Pass it explicitly:

```python
import tarfile
with tarfile.open("up.tar.gz") as t:
    t.extractall("dest", filter="data")     # 3.12+ (also backported to 3.8.17+, 3.9.17+)
```

### Making a download archive in memory

```python
import io, zipfile

def zip_bytes(files: dict[str, bytes]) -> bytes:
    buf = io.BytesIO()
    with zipfile.ZipFile(buf, "w", zipfile.ZIP_DEFLATED) as z:
        for name, data in files.items():
            z.writestr(name, data)
    return buf.getvalue()
```

Verified: writing `a.txt` into a zip and reading `namelist()` gave `['a.txt']`.

---

## 15. Streaming Large Files

Loading a 5 GB file with `.read()` or `.readlines()` exhausts memory. Stream instead: process a bounded chunk at a time.

### Line by line

```python
def count_errors(path: str) -> int:
    n = 0
    with open(path, encoding="utf-8", errors="replace") as f:
        for line in f:                 # one line in memory at a time
            if " ERROR " in line:
                n += 1
    return n
```

### Fixed-size chunks (binary)

```python
import hashlib

def sha256_of(path: str, chunk_size: int = 1024 * 1024) -> str:
    h = hashlib.sha256()
    with open(path, "rb") as f:
        while chunk := f.read(chunk_size):       # walrus operator, 3.8+
            h.update(chunk)
    return h.hexdigest()
```

The same loop pattern works for uploading, copying (`shutil.copyfileobj` does it for you) and hashing. `iter(lambda: f.read(8192), b"")` is the older idiom.

### Generators for pipelines

```python
def read_lines(path):
    with open(path, encoding="utf-8") as f:
        yield from f

def parse(lines):
    for line in lines:
        yield json.loads(line)

def only_errors(records):
    return (r for r in records if r.get("level") == "ERROR")

for rec in only_errors(parse(read_lines("app.jsonl"))):
    print(rec["msg"])                  # constant memory no matter the file size
```

### Random access

`mmap` maps a file into memory and lets you slice it like bytes without reading it all:

```python
import mmap
with open("big.bin", "rb") as f, mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ) as m:
    print(m[:16], m.find(b"MAGIC"))
```

### Streaming in web frameworks

Return a generator/file iterator instead of building the whole body: `StreamingResponse` / `FileResponse` (FastAPI/Starlette), `StreamingHttpResponse` / `FileResponse` (Django), `send_file` (Flask). Reading a file inside an `async def` handler blocks the event loop; use `aiofiles` or `asyncio.to_thread` (file 12).

---

## 16. File Uploads in Web Apps: Security Concerns

Uploads are one of the most attacked features. Treat every part of an upload as hostile: the filename, the content type, the size and the content.

### Threats and defenses

| Threat | Defense |
|---|---|
| Path traversal in filename (`../../app/settings.py`) | Never use the client filename as a path. Generate your own (`uuid4().hex + ext`) and keep the original only as metadata |
| Overwriting existing files | Unique generated names; open with `"xb"` |
| Huge files (DoS) | Enforce a size limit at the proxy (nginx `client_max_body_size`) and in code while streaming |
| Wrong type (script disguised as image) | Allow-list extensions, check magic bytes (`filetype`, `python-magic`), re-encode images with Pillow |
| `Content-Type` header lies | Never trust it; it is client supplied |
| Executable content served back (stored XSS via `.html`/`.svg`) | Store outside the web root, serve with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`, ideally from a different domain or object storage |
| Malware | Antivirus scanning (ClamAV) for user-to-user sharing |
| Zip bombs / archive traversal | See section 14 |
| Disk exhaustion | Quotas, cleanup jobs, object storage (S3) instead of local disk |
| Local disk in containers | Container filesystems are ephemeral and not shared between replicas; use S3-compatible storage |

### A defensive save function

```python
import os, uuid
from pathlib import Path

UPLOAD_DIR = Path("/srv/uploads").resolve()
ALLOWED = {".png", ".jpg", ".jpeg", ".pdf"}
MAX_BYTES = 5 * 1024 * 1024

def save_upload(original_name: str, stream) -> Path:
    ext = Path(original_name).suffix.lower()
    if ext not in ALLOWED:
        raise ValueError("file type not allowed")

    dest = (UPLOAD_DIR / f"{uuid.uuid4().hex}{ext}").resolve()
    if dest.parent != UPLOAD_DIR:                 # belt and braces
        raise ValueError("bad path")

    written = 0
    try:
        with open(dest, "xb") as out:
            while chunk := stream.read(64 * 1024):
                written += len(chunk)
                if written > MAX_BYTES:
                    raise ValueError("file too large")
                out.write(chunk)
    except BaseException:
        dest.unlink(missing_ok=True)              # do not leave partial files
        raise
    return dest
```

### Checking for path traversal

```python
base = Path("/srv/up").resolve()
target = (base / user_supplied).resolve()
try:
    target.relative_to(base)       # raises ValueError if target escapes base
except ValueError:
    raise PermissionError("path escapes upload directory")
# Python 3.9+: target.is_relative_to(base)
```

Verified: `(Path("/srv/up")/"../../etc/passwd").resolve().relative_to("/srv/up")` raises `ValueError`. Remember that `Path("/base") / "/etc/passwd"` discards the base (section 5), which is exactly why you must validate.

Frameworks help: Werkzeug's `secure_filename`, Django's `get_valid_filename` and storage backends, Starlette's `UploadFile` (which spools to a `SpooledTemporaryFile`). Still apply size and type checks yourself. Web file handling in FastAPI is covered in the web framework notes.

---

## 17. sqlite3: A Database in the Standard Library

SQLite is a serverless SQL database stored in a single file. It needs no installation, which makes it perfect for learning, tests, small apps, caches and desktop tools. Production web apps with many concurrent writers usually move to PostgreSQL, but the SQL you learn transfers.

### Connect, create, insert, query

```python
import sqlite3

con = sqlite3.connect("app.db")          # or ":memory:" for a throwaway database
con.row_factory = sqlite3.Row            # rows behave like dicts: row["name"]

con.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id    INTEGER PRIMARY KEY,
        name  TEXT NOT NULL,
        email TEXT UNIQUE NOT NULL
    )
""")

with con:                                 # transaction: commit on success, rollback on exception
    con.execute("INSERT INTO users (name, email) VALUES (?, ?)", ("Ann", "ann@example.com"))
    con.executemany("INSERT INTO users (name, email) VALUES (?, ?)",
                    [("Bob", "bob@example.com"), ("Cy", "cy@example.com")])

for row in con.execute("SELECT id, name FROM users WHERE id > ?", (1,)):
    print(dict(row))

one = con.execute("SELECT * FROM users WHERE email = ?", ("ann@example.com",)).fetchone()
many = con.execute("SELECT * FROM users").fetchall()
con.close()
```

Verified with an in-memory table: `[dict(r) for r in con.execute("select * from u where id>?",(0,))]` printed `[{'id': 1, 'name': 'a'}, {'id': 2, 'name': 'b'}]`.

### SQL injection and placeholders

**Never** build SQL with f-strings or `%`/`+`:

```python
# VULNERABLE
con.execute(f"SELECT * FROM users WHERE email = '{email}'")   # email = "' OR '1'='1"

# SAFE: the driver sends the value separately from the SQL text
con.execute("SELECT * FROM users WHERE email = ?", (email,))
con.execute("SELECT * FROM users WHERE email = :email", {"email": email})
```

Placeholders work for **values** only, not table or column names. If you must pick a column dynamically, validate it against an allow-list.

### Transactions and the context manager

`with con:` does **not** close the connection; it commits or rolls back. Close separately (or use `contextlib.closing(con)`). Python 3.12 added the `autocommit` attribute/parameter for stricter control; the default legacy behavior opens transactions implicitly before INSERT/UPDATE/DELETE.

### Useful features

| Feature | Example |
|---|---|
| Foreign keys (off by default!) | `con.execute("PRAGMA foreign_keys = ON")` |
| Write-ahead logging, better concurrency | `con.execute("PRAGMA journal_mode = WAL")` |
| Wait on locks instead of failing | `sqlite3.connect("app.db", timeout=10)` |
| Last inserted id | `cur.lastrowid` |
| Rows affected | `cur.rowcount` |
| Custom Python types | register adapters/converters; note the default datetime adapter is deprecated in 3.12, so store ISO strings or UTC timestamps yourself |
| Typing | SQLite is dynamically typed; a column's declared type is only an affinity hint |

### Threading and async

By default a connection can be used only from the thread that created it (`check_same_thread=True`). In web apps create one connection per request/thread (or use a pool), not one global shared connection. For asyncio use `aiosqlite`, or SQLAlchemy with an async driver.

### Where this leads

Raw SQL is fine for small scripts. For full applications you will use an ORM (SQLAlchemy, Django ORM) and a migration tool (Alembic), both covered in the database notes; they build on the exact concepts here: connections, transactions, parameters and rows.

---

## Quick Cheat Sheet

```python
# Files
with open(p, "r", encoding="utf-8") as f: ...      # modes: r w a x + b
for line in f: ...                                  # stream lines
while chunk := f.read(65536): ...                   # stream binary
Path(p).read_text(encoding="utf-8"); Path(p).write_text(s, encoding="utf-8")

# pathlib
p = Path("a") / "b.txt"; p.suffix; p.stem; p.parent; p.resolve()
p.mkdir(parents=True, exist_ok=True); p.unlink(missing_ok=True)
list(Path(".").rglob("*.py"))

# os / shutil
os.environ.get("X", "default"); os.replace(a, b); os.walk(d)
shutil.copy2(a, b); shutil.copytree(a, b, dirs_exist_ok=True); shutil.rmtree(d)

# temp
with tempfile.TemporaryDirectory() as d: ...

# csv (newline="" always)
csv.DictReader(f); csv.DictWriter(f, fieldnames=[...])

# json
json.dumps(o, indent=2, ensure_ascii=False, cls=Enc); json.loads(s)
json.dump(o, f); json.load(f)

# config
tomllib.load(open(p, "rb"))      # 3.11+
yaml.safe_load(f)                # never yaml.load
configparser.ConfigParser().read(p)
load_dotenv()                    # python-dotenv

# archives
gzip.open(p, "rt"); zipfile.ZipFile(p).extractall(d)   # validate first

# sqlite3
con = sqlite3.connect(p); with con: con.execute("... ?", (v,))
```

| Rule | Why |
|---|---|
| always `with` | guaranteed close/flush |
| always `encoding="utf-8"` | portable behavior |
| `newline=""` for csv | avoid double newline translation |
| never unpickle untrusted data | code execution |
| `yaml.safe_load`, `filter="data"` for tar | avoid object/path attacks |
| parameterize SQL | prevent injection |
| never trust upload filenames | path traversal |
| stream, do not `.read()` huge files | memory |
| env vars are strings | parse bool/int explicitly |

---

## Practice Questions

**1. What is the difference between `"w"`, `"a"` and `"x"` modes?**

<details><summary>Answer</summary>

`"w"` creates the file or truncates an existing one to zero length. `"a"` creates it if missing and appends to the end without removing existing content. `"x"` creates it only if it does not exist and raises `FileExistsError` otherwise, which makes it the safe choice when you must never overwrite.
</details>

**2. Why should you pass `encoding="utf-8"` to `open()` in text mode?**

<details><summary>Answer</summary>

Without it Python uses the locale's default encoding, which differs between machines (for example `cp1252` on many Windows setups). The same program can then read or write different bytes, or raise `UnicodeDecodeError`, depending on where it runs. Passing the encoding explicitly makes behavior portable. (UTF-8 as the default is planned for Python 3.15 per PEP 686.)
</details>

**3. Why does the csv module require `newline=""` when opening files?**

<details><summary>Answer</summary>

The csv module handles line endings itself, including newlines embedded inside quoted fields and the `\r\n` terminator it writes. If the file object also performs newline translation, you get doubled `\r\r\n` line endings or corrupted embedded newlines. `newline=""` turns off the file object's translation so csv sees the raw line endings.
</details>

**4. What does `Path("/srv/uploads") / "/etc/passwd"` evaluate to, and why does it matter for security?**

<details><summary>Answer</summary>

It evaluates to `PosixPath('/etc/passwd')`: when the right operand is absolute, it replaces everything on its left. If you join a trusted base directory with an untrusted name without validation, an attacker can point outside the base. Resolve the final path and check it with `relative_to(base)` or `is_relative_to(base)`, or better, never use user-supplied names as paths at all.
</details>

**5. Why is `pickle.load` on a user-uploaded file dangerous, and what should you use instead?**

<details><summary>Answer</summary>

A pickle stream can specify arbitrary callables to invoke during loading (via `__reduce__`), so loading it can execute any code the process is allowed to run. Use a data-only format such as JSON (optionally validated with Pydantic), MessagePack or Protocol Buffers for untrusted or cross-system data.
</details>

**6. How do you write a JSON-serializable representation of a `datetime` and a `Decimal`?**

<details><summary>Answer</summary>

Subclass `json.JSONEncoder` and override `default` to return `o.isoformat()` for datetimes and `str(o)` for `Decimal` (to preserve exact precision), calling `super().default(o)` for everything else; then use `json.dumps(obj, cls=MyEncoder)`. Alternatively pass `default=` a function. To read decimals back exactly use `json.loads(text, parse_float=Decimal)`.
</details>

**7. How do you hash a 10 GB file without loading it into memory?**

<details><summary>Answer</summary>

Open it in binary mode and feed fixed-size chunks to the hash object:

```python
h = hashlib.sha256()
with open(path, "rb") as f:
    while chunk := f.read(1024 * 1024):
        h.update(chunk)
print(h.hexdigest())
```

Memory stays at roughly one chunk regardless of file size.
</details>

**8. Why does `os.replace` on a temp file give you atomic file updates, and why must the temp file be in the same directory?**

<details><summary>Answer</summary>

`os.replace(src, dst)` is a single atomic rename operation on POSIX and Windows: readers see either the complete old file or the complete new file, never a half-written one. Atomic rename is only guaranteed within one filesystem; a temp file in `/tmp` may be on a different filesystem than the target, making the operation a non-atomic copy. Creating the temp file in the destination directory avoids that.
</details>

**9. What is wrong with `con.execute(f"SELECT * FROM users WHERE name = '{name}'")` and how do you fix it?**

<details><summary>Answer</summary>

It builds SQL from user input, enabling SQL injection (for example `name = "x' OR '1'='1"` returns all rows, and worse payloads can modify data). Use placeholders so the driver passes the value separately: `con.execute("SELECT * FROM users WHERE name = ?", (name,))`. Placeholders cannot substitute identifiers like column names; validate those against an allow-list.
</details>

**10. An environment variable `DEBUG=false` is set, yet `if os.getenv("DEBUG"):` runs the debug branch. Why, and what is the fix?**

<details><summary>Answer</summary>

Environment variables are always strings, and the non-empty string `"false"` is truthy. Parse explicitly, for example `os.getenv("DEBUG", "").strip().lower() in {"1", "true", "yes", "on"}`, or use `pydantic-settings`, which converts to `bool` for you and validates at startup.
</details>
