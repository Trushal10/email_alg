---
story_id: 3-3
epic_id: 3
title: Scheduled Jobs via Laravel Scheduler
status: done
created: 2026-05-29
implementation_target: taskflow/
---

# Story 3.3: Scheduled Jobs via Laravel Scheduler

**Epic:** 3 — Queue & Background Processing Infrastructure
**Phase:** 3 (MVP)

## User Story

As a **developer**,
I want **a Laravel scheduler entry that runs scheduled tasks every minute, with a heartbeat that proves the tick is alive**,
so that **recurring jobs (daily reports, cleanup, scheduled campaign sends) fire automatically and operators can monitor scheduler liveness**.

## Acceptance Criteria

1. **Cron-driven scheduler is documented.** The story file's "Deploy Notes" section provides copy-paste cron and Supervisor snippets for both the cron + `schedule:run` pattern and the `schedule:work` long-running pattern. The architecture's existing decisions (§3.5: Ubuntu + Supervisor) are honoured.
2. **A scheduler heartbeat exists.** A new artisan command `scheduler:heartbeat` writes the current ISO 8601 UTC timestamp to the cache key `scheduler:heartbeat` with a 10-minute TTL.
3. **The heartbeat is registered.** `bootstrap/app.php`'s `withSchedule()` registers `scheduler:heartbeat` at `everyMinute()`, named `scheduler-heartbeat`, with `withoutOverlapping()`.
4. **Schedule registration is verifiable.** A feature test enumerates `app(Schedule::class)->events()` and asserts both `queue-prune-failed-jobs` (from story 3-2) and `scheduler-heartbeat` are present with the expected cron expressions (`0 0 * * *` and `* * * * *` respectively).
5. **Heartbeat command is unit-tested.** A unit test invokes `Artisan::call('scheduler:heartbeat')` and asserts the cache key was written with a parseable ISO 8601 UTC timestamp within the last 5 seconds.
6. **No regression.** `composer test` stays green; `phpunit.xml`'s `QUEUE_CONNECTION=sync` and `CACHE_STORE=array` are preserved.

## Scope Decisions

- **Heartbeat command, not closure.** `bootstrap/app.php`'s `withSchedule()` could call a closure (`$schedule->call(fn () => Cache::put(...))`), but closures aren't serializable for `onOneServer()` / `withoutOverlapping()` properly, and they don't show up cleanly in `schedule:list`. A tiny artisan command (`scheduler:heartbeat`) is the idiomatic choice and matches story 3-2's `queue:prune-failed` pattern.
- **Cache, not DB.** Heartbeat is a high-frequency idempotent write. Cache with a 10-minute TTL (>> the every-minute cadence) catches dead-scheduler situations within 10 minutes of failure. In production the cache store is Redis (story 3-1), already required.
- **No new health endpoint in this story.** A `GET /up/scheduler` endpoint that surfaces the heartbeat freshness is nice infrastructure but exceeds AC scope. It belongs in story 3-5 (queue health metrics) or a Phase 10 dashboard endpoint. Logged to the improvements backlog instead.
- **No `App\Console\Kernel::schedule()` file.** Laravel 12's idiom is `withSchedule()` in `bootstrap/app.php`. The PRD/epic AC1 mentions `App\Console\Kernel::schedule()` which is Laravel 10 vintage — the `withSchedule()` callback is the modern equivalent and was already used in story 3-2. We continue with `withSchedule()`.
- **No code-side enforcement of cron-running.** The OS cron entry and Supervisor program are deploy artifacts. The heartbeat + tests prove the *Laravel side* is healthy; the cron/Supervisor side is observed via the heartbeat freshness alarm in production.
- **`withoutOverlapping()` not `onOneServer()`.** The heartbeat is idempotent — if two app servers both write the same cache key, the latest wins, which is exactly the semantic we want. `onOneServer()` would require a lockable cache store (Redis/DB/memcached) — already required in production, but `phpunit.xml`'s `array` cache store doesn't support locks. Using `withoutOverlapping()` makes the schedule construction work in the test env.

## Files to Add / Modify

