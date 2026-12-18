# scheduling and commands

- [scheduling and commands](#scheduling-and-commands)

  - [introduction](#introduction)

  - [defining schedules](#defining-schedules)

    - [the schedule file](#the-schedule-file)
    - [scheduling commands](#scheduling-commands)
    - [scheduling closures](#scheduling-closures)

  - [frequency options](#frequency-options)

    - [preset intervals](#preset-intervals)
    - [custom intervals](#custom-intervals)

  - [creating commands](#creating-commands)

    - [the command class](#the-command-class)
    - [generating commands](#generating-commands)
    - [running commands](#running-commands)

  - [how the scheduler works](#how-the-scheduler-works)

    - [automatic startup](#automatic-startup)
    - [execution and rescheduling](#execution-and-rescheduling)
    - [manual execution](#manual-execution)
    - [inspecting scheduled tasks](#inspecting-scheduled-tasks)

  - [error handling](#error-handling)

<a name="introduction"></a>

## introduction

dframework includes a built in task scheduler that lets you define recurring background tasks directly in your application code. instead of configuring system level cron jobs on your server, you define your schedule in a single file and the framework handles the rest. tasks can be references to command classes or inline functions.

the scheduler starts automatically when the application boots and runs for the lifetime of the process. each task is executed in the main thread synchronously in an isolated context and automatically rescheduled after completion.

<a name="defining-schedules"></a>

## defining schedules

<a name="the-schedule-file"></a>

### the schedule file

your schedule is defined in `console/Schedule.js` at the root of your project. this file exports a default function that receives the `Scheduler` instance. you use the scheduler's `command()` method to register tasks and chain a frequency method.

```javascript
export default function (scheduler) {
  scheduler.command('CleanupExpiredSessions').daily();
  scheduler.command('SyncExternalData').everyFifteenMinutes();
  scheduler.command('GenerateSitemaps').weekly();
}
```

the framework automatically detects this file on startup and begins executing the defined schedule.

<a name="scheduling-commands"></a>

### scheduling commands

when you pass a string to `scheduler.command()`, the scheduler resolves it as a command file in your `console/commands` directory, checking both `${name}.js` and `${name}Command.js`. the file must export a default class with a `handle()` method.

```javascript
scheduler.command('PruneOldLogs').daily();
scheduler.command('Report').args(['--format=pdf', 'sales']).daily();
```

this resolves `console/commands/PruneOldLogs.js` or `console/commands/PruneOldLogsCommand.js`, instantiates the class, and calls its `handle()` method at the specified interval. chaining `.args(argsArray)` forwards arguments and options to the command instance.

<a name="scheduling-closures"></a>

### scheduling closures

for simple tasks that don't warrant a dedicated command file, you can pass an inline function directly.

```javascript
export default function (scheduler) {
  scheduler.command(async () => {
    const result = await DB.table('sessions')
      .where('expires_at', '<', Date.now())
      .delete();
    Log.info(`pruned ${result.affectedRows} expired sessions`);
  }).everyThirtyMinutes();
}
```

<a name="frequency-options"></a>

## frequency options

<a name="preset-intervals"></a>

### preset intervals

the scheduler provides a set of human readable preset interval methods that you chain after `command()`.

| method                  | interval   |
| ----------------------- | ---------- |
| `everyMinute()`         | 60 seconds |
| `everyFiveMinutes()`    | 5 minutes  |
| `everyTenMinutes()`     | 10 minutes |
| `everyFifteenMinutes()` | 15 minutes |
| `everyThirtyMinutes()`  | 30 minutes |
| `hourly()`              | 1 hour     |
| `daily()`               | 24 hours   |
| `weekly()`              | 7 days     |

```javascript
scheduler.command('HeartbeatCheck').everyMinute();
scheduler.command('CacheWarmer').hourly();
scheduler.command('WeeklyDigest').weekly();
```

<a name="custom-intervals"></a>

### custom intervals

for intervals not covered by the presets, use the `every()` method with a duration in milliseconds.

```javascript
scheduler.command('PollExternalApi').every(45000);
scheduler.command('RotateApiKeys').every(12 * 60 * 60 * 1000);
```

intervals cannot exceed 2147483647 milliseconds (approximately 24.8 days) due to node 32 bit integer timeout limits. for intervals exceeding this duration (such as monthly or quarterly jobs), configure a system cron job to run the command on demand using `dstrn run <command>`.

<a name="creating-commands"></a>

## creating commands

<a name="the-command-class"></a>

### the command class

a command is a class stored in the `console/commands` directory. it must export a default class with an `async handle(args, options)` method. the `handle` method contains the logic that will be executed when the command runs.

```javascript
export default class PruneOldLogsCommand {
  async handle(args, options) {
    const cutoff = new Date();
    cutoff.setDate(cutoff.getDate() - 30);
    await DB.table('logs').where('created_at', '<', cutoff).delete();
    Log.info('old logs pruned');
  }
}
```

scheduled command instances provide argument helpers (`this.option()`, `this.hasOption()`, `this.argument()`, `this.options`, `this.arguments`, `this.rawArgs`). the scheduler builds the argument list by merging the inline parts of the command string with the explicit `.args([...])` array, appended after them, and forwards both to `handle(cmdArgs, cmdInstance.options)`. a command scheduled with no inline arguments and no `.args()` therefore runs with empty arguments, while manual execution via `dstrn run` forwards the given arguments and options (`handle(rawArgs, options)`).

<a name="generating-commands"></a>

### generating commands

you can scaffold a new command file using the cli.

```bash
dstrn make:command PruneOldLogs
```

this creates `console/commands/PruneOldLogsCommand.js` with the correct boilerplate structure (the generator automatically appends the `Command` suffix if omitted).

<a name="running-commands"></a>

### running commands

you can execute any scheduled command on demand using the `run` cli command:

```bash
dstrn run PruneOldLogs
```

when executed manually via `dstrn run`, additional arguments and options passed after the command name are forwarded to `handle(args, options)` and accessible through `this.option()` and `this.argument()`. when triggered by the automated scheduler, the inline command string parts and any `.args([...])` values are merged and forwarded the same way, so a bare scheduled command runs with empty arguments. dframework reports elapsed execution time upon completion.

<a name="how-the-scheduler-works"></a>

## how the scheduler works

<a name="automatic-startup"></a>

### automatic startup

when the application starts, the framework checks for a `console/Schedule.js` file. if it exists, the framework imports it, passes a new `Scheduler` instance, and calls `scheduler.start()` after all tasks are registered. each registered task is scheduled to run after its configured interval elapses and then rescheduled continuously.

<a name="execution-and-rescheduling"></a>

### execution and rescheduling

when a task's interval elapses, the scheduler calls the task's handler (either a command class or an inline function). in debug mode, the scheduler logs the execution start and duration upon completion (`[scheduler] running scheduled task: <task>`, `[scheduler] scheduled task <task> completed in <duration>ms`). rescheduling is anchored to a slot grid rather than to completion time: the next run is the scheduled slot after the previous slot, and missed slots are skipped instead of drifting later every cycle. the `daily` and `weekly` presets are calendar based, advancing the date by one or seven days until the slot is in the future. the next run is scheduled using `setTimeout`.

<a name="manual-execution"></a>

### manual execution

you can programmatically trigger any registered scheduled task by name using `scheduler.run()`.

```javascript
await app.scheduler.run('CleanupExpiredSessions');
```

this immediately executes the task once on demand without modifying its scheduled recurrence timer. `run()` resolves `true` when the task executed and `false` when it was skipped because the task was already running.

<a name="inspecting-scheduled-tasks"></a>

### inspecting scheduled tasks

to inspect registered tasks, intervals, next expected run timestamps, and last exit statuses from the cli:

```bash
dstrn schedule:list
dstrn schedule:list --json
```

<a name="error-handling"></a>

## error handling

> [!NOTE]
> errors thrown by scheduled tasks are logged and isolated. a failing task is automatically rescheduled without affecting other tasks or interrupting the server.

```
[scheduler] scheduled task PruneOldLogs failed after 12ms: ER_NO_SUCH_TABLE: Table 'logs' doesn't exist
```

if the task itself causes an unexpected error during the scheduling phase, a separate catch logs it and prevents the error from propagating to the main process.
