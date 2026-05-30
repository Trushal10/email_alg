# CLAUDE.md — bmad-project

This file provides guidance to Claude Code when working in this repository.

## Project Overview

**Single-organization CRM + Email Automation + Integration Platform.** Laravel 12 + Vue 3 (in transition from Blade + Alpine.js). Queue-first, event-driven, modular. Comparable to HubSpot / Brevo / GoHighLevel at mid-market price point.

See [docs/project-brief-input.md](docs/project-brief-input.md) for the raw vision.

## Layout

```
bmad-project/
├── _bmad/                            # BMAD installer state (do not edit)
├── _bmad-output/
│   ├── planning-artifacts/           # Brief, PRD, Architecture, Epics
│   └── implementation-artifacts/
│       ├── sprint-status.yaml        # Source of truth for sprint progress
│       └── saas-project/             # Per-story tracking files
├── docs/                             # Project knowledge (raw brief, etc.)
├── taskflow/                         # Implementation (Laravel + Vue/Alpine)  ← work here
└── CLAUDE.md                         # This file
```

## Authoritative References

- **Brief:** [_bmad-output/planning-artifacts/product-brief-bmad-project.md](_bmad-output/planning-artifacts/product-brief-bmad-project.md)
- **Distillate:** [_bmad-output/planning-artifacts/product-brief-bmad-project-distillate.md](_bmad-output/planning-artifacts/product-brief-bmad-project-distillate.md)
- **PRD:** [_bmad-output/planning-artifacts/prd.md](_bmad-output/planning-artifacts/prd.md)
- **Architecture:** [_bmad-output/planning-artifacts/architecture.md](_bmad-output/planning-artifacts/architecture.md)
- **Epics & Stories:** [_bmad-output/planning-artifacts/epics.md](_bmad-output/planning-artifacts/epics.md)
- **Sprint Status:** [_bmad-output/implementation-artifacts/sprint-status.yaml](_bmad-output/implementation-artifacts/sprint-status.yaml)
- **Improvements backlog:** [_bmad-output/improvement-later.md](_bmad-output/improvement-later.md)

## Working in `taskflow/`

All implementation code lives in `taskflow/`. The repo at `bmad-project/` itself is not a git repo; `taskflow/` is.

### Mandated Folder Structure (Backend)

Under `taskflow/app/`:

| Dir | Purpose |
|---|---|
| `Modules/<Domain>/` | Per-domain modules (Leads, Smtp, Templates, Campaigns, Automations, ...) — Controllers, Services, Repositories, Models, Requests, Resources, Events, Listeners, Jobs |
| `Services/` | Cross-module business logic services |
| `Repositories/` | Data access layer (Eloquent abstraction) |
| `Jobs/` | Queued jobs |
| `Events/` | Domain events |
| `Listeners/` | Event listeners |
| `Integrations/<Provider>/` | Each integration: `Connector.php`, `Service.php`, `Mapper.php`, `WebhookHandler.php` |
| `Helpers/` | Pure utility functions |
| `Traits/` | Reusable traits |

### Mandated Folder Structure (Frontend)

Under `taskflow/resources/js/` (Laravel convention; architecture.md says `src/` — see [improvement-later.md](_bmad-output/improvement-later.md) #2):

| Dir | Purpose |
|---|---|
| `components/` | Reusable UI components |
| `pages/` | Route pages |
| `layouts/` | Page layouts |
| `stores/` | Pinia stores |
| `router/` | Vue Router config |
| `services/` | API client services |
| `composables/` | Vue composition functions |

## Hard Rules

- ❌ No business logic in controllers (controllers orchestrate request → service → response only)
- ❌ No direct email send in request path — must go through `emailQueue`
- ❌ No hardcoded integrations — every integration lives in `app/Integrations/<provider>/`
- ❌ No monolithic files (>400 lines without justification)
- ❌ No `Model::query()` outside a repository
- ✅ Encrypt all credentials (Laravel `encrypted` cast)
- ✅ Queue all long-running work via dedicated queue names: `emailQueue`, `leadQueue`, `syncQueue`, `automationQueue`

## Common Commands (run from `taskflow/`)

```bash
# Install / setup
composer install
npm install
php artisan migrate

# Dev (combined)
composer dev    # php serve + queue:listen + pail logs + vite dev (via concurrently)

# Individual
php artisan serve
php artisan queue:listen
npm run dev

# Build
npm run build

# Test
composer test   # config:clear + artisan test
php artisan test
```

## Git Workflow

- Repository root: `taskflow/.git`
- Branch: `main`
- Commit prefixes: `feat:` (new feature), `fix:` (bug fix), `chore:` (tracking/bookkeeping/setup), `refactor:` (refactor without behaviour change), `test:`, `docs:`
- Do NOT push without explicit user instruction.
- Do NOT skip hooks (`--no-verify`) or bypass signing.

## Conventions

- **PHP classes:** PascalCase
- **PHP methods:** camelCase
- **DB tables:** plural snake_case (`leads`)
- **DB columns:** singular snake_case (`user_id`)
- **API routes:** `/api/v1/...`, kebab-case (`/api/v1/email-templates`)
- **Vue components:** PascalCase
- **Pinia stores:** `useXxxStore`
- **Events:** PascalCase past-tense (`LeadCreated`)
- **Jobs:** PascalCase verb-noun (`SendEmailJob`)

## When Implementing a Story

1. Read the story file in `_bmad-output/implementation-artifacts/saas-project/<story-key>.md`
2. Read the full acceptance criteria from [epics.md](_bmad-output/planning-artifacts/epics.md)
3. Reference [architecture.md](_bmad-output/planning-artifacts/architecture.md) for module location and patterns
4. Implement in `taskflow/`
5. Run `npm run build` and `php artisan test` before committing
6. Commit with correct prefix
7. Update sprint-status.yaml to mark story `done`

## Out of Scope (v1)

- Multi-tenancy / white-labeling (single-organization platform)
- Native mobile apps
- AI features (copy generation, scoring)
- Inbound email parsing / shared inbox
- Phone / SMS channels
- Landing page builder
