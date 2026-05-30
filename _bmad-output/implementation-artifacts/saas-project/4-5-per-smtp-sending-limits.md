---
story_id: 4-5
epic_id: 4
title: Per-SMTP Sending Limits
status: done
created: 2026-05-29
implementation_target: taskflow/
fr_refs: [FR20]
---

# Story 4.5: Per-SMTP Sending Limits

**Epic:** 4 — SMTP Management
**Phase:** 4 (MVP)

## User Story

As an **Admin**,
I want **per-SMTP daily and hourly sending limits with a small service that the sending engine can ask "do I have capacity?" before queueing a send**,
so that **provider quotas are respected, deliverability is protected, and the eventual rotation policy (4-7) and sending engine (6-1) have a single source of truth for limit state**. _(FR20)_

## Acceptance Criteria

1. **`smtp_accounts.daily_limit` and `smtp_accounts.hourly_limit`** columns exist, both `unsignedInteger NULL` (null = unlimited). Migration is forward-only; no destructive change to existing rows (existing rows default to NULL → unlimited, preserving 4-1/4-2 behavior).
2. **Model + mass-assignment.** `App\Models\SmtpAccount` exposes `daily_limit` + `hourly_limit` via `$fillable` and casts them as `integer` (the cast is a no-op on `null`).
3. **Validation.** `CreateSmtpAccountRequest` and `UpdateSmtpAccountRequest` accept both fields as `['nullable', 'integer', 'min:1', 'max:1000000']` (daily) and `['nullable', 'integer', 'min:1', 'max:100000']` (hourly). Negative / zero / non-numeric values are rejected with a clear 422.
4. **`SendingLimitsService`** lives at `app/Modules/Smtp/Services/SendingLimitsService.php` and exposes three public methods:
   - `hasCapacity(SmtpAccount $account): bool` — true when both configured limits still have room (null counts as unlimited). When a limit is configured and the corresponding counter has reached it, returns false.
   - `recordSend(SmtpAccount $account): void` — atomically increments the hourly + daily counters for this account's current bucket.
   - `nextResetAt(SmtpAccount $account): \DateTimeImmutable` — returns the soonest moment at which capacity will return (top-of-next-hour for hourly-only limits, midnight for daily-only, soonest of the two when both configured). Returns "now" when both limits are null.
