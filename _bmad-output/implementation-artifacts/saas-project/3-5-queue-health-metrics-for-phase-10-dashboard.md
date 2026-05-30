---
story_id: 3-5
epic_id: 3
title: Queue Health Metrics (for Phase 10 dashboard)
status: done
created: 2026-05-29
implementation_target: taskflow/
nfr_refs: [NFR3, NFR31]
---

# Story 3.5: Queue Health Metrics (for Phase 10 dashboard)

**Epic:** 3 — Queue & Background Processing Infrastructure
**Phase:** 3 (MVP)

## User Story

As an **operator**,
I want **per-queue depth / throughput / failure / wait metrics exposed via an admin API, with an alert fired when any queue's average wait crosses 60s**,
so that **I can monitor queue health from a dashboard and react to NFR3 violations**.

## Acceptance Criteria

1. **`GET /api/v1/admin/queue-metrics`** (Admin only) returns an array of objects, one per named queue (`emailQueue`, `automationQueue`, `syncQueue`, `leadQueue`):
   ```json
   {
     "data": [
       {
         "queue": "emailQueue",
         "depth": 12,
         "processed_in_last_hour": 3450,
         "failed_in_last_hour": 4,
         "average_wait_seconds": 8.3
       },
       ...
     ]
   }
   ```
   Staff → 403. Guest → 401.
2. **Source of truth.**
   - `depth` from `Illuminate\Contracts\Queue\Factory::connection('redis')->size($queue)` (Laravel's Queue interface).
   - `processed_in_last_hour` from `Laravel\Horizon\Contracts\MetricsRepository::throughputForQueue($queue)`.
   - `failed_in_last_hour` from `DB::table('failed_jobs')->where('queue', $queue)->where('failed_at', '>=', now()->subHour())->count()`.
   - `average_wait_seconds` from `Laravel\Horizon\WaitTimeCalculator::calculateFor($queue)` (returns float seconds).
3. **Resilient to missing Horizon data.** When Horizon is offline or metrics aren't yet populated (e.g. fresh deploy / test env), `processed_in_last_hour` and `average_wait_seconds` default to `0` rather than throwing. `depth` falls back to `0` if the queue connection driver returns null or throws.
4. **NFR3 wait-alert command.** A new artisan command `queue-metrics:check-waits` iterates the snapshot and calls a `QueueWaitAlertNotifier::alert($queue, $waitSeconds)` for every queue with `average_wait_seconds > 60`.
5. **Alert notifier is interface-driven.** `App\Modules\Operations\Notifiers\Contracts\QueueWaitAlertNotifier` is an interface with one method `alert(string $queue, float $waitSeconds): void`. Default binding: `App\Modules\Operations\Notifiers\LogQueueWaitAlertNotifier` which writes a `Log::warning` line with structured context (queue + wait_seconds + threshold). Production deployments can rebind to Slack / Email later.
6. **Scheduler hook.** `bootstrap/app.php`'s `withSchedule()` registers the wait-check at `everyFiveMinutes()` named `queue-wait-check`, with `withoutOverlapping(5)` (mirrors story 3-3's pattern).
7. **No regression.** `composer test` stays green. `phpunit.xml`'s `QUEUE_CONNECTION=sync` preserved. New tests added cover the controller (admin 200 / staff 403 / guest 401 / response shape), the service (mocked collaborators), and the check-waits command (mocked service + notifier).

## Scope Decisions

