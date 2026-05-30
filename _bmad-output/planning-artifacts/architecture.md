---
stepsCompleted:
  - step-01-init
  - step-02-context
  - step-03-starter
  - step-04-decisions
  - step-05-patterns
  - step-06-structure
  - step-07-validation
  - step-08-complete
inputDocuments:
  - _bmad-output/planning-artifacts/product-brief-bmad-project.md
  - _bmad-output/planning-artifacts/product-brief-bmad-project-distillate.md
  - _bmad-output/planning-artifacts/prd.md
  - docs/project-brief-input.md
workflowType: 'architecture'
project_name: 'bmad-project'
user_name: 'Mototive'
date: '2026-05-28'
status: 'draft'
notes:
  - 'Updated 2026-05-28 to remove multi-tenancy. No client_id, no TenantScope, no TenantContext middleware, no white-label support.'
---

# Architecture Decision Document — CRM + Email Automation Platform

**Author:** Mototive
**Date:** 2026-05-28
**Status:** Draft

_This document captures the architectural decisions for the Laravel 11 + Vue 3 single-organization platform. Decisions are grouped by category and traceable to PRD requirements._

---

## 1. Project Context Analysis

### Functional Drivers

- Single-organization B2B platform with two role tiers (Admin / Staff)
- Five capability pillars: CRM, Email Infrastructure, Templates, Integrations, Automation
- 12-phase delivery roadmap; MVP at end of Phase 7
- API-first — every UI capability is also a public endpoint

### Non-Functional Drivers

- Email sending throughput: ≥ 1M emails/day
- API p95: < 250ms read, < 500ms write
- Queue p95: < 60s from enqueue to start
- ≥ 99.9% uptime
- ≥ 98% email delivery success

### Technical Constraints

- Stack locked to Laravel 11, Vue 3, MySQL, Redis (from brief)
- Email provider abstraction across SES, SendGrid, Mailgun, Brevo, custom SMTP
- Long-running operations forbidden in request path
- Business logic forbidden in controllers
- Folder structure mandated by brief

### Cross-Cutting Concerns

- **Credential security** — touches every model that stores secrets (SMTP, API keys, OAuth tokens)
- **Queue dispatch** — touches every long-running operation
- **Audit logging** — touches every write operation
- **API versioning** — touches every public endpoint
- **RBAC enforcement** — touches every authorization decision

## 2. Starter Template Evaluation

### Primary Technology Domain

Backend: Laravel 11 monolith with API-only routes + queue workers.
Frontend: Vue 3 SPA, deployed separately, consuming the Laravel API via Sanctum tokens.

### Starter Options Evaluated

| Option | Decision | Rationale |
|---|---|---|
| Laravel Breeze (API stack) | **Selected** for backend | Minimal scaffold, no opinion on frontend, ships with Sanctum |
| Laravel Jetstream | Rejected | Bundles Inertia/Livewire, conflicts with separate Vue 3 SPA |
| Laravel Spark | Rejected | Built-in billing useful but heavy coupling; we'll integrate Stripe/Razorpay directly in Phase 12 |
| Vite + Vue 3 (official template) | **Selected** for frontend | Standard Vite scaffold; we layer Pinia + Vue Router + Axios |
| Nuxt | Rejected | SSR not required for an admin app; adds complexity |

### Architectural Decisions Provided by the Starters

- Laravel Breeze (API): routes, controllers structure, Sanctum auth scaffolding, password reset endpoints, email verification scaffolding
- Vite + Vue 3: build pipeline, dev server, environment handling, module resolution

### Architectural Decisions Still to Make

Everything beyond the auth scaffold: queue infrastructure, integration framework, email provider abstraction, automation engine, all module layouts.

## 3. Core Architectural Decisions

### 3.1 Data Architecture

**Decision: Single MySQL database; no row-level partitioning.**

- Standard Eloquent models with foreign keys where appropriate.
- Indexes designed for query patterns (e.g., `(status, created_at)` on leads).

**Decision: MySQL 8.0+ as primary RDBMS.**

- JSON column support for flexible custom fields on leads
- Generated columns for indexable JSON paths
- CTEs and window functions available for analytics queries (Phase 10)

**Decision: Redis 7+ for queues, cache, rate limiting, and session storage.**

- Queues backed by Laravel Horizon for monitoring and auto-scaling
- Persistence: AOF every-second, with replica for HA

**Decision: S3-compatible object storage for file uploads.**

