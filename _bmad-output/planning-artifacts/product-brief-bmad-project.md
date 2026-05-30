---
title: "Product Brief: CRM + Email Automation + Integration Platform"
status: "complete"
created: "2026-05-28"
updated: "2026-05-28"
inputs:
  - docs/project-brief-input.md
---

# Product Brief: CRM + Email Automation + Integration Platform

## Executive Summary

We are building a production-grade platform that unifies CRM, transactional and marketing email infrastructure, third-party integrations, and automation workflows behind a single Laravel 11 + Vue 3 control plane. Today, growing businesses pay for HubSpot for CRM, Mailchimp/Brevo for email, Zapier for integrations, and stitch them together with brittle middleware — paying four bills, learning four UIs, and reconciling four sources of truth.

Our platform consolidates these capabilities into one system where Admins manage users, SMTP accounts, dynamic templates, campaigns, API integrations, and automation workflows from one dashboard. The architecture is queue-first, event-driven, modular Laravel 11 + Vue 3, designed to scale from a single team to a company-wide deployment.

The window matters: B2B operators want a unified stack, but existing tools either lock you into enterprise pricing tiers or leave critical capabilities (real CRM, multi-provider email, integration framework) underdeveloped.

## The Problem

Mid-market operators — B2B sales teams, lead-gen businesses, in-house marketing teams — are bleeding margin and operational sanity to tool sprawl.

- **Tool sprawl tax**: A typical operator runs 4–6 separate systems for lead capture, CRM, email sending, automation, and integration glue. Combined cost: $400–$2,000+/month/seat before integration cost.
- **Data fragmentation**: Lead status lives in CRM A, email engagement lives in tool B, campaign attribution lives in tool C. Nobody has a single source of truth.
- **Integration brittleness**: Zapier/Make workflows break silently. Webhook handlers are duct-taped. Failures don't surface until a deal goes cold.
- **Vendor lock-in**: Existing platforms make it hard to own your own data, your own sending infrastructure, and your own integration logic.

The cost of the status quo isn't just money — it's lost leads, missed follow-ups, compliance risk from poorly-tracked email sending, and the operational drag of being a systems integrator instead of a business operator.

## The Solution

A single platform where:

- **Lead management CRM** captures leads from manual entry, API, webhook, or CSV — with pipelines, tags, sources, duplicate detection, and assignment.
- **Email infrastructure** supports multiple SMTP providers (SES, SendGrid, Mailgun, Brevo, custom), with sending limits, warmup, rotation, bounce/complaint/suppression handling, and full delivery analytics.
- **Dynamic templates** (HTML + MJML) with variable substitution and a preview/test send loop.
- **Integration engine** — a normalized framework where each integration is a Connector + Service + Mapper + WebhookHandler, runnable as background jobs (Facebook Leads, Google APIs, custom APIs, webhooks).
- **Automation workflows** — triggers (e.g., lead created) drive chains of actions (send welcome email, assign sales agent, fire webhook, add tag) with conditional branching and delays.
- **Campaign system** with segmentation, scheduling, batch sending, unsubscribe management, and analytics.
- **Queue-first architecture**: all long-running work (email sending, API syncing, webhook processing, imports, automations) executes in Redis-backed queues monitored by Laravel Horizon.

The platform is API-first — every UI capability is also a public API endpoint, opening headless deployment and downstream automation patterns.

## What Makes This Different

- **Unified stack, mid-market priced**: HubSpot bundles CRM but charges enterprise rates for marketing automation. We deliver the bundle at the price point of a single SaaS tool.
- **Queue-first by mandate**: The architecture forbids long-running work in request paths. This isn't a "best practice" — it's a hard rule baked into the codebase, which means email sending under load doesn't degrade UI responsiveness.
- **Integration framework, not integration list**: Competitors treat each integration as bespoke code. Our `app/Integrations/` framework (Connector/Service/Mapper/WebhookHandler) makes new integrations a one-day port rather than a sprint.
- **Boring, durable tech stack**: Laravel 11, MySQL, Redis, Horizon, Vue 3. No exotic dependencies. Hires are easy, debugging is well-trodden, longevity is measured in decades not VC cycles.
- **Own your stack**: Self-hostable on standard Ubuntu + Nginx + MySQL + Redis. No vendor lock-in on your data or your sending reputation.

