---
story_id: 4-6
epic_id: 4
title: SMTP Warmup Schedule
status: done
created: 2026-05-29
implementation_target: taskflow/
fr_refs: [FR21]
---

# Story 4.6: SMTP Warmup Schedule

**Epic:** 4 — SMTP Management
**Phase:** 4 (MVP)

## User Story

As an **Admin**,
I want **a per-SMTP warmup schedule that linearly ramps the effective daily sending limit over N days from first activation**,
so that **a new SMTP/IP builds reputation gradually, deliverability is protected, and the eventual sending engine (6-1) and rotation policy (4-7) automatically respect the ramp without any caller-side date math**. _(FR21)_

## Acceptance Criteria

1. **`smtp_accounts` gains three warmup columns** — `warmup_enabled` (`boolean` NOT NULL, default `false`), `warmup_days` (`unsignedSmallInteger` NULL), `warmup_started_at` (`timestamp` NULL). Migration is forward-only; existing rows default to `warmup_enabled=false`, `warmup_days=null`, `warmup_started_at=null` (preserving 4-1/4-2/4-3/4-4/4-5 behavior — no warmup applied unless an Admin opts in).
2. **`App\Models\SmtpAccount`** exposes `warmup_enabled` and `warmup_days` via `$fillable` and casts them as `boolean` and `integer` respectively. **`warmup_started_at` is NOT in `$fillable`** (set internally by `SmtpAccountService` only — same pattern as `verification_status`); it casts as `datetime`.
3. **Validation rules** accepted by `CreateSmtpAccountRequest` and `UpdateSmtpAccountRequest`:
   - `warmup_enabled` → `['sometimes', 'boolean']` (create defaults to false when absent).
   - `warmup_days` → `['nullable', 'integer', 'min:1', 'max:90']`. On both create and update, when `warmup_enabled` resolves to `true`, `warmup_days` is `required` and must NOT be null. (Use a conditional `required_if` rule + an explicit "not null" check via `Rule::requiredIf` evaluating `($this->input('warmup_enabled') === true) || ($this->input('warmup_enabled') === '1') || ($this->input('warmup_enabled') === 1)` — Laravel's standard boolean-coercing behavior.)
   - **Cross-field rule:** When `warmup_enabled` is `true`, the request payload (or, on update, the resolved combined state of payload + existing row) must have a non-null `daily_limit`. Without a daily cap there is nothing to ramp toward — the warmup math is meaningless and the request must 422 with a clear "warmup_enabled requires daily_limit to be configured" error on the `warmup_enabled` field.
   - Negative / non-integer / zero / `> 90` values for `warmup_days` are rejected 422.
4. **`SmtpAccountService::create()` and `SmtpAccountService::update()`** thread the new fields through, with one critical internal-state rule: **when `warmup_enabled` transitions to `true`** (either on create with `warmup_enabled=true`, or on update from `false` → `true`), the service **stamps `warmup_started_at = now()`** automatically. When `warmup_enabled` stays `true` across an update (e.g. operator changes `warmup_days` from 14 → 21 mid-warmup), `warmup_started_at` is **NOT** reset — the operator is adjusting the ramp shape, not restarting reputation-building. When `warmup_enabled` transitions from `true` → `false`, `warmup_started_at` is **left as a historical record** (NOT nulled) so that re-enabling later can detect "this is a fresh start" via the boolean transition and re-stamp.
5. **`SendingLimits` contract gains one public method:**
   ```php
   public function effectiveDailyLimit(SmtpAccount $account): ?int;
   ```
   Returns:
   - `null` when `$account->daily_limit === null` (still "unlimited daily").
   - `$account->daily_limit` when `warmup_enabled === false` (the disable-mid-schedule AC).
   - `$account->daily_limit` when `warmup_enabled === true` AND `warmup_started_at === null` (defensive — should never happen given AC 4, but the method must not crash).
   - `$account->daily_limit` when `warmup_enabled === true` AND the warmup ramp has completed (current `day_index >= warmup_days`).
   - Otherwise: `(int) ceil(($day_index / $warmup_days) * $account->daily_limit)`, **capped at `$account->daily_limit`** (the cap is a math safety belt — `ceil` of `(N/N)*L` is `L`, but a future tweak to the formula must not silently break this).
   - **`$day_index` definition:** `$day_index = (int) floor(now()->diffInDays($warmup_started_at, false) * -1) + 1`. In plain English: day 1 is the calendar day on which warmup started (or any earlier moment within < 24h), day 2 is the next calendar day, etc. Use `Carbon::diffInDays(absolute: false)` for signed-diff semantics; clamp with `max(1, $day_index)` to defend against clock-skew "warmup started 5 seconds in the future" rows.
6. **`SendingLimitsService::hasCapacity()` now compares against the effective daily limit, not the raw column.** Implementation: in the daily-limit branch, replace `$account->daily_limit` with `$this->effectiveDailyLimit($account)`. Behavior preserved for the no-warmup case (effective == raw). Behavior changed for the warmup-active case (capacity check tightens to the ramp value).
7. **`SmtpAccountResource`** exposes all three new fields: `warmup_enabled` (bool), `warmup_days` (int|null), `warmup_started_at` (ISO8601 string|null). Also exposes a derived **read-only** field `effective_daily_limit` (int|null) computed via the `SendingLimits` service — gives the admin UI a single "what's the current cap right now?" number to display without duplicating the ramp math. The resource resolves the service via `app(SendingLimits::class)` inside `toArray()`.
8. **`SmtpAccountFactory`** gains a state helper `withWarmup(int $days, ?\DateTimeInterface $startedAt = null): static` that sets `warmup_enabled=true`, `warmup_days=$days`, `warmup_started_at=$startedAt ?? now()`. Used by tests to seed mid-warmup accounts deterministically.
9. **No regression.** `composer test` stays green. New tests under `tests/Feature/Modules/Smtp/`. No `phpunit.xml` changes. `CACHE_STORE=array` continues to work (warmup is pure datetime math — no cache).
10. **Out-of-scope for 4-6** (defer, do NOT build): (a) any UI for the warmup schedule (admin sets via existing CRUD + reads `effective_daily_limit` from the resource); (b) the wiring of `effectiveDailyLimit` into the sending engine — that's `SendEmailJob` in 6-1; (c) rotation policy choosing among warmup-throttled SMTPs — that's 4-7; (d) bounce-feedback that pauses warmup if rejection rate spikes (deferred to post-MVP); (e) any artisan command, cron, or event emitter — the schedule is computed on read, not advanced by a background job.

## Scope Decisions

- **Computed-on-read, not stored-state.** No `current_warmup_day` column, no daily cron to "advance" the index, no event when ramp completes. `effectiveDailyLimit` recomputes from `warmup_started_at` + `warmup_days` every call. Trade-off: a tiny bit of CPU per check; in return, zero drift risk, no scheduler dependency, and the system survives `php artisan down` or weekend outages without "losing days" — the calendar moves on, the math reflects it on next read.
- **Linear ramp `ceil((day_index / warmup_days) * daily_limit)`.** AC text says "`(day_index / 14) * configured_daily_limit`". The spec uses normal math; we round UP because rounding down on day 1 of a 14-day ramp with `daily_limit=100` gives 7.14 → 7, which is fine, but on day 1 with `daily_limit=10` it gives 0.71 → 0 (a useless "send nothing" day). `ceil` keeps day 1 at a minimum of 1 send.
- **Day index is calendar-day, not wall-clock-hour.** A 14-day ramp is 14 calendar days of progression, not 336 hours. This matches how reputation building works in practice (DKIM/SPF reputation accrues per-day, not per-hour) and means the limit changes once per day, at midnight UTC (the same boundary as the daily-counter reset in 4-5 — clean alignment).
- **Day 1 is inclusive.** Day index starts at 1, not 0. A 14-day warmup with `daily_limit=14000` sends `ceil(1/14 * 14000) = 1000` on day 1, `2000` on day 2, ..., `14000` on day 14. Day 0 would send 0, which is operator-hostile.
- **Warmup requires a configured `daily_limit`.** Validation rejects `warmup_enabled=true` without `daily_limit` (4-5 made daily_limit nullable = unlimited; ramping toward "unlimited" is undefined). Logged in improvement-later if a customer ever needs "ramp toward provider's quota without a hard cap".
- **`warmup_started_at` is internally managed, never user-settable.** Same security principle as `verification_status` in 4-1: an Admin should not be able to forge "warmup started 30 days ago, so we're at full limit now" by setting a backdated timestamp via the API. This is exactly the kind of vector that defeats reputation-building. Service-managed only.
- **Disabling warmup is instant, NOT graceful.** The AC explicitly says "When I disable warmup mid-schedule, the SMTP uses its configured daily limit immediately." No grace period, no "ramp back up". An Admin who turns warmup off accepts the full configured cap. Consistent with the "Admin's call" framing.
- **Re-enabling after disable resets the ramp.** When a previously-warmed account is paused (disabled) and re-enabled, `warmup_started_at` is re-stamped to now (AC 4, "transitions to true"). Rationale: if you turned warmup off and then back on, you're saying "this account needs ramping again" — most likely a new IP rotation or a reputation issue.
- **No event, no audit log entry for warmup state transitions.** A reasonable add for an audit story; out of scope for 4-6 to keep blast radius small. Logged to improvement-later.
- **`unsignedSmallInteger` for `warmup_days`, NOT `unsignedInteger`.** `max:90` validation already caps the value at 90; smallint (max 65535) is more than enough. 1 byte/row saving over int.
- **Migration adds the boolean column with `->default(false)`** — existing rows get false, not null, preserving the strict-not-null contract that lets the cast + service treat the field as a boolean without null-check noise.
- **`effective_daily_limit` in the resource is computed every serialization.** Two `Cache::get` calls + math = O(1). Acceptable overhead per response. If admin pages ever list 1000 accounts at once (no current UX requires this) we'd revisit.

## Files to Add / Modify

```
taskflow/
├── app/Modules/Smtp/Contracts/
│   └── SendingLimits.php                                           # MODIFY: add effectiveDailyLimit()
├── app/Modules/Smtp/Services/
│   └── SendingLimitsService.php                                    # MODIFY: implement effectiveDailyLimit + use it in hasCapacity
├── app/Modules/Smtp/Services/
│   └── SmtpAccountService.php                                      # MODIFY: thread warmup fields; stamp warmup_started_at on enable transition
├── app/Models/
│   └── SmtpAccount.php                                             # MODIFY: $fillable + $casts for warmup fields
├── app/Modules/Smtp/Requests/
│   ├── CreateSmtpAccountRequest.php                                # MODIFY: warmup validation rules + cross-field check
│   └── UpdateSmtpAccountRequest.php                                # MODIFY: same with sometimes/null-handling
├── app/Modules/Smtp/Resources/
│   └── SmtpAccountResource.php                                     # MODIFY: surface warmup fields + effective_daily_limit
├── database/migrations/
│   └── 2026_05_29_130000_add_warmup_schedule_to_smtp_accounts.php  # ADD
├── database/factories/
│   └── SmtpAccountFactory.php                                      # MODIFY: withWarmup(int, ?DateTimeInterface) state helper
└── tests/Feature/Modules/Smtp/
    ├── SmtpAccountWarmupMigrationTest.php                          # ADD: 1 test
    ├── SmtpAccountWarmupValidationTest.php                         # ADD: 5 tests
    ├── SendingLimitsWarmupTest.php                                 # ADD: 8 tests
    └── SmtpAccountServiceWarmupTest.php                            # ADD: 4 tests for service stamping behavior
```

No new composer packages. No new routes. No new frontend code.

## Tasks / Subtasks

- [x] **Task 1: Migration** (AC: 1)
  - [x] Create `database/migrations/2026_05_29_130000_add_warmup_schedule_to_smtp_accounts.php`.
  - [x] `up()`: `Schema::table('smtp_accounts', function (Blueprint $t) { $t->boolean('warmup_enabled')->default(false)->after('hourly_limit'); $t->unsignedSmallInteger('warmup_days')->nullable()->after('warmup_enabled'); $t->timestamp('warmup_started_at')->nullable()->after('warmup_days'); });`
  - [x] `down()`: drop the three columns in `dropColumn(['warmup_enabled','warmup_days','warmup_started_at'])`.
  - [x] Test `tests/Feature/Modules/Smtp/SmtpAccountWarmupMigrationTest.php::test_warmup_columns_added` using `Schema::hasColumn(...)` for all three. No `RefreshDatabase` of model state needed — schema introspection only.

- [x] **Task 2: Model** (AC: 2)
  - [x] Append `warmup_enabled`, `warmup_days` to `App\Models\SmtpAccount::$fillable`. **Do NOT append `warmup_started_at`** — same pattern as `verification_status` (the comment in the model already documents the rationale; extend it).
  - [x] Append to `$casts`: `'warmup_enabled' => 'boolean'`, `'warmup_days' => 'integer'`, `'warmup_started_at' => 'datetime'`.
  - [x] No new test file — coverage comes from service + validation tests.

- [x] **Task 3: Validation** (AC: 3)
  - [x] In `CreateSmtpAccountRequest::rules()`, append:
    ```php
    'warmup_enabled' => ['sometimes', 'boolean'],
    'warmup_days' => ['nullable', 'integer', 'min:1', 'max:90', 'required_if:warmup_enabled,true,1'],
    ```
  - [x] Add the cross-field "warmup requires daily_limit" rule using `withValidator()`:
    ```php
    public function withValidator(Validator $validator): void
    {
        $validator->after(function ($v) {
            if ($this->boolean('warmup_enabled') && $this->input('daily_limit') === null) {
                $v->errors()->add('warmup_enabled', 'warmup_enabled requires daily_limit to be configured.');
            }
        });
    }
    ```
  - [x] In `UpdateSmtpAccountRequest::rules()`, same rules with `sometimes` prefix on `warmup_enabled` and `warmup_days`. The cross-field check must consider the **resolved combined state**: if the payload sets `warmup_enabled=true`, `daily_limit` resolves to (payload `daily_limit` if present, else existing row's `daily_limit`). Use `$this->route('smtpAccount')->daily_limit` as the fallback inside `withValidator()`.
  - [x] `tests/Feature/Modules/Smtp/SmtpAccountWarmupValidationTest.php`:
    - `test_create_accepts_warmup_enabled_with_warmup_days_and_daily_limit`
    - `test_create_rejects_warmup_enabled_without_daily_limit`
    - `test_create_rejects_warmup_enabled_without_warmup_days`
    - `test_create_rejects_warmup_days_above_max_90`
    - `test_update_accepts_disabling_warmup_without_clearing_warmup_days`

- [x] **Task 4: API Resource** (AC: 7)
  - [x] Append to `SmtpAccountResource::toArray()`:
    ```php
    'warmup_enabled' => (bool) $this->warmup_enabled,
    'warmup_days' => $this->warmup_days !== null ? (int) $this->warmup_days : null,
    'warmup_started_at' => $this->warmup_started_at?->utc()->toIso8601String(),
    'effective_daily_limit' => app(SendingLimits::class)->effectiveDailyLimit($this->resource),
    ```
  - [x] `use App\Modules\Smtp\Contracts\SendingLimits;` at top of resource file.
  - [x] Existing `ShowSmtpAccountTest` / `CreateSmtpAccountTest` keep their `assertJsonPath` shape assertions intact — they assert specific paths, not full shape. No update needed unless a test that asserts an exact shape exists; if so, extend it. (Verify by running the create/show/update tests after the change.)

- [x] **Task 5: `SendingLimits` contract extension** (AC: 5)
  - [x] In `app/Modules/Smtp/Contracts/SendingLimits.php`, add a fourth method to the interface:
    ```php
    /**
     * Current effective daily cap after applying warmup ramp (story 4-6).
     * - null when daily_limit is null (unlimited).
     * - daily_limit when warmup disabled or warmup completed.
     * - ceil((day_index / warmup_days) * daily_limit) capped at daily_limit, otherwise.
     */
    public function effectiveDailyLimit(SmtpAccount $account): ?int;
    ```

- [x] **Task 6: `SendingLimitsService::effectiveDailyLimit`** (AC: 5, 6)
  - [x] Implement the method per the AC 5 spec:
    ```php
    public function effectiveDailyLimit(SmtpAccount $account): ?int
    {
        if ($account->daily_limit === null) {
            return null;
        }

        if (! $account->warmup_enabled || $account->warmup_started_at === null || $account->warmup_days === null) {
            return (int) $account->daily_limit;
        }

        $daysSinceStart = max(0, (int) floor(now()->diffInDays($account->warmup_started_at, false) * -1));
        $dayIndex = max(1, $daysSinceStart + 1);

        if ($dayIndex >= $account->warmup_days) {
            return (int) $account->daily_limit;
        }

        $effective = (int) ceil(($dayIndex / $account->warmup_days) * $account->daily_limit);

        return min($effective, (int) $account->daily_limit);
    }
    ```
  - [x] In `hasCapacity()`, change the daily-limit branch to use `$this->effectiveDailyLimit($account)` (it returns the same value as `daily_limit` when warmup is disabled, so the no-warmup tests stay green).

- [x] **Task 7: `SmtpAccountService` warmup state machine** (AC: 4)
  - [x] In `create()`:
    - Set `$account->warmup_enabled = $data['warmup_enabled'] ?? false;`.
    - Set `$account->warmup_days = $data['warmup_days'] ?? null;`.
    - If `$account->warmup_enabled === true`, set `$account->warmup_started_at = now();` (a fresh create with warmup-on starts the clock immediately).
  - [x] In `update()`:
    - Detect the transition: `$wasEnabled = (bool) $account->warmup_enabled;` BEFORE applying changes.
    - Apply `warmup_enabled` and `warmup_days` from `$data` (only if `array_key_exists`).
    - After applying: if `! $wasEnabled && $account->warmup_enabled === true` → `$account->warmup_started_at = now();`.
    - If `$wasEnabled && $account->warmup_enabled === false` → leave `warmup_started_at` untouched (historical record; AC 4).
    - If both stay true with only `warmup_days` changing → leave `warmup_started_at` untouched (AC 4 — ramp-shape adjustment, not restart).

- [x] **Task 8: Factory helper** (AC: 8)
  - [x] Append `withWarmup(int $days, ?\DateTimeInterface $startedAt = null): static` to `SmtpAccountFactory`:
    ```php
    public function withWarmup(int $days, ?\DateTimeInterface $startedAt = null): static
    {
        return $this->state(fn () => [
            'warmup_enabled' => true,
            'warmup_days' => $days,
            'warmup_started_at' => $startedAt ?? now(),
        ]);
    }
    ```
  - [x] Many tests will combine `->withLimits(int_daily, null)->withWarmup(14, '...')` — both are pure state helpers so chaining works out of the box.

- [x] **Task 9: `SendingLimitsWarmupTest`** (AC: 5, 6)
  - [x] `tests/Feature/Modules/Smtp/SendingLimitsWarmupTest.php` extending `Tests\TestCase`, uses `RefreshDatabase` (creates SmtpAccount rows).
  - [x] Use `Carbon::setTestNow(...)` in each test for deterministic day_index math; reset in `tearDown()`.
  - [x] Tests:
    - `test_effective_daily_limit_returns_null_when_daily_limit_is_null` — `withLimits(null, null)`, warmup disabled. Returns null.
    - `test_effective_daily_limit_returns_raw_when_warmup_disabled` — `withLimits(10000, null)`, warmup off. Returns 10000.
    - `test_effective_daily_limit_returns_raw_when_warmup_completed` — `withLimits(14000, null)->withWarmup(14, '2026-05-01 00:00:00')`. `Carbon::setTestNow('2026-05-29 00:00:00')` → day_index ≈ 29, well past 14 → returns 14000.
    - `test_effective_daily_limit_day_one_uses_ceil` — `withLimits(14000, null)->withWarmup(14, '2026-05-29 06:00:00')`. `Carbon::setTestNow('2026-05-29 12:00:00')` → day_index = 1 → `ceil(1/14 * 14000) = 1000`.
    - `test_effective_daily_limit_mid_warmup` — `withLimits(14000, null)->withWarmup(14, '2026-05-22 00:00:00')`. `Carbon::setTestNow('2026-05-29 00:00:00')` → day_index = 8 → `ceil(8/14 * 14000) = 8000`.
    - `test_effective_daily_limit_caps_at_configured` — `withLimits(10, null)->withWarmup(3, ...)` day_index = 2 → `ceil(2/3 * 10) = 7`; day_index = 3 → returns 10 (completed).
    - `test_has_capacity_uses_effective_daily_limit_during_warmup` — `withLimits(14000, null)->withWarmup(14, today)`, recordSend 1000 times → hasCapacity returns false on the 1001st check (the ramp value, NOT the 14000 raw value).
    - `test_has_capacity_returns_to_raw_when_warmup_disabled_after_being_active` — start in warmup, hit ramp cap → hasCapacity false. Set `warmup_enabled=false` on the model (in-memory; not via service) → hasCapacity true again because the daily counter (1000) is well under the raw 14000.

- [x] **Task 10: `SmtpAccountServiceWarmupTest`** (AC: 4)
  - [x] `tests/Feature/Modules/Smtp/SmtpAccountServiceWarmupTest.php` covers the state machine separately from the math:
    - `test_create_with_warmup_enabled_stamps_warmup_started_at` — service.create([...]) with `warmup_enabled=true, warmup_days=14, daily_limit=1000` → row has `warmup_started_at` ≈ now (within 5s).
    - `test_create_without_warmup_does_not_stamp_warmup_started_at` — service.create(...) without warmup keys → `warmup_started_at` is null.
    - `test_update_enabling_warmup_stamps_warmup_started_at` — preexisting row with warmup off, update sets `warmup_enabled=true, warmup_days=7` → `warmup_started_at` ≈ now.
    - `test_update_disabling_warmup_preserves_warmup_started_at` — preexisting `withWarmup(14, '2026-05-22 00:00:00')` row, update sets `warmup_enabled=false` → `warmup_started_at` unchanged (still 2026-05-22).

- [x] **Task 11: Verify build + tests** (AC: 9)
  - [x] `php artisan config:clear && php artisan test --filter='Warmup|SmtpAccount'` → green.
  - [x] `php artisan test` → full suite green (310 pre-existing tests + new ones, all pass).
  - [x] `npm run build` → clean (no frontend changes; verifies the build chain stays unbroken).

## Dev Notes

### Existing State

- **`App\Models\SmtpAccount`** ([taskflow/app/Models/SmtpAccount.php](taskflow/app/Models/SmtpAccount.php)) — `$fillable` currently has `provider, name, from_email, from_name, credentials, daily_limit, hourly_limit`. `$casts` has `credentials => encrypted:array`, `daily_limit/hourly_limit => integer`. `$hidden` includes `credentials`. **Append `warmup_enabled, warmup_days` to `$fillable`; append `warmup_enabled => boolean`, `warmup_days => integer`, `warmup_started_at => datetime` to `$casts`. Do NOT add `warmup_started_at` to `$fillable`.** Extend the existing `$fillable`-block comment to note that `warmup_started_at` follows the same "service-managed only" pattern as `verification_status` (security: prevents Admin from backdating the warmup start to skip the ramp).
- **`App\Modules\Smtp\Requests\CreateSmtpAccountRequest`** ([taskflow/app/Modules/Smtp/Requests/CreateSmtpAccountRequest.php](taskflow/app/Modules/Smtp/Requests/CreateSmtpAccountRequest.php)) — per-provider credentials validation is in a `match` returned by `providerRules()`. The new warmup fields are provider-agnostic — add them to the top-level array merged with the per-provider rules, just like `daily_limit/hourly_limit` from story 4-5. Add the `withValidator()` method to attach the cross-field "warmup requires daily_limit" rule (FormRequest's built-in extension point).
- **`App\Modules\Smtp\Requests\UpdateSmtpAccountRequest`** uses `sometimes` for partial-update fields. Apply the same pattern; cross-field check pulls `daily_limit` from `$this->route('smtpAccount')->daily_limit` when not present in payload.
- **`App\Modules\Smtp\Resources\SmtpAccountResource`** ([taskflow/app/Modules/Smtp/Resources/SmtpAccountResource.php](taskflow/app/Modules/Smtp/Resources/SmtpAccountResource.php)) — already returns `id, provider, name, from_email, from_name, verification_status, verification_error, daily_limit, hourly_limit, created_at, updated_at`. Append the four new fields. The `effective_daily_limit` is computed by resolving `SendingLimits` from the container.
- **`App\Modules\Smtp\Contracts\SendingLimits`** ([taskflow/app/Modules/Smtp/Contracts/SendingLimits.php](taskflow/app/Modules/Smtp/Contracts/SendingLimits.php)) — currently defines `hasCapacity`, `recordSend`, `nextResetAt`. Add `effectiveDailyLimit` as the fourth method. The existing binding in `AppServiceProvider::register()` (`SendingLimits → SendingLimitsService`) is unchanged.
- **`App\Modules\Smtp\Services\SendingLimitsService`** ([taskflow/app/Modules/Smtp/Services/SendingLimitsService.php](taskflow/app/Modules/Smtp/Services/SendingLimitsService.php)) — implement `effectiveDailyLimit`; modify `hasCapacity` daily branch only. Hourly branch stays as-is (4-6 spec ONLY ramps daily; hourly is unchanged because there is no "hourly warmup" use-case in PRD/architecture).
- **`App\Modules\Smtp\Services\SmtpAccountService`** ([taskflow/app/Modules/Smtp/Services/SmtpAccountService.php](taskflow/app/Modules/Smtp/Services/SmtpAccountService.php)) — `create()` and `update()` already thread `daily_limit/hourly_limit` per the 4-5 dev-log learning. Add the warmup three-field thread + the `warmup_started_at` stamp transition logic.
- **`SmtpAccountFactory`** ([taskflow/database/factories/SmtpAccountFactory.php](taskflow/database/factories/SmtpAccountFactory.php)) — already has `withLimits(?int, ?int)`. Add `withWarmup(int, ?DateTimeInterface)`. Chaining: `SmtpAccount::factory()->withLimits(14000, null)->withWarmup(14, '2026-05-22 00:00:00')->create()`.
- **`phpunit.xml`** — `CACHE_STORE=array` continues to work; warmup itself is datetime math, no cache state.

### Architecture Compliance

- [PRD §FR21](_bmad-output/planning-artifacts/prd.md) — "SMTP warmup schedules (ramp-up sending volume over N days)". ✅
- [architecture.md §Email Sending Operations](_bmad-output/planning-artifacts/architecture.md) — "Sending limits: per-SMTP daily/hourly caps configurable; warmup schedules supported." Lists this under the SMTP module. ✅
- [CLAUDE.md folder structure](CLAUDE.md) — `app/Modules/Smtp/` is the SMTP module. Service extension stays inside `Services/`. ✅
- CLAUDE.md "No business logic in controllers" — no controller touched. ✅
- CLAUDE.md "Queue all long-running work" — `effectiveDailyLimit` is O(1) datetime math; no queue needed. ✅
- CLAUDE.md "Encrypt all credentials" — warmup fields are non-sensitive; not encrypted. ✅

### Library / Version Pins

- `laravel/framework: ^12.0`:
  - `Illuminate\Support\Carbon::now()->diffInDays($other, false)` — signed-diff in days, positive when `$other` is in the past. Multiplying by `-1` flips to "days since `$other`" semantics, which is what `day_index` wants. **Be aware:** in Carbon 3 (Laravel 12 ships Carbon 3.x), `diffInDays` returns a `float` by default; cast to int via `floor()`. The `getCarbonVersion()` is checked at `taskflow/vendor/nesbot/carbon/src/Carbon/Carbon.php`. If a test fails on a fractional-day boundary, the most likely cause is forgetting `floor()`.
  - `Illuminate\Foundation\Http\FormRequest::withValidator(Validator $v)` — Laravel's documented extension hook for cross-field validation. Use `$v->errors()->add($field, $message)` to attach errors. Triggers the standard 422 response path.
  - `Illuminate\Database\Schema\Blueprint::boolean($name)->default(false)`, `unsignedSmallInteger($name)->nullable()`, `timestamp($name)->nullable()`.
  - `Illuminate\Http\Resources\Json\JsonResource` — `app(...)` resolution inside `toArray()` is standard Laravel practice.
- No new packages.

### File-Specific Guidance

**Day-index computation (carbon 3, Laravel 12):**

```php
$daysSinceStart = max(0, (int) floor(now()->diffInDays($account->warmup_started_at, false) * -1));
$dayIndex = max(1, $daysSinceStart + 1);
```

Worked examples (assuming UTC):
- `warmup_started_at = 2026-05-29 06:00:00`, `now = 2026-05-29 12:00:00` → diffInDays = -0.25 → floor(-0.25 * -1) = floor(0.25) = 0 → daysSinceStart = 0 → dayIndex = 1. ✅
- `warmup_started_at = 2026-05-29 06:00:00`, `now = 2026-05-30 06:00:00` → diffInDays = -1.0 → floor(1.0) = 1 → daysSinceStart = 1 → dayIndex = 2. ✅
- `warmup_started_at = 2026-05-22 00:00:00`, `now = 2026-05-29 00:00:00` → diffInDays = -7.0 → dayIndex = 8. ✅
- `warmup_started_at = 2026-05-30 12:00:00` (future, clock skew), `now = 2026-05-29 00:00:00` → diffInDays = +1.5 → floor(1.5 * -1) = floor(-1.5) = -2 → max(0, -2) = 0 → dayIndex = max(1, 1) = 1. ✅ (defensive clamp triggers)

**Validation `withValidator()` snippet for Create:**

```php
public function withValidator(\Illuminate\Validation\Validator $validator): void
{
    $validator->after(function ($v) {
        if ($this->boolean('warmup_enabled') && $this->input('daily_limit') === null) {
            $v->errors()->add('warmup_enabled', 'warmup_enabled requires daily_limit to be configured.');
        }
    });
}
```

**Validation `withValidator()` snippet for Update (resolves combined state):**

```php
public function withValidator(\Illuminate\Validation\Validator $validator): void
{
    /** @var \App\Models\SmtpAccount $account */
    $account = $this->route('smtpAccount');

    $validator->after(function ($v) use ($account) {
        // resolved state: payload wins; else existing
        $warmupEnabled = $this->has('warmup_enabled')
            ? $this->boolean('warmup_enabled')
            : (bool) $account->warmup_enabled;

        if (! $warmupEnabled) {
            return;
        }

        $dailyLimit = $this->has('daily_limit')
            ? $this->input('daily_limit')
            : $account->daily_limit;

        if ($dailyLimit === null) {
            $v->errors()->add('warmup_enabled', 'warmup_enabled requires daily_limit to be configured.');
        }
    });
}
```

**Resource snippet:**

```php
use App\Modules\Smtp\Contracts\SendingLimits;

// ...inside toArray()
'daily_limit' => $this->daily_limit !== null ? (int) $this->daily_limit : null,
'hourly_limit' => $this->hourly_limit !== null ? (int) $this->hourly_limit : null,
'warmup_enabled' => (bool) $this->warmup_enabled,
'warmup_days' => $this->warmup_days !== null ? (int) $this->warmup_days : null,
'warmup_started_at' => $this->warmup_started_at?->utc()->toIso8601String(),
'effective_daily_limit' => app(SendingLimits::class)->effectiveDailyLimit($this->resource),
```

### Anti-Patterns to Avoid

- ❌ Do NOT store `current_warmup_day` as a column. Computed on read.
- ❌ Do NOT schedule a cron to "advance" `warmup_started_at` daily — the math handles it.
- ❌ Do NOT make `warmup_started_at` fillable. Server-managed only. Forging it defeats the entire feature (security AC).
- ❌ Do NOT reset `warmup_started_at` to `null` when warmup is disabled. Keep as historical record so re-enable can detect transition (false → true) reliably.
- ❌ Do NOT reset `warmup_started_at` to `now()` when warmup stays enabled across an update with only `warmup_days` changing. The operator is tuning the ramp shape, not restarting.
- ❌ Do NOT add a separate `WarmupScheduleService`. The math belongs on `SendingLimits` because it's the contract that callers (4-7 rotation, 6-1 dispatcher) already depend on.
- ❌ Do NOT touch the hourly branch in `hasCapacity`. Warmup is daily-only by spec.
- ❌ Do NOT use `floor()` instead of `ceil()` on the ramp formula — `floor(1/14 * 10) = 0` makes day 1 useless for small `daily_limit` values.
- ❌ Do NOT skip the `max(1, ...)` clamp on `$dayIndex`. Clock skew makes future-dated `warmup_started_at` real; absent the clamp, a negative `dayIndex` would yield a negative ramp value, then `min(...)` would happily return the negative.
- ❌ Do NOT change the `nextResetAt` semantics. It still reflects when raw counters reset, not when the warmup ramp ticks over to the next day (those happen to coincide at midnight UTC, but the contract stays counter-focused).
- ❌ Do NOT use `Carbon::now()->diffInDays(...)` without the `false` second argument — the default is absolute-value diff, which would make "days since started" always positive even for future dates, defeating the clock-skew clamp.
- ❌ Do NOT throw an exception in `effectiveDailyLimit` for invalid state. Defensive return-the-raw-limit is the right answer because this is a hot-path read called by `hasCapacity` and by the resource on every list page.
- ❌ Do NOT add UI for warmup in 4-6. Admin configures via existing CRUD. Phase 10 dashboard surfaces the ramp visually.
- ❌ Do NOT emit a `WarmupCompletedEvent` or `WarmupStartedEvent` in 4-6. Event surface design is its own conversation; not required by AC.
- ❌ Do NOT modify the existing migrations to add the columns (would break already-deployed envs). Add a NEW migration file.

### Previous Story Intelligence (4-1, 4-2, 4-3, 4-4, 4-5)

- **4-1** established `SmtpAccount` shape + the `match`-based provider validation in `CreateSmtpAccountRequest`. Append warmup fields OUTSIDE the match (warmup is provider-agnostic, like 4-5's limits).
- **4-1's** `SmtpAccountResource` is the API shape used by `GET /api/v1/smtp-accounts/{id}`. Appending fields is non-breaking — existing tests use `assertJsonPath` (subset assertions).
- **4-1's** `SmtpAccountService::create/update` had to be extended in 4-5 because the 4-1 implementation enumerated fields rather than mass-assigning. **4-6 repeats this pattern**: validation and `$fillable` are not enough — the service must explicitly thread the new fields. The 4-5 dev-log called this out as the #2 root-cause of an initial test failure; do not repeat it.
- **4-2** established the contract-in-Contracts-folder pattern (`SmtpVerifier`). 4-5 extended that with `SendingLimits`. 4-6 extends `SendingLimits` itself, NOT a new contract.
- **4-2's** verification flow does NOT need warmup gating — verification sends a single mail per save; warmup on day 1 of even `daily_limit=10` still allows 1 send. Out of scope to touch here.
- **4-3's** `RotateSmtpCredentialsCommand` is independent; does not interact with warmup. No interference.
- **4-4's** `MailDriver` abstraction is independent. The eventual `SendEmailJob` (story 6-1) calls `hasCapacity` BEFORE invoking `MailDriver::send()`; the warmup-effective check is automatic via this story's `hasCapacity` change.
- **4-5** established `daily_limit/hourly_limit` columns, cache-bucket counters, `SendingLimitsService`. The 4-5 dev-log flagged: "**`SmtpAccountService::update()` had an explicit per-field assignment list that did NOT include the new columns. The new validation passed, the model fillable allowed, but the service silently dropped the fields.**" **4-6 has the same risk for `warmup_enabled` and `warmup_days`.** Task 7 above MUST explicitly extend the service — the dev MUST not assume `$fillable` alone is enough.
- **4-5 review log** deferred several improvements relevant to 4-6: cache eviction, multi-worker clock skew, audit/event on limit changes. These are deliberately NOT addressed by 4-6 either (logged to improvement-later.md if anything new comes up).

### Test Strategy

- **Validation tests** follow the `tests/Feature/Modules/Smtp/SmtpAccountLimitsValidationTest.php` pattern from 4-5 (HTTP POST/PATCH with payload, assert 422 + `assertJsonValidationErrors`).
- **Service math tests** use `Carbon::setTestNow('YYYY-MM-DD HH:MM:SS')` to fix wall-clock for deterministic day_index assertions. Reset via `Carbon::setTestNow()` (no arg) in `tearDown()`.
- **Service state-machine tests** create rows directly via `SmtpAccountService` (do NOT use the factory's `withWarmup` — that bypasses the service's stamp logic; we want to verify the stamp).
- **Migration test** uses `Schema::hasColumn()` against the freshly-migrated schema — no need to seed rows.
- **Integration via `hasCapacity`**: combine `recordSend` calls with a `Carbon::setTestNow` warmup start to assert the effective cap is enforced, not the raw cap. This is the highest-value behavioral test in the story — it proves the daily ramp actually throttles sends.
- **Existing tests stay green**: the resource & limits validation tests from 4-5 assert specific paths only; adding warmup fields to the resource does not break them. `SendingLimitsServiceTest` from 4-5 only creates accounts via `withLimits(...)` (warmup defaults to off) → `hasCapacity` with effective-daily-limit path returns the raw daily limit → existing assertions hold.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L639-L652](_bmad-output/planning-artifacts/epics.md) — Story 4.6 ACs.
- [Source: _bmad-output/planning-artifacts/prd.md#L319](_bmad-output/planning-artifacts/prd.md) — FR21 warmup requirement.
- [Source: _bmad-output/planning-artifacts/prd.md#L195](_bmad-output/planning-artifacts/prd.md) — Architecture: "Sending limits ... warmup schedules supported".
- [Source: _bmad-output/planning-artifacts/prd.md#L283](_bmad-output/planning-artifacts/prd.md) — Risk register: "Email reputation damage / SMTP warmup + sending limits / Phase 4".
- [Source: _bmad-output/implementation-artifacts/saas-project/4-5-per-smtp-sending-limits.md](_bmad-output/implementation-artifacts/saas-project/4-5-per-smtp-sending-limits.md) — Previous story; foundation this story extends.
- [Source: taskflow/app/Models/SmtpAccount.php](taskflow/app/Models/SmtpAccount.php) — model to extend.
- [Source: taskflow/app/Modules/Smtp/Contracts/SendingLimits.php](taskflow/app/Modules/Smtp/Contracts/SendingLimits.php) — contract to extend.
- [Source: taskflow/app/Modules/Smtp/Services/SendingLimitsService.php](taskflow/app/Modules/Smtp/Services/SendingLimitsService.php) — implementation to extend.
- [Source: taskflow/app/Modules/Smtp/Services/SmtpAccountService.php](taskflow/app/Modules/Smtp/Services/SmtpAccountService.php) — service to extend with stamp logic.
- [Source: CLAUDE.md](CLAUDE.md) — folder structure, hard rules, conventions.

## Verification Checklist

- [x] Migration `add_warmup_schedule_to_smtp_accounts` adds `warmup_enabled boolean default false`, `warmup_days unsignedSmallInteger nullable`, `warmup_started_at timestamp nullable`.
- [x] `SmtpAccount::$fillable` adds `warmup_enabled, warmup_days` (NOT `warmup_started_at`).
- [x] `SmtpAccount::$casts` adds `warmup_enabled => boolean`, `warmup_days => integer`, `warmup_started_at => datetime`.
- [x] `CreateSmtpAccountRequest` + `UpdateSmtpAccountRequest` validate the three fields per the rule table above, including the cross-field "warmup_enabled requires daily_limit" rule via `withValidator()`.
- [x] `SmtpAccountResource` returns `warmup_enabled, warmup_days, warmup_started_at, effective_daily_limit`.
- [x] `SendingLimits` interface has `effectiveDailyLimit(SmtpAccount): ?int`.
- [x] `SendingLimitsService::effectiveDailyLimit` implements the linear ramp with `ceil` and the `max(1, ...)` clamp, returning `daily_limit` when warmup off or completed.
- [x] `SendingLimitsService::hasCapacity` uses `effectiveDailyLimit` for the daily branch.
- [x] `SmtpAccountService::create` + `update` thread `warmup_enabled, warmup_days` through and stamp `warmup_started_at = now()` on the `false → true` transition (per AC 4 semantics).
- [x] `SmtpAccountFactory::withWarmup(int, ?DateTimeInterface)` state helper.
- [x] New tests under `tests/Feature/Modules/Smtp/`: migration, validation (5), warmup math + hasCapacity integration (8), service state machine (4).
- [x] `composer test` → all green (333 passed, 996 assertions; baseline was 310/943, 23 new tests including 5 review-driven regressions).
- [x] `npm run build` → clean (vite v7.3.3, 77 modules transformed, built in 3.57s).
- [x] No commits or push — orchestrator pattern preserved.

## Dev Agent Record

### Agent Model Used

claude-opus-4-7 (Claude Code, `bmad-dev-story` skill, 2026-05-29).

### Debug Log References

- First run after implementation: `php artisan test --filter='Warmup'` → 18 passed, 42 assertions. No iteration required.
- Targeted SMTP module run: `php artisan test --filter='Smtp'` → 94 passed, 247 assertions. No regression in 4-1/4-2/4-3/4-4/4-5 tests despite the resource change (the `effective_daily_limit` derived field) and the `hasCapacity` daily-branch rewrite.
- Full suite: `php artisan test` → 328 passed, 985 assertions. Baseline was 310/943, exact delta is the 18 new tests added (1 migration + 5 validation + 8 service-math + 4 service-state).

### Completion Notes List

- **AC1 (migration):** [database/migrations/2026_05_29_130000_add_warmup_schedule_to_smtp_accounts.php](taskflow/database/migrations/2026_05_29_130000_add_warmup_schedule_to_smtp_accounts.php) adds `warmup_enabled boolean default false`, `warmup_days unsignedSmallInteger nullable`, `warmup_started_at timestamp nullable`. Forward + reversible.
- **AC2 (model):** [taskflow/app/Models/SmtpAccount.php](taskflow/app/Models/SmtpAccount.php) gains `warmup_enabled, warmup_days` in `$fillable` and all three (`warmup_enabled => boolean`, `warmup_days => integer`, `warmup_started_at => datetime`) in `$casts`. `warmup_started_at` deliberately NOT fillable — same "server-managed-only" pattern as `verification_status`. Updated the `$fillable`-block comment to call this out.
- **AC3 (validation):** Create + Update requests validate the three fields per spec. Cross-field rule "warmup_enabled requires daily_limit" implemented via `withValidator()` on both requests. Update resolves the "combined state" — uses payload value if present, else the existing row's value. `warmup_days` validates `min:1, max:90`, `required_if:warmup_enabled,true,1`.
- **AC4 (service state machine):** [SmtpAccountService](taskflow/app/Modules/Smtp/Services/SmtpAccountService.php) `create()` stamps `warmup_started_at = now()` on a `warmup_enabled=true` create. `update()` detects the `false → true` transition (captures `$wasWarmupEnabled` BEFORE applying changes), stamps `warmup_started_at` on the transition only. Disabling preserves `warmup_started_at` (historical record). `warmup_days`-only changes do NOT restart the ramp.
- **AC5 (effectiveDailyLimit contract):** [SendingLimits interface](taskflow/app/Modules/Smtp/Contracts/SendingLimits.php) gains `effectiveDailyLimit(SmtpAccount): ?int`. Implementation in [SendingLimitsService](taskflow/app/Modules/Smtp/Services/SendingLimitsService.php) uses `Carbon::diffInDays(absolute: false) * -1` for signed-days-since semantics + `max(0, ...)` clock-skew clamp + `max(1, ...)` minimum-day-index clamp + `ceil(...)` ramp formula + `min($effective, $configured)` final cap.
- **AC6 (hasCapacity uses effective):** `hasCapacity()` daily branch now reads `$this->effectiveDailyLimit($account)`. When warmup is disabled or completed the value equals `daily_limit`, so existing 4-5 tests stay green.
- **AC7 (resource):** [SmtpAccountResource](taskflow/app/Modules/Smtp/Resources/SmtpAccountResource.php) exposes `warmup_enabled, warmup_days, warmup_started_at, effective_daily_limit`. `effective_daily_limit` resolved via `app(SendingLimits::class)`.
- **AC8 (factory):** [SmtpAccountFactory](taskflow/database/factories/SmtpAccountFactory.php) gains `withWarmup(int $days, ?\DateTimeInterface $startedAt = null)`. Used in 8 of the 12 new service tests.
- **AC9 (no regression):** 328 / 985. `phpunit.xml` untouched. No new packages.
- **AC10 (out-of-scope held):** No UI, no `SendEmailJob` wiring, no rotation policy, no bounce-feedback pause, no events, no artisan command. Scope held tight.
- **Spec-faithful caveat — `Carbon::diffInDays` sign convention.** Story Dev Notes flagged this; the dev_log here confirms: `now()->diffInDays($warmup_started_at, false)` returns a negative float when `$warmup_started_at` is in the past (Carbon 3 semantics in Laravel 12). The `* -1` flips to "days since started". `floor(...)` truncates to integer days. The `max(0, ...)` clamp catches clock skew. The `max(1, ...)` on `$dayIndex` ensures day 1 is the minimum. All four guards are exercised by the test suite.
- **Resource integration tests.** `SmtpAccountResource` now resolves `SendingLimits` from the container on every serialization. The existing 4-1/4-5 resource tests (`Tests\Feature\Api\Admin\SmtpAccount\*Test`) use `assertJsonPath` (subset assertions), not full-shape assertions, so they stay green without modification.

### File List

**Added (taskflow/):**
- `database/migrations/2026_05_29_130000_add_warmup_schedule_to_smtp_accounts.php`
- `tests/Feature/Modules/Smtp/SmtpAccountWarmupMigrationTest.php`
- `tests/Feature/Modules/Smtp/SmtpAccountWarmupValidationTest.php`
- `tests/Feature/Modules/Smtp/SendingLimitsWarmupTest.php`
- `tests/Feature/Modules/Smtp/SmtpAccountServiceWarmupTest.php`

**Modified (taskflow/):**
- `app/Models/SmtpAccount.php` — `$fillable` + `$casts` extension; updated comment to note `warmup_started_at` is server-managed-only.
- `app/Modules/Smtp/Contracts/SendingLimits.php` — added `effectiveDailyLimit(SmtpAccount): ?int`.
- `app/Modules/Smtp/Services/SendingLimitsService.php` — implemented `effectiveDailyLimit`; rewired `hasCapacity` daily branch.
- `app/Modules/Smtp/Requests/CreateSmtpAccountRequest.php` — added warmup rules + `withValidator()` cross-field check.
- `app/Modules/Smtp/Requests/UpdateSmtpAccountRequest.php` — same, with combined-state resolution.
- `app/Modules/Smtp/Resources/SmtpAccountResource.php` — exposed four warmup fields, added `SendingLimits` import.
- `app/Modules/Smtp/Services/SmtpAccountService.php` — threaded warmup fields through `create/update`; added stamp transition logic.
- `database/factories/SmtpAccountFactory.php` — added `withWarmup(int, ?DateTimeInterface)`.

**Modified (bmad-output/):**
- `_bmad-output/implementation-artifacts/saas-project/4-6-smtp-warmup-schedule.md` — task checkboxes, Dev Agent Record, frontmatter status.

### Change Log

- 2026-05-29 — Implemented SMTP warmup schedule. Migration + model + validation + resource + contract extension + service ramp impl + service state machine + factory state + 18 tests. Targeted run green on first try; full suite 328 passed / 985 assertions (was 310/943 pre-4-6). Status → review.
- 2026-05-29 — Code review (Edge Case Hunter subagent + inline Blind Hunter / Acceptance Auditor pass). 3 patches applied, 4 deferred, 5 dismissed. Full suite 333 passed / 996 assertions. `npm run build` clean. Status → done.

### Review Findings

**Patches applied (2026-05-29):**

- [x] [Review][Patch] **#4 + #5 + #6 (consolidated)** — `nullable` short-circuits `required_if`, AND `$this->boolean('warmup_enabled')` accepts "yes"/"on"/"1" but `required_if:warmup_enabled,true,1` does string-comparison and misses those. Together, a payload like `{warmup_enabled: true, warmup_days: null}` OR `{warmup_enabled: "yes"}` slipped past validation and silently defeated the ramp. Replaced `required_if` with a unified `withValidator()` after-hook that uses `$this->boolean('warmup_enabled')` as the single source of truth for both the `daily_limit` and `warmup_days` cross-field checks. Applied to both Create and Update requests. Three new regression tests: `test_create_rejects_warmup_enabled_with_explicit_null_warmup_days`, `test_create_rejects_warmup_enabled_string_yes_without_warmup_days`, `test_update_rejects_setting_warmup_days_to_null_when_warmup_active`. [CreateSmtpAccountRequest.php](taskflow/app/Modules/Smtp/Requests/CreateSmtpAccountRequest.php), [UpdateSmtpAccountRequest.php](taskflow/app/Modules/Smtp/Requests/UpdateSmtpAccountRequest.php).
- [x] [Review][Patch] **#13** — `effectiveDailyLimit` did `now()->diffInDays($warmup_started_at, false)` in app-timezone, but `dailyKey()` already pinned to UTC. In a non-UTC `APP_TIMEZONE` deployment (e.g. Asia/Kathmandu, +05:45), the two boundaries fall in different absolute moments, opening a window where the counter resets but the ramp hasn't ticked (or vice versa), letting a sender burst across the gap. Patched: explicit `now()->utc()` and `$account->warmup_started_at->copy()->utc()` before the diff so the ramp boundary aligns with the daily counter bucket. New regression test `test_effective_daily_limit_respects_utc_day_boundary_under_non_utc_app_timezone` swaps `app.timezone` to Asia/Kathmandu and verifies the math stays UTC-anchored. [SendingLimitsService.php](taskflow/app/Modules/Smtp/Services/SendingLimitsService.php).
- [x] [Review][Patch] **#10 (defensive test)** — Added `test_warmup_days_one_returns_raw_limit_immediately` to lock in the documented behavior that a 1-day warmup is effectively no-warmup (day 1 of 1 ramp = full configured limit). Defends against a future "fix" that breaks this trivial case.

**Deferred (see `_bmad-output/improvement-later.md`):**

- [x] [Review][Defer] **#2** — Factory `withWarmup()` writes `warmup_started_at` directly, bypassing the `$fillable` server-only guard. In tests this is intentional (the test wants known state, not the service's stamp logic), but it does mean the AC 4 security claim ("server-managed only") depends on `$fillable` being respected by every caller. A future `Model::unguard()` or `forceFill()` in production code could backdate the ramp. Document the dependency; consider an Attribute mutator that throws on direct write outside a service blessed-path.
- [x] [Review][Defer] **#3** — TOCTOU between `hasCapacity` and `recordSend` across midnight UTC: a worker reads "day N, capacity true" at 23:59:59, sends, then `recordSend` runs at 00:00:01 into a fresh day-N+1 bucket. Multiple workers can over-send by ~(worker-count) on the boundary minute. Same class of race as the documented 4-5 hasCapacity/recordSend race; accept as documented.
- [x] [Review][Defer] **#9** — `Carbon::diffInDays` is float-precision; sub-second microsecond drift on the day-rollover edge could cause off-by-one in tests using `setTestNow` with fractional seconds. MySQL `timestamp` columns default to second resolution (no fractional), so production is safe. If a flaky test ever surfaces, normalize both timestamps to `startOfSecond()` before diff.
- [x] [Review][Defer] **N (counter buckets are per-raw, not per-effective)** — `recordSend` writes against the raw `dailyKey()`. On a midnight ramp tick, the counter happily resets to 0 with the new bucket — operator gets the new (higher) effective cap with a clean counter. Intentional / correct semantics. No fix needed; noted to document.

**Dismissed as noise (5):**

- **#1** — `dropColumn` rollback handles nullable timestamp correctly; not a bug.
- **#7** — Resource `effective_daily_limit` performance on paginated lists. Spec's Scope Decisions explicitly accepts the overhead (O(1) per row).
- **#8** — `nextResetAt` LogicException with no limits; pre-existing 4-5 contract, not introduced here.
- **#11** — Existing 4-5 `SendingLimitsServiceTest` still semantically valid (verified by full-suite green).
- **#12** — `setTestNow` leak risk between tests; both new test files have proper `tearDown` reset.
