---
story_id: 2-2
epic_id: 2
title: Lead Pipelines and Statuses
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR9]
---

# Story 2.2: Lead Pipelines and Statuses

**Epic:** 2 — Lead Management CRM
**Phase:** 2 (MVP)

## User Story

As an **Admin**, I want **to configure lead pipelines with stages and default lead statuses**, so that **the team's workflow is reflected in the system**. _(FR9)_

## Acceptance Criteria

- Migration runs → seeder runs → a default pipeline exists with stages: **New, Contacted, Qualified, Converted, Rejected**.
- PATCH `/api/v1/pipelines/{id}` with `stages: [...]` → pipeline stages updated.
- Lead changes status → `LeadStatusChanged` event fires (already wired in 2-1) AND an entry is appended to `lead_status_histories` (already wired in 2-1 via the listener).

## Scope notes

- **Single-pipeline MVP**: this story creates one `default` pipeline. Multi-pipeline support is a later concern.
- Stages stored as JSON on the pipeline row. Each stage is `{ key, label, order }`.
- Lead `status` field validates against the default pipeline's stage keys at create/update time.
- Admin-only stage editing (Spatie role `admin` via `admin` middleware).

## Data

### `pipelines`
- id, name, slug (unique), stages (JSON), is_default (boolean), timestamps.

### Default pipeline JSON
```json
[
  { "key": "new",        "label": "New",        "order": 1 },
  { "key": "contacted",  "label": "Contacted",  "order": 2 },
  { "key": "qualified",  "label": "Qualified",  "order": 3 },
  { "key": "converted",  "label": "Converted",  "order": 4 },
  { "key": "rejected",   "label": "Rejected",   "order": 5 }
]
```

## Routes added

```
GET    /api/v1/pipelines              — auth:sanctum, verified.api
GET    /api/v1/pipelines/{pipeline}   — auth:sanctum, verified.api
PATCH  /api/v1/pipelines/{pipeline}   — auth:sanctum, verified.api, admin
```

## Validation rules

- `UpdatePipelineRequest`: `stages` is an array of objects, each with `key` (string, lowercase, unique within set), `label` (string), `order` (int).
- `CreateLeadRequest` / `UpdateLeadRequest`: `status` must be one of the default pipeline's current stage keys. (We bind on the default pipeline since v1 has a single pipeline.)

## Backend layout

```
app/Modules/Pipelines/
├── Controllers/Api/
│   ├── ListPipelinesController.php
│   ├── ShowPipelineController.php
│   └── UpdatePipelineController.php
├── Requests/
│   └── UpdatePipelineRequest.php
├── Resources/
│   └── PipelineResource.php
└── Services/
    └── PipelineService.php

app/Models/
└── Pipeline.php

database/seeders/
└── PipelinesSeeder.php   (chained from RolesAndPermissionsSeeder so test baseline gets it too)
```

## Tasks

- [x] Story file + mark 2-2 in-progress
- [ ] Migration: pipelines table
- [ ] Pipeline model + `getDefault()` helper + `stageKeys()` accessor
- [ ] PipelinesSeeder + chain it from RolesAndPermissionsSeeder
- [ ] PipelineResource
- [ ] PipelineService (update stages with audit log entry)
- [ ] UpdatePipelineRequest (stages array shape)
- [ ] Controllers: List / Show / Update
- [ ] Routes
- [ ] Tighten CreateLeadRequest + UpdateLeadRequest: `status` must be in `Pipeline::default()->stageKeys()`
- [ ] Feature tests:
  - default_pipeline_exists_after_seed
  - list_pipelines_returns_default
  - admin_can_update_stages
  - staff_cannot_update_stages_returns_403
  - update_writes_audit_log
  - update_rejects_duplicate_keys
  - lead_status_validates_against_pipeline_stages (422 on bogus)
- [ ] Run suite + build
- [ ] Mark 2-2 done

## Verification Checklist

- [ ] After test seed: `pipelines` table has exactly one row with `is_default=true` and the 5 stages.
- [ ] `GET /api/v1/pipelines` (verified user) → 200 list with the default.
- [ ] `PATCH /api/v1/pipelines/{id}` (admin) with new stages array → 200, stages saved, audit log row written.
- [ ] Same PATCH as staff → 403.
- [ ] `POST /api/v1/leads` with `status=totally-bogus` → 422.
- [ ] `POST /api/v1/leads` with `status=qualified` → 201.
- [ ] No commits / pushes.
