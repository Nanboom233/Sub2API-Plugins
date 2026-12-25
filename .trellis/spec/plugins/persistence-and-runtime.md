# Persistence and Runtime

Apply [Data Contracts](../engineering/data-contracts.md) and [Errors and Logging](../engineering/errors-and-logging.md) alongside these Sub2API-specific rules.

## Respect storage boundaries and settings safety

Store persistent plugin settings in the PostgreSQL `settings` table and per-account plugin metadata in `accounts.extra` JSONB.
Keep active task progress, inspection summaries, and next-run schedules in memory only.
Do not add new settings tables or direct SQL bypasses for settings.

Preserve saved notification secrets when an update omits or blanks them.
Omit saved notification secrets from public settings reads and return configured boolean flags instead.
Apply updated settings to active runtime coordinators only after the repository save succeeds.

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

## Protect SQL migrations

Never reuse an upstream Sub2API migration number for a plugin SQL migration.
Write idempotent SQL that checks existing schema state and fails clearly if an expected upstream constraint is missing.
Keep plugin migrations free of destructive data changes.

## Enforce runtime error, retry, and shutdown boundaries

Wrap only actual upstream transport calls as retryable transport failures, leaving setup and pre-response plugin errors unmarked and final.
Never hold a shared runtime mutex during I/O.

Start stopping background work asynchronously when HTTP drain starts so upstream shutdown deadlines stay intact.
Close new task admission under the same lock that registers active workers so late requests cannot outlive shutdown.
Wait for all active background workers to finish before closing shared database or cache connections.

Wrong: save a copied full account for narrow plugin state, or close database connections while background workers still write.
Correct: run a row-locked conditional JSONB merge, and join active background workers before closing shared stores.
