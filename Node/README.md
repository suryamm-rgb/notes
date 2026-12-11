# Node.js Learning Roadmap

### Concepts explained step by step, from the basics to advanced

---

## How to Use This Folder

Each note covers one concept and follows the same layout: a table of contents, numbered sections that move from the basic idea to the finer details, a quick cheat sheet, and 10 practice questions with answers hidden in collapsible blocks. Read the notes in order the first time; later, jump to whichever topic you need.

Code samples target **Node.js 22 LTS**.

---

## Stage 1: Foundations

Get Node running and understand how code is organized and configured.

| # | Note | What you learn |
| --- | --- | --- |
| 00 | [Introduction and Setup](./00-node-introduction-and-setup.md) | What Node.js is, V8 and libuv, runtime vs browser, nvm and LTS versions, the REPL, running scripts, watch mode, project init |
| 01 | [Modules](./01-node-modules.md) | CommonJS vs ES modules, `package.json` type, interop, `node:` prefix, resolution, caching, circular dependencies, dynamic import, `import.meta` |
| 02 | [npm and Package Management](./02-node-npm-and-package-management.md) | `package.json` fields, semver, dependency types, scripts, npx, lockfiles, `npm ci`, workspaces, audit, publishing, pnpm and Yarn |
| 03 | [Process and Environment](./03-node-process-and-environment.md) | The `process` object, argv, environment variables, `.env` and `--env-file`, exit codes, signals, stdio, `__dirname`, memory and timing |

## Stage 2: Core Built-in APIs

The standard library you will use in almost every project.

| # | Note | What you learn |
| --- | --- | --- |
| 04 | [File System](./04-node-file-system.md) | Reading, writing and watching files and directories with callbacks, promises and sync APIs |
| 05 | [Path, OS, URL and Util](./05-node-path-os-url-and-util.md) | Portable path handling, system information, URL parsing, and handy `util` helpers such as `promisify` and `parseArgs` |

## Stage 3: Asynchronous Node

How Node handles concurrency, and the tools for writing async code well.

| # | Note | What you learn |
| --- | --- | --- |
| 06 | [The Event Loop](./06-node-event-loop.md) | Event loop phases, microtasks, timers, `nextTick`, `setImmediate`, and how to avoid blocking |
| 07 | [Async Patterns](./07-node-async-patterns.md) | Callbacks, promises, `async/await`, concurrency control, cancellation and common pitfalls |
| 08 | [Events and EventEmitter](./08-node-events-eventemitter.md) | The observer pattern in Node, emitting and handling events, error events, memory leak warnings |
| 09 | [Buffers and Streams](./09-node-buffers-and-streams.md) | Binary data, readable, writable and transform streams, piping and backpressure |

## Stage 4: Building Network Programs

Putting the core APIs to work and making them robust.

| # | Note | What you learn |
| --- | --- | --- |
| 10 | [HTTP Module](./10-node-http-module.md) | Building servers and clients with the built-in `http` module, routing by hand, headers and bodies |
| 11 | [Error Handling and Debugging](./11-node-error-handling-and-debugging.md) | Error types, operational vs programmer errors, async error flow, the inspector, logging and diagnostics |

## Stage 5: Scaling and Parallelism

Using more than one core and more than one process.

| # | Note | What you learn |
| --- | --- | --- |
| 12 | [Child Process, Cluster and Worker Threads](./12-node-child-process-cluster-and-worker-threads.md) | Spawning programs, scaling across CPU cores, and offloading CPU-heavy work |

## Stage 6: Quality and Production

Securing, verifying, tuning and shipping your applications.

| # | Note | What you learn |
| --- | --- | --- |
| 13 | [Crypto and Security](./13-node-crypto-and-security.md) | Hashing, encryption, random values, password storage and secure coding practices |
| 14 | [Testing](./14-node-testing.md) | The built-in test runner, assertions, mocking, coverage and testing strategies |
| 15 | [Performance and Profiling](./15-node-performance-and-profiling.md) | Measuring, CPU and heap profiling, finding bottlenecks and memory leaks |
| 16 | [Deployment and Production](./16-node-deployment-and-production.md) | Configuration, containers, process managers, logging, health checks and graceful shutdown |

---

## Suggested Learning Path

1. **Week 1**: Notes 00 to 03. Install Node with nvm, write small scripts, organize them into modules, manage dependencies and read configuration from the environment.
2. **Week 2**: Notes 04 and 05. Build a small CLI that reads and writes files and handles paths portably.
3. **Week 3**: Notes 06 to 09. Understand how Node stays non-blocking; practice async code, events and streams.
4. **Week 4**: Notes 10 and 11. Build a plain HTTP server and learn to debug it.
5. **Week 5 and beyond**: Notes 12 to 16. Scale, secure, test, profile and deploy your application.

---

## What Comes Next

Writing HTTP servers by hand teaches you what happens under the hood, but real projects use a framework. The next step is the **Express** folder: [`../Express`](../Express). It builds on everything here: modules, npm, environment configuration, the HTTP module, async patterns and error handling.
