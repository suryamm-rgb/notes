# Node.js Introduction and Setup

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is Node.js](#1-what-is-nodejs)
2. [V8, libuv and the Architecture Under the Hood](#2-v8-libuv-and-the-architecture-under-the-hood)
3. [Node.js Runtime vs the Browser](#3-nodejs-runtime-vs-the-browser)
4. [Installing Node.js](#4-installing-nodejs)
5. [Versions, Release Lines and LTS](#5-versions-release-lines-and-lts)
6. [Managing Versions with nvm and Friends](#6-managing-versions-with-nvm-and-friends)
7. [The REPL](#7-the-repl)
8. [Running Scripts](#8-running-scripts)
9. [Watch Mode and Other Useful Flags](#9-watch-mode-and-other-useful-flags)
10. [Initializing a Project](#10-initializing-a-project)
11. [A Tour of the Built-in Modules and Globals](#11-a-tour-of-the-built-in-modules-and-globals)
12. [Your First Real Programs](#12-your-first-real-programs)
13. [Project Structure and Conventions](#13-project-structure-and-conventions)
14. [Common Pitfalls](#14-common-pitfalls)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. What Is Node.js

Node.js is a **JavaScript runtime** built on Google's V8 engine. It lets you run JavaScript outside of a web browser: on your laptop, on a server, in a container, in a CI pipeline, or on a small device.

Three phrases are worth unpacking.

- **JavaScript**: the language. Node adds no new syntax. Everything you know about variables, functions, classes, promises and `async/await` applies.
- **Runtime**: the program that executes your code and provides the environment around it (files, network, timers, processes). The language itself has no idea what a file or a socket is. Node supplies those capabilities through APIs.
- **Built on V8**: V8 is the engine that compiles JavaScript to machine code. Chrome uses the same engine.

### 1.1 What Node.js is good at

Node shines when a program spends most of its time **waiting**: for the network, the disk or a database. Examples:

- HTTP APIs and web servers
- Real-time apps (chat, notifications, streaming)
- Command-line tools and build tooling (npm, ESLint, Vite, TypeScript compiler all run on Node)
- Scripts that glue other systems together
- Microservices and serverless functions

### 1.2 What Node.js is not ideal for

Node runs your JavaScript on **one main thread**. Long CPU-bound work (video encoding, heavy number crunching) blocks that thread unless you offload it to worker threads or another process (covered in `12-node-child-process-cluster-and-worker-threads.md`).

### 1.3 A one-sentence history

Ryan Dahl created Node in 2009 so that a single process could handle many connections without one thread per connection. The idea: use JavaScript's existing event-driven style (callbacks, then promises) on the server.

### 1.4 The smallest Node program

Create `hello.js`:

```js
console.log('Hello from Node.js');
```

Run it:

```bash
node hello.js
```

Output:

```
Hello from Node.js
```

That is the entire workflow: write JavaScript in a file and hand it to the `node` executable.

---

## 2. V8, libuv and the Architecture Under the Hood

Node is not just V8. It is a few major pieces glued together with C++.

```
+---------------------------------------------------------+
|                    Your JavaScript code                  |
+---------------------------------------------------------+
|                  Node.js core JS modules                 |
|        (fs, http, path, events, stream, crypto ...)      |
+---------------------------------------------------------+
|                 Node.js C++ bindings / API               |
+-------------------+-------------------+-----------------+
|        V8         |       libuv       |  Others         |
|  JS engine, JIT,  |  event loop,      |  OpenSSL, zlib, |
|  garbage collector|  thread pool,     |  llhttp, c-ares,|
|                   |  async I/O        |  ICU, ...       |
+-------------------+-------------------+-----------------+
|                   Operating system                       |
+---------------------------------------------------------+
```

### 2.1 V8

V8 is Google's open-source JavaScript and WebAssembly engine, written in C++. What it does:

- **Parses** your source into an abstract syntax tree.
- **Interprets** it with the Ignition bytecode interpreter at first.
- **Optimizes hot code** with JIT compilers (Sparkplug, Maglev, TurboFan) that turn frequently executed functions into machine code.
- **Manages memory** with a generational garbage collector.

You can see the V8 version bundled with your Node:

```bash
node -p "process.versions.v8"
```

On Node 22 this prints something like `12.4.254.21-node.56`.

### 2.2 libuv

libuv is a C library that gives Node its **event loop** and **asynchronous I/O**. It abstracts operating system differences (epoll on Linux, kqueue on macOS, IOCP on Windows).

Responsibilities:

- The event loop (phases for timers, I/O polling, `setImmediate`, close callbacks).
- Non-blocking network I/O (TCP, UDP, pipes, TTY).
- A **thread pool** (4 threads by default) for work the OS cannot do asynchronously, such as many `fs` operations, DNS lookups via `getaddrinfo`, some `crypto` functions and `zlib`.
- Timers, child processes, signals and file system events.

```bash
node -p "process.versions.uv"
```

prints the libuv version (for example `1.51.0`).

The thread pool size can be changed with an environment variable:

```bash
UV_THREADPOOL_SIZE=8 node app.js
```

The event loop gets its own deep dive in `06-node-event-loop.md`.

### 2.3 Other bundled components

Run this to see everything Node ships with:

```bash
node -p "process.versions"
```

You will see entries such as `openssl`, `zlib`, `ares`, `llhttp`, `nghttp2`, `icu`, `unicode`, `uv`, `v8`, `modules` (the ABI version for native addons).

### 2.4 Single-threaded, but not single-everything

A common misunderstanding: "Node is single-threaded". More precisely:

- Your JavaScript runs on **one thread** (the main thread).
- Node itself uses **multiple threads** behind the scenes (libuv pool, V8 GC and compiler threads).
- You can opt in to more threads with `worker_threads`.

### 2.5 How a request is handled (conceptual)

1. A network event arrives at the OS.
2. libuv notices it during the poll phase of the event loop.
3. Node calls the JavaScript callback you registered.
4. Your code runs to completion, possibly starting new async work.
5. Control returns to the event loop.

Because step 4 holds the thread, **never block it** with long synchronous work.

### 2.6 Synchronous vs asynchronous at a glance

```js
const fs = require('node:fs');

// Blocking: the thread waits here
const a = fs.readFileSync(__filename, 'utf8');
console.log('sync done', a.length > 0);

// Non-blocking: the thread continues, callback runs later
fs.readFile(__filename, 'utf8', (err, data) => {
  console.log('async done', data.length > 0);
});

console.log('this prints before "async done"');
```

Output order:

```
sync done true
this prints before "async done"
async done true
```

---

## 3. Node.js Runtime vs the Browser

Both run JavaScript. Both have an event loop. The difference is the **environment** around the language.

| Aspect | Browser | Node.js |
| --- | --- | --- |
| Engine | V8 (Chrome, Edge), SpiderMonkey (Firefox), JavaScriptCore (Safari) | V8 |
| Global object | `window` (and `self`, `globalThis`) | `globalThis` (also `global`) |
| DOM (`document`) | Yes | No |
| `fetch`, `URL`, `AbortController` | Yes | Yes (built in since Node 18) |
| File system access | Sandboxed, user-mediated | Full (permissions of the OS user) |
| Modules | ES modules (`<script type="module">`) | CommonJS and ES modules |
| Package manager | None built in (bundlers use npm) | npm bundled |
| Security model | Strict sandbox, same-origin policy | Runs with user privileges (optional permission model) |
| `process`, `Buffer`, `__dirname` | No | Yes |
| Top-level `this` in a script | `window` | `{}` (module.exports) in CommonJS |
| Release cadence | Evergreen, user-updated | You choose the version |

### 3.1 Check it yourself

```js
// env-check.js
console.log(typeof window);      // 'undefined' in Node
console.log(typeof document);    // 'undefined' in Node
console.log(typeof process);     // 'object'
console.log(typeof Buffer);      // 'function'
console.log(typeof fetch);       // 'function' (Node 18+)
console.log(typeof structuredClone); // 'function'
console.log(globalThis === global);  // true
```

### 3.2 Why this matters

- Code written for the browser that touches `window` or `document` fails in Node with `ReferenceError: window is not defined`.
- Code written for Node that uses `require('fs')` will not run in a browser without a bundler (and `fs` has no browser equivalent).
- Libraries that claim to be **isomorphic** or **universal** avoid environment-specific APIs or branch on feature detection.

### 3.3 Feature detection pattern

```js
const isNode =
  typeof process !== 'undefined' &&
  process.versions != null &&
  process.versions.node != null;

console.log(isNode ? 'Running in Node' : 'Running elsewhere');
```

### 3.4 Shared web-platform APIs

Node deliberately implements many web standards so code can be shared:

- `fetch`, `Request`, `Response`, `Headers`, `FormData`
- `URL`, `URLSearchParams`
- `AbortController`, `AbortSignal`
- `TextEncoder`, `TextDecoder`
- `structuredClone`
- `setTimeout`, `setInterval` (with differences: Node returns a `Timeout` object, browsers return a number)
- `EventTarget`, `Event`
- Web Streams (`ReadableStream`, etc.)
- `crypto.subtle` through `globalThis.crypto` (Web Crypto)
- `WebSocket` client (stable in recent versions)

### 3.5 Timers return objects in Node

```js
const t = setTimeout(() => {}, 10);
console.log(typeof t);        // 'object'
console.log(typeof t.ref);    // 'function'
console.log(typeof t.unref);  // 'function'
clearTimeout(t);
```

`unref()` is a Node-only feature: an unref'd timer will not keep the process alive.

---

## 4. Installing Node.js

There are several ways. Pick one and stay consistent.

### 4.1 Official installer

Download the installer from nodejs.org. It installs `node` and `npm` system-wide. Simple, but switching versions later is awkward.

### 4.2 Package managers

```bash
# macOS (Homebrew)
brew install node
brew install node@22         # a specific major

# Ubuntu/Debian: use the NodeSource repository or distro packages
# Windows
winget install OpenJS.NodeJS.LTS
```

System packages can lag behind or pin older versions.

### 4.3 Version managers (recommended for developers)

Tools such as **nvm**, **fnm**, **Volta** and **asdf** install multiple Node versions side by side and switch per project. See section 6.

### 4.4 Containers

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
CMD ["node", "server.js"]
```

The container approach pins the runtime version precisely for production (see `16-node-deployment-and-production.md`).

### 4.5 Verify the installation

```bash
node --version      # or node -v
npm --version       # or npm -v
which node          # path to the executable
```

Example output:

```
v22.22.3
```

### 4.6 What gets installed

- `node`: the runtime executable.
- `npm`: the package manager.
- `npx`: runs package binaries.
- `corepack`: helper that provisions pnpm and Yarn (enable with `corepack enable`).
- Headers for building native addons (`node-gyp` uses them).

---

## 5. Versions, Release Lines and LTS

### 5.1 Release schedule

Node publishes a new **major** version twice a year (April and October). The rule:

- **Even-numbered majors** (18, 20, 22, 24) become **LTS** (Long Term Support) in October of their release year.
- **Odd-numbered majors** (19, 21, 23) are short-lived "Current" releases and never become LTS.

### 5.2 The lifecycle of an even release

| Phase | Meaning |
| --- | --- |
| Current | New features land, about six months |
| Active LTS | Stable, receives bug fixes and security patches, about 18 months |
| Maintenance LTS | Only critical fixes and security patches, about 12 more months |
| End of Life | No more updates. Do not use in production |

LTS releases have codenames (for example `Jod` for 22). You can reference them in tools: `nvm install --lts` or `nvm install lts/jod`.

### 5.3 Which version should you use

- **New production projects**: the current **Active LTS**.
- **Libraries**: support all non-EOL LTS versions and declare it in `engines`.
- **Experimenting with new features**: Current, never in production.

### 5.4 Declaring the required version

In `package.json`:

```json
{
  "engines": {
    "node": ">=20"
  }
}
```

npm only warns on mismatch unless you set `engine-strict=true` in `.npmrc`.

Also commonly used:

- `.nvmrc` containing `22` (or `lts/*`) so teammates can run `nvm use`.
- `.node-version` (read by fnm, asdf, Volta, GitHub Actions `setup-node`).

### 5.5 Reading the version in code

```js
console.log(process.version);          // 'v22.22.3'
console.log(process.versions.node);    // '22.22.3'
const major = Number(process.versions.node.split('.')[0]);
if (major < 20) {
  console.error('Node 20 or newer required');
  process.exit(1);
}
```

### 5.6 Semantic versioning for Node itself

Node follows semver loosely: majors may remove or change behavior, minors add features, patches fix bugs. Security releases may land in any line. Always keep your LTS line on the latest patch.

---

## 6. Managing Versions with nvm and Friends

### 6.1 nvm (Node Version Manager)

nvm is a shell script, so it works on macOS and Linux (Windows has a separate project, `nvm-windows`).

Install (check the project page for the current version of the command):

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/<version>/install.sh | bash
```

Then restart your shell and verify:

```bash
nvm --version
```

### 6.2 Everyday nvm commands

```bash
nvm install 22          # install the latest 22.x
nvm install --lts       # install the latest LTS
nvm install node        # install the latest Current
nvm ls                  # list installed versions
nvm ls-remote --lts     # list installable LTS versions
nvm use 22              # switch this shell to 22
nvm alias default 22    # default for new shells
nvm current             # what is active
nvm uninstall 18
nvm which 22            # path to that node binary
```

### 6.3 Per-project versions with .nvmrc

```bash
echo "22" > .nvmrc
nvm use          # reads .nvmrc
nvm install      # installs the version in .nvmrc
```

### 6.4 Auto-switching

nvm does not auto-switch by default. Add a shell hook (documented in the nvm README) or switch to **fnm**, which can do it with `--use-on-cd`.

### 6.5 Alternatives

| Tool | Notes |
| --- | --- |
| **fnm** | Written in Rust, very fast, reads `.nvmrc` and `.node-version` |
| **Volta** | Pins node/npm/yarn versions in `package.json`, shims for tools |
| **asdf / mise** | One tool for many runtimes (node, python, ruby) |
| **n** | Minimal version switcher |

### 6.6 Global packages and versions

Global packages (`npm i -g`) live **per Node version** under nvm. After switching versions you must reinstall them. Prefer `npx` or project-local dev dependencies for tools whenever possible.

### 6.7 Where does Node live

```bash
which node
node -p "process.execPath"
```

With nvm, the path is under `~/.nvm/versions/node/vX.Y.Z/bin/node`.

### 6.8 Using the latest LTS in CI

GitHub Actions example:

```yaml
- uses: actions/setup-node@v4
  with:
    node-version-file: '.nvmrc'
    cache: npm
```

---

## 7. The REPL

REPL means **Read, Eval, Print, Loop**. It is an interactive prompt for trying JavaScript quickly.

### 7.1 Starting it

```bash
node
```

```
Welcome to Node.js v22.22.3.
Type ".help" for more information.
> 1 + 2
3
> const name = 'Node'
undefined
> `Hello ${name}`
'Hello Node'
```

Notice each expression prints its **result**. Declarations print `undefined` because a `const` statement itself produces no value.

### 7.2 The underscore variable

`_` holds the last result:

```
> 10 * 5
50
> _ + 1
51
```

(In recent versions, `_error` holds the last thrown error.)

### 7.3 Dot commands

| Command | Action |
| --- | --- |
| `.help` | List commands |
| `.break` or `.clear` | Abort a multi-line expression |
| `.editor` | Enter editor mode (paste multiple lines, finish with Ctrl+D) |
| `.save file.js` | Save the session to a file |
| `.load file.js` | Load a file into the session |
| `.exit` | Leave (or press Ctrl+D, or Ctrl+C twice) |

### 7.4 Tab completion and history

- Press **Tab** after a partial name to autocomplete: `fs.rea<Tab>` suggests `readFile`, `readFileSync` and so on.
- Press **Tab twice** on an empty line to list globals.
- Arrow keys navigate history, which persists between sessions in `~/.node_repl_history`.

### 7.5 Built-in modules are preloaded

In the REPL you can use core modules without `require`:

```
> os.platform()
'darwin'
> path.basename('/a/b/c.txt')
'c.txt'
```

### 7.6 Top-level await in the REPL

```
> await Promise.resolve(42)
42
> const res = await fetch('https://example.com')
undefined
> res.status
200
```

### 7.7 Multi-line input

The REPL detects unfinished blocks and shows `...`:

```
> function add(a, b) {
...   return a + b;
... }
undefined
> add(2, 3)
5
```

### 7.8 Evaluating from the command line without the REPL

```bash
node -e "console.log(1 + 1)"     # --eval: run and exit
node -p "1 + 1"                  # --print: run and print the result
node -p "process.versions.node"
echo "console.log('from stdin')" | node
```

### 7.9 Custom REPL programmatically

```js
const repl = require('node:repl');

const r = repl.start({ prompt: 'my-app> ' });
r.context.db = { users: ['ada', 'linus'] };   // expose objects to the session
```

Useful for debugging consoles on top of your own app.

---

## 8. Running Scripts

### 8.1 Basic invocation

```bash
node script.js
node ./script.js
node script            # resolves script.js, script.json, script.node, or script/index.js
```

Passing arguments:

```bash
node script.js one two --flag=value
```

Inside the script, `process.argv` is `['/path/to/node', '/path/to/script.js', 'one', 'two', '--flag=value']`. More in `03-node-process-and-environment.md`.

### 8.2 Node flags vs script arguments

Flags **before** the script name go to Node; everything **after** goes to your script.

```bash
node --max-old-space-size=4096 script.js --port 3000
#    ^^^^^^^ for Node          ^^^^^^^^^^^^^^^^^^ for the script
```

### 8.3 Running with ES module syntax

A file is treated as an ES module when:

- it has the `.mjs` extension, or
- the nearest `package.json` has `"type": "module"`, or
- you pass `--input-type=module` for string input.

Node 22 can also run `require()` of synchronous ES modules and has syntax detection (a `.js` file with `import` statements and no `type` field is detected as ESM). Details in `01-node-modules.md`.

### 8.4 Shebang scripts (command line tools)

```js
#!/usr/bin/env node
console.log('I am an executable script');
```

```bash
chmod +x cli.js
./cli.js
```

Node ignores the shebang line. This is the basis for npm packages that expose commands through the `bin` field.

### 8.5 Running TypeScript

Node 22.6+ has an experimental flag that strips type annotations:

```bash
node --experimental-strip-types app.ts
```

Newer versions enable type stripping by default. This handles erasable syntax only (no enums or decorators without extra flags). For full TypeScript use `tsx`, `ts-node` or compile with `tsc`.

### 8.6 Exit behavior

A Node process exits when:

1. There is no more work scheduled (empty event loop), or
2. `process.exit()` is called, or
3. An uncaught exception occurs, or
4. It receives a fatal signal.

```js
setTimeout(() => console.log('I keep the process alive for 1s'), 1000);
```

The process stays alive until the timer fires and then exits on its own.

### 8.7 Running as a script vs importing

Detecting "was this file run directly" differs by module system:

```js
// CommonJS
if (require.main === module) {
  main();
}
```

```js
// ESM (Node 22+)
if (import.meta.main) {
  main();
}
```

`import.meta.main` landed in recent Node releases. On older versions compare `import.meta.url` with `pathToFileURL(process.argv[1]).href`.

### 8.8 Running a package script

```bash
npm run start
npm start         # shorthand for the "start" script
npm test          # shorthand for the "test" script
node --run start  # built-in faster runner for package.json scripts (Node 22+)
```

`node --run` skips npm's overhead but does not support pre/post hooks or workspaces features.

### 8.9 Error output and stack traces

```js
function a() { b(); }
function b() { throw new Error('boom'); }
a();
```

```
/path/file.js:2
function b() { throw new Error('boom'); }
               ^

Error: boom
    at b (/path/file.js:2:22)
    at a (/path/file.js:1:16)
    ...
Node.js v22.22.3
```

The process exits with code 1.

---

## 9. Watch Mode and Other Useful Flags

### 9.1 Watch mode

Before Node 18.11 you needed `nodemon`. Now it is built in and stable in Node 22:

```bash
node --watch server.js
```

Node restarts the process whenever the entry file **or any file it imports** changes.

Extra options:

```bash
node --watch-path=./src --watch-path=./config server.js   # watch specific paths
node --watch-preserve-output server.js                    # keep terminal output on restart
```

Combine with an env file:

```bash
node --watch --env-file=.env server.js
```

### 9.2 Test runner watch

```bash
node --test --watch
```

(Covered in `14-node-testing.md`.)

### 9.3 Handy flags table

| Flag | Purpose |
| --- | --- |
| `-e`, `--eval "code"` | Run a string of code |
| `-p`, `--print "expr"` | Evaluate and print |
| `-c`, `--check file.js` | Syntax check without running |
| `-r`, `--require mod` | Preload a CommonJS module |
| `--import mod` | Preload an ES module |
| `--env-file=.env` | Load environment variables from a file |
| `--watch` | Restart on file changes |
| `--inspect` | Enable the debugger (Chrome DevTools, VS Code) |
| `--inspect-brk` | Same, and pause on the first line |
| `--max-old-space-size=MB` | Raise the heap limit |
| `--stack-trace-limit=N` | Longer stack traces |
| `--trace-warnings` | Show where warnings come from |
| `--trace-deprecation` | Stack trace for deprecation warnings |
| `--no-warnings` | Silence warnings |
| `--enable-source-maps` | Map stack traces to original sources |
| `--test` | Run the built-in test runner |
| `--run script` | Run a package.json script |
| `--permission` | Enable the permission model (experimental) |
| `--v8-options` | List every V8 option |
| `--help` | List Node's options |

### 9.4 NODE_OPTIONS

Set flags for every Node process in an environment:

```bash
export NODE_OPTIONS="--max-old-space-size=4096 --enable-source-maps"
```

Only a subset of flags is allowed in `NODE_OPTIONS`. Check the docs if a flag is rejected.

### 9.5 Preloading code

```bash
node --require ./setup.cjs app.js     # CommonJS preload
node --import ./register.mjs app.js   # ESM preload
```

Common for APM agents, loaders and test setup.

### 9.6 Checking syntax only

```bash
node --check broken.js
```

Prints a `SyntaxError` and exits non-zero without executing code. Handy in pre-commit hooks.

### 9.7 Debugging quickly

```bash
node --inspect-brk app.js
```

Open `chrome://inspect` in Chrome and click "inspect", or use the VS Code debugger. More in `11-node-error-handling-and-debugging.md`.

### 9.8 Permission model (experimental in 22)

```bash
node --permission --allow-fs-read=/app app.js
```

Restricts what the process can touch. Treat it as an extra layer, not a sandbox you can fully trust.

---

## 10. Initializing a Project

### 10.1 Create the project

```bash
mkdir my-app
cd my-app
npm init -y
```

`-y` accepts all defaults and writes a `package.json`:

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

Without `-y`, `npm init` asks questions interactively.

### 10.2 Choose the module system up front

Add `"type": "module"` if you want ES modules by default:

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "type": "module",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js"
  }
}
```

The module systems are compared in `01-node-modules.md`.

### 10.3 A minimal layout

```
my-app/
  package.json
  index.js
  .gitignore
  .nvmrc
  README.md
```

### 10.4 A sensible .gitignore

```
node_modules/
.env
.env.*
!.env.example
npm-debug.log*
coverage/
dist/
.DS_Store
```

Never commit `node_modules` or secrets. Commit the lockfile (`package-lock.json`).

### 10.5 Add a first dependency

```bash
npm install express
```

This creates `node_modules/`, adds `dependencies` to `package.json` and writes `package-lock.json`. Details in `02-node-npm-and-package-management.md`.

### 10.6 Add scripts

```json
"scripts": {
  "start": "node index.js",
  "dev": "node --watch --env-file=.env index.js",
  "check": "node --check index.js"
}
```

Run with `npm run dev`.

### 10.7 Other initializers

```bash
npm init vite@latest        # same as npm create vite@latest
npm create next-app
npm create astro
pnpm init
yarn init -y
```

`npm create <name>` is a shortcut for `npx create-<name>`.

### 10.8 Init defaults

Set personal defaults so `npm init` pre-fills them:

```bash
npm config set init-author-name "Your Name"
npm config set init-license "MIT"
```

---

## 11. A Tour of the Built-in Modules and Globals

### 11.1 Globals available everywhere

| Global | What it is |
| --- | --- |
| `globalThis` / `global` | The global object |
| `process` | Information and control of the running process |
| `console` | Logging |
| `Buffer` | Binary data |
| `setTimeout`, `setInterval`, `setImmediate`, `clear*` | Timers |
| `queueMicrotask` | Schedule a microtask |
| `structuredClone` | Deep clone |
| `fetch`, `Request`, `Response`, `Headers` | HTTP client API |
| `URL`, `URLSearchParams` | URL parsing |
| `AbortController`, `AbortSignal` | Cancellation |
| `TextEncoder`, `TextDecoder` | Text encoding |
| `performance` | High-resolution timing |
| `crypto` | Web Crypto |
| `require`, `module`, `exports`, `__dirname`, `__filename` | CommonJS wrapper variables (not true globals, available in CommonJS files only) |

### 11.2 Core modules by theme

| Theme | Modules |
| --- | --- |
| Files and paths | `fs`, `fs/promises`, `path`, `os`, `url` |
| Async primitives | `events`, `timers`, `timers/promises`, `util`, `stream`, `stream/promises` |
| Network | `http`, `https`, `http2`, `net`, `dgram`, `dns`, `tls` |
| Processes | `child_process`, `cluster`, `worker_threads`, `process` |
| Security and data | `crypto`, `zlib`, `buffer`, `string_decoder` |
| Tooling | `assert`, `test`, `readline`, `repl`, `inspector`, `perf_hooks`, `v8`, `vm`, `module` |

### 11.3 The node: prefix

Core modules can be imported with a `node:` prefix:

```js
const fs = require('node:fs');
import { readFile } from 'node:fs/promises';
```

The prefix makes it clear it is a built-in and cannot be shadowed by an npm package of the same name. Some newer modules (`node:test`, `node:sqlite`, `node:sea`) are **only** available with the prefix.

### 11.4 Listing built-ins

```bash
node -p "require('node:module').builtinModules.length"
```

### 11.5 Console is more than log

```js
console.log('plain');
console.error('to stderr');
console.table([{ a: 1, b: 2 }, { a: 3, b: 4 }]);
console.group('Group');
console.log('indented');
console.groupEnd();
console.time('t');
// ... work
console.timeEnd('t');           // t: 0.123ms
console.dir({ a: { b: { c: {} } } }, { depth: null });
console.assert(1 === 2, 'assertion failed message');
```

`console.log` writes to **stdout**; `console.error` and `console.warn` write to **stderr**. This matters when you pipe output.

### 11.6 Format specifiers

```js
console.log('%s is %d years old and %j', 'Ada', 36, { x: 1 });
// Ada is 36 years old and {"x":1}
```

---

## 12. Your First Real Programs

### 12.1 A script that reads a file

```js
// read.js
const { readFile } = require('node:fs/promises');

async function main() {
  const text = await readFile(__filename, 'utf8');
  console.log(`This file has ${text.split('\n').length} lines`);
}

main().catch((err) => {
  console.error(err);
  process.exitCode = 1;
});
```

### 12.2 A tiny HTTP server

```js
// server.js
const http = require('node:http');

const server = http.createServer((req, res) => {
  res.setHeader('Content-Type', 'application/json');
  res.end(JSON.stringify({ message: 'Hello', url: req.url }));
});

server.listen(3000, () => {
  console.log('Listening on http://localhost:3000');
});
```

Run `node --watch server.js` and visit `http://localhost:3000/anything`.

You will study this properly in `10-node-http-module.md`. In practice most people build on Express (the `../Express` folder).

### 12.3 A command-line tool with arguments

```js
// greet.js
const { parseArgs } = require('node:util');

const { values, positionals } = parseArgs({
  options: {
    shout: { type: 'boolean', short: 's' },
    times: { type: 'string', short: 't', default: '1' },
  },
  allowPositionals: true,
});

const name = positionals[0] ?? 'world';
const line = `Hello, ${name}!`;
for (let i = 0; i < Number(values.times); i++) {
  console.log(values.shout ? line.toUpperCase() : line);
}
```

```bash
node greet.js Ada --shout -t 2
# HELLO, ADA!
# HELLO, ADA!
```

`util.parseArgs` handles flags with no dependencies. Verified on Node 22: `parseArgs({ args: ['--a','1','-v'], options: { a:{type:'string'}, v:{type:'boolean', short:'v'} } }).values` gives `{ a: '1', v: true }`.

### 12.4 Using fetch

```js
const res = await fetch('https://api.github.com/zen');
console.log(res.status, await res.text());
```

(Top-level `await` works in ES modules and in the REPL.)

### 12.5 Timers

```js
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
process.nextTick(() => console.log('nextTick'));
Promise.resolve().then(() => console.log('promise'));
console.log('sync');
```

Typical output:

```
sync
nextTick
promise
timeout
immediate
```

(The `timeout`/`immediate` order from the main module is not guaranteed; see `06-node-event-loop.md`.)

---

## 13. Project Structure and Conventions

### 13.1 Small script projects

```
tool/
  bin/cli.js
  src/
  package.json
```

### 13.2 API projects

```
api/
  src/
    index.js            # entry: starts the server
    app.js              # builds the app (testable)
    config.js           # reads env
    routes/
    services/
    lib/
  test/
  package.json
  .env.example
```

Separating `app.js` from `index.js` makes testing easier because tests can import the app without opening a port.

### 13.3 Conventions worth adopting early

- Use **LTS** and pin it (`.nvmrc`, `engines`).
- Use the `node:` prefix for built-ins.
- Read configuration from **environment variables**, not hard-coded values.
- Commit the lockfile.
- Handle errors at the edge: unhandled promise rejections crash the process in modern Node.
- Prefer `async/await` over raw callbacks in new code.
- Prefer ES modules for new projects unless you have a reason not to.
- Add `"private": true` to apps so you never publish them accidentally.

### 13.4 Linting and formatting

Not part of Node, but almost universal:

```bash
npm install -D eslint prettier
```

### 13.5 Folder naming

Keep file names lowercase with dashes (`user-service.js`). Case-insensitive file systems (macOS, Windows) hide import-case bugs that then break on Linux servers.

---

## 14. Common Pitfalls

### 14.1 "command not found: node" after installing nvm

The shell has not loaded nvm. Restart the terminal or source your profile. Make sure the init lines exist in `~/.zshrc` or `~/.bashrc`.

### 14.2 Wrong Node version in a project

Symptom: syntax errors on newer features (`?.`, `??`, top-level await) or `fetch is not defined`. Check with `node -v`, add `.nvmrc`, add `engines`.

### 14.3 `Cannot use import statement outside a module`

You wrote ESM syntax in a CommonJS file. Fix by using `.mjs`, adding `"type": "module"`, or switching to `require`.

### 14.4 `require is not defined in ES module scope`

The opposite. Use `import`, or `createRequire` (see `01-node-modules.md`).

### 14.5 Global installs hide problems

A tool works for you because it is globally installed but fails for teammates and CI. Put tools in `devDependencies` and call through npm scripts or `npx`.

### 14.6 Blocking the event loop

```js
// Do not do this in a server
const start = Date.now();
while (Date.now() - start < 5000) {}   // freezes everything for 5s
```

### 14.7 Forgetting to handle promise rejections

```js
async function risky() { throw new Error('nope'); }
risky();   // unhandled rejection: crashes Node 15+ with exit code 1
```

### 14.8 EADDRINUSE

```
Error: listen EADDRINUSE: address already in use :::3000
```

Another process uses the port. Find it:

```bash
lsof -i :3000
kill <pid>
```

### 14.9 Mixing stdout and stderr

When piping (`node script.js > out.txt`), `console.error` still goes to the terminal. That is by design.

### 14.10 Using `node_modules` as a source of truth

Never edit files inside it. Reinstall regenerates it.

---

## Quick Cheat Sheet

```bash
# Install and versions
node -v && npm -v
nvm install --lts && nvm use --lts
echo "22" > .nvmrc && nvm use

# Run
node app.js arg1 --flag
node --watch app.js
node --env-file=.env app.js
node -e "console.log(1)"      node -p "1+1"
node --check file.js
node --run dev                # package.json script, no npm

# Debug
node --inspect-brk app.js

# Init
npm init -y
npm install <pkg>             # dependency
npm install -D <pkg>          # dev dependency
```

| Concept | One-liner |
| --- | --- |
| Node.js | JavaScript runtime built on V8 plus libuv |
| V8 | Compiles and runs JavaScript, manages memory |
| libuv | Event loop, async I/O, thread pool |
| LTS | Even-numbered majors with long support, use for production |
| REPL | Interactive shell started with `node` |
| `-e` / `-p` | Run or print a one-off expression |
| `--watch` | Built-in restart on change |
| `node:` prefix | Unambiguous built-in import |
| `package.json` `type` | Chooses `module` (ESM) or `commonjs` for `.js` files |
| `engines` | Declares supported Node versions |

---

## Practice Questions

1. What is the difference between Node.js and V8?

<details>
<summary>Answer</summary>

V8 is only the JavaScript engine (parse, compile, execute, garbage collect). Node.js is a runtime that embeds V8 and adds libuv (event loop and async I/O), a standard library (`fs`, `http`, ...) and the C++ bindings between them. V8 alone cannot read a file or open a socket.
</details>

2. What does libuv provide, and what is the default size of its thread pool?

<details>
<summary>Answer</summary>

libuv provides the event loop, cross-platform non-blocking I/O, timers and a thread pool for operations that cannot be done asynchronously by the OS (many file system calls, DNS lookup, some crypto and zlib work). The default pool size is 4, adjustable with `UV_THREADPOOL_SIZE`.
</details>

3. Name three things that exist in Node.js but not in a browser, and two that exist in the browser but not in Node.

<details>
<summary>Answer</summary>

Node only: `process`, `Buffer`, `require`/`__dirname` (CommonJS), direct file system access (`fs`), `child_process`. Browser only: `window`, `document` (DOM), `localStorage`, `alert`.
</details>

4. Which Node versions become LTS, and which should you run in production?

<details>
<summary>Answer</summary>

Even-numbered major releases (18, 20, 22, 24, ...) enter Long Term Support in October of their release year. Production should run an Active LTS or Maintenance LTS line that is not end of life, preferably Active LTS, on its latest patch.
</details>

5. How do you pin a Node version for a project, and how do teammates adopt it?

<details>
<summary>Answer</summary>

Add `.nvmrc` (or `.node-version`) with the version, for example `22`, and declare `"engines": { "node": ">=22" }` in `package.json`. Teammates run `nvm use` (or `nvm install`) in the project folder; fnm, Volta and CI `setup-node` can read the same files.
</details>

6. What is the difference between `node -e` and `node -p`?

<details>
<summary>Answer</summary>

`-e` (`--eval`) evaluates a string of JavaScript and runs it; you must call `console.log` to see output. `-p` (`--print`) evaluates the expression and prints its result automatically, for example `node -p "1+1"` prints `2`.
</details>

7. How do you restart a Node script automatically when files change without installing anything?

<details>
<summary>Answer</summary>

Use `node --watch script.js` (stable in Node 22). Use `--watch-path` to limit what is watched and `--watch-preserve-output` to keep the terminal output across restarts.
</details>

8. In `node --max-old-space-size=4096 app.js --port 3000`, which part is read by Node and which by the script?

<details>
<summary>Answer</summary>

`--max-old-space-size=4096` appears before the script name, so Node consumes it (V8 heap limit). `--port 3000` appears after, so it is passed to the script and shows up in `process.argv`.
</details>

9. Why does `console.error` still show on the terminal when you run `node app.js > out.txt`?

<details>
<summary>Answer</summary>

`console.log` writes to stdout (file descriptor 1), which was redirected to `out.txt`. `console.error` writes to stderr (file descriptor 2), which was not redirected, so it still appears on the terminal. Use `2> err.txt` or `&>` to capture it.
</details>

10. Why is "Node is single-threaded" only partly true, and what is the practical consequence?

<details>
<summary>Answer</summary>

Your JavaScript executes on one main thread, but Node uses other threads internally (libuv thread pool, V8 GC and compiler threads) and you can add `worker_threads`. The consequence: a long synchronous or CPU-heavy task on the main thread blocks every other request, so keep handlers short, use async I/O, and offload heavy computation to workers or other processes.
</details>
