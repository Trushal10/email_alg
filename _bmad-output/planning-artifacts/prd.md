---
stepsCompleted:
  - step-01-init
  - step-02-discovery
  - step-02b-vision
  - step-02c-executive-summary
  - step-03-success
  - step-04-journeys
  - step-05-domain
  - step-06-innovation
  - step-07-project-type
  - step-08-scoping
  - step-09-functional
  - step-10-nonfunctional
  - step-11-polish
inputDocuments:
  - _bmad-output/planning-artifacts/product-brief-bmad-project.md
  - _bmad-output/planning-artifacts/product-brief-bmad-project-distillate.md
  - docs/project-brief-input.md
workflowType: 'prd'
documentCounts:
  briefs: 2
  research: 0
  brainstorming: 0
  projectDocs: 1
projectType: greenfield
project_name: 'bmad-project'
user_name: 'Mototive'
date: '2026-05-28'
status: 'draft'
notes:
  - 'Updated 2026-05-28 to remove multi-tenancy. FR numbering compacted (FR1–FR54). NFR numbering compacted (NFR1–NFR32). White-labeling removed.'
---

# Product Requirements Document — CRM + Email Automation + Integration Platform

**Author:** Mototive
**Date:** 2026-05-28
**Status:** Draft

---

## Executive Summary

We are building a production-grade platform that unifies CRM, transactional and marketing email infrastructure, third-party integrations, and automation workflows behind a single Laravel 11 + Vue 3 control plane. Mid-market operators today pay 4–6 separate vendors (HubSpot, Mailchimp, Zapier, etc.) and stitch them together with brittle middleware. This platform consolidates that stack for a single organization's deployment.

The architecture is queue-first, event-driven, modular, and API-first. Long-running work (email sending, integration syncing, automations) runs through Redis-backed queues monitored by Laravel Horizon. The integration framework treats each third-party connector as a standardized Connector + Service + Mapper + WebhookHandler quad — making new integrations a one-day port rather than a sprint.

The 12-phase roadmap delivers an MVP (Phases 1–7) covering auth, lead CRM, queues, SMTP management, templates, email sending, and the integration framework. Phases 8–12 add automation workflows, campaigns, analytics, public API, and subscription billing.

### What Makes This Special

- **Unified stack, mid-market priced** — HubSpot's bundle at Mailchimp's price point
- **Queue-first by mandate** — long-running work cannot block request paths; this is enforced in the codebase, not a "best practice"
- **Integration framework, not integration list** — a standardized quad pattern makes adding new connectors mechanical
- **Boring, durable tech stack** — Laravel 11, MySQL, Redis, Vue 3; easy to hire for, decades of operational track record
- **Self-hostable** — runs on standard Ubuntu + Nginx + MySQL + Redis; no vendor lock-in

## Project Classification

- **Project type:** Single-organization platform (no multi-tenancy)
- **Domain:** Marketing technology, CRM, sales enablement
- **Complexity level:** High — queue infrastructure, multi-provider email, integration framework, automation engine
- **Greenfield/Brownfield:** Greenfield
- **Phased delivery:** Yes — 12 phases, MVP at end of Phase 7
- **Comparable architectures:** HubSpot, Brevo, GoHighLevel, Mailchimp, Zapier

## Success Criteria

### User Success

- New users can sign up, complete onboarding, and send their first email campaign within 7 days (target: 70% of new users)
- Admins can onboard a new Staff user in under 2 minutes
- Staff users can create, send, and review analytics for a campaign without leaving the platform
- Failed email deliveries are visible and actionable within 60 seconds of failure
- Integration setup (e.g., Facebook Leads) takes under 15 minutes per provider

### Business Success

- Active organization sends ≥ 10K emails/month within 90 days
- Average user uses ≥ 3 of 5 capability pillars (CRM, email, integrations, automation, campaigns) within 90 days
- Subscription retention (Phase 12) ≥ 85% at 6 months

### Technical Success

- Email delivery success rate ≥ 98%
- Queue latency p95 < 60s under normal load (1M emails/day)
- API p95 < 250ms for read endpoints, < 500ms for write endpoints
- ≥ 99.9% uptime for API and email-sending services

