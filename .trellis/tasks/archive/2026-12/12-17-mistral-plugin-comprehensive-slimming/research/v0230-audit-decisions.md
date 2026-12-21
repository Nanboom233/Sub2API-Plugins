# Research: v0.2.30 Audit Decisions and Follow-Up Scope

- Query: Record user triage and final scope decisions for the 11 items from the full `v0.2.30` plugin audit.
- Scope: `.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming` and the current repository working trees.
- Date: 2026-12-20.
- Sources:
  - `research/v0230-audit-quota-mistral-163.md` (Part A)
  - `research/v0230-audit-candy-gemini-template.md` (Part B)
  - `research/v0230-structural-quota-mistral-monitor.md`
  - `research/v0230-scheduling-interface-analysis.md`
  - `research/followup-dataflow-and-design.md` (frozen contract)

## Status

- None of the 11 items is an established `v0.2.30` regression.
- Sequencing confirmed by user: do not commit or archive the 31 verified `v0.2.30` files yet. Plan and implement the accepted follow-up fixes in the current task before committing together.
- All open policy and scope choices are now resolved by the user. This document records decisions only and does not authorize edits to production code, patches, tests, or `.trellis/spec/` files.
- The 31 verified `v0.2.30` tracked files in the working trees remain unchanged.
- This file stays outside `implement.jsonl` and `check.jsonl` to stay within the `131,072`-byte injection cap.

## Unified decision table

| # | Source ID | Plugin | Summary | Final decision | Confirmed scope and spec dependencies |
| ---: | --- | --- | --- | --- | --- |
| 1 | Part A `F1` | Quota + Mistral | Nonblank `quota_script` unmounts `MistralQuotaCell` while Mistral scheduling reads `extra.mistral_usage_snapshot`. | Accepted (Route 2 + scoped frontend specs + dash hygiene) | Render native provider quota and custom `quota_script` as independent sibling blocks in `AccountUsageCell.vue` with zero cross-plugin coupling. Add local Gemini `source=passive` query and separate local Gemini refresh key/watcher. Include `OllamaCloudUsageCell` `hideEmptyPlaceholder` prop and `M6` `cnQuotaCellVisible` mount guard. Update `backend/api-key-quota.md`, `frontend/hook-guidelines.md:54`, and `frontend/state-management.md:79` after approval. |
| 2 | Part B `B1` | Codex Candy Eval | `buildEmbeddedUrl` (`embedded-url.ts:25`) adds `window.location.origin` unconditionally, changing invalid-input return behavior (`embedded-url.spec.ts:59`). | Accepted | Add optional `allowRootRelative = false` + same-origin check in `0007`, opted in only by `CodexEvalView.vue` (`0006`). Update `backend/runtime-installation.md:200` after approval. |
| 3 | Part A `F2` | Quota | `proxy_repo.go:190,224,766,777`, `account_repo.go:4601`, and `UpdateCredentials` (`:923`) omit Quota cleanup (`apikey_quota_*` and Quota pauses), and 8 existing SQL lines use unescaped `LIKE 'apikey_quota_%'`. | Accepted (all 4 paths + 8-line sweep) | Add Quota cleanup to proxy target edit, expiry switches, manual reversal, and API-key `UpdateCredentials`. Use literal `left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_'` across new SQL and all 8 existing `LIKE 'apikey_quota_%'` lines. |
| 4 | Part A `F3` | Mistral | `proxy_repo.go:224,766,777` omit `mistralQuotaCleanupSQL` on proxy target edit and expiry fallback. | Accepted | Reuse `mistralQuotaCleanupSQL` in `proxy_repo.go` while keeping existing `account_repo.go:4605` reversal hunk untouched. |
| 5 | Part B `G1` | Gemini Decisions | Adopt `v0.2.30` subsecond 429 hint parser (`gemini_messages_compat_service.go:3504`) in generic `handle429`. | Accepted (plugin tests only) | Reuse `parseGeminiSubsecondRetryResetTime` in `ratelimit_service.go:1351` for official Gemini API-key 429s after policy gates. Do not add extra upstream Go test wrapper functions. Update `backend/gemini-decisions.md:262` after approval. |
| 6 | Part B `G2` | Gemini Decisions | Adopt `v0.2.30` non-stream disconnect drain (`gateway_nonstream_drain.go:35`) with matching slot and usage rules. | Accepted | Adopt native disconnect tracker and detached upstream context on native and bridge Decisions routes, omitting `config.go:1177`. Update `backend/gemini-decisions.md:136,245,267` after approval. |
| 7 | Part B `G3` | Codex Candy Eval | Reconcile official OpenAI and Anthropic API-key request headers (`account_codex_eval_service.go:378,435,550`) and independent SIWC 401/429 handling. | Accepted (headers only + SIWC guard + plugin tests only) | Use standard API-key headers for official OpenAI/Anthropic endpoints while keeping OAuth/setup-token/relay headers, explicit overrides, and unmodified evaluation request bodies (do not strip internal Codex fields). Gate OpenAI parent 401/429 writes on `siwcToken == ""`. Do not add extra upstream Go test wrappers. Update `backend/runtime-installation.md:84-92` after approval. |
| 8 | Part A `G1` | Mistral | Native `channel_monitor` excludes Mistral, and `cn_provider_balance_check_service.go` omits Mistral unattended refresh. | Accepted (both 8a and 8b in this task, keep `cnQuotaProber` unchanged) | 8a: add Mistral to `cn_provider_balance_check_service.go` calling existing `cnQuotaProber.QueryUsage(ctx, freshAccount.ID)` without modifying `cnQuotaProber` or upstream test doubles, plus 15m backoff on 401/403/429 and subscription-403 fix. 8b: add V1 `quota`-only `channel_monitor` with wallet-aware adapter, `253_mistral_channel_monitor_provider.sql`, Ent schemas/validators, and monitor UI. |
| 9 | Part B fork | Codex Candy Eval | Upstream `haowang02/cpa-plugin-codex-candy-eval` `v0.4.8` (`33d580559423cb0f2a6cf35bc2f3e0b1b5863416`, 2026-12-14). | Deferred | Sync later in a separate two-parent merge commit per `.trellis/spec/backend/quality-guidelines.md:112-119`. |
| 10 | Part A `C1` | Quota | No-script API-key account with nonempty official `base_url` returns empty `UsageInfo` (`account_usage_service.go:423,442`) instead of upstream unsupported error (`:542`). | Accepted (Fix A, spec-only) | Keep current runtime behavior (zero code changes). Clarify `.trellis/spec/backend/api-key-quota.md:10,81-84,286,311,319` after approval. |
| 11 | Part A `G2` | Mistral | Mistral reset clears the complete `model_rate_limits` map (`account_repo_mistral_quota.go:276`). | Unchanged | Explicitly retained design per `research/dataflow-and-abstraction-design.md:649`. |
