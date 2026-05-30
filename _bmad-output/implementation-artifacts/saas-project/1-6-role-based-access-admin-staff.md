---
story_id: 1-6
epic_id: 1
title: Role-Based Access (Admin / Staff)
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR5, FR6]
---

# Story 1.6: Role-Based Access (Admin / Staff)

## User Story

As a **platform Admin**, I want **two role tiers enforced across the platform with the ability to invite and manage Staff users**, so that **permissions are aligned with responsibilities**. _(FR5, FR6)_

## Acceptance Criteria

- Spatie Permission installed; roles seeder creates `admin` and `staff` with default permission sets.
- First registering user is auto-assigned `admin` (bootstrap).
- Admin can POST `/api/v1/users/invite` with `email`, `role` → user created with role; invitation email queued.
- Staff calling the invite endpoint → 403.
- Admin can PATCH `/api/v1/users/{id}` to change a user's role or deactivate them; change persists and an audit log entry is written.

## Scope decisions

- "Deactivate" → boolean column `is_active` on users (default `true`); inactive users can't login (LoginService check added).
- "Audit log" → minimal `audit_logs` table now; cross-cutting story C.1 will expand listing/filter UI later.
- Invitation flow → invited user is created with a long random password they don't know; same flow as password-reset issues a 7-day reset token and emails them — they click, set password, log in.

## Tasks

- [x] Story file written, sprint-status: 1-6 → in-progress
- [ ] Migration: add `is_active` to users; create `audit_logs` table
- [ ] RolesAndPermissionsSeeder (`admin`, `staff`) — registered in DatabaseSeeder
- [ ] Update RegistrationService → first user gets `admin`; rest default to `staff`
- [ ] Update LoginService → reject inactive users with same generic 401
- [ ] AuditService (writes audit entries)
- [ ] InviteUserRequest, InviteUserService, InviteUserController
- [ ] UpdateUserRequest, UpdateUserService, UpdateUserController (admin only — role:admin)
- [ ] SendInvitationJob + InvitationMail + emails/invitation.blade.php
- [ ] Routes — `role:admin` middleware
- [ ] Tests
- [ ] Mark 1-6 done