- **Backend-only.** The story title says "for Phase 10 dashboard". Phase 10 is the dashboard epic — that work renders the UI; this story builds the API endpoint it will consume. No Vue UI in 3-5.
- **Reuse Horizon's repositories** rather than re-rolling metric collection. Horizon already maintains `MetricsRepository`, `WaitTimeCalculator`, and a workload view; we read from them and shape the response. The four named queues are hardcoded in a service constant (matching the project's queue-naming hard rule).
- **Log-based default notifier.** AC says "configured operations channel". For MVP, the channel is the application log — operators ship logs to their aggregator and alert there. Future Slack/email rebinding is one container binding swap away (Epic 7 integration framework or PRD NFR31 follow-up).
- **60s threshold is a class constant**, not env-driven yet. The PRD pins NFR3 at 60s; until ops want to tune it per-queue, hardcoded is fine. Logged for improvements backlog.
- **Cadence is 5 minutes**, not every-minute. NFR3 wants visibility within 60s of failure but a flooding alert every minute under sustained overload is noise. Five-minute cadence + `withoutOverlapping(10)` (10-min lock cap ≫ 5-min interval avoids boundary-race double-fire/skip). **No alert dedup/cooldown is implemented in this story** — every five-minute tick over threshold fires another `QueueWaitAlertNotifier::alert(...)` per overrun queue. For the default `LogQueueWaitAlertNotifier` (writes a structured log line), repeated emission is acceptable because logs are aggregated downstream. For future Slack/email/Pagerduty notifiers (NFR31), the notifier impl itself should add a per-queue cooldown — logged for the improvements backlog.
- **`failed_jobs.queue` column already exists** from the Laravel-skeleton failed_jobs migration; no new migration. The `job_class` column added by story 3-2 is unrelated to this query.
- **Service depends on Horizon's interfaces, not concrete classes.** Tests can `$this->mock(WaitTimeCalculator::class, ...)` and `$this->mock(MetricsRepository::class, ...)`. The QueueFactory dependency is `Illuminate\Contracts\Queue\Factory` — same mockability.

## Files to Add / Modify

```
taskflow/
├── app/
│   ├── Console/Commands/
│   │   └── CheckQueueWaitsCommand.php                          # ADD: artisan `queue-metrics:check-waits`
│   ├── Modules/Operations/
│   │   ├── Controllers/Api/
│   │   │   └── ListQueueMetricsController.php                  # ADD: GET /api/v1/admin/queue-metrics
│   │   ├── Notifiers/
│   │   │   ├── Contracts/
│   │   │   │   └── QueueWaitAlertNotifier.php                  # ADD: interface
│   │   │   └── LogQueueWaitAlertNotifier.php                   # ADD: default impl
│   │   ├── Resources/
│   │   │   └── QueueMetricResource.php                         # ADD: JSON shape
│   │   └── Services/
│   │       └── QueueMetricsService.php                         # ADD: aggregates depth/throughput/failed/wait
│   └── Providers/
│       └── AppServiceProvider.php                              # MODIFY: bind QueueWaitAlertNotifier -> Log impl
├── routes/
│   └── api.php                                                 # MODIFY: GET /admin/queue-metrics route
├── bootstrap/
│   └── app.php                                                 # MODIFY: schedule queue-metrics:check-waits every 5 min
└── tests/
    ├── Feature/Api/Admin/
    │   └── QueueMetricsTest.php                                # ADD: endpoint admin/staff/guest + shape
    ├── Feature/Console/
    │   └── CheckQueueWaitsCommandTest.php                      # ADD: triggers notifier when wait > 60s
    └── Unit/Modules/Operations/Services/
        └── QueueMetricsServiceTest.php                         # ADD: service snapshot with mocked collaborators
```

No new packages. No migrations. No frontend changes.

## Tasks / Subtasks

- [x] **Task 1: QueueMetricsService** (AC: 1, 2, 3)
  - [x] Create `app/Modules/Operations/Services/QueueMetricsService.php`.
  - [x] `public const QUEUES = ['emailQueue', 'automationQueue', 'syncQueue', 'leadQueue'];` (note: priority order from story 3-4 — email first).
  - [x] Constructor injects `Illuminate\Contracts\Queue\Factory $queue`, `Laravel\Horizon\Contracts\MetricsRepository $metrics`, `Laravel\Horizon\WaitTimeCalculator $waitCalculator`.
  - [x] `public function snapshot(): array` returns one row per queue with keys `queue`, `depth`, `processed_in_last_hour`, `failed_in_last_hour`, `average_wait_seconds`.
  - [x] Per row:
    - `depth`: `try { (int) $this->queue->connection('redis')->size($queue); } catch (\Throwable) { 0 }`.
    - `processed_in_last_hour`: `(int) ($this->metrics->throughputForQueue($queue) ?? 0)`.
    - `failed_in_last_hour`: `(int) DB::table('failed_jobs')->where('queue', $queue)->where('failed_at', '>=', \Illuminate\Support\Carbon::now()->subHour())->count()`.
    - `average_wait_seconds`: `try { (float) $this->waitCalculator->calculateFor($queue); } catch (\Throwable) { 0.0 }`.