- Lead CSV imports, template assets, attachments
- Trade-off: adds an infra dependency, but avoids filling MySQL with BLOBs

### 3.2 Authentication & Security

**Decision: Laravel Sanctum for token-based auth.**

- Personal access tokens for API clients
- Token abilities for granular permission scoping
- SPA cookie auth available but API token mode used by default for the Vue SPA

**Decision: Spatie Laravel Permission for RBAC.**

- Roles: `admin`, `staff`
- Permissions seeded with sensible defaults; Admin can adjust per role

**Decision: Laravel encrypted casts for credential storage.**

- `encrypted` cast on SMTP password, API keys, OAuth refresh tokens
- Keyed by `APP_KEY` (32-byte key managed in env)
- Key rotation procedure documented

**Decision: HMAC signature validation for inbound webhooks.**

- Every public webhook endpoint validates `X-Signature` header against the configured webhook secret
- Replay protection via timestamp window (±5 minutes)

**Decision: Audit log table written via Eloquent event observer.**

- Captures: `user_id`, `action`, `entity_type`, `entity_id`, `old_values`, `new_values`, `ip`, `user_agent`, `timestamp`
- Indexed on `created_at` for time-range queries

### 3.3 API & Communication

**Decision: REST API with JSON payloads, versioned at the URL.**

- Base path: `/api/v1/...`
- Standardized response envelope: `{ data, meta, errors }`
- HTTP status codes used semantically (200, 201, 204, 400, 401, 403, 404, 422, 429, 500)
- **Rejected alternative:** GraphQL. Overhead not justified for an admin app where most clients are the platform's own SPA.

**Decision: API Resources (Laravel Resource classes) for response shaping.**

- One Resource per model
- Pagination via Laravel's `paginate()`, returned as cursor pagination for large lists (leads, audit events)

**Decision: Form Requests for input validation.**

- One FormRequest per controller action that mutates state

**Decision: Queue-first for all long-running work.**

- Email sending → `emailQueue`
- Lead imports, lead enrichment → `leadQueue`
- Integration syncs, API calls → `syncQueue`
- Automation workflow execution → `automationQueue`
- Hard rule: no synchronous external network calls in request handlers

**Decision: Event-driven domain events.**

- Domain events: `LeadCreated`, `LeadStatusChanged`, `EmailSent`, `EmailBounced`, `IntegrationFailed`, etc.
- Listeners subscribe to events; the automation engine consumes events as triggers
- Events dispatched via `event()` helper, listeners registered in `EventServiceProvider`

### 3.4 Frontend Architecture

**Decision: Vue 3 SPA, Composition API, `<script setup>`.**

- Pinia for state management
- Vue Router with lazy-loaded route chunks
- Axios for HTTP, with interceptors for auth token + 401 handling

**Decision: Component library — headless + Tailwind.**

- Use Headless UI (or Radix Vue) for primitives
- Tailwind CSS for utility styling
- Project-specific design system built on top

**Decision: Form handling via VeeValidate + Zod schemas.**

- Schemas shared shape with backend FormRequest rules

### 3.5 Infrastructure & Deployment

**Decision: Ubuntu LTS + Nginx + PHP-FPM + Supervisor.**

- PHP 8.3 (Laravel 11 requirement)
- Supervisor manages Horizon workers and scheduled queue runners
- Nginx as TLS termination (behind Cloudflare) and PHP-FPM proxy

**Decision: Cloudflare in front of all traffic.**

- Edge TLS, DDoS protection, caching for static assets
- Tracking domain CNAME for click/open tracking (Phase 6+)

**Decision: Deployment via CI/CD pipeline (GitHub Actions).**

- On merge to `main`: build assets, run tests, deploy to staging
- Manual promote to production
- Zero-downtime deploy via atomic symlink swap + Horizon graceful restart

**Decision: Monitoring stack.**

- Application errors: Sentry
- Application metrics: Prometheus + Grafana (queue depth, request latency, email throughput)
- Logs: structured JSON, shipped to a log aggregation system (Loki or hosted equivalent)
- Uptime: external probe (UptimeRobot or hosted equivalent)

**Decision: Backup strategy.**

- MySQL: hourly snapshots, daily full backup, 30-day retention
- Redis: AOF persistence + replica
- S3 storage: versioning enabled
- RPO ≤ 1h, RTO ≤ 4h

### 3.6 Email Infrastructure (Domain-Specific)

**Decision: Provider abstraction via `MailDriver` interface.**

