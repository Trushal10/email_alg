---
stepsCompleted:
  - step-01-validate-prerequisites
  - step-02-design-epics
  - step-03-write-stories
  - step-04-acceptance-criteria
  - step-05-coverage-map
inputDocuments:
  - _bmad-output/planning-artifacts/product-brief-bmad-project.md
  - _bmad-output/planning-artifacts/product-brief-bmad-project-distillate.md
  - _bmad-output/planning-artifacts/prd.md
  - _bmad-output/planning-artifacts/architecture.md
project_name: 'bmad-project'
user_name: 'Mototive'
date: '2026-05-28'
status: 'draft'
notes:
  - 'Updated 2026-05-28 to remove multi-tenancy. Epic 1 reduced to 7 stories; Epic 12 reduced to 4 stories. Tenant Isolation Test Suite cross-cutting story removed.'
---

# bmad-project — Epic Breakdown

## Overview

This document decomposes the PRD requirements (FR1–FR54, NFR1–NFR32) and the architectural decisions into 12 epics aligned with the phase roadmap. Each epic contains user stories with Given/When/Then acceptance criteria suitable for direct implementation by the developer agent.

## Requirements Inventory

### Functional Requirements

- FR1–FR7: Authentication & User Management
- FR8–FR15: Lead Management CRM
- FR16–FR22: SMTP Management
- FR23–FR26: Email Templates
- FR27–FR34: Email Sending Engine
- FR35–FR39: Integration Engine
- FR40–FR43: Automation Workflows
- FR44–FR47: Campaigns
- FR48: Analytics Dashboard
- FR49–FR51: API Platform
- FR52–FR54: Subscription & Billing

### Non-Functional Requirements

- NFR1–NFR5: Performance
- NFR6–NFR11: Security
- NFR12–NFR15: Scalability
- NFR16–NFR19: Reliability
- NFR20–NFR22: Usability & Accessibility
- NFR23–NFR25: Integration
- NFR26–NFR28: Compliance
- NFR29–NFR32: Operations

### Additional Requirements (Architecture)

- Standardized integration quad pattern (Connector + Service + Mapper + WebhookHandler)
- Mandated folder structure (backend and frontend)
- Anti-patterns enforced via code review checklist
- API versioning at the URL (`/api/v1/...`)
- Audit log table written via Eloquent event observer
- Single system-wide suppression list
- Multi-provider email via `MailDriver` interface

### UX Design Requirements

_(No formal UX spec exists for v1. UX requirements are derived from the user journeys in the PRD. A UX design pass is recommended before Phase 2 to formalize component patterns.)_

### FR Coverage Map

| Requirement | Epic | Stories |
|---|---|---|
| FR1–FR7 | Epic 1 | 1.2–1.6 |
| FR8–FR15 | Epic 2 | 2.1–2.8 |
| FR16–FR22 | Epic 4 | 4.1–4.7 |
| FR23–FR26 | Epic 5 | 5.1–5.5 |
| FR27–FR34 | Epic 6 | 6.1–6.8 |
| FR35–FR39 | Epic 7 | 7.1–7.5 |
| FR40–FR43 | Epic 8 | 8.1–8.5 |
| FR44–FR47 | Epic 9 | 9.1–9.5 |
| FR48 | Epic 10 | 10.1–10.5 |
| FR49–FR51 | Epic 11 | 11.1–11.4 |
| FR52–FR54 | Epic 12 | 12.1–12.4 |
| NFR32 (data export) | Epic 1 | 1.7 |
| NFR1–NFR5 (perf) | Cross-cutting, validated in Epic 6, 10 |
| NFR6–NFR11 (security) | Epic 1 (auth), Epic 4 (encryption), Epic 7 (HMAC) |
| NFR12–NFR15 (scale) | Epic 3 (queue scaling), Architecture |
| NFR16–NFR19 (reliability) | Epic 3, Epic 6 |
| NFR20–NFR22 (a11y) | Cross-cutting (every UI story) |
| NFR23–NFR25 (integration) | Epic 7, Epic 11 |
| NFR26–NFR28 (compliance) | Epic 6 (unsubscribe), Epic 1 (data export) |
| NFR29–NFR31 (ops) | Epic 3, Architecture |

## Epic List

1. **Epic 1 — Foundation: Auth, Users, and RBAC**
2. **Epic 2 — Lead Management CRM**
3. **Epic 3 — Queue & Background Processing Infrastructure**
4. **Epic 4 — SMTP Management**
5. **Epic 5 — Email Template System**
6. **Epic 6 — Email Sending Engine**
7. **Epic 7 — Third-Party Integration Engine**
8. **Epic 8 — Automation Workflow Engine** (Post-MVP)
9. **Epic 9 — Campaign System** (Post-MVP)
10. **Epic 10 — Analytics Dashboard** (Post-MVP)
11. **Epic 11 — Public API Platform** (Post-MVP)
12. **Epic 12 — Subscription & Billing** (Post-MVP)

---

## Epic 1: Foundation — Auth, Users, and RBAC

**Goal:** Stand up the platform's core: Laravel 11 + Vue 3 scaffolding, Sanctum authentication, role-based access (Admin / Staff), and the user lifecycle that every subsequent epic depends on.

**Phase:** 1 (MVP)

### Story 1.1: Project Scaffold and Initial Repository

As a **developer**,
I want **the Laravel 11 backend and Vue 3 frontend projects scaffolded with the mandated folder structure**,
So that **all subsequent work has a consistent foundation**.

**Acceptance Criteria:**

**Given** a fresh repository,
**When** the scaffold is complete,
**Then** the backend has the directory tree from architecture.md §5 (`app/Modules/`, `app/Services/`, `app/Repositories/`, `app/Jobs/`, `app/Events/`, `app/Listeners/`, `app/Integrations/`, `app/Helpers/`, `app/Traits/`).
**And** the frontend has the directory tree from architecture.md §5 (`src/components/`, `src/pages/`, `src/layouts/`, `src/stores/`, `src/router/`, `src/services/`, `src/composables/`).
**And** `composer install` and `npm install` complete without errors.
**And** `php artisan serve` and `npm run dev` both start successfully.
**And** Laravel Breeze (API stack) is installed.
**And** Sanctum is installed and configured.
**And** Spatie Laravel Permission is installed.

### Story 1.2: User Registration with Email Verification

As a **prospective user**,
I want **to register with my email and password and verify my email**,
So that **I can access the platform**. _(FR1, FR2)_

**Acceptance Criteria:**

