# Python Data, Scripting and Automation

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Scripts That Are Safe to Run Repeatedly](#1-scripts-that-are-safe-to-run-repeatedly)
2. [File Tasks with pathlib and shutil](#2-file-tasks-with-pathlib-and-shutil)
3. [Running Other Programs with subprocess](#3-running-other-programs-with-subprocess)
4. [Command-Line Tools with argparse](#4-command-line-tools-with-argparse)
5. [click, typer and rich](#5-click-typer-and-rich)
6. [Web Scraping: Fetching and Parsing](#6-web-scraping-fetching-and-parsing)
7. [Dynamic Pages with Playwright, robots.txt and Ethics](#7-dynamic-pages-with-playwright-robotstxt-and-ethics)
8. [CSV and Excel Files](#8-csv-and-excel-files)
9. [NumPy Essentials](#9-numpy-essentials)
10. [pandas Basics: Series, DataFrame and Selecting](#10-pandas-basics-series-dataframe-and-selecting)
11. [pandas Cleaning, groupby and merge](#11-pandas-cleaning-groupby-and-merge)
12. [pandas I/O and Performance](#12-pandas-io-and-performance)
13. [Simple Plotting with matplotlib](#13-simple-plotting-with-matplotlib)
14. [Working with PDFs and Images](#14-working-with-pdfs-and-images)
15. [Sending Emails](#15-sending-emails)
16. [Scheduling Jobs](#16-scheduling-jobs)
17. [Data Validation and ETL Pipelines](#17-data-validation-and-etl-pipelines)
18. [Jupyter Basics](#18-jupyter-basics)
19. [Using pandas Results in a Web API](#19-using-pandas-results-in-a-web-api)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

Verification note: examples were run on CPython 3.9.6 with pandas 2.3.3, NumPy 2.0.2, openpyxl, BeautifulSoup4 + lxml, Pillow, matplotlib (Agg backend), Typer 0.23, Click, Rich, pypdf, schedule, FastAPI 0.128. Quoted outputs are real. **Unverified locally**: anything that needs network access (requests/httpx calls, SMTP sending), Playwright, APScheduler, cron/systemd, reportlab (it refuses Python 3.9), Jupyter, and 3.10+ syntax.

---

## 1. Scripts That Are Safe to Run Repeatedly

Automation scripts run unattended, so they must be predictable. A solid skeleton:

```python
#!/usr/bin/env python3
"""Archive old log files."""
import logging
import sys
from pathlib import Path

log = logging.getLogger(__name__)


def main(argv: list[str] | None = None) -> int:
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
    try:
        run()
    except Exception:
        log.exception("job failed")
        return 1
    return 0


def run() -> None:
    log.info("working")


if __name__ == "__main__":
    sys.exit(main())
```

(`list[str] | None` needs Python 3.10+; use `Optional[list[str]]` on 3.9.)

Principles:

- **Idempotent**: running twice gives the same result as once (check before creating, use upserts, write to a temp file then rename).
- **Dry-run flag** (`--dry-run`) that prints what would change.
- **Log, do not print**, and return a non-zero exit code on failure so cron, CI and shell `&&` chains notice.
- **No hard-coded secrets or paths**: read from environment variables or arguments (`os.environ["API_KEY"]`).
- **`if __name__ == "__main__":`** so the file can be imported and tested.
- Make the first line a shebang and `chmod +x` for direct execution, or run `python -m package.module`.
- Use a virtual environment and a pinned `requirements.txt` so the cron job keeps working after upgrades.

---

## 2. File Tasks with pathlib and shutil

`pathlib.Path` is the modern API for paths; `shutil` does high-level copy/move/delete/archive.

```python
from pathlib import Path
p = Path("data") / "2025" / "report.csv"      # / joins paths portably
p.parent.mkdir(parents=True, exist_ok=True)   # like mkdir -p
p.write_text("a,b\n1,2\n", encoding="utf-8")
print(p.name, p.stem, p.suffix, p.exists(), p.stat().st_size)
```

| Task | Code |
|------|------|
| List files | `Path(".").iterdir()`, `.glob("*.csv")`, `.rglob("*.py")` (recursive) |
| Read/write | `read_text()`, `write_text()`, `read_bytes()`, `open()` |
| Copy file / tree | `shutil.copy2(src, dst)`, `shutil.copytree(src, dst)` |
| Move / rename | `shutil.move(src, dst)`, `p.rename(new)` |
| Delete | `p.unlink(missing_ok=True)`, `shutil.rmtree(dir)` (dangerous) |
| Zip | `shutil.make_archive("backup", "zip", root_dir)` |
| Disk space | `shutil.disk_usage("/")` |
| Temp files | `tempfile.TemporaryDirectory()`, `NamedTemporaryFile` |

A realistic task: sort a downloads folder by extension. Real output:

```python
import shutil
from pathlib import Path

def organize(folder: Path) -> list[str]:
    moved = []
    for f in folder.iterdir():
        if f.is_file() and f.suffix:
            dest = folder / f.suffix.lower().lstrip(".")
            dest.mkdir(exist_ok=True)
            shutil.move(str(f), dest / f.name)
            moved.append(f.name)
    return moved
```

Starting with `a.jpg b.png c.txt d.JPG e`, it moved `['a.jpg', 'b.png', 'c.txt', 'd.JPG']` and the tree became `e, jpg/a.jpg, jpg/d.JPG, png/b.png, txt/c.txt`. The extension-less file `e` stays.

Gotchas:

- `shutil.move` onto an existing file name may overwrite (platform dependent). Check first.
- Do not iterate a directory while moving files into subdirectories of the same directory without materializing `list(folder.iterdir())`.
- `shutil.rmtree` has no undo: print or log the path, support `--dry-run`, and never build paths from untrusted input (path traversal: check `resolved.is_relative_to(base)`, 3.9+).
- Always pass `encoding="utf-8"` explicitly; the default depends on the OS.
- Atomic writes: write to `file.tmp` then `os.replace("file.tmp", "file")` so readers never see a half-written file.
- Watching for changes: the third-party `watchdog` package.

---

## 3. Running Other Programs with subprocess

`subprocess.run` is the one function you need for most cases. Real output:

```python
import subprocess, sys

r = subprocess.run(
    [sys.executable, "-c", "print('hi'); import sys; sys.exit(3)"],
    capture_output=True, text=True,
)
print(r.returncode, r.stdout.strip())     # 3 hi

try:
    subprocess.run([sys.executable, "-c", "import sys; sys.exit(2)"], check=True)
except subprocess.CalledProcessError as e:
    print("failed", e.returncode)          # failed 2
```

Rules:

- Pass a **list** of arguments, not a string with `shell=True`. With `shell=True` and user-influenced text you get shell injection (`; rm -rf ~`). If you must use a shell, quote with `shlex.quote`.
- `check=True` raises on non-zero exit; `timeout=30` kills runaway commands (`subprocess.TimeoutExpired`).
- `capture_output=True, text=True` gives `.stdout` / `.stderr` as strings.
- `cwd=`, `env={**os.environ, "KEY": "v"}` control the working directory and environment.
- For streaming output or pipes use `subprocess.Popen`; read with `for line in proc.stdout`.
- Find programs with `shutil.which("git")` (returns `None` if missing).
- Avoid `os.system` and `os.popen`.

```python
import shutil, subprocess

def git_branch() -> str:
    if shutil.which("git") is None:
        raise RuntimeError("git not installed")
    out = subprocess.run(["git", "rev-parse", "--abbrev-ref", "HEAD"],
                         capture_output=True, text=True, check=True, timeout=10)
    return out.stdout.strip()
```

---

## 4. Command-Line Tools with argparse

`argparse` is in the standard library, with no dependencies. Real output of parsing `["x", "-n", "3", "-v"]`:

```python
import argparse

p = argparse.ArgumentParser(prog="tool", description="Process a path")
p.add_argument("path")                                   # positional, required
p.add_argument("-n", "--count", type=int, default=1)     # option with a value
p.add_argument("-v", "--verbose", action="store_true")   # flag
args = p.parse_args(["x", "-n", "3", "-v"])
print(args)    # Namespace(path='x', count=3, verbose=True)
```

Useful features: `choices=[...]`, `nargs="+"`, `required=True`, `type=Path`, `help=`, `default=`, mutually exclusive groups, and subcommands:

```python
parser = argparse.ArgumentParser(prog="tool")
sub = parser.add_subparsers(dest="cmd", required=True)
imp = sub.add_parser("import", help="Import a file")
imp.add_argument("file", type=argparse.FileType("r"))
exp = sub.add_parser("export")
exp.add_argument("--format", choices=["csv", "json"], default="csv")
```

`--help` is generated automatically and bad input prints usage and exits with code 2. Read from stdin when the file is `-` by using `argparse.FileType`.

---

## 5. click, typer and rich

`argparse` is verbose. Two popular third-party alternatives:

### click (decorator based)

```python
import click

@click.group()
def cli(): ...

@cli.command()
@click.argument("name")
@click.option("--shout/--no-shout", default=False)
@click.option("--times", "-n", default=1, type=click.IntRange(1, 5))
def hello(name, shout, times):
    for _ in range(times):
        click.echo(name.upper() if shout else name)

if __name__ == "__main__":
    cli()
```

Real runs: `hello bob --shout -n 2` prints `BOB` twice; `hello bob -n 9` prints `Error: Invalid value for '--times' / '-n': 9 is not in the range 1<=x<=5.`

### typer (type-hint based, built on click)

Typer, from the FastAPI author, derives the interface from function signatures and type hints (the same `inspect.signature` idea FastAPI uses). Real example with **rich** output:

```python
import csv
from pathlib import Path
from typing import Optional

import typer
from rich.console import Console
from rich.table import Table

app = typer.Typer(help="Sales report tool")
console = Console()


@app.command()
def summary(
    path: Path = typer.Argument(..., exists=True, readable=True, help="CSV file"),
    top: int = typer.Option(5, "--top", "-t", min=1, help="Rows to show"),
):
    """Print total quantity per product."""
    totals = {}
    with path.open(newline="") as fh:
        for row in csv.DictReader(fh):
            totals[row["product"]] = totals.get(row["product"], 0) + int(row["qty"])
    table = Table("product", "qty")
    for product, qty in sorted(totals.items(), key=lambda kv: -kv[1])[:top]:
        table.add_row(product, str(qty))
    console.print(table)


@app.command()
def version():
    typer.echo("1.0.0")


if __name__ == "__main__":
    app()
```

With a CSV of `pen,3 / ink,10 / pen,4`, `python cli.py summary s.csv` printed:

```
┏━━━━━━━━━┳━━━━━┓
┃ product ┃ qty ┃
┡━━━━━━━━━╇━━━━━┩
│ ink     │ 10  │
│ pen     │ 7   │
└─────────┴─────┘
```

and a missing file gave a boxed error `Invalid value for 'PATH': Path 'nope.csv' does not exist.` with exit code 2. `--help` and shell completion come free. Make it installable with a `[project.scripts]` entry in `pyproject.toml` (`mytool = "mypkg.cli:app"`).

### rich

`rich` prints colored text, tables, progress bars, tracebacks and syntax-highlighted code:

```python
from rich.progress import track
from rich import print as rprint

for item in track(range(100), description="Processing"):
    ...
rprint("[bold green]done[/bold green]")
```

Test CLIs without a subprocess using `typer.testing.CliRunner` / `click.testing.CliRunner`:

```python
from typer.testing import CliRunner
result = CliRunner().invoke(app, ["summary", "s.csv"])
assert result.exit_code == 0 and "ink" in result.stdout
```

| Choose | When |
|--------|------|
| `argparse` | No dependencies allowed, small script |
| `click` | Complex command trees, plugins |
| `typer` | You already use type hints; fastest to write |

---

## 6. Web Scraping: Fetching and Parsing

Scraping = fetch HTML, then extract data. These examples need network access, so the fetch code is **unverified locally**; the parsing code was run on a string.

### Fetching with requests or httpx

```python
import httpx

headers = {"User-Agent": "my-research-bot/1.0 (contact: me@example.com)"}
with httpx.Client(headers=headers, timeout=10.0, follow_redirects=True) as client:
    resp = client.get("https://example.com/products")
    resp.raise_for_status()          # turn 4xx/5xx into exceptions
    html = resp.text
```

`requests` has the same shape (`requests.get(url, headers=..., timeout=10)`). **Always set a timeout** (neither has one by default), reuse a `Session`/`Client` for connection pooling, and add retries with backoff for 429/5xx. `httpx` also offers `AsyncClient` for concurrent scraping with `asyncio.gather` plus a semaphore to limit concurrency.

### Parsing with BeautifulSoup and lxml

Real output on an HTML string:

```python
from bs4 import BeautifulSoup

html = ('<ul><li class="p"><a href="/a">A</a><span class="price">$1.50</span></li>'
        '<li class="p"><a href="/b">B</a><span class="price">$2.00</span></li></ul>')
soup = BeautifulSoup(html, "lxml")
rows = [(li.a.text, li.a["href"], li.select_one(".price").text) for li in soup.select("li.p")]
print(rows)    # [('A', '/a', '$1.50'), ('B', '/b', '$2.00')]
```

`select` / `select_one` take CSS selectors; `find` / `find_all` take tag and attribute filters; `.get_text(strip=True)` extracts text. XPath with lxml directly (faster):

```python
from lxml import html as lh
tree = lh.fromstring(html)
print(tree.xpath("//a/@href"))     # ['/a', '/b']
```

Practical tips:

- Prefer an official **API** or a data download over scraping HTML. Check the page for embedded JSON (`<script type="application/ld+json">`) or the XHR calls in the browser dev tools Network tab and call those directly.
- Resolve relative links with `urllib.parse.urljoin(base, href)`.
- Parsers differ on broken HTML; `lxml` is fast, `html.parser` needs no install.
- Selectors break when the site changes. Write the extraction in one function, add a test with saved HTML, and fail loudly when nothing matches.
- Scrapy is a full framework for large crawls (queueing, throttling, pipelines).

---

## 7. Dynamic Pages with Playwright, robots.txt and Ethics

If the data is rendered by JavaScript, `requests` sees an empty shell. **Playwright** drives a real browser (unverified locally):

```python
# pip install playwright && playwright install chromium
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    page.goto("https://example.com/app", wait_until="networkidle")
    page.wait_for_selector(".item")
    titles = page.locator(".item h2").all_inner_texts()
    browser.close()
print(titles)
```

It is slow and heavy compared to HTTP calls, so use it only when needed. Selenium is the older alternative. Playwright is also good for end-to-end tests of your own app.

### robots.txt, terms and ethics

The standard library parses robots.txt. Real output:

```python
from urllib.robotparser import RobotFileParser

rp = RobotFileParser()
rp.parse("User-agent: *\nDisallow: /private\nCrawl-delay: 2".splitlines())
print(rp.can_fetch("mybot", "https://x.com/private/a"))   # False
print(rp.can_fetch("mybot", "https://x.com/ok"))          # True
print(rp.crawl_delay("mybot"))                            # 2
```

For a live site use `rp.set_url("https://site/robots.txt"); rp.read()`. Good-citizen checklist:

- Respect `robots.txt`, the site's Terms of Service, and copyright. robots.txt is not law, but ignoring it can get you blocked or sued.
- Identify yourself with an honest User-Agent and contact address.
- Rate-limit (sleep between requests, honor `Crawl-delay` and `Retry-After`), cache responses, do not hammer.
- Do not bypass logins, paywalls, CAPTCHAs or bot protection.
- Be careful with personal data (privacy and data-protection laws such as GDPR apply to scraped personal data).
- Scraped content is data, not instructions: never `eval` it, and escape it when rendering it in your own pages.

---

## 8. CSV and Excel Files

### csv module

Always open with `newline=""`. Real output:

```python
import csv

with open("s.csv", "w", newline="") as fh:
    w = csv.DictWriter(fh, fieldnames=["name", "amount"])
    w.writeheader()
    w.writerow({"name": "a", "amount": "10.5"})
    w.writerow({"name": "b, c", "amount": "3"})     # comma inside a value is quoted automatically

with open("s.csv", newline="") as fh:
    print(list(csv.DictReader(fh)))
# [{'name': 'a', 'amount': '10.5'}, {'name': 'b, c', 'amount': '3'}]
```

The file contains `name,amount`, `a,10.5`, `"b, c",3` (with `\r\n` line endings by default). Note that **everything read is a string**; convert types yourself (or use pandas). Never build CSV by `",".join(...)`: quoting and escaping will break. Beware of CSV injection when users export spreadsheets: a cell starting with `=`, `+`, `-` or `@` can run as a formula in Excel, so prefix such text with `'` when exporting user-supplied values.

### Excel with openpyxl

openpyxl reads and writes `.xlsx`. Real output:

```python
from openpyxl import Workbook, load_workbook

wb = Workbook()
ws = wb.active
ws.title = "Sales"
ws.append(["item", "qty", "price"])
ws.append(["pen", 3, 1.5])
ws.append(["ink", 2, 4.0])
ws["D1"] = "total"
ws["D2"] = "=B2*C2"
ws["D3"] = "=B3*C3"
wb.save("x.xlsx")

wb2 = load_workbook("x.xlsx")
print([[c.value for c in row] for row in wb2["Sales"].iter_rows()])
# [['item', 'qty', 'price', 'total'], ['pen', 3, 1.5, '=B2*C2'], ['ink', 2, 4, '=B3*C3']]

wb3 = load_workbook("x.xlsx", data_only=True)
print(wb3["Sales"]["D2"].value)    # None
```

The last line is the classic gotcha: formulas are stored as text and **openpyxl does not calculate them**. `data_only=True` returns the value Excel last cached, which is `None` for a file that was only ever written by openpyxl (it has no cached values until opened and saved in Excel/LibreOffice). Compute values in Python and write numbers if you need them immediately.

Other points: style cells with `openpyxl.styles` (`Font`, `PatternFill`, `Alignment`), set column widths with `ws.column_dimensions["A"].width = 20`, use `load_workbook(..., read_only=True)` for large files and `Workbook(write_only=True)` to write large files with low memory. `.xls` (old format) needs `xlrd`/other tools. `pandas.read_excel` / `DataFrame.to_excel` wrap openpyxl.

---

## 9. NumPy Essentials

NumPy provides the `ndarray`: a fixed-type, contiguous N-dimensional array with fast vectorized operations in C. It underlies pandas, SciPy, scikit-learn and most numeric Python. Real output:

```python
import numpy as np

a = np.arange(6).reshape(2, 3)
print(a, a.shape, a.dtype)
# [[0 1 2]
#  [3 4 5]] (2, 3) int64
print(a * 2)               # element-wise: [[ 0  2  4] [ 6  8 10]]
print(a.sum(axis=0))       # [3 5 7]    (down the columns)
print(a[:, 1])             # [1 4]      (slicing: all rows, column 1)
print(a[a > 2])            # [3 4 5]    (boolean mask)
print(np.array([1, 2, 3]) + np.array([[10], [20]]))
# [[11 12 13]
#  [21 22 23]]            (broadcasting: shapes (3,) and (2,1) stretch to (2,3))
```

Key ideas:

- **Vectorization**: write `a * 2`, not a Python `for` loop; it is typically 10 to 100 times faster.
- **Broadcasting**: arrays with compatible shapes combine without copying; shapes align from the right and dimensions must be equal or 1.
- **dtype**: one type per array (`int64`, `float64`, `bool`, ...). Mixed content upcasts. Integer overflow wraps silently in fixed-width ints.
- **Views vs copies**: basic slicing returns a *view* (changing it changes the original); boolean/fancy indexing returns a copy. Use `.copy()` when in doubt.
- Common functions: `np.zeros/ones/linspace/random.default_rng(seed)`, `mean/std/min/max/argmax`, `np.where(cond, x, y)`, `np.concatenate`, `a.T`, `a @ b` (matrix multiply), `np.nan`/`np.isnan`.

---

## 10. pandas Basics: Series, DataFrame and Selecting

pandas adds labelled data: a **Series** is a labelled 1-D array, a **DataFrame** is a table of Series sharing an index.

```python
import pandas as pd

df = pd.DataFrame({
    "city": ["NY", "LA", "NY", "SF", "LA"],
    "product": ["a", "b", "a", "c", "b"],
    "qty": [3, 5, None, 2, 7],
    "price": [10.0, 20.0, 10.0, 30.0, 20.0],
    "date": ["2025-01-03", "2025-01-04", "2025-02-01", "2025-02-03", "bad"],
})
print(df.dtypes)
```

```
city        object
product     object
qty        float64
price      float64
date        object
dtype: object
```

`qty` became `float64` because of the missing value (`None` is stored as `NaN`). `date` is still plain strings.

### Selecting

| Goal | Code |
|------|------|
| One column (Series) | `df["city"]` |
| Several columns | `df[["city", "qty"]]` |
| Rows by label | `df.loc[0]`, `df.loc[0:2, "city"]` (label slices include the end) |
| Rows by position | `df.iloc[0]`, `df.iloc[0:2, 0:2]` (end excluded) |
| Filter | `df[df["qty"] > 2]`, `df.query("city == 'NY'")` |
| Combine conditions | `df[(df.qty > 2) & (df.city == "LA")]` (use `&`, `|`, `~` and parentheses, not `and`/`or`) |
| Inspect | `df.head()`, `df.info()`, `df.describe()`, `df.shape` |

Creating a column and filtering (real output):

```python
df["date"] = pd.to_datetime(df["date"], errors="coerce")      # "bad" -> NaT
df["qty"] = df["qty"].fillna(0).astype(int)
df["revenue"] = df["qty"] * df["price"]
print(df.loc[df["revenue"] > 50, ["city", "revenue"]])
#   city  revenue
# 1   LA    100.0
# 3   SF     60.0
# 4   LA    140.0
```

Gotchas:

- **Chained assignment** (`df[df.a > 1]["b"] = 0`) may modify a temporary copy and raises `SettingWithCopyWarning`. Use `df.loc[df.a > 1, "b"] = 0`. pandas 3.0 makes Copy-on-Write the default, so intermediate results never alias.
- `df["col"]` fails with `KeyError` on a typo; `df.col` attribute access breaks for names with spaces or clashing with methods, so prefer brackets.
- The index is part of the data model: after filtering, labels are not renumbered (`reset_index(drop=True)`).

---

## 11. pandas Cleaning, groupby and merge

### Cleaning

```python
df.isna().sum()                         # count missing per column
df.dropna(subset=["date"])              # drop rows missing a date
df["qty"].fillna(0)                     # fill
df.drop_duplicates(subset=["city", "product"])
df["city"] = df["city"].str.strip().str.upper()    # string methods via .str
df["price"] = pd.to_numeric(df["price"], errors="coerce")
df = df.rename(columns={"qty": "quantity"})
df["product"] = df["product"].astype("category")   # fewer bytes for repeated strings
```

Missing values: `NaN` (floats), `NaT` (datetimes), `pd.NA` (nullable dtypes such as `"Int64"`, `"string"`). Comparisons with `NaN` are always false; use `isna()`.

### groupby

Split rows into groups, aggregate each group, combine. Real output (using `qty` filled and `revenue` computed as above):

```python
g = (df.groupby("city")
       .agg(orders=("qty", "size"), revenue=("revenue", "sum"))
       .sort_values("revenue", ascending=False)
       .reset_index())
print(g)
#   city  orders  revenue
# 0   LA       2    240.0
# 1   SF       1     60.0
# 2   NY       2     30.0
```

Named aggregation (`name=(column, function)`) is the clearest style. Others: `transform` (result aligned with the original rows, e.g. `df.groupby("city")["revenue"].transform("sum")` for share-of-total), `apply`, `nunique`, `cumsum`, and `pd.Grouper`/`resample` for time series:

```python
monthly = df.dropna(subset=["date"]).set_index("date").resample("MS")["revenue"].sum()
# 2025-01-01    130.0
# 2025-02-01     60.0
```

Pivot table (real output):

```python
print(df.pivot_table(index="city", columns="product", values="revenue", aggfunc="sum", fill_value=0))
# product     a      b     c
# city
# LA        0.0  240.0   0.0
# NY       30.0    0.0   0.0
# SF        0.0    0.0  60.0
```

### merge (SQL-style joins)

```python
cities = pd.DataFrame({"city": ["NY", "LA", "SF"], "state": ["NY", "CA", "CA"]})
out = df.merge(cities, on="city", how="left")
print(out[["city", "state"]].drop_duplicates())
#   city state
# 0   NY    NY
# 1   LA    CA
# 3   SF    CA
```

`how` is `inner` (default), `left`, `right`, `outer`. Use `left_on=` / `right_on=` for different key names and `validate="m:1"` to assert the key relationship (it raises if the right side has duplicate keys, preventing silent row multiplication). `pd.concat([df1, df2])` stacks frames, `df.join(other)` joins on the index.

---

## 12. pandas I/O and Performance

### Reading and writing

| Format | Read | Write | Notes |
|--------|------|-------|-------|
| CSV | `pd.read_csv(path, parse_dates=[...], dtype={...}, usecols=[...])` | `df.to_csv(path, index=False)` | Universal, slow, loses types |
| Excel | `pd.read_excel(path, sheet_name=...)` | `df.to_excel(path, index=False)` | Needs `openpyxl` |
| JSON | `pd.read_json` | `df.to_json(orient="records")` | |
| Parquet | `pd.read_parquet` | `df.to_parquet` | Fast, typed, compressed; needs `pyarrow`; best for pipelines |
| SQL | `pd.read_sql(query, engine)` | `df.to_sql("t", engine, if_exists="append", index=False)` | Use SQLAlchemy engines |

Round trip check (real output): after `to_csv` and `read_csv(parse_dates=["date"])` the `date` column dtype is `datetime64[ns]`. Without `parse_dates` it would be `object`: CSV does not store types. Big files: `chunksize=100_000` iterates in pieces, `usecols` and `dtype` reduce memory.

### Performance rules

1. **Vectorize**: avoid `df.apply(..., axis=1)` and Python loops. Measured with 300,000 rows:

```
vectorized  d["x"] * 2                          0.0010 s
apply(lambda r: r["x"] * 2, axis=1)             0.94 s      (about 900 times slower)
```

2. Use categoricals for low-cardinality strings. For a Series of 100,000 values of `"a"`/`"b"`: 5,800,128 bytes as `object` versus 100,352 bytes as `category`.
3. Downcast numbers (`pd.to_numeric(s, downcast="integer")`), select only needed columns when reading, and store Parquet rather than CSV.
4. Do heavy filtering and aggregation in the **database** (SQL `WHERE`/`GROUP BY`) before pulling data into pandas.
5. If it still does not fit or is slow: Polars (multi-threaded, lazy), DuckDB (SQL over files), or Dask. pandas 3.0 (released after pandas 2.3) adds Copy-on-Write defaults and a dedicated string dtype; **unverified locally**.
6. `df.memory_usage(deep=True)` shows true size (for the 300,000-row example with two integer columns, about 7,200 KB).

---

## 13. Simple Plotting with matplotlib

On servers and in scripts use a non-GUI backend and save to a file or buffer. Real run (the check confirmed a PNG of more than 1 KB was produced):

```python
import matplotlib
matplotlib.use("Agg")              # no display needed
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(4, 3))
ax.bar(["a", "b"], [3, 5])
ax.set_title("Orders")
ax.set_xlabel("Product")
ax.set_ylabel("Count")
fig.tight_layout()
fig.savefig("chart.png", dpi=80)
plt.close(fig)                     # free memory: important in long-running processes
```

Common charts: `ax.plot(x, y)` (line), `ax.bar`, `ax.hist(values, bins=20)`, `ax.scatter(x, y)`. pandas integrates: `df.groupby("city")["revenue"].sum().plot.bar(ax=ax)`. Serve a plot from a web endpoint by saving into `io.BytesIO()` (`fig.savefig(buf, format="png")`) and returning a `Response(buf.getvalue(), media_type="image/png")`.

Gotchas: the pyplot state machine is not thread-safe, so in web servers use the object-oriented API (`Figure()` directly) and always close figures. For interactive dashboards consider Plotly or send JSON to a JavaScript chart library (see note 25).

---

## 14. Working with PDFs and Images

### Images with Pillow

Real output:

```python
from PIL import Image

img = Image.new("RGB", (800, 600), "tomato")
img.thumbnail((200, 200))        # in place, keeps aspect ratio
print(img.size)                  # (200, 150)
img.save("t.png")
print(Image.open("t.png").format)   # PNG
```

Common operations: `Image.open(path)`, `.convert("RGB")` (JPEG has no alpha), `.resize((w, h))`, `.crop((l, t, r, b))`, `.rotate(90)`, `.save("x.jpg", quality=85)`, and `ImageOps.exif_transpose(img)` to respect phone-camera rotation. For user uploads, check size and format (`Image.open(...).verify()`), set `Image.MAX_IMAGE_PIXELS`, and do not trust the file extension (decompression bombs and malformed files are real attack paths).

### PDFs

`pypdf` reads, merges and splits PDFs (text extraction works on text-based PDFs, scanned pages need OCR such as `pytesseract`). Real output merging two 2-page files:

```python
from pypdf import PdfReader, PdfWriter

merged = PdfWriter()
for name in ("a.pdf", "b.pdf"):
    merged.append(name)
merged.write("m.pdf")
print(len(PdfReader("m.pdf").pages))     # 4
print(PdfReader("m.pdf").pages[0].mediabox.width)   # 595.0  (A4 width in points)
```

Extract text with `PdfReader("x.pdf").pages[0].extract_text()`. Generate PDFs from Python with `reportlab` (drawing API; **unverified locally**, its current release refuses Python 3.9) or by rendering HTML to PDF with WeasyPrint or a headless browser (Playwright `page.pdf()`), which is usually easiest for invoices and reports styled with Jinja2 templates.

---

## 15. Sending Emails

Build messages with `email.message.EmailMessage` (no network needed). Real output for a message with a plain part, an HTML alternative and an attachment:

```python
from email.message import EmailMessage

m = EmailMessage()
m["From"] = "noreply@example.com"
m["To"] = "user@example.com"
m["Subject"] = "Report"
m.set_content("plain text fallback")
m.add_alternative("<b>html version</b>", subtype="html")
m.add_attachment(b"data", maintype="application", subtype="octet-stream", filename="r.bin")
print([p.get_content_type() for p in m.walk()])
# ['multipart/mixed', 'multipart/alternative', 'text/plain', 'text/html', 'application/octet-stream']
```

Send through an SMTP server (**unverified locally**: needs a real server):

```python
import os, smtplib

with smtplib.SMTP("smtp.example.com", 587, timeout=10) as smtp:
    smtp.starttls()                                   # encrypt before logging in
    smtp.login(os.environ["SMTP_USER"], os.environ["SMTP_PASSWORD"])
    smtp.send_message(m)
```

Use `SMTP_SSL(host, 465)` for implicit TLS. For development run a local catcher (Mailpit/MailHog on port 1025 or `python -m aiosmtpd -n -l localhost:1025`) so nothing real is sent.

Production advice:

- Use a transactional provider (SES, SendGrid, Postmark, Mailgun) through its API or SMTP relay, with SPF, DKIM and DMARC set up on your domain, otherwise mail lands in spam.
- **Never put user input into headers unchecked** (newlines enable header injection; `EmailMessage` rejects raw newlines in headers).
- Sending is slow and can fail: do it in a background task or queue (see note 24), with retries.
- Keep credentials in environment variables or a secrets manager.

---

## 16. Scheduling Jobs

| Tool | Where it runs | Best for |
|------|---------------|----------|
| **cron** (Linux/macOS) | OS | Simple periodic scripts |
| systemd timers / Windows Task Scheduler | OS | Same, with better logging/dependencies |
| `schedule` (library) | Inside your long-running Python process | Simple in-process schedules |
| **APScheduler** | Inside your process (can persist jobs in a DB) | Cron-like triggers in an app |
| **Celery beat**, **Arq**, **RQ scheduler** | With a worker fleet | Production web apps (note 24) |
| GitHub Actions `schedule:` / cloud schedulers | Cloud | Jobs that need no server |

cron syntax (minute hour day-of-month month day-of-week), unverified locally:

```
# m  h  dom mon dow  command
30 2 * * *   cd /srv/app && /srv/app/.venv/bin/python -m jobs.cleanup >> /var/log/cleanup.log 2>&1
*/15 * * * * /srv/app/.venv/bin/python /srv/app/sync.py
```

Always use absolute paths and the virtualenv's interpreter, because cron has a minimal environment, and redirect output to a log.

The `schedule` library (verified: a job registered with `every(1).seconds` ran once after 1.1 s and `run_pending()`):

```python
import time
import schedule

def job():
    print("tick")

schedule.every(10).minutes.do(job)
schedule.every().day.at("02:30").do(job)

while True:
    schedule.run_pending()
    time.sleep(1)
```

APScheduler (unverified locally):

```python
from apscheduler.schedulers.background import BackgroundScheduler

sched = BackgroundScheduler(timezone="UTC")
sched.add_job(job, "cron", hour=2, minute=30, id="nightly", replace_existing=True)
sched.start()
```

Pitfalls: with several web workers each process starts its own scheduler, so the job runs N times. Run schedulers in exactly one dedicated process, or use a distributed lock (Redis) or Celery beat. Make jobs idempotent, use UTC, handle daylight saving time, and add timeouts and alerting for jobs that stop running.

---

## 17. Data Validation and ETL Pipelines

**ETL** = Extract, Transform, Load. Real data is messy, so validate at the boundary and keep bad rows for review instead of crashing or silently dropping them.

Real, runnable pipeline with Pydantic v2 validation and an idempotent SQLite load:

```python
import csv, io, sqlite3
from datetime import date
from pydantic import BaseModel, ValidationError, field_validator


class OrderRow(BaseModel):
    order_id: int
    customer: str
    qty: int
    price: float
    ordered_on: date

    @field_validator("customer")
    @classmethod
    def strip_name(cls, v: str) -> str:
        v = v.strip()
        if not v:
            raise ValueError("empty customer")
        return v

    @field_validator("qty")
    @classmethod
    def positive(cls, v: int) -> int:
        if v <= 0:
            raise ValueError("qty must be positive")
        return v


def extract(fh):
    yield from csv.DictReader(fh)                 # generator: streams, constant memory


def transform(rows):
    good, bad = [], []
    for line_no, raw in enumerate(rows, start=2):  # line 1 is the header
        try:
            good.append(OrderRow(**raw))
        except ValidationError as e:
            bad.append((line_no, [err["msg"] for err in e.errors()]))
    return good, bad


def load(conn, rows):
    conn.execute("CREATE TABLE IF NOT EXISTS orders(order_id INTEGER PRIMARY KEY, "
                 "customer TEXT, qty INT, price REAL, ordered_on TEXT)")
    conn.executemany(
        "INSERT INTO orders VALUES (?,?,?,?,?) "
        "ON CONFLICT(order_id) DO UPDATE SET qty=excluded.qty, price=excluded.price",
        [(r.order_id, r.customer, r.qty, r.price, r.ordered_on.isoformat()) for r in rows],
    )
    conn.commit()
```

Run on this input:

```
order_id,customer,qty,price,ordered_on
1, Ann ,2,9.5,2025-01-02
2,,1,3.0,2025-01-03
3,Bob,-4,1.0,2025-01-04
4,Cy,x,1.0,2025-01-05
5,Di,1,2.5,not-a-date
```

Real output (the load ran twice to show idempotence):

```
[(1, 'Ann', 2, 9.5, '2025-01-02')]
line 3 ['Value error, empty customer']
line 4 ['Value error, qty must be positive']
line 5 ['Input should be a valid integer, unable to parse string as an integer']
line 6 ['Input should be a valid date or datetime, invalid character in year']
```

Row 1 was cleaned (`" Ann "` became `"Ann"`) and loaded once despite two runs; four bad rows were reported with their line numbers.

Pipeline design principles:

- **Validate early** (schema, types, ranges, uniqueness), **quarantine** rejects to a file/table, and log counts (read, valid, rejected, loaded).
- **Idempotent loads**: upsert with a natural key, or load into a staging table then swap; avoid "append everything again".
- **Stream** with generators or `chunksize`; do not load 5 GB into a list.
- **Transactions**: load a batch atomically.
- **Config and secrets** from the environment; **tests** with small fixture files.
- Use pandas for column-wise cleaning of large tabular data, and Pydantic/dataclasses for row-wise validation of API payloads. For schema validation of DataFrames, `pandera` is a common library.
- Orchestration for larger systems: Airflow, Prefect, Dagster (unverified locally); for most apps a cron job plus the script above is enough.

---

## 18. Jupyter Basics

Jupyter notebooks (`.ipynb`) mix code, output, charts and Markdown for exploration. Unverified locally (not installed).

```bash
pip install jupyterlab
jupyter lab          # opens http://localhost:8888 with a token
```

Essentials:

- A notebook is a list of **cells**; code cells run in one shared kernel (a Python process). `Shift+Enter` runs a cell. The **last expression** of a cell is displayed, so `df.head()` renders a table.
- State lives in the kernel and can get out of order: a cell can depend on a variable defined in a cell below that you later deleted. Use "Restart Kernel and Run All" before trusting a result.
- Magics: `%timeit expr`, `%%time`, `%matplotlib inline`, `%load_ext autoreload` + `%autoreload 2` (re-import edited modules), `!pip list` (shell command).
- Use notebooks for exploration and reporting. Move reusable logic into `.py` modules (imported by the notebook) so it can be tested and deployed.
- Version control: strip outputs (`nbstripout`) and review diffs with `nbdime`; notebooks can contain secrets in outputs.
- Alternatives: VS Code notebooks, Google Colab, marimo (reactive, stored as plain `.py`).

---

## 19. Using pandas Results in a Web API

Typical needs: accept an uploaded CSV, return aggregates as JSON, return an Excel file. Real, tested FastAPI example:

```python
import io
import pandas as pd
from fastapi import FastAPI, File, HTTPException, UploadFile
from fastapi.responses import StreamingResponse

app = FastAPI()


@app.post("/report")
async def report(file: UploadFile = File(...)):
    if not file.filename.endswith(".csv"):
        raise HTTPException(415, "CSV only")
    df = pd.read_csv(file.file)                      # file.file is a normal file object
    out = df.groupby("product", as_index=False)["qty"].sum()
    return {"rows": len(df), "totals": out.to_dict(orient="records")}


@app.get("/report.xlsx")
def xlsx():
    df = pd.DataFrame({"a": [1, 2]})
    buf = io.BytesIO()
    df.to_excel(buf, index=False)
    buf.seek(0)
    return StreamingResponse(
        buf,
        media_type="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
        headers={"Content-Disposition": 'attachment; filename="report.xlsx"'},
    )
```

Real output through `TestClient` uploading the 3-row `product,qty` CSV from section 5:

```
200 {'rows': 3, 'totals': [{'product': 'ink', 'qty': 10}, {'product': 'pen', 'qty': 7}]}
200 b'PK' attachment; filename="report.xlsx"
```

(`b'PK'` is the ZIP signature every `.xlsx` starts with.)

Points to know:

- **NaN is not valid JSON.** `json.dumps({"x": float("nan")})` happily emits `NaN` (invalid), while `pd.Series([1.0, float("nan")]).to_json()` gives `{"0":1.0,"1":null}`. FastAPI's `JSONResponse` raises `ValueError: Out of range float values are not JSON compliant` (verified). Convert before returning: `df.replace({np.nan: None}).to_dict("records")` (verified: `[{'a': 1.0}, {'a': None}]`) or `json.loads(df.to_json(orient="records"))`.
- Timestamps and NumPy types (`np.int64`) are not natively JSON serializable by `json`; `to_json(date_format="iso")` or `to_dict` on a frame cast with `.astype(object)` helps. Pydantic response models are the cleanest way to guarantee the shape.
- **Do not block the event loop.** pandas is synchronous and CPU-bound: in `async def` endpoints a big computation freezes every request. Declare the endpoint with plain `def` (FastAPI runs it in a thread pool) or use `run_in_threadpool` / a background worker (note 24, note 26).
- **Limit upload size** and row counts, validate columns (`required = {"product", "qty"}; missing = required - set(df.columns)`), and set `dtype` explicitly to avoid surprises.
- **Paginate** large results; return summaries rather than whole frames. Cache expensive aggregates (note 18).
- For data that already lives in a database, push the aggregation into SQL (note 17) and use pandas only for what SQL cannot do.

---

## Quick Cheat Sheet

| Task | Tool / snippet |
|------|----------------|
| Paths | `Path("a") / "b"`, `.glob`, `.rglob`, `.read_text(encoding="utf-8")` |
| Copy / move / zip | `shutil.copy2`, `copytree`, `move`, `make_archive` |
| Run a command | `subprocess.run([...], capture_output=True, text=True, check=True, timeout=30)` |
| Never | `shell=True` with user input, `os.system`, unguarded `rmtree` |
| Simple CLI | `argparse`; nicer: `typer` or `click`; pretty output: `rich` |
| Test a CLI | `CliRunner().invoke(app, [...])` |
| HTTP fetch | `httpx.Client(timeout=10)` / `requests`, `raise_for_status()` |
| Parse HTML | `BeautifulSoup(html, "lxml").select("css")`, `lxml` XPath |
| JS-rendered pages | Playwright (last resort); check for an API first |
| Scraping manners | robots.txt via `urllib.robotparser`, User-Agent, rate limit, ToS |
| CSV | `csv.DictReader/DictWriter`, `newline=""`; all values are strings |
| Excel | `openpyxl`; formulas are not calculated; `data_only=True` reads cached values |
| NumPy | vectorize, broadcasting, boolean masks, views vs copies |
| pandas select | `loc` (labels), `iloc` (positions), `query`, `&`/`\|` with parentheses |
| pandas clean | `isna`, `fillna`, `dropna`, `to_datetime(errors="coerce")`, `astype`, `.str` |
| Aggregate | `groupby(...).agg(name=(col, func))`, `pivot_table`, `resample` |
| Join | `merge(on=, how=, validate="m:1")`, `concat` |
| Fast pandas | No `apply(axis=1)`; categoricals; Parquet; push work to SQL |
| Plot | `matplotlib.use("Agg")`, OO API, `savefig`, `plt.close(fig)` |
| Images / PDFs | Pillow `open/thumbnail/save`; `pypdf` merge/split/extract |
| Email | `EmailMessage` + `smtplib` (`starttls`) or provider API; send in background |
| Schedule | cron, `schedule`, APScheduler, Celery beat; one scheduler process only |
| ETL | Extract (generator) -> validate (Pydantic) -> quarantine bad rows -> idempotent load |
| Notebooks | Explore in Jupyter; move logic to modules; Restart and Run All |
| pandas in APIs | Convert NaN to None, use sync `def` or a threadpool, limit upload size |

---

## Practice Questions

**1. Why should `subprocess.run` receive a list rather than a string with `shell=True`, and what does `check=True` do?**

<details><summary>Answer</summary>

A list passes arguments directly to the program with no shell interpretation, so user text cannot inject extra commands (`; rm -rf`). With `shell=True` and interpolated input you are exposed to shell injection. `check=True` raises `CalledProcessError` when the exit code is non-zero, so failures are not silently ignored.
</details>

**2. Name three properties of a well-behaved automation script.**

<details><summary>Answer</summary>

Idempotence (running twice is safe), a non-zero exit code plus logging on failure, and no hard-coded secrets or paths. Others: `--dry-run`, an `if __name__ == "__main__":` entry point, timeouts, and a pinned environment.
</details>

**3. When would you choose Typer over argparse, and how do you test a Typer app without spawning a process?**

<details><summary>Answer</summary>

When you already use type hints and want minimal boilerplate, automatic `--help`, validation (`exists=True`, `min=1`) and shell completion. Test it with `typer.testing.CliRunner().invoke(app, [args])` and assert on `exit_code` and `stdout`.
</details>

**4. A scraper using `requests` returns HTML without the data you see in the browser. Why, and what are your options in order of preference?**

<details><summary>Answer</summary>

The data is rendered by JavaScript after the page loads. Preferred order: use an official API or data download; find the underlying JSON/XHR endpoint in the dev tools Network tab and call it directly; parse embedded JSON in the page; only then drive a real browser with Playwright. Respect robots.txt, rate limits and the terms of service throughout.
</details>

**5. You write `ws["D2"] = "=B2*C2"` with openpyxl, save, then load with `data_only=True`. What do you get and why?**

<details><summary>Answer</summary>

`None`. openpyxl stores the formula text but never evaluates it, and `data_only=True` returns the cached result written by a spreadsheet application, which does not exist until Excel or LibreOffice opens and saves the file. Compute the value in Python if you need it, or recalculate with a spreadsheet engine.
</details>

**6. What is broadcasting? What is the result shape of adding arrays of shape (3,) and (2, 1)?**

<details><summary>Answer</summary>

Broadcasting lets NumPy combine arrays of different shapes by aligning shapes from the right and stretching dimensions of size 1 (without copying). The result has shape (2, 3): the 1-D array is repeated for each row and the column vector is repeated for each column.
</details>

**7. Why is `df[df.a > 1]["b"] = 0` unreliable, and what should you write?**

<details><summary>Answer</summary>

It is chained indexing: the first part may return a copy, so the assignment can modify a temporary and the original frame is unchanged (pandas warns with `SettingWithCopyWarning`). Write `df.loc[df.a > 1, "b"] = 0` which selects and assigns in one operation.
</details>

**8. `df.apply(lambda r: r["x"] * 2, axis=1)` took 0.94 s on 300,000 rows while `df["x"] * 2` took 0.001 s. Why, and what is the general rule?**

<details><summary>Answer</summary>

`apply(axis=1)` calls a Python function once per row, building a Series for each, whereas `df["x"] * 2` runs one compiled loop over the whole column. Prefer vectorized column operations, `np.where`, `.str`/`.dt` accessors and `groupby` aggregations; use row-wise `apply` only as a last resort.
</details>

**9. Your FastAPI endpoint returns a DataFrame containing NaN and fails. Why, and how do you fix it? Why might an `async def` endpoint that uses pandas hurt other users?**

<details><summary>Answer</summary>

NaN is not valid JSON, and Starlette's JSON encoder rejects it (`Out of range float values are not JSON compliant`). Convert to `None` with `df.replace({np.nan: None}).to_dict("records")` or go through `to_json`. Inside `async def`, long synchronous pandas work blocks the event loop and stalls all requests; use a plain `def` endpoint (thread pool), `run_in_threadpool`, or a background worker.
</details>

**10. Design a safe nightly import job: what makes the pipeline re-runnable, and how do you handle bad rows?**

<details><summary>Answer</summary>

Make the load idempotent (upsert on a natural key such as `order_id`, or staging table plus swap), stream the input with a generator, validate each row with a schema (Pydantic), quarantine rejected rows with line numbers and reasons instead of crashing or dropping them silently, load in a transaction, log counts, run it from one scheduler (cron or Celery beat) with a timeout, and alert on a non-zero exit code.
</details>
