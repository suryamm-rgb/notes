# Express Logging and Monitoring

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Observability Matters](#1-why-observability-matters)
2. [console.log and Why It Is Not Enough](#2-consolelog-and-why-it-is-not-enough)
3. [HTTP Request Logging with morgan](#3-http-request-logging-with-morgan)
4. [Log Levels](#4-log-levels)
5. [Structured Logging with pino](#5-structured-logging-with-pino)
6. [Logging with winston](#6-logging-with-winston)
7. [Request IDs and Correlation](#7-request-ids-and-correlation)
8. [Structured Log Design and Redaction](#8-structured-log-design-and-redaction)
9. [Where Logs Go: Shipping and Aggregation](#9-where-logs-go-shipping-and-aggregation)
10. [Health Checks](#10-health-checks)
11. [Metrics with Prometheus](#11-metrics-with-prometheus)
12. [Distributed Tracing with OpenTelemetry](#12-distributed-tracing-with-opentelemetry)
13. [Error Tracking with Sentry](#13-error-tracking-with-sentry)
14. [Alerting and Dashboards](#14-alerting-and-dashboards)
15. [Putting It Together: Observability Setup](#15-putting-it-together-observability-setup)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. Why Observability Matters

When your API is running in production you cannot attach a debugger. You learn what is happening only from signals the app emits. The three classic pillars:

| Pillar | Question it answers | Example |
|---|---|---|
| **Logs** | What happened, in detail? | "User 42 failed login from 1.2.3.4" |
| **Metrics** | How is the system behaving, in numbers over time? | requests per second, p95 latency, error rate |
| **Traces** | Where did this one request spend its time across services? | API -> auth service -> DB -> payment provider |

Plus two operational pieces:

- **Health checks** so orchestrators (Kubernetes, ECS, load balancers) know when to route traffic or restart.
- **Error tracking** (Sentry) which groups exceptions, attaches context and notifies the team.

Monitoring tells you **that** something is wrong (alerts on metrics). Observability lets you ask **why** (logs and traces with rich context).

---

## 2. console.log and Why It Is Not Enough

```js
app.get('/users/:id', async (req, res) => {
  console.log('fetching user', req.params.id);
  // ...
});
```

Problems:

- **Unstructured**: plain strings are hard to search and aggregate.
- **No levels**: cannot turn off debug noise in production, or raise detail temporarily.
- **Synchronous in some environments**: `console.log` to a pipe/TTY can block the event loop under heavy output. (On POSIX with pipes it is async, on files and TTYs synchronous.)
- **No context**: no timestamp, request id, user id, host.
- **No transport control**: cannot send to files, remote systems, or multiple destinations.
- **Easy to leak secrets**: logging a whole `req.body` can write passwords.

Production apps use a logging library that emits **one JSON object per line** to stdout; the platform collects it (12-factor: logs are an event stream, the app does not manage log files).

```
{"level":30,"time":1765432100123,"pid":4182,"hostname":"api-1","reqId":"a1b2","msg":"user fetched","userId":42}
```

---

## 3. HTTP Request Logging with morgan

morgan is Express middleware that logs one line per HTTP request (method, URL, status, time).

```bash
npm install morgan
```

### 3.1 Predefined formats

```js
import express from 'express';
import morgan from 'morgan';

const app = express();

app.use(morgan('dev'));       // colourful concise output for development
// app.use(morgan('combined')); // Apache combined log format (production style)
// app.use(morgan('tiny'));

app.get('/', (req, res) => res.send('hi'));
app.listen(3000);
```

Output with `dev`:

```
GET / 200 3.215 ms - 2
POST /api/users 201 12.884 ms - 87
GET /api/users/999 404 2.101 ms - 31
```

Output with `combined`:

```
::1 - - [11/Dec/2026:10:15:32 +0000] "GET /api/users HTTP/1.1" 200 1523 "-" "curl/8.7.1"
```

| Format | Use |
|---|---|
| `dev` | Local development, status colour coded |
| `tiny` | Minimal |
| `common` / `combined` | Standard Apache-compatible logs |
| `short` | Includes remote address and HTTP version |

### 3.2 Custom tokens and formats

```js
morgan.token('id', (req) => req.id);
morgan.token('user', (req) => req.user?.id ?? 'anon');

app.use(morgan(':id :method :url :status :response-time ms - :res[content-length] user=:user'));
// 7f3a... GET /api/users 200 8.4 ms - 1523 user=42
```

Built-in tokens: `:method`, `:url`, `:status`, `:response-time`, `:remote-addr`, `:user-agent`, `:referrer`, `:req[header]`, `:res[header]`, `:date[iso]`, `:http-version`.

### 3.3 JSON output

```js
app.use(morgan((tokens, req, res) => JSON.stringify({
  time: tokens.date(req, res, 'iso'),
  method: tokens.method(req, res),
  url: tokens.url(req, res),
  status: Number(tokens.status(req, res)),
  responseTimeMs: Number(tokens['response-time'](req, res)),
  contentLength: tokens.res(req, res, 'content-length'),
  ip: req.ip,
  requestId: req.id,
})));
```

### 3.4 Options: skip and stream

```js
import fs from 'node:fs';
import path from 'node:path';

// Log only errors
app.use(morgan('combined', { skip: (req, res) => res.statusCode < 400 }));

// Do not log health checks (noise)
app.use(morgan('combined', { skip: (req) => req.path === '/healthz' }));

// Write to a file (prefer stdout in containers)
const stream = fs.createWriteStream(path.join(import.meta.dirname, 'access.log'), { flags: 'a' });
app.use(morgan('combined', { stream }));

// Send into your structured logger (see sections 5 and 6)
app.use(morgan('combined', { stream: { write: (msg) => logger.info(msg.trim()) } }));
```

For file rotation use `rotating-file-stream`, or better, rotate outside the app with `logrotate`/the platform.

### 3.5 Placement

Place morgan **early** (before routes) so it sees every request. Because it hooks `res.on('finish')`, status and timing are accurate even for later errors. With reverse proxies, `app.set('trust proxy', 1)` so `req.ip` and `:remote-addr` are the real client.

morgan is good for access logs. For application logs and structured request logging with context, `pino-http` (next sections) is generally better.

---

## 4. Log Levels

Levels let you filter by importance, and change verbosity without code changes.

| Level | pino number | When to use |
|---|---|---|
| `fatal` | 60 | App cannot continue; process is about to exit |
| `error` | 50 | An operation failed; needs attention (unhandled exceptions, failed payments) |
| `warn` | 40 | Unexpected but handled (retries, deprecated usage, 4xx spikes) |
| `info` | 30 | Normal significant events (server started, request completed, job finished) |
| `debug` | 20 | Detailed diagnostics for developers |
| `trace` | 10 | Very verbose (every function call, payloads) |

winston (npm levels) is: `error`, `warn`, `info`, `http`, `verbose`, `debug`, `silly` (lowest number is most severe).

Guidelines:

- Set the level via an environment variable: `LOG_LEVEL=info` in production, `debug` in development, `silent` in tests.
- A logger set to `info` emits info, warn, error, fatal and ignores debug and trace.
- Log **errors once**, at the place where you handle them, not at every layer they pass through.
- A 404 for a missing resource is typically `info`/`warn`, not `error`. A 5xx is `error`.
- Do not use `error` for normal validation failures. It triggers alerts.
- Avoid logging inside tight loops, and avoid expensive argument construction when the level is disabled: use `logger.isLevelEnabled('debug')`.

---

## 5. Structured Logging with pino

pino is the fastest popular Node logger. It writes newline-delimited JSON with minimal overhead and does heavy lifting (pretty printing, transport) off the main thread.

```bash
npm install pino pino-http
npm install -D pino-pretty
```

### 5.1 Basic logger

```js
// src/logger.js
import pino from 'pino';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  base: { service: 'orders-api', env: process.env.NODE_ENV }, // fields on every line
  timestamp: pino.stdTimeFunctions.isoTime,
  formatters: {
    level: (label) => ({ level: label }),    // "level":"info" instead of 30
  },
  redact: {
    paths: ['req.headers.authorization', 'req.headers.cookie', '*.password', '*.token'],
    censor: '[REDACTED]',
  },
});
```

Usage: **first argument is an object of fields, second is the message**.

```js
logger.info('server started');
logger.info({ port: 3000 }, 'server started');
logger.error({ err, orderId: 17 }, 'payment failed');
logger.debug({ query }, 'running query');
```

Output:

```
{"level":"info","time":"2026-12-11T10:15:32.123Z","service":"orders-api","env":"production","port":3000,"msg":"server started"}
{"level":"error","time":"2026-12-11T10:15:33.001Z","service":"orders-api","err":{"type":"Error","message":"card declined","stack":"Error: card declined\n    at ..."},"orderId":17,"msg":"payment failed"}
```

Pass the error under the key `err` so pino's serializer prints `type`, `message` and `stack`.

### 5.2 Pretty output in development only

```js
export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  ...(process.env.NODE_ENV !== 'production' && {
    transport: { target: 'pino-pretty', options: { colorize: true, translateTime: 'SYS:HH:MM:ss' } },
  }),
});
```

Output:

```
[10:15:32] INFO (4182): server started
    port: 3000
```

Never use pino-pretty in production, since the JSON is for machines.

### 5.3 Child loggers (context)

```js
const orderLogger = logger.child({ orderId: 17, userId: 42 });
orderLogger.info('order created');     // includes orderId and userId automatically
orderLogger.warn({ attempt: 2 }, 'payment retry');
```

### 5.4 pino-http: request logging with context

```js
import express from 'express';
import pinoHttp from 'pino-http';
import { randomUUID } from 'node:crypto';
import { logger } from './logger.js';

const app = express();

app.use(pinoHttp({
  logger,
  genReqId: (req, res) => {
    const id = req.headers['x-request-id'] ?? randomUUID();
    res.setHeader('X-Request-Id', id);
    return id;
  },
  customLogLevel: (req, res, err) => {
    if (err || res.statusCode >= 500) return 'error';
    if (res.statusCode >= 400) return 'warn';
    return 'info';
  },
  customSuccessMessage: (req, res) => `${req.method} ${req.url} ${res.statusCode}`,
  autoLogging: { ignore: (req) => req.url === '/healthz' },
  serializers: {
    req: (req) => ({ id: req.id, method: req.method, url: req.url, remoteAddress: req.remoteAddress }),
    res: (res) => ({ statusCode: res.statusCode }),
  },
}));

app.get('/orders/:id', async (req, res) => {
  req.log.info({ orderId: req.params.id }, 'loading order'); // req.log is a child logger with reqId
  res.json({ id: req.params.id });
});
```

Output for one request:

```
{"level":"info","time":"...","reqId":"3f0c...","orderId":"17","msg":"loading order"}
{"level":"info","time":"...","reqId":"3f0c...","req":{"id":"3f0c...","method":"GET","url":"/orders/17"},"res":{"statusCode":200},"responseTime":4,"msg":"GET /orders/17 200"}
```

Everything logged through `req.log` automatically carries the request id.

### 5.5 Logging errors in the error handler

```js
app.use((err, req, res, next) => {
  const status = err.status ?? 500;
  if (status >= 500) req.log.error({ err }, 'unhandled error');
  else req.log.warn({ err: { message: err.message, code: err.code } }, 'request rejected');

  if (res.headersSent) return next(err);
  res.status(status).json({ error: status >= 500 ? 'Internal Server Error' : err.message, requestId: req.id });
});
```

Returning the request id to the client lets support find the logs ("quote this id").

### 5.6 Crash logging

```js
process.on('uncaughtException', (err) => {
  logger.fatal({ err }, 'uncaught exception');
  logger.flush?.();
  process.exit(1);          // state is unknown; let the supervisor restart
});

process.on('unhandledRejection', (reason) => {
  logger.fatal({ err: reason }, 'unhandled rejection');
  process.exit(1);
});
```

With pino, call `pino.final`-style flushing (in modern pino use `logger.flush()` or rely on synchronous destination for fatal errors) so the last line is not lost.

---

## 6. Logging with winston

winston is a flexible, widely used logger built around **transports** (destinations) and **formats**.

```bash
npm install winston winston-daily-rotate-file
```

### 6.1 Basic setup

```js
// src/logger.js
import winston from 'winston';

const { combine, timestamp, errors, json, colorize, printf } = winston.format;

const devFormat = combine(
  colorize(),
  timestamp({ format: 'HH:mm:ss' }),
  errors({ stack: true }),
  printf(({ level, message, timestamp, stack, ...meta }) =>
    `${timestamp} ${level}: ${stack ?? message} ${Object.keys(meta).length ? JSON.stringify(meta) : ''}`),
);

const prodFormat = combine(timestamp(), errors({ stack: true }), json());

export const logger = winston.createLogger({
  level: process.env.LOG_LEVEL ?? 'info',
  defaultMeta: { service: 'orders-api' },
  format: process.env.NODE_ENV === 'production' ? prodFormat : devFormat,
  transports: [new winston.transports.Console()],
  exitOnError: false,
});
```

Usage:

```js
logger.info('server started', { port: 3000 });
logger.error('payment failed', { orderId: 17, err });   // with errors() format, pass an Error as the message to include a stack
logger.error(new Error('boom'));
```

Development output:

```
10:15:32 info: server started {"port":3000,"service":"orders-api"}
```

Production output:

```
{"level":"info","message":"server started","port":3000,"service":"orders-api","timestamp":"2026-12-11T10:15:32.123Z"}
```

### 6.2 Multiple transports and rotation

```js
import 'winston-daily-rotate-file';

const logger = winston.createLogger({
  level: 'info',
  format: prodFormat,
  transports: [
    new winston.transports.Console(),
    new winston.transports.DailyRotateFile({
      filename: 'logs/app-%DATE%.log',
      datePattern: 'YYYY-MM-DD',
      maxSize: '20m',
      maxFiles: '14d',
      zippedArchive: true,
    }),
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
  ],
  exceptionHandlers: [new winston.transports.File({ filename: 'logs/exceptions.log' })],
  rejectionHandlers: [new winston.transports.File({ filename: 'logs/rejections.log' })],
});
```

In containers keep the Console transport only and let the platform collect output.

### 6.3 Using winston with morgan

```js
app.use(morgan('combined', { stream: { write: (line) => logger.http(line.trim()) } }));
```

(`http` is a valid winston npm level.)

### 6.4 Request-scoped logging with AsyncLocalStorage

winston has no built-in per-request child; combine child loggers with `AsyncLocalStorage` (section 7.3).

### 6.5 pino vs winston

| | pino | winston |
|---|---|---|
| Speed | Very fast (JSON via fast serialisation, worker-thread transports) | Slower, more overhead |
| Default output | NDJSON | Configurable |
| Flexibility | Transports via separate processes/threads | Rich built-in transports and formats |
| Express integration | `pino-http` | `express-winston` or morgan stream |
| Pick when | Throughput, containers, structured logs by default | Multiple destinations in-process, heavy formatting needs |

---

## 7. Request IDs and Correlation

A **request id** (correlation id) is a unique value attached to every log line of one request, so you can filter all logs for a single request (and across services).

### 7.1 A minimal middleware

```js
import { randomUUID } from 'node:crypto';

const ID_PATTERN = /^[A-Za-z0-9._-]{8,64}$/;

export function requestId(req, res, next) {
  const incoming = req.get('X-Request-Id');
  req.id = incoming && ID_PATTERN.test(incoming) ? incoming : randomUUID(); // validate: never trust blindly
  res.setHeader('X-Request-Id', req.id);
  next();
}

app.use(requestId);
```

Validation matters: an attacker could otherwise inject newlines or huge strings into your logs (log injection).

### 7.2 Propagating to downstream services

```js
const response = await fetch('https://inventory.internal/stock', {
  headers: { 'X-Request-Id': req.id },
});
```

Every service logs the same id, so one search finds the whole chain. (With OpenTelemetry, the W3C `traceparent` header does this and the trace id doubles as the correlation id.)

### 7.3 AsyncLocalStorage: access the request id anywhere

Passing `req` into every function just to log is tedious. `AsyncLocalStorage` keeps context across async calls.

```js
// src/context.js
import { AsyncLocalStorage } from 'node:async_hooks';
export const als = new AsyncLocalStorage();

export const getContext = () => als.getStore() ?? {};
```

```js
// middleware
import { als } from './context.js';
import { logger } from './logger.js';

app.use((req, res, next) => {
  const store = { requestId: req.id, log: logger.child({ reqId: req.id }) };
  als.run(store, next);
});

// deep inside a service, no req needed
import { getContext } from './context.js';

export async function chargeCard(order) {
  const { log } = getContext();
  log?.info({ orderId: order.id }, 'charging card');
}
```

The context follows `await`, promises, timers and callbacks created inside `als.run`.

You can also make pino add the id automatically with a `mixin`:

```js
const logger = pino({
  mixin: () => ({ reqId: getContext().requestId }),
});
```

### 7.4 Return the id to the client

Include `requestId` in error responses and the `X-Request-Id` header so users can quote it.

---

## 8. Structured Log Design and Redaction

### 8.1 Principles

1. **One event per line, JSON.** No multi-line text; stack traces go inside a JSON string field.
2. **Constant message, variable data in fields.** Bad: `logger.info(\`User ${id} logged in\`)`. Good: `logger.info({ userId: id }, 'user logged in')`. Constant messages group and count well.
3. **Consistent field names** across services (`userId`, `orderId`, `durationMs`, `err`). Agree on a schema (for example Elastic Common Schema or OpenTelemetry semantic conventions).
4. **Use units in names**: `durationMs`, `sizeBytes`.
5. **Include identifiers, not entire objects**: log `orderId`, not the whole order with personal data.
6. **Log at boundaries**: request in/out, calls to external systems, job start/finish, state transitions, errors.
7. **Do not log in loops** at info level.

### 8.2 What to log for a request

```json
{
  "level": "info",
  "time": "2026-12-11T10:15:32.123Z",
  "service": "orders-api",
  "reqId": "3f0c9e2a",
  "userId": "42",
  "method": "POST",
  "route": "/orders/:id/pay",
  "status": 200,
  "durationMs": 83,
  "msg": "request completed"
}
```

Log the **route pattern** (`req.route.path` / `req.baseUrl + req.route.path`) rather than the raw URL when aggregating, to avoid high-cardinality ids in fields you group by.

### 8.3 Redaction: never log secrets or personal data

Do not log: passwords, tokens, API keys, session cookies, full card numbers, national ids, raw request bodies on auth endpoints, or health data. GDPR and PCI-DSS treat logs as data stores.

pino redaction:

```js
const logger = pino({
  redact: {
    paths: [
      'req.headers.authorization',
      'req.headers.cookie',
      'res.headers["set-cookie"]',
      'body.password',
      'body.card.number',
      '*.token',
      'user.email',
    ],
    censor: '[REDACTED]',
    // remove: true,   // drop the key entirely instead
  },
});
```

winston has no built-in redaction; write a format:

```js
const redact = winston.format((info) => {
  for (const key of ['password', 'token', 'authorization']) {
    if (key in info) info[key] = '[REDACTED]';
  }
  return info;
});
```

### 8.4 Preventing log injection

User-controlled strings can contain newlines (`\n`) to forge log lines. JSON logging escapes them automatically, which is another reason to use structured logs. For plain-text formats sanitise first.

### 8.5 Sampling and volume

- Debug and trace logs can be enormous; keep them off in production by default.
- Sample high-volume, low-value events (log 1 in 100 successful health checks) or drop them.
- Set retention policies (30 days hot, archive in cheap storage).

---

## 9. Where Logs Go: Shipping and Aggregation

Twelve-factor guidance: write logs to **stdout** unbuffered, and let the environment route them.

```
Express (pino -> stdout) -> container runtime -> agent/collector -> storage + search -> dashboards/alerts
```

| Stack | Components |
|---|---|
| Cloud native | CloudWatch Logs (ECS/Lambda), Google Cloud Logging, Azure Monitor |
| ELK/Elastic | Filebeat/Fluent Bit -> Logstash/Elasticsearch -> Kibana |
| Grafana | Promtail/Alloy -> Loki -> Grafana |
| SaaS | Datadog, New Relic, Better Stack, Papertrail |
| OpenTelemetry | App -> OTel Collector -> any backend |

With pino you can use transports to send to a destination from a worker thread:

```js
const logger = pino({
  transport: {
    targets: [
      { target: 'pino/file', options: { destination: 1 }, level: 'info' },                  // stdout
      { target: 'pino-loki', options: { host: process.env.LOKI_URL, labels: { app: 'orders' } }, level: 'warn' },
    ],
  },
});
```

Query examples once logs are aggregated:

```
# Loki (LogQL): all errors for one request
{app="orders-api"} | json | reqId="3f0c9e2a"

# Elasticsearch/Kibana (KQL)
service:"orders-api" and level:"error" and status >= 500
```

---

## 10. Health Checks

A health check endpoint tells infrastructure whether your process is OK. There are different questions, so use separate endpoints.

| Probe | Question | Fails when | Kubernetes action |
|---|---|---|---|
| **Liveness** (`/healthz`) | Is the process alive and not deadlocked? | Event loop stuck, fatal state | Restart the container |
| **Readiness** (`/readyz`) | Can it serve traffic right now? | DB/Redis down, still warming up, shutting down | Remove from load balancer (no restart) |
| **Startup** (`/startupz`) | Has it finished starting? | Migrations/cache warm still running | Delay other probes |

Important: **do not make liveness depend on external dependencies.** If the database blips, restarting every pod makes it worse. Put dependency checks in readiness only.

### 10.1 Basic implementation

```js
import { Router } from 'express';

export function healthRouter({ db, redis }) {
  const router = Router();
  let shuttingDown = false;
  process.on('SIGTERM', () => { shuttingDown = true; });

  // Liveness: cheap, no dependencies
  router.get('/healthz', (req, res) => {
    res.status(200).json({ status: 'ok', uptime: process.uptime() });
  });

  // Readiness: check dependencies, with timeouts
  router.get('/readyz', async (req, res) => {
    if (shuttingDown) return res.status(503).json({ status: 'shutting_down' });

    const withTimeout = (p, ms = 1000) =>
      Promise.race([p, new Promise((_, rej) => setTimeout(() => rej(new Error('timeout')), ms))]);

    const checks = await Promise.allSettled([
      withTimeout(db.query('SELECT 1')),
      withTimeout(redis.ping()),
    ]);
    const [dbCheck, redisCheck] = checks;
    const result = {
      database: dbCheck.status === 'fulfilled' ? 'up' : 'down',
      redis: redisCheck.status === 'fulfilled' ? 'up' : 'down',
    };
    const healthy = Object.values(result).every((v) => v === 'up');

    res.status(healthy ? 200 : 503).json({ status: healthy ? 'ok' : 'degraded', checks: result });
  });

  return router;
}
```

Responses:

```
GET /healthz -> 200 {"status":"ok","uptime":812.3}
GET /readyz  -> 200 {"status":"ok","checks":{"database":"up","redis":"up"}}
GET /readyz  -> 503 {"status":"degraded","checks":{"database":"down","redis":"up"}}
```

### 10.2 Practical advice

- Return quickly, with timeouts shorter than the probe timeout.
- Do not expose sensitive details on a public endpoint (versions, connection strings). Keep the detailed checks internal or authenticated.
- Exclude health routes from request logs, rate limiting and auth.
- Optional: a `terminus` package (`@godaddy/terminus`) provides health checks and graceful shutdown wiring.
- During shutdown: mark not ready, wait a few seconds so the load balancer drains, then `server.close()`.

```js
process.on('SIGTERM', async () => {
  shuttingDown = true;                  // /readyz now returns 503
  await new Promise((r) => setTimeout(r, 5000)); // let the LB notice
  server.close(async () => {
    await db.end();
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 20_000).unref(); // force exit
});
```

### 10.3 Kubernetes config

```yaml
livenessProbe:
  httpGet: { path: /healthz, port: 3000 }
  initialDelaySeconds: 10
  periodSeconds: 10
  failureThreshold: 3
readinessProbe:
  httpGet: { path: /readyz, port: 3000 }
  periodSeconds: 5
  failureThreshold: 2
```

### 10.4 Event loop health

An accurate liveness signal is event loop lag:

```js
import { monitorEventLoopDelay } from 'node:perf_hooks';

const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();

router.get('/healthz', (req, res) => {
  const p99ms = h.percentile(99) / 1e6; // nanoseconds -> ms
  if (p99ms > 2000) return res.status(503).json({ status: 'event_loop_stalled', p99ms });
  res.json({ status: 'ok', p99ms });
});
```

---

## 11. Metrics with Prometheus

Metrics are numeric time series, cheap to store and perfect for alerting. **Prometheus** *pulls* (scrapes) a `/metrics` endpoint from your app at an interval (commonly 15 s), stores the series, and **Grafana** draws dashboards.

```bash
npm install prom-client
```

### 11.1 Metric types

| Type | Meaning | Example |
|---|---|---|
| **Counter** | Only goes up (resets on restart) | `http_requests_total`, `errors_total` |
| **Gauge** | Goes up and down | `active_connections`, queue length, memory |
| **Histogram** | Counts observations in buckets (latency distribution, supports percentiles) | `http_request_duration_seconds` |
| **Summary** | Client-side percentiles (not aggregatable across instances; prefer histograms) | rarely used |

### 11.2 Default Node metrics and the endpoint

```js
// src/metrics.js
import client from 'prom-client';

export const register = new client.Registry();
register.setDefaultLabels({ service: 'orders-api' });

client.collectDefaultMetrics({ register }); // CPU, memory, event loop lag, GC, handles

export const httpRequestDuration = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code'],
  buckets: [0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10],
  registers: [register],
});

export const httpRequestsInFlight = new client.Gauge({
  name: 'http_requests_in_flight',
  help: 'Number of HTTP requests currently being processed',
  registers: [register],
});

export const ordersCreated = new client.Counter({
  name: 'orders_created_total',
  help: 'Total orders created',
  labelNames: ['payment_method'],
  registers: [register],
});
```

```js
// src/app.js
import { register, httpRequestDuration, httpRequestsInFlight } from './metrics.js';

app.use((req, res, next) => {
  const end = httpRequestDuration.startTimer();
  httpRequestsInFlight.inc();

  res.on('finish', () => {
    // req.route is only known after routing; fall back to a constant for unmatched
    const route = req.route ? `${req.baseUrl}${req.route.path}` : 'unmatched';
    end({ method: req.method, route, status_code: res.statusCode });
    httpRequestsInFlight.dec();
  });
  res.on('close', () => { /* handle aborted requests if you track in-flight carefully */ });
  next();
});

app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});
```

Scrape output:

```
# HELP http_request_duration_seconds Duration of HTTP requests in seconds
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.05",method="GET",route="/orders/:id",status_code="200",service="orders-api"} 118
http_request_duration_seconds_bucket{le="0.1",method="GET",route="/orders/:id",status_code="200",service="orders-api"} 131
http_request_duration_seconds_bucket{le="+Inf",method="GET",route="/orders/:id",status_code="200",service="orders-api"} 133
http_request_duration_seconds_sum{method="GET",route="/orders/:id",status_code="200",service="orders-api"} 4.91
http_request_duration_seconds_count{method="GET",route="/orders/:id",status_code="200",service="orders-api"} 133
# TYPE orders_created_total counter
orders_created_total{payment_method="card",service="orders-api"} 52
```

### 11.3 Cardinality: the biggest pitfall

Every unique combination of label values creates a new time series stored in memory. **Never** use unbounded values as labels: user ids, raw URLs with ids, emails, request ids. Use the route **pattern** (`/orders/:id`) and bounded sets (method, status class). High cardinality can crash Prometheus.

### 11.4 Protect `/metrics`

Do not expose it to the internet. Options: serve it on a separate internal port, restrict by network policy/ingress, or require basic auth.

```js
import express from 'express';

const metricsApp = express();
metricsApp.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});
metricsApp.listen(9100, '0.0.0.0'); // only reachable inside the cluster/VPC
```

### 11.5 Prometheus scrape config

```yaml
# prometheus.yml
scrape_configs:
  - job_name: orders-api
    scrape_interval: 15s
    static_configs:
      - targets: ['orders-api:9100']
```

### 11.6 Useful PromQL queries

```promql
# Requests per second, by route
sum by (route) (rate(http_request_duration_seconds_count[5m]))

# Error ratio (5xx)
sum(rate(http_request_duration_seconds_count{status_code=~"5.."}[5m]))
  / sum(rate(http_request_duration_seconds_count[5m]))

# p95 latency
histogram_quantile(0.95, sum by (le, route) (rate(http_request_duration_seconds_bucket[5m])))

# Event loop lag (default metric)
nodejs_eventloop_lag_p99_seconds
```

### 11.7 The RED and USE methods

- **RED** for request-driven services: **R**ate, **E**rrors, **D**uration.
- **USE** for resources (CPU, memory, pools): **U**tilisation, **S**aturation, **E**rrors.
- Google's **four golden signals**: latency, traffic, errors, saturation.

Instrument DB pool usage, queue depth and cache hit ratio as gauges/counters too:

```js
new client.Gauge({
  name: 'db_pool_waiting',
  help: 'Clients waiting for a DB connection',
  registers: [register],
  collect() { this.set(pool.waitingCount); },   // evaluated at scrape time
});
```

Alternatives: `express-prom-bundle` gives HTTP metrics in a few lines, and OpenTelemetry metrics can be exported in Prometheus format.

---

## 12. Distributed Tracing with OpenTelemetry

A **trace** is the story of one request across services. It consists of **spans** (timed operations) forming a tree. Context is propagated with the W3C `traceparent` header:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             ver  trace-id (shared)               parent span id   flags
```

Example tree:

```
GET /orders/17                        [=================== 120ms ===================]
  auth.verifyToken                      [= 5ms =]
  pg: SELECT orders                       [===== 30ms =====]
  HTTP GET inventory-service                       [=========== 60ms ===========]
    (inventory) GET /stock/9                          [====== 40ms ======]
```

OpenTelemetry (OTel) is the vendor-neutral standard. **Auto-instrumentation** patches Express, http, pg, mysql, redis, ioredis, mongodb, fetch/undici, etc., so you get spans with no code changes.

### 12.1 Install

```bash
npm install @opentelemetry/sdk-node \
  @opentelemetry/auto-instrumentations-node \
  @opentelemetry/exporter-trace-otlp-http \
  @opentelemetry/exporter-metrics-otlp-http \
  @opentelemetry/sdk-metrics \
  @opentelemetry/api
```

### 12.2 Bootstrap file (must load FIRST)

```js
// src/instrumentation.js
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { OTLPMetricExporter } from '@opentelemetry/exporter-metrics-otlp-http';
import { PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics';
import { resourceFromAttributes } from '@opentelemetry/resources';
import { ATTR_SERVICE_NAME, ATTR_SERVICE_VERSION } from '@opentelemetry/semantic-conventions';

const sdk = new NodeSDK({
  resource: resourceFromAttributes({
    [ATTR_SERVICE_NAME]: 'orders-api',
    [ATTR_SERVICE_VERSION]: process.env.APP_VERSION ?? 'dev',
  }),
  traceExporter: new OTLPTraceExporter({ url: `${process.env.OTEL_EXPORTER_OTLP_ENDPOINT ?? 'http://localhost:4318'}/v1/traces` }),
  metricReader: new PeriodicExportingMetricReader({
    exporter: new OTLPMetricExporter({ url: `${process.env.OTEL_EXPORTER_OTLP_ENDPOINT ?? 'http://localhost:4318'}/v1/metrics` }),
    exportIntervalMillis: 15_000,
  }),
  instrumentations: [
    getNodeAutoInstrumentations({
      '@opentelemetry/instrumentation-fs': { enabled: false },   // very noisy
    }),
  ],
});

sdk.start();

process.on('SIGTERM', () => sdk.shutdown().finally(() => process.exit(0)));
```

Run it before any other import so libraries are patched:

```bash
node --import ./src/instrumentation.js src/server.js
# CommonJS: node --require ./src/instrumentation.js src/server.js
```

Because ES modules are hoisted, instrumentation must be loaded with `--import` (or via the `NODE_OPTIONS="--import ./instrumentation.js"`), not simply imported at the top of `server.js`. For ESM you may also need the loader hook: `node --experimental-loader=@opentelemetry/instrumentation/hook.mjs --import ./instrumentation.js` (Node 22 supports the `--import` + `module.register` approach used by the SDK).

Configuration is also possible through environment variables:

```bash
OTEL_SERVICE_NAME=orders-api
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1          # sample 10% of traces
```

### 12.3 Custom spans

```js
import { trace, SpanStatusCode } from '@opentelemetry/api';

const tracer = trace.getTracer('orders-api');

export async function priceOrder(order) {
  return tracer.startActiveSpan('order.price', async (span) => {
    try {
      span.setAttribute('order.id', order.id);
      span.setAttribute('order.items', order.items.length);
      const total = await computeTotal(order);
      span.addEvent('discount.applied', { code: order.coupon ?? 'none' });
      return total;
    } catch (err) {
      span.recordException(err);
      span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
      throw err;
    } finally {
      span.end();                       // always end spans
    }
  });
}
```

### 12.4 Linking traces and logs

Add the trace and span ids to every log line so you can jump from a trace to its logs and back:

```js
import { trace } from '@opentelemetry/api';

const logger = pino({
  mixin() {
    const span = trace.getActiveSpan();
    if (!span) return {};
    const { traceId, spanId } = span.spanContext();
    return { trace_id: traceId, span_id: spanId };
  },
});
```

(`@opentelemetry/instrumentation-pino` does this automatically.)

### 12.5 Backends and the collector

```
Express app --OTLP--> OpenTelemetry Collector --> Jaeger / Tempo / Zipkin / Datadog / Honeycomb / New Relic
```

Run a **Collector** between apps and backends to batch, retry, sample, redact and route data. Quick local test with Jaeger:

```bash
docker run --rm -p 16686:16686 -p 4318:4318 jaegertracing/all-in-one:latest
# UI at http://localhost:16686
```

### 12.6 Sampling

Tracing every request is expensive. Strategies:

- **Head sampling**: decide at the start (for example 10%). Cheap, but may miss rare errors.
- **Tail sampling** (in the Collector): keep all traces with errors or high latency, plus a small percentage of the rest. Better insights, more infrastructure.

### 12.7 Tracing gotchas

- Spans must be ended, or they leak and never export.
- Do not put PII or secrets in span attributes.
- Avoid high-volume, low-value spans (fs, dns); disable those instrumentations.
- Auto-instrumentation adds some CPU overhead (typically a few percent).

---

## 13. Error Tracking with Sentry

Logs record errors; **Sentry** (or Rollbar, Bugsnag, Datadog Error Tracking) groups identical exceptions into **issues**, shows stack traces with source maps, request context, release/version, frequency, affected users, and notifies you. It answers "what's newly broken since the last deploy?".

```bash
npm install @sentry/node
```

### 13.1 Setup (Sentry SDK v8+)

Initialise **before** importing Express and other instrumented libraries, like OpenTelemetry (Sentry v8 is built on OTel).

```js
// src/instrument.js
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  release: process.env.APP_VERSION,          // enables "new in this release" and regression detection
  tracesSampleRate: 0.1,                     // performance tracing
  sendDefaultPii: false,                     // do not send IPs/cookies/headers by default
  beforeSend(event) {
    // scrub or drop
    if (event.request?.headers) delete event.request.headers.authorization;
    return event;
  },
  ignoreErrors: ['ECONNRESET', /^Request aborted/],
});
```

```js
// src/server.js
import './instrument.js';          // FIRST line (or: node --import ./src/instrument.js src/server.js)
import express from 'express';
import * as Sentry from '@sentry/node';

const app = express();

app.get('/boom', () => {
  throw new Error('Test error for Sentry');
});

// ... all routes and other middleware first ...

// The Sentry error handler must be BEFORE your own error handlers, AFTER all controllers
Sentry.setupExpressErrorHandler(app);

app.use((err, req, res, next) => {
  res.status(err.status ?? 500).json({
    error: 'Internal Server Error',
    requestId: req.id,
    sentryId: res.sentry,               // event id, lets support find the exact issue
  });
});
```

By default `setupExpressErrorHandler` reports errors with status 500 and above. Customise with `shouldHandleError: (err) => (err.status ?? 500) >= 500`.

Express 4 vs 5: with Express 5, errors from rejected promises reach the error handler natively. With Express 4, async errors need a wrapper (or `express-async-errors`) to reach it.

### 13.2 Adding context

```js
// Identify the user (use ids, not emails if privacy matters)
app.use((req, res, next) => {
  if (req.user) Sentry.setUser({ id: req.user.id });
  Sentry.setTag('tenant', req.tenantId);
  next();
});

// Breadcrumbs: a trail of events leading up to an error
Sentry.addBreadcrumb({ category: 'payment', message: 'Charging card', level: 'info', data: { orderId: 17 } });

// Scoped extra data for one capture
try {
  await chargeCard(order);
} catch (err) {
  Sentry.withScope((scope) => {
    scope.setTag('feature', 'checkout');
    scope.setExtra('orderId', order.id);
    scope.setLevel('error');
    Sentry.captureException(err);
  });
  throw err;
}

// Manual messages
Sentry.captureMessage('Inventory low for SKU 9', 'warning');
```

### 13.3 Processes and unhandled errors

Sentry hooks `uncaughtException` and `unhandledRejection` automatically. Because the process may exit, flush before exiting:

```js
process.on('SIGTERM', async () => {
  await Sentry.close(2000);          // wait up to 2s for events to send
  process.exit(0);
});
```

### 13.4 Sentry plus logs

Link them by passing the Sentry event id or trace id into logs, and the request id into Sentry tags:

```js
Sentry.setTag('request_id', req.id);
```

### 13.5 Practices

- Release tracking: send `release` and upload source maps (if you transpile TypeScript).
- Alert rules on **new issues** and **regressions**, not every event.
- Avoid noisy errors: filter expected 4xx, client aborts, bot traffic.
- Use `beforeSend` to scrub PII. Respect data residency and privacy policies.
- Rate/quota: sample or limit to avoid cost spikes in an outage.

---

## 14. Alerting and Dashboards

Collect data to act on it.

### 14.1 Good alerts

Alert on **symptoms** that affect users, not on every cause.

| Alert | Condition (example) |
|---|---|
| High error rate | 5xx ratio > 2% for 5 minutes |
| High latency | p95 > 1s for 10 minutes |
| Saturation | Event loop lag p99 > 500 ms, DB pool waiting > 0 for 5 minutes |
| Availability | Readiness failing / synthetic probe failing from outside |
| Crash loops | Container restarts > 3 in 10 minutes |
| New Sentry issue in production | Notification to chat |

Prometheus alert rule:

```yaml
groups:
  - name: orders-api
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_request_duration_seconds_count{status_code=~"5.."}[5m]))
            / sum(rate(http_request_duration_seconds_count[5m])) > 0.02
        for: 5m
        labels: { severity: page }
        annotations:
          summary: "5xx rate above 2% for 5 minutes"
          runbook: "https://wiki.example.com/runbooks/orders-api-5xx"
```

Every alert should be **actionable** and link to a runbook. Avoid alert fatigue.

### 14.2 SLOs

Define a service level objective such as "99.9% of requests succeed (non-5xx) and 95% finish under 500 ms over 30 days". The **error budget** (0.1%) guides how fast you can ship. Alert on budget **burn rate** instead of raw thresholds.

### 14.3 Dashboard layout

One overview dashboard per service: request rate, error rate, latency percentiles (p50/p95/p99), saturation (CPU, memory, event loop lag, DB pool), dependency health, deploy markers, and a link to logs filtered to the service.

---

## 15. Putting It Together: Observability Setup

File layout:

```
src/
  instrumentation.js     # OpenTelemetry (loaded with --import)
  instrument.js          # Sentry init (or combine: Sentry v8 can use its own OTel)
  logger.js              # pino
  metrics.js             # prom-client
  context.js             # AsyncLocalStorage
  app.js
  server.js
```

```js
// src/app.js
import express from 'express';
import pinoHttp from 'pino-http';
import * as Sentry from '@sentry/node';
import { randomUUID } from 'node:crypto';
import { logger } from './logger.js';
import { als } from './context.js';
import { register, httpRequestDuration } from './metrics.js';
import { healthRouter } from './health.js';

export function createApp({ db, redis }) {
  const app = express();
  app.set('trust proxy', 1);
  app.disable('x-powered-by');

  // 1. Request id + request-scoped logging
  app.use(pinoHttp({
    logger,
    genReqId: (req, res) => {
      const incoming = req.headers['x-request-id'];
      const id = typeof incoming === 'string' && /^[\w.-]{8,64}$/.test(incoming) ? incoming : randomUUID();
      res.setHeader('X-Request-Id', id);
      return id;
    },
    autoLogging: { ignore: (req) => ['/healthz', '/readyz', '/metrics'].includes(req.url) },
    customLogLevel: (req, res, err) => (err || res.statusCode >= 500 ? 'error' : res.statusCode >= 400 ? 'warn' : 'info'),
  }));

  // 2. AsyncLocalStorage context
  app.use((req, res, next) => als.run({ requestId: req.id, log: req.log }, next));

  // 3. Metrics
  app.use((req, res, next) => {
    const end = httpRequestDuration.startTimer();
    res.on('finish', () => end({
      method: req.method,
      route: req.route ? `${req.baseUrl}${req.route.path}` : 'unmatched',
      status_code: res.statusCode,
    }));
    next();
  });

  // 4. Operational endpoints
  app.use(healthRouter({ db, redis }));
  app.get('/metrics', async (req, res) => {
    res.set('Content-Type', register.contentType);
    res.end(await register.metrics());
  });

  // 5. Business routes
  app.use(express.json({ limit: '100kb' }));
  app.use('/api/orders', ordersRouter);

  // 6. Errors: Sentry first, then ours
  Sentry.setupExpressErrorHandler(app);
  app.use((err, req, res, next) => {
    if (res.headersSent) return next(err);
    const status = err.status ?? 500;
    req.log[status >= 500 ? 'error' : 'warn']({ err }, 'request failed');
    res.status(status).json({ error: status >= 500 ? 'Internal Server Error' : err.message, requestId: req.id });
  });

  return app;
}
```

Start command:

```bash
node --import ./src/instrumentation.js --import ./src/instrument.js src/server.js
```

Observed result for a failing request: an error log line with `reqId`, `trace_id`, `err.stack`; the response carries `X-Request-Id`; Sentry holds a grouped issue with the same tags; Prometheus counts a `status_code="500"` sample; the trace shows which downstream call failed. One request id (or trace id) links all of them.

---

## Quick Cheat Sheet

```js
// morgan (access logs)
app.use(morgan('dev'));                               // dev
app.use(morgan('combined', { skip: (req) => req.path === '/healthz' }));

// pino
const logger = pino({ level: process.env.LOG_LEVEL ?? 'info', redact: ['req.headers.authorization', '*.password'] });
logger.info({ userId }, 'user logged in');            // fields first, constant message
logger.error({ err }, 'payment failed');              // key "err" serialises stack
const child = logger.child({ orderId });
app.use(pinoHttp({ logger, genReqId }));              // req.log per request

// winston
winston.createLogger({ level, format: combine(timestamp(), errors({ stack: true }), json()), transports: [new winston.transports.Console()] });

// request id
req.id = validate(req.get('X-Request-Id')) ?? randomUUID(); res.set('X-Request-Id', req.id);
als.run({ requestId }, next);                         // AsyncLocalStorage context

// health
GET /healthz   liveness   (no dependencies)
GET /readyz    readiness  (DB/Redis checks, 503 when shutting down)

// Prometheus
collectDefaultMetrics({ register });
new Histogram({ name, help, labelNames, buckets }); end = h.startTimer(); end({ labels });
new Counter(...).inc(); new Gauge(...).set(n);
app.get('/metrics', async (req, res) => { res.set('Content-Type', register.contentType); res.end(await register.metrics()); });

// OpenTelemetry
node --import ./instrumentation.js server.js          // NodeSDK + auto-instrumentations + OTLP exporter
tracer.startActiveSpan('name', async (span) => { try { ... } finally { span.end(); } });

// Sentry
Sentry.init({ dsn, environment, release, tracesSampleRate });   // before importing express
Sentry.setupExpressErrorHandler(app);                           // after routes, before your handler
```

| Topic | Rule |
|---|---|
| Logging format | JSON to stdout, one event per line |
| Levels | `LOG_LEVEL` env var; error = needs attention |
| Messages | Constant text, variable data in fields |
| Secrets | Redact tokens, passwords, cookies, PII |
| Request id | Generate or validate, return in header, propagate downstream |
| Liveness vs readiness | Liveness has no external deps; readiness checks them |
| Metrics labels | Bounded cardinality: route pattern, never raw URL or user id |
| RED | Rate, Errors, Duration |
| Tracing | Load instrumentation first; sample; end spans; no PII |
| Sentry | Release tag, scrub PII, alert on new issues and regressions |

---

## Practice Questions

**1. Why is structured JSON logging preferable to `console.log` strings in production?**

<details>
<summary>Answer</summary>

JSON lines are machine-parseable, so log platforms can index, filter and aggregate by fields (level, reqId, userId, status). They carry consistent context (timestamp, service, request id), support levels and redaction, and avoid multi-line parsing problems. Plain strings are hard to query and `console.log` provides no levels or transports.
</details>

**2. What does `morgan` do compared with `pino-http`?**

<details>
<summary>Answer</summary>

morgan writes one access-log line per request in a chosen text format (or custom tokens/JSON) and has no concept of application logging. `pino-http` integrates with pino, produces structured request/response logs, attaches a child logger to `req.log` with the request id so all application logs for that request are correlated, and supports custom levels and serializers.
</details>

**3. Explain pino's argument order and why messages should be constant.**

<details>
<summary>Answer</summary>

pino takes the merge object first and the message second: `logger.info({ userId }, 'user logged in')`. A constant message lets you group and count events by message, while variable data in fields is searchable and aggregatable. Interpolating data into the message creates endless unique strings.
</details>

**4. What is a request id and how do you make it available deep in your code without passing `req` around?**

<details>
<summary>Answer</summary>

A request id is a unique value attached to all logs of a request (and passed to downstream services via `X-Request-Id` or `traceparent`). Generate or validate it in middleware, return it in the response header, and store context in `AsyncLocalStorage` (`als.run(store, next)`), so any function can call `als.getStore()` or a pino `mixin` to include it.
</details>

**5. What is the difference between liveness and readiness probes, and why should liveness not check the database?**

<details>
<summary>Answer</summary>

Liveness answers "is the process healthy enough to keep running?" and failure triggers a restart. Readiness answers "can it serve traffic now?" and failure removes the instance from load balancing without restarting. If liveness depended on the database, a database outage would restart every instance and worsen the incident, so dependency checks belong in readiness.
</details>

**6. Name the four Prometheus metric types and pick one for request latency.**

<details>
<summary>Answer</summary>

Counter (monotonic), Gauge (up/down), Histogram (bucketed observations) and Summary (client-side quantiles). Request latency should be a Histogram, because buckets can be aggregated across instances and used with `histogram_quantile` for p95/p99.
</details>

**7. What is label cardinality and why is it dangerous?**

<details>
<summary>Answer</summary>

Cardinality is the number of unique label value combinations; each creates its own time series stored in memory. Using unbounded values (user ids, full URLs, request ids) explodes series count and can overwhelm Prometheus. Use the route pattern (`/orders/:id`), method and status instead.
</details>

**8. What is the purpose of tracing and how does context cross service boundaries?**

<details>
<summary>Answer</summary>

Tracing shows the path and timing of a single request across services as a tree of spans, revealing where latency or errors arise. Context propagates through the W3C `traceparent` header (trace id, parent span id, flags), which OpenTelemetry instrumentation injects into outgoing requests and extracts from incoming ones.
</details>

**9. Why must the OpenTelemetry or Sentry setup load before Express and other libraries?**

<details>
<summary>Answer</summary>

Auto-instrumentation works by patching modules (http, express, pg, redis) when they are loaded. If they were imported earlier, they are not patched and produce no spans. With ES modules imports are hoisted, so load the instrumentation file with `node --import ./instrumentation.js` (or `--require` for CommonJS).
</details>

**10. Where must `Sentry.setupExpressErrorHandler(app)` be placed, and what sensitive-data steps should you take?**

<details>
<summary>Answer</summary>

After all routes and controllers, and before your own error-handling middleware, so it captures errors then passes them on. Set `sendDefaultPii: false`, scrub headers and bodies in `beforeSend`, avoid sending emails or tokens, use user ids, set `release` and `environment`, and filter expected noise such as client 4xx errors.
</details>