**Given** I am an unregistered user,
**When** I POST to `/api/v1/auth/register` with `name`, `email`, `password`,
**Then** a new `User` record is created with `email_verified_at = null`.
**And** a verification email is queued on `emailQueue` and sent within 60 seconds.
**And** the response returns 201 with no access token (verification required first).

**Given** I receive a verification email with a tokenized link,
**When** I click the link (which hits `/api/v1/auth/verify-email/{token}`),
**Then** `email_verified_at` is set to the current timestamp.
**And** I am redirected to the login page with a success flash.

**Given** my account is unverified,
**When** I attempt to perform any action that requires authentication,
**Then** the API returns 403 with an "email verification required" error.

### Story 1.3: User Login and Sanctum Token Issuance

As a **registered user**,
I want **to log in with email and password and receive an API token**,
So that **I can authenticate API requests**. _(FR7)_

**Acceptance Criteria:**

**Given** I am verified and registered,
**When** I POST to `/api/v1/auth/login` with valid credentials,
**Then** the API returns 200 with a Sanctum token.
**And** the token is recorded in the `personal_access_tokens` table.

**Given** I POST invalid credentials,
**Then** the API returns 401 with a generic "invalid credentials" message (no info leak about whether email exists).

**Given** I am logged in,
**When** I POST to `/api/v1/auth/logout`,
**Then** the current token is revoked and subsequent requests with that token return 401.

### Story 1.4: Password Reset via Email Token

