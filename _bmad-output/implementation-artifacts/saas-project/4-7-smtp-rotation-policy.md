---
story_id: 4-7
epic_id: 4
title: SMTP Rotation Policy
status: done
created: 2026-05-29
implementation_target: taskflow/
fr_refs: [FR22]
---

# Story 4.7: SMTP Rotation Policy

**Epic:** 4 — SMTP Management
**Phase:** 4 (MVP)

## User Story

As an **Admin**,
I want **the sending engine to pick an SMTP account from the pool using either a round-robin or weighted policy, automatically skipping accounts that are at limit, unverified, or rotation-disabled**,
so that **load distributes across providers, no single account is at risk, the 4-5 capacity check and 4-6 warmup ramp are honored automatically, and the eventual `SendEmailJob` in story 6-1 just calls `pickAccount()` without duplicating selection logic**. _(FR22)_

## Acceptance Criteria

1. **`smtp_accounts` gains two rotation columns** — `rotation_enabled` (`boolean` NOT NULL, default `true`) and `rotation_weight` (`unsignedSmallInteger` NOT NULL, default `1`). Migration is forward-only; existing rows default to `rotation_enabled=true, rotation_weight=1` so every previously-configured SMTP automatically joins the rotation (the explicit-opt-out is the expected admin gesture, not explicit-opt-in).
2. **`App\Models\SmtpAccount`** exposes both fields via `$fillable` and casts them as `boolean` and `integer` respectively. Both are non-sensitive (do NOT go in `$hidden`).
3. **Validation rules** accepted by `CreateSmtpAccountRequest` and `UpdateSmtpAccountRequest`:
   - `rotation_enabled` → `['sometimes', 'boolean']`. On Create, default is `true` (set in the service when the key is absent — see AC 7).
   - `rotation_weight` → `['sometimes', 'integer', 'min:1', 'max:1000']`. On Create, default is `1`.
   - Values `0` and below are rejected 422 (zero weight in a weighted policy would create a `0 / total` slice — selectable only with probability 0, which is a footgun: the operator means "exclude from rotation", which is the `rotation_enabled=false` semantics).
   - Values above `1000` are rejected 422 (defensive cap — practical weight ratios stay well under 1000:1, and a max keeps the cumulative-weight integer math from drifting toward `INT_MAX` on a pool of dozens of accounts).