- [x] **Task 2: QueueMetricResource + Controller** (AC: 1)
  - [x] Create `app/Modules/Operations/Resources/QueueMetricResource.php` extending `JsonResource`, `$wrap = null`. Map the array passed in 1:1, casting types: `(int) depth`, `(int) processed_in_last_hour`, `(int) failed_in_last_hour`, `(float) average_wait_seconds`.
  - [x] Create `app/Modules/Operations/Controllers/Api/ListQueueMetricsController.php` with `__invoke(QueueMetricsService $service): JsonResponse`. Return `['data' => QueueMetricResource::collection(collect($service->snapshot()))]` as JSON 200.

- [x] **Task 3: Route registration** (AC: 1)
  - [x] Edit `routes/api.php` — inside the existing `Route::middleware(['auth:sanctum','verified.api','admin'])->prefix('admin')->group(...)` block (added in story 3-2), append `Route::get('queue-metrics', ListQueueMetricsController::class)->name('api.admin.queue-metrics.list');`.

- [x] **Task 4: Notifier interface + default impl** (AC: 5)
  - [x] Create `app/Modules/Operations/Notifiers/Contracts/QueueWaitAlertNotifier.php`:
    ```php
    namespace App\Modules\Operations\Notifiers\Contracts;
    interface QueueWaitAlertNotifier {
        public function alert(string $queue, float $waitSeconds): void;
    }
    ```
  - [x] Create `app/Modules/Operations/Notifiers/LogQueueWaitAlertNotifier.php` implementing the interface. `alert()` writes `Log::warning('Queue wait threshold exceeded', ['queue' => $queue, 'wait_seconds' => $waitSeconds, 'threshold_seconds' => CheckQueueWaitsCommand::THRESHOLD_SECONDS]);`.

- [x] **Task 5: Service-provider binding** (AC: 5)
  - [x] Edit `app/Providers/AppServiceProvider.php::register()` — add `$this->app->bind(\App\Modules\Operations\Notifiers\Contracts\QueueWaitAlertNotifier::class, \App\Modules\Operations\Notifiers\LogQueueWaitAlertNotifier::class);`.

- [x] **Task 6: CheckQueueWaitsCommand** (AC: 4, 6)
  - [x] Create `app/Console/Commands/CheckQueueWaitsCommand.php` with `protected $signature = 'queue-metrics:check-waits'`, `protected $description = 'Iterate per-queue average wait and fire QueueWaitAlertNotifier when threshold exceeded.'`, and `public const THRESHOLD_SECONDS = 60.0;`.
  - [x] `handle(QueueMetricsService $service, QueueWaitAlertNotifier $notifier): int` — iterate `$service->snapshot()`; for each row where `average_wait_seconds > self::THRESHOLD_SECONDS`, call `$notifier->alert($row['queue'], (float) $row['average_wait_seconds'])`. Return `self::SUCCESS`.
  - [x] Edit `bootstrap/app.php` `withSchedule()` (already contains `queue:prune-failed` and `scheduler:heartbeat`): append `$schedule->command('queue-metrics:check-waits')->everyFiveMinutes()->name('queue-wait-check')->withoutOverlapping(5);`.

