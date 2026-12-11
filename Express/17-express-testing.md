# Express Testing

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why and What to Test](#1-why-and-what-to-test)
2. [Choosing a Test Runner: Jest vs Vitest](#2-choosing-a-test-runner-jest-vs-vitest)
3. [The App/Server Split](#3-the-appserver-split)
4. [Your First Test with Supertest](#4-your-first-test-with-supertest)
5. [Testing Requests in Depth](#5-testing-requests-in-depth)
6. [Unit Testing Handlers and Middleware](#6-unit-testing-handlers-and-middleware)
7. [Mocking the Database and Other Dependencies](#7-mocking-the-database-and-other-dependencies)
8. [Real Test Databases](#8-real-test-databases)
9. [Fixtures and Factories](#9-fixtures-and-factories)
10. [Authentication in Tests](#10-authentication-in-tests)
11. [Testing Errors, Validation and Edge Cases](#11-testing-errors-validation-and-edge-cases)
12. [Testing Time, Randomness and External APIs](#12-testing-time-randomness-and-external-apis)
13. [Coverage](#13-coverage)
14. [Continuous Integration](#14-continuous-integration)
15. [Test Organisation and Best Practices](#15-test-organisation-and-best-practices)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. Why and What to Test

Tests let you change code with confidence. For an Express API there are three useful layers:

| Layer | What it checks | Speed | Tools |
|---|---|---|---|
| **Unit** | A single function (a validator, a service, a middleware) in isolation | Milliseconds | Jest/Vitest, mocks |
| **Integration** | Routes + middleware + a real (test) database, called over HTTP in-process | Tens of ms | Supertest + test DB |
| **End-to-end** | Deployed system with browser/client | Seconds | Playwright, k6, Postman/newman |

A healthy suite (the "testing pyramid"/"trophy") has many fast unit tests, a solid set of integration tests for every endpoint's happy path and main failure paths, and a small number of end-to-end smoke tests.

What to assert for an endpoint:

- Status code
- Response body shape and values
- Important headers (`Content-Type`, `Location`, `Set-Cookie`, cache headers)
- Side effects (database rows created, emails queued)
- Error behaviour (400/401/403/404/409/422/500)

What not to test: Express itself, third-party libraries, trivial getters.

---

## 2. Choosing a Test Runner: Jest vs Vitest

Both offer `describe`/`it`/`expect`, mocks, fake timers, snapshots and coverage.

| | Jest | Vitest |
|---|---|---|
| Config | `jest.config.js` | `vitest.config.js` (Vite) |
| ESM support | Needs `--experimental-vm-modules` flag; Babel/ts-jest for TS | Native ESM and TypeScript out of the box |
| Speed | Good | Faster startup, watch mode with HMR-like reruns |
| Mock API | `jest.fn()`, `jest.mock()` (hoisted) | `vi.fn()`, `vi.mock()` (hoisted) |
| Globals | On by default | Opt in (`globals: true`) or import explicitly |
| Coverage | Istanbul (babel) | v8 (default) or istanbul |

Choose Vitest for new ESM/TypeScript projects. Choose Jest where the codebase is CommonJS or already uses it. This note shows Vitest first and notes Jest differences. The `expect` assertions are almost identical.

### 2.1 Vitest setup

```bash
npm install -D vitest supertest @vitest/coverage-v8
```

```json
// package.json
{
  "type": "module",
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:cov": "vitest run --coverage"
  }
}
```

```js
// vitest.config.js
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'node',
    globals: false,
    setupFiles: ['./test/setup.js'],
    include: ['test/**/*.test.js', 'src/**/*.test.js'],
    clearMocks: true,        // reset mock.calls between tests
    restoreMocks: true,      // restore spies
    testTimeout: 10_000,
    coverage: {
      provider: 'v8',
      reporter: ['text', 'lcov'],
      include: ['src/**/*.js'],
      exclude: ['src/server.js', '**/*.test.js'],
      thresholds: { lines: 80, functions: 80, branches: 75, statements: 80 },
    },
  },
});
```

### 2.2 Jest setup (ESM)

```bash
npm install -D jest supertest
```

```json
{
  "type": "module",
  "scripts": {
    "test": "NODE_OPTIONS=--experimental-vm-modules jest"
  },
  "jest": {
    "testEnvironment": "node",
    "transform": {},
    "clearMocks": true,
    "collectCoverageFrom": ["src/**/*.js", "!src/server.js"]
  }
}
```

In ESM Jest, `jest` is not a global: `import { jest } from '@jest/globals';`, and module mocking uses `jest.unstable_mockModule` (see section 7). In CommonJS Jest, `jest.mock('./db')` works as usual.

### 2.3 Node's built-in runner

Node 22 ships `node:test` and `node:assert`. For small services it needs no dependencies:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';

test('adds', () => assert.equal(1 + 1, 2));
// run: node --test
```

The rest of the note uses Vitest-style syntax.

---

## 3. The App/Server Split

Supertest can call an Express app **without** opening a network port, but only if you can import the app without it starting to listen. So split the files:

```js
// src/app.js  -- builds and exports the app, never listens
import express from 'express';
import helmet from 'helmet';
import { usersRouter } from './routes/users.js';
import { errorHandler, notFound } from './middleware/errors.js';

export function createApp({ db, logger } = {}) {
  const app = express();

  app.use(helmet());
  app.use(express.json({ limit: '100kb' }));

  app.locals.db = db;
  app.get('/health', (req, res) => res.json({ status: 'ok' }));
  app.use('/api/users', usersRouter);

  app.use(notFound);
  app.use(errorHandler);
  return app;
}
```

```js
// src/server.js  -- the only file that listens
import { createApp } from './app.js';
import { connectDb } from './db.js';

const db = await connectDb(process.env.DATABASE_URL);
const app = createApp({ db });

const server = app.listen(process.env.PORT ?? 3000, () => {
  console.log(`Listening on ${server.address().port}`);
});

process.on('SIGTERM', () => server.close(() => db.end()));
```

Benefits:

- Tests import `createApp` (or `app`) and never bind a port, so there are no `EADDRINUSE` conflicts and parallel test files work.
- A **factory** function (`createApp`) lets each test inject fakes (dependency injection): a fake database, a fake mailer, a fixed clock.
- Global side effects (connecting to DB, starting cron jobs) live in `server.js`, not in the importable app.

If you must keep a singleton `app`, export it: `export default app;` and make sure nothing in that module calls `listen`.

Express 4 vs 5: nothing changes for testing, except that in Express 5 rejected promises in async handlers reach your error handler automatically, so tests for "async throws becomes 500" pass without wrapper helpers.

---

## 4. Your First Test with Supertest

Supertest wraps your app in an ephemeral server and gives a fluent HTTP client.

```js
// test/health.test.js
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import { createApp } from '../src/app.js';

describe('GET /health', () => {
  const app = createApp();

  it('returns 200 and status ok', async () => {
    const res = await request(app).get('/health');

    expect(res.status).toBe(200);
    expect(res.headers['content-type']).toMatch(/application\/json/);
    expect(res.body).toEqual({ status: 'ok' });
  });

  it('returns 404 JSON for unknown routes', async () => {
    const res = await request(app).get('/nope');
    expect(res.status).toBe(404);
  });
});
```

Output:

```
 ✓ test/health.test.js (2)
   ✓ GET /health (2)
     ✓ returns 200 and status ok
     ✓ returns 404 JSON for unknown routes

 Test Files  1 passed (1)
      Tests  2 passed (2)
```

Chained style with built-in expectations also works:

```js
await request(app)
  .get('/health')
  .expect('Content-Type', /json/)
  .expect(200, { status: 'ok' });
```

Always `await` (or `return`) the request, otherwise the test ends before the assertions run and failures are swallowed.

---

## 5. Testing Requests in Depth

### 5.1 POST with JSON body

```js
it('creates a user', async () => {
  const res = await request(app)
    .post('/api/users')
    .send({ email: 'asha@example.com', name: 'Asha' }) // sets Content-Type: application/json
    .expect(201);

  expect(res.body).toMatchObject({ email: 'asha@example.com', name: 'Asha' });
  expect(res.body.id).toEqual(expect.any(Number));
  expect(res.headers.location).toBe(`/api/users/${res.body.id}`);
  expect(res.body).not.toHaveProperty('passwordHash');
});
```

### 5.2 Query strings, params, headers

```js
await request(app)
  .get('/api/users')
  .query({ page: 2, limit: 10, sort: '-createdAt' })
  .set('Accept', 'application/json')
  .set('X-Request-Id', 'test-123')
  .expect(200);

await request(app).get('/api/users/42').expect(200);
```

### 5.3 Form data and file uploads

```js
await request(app)
  .post('/login')
  .type('form')                         // application/x-www-form-urlencoded
  .send({ email: 'a@b.com', password: 'x' });

await request(app)
  .post('/api/avatar')
  .attach('avatar', 'test/fixtures/me.png')                     // from disk
  .field('caption', 'Hello')
  .expect(200);

await request(app)
  .post('/api/avatar')
  .attach('avatar', Buffer.from('fake'), { filename: 'x.png', contentType: 'image/png' });
```

### 5.4 Cookies and agents

`request.agent(app)` persists cookies across calls, which suits session-based login:

```js
const agent = request.agent(app);

await agent.post('/login').send({ email: 'a@b.com', password: 'secret' }).expect(204);
const me = await agent.get('/me').expect(200);
expect(me.body.email).toBe('a@b.com');

// Inspect a Set-Cookie header
const res = await request(app).post('/login').send(creds);
const cookies = res.headers['set-cookie'];
expect(cookies[0]).toMatch(/HttpOnly/);
expect(cookies[0]).toMatch(/SameSite=Lax/);
```

### 5.5 Redirects, text and binary

```js
const res = await request(app).get('/old').redirects(0).expect(301);
expect(res.headers.location).toBe('/new');

const csv = await request(app).get('/export.csv').expect(200).expect('Content-Type', /text\/csv/);
expect(csv.text.split('\n')[0]).toBe('id,name,email');

const bin = await request(app).get('/file').buffer().parse((res, cb) => {
  const chunks = [];
  res.on('data', (c) => chunks.push(c));
  res.on('end', () => cb(null, Buffer.concat(chunks)));
});
expect(bin.body.length).toBeGreaterThan(0);
```

### 5.6 Snapshot testing (use sparingly)

```js
expect(res.body).toMatchSnapshot();
// Inline, reviewable in the test file:
expect(res.body).toMatchInlineSnapshot(`
  {
    "id": 1,
    "name": "Asha",
  }
`);
```

Snapshots of volatile data (ids, timestamps) are brittle. Use property matchers:

```js
expect(res.body).toMatchSnapshot({ id: expect.any(Number), createdAt: expect.any(String) });
```

### 5.7 Testing the response headers and security

```js
it('sets security headers', async () => {
  const res = await request(app).get('/health');
  expect(res.headers['x-content-type-options']).toBe('nosniff');
  expect(res.headers['x-powered-by']).toBeUndefined();
});
```

---

## 6. Unit Testing Handlers and Middleware

For pure logic, skip HTTP. Call the function with fake `req`/`res`/`next`.

### 6.1 Middleware

```js
// src/middleware/requireAdmin.js
export function requireAdmin(req, res, next) {
  if (req.user?.role !== 'admin') {
    return res.status(403).json({ error: 'Forbidden' });
  }
  next();
}
```

```js
// src/middleware/requireAdmin.test.js
import { describe, it, expect, vi } from 'vitest';
import { requireAdmin } from './requireAdmin.js';

function mockRes() {
  const res = {};
  res.status = vi.fn().mockReturnValue(res);
  res.json = vi.fn().mockReturnValue(res);
  return res;
}

describe('requireAdmin', () => {
  it('calls next for admins', () => {
    const next = vi.fn();
    requireAdmin({ user: { role: 'admin' } }, mockRes(), next);
    expect(next).toHaveBeenCalledOnce();
    expect(next).toHaveBeenCalledWith(); // no error argument
  });

  it('responds 403 for others', () => {
    const res = mockRes();
    const next = vi.fn();
    requireAdmin({ user: { role: 'user' } }, res, next);
    expect(res.status).toHaveBeenCalledWith(403);
    expect(res.json).toHaveBeenCalledWith({ error: 'Forbidden' });
    expect(next).not.toHaveBeenCalled();
  });
});
```

### 6.2 Service layer

The cleanest design keeps business logic in services that take their dependencies as arguments, so unit tests need no mocking framework tricks:

```js
// src/services/userService.js
export function makeUserService({ repo, hasher, mailer }) {
  return {
    async register({ email, password }) {
      if (await repo.findByEmail(email)) {
        const err = new Error('Email already registered');
        err.status = 409;
        throw err;
      }
      const user = await repo.create({ email, passwordHash: await hasher.hash(password) });
      await mailer.sendWelcome(user.email);
      return { id: user.id, email: user.email };
    },
  };
}
```

```js
// src/services/userService.test.js
import { describe, it, expect, vi } from 'vitest';
import { makeUserService } from './userService.js';

describe('userService.register', () => {
  const setup = (overrides = {}) => {
    const deps = {
      repo: { findByEmail: vi.fn().mockResolvedValue(null), create: vi.fn(async (u) => ({ id: 1, ...u })) },
      hasher: { hash: vi.fn(async (p) => `hashed:${p}`) },
      mailer: { sendWelcome: vi.fn().mockResolvedValue(undefined) },
      ...overrides,
    };
    return { deps, service: makeUserService(deps) };
  };

  it('hashes the password, stores the user and sends a welcome mail', async () => {
    const { deps, service } = setup();
    const result = await service.register({ email: 'a@b.com', password: 'pw' });

    expect(result).toEqual({ id: 1, email: 'a@b.com' });
    expect(deps.repo.create).toHaveBeenCalledWith({ email: 'a@b.com', passwordHash: 'hashed:pw' });
    expect(deps.mailer.sendWelcome).toHaveBeenCalledWith('a@b.com');
  });

  it('rejects duplicates with status 409', async () => {
    const { deps, service } = setup();
    deps.repo.findByEmail.mockResolvedValue({ id: 9 });

    await expect(service.register({ email: 'a@b.com', password: 'pw' })).rejects.toMatchObject({ status: 409 });
    expect(deps.repo.create).not.toHaveBeenCalled();
  });
});
```

Testing a controller with node-mocks-http (optional helper):

```js
import httpMocks from 'node-mocks-http';

const req = httpMocks.createRequest({ method: 'GET', url: '/users/1', params: { id: '1' } });
const res = httpMocks.createResponse();
await getUser(req, res, vi.fn());
expect(res.statusCode).toBe(200);
expect(res._getJSONData()).toEqual({ id: 1 });
```

---

## 7. Mocking the Database and Other Dependencies

### 7.1 Mocks, stubs, spies, fakes

- **Stub**: returns canned values (`vi.fn().mockResolvedValue(...)`).
- **Mock**: a stub you also assert was called a certain way.
- **Spy**: wraps a real function and records calls (`vi.spyOn(obj, 'method')`).
- **Fake**: a lightweight working implementation (an in-memory repository, SQLite in memory).

### 7.2 Dependency injection (preferred)

Pass a fake into the factory:

```js
// test/users.routes.test.js
import { describe, it, expect, beforeEach } from 'vitest';
import request from 'supertest';
import { createApp } from '../src/app.js';

function makeFakeDb() {
  const rows = new Map();
  let id = 0;
  return {
    users: {
      async create(data) { const row = { id: ++id, ...data }; rows.set(row.id, row); return row; },
      async findById(i) { return rows.get(Number(i)) ?? null; },
      async list() { return [...rows.values()]; },
    },
    _rows: rows,
  };
}

describe('users API with a fake db', () => {
  let app, db;
  beforeEach(() => {
    db = makeFakeDb();            // fresh state for every test
    app = createApp({ db });
  });

  it('GET /api/users/:id returns 404 when missing', async () => {
    await request(app).get('/api/users/99').expect(404);
  });

  it('creates and then fetches a user', async () => {
    const created = await request(app).post('/api/users').send({ name: 'Asha', email: 'a@b.com' }).expect(201);
    const fetched = await request(app).get(`/api/users/${created.body.id}`).expect(200);
    expect(fetched.body.name).toBe('Asha');
  });
});
```

### 7.3 Module mocking with `vi.mock` (Vitest)

When code imports a module directly (`import { db } from '../db.js'`) you can replace the module for the test. `vi.mock` is hoisted above imports.

```js
import { describe, it, expect, vi, beforeEach } from 'vitest';
import request from 'supertest';

vi.mock('../src/db.js', () => ({
  db: {
    user: {
      findUnique: vi.fn(),
      create: vi.fn(),
    },
  },
}));

import { db } from '../src/db.js';   // now the mocked version
import { createApp } from '../src/app.js';

describe('GET /api/users/:id', () => {
  const app = createApp();

  it('returns the user', async () => {
    db.user.findUnique.mockResolvedValue({ id: 1, name: 'Asha' });

    const res = await request(app).get('/api/users/1').expect(200);

    expect(res.body).toEqual({ id: 1, name: 'Asha' });
    expect(db.user.findUnique).toHaveBeenCalledWith({ where: { id: 1 } });
  });

  it('maps DB failures to 500', async () => {
    db.user.findUnique.mockRejectedValue(new Error('connection lost'));
    const res = await request(app).get('/api/users/1').expect(500);
    expect(res.body).toEqual({ error: 'Internal Server Error' });
  });
});
```

Partial mock keeping the real implementation of other exports:

```js
vi.mock('../src/utils.js', async (importOriginal) => ({
  ...(await importOriginal()),
  generateId: () => 'fixed-id',
}));
```

Jest (CommonJS) equivalent: `jest.mock('../src/db')` with a factory or `__mocks__` folder. Jest (ESM): `jest.unstable_mockModule('../src/db.js', () => ({ db: {...} }))` followed by dynamic `await import(...)` of the code under test.

### 7.4 Spies

```js
import * as mailer from '../src/mailer.js';

const spy = vi.spyOn(mailer, 'sendWelcome').mockResolvedValue({ queued: true });
await request(app).post('/api/users').send(validUser).expect(201);
expect(spy).toHaveBeenCalledOnce();
spy.mockRestore();
```

ESM namespaces are frozen so spying on named exports of ES modules can fail in some setups; prefer injection or `vi.mock`.

### 7.5 Mocking Prisma or other ORMs

```bash
npm i -D vitest-mock-extended
```

```js
import { mockDeep, mockReset } from 'vitest-mock-extended';

vi.mock('../src/prisma.js', () => ({ prisma: mockDeep() }));
import { prisma } from '../src/prisma.js';

beforeEach(() => mockReset(prisma));

it('lists users', async () => {
  prisma.user.findMany.mockResolvedValue([{ id: 1, name: 'Asha' }]);
  const res = await request(app).get('/api/users').expect(200);
  expect(res.body).toHaveLength(1);
});
```

### 7.6 The danger of over-mocking

A mocked database cannot tell you that your SQL is wrong, that a unique constraint exists, or that a migration is missing. Use mocks for **unit** tests and error-path simulation (DB down), and a real test database for **integration** tests of data behaviour (next section).

---

## 8. Real Test Databases

Integration tests with a real database catch the bugs mocks cannot: wrong queries, constraints, transactions, migrations.

### 8.1 Options

| Option | Pros | Cons |
|---|---|---|
| Docker Postgres/MySQL via **Testcontainers** | Same engine as production, isolated, automatic cleanup | Needs Docker; slower start |
| Service container in CI + local docker-compose | Simple, fast after startup | Shared state; reset needed |
| SQLite in-memory | Very fast | Different SQL dialect/behaviour than production |
| `mongodb-memory-server` (MongoDB) | No Docker | Downloads binary; subtle version differences |
| `pg-mem` (Postgres emulator) | Fast, in-process | Incomplete Postgres feature support |

Prefer the same engine as production.

### 8.2 Testcontainers with Vitest global setup

```bash
npm i -D @testcontainers/postgresql pg
```

```js
// test/global-setup.js
import { PostgreSqlContainer } from '@testcontainers/postgresql';
import { execSync } from 'node:child_process';

let container;

export async function setup() {
  container = await new PostgreSqlContainer('postgres:16-alpine').start();
  const url = container.getConnectionUri();
  process.env.DATABASE_URL = url;               // inherited by test workers
  execSync('npx prisma migrate deploy', { env: { ...process.env, DATABASE_URL: url }, stdio: 'inherit' });
}

export async function teardown() {
  await container?.stop();
}
```

```js
// vitest.config.js
export default defineConfig({
  test: {
    globalSetup: ['./test/global-setup.js'],
    setupFiles: ['./test/setup.js'],
    hookTimeout: 60_000,
  },
});
```

### 8.3 Isolating tests from each other

State leaking between tests causes order-dependent flakes. Pick one strategy.

**a) Truncate tables before each test** (simple, reliable):

```js
// test/setup.js
import { beforeEach, afterAll } from 'vitest';
import { pool } from '../src/db.js';

beforeEach(async () => {
  await pool.query('TRUNCATE users, posts, comments RESTART IDENTITY CASCADE');
});

afterAll(async () => {
  await pool.end();
});
```

**b) Wrap each test in a transaction and roll it back** (fastest, but the app code must use the injected transaction client):

```js
let client;
beforeEach(async () => {
  client = await pool.connect();
  await client.query('BEGIN');
});
afterEach(async () => {
  await client.query('ROLLBACK');
  client.release();
});
// build the app with createApp({ db: client })
```

**c) One schema or database per test worker** for parallel files: use `process.env.VITEST_WORKER_ID` to create `test_db_${id}`. Otherwise run DB tests serially:

```js
test: { poolOptions: { threads: { singleThread: true } } }   // Vitest
// Jest: jest --runInBand
```

### 8.4 Example integration test

```js
// test/users.integration.test.js
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import { createApp } from '../src/app.js';
import { pool } from '../src/db.js';

const app = createApp({ db: pool });

describe('POST /api/users (real database)', () => {
  it('persists the user', async () => {
    const res = await request(app).post('/api/users').send({ email: 'a@b.com', name: 'Asha' }).expect(201);

    const { rows } = await pool.query('SELECT email, name FROM users WHERE id = $1', [res.body.id]);
    expect(rows).toEqual([{ email: 'a@b.com', name: 'Asha' }]);
  });

  it('returns 409 on duplicate email (unique constraint)', async () => {
    await request(app).post('/api/users').send({ email: 'a@b.com', name: 'A' }).expect(201);
    const res = await request(app).post('/api/users').send({ email: 'a@b.com', name: 'B' }).expect(409);
    expect(res.body.error).toMatch(/already/i);
  });
});
```

### 8.5 MongoDB in memory

```js
import { MongoMemoryServer } from 'mongodb-memory-server';
import mongoose from 'mongoose';

let mongod;
beforeAll(async () => {
  mongod = await MongoMemoryServer.create();
  await mongoose.connect(mongod.getUri());
});
afterEach(async () => {
  for (const c of Object.values(mongoose.connection.collections)) await c.deleteMany({});
});
afterAll(async () => {
  await mongoose.disconnect();
  await mongod.stop();
});
```

### 8.6 Safety rails

- Make setup **refuse** to run against a non-test database:

```js
if (!/_test\b/.test(process.env.DATABASE_URL ?? '')) {
  throw new Error('Refusing to run tests against a non-test database');
}
```

- Use a dedicated `.env.test` and set `NODE_ENV=test` (Vitest sets it automatically).
- Never point tests at shared staging or production data.

---

## 9. Fixtures and Factories

**Fixtures** are fixed pieces of test data (JSON files, sample images, SQL seeds). **Factories** are functions that create objects with sensible defaults, overridable per test. Factories keep tests focused: only the data that matters is visible.

### 9.1 A simple factory

```js
// test/factories.js
import { faker } from '@faker-js/faker';
import bcrypt from 'bcrypt';
import { pool } from '../src/db.js';

export function buildUser(overrides = {}) {
  return {
    email: faker.internet.email().toLowerCase(),
    name: faker.person.fullName(),
    role: 'user',
    ...overrides,
  };
}

export async function createUser(overrides = {}) {
  const data = buildUser(overrides);
  const passwordHash = await bcrypt.hash(overrides.password ?? 'Passw0rd!', 4); // low cost in tests
  const { rows } = await pool.query(
    'INSERT INTO users (email, name, role, password_hash) VALUES ($1,$2,$3,$4) RETURNING *',
    [data.email, data.name, data.role, passwordHash],
  );
  return { ...rows[0], password: overrides.password ?? 'Passw0rd!' };
}

export async function createPost(author, overrides = {}) {
  const { rows } = await pool.query(
    'INSERT INTO posts (author_id, title, body) VALUES ($1,$2,$3) RETURNING *',
    [author.id, overrides.title ?? faker.lorem.sentence(), overrides.body ?? faker.lorem.paragraph()],
  );
  return rows[0];
}
```

Usage:

```js
it('lists only my posts', async () => {
  const me = await createUser();
  const other = await createUser();
  await createPost(me, { title: 'Mine' });
  await createPost(other, { title: 'Theirs' });

  const res = await request(app).get('/api/me/posts').set(authHeader(me)).expect(200);
  expect(res.body.map((p) => p.title)).toEqual(['Mine']);
});
```

Seed faker for reproducible data: `faker.seed(123)` in `beforeEach` so failures can be reproduced.

### 9.2 File fixtures

```
test/
  fixtures/
    users.json
    me.png
    large.pdf
```

```js
import { readFileSync } from 'node:fs';
const users = JSON.parse(readFileSync(new URL('./fixtures/users.json', import.meta.url), 'utf8'));
```

Use `import.meta.url` (or `import.meta.dirname` in Node 22) so paths do not depend on the working directory.

### 9.3 Table-driven tests

`it.each` runs the same test over many inputs, ideal for validation rules:

```js
it.each([
  ['missing email',     { name: 'A' },                              'email'],
  ['invalid email',     { name: 'A', email: 'nope' },               'email'],
  ['empty name',        { name: '', email: 'a@b.com' },             'name'],
  ['name too long',     { name: 'x'.repeat(101), email: 'a@b.com' },'name'],
])('rejects %s', async (_label, body, field) => {
  const res = await request(app).post('/api/users').send(body).expect(422);
  expect(res.body.errors.map((e) => e.field)).toContain(field);
});
```

### 9.4 Seeding for read-heavy suites

When many tests only read, seed once in `beforeAll`, and keep those tests read-only. Mixed read/write suites should reset per test.

---

## 10. Authentication in Tests

Do not log in through the UI for every test. Generate credentials directly.

### 10.1 JWT bearer tokens

```js
// test/helpers/auth.js
import jwt from 'jsonwebtoken';

export function tokenFor(user, options = {}) {
  return jwt.sign(
    { sub: String(user.id), role: user.role ?? 'user' },
    process.env.JWT_SECRET,
    { expiresIn: '15m', ...options },
  );
}

export const authHeader = (user, options) => ({ Authorization: `Bearer ${tokenFor(user, options)}` });
```

Make sure `process.env.JWT_SECRET` is set in `test/setup.js` (for example `process.env.JWT_SECRET = 'test-secret'`).

```js
describe('GET /api/me', () => {
  it('401 without a token', async () => {
    await request(app).get('/api/me').expect(401);
  });

  it('401 with an expired token', async () => {
    const user = await createUser();
    await request(app).get('/api/me').set(authHeader(user, { expiresIn: '-1s' })).expect(401);
  });

  it('401 with a tampered token', async () => {
    const user = await createUser();
    const bad = tokenFor(user).slice(0, -2) + 'xx';
    await request(app).get('/api/me').set('Authorization', `Bearer ${bad}`).expect(401);
  });

  it('200 with a valid token', async () => {
    const user = await createUser();
    const res = await request(app).get('/api/me').set(authHeader(user)).expect(200);
    expect(res.body.id).toBe(user.id);
  });
});
```

### 10.2 Authorisation (roles and ownership)

Test the matrix of who may do what:

```js
describe('DELETE /api/posts/:id', () => {
  it.each([
    ['owner',  'owner',  204],
    ['admin',  'admin',  204],
    ['other',  'other',  403],
  ])('%s -> %i', async (_name, who, expected) => {
    const owner = await createUser();
    const users = { owner, admin: await createUser({ role: 'admin' }), other: await createUser() };
    const post = await createPost(owner);

    await request(app).delete(`/api/posts/${post.id}`).set(authHeader(users[who])).expect(expected);
  });

  it('401 when anonymous', async () => {
    const post = await createPost(await createUser());
    await request(app).delete(`/api/posts/${post.id}`).expect(401);
  });
});
```

### 10.3 Session login

```js
async function loginAgent(app, user) {
  const agent = request.agent(app);
  await agent.post('/login').send({ email: user.email, password: user.password }).expect(204);
  return agent;
}

const agent = await loginAgent(app, await createUser());
await agent.get('/api/me').expect(200);
```

### 10.4 Bypassing auth by injecting a fake user

For route-level unit tests where auth is not the subject, make the auth middleware injectable:

```js
export function createApp({ db, authenticate = realAuthenticate } = {}) { /* app.use(authenticate) */ }

const app = createApp({
  db,
  authenticate: (req, res, next) => { req.user = { id: 1, role: 'admin' }; next(); },
});
```

Keep a few tests that use the real middleware so the wiring is covered.

### 10.5 Testing the login/refresh flow itself

```js
it('rotates refresh tokens and rejects reuse', async () => {
  const user = await createUser();
  const login = await request(app).post('/auth/login').send({ email: user.email, password: user.password }).expect(200);
  const refresh1 = login.body.refreshToken;

  const rotated = await request(app).post('/auth/refresh').send({ refreshToken: refresh1 }).expect(200);
  expect(rotated.body.refreshToken).not.toBe(refresh1);

  await request(app).post('/auth/refresh').send({ refreshToken: refresh1 }).expect(401); // reuse detected
});
```

---

## 11. Testing Errors, Validation and Edge Cases

### 11.1 Malformed input

```js
it('400 on malformed JSON', async () => {
  const res = await request(app)
    .post('/api/users')
    .set('Content-Type', 'application/json')
    .send('{"email": ')            // invalid JSON string
    .expect(400);
  expect(res.body.error).toMatch(/json/i);
});

it('413 on oversize body', async () => {
  await request(app).post('/api/users').send({ bio: 'x'.repeat(200_000) }).expect(413);
});

it('415 on wrong content type', async () => {
  await request(app).post('/api/users').set('Content-Type', 'text/plain').send('hello').expect(415);
});
```

### 11.2 Not found and invalid ids

```js
it('404 for a non-existent id', () => request(app).get('/api/users/999999').expect(404));
it('400 for a non-numeric id', () => request(app).get('/api/users/abc').expect(400));
```

### 11.3 The error handler

Add a throwing route only in the test app to verify the central handler and that stack traces never leak:

```js
it('hides internals in production', async () => {
  process.env.NODE_ENV = 'production';
  const app = createApp({ db });
  app.get('/boom', () => { throw new Error('secret db password in message'); });
  // routes added after the error handler won't use it; add before it with an option, or build a small app:

  const mini = express();
  mini.get('/boom', () => { throw new Error('secret'); });
  mini.use(errorHandler);

  const res = await request(mini).get('/boom').expect(500);
  expect(res.body).toEqual({ error: 'Internal Server Error' });
  expect(JSON.stringify(res.body)).not.toMatch(/secret|stack/);
});
```

Testing the handler against a minimal Express app is neat: only the handler and a throwing route.

### 11.4 Concurrency and idempotency

```js
it('is safe under concurrent duplicate requests', async () => {
  const body = { email: 'race@example.com', name: 'R' };
  const results = await Promise.all(Array.from({ length: 5 }, () => request(app).post('/api/users').send(body)));

  const statuses = results.map((r) => r.status).sort();
  expect(statuses.filter((s) => s === 201)).toHaveLength(1);
  expect(statuses.filter((s) => s === 409)).toHaveLength(4);
});
```

### 11.5 Rate limiting and caching behaviour

```js
it('429 after the limit', async () => {
  const app = createApp({ rateLimit: { windowMs: 60_000, limit: 3 } });
  for (let i = 0; i < 3; i++) await request(app).get('/api/search?q=a').expect(200);
  const res = await request(app).get('/api/search?q=a').expect(429);
  expect(res.headers['retry-after']).toBeDefined();
});
```

(Rate limiting and caching are covered in note 19.)

---

## 12. Testing Time, Randomness and External APIs

### 12.1 Fake timers

```js
import { vi, beforeEach, afterEach } from 'vitest';

beforeEach(() => vi.useFakeTimers({ toFake: ['Date', 'setTimeout', 'setInterval'] }));
afterEach(() => vi.useRealTimers());

it('expires an otp after 5 minutes', async () => {
  vi.setSystemTime(new Date('2026-01-01T10:00:00Z'));
  const code = await otp.issue('user-1');

  vi.setSystemTime(new Date('2026-01-01T10:05:01Z'));
  expect(await otp.verify('user-1', code)).toBe(false);
});
```

Caution: with Supertest, faking `setTimeout`/`setImmediate`/`nextTick` can freeze the HTTP stack. Fake only `Date` for request tests, or inject a `clock` dependency (`createApp({ now: () => new Date(...) })`).

### 12.2 Randomness and ids

Inject or mock `crypto.randomUUID`:

```js
vi.spyOn(crypto, 'randomUUID').mockReturnValue('00000000-0000-4000-8000-000000000000');
```

### 12.3 Intercepting outgoing HTTP with MSW or nock

When your handler calls other services (payments, geocoding), intercept at the network level so your real HTTP client code is exercised.

```bash
npm i -D msw
```

```js
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';

const server = setupServer(
  http.get('https://api.geo.example/lookup', ({ request }) => {
    const q = new URL(request.url).searchParams.get('q');
    return HttpResponse.json({ city: q === '10001' ? 'New York' : 'Unknown' });
  }),
);

beforeAll(() => server.listen({ onUnhandledRequest: 'error' })); // fail loudly on unmocked calls
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

it('returns city for a zip', async () => {
  const res = await request(app).get('/api/zip/10001').expect(200);
  expect(res.body.city).toBe('New York');
});

it('502 when upstream fails', async () => {
  server.use(http.get('https://api.geo.example/lookup', () => new HttpResponse(null, { status: 500 })));
  await request(app).get('/api/zip/10001').expect(502);
});
```

Important: MSW would also intercept Supertest's own requests if they used `fetch` to a real host, but Supertest talks to an ephemeral local server via Node `http`. MSW's Node interceptor passes `127.0.0.1` requests through when no handler matches and you use `onUnhandledRequest: 'bypass'` for local URLs; with `'error'`, add a passthrough: `http.all('http://127.0.0.1:*/*', () => passthrough())`. Alternatively use `nock` with `nock.enableNetConnect('127.0.0.1')`.

### 12.4 Testing background jobs and events

Test the job function directly; test the route only asserts that it **enqueued** (spy on `queue.add`). Avoid `sleep()`. Use `vi.waitFor` for eventual consistency:

```js
await vi.waitFor(async () => {
  const row = await getJob(id);
  expect(row.status).toBe('done');
}, { timeout: 2000, interval: 50 });
```

---

## 13. Coverage

Coverage reports which lines, branches and functions your tests executed.

```bash
npx vitest run --coverage
```

```
 % Coverage report from v8
-----------------------|---------|----------|---------|---------|---------------
File                   | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
-----------------------|---------|----------|---------|---------|---------------
All files              |   88.42 |    81.25 |   90.00 |   88.42 |
 src                   |     100 |      100 |     100 |     100 |
  app.js               |     100 |      100 |     100 |     100 |
 src/routes            |   85.71 |       75 |   88.88 |   85.71 |
  users.js             |   85.71 |       75 |   88.88 |   85.71 | 42-47
-----------------------|---------|----------|---------|---------|---------------
```

Metrics:

- **Statements/Lines**: executed.
- **Branches**: both sides of `if`, `?:`, `&&`, `??`, `switch` executed.
- **Functions**: called at least once.

Guidance:

- Enforce **thresholds** in config so CI fails on regressions (see config in section 2.1).
- 80% line coverage is a pragmatic target. 100% does not mean correct, it means executed. Assert behaviour, not just execution.
- Exclude bootstrap files (`server.js`), generated code and config.
- Look at **uncovered branches**, usually the error paths, which matter most.
- Report formats: `text` (console), `lcov` (for Codecov/Coveralls/SonarQube), `html` (browse locally in `coverage/index.html`), `json-summary` (for CI comments).

Jest uses `jest --coverage` with `coverageThreshold` in config.

Mutation testing (Stryker) goes further: it changes your code and checks that tests fail, revealing weak assertions.

---

## 14. Continuous Integration

### 14.1 GitHub Actions with a Postgres service

```yaml
# .github/workflows/test.yml
name: test

on:
  push:
    branches: [main]
  pull_request:

concurrency:
  group: test-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15

    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: app_test
        ports: ['5432:5432']
        options: >-
          --health-cmd "pg_isready -U test"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10
      redis:
        image: redis:7-alpine
        ports: ['6379:6379']
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 5s
          --health-retries 10

    env:
      NODE_ENV: test
      DATABASE_URL: postgres://test:test@localhost:5432/app_test
      REDIS_URL: redis://localhost:6379
      JWT_SECRET: ci-secret

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci
      - run: npm run lint
      - run: npx prisma migrate deploy
      - run: npm run test:cov

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: coverage
          path: coverage/
```

Tips:

- Use `npm ci` (clean, reproducible install from the lockfile).
- Use health checks so tests do not start before the database is ready.
- Run on a matrix of Node versions if you publish a library: `strategy.matrix.node: [20, 22]`.
- Keep secrets out of the repo. Test secrets are throwaway values.
- Cache dependencies (`cache: npm`).
- Fail the build when coverage thresholds fail. Post coverage to Codecov or a PR comment.
- Split slow suites: `vitest run --shard=1/3` with a matrix to parallelise.

### 14.2 Local pre-commit

```json
// package.json (with husky + lint-staged)
{
  "lint-staged": { "*.js": ["eslint --fix", "vitest related --run"] }
}
```

### 14.3 Flaky tests

Typical causes and fixes:

| Cause | Fix |
|---|---|
| Shared database state | Reset per test; unique data via factories |
| Real time or timers | Fake the clock or inject it |
| Unawaited promises | `await` everything; enable the `no-floating-promises` lint rule |
| Port conflicts | Do not call `listen` in tests; use Supertest |
| Order dependence | Run with `--sequence.shuffle` to expose it |
| Real network calls | Intercept with MSW/nock, fail on unhandled requests |
| Open handles | Close servers/pools in `afterAll`; `vitest --reporter=hanging-process` |

---

## 15. Test Organisation and Best Practices

### 15.1 Folder structure

```
src/
  app.js
  server.js
  routes/
  services/
  middleware/
test/
  setup.js
  global-setup.js
  helpers/
    auth.js
  factories.js
  fixtures/
  unit/
    userService.test.js
  integration/
    users.test.js
    auth.test.js
```

Co-locating unit tests (`userService.test.js` beside `userService.js`) is also popular. Be consistent.

### 15.2 Naming and structure

- `describe('METHOD /path')` then `it('returns 404 when the user does not exist')`. Names read like a specification.
- **Arrange, Act, Assert**: set up data, perform the request, check results.
- One behaviour per test; several `expect`s about that behaviour are fine.
- Tests independent and order-free.

### 15.3 Useful assertions

```js
expect(value).toBe(1);                       // strict equality (Object.is)
expect(obj).toEqual({ a: 1 });               // deep equality
expect(obj).toMatchObject({ a: 1 });         // subset
expect(arr).toContain('x');
expect(arr).toHaveLength(3);
expect(str).toMatch(/regex/);
expect(fn).toThrow('message');
await expect(promise).resolves.toBe(1);
await expect(promise).rejects.toThrow('boom');
expect(mock).toHaveBeenCalledWith('a', 1);
expect(mock).toHaveBeenCalledTimes(2);
expect.any(String); expect.objectContaining({ a: 1 }); expect.arrayContaining([1]);
```

### 15.4 Things to avoid

- Testing implementation details (private function calls) instead of behaviour.
- Sleeping (`await new Promise(r => setTimeout(r, 1000))`) instead of awaiting conditions.
- Huge shared fixtures that nobody understands.
- Mocking everything, so tests pass while production fails.
- Leaving `.only` in committed tests (lint with `vitest/no-focused-tests`).
- Logging noise: silence the logger in tests (`LOG_LEVEL=silent`, see note 18).

### 15.5 A complete example file

```js
// test/integration/posts.test.js
import { describe, it, expect, beforeEach } from 'vitest';
import request from 'supertest';
import { createApp } from '../../src/app.js';
import { pool } from '../../src/db.js';
import { createUser, createPost } from '../factories.js';
import { authHeader } from '../helpers/auth.js';

const app = createApp({ db: pool });

describe('Posts API', () => {
  let alice, bob;

  beforeEach(async () => {
    alice = await createUser({ name: 'Alice' });
    bob = await createUser({ name: 'Bob' });
  });

  describe('POST /api/posts', () => {
    it('creates a post for the authenticated user', async () => {
      const res = await request(app)
        .post('/api/posts')
        .set(authHeader(alice))
        .send({ title: 'Hello', body: 'World' })
        .expect(201);

      expect(res.body).toMatchObject({ title: 'Hello', authorId: alice.id });
    });

    it('requires authentication', async () => {
      await request(app).post('/api/posts').send({ title: 'x', body: 'y' }).expect(401);
    });

    it('validates input', async () => {
      const res = await request(app).post('/api/posts').set(authHeader(alice)).send({ title: '' }).expect(422);
      expect(res.body.errors).toEqual(expect.arrayContaining([expect.objectContaining({ field: 'title' })]));
    });
  });

  describe('DELETE /api/posts/:id', () => {
    it('forbids deleting someone else\'s post', async () => {
      const post = await createPost(alice);
      await request(app).delete(`/api/posts/${post.id}`).set(authHeader(bob)).expect(403);

      const { rowCount } = await pool.query('SELECT 1 FROM posts WHERE id = $1', [post.id]);
      expect(rowCount).toBe(1); // still there
    });
  });
});
```

Typical run:

```
 ✓ test/integration/posts.test.js (4) 312ms
 Test Files  1 passed (1)
      Tests  4 passed (4)
   Duration  1.24s
```

---

## Quick Cheat Sheet

```js
// Split: app.js exports createApp(); server.js calls listen()

// Vitest
import { describe, it, expect, vi, beforeEach, afterEach, beforeAll, afterAll } from 'vitest';
// vitest run | vitest | vitest run --coverage | vitest run -t "name"

// Supertest
const res = await request(app)
  .post('/path').set('Authorization', `Bearer ${t}`).query({ a: 1 }).send({ b: 2 })
  .expect(201).expect('Content-Type', /json/);
res.status; res.body; res.text; res.headers;
request.agent(app)                   // cookie persistence
.attach('file', buffer, { filename: 'a.png' }).field('k', 'v')

// Mocks
const fn = vi.fn().mockResolvedValue(x).mockRejectedValueOnce(err);
vi.spyOn(obj, 'method'); vi.mock('./mod.js', () => ({ ... }));
vi.useFakeTimers(); vi.setSystemTime(date); vi.useRealTimers();
await vi.waitFor(() => expect(...));

// Data
it.each([[a, b], [c, d]])('case %s', (x, y) => {});
factory: buildUser(overrides) / createUser(overrides)

// DB isolation: TRUNCATE ... RESTART IDENTITY CASCADE in beforeEach, or transaction rollback

// Auth: sign a JWT in tests; test 401 (none/expired/tampered), 403 (wrong role), 200
```

| Topic | Rule |
|---|---|
| Never listen in the app module | Export the app/factory, let Supertest bind |
| Mock at boundaries | DB/network/time, not your own internals |
| Integration with real DB | Same engine as production; reset state per test |
| Auth | Mint tokens in helpers; cover missing, expired, wrong role |
| Flakiness | No sleeps, no shared state, no real network |
| Coverage | Thresholds in CI; inspect branch coverage on error paths |
| CI | `npm ci`, service containers with health checks, upload coverage |

---

## Practice Questions

**1. Why separate `app.js` from `server.js`?**

<details>
<summary>Answer</summary>

So tests can import the Express app without it calling `listen()`. Supertest then binds an ephemeral port itself, avoiding port conflicts and allowing parallel test files. It also keeps side effects (database connection, signal handlers) out of the importable module, and a `createApp` factory enables dependency injection of fakes.
</details>

**2. What does Supertest do, and why must you `await` the request?**

<details>
<summary>Answer</summary>

Supertest starts your app on a temporary port and provides a fluent HTTP client with assertions (`.expect(status)`, headers, body). The request is a thenable; if you do not `await` or return it, the test finishes before assertions run and failures go unnoticed or crash later.
</details>

**3. When would you use a mocked DB versus a real test database?**

<details>
<summary>Answer</summary>

Mocks or fakes suit unit tests and simulating failures (DB outage, timeouts), because they are fast and deterministic. A real test database (same engine as production, via Testcontainers or CI services) is needed to verify actual queries, constraints, transactions and migrations, which mocks cannot validate.
</details>

**4. Name three strategies for isolating database state between tests.**

<details>
<summary>Answer</summary>

Truncate tables (with `RESTART IDENTITY CASCADE`) before each test; wrap each test in a transaction that is rolled back; use a separate database or schema per worker; or recreate containers per suite. Also run DB-bound tests serially if they share one database.
</details>

**5. How do you test an endpoint that requires a JWT without calling the login endpoint each time?**

<details>
<summary>Answer</summary>

Create a helper that signs a token with the test secret (`jwt.sign({ sub: user.id, role }, secret)`) and set it in the `Authorization: Bearer` header. Cover the cases: no token (401), expired or tampered token (401), insufficient role (403) and valid (200). Keep a few tests that use the real login flow.
</details>

**6. What is the difference between `toBe`, `toEqual` and `toMatchObject`?**

<details>
<summary>Answer</summary>

`toBe` checks identity/strict equality (`Object.is`). `toEqual` recursively compares values, ignoring `undefined` properties. `toMatchObject` checks that the received object contains at least the properties of the expected one, which is useful when the response includes extra fields such as ids and timestamps.
</details>

**7. How does `vi.mock` work and what is a pitfall?**

<details>
<summary>Answer</summary>

`vi.mock(path, factory)` replaces a module for the test file and is hoisted above imports so the code under test receives the mock. Pitfalls: the factory cannot reference variables defined later (use `vi.hoisted`), mocks persist across tests unless reset (`clearMocks`/`restoreMocks`), and over-mocking hides real integration bugs.
</details>

**8. How do you stop tests from hitting real third-party APIs?**

<details>
<summary>Answer</summary>

Intercept outgoing HTTP with MSW or nock, configure it to error on unhandled requests, and register per-test handlers for success and failure responses. Local requests from Supertest to the ephemeral server must be allowed through.
</details>

**9. What does branch coverage measure, and why can 100% line coverage still miss bugs?**

<details>
<summary>Answer</summary>

Branch coverage measures whether each path of conditionals (both sides of `if`, ternaries, `&&`, `??`, `switch` cases) executed. A line can run without every branch being exercised, and coverage only shows code was executed, not that assertions verified correct behaviour. Weak or missing assertions still pass.
</details>

**10. Sketch a CI job for an Express API that needs Postgres.**

<details>
<summary>Answer</summary>

A GitHub Actions job on `ubuntu-latest` with a `services: postgres` container (with a health check and mapped port), environment variables such as `DATABASE_URL` and `JWT_SECRET`, steps: checkout, `setup-node` with Node 22 and npm cache, `npm ci`, lint, run migrations, `npm run test:cov` (enforcing thresholds), and upload the coverage artifact.
</details>