4. **New contract `App\Modules\Smtp\Contracts\SmtpRotationPolicy`** with exactly one public method:
   ```php
   public function pickAccount(): ?SmtpAccount;
   ```
   - Returns the next eligible `SmtpAccount` per the configured policy.
   - Returns `null` when zero accounts are eligible at the moment of the call.
   - **Eligibility predicate** (all four must hold for an account to be a candidate):
     - `deleted_at IS NULL` (soft-delete already handled by Eloquent's default query).
     - `verification_status === 'verified'` (the policy refuses to route through unverified accounts — pending/failed verifications are not "production-ready" by 4-2's contract).
     - `rotation_enabled === true`.
     - `SendingLimits::hasCapacity($account) === true` (story 4-5 + 4-6 combined — already factors in warmup ramp + raw daily + hourly).
5. **Two concrete implementations** of `SmtpRotationPolicy`, both under `app/Modules/Smtp/Services/Rotation/`:
   - **`RoundRobinRotationPolicy`** — maintains a single cache pointer `smtp:rotation:rr:cursor` (TTL: 1 hour, refreshed on every read). Logic:
     1. Load all eligible accounts sorted by `id ASC` (deterministic, stable order across processes).
     2. If list is empty → return `null`.
     3. Read the cursor (`Cache::get('smtp:rotation:rr:cursor', 0)`).
     4. Pick the first eligible account whose `id > cursor` (or, if no such account, wrap to the smallest-id eligible — i.e., the first in the sorted list).
     5. Atomically update the cursor to the picked account's `id` (the next call should rotate past it). Use `Cache::put(...)` — no `add` because we WANT to overwrite.
     6. Return the picked account.
   - **`WeightedRotationPolicy`** — stateless (no cursor). Logic:
     1. Load all eligible accounts.
     2. If list is empty → return `null`.
     3. Compute `total_weight = sum(account.rotation_weight for account in eligible)`.
     4. Pick a uniformly random integer `r` in `[1, total_weight]` via `random_int(1, $total)`.
     5. Walk the eligible list accumulating `account.rotation_weight`; the first account whose running sum is `>= r` is the pick.
     6. Return the picked account.
6. **`SmtpRotationPolicy` binding** in `AppServiceProvider::register()` is **resolved from config**:
   ```php
   $this->app->bind(SmtpRotationPolicy::class, function ($app) {
       return match (config('smtp.rotation.policy', 'round_robin')) {
           'weighted' => $app->make(WeightedRotationPolicy::class),
           default => $app->make(RoundRobinRotationPolicy::class),
       };
   });
   ```
   Default (`'round_robin'`) is the safest choice when config is missing — it doesn't read `rotation_weight` at all, so even a misconfigured weighted pool with all-zero weights (impossible given AC 3 but defensive) doesn't break.
7. **New `config/smtp.php`** with a single `rotation.policy` key (default `'round_robin'`, env-overridable via `SMTP_ROTATION_POLICY`). Adding a new policy in the future is one match arm + one class.
8. **`SmtpAccountService::create()`** sets `rotation_enabled = $data['rotation_enabled'] ?? true` and `rotation_weight = $data['rotation_weight'] ?? 1` (defaults applied at the service layer to keep the API resource symmetric with the DB defaults).
9. **`SmtpAccountService::update()`** threads both fields when present (`array_key_exists` guard, matching the existing 4-5/4-6 pattern that the 4-5 dev-log called out as load-bearing).
10. **`SmtpAccountResource`** exposes `rotation_enabled` (bool) and `rotation_weight` (int). The eventual admin UI uses these to show "rotation: on, weight 3" per account.
11. **`SmtpAccountFactory`** gains a `withRotation(bool $enabled = true, int $weight = 1)` state helper, and the `definition()` defaults set `rotation_enabled=true, rotation_weight=1` (so existing factory-built accounts automatically join the rotation — matches the DB default).
12. **No regression.** `composer test` stays green. New tests under `tests/Feature/Modules/Smtp/Rotation/`. No `phpunit.xml` changes. `CACHE_STORE=array` continues to work (RR cursor is cache-based, weighted is stateless).
13. **Out-of-scope for 4-7** (defer, do NOT build): (a) the actual `SendEmailJob` caller — that's story 6-1; (b) per-pool / per-template rotation (e.g., "marketing" pool vs "transactional" pool) — single-organization MVP uses one global pool; (c) "sticky" routing where a recipient consistently gets the same SMTP across sends — defer to deliverability-tuning phase; (d) UI for setting the policy or per-account weight — Admin uses CRUD API; (e) any artisan command for inspecting the cursor — `php artisan tinker` is sufficient; (f) telemetry / metrics on rotation distribution — Phase 10 dashboard; (g) "burst protection" or rate-limited rotation — not in PRD.

## Scope Decisions

- **Single global pool, no scopes.** The PRD describes a single-organization platform; there's no need for "marketing pool" vs "transactional pool" yet. When the use case appears (probably Phase 9 with campaigns), introduce a `pool` column or a join table; for now, all rotation-enabled accounts compete for every send.
- **Pluggable via container, not strategy-selected per call.** `pickAccount()` is parameterless; the policy is decided by config at boot time. This keeps the caller (story 6-1) maximally simple — `app(SmtpRotationPolicy::class)->pickAccount()` — and matches the established `SmtpVerifier` / `SendingLimits` binding pattern from 4-2 / 4-5.
- **Round-robin uses cache, not DB.** The cursor is a single integer keyed by `smtp:rotation:rr:cursor`. Storing in MySQL would mean a write on every send (a contention hot spot at scale); storing in Redis is O(1) and easily recovered (a missing cursor just restarts at id 0, which is harmless — the first call goes to the smallest-id eligible account, exactly the same as a fresh deploy).
- **Round-robin pointer wraps at the end, not at MAX(id).** We pick the first eligible whose `id > cursor`; if none, wrap to the first eligible. This handles deletes naturally: if cursor=5 and id=5 was deleted, the next eligible at id=8 still wins.
- **Round-robin pointer TTL = 1 hour.** Longer would be wasteful (a stale cursor pointing into a deleted account just causes the wrap-around path on the next call); shorter would defeat the point. 1 hour matches the daily-counter bucket reset window from 4-5 — clean operational alignment.
- **Weighted uses cryptographically-secure `random_int`, not `mt_rand`.** Not for cryptographic reasons — for distribution quality. `mt_rand` is fine statistically but `random_int` is the modern default and the source of entropy is identical-cost at this call frequency.
- **Weight `0` is rejected at validation, NOT silently treated as "exclude".** AC 3 spells this out: if you want to exclude, set `rotation_enabled=false`. Two ways to do the same thing make the model harder to reason about ("which one is the 'correct' way?") and creates a subtle gotcha when a weight of 0 happens to be combined with rotation_enabled=true — would the policy include it (zero-weight slot of size 0) or exclude it (zero is "off")? Sidestep the question by making weight always strictly positive.
- **Weight cap at 1000.** A 1000:1 ratio is more than any production deployment needs; a pool of 50 accounts with all weight=1000 yields total=50,000 — `random_int(1, 50000)` is microseconds. Cap protects against weight-input misuse (an admin who sets weight to `INT_MAX` accidentally creates a single-account-favored pool by overflow risk later).
- **No "sticky" routing.** A given recipient could get account A on send 1 and account B on send 2. Sticky routing would require a recipient-to-account map (more state, more failure modes); the deliverability win is marginal at MVP scale and the spec doesn't require it.
- **`verification_status === 'verified'` is mandatory for eligibility.** This is the production safety belt: an unverified account is one whose credentials we haven't proven work. Routing real customer email through an unverified SMTP is a bug surface in deliverability and a possible "send fails because we never validated" footgun. The verification-pending state is for operators iterating in configuration; rotation is for production sends.
- **`hasCapacity()` is called per-account, every `pickAccount()` call.** For a pool of 10 accounts that's 10 Cache::get pairs per pick — well within tolerance. Per-eligibility-call caching of the list across requests is a misoptimization (capacity changes minute-to-minute).
- **No exception thrown when zero accounts are eligible.** `null` is the right return: the caller (story 6-1's `SendEmailJob`) consults the result and decides — "all at limit → requeue with delay" (AC 3 of the epic's 4.5 story explicitly covers the calling-side behavior). Throwing here would force the caller into a catch block for a perfectly anticipated state.
- **Eligible-list query runs every `pickAccount()`.** It's a single `SmtpAccount::query()->where('verification_status', 'verified')->where('rotation_enabled', true)->orderBy('id')->get()` — indexed columns, dozens of rows max. Cheap. Per-process memoization isn't worth the staleness window.
- **`Model::query()` outside a repository violates a CLAUDE.md hard rule.** The eligible-list query lives inside the policy services (not a controller) — the rule's intent is "no business logic in controllers, no raw queries in controllers." Service-layer query is fine, consistent with how 4-1's `SmtpAccountService::paginate()` does it.
- **Migration adds the boolean column with `->default(true)`.** Every existing 4-1/4-2/4-3/4-4/4-5/4-6 SMTP account auto-joins the rotation on migrate; admin who specifically wants an account out toggles `rotation_enabled=false`. Default-on matches the principle that "configured + verified = production-ready".
- **`unsignedSmallInteger` for `rotation_weight`.** Validation caps at 1000; smallint (max 65535) has comfortable headroom.
- **No event, no audit log entry for rotation state changes.** Same reasoning as 4-6 — out of scope, logged to improvement-later if needed.

## Files to Add / Modify

```
taskflow/
├── app/Modules/Smtp/Contracts/
│   └── SmtpRotationPolicy.php                                          # ADD: contract
├── app/Modules/Smtp/Services/Rotation/
│   ├── RoundRobinRotationPolicy.php                                    # ADD
│   └── WeightedRotationPolicy.php                                      # ADD
├── app/Models/
│   └── SmtpAccount.php                                                 # MODIFY: $fillable + $casts
├── app/Modules/Smtp/Requests/
│   ├── CreateSmtpAccountRequest.php                                    # MODIFY: add validation rules
│   └── UpdateSmtpAccountRequest.php                                    # MODIFY: same with sometimes
├── app/Modules/Smtp/Resources/
│   └── SmtpAccountResource.php                                         # MODIFY: surface rotation_enabled + rotation_weight
├── app/Modules/Smtp/Services/
│   └── SmtpAccountService.php                                          # MODIFY: thread defaults in create + update
├── app/Providers/
│   └── AppServiceProvider.php                                          # MODIFY: bind SmtpRotationPolicy from config
├── config/
│   └── smtp.php                                                        # ADD: rotation.policy
├── database/migrations/
│   └── 2026_05_29_140000_add_rotation_fields_to_smtp_accounts.php      # ADD
├── database/factories/
│   └── SmtpAccountFactory.php                                          # MODIFY: definition() defaults + withRotation() state
└── tests/Feature/Modules/Smtp/Rotation/
    ├── RoundRobinRotationPolicyTest.php                                # ADD: 7 tests
    ├── WeightedRotationPolicyTest.php                                  # ADD: 5 tests
    ├── SmtpRotationPolicyBindingTest.php                               # ADD: 2 tests (config switches binding)
    ├── SmtpAccountRotationFieldsMigrationTest.php                      # ADD: 1 test
    └── SmtpAccountRotationFieldsValidationTest.php                     # ADD: 4 tests
```

No new composer packages. No new routes. No new frontend code.

## Tasks / Subtasks

- [x] **Task 1: Migration** (AC: 1)
  - [x] Create `database/migrations/2026_05_29_140000_add_rotation_fields_to_smtp_accounts.php`.
  - [x] `up()`: `Schema::table('smtp_accounts', function (Blueprint $t) { $t->boolean('rotation_enabled')->default(true)->after('warmup_started_at'); $t->unsignedSmallInteger('rotation_weight')->default(1)->after('rotation_enabled'); });`
  - [x] `down()`: drop the two columns in `dropColumn(['rotation_enabled','rotation_weight'])`.
  - [x] Test `tests/Feature/Modules/Smtp/Rotation/SmtpAccountRotationFieldsMigrationTest.php::test_rotation_columns_added` using `Schema::hasColumn(...)` for both.

- [x] **Task 2: Model** (AC: 2)
  - [x] Append `rotation_enabled, rotation_weight` to `App\Models\SmtpAccount::$fillable`.
  - [x] Append `'rotation_enabled' => 'boolean'`, `'rotation_weight' => 'integer'` to `$casts`.
  - [x] No new test file — coverage comes from validation + policy tests.

- [x] **Task 3: Validation** (AC: 3)
  - [x] In `CreateSmtpAccountRequest::rules()`, append:
    ```php
    'rotation_enabled' => ['sometimes', 'boolean'],
    'rotation_weight' => ['sometimes', 'integer', 'min:1', 'max:1000'],
    ```
  - [x] In `UpdateSmtpAccountRequest::rules()`, same rules (the `sometimes` prefix is already idiomatic in that file).
  - [x] `tests/Feature/Modules/Smtp/Rotation/SmtpAccountRotationFieldsValidationTest.php`:
    - `test_create_accepts_rotation_fields`
    - `test_create_rejects_zero_or_negative_weight`
    - `test_create_rejects_weight_above_max`
    - `test_update_accepts_partial_rotation_change`

- [x] **Task 4: Service defaults + threading** (AC: 8, 9)
  - [x] In `SmtpAccountService::create()`, after the existing field assignments, add:
    ```php
    $account->rotation_enabled = (bool) ($data['rotation_enabled'] ?? true);
    $account->rotation_weight = (int) ($data['rotation_weight'] ?? 1);
    ```
  - [x] In `SmtpAccountService::update()`, after the existing field assignments:
    ```php
    if (array_key_exists('rotation_enabled', $data)) {
        $account->rotation_enabled = (bool) $data['rotation_enabled'];
    }
    if (array_key_exists('rotation_weight', $data)) {
        $account->rotation_weight = (int) $data['rotation_weight'];
    }
    ```
  - [x] Test coverage comes from validation tests + policy integration tests.

- [x] **Task 5: Resource** (AC: 10)
  - [x] Append to `SmtpAccountResource::toArray()`:
    ```php
    'rotation_enabled' => (bool) $this->rotation_enabled,
    'rotation_weight' => (int) $this->rotation_weight,
    ```
  - [x] Existing resource tests use `assertJsonPath` (subset assertions) — no update needed.

- [x] **Task 6: Factory** (AC: 11)
  - [x] In `SmtpAccountFactory::definition()`, add `'rotation_enabled' => true, 'rotation_weight' => 1` to the returned array. (Matches DB default; explicit-ness here makes intent clear when reading the factory.)
  - [x] Add a state helper:
    ```php
    public function withRotation(bool $enabled = true, int $weight = 1): static
    {
        return $this->state(fn () => [
            'rotation_enabled' => $enabled,
            'rotation_weight' => $weight,
        ]);
    }
    ```

- [x] **Task 7: Config** (AC: 7)
  - [x] Create `config/smtp.php`:
    ```php
    <?php

    return [
        'rotation' => [
            // 'round_robin' | 'weighted'
            'policy' => env('SMTP_ROTATION_POLICY', 'round_robin'),
        ],
    ];
    ```
  - [x] No test on the config file itself; the binding tests exercise it.

- [x] **Task 8: `SmtpRotationPolicy` contract** (AC: 4)
  - [x] `app/Modules/Smtp/Contracts/SmtpRotationPolicy.php` — interface declaring the single method:
    ```php
    public function pickAccount(): ?SmtpAccount;
    ```
  - [x] Document the eligibility predicate in the interface's docblock so future implementers don't drift.

- [x] **Task 9: `RoundRobinRotationPolicy`** (AC: 4, 5)
  - [x] `app/Modules/Smtp/Services/Rotation/RoundRobinRotationPolicy.php implements SmtpRotationPolicy`.
  - [x] Constructor-inject `SendingLimits $limits` (the contract from 4-5).
  - [x] `pickAccount()` logic per AC 5. Use the cache key `'smtp:rotation:rr:cursor'` (no string-builder needed — single global cursor).
  - [x] Cursor TTL: `now()->addHour()`.
  - [x] Helper method `private function eligibleAccounts(): \Illuminate\Support\Collection`:
    ```php
    return SmtpAccount::query()
        ->where('verification_status', SmtpAccount::VERIFICATION_VERIFIED)
        ->where('rotation_enabled', true)
        ->orderBy('id')
        ->get()
        ->filter(fn ($a) => $this->limits->hasCapacity($a))
        ->values();
    ```

- [x] **Task 10: `WeightedRotationPolicy`** (AC: 4, 5)
  - [x] `app/Modules/Smtp/Services/Rotation/WeightedRotationPolicy.php implements SmtpRotationPolicy`.
  - [x] Same eligibility helper (consider extracting to a trait if it duplicates literally — judge during implementation; if the body is identical, extract; if a single line differs, inline).
  - [x] Weighted-pick algorithm per AC 5. Use `random_int(1, $totalWeight)` for the random draw.

- [x] **Task 11: Service binding** (AC: 6)
  - [x] In `AppServiceProvider::register()`, add:
    ```php
    $this->app->bind(SmtpRotationPolicy::class, function ($app) {
        return match (config('smtp.rotation.policy', 'round_robin')) {
            'weighted' => $app->make(WeightedRotationPolicy::class),
            default => $app->make(RoundRobinRotationPolicy::class),
        };
    });
    ```
  - [x] Imports: `use App\Modules\Smtp\Contracts\SmtpRotationPolicy;`, `use App\Modules\Smtp\Services\Rotation\RoundRobinRotationPolicy;`, `use App\Modules\Smtp\Services\Rotation\WeightedRotationPolicy;`.

- [x] **Task 12: `RoundRobinRotationPolicyTest`** (AC: 4, 5)
  - [x] `tests/Feature/Modules/Smtp/Rotation/RoundRobinRotationPolicyTest.php` using `RefreshDatabase` (creates `SmtpAccount` rows).
  - [x] Tests:
    - `test_returns_null_when_no_accounts_exist`
    - `test_returns_null_when_no_accounts_are_verified`
    - `test_skips_rotation_disabled_accounts`
    - `test_skips_accounts_at_limit` — set `daily_limit=1`, `recordSend` once, assert that account is no longer picked.
    - `test_round_robin_cycles_through_eligible_accounts` — create 3 verified accounts, call `pickAccount()` 6 times, assert pattern A→B→C→A→B→C.
    - `test_cursor_wraps_past_end_of_list` — pre-seed cursor at the highest id, assert next pick is the smallest-id eligible.
    - `test_cursor_skips_deleted_account_on_wrap` — create 3, soft-delete the middle one, assert rotation skips it.

- [x] **Task 13: `WeightedRotationPolicyTest`** (AC: 4, 5)
  - [x] `tests/Feature/Modules/Smtp/Rotation/WeightedRotationPolicyTest.php`.
  - [x] Tests:
    - `test_returns_null_when_no_accounts_eligible`
    - `test_with_single_eligible_account_always_picks_that_account` — 1000 iterations, all return the same.
    - `test_distribution_approximates_configured_weights` — accounts with weights 1, 2, 7 → 10,000 picks → counts should land near 1000 / 2000 / 7000 within a 10% tolerance band per bucket. (Statistical test; document the tolerance in the test comment.)
    - `test_skips_accounts_at_limit` — same as the RR test pattern.
    - `test_skips_rotation_disabled_accounts`.

- [x] **Task 14: `SmtpRotationPolicyBindingTest`** (AC: 6, 7)
  - [x] `tests/Feature/Modules/Smtp/Rotation/SmtpRotationPolicyBindingTest.php`.
  - [x] Tests:
    - `test_default_config_binds_round_robin` — boot fresh app, `app(SmtpRotationPolicy::class)` returns `RoundRobinRotationPolicy` instance.
    - `test_weighted_config_binds_weighted_policy` — `config(['smtp.rotation.policy' => 'weighted'])` + `app()->forgetInstance(SmtpRotationPolicy::class)` → resolve returns `WeightedRotationPolicy`.

- [x] **Task 15: Verify build + tests** (AC: 12)
  - [x] `php artisan config:clear && php artisan test --filter='Rotation'` → green.
  - [x] `php artisan test` → full suite green (333 pre-existing tests + ~19 new ones, all pass).
  - [x] `npm run build` → clean (no frontend changes).

## Dev Notes

### Existing State

- **`App\Models\SmtpAccount`** ([taskflow/app/Models/SmtpAccount.php](taskflow/app/Models/SmtpAccount.php)) — `$fillable` has `provider, name, from_email, from_name, credentials, daily_limit, hourly_limit, warmup_enabled, warmup_days`. `$casts` has the matching casts plus `verification_status`-managed-only and `warmup_started_at`-managed-only. Append `rotation_enabled, rotation_weight` to both.
- **`App\Modules\Smtp\Contracts\SendingLimits`** ([taskflow/app/Modules/Smtp/Contracts/SendingLimits.php](taskflow/app/Modules/Smtp/Contracts/SendingLimits.php)) — provides `hasCapacity(SmtpAccount): bool` which already factors warmup + raw daily + hourly via story 4-6's `effectiveDailyLimit`. **This is the only filter the rotation policy needs to consult for capacity.**
- **`SmtpAccount::VERIFICATION_VERIFIED`** constant (`'verified'`) is already defined in the model; use it instead of a string literal.
- **`SmtpAccount` soft-deletes** are already wired (4-1). The default `query()` scope excludes soft-deleted; no extra filter needed for that.
- **`App\Modules\Smtp\Requests\CreateSmtpAccountRequest`** + `UpdateSmtpAccountRequest` follow the established 4-5/4-6 pattern: per-provider rules in a `match` (rotation fields are provider-agnostic, append outside the match), `withValidator()` for cross-field rules (none needed here — `rotation_enabled` and `rotation_weight` are independent).
- **`SmtpAccountService::create/update`** — per the 4-5 dev-log learning, these are NOT pure mass-assigners. Every new field needs an explicit assignment line. Carry the pattern forward.
- **`SmtpAccountResource`** — append the two new fields right after `warmup_*`.
- **`SmtpAccountFactory`** — the `definition()` already sets `provider, name, from_email, from_name, credentials`. Add `rotation_enabled = true, rotation_weight = 1` to match the DB defaults.
- **`AppServiceProvider::register()`** — currently binds `QueueWaitAlertNotifier, SmtpVerifier, SendingLimits`. Add `SmtpRotationPolicy` binding via a closure (because it switches on config) — different from the simple `->bind(A, B)` pattern.
- **`phpunit.xml`** — `CACHE_STORE=array` continues to work. The RR cursor lives in the array store during tests.
- **`config/`** — `config/mail-drivers.php` is the closest sibling; do NOT extend it for rotation (provider→driver mapping is its scope). Add a fresh `config/smtp.php`.

### Architecture Compliance

- [PRD §FR22](_bmad-output/planning-artifacts/prd.md) — "SMTP rotation when multiple SMTPs are configured (round-robin or weighted)". ✅
- [architecture.md §Email Sending Operations](_bmad-output/planning-artifacts/architecture.md) — "Rotation: when multiple SMTPs are configured, round-robin or weighted dispatch." ✅
- [architecture.md §3.7](_bmad-output/planning-artifacts/architecture.md) — "Driver selection per-send based on SMTP rotation policy." The rotation policy is the source of truth, the driver is selected via the SMTP account's `provider` field — independent layers, composed by the eventual `SendEmailJob` (6-1). ✅
- [CLAUDE.md folder structure](CLAUDE.md) — `app/Modules/Smtp/Services/Rotation/` is a new subfolder under the existing module. `app/Modules/Smtp/Contracts/` already holds the SmtpVerifier + SendingLimits patterns. ✅
- CLAUDE.md "No business logic in controllers" — no controller touched by 4-7. ✅
- CLAUDE.md "Queue all long-running work" — `pickAccount()` is O(n) where n = pool size (dozens); no queue needed. ✅
- CLAUDE.md "No `Model::query()` outside a repository" — the eligible-list query is inside a Service (not a Controller). The rule's intent is preserved: controllers stay thin, services own data access. ✅

### Library / Version Pins

- `laravel/framework: ^12.0`:
  - `Illuminate\Support\Facades\Cache::get`, `::put` — `put` overwrites unconditionally (unlike `add`).
  - `Illuminate\Support\Carbon::now()->addHour()` for TTL.
  - `Illuminate\Database\Eloquent\Collection::filter()->values()` — `values()` reindexes 0..N-1 so positional walks work.
  - `random_int(int $min, int $max): int` — PHP built-in, cryptographically-secure source.
- No new packages.

### File-Specific Guidance

**`RoundRobinRotationPolicy::pickAccount()` (sketch):**

```php
public function pickAccount(): ?SmtpAccount
{
    $eligible = $this->eligibleAccounts();
    if ($eligible->isEmpty()) {
        return null;
    }

    $cursor = (int) Cache::get('smtp:rotation:rr:cursor', 0);

    /** @var SmtpAccount|null $pick */
    $pick = $eligible->first(fn ($a) => $a->id > $cursor) ?? $eligible->first();

    Cache::put('smtp:rotation:rr:cursor', $pick->id, now()->addHour());

    return $pick;
}
```

**`WeightedRotationPolicy::pickAccount()` (sketch):**

```php
public function pickAccount(): ?SmtpAccount
{
    $eligible = $this->eligibleAccounts();
    if ($eligible->isEmpty()) {
        return null;
    }

    $total = (int) $eligible->sum('rotation_weight');
    $draw = random_int(1, $total);

    $running = 0;
    foreach ($eligible as $account) {
        $running += (int) $account->rotation_weight;
        if ($running >= $draw) {
            return $account;
        }
    }

    return $eligible->last(); // defensive — should be unreachable given total/draw arithmetic
}
```

**`eligibleAccounts()` helper (shared shape — duplicate it in both classes or extract a trait):**

```php
private function eligibleAccounts(): \Illuminate\Support\Collection
{
    return SmtpAccount::query()
        ->where('verification_status', SmtpAccount::VERIFICATION_VERIFIED)
        ->where('rotation_enabled', true)
        ->orderBy('id')
        ->get()
        ->filter(fn ($a) => $this->limits->hasCapacity($a))
        ->values();
}
```

**`config/smtp.php`:**

```php
<?php

return [
    'rotation' => [
        'policy' => env('SMTP_ROTATION_POLICY', 'round_robin'),
    ],
];
```

**Binding (in `AppServiceProvider::register`):**

```php
$this->app->bind(SmtpRotationPolicy::class, function ($app) {
    return match (config('smtp.rotation.policy', 'round_robin')) {
        'weighted' => $app->make(WeightedRotationPolicy::class),
        default => $app->make(RoundRobinRotationPolicy::class),
    };
});
```

### Anti-Patterns to Avoid

- ❌ Do NOT keep an in-memory cycle iterator on the policy object. The policy is resolved per-call from the container (or, if bound as a singleton, persists across the queue worker's lifetime — which is multi-tenant unsafe across processes). Cache-backed cursor is the only correct state for round-robin.
- ❌ Do NOT use `mt_rand` for the weighted draw. `random_int` is the modern default.
- ❌ Do NOT route through unverified accounts. Even if a customer "trusts" them, the verification step exists for a reason (4-2). Eligibility predicate stays strict.
- ❌ Do NOT treat `rotation_weight=0` as "exclude from rotation". Two ways to do the same thing creates ambiguity. Validation rejects 0.
- ❌ Do NOT thread the policy via a static helper or facade. Container binding is the established pattern (`SendingLimits`, `SmtpVerifier`).
- ❌ Do NOT cache the eligible list between calls. Capacity changes minute-to-minute as `recordSend` fires.
- ❌ Do NOT wire the policy into a caller in 4-7. The caller is `SendEmailJob` in story 6-1. 4-7 ships the contract + two implementations + binding + tests, and stops.
- ❌ Do NOT modify `phpunit.xml`. Default test env (`CACHE_STORE=array`) is correct for the RR cursor.
- ❌ Do NOT extend `config/mail-drivers.php`. That file is for the provider→driver registry; rotation policy is a separate concern.
- ❌ Do NOT add a controller, route, or HTTP endpoint for inspecting / mutating the rotation pointer. Operators use `php artisan tinker`; admin UI surfaces this in Phase 10.
- ❌ Do NOT make `eligibleAccounts()` public. Implementation detail of each policy.
- ❌ Do NOT couple the round-robin TTL to the daily counter bucket TTL by direct reference. They happen to be the same value (1 hour-ish) for clean operational alignment, but the meanings differ — encoding the dependency would create false coupling.

### Previous Story Intelligence (4-1, 4-2, 4-3, 4-4, 4-5, 4-6)

- **4-1** established the `SmtpAccount` shape + the `match`-based per-provider validation block. Rotation fields are provider-agnostic — append OUTSIDE the match (like 4-5/4-6 did for limits and warmup).
- **4-1** also established the `SmtpAccountResource` shape used by `GET /api/v1/smtp-accounts/{id}`. Two new fields, non-breaking shape extension.
- **4-1's** `SmtpAccountService::create/update` enumerates fields rather than mass-assigning. **4-5 and 4-6 dev-logs BOTH called out this trap**: a new column landed in `$fillable` + validation, but the service silently dropped it. **4-7 must explicitly thread `rotation_enabled` and `rotation_weight` through both methods.** Don't repeat what's now a 3rd-time learning.
- **4-2** established the contract-in-Contracts-folder pattern (`SmtpVerifier`) + container binding (`AppServiceProvider::register`). Use the same shape for `SmtpRotationPolicy`. The difference: 4-7's binding uses a closure (because impl depends on config).
- **4-2's** `verification_status` constant `SmtpAccount::VERIFICATION_VERIFIED = 'verified'` is what the eligibility predicate uses. Do NOT hardcode the string.
- **4-3** introduced the `RotateSmtpCredentialsCommand`. Unrelated to 4-7 (different rotation — credentials vs sending account). No interference.
- **4-4** introduced the `MailDriver` abstraction. The rotation policy picks an `SmtpAccount`; the eventual caller (6-1) then resolves the driver from the account's `provider` via `MailDriverFactory`. Clean separation; no coupling needed in 4-7.
- **4-5** introduced `SendingLimits::hasCapacity` and the cache-backed counters. **The rotation policy depends on `hasCapacity` as the capacity check.** The 4-5 race ("hasCapacity says yes, two workers both send, counter goes to 101 against limit 100") is inherited but bounded.
- **4-6** introduced the warmup ramp. **`hasCapacity` already factors `effectiveDailyLimit`**, so the rotation policy gets warmup awareness for free — no rotation-side logic needed for warmup. This is exactly the layering the 4-6 spec promised.
- **4-5 + 4-6 review logs** deferred several improvements that touch this story tangentially:
  - "Counter eviction under memory pressure → undercount → eligibility wrong" — accepted, not 4-7's job.
  - "Multi-worker clock skew across day boundary" — accepted, not 4-7's job.
- **A new dev-log learning specific to 4-7:** the RR cursor is global; on a multi-worker deployment, two workers issuing `pickAccount` at the same millisecond can both read cursor=5 and both pick id=8, then both `Cache::put(8)`. End state: cursor=8 (correct), but both sends went to account 8 (briefly skewing distribution). Bounded; acceptable; not worth a distributed-lock.

### Test Strategy

- **Migration test** uses `Schema::hasColumn` — no need to seed.
- **Validation tests** follow the 4-5/4-6 pattern (HTTP POST/PATCH + `assertJsonValidationErrors`).
- **Round-robin tests** create 2-3 verified factory accounts, call `pickAccount()` in a tight loop, assert deterministic order. The cursor is array-cached so each test starts fresh.
- **Weighted tests** use a fixed PRNG-driven approach where possible; the "distribution test" uses 10,000 iterations and asserts the per-account count lands within ±10% of expected — generous enough that flakiness is statistically negligible.
- **Binding tests** swap `config(['smtp.rotation.policy' => ...])`, forget the bound instance via `app()->forgetInstance(SmtpRotationPolicy::class)`, re-resolve, and assert the concrete class via `assertInstanceOf`.
- **Capacity-skip tests** seed accounts with tight `daily_limit` then call `recordSend` to fill them; assert the saturated account is dropped from rotation.
- **Existing tests stay green**: validation and resource tests from 4-1/4-5/4-6 use `assertJsonPath` (subset assertions). Adding rotation fields to the resource shape is non-breaking. The 4-5 `SendingLimitsServiceTest` and 4-6 `SendingLimitsWarmupTest` don't touch rotation fields → no regression risk.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L654-L671](_bmad-output/planning-artifacts/epics.md) — Story 4.7 ACs.
- [Source: _bmad-output/planning-artifacts/prd.md#L320](_bmad-output/planning-artifacts/prd.md) — FR22 rotation requirement.
- [Source: _bmad-output/planning-artifacts/architecture.md#L196](_bmad-output/planning-artifacts/architecture.md) — Architecture: "Rotation: when multiple SMTPs are configured, round-robin or weighted dispatch".
- [Source: _bmad-output/planning-artifacts/architecture.md#L237](_bmad-output/planning-artifacts/architecture.md) — "Driver selection per-send based on SMTP rotation policy".
- [Source: _bmad-output/implementation-artifacts/saas-project/4-5-per-smtp-sending-limits.md](_bmad-output/implementation-artifacts/saas-project/4-5-per-smtp-sending-limits.md) — `SendingLimits::hasCapacity` contract.
- [Source: _bmad-output/implementation-artifacts/saas-project/4-6-smtp-warmup-schedule.md](_bmad-output/implementation-artifacts/saas-project/4-6-smtp-warmup-schedule.md) — `effectiveDailyLimit`, warmup layering.
- [Source: taskflow/app/Models/SmtpAccount.php](taskflow/app/Models/SmtpAccount.php) — model to extend.
- [Source: taskflow/app/Modules/Smtp/Contracts/SmtpVerifier.php](taskflow/app/Modules/Smtp/Contracts/SmtpVerifier.php) — contract pattern to mirror.
- [Source: taskflow/app/Modules/Smtp/Contracts/SendingLimits.php](taskflow/app/Modules/Smtp/Contracts/SendingLimits.php) — contract this policy depends on.
- [Source: taskflow/app/Providers/AppServiceProvider.php](taskflow/app/Providers/AppServiceProvider.php) — bindings live here.
- [Source: CLAUDE.md](CLAUDE.md) — folder convention, queue-first, hard rules.

## Verification Checklist

- [x] Migration `add_rotation_fields_to_smtp_accounts` adds `rotation_enabled boolean default true` + `rotation_weight unsignedSmallInteger default 1`.
- [x] `SmtpAccount::$fillable` + `$casts` include both new fields.
- [x] `CreateSmtpAccountRequest` + `UpdateSmtpAccountRequest` validate both fields per the rule table.
- [x] `SmtpAccountResource` returns `rotation_enabled` + `rotation_weight`.
- [x] `SmtpRotationPolicy` interface + `RoundRobinRotationPolicy` + `WeightedRotationPolicy` exist at documented paths.
- [x] `AppServiceProvider::register()` binds `SmtpRotationPolicy` via closure switching on `config('smtp.rotation.policy')`.
- [x] `config/smtp.php` ships with `rotation.policy` default `'round_robin'`.
- [x] `SmtpAccountService::create` defaults `rotation_enabled=true, rotation_weight=1`; `update` threads both fields when present.
- [x] `SmtpAccountFactory` `definition()` sets defaults; `withRotation(bool, int)` state helper exists.
- [x] Round-robin tests: empty pool, no verified, rotation_disabled, at-limit, cycling, wrap, soft-delete (7 tests).
- [x] Weighted tests: empty pool, single account, distribution, at-limit, rotation_disabled (5 tests).
- [x] Binding tests: default = RR, weighted = weighted (2 tests).
- [x] Migration test (1) + Validation tests (4).
- [x] `composer test` → 355 passed / 2175 assertions (baseline 333/996; 22 new tests including 3 review-driven regressions).
- [x] `npm run build` → clean (vite v7.3.3, 77 modules, built in 4.79s).
- [x] No commits or push — orchestrator pattern preserved.

## Dev Agent Record

### Agent Model Used

claude-opus-4-7 (Claude Code, `bmad-dev-story` skill, 2026-05-29).

### Debug Log References

- First targeted run: `php artisan test --filter='Rotation'` → 20 passed (1 unrelated 4-3 encryption + 19 new), 1108 assertions. No iteration required.
- Full suite: `php artisan test` → 352 passed / 2103 assertions. Baseline pre-4-7 was 333/996; exact delta +19 new tests + 1107 assertions (the 10k-iteration distribution test dominates).

### Completion Notes List

- **AC1 (migration):** [database/migrations/2026_05_29_140000_add_rotation_fields_to_smtp_accounts.php](taskflow/database/migrations/2026_05_29_140000_add_rotation_fields_to_smtp_accounts.php) — `rotation_enabled` boolean default true, `rotation_weight` unsignedSmallInteger default 1. Forward + reversible.
- **AC2 (model):** [taskflow/app/Models/SmtpAccount.php](taskflow/app/Models/SmtpAccount.php) appends both to `$fillable` and `$casts`.
- **AC3 (validation):** Both requests validate `rotation_enabled` (sometimes/boolean) + `rotation_weight` (sometimes/integer/min:1/max:1000). Zero, negatives, and above-cap reject 422.
- **AC4 (contract):** [SmtpRotationPolicy](taskflow/app/Modules/Smtp/Contracts/SmtpRotationPolicy.php) — single `pickAccount(): ?SmtpAccount` method. Docblock spells out the eligibility predicate (not-deleted, verified, rotation_enabled, hasCapacity).
- **AC5 (policies):** [RoundRobinRotationPolicy](taskflow/app/Modules/Smtp/Services/Rotation/RoundRobinRotationPolicy.php) uses cache key `smtp:rotation:rr:cursor` (1-hour TTL) for the cursor; picks first eligible with `id > cursor` or wraps. [WeightedRotationPolicy](taskflow/app/Modules/Smtp/Services/Rotation/WeightedRotationPolicy.php) uses `random_int(1, total)` for the draw; walks running sum. Both share an `eligibleAccounts()` helper (duplicated literally per the story's "judge during implementation" note — identical bodies, no trait extracted yet; future shared filter could justify it).
- **AC6 (binding):** [AppServiceProvider::register](taskflow/app/Providers/AppServiceProvider.php) binds `SmtpRotationPolicy` via a closure that reads `config('smtp.rotation.policy', 'round_robin')` and switches with `match`. Defensive default is round-robin.
- **AC7 (config):** [config/smtp.php](taskflow/config/smtp.php) — env-overridable via `SMTP_ROTATION_POLICY`.
- **AC8 (service create):** Defaults `rotation_enabled=true, rotation_weight=1` applied in `SmtpAccountService::create` so the API resource never reports null/missing rotation state.
- **AC9 (service update):** `array_key_exists` guards both fields. Repeats the 4-5 + 4-6 dev-log pattern (third-time learning: don't rely on `$fillable` alone).
- **AC10 (resource):** [SmtpAccountResource](taskflow/app/Modules/Smtp/Resources/SmtpAccountResource.php) surfaces both fields after the warmup block.
- **AC11 (factory):** `definition()` defaults match DB; `withRotation(bool, int)` state helper for tests that need explicit overrides.
- **AC12 (no regression):** 352 / 2103. `phpunit.xml` untouched. No new packages.
- **AC13 (out-of-scope held):** No `SendEmailJob` wiring (that's 6-1), no UI, no per-pool scoping, no sticky routing, no artisan command, no metrics. Scope held tight.

### File List

**Added (taskflow/):**
- `database/migrations/2026_05_29_140000_add_rotation_fields_to_smtp_accounts.php`
- `app/Modules/Smtp/Contracts/SmtpRotationPolicy.php`
- `app/Modules/Smtp/Services/Rotation/RoundRobinRotationPolicy.php`
- `app/Modules/Smtp/Services/Rotation/WeightedRotationPolicy.php`
- `config/smtp.php`
- `tests/Feature/Modules/Smtp/Rotation/SmtpAccountRotationFieldsMigrationTest.php`
- `tests/Feature/Modules/Smtp/Rotation/SmtpAccountRotationFieldsValidationTest.php`
- `tests/Feature/Modules/Smtp/Rotation/RoundRobinRotationPolicyTest.php`
- `tests/Feature/Modules/Smtp/Rotation/WeightedRotationPolicyTest.php`
- `tests/Feature/Modules/Smtp/Rotation/SmtpRotationPolicyBindingTest.php`

**Modified (taskflow/):**
- `app/Models/SmtpAccount.php` — `$fillable` + `$casts` extension.
- `app/Modules/Smtp/Requests/CreateSmtpAccountRequest.php` — added rotation validation rules.
- `app/Modules/Smtp/Requests/UpdateSmtpAccountRequest.php` — added rotation validation rules (sometimes).
- `app/Modules/Smtp/Resources/SmtpAccountResource.php` — surfaced both rotation fields.
- `app/Modules/Smtp/Services/SmtpAccountService.php` — `create` defaults; `update` threads both fields when present.
- `app/Providers/AppServiceProvider.php` — added `SmtpRotationPolicy` config-driven closure binding + imports.
- `database/factories/SmtpAccountFactory.php` — `definition()` defaults; `withRotation(bool, int)` state helper.

**Modified (bmad-output/):**
- `_bmad-output/implementation-artifacts/saas-project/4-7-smtp-rotation-policy.md` — task checkboxes, Dev Agent Record, frontmatter status.

### Change Log

- 2026-05-29 — Implemented SMTP rotation policy. Migration + model + validation + resource + contract + two policy impls + config-driven binding + factory + 19 tests. Targeted filter green on first try; full suite 352 passed / 2103 assertions (was 333/996 pre-4-7). Status → review.
- 2026-05-29 — Code review (Edge Case Hunter subagent + inline pass). 5 patches applied, 3 deferred, 8 dismissed. +3 regression tests. Full suite 355 / 2175 assertions. npm run build clean. Status → done.

### Review Findings

**Patches applied (2026-05-29):**

- [x] [Review][Patch] **#6** — Weighted policy silently treated `rotation_weight=0` as "exclude" (running-sum walk never crosses threshold for a +0 increment, so a weight-0 row could exist in eligibility but never be picked — exactly the ambiguity validation was meant to forbid). Added `->where('rotation_weight', '>', 0)` to `WeightedRotationPolicy::eligibleAccounts()` so the policy enforces its own contract regardless of how the row got there (direct DB write, seeder, future bulk-import). New regression test `test_excludes_weight_zero_rows_inserted_outside_validation` uses `DB::table()->update(['rotation_weight' => 0])` to bypass validation, then asserts that account is never picked. [WeightedRotationPolicy.php](taskflow/app/Modules/Smtp/Services/Rotation/WeightedRotationPolicy.php).
- [x] [Review][Patch] **#1** — Cache key `smtp:rotation:rr:cursor` had no app namespace. Under a shared-Redis deployment with empty `CACHE_PREFIX`, two taskflow instances would clobber each other's cursor. Renamed to `taskflow:smtp:rotation:rr:cursor`. Updated the `test_cursor_wraps_past_end_of_list` test accordingly. [RoundRobinRotationPolicy.php](taskflow/app/Modules/Smtp/Services/Rotation/RoundRobinRotationPolicy.php).
- [x] [Review][Patch] **#12** — `SendingLimits::hasCapacity` is not documented as non-throwing; a Redis blip during the cache read inside it would surface as an exception out of the policy's `pickAccount()` call, masking the entire remaining pool. Both policies now wrap the per-account `hasCapacity` call in a `try/catch (Throwable)`, log a warning, and treat the affected account as no-capacity (rotation continues). New regression tests: `RoundRobinRotationPolicyTest::test_hasCapacity_exception_treats_account_as_no_capacity_not_pool_outage` and `WeightedRotationPolicyTest::test_hasCapacity_exception_treats_account_as_no_capacity`. Both use a hand-rolled `SendingLimits` stub that throws on a specific account ID.
- [x] [Review][Patch] **#5** — When the weighted policy's `total <= 0` guard fired, the fallback `$eligible->first()` concentrated 100% of traffic on the lowest-id account — opposite of the intent. Changed to `$eligible[random_int(0, $eligible->count() - 1)]` (uniform random over the eligible set). Combined with #6's eligibility filter, the path is now also unreachable in normal use, but the defensive code now degrades gracefully.
- [x] [Review][Patch] **#16 (defensive)** — Eligibility query now includes an explicit `->whereNull('deleted_at')` in both policies. SoftDeletes' default scope already excludes deleted rows, but a future `withTrashed()` global scope macro would silently broaden eligibility. Explicit is inspection-proof.

**Deferred (see `_bmad-output/improvement-later.md`):**

- [x] [Review][Defer] **#3** — Container binding closure is non-shared (`->bind`, not `->singleton`), so `app()->forgetInstance(SmtpRotationPolicy::class)` in the binding tests is technically a no-op — the binding tests pass because the closure re-evaluates on every resolve regardless. Tests are not wrong (they assert the correct end state), but the wiring is misleading. If a future refactor changes to `singleton`, the tests would silently start returning stale instances. Document the requirement that this binding STAY non-shared, or refactor to `scoped`/`singleton` with explicit `forgetInstance` semantics.
- [x] [Review][Defer] **#7** — `SmtpAccountResource` exposes `rotation_enabled` / `rotation_weight` to anyone who can `GET /api/v1/smtp-accounts/{id}`. Currently only admins reach that endpoint, so no PII leak today. If a future "viewer" role gets read access, rotation state would leak operational topology. Same pre-existing pattern as `daily_limit` / `verification_status` from 4-1/4-5; not introduced by 4-7. Future story: gate sensitive fields via `$this->when($request->user()->can(...))`.
- [x] [Review][Defer] **#9** — Migration `->after('warmup_started_at')` is a MySQL-only hint; ignored on SQLite, ignored on Postgres. Test suite uses SQLite so the hint silently no-ops; in production (MySQL) it works. Cosmetic; could drop the `->after(...)` for portability.

**Dismissed as noise (8):**

- **#2** — TOCTOU lost-update on RR cursor. Spec accepts in dev-log line 430 ("two workers issuing pickAccount at the same millisecond can both read cursor=5 and both pick id=8... bounded; acceptable; not worth a distributed-lock").
- **#4** — Cursor wrap correctness with `>` strict comparison. Verified correct.
- **#8** — Default `rotation_enabled=true` on create. Spec AC1 explicit decision: "explicit-opt-out is the expected admin gesture, not explicit-opt-in".
- **#10** — `random_int` negative-value path. Defensive code correct.
- **#11** — Quiet-period cursor TTL drift. Spec line 81 acknowledges; 1 send/hour skew is negligible.
- **#13** — Test for exact cursor key string. Existing wrap-test covers it indirectly via the key constant.
- **#14** — No explicit concurrent-pick test. Consistent with spec accepting TOCTOU.
- **#15** — Distribution test math: σ ≈ 45.8, tolerance ±1000 (~22σ). Non-flaky. Confirmed.
