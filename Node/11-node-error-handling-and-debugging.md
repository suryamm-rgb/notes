# Node.js Error Handling and Debugging

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why error handling matters in Node](#1-why-error-handling-matters-in-node)
2. [The Error object](#2-the-error-object)
3. [Built-in error types](#3-built-in-error-types)
4. [Operational errors versus programmer errors](#4-operational-errors-versus-programmer-errors)
5. [Handling errors in each async style](#5-handling-errors-in-each-async-style)
6. [System error codes](#6-system-error-codes)
7. [Error cause and wrapping](#7-error-cause-and-wrapping)
8. [Custom error classes](#8-custom-error-classes)
9. [AggregateError and Promise combinators](#9-aggregateerror-and-promise-combinators)
10. [uncaughtException and unhandledRejection](#10-uncaughtexception-and-unhandledrejection)
11. [Error handling in HTTP servers](#11-error-handling-in-http-servers)
12. [Warnings and exit codes](#12-warnings-and-exit-codes)
13. [Debugging with console and util](#13-debugging-with-console-and-util)
14. [The debugger statement and node inspect](#14-the-debugger-statement-and-node-inspect)
15. [The inspector with --inspect and Chrome DevTools](#15-the-inspector-with---inspect-and-chrome-devtools)
16. [Debugging in VS Code](#16-debugging-in-vs-code)
17. [Stack traces and source maps](#17-stack-traces-and-source-maps)
18. [Logging for debugging in production](#18-logging-for-debugging-in-production)
19. [A debugging playbook](#19-a-debugging-playbook)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. Why error handling matters in Node

Node runs your whole server in **one process** with one main thread. An unhandled exception in a request handler can bring down the process, and with it every other user's in-flight request. Good error handling is therefore not optional polish, it is part of availability.

Three goals:

1. **Recover** from the errors you can predict (a file is missing, a user sent bad input, a remote API timed out).
2. **Fail loudly and safely** for the errors you cannot predict (a bug), and restart in a clean state.
3. **Leave evidence**, meaning good logs and stack traces, so you can find the cause later.

---

## 2. The Error object

Every error you throw should be an `Error` (or a subclass). Do not throw strings or plain objects, because they have no stack trace.

```js
throw new Error('Something went wrong');   // good
throw 'Something went wrong';              // bad: no stack, hard to debug
```

An `Error` has:

| Property | Meaning |
|---|---|
| `message` | Human readable description |
| `name` | The type name: `'Error'`, `'TypeError'`, or your custom one |
| `stack` | A string: `name: message` followed by the call stack lines |
| `cause` | Optional underlying error (see section 7) |

Node adds extra properties to errors from its own APIs, notably `code`, `errno`, `syscall`, and `path`.

```js
import fs from 'node:fs';
try {
  fs.readFileSync('/nope');
} catch (e) {
  console.log(e.code, e.syscall, e.errno, e.message);
}
// ENOENT open -2 ENOENT: no such file or directory, open '/nope'
```

Two traps with `Error` objects:

- Their properties (`message`, `stack`) are **not enumerable**. So `JSON.stringify(err)` gives `{}` and `Object.keys(err)` gives `[]` (verified). To log an error as JSON, pick the fields yourself:

```js
const plain = JSON.stringify(err, Object.getOwnPropertyNames(err));
// or
const plain2 = { name: err.name, message: err.message, stack: err.stack, code: err.code };
```

- Anything can be thrown in JavaScript, including a library that throws a string. In a catch block of untrusted code, normalize:

```js
function toError(value) {
  return value instanceof Error ? value : new Error(String(value));
}
```

`Error.captureStackTrace(obj, constructorOpt)` lets you build a stack that omits internal helper frames. Setting `Error.stackTraceLimit = 50` raises the number of frames (the default is 10).

---

## 3. Built-in error types

| Type | Thrown when |
|---|---|
| `Error` | Generic base class |
| `TypeError` | A value has the wrong type: `undefined.foo`, calling a non-function |
| `RangeError` | A value is out of range: `new Array(-1)`, `'x'.repeat(-1)`, stack overflow |
| `SyntaxError` | Invalid code or invalid input to `JSON.parse` |
| `ReferenceError` | Reading an undeclared variable |
| `URIError` | Bad URI in `decodeURIComponent('%')` |
| `EvalError` | Legacy, practically unused |
| `AggregateError` | Several errors combined (`Promise.any`) |
| `DOMException` | Web API errors such as `AbortError`, `TimeoutError` |
| `SystemError` | Node's errors from the operating system, with `code` like `ENOENT` |

Checking the type:

```js
try {
  JSON.parse('{bad json');
} catch (err) {
  if (err instanceof SyntaxError) console.log('invalid JSON');
  else throw err;                      // do not swallow unknown errors
}
```

Guideline: in a `catch`, handle only what you can handle, and **rethrow** the rest. A catch-all that logs and continues hides bugs.

Node's own errors also carry a stable string `code` such as `ERR_INVALID_ARG_TYPE`, `ERR_MODULE_NOT_FOUND`, `ERR_STREAM_PREMATURE_CLOSE`. Match on `code`, never on `message`, because messages can change between versions.

---

## 4. Operational errors versus programmer errors

This distinction, popularized by the Node core team, drives every decision about what to do with an error.

**Operational errors** are problems in the environment that a correct program must still expect:

- Cannot connect to the database or an API
- File does not exist, disk full
- Request timed out
- User input fails validation
- Rate limit hit

You handle these: retry, return a 4xx or 503, show a message, fall back.

**Programmer errors** are bugs:

- Calling a function with the wrong arguments
- Reading a property of `undefined`
- Forgetting to `await`
- Typos, wrong logic

You cannot fix a bug at runtime. The process is in an unknown state. The safe response is to **log and crash** (restart under a supervisor like pm2, Docker, or Kubernetes), not to keep running.

| Aspect | Operational | Programmer |
|---|---|---|
| Cause | World is messy | Code is wrong |
| Example | `ECONNREFUSED` | `TypeError: x is not a function` |
| Can recover | Yes | No |
| Response | Handle, retry, report to caller | Fix code, crash and restart |
| HTTP status | Mostly 4xx, some 5xx | 500 |

Mark operational errors so a central handler can tell the difference:

```js
class AppError extends Error {
  constructor(message, { status = 500, code = 'APP_ERROR', cause, expose = false } = {}) {
    super(message, { cause });
    this.name = this.constructor.name;
    this.status = status;
    this.code = code;
    this.isOperational = true;
    this.expose = expose;               // safe to show to the client?
  }
}
```

Central decision:

```js
function handleError(err) {
  if (err.isOperational) return { handled: true };
  console.error('Programmer error, exiting', err);
  process.exit(1);                      // supervisor restarts us
}
```

This is a design guideline, not a law. Many production systems keep serving after an unexpected error in a single request, because crash-restart cycles are costly. Choose consciously and make sure the failing path is logged and alerted.

---

## 5. Handling errors in each async style

Node has had four styles over time. You will meet all of them.

### Synchronous code: try/catch

```js
try {
  const cfg = JSON.parse(text);
} catch (err) {
  // handle
} finally {
  // always runs, even on return or throw (clean up here)
}
```

### Callbacks: error-first

The first argument is the error, or `null`:

```js
import fs from 'node:fs';
fs.readFile('a.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('read failed:', err.code);
    return;                          // do not forget this return
  }
  console.log(data);
});
```

A `try/catch` **cannot** catch errors from inside an asynchronous callback, because by the time the callback runs, the `try` block has long finished:

```js
try {
  setTimeout(() => { throw new Error('too late'); }, 0);
} catch (e) {
  // never runs
}
```

That thrown error becomes an `uncaughtException`.

### Promises: `.catch` and `async/await`

```js
fetchUser(1)
  .then((u) => u.name)
  .catch((err) => console.error(err))
  .finally(() => console.log('done'));
```

```js
async function load() {
  try {
    const user = await fetchUser(1);
    return user;
  } catch (err) {
    throw new AppError('Cannot load user', { cause: err, status: 502 });
  }
}
```

Frequent mistakes:

```js
// 1. Forgotten await: the rejection escapes the try/catch
async function bad() {
  try {
    fetchUser(1);              // missing await
  } catch (e) { /* never sees it */ }
}

// 2. Returning a promise without await inside try loses the catch
async function bad2() {
  try {
    return fetchUser(1);       // rejection is NOT caught here
  } catch (e) { /* skipped */ }
}
async function good() {
  try {
    return await fetchUser(1); // caught
  } catch (e) { /* works */ }
}

// 3. forEach does not await
items.forEach(async (i) => { await save(i); });   // errors become unhandled rejections
for (const i of items) await save(i);             // correct; or Promise.all(items.map(save))
```

### Event emitters: the `'error'` event

An `EventEmitter` that emits `'error'` with **no listener** throws, and the process crashes. Streams, servers, sockets, and child processes are emitters:

```js
import { EventEmitter } from 'node:events';
const e = new EventEmitter();
e.on('error', (err) => console.error('handled', err.message));
e.emit('error', new Error('boom'));      // handled boom
```

Always attach `'error'` listeners on streams, sockets, servers, and child processes. For streams, prefer `pipeline` from `node:stream/promises`, which propagates errors and cleans up:

```js
import { pipeline } from 'node:stream/promises';
try {
  await pipeline(createReadStream('in'), createGzip(), createWriteStream('out.gz'));
} catch (err) {
  console.error('pipeline failed', err);
}
```

To await a single event with automatic error handling use `events.once`:

```js
import { once } from 'node:events';
await once(server, 'listening');         // rejects if 'error' fires first
```

### Converting callbacks to promises

```js
import { promisify } from 'node:util';
const readFileAsync = promisify(fs.readFile);
// or use the built-in promise APIs
import { readFile } from 'node:fs/promises';
```

---

## 6. System error codes

Errors from the operating system and the network have a `code`. Learn the common ones:

| Code | Meaning | Typical cause |
|---|---|---|
| `ENOENT` | No such file or directory | Wrong path |
| `EACCES` | Permission denied | File permissions, port below 1024 |
| `EEXIST` | File already exists | `mkdir` or exclusive open |
| `EISDIR` | Is a directory | Reading a directory as a file |
| `ENOTDIR` | Not a directory | Path component is a file |
| `ENOTEMPTY` | Directory not empty | `rmdir` on non-empty dir |
| `EMFILE` | Too many open files (process) | File descriptor leak, no limit raise |
| `ENOSPC` | No space left on device | Disk full |
| `EPIPE` | Write to a closed pipe | Reader exited |
| `EADDRINUSE` | Address already in use | Port already bound |
| `ECONNREFUSED` | Connection refused | Nothing listening |
| `ECONNRESET` | Connection reset by peer | Remote crashed or closed abruptly |
| `ETIMEDOUT` | Operation timed out | Network issue |
| `ENOTFOUND` | DNS lookup failed | Wrong hostname |

Using codes:

```js
try {
  await fs.promises.readFile(file);
} catch (err) {
  switch (err.code) {
    case 'ENOENT': return null;                           // missing is fine
    case 'EACCES': throw new AppError('No permission', { status: 403, cause: err });
    default: throw err;
  }
}
```

The `errno` is a negative number, and `util.getSystemErrorName(-2)` returns `'ENOENT'` (verified). `os.constants.errno.ENOENT` is `2`.

Node API errors use `ERR_*` codes (documented in the Errors page): `ERR_INVALID_ARG_TYPE`, `ERR_INVALID_ARG_VALUE`, `ERR_OUT_OF_RANGE`, `ERR_MISSING_ARGS`. These tell you that you called Node wrong, which is a programmer error.

---

## 7. Error cause and wrapping

When a low level error bubbles up, add context at each layer **without losing the original**. ES2022 added `cause`:

```js
async function getUser(id) {
  try {
    return await db.query('SELECT ...', [id]);
  } catch (err) {
    throw new Error(`Failed to load user ${id}`, { cause: err });
  }
}
```

Verified output when logging such an error with `console.log(e)`:

```text
Error: outer
    at file:///.../e2.mjs:1:11
    ... {
  [cause]: Error: inner
      at file:///.../e2.mjs:1:38
      ...
}
```

Node prints the whole chain with each stack. Access it programmatically: `err.cause`.

Walking the chain:

```js
function* chain(err) {
  for (let e = err; e; e = e.cause) yield e;
}
const root = [...chain(err)].at(-1);
console.log('root cause:', root.message);
```

Guidance:

- Wrap when you add **meaning** ("while loading the user"). Do not wrap just to wrap.
- Do not log an error and also rethrow it in every layer. That produces duplicate log lines. Log once, at the boundary where you finally handle it.
- Keep the original `code` accessible, or copy it when it is useful to callers.

---

## 8. Custom error classes

Custom classes let callers branch on type and carry structured data.

```js
class AppError extends Error {
  constructor(message, options = {}) {
    super(message, { cause: options.cause });
    this.name = new.target.name;              // 'NotFoundError', etc.
    this.code = options.code ?? 'APP_ERROR';
    this.status = options.status ?? 500;
    this.details = options.details;
    Error.captureStackTrace?.(this, new.target);   // hide constructor frames
  }

  toJSON() {                                  // safe, explicit serialization
    return { name: this.name, code: this.code, message: this.message, details: this.details };
  }
}

class NotFoundError extends AppError {
  constructor(resource, id, options) {
    super(`${resource} ${id} not found`, { ...options, code: 'NOT_FOUND', status: 404 });
  }
}

class ValidationError extends AppError {
  constructor(details, options) {
    super('Validation failed', { ...options, code: 'VALIDATION', status: 422, details });
  }
}
```

Usage:

```js
const err = new NotFoundError('user', 42);
console.log(err.name, err instanceof AppError, err instanceof Error, err.status);
// NotFoundError true true 404
```

Why set `name`? Without it, `err.name` is `'Error'` and logs are less informative. `new.target.name` automatically uses the subclass name.

Rules of thumb:

- Keep the hierarchy shallow: a base `AppError` plus a handful of categories (not found, validation, conflict, unauthorized, upstream).
- Prefer `instanceof` or a `code` string over comparing `message`.
- `instanceof` fails across realms and duplicated package copies. A `code` property is more robust at library boundaries.
- Never put secrets or raw user input into `message`, because messages end up in logs and sometimes responses.

---

## 9. AggregateError and Promise combinators

| Combinator | Behaviour on failures |
|---|---|
| `Promise.all` | Rejects on the **first** rejection; the others keep running but results are lost |
| `Promise.allSettled` | Never rejects; gives `{status, value or reason}` per promise |
| `Promise.race` | Settles with the first result, success or failure |
| `Promise.any` | First **success**; rejects with `AggregateError` if all fail |

```js
const results = await Promise.allSettled([a(), b(), c()]);
const failures = results.filter((r) => r.status === 'rejected').map((r) => r.reason);
if (failures.length) throw new AggregateError(failures, `${failures.length} tasks failed`);
```

```js
try {
  await Promise.any([Promise.reject(new Error('a')), Promise.reject(new Error('b'))]);
} catch (e) {
  console.log(e.constructor.name, e.errors.length);   // AggregateError 2
}
```

`AggregateError` holds its children in `.errors` (verified: two errors). When one failure should cancel the rest, use an `AbortController` and pass its signal to each task.

---

## 10. uncaughtException and unhandledRejection

These are the **last resort** handlers. They exist for logging and cleanup, not for keeping the app alive.

### uncaughtException

Fires when an exception reaches the event loop without a catch:

```js
process.on('uncaughtException', (err, origin) => {
  console.error('FATAL uncaught exception', origin, err);
  // flush logs, close resources quickly, then exit
  process.exit(1);
});
setTimeout(() => { throw new Error('late'); }, 10);
```

Verified output when the listener logs: `UE late uncaughtException`.

Without a handler, Node prints the stack and exits with code 1. Once an uncaught exception happens, your application is in an undefined state (locks half held, a database transaction half done). The Node docs state clearly that resuming normal operation is unsafe. The correct use is: log synchronously, attempt a short cleanup, **exit**, and let a supervisor restart you.

`process.on('uncaughtExceptionMonitor', ...)` observes without altering the default crash behaviour, which is ideal for reporting to Sentry.

### unhandledRejection

Fires when a promise rejects and nobody attaches a handler within the same tick of the microtask queue:

```js
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled rejection:', reason);
  throw reason;                // escalate into uncaughtException
});
Promise.reject(new Error('boom'));
```

Since **Node 15** the default mode is `throw`: an unhandled rejection with no handler raises an `uncaughtException`, so the process crashes with exit code 1. This was verified on Node 22: `node -e "Promise.reject(new Error('x'))"` prints the error stack and exits non-zero.

The `--unhandled-rejections` flag changes behaviour:

| Mode | Behaviour |
|---|---|
| `throw` (default) | Emit `unhandledRejection`; if no handler, raise as uncaught exception |
| `strict` | Raise as uncaught exception immediately |
| `warn` | Always warn, never crash (verified: process stayed alive and printed `UnhandledPromiseRejectionWarning`) |
| `none` | Silence |
| `warn-with-error-code` | Warn and set exit code 1 |

Keep the default in production. `warn` hides bugs.

A related event is `rejectionHandled` (a handler was attached late).

### A good fatal handler template

```js
let fatal = false;
function die(kind, err) {
  if (fatal) return;
  fatal = true;
  console.error(JSON.stringify({ level: 'fatal', kind, message: err?.message, stack: err?.stack }));
  setTimeout(() => process.exit(1), 3000).unref();     // hard deadline
  server.close(() => process.exit(1));                 // try to drain first
}
process.on('uncaughtException', (e) => die('uncaughtException', e));
process.on('unhandledRejection', (e) => die('unhandledRejection', e));
```

### Domains

The old `domain` module is deprecated. Do not use it.

---

## 11. Error handling in HTTP servers

A server should convert errors to responses in **one** place.

```js
import http from 'node:http';

function errorToResponse(err) {
  if (err instanceof AppError) {
    return { status: err.status, body: { error: err.code, message: err.message, details: err.details } };
  }
  if (err instanceof SyntaxError) {
    return { status: 400, body: { error: 'BAD_JSON', message: 'Invalid JSON body' } };
  }
  return { status: 500, body: { error: 'INTERNAL', message: 'Something went wrong' } };
}

const server = http.createServer(async (req, res) => {
  try {
    await route(req, res);
  } catch (err) {
    const { status, body } = errorToResponse(err);
    if (status >= 500) console.error({ err, url: req.url });   // log server faults with detail
    if (res.headersSent) return res.destroy();
    res.writeHead(status, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify(body));
  }
});
```

Principles:

- Never leak stack traces, SQL, or file paths to clients. Log them, return a generic message and a **request id** the user can quote.
- 4xx errors are the client's fault and are not alarming. 5xx errors should be logged with full detail and alerted.
- In Express, an error middleware has four parameters `(err, req, res, next)`. In Express 4, async handler errors must be passed to `next(err)` (Express 5 forwards rejected promises automatically).
- Add `server.on('clientError', ...)` to answer malformed requests with `400`.

---

## 12. Warnings and exit codes

Node emits **warnings** for deprecated or risky usage. Listen for them to see issues in CI:

```js
process.on('warning', (w) => console.log(w.name, w.message));
process.emitWarning('be careful');
```

Run with `--trace-warnings` to see where a warning came from, `--throw-deprecation` to turn deprecations into exceptions (useful in tests), or `--no-warnings` to silence (avoid in development).

### Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Uncaught fatal exception |
| 2 | Misuse of the CLI (Bash convention) |
| 9 | Invalid argument for Node itself |
| 12 | Invalid `--inspect` argument |
| 128 + N | Killed by signal N (130 is SIGINT, 137 is SIGKILL (often OOM), 143 is SIGTERM) |

Set your own with `process.exitCode = 2` (lets the process end naturally) rather than `process.exit(2)` (abrupt; may lose pending async output such as stdout writes to a pipe).

Exit code 137 in a container usually means the kernel OOM killer sent SIGKILL. Look at memory limits.

`process.on('exit', (code) => {...})` allows only **synchronous** work. `beforeExit` fires when the loop empties and may schedule more async work.

---

## 13. Debugging with console and util

Start simple. The `console` object has more than `log`:

```js
console.log('value', obj);
console.error('goes to stderr');                  // keep logs and errors separable
console.table([{ id: 1, name: 'a' }, { id: 2, name: 'b' }]);
console.dir(obj, { depth: null });                // expand nested objects fully
console.time('query'); await run(); console.timeEnd('query');   // query: 12.4ms
console.count('hit');                             // hit: 1, hit: 2 ...
console.group('step'); console.log('inner'); console.groupEnd();
console.assert(x > 0, 'x must be positive');      // logs only if false
console.trace('who called me?');                  // prints a stack trace
```

`util.inspect` controls the rendering:

```js
import util from 'node:util';
console.log(util.inspect({ a: { b: { c: { d: 1 } } } }, { depth: 0 }));   // { a: [Object] }
console.log(util.inspect(obj, { depth: null, colors: true, compact: false }));
```

The `NODE_DEBUG` environment variable turns on internal tracing for core modules:

```bash
NODE_DEBUG=http,net node app.js        # see what the http client/server does
NODE_DEBUG=fs node app.js
```

The `debug` package gives namespaced, switchable logging for your own code:

```js
import createDebug from 'debug';
const debug = createDebug('myapp:db');
debug('query %s took %dms', sql, ms);     // shown only if DEBUG=myapp:* is set
```

`DEBUG=myapp:* node app.js` enables it. This keeps debug output out of production by default.

`util.debuglog('section')` is the built-in version, controlled by `NODE_DEBUG=section`.

Printing is quick but blunt. For anything complicated, use a real debugger (next sections).

---

## 14. The debugger statement and node inspect

The `debugger;` statement pauses execution **if a debugger is attached**; otherwise it does nothing.

```js
function total(items) {
  let sum = 0;
  for (const item of items) {
    debugger;                   // execution pauses here under a debugger
    sum += item.price * item.qty;
  }
  return sum;
}
```

### The command line debugger

`node inspect` is a built-in text debugger:

```bash
node inspect app.js
```

Common commands at the `debug>` prompt:

| Command | Action |
|---|---|
| `cont` or `c` | Continue |
| `next` or `n` | Step over |
| `step` or `s` | Step into |
| `out` or `o` | Step out |
| `repl` | Evaluate expressions in the current scope (Ctrl+C to leave) |
| `watch('expr')` | Watch an expression |
| `sb('file.js', 10)` | Set breakpoint at line 10 |
| `bt` | Backtrace |
| `list(5)` | Show 5 lines of context |
| `.exit` | Quit |

It is clumsy compared with DevTools but available everywhere, including over SSH on a server without a GUI.

---

## 15. The inspector with --inspect and Chrome DevTools

Node embeds the V8 Inspector. Start the process with a flag and attach any compatible client (Chrome DevTools, VS Code, WebStorm).

```bash
node --inspect app.js            # listen on 127.0.0.1:9229, run immediately
node --inspect-brk app.js        # pause on the first line (debug startup code)
node --inspect=0.0.0.0:9229 app.js   # DANGEROUS: exposes remote code execution
node --inspect-wait app.js       # wait for a debugger to attach, then run (Node 20+)
```

Steps with Chrome:

1. Run `node --inspect-brk app.js`. Node prints a `ws://127.0.0.1:9229/...` URL.
2. Open `chrome://inspect` in Chrome.
3. Under **Remote Target**, click **inspect** (or use the dedicated Node DevTools icon that appears in any DevTools window).
4. The Sources panel opens. Click a line number to set a breakpoint, press F8 to resume.

What you can do in DevTools:

- **Breakpoints**: line, conditional (right click a line number, enter `user.id === 42`), logpoints (log without editing code), DOM-free event breakpoints, and "pause on exceptions" (both caught and uncaught).
- **Scope and call stack** panels: inspect local, closure, and global variables for each frame.
- **Watch** expressions and the **console** which evaluates in the paused frame.
- **Step controls**: resume (F8), step over (F10), step into (F11), step out (Shift+F11).
- **Async stack traces**: DevTools shows the awaited chain across promises.
- **Profiler** and **Memory** tabs (see the performance note).

Security warning: the inspector has **no authentication**. Anyone who can reach the port can run arbitrary code in your process. Bind to loopback only (the default). To debug a remote machine, use an SSH tunnel:

```bash
ssh -L 9229:127.0.0.1:9229 user@server
```

Then open `chrome://inspect` locally, and add `localhost:9229` under Configure.

Attach to an already running process without restarting it by sending `SIGUSR1`:

```bash
kill -USR1 <pid>      # Node starts the inspector on port 9229
```

You can also open it from inside code:

```js
import inspector from 'node:inspector';
inspector.open(9229, '127.0.0.1');   // never in production by default
```

For tests, `node --inspect-brk --test` debugging a failing test file works the same way.

---

## 16. Debugging in VS Code

The easiest route: open the **JavaScript Debug Terminal** (Command Palette: "Debug: JavaScript Debug Terminal") and run `node app.js`. Breakpoints in the editor just work.

For a repeatable setup, create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Run app",
      "program": "${workspaceFolder}/src/index.js",
      "env": { "NODE_ENV": "development" },
      "skipFiles": ["<node_internals>/**"]
    },
    {
      "type": "node",
      "request": "attach",
      "name": "Attach to 9229",
      "port": 9229
    },
    {
      "type": "node",
      "request": "launch",
      "name": "Run tests",
      "runtimeArgs": ["--test"],
      "program": "${file}"
    }
  ]
}
```

Features worth knowing: conditional breakpoints, logpoints, "Just My Code" (skip node_modules with `skipFiles`), attaching to child processes (`autoAttachChildProcesses`), and debugging TypeScript through source maps.

Debugging a Docker container: expose the port and bind inside the container to `0.0.0.0` **only in a trusted local network**, and map it to loopback on the host: `-p 127.0.0.1:9229:9229`.

---

## 17. Stack traces and source maps

### Reading a stack trace

```text
TypeError: Cannot read properties of undefined (reading 'name')
    at getName (/app/src/user.js:12:20)
    at handler (/app/src/routes.js:30:15)
    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)
```

Read it from the **top**. The message and first frame show where it blew up. Following frames show who called it. Frames in `node:internal` are Node itself.

Tips:

- Async stack traces (`async` frames, shown as `at async fn`) work with `await`, but are lost across plain callbacks and some emitters.
- Raise the depth: `node --stack-trace-limit=50 app.js`, or `Error.stackTraceLimit = Infinity` during an investigation.
- `new Error().stack` captures the current stack anywhere, for tracing who triggered something.
- Deep recursion produces `RangeError: Maximum call stack size exceeded`.

### Source maps

When you run **transpiled or bundled** code (TypeScript compiled to JS, or a minified bundle), line numbers point into the generated file. A **source map** (`.js.map`) maps them back to the original source.

```bash
node --enable-source-maps dist/app.js
```

With the flag, stack traces show `src/user.ts:12:20` instead of `dist/user.js:30:5`. Notes:

- Compile with maps: `tsc --sourceMap`, esbuild `--sourcemap`, or `"sourceMap": true` in `tsconfig.json`.
- There is a small cost when error stacks are created because maps are parsed lazily, so enable it deliberately in production if you rely on TypeScript traces. Many teams do.
- Alternatively the `source-map-support` package installs a hook (`import 'source-map-support/register'`), which is mostly obsolete now.
- Node 22.6 and newer can run TypeScript directly by stripping types with `--experimental-strip-types`; in that mode line numbers remain accurate because types are replaced with whitespace.
- When using the inspector, DevTools reads the maps itself, so breakpoints set in `.ts` files work.
- Never upload source maps to a public server if you do not want to expose your source. Upload them privately to your error tracker.

---

## 18. Logging for debugging in production

You cannot attach a debugger to every production incident, so logs are your main evidence.

### What good logs look like

- **Structured**: one JSON object per line, so tools can filter and aggregate.
- **Leveled**: `trace`, `debug`, `info`, `warn`, `error`, `fatal`. Production usually runs at `info`.
- **Contextual**: include a request id, user id (not secrets), route, duration.
- **To stdout**: let the platform (Docker, systemd, Kubernetes) collect it. Do not write rotating log files from the app.

```js
import pino from 'pino';
const logger = pino({ level: process.env.LOG_LEVEL ?? 'info' });

logger.info({ userId: 42, route: '/orders' }, 'order created');
logger.error({ err }, 'payment failed');      // pino serializes err with stack and cause
```

Output (one line): `{"level":30,"time":1717000000000,"userId":42,"route":"/orders","msg":"order created"}`.

Popular libraries: **pino** (fast, JSON), **winston** (flexible transports), **bunyan** (older). Pretty-print locally with `node app.js | pino-pretty`.

### Correlating a request across logs

Use `AsyncLocalStorage` to carry a request id without passing it through every function:

```js
import { AsyncLocalStorage } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';

const als = new AsyncLocalStorage();

const server = http.createServer((req, res) => {
  const id = req.headers['x-request-id'] ?? randomUUID();
  res.setHeader('X-Request-Id', id);
  als.run({ id }, () => handle(req, res));
});

function log(level, msg, extra) {
  const ctx = als.getStore();
  console.log(JSON.stringify({ level, msg, requestId: ctx?.id, ...extra }));
}
```

### What not to log

Passwords, tokens, full credit card numbers, session cookies, and personal data. Redact by configuration (`pino({ redact: ['req.headers.authorization', '*.password'] })`).

### Error tracking services

Sentry, Rollbar, Datadog, and similar tools capture exceptions with context, group duplicates, and alert you. Hook them into `uncaughtExceptionMonitor` and `unhandledRejection` and your central HTTP error handler.

### Diagnostic reports

Node can write a JSON report with stack, heap statistics, open handles, and libuv info:

```bash
node --report-on-fatalerror --report-uncaught-exception app.js
node --report-on-signal app.js        # then: kill -USR2 <pid>
```

```js
process.report.writeReport('/tmp/report.json');
```

This is excellent for hangs and crashes where you were not watching.

### Core dumps and heap limit crashes

`--heapsnapshot-near-heap-limit=2` writes snapshots when memory nears the limit, so you can investigate OOM crashes (covered in the performance note).

---

## 19. A debugging playbook

A routine to follow when something is broken:

1. **Reproduce** it reliably. Write a failing test if you can.
2. **Read the error** completely: message, `code`, `cause`, and the top stack frames in **your** code.
3. **Narrow the scope** by bisection: comment out half, log inputs and outputs at boundaries, use `git bisect` for regressions.
4. **Check assumptions** with the debugger rather than adding many `console.log` lines: types, `undefined`, whether a promise was awaited.
5. **Form a hypothesis**, test it, change one thing at a time.
6. **Fix the cause**, not the symptom, and add a regression test.
7. **Make it observable**: add the log or metric that would have made this easy to find.

Symptom guide:

| Symptom | Likely cause | Tool |
|---|---|---|
| Process exits silently | Empty event loop, `process.exit`, or crash with swallowed error | `process.on('exit')`, `--trace-exit` |
| Hangs forever | Unresolved promise, missing `res.end()`, deadlocked resource | Diagnostic report, `--inspect` pause |
| `Cannot read properties of undefined` | Missing data, shape mismatch | Debugger, validation |
| `EADDRINUSE` | Old process still running | `lsof -i :3000` |
| `EMFILE` | Leaked file descriptors | `lsof -p <pid>`, close streams |
| Memory grows | Leak | Heap snapshots |
| Works locally, fails in prod | Env, config, data, versions | Compare `NODE_ENV`, node version, logs |
| Intermittent failures | Race conditions, timeouts | Add request ids, retries, review concurrency |

`--trace-uncaught` prints the stack where a non-Error value was thrown. `--trace-exit` shows where `process.exit()` was called. `--trace-sync-io` flags synchronous I/O after startup.

---

## Quick Cheat Sheet

```js
// throw real errors with cause
throw new Error('context', { cause: err });
class AppError extends Error { constructor(m, o) { super(m, o); this.name = new.target.name; } }

// handle only what you can; rethrow the rest
try { ... } catch (e) { if (e.code === 'ENOENT') return; throw e; }

// async hygiene
await every promise; return await inside try; use for..of, not forEach(async)
streams: pipeline(); emitters: always .on('error')

// last resort handlers: log, then exit
process.on('uncaughtException', (e) => { log(e); process.exit(1); });
process.on('unhandledRejection', (e) => { throw e; });
```

```bash
node --inspect app.js            # attach DevTools at chrome://inspect
node --inspect-brk app.js        # pause on first line
node inspect app.js              # CLI debugger
node --enable-source-maps app.js # TypeScript/bundle stack traces
node --stack-trace-limit=50 app.js
node --trace-warnings --trace-uncaught --trace-exit app.js
node --report-on-fatalerror --report-uncaught-exception app.js
NODE_DEBUG=http,net node app.js
kill -USR1 <pid>                 # open inspector on running process
```

| Concept | One line |
|---|---|
| Operational error | Expected environment failure; handle it |
| Programmer error | Bug; log and restart |
| `cause` | Chain errors, keep the original |
| `code` | Branch on it, not on `message` |
| Default unhandled rejection | Crashes the process (Node 15+) |

---

## Practice Questions

**1. Why does `JSON.stringify(new Error('x'))` return `{}`?**

<details>
<summary>Answer</summary>

`message` and `stack` are non-enumerable own properties, and `JSON.stringify` only includes enumerable ones. Serialize explicitly, for example `JSON.stringify(err, Object.getOwnPropertyNames(err))` or pick `name`, `message`, `stack`, `code`.
</details>

**2. Explain operational versus programmer errors and the right response to each.**

<details>
<summary>Answer</summary>

Operational errors come from the environment (network down, missing file, bad user input); a correct program anticipates them and handles them with retries, fallbacks, or 4xx and 503 responses. Programmer errors are bugs (TypeError from undefined, wrong arguments); the process state is unreliable, so log the error and restart under a supervisor, then fix the code.
</details>

**3. Why does this not catch the error, and how do you fix it?**
```js
async function f() { try { return fetchUser(); } catch (e) { handle(e); } }
```

<details>
<summary>Answer</summary>

`return fetchUser()` hands the promise back without awaiting inside the `try`, so a rejection happens after the function has left the try block. Use `return await fetchUser();`.
</details>

**4. What does the `cause` option do?**

<details>
<summary>Answer</summary>

`new Error('msg', { cause: original })` stores the underlying error in `err.cause`. Node prints the chain including each stack, so you add context at each layer without losing the root cause.
</details>

**5. What is Node's default behaviour for an unhandled promise rejection, and since when?**

<details>
<summary>Answer</summary>

Since Node 15 the default mode is `throw`: the rejection is raised as an uncaught exception if no `unhandledRejection` handler exists, so the process prints the error and exits with code 1.
</details>

**6. Why is it unsafe to continue running after `uncaughtException`?**

<details>
<summary>Answer</summary>

The program may be in an inconsistent state (half-completed operations, leaked resources, locks). The safe pattern is to log synchronously, do minimal cleanup with a deadline, and exit so a supervisor restarts a clean process.
</details>

**7. How do you debug a running Node process in production without restarting it?**

<details>
<summary>Answer</summary>

Send `SIGUSR1` to start the inspector on port 9229 (bound to loopback), tunnel the port over SSH, and attach Chrome DevTools or VS Code. Alternatively trigger a diagnostic report with `--report-on-signal` and `SIGUSR2`. Never expose the inspector port publicly.
</details>

**8. What does `--enable-source-maps` do and when do you need it?**

<details>
<summary>Answer</summary>

It makes Node translate stack trace positions through `.map` files, so errors show original TypeScript or pre-bundle file names and lines. Needed whenever you run compiled or bundled code.
</details>

**9. What happens if an EventEmitter emits `'error'` and nobody listens?**

<details>
<summary>Answer</summary>

Node throws the error (or an `ERR_UNHANDLED_ERROR` wrapper if the argument is not an Error), which becomes an uncaught exception and crashes the process unless handled. Always attach `'error'` listeners to streams, sockets, servers, and child processes, or use `pipeline` and `events.once`.
</details>

**10. Which exit code does a container show when the kernel kills Node for exceeding memory, and what should you check?**

<details>
<summary>Answer</summary>

Exit code 137 (128 + SIGKILL 9). Check the container memory limit versus Node's heap (`--max-old-space-size`), look for leaks with heap snapshots, and review whether the limit fits the workload.
</details>