- Concrete drivers: `SesDriver`, `SendgridDriver`, `MailgunDriver`, `BrevoDriver`, `SmtpDriver` (generic)
- Each driver implements: `send(Email $email): SendResult`, `verifyCredentials(): bool`, `handleWebhook(Request $request): WebhookEvent`
- Driver selection per-send based on SMTP rotation policy

**Decision: MJML for marketing template authoring; raw HTML allowed for advanced users.**

- Server-side MJML rendering on save
- Cached rendered HTML to avoid render-per-send

**Decision: Single system-wide suppression list.**

- Combines unsubscribes, hard bounces, manual additions, complaint-driven suppressions
- Checked on every send before dispatch

### 3.7 Integration Framework

**Decision: Standardized integration scaffold under `app/Integrations/<provider>/`.**

Each integration MUST contain:
- `Connector.php` — handles auth/OAuth, returns authenticated HTTP client
- `Service.php` — domain operations (fetch leads, push contacts, etc.)
- `Mapper.php` — translates between provider's data shape and our domain shape
- `WebhookHandler.php` — processes inbound webhooks for the provider

**Decision: Integration versioning.**

- Each integration directory contains a `version.php` or class constant
- Upgrades are explicit via Admin UI

### 3.8 Automation Engine (Post-MVP, Phase 8)

**Decision: Workflow definitions stored as JSON in the database.**

- Workflow = `{ trigger, steps: [...] }`
- Steps include: action steps (send email, add tag), delay steps (wait N minutes), condition steps (branch on lead field)

**Decision: Workflow execution distributed across multiple jobs.**

- Each step is its own job; delay steps use Laravel's `delay()`
- State machine persisted in `workflow_executions` table
- Trade-off: distributed execution adds DB writes per step; benefit is resilient resumption after failures

## 4. Implementation Patterns & Consistency Rules

### Naming Patterns

- **Classes:** PascalCase (`LeadRepository`, `EmailSendingService`)
- **Methods:** camelCase (`findByEmail`, `dispatchToQueue`)
- **Files:** PascalCase to match class (`LeadRepository.php`)
- **Database tables:** plural snake_case (`leads`, `campaign_audiences`)
- **Database columns:** singular snake_case (`user_id`, `created_at`)
- **API routes:** kebab-case (`/api/v1/email-templates/{id}/preview`)
- **Vue components:** PascalCase file + tag (`LeadPipeline.vue`, `<LeadPipeline />`)
- **Pinia stores:** camelCase with `use` prefix (`useLeadStore`)
- **Eloquent models:** singular PascalCase (`Lead`, `EmailTemplate`)
- **Events:** PascalCase past-tense (`LeadCreated`, `EmailBounced`)
- **Jobs:** PascalCase verb-noun (`SendEmailJob`, `ImportLeadsJob`)

### Structure Patterns

- **One class, one file** — no helper classes co-located with primary class
- **Services orchestrate, repositories persist, controllers route** — strict layering
- **No business logic in controllers** (enforced by code review checklist)
- **No direct model queries in controllers** — always go through repository or service
- **Module boundaries:** `app/Modules/<Domain>/` contains the module's Controllers, Services, Repositories, Models, Requests, Resources, Events, Listeners, Jobs

### Format Patterns

- **API request bodies:** snake_case JSON
- **API response bodies:** snake_case JSON
- **Vue prop names:** camelCase in JS, kebab-case in templates
- **Date/time:** ISO 8601 UTC strings in API; timezone conversion at the UI

### Communication Patterns

- **Controller → Service** — controller validates via FormRequest, calls service method, returns a Resource
- **Service → Repository** — service composes business logic; repository hides Eloquent
- **Service → Job** — service dispatches jobs for queued work
- **Job → Service** — job calls back into a service to do the actual work (jobs are thin)
- **Event → Listener** — domain events trigger listeners; listeners typically dispatch jobs

### Process Patterns

- **Code review checklist:**
  - No business logic in controllers
  - No `Model::query()` outside a repository
  - No synchronous external network call in request path
  - All write operations covered by integration test
- **Test naming:** `test_<entity>_<action>_<expectation>` (e.g., `test_lead_creation_persists_correctly`)
- **Migration naming:** Laravel default (`2026_05_28_120000_create_leads_table.php`)

### Anti-Patterns (Forbidden)

- ❌ Business logic in controllers
- ❌ Direct mail send in request path (`Mail::to(...)->send(...)` inline)
- ❌ Hardcoded integration credentials anywhere outside the encrypted credentials store
- ❌ Monolithic files (no single file > 400 lines without justification)
- ❌ Eloquent observers that do network I/O synchronously

