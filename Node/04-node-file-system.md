# Node.js File System (`fs`)

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Three Flavours of the fs API](#1-three-flavours-of-the-fs-api)
2. [Reading Files](#2-reading-files)
3. [Writing and Appending Files](#3-writing-and-appending-files)
4. [Paths and the Current Directory](#4-paths-and-the-current-directory)
5. [Working with Directories](#5-working-with-directories)
6. [File Metadata with stat](#6-file-metadata-with-stat)
7. [Checking Existence and Access](#7-checking-existence-and-access)
8. [Copy, Move, Rename and Delete](#8-copy-move-rename-and-delete)
9. [Streams Pointer](#9-streams-pointer)
10. [Watching Files](#10-watching-files)
11. [Permissions and Modes](#11-permissions-and-modes)
12. [Glob Matching](#12-glob-matching)
13. [FileHandle in Depth](#13-filehandle-in-depth)
14. [Atomic Writes and Safe Updates](#14-atomic-writes-and-safe-updates)
15. [Error Codes](#15-error-codes)
16. [Common Recipes](#16-common-recipes)
17. [Pitfalls and Best Practices](#17-pitfalls-and-best-practices)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. Three Flavours of the fs API

The `node:fs` module talks to the operating system's file system. Almost every operation exists in **three forms**:

| Flavour | Example | Returns | Blocks the event loop? |
|---|---|---|---|
| Synchronous | `fs.readFileSync(p)` | the value (or throws) | Yes |
| Callback | `fs.readFile(p, cb)` | nothing, calls `cb(err, data)` | No |
| Promise | `fsp.readFile(p)` | `Promise<data>` | No |

```js
import fs from 'node:fs';              // sync + callback (+ fs.promises)
import fsp from 'node:fs/promises';    // promise API (same as fs.promises)
```

### 1.1 Synchronous

```js
try {
  const text = fs.readFileSync('config.json', 'utf8');
  console.log(text.length);
} catch (err) {
  console.error(err.code);   // e.g. ENOENT
}
```

Simple and ideal for **start-up code** (reading config once, CLI scripts). Never use in a request handler of a server: the whole process is frozen while the disk works.

### 1.2 Callback

```js
fs.readFile('config.json', 'utf8', (err, text) => {
  if (err) return console.error(err.code);
  console.log(text.length);
});
console.log('this prints first');
```

The callback is **error-first**: `err` is `null` on success.

### 1.3 Promises (preferred for new code)

```js
try {
  const text = await fsp.readFile('config.json', 'utf8');
} catch (err) {
  console.error(err.code);
}
```

Promises compose with `async/await`, `Promise.all`, `try/catch`, and `AbortSignal`.

### 1.4 Naming rule

- `xxxSync` is synchronous.
- `xxx(..., cb)` is callback.
- `fsp.xxx(...)` is promise-based.

Important detail: the callback and promise versions run the actual syscall on the **libuv thread pool** (see the event loop note), so many of them can overlap. Sync versions run on the main thread.

### 1.5 Never mix up what is async

```js
// BUG: readFile is async, content is undefined here
let content;
fs.readFile('a.txt', 'utf8', (e, d) => { content = d; });
console.log(content);        // undefined
```

---

## 2. Reading Files

### 2.1 Read the whole file

```js
const buf  = await fsp.readFile('a.txt');          // Buffer
const text = await fsp.readFile('a.txt', 'utf8');  // string
const text2 = await fsp.readFile('a.txt', { encoding: 'utf8' });
```

Without an encoding you receive a `Buffer` (raw bytes). With `'utf8'` you receive a string. Always specify the encoding for text, and leave it off for binary data such as images.

### 2.2 Parse JSON

```js
const cfg = JSON.parse(await fsp.readFile('config.json', 'utf8'));
```

Handle both failure kinds separately:

```js
try {
  cfg = JSON.parse(await fsp.readFile(p, 'utf8'));
} catch (e) {
  if (e.code === 'ENOENT') cfg = {};             // file missing: use defaults
  else if (e instanceof SyntaxError) throw new Error('config is not valid JSON');
  else throw e;
}
```

For static JSON you may also use `import cfg from './c.json' with { type: 'json' }` (ESM).

### 2.3 Reading line by line

Loading a 5 GB log with `readFile` will exhaust memory. Use `readline` over a stream:

```js
import readline from 'node:readline';

const rl = readline.createInterface({
  input: fs.createReadStream('big.log'),
  crlfDelay: Infinity,
});
for await (const line of rl) {
  if (line.includes('ERROR')) console.log(line);
}
```

Or the shorter FileHandle helper:

```js
const fh = await fsp.open('big.log');
for await (const line of fh.readLines()) { /* ... */ }
```

### 2.4 Reading part of a file

```js
const fh = await fsp.open('data.bin', 'r');
const { bytesRead, buffer } = await fh.read(Buffer.alloc(5), 0, 5, 0);
//                       target, offset in buffer, length, position in file
console.log(bytesRead, buffer.toString());   // 5 'hello'
await fh.close();
```

### 2.5 `readFile` limits

`readFile` loads everything into memory (and Buffers have a maximum size, about 2 GiB on 64-bit builds for `readFile`). For large files use streams (section 9).

### 2.6 Reading with an `AbortSignal`

```js
const ac = new AbortController();
setTimeout(() => ac.abort(), 50);
try {
  await fsp.readFile('big.bin', { signal: ac.signal });
} catch (e) {
  console.log(e.name);   // AbortError (if it had not finished)
}
```

Abort only stops further chunked reading; it cannot cancel a syscall already running.

---

## 3. Writing and Appending Files

### 3.1 `writeFile` replaces the whole file

```js
await fsp.writeFile('out.txt', 'hello\n');            // creates or truncates
await fsp.writeFile('out.bin', Buffer.from([1, 2, 3]));
await fsp.writeFile('data.json', JSON.stringify(obj, null, 2));
```

If the file exists it is **truncated first**. A crash in the middle leaves a half-written file (see atomic writes, section 14).

### 3.2 `appendFile` adds to the end

```js
await fsp.appendFile('out.txt', 'world\n');
console.log(JSON.stringify(await fsp.readFile('out.txt', 'utf8')));
// "hello\nworld\n"
```

### 3.3 Flags

The `flag` option controls the open mode.

| Flag | Meaning |
|---|---|
| `'r'` | read, error if missing (default for reads) |
| `'r+'` | read and write, error if missing |
| `'w'` | write, create or truncate (default for writeFile) |
| `'wx'` | write, **fail if exists** (`EEXIST`) |
| `'a'` | append, create if missing (default for appendFile) |
| `'ax'` | append, fail if exists |
| `'a+'` | read and append |

```js
try {
  await fsp.writeFile('lock', String(process.pid), { flag: 'wx' });
  console.log('lock acquired');
} catch (e) {
  if (e.code === 'EEXIST') console.log('someone else holds the lock');
}
```

`wx` is a classic way to implement a simple lock file, because the check and creation happen atomically in the kernel.

### 3.4 Other write options

```js
await fsp.writeFile('secret.txt', 'x', { mode: 0o600, encoding: 'utf8' });
await fsp.writeFile('big.txt', asyncIterableOfChunks);   // also accepts (async) iterables
```

`mode` only applies when the file is **created**, and is filtered by the process `umask`.

### 3.5 Sync and callback equivalents

```js
fs.writeFileSync('o.txt', 'a');
fs.appendFileSync('o.txt', 'b');
fs.writeFile('o.txt', 'a', (err) => { if (err) throw err; });
```

### 3.6 Write many lines

```js
const lines = ['a', 'b', 'c'];
await fsp.writeFile('lines.txt', lines.join('\n') + '\n');
```

For millions of lines use a write stream and respect backpressure (see the streams note).

### 3.7 Truncate

```js
await fsp.truncate('log.txt', 0);        // empty the file, keep inode
await fsp.truncate('log.txt', 100);      // keep first 100 bytes
```

### 3.8 Is the data really on disk?

`writeFile` finishing means the OS accepted the data, not that it reached the physical disk. For durability call `fsync` on a FileHandle:

```js
const fh = await fsp.open('journal.log', 'a');
await fh.write('record\n');
await fh.sync();        // flush to disk
await fh.close();
```

---

## 4. Paths and the Current Directory

### 4.1 Relative paths resolve against `process.cwd()`

```js
fs.readFileSync('data.txt');    // looks in process.cwd(), NOT next to your script!
```

`cwd` is where you launched `node`, which differs between `npm start`, a cron job, and a test runner.

### 4.2 Anchor paths to the script

CommonJS:

```js
const p = path.join(__dirname, 'data.txt');
```

ES modules:

```js
import { fileURLToPath } from 'node:url';
import path from 'node:path';
const __dirname = path.dirname(fileURLToPath(import.meta.url));
// Node 20.11+ / 22: also import.meta.dirname and import.meta.filename
const p = path.join(import.meta.dirname, 'data.txt');
```

### 4.3 fs also accepts `file:` URLs and Buffers

```js
fs.readFileSync(new URL('./data.txt', import.meta.url), 'utf8');
```

### 4.4 Never build paths by string concatenation

```js
'dir' + '/' + name        // breaks on Windows and with trailing slashes
path.join('dir', name)    // correct
```

### 4.5 Path traversal safety

If `name` comes from a user, `path.join(base, name)` with `name = '../../etc/passwd'` escapes `base`. Guard it:

```js
function safeJoin(base, name) {
  const full = path.resolve(base, name);
  if (full !== base && !full.startsWith(base + path.sep)) throw new Error('forbidden');
  return full;
}
```

(Resolve the base first; for symlink safety also compare `fsp.realpath` results.)

---

## 5. Working with Directories

### 5.1 Create

```js
await fsp.mkdir('logs');                              // error if exists (EEXIST) or parent missing (ENOENT)
await fsp.mkdir('a/b/c', { recursive: true });        // like mkdir -p, no error if exists
```

With `recursive: true` the promise resolves to the **first directory created** (or `undefined` if nothing was created), which is useful for knowing whether you made it.

### 5.2 List

```js
const names = await fsp.readdir('.');                       // ['a.txt', 'src', ...]
const ents  = await fsp.readdir('.', { withFileTypes: true });
for (const e of ents) {
  console.log(e.name, e.isDirectory() ? 'dir' : 'file');
}
```

`withFileTypes` returns `Dirent` objects, avoiding one `stat` call per entry. Each Dirent also has `isFile()`, `isSymbolicLink()`, `parentPath`.

Recursive listing:

```js
const all = await fsp.readdir('.', { recursive: true });
// [ 'a.txt', 'p', 'p/q', 'x', 'x/y', 'x/y/b.js', 'x/y/z' ]  (order not guaranteed)
```

### 5.3 Streaming a huge directory

```js
const dir = await fsp.opendir('.');
for await (const ent of dir) console.log(ent.name);   // auto-closes at the end
```

### 5.4 Remove

```js
await fsp.rmdir('empty-dir');                 // only empty dirs
// non-empty -> ENOTEMPTY
await fsp.rm('dir', { recursive: true, force: true });   // like rm -rf
```

`force: true` ignores a missing path. `rm` without `recursive` refuses directories (`ERR_FS_EISDIR`).

### 5.5 Temporary directories

```js
import os from 'node:os';
const tmp = await fsp.mkdtemp(path.join(os.tmpdir(), 'myapp-'));
// /var/folders/.../myapp-AbC123
// ... use it ...
await fsp.rm(tmp, { recursive: true, force: true });
```

Newer Node versions also support `await using` with disposable temp dirs in some libraries; the manual try/finally cleanup is always safe:

```js
const tmp = await fsp.mkdtemp(path.join(os.tmpdir(), 'x-'));
try { /* work */ } finally { await fsp.rm(tmp, { recursive: true, force: true }); }
```

### 5.6 Walk a tree manually

```js
async function* walk(dir) {
  for (const e of await fsp.readdir(dir, { withFileTypes: true })) {
    const full = path.join(dir, e.name);
    if (e.isDirectory()) yield* walk(full);
    else yield full;
  }
}
for await (const f of walk('src')) console.log(f);
```

### 5.7 Current directory helpers

```js
process.cwd();            // where am I
process.chdir('/tmp');    // changes for the whole process (avoid in libraries)
```

---

## 6. File Metadata with stat

### 6.1 Basic usage

```js
const st = await fsp.stat('a.txt');
console.log(st.size);            // 12   (bytes)
console.log(st.isFile());        // true
console.log(st.isDirectory());   // false
console.log(st.mtime);           // Date of last content modification
console.log(st.mtimeMs);         // same, in ms since epoch
console.log((st.mode & 0o777).toString(8));   // '644'
```

### 6.2 Useful fields

| Field | Meaning |
|---|---|
| `size` | size in bytes |
| `mode` | type + permission bits |
| `uid`, `gid` | owner |
| `atime` | last access |
| `mtime` | last content change |
| `ctime` | last inode (metadata) change |
| `birthtime` | creation time (not on every file system) |
| `ino`, `dev` | identity of the file on the device |
| `nlink` | number of hard links |

### 6.3 stat vs lstat

- `stat` follows symbolic links and describes the **target**.
- `lstat` describes the **link itself**.

```js
const l = await fsp.lstat('link');
if (l.isSymbolicLink()) console.log(await fsp.readlink('link'));
```

### 6.4 Type checks

`isFile()`, `isDirectory()`, `isSymbolicLink()` (lstat only), `isFIFO()`, `isSocket()`, `isBlockDevice()`, `isCharacterDevice()`.

### 6.5 Without throwing

```js
const st = await fsp.stat('maybe.txt').catch(() => null);
const st2 = fs.statSync('maybe.txt', { throwIfNoEntry: false });   // undefined if missing
```

### 6.6 BigInt stats

```js
const big = await fsp.stat('a.txt', { bigint: true });   // size, mtimeNs are bigint
```

### 6.7 Change timestamps

```js
await fsp.utimes('a.txt', new Date(), new Date('2020-01-01'));   // atime, mtime
```

### 6.8 Total size of a directory

```js
async function dirSize(dir) {
  let total = 0;
  for (const e of await fsp.readdir(dir, { withFileTypes: true })) {
    const p = path.join(dir, e.name);
    total += e.isDirectory() ? await dirSize(p) : (await fsp.stat(p)).size;
  }
  return total;
}
```

---

## 7. Checking Existence and Access

### 7.1 The right way

Avoid "check then act" (a **TOCTOU** race: the file may change between the check and the use). Just try the operation and handle the error:

```js
try {
  const data = await fsp.readFile(p, 'utf8');
} catch (e) {
  if (e.code !== 'ENOENT') throw e;
  // handle missing
}
```

### 7.2 When you really need a boolean

```js
fs.existsSync('a.txt');                  // true/false, never throws
await fsp.access('a.txt');               // resolves or rejects
await fsp.access('a.txt', fs.constants.R_OK | fs.constants.W_OK);
```

`fs.exists` (callback) is deprecated. `fsp.exists` does not exist.

```js
async function exists(p) {
  try { await fsp.access(p); return true; } catch { return false; }
}
```

### 7.3 Constants

`F_OK` (exists), `R_OK`, `W_OK`, `X_OK`.

---

## 8. Copy, Move, Rename and Delete

### 8.1 Copy a file

```js
await fsp.copyFile('a.txt', 'b.txt');
await fsp.copyFile('a.txt', 'b.txt', fs.constants.COPYFILE_EXCL);   // fail if b.txt exists
```

### 8.2 Copy a directory tree: `fs.cp` (stable in Node 22)

```js
await fsp.cp('src', 'backup', { recursive: true });
await fsp.cp('src', 'backup', {
  recursive: true,
  force: false,                  // do not overwrite existing files
  errorOnExist: true,            // throw instead of silently skipping
  filter: (src, dest) => !src.includes('node_modules'),
  preserveTimestamps: true,
});
```

Without `recursive: true`, copying a directory throws `ERR_FS_EISDIR`.

Verified output of copying `x/` (containing `y/b.js` and `y/z/`) into `x2`:

```
[ 'y', 'y/b.js', 'y/z' ]
```

### 8.3 Move and rename

```js
await fsp.rename('old.txt', 'new.txt');
await fsp.rename('a.txt', 'sub/a.txt');       // move within the same file system
```

`rename` overwrites an existing destination (on POSIX) silently. Across devices (different mounts) it fails with `EXDEV`; fall back to copy then delete:

```js
async function move(src, dest) {
  try {
    await fsp.rename(src, dest);
  } catch (e) {
    if (e.code !== 'EXDEV') throw e;
    await fsp.cp(src, dest, { recursive: true });
    await fsp.rm(src, { recursive: true });
  }
}
```

### 8.4 Delete a file

```js
await fsp.unlink('a.txt');                     // ENOENT if missing
await fsp.rm('a.txt', { force: true });        // no error if missing
```

### 8.5 Links

```js
await fsp.symlink('target.txt', 'link.txt');   // symbolic link
await fsp.link('a.txt', 'hard.txt');           // hard link (same inode)
await fsp.readlink('link.txt');                // 'target.txt'
await fsp.realpath('link.txt');                // absolute, symlinks resolved
```

### 8.6 Dangers of `rm -rf` style calls

```js
await fsp.rm(userInput, { recursive: true, force: true });   // DANGEROUS if userInput is '' or '/'
```

Always validate the path is inside the directory you expect (use `safeJoin`).

---

## 9. Streams Pointer

For files too big to hold in memory, use streams. The deep treatment is in `09-node-buffers-and-streams.md`; here is the minimum.

```js
import { pipeline } from 'node:stream/promises';

await pipeline(
  fs.createReadStream('big.csv'),
  fs.createWriteStream('copy.csv'),
);
```

Compressing on the fly:

```js
import zlib from 'node:zlib';
await pipeline(
  fs.createReadStream('app.log'),
  zlib.createGzip(),
  fs.createWriteStream('app.log.gz'),
);
```

Rules of thumb:

- Whole file small (below tens of MB) and you need all of it: `readFile`.
- Big file or you can process chunk by chunk: streams.
- Always use `pipeline` instead of bare `.pipe()` to get error handling and cleanup.
- Stream options: `createReadStream(p, { start, end, highWaterMark, encoding })`; byte ranges are inclusive.

```js
fs.createReadStream('video.mp4', { start: 0, end: 1023 });   // first 1024 bytes
```

Append with a stream:

```js
const out = fs.createWriteStream('log.txt', { flags: 'a' });
out.write('line\n');
out.end();
```

---

## 10. Watching Files

### 10.1 `fs.watch`

Uses native OS notifications (inotify, FSEvents, ReadDirectoryChangesW).

```js
import { watch } from 'node:fs/promises';

const ac = new AbortController();
setTimeout(() => ac.abort(), 10_000);

try {
  for await (const ev of watch('src', { recursive: true, signal: ac.signal })) {
    console.log(ev.eventType, ev.filename);     // 'change' | 'rename'
  }
} catch (e) {
  if (e.name !== 'AbortError') throw e;
}
```

Callback version:

```js
const w = fs.watch('src', { recursive: true }, (eventType, filename) => {
  console.log(eventType, filename);
});
w.close();
```

### 10.2 Quirks

- Only two event types: `change` and `rename`. A new or deleted file is `rename`.
- Editors save by writing a temp file then renaming it, giving several events per save. **Debounce**.
- `filename` may be `null` on some platforms.
- `recursive` was unsupported on older Linux; supported on current Node (22).
- Behaviour on network drives and containers can be unreliable.

### 10.3 Debounce example

```js
let timer;
fs.watch('config.json', () => {
  clearTimeout(timer);
  timer = setTimeout(reload, 100);
});
```

### 10.4 `fs.watchFile` (polling)

```js
fs.watchFile('a.txt', { interval: 1000 }, (curr, prev) => {
  if (curr.mtimeMs !== prev.mtimeMs) console.log('changed');
});
fs.unwatchFile('a.txt');
```

Slower and heavier than `watch`, but works everywhere (network file systems).

### 10.5 Node's built-in watch mode

```bash
node --watch app.js          # restart on changes to imported files
node --watch-path=./src app.js
```

---

## 11. Permissions and Modes

### 11.1 The permission model (POSIX)

Each file has owner, group and others, each with read (4), write (2), execute (1). Written in octal.

| Octal | Meaning |
|---|---|
| `0o644` | owner rw, others r (typical file) |
| `0o755` | owner rwx, others rx (typical dir/script) |
| `0o600` | owner rw only (secrets) |
| `0o400` | owner read only |

```js
await fsp.chmod('script.sh', 0o755);
await fsp.chown('a.txt', uid, gid);      // usually needs root
```

### 11.2 Read-only demonstration (verified)

```js
await fsp.writeFile('a.txt', 'data');
await fsp.chmod('a.txt', 0o400);
try {
  await fsp.writeFile('a.txt', 'x');
} catch (e) {
  console.log(e.code);                   // EACCES
}
```

(Running as root bypasses this check.)

### 11.3 Reading the mode

```js
const { mode } = await fsp.stat('a.txt');
console.log((mode & 0o777).toString(8));     // '644'
```

### 11.4 umask

New files get `requested mode & ~umask`. With umask `022`, creating with `0o666` yields `0o644`. `process.umask()` reads it.

### 11.5 Windows

Only the read-only flag is meaningful; `chmod` mostly has no effect for execute bits.

### 11.6 Secrets

Create secret files with `{ mode: 0o600 }` **at creation time**, rather than chmod afterwards, to avoid a window where the file is readable by others.

### 11.7 Node permission model (experimental flag)

Node 22 offers `--experimental-permission` with `--allow-fs-read=...` and `--allow-fs-write=...` to restrict what a process may touch. Useful for running untrusted scripts; treat it as additional hardening, not a sandbox guarantee.

---

## 12. Glob Matching

Node 22 adds `fs.glob`, `fs.globSync` and `fsp.glob` (still flagged experimental, so you may see a warning).

```js
import { glob } from 'node:fs/promises';

for await (const file of glob('**/*.js', { cwd: 'src' })) {
  console.log(file);          // x/y/b.js
}
```

Sync, returning an array:

```js
const files = fs.globSync('src/**/*.{js,ts}');
```

Pattern cheat sheet:

| Pattern | Matches |
|---|---|
| `*` | any chars within one path segment |
| `**` | any number of directories |
| `?` | one character |
| `[abc]` | one of a, b, c |
| `{a,b}` | alternation |

Exclude option:

```js
glob('**/*.js', { cwd: '.', exclude: (name) => name === 'node_modules' });
```

If you need stability on older runtimes, use a library such as `fast-glob` or `tinyglobby`.

---

## 13. FileHandle in Depth

`fsp.open()` returns a `FileHandle`, a wrapper around a numeric file descriptor (fd). Use it when you want repeated reads or writes without reopening, random access, or fine control.

### 13.1 Lifecycle

```js
const fh = await fsp.open('data.txt', 'r+');
try {
  const { size } = await fh.stat();
  const buf = Buffer.alloc(size);
  await fh.read(buf, 0, size, 0);
  await fh.write('X', 0);                     // overwrite first byte
} finally {
  await fh.close();                           // ALWAYS close
}
```

An unclosed handle leaks a descriptor. If garbage collected without close, Node emits a warning and later versions may throw.

### 13.2 Explicit resource management

Node 22 FileHandles are async-disposable, so with a toolchain that supports `await using` (TypeScript 5.2+, newer V8) you can write:

```js
await using fh = await fsp.open('a.txt');   // closed automatically at scope end
```

### 13.3 Useful methods

| Method | Purpose |
|---|---|
| `fh.read(buf, off, len, pos)` | read into a buffer at a position |
| `fh.readFile(enc)` | read the rest of the file |
| `fh.write(data, pos)` | write at a position |
| `fh.writeFile(data)` | replace the content |
| `fh.appendFile(data)` | append |
| `fh.stat()` | metadata |
| `fh.truncate(len)` | resize |
| `fh.sync()` / `fh.datasync()` | flush to disk |
| `fh.readLines()` | async iterator of lines |
| `fh.createReadStream()` / `fh.createWriteStream()` | streams on the handle |
| `fh.readableWebStream()` | web stream |
| `fh.close()` | release the descriptor |

### 13.4 Positions

If `position` is `null` or omitted, reading and writing use the handle's current position and advance it. If a number is given, it is absolute and the current position is not moved.

### 13.5 Reading a file backwards (tail)

```js
async function tail(file, n = 200) {
  const fh = await fsp.open(file, 'r');
  try {
    const { size } = await fh.stat();
    const start = Math.max(0, size - n);
    const { buffer, bytesRead } = await fh.read(Buffer.alloc(size - start), 0, size - start, start);
    return buffer.toString('utf8', 0, bytesRead);
  } finally { await fh.close(); }
}
```

### 13.6 Do not run concurrent writes on the same handle

Multiple unawaited `fh.write` calls on one handle are not guaranteed to be ordered. Await each one, or use a stream which queues writes properly.

### 13.7 Reading lines (verified)

```js
const fh = await fsp.open(f);
for await (const line of fh.readLines()) console.log('line', line);
// line hello
// line world
```

Iterating closes the handle when finished.

### 13.8 Low-level fd API

The callback/sync API also exposes descriptors: `fs.openSync`, `fs.readSync`, `fs.writeSync`, `fs.closeSync`. Same idea, but the numeric fd is yours to close.

```js
const fd = fs.openSync('a.txt', 'r');
const b = Buffer.alloc(4);
fs.readSync(fd, b, 0, 4, 0);
fs.closeSync(fd);
```

---

## 14. Atomic Writes and Safe Updates

### 14.1 The problem

`writeFile` truncates then writes. If the process crashes or the power fails halfway, readers see an empty or partial file. Two writers may interleave.

### 14.2 The write-then-rename pattern

On POSIX, `rename` within one file system is atomic: readers see either the old file or the new one, never a mix.

```js
async function atomicWrite(target, data) {
  const tmp = `${target}.${process.pid}.${Date.now()}.tmp`;   // same directory = same file system
  const fh = await fsp.open(tmp, 'w', 0o600);
  try {
    await fh.writeFile(data);
    await fh.sync();                // data hits the disk before the rename
  } finally {
    await fh.close();
  }
  try {
    await fsp.rename(tmp, target);
  } catch (e) {
    await fsp.rm(tmp, { force: true });
    throw e;
  }
}
```

Key points:

1. Temp file **in the same directory** (rename across devices is `EXDEV` and not atomic).
2. `fsync` the data first.
3. For maximum durability also fsync the parent directory (open it and call `sync`).
4. On Windows, rename onto an open file may fail with `EPERM`/`EBUSY`; use a retry loop or a library like `write-file-atomic`.

### 14.3 Exclusive creation as a mutex

```js
const fh = await fsp.open('app.lock', 'wx');   // throws EEXIST if another process holds it
// ... critical section ...
await fh.close();
await fsp.unlink('app.lock');
```

Stale lock files after a crash are the downside; store the PID and verify the process is alive, or use `proper-lockfile`.

### 14.4 Append-only logs

`appendFile` with small writes is effectively atomic on POSIX when the file is opened with `O_APPEND` (each write lands at the end), so multiple processes can append lines without clobbering one another. Keep each record in a single write call.

### 14.5 Read-modify-write races

```js
// Two requests at once can lose an update:
const n = Number(await fsp.readFile('counter.txt', 'utf8'));
await fsp.writeFile('counter.txt', String(n + 1));
```

Serialize through a queue in-process, use a lock, or use a database.

An in-process serializer:

```js
let chain = Promise.resolve();
function serialized(fn) {
  const run = chain.then(fn);
  chain = run.catch(() => {});   // keep the chain alive after errors
  return run;
}
await serialized(async () => { /* read-modify-write */ });
```

---

## 15. Error Codes

Every fs error is an `Error` with `code`, `errno`, `syscall`, `path`.

Verified example:

```js
try { await fsp.readFile('/tmp/nope'); }
catch (e) { console.log(e.code, e.syscall, e.errno); }
// ENOENT open -2
// message: ENOENT: no such file or directory, open '/tmp/nope'
```

| Code | Meaning | Typical cause |
|---|---|---|
| `ENOENT` | no such file or directory | wrong path, missing parent |
| `EEXIST` | file already exists | `mkdir`, `wx` flag, `COPYFILE_EXCL` |
| `ENOTDIR` | a path part is not a directory | `a.txt/b` |
| `EISDIR` | is a directory | reading or unlinking a dir as a file |
| `ENOTEMPTY` | directory not empty | `rmdir` on a non-empty dir |
| `EACCES` | permission denied | mode bits, ownership |
| `EPERM` | operation not permitted | privileged op, Windows locks |
| `EMFILE` | too many open files (process limit) | opening thousands of files at once |
| `ENFILE` | too many open files (system) | system-wide limit |
| `EBUSY` | resource busy or locked | Windows, mounted dir |
| `EXDEV` | cross-device link | rename across file systems |
| `ENOSPC` | no space left on device | disk full |
| `EROFS` | read-only file system | write on a read-only mount |
| `ELOOP` | too many symlinks | circular links |
| `ENAMETOOLONG` | name too long | path over limits |
| `EPIPE` | broken pipe | writing to a closed pipe |

Node-generated codes start with `ERR_`, for example `ERR_FS_EISDIR` (cp/rm on directory without recursive) and `ERR_INVALID_ARG_TYPE`.

### 15.1 Handling pattern

```js
try {
  await op();
} catch (e) {
  switch (e.code) {
    case 'ENOENT': /* create default */ break;
    case 'EACCES':
    case 'EPERM':  /* tell user about permissions */ break;
    case 'EMFILE': /* back off and retry */ break;
    default: throw e;
  }
}
```

### 15.2 EMFILE and concurrency control

```js
// BAD: opens 100k files simultaneously
await Promise.all(files.map(f => fsp.readFile(f)));

// GOOD: limited concurrency
async function mapLimit(items, limit, fn) {
  const results = [];
  let i = 0;
  const workers = Array.from({ length: limit }, async () => {
    while (i < items.length) {
      const idx = i++;
      results[idx] = await fn(items[idx]);
    }
  });
  await Promise.all(workers);
  return results;
}
await mapLimit(files, 50, f => fsp.readFile(f));
```

Raise the OS limit with `ulimit -n` if needed, but bounding concurrency is the correct fix.

---

## 16. Common Recipes

### 16.1 JSON store with default

```js
async function loadJson(p, fallback = {}) {
  try { return JSON.parse(await fsp.readFile(p, 'utf8')); }
  catch (e) { if (e.code === 'ENOENT') return fallback; throw e; }
}
```

### 16.2 Ensure a directory exists before writing

```js
await fsp.mkdir(path.dirname(file), { recursive: true });
await fsp.writeFile(file, data);
```

### 16.3 Find the newest file

```js
const files = await fsp.readdir(dir);
const stats = await Promise.all(files.map(async f => ({ f, t: (await fsp.stat(path.join(dir, f))).mtimeMs })));
const newest = stats.sort((a, b) => b.t - a.t)[0]?.f;
```

### 16.4 Count lines in a large file

```js
let count = 0;
for await (const _ of readline.createInterface({ input: fs.createReadStream(p) })) count++;
```

### 16.5 Copy with progress

```js
let done = 0;
const total = (await fsp.stat(src)).size;
const rs = fs.createReadStream(src);
rs.on('data', c => { done += c.length; process.stdout.write(`\r${(done / total * 100).toFixed(1)}%`); });
await pipeline(rs, fs.createWriteStream(dest));
```

### 16.6 Delete files older than N days

```js
const cutoff = Date.now() - 7 * 864e5;
for (const f of await fsp.readdir(dir)) {
  const p = path.join(dir, f);
  if ((await fsp.stat(p)).mtimeMs < cutoff) await fsp.rm(p, { recursive: true });
}
```

### 16.7 Hash a file without loading it

```js
import crypto from 'node:crypto';
const hash = crypto.createHash('sha256');
await pipeline(fs.createReadStream(p), hash);
console.log(hash.digest('hex'));
```

### 16.8 Read stdin, write a file

```js
await pipeline(process.stdin, fs.createWriteStream('captured.txt'));
```

### 16.9 Serve a file over HTTP

```js
http.createServer((req, res) => {
  res.setHeader('Content-Type', 'text/plain');
  fs.createReadStream('big.txt').on('error', () => { res.statusCode = 404; res.end(); }).pipe(res);
}).listen(3000);
```

---

## 17. Pitfalls and Best Practices

1. **Use the promise API** in new code; use sync only at start-up or in scripts.
2. **Do not use `existsSync` then read**; handle `ENOENT` instead.
3. **Always close FileHandles** (`try/finally`) and handle stream errors.
4. **Relative paths follow `process.cwd()`**; anchor with `import.meta.dirname` or `__dirname`.
5. **Bound concurrency** when touching many files to avoid `EMFILE`.
6. **Atomic replace for important files**: temp file, fsync, rename.
7. **Validate user-supplied paths** against traversal; do not pass raw input to `rm`.
8. **Specify encoding** for text; otherwise you get a Buffer and `+ ''` conversions can corrupt multibyte characters at chunk boundaries.
9. **Do not use `fs.watch` as your only source of truth**; events are coalesced and platform dependent.
10. **Large files mean streams**, not `readFile`.
11. **Sync calls in a server** stall every connected client.
12. **Windows differences**: path separators, case insensitivity, file locks, limited chmod.
13. **Tests**: use `mkdtemp` directories and clean up in `finally`.
14. **Callback `fs.exists` and `fs.rmdir(recursive)` are deprecated**; use `access` and `rm`.

---

## Quick Cheat Sheet

```js
import fs from 'node:fs';
import fsp from 'node:fs/promises';

await fsp.readFile(p, 'utf8');                      // read text
await fsp.writeFile(p, data);                       // replace
await fsp.appendFile(p, data);                      // append
await fsp.writeFile(p, d, { flag: 'wx' });          // fail if exists
await fsp.mkdir(d, { recursive: true });            // mkdir -p
await fsp.readdir(d, { withFileTypes: true });      // list with types
await fsp.readdir(d, { recursive: true });          // list tree
await fsp.stat(p);                                  // size, mtime, isFile()
await fsp.access(p, fs.constants.R_OK);             // can I read?
await fsp.copyFile(a, b);                           // copy a file
await fsp.cp(a, b, { recursive: true });            // copy a tree
await fsp.rename(a, b);                             // move/rename
await fsp.unlink(p);                                // delete file
await fsp.rm(p, { recursive: true, force: true });  // rm -rf
await fsp.mkdtemp(path.join(os.tmpdir(), 'x-'));    // temp dir
await fsp.chmod(p, 0o600);                          // permissions
const fh = await fsp.open(p, 'r+');  await fh.close();
for await (const f of fsp.glob('**/*.js')) {}       // glob (Node 22)
for await (const ev of fsp.watch(dir)) {}           // watch
```

| Need | Use |
|---|---|
| tiny file | `readFile` |
| huge file | `createReadStream` + `pipeline` |
| line by line | `readline` or `fh.readLines()` |
| partial read | `fh.read(buf, off, len, pos)` |
| safe update | temp file + `fsync` + `rename` |
| lock | `open(p, 'wx')` |
| missing file | catch `ENOENT` |
| too many files | limit concurrency (`EMFILE`) |

Error codes to remember: `ENOENT`, `EEXIST`, `EACCES`, `EPERM`, `EISDIR`, `ENOTDIR`, `ENOTEMPTY`, `EMFILE`, `EXDEV`, `ENOSPC`.

---

## Practice Questions

**1. What are the three flavours of the fs API and which blocks the event loop?**

<details><summary>Answer</summary>

Synchronous (`readFileSync`), callback (`readFile(p, cb)`) and promise (`fs/promises`). Only the sync one blocks the main thread; the other two run the syscall on the libuv thread pool.
</details>

**2. Why is `if (existsSync(p)) readFileSync(p)` considered a bad pattern?**

<details><summary>Answer</summary>

It has a time-of-check to time-of-use race: the file can be deleted or changed between the two calls. Do the operation and handle `ENOENT` in `catch`.
</details>

**3. What does `fsp.mkdir('a/b/c', { recursive: true })` resolve to, and what happens if it already exists?**

<details><summary>Answer</summary>

It creates all missing parents like `mkdir -p`. It resolves to the first directory path it created, or `undefined` if nothing was created. It does not error if the directory exists.
</details>

**4. How do you make a write fail if the file already exists?**

<details><summary>Answer</summary>

Pass `{ flag: 'wx' }` (or `'ax'` for append). The call rejects with `EEXIST`. The check and creation are atomic, which makes it usable as a lock.
</details>

**5. Why does `fs.readFile('data.txt')` work from one directory but fail from another?**

<details><summary>Answer</summary>

Relative paths resolve against `process.cwd()`, the directory where node was launched, not the script's directory. Use `path.join(import.meta.dirname, 'data.txt')` or `__dirname`.
</details>

**6. Explain how to write a file atomically.**

<details><summary>Answer</summary>

Write to a temporary file in the same directory, `fsync` it, then `rename` it over the target. Rename is atomic on the same file system, so readers see the old or new complete file, never a partial one.
</details>

**7. What is the difference between `stat` and `lstat`?**

<details><summary>Answer</summary>

`stat` follows symlinks and describes the target; `lstat` describes the link itself, so only `lstat` can report `isSymbolicLink() === true`.
</details>

**8. You get `EMFILE` when reading 50,000 files with `Promise.all`. What is the fix?**

<details><summary>Answer</summary>

You exceeded the per-process open file descriptor limit. Bound concurrency (a worker pool or `p-limit` with, for example, 50 at a time). Raising `ulimit -n` only treats the symptom.
</details>

**9. `fs.rename` throws `EXDEV`. Why and what do you do?**

<details><summary>Answer</summary>

Source and destination are on different file systems, and rename cannot cross them. Copy with `fsp.cp` (or streams) and then delete the source.
</details>

**10. When should you choose `fs.watch` vs `fs.watchFile`, and what is the common gotcha with `fs.watch`?**

<details><summary>Answer</summary>

`fs.watch` uses native OS events and is efficient; `fs.watchFile` polls stats and works on network file systems. The gotcha with `watch` is duplicate and inconsistent events (editors save via temp file and rename, only `change` and `rename` types exist), so debounce handlers.
</details>
