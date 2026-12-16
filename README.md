# CronRadar for Celery

Connect Celery Beat once to monitor tasks scheduled with `crontab(...)`. CronRadar records task starts, completions and failures. Beat intervals and solar schedules require manual reporting.

Built on top of the [`cronradar`](https://pypi.org/project/cronradar) base SDK.

## Install

```bash
pip install cronradar-celery
# or
poetry add cronradar-celery
# or
uv add cronradar-celery
```

Python 3.8+ supported. Celery 5.2.2+.

## Setup

Set `CRONRADAR_API_KEY` in the environment for Beat and its workers. The base SDK sends requests to `https://cron.life` with a five-second timeout.

```bash
export CRONRADAR_API_KEY=ck_app_xxxxxxxxxxxxxxxxxxxx
```

Or pass it explicitly to `setup_cronradar(...)`:

```python
setup_cronradar(app, api_key='ck_app_xxxxxxxxxxxxxxxxxxxx')
```

Get the API key from the CronRadar dashboard at [app.cronradar.com](https://app.cronradar.com) under your application's settings. API keys have the form `ck_app_<random>`.

Create a separate CronRadar application and API key for production, staging, and development. Store the key in the deployment platform's secret manager; never commit it, print it, or reuse a production key outside production.

Call setup on each Celery app at worker / Beat startup. Repeated setup on the same app is safe, and callbacks remain connected for the worker's lifetime. Tasks from apps that have not been configured and CronRadar's own reconciliation task are ignored.

The API key is process-wide. Use separate worker processes for deployments that report to different CronRadar applications or accounts.

## Quickstart

Add this after configuring `app.conf.beat_schedule`. Import the configured app in both the Beat and worker processes.

```python
from cronradar_celery import setup_cronradar

setup_cronradar(app)
```

For a new project, this example defines one Beat entry and its task.

```python
from celery import Celery
from celery.schedules import crontab
from cronradar_celery import setup_cronradar

app = Celery('myapp', broker='redis://localhost:6379/0')

# Configure your Beat schedule as usual
app.conf.beat_schedule = {
    'send-daily-report': {
        'task': 'tasks.send_daily_report',
        'schedule': crontab(hour=8, minute=0),  # 8am daily
    },
}

@app.task(name='tasks.send_daily_report')
def send_daily_report():
    return 'Report complete'

setup_cronradar(app)
```

That's it. On worker / Beat startup, the integration:

- Walks every entry in `app.conf.beat_schedule`
- Pre-syncs each scheduled task to CronRadar (so they appear in the dashboard immediately)
- Translates `crontab(...)` schedules into standard 5-field POSIX cron
- Connects to Celery's `task_prerun`, `task_success`, and `task_failure` signals to record `start` / `complete` / `fail` per execution

From 0.1.5, overlapping tasks get separate rows in run history. Retries share a row and include their attempt number, even when the worker changes. CronRadar derives an opaque run ID from the Celery task ID automatically. If you set task IDs yourself, use a distinct ID for each new execution.

## Decorators

### Opt out per task

Decorate a Celery task with `@skip_monitor` to exclude it from auto-monitoring.

> **Order matters:** `@app.task` must come *first* (outermost), `@skip_monitor` second. Celery resolves the outer decorator at registration time; reversing the order breaks task discovery.

```python
from cronradar_celery import skip_monitor

@app.task
@skip_monitor
def internal_cleanup():
    # not monitored — internal/maintenance tasks you don't need alerts for
    pass
```

### Custom monitor keys

Monitor keys default to the Celery task name (lowercased, dots → dashes). Override the task name itself if you need a different key:

```python
@app.task(name='critical-payment-processor')
def process_payments():
    # registered in CronRadar as "critical-payment-processor"
    pass
```

The integration uses `task.name` as the monitor key. A key longer than 100 characters keeps its first 91 characters and ends with a hyphen and 8 hex characters of its SHA-256, so it stays stable and distinct.

## Reference

### `setup_cronradar(app, api_key=None)`

Wires the integration to a Celery app. Call it at application startup; repeated calls for the same app do not duplicate callbacks or discovery.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `app` | `celery.Celery` | yes | The Celery app instance. |
| `api_key` | `str` | optional | API key. Falls back to `CRONRADAR_API_KEY` env var if omitted. |

What it does:

1. Reads `app.conf.beat_schedule` and pre-syncs each entry to CronRadar.
2. Connects signal handlers (`task_prerun`, `task_success`, `task_failure`) for lifecycle tracking.

Idempotent — safe to call multiple times if you have multiple Celery apps.

Grace period is configured per-monitor on CronRadar (default 60 seconds; set via the dashboard).

### Decorators

| Decorator | Purpose |
|---|---|
| `@skip_monitor` | Exclude this task from monitoring even if it has a Beat schedule. |

`@skip_monitor` must be placed **after** `@app.task`:

```python
@app.task
@skip_monitor
def internal_cleanup():
    return 'done'
```

### Schedule translation

The integration accepts these schedule types in `beat_schedule`. Celery itself does not accept a cron string there; write `crontab(...)` instead.

| Beat schedule | Translated to CronRadar |
|---|---|
| `crontab(hour=8, minute=0)` | `0 8 * * *` |
| `crontab(hour=8, minute=0, day_of_week='mon-fri')` | `0 8 * * 1-5` |
| `crontab(minute='*/15', hour='9-17')` | `*/15 9-17 * * *` |

Each synced monitor carries `dayMatching: "both"`, because Celery's `crontab` runs a task only on days that match both day-of-month and day-of-week, so CronRadar expects runs the same way.

Interval schedules (`timedelta(...)`, a number of seconds, or `schedule(run_every=...)`) run relative to when Beat started, and `solar(...)` schedules follow the sun, so neither has a five-field cron form. The integration logs a warning to stderr and that task is not monitored; write it as `crontab(...)` to monitor it. Other tasks continue normally.

Celery evaluates a crontab in `app.conf.timezone` (UTC by default), or in the zone a crontab's `nowfun` returns. The integration sends the expression unchanged and CronRadar evaluates it in the CronRadar application's time zone, so set that zone to match. When Celery's zone is not UTC, or a crontab has a custom `nowfun`, the integration logs a reminder to stderr.

## Configuration

| Environment variable | Required | Default | Purpose |
|---|---|---|---|
| `CRONRADAR_API_KEY` | yes | — | API key from the CronRadar dashboard. Format `ck_app_xxxxx`. |

## Error handling

The integration upholds the same hard guarantees as the base SDK:

1. **Never raises to user code.** Network errors, timeouts, 4xx/5xx responses — all caught and logged. A failing CronRadar API must not break a Celery task.
2. **Never alters task execution.** The integration uses Celery signals; it never modifies task state, results, or retry behavior. If your task raises, Celery's normal retry/error policy runs unchanged.

What this looks like at runtime:

| Situation | SDK behavior | Celery behavior |
|---|---|---|
| CronRadar API unreachable | Logs once; returns | Task runs and is marked SUCCESS/FAILURE normally |
| Sync on startup fails for one task | Logs; continues | Other tasks sync; worker starts |
| Per-task ping fails | Logs; returns | Task state unchanged |
| User task raises | Records `fail_job` with exception message | Celery applies retry/error policy |
| Beat schedule not translatable | Warns; that task is not monitored | Beat still triggers it normally |

## Troubleshooting

### Tasks aren't showing up in the CronRadar dashboard

1. **Confirm `setup_cronradar(app)` is called once** — typically right after `app = Celery(...)` and after `app.conf.beat_schedule = {...}` is set.
2. **Confirm tasks are in `app.conf.beat_schedule`.** Tasks invoked via `task.delay(...)` are not periodic and are not auto-monitored. Use the base [`cronradar`](https://pypi.org/project/cronradar) SDK to instrument those manually.
3. **Check `CRONRADAR_API_KEY`** — see "401 Unauthorized" in stderr if it's missing or wrong.
4. **Verify Beat is actually running.** Without Beat, no schedule fires, and CronRadar will eventually alert "monitor never executed."

### `@skip_monitor` doesn't seem to apply

Decorator order. The outer decorator must be `@app.task`:

```python
# correct
@app.task
@skip_monitor
def my_task():
    return 'done'

# wrong — Celery never registers this as a task
@skip_monitor
@app.task
def my_task():
    return 'done'
```

### Some tasks log "schedule not translatable"

You're using a `solar(...)` schedule, an interval schedule (`timedelta`, seconds, or `schedule(run_every=...)`), or a custom Beat schedule class. These can't be expressed in standard cron. Rewrite the schedule as `crontab(...)`, or wrap the task body manually with the base SDK.

### My task is `@app.task(name='my.dotted.name')` — what's the monitor key?

The monitor key matches Celery's task name, normalized to lowercase with dots replaced by dashes: `my.dotted.name` becomes `my-dotted-name`. Override with `@monitor(key='explicit-key')` to make it whatever you want.

### How do I migrate from `setup_cronradar(app, mode='all')`?

Earlier versions accepted a `mode` argument with values like `'all'` and `'opt-in'`. The current model is `MonitorAll` (always) plus `@skip_monitor` to opt out. Migration:

1. Drop the `mode` argument from `setup_cronradar()` calls.
2. Add `@skip_monitor` to any task that was previously *not* covered under `mode='opt-in'`.

The `mode` argument is removed in this version; passing it raises `TypeError`, which is intentional — agents reading old snippets get a clear signal to update.

## Verification

1. Deploy or restart both the Celery worker and Beat after calling `setup_cronradar(app)`.
2. Confirm the periodic task appears in the intended CronRadar application with its Beat schedule.
3. Run the task through Celery and confirm a terminal `success` or `failed` result; discovery alone is not activation.
4. Use CronRadar's guided reliability drill to verify notification delivery without changing the production task.

To test authentication and outbound HTTPS without printing the key:

```bash
printf 'user = "%s:"\n' "$CRONRADAR_API_KEY" | curl --fail-with-body --silent --show-error --max-time 5 -K - "https://cron.life/api/v1/sync/status"
```

## Migration

If upgrading from selective or `mode='all'` setup, remove the mode argument and call `setup_cronradar(app)` once. All Beat-scheduled tasks are monitored by default; keep `@skip_monitor` only on intentional opt-outs. Deploy, confirm one reconciled registry and terminal run, then remove any old manual heartbeats that use the same task key.

## Links

- **Documentation:** [docs.cronradar.com/integrations/celery](https://docs.cronradar.com/integrations/celery)
- **Monitoring overview:** [cronradar.com/celery](https://cronradar.com/celery)
- **Agent-friendly index:** [docs.cronradar.com/llms.txt](https://docs.cronradar.com/llms.txt)
- **OpenAPI spec:** [docs.cronradar.com/openapi.json](https://docs.cronradar.com/openapi.json)
- **PyPI:** [pypi.org/project/cronradar-celery](https://pypi.org/project/cronradar-celery)
- [Celery source](https://github.com/notinferred/cronradar-celery)
- **Base SDK:** [pypi.org/project/cronradar](https://pypi.org/project/cronradar)
- **Support:** support@cronradar.com

## License

© 2026 [CronRadar](https://cronradar.com) · MIT — see [LICENSE](./LICENSE).
