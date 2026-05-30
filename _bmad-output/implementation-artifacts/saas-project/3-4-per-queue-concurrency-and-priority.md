---
story_id: 3-4
epic_id: 3
title: Per-Queue Concurrency and Priority
status: done
created: 2026-05-29
implementation_target: taskflow/
---

# Story 3.4: Per-Queue Concurrency and Priority

**Epic:** 3 — Queue & Background Processing Infrastructure
**Phase:** 3 (MVP)

## User Story

As an **operator**,
I want **a dedicated worker pool for `emailQueue` and a priority-ordered worker pool for the bulk queues**,
so that **OTP/transactional emails are never blocked by bulk imports or automations**.

## Acceptance Criteria

1. **Priority ordering enforced via Horizon config.** `config/horizon.php` defines two supervisors:
   - `email-supervisor` binds *only* `['emailQueue']` — a dedicated worker pool that no other queue can starve.
   - `general-supervisor` binds `['automationQueue', 'syncQueue', 'leadQueue']` in **priority order**. Workers in this pool drain `automationQueue` before `syncQueue` before `leadQueue`.
   - Together: `emailQueue` (priority 1, dedicated pool) > `automationQueue` (priority 2) > `syncQueue` (priority 3) > `leadQueue` (priority 4, lowest). Satisfies the epic AC literally for the three named queues and extends sensibly to `leadQueue`.
2. **Per-supervisor concurrency configurable.** `email-supervisor` reads `HORIZON_EMAIL_MAX_PROCESSES` (default 10). `general-supervisor` reads `HORIZON_GENERAL_MAX_PROCESSES` (default 15, the sum of the previous three).
3. **`environments.production` and `environments.local`** override `maxProcesses` for both supervisors. Local overrides drop to 2 and 4 respectively.
4. **Explicit-queue dispatch contract.** A job dispatched as `Job::dispatch(...)->onQueue('emailQueue')` (or `dispatch(new Job)->onQueue('emailQueue')`) lands on `emailQueue` regardless of the connection's default queue list. Verified by a feature test using `Queue::fake()`.
5. **No regression.** `composer test` stays green. `phpunit.xml`'s `QUEUE_CONNECTION=sync` preserved. `/horizon` admin gate (story 3-1) still works.
6. **Env config updated.** `.env.example` documents the two new env vars and notes the three legacy 3-1 vars (`HORIZON_LEAD_MAX_PROCESSES`, `HORIZON_SYNC_MAX_PROCESSES`, `HORIZON_AUTOMATION_MAX_PROCESSES`) are deprecated — workers from `general-supervisor` now share a pool.

## Scope Decisions

- **Hybrid two-supervisor design, not one-supervisor or four-supervisor.** The most literal AC1 reading ("workers drain emailQueue before automationQueue before syncQueue") points at a single supervisor with priority-ordered queues. But that would put OTP work in the same pool as bulk imports — a flood on `leadQueue` could still delay `emailQueue` if workers are mid-tick. The user value (epic header) is explicit: "OTP emails are not blocked by bulk imports". The dedicated `email-supervisor` is the only design that guarantees this. `general-supervisor` handles the remaining three queues in priority order, which is the canonical Horizon idiom.
- **Drop the four-supervisor design from 3-1.** Story 3-1's four per-queue supervisors implement concurrency but NOT cross-queue priority — three separate worker pools that don't know about each other can't prioritise. The four-pool design is replaced; the four named queues remain.
- **Add `leadQueue` as priority 4.** The epic AC explicitly orders emailQueue/automationQueue/syncQueue but doesn't mention leadQueue. Since leadQueue is the bulk-import lane (CSV imports from story 2-6), placing it last in priority matches the user-value framing.
- **Single shared pool for non-email queues.** With `auto` balance, Horizon dynamically allocates `general-supervisor` workers across the three queues based on depth. A spike in `automationQueue` will pull workers off `syncQueue`/`leadQueue` — which is the intended priority semantic.
- **No new `priority` field per supervisor.** Horizon has no such field. Priority emerges from queue order in the supervisor's `queue` array. AC1's literal text ("Horizon config defines priority per queue") is honoured by queue-list ordering.
- **No worker dispatch routing changes.** AC4 is satisfied by Laravel's existing `onQueue()` behaviour — no code in our application needs to change for it to work. We only add a *test* asserting the contract holds.