```
taskflow/
├── app/Console/Commands/
│   └── RecordSchedulerHeartbeatCommand.php           # ADD: writes cache key with timestamp
├── bootstrap/
│   └── app.php                                       # MODIFY: register heartbeat task in withSchedule()
└── tests/
    ├── Unit/Console/Commands/
    │   └── RecordSchedulerHeartbeatCommandTest.php   # ADD: cache write verified
    └── Feature/Console/
        └── ScheduleRegistrationTest.php              # ADD: both tasks registered at correct cadence
```

No new packages. No frontend changes. No migrations. No route changes.

## Tasks / Subtasks

- [x] **Task 1: Heartbeat command** (AC: 2)
  - [x] Create `app/Console/Commands/RecordSchedulerHeartbeatCommand.php` with `protected $signature = 'scheduler:heartbeat'`, `protected $description = 'Write a heartbeat marker so operators can verify the Laravel scheduler is alive.'`. In `handle()`: `Cache::put('scheduler:heartbeat', \Illuminate\Support\Carbon::now()->utc()->toIso8601String(), 600);` (10 min TTL). Return `self::SUCCESS`.

- [x] **Task 2: Register heartbeat in schedule** (AC: 3)
  - [x] Edit `bootstrap/app.php` — inside the existing `withSchedule()` callback, after the `queue:prune-failed` registration, add: `$schedule->command('scheduler:heartbeat')->everyMinute()->name('scheduler-heartbeat')->withoutOverlapping();`.

- [x] **Task 3: Unit test heartbeat command** (AC: 5)
  - [x] Create `tests/Unit/Console/Commands/RecordSchedulerHeartbeatCommandTest.php` extending `Tests\TestCase` (not raw PHPUnit — it needs Laravel app booting for `Artisan::call` and `Cache::get`).
  - [x] Use `Cache::shouldReceive('put')` OR simply call `Cache::flush()` then `Artisan::call('scheduler:heartbeat')` then assert `Cache::get('scheduler:heartbeat')` is a non-empty string parseable as a `Carbon` timestamp within 5 seconds of `now()`.

- [x] **Task 4: Feature test schedule registration** (AC: 4)
  - [x] Create `tests/Feature/Console/ScheduleRegistrationTest.php` extending `Tests\TestCase`.
  - [x] Resolve `$schedule = $this->app->make(\Illuminate\Console\Scheduling\Schedule::class);` and `$events = $schedule->events();`.
  - [x] Assert there is an event whose `description` (or `command`) contains `queue:prune-failed --hours=720` with cron `0 0 * * *` (daily midnight).
  - [x] Assert there is an event whose `description` contains `scheduler:heartbeat` with cron `* * * * *` (every minute).
  - [x] Helpful API: each `Event` has `->command` (artisan command string) and `->expression` (cron expression).

- [x] **Task 5: Verify build + tests**
  - [x] `php artisan config:clear && php artisan test --filter='RecordSchedulerHeartbeatCommandTest|ScheduleRegistrationTest'` → green.
  - [x] `php artisan schedule:list` → both tasks appear with their cadence (smoke check only, not part of CI).
  - [x] `composer test` → full suite green.
  - [x] `npm run build` → clean (no frontend changes; this is a no-op smoke check).

## Dev Notes

### Existing State

