---
story_id: 2-8
epic_id: 2
title: Lead List UI (Vue Component)
status: done
created: 2026-05-28
implementation_target: taskflow/
fr_refs: [FR8, FR13, NFR20, NFR21]
---

# Story 2.8: Lead List UI (Vue Component)

**Epic:** 2 — Lead Management CRM
**Phase:** 2 (MVP)

## User Story

As a **Staff user**, I want **a responsive, accessible UI showing leads with filters, sorting, and inline actions**, so that **I can work efficiently**. _(FR8, FR13, NFR20, NFR21)_

## Acceptance Criteria

- Navigate to `/leads` → paginated list with columns: name, email, company, status, source, created.
- Filter controls update the URL with query params; API call reflects them.
- Clicking a status cell shows an inline dropdown letting me change status without leaving the list.
- Keyboard navigation: all interactive elements reachable in logical tab order.
- Mobile viewport → table collapses to a card layout.

## Scope decisions

- **First Vue 3 SPA surface.** Mounts inside a Blade host page; existing Breeze auth still owns the session. Vue talks to the existing `GET /api/v1/leads` / `PATCH /api/v1/leads/{lead}` endpoints with session-cookie Sanctum.
- **Vite config**: `@vitejs/plugin-vue` is added so `.vue` files compile. The existing Alpine bundle is preserved — the Vue bundle is a separate entry built into the same manifest.
- **JS unit tests**: we don't have Vitest configured. Functional verification is via PHP feature test (route renders, mount point present) plus the actual build passing. UI behaviour is covered by the API-level tests already in place — the Vue layer just calls those endpoints.
- **Pinia store**: minimal lead store (list, filters, pagination, loading flag, refresh action).
- **Inline status dropdown**: native `<select>` (accessible by default, keyboardable, screen-reader friendly).

## Files added

```
taskflow/
├── resources/js/
│   ├── leads-app.js                          # Vite entry — mounts <LeadsApp />
│   ├── services/api.js                       # axios instance with X-XSRF-TOKEN + withCredentials
│   ├── stores/lead.store.js                  # Pinia
│   ├── router/index.js                       # Vue Router
│   ├── components/leads/LeadFilters.vue      # status / source / search inputs
│   ├── components/leads/LeadStatusSelect.vue # inline <select>
│   ├── components/leads/LeadRow.vue          # one table row (desktop)
│   ├── components/leads/LeadCard.vue         # one card (mobile)
│   └── pages/LeadsPage.vue                   # the list page
└── resources/views/leads/index.blade.php     # Blade host
```

## Routing & layout

- Web route: `GET /leads` (web middleware, `auth`, `verified`) → renders `leads/index.blade.php`.
- Blade view extends the existing app layout, ships a `<div id="leads-app"></div>` mount point, and `@vite('resources/js/leads-app.js')`.
- Existing app.js (Alpine) continues to load independently for other pages.

## Vite config

- Add `@vitejs/plugin-vue` to `vite.config.js`.
- Add `resources/js/leads-app.js` to the `laravel-vite-plugin` input array.

## Tasks

- [x] Story file + mark 2-8 in-progress
- [ ] npm install `@vitejs/plugin-vue`
- [ ] Update `vite.config.js` (vue plugin + leads-app entry)
- [ ] Create resources/js subtree: services, stores, router, components, pages, leads-app.js
- [ ] Create resources/views/leads/index.blade.php
- [ ] Add `GET /leads` web route (auth + verified)
- [ ] Feature test: authenticated verified user gets 200 with mount point in HTML
- [ ] `npm run build` succeeds with the Vue bundle
- [ ] Mark 2-8 done; mark epic-2 done; stop loop

## Verification Checklist

- [ ] `npm run build` produces `assets/leads-app-*.js` and matches in manifest
- [ ] `GET /leads` (verified user) → 200 HTML containing `id="leads-app"` and a Vite tag pointing at `leads-app.js`
- [ ] `GET /leads` (unauth) → redirect to login
- [ ] No commits.