## Files to Add / Modify

```
taskflow/
├── config/
│   └── horizon.php                                # MODIFY: defaults block (2 supervisors), environments overrides
├── .env.example                                   # MODIFY: HORIZON_EMAIL_MAX_PROCESSES + new HORIZON_GENERAL_MAX_PROCESSES, deprecate 3 vars
└── tests/Feature/
    ├── Console/
    │   └── HorizonSupervisorPriorityTest.php      # ADD: config asserts both supervisors + queue order
    └── Queue/
        └── ExplicitQueueDispatchTest.php          # ADD: AC4 — onQueue('emailQueue') routes correctly
```

No new packages, migrations, routes, controllers, or services. No frontend changes.

## Tasks / Subtasks

- [x] **Task 1: Restructure `config/horizon.php` `defaults`** (AC: 1, 2)
  - [x] Replace the existing four supervisors (`email-supervisor`, `lead-supervisor`, `sync-supervisor`, `automation-supervisor`) with TWO supervisors:
    - `email-supervisor`: `connection => 'redis'`, `queue => ['emailQueue']`, `balance => 'auto'`, `autoScalingStrategy => 'time'`, `minProcesses => 1`, `maxProcesses => (int) env('HORIZON_EMAIL_MAX_PROCESSES', 10)`, `maxTime => 0`, `maxJobs => 0`, `memory => 128`, `tries => 1`, `timeout => 60`, `nice => 0`.
    - `general-supervisor`: identical fields except `queue => ['automationQueue', 'syncQueue', 'leadQueue']` and `maxProcesses => (int) env('HORIZON_GENERAL_MAX_PROCESSES', 15)`.

- [x] **Task 2: Update `environments` overrides** (AC: 3)
  - [x] In `environments.production`: keep BOTH supervisors with `balanceMaxShift => 1`, `balanceCooldown => 3`. Use the same env vars.
  - [x] In `environments.local`: `email-supervisor` → `maxProcesses => 2`; `general-supervisor` → `maxProcesses => 4`.
  - [x] Remove the four old supervisor entries from both `environments` blocks.

- [x] **Task 3: Keep `waits` keys for all four queues** (AC: 1)
  - [x] Confirm `config/horizon.php`'s `waits` block still contains `redis:emailQueue`, `redis:automationQueue`, `redis:syncQueue`, `redis:leadQueue` (60s each — added in 3-1). No change needed; verify.

- [x] **Task 4: Update `.env.example`** (AC: 6)
  - [x] Replace the four commented `HORIZON_*_MAX_PROCESSES` lines (added in 3-1) with two: `# HORIZON_EMAIL_MAX_PROCESSES=10` and `# HORIZON_GENERAL_MAX_PROCESSES=15`. Below them add `# Deprecated since story 3-4: HORIZON_LEAD_MAX_PROCESSES, HORIZON_SYNC_MAX_PROCESSES, HORIZON_AUTOMATION_MAX_PROCESSES — workers share the general-supervisor pool.`

- [x] **Task 5: Feature test — supervisor priority config** (AC: 1, 2)
  - [x] Create `tests/Feature/Console/HorizonSupervisorPriorityTest.php` extending `Tests\TestCase`.
  - [x] Read `config('horizon.defaults')` and assert:
    - Exactly two keys: `email-supervisor` and `general-supervisor`.
    - `email-supervisor.queue === ['emailQueue']`.
    - `general-supervisor.queue === ['automationQueue', 'syncQueue', 'leadQueue']` (exact order).
    - `email-supervisor.maxProcesses === 10` (default) and `general-supervisor.maxProcesses === 15` (default).
    - Both have `balance === 'auto'` and `autoScalingStrategy === 'time'`.
  - [x] Also assert `config('horizon.environments.local.email-supervisor.maxProcesses') === 2` and `config('horizon.environments.local.general-supervisor.maxProcesses') === 4`.

