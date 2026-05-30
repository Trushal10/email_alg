---
title: "Product Brief Distillate: bmad-project"
type: llm-distillate
source: "product-brief-bmad-project.md"
created: "2026-05-28"
updated: "2026-05-28"
purpose: "Token-efficient context for downstream PRD creation"
---

# Product Brief Distillate — CRM + Email Automation Platform

## Product One-Liner

Single-organization platform unifying CRM, email infrastructure (SMTP/SES), template management, third-party integrations, and automation workflows behind one queue-first Laravel 11 + Vue 3 stack. Comparable architectures: HubSpot, Brevo, GoHighLevel, Mailchimp, Zapier.

## Deployment Model (Hard Requirement)

- **Single-organization application** — one company runs one instance
- **No multi-tenancy** — no `client_id` partitioning, no tenant isolation logic, no Super Admin tier
- Two roles: **Admin**, **Staff/User**
- No white-labeling (subscription/billing is a single-org SaaS subscription for the operating company itself, not a reseller model)

## Tech Stack (Locked-In)

- **Backend**: Laravel 11, Laravel Sanctum (auth), Laravel Horizon (queue monitoring), Redis (queue + cache), MySQL (primary data store), Spatie Laravel Permission (RBAC)
- **Frontend**: Vue 3, Pinia (state), Vue Router, Axios
- **Infrastructure**: Ubuntu Server, Nginx, Supervisor, Redis, Cloudflare SSL
- **Email**: Amazon SES (primary), pluggable SMTP support (SendGrid, Mailgun, Brevo, custom), MJML for templates
- **Billing (Phase 12)**: Stripe or Razorpay (subscription model, not multi-tenant reseller)

## Mandated Architectural Patterns

- **Modular architecture** — code organized by domain modules, not by Laravel-default layout alone
- **Service-repository pattern** — services contain business logic, repositories abstract persistence
- **Queue-first processing** — long-running ops never block the request cycle
- **Event-driven workflows** — domain events trigger listeners; automation engine consumes events
- **API-first backend** — every UI action goes through public API endpoints
- **Secure credential storage** — SMTP creds, API keys, OAuth tokens encrypted at rest
- **Scalable infrastructure** — horizontal scaling via stateless app servers + Redis + RDBMS

## Hard Rules (NEVER violate)

- ❌ No business logic in controllers (controllers only orchestrate request → service → response)
- ❌ No direct email sending from request paths — must always go through `emailQueue`
- ❌ No hardcoded integrations — every integration lives in `app/Integrations/<provider>/`
- ❌ No monolithic files — split by responsibility

## Queue Mandate

All of the following MUST run in queued background jobs:
- Email sending (transactional + marketing)
- API syncing (third-party integrations pulling/pushing data)
- Webhook processing (inbound from providers)
- Imports (CSV, bulk lead imports)
- Automation workflow execution

Dedicated queue names: `emailQueue`, `leadQueue`, `syncQueue`, `automationQueue`. Retries, failed-job tracking, scheduled jobs via Laravel Scheduler.

## Phase Roadmap (12 phases, drives epic structure)

1. **Foundation System** — Laravel API, Vue 3 admin panel, Sanctum auth, RBAC, login/register/forgot-password/email-verify/profile/role-management
2. **Lead Management CRM** — CRUD, notes, tags, filters, pipelines, sources (Manual/API/Webhook/CSV), statuses (New/Contacted/Qualified/Converted/Rejected), duplicate detection
3. **Queue & Background System** — Redis + Horizon, dedicated queues, retries, failed jobs, monitoring, Laravel Scheduler
4. **SMTP Management** — CRUD, validation, test send, encryption, sending limits, warmup, rotation; providers: SES/SendGrid/Mailgun/Brevo/custom
5. **Email Template System** — Subject builder, HTML editor, MJML, dynamic variables (`{{name}}`/`{{email}}`/`{{company}}`), preview, categories (OTP/Invoice/Marketing/Notification/System)
6. **Email Sending Engine** — Queue-based, batch, scheduled, retry, bounce/complaint/suppression, open/click tracking, provider webhook handlers
7. **Third-Party Integration Engine** — Centralized creds (API/SMTP/webhook URLs/external tokens); supported: Facebook Leads, Google APIs, SMTP providers, webhooks, custom APIs, CRM integrations; integration scaffold = Connector + Service + Mapper + WebhookHandler; all run as background jobs
8. **Automation Workflow Engine** — Triggers (e.g., lead created), actions (send welcome email, assign sales agent, fire webhook, add tag), delayed jobs, conditionals, queue-based execution
9. **Campaign System** — CRUD, audience segmentation, scheduling, batch sending, analytics (opens/clicks/bounce/delivery rate), unsubscribe management
10. **Analytics Dashboard** — Lead analytics, campaign analytics, SMTP health, queue monitoring, integration logs, email statistics
11. **API Platform** — API keys, rate limits, API logs, webhooks, OAuth (later)
12. **Subscription & Billing** — Subscription plans, usage limits, team accounts, Stripe/Razorpay

