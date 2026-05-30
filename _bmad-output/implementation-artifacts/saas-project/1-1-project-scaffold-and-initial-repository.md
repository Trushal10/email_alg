---
story_id: 1-1
epic_id: 1
title: Project Scaffold and Initial Repository
status: done
created: 2026-05-28
implementation_target: taskflow/
---

# Story 1.1: Project Scaffold and Initial Repository

**Epic:** 1 — Foundation: Auth, Users, and RBAC
**Phase:** 1 (MVP)

## User Story

As a **developer**,
I want **the Laravel 11 backend and Vue 3 frontend projects scaffolded with the mandated folder structure**,
So that **all subsequent work has a consistent foundation**.

## Acceptance Criteria

**Given** a fresh repository,
**When** the scaffold is complete,
**Then** the backend has the directory tree from architecture.md §5 (`app/Modules/`, `app/Services/`, `app/Repositories/`, `app/Jobs/`, `app/Events/`, `app/Listeners/`, `app/Integrations/`, `app/Helpers/`, `app/Traits/`).
**And** the frontend has the directory tree from architecture.md §5 (`src/components/`, `src/pages/`, `src/layouts/`, `src/stores/`, `src/router/`, `src/services/`, `src/composables/`).
**And** `composer install` and `npm install` complete without errors.
**And** `php artisan serve` and `npm run dev` both start successfully.
**And** Laravel Breeze (API stack) is installed.
**And** Sanctum is installed and configured.
**And** Spatie Laravel Permission is installed.

## Context — Existing Codebase (Alpha)

`taskflow/` already contains:
- Laravel **12** (architecture mandated 11 — keeping 12 since it's already installed, newer, and the user picked "Refactor in place"; logging architecture update as an improvement)
- Laravel Breeze (full-stack, Blade + Alpine.js)
- Tailwind CSS, Vite
- Standard Laravel folders: app/{Http,Models,Providers,View}

**Gaps to close in this story:**
- No git repo
- Sanctum not installed (needed even though Breeze ships with cookie auth — we need API tokens too)
- Horizon not installed
- Spatie Laravel Permission not installed
- No Vue 3 (currently Alpine.js)
- No mandated backend dirs: Modules, Services, Repositories, Jobs, Events, Listeners, Integrations, Helpers, Traits
- No mandated frontend "src/" layout (Laravel uses resources/js/ by convention — see decision below)

## Frontend Layout Decision

Architecture.md §5 specifies frontend tree starting at `src/`. Laravel convention is `resources/js/`. Since we're refactoring `taskflow/` (a Laravel project) in place, **we keep `resources/js/` as the frontend root** and create the mandated subfolders (`components/`, `pages/`, `layouts/`, `stores/`, `router/`, `services/`, `composables/`) inside it. The architecture document should be updated to reflect this — logged as improvement.

## UI Strategy

Architecture mandates Vue 3 SPA. Alpha has Blade + Alpine. Migration is too large for Story 1.1 (a scaffold story). For 1.1 we:
- Install Vue 3 + Pinia + Vue Router + Axios infrastructure
- Keep Alpine.js working alongside (no behavioural change to existing Blade views)
- Vue migration is deferred to subsequent UI stories (e.g., 2.8 Lead List UI is the first new Vue surface)

## Implementation Tasks

- [x] Update sprint-status.yaml: epic-1 → in-progress, 1-1 → in-progress
- [ ] git init in taskflow/
- [ ] Create CLAUDE.md at project root with build/test commands and architectural references
- [ ] composer require: laravel/sanctum, laravel/horizon, spatie/laravel-permission
- [ ] Publish Sanctum, Horizon, Permission config + migrations
- [ ] npm install: vue@^3, pinia, vue-router@4, axios
- [ ] Create mandated backend directories under taskflow/app/
- [ ] Create mandated frontend directories under taskflow/resources/js/
- [ ] Place .gitkeep in empty directories
- [ ] Verify composer install / npm install clean
- [ ] Run npm run build — must complete without errors
- [ ] git add + commit with `feat:` prefix
- [ ] Mark 1-1 done in sprint-status.yaml

## Verification Checklist

- [ ] Backend dirs exist: `app/Modules`, `app/Services`, `app/Repositories`, `app/Jobs`, `app/Events`, `app/Listeners`, `app/Integrations`, `app/Helpers`, `app/Traits`
- [ ] Frontend dirs exist: `resources/js/components`, `resources/js/pages`, `resources/js/layouts`, `resources/js/stores`, `resources/js/router`, `resources/js/services`, `resources/js/composables`
- [ ] `composer.json` includes laravel/sanctum, laravel/horizon, spatie/laravel-permission
- [ ] `package.json` includes vue, pinia, vue-router, axios
- [ ] `config/horizon.php`, `config/sanctum.php`, `config/permission.php` exist
- [ ] taskflow/.git/ exists
- [ ] CLAUDE.md exists at project root
- [ ] `npm run build` succeeds
- [ ] git commit created with feat: prefix

## Notes

- Architecture mandates Laravel 11; alpha has Laravel 12. Keeping 12. Improvement logged.
- Architecture mandates frontend in `src/`; Laravel convention is `resources/js/`. Using `resources/js/`. Improvement logged.
- Alpine.js → Vue 3 migration deferred; only Vue infrastructure installed in this story.
