# Project Brief Input — CRM + Email Automation + Integration Platform

> **Source:** User-supplied requirements pasted on 2026-05-28, updated 2026-05-28 to remove multi-tenancy. This file is the raw brief used as input for the BMAD planning workflow (PRD → Architecture → Epics). Do not edit the PRD here — edit the PRD artifact in `_bmad-output/planning-artifacts/`.

## Vision

Build a production-grade, enterprise-level platform — a centralized automation, CRM, email infrastructure, and third-party integration system where admins and staff manage leads, campaigns, SMTPs, workflows, APIs, and automation from a single dashboard.

Comparable architectures: HubSpot, Brevo, GoHighLevel, Mailchimp, Zapier. Must scale from small-team usage to enterprise-level automation systems.

## Core Platform Goals

- Lead management CRM
- Email campaign system
- SMTP management
- Dynamic email templates
- Third-party integrations
- API/webhook integrations
- Background processing
- Automation workflows
- Analytics dashboard
- Queue-based architecture
- Production-ready deployment

## Recommended Tech Stack

**Backend:** Laravel 11, Laravel Sanctum, Laravel Horizon, Redis Queue, MySQL, Spatie Laravel Permission

**Frontend:** Vue 3, Pinia, Vue Router, Axios

**Infrastructure:** Ubuntu Server, Nginx, Supervisor, Redis, Cloudflare SSL

**Email:** Amazon SES, SMTP support, MJML email templates

## Architecture Requirements

The system MUST follow:

- Modular architecture
- Service-repository pattern
- Queue-first processing
- Event-driven workflows
- API-first backend
- Secure credential storage
- Scalable infrastructure

**Business logic MUST NOT exist inside controllers.**

All long-running operations MUST use queues:
- email sending
- API syncing
- webhook processing
- imports
- automation workflows

## Requirements

- Roles: Admin, Staff/User
- The organization owns: SMTP accounts, integrations, templates, campaigns, leads, automation workflows

## Phase Roadmap (12 Phases)

### Phase 1 — Foundation System
- Laravel API structure, Vue 3 admin panel
- Authentication, user roles & permissions
- API authentication via Sanctum
- Features: Login/Register, Forgot password, Email verification, Profile management, Role management

### Phase 2 — Lead Management CRM
- Lead CRUD, Notes, Tags, Filters, Lead pipelines, Lead sources, Duplicate detection
- Lead sources: Manual, API, Webhook, CSV import
- Lead statuses: New, Contacted, Qualified, Converted, Rejected

### Phase 3 — Queue & Background System
- Redis + Horizon
- Dedicated queues: emailQueue, leadQueue, syncQueue, automationQueue
- Retries, failed jobs, monitoring, scheduled jobs (Laravel Scheduler)

### Phase 4 — SMTP Management System
- SMTP CRUD, validation, test email sending, encryption, sending limits, warmup, rotation
- Providers: Amazon SES, SendGrid, Mailgun, Brevo, Custom SMTP

### Phase 5 — Email Template System
- Subject builder, HTML editor, MJML support, dynamic variables, preview, categories
- Variables: `{{name}}`, `{{email}}`, `{{company}}`
- Categories: OTP, Invoice, Marketing, Notification, System Email

### Phase 6 — Email Sending Engine
- Queue-based sending, batch sending, scheduled sending, retry
- Bounce handling, complaint handling, suppression list
- Open tracking, click tracking
- Webhook handlers for SMTP providers

### Phase 7 — Third-Party Integration Engine
- Centralized integrations: API creds, SMTP creds, Webhook URLs, External service tokens
- Supported: Facebook Leads, Google APIs, SMTP Providers, Webhooks, Custom APIs, CRM integrations
- Folder: `app/Integrations/` — each integration contains Connector, Service, Mapper, WebhookHandler
- All integrations run in background jobs

### Phase 8 — Automation Workflow Engine
- Example: Lead Created → Send Welcome Email → Assign Sales Agent → Trigger Webhook → Add Tag
- Trigger system, action system, delayed jobs, conditional workflows, queue-based execution

### Phase 9 — Campaign System
- Campaign CRUD, audience segmentation, scheduling, batch sending, analytics, unsubscribe management
- Analytics: opens, clicks, bounce rate, delivery rate

### Phase 10 — Analytics Dashboard
- Lead analytics, campaign analytics, SMTP health, queue monitoring, integration logs, email statistics

### Phase 11 — API Platform
- API keys, rate limits, API logs, webhooks, OAuth (later)

### Phase 12 — Subscription & Billing
- Subscription plans, usage limits, team accounts
- Stripe / Razorpay integration

## Folder Structure (Mandated)

**Backend:**
```
app/
├── Modules/
├── Services/
├── Repositories/
├── Jobs/
├── Events/
├── Listeners/
├── Integrations/
├── Helpers/
└── Traits/
```

**Frontend:**
```
src/
├── components/
├── pages/
├── layouts/
├── stores/
├── router/
├── services/
└── composables/
```

## Development Rules

**ALWAYS:** use queues, services, repositories, events/listeners; encrypt credentials; modular architecture.

**NEVER:** put business logic in controllers; send emails directly from requests; hardcode integrations; create large monolithic files.

## Recommended MVP Scope

Launch first with:
1. Authentication
2. Lead CRM
3. SMTP management
4. Email templates
5. Queue system
6. Email sending

Then expand through remaining phases.
