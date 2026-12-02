# Worker task: Sub2API v0.2.27 full semantic & functional conflict audit across ALL 4 plugins (READ-ONLY on repo)

Callback terminal: t2kc (send results with `hc send t2kc "<short summary + report path>"`).
Do NOT let any of your own subagents run `hc send`; only you report, and only to t2kc.

## Why

A patch applying cleanly (`git apply --check` passing) does NOT prove there is no semantic or functional conflict. In v0.2.26, 94 quota hunks applied cleanly, yet deep commit-by-commit semantic auditing uncovered two real bugs (C1 `opsMonitoring` wiring, C2 Gemini API-key refresh key shadowing). Now we have FOUR active plugins on `v0.2.26`:
1. `plugins/codex-candy-eval` (7 patches)
2. `plugins/gemini-decisions` (1 patch, newly added on v0.2.26)
3. `plugins/gemini-signature-rectifier` (1 patch)
4. `plugins/sub2api-quota-extension` (1 patch)

We must inspect EVERY upstream commit in `v0.2.26..v0.2.27` for semantic conflicts, duplicate features, behavior drift, or semantic shadowing against ALL 4 plugins and the shared build/installer kit.

## Scope & Method

1. **Unauthenticated public clone in isolated `/tmp`:**
   - Use unauthenticated public Git/HTTP (`git -c credential.helper= -c http.extraheader=`, NO `gh`, NO GitHub credentials) to fetch `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`) and `v0.2.27` into a unique `/tmp/sub2api-v0227-semantic-audit-XXXXXX` directory.
   - If `v0.2.27` does not exist yet on upstream `Wei-Shaw/sub2api`, STOP immediately and report the exact latest tag to `t2kc`.
   - Enumerate ALL commits in `v0.2.26..v0.2.27`.

2. **Read all plugin specs & patches:**
   - Specs:
     - `.trellis/spec/backend/runtime-installation.md` & `native-inspection.md` (`codex-candy-eval`)
     - `.trellis/spec/backend/gemini-decisions.md` (`gemini-decisions`)
     - `.trellis/spec/backend/gemini-signature-rectifier.md` (`gemini-signature-rectifier`)
     - `.trellis/spec/backend/api-key-quota.md` (`sub2api-quota-extension`)
     - `.trellis/spec/backend/minimal-linux-delivery.md` (build/installer contracts)
   - Inspect all patch files under `plugins/*/patches/*.patch`.

