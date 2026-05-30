---
story_id: 2-1
epic_id: 2
title: Lead CRUD with Notes and Custom Fields
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR8]
---

# Story 2.1: Lead CRUD with Notes and Custom Fields

**Epic:** 2 — Lead Management CRM
**Phase:** 2 (MVP)

## User Story

As a **Staff user**, I want **to create, read, update, and delete leads with full contact details, notes, and custom fields**, so that **I can manage my pipeline**. _(FR8)_

## Acceptance Criteria

- POST `/api/v1/leads` with `name`, `email`, `phone`, `company`, `source`, `custom_fields` → 201, Lead resource, `created_by` set to my user id.
- GET `/api/v1/leads/{id}` → lead with notes, tags, and status history (tags arrive in 2-3 — empty array for now).
- POST `/api/v1/leads/{id}/notes` with `body` → Note appended, author = current user.
- PATCH `/api/v1/leads/{id}` → updated; if `status` changed, a `LeadStatusChanged` event fires and a row is appended to `lead_status_histories`.
- DELETE `/api/v1/leads/{id}` → soft-deleted.

## Scope notes

- **Tags** are a 2-3 deliverable; LeadResource returns `tags: []` here.
- **Pipelines** are a 2-2 deliverable; status is a plain string column. Default on create = `new`.
- **Filtering / listing** is a 2-4 deliverable; this story doesn't add the index endpoint.
- **Duplicate detection** is a 2-5 deliverable.

## Permissions

- POST/GET/PATCH `/api/v1/leads` → any authenticated, verified user (Staff has `leads.create/update/view`, Admin has all).
- DELETE `/api/v1/leads/{lead}` → admin only (Staff seed lacks `leads.delete`). Enforced via the `admin` middleware.

## Routes added

```
POST   /api/v1/leads                        — auth:sanctum, verified.api
GET    /api/v1/leads/{lead}                 — auth:sanctum, verified.api
PATCH  /api/v1/leads/{lead}                 — auth:sanctum, verified.api
DELETE /api/v1/leads/{lead}                 — auth:sanctum, verified.api, admin
POST   /api/v1/leads/{lead}/notes           — auth:sanctum, verified.api
```

## Data

### `leads`
- id, name, email (nullable, indexed), phone (nullable), company (nullable), source (enum: manual/api/webhook/csv, default 'manual'), status (string, default 'new'), custom_fields (JSON), created_by (foreign key → users), softDeletes, timestamps.

### `lead_notes`
- id, lead_id, user_id (author), body, timestamps.

### `lead_status_histories`
- id, lead_id, from_status (nullable for initial), to_status, changed_by (nullable for system changes), changed_at.

## Backend layout

```
app/Modules/Leads/
├── Controllers/Api/
│   ├── CreateLeadController.php
│   ├── ShowLeadController.php
│   ├── UpdateLeadController.php
│   ├── DeleteLeadController.php
│   └── CreateLeadNoteController.php
├── Requests/
│   ├── CreateLeadRequest.php
│   ├── UpdateLeadRequest.php
│   └── CreateLeadNoteRequest.php
├── Resources/
│   ├── LeadResource.php
│   ├── LeadNoteResource.php
│   └── LeadStatusHistoryResource.php
└── Services/
    ├── LeadService.php
    └── LeadNoteService.php

app/Models/
├── Lead.php
├── LeadNote.php
└── LeadStatusHistory.php

app/Events/
└── LeadStatusChanged.php

app/Listeners/
└── LogLeadStatusChange.php  (writes lead_status_histories on the event)
```

## Hard rules enforced

- Controllers are thin (FormRequest → Service → Resource).
- LeadService dispatches the `LeadStatusChanged` event on status change; the listener writes history (single-responsibility).
- Soft delete + foreign-key cascade for notes/histories.

## Tasks

- [x] Story file + mark 2-1 in-progress + epic-2 in-progress
- [ ] Migration: leads + lead_notes + lead_status_histories
- [ ] Models with relations
- [ ] Event + listener
- [ ] Requests, Services, Resources, Controllers
- [ ] Routes
- [ ] Feature tests:
  - create_lead_persists_record_with_created_by_set
  - create_lead_emits_initial_status_history_row
  - show_lead_returns_notes_and_status_history
  - update_lead_fires_status_changed_event_when_status_changes
  - update_lead_does_not_fire_event_when_status_unchanged
  - delete_lead_soft_deletes_admin_only
  - delete_lead_returns_403_for_staff
  - create_lead_note_persists_with_author
  - all_endpoints_require_auth_and_verification
- [ ] Run test suite + npm build clean
- [ ] Mark 2-1 done

## Verification Checklist

- [ ] `POST /api/v1/leads` valid body → 201, `created_by` = current user id, initial status history row inserted
- [ ] `GET /api/v1/leads/{id}` includes `notes`, `tags` (empty), `status_history`
- [ ] `PATCH /api/v1/leads/{id}` updating `status` → `LeadStatusChanged` event fired; new row in lead_status_histories
- [ ] Same PATCH without status change → no event
- [ ] `DELETE /api/v1/leads/{id}` as admin → 204, soft-deleted
- [ ] DELETE as staff → 403
- [ ] `POST /api/v1/leads/{id}/notes` → 201, note row with `user_id` = current user id
- [ ] No commits / no pushes (per user direction)
