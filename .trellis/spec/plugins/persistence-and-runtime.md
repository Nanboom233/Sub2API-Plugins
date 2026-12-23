# Persistence and Runtime

Apply [Data Contracts](../engineering/data-contracts.md) and [Errors and Logging](../engineering/errors-and-logging.md) alongside these Sub2API-specific rules.

## Respect storage boundaries and settings safety

Store automatic inspection settings in the PostgreSQL `settings` table under `codex_eval_inspection_*` keys.
Store plugin account metadata in `accounts.extra` JSONB and evaluation history in `<data-dir>/codex-eval/history.json`.
Keep active evaluation tasks, progress, inspection summaries, and next-run schedules in memory only.
Do not add a new settings table, `inspection.json`, or direct SQL bypass for settings.

Preserve saved notification secrets when an update omits or blanks them.
Omit saved notification secrets from public settings reads and return configured boolean flags instead.
Apply updated settings to the active coordinator only after the repository save succeeds.

## Isolate accounts.extra namespaces with atomic merges

Three plugins write to `accounts.extra` and must keep disjoint namespaces:

- `codex-candy-eval` owns `codex_eval_inspection_*` (`enabled`, `verdict`, `removed_models`).
- `sub2api-quota-extension` owns `quota_script`, `apikey_quota_*`, and `apikey_usage_unsupported_identity`.
- `sub2api-mistral-provider` owns `mistral_usage_snapshot`, `allow_api_fallback`, and `mistral:*` keys inside `model_rate_limits`.

Preserve every plugin namespace during unrelated full account edits.
Delete cleared managed keys from JSONB instead of writing JSON `null`.

Lock the target account row inside the existing repository transaction before merging plugin metadata.
Compare expected account identity, credentials, proxy target, and script state in one conditional SQL update.
Suppress unchanged writes and scheduler events using `IS DISTINCT FROM`.
Copy mutable maps before writes, update caller snapshots only after commit, and reuse native scheduler outbox and snapshot refresh.
Never route narrow plugin metadata updates through a general full-account save.

## Protect history.json and SQL migrations

Write the current `schema_version` with decimal account IDs across the four evaluation history maps.
Hold the runtime mutex around history reads and saves, and write via a same-directory `0600` temp file and rename.
Copy older schemas to a versioned `0600` backup file before migration.
Expose `storage_error` and block future overwrites after any read, decode, or backup failure.
Treat null documents and unknown future schemas as protected errors too.
Restore prior in-memory maps if a history clear fails to save.

Never reuse an upstream Sub2API migration number for a plugin SQL migration.
Write idempotent SQL that checks existing schema state and fails clearly if an expected upstream constraint is missing.
Keep plugin migrations free of destructive data changes.

## Enforce runtime error, retry, and shutdown boundaries

Keep upstream transport failures strictly separate from incorrect model answers, and never grade a failed request.
Wrap only actual upstream transport calls as retryable transport failures, leaving setup and pre-response plugin errors unmarked and final.
Preserve observed non-200 HTTP statuses on body-read failures, and never hold a shared runtime mutex during I/O.
Settle SSE proxy tap readers on `data: [DONE]`, and flush buffered frames only on `nil` or `io.EOF` so cancellation preserves `errors.Is`.

Start stopping background work asynchronously when HTTP drain starts so upstream shutdown deadlines stay intact.
Close new task admission under the same lock that registers active workers so late requests cannot outlive shutdown.
Wait for all active background workers to finish before closing shared database or cache connections.

Wrong: save a copied full account for narrow plugin state, or close database connections while background workers still write.
Correct: run a row-locked conditional JSONB merge, and join active background workers before closing shared stores.
