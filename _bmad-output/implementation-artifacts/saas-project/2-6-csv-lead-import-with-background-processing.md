---
story_id: 2-6
epic_id: 2
title: CSV Lead Import with Background Processing
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR14]
---

# Story 2.6: CSV Lead Import with Background Processing

**Epic:** 2 — Lead Management CRM
**Phase:** 2 (MVP)

## User Story

As an **Admin**, I want **to import leads from a CSV file with column mapping**, so that **I can bulk-load existing contacts**. _(FR14)_

## Acceptance Criteria

- POST `/api/v1/leads/import` with a CSV file → file uploaded; `ImportLeadsJob` dispatched on `leadQueue`; response 202 with `import_id`.
- GET `/api/v1/leads/imports/{import_id}` → progress payload: `total_rows`, `processed`, `succeeded`, `failed`, `errors[]`.
- On completion: in-app notification + summary counts. _(In-app notification system doesn't exist yet — store summary in row; explicit notification is a Phase 10 task. Logged.)_
- Failed rows exportable as CSV with error reason.
- Duplicate emails **within** the CSV → each duplicate after the first is reported as failure with reason `duplicate_in_file`.

## Scope decisions

- **Column mapping**: AC mentions it; v1 uses fixed CSV header names matching `Lead` fillable columns (`name, email, phone, company, source, status, custom_fields`). User-configurable mapping logged as improvement.
- **DB-existing dedup**: passes `create_anyway` to `LeadService::create()` so existing-email leads in DB are NOT blocked. (Alternative semantics — skip or merge — logged as improvement.)
- **`custom_fields`**: accepted as a JSON-encoded string in the CSV cell; parsed and stored as JSON.
- **File location**: stored under `public` disk at `imports/<import_id>/source.csv` (architecture says S3 in prod; same pattern as Story 1.7 data export).
- **Error CSV** generated on completion under the same dir at `errors.csv`, served via a signed-or-admin download route.

## Data

### `lead_imports`
- id, requested_by_user_id, status (pending|processing|complete|failed), file_path, error_file_path (nullable), total_rows, processed, succeeded, failed (counts), error_message (nullable), started_at (nullable), completed_at (nullable), timestamps.

## API surface

```
POST /api/v1/leads/import           — multipart `file`; 202 → { import_id }   (admin)
GET  /api/v1/leads/imports/{import} — progress payload                          (admin)
GET  /api/v1/leads/imports/{import}/errors-csv — streams failed-row CSV         (admin)
```

## Backend layout

```
app/Modules/Leads/
├── Controllers/Api/
│   ├── ImportLeadsController.php       # accepts upload, dispatches job
│   ├── ShowLeadImportController.php    # returns progress resource
│   └── DownloadImportErrorsController.php
├── Requests/
│   └── ImportLeadsRequest.php          # multipart file rule
├── Resources/
│   └── LeadImportResource.php
└── Services/
    └── LeadCsvImporter.php             # streams CSV row-by-row

app/Jobs/
└── ImportLeadsJob.php                  # on leadQueue, calls importer

app/Models/
└── LeadImport.php
```

## Tasks

- [x] Story file + mark 2-6 in-progress
- [ ] Migration: lead_imports
- [ ] LeadImport model
- [ ] LeadImportResource
- [ ] ImportLeadsRequest (file, mimes:csv,txt, max ~10MB)
- [ ] LeadCsvImporter (streams via fgetcsv, tracks seen emails for in-file dedup)
- [ ] ImportLeadsJob (queue=leadQueue)
- [ ] Controllers
- [ ] Routes (admin-only POST + GET, GET errors-csv admin-only)
- [ ] Feature tests:
  - admin_can_upload_csv_and_job_is_queued_on_leadQueue
  - staff_cannot_upload_csv_returns_403
  - upload_rejects_non_csv_file
  - upload_rejects_file_over_10mb
  - import_job_creates_leads_from_csv_rows
  - import_job_reports_in_file_duplicate_emails_as_failures
  - import_job_validates_per_row_and_collects_errors
  - progress_endpoint_returns_counts_and_errors
  - errors_csv_endpoint_streams_failed_rows
- [ ] Run suite + build
- [ ] Mark 2-6 done

## Verification Checklist

- [ ] `POST /api/v1/leads/import` with a 3-row CSV → 202 + `import_id`; job lands on `leadQueue`
- [ ] After job runs: `total_rows=3`, `processed=3`, `succeeded` and `failed` add up to 3
- [ ] CSV with two rows sharing same email → second row failure has reason `duplicate_in_file`
- [ ] CSV with invalid email row → that row failure has the validator's message
- [ ] `GET .../imports/{id}/errors-csv` → CSV download with header `row,error,raw`
- [ ] No commits.
