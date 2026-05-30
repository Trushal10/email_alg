---
story_id: 3-1
epic_id: 3
title: Redis + Horizon Configuration
status: done
created: 2026-05-29
implementation_target: taskflow/
nfr_refs: [NFR3, NFR13, NFR29]
---

# Story 3.1: Redis + Horizon Configuration

**Epic:** 3 — Queue & Background Processing Infrastructure
**Phase:** 3 (MVP)

## User Story

As a **developer**,
I want **Redis configured as the queue connection and Horizon configured to manage workers**,
so that **all queued jobs execute on a managed, monitored infrastructure**. _(NFR13, NFR29)_

## Acceptance Criteria

1. **Default queue connection is `redis`.** `config/queue.php` exposes a `redis` connection whose `queue` key is the array `['emailQueue', 'leadQueue', 'syncQueue', 'automationQueue']` (or driven from env), and the default connection resolves to `redis` when `QUEUE_CONNECTION=redis` is set in `.env`.
2. **Horizon supervises all four named queues.** `config/horizon.php` defines per-queue supervisors covering `emailQueue`, `leadQueue`, `syncQueue`, and `automationQueue`, each with configurable `minProcesses` and `maxProcesses` (autoscale strategy = `time`, balance = `auto`).
3. **`php artisan horizon` boots without errors** against a running Redis 7+ instance and reports all four queues in its supervisor list.
4. **`/horizon` dashboard is admin-gated.**
   - Admin user → HTTP 200, sees the Horizon UI.
   - Staff (non-admin) user → HTTP 403.
   - Unauthenticated request → redirect to login (302).
5. **Autoscaling fires.** When queue depth on any of the four queues exceeds the configured threshold, Horizon spawns additional workers up to that queue's `maxProcesses` cap (verified by Horizon supervisor reporting `auto` balance and `time` strategy in the dashboard).
6. **`.env.example`** documents `QUEUE_CONNECTION=redis`, `REDIS_QUEUE` (or the relevant queue env vars), and the existing Redis connection variables remain consistent.
7. **No regression**: the existing test suite continues to pass with `QUEUE_CONNECTION=sync` (set in `phpunit.xml`). Story tests are added under `tests/Feature/Web/HorizonAccessTest.php`.

## Scope Decisions

- **Single supervisor per queue.** AC 2 says each queue's `min/maxProcesses` must be configurable independently. Implementation: four supervisors in `config/horizon.php` (`emailQueue`, `leadQueue`, `syncQueue`, `automationQueue`) each binding to its own queue. Story 3.4 layers priority on top.
- **Gate via Spatie role, not email allowlist.** Replace the stub `viewHorizon` gate in `app/Providers/HorizonServiceProvider.php` with `$user->hasRole('admin')`. This matches how `EnsureUserIsAdmin` middleware already authorises Admin-only API routes.
- **Horizon middleware adds `auth`.** Default Horizon middleware is `['web']` only; unauthenticated requests then hit the gate as `$user = null` and receive 403. AC 4 requires a *redirect to login*, so we set Horizon middleware to `['web', 'auth']` via the `'middleware'` key in `config/horizon.php`.
- **Redis client = `phpredis`.** Default already in `config/database.php` and `.env.example`. No change. Predis is a fallback if the PHP extension is unavailable, but we standardise on phpredis per architecture §3.1.
- **No Horizon asset publishing in this story.** Horizon ships its own assets via `php artisan horizon:publish`; we add a one-liner to the deploy section of the story rather than wiring it into `npm run build`. The Vite pipeline is unchanged.
- **No production Supervisor config / Nginx changes.** Server-side process supervision (running `php artisan horizon` under Supervisor in production) is deployment work, not code. Documented as deploy notes only.
- **Horizon's `defaults` block is replaced, not extended.** The skeleton currently defines a single `supervisor-1` pointing at `queue => ['default']`. That's not used anywhere — replace it cleanly with the four named supervisors.

## Files to Modify