### Measurable Outcomes

| Metric | Target | Measurement Window |
|---|---|---|
| First campaign within 7 days | ≥ 70% | Per cohort |
| Email delivery success | ≥ 98% | Rolling 7-day |
| Queue p95 latency | < 60s | Rolling 24h |
| API p95 latency (reads) | < 250ms | Rolling 24h |
| Uptime | ≥ 99.9% | Rolling 30-day |

## Product Scope

### MVP — Minimum Viable Product (Phases 1–7)

1. **Foundation** — Laravel API, Vue 3 admin panel, Sanctum auth, role-based access (Admin / Staff), login/register/forgot-password/email-verify/profile/role-management
2. **Lead Management CRM** — CRUD, notes, tags, filters, pipelines, sources (Manual/API/Webhook/CSV), statuses (New/Contacted/Qualified/Converted/Rejected), duplicate detection
3. **Queue & Background System** — Redis + Horizon, dedicated queues (`emailQueue`, `leadQueue`, `syncQueue`, `automationQueue`), retries, failed-job handling, monitoring, Laravel Scheduler
4. **SMTP Management** — CRUD, validation, test send, encrypted credential storage, sending limits, warmup, rotation, multi-provider support (SES/SendGrid/Mailgun/Brevo/custom)
5. **Email Template System** — Subject builder, HTML editor, MJML support, dynamic variables, preview, categories (OTP/Invoice/Marketing/Notification/System)
6. **Email Sending Engine** — Queue-based batch + scheduled sending, bounce/complaint/suppression handling, open/click tracking, provider webhook handlers
7. **Third-Party Integration Engine** — Scaffolded `app/Integrations/` with Connector/Service/Mapper/WebhookHandler pattern, reference integrations (Facebook Leads + custom webhook), centralized credentials

### Growth Features — Post-MVP (Phases 8–12)

8. **Automation Workflow Engine** — Triggers (e.g., lead created), actions (send welcome email, assign sales agent, fire webhook, add tag), delayed jobs, conditionals, queue-based execution
9. **Campaign System** — CRUD, audience segmentation, scheduling, batch sending, analytics, unsubscribe management
10. **Analytics Dashboard** — Lead analytics, campaign analytics, SMTP health, queue monitoring, integration logs, email statistics
11. **API Platform** — API keys, rate limits, API logs, public webhooks, OAuth
12. **Subscription & Billing** — Subscription plans, usage limits, team accounts, Stripe/Razorpay integration

### Vision (Future, 24+ months)

- Community-contributed integration connector library
- AI-assisted copy generation, lead scoring, and smart segmentation
- Native mobile apps (currently responsive web only)
- Inbound email parsing and shared inbox
- SMS and phone channels
- Landing page builder

### Explicitly Out of Scope (v1 MVP)

- Multi-tenancy / white-labeling — this is a single-organization platform
- Native mobile apps (responsive web only)
- AI features (copy generation, scoring, segmentation)
- Inbound email parsing / shared inbox
- Phone / SMS channels
- Landing page builder
- Public integration marketplace (framework exists; marketplace is later)

## User Journeys

### Journey 1: Admin — First-Time Setup

Alex is the platform Admin for a 25-person sales-and-marketing org. After signing in, they land on a guided onboarding wizard:
1. Confirms organization profile and timezone
2. Adds an SMTP account (Amazon SES) — fills in credentials, runs a test send (queued, response within 30 seconds), sees green check
3. Imports 2,400 leads from a CSV — upload queued, processed in background, results visible 90 seconds later
4. Creates first email template (chooses "Welcome Email" preset, fills in `{{name}}` variable, previews, saves)
5. Sends first campaign to the 2,400 leads — scheduled for 9am next day in their timezone
6. Sees real-time queue progress on dashboard as emails dispatch

The whole onboarding takes 25 minutes. Alex never sees a spinner that doesn't show queue position.

### Journey 2: Admin — Inviting Staff

Alex invites 4 sales reps and 2 marketers as Staff users via the user management page. Each receives an invitation email with a one-time link to set their password. Staff users land in the system with appropriate permissions: they can manage leads, send emails, but cannot manage SMTP accounts, integrations, or invite other users.

