---
story_id: 2-4
epic_id: 2
title: Lead Filtering and Sorting
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR13]
---

# Story 2.4: Lead Filtering and Sorting

**Epic:** 2 — Lead Management CRM
**Phase:** 2 (MVP)

## User Story

As a **Staff user**, I want **to filter and sort leads by any field**, so that **I can find and work specific subsets of my pipeline**. _(FR13)_

## Acceptance Criteria

- `GET /api/v1/leads?status=Qualified&tags=hot&sort=-created_at` → paginated list, filtered by status, filtered by tags, sorted by `created_at` desc.
- `?search=acme` → results match against `name`, `email`, `company`, `phone` fields.
- `?fields=id,name,email,status` → response includes ONLY those fields per lead.

## Filters supported

| Query | Behaviour |
|---|---|
| `status=<key>` | Exact match on lead.status |
| `source=<value>` | Exact match on lead.source (manual/api/webhook/csv) |
| `tags=hot,enterprise` (csv) or `tags[]=hot&tags[]=enterprise` | Leads tagged with ANY of the listed tags (case-insensitive on tag name) |
| `search=acme` | LIKE %term% across `name`, `email`, `company`, `phone` |
| `created_from=<ISO date>` / `created_to=<ISO date>` | Bounds on `created_at` |

## Sorting

- `sort=field` ascending; `sort=-field` descending.
- Allowed fields: `created_at`, `updated_at`, `name`, `email`, `status`.
- Default: `-created_at`.

## Pagination

- `per_page` default 25, max 100.
- Returns paginated payload via Laravel's `paginate()` — wraps the resource collection.

## Fields projection

- `fields=id,name,email,status` → LeadResource returns ONLY those keys for each lead.
- Allowed keys mirror LeadResource output: `id`, `name`, `email`, `phone`, `company`, `source`, `status`, `custom_fields`, `created_by`, `created_at`, `updated_at`, `tags`, `notes`, `status_history`.
- Notes/status_history/tags are heavy relationships — they're only loaded when explicitly requested in `fields` (saves a query for the common list-view).

## Backend additions

```
app/Modules/Leads/
├── Controllers/Api/
│   └── ListLeadsController.php
├── Requests/
│   └── ListLeadsRequest.php
└── Services/
    └── LeadQueryService.php  # builds the Eloquent query from validated params
```

Resource update: `LeadResource::toArray()` filters its output keys via `$request->query('fields')` when present.

## Tasks

- [x] Story file + mark 2-4 in-progress
- [ ] ListLeadsRequest (validates query params)
- [ ] LeadQueryService
- [ ] ListLeadsController
- [ ] LeadResource: field projection
- [ ] Route: `GET /api/v1/leads` (auth:sanctum + verified.api)
- [ ] Feature tests:
  - list_returns_paginated_results
  - status_filter
  - source_filter
  - search_matches_name_email_company_phone
  - tag_filter_or_logic
  - sort_asc_and_desc_for_each_allowed_field
  - default_sort_is_created_at_desc
  - per_page_clamped_to_100
  - fields_projection_returns_only_requested_keys
  - fields_projection_with_relationships
  - invalid_sort_returns_422
  - created_from_to_bounds_work
  - endpoint_requires_auth_and_verified
- [ ] Run suite + build
- [ ] Mark 2-4 done

## Verification Checklist

- [ ] `GET /api/v1/leads` → 200, paginated payload
- [ ] `?status=qualified` → only qualified leads
- [ ] `?tags=hot,enterprise` → leads tagged with either
- [ ] `?search=acme` → matches name/email/company/phone (case-insensitive contains)
- [ ] `?sort=-created_at` → desc by created_at; `?sort=name` → asc by name
- [ ] `?fields=id,name` → response shows only id + name on each lead
- [ ] `?per_page=500` → effectively capped at 100
- [ ] No commits.