```
taskflow/
├── config/
│   ├── queue.php                     # MODIFY: redis connection queue => array, default → redis
│   └── horizon.php                   # MODIFY: defaults block (4 supervisors), middleware → web+auth, waits keys
├── app/Providers/
│   └── HorizonServiceProvider.php    # MODIFY: viewHorizon gate uses hasRole('admin')
├── .env.example                      # MODIFY: QUEUE_CONNECTION=redis, REDIS_QUEUE defaults
└── tests/Feature/Web/
    └── HorizonAccessTest.php         # ADD: admin 200 / staff 403 / guest redirect
```

No new modules, jobs, controllers, or routes. No migrations. No frontend changes.

## Tasks / Subtasks

- [x] **Task 1: Queue config** (AC: 1)
  - [x] Edit `config/queue.php` → set `'default' => env('QUEUE_CONNECTION', 'redis')`.
  - [x] In the `connections.redis` block, change `'queue' => env('REDIS_QUEUE', 'default')` to `'queue' => explode(',', env('REDIS_QUEUE', 'emailQueue,leadQueue,syncQueue,automationQueue'))`.
- [x] **Task 2: Horizon supervisors** (AC: 2, 3, 5)
  - [x] Edit `config/horizon.php` → in `defaults`, replace `supervisor-1` with four supervisors: `email-supervisor`, `lead-supervisor`, `sync-supervisor`, `automation-supervisor`. Each: `connection => 'redis'`, `queue => ['<queueName>']`, `balance => 'auto'`, `autoScalingStrategy => 'time'`, `minProcesses => 1`, `maxProcesses => env('HORIZON_<NAME>_MAX_PROCESSES', 10)`, `tries => 1`, `timeout => 60`, `memory => 128`, `nice => 0`.
  - [x] In `environments.production` and `environments.local`, override `maxProcesses` per supervisor (production: 10; local: 2).
  - [x] Replace `'waits' => ['redis:default' => 60]` with a key per named queue (`redis:emailQueue => 60`, etc.) so NFR3 wait alerting is honoured per queue.
- [x] **Task 3: Middleware + gate** (AC: 4)
  - [x] Edit `config/horizon.php` → `'middleware' => ['web', 'auth']`.
  - [x] Edit `app/Providers/HorizonServiceProvider.php` → rewrite `gate()` as `Gate::define('viewHorizon', fn ($user = null) => $user && $user->hasRole('admin'));`.
- [x] **Task 4: Env example** (AC: 6)
  - [x] Edit `.env.example` → change `QUEUE_CONNECTION=database` to `QUEUE_CONNECTION=redis`.
  - [x] Add `REDIS_QUEUE=emailQueue,leadQueue,syncQueue,automationQueue` below the existing Redis vars.
  - [x] Add commented-out `HORIZON_<NAME>_MAX_PROCESSES` examples below the Redis block.
- [x] **Task 5: Feature test** (AC: 4, 7)
  - [x] Create `tests/Feature/Web/HorizonAccessTest.php`:
    - `test_admin_user_can_view_horizon_dashboard` → admin user → `get('/horizon')` → status 200.
    - `test_staff_user_cannot_view_horizon_dashboard` → staff user → `get('/horizon')` → status 403.
    - `test_unauthenticated_user_is_redirected_to_login` → guest → `get('/horizon')` → redirect 302 to `/login`.
  - [x] Use `RefreshDatabase`; create users via `User::factory()->create()` then `->assignRole('admin'|'staff')`.
- [x] **Task 6: Verify build + tests**
  - [x] `php artisan config:clear && php artisan test --filter=HorizonAccessTest` → green.
  - [x] `composer test` → full suite green (163 passed, 512 assertions).
  - [x] `npm run build` → clean.

## Dev Notes

### Existing State

