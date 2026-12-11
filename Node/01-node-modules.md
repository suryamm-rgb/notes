# Node.js Modules

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Modules Exist](#1-why-modules-exist)
2. [CommonJS Basics: require and module.exports](#2-commonjs-basics-require-and-moduleexports)
3. [How CommonJS Works Internally](#3-how-commonjs-works-internally)
4. [ES Modules: import and export](#4-es-modules-import-and-export)
5. [Choosing the Module System: package.json type and Extensions](#5-choosing-the-module-system-packagejson-type-and-extensions)
6. [CommonJS vs ES Modules Compared](#6-commonjs-vs-es-modules-compared)
7. [Interoperability Between CommonJS and ESM](#7-interoperability-between-commonjs-and-esm)
8. [The node: Prefix and Built-in Modules](#8-the-node-prefix-and-built-in-modules)
9. [The Module Resolution Algorithm](#9-the-module-resolution-algorithm)
10. [Package Entry Points: main, exports and imports](#10-package-entry-points-main-exports-and-imports)
11. [Module Caching](#11-module-caching)
12. [Circular Dependencies](#12-circular-dependencies)
13. [Dynamic import](#13-dynamic-import)
14. [import.meta and Replacing CommonJS Variables](#14-importmeta-and-replacing-commonjs-variables)
15. [Module Patterns and Best Practices](#15-module-patterns-and-best-practices)
16. [Common Pitfalls](#16-common-pitfalls)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. Why Modules Exist

A **module** is a file (or package) that keeps its own scope and exposes only what it chooses. Before modules, JavaScript files shared one global scope, so names collided and dependencies were implicit.

Modules give you:

- **Encapsulation**: variables inside a file are private by default.
- **Reuse**: import the same logic from many places.
- **Explicit dependencies**: the top of a file shows what it needs.
- **Organization**: a big program becomes many small files.

Node.js supports two module systems:

| System | Syntax | Born |
| --- | --- | --- |
| **CommonJS (CJS)** | `require()` / `module.exports` | Node's original system (2009) |
| **ECMAScript Modules (ESM)** | `import` / `export` | JavaScript standard (ES2015), stable in Node since v12/v14 |

Both are alive and well in Node 22. Real projects often touch both, so you need to understand each and how they meet.

---

## 2. CommonJS Basics: require and module.exports

### 2.1 Exporting

```js
// math.js
function add(a, b) {
  return a + b;
}
const PI = 3.14159;

module.exports = { add, PI };
```

### 2.2 Importing

```js
// app.js
const { add, PI } = require('./math');
console.log(add(2, 3)); // 5
console.log(PI);        // 3.14159
```

Notes:

- `./math` is a relative path. The `.js` extension is optional in CommonJS.
- Without `./` or `/`, `require('math')` is treated as a built-in or an installed package, not a local file.

### 2.3 exports vs module.exports

Every CommonJS module has two names that **start** pointing to the same empty object:

```js
console.log(module.exports === exports); // true
```

So you can attach properties to either:

```js
exports.add = (a, b) => a + b;        // fine
module.exports.sub = (a, b) => a - b; // fine
```

But **reassigning** `exports` breaks the link, because `require` returns `module.exports`, not `exports`:

```js
exports = { add: () => 1 };  // WRONG: module.exports is still {}
```

```js
module.exports = { add: () => 1 };  // right
```

Rule of thumb: use `module.exports = ...` when exporting one thing, and `exports.name = ...` when adding named items.

### 2.4 Exporting a single function or class

```js
// logger.js
module.exports = function log(msg) {
  console.log(`[LOG] ${msg}`);
};
```

```js
const log = require('./logger');
log('hi');
```

```js
// user.js
class User {
  constructor(name) { this.name = name; }
}
module.exports = User;
```

### 2.5 Exporting JSON

```js
const config = require('./config.json'); // parsed automatically
console.log(config.port);
```

JSON is cached like any other module, and is parsed only once.

### 2.6 The three module-ish variables

Every CommonJS file can use:

| Variable | Meaning |
| --- | --- |
| `module` | Object describing the current module (`id`, `filename`, `exports`, `children`, `paths`, ...) |
| `exports` | Shortcut to `module.exports` |
| `require` | Function to load other modules |
| `__filename` | Absolute path to this file |
| `__dirname` | Absolute path to this file's directory |

Verified output of a quick check in a `.cjs` file:

```js
console.log(typeof require, typeof module, typeof exports, module.exports === exports);
// function object object true
```

### 2.7 Requiring directories

`require('./utils')` can resolve to a folder. Node looks for `./utils/package.json` (its `main`) or `./utils/index.js`. A common pattern is an `index.js` that re-exports siblings:

```js
// utils/index.js
module.exports = {
  ...require('./strings'),
  ...require('./numbers'),
};
```

### 2.8 Where require can appear

`require` is an ordinary function call, so it can run conditionally or lazily:

```js
function getParser(kind) {
  if (kind === 'yaml') return require('yaml');
  return JSON;
}
```

This flexibility is something static ESM `import` statements do not offer (but dynamic `import()` does, see section 13).

---

## 3. How CommonJS Works Internally

Understanding the wrapper explains many "magic" variables.

### 3.1 The module wrapper

Before running your file, Node wraps its code in a function:

```js
(function (exports, require, module, __filename, __dirname) {
  // your code lives here
});
```

This is why:

- Top-level `var` and `let` are local to the file, not global.
- `exports`, `require`, `module`, `__filename`, `__dirname` look global but are really function parameters.
- A top-level `return` is legal in CommonJS.
- `this` at the top level equals `module.exports` (and not `globalThis`).

```js
console.log(this === module.exports); // true (in CommonJS)
```

### 3.2 Sync loading

`require` is **synchronous**: Node reads the file, compiles it, runs it and returns `module.exports` before the next line executes. That is fine for startup but a poor fit for the browser, which is one reason ESM was designed to be asynchronous at the loader level.

### 3.3 The require function's helpers

```js
require.resolve('./math');       // absolute path, does not execute
require.resolve.paths('lodash'); // directories searched for 'lodash'
require.cache;                   // the module cache (object keyed by absolute path)
require.main;                    // the entry-point module object
```

Checking "am I the entry point":

```js
if (require.main === module) {
  console.log('run directly');
} else {
  console.log('imported by another file');
}
```

### 3.4 The Module object

```js
console.log(module.id);        // '.' for the entry module
console.log(module.filename);  // absolute path
console.log(module.loaded);    // false while executing, true after
console.log(module.parent);    // deprecated, use require.main
console.log(module.children);  // modules this file required
console.log(module.paths);     // lookup paths for node_modules
```

### 3.5 Simplified re-implementation

This toy loader makes the mechanism concrete:

```js
// mini-require.js
const fs = require('node:fs');
const path = require('node:path');
const vm = require('node:vm');

const cache = {};

function miniRequire(file) {
  const abs = path.resolve(file);
  if (cache[abs]) return cache[abs].exports;       // caching

  const module = { exports: {} };
  cache[abs] = module;                              // cache BEFORE running (handles cycles)

  const code = fs.readFileSync(abs, 'utf8');
  const wrapper = vm.runInThisContext(
    `(function (exports, require, module, __filename, __dirname) {${code}\n})`,
  );
  wrapper(module.exports, miniRequire, module, abs, path.dirname(abs));
  return module.exports;
}

module.exports = miniRequire;
```

Real Node adds extension probing, `node_modules` lookup, JSON handling, error messages and much more, but the core is exactly this.

---

## 4. ES Modules: import and export

ES modules are the language standard. They are **statically analyzable**: imports and exports are known before any code runs.

### 4.1 Named exports

```js
// math.mjs
export function add(a, b) { return a + b; }
export const PI = 3.14159;

// or collected at the end
function sub(a, b) { return a - b; }
export { sub };
```

```js
// app.mjs
import { add, PI } from './math.mjs';
console.log(add(1, 2), PI);
```

### 4.2 Default export

```js
// logger.mjs
export default function log(msg) {
  console.log(`[LOG] ${msg}`);
}
```

```js
import log from './logger.mjs';       // name is your choice
```

A module can have one default and any number of named exports:

```js
export default class User {}
export const ROLES = ['admin', 'user'];
```

```js
import User, { ROLES } from './user.mjs';
```

### 4.3 Renaming

```js
import { add as sum } from './math.mjs';
export { sub as subtract };
```

### 4.4 Namespace import

```js
import * as math from './math.mjs';
console.log(math.add(1, 2), math.PI);
```

The namespace object is frozen and read-only in shape.

### 4.5 Re-exporting (barrel files)

```js
// index.mjs
export { add, sub } from './math.mjs';
export * from './strings.mjs';
export * as dates from './dates.mjs';
export { default as User } from './user.mjs';
```

### 4.6 Side-effect-only import

```js
import './setup.mjs';   // run the file, import nothing
```

### 4.7 Important syntax rules

- **File extensions are mandatory** for relative imports in Node's ESM: `./math.mjs` or `./math.js`, never `./math`.
- Directory imports (`./utils`) do **not** resolve to `index.js` in ESM. Write `./utils/index.js`.
- `import` declarations are **hoisted**: they are processed before any other code in the file, no matter where they appear (but keep them at the top for clarity).
- ESM runs in **strict mode** automatically.
- Top-level `this` is `undefined`.
- Top-level `await` is allowed.

### 4.8 Live bindings

ESM exports are **live views** of the exporting variable, not copies. CommonJS gives you a snapshot of the value at the time of `require` (for primitives).

```js
// counter.mjs
export let count = 0;
export function increment() { count++; }
```

```js
// main.mjs
import { count, increment } from './counter.mjs';
console.log(count); // 0
increment();
console.log(count); // 1  (live binding updated)
// count = 5;       // TypeError: imports are read-only
```

The equivalent in CommonJS:

```js
// counter.cjs
let count = 0;
module.exports = { count, increment() { count++; } };

// main.cjs
const c = require('./counter.cjs');
c.increment();
console.log(c.count); // 0  (a copied value)
```

### 4.9 Top-level await

```js
// config.mjs
const res = await fetch('https://example.com/config.json');
export const config = await res.json();
```

Any module importing `config.mjs` waits until it finishes. Use sparingly: it delays startup and can interact badly with circular imports.

### 4.10 Strict, static and asynchronous

ESM loading has three phases:

1. **Construction**: find files, parse them, build the module graph.
2. **Instantiation**: allocate memory for exports and link imports to them.
3. **Evaluation**: run code, dependencies first.

Because linking happens before evaluation, a missing named export fails early with a `SyntaxError` ("does not provide an export named ...").

---

## 5. Choosing the Module System: package.json type and Extensions

Node decides how to treat a file by its extension and the nearest `package.json`.

| File | Treated as |
| --- | --- |
| `.cjs` | Always CommonJS |
| `.mjs` | Always ES module |
| `.js` | Depends on the nearest `package.json` `"type"` field |
| `.json` | JSON data |
| `.node` | Native addon (CommonJS only) |

### 5.1 The type field

```json
{ "type": "module" }
```

- `"type": "module"`: `.js` files are ESM.
- `"type": "commonjs"` (default when omitted): `.js` files are CommonJS.

The lookup walks upward from the file's directory to the first `package.json`. A nested `package.json` containing only `{ "type": "commonjs" }` can flip a subfolder.

### 5.2 Syntax detection (Node 22)

If there is **no** `"type"` field and a `.js` file contains ESM syntax (`import`/`export`), recent Node versions detect it and run it as ESM instead of failing. Still, setting `type` explicitly is better: it is faster and clearer for tools.

### 5.3 Strings via the command line

```bash
node --input-type=module -e "import os from 'node:os'; console.log(os.EOL === '\n')"
```

### 5.4 Practical recommendations

- **New app**: `"type": "module"`.
- **Old app**: keep CommonJS, migrate gradually using `.mjs` for new files.
- **Library**: ship both (dual package) or ESM-only if your users are on modern Node. See section 10.
- Config files for tools often need `.cjs` in ESM projects (for example `eslint.config.cjs`, `jest.config.cjs`).

### 5.5 Error messages you will meet

```
SyntaxError: Cannot use import statement outside a module
```

CommonJS file with `import`. Rename to `.mjs` or set `"type": "module"`.

```
ReferenceError: require is not defined in ES module scope, you can use import instead
```

ESM file using `require`. Use `import` or `createRequire`.

```
Error [ERR_MODULE_NOT_FOUND]: Cannot find module '/app/utils' imported from /app/index.js
```

Missing file extension or wrong path in ESM.

---

## 6. CommonJS vs ES Modules Compared

| Feature | CommonJS | ES Modules |
| --- | --- | --- |
| Syntax | `require`, `module.exports` | `import`, `export` |
| Loading | Synchronous | Asynchronous (parse, link, evaluate) |
| Analysis | Dynamic (at runtime) | Static (before running) |
| Exports are | Copies (of primitives) / shared object refs | Live bindings |
| File extensions | Optional | Required for relative imports |
| Directory index resolution | Yes | No |
| `__dirname`, `__filename` | Yes | No (use `import.meta.dirname`) |
| `require`, `module`, `exports` | Yes | No |
| Top-level `await` | No | Yes |
| Top-level `this` | `module.exports` | `undefined` |
| Strict mode | Opt-in | Always |
| Conditional loading | `require()` anywhere | `import()` (async) |
| Tree-shaking by bundlers | Hard | Easy |
| JSON import | `require('./x.json')` | `import x from './x.json' with { type: 'json' }` |
| Works in browsers | Needs bundler | Native |

### 6.1 JSON in ESM

```js
import data from './data.json' with { type: 'json' };
console.log(data);
```

The `with { type: 'json' }` import attribute is required. (Older syntax `assert` is removed in recent V8.)

Alternative:

```js
import { readFile } from 'node:fs/promises';
const data = JSON.parse(await readFile(new URL('./data.json', import.meta.url), 'utf8'));
```

### 6.2 Performance

For typical server startup differences are small. ESM can be slower to start in huge graphs because of async resolution, but it unlocks top-level await, tree-shaking and standards compatibility. Do not choose purely on speed.

---

## 7. Interoperability Between CommonJS and ESM

Real code mixes both. The rules are asymmetrical.

### 7.1 ESM importing CommonJS: allowed

```js
// math.cjs
module.exports = { add: (a, b) => a + b };
```

```js
// app.mjs
import math from './math.cjs';          // default import = module.exports
console.log(math.add(1, 2));

import { add } from './math.cjs';       // named import: works if Node can detect it
```

Named imports from CommonJS work through **static analysis** (`cjs-module-lexer`), which detects patterns like `exports.name = ...` and `module.exports = { a, b }`. If the shape is computed dynamically, it fails, so use the default import and destructure:

```js
import pkg from 'some-cjs-lib';
const { thing } = pkg;
```

`default` always equals `module.exports`.

### 7.2 CommonJS requiring ESM

Historically impossible (ESM is async), you needed `await import()`. In **Node 22** `require(esm)` is supported for ES modules that have **no top-level await**:

```js
// lib.mjs
export const answer = 42;
export default function hello() { return 'hi'; }
```

```js
// app.cjs
const lib = require('./lib.mjs');
console.log(lib.answer);          // 42
console.log(lib.default());       // 'hi'
```

The returned value is the **namespace object**. If the ESM has a default export, it lives at `.default`. Modules that use top-level await throw `ERR_REQUIRE_ASYNC_MODULE`.

(On Node 22.12+ this works without flags; older 22.x needed `--experimental-require-module`. It may print an experimental warning depending on the exact version.)

When you must support older runtimes, use dynamic import:

```js
// app.cjs
(async () => {
  const { answer } = await import('./lib.mjs');
  console.log(answer);
})();
```

### 7.3 Getting require inside ESM

```js
import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);

const legacy = require('./legacy.cjs');
const pkg = require('./package.json');
```

Useful for loading JSON or CommonJS-only packages and for `require.resolve`.

### 7.4 Replacing __dirname and __filename in ESM

```js
import { fileURLToPath } from 'node:url';
import path from 'node:path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
```

In Node 20.11+ and 21.2+ you can do it directly:

```js
console.log(import.meta.filename); // absolute path
console.log(import.meta.dirname);  // absolute directory
```

(Verified on Node 22: both are strings in an `.mjs` file.)

### 7.5 Default-export interop gotchas

When a transpiled (Babel or TypeScript) CommonJS module sets `exports.__esModule = true; exports.default = fn`, Node's ESM `import x from 'it'` gives you `module.exports` (the whole object), not `.default`. You then need `x.default`. This trips people when consuming old dual-published libraries.

### 7.6 Summary matrix

| From \ To | CommonJS | ESM |
| --- | --- | --- |
| **CommonJS** | `require()` | `await import()` always; `require()` in Node 22 if no top-level await |
| **ESM** | `import` (default = `module.exports`) | `import` |

### 7.7 What cannot be mixed within one file

You cannot use `import ... from` and `require()`/`module.exports` as the module system in the same file (except through `createRequire`). Pick one per file.

---

## 8. The node: Prefix and Built-in Modules

### 8.1 What it is

```js
const fs = require('node:fs');
import { join } from 'node:path';
```

The `node:` scheme explicitly names a **core module**. Benefits:

1. **No ambiguity**: `require('test')` could in theory be an npm package named `test`; `node:test` is always Node's runner.
2. **Security**: a malicious package named like a core module (`fs`) cannot shadow it.
3. **Some modules require it**: `node:test`, `node:sqlite`, `node:sea`, `node:test/reporters` exist only with the prefix.
4. It signals to readers and bundlers that this is not a dependency.

Without the prefix, core modules still work and always take priority over `node_modules` for the classic names.

### 8.2 Built-in subpaths

```js
import { readFile } from 'node:fs/promises';
import { setTimeout as sleep } from 'node:timers/promises';
import { pipeline } from 'node:stream/promises';
import { parseArgs, promisify } from 'node:util';
```

### 8.3 Listing them

```js
import { builtinModules, isBuiltin } from 'node:module';

console.log(builtinModules.length);
console.log(isBuiltin('node:fs'));   // true
console.log(isBuiltin('lodash'));    // false
```

### 8.4 Enforcing it with ESLint

The `unicorn/prefer-node-protocol` rule rewrites `require('fs')` to `require('node:fs')` automatically.

---

## 9. The Module Resolution Algorithm

When you write `require('x')`, Node must decide **which file** that means.

### 9.1 CommonJS resolution (simplified)

```
require(X) from module at path Y

1. If X is a core module (fs, node:fs, ...)         -> return it
2. If X begins with '/', './' or '../'
     a. Try as a FILE:      X, X.js, X.json, X.node
     b. Try as a DIRECTORY: X/package.json "main", X/index.js, X/index.json, X/index.node
3. Otherwise X is a bare specifier (a package name):
     look in node_modules folders walking UP from Y:
        Y/node_modules/X
        Y/../node_modules/X
        ... up to the filesystem root
     in each, try as a file, then as a directory (using package.json "exports" or "main")
4. If nothing matched -> throw MODULE_NOT_FOUND
```

### 9.2 Example walk

Requiring `lodash` from `/home/me/proj/src/app.js` checks, in order:

```
/home/me/proj/src/node_modules/lodash
/home/me/proj/node_modules/lodash
/home/me/node_modules/lodash
/home/node_modules/lodash
/node_modules/lodash
```

You can print the real search list:

```js
console.log(require.resolve.paths('lodash'));
```

Also checked afterwards are global folders from `NODE_PATH` and `$HOME/.node_modules` (legacy, avoid).

### 9.3 Extension order

For `require('./config')`:

1. `./config` (exact file name)
2. `./config.js`
3. `./config.json`
4. `./config.node`
5. `./config/package.json` (`main`) or `./config/index.js` ...

### 9.4 ESM resolution differences

- Relative and absolute specifiers must include the **full file name with extension**.
- No `index.js` fallback for directories.
- No automatic `.js`/`.json` probing.
- Bare specifiers resolve through `node_modules` and the package's `exports` map only.
- `import` specifiers are URLs, so special characters need escaping. `file:` URLs work.
- Conditions used are `import`, `node`, `default` (CommonJS uses `require`, `node`, `default`).
- Resolution is **case-sensitive** regardless of OS cache.

### 9.5 Inspecting resolution

```js
// CommonJS
console.log(require.resolve('node:fs'));         // 'node:fs'
console.log(require.resolve('./math'));          // absolute path of math.js
```

```js
// ESM
console.log(import.meta.resolve('./math.mjs'));  // file:///abs/path/math.mjs
console.log(import.meta.resolve('node:fs'));     // 'node:fs'
```

### 9.6 Symlinks

Node resolves symlinks to their real path before caching (unless `--preserve-symlinks`). This is why pnpm's symlinked layout works and why the same package in two symlinked places is one module instance.

### 9.7 NODE_PATH and custom roots

You can set `NODE_PATH=./src` so `require('utils/x')` works, but this is discouraged: it is invisible to editors, bundlers and TypeScript. Prefer subpath `imports` (section 10.4) or workspaces.

### 9.8 Customizing resolution

- `module.register()` (loader hooks) lets you customize `resolve` and `load` for ESM (used by TypeScript runners).
- `Module._resolveFilename` is a private CommonJS hook used by tools like `module-alias`. Avoid it in new code.

---

## 10. Package Entry Points: main, exports and imports

### 10.1 main

The legacy entry for a package:

```json
{ "name": "my-lib", "main": "./lib/index.js" }
```

`require('my-lib')` loads that file. Any file inside the package can also be reached via deep paths (`my-lib/lib/internal.js`), which leaks internals.

### 10.2 exports

The modern field. It **encapsulates** the package: only listed paths are importable, and it supports conditional entry points.

```json
{
  "name": "my-lib",
  "type": "module",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs",
      "default": "./dist/index.js"
    },
    "./utils": "./dist/utils.js",
    "./package.json": "./package.json"
  }
}
```

Behavior:

- `import 'my-lib'` picks `import` condition. `require('my-lib')` picks `require`.
- `my-lib/utils` works. `my-lib/dist/secret.js` throws `ERR_PACKAGE_PATH_NOT_EXPORTED`.
- Order matters inside a condition object: the first matching key wins, so put `default` last.

Common condition names: `node`, `import`, `require`, `default`, `types` (TypeScript), `browser`, `development`, `production`, `module-sync`.

Shorthand for a single entry:

```json
{ "exports": "./index.js" }
```

### 10.3 Subpath patterns

```json
{
  "exports": {
    "./features/*": "./src/features/*.js",
    "./internal/*": null
  }
}
```

`null` blocks a path explicitly.

### 10.4 imports (private aliases)

Within **your own package**, keys starting with `#` map to files:

```json
{
  "imports": {
    "#db": "./src/db/index.js",
    "#utils/*": "./src/utils/*.js"
  }
}
```

```js
import db from '#db';
import { slug } from '#utils/slug';
```

No bundler or path-mapping tooling is needed. They work in both CommonJS and ESM. Imports can be conditional too (for example swap a mock under a `test` condition).

### 10.5 Self-referencing

A package with `exports` can import itself by name:

```js
import { thing } from 'my-lib/utils';  // inside my-lib's own files
```

### 10.6 Dual packages in brief

Publishing both CJS and ESM builds risks the **dual package hazard**: a project loading both builds gets two instances (separate state). Mitigations: ESM-only releases (now viable thanks to `require(esm)` in Node 22), or a thin CJS wrapper that re-exports the ESM, or keeping state in a shared CJS file.

### 10.7 Entry-point check for a library

```bash
node -e "console.log(require.resolve('my-lib'))"
node --input-type=module -e "console.log(import.meta.resolve('my-lib'))"
```

---

## 11. Module Caching

### 11.1 The rule

A module is loaded and executed **once**. Later `require`/`import` calls return the same exports object from the cache.

```js
// counter.js
console.log('counter.js is executing');
let n = 0;
module.exports = { next: () => ++n };
```

```js
// main.js
const a = require('./counter');
const b = require('./counter');
console.log(a === b);   // true
console.log(a.next());  // 1
console.log(b.next());  // 2 (same instance, shared state)
```

`counter.js is executing` prints only once.

### 11.2 Where the cache lives

CommonJS: `require.cache`, an object keyed by **resolved absolute filename**.

```js
console.log(Object.keys(require.cache));   // [ '/abs/path/main.js' ] (plus loaded modules)
```

Verified: in a fresh script with nothing else required, `Object.keys(require.cache).length` is `1` (just the entry file).

### 11.3 Singleton pattern for free

Because of caching, a module exporting an instance behaves like a singleton:

```js
// db.js
const { Pool } = require('pg');
module.exports = new Pool({ connectionString: process.env.DATABASE_URL });
```

Every file that requires `db.js` shares the same pool.

### 11.4 Clearing the cache (CommonJS)

```js
delete require.cache[require.resolve('./config')];
const fresh = require('./config');   // re-executes the file
```

Use only for tests or hot-reload tools. Dependent modules still hold references to the old exports.

### 11.5 ESM cache

ESM keeps a separate cache keyed by **URL**. There is **no public API to evict** an ES module. A common trick for tests or reloads is a cache-busting query:

```js
const fresh = await import(`./config.mjs?update=${Date.now()}`);
```

Each distinct URL is a new module instance, and the old ones stay in memory, so this leaks if used in a loop.

### 11.6 Different paths, different instances

The cache is keyed by path. If two copies of a package exist (`node_modules/a/node_modules/lodash` and `node_modules/lodash`), you get two separate instances. This is why `instanceof` checks sometimes fail across packages, and why you deduplicate dependencies (`npm dedupe`).

Case sensitivity also matters: on case-insensitive file systems, `./User.js` and `./user.js` may be treated as different cache keys, causing double loading. Match file name casing exactly.

### 11.7 Mutation sharing

Because everyone gets the same object, mutating an imported object affects every importer:

```js
// settings.js
module.exports = { debug: false };

// a.js
require('./settings').debug = true;

// b.js
console.log(require('./settings').debug); // true if a.js ran first
```

Treat exports as read-only (or `Object.freeze` them) unless shared mutable state is deliberate.

---

## 12. Circular Dependencies

A cycle occurs when `a` requires `b` and `b` requires `a` (directly or through others).

### 12.1 CommonJS behavior

Node returns the **partially completed** `module.exports` of the module still loading.

```js
// a.js
console.log('a starts');
exports.done = false;
const b = require('./b');
console.log('in a, b.done =', b.done);
exports.done = true;
console.log('a done');
```

```js
// b.js
console.log('b starts');
exports.done = false;
const a = require('./a');          // a is only half finished here
console.log('in b, a.done =', a.done);
exports.done = true;
console.log('b done');
```

```js
// main.js
console.log('main starts');
const a = require('./a');
const b = require('./b');
console.log('in main, a.done =', a.done, ', b.done =', b.done);
```

Running `node main.js` prints:

```
main starts
a starts
b starts
in b, a.done = false
b done
in a, b.done = true
a done
in main, a.done = true , b.done = true
```

(This is the example from Node's own docs. The key: when `b` asks for `a`, it receives the unfinished exports object with `done: false`.)

### 12.2 Why this is dangerous with module.exports reassignment

```js
// a.js
const b = require('./b');
module.exports = { name: 'a', b };    // replaces the object AFTER b already captured the old one
```

```js
// b.js
const a = require('./a');   // gets the OLD empty {} (a has not reassigned yet)
module.exports = { name: 'b', a };
```

`b` keeps a stale `{}` forever. Using `exports.x = ...` (mutating) rather than reassigning, or deferring the `require` into a function, avoids it.

### 12.3 ESM behavior

ESM handles cycles via live bindings, but a binding accessed before its module evaluated is in the **temporal dead zone**:

```js
// a.mjs
import { b } from './b.mjs';
export const a = 'A';
console.log('a sees b =', b);
```

```js
// b.mjs
import { a } from './a.mjs';
export const b = 'B';
console.log('b sees a =', a);   // ReferenceError: Cannot access 'a' before initialization
```

Evaluation goes depth-first, so `b.mjs` runs first and touches `a` before it exists. Function declarations are hoisted and **are** usable early, which is why cycles between modules that only use each other's functions at call time work fine.

### 12.4 How to break cycles

1. **Extract shared code** into a third module that both import (most common fix).
2. **Lazy require**: move `require` inside the function that needs it.

```js
function handler() {
  const orders = require('./orders');   // loaded when called, after startup finished
  return orders.list();
}
```

3. **Dependency injection**: pass the dependency as a parameter.
4. **Merge** modules that are really one concept.
5. Use a tool to find them: `npx madge --circular src/`.

### 12.5 Spotting symptoms

- A function you imported is `undefined` or "is not a function" only in certain load orders.
- An object is `{}` unexpectedly.
- Behavior changes depending on which file is the entry point.

---

## 13. Dynamic import

### 13.1 Syntax

`import()` looks like a function but is syntax. It returns a **promise** for the module namespace.

```js
const mod = await import('./math.mjs');
console.log(mod.add(1, 2));
console.log(mod.default);   // default export if any
```

### 13.2 Works in both systems

CommonJS files can use it (the only fully supported bridge to ESM in older versions):

```js
// app.cjs
async function main() {
  const { default: chalk } = await import('chalk');
  console.log(chalk.green('ok'));
}
main();
```

### 13.3 Use cases

**Load only when needed (lazy loading):**

```js
async function exportPdf(data) {
  const { generate } = await import('./pdf-generator.js'); // heavy dependency
  return generate(data);
}
```

**Choose implementation at runtime:**

```js
const driver = await import(`./drivers/${process.env.DB_DRIVER}.js`);
```

Validate the variable: user-controlled input here is a code-execution risk.

**Feature detection / optional dependencies:**

```js
let sharp;
try {
  ({ default: sharp } = await import('sharp'));
} catch {
  sharp = null;       // fall back
}
```

**Plugin systems:**

```js
for (const file of pluginFiles) {
  const plugin = await import(pathToFileURL(file).href);
  plugin.register(app);
}
```

### 13.4 Absolute paths need file URLs

On Windows, `import('C:\\x\\y.js')` fails because `C:` looks like a URL scheme. Convert first:

```js
import { pathToFileURL } from 'node:url';
const mod = await import(pathToFileURL('/abs/path/plugin.js').href);
```

### 13.5 Import attributes

```js
const { default: data } = await import('./data.json', { with: { type: 'json' } });
```

### 13.6 Errors

```js
try {
  await import('./missing.mjs');
} catch (err) {
  console.log(err.code); // ERR_MODULE_NOT_FOUND
}
```

### 13.7 Parallel loading

```js
const [a, b] = await Promise.all([import('./a.mjs'), import('./b.mjs')]);
```

### 13.8 Dynamic import and caching

Dynamic imports use the same cache as static ones: the second `import('./x.mjs')` returns the same namespace without re-executing.

### 13.9 Verified example

```js
// run as .mjs
const m = await import('node:os');
console.log(typeof m.default.cpus);   // 'function'
```

Built-ins expose both a default (the whole module) and named exports.

---

## 14. import.meta and Replacing CommonJS Variables

`import.meta` is an object with metadata about the **current ES module**. It exists only in ESM.

### 14.1 Properties in Node 22

| Property | Meaning |
| --- | --- |
| `import.meta.url` | `file:///absolute/path/to/this-file.mjs` |
| `import.meta.dirname` | Absolute directory path (Node 20.11+) |
| `import.meta.filename` | Absolute file path (Node 20.11+) |
| `import.meta.resolve(spec)` | Resolve a specifier to a URL string, synchronously |
| `import.meta.main` | `true` if this module is the entry point (newer Node releases) |

### 14.2 The CommonJS to ESM translation table

| CommonJS | ESM equivalent |
| --- | --- |
| `__filename` | `import.meta.filename` or `fileURLToPath(import.meta.url)` |
| `__dirname` | `import.meta.dirname` or `path.dirname(fileURLToPath(import.meta.url))` |
| `require('x')` | `import x from 'x'` |
| `require.resolve('x')` | `import.meta.resolve('x')` |
| `require.main === module` | `import.meta.main` |
| `module.exports = x` | `export default x` |
| `exports.y = 1` | `export const y = 1` |
| `require('./data.json')` | `import data from './data.json' with { type: 'json' }` |
| `require.cache` | no equivalent |

### 14.3 Building paths relative to the current file

```js
import { readFile } from 'node:fs/promises';

const text = await readFile(new URL('./template.html', import.meta.url), 'utf8');
```

`new URL(relative, import.meta.url)` is the idiomatic, cross-platform way, and `fs` accepts URL objects directly.

```js
import path from 'node:path';
const configPath = path.join(import.meta.dirname, 'config', 'app.json');
```

### 14.4 Entry-point detection on older Node

```js
import { pathToFileURL } from 'node:url';
const isMain = import.meta.url === pathToFileURL(process.argv[1]).href;
if (isMain) main();
```

(Symlinked entries may need `fs.realpathSync(process.argv[1])` first.)

### 14.5 Does not exist in CommonJS

`import.meta` is a syntax error in CJS files. Conversely, `typeof __dirname` is `'undefined'` in ESM. Verified in a `.mjs` file:

```js
console.log(typeof require);              // 'undefined'
console.log(typeof import.meta.url);      // 'string'
console.log(typeof import.meta.dirname);  // 'string'
console.log(typeof import.meta.filename); // 'string'
```

### 14.6 URL specifics

`import.meta.url` is a URL, not a path. Spaces are encoded as `%20`. Use `fileURLToPath()` to get a usable path:

```js
import { fileURLToPath } from 'node:url';
console.log(fileURLToPath(import.meta.url));
```

---

## 15. Module Patterns and Best Practices

### 15.1 Prefer named exports

Named exports give consistent names across the codebase, better editor auto-import, and help tree-shaking:

```js
export function createUser() {}
export function deleteUser() {}
```

Use a default export for things that are truly "the one thing" a module is (a class, a React component).

### 15.2 Keep modules small and focused

One responsibility per file. If you cannot describe the module in one sentence, split it.

### 15.3 Revealing module pattern

```js
// counter.js
let count = 0;                    // private

function increment() { return ++count; }
function reset() { count = 0; }

module.exports = { increment, reset };   // public API only
```

### 15.4 Factory instead of singleton for testability

```js
// mailer.js
module.exports = function createMailer({ host, port }) {
  return { send: (msg) => console.log(`send via ${host}:${port}`, msg) };
};
```

Tests can create instances with fake config rather than fighting the cache.

### 15.5 Barrel files, with care

`index.js` that re-exports everything is convenient, but it can pull in a large graph (slow startup, cycles, defeats tree-shaking). Use them at public boundaries, not for every folder.

### 15.6 Do not do heavy work at import time

Importing should not open connections, start servers or read big files. Export functions (`init()`, `start()`) and let the entry point call them. This makes tests and tools safe.

### 15.7 Order of imports

Group: built-ins first, then third-party, then local. It improves readability and avoids accidental dependency cycles.

```js
import fs from 'node:fs';

import express from 'express';

import { config } from './config.js';
```

### 15.8 Migration path from CommonJS to ESM

1. Upgrade to current LTS Node.
2. Add `"type": "module"` (or rename one file at a time to `.mjs`).
3. Replace `require` with `import`, `module.exports` with `export`.
4. Add `.js` extensions to relative imports; replace directory imports with `/index.js`.
5. Replace `__dirname`/`__filename` with `import.meta.dirname`/`filename`.
6. Rename config files that must stay CommonJS to `.cjs`.
7. Fix JSON imports with import attributes.
8. Update test tooling (Node's test runner, Vitest and Jest with ESM flags all work).

### 15.9 TypeScript note

TypeScript with `"module": "nodenext"` follows Node's rules exactly: file extensions in imports (write `./x.js` even for `x.ts`), `type` field decides module format. Match your `tsconfig` to Node's behavior to avoid runtime surprises.

---

## 16. Common Pitfalls

### 16.1 Reassigning exports

```js
exports = function () {};          // silently exports {}
```

Fix: `module.exports = function () {}`.

### 16.2 Forgetting file extensions in ESM

```js
import { add } from './math';      // ERR_MODULE_NOT_FOUND
import { add } from './math.js';   // correct
```

### 16.3 Using __dirname in ESM

```
ReferenceError: __dirname is not defined in ES module scope
```

Use `import.meta.dirname`.

### 16.4 Named imports from CommonJS that fail

```
SyntaxError: Named export 'x' not found. The requested module 'pkg' is a CommonJS module...
```

Use `import pkg from 'pkg'; const { x } = pkg;`.

### 16.5 Mixing relative paths with process.cwd()

`require('./x')` is relative to the **file**. `fs.readFile('./x')` is relative to the **current working directory**. Build absolute paths with `__dirname` or `import.meta.dirname`.

### 16.6 Circular dependency half-initialized exports

See section 12. Prefer extracting shared code.

### 16.7 Relying on require.cache tricks in ESM

`require.cache` does not affect ES modules.

### 16.8 Top-level await blocking startup

A slow awaited network call at the top of a widely imported module delays the whole app. Wrap it in an exported async function instead.

### 16.9 Importing JSON without attributes

```
TypeError [ERR_IMPORT_ATTRIBUTE_MISSING]: Module "file:///.../data.json" needs an import attribute of "type: json"
```

Add `with { type: 'json' }`.

### 16.10 Bare specifier typos that resolve to core modules

`require('events')` gives the core EventEmitter, not an npm package named `events`. Install-and-forget bugs happen when npm's `events` package (a browser polyfill) is shadowed. Use `node:events` to be explicit.

### 16.11 Deep imports blocked by exports

```
Error [ERR_PACKAGE_PATH_NOT_EXPORTED]: Package subpath './lib/x' is not defined by "exports"
```

The library intentionally hides it. Use its public entry points.

### 16.12 Differing instances between CJS and ESM builds

Loading both builds of a dual package creates two states. Check which condition each consumer resolves.

---

## Quick Cheat Sheet

```js
// ---------- CommonJS ----------
const fs = require('node:fs');
const { add } = require('./math');
module.exports = { add };            // many
module.exports = function () {};     // one
exports.name = 'x';                  // add a property (never reassign exports)
require.resolve('./x');  require.cache;  require.main === module;
__filename; __dirname;

// ---------- ES Modules ----------
import fs from 'node:fs';
import { add } from './math.js';      // extension required
import * as ns from './math.js';
import data from './d.json' with { type: 'json' };
export const x = 1;
export default function () {}
export { a as b };  export * from './m.js';
const mod = await import('./lazy.js');   // dynamic
import.meta.url;  import.meta.dirname;  import.meta.filename;

// ---------- Interop ----------
import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);
```

| Topic | Remember |
| --- | --- |
| Which system for `.js`? | Nearest `package.json` `type` (`commonjs` default) |
| `.cjs` / `.mjs` | Force CommonJS / ESM |
| ESM extensions | Always required for relative paths |
| `exports` vs `module.exports` | `require` returns `module.exports` |
| Cache | One execution per resolved file; `require.cache` |
| Cycles | CJS gives partial exports; ESM gives live bindings (TDZ risk) |
| `require(esm)` | Works in Node 22 unless the ESM has top-level await |
| `import()` | Async, works everywhere, returns namespace |
| `node:` prefix | Explicit core module; required for `node:test`, `node:sqlite` |
| `exports` field | Encapsulates package, conditional entries |
| `imports` field | Private `#alias` mappings |

---

## Practice Questions

1. What is the difference between `exports` and `module.exports`, and why does `exports = {...}` not work?

<details>
<summary>Answer</summary>

Both start as references to the same object. `require()` returns `module.exports`. Assigning `exports = ...` only rebinds the local variable and leaves `module.exports` as the original empty object, so nothing useful is exported. Mutate (`exports.x = ...`) or assign to `module.exports` instead.
</details>

2. What function wrapper does Node put around a CommonJS file, and what does it explain?

<details>
<summary>Answer</summary>

`(function (exports, require, module, __filename, __dirname) { ... })`. It explains why top-level variables are file-local, why those five names look global, why top-level `return` is allowed and why top-level `this` equals `module.exports`.
</details>

3. How does Node decide whether a `.js` file is CommonJS or ESM?

<details>
<summary>Answer</summary>

It looks for the nearest `package.json` and reads `"type"`: `"module"` means ESM, `"commonjs"` or missing means CommonJS. `.mjs` is always ESM and `.cjs` always CommonJS. Recent Node versions also try syntax detection when no `type` is set, but explicit `type` is recommended.
</details>

4. Why does `import { add } from './math'` fail in ESM, and how do you fix it?

<details>
<summary>Answer</summary>

ESM resolution does not probe extensions or directory index files. The specifier must be the full path: `./math.js` (or `./math.mjs`, or `./utils/index.js` for directories). It fails with `ERR_MODULE_NOT_FOUND`.
</details>

5. Explain live bindings and show how they differ from CommonJS exports.

<details>
<summary>Answer</summary>

An ESM import is a read-only view onto the exporting module's variable, so if the exporter changes `export let count`, importers see the new value. In CommonJS, `module.exports = { count }` copies the primitive at export time, so later changes inside the module are not reflected in the already-captured property.
</details>

6. How do you use `__dirname` equivalents and `require` inside an ES module?

<details>
<summary>Answer</summary>

Use `import.meta.dirname` and `import.meta.filename` (Node 20.11+), or `path.dirname(fileURLToPath(import.meta.url))`. For `require`, create one with `createRequire(import.meta.url)` from `node:module`. For URLs relative to the file use `new URL('./x', import.meta.url)`.
</details>

7. Describe the CommonJS resolution steps for `require('lodash')` from `/proj/src/app.js`.

<details>
<summary>Answer</summary>

It is not a core module and not a relative path, so Node walks up looking for `node_modules/lodash`: `/proj/src/node_modules`, `/proj/node_modules`, `/node_modules`. In the first match it uses `package.json` (`exports` or `main`) or `index.js`. If nothing is found it throws `MODULE_NOT_FOUND`.
</details>

8. What does the module cache guarantee, and how can you clear it in CommonJS?

<details>
<summary>Answer</summary>

Each resolved file is executed once; later requires return the same `module.exports` object, so state is shared and a module exporting an instance acts like a singleton. In CommonJS you can `delete require.cache[require.resolve('./x')]` to force a reload. ES modules have no public eviction, only cache-busting query strings (which leak memory).
</details>

9. What happens with a circular dependency in CommonJS, and how do you avoid problems?

<details>
<summary>Answer</summary>

The second module to load receives the first module's partially populated `module.exports` at that moment. Properties assigned later are not yet present, and reassigning `module.exports` afterwards leaves the other module with a stale object. Avoid by extracting shared code into a third module, moving the `require` inside the function that uses it, using dependency injection, or restructuring.
</details>

10. When would you use dynamic `import()` and what does it return?

<details>
<summary>Answer</summary>

It returns a promise for the module namespace object (with `default` plus named exports). Use it for lazy-loading heavy code, choosing a module at runtime, optional dependencies, plugin loading, and for loading ESM from CommonJS code on versions where `require(esm)` is unavailable or when the ESM uses top-level await. Absolute filesystem paths must be converted to `file://` URLs first.
</details>
