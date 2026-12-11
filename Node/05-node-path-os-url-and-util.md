# Node.js path, os, URL and util

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Built-in Utility Modules](#1-the-built-in-utility-modules)
2. [The path Module](#2-the-path-module)
3. [The os Module](#3-the-os-module)
4. [URL and URLSearchParams](#4-url-and-urlsearchparams)
5. [The util Module Basics](#5-the-util-module-basics)
6. [util.promisify and callbackify](#6-utilpromisify-and-callbackify)
7. [util.inspect and util.format](#7-utilinspect-and-utilformat)
8. [util.parseArgs for CLIs](#8-utilparseargs-for-clis)
9. [util.types and Comparison Helpers](#9-utiltypes-and-comparison-helpers)
10. [TextEncoder and TextDecoder](#10-textencoder-and-textdecoder)
11. [AbortController and AbortSignal](#11-abortcontroller-and-abortsignal)
12. [structuredClone](#12-structuredclone)
13. [The readline Module](#13-the-readline-module)
14. [Other Handy Globals and Helpers](#14-other-handy-globals-and-helpers)
15. [Putting It Together: A Small CLI](#15-putting-it-together-a-small-cli)
16. [Pitfalls and Best Practices](#16-pitfalls-and-best-practices)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. The Built-in Utility Modules

Node ships with core modules that need no installation. Use the `node:` prefix to make it unambiguous that you mean a built-in and not an npm package of the same name.

```js
import path from 'node:path';
import os from 'node:os';
import util from 'node:util';
import readline from 'node:readline';
```

CommonJS:

```js
const path = require('node:path');
```

| Module | Purpose |
|---|---|
| `path` | build and analyse file paths, no disk access |
| `os` | information about the machine and OS |
| `URL` (global) | parse and build URLs |
| `util` | helpers: promisify, inspect, parseArgs, types |
| `readline` | read input line by line |

Most of these are **pure functions** that do not touch the disk or network. `path` only manipulates strings.

---

## 2. The path Module

### 2.1 Why not string concatenation

Windows uses `\`, POSIX uses `/`. `path` hides the difference and normalizes odd input.

### 2.2 `path.join`

Joins segments with the platform separator and normalizes the result (collapses `..`, `.`, double slashes).

```js
path.join('a', '..', 'b', './c.txt');       // 'b/c.txt'
path.join('/a', '/b');                      // '/a/b'   (a later absolute segment does NOT reset)
path.join('dir', '');                       // 'dir'
```

### 2.3 `path.resolve`

Builds an **absolute** path, processing right to left until an absolute path is formed, falling back to `process.cwd()`.

```js
path.resolve('/x', 'y', '..', 'z');         // '/x/z'
path.resolve('/a', '/b');                   // '/b'    (absolute segment resets)
path.resolve('file.txt');                   // '<cwd>/file.txt'
```

Rule of thumb: `join` just glues; `resolve` gives an absolute location.

### 2.4 Taking paths apart

```js
path.basename('/a/b/c.txt');                // 'c.txt'
path.basename('/a/b/c.txt', '.txt');        // 'c'
path.dirname('/a/b/c.txt');                 // '/a/b'
path.extname('archive.tar.gz');             // '.gz'   (only the last extension)
path.extname('.bashrc');                    // ''      (dotfile, no extension)
```

### 2.5 `parse` and `format`

```js
path.parse('/home/u/f.txt');
// { root: '/', dir: '/home/u', base: 'f.txt', ext: '.txt', name: 'f' }

path.format({ dir: '/x', name: 'f', ext: '.js' });   // '/x/f.js'
```

Change an extension safely:

```js
const p = path.parse('/a/b/report.md');
path.format({ ...p, base: undefined, ext: '.html' });   // '/a/b/report.html'
```

(You must drop `base`, because `format` prefers `base` over `name + ext`.)

### 2.6 `normalize`, `relative`, `isAbsolute`

```js
path.normalize('/a//b/../c/');              // '/a/c/'
path.relative('/a/b/c', '/a/d');            // '../../d'
path.isAbsolute('a');                       // false
path.isAbsolute('/a');                      // true
```

### 2.7 Constants

```js
path.sep;         // '/' on POSIX, '\\' on Windows
path.delimiter;   // ':' on POSIX, ';' on Windows (used in PATH variable)
process.env.PATH.split(path.delimiter);
```

### 2.8 `path.posix` and `path.win32`

Force a style regardless of platform. Handy for URLs, tar entries, tests.

```js
path.win32.join('a', 'b');                  // 'a\\b'
path.posix.sep;                             // '/'
```

### 2.9 Matching globs

`path.matchesGlob(path, pattern)` (Node 22, experimental) checks whether a path matches a glob.

```js
path.matchesGlob('/a/b.js', '/a/*.js');     // true
```

### 2.10 Directory of the current module

CommonJS has `__dirname` and `__filename`. ES modules do not, so use:

```js
import { fileURLToPath } from 'node:url';

const __filename = fileURLToPath(import.meta.url);
const __dirname  = path.dirname(__filename);
// Node 20.11+ and 22:
import.meta.dirname;
import.meta.filename;
```

### 2.11 Traversal-safe join

```js
function inside(base, userPath) {
  const root = path.resolve(base);
  const full = path.resolve(root, userPath);
  const rel = path.relative(root, full);
  if (rel.startsWith('..') || path.isAbsolute(rel)) throw new Error('outside base');
  return full;
}
inside('/srv/files', 'a/b.txt');       // '/srv/files/a/b.txt'
inside('/srv/files', '../etc/passwd'); // throws
```

### 2.12 Mistakes to avoid

- `path` does not check existence; `path.join('nope', 'x')` happily returns a string.
- `path.join` with `undefined` throws `ERR_INVALID_ARG_TYPE`.
- Do not treat URL pathnames as file paths without decoding (`fileURLToPath`).

---

## 3. The os Module

Information about the host. Great for logging, sizing worker pools, and building cross-platform tools.

### 3.1 Basics

```js
os.platform();      // 'darwin' | 'linux' | 'win32'
os.type();          // 'Darwin' | 'Linux' | 'Windows_NT'
os.arch();          // 'arm64' | 'x64'
os.release();       // kernel version string
os.hostname();
os.homedir();       // '/Users/me'
os.tmpdir();        // '/var/folders/.../T' or '/tmp'
os.EOL;             // '\n' or '\r\n'
os.userInfo();      // { username, uid, gid, shell, homedir }
```

### 3.2 CPU and memory

```js
os.cpus().length;               // logical cores
os.availableParallelism();      // recommended parallelism (respects cgroup limits better)
os.totalmem();                  // bytes
os.freemem();                   // bytes
os.loadavg();                   // [1m, 5m, 15m]  (always [0,0,0] on Windows)
os.uptime();                    // seconds since boot
```

Sizing a worker pool:

```js
const workers = Math.max(1, os.availableParallelism() - 1);
```

Human readable memory:

```js
const gb = (n) => (n / 1024 ** 3).toFixed(1) + ' GB';
console.log(`${gb(os.freemem())} free of ${gb(os.totalmem())}`);
```

### 3.3 Network interfaces

```js
const nets = os.networkInterfaces();
for (const [name, list] of Object.entries(nets)) {
  for (const n of list) {
    if (n.family === 'IPv4' && !n.internal) console.log(name, n.address);
  }
}
```

### 3.4 Constants

```js
os.constants.signals.SIGINT;     // 2
os.constants.errno.ENOENT;       // 2
os.devNull;                      // '/dev/null' or '\\\\.\\nul'
```

### 3.5 Cross-platform decisions

```js
const isWindows = os.platform() === 'win32';
const lineEnd = os.EOL;
const cacheDir = path.join(os.homedir(), '.cache', 'myapp');
```

Or use `process.platform`, which holds the same string without importing `os`.

### 3.6 Process vs OS

`process.memoryUsage()` is about **your Node process**; `os.freemem()` is about the **whole machine**. In containers `os.totalmem()` may show the host, not the container limit; use `process.constrainedMemory()` (Node 22) when limits matter.

---

## 4. URL and URLSearchParams

`URL` and `URLSearchParams` are **globals** that follow the WHATWG standard, the same as in browsers. Prefer them over the legacy `url.parse()`.

### 4.1 Parsing

```js
const u = new URL('https://user:pw@example.com:8080/p/a/t/h?query=string&a=1&a=2#hash');

u.protocol;   // 'https:'
u.username;   // 'user'
u.host;       // 'example.com:8080'
u.hostname;   // 'example.com'
u.port;       // '8080'   (a string; '' if default for the scheme)
u.origin;     // 'https://example.com:8080'
u.pathname;   // '/p/a/t/h'
u.search;     // '?query=string&a=1&a=2'
u.hash;       // '#hash'
u.href;       // the full normalized string
```

All components are read-write (except `origin`), and changing one updates `href`.

```js
u.pathname = '/new path';
u.href;       // path is percent-encoded: /new%20path
```

### 4.2 Relative resolution

```js
new URL('../x?y=1', 'https://e.com/a/b/c').href;   // 'https://e.com/a/x?y=1'
```

Without a base, a relative string throws.

### 4.3 Invalid input

```js
try {
  new URL('nope');
} catch (e) {
  console.log(e.code, e.name);     // ERR_INVALID_URL TypeError
}

URL.canParse('nope');              // false
URL.canParse('http://a');          // true
URL.parse('nope');                 // null  (Node 22.1+, no throw)
```

### 4.4 `URLSearchParams`

```js
const sp = u.searchParams;          // live view of the query string
sp.get('query');                    // 'string'
sp.get('missing');                  // null
sp.getAll('a');                     // ['1', '2']
sp.has('a');                        // true
sp.append('q', 'a b&c');            // adds, keeps duplicates
sp.set('a', '9');                   // replaces all 'a' with one
sp.delete('query');
[...sp];                            // [['a','9'], ['q','a b&c']]
sp.sort();
sp.toString();                      // 'a=9&q=a+b%26c'
```

Because `searchParams` is live, mutating it updates `u.href`:

```js
u.searchParams.append('q', 'a b&c');
u.href;   // '...?query=string&a=1&a=2&q=a+b%26c#hash'
```

Notice the encoding: space becomes `+`, `&` becomes `%26`. This is why you should never concatenate query strings by hand.

### 4.5 Creating from other shapes

```js
new URLSearchParams({ a: '1', b: 'x y' }).toString();   // 'a=1&b=x+y'
new URLSearchParams([['a', '1'], ['a', '2']]).toString();   // 'a=1&a=2'
new URLSearchParams('a=1&b=2');                          // from string (leading ? ok)
Object.fromEntries(new URLSearchParams('a=1&b=2'));      // { a: '1', b: '2' }
```

`Object.fromEntries` loses repeated keys (last wins). Use `getAll` for those.

### 4.6 Building URLs safely

```js
const url = new URL('/search', 'https://api.example.com');
url.searchParams.set('q', 'node & js');
url.searchParams.set('page', 2);       // numbers are converted to strings
fetch(url);                            // fetch accepts URL objects
```

### 4.7 Parsing request URLs in a server

```js
import http from 'node:http';

http.createServer((req, res) => {
  const url = new URL(req.url, `http://${req.headers.host}`);
  const page = Number(url.searchParams.get('page') ?? 1);
  res.end(`path=${url.pathname} page=${page}`);
}).listen(3000);
```

`req.url` is only a path plus query, so supply a base.

### 4.8 File URLs

```js
import { fileURLToPath, pathToFileURL } from 'node:url';

fileURLToPath('file:///tmp/a%20b.txt');      // '/tmp/a b.txt'
pathToFileURL('/tmp/a b.txt').href;          // 'file:///tmp/a%20b.txt'
```

Essential for dynamic `import()` of absolute paths on Windows:

```js
await import(pathToFileURL(absPath).href);
```

### 4.9 URL patterns and special cases

- Default ports are dropped: `new URL('http://a.com:80').port === ''`.
- Hostnames are lower-cased and Unicode is converted to punycode (`domainToASCII`).
- Credentials in URLs are exposed via `username`/`password`; redact them in logs.
- `URL` objects serialize to JSON as their `href`.

### 4.10 Legacy API

`url.parse()` and `url.format()` are legacy (and `url.parse` has had security issues with ambiguous hostnames). Use WHATWG `URL`. The `querystring` module is also legacy; use `URLSearchParams`.

---

## 5. The util Module Basics

`util` is a toolbox. The pieces you will use most:

| Function | What it does |
|---|---|
| `promisify` / `callbackify` | convert between callback and promise styles |
| `inspect` | convert a value to a readable debug string |
| `format` | printf-style formatting |
| `parseArgs` | parse command-line arguments |
| `types` | reliable type checks |
| `isDeepStrictEqual` | deep equality |
| `deprecate` | mark a function deprecated |
| `styleText` | color terminal text |
| `stripVTControlCharacters` | remove ANSI escape codes |
| `TextEncoder` / `TextDecoder` | string and bytes conversion (also globals) |

```js
import { promisify, inspect, format, parseArgs, types, isDeepStrictEqual } from 'node:util';
```

---

## 6. util.promisify and callbackify

### 6.1 The idea

Old-style Node APIs take a callback as the **last argument** with signature `(err, value)`. `promisify` wraps such a function so it returns a promise instead.

```js
import { promisify } from 'node:util';
import fs from 'node:fs';

const readFile = promisify(fs.readFile);
const text = await readFile('a.txt', 'utf8');
```

### 6.2 Your own callback function

```js
function waitThenGreet(ms, cb) {
  setTimeout(() => cb(null, 'done'), ms);
}
const waitP = promisify(waitThenGreet);
console.log(await waitP(5));          // done
```

If the callback receives an error as the first argument, the promise rejects.

### 6.3 Functions that do not follow the convention

`setTimeout` calls `cb()` with no error argument. Node attaches a custom promisified version using `util.promisify.custom`:

```js
const sleep = promisify(setTimeout);
await sleep(100);                      // works, resolves after 100ms
// even simpler:
import { setTimeout as delay } from 'node:timers/promises';
await delay(100);
```

Define your own custom version:

```js
function legacy(opts, cb) { /* weird signature */ }
legacy[promisify.custom] = (opts) => new Promise(/* ... */);
```

### 6.4 Multiple result values

If a callback yields several values `(err, a, b)`, the promise resolves only with `a`. Wrap manually if you need both:

```js
const p = new Promise((resolve, reject) => {
  fn((err, a, b) => (err ? reject(err) : resolve({ a, b })));
});
```

### 6.5 Methods lose `this`

```js
const q = promisify(db.query);              // BUG: this is lost when called
const q2 = promisify(db.query.bind(db));    // correct
```

Always bind the method to its object before promisifying.

### 6.6 Prefer built-in promise APIs

Many modules ship promise versions: `fs/promises`, `timers/promises`, `stream/promises`, `dns/promises`, `readline/promises`. Use those first; `promisify` is for third-party or legacy callbacks.

### 6.7 `callbackify`

The reverse: take an async function and call it with a callback (useful when integrating into callback-based code).

```js
import { callbackify } from 'node:util';

const cb = callbackify(async () => 7);
cb((err, value) => console.log(err, value));     // null 7
```

If the promise rejects with a falsy value, callbackify wraps it in an `Error` with `reason` set.

### 6.8 `deprecate`

```js
const old = util.deprecate(() => 1, 'old() is deprecated, use neu()', 'DEP_X');
old();   // prints DeprecationWarning once, then returns 1
```

---

## 7. util.inspect and util.format

### 7.1 What `console.log` uses

`console.log(obj)` calls `util.inspect(obj)` under the hood. Call it directly to control depth and colors or to get the string.

```js
const o = { a: { b: { c: { d: 1 } } } };

util.inspect(o);                                   // { a: { b: { c: [Object] } } }  (default depth 2)
util.inspect(o, { depth: 0 });                     // { a: [Object] }
util.inspect(o, { depth: null, compact: true });   // { a: { b: { c: { d: 1 } } } }
util.inspect(o, { colors: true });                 // with ANSI colors
console.dir(o, { depth: null });                   // same as inspect, prints directly
```

### 7.2 Options worth knowing

| Option | Effect |
|---|---|
| `depth` | nesting levels (`null` = unlimited) |
| `colors` | ANSI colors |
| `compact` | how many inner levels collapse onto one line (or `false`) |
| `breakLength` | wrap width |
| `sorted` | sort keys |
| `showHidden` | include non-enumerable props |
| `maxArrayLength` | items shown before `... more items` |
| `maxStringLength` | truncate long strings |
| `getters` | evaluate getters |

### 7.3 Custom inspection

```js
class Money {
  constructor(c) { this.cents = c; }
  [util.inspect.custom](depth, options) {
    return `Money<${(this.cents / 100).toFixed(2)}>`;
  }
}
console.log(new Money(1250));      // Money<12.50>
```

Useful for hiding secrets (print `***` for tokens) and compact output.

### 7.4 `util.format`

printf-like and what `console.log('...%s')` uses.

| Specifier | Meaning |
|---|---|
| `%s` | string (objects without custom `toString` are inspected) |
| `%d` | number (`NaN` if not numeric) |
| `%i` | integer |
| `%f` | float |
| `%j` | JSON |
| `%o` | inspect with hidden details |
| `%O` | inspect, no hidden |
| `%c` | ignored (CSS in browsers) |
| `%%` | literal percent |

```js
util.format('%s is %d years and %j %%', 'Bob', 42, { a: 1 });
// 'Bob is 42 years and {"a":1} %'
```

Extra arguments are appended, separated by spaces.

### 7.5 Colors and stripping

```js
console.log(util.styleText('red', 'error'));          // Node 22
console.log(util.styleText(['bold', 'green'], 'ok'));
util.stripVTControlCharacters('\x1b[31mhi\x1b[0m');   // 'hi'  (verified)
```

### 7.6 Debug logging

```js
const debug = util.debuglog('myapp');    // enabled with NODE_DEBUG=myapp
debug('connection %d opened', 7);
```

---

## 8. util.parseArgs for CLIs

Zero-dependency argument parsing.

### 8.1 Basic usage

```js
import { parseArgs } from 'node:util';

const { values, positionals } = parseArgs({
  args: ['-v', '--name', 'Ann', 'file.txt'],      // default: process.argv.slice(2)
  options: {
    verbose: { type: 'boolean', short: 'v' },
    name:    { type: 'string' },
    color:   { type: 'boolean', default: true },
  },
  allowPositionals: true,
});

console.log(values);       // [Object: null prototype] { verbose: true, name: 'Ann', color: true }
console.log(positionals);  // [ 'file.txt' ]
```

### 8.2 Option definitions

| Field | Meaning |
|---|---|
| `type` | `'boolean'` or `'string'` (required) |
| `short` | single-letter alias |
| `multiple` | allow repeats, collect into an array |
| `default` | value when absent |

```js
parseArgs({ args: ['-I', 'a', '-I', 'b'], options: { include: { type: 'string', short: 'I', multiple: true } } });
// values.include => ['a', 'b']
```

### 8.3 Strictness

Default `strict: true` throws on unknown options or wrong types (`ERR_PARSE_ARGS_UNKNOWN_OPTION`). Use `strict: false` to be lenient, or `tokens: true` to receive the raw token stream for custom handling.

```js
try {
  parseArgs({ args: ['--nope'], options: {} });
} catch (e) {
  console.error(e.code);       // ERR_PARSE_ARGS_UNKNOWN_OPTION
  process.exit(2);
}
```

### 8.4 Gotchas

- Negation such as `--no-color` is **not** automatic. Define `'no-color'` yourself (verified: it appears as its own key).
- `--name=Ann` and `--name Ann` both work.
- `--` stops option parsing; the rest become positionals.
- Numbers come back as strings; convert yourself.
- `values` has a null prototype, so `values.hasOwnProperty` does not exist; use `Object.hasOwn(values, 'x')`.

### 8.5 When to use a library

Subcommands, automatic `--help`, validation and shell completion are better served by `commander`, `yargs`, or `cac`. `parseArgs` is perfect for small scripts.

---

## 9. util.types and Comparison Helpers

### 9.1 Why `util.types`

`typeof` and `instanceof` have blind spots (cross-realm objects, proxies, internal types).

```js
import { types } from 'node:util';

types.isPromise(Promise.resolve());      // true
types.isRegExp(/a/);                     // true
types.isDate(new Date());                // true
types.isAsyncFunction(async () => {});   // true
types.isGeneratorFunction(function* () {});
types.isMap(new Map());
types.isTypedArray(new Uint8Array());
types.isArrayBuffer(new ArrayBuffer(1));
types.isProxy(new Proxy({}, {}));
types.isNativeError(new Error());
```

`util.types.isPromise` works for real Promises; to detect thenables use `typeof x?.then === 'function'`.

### 9.2 Deep equality

```js
util.isDeepStrictEqual({ a: [1] }, { a: [1] });     // true
util.isDeepStrictEqual([1], ['1']);                 // false (strict)
```

For tests prefer `node:assert/strict` (`assert.deepStrictEqual`) which prints diffs.

### 9.3 `util.inherits` and mixins

Legacy: `util.inherits(Child, Parent)`. Today use `class Child extends Parent`.

### 9.4 `util.getSystemErrorName`

```js
util.getSystemErrorName(-2);     // 'ENOENT'
```

### 9.5 `util.toUSVString` and `util.isArray`

Rarely needed. `Array.isArray` is the right check; `util.isArray` is deprecated.

### 9.6 `util.MIMEType`

```js
const m = new util.MIMEType('text/html; charset=utf-8');
m.essence;                 // 'text/html'
m.params.get('charset');   // 'utf-8'
```

---

## 10. TextEncoder and TextDecoder

Globals for converting between strings and UTF-8 bytes.

### 10.1 Encoding

```js
const te = new TextEncoder();            // always UTF-8
te.encode('héé€');
// Uint8Array(8) [104, 195, 169, 195, 169, 226, 130, 172]
```

Characters use 1 to 4 bytes: `h` is 1, `é` is 2, `€` is 3.

### 10.2 Decoding

```js
const td = new TextDecoder();            // 'utf-8' by default
td.decode(new Uint8Array([104, 195, 169]));      // 'hé'
```

Other labels: `new TextDecoder('utf-16le')`, `'latin1'`, `'windows-1252'` (full ICU builds).

### 10.3 `encodeInto`

Writes into an existing buffer without allocating:

```js
te.encodeInto('ab', new Uint8Array(4));    // { read: 2, written: 2 }
```

### 10.4 Streaming decode

When chunks may split a multibyte character, use `{ stream: true }`:

```js
const dec = new TextDecoder();
const bytes = te.encode('€');                       // 3 bytes
let s = dec.decode(bytes.subarray(0, 2), { stream: true });   // '' (incomplete)
s += dec.decode(bytes.subarray(2));                            // '€'
```

### 10.5 Options

```js
new TextDecoder('utf-8', { fatal: true });      // throw on invalid bytes
new TextDecoder('utf-8', { ignoreBOM: true });  // keep BOM
```

### 10.6 Versus Buffer

`Buffer.from('x')` and `buf.toString()` also convert, and `Buffer` is a `Uint8Array` subclass. `TextEncoder`/`TextDecoder` are the portable (browser compatible) options. See the buffers note.

### 10.7 Also handy: btoa, atob

```js
btoa('hello');          // 'aGVsbG8='
atob('aGVsbG8=');       // 'hello'
```

Only for Latin-1 strings. For arbitrary text use `Buffer.from(s).toString('base64')`.

---

## 11. AbortController and AbortSignal

A standard mechanism to **cancel** asynchronous operations.

### 11.1 Anatomy

- `AbortController` has a `signal` and an `abort(reason)` method.
- `AbortSignal` is passed to operations; they listen for `abort`.

```js
const ac = new AbortController();
ac.signal.addEventListener('abort', () => {
  console.log('aborted', ac.signal.reason.name);
});
ac.abort();                  // prints: aborted AbortError
ac.signal.aborted;           // true
```

The default `reason` is a `DOMException` with `name: 'AbortError'`. You can pass your own: `ac.abort(new Error('user cancelled'))`.

### 11.2 Passing the signal

Many Node APIs accept `{ signal }`:

```js
const ac = new AbortController();
const p = fetch('https://example.com', { signal: ac.signal });
setTimeout(() => ac.abort(), 100);
try { await p; } catch (e) { console.log(e.name); }   // AbortError
```

Also: `fs/promises` (`readFile`, `watch`), `timers/promises`, `events.once/on`, `child_process.spawn`, `http.request`, `stream.pipeline`, `readline` question.

### 11.3 Timers

```js
import { setTimeout as delay } from 'node:timers/promises';

try {
  await delay(1000, null, { signal: AbortSignal.abort() });
} catch (e) {
  console.log(e.name, e.code);       // AbortError ABORT_ERR
}
```

### 11.4 Built-in shortcuts

```js
AbortSignal.timeout(5000);               // aborts with TimeoutError after 5 s
AbortSignal.abort('reason');             // already aborted signal
AbortSignal.any([sigA, sigB]);           // aborts when any of them does
```

Combine user cancel and timeout:

```js
const res = await fetch(url, {
  signal: AbortSignal.any([userSignal, AbortSignal.timeout(3000)]),
});
```

Note: a signal from `AbortSignal.timeout()` that nothing references may be garbage collected without firing; keep a reference if you only listen manually.

### 11.5 Checking inside your own code

```js
async function work(signal) {
  for (let i = 0; i < 1e6; i++) {
    signal.throwIfAborted();             // throws signal.reason if aborted
    await step(i);
  }
}
```

Making your own function cancellable:

```js
function sleep(ms, { signal } = {}) {
  return new Promise((resolve, reject) => {
    if (signal?.aborted) return reject(signal.reason);
    const t = setTimeout(resolve, ms);
    signal?.addEventListener('abort', () => {
      clearTimeout(t);
      reject(signal.reason);
    }, { once: true });
  });
}
```

### 11.6 Rules

1. A signal can be aborted **once**; a controller cannot be reset. Create a new one for each operation.
2. Aborting does not stop code that ignores the signal.
3. Always remove listeners (`{ once: true }`) to avoid leaks on long-lived signals.
4. Distinguish abort from other failures: `err.name === 'AbortError'`.
5. Cancelling a timeout reason: `signal.reason.name === 'TimeoutError'`.

---

## 12. structuredClone

A global **deep copy** using the structured clone algorithm (same as `postMessage`).

### 12.1 Basics

```js
const original = { n: 1, nested: { arr: [1, 2] } };
const copy = structuredClone(original);
copy.nested.arr.push(3);
original.nested.arr;      // [1, 2]  (unchanged)
```

### 12.2 What it supports (verified)

```js
const o = { d: new Date(0), m: new Map([[1, { a: 1 }]]), s: new Set([1]) };
o.self = o;                               // circular reference
const c = structuredClone(o);
c.d instanceof Date;      // true
c.m.get(1);               // { a: 1 }
c.self === c;             // true (cycle preserved)
c !== o;                  // true
```

Supported: primitives, plain objects, arrays, `Date`, `RegExp`, `Map`, `Set`, `ArrayBuffer`, typed arrays, `Error` (limited), `BigInt`, boxed primitives, circular references.

### 12.3 What it cannot clone

```js
try { structuredClone({ f() {} }); }
catch (e) { console.log(e.name); }        // DataCloneError
```

- Functions, DOM nodes, symbols as values: `DataCloneError`.
- Class instances lose their prototype: you get a plain object.
- Getters/setters become plain data; property descriptors are not preserved.

### 12.4 Versus `JSON.parse(JSON.stringify(x))`

```js
JSON.parse(JSON.stringify({ d: new Date(0), u: undefined }));
// { d: '1970-01-01T00:00:00.000Z' }     Date became a string, undefined vanished
```

JSON loses `Date`, `Map`, `Set`, `undefined`, `NaN`/`Infinity` and throws on cycles. `structuredClone` is better for plain data.

### 12.5 Transfer instead of copy

```js
const buf = new ArrayBuffer(1024);
const moved = structuredClone(buf, { transfer: [buf] });
buf.byteLength;           // 0  (detached)
moved.byteLength;         // 1024
```

This is how `worker_threads` pass big binary data without copying.

### 12.6 Shallow vs deep

Spread `{ ...obj }` and `Object.assign` only copy the first level. Use `structuredClone` when nested data must be independent.

---

## 13. The readline Module

Reads a stream **line by line**: interactive prompts, large text files, stdin processing.

### 13.1 Async iteration over a file

```js
import readline from 'node:readline';
import fs from 'node:fs';

const rl = readline.createInterface({
  input: fs.createReadStream('app.log'),
  crlfDelay: Infinity,                 // treat \r\n as one line break
});

let errors = 0;
for await (const line of rl) {
  if (line.includes('ERROR')) errors++;
}
console.log(errors);
```

### 13.2 Interactive prompts (promise version)

```js
import readline from 'node:readline/promises';
import { stdin as input, stdout as output } from 'node:process';

const rl = readline.createInterface({ input, output });
const name = await rl.question('Your name? ');
console.log(`Hello, ${name}`);
rl.close();                        // required, or the process will keep waiting
```

With a timeout:

```js
const answer = await rl.question('Continue? ', { signal: AbortSignal.timeout(5000) });
```

### 13.3 Events

```js
const rl = readline.createInterface({ input: process.stdin });
rl.on('line', (line) => console.log('got:', line));
rl.on('close', () => console.log('input ended'));
```

`close` fires on end of input or `Ctrl+D`. `SIGINT` (Ctrl+C) emits a `SIGINT` event on the interface when listened for.

### 13.4 Prompt loop

```js
const rl = readline.createInterface({ input, output, prompt: '> ' });
rl.prompt();
rl.on('line', (line) => {
  if (line.trim() === 'exit') return rl.close();
  console.log(`you said ${line}`);
  rl.prompt();
});
```

### 13.5 Processing piped stdin

```bash
cat data.txt | node sum.js
```

```js
let sum = 0;
for await (const line of readline.createInterface({ input: process.stdin })) {
  sum += Number(line) || 0;
}
console.log(sum);
```

### 13.6 Cursor and screen helpers

```js
readline.clearLine(process.stdout, 0);
readline.cursorTo(process.stdout, 0);
process.stdout.write('progress 42%');       // overwrites the same line
```

### 13.7 Pitfalls

- Forgetting `rl.close()` leaves the process hanging.
- Attaching `for await` after some lines have already been emitted can miss them. Attach listeners immediately after creating the interface.
- Reading huge files with `readFile` + `split('\n')` loads everything in memory; readline streams it.
- On Windows, set `crlfDelay: Infinity`.

---

## 14. Other Handy Globals and Helpers

### 14.1 `timers/promises`

```js
import { setTimeout as sleep, setImmediate as tick, setInterval as every } from 'node:timers/promises';
await sleep(100);
for await (const _ of every(1000)) { /* each second */ break; }
```

### 14.2 `performance`

```js
const t0 = performance.now();
await work();
console.log(`${(performance.now() - t0).toFixed(1)} ms`);
```

### 14.3 `crypto.randomUUID`

```js
crypto.randomUUID();      // global crypto in Node 22
```

### 14.4 `queueMicrotask`

```js
queueMicrotask(() => console.log('soon'));
```

### 14.5 `process` essentials

```js
process.argv;          // ['node', 'script', ...args]
process.env.HOME;
process.exitCode = 1;  // prefer over process.exit() so output can flush
process.platform;
process.uptime();
```

### 14.6 `fetch`, `Blob`, `FormData`, `BroadcastChannel`

All available as globals in Node 22, mirroring the browser.

### 14.7 `node:assert`

```js
import assert from 'node:assert/strict';
assert.deepEqual({ a: 1 }, { a: 1 });
```

---

## 15. Putting It Together: A Small CLI

A tool that lists files over a size limit, using `parseArgs`, `path`, `os`, `URL`-free fs, and `AbortSignal`.

```js
#!/usr/bin/env node
import { parseArgs, styleText } from 'node:util';
import fsp from 'node:fs/promises';
import path from 'node:path';
import os from 'node:os';

const { values, positionals } = parseArgs({
  allowPositionals: true,
  options: {
    min:  { type: 'string', short: 'm', default: '1048576' },
    help: { type: 'boolean', short: 'h' },
  },
});

if (values.help || positionals.length === 0) {
  console.log('usage: bigfiles [-m bytes] <dir>');
  process.exit(values.help ? 0 : 2);
}

const root = path.resolve(positionals[0].replace(/^~/, os.homedir()));
const min = Number(values.min);

async function* walk(dir) {
  for (const e of await fsp.readdir(dir, { withFileTypes: true })) {
    const p = path.join(dir, e.name);
    if (e.isDirectory()) yield* walk(p);
    else if (e.isFile()) yield p;
  }
}

for await (const f of walk(root)) {
  const { size } = await fsp.stat(f);
  if (size >= min) {
    console.log(styleText('yellow', String(size).padStart(10)), path.relative(root, f));
  }
}
```

---

## 16. Pitfalls and Best Practices

1. Use `path.join`/`path.resolve` instead of manual separators; use `fileURLToPath` for `import.meta.url`.
2. Validate user-supplied path segments against traversal with `path.relative`.
3. Use the `node:` prefix for core modules.
4. Use WHATWG `URL`; never build query strings by hand; always provide a base for relative strings.
5. Check `URL.canParse` (or try/catch) when parsing untrusted input.
6. `promisify` only works with `(err, value)` last-callback functions; bind methods.
7. Prefer native promise APIs (`fs/promises`, `timers/promises`) over `promisify`.
8. `util.inspect` default depth is 2; use `depth: null` or `console.dir` when objects look truncated.
9. `parseArgs` returns strings; convert numbers and handle `strict` errors yourself.
10. Every `AbortController` is single use; always pass signals down to the operations.
11. `structuredClone` cannot copy functions and drops prototypes.
12. Close `readline` interfaces or the process never exits.
13. `os.cpus().length` can overcount in containers; prefer `os.availableParallelism()`.
14. Do not log full URLs that may contain credentials or tokens in the query string.

---

## Quick Cheat Sheet

```js
// path
path.join('a', 'b');            path.resolve('x');
path.basename(p, '.js');        path.dirname(p);        path.extname(p);
path.parse(p);                  path.format(obj);       path.relative(a, b);
path.sep;                       path.delimiter;

// os
os.platform(); os.arch(); os.homedir(); os.tmpdir(); os.EOL;
os.availableParallelism(); os.totalmem(); os.freemem(); os.hostname();

// URL
const u = new URL('/p?x=1', 'https://a.com');
u.searchParams.set('y', '2');   URL.canParse(s);
fileURLToPath(url);             pathToFileURL(path);

// util
promisify(fn);   callbackify(asyncFn);
inspect(o, { depth: null });    format('%s %d %j', a, b, c);
parseArgs({ options, allowPositionals: true });
types.isPromise(x);             isDeepStrictEqual(a, b);

// misc globals
new TextEncoder().encode(s);    new TextDecoder().decode(u8);
const ac = new AbortController(); ac.abort(); ac.signal;
AbortSignal.timeout(ms);        AbortSignal.any([a, b]);
structuredClone(obj);
readline.createInterface({ input }); for await (const line of rl) {}
```

| Task | Tool |
|---|---|
| absolute path | `path.resolve` |
| script folder in ESM | `import.meta.dirname` |
| query params | `URLSearchParams` |
| callback to promise | `util.promisify` |
| deep print | `util.inspect(o, { depth: null })` |
| CLI flags | `util.parseArgs` |
| cancel async | `AbortController` |
| deep copy | `structuredClone` |
| line-by-line input | `readline` |

---

## Practice Questions

**1. What is the difference between `path.join` and `path.resolve`?**

<details><summary>Answer</summary>

`join` concatenates segments and normalizes; the result may be relative. `resolve` always returns an absolute path, processing right to left and prepending `process.cwd()` if needed. An absolute segment resets `resolve` (`resolve('/a','/b')` is `/b`) but not `join` (`join('/a','/b')` is `/a/b`).
</details>

**2. How do you get the equivalent of `__dirname` in an ES module?**

<details><summary>Answer</summary>

`path.dirname(fileURLToPath(import.meta.url))`, or on Node 20.11+ and 22, `import.meta.dirname`.
</details>

**3. Why should you use `url.searchParams.set('q', value)` instead of string concatenation?**

<details><summary>Answer</summary>

It percent-encodes the value correctly (`a b&c` becomes `a+b%26c`), preventing broken queries and injection of extra parameters.
</details>

**4. What does `util.promisify(fn)` require of `fn`, and how do you handle a method that uses `this`?**

<details><summary>Answer</summary>

`fn` must take a callback as its last argument with the signature `(err, value)`. For methods, bind first: `promisify(obj.method.bind(obj))`, because the wrapper loses `this`.
</details>

**5. `console.log(obj)` prints `[Object]` for deep levels. How do you see everything?**

<details><summary>Answer</summary>

`util.inspect` defaults to depth 2. Use `console.dir(obj, { depth: null })` or `util.inspect(obj, { depth: null })`.
</details>

**6. How does `parseArgs` treat `--no-color`?**

<details><summary>Answer</summary>

It does not implement negation automatically. Unless you define an option named `no-color`, strict mode throws `ERR_PARSE_ARGS_UNKNOWN_OPTION`; if defined it appears as its own key.
</details>

**7. Why is `TextDecoder.decode(chunk, { stream: true })` needed when decoding chunks?**

<details><summary>Answer</summary>

A multibyte UTF-8 character can be split across chunks. With `stream: true` the decoder holds incomplete bytes until the next chunk instead of emitting replacement characters.
</details>

**8. Can you reuse an `AbortController` after calling `abort()`?**

<details><summary>Answer</summary>

No. The signal stays aborted permanently. Create a new controller per operation. Use `AbortSignal.timeout(ms)` and `AbortSignal.any([...])` to combine cancellation sources.
</details>

**9. Name three things `JSON.parse(JSON.stringify(x))` breaks that `structuredClone` preserves.**

<details><summary>Answer</summary>

`Date` (becomes a string), `Map`/`Set` (become `{}`), `undefined` and `NaN`/`Infinity` values, and circular references (JSON throws). `structuredClone` keeps all of them, but cannot clone functions.
</details>

**10. Why might a script using `readline.question` never exit?**

<details><summary>Answer</summary>

The interface keeps `stdin` open and the event loop alive until `rl.close()` is called (or input ends). Always close the interface when finished.
</details>
