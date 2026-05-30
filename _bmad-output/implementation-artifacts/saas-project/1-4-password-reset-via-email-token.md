---
story_id: 1-4
epic_id: 1
title: Password Reset via Email Token
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR3]
---

# Story 1.4: Password Reset via Email Token

**Epic:** 1 — Foundation: Auth, Users, and RBAC
**Phase:** 1 (MVP)

## User Story

As a **registered user who forgot my password**,
I want **to request a reset link via email and set a new password**,
So that **I can regain access**. _(FR3)_

## Acceptance Criteria

**Given** I POST `/api/v1/auth/password/forgot` with my email,
**Then** a password reset token is generated with 15-minute TTL.
**And** an email with the reset link is queued.
**And** the API returns 200 with a generic message (no leak about whether email exists).

**Given** I have a valid reset token,
**When** I POST `/api/v1/auth/password/reset` with `token`, `email`, `password`, `password_confirmation`,
**Then** the password is updated.
**And** the token is consumed (single-use).
**And** all existing Sanctum tokens for the user are revoked.

**Given** the token is expired or invalid,
**Then** the API returns 422 with a clear "invalid or expired token" error.

## Implementation Plan

### API surface
- `POST /api/v1/auth/password/forgot` — body: `{ email }`. Always returns 200 with generic message (no info leak).
- `POST /api/v1/auth/password/reset` — body: `{ email, token, password, password_confirmation }`. 200 on success; 422 on invalid token.

### Token storage
- Use Laravel's built-in `password_reset_tokens` table (created by initial Laravel migration).
- Use the `Password` broker (`Illuminate\Support\Facades\Password`) to generate / verify / consume tokens — it handles hashing, TTL, and single-use semantics.
- TTL = 15 minutes — configured in `config/auth.php` (default is 60; we override to 15 per AC).

### Backend additions
```
app/Modules/Auth/
├── Controllers/Api/
│   ├── ForgotPasswordController.php    # thin → ForgotPasswordService::send()
│   └── ResetPasswordController.php     # thin → ResetPasswordService::reset()
├── Requests/
│   ├── ForgotPasswordRequest.php       # { email }
│   └── ResetPasswordRequest.php        # { email, token, password (min 12, confirmed) }
├── Services/
│   ├── ForgotPasswordService.php       # gens token via Password broker, dispatches job
│   └── ResetPasswordService.php        # validates token, updates pwd, revokes Sanctum tokens
└── Mail/
    └── ResetPasswordMail.php

app/Jobs/
└── SendPasswordResetEmailJob.php       # dispatched on emailQueue
```

### Hard rules enforced
- Controllers stay thin.
- Forgot endpoint NEVER leaks whether an email is registered — same 200 generic response either way.
- Email send is queued on `emailQueue` (no synchronous send).
- Reset success revokes ALL of the user's Sanctum tokens (security: assume the account was compromised).
- Password rule: min 12 chars (NFR10).

### Config change
- `config/auth.php` → `passwords.users.expire = 15` (minutes).

## Tasks

- [x] Write story file
- [x] Mark 1-4 in-progress in sprint-status
- [ ] Update config/auth.php → expire = 15
- [ ] Create ForgotPasswordRequest, ResetPasswordRequest
- [ ] Create ForgotPasswordService, ResetPasswordService
- [ ] Create ForgotPasswordController, ResetPasswordController
- [ ] Create ResetPasswordMail Mailable + blade view
- [ ] Create SendPasswordResetEmailJob (queued on emailQueue)
- [ ] Add routes to routes/api.php
- [ ] Write Feature tests:
  - forgot_with_known_email_dispatches_job_returns_200
  - forgot_with_unknown_email_returns_200_generic (no info leak)
  - forgot_responses_are_identical_for_known_and_unknown_email
  - reset_with_valid_token_updates_password
  - reset_token_is_consumed_single_use
  - reset_revokes_all_sanctum_tokens
  - reset_with_invalid_token_returns_422
  - reset_with_expired_token_returns_422
  - reset_rejects_short_password (NFR10)
- [ ] Run test suite
- [ ] npm run build clean
- [ ] Mark 1-4 done

## Verification Checklist

- [ ] `POST /api/v1/auth/password/forgot` with valid email → 200 generic, job on emailQueue
- [ ] Same endpoint with unknown email → 200 generic, no job dispatched, response body identical
- [ ] `POST /api/v1/auth/password/reset` with valid token → 200, password updated, token deleted, ALL user's sanctum tokens deleted
- [ ] Invalid token → 422
- [ ] Expired token (>15 min) → 422
- [ ] Password < 12 chars → 422