## 5. Project Structure & Boundaries

### Backend Directory Tree

```
app/
├── Console/                        # Artisan commands, scheduled tasks
├── Events/                         # Domain events (LeadCreated, EmailBounced, ...)
├── Exceptions/                     # Custom exceptions
├── Helpers/                        # Pure utility functions (formatters, parsers)
├── Http/
│   ├── Controllers/                # Thin controllers per API endpoint
│   ├── Middleware/                 # AuditLog, ApiRateLimit
│   ├── Requests/                   # FormRequest validation classes
│   └── Resources/                  # API response shaping
├── Integrations/                   # Per-provider integration scaffolds
│   └── <Provider>/
│       ├── Connector.php
│       ├── Service.php
│       ├── Mapper.php
│       └── WebhookHandler.php
├── Jobs/                           # Queued jobs (SendEmailJob, ImportLeadsJob)
├── Listeners/                      # Event listeners
├── Mail/                           # Mailable classes
├── Modules/                        # Domain modules
│   ├── Auth/
│   ├── Users/
│   ├── Leads/
│   ├── Smtp/
│   ├── Templates/
│   ├── Campaigns/
│   ├── Automations/
│   ├── Analytics/
│   ├── Billing/
│   └── Webhooks/
├── Repositories/                   # Data access layer
├── Services/                       # Business logic services
└── Traits/                         # Reusable traits (Encryptable)

config/
├── app.php
├── auth.php
├── queue.php                       # Queue connections + queue names
├── horizon.php                     # Horizon worker config
├── mail-drivers.php                # Provider driver registry
└── integrations.php                # Integration registry

database/
├── factories/
├── migrations/
└── seeders/

routes/
├── api.php                         # Versioned API routes (/api/v1/...)
├── webhooks.php                    # Public webhook routes (no auth)
└── console.php

tests/
├── Feature/                        # HTTP + integration tests
├── Unit/                           # Pure unit tests for services
└── Integration/                    # Cross-module integration tests
```

### Frontend Directory Tree

```
src/
├── assets/                         # Static assets (images, fonts)
├── components/                     # Reusable UI components
│   ├── common/                     # Buttons, inputs, modals
│   ├── layout/                     # Navbar, sidebar, footer
│   └── domain/                     # Domain-specific components (LeadCard, CampaignTable)
├── composables/                    # Reusable composition functions (useAuth)
├── layouts/                        # Page layouts (AppLayout, AuthLayout)
├── pages/                          # Route pages
│   ├── auth/
│   ├── dashboard/
│   ├── leads/
│   ├── campaigns/
│   ├── templates/
│   ├── smtp/
│   ├── integrations/
│   ├── automations/
│   └── settings/
├── router/                         # Vue Router config
├── services/                       # API client services (axios wrappers)
│   ├── api.js                      # Axios instance + interceptors
│   ├── auth.service.js
│   ├── lead.service.js
│   └── ...
├── stores/                         # Pinia stores
│   ├── auth.store.js
│   └── ...
├── styles/                         # Tailwind config + global CSS
├── App.vue
└── main.js
```

### Architectural Boundaries

| Boundary | Direction | Rule |
|---|---|---|
| Controller → Service | One-way | Controllers may call services. Services may NOT call controllers. |
| Service → Repository | One-way | Services may call repositories. Repositories may NOT call services. |
| Service → Job | One-way | Services dispatch jobs. Jobs may call services back to do work. |
| Event → Listener | One-way | Listeners subscribe to events. Events have no knowledge of listeners. |
| Module ↔ Module | Via events | Modules communicate via events, not direct method calls. |
| Frontend → Backend | API only | No shared code. Frontend talks to backend via versioned API. |

### Requirements-to-Structure Mapping

| PRD Requirement | Implementation Location |
|---|---|
| FR1–FR7 (Auth & Users) | `app/Modules/Auth/`, `app/Modules/Users/` |
| FR8–FR15 (Lead CRM) | `app/Modules/Leads/` |
| FR16–FR22 (SMTP) | `app/Modules/Smtp/`, `app/Services/Mail/Drivers/` |
| FR23–FR26 (Templates) | `app/Modules/Templates/` |
| FR27–FR34 (Email Sending) | `app/Jobs/SendEmailJob.php`, `app/Modules/Campaigns/`, `app/Modules/Webhooks/` |
| FR35–FR39 (Integrations) | `app/Integrations/<Provider>/` |
| FR40–FR43 (Automations) | `app/Modules/Automations/` |
| FR44–FR47 (Campaigns) | `app/Modules/Campaigns/` |
| FR48 (Analytics) | `app/Modules/Analytics/` |
| FR49–FR51 (API Platform) | `app/Modules/ApiKeys/`, `app/Http/Middleware/ApiRateLimit.php` |
| FR52–FR54 (Billing) | `app/Modules/Billing/` |

