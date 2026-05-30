---
story_id: 1-3
epic_id: 1
title: User Login and Sanctum Token Issuance
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR7]
---

# Story 1.3: User Login and Sanctum Token Issuance

**Epic:** 1 — Foundation: Auth, Users, and RBAC
**Phase:** 1 (MVP)

## User Story

As a **registered user**,
I want **to log in with email and password and receive an API token**,
So that **I can authenticate API requests**. _(FR7)_

## Acceptance Criteria

**Given** I am verified and registered,
**When** I POST to `/api/v1/auth/login` with valid credentials,
**Then** the API returns 200 with a Sanctum token.
**And** the token is recorded in the `personal_access_tokens` table.

**Given** I POST invalid credentials,
**Then** the API returns 401 with a generic "invalid credentials" message (no info leak about whether email exists).

**Given** I am logged in,
**When** I POST to `/api/v1/auth/logout`,
**Then** the current token is revoked and subsequent requests with that token return 401.

## Implementation Plan

### API surface
- `POST /api/v1/auth/login` — body: `{ email, password }`. 200 → `{ data: { user, token, token_type: 'Bearer' } }` or 401.
- `POST /api/v1/auth/logout` (auth:sanctum) — 204 No Content, current token deleted.

### Verification policy
- Login itself does NOT require email verification — allow login for unverified users so they can request resend / view status.
- Tokens issued can authenticate the user but `verified.api` middleware on protected routes returns 403 until the email is verified. (Wired in 1-2; reused here.)
- Logout does not require `verified.api` (a user must be able to log out even if unverified).

### Backend additions
```
app/Modules/Auth/
├── Controllers/Api/
│   ├── LoginController.php             # thin → LoginService::login(), returns token
│   └── LogoutController.php            # thin → deletes currentAccessToken()
├── Requests/
│   └── LoginRequest.php                # { email, password } validation
└── Services/
    └── LoginService.php                # verifies creds, issues Sanctum token
```

### User model
- Add Laravel Sanctum's `HasApiTokens` trait so `createToken()` is available.

### Hard rules enforced
- Controllers stay thin.
- LoginService uses `Hash::check()` (constant-time) to avoid timing-attack info leak.
- Same generic error message returned for unknown-email and wrong-password — no info leak.
- No `auth()->attempt()` (which sets a session) — we issue tokens explicitly.

## Tasks

- [x] Write story file
- [x] Mark 1-3 in-progress in sprint-status
- [ ] Add `HasApiTokens` trait to User model
- [ ] Create LoginRequest
- [ ] Create LoginService (verifies creds, issues Sanctum token)
- [ ] Create LoginController (thin)
- [ ] Create LogoutController (thin)
- [ ] Add login route + logout route (auth:sanctum) to routes/api.php
- [ ] Write Feature tests:
  - login_with_valid_creds_returns_token
  - login_token_stored_in_personal_access_tokens
  - login_with_unknown_email_returns_401_generic
  - login_with_wrong_password_returns_401_generic
  - login_message_is_identical_for_unknown_and_wrong (no info leak)
  - logout_revokes_current_token
  - logout_requires_auth
  - unverified_user_can_login_but_protected_routes_return_403
- [ ] Run test suite
- [ ] npm run build clean
- [ ] Mark 1-3 done

## Verification Checklist

- [ ] `POST /api/v1/auth/login` with valid creds → 200 + Sanctum token in response
- [ ] Token row exists in `personal_access_tokens` (asserted by DB query)
- [ ] Unknown email → 401, error message "Invalid credentials"
- [ ] Wrong password → 401, same exact message (no info leak about whether email exists)
- [ ] `POST /api/v1/auth/logout` (Bearer token) → 204, then same token returns 401 on subsequent calls
- [ ] Logout without auth header → 401
- [ ] Unverified user can login (token issued), but hitting a `verified.api`-protected route returns 403
