---
story_id: 1-5
epic_id: 1
title: User Profile Management
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR4]
---

# Story 1.5: User Profile Management

**Epic:** 1 — Foundation: Auth, Users, and RBAC
**Phase:** 1 (MVP)

## User Story

As an **authenticated user**,
I want **to view and update my profile (name, email, timezone, avatar)**,
So that **my account reflects my correct information**. _(FR4)_

## Acceptance Criteria

**Given** I am authenticated,
**When** I GET `/api/v1/users/me`,
**Then** the API returns my profile (name, email, timezone, avatar URL, role).

**Given** I PATCH `/api/v1/users/me` with new fields,
**Then** the profile is updated.
**And** if email is changed, the new email requires re-verification.

**Given** I upload an avatar via `/api/v1/users/me/avatar`,
**Then** the file is stored in S3 and the URL is returned.

## Scope Note — tenancy removed

PRD AC originally mentioned "tenant info" — that is removed (single-organization platform per the 2026-05-28 multi-tenancy removal). Profile response excludes any tenant fields.

## Verification gating

Per Story 1.2 hard rule: any authenticated route returns 403 for unverified users. All profile routes are wired under `auth:sanctum` + `verified.api`. An unverified user with a Sanctum token receives 403 `email_verification_required` on every profile endpoint.

## Implementation Plan

### API surface
- `GET    /api/v1/users/me`         — returns profile resource
- `PATCH  /api/v1/users/me`         — updates name/email/timezone; email change clears `email_verified_at` and generates a fresh `email_verification_token`, dispatches a `SendEmailVerificationJob`
- `POST   /api/v1/users/me/avatar`  — multipart `avatar` field; stores under `public/avatars/<user_id>/<filename>`; returns `{ avatar_url }`

### Data
- Migration: add `timezone` (string, default `'UTC'`) and `avatar_path` (string, nullable) columns to `users`.

### Storage
- Use `Storage::disk('public')`; URL via `Storage::url($path)`. (`config/filesystems.php` already points `public` at `storage/app/public`, served via `php artisan storage:link`.) Architecture mandates S3 for prod — swap the disk in env later.
- Old avatar is deleted on replace.
- Max upload: 2 MB; allowed mimes: `jpg, jpeg, png, gif, webp`.

### Backend additions
```
app/Modules/Users/
├── Controllers/Api/
│   ├── ShowProfileController.php       # GET  /users/me  (invokable)
│   ├── UpdateProfileController.php     # PATCH /users/me (invokable)
│   └── UploadAvatarController.php      # POST /users/me/avatar (invokable)
├── Requests/
│   ├── UpdateProfileRequest.php
│   └── UploadAvatarRequest.php
├── Resources/
│   └── UserResource.php
└── Services/
    ├── ProfileService.php              # update logic + email-change → reverification
    └── AvatarService.php               # store / delete avatar
```

### Hard rules enforced
- Controllers stay thin.
- Email-change re-verification path reuses the `SendEmailVerificationJob` from Story 1.2 — DRY.
- Avatar upload happens in request lifecycle but the actual disk write is small/fast; future work could move it to a queued job if file sizes grow.
- All routes guarded by `auth:sanctum` + `verified.api`.

## Tasks

- [x] Write story file
- [x] Mark 1-5 in-progress in sprint-status
- [ ] Migration: add `timezone`, `avatar_path` to users
- [ ] Update User model: fillable, casts, accessor `avatar_url`
- [ ] Create UserResource (shape: id, name, email, email_verified, timezone, avatar_url, roles)
- [ ] Create UpdateProfileRequest (name?, email?, timezone?)
- [ ] Create UploadAvatarRequest (avatar file)
- [ ] Create ProfileService (update + email-change-reverification)
- [ ] Create AvatarService (store + delete old)
- [ ] Create ShowProfileController, UpdateProfileController, UploadAvatarController
- [ ] Add routes in api.php under auth:sanctum + verified.api
- [ ] Write Feature tests:
  - show_returns_current_user_profile
  - show_requires_authentication
  - show_returns_403_for_unverified_user
  - update_changes_name_and_timezone
  - update_email_clears_email_verified_at_and_dispatches_verification_job
  - update_unchanged_email_does_not_trigger_reverification
  - update_rejects_duplicate_email
  - upload_avatar_stores_file_and_returns_url
  - upload_avatar_replaces_existing_avatar_and_deletes_old
  - upload_avatar_rejects_non_image
  - upload_avatar_rejects_over_2mb
- [ ] Run full test suite
- [ ] npm run build clean
- [ ] Mark 1-5 done

## Verification Checklist

- [ ] `GET /api/v1/users/me` (verified Sanctum token) → 200 with profile resource
- [ ] Same endpoint (no token) → 401
- [ ] Same endpoint (unverified user token) → 403 `email_verification_required`
- [ ] `PATCH /api/v1/users/me` with name → name updated
- [ ] `PATCH /api/v1/users/me` with new email → `email_verified_at` set to null, `email_verification_token` regenerated, job dispatched
- [ ] `PATCH /api/v1/users/me` with same email → no reverification triggered
- [ ] `PATCH /api/v1/users/me` with duplicate email → 422
- [ ] `POST /api/v1/users/me/avatar` with valid image → 200, avatar URL returned, file on disk
- [ ] Subsequent upload replaces and deletes the old file
- [ ] Non-image upload → 422
- [ ] >2 MB upload → 422