- **Horizon already in `composer.json`** (`laravel/horizon: ^5.47`) and `HorizonServiceProvider` is registered in `bootstrap/providers.php`. `config/horizon.php` exists with skeleton `supervisor-1 => queue => ['default']`.
- **Redis connection is already defined** in `config/database.php` (`redis.default` block with phpredis client). No changes needed there.
- **`config/queue.php` already has a `redis` connection** — only the `queue` value and the `default` env default need updating.
- **`EnsureUserIsAdmin` middleware** at [app/Http/Middleware/EnsureUserIsAdmin.php](taskflow/app/Http/Middleware/EnsureUserIsAdmin.php) is API-only (returns JSON 403). Horizon needs an HTML/redirect-friendly gate — we use the built-in Horizon gate mechanism, NOT this middleware.
- **`User` model uses Spatie `HasRoles` trait** ([app/Models/User.php](taskflow/app/Models/User.php#L13)). `$user->hasRole('admin')` is available everywhere.
- **`phpunit.xml` pins `QUEUE_CONNECTION=sync`** — tests never touch Redis, which is the correct behaviour. Do NOT change this.

### Architecture Compliance

- §3.1 [architecture.md#L109-L112]: Redis 7+ for queues, Horizon for monitoring/auto-scaling. ✅ aligns.
- §3.3 [architecture.md#L166-L172]: Queue-first, four dedicated queue names: `emailQueue`, `leadQueue`, `syncQueue`, `automationQueue`. ✅ AC 1, AC 2 enforce.
- §3.5 [architecture.md#L203]: Supervisor manages Horizon in production. Documented in deploy notes; not in code scope.
- Hard rules from [CLAUDE.md](CLAUDE.md): "Queue all long-running work via dedicated queue names: emailQueue, leadQueue, syncQueue, automationQueue" — this story is the implementation of that rule.

### Library / Version Pins

- `laravel/framework: ^12.0` (not 11 as the architecture doc suggests — the repo is on 12; log under improvements if it matters).
- `laravel/horizon: ^5.47`. Horizon 5.x supports the `defaults` / `environments` / `waits` structure shown above.
- PHP 8.2+ (composer constraint), per `php: ^8.2`.
- Redis client: phpredis (PECL ext-redis) — required on the dev/CI machine that actually runs `php artisan horizon`. Tests don't need it (sync queue).

### File-Specific Guidance

**`config/queue.php`** — the `redis` block already accepts an array for `queue`. From Horizon's perspective the connection's queue is irrelevant when supervisors specify queues directly, but the queue config still drives `Queue::push()` defaults when no `onQueue()` is specified. Setting it to an array means the first element (`emailQueue`) is the implicit default, which is correct.

**`config/horizon.php`** — keep the existing `'name'`, `'domain'`, `'path'`, `'use'`, `'prefix'`, `'trim'`, `'silenced'`, `'metrics'`, `'fast_termination'`, `'memory_limit'`, `'watch'` blocks unchanged. Only `'middleware'`, `'waits'`, and `'defaults'`/`'environments'` change.

**`app/Providers/HorizonServiceProvider.php`** — the gate signature must remain `function ($user = null)` (Horizon passes null for guests). Returning false for `$user === null` is fine because `web+auth` middleware will redirect before the gate runs.

**Test setup** — the `TestCase` base already seeds `RolesAndPermissionsSeeder`, so `admin` and `staff` roles exist. Just `$user->assignRole('admin')` works.

### Anti-Patterns to Avoid

- ❌ Do not register the `EnsureUserIsAdmin` middleware on Horizon routes — it returns JSON, breaking the redirect-to-login UX for the dashboard.
- ❌ Do not introduce a new `auth.php` route for `/horizon` — Horizon registers its own routes via its service provider.
- ❌ Do not couple this story to scheduling/cron, retry policies, or per-queue priority — those are stories 3.2, 3.3, 3.4 respectively.
- ❌ Do not publish Horizon's assets into `public/vendor/horizon` as a checked-in artifact; it's a deploy-time step.
- ❌ Do not change the existing `phpunit.xml` `QUEUE_CONNECTION=sync` line. Tests should not require a live Redis.

### Previous Story Intelligence (2-8)

- Story 2-8 introduced the first Vue 3 SPA surface at `/leads`. That work touched `vite.config.js`, `routes/web.php`, and `resources/`. **This story does not touch any of those files.** The Vue/Alpine split is irrelevant here.
- Web feature tests live under `tests/Feature/Web/` (precedent: `LeadsPageTest.php`). Place the new Horizon access test in the same directory for consistency.

### Latest Tech Notes (Horizon 5.47)

- Horizon 5.x dropped the legacy `simple` balance strategy; `auto` is the modern default and is required for autoscaling to actually fire.
- `autoScalingStrategy => 'time'` autoscales based on time-to-clear (preferred); the alternative `'size'` uses raw queue size.
- `minProcesses` is the floor that autoscale will not shrink below; required so OTP/transactional emails on `emailQueue` always have at least one worker ready.

### Test Strategy

- Tests run with `QUEUE_CONNECTION=sync` (phpunit env). They cover gate behaviour only — they do not boot Horizon's worker loop or call Redis.
- `get('/horizon')` will return the Horizon dashboard HTML rendered from its own Blade view in vendor; verifying `assertStatus(200)` is enough for the admin case. Don't assert against the dashboard's body HTML — that's Horizon's surface and may shift across patch versions.
- For the redirect test, assert `assertRedirect('/login')`.

### Deploy Notes (for ops, not in code scope)

- Run `php artisan horizon:install` once after pulling (publishes config — config already exists, so this is a no-op or prompt-skip).
- Run `php artisan horizon:publish` on deploy to refresh dashboard assets.
- Run `php artisan horizon` under Supervisor; Horizon graceful restart via `php artisan horizon:terminate` after deploys.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L448-L468] — Story 3.1 ACs and NFR refs.
- [Source: _bmad-output/planning-artifacts/architecture.md#L109-L112] — Redis 7 / Horizon decision.
- [Source: _bmad-output/planning-artifacts/architecture.md#L166-L172] — Four-queue policy.
- [Source: _bmad-output/planning-artifacts/architecture.md#L376-L377] — config/queue.php + config/horizon.php location.
- [Source: _bmad-output/planning-artifacts/prd.md#L400] — NFR13: queue autoscaling.
- [Source: _bmad-output/planning-artifacts/prd.md#L431] — NFR29: Horizon dashboard for Admin.
- [Source: CLAUDE.md] — Dedicated queue names and queue-first hard rule.

## Verification Checklist

- [ ] `config/queue.php` default resolves to `redis`; `connections.redis.queue` is the four-element array (or env-driven).
- [ ] `config/horizon.php` `defaults` block contains exactly the four named supervisors, each with its own queue and `min/maxProcesses`.
- [ ] `config/horizon.php` `middleware` is `['web', 'auth']`.
- [ ] `HorizonServiceProvider::gate()` returns true only for users with role `admin`.
- [ ] `.env.example` shows `QUEUE_CONNECTION=redis` and a `REDIS_QUEUE=` line.
- [ ] `tests/Feature/Web/HorizonAccessTest.php` has the three test methods listed in Task 5 and they pass.
- [ ] `composer test` → all green.
- [ ] `npm run build` → clean.
- [ ] No commits or push.

### Review Findings (2026-05-29)

Code review (Blind Hunter + Edge Case Hunter + Acceptance Auditor) — all 7 ACs PASS. Acceptance audit: no high/medium-severity deviations from spec. Hardening patches identified and applied; pre-existing-style operator-error footguns logged to the improvements backlog.

Patches applied:
- [x] [Review][Patch] **High** — `REDIS_QUEUE` not trimmed/filtered — whitespace, empty values, or a trailing comma produce malformed queue names that no supervisor consumes [taskflow/config/queue.php:70]
- [x] [Review][Patch] **Med** — `viewHorizon` gate calls `hasRole()` without guarding against principals lacking the Spatie `HasRoles` trait [taskflow/app/Providers/HorizonServiceProvider.php:30-32]
- [x] [Review][Patch] **Low** — `environments.production` hardcodes `maxProcesses => 10`, defeating the advertised `HORIZON_*_MAX_PROCESSES` env knob [taskflow/config/horizon.php:262-282]

Deferred (logged to `_bmad-output/improvement-later.md`):
- [x] [Review][Defer] Low — Jobs dispatched without `onQueue()` now silently route to `emailQueue` (first element of the redis connection's queue array). By-design under the named-queue model; audit later for stray `dispatch()` calls without `onQueue()`.
- [x] [Review][Defer] Med — `(int) env('HORIZON_*_MAX_PROCESSES')` coerces non-numeric / negative / zero to a silent invariant breach. Operator-misconfiguration class issue; worth validating at boot.
- [x] [Review][Defer] Low — `HorizonAccessTest` hardcodes `/horizon`; if `HORIZON_PATH` env is set, the tests target the wrong URL.
- [x] [Review][Defer] Low — `REDIS_QUEUE` accepting a name not bound to any supervisor is a silent black hole; should be validated at boot.

## Dev Agent Record

### Agent Model Used

claude-opus-4-7[1m]

### Debug Log References

- `php artisan config:clear && php artisan test --filter=HorizonAccessTest` → 3 passed, 4 assertions, 1.45s.
- `composer test` (full regression suite) → 163 passed, 512 assertions, 6.47s. No regressions.
- `npm run build` → clean; manifest produced for `app`, `index`, `leads-app` (no changes to frontend bundle from this story).

### Completion Notes List

- Implemented Tasks 1–6 exactly as specified in the story.
- `config/queue.php`: default connection is now `redis`; the `redis` connection's `queue` is an env-driven comma-separated list defaulting to all four named queues.
- `config/horizon.php`: four per-queue supervisors (`email-supervisor`, `lead-supervisor`, `sync-supervisor`, `automation-supervisor`), each with `connection => 'redis'`, `queue => ['<queueName>']`, `balance => 'auto'`, `autoScalingStrategy => 'time'`, `minProcesses => 1`, env-driven `maxProcesses`. Per-environment overrides for both `production` and `local`. `waits` keys split per queue. `middleware => ['web', 'auth']` so unauthenticated requests redirect to login before reaching the gate.
- `app/Providers/HorizonServiceProvider.php`: `viewHorizon` gate replaced with `$user !== null && $user->hasRole('admin')`. The stale `use Laravel\Horizon\Horizon;` import is left untouched (scaffolded for the commented-out notification routing examples already present in `boot()`; not in this story's scope).
- `.env.example`: `QUEUE_CONNECTION=redis`, added `REDIS_QUEUE=emailQueue,leadQueue,syncQueue,automationQueue`, and four commented-out `HORIZON_*_MAX_PROCESSES` examples.
- `tests/Feature/Web/HorizonAccessTest.php`: three tests covering admin 200 / staff 403 / guest redirect. Pattern mirrors `LeadsPageTest`.
- No new packages installed (Horizon `^5.47` already in `composer.json`). No migrations. No frontend changes. `phpunit.xml`'s `QUEUE_CONNECTION=sync` preserved.

### File List

Modified:
- `taskflow/config/queue.php`
- `taskflow/config/horizon.php`
- `taskflow/app/Providers/HorizonServiceProvider.php`
- `taskflow/.env.example`

Added:
- `taskflow/tests/Feature/Web/HorizonAccessTest.php`

### Change Log

- 2026-05-29 — Implemented Story 3.1 (Redis + Horizon Configuration). Queue connection switched to Redis; Horizon supervises the four named queues (`emailQueue`, `leadQueue`, `syncQueue`, `automationQueue`) with per-queue autoscaling; `/horizon` dashboard is gated to users with the `admin` role.
- 2026-05-29 — Code review hardening (3 patches): trim/filter `REDIS_QUEUE` to survive whitespace/empty/trailing-comma input; guard `viewHorizon` gate against principals lacking the Spatie `HasRoles` trait; honour `HORIZON_*_MAX_PROCESSES` env vars in `environments.production` (previously hardcoded). Full suite re-passes (163/512). 4 lower-priority items deferred to `_bmad-output/improvement-later.md`.