### Journey 3: Staff/User — Daily Lead Management

Maya is a sales rep. Each morning she opens the lead pipeline, filters to "New leads from Facebook integration," and works through them. She updates statuses, adds notes, and tags qualified leads. When she marks a lead "Qualified," an automation workflow (configured by Alex) auto-sends a follow-up email from the "Qualified Lead Sequence" template and creates a task. Maya never has to manually trigger the email — the workflow handles it.

### Journey 4: Admin — Integration Failure Recovery

The Facebook Leads integration breaks (Facebook revoked an API token). Alex sees a red banner on the integration dashboard within minutes (webhook handler detected auth failure). Clicking opens a remediation flow: re-authorize OAuth, test connection, view failed jobs from the past 24 hours, replay them. The integration framework's standardized error reporting means Alex doesn't need to call support.

### Journey 5: Staff/User — Bounced Email Handling

A campaign Maya sent has a 4% bounce rate. The system has already auto-suppressed bounced addresses (system-wide suppression list). Maya sees the bounce report broken down by hard vs soft bounces, with a CSV export option. She knows that those addresses won't be retried in future campaigns without an Admin explicitly clearing the suppression.

### Journey Requirements Summary

- Admin onboarding wizard with progress tracking
- SMTP account CRUD with test send (Admin)
- CSV lead import with background processing and progress visibility
- Template editor with variable substitution and preview
- Campaign creation, scheduling, and live progress dashboard
- Lead pipeline with filters, status updates, and inline editing
- Automation workflow definition + execution (Admin authors, system executes)
- Integration setup, monitoring, and failure remediation UX (Admin)
- Bounce/complaint/suppression visibility

## Domain-Specific Requirements

### Email Compliance

- **CAN-SPAM compliance:** every marketing email includes physical address footer + one-click unsubscribe
- **GDPR compliance:** organization-level data export and deletion endpoints; consent tracking per recipient
- **CASL compliance:** explicit consent timestamps stored per recipient
- **Suppression list:** system-wide; unsubscribing or hard-bouncing once propagates to all current and future campaigns
- **Unsubscribe propagation:** unsubscribing from one campaign updates all campaigns within 60 seconds

### Email Sending Operations

- **Provider abstraction:** SES, SendGrid, Mailgun, Brevo, custom SMTP all conform to a common `MailDriver` contract
- **Sending limits:** per-SMTP daily/hourly caps configurable; warmup schedules supported
- **Rotation:** when multiple SMTPs are configured, round-robin or weighted dispatch
- **Bounce handling:** webhook receivers per provider parse and persist bounce events; hard bounces auto-suppress recipient
- **Open/click tracking:** custom tracking domain via CNAME (configured in Phase 6+)

### Integration Framework

- Every integration lives in `app/Integrations/<provider>/` with mandatory files: `Connector.php`, `Service.php`, `Mapper.php`, `WebhookHandler.php`
- Integrations are versioned; upgrades are explicit
- All integration network calls execute in queued jobs (`syncQueue`)
- Credentials are encrypted at rest using Laravel's encryption service with the app key

### Security & Compliance

- All credential storage (SMTP, API keys, OAuth tokens) is encrypted at rest
- API tokens via Laravel Sanctum; token revocation supported
- Rate limiting per API key and per endpoint
- Audit log retention: 12 months minimum, exportable
- Password policy: minimum 12 chars, complexity, breach-database check on signup

## Innovation & Novel Patterns

### Detected Innovation Areas

- **Standardized integration quad pattern (Connector + Service + Mapper + WebhookHandler)** — most competitors treat each integration as bespoke code. Our scaffold makes new integrations a mechanical port.
- **Queue-first as enforced rule, not best practice** — hard architectural rule against business logic in controllers and synchronous long-running work.
- **Self-hostable + own your sending reputation** — competitors abstract email infrastructure away. We let operators own and configure it.

### Market Context & Competitive Landscape

