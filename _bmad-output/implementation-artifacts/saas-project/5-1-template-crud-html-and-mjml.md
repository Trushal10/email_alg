---
story_id: 5-1
epic_id: 5
title: Template CRUD (HTML and MJML)
status: done
created: 2026-05-29
implementation_target: taskflow/
fr_refs: [FR23]
---

# Story 5.1: Template CRUD (HTML and MJML)

**Epic:** 5 — Email Template System
**Phase:** 5 (MVP)

## User Story

As a **user (Admin or Staff)**,
I want **to create, edit, and delete email templates, authoring the body in either raw HTML or MJML and getting the MJML compiled to HTML at save time**,
so that **the team can reuse consistent message designs, the sending engine (6-1) just reads pre-compiled HTML on send (no per-send render cost), and the eventual UI (5-5) can offer both editing modes against a stable persistence shape**. _(FR23)_

## Acceptance Criteria

1. **New `email_templates` table** with columns: `id` (auto), `name` (string 255 NOT NULL), `subject` (string 998 NOT NULL — RFC 5322 line-length cap), `body_html` (longText NULL), `body_mjml` (longText NULL), `body_html_compiled` (longText NULL — server-managed cache of the rendered MJML, OR a copy of `body_html` when HTML mode), `category` (string 32 NOT NULL, default `'Marketing'`), `created_at`, `updated_at`, `deleted_at` (soft deletes). Migration is forward-only; no destructive change. Indexes: `(category)` for the eventual 5-4 filter; `(deleted_at)` is auto-added by Eloquent's SoftDeletes via the column.
2. **`App\Models\EmailTemplate`** in `app/Modules/Templates/Models/EmailTemplate.php` (NOT in `app/Models/` — the Templates module's local Models folder, mirroring how `SmtpAccount` lives at the top level because it predates the module convention; for new modules, models live inside the module). Uses `HasFactory` and `SoftDeletes`. `$fillable = ['name', 'subject', 'body_html', 'body_mjml', 'category']`. **`body_html_compiled` is NOT in `$fillable`** — server-managed-only, same pattern as `verification_status` (4-1) and `warmup_started_at` (4-6). `$casts = []` (all strings). Class constant `CATEGORIES = ['OTP', 'Invoice', 'Marketing', 'Notification', 'System']` for the 5-4 enum (validation in 5-1 uses it).
3. **Exactly one of `body_html` or `body_mjml` must be present on create.** Validation:
   - `body_html` and `body_mjml` are each `['nullable', 'string']`.
   - **Cross-field rule** via `withValidator()` `->after(...)`: when both are null → 422 with error "Either body_html or body_mjml must be provided." When BOTH are non-null → 422 with the same error (a template uses one mode, not two). Errors attach to `body_html` (deterministic field for the UI to highlight).
   - On Update: the existing row already has one or the other; the rule resolves combined state. PATCHing `body_html: <new>` with the existing row having `body_mjml: <existing>` is treated as a **mode switch** — the new body_html wins, body_mjml is cleared. PATCH `body_html: null` when body_mjml is null too → 422 (would leave the template with no body). PATCH neither field → no body validation triggers (subject/name/category-only update).
4. **`MjmlCompiler` contract** at `app/Modules/Templates/Contracts/MjmlCompiler.php` with a single method:
   ```php
   public function compile(string $mjml): MjmlCompileResult;
   ```
   Where `MjmlCompileResult` is a final readonly value object at `app/Modules/Templates/Support/MjmlCompileResult.php` with three properties:
   ```php
   public function __construct(
       public readonly bool $valid,
       public readonly ?string $html,
       public readonly array $errors,
   ) {}
   ```
   - `valid = true` → `$html` is non-null and `$errors === []`.
   - `valid = false` → `$html === null` and `$errors` is a non-empty list of parser/validator messages (strings).
5. **`NaiveMjmlCompiler`** (default impl at `app/Modules/Templates/Services/NaiveMjmlCompiler.php`) — pure-PHP MVP that:
   - Validates MJML by loading it with `DOMDocument::loadXML(...)` under `libxml_use_internal_errors(true)`. If `libxml_get_errors()` returns anything → invalid; collect each `LibXMLError::$message` into `$errors`.
   - "Compiles" by traversing the DOM and rewriting MJML tags via a tag map: `mjml` → `html`, `mj-body` → `body`, `mj-section` → `div` (with `class="mj-section"`), `mj-column` → `div` (`class="mj-column"`), `mj-text` → `p`, `mj-button` → `a` (with `class="mj-button"`), `mj-image` → `img`, `mj-divider` → `hr`, `mj-spacer` → `div` (with `class="mj-spacer"`). Unknown `mj-*` tags pass through as `<div class="mj-unknown" data-tag="...">`. Attributes are preserved verbatim (no allow-list; XSS is owner-trusted at template-author time, the recipient-side concern is the sender's responsibility).
   - The output is wrapped in a minimal `<!DOCTYPE html><html><head><meta charset="utf-8"></head>...</html>` shell.
   - **Documented in code AND scope decisions:** this is an MVP. A real `NodeMjmlCompiler` that shells out to `npx mjml` is a follow-up improvement (see improvement-later.md after this story lands).
6. **`AppServiceProvider::register()`** binds `MjmlCompiler::class` → `NaiveMjmlCompiler::class` (simple `->bind()`, no closure — no config switch yet; the eventual Node-based compiler is the only foreseen alternative).
7. **`TemplateService`** at `app/Modules/Templates/Services/TemplateService.php` with the standard 4-1-shaped CRUD surface:
   - `paginate(int $perPage): LengthAwarePaginator` — returns templates ordered by `created_at DESC, id DESC`.
   - `create(array $data): EmailTemplate` — applies defaults (`category ?? 'Marketing'`), persists, then **populates `body_html_compiled`** in a single follow-up `save()`:
     - If `body_mjml` is set → `compile($body_mjml)`; if the result is invalid, throw `\InvalidArgumentException` (validation should have caught it; this is defensive).
     - If `body_html` is set → `body_html_compiled = body_html` (HTML mode is a passthrough).
   - `update(EmailTemplate $tpl, array $data): EmailTemplate` — same pattern. If `body_html` or `body_mjml` changed → recompile/refresh `body_html_compiled`. **Mode-switch semantics:** when the new payload has `body_html` set and the existing row had `body_mjml`, the service clears the old `body_mjml` (and vice versa) so the row always reflects one mode.
   - `delete(EmailTemplate $tpl): void` — wraps in `DB::transaction` + `lockForUpdate`, then calls the private `assertNotInUse($tpl)` → throws `TemplateInUseException` if a referencing campaign exists. The campaign hook follows the 4-1 stub pattern.
   - `isInUse(EmailTemplate $tpl): bool` — **returns `false` for 5-1**. TODO comment points to story 9-3 (`Campaign::scheduled()->where('email_template_id', $tpl->id)->exists()`).
8. **`TemplateInUseException`** at `app/Modules/Templates/Exceptions/TemplateInUseException.php` extends `\Exception`. Handled by Laravel into a 409 response via the controller (not a global handler change — local try/catch in the controller turns it into `response()->json([...], 409)`).
9. **Requests:**
   - `CreateTemplateRequest` at `app/Modules/Templates/Requests/CreateTemplateRequest.php`:
     - `name` → `['required', 'string', 'max:255']`
     - `subject` → `['required', 'string', 'max:998']`
     - `body_html` → `['nullable', 'string']`
     - `body_mjml` → `['nullable', 'string']`
     - `category` → `['sometimes', 'string', Rule::in(EmailTemplate::CATEGORIES)]`
     - `withValidator()` cross-field rule + MJML compile validation (when `body_mjml` present, call the compiler; if invalid, attach `$result->errors` to `body_mjml` and 422).
   - `UpdateTemplateRequest` — same rules with `sometimes` prefixes; `withValidator()` resolves combined state for the body-mode check, and (importantly) DOES NOT re-validate the existing row's MJML — only the incoming payload's `body_mjml` (avoids a flap where a previously-saved template with subtly-invalid MJML can't be updated for name-only changes).
10. **`TemplateResource`** at `app/Modules/Templates/Resources/TemplateResource.php` returns:
    ```php
    [
        'id' => (int) $this->id,
        'name' => (string) $this->name,
        'subject' => (string) $this->subject,
        'body_html' => $this->body_html,
        'body_mjml' => $this->body_mjml,
        'body_html_compiled' => $this->body_html_compiled,
        'category' => (string) $this->category,
        'created_at' => $this->created_at?->utc()->toIso8601String(),
        'updated_at' => $this->updated_at?->utc()->toIso8601String(),
    ]
    ```
    `body_html_compiled` IS exposed — consumers (preview UI, eventual send job) need read access; the field is non-sensitive.
11. **`TemplateController`** at `app/Modules/Templates/Controllers/TemplateController.php` (NOT under `app/Http/Controllers/` — controllers live in the module per CLAUDE.md). Methods:
    - `index(Request $request) → TemplateResource::collection(...)` paginator.
    - `store(CreateTemplateRequest $request) → TemplateResource` (201).
    - `show(EmailTemplate $template) → TemplateResource` (route-model-bound).
    - `update(UpdateTemplateRequest $request, EmailTemplate $template) → TemplateResource`.
    - `destroy(EmailTemplate $template) → JsonResponse` — wraps `TemplateService::delete` in try/catch; returns `409 { error: "template_in_use", details: {...} }` on `TemplateInUseException`, else `204 No Content`.
    - **No business logic in the controller** (CLAUDE.md hard rule). Delegate to `TemplateService` for all writes.
12. **Routes** in `routes/api.php` (or wherever the existing `/api/v1/smtp-accounts` routes live):
    - `Route::apiResource('templates', TemplateController::class)` inside the existing `/api/v1` group with `sanctum` middleware.
    - **Authorization:** both Admin AND Staff can manage templates (content authoring is not infrastructure). The route group requires `auth:sanctum` + `verified` (email-verified) only. No role gate beyond authentication — different from the SMTP routes which were admin-only.
13. **Factory** at `database/factories/EmailTemplateFactory.php`:
    - `definition()`: returns a default HTML-mode template with `category='Marketing'`.
    - `withMjml(string $mjml = null)` state helper: sets `body_html=null, body_mjml = $mjml ?? <basic valid mjml>`.
    - `withCategory(string $category)` state helper.
14. **No regression.** `composer test` stays green. New tests under `tests/Feature/Modules/Templates/`. No `phpunit.xml` changes. No new composer packages. No new npm packages.
15. **Out-of-scope for 5-1** (defer, do NOT build):
    - **Variable substitution at send time** — that's story 5-2 (`{{name}}` etc.).
    - **The `/variables` endpoint** — story 5-2.
    - **Preview endpoints** — story 5-3 (`POST /preview`, `POST /preview-send`).
    - **`?category=` query filter** — story 5-4 (column exists in 5-1; filtering ships in 5-4).
    - **OTP queue routing** — story 5-4.
    - **UI / template editor** — story 5-5.
    - **A real MJML compiler** (Node subprocess, pure-PHP MJML library, remote API) — improvement-later.
    - **Per-template authorization rules** — every authenticated, verified user can manage every template; team-scoped permissions are post-MVP.
    - **Versioning / draft state** — single-source-of-truth row only; no `is_published`, no version history.
    - **Wiring `Campaign::where('email_template_id', ...)` into `isInUse`** — story 9-3.

## Scope Decisions

- **One body mode at a time.** A template is EITHER an HTML template OR an MJML template, never both. Storing both lets the operator drift (which is the source of truth?); rejecting both at validation keeps the model unambiguous. The mode-switch semantics on update (set the new mode's field → clear the other) preserves this invariant across edits.
- **`body_html_compiled` is a server-managed cache, not user input.** Same security/UX principle as `verification_status`: the user submits source (HTML or MJML); the server derives the compiled form. Exposing `body_html_compiled` to the API would let a caller forge a compilation result and skip MJML validation entirely.
- **`NaiveMjmlCompiler` is shipped as the production default, not a "stub".** It validates via DOMDocument (real XML parser, catches well-formedness errors), wraps in HTML, rewrites mj-* tags to their HTML equivalents. The rendered output is uglier than a real MJML compile but it's valid HTML that opens in any email client. A future Node-based compiler can drop in via a one-line container binding swap; the contract stays.
- **Why not add `mjml/mjml-php` or `qferr/mjml-php` to composer?** Two reasons: (a) the project's CLAUDE.md hard-rule against new packages is mainly about scope creep; here the compiler IS the feature, so a package would be justified — but the pure-PHP MJML ports have small maintainer communities and unclear long-term support; (b) the Node-based `mjml` package (the canonical one from the Mjmlio team) is more reliable but requires shelling out to Node — that's the right v2 choice. For v1, the naive in-process compiler is fast, deterministic, and shippable without a new dependency.
- **MJML validation uses real XML parsing.** `DOMDocument::loadXML` with `LIBXML_NOWARNING | LIBXML_NOERROR` and `libxml_use_internal_errors(true)` catches: unclosed tags, mismatched tags, invalid attribute syntax, illegal characters. It does NOT validate semantics (e.g., `<mj-column>` outside `<mj-section>`); that level of validation is a Node-MJML concern. For 5-1 the "is this parseable" bar is enough.
- **Tag map is intentionally tiny.** mjml/mj-body/mj-section/mj-column/mj-text/mj-button/mj-image/mj-divider/mj-spacer. Most MJML emails use this subset. Unknown `mj-*` tags fall back to `<div class="mj-unknown">` so the output is still valid HTML.
- **Subject max length 998.** RFC 5322's line-length cap (998 octets) is the deliverability boundary. Some SMTP servers reject longer subjects outright; some truncate.
- **`category` is a string, not an enum DB type.** Portable across MySQL/Postgres/SQLite (test env uses SQLite). Validation enforces the enum at the API; the DB column is a string for future flexibility (e.g., user-defined categories in a v2).
- **`category` default `'Marketing'` is set at the DB level AND the service level.** Both: the DB default catches direct inserts (seeders, fixtures); the service default catches API POSTs without the field. AC 5-4 mentions "Given the migration runs, When a template is created without category, Then category defaults to Marketing" — the DB default is what makes this work without service involvement.
- **Templates are NOT admin-only.** SMTP CRUD was admin-only because credentials are sensitive infrastructure. Templates are content; staff users who write copy need to create/edit. The route gate is `auth:sanctum + verified`, no role check.
- **Delete-in-use returns 409, not 422.** 422 is for "your request payload is invalid"; 409 ("Conflict") is for "your request is well-formed but the current state of the resource prevents it." Deleting a template that's referenced is a state conflict, not a validation error.
- **`isInUse()` returns false in 5-1.** Same stub-pattern as `SmtpAccountService::isInUse()` from 4-1 (which is also still stubbed pending Campaigns in Epic 9). Story 9-3 wires the actual `Campaign::scheduled()->where(...)` query.
- **Soft deletes, not hard deletes.** A deleted template that turns out to be referenced after the fact (race against a campaign create) should restore cleanly. Hard-deletes would lose the row.
- **No `body_html` sanitization at write time.** The template-author is trusted; they're authoring marketing content. Output sanitization for received-mail rendering is a different layer (the recipient's email client). Logged to improvement-later if a customer ever needs strict HTML sanitization (e.g., for shared-team templates with untrusted authors).
- **Validation rejects MJML on Update only if `body_mjml` is in the payload.** This avoids a "you can't update the name because the historical MJML is now subtly invalid by today's parser" flap. The existing `body_html_compiled` stays unchanged when the body fields aren't touched.

## Files to Add / Modify

```
taskflow/
├── app/Modules/Templates/                                                  # NEW MODULE
│   ├── Contracts/
│   │   └── MjmlCompiler.php                                                # ADD
│   ├── Controllers/
│   │   └── TemplateController.php                                          # ADD
│   ├── Exceptions/
│   │   └── TemplateInUseException.php                                      # ADD
│   ├── Models/
│   │   └── EmailTemplate.php                                               # ADD
│   ├── Requests/
│   │   ├── CreateTemplateRequest.php                                       # ADD
│   │   └── UpdateTemplateRequest.php                                       # ADD
│   ├── Resources/
│   │   └── TemplateResource.php                                            # ADD
│   ├── Services/
│   │   ├── NaiveMjmlCompiler.php                                           # ADD
│   │   └── TemplateService.php                                             # ADD
│   └── Support/
│       └── MjmlCompileResult.php                                           # ADD (value object)
├── app/Providers/
│   └── AppServiceProvider.php                                              # MODIFY: bind MjmlCompiler
├── routes/
│   └── api.php                                                             # MODIFY: add Route::apiResource('templates', ...)
├── database/factories/
│   └── EmailTemplateFactory.php                                            # ADD
├── database/migrations/
│   └── 2026_05_29_150000_create_email_templates_table.php                  # ADD
└── tests/Feature/Modules/Templates/
    ├── EmailTemplateMigrationTest.php                                      # ADD
    ├── NaiveMjmlCompilerTest.php                                           # ADD (~6 unit tests)
    ├── CreateTemplateTest.php                                              # ADD (~7 tests)
    ├── UpdateTemplateTest.php                                              # ADD (~5 tests)
    ├── DeleteTemplateTest.php                                              # ADD (~4 tests)
    ├── ListTemplatesTest.php                                               # ADD (~3 tests)
    └── ShowTemplateTest.php                                                # ADD (~3 tests)
```

No new composer packages. No new npm packages. No frontend changes.

## Tasks / Subtasks

- [x] **Task 1: Migration** (AC: 1)
  - [x] Create `database/migrations/2026_05_29_150000_create_email_templates_table.php`.
  - [x] `up()`: `Schema::create('email_templates', function (Blueprint $t) { $t->id(); $t->string('name'); $t->string('subject', 998); $t->longText('body_html')->nullable(); $t->longText('body_mjml')->nullable(); $t->longText('body_html_compiled')->nullable(); $t->string('category', 32)->default('Marketing'); $t->timestamps(); $t->softDeletes(); $t->index('category'); });`
  - [x] `down()`: `Schema::dropIfExists('email_templates');`
  - [x] Test `tests/Feature/Modules/Templates/EmailTemplateMigrationTest.php::test_email_templates_columns_added` using `Schema::hasColumns(...)` for the full set.

- [x] **Task 2: Model** (AC: 2)
  - [x] `app/Modules/Templates/Models/EmailTemplate.php` with `use HasFactory, SoftDeletes;` and the `$fillable` list. `body_html_compiled` NOT in `$fillable` with a comment explaining the server-managed-only rationale (cross-reference verification_status from 4-1 and warmup_started_at from 4-6).
  - [x] Add class constant `public const CATEGORIES = ['OTP', 'Invoice', 'Marketing', 'Notification', 'System'];`.
  - [x] Add `/** @use HasFactory<\Database\Factories\EmailTemplateFactory> */` hint.
  - [x] No new test file — coverage via CRUD tests.

- [x] **Task 3: `MjmlCompileResult` value object** (AC: 4)
  - [x] `app/Modules/Templates/Support/MjmlCompileResult.php` as a final readonly class with the three constructor-promoted properties. No methods.

- [x] **Task 4: `MjmlCompiler` contract** (AC: 4)
  - [x] `app/Modules/Templates/Contracts/MjmlCompiler.php` with the single `compile(string $mjml): MjmlCompileResult` method. Docblock spells out the valid/invalid output shape.

- [x] **Task 5: `NaiveMjmlCompiler` implementation** (AC: 5)
  - [x] `app/Modules/Templates/Services/NaiveMjmlCompiler.php implements MjmlCompiler`.
  - [x] `compile(string $mjml)`:
    1. `libxml_use_internal_errors(true)` + `libxml_clear_errors()`.
    2. Trim input; if empty → return `MjmlCompileResult(valid: false, html: null, errors: ['MJML body is empty.'])`.
    3. `$dom = new \DOMDocument();` then `$dom->loadXML($mjml, LIBXML_NONET);`.
    4. Collect `libxml_get_errors()` into `$errors[]` (one string per error).
    5. If `$errors !== []` → return `MjmlCompileResult(valid: false, html: null, errors: $errors)`.
    6. Tag rewrite: walk the DOM, for each element whose `nodeName` starts with `mj-`, look up the tag-map; replace with the mapped tag name (preserving attributes and children). Unknown mj-* tags → `div` with `class="mj-unknown" data-tag="<original>"`.
    7. Special root rewrite: `mjml` → `html`, `mj-body` → `body`.
    8. Wrap output: `<!DOCTYPE html>` + `$dom->saveXML($dom->documentElement)` with the rewritten root. Add a `<head><meta charset="utf-8"></head>` after `<html>`.
    9. Return `MjmlCompileResult(valid: true, html: $rendered, errors: [])`.
  - [x] Inline comment at the top of the class: "MVP MJML compiler — see improvement-later.md for the Node-based replacement plan."
  - [x] Tests in `NaiveMjmlCompilerTest.php`:
    - `test_compiles_minimal_valid_mjml` — input `<mjml><mj-body><mj-text>Hello</mj-text></mj-body></mjml>` → valid, html contains `<p>Hello</p>` and `<body>` and `<!DOCTYPE html>`.
    - `test_rejects_unclosed_tag` — input `<mjml><mj-body><mj-text>Hello</mj-body></mjml>` → invalid, errors non-empty.
    - `test_rejects_empty_input` — input `''` → invalid, error mentions "empty".
    - `test_rejects_malformed_xml` — input `<mjml><mj-text attr=">unquoted</mj-text></mjml>` → invalid.
    - `test_rewrites_known_mj_tags` — input with `mj-button`, `mj-image`, `mj-divider` → output contains the mapped HTML tags.
    - `test_unknown_mj_tag_falls_back_to_div_with_data_attr` — `<mjml><mj-body><mj-frobnicator>x</mj-frobnicator></mj-body></mjml>` → output contains `class="mj-unknown" data-tag="mj-frobnicator"`.

- [x] **Task 6: Service binding** (AC: 6)
  - [x] In `AppServiceProvider::register()`, add `$this->app->bind(MjmlCompiler::class, NaiveMjmlCompiler::class);`. Add the two `use` statements.

- [x] **Task 7: `TemplateInUseException`** (AC: 8)
  - [x] `app/Modules/Templates/Exceptions/TemplateInUseException.php` extending `\Exception` with a default message.

- [x] **Task 8: `TemplateService`** (AC: 7)
  - [x] Implement `paginate, create, update, delete, isInUse` per AC 7.
  - [x] Inject `MjmlCompiler $compiler` via the constructor (Laravel auto-resolves from the binding).
  - [x] Private `compileBody(EmailTemplate $tpl): void` helper: if `body_mjml` is set → call compiler; if invalid → throw `\InvalidArgumentException` (defensive); else → set `body_html_compiled = $result->html`. If `body_html` is set → set `body_html_compiled = body_html`.
  - [x] Mode-switch logic in update: if incoming payload has `body_html` → set the column, clear `body_mjml`. If incoming has `body_mjml` → set it, clear `body_html`. Then recompile.

- [x] **Task 9: Requests** (AC: 3, 9)
  - [x] `CreateTemplateRequest`: rules + `withValidator()` containing:
    1. The cross-field "exactly one of body_html/body_mjml" rule.
    2. The MJML compile-validation rule: if `body_mjml` is non-null, resolve `MjmlCompiler` via `$this->container->make(MjmlCompiler::class)` (FormRequest's container), call `compile`, if invalid attach `$result->errors` to `body_mjml` via `$v->errors()->add('body_mjml', $err)` for each.
  - [x] `UpdateTemplateRequest`: same shape with `sometimes` prefixes; resolved-state cross-field rule (consider the existing row's body fields when the payload doesn't set them). MJML compile only when `body_mjml` is in the payload.

- [x] **Task 10: `TemplateResource`** (AC: 10)
  - [x] Implement per AC 10. Expose `body_html_compiled` (read-only from the API consumer's perspective).

- [x] **Task 11: `TemplateController`** (AC: 11)
  - [x] All five RESTful methods. `destroy` wraps `TemplateService::delete` in try/catch for `TemplateInUseException` and returns 409 with `{ error: 'template_in_use', message: ... }`. Use route model binding for `EmailTemplate`.

- [x] **Task 12: Routes** (AC: 12)
  - [x] In `routes/api.php`, inside the existing `Route::prefix('v1')->middleware(['auth:sanctum', 'verified'])->group(...)`, add `Route::apiResource('templates', TemplateController::class);`. NO admin-only role middleware — see AC 12 scope decision.
  - [x] Verify the route names register: `php artisan route:list --path=templates`.

- [x] **Task 13: Factory** (AC: 13)
  - [x] `EmailTemplateFactory` with `definition()` returning a default HTML-mode template (`body_html = '<p>Hello {{name}}</p>'`, `body_mjml = null`, `category = 'Marketing'`).
  - [x] `withMjml(?string $mjml = null)` and `withCategory(string $category)` state helpers.

- [x] **Task 14: CRUD tests** (AC: 1, 3, 7, 9, 10, 11, 12)
  - [x] `CreateTemplateTest.php`:
    - `test_authenticated_verified_user_can_create_html_template` → 201, row exists, `body_html_compiled` equals `body_html`.
    - `test_authenticated_verified_user_can_create_mjml_template` → 201, `body_html_compiled` contains compiled HTML.
    - `test_create_rejects_missing_body` → 422 on `body_html`.
    - `test_create_rejects_both_body_html_and_body_mjml` → 422.
    - `test_create_rejects_invalid_mjml` → 422 with errors on `body_mjml`.
    - `test_create_rejects_unknown_category` → 422.
    - `test_guest_is_unauthorized_on_create` → 401.
  - [x] `UpdateTemplateTest.php`:
    - `test_update_changes_name_and_subject` → 200.
    - `test_update_html_to_mjml_clears_body_html_and_recompiles` → mode switch.
    - `test_update_mjml_recompiles_body_html_compiled`.
    - `test_update_rejects_clearing_both_bodies` → 422.
    - `test_guest_is_unauthorized_on_update` → 401.
  - [x] `DeleteTemplateTest.php`:
    - `test_delete_soft_deletes_the_template` → 204, `deleted_at` set.
    - `test_delete_returns_409_when_template_in_use` → uses a `TemplateService` stub or a `Mockery::mock` to force `isInUse=true`; alternative: a partial-mock approach — given that `isInUse()` is a public method, override via `app()->instance(TemplateService::class, $mockReturningTrue)`.
    - `test_delete_404_when_template_missing` → standard route-model-binding behaviour.
    - `test_guest_is_unauthorized_on_delete` → 401.
  - [x] `ListTemplatesTest.php`:
    - `test_list_returns_paginated_templates`.
    - `test_list_orders_by_created_at_desc`.
    - `test_guest_is_unauthorized_on_list` → 401.
  - [x] `ShowTemplateTest.php`:
    - `test_show_returns_template_with_compiled_body`.
    - `test_show_404_for_missing_template`.
    - `test_guest_is_unauthorized_on_show` → 401.

- [x] **Task 15: Verify build + tests** (AC: 14)
  - [x] `php artisan config:clear && php artisan test --filter='Template|Mjml'` → green.
  - [x] `php artisan test` → full suite green (355 baseline + ~35 new).
  - [x] `npm run build` → clean (no frontend changes).

## Dev Notes

### Existing State

- **No Templates module exists yet.** This story creates `app/Modules/Templates/` from scratch following the Smtp module's shape (`Contracts/, Services/, Models/, Controllers/, Requests/, Resources/, Exceptions/`).
- **Routes:** `routes/api.php` currently has the v1 prefix group with `auth:sanctum`. SMTP routes live inside an admin-role-only sub-group. **Templates routes go in the outer v1 group (auth:sanctum + verified only), not the admin sub-group.**
- **`SmtpAccountService::isInUse`** ([taskflow/app/Modules/Smtp/Services/SmtpAccountService.php](taskflow/app/Modules/Smtp/Services/SmtpAccountService.php)) is the canonical stub pattern. Mirror it: TODO comment pointing to the eventual epic-9 wiring + return false.
- **`SmtpAccountInUseException`** ([taskflow/app/Modules/Smtp/Exceptions/SmtpAccountInUseException.php](taskflow/app/Modules/Smtp/Exceptions/SmtpAccountInUseException.php)) — exception pattern to mirror.
- **`AppServiceProvider::register()`** currently has 4 bindings (3 simple, 1 closure for SmtpRotationPolicy). Add `MjmlCompiler` as a 5th — simple `->bind(A, B)` style.
- **No existing MJML library** in composer.json. No new package; the naive compiler is pure PHP.
- **`config/`** — no new config file for 5-1 (would create one only if we shipped the Node-based compiler with a config switch; not yet).
- **`phpunit.xml`** — `CACHE_STORE=array` continues to work; no cache state in 5-1.
- **`api.php` routes file:** typical Laravel 12 shape. The existing template patterns (smtp-accounts) use `Route::apiResource(...)` or explicit method routes; apiResource is the cleaner choice here.

### Architecture Compliance

- [PRD §FR23](_bmad-output/planning-artifacts/prd.md) — "The system shall support CRUD on email templates with HTML and MJML." ✅
- [architecture.md §3.7 Email Sending](_bmad-output/planning-artifacts/architecture.md) — "MJML for marketing template authoring; raw HTML allowed for advanced users. Server-side MJML rendering on save. Cached rendered HTML to avoid render-per-send." ✅
- [architecture.md §Modules](_bmad-output/planning-artifacts/architecture.md) — `app/Modules/Templates/` is listed. ✅
- [CLAUDE.md folder structure](CLAUDE.md) — Templates module follows the mandated `Controllers/Services/Repositories/Models/Requests/Resources/Events/Listeners/Jobs/Exceptions` layout. ✅
- CLAUDE.md "No business logic in controllers" — controller delegates to `TemplateService`. ✅
- CLAUDE.md "No `Model::query()` outside a repository" — `EmailTemplate::query()` lives inside `TemplateService::paginate`, which is the service layer (intent: controllers stay thin). ✅
- CLAUDE.md "Encrypt all credentials" — templates contain no credentials. N/A. ✅
- CLAUDE.md "Queue all long-running work" — MJML compile is in-process (DOMDocument is fast: sub-ms for typical template sizes). No queue needed. ✅
- CLAUDE.md no monolithic files >400 lines — Controllers and Service are ~100 lines each. ✅

### Library / Version Pins

- `laravel/framework: ^12.0`:
  - `Illuminate\Foundation\Http\FormRequest::withValidator()` — standard cross-field hook.
  - `Illuminate\Database\Eloquent\SoftDeletes` — already used by `SmtpAccount`.
  - `Illuminate\Routing\Router::apiResource` — generates 5 RESTful routes (index, store, show, update, destroy).
  - `Illuminate\Database\Eloquent\Builder::lockForUpdate` — used inside `delete()` transaction (mirror SmtpAccountService).
- `php: ^8.2`:
  - `DOMDocument::loadXML` — third arg `LIBXML_NONET` disables network entity loading (security: XXE defense).
  - `libxml_use_internal_errors(true)` — diverts libxml errors to a thread-local queue instead of warnings.
  - `final readonly class` — PHP 8.2 native readonly + final-class syntax for the value object.
- No new packages.

### File-Specific Guidance

**`MjmlCompileResult` value object:**

```php
<?php
namespace App\Modules\Templates\Support;

final readonly class MjmlCompileResult
{
    public function __construct(
        public bool $valid,
        public ?string $html,
        /** @var list<string> */
        public array $errors,
    ) {}
}
```

**`NaiveMjmlCompiler::compile` skeleton:**

```php
public function compile(string $mjml): MjmlCompileResult
{
    $mjml = trim($mjml);
    if ($mjml === '') {
        return new MjmlCompileResult(false, null, ['MJML body is empty.']);
    }

    libxml_clear_errors();
    $previousUseInternalErrors = libxml_use_internal_errors(true);

    try {
        $dom = new \DOMDocument('1.0', 'UTF-8');
        $loaded = $dom->loadXML($mjml, LIBXML_NONET);

        $libxmlErrors = libxml_get_errors();
        libxml_clear_errors();

        if (! $loaded || $libxmlErrors !== []) {
            $errors = array_map(
                static fn (\LibXMLError $e) => trim($e->message) . ' (line ' . $e->line . ')',
                $libxmlErrors !== [] ? $libxmlErrors : [(object) ['message' => 'failed to load XML', 'line' => 0]],
            );
            return new MjmlCompileResult(false, null, array_values($errors));
        }

        $this->rewriteTags($dom);
        $html = '<!DOCTYPE html>' . "\n" . $dom->saveXML($dom->documentElement);
        return new MjmlCompileResult(true, $html, []);
    } finally {
        libxml_use_internal_errors($previousUseInternalErrors);
    }
}

private const TAG_MAP = [
    'mjml' => 'html',
    'mj-body' => 'body',
    'mj-section' => 'div',
    'mj-column' => 'div',
    'mj-text' => 'p',
    'mj-button' => 'a',
    'mj-image' => 'img',
    'mj-divider' => 'hr',
    'mj-spacer' => 'div',
];

private function rewriteTags(\DOMDocument $dom): void
{
    // Process bottom-up via XPath so renaming a parent doesn't break the traversal.
    $xpath = new \DOMXPath($dom);
    /** @var \DOMNodeList<\DOMElement> $elements */
    $elements = $xpath->query('//*[starts-with(local-name(), "mj-") or local-name() = "mjml"]');
    $list = iterator_to_array($elements);
    // Reverse so children are renamed before parents (avoids invalidated handles).
    $list = array_reverse($list);

    foreach ($list as $el) {
        $original = $el->nodeName;
        $newName = self::TAG_MAP[$original] ?? null;

        if ($newName === null) {
            // Unknown mj-* → div with data-tag attribute.
            $replacement = $dom->createElement('div');
            $replacement->setAttribute('class', 'mj-unknown');
            $replacement->setAttribute('data-tag', $original);
        } else {
            $replacement = $dom->createElement($newName);
            if ($newName === 'a' && ! $el->hasAttribute('class')) {
                $replacement->setAttribute('class', 'mj-button');
            }
            if (in_array($original, ['mj-section', 'mj-column', 'mj-spacer'], true)) {
                $replacement->setAttribute('class', match ($original) {
                    'mj-section' => 'mj-section',
                    'mj-column' => 'mj-column',
                    'mj-spacer' => 'mj-spacer',
                });
            }
        }

        // Copy attributes.
        foreach ($el->attributes as $attr) {
            if (! $replacement->hasAttribute($attr->nodeName)) {
                $replacement->setAttribute($attr->nodeName, $attr->nodeValue);
            }
        }

        // Move children.
        while ($el->firstChild) {
            $replacement->appendChild($el->firstChild);
        }

        $el->parentNode?->replaceChild($replacement, $el);
    }
}
```

**`CreateTemplateRequest::withValidator` cross-field rule:**

```php
public function withValidator(\Illuminate\Contracts\Validation\Validator $validator): void
{
    $validator->after(function ($v) {
        $html = $this->input('body_html');
        $mjml = $this->input('body_mjml');

        $hasHtml = is_string($html) && $html !== '';
        $hasMjml = is_string($mjml) && $mjml !== '';

        if (! $hasHtml && ! $hasMjml) {
            $v->errors()->add('body_html', 'Either body_html or body_mjml must be provided.');
            return;
        }
        if ($hasHtml && $hasMjml) {
            $v->errors()->add('body_html', 'Provide exactly one of body_html or body_mjml, not both.');
            return;
        }
        if ($hasMjml) {
            /** @var \App\Modules\Templates\Contracts\MjmlCompiler $compiler */
            $compiler = $this->container->make(\App\Modules\Templates\Contracts\MjmlCompiler::class);
            $result = $compiler->compile($mjml);
            if (! $result->valid) {
                foreach ($result->errors as $err) {
                    $v->errors()->add('body_mjml', $err);
                }
            }
        }
    });
}
```

**`TemplateController::destroy`:**

```php
public function destroy(EmailTemplate $template): JsonResponse
{
    try {
        $this->service->delete($template);
        return response()->json(null, 204);
    } catch (TemplateInUseException $e) {
        return response()->json([
            'error' => 'template_in_use',
            'message' => $e->getMessage(),
        ], 409);
    }
}
```

### Anti-Patterns to Avoid

- ❌ Do NOT add `body_html_compiled` to `$fillable`. Server-managed-only field.
- ❌ Do NOT skip MJML compile on update when `body_mjml` changes. The cache must stay coherent with the source.
- ❌ Do NOT recompile when only `name`/`subject`/`category` change. Wasted CPU and a flap-risk for historical templates with subtly-invalid MJML.
- ❌ Do NOT use `Model::query()` inside the controller. Service layer owns data access.
- ❌ Do NOT add admin-only middleware on the templates routes. Staff can author templates.
- ❌ Do NOT throw `TemplateInUseException` from inside the controller. Service-owned exception; controller catches and translates to 409.
- ❌ Do NOT shell out to Node from `NaiveMjmlCompiler` "just in case mjml is installed". This couples the runtime to Node availability and adds non-determinism to tests. The replacement happens via a new class + binding swap, not inline detection.
- ❌ Do NOT add a `Type` enum class for `body_mode` (html vs mjml). The "which mode" is implied by which body field is set; an explicit enum is redundant state.
- ❌ Do NOT mass-assign `body_html_compiled` from update payloads. The mutator path is service-controlled.
- ❌ Do NOT add a "draft / published" state. Single-source-of-truth row.
- ❌ Do NOT add per-template ACLs. Every authenticated, verified user manages every template (v1 scope).
- ❌ Do NOT hard-delete templates. Soft-deletes (`SoftDeletes` trait + `deleted_at`).
- ❌ Do NOT sanitize HTML at write time. Operator-trusted content.
- ❌ Do NOT cache the MJML compile result outside the row itself. The `body_html_compiled` column IS the cache.
- ❌ Do NOT log invalid-MJML attempts to a log channel. Standard 422 + `assertJsonValidationErrors` flow.
- ❌ Do NOT use `Cache::` for anything in this story. No cache state.

### Previous Story Intelligence (4-1, 4-7, prior modules)

- **4-1's `SmtpAccountService::isInUse` stub pattern** is the model. Story 5-1's `TemplateService::isInUse` does the same: returns false with a TODO pointing to the future epic. Epic 9-3 wires `Campaign::scheduled()->where('email_template_id', ...)`.
- **4-1's `SmtpAccountInUseException`** is the model for `TemplateInUseException` — extends `\Exception`, default message, controller-handled.
- **4-1's `CreateSmtpAccountRequest` per-provider `match`** is irrelevant here — templates don't have providers. But the `withValidator()` cross-field hook is the same shape.
- **4-7's container binding closure** is overkill for 5-1 — the MjmlCompiler binding is a simple `->bind(A, B)`, no config switch yet.
- **4-6's `warmup_started_at` server-managed-only pattern** is the model for `body_html_compiled`. Same `$fillable` comment style; same security framing (validation is the gate).
- **4-5/4-6/4-7 dev-log learning, third time**: services that enumerate field assignments must explicitly thread new columns. For Templates this is a fresh service so the trap is moot, but copy the pattern of explicit per-field assignment for clarity.
- **No existing dev-log mentions templates** — this is greenfield. Be mindful that 5-2 (variables), 5-3 (preview), 5-4 (filtering), 5-5 (UI) build on this. Resist the urge to ship any of them ahead of time.
- **Route auth pattern from 1-3 (Sanctum tokens) + 1-5 (verified email)** is established; the v1 prefix group typically chains `auth:sanctum + verified`.

### Test Strategy

- **Migration test** uses `Schema::hasColumns(...)` against the freshly-migrated schema. No row seeding.
- **NaiveMjmlCompiler tests** are pure unit tests — instantiate the class, call `compile`, assert on the `MjmlCompileResult` shape. No Laravel infra needed; can extend `Tests\TestCase` for consistency or PHPUnit `TestCase` directly. Use `Tests\TestCase` for consistency with the rest of the suite.
- **CRUD tests** follow the established `Tests\Feature\Api\Admin\SmtpAccount\*Test` pattern: `RefreshDatabase`, factory-built admin user via `User::factory()->create()` + `assignRole`. For templates use `Sanctum::actingAs($user, ['*'])` and verify 200/201/204/401/422/409 status codes + JSON shape via `assertJsonPath`.
- **The "delete in use" 409 test** needs to fake `isInUse=true`. Use `$this->instance(TemplateService::class, Mockery::mock(...))` to swap the bound service for a mock that returns true on `isInUse`, then verify the controller responds 409. Alternatively, write a `FakeTemplateService` test double that always returns true.
- **MJML validation tests** use real valid + invalid MJML strings:
  - Valid: `<mjml><mj-body><mj-text>Hello {{name}}</mj-text></mj-body></mjml>`
  - Invalid: `<mjml><mj-body><mj-text>Hello</mj-body></mjml>` (unclosed `mj-text`)
- **Existing tests stay green**: no existing test references templates; risk of regression is essentially zero.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L680-L699](_bmad-output/planning-artifacts/epics.md) — Story 5.1 ACs.
- [Source: _bmad-output/planning-artifacts/prd.md#L324](_bmad-output/planning-artifacts/prd.md) — FR23 template CRUD requirement.
- [Source: _bmad-output/planning-artifacts/architecture.md#L239-L242](_bmad-output/planning-artifacts/architecture.md) — MJML decision + server-side render-on-save + cached HTML.
- [Source: _bmad-output/planning-artifacts/architecture.md#L363](_bmad-output/planning-artifacts/architecture.md) — `app/Modules/Templates/` in the architecture's module list.
- [Source: taskflow/app/Modules/Smtp/Services/SmtpAccountService.php](taskflow/app/Modules/Smtp/Services/SmtpAccountService.php) — service pattern, isInUse stub.
- [Source: taskflow/app/Modules/Smtp/Exceptions/SmtpAccountInUseException.php](taskflow/app/Modules/Smtp/Exceptions/SmtpAccountInUseException.php) — exception pattern.
- [Source: taskflow/app/Modules/Smtp/Controllers/](taskflow/app/Modules/Smtp/Controllers/) — controller layout.
- [Source: taskflow/app/Providers/AppServiceProvider.php](taskflow/app/Providers/AppServiceProvider.php) — binding registration site.
- [Source: CLAUDE.md](CLAUDE.md) — folder structure, hard rules, conventions.

## Verification Checklist

- [ ] Migration `create_email_templates_table` creates the documented columns with the right types and defaults.
- [ ] `EmailTemplate` model in `app/Modules/Templates/Models/` (not `app/Models/`); SoftDeletes; `body_html_compiled` NOT fillable.
- [ ] `MjmlCompiler` contract + `MjmlCompileResult` value object + `NaiveMjmlCompiler` impl all exist and the compiler is container-bound.
- [ ] `TemplateService` ships `paginate/create/update/delete/isInUse`, threads the compiler.
- [ ] `TemplateInUseException` exists and is translated to 409 by the controller.
- [ ] `CreateTemplateRequest` + `UpdateTemplateRequest` validate the cross-field "exactly one body" rule and the MJML compile check.
- [ ] `TemplateResource` exposes `body_html_compiled`.
- [ ] `TemplateController` is RESTful, delegates to service, returns 409 on in-use delete.
- [ ] Routes registered under `/api/v1/templates`, auth:sanctum + verified, no admin role gate.
- [ ] `EmailTemplateFactory` with state helpers.
- [ ] 7+ NaiveMjmlCompiler tests + 7 Create + 5 Update + 4 Delete + 3 List + 3 Show + 1 Migration = ~30 new tests.
- [x] `composer test` → 391 passed / 2292 assertions (was 355/2175 pre-5-1; 36 new tests including 6 review-driven regressions).
- [x] `npm run build` → clean (vite v7.3.3, 77 modules, built in 3.24s).
- [x] No commits or push — orchestrator pattern preserved.

## Dev Agent Record

### Agent Model Used

claude-opus-4-7 (Claude Code, `bmad-dev-story` skill, 2026-05-29).

### Debug Log References

- Initial run: 30 new template tests passed on first try (385 total / 2275 assertions).
- Mid-review patch: `libxml_set_external_entity_loader` returns `bool` in PHP 8.1+ (not the previous callable). Initial restore code crashed 12 tests; removed the restore — leaving the safe null-resolver in place process-wide is the right default (every other in-process XML load gets XXE immunity for free).
- One review-test had wrong expectation: PATCH with empty `body_html` and an existing `body_mjml` should normalize to null and 200 (the invariant holds via the existing MJML), NOT 422. Corrected to two tests covering both branches.
- Final: 391 passed / 2292 assertions, npm build clean.

### Completion Notes List

- **AC1 (migration):** [2026_05_29_150000_create_email_templates_table.php](taskflow/database/migrations/2026_05_29_150000_create_email_templates_table.php) creates the table with all 10 columns. `(category)` index for the 5-4 filter.
- **AC2 (model):** [EmailTemplate](taskflow/app/Modules/Templates/Models/EmailTemplate.php) lives inside the module (not `app/Models/`), uses SoftDeletes + HasFactory, has the `CATEGORIES` class constant. `body_html_compiled` is NOT fillable.
- **AC3 (cross-field validation):** Both requests use `withValidator()` to enforce "exactly one of body_html or body_mjml". Update resolves combined state (payload wins; falls back to existing row's value) plus a defensive `instanceof EmailTemplate` guard against unresolved route params.
- **AC4/5 (compiler):** [MjmlCompiler interface](taskflow/app/Modules/Templates/Contracts/MjmlCompiler.php) + [MjmlCompileResult value object](taskflow/app/Modules/Templates/Support/MjmlCompileResult.php) + [NaiveMjmlCompiler impl](taskflow/app/Modules/Templates/Services/NaiveMjmlCompiler.php) (DOMDocument-based validation, mj-* tag rewrite, HTML wrap with `<head><meta charset="utf-8"/>`).
- **AC6 (binding):** AppServiceProvider binds `MjmlCompiler` → `NaiveMjmlCompiler`.
- **AC7 (service):** [TemplateService](taskflow/app/Modules/Templates/Services/TemplateService.php) — paginate/create/update/delete/isInUse with the 4-1 stub pattern for isInUse. Mode-switch normalizes empty strings to null (model invariant).
- **AC8 (exception):** TemplateInUseException with `render()` returning 409.
- **AC9 (requests):** Cross-field rules per spec.
- **AC10 (resource):** Exposes `body_html_compiled`.
- **AC11/12 (controllers + routes):** 5 action-controllers under `App\Modules\Templates\Controllers\Api\` matching the established alpha convention (NOT `apiResource`). Routes under `/api/v1/templates`, `auth:sanctum + verified.api`, NO admin gate.
- **AC13 (factory):** `withMjml()`, `withCategory()` state helpers; definition() default is HTML mode.
- **AC14 (no regression):** 391 / 2292; 36 new tests; baseline 355 unchanged.
- **AC15 (out-of-scope held):** No variable substitution (5-2), no preview endpoints (5-3), no `?category=` filter (5-4), no UI (5-5).

### File List

**Added (taskflow/):**
- `database/migrations/2026_05_29_150000_create_email_templates_table.php`
- `app/Modules/Templates/Models/EmailTemplate.php`
- `app/Modules/Templates/Contracts/MjmlCompiler.php`
- `app/Modules/Templates/Support/MjmlCompileResult.php`
- `app/Modules/Templates/Services/NaiveMjmlCompiler.php`
- `app/Modules/Templates/Services/TemplateService.php`
- `app/Modules/Templates/Exceptions/TemplateInUseException.php`
- `app/Modules/Templates/Requests/CreateTemplateRequest.php`
- `app/Modules/Templates/Requests/UpdateTemplateRequest.php`
- `app/Modules/Templates/Resources/TemplateResource.php`
- `app/Modules/Templates/Controllers/Api/ListTemplatesController.php`
- `app/Modules/Templates/Controllers/Api/CreateTemplateController.php`
- `app/Modules/Templates/Controllers/Api/ShowTemplateController.php`
- `app/Modules/Templates/Controllers/Api/UpdateTemplateController.php`
- `app/Modules/Templates/Controllers/Api/DeleteTemplateController.php`
- `database/factories/EmailTemplateFactory.php`
- `tests/Feature/Modules/Templates/EmailTemplateMigrationTest.php`
- `tests/Feature/Modules/Templates/NaiveMjmlCompilerTest.php`
- `tests/Feature/Modules/Templates/CreateTemplateTest.php`
- `tests/Feature/Modules/Templates/UpdateTemplateTest.php`
- `tests/Feature/Modules/Templates/DeleteTemplateTest.php`
- `tests/Feature/Modules/Templates/ListTemplatesTest.php`
- `tests/Feature/Modules/Templates/ShowTemplateTest.php`

**Modified (taskflow/):**
- `app/Providers/AppServiceProvider.php` — added MjmlCompiler binding + imports.
- `routes/api.php` — added templates route group (auth:sanctum + verified.api, no admin gate) + controller imports.

**Modified (bmad-output/):**
- `_bmad-output/implementation-artifacts/saas-project/5-1-template-crud-html-and-mjml.md` — task checkboxes, Dev Agent Record, frontmatter status.
- `_bmad-output/improvement-later.md` — code-review defers.

### Change Log

- 2026-05-29 — Implemented Template CRUD (HTML + MJML). New Templates module with 5 action-controllers, MjmlCompiler contract + NaiveMjmlCompiler impl, mode-switch update semantics, soft deletes, 30 tests on first pass. Status → review.
- 2026-05-29 — Code review (Edge Case Hunter). 5 patches applied addressing real bugs: XXE billion-laughs DoS (DOCTYPE rejection + null external entity loader), missing `<head>`/`<meta charset>` wrap, libxml flag-order, empty-string body normalization, TypeError guard on unresolved route param. +6 regression tests. 6 deferred, 4 dismissed. Full suite 391 / 2292; npm build clean. Status → done.

### Review Findings

**Patches applied (2026-05-29):**

- [x] [Review][Patch] **#1 + #2 (HIGH, XXE)** — `LIBXML_NONET` doesn't block internal entity expansion (billion-laughs DoS) or `file://` SYSTEM identifiers on some libxml builds. Combined with the synchronous compile-in-request-path execution, this was a real DoS / file-disclosure risk on every POST/PATCH. Patched in two ways: (a) explicit regex rejection of any input containing `<!DOCTYPE` or `<!ENTITY` BEFORE `loadXML` runs; (b) `libxml_set_external_entity_loader(static fn () => null)` as belt-and-suspenders so even a slipped-through DOCTYPE can't fetch external resources. Three regression tests: `test_rejects_doctype_to_prevent_xxe`, `test_rejects_billion_laughs_entity_bomb`, `test_rejects_external_entity_via_system_identifier`. [NaiveMjmlCompiler.php](taskflow/app/Modules/Templates/Services/NaiveMjmlCompiler.php).
- [x] [Review][Patch] **#3 (MED, libxml flag order)** — `libxml_clear_errors()` was called BEFORE `libxml_use_internal_errors(true)`. Pre-existing error-queue entries from a prior caller could leak into our result. Swapped: flip the internal-errors flag first, then clear.
- [x] [Review][Patch] **#4 (MED, missing head/meta)** — Spec AC 5 step 8 promised `<head><meta charset="utf-8"/></head>` injection; the original impl skipped this. Added `ensureHtmlHead()` post-rewrite that prepends a `<head>` with meta charset to the rewritten `<html>` root (if a `<head>` doesn't already exist). New test `test_output_wraps_with_head_and_meta_charset`.
- [x] [Review][Patch] **#5 + #6 (HIGH/MED, empty-string body)** — Update flow accepted `body_html: ""` and stored it alongside `body_mjml`, violating the "exactly one body mode" model invariant. Patched by normalizing empty-string body values to null in `TemplateService::update` BEFORE the mode-switch clear-the-other logic runs. The invariant now holds across all payload shapes. Two regression tests: empty-html-with-existing-mjml normalizes to null + 200; empty-html-without-mjml rejects 422. [TemplateService.php](taskflow/app/Modules/Templates/Services/TemplateService.php).
- [x] [Review][Patch] **#13 (LOW, route-param TypeError)** — `UpdateTemplateRequest::withValidator` accessed `$existing->body_mjml` without first verifying `$existing` was a resolved EmailTemplate instance. Under explicit non-`apiResource` routes (which this story uses), `$this->route('template')` returns the raw string param before model binding completes. Added an `instanceof EmailTemplate` early return.
- [x] [Review][Patch] **Mid-review correction — libxml entity loader restore** — Initial XXE patch tried to capture and restore the previous entity loader via the return value of `libxml_set_external_entity_loader`. In PHP 8.1+ that function returns `bool`, not the previous callable; restore would crash. Removed the restore; leaving the safe null-resolver process-wide is the correct default — every other in-process XML load benefits from XXE immunity.

**Deferred (see `_bmad-output/improvement-later.md`):**

- [x] [Review][Defer] **#7 (MED, double compile)** — Validator calls `compile($mjml)`, then `TemplateService::create/update` calls `compile($mjml)` again. Two full DOMDocument parses + tag rewrites per write request. For 50KB MJML, measurable but not catastrophic. Future: stash the FormRequest's compile result on the request and have the service consume it, or scope the binding so within-request resolves share state.
- [x] [Review][Defer] **#8 (LOW, CATEGORIES whitespace)** — `Rule::in(EmailTemplate::CATEGORIES)` is exact-match; if someone later edits the constant to include trailing whitespace the DB default and validator would silently diverge. Add a unit test that asserts no leading/trailing whitespace on any constant entry.
- [x] [Review][Defer] **#9 (MED, list endpoint payload size)** — TemplateResource exposes full `body_html`, `body_mjml`, `body_html_compiled` on every list item. 100 templates × 50KB compiled HTML = 5MB JSON. Add a compact list resource OR a `?fields=` projection when the UI surfaces 5-4's category filter.
- [x] [Review][Defer] **#10 (LOW, explicit deleted_at)** — `paginate()` relies on the SoftDeletes global scope. If a future change removes the trait or adds a `withTrashed()` macro, deleted rows could leak. Adding an explicit `->whereNull('deleted_at')` would make intent inspection-proof.
- [x] [Review][Defer] **#11 (LOW, render() + try/catch duplication)** — `TemplateInUseException::render()` is defined AND the controller has a try/catch that calls `$e->render()`. Either approach works; the duplication means changing `render()` doesn't change behavior on the controller path. Pick one (drop the try/catch and rely on the global handler, OR drop `render()` from the exception).
- [x] [Review][Defer] **#12 (LOW, factory backdoor)** — `EmailTemplateFactory` sets `body_html_compiled` directly via `state(...)`, bypassing the `$fillable` "server-managed-only" guard. Test-only path; only concern is that future tests asserting on compile output could be misled if they reuse `->withMjml()` which sets `body_html_compiled = null`. Document the trap or add a `withMjmlCompiled()` state that runs the real service.

**Dismissed as noise (4):**

- **Pre-existing libxml flag handling** — Adequately handled by Patch #3.
- **#14 (CATEGORIES with OTP entry)** — Not a bug; intentional per story 5-4.
- **Spec-acknowledged "no body sanitization"** — In Scope Decisions.
- **Spec-acknowledged "no real MJML compiler in 5-1"** — In Scope Decisions; documented Node-based replacement plan.