## Mandated Folder Structure

**Backend (Laravel):**
```
app/
├── Modules/        # Domain modules (Leads/, Campaigns/, Smtp/, etc.)
├── Services/       # Business logic
├── Repositories/   # Data access
├── Jobs/           # Queued jobs
├── Events/         # Domain events
├── Listeners/      # Event listeners
├── Integrations/   # Per-provider: Connector/Service/Mapper/WebhookHandler
├── Helpers/
└── Traits/
```

**Frontend (Vue 3):**
```
src/
├── components/
├── pages/
├── layouts/
├── stores/         # Pinia
├── router/
├── services/       # API clients
└── composables/
```

## MVP Scope Signal (from brief)

Launch order suggested by source: Auth → Lead CRM → SMTP → Templates → Queues → Email sending. This maps to Phases 1–6 + scaffolded Phase 7. Phases 8–12 are explicit post-MVP.

## Out-of-Scope Signals (v1)

- Multi-tenancy / white-labeling (single-organization app)
- Native mobile apps (responsive web only)
- AI features (copy generation, lead scoring, smart segmentation) — later
- Inbound email parsing / shared inbox
- Phone / SMS channels
- Landing page builder
- Public integration marketplace (framework exists; marketplace is later)

## Requirements Hints (extracted, not in exec summary)

- Email categories must include `OTP` — implies transactional sending is first-class, not just marketing
- Lead sources include `Webhook` — implies inbound webhook endpoints + signature validation
- Lead statuses are fixed enum (New/Contacted/Qualified/Converted/Rejected) — implies pipeline is configurable later
- "Forgot password" + "Email verification" called out explicitly — implies these are non-optional in MVP
- "Sending limits, warmup, rotation" — implies SMTP pool management is a feature, not just config
- "Audience segmentation" in campaign system — implies dynamic segment definitions, not just static lists
- "Encrypted credentials" — implies Laravel encryption at the model level for all integration/SMTP/API-key fields

## Open Questions for PRD

- **Sign-up model**: open self-serve registration, or invitation-only by Admin?
- **SES sending model**: shared AWS account, or org's own AWS credentials?
- **Suppression list**: single global list (since single organization)
- **Webhook security model**: HMAC signatures, IP allowlist, both?
- **Analytics retention**: how long is event-level data (opens/clicks/bounces) retained?
- **Compliance**: GDPR, CAN-SPAM, CASL — explicit handling for unsubscribe propagation and data export?
- **Rate limiting model**: per-API-key, per-user, or both?
- **Integration framework versioning**: how does the org upgrade an integration when the connector changes?
- **Automation engine execution model**: synchronous chain inside one job, or distributed across multiple jobs with state persistence?

## Competitive Positioning (from brief framing)

- **vs HubSpot**: unified bundle at mid-market price (HubSpot's marketing automation is enterprise-tier)
- **vs Mailchimp/Brevo**: integrated CRM + automation (their CRM is rudimentary or bolt-on)
- **vs GoHighLevel**: cleaner architecture, API-first
- **vs Zapier**: integrations are jobs in the same system, not external hops — lower failure surface

## Success Metrics Signal

- 70% of new users send first campaign within 7 days
- Email delivery success ≥ 98%, queue p95 < 60s
- Avg team uses ≥ 3 of 5 pillars within 90 days
- ≥ 99.9% uptime for API and email sending
