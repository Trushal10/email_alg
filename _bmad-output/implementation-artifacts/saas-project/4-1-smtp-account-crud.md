---
story_id: 4-1
epic_id: 4
title: SMTP Account CRUD
status: done
created: 2026-05-29
implementation_target: taskflow/
fr_refs: [FR16, FR17, FR19]
nfr_refs: [NFR6]
---

# Story 4.1: SMTP Account CRUD

**Epic:** 4 — SMTP Management
**Phase:** 4 (MVP)

## User Story

As an **Admin**,
I want **to create, list, show, edit, and (soft-)delete SMTP accounts via the admin API**,
so that **I can configure where the platform sends email from across multiple providers**. _(FR16, FR17, FR19, NFR6)_

## Acceptance Criteria

1. **Create.** `POST /api/v1/smtp-accounts` (Admin only) accepts `provider` (one of `ses`/`sendgrid`/`mailgun`/`brevo`/`custom`), `name`, `from_email`, `from_name`, and a provider-specific `credentials` object. On success: 201 with `{data: SmtpAccountResource}` (no credentials in response). Validation errors: 422 with field details.
2. **Encryption at rest.** The `credentials` JSON column on `smtp_accounts` is stored ciphertext via Laravel's `encrypted` cast. A test verifies that `DB::table('smtp_accounts')->where('id', $id)->value('credentials')` returns ciphertext that does not contain any plaintext credential string (e.g. the SendGrid API key passed in).
3. **List.** `GET /api/v1/smtp-accounts` (Admin only) returns a paginated list of SMTP accounts. Soft-deleted rows are NOT included. Credentials are NOT included in the response shape.
4. **Show.** `GET /api/v1/smtp-accounts/{smtpAccount}` (Admin only) returns the row. 404 on missing or soft-deleted id. Credentials NOT included.
5. **Update.** `PATCH /api/v1/smtp-accounts/{smtpAccount}` (Admin only) accepts any subset of `name`, `from_email`, `from_name`, `credentials`. The `provider` is **immutable** (returns 422 if present in the body with a non-matching value). When `credentials` is supplied, it is re-validated against the provider's schema and replaces the prior ciphertext atomically.
6. **Soft delete + in-use guard.** `DELETE /api/v1/smtp-accounts/{smtpAccount}` (Admin only) soft-deletes the row and returns 204. If the account is "in use" — currently defined as: any *scheduled* campaign references it — return 409 with `{errors: [{code: 'smtp_in_use', message: ...}]}`. **Note:** Campaigns ship in Epic 9 and don't exist yet; the guard is implemented as a single-method extension point that today returns `false` (nothing in use), with a clear TODO for Epic 9 to plug in.
7. **Verification status default.** New accounts have `verification_status = 'pending'`. The actual test-email-send flow that flips this to `verified` / `failed` is **story 4.2**; this story only persists the column with its default.
8. **Auth gates.** Staff → 403 on all five endpoints. Guest → 401 on all five.
9. **No regression.** `composer test` stays green. `phpunit.xml` unchanged. New tests live under `tests/Feature/Api/Admin/SmtpAccount/`.

## Scope Decisions