- [x] **Task 6: Feature test — explicit-queue dispatch contract** (AC: 4)
  - [x] Create `tests/Feature/Queue/ExplicitQueueDispatchTest.php` extending `Tests\TestCase`.
  - [x] Use one of the existing alpha jobs (e.g. `App\Jobs\SendEmailVerificationJob`) which can be instantiated with a user id. Pattern: `Queue::fake(); SendEmailVerificationJob::dispatch($userId)->onQueue('emailQueue'); Queue::assertPushed(SendEmailVerificationJob::class, fn ($job) => $job->queue === 'emailQueue');`.
  - [x] Add a second case asserting `->onQueue('leadQueue')` routes to `leadQueue` (proves the contract is generic, not just emailQueue).

- [x] **Task 7: Verify build + tests**
  - [x] `php artisan config:clear && php artisan test --filter='HorizonSupervisorPriorityTest|ExplicitQueueDispatchTest'` → green.
  - [x] `composer test` → full suite green.
  - [x] `npm run build` → clean (no frontend changes).

## Dev Notes

### Existing State

- `config/horizon.php` from story 3-1 ([taskflow/config/horizon.php:202-259](taskflow/config/horizon.php#L202-L259)) currently defines four supervisors (`email-supervisor`, `lead-supervisor`, `sync-supervisor`, `automation-supervisor`), each binding one queue. Story 3-2's code review added env-driven `maxProcesses` in the `environments.production` overrides. This story replaces ALL four with two.
- `config/queue.php` ([taskflow/config/queue.php:67-74](taskflow/config/queue.php#L67-L74)) has `'queue' => array_values(array_filter(array_map('trim', explode(',', env('REDIS_QUEUE', 'emailQueue,leadQueue,syncQueue,automationQueue')))))` — the *connection*-level queue list. This is the list of queues the connection knows about; it doesn't determine supervisor priority. **Do not change this.** The default `REDIS_QUEUE` ordering happens to put `emailQueue` first, which is fine.
- All six existing alpha jobs already use `->onQueue(...)` explicitly when they need a non-default queue. See [SendEmailVerificationJob.php](taskflow/app/Jobs/SendEmailVerificationJob.php) (no `onQueue` — uses default), [CompileDataExportJob.php:48](taskflow/app/Jobs/CompileDataExportJob.php#L48) (`->onQueue('emailQueue')`), [ImportLeadsController](taskflow/app/Modules/Leads/Controllers/Api/ImportLeadsController.php) (`->onQueue('leadQueue')`). AC4's contract is already exercised in production code.
- `.env.example` from story 3-1 ([taskflow/.env.example#L51-54]) lists four `HORIZON_*_MAX_PROCESSES` lines (commented). Three become deprecated; one is kept.
- 3-1's `HorizonAccessTest` ([taskflow/tests/Feature/Web/HorizonAccessTest.php](taskflow/tests/Feature/Web/HorizonAccessTest.php)) only tests the `/horizon` gate — not supervisor config. It will continue to pass after restructure.

### Architecture Compliance

- §3.3 [architecture.md#L166-L172] — four named queues (`emailQueue`, `leadQueue`, `syncQueue`, `automationQueue`). Preserved. ✅
- §3.5 [architecture.md#L200-L203] — Horizon under Supervisor in production. Restructured supervisors still spin up under the same `php artisan horizon` command. ✅
- Hard rules from CLAUDE.md — queue-first, dedicated queue names. ✅. `emailQueue` is now strictly isolated → matches the spirit of "emailQueue is for OTP/transactional, never blocked".
- PRD NFR3: "queue p95 < 60s from enqueue to start" — the dedicated `email-supervisor` makes this trivially achievable for emailQueue under any general-pool load. ✅

### Library / Version Pins

- `laravel/horizon: ^5.47` — `queue` field accepts an array; the array order is the drain priority (Horizon docs / `Illuminate\Queue\Worker::getNextJob` iterates queues in array order). The `balance => 'auto'` strategy then auto-scales workers across the queues based on depth-vs-time.
- `laravel/framework: ^12.0` — `Job::dispatch()->onQueue($name)` is the standard API; `$job->queue` is the public property recorded by `Queue::fake()`.

### File-Specific Guidance

**`config/horizon.php`** — the cleanest restructure replaces both `defaults` and `environments` supervisor maps. Keep the surrounding blocks (`name`, `path`, `use`, `prefix`, `middleware`, `waits`, `trim`, `silenced`, `metrics`, `fast_termination`, `memory_limit`, `watch`) UNCHANGED. The story 3-1 review patched `environments.production` to honour env vars; preserve that pattern in the new structure.

**`.env.example`** — example block after the existing `REDIS_QUEUE=...` line:

```
# HORIZON_EMAIL_MAX_PROCESSES=10
# HORIZON_GENERAL_MAX_PROCESSES=15

# Deprecated since story 3-4 (per-queue pools were consolidated):
# HORIZON_LEAD_MAX_PROCESSES, HORIZON_SYNC_MAX_PROCESSES, HORIZON_AUTOMATION_MAX_PROCESSES
```

**Test fixture — `ExplicitQueueDispatchTest`**: use a real alpha job (`SendEmailVerificationJob`) rather than introducing a `TestJob` helper. The job's constructor takes `int $userId`. No need to seed a real user — `Queue::fake()` intercepts before the handler runs, so the user lookup never executes.

### Test Strategy

- AC1/AC2/AC3 are config-level — tests assert `config('horizon.defaults')` and `config('horizon.environments.local')` structure. Cheap and deterministic.
- AC4 uses `Queue::fake()` which records `pushed` jobs along with their queue name. Pattern matches story 3-2's retry test (`tests/Feature/Api/Admin/FailedJobsTest.php`).
- Do NOT try to run actual Horizon workers in tests — `phpunit.xml`'s `QUEUE_CONNECTION=sync` means no Redis is required and no workers run.
- AC1's actual drain-priority behaviour (workers picking from `automationQueue` before `syncQueue`) is Horizon-internal and unit-tested in the Horizon package itself. We test the contract — the supervisor's queue array order — not Horizon's runtime behaviour.

### Anti-Patterns to Avoid

- ❌ Do not introduce a `priority` field in the supervisor config — Horizon has no such field.
- ❌ Do not add an `App\Jobs\TestJob` helper class — use an existing alpha job to exercise the contract.
- ❌ Do not change `config/queue.php`'s `redis.queue` list — it's the connection-known queues, not the worker priority.
- ❌ Do not retrofit any alpha job's `onQueue()` calls — the contract holds because Laravel routes by the passed queue name.
- ❌ Do not change `phpunit.xml`'s `QUEUE_CONNECTION=sync`.
- ❌ Do not split `general-supervisor` back into three per-queue supervisors — that would lose cross-queue priority semantics.

### Previous Story Intelligence

- **3-1** introduced the four per-queue supervisors. This story consolidates them into two supervisors. The named queues themselves don't change.
- **3-1 code review** noted: "`environments.production` hardcodes `maxProcesses => 10`, defeating the advertised `HORIZON_*_MAX_PROCESSES` env knob." Patch applied in 3-1's review made the env vars honoured in production overrides. **Preserve that pattern**: the new `email-supervisor` and `general-supervisor` production overrides MUST also use `(int) env(...)` for their `maxProcesses`.
- **3-2** added `Modules/Operations` for admin-side ops endpoints. Not relevant to 3-4 but story 3-5 will return there for `/api/v1/admin/queue-metrics`.
- **3-3** added `scheduler:heartbeat` to `withSchedule()`. Not relevant.
- **3-3 code review deferral** D3 ("multi-server clock skew on shared heartbeat key") is unrelated.

### Deploy Notes

When deploying this story to an environment that already has 3-1's four supervisors cached:

```bash
php artisan config:clear   # drops bootstrap/cache/config.php so the new supervisor map is read
php artisan horizon:terminate
# (Supervisor / your deploy pipeline restarts horizon, which now spawns email-supervisor + general-supervisor)
```

Without `config:clear`, Horizon keeps the four-supervisor map from `bootstrap/cache/config.php` and tries to spawn the deprecated `lead-supervisor` / `sync-supervisor` / `automation-supervisor`.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L511-L524] — Story 3.4 ACs.
- [Source: _bmad-output/planning-artifacts/architecture.md#L166-L172] — four-queue policy.
- [Source: _bmad-output/planning-artifacts/prd.md] — NFR3 queue p95 < 60s.
- [Source: taskflow/config/horizon.php] — current 4-supervisor state from 3-1.
- [Source: taskflow/config/queue.php] — connection queue list from 3-1 + review.
- [Source: CLAUDE.md] — queue naming + hard rules.

## Verification Checklist

- [x] `config/horizon.php` `defaults` has exactly two supervisor entries: `email-supervisor` and `general-supervisor`.
- [x] `email-supervisor.queue === ['emailQueue']` and `general-supervisor.queue === ['automationQueue', 'syncQueue', 'leadQueue']` in that order.
- [x] Production overrides honour `HORIZON_EMAIL_MAX_PROCESSES` and `HORIZON_GENERAL_MAX_PROCESSES` env vars.
- [x] Local overrides set both supervisors' `maxProcesses` to (2, 4) respectively.
- [x] `waits` block still has all four `redis:<queue>` keys (unchanged from 3-1).
- [x] `.env.example` documents the two new env vars and marks the three legacy ones deprecated.
- [x] `tests/Feature/Console/HorizonSupervisorPriorityTest.php` asserts the supervisor structure.
- [x] `tests/Feature/Queue/ExplicitQueueDispatchTest.php` asserts `onQueue('emailQueue')` and `onQueue('leadQueue')` route correctly via `Queue::fake()`.
- [x] `composer test` → all green.
- [x] `npm run build` → clean.
- [x] No commits or push.

### Review Findings (2026-05-29)

Code review (Blind Hunter + Edge Case Hunter + Acceptance Auditor) — all 6 ACs PASS, no high/medium-severity AC deviations. Two High-severity hardening patches identified and applied; one operational doc gap (deploy clear) added; 5 lower-priority items deferred.

Patches applied:
- [x] [Review][Patch] **High** — `HorizonSupervisorPriorityTest` asserted `maxProcesses` as integer literals; a developer-`.env` `HORIZON_*_MAX_PROCESSES` override would break the suite. Pinned both env vars to 10/15 with `force="true"` in `phpunit.xml` [taskflow/phpunit.xml:34-35]
- [x] [Review][Patch] **High** — `.env.example` advertised `HORIZON_*_MAX_PROCESSES` as knobs but the `environments.local` block hardcoded 2/4 so they were no-ops in local dev. Clarified intent: the knobs apply to **production only**; local caps are deliberately hardcoded to keep dev machines lightweight. Updated both `config/horizon.php` (with explanatory comment) and `.env.example` [taskflow/config/horizon.php:247-256, taskflow/.env.example:50]
- [x] [Review][Patch] Low — Added Deploy Notes block to this story file with the required `php artisan config:clear && php artisan horizon:terminate` sequence (otherwise cached config from 3-1's four supervisors stays and Horizon tries to spawn deprecated names) [_bmad-output/implementation-artifacts/saas-project/3-4-...md Deploy Notes]

Deferred (logged to `_bmad-output/improvement-later.md`):
- [x] [Review][Defer] Med — `(int) env('HORIZON_EMAIL_MAX_PROCESSES'/'HORIZON_GENERAL_MAX_PROCESSES')` coerces non-numeric / negative / 0 the same way 3-1's vars did; the original deferred item from 3-1 (validate at boot) now applies to 3-4's new vars too.
- [x] [Review][Defer] Med — `leadQueue`'s 60s `waits` alarm fires spuriously under sustained `automationQueue`/`syncQueue` general-pool load, since `leadQueue` is intentionally priority 4. Raise threshold or document the priority-induced expected wait.
- [x] [Review][Defer] Med — `automationQueue` is an orphan binding in `general-supervisor` until Epic 8 (automations, post-MVP) ships. Harmless but documenting reservations would prevent confusion.
- [x] [Review][Defer] Low — No supervisor binds the framework-default `'default'` queue, so any third-party package job dispatched as `->onQueue('default')` would be stranded. The `REDIS_QUEUE` first-element default still routes plain `dispatch(new Job)` to `emailQueue`.
- [x] [Review][Defer] Low — `SendEmailVerificationJob::$tries = 5` overrides supervisor `tries = 1`. Job-level wins per Laravel semantics; the supervisor's `tries=1` is misleading scaffold from the Horizon defaults. Align across supervisors and existing alpha jobs in a follow-up.

## Dev Agent Record

### Agent Model Used

claude-opus-4-7[1m]

### Debug Log References

- `php artisan test --filter='HorizonSupervisorPriorityTest|ExplicitQueueDispatchTest'` → 7 passed (20 assertions), 0.59s.
- `composer test` → 185 passed (577 assertions), 7.23s. No regressions (+7 vs prior story).
- `npm run build` → clean.

### Completion Notes List

- Tasks 1–7 implemented exactly as specified.
- `config/horizon.php` `defaults` now has exactly two supervisors: `email-supervisor` (dedicated to `emailQueue`) and `general-supervisor` (priority-ordered `[automationQueue, syncQueue, leadQueue]`). The four-supervisor design from story 3-1 is replaced — named queues themselves unchanged.
- `environments.production` overrides preserve story 3-2's env-var-driven `maxProcesses` pattern (both supervisors honour `HORIZON_EMAIL_MAX_PROCESSES` / `HORIZON_GENERAL_MAX_PROCESSES`). `environments.local` caps both at small values (2 and 4) for development.
- `waits` block (added in 3-1) still tracks all four named queues — no change. NFR3 alerting still covers `redis:leadQueue` even though `leadQueue` is now the lowest-priority lane in `general-supervisor`.
- `.env.example` now exposes the two new env vars and explicitly marks the three legacy vars deprecated (`HORIZON_LEAD_MAX_PROCESSES`, `HORIZON_SYNC_MAX_PROCESSES`, `HORIZON_AUTOMATION_MAX_PROCESSES`).
- AC4 (the explicit-queue dispatch contract) is satisfied by Laravel's built-in `->onQueue($name)` routing — no application code change was needed; only the feature test asserting the contract was added.
- `HorizonAccessTest` from story 3-1 still passes — only the gate is tested there, not the supervisor structure.

### File List

Added:
- `taskflow/tests/Feature/Console/HorizonSupervisorPriorityTest.php`
- `taskflow/tests/Feature/Queue/ExplicitQueueDispatchTest.php`

Modified:
- `taskflow/config/horizon.php`
- `taskflow/.env.example`

### Change Log

- 2026-05-29 — Implemented Story 3.4 (Per-Queue Concurrency and Priority). Replaced the four per-queue Horizon supervisors from story 3-1 with a hybrid two-supervisor design: `email-supervisor` (dedicated `emailQueue`) + `general-supervisor` (`automationQueue` > `syncQueue` > `leadQueue` in priority order). Consolidated env vars into `HORIZON_EMAIL_MAX_PROCESSES` and `HORIZON_GENERAL_MAX_PROCESSES`; deprecated three legacy vars. Two feature tests added covering supervisor structure and the `->onQueue()` dispatch contract.
- 2026-05-29 — Code review hardening (3 patches): pinned `HORIZON_EMAIL_MAX_PROCESSES` and `HORIZON_GENERAL_MAX_PROCESSES` in `phpunit.xml` (force=true) so a developer-`.env` override can't break the suite; clarified the env knobs apply to **production only** in `.env.example` + `config/horizon.php` comments (local hardcoded to 2/4 by design); added a Deploy Notes section requiring `php artisan config:clear && php artisan horizon:terminate` post-deploy so the cached 4-supervisor map from 3-1 is dropped. Full suite re-passes 185/577. 5 lower-priority items deferred to `_bmad-output/improvement-later.md`.
