# Improvements to Address Later

Log of improvements spotted during implementation but deliberately not implemented now (per loop spec: "If you spot an improvement, log it to `_bmad-output/improvement-later.md`, do not implement it.")

## 2026-05-28 — During Story 1.1

### 1. Laravel version mismatch (12 vs 11)

- Alpha (taskflow/) ships Laravel **12**.
- Architecture and PRD specify Laravel **11**.
- Decision: keep Laravel 12 since it's the current alpha; update [architecture.md §2 Starter Template](_bmad-output/planning-artifacts/architecture.md) and [prd.md Tech Stack references](_bmad-output/planning-artifacts/prd.md) to "Laravel 11+ (12 in production)" or similar.

### 2. Frontend root: `src/` vs `resources/js/`

- Architecture.md §5 specifies frontend tree starting at `src/`.
- Laravel convention (and the alpha) uses `resources/js/`.
- Decision: use `resources/js/` for Laravel-monolith compatibility. Update architecture.md §5 to reference `resources/js/{components,pages,layouts,stores,router,services,composables}` instead of `src/`.

### 3. Alpine.js vs Vue 3 SPA migration

- Architecture mandates Vue 3 SPA.
- Alpha uses Blade + Alpine.js for existing auth/dashboard/profile views.
- Decision: Vue 3 infrastructure installed in 1.1 alongside Alpine. Existing Blade views remain Blade+Alpine until they're touched by a subsequent story. New UI work (e.g., 2.8 Lead List UI) ships as Vue 3 SPA mounted into a Blade host page.
- Long-term: full migration of Breeze auth/profile/dashboard views to Vue 3 SPA — schedule as a dedicated refactor story after Epic 2.

### 4. Implementation_target field convention

- Sprint-status.yaml gained an `implementation_target: taskflow/` comment to disambiguate where code lives vs. where stories track.
- BMAD skills don't natively know about this. If we ever invoke `/bmad-create-story` or `/bmad-dev-story` for later stories, they'll look at `{implementation_artifacts}` by default. Consider customizing those skills' `customize.toml` files to read `implementation_target` from sprint-status.

## 2026-05-28 — During Story 2.6

### 6. CSV import — user-configurable column mapping (FR14)

- Story 2.6 AC says "column mapping" — v1 ships fixed CSV header names matching Lead fillable columns.
- Future: UI that lets the user map CSV columns → Lead fields before kicking off the import. Probably a wizard step on the import upload page.

### 7. In-app notification on import completion (FR14)

- Story 2.6 AC says "in-app notification with summary counts" on import completion.
- v1 stores the summary in the `lead_imports` row; UI polls `GET .../imports/{id}`. A real notification system arrives in Phase 10 (Analytics + activity feed).

### 8. CSV import — choice of DB-side dedup strategy