- **Single `credentials` JSON column** with `encrypted` cast, not per-provider columns. Five providers × ~3 fields = 15 columns of mostly-NULL is wasteful and brittle. JSON keeps the table compact and the validator branches by provider. The `encrypted` cast on a JSON column encrypts the whole serialized payload (Laravel's `EncryptedCast` handles arrays via JSON encode/decode under the hood).
- **CRUD includes List + Show**, not just Create/Update/Delete. The epic's AC text only spells out Create/Update/Delete, but a usable admin UI demands listing them and reading one back. Scope creep risk is low — both endpoints reuse the same Resource + middleware + tests.
- **No suspended/active/disabled state field in this story.** The Mail-driver work (story 4.4) and rotation policy (story 4.7) decide whether a non-verified or unhealthy account is in or out of rotation. Adding an `is_active` flag now would invite premature UX assumptions.
- **`provider` is immutable.** Changing provider after creation invalidates the entire `credentials` shape and risks silently mis-routing sends. Treat it as identity — if Admin wants a different provider, create a new row and soft-delete the old.
- **Show/Update/Delete use route-model binding (`{smtpAccount}`)** following the lead-page precedent in `routes/api.php`.
- **In-use guard is a service hook, not a controller branch.** `SmtpAccountService::isInUse(SmtpAccount $a): bool` returns `false` today. Epic 9 wires `Campaign::scheduled()->where('smtp_account_id', $a->id)->exists()` into it. Story 4.1 ships the contract; 9 ships the wiring.
- **Provider-specific credential validation lives in the FormRequest** via a `validateProviderCredentials(string $provider, array $credentials): array` static method on `CreateSmtpAccountRequest`. `UpdateSmtpAccountRequest` reuses it. This keeps the per-provider schemas in one place (story 4.4 will move them to the MailDriver factory).
- **Module location: new `app/Modules/Smtp/`.** Matches architecture §3.6 and the precedent set by `Modules/Operations` (story 3-2) and `Modules/Leads`.
- **Credentials are never returned in any response.** Not in the Resource, not in the show endpoint, not in the list endpoint. The frontend gets `verification_status` instead.

## Provider Credential Schemas

| Provider | Required `credentials.*` keys |
|---|---|
| `ses` | `aws_access_key_id` (string), `aws_secret_access_key` (string), `region` (string, e.g. `us-east-1`) |
| `sendgrid` | `api_key` (string) |
| `mailgun` | `api_key` (string), `domain` (string), `region` (string, `us` or `eu`) |
| `brevo` | `api_key` (string) |
| `custom` | `host` (string), `port` (int 1-65535), `encryption` (string, `tls`/`ssl`/`null`), `username` (string), `password` (string) |

Unknown keys are rejected (strict validation).

## Files to Add / Modify

```
taskflow/
├── app/
│   ├── Models/
│   │   └── SmtpAccount.php                                       # ADD: model + SoftDeletes + encrypted cast
│   └── Modules/Smtp/
│       ├── Controllers/Api/
│       │   ├── CreateSmtpAccountController.php                   # ADD
│       │   ├── ListSmtpAccountsController.php                    # ADD
│       │   ├── ShowSmtpAccountController.php                     # ADD
│       │   ├── UpdateSmtpAccountController.php                   # ADD
│       │   └── DeleteSmtpAccountController.php                   # ADD
│       ├── Requests/
│       │   ├── CreateSmtpAccountRequest.php                      # ADD (incl. provider credential schemas)
│       │   └── UpdateSmtpAccountRequest.php                      # ADD
│       ├── Resources/
│       │   └── SmtpAccountResource.php                           # ADD (NO credentials field)
│       ├── Services/
│       │   └── SmtpAccountService.php                            # ADD (create/update/delete + isInUse hook)
│       └── Exceptions/
│           └── SmtpAccountInUseException.php                     # ADD
├── database/migrations/
│   └── 2026_05_29_040000_create_smtp_accounts_table.php          # ADD
├── database/factories/
│   └── SmtpAccountFactory.php                                    # ADD (for tests)
├── routes/
│   └── api.php                                                   # MODIFY: add 5 smtp-accounts routes under admin
└── tests/Feature/Api/Admin/SmtpAccount/
    ├── CreateSmtpAccountTest.php                                 # ADD
    ├── ListSmtpAccountsTest.php                                  # ADD
    ├── ShowSmtpAccountTest.php                                   # ADD
    ├── UpdateSmtpAccountTest.php                                 # ADD
    └── DeleteSmtpAccountTest.php                                 # ADD
```

No new packages. No frontend changes.

## `smtp_accounts` Schema

```php
Schema::create('smtp_accounts', function (Blueprint $table) {
    $table->id();
    $table->string('provider'); // ses|sendgrid|mailgun|brevo|custom
    $table->string('name');
    $table->string('from_email');
    $table->string('from_name');
    $table->longText('credentials');           // encrypted JSON via cast
    $table->string('verification_status')->default('pending'); // pending|verified|failed
    $table->text('verification_error')->nullable();           // populated by story 4.2
    $table->timestamps();
    $table->softDeletes();

    $table->index(['provider']);
    $table->index(['verification_status']);
});
```

## Tasks / Subtasks

- [x] **Task 1: Migration + model + factory** (AC: 2, 3, 4, 5, 6, 7)
  - [x] Create `2026_05_29_040000_create_smtp_accounts_table.php` with the schema above. Down drops the table.
  - [x] Create `app/Models/SmtpAccount.php` extending `Model`, using `SoftDeletes`, with `protected $fillable = ['provider', 'name', 'from_email', 'from_name', 'credentials', 'verification_status', 'verification_error']`, `protected $casts = ['credentials' => 'encrypted:array']`, and `protected $hidden = ['credentials']`.
  - [x] Create `database/factories/SmtpAccountFactory.php` returning a minimal SendGrid row by default.

- [x] **Task 2: Provider credential validation** (AC: 1, 5)
  - [x] In `CreateSmtpAccountRequest::rules()`: `provider` in the 5 enum values, `name` string max 255, `from_email` email max 255, `from_name` string max 255, `credentials` required array. Then per-provider rules added dynamically per `request('provider')`.
  - [x] Expose `public static function providerRules(string $provider): array` so `UpdateSmtpAccountRequest` can reuse.
  - [x] Unknown keys in `credentials` → reject via Laravel's `array:<keys>` rule.

- [x] **Task 3: `SmtpAccountService`** (AC: 1, 5, 6, 7)
  - [x] `create(array $data): SmtpAccount` — persists with `verification_status = 'pending'`.
  - [x] `update(SmtpAccount $account, array $data): SmtpAccount` — `provider` immutable (throws `InvalidArgumentException` if mismatched); replaces credentials atomically when supplied.
  - [x] `delete(SmtpAccount $account): void` — calls `assertNotInUse($account)`, then soft-deletes. Throws `SmtpAccountInUseException` if guard fails.
  - [x] `isInUse(SmtpAccount $account): bool` — returns `false` today. Add a `// TODO(epic-9): wire Campaign::scheduled()->where('smtp_account_id', $account->id)->exists()` comment.
  - [x] `assertNotInUse(SmtpAccount $account): void` — private wrapper that throws.

- [x] **Task 4: Controllers + Resource** (AC: 1, 3, 4, 5, 6)
  - [x] `SmtpAccountResource` maps `id`, `provider`, `name`, `from_email`, `from_name`, `verification_status`, `verification_error` (nullable), `created_at`, `updated_at`. NO `credentials`.
  - [x] Five invokable controllers, each `__invoke` thin and delegating to the service. `CreateSmtpAccountController` returns 201; `UpdateSmtpAccountController` returns 200; `DeleteSmtpAccountController` returns 204; `ShowSmtpAccountController` uses route-model binding; `ListSmtpAccountsController` paginates with `per_page` (default 15, max 100).

- [x] **Task 5: Routes** (AC: 1, 3, 4, 5, 6, 8)
  - [x] Add a new `Route::middleware(['auth:sanctum', 'verified.api', 'admin'])->prefix('smtp-accounts')->group(...)` block in `routes/api.php`, parallel to the existing admin / leads / pipelines blocks.
  - [x] Routes: `GET /`, `POST /`, `GET /{smtpAccount}`, `PATCH /{smtpAccount}`, `DELETE /{smtpAccount}`. Named `api.smtp-accounts.{list|create|show|update|delete}`.

- [x] **Task 6: Exception** (AC: 6)
  - [x] Create `App\Modules\Smtp\Exceptions\SmtpAccountInUseException` with a static `render(): JsonResponse` returning 409 + the documented error envelope.

- [x] **Task 7: Feature tests** (AC: 1, 2, 3, 4, 5, 6, 8)
  - [x] `CreateSmtpAccountTest`: admin happy path for every provider; validation error for missing required key; provider-specific schema enforced (e.g. missing `region` on `mailgun`); **encryption-at-rest test** asserting raw DB column is base64 ciphertext and does NOT contain the plaintext API key; staff 403; guest 401.
  - [x] `ListSmtpAccountsTest`: admin sees paginated rows; soft-deleted rows excluded; response shape excludes `credentials`; staff 403; guest 401.
  - [x] `ShowSmtpAccountTest`: admin sees row; 404 for missing / soft-deleted; response excludes `credentials`; staff 403; guest 401.
  - [x] `UpdateSmtpAccountTest`: admin can change `name`/`from_email`/`from_name`; updating `credentials` replaces ciphertext atomically; sending a different `provider` returns 422; staff 403; guest 401.
  - [x] `DeleteSmtpAccountTest`: admin soft-deletes (returns 204; row absent from default queries, present in `withTrashed`); in-use guard mocked → 409; staff 403; guest 401.

- [x] **Task 8: Verify build + tests**
  - [x] `php artisan migrate` then `php artisan config:clear && composer test` → green.
  - [x] `npm run build` → clean (no frontend changes).

## Dev Notes

### Existing State

- No `Modules/Smtp` directory exists yet — create from scratch. Closest precedent for admin-only CRUD: `Modules/Pipelines/Controllers/Api/UpdatePipelineController.php` and `Modules/Users/Controllers/Api/UpdateUserController.php`.
- Existing soft-delete precedent: [taskflow/app/Models/Lead.php#L13](taskflow/app/Models/Lead.php#L13) uses the `SoftDeletes` trait and the migration adds `$table->softDeletes()`. Match that pattern.
- Existing encrypted cast precedent: none yet in the codebase. Laravel's `'encrypted:array'` cast (Laravel 11+) encrypts the array as JSON. The raw DB value will be a base64 ciphertext beginning with `eyJpdiI6` (the `{"iv":` JSON prefix encoded).
- `App\Modules\Operations` (story 3-2) is the most recent module — follow its layout for Controllers/Requests/Resources/Services/Exceptions subdirectories.
- Existing admin route precedent: `routes/api.php:100-104` (organization export) and `:107-113` (admin/failed-jobs) — both use the `['auth:sanctum','verified.api','admin']` middleware stack.
- Existing exception pattern: `App\Modules\Leads\Exceptions\DuplicateLeadException`. Follow its shape.

### Architecture Compliance

- §3.6 [architecture.md#L231-L237] — provider abstraction via `MailDriver` interface. **Story 4.1 does not implement MailDriver** — that's story 4.4. We only persist the provider name + credentials; no driver instantiation here.
- §3.2 [architecture.md#L132-L136] — encrypted cast on SMTP password / API keys / OAuth refresh tokens keyed by `APP_KEY`. ✅ — `encrypted:array` on `credentials`.
- §5 modules — new `Modules/Smtp/` matches the pattern. ✅
- NFR6 — credentials encrypted at rest via Laravel encryption keyed by `APP_KEY`. ✅ — tested by raw-column inspection.
- CLAUDE.md hard rules — no business logic in controllers (delegate to service), no direct mail send in request path (no send here at all), modular structure. ✅

### Library / Version Pins

- `laravel/framework: ^12.0` — `encrypted:array` cast available since 9.x; Laravel 12 keeps it.
- No new Composer packages required for 4.1. The provider SDKs (AWS SDK for SES, Mailgun PHP SDK, etc.) come in with story 4.4's `MailDriver` implementations.

### File-Specific Guidance

**`CreateSmtpAccountRequest::rules()`** sketch — `providerRules()` returns the per-provider validators:

```php
public function rules(): array
{
    $provider = $this->input('provider');

    return array_merge([
        'provider'    => ['required', Rule::in(['ses', 'sendgrid', 'mailgun', 'brevo', 'custom'])],
        'name'        => ['required', 'string', 'max:255'],
        'from_email'  => ['required', 'email:filter', 'max:255'],
        'from_name'   => ['required', 'string', 'max:255'],
        'credentials' => ['required', 'array'],
    ], self::providerRules($provider, 'credentials'));
}

public static function providerRules(?string $provider, string $field): array
{
    return match ($provider) {
        'ses'      => [
            "$field"                         => ['array:aws_access_key_id,aws_secret_access_key,region'],
            "$field.aws_access_key_id"       => ['required', 'string'],
            "$field.aws_secret_access_key"   => ['required', 'string'],
            "$field.region"                  => ['required', 'string', 'max:50'],
        ],
        'sendgrid' => [
            "$field"            => ['array:api_key'],
            "$field.api_key"    => ['required', 'string'],
        ],
        'mailgun'  => [
            "$field"            => ['array:api_key,domain,region'],
            "$field.api_key"    => ['required', 'string'],
            "$field.domain"     => ['required', 'string', 'max:255'],
            "$field.region"     => ['required', 'string', Rule::in(['us', 'eu'])],
        ],
        'brevo'    => [
            "$field"            => ['array:api_key'],
            "$field.api_key"    => ['required', 'string'],
        ],
        'custom'   => [
            "$field"            => ['array:host,port,encryption,username,password'],
            "$field.host"       => ['required', 'string', 'max:255'],
            "$field.port"       => ['required', 'integer', 'between:1,65535'],
            "$field.encryption" => ['required', Rule::in(['tls', 'ssl', 'null'])],
            "$field.username"   => ['required', 'string'],
            "$field.password"   => ['required', 'string'],
        ],
        default    => [],
    };
}
```

The `array:<keys>` rule constrains the set of allowed keys — any extra key is rejected.

**`UpdateSmtpAccountRequest`** — same approach. If `credentials` is present in the request, validate it against the existing account's provider (not the body's provider). Reject any `provider` key that doesn't match the existing row's provider.

**Service `update()`** — when `credentials` is present, replace the WHOLE array (the encrypted cast handles re-encryption). Don't merge partial credentials — a stale `api_key` mixed with a fresh `domain` is worse than rejecting partial input.

**Service `delete()`** — wrap in a transaction with `SELECT FOR UPDATE` to prevent the in-use race once Epic 9 wires the campaign check.

### Anti-Patterns to Avoid

- ❌ Do not return `credentials` in any response — Resource has no field for it, model `$hidden` blocks accidental serialization.
- ❌ Do not store credentials as plaintext "for now" — the `encrypted:array` cast is non-negotiable per NFR6 and AC2.
- ❌ Do not allow `provider` change on update — invalidates the credential shape.
- ❌ Do not implement test-email-send in this story — that's 4.2.
- ❌ Do not implement MailDriver / driver factory in this story — that's 4.4.
- ❌ Do not add `is_active` / `is_default` columns speculatively — wait for 4.7 (rotation policy).
- ❌ Do not change `phpunit.xml` (`QUEUE_CONNECTION=sync`, `CACHE_STORE=array`).

### Previous Story Intelligence (Epic 3 close-out)

- Epic 3 finished with 194 tests / 632 assertions. Epic 4 starts clean — no carry-over patches.
- Story 3-2 introduced `Modules/Operations` and the admin API conventions (FormRequest validation, single-action invokable controllers, Resource JSON shape, Sanctum admin helper in tests). 4-1 follows the same shape exactly.
- Story 3-2's code review mandated `$request->filled('field')` over truthy `if ($x = $request->input(...))` checks. Use `filled()` in any optional-field branches in 4-1's controllers/service.
- Story 3-2's code review also added ISO 8601 UTC normalisation in Resources via `Carbon::parse(...)->utc()->toIso8601String()`. Apply the same to `created_at` / `updated_at` in `SmtpAccountResource`.
- No git commits in `taskflow/` (per the session-wide decision). 4-1 also won't commit; sprint-status.yaml is the source of truth.

### Test Strategy

- Run with `QUEUE_CONNECTION=sync` (phpunit env). No queued work in 4-1.
- For the encryption-at-rest test, dispatch the POST, then read the raw `credentials` column via `DB::table('smtp_accounts')->where('id', $id)->value('credentials')`. Assert:
  1. The string is non-empty.
  2. The string does NOT contain the plaintext API key passed in the request body.
  3. The string starts with the Laravel-encrypted-payload prefix (typically `eyJpdiI6` for `{"iv":` base64-encoded).
  4. Re-instantiating the model returns the decrypted array equal to the input.
- For the in-use guard test, partial-mock the service: `$this->mock(SmtpAccountService::class, fn ($m) => $m->makePartial()->shouldReceive('isInUse')->andReturn(true))` and assert 409.
- For staff/guest auth tests, follow the helper pattern from `tests/Feature/Api/Admin/FailedJobsTest.php`.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L548-L564] — Story 4.1 ACs.
- [Source: _bmad-output/planning-artifacts/prd.md#L314-L317] — FR16/FR17/FR18/FR19.
- [Source: _bmad-output/planning-artifacts/prd.md#L390] — NFR6 credential encryption.
- [Source: _bmad-output/planning-artifacts/architecture.md#L132-L136] — encrypted cast decision.
- [Source: _bmad-output/planning-artifacts/architecture.md#L231-L237] — MailDriver decision (deferred to 4.4).
- [Source: taskflow/app/Models/Lead.php] — SoftDeletes precedent.
- [Source: taskflow/app/Modules/Operations/] — module-shape precedent from story 3-2.
- [Source: CLAUDE.md] — naming + hard rules.

## Verification Checklist

- [x] `smtp_accounts` table exists with the schema listed above; soft-deletes and indexes present.
- [x] `App\Models\SmtpAccount` uses `SoftDeletes` and casts `credentials` as `encrypted:array`, with `$hidden = ['credentials']`.
- [x] All five admin endpoints exist under `/api/v1/smtp-accounts` and are gated by `auth:sanctum`, `verified.api`, `admin`.
- [x] Provider credential schemas validated; unknown keys rejected.
- [x] Encryption-at-rest test passes (raw column = ciphertext; no plaintext leak).
- [x] Soft-delete returns 204; in-use guard returns 409 with the documented envelope.
- [x] No endpoint returns `credentials` in its response body.
- [x] `composer test` → all green.
- [x] `npm run build` → clean.
- [x] No commits or push.

### Review Findings (2026-05-29)

Code review (Blind Hunter + Edge Case Hunter + Acceptance Auditor) — all 9 ACs PASS. One Med-severity mass-assignment hardening + three small consistency patches applied; 9 lower-priority items deferred.

Patches applied:
- [x] [Review][Patch] **Med** — Removed `verification_status` and `verification_error` from `SmtpAccount::$fillable`. Mass-assignment is no longer a path to forging `verified` status; only `SmtpAccountService` writes these columns (and story 4.2's verification service will). Factory adjusted to rely on the DB column default. [taskflow/app/Models/SmtpAccount.php:23-32, taskflow/database/factories/SmtpAccountFactory.php]
- [x] [Review][Patch] Low — `SmtpAccountResource` now uses null-safe `$this->created_at?->utc()->toIso8601String()` (drops the redundant `Carbon::parse(...)` wrapper). [taskflow/app/Modules/Smtp/Resources/SmtpAccountResource.php:23-24]
- [x] [Review][Patch] Low — Moved `SmtpAccount::query()` out of `ListSmtpAccountsController` into `SmtpAccountService::paginate(int $perPage)`. Honours CLAUDE.md "No `Model::query()` outside service/repository" hard rule. Added secondary `orderByDesc('id')` for deterministic ordering on `created_at` ties. [taskflow/app/Modules/Smtp/Services/SmtpAccountService.php:13-19, taskflow/app/Modules/Smtp/Controllers/Api/ListSmtpAccountsController.php]
- [x] [Review][Patch] Low — `from_email` is now lowercased and trimmed in both `CreateSmtpAccountRequest::prepareForValidation()` and `UpdateSmtpAccountRequest::prepareForValidation()` — prevents distinct `Admin@Example.com` vs `admin@example.com` rows.

Deferred (logged to `_bmad-output/improvement-later.md`):
- [x] [Review][Defer] Low — `custom` provider `encryption` field accepts the string `"null"` but rejects JSON `null` — backwards-typed UX. Change to `nullable` + `in:tls,ssl` once a UI consumer demands it.
- [x] [Review][Defer] Low — No unique constraint on `(provider, from_email)` — needs business decision (is multi-account-per-sender intentional for warmup/rotation?).
- [x] [Review][Defer] Low — No DB-level enum/CHECK on `provider` and `verification_status` (application layer-enforced only).
- [x] [Review][Defer] Low — No domain events dispatched (`SmtpAccountCreated`/`Updated`/`Deleted`) for the future audit log integration.
- [x] [Review][Defer] Low — SSRF guard on `custom` provider host (block `127.0.0.1` / `169.254.169.254` / private CIDR). Best wired at verification time in story 4.2.
- [x] [Review][Defer] Low — Rate-limit middleware on SMTP CRUD endpoints.
- [x] [Review][Defer] Low — Sanitize `verification_error` to avoid echoing provider API keys back to admins (story 4.2 territory).
- [x] [Review][Defer] Low — DELETE on already-soft-deleted returns 404, not idempotent 204. Use `withTrashed()` + early-return for true idempotency.
- [x] [Review][Defer] Low — Audit log: dispatch model events so story 1-6's audit log captures SMTP CRUD changes.

## Dev Agent Record

### Agent Model Used

claude-opus-4-7[1m]

### Debug Log References

- `php artisan test --filter='SmtpAccount'` → 29 passed (82 assertions), 23.65s.
- `composer test` → 223 passed (714 assertions), 46.98s. No regressions (+29 over Epic 3 close).
- `npm run build` → clean.

### Completion Notes List

- Tasks 1–8 implemented as specified.
- Single `credentials` longText column with `encrypted:array` cast: raw DB column verified to start with `eyJpdiI6` (Laravel ciphertext prefix), plaintext API key absent — covered by `CreateSmtpAccountTest::test_credentials_are_encrypted_at_rest`.
- Provider-specific credential schemas use `array:<keys>` to reject unknown keys (verified by dedicated tests for unknown-key and missing-required-key cases).
- `UpdateSmtpAccountRequest` resolves the existing account from `$this->route('smtpAccount')` and validates the body against the existing provider — never the body's provider. The `provider` key is rejected if present and not equal to the existing row's provider (`Rule::in([$account->provider])`).
- `SmtpAccountService::delete()` wraps the operation in `DB::transaction` with `lockForUpdate()` so the in-use guard is race-safe when Epic 9 wires the campaign check. `isInUse()` returns `false` today with a `TODO(epic-9)` marker.
- `SmtpAccountInUseException::render()` returns the spec's `{errors: [{code, message}]}` envelope at status 409.
- `SmtpAccountResource` uses the default `data` wrap (no `$wrap = null`); single-resource responses produce `{data: {...}}` matching AC1.
- `created_at` / `updated_at` ISO 8601 UTC via `Carbon::parse(...)->utc()->toIso8601String()` — same pattern Epic 3's code review settled on for resources.
- Route-model binding for `{smtpAccount}` returns 404 for missing and soft-deleted ids (default behavior — `SoftDeletes` excludes trashed rows from queries).

### File List

Added:
- `taskflow/app/Models/SmtpAccount.php`
- `taskflow/app/Modules/Smtp/Controllers/Api/CreateSmtpAccountController.php`
- `taskflow/app/Modules/Smtp/Controllers/Api/DeleteSmtpAccountController.php`
- `taskflow/app/Modules/Smtp/Controllers/Api/ListSmtpAccountsController.php`
- `taskflow/app/Modules/Smtp/Controllers/Api/ShowSmtpAccountController.php`
- `taskflow/app/Modules/Smtp/Controllers/Api/UpdateSmtpAccountController.php`
- `taskflow/app/Modules/Smtp/Exceptions/SmtpAccountInUseException.php`
- `taskflow/app/Modules/Smtp/Requests/CreateSmtpAccountRequest.php`
- `taskflow/app/Modules/Smtp/Requests/UpdateSmtpAccountRequest.php`
- `taskflow/app/Modules/Smtp/Resources/SmtpAccountResource.php`
- `taskflow/app/Modules/Smtp/Services/SmtpAccountService.php`
- `taskflow/database/factories/SmtpAccountFactory.php`
- `taskflow/database/migrations/2026_05_29_040000_create_smtp_accounts_table.php`
- `taskflow/tests/Feature/Api/Admin/SmtpAccount/CreateSmtpAccountTest.php`
- `taskflow/tests/Feature/Api/Admin/SmtpAccount/DeleteSmtpAccountTest.php`
- `taskflow/tests/Feature/Api/Admin/SmtpAccount/ListSmtpAccountsTest.php`
- `taskflow/tests/Feature/Api/Admin/SmtpAccount/ShowSmtpAccountTest.php`
- `taskflow/tests/Feature/Api/Admin/SmtpAccount/UpdateSmtpAccountTest.php`

Modified:
- `taskflow/routes/api.php`

### Change Log

- 2026-05-29 — Implemented Story 4.1 (SMTP Account CRUD). New `App\Modules\Smtp` module with five admin-gated endpoints under `/api/v1/smtp-accounts` (list/create/show/update/delete). `App\Models\SmtpAccount` uses `SoftDeletes` and the `encrypted:array` cast on a single `credentials` JSON column (verified at rest). Provider-specific credential schemas (`ses`/`sendgrid`/`mailgun`/`brevo`/`custom`) live in `CreateSmtpAccountRequest::providerRules()` and reject unknown keys via `array:<keys>`. `SmtpAccountService::isInUse()` is the Epic-9 extension point; today's implementation returns `false`. Delete operation is wrapped in `DB::transaction` + `lockForUpdate()` for race safety once campaigns ship.
- 2026-05-29 — Code review hardening (4 patches): removed `verification_status` and `verification_error` from `$fillable` (no more mass-assignment forge path); switched Resource timestamps to null-safe `?->utc()->toIso8601String()`; moved `SmtpAccount::query()` out of `ListSmtpAccountsController` into `SmtpAccountService::paginate()` to honour CLAUDE.md's "no Model::query() outside service/repository" rule (also added deterministic secondary sort by `id`); `from_email` is now lowercased + trimmed in `prepareForValidation()` on both Create and Update requests. Full suite still passes 223/714 (no regressions). 9 lower-priority items deferred to `_bmad-output/improvement-later.md`.
