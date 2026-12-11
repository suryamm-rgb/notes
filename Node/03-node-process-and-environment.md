# Node.js Process and Environment

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The process Object](#1-the-process-object)
2. [Command-Line Arguments with argv](#2-command-line-arguments-with-argv)
3. [Environment Variables](#3-environment-variables)
4. [dotenv and the --env-file Flag](#4-dotenv-and-the---env-file-flag)
5. [Configuration Patterns](#5-configuration-patterns)
6. [Exit Codes and Exiting the Process](#6-exit-codes-and-exiting-the-process)
7. [Process Events and Uncaught Errors](#7-process-events-and-uncaught-errors)
8. [Signals and Graceful Shutdown](#8-signals-and-graceful-shutdown)
9. [stdin, stdout and stderr](#9-stdin-stdout-and-stderr)
10. [Paths: __dirname, __filename and cwd](#10-paths-__dirname-__filename-and-cwd)
11. [Process Information and Platform Details](#11-process-information-and-platform-details)
12. [Memory Usage](#12-memory-usage)
13. [Timing: hrtime, uptime and performance](#13-timing-hrtime-uptime-and-performance)
14. [nextTick and Process-Level Scheduling](#14-nexttick-and-process-level-scheduling)
15. [Building a Small CLI Tool](#15-building-a-small-cli-tool)
16. [Common Pitfalls](#16-common-pitfalls)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. The process Object

`process` is a **global object** that represents the currently running Node.js process. You never import it (although you can: `import process from 'node:process'`). It is also an `EventEmitter`.

It lets you:

- read command-line arguments and environment variables,
- control exit behavior and react to signals,
- talk to the terminal through stdin/stdout/stderr,
- inspect resource usage and platform details,
- schedule work with `process.nextTick`.

### 1.1 A first look

```js
console.log(typeof process);                // 'object'
console.log(process.pid);                   // process id, e.g. 48213
console.log(process.platform);              // 'darwin', 'linux', 'win32'
console.log(process.arch);                  // 'arm64', 'x64'
console.log(process.version);               // 'v22.22.3'
console.log(process.cwd());                 // current working directory
console.log(process.title);                 // 'node'
console.log(process.execPath);              // path to the node binary
```

### 1.2 Most-used members

| Member | Purpose |
| --- | --- |
| `process.argv` | Command-line arguments |
| `process.env` | Environment variables |
| `process.exit(code)` | Terminate immediately |
| `process.exitCode` | Exit code to use when exiting naturally |
| `process.on(event, fn)` | Listen to process events and signals |
| `process.stdin/stdout/stderr` | Standard streams |
| `process.cwd()`, `process.chdir()` | Working directory |
| `process.memoryUsage()` | Memory statistics |
| `process.hrtime.bigint()` | High-resolution timer |
| `process.uptime()` | Seconds since start |
| `process.nextTick(fn)` | Run before other async work |
| `process.versions` | Versions of Node and bundled libraries |
| `process.kill(pid, signal)` | Send a signal |
| `process.emitWarning()` | Emit a warning |

### 1.3 Process vs thread vs worker

An operating system **process** has its own memory and `process` object. `worker_threads` workers live inside one process but each has its own event loop and V8 isolate; in a worker, `process.env` is a copy by default and `process.exit()` ends only the worker thread.

### 1.4 Reporting

```js
console.log(process.release);        // { name: 'node', lts: 'Jod', sourceUrl: ... }
console.log(process.config.variables.napi_build_version);
console.log(process.features);       // booleans such as inspector, tls, typescript
```

---

## 2. Command-Line Arguments with argv

### 2.1 The array

```js
// args.js
console.log(process.argv);
```

```bash
node args.js build --watch --port=3000 file.txt
```

```
[
  '/usr/local/bin/node',
  '/home/me/args.js',
  'build',
  '--watch',
  '--port=3000',
  'file.txt'
]
```

- `argv[0]`: path of the Node executable (`process.execPath`).
- `argv[1]`: absolute path of the script.
- `argv[2...]`: your arguments, always **strings**.

Verified: `node a.cjs` with no extra arguments gives `process.argv.length === 2`.

### 2.2 Getting only your arguments

```js
const args = process.argv.slice(2);
```

Node also provides `process.execArgv` for flags passed to Node itself (before the script name):

```bash
node --max-old-space-size=2048 app.js x
# process.execArgv -> ['--max-old-space-size=2048']
# process.argv.slice(2) -> ['x']
```

### 2.3 Hand-rolled parsing (and its limits)

```js
const args = process.argv.slice(2);
const flags = {};
for (const arg of args) {
  if (arg.startsWith('--')) {
    const [key, value = true] = arg.slice(2).split('=');
    flags[key] = value;
  }
}
console.log(flags);
```

This quickly breaks down: short flags (`-p 3000`), grouped flags (`-abc`), `--no-color`, values separated by a space, `--` terminator, repeated flags.

### 2.4 util.parseArgs (built in, stable)

```js
import { parseArgs } from 'node:util';

const { values, positionals } = parseArgs({
  args: process.argv.slice(2),    // default
  options: {
    port:    { type: 'string',  short: 'p', default: '3000' },
    verbose: { type: 'boolean', short: 'v' },
    tag:     { type: 'string',  multiple: true },
  },
  allowPositionals: true,
  strict: true,                   // throws on unknown options
});

console.log(values, positionals);
```

```bash
node cli.js run -v -p 8080 --tag a --tag b file.txt
```

```
[Object: null prototype] { port: '8080', verbose: true, tag: [ 'a', 'b' ] } [ 'run', 'file.txt' ]
```

Verified on Node 22: `parseArgs({ args: ['--a','1','-v'], options: { a: {type:'string'}, v: {type:'boolean', short:'v'} } }).values` gives `{ a: '1', v: true }` (a null-prototype object).

### 2.5 Popular libraries

| Library | Style |
| --- | --- |
| `commander` | Declarative commands/options, help generation |
| `yargs` | Rich parsing and validation |
| `minimist` | Tiny parser |
| `cac`, `citty`, `clipanion` | Modern lightweight CLIs |
| `@inquirer/prompts` | Interactive questions |

Use `parseArgs` for simple scripts; reach for commander or yargs when you need subcommands and auto help.

### 2.6 Conventions

- `--long-name` and `-s` short options.
- `--` ends option parsing; everything after is positional.
- Provide `--help` and a non-zero exit for bad input.
- Read secrets from the environment or stdin, not argv (argv is visible in `ps`).

### 2.7 Quoting at the shell

```bash
node args.js "hello world"       # one argument: 'hello world'
node args.js hello world         # two arguments
node args.js *.js                # shell expands the glob before Node sees it
```

---

## 3. Environment Variables

### 3.1 What they are

Key-value strings inherited from the parent process (usually your shell). They configure behavior without changing code: ports, database URLs, feature flags, API keys, and the deployment mode.

### 3.2 Reading

```js
console.log(process.env.HOME);
console.log(process.env.PATH.split(':').length);
console.log(process.env.DOES_NOT_EXIST);   // undefined
```

`process.env` behaves like an object whose **values are always strings**.

```js
process.env.COUNT = 5;
console.log(typeof process.env.COUNT);    // 'string'
process.env.FLAG = undefined;
console.log(process.env.FLAG);            // 'undefined'  (the string!)
```

Always convert:

```js
const port = Number(process.env.PORT) || 3000;
const debug = process.env.DEBUG === 'true';
const workers = parseInt(process.env.WORKERS ?? '4', 10);
```

### 3.3 Setting for one command

```bash
PORT=8080 node server.js                   # macOS / Linux / Git Bash
PORT=8080 NODE_ENV=production node server.js
export PORT=8080                            # for the rest of the shell session
set PORT=8080&& node server.js              # Windows cmd
$env:PORT=8080; node server.js              # PowerShell
```

For cross-platform npm scripts use `cross-env`.

### 3.4 Setting in code

```js
process.env.FOO = 'bar';          // affects this process and child processes it spawns
delete process.env.FOO;
console.log('FOO' in process.env); // false
```

Changes do **not** leak to the parent shell.

### 3.5 Listing

```js
for (const [key, value] of Object.entries(process.env)) {
  if (key.startsWith('npm_')) console.log(key, value);
}
```

Avoid dumping `process.env` into logs: it can contain secrets.

### 3.6 Case sensitivity

Names are case-sensitive on Linux and macOS, case-insensitive on Windows (`process.env.path` works there).

### 3.7 NODE_ENV

By convention `NODE_ENV` is `development`, `test` or `production`.

```js
const isProd = process.env.NODE_ENV === 'production';
```

Libraries such as Express and React change behavior with it (caching, verbose errors, optimizations). Only use these three values; use separate variables for finer feature flags. Remember that `npm install` skips devDependencies when `NODE_ENV=production`.

### 3.8 Variables that Node itself reads

| Variable | Effect |
| --- | --- |
| `NODE_ENV` | Convention, used by libraries (not Node) |
| `NODE_OPTIONS` | Extra CLI flags for every Node run |
| `NODE_PATH` | Extra module lookup directories (avoid) |
| `NODE_DEBUG` | Debug logging for core modules, e.g. `NODE_DEBUG=http,net` |
| `NODE_NO_WARNINGS=1` | Silence warnings |
| `NODE_EXTRA_CA_CERTS` | Additional trusted certificate authorities |
| `NODE_TLS_REJECT_UNAUTHORIZED=0` | Disables TLS validation (never in production) |
| `UV_THREADPOOL_SIZE` | libuv thread pool size |
| `FORCE_COLOR`, `NO_COLOR` | Color output control |
| `TZ` | Time zone for `Date` |
| `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` | Used by many HTTP libraries (and by Node when `NODE_USE_ENV_PROXY` is set in recent versions) |

### 3.9 Validate early

```js
function required(name) {
  const value = process.env[name];
  if (!value) {
    console.error(`Missing required environment variable: ${name}`);
    process.exit(1);
  }
  return value;
}

const DATABASE_URL = required('DATABASE_URL');
```

Failing fast at startup is much better than failing at the first request.

### 3.10 Never hard-code secrets

Environment variables keep secrets out of source control, but they are still visible to anything running as the same user and in child processes. For high-value secrets consider a secret manager (Vault, AWS Secrets Manager, Doppler) and mount secrets as files.

---

## 4. dotenv and the --env-file Flag

### 4.1 The .env file

A plain text file of `KEY=value` lines for local development:

```
# .env
PORT=3000
DATABASE_URL=postgres://user:pass@localhost:5432/app
GREETING="Hello World"
EMPTY=
# this is a comment
```

Always add `.env` to `.gitignore` and commit a template `.env.example` with fake or blank values.

### 4.2 Built-in: --env-file (Node 20.6+)

```bash
node --env-file=.env app.js
node --env-file=.env --env-file=.env.local app.js   # later files override earlier ones
node --env-file-if-exists=.env.local app.js         # no error if the file is missing (newer versions)
```

Verified on Node 22 with a file containing `A=1` and `B="x y"`:

```bash
node --env-file=.env -e 'console.log(process.env.A, process.env.B)'
# 1 x y
```

Things to know:

- Supports comments (`#`), quoted values (single, double, backtick), and multi-line values in double quotes.
- Variables already set in the shell **win** over values from the file (verified: `A=9 node --env-file=.env -p 'process.env.A'` prints `9`).
- No variable expansion (`${OTHER}` is not interpolated).
- Throws an error if the file does not exist (use `--env-file-if-exists` where available).
- Works with `--watch`: `node --watch --env-file=.env app.js`.

### 4.3 Programmatic loading

```js
process.loadEnvFile();              // loads ./.env (Node 21.7+/20.12+)
process.loadEnvFile('.env.local');  // a specific file
```

```js
import { parseEnv } from 'node:util';
const parsed = parseEnv('A=1\nB=two');
console.log(parsed);   // { A: '1', B: 'two' }
```

`util.parseEnv` only parses a string and does not touch `process.env`.

### 4.4 The dotenv package

Before built-in support, everyone used `dotenv`:

```bash
npm install dotenv
```

```js
import 'dotenv/config';           // ESM, loads .env immediately
// or
require('dotenv').config();       // CommonJS

// options
require('dotenv').config({ path: '.env.local', override: true });
```

It adds features: `override`, multiple paths, variable expansion through `dotenv-expand`, and encryption options. With Node 22, plain scripts often no longer need it.

### 4.5 Loading order matters

Load env **before** anything reads it. With ESM static imports are hoisted, so this is wrong:

```js
import dotenv from 'dotenv';
dotenv.config();
import { db } from './db.js';    // evaluated BEFORE config() ran
```

Fix with `import 'dotenv/config'` as the first import, or better, use `--env-file` so the variables exist before any code runs.

### 4.6 Environment per stage

| File | Purpose |
| --- | --- |
| `.env` | Defaults shared by all |
| `.env.development`, `.env.production`, `.env.test` | Stage specific |
| `.env.local` | Machine-specific overrides, not committed |
| `.env.example` | Documentation, committed |

Node does not choose by `NODE_ENV` automatically; you pick the file explicitly:

```json
"scripts": {
  "dev": "node --watch --env-file=.env --env-file=.env.development src/index.js",
  "test": "node --env-file=.env.test --test"
}
```

### 4.7 In production

Real environments (Docker, Kubernetes, PaaS dashboards, systemd `EnvironmentFile=`) inject variables directly; you typically do not ship `.env` files.

```bash
docker run -e PORT=3000 -e DATABASE_URL=... my-image
docker run --env-file .env.production my-image
```

---

## 5. Configuration Patterns

### 5.1 A central config module

```js
// config.js
const required = (name) => {
  const v = process.env[name];
  if (v === undefined || v === '') throw new Error(`Missing env var ${name}`);
  return v;
};

export const config = Object.freeze({
  env: process.env.NODE_ENV ?? 'development',
  port: Number(process.env.PORT ?? 3000),
  databaseUrl: required('DATABASE_URL'),
  logLevel: process.env.LOG_LEVEL ?? 'info',
  features: {
    betaSearch: process.env.FEATURE_BETA_SEARCH === 'true',
  },
});
```

The rest of the app imports `config` rather than touching `process.env` directly. This gives one place for defaults, validation and type conversion.

### 5.2 Schema validation

```js
import { z } from 'zod';

const Env = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().positive().default(3000),
  DATABASE_URL: z.string().url(),
});

export const env = Env.parse(process.env);   // throws with a clear message
```

### 5.3 Order of precedence

A common, predictable hierarchy (highest wins):

1. Command-line flags
2. Real environment variables
3. `.env` files
4. Defaults in code

Document it for your team.

### 5.4 The twelve-factor rule

Store config in the environment: strict separation between code (same everywhere) and config (differs per deploy). Never branch on `NODE_ENV === 'staging'` in 50 places; make behavior depend on specific config values.

### 5.5 Feature flags

```js
const enabled = new Set((process.env.FEATURES ?? '').split(',').filter(Boolean));
if (enabled.has('new-checkout')) { /* ... */ }
```

### 5.6 Secrets handling

- Do not log secrets. Redact before logging config.
- Do not pass secrets via CLI arguments.
- Use file-based secrets where the platform supports them:

```js
import { readFileSync } from 'node:fs';
const secret = process.env.DB_PASSWORD_FILE
  ? readFileSync(process.env.DB_PASSWORD_FILE, 'utf8').trim()
  : process.env.DB_PASSWORD;
```

---

## 6. Exit Codes and Exiting the Process

### 6.1 The convention

Every process ends with an integer exit code. **0 means success**; anything else means failure. Shells, CI systems, Docker and Kubernetes use it.

```bash
node app.js
echo $?       # prints the exit code of the last command
```

### 6.2 Common codes

| Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Uncaught fatal exception or general failure (Node's default failure code) |
| 2 | Misuse (often invalid CLI usage, convention from shells) |
| 3 | Internal JavaScript parse error |
| 4 | Internal JavaScript evaluation failure |
| 5 | Fatal error in V8 (such as out of memory) |
| 6 | Non-function internal exception handler |
| 7 | Exception handler itself threw |
| 9 | Invalid argument (unknown option, missing value) |
| 12 | Invalid `--inspect` argument |
| 13 | Unsettled top-level await |
| 128 + N | Terminated by signal N (130 = SIGINT, 137 = SIGKILL, 143 = SIGTERM) |

Exit code 137 in Kubernetes usually means the container was OOM-killed.

### 6.3 Setting the exit code gracefully

```js
process.exitCode = 1;   // the process continues, and exits with 1 once the loop is empty
```

This is the **recommended** way: pending I/O gets to finish.

```js
async function main() {
  try {
    await doWork();
  } catch (err) {
    console.error(err);
    process.exitCode = 1;
  }
}
main();
```

Verified: `node -e 'process.on("exit", c => console.log("exit", c)); process.exitCode = 3'` prints `exit 3`, and the shell sees `$? = 3`.

### 6.4 Exiting immediately

```js
process.exit(1);
```

`process.exit()` ends the process **as soon as possible**, even if async work is pending. Consequences:

- Pending writes to stdout/stderr may be truncated when output is a pipe (writes to pipes can be asynchronous on some platforms).
- Open connections are dropped.
- Timers and promises do not run.
- Only synchronous `'exit'` listeners run.

Use `process.exit()` for fatal startup errors in small scripts; otherwise set `process.exitCode` and let the process drain, or implement graceful shutdown (section 8).

### 6.5 process.exit with a code argument

```js
process.exit();       // uses process.exitCode, or 0
process.exit(0);
process.exit(2);
```

### 6.6 The exit events

```js
process.on('beforeExit', (code) => {
  // Fires when the event loop becomes empty, can schedule more async work
  console.log('beforeExit', code);
});

process.on('exit', (code) => {
  // Fires just before the process ends, ONLY synchronous work is possible
  console.log('exit', code);
});
```

- `beforeExit` is **not** emitted for explicit `process.exit()` or uncaught exceptions.
- In `exit`, timers and promises will never run; do only sync cleanup (write a final log line with `fs.writeSync`).

Order for a natural finish: `beforeExit` (may re-schedule work) then `exit`.

### 6.7 Exiting because the loop is empty

```js
setTimeout(() => console.log('tick'), 100);
// nothing else: Node exits after 'tick'
```

Things that keep the loop alive: pending timers, open servers or sockets, active child processes, readline on stdin, `setInterval`. Use `timer.unref()` to let the process exit despite a timer:

```js
const t = setInterval(() => console.log('heartbeat'), 1000);
t.unref();   // does not keep the process alive on its own
```

### 6.8 Exit codes in scripts and CI

```json
"scripts": { "lint": "eslint .", "ci": "npm run lint && npm test" }
```

A non-zero code from `eslint` stops the `&&` chain and fails the CI job.

### 6.9 Defining your own codes

```js
const EXIT = Object.freeze({ OK: 0, FAILURE: 1, USAGE: 2, CONFIG: 78 });
```

Keep them below 126; 126 to 165 collide with shell conventions.

---

## 7. Process Events and Uncaught Errors

### 7.1 uncaughtException

If an exception is not caught anywhere, Node prints the stack and exits with code 1. You can observe it:

```js
process.on('uncaughtException', (err, origin) => {
  console.error('Fatal:', err, 'origin:', origin);
  // log it, flush, then EXIT. State may be corrupt
  process.exit(1);
});

throw new Error('oops');
```

Rule: it is a **last-chance logger**, not a recovery mechanism. After an uncaught exception the app is in an unknown state; shut down and let a supervisor (systemd, Docker, PM2, Kubernetes) restart it.

### 7.2 unhandledRejection

A rejected promise with no `.catch` and no `await` handler:

```js
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled rejection:', reason);
  process.exitCode = 1;
});

Promise.reject(new Error('nobody caught me'));
```

Since Node 15 the default behavior (`--unhandled-rejections=throw`) is to raise it as an uncaught exception, crashing the process. Other modes: `strict`, `warn`, `none`, `warn-with-error-code`.

### 7.3 warning

```js
process.on('warning', (w) => console.log(w.name, w.message));
process.emitWarning('Something deprecated', 'DeprecationWarning');
```

### 7.4 uncaughtExceptionMonitor

Observe without altering default behavior (the process still crashes):

```js
process.on('uncaughtExceptionMonitor', (err) => sendToErrorTracker(err));
```

### 7.5 multipleResolves, rejectionHandled

`rejectionHandled` fires when a rejection initially seen as unhandled gets a handler later. Rarely needed.

### 7.6 Other events

| Event | When |
| --- | --- |
| `beforeExit` | Loop empty, may schedule more |
| `exit` | About to exit, sync only |
| `message` | IPC message from a parent (child process forks) |
| `disconnect` | IPC channel closed |
| `worker` | (in cluster) |
| SIGINT, SIGTERM, ... | Signals (section 8) |

### 7.7 Error handling is covered in depth in `11-node-error-handling-and-debugging.md`.

---

## 8. Signals and Graceful Shutdown

### 8.1 What signals are

Signals are small messages the operating system or other processes send. Common ones:

| Signal | Number | Trigger | Default action |
| --- | --- | --- | --- |
| `SIGINT` | 2 | Ctrl+C in terminal | Terminate |
| `SIGTERM` | 15 | `kill <pid>`, Docker stop, Kubernetes pod deletion | Terminate |
| `SIGHUP` | 1 | Terminal closed, often used for "reload config" | Terminate |
| `SIGQUIT` | 3 | Ctrl+\ | Terminate and core dump |
| `SIGKILL` | 9 | `kill -9` | Terminate; **cannot be caught** |
| `SIGSTOP` | 19 | Pause | **Cannot be caught** |
| `SIGUSR1` | 10 | Node uses it to start the debugger | |
| `SIGUSR2` | 12 | Free for your use (nodemon restarts with it) | |
| `SIGPIPE` | 13 | Writing to a closed pipe | Node ignores it by default |

### 8.2 Handling a signal

```js
process.on('SIGINT', () => {
  console.log('Caught SIGINT (Ctrl+C)');
  process.exit(0);
});

console.log('Running, pid', process.pid);
setInterval(() => {}, 1000);       // keep alive
```

Once you register a handler for SIGINT/SIGTERM, Node no longer terminates automatically; **you** must exit.

### 8.3 Sending signals

```bash
kill -TERM 12345
kill -INT 12345
kill -USR2 12345
```

```js
process.kill(process.pid, 'SIGTERM');   // send to yourself
process.kill(childPid, 'SIGTERM');
process.kill(pid, 0);                   // test whether a process exists (throws if not)
```

### 8.4 Graceful shutdown pattern

When a container orchestrator stops your service it sends `SIGTERM`, waits a grace period (30 seconds in Kubernetes by default) and then sends `SIGKILL`. A good server uses the grace period to finish in-flight work.

```js
import http from 'node:http';

const server = http.createServer((req, res) => {
  setTimeout(() => res.end('done\n'), 2000);
});
server.listen(3000, () => console.log('listening'));

let shuttingDown = false;

async function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(`${signal} received, closing server`);

  // 1. stop accepting new connections
  server.close(async (err) => {
    if (err) { console.error(err); process.exit(1); }
    // 2. close other resources
    // await db.end(); await redis.quit();
    console.log('clean exit');
    process.exit(0);
  });

  // 3. close idle keep-alive connections (Node 18.2+)
  server.closeIdleConnections?.();

  // 4. hard deadline in case something hangs
  setTimeout(() => {
    console.error('forced exit after timeout');
    process.exit(1);
  }, 10_000).unref();
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT',  () => shutdown('SIGINT'));
```

Steps: stop intake, finish in-flight requests, release resources, exit with 0, and have a watchdog timer.

### 8.5 Docker and PID 1

In containers, if your app runs as PID 1 through a shell (`CMD npm start`), signals may not reach Node. Use:

```dockerfile
CMD ["node", "server.js"]       # exec form, not shell form
```

and optionally `docker run --init` or `tini`. Do not launch Node through `npm start` in production for this reason: npm does not forward signals reliably.

### 8.6 Windows

Windows has limited signal support: `SIGINT` (Ctrl+C) and `SIGBREAK` work; `kill` with other signals terminates unconditionally.

### 8.7 Cleanup on every exit path

```js
function cleanup() { /* sync: remove temp files, flush logs */ }

process.on('exit', cleanup);
process.on('SIGINT', () => process.exit(130));    // triggers 'exit'
process.on('SIGTERM', () => process.exit(143));
```

### 8.8 AbortController for shutdown

```js
const ac = new AbortController();
process.on('SIGTERM', () => ac.abort());

import { setTimeout as sleep } from 'node:timers/promises';
try {
  await sleep(60_000, undefined, { signal: ac.signal });
} catch (e) {
  if (e.name === 'AbortError') console.log('shutdown requested');
}
```

---

## 9. stdin, stdout and stderr

### 9.1 Overview

Every process has three standard streams:

| Stream | File descriptor | Node object | Direction |
| --- | --- | --- | --- |
| stdin | 0 | `process.stdin` | Readable |
| stdout | 1 | `process.stdout` | Writable |
| stderr | 2 | `process.stderr` | Writable |

`console.log` writes to stdout; `console.error` writes to stderr. Use stdout for **program output** and stderr for **diagnostics**, so pipes carry only data.

```bash
node report.js > data.txt          # stdout to file, stderr still on screen
node report.js 2> errors.log
node report.js | grep foo
cat input.txt | node transform.js
```

### 9.2 Writing

```js
process.stdout.write('no newline');
process.stdout.write('\n');
process.stderr.write('warning: something\n');
```

Unlike `console.log`, `write` does not add a newline or format arguments.

Useful properties:

```js
console.log(process.stdout.isTTY);       // true in a terminal, undefined when piped
console.log(process.stdout.columns);     // terminal width (TTY only)
console.log(process.stdout.rows);
```

Verified: with output piped (as in a tool run), `process.stdout.isTTY` is `undefined`.

Detect color support:

```js
const useColor = process.stdout.isTTY && !process.env.NO_COLOR;
```

### 9.3 Progress lines in a terminal

```js
import readline from 'node:readline';

for (let i = 0; i <= 100; i += 20) {
  readline.cursorTo(process.stdout, 0);
  process.stdout.write(`Progress: ${i}%`);
  await new Promise((r) => setTimeout(r, 200));
}
process.stdout.write('\n');
```

### 9.4 Reading stdin: events

```js
process.stdin.setEncoding('utf8');

let input = '';
process.stdin.on('data', (chunk) => { input += chunk; });
process.stdin.on('end', () => {
  console.log('You sent', input.length, 'characters');
});
```

```bash
echo "hello" | node read.js
```

### 9.5 Reading stdin: async iteration

```js
let data = '';
for await (const chunk of process.stdin) data += chunk;
console.log(data.trim().toUpperCase());
```

```bash
echo "hello" | node upper.js     # HELLO
```

Or the short form:

```js
import { text } from 'node:stream/consumers';
console.log(await text(process.stdin));
```

### 9.6 Interactive prompts with readline

```js
import readline from 'node:readline/promises';
import { stdin as input, stdout as output } from 'node:process';

const rl = readline.createInterface({ input, output });
const name = await rl.question('Your name? ');
console.log(`Hi ${name}`);
rl.close();
```

`rl.close()` matters: an open readline keeps stdin open and the process alive.

### 9.7 Line by line processing of big input

```js
import readline from 'node:readline';

const rl = readline.createInterface({ input: process.stdin });
let count = 0;
for await (const line of rl) {
  if (line.includes('ERROR')) count++;
}
console.log('errors:', count);
```

```bash
cat app.log | node count-errors.js
```

### 9.8 Piping streams

```js
process.stdin.pipe(process.stdout);   // a simple "cat"
```

```js
import { pipeline } from 'node:stream/promises';
import { createGzip } from 'node:zlib';
await pipeline(process.stdin, createGzip(), process.stdout);
```

```bash
cat file.txt | node gzip.js > file.txt.gz
```

Streams are covered in `09-node-buffers-and-streams.md`.

### 9.9 Raw mode (key by key input)

```js
if (process.stdin.isTTY) {
  process.stdin.setRawMode(true);
  process.stdin.resume();
  process.stdin.on('data', (key) => {
    if (key.toString() === '\u0003') process.exit();    // Ctrl+C arrives as data in raw mode
    console.log('key:', JSON.stringify(key.toString()));
  });
}
```

### 9.10 Detect whether input is piped

```js
if (process.stdin.isTTY) {
  console.log('Interactive: type something');
} else {
  console.log('Input is piped or redirected');
}
```

### 9.11 Backpressure and flush on exit

`process.stdout` is synchronous for files and TTYs, but **asynchronous for pipes** on POSIX. Large writes followed by `process.exit()` can be truncated:

```js
process.stdout.write(hugeString);
process.exit(0);        // may lose output when piped!
```

Prefer `process.exitCode = 0` and let the process drain, or wait for the write callback.

### 9.12 console vs process.stdout

`console.log` formats with `util.format` and appends a newline. Under the hood it calls `process.stdout.write`. A custom `Console` can write elsewhere:

```js
import { Console } from 'node:console';
import { createWriteStream } from 'node:fs';
const logger = new Console({
  stdout: createWriteStream('out.log'),
  stderr: createWriteStream('err.log'),
});
logger.log('goes to out.log');
```

---

## 10. Paths: __dirname, __filename and cwd

### 10.1 Three different things

| Name | Meaning | Changes at runtime? |
| --- | --- | --- |
| `__filename` | Absolute path of the **current file** | No |
| `__dirname` | Absolute path of the **current file's directory** | No |
| `process.cwd()` | **Current working directory** of the process (where you launched node) | Yes (`process.chdir`) |

```js
// /home/me/app/src/where.js
console.log(__filename);       // /home/me/app/src/where.js
console.log(__dirname);        // /home/me/app/src
console.log(process.cwd());    // depends on where you ran the command
```

```bash
cd /home/me/app
node src/where.js              # cwd = /home/me/app
cd /tmp
node /home/me/app/src/where.js # cwd = /tmp
```

### 10.2 Why it matters: relative paths

```js
import fs from 'node:fs';
fs.readFileSync('./data.json');                  // relative to process.cwd()!
```

If launched from a different directory this throws `ENOENT`. Build paths from the file location instead:

```js
const path = require('node:path');
const file = path.join(__dirname, 'data.json');
fs.readFileSync(file);
```

Whereas `require('./data.json')` and `import './data.json'` are relative to the **file**, not the cwd. The mismatch confuses many beginners.

### 10.3 ESM equivalents

```js
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

// Node 20.11+
console.log(import.meta.filename, import.meta.dirname);
```

`__dirname` and `__filename` are not defined in ES modules (see `01-node-modules.md`).

### 10.4 Changing directory

```js
console.log(process.cwd());
process.chdir('/tmp');
console.log(process.cwd());    // '/tmp' (on macOS may print '/private/tmp')
```

`chdir` affects relative paths for the whole process, including libraries; avoid it in servers and prefer absolute paths. (It is not available in worker threads.)

### 10.5 Locating the project root

```js
import { findUp } from 'find-up';       // popular helper
const root = path.dirname(await findUp('package.json'));
```

or rely on `import.meta.dirname` and a known relative layout. `process.cwd()` is acceptable for CLIs that act on "the folder the user is in".

### 10.6 Other path-related properties

```js
process.execPath     // the node binary
process.argv[1]      // the script as invoked (absolute)
process.mainModule   // deprecated, use require.main
os.homedir()         // user home
os.tmpdir()          // temp directory
```

More in `05-node-path-os-url-and-util.md`.

---

## 11. Process Information and Platform Details

### 11.1 Identity and hierarchy

```js
console.log(process.pid);     // this process
console.log(process.ppid);    // parent process id
console.log(process.getuid?.()); // user id (POSIX)
console.log(process.getgid?.());
```

### 11.2 Versions

```js
console.log(process.version);                 // 'v22.22.3'
console.log(process.versions.node);           // '22.22.3'
console.log(process.versions.v8);             // '12.4.254.21-node.56'
console.log(process.versions.uv);             // '1.51.0'
```

### 11.3 Platform and architecture

```js
switch (process.platform) {
  case 'win32':  /* Windows */ break;
  case 'darwin': /* macOS */ break;
  case 'linux':  /* Linux */ break;
}
console.log(process.arch);    // 'x64', 'arm64', ...
```

Use `path.join` and `os.EOL` instead of hard-coding separators.

### 11.4 Resource usage

```js
console.log(process.cpuUsage());          // { user: microseconds, system: microseconds }
console.log(process.resourceUsage());     // detailed: maxRSS, page faults, context switches, ...
console.log(process.availableMemory?.()); // bytes available, newer Node versions
console.log(process.constrainedMemory?.()); // container (cgroup) limit
```

Measure CPU over an interval:

```js
const start = process.cpuUsage();
let x = 0;
for (let i = 0; i < 1e8; i++) x += i;
const diff = process.cpuUsage(start);
console.log(`user ${(diff.user / 1000).toFixed(0)}ms, system ${(diff.system / 1000).toFixed(0)}ms`);
```

### 11.5 Reports and diagnostics

```js
process.report.writeReport();      // JSON diagnostic report: stack, heap, handles, environment
```

```bash
node --report-on-fatalerror --report-uncaught-exception app.js
```

### 11.6 Setting the process title

```js
process.title = 'orders-worker';   // visible in ps/top
```

### 11.7 Features and config

```js
console.log(process.features);
console.log(process.release.lts);      // 'Jod' on 22.x
```

### 11.8 Active handles (debugging why a process will not exit)

```js
console.log(process.getActiveResourcesInfo());   // e.g. [ 'TTYWrap', 'Timeout', 'TCPServerWrap' ]
```

Useful when "my script never exits": the list names what keeps the loop alive.

### 11.9 Permissions and security

```js
// Node 22, when started with --permission
process.permission?.has('fs.read', '/etc');
```

---

## 12. Memory Usage

### 12.1 process.memoryUsage()

```js
console.log(process.memoryUsage());
```

Verified keys on Node 22: `rss`, `heapTotal`, `heapUsed`, `external`, `arrayBuffers`. Sample (bytes):

```
{
  rss: 42270720,
  heapTotal: 5013504,
  heapUsed: 3935016,
  external: 1881615,
  arrayBuffers: 10515
}
```

| Field | Meaning |
| --- | --- |
| `rss` | Resident Set Size: total physical memory the process holds (heap, code, stacks, native memory) |
| `heapTotal` | V8 heap reserved |
| `heapUsed` | V8 heap actually in use by live JS objects |
| `external` | Memory of C++ objects bound to JS (Buffers, etc.) |
| `arrayBuffers` | Memory of `ArrayBuffer` and `Buffer` (part of `external`) |

### 12.2 Faster alternative

```js
process.memoryUsage.rss();    // just RSS, much cheaper to call
```

### 12.3 Pretty printing

```js
const mb = (n) => `${(n / 1024 / 1024).toFixed(1)} MB`;
const m = process.memoryUsage();
console.log(`rss ${mb(m.rss)}, heapUsed ${mb(m.heapUsed)} / ${mb(m.heapTotal)}`);
```

### 12.4 Watching memory grow

```js
const hold = [];
setInterval(() => {
  hold.push(Buffer.alloc(1024 * 1024));          // leak 1 MB per tick
  console.log('heapUsed', mb(process.memoryUsage().heapUsed), 'rss', mb(process.memoryUsage().rss));
}, 500).unref();
```

A steadily rising `heapUsed` after garbage collections (not just rising between them) suggests a leak. Buffers show up in `external`/`arrayBuffers`.

### 12.5 Limits

```bash
node --max-old-space-size=4096 app.js      # old-generation heap limit in MB
node --max-semi-space-size=64 app.js       # young generation tuning
node -p "require('node:v8').getHeapStatistics().heap_size_limit / 1024 / 1024"
```

Exceeding the limit crashes with `FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory` (exit code 134 on Linux for abort).

In containers, set the limit relative to the container's memory (about 70 to 75 percent), since Node's default may not account for cgroup limits in older versions.

### 12.6 Forcing GC (debug only)

```bash
node --expose-gc app.js
```

```js
global.gc();     // only exists with the flag
```

### 12.7 Heap snapshots and deeper profiling

```js
import v8 from 'node:v8';
v8.writeHeapSnapshot();     // creates a .heapsnapshot file for Chrome DevTools
console.log(v8.getHeapStatistics());
```

Taking a snapshot pauses the process and uses plenty of memory. Profiling is covered in `15-node-performance-and-profiling.md`.

### 12.8 What uses memory in practice

- Loading whole big files (`readFileSync`) instead of streaming.
- Unbounded caches and global maps.
- Event listeners that are never removed.
- Closures retaining large objects.
- Large arrays/strings in request handlers.

---

## 13. Timing: hrtime, uptime and performance

### 13.1 Why not Date.now()

`Date.now()` has millisecond resolution and follows the **system clock**, which can jump (NTP sync, daylight changes, manual changes). For measuring durations use a monotonic clock.

### 13.2 process.hrtime.bigint()

```js
const start = process.hrtime.bigint();      // nanoseconds, BigInt
for (let i = 0; i < 1e6; i++) {}
const end = process.hrtime.bigint();
const ms = Number(end - start) / 1e6;
console.log(`took ${ms.toFixed(3)} ms`);
```

Verified: `typeof process.hrtime.bigint()` is `'bigint'`.

### 13.3 The legacy process.hrtime()

```js
const t0 = process.hrtime();                 // [seconds, nanoseconds]
doWork();
const [s, ns] = process.hrtime(t0);          // difference
console.log(`${s}s ${ns}ns`);
```

Verified: `process.hrtime().length === 2`. The values are relative to an arbitrary point in the past; they are only meaningful when subtracted.

### 13.4 performance.now()

```js
import { performance } from 'node:perf_hooks';   // also a global
const t0 = performance.now();
doWork();
console.log(`${(performance.now() - t0).toFixed(3)} ms`);   // fractional ms, relative to process start
```

`performance.now()` is the web-standard, monotonic, sub-millisecond timer. For most code it is the nicest choice.

### 13.5 User timing marks and measures

```js
import { performance, PerformanceObserver } from 'node:perf_hooks';

const obs = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) console.log(entry.name, entry.duration.toFixed(2), 'ms');
});
obs.observe({ entryTypes: ['measure'] });

performance.mark('start');
doWork();
performance.mark('end');
performance.measure('doWork', 'start', 'end');
```

### 13.6 timerify

```js
const timed = performance.timerify(function heavy() { /* ... */ });
```

### 13.7 console.time

```js
console.time('load');
await loadStuff();
console.timeEnd('load');       // load: 12.345ms
console.timeLog('load');       // print without stopping
```

### 13.8 uptime

```js
console.log(process.uptime());          // seconds since the process started (float)
```

Verified: it is below 5 for a script that just began.

Also `os.uptime()` is the machine's uptime, a different thing.

### 13.9 Event loop lag

```js
import { monitorEventLoopDelay } from 'node:perf_hooks';
const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
setTimeout(() => {
  h.disable();
  console.log('p99 delay (ms):', h.percentile(99) / 1e6);
}, 2000);
```

### 13.10 Benchmark caveats

- Warm up: the first run includes JIT compilation.
- Repeat and take medians.
- Beware of dead-code elimination removing your loop.
- Prefer a tool (`tinybench`, `mitata`) for micro-benchmarks.

---

## 14. nextTick and Process-Level Scheduling

### 14.1 process.nextTick

```js
console.log('1 sync');
setTimeout(() => console.log('5 timeout'), 0);
setImmediate(() => console.log('6 immediate'));
Promise.resolve().then(() => console.log('4 promise microtask'));
process.nextTick(() => console.log('3 nextTick'));
console.log('2 sync end');
```

Typical order:

```
1 sync
2 sync end
3 nextTick
4 promise microtask
5 timeout
6 immediate
```

(The relative order of 5 and 6 from the main module is not guaranteed.)

- `process.nextTick` callbacks run **after the current operation completes and before** the event loop continues, ahead of promise microtasks.
- Recursive `nextTick` calls can **starve** I/O because the queue must drain completely first.
- Use `queueMicrotask` or `setImmediate` in new code, unless you specifically need nextTick semantics (for example to emit an event after a constructor returns).

```js
class Thing extends EventEmitter {
  constructor() {
    super();
    process.nextTick(() => this.emit('ready'));   // lets callers attach listeners first
  }
}
```

Event loop details are in `06-node-event-loop.md`.

---

## 15. Building a Small CLI Tool

Putting it together: a CLI that reads a file or stdin, takes options, uses env defaults, handles exit codes and signals.

```js
#!/usr/bin/env node
// wordcount.mjs
import { parseArgs } from 'node:util';
import { readFile } from 'node:fs/promises';
import { text } from 'node:stream/consumers';

const HELP = `Usage: wordcount [options] [file]
  -l, --lines     count lines instead of words
  -j, --json      output JSON
  -h, --help      show this help
Reads stdin when no file is given.
Env: WORDCOUNT_JSON=1 enables JSON output.`;

let parsed;
try {
  parsed = parseArgs({
    options: {
      lines: { type: 'boolean', short: 'l' },
      json:  { type: 'boolean', short: 'j' },
      help:  { type: 'boolean', short: 'h' },
    },
    allowPositionals: true,
  });
} catch (err) {
  console.error(err.message);
  console.error(HELP);
  process.exit(2);                       // usage error
}

const { values, positionals } = parsed;
if (values.help) {
  console.log(HELP);
  process.exit(0);
}

process.on('SIGINT', () => process.exit(130));

try {
  const file = positionals[0];
  const content = file ? await readFile(file, 'utf8') : await text(process.stdin);

  const count = values.lines
    ? content.split('\n').filter(Boolean).length
    : content.split(/\s+/).filter(Boolean).length;

  const asJson = values.json || process.env.WORDCOUNT_JSON === '1';
  console.log(asJson ? JSON.stringify({ count }) : count);
} catch (err) {
  console.error(`wordcount: ${err.message}`);
  process.exitCode = 1;                  // runtime failure
}
```

```bash
echo "one two three" | node wordcount.mjs          # 3
node wordcount.mjs -l notes.txt
WORDCOUNT_JSON=1 node wordcount.mjs notes.txt      # {"count":42}
node wordcount.mjs missing.txt; echo $?            # error message and 1
node wordcount.mjs --bogus; echo $?                # usage and 2
```

Notice the conventions: data on stdout, errors on stderr, meaningful exit codes, `--help`, stdin fallback, environment override, 130 for Ctrl+C.

---

## 16. Common Pitfalls

### 16.1 Env values are strings

`process.env.PORT === 3000` is never true. Convert with `Number()`. A boolean flag `"false"` is truthy; compare against the string.

### 16.2 Assigning undefined to env

`process.env.X = undefined` stores the string `'undefined'`. Use `delete process.env.X`.

### 16.3 Relying on cwd for file paths

Scripts work from the project folder and fail from cron or other directories. Use `__dirname` or `import.meta.dirname`.

### 16.4 process.exit() truncating output

Do not call it right after large writes to a pipe. Set `process.exitCode` instead.

### 16.5 Async work in the `exit` handler

Timers and promises never run there. Use `beforeExit` for async cleanup (non-exit paths) or do cleanup in signal handlers before calling `process.exit`.

### 16.6 Swallowing uncaughtException

Logging and continuing leaves the app in an unknown state. Log and exit; let a supervisor restart it.

### 16.7 Not handling SIGTERM in containers

The app is killed after the grace period with `SIGKILL`, dropping requests. Add graceful shutdown, and run Node as PID 1 through the exec form (or use an init process).

### 16.8 Committing .env

Add to `.gitignore` early. If leaked, **rotate the secrets**, since git history keeps them.

### 16.9 Hoisted imports reading env too early (ESM)

Static imports run before your code; use `--env-file` or `import 'dotenv/config'` first.

### 16.10 Never exiting

Open handles (servers, intervals, readline, DB pools) keep the process alive. Use `process.getActiveResourcesInfo()` to find them, close them, or `unref()` timers.

### 16.11 Putting secrets in argv

Command lines appear in `ps` output and shell history.

### 16.12 Using NODE_ENV for everything

Overloading `NODE_ENV` with custom values like `staging` surprises libraries. Keep it to development, test and production; use other variables for stage names.

---

## Quick Cheat Sheet

```js
process.argv.slice(2)                       // user arguments (strings)
parseArgs({ options, allowPositionals })    // from node:util
process.env.NAME                            // always string or undefined
Number(process.env.PORT ?? 3000)
// .env files
//   node --env-file=.env app.js
//   process.loadEnvFile('.env')

process.exitCode = 1;                       // graceful failure
process.exit(1);                            // immediate (may truncate output)
process.on('exit', code => {});             // sync only
process.on('beforeExit', code => {});       // loop empty, may schedule more
process.on('SIGINT' | 'SIGTERM', handler);  // you must exit yourself
process.on('uncaughtException', (e) => {}); // log then exit
process.on('unhandledRejection', (r) => {});

process.stdin / stdout / stderr             // streams (fd 0, 1, 2)
process.stdout.isTTY                        // terminal or pipe?

__dirname, __filename                       // CJS, file location
import.meta.dirname / filename             // ESM equivalents
process.cwd()                               // where node was launched

process.memoryUsage()  .rss()               // rss, heapTotal, heapUsed, external, arrayBuffers
process.hrtime.bigint()                     // monotonic nanoseconds
performance.now()                           // monotonic fractional ms
process.uptime()                            // seconds since start
process.nextTick(fn)                        // before promises, after current op
```

| Topic | Remember |
| --- | --- |
| `argv[0]`, `argv[1]` | node binary, script path |
| Exit codes | 0 OK; 1 failure; 128+N signal (130 SIGINT, 143 SIGTERM, 137 SIGKILL) |
| Graceful shutdown | SIGTERM, stop accepting, drain, close resources, exit, with a timeout |
| SIGKILL / SIGSTOP | Cannot be caught |
| stdout vs stderr | Data vs diagnostics |
| cwd vs `__dirname` | Launch dir vs file dir |
| `--env-file` | Built-in .env loading (Node 20.6+) |
| `exit` event | Synchronous only |
| Duration measuring | `hrtime.bigint` or `performance.now`, not `Date.now` |

---

## Practice Questions

1. What are the first two entries of `process.argv`, and how do you get only the user-supplied arguments?

<details>
<summary>Answer</summary>

`argv[0]` is the absolute path of the Node executable and `argv[1]` is the absolute path of the script being run. User arguments start at index 2: `process.argv.slice(2)`. All of them are strings.
</details>

2. Why does `process.env.DEBUG = false` followed by `if (process.env.DEBUG)` still enter the branch?

<details>
<summary>Answer</summary>

Environment variable values are always strings. Assigning `false` stores the string `'false'`, which is truthy. Compare explicitly (`=== 'true'`) or parse into a boolean. Likewise, assigning `undefined` stores the string `'undefined'`; use `delete`.
</details>

3. How can you load a `.env` file without installing dotenv, and what is a caveat regarding ES module imports?

<details>
<summary>Answer</summary>

Run `node --env-file=.env app.js` (Node 20.6+), or call `process.loadEnvFile()` in newer versions. With the packages approach in ESM, static imports are hoisted and evaluated before your `config()` call, so modules that read env at import time see nothing; `--env-file` avoids the issue because variables are loaded before any code runs.
</details>

4. Compare `process.exit(1)` and `process.exitCode = 1`.

<details>
<summary>Answer</summary>

`process.exit(1)` terminates immediately: pending async work, timers and possibly unflushed stdout/stderr writes to pipes are lost, and only synchronous `exit` listeners run. `process.exitCode = 1` only records the code; the process exits naturally when the event loop is empty, letting pending I/O finish. Prefer `exitCode` except for fatal early failures.
</details>

5. What can you do inside the `'exit'` event handler, and how does `'beforeExit'` differ?

<details>
<summary>Answer</summary>

In `exit` only synchronous work can run (no timers, promises or I/O callbacks will execute). `beforeExit` fires when the event loop empties on its own, and you may schedule more async work to keep the process alive; it does not fire for `process.exit()` or uncaught exceptions.
</details>

6. Describe a graceful shutdown for an HTTP server running in Kubernetes.

<details>
<summary>Answer</summary>

Listen for `SIGTERM` (and `SIGINT` locally). On receipt, mark the app as shutting down (readiness fails), call `server.close()` so no new connections are accepted while in-flight requests finish, close idle keep-alive connections, close databases and other resources, then `process.exit(0)`. Add an unref'd watchdog timer that forces exit before the grace period (default 30s) ends, since `SIGKILL` follows. Run Node via exec form so it receives the signal.
</details>

7. Which signals cannot be caught, and what exit code does a process killed by SIGTERM typically report?

<details>
<summary>Answer</summary>

`SIGKILL` and `SIGSTOP` cannot be caught, blocked or ignored. A process terminated by a signal reports `128 + signal number`; SIGTERM (15) gives 143, SIGINT (2) gives 130, SIGKILL (9) gives 137.
</details>

8. What is the difference between `__dirname` and `process.cwd()`, and why does it matter for `fs.readFile('./data.json')`?

<details>
<summary>Answer</summary>

`__dirname` is the fixed directory of the current source file; `process.cwd()` is the directory from which the process was launched and can change. `fs` resolves relative paths against `cwd`, so `./data.json` breaks when the script is launched from another folder. Use `path.join(__dirname, 'data.json')` (or `import.meta.dirname`) for files that live next to the code.
</details>

9. What do the fields of `process.memoryUsage()` represent, and which one indicates the total memory held by the process?

<details>
<summary>Answer</summary>

`rss` is total resident memory (heap, code, stacks, native allocations) and is the best figure for what the OS sees. `heapTotal` is the V8 heap reserved, `heapUsed` the part holding live JS objects, `external` the memory of C++ objects tied to JS values, and `arrayBuffers` the memory of ArrayBuffers and Buffers.
</details>

10. Why use `process.hrtime.bigint()` or `performance.now()` rather than `Date.now()` to time code?

<details>
<summary>Answer</summary>

They are monotonic clocks, unaffected by system clock adjustments (NTP, manual changes), and have much higher resolution (nanoseconds or fractional milliseconds versus whole milliseconds). `Date.now()` can jump backwards or forwards and gives coarse measurements; `hrtime` values only make sense as differences.
</details>
