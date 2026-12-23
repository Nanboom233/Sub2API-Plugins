# Codex Candy Eval

Owner: `plugins/codex-candy-eval/patches/`.

## Reuse native administrator sending

Route administrator evaluation probes through the native `AccountTestService` adapter instead of creating an alternate gateway.
Reuse native credentials, proxy, TLS, and URL validation through that adapter.
Reuse native headers and protocol routing through the same path.
Pass request context to header overrides so static headers apply while unresolved identity variables stay omitted.
Reject empty base URLs on non-official platforms instead of falling back to official endpoints.

Bypass account-configured model mappings and gateway model admission so administrators inspect raw upstream behavior.
Retain native OpenAI OAuth model normalization because upstream endpoints reject unnormalized model names.
Responses-Lite and bound SIWC-token requests are explicit exceptions that keep their existing model paths.

## Enforce SIWC, Pelican, Fingerprint, and page contracts

Send SIWC probes as one unretried streaming check and allow local rate-limit cooldowns to stay non-blocking on SIWC only.
Isolate auth and rate-limit failures from distinct SIWC credentials so they never mutate parent account state.
Reject unknown nonempty Pelican variants before account lookup, enforce the markup byte cap before wrapping, and never grade rendered pictures.

Run Fingerprint with multiple distinct challenges and reject answers failing numeric bounds or sequence checks.
Compute calibrated probabilities only when required valid answers and calibration bindings both exist.
Let explicit failed or canceled run status override any partial attribution result.
Keep comparison aliases separate from the literal upstream model, and backfill legacy records lacking a saved match on load.

Use same-origin `auth_token` on the standalone page, stopping polling on 401 and reporting missing permission on 403.
When restoring Settings on entry, let startup finish the initial settings read before loading groups.
That order prevents competing reads from invalidating the first catalog.
Keep selected-group account inventory authoritative when a later `/state` poll fails.
Lock busy accounts across all evaluation types in memory until their active worker exits.
Preserve the upstream CPA MIT footer link and place the `LGPL-3.0` link directly after it.

## Enforce fail-closed native inspection

Load and validate inspection settings from `settings` before exposing the coordinator to HTTP requests.
If initial loading or validation fails, retain the error, create no timer, and block starts until a valid save succeeds.
Read legacy nonpositive normal priority as default without writing the database, while rejecting new writes below one.
Require normal priority to stay lower than degraded priority because Sub2API prefers lower priority numbers.
Reject wildcards and the reserved `blacklist` name in removal lists, and require explicit boolean `enabled` on participation updates.

Draw randomized waits between configured bounds, keep pending timestamps across refreshes and unrelated saves, and block concurrent rounds.
Select accounts strictly from the saved Candy group and filters, never falling back to all accounts for a missing group.
Check account participation outside the runtime mutex before every send, retry, and priority write.
An intentional opt-out ends unchanged without logging errors or canceling sibling accounts.

Read `extra.codex_eval_inspection_verdict` before transitions and never infer verdicts from account priority.
When degraded with model control enabled, remove only exact identity entries in `credentials.model_mapping`, skipping unrestricted and Ollama Cloud accounts.
If removal empties `model_mapping`, write `{"blacklist":"blacklist"}` because an empty mapping means unrestricted admission in Sub2API.
On confirmed recovery, restore saved removals even after global settings change while keeping administrator replacements.
Remove the `blacklist` sentinel and clear pending removals in that same write.
Persist model edits and verdict atomically via `UpdateCodexInspectionState` before optional priority writes and transition notifications (see [Persistence and Runtime](persistence-and-runtime.md)).

Wrong: save an empty `model_mapping` after deleting its last entry, or infer verdicts from account priority.
Correct: write `{"blacklist":"blacklist"}` when removal empties the map, and read `extra.codex_eval_inspection_verdict`.