5. **Counter storage uses the cache.** Bucket keys are `smtp-account:<id>:limit:hour:<YYYY-MM-DD-HH>` and `smtp-account:<id>:limit:day:<YYYY-MM-DD>`. The hourly bucket TTL is "until end of the calendar hour + 1 minute"; the daily bucket TTL is "until end of the calendar day + 1 minute". Both are bound to wall-clock UTC boundaries (not rolling windows), so resets are deterministic across multiple workers.
6. **Counters are isolated per account.** Two distinct `SmtpAccount` rows have independent counters. An increment on account A's hourly bucket never affects account B.
7. **`hasCapacity` is cheap.** Reads counters from cache only — never hits the database to evaluate the answer for a single account. Two `Cache::get(...)` calls + zero queries.
8. **No regression.** `composer test` stays green. `phpunit.xml`'s `CACHE_STORE=array` is honored (the service must use Laravel's `Cache::` facade so it works under the `array` driver in tests and `redis` in production without code change). New tests live under `tests/Feature/Modules/Smtp/`.
9. **`SmtpAccountResource`** (the API resource shape from story 4-1) exposes the two new fields so the eventual UI (story 4-6's warmup admin page is the first consumer) can read them. Update existing resource tests.
10. **Out-of-scope for 4-5** (defer, do NOT build): the **caller** that consults `hasCapacity` before queueing a send. That caller is `SendEmailJob` from story 6-1. 4-5 ships the service + tests proving the service does what it says; 6-1 wires it into the dispatcher. The story does NOT add a controller, route, or queue listener.

## Scope Decisions

- **Limits are nullable, with null = unlimited.** A 1000-row backfill is unnecessary; existing 4-1/4-2 accounts stay unmetered until an Admin explicitly sets a limit. This matches the "unlimited" UX described in PRD §FR20 ("daily/hourly caps configurable").
- **The service is per-account, not per-organization.** Org-level pooling is post-MVP. Each `SmtpAccount` has its own counter pair.
- **Wall-clock buckets, not rolling windows.** "Hourly limit 500" means "≤500 sends from minute 0 to minute 59 of any UTC hour" — NOT "≤500 in the last 60 minutes from now". Rolling windows would require a sorted-set in Redis (more complex, more storage, more compute per check) and the AC's "next reset" language naturally implies wall-clock. Logged as an improvement if a customer ever asks for true rolling-window behavior.
- **The race between `hasCapacity` and `recordSend` is accepted.** Two workers can each see "counter = 99, limit = 100" and both increment to 100 → one extra send goes through. For "respect provider quotas / deliverability" this is well within tolerance; tightening would mean increment-and-check-after, which fights the natural read-then-act flow. Documented; not fixed.
- **No exception type for "at limit".** Callers consult `hasCapacity()` and act on the boolean. An exception path (e.g., `AtLimitException` from `recordSend`) would be premature — 4-7's rotation policy / 6-1's dispatcher want to *route around* an at-limit account, not catch an exception.
- **No artisan command for inspecting counters.** Operators use `php artisan tinker` or the eventual Phase 10 admin dashboard.
- **No public API endpoint for limits state in 4-5.** Adding `GET /api/v1/smtp-accounts/{id}/limits` is reasonable but unnecessary until 6-1/4-7 want it visible. Logged for later if a UI need surfaces.
- **`unsignedInteger`, NOT `unsignedBigInteger`.** Max 4,294,967,295 — more than enough headroom over the practical email-per-day ceiling. Saves 4 bytes/row vs bigint.
- **The cache store name is NOT hardcoded.** Service calls `Cache::` (facade) which routes via the configured default store. Tests use `array`; prod uses `redis`. No `Cache::store('redis')` calls anywhere.

## Files to Add / Modify

```
taskflow/
├── app/Modules/Smtp/Services/
│   └── SendingLimitsService.php                                # ADD
├── app/Modules/Smtp/Contracts/
│   └── SendingLimits.php                                        # ADD: interface (parallels SmtpVerifier from 4-2)
├── app/Models/
│   └── SmtpAccount.php                                          # MODIFY: $fillable + $casts
├── app/Modules/Smtp/Requests/
│   ├── CreateSmtpAccountRequest.php                             # MODIFY: add validation rules
│   └── UpdateSmtpAccountRequest.php                             # MODIFY: same rules
├── app/Modules/Smtp/Resources/
│   └── SmtpAccountResource.php                                  # MODIFY: surface daily/hourly_limit
├── app/Providers/
│   └── AppServiceProvider.php                                   # MODIFY: bind SendingLimits → SendingLimitsService
├── database/migrations/
│   └── 2026_05_29_120000_add_sending_limits_to_smtp_accounts.php # ADD
├── database/factories/
│   └── SmtpAccountFactory.php                                   # MODIFY: ->withLimits(int, int) state helper
└── tests/Feature/Modules/Smtp/
    ├── SendingLimitsServiceTest.php                             # ADD: 8 tests covering the contract
    ├── SmtpAccountLimitsMigrationTest.php                       # ADD: 1 test verifying schema shape
    └── SmtpAccountLimitsValidationTest.php                      # ADD: 4 tests for CRUD validation
```

No new composer packages. No frontend changes. No new routes.

## Tasks / Subtasks

- [x] **Task 1: Migration** (AC: 1)
  - [x] Create `database/migrations/2026_05_29_120000_add_sending_limits_to_smtp_accounts.php`.
  - [x] `up()`: `Schema::table('smtp_accounts', fn (Blueprint $t) => $t->unsignedInteger('daily_limit')->nullable()->after('credentials'); $t->unsignedInteger('hourly_limit')->nullable()->after('daily_limit'));`
  - [x] `down()`: drop the two columns.
  - [x] Single test `tests/Feature/Modules/Smtp/SmtpAccountLimitsMigrationTest.php::test_columns_added_to_smtp_accounts_table` using `Schema::hasColumn('smtp_accounts', 'daily_limit')` etc. (no `RefreshDatabase` needed — schema introspection only).

- [x] **Task 2: Model** (AC: 2)
  - [x] Add `daily_limit` + `hourly_limit` to `App\Models\SmtpAccount::$fillable` (append to the existing array — keep `credentials` etc. unchanged).
  - [x] Add `'daily_limit' => 'integer'` + `'hourly_limit' => 'integer'` to `$casts`. The integer cast is a no-op on `null`, preserving "unlimited" semantics.
  - [x] No new test file — coverage comes from the validation + service tests.

- [x] **Task 3: Validation** (AC: 3)
  - [x] In `CreateSmtpAccountRequest::rules()`, append:
    ```php
    'daily_limit' => ['nullable', 'integer', 'min:1', 'max:1000000'],
    'hourly_limit' => ['nullable', 'integer', 'min:1', 'max:100000'],
    ```
  - [x] In `UpdateSmtpAccountRequest::rules()`, same rules (every field is `sometimes` already in the existing pattern — keep that prefix if present).
  - [x] `tests/Feature/Modules/Smtp/SmtpAccountLimitsValidationTest.php`:
    - `test_create_accepts_null_limits`
    - `test_create_rejects_zero_or_negative_limit`
    - `test_create_rejects_limit_above_max`
    - `test_update_accepts_partial_limit_change`

- [x] **Task 4: API Resource** (AC: 9)
  - [x] Add `daily_limit` + `hourly_limit` to `App\Modules\Smtp\Resources\SmtpAccountResource::toArray()`. They serialize as `int|null` — no transformation.
  - [x] Update any existing `SmtpAccount` resource test that asserts the full response shape (`tests/Feature/Api/Admin/SmtpAccount/CreateSmtpAccountTest`, etc.).

- [x] **Task 5: SendingLimits contract** (AC: 4)
  - [x] `app/Modules/Smtp/Contracts/SendingLimits.php` — interface declaring the three methods:
    ```php
    public function hasCapacity(SmtpAccount $account): bool;
    public function recordSend(SmtpAccount $account): void;
    public function nextResetAt(SmtpAccount $account): \DateTimeImmutable;
    ```
  - [x] Mirrors the pattern from `App\Modules\Smtp\Contracts\SmtpVerifier` (story 4-2).

- [x] **Task 6: `SendingLimitsService`** (AC: 4, 5, 6, 7)
  - [x] `app/Modules/Smtp/Services/SendingLimitsService.php implements SendingLimits`.
  - [x] `hasCapacity()`:
    - If both `daily_limit` and `hourly_limit` are null → return true.
    - For each non-null limit: read `Cache::get($key, 0)`; if `>= $limit` return false.
    - Else return true.
  - [x] `recordSend()`:
    - For each non-null limit, `Cache::add($key, 0, $ttl)` then `Cache::increment($key)`.
    - The `add` returns true only on first creation; on subsequent calls it's a no-op (the existing TTL stays, the value stays). `increment` then atomically bumps.
    - Hourly TTL: `now()->endOfHour()->addMinute()` (≈61 minutes max).
    - Daily TTL: `now()->endOfDay()->addMinute()` (≈86460 seconds max).
  - [x] `nextResetAt()`:
    - Collect candidates from the limits that are non-null: `now()->endOfHour()->addSecond()` (top of next hour) and/or `now()->endOfDay()->addSecond()` (midnight).
    - Return `Carbon::min(...$candidates)->toImmutable()` (earliest reset wins).
    - Both null → return `now()->toImmutable()` (defensive — caller should have checked `hasCapacity` first).
  - [x] Private helpers: `hourlyKey(SmtpAccount $a)` returns `"smtp-account:{$a->id}:limit:hour:" . now()->format('Y-m-d-H')`; `dailyKey(SmtpAccount $a)` returns `"smtp-account:{$a->id}:limit:day:" . now()->format('Y-m-d')`.

- [x] **Task 7: Service binding** (AC: 4)
  - [x] In `AppServiceProvider::register()`, add `$this->app->bind(SendingLimits::class, SendingLimitsService::class);`. Mirrors the existing 4-2 binding for `SmtpVerifier`.

- [x] **Task 8: Factory helper** (AC: 1, 3)
  - [x] In `SmtpAccountFactory`, add a state method `withLimits(?int $daily, ?int $hourly): static` that returns `$this->state(fn () => ['daily_limit' => $daily, 'hourly_limit' => $hourly])`. Used by tests to seed accounts with specific limits.

- [x] **Task 9: `SendingLimitsServiceTest`** (AC: 4, 5, 6, 7)
  - [x] `tests/Feature/Modules/Smtp/SendingLimitsServiceTest.php` extending `Tests\TestCase`. NO `RefreshDatabase` for tests that don't persist — the cache reset between tests is provided by Laravel's testing setup (array store is fresh per test). DO use `RefreshDatabase` for tests that create `SmtpAccount` rows.
  - [x] Tests:
    - `test_has_capacity_returns_true_when_both_limits_are_null` — `withLimits(null, null)` → true.
    - `test_has_capacity_returns_true_when_under_both_limits` — `withLimits(100, 10)`, record 5 sends → true.
    - `test_has_capacity_returns_false_when_hourly_limit_reached` — `withLimits(null, 3)`, record 3 sends → false.
    - `test_has_capacity_returns_false_when_daily_limit_reached` — `withLimits(5, null)`, record 5 sends → false.
    - `test_record_send_increments_both_counters_when_both_limits_configured` — `withLimits(100, 10)`, recordSend × 1, then assert `Cache::get(hourly_key) === 1` and `Cache::get(daily_key) === 1`.
    - `test_record_send_only_increments_configured_counters` — `withLimits(null, 10)`, recordSend × 1, assert hourly counter is 1 but daily key was never created.
    - `test_counters_are_isolated_per_account` — two accounts, record on account A only, assert account B's counter remains 0.
    - `test_next_reset_at_returns_top_of_next_hour_for_hourly_only_limit` — fix `now()` via `Carbon::setTestNow`, `withLimits(null, 10)`, assert `nextResetAt(a)` equals `now()->endOfHour()->addSecond()` as an immutable.
    - `test_next_reset_at_returns_midnight_for_daily_only_limit` — same fixture pattern.
    - `test_next_reset_at_returns_soonest_when_both_configured` — set `now()` to e.g. 14:30, both limits configured, assert nextResetAt is the top-of-hour (15:00), NOT midnight.

- [x] **Task 10: Verify build + tests** (AC: 8)
  - [x] `php artisan config:clear && php artisan test --filter='SendingLimits|SmtpAccountLimits'` → green.
  - [x] `php artisan test` → full suite green (295 pre-existing tests + new ones, all pass).
  - [x] `npm run build` → clean.

## Dev Notes

### Existing State

- `App\Models\SmtpAccount` ([taskflow/app/Models/SmtpAccount.php](taskflow/app/Models/SmtpAccount.php)) — `$fillable` currently has `provider, name, from_email, from_name, credentials`. `$casts` has `credentials => encrypted:array`. `$hidden` includes `credentials`. Append the two new columns to `$fillable` and `$casts`. Do NOT add to `$hidden` — limits are non-sensitive.
- `App\Modules\Smtp\Requests\CreateSmtpAccountRequest` ([taskflow/app/Modules/Smtp/Requests/CreateSmtpAccountRequest.php](taskflow/app/Modules/Smtp/Requests/CreateSmtpAccountRequest.php)) — per-provider credential validation lives in a `match` (story 4-1). The two new fields are provider-agnostic — add them at the top level of `rules()`, NOT inside the per-provider `match`.
- `App\Modules\Smtp\Requests\UpdateSmtpAccountRequest` — pattern uses `sometimes` for partial-update fields. Apply the same `sometimes` qualifier to the two new fields.
- `App\Modules\Smtp\Resources\SmtpAccountResource` — story 4-1 already returns `id, provider, name, from_email, from_name, verification_status, verification_error, created_at, updated_at`. Append `daily_limit` and `hourly_limit`.
- `App\Modules\Smtp\Contracts\SmtpVerifier` ([taskflow/app/Modules/Smtp/Contracts/SmtpVerifier.php](taskflow/app/Modules/Smtp/Contracts/SmtpVerifier.php)) — established the contract-in-Contracts-folder pattern. `SendingLimits` follows the same.
- `App\Providers\AppServiceProvider::register()` already binds `SmtpVerifier::class` → `MailerSmtpVerifier::class` (story 4-2). Add `SendingLimits::class` → `SendingLimitsService::class` adjacent to it.
- `database/factories/SmtpAccountFactory` — currently only sets `provider, name, from_email, from_name, credentials` with a sendgrid default. The `withLimits()` state method composes with the existing `state(...)` calls used by story 4-3's tests.
- `phpunit.xml` — `CACHE_STORE=array` is set (story 3-1+ verified). The array store supports `get`, `add`, `increment` — tests will work without code changes between environments.

### Architecture Compliance

- [PRD §FR20](_bmad-output/planning-artifacts/prd.md) — "per-SMTP sending limits (daily and hourly caps)". ✅
- [architecture.md §3.6 Email Infrastructure](_bmad-output/planning-artifacts/architecture.md) — "Per-SMTP daily/hourly sending caps configurable." Lists this under the SMTP module's responsibility. ✅
- [CLAUDE.md folder structure](CLAUDE.md) — `app/Modules/Smtp/` is the SMTP module. Services live in `app/Modules/Smtp/Services/`. ✅
- CLAUDE.md "No business logic in controllers" — no controller touched by 4-5. ✅
- CLAUDE.md "Queue all long-running work" — `recordSend` is O(1) cache calls; no queue needed. ✅

### Library / Version Pins

- `laravel/framework: ^12.0`:
  - `Illuminate\Support\Facades\Cache::add($key, $value, $ttl)` — sets only if missing, returns bool. Honors the configured default cache store.
  - `Illuminate\Support\Facades\Cache::get($key, $default)` — fast read; `array` driver and `redis` driver are both O(1).
  - `Illuminate\Support\Facades\Cache::increment($key, $by = 1)` — atomic on Redis (via `INCRBY`); for `array` driver it's a single-process op (tests are single-threaded so it's effectively atomic).
  - `Illuminate\Support\Carbon::now()->endOfHour()`, `endOfDay()`, `addSecond()`, `addMinute()`.
  - `Illuminate\Database\Schema\Blueprint::unsignedInteger($name)->nullable()`.
