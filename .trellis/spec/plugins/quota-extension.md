# Quota Extension

Owner: `plugins/sub2api-quota-extension/patches/quota-extension.patch`.

## Dispatch and error visibility

Support default upstream quota detection and custom JavaScript scripts for API-key accounts inside the native usage column.
Keep default detection failures silent so unsupported endpoints never clutter the accounts table.
Show custom script errors inside the usage cell and inline editor output so administrators can debug scripts.

When no script applies, preserve blank-base paths and native Gemini, Antigravity, and Grok behavior.
Return an empty successful `UsageInfo` for other eligible official targets while routing malformed nonempty URLs through validation.
Forward force-probe flags to native Antigravity queries, and keep existing service constructors and Wire bindings intact.

## Map amounts, resets, and expiry

Create window progress only when both used amount and positive limit exist, computing utilization as `used / limit * 100`.
Preserve zero values as present and omitted fields as absent, and never multiply reported amounts again.
Ignore the negative-one unlimited sentinel on subscriptions, and never expose subscription remaining allowance as a wallet balance.

Use reported reset timestamps only, with the approved weekly window-start offset for default subscriptions.
Never infer reset timestamps from period labels or substitute subscription expiry for a monthly reset.
Save the earlier of key-level and subscription expiry to native account expiration.
Change `updated_at` only when expiration actually changes so usage cache keys stay stable.

## Synchronize memoization and scheduling

Share `accounts.extra.apikey_usage_unsupported_identity` across default usage and billing probes.
Memoize permanent unsupported responses and invalid payloads only after snapshot persistence succeeds.
Never memoize transient network failures, timeouts, auth errors, or rate limits.
Never memoize server errors either, and let manual refreshes bypass memoization.

Synchronize non-error default and saved-script results into scheduling while keeping draft script previews strictly read-only.
Merge response data with the locked row instead of the pre-request snapshot (see [Persistence and Runtime](persistence-and-runtime.md)).
Clear exhaustion only for reported healthy sources, and guard quota pause writes and clears with reason prefix `apikey_quota_`.
Do not add scheduling fields to frontend DTOs or `AccountBulkUpdate`.
Clear managed quota keys and quota pauses atomically on identity, proxy, or script edits.
Keep non-quota pauses and unedited expiration intact during those edits.

## Bound the Goja sandbox and display

Run each custom script in a fresh synchronous Goja runtime with no Node APIs, timers, or module loading.
Deny shell execution and filesystem access inside that runtime as well.
Pass `ctx.apiKey` and `ctx.baseUrl` as data rather than source interpolation, and reject Promise results.

Disable HTTP redirects and cap response body reads.
Enforce one shared deadline across script execution, HTTP requests, and result conversion.
Redact saved account credentials, proxy credentials, and header overrides from script error text.
Note that Goja lacks a hard per-runtime memory quota.

Render native observations and script results as independent sibling blocks, showing local account statistics once.
Never run a fallback default query after a custom script fails.
A scripted official Gemini API-key account is one explicit exception that may keep a separate passive local request.

Wrong: skip healthy writes because a pre-request snapshot looked healthy, or run default detection after a script fails.
Correct: merge response state against the locked row, and display script errors without a fallback query.
