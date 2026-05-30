---
story_id: 1-7
epic_id: 1
title: Organization Data Export
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [NFR26, NFR32]
---

# Story 1.7: Organization Data Export

## User Story

As an **Admin**, I want **to export all platform data as a downloadable archive**, so that **I have GDPR-compliant data portability**.

## Acceptance Criteria

- `POST /api/v1/organization/export` (admin only) → dispatches background job to `syncQueue`.
- Job compiles leads, campaigns, templates, integrations, audit logs into a ZIP archive uploaded to S3 (`public` disk locally).
- Email with a signed download URL (7-day expiration) sent on completion.
- Streaming/chunked compilation — large datasets don't exhaust memory.

## Scope

- Epic 2–7 data tables (leads, campaigns, templates, integrations) don't exist yet — the export emits empty CSVs for them so the schema is reserved.
- Tables that DO exist: users, audit_logs. These get real data.
- Each entity → its own CSV inside the ZIP.
- Stream via `League\Csv` writer or Laravel's `LazyCollection` chunking — written to a temp stream, attached to ZIP, no full-result-set in memory.

## Implementation Plan

### API
- `POST /api/v1/organization/export` — auth:sanctum + verified.api + admin. Returns 202 with `{ export_id }`.

### Data model
- `data_exports` table tracks each export: id, requested_by_user_id, status (pending|processing|complete|failed), file_path, signed_url_expires_at, requested_at, completed_at.

### Job
- `CompileDataExportJob` on `syncQueue` — opens `ZipArchive`, streams each entity's CSV, writes ZIP to `public` disk under `exports/<export_id>.zip`, updates `data_exports` row, dispatches `SendDataExportReadyEmailJob` on emailQueue.
- Memory safety: each entity exporter uses `Model::query()->lazy()->each(...)` (1000-row chunks).

### Email
- `DataExportReadyMail` with signed download URL (`URL::temporarySignedRoute('exports.download', now()->addDays(7), [...])`).

### Download endpoint
- `GET /downloads/exports/{export}` — signed-URL-protected (no auth required since the signature is the proof of identity), 410 if expired or file missing, otherwise streams the ZIP.

### Backend additions
```
app/Modules/Organization/
├── Controllers/Api/
│   ├── RequestExportController.php
│   └── DownloadExportController.php
├── Exporters/                 # per-entity CSV streaming helpers
│   ├── UsersExporter.php
│   └── AuditLogsExporter.php
├── Mail/
│   └── DataExportReadyMail.php
└── Services/
    └── DataExportService.php  # orchestrates job dispatch + row state

app/Jobs/
└── CompileDataExportJob.php
```

## Tasks

- [x] Story file + mark in-progress
- [ ] Migration for data_exports table
- [ ] DataExport model
- [ ] UsersExporter + AuditLogsExporter (placeholder exporters for leads/campaigns/templates/integrations)
- [ ] DataExportService (creates row + dispatches job)
- [ ] CompileDataExportJob (zip + upload + dispatch email job)
- [ ] DataExportReadyMail + blade view
- [ ] RequestExportController (POST /organization/export)
- [ ] DownloadExportController (GET signed download URL)
- [ ] Routes (admin-only POST, signed-only GET)
- [ ] Feature tests
- [ ] Mark 1-7 done
