---
story_id: 1-2
epic_id: 1
title: User Registration with Email Verification
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR1, FR2]
---

# Story 1.2: User Registration with Email Verification

**Epic:** 1 — Foundation: Auth, Users, and RBAC
**Phase:** 1 (MVP)

## User Story

As a **prospective user**,
I want **to register with my email and password and verify my email**,
So that **I can access the platform**. _(FR1, FR2)_

## Acceptance Criteria

**Given** I am an unregistered user,
**When** I POST to `/api/v1/auth/register` with `name`, `email`, `password`,
**Then** a new `User` record is created with `email_verified_at = null`.
**And** a verification email is queued on `emailQueue` and sent within 60 seconds.
**And** the response returns 201 with no access token (verification required first).

**Given** I receive a verification email with a tokenized link,
**When** I click the link (which hits `/api/v1/auth/verify-email/{token}`),
**Then** `email_verified_at` is set to the current timestamp.
**And** I am redirected to the login page with a success flash.

**Given** my account is unverified,
**When** I attempt to perform any action that requires authentication,
**Then** the API returns 403 with an "email verification required" error.

## Implementation Plan

### API surface
- `POST /api/v1/auth/register` — body: `{ name, email, password, password_confirmation }`. 201 → `{ data: { user, message } }`.
- `GET /api/v1/auth/verify-email/{token}` — validates token, sets `email_verified_at`, redirects to `/login?verified=1`.

### Routing
- Laravel 11/12 has no `routes/api.php` by default — register one in `bootstrap/app.php` with `api:` and `apiPrefix: 'api/v1'` (so URLs are `/api/v1/...`). _Actually:_ pass `prefix: 'v1'` via `apiPrefix` parameter, base path will be `/api/v1` because Laravel's default is `api`. Verify via `route:list`.

### Backend module layout
```
app/Modules/Auth/
├── Controllers/Api/
│   ├── RegisterController.php          # thin → calls RegistrationService::register()
│   └── VerifyEmailController.php       # thin → calls EmailVerificationService::verify()
├── Requests/
│   └── RegisterRequest.php             # validation
├── Services/
│   ├── RegistrationService.php         # creates user, generates token, dispatches job
│   └── EmailVerificationService.php    # validates token, sets verified_at
└── Mail/
    └── VerifyEmailMail.php             # Mailable

app/Jobs/
└── SendEmailVerificationJob.php        # dispatched on emailQueue

app/Http/Middleware/
└── EnsureEmailIsVerifiedApi.php        # 403 JSON instead of Laravel's redirect

resources/views/emails/
└── verify-email.blade.php              # email template (replaced by Phase 5 template system later)
```

### Data
- Add `email_verification_token` (nullable, indexed) column to `users` table via migration.
- Token: 64-char random string (`Str::random(64)`).
- Token cleared on verification.

### Hard rules enforced
- Controller is thin (validate via FormRequest → call service → return Resource/json).
- Email send is queued on `emailQueue` — no synchronous send.
- No business logic in controller.

### Unverified-user 403 enforcement
- Build `EnsureEmailIsVerifiedApi` middleware: if `auth()->user()` exists and `!hasVerifiedEmail()`, return `response()->json(['errors' => [['code' => 'email_verification_required', 'message' => '...']]], 403)`.
- Register as named alias `verified.api`.
- Applied to all `auth:sanctum` API routes downstream (story 1.3 will add login + token; this story creates the middleware so 1.3 can use it).

## Tasks

- [x] Write story file
- [x] Mark 1-2 in-progress in sprint-status
- [ ] Add api routing in bootstrap/app.php
- [ ] Create routes/api.php with /v1/auth/register and /v1/auth/verify-email/{token}
- [ ] Add migration: add `email_verification_token` column to users
- [ ] Create RegisterRequest (validation rules)
- [ ] Create RegistrationService (user create, token generate, dispatch job)
- [ ] Create RegisterController (thin)
- [ ] Create EmailVerificationService (token lookup, verify)
- [ ] Create VerifyEmailController (thin, returns redirect)
- [ ] Create VerifyEmailMail Mailable
- [ ] Create SendEmailVerificationJob (queued, emailQueue)
- [ ] Create verify-email.blade.php email template
- [ ] Create EnsureEmailIsVerifiedApi middleware
- [ ] Register middleware alias in bootstrap/app.php
- [ ] Write Feature tests
- [ ] Run migration: php artisan migrate
- [ ] Run tests
- [ ] npm run build clean
- [ ] Commit (1-2 files only; alpha files remain unstaged per user direction)
- [ ] Mark 1-2 done in sprint-status

## Verification Checklist

- [ ] POST /api/v1/auth/register with valid body returns 201, creates user with verified_at=null
- [ ] SendEmailVerificationJob lands on emailQueue (asserted in test)
- [ ] No token in register response (verification required first)
- [ ] GET /api/v1/auth/verify-email/{token} with valid token sets verified_at, clears token, redirects
- [ ] GET /api/v1/auth/verify-email/{token} with invalid token returns 422
- [ ] Unverified user hitting auth:sanctum + verified.api gets 403 with code email_verification_required
- [ ] Password rule: min 12 chars (per NFR10 — bumped from Breeze's default 8)
- [ ] Password hashed with bcrypt cost ≥12 (Laravel default is 12)

## Notes

- Password length 12 (NFR10) — bumped from Breeze default (8). Logging: not a Breeze override (NFR was always our baseline).
- Email template is plain Blade for now; Phase 5 Template System will introduce the dynamic templates (and we'll rewrite this verification email to use the system at that time).
- Email driver in dev defaults to `log` (Laravel default) — verification emails appear in `storage/logs/laravel.log`. SMTP configured properly in Phase 4 (Story 4.1).
