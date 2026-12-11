# Node.js Child Process, Cluster and Worker Threads

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Node needs more than one thread or process](#1-why-node-needs-more-than-one-thread-or-process)
2. [The big picture: three tools](#2-the-big-picture-three-tools)
3. [child_process basics: exec and execFile](#3-child_process-basics-exec-and-execfile)
4. [spawn and streaming output](#4-spawn-and-streaming-output)
5. [Synchronous variants](#5-synchronous-variants)
6. [fork and IPC messaging](#6-fork-and-ipc-messaging)
7. [Options, environment and security](#7-options-environment-and-security)
8. [Killing, signals and cleanup](#8-killing-signals-and-cleanup)
9. [The cluster module](#9-the-cluster-module)
10. [Cluster in practice: restarts and zero downtime](#10-cluster-in-practice-restarts-and-zero-downtime)
11. [worker_threads basics](#11-worker_threads-basics)
12. [Passing data: copy, transfer and share](#12-passing-data-copy-transfer-and-share)
13. [SharedArrayBuffer and Atomics](#13-sharedarraybuffer-and-atomics)
14. [Worker pools](#14-worker-pools)
15. [The libuv thread pool](#15-the-libuv-thread-pool)
16. [When to use which](#16-when-to-use-which)
17. [Common mistakes](#17-common-mistakes)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Why Node needs more than one thread or process

Node runs your JavaScript on **one main thread** with an event loop. This is perfect for I/O heavy work (network, files) because while waiting, the loop serves others. But two situations hurt:

1. **CPU-bound work** (image resizing, hashing big data, parsing huge JSON, heavy loops) blocks the loop. While it runs, no other request is served.
2. **A single process uses one CPU core.** On a 16 core machine, 15 cores sit idle.

Demonstration of blocking:

```js
import http from 'node:http';
http.createServer((req, res) => {
  if (req.url === '/slow') {
    const end = Date.now() + 5000;
    while (Date.now() < end) {}          // busy loop: nothing else can run
    return res.end('slow done');
  }
  res.end('fast');
}).listen(3000);
```

While `/slow` is running, a request to `/` also waits 5 seconds. The solutions in this note:

- **child_process**: run **other programs or other Node scripts** as separate OS processes.
- **cluster**: run **many copies of your server**, one per core, sharing a port.
- **worker_threads**: run JavaScript in **other threads** inside the same process, for CPU work.

---

## 2. The big picture: three tools

| | child_process | cluster | worker_threads |
|---|---|---|---|
| Unit | OS process | OS process (forked Node) | Thread in the same process |
| Memory | Separate | Separate | Separate heap per worker; can share raw buffers |
| Communication | stdio, IPC messages | IPC messages | `postMessage`, `SharedArrayBuffer` |
| Startup cost | High (tens of ms and ~30MB+) | High | Lower (a few ms, a few MB) |
| Crash isolation | Full | Full | A crash in a worker is an event, but memory errors can still hurt the process |
| Main use | Run commands, other languages, isolate risky code | Scale an HTTP server across cores | Offload CPU-bound JavaScript |

Remember this one-liner: **processes for isolation and scaling servers, threads for CPU work.**

---

## 3. child_process basics: exec and execFile

```js
import { exec, execFile } from 'node:child_process';
```

### exec: run a shell command, buffer the output

```js
exec('ls -la | wc -l', (err, stdout, stderr) => {
  if (err) {
    console.error('failed:', err.code, stderr);
    return;
  }
  console.log('lines:', stdout.trim());
});
```

`exec` spawns a **shell** (`/bin/sh` or `cmd.exe`), runs your string, buffers all stdout and stderr, and calls back once. Limits:

- Output is limited by `maxBuffer` (1 MiB by default in Node 12 and newer). Exceeding it kills the child and gives `ERR_CHILD_PROCESS_STDIO_MAXBUFFER`.
- Because it uses a shell, **shell injection** is possible if you put user input into the command string:

```js
exec(`convert ${userFile} out.png`);       // DANGEROUS: userFile = "a.png; rm -rf ~"
```

### execFile: no shell, arguments as an array

```js
import { promisify } from 'node:util';
const execFileP = promisify(execFile);

const { stdout } = await execFileP('node', ['-p', '1+1']);
console.log(stdout.trim());                // 2   (verified)
```

`execFile` runs the program directly. Each argument is passed as one literal string, so no shell metacharacters are interpreted. This is the **safe default** for any command that includes variable input.

### Promise form of exec

```js
import { exec } from 'node:child_process';
import { promisify } from 'node:util';
const execP = promisify(exec);

try {
  const { stdout, stderr } = await execP('git rev-parse --short HEAD', { timeout: 5000 });
  console.log(stdout.trim());
} catch (err) {
  // err.code is the exit code, err.killed true if timeout, err.stderr has the text
  console.error(err.code, err.stderr);
}
```

A non-zero exit code makes the promise reject. The error contains `stdout` and `stderr` as properties.

Useful options for both: `cwd`, `env`, `timeout` (ms), `maxBuffer`, `encoding`, `signal` (an `AbortSignal`), `shell`.

---

## 4. spawn and streaming output

`spawn` launches a process and gives you **streams** instead of a buffered string. Use it for long-running processes or large output.

```js
import { spawn } from 'node:child_process';

const child = spawn('ls', ['/nonexistent']);

child.stdout.on('data', (chunk) => process.stdout.write(chunk));
child.stderr.on('data', (chunk) => console.log('err:', chunk.toString().trim()));
child.on('error', (err) => console.error('could not start:', err.code));   // ENOENT if command missing
child.on('close', (code, signal) => console.log('exit code', code, 'signal', signal));
```

Verified: running `ls /nonexistent` produced an error line from stderr and `code 1`.

Important events:

| Event | Fires when |
|---|---|
| `'spawn'` | The process started successfully |
| `'error'` | Could not spawn, could not kill, or messaging failed |
| `'exit'` | The process ended (stdio streams may still hold data) |
| `'close'` | The process ended **and** all stdio streams are closed. Prefer this one |

### Piping between processes

```js
const ls = spawn('ls', ['-la']);
const grep = spawn('grep', ['js']);
ls.stdout.pipe(grep.stdin);
grep.stdout.pipe(process.stdout);
```

### Sending data to the child's stdin

```js
const wc = spawn('wc', ['-c']);
wc.stdout.on('data', (d) => console.log('bytes:', d.toString().trim()));
wc.stdin.write('hello');
wc.stdin.end();                      // closing stdin tells the program the input is done
```

### stdio option

```js
spawn('npm', ['install'], { stdio: 'inherit' });   // child shares your terminal, colours work
spawn('cmd', [], { stdio: ['pipe', 'pipe', 'pipe'] });   // default: you get streams
spawn('cmd', [], { stdio: 'ignore' });             // discard everything
spawn('cmd', [], { stdio: ['ignore', fs.openSync('out.log', 'a'), 'inherit'] });
```

### Detached processes

```js
const child = spawn('node', ['worker.js'], { detached: true, stdio: 'ignore' });
child.unref();                        // parent may exit while the child keeps running
```

### Promise wrapper for spawn

```js
function run(cmd, args, opts) {
  return new Promise((resolve, reject) => {
    const child = spawn(cmd, args, opts);
    let out = '', err = '';
    child.stdout?.on('data', (d) => (out += d));
    child.stderr?.on('data', (d) => (err += d));
    child.on('error', reject);
    child.on('close', (code) =>
      code === 0 ? resolve(out) : reject(Object.assign(new Error(`exit ${code}`), { code, stderr: err })));
  });
}
```

### Using the shell with spawn

`spawn('echo $HOME', { shell: true })` enables shell features (pipes, globbing) but brings back the injection risk. On Windows, `.cmd` and `.bat` files need `shell: true` (since Node 20 this is enforced for security).

---

## 5. Synchronous variants

`execSync`, `execFileSync`, and `spawnSync` block the event loop until the child ends.

```js
import { execSync } from 'node:child_process';
console.log(execSync('echo hi').toString().trim());   // hi (verified)
```

Fine for build scripts and CLIs. **Never** use them inside a server request path, because they freeze every other request. On a non-zero exit code, `execSync` throws; `spawnSync` returns `{ status, stdout, stderr, error }` instead.

```js
import { spawnSync } from 'node:child_process';
const r = spawnSync('node', ['-e', 'process.exit(3)']);
console.log(r.status);    // 3
```

---

## 6. fork and IPC messaging

`fork(modulePath)` is `spawn` specialized for **Node scripts**, and it sets up an **IPC channel** between parent and child so they can exchange JavaScript values.

`parent.mjs`:

```js
import { fork } from 'node:child_process';

const child = fork(new URL('./child.mjs', import.meta.url));

child.on('message', (msg) => {
  console.log('parent got', msg);
  child.send('bye');
});
child.on('exit', (code) => console.log('child exit', code));

child.send({ n: 2 });
```

`child.mjs`:

```js
process.on('message', (msg) => {
  if (msg === 'bye') process.exit(0);
  process.send({ sq: msg.n * msg.n });
});
```

Verified output:

```text
parent got { sq: 4 }
child exit 0
```

Points to know:

- Messages are serialized (JSON by default; `serialization: 'advanced'` uses the structured clone algorithm and supports `Map`, `Set`, `BigInt`, typed arrays, but not functions).
- `process.send` exists only when the process was started with an IPC channel. Check `if (process.send)`.
- `child.connected` and `child.disconnect()` manage the channel. A connected channel keeps the child's event loop alive.
- You can send a **handle** (such as a TCP server or socket) as a second argument: `child.send('server', server)`. Cluster uses this mechanism.
- Each forked process has its own V8 instance and its own memory, so startup is heavier than a thread.

Typical use: run an untrusted or crash-prone task in isolation, run a CPU task with a separate heap and memory limit (`execArgv: ['--max-old-space-size=256']`), or process a job queue.

### Request/response over IPC

```js
function call(child, payload) {
  return new Promise((resolve, reject) => {
    const id = Math.random().toString(36).slice(2);
    const onMsg = (m) => {
      if (m.id !== id) return;
      child.off('message', onMsg);
      m.error ? reject(new Error(m.error)) : resolve(m.result);
    };
    child.on('message', onMsg);
    child.send({ id, payload });
  });
}
```

---

## 7. Options, environment and security

Frequently used options:

| Option | Meaning |
|---|---|
| `cwd` | Working directory |
| `env` | Environment variables. Default is `process.env`. Pass `{ ...process.env, FOO: '1' }` to add |
| `timeout` | Kill after N ms |
| `signal` | Abort with an `AbortController` |
| `killSignal` | Signal sent on timeout (default `SIGTERM`) |
| `uid`, `gid` | Run as another user (POSIX) |
| `argv0`, `execArgv` | Control child process arguments |
| `windowsHide` | Hide console window on Windows |

Security checklist:

1. Prefer `execFile` or `spawn` with an **argument array**. Never concatenate user input into a shell string.
2. If you must use a shell, validate input against a strict allow-list.
3. Do not pass secrets via command line arguments, because other users can see them with `ps`. Use environment variables or stdin.
4. Pass a minimal `env` to untrusted children rather than all of `process.env`.
5. Limit resources: `timeout`, `maxBuffer`, and for forked Node children `--max-old-space-size`.
6. With `--permission` (see the security note), spawning child processes is denied unless `--allow-child-process` is passed.

Abort using a signal:

```js
const ac = new AbortController();
const child = spawn('sleep', ['10'], { signal: ac.signal });
child.on('error', (e) => console.log(e.name));   // AbortError
setTimeout(() => ac.abort(), 100);
```

---

## 8. Killing, signals and cleanup

```js
child.kill();            // SIGTERM (polite: process can clean up)
child.kill('SIGKILL');   // cannot be caught: immediate
console.log(child.killed, child.signalCode, child.exitCode, child.pid);
```

`child.killed` only says a signal was **sent**, not that the child died. Wait for `'exit'`.

Cleanup rule: if the parent dies, children may be orphaned. Forward termination:

```js
const children = new Set();
function track(child) {
  children.add(child);
  child.on('exit', () => children.delete(child));
  return child;
}
for (const sig of ['SIGINT', 'SIGTERM']) {
  process.on(sig, () => {
    for (const c of children) c.kill('SIGTERM');
    process.exit(0);
  });
}
```

For a shell command that starts further processes, killing the shell does not kill the grandchildren. Start the child in its own process group with `detached: true` and kill the group using a negative pid: `process.kill(-child.pid)` (POSIX).

Exit codes: `exit` gives `(code, signal)`. If a signal ended the process, `code` is `null`.

---

## 9. The cluster module

Cluster runs several copies of **the same Node server**, one **primary** process and N **workers**, all sharing the same listening port. The primary distributes incoming connections.

```js
import cluster from 'node:cluster';
import http from 'node:http';
import os from 'node:os';

if (cluster.isPrimary) {
  const n = os.availableParallelism();
  console.log(`primary ${process.pid} starting ${n} workers`);
  for (let i = 0; i < n; i++) cluster.fork();

  cluster.on('exit', (worker, code, signal) => {
    console.log(`worker ${worker.process.pid} died (${signal ?? code}), restarting`);
    cluster.fork();
  });
} else {
  http.createServer((req, res) => {
    res.end(`handled by ${process.pid}\n`);
  }).listen(3000);
  console.log(`worker ${process.pid} listening`);
}
```

How it works:

1. `cluster.fork()` calls `child_process.fork()` on the same script. In the child `cluster.isPrimary` is false (`isMaster` is the old name).
2. When a worker calls `listen(3000)`, the request is forwarded to the primary, which owns the actual socket.
3. On Linux and macOS the default scheduling is **round robin** (`cluster.schedulingPolicy = cluster.SCHED_RR`): the primary accepts connections and hands them to workers in turn. On Windows the OS distributes them.

A verified small run (one worker, listening on a random port) showed: primary starts, the worker sends `listening` over IPC, the primary kills it, and the exit signal is `SIGTERM`.

Facts:

- Workers do **not share memory**. A variable such as an in-memory cache or session store differs in each worker. Use Redis or a database for shared state.
- Workers can message the primary with `process.send()` and the primary replies with `worker.send()`. Broadcast by looping over `cluster.workers`.
- Scaling is roughly linear for CPU-bound and mixed workloads until you reach the core count.
- WebSockets need sticky sessions (the same client must hit the same worker) unless state is shared. Behind nginx use `ip_hash` or a sticky cookie.
- `cluster.setupPrimary({ exec, args, silent })` customizes the worker script.

---

## 10. Cluster in practice: restarts and zero downtime

### Restart crashed workers, with a throttle

```js
const restarts = [];
cluster.on('exit', (worker, code, signal) => {
  if (worker.exitedAfterDisconnect) return;           // intentional shutdown
  const now = Date.now();
  restarts.push(now);
  while (restarts.length && now - restarts[0] > 60_000) restarts.shift();
  if (restarts.length > 10) {
    console.error('crash loop, giving up');
    process.exit(1);
  }
  cluster.fork();
});
```

`worker.exitedAfterDisconnect` is true when the worker left because of `worker.disconnect()` or `worker.kill()` initiated by the primary.

### Rolling restart (zero downtime reload)

On `SIGUSR2`, replace workers one at a time:

```js
process.on('SIGUSR2', async () => {
  for (const worker of Object.values(cluster.workers)) {
    const replacement = cluster.fork();
    await new Promise((r) => replacement.once('listening', r));   // new one is ready
    worker.disconnect();                                          // old one stops accepting, finishes requests
    await new Promise((r) => worker.once('exit', r));
  }
});
```

Inside each worker, handle `disconnect` and shut down gracefully:

```js
// worker code
process.on('SIGTERM', () => server.close(() => process.exit(0)));
```

### Cluster versus pm2 versus containers

- **pm2** offers `pm2 start app.js -i max` which uses the cluster module for you, plus restarts, logs, and reload. 
- **Containers** often skip cluster: run one Node process per container and let Kubernetes or Docker Swarm scale replicas. This gives better isolation and resource limits, and is the modern default.
- Use cluster when you deploy to a plain VM or bare metal and want all cores.

---

## 11. worker_threads basics

`node:worker_threads` runs JavaScript in a **separate thread** with its own V8 isolate, its own event loop, and its own heap. This is the right tool to keep the main loop free while doing CPU work.

```js
// main.mjs
import { Worker } from 'node:worker_threads';

function fib(n) {
  return new Promise((resolve, reject) => {
    const worker = new Worker(new URL('./fib-worker.mjs', import.meta.url), { workerData: { n } });
    worker.once('message', resolve);
    worker.once('error', reject);
    worker.once('exit', (code) => {
      if (code !== 0) reject(new Error(`worker exited with ${code}`));
    });
  });
}

console.log(await fib(40));
```

```js
// fib-worker.mjs
import { parentPort, workerData } from 'node:worker_threads';

const fib = (n) => (n < 2 ? n : fib(n - 1) + fib(n - 2));
parentPort.postMessage(fib(workerData.n));
```

Key API:

| Item | Where | Meaning |
|---|---|---|
| `new Worker(file, { workerData })` | main | Start a worker with initial data (cloned) |
| `isMainThread` | both | True in the main thread |
| `parentPort` | worker | Channel to the parent: `postMessage`, `on('message')` |
| `workerData` | worker | The data passed at start |
| `threadId` | both | Numeric id |
| `worker.terminate()` | main | Stop the worker (returns a promise) |
| `worker.postMessage(x)` | main | Send a message |
| `resourceLimits` | option | `{ maxOldGenerationSizeMb, maxYoungGenerationSizeMb, stackSizeMb }` |

Events on a `Worker`: `'online'`, `'message'`, `'messageerror'`, `'error'` (uncaught exception in worker), `'exit'`.

A single-file variant keeps everything in one script:

```js
import { Worker, isMainThread, parentPort, workerData } from 'node:worker_threads';

if (isMainThread) {
  const w = new Worker(new URL(import.meta.url), { workerData: 21 });
  w.on('message', (m) => console.log('result', m));      // result 42
} else {
  parentPort.postMessage(workerData * 2);
}
```

Evaluating inline code is possible with `new Worker('...code...', { eval: true })`.

Workers share the process, so `process.exit()` inside a worker ends only the worker thread. Environment variables are copied by default (`env: SHARE_ENV` shares them).

Thread cost: each worker takes a few milliseconds and roughly 5 to 10 MB to start, far lighter than a process, but not free. Reuse workers in a pool for repeated tasks.

---

## 12. Passing data: copy, transfer and share

There are three ways to move data between threads.

### 1. Copy (structured clone), the default

`postMessage(value)` clones the value using the structured clone algorithm. Supports objects, arrays, `Map`, `Set`, `Date`, typed arrays, `BigInt`, errors. It does **not** support functions, class instances' methods (they come out as plain objects), or symbols. Copying a large object costs time and doubles memory.

```js
worker.postMessage({ items: bigArray });   // cloned
```

### 2. Transfer (zero copy move)

`ArrayBuffer` (and `MessagePort`, streams, etc.) can be **transferred**: ownership moves to the receiver, and the sender's view becomes empty (detached).

```js
const buf = new ArrayBuffer(1024 * 1024 * 50);   // 50 MB
worker.postMessage({ buf }, [buf]);
console.log(buf.byteLength);                       // 0, detached in the sender
```

Use it for large binary data such as images and audio.

### 3. Share (SharedArrayBuffer)

The same memory is visible from both threads, nothing is copied (next section).

### MessageChannel

You can create direct channels between two workers, avoiding the main thread as a middleman:

```js
import { MessageChannel } from 'node:worker_threads';
const { port1, port2 } = new MessageChannel();
workerA.postMessage({ port: port1 }, [port1]);
workerB.postMessage({ port: port2 }, [port2]);
```

### Other helpers

- `structuredClone(obj)` is available globally and uses the same algorithm.
- `BroadcastChannel` sends a message to every thread with the same channel name.
- `receiveMessageOnPort(port)` reads one message synchronously.
- `markAsUntransferable(buf)` keeps a buffer from being detached (Node's `Buffer` pool relies on this).
- Worker `stdout` is piped to the parent asynchronously. `console.log` in workers may appear a little later than in the main thread.

---

## 13. SharedArrayBuffer and Atomics

A `SharedArrayBuffer` is raw memory seen by several threads. Wrap it in a typed array to use it.

```js
import { Worker, isMainThread, workerData } from 'node:worker_threads';

if (isMainThread) {
  const sab = new SharedArrayBuffer(4);
  const counter = new Int32Array(sab);

  const workers = Array.from({ length: 4 }, () =>
    new Worker(new URL(import.meta.url), { workerData: { sab } }));
  await Promise.all(workers.map((w) => new Promise((r) => w.on('exit', r))));

  console.log('counter', Atomics.load(counter, 0));   // 4000
} else {
  const counter = new Int32Array(workerData.sab);
  for (let i = 0; i < 1000; i++) Atomics.add(counter, 0, 1);
}
```

This was run and printed `counter 4000`. Had the workers used `counter[0]++`, the result would be unpredictable and lower than 4000, because `++` is read, add, write: a **race condition**. `Atomics` operations are indivisible.

Atomics API:

| Function | Purpose |
|---|---|
| `Atomics.add/sub/and/or/xor(ta, i, v)` | Atomic read-modify-write, returns old value |
| `Atomics.load/store(ta, i, v)` | Atomic read and write |
| `Atomics.exchange(ta, i, v)` | Swap |
| `Atomics.compareExchange(ta, i, expected, v)` | Compare and swap, the building block of locks |
| `Atomics.wait(ta, i, v, timeout)` | Block the thread until notified (not allowed on the main thread in browsers; allowed in Node's main thread but it freezes the loop) |
| `Atomics.waitAsync(...)` | Non-blocking wait that returns a promise |
| `Atomics.notify(ta, i, count)` | Wake waiters |

### A simple mutex

```js
const LOCKED = 1, UNLOCKED = 0;
function lock(ia, i) {
  while (Atomics.compareExchange(ia, i, UNLOCKED, LOCKED) !== UNLOCKED) {
    Atomics.wait(ia, i, LOCKED);       // sleep while locked
  }
}
function unlock(ia, i) {
  Atomics.store(ia, i, UNLOCKED);
  Atomics.notify(ia, i, 1);
}
```

Cautions:

- Shared memory is hard. Prefer message passing unless profiling proves copying is your bottleneck.
- Only numbers in typed arrays can be shared. To share structured data, you must define your own binary layout (or use libraries).
- Without atomics you get data races, torn reads on larger values, and stale caches.
- Deadlocks are possible with locks. Always unlock in a `finally`.

---

## 14. Worker pools

Creating a worker per task wastes startup time. A **pool** keeps N workers alive and queues tasks. In production use `piscina`, which is the standard library for this:

```js
import Piscina from 'piscina';

const pool = new Piscina({
  filename: new URL('./task.mjs', import.meta.url).href,
  maxThreads: 4,
});

const results = await Promise.all([1, 2, 3, 4, 5].map((n) => pool.run({ n })));
```

```js
// task.mjs
export default ({ n }) => {
  let s = 0;
  for (let i = 0; i < 1e8; i++) s += i % (n + 1);
  return s;
};
```

A hand written minimal pool shows the idea:

```js
import { Worker } from 'node:worker_threads';
import os from 'node:os';

export class Pool {
  constructor(file, size = os.availableParallelism()) {
    this.idle = [];
    this.queue = [];
    for (let i = 0; i < size; i++) this.idle.push(this.#spawn(file));
    this.file = file;
  }
  #spawn(file) {
    const w = new Worker(file);
    w.on('error', (err) => w.job?.reject(err));
    return w;
  }
  run(data) {
    return new Promise((resolve, reject) => {
      this.queue.push({ data, resolve, reject });
      this.#next();
    });
  }
  #next() {
    if (!this.idle.length || !this.queue.length) return;
    const worker = this.idle.pop();
    const job = this.queue.shift();
    worker.job = job;
    const done = () => { worker.off('message', onMsg); worker.job = null; this.idle.push(worker); this.#next(); };
    const onMsg = (result) => { job.resolve(result); done(); };
    worker.once('message', onMsg);
    worker.postMessage(job.data);
  }
  async close() { await Promise.all([...this.idle].map((w) => w.terminate())); }
}
```

Sizing: for CPU-bound tasks use about the number of cores (`os.availableParallelism()`); more threads only add context switching. Use a **bounded queue** and return 503 when it is full, to avoid unbounded memory.

---

## 15. The libuv thread pool

Even without `worker_threads`, Node already uses threads **internally**. libuv keeps a pool of **4 threads** by default to run work that has no non-blocking OS API:

- File system operations (`fs.readFile`, `fs.stat`, ...)
- DNS lookups using `dns.lookup` (which calls `getaddrinfo`)
- `crypto`: `pbkdf2`, `scrypt`, `randomBytes`, `randomFill`
- `zlib` compression

Network I/O (sockets) does **not** use it; it uses the OS event notification system (epoll, kqueue, IOCP).

Size it with an environment variable, which must be set **before** the first use of the pool:

```bash
UV_THREADPOOL_SIZE=16 node app.js      # max 1024
```

Setting `process.env.UV_THREADPOOL_SIZE` inside the script works only if done before anything uses the pool, so the environment variable on the command line is safer.

Demonstration idea: start 8 `crypto.pbkdf2` calls at once. With the default size of 4, they finish in two waves (roughly 4 finish together, then the next 4). With a pool of 8 they finish together, assuming enough cores.

```js
import crypto from 'node:crypto';
const start = Date.now();
for (let i = 0; i < 8; i++) {
  crypto.pbkdf2('pw', 'salt', 300_000, 64, 'sha512', () => {
    console.log(`#${i} done after ${Date.now() - start}ms`);
  });
}
```

Consequences:

- Many slow `fs` calls and `crypto` calls compete for 4 threads, and a slow DNS lookup can delay file reads. If throughput stalls though CPU is idle, suspect a saturated pool.
- Raising it above the core count helps for I/O blocked work (slow disks, DNS) but not for pure CPU work.
- This pool runs **native** code only. Your JavaScript never runs in it. For JavaScript CPU work, use `worker_threads`.

---

## 16. When to use which

Decision guide:

| Situation | Use |
|---|---|
| Run a CLI tool (`ffmpeg`, `git`, `python`) | `child_process.spawn` or `execFile` |
| Quick shell one-liner in a script | `execSync` (scripts only) |
| Run untrusted or crash-prone code, isolate memory | `child_process.fork` |
| Use all CPU cores for an HTTP server | `cluster`, pm2 `-i max`, or container replicas |
| CPU-heavy JavaScript (image, parsing, compression, ML inference) inside a server | `worker_threads` (with a pool) |
| Share big numeric data between threads without copying | `SharedArrayBuffer` + `Atomics` |
| I/O only (database, HTTP calls, files) | Nothing extra. The event loop is enough |
| Hashing passwords (`scrypt`, `bcrypt`) | Async API (uses libuv pool); raise `UV_THREADPOOL_SIZE` if busy |
| Scheduled jobs and heavy background work | A queue (BullMQ, SQS) with separate worker processes |

Questions to ask:

1. Is the work **I/O bound** or **CPU bound**? If I/O bound, do nothing special.
2. Does it need **isolation** (security, memory, different language)? Use a process.
3. Does it need **shared state** or fast data exchange? Use threads.
4. Do you simply need **more throughput** of an HTTP server? Run more processes.

They compose: a cluster of 4 processes, each with a worker pool of 2 threads, is valid, but watch the total thread count versus cores.

---

## 17. Common mistakes

1. Using `exec` with user input (shell injection). Use `execFile` or `spawn` with an array.
2. Using `execSync` in request handlers. It blocks the loop.
3. Forgetting `'error'` on a `spawn` (missing binary gives `ENOENT` and crashes).
4. Ignoring stdout when using `spawn` with piped stdio: if you never read it, the child can block when the pipe fills.
5. Expecting cluster workers to share memory or in-process caches.
6. Creating a new `Worker` per request instead of using a pool.
7. Using `counter++` on shared memory instead of `Atomics`.
8. Sending huge objects with `postMessage` instead of transferring buffers.
9. Believing `worker_threads` speeds up I/O. It does not; use it for CPU work.
10. Setting `UV_THREADPOOL_SIZE` too late (after the pool started) or to a huge value.
11. Not terminating children on parent shutdown, leaving orphans.

---

## Quick Cheat Sheet

```js
// Run a command
const { stdout } = await promisify(execFile)('git', ['status', '--short']);
spawn(cmd, args, { stdio: 'inherit' });         // stream live
fork('./child.js'); child.send(x); process.on('message', ...)

// Cluster
if (cluster.isPrimary) { for (...) cluster.fork(); cluster.on('exit', () => cluster.fork()); }
else { http.createServer(handler).listen(3000); }

// Worker thread
const w = new Worker(file, { workerData });
w.on('message', ...); w.on('error', ...); w.on('exit', ...);
parentPort.postMessage(result);
postMessage(data, [arrayBuffer]);               // transfer
Atomics.add(new Int32Array(sab), 0, 1);         // shared counter
```

| Tool | Best for |
|---|---|
| `exec` | Short shell commands, small output (trusted input only) |
| `execFile` | Safe command with arguments |
| `spawn` | Streaming, long-running, large output |
| `fork` | Node child with IPC |
| `cluster` | Multi-core HTTP server |
| `worker_threads` | CPU-bound JavaScript |
| libuv pool | Automatic for fs, dns.lookup, crypto, zlib. Size with `UV_THREADPOOL_SIZE` |

---

## Practice Questions

**1. Why is `exec` with user input dangerous, and what is the safer alternative?**

<details>
<summary>Answer</summary>

`exec` runs the string through a shell, so metacharacters such as `;`, `&&`, and backticks in user input run extra commands. Use `execFile` or `spawn` with an argument array, which passes each argument literally with no shell.
</details>

**2. What is the difference between the `'exit'` and `'close'` events of a child process?**

<details>
<summary>Answer</summary>

`'exit'` fires when the process ends, but its stdio streams may still contain unread data. `'close'` fires after the process ended and all its stdio streams are closed, so all output has been received. Prefer `'close'` when you collect output.
</details>

**3. How do forked processes communicate, and what are the limits of the messages?**

<details>
<summary>Answer</summary>

Through an IPC channel: `child.send(msg)` and `process.on('message')`, and the reverse with `process.send`. Messages are serialized (JSON by default or structured clone with `serialization: 'advanced'`), so functions cannot be sent.
</details>

**4. How does cluster let several workers listen on the same port?**

<details>
<summary>Answer</summary>

The primary owns the listening socket. A worker's `listen()` call is forwarded to the primary over IPC. The primary accepts connections and distributes them to workers (round robin on Linux and macOS) by passing handles.
</details>

**5. Why can in-memory sessions break in a clustered app?**

<details>
<summary>Answer</summary>

Each worker is a separate process with its own memory. A session created in worker A does not exist in worker B, so later requests routed elsewhere fail. Use shared stores such as Redis or a database, or sticky sessions as a workaround.
</details>

**6. When would you choose worker_threads over child_process?**

<details>
<summary>Answer</summary>

For CPU-bound JavaScript inside one application where you want low startup cost, fast message passing, transferable buffers, or shared memory. Use child processes for running other programs or when you need stronger isolation.
</details>

**7. Explain the three ways of moving data between threads.**

<details>
<summary>Answer</summary>

Copy via structured clone (default `postMessage`), transfer of an `ArrayBuffer` or port (zero copy, the sender loses access), and sharing a `SharedArrayBuffer` (same memory in both threads, requiring `Atomics` for safe concurrent access).
</details>

**8. Why does four workers each doing `counter[0]++` 1000 times on shared memory not reach 4000?**

<details>
<summary>Answer</summary>

`++` is three steps (read, add, write), and threads interleave them, so updates are lost (a race condition). `Atomics.add` performs the operation indivisibly and yields exactly 4000.
</details>

**9. What is the libuv thread pool, what uses it, and how do you change its size?**

<details>
<summary>Answer</summary>

A pool of 4 native threads by default that runs blocking work: most `fs` operations, `dns.lookup`, `crypto` functions such as `pbkdf2` and `scrypt`, and `zlib`. Set `UV_THREADPOOL_SIZE` (up to 1024) in the environment before Node starts. Sockets do not use it, and your JavaScript does not run in it.
</details>

**10. Why use a worker pool instead of creating a Worker per task, and how large should it be for CPU work?**

<details>
<summary>Answer</summary>

Starting a worker costs time and memory (a new isolate), so creating one per task adds latency and can exhaust memory. A pool reuses workers and queues tasks. For CPU-bound work use about `os.availableParallelism()` threads; more only adds context switching.
</details>
