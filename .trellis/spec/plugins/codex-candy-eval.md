# Codex Candy Eval

Owner: `plugins/codex-candy-eval/patches/`.

## Reuse native administrator sending

Route administrator evaluation probes through the native `AccountTestService` adapter instead of creating an alternate gateway.
Reuse native credentials, proxy, TLS, URL validation, headers, and protocol routing through that adapter.
Pass request context to header overrides so static headers apply while unresolved identity variables stay omitted.
Reject empty base URLs on non-official platforms instead of falling back to official endpoints.
Bypass account-configured model mappings and gateway model admission so administrators inspect raw upstream behavior.
Retain native OpenAI OAuth model normalization except on Responses-Lite and bound SIWC-token requests.

## Enforce page and concurrency boundaries

Use same-origin `auth_token` on the standalone page, stopping polling on 401 and reporting missing permission on 403.
Lock busy accounts across all evaluation types in memory until their active worker exits.
Preserve the upstream CPA MIT footer link and place the `LGPL-3.0` link directly after it.

## Enforce fail-closed native inspection

Load and validate inspection settings from `settings` before exposing the coordinator to HTTP requests.
If initial loading or validation fails, retain the error, create no timer, and block starts until a valid save succeeds.
Keep normal priority lower than degraded priority because Sub2API prefers lower priority numbers.
Select accounts strictly from the saved Candy group and filters, never falling back to all accounts for a missing group.
Check account participation outside the runtime mutex before every send, retry, and priority write.

Read `extra.codex_eval_inspection_verdict` before transitions and never infer verdicts from account priority.
When degraded with model control enabled, remove only exact identity entries in `credentials.model_mapping`, skipping unrestricted and Ollama Cloud accounts.
If removal empties `model_mapping`, write `{"blacklist":"blacklist"}` because an empty mapping means unrestricted admission in Sub2API.
Persist model edits and verdict atomically via `UpdateCodexInspectionState` before optional priority writes and transition notifications (see [Persistence and Runtime](persistence-and-runtime.md)).

Wrong: save an empty `model_mapping` after deleting its last entry, or infer verdicts from account priority.
Correct: write `{"blacklist":"blacklist"}` when removal empties the map, and read `extra.codex_eval_inspection_verdict`.
