# Python Background Jobs, Messaging and Realtime

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Background Work](#1-why-background-work)
2. [FastAPI BackgroundTasks and Their Limits](#2-fastapi-backgroundtasks-and-their-limits)
3. [Message Brokers: Redis, RabbitMQ and Kafka](#3-message-brokers-redis-rabbitmq-and-kafka)
4. [Celery Basics: Broker, Workers and Tasks](#4-celery-basics-broker-workers-and-tasks)
5. [Celery Retries, Results and Task Options](#5-celery-retries-results-and-task-options)
6. [Celery Beat and Canvas Workflows](#6-celery-beat-and-canvas-workflows)
7. [Celery in Django and FastAPI](#7-celery-in-django-and-fastapi)
8. [RQ, Dramatiq and arq](#8-rq-dramatiq-and-arq)
9. [Task Queue Design: Idempotency, Retries and Dead Letters](#9-task-queue-design-idempotency-retries-and-dead-letters)
10. [Scheduling: cron and APScheduler](#10-scheduling-cron-and-apscheduler)
11. [Pub/Sub and Event-Driven Patterns](#11-pubsub-and-event-driven-patterns)
12. [WebSockets with FastAPI and Django Channels](#12-websockets-with-fastapi-and-django-channels)
13. [Server-Sent Events and Long Polling](#13-server-sent-events-and-long-polling)
14. [Sending Email](#14-sending-email)
15. [Handling File Uploads](#15-handling-file-uploads)
16. [Image Processing with Pillow and PDF Generation](#16-image-processing-with-pillow-and-pdf-generation)
17. [S3 Storage with boto3 and Presigned URLs](#17-s3-storage-with-boto3-and-presigned-urls)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

Verification note: the Python 3.9.6 interpreter was used for pure-stdlib code and for Pillow 11.3.0, APScheduler 3.11.3 and the `email` package (outputs quoted where shown). Celery, RQ, Dramatiq, arq, Redis, RabbitMQ, Kafka, Channels, boto3 and FastAPI examples were written from the libraries' documented APIs and were not run locally (no brokers or services were started); treat them as unverified-locally.

## 1. Why Background Work

A web request should answer quickly (ideally under a few hundred milliseconds). Anything slow or unreliable should leave the request path:

| Work | Why not inline |
|---|---|
| Sending email/SMS/push | Third-party latency and failures |
| Image/video processing, PDF/report generation | CPU bound, seconds to minutes |
| Calling slow external APIs, webhooks delivery | Timeouts, retries needed |
| Data import/export, ML inference | Long running |
| Scheduled jobs (nightly cleanup, billing) | Not triggered by a request |
| Fan-out (notify 10,000 followers) | Too much for one request |

```
Without a queue                       With a queue
---------------                       ------------
POST /signup                          POST /signup
  create user                           create user
  send email (2 s)  <- user waits       enqueue "send_welcome(user_id)"  (1 ms)
  return 201                            return 201 immediately
                                      Worker (separate process): picks the job,
                                      sends email, retries on failure
```

The building blocks:

- **Producer**: your web app that enqueues a job (a message describing a function call and its arguments).
- **Broker**: durable store/transport holding messages (Redis, RabbitMQ, SQS).
- **Worker**: separate process(es) that take jobs and run them.
- **Result backend** (optional): where return values and states are stored.
- **Scheduler**: something that enqueues jobs on a timetable (Celery beat, cron, APScheduler).

Key design consequence: the job runs in a **different process, possibly later and possibly more than once**. So pass small, serializable arguments (IDs, not ORM objects), re-read data inside the job, and make jobs safe to repeat (section 9).

## 2. FastAPI BackgroundTasks and Their Limits

`BackgroundTasks` runs a function **after the response is sent**, inside the same server process. It needs no broker (unverified locally):

```python
from fastapi import BackgroundTasks, FastAPI

app = FastAPI()

def write_audit(user_id: int, action: str) -> None:
    with open("audit.log", "a") as f:
        f.write(f"{user_id} {action}\n")

@app.post("/items", status_code=201)
def create_item(background: BackgroundTasks):
    background.add_task(write_audit, 1, "create_item")
    return {"ok": True}
```

Good for: tiny, fast, best-effort work (log a line, clear a cache key, fire a non-critical webhook).

Limits:

| Limit | Consequence |
|---|---|
| Runs in the web process | A CPU-heavy task blocks other requests (for `async def` tasks it blocks the event loop; sync functions run in the threadpool) |
| Not durable | If the process restarts or crashes, the task is lost |
| No retries, no scheduling, no status, no result | You must build them yourself |
| Cannot scale independently | Workers and web share resources |
| No visibility | No dashboard, no queue depth |

Rule of thumb: if losing the task would matter, or it takes more than a second or two, use a real queue.

Django has no built-in equivalent for non-request tasks (Django 6.0 introduces a tasks framework API; older versions use Celery, RQ, Huey or django-q2 instead). Verify the status in the Django release notes for your version.

## 3. Message Brokers: Redis, RabbitMQ and Kafka

| Broker | Model | Strengths | Trade-offs |
|---|---|---|---|
| **Redis** | In-memory lists/streams/pub-sub | Simple, fast, also a cache; default for RQ/arq, common for Celery | Weaker durability guarantees by default (configure AOF/persistence); messages can be lost on crash; visibility timeout quirks in Celery |
| **RabbitMQ** | AMQP broker with exchanges, queues, acks | Reliable routing, per-message acks, priorities, dead letter exchanges | One more service to operate |
| **Amazon SQS** | Managed queue | No servers; at-least-once; DLQ built in | Latency, limited features; Celery supports it |
| **Apache Kafka** | Distributed append-only log with partitions and consumer groups | Huge throughput, replay, event streaming, ordering per partition | Not a task queue; heavier to run; different mental model |

Concepts shared by all:

- **At-most-once** delivery: may lose messages, never duplicates. **At-least-once**: never loses, may duplicate (the usual choice; needs idempotent consumers). **Exactly-once** is effectively achieved by at-least-once plus idempotency.
- **Acknowledgement (ack)**: the consumer tells the broker the job is done. With `acks_late` the ack happens after the task finishes, so a crashed worker's job is redelivered.
- **Prefetch**: how many messages a worker reserves in advance; set low (1) for long tasks so work spreads evenly.
- **Dead letter queue (DLQ)**: where messages that exceeded retries are parked for inspection.

Task queue vs event log: Celery/RQ/Dramatiq/arq model "run this function"; Kafka models "this event happened, any number of consumers may read it, at their own offset". Kafka from Python uses `confluent-kafka` (librdkafka based) or `aiokafka`:

```python
# unverified locally
from confluent_kafka import Producer, Consumer

p = Producer({"bootstrap.servers": "localhost:9092"})
p.produce("orders", key="42", value=b'{"order_id": 42}')   # same key -> same partition -> ordered
p.flush()

c = Consumer({"bootstrap.servers": "localhost:9092",
              "group.id": "billing", "auto.offset.reset": "earliest",
              "enable.auto.commit": False})
c.subscribe(["orders"])
while True:
    msg = c.poll(1.0)
    if msg is None or msg.error():
        continue
    process(msg.value())
    c.commit(msg)               # commit offset after successful processing
```

Start with Redis or RabbitMQ for background jobs; reach for Kafka when you need an event stream with replay and many independent consumers.

## 4. Celery Basics: Broker, Workers and Tasks

Celery is the most widely used Python distributed task queue.

```bash
pip install "celery[redis]"
```

Project layout (unverified locally):

```
proj/
  celery_app.py
  tasks.py
```

```python
# celery_app.py
from celery import Celery

app = Celery(
    "proj",
    broker="redis://localhost:6379/0",
    backend="redis://localhost:6379/1",   # result backend (optional)
    include=["tasks"],
)
app.conf.update(
    task_serializer="json",
    accept_content=["json"],              # never accept pickle
    result_serializer="json",
    timezone="UTC",
    enable_utc=True,
    task_acks_late=True,                  # ack after finishing: survive worker crashes
    worker_prefetch_multiplier=1,         # fair dispatch for long tasks
    task_time_limit=300,                  # hard kill
    task_soft_time_limit=240,             # raises SoftTimeLimitExceeded inside the task
)
```

```python
# tasks.py
from celery_app import app

@app.task
def add(x, y):
    return x + y

@app.task
def send_welcome_email(user_id: int) -> None:
    ...   # load the user by id, send the email
```

Run a worker and enqueue:

```bash
celery -A celery_app worker --loglevel=INFO --concurrency=4
```

```python
from tasks import add

result = add.delay(2, 3)            # shortcut for apply_async((2, 3))
print(result.id)                    # task id (UUID string)
print(result.get(timeout=10))       # 5 ; blocks - avoid in web requests
add.apply_async((2, 3), countdown=60)          # run in 60 s
add.apply_async((2, 3), queue="emails", expires=300)
```

Architecture:

```
web app --delay()--> [ Broker: Redis/RabbitMQ ] --> worker 1 (prefork pool)
                                                --> worker 2
                                      \
                                       results --> [ Result backend ]
```

Worker pools: `prefork` (default, multiprocessing, for CPU and general use), `threads`, `gevent`/`eventlet` (many concurrent I/O waits), `solo` (single, useful on Windows/debugging). Concurrency defaults to the number of CPU cores.

Task routing: send tasks to named queues so slow jobs cannot starve fast ones.

```python
app.conf.task_routes = {
    "tasks.send_welcome_email": {"queue": "emails"},
    "tasks.render_report": {"queue": "heavy"},
}
```

```bash
celery -A celery_app worker -Q emails --concurrency=8
celery -A celery_app worker -Q heavy --concurrency=2
```

Do not pass ORM objects or large payloads: pass identifiers and re-fetch. Tasks are **imported and run by the worker process**, so after changing code you must restart workers (use `watchfiles`/`--autoreload` only in development).

## 5. Celery Retries, Results and Task Options

### Retries

```python
import requests
from celery_app import app

@app.task(
    bind=True,
    autoretry_for=(requests.RequestException,),
    retry_backoff=True,          # 1s, 2s, 4s, 8s ... (exponential)
    retry_backoff_max=600,
    retry_jitter=True,           # randomize so retries do not all hit at once
    max_retries=5,
)
def deliver_webhook(self, url: str, payload: dict) -> int:
    resp = requests.post(url, json=payload, timeout=10)
    resp.raise_for_status()
    return resp.status_code
```

Manual control with `self.retry`:

```python
@app.task(bind=True, max_retries=3)
def charge(self, order_id: int):
    try:
        gateway.charge(order_id)
    except gateway.TemporaryError as exc:
        raise self.retry(exc=exc, countdown=2 ** self.request.retries * 30)
```

Only retry **transient** errors (timeouts, 5xx, rate limits). Retrying a validation error 5 times is wasted load.

### Results and states

States: `PENDING` (unknown or not yet run), `STARTED` (only if `task_track_started=True`), `RETRY`, `SUCCESS`, `FAILURE`, `REVOKED`.

```python
res = deliver_webhook.delay("https://example.com/hook", {"a": 1})
res.status          # 'PENDING' | 'SUCCESS' ...
res.ready()         # finished?
res.get(timeout=5)  # value, or raises the task's exception
```

Notes:

- Many tasks do not need results; use `ignore_result=True` (or `task_ignore_result=True`) to save backend load. Results expire (`result_expires`, default 1 day).
- Never call `.get()` inside another task (can deadlock); use chains/callbacks.
- For user-facing progress, store progress in your own DB/Redis (or `self.update_state(state="PROGRESS", meta={"done": 3, "total": 10})`) and expose a `/jobs/{id}` polling endpoint or push over WebSocket/SSE.

### Useful options

| Option | Purpose |
|---|---|
| `bind=True` | First argument `self` gives `self.request`, `self.retry` |
| `acks_late=True` | Ack after completion (at-least-once) |
| `rate_limit="10/m"` | Throttle task execution per worker |
| `time_limit` / `soft_time_limit` | Kill or warn long tasks |
| `queue`, `priority` | Routing |
| `name="billing.charge"` | Explicit task name (stable across refactors) |
| `reject_on_worker_lost=True` | Requeue if the worker process dies |
| `expires` | Drop if not started in time |

Monitoring: **Flower** (`celery -A celery_app flower`) gives a web dashboard; `celery -A celery_app inspect active`, `inspect stats`, and `celery -A celery_app purge` are CLI helpers.

## 6. Celery Beat and Canvas Workflows

### Beat (periodic tasks)

Beat is a scheduler process that enqueues tasks on a timetable. Run **exactly one** beat instance (two would double-schedule).

```python
from celery.schedules import crontab

app.conf.beat_schedule = {
    "cleanup-every-night": {
        "task": "tasks.cleanup_expired_sessions",
        "schedule": crontab(hour=3, minute=0),
    },
    "heartbeat-every-30s": {
        "task": "tasks.ping",
        "schedule": 30.0,
        "args": (),
    },
    "weekly-report": {
        "task": "tasks.send_weekly_report",
        "schedule": crontab(day_of_week="mon", hour=8, minute=30),
    },
}
```

```bash
celery -A celery_app beat --loglevel=INFO
# or embed in a worker for development only:
celery -A celery_app worker --beat --loglevel=INFO
```

`django-celery-beat` stores schedules in the Django DB so you can edit them in the admin. Always keep timezone explicit (`timezone="UTC"`) to avoid surprises with daylight saving.

### Canvas: composing tasks

| Primitive | Meaning |
|---|---|
| `signature` (`.s()`) | A task call with arguments, not yet executed |
| `chain` | Run in sequence, feeding each result into the next |
| `group` | Run in parallel |
| `chord` | A group, then a callback with all the results |
| `.si()` | Immutable signature (ignores the previous result) |
| `chunks`, `map`, `starmap` | Batch helpers |

```python
from celery import chain, group, chord
from tasks import fetch, parse, store, summarize

# chain: fetch -> parse -> store ; parse receives fetch's result as its first argument
chain(fetch.s("https://example.com/a"), parse.s(), store.s())()

# group: three downloads in parallel
group(fetch.s(u) for u in urls)()

# chord: when all fetches finish, summarize receives a list of results
chord(group(fetch.s(u) for u in urls))(summarize.s())

# pipe syntax
(fetch.s("https://example.com") | parse.s() | store.s()).delay()
```

Chords and groups that need results require a result backend. Keep canvas workflows for fan-out/fan-in jobs; for long multi-step business processes with human steps consider a workflow engine (Temporal, Airflow, Prefect) rather than deeply nested canvases.

## 7. Celery in Django and FastAPI

### Django

```python
# proj/celery.py
import os
from celery import Celery

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "proj.settings")
app = Celery("proj")
app.config_from_object("django.conf:settings", namespace="CELERY")   # reads CELERY_* settings
app.autodiscover_tasks()                                              # finds app/tasks.py

# proj/__init__.py
from .celery import app as celery_app
__all__ = ("celery_app",)
```

```python
# settings.py
CELERY_BROKER_URL = "redis://localhost:6379/0"
CELERY_RESULT_BACKEND = "redis://localhost:6379/1"
CELERY_TASK_SERIALIZER = "json"
CELERY_ACCEPT_CONTENT = ["json"]
```

```python
# orders/tasks.py
from celery import shared_task
from django.db import transaction

@shared_task(bind=True, autoretry_for=(Exception,), retry_backoff=True, max_retries=5)
def process_order(self, order_id):
    from .models import Order
    order = Order.objects.get(pk=order_id)
    ...

# in a view: enqueue AFTER the transaction commits, or the worker may not see the row
transaction.on_commit(lambda: process_order.delay(order.pk))
```

The `transaction.on_commit` detail is a very common bug source: enqueueing inside the transaction lets the worker run before the commit and fail with `DoesNotExist`.

### FastAPI

```python
from fastapi import FastAPI
from celery.result import AsyncResult
from celery_app import app as celery
from tasks import render_report

api = FastAPI()

@api.post("/reports", status_code=202)
def create_report(report_id: int):
    task = render_report.delay(report_id)
    return {"job_id": task.id, "status_url": f"/jobs/{task.id}"}

@api.get("/jobs/{job_id}")
def job_status(job_id: str):
    r = AsyncResult(job_id, app=celery)
    body = {"state": r.state}
    if r.successful():
        body["result"] = r.result
    elif r.failed():
        body["error"] = str(r.result)
    return body
```

The standard API shape for long jobs: respond `202 Accepted` with a job id and a status URL, let the client poll (or receive a WebSocket/SSE push), then fetch the finished resource.

## 8. RQ, Dramatiq and arq

Celery is powerful but large. Alternatives:

| Library | Broker | Style | Notes |
|---|---|---|---|
| **RQ** | Redis only | Very small and simple, sync | Workers fork per job; dashboard via `rq-dashboard`; good for small projects |
| **Dramatiq** | Redis or RabbitMQ | Reliable defaults (retries on, acks late), middleware | Cleaner than Celery with fewer foot-guns |
| **arq** | Redis only | **asyncio** native | Fits async FastAPI code; cron jobs built in |
| **Huey** | Redis/SQLite | Lightweight, includes scheduling | Easy for small apps |
| **Taskiq** | Many | asyncio-native, FastAPI-style dependency injection | Newer |
| **django-q2 / Django tasks** | Django DB/ORM | No extra broker | Convenient for small Django sites |

### RQ (unverified locally)

```python
# pip install rq
from redis import Redis
from rq import Queue, Retry

q = Queue("default", connection=Redis())
job = q.enqueue(send_email, "a@example.com", retry=Retry(max=3, interval=[10, 30, 60]))
print(job.id, job.get_status())      # queued -> started -> finished
```

```bash
rq worker default
```

Tasks are plain importable functions (the worker must be able to import `send_email`). `q.enqueue_in(timedelta(minutes=5), fn)` schedules later (needs `rq worker --with-scheduler`).

### Dramatiq

```python
# pip install "dramatiq[redis]"
import dramatiq
from dramatiq.brokers.redis import RedisBroker

dramatiq.set_broker(RedisBroker(url="redis://localhost:6379/0"))

@dramatiq.actor(max_retries=5, min_backoff=1000, max_backoff=60_000, time_limit=60_000)
def send_email(address: str) -> None: ...

send_email.send("a@example.com")
send_email.send_with_options(args=("a@example.com",), delay=5000)   # ms
```

```bash
dramatiq myapp.tasks
```

### arq (async)

```python
# pip install arq
from arq import create_pool, cron
from arq.connections import RedisSettings

async def download(ctx, url: str) -> int:
    session = ctx["session"]
    async with session.get(url) as r:
        return len(await r.read())

async def startup(ctx):
    import aiohttp
    ctx["session"] = aiohttp.ClientSession()

async def shutdown(ctx):
    await ctx["session"].close()

async def nightly(ctx): ...

class WorkerSettings:
    functions = [download]
    cron_jobs = [cron(nightly, hour=3, minute=0)]
    on_startup = startup
    on_shutdown = shutdown
    redis_settings = RedisSettings()
    max_tries = 5
    job_timeout = 300

# enqueue from FastAPI
async def enqueue():
    redis = await create_pool(RedisSettings())
    job = await redis.enqueue_job("download", "https://example.com")
```

```bash
arq myapp.WorkerSettings
```

Picking: Celery for large, feature-rich, multi-queue systems and Django ecosystems; Dramatiq for sane defaults; RQ for simplicity; arq/Taskiq when your codebase is async-first.

## 9. Task Queue Design: Idempotency, Retries and Dead Letters

Distributed systems deliver messages **at least once**, so a job may run twice (worker crash after doing work but before ack, a retry after a timeout, duplicate enqueue). Design for that.

### Idempotency

A job is idempotent if running it N times has the same effect as once.

Techniques:

1. **Natural idempotency**: `SET status = 'shipped'` rather than `increment`.
2. **State check**: load the row, skip if already done.
3. **Idempotency key + unique constraint**: record "job X applied" in the same DB transaction as the effect.
4. **Pass idempotency keys to external APIs** (Stripe's `Idempotency-Key` header).

```python
@app.task(bind=True, acks_late=True)
def fulfil_order(self, order_id: int):
    with transaction.atomic():
        order = Order.objects.select_for_update().get(pk=order_id)
        if order.status != "paid":          # already fulfilled or cancelled: safe no-op
            return "skipped"
        ship(order)
        order.status = "shipped"
        order.save(update_fields=["status"])
```

A unique-key dedupe table (pure SQL idea):

```sql
CREATE TABLE processed_events (event_id TEXT PRIMARY KEY, processed_at TIMESTAMPTZ DEFAULT now());
-- INSERT ... ON CONFLICT DO NOTHING ; if 0 rows inserted the event was already processed
```

### Retry policy

- Retry only transient failures, with exponential backoff and jitter, and a cap on attempts.
- Set timeouts on everything inside the task (HTTP, DB) so a hung call cannot occupy a worker forever.
- Distinguish **permanent** failures (bad input, 4xx) and fail fast without retry.

### Dead letters and poison messages

A poison message always fails; unlimited retries would loop forever. After the max retries, move it to a **dead letter queue** (RabbitMQ: a dead-letter exchange via `x-dead-letter-exchange`; SQS: a redrive policy with `maxReceiveCount`; Celery: handle with `on_failure`, or `task_reject_on_worker_lost`, and persist failures to a table; Dramatiq/RQ keep a failed set). Alert on DLQ depth and provide a way to replay after the bug is fixed.

```python
from celery import Task

class ReportingTask(Task):
    def on_failure(self, exc, task_id, args, kwargs, einfo):
        FailedJob.objects.create(task_id=task_id, name=self.name,
                                 args=repr(args), error=str(exc))

@app.task(base=ReportingTask, bind=True, max_retries=5, autoretry_for=(IOError,))
def ingest(self, path): ...
```

### Other design guidance

| Concern | Guidance |
|---|---|
| Payload | Small, JSON-serializable, IDs not objects; version the schema if it must survive deploys |
| Deploys | Old messages may reach new code (and vice versa): keep task signatures backward compatible |
| Ordering | Queues do not guarantee global order; use per-entity locking or a single partition key if order matters |
| Concurrency | Guard against two workers processing the same entity with `select_for_update`, advisory locks or a Redis lock |
| Backpressure | Monitor queue depth/age; autoscale workers; set `expires` on stale work |
| Long tasks | Split into chunks that checkpoint progress, so a retry resumes rather than restarts |
| Outbox pattern | To reliably "update DB and publish a message", write the message to an `outbox` table in the same transaction and let a relay publish it (avoids lost or phantom messages) |
| Observability | Log task id and correlation id; export metrics (queue length, task duration, failures); Sentry integration for errors |
| Security | JSON only; never unpickle (see the security note, file 23); protect the broker with passwords/TLS and network rules |

## 10. Scheduling: cron and APScheduler

### System cron

Simple and robust for scripts on a single host:

```
# m h dom mon dow  command
0 3 * * *  cd /srv/app && /srv/app/.venv/bin/python manage.py clearsessions >> /var/log/cleanup.log 2>&1
*/5 * * * * /srv/app/.venv/bin/python scripts/sync.py
```

Cron fields: minute, hour, day of month, month, day of week. Pitfalls: minimal `PATH`/env (use absolute paths), runs in the server's timezone, no overlap protection (use `flock -n /tmp/job.lock cmd`), and in containers or multi-instance deployments you would run it on every instance. Cloud alternatives: Kubernetes `CronJob`, ECS scheduled tasks, Cloud Scheduler, GitHub Actions `schedule`.

### APScheduler (in-process scheduler)

Verified locally with APScheduler 3.11.3 (an interval job fired twice in 2.5 seconds, and the crontab parse printed):

```python
import time
from apscheduler.schedulers.background import BackgroundScheduler
from apscheduler.triggers.cron import CronTrigger

fired = []
sched = BackgroundScheduler()
sched.add_job(lambda: fired.append(1), "interval", seconds=1)
sched.start()
time.sleep(2.5)
sched.shutdown()
print(len(fired))                              # 2
print(CronTrigger.from_crontab("0 3 * * *"))
# cron[month='*', day='*', day_of_week='*', hour='3', minute='0']
```

Triggers: `date` (once), `interval`, `cron`. Schedulers: `BlockingScheduler`, `BackgroundScheduler`, and `AsyncIOScheduler` (for FastAPI lifespan). Job stores (`SQLAlchemyJobStore`, Redis) persist jobs across restarts.

FastAPI lifespan integration (unverified locally):

```python
from contextlib import asynccontextmanager
from apscheduler.schedulers.asyncio import AsyncIOScheduler
from fastapi import FastAPI

scheduler = AsyncIOScheduler(timezone="UTC")

@asynccontextmanager
async def lifespan(app: FastAPI):
    scheduler.add_job(cleanup, "cron", hour=3, minute=0, id="cleanup", replace_existing=True)
    scheduler.start()
    yield
    scheduler.shutdown(wait=False)

app = FastAPI(lifespan=lifespan)
```

Warning: if you run 4 gunicorn/uvicorn workers or several containers, each process starts its own scheduler and the job fires 4 times. Run the scheduler in a **single dedicated process** (a separate "scheduler" container, Celery beat, or a Kubernetes CronJob), or use a distributed lock. APScheduler 4.x is a redesigned API (still pre-release at the time of writing); the code above targets 3.x.

## 11. Pub/Sub and Event-Driven Patterns

**Publish/subscribe**: publishers send messages to a *channel/topic*; every subscriber receives a copy; publishers do not know who listens. Unlike a work queue (each message processed by exactly one worker), pub/sub **broadcasts**.

Redis pub/sub (fire-and-forget; subscribers that are offline miss messages; unverified locally):

```python
import redis

r = redis.Redis()
ps = r.pubsub()
ps.subscribe("notifications")

r.publish("notifications", "order 42 shipped")   # from another process

for msg in ps.listen():
    if msg["type"] == "message":
        print(msg["data"])                       # b'order 42 shipped'
```

Options when you need durability: **Redis Streams** (`XADD`, `XREADGROUP`, consumer groups with acks), RabbitMQ fanout/topic exchanges, Kafka topics, SQS+SNS.

Typical uses:

- Fan out realtime events to WebSocket servers: every app instance subscribes to Redis, and relays messages to its own connected clients (this is what Django Channels' `channels_redis` layer does).
- Domain events: `OrderPlaced` consumed by email, inventory and analytics services independently.
- Cache invalidation across instances.

Pure-Python in-process pub/sub with `asyncio.Queue`, runs on 3.9 (verified logic):

```python
import asyncio
from collections import defaultdict

class Bus:
    def __init__(self):
        self.subs = defaultdict(list)

    def subscribe(self, topic):
        q = asyncio.Queue()
        self.subs[topic].append(q)
        return q

    async def publish(self, topic, msg):
        for q in self.subs[topic]:
            await q.put(msg)

async def main():
    bus = Bus()
    a, b = bus.subscribe("t"), bus.subscribe("t")
    await bus.publish("t", "hello")
    print(await a.get(), await b.get())    # hello hello

asyncio.run(main())
```

## 12. WebSockets with FastAPI and Django Channels

HTTP is request/response. A **WebSocket** is a persistent, full-duplex connection upgraded from HTTP (`ws://` / `wss://`) so either side can send messages any time: chat, live dashboards, collaborative editing, notifications, multiplayer games.

### FastAPI WebSocket

```python
# unverified locally
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

class ConnectionManager:
    def __init__(self):
        self.active: set[WebSocket] = set()

    async def connect(self, ws: WebSocket):
        await ws.accept()
        self.active.add(ws)

    def disconnect(self, ws: WebSocket):
        self.active.discard(ws)

    async def broadcast(self, message: str):
        for ws in list(self.active):
            try:
                await ws.send_text(message)
            except Exception:
                self.disconnect(ws)

manager = ConnectionManager()

@app.websocket("/ws/{room}")
async def chat(ws: WebSocket, room: str):
    await manager.connect(ws)
    try:
        while True:
            text = await ws.receive_text()
            await manager.broadcast(f"{room}: {text}")
    except WebSocketDisconnect:
        manager.disconnect(ws)
```

Browser client:

```js
const ws = new WebSocket("wss://example.com/ws/general");
ws.onmessage = (e) => console.log(e.data);
ws.onopen = () => ws.send("hello");
```

Real-world concerns:

| Concern | Guidance |
|---|---|
| **Authentication** | Browsers cannot set custom headers on `new WebSocket`. Use the session cookie (with an `Origin` check), a short-lived ticket token in the query string issued by an authenticated REST call, or a first message carrying the token. Validate `Origin` against an allowlist to prevent cross-site WebSocket hijacking |
| **Scaling** | The in-memory `ConnectionManager` only knows connections on this process. With multiple workers/instances, publish through Redis pub/sub (or Streams, NATS, Kafka) and let each process relay to its local sockets |
| **Proxies** | nginx needs `proxy_http_version 1.1; proxy_set_header Upgrade $http_upgrade; proxy_set_header Connection "upgrade";` and generous `proxy_read_timeout` |
| **Heartbeats** | Send ping/pong; close dead connections; handle reconnect with exponential backoff and resume on the client |
| **Backpressure** | A slow client must not block broadcasts; use per-connection queues with size limits |
| **Sync frameworks** | Flask needs extensions (`flask-sock`, Flask-SocketIO) and an appropriate server; WSGI-only servers do not handle WebSockets. Use ASGI (uvicorn/daphne/hypercorn) |
| **Message format** | JSON with a `type` field; validate with Pydantic like any input |

Socket.IO (`python-socketio`) adds rooms, automatic reconnection and fallbacks, at the cost of a custom protocol (clients must use a Socket.IO client).

### Django Channels

Channels adds ASGI, WebSocket consumers and channel layers to Django (unverified locally):

```bash
pip install channels channels-redis daphne
```

```python
# settings.py
INSTALLED_APPS = ["daphne", ..., "channels"]
ASGI_APPLICATION = "proj.asgi.application"
CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {"hosts": [("127.0.0.1", 6379)]},
    }
}
```

```python
# chat/consumers.py
import json
from channels.generic.websocket import AsyncWebsocketConsumer

class ChatConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        if not self.scope["user"].is_authenticated:      # AuthMiddlewareStack populates scope["user"]
            await self.close(code=4401)
            return
        self.group = f"chat_{self.scope['url_route']['kwargs']['room']}"
        await self.channel_layer.group_add(self.group, self.channel_name)
        await self.accept()

    async def disconnect(self, code):
        await self.channel_layer.group_discard(self.group, self.channel_name)

    async def receive(self, text_data=None, bytes_data=None):
        data = json.loads(text_data)
        await self.channel_layer.group_send(
            self.group, {"type": "chat.message", "text": data["text"]})

    async def chat_message(self, event):                 # "chat.message" -> chat_message
        await self.send(text_data=json.dumps({"text": event["text"]}))
```

```python
# proj/asgi.py
import os
from django.core.asgi import get_asgi_application
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "proj.settings")
django_asgi_app = get_asgi_application()

from channels.auth import AuthMiddlewareStack
from channels.routing import ProtocolTypeRouter, URLRouter
from channels.security.websocket import AllowedHostsOriginValidator
from chat.routing import websocket_urlpatterns

application = ProtocolTypeRouter({
    "http": django_asgi_app,
    "websocket": AllowedHostsOriginValidator(
        AuthMiddlewareStack(URLRouter(websocket_urlpatterns))),
})
```

```python
# chat/routing.py
from django.urls import re_path
from .consumers import ChatConsumer
websocket_urlpatterns = [re_path(r"ws/chat/(?P<room>\w+)/$", ChatConsumer.as_asgi())]
```

Send from regular Django code (a view or a Celery task) to push live updates:

```python
from asgiref.sync import async_to_sync
from channels.layers import get_channel_layer

def notify_room(room, text):
    async_to_sync(get_channel_layer().group_send)(
        f"chat_{room}", {"type": "chat.message", "text": text})
```

The `AllowedHostsOriginValidator` provides the Origin check; the channel layer provides cross-process group messaging.

## 13. Server-Sent Events and Long Polling

When the server only needs to push to the client (notifications, progress bars, live logs, LLM token streaming), SSE is simpler than WebSockets: plain HTTP, one-directional, automatic reconnection and `Last-Event-ID` resume in browsers via `EventSource`.

Wire format: `text/event-stream`, each event separated by a blank line:

```
id: 17
event: progress
data: {"done": 3, "total": 10}

```

FastAPI (unverified locally; `StreamingResponse` is core, `sse-starlette` adds a polished `EventSourceResponse`):

```python
import asyncio, json
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse

app = FastAPI()

async def progress_events(request: Request, job_id: str):
    done = 0
    while done < 10:
        if await request.is_disconnected():
            break
        done += 1
        yield f"id: {done}\nevent: progress\ndata: {json.dumps({'done': done})}\n\n"
        await asyncio.sleep(1)
    yield "event: complete\ndata: {}\n\n"

@app.get("/jobs/{job_id}/events")
async def events(request: Request, job_id: str):
    return StreamingResponse(
        progress_events(request, job_id),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},   # disable nginx buffering
    )
```

```js
const es = new EventSource("/jobs/abc/events", { withCredentials: true });
es.addEventListener("progress", (e) => console.log(JSON.parse(e.data)));
es.addEventListener("complete", () => es.close());
```

SSE gotchas: `EventSource` cannot set custom headers (so cookies or query tickets again), proxies must not buffer, HTTP/1.1 browsers limit about 6 connections per origin (HTTP/2 lifts this), and each open stream holds a connection (design capacity accordingly). Django sync views hold a worker per stream: use ASGI with async views.

### Long polling

The client sends a request; the server holds it open until data is available or a timeout (about 20 to 30 s) passes, then the client immediately re-requests. It works everywhere, including awkward proxies, at the cost of more request overhead.

```python
# FastAPI long poll (unverified locally)
import asyncio
from fastapi import FastAPI

app = FastAPI()
events: asyncio.Queue = asyncio.Queue()

@app.get("/poll")
async def poll():
    try:
        item = await asyncio.wait_for(events.get(), timeout=25)
        return {"event": item}
    except asyncio.TimeoutError:
        return {"event": None}        # client re-polls
```

| Technique | Direction | Complexity | Use when |
|---|---|---|---|
| Short polling | client pull on a timer | Lowest | Rare updates, simple needs (job status every 2 s) |
| Long polling | client pull, held open | Low | Legacy networks, fallback |
| SSE | server to client | Low-medium | Notifications, progress, streams |
| WebSocket | both ways | Medium-high | Chat, collaboration, games |

## 14. Sending Email

Always send email from a background job, and use a transactional provider in production (SendGrid, Amazon SES, Postmark, Mailgun, Resend) for deliverability. Configure SPF, DKIM and DMARC DNS records for your sending domain.

### smtplib and EmailMessage (stdlib)

Building a multipart message (verified locally):

```python
from email.message import EmailMessage

m = EmailMessage()
m["From"] = "noreply@example.com"
m["To"] = "user@example.com"
m["Subject"] = "Welcome"
m.set_content("Plain text version")
m.add_alternative("<p>HTML <b>version</b></p>", subtype="html")
print(m.get_content_type(), [p.get_content_type() for p in m.iter_parts()])
# multipart/alternative ['text/plain', 'text/html']
```

Attachments and sending (the send part needs a real SMTP server; unverified locally):

```python
import smtplib, ssl
from pathlib import Path

data = Path("invoice.pdf").read_bytes()
m.add_attachment(data, maintype="application", subtype="pdf", filename="invoice.pdf")

ctx = ssl.create_default_context()
with smtplib.SMTP("smtp.example.com", 587, timeout=15) as s:
    s.starttls(context=ctx)            # upgrade to TLS before logging in
    s.login(SMTP_USER, SMTP_PASSWORD)
    s.send_message(m)
```

Use port 587 with STARTTLS or 465 with `smtplib.SMTP_SSL`. For local development run a catcher such as Mailpit or `python -m aiosmtpd -n -l localhost:1025` (aiosmtpd package) and point your app at it.

Header injection: never place unvalidated user input in headers like `Subject` or `To` with raw newlines; `EmailMessage` rejects embedded newlines in headers.

### FastAPI-Mail

```python
# pip install fastapi-mail   (unverified locally)
from fastapi_mail import ConnectionConfig, FastMail, MessageSchema, MessageType

conf = ConnectionConfig(
    MAIL_USERNAME="user", MAIL_PASSWORD="pass", MAIL_FROM="noreply@example.com",
    MAIL_PORT=587, MAIL_SERVER="smtp.example.com",
    MAIL_STARTTLS=True, MAIL_SSL_TLS=False, USE_CREDENTIALS=True,
)

async def send_welcome(to: str):
    msg = MessageSchema(subject="Welcome", recipients=[to],
                        body="<p>Hello</p>", subtype=MessageType.html)
    await FastMail(conf).send_message(msg)
```

### SendGrid

```python
# pip install sendgrid   (unverified locally)
import os
from sendgrid import SendGridAPIClient
from sendgrid.helpers.mail import Mail

message = Mail(from_email="noreply@example.com", to_emails="user@example.com",
               subject="Welcome", html_content="<p>Hello</p>")
resp = SendGridAPIClient(os.environ["SENDGRID_API_KEY"]).send(message)
print(resp.status_code)      # 202 on accepted
```

### Django

```python
# settings.py (dev: print to console)
EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
# prod: django.core.mail.backends.smtp.EmailBackend + EMAIL_HOST, EMAIL_PORT, EMAIL_USE_TLS...
from django.core.mail import send_mail, EmailMultiAlternatives
send_mail("Subject", "Body", "from@example.com", ["to@example.com"])
```

`django-anymail` plugs SendGrid, SES, Postmark and others into the same `send_mail` API.

Practice: render templates with Jinja2/Django templates (HTML + text), include an unsubscribe link for marketing mail, handle bounces/complaints via provider webhooks, make email tasks idempotent (store "sent" status) so retries do not double-send, and never send real mail from tests (use the locmem backend/mocks).

## 15. Handling File Uploads

Uploads combine many risks: size, type spoofing, storage, path traversal, malware, and memory. Basic flow:

```
client --multipart/form-data--> API: validate, stream to storage, save metadata row
                                -> enqueue processing job (thumbnails, virus scan)
```

FastAPI (needs `pip install python-multipart`; unverified locally):

```python
import uuid
from pathlib import Path
from fastapi import FastAPI, File, HTTPException, UploadFile

app = FastAPI()
UPLOAD_DIR = Path("uploads"); UPLOAD_DIR.mkdir(exist_ok=True)
MAX_BYTES = 5 * 1024 * 1024
ALLOWED = {"image/jpeg": ".jpg", "image/png": ".png", "image/webp": ".webp"}

@app.post("/avatar", status_code=201)
async def upload_avatar(file: UploadFile = File(...)):
    if file.content_type not in ALLOWED:
        raise HTTPException(415, "Unsupported media type")
    name = f"{uuid.uuid4().hex}{ALLOWED[file.content_type]}"    # never trust file.filename
    dest = UPLOAD_DIR / name
    size = 0
    with dest.open("wb") as out:
        while chunk := await file.read(1024 * 1024):            # stream in 1 MiB chunks
            size += len(chunk)
            if size > MAX_BYTES:
                out.close(); dest.unlink(missing_ok=True)
                raise HTTPException(413, "File too large")
            out.write(chunk)
    return {"file": name, "size": size}
```

Checklist:

- Enforce the size limit at the **proxy** too (nginx `client_max_body_size 5m;`) so huge bodies are rejected before reaching Python.
- `content_type` comes from the client; verify the real content (magic bytes via `python-magic`, or open it with Pillow and catch errors).
- Re-encode images with Pillow to strip malicious payloads and EXIF (including GPS).
- Random stored names, outside the web root, no execute permissions. Serve via a static file handler or signed URL.
- Large files: upload **directly to object storage** with presigned URLs (section 17) rather than proxying through your API.
- Django: `FileField`/`ImageField`, `DATA_UPLOAD_MAX_MEMORY_SIZE`, `FILE_UPLOAD_MAX_MEMORY_SIZE`, storage backends via `django-storages`.
- Antivirus (ClamAV) scan in a worker for user-shared files.
- Resumable uploads for big files: tus protocol or S3 multipart upload.

## 16. Image Processing with Pillow and PDF Generation

### Pillow

```bash
pip install Pillow
```

Verified locally with Pillow 11.3.0:

```python
from PIL import Image, ImageOps
import io

img = Image.new("RGB", (1200, 800), (200, 50, 50))     # stand-in for Image.open(path)
img.thumbnail((300, 300))                               # in-place, keeps aspect ratio
print(img.size)                                         # (300, 200)

buf = io.BytesIO()
img.save(buf, "WEBP", quality=80)
print(buf.tell() > 0)                                   # True

square = ImageOps.fit(Image.new("RGB", (1200, 800)), (256, 256))   # crop to exact size
print(square.size)                                      # (256, 256)
```

A realistic upload processor:

```python
from PIL import Image, ImageOps

def make_variants(src, dest_dir, sizes=(64, 256, 1024)):
    with Image.open(src) as im:
        im = ImageOps.exif_transpose(im)          # apply camera rotation
        im = im.convert("RGB")                    # drop alpha / palette modes for JPEG
        for s in sizes:
            variant = im.copy()
            variant.thumbnail((s, s))
            variant.save(f"{dest_dir}/{s}.webp", "WEBP", quality=80)
```

Notes: `Image.open` is lazy (reads the header only); call `.load()` or operate on it to decode. Set `Image.MAX_IMAGE_PIXELS` awareness: Pillow raises `DecompressionBombError` for huge pixel counts, a defense against decompression bombs, so catch it and return 400. Save to a new file (re-encoding strips embedded junk). Do image work in a background job; CPU-bound Pillow calls release the GIL for many operations but still occupy a worker. Alternatives: `pyvips` (faster, lower memory), or a CDN with on-the-fly resizing (Cloudflare Images, imgix, Thumbor).

### PDF generation

| Approach | Library | Best for |
|---|---|---|
| HTML/CSS to PDF | **WeasyPrint** | Invoices and reports designed in HTML templates (Jinja2 + CSS); needs system libs (Pango) |
| HTML to PDF via browser | Playwright/Chromium `page.pdf()` | Pixel-perfect modern CSS, heavier |
| Programmatic drawing | **ReportLab** | Precise layout, charts; recent ReportLab releases require Python 3.10+ (confirmed locally: it refused to import on 3.9) |
| Simple documents | **fpdf2** | Lightweight, pure Python |
| Read/merge/split PDFs | `pypdf` | Manipulating existing PDFs |

```python
# WeasyPrint + Jinja2 invoice (unverified locally)
from jinja2 import Environment, FileSystemLoader
from weasyprint import HTML

env = Environment(loader=FileSystemLoader("templates"), autoescape=True)   # autoescape: XSS-safe
html = env.get_template("invoice.html").render(customer="Acme", items=items, total=total)
HTML(string=html).write_pdf("invoice-1042.pdf")
```

```python
# ReportLab (needs Python 3.10+; unverified locally)
from reportlab.pdfgen import canvas
c = canvas.Canvas("hello.pdf")
c.drawString(72, 720, "Invoice #1042")
c.save()
```

Generate PDFs in a background task, store them in object storage, and notify/link the user when ready (the `202 + status URL` pattern from section 7). Escape user data inserted into HTML templates (the Jinja2 `autoescape=True` above), and never let user-controlled HTML fetch internal URLs (WeasyPrint/Chromium follow `src` links: an SSRF vector; restrict with a custom URL fetcher).

## 17. S3 Storage with boto3 and Presigned URLs

Object storage (Amazon S3, Cloudflare R2, MinIO, Backblaze B2 and others with S3-compatible APIs) is the right home for user uploads: durable, cheap, scalable, and off your app server's disk (which is ephemeral in containers).

```bash
pip install boto3
```

Basic operations (unverified locally; needs credentials and a bucket):

```python
import boto3
from botocore.config import Config
from botocore.exceptions import ClientError

s3 = boto3.client("s3", region_name="eu-west-1", config=Config(signature_version="s3v4"))
BUCKET = "my-app-uploads"

s3.upload_file("local.jpg", BUCKET, "avatars/42.jpg",
               ExtraArgs={"ContentType": "image/jpeg"})          # handles multipart for large files
s3.download_file(BUCKET, "avatars/42.jpg", "copy.jpg")
s3.put_object(Bucket=BUCKET, Key="notes/a.txt", Body=b"hello", ContentType="text/plain")
obj = s3.get_object(Bucket=BUCKET, Key="notes/a.txt")
print(obj["Body"].read())                                         # b'hello'

try:
    s3.head_object(Bucket=BUCKET, Key="missing")
except ClientError as e:
    if e.response["Error"]["Code"] == "404":
        print("not found")

s3.delete_object(Bucket=BUCKET, Key="notes/a.txt")
```

Credentials: use IAM roles (ECS task role, EC2 instance profile, Lambda role), environment variables or `~/.aws/credentials`; **never hard-code keys**. Use a least-privilege policy limited to the bucket/prefix.

### Presigned URLs

A presigned URL is a time-limited URL signed with your credentials that lets someone perform one specific operation without having AWS credentials.

**Download** a private object:

```python
url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": BUCKET, "Key": "reports/2025-01.pdf"},
    ExpiresIn=300,                                   # seconds
)
```

**Direct browser upload** (the file never touches your API server):

```python
post = s3.generate_presigned_post(
    Bucket=BUCKET,
    Key="uploads/user42/avatar.png",
    Fields={"Content-Type": "image/png"},
    Conditions=[["content-length-range", 1, 5 * 1024 * 1024],
                {"Content-Type": "image/png"}],
    ExpiresIn=300,
)
# return post["url"] and post["fields"] to the browser
```

```js
const form = new FormData();
Object.entries(post.fields).forEach(([k, v]) => form.append(k, v));
form.append("file", fileInput.files[0]);          // file must be the LAST field
await fetch(post.url, { method: "POST", body: form });
```

Typical flow:

```
1. Client -> API: "I want to upload avatar.png (image/png, 120 KB)"
2. API: authenticate, authorize, validate type/size, generate key (user42/uuid.png),
        create DB row status=pending, return presigned POST
3. Client -> S3 directly: uploads the file
4. S3 -> (event notification / client callback) -> API or worker: mark row ready,
        trigger thumbnail/scan job
```

Remember the S3 bucket needs a **CORS configuration** allowing your frontend origin for the browser upload, and `PUT` presigned URLs (via `generate_presigned_url("put_object", ...)`) are an alternative that requires the client to send the exact same Content-Type used when signing.

Other S3 practices: keep buckets private (Block Public Access on) and serve through signed URLs or CloudFront; enable server-side encryption and versioning; set lifecycle rules (expire temp uploads, move old data to cheaper tiers); never use user-supplied names as keys directly (prefix with user/tenant and a UUID); for async code use `aioboto3`; for tests use `moto` to mock AWS or MinIO in Docker; `django-storages` (`S3Storage`) abstracts storage in Django.

## Quick Cheat Sheet

| Need | Tool | Key lines |
|---|---|---|
| Tiny best-effort post-response work | FastAPI `BackgroundTasks` | `background.add_task(fn, *args)` |
| Durable jobs, retries, schedules | Celery | `@app.task(bind=True, autoretry_for=(E,), retry_backoff=True)`; `task.delay(...)` |
| Simple Redis queue | RQ | `Queue(connection=Redis()).enqueue(fn, ...)`; `rq worker` |
| Reliable defaults | Dramatiq | `@dramatiq.actor(max_retries=5)`; `fn.send(...)` |
| Async-native queue | arq / Taskiq | `WorkerSettings`, `await redis.enqueue_job("fn", ...)` |
| Periodic tasks | Celery beat, cron, k8s CronJob, APScheduler | Single scheduler process only |
| Compose tasks | Celery canvas | `chain`, `group`, `chord`, `.s()`, `.si()` |
| Long job API | `202 Accepted` + job id + status endpoint | Poll or push (SSE/WS) |
| Safe jobs | Idempotency, state checks, backoff+jitter, DLQ, JSON serializer | `acks_late=True`, IDs only |
| Django + Celery | `transaction.on_commit(lambda: task.delay(pk))` | Avoid races with uncommitted rows |
| Pub/sub | Redis pub/sub (ephemeral), Streams/RabbitMQ/Kafka (durable) | Scale WebSockets across instances |
| Bidirectional realtime | FastAPI `@app.websocket`, Django Channels | Authenticate, check Origin, scale via Redis |
| Server push only | SSE (`text/event-stream`, `EventSource`) | Disable proxy buffering |
| Fallback | Long polling | Timeout 25 s, re-poll |
| Email | `EmailMessage` + `smtplib` (587 STARTTLS), provider APIs | Send from a worker; SPF/DKIM/DMARC |
| Uploads | Stream, size-limit, real type check, random names | Proxy limit too |
| Images | `Image.open`, `exif_transpose`, `thumbnail`, `save("WEBP")` | Catch `DecompressionBombError` |
| PDFs | WeasyPrint (HTML), ReportLab (3.10+), fpdf2 | Generate in a worker |
| Object storage | `boto3.client("s3")`, `generate_presigned_url`, `generate_presigned_post` | Direct browser upload, IAM roles |

## Practice Questions

**1. Give three reasons FastAPI `BackgroundTasks` is not a replacement for Celery.**

<details>
<summary>Answer</summary>

It runs inside the web process, so it is lost if that process restarts or crashes (not durable); it has no retries, scheduling, results or monitoring; and CPU-heavy work competes with request handling and cannot be scaled independently. It is suited only for small best-effort work after the response.

</details>

**2. What do `acks_late=True` and `worker_prefetch_multiplier=1` change in Celery, and what does `acks_late` imply for your task code?**

<details>
<summary>Answer</summary>

`acks_late` acknowledges the message after the task finishes instead of before, so a message is redelivered if the worker dies mid-task (at-least-once delivery). Prefetch multiplier 1 stops a worker from reserving many messages ahead, which distributes long tasks fairly. Because a task may run more than once, the task must be idempotent.

</details>

**3. A Django view creates an `Order` inside `transaction.atomic()` and calls `process_order.delay(order.id)` before the block exits. The worker sometimes raises `DoesNotExist`. Why, and what is the fix?**

<details>
<summary>Answer</summary>

The worker can pick up the message before the transaction commits, so the row is not yet visible. Enqueue after commit with `transaction.on_commit(lambda: process_order.delay(order.id))` (or an outbox pattern for stronger guarantees).

</details>

**4. Explain idempotency and give two techniques to make a "charge the customer" job safe to run twice.**

<details>
<summary>Answer</summary>

An idempotent operation has the same effect whether run once or many times. For charging: send an idempotency key (for example the order id) to the payment API so duplicates are ignored, and/or check and update the order state under a row lock (`select_for_update`, skip if already `paid`), or insert a unique "processed event" record in the same transaction as the effect.

</details>

**5. What is a dead letter queue, and when should a message go there rather than be retried?**

<details>
<summary>Answer</summary>

A DLQ holds messages that could not be processed successfully, so they do not block the queue or retry forever. Messages go there after exceeding the retry limit or for permanent failures (invalid payload, poison messages). You alert on its depth, investigate, fix the bug and replay the messages.

</details>

**6. Your FastAPI app runs under 4 uvicorn workers with an in-process APScheduler job. What goes wrong and how do you fix it?**

<details>
<summary>Answer</summary>

Each worker process starts its own scheduler, so the job fires 4 times per schedule. Run the scheduler in exactly one dedicated process (a separate container, Celery beat, or a Kubernetes CronJob), or guard the job with a distributed lock.

</details>

**7. Compare WebSockets, SSE and long polling, and name two scaling concerns for WebSockets.**

<details>
<summary>Answer</summary>

WebSockets are full duplex over a persistent connection (chat, collaboration); SSE is one-way server push over plain HTTP with built-in reconnect (notifications, progress); long polling holds a request open until data or timeout and works everywhere but is the least efficient. WebSocket scaling concerns: connections live in one process so cross-instance broadcast needs a shared pub/sub (Redis channel layer); and proxies need upgrade headers and timeouts, plus authentication/Origin checks and heartbeats.

</details>

**8. Why should uploaded files be given generated names, and which three checks belong on an image upload endpoint?**

<details>
<summary>Answer</summary>

The client file name may contain path traversal, collide with other files, or carry an executable extension, so store under a random UUID name with an allowlisted extension. Checks: enforce a maximum size (at the proxy and while streaming), verify the real content type (magic bytes or by decoding with Pillow, not the client header), and re-encode/strip metadata; also store outside the web root.

</details>

**9. Describe the presigned POST flow for browser uploads to S3 and its advantages.**

<details>
<summary>Answer</summary>

The client asks the API for permission; the API authenticates the user, validates the intended type and size, picks a key, and returns the URL and fields from `generate_presigned_post` (with conditions such as `content-length-range` and an expiry). The browser uploads straight to S3 (file field last). Afterwards S3 events or a client callback trigger processing. Benefits: no file bytes through your servers, less bandwidth and memory, scalability, and credentials never reach the client.

</details>

**10. A 202-style long job API: describe the endpoints and states a client sees for a report generation task.**

<details>
<summary>Answer</summary>

`POST /reports` validates input, enqueues the job and returns `202 Accepted` with a job id and status URL. `GET /jobs/{id}` returns the state (`PENDING`/`STARTED`/`PROGRESS`/`SUCCESS`/`FAILURE`), optional progress, and on success a link to the result (for example a presigned download URL); alternatively the client subscribes to an SSE or WebSocket stream for push updates. On failure return a safe error message; results and job records expire after a retention period.

</details>