## Who This Serves

**Primary: Mid-market sales and marketing teams (5–500 seats)**
- B2B SaaS sales teams who outgrew spreadsheets and Mailchimp and don't want to commit to a HubSpot/Salesforce price tier.
- Lead-gen and inside-sales operations managing 10K–500K contacts who need reliable transactional + marketing email under one roof.
- In-house marketing teams that want CRM + email + automation owned and operated by them, not rented.

Success for them looks like: one bill, one UI, one source of truth, one team that knows the stack.

**Secondary: Operations and RevOps teams** who need an API-first system they can wire into existing internal tools.

## Success Criteria

- **Activation**: New users complete onboarding and send their first campaign within 7 days of signup (target: 70%).
- **Reliability**: Email delivery success rate ≥ 98%; queue latency p95 < 60s under normal load.
- **Platform depth**: Average team uses ≥ 3 of the 5 pillars (CRM, email, integrations, automation, campaigns) within 90 days.
- **Operational**: ≥ 99.9% uptime for API and email-sending services.

## Scope

**MVP (Phases 1–7):**
1. Foundation: Laravel + Vue 3 scaffolding, Sanctum auth, role-based access (Admin / Staff).
2. Lead CRM: CRUD, notes, tags, filters, pipelines, sources, statuses, duplicate detection.
3. Queue infrastructure: Redis + Horizon, dedicated queues (`emailQueue`, `leadQueue`, `syncQueue`, `automationQueue`), retries, failed-job handling, monitoring.
4. SMTP management: CRUD, validation, test send, encrypted credentials, sending limits, warmup, rotation, multi-provider support.
5. Email template system: HTML/MJML editor, dynamic variables, categories, preview.
6. Email sending engine: queue-based batch + scheduled sending, bounce/complaint/suppression handling, open/click tracking, provider webhooks.
7. Integration framework: scaffolded `app/Integrations/` with Connector/Service/Mapper/WebhookHandler pattern; reference integrations for Facebook Leads + custom webhook.

**Post-MVP (Phases 8–12):**
8. Automation workflow engine (triggers, actions, delays, conditionals).
9. Campaign system (segmentation, analytics, unsubscribe management).
10. Analytics dashboard (lead, campaign, SMTP health, queue, integration logs).
11. Public API platform (API keys, rate limits, OAuth).
12. Subscription & billing (subscription plans, usage limits, team accounts, Stripe/Razorpay).

**Explicitly out of scope (v1):**
- Native mobile apps (responsive web only).
- AI-generated email copy or AI scoring (later phase).
- Inbound email parsing / shared inbox.
- Phone / SMS channels.
- Built-in landing page builder.
- Multi-tenancy / white-labeling (single-organization deployment).

## Technical Approach (High-Level)

- **Backend**: Laravel 11, Sanctum, Horizon, Redis, MySQL, Spatie Permissions.
- **Frontend**: Vue 3, Pinia, Vue Router, Axios.
- **Email**: Amazon SES primary, multi-provider SMTP, MJML templates.
- **Infrastructure**: Ubuntu, Nginx, Supervisor, Redis, Cloudflare SSL.
- **Mandated patterns**: Modular module structure, service-repository, queue-first, event-driven, encrypted credential storage, API-first.
- **Hard rules**: No business logic in controllers. No direct email sends from request paths. No hardcoded integrations.

## Vision

In 24 months, this platform becomes a credible mid-market alternative to the HubSpot+Mailchimp+Zapier stack — the system a 20-person agency or 200-person B2B SaaS company runs their entire customer engagement on. The integration framework matures into a community-contributed connector library. The API surface attracts a developer ecosystem building vertical-specific automations on top.

The longer-term thesis: every operator above $1M ARR will choose between Salesforce-tier complexity and Mailchimp-tier limitation. We are the third option — and we own that segment.