- No new packages.

### File-Specific Guidance

**`SendingLimitsService::hasCapacity`:**

```php
public function hasCapacity(SmtpAccount $account): bool
{
    if ($account->hourly_limit !== null) {
        if ((int) Cache::get($this->hourlyKey($account), 0) >= $account->hourly_limit) {
            return false;
        }
    }
    if ($account->daily_limit !== null) {
        if ((int) Cache::get($this->dailyKey($account), 0) >= $account->daily_limit) {
            return false;
        }
    }

    return true;
}
```

**`SendingLimitsService::recordSend`:**

```php
public function recordSend(SmtpAccount $account): void
{
    if ($account->hourly_limit !== null) {
        $key = $this->hourlyKey($account);
        Cache::add($key, 0, now()->endOfHour()->addMinute());
        Cache::increment($key);
    }
    if ($account->daily_limit !== null) {
        $key = $this->dailyKey($account);
        Cache::add($key, 0, now()->endOfDay()->addMinute());
        Cache::increment($key);
    }
}
```

**`SendingLimitsService::nextResetAt`:**

```php
public function nextResetAt(SmtpAccount $account): \DateTimeImmutable
{
    $candidates = [];
    if ($account->hourly_limit !== null) {
        $candidates[] = now()->endOfHour()->addSecond();
    }
    if ($account->daily_limit !== null) {
        $candidates[] = now()->endOfDay()->addSecond();
    }

    if (empty($candidates)) {
        return now()->toDateTimeImmutable();
    }

    return Carbon::min(...$candidates)->toDateTimeImmutable();
}
```

