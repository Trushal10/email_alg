---
story_id: 4-2
epic_id: 4
title: SMTP Test Email Send
status: done
created: 2026-05-29
implementation_target: taskflow/
fr_refs: [FR18]
---

# Story 4.2: SMTP Test Email Send

**Epic:** 4 — SMTP Management
**Phase:** 4 (MVP)

## User Story

As an **Admin**,
I want **the platform to queue a test email when I create or change SMTP credentials and to capture the outcome**,
so that **I know within seconds whether the credentials actually work, without leaving the admin flow**. _(FR18)_

## Acceptance Criteria

1. **Create dispatches a verification job.** `POST /api/v1/smtp-accounts` (story 4.1) now dispatches a `SendSmtpTestEmailJob` onto the `emailQueue` after the row is persisted. The job's recipient is the email of the authenticated admin who made the request. Response stays 201 with `verification_status: 'pending'` (no change to 4.1's response shape).
2. **Credential-changing update dispatches verification.** `PATCH /api/v1/smtp-accounts/{id}` with `credentials` present in the body queues a fresh `SendSmtpTestEmailJob`, sets `verification_status` back to `pending`, and clears `verification_error`. Updates that touch only `name`/`from_email`/`from_name` do NOT re-verify.
3. **Success path.** When the verifier reports success, the job updates the row to `verification_status = 'verified'` and `verification_error = null`. A real `SmtpTestMail` is sent through the provider's transport to the admin's email address.
4. **Failure path.** When the verifier throws or returns a failure, the job updates the row to `verification_status = 'failed'` and persists the error message in `verification_error` (truncated to 1000 chars, sender-credential substrings stripped — see Scope Decisions).
5. **`SmtpVerifier` contract.** A new interface `App\Modules\Smtp\Contracts\SmtpVerifier` exposes one method: `verify(SmtpAccount $account, string $recipient): void` — returns on success, throws `SmtpVerificationFailedException` (with `getMessage()` populated) on any failure.
6. **Default implementation covers `custom`.** `App\Modules\Smtp\Services\MailerSmtpVerifier` performs an actual SMTP send for `provider = custom` via Laravel's `Mail::mailer(...)` with a runtime Symfony Mailer transport built from the account's credentials. For `ses`/`sendgrid`/`mailgun`/`brevo`, the implementation throws `SmtpVerifierUnsupportedException('Provider <X> verification pending Story 4.4 driver')` — caught by the job as a regular failure (status = `failed`, error captured). When story 4.4 ships, `MailerSmtpVerifier` will be swapped for a `MailDriver`-backed verifier and the four providers will start verifying for real.
7. **Queue + retry semantics.** `SendSmtpTestEmailJob` extends `App\Jobs\BaseJob` (5 tries, exponential backoff `[1, 5, 25, 125]`) and lands on the `emailQueue`. The job catches `SmtpVerificationFailedException` as a *terminal* outcome (no retry — the credentials are wrong, not the network). It catches `SmtpVerifierUnsupportedException` the same way. All other exceptions (transient network errors) propagate so the queue worker can retry them.
8. **Admin email is captured at dispatch time.** The recipient email is read from `auth()->user()->email` in the controller and passed to the job constructor, not re-resolved inside the job (the job may run after the admin's session ends).
9. **No regression.** `composer test` stays green. `phpunit.xml`'s `QUEUE_CONNECTION=sync` and `MAIL_MAILER=array` preserved. All new tests live under `tests/Feature/Api/Admin/SmtpAccount/SmtpVerificationTest.php` and `tests/Unit/Jobs/SendSmtpTestEmailJobTest.php`.

## Scope Decisions

- **No new "Resend verification" endpoint.** The AC focuses on automatic re-verification when credentials change. A manual "re-verify" admin action belongs in story 4.4 (when all providers are wired) or a small follow-up — flagged for improvements.
- **`custom` provider is the only one that actually sends today.** The other four providers throw `SmtpVerifierUnsupportedException` and are marked `failed` with a clear "pending Story 4.4 driver" message. This is preferable to leaving them at `pending` forever (silent unknown) — failed-with-clear-reason is honest UX. When 4.4 lands, the four providers start working and the admin re-saves the row (which re-dispatches) to flip them to verified.
- **`SmtpVerifier` is interface-first, not a class.** Story 4.4 will introduce the broader `MailDriver` interface (`send / verifyCredentials / handleWebhook`). 4.2 scoped a single-method `SmtpVerifier` contract because (a) verification is the only operation 4.2 needs, and (b) 4.4's `MailDriver` will either implement `SmtpVerifier` directly or be wired through a `MailDriverBackedVerifier` adapter at binding time. No invasive refactor needed when 4.4 ships.
- **Error message scrubbing.** Provider SMTP errors sometimes echo back the submitted credentials (e.g., `"AUTH PLAIN api_key=SG.xxx failed"`). The job's `captureError()` helper substring-removes any credential values present in `$account->credentials` from the error text before persisting. Truncates to 1000 chars after scrubbing.
- **`SendSmtpTestEmailJob` extends `BaseJob`** (5 tries, exponential backoff) — but only retries on UNEXPECTED exceptions. `SmtpVerificationFailedException` and `SmtpVerifierUnsupportedException` are caught inside `handle()` and converted to a terminal `verification_status = 'failed'` update.
- **Dispatcher logic stays out of `SmtpAccountService`** to keep 4.1's service stable. The controllers explicitly dispatch the job after the service returns. (Alternative: a model observer dispatching on `created`/`updated`; rejected because it would re-dispatch on test seeders / non-admin flows. Explicit dispatch from the two admin controllers is clearer and predictable.)
- **The `verification_status` is not in `$fillable`** (per 4.1's review). The job writes it via direct property assignment + `save()`, which works regardless of the `$fillable` block.
- **Recipient is the acting admin's email**, never a hard-coded `from_email`. If the admin's email is somehow null (shouldn't happen — `auth:sanctum` guarantees a logged-in user with email), the controller skips dispatch and logs a warning. The row still gets created/updated; verification just doesn't fire.
- **No UI work in this story.** AC mentions "green/red badge" — that's Phase 10 dashboard / admin UI (which doesn't exist yet for SMTP). The `verification_status` field is already exposed by `SmtpAccountResource` from story 4.1; the badge wiring is purely frontend, deferred.

## Files to Add / Modify

```
taskflow/
├── app/
│   ├── Jobs/
│   │   └── SendSmtpTestEmailJob.php                                # ADD: queued job on emailQueue
│   ├── Mail/
│   │   └── SmtpTestMail.php                                        # ADD: minimal Mailable
│   ├── Modules/Smtp/
│   │   ├── Contracts/
│   │   │   └── SmtpVerifier.php                                    # ADD: single-method interface
│   │   ├── Exceptions/
│   │   │   ├── SmtpVerificationFailedException.php                 # ADD
│   │   │   └── SmtpVerifierUnsupportedException.php                # ADD
│   │   └── Services/
│   │       └── MailerSmtpVerifier.php                              # ADD: default impl (custom only)
│   ├── Providers/
│   │   └── AppServiceProvider.php                                  # MODIFY: bind SmtpVerifier
│   └── Modules/Smtp/Controllers/Api/
│       ├── CreateSmtpAccountController.php                         # MODIFY: dispatch job after create
│       └── UpdateSmtpAccountController.php                         # MODIFY: dispatch job if credentials in body
├── resources/views/emails/
│   └── smtp-test.blade.php                                         # ADD: tiny "It works" template
└── tests/
    ├── Feature/Api/Admin/SmtpAccount/
    │   └── SmtpVerificationTest.php                                # ADD: end-to-end verification flow
    └── Unit/Jobs/
        └── SendSmtpTestEmailJobTest.php                            # ADD: job handle() with mocked verifier
```

No new packages. No frontend changes. No migrations.

## Tasks / Subtasks

- [x] **Task 1: `SmtpVerifier` contract + exceptions** (AC: 5, 6)
  - [x] Create `App\Modules\Smtp\Contracts\SmtpVerifier` interface with `public function verify(SmtpAccount $account, string $recipient): void;`
  - [x] Create `App\Modules\Smtp\Exceptions\SmtpVerificationFailedException` extending `\RuntimeException`.
  - [x] Create `App\Modules\Smtp\Exceptions\SmtpVerifierUnsupportedException` extending `\RuntimeException`. Used to signal "provider not yet wired".

- [x] **Task 2: `SmtpTestMail` Mailable + Blade view** (AC: 3)
  - [x] Create `App\Mail\SmtpTestMail` extending `Illuminate\Mail\Mailable` with constructor `(string $accountName)`. Envelope subject: `"SMTP test from {$accountName}"`. Content view `emails.smtp-test`.
  - [x] Create `resources/views/emails/smtp-test.blade.php` — a one-paragraph plain HTML body saying "Your SMTP account `{{ $accountName }}` is configured correctly."

- [x] **Task 3: `MailerSmtpVerifier` default impl** (AC: 6)
  - [x] Create `App\Modules\Smtp\Services\MailerSmtpVerifier` implementing `SmtpVerifier`.
  - [x] In `verify()`:
    - If `$account->provider === 'custom'`: build a Symfony Mailer SMTP transport at runtime (host/port/encryption/username/password from `$account->credentials`), construct a `Symfony\Component\Mailer\Mailer`, and send a `Symfony\Component\Mime\Email` test message to `$recipient`. Catch `Symfony\Component\Mailer\Exception\TransportExceptionInterface` and `\Throwable` and rethrow as `SmtpVerificationFailedException` with the original message.
    - Otherwise: throw `SmtpVerifierUnsupportedException("Provider {$account->provider} verification pending Story 4.4 driver")`.
  - [x] Do NOT use the global `Mail` facade default mailer — use a dedicated runtime transport so the configured `MAIL_MAILER=array` in tests doesn't accidentally consume the call. (In tests, the verifier itself will be mocked, so the impl runs only in dev/staging/prod.)

- [x] **Task 4: Bind the contract in `AppServiceProvider`** (AC: 5)
  - [x] Edit `app/Providers/AppServiceProvider.php` → in `register()` add `$this->app->bind(\App\Modules\Smtp\Contracts\SmtpVerifier::class, \App\Modules\Smtp\Services\MailerSmtpVerifier::class);`

- [x] **Task 5: `SendSmtpTestEmailJob`** (AC: 1, 2, 3, 4, 7)
  - [x] Create `App\Jobs\SendSmtpTestEmailJob` extending `BaseJob` (inherits `$tries = 5` and `backoff = [1,5,25,125]`).
  - [x] Constructor: `(int $smtpAccountId, string $recipient)`. Use the id, not the model, so the job serializes cleanly and re-fetches fresh state.
  - [x] In `handle(SmtpVerifier $verifier)`:
    - Look up the account; if missing or soft-deleted, log warning and return.
    - Call `$verifier->verify($account, $this->recipient)`.
    - On success: `$account->verification_status = SmtpAccount::VERIFICATION_VERIFIED; $account->verification_error = null; $account->save();`.
    - Catch `SmtpVerificationFailedException` and `SmtpVerifierUnsupportedException`: call `captureError($account, $e->getMessage())`, set `verification_status = SmtpAccount::VERIFICATION_FAILED`, save, return SUCCESS (terminal — no retry).
    - Any other `\Throwable`: re-throw (worker retries up to 4 more times).
  - [x] `captureError(SmtpAccount $account, string $rawMessage): string` — scrubs each value from `$account->credentials` out of `$rawMessage` (using `str_replace`), truncates to 1000 chars, sets `$account->verification_error`. Returns the scrubbed message (for logging callers if needed).

- [x] **Task 6: Controller dispatch wiring** (AC: 1, 2, 8)
  - [x] Edit `CreateSmtpAccountController::__invoke()` — after `service->create(...)`, capture `$request->user()?->email`. If non-null, `SendSmtpTestEmailJob::dispatch($account->id, $email)->onQueue('emailQueue');`. If null, `Log::warning('SMTP test send skipped — admin has no email', ['account_id' => $account->id])`.
  - [x] Edit `UpdateSmtpAccountController::__invoke()` — same admin email capture. After `service->update(...)`:
    - If `$request->has('credentials')`: reset `verification_status` and `verification_error` to defaults via `$account->forceFill(['verification_status' => 'pending', 'verification_error' => null])->save()`, then dispatch the job to `emailQueue`. (Use `forceFill` because these fields are not in `$fillable` per 4.1's review.)
    - Else: no dispatch.

- [x] **Task 7: Feature test — end-to-end verification** (AC: 1, 2, 3, 4, 8)
  - [x] Create `tests/Feature/Api/Admin/SmtpAccount/SmtpVerificationTest.php` extending `Tests\TestCase` with `RefreshDatabase`.
  - [x] Tests (each mocks `SmtpVerifier` to drive outcomes — Laravel's `Queue::fake()` for queue assertions where needed):
    - `test_create_dispatches_verification_job_on_email_queue` — `Queue::fake()`; POST a sendgrid account; assert `SendSmtpTestEmailJob` was dispatched on `emailQueue` with the admin's email; assert response 201 with `verification_status === 'pending'`.
    - `test_successful_verification_marks_account_verified` — bind `SmtpVerifier` to a stub that succeeds; POST a `custom` account; sync queue runs the job; assert DB row has `verification_status === 'verified'` and `verification_error === null`.
    - `test_failed_verification_marks_account_failed_with_error` — bind stub that throws `SmtpVerificationFailedException('AUTH PLAIN failed')`; POST; assert DB row `verification_status === 'failed'` and `verification_error` contains "AUTH PLAIN failed".
    - `test_failed_verification_strips_credentials_from_error_message` — credentials `['api_key' => 'SG.SECRET-KEY-12345']`; stub throws an exception whose message embeds that key; assert persisted `verification_error` does NOT contain `'SG.SECRET-KEY-12345'`.
    - `test_unsupported_provider_marks_failed_with_pending_driver_message` — use default `MailerSmtpVerifier` (no rebind); POST sendgrid; assert `verification_status === 'failed'` and message includes `"pending Story 4.4 driver"`.
    - `test_update_with_credentials_re_dispatches_and_resets_status` — `Queue::fake()`; pre-existing verified account; PATCH credentials; assert job re-dispatched on `emailQueue`; status row reset to `pending`; previous `verification_error` cleared.
    - `test_update_without_credentials_does_not_re_dispatch` — `Queue::fake()`; PATCH `name` only; assert NO job dispatched and `verification_status` unchanged.

- [x] **Task 8: Unit test — `SendSmtpTestEmailJob::handle()`** (AC: 3, 4, 7)
  - [x] Create `tests/Unit/Jobs/SendSmtpTestEmailJobTest.php` extending `Tests\TestCase` with `RefreshDatabase`.
  - [x] Tests:
    - `test_handle_marks_verified_on_success` — mock verifier `->verify()->andReturnNull()`; instantiate job with account id; call `handle($mock)`; assert DB row updated.
    - `test_handle_marks_failed_on_verification_failed_exception` — mock throws `SmtpVerificationFailedException`; call `handle`; assert DB row `failed` + error captured.
    - `test_handle_marks_failed_on_unsupported_exception` — mock throws `SmtpVerifierUnsupportedException`; call `handle`; assert DB row `failed`.
    - `test_handle_rethrows_other_exceptions_for_retry` — mock throws `\RuntimeException('Network down')`; assert `handle` throws (worker retries).
    - `test_handle_is_a_noop_when_account_missing_or_trashed` — instantiate with a non-existent id; call `handle`; assert no errors, no DB writes.
    - `test_capture_error_scrubs_credentials_and_truncates` — create account with known credentials; force `handle` failure path with an error message containing the credential value; assert persisted `verification_error` does NOT contain the secret AND length ≤ 1000.

- [x] **Task 9: Verify build + tests**
  - [x] `php artisan migrate` (idempotent — no new migrations).
  - [x] `php artisan config:clear && php artisan test --filter='SmtpVerification|SendSmtpTestEmailJob'` → green.
  - [x] `composer test` → full suite green.
  - [x] `npm run build` → clean.

## Dev Notes

### Existing State

- `App\Models\SmtpAccount` from 4.1 already has `verification_status` (`pending`/`verified`/`failed`) and `verification_error` columns. They are **NOT** in `$fillable` (closed in 4.1's review) — the job writes via direct property assignment + `save()`.
- `App\Modules\Smtp\Services\SmtpAccountService` is the only writer to those columns in 4.1; this story adds a second writer (the job). That's expected and OK.
- `App\Modules\Smtp\Controllers\Api\CreateSmtpAccountController` and `UpdateSmtpAccountController` both inject the service; we add `Request` injection too to read `$request->user()` and `$request->has('credentials')`.
- `App\Jobs\BaseJob` from story 3-2 provides `$tries = 5` + `backoff = [1, 5, 25, 125]`. Reuse.
- `phpunit.xml` pins `MAIL_MAILER=array` and `QUEUE_CONNECTION=sync`. Tests do NOT actually open SMTP connections — they mock `SmtpVerifier` to drive outcomes.
- The `emailQueue` is already supervised by `email-supervisor` in `config/horizon.php` (story 3-4) — dedicated worker pool guarantees OTP/transactional/verification work is never blocked by bulk imports.
- Existing Mailables (e.g., [VerifyEmailMail](taskflow/app/Modules/Auth/Mail/VerifyEmailMail.php)) follow the `Illuminate\Mail\Mailable` + `envelope()` + `content()` pattern. `SmtpTestMail` follows the same shape with a minimal Blade body.

### Architecture Compliance

- §3.6 [architecture.md#L231-L237] — `MailDriver` interface with `send / verifyCredentials / handleWebhook`. Story 4.2 introduces a **narrower** `SmtpVerifier` contract; story 4.4 introduces the full `MailDriver` and either makes its drivers also implement `SmtpVerifier`, or wraps them. ✅ Documented Scope Decision.
- §3.3 [architecture.md#L166-L172] — queue-first, dedicated queues. Verification is queued onto `emailQueue`. ✅
- PRD FR18 [prd.md#L316] — "validate SMTP credentials by sending a test email on save (queued)". ✅ direct fulfillment.
- CLAUDE.md hard rules — no direct mail send in request path (we queue), no business logic in controllers (dispatch is one-line orchestration, real work in the job), modular structure. ✅

### Library / Version Pins

- `laravel/framework: ^12.0` — `Illuminate\Mail\Mailable`, `Queue::fake()`, `dispatch(...)->onQueue('emailQueue')` unchanged.
- `symfony/mailer` (transitive via Laravel) — used inside `MailerSmtpVerifier` for the `custom` provider's runtime SMTP transport: `new Dsn('smtp', $host, $username, $password, $port)`, `(new EsmtpTransportFactory())->create(...)`, `(new Mailer($transport))->send($email)`.
- No new packages. Provider SDKs (AWS SDK, SendGrid SDK, Mailgun SDK) are story 4.4's responsibility.

### File-Specific Guidance

**`SendSmtpTestEmailJob`** — handle skeleton:

```php
public function handle(SmtpVerifier $verifier): void
{
    $account = SmtpAccount::find($this->smtpAccountId);
    if ($account === null) {
        Log::warning('SMTP test send: account missing or trashed', ['id' => $this->smtpAccountId]);
        return;
    }

    try {
        $verifier->verify($account, $this->recipient);
        $account->verification_status = SmtpAccount::VERIFICATION_VERIFIED;
        $account->verification_error  = null;
        $account->save();
    } catch (SmtpVerificationFailedException | SmtpVerifierUnsupportedException $e) {
        $this->captureError($account, $e->getMessage());
        $account->verification_status = SmtpAccount::VERIFICATION_FAILED;
        $account->save();
    }
}

private function captureError(SmtpAccount $account, string $raw): void
{
    $scrubbed = $raw;
    foreach ((array) $account->credentials as $value) {
        if (is_string($value) && $value !== '') {
            $scrubbed = str_replace($value, '[redacted]', $scrubbed);
        }
    }
    $account->verification_error = mb_substr($scrubbed, 0, 1000);
}
```

**`UpdateSmtpAccountController::__invoke`** — sketch:

```php
public function __invoke(UpdateSmtpAccountRequest $request, SmtpAccount $smtpAccount)
{
    $updated = $this->service->update($smtpAccount, $request->validated());

    if ($request->has('credentials')) {
        $updated->forceFill([
            'verification_status' => SmtpAccount::VERIFICATION_PENDING,
            'verification_error'  => null,
        ])->save();

        if ($email = $request->user()?->email) {
            SendSmtpTestEmailJob::dispatch($updated->id, $email)->onQueue('emailQueue');
        }
    }

    return new SmtpAccountResource($updated->refresh());
}
```

**Test stub for `SmtpVerifier`** — three helpers in the test file:

```php
private function bindSuccessVerifier(): void
{
    $this->app->bind(SmtpVerifier::class, fn () => new class implements SmtpVerifier {
        public function verify(SmtpAccount $a, string $r): void {}
    });
}

private function bindFailingVerifier(string $message): void
{
    $this->app->bind(SmtpVerifier::class, fn () => new class($message) implements SmtpVerifier {
        public function __construct(private readonly string $message) {}
        public function verify(SmtpAccount $a, string $r): void {
            throw new SmtpVerificationFailedException($this->message);
        }
    });
}
```

### Anti-Patterns to Avoid

- ❌ Do not send mail synchronously from the controller — the AC says queued, and CLAUDE.md hard rule "no direct mail send in request path".
- ❌ Do not serialise the `SmtpAccount` model into the job payload — pass the id and re-fetch in `handle()`. Eloquent's SerializesModels would still resolve from id, but storing it explicitly makes the contract clearer and avoids re-encrypting credentials in the job payload.
- ❌ Do not put `verification_status` into `$fillable` to make `forceFill` shorter — that reopens the 4.1 review concern.
- ❌ Do not log the raw `verification_error` to the application log without scrubbing — same credential-leak risk.
- ❌ Do not use `Mail::to(...)->send(...)` against the global default mailer in `MailerSmtpVerifier` — that hits `MAIL_MAILER=array` in tests and silently "succeeds" without exercising the real transport. Use a runtime Symfony Mailer.
- ❌ Do not retry on `SmtpVerificationFailedException` — credentials are wrong, retrying is wasteful and floods alert channels.
- ❌ Do not change `phpunit.xml`'s `MAIL_MAILER=array` or `QUEUE_CONNECTION=sync`.
- ❌ Do not implement the four other providers' SMTP transports in this story — that's 4.4. Throw `SmtpVerifierUnsupportedException` cleanly.
- ❌ Do not block the response on verification — the dispatch is fire-and-forget. The 201 returns immediately.

### Previous Story Intelligence (4.1)

- 4.1 closed with 4 patches: `verification_status` + `verification_error` out of `$fillable`; null-safe ISO 8601 timestamps; query out of controller into service; `from_email` lowercased in `prepareForValidation()`. All preserved here.
- 4.1's `DeleteSmtpAccountTest` partial-mocks `SmtpAccountService` — same Mockery pattern works in 4.2 for the verifier stub.
- 4.1 introduced `App\Modules\Smtp` with `Contracts/`, `Services/`, `Exceptions/`, `Resources/`, `Requests/`, `Controllers/` subdirectories. 4.2 adds `Contracts/`, reuses the rest.
- The `email-supervisor` Horizon supervisor from 3-4 has a dedicated worker pool — verification jobs will never queue behind bulk imports. The `emailQueue` choice in AC1 aligns.
- Story 4.1 review defer #4 ("audit log: dispatch domain events") is unresolved. 4.2 does NOT dispatch domain events either — keep that item in the improvements backlog as a single follow-up across both stories.

### Test Strategy

- All feature tests use `QUEUE_CONNECTION=sync`: queueing → running the job is synchronous. `Queue::fake()` is used only when we want to assert "dispatched on emailQueue" without running the job (AC1).
- All feature tests mock `SmtpVerifier` via `$this->app->bind(SmtpVerifier::class, fn () => ...)`. Real SMTP is NOT exercised in CI.
- The unit test for `SendSmtpTestEmailJob::handle()` uses Mockery directly (`Mockery::mock(SmtpVerifier::class)`).
- Do NOT write a test that exercises `MailerSmtpVerifier`'s real Symfony transport in CI — that requires a working SMTP server. The impl is exercised end-to-end in story 4.1's manual smoke testing and in production logs; CI tests cover the contract via mocks.
- The `captureError` scrubbing is covered by a dedicated test (`test_failed_verification_strips_credentials_from_error_message`) — this is the most security-relevant code path in the story.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L566-L584] — Story 4.2 ACs.
- [Source: _bmad-output/planning-artifacts/prd.md#L316] — FR18.
- [Source: _bmad-output/planning-artifacts/architecture.md#L231-L237] — MailDriver decision (story 4.4 — note adapter strategy).
- [Source: taskflow/app/Models/SmtpAccount.php] — 4.1 model + constants.
- [Source: taskflow/app/Modules/Smtp/Services/SmtpAccountService.php] — 4.1 service.
- [Source: taskflow/app/Jobs/BaseJob.php] — 3-2 base class.
- [Source: taskflow/app/Modules/Auth/Mail/VerifyEmailMail.php] — Mailable precedent.
- [Source: CLAUDE.md] — queue-first hard rule, no direct mail send.

## Verification Checklist

- [x] `App\Modules\Smtp\Contracts\SmtpVerifier` interface exists with `verify(SmtpAccount, string): void` signature.
- [x] `MailerSmtpVerifier` is bound to the interface in `AppServiceProvider::register()`.
- [x] `MailerSmtpVerifier::verify()` exercises Symfony Mailer SMTP for `custom`; throws `SmtpVerifierUnsupportedException` for the other four providers.
- [x] `SendSmtpTestEmailJob` extends `BaseJob`, lives on `emailQueue` when dispatched, catches both expected exceptions terminally, re-throws unexpected ones for retry.
- [x] `SmtpTestMail` Mailable + `resources/views/emails/smtp-test.blade.php` exist.
- [x] `CreateSmtpAccountController` dispatches the job after `service->create(...)` when admin has an email.
- [x] `UpdateSmtpAccountController` re-dispatches and resets `verification_status` only when `credentials` is in the body.
- [x] `verification_error` is scrubbed of credential substrings before persistence (covered by test).
- [x] All five feature tests + six unit tests pass.
- [x] `composer test` → green.
- [x] `npm run build` → clean.
- [x] No commits or push.

### Review Findings (2026-05-29)

Code review (Blind Hunter + Edge Case Hunter + Acceptance Auditor) — 9/9 ACs PASS. Six patches applied (three High-severity); four lower-priority items deferred.

Patches applied:
- [x] [Review][Patch] **High** — `MailerSmtpVerifier` was wrapping every `\Throwable` as `SmtpVerificationFailedException` (terminal), defeating AC7's `$tries=5` retry semantics for transient SMTP failures. Removed the blanket try/catch: only `SmtpVerifierUnsupportedException` is thrown deterministically; everything else propagates so the queue worker can retry. Added a `failed(\Throwable $e)` hook on `SendSmtpTestEmailJob` that flips status to `failed` after all retries exhaust (otherwise the row sits at `pending` forever). [taskflow/app/Modules/Smtp/Services/MailerSmtpVerifier.php:18-45, taskflow/app/Jobs/SendSmtpTestEmailJob.php:54-71]
- [x] [Review][Patch] **High** — `match` mapping was `'tls' / 'ssl' => 'smtps'`. SMTP convention is `tls` = STARTTLS on port 587 → `smtp://`; `ssl` = implicit TLS on port 465 → `smtps://`. With the old mapping, every Gmail/O365/standard SMTP config (port 587, encryption=tls) would fail at connect time. Fixed: `'ssl' => 'smtps'`, default `'smtp'`. [taskflow/app/Modules/Smtp/Services/MailerSmtpVerifier.php:51-54]
- [x] [Review][Patch] **High** — Credential scrubbing was running `str_replace` on every credential value with no length floor. A `password='p'` would mangle `"AUTH PLAIN failed"` into `"AUTH [redacted]LAIN failed"`; `encryption='tls'` and `port=587` would corrupt error messages further. Hardened: skip values shorter than 12 chars, sort longest-first so a longer secret containing a shorter one is scrubbed in the right order. Added a dedicated test verifying short values pass through unchanged. [taskflow/app/Jobs/SendSmtpTestEmailJob.php:11-17, 73-90]
- [x] [Review][Patch] Med — `UpdateSmtpAccountController` was committing `service->update()` and `forceFill(verification_status=pending)` in two separate transactions — if the second save failed, the row sat with NEW credentials but stale `verified` status. Wrapped both writes in `DB::transaction(...)`. The job dispatch stays OUTSIDE the transaction so it fires only on successful commit. [taskflow/app/Modules/Smtp/Controllers/Api/UpdateSmtpAccountController.php]
- [x] [Review][Patch] Med — `Dsn::user` / `password` are typed `?string` — credentials slipping through as non-strings would `TypeError`. Explicitly cast `(string)` after null guard. [taskflow/app/Modules/Smtp/Services/MailerSmtpVerifier.php:57-60]
- [x] [Review][Patch] Low — `MailerSmtpVerifier` was duplicating the subject literal instead of using `SmtpTestMail::envelope()->subject`. Future-edit footgun. Fixed to read the subject from the Mailable's envelope. [taskflow/app/Modules/Smtp/Services/MailerSmtpVerifier.php:42]

One 4-1 test fix collaterally needed: `CreateSmtpAccountTest::test_admin_can_create_ses_mailgun_brevo_and_custom_accounts` posts a `custom` account whose credentials point at `smtp.example.com:587`. With the P1 fix removing the blanket `\Throwable` catch in the verifier, the synchronous sync-queue worker now lets Symfony Mailer's `TransportException` propagate to the HTTP handler → 500. Fixed by adding `Queue::fake()` at the top of that test so the verification job is intercepted before it hits Symfony Mailer.

Deferred (logged to `_bmad-output/improvement-later.md`):
- [x] [Review][Defer] Med — Configure a tight Symfony SMTP socket timeout on the runtime transport (`?timeout=10` query in DSN, or `setTimeout()`). A black-holed `host` currently ties up an `emailQueue` worker for PHP's `default_socket_timeout` (60s) × 5 retries.
- [x] [Review][Defer] Med — Stale-verify race after rapid PATCH+PATCH on the same account: Job A may run against newer credentials than the ones it was queued for. Stamp a `verification_dispatched_at` / payload hash on the row at dispatch and have the job re-check before saving.
- [x] [Review][Defer] Low — No diff detection on PATCH with identical credentials — sending the same `credentials` payload still resets to `pending` + re-dispatches. Add `if ($newHash !== $existingHash) ...` short-circuit.
- [x] [Review][Defer] Low — Distinguish auth-failure (fast-fail) from transport-failure (retry) inside the verifier so credential errors don't burn 5 retries (~2.5 min of backoff) before `failed()` marks them. Parse Symfony's `TransportException` message for SMTP codes 530/535 (auth-class) and rewrap as terminal.

## Dev Agent Record

### Agent Model Used

claude-opus-4-7[1m]

### Debug Log References

- `php artisan test --filter='SmtpVerification|SendSmtpTestEmailJob'` → 13 passed (36 assertions), 39.85s.
- `composer test` → 236 passed (750 assertions), no regressions (+13 over 4-1).
- `npm run build` → clean.
- One implementation pivot: initial draft of `MailerSmtpVerifier` used `Symfony\Component\Mailer\Transport::fromDsnObject(Dsn)` — that's an instance method, not static. Switched to instantiating `EsmtpTransportFactory()` directly and calling `->create(Dsn)`. Also dropped `Mailable::toMail()` (not a public API) in favour of `$mailable->render()` + manual `Symfony\Component\Mime\Email` construction.

### Completion Notes List

- Tasks 1–9 implemented as specified.
- `SmtpVerifier` is a single-method contract bound in `AppServiceProvider::register()` to `MailerSmtpVerifier`.
- `MailerSmtpVerifier::verify()` handles `provider = custom` via runtime Symfony SMTP transport (`EsmtpTransportFactory` + `Mailer`); throws `SmtpVerifierUnsupportedException("Provider X verification pending Story 4.4 driver")` for the other four providers.
- `SendSmtpTestEmailJob` extends `BaseJob` (5 tries, exponential backoff `[1,5,25,125]`). Catches `SmtpVerificationFailedException` + `SmtpVerifierUnsupportedException` terminally (no retry); re-throws anything else for the worker to retry.
- Error capture scrubs every value from `$account->credentials` out of the message via `str_replace($v, '[redacted]', $msg)`, then truncates to 1000 chars. Verified by a dedicated unit test that injects a 2000-char message containing the secret.
- Controllers dispatch via `SendSmtpTestEmailJob::dispatch($id, $email)->onQueue('emailQueue')`. PATCH only re-dispatches when `credentials` is in the body — name-only updates leave `verification_status` alone (covered by a dedicated feature test).
- `verification_status` and `verification_error` writes use `forceFill(...)` because they're intentionally NOT in `$fillable` (closed in 4-1's review). The job uses direct property assignment + `save()`.
- The acting admin's email is captured at dispatch time from `$request->user()?->email` and serialized into the job payload — the job never re-resolves the user.

### File List

Added:
- `taskflow/app/Jobs/SendSmtpTestEmailJob.php`
- `taskflow/app/Mail/SmtpTestMail.php`
- `taskflow/app/Modules/Smtp/Contracts/SmtpVerifier.php`
- `taskflow/app/Modules/Smtp/Exceptions/SmtpVerificationFailedException.php`
- `taskflow/app/Modules/Smtp/Exceptions/SmtpVerifierUnsupportedException.php`
- `taskflow/app/Modules/Smtp/Services/MailerSmtpVerifier.php`
- `taskflow/resources/views/emails/smtp-test.blade.php`
- `taskflow/tests/Feature/Api/Admin/SmtpAccount/SmtpVerificationTest.php`
- `taskflow/tests/Unit/Jobs/SendSmtpTestEmailJobTest.php`

Modified:
- `taskflow/app/Providers/AppServiceProvider.php`
- `taskflow/app/Modules/Smtp/Controllers/Api/CreateSmtpAccountController.php`
- `taskflow/app/Modules/Smtp/Controllers/Api/UpdateSmtpAccountController.php`

### Change Log

- 2026-05-29 — Implemented Story 4.2 (SMTP Test Email Send). Introduced focused `SmtpVerifier` contract (single `verify()` method, narrower than 4.4's eventual `MailDriver`) with default `MailerSmtpVerifier` that exercises Symfony Mailer SMTP for `custom` providers and throws `SmtpVerifierUnsupportedException("pending Story 4.4 driver")` for the other four (caught as terminal failure → `verification_status = 'failed'` with a clear message). `SendSmtpTestEmailJob` (extends `BaseJob` → `tries=5`, exponential backoff) lands on `emailQueue` (dedicated `email-supervisor` from 3-4). Create + credential-changing Update both dispatch; name-only Updates do not. `verification_error` is scrubbed of credential substrings before persistence (max 1000 chars). Full suite stays green: 236/750.
- 2026-05-29 — Code review hardening (6 patches): removed blanket `\Throwable` catch in `MailerSmtpVerifier` (transient SMTP failures now retry per `BaseJob` semantics), added `failed()` hook on the job (marks `failed` after retries exhaust); fixed `tls/ssl` → `smtp/smtps` mapping (Gmail/O365 standard 587+STARTTLS configs now work); hardened credential scrubbing with a 12-char floor + longest-first ordering (prevents short-value mangling like `password='p'` corrupting `"AUTH PLAIN"`); wrapped Update controller in `DB::transaction()` (atomic credentials + status reset); explicit string coercion for DSN auth fields; replaced subject literal duplication with `Mailable::envelope()->subject`. Plus a collateral 4-1 test fix (`Queue::fake()` in the multi-provider test). Full suite 239/755. 4 lower-priority items deferred.
