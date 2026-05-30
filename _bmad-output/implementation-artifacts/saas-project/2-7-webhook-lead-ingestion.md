---
story_id: 2-7
epic_id: 2
title: Webhook Lead Ingestion
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR15, NFR24]
---

# Story 2.7: Webhook Lead Ingestion

**Epic:** 2 — Lead Management CRM
**Phase:** 2 (MVP)

## User Story

As an **Admin**, I want **a signed webhook URL that accepts inbound leads**, so that **external systems can push leads into the CRM**. _(FR15, NFR24)_

## Acceptance Criteria

- The platform has a configured webhook secret. `GET /api/v1/integrations/webhooks/leads` (admin) → returns `https://app.example.com/webhooks/leads/{secret}`.
- POST to the webhook URL with valid HMAC `X-Signature` → creates a Lead with `source: webhook`.
- Invalid or missing HMAC signature → 401 + audit log entry records the attempt.
- POST timestamp more than 5 minutes off → 401 (replay protection).

## Signature scheme

- Header `X-Signature: t=<unix_ts>,v1=<hex_hmac>`
- HMAC payload: `<unix_ts>.<raw_request_body>`
- Algorithm: `hash_hmac('sha256', payload, secret)`
- Replay window: ±300 seconds (5 minutes) of server time
- Constant-time comparison via `hash_equals()`

## Backend layout

```
app/Modules/Leads/
├── Controllers/Api/
│   ├── ShowLeadsWebhookEndpointController.php   # admin: returns { url, secret }
│   └── InboundLeadsWebhookController.php        # public POST, HMAC-verified
├── Requests/
│   └── InboundLeadWebhookRequest.php            # name required, email/phone/etc validated
└── Services/
    └── WebhookSignatureVerifier.php             # parses + verifies X-Signature

app/Models/
└── WebhookSecret.php

database/seeders/
└── (extend RolesAndPermissionsSeeder to seed the `leads` secret)
```

## Data

### `webhook_secrets`
- id, purpose (unique; `leads` for this story), secret (string), timestamps.

## Tasks

- [x] Story file + mark 2-7 in-progress
- [ ] Migration: webhook_secrets
- [ ] WebhookSecret model + `ensureFor(string $purpose)` helper that returns-or-creates
- [ ] Seed `leads` purpose in baseline seeder
- [ ] InboundLeadWebhookRequest
- [ ] WebhookSignatureVerifier service
- [ ] ShowLeadsWebhookEndpointController (admin, returns URL + raw secret)
- [ ] InboundLeadsWebhookController:
  - Resolve `{secret}` route param → match WebhookSecret for purpose `leads`
  - Verify X-Signature: timestamp window + HMAC equality
  - On any failure → audit log `webhook.signature_failed`, 401
  - On success → create Lead with `source=webhook`
- [ ] Routes — admin GET under `/api/v1/integrations/webhooks/leads`; public POST under `/webhooks/leads/{secret}` (no auth middleware; rate-limit in a later story)
- [ ] Feature tests:
  - admin_can_view_leads_webhook_url
  - staff_cannot_view_leads_webhook_url
  - public_endpoint_creates_lead_with_valid_signature
  - source_is_set_to_webhook
  - bad_url_secret_returns_401
  - missing_signature_header_returns_401
  - invalid_signature_returns_401
  - replay_timestamp_outside_5min_returns_401
  - audit_log_written_on_signature_failure
- [ ] Run suite + build
- [ ] Mark 2-7 done

## Verification Checklist

- [ ] `GET /api/v1/integrations/webhooks/leads` (admin token) → 200 with `url` and `secret`
- [ ] Same as staff → 403
- [ ] `POST /webhooks/leads/<correct-secret>` with valid HMAC → 201, lead created, source=webhook
- [ ] Bad URL secret → 401
- [ ] Missing/invalid signature header → 401 + audit row
- [ ] Old timestamp (>5 min in past) → 401
- [ ] No commits.
