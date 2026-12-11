# Node.js Events and EventEmitter

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Event-Driven Idea](#1-the-event-driven-idea)
2. [Your First EventEmitter](#2-your-first-eventemitter)
3. [Emitting and Arguments](#3-emitting-and-arguments)
4. [Adding and Removing Listeners](#4-adding-and-removing-listeners)
5. [once and prependListener](#5-once-and-prependlistener)
6. [Synchronous Dispatch and Ordering](#6-synchronous-dispatch-and-ordering)
7. [The Special error Event](#7-the-special-error-event)
8. [Listener Leaks and maxListeners](#8-listener-leaks-and-maxlisteners)
9. [Meta Events and Introspection](#9-meta-events-and-introspection)
10. [captureRejections and Async Listeners](#10-capturerejections-and-async-listeners)
11. [events.once and events.on](#11-eventsonce-and-eventson)
12. [Building Custom Emitters](#12-building-custom-emitters)
13. [Design Patterns with Events](#13-design-patterns-with-events)
14. [EventTarget and Web-Style Events](#14-eventtarget-and-web-style-events)
15. [Events in Core Node Classes](#15-events-in-core-node-classes)
16. [Testing and Debugging Events](#16-testing-and-debugging-events)
17. [Pitfalls and Best Practices](#17-pitfalls-and-best-practices)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. The Event-Driven Idea

In an event-driven design, parts of a program communicate by announcing that something **happened** (an event) without knowing who is interested. Others register interest by attaching **listeners** (handlers).

Real examples:

- An HTTP server emits `request` for every incoming request.
- A stream emits `data`, `end`, `error`.
- A process emits `SIGINT`, `exit`.

Benefits:

- **Decoupling**: emitter and listeners do not know each other.
- **Multiple reactions**: any number of listeners per event.
- **Repeated notifications**: unlike a promise, an event can fire many times.

Node implements this with the `EventEmitter` class from `node:events`. Much of Node's core (streams, net, http, fs watchers, child processes) inherits from it.

---

## 2. Your First EventEmitter

```js
import { EventEmitter } from 'node:events';

const emitter = new EventEmitter();

emitter.on('greet', (name) => {
  console.log(`Hello, ${name}!`);
});

emitter.emit('greet', 'Ann');     // Hello, Ann!
emitter.emit('greet', 'Bob');     // Hello, Bob!
```

CommonJS:

```js
const EventEmitter = require('node:events');
const { EventEmitter: EE } = require('node:events');   // same class
```

Vocabulary:

| Term | Meaning |
|---|---|
| event name | a string or a `Symbol` |
| listener | function called when the event is emitted |
| `on(name, fn)` | register (alias `addListener`) |
| `emit(name, ...args)` | trigger the listeners |
| `off(name, fn)` | remove (alias `removeListener`) |

---

## 3. Emitting and Arguments

### 3.1 Passing data

`emit` passes all its extra arguments to each listener:

```js
emitter.on('order', (id, items, total) => {
  console.log(id, items.length, total);
});
emitter.emit('order', 42, ['a', 'b'], 19.99);
```

For many values, prefer a **single object argument**; it is easier to extend later:

```js
emitter.emit('order', { id: 42, items: ['a', 'b'], total: 19.99 });
```

### 3.2 Return value of `emit`

`emit` returns `true` if the event had listeners, `false` otherwise (verified).

```js
emitter.emit('nobody');          // false
emitter.on('x', () => {});
emitter.emit('x');               // true
```

### 3.3 Event names

Strings are typical; Symbols avoid accidental collisions in libraries:

```js
const READY = Symbol('ready');
emitter.on(READY, () => {});
```

### 3.4 `this` inside listeners

For a regular function listener, `this` is the emitter. For arrow functions, `this` is lexical (the enclosing scope).

```js
emitter.on('a', function () { console.log(this === emitter); });   // true
emitter.on('a', () => console.log(this === emitter));               // false
```

---

## 4. Adding and Removing Listeners

### 4.1 Many listeners per event

```js
emitter.on('save', () => console.log('log it'));
emitter.on('save', () => console.log('notify'));
emitter.emit('save');
// log it
// notify
```

They run **in the order registered**.

### 4.2 Removing

You need the **same function reference**.

```js
function handler() { console.log('hi'); }

emitter.on('x', handler);
emitter.off('x', handler);          // removeListener
emitter.emit('x');                  // nothing

emitter.on('x', () => {});
emitter.off('x', () => {});         // does NOT work: different function object
```

Remove everything:

```js
emitter.removeAllListeners('x');    // for one event
emitter.removeAllListeners();       // for all events (use with care)
```

### 4.3 Counting and listing

```js
emitter.listenerCount('x');         // number
emitter.listeners('x');             // array of functions (unwrapped)
emitter.rawListeners('x');          // includes once-wrappers
emitter.eventNames();               // ['x', 'save', Symbol(...)]
```

### 4.4 Removing inside a listener

Removing a listener while the event is being emitted is safe: the current emit uses a **copy** of the listener array, so the change affects only later emits.

```js
const ord = new EventEmitter();
ord.on('t', () => {
  console.log('A');
  ord.on('t', () => console.log('late'));   // added during emit
});
ord.emit('t');    // A
ord.emit('t');    // A, late   (verified: the newly added listener is not run in the first emit)
```

### 4.5 Cleanup function pattern

```js
function subscribe(em, name, fn) {
  em.on(name, fn);
  return () => em.off(name, fn);       // unsubscribe
}
const unsubscribe = subscribe(emitter, 'tick', console.log);
unsubscribe();
```

### 4.6 Remove with AbortSignal

For `EventEmitter`, pass the signal to `events.once` / `events.on` (section 11). For `EventTarget` the `signal` option works directly (section 14).

---

## 5. once and prependListener

### 5.1 `once`

Runs the listener at most one time, then removes it.

```js
emitter.once('connect', () => console.log('connected'));
emitter.emit('connect');     // connected
emitter.emit('connect');     // nothing
```

You can remove a once-listener before it fires using the original function (`off` unwraps it).

### 5.2 `prependListener` and `prependOnceListener`

Add to the **front** of the listener list:

```js
const e = new EventEmitter();
e.on('x', () => console.log('x1'));
e.prependListener('x', () => console.log('x0'));
e.once('x', () => console.log('once'));
e.emit('x');
// x0
// x1
// once
```

Useful to run validation or logging before everything else.

---

## 6. Synchronous Dispatch and Ordering

### 6.1 Emit is synchronous

`emit` calls listeners **immediately, one after another, before `emit` returns** (verified):

```js
sy.on('t', () => console.log('listener'));
console.log('before');
sy.emit('t');
console.log('after');
// before
// listener
// after
```

It is not queued on the event loop. This surprises people who assume events are async.

### 6.2 Consequences

1. A slow listener **blocks the emitter** and every later listener.
2. An exception thrown in a listener **propagates out of `emit`** to the code that called `emit`, and later listeners are skipped.
3. Listener side effects happen in a predictable order.

```js
e.on('x', () => { throw new Error('bad listener'); });
e.on('x', () => console.log('never runs'));
try { e.emit('x'); } catch (err) { console.log('caught', err.message); }
```

### 6.3 Making dispatch async

Defer the emit:

```js
setImmediate(() => emitter.emit('later'));
process.nextTick(() => emitter.emit('soon'));
queueMicrotask(() => emitter.emit('microtask'));
```

Or inside a listener, defer the heavy work:

```js
emitter.on('job', (job) => setImmediate(() => handle(job)));
```

### 6.4 Why emit-in-constructor fails

```js
class Thing extends EventEmitter {
  constructor() {
    super();
    this.emit('ready');                // nobody has attached a listener yet!
  }
}
new Thing().on('ready', () => console.log('never printed'));

// Fix: defer
class Thing2 extends EventEmitter {
  constructor() {
    super();
    process.nextTick(() => this.emit('ready'));
  }
}
new Thing2().on('ready', () => console.log('printed'));
```

### 6.5 Re-entrancy

A listener may call `emit` itself (even for the same event). This leads to recursion; guard against infinite loops.

---

## 7. The Special error Event

### 7.1 The rule

If an emitter emits `'error'` and **no listener** exists for `'error'`, Node **throws** the error, and an uncaught throw crashes the process.

```js
const e = new EventEmitter();
e.emit('error', new Error('boom'));      // throws: Error: boom
```

Verified: this throws synchronously from `emit`.

If the argument is not an `Error` object, Node throws an `ERR_UNHANDLED_ERROR` wrapper:

```js
e.emit('error', 'a string');
// Error [ERR_UNHANDLED_ERROR]: Unhandled error. ('a string')
```

### 7.2 Always listen for `error` on emitters you own or use

```js
const net = await import('node:net');
const socket = net.connect(9);          // nothing listening there
socket.on('error', (err) => console.error('socket failed:', err.code));
```

Missing an `error` handler on a stream, socket, child process or server is one of the classic causes of crashes in Node apps.

### 7.3 Emit errors as Error objects

```js
emitter.emit('error', new Error('could not parse input'));
```

Include a `cause` or `code`:

```js
const err = new Error('queue full', { cause: original });
err.code = 'E_QUEUE_FULL';
emitter.emit('error', err);
```

### 7.4 `errorMonitor`

Observe errors without counting as a handler (the error still throws if nobody else handles it):

```js
import { errorMonitor } from 'node:events';

e.on(errorMonitor, (err) => metrics.increment('errors'));
e.on('error', (err) => console.log('handled', err.message));
e.emit('error', new Error('b2'));
// monitor listener runs first, then the handler
```

### 7.5 Errors in async flows

Prefer promises or `events.once()` for single results: `once(emitter, 'ready')` automatically **rejects** if `error` is emitted first (section 11).

### 7.6 Do not use `error` for normal flow

It is reserved for failures. Use other event names (`'invalid'`, `'timeout'`) for expected conditions.

---

## 8. Listener Leaks and maxListeners

### 8.1 The warning

By default an emitter warns if **more than 10 listeners** are added for a single event name. This heuristic catches leaks (verified):

```
MaxListenersExceededWarning: Possible EventEmitter memory leak detected.
11 d listeners added to [EventEmitter]. MaxListeners is 10.
```

It is only a warning; listeners are still added, but memory grows.

### 8.2 Typical leak

```js
// BAD: a new listener on every request, never removed
server.on('request', (req, res) => {
  sharedBus.on('update', (data) => res.write(data));    // grows forever
});
```

Fix: remove when the request ends.

```js
server.on('request', (req, res) => {
  const onUpdate = (data) => res.write(data);
  sharedBus.on('update', onUpdate);
  res.on('close', () => sharedBus.off('update', onUpdate));
});
```

Better, use `once` or an AbortSignal where available.

### 8.3 Configuring the limit

```js
emitter.setMaxListeners(50);            // this emitter
emitter.setMaxListeners(0);             // unlimited (use rarely)
EventEmitter.defaultMaxListeners = 20;  // global default (affects new emitters)
import { setMaxListeners } from 'node:events';
setMaxListeners(100, emitter, abortSignal);   // also supports EventTarget/AbortSignal
emitter.getMaxListeners();
```

Only raise the limit when you know that many listeners is legitimate (for example a bus with many subscribers).

### 8.4 Inspecting

```js
import { getEventListeners } from 'node:events';
getEventListeners(emitter, 'update').length;
```

### 8.5 Finding leaks

- Run with `node --trace-warnings` for the stack trace of the warning.
- Log `emitter.listenerCount(name)` periodically.
- Heap snapshots (Chrome DevTools via `--inspect`) show retained closures.

### 8.6 Rules of thumb

- Every `on` should have a matching `off` (or use `once`) when the subscriber has a shorter life than the emitter.
- Long-lived emitters (process, shared buses, sockets) are where leaks hide.
- Closures captured by listeners keep their entire scope alive (large buffers, requests, responses).

---

## 9. Meta Events and Introspection

### 9.1 `newListener` and `removeListener`

```js
m.on('newListener', (name, fn) => console.log('adding', name));
m.on('removeListener', (name, fn) => console.log('removing', name));
m.on('q', () => {});        // adding q
```

`newListener` fires **before** the listener is added, which lets you lazily start resources:

```js
class Sensor extends EventEmitter {
  constructor() {
    super();
    this.on('newListener', (name) => {
      if (name === 'reading' && this.listenerCount('reading') === 0) this.#start();
    });
    this.on('removeListener', (name) => {
      if (name === 'reading' && this.listenerCount('reading') === 0) this.#stop();
    });
  }
  #start() { this.timer = setInterval(() => this.emit('reading', Math.random()), 1000); }
  #stop() { clearInterval(this.timer); }
}
```

### 9.2 Listing

```js
emitter.eventNames();            // all names with listeners
emitter.listenerCount('x');
emitter.listeners('x');
emitter.rawListeners('x');
```

### 9.3 `events.getEventListeners`

Works with both `EventEmitter` and `EventTarget`, so it is the universal introspection helper.

---

## 10. captureRejections and Async Listeners

### 10.1 The problem

`emit` ignores return values, so an `async` listener that rejects produces an **unhandled promise rejection**, which crashes modern Node:

```js
e.on('data', async () => { throw new Error('async bad'); });
e.emit('data');       // unhandledRejection!
```

### 10.2 `captureRejections: true`

```js
const c = new EventEmitter({ captureRejections: true });
c.on('ev', async () => { throw new Error('async bad'); });
c.on('error', (err) => console.log('captured', err.message));
c.emit('ev');
// captured async bad
```

Rejections are routed to the `'error'` event (or to a custom `Symbol.for('nodejs.rejection')` method on your class).

```js
class Bus extends EventEmitter {
  constructor() { super({ captureRejections: true }); }
  [Symbol.for('nodejs.rejection')](err, eventName, ...args) {
    console.error('listener for', eventName, 'failed:', err.message);
  }
}
```

Global default: `EventEmitter.captureRejections = true;`.

### 10.3 Async listeners run concurrently, not awaited

```js
e.on('job', async (j) => { await sleep(100); console.log('A', j); });
e.on('job', async (j) => { console.log('B', j); });
e.emit('job', 1);
console.log('emit returned');
// B 1
// emit returned
// A 1
```

`emit` does not wait for async listeners. If you need to await them all, implement your own:

```js
async function emitAsync(emitter, name, ...args) {
  await Promise.all(emitter.listeners(name).map((fn) => fn.apply(emitter, args)));
}
```

(Use `allSettled` if one failure should not stop the rest.) Or reconsider the design: when you need results and ordering, a plain function call or a pipeline is better than events.

### 10.4 Safe pattern without captureRejections

```js
emitter.on('data', (d) => {
  handle(d).catch((err) => emitter.emit('error', err));
});
```

---

## 11. events.once and events.on

Promise and async-iterator bridges for emitters.

### 11.1 `once(emitter, name)`

Returns a promise that resolves with an **array** of the event's arguments.

```js
import { once } from 'node:events';

const s = new EventEmitter();
setTimeout(() => s.emit('ready', 42, 'z'), 5);
const [num, str] = await once(s, 'ready');      // [42, 'z']
```

If the emitter emits `'error'` before the target event, the promise **rejects** with that error (verified):

```js
setTimeout(() => s2.emit('error', new Error('E')), 5);
try { await once(s2, 'ready'); } catch (e) { console.log('rejected', e.message); }
```

Practical uses:

```js
const server = http.createServer(handler).listen(3000);
await once(server, 'listening');
console.log('up');

await once(childProcess, 'exit');
await once(stream, 'finish');
```

With a timeout or cancel:

```js
await once(server, 'listening', { signal: AbortSignal.timeout(2000) });
```

### 11.2 `on(emitter, name)`: async iterator

```js
import { on } from 'node:events';

const ac = new AbortController();
setTimeout(() => ac.abort(), 1000);

try {
  for await (const [msg] of on(bus, 'message', { signal: ac.signal })) {
    console.log('got', msg);
  }
} catch (err) {
  if (err.name !== 'AbortError') throw err;
}
```

Verified output when `t` is emitted twice and then aborted: `on 1`, `on 2`, then `AbortError`.

Properties:

- Events are **buffered** between loop iterations, so none are lost while your loop body is `await`ing.
- Loop ends with an exception on `error` event, or with `AbortError` on abort. Use `close` option: `on(em, 'data', { close: ['end'] })` to finish gracefully on `end`.
- Always give it a way to end (signal or close), otherwise it is an infinite loop.

### 11.3 Waiting for any of several events

```js
const ac = new AbortController();
const winner = await Promise.race([
  once(socket, 'connect', { signal: ac.signal }).then(() => 'connect'),
  once(socket, 'timeout', { signal: ac.signal }).then(() => 'timeout'),
]);
ac.abort();        // remove the losing listener
```

### 11.4 Utility: `events.getEventListeners`, `events.setMaxListeners`, `events.addAbortListener`

```js
import { addAbortListener } from 'node:events';
const disposable = addAbortListener(signal, () => cleanup());
disposable[Symbol.dispose]();     // remove
```

---

## 12. Building Custom Emitters

### 12.1 Extend the class

```js
class Downloader extends EventEmitter {
  constructor(url) {
    super();
    this.url = url;
  }

  async start() {
    this.emit('start', this.url);
    try {
      let received = 0;
      for await (const chunk of await getChunks(this.url)) {
        received += chunk.length;
        this.emit('progress', { received });
      }
      this.emit('done', { received });
    } catch (err) {
      this.emit('error', err);
    }
  }
}

const d = new Downloader('https://example.com/file');
d.on('progress', ({ received }) => process.stdout.write(`\r${received} bytes`));
d.on('done', () => console.log('\nfinished'));
d.on('error', (e) => console.error('failed', e.message));
d.start();
```

### 12.2 Composition instead of inheritance

```js
class Cart {
  #events = new EventEmitter();
  on(...a) { this.#events.on(...a); return this; }
  off(...a) { this.#events.off(...a); return this; }
  add(item) { this.items.push(item); this.#events.emit('added', item); }
  items = [];
}
```

This hides `emit` from outside callers so that only the owner can fire events.

### 12.3 Chaining

`on`, `once`, `off`, `addListener` return the emitter, so calls chain:

```js
emitter.on('a', f).on('b', g).once('c', h);
```

### 12.4 Documenting your events

Treat events as an API: list names, argument shapes and guarantees (sync or deferred? can `error` fire? after `close` no more events?). In TypeScript use typed emitters:

```ts
interface Events { progress: [number]; done: []; error: [Error]; }
class Typed extends EventEmitter<Events> {}   // @types/node >= 20.11
```

### 12.5 Lifecycle conventions

Follow Node's naming habits:

| Event | Meaning |
|---|---|
| `open`, `ready`, `connect`, `listening` | resource is available |
| `data` | a piece of data arrived |
| `end` | no more data |
| `finish` | all data flushed (writable) |
| `close` | resource released; no more events |
| `error` | failure |
| `drain` | buffer emptied, can write again |

Ensure `close` is the **last** event, and emit it once.

### 12.6 `EventEmitter` mixin via `Object.assign`

Rarely needed now. Use `class extends`.

### 12.7 Symbols and private names

Use symbols for internal events so external listeners cannot accidentally depend on them.

---

## 13. Design Patterns with Events

### 13.1 Pub/Sub bus

```js
const bus = new EventEmitter();

bus.on('user:created', sendWelcomeEmail);
bus.on('user:created', createDefaultSettings);
bus.on('user:created', trackSignup);

function createUser(data) {
  const user = save(data);
  bus.emit('user:created', user);
  return user;
}
```

Namespacing with `:` or `.` in names is convention only; there are no wildcards in the built-in emitter (use `eventemitter2` if you need `user:*`).

### 13.2 Observer: progress reporting

```js
function task() {
  const em = new EventEmitter();
  (async () => {
    for (let i = 1; i <= 5; i++) { await sleep(100); em.emit('progress', i / 5); }
    em.emit('done');
  })();
  return em;
}
task().on('progress', (p) => console.log(`${p * 100}%`));
```

### 13.3 Middleware-like hooks

```js
class Server extends EventEmitter {
  handle(req) {
    this.emit('beforeHandle', req);
    const res = this.process(req);
    this.emit('afterHandle', req, res);
    return res;
  }
}
```

### 13.4 Request/response over events

Events are fire-and-forget. For a reply pass a callback or a promise in the payload:

```js
bus.on('compute', ({ n, reply }) => reply(n * 2));
const result = await new Promise((resolve) => bus.emit('compute', { n: 21, reply: resolve }));
```

At that point prefer a normal function call.

### 13.5 Once-only initialization

```js
let readyPromise;
function ready() {
  return (readyPromise ??= once(system, 'ready'));
}
```

### 13.6 State machines

```js
class Light extends EventEmitter {
  #state = 'red';
  next() {
    const prev = this.#state;
    this.#state = { red: 'green', green: 'yellow', yellow: 'red' }[prev];
    this.emit('change', prev, this.#state);
  }
}
```

### 13.7 Stream-like usage

Custom emitters of data should consider using real `Readable` streams to get backpressure (see the buffers and streams note). Plain events have **no backpressure**: a fast emitter can overwhelm slow listeners and memory grows.

### 13.8 Waiting on shutdown

```js
process.once('SIGINT', async () => {
  server.close();
  await once(server, 'close');
  process.exit(0);
});
```

---

## 14. EventTarget and Web-Style Events

Node also implements the browser's `EventTarget` and `Event` (globals), used by `AbortSignal`, `BroadcastChannel`, `MessagePort`, and the `fetch` stack.

### 14.1 Basics

```js
const et = new EventTarget();
et.addEventListener('hi', (ev) => console.log(ev.type, ev instanceof Event));
et.dispatchEvent(new Event('hi'));       // hi true
```

### 14.2 Differences from EventEmitter

| Feature | EventEmitter | EventTarget |
|---|---|---|
| add | `on` | `addEventListener` |
| args | any number | one `Event` object |
| `once` | `once()` | `{ once: true }` option |
| removal by signal | no (use helpers) | `{ signal }` option |
| `error` special-case | yes | no |
| listener `this` | emitter | the target |
| max listeners warning | yes | yes |
| propagation | no | no bubbling in Node |

```js
const ac = new AbortController();
et.addEventListener('x', handler, { signal: ac.signal, once: true });
ac.abort();         // removes the listener
```

### 14.3 CustomEvent with data

```js
et.addEventListener('data', (ev) => console.log(ev.detail));
et.dispatchEvent(new CustomEvent('data', { detail: { id: 1 } }));
```

### 14.4 When to pick which

- Node-only server code: `EventEmitter`.
- Code shared with browsers, or APIs that accept `signal`: `EventTarget`.
- Wrap one into the other if needed: `events.EventEmitterAsyncResource`, or manual forwarding.

---

## 15. Events in Core Node Classes

### 15.1 Process

```js
process.on('exit', (code) => { /* sync only */ });
process.on('beforeExit', () => {});
process.on('SIGINT', () => {});
process.on('uncaughtException', (err, origin) => {});
process.on('unhandledRejection', (reason, promise) => {});
process.on('warning', (w) => console.log(w.name, w.message));
```

### 15.2 HTTP server

```js
const server = http.createServer();
server.on('request', (req, res) => res.end('ok'));
server.on('listening', () => {});
server.on('close', () => {});
server.on('clientError', (err, socket) => socket.end('HTTP/1.1 400 Bad Request\r\n\r\n'));
```

Note that the handler passed to `createServer` is just a `'request'` listener.

### 15.3 Streams

```js
readable.on('data', (chunk) => {});
readable.on('end', () => {});
readable.on('error', (err) => {});
readable.on('close', () => {});
writable.on('finish', () => {});
writable.on('drain', () => {});
```

### 15.4 Child process

```js
child.on('spawn', () => {});
child.on('exit', (code, signal) => {});
child.on('close', (code) => {});   // after stdio streams close
child.on('error', (err) => {});    // spawn failed
```

### 15.5 Sockets

```js
socket.on('connect', () => {});
socket.on('data', (buf) => {});
socket.on('timeout', () => socket.destroy());
socket.on('end', () => {});
```

---

## 16. Testing and Debugging Events

### 16.1 Assert that an event fires

```js
import assert from 'node:assert/strict';
import { once } from 'node:events';

const p = once(emitter, 'done');
emitter.start();
const [result] = await p;
assert.equal(result.ok, true);
```

Attach `once` **before** triggering the action, or you can miss the event.

### 16.2 Spying

```js
import { mock } from 'node:test';
const fn = mock.fn();
emitter.on('x', fn);
emitter.emit('x', 1);
assert.equal(fn.mock.calls.length, 1);
```

### 16.3 Debugging helpers

```js
// log all events of an emitter (monkey patch for debugging only)
const orig = emitter.emit;
emitter.emit = function (name, ...args) {
  console.log('EVENT', String(name), args);
  return orig.call(this, name, ...args);
};
```

```bash
NODE_DEBUG=net,http node app.js        # internal debug logs of core modules
node --trace-warnings app.js
```

### 16.4 Timing out waiting for an event

```js
await once(emitter, 'ready', { signal: AbortSignal.timeout(1000) });
```

---

## 17. Pitfalls and Best Practices

1. **Always attach an `error` listener** to emitters that can fail (streams, sockets, child processes).
2. **Emit is synchronous**; slow or throwing listeners affect the emitter. Defer with `setImmediate` when needed.
3. **Remove listeners** for short-lived subscribers; use `once` where appropriate; watch for `MaxListenersExceededWarning`.
4. Keep a **reference to the listener function** to remove it; anonymous functions cannot be removed later.
5. Do not emit in a constructor without deferring.
6. **Async listeners are not awaited**; use `captureRejections` or catch inside.
7. Attach `once()` promises **before** the action that triggers the event.
8. `events.once` resolves with an **array** of arguments; destructure it.
9. Do not use events when you need a return value or ordering guarantees; call functions or use promises.
10. Events have **no backpressure**; use streams for high-volume data.
11. Emit `Error` instances in `error` events, never plain strings.
12. Guarantee that `close` is last and emitted once.
13. Be careful with `removeAllListeners()` on objects you do not own (it can remove internal listeners).
14. Arrow function listeners do not get `this` as the emitter.
15. Prefer a single payload object over many positional arguments.

---

## Quick Cheat Sheet

```js
import { EventEmitter, once, on, errorMonitor, getEventListeners, setMaxListeners } from 'node:events';

const e = new EventEmitter({ captureRejections: true });

e.on('x', fn);            e.addListener('x', fn);
e.once('x', fn);          e.prependListener('x', fn);   e.prependOnceListener('x', fn);
e.off('x', fn);           e.removeAllListeners('x');
e.emit('x', a, b);        // sync, returns boolean
e.listenerCount('x');     e.listeners('x');   e.eventNames();
e.setMaxListeners(20);

e.emit('error', new Error('x'));       // throws if no 'error' listener
e.on(errorMonitor, fn);                // observe without handling

const [a, b] = await once(e, 'ready', { signal });          // rejects on 'error'
for await (const [v] of on(e, 'data', { signal })) {}       // async iterator
```

| Question | Answer |
|---|---|
| Is `emit` sync? | yes, listeners run before `emit` returns |
| Listener order | registration order (`prepend*` goes first) |
| No `error` listener + error event | throws, crashes if uncaught |
| Max listeners default | 10 per event name (warning only) |
| Async listener rejects | unhandled rejection, unless `captureRejections` |
| `once()` from `events` | promise of args array; rejects on `error` |
| `on()` from `events` | async iterator; buffers events; needs signal/close |
| Remove listener | `off(name, sameFunction)` |
| Web-compatible API | `EventTarget` / `Event` / `CustomEvent` |

---

## Practice Questions

**1. What does `emitter.emit('x')` return when there are no listeners?**

<details><summary>Answer</summary>

`false`. It returns `true` if at least one listener was called.
</details>

**2. What is the output?**

```js
e.on('t', () => console.log('listener'));
console.log('before');
e.emit('t');
console.log('after');
```

<details><summary>Answer</summary>

`before`, `listener`, `after`. `emit` invokes listeners synchronously.
</details>

**3. What happens if you emit `'error'` with no `error` listener?**

<details><summary>Answer</summary>

Node throws the error from `emit` (wrapped in `ERR_UNHANDLED_ERROR` if it is not an Error object). Uncaught, it crashes the process. Always attach an `error` handler.
</details>

**4. Why does `emitter.off('x', () => {})` do nothing?**

<details><summary>Answer</summary>

`off` compares function references; a new arrow function is a different object than the one registered. Keep a reference to the original listener.
</details>

**5. What is the `MaxListenersExceededWarning` and how should you respond?**

<details><summary>Answer</summary>

It warns when more than 10 listeners are registered for one event on one emitter, which usually signals a leak (listeners added repeatedly without removal). First fix the leak (`off`, `once`); only raise `setMaxListeners` if many listeners are intended.
</details>

**6. Why does this never log?**

```js
class T extends EventEmitter { constructor() { super(); this.emit('ready'); } }
new T().on('ready', () => console.log('ready'));
```

<details><summary>Answer</summary>

The event is emitted inside the constructor, before the caller can attach a listener. Defer it with `process.nextTick(() => this.emit('ready'))`.
</details>

**7. How does `captureRejections` help?**

<details><summary>Answer</summary>

With `new EventEmitter({ captureRejections: true })`, a rejected promise from an async listener is caught and routed to the `error` event (or `Symbol.for('nodejs.rejection')`), instead of becoming an unhandled rejection.
</details>

**8. What does `await once(emitter, 'ready')` return and when does it reject?**

<details><summary>Answer</summary>

An array of the arguments passed to `emit('ready', ...)`. It rejects if the emitter emits `'error'` before `ready` (or if the supplied signal aborts).
</details>

**9. How do you consume an emitter's events with `for await`, and how do you stop the loop?**

<details><summary>Answer</summary>

`for await (const [arg] of on(emitter, 'data', { signal }))`. Stop by aborting the signal (loop throws `AbortError`), by supplying `close: ['end']`, or by `break`. An `error` event also throws.
</details>

**10. Give two differences between `EventEmitter` and `EventTarget`.**

<details><summary>Answer</summary>

`EventEmitter` listeners receive arbitrary arguments and `error` is special; `EventTarget` listeners receive one `Event` object, and it supports `{ once, signal }` options on `addEventListener`. Method names also differ (`on/emit` vs `addEventListener/dispatchEvent`).
</details>