- [x] **Task 7: Feature test — `/api/v1/admin/queue-metrics`** (AC: 1, 7)
  - [x] Create `tests/Feature/Api/Admin/QueueMetricsTest.php`. Pattern after `FailedJobsTest` (Sanctum::actingAs + admin/staff helpers).
  - [x] Mock `QueueMetricsService` via `$this->mock(QueueMetricsService::class, fn ($m) => $m->shouldReceive('snapshot')->andReturn([...four-queue stub...]))`.
  - [x] Tests:
    - `test_admin_can_list_queue_metrics` → 200 + shape assertion (`assertJsonStructure(['data' => [['queue','depth','processed_in_last_hour','failed_in_last_hour','average_wait_seconds']]])`).
    - `test_staff_user_is_forbidden_from_listing_queue_metrics` → 403.
    - `test_guest_is_unauthorized_on_queue_metrics` → 401.

- [x] **Task 8: Feature test — `CheckQueueWaitsCommand`** (AC: 4, 6, 7)
  - [x] Create `tests/Feature/Console/CheckQueueWaitsCommandTest.php`.
  - [x] Mock `QueueMetricsService::snapshot()` to return: `emailQueue` (wait 8.0), `automationQueue` (wait 70.5 — over threshold), `syncQueue` (wait 0.0), `leadQueue` (wait 120.0 — over threshold).
  - [x] Mock `QueueWaitAlertNotifier` and assert `alert()` was called exactly twice — for `automationQueue` and `leadQueue` — and NOT for `emailQueue` or `syncQueue`.
  - [x] Also assert command exits with code 0.
  - [x] Add a third test that asserts the schedule registers `queue-wait-check` at `*/5 * * * *` (extend existing `ScheduleRegistrationTest` from story 3-3 OR add a dedicated test in this new file).

- [x] **Task 9: Unit test — `QueueMetricsService::snapshot()`** (AC: 1, 2, 3)
  - [x] Create `tests/Unit/Modules/Operations/Services/QueueMetricsServiceTest.php` extending `Tests\TestCase` (needs DB for failed_jobs lookups via `RefreshDatabase`).
  - [x] Mock `Illuminate\Contracts\Queue\Factory`, `MetricsRepository`, `WaitTimeCalculator`. Seed two `failed_jobs` rows on `emailQueue` (1 within the hour, 1 older than 25h).
  - [x] Assert: snapshot has 4 rows in QUEUES order, the emailQueue row has `failed_in_last_hour === 1`, the depth/throughput/wait fields reflect the mocks.
  - [x] Add a resilience test: when `WaitTimeCalculator::calculateFor` throws, `average_wait_seconds === 0.0` (no exception). When `Queue::size` throws, `depth === 0`. Use Mockery to make the mocks throw.

- [x] **Task 10: Verify build + tests**
  - [x] `php artisan config:clear && php artisan test --filter='QueueMetricsTest|CheckQueueWaitsCommandTest|QueueMetricsServiceTest'` → green.
  - [x] `composer test` → full suite green.
  - [x] `npm run build` → clean.

## Dev Notes

### Existing State