- **HubSpot:** dominant in mid-market CRM + marketing automation but priced for enterprise once you cross the marketing-automation threshold. Our advantage: same bundle, mid-market pricing, self-hostable.
- **Mailchimp + Brevo:** strong email infrastructure, weak CRM. Our advantage: real CRM, not a contact list bolted on.
- **GoHighLevel:** unified stack like ours but architecture is closed. Our advantage: API-first, self-hostable.
- **Zapier:** dominant in integrations but every integration is an extra hop (latency + failure surface). Our advantage: integrations are jobs in the same system.

### Validation Approach

- Closed beta with 3–5 design-partner organizations before GA
- Each design partner runs 100+ leads/day through the platform for 60 days
- Success criteria validated against telemetry: queue p95, delivery rate, user activation timing

### Risk Mitigation

- **Email reputation risk:** mandatory SMTP warmup workflow + sending limits prevent reputation damage
- **Integration brittleness:** standardized error reporting + retry policy across all integrations; failed-job UX is part of MVP
- **Single-DB scaling risk:** standard MySQL with read replicas (Phase 10+) suffices for foreseeable single-organization scale

## Platform-Specific Requirements

### Project-Type Overview

This is a single-organization B2B platform with two role tiers (Admin / Staff), API-first design, queue-based background processing, and email infrastructure as a core capability.

### Technical Architecture Considerations

- **Data model:** Single MySQL database. No row-level partitioning required.
- **Queue infrastructure:** Redis-backed via Laravel Horizon. Dedicated queue names allow priority and concurrency tuning per workload type.
- **Caching:** Redis for session, rate-limit counters, and short-lived integration response caching.
- **API layer:** Laravel + Sanctum tokens. Every UI capability is also a public API endpoint (API-first).
- **Frontend:** Vue 3 SPA with Pinia state, Vue Router. Lazy-loaded route chunks.
- **Email infrastructure:** Multi-provider via `MailDriver` interface. MJML for templates.

### Implementation Considerations

- **Folder structure is mandated**, not suggested (see Architecture document)
- **Hard rules** against business logic in controllers and synchronous email sends — enforced in code review and via static analysis where feasible
- **Deployment:** Ubuntu + Nginx + Supervisor + Redis + MySQL; Cloudflare SSL fronting

## Project Scoping & Phased Development

### MVP Strategy & Philosophy

The MVP (Phases 1–7) is scoped to deliver the **smallest complete stack** an org can run their sales-and-marketing operation on: auth + lead CRM + email sending + the integration framework scaffold. This is the threshold at which a design-partner org could replace HubSpot + Mailchimp for their basic operations.

Automation workflows (Phase 8) and campaigns (Phase 9) are the immediate value-extension layer. Analytics (Phase 10), public API (Phase 11), and subscription/billing (Phase 12) follow.

### MVP Feature Set (Phases 1–7)

