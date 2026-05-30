---
story_id: 2-5
epic_id: 2
title: Duplicate Detection on Lead Creation
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR11]
---

# Story 2.5: Duplicate Detection on Lead Creation

**Epic:** 2 — Lead Management CRM
**Phase:** 2 (MVP)

## User Story

As a **Staff user**, I want **the system to detect duplicate leads by email when I create a new one**, so that **I can choose to merge or skip rather than create duplicates**. _(FR11)_

## Acceptance Criteria

- POST `/api/v1/leads` with an email that already exists → 409 with `existing_lead` resource embedded.
- POST `/api/v1/leads?on_duplicate=merge` with the duplicate email → existing lead updated (non-null incoming values win).
- POST `/api/v1/leads?on_duplicate=skip` → no new lead created; 200 returned with the existing lead.
- POST `/api/v1/leads?on_duplicate=create_anyway` → a new lead IS created with the same email (intended for shared-domain multi-contact cases).

## Scope

- Detection key is `email` (case-insensitive). The AC mentions "configurable to phone" — logging that to improvement-later; v1 ships email-only.
- Soft-deleted duplicates are NOT considered for the dedup check (treated as gone).
- When email is absent on the incoming payload, dedup is skipped (no key to match on).

## Behaviour matrix

| Has duplicate? | `on_duplicate` | Outcome | Status |
|---|---|---|---|
| Yes | _missing_ | Conflict: return `existing_lead` | 409 |
| Yes | `merge` | Update existing with non-null fields; status-change event still fires if status differs | 200 |
| Yes | `skip` | Return existing untouched | 200 |
| Yes | `create_anyway` | Create new lead with the same email | 201 |
| No  | _any_ | Create new lead normally | 201 |

## Implementation Plan

### Exception
- `App\Modules\Leads\Exceptions\DuplicateLeadException` — carries the existing `Lead` model.

### LeadService changes
```php
public function create(array $attributes, User $creator, ?string $onDuplicate = null): Lead
```

- If `email` is present, look up existing lead by case-insensitive email (whereRaw LOWER(email) =).
- If found, branch on `$onDuplicate`:
  - `null` → throw `DuplicateLeadException($existing)`
  - `'merge'` → fill existing with non-null incoming fields and save; fires LeadStatusChanged if status differs.
  - `'skip'` → return existing untouched.
  - `'create_anyway'` → fall through to normal create.

### Controller changes
- Read `?on_duplicate=` query param, validate against allowed set (`merge|skip|create_anyway`); pass to service.
- Catch `DuplicateLeadException` → return `409` with `existing_lead` in body.
- HTTP status falls out of Laravel's JsonResource `wasRecentlyCreated` detection:
  - new model → 201
  - merge/skip → existing model → 200

### Validation
- Add `on_duplicate` query param validation in `CreateLeadRequest::rules()`: optional, must be one of the allowed strategies if present.

## Tasks

- [x] Story file + mark 2-5 in-progress
- [ ] DuplicateLeadException
- [ ] LeadService::create — duplicate detection + 4 strategies
- [ ] CreateLeadController — try/catch + status-aware response
- [ ] CreateLeadRequest — validate `on_duplicate` query param
- [ ] Feature tests:
  - duplicate_email_returns_409_with_existing_lead
  - merge_strategy_updates_existing_with_non_null_fields
  - merge_strategy_preserves_existing_values_when_payload_field_is_null
  - merge_strategy_fires_status_change_event_when_status_differs
  - skip_strategy_returns_existing_unchanged
  - create_anyway_strategy_creates_new_with_same_email
  - dedup_is_case_insensitive_on_email
  - dedup_ignores_soft_deleted_existing
  - no_dedup_when_email_absent
  - invalid_on_duplicate_strategy_returns_422
- [ ] Run suite + build
- [ ] Mark 2-5 done

## Verification Checklist

- [ ] POST with new email → 201 (new)
- [ ] POST with existing email, no strategy → 409, body has `existing_lead`
- [ ] POST `?on_duplicate=merge` with existing email → 200, fields merged
- [ ] POST `?on_duplicate=skip` with existing email → 200, no changes
- [ ] POST `?on_duplicate=create_anyway` with existing email → 201, new row inserted
- [ ] Case-insensitive matching: "ACME@example.com" matches "acme@example.com"
- [ ] Soft-deleted lead is not treated as a duplicate
- [ ] Logged improvement: phone-based detection (FR11 "configurable to phone")
- [ ] No commits.