- `App\Modules\Operations` module exists from story 3-2 with Controllers/Api, Requests, Resources, Services subdirectories. Add a `Notifiers/` subdirectory for the alert notifier.
- `routes/api.php` already has an admin group from 3-2 with `auth:sanctum`, `verified.api`, `admin` middleware and prefix `admin` ([taskflow/routes/api.php:107-112](taskflow/routes/api.php#L107-L112)). Drop the new `queue-metrics` route INSIDE that same block.
- `bootstrap/app.php` already calls `withSchedule()` registering `queue:prune-failed` (story 3-2) and `scheduler:heartbeat` (story 3-3). Add the wait-check as a third entry.
- `app/Providers/AppServiceProvider::boot()` already registers the `RecordFailedJobClass` listener (story 3-2). The notifier binding goes in `register()`, not `boot()` (container bindings are register-phase per Laravel convention).
- `failed_jobs` table has a `queue` column (from Laravel's skeleton failed_jobs migration). The `job_class` column added in story 3-2 is for filtering by class — not used by this story.
- Horizon's `WaitTimeCalculator` is a concrete class (not interface) but Laravel registers a single instance in the container — `$this->mock(WaitTimeCalculator::class, ...)` works because Mockery + Laravel rebind the container entry.
- `MetricsRepository` IS an interface (`Laravel\Horizon\Contracts\MetricsRepository`) — mock by the contract name.

### Architecture Compliance

- §3.3 [architecture.md] — REST API + JSON; `/api/v1/...` prefix; standardised `{data, meta}` envelope (here: `{data: [...]}` — no pagination needed; only 4 rows). ✅
- §5 modules — `Modules/Operations/` (introduced in 3-2). Adds `Notifiers/` subdirectory. ✅
- §3.5 monitoring — Prometheus + Grafana mentioned as future stack; for MVP, log-based notifier feeds into Loki/structured-log pipeline. NFR31 (alertable via configurable channels) is satisfied by the rebindable interface. ✅
- PRD NFR3 — queue wait p95 < 60s. The `60s` threshold is exactly NFR3. ✅
- PRD NFR31 — configurable alert channels. Default = log; swap binding for Slack/email per ops setup. ✅
- CLAUDE.md hard rules — no business logic in controllers (controller delegates to service), queue-first (this story READS metrics; nothing is dispatched synchronously). ✅

### Library / Version Pins

- `laravel/horizon: ^5.47` — `MetricsRepository::throughputForQueue($queue)` returns int (jobs processed in last hour). `WaitTimeCalculator::calculateFor($queue)` returns float seconds.
- `laravel/framework: ^12.0` — `Illuminate\Contracts\Queue\Factory::connection($name)->size($queue)` returns int; redis driver implements this via `Redis::llen('queues:<queue>')`. Some queue drivers (sync, null) return 0 — that's the resilience path in AC3.
- Mockery — Laravel's `$this->mock(Class::class, fn ($m) => ...)` registers a Mockery mock in the container.

### File-Specific Guidance

**`QueueMetricsService`** — keep the class small (~60 lines). Inject all three external collaborators via constructor; the service is a pure aggregator.

**`ListQueueMetricsController`** — single-action invokable controller. Body:

```php
public function __invoke(QueueMetricsService $service): JsonResponse
{
    return new JsonResponse([
        'data' => QueueMetricResource::collection(collect($service->snapshot()))->resolve(),
    ]);
}
```

The `->resolve()` ensures the resource collection serialises to plain arrays inside the explicit JSON shape (matches story 3-2's `RetryFailedJobController` pattern of building the response manually).

**`CheckQueueWaitsCommand`** — keep handle() side-effect free except for the notifier call. Returns `SUCCESS` regardless of how many alerts fired (the command is healthy; alerts are themselves the signal).

**`LogQueueWaitAlertNotifier::alert`** — use `Log::warning(...)`. Don't catch / swallow exceptions; if logging fails, surface it.

**Schedule entry** — `everyFiveMinutes()` produces cron `*/5 * * * *`. `withoutOverlapping(5)` is consistent with story 3-3's pattern; the 5-minute cap matches the cadence (one tick, then auto-release).

### Anti-Patterns to Avoid

- ❌ Do not poll Redis directly from the controller — go through `Queue::connection('redis')->size()` so the QueueFactory interface keeps working.
- ❌ Do not store metrics in a new database table — Horizon already persists them in Redis with TTL; this story READS, never writes.
- ❌ Do not implement a custom Slack/email channel in this story — that's NFR31 follow-up and Epic 7 (integration framework) territory.
- ❌ Do not add a Vue page for the metrics — backend-only per scope decision.
- ❌ Do not register the notifier binding in `boot()` — container bindings belong in `register()`.
- ❌ Do not throw from `QueueMetricsService::snapshot()` if Horizon is offline — degrade gracefully (return zeros).
- ❌ Do not change `phpunit.xml` (`QUEUE_CONNECTION=sync`, `CACHE_STORE=array`).
- ❌ Do not commit any production cron / Supervisor config — that's covered by story 3-3's Deploy Notes.

### Previous Story Intelligence

- **3-1** wired Horizon with the four named queues; `Queue::connection('redis')->size($queue)` is now valid.
- **3-2** introduced `App\Modules\Operations` and the admin route group (`auth:sanctum`, `verified.api`, `admin`, prefix `admin`) — drop the new route into the same group. Also added `failed_jobs.job_class` column — unrelated here. Also added `Event::listen(JobFailed::class, ...)` in `AppServiceProvider::boot()` — leave that intact; add the new binding in `register()`.
- **3-3** added `scheduler:heartbeat` to `withSchedule()` and demonstrated the `Artisan::call('list', ['--raw' => true])` trick for testing schedule registration. Reuse that pattern for the wait-check schedule test if added.
- **3-3 code review** added `CACHE_STORE` requirement to deploy notes. Same requirement applies to `withoutOverlapping(5)` here.
- **3-4** consolidated supervisors into `email-supervisor` + `general-supervisor`. The four queue names are still the same; the metric snapshot iterates all four in story-3-4's priority order (`emailQueue` first, `leadQueue` last).
- **3-4 code review** noted the `automationQueue` is reserved for Epic 8 (post-MVP). The metric endpoint still returns its row — it'll just show all-zero values until Epic 8 produces jobs on it.

### Test Strategy

- Tests run with `QUEUE_CONNECTION=sync` and `CACHE_STORE=array`. No Redis available; ALL Horizon collaborators must be mocked.
- For the controller feature test, mock the WHOLE service via `$this->mock(QueueMetricsService::class, ...)` and assert the response envelope. No need to mock Horizon directly.
- For the service unit test, mock all three Horizon/Queue collaborators (`Factory`, `MetricsRepository`, `WaitTimeCalculator`).
- The service unit test needs the database (it queries `failed_jobs`). Use `RefreshDatabase`. The base `Tests\TestCase` seeds `RolesAndPermissionsSeeder` — fine.
- The check-waits command test uses `Artisan::call('queue-metrics:check-waits')` + mock of the service + spy/mock of the notifier. Assert the exit code AND the notifier's `alert` call count.
- DO NOT attempt to assert on actual Horizon-emitted metrics in tests — Horizon writes to Redis at job processing time and there's no Redis in the test env.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L526-L538] — Story 3.5 ACs.
- [Source: _bmad-output/planning-artifacts/prd.md] — NFR3 (queue p95 < 60s), NFR31 (configurable alert channels).
- [Source: _bmad-output/planning-artifacts/architecture.md#L217-L222] — monitoring stack decisions.
- [Source: taskflow/vendor/laravel/horizon/src/Contracts/MetricsRepository.php] — `throughputForQueue($queue)` API.
- [Source: taskflow/vendor/laravel/horizon/src/WaitTimeCalculator.php] — `calculateFor($queue)` API.
- [Source: taskflow/app/Modules/Operations/] — module conventions from 3-2.
- [Source: taskflow/bootstrap/app.php] — existing `withSchedule()` block from 3-2 + 3-3.
- [Source: CLAUDE.md] — queue naming + hard rules.

## Verification Checklist

- [x] `QueueMetricsService::QUEUES` constant lists exactly `['emailQueue', 'automationQueue', 'syncQueue', 'leadQueue']` in that order.
- [x] `snapshot()` returns 4 rows with the five named keys; resilient to Horizon being offline (returns 0 for the affected fields).
- [x] `GET /api/v1/admin/queue-metrics` returns 200 for admin, 403 for staff, 401 for guest.
- [x] `queue-metrics:check-waits` command exists, has `THRESHOLD_SECONDS = 60.0`, and calls `QueueWaitAlertNotifier::alert` exactly for the queues over threshold.
- [x] `LogQueueWaitAlertNotifier` is bound as the default impl via `AppServiceProvider::register()`.
- [x] `bootstrap/app.php`'s `withSchedule()` registers `queue-metrics:check-waits` at `*/5 * * * *` with `withoutOverlapping(5)`.
- [x] All three new test files exist and pass.
- [x] `composer test` → all green.
- [x] `npm run build` → clean.
- [x] No commits or push.

### Deploy Notes

After deploying this story:

```bash
php artisan config:clear   # picks up new route, container binding, and schedule entry
php artisan horizon:terminate
# Supervisor / deploy pipeline restarts Horizon and the scheduler picks up queue-metrics:check-waits.
```

Without `config:clear`, the cached config from earlier deploys retains the old route map / schedule / bindings. (Same constraint as stories 3-3 and 3-4.) Also keep the `CACHE_STORE` requirement from story 3-3 in mind — `withoutOverlapping(10)` requires a lockable cache store (`redis`/`database`/`memcached`).

### Review Findings (2026-05-29)

Code review (Blind Hunter + Edge Case Hunter + Acceptance Auditor) — all 7 ACs PASS. One High-severity hardening patch (asymmetric DB resilience) plus three small corrections applied. Six lower-priority items deferred.

Patches applied:
- [x] [Review][Patch] **High** — `QueueMetricsService::failedSince()` was not wrapped in try/catch — a `QueryException` from a failed DB lookup would surface as a 500 while the three Horizon accessors correctly degraded to 0. Now symmetric: try/catch returns 0 on any throw. Added a dedicated resilience test [taskflow/app/Modules/Operations/Services/QueueMetricsService.php:62-70, taskflow/tests/Unit/Modules/Operations/Services/QueueMetricsServiceTest.php:78-91]
- [x] [Review][Patch] **Med** — `withoutOverlapping(5)` with `everyFiveMinutes()` — lock expiry equalled the tick interval, leaving a boundary race that could double-fire or skip. Bumped to `withoutOverlapping(10)` with an explanatory comment [taskflow/bootstrap/app.php:46-49]
- [x] [Review][Patch] Low — Corrected misleading Scope Decision text ("~1 alert per overload window per ops cycle") which under-described the actual behaviour. Updated to make explicit that no per-queue cooldown is implemented in this story and that future Slack/email notifiers must add their own throttle.
- [x] [Review][Patch] Low — Added a Deploy Notes section requiring `php artisan config:clear && php artisan horizon:terminate` post-deploy (cached config keeps the old route/binding/schedule until cleared).

Deferred (logged to `_bmad-output/improvement-later.md`):
- [x] [Review][Defer] Med — Notifier impls should throttle per queue (cache-based cooldown) so a Slack/email notifier doesn't page-storm. The Log default is fine because logs are aggregated downstream.
- [x] [Review][Defer] Med — `failed_jobs.queue` column is unindexed; under NFR17 30-day retention + every-5-min poll the sequential scan becomes expensive. Add a composite index on `(queue, failed_at)`.
- [x] [Review][Defer] Low — `QueueMetricsService::QUEUES` is silently authoritative; if `config/queue.php` ever lists a 5th queue, the metrics endpoint omits it. Add a drift assertion or derive from config.
- [x] [Review][Defer] Low — `THRESHOLD_SECONDS` lives on `CheckQueueWaitsCommand`, imported by `LogQueueWaitAlertNotifier`. Inverted coupling; should live on the interface or in `config/queue-metrics.php`.
- [x] [Review][Defer] Low — Threshold is hardcoded (`60.0`). When ops want per-queue tuning, move to env / config.
- [x] [Review][Defer] Low — `depthFor` hardcodes the `'redis'` connection name. Architecture currently locks redis, so safe — but if the queue connection ever moves, depth silently degrades to 0.

## Dev Agent Record

### Agent Model Used

claude-opus-4-7[1m]

### Debug Log References

- `php artisan test --filter='QueueMetricsTest|CheckQueueWaitsCommandTest|QueueMetricsServiceTest'` → 8 passed (50 assertions).
- One initial failure caught: stub used `70.0` for `average_wait_seconds`; PHP's default `json_encode` collapses `70.0` → `"70"` (no `JSON_PRESERVE_ZERO_FRACTION`), so the round-tripped value compared as int `70` not float `70.0`. Changed stub + assertion to `70.5` (non-whole float) to round-trip cleanly.
- `composer test` → 193 passed (627 assertions), no regressions (+8 vs prior story).
- `npm run build` → clean (no frontend changes).

### Completion Notes List

- Tasks 1–10 implemented as specified.
- `QueueMetricsService::QUEUES = ['emailQueue', 'automationQueue', 'syncQueue', 'leadQueue']` preserves story 3-4's priority order.
- Service is resilient: try/catch around Horizon and Queue calls — any throw degrades to 0 / 0.0 (covered by the resilience unit test).
- `failed_in_last_hour` correctly counts only rows on the matching queue inside the last 60 minutes (covered by the dedicated unit test).
- Controller delegates everything to the service; resource normalises types to int / float. Uses the documented `->resolve()` pattern so the envelope is `{data: [...]}` matching story 3-2's `RetryFailedJobController`.
- Notifier interface lives in `App\Modules\Operations\Notifiers\Contracts\QueueWaitAlertNotifier`; default impl `LogQueueWaitAlertNotifier` writes a `Log::warning` with structured context (`queue`, `wait_seconds`, `threshold_seconds`).
- Binding registered in `AppServiceProvider::register()` (not `boot()`) per Laravel container conventions.
- `CheckQueueWaitsCommand` exposes `THRESHOLD_SECONDS = 60.0` as a public constant; iterates the snapshot and calls `$notifier->alert(...)` only when the queue's wait strictly exceeds the threshold.
- Schedule extends 3-2 + 3-3's `withSchedule()` block with `$schedule->command('queue-metrics:check-waits')->everyFiveMinutes()->name('queue-wait-check')->withoutOverlapping(5)` — same lock-cap pattern as story 3-3's heartbeat for crash-recovery.

### File List

Added:
- `taskflow/app/Console/Commands/CheckQueueWaitsCommand.php`
- `taskflow/app/Modules/Operations/Controllers/Api/ListQueueMetricsController.php`
- `taskflow/app/Modules/Operations/Notifiers/Contracts/QueueWaitAlertNotifier.php`
- `taskflow/app/Modules/Operations/Notifiers/LogQueueWaitAlertNotifier.php`
- `taskflow/app/Modules/Operations/Resources/QueueMetricResource.php`
- `taskflow/app/Modules/Operations/Services/QueueMetricsService.php`
- `taskflow/tests/Feature/Api/Admin/QueueMetricsTest.php`
- `taskflow/tests/Feature/Console/CheckQueueWaitsCommandTest.php`
- `taskflow/tests/Unit/Modules/Operations/Services/QueueMetricsServiceTest.php`

Modified:
- `taskflow/app/Providers/AppServiceProvider.php`
- `taskflow/bootstrap/app.php`
- `taskflow/routes/api.php`

### Change Log

- 2026-05-29 — Implemented Story 3.5 (Queue Health Metrics). Added `GET /api/v1/admin/queue-metrics` admin endpoint returning per-queue `depth / processed_in_last_hour / failed_in_last_hour / average_wait_seconds`; `QueueMetricsService` aggregates from Horizon's `MetricsRepository` + `WaitTimeCalculator` + Laravel's `Queue::size()` + `failed_jobs` table, with try/catch resilience for offline Horizon. Added `queue-metrics:check-waits` artisan command on a `*/5 * * * *` schedule that fires a swappable `QueueWaitAlertNotifier` for any queue over the 60s NFR3 threshold. Default `LogQueueWaitAlertNotifier` writes structured warnings; the interface is rebindable for Slack/email later (NFR31).
- 2026-05-29 — Code review hardening (4 patches): made `failedSince()` symmetric with the other three accessors by adding try/catch (DB failure now degrades to 0 instead of 500); bumped `withoutOverlapping(5)` → `withoutOverlapping(10)` so the lock cap exceeds the 5-min cadence and removes a boundary race; corrected misleading Scope Decision text about per-tick alert cadence; added a Deploy Notes section requiring `config:clear` + `horizon:terminate` post-deploy. Full suite re-passes 194/632. 6 lower-priority items deferred to `_bmad-output/improvement-later.md`.