See [Product Scope → MVP](#mvp--minimum-viable-product-phases-1-7) above.

### Post-MVP Features (Phases 8–12)

See [Product Scope → Growth Features](#growth-features--post-mvp-phases-8-12) above.

### Risk Mitigation Strategy

| Risk | Mitigation | Phase |
|---|---|---|
| Email reputation damage | SMTP warmup + sending limits | 4 |
| Integration brittleness | Standardized quad pattern, retry policy, failed-job UX | 7 |
| Queue overload under spike | Horizon auto-scaling, dedicated queues per workload | 3 |
| Suppression list mishandling | Single global suppression with global hard-bounce auto-add | 6 |
| Single-DB scale ceiling | Capacity plan + read replicas for analytics | 10 |

## Functional Requirements

### Authentication & User Management

- **FR1:** The system shall support user registration with email + password.
- **FR2:** The system shall send an email verification token on registration; users cannot perform actions until verified.
- **FR3:** The system shall support password reset via emailed token (15-minute TTL).
- **FR4:** The system shall support profile management (name, email, timezone, avatar).
- **FR5:** The system shall enforce two role tiers: Admin and Staff/User.
- **FR6:** The system shall allow Admins to invite, edit, deactivate, and assign roles to Staff users.
- **FR7:** The system shall issue Sanctum API tokens; tokens are revocable per session.

### Lead Management CRM

- **FR8:** The system shall allow CRUD operations on leads with fields: name, email, phone, company, source, status, custom fields, tags, notes.
- **FR9:** The system shall support lead pipelines (configurable stages with default: New / Contacted / Qualified / Converted / Rejected).
- **FR10:** The system shall capture lead source: Manual, API, Webhook, CSV import.
- **FR11:** The system shall detect duplicate leads on creation by email (configurable to phone) and present merge/skip/create-anyway options.
- **FR12:** The system shall support tagging leads with multiple tags.
- **FR13:** The system shall support filtering and sorting leads by all fields.
- **FR14:** The system shall support CSV import of leads with column mapping; imports run in background jobs and report success/error counts.
- **FR15:** The system shall support webhook ingestion of leads via signed endpoint URLs with HMAC signature validation.

### SMTP Management

- **FR16:** The system shall support CRUD on SMTP accounts.
- **FR17:** The system shall encrypt SMTP credentials at rest.
- **FR18:** The system shall validate SMTP credentials by sending a test email on save (queued).
- **FR19:** The system shall support multiple SMTP providers: Amazon SES, SendGrid, Mailgun, Brevo, custom SMTP.
- **FR20:** The system shall support per-SMTP sending limits (daily and hourly caps).
- **FR21:** The system shall support SMTP warmup schedules (ramp-up sending volume over N days).
- **FR22:** The system shall support SMTP rotation when multiple SMTPs are configured (round-robin or weighted).

### Email Templates

- **FR23:** The system shall support CRUD on email templates with HTML and MJML.
- **FR24:** The system shall support dynamic variables in templates (e.g., `{{name}}`, `{{email}}`, `{{company}}`) plus configurable custom variables.
- **FR25:** The system shall support template preview with sample data.
- **FR26:** The system shall support template categories: OTP, Invoice, Marketing, Notification, System Email.

### Email Sending Engine

- **FR27:** The system shall queue all outbound email through the `emailQueue`; no synchronous sending from request paths.
- **FR28:** The system shall support batch sending with configurable batch size.
- **FR29:** The system shall support scheduled sending (send at a future timestamp).
- **FR30:** The system shall retry failed sends with exponential backoff; persistent failures go to the failed-jobs table.
- **FR31:** The system shall receive and process bounce, complaint, and delivery webhooks from each SMTP provider.
- **FR32:** The system shall maintain a system-wide suppression list; suppressed addresses are excluded from future sends.
- **FR33:** The system shall support open tracking (tracking pixel) and click tracking (link rewriting).
- **FR34:** The system shall support one-click unsubscribe; unsubscribes propagate to all campaigns within 60 seconds.

### Integration Engine

- **FR35:** The system shall scaffold third-party integrations in `app/Integrations/<provider>/` with files: `Connector.php`, `Service.php`, `Mapper.php`, `WebhookHandler.php`.
- **FR36:** The system shall execute all integration network calls in queued jobs on `syncQueue`.
- **FR37:** The system shall encrypt all integration credentials at rest.
- **FR38:** The system shall provide an integration dashboard showing connection status, last sync, and error counts.
- **FR39:** The system shall support reference integrations in MVP: Facebook Leads, custom webhook receiver.

### Automation Workflows (Post-MVP)

- **FR40:** The system shall allow Admins to define automation workflows with: a trigger, a sequence of actions, optional conditions, and optional delays.
- **FR41:** The system shall support triggers: lead created, lead status changed, lead tagged, email opened, email clicked, webhook received.
- **FR42:** The system shall support actions: send email, assign to user, add tag, remove tag, change status, fire webhook, wait (delay).
- **FR43:** The system shall execute all automation actions in queued jobs on `automationQueue`.

### Campaigns (Post-MVP)

- **FR44:** The system shall support CRUD on campaigns with: name, template, audience segment, schedule, SMTP selection.
- **FR45:** The system shall support audience segmentation by filters on lead attributes, tags, and status.
- **FR46:** The system shall support scheduled and immediate campaign sends.
- **FR47:** The system shall report per-campaign analytics: sent, delivered, opened, clicked, bounced, complained, unsubscribed.

### Analytics (Post-MVP)

- **FR48:** The system shall provide a dashboard with: lead counts by status, recent campaign performance, SMTP health, queue depth, integration health.

### API Platform (Post-MVP)

- **FR49:** The system shall support Admin-managed API keys with rotation and revocation.
- **FR50:** The system shall enforce per-API-key rate limits.
- **FR51:** The system shall log API requests (method, endpoint, response status, latency) and expose logs to Admins.

### Subscription & Billing (Post-MVP)

- **FR52:** The system shall support subscription plans with usage limits (max leads, max emails/month, max SMTPs, max integrations, max users).
- **FR53:** The system shall enforce plan limits at the application layer (return clear errors on overage).
- **FR54:** The system shall integrate with Stripe (US/international) and Razorpay (India) for payment processing.

## Non-Functional Requirements

### Performance

- **NFR1:** API read endpoints shall respond at p95 < 250ms under nominal load (100 RPS).
- **NFR2:** API write endpoints shall respond at p95 < 500ms under nominal load.
- **NFR3:** Queue latency from job enqueue to job start shall be p95 < 60 seconds under nominal load.
- **NFR4:** Email sending throughput shall sustain ≥ 1 million emails/day on a single deployment.
- **NFR5:** Page load time (initial Vue 3 SPA render) shall be < 2 seconds on broadband.

### Security

- **NFR6:** All credentials (SMTP, API keys, OAuth tokens) shall be encrypted at rest using Laravel encryption keyed by `APP_KEY`.
- **NFR7:** All HTTP traffic shall be served over TLS 1.2+ (Cloudflare SSL).
- **NFR8:** All API endpoints shall require Sanctum authentication except: register, login, password-reset request, public webhook receivers (which use HMAC signatures).
- **NFR9:** Password storage shall use bcrypt with cost factor ≥ 12.
- **NFR10:** The system shall enforce password minimum length of 12 characters and check against a known-breach database on signup.
- **NFR11:** All write operations shall be logged in the audit trail with `user_id`, `action`, `entity`, `timestamp`, `ip`.

### Scalability

- **NFR12:** The application server shall be stateless to allow horizontal scaling.
- **NFR13:** Queue workers shall auto-scale based on queue depth (Horizon auto-scaling).
- **NFR14:** Redis shall be configured with persistence (AOF) and replication for HA.
- **NFR15:** Database shall support read replicas for analytics queries (Phase 10+).

### Reliability

- **NFR16:** Platform uptime shall be ≥ 99.9% (API + email-sending services).
- **NFR17:** Failed background jobs shall be retained with full context (payload, exception, stack trace) for at least 30 days.
- **NFR18:** Email delivery success rate shall be ≥ 98% (excluding hard bounces and recipient-side failures).
- **NFR19:** RPO ≤ 1 hour, RTO ≤ 4 hours for database recovery.

### Usability & Accessibility

- **NFR20:** UI shall conform to WCAG 2.1 AA accessibility guidelines.
- **NFR21:** UI shall be responsive across desktop, tablet, and mobile breakpoints.
- **NFR22:** Critical user flows (login, lead creation, campaign send) shall be operable via keyboard only.

### Integration

- **NFR23:** Integration framework shall onboard a new third-party connector within 1 developer-week (measured from blank scaffold to production-ready).
- **NFR24:** Public webhook endpoints shall validate HMAC signatures and reject requests with invalid or missing signatures.
- **NFR25:** Public API shall be versioned (`/api/v1/...`); breaking changes increment the version.

### Compliance

- **NFR26:** The platform shall comply with GDPR (data export, right to erasure, consent tracking).
- **NFR27:** All marketing emails shall comply with CAN-SPAM (physical address footer + one-click unsubscribe).
- **NFR28:** The platform shall provide CASL-compliant explicit consent timestamps.

### Operations

- **NFR29:** Horizon dashboard shall be accessible to Admin for queue monitoring.
- **NFR30:** Application and queue worker logs shall be structured JSON, shippable to a log aggregation system.
- **NFR31:** Critical errors shall be alertable via configurable channels (email, Slack webhook, etc.).
- **NFR32:** The system shall provide an organization-level data export endpoint for GDPR data portability.
