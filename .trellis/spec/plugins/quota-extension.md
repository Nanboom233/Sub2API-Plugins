# Quota Extension

Owner: `plugins/sub2api-quota-extension/patches/quota-extension.patch`.

## Dispatch and error visibility

Support default upstream quota detection and custom JavaScript scripts for API-key accounts inside the native usage column.
Keep default detection failures silent so unsupported endpoints never clutter the accounts table.
Show custom script errors inside the usage cell and inline editor output so administrators can debug scripts.
Never run a fallback default query after a custom script fails.

When no script applies, preserve blank-base paths and native Gemini, Antigravity, and Grok behavior.
Return an empty successful `UsageInfo` for other eligible official targets while routing malformed nonempty URLs through validation.
Forward force-probe flags to native Antigravity queries, and keep existing service constructors and Wire bindings intact.

## Map amounts, memoization, and scheduling

Preserve zero values as present and omitted fields as absent, and never multiply reported amounts again.
Never expose subscription remaining allowance as a wallet balance, and use reported reset timestamps only without inferring reset times from period labels or expiry dates.

Memoize permanent unsupported responses and invalid payloads only after snapshot persistence succeeds.
Never memoize transient network failures, timeouts, auth errors, rate limits, or server errors, and let manual refreshes bypass memoization.

Synchronize non-error default and saved-script results into scheduling while keeping draft script previews strictly read-only.
Merge response data with the locked row instead of the pre-request snapshot (see [Persistence and Runtime](persistence-and-runtime.md)).
Do not add scheduling fields to frontend DTOs or `AccountBulkUpdate`.
Clear managed quota keys and quota pauses atomically on identity, proxy, or script edits while keeping non-quota pauses and unedited expiration intact.

## Bound the Goja sandbox and display

Run each custom script in a fresh synchronous Goja runtime with no Node APIs, timers, module loading, shell execution, or filesystem access.
Pass `ctx.apiKey` and `ctx.baseUrl` as data rather than source interpolation, and reject Promise results.
Disable HTTP redirects, cap response body reads, enforce one shared deadline across execution and conversion, and redact saved credentials and header overrides from script error text.
Render native observations and script results as independent sibling blocks, showing local account statistics once.

Wrong: skip healthy writes because a pre-request snapshot looked healthy, or run default detection after a script fails.
Correct: merge response state against the locked row, and display script errors without a fallback query.