- Laravel 12 uses `withSchedule(function (Schedule $schedule) { ... })` in `bootstrap/app.php` for task registration. Story 3-2 already added a `withSchedule()` call registering `queue:prune-failed --hours=720` daily ([taskflow/bootstrap/app.php:31-35](taskflow/bootstrap/app.php#L31-L35)). This story adds a second task to the same callback.
- There is no `app/Console/Kernel.php` in Laravel 12 — that file was removed in favour of the `withSchedule()` callback. Do NOT create one.
- `app/Console/Commands/` does not exist yet — create it for the heartbeat command.
- `routes/console.php` exists but only registers the demo `inspire` command ([routes/console.php:6-8](taskflow/routes/console.php#L6-L8)). Don't modify it; use a dedicated command class instead (matches Laravel 12 best practice and gives a clean `schedule:list` row).
- Laravel 12 auto-discovers commands from `app/Console/Commands/` — no explicit registration needed in `bootstrap/app.php`.

### Architecture Compliance

- §3.5 [architecture.md#L200-L203] — Ubuntu LTS + Nginx + PHP-FPM + Supervisor; Supervisor manages Horizon workers and scheduled queue runners. ✅ Deploy notes below honour this exactly.
- §4 naming patterns — command class is `RecordSchedulerHeartbeatCommand` (PascalCase verb-noun); artisan signature is `scheduler:heartbeat` (colon-separated kebab convention used by Laravel core commands). ✅
- CLAUDE.md hard rules — queue-first (the heartbeat is sync intentionally — it's a metadata write, not work), no business logic in controllers (no controller here), no monolithic files. ✅

### Library / Version Pins

- `laravel/framework: ^12.0` — `withSchedule(Closure)` signature: `function (\Illuminate\Console\Scheduling\Schedule $schedule)`.
- `laravel/horizon: ^5.47` — Horizon is unrelated to the Laravel scheduler. Horizon manages queue workers; the scheduler is for `php artisan schedule:run`. They coexist.
- `Illuminate\Console\Scheduling\Schedule::events(): Event[]` — public API for enumerating registered tasks in tests.

### Test Strategy

- The unit test for `RecordSchedulerHeartbeatCommand` uses the project's `Tests\TestCase` base (Laravel-aware) so `Artisan::call(...)` and the cache facade work without manual bootstrapping. The default cache store in `phpunit.xml` is `array`, which is per-test-process — `Cache::flush()` is unnecessary but harmless.
- The feature test for schedule registration enumerates `$schedule->events()` and inspects each `\Illuminate\Console\Scheduling\Event`. Each event exposes `->command` (string like `"'/usr/bin/php' 'artisan' queue:prune-failed --hours=720"` — note the binary path prefix) and `->expression` (the cron expression). Assert via `str_contains($event->command, 'queue:prune-failed')` and `str_contains($event->command, 'scheduler:heartbeat')` — substring match is more robust than equality across PHP binary paths.
- The schedule expression test asserts `$event->expression === '0 0 * * *'` for `daily()` and `$event->expression === '* * * * *'` for `everyMinute()`. These are the literal cron strings Laravel emits for these helpers.
- Do not attempt to run `php artisan schedule:run` in tests — it's not deterministic and depends on wall-clock time.

### Deploy Notes (ops handoff — go in this story file, not a new doc)

**Option A — Cron + `schedule:run` (recommended for VMs / bare-metal):**

```cron
# crontab -e on the app host (or in /etc/cron.d/taskflow):
* * * * * cd /var/www/taskflow && /usr/bin/php artisan schedule:run >> /dev/null 2>&1
```

This single cron line ticks Laravel's scheduler every minute. It runs `schedule:run` synchronously; tasks marked `runInBackground()` fork. Tasks complete quickly (heartbeat is a cache write; prune is one DELETE on `failed_jobs`).

**Option B — Supervisor + `schedule:work` (recommended for containers / k8s):**

```ini
; /etc/supervisor/conf.d/taskflow-scheduler.conf
[program:taskflow-scheduler]
process_name=%(program_name)s
command=/usr/bin/php /var/www/taskflow/artisan schedule:work
autostart=true
autorestart=true
user=www-data
redirect_stderr=true
stdout_logfile=/var/log/taskflow/scheduler.log
stopwaitsecs=30
```

`schedule:work` is a long-running daemon that sleeps and ticks every minute internally. Supervisor's `autorestart=true` satisfies AC2 (process crashes → automatic restart). Reload Supervisor after dropping the conf in: `sudo supervisorctl reread && sudo supervisorctl update && sudo supervisorctl start taskflow-scheduler`.

**Required env — `CACHE_STORE` must support atomic locks:**

Both the scheduled tasks in `bootstrap/app.php` lean on cache locks:
- `queue:prune-failed --hours=720` (from story 3.2) uses `->onOneServer()`.
- `scheduler:heartbeat` (from this story) uses `->withoutOverlapping(5)`.

Set one of these in production `.env`:

```
CACHE_STORE=redis        # recommended, already required by stories 3.1/3.2 for queues + Horizon
# CACHE_STORE=database   # acceptable fallback
# CACHE_STORE=memcached  # acceptable fallback
```

Do NOT use `CACHE_STORE=file` (no atomic locks) or `CACHE_STORE=array` (per-process, useless for multi-FPM-worker prod). `onOneServer()` will throw `LockTimeoutException`; `withoutOverlapping()` will silently degrade.

**Operator health check (the heartbeat we add):**

```bash
# From the app server:
php artisan tinker --execute="echo cache()->get('scheduler:heartbeat');"
# Should print an ISO 8601 timestamp updated in the last minute.
# If stale (>2 min): scheduler is down. Check cron / Supervisor.
```

### Anti-Patterns to Avoid

- ❌ Do not create `app/Console/Kernel.php` — removed in Laravel 11+.
- ❌ Do not use `$schedule->call(fn () => ...)` for the heartbeat — closures are opaque in `schedule:list` and complicate testing.
- ❌ Do not use `onOneServer()` on tasks that need to run in tests — it requires a lockable cache store; `phpunit.xml`'s `array` cache store doesn't support locks.
- ❌ Do not add `routes/console.php` entries for heartbeat — use a command class.
- ❌ Do not add a health endpoint (`GET /up/scheduler`) in this story — Phase 10 / story 3-5 / improvements backlog.
- ❌ Do not change `phpunit.xml` (`QUEUE_CONNECTION=sync`, `CACHE_STORE=array`).
- ❌ Do not retrofit the `queue:prune-failed` registration that 3-2 added.

### Previous Story Intelligence (3-1, 3-2)

- 3-1 wired Horizon to supervise four queues; Horizon is a queue concern (different from the scheduler).
- 3-2 introduced `withSchedule()` in `bootstrap/app.php` registering `queue:prune-failed --hours=720` daily, with `name('queue-prune-failed-jobs')` and `onOneServer()`. **Tests already pass with this in place** — adding a second task should not break them.
- 3-2's `onOneServer()` requires a lockable cache store in production. The heartbeat task uses `withoutOverlapping()` instead, which works under the test env's `array` cache. Don't change 3-2's task.
- 3-2's code review surfaced "Document `CACHE_STORE` requirement for `onOneServer()`" as a deferred item; this story's deploy notes are the natural place to fold that in. Mention `CACHE_STORE` must be `redis`/`database`/`memcached` in production.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L495-L509] — Story 3.3 ACs.
- [Source: _bmad-output/planning-artifacts/architecture.md#L200-L203] — Supervisor decision.
- [Source: _bmad-output/implementation-artifacts/saas-project/3-2-retry-policy-and-failed-jobs.md] — existing withSchedule() registration.
- [Source: CLAUDE.md] — naming, hard rules.

## Verification Checklist

- [x] `app/Console/Commands/RecordSchedulerHeartbeatCommand.php` exists with signature `scheduler:heartbeat` and writes the cache key.
- [x] `bootstrap/app.php`'s `withSchedule()` now registers BOTH `queue:prune-failed --hours=720` (daily, unchanged) AND `scheduler:heartbeat` (every minute).
- [x] `php artisan schedule:list` shows both tasks (manual smoke check; not in CI).
- [x] `tests/Unit/Console/Commands/RecordSchedulerHeartbeatCommandTest.php` asserts the cache key is written with a parseable ISO 8601 timestamp within 5 seconds of `now()`.
- [x] `tests/Feature/Console/ScheduleRegistrationTest.php` asserts both tasks are present with their expected cron expressions.
- [x] `composer test` → all green.
- [x] `npm run build` → clean.
- [x] No commits or push.

### Review Findings (2026-05-29)

Code review (Blind Hunter + Edge Case Hunter + Acceptance Auditor) — 6/6 ACs PASS. One Med deviation (Deploy Notes missed the `CACHE_STORE` fold-in promised in Dev Notes) plus two Med-grade edge cases worth fixing before close-out.

Patches applied:
- [x] [Review][Patch] **Med** — Deploy Notes now document the `CACHE_STORE` requirement (must be `redis`/`database`/`memcached`; never `file`/`array`) carrying forward the deferral from story 3-2 [_bmad-output/implementation-artifacts/saas-project/3-3-...md "Deploy Notes" section]
- [x] [Review][Patch] **Med** — `scheduler:heartbeat` schedule now uses `withoutOverlapping(5)` (5-min cap) instead of the default 1440-min lock; prevents 24h silent stall on a PHP crash mid-tick [taskflow/bootstrap/app.php:40]
- [x] [Review][Patch] **Low** — Schedule registration test asserts `queue:prune-failed` and `--hours=720` independently rather than as a contiguous substring; robust to future Laravel arg-quoting changes [taskflow/tests/Feature/Console/ScheduleRegistrationTest.php:19-24]

Deferred (logged to `_bmad-output/improvement-later.md`):
- [x] [Review][Defer] Low — `Cache::put` return value is ignored in `RecordSchedulerHeartbeatCommand::handle()`; a backend failure (e.g. Redis outage on the `null` driver) silently returns `SUCCESS`. Add return-value check + log + non-zero exit code.
- [x] [Review][Defer] Low — Magic-string cache key `'scheduler:heartbeat'` should be extracted into a class constant once a Phase 10 health endpoint reads it, to prevent drift.
- [x] [Review][Defer] Low — Multi-server clock skew on the shared heartbeat key — per Scope Decision the last-writer-wins behaviour is intentional, but the limitation ("can't detect a single dead server in a multi-node deploy") should be documented when the Phase 10 dashboard adds per-server liveness signals.

## Dev Agent Record

### Agent Model Used

claude-opus-4-7[1m]

### Debug Log References

- `php artisan test --filter='RecordSchedulerHeartbeatCommandTest|ScheduleRegistrationTest'` → 3 passed (5 assertions). One initial schedule-registration miss: `withSchedule()` registers via `Artisan::starting()` which only fires when Artisan boots. Fixed by adding `Artisan::call('list', ['--raw' => true])` in the feature test `setUp()` to trigger the callback before resolving `Schedule`.
- `composer test` → 178 passed (557 assertions) in 8.01s. No regressions vs prior story (+3).
- `npm run build` → clean.

### Completion Notes List

- Tasks 1–5 implemented as specified.
- `RecordSchedulerHeartbeatCommand` writes `Carbon::now()->utc()->toIso8601String()` to cache key `scheduler:heartbeat` with 600s TTL on every minute. Returns `SUCCESS` (0).
- Existing 3-2 `queue:prune-failed --hours=720` daily registration preserved; only added the heartbeat task alongside it.
- Used `withoutOverlapping()` rather than `onOneServer()` per the documented Scope Decision — the `phpunit.xml` cache store (`array`) doesn't support locks, and the heartbeat is idempotent across servers.
- Feature test discovery quirk worth noting: `withSchedule()` in Laravel 12 wires via `Artisan::starting()`, so tests inspecting `Schedule::events()` must boot Artisan first. `Artisan::call('list', ['--raw' => true])` in `setUp()` does this cheaply.
- Heartbeat command was auto-discovered without explicit `withCommands()` in `bootstrap/app.php` — verified by the passing unit test calling `Artisan::call('scheduler:heartbeat')`.

### File List

Added:
- `taskflow/app/Console/Commands/RecordSchedulerHeartbeatCommand.php`
- `taskflow/tests/Unit/Console/Commands/RecordSchedulerHeartbeatCommandTest.php`
- `taskflow/tests/Feature/Console/ScheduleRegistrationTest.php`

Modified:
- `taskflow/bootstrap/app.php`

### Change Log

- 2026-05-29 — Implemented Story 3.3 (Scheduled Jobs via Laravel Scheduler). Added `scheduler:heartbeat` artisan command writing an ISO 8601 UTC timestamp to the `scheduler:heartbeat` cache key (10-min TTL); registered it at `everyMinute()` in `bootstrap/app.php`'s existing `withSchedule()` callback with `withoutOverlapping()`. Deploy notes for both cron + `schedule:run` and Supervisor + `schedule:work` patterns documented in the story file.
- 2026-05-29 — Code review hardening (3 patches): added `CACHE_STORE` requirement to Deploy Notes (carrying forward 3-2's deferred item); changed `withoutOverlapping()` → `withoutOverlapping(5)` (5-min lock cap instead of default 24h) so a PHP crash mid-tick auto-recovers; tightened schedule registration test to assert command name + flag independently for robustness. 3 lower-priority items deferred to `_bmad-output/improvement-later.md`.
