# Node.js Testing

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why test](#1-why-test)
2. [Your first test with node:test](#2-your-first-test-with-nodetest)
3. [The assert module](#3-the-assert-module)
4. [Organizing tests: describe, it, hooks](#4-organizing-tests-describe-it-hooks)
5. [Running tests and the CLI](#5-running-tests-and-the-cli)
6. [Testing async code](#6-testing-async-code)
7. [Test options: skip, todo, only, timeout, concurrency](#7-test-options-skip-todo-only-timeout-concurrency)
8. [Mocks, spies and stubs](#8-mocks-spies-and-stubs)
9. [Mocking timers and dates](#9-mocking-timers-and-dates)
10. [Mocking modules](#10-mocking-modules)
11. [Snapshot testing](#11-snapshot-testing)
12. [Testing HTTP servers](#12-testing-http-servers)
13. [Testing databases and external services](#13-testing-databases-and-external-services)
14. [Code coverage](#14-code-coverage)
15. [Reporters and CI](#15-reporters-and-ci)
16. [Test runners comparison](#16-test-runners-comparison)
17. [Test-driven development](#17-test-driven-development)
18. [Test design: unit, integration, end-to-end](#18-test-design-unit-integration-end-to-end)
19. [Common mistakes](#19-common-mistakes)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. Why test

Tests are executable documentation and a safety net. They let you change code and know within seconds whether you broke something. For a Node backend they also verify things that are tedious to check by hand: error paths, edge cases, authorization rules, and integration with databases.

Since Node 18 there is a **built-in test runner**, `node:test` (stable since Node 20). It needs no install, supports ESM and CommonJS, has mocking, coverage, watch mode, and reporters. That is what this note uses. Section 16 compares it with Jest, Vitest, and others.

---

## 2. Your first test with node:test

Create `sum.js`:

```js
export function sum(a, b) {
  return a + b;
}
```

Create `sum.test.js`:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { sum } from './sum.js';

test('sum adds two numbers', () => {
  assert.equal(sum(1, 2), 3);
});

test('sum handles negatives', () => {
  assert.equal(sum(-1, -2), -3);
});
```

Run:

```bash
node --test
```

Output (abbreviated, verified on Node 22 with similar tests):

```text
✔ sum adds two numbers (0.5ms)
✔ sum handles negatives (0.1ms)
ℹ tests 2
ℹ pass 2
ℹ fail 0
```

A test **passes** if the function returns (or its promise resolves) without throwing. It **fails** if anything throws, usually an `AssertionError`.

The structure of every test: **Arrange** (set up), **Act** (call the code), **Assert** (check the result).

```js
test('discount applies to totals over 100', () => {
  const cart = { items: [{ price: 120 }] };      // arrange
  const total = checkout(cart);                  // act
  assert.equal(total, 108);                      // assert (10 percent off)
});
```

CommonJS version:

```js
const { test } = require('node:test');
const assert = require('node:assert/strict');
```

---

## 3. The assert module

`node:assert` is Node's built-in assertion library. **Import the strict version** (`node:assert/strict`): in strict mode `assert.equal` is `===` and `deepEqual` is `deepStrictEqual`. Legacy mode uses loose `==`, which hides bugs (`'1' == 1`).

```js
import assert from 'node:assert/strict';
```

| Assertion | Checks |
|---|---|
| `assert(value)` or `assert.ok(value)` | Truthy |
| `assert.equal(a, b)` | `a === b` (strict mode) |
| `assert.notEqual(a, b)` | `a !== b` |
| `assert.deepEqual(a, b)` | Structural equality, same prototypes, strict values |
| `assert.notDeepEqual(a, b)` | Not structurally equal |
| `assert.throws(fn, expected)` | `fn` throws a matching error |
| `assert.doesNotThrow(fn)` | `fn` does not throw |
| `assert.rejects(promiseOrFn, expected)` | Promise rejects with a matching error |
| `assert.doesNotReject(p)` | Promise resolves |
| `assert.match(string, regex)` | String matches a regular expression |
| `assert.doesNotMatch(string, regex)` | No match |
| `assert.ifError(value)` | Throws if value is not null or undefined |
| `assert.fail(message)` | Always fails |
| `assert.partialDeepStrictEqual(a, b)` | Subset comparison (newer Node versions) |

Examples:

```js
assert.equal(1 + 1, 2);
assert.deepEqual({ a: [1, 2] }, { a: [1, 2] });          // passes
assert.notDeepEqual({ a: 1 }, { a: '1' });                // strict: 1 !== '1'

assert.throws(() => JSON.parse('{bad'), SyntaxError);     // class
assert.throws(() => parseAge('x'), { message: 'Invalid age' });          // object of properties
assert.throws(() => parseAge('x'), /invalid/i);                           // regex on message
assert.throws(() => parseAge('x'), (err) => err.code === 'E_AGE');        // function returning true

await assert.rejects(fetchUser(-1), { name: 'NotFoundError', code: 'NOT_FOUND' });
```

A failing `deepEqual` prints a diff, which makes the reason obvious:

```text
AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected
  {
+   a: 1
-   a: 2
  }
```

Custom message as last argument: `assert.equal(total, 108, 'discount missing')`.

A frequent bug: `assert.throws(asyncFn)` does not work for async functions. Use `assert.rejects`.

The test context also carries assertions: `t.assert.equal(...)` (Node 22.2+). They are the same functions but they count towards `t.plan(n)`, and snapshot assertions are available on `t.assert`.

---

## 4. Organizing tests: describe, it, hooks

`describe` groups related tests into a **suite**. `it` is an alias for `test` and reads naturally in a behaviour-driven style.

```js
import { describe, it, before, after, beforeEach, afterEach } from 'node:test';
import assert from 'node:assert/strict';

describe('Stack', () => {
  let stack;

  before(() => console.log('once before all tests in this suite'));
  after(() => console.log('once after all tests in this suite'));
  beforeEach(() => { stack = new Stack(); });     // fresh state for every test
  afterEach(() => { stack = null; });

  it('starts empty', () => {
    assert.equal(stack.size, 0);
  });

  it('pushes items', () => {
    stack.push(1);
    assert.equal(stack.size, 1);
  });

  describe('pop', () => {
    it('returns the last item', () => {
      stack.push('a');
      assert.equal(stack.pop(), 'a');
    });
    it('throws when empty', () => {
      assert.throws(() => stack.pop(), /empty/);
    });
  });
});
```

Hook behaviour:

- `before` and `after` run once per suite; `beforeEach` and `afterEach` run around every test (including those in nested suites).
- Hooks can be `async`, and the runner awaits them.
- `after` runs even when tests fail, so it is the right place to close servers and database connections.
- Hooks can also be used **inside** a `test` through the context: `t.after(() => cleanup())`, handy for cleanup tied to one test.

Subtests with the context `t`:

```js
import { test } from 'node:test';

test('parent', async (t) => {
  await t.test('child one', () => { /* ... */ });
  await t.test('child two', () => { /* ... */ });
});
```

Always `await` subtests, otherwise the parent finishes first and the runner cancels them.

Data driven (parameterized) tests:

```js
const cases = [
  { input: '1', expected: 1 },
  { input: '0x10', expected: 16 },
  { input: '', expected: 0 },
];
for (const { input, expected } of cases) {
  test(`Number(${JSON.stringify(input)}) is ${expected}`, () => {
    assert.equal(Number(input), expected);
  });
}
```

Naming tests: describe the behaviour, not the implementation. "returns 404 for an unknown user" beats "test getUser".

---

## 5. Running tests and the CLI

```bash
node --test                     # find and run test files automatically
node --test test/               # a directory
node --test src/a.test.js       # a specific file
node --test "src/**/*.test.js"  # glob (Node 21+), quote it so the shell does not expand it
```

Default file discovery (when no path is given) matches, recursively:

- Files in any directory named `test`
- Files named `*.test.js`, `*.spec.js`, `*-test.js`, `*_test.js`, `test-*.js`, `test.js` (also `.mjs`, `.cjs`)

Useful flags:

| Flag | Meaning |
|---|---|
| `--watch` | Re-run tests when files change |
| `--test-only` | Run only tests marked `only` |
| `--test-name-pattern="login"` | Run tests whose name matches a regex |
| `--test-skip-pattern` | Skip tests whose name matches |
| `--test-concurrency=4` | Files run in parallel (default: CPU count minus 1) |
| `--test-timeout=5000` | Fail any test taking longer than 5 s |
| `--test-reporter=spec` | Choose output format |
| `--experimental-test-coverage` | Collect coverage |
| `--test-shard=1/3` | Run one third of the test files (for CI parallelism) |
| `--import ./setup.js` | Preload a setup file |
| `--env-file=.env.test` | Load test environment variables |
| `--experimental-test-isolation=none` | Run all files in one process (faster, less isolation) |

A package.json script:

```json
{
  "scripts": {
    "test": "node --test",
    "test:watch": "node --test --watch",
    "test:cov": "node --test --experimental-test-coverage"
  }
}
```

Process model: by default each test **file** runs in its own child process, so files are isolated and parallel, while tests **within** a file run sequentially unless you set `concurrency`. The exit code is 0 if all pass and 1 if any fail, which CI relies on.

Running TypeScript: Node 22.6+ with `--experimental-strip-types` (or `--experimental-transform-types`) can execute `.ts` tests directly; otherwise use `tsx` (`node --import tsx --test`) or compile first.

---

## 6. Testing async code

Return a promise or use `async`. The runner awaits it.

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { readFile } from 'node:fs/promises';

test('reads a file', async () => {
  const text = await readFile(new URL('./fixtures/hello.txt', import.meta.url), 'utf8');
  assert.equal(text.trim(), 'hello');
});

test('rejects for a missing file', async () => {
  await assert.rejects(readFile('/no/such/file'), { code: 'ENOENT' });
});
```

Verified: a test using `assert.rejects(Promise.reject(new Error('x')), /x/)` passes.

Pitfalls:

1. **Forgetting to `await`** an assertion on a promise. The test finishes immediately and passes even though the check never ran.

```js
test('bad', () => {
  assert.rejects(somethingThatShouldFail());     // not awaited, not returned: false positive
});
```

2. **Callback style** code: wrap it or use the `done` parameter. With `done`, the test must not also return a promise.

```js
test('callback style', (t, done) => {
  fs.readFile('a.txt', (err, data) => {
    assert.ifError(err);
    assert.ok(data.length > 0);
    done();
  });
});
```

3. **Events**: use `events.once`:

```js
import { once } from 'node:events';
test('emits ready', async () => {
  const bus = createBus();
  const [payload] = await Promise.all([once(bus, 'ready'), bus.start()]);
  assert.equal(payload, 'ok');
});
```

4. **Open handles**: a test file does not exit if a server, timer, or DB connection is still open. Close them in `after`, or call `.unref()` on timers.

Plan assertions to verify callbacks actually ran (Node 22.2+):

```js
test('handler is called twice', (t) => {
  t.plan(2);
  emitter.on('data', () => t.assert.ok(true));
  emitter.emit('data'); emitter.emit('data');
});
```

---

## 7. Test options: skip, todo, only, timeout, concurrency

Options can be given as a second argument:

```js
test('not ready yet', { skip: true }, () => {});
test('skip with reason', { skip: 'needs network' }, () => {});
test('planned feature', { todo: true }, () => { /* failures here do not fail the run */ });
test('slow thing', { timeout: 10_000 }, async () => { /* ... */ });
test('parallel group', { concurrency: true }, async (t) => { /* subtests run in parallel */ });
test('focus', { only: true }, () => {});       // with --test-only
```

Shorthands: `test.skip(...)`, `test.todo(...)`, `test.only(...)`, `describe.skip`, `it.todo`.

Conditional skip:

```js
test('postgres integration', { skip: !process.env.DATABASE_URL && 'DATABASE_URL not set' }, async () => { ... });
```

`only` needs `node --test --test-only` (or the `--test-only` flag) to take effect. Remember to remove `only` before committing; a lint rule helps.

Aborting a test: the context provides `t.signal`, an `AbortSignal` that fires on timeout or cancel, which you can pass to `fetch` or timers.

```js
test('abortable', async (t) => {
  await fetch(url, { signal: t.signal });
});
```

---

## 8. Mocks, spies and stubs

Vocabulary:

- **Stub**: a fake that returns canned answers.
- **Spy**: wraps a real function and records calls.
- **Mock**: a fake with expectations about how it must be called.
- **Fake**: a lightweight working replacement (in-memory database).

Node provides `mock` from `node:test`.

### Function mocks

```js
import { test, mock } from 'node:test';
import assert from 'node:assert/strict';

test('calls the callback with a double', () => {
  const fn = mock.fn((x) => x * 2);
  assert.equal(fn(2), 4);
  assert.equal(fn.mock.callCount(), 1);
  assert.deepEqual(fn.mock.calls[0].arguments, [2]);
  assert.equal(fn.mock.calls[0].result, 4);
});
```

Verified: `callCount()` returns 1 and `calls[0].arguments[0]` is 2.

Change behaviour:

```js
const fn = mock.fn();
fn.mock.mockImplementation(() => 'always');
fn.mock.mockImplementationOnce(() => 'first call only');
```

### Method mocks (spies and stubs on objects)

`t.mock` is scoped to the test and **auto-restores** after it ends. Prefer it to the global `mock`.

```js
test('uses the clock', (t) => {
  const service = { now() { return Date.now(); } };
  t.mock.method(service, 'now', () => 1700000000000);          // stub
  assert.equal(service.now(), 1700000000000);
  assert.equal(service.now.mock.callCount(), 1);
});
```

Verified: after `t.mock.method(o, 'f', () => 2)`, `o.f()` returns 2.

Spy that keeps the original behaviour: `t.mock.method(obj, 'save')` (no implementation) calls through while recording.

Getters and setters: `t.mock.method(obj, 'prop', () => 'x', { getter: true })`.

Restore manually: `fn.mock.restore()` or `mock.reset()` / `mock.restoreAll()`.

### Dependency injection makes mocking easy

The simplest, most robust way to test code that talks to the outside is to **pass dependencies in**:

```js
// userService.js
export function createUserService({ db, mailer }) {
  return {
    async register(email) {
      const existing = await db.findByEmail(email);
      if (existing) throw new Error('Email taken');
      const user = await db.insert({ email });
      await mailer.send(email, 'Welcome');
      return user;
    },
  };
}
```

```js
test('register sends a welcome mail', async () => {
  const db = { findByEmail: async () => null, insert: async (u) => ({ id: 1, ...u }) };
  const mailer = { send: mock.fn(async () => {}) };
  const svc = createUserService({ db, mailer });

  const user = await svc.register('a@b.c');

  assert.equal(user.id, 1);
  assert.equal(mailer.send.mock.callCount(), 1);
  assert.deepEqual(mailer.send.mock.calls[0].arguments, ['a@b.c', 'Welcome']);
});

test('register rejects duplicates', async () => {
  const db = { findByEmail: async () => ({ id: 9 }), insert: mock.fn() };
  const svc = createUserService({ db, mailer: { send: async () => {} } });
  await assert.rejects(svc.register('a@b.c'), /taken/);
  assert.equal(db.insert.mock.callCount(), 0);          // nothing was written
});
```

Guideline: **do not over-mock**. A test that mocks everything checks that your mocks agree with each other. Mock the boundaries (network, clock, payment provider), and use real code and an in-memory or containerized database for the rest.

### Mocking fetch

```js
test('handles API failure', async (t) => {
  t.mock.method(globalThis, 'fetch', async () => new Response('oops', { status: 500 }));
  await assert.rejects(getWeather('Paris'), /500/);
});
```

For richer HTTP mocking use `undici`'s `MockAgent` or the library `nock` (older `http` based clients) or `msw`.

---

## 9. Mocking timers and dates

Waiting in tests for real time is slow and flaky. `MockTimers` fakes `setTimeout`, `setInterval`, `setImmediate`, and `Date`.

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';

test('debounce fires after delay', (t) => {
  t.mock.timers.enable({ apis: ['setTimeout'] });
  let calls = 0;
  setTimeout(() => calls++, 1000);

  t.mock.timers.tick(999);
  assert.equal(calls, 0);
  t.mock.timers.tick(1);
  assert.equal(calls, 1);
});
```

Verified: the timeout fires after `tick(1000)`. (Node 22 prints an experimental warning for MockTimers.)

Mock the clock:

```js
test('token expiry', (t) => {
  t.mock.timers.enable({ apis: ['Date'], now: new Date('2030-01-01T00:00:00Z') });
  const token = issueToken({ ttlMs: 60_000 });
  t.mock.timers.tick(61_000);
  assert.equal(isExpired(token), true);
});
```

`t.mock.timers.runAll()` runs all pending timers. For async code awaiting timers use `import { setTimeout as sleep } from 'node:timers/promises'` and advance with `await t.mock.timers.tickAsync(...)` where available in your Node version.

Also consider designing code to accept a `now()` function so you can control time without mocking.

---

## 10. Mocking modules

Replacing an imported module is harder, especially in ESM, because imports are immutable bindings.

Node 22.3+ has an experimental module mock:

```js
import { test, mock } from 'node:test';
import assert from 'node:assert/strict';

test('mocks a module', async (t) => {
  const fake = t.mock.module('./mailer.js', {
    namedExports: { send: async () => 'fake-sent' },
  });
  const { notify } = await import('./notify.js');    // import AFTER mocking
  assert.equal(await notify('hi'), 'fake-sent');
  fake.restore();
});
```

Run it with `node --test --experimental-test-module-mocks`. Key rule: the code that imports the module must be imported **after** `mock.module`.

Alternatives, in order of preference:

1. **Dependency injection** (previous section). No magic needed.
2. Make a thin wrapper around the external library and mock the wrapper's methods with `mock.method`.
3. In CommonJS, mock a property of the required object: `mock.method(require('./mailer'), 'send', ...)`, which works if callers access it as `mailer.send(...)`, not through a destructured import.
4. Use loaders or tools such as `esmock`, `proxyquire` (CommonJS), or Vitest's `vi.mock`.

---

## 11. Snapshot testing

A snapshot stores the output of a function the first time and compares future runs against it. Good for large, stable output such as serialized HTML or API responses. Bad for output that changes often, because people just regenerate and stop reading.

Node 22.3+ (experimental):

```js
test('renders invoice', (t) => {
  t.assert.snapshot(renderInvoice({ id: 1, total: 20 }));
});
```

Generate or update snapshots with `node --test --test-update-snapshots`. Snapshot files are saved next to the test (`.snapshot` extension) and committed to git. Review snapshot diffs in code review like any code.

Rules: keep snapshots small and focused, never include timestamps, random ids, or absolute paths (normalize them first), and prefer explicit assertions when the thing you care about is one field.

---

## 12. Testing HTTP servers

Start the real server on a **random port** (`listen(0)`), call it with `fetch`, and shut it down in `after`. No special tools needed.

```js
// app.js
import http from 'node:http';

export function createApp() {
  return http.createServer(async (req, res) => {
    if (req.method === 'GET' && req.url === '/health') {
      res.writeHead(200, { 'Content-Type': 'application/json' });
      return res.end(JSON.stringify({ ok: true }));
    }
    if (req.method === 'POST' && req.url === '/echo') {
      const chunks = [];
      for await (const c of req) chunks.push(c);
      res.writeHead(201, { 'Content-Type': 'application/json' });
      return res.end(Buffer.concat(chunks));
    }
    res.writeHead(404).end();
  });
}
```

```js
// app.test.js
import { describe, it, before, after } from 'node:test';
import assert from 'node:assert/strict';
import { once } from 'node:events';
import { createApp } from './app.js';

describe('HTTP API', () => {
  let server, base;

  before(async () => {
    server = createApp();
    server.listen(0);
    await once(server, 'listening');
    base = `http://127.0.0.1:${server.address().port}`;
  });

  after(() => {
    server.closeAllConnections();     // fetch keeps connections alive; close so the test exits
    server.close();
  });

  it('GET /health returns ok', async () => {
    const res = await fetch(`${base}/health`);
    assert.equal(res.status, 200);
    assert.deepEqual(await res.json(), { ok: true });
  });

  it('POST /echo returns what was sent', async () => {
    const res = await fetch(`${base}/echo`, { method: 'POST', body: JSON.stringify({ a: 1 }) });
    assert.equal(res.status, 201);
    assert.deepEqual(await res.json(), { a: 1 });
  });

  it('unknown path is 404', async () => {
    const res = await fetch(`${base}/nope`);
    assert.equal(res.status, 404);
  });
});
```

This pattern was verified with a local server (status 200 with a header, 201 with an echoed JSON body, and 404 for an unknown route).

Tips:

- **Export the app without listening** so tests control startup. Never call `listen(3000)` at import time in testable modules.
- Frameworks: Express and Fastify apps can be tested the same way; Fastify has `app.inject()` for in-process requests without a socket, and `supertest` provides a fluent API for Express.
- Test the unhappy paths: invalid JSON (400), missing auth (401), forbidden (403), oversized body (413), unknown route (404), and server errors (500 without leaking details).
- Test headers (`Content-Type`, `Location`, `Set-Cookie` flags).
- Use `res.headers.get('x-id')` for headers with fetch.

---

## 13. Testing databases and external services

Options, from fastest to most realistic:

1. **Fake or in-memory implementation** of your repository interface. Very fast, but may differ from the real database in constraints and query behaviour.
2. **SQLite in-memory** (Node 22.5+ has `node:sqlite`): `new DatabaseSync(':memory:')`.
3. **Real database in a container** (Testcontainers, Docker Compose) used by integration tests. Slowest and most trustworthy.

Isolating test data:

- Wrap each test in a **transaction that you roll back**, or truncate tables in `beforeEach`.
- Use unique ids (random uuid) so parallel tests do not collide, and avoid shared global fixtures that tests mutate.
- Apply **migrations** before the suite (`before`) and keep a seed script small.

```js
import { describe, it, before, after, beforeEach } from 'node:test';
import { DatabaseSync } from 'node:sqlite';

describe('UserRepo', () => {
  let db;
  before(() => {
    db = new DatabaseSync(':memory:');
    db.exec('CREATE TABLE users (id INTEGER PRIMARY KEY, email TEXT UNIQUE)');
  });
  beforeEach(() => db.exec('DELETE FROM users'));
  after(() => db.close());

  it('rejects duplicate email', () => {
    const insert = db.prepare('INSERT INTO users (email) VALUES (?)');
    insert.run('a@b.c');
    assert.throws(() => insert.run('a@b.c'), /UNIQUE/);
  });
});
```

(`node:sqlite` is experimental in Node 22 and prints a warning.)

External services (payments, email): wrap them behind your own interface, use fakes in most tests, and keep a small number of **contract tests** against the real sandbox in a separate suite.

Test the process boundary too: a test that starts the entire app with `child_process.spawn` and checks that it prints `listening` and exits cleanly on `SIGTERM` covers graceful shutdown.

---

## 14. Code coverage

Coverage tells you which lines, branches, and functions your tests executed.

```bash
node --test --experimental-test-coverage
```

Verified output on a small sample:

```text
# start of coverage report
# -----------------------------------------------------------
# file       | line % | branch % | funcs % | uncovered lines
# -----------------------------------------------------------
# t.test.mjs | 100.00 |   100.00 |   90.91 |
# -----------------------------------------------------------
# all files  | 100.00 |   100.00 |   90.91 |
# -----------------------------------------------------------
# end of coverage report
```

Thresholds (Node 22.8+) fail the run when coverage is too low:

```bash
node --test --experimental-test-coverage \
  --test-coverage-lines=80 --test-coverage-branches=70 --test-coverage-functions=80
```

Include or exclude files:

```bash
node --test --experimental-test-coverage \
  --test-coverage-include="src/**" --test-coverage-exclude="**/*.test.js"
```

Output for CI tools (lcov) with the lcov reporter:

```bash
node --test --experimental-test-coverage --test-reporter=lcov --test-reporter-destination=lcov.info
```

Ignore code with comments: `/* node:coverage disable */ ... /* node:coverage enable */` and `/* node:coverage ignore next */`.

Alternative: `c8` (V8 coverage, works with any runner): `npx c8 node --test`.

How to think about coverage:

- It shows what is **not** tested, not what is well tested. 100 percent can still miss bugs (no assertions, wrong assertions).
- Branch coverage matters more than line coverage: each `if`, `?:`, `&&` needs both outcomes.
- A target of 70 to 90 percent is realistic. Do not chase 100 percent with meaningless tests.
- **Mutation testing** (Stryker) measures test quality by injecting bugs and checking that tests fail.

---

## 15. Reporters and CI

Built-in reporters:

| Reporter | Description |
|---|---|
| `spec` | Human readable tree (default in a terminal) |
| `tap` | TAP protocol (default when not a terminal in older versions) |
| `dot` | One character per test |
| `junit` | XML for CI dashboards |
| `lcov` | Coverage format |
| `json`-like events via `--test-reporter=./my-reporter.mjs` | Custom |

Multiple at once:

```bash
node --test \
  --test-reporter=spec --test-reporter-destination=stdout \
  --test-reporter=junit --test-reporter-destination=junit.xml
```

A GitHub Actions job:

```yaml
name: test
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix: { node: [20, 22] }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '${{ matrix.node }}', cache: npm }
      - run: npm ci
      - run: npm test
```

CI advice: run tests on every push, test on the Node versions you support, fail the build on test failure or coverage drop, keep tests deterministic (no real network, fixed time, random seed logged), and shard slow suites (`--test-shard`).

A custom reporter is an async generator over test events (`test:pass`, `test:fail`, `test:diagnostic`), useful for Slack summaries.

---

## 16. Test runners comparison

| | node:test | Jest | Vitest | Mocha + Chai | AVA | Playwright / Cypress |
|---|---|---|---|---|---|---|
| Install | Built in | Dev dependency | Dev dependency | Two or more packages | Dev dependency | Dev dependency |
| Speed | Fast startup | Slower startup, transforms | Very fast (Vite) | Fast | Fast, parallel | Slower (real browser) |
| Assertions | `node:assert` | `expect` built in | `expect` built in (Jest compatible) | Chai (separate) | `t.is`, `t.deepEqual` | `expect` |
| Mocks | `mock` built in | `jest.fn`, `jest.mock` (powerful) | `vi.fn`, `vi.mock` | Sinon (separate) | Separate | Network mocking built in |
| Snapshots | Experimental | Yes, mature | Yes | Plugin | Yes | Visual snapshots |
| Watch mode | `--watch` | Yes, rich | Yes, very good | `--watch` | Yes | UI mode |
| Coverage | Built in, experimental | Built in (istanbul or v8) | Built in (v8 or istanbul) | c8 or nyc | c8 | Limited |
| TypeScript | Strip types or tsx | ts-jest, babel, swc | Native via esbuild | ts-node or tsx | Loader | Native |
| ESM support | Native | Needs flags, historically awkward | Native | Yes | Native | n/a |
| Parallelism | Per file processes | Workers | Workers/threads | Serial by default | Per file | Per file |
| Best for | Libraries, services, zero dependency | Large existing React and Node projects | Modern TS and Vite projects | Legacy codebases | Concurrency lovers | End to end browser tests |

How to choose:

- **New Node service or library**: start with `node:test`. Zero dependencies, supply chain friendly, and enough for most needs.
- **Frontend or full stack TypeScript monorepo**: Vitest, for speed and sharing config with Vite.
- **Existing Jest codebase**: stay, unless the cost of ESM and transform problems is high.
- **Complex module mocking and snapshot ecosystems**: Jest or Vitest.
- **End to end**: Playwright for browsers. For APIs, plain `fetch` in `node:test`, or `supertest`.

Syntax mapping, for people moving over:

| Jest or Vitest | node:test |
|---|---|
| `describe`, `it`, `test` | the same names from `node:test` |
| `beforeAll`, `afterAll` | `before`, `after` |
| `expect(x).toBe(y)` | `assert.equal(x, y)` |
| `expect(x).toEqual(y)` | `assert.deepEqual(x, y)` |
| `expect(fn).toThrow()` | `assert.throws(fn)` |
| `await expect(p).rejects.toThrow()` | `await assert.rejects(p)` |
| `jest.fn()` | `mock.fn()` |
| `jest.spyOn(o, 'm')` | `t.mock.method(o, 'm')` |
| `jest.useFakeTimers()` | `t.mock.timers.enable()` |

---

## 17. Test-driven development

**TDD** is a workflow: write the test first, then the code. The cycle is **Red, Green, Refactor**:

1. **Red**: write a small failing test for the next behaviour. Run it and *see it fail for the right reason*.
2. **Green**: write the simplest code that makes it pass. Do not generalize yet.
3. **Refactor**: clean up code and tests while everything stays green.

Worked example: build a `slugify` function.

Step 1, red:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { slugify } from './slugify.js';

test('lowercases text', () => {
  assert.equal(slugify('Hello'), 'hello');
});
```

Fails: `slugify` is not defined. Step 2, green:

```js
export const slugify = (s) => s.toLowerCase();
```

Next red test:

```js
test('replaces spaces with dashes', () => {
  assert.equal(slugify('Hello World'), 'hello-world');
});
```

Green:

```js
export const slugify = (s) => s.toLowerCase().replace(/ /g, '-');
```

Next red, with edge cases:

```js
test('removes punctuation and trims', () => {
  assert.equal(slugify('  Hello, World!  '), 'hello-world');
});
test('collapses repeated separators', () => {
  assert.equal(slugify('a  --  b'), 'a-b');
});
test('handles accents', () => {
  assert.equal(slugify('Crème Brûlée'), 'creme-brulee');
});
```

Refactor into the final version:

```js
export function slugify(input) {
  return input
    .normalize('NFD').replace(/[̀-ͯ]/g, '')   // strip accents
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')                          // non-alphanumerics become one dash
    .replace(/^-+|-+$/g, '');                             // trim dashes
}
```

Benefits: a design driven by usage, small steps, a regression suite that exists from the start, and a bias to simple, testable code (pure functions, injected dependencies).

Practices that make TDD work:

- Keep each cycle to minutes. Commit on green.
- Test **behaviour through the public interface**, not private methods, so refactors do not break tests.
- Use `node --test --watch` for instant feedback.
- When you find a bug, first write a failing test that reproduces it, then fix it.
- Not everything benefits from strict TDD (exploratory spikes, UI layout). Use judgment, but test critical logic first.

Related styles: **BDD** (describe behaviour in business language using `describe` and `it`), and the **test pyramid** (next section).

---

## 18. Test design: unit, integration, end-to-end

The **test pyramid**: many fast unit tests, fewer integration tests, very few end-to-end tests.

| Level | Scope | Speed | Example |
|---|---|---|---|
| Unit | One function or class, dependencies faked | Milliseconds | `slugify`, pricing rules |
| Integration | Several modules or a real database / HTTP server | 10s of ms to seconds | Route plus repository plus DB |
| End to end | Entire system as a user would use it | Seconds to minutes | Browser flow with Playwright |

Principles of good tests (FIRST): **F**ast, **I**ndependent (no ordering dependence), **R**epeatable (same result anywhere), **S**elf-validating (pass or fail without human reading), **T**imely (written with the code).

Practical guidance:

- One reason to fail per test. A failing test name should tell you what broke.
- No logic (loops and conditionals) inside tests beyond data tables.
- Avoid shared mutable state between tests. Use `beforeEach`.
- Don't test the framework or library you depend on, test your usage of it.
- Test **error paths** and boundaries: empty, zero, one, many, max, negative, unicode, null.
- Make flaky tests loud: fix or quarantine them immediately. Flakiness usually comes from real time, real network, shared state, or race conditions.
- **Property based testing** (`fast-check`) generates many random inputs and checks invariants such as `decode(encode(x)) === x`.
- Test pure logic in isolation by keeping I/O at the edges ("functional core, imperative shell").

---

## 19. Common mistakes

1. **Un-awaited async assertions.** The test passes without checking. Always `await assert.rejects`.
2. **Tests that depend on order or shared state.** They pass alone and fail together.
3. **Leaving servers, timers, or DB pools open.** The process hangs. Close in `after`, and use `listen(0)`.
4. **Real time and real network in unit tests.** Slow and flaky. Mock timers and `fetch`.
5. **Using legacy `assert` (loose equality).** Use `node:assert/strict`.
6. **`assert.throws(asyncFn)`.** Use `assert.rejects`.
7. **Over-mocking**, so tests only verify the mocks.
8. **Testing implementation details** (private functions, call order) rather than behaviour.
9. **Committing `only`** so the rest of the suite silently stops running.
10. **Chasing coverage numbers** instead of meaningful assertions.
11. **Snapshots updated blindly.**
12. **Ignoring the exit code in CI** (e.g. piping test output through another command that returns 0).

---

## Quick Cheat Sheet

```js
import { test, describe, it, before, after, beforeEach, afterEach, mock } from 'node:test';
import assert from 'node:assert/strict';

test('name', async (t) => {
  assert.equal(a, b);                          // ===
  assert.deepEqual(x, y);                      // structural
  assert.throws(() => f(), /msg|Class|{ code }/);
  await assert.rejects(promise, { code: 'E' });
  const fn = mock.fn(impl);  fn.mock.callCount();  fn.mock.calls[0].arguments;
  t.mock.method(obj, 'm', () => stub);         // auto restored after the test
  t.mock.timers.enable({ apis: ['setTimeout', 'Date'] });  t.mock.timers.tick(1000);
  t.after(() => cleanup());
  await t.test('subtest', () => {});
});
```

```bash
node --test                                   # run all
node --test --watch                           # watch mode
node --test --test-name-pattern="login"       # filter
node --test --test-only                       # run only() tests
node --test --experimental-test-coverage --test-coverage-lines=80
node --test --test-reporter=junit --test-reporter-destination=junit.xml
node --test --test-update-snapshots           # refresh snapshots
```

| Option | Use |
|---|---|
| `{ skip: 'reason' }` | Skip |
| `{ todo: true }` | Known missing, does not fail the run |
| `{ timeout: ms }` | Per test limit |
| `{ concurrency: true }` | Run subtests in parallel |

TDD loop: write a failing test, make it pass with minimal code, refactor, repeat.

---

## Practice Questions

**1. Why import `node:assert/strict` instead of `node:assert`?**

<details>
<summary>Answer</summary>

The legacy assert functions use loose equality (`==`) for `equal` and `deepEqual`, so `'1'` equals `1` and bugs slip through. The strict version makes `equal` use `===` and `deepEqual` use strict deep comparison, and gives better diffs.
</details>

**2. How do you assert that an async function fails with a specific error?**

<details>
<summary>Answer</summary>

`await assert.rejects(fn(), { name: 'NotFoundError', code: 'NOT_FOUND' })` (or a class, regex, or validation function). `assert.throws` only works with synchronous throws, and omitting `await` produces a test that passes without checking anything.
</details>

**3. What is the difference between `before` and `beforeEach`?**

<details>
<summary>Answer</summary>

`before` runs once before all tests in a suite, suited to expensive setup such as starting a server or creating a schema. `beforeEach` runs before every test to give each one fresh state. Likewise `after` and `afterEach` for cleanup.
</details>

**4. How does `t.mock.method` differ from the global `mock.method`?**

<details>
<summary>Answer</summary>

`t.mock` is scoped to a single test and is restored automatically when that test ends, preventing mock leakage between tests. The global `mock` persists until you call `mock.reset()` or `restoreAll()` yourself.
</details>

**5. How can you test a function that uses `setTimeout(…, 5000)` without waiting 5 seconds?**

<details>
<summary>Answer</summary>

Enable mock timers with `t.mock.timers.enable({ apis: ['setTimeout'] })` and advance virtual time with `t.mock.timers.tick(5000)`. Mock `Date` too if the logic depends on the clock.
</details>

**6. Why start test servers with `listen(0)` and what must you do in `after`?**

<details>
<summary>Answer</summary>

Port 0 asks the OS for a free port, avoiding `EADDRINUSE` when files run in parallel. Read the port from `server.address().port`. In `after`, close the server (and `closeAllConnections()` if keep-alive sockets from `fetch` linger) so the test process can exit.
</details>

**7. What does coverage measure and what does it not?**

<details>
<summary>Answer</summary>

It measures which lines, branches, and functions executed during tests (`--experimental-test-coverage`). It does not show whether assertions are meaningful; code can be fully executed with no checks. Treat it as a way to find untested code, not a quality guarantee.
</details>

**8. Describe the TDD cycle and why you must watch the test fail first.**

<details>
<summary>Answer</summary>

Red (write a failing test), Green (minimal code to pass), Refactor (clean up with tests green). Seeing it fail first proves the test can detect the missing behaviour; a test that never failed might be asserting nothing.
</details>

**9. When is dependency injection better than module mocking?**

<details>
<summary>Answer</summary>

Almost always. Passing collaborators (database, mailer, clock) as arguments lets tests supply simple fakes without relying on module-loader tricks, which are fragile in ESM. It also leads to looser coupling in the production design.
</details>

**10. Give two reasons to choose `node:test` and two reasons to choose Vitest or Jest.**

<details>
<summary>Answer</summary>

`node:test`: zero dependencies (smaller supply chain) and native ESM with fast startup, plus built-in mocks and coverage. Vitest or Jest: richer mocking (module mocks), mature snapshot and watch tooling, and strong TypeScript or frontend ecosystem integration (React testing, Vite configs, jsdom).
</details>