- v1 uses `create_anyway` against existing DB rows, mirroring "bulk load these contacts" semantics.
- Some users probably want `merge` (update existing) or `skip` (don't touch existing) for CSV imports too.
- Add `?on_existing_lead=merge|skip|create_anyway` query param to `POST /api/v1/leads/import` once the UX confirms it's needed.

## 2026-05-28 — During Story 2.5

### 5. Configurable duplicate-detection key (FR11)

- Story 2.5 AC says: "detects duplicate leads on creation by email (**configurable to phone**)".
- v1 ships email-only. Adding phone-based detection means:
  - Tenant/system config: `dedup_keys = ['email']` (default) or `['email', 'phone']`
  - LeadService::create iterates configured keys, returning the first match
  - When multiple keys are configured, define precedence (email wins on tie)
- Likely belongs to a small admin settings module (not yet built). Could ship alongside Phase 7 (Integration Engine) or a dedicated config epic.

## Deferred from: code review of story-3.1-redis-horizon-configuration (2026-05-29)

### Job dispatch audit — find calls without explicit `onQueue()`

- The `redis` queue connection's `queue` is now an array; jobs dispatched without `onQueue()` implicitly land on the first element (`emailQueue`).
- `emailQueue` is sized for transactional/OTP throughput; a noisy job that forgets `onQueue()` could starve OTP delivery.
- Action: grep the codebase for `dispatch(`, `Bus::dispatch(`, `Queue::push(` without a matching `->onQueue(` / queue-name argument and ensure every dispatch targets a named queue.
- Note: existing dispatch sites today are auth-related (verification email, password reset) and the test queue is `sync`, so no immediate production risk.

### Validate `HORIZON_*_MAX_PROCESSES` env values at boot

- `(int) env('HORIZON_EMAIL_MAX_PROCESSES', 10)` silently coerces `"abc"` → 0, `-3` → `-3`, `0` → 0.
- With `minProcesses => 1` and `maxProcesses <= 0`, Horizon's autoscaler can stall.
- Action: add a boot-time check (e.g., in `HorizonServiceProvider::boot()` or a config validator) that asserts each `HORIZON_*_MAX_PROCESSES` ≥ 1 and throws a configuration error early.

### Make `HorizonAccessTest` honour `HORIZON_PATH`

- Tests in `tests/Feature/Web/HorizonAccessTest.php` hardcode `/horizon`.
- If a deployment sets `HORIZON_PATH=ops/horizon` in `.env` (and `phpunit.xml` doesn't override), the tests target a 404.
- Action: replace hardcoded URL with `'/' . config('horizon.path')` or `route('horizon.index')`.

### Validate `REDIS_QUEUE` entries against the configured supervisors at boot

- A queue name in `REDIS_QUEUE` that isn't bound to any Horizon supervisor is a silent black hole — no worker drains it, no `waits` key alerts on it, NFR3 is silently violated.
- Action: at boot (or via `php artisan horizon:status` check) compare the set of `config('queue.connections.redis.queue')` names against the supervisor queue bindings and warn / error on mismatches.

## Deferred from: code review of story-3.2-retry-policy-and-failed-jobs (2026-05-29)

### Rate-limit + audit-log the failed-job retry endpoint

- `POST /api/v1/admin/failed-jobs/{id}/retry` is a destructive admin action that re-enqueues a serialized payload.
- No throttle middleware, no audit-log row.
- Action: add `throttle:60,1` (or similar) to the route, and add an `AuditLog` entry capturing `{user_id, action: 'failed-job.retry', entity: 'failed_jobs', entity_id, ip}` mirroring the pattern from Pipeline updates.

### Log a warning when `RecordFailedJobClass` listener affects 0 rows

- If the failed_jobs row was removed (e.g. concurrent `queue:prune-failed` or `retry`) between the row insert and the listener firing, the `update()` silently affects 0 rows and `job_class` stays null.
- Action: capture the affected-row count and `Log::warning(...)` when it's 0, with the uuid and resolved name. Low-frequency event; useful for forensics.

### Retry-audit history with proper 409 semantics

- Story 3.2 AC5 originally promised a 409 "already retried" branch. Implementation (per Scope Decision) deletes the row after successful re-dispatch, so the 409 branch is unreachable. AC was amended to match the implementation.
- If/when Phase 10 dashboard needs a retry-audit trail, add `retried_at` (nullable timestamp) + `retried_by_user_id` on `failed_jobs`, change the retry service to set those instead of deleting, exclude rows with `retried_at IS NOT NULL` from the default list (or expose a `?show_retried=1` toggle), and return 409 when the row exists with non-null `retried_at`.

### Document `CACHE_STORE` requirement for `onOneServer()` schedule

- `bootstrap/app.php`'s `withSchedule(...)->onOneServer()` requires a lockable cache store (redis / database / memcached / dynamodb). The `file` driver does not support atomic locks and will throw at schedule run time.
- Action: include this in story 3.3's deploy notes; consider failing fast at boot if `CACHE_STORE` is `file`.

### Clarify `to` without `from` filter semantics

- `ListFailedJobsRequest` allows `?to=2026-05-29` with no `from`, producing a one-sided `<= 'to'` filter (the `after_or_equal:from` rule is skipped when `from` is absent).
- This may match operator intent ("everything before X") or be surprising. Spec is ambiguous.
- Action: decide intent, then either require both filters together (`required_with:from` / `required_with:to`) or document the one-sided behaviour in API docs.

## Deferred from: code review of story-3.3-scheduled-jobs-via-laravel-scheduler (2026-05-29)

### Surface cache-backend failures from `scheduler:heartbeat`

- `Cache::put('scheduler:heartbeat', ..., 600)` in `RecordSchedulerHeartbeatCommand::handle()` ignores the return value. On a `null` cache driver, a misconfigured Redis, or a backend in failsafe mode, the write returns `false` but the command still returns `SUCCESS`. Operators watching the artisan exit code via Supervisor / wrappers can't tell.
- Action: capture `Cache::put(...)`'s return, log a warning if `false`, and return `self::FAILURE` so non-zero exit propagates to Supervisor's restart logic.

### Extract `scheduler:heartbeat` cache key into a class constant

- `'scheduler:heartbeat'` is a magic string used in both `RecordSchedulerHeartbeatCommand::handle()` and the unit test, and will be re-typed by the eventual Phase 10 health endpoint and any external monitor.
- Action: define `RecordSchedulerHeartbeatCommand::CACHE_KEY = 'scheduler:heartbeat'`, update both call sites, and reference the constant in story 3-5's metrics endpoint.

### Document the multi-server-skew limitation when adding per-server liveness

- The current `scheduler:heartbeat` writes one shared cache key. Multi-server deploys race-overwrite each minute — operators see the latest writer's timestamp, not per-server liveness.
- Per the Scope Decision this is intentional (heartbeats are idempotent and "is the scheduler alive *somewhere*" is the useful signal). But when the Phase 10 dashboard adds per-server visibility, switch to per-host cache keys (e.g. `scheduler:heartbeat:<hostname>`) or call `->onOneServer()` (requires lockable cache store) to elect a single writer.

## Deferred from: code review of story-3.4-per-queue-concurrency-and-priority (2026-05-29)

### Boot-time validation for HORIZON_*_MAX_PROCESSES env vars

- `(int) env('HORIZON_EMAIL_MAX_PROCESSES')` and `(int) env('HORIZON_GENERAL_MAX_PROCESSES')` silently coerce non-numeric / negative / zero to 0. Same risk previously logged for 3-1's per-queue vars; applies again to 3-4's consolidated vars.
- Action: validate both at boot in `HorizonServiceProvider::boot()` — throw a clear config error if either is `< 1`.

### Tune `redis:leadQueue` waits threshold for priority-induced waits

- `leadQueue` is intentionally the lowest-priority queue in `general-supervisor`. Sustained `automationQueue`/`syncQueue` load will push `leadQueue` wait beyond 60s as a designed-in trade-off.
- The 60s `waits` alarm (from 3-1) will fire spuriously in those conditions.
- Action: either raise `redis:leadQueue` threshold (e.g. 300s) or document the expected priority-induced wait so operators don't chase ghost alerts.

### Document `automationQueue` reservation until Epic 8

- `general-supervisor` binds `automationQueue` as priority 1, but no producer or consumer ships until Epic 8 (automations, post-MVP).
- Action: add a comment in `config/horizon.php` noting this is reserved for Epic 8 and that `syncQueue` is effectively the highest-priority general queue until then.

### Bind `default` queue for third-party packages

- Neither supervisor lists `default`. A third-party package that dispatches via `->onQueue('default')` (a few do) would land on a queue with no consumer.
- Plain `dispatch(new Job)` is still safe because `REDIS_QUEUE`'s first element (`emailQueue`) is Laravel's implicit default for the connection.
- Action: append `'default'` as the last element of `general-supervisor.queue` (priority 5) and update `HorizonSupervisorPriorityTest`.

### Align `tries` between supervisor config and existing alpha jobs

- `email-supervisor` (and `general-supervisor`) declare `tries => 1` (Horizon scaffold default).
- Existing alpha jobs (`SendEmailVerificationJob`, etc.) declare `public int $tries = 5;` as a job property. Job-level wins per Laravel semantics, so the supervisor `tries=1` is silently overridden.
- Action: either set supervisor `tries` to match the alpha standard (5) or drop the supervisor-level `tries` to reduce config noise.

## Deferred from: code review of story-3.5-queue-health-metrics-for-phase-10-dashboard (2026-05-29)

### Per-queue alert cooldown for non-log notifiers

- `CheckQueueWaitsCommand` currently fires `QueueWaitAlertNotifier::alert(...)` on every five-minute tick that exceeds the 60s threshold. For the default `LogQueueWaitAlertNotifier` (warning lines aggregated downstream) this is fine.
- For Slack / email / Pagerduty notifiers (NFR31) the same pattern produces a paging storm — 12 messages per overrun queue per hour.
- Action: each non-log notifier impl should add a cache-based per-queue cooldown (e.g. `Cache::add("queue-wait-alert:$queue", true, 1800)` for 30-min cooldown). Alternatively add the cooldown in the command and surface a "queue recovered" follow-up alert.

### Composite index on failed_jobs (queue, failed_at)

- `QueueMetricsService::failedSince()` runs `where('queue', ?)->where('failed_at', '>=', ?)->count()` 4 times every 5 minutes (scheduled) plus on every admin API hit.
- The Laravel skeleton's `failed_jobs` migration only indexes `uuid`. Under NFR17's 30-day retention plus heavy failure volume this becomes a sequential scan.
- Action: add a migration with `Schema::table('failed_jobs', fn ($t) => $t->index(['queue', 'failed_at'], 'failed_jobs_queue_failed_at_index'))`.

### Drift detection between `QueueMetricsService::QUEUES` and `config/queue.php`

- `QUEUES = ['emailQueue', 'automationQueue', 'syncQueue', 'leadQueue']` is hardcoded. If `config/queue.php`'s `REDIS_QUEUE` ever adds a fifth queue, the metrics endpoint silently omits it and the wait alarm never fires for it.
- Action: either derive `QUEUES` from `config('queue.connections.redis.queue')`, or add a boot-time assertion that the const matches the connection's queue list.

### Move `THRESHOLD_SECONDS` out of `CheckQueueWaitsCommand`

- `LogQueueWaitAlertNotifier` imports `CheckQueueWaitsCommand` solely for `THRESHOLD_SECONDS`. This is an inverted dependency (notifier knows the command).
- Action: define the threshold on the `QueueWaitAlertNotifier` interface or move to `config/queue-metrics.php`.

### Make threshold env / config driven

- `60.0` is hardcoded as `CheckQueueWaitsCommand::THRESHOLD_SECONDS`. Tuning requires a code change.
- Action: read from `config('queue-metrics.wait_threshold_seconds', 60)` with an env override `QUEUE_METRICS_WAIT_THRESHOLD_SECONDS`.

### Don't hardcode the `'redis'` connection name in `QueueMetricsService::depthFor`

- `$this->queue->connection('redis')->size($queue)` assumes the queue connection is named `redis`. Architecturally locked today, but a future rename would silently degrade `depth` to 0 via the try/catch.
- Action: read the connection name from `config('queue.default')` or accept it as a constructor argument.

## Deferred from: code review of story-4.1-smtp-account-crud (2026-05-29)

### `custom` provider `encryption` JSON-null support

- `CreateSmtpAccountRequest`'s `custom` provider rules accept the string `"null"` for `encryption` but reject JSON `null`. Backwards-typed UX.
- Action: change to `['nullable', Rule::in(['tls', 'ssl'])]` and update the `array:` keys to include `encryption` as optional. Adjust `MailDriver` (story 4.4) to map `null` → no encryption.

### Unique constraint on (provider, from_email)

- Today two distinct `smtp_accounts` rows can share the same `(provider, from_email)`. May be intentional (multi-account warmup/rotation) or a bug.
- Action: confirm with product. If duplicates are not wanted, add `$table->unique(['provider', 'from_email', 'deleted_at'])` migration.

### DB-level enum / CHECK constraint on `provider` and `verification_status`

- Direct DB writes (seeders, migrations, manual rows) can store arbitrary strings.
- Action: add CHECK constraints in a new migration: `provider IN ('ses','sendgrid','mailgun','brevo','custom')` and `verification_status IN ('pending','verified','failed')`.

### SMTP account model events for audit log

- `SmtpAccount` create / update / delete dispatches no domain events. Story 1-6's audit log can't capture credential changes without retrofitting.
- Action: define `SmtpAccountCreated` / `SmtpAccountUpdated` / `SmtpAccountDeleted` events and dispatch from `SmtpAccountService`. Wire the existing AuditLog observer (story 1-6) to subscribe.

### SSRF guard on `custom` provider `host`

- Admins can configure a `custom` SMTP account pointing at `127.0.0.1`, `169.254.169.254` (cloud metadata), or other internal hosts. Even with admin-only access this is defense-in-depth territory.
- Action: best wired in story 4.2 (test-email-send) — validate the resolved IP before the outbound connection, reject private/loopback/link-local CIDR ranges.

### Rate-limit middleware on SMTP CRUD endpoints

- No throttle on `POST /api/v1/smtp-accounts` etc. Admins can brute-create accounts.
- Action: add `throttle:60,1` (or similar) to the route group.

### Sanitize `verification_error` before echoing back

- Providers (SES, SendGrid) sometimes echo the submitted API key or sensitive identifiers in error messages.
- Action: in story 4.2's verification service, strip provider-credential substrings (`api_key` values, `aws_secret_access_key` values) from the captured error text before writing to `verification_error`.

### Idempotent DELETE on already-soft-deleted SMTP accounts

- `DELETE /api/v1/smtp-accounts/{id}` currently returns 404 for an id that is already soft-deleted. Strictly REST, but not idempotent under network-retry semantics.
- Action: bind `{smtpAccount}` with `->withTrashed()` and early-return 204 if `trashed()`.

### Verification of from_email against provider sender identity

- `from_email` is only RFC-validated; providers (SES, SendGrid, Mailgun) require sender-domain or sender-address verification.
- Action: defer to story 4.2 (test email send), which will probe the configured provider and fail-mark the row if the sender isn't verified.

## Deferred from: code review of story-4.2-smtp-test-email-send (2026-05-29)

### Configure SMTP socket timeout in MailerSmtpVerifier

- `EsmtpTransportFactory::create()` uses PHP's `default_socket_timeout` (often 60s) for connection establishment.
- With `BaseJob` `$tries=5` and exponential backoff `[1, 5, 25, 125]`, a black-holed host ties up an `emailQueue` worker for up to ~6 minutes (5 connection waits ≈ 5 × 60s = 300s, plus 156s of backoff).
- Action: pass `?timeout=10` in the DSN query string, or call `$transport->setTimeout(10)` after construction. 10s is a sensible operator-facing default.

### Dispatch dedup / stale-verify race

- Rapid PATCH+PATCH on the same account: Job A enqueues with credential set V1, then PATCH writes V2 + enqueues Job B. With Redis queue (non-deterministic order), Job A may run AGAINST credentials V2 via `find($id)`, mark `verified`, and Job B may then run and mark `failed` — UI flickers, and there's a window where status is incorrect.
- Action: stamp a `verification_dispatched_at` timestamp or a payload-hash `verification_nonce` on the row when dispatching. In the job, re-check before saving: if the row's nonce differs from the constructor-captured nonce, log and abort without writing status.

### Diff-detect identical PATCH credentials

- PATCH with the same `credentials` payload still resets `verification_status` to `pending` + re-dispatches the verification job. Reset is harmless for a successfully verified account but generates noise and unnecessary email.
- Action: compute a hash of the existing decrypted credentials and the new payload's credentials; if equal, skip the status reset and dispatch.

### Fast-fail auth errors vs retrying transport errors

- Today, a credentials-rejected error (SMTP 535) burns all 5 retries (~2.5 min of backoff) before `failed()` finally marks it failed. Real transport errors should retry, but credential rejections should fail terminally on the first attempt.
- Action: in `MailerSmtpVerifier::verify()`, catch `Symfony\Component\Mailer\Exception\TransportException` and inspect the message for SMTP codes 530 / 535 / authentication-style keywords; rewrap those as `SmtpVerificationFailedException` (terminal); let other `TransportException`s propagate for retry.

## Deferred from: dev of story-4.4-maildriver-interface-and-provider-drivers (2026-05-29)

### Pin `SesDriver::deriveSmtpPassword` to AWS's published test vector

- `SesDriver::deriveSmtpPassword()` implements AWS's documented SES SMTP password derivation from an IAM secret access key + region. The current unit tests verify determinism + sensitivity to inputs, but NOT correctness against AWS's published test vector. A future iteration should add an integration test that pins the algorithm to a known (IAM-secret, region) → (SMTP-password) pair from AWS docs, so a refactor can't silently break the derivation.
- Action: add `test_derive_smtp_password_matches_aws_test_vector` using the canonical example from `https://docs.aws.amazon.com/ses/latest/dg/smtp-credentials.html`.

### Thread `timeout` parameter through `BuildsSmtpTransport` trait

- Story 4-2 review log already flagged "Configure SMTP socket timeout in MailerSmtpVerifier" (default_socket_timeout ~60s ties up a worker for ~6 min on a black-holed host with 5 retries).
- Story 4-4 extracted the transport-build code into the shared `BuildsSmtpTransport` trait but did NOT add the timeout parameter, because (a) it changes the trait method signature, (b) the existing 4-2 deferred fix deserves its own focused PR rather than getting bundled into 4-4's already-large scope.
- Action: still open from 4-2 review — apply when timing of the fix-up tick is convenient. The trait's `buildSmtpDsn` would accept an optional `?int $timeoutSeconds = 30` parameter, threaded into the Symfony `Dsn` options array.

### `SesDriver` could implement SES v2 SendEmail HTTP API once `aws/aws-sdk-php` is acceptable

- The current SesDriver routes mail via SES SMTP (port 587), driven by SMTP password derivation from IAM creds.
- A more modern path is the SES v2 SendEmail HTTP API with AWS Sigv4 — better error reporting (typed responses), supports reputation metrics, no SMTP password derivation gymnastics.
- Blocker: the SES v2 path requires either adding `aws/aws-sdk-php` (out-of-scope per 4-4's no-new-packages decision) or implementing AWS Sigv4 + SES v2 request signing manually (~100 lines, non-trivial).
- Action: revisit when the project is ready to add `aws/aws-sdk-php` as a dep — probably aligned with Phase 10's analytics dashboard (which may also benefit from CloudWatch metrics querying via the same SDK).

### `MailDriverFactory` resolution caches once via container — driver bound as singleton may surprise

- The factory does `app($class)->forAccount($account)` — `app()` resolves through Laravel's container. By default Laravel returns a new instance per call for non-singletons. We don't bind the drivers as singletons today, so each `MailDriverFactory::make()` call gets a fresh driver instance, which then `forAccount()` clones again.
- That's two object allocations per make() call. Not expensive today (drivers are small), but worth a glance at the per-send hot path once Story 6-1's queue worker is sending at thousand-per-second throughput.
- Action: optionally bind drivers as `app->singleton(...)` in a service provider so `make()` only clones once. Profile first to confirm it matters.

### Stub `handleWebhook` lacks observability hooks pending story 6-4 (also see code-review deferral)

- Every driver's `handleWebhook()` returns `WebhookEvent::unknown(...)` until 6-4 lights up the parsers. There's no log or metric capturing "we received a webhook we couldn't yet parse" — if 6-4 ships and a driver's parser is incomplete, the silent fallback to `unknown` looks indistinguishable from "no events ever".
- Action: when 6-4 implements real parsers, add a `Log::warning('Unparsed webhook payload', [...])` to the `WebhookEvent::unknown(...)` fallback path so operators can spot drift.

## Deferred from: code review of story-4.5-per-smtp-sending-limits (2026-05-29)

### Cache eviction silently doubles sending rate within a window

- `SendingLimitsService` relies on `Cache::add` + `Cache::increment` against a bucket key tied to the wall-clock hour/day. If Redis/memcached evicts the key mid-window under memory pressure, the next `recordSend` re-creates the bucket from 0 — an account that already hit its limit gets a fresh budget within the same window.
- Action: pin the bucket key to a Redis instance with `maxmemory-policy=noeviction` for the limits keyspace. OR maintain an authoritative counter in `smtp_accounts.sends_this_hour` / `sends_today` columns, updated transactionally with the cache, and reconcile on cache miss.

### Multi-worker clock skew can split reads/writes across buckets

- `hourlyKey` and `dailyKey` use each worker's local `now()->utc()` clock. Two workers with ±2s skew straddling the hour boundary will write to / read from different bucket keys for the same logical hour.
- Action: enforce strict NTP sync via deployment runbook; alternatively, derive the bucket from a single canonical time source (e.g. Redis `TIME` command).

### `unsignedInteger` validates only at API; DB-direct writes can poison counters

- Validation enforces `min:1` / `max:1M` on `daily_limit` and `min:1` / `max:100k` on `hourly_limit`. But a seeder, tinker session, or direct `DB::table()->update()` can store `0` (silently disables the account) or a negative value (wraps to ~4G on MySQL or stays negative on SQLite, both causing `hasCapacity` to misbehave).
- Action: add a CHECK constraint at the DB level — `CHECK (daily_limit IS NULL OR daily_limit BETWEEN 1 AND 1000000)` plus the same for hourly. MySQL 8 + SQLite both support this; the migration adds it conditionally.

### Pre-existing from 4-1: PATCH `credentials: null` wipes encrypted creds

- `SmtpAccountService::update()` has `if (array_key_exists('credentials', $data)) { $account->credentials = $data['credentials']; }` — accepts `null` as a valid value. The `encrypted:array` cast then encrypts `null`. Future reads return `null` for credentials.
- The `UpdateSmtpAccountRequest`'s `sometimes array` rule doesn't enforce non-empty.
- Action: in `SmtpAccountService::update`, require credentials to be a non-empty array; OR strengthen validation: `'credentials' => ['sometimes', 'required', 'array', 'min:1']`. Caught by code review of story-4.5 but the bug is from story 4-1.

### `Cache::add` + `Cache::increment` not atomic on file/array drivers

- The `file` and `array` cache drivers don't provide atomic `add` semantics. Production uses `redis` (which IS atomic), but tests under `CACHE_STORE=array` rely on test isolation rather than driver atomicity. A future test that asserts concurrent send semantics would be racy.
- Action: optional — switch the limits service to use `Redis::eval(...)` with a Lua INCR-with-TTL script for the prod path, falling back to the current pattern for non-Redis drivers. Adds complexity but eliminates the driver-divergence concern.

### PATCH explicit-null clears a limit with no audit trail

- `PATCH /api/v1/smtp-accounts/{id}` with body `{"hourly_limit": null}` clears the cap silently. No event, no log entry, no audit row. A misclick or malformed integration could silently disable rate-limiting on a production account.
- Action: emit an `SmtpAccountLimitsChanged` event from `SmtpAccountService::update` when either limit transitions to/from null; wire to the audit-log observer (story 1-6 / Cross-cutting C.1).

### Reducing limit below current usage instantly freezes account with no warning

- If an account has already sent 800 today and admin patches `daily_limit: 100`, `hasCapacity` immediately returns false until the next reset. No notification to the admin.
- Action: in the update path, compare new limit vs current bucket count and return a soft-warning response field (e.g. `"warnings": ["new hourly_limit is below current bucket count of 800"]`).

### `Cache::increment` returning false: log-and-continue today; could retry

- The 4-5 review patch added defensive logging when `Cache::increment` returns false. Today the code logs and continues — the counter stays at its last successful value.
- A more robust path: retry once, then on second failure fall back to a `database` counter table that's reconciled on cache recovery.

### Counter-truth alerting

- There's no metric exposed that compares the count of `hasCapacity()` `true` returns against `MailDriver::send()` provider rejections for rate-limit reasons. If the cache counter is stale (eviction, skew, race), the divergence between "we said yes" and "provider said no" is the operational signal that someone in the field is being over-sent to.
- Action: when story 6-1 wires the sending engine, emit a per-account `mail.limits.divergence` counter and dashboard it in Phase 10.

## Deferred from: code review of story-4.4-maildriver-interface-and-provider-drivers (2026-05-29)

### Reject unknown `encryption` values instead of silently falling through to `smtp` scheme

- `BuildsSmtpTransport::buildSmtpDsn()`'s `match` statement maps `'ssl'` → `smtps` and EVERYTHING ELSE → `smtp` (including typos like `'startls'`, `'STARTTLS'`, or operator-supplied free text).
- Admin typing `encryption: "ssl-strict"` thinks they're enforcing implicit TLS on port 465 but actually gets STARTTLS-opportunistic SMTP on port 587. No error, no warning.
- Action: change to an explicit allowlist of `['tls', 'ssl', null]`; throw `MailDriverException` for anything else. Same for the `port` cast — reject non-numeric values instead of `(int) "tls" === 0` silent coercion.

### `SendResult::success(null)` is indistinguishable from a real provider that omits a message id

- Drivers that successfully send but the provider's 2xx response lacks a message id (SendGrid 202 with no `X-Message-Id` header, Mailgun 200 with `{"id": null, ...}`) currently return `SendResult::success(null)`. Downstream tracking/dedupe systems get no handle.
- Action: capture a fallback synthetic id (e.g., `"<provider>-<uuid>"`) when the provider's id is absent, so every successful send has a non-null tracking handle.

### `MAILGUN_REGION` / `SES_SMTP_HOST_PATTERN` env not validated against an allowlist

- Both env vars are interpolated into outbound URLs / SMTP host pattern. A typo (`MAILGUN_REGION=us.foo`) silently routes to `api.us.foo.mailgun.net` (NXDOMAIN); a malicious `.env` edit (`SES_SMTP_HOST_PATTERN=email-smtp.{region}.evil.example.com`) would route every SES send to an attacker host with the IAM-derived SMTP password.
- Action: validate at boot — `MAILGUN_REGION` must be in `['us', 'eu']`; `SES_SMTP_HOST_PATTERN` must end in `amazonaws.com` (or a configured suffix allowlist).

### `forAccount` shallow-clone foot-gun if a future stateful property is added

- Today `$credentials` is rebuilt on every clone, so shallow clone is safe. A future addition of e.g. `private LoggerInterface $logger` or `private ?Response $lastResponse` (without overriding `__clone()`) would alias across accounts.
- Action: add a `protected function __clone(): void` to a base driver class (extracted later) that explicitly resets any new state. Or rely on docblock + code review until a stateful prop actually gets added.

### Other HTTP-API drivers (SendGrid/Mailgun/Brevo) don't gate `send()` on `verifyCredentials()`

- The code-review patch E7 added the gate for SES + Smtp (the SMTP-backed drivers). The HTTP drivers still don't gate — a missing `api_key` would send a request with `Authorization: Bearer ` (empty token) and provider returns 401. Caught as `SendResult::failure` (4xx), but burns an HTTP roundtrip per send.
- Action: copy the same `if (!$this->verifyCredentials()) throw MailDriverException(...)` pattern to all three HTTP drivers.

### SendGrid `X-Message-Id ?: null` collapses legitimate `'0'` to null

- `$response->header('X-Message-Id') ?: null` treats the literal string `'0'` as falsy → null. SendGrid's message ids are typically alphanumeric, so the real-world hit rate is essentially zero, but the pattern is fragile.
- Action: change to `?? null` (which only catches the actual null/absent header) or use an `!== ''` guard.

### HTTP 3xx redirect responses mis-classified as `SendResult::failure`

- `Http::successful()` is `200 ≤ status < 300`; `Http::serverError()` is `≥ 500`. 3xx falls through both to the failure branch with message `"X rejected request (3xx)"`.
- Laravel's HTTP client follows redirects by default (Guzzle `allow_redirects` on), so this is moot for almost all configurations. But a deployment that disables redirect-following would lose mail on every regional failover/maintenance redirect.
- Action: explicitly handle 3xx — log + retry (throw `MailDriverException`) since redirects on a POST are almost always transient.

### SES region credential lacks shape validation

- `SesDriver::verifyCredentials()` only checks `!empty($region)`. Values like `" "` (whitespace), `"us/east-1"` (slashes), `"us-east-1 "` (trailing space) pass. The downstream SMTP host then becomes `email-smtp. .amazonaws.com` or similar, failing DNS lookup with confusing errors.
- Action: trim + match against an AWS region regex (`/^[a-z]{2}-[a-z]+-\d+$/`) at `verifyCredentials()` time.

### `BuildsSmtpTransport` host fallback to `'localhost'` should hard-fail

- When `credentials['host']` is missing, the trait silently substitutes `'localhost'`. A caller that didn't gate on `verifyCredentials()` would attempt SMTP submission to `localhost:25` — which on many servers is an open relay or a local Postfix that accepts and forwards, leaking outbound mail through an unintended path.
- Pre-existing behavior inherited from story 4-2's verifier (not a 4-4 regression), but worth closing.
- Action: throw `MailDriverException` (or a new `InvalidSmtpCredentialsException`) when `host` is missing or empty.

### `WebhookEvent::raw` holds the full request payload — memory pressure on bulk webhooks

- SES SNS notifications can bundle hundreds of delivery events in one POST. Storing the entire `$request->all()` array in the WebhookEvent DTO means the full payload sits in PHP memory until the WebhookEvent goes out of scope.
- Acceptable at stub-stage (story 4-4); revisit when story 6-4 ships real parsers that may want to stream-parse and drop the raw payload after extraction.

### Patch E1 follow-up — SmtpDriver headers may collide with reserved Symfony headers

- The new `foreach ($email->headers as $name => $value) { $symfony->getHeaders()->addTextHeader(...) }` will happily add `From`, `To`, `Subject`, `Message-ID`, `Date` if the caller supplies them — which would result in Symfony's mime encoder producing TWO `From:` headers (one from `->from(...)` and one from `addTextHeader`). Most SMTP servers accept this but it's RFC-fuzzy.
- Action: drop reserved headers from the `headers` map before the foreach. Reserved list: `From`, `To`, `Cc`, `Bcc`, `Subject`, `Date`, `Message-ID`, `Reply-To`, `Sender`.

## Deferred from: dev of story-4.3-credential-encryption-at-rest (2026-05-29)

### Sanity test that proves the `APP_PREVIOUS_KEYS` fallback is actually exercised

- AC3's `test_existing_row_decrypts_after_app_key_rotation` rotates K1→K2 with K1 in `previous_keys` and asserts plaintext round-trips. On its own this doesn't prove the fallback path is what's doing the decrypt — if `rotateAppKey()` silently failed to swap the encrypter, the test would still pass under K1.
- A prior dev pass tried `test_existing_row_is_unreadable_after_rotation_without_previous_keys` (swap to K2 with empty `previous_keys`, expect decrypt to throw on read). It was pruned during dev because Laravel 12's `encrypted:array` cast does not propagate `DecryptException` from `Crypt::decrypt(..., false)` in the same way an integer/string check would — the assertion never holds and the test fails.
- Action: add a sanity test that (a) captures `config('app.key')` after the swap and asserts it changed, AND (b) uses `Crypt::decryptString()` directly (not via the cast) to assert the throw, OR (c) wraps the cast read in try/catch + asserts on the caught exception class. Any of these proves the previous_keys path is doing real work without relying on cast-internal exception propagation.

## Deferred from: code review of story-4.3-credential-encryption-at-rest (2026-05-29)

### `JSON_THROW_ON_ERROR` on `json_encode` in `RotateSmtpCredentialsCommand`

- `json_encode($plaintext, JSON_UNESCAPED_UNICODE)` returns `false` on bad input (non-UTF-8 bytes, NAN/INF, resources). Without the throw flag, the failure path depends on `Crypt::encryptString(string)`'s typed-parameter TypeError to land in the per-row catch.
- Today that catch correctly turns it into a failed-row count, but it logs as `TypeError: argument #1 must be of type string, bool given` — opaque to operators.
- Action: add `JSON_THROW_ON_ERROR` to the encode flags so the catch sees a meaningful `JsonException` with the offending plaintext context (e.g., "Malformed UTF-8 characters, possibly incorrectly encoded").

### Lost-update race during a still-serving deploy

- Between `$plaintext = $account->credentials` and the subsequent `DB::table('smtp_accounts')->where('id', $account->id)->update(...)`, a concurrent admin-UI update to the same row's `credentials` is silently clobbered (last-write-wins, no row lock).
- Today's Deploy Notes mandate a maintenance window, which is sufficient mitigation. But if the rotation ever ships as an online operation (Epic 11+ ops feature), this race must be closed.
- Action: wrap the per-row read+write in `DB::transaction(fn() => SmtpAccount::withTrashed()->lockForUpdate()->find($id) ...)` OR add a compare-and-swap against the captured original ciphertext column.

### Resume cursor / `--start-after-id` for transient DB failures mid-rotation

- A connection drop, deadlock victim, or query timeout between `chunkById` pages throws out of `handle()`. The command is idempotent, so re-running from scratch is safe today.
- For a million-row deployment, restarting from id 0 wastes wall-clock time. A resume cursor would let the operator skip to where the run died.
- Action: persist the last processed id (cache key or stdout flag) and accept `--start-after-id=N` to seed `chunkById`'s starting cursor.

### Stop overwriting `updated_at` on every rotated row

- The rotation command stamps `updated_at = now()` on every row. Downstream consumers keyed off `updated_at` (sync-delta exporters, recently-modified UIs, future webhook fan-out) will see a phantom edit for every account during a rotation.
- This requires a spec amendment: the story's Dev Notes skeleton currently mandates writing `updated_at`. Change to "do not touch `updated_at`" and update the test that asserts ciphertext changed (it doesn't depend on `updated_at`).
- Action: drop `'updated_at' => now()` from the `DB::table(...)->update([...])` call AND update story 4-3 Dev Notes to match.

### Sanity upper bound and bad-input rejection on `--chunk`

- `(int) $this->option('chunk')` accepts `--chunk=99999999` (OOM the worker) and `--chunk=abc` (silently → 1).
- Action: validate the option with `Symfony\Component\Console\Input\InputOption::VALUE_REQUIRED` + a numeric range check. Reject with a clear error message for non-numeric or out-of-range values (suggest 50–10000).

### Detect concurrent hard-delete via `update()` return value

- `DB::table('smtp_accounts')->where('id', $account->id)->update(...)` returns 0 if the row was hard-deleted between `chunkById` SELECT and the per-row UPDATE. The command increments `$rotated++` regardless, over-counting.
- Action: capture the return value; if 0, log a warning ("row {$id} disappeared mid-rotation") and exclude from the rotated count.

### SIGTERM handler that flushes counts + writes a resume cursor

- Mid-rotation `Ctrl-C` / k8s `SIGTERM` exits via PHP-CLI default behavior — the final `$this->info("Rotated {N}, {M} failed.")` is never printed and the operator sees nothing.
- Action: register a `pcntl_signal(SIGTERM, ...)` handler that flushes the running counts to stdout + persists the last-processed id as a resume cursor (works with the resume-cursor improvement above).

### Per-row `Log::error` flood when an entire previous key is missing

- If an operator rotates `APP_KEY` but forgets to add the old key to `APP_PREVIOUS_KEYS`, every row in `smtp_accounts` fails decryption. On a 10k-row deployment with a structured-log backend (Sentry/Datadog) that's 10k+ paid log events in a tight loop.
- Action: add an early-abort threshold (e.g., 10 consecutive failures → bail with a clear "all rows failing — check APP_PREVIOUS_KEYS configuration" message), OR sample the per-row log (write 1-in-N rows; emit a final summary listing all failed IDs).

## 2026-05-29 — During Story 4.6 (Code Review Defers)

### `warmup_started_at` security depends solely on `$fillable` guard (#2)

- The "server-managed only" claim for `warmup_started_at` (AC 4 in story 4-6, security framing) relies on Eloquent's `$fillable` enforcement. A future `Model::unguard()` block, `forceFill()`, or factory-style state spread in production code paths would let a caller backdate the ramp start and skip the entire warmup. Tests use the factory's `withWarmup($days, $startedAt)` legitimately — but the same mechanism is technically reachable elsewhere.
- Action: add an `Attribute::make(set: ...)` mutator that throws unless called via a blessed-path token (e.g., a service-scoped flag), or rotate the field into a dedicated "warmup_history" table where insertion is intentional and audited.

### TOCTOU at midnight UTC boundary between `hasCapacity` and `recordSend` (#3)

- Worker reads `hasCapacity()` at 23:59:59 day-N (true, counter ≤ effective_N), the send actually flushes at 00:00:01 day-(N+1), `recordSend` increments the new day's bucket. Concurrent workers can simultaneously satisfy this race → over-send by approximately (worker-count) on the midnight minute. Same class of TOCTOU as the documented 4-5 race between `hasCapacity` and `recordSend`, but specifically across the day boundary it widens because the effective cap can also tick up. Documented as "accepted" in the 4-5 scope decisions; carrying forward.
- Action: capture `now()` once per `hasCapacity` / `recordSend` pair (e.g., via a request-scoped clock provider) and pass it through, OR move both calls inside a Redis Lua script that atomically reads-then-increments.

### `Carbon::diffInDays` µs precision drift on day-rollover (#9)

- `now()->diffInDays($warmup_started_at, false)` returns a `float`; if either timestamp carries microsecond precision (e.g., `Carbon::setTestNow` with a `now()->addDay()` Carbon instance), the `floor()` truncation can produce an off-by-one on the exact day-rollover edge. MySQL `timestamp` columns default to second resolution so production is currently safe — but a future migration to `timestamp(6)` or a test using a fractional-second `setTestNow` would surface flakes.
- Action: normalize both sides to `startOfSecond()` before the diff, or switch to `floorToDay` + integer-second arithmetic to remove float-precision exposure entirely.

### Daily counter buckets accumulate against raw `daily_limit`, not effective (#N)

- `recordSend` writes to the cache bucket regardless of the effective ramp cap. On a midnight ramp tick, the new day's bucket is empty and the operator gets the new (higher) effective cap with a clean counter — that's correct semantics. However, it does mean that a per-effective-cap historical audit ("how full was the day-N bucket vs. the day-N cap?") can't be reconstructed from the cache alone; the effective cap is recomputed per-call from the timestamps. Logged because someday a "warmup audit" UI may want the historical curve.
- Action: persist `(account_id, date, sent_count, effective_cap_at_eod)` to a `smtp_warmup_audit` table via a daily job; or extend `recordSend` to also tag the bucket with the effective cap at write time.

## 2026-05-29 — During Story 4.7 (Code Review Defers)

### `SmtpRotationPolicy` container binding is non-shared by necessity, but tests use `forgetInstance` as if it were shared (#3)

- `AppServiceProvider::register()` uses `->bind(SmtpRotationPolicy::class, ...)` (not `->singleton`). The closure runs on every `app(...)` resolve, re-reading `config('smtp.rotation.policy')`, which is exactly what the binding tests want. The `app()->forgetInstance(...)` calls in `SmtpRotationPolicyBindingTest` are technically no-ops — the binding tests pass because the closure re-evaluates anyway.
- Action: add a comment on the binding registration "MUST stay non-shared so config changes propagate"; OR refactor to a `singleton`-but-rebind-on-config-change pattern + drop the redundant `forgetInstance` calls. Either makes the wiring inspection-proof against a future refactor that switches `bind`→`singleton` and silently breaks the binding tests.

### `SmtpAccountResource` exposes operational topology to anyone with GET access (#7)

- Fields like `daily_limit`, `hourly_limit`, `warmup_*`, `rotation_enabled`, `rotation_weight`, and `effective_daily_limit` are serialized for every reader of `GET /api/v1/smtp-accounts/{id}`. Today only admins reach that endpoint, so no leak. If a future "viewer" / "support" role gets read access, the rotation policy, warmup curve, and sending caps become visible — a moderate operational-topology disclosure.
- Action: gate operational fields behind a `manage-smtp` ability via `$this->when($request->user()?->can('manage-smtp'), ...)`. Touches every Resource in `app/Modules/Smtp/Resources/`.

### `->after('warmup_started_at')` migration hint is MySQL-only (#9)

- The Story 4-7 migration uses `$table->boolean('rotation_enabled')->default(true)->after('warmup_started_at')`. The `->after()` clause is a MySQL ALTER TABLE hint; SQLite (test env) ignores it silently, Postgres ignores it silently. Result: column ordering differs between MySQL and other engines. Cosmetic, not functional.
- Action: standardize on dropping `->after()` calls in future migrations (or only using them when an explicit MySQL `mysql_*` migration helper is introduced). Backfilling existing migrations is not worth the churn.

## 2026-05-29 — During Story 5.1 (Code Review Defers)

### MJML compiled twice per write request (#7)

- `CreateTemplateRequest::withValidator` calls `MjmlCompiler::compile($mjml)` to validate, then `TemplateService::create` calls `compile()` again to populate `body_html_compiled`. Same for Update. Two full DOMDocument parses + tag rewrites per write. NaiveMjmlCompiler is fast enough that this isn't catastrophic (sub-ms for typical sizes), but for 50KB MJML it becomes measurable.
- Action: stash the validator's `MjmlCompileResult` on the FormRequest (e.g., `$this->mjmlCompileResult`), have the service consume it; or switch `MjmlCompiler` to a `scoped` binding and add a per-(mjml, version) memoization layer inside the service so the second `compile()` is a cache hit.

### `EmailTemplate::CATEGORIES` whitespace drift (#8)

- `Rule::in(EmailTemplate::CATEGORIES)` is exact-match. Future edit adding trailing whitespace to a constant entry (e.g., `'Marketing '`) would silently diverge the validator (rejects clean input) from the DB default (`'Marketing'` works). No automated guard exists.
- Action: add a unit test `test_categories_have_no_leading_or_trailing_whitespace` that walks `EmailTemplate::CATEGORIES` and asserts each entry equals its trimmed form.

### Template list endpoint emits full body content per row (#9)

- `TemplateResource` exposes `body_html`, `body_mjml`, `body_html_compiled` on every list response. 100 templates × ~50KB compiled HTML each = ~5MB JSON. The UI's template-picker only needs `id`, `name`, `subject`, `category` — exposing bodies on the list is wasteful and a future scale concern.
- Action: introduce a compact `TemplateListResource` for the list endpoint, OR add a `?fields=` projection, OR use `JsonResource::when($shouldIncludeBody, ...)` gated on a query param. Most natural to ship alongside story 5-4 when the category filter UX surfaces.

### `TemplateService::paginate` relies on SoftDeletes global scope (#10)

- `paginate()` does not explicitly call `whereNull('deleted_at')`. The SoftDeletes trait's global scope provides the filter today. If a future change removes the trait OR registers a `withTrashed()` global macro for an admin "trashed templates" view, the regular list would silently include deleted rows.
- Action: add `->whereNull('deleted_at')` to `paginate()` for explicit-intent inspection. Cheap, prevents a class of future regression.

### `TemplateInUseException::render()` + controller try/catch duplication (#11)

- `TemplateInUseException::render()` is defined AND `DeleteTemplateController` has a try/catch that explicitly calls `$e->render()`. Both work; the duplication means changing either changes the response. SmtpAccountInUseException has the same pattern (4-1 era).
- Action: pick ONE pattern across the codebase. Either drop `render()` from in-use exceptions and let the global handler dispatch (less code), OR drop the try/catch and rely on `render()` everywhere (less indirection). Standardizing is a small, codebase-wide PR.

### `EmailTemplateFactory` bypasses the `body_html_compiled` server-managed guard (#12)

- The factory's `definition()` sets `body_html_compiled` directly. Eloquent factories use `forceFill`, so `$fillable` is irrelevant; this works. The spec framed `body_html_compiled` as "would let a caller forge a compilation result," and the factory is technically a caller. Test-only path, but a future test author who writes `EmailTemplate::factory()->withMjml()->create()` will see `body_html_compiled = null` (the `withMjml` state sets it that way) and may not realize the compiler hasn't run.
- Action: add a `withMjmlCompiled(?string $mjml = null)` state helper that uses the real `TemplateService` to seed a properly-compiled row, OR replace the direct `body_html_compiled` set in `definition()` with a `created` event that runs the compiler. Cleanest fix: drop `body_html_compiled` from `definition()` and let tests opt in to compilation via the service.