### Integration Points

- **Inbound webhooks** — `/webhooks/<provider>/{secret}` (HMAC-validated)
- **Outbound HTTP** — only via `Connector.php` in each integration; never raw cURL in services
- **Email send** — only via `MailDriver` interface; never `Mail::raw()` in services
- **Queue dispatch** — only via job classes; never `dispatch(function() { ... })` (no inline closures)

## 6. Architecture Validation Results

### Coherence Validation

- ✅ Mandated patterns (modular, service-repository, queue-first, event-driven, API-first) are all reflected in the directory structure and the architectural boundaries section.
- ✅ No conflicting decisions detected between sections.
- ✅ Naming patterns are consistent across backend, frontend, and database.

### Requirements Coverage Validation

| Category | PRD Requirements | Coverage |
|---|---|---|
| Auth & Users | FR1–FR7, NFR8–NFR10 | ✅ Sanctum + Spatie + password policy |
| Lead CRM | FR8–FR15 | ✅ Module + repositories + CSV import job |
| Queue Infra | NFR3, NFR13 | ✅ Horizon + dedicated queues |
| SMTP Mgmt | FR16–FR22, NFR6 | ✅ Encrypted credentials + MailDriver abstraction |
| Templates | FR23–FR26 | ✅ Module + MJML rendering |
| Email Sending | FR27–FR34, NFR4, NFR18 | ✅ Queued jobs + provider webhooks + suppression |
| Integrations | FR35–FR39, NFR23 | ✅ Standardized quad + sync queue |
| Automations | FR40–FR43 | ✅ Distributed execution + state machine |
| Campaigns | FR44–FR47 | ✅ Module + segmentation engine |
| Analytics | FR48, NFR15 | ✅ Module + read replica plan |
| API Platform | FR49–FR51 | ✅ API keys + rate limit middleware |
| Billing | FR52–FR54 | ✅ Module + Stripe/Razorpay adapters |
| Performance | NFR1–NFR5 | ✅ Caching, queue offload, lazy frontend |
| Security | NFR6–NFR11 | ✅ Encryption + audit log + HMAC |
| Reliability | NFR16–NFR19 | ✅ Failed jobs + monitoring + backup plan |
| Compliance | NFR26–NFR28, NFR32 | ✅ Unsubscribe propagation + data export |

### Implementation Readiness Validation

- ✅ Folder structure is concrete enough for a developer to create skeleton on day 1
- ✅ All cross-cutting concerns (security, queues, audit) have named middleware / interfaces
- ✅ Every PRD requirement maps to a code location
- ✅ Hard rules (forbidden patterns) are explicit and reviewable

### Gap Analysis

- ⚠️ **Tracking domain CNAME setup** — operationally complex, deferred to Phase 6.1 sub-task
- ⚠️ **Workflow JSON schema** — Phase 8 deliverable; will need formal JSON Schema doc before Phase 8 starts

### Completeness Checklist

- [x] Functional requirements mapped to modules
- [x] Non-functional requirements addressed in decisions
- [x] Naming, structure, format patterns defined
- [x] Cross-cutting concerns explicitly covered
- [x] Anti-patterns (hard rules) enumerated
- [x] Test strategy implied by structure (Feature/Unit/Integration split)
- [x] Deployment + monitoring + backup strategy documented
- [x] Risk mitigation strategy traceable to NFRs

### Readiness Assessment

**Status: Ready for epic decomposition.** The architecture is concrete enough to drive epic and story creation. Open items (workflow JSON schema, tracking domain CNAME) are deferred to their respective phases and do not block MVP work.

## 7. Architecture Completion & Handoff

This document is the authoritative source for:
- All directory layout and module boundaries
- All naming conventions
- All cross-cutting concerns (security, queues, events)
- All hard architectural rules

**Next step:** Epic and story decomposition (see `epics.md`) — every story will reference the module location and architectural patterns defined here.

**Living document policy:** Updates to this document require a corresponding ADR (Architecture Decision Record) appended to the bottom and a callout in the relevant PR description.
