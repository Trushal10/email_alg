---
story_id: 5-2
epic_id: 5
title: Dynamic Variables in Templates
status: ready-for-dev
created: 2026-05-29
implementation_target: taskflow/
fr_refs: [FR24]
---

# Story 5.2: Dynamic Variables in Templates

**Epic:** 5 — Email Template System
**Phase:** 5 (MVP)

## User Story

As a **user**,
I want **to embed variables like `{{name}}`, `{{email}}`, `{{company}}` in template subjects and bodies, get them detected via an API endpoint, and have them substituted at render time from a recipient lead's columns plus its `custom_fields` JSON plus a system-level variable map**,
so that **the eventual sending engine (story 6-1) ships personalized email without any per-send template editing, and the future template editor UI (5-5) can show the operator exactly which variables a template references**. _(FR24)_

## Acceptance Criteria

1. **New `TemplateVariableDetector`** service at `app/Modules/Templates/Services/TemplateVariableDetector.php`:
   - `detect(EmailTemplate $template): array` — returns a `list<string>` of unique variable names (without braces) found in `subject` + `body_html` + `body_mjml`. Order: insertion (first-seen wins), de-duplicated. Subject is scanned first, then body.
   - Variable token grammar: `{{ name }}` and `{{name}}` and `{{ name }}` all match. Whitespace around the identifier is trimmed. Identifier regex: `[A-Za-z_][A-Za-z0-9_]*` (snake_case with leading letter/underscore; permits `{{first_name}}`, `{{customer_id}}`).
   - Invalid token shapes are silently ignored (not errors): `{{ 1abc }}`, `{{ }}`, `{{name }`, `{{ name-with-dash }}`. They simply don't appear in the result.
   - When NEITHER body field is set (only subject), the subject is still scanned.
2. **New `TemplateRenderer`** service at `app/Modules/Templates/Services/TemplateRenderer.php`:
   - `render(EmailTemplate $template, array $context, ?string $fallback = null): array` — returns:
     ```php
     ['subject' => string, 'body_html_compiled' => ?string]
     ```
     - The same context map is applied to BOTH subject and `body_html_compiled` (the cached rendered HTML from story 5-1, since the sending engine emits this — NOT raw MJML).
     - **Fallback resolution:** when a `{{var}}` is referenced but `$context[$var]` is absent (or `null`), the substitution uses `$fallback` (default `null` → empty string). The fallback is passed through, not interpolated.
     - **HTML safety:** **No** HTML escaping. Lead names containing `<`/`>`/`&` are NOT auto-escaped. Rationale: template authors are trusted (story 5-1 scope decision), and over-escaping at this layer would mangle legitimate HTML in template-defined `{{html_signature}}` system variables. The recipient-side email client handles HTML rendering safely.
     - **Idempotency on missing body_html_compiled:** when the template's `body_html_compiled` is null (a row that's been migrated or otherwise has no compiled cache), the renderer returns null for that field and only substitutes the subject.
3. **New `LeadVariableContextBuilder`** service at `app/Modules/Templates/Services/LeadVariableContextBuilder.php`:
   - `build(Lead $lead): array` — returns a flat `string|null`-valued map of variable names → values:
     - **Standard lead fields** (always present): `name`, `email`, `phone`, `company`. Values from the corresponding columns. A null column value stays null in the context map.
     - **Custom fields**: every key in `$lead->custom_fields` (JSON-cast array from story 2-1) appears as a context entry. Custom fields with non-scalar values are coerced to JSON-encoded strings (defensive — `json_encode($value)` on arrays/objects); a value that's already scalar passes through unchanged. **Name collision rule:** standard fields win over custom fields with the same key. (If `custom_fields = { "name": "Override" }`, the standard `name` column still wins.)
     - **System variables** (always present, from config): keys defined in `config('templates.system_variables')` overlay LAST — they win over both standard and custom (rationale: system variables are operator-controlled and represent platform-level branding/CTAs that should never be overridden by stray lead data). Example: `'system_variables' => ['site_name' => env('APP_NAME', 'TaskFlow'), 'support_email' => env('SUPPORT_EMAIL')]`.