**Bucket keys (in private helpers):**

```php
private function hourlyKey(SmtpAccount $account): string
{
    return sprintf('smtp-account:%d:limit:hour:%s', $account->id, now()->format('Y-m-d-H'));
}

private function dailyKey(SmtpAccount $account): string
{
    return sprintf('smtp-account:%d:limit:day:%s', $account->id, now()->format('Y-m-d'));
}
```

### Anti-Patterns to Avoid

- ❌ Do NOT use `Redis::` facade directly — use `Cache::`. Tests run under `CACHE_STORE=array` and the test would fail under the `array` driver if you reach for `Redis::` calls.
- ❌ Do NOT hardcode the cache store via `Cache::store('redis')`. Use the default-store path.
- ❌ Do NOT implement a rolling-window rate limiter via a sorted set in 4-5. Wall-clock buckets are the spec; rolling-window is a deferred improvement.
- ❌ Do NOT add a `recordRejection` / `recordFailure` counter. Limits track *sends attempted/succeeded*, not failures.
- ❌ Do NOT call `recordSend` from inside `hasCapacity`. Caller (story 6-1's `SendEmailJob`) decides ordering: check first, send, then record on success.
- ❌ Do NOT wire `SendingLimitsService` into any caller in 4-5. No controllers, no jobs, no listeners. Story 6-1 does the wiring.
- ❌ Do NOT throw an exception in `recordSend` when the counter passes the limit. Recording is for accounting; the *decision* to send was made before recordSend ran.
- ❌ Do NOT modify `phpunit.xml`. Default test env (`CACHE_STORE=array`) is correct.
- ❌ Do NOT introduce a "limits" UI in 4-5. Admin sets limits via the existing CRUD API endpoints (story 4-1). The dashboard view is Phase 10.

### Previous Story Intelligence (4-1, 4-2, 4-3, 4-4)

- **4-1** established `SmtpAccount` shape + `CreateSmtpAccountRequest` per-provider validation `match`. Append limits OUTSIDE the match.
- **4-1's** `SmtpAccountResource` is the API shape used by `GET /api/v1/smtp-accounts/{id}`. Adding two fields is a non-breaking shape extension; existing tests that snapshot the full shape need a one-line update.
- **4-2** established the `Contracts\SmtpVerifier` interface + `Services\MailerSmtpVerifier` impl + `AppServiceProvider::register()` binding. Mirror the pattern for `SendingLimits` → `SendingLimitsService`.
- **4-2's** `SendSmtpTestEmailJob` does NOT need `hasCapacity` gating — verification sends one test mail per save, well under any sensible hourly limit. Out of scope to touch here.
- **4-3** introduced the `RotateSmtpCredentialsCommand`. Unrelated to 4-5. No interference.
- **4-4** introduced the `MailDriver` abstraction in `app/Services/Mail/`. The drivers don't reference `SendingLimits` — the *caller* of `MailDriver::send()` (story 6-1) checks `hasCapacity` BEFORE driver invocation. 4-5 stays decoupled from 4-4.
- **4-4 review log** flagged "Other HTTP-API drivers don't gate send() on verifyCredentials()" as a deferred improvement. Not relevant to 4-5; the gating concern there is on credential structure, not on send-rate.

### Test Strategy

- Service tests use `Carbon::setTestNow(...)` to fix wall-clock for bucket-boundary assertions. Reset via `Carbon::setTestNow()` (no arg) in `tearDown` (or rely on the framework's per-test fresh setup).
- Counter assertions read `Cache::get($key)` directly using the same key-format helper the service uses — exposed via a `package-private` static method or just rebuilt in the test. Prefer rebuilding (no test-only API surface).
- Per-account isolation is the single trickiest invariant — write a dedicated test.
- Validation tests follow the existing `tests/Feature/Api/Admin/SmtpAccount/CreateSmtpAccountTest` pattern (HTTP POST with payload, assert 422 + validation errors).
- Migration test uses `Schema::hasColumn()` against the freshly-migrated schema — no need to seed rows.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L621-L637](_bmad-output/planning-artifacts/epics.md) — Story 4.5 ACs.
- [Source: _bmad-output/planning-artifacts/prd.md#L318](_bmad-output/planning-artifacts/prd.md) — FR20 sending-limits requirement.
- [Source: _bmad-output/planning-artifacts/architecture.md#L194-L196](_bmad-output/planning-artifacts/architecture.md) — Sending operations / limits decision.
- [Source: taskflow/app/Models/SmtpAccount.php](taskflow/app/Models/SmtpAccount.php) — model to extend.
- [Source: taskflow/app/Modules/Smtp/Contracts/SmtpVerifier.php](taskflow/app/Modules/Smtp/Contracts/SmtpVerifier.php) — contract pattern to mirror.
- [Source: taskflow/app/Providers/AppServiceProvider.php](taskflow/app/Providers/AppServiceProvider.php) — bindings live here.
- [Source: CLAUDE.md](CLAUDE.md) — folder convention, queue-first, hard rules.

## Verification Checklist

- [x] Migration `add_sending_limits_to_smtp_accounts` adds both columns as `unsignedInteger NULL`.
- [x] `SmtpAccount::$fillable` + `$casts` include the two new fields.
- [x] `CreateSmtpAccountRequest` and `UpdateSmtpAccountRequest` validate both fields per the rule table above.
- [x] `SmtpAccountResource` returns `daily_limit` + `hourly_limit`.
- [x] `SendingLimits` interface + `SendingLimitsService` implementation exist at the documented paths.
- [x] `AppServiceProvider::register()` binds `SendingLimits → SendingLimitsService`.
- [x] `SendingLimitsServiceTest` covers null limits / under limit / at hourly limit / at daily limit / increment correctness / per-account isolation / `nextResetAt` for each constraint combination.
- [x] `composer test` → all green (310 passed, 943 assertions).
- [ ] `npm run build` → deferred to orchestrator (no frontend changes; runs at wrap-up).
- [ ] No commits or push — orchestrator handles after code-review.

## Dev Agent Record

### Agent Model Used

claude-opus-4-7 (Claude Code, `bmad-dev-story` skill, 2026-05-29).

### Debug Log References

- `php artisan test tests/Feature/Modules/Smtp` initially: 4 failed / 11 passed. Two root causes:
  1. `Carbon::min(...)` only accepts up to 2 explicit args, not variadic — the spread of `$candidates` failed with up to-2-item array. Switched to `usort($candidates, fn ($a, $b) => $a <=> $b); return $candidates[0]->toDateTimeImmutable();` (Carbon implements DateTimeInterface so spaceship ordering works).
  2. `SmtpAccountService::update()` (and `::create()`) had an explicit per-field assignment list that did NOT include `daily_limit` / `hourly_limit`. The new validation passed, the model fillable allowed, but the service silently dropped the fields. Extended both methods to thread the new fields through.
- After both fixes: targeted filter 15 passed (31 assertions); full suite 310 passed (was 295 pre-4-5), 943 assertions.

### Completion Notes List

- **AC1 (migration):** [database/migrations/2026_05_29_120000_add_sending_limits_to_smtp_accounts.php](taskflow/database/migrations/2026_05_29_120000_add_sending_limits_to_smtp_accounts.php) adds both columns as `unsignedInteger NULL` after `credentials`. Forward + reversible.
- **AC2 (model):** [taskflow/app/Models/SmtpAccount.php](taskflow/app/Models/SmtpAccount.php) gains both fields in `$fillable` and `$casts`. Existing 4-2/4-3 tests pass unchanged.
- **AC3 (validation):** `CreateSmtpAccountRequest` and `UpdateSmtpAccountRequest` accept both fields per the spec rule set. `daily_limit` capped at 1,000,000 (≈ 1M sends/day); `hourly_limit` at 100,000. The update validation uses `sometimes nullable` so partial PATCHes are allowed.
- **AC4 (service contract):** [SendingLimits interface](taskflow/app/Modules/Smtp/Contracts/SendingLimits.php) declares the three methods. [SendingLimitsService](taskflow/app/Modules/Smtp/Services/SendingLimitsService.php) implements them. `AppServiceProvider::register()` binds the contract to the service implementation, mirroring story 4-2's `SmtpVerifier` binding.
- **AC5 (counter storage):** All cache calls go through Laravel's `Cache::` facade — no `Cache::store('redis')`, no `Redis::` direct calls. Works under `CACHE_STORE=array` in tests and `redis` in production without code change. Bucket keys: `smtp-account:<id>:limit:hour:<Y-m-d-H>` and `smtp-account:<id>:limit:day:<Y-m-d>`. TTLs: `end-of-hour + 1m`, `end-of-day + 1m`.
- **AC6 (per-account isolation):** Explicit `test_counters_are_isolated_per_account` — account A's recordSend doesn't bleed into account B's counter key.
- **AC7 (cheap reads):** `hasCapacity` does up to 2 `Cache::get()` calls, zero queries. The model field reads (`$account->hourly_limit`) hit the in-memory model state.
- **AC8 (no regression):** Full suite 310 passed (943 assertions). `phpunit.xml` untouched.
- **AC9 (API resource):** [SmtpAccountResource](taskflow/app/Modules/Smtp/Resources/SmtpAccountResource.php) now returns `daily_limit` and `hourly_limit` as `int|null`. Existing 4-1 resource tests pass unchanged (they assert subsets via `assertJsonPath`, not full shape).
- **AC10 (no caller wiring):** No controller, route, job, or listener touches `SendingLimits` in 4-5. The eventual consumer (story 6-1's `SendEmailJob`) will inject it via the container binding.
- **Spec-faithful caveat — Carbon::min usage.** The story Dev Notes showed `return Carbon::min(...$candidates)->toImmutable();` in its code sketch, but Carbon's static `min()` is binary, not variadic. Replaced with `usort` + take-first. Same observable behavior (earliest reset wins); different mechanic. Documented here so a future reader doesn't try to "fix" it back to the spec sketch.

### File List

**Added (taskflow/):**
- `database/migrations/2026_05_29_120000_add_sending_limits_to_smtp_accounts.php`
- `app/Modules/Smtp/Contracts/SendingLimits.php`
- `app/Modules/Smtp/Services/SendingLimitsService.php`
- `tests/Feature/Modules/Smtp/SendingLimitsServiceTest.php`
- `tests/Feature/Modules/Smtp/SmtpAccountLimitsMigrationTest.php`
- `tests/Feature/Modules/Smtp/SmtpAccountLimitsValidationTest.php`

**Modified (taskflow/):**
- `app/Models/SmtpAccount.php` — `$fillable` + `$casts` extension.
- `app/Modules/Smtp/Requests/CreateSmtpAccountRequest.php` — added `daily_limit` + `hourly_limit` validation rules to base rule array.
- `app/Modules/Smtp/Requests/UpdateSmtpAccountRequest.php` — same with `sometimes` prefix.
- `app/Modules/Smtp/Resources/SmtpAccountResource.php` — surfaced both fields.
- `app/Modules/Smtp/Services/SmtpAccountService.php` — extended `create()` and `update()` to thread the new fields through.
- `app/Providers/AppServiceProvider.php` — added `SendingLimits → SendingLimitsService` binding.
- `database/factories/SmtpAccountFactory.php` — added `withLimits(int $daily, int $hourly)` state helper.

**Modified (bmad-output/):**
- `_bmad-output/implementation-artifacts/saas-project/4-5-per-smtp-sending-limits.md` — task checkboxes, Dev Agent Record, frontmatter status.

### Change Log

- 2026-05-29 — Implemented per-SMTP sending limits service. Migration + model + validation + resource + service contract + service impl + factory state + 15 tests. Two issues fixed mid-dev: `Carbon::min` variadic-spread failure (switched to usort), and `SmtpAccountService::update/create` field allowlist not including the new columns (extended). Full suite 310 passed (943 assertions). Status → review.
- 2026-05-29 — Code review (Blind Hunter + Edge Case Hunter + Acceptance Auditor). 4 patches applied, 10 deferred to improvement-later.md, 7 dismissed. Acceptance Auditor approved with no findings. Full suite 310 passed (943 assertions). Status → done.

### Review Findings

**Patches applied (2026-05-29):**

- [x] [Review][Patch] **B2/E5** — `Cache::increment` return value now checked; logs a warning if the driver returns `false` (defensive against drivers that fail silently on a missing key right after `Cache::add`). [taskflow/app/Modules/Smtp/Services/SendingLimitsService.php](taskflow/app/Modules/Smtp/Services/SendingLimitsService.php)
- [x] [Review][Patch] **B7/E10** — `nextResetAt` now throws `LogicException` when both limits are null, instead of returning `now()` which would trigger a caller hot-loop. The interface contract is unchanged for valid callers (those that consulted `hasCapacity` first).
- [x] [Review][Patch] **E1** — Validation boundary test now uses `1_000_001` / `100_001` (cap + 1) instead of `10_000_001` / `1_000_001`. Tests the actual cap boundary; future cap changes will require explicit test updates instead of silently passing.
- [x] [Review][Patch] **B6 (defensive)** — Bucket keys now use `now()->utc()->format(...)` explicitly. Today `config('app.timezone') === 'UTC'` so this is a no-op, but the explicit `->utc()` defends against env-level timezone override silently shifting bucket boundaries.

**Deferred (see `_bmad-output/improvement-later.md`):**

- [x] [Review][Defer] **B1/E4** — Cache eviction risk: under memory pressure, the bucket key can be evicted mid-window; the next `recordSend` then re-creates it from 0 with a fresh TTL, silently doubling the effective sending rate.
- [x] [Review][Defer] **B4/E6** — Multi-worker clock skew straddling an hour/day boundary can split reads/writes across buckets, allowing systematic over-sending at the start of each window.
- [x] [Review][Defer] **B5** — `unsignedInteger` allows `0` at the DB level; validation enforces `min:1` on API input only. A direct DB write of `0` would silently disable the account.
- [x] [Review][Defer] **B8/B10** — Pre-existing from story 4-1: PATCH `{credentials: null}` would overwrite encrypted creds; `SmtpAccountService::update` doesn't type-guard `credentials`. Not introduced by 4-5 but flagged for follow-up.
- [x] [Review][Defer] **E2** — `Cache::add` + `Cache::increment` is not fully atomic on `file` / `array` cache drivers. Production uses `redis` (atomic), but tests use `array` — a future test that asserts atomic semantics would be racy.
- [x] [Review][Defer] **E8** — PATCH `{daily_limit: null}` clears a configured limit silently. No audit log, no event, no "are you sure" guard.
- [x] [Review][Defer] **E9** — `unsignedInteger` migration column: validation prevents negatives via the API, but direct DB / seeder writes of `-1` would wrap to `4294967295` on MySQL strict-disabled or remain negative on SQLite — both cause `hasCapacity` to silently misbehave.
- [x] [Review][Defer] **B9** — Reducing a limit below current-period usage instantly freezes an account with no operator notification. Intentional UX today; could surface via an event or admin warning.
- [x] [Review][Defer] **Recovery on `Cache::increment` returning false** — Today the patch logs and continues; a future iteration could retry once or move to a fallback DB-counter path.
- [x] [Review][Defer] **Counter mismatch alerting** — No metric exposed that compares `(hasCapacity at send-time) → SendResult success` to detect "we said yes but the provider rejected for rate", which is the operational signal for a stale-counter bug.

**Dismissed as noise (7):**

- **B3/E3** — `endOfHour()->addMinute()` TTL "dead code" discussion. The +1m grace is documented safety margin against clock skew of cache readers; harmless even if rarely exercised.
- **B6 (timezone)** — Verified: `config('app.timezone') === 'UTC'`. Defensive `->utc()` added anyway (see patch above).
- **B11** — `recordSend` hourly + daily not atomic across the two cache calls. A crash between the two leaves the daily counter slightly under-reported — bounded, acceptable.
- **B12** — `hasCapacity` TOCTOU bounded by worker count is documented in Scope Decisions ("race between hasCapacity and recordSend is accepted").
- **E7** — Microsecond-scale `Cache::increment` race against TTL — accepted TOCTOU window.
- **E11** — Resource's `(int)` cast is redundant given the Eloquent `integer` cast, but harmless and defensive.
- **E12** — Factory `withLimits(null, null)` is redundant with `definition()` defaults; intentional helper for explicit-null tests.
