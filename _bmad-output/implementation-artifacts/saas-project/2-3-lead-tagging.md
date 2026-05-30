---
story_id: 2-3
epic_id: 2
title: Lead Tagging
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR12]
---

# Story 2.3: Lead Tagging

**Epic:** 2 — Lead Management CRM
**Phase:** 2 (MVP)

## User Story

As a **Staff user**, I want **to add and remove multiple tags on a lead**, so that **I can segment leads by attributes**. _(FR12)_

## Acceptance Criteria

- POST `/api/v1/leads/{id}/tags` with `tags: ['hot', 'enterprise']` → tags attached to the lead; tags created if they don't yet exist.
- DELETE `/api/v1/leads/{id}/tags/{tag_id}` → tag detached.
- GET `/api/v1/tags` → all tags in the system.

## Scope

- Tags are normalized (trimmed, case-insensitive matched on save). Display preserves the casing of the first occurrence.
- Attach is idempotent — re-attaching an existing tag is a no-op (no duplicate pivot rows).
- Detach is identified by tag id (the AC literally specifies `{tag_id}`).
- LeadResource's `tags` field — placeholder `[]` from 2-1 — now returns the real attached tags.

## Data

### `tags`
- id, name (string, unique, case-insensitive at app layer), timestamps.

### `lead_tag` pivot
- lead_id, tag_id (composite primary key; FKs cascade delete).

## Routes added

```
GET    /api/v1/tags                            — auth:sanctum, verified.api
POST   /api/v1/leads/{lead}/tags               — auth:sanctum, verified.api
DELETE /api/v1/leads/{lead}/tags/{tag}         — auth:sanctum, verified.api
```

## Permissions

All routes available to any authenticated, verified user (Staff + Admin can tag leads — `leads.update` permission per the seeder, but enforced at the auth + verified layer for v1).

## Backend layout

```
app/Modules/Leads/
├── Controllers/Api/
│   ├── AttachTagsToLeadController.php
│   ├── DetachTagFromLeadController.php
│   └── ListTagsController.php
├── Requests/
│   └── AttachTagsRequest.php
├── Resources/
│   └── TagResource.php
└── Services/
    └── TagService.php

app/Models/
└── Tag.php
```

## Tasks

- [x] Story file + mark 2-3 in-progress
- [ ] Migration: tags + lead_tag
- [ ] Tag model + Lead::tags relation
- [ ] TagService (findOrCreate normalized; attach idempotent; detach)
- [ ] TagResource
- [ ] Update LeadResource: replace placeholder with `TagResource::collection($this->whenLoaded('tags'))`
- [ ] Update lead controllers to eager-load tags
- [ ] AttachTagsRequest (tags array of strings, max 32 per request, length 1..64)
- [ ] Controllers: Attach / Detach / List
- [ ] Routes
- [ ] Feature tests:
  - attaching_tags_creates_them_and_links_to_lead
  - attaching_existing_tag_is_idempotent
  - attaching_with_mixed_case_normalises
  - detach_removes_pivot_row
  - detach_other_lead_tag_does_not_affect_others
  - list_tags_returns_all_with_pagination
  - show_lead_now_includes_attached_tags
  - attach_validation_rejects_empty_string_and_long_strings
- [ ] Run suite + build
- [ ] Mark 2-3 done

## Verification Checklist

- [ ] `POST /api/v1/leads/{lead}/tags` with `['hot', 'enterprise']` → 200 with full lead resource showing both tags
- [ ] Repeating the POST does not create duplicate pivot rows
- [ ] `DELETE /api/v1/leads/{lead}/tags/{tag}` → 204, tag detached from this lead only
- [ ] `GET /api/v1/tags` → 200, all tags listed
- [ ] `GET /api/v1/leads/{lead}` includes real `tags` array (was empty in 2-1)
- [ ] No commits / pushes.