3. **Review EVERY upstream commit in `v0.2.26..v0.2.27`** touching any file, function, type, DB column/migration, `extra` key, `credentials` key, route, middleware, i18n key, Vue component, store, util, scheduler/cache path, billing/pricing path, moderation/prompt-audit path, Gemini/OpenAI/Anthropic/Antigravity/SystemOne transport path, or installer/server startup/health/setup path that ANY of the 4 plugins or installer depends on.

   For each relevant commit/area, classify into one of:
   - **Duplicate feature**: upstream now implements the same or overlapping capability (e.g., native API-key usage/balance probe, quota exhaustion scheduling, Gemini Decisions / System One Gemini routing, Gemini native thoughtSignature rectification, Codex eval/inspection). Two implementations would double-run or fight.
   - **Behavior conflict**: patch may apply cleanly, yet upstream changed an assumption, invariant, signature, ordering, error policy, billing rule, wiring, or DTO the plugin relies on. Specifically check:
     - **codex-candy-eval**: `AccountTestService` / `SendCodexEvaluation` / OAuth model normalization / Responses-Lite / Antigravity routing / `UpdateCodexInspectionState` / account extra preservation / `buildEmbeddedUrl` / CSP / admin sidebar / `model_mapping` blacklist semantics / `rate_limit_reset_at`.
     - **gemini-decisions**: `POST /v1beta/decisions`, `POST /v1/systemone`, `compositeGeminiTarget`, `groupModelAllowlist`, `requestmodel.FromBodyForRoute` / `ResetRequestBody`, `RejectConflictingRequestFields`, `SelectAccountWithLoadAwareness`, `NewFailoverState`, `handleFailoverExhausted*`, `handleGeminiFailoverExhausted`, `billing_service.go` (`getFallbackPricing`, `billing_model_source`), `gateway_forward.go` (`checkChannelPricingRestriction`, `isUpstreamModelRestrictedByChannel`), `content_moderation_input.go`, `securityaudit/prompt_snapshot.go`, `prompt_audit_route_coverage_test.go`, `Endpoint*` constants, `RateLimitService.HandleUpstreamError`, `handleUpstreamTransportError`, `clientRequestedUsageFields`, `RecordUsage`.
     - **gemini-signature-rectifier**: `GeminiMessagesCompatService.ForwardNative`, 4 builders (API Key, OAuth AI Studio, OAuth Code Assist `/v1internal`, Vertex ServiceAccount), `ensureGeminiFunctionCallThoughtSignatures`, `CleanGeminiNativeThoughtSignatures`, `estimateGeminiCountTokens`, `countTokens`, cached-content handling, error policy order, `SettingService` / `RectifierSettings` DTO & handler & `SettingsView.vue`, `maxAttempts`, Ops events.
     - **sub2api-quota-extension**: `AccountUsageService` / `ProvideAccountUsageService` / `wire.go` / `wire_gen.go`, `opsMonitoring`, `UpdateAPIKeyQuotaState`, `UpdateWithAccountBillingSettings` / `AccountBillingSettingsUpdate`, `filterSchedulerExtra`, `EvaluateAccountSchedulingThreshold`, `upstreamBillingProbeIdentity`, `persistProbeFailure`, `GetHeaderOverrides`, `expires_at` writes, account create/edit/bulk/duplicate write paths that could drop `apikey_quota_*` or `codex_eval_inspection_*` keys or bypass locked merges, `accountUsageRefresh.ts` (`buildAccountUsageRefreshKey`, `native_usage`), `AccountUsageCell.vue`, `UsageProgressBar.vue`, `QuotaScriptEditor.vue`, Create/Edit account modals, Goja / `regexp2` dependency changes.
     - **build & installer**: `backend/cmd/server/VERSION`, `-version` output format, `/health`, `/setup/status`, frontend build/pnpm/Node/Go versions, container/native/Apple paths.
   - **Semantic shadowing**: plugin compiles and runs, but upstream added a NEW path (new route, new account write path, new refresh trigger, new Gemini/SystemOne/scheduler branch, new UI view/modal) that bypasses or silently diverges from plugin behavior.
   - **No conflict**: explain why in one concise line.

4. **Evidence & minimal fix proposals:**
   - Prove every non-trivial verdict with exact upstream commit SHA, `file:line` on pristine `v0.2.27`, and the exact plugin patch line / spec line.
   - For every real conflict, propose the minimal fix (exact file/hunk) and focused test needed.
   - Where a small focused test or Node/Go verification in your `/tmp` tree can confirm or refute a suspected conflict, run it in `/tmp` only (never modify the repo).

## Rules

- Do NOT edit any file in the repository except writing your report file.
- Another parallel session may be active in this repo (`12-02-mistral-vibe-acp-plugin`). Do NOT touch unrelated files, dirty paths, `.vscode/`, or unrelated processes.
- No git commits, no pushes, no `gh` CLI, no GitHub credentials.
- All clones and checks ONLY in unique `/tmp` directories outside the repo; clean up `/tmp` on completion.
- Kill only process groups you started (never kill by process name). Use `python3 -B` / `PYTHONDONTWRITEBYTECODE=1`.

## Output

Write the report to:
`.trellis/tasks/12-02-adapt-plugins-v0-2-27/research/v0-2-27-functional-conflict-audit.md`

Include sections:
1. Method (exact commit count reviewed, range SHAs, filtering)
2. Per-plugin semantic conflict summary (all 4 plugins + build/installer)
3. Detailed conflict table (commit SHA, plugin/area, verdict, exact `file:line` evidence, minimal fix & test)
4. Duplicate-feature analysis
5. Write-path, scheduler-path, routing/billing, and frontend refresh/display deep checks
6. Required plan changes & residual risks

Then run `hc send t2kc` with a concise 3-line summary and the report path.