As a **registered user who forgot my password**,
I want **to request a reset link via email and set a new password**,
So that **I can regain access**. _(FR3)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/auth/password/forgot` with my email,
**Then** a password reset token is generated with 15-minute TTL.
**And** an email with the reset link is queued.
**And** the API returns 200 with a generic message (no leak about whether email exists).

**Given** I have a valid reset token,
**When** I POST `/api/v1/auth/password/reset` with `token`, `email`, `password`, `password_confirmation`,
**Then** the password is updated.
**And** the token is consumed (single-use).
**And** all existing Sanctum tokens for the user are revoked.

**Given** the token is expired or invalid,
**Then** the API returns 422 with a clear "invalid or expired token" error.

### Story 1.5: User Profile Management

As an **authenticated user**,
I want **to view and update my profile (name, email, timezone, avatar)**,
So that **my account reflects my correct information**. _(FR4)_

**Acceptance Criteria:**

**Given** I am authenticated,
**When** I GET `/api/v1/users/me`,
**Then** the API returns my profile (name, email, timezone, avatar URL, role).

**Given** I PATCH `/api/v1/users/me` with new fields,
**Then** the profile is updated.
**And** if email is changed, the new email requires re-verification.

**Given** I upload an avatar via `/api/v1/users/me/avatar`,
**Then** the file is stored in S3 and the URL is returned.

### Story 1.6: Role-Based Access (Admin / Staff)

As a **platform Admin**,
I want **two role tiers enforced across the platform with the ability to invite and manage Staff users**,
So that **permissions are aligned with responsibilities**. _(FR5, FR6)_

**Acceptance Criteria:**

**Given** Spatie Permission is installed,
**When** the roles seeder runs,
**Then** two roles exist: `admin`, `staff`.
**And** each role has its default permission set.

**Given** the first user registers,
**Then** they are assigned the `admin` role automatically (bootstrap admin).

**Given** I am an Admin,
**When** I POST `/api/v1/users/invite` with `email` and `role`,
**Then** a new user is created with the assigned role.
**And** an invitation email is sent with a one-time link to set their password.

**Given** I am a Staff user,
**When** I attempt to invite another user,
**Then** the API returns 403.

**Given** I am an Admin,
**When** I PATCH `/api/v1/users/{id}` to change a user's role or PATCH `/api/v1/users/{id}` to deactivate,
**Then** the change persists and an audit log entry is created.

### Story 1.7: Organization Data Export

As an **Admin**,
I want **to export all platform data as a downloadable archive**,
So that **I have GDPR-compliant data portability**. _(NFR26, NFR32)_

**Acceptance Criteria:**

**Given** I am an Admin,
**When** I POST `/api/v1/organization/export`,
**Then** a background job is dispatched to `syncQueue`.
**And** the job compiles leads, campaigns, templates, integrations, audit logs into a ZIP archive uploaded to S3.
**And** I receive an email with a signed download URL (7-day expiration) when complete.

**Given** the data set has 100k+ leads,
**When** the export runs,
**Then** it streams data in batches (no memory exhaustion).

---

## Epic 2: Lead Management CRM

**Goal:** Deliver a full-featured lead management CRM — lead CRUD, pipelines, statuses, sources, duplicate detection, tagging, filtering, CSV import, and webhook ingestion — as the first user-facing feature on top of the foundation.

**Phase:** 2 (MVP)

### Story 2.1: Lead CRUD with Notes and Custom Fields

As a **Staff user**,
I want **to create, read, update, and delete leads with full contact details, notes, and custom fields**,
So that **I can manage my pipeline**. _(FR8)_

**Acceptance Criteria:**

**Given** I am authenticated as Staff,
**When** I POST `/api/v1/leads` with `name`, `email`, `phone`, `company`, `source`, `custom_fields` (JSON),
**Then** a Lead is created with `created_by` set to my user id.
**And** the response is 201 with the Lead resource.

**Given** I GET `/api/v1/leads/{id}`,
**Then** I receive the lead with notes, tags, and status history.

**Given** I POST `/api/v1/leads/{id}/notes` with `body`,
**Then** a Note is appended to the lead with my user id as author.

**Given** I PATCH `/api/v1/leads/{id}`,
**Then** the lead is updated and a status-change event fires if `status` changed.

**Given** I DELETE `/api/v1/leads/{id}`,
**Then** the lead is soft-deleted.

### Story 2.2: Lead Pipelines and Statuses

As an **Admin**,
I want **to configure lead pipelines with stages and default lead statuses**,
So that **the team's workflow is reflected in the system**. _(FR9)_

**Acceptance Criteria:**

**Given** the migration runs,
**When** the seeder runs,
**Then** a default pipeline exists with stages: New, Contacted, Qualified, Converted, Rejected.

**Given** I PATCH `/api/v1/pipelines/{id}` with `stages: [...]`,
**Then** the pipeline's stages are updated.

**Given** a lead changes status,
**Then** a `LeadStatusChanged` event is fired (for downstream automation listeners).
**And** an entry is appended to the lead's `status_history`.

### Story 2.3: Lead Tagging

As a **Staff user**,
I want **to add and remove multiple tags on a lead**,
So that **I can segment leads by attributes**. _(FR12)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/leads/{id}/tags` with `tags: ['hot', 'enterprise']`,
**Then** the tags are attached to the lead (created if they don't exist).

**Given** I DELETE `/api/v1/leads/{id}/tags/{tag_id}`,
**Then** the tag is detached.

**Given** I GET `/api/v1/tags`,
**Then** I receive all tags in the system.

### Story 2.4: Lead Filtering and Sorting

As a **Staff user**,
I want **to filter and sort leads by any field**,
So that **I can find and work specific subsets of my pipeline**. _(FR13)_

**Acceptance Criteria:**

**Given** I GET `/api/v1/leads?status=Qualified&tags=hot&sort=-created_at`,
**Then** I receive a paginated list filtered by status and tags, sorted by `created_at` descending.

**Given** I include `?search=acme`,
**Then** results match against `name`, `email`, `company`, `phone` fields.

**Given** I include `?fields=id,name,email,status`,
**Then** the response includes only those fields.

### Story 2.5: Duplicate Detection on Lead Creation

As a **Staff user**,
I want **the system to detect duplicate leads by email when I create a new one**,
So that **I can choose to merge or skip rather than create duplicates**. _(FR11)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/leads` with an email that already exists,
**Then** the API returns 409 with `existing_lead` resource embedded.

**Given** I POST `/api/v1/leads?on_duplicate=merge` with the duplicate email,
**Then** the existing lead is updated with the new field values (non-null wins).

**Given** I POST `/api/v1/leads?on_duplicate=skip`,
**Then** no new lead is created and the API returns 200 with the existing lead.

**Given** I POST `/api/v1/leads?on_duplicate=create_anyway`,
**Then** a new lead is created (intended for cases like multiple contacts at the same domain).

### Story 2.6: CSV Lead Import with Background Processing

As an **Admin**,
I want **to import leads from a CSV file with column mapping**,
So that **I can bulk-load existing contacts**. _(FR14)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/leads/import` with a CSV file,
**Then** the file is uploaded to S3.
**And** an `ImportLeadsJob` is dispatched to `leadQueue`.
**And** the response is 202 with `import_id`.

**Given** the import job is running,
**When** I GET `/api/v1/leads/imports/{import_id}`,
**Then** I receive progress: `total_rows`, `processed`, `succeeded`, `failed`, `errors[]`.

**Given** the import completes,
**Then** I receive an in-app notification with summary counts.
**And** failed rows are exportable as CSV with error reason.

**Given** the CSV has duplicate emails within the import,
**Then** each duplicate after the first is reported as a failure with reason `duplicate_in_file`.

### Story 2.7: Webhook Lead Ingestion

As an **Admin**,
I want **a signed webhook URL that accepts inbound leads**,
So that **external systems can push leads into the CRM**. _(FR15, NFR24)_

**Acceptance Criteria:**

**Given** the platform has a configured webhook secret,
**When** I GET `/api/v1/integrations/webhooks/leads`,
**Then** I receive the inbound URL: `https://app.example.com/webhooks/leads/{secret}`.

**Given** an external system POSTs to the webhook URL with a valid HMAC `X-Signature`,
**Then** a Lead is created.
**And** the `source` field is set to `webhook`.

**Given** the POST has an invalid or missing HMAC signature,
**Then** the request is rejected with 401 and an audit log entry records the attempt.

**Given** the POST timestamp is more than 5 minutes off,
**Then** the request is rejected with 401 (replay protection).

### Story 2.8: Lead List UI (Vue Component)

As a **Staff user**,
I want **a responsive, accessible UI showing leads with filters, sorting, and inline actions**,
So that **I can work efficiently**. _(FR8, FR13, NFR20, NFR21)_

**Acceptance Criteria:**

**Given** I navigate to `/leads`,
**Then** I see a paginated list of leads with columns: name, email, company, status, source, created.

**Given** I use filter controls,
**Then** the URL updates with query params and the API call reflects them.

**Given** I click a status cell,
**Then** an inline dropdown lets me change status without leaving the list.

**Given** I navigate via keyboard only,
**Then** all interactive elements are reachable in logical tab order.

**Given** my viewport is mobile width,
**Then** the table collapses to a card layout.

---

## Epic 3: Queue & Background Processing Infrastructure

**Goal:** Stand up the Redis + Laravel Horizon queue system with dedicated queues, retry policies, failed-job handling, and scheduled-job support. This epic delivers the infrastructure that every long-running operation in subsequent epics depends on.

**Phase:** 3 (MVP)

### Story 3.1: Redis + Horizon Configuration

As a **developer**,
I want **Redis configured as the queue connection and Horizon configured to manage workers**,
So that **all queued jobs execute on a managed, monitored infrastructure**. _(NFR13, NFR29)_

**Acceptance Criteria:**

**Given** Redis 7+ is installed,
**When** I configure `config/queue.php`,
**Then** the default connection is `redis` with the four named queues: `emailQueue`, `leadQueue`, `syncQueue`, `automationQueue`.

**Given** Horizon is installed and configured,
**When** I run `php artisan horizon`,
**Then** workers are spun up per queue with configurable `min_processes` and `max_processes`.

**Given** I navigate to `/horizon` as Admin,
**Then** I see the Horizon dashboard with worker counts, throughput, and failed jobs.

**Given** queue depth on any queue exceeds the auto-scale threshold,
**Then** Horizon spawns additional workers up to the configured cap.

### Story 3.2: Retry Policy and Failed Jobs

As a **developer**,
I want **every job to have a configurable retry policy with exponential backoff and a failed-jobs table**,
So that **transient errors recover automatically and persistent failures are visible**. _(NFR17)_

**Acceptance Criteria:**

**Given** a job throws a transient exception,
**When** the queue worker catches it,
**Then** the job is retried with exponential backoff (1s, 5s, 25s, 125s).
**And** the retry count is capped per job class (default: 5).

**Given** a job exhausts its retries,
**Then** the job is moved to the `failed_jobs` table with full context (payload, exception, stack trace).

**Given** I GET `/api/v1/admin/failed-jobs` as Admin,
**Then** I receive a paginated list with filtering by job class and date range.

**Given** I POST `/api/v1/admin/failed-jobs/{id}/retry`,
**Then** the job is re-dispatched.

**Given** the failed job is older than 30 days,
**Then** a scheduled cleanup job removes it.

### Story 3.3: Scheduled Jobs via Laravel Scheduler

As a **developer**,
I want **a Laravel scheduler entry that runs scheduled tasks every minute**,
So that **recurring jobs (daily reports, cleanup, scheduled campaign sends) fire automatically**.

**Acceptance Criteria:**

**Given** the cron entry `* * * * * php artisan schedule:run` is installed on the server,
**When** the scheduler runs,
**Then** jobs registered in `App\Console\Kernel::schedule()` execute on their cadence.

**Given** Supervisor manages the scheduler process,
**When** the process crashes,
**Then** Supervisor restarts it automatically.

### Story 3.4: Per-Queue Concurrency and Priority

As an **operator**,
I want **each queue to have its own concurrency and priority configuration**,
So that **high-priority jobs (e.g., OTP emails) are not blocked by bulk imports**.

**Acceptance Criteria:**

**Given** the Horizon config defines priority per queue,
**When** workers pick up jobs,
**Then** they drain `emailQueue` (priority 1) before `automationQueue` (priority 2) before `syncQueue` (priority 3).

**Given** a job is dispatched with `onQueue('emailQueue')`,
**Then** it lands on `emailQueue` regardless of caller.

### Story 3.5: Queue Health Metrics (for Phase 10 dashboard)

As an **operator**,
I want **queue health metrics exposed via API and Horizon dashboard**,
So that **I can monitor depth, throughput, and failure rate**.

**Acceptance Criteria:**

**Given** I GET `/api/v1/admin/queue-metrics`,
**Then** I receive per-queue: depth, processed_in_last_hour, failed_in_last_hour, average_wait_seconds.

**Given** average wait exceeds 60s on any queue (NFR3 violation),
**Then** an alert is triggered to the configured operations channel.

---

## Epic 4: SMTP Management

**Goal:** Deliver Admin-managed SMTP account configuration with encryption, validation, test sends, multi-provider support, sending limits, warmup, and rotation. This is the configuration layer that the email sending engine depends on.

**Phase:** 4 (MVP)

### Story 4.1: SMTP Account CRUD

As an **Admin**,
I want **to create, edit, and delete SMTP accounts**,
So that **I can configure where emails send from**. _(FR16, FR19)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/smtp-accounts` with `provider` (`ses`/`sendgrid`/`mailgun`/`brevo`/`custom`), `name`, `from_email`, `from_name`, and provider-specific credentials,
**Then** an SMTP account is created.
**And** credentials are stored encrypted at rest (verified by inspecting the raw column).

**Given** I PATCH `/api/v1/smtp-accounts/{id}`,
**Then** the account is updated.

**Given** I DELETE `/api/v1/smtp-accounts/{id}`,
**Then** the account is soft-deleted unless campaigns are scheduled against it (in which case 409 is returned).

### Story 4.2: SMTP Test Email Send

As an **Admin**,
I want **the platform to send a test email when I save an SMTP account**,
So that **I know immediately if credentials work**. _(FR18)_

**Acceptance Criteria:**

**Given** I POST an SMTP account with valid credentials,
**Then** a test email is queued to my own email address via `emailQueue`.
**And** the response is 201 with `verification_status: 'pending'`.

**Given** the test send succeeds,
**Then** `verification_status` updates to `verified`.
**And** I see a green badge on the SMTP account in the UI.

**Given** the test send fails (e.g., auth error),
**Then** `verification_status` updates to `failed` with the error message captured.
**And** I see a red badge with the error in the UI.

### Story 4.3: Credential Encryption at Rest

As an **architect**,
I want **all SMTP credentials encrypted at rest using Laravel encrypted casts**,
So that **a DB dump does not expose secrets**. _(NFR6)_

**Acceptance Criteria:**

**Given** the SMTP model has `encrypted` cast on credential columns,
**When** I inspect the raw database column,
**Then** the value is base64 ciphertext, not plaintext.

**Given** the application reads the model,
**Then** the cast decrypts transparently.

**Given** an integration test simulates `APP_KEY` rotation,
**Then** existing credentials remain decryptable using the previous key (with rotation procedure documented).

### Story 4.4: MailDriver Interface and Provider Drivers

As a **developer**,
I want **a `MailDriver` interface implemented by each provider-specific driver class**,
So that **the sending engine can swap providers without changing call sites**. _(supports FR19, FR27)_

**Acceptance Criteria:**

**Given** the `MailDriver` interface defines: `send(Email): SendResult`, `verifyCredentials(): bool`, `handleWebhook(Request): WebhookEvent`,
**When** I create `SesDriver`, `SendgridDriver`, `MailgunDriver`, `BrevoDriver`, `SmtpDriver`,
**Then** each implements all interface methods.
**And** unit tests cover each driver's behavior with mocked HTTP responses.

**Given** the driver factory `MailDriverFactory::make(smtpAccount)`,
**When** called,
**Then** it returns the correct driver instance based on `provider`.

### Story 4.5: Per-SMTP Sending Limits

As an **Admin**,
I want **per-SMTP daily and hourly sending limits**,
So that **provider quotas are respected and deliverability is protected**. _(FR20)_

**Acceptance Criteria:**

**Given** I configure an SMTP account with `daily_limit: 10000`, `hourly_limit: 500`,
**When** the sending engine attempts a send,
**Then** the engine checks current counters and rejects if exceeded.

**Given** there are multiple SMTP accounts and one is at limit,
**Then** the sending engine routes to the next available SMTP (per rotation policy).

**Given** a recipient's send fails because all SMTPs are at limit,
**Then** the email is requeued with a delay until the next reset.

### Story 4.6: SMTP Warmup Schedule

As an **Admin**,
I want **a warmup schedule that ramps sending volume on a new SMTP over N days**,
So that **deliverability is protected during reputation build-up**. _(FR21)_

**Acceptance Criteria:**

**Given** I enable warmup on an SMTP with `warmup_days: 14`,
**When** the sending engine fetches the SMTP's current daily limit,
**Then** the effective limit is `(day_index / 14) * configured_daily_limit` capped at the configured daily limit.

**Given** I disable warmup mid-schedule,
**Then** the SMTP uses its configured daily limit immediately.

### Story 4.7: SMTP Rotation Policy

As an **Admin**,
I want **the platform to rotate sends across available SMTPs**,
So that **load is distributed and no single account is at risk**. _(FR22)_

**Acceptance Criteria:**

**Given** there are 3 verified SMTP accounts with rotation enabled,
**When** the sending engine picks an SMTP for a send,
**Then** it follows the configured policy: `round_robin` or `weighted` (by configured weight).

**Given** one SMTP is at limit,
**Then** it's skipped in the rotation.

**Given** all SMTPs are at limit,
**Then** the send is requeued with delay.

---

## Epic 5: Email Template System

**Goal:** Allow users to author, manage, and preview email templates with HTML or MJML, dynamic variables, and category tagging. Templates are the content layer the campaign system (Phase 9) and automations (Phase 8) reference.

**Phase:** 5 (MVP)

### Story 5.1: Template CRUD (HTML and MJML)

As a **user**,
I want **to create, edit, and delete email templates**,
So that **the team can reuse consistent message designs**. _(FR23)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/templates` with `name`, `subject`, `body_html` (or `body_mjml`), `category`,
**Then** a Template is created.

**Given** the template uses MJML,
**When** it's saved,
**Then** server-side MJML rendering produces compiled HTML cached in `body_html_compiled`.

**Given** the MJML is invalid,
**Then** the API returns 422 with parse errors.

**Given** I DELETE a template referenced by an active campaign,
**Then** the API returns 409 with reference details.

### Story 5.2: Dynamic Variables in Templates

As a **user**,
I want **to insert variables like `{{name}}`, `{{email}}`, `{{company}}` into templates**,
So that **emails personalize per recipient at send time**. _(FR24)_

**Acceptance Criteria:**

**Given** a template contains `{{name}}` in body or subject,
**When** the sending engine renders the template for a recipient,
**Then** `{{name}}` is replaced with the recipient's `name` field.

**Given** the recipient lacks a value for `{{custom_field}}`,
**Then** the variable renders as an empty string (configurable fallback).

**Given** I GET `/api/v1/templates/{id}/variables`,
**Then** I receive the list of variables detected in subject + body.

**Given** custom variables are configured at the system level,
**Then** those variables are recognized in templates and substituted from lead's `custom_fields` JSON.

### Story 5.3: Template Preview with Sample Data

As a **user**,
I want **a preview that renders a template with sample data**,
So that **I can verify formatting before saving**. _(FR25)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/templates/{id}/preview` with `sample_data: { name: "Alice", email: "alice@example.com" }`,
**Then** the API returns the rendered HTML with substitutions applied.

**Given** I POST `/api/v1/templates/{id}/preview-send` with `to: "me@example.com"`,
**Then** a one-off test email is queued to the specified address.

### Story 5.4: Template Categories

As a **user**,
I want **templates organized by category (OTP, Invoice, Marketing, Notification, System)**,
So that **I can quickly find the right template**. _(FR26)_

**Acceptance Criteria:**

**Given** the migration runs,
**When** a template is created without category,
**Then** category defaults to `Marketing`.

**Given** I GET `/api/v1/templates?category=OTP`,
**Then** results are filtered to OTP templates.

**Given** the OTP category is used,
**Then** these templates are routed to a higher-priority queue path (since OTP delays are user-facing).

### Story 5.5: Template Editor UI

As a **user**,
I want **a UI with HTML and MJML editing modes, live preview, and variable insertion**,
So that **authoring is efficient**. _(NFR21, NFR22)_

**Acceptance Criteria:**

**Given** I navigate to `/templates/new`,
**Then** I see a split-pane editor: code on the left, live preview on the right.

**Given** I toggle between HTML and MJML modes,
**Then** the editor switches highlighting and the preview re-renders.

**Given** I click "Insert variable" toolbar button,
**Then** a dropdown of available variables appears and inserts at cursor on click.

**Given** I'm on mobile,
**Then** the editor stacks vertically with a toggle to switch panes.

---

## Epic 6: Email Sending Engine

**Goal:** The heart of the platform — queue-based sending with batch and scheduled support, retry, bounce/complaint/suppression handling, open/click tracking, and provider webhook handlers.

**Phase:** 6 (MVP)

### Story 6.1: Send Single Email via Queue

As a **developer**,
I want **a `SendEmailJob` that queues a single email send via the chosen SMTP**,
So that **all email sends happen on `emailQueue`**. _(FR27)_

**Acceptance Criteria:**

**Given** a service calls `EmailDispatcher::send(template, recipient, smtpAccount?, context?)`,
**Then** a `SendEmailJob` is dispatched to `emailQueue`.
**And** the job picks the SMTP via rotation policy if not specified.

**Given** the job runs,
**Then** the template is rendered with the recipient's variables.
**And** the email is sent via the SMTP's MailDriver.
**And** an `EmailSent` event fires on success or `EmailFailed` on failure.

**Given** the job is rate-limited by the SMTP's hourly/daily caps,
**Then** the job is released back to the queue with delay until reset.

### Story 6.2: Batch Sending with Configurable Batch Size

As a **developer**,
I want **a `SendBatchEmailJob` that processes a list of recipients in chunks**,
So that **large sends are efficient**. _(FR28)_

**Acceptance Criteria:**

**Given** a batch of 10,000 recipients is dispatched,
**Then** it's chunked into sub-jobs of `batch_size=100` (configurable).

**Given** the sub-jobs run,
**Then** each one sends to its 100 recipients in parallel up to the SMTP's hourly cap.

**Given** the batch is cancelled mid-flight,
**Then** remaining sub-jobs are cancelled and report final counts.

### Story 6.3: Scheduled Sending

As an **Admin**,
I want **to schedule a send for a future timestamp**,
So that **campaigns deliver at the optimal time**. _(FR29)_

**Acceptance Criteria:**

**Given** a send is dispatched with `delay: 2026-06-01T09:00:00Z`,
**Then** the job is enqueued with `delay()` to the configured time.

**Given** I cancel a scheduled send before it runs,
**Then** the queued job is removed.

### Story 6.4: Bounce and Complaint Webhook Handlers

As a **developer**,
I want **per-provider webhook handlers that parse and persist bounce/complaint/delivery events**,
So that **we maintain accurate delivery state**. _(FR31)_

**Acceptance Criteria:**

**Given** SES POSTs to `/webhooks/email/ses` with a bounce notification,
**Then** the `SesWebhookHandler` parses the payload and creates an `EmailEvent` record with type `bounce`.
**And** an `EmailBounced` event fires.

**Given** the bounce is `hard`,
**Then** the recipient address is added to the system-wide suppression list.

**Given** the bounce is `soft`,
**Then** a counter increments; after N soft bounces (configurable, default 3), the address is suppressed.

**Given** a complaint webhook arrives,
**Then** the recipient is suppressed.

**Given** the webhook signature is invalid,
**Then** the request is rejected with 401 and logged.

### Story 6.5: Suppression List Management

As an **Admin**,
I want **a system-wide suppression list with manual add/remove**,
So that **I control who the platform will send to**. _(FR32, NFR26)_

**Acceptance Criteria:**

**Given** I GET `/api/v1/suppressions`,
**Then** I receive the suppression list with reason, added_at, added_by.

**Given** I POST `/api/v1/suppressions` with `email` and `reason`,
**Then** the email is added to the suppression list.

**Given** I DELETE `/api/v1/suppressions/{id}`,
**Then** the email is removed from suppression.

**Given** the sending engine is about to send to a recipient,
**Then** it checks the suppression list and skips if found.

### Story 6.6: Open and Click Tracking

As an **Admin**,
I want **the platform to track opens (via tracking pixel) and clicks (via link rewriting)**,
So that **I have campaign engagement metrics**. _(FR33)_

**Acceptance Criteria:**

**Given** a sent email's HTML body contains a tracking pixel `<img src=".../tracking/open/{token}" />`,
**When** the recipient opens the email,
**Then** the platform records an `EmailEvent` with type `open` and the timestamp.

**Given** the email's body has links,
**When** they're rewritten to `/tracking/click/{token}?u={original_url}`,
**Then** a click follows a 302 to the original URL.
**And** an `EmailEvent` of type `click` is recorded.

**Given** I GET `/api/v1/emails/{id}/events`,
**Then** I receive all events for the send: sent, delivered, opened, clicked, bounced.

### Story 6.7: One-Click Unsubscribe with Cross-Campaign Propagation

As a **recipient**,
I want **to unsubscribe with one click and have my preference respected across all current and future campaigns**,
So that **I don't keep receiving unwanted email**. _(FR34, NFR26, NFR27)_

**Acceptance Criteria:**

**Given** an outgoing marketing email has an unsubscribe link in the footer,
**When** the recipient clicks it,
**Then** they land on `/unsubscribe/{token}` and confirm with one click.

**Given** confirmation,
**Then** the recipient is added to the system-wide suppression list.
**And** within 60 seconds, all in-flight campaigns skip this recipient.

**Given** the recipient also opts out via `List-Unsubscribe` header (one-click email),
**Then** the same suppression is applied.

### Story 6.8: Delivery Status Reporting

As a **Staff user**,
I want **to see the delivery status of any sent email**,
So that **I can investigate issues**. _(FR31, FR33)_

**Acceptance Criteria:**

**Given** I GET `/api/v1/emails/{id}`,
**Then** I receive the email's metadata and status: `queued`/`sent`/`delivered`/`opened`/`clicked`/`bounced`/`complained`/`unsubscribed`/`failed`.

**Given** the email failed,
**Then** the response includes `failure_reason` and `provider_response`.

---

## Epic 7: Third-Party Integration Engine

**Goal:** Build the integration framework — the standardized Connector + Service + Mapper + WebhookHandler scaffold — and ship two reference integrations (Facebook Leads + custom webhook).

**Phase:** 7 (MVP)

### Story 7.1: Integration Scaffold Generator (Artisan Command)

As a **developer**,
I want **an Artisan command that scaffolds a new integration with all four required files**,
So that **adding a new integration is mechanical**. _(NFR23)_

**Acceptance Criteria:**

**Given** I run `php artisan make:integration FacebookLeads`,
**Then** the following files are created:
  - `app/Integrations/FacebookLeads/Connector.php`
  - `app/Integrations/FacebookLeads/Service.php`
  - `app/Integrations/FacebookLeads/Mapper.php`
  - `app/Integrations/FacebookLeads/WebhookHandler.php`
  - `app/Integrations/FacebookLeads/version.php`
  - `app/Integrations/FacebookLeads/IntegrationManifest.php`

**Given** the scaffold,
**When** I inspect each file,
**Then** each has the required interface implemented as stubs with TODO comments and unit-test scaffolds.

### Story 7.2: Centralized Integration Credentials Store

As an **Admin**,
I want **to manage credentials for any integration in a centralized, encrypted credentials store**,
So that **secrets are never pasted in multiple places**. _(FR35, FR37, NFR6)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/integrations` with `provider: 'facebook_leads'`, `name: 'Main FB'`, `credentials: { ... }`,
**Then** an Integration record is created with credentials encrypted.

**Given** I PATCH `/api/v1/integrations/{id}/credentials`,
**Then** the credentials are re-encrypted with the current `APP_KEY`.

**Given** I DELETE an integration,
**Then** the integration is soft-deleted and active syncs are cancelled.

### Story 7.3: Integration Sync Jobs on `syncQueue`

As a **developer**,
I want **every integration network call to execute in a queued job on `syncQueue`**,
So that **sync work is decoupled from request paths**. _(FR36)_

**Acceptance Criteria:**

**Given** an integration's `Service::syncLeads()` is invoked,
**Then** a `SyncLeadsJob` is dispatched to `syncQueue`.
**And** the job calls the `Connector` to fetch from the provider, the `Mapper` to transform, and persists.

**Given** the sync fails with a transient error (rate limit, 5xx),
**Then** the job retries with exponential backoff.

**Given** the sync fails with a non-transient error (auth, 4xx),
**Then** the job moves to failed-jobs and the integration is marked `connection_error`.

### Story 7.4: Integration Dashboard

As an **Admin**,
I want **a dashboard showing per-integration: connection status, last sync time, error counts**,
So that **I can spot and fix integration problems quickly**. _(FR38)_

**Acceptance Criteria:**

**Given** I navigate to `/integrations`,
**Then** I see a card per integration with: name, provider, status badge (`connected`/`disconnected`/`error`), last sync, sync error count (last 24h).

**Given** an integration is in error state,
**Then** the card shows the error message with a "Reconnect" button.

**Given** I click "Reconnect" on an OAuth integration,
**Then** I'm redirected to the provider's OAuth flow and returned to the dashboard with a fresh token.

### Story 7.5: Reference Integrations — Facebook Leads and Custom Webhook

As an **Admin**,
I want **out-of-the-box integrations for Facebook Leads and custom webhooks**,
So that **I can start ingesting leads without writing code**. _(FR39)_

**Acceptance Criteria:**

**Given** I configure the Facebook Leads integration with OAuth,
**Then** I authenticate via Facebook and select pages to subscribe to.
**And** Facebook lead-gen forms post to our webhook endpoint.
**And** new leads appear in the Lead CRM tagged `source: facebook_leads`.

**Given** I configure the custom webhook integration,
**Then** I see the unique webhook URL and HMAC secret.
**And** posts to this URL create leads (covered in Story 2.7).

---

## Epic 8: Automation Workflow Engine (Post-MVP)

**Goal:** Allow Admins to define event-triggered workflows that execute action sequences with optional delays and conditions.

**Phase:** 8

### Story 8.1: Workflow Definition CRUD

As an **Admin**,
I want **to create, edit, and delete automation workflows**,
So that **I can define automated processes**. _(FR40)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/automations/workflows` with a JSON definition `{ trigger: {...}, steps: [...] }`,
**Then** a Workflow record is created (status `draft`).

**Given** I PATCH to set `status: 'active'`,
**Then** the workflow listens for its trigger events.

**Given** the JSON is invalid against the workflow schema,
**Then** the API returns 422 with validation errors.

### Story 8.2: Workflow Triggers

As a **developer**,
I want **the engine to listen for domain events as workflow triggers**,
So that **events fire the appropriate workflows**. _(FR41)_

**Acceptance Criteria:**

**Given** active workflows reference triggers (e.g., `lead.created`, `lead.status_changed`, `email.opened`, `email.clicked`, `webhook.received`),
**When** the corresponding domain event fires,
**Then** the workflow engine queues a `RunWorkflowJob` for each matching workflow.

**Given** the trigger has filters (e.g., `lead.status_changed { from: 'New', to: 'Qualified' }`),
**Then** only matching events activate the workflow.

### Story 8.3: Workflow Actions

As an **Admin**,
I want **a library of actions I can chain in a workflow**,
So that **the workflow can do meaningful work**. _(FR42)_

**Acceptance Criteria:**

**Given** the supported actions are: `send_email`, `add_tag`, `remove_tag`, `change_status`, `assign_to_user`, `fire_webhook`, `wait`,
**When** an action is configured,
**Then** the workflow engine executes it via a corresponding job dispatched to `automationQueue`.

**Given** a `wait` action of `delay: 1h`,
**Then** the next step is delayed via Laravel's `delay()` mechanism.

### Story 8.4: Conditional Branching

As an **Admin**,
I want **to add conditional steps that branch based on lead attributes**,
So that **workflows can adapt per lead**. _(FR40)_

**Acceptance Criteria:**

**Given** a workflow contains a condition step `{ if: { field: 'lead.status', equals: 'Qualified' }, then: [...], else: [...] }`,
**When** the engine reaches the step,
**Then** the appropriate branch is queued.

### Story 8.5: Workflow Execution State Machine

As a **developer**,
I want **each workflow execution tracked in a state machine**,
So that **executions can be observed, resumed, and audited**. _(FR43)_

**Acceptance Criteria:**

**Given** a workflow is triggered for a lead,
**Then** a `WorkflowExecution` record is created with status `running`, current_step_index, and trigger context.

**Given** a step completes,
**Then** `current_step_index` increments and the next step is queued.

**Given** the workflow ends or errors,
**Then** the status updates to `completed`/`failed`/`cancelled`.

**Given** I GET `/api/v1/automations/workflows/{id}/executions`,
**Then** I receive paginated execution history with status and timing per step.

---

## Epic 9: Campaign System (Post-MVP)

**Goal:** Allow Admins to design and send marketing campaigns to segmented audiences with scheduling and analytics.

**Phase:** 9

### Story 9.1: Campaign CRUD

As an **Admin**,
I want **to create, edit, schedule, and delete campaigns**,
So that **I can run marketing programs**. _(FR44)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/campaigns` with `name`, `template_id`, `audience_filter`, `schedule_at`, `smtp_account_id`,
**Then** a Campaign record is created in `draft`.

**Given** I PATCH status to `scheduled`,
**Then** the campaign is queued for the scheduled timestamp.

**Given** I PATCH status to `running` before schedule,
**Then** the API returns 422.

### Story 9.2: Audience Segmentation

As an **Admin**,
I want **to define an audience by filters on lead attributes, tags, and status**,
So that **I send to the right people**. _(FR45)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/campaigns/{id}/preview-audience`,
**Then** the API returns the count of leads matching the filter and a sample of 10.

**Given** I PATCH the filter,
**Then** the count refreshes.

**Given** the campaign launches,
**Then** the audience is materialized at launch time (recipients don't shift mid-send).

### Story 9.3: Campaign Send Execution

As an **Admin**,
I want **the platform to dispatch all campaign sends via the queue**,
So that **the platform handles delivery at scale**. _(FR46)_

**Acceptance Criteria:**

**Given** a campaign launches,
**Then** a `LaunchCampaignJob` dispatches per-recipient `SendEmailJob`s to `emailQueue` in batches.

**Given** suppression list entries match audience members,
**Then** they're skipped and counted in `excluded_suppressed`.

**Given** I cancel a running campaign,
**Then** queued sub-sends are cancelled and final counts reported.

### Story 9.4: Campaign Analytics

As an **Admin**,
I want **to see per-campaign analytics**,
So that **I can measure performance**. _(FR47)_

**Acceptance Criteria:**

**Given** I GET `/api/v1/campaigns/{id}/analytics`,
**Then** I receive: `sent_count`, `delivered_count`, `opened_count`, `clicked_count`, `bounced_count`, `complained_count`, `unsubscribed_count`, `open_rate`, `click_rate`, `bounce_rate`, `delivery_rate`.

**Given** the campaign is still running,
**Then** counts reflect current state and refresh in real time on the UI.

### Story 9.5: Unsubscribe Management at Campaign Level

As an **Admin**,
I want **to see who unsubscribed from each campaign**,
So that **I can refine future targeting**. _(FR34, FR47)_

**Acceptance Criteria:**

**Given** I GET `/api/v1/campaigns/{id}/unsubscribes`,
**Then** I receive the list of recipients who unsubscribed with timestamps.

---

## Epic 10: Analytics Dashboard (Post-MVP)

**Goal:** Surface platform-wide analytics across leads, campaigns, SMTP health, queue depth, and integration logs in a single dashboard.

**Phase:** 10

### Story 10.1: Main Dashboard

As an **Admin**,
I want **a single dashboard showing health and activity across all platform pillars**,
So that **I can manage operations at a glance**. _(FR48)_

**Acceptance Criteria:**

**Given** I navigate to `/dashboard`,
**Then** I see widgets: Lead counts by status, Recent campaign performance (last 5), SMTP health, Queue depth, Integration health, Recent activity feed.

**Given** widgets refresh every 30 seconds,
**Then** counts update in place without full reload.

### Story 10.2: Lead Analytics

As an **Admin**,
I want **lead analytics over time**,
So that **I can spot trends in lead acquisition and conversion**.

**Acceptance Criteria:**

**Given** I navigate to `/analytics/leads`,
**Then** I see charts: new leads per day (last 30 days), leads by source, leads by status, average time to conversion.

### Story 10.3: Campaign Analytics Roll-Up

As an **Admin**,
I want **campaign analytics rolled up across campaigns**,
So that **I see platform-wide email engagement**.

**Acceptance Criteria:**

**Given** I navigate to `/analytics/campaigns`,
**Then** I see: total sent last 30 days, average open rate, average click rate, top-performing campaigns, suppression-rate trend.

### Story 10.4: SMTP Health Report

As an **Admin**,
I want **per-SMTP health metrics**,
So that **I can address provider-side issues**.

**Acceptance Criteria:**

**Given** I navigate to `/analytics/smtp`,
**Then** I see per-SMTP: sends last 24h, bounce rate, complaint rate, current daily-cap utilization, recent failures.

### Story 10.5: Integration Logs

As an **Admin**,
I want **a log view of integration syncs**,
So that **I can audit and debug integrations**.

**Acceptance Criteria:**

**Given** I navigate to `/analytics/integrations`,
**Then** I see a chronological log of sync runs per integration with status, duration, records processed.

**Given** I click into a failed sync,
**Then** I see the error message and stack trace.

---

## Epic 11: Public API Platform (Post-MVP)

**Goal:** Expose the platform's full capability as a public, versioned API with API key management, rate limiting, logging, and OAuth.

**Phase:** 11

### Story 11.1: API Key Management

As an **Admin**,
I want **to create, label, rotate, and revoke API keys**,
So that **external systems can integrate with the platform**. _(FR49)_

**Acceptance Criteria:**

**Given** I POST `/api/v1/api-keys` with `label`, `abilities`,
**Then** an API key is created with the secret shown ONCE in the response.

**Given** I GET `/api/v1/api-keys`,
**Then** I see the key list with label, last_used_at, abilities; secret never returned again.

**Given** I POST `/api/v1/api-keys/{id}/rotate`,
**Then** a new secret is generated and old is invalidated.

**Given** I DELETE an API key,
**Then** the key is revoked immediately.

### Story 11.2: API Rate Limiting

As an **operator**,
I want **per-API-key rate limits enforced**,
So that **the platform is protected from abuse**. _(FR50, NFR1)_

**Acceptance Criteria:**

**Given** a request exceeds the configured per-key rate limit,
**Then** the API returns 429 with `Retry-After` header.

**Given** Admin configures the rate-limit defaults,
**When** an API key is used,
**Then** the configured limit applies.

### Story 11.3: API Request Logging

As an **Admin**,
I want **to see logs of API requests made against the API keys**,
So that **I can audit and debug**. _(FR51)_

**Acceptance Criteria:**

**Given** I GET `/api/v1/api-keys/{id}/logs`,
**Then** I see request logs: timestamp, method, endpoint, response status, latency, source IP.

**Given** I filter by date range or status,
**Then** results filter accordingly.

### Story 11.4: OAuth Provider Mode

As an **operator**,
I want **the platform to act as an OAuth 2.0 provider**,
So that **third-party apps can authenticate users on behalf of the platform**.

**Acceptance Criteria:**

**Given** Laravel Passport (or equivalent) is installed,
**When** I register an OAuth client,
**Then** the client can initiate the OAuth flow and receive scoped tokens.

---

## Epic 12: Subscription & Billing (Post-MVP)

**Goal:** Subscription plan support with usage limits enforced at the application layer, team-account-style billing, and Stripe + Razorpay payment processing.

**Phase:** 12

### Story 12.1: Subscription Plans and Plan Assignment

As an **Admin**,
I want **to view available subscription plans and the current plan with usage limits**,
So that **I understand my entitlements**. _(FR52)_

**Acceptance Criteria:**

**Given** the platform exposes plans (e.g., Starter / Growth / Pro) with `limits: { max_leads, max_emails_per_month, max_smtps, max_integrations, max_users }`,
**When** I GET `/api/v1/billing/plans`,
**Then** I receive the available plans.

**Given** I GET `/api/v1/billing/subscription`,
**Then** I receive the active plan and usage state.

**Given** I POST `/api/v1/billing/subscription` with `plan_id`,
**Then** the subscription is initialized via the payment provider and the plan becomes active on successful payment.

### Story 12.2: Usage Limit Enforcement

As an **operator**,
I want **plan limits enforced at the application layer**,
So that **usage cannot exceed the current plan**. _(FR53)_

**Acceptance Criteria:**

**Given** the active plan has `max_leads: 10000` and 10000 leads exist,
**When** a new lead is created,
**Then** the API returns 402 (or 422 with `code: 'plan_limit_exceeded'`) and a clear message.

**Given** `max_emails_per_month` is exceeded,
**Then** new email sends are rejected with the same code.

**Given** I GET `/api/v1/billing/usage`,
**Then** I see current usage and remaining quota per metric.

### Story 12.3: Stripe Payment Integration

As an **Admin**,
I want **to add a credit card and pay the subscription via Stripe**,
So that **I can use the platform**. _(FR54)_

**Acceptance Criteria:**

**Given** I navigate to `/billing`,
**Then** I see the current plan, next invoice date, and an "Update payment method" button.

**Given** I add a card via Stripe Elements,
**Then** the card is stored as a Stripe payment method attached to the customer.

**Given** Stripe charges fail,
**Then** an email is sent and the subscription enters a `payment_failed` grace period of 7 days before suspension.

### Story 12.4: Razorpay Payment Integration

As an **Admin in India**,
I want **to pay via Razorpay**,
So that **I have a region-appropriate payment option**. _(FR54)_

**Acceptance Criteria:**

**Given** my organization is detected as India-based (or I explicitly choose Razorpay),
**When** I add a payment method,
**Then** the Razorpay subscription flow is used.

**Given** Razorpay webhooks notify of payment events,
**Then** the platform handles success, failure, and renewal events.

---

## Cross-Cutting Stories

### Story C.1: Audit Log

As an **Admin**,
I want **to see an audit log of all write operations**,
So that **I have accountability and can investigate incidents**. _(NFR11)_

**Acceptance Criteria:**

**Given** any write operation occurs,
**Then** an audit log entry is created with: `user_id`, `action`, `entity_type`, `entity_id`, `old_values`, `new_values`, `ip`, `user_agent`, `timestamp`.

**Given** I GET `/api/v1/audit-logs`,
**Then** I receive a paginated, filterable list of audit entries.

**Given** an entry is older than 12 months,
**Then** it's archived to cold storage but remains exportable.

### Story C.2: Accessibility Conformance

As a **user with assistive technology needs**,
I want **the UI to conform to WCAG 2.1 AA**,
So that **the platform is usable for me**. _(NFR20, NFR22)_

**Acceptance Criteria:**

**Given** automated accessibility testing runs on every PR,
**Then** axe-core reports zero violations on covered pages.

**Given** I navigate any page via keyboard only,
**Then** all interactive elements are reachable in logical tab order with visible focus indicators.

**Given** I use a screen reader,
**Then** form fields, buttons, and dynamic content have appropriate ARIA labels.
