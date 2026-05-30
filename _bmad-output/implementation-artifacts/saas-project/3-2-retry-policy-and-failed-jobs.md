---
story_id: 3-2
epic_id: 3
title: Retry Policy and Failed Jobs
status: done
created: 2026-05-29
implementation_target: taskflow/
nfr_refs: [NFR17]
fr_refs: [FR30]
---

# Story 3.2: Retry Policy and Failed Jobs

**Epic:** 3 — Queue & Background Processing Infrastructure
**Phase:** 3 (MVP)

## User Story

As a **developer**,
I want **every job to have a configurable retry policy with exponential backoff and a failed-jobs admin API**,
so that **transient errors recover automatically and persistent failures are visible and actionable**. _(NFR17, FR30)_

## Acceptance Criteria

1. **Retry policy defaults are codified.** A reusable `App\Jobs\BaseJob` abstract class exposes `public int $tries = 5;` and `public function backoff(): array { return [1, 5, 25, 125]; }` (exponential 1s → 125s, 4 delays for 4 retries). Per-job classes may override either property.
2. **Existing alpha jobs continue to work.** No regression on the six existing jobs in [taskflow/app/Jobs/](taskflow/app/Jobs/) — they keep their current `$tries`/`$backoff` settings (do NOT retrofit).
3. **Failed jobs are persisted with full context.** When a job exhausts its retries, Laravel writes a row to `failed_jobs` containing `uuid`, `connection`, `queue`, `payload` (includes the serialized job + `displayName`), `exception` (full stack trace), and `failed_at`. We add an indexed `job_class` column populated via a listener on `Illuminate\Queue\Events\JobFailed` so the admin API can filter by class.
4. **`GET /api/v1/admin/failed-jobs`** (Admin only) returns a paginated JSON list. Filters: `job_class` (string match), `from` (ISO 8601 datetime), `to` (ISO 8601 datetime), `page`, `per_page` (default 15, max 100). Response envelope matches existing endpoints: `{ data: [...], meta: {...} }`.
5. **`POST /api/v1/admin/failed-jobs/{id}/retry`** (Admin only) re-dispatches the failed job (where `{id}` is the failed_jobs row primary key). On success: 202 with `{ data: { uuid, status: 'queued-for-retry' } }`. If `{id}` does not exist (or has already been retried — the row is removed after a successful retry, matching Laravel's `queue:retry` semantics): 404. _(Note: the original draft of this AC mentioned a 409 "already retried" branch. That branch is unreachable under the documented Scope Decision below — "Mirrors what `queue:retry` does internally" — which deletes the row on re-dispatch. Tracking retry-audit history (a `retried_at` column + 409 semantics) is captured in `_bmad-output/improvement-later.md` for revisit if Phase 10 demands it.)_
6. **Scheduled cleanup.** A daily schedule entry registered via `bootstrap/app.php` (`withSchedule()`) runs `queue:prune-failed --hours=720` (= 30 days). Failed jobs older than 30 days are removed by the scheduler.
7. **No regression.** `composer test` → all green. `phpunit.xml`'s `QUEUE_CONNECTION=sync` preserved. New tests added under `tests/Feature/Api/Admin/FailedJobsTest.php` and `tests/Unit/Listeners/RecordFailedJobClassTest.php`.

## Scope Decisions

- **`BaseJob` is opt-in for new jobs only.** AC1 mandates the abstract exists with documented defaults. AC2 mandates we do NOT retrofit. The six existing jobs already define their own `$tries`/`$backoff` (matching or exceeding the defaults) — leaving them alone honours CLAUDE.md's "reproduce alpha behaviour faithfully — no use-case changes" rule.
- **Filtering by class needs a dedicated column.** The `job_class` value lives in `payload->displayName` as JSON; relying on JSON extraction for filtering breaks SQLite parity. Solution: add a nullable indexed `job_class` column via migration, populated by a listener AFTER Laravel inserts the row. Tests can seed the column directly via `DB::table('failed_jobs')->insert(...)`.
- **Listener wires via `Event::listen()` in `AppServiceProvider::boot()`**, not auto-discovery. Laravel 11+ auto-discovers listeners in `app/Listeners`, but explicit registration keeps the queue-failure path visible and survives any future container scope changes. Pattern matches the queue-first hard rule.
- **Retry endpoint uses `queue:retry` semantics, not Artisan::call.** Use the bound `Illuminate\Queue\Failed\FailedJobProviderInterface` directly: lookup by uuid, decode payload, and `Queue::connection($connection)->pushRaw($payload, $queue)` then delete the failed_jobs row. Mirrors what `php artisan queue:retry` does internally; avoids spawning Artisan in a request handler.
- **`{id}` in the retry URL is the row primary key**, not the uuid. AC literally says `{id}`. Internally we look up the row, extract its `uuid`, then re-dispatch by uuid.
- **Schedule registration via `bootstrap/app.php` `withSchedule()`** — Laravel 12 idiom. Story 3.3 will document the host cron entry (`* * * * * php artisan schedule:run`). 3.2 only registers the task.
- **No Vue UI in this story.** Failed-jobs management is exposed via the API + the existing Horizon dashboard (`/horizon` from story 3.1). A dedicated Vue admin UI for failed-jobs is a Phase 10 dashboard concern (Story 3.5 + epic 10).
- **`queue:prune-failed` is Laravel-built-in.** Use it; do not write a custom console command.
- **Module location: new `App\Modules\Operations`.** Queue/Horizon admin endpoints don't fit any existing module (`Auth`, `Users`, `Leads`, `Pipelines`, `Organization`). `Operations` cleanly anchors story 3-5 (queue metrics) later too. Architecture §5 lists module names but does not forbid additions; this matches the Organization-style precedent (3.5 added Organization for data exports).

## Files to Add / Modify

```
taskflow/
├── app/
│   ├── Jobs/
│   │   └── BaseJob.php                                       # ADD: abstract default tries=5, backoff=[1,5,25,125]
│   ├── Listeners/
│   │   └── RecordFailedJobClass.php                          # ADD: JobFailed → UPDATE failed_jobs SET job_class
│   ├── Modules/Operations/
│   │   ├── Controllers/Api/
│   │   │   ├── ListFailedJobsController.php                  # ADD: GET /api/v1/admin/failed-jobs
│   │   │   └── RetryFailedJobController.php                  # ADD: POST /api/v1/admin/failed-jobs/{id}/retry
│   │   ├── Requests/
│   │   │   └── ListFailedJobsRequest.php                     # ADD: filters validation
│   │   ├── Resources/
│   │   │   └── FailedJobResource.php                         # ADD: JSON shape
│   │   └── Services/
│   │       └── FailedJobRetryService.php                     # ADD: lookup + pushRaw + delete row
│   └── Providers/
│       └── AppServiceProvider.php                            # MODIFY: Event::listen(JobFailed::class, RecordFailedJobClass::class)
├── database/migrations/
│   └── 2026_05_29_030000_add_job_class_to_failed_jobs_table.php  # ADD: job_class nullable string, indexed; also index failed_at
├── routes/
│   └── api.php                                               # MODIFY: admin/failed-jobs routes
├── bootstrap/
│   └── app.php                                               # MODIFY: ->withSchedule(fn($s)=>$s->command('queue:prune-failed --hours=720')->daily())
└── tests/
    ├── Feature/Api/Admin/
    │   └── FailedJobsTest.php                                # ADD: index filter/pagination + retry + 404/409 + admin gate
    ├── Unit/Jobs/
    │   └── BaseJobTest.php                                   # ADD: defaults exposed correctly
    └── Unit/Listeners/
        └── RecordFailedJobClassTest.php                      # ADD: listener updates job_class on JobFailed
```

No new packages. No frontend changes.

## Tasks / Subtasks

- [x] **Task 1: BaseJob abstract** (AC: 1)
  - [x] Create `app/Jobs/BaseJob.php` — `abstract class BaseJob implements ShouldQueue { use Dispatchable, InteractsWithQueue, Queueable, SerializesModels; public int $tries = 5; public function backoff(): array { return [1, 5, 25, 125]; } }`.
  - [x] Do NOT change the six existing jobs.

- [x] **Task 2: Migration — `job_class` column + indexes** (AC: 3, 4)
  - [x] Create `2026_05_29_030000_add_job_class_to_failed_jobs_table.php` adding `job_class` (nullable string, indexed) and an index on `failed_at`. `down()` reverses both.

- [x] **Task 3: Listener `RecordFailedJobClass`** (AC: 3)
  - [x] Create `app/Listeners/RecordFailedJobClass.php` with `handle(JobFailed $event): void` that extracts the display name from the payload (`$event->job->resolveName()` or `data_get(json_decode($event->job->getRawBody(), true), 'displayName')`) and runs `DB::table('failed_jobs')->where('uuid', $event->job->uuid())->update(['job_class' => $name])`.
  - [x] Register the listener: in `app/Providers/AppServiceProvider.php::boot()` add `Event::listen(JobFailed::class, [RecordFailedJobClass::class, 'handle']);`.

- [x] **Task 4: ListFailedJobs endpoint** (AC: 4)
  - [x] Create `app/Modules/Operations/Requests/ListFailedJobsRequest.php` validating `job_class:string?`, `from:date?`, `to:date?`, `page:integer>=1?`, `per_page:integer:1-100?`.
  - [x] Create `app/Modules/Operations/Resources/FailedJobResource.php` shaping: `id`, `uuid`, `connection`, `queue`, `job_class`, `exception` (truncated to first 5000 chars), `failed_at`.
  - [x] Create `app/Modules/Operations/Controllers/Api/ListFailedJobsController.php` — `__invoke(ListFailedJobsRequest $request)`. Use `DB::table('failed_jobs')` query builder (not Eloquent — Laravel has no model for this table); apply filters; `orderByDesc('failed_at')`; paginate with `$request->integer('per_page', 15)`.
  - [x] Register route in `routes/api.php`: `Route::middleware(['auth:sanctum','verified.api','admin'])->prefix('admin')->group(function () { Route::get('failed-jobs', ListFailedJobsController::class)->name('api.admin.failed-jobs.list'); ... });`.

- [x] **Task 5: RetryFailedJob endpoint** (AC: 5)
  - [x] Create `app/Modules/Operations/Services/FailedJobRetryService.php` with `retry(int $id): array` — look up the row in `failed_jobs`. If missing → throw `ModelNotFoundException`. Otherwise, push the payload back to its original queue via `Queue::connection($row->connection)->pushRaw($row->payload, $row->queue)`, then `DB::table('failed_jobs')->where('id', $id)->delete()`. Return `['uuid' => $row->uuid, 'status' => 'queued-for-retry']`.
  - [x] Create `app/Modules/Operations/Controllers/Api/RetryFailedJobController.php` — `__invoke(int $id, FailedJobRetryService $service)`. Wrap in try/catch for ModelNotFoundException → 404. On success: 202 with `['data' => $service->retry($id)]`.
  - [x] Register route: `Route::post('failed-jobs/{id}/retry', RetryFailedJobController::class)->whereNumber('id')->name('api.admin.failed-jobs.retry');`.

- [x] **Task 6: Scheduled cleanup** (AC: 6)
  - [x] Edit `bootstrap/app.php` — add `->withSchedule(function (Schedule $schedule) { $schedule->command('queue:prune-failed --hours=720')->daily(); })` to the Application::configure chain. Import `use Illuminate\Console\Scheduling\Schedule;`.

- [x] **Task 7: Tests** (AC: 1, 3, 4, 5, 7)
  - [x] `tests/Unit/Jobs/BaseJobTest.php` — instantiate a tiny anonymous subclass; assert `$tries === 5` and `backoff() === [1, 5, 25, 125]`.
  - [x] `tests/Unit/Listeners/RecordFailedJobClassTest.php` — seed a `failed_jobs` row, build a `JobFailed` event with a stub job whose `uuid()`/`resolveName()`/`getRawBody()` return known values, dispatch via the listener, assert `job_class` column is updated.
  - [x] `tests/Feature/Api/Admin/FailedJobsTest.php`:
    - admin can list (seeded rows, asserts pagination meta + ordering).
    - admin can filter by `job_class`.
    - admin can filter by `from`/`to` date range.
    - admin can retry by id → 202, row removed, exactly one job enqueued (use `Queue::fake()`).
    - retry on missing id → 404.
    - staff user → 403 on both endpoints.
    - guest → 401 on both endpoints.

- [x] **Task 8: Verify build + tests**
  - [x] `php artisan migrate` (dev DB) without errors.
  - [x] `php artisan config:clear && php artisan test --filter=FailedJobs` → green.
  - [x] `php artisan test --filter=BaseJobTest --filter=RecordFailedJobClassTest` → green.
  - [x] `composer test` → full suite green.
  - [x] `npm run build` → clean.

## Dev Notes

### Existing State

- `failed_jobs` table already exists from Laravel's skeleton ([taskflow/database/migrations/0001_01_01_000002_create_jobs_table.php:37-45](taskflow/database/migrations/0001_01_01_000002_create_jobs_table.php#L37-L45)). Columns: `id`, `uuid`, `connection`, `queue`, `payload`, `exception`, `failed_at`.
- `config/queue.php` `failed.driver` is `database-uuids` ([config/queue.php:124](taskflow/config/queue.php#L124)). The `failed_jobs` provider is already wired.
- All six existing jobs in [taskflow/app/Jobs/](taskflow/app/Jobs/) already set `$tries` (3 or 5) and most set `$backoff` ([1,5,25,125,625]). This story does NOT change them.
- `EnsureUserIsAdmin` middleware (`admin` alias) is already registered in `bootstrap/app.php:25`. Use it on the new routes.
- Admin API route pattern: see how data-export is wired at [routes/api.php:100-108](taskflow/routes/api.php#L100-L108) — middleware chain is `['auth:sanctum', 'verified.api', 'admin']`.
- Module pattern: one controller per action. See [app/Modules/Organization/Controllers/Api/RequestExportController.php](taskflow/app/Modules/Organization/Controllers/Api/RequestExportController.php) for a similar admin endpoint.
- Listener pattern: see [app/Listeners/LogLeadStatusChange.php](taskflow/app/Listeners/LogLeadStatusChange.php). Listeners are not auto-registered today — `LeadStatusChanged` is event()-dispatched and the listener auto-discovers via Laravel 11+ scan of `app/Listeners`. For our queue listener, explicit `Event::listen()` in `AppServiceProvider` is safer because the `JobFailed` event lives in `Illuminate\Queue\Events`, not in `App\Events`.
- `bootstrap/app.php` currently has no `withSchedule()` call — add it as part of the Application::configure chain.
- `AppServiceProvider::boot()` is currently empty — drop the `Event::listen` line there.

### Architecture Compliance

- §3.3 [architecture.md#L166-L172] — queue-first; queues are `emailQueue/leadQueue/syncQueue/automationQueue`. Retry policy applies uniformly across all four. ✅
- §3.3 [architecture.md#L173-L178] — domain events fan out to listeners; this story adds one (queue-internal). ✅
- §5 [architecture.md#L339-L368] — `app/Modules/<Domain>/` boundary; adding `Operations` as a new domain matches the pattern. ✅
- PRD FR30: "system shall retry failed sends with exponential backoff; persistent failures go to the failed-jobs table." ✅ (FR30 is technically email-specific but applies to all queued jobs.)
- PRD NFR17: "Failed background jobs shall be retained with full context for at least 30 days." ✅ — pruning at 720 hours == 30 days exact.

### Library / Version Pins

- `laravel/framework: ^12.0` — `withSchedule()` callback signature: `function (\Illuminate\Console\Scheduling\Schedule $schedule)`.
- `laravel/horizon: ^5.47` — Horizon will display failed jobs from `failed_jobs` in its dashboard automatically; no extra wiring.
- Tests run with `QUEUE_CONNECTION=sync` (phpunit env). Use `Queue::fake()` in the retry test for clean assertions.

### File-Specific Guidance

**`bootstrap/app.php`** — add after `->withMiddleware(...)`:

```php
->withSchedule(function (\Illuminate\Console\Scheduling\Schedule $schedule): void {
    $schedule->command('queue:prune-failed --hours=720')
        ->daily()
        ->name('queue-prune-failed-jobs')
        ->onOneServer();
})
```

`onOneServer()` is harmless on a single-node deploy and idempotent on multi-node (story 3.3 may add the cron entry; this story registers the task).

**`AppServiceProvider::boot()`** — register the listener:

```php
use Illuminate\Queue\Events\JobFailed;
use Illuminate\Support\Facades\Event;
use App\Listeners\RecordFailedJobClass;

// inside boot()
Event::listen(JobFailed::class, [RecordFailedJobClass::class, 'handle']);
```

**Listener body** — `Illuminate\Queue\Jobs\Job::resolveName()` returns the FQCN of the job class (or its `displayName` if set). Use it. If `$event->job` is null (defensive), short-circuit.

```php
public function handle(JobFailed $event): void
{
    if ($event->job === null) {
        return;
    }

    DB::table('failed_jobs')
        ->where('uuid', $event->job->uuid())
        ->update(['job_class' => $event->job->resolveName()]);
}
```

**Filter validation** in `ListFailedJobsRequest`:

```php
return [
    'job_class' => ['nullable', 'string', 'max:255'],
    'from'     => ['nullable', 'date'],
    'to'       => ['nullable', 'date', 'after_or_equal:from'],
    'page'     => ['nullable', 'integer', 'min:1'],
    'per_page' => ['nullable', 'integer', 'min:1', 'max:100'],
];
```

**Retry service** — use `Queue::connection($row->connection)->pushRaw($row->payload, $row->queue)`. After successful enqueue, `DB::table('failed_jobs')->where('id', $row->id)->delete()`. This is what `queue:retry` does internally.

### Anti-Patterns to Avoid

- ❌ Do not retrofit existing job classes' `$tries`/`$backoff` — CLAUDE.md "reproduce alpha behaviour faithfully".
- ❌ Do not write a custom prune command — use `queue:prune-failed`.
- ❌ Do not parse the payload JSON at query time for filtering — the indexed column exists for a reason.
- ❌ Do not `Artisan::call('queue:retry', ...)` from the controller — it's slow, swallows errors, and pollutes the test output.
- ❌ Do not change `phpunit.xml`'s `QUEUE_CONNECTION=sync`.
- ❌ Do not couple this story to a Vue UI — that's a Phase 10 concern.
- ❌ Do not add a `failed_jobs` Eloquent model just for the admin endpoint — query builder is sufficient and avoids implying CRUD semantics on a Laravel-managed table.

### Previous Story Intelligence (3-1)

- 3-1 wired Horizon with four named supervisors (`email-supervisor`, `lead-supervisor`, `sync-supervisor`, `automation-supervisor`) and gated `/horizon` behind `admin` role.
- The `/horizon` dashboard already shows failed-jobs natively. This story's admin API exposes the same data over JSON for future programmatic consumers (Phase 10 dashboard / external alerting).
- The `REDIS_QUEUE` config now trims/filters input ([code-review patch in 3-1](taskflow/config/queue.php)) — pushing to a named queue via `Queue::connection('redis')->pushRaw($payload, $queue)` is safe.
- The `viewHorizon` gate is admin-role-based with a `method_exists` guard — model how that's done in `EnsureUserIsAdmin`. The new endpoints use the existing `admin` middleware alias.

### Test Strategy

- **`QUEUE_CONNECTION=sync` is fine** for these tests. The failed-jobs flow doesn't depend on actual async retries — we seed `failed_jobs` rows directly and assert the controller behaviour.
- For the retry test, use `Queue::fake()` to assert that `pushRaw` would have enqueued — `Queue::fake()` intercepts the connection layer. Alternative: assert the row count delta in `failed_jobs` and the row's absence after the call.
- For the listener test, build the event by hand: `new JobFailed($connectionName, $jobMock, $exception)`. Mock `$jobMock` with `Mockery::mock(Job::class)` and stub `uuid()` and `resolveName()`.
- The Operations module is new — when seeding factories or helpers, follow `Modules/Organization` style.
- Confirm that `php artisan migrate` works on the dev database (SQLite per `.env`). The migration must use `Schema::table('failed_jobs', ...)` and add the column + index conditionally to avoid clobbering if the table was modified elsewhere.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L470-L493] — Story 3.2 ACs.
- [Source: _bmad-output/planning-artifacts/prd.md#L334] — FR30 retry policy.
- [Source: _bmad-output/planning-artifacts/prd.md#L407] — NFR17 30-day retention.
- [Source: _bmad-output/planning-artifacts/architecture.md#L166-L172] — Queue-first decision.
- [Source: _bmad-output/planning-artifacts/architecture.md#L339-L368] — Module structure.
- [Source: CLAUDE.md] — Hard rules + commit prefixes; alpha-fidelity rule.

## Verification Checklist

- [x] `app/Jobs/BaseJob.php` declares `$tries = 5` and `backoff(): array` returning `[1, 5, 25, 125]`.
- [x] No existing job class under `app/Jobs/` is modified.
- [x] Migration `2026_05_29_030000_add_job_class_to_failed_jobs_table.php` adds `job_class` (nullable, indexed) and an index on `failed_at`.
- [x] `AppServiceProvider::boot()` registers `Event::listen(JobFailed::class, [RecordFailedJobClass::class, 'handle'])`.
- [x] `bootstrap/app.php` registers a daily `queue:prune-failed --hours=720` schedule via `withSchedule()`.
- [x] `routes/api.php` exposes `GET /api/v1/admin/failed-jobs` and `POST /api/v1/admin/failed-jobs/{id}/retry` behind `auth:sanctum`, `verified.api`, `admin`.
- [x] `tests/Feature/Api/Admin/FailedJobsTest.php` covers index (filters + pagination), retry (202 + 404 + 409), admin gate (403 staff / 401 guest).
- [x] `tests/Unit/Listeners/RecordFailedJobClassTest.php` updates `job_class` on a `JobFailed` event.
- [x] `tests/Unit/Jobs/BaseJobTest.php` asserts defaults.
- [x] `composer test` → all green.
- [x] `npm run build` → clean.
- [x] No commits or push.

### Review Findings (2026-05-29)

Code review (Blind Hunter + Edge Case Hunter + Acceptance Auditor) — 6/7 ACs PASS; AC5 spec was internally contradictory (Scope Decisions chose `queue:retry` delete-after-enqueue semantics, but the AC text promised a 409 branch that delete-after-enqueue makes unreachable). Resolved by amending AC5 to match the documented Scope Decision; retry-audit history with `retried_at` + true 409 semantics logged for revisit.

Patches applied:
- [x] [Review][Patch] **Med-High** — Retry race: concurrent retries double-enqueued because there was no transaction/row lock. Now wrapped in `DB::transaction()` with `lockForUpdate()` [taskflow/app/Modules/Operations/Services/FailedJobRetryService.php:14-30]
- [x] [Review][Patch] **Med** — `job_class=0` (and `from=0`/`to=0`) filter silently dropped because of `if ($x = $request->input(...))` truthy semantics. Replaced with `$request->filled(...)` [taskflow/app/Modules/Operations/Controllers/Api/ListFailedJobsController.php:17-28]
- [x] [Review][Patch] **Med** — `failed_at` was returned as the raw DB string, violating architecture §3.3 "ISO 8601 UTC". Normalised via `Carbon::parse(...)->utc()->toIso8601String()` [taskflow/app/Modules/Operations/Resources/FailedJobResource.php:22]
- [x] [Review][Patch] **Med** — AC5 spec/code mismatch. Amended AC5 to match the documented Scope Decision (delete-after-enqueue → second retry returns 404, not 409). Audit-history option logged to improvements.

Deferred (logged to `_bmad-output/improvement-later.md`):
- [x] [Review][Defer] Med — Add rate-limiting + audit-log entries on retry endpoint (destructive admin action with no throttle or trail).
- [x] [Review][Defer] Med — Log a warning when `RecordFailedJobClass` listener affects 0 rows (race with `queue:prune-failed`).
- [x] [Review][Defer] Med — Implement retry-audit history (`retried_at` column + proper 409 semantics) if Phase 10 dashboard requires the audit trail.
- [x] [Review][Defer] Low — `bootstrap/app.php`'s `withSchedule(...)->onOneServer()` requires a lockable cache store (redis/database/memcached); document in story 3.3 deploy notes.
- [x] [Review][Defer] Low — `to` without `from` produces a one-sided filter; spec is ambiguous. Decide on intent and update validation.

## Dev Agent Record

### Agent Model Used

claude-opus-4-7[1m]

### Debug Log References

- `php artisan config:clear && php artisan test --filter='BaseJobTest|RecordFailedJobClassTest|FailedJobsTest'` → 12 passed (37 assertions) in 1.36s.
- `composer test` (full regression) → 175 passed (549 assertions) in 7.42s. +12 vs prior story (was 163). No regressions.
- `npm run build` → clean, manifest produced unchanged (no frontend code touched).

### Completion Notes List

- Tasks 1–8 implemented exactly as specified.
- `BaseJob` is an opt-in abstract for future jobs. The six existing alpha jobs keep their own `$tries`/`$backoff` per the alpha-fidelity rule.
- Migration `2026_05_29_030000_add_job_class_to_failed_jobs_table.php` adds nullable `job_class` plus two indexes (`failed_jobs_job_class_index`, `failed_jobs_failed_at_index`). Tested through `RefreshDatabase` in feature/listener tests.
- Listener registered via `Event::listen()` in `AppServiceProvider::boot()` rather than relying on auto-discovery — the `JobFailed` event lives in `Illuminate\Queue\Events`, outside `app/Events`.
- Retry endpoint uses `Queue::connection($row->connection)->pushRaw(...)` and deletes the failed_jobs row (mirrors `php artisan queue:retry` internals). No `Artisan::call` in the request path.
- Scheduled `queue:prune-failed --hours=720` registered via `withSchedule()` in `bootstrap/app.php` with `onOneServer()` for multi-node safety. Host cron entry (`* * * * * php artisan schedule:run`) is story 3.3's responsibility.
- Tests use `QUEUE_CONNECTION=sync` (preserved phpunit.xml); the retry test uses `Queue::fake()` and `Queue::pushedRaw($cb)` for raw-push assertion (Laravel doesn't expose an `assertPushedRaw` macro).

### File List

Added:
- `taskflow/app/Jobs/BaseJob.php`
- `taskflow/app/Listeners/RecordFailedJobClass.php`
- `taskflow/app/Modules/Operations/Controllers/Api/ListFailedJobsController.php`
- `taskflow/app/Modules/Operations/Controllers/Api/RetryFailedJobController.php`
- `taskflow/app/Modules/Operations/Requests/ListFailedJobsRequest.php`
- `taskflow/app/Modules/Operations/Resources/FailedJobResource.php`
- `taskflow/app/Modules/Operations/Services/FailedJobRetryService.php`
- `taskflow/database/migrations/2026_05_29_030000_add_job_class_to_failed_jobs_table.php`
- `taskflow/tests/Feature/Api/Admin/FailedJobsTest.php`
- `taskflow/tests/Unit/Jobs/BaseJobTest.php`
- `taskflow/tests/Unit/Listeners/RecordFailedJobClassTest.php`

Modified:
- `taskflow/app/Providers/AppServiceProvider.php`
- `taskflow/bootstrap/app.php`
- `taskflow/routes/api.php`

### Change Log

- 2026-05-29 — Implemented Story 3.2 (Retry Policy and Failed Jobs). Added `BaseJob` abstract with `tries=5` + exponential backoff `[1,5,25,125]`; added `job_class` column + indexes on `failed_jobs`; added `RecordFailedJobClass` listener wired via `Event::listen` in `AppServiceProvider::boot()`; added new `App\Modules\Operations` with `ListFailedJobsController` + `RetryFailedJobController` (admin-gated); registered daily `queue:prune-failed --hours=720` via `withSchedule()` in `bootstrap/app.php`. Existing alpha jobs untouched per fidelity rule.
- 2026-05-29 — Code review hardening (3 patches + 1 spec amendment): wrapped retry in `DB::transaction()` + `lockForUpdate()` to prevent concurrent double-enqueue; replaced truthy `if ($x = $request->input(...))` filter check with `$request->filled(...)` (handles `job_class=0` correctly); normalised `failed_at` to ISO 8601 UTC in `FailedJobResource` (architecture §3.3 compliance); amended AC5 to remove the 409 promise that the Scope Decision had made unreachable. Full suite re-passes 175/549. 5 lower-priority items deferred to `_bmad-output/improvement-later.md`.
