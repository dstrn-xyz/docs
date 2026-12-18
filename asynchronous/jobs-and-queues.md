# jobs and queues

- [jobs and queues](#jobs-and-queues)
  - [introduction](#introduction)
  - [creating jobs](#creating-jobs)
    - [the job class](#the-job-class)
    - [generating jobs](#generating-jobs)
  - [dispatching jobs](#dispatching-jobs)
    - [from controllers](#from-controllers)
    - [from anywhere](#from-anywhere)
    - [from the command line](#from-the-command-line)
    - [payload data](#payload-data)
  - [the job facade](#the-job-facade)
    - [request tracking and logging correlation](#request-tracking-and-logging)
  - [how the worker pool works](#how-the-worker-pool-works)
    - [worker isolation](#worker-isolation)
    - [concurrency limits](#concurrency-limits)
    - [automatic queuing](#automatic-queuing)
  - [job lifecycle](#job-lifecycle)
    - [bootstrapping](#bootstrapping)
    - [database access](#database-access)
    - [broadcasting from jobs](#broadcasting-from-jobs)
    - [error handling](#error-handling)
  - [configuration](#configuration)
    - [dispatch controls and database queue](#dispatch-controls-and-database-queue)
    - [running queue workers](#running-queue-workers)
    - [inspecting queue status](#inspecting-queue-status)

<a name="introduction"></a>

## introduction

dframework includes a native background job queue that runs jobs in isolated worker threads. jobs are dispatched from your application code and executed asynchronously without blocking the main http process. this is ideal for sending emails, processing images, syncing external apis, or any task that should not delay the user's response.

> [!NOTE]
> the queue system requires no external dependencies like redis or a separate queue server. it runs entirely within the node.js runtime using the built in `worker_threads` module.

<a name="creating-jobs"></a>

## creating jobs

<a name="the-job-class"></a>

### the job class

a job is a class stored in the `jobs` directory at the root of your project. every job must export a default class with a `handle(payload)` method. the `handle` method receives the payload that was passed when the job was dispatched and contains the actual work to be performed.

```javascript
import User from '../models/User.js';

export default class SendWelcomeEmailJob {
  async handle(payload) {
    const user = await User.find(payload.userId);
    await Mail.to(user.email).send('welcome', { name: user.name });
  }
}
```

the `handle` method can be asynchronous. the worker waits for the returned promise to resolve before reporting completion.

<a name="job-configuration"></a>

### job configuration

jobs can define default execution options as static properties directly on the class. these apply automatically whenever the job is dispatched unless overridden at the call site.

```javascript
export default class ProcessVideoJob {
  static timeout = 30000;
  static tries = 3;
  static backoff = 1000;

  async handle(payload) {
    await this.transcode(payload.videoId);
  }
}
```

| property  | type     | default | description                                                                 |
| --------- | -------- | ------- | --------------------------------------------------------------------------- |
| `timeout` | `number` | `60000` | execution timeout in milliseconds; workers exceeding this timeout terminate |
| `tries`   | `number` | `1`     | maximum attempt count before the job is marked as failed                    |
| `backoff` | `number` | `1000`  | exponential backoff base delay in milliseconds between retry attempts       |

> [!NOTE]
> with the `sync` queue driver the `timeout` races the handler and abandons the in flight promise when it fires: the attempt is reported as a timeout failure and retries can start, but the abandoned handler keeps running detached in process and may still complete its side effects. with the worker drivers (`memory`, `database`) a timed out worker is terminated instead.

<a name="generating-jobs"></a>

### generating jobs

you can scaffold a new job file using the cli.

```bash
dstrn make:job SendWelcomeEmailJob
```

this creates a `jobs/SendWelcomeEmailJob.js` file with the correct boilerplate structure.

<a name="dispatching-jobs"></a>

## dispatching jobs

<a name="from-controllers"></a>

### from controllers

the most common way to dispatch a job is from a controller after handling the user's request.

```javascript
export default class RegistrationController {
  async register(req) {
    const user = await User.create(req.body);
    Job.dispatch('SendWelcomeEmailJob', { userId: user.id });
    return redirect('/dashboard');
  }
}
```

with the `memory` and `database` drivers, `Job.dispatch()` is non blocking: it immediately returns control to the controller while the job executes in a background worker thread. with the `sync` driver the job runs in process on the main thread and `dispatch()` returns the execution promise, so `await` it there if completion matters.

<a name="from-anywhere"></a>

### from anywhere

the `Job` facade is available globally without imports. you can dispatch jobs directly from controllers, middleware, socket event handlers, other jobs, or scheduled commands:

```javascript
Job.dispatch('SyncInventoryJob', { warehouseId: 3 });
```

<a name="from-the-command-line"></a>

### from the command line

you can also dispatch a job from the command line using the `dstrn dispatch` command. this is useful for testing jobs during development or running one off tasks manually.

```bash
dstrn dispatch SendWelcomeEmailJob --payload '{"userId": 1}'
```

the `--payload` flag accepts a json string that is parsed and passed to the job's `handle` method. if omitted, the job receives an empty object. you can also pass an optional `--tracking-id` flag to assign a correlation id to the job instance. the command bootstraps the full application context including database connectivity and all framework globals, exactly as a worker thread does. execution time is reported on completion.

```bash
dstrn dispatch SendWelcomeEmailJob --payload '{"userId": 1}' --tracking-id 'custom-correlation-id'
```

```bash
dstrn dispatch CleanupExpiredSessionsJob
```

file names ending with `.js` are also accepted to facilitate shell tab completion:

```bash
dstrn dispatch CleanupExpiredSessionsJob.js
```

<a name="payload-data"></a>

### payload data

the second argument to `Job.dispatch()` is a plain javascript object that will be serialized to json and passed to the job's `handle` method. keep payloads small and serializable. pass identifiers rather than full objects.

```javascript
Job.dispatch('ProcessImageJob', {
  imageId: upload.id,
  operations: ['resize', 'compress'],
  quality: 85
});
```

<a name="the-job-facade"></a>

## the job facade

the `Job` global is a proxy facade that delegates to the application's `Queue` instance. it is automatically registered when the application boots and is available in the global scope.

```javascript
Job.dispatch('JobName', { key: 'value' });
```

`Job.dispatch()` accepts an optional third argument for execution options (overriding any static properties defined on the job class):

```javascript
Job.dispatch('ProcessVideoJob', { videoId: 42 }, {
  timeout: 30000,
  tries: 3,
  backoff: 1000
});
```

| option       | type      | default     | description                                                                 |
| ------------ | --------- | ----------- | --------------------------------------------------------------------------- |
| `timeout`    | `number`  | `60000`     | execution timeout in milliseconds; workers exceeding this timeout terminate |
| `tries`      | `number`  | `1`         | maximum attempt count before the job is marked as failed                    |
| `backoff`    | `number`  | `1000`      | exponential backoff base delay in milliseconds between retry attempts       |
| `trackingId` | `string`  | `inherited` | correlation identifier automatically inherited from tracked requests        |
| `log`        | `boolean` | `inherited` | whether to output dispatch and completion logs at info level in production  |

<a name="request-tracking-and-logging"></a>

### request tracking and logging correlation

when background jobs are dispatched from incoming http requests, the framework automatically correlates the job execution with the initiating request:

1. **request tracking (`.track()`)**: if the dispatching route has `.track()` enabled or global tracking is active, the job automatically inherits the correlation id. inside the job class, the id is accessible via `this.trackingId` (or `this.requestId`). all logs emitted inside the job handler (`Log.info()`, `Log.error()`) are automatically prefixed with `[<trackingId>]`. sub jobs dispatched from within the worker thread inherit the same correlation id.
2. **route logging (`.log()`)**: by default, job dispatch and completion logs run at `debug` level to avoid production log noise. if the dispatching route is marked with `.log()`, dispatch and completion are logged at `info` level instead, making them visible in production logs.
3. **combined `.track()` and `.log()`**: when both modifiers are active, job dispatch and completion logs are output at `info` level with the `[<trackingId>]` correlation prefix.
4. **snapshot visibility**: when a request snapshot is captured via `Tracker.capture()`, all background jobs dispatched during that request are recorded under the `jobs` array with their names and correlation ids.

if you attempt to use the `Job` facade before the application has initialized, it will throw a descriptive error.

<a name="how-the-worker-pool-works"></a>

## how the worker pool works

<a name="worker-isolation"></a>

### worker isolation

jobs run in a persistent, reusable pool of `Worker` threads from node `worker_threads`, not in a fresh thread per job. a worker is spawned lazily when capacity is needed, initializes a minimal application instance that includes database connectivity, configuration loading, and all framework globals without starting an http server, then returns to the idle pool after each job and is reused for the next dispatch. this means your job code can use the exact same apis as your controllers including the `DB` facade, `Config`, model classes, and all helper functions.

<a name="concurrency-limits"></a>

### concurrency limits

the queue enforces a maximum number of concurrent workers. by default, up to four jobs can run simultaneously. if all worker slots are occupied when a new job is dispatched, the job is placed in an in memory queue and will be executed as soon as a worker becomes available.

the maximum worker count is configurable through the `queue.maxWorkers` or `app.queue.maxWorkers` configuration key.

<a name="automatic-queuing"></a>

### automatic queuing and persistent worker pool

when the worker pool is at capacity, additional dispatched jobs are automatically buffered in an internal queue. workers in dframework operate within a persistent worker thread pool:

1. on demand execution: worker threads are spawned lazily when jobs are dispatched via `Job.dispatch()`. applications that never dispatch background jobs incur zero worker overhead.
2. persistent execution: when jobs exist, worker threads boot the application environment and database pool once and stay alive in the idle pool. subsequent jobs are picked up immediately by warm workers without thread creation or isolate boot delay.
3. automatic dequeuing: as each worker finishes its job, it picks up the next buffered job from the internal queue, or returns to the idle pool ready for future dispatches.
4. fault recovery: if an unhandled fatal error or process crash occurs inside a worker thread, the worker cleans up and exits, and a replacement worker is spawned to continue processing pending tasks.

<a name="job-lifecycle"></a>

## job lifecycle

<a name="bootstrapping"></a>

### bootstrapping

when a persistent worker thread boots, it performs the following steps:

1. loads environment variables and configuration files from the project
2. initializes an application instance with database connection and global facades
3. signals readiness to the main process and waits for dispatched jobs
4. upon receiving a job, imports the job class from the `jobs` directory
5. instantiates the job class and validates the `handle` method
6. invokes `handle(payload)` with the serialized payload
7. reports success or failure with execution duration back to the main thread
8. returns to the idle worker pool to immediately accept subsequent jobs

<a name="database-access"></a>

### database access

jobs have full access to the database through the same `DB` facade and model classes available in controllers. each worker thread establishes its database connection pool during initialization. the pool stays open across job executions for the worker lifetime and tears down cleanly when the worker exits or the queue drains.

```javascript
export default class CleanupExpiredSessionsJob {
  async handle(payload) {
    const cutoff = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000);
    await DB.table('sessions').where('updated_at', '<', cutoff).delete();
  }
}
```

<a name="broadcasting-from-jobs"></a>

### broadcasting from jobs

jobs can dispatch real time websocket events and update component state on connected clients using the global `Socket` facade. because jobs run inside dedicated worker threads, `Socket.broadcast()` and `Socket.setState()` automatically relay messages over the internal worker channel to the main process, which broadcasts them to connected browsers.

```javascript
export default class GenerateReportJob {
  async handle(payload) {
    Socket.broadcast('report:progress', { percent: 25 });

    const report = await this.generate(payload.reportId);
    Socket.broadcast('report:progress', { percent: 100 });

    Socket.broadcast('report:ready', {
      reportId: report.id,
      downloadUrl: `/reports/${report.id}/download`
    });

    Socket.setState('#report-banner', {
      status: 'complete',
      reportId: report.id
    });
  }
}
```

no external message brokers (such as redis) are required. the worker thread communicates directly with the primary server instance.

<a name="error-handling"></a>

### error handling

if a job's `handle` method throws an error, a structured error message containing the error name, message, stack trace, and execution duration is sent back to the main thread. the worker thread survives the error: it reports the failure, returns to the idle pool, and is reused for the next job. its cleanup function runs only when the queue drains or the worker exits.

normal failures are logged per attempt. a failed attempt that will be retried logs `[job] [<jobName>] attempt <n> failed, retrying in <delay>ms: <error>`. a job that exhausts its attempts logs `[job] [<jobName>] failed permanently after <attempts> attempts` on the database driver (the error goes to the `failed_jobs` record), while the memory driver appends a colon and the error info to that same line.

the `[job] [<jobName>] failed after <duration>ms:` format with error info is emitted only on the memory driver when a failure message arrives with no current job tracked:

```
[job] [SendWelcomeEmailJob] failed after 1847ms:
Error: SMTP connection refused
    at Mail.send (core/mail/Mailer.js:243)
    at SendWelcomeEmailJob.handle (jobs/SendWelcomeEmailJob.js:12)
```

if the worker thread itself crashes (for example due to an out of memory condition), the main thread receives an `error` event and logs the crash. the worker slot is freed and the next queued job is processed normally. database connections are automatically released when the worker process terminates.

<a name="configuration"></a>

## configuration

the queue system reads its configuration from the `queue` or `app.queue` config namespace.

| key                                    | type     | default    | description                                                                             |
| -------------------------------------- | -------- | ---------- | --------------------------------------------------------------------------------------- |
| `queue.driver` / `app.queue.driver`           | `string` | `'memory'` | queue driver: `'sync'`, `'memory'`, or `'database'`                                      |
| `queue.maxWorkers` / `app.queue.maxWorkers`       | `number` | `4`        | maximum number of concurrent worker threads (`0` pauses the queue: dispatch still accepts jobs, but no worker runs them, including already warm pools) |
| `queue.timeout` / `app.queue.timeout`          | `number` | `60000`    | default job execution timeout in milliseconds, applied by every driver including `sync`                                           |
| `queue.bootstrapTimeout` / `app.queue.bootstrapTimeout` | `number` | `30000`    | maximum time in milliseconds to wait for a spawned worker to finish bootstrapping |
| `queue.shutdownTimeout` / `app.queue.shutdownTimeout`  | `number` | `30000`    | maximum time in milliseconds to wait for active jobs to finish during graceful shutdown |
| `queue.pollInterval` / `app.queue.pollInterval`     | `number` | `1000`     | polling interval in milliseconds when database queue is idle                            |
| `queue.retryAfter` / `app.queue.retryAfter`       | `number` | `90000`    | maximum time in milliseconds before stalled reserved jobs are reclaimed                |

when using a dedicated `config/queue.js` file, export options directly:

```javascript
// config/queue.js
import { Env } from 'dframework';

export default {
  driver: Env.value('QUEUE_DRIVER', 'memory'),
  maxWorkers: Env.value('QUEUE_MAX_WORKERS', 4),
  timeout: Env.value('QUEUE_TIMEOUT', 60000),
  bootstrapTimeout: Env.value('QUEUE_BOOTSTRAP_TIMEOUT', 30000),
  shutdownTimeout: Env.value('QUEUE_SHUTDOWN_TIMEOUT', 30000),
  pollInterval: Env.value('QUEUE_POLL_INTERVAL', 1000),
  retryAfter: Env.value('QUEUE_RETRY_AFTER', 90000)
};
```

if configuring within `config/app.js`, wrap the options under the `queue` key:

```javascript
// config/app.js
export default {
  queue: {
    driver: Env.value('QUEUE_DRIVER', 'memory'),
    maxWorkers: Env.value('QUEUE_MAX_WORKERS', 4)
  }
};
```

<a name="dispatch-controls-and-database-queue"></a>

### dispatch controls and database queue

dispatching supports delay and retries:

```javascript
Job.dispatch('SendWelcomeEmailJob', { userId: user.id }, {
  delay: 60, // delay execution by 60 seconds
  retry: 3,  // maximum 3 retry attempts
  queue: 'emails'
});
```

the `queue` option applies only to the `database` driver, which honors named queues. the default `memory` driver ignores it (as does `sync`), so named queue routing requires the database driver.

when using the `database` driver, jobs are atomically reserved via database queries with automatic exponential backoff scheduling. permanently failing jobs are recorded in the `failed_jobs` table. when an intermediate attempt fails and retries remain, the queue emits a `job:retry` event (`{ job, error, attempt, delay }`) before scheduling the next attempt.

the `jobs` and `failed_jobs` tables are created automatically by the database queue driver upon dispatch or reservation, requiring no manual migration files. when using the database driver, `Job.dispatch()` returns a promise that resolves once the record is inserted. in asynchronous handlers, await the call to ensure the job is committed to storage before responding. if inserting the record fails, the database driver logs the failure and `dispatch()` resolves `false` instead of throwing.

<a name="running-queue-workers"></a>

### running queue workers

to process queued background jobs as a dedicated worker process, use the `queue:work` command (note that `queue:work` operates on persistent queue drivers such as `database`; when using the default `memory` driver, pass `--driver=database` or configure `QUEUE_DRIVER=database` in `.env`):

```bash
dstrn queue:work
```

you can specify a target queue name, driver, or run a single job:

```bash
dstrn queue:work --queue=emails --driver=database
dstrn queue:work --once
```

<a name="inspecting-queue-status"></a>

### inspecting queue status

to inspect worker pool health, pending/reserved job counts, retry backoffs, and failed jobs, use `queue:status`:

```bash
dstrn queue:status
dstrn queue:status --queue=emails --json
```