4. **New `config/templates.php`** with:
   ```php
   return [
       'system_variables' => [
           'site_name' => env('APP_NAME', 'TaskFlow'),
           'support_email' => env('SUPPORT_EMAIL', 'support@example.com'),
       ],
       'missing_variable_fallback' => env('TEMPLATE_MISSING_VAR_FALLBACK', ''),
   ];
   ```
   The fallback config is read by the renderer when no explicit fallback is passed; it defaults to empty string. Env-overridable so an operator can set it to e.g. `[missing: site_name]` for debugging.
5. **New endpoint `GET /api/v1/templates/{template}/variables`** routed to a new action-controller `App\Modules\Templates\Controllers\Api\ListTemplateVariablesController` in the existing `templates` route group (auth:sanctum + verified.api, NO admin gate — matches 5-1's authorization model). Response shape:
   ```json
   {
     "data": {
       "variables": ["name", "email", "company"]
     }
   }
   ```
   The list is the output of `TemplateVariableDetector::detect($template)` — body-detected variables, NOT the union with system variables or known-lead-fields. Rationale: the endpoint answers "what does THIS template reference?" not "what could it reference?" Future improvement-later: a separate endpoint `/templates/variables/known` that enumerates the full universe.
6. **`TemplateService` adapter — no changes to story 5-1's CRUD signature.** This story does NOT change `create/update/delete`. The new services are wired into the renderer + the endpoint controller, not into TemplateService. The eventual `SendEmailJob` (story 6-1) will inject `TemplateRenderer` + `LeadVariableContextBuilder` directly.
7. **No model changes.** No new columns on `email_templates` or `leads`. Variables live in body text and are detected by regex; no per-template variable manifest is persisted.
8. **No regression.** `composer test` stays green. New tests under `tests/Feature/Modules/Templates/`. No `phpunit.xml` changes. No new composer packages.
9. **Out-of-scope for 5-2** (defer, do NOT build):
   - **Send-time wiring** — the actual call from `SendEmailJob` to `TemplateRenderer::render` is story 6-1.
   - **Preview endpoint** — `POST /templates/{id}/preview` with sample data is story 5-3.
   - **Custom-variable validation at template-create time** — operator can write `{{any_thing}}`; the detector includes it; the renderer falls back to empty if no value exists. No "you're referencing an unknown variable" 422 at template save.
   - **System-variable admin CRUD UI** — config-file-only for v1; a Phase 10 admin page can manage this.
   - **Per-template variable defaults** — no `{{name|default("Friend")}}` Liquid-style syntax. Single global fallback only.
   - **Conditional logic / loops in templates** — `{{#if}}`, `{{#each}}` etc. Out of scope; Liquid/Handlebars-style logic is a future Phase 9+ concern.
   - **HTML escaping policy switch** — see AC 2 rationale. No `safe`/`raw` filter; no auto-escape.
   - **Variable allow-listing** — operator can reference any variable name; unknown variables fall back to empty silently.

## Scope Decisions

- **Detector is a pure regex scan, no AST.** The `{{var}}` grammar is simple enough that a single PCRE pattern (`/{{\s*([A-Za-z_][A-Za-z0-9_]*)\s*}}/`) catches every case in O(n). Building a proper AST would be over-engineering for a feature that doesn't support nesting, conditionals, or filters.
- **Detector scans `body_html` AND `body_mjml`, NOT `body_html_compiled`.** The compiled cache may have been MJML-tag-rewritten in ways that lose original variable positions; the source-of-truth is the authored body. The variables endpoint reports authored intent, which is what the editor UI (5-5) cares about.
- **Renderer substitutes on `body_html_compiled` (NOT body_html / body_mjml).** The sending engine emits the compiled cache (story 5-1 AC 5 + 6-1's planned dispatcher). Substituting variables on the raw MJML and then recompiling per-send would be expensive and would re-introduce the compile-on-send path 5-1 explicitly avoided. Variables are interpolated after compile, which is correct because `{{name}}` is opaque text to the MJML compiler — it passes through unchanged.
- **Subject is rendered too.** AC text: "{{name}} in body OR subject". The renderer applies the same context to both.
- **Insertion-order de-duplication for `detect()`.** Returning a sorted list would lose the authored order ("Hi {{name}}, your {{order_id}} is ready" → `[name, order_id]` is more meaningful to a UI than alphabetical `[name, order_id]`). Using a `Set`/`array_unique` after `array_values` preserves first-seen order.
- **Missing-variable fallback is global, not per-template.** Per-template defaults would require a UI surface (5-5) and storage (a new column or JSON). MVP: a single configurable global fallback (default empty). Future: per-call fallback wins over config; per-template fallback wins over per-call; if 5-5 adds Liquid-style `{{name|default}}` syntax, it wins over all three.
- **System variables overlay LAST.** Standard lead fields → custom_fields → system_variables. System wins because the platform must be able to enforce `{{support_email}}` consistency across all templates regardless of what an admin pasted into a lead's custom_fields.
- **Custom fields with non-scalar values JSON-encode.** A custom field `{ "addresses": [...] }` becomes the JSON string of the array. Defensible behavior because someone using `{{addresses}}` in a template probably means "render the list as-is in some encoded form"; throwing a TypeError would be worse. Operators who need pretty rendering can pre-flatten the field upstream.
- **No HTML escaping.** Story 5-1 decided template authors are trusted. Escaping `{{name}}` in body_html_compiled would mangle authored angle brackets and break legitimate HTML signatures. Recipient mail clients sanitize on render. **Caveat documented in improvement-later.md:** if shared-team templates with untrusted authors become a thing, this needs revisiting.
- **`config('templates.system_variables')` is a flat associative array.** Nested arrays are intentionally not supported in v1 (would require a path-resolution syntax like `{{company.name}}` which we haven't designed). Operators who need `support.email` use `{{support_email}}` instead.
- **`{{var}}` literal in a `{{var}}` value DOES NOT recursively substitute.** Rationale: single-pass substitution is faster, deterministic, and prevents accidental infinite loops if a lead's `name = "{{name}}"`. Use a `strtr` / `str_replace` pass (no regex iteration), not a recursive resolver.
- **Endpoint is read-only.** `GET` only; no `POST /variables` to define them. System variables come from config; per-template variables come from body text. No separate persistence.
- **No new module folder.** The three services + new controller live inside the existing `app/Modules/Templates/` folder (no `Variables/` subdirectory). Three sibling Service classes + one new Controller — small enough to stay flat.
- **`LeadVariableContextBuilder` lives in Templates module, not Leads.** Rationale: it's the Templates module that consumes Lead data; the builder is the cross-module boundary translator and conceptually belongs on the consumer side (matches the established `MailDriver` pattern where `app/Services/Mail/Drivers/` reads `SmtpAccount` data).

## Files to Add / Modify

```
taskflow/
├── app/Modules/Templates/Services/
│   ├── TemplateVariableDetector.php                                    # ADD
│   ├── TemplateRenderer.php                                            # ADD
│   └── LeadVariableContextBuilder.php                                  # ADD
├── app/Modules/Templates/Controllers/Api/
│   └── ListTemplateVariablesController.php                             # ADD
├── config/
│   └── templates.php                                                   # ADD
├── routes/
│   └── api.php                                                         # MODIFY: add GET /templates/{template}/variables
└── tests/Feature/Modules/Templates/
    ├── TemplateVariableDetectorTest.php                                # ADD (~7 tests)
    ├── TemplateRendererTest.php                                        # ADD (~8 tests)
    ├── LeadVariableContextBuilderTest.php                              # ADD (~5 tests)
    └── ListTemplateVariablesEndpointTest.php                           # ADD (~4 tests)
```

No new composer packages. No new npm packages. No new model columns. No new bindings (services are constructor-injected directly; no contract layer needed for v1).

## Tasks / Subtasks

- [ ] **Task 1: Config** (AC: 4)
  - [ ] Create `config/templates.php` with `system_variables` and `missing_variable_fallback` keys. Default `system_variables` covers `site_name` and `support_email`.

- [ ] **Task 2: `TemplateVariableDetector`** (AC: 1)
  - [ ] Class with single public method `detect(EmailTemplate $template): array`.
  - [ ] Use `preg_match_all('/\{\{\s*([A-Za-z_][A-Za-z0-9_]*)\s*\}\}/', $haystack, $matches)`.
  - [ ] Scan order: subject → body_html → body_mjml (each only if non-null). Track seen names in an `array_flip`-backed set for O(1) dedup while preserving insertion order via an output `list<string>`.

- [ ] **Task 3: `TemplateRenderer`** (AC: 2)
  - [ ] Constructor signature: `public function __construct(?string $fallbackOverride = null)`. Reads `config('templates.missing_variable_fallback', '')` when no override.
  - [ ] `render(EmailTemplate $template, array $context, ?string $fallback = null): array` — returns the two-key array. Per-call `$fallback` argument wins over constructor override wins over config.
  - [ ] Substitution helper `private function substitute(?string $source, array $context, string $fallback): ?string`:
    - If `$source === null` → return null.
    - Use `preg_replace_callback` with the same regex as the detector. For each match, look up `$context[$varName]`:
      - If `array_key_exists($varName, $context) && $context[$varName] !== null` → cast to string (`(string) $value`).
      - Else → return `$fallback`.
    - The callback returns the resolved string; `preg_replace_callback` emits the final rendered text.

- [ ] **Task 4: `LeadVariableContextBuilder`** (AC: 3)
  - [ ] Constructor signature: takes no arguments (reads config inline).
  - [ ] `build(Lead $lead): array` returns the merged map.
  - [ ] Layering order (later overlays earlier on key collision): standard → custom → system.
  - [ ] Standard fields: `['name' => $lead->name, 'email' => $lead->email, 'phone' => $lead->phone, 'company' => $lead->company]`. Null values stay null (the renderer's fallback handles them).
  - [ ] Custom fields: iterate `$lead->custom_fields ?? []`. For each `[$key, $value]`, store either `$value` (when scalar) or `json_encode($value, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES)` otherwise.
  - [ ] System variables: `config('templates.system_variables', [])` overlays last.

- [ ] **Task 5: `ListTemplateVariablesController`** (AC: 5)
  - [ ] Single `__invoke(EmailTemplate $template, TemplateVariableDetector $detector): JsonResponse`.
  - [ ] Returns `['data' => ['variables' => $detector->detect($template)]]`.
  - [ ] HTTP status 200.

- [ ] **Task 6: Route** (AC: 5)
  - [ ] In `routes/api.php`, inside the existing `Route::middleware(['auth:sanctum', 'verified.api'])->prefix('templates')->group(...)`, add:
    ```php
    Route::get('{template}/variables', ListTemplateVariablesController::class)
        ->name('api.templates.variables.list');
    ```
  - [ ] **Order matters:** add BEFORE the `{template}` show route in the group so Laravel doesn't match `variables` as a `{template}` id. Re-read `routes/api.php` to confirm placement.

- [ ] **Task 7: `TemplateVariableDetectorTest`** (AC: 1)
  - [ ] `test_detects_variables_in_subject` — subject `"Welcome {{name}}"`, body null → returns `['name']`.
  - [ ] `test_detects_variables_in_body_html` — body_html `'<p>Hi {{first_name}}, your code is {{otp}}</p>'` → returns `['first_name', 'otp']`.
  - [ ] `test_detects_variables_in_body_mjml` — body_mjml `'<mjml>...{{company}}...</mjml>'` → returns `['company']`.
  - [ ] `test_dedupes_across_subject_and_body` — subject + body both have `{{name}}` → returns `['name']` once, preserving subject-first order.
  - [ ] `test_handles_whitespace_inside_braces` — `'{{ name }}'`, `'{{name}}'`, `'{{  name  }}'` all detected as `name`.
  - [ ] `test_ignores_malformed_tokens` — `'{{1abc}}'`, `'{{ }}'`, `'{{name }'`, `'{{name-with-dash}}'` → all silently skipped.
  - [ ] `test_returns_empty_when_no_variables` — pure literal subject + body → returns `[]`.

- [ ] **Task 8: `TemplateRendererTest`** (AC: 2)
  - [ ] `test_renders_subject_with_simple_variable`.
  - [ ] `test_renders_body_html_compiled_with_simple_variable`.
  - [ ] `test_returns_null_body_when_template_has_no_compiled_body`.
  - [ ] `test_missing_variable_uses_default_empty_fallback`.
  - [ ] `test_missing_variable_uses_per_call_fallback_when_provided`.
  - [ ] `test_per_call_fallback_wins_over_config` — set `config(['templates.missing_variable_fallback' => '__MISSING__'])`, pass per-call fallback `''`, assert empty wins.
  - [ ] `test_null_context_value_uses_fallback` — context `['name' => null]` triggers fallback.
  - [ ] `test_single_pass_substitution_does_not_recursively_interpolate` — context `['name' => '{{secret}}', 'secret' => 'leaked']`, template `'{{name}}'` → renders to literal `{{secret}}`, NOT `leaked`.

- [ ] **Task 9: `LeadVariableContextBuilderTest`** (AC: 3)
  - [ ] `test_includes_standard_lead_fields` — Lead with name/email/phone/company → context map has those keys.
  - [ ] `test_includes_custom_fields_below_standard_precedence` — Lead with `custom_fields = ['name' => 'Override']`, the resolved `name` is the column's `name`, not the override.
  - [ ] `test_json_encodes_non_scalar_custom_field_values` — `custom_fields = ['addresses' => ['a', 'b']]` → context['addresses'] is the JSON string `'["a","b"]'`.
  - [ ] `test_system_variables_overlay_last` — config has `'site_name' => 'TaskFlow'`, custom_fields has `'site_name' => 'Pwned'` → context['site_name'] is `'TaskFlow'`.
  - [ ] `test_null_lead_field_passes_through_as_null` — Lead with `phone = null` → context['phone'] === null.

- [ ] **Task 10: `ListTemplateVariablesEndpointTest`** (AC: 5)
  - [ ] `test_returns_detected_variables_for_template`.
  - [ ] `test_returns_empty_array_when_template_has_no_variables`.
  - [ ] `test_returns_404_for_missing_template`.
  - [ ] `test_guest_is_unauthorized`.

- [ ] **Task 11: Verify build + tests** (AC: 8)
  - [ ] `php artisan config:clear && php artisan test --filter='TemplateVariable|TemplateRenderer|LeadVariableContext|ListTemplateVariables'` → green.
  - [ ] `php artisan test` → full suite green (391 baseline + ~24 new).
  - [ ] `npm run build` → clean.

## Dev Notes

### Existing State

- **`App\Modules\Templates\Models\EmailTemplate`** ([taskflow/app/Modules/Templates/Models/EmailTemplate.php](taskflow/app/Modules/Templates/Models/EmailTemplate.php)) — already has `subject`, `body_html`, `body_mjml`, `body_html_compiled`. All readable as model attributes. No model changes in 5-2.
- **`App\Models\Lead`** ([taskflow/app/Models/Lead.php](taskflow/app/Models/Lead.php)) — `$fillable` has `name, email, phone, company, source, status, custom_fields, created_by`. `$casts` has `'custom_fields' => 'array'`. **These are the standard variable inputs.**
- **`App\Modules\Templates\Services\TemplateService`** — the 5-1 service. NOT modified in 5-2; the new services are siblings.
- **`routes/api.php`** has the templates route group from 5-1. The new `/variables` route goes INSIDE that group.
- **`config/`** — no existing `templates.php`. Add one.
- **`AppServiceProvider::register()`** — no new bindings needed in 5-2. The three new services are constructor-injectable directly; no contract layer.
- **`phpunit.xml`** — `CACHE_STORE=array`; no cache state in 5-2.

### Architecture Compliance

- [PRD §FR24](_bmad-output/planning-artifacts/prd.md) — "The system shall support dynamic variables in templates ... plus configurable custom variables." ✅
- [CLAUDE.md](CLAUDE.md) — services live in `app/Modules/Templates/Services/`. ✅
- CLAUDE.md "No business logic in controllers" — `ListTemplateVariablesController` is a 3-line delegate to the detector. ✅
- CLAUDE.md "Queue all long-running work" — regex scan + array merge are sub-ms. No queue needed. ✅
- CLAUDE.md no monolithic files — all three new service files are under 100 lines. ✅

### Library / Version Pins

- `php: ^8.2`:
  - `preg_match_all` and `preg_replace_callback` — PCRE2 regex; thread-safe; sub-ms for typical template sizes.
  - `json_encode($value, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES)` — keeps strings readable for human-targeted rendering.
- `laravel/framework: ^12.0`:
  - `Illuminate\Support\Facades\Route` (already imported).
  - `Illuminate\Http\JsonResponse`.
- No new packages.

### File-Specific Guidance

**`TemplateVariableDetector::detect` (sketch):**

```php
public function detect(EmailTemplate $template): array
{
    $seen = [];
    $output = [];

    $sources = array_filter([
        $template->subject,
        $template->body_html,
        $template->body_mjml,
    ], static fn ($s) => is_string($s) && $s !== '');

    foreach ($sources as $source) {
        if (preg_match_all('/\{\{\s*([A-Za-z_][A-Za-z0-9_]*)\s*\}\}/', $source, $matches)) {
            foreach ($matches[1] as $name) {
                if (! isset($seen[$name])) {
                    $seen[$name] = true;
                    $output[] = $name;
                }
            }
        }
    }

    return $output;
}
```

**`TemplateRenderer::substitute` (sketch):**

```php
private function substitute(?string $source, array $context, string $fallback): ?string
{
    if ($source === null) {
        return null;
    }

    return preg_replace_callback(
        '/\{\{\s*([A-Za-z_][A-Za-z0-9_]*)\s*\}\}/',
        static function (array $m) use ($context, $fallback): string {
            $name = $m[1];
            if (array_key_exists($name, $context) && $context[$name] !== null) {
                return (string) $context[$name];
            }
            return $fallback;
        },
        $source,
    );
}
```

**`TemplateRenderer::render`:**

```php
public function render(EmailTemplate $template, array $context, ?string $fallback = null): array
{
    $resolvedFallback = $fallback
        ?? $this->fallbackOverride
        ?? (string) config('templates.missing_variable_fallback', '');

    return [
        'subject' => (string) $this->substitute($template->subject, $context, $resolvedFallback),
        'body_html_compiled' => $this->substitute($template->body_html_compiled, $context, $resolvedFallback),
    ];
}
```

**`LeadVariableContextBuilder::build`:**

```php
public function build(Lead $lead): array
{
    $standard = [
        'name' => $lead->name,
        'email' => $lead->email,
        'phone' => $lead->phone,
        'company' => $lead->company,
    ];

    $custom = [];
    foreach (($lead->custom_fields ?? []) as $key => $value) {
        $custom[(string) $key] = is_scalar($value) || $value === null
            ? $value
            : json_encode($value, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
    }

    $system = (array) config('templates.system_variables', []);

    // Layering order: standard → custom → system (later overlays earlier).
    return array_merge($custom, $standard, $system);
}
```

Note the `array_merge` order: `$custom` is the LOWEST-priority layer, so it's first; `$standard` overlays it; `$system` overlays both. The result matches the AC 3 spec ("Standard fields win over custom; system wins over both").

**Route addition (placement matters):**

```php
Route::middleware(['auth:sanctum', 'verified.api'])->prefix('templates')->group(function () {
    Route::get('/', ListTemplatesController::class)->name('api.templates.list');
    Route::post('/', CreateTemplateController::class)->name('api.templates.create');

    // 5-2: must come BEFORE the {template} show route so the literal segment matches.
    Route::get('{template}/variables', ListTemplateVariablesController::class)
        ->name('api.templates.variables.list');

    Route::get('{template}', ShowTemplateController::class)->name('api.templates.show');
    Route::patch('{template}', UpdateTemplateController::class)->name('api.templates.update');
    Route::delete('{template}', DeleteTemplateController::class)->name('api.templates.delete');
});
```

### Anti-Patterns to Avoid

- ❌ Do NOT add a `VariableDetector` interface in 5-2. One concrete impl, no container binding needed.
- ❌ Do NOT add HTML escaping to the renderer. Story 5-1 decided trust-the-author. Changing the policy is a separate conversation.
- ❌ Do NOT substitute variables on `body_html` or `body_mjml`. The sending engine uses `body_html_compiled`; that's what the renderer touches.
- ❌ Do NOT iterate substitution to handle `{{name}}` resolving to another `{{var}}`. Single-pass only; explicit recursion-prevention test in Task 8.
- ❌ Do NOT register the route AFTER the `{template}` show route — Laravel resolves left-to-right within a group and would match `variables` as a template id, returning 404.
- ❌ Do NOT add a `{{name|default("Friend")}}` Liquid filter syntax. Single global fallback only.
- ❌ Do NOT throw on missing variables. Fallback handles them.
- ❌ Do NOT cache the detector's output on the model. Cheap enough to recompute; caching introduces invalidation overhead.
- ❌ Do NOT wire `TemplateRenderer` into a send job in 5-2. Story 6-1 does that.
- ❌ Do NOT extend `TemplateService` with renderer logic. Separate service, separate concerns.
- ❌ Do NOT include the `{template}` route param in the variables endpoint URL as a query string. Path param, RESTful.
- ❌ Do NOT use `Str::contains` or `str_replace` for detection — those don't extract names. Regex is the right tool.
- ❌ Do NOT add a `POST /templates/{id}/variables` to "define" variables. Variables come from the body text + system config; there's no per-template variable manifest to persist.

### Previous Story Intelligence (5-1)

- **5-1's `EmailTemplate` model** is the input to detector and renderer. Subject, body_html, body_mjml, body_html_compiled are all addressable as properties. No new fillable changes.
- **5-1's route structure** uses explicit action-controllers (not `apiResource`). 5-2 adds one more controller in the same module-local `Controllers/Api/` folder.
- **5-1's auth model** for the route group: `auth:sanctum + verified.api`, NO admin gate. 5-2 inherits the same — staff users see the variables endpoint.
- **5-1's NaiveMjmlCompiler** passes `{{name}}` through unchanged (the DOM-level rewrite touches mj-* tags only). Verified by 5-1's `test_compiles_minimal_valid_mjml` which uses `{{name}}` in the input and asserts it appears in the output.
- **5-1's `body_html_compiled` field** is the substitution target. Both HTML-mode (passthrough copy of body_html) and MJML-mode (compiled output) work the same way at render time.

### Test Strategy

- **Detector tests** are pure unit tests against `EmailTemplate` instances — use `EmailTemplate::factory()->create([...])` or directly `new EmailTemplate(...)` (no DB needed for some tests; others use the factory for convenience).
- **Renderer tests** use `EmailTemplate::factory()->create(...)` and a context array literal. No HTTP layer.
- **Context builder tests** use `Lead::factory()->create(...)`. Some tests need a fresh Lead with specific `custom_fields` — set via `state(...)` or direct attribute write before save.
- **Endpoint test** follows the 5-1 CRUD test pattern: Sanctum acting as a verified staff user, GET `/api/v1/templates/{id}/variables`, assert JSON shape.
- **System-variables tests** swap `config(['templates.system_variables' => [...]])` inside the test and call `app()->forgetInstance(LeadVariableContextBuilder::class)` if the service is bound (currently it's not — every test resolves a fresh one via `app()->make(...)` so no need).
- **Recursion-prevention test** is the highest-value safety test: explicit input `{{name}}` with `context['name'] = '{{secret}}'`, assert output contains literal `{{secret}}` (NOT resolved to `'leaked'`). Defends against a regression that adds an unintended re-substitution loop.

### References

- [Source: _bmad-output/planning-artifacts/epics.md#L701-L720](_bmad-output/planning-artifacts/epics.md) — Story 5.2 ACs.
- [Source: _bmad-output/planning-artifacts/prd.md#L325](_bmad-output/planning-artifacts/prd.md) — FR24 dynamic variables requirement.
- [Source: _bmad-output/implementation-artifacts/saas-project/5-1-template-crud-html-and-mjml.md](_bmad-output/implementation-artifacts/saas-project/5-1-template-crud-html-and-mjml.md) — body_html_compiled persistence + NaiveMjmlCompiler passing `{{var}}` through unchanged.
- [Source: taskflow/app/Modules/Templates/Models/EmailTemplate.php](taskflow/app/Modules/Templates/Models/EmailTemplate.php) — model under inspection.
- [Source: taskflow/app/Models/Lead.php](taskflow/app/Models/Lead.php) — lead fields source.
- [Source: taskflow/routes/api.php](taskflow/routes/api.php) — templates route group from 5-1.
- [Source: CLAUDE.md](CLAUDE.md) — folder conventions.

## Verification Checklist

- [ ] `config/templates.php` exists with `system_variables` and `missing_variable_fallback`.
- [ ] `TemplateVariableDetector::detect()` returns insertion-ordered, deduplicated `list<string>`.
- [ ] `TemplateRenderer::render()` returns `['subject' => string, 'body_html_compiled' => ?string]`.
- [ ] Fallback precedence: per-call > constructor > config.
- [ ] `LeadVariableContextBuilder::build()` layers standard → custom → system.
- [ ] `GET /api/v1/templates/{template}/variables` returns the detected variables; route placed BEFORE the show route.
- [ ] Recursion-prevention test passes (single-pass substitution).
- [ ] Detector + Renderer + Builder + Endpoint tests (~24 new total).
- [ ] `composer test` → all green (391 baseline + ~24 new).
- [ ] `npm run build` → clean.
- [ ] No commits or push.

## Dev Agent Record

### Agent Model Used

_(to be filled by dev)_

### Debug Log References

_(to be filled by dev)_

### Completion Notes List

_(to be filled by dev)_

### File List

_(to be filled by dev)_

### Change Log

_(to be filled by dev)_

### Review Findings

_(to be filled after code-review)_
