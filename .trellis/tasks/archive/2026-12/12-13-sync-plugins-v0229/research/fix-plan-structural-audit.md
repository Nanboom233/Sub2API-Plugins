# Research: Structural audit of the candidate fix plan (`final-check-t3h7-verification.md`)

- **Query**: For each candidate item (C1, H1, M1, M2, M3, L1, M-LIVE-1..4), check if the defect is real, its reachability and true severity, check if the candidate fix is redundant or structurally wrong, and give the cleanest non-redundant fix or "no change" / "product decision". Verify or refute the 7 coordinator objections with line-cited evidence.
- **Scope**: Mixed, read-only. Sources: `plugins/*/patches/*.patch`, `plugins/*/tests/*`, pristine upstream `v0.2.29` (`scratch/upstream-v0229`, commit `b0d9717`), `.trellis/spec/backend/*.md`, task research of `12-02-mistral-vibe-acp-plugin`, local `omp 19.5.1` binary (`/opt/homebrew/Cellar/omp/19.5.1/bin/omp`), scratch live logs.
- **Date**: 2026-12-13
- **Binding constraints applied**: no breaking change to Sub2API; minimal patch; no junk structs, pass-through wrappers, single-call helpers, stacked guards, or duplicated upstream logic; reuse upstream helpers; English ASD-STE100 comments; `-U3` LF patches.

Path shorthand: `U/` = `scratch/upstream-v0229/backend/internal/`. `CC/` = `plugins/codex-candy-eval/`. `MP/` = `plugins/sub2api-mistral-provider/`. `QE/` = `plugins/sub2api-quota-extension/`. Patch line numbers are line numbers inside the `.patch` file.

---

## Summary table

| ID | Defect real? | True severity | Candidate fix verdict | Final recommendation | Net lines | New helpers/types |
|---|---|---|---|---|---|---|
| C1 | Yes (key goes to `api.openai.com`) | High (credential disclosure to a third party; admin-triggered or auto-inspection) | Structurally wrong: 3 stacked guards + a feature extension | Replace the existing `IsMultiProtocolAPIKey()` condition at `CC/patches/0004:502` with `!credentialAccount.IsOpenAI()` | **0** (+1/-1) | 0 |
| H1 | Code path real, but conflicts with spec structure and legacy recovery | Low (latent; needs legacy data plus admin edit) | Duplicates the guard; also strands legacy `blacklist` placeholders | **No change** (needs user product decision). If the user wants the guard: tagless `switch` with one Ollama case | 0 (or +1) | 0 |
| M1 | Yes | Medium-low (UI button stuck until remount) | Redundant (+3) | 0-line fix: `finally` uses `current === generation` | **0** (+1/-1) | 0 |
| M2 | No reachable bad match | Informational | Not needed; diverges from upstream `LIKE` idiom; breaks 2 tests | **No change** | 0 | 0 |
| M3 | Only the comment is false | Low | Wrong: duplicates upstream SQL and drops `sub2api-quota-extension` behavior | Fix the false comment only. Narrowing the full `model_rate_limits` wipe is a product decision | **0** (2 lines rewritten) | 0 |
| L1 | No | None (label only) | Wrong: makes the label factually less correct | **No change** | 0 | 0 |
| M-LIVE-1 | Yes (client `usage` = sum of attempts) | Medium (false client compaction) | Helper + clamp are redundant | Inline last-2xx-attempt pick at the emit site; optional `observeACPChunk` reuse of `extractOpenAIUsageFromJSONBytes` | ~+6 (and ~-8 optional) | 0 |
| M-LIVE-2 | Yes in code (`vibe_http`/`payg`) | Medium (cache cost only; not proven for the live session) | Valid idea; should share one ID rule with M-LIVE-3(a) | One shared deterministic 9-char rule for both lanes | ~+2 total with 3(a) (estimate) | 1 shared function, 2 callers (justified) |
| M-LIVE-3(a) | Yes, verified in `omp` binary | Medium (100% resume miss for `omp`) | Valid; merge with M-LIVE-2 rule | Use the shared rule; remove `callPrefix` | included above | see above |
| M-LIVE-3(b) | Cache effect real | Medium on cold starts | "No remaining purpose" is **not verified** | Needs evidence (Vibe catalog cleanup across sequential sessions) before change | -7 if approved | 0 |
| M-LIVE-3(c) | No | — | Speculative and risky | **No change** | 0 | 0 |
| M-LIVE-4 | Root cause not evidenced | — | Speculative | **No change**; backtick hint = product decision / experiment | 0 | 0 |

---

## C1 — Codex evaluation sends a TypeSafe or Grok API key to `api.openai.com`

### Evidence

- Fallback block, `CC/patches/0004-admin-channel.patch:489-506`:
  ```go
  } else {
      baseURL = strings.TrimSpace(credentialAccount.GetOpenAIBaseURL())
      if baseURL == "" && !credentialAccount.IsMultiProtocolAPIKey() {
          baseURL = strings.TrimSpace(credentialAccount.GetCredential("base_url"))
      }
  }
  if baseURL == "" {
      if credentialAccount.IsMultiProtocolAPIKey() {
          return nil, fmt.Errorf("No base URL configured for %s account", credentialAccount.Platform)
      }
      baseURL = "https://api.openai.com"
  }
  ```
- `U/service/account.go:1576-1578`: `IsOpenAI()` is `a.Platform == PlatformOpenAI`.
- `U/service/account.go:1671-1673`: `GetOpenAIBaseURL()` returns `""` when `!IsOpenAI() && !IsMultiProtocolAPIKey()` (Grok, TypeSafe, legacy `kiro`, any future platform).
- `U/service/domain_constants.go:140-142`: `IsMultiProtocolAPIKeyProvider` = `LookupProviderProfile(platform) != nil`; `openai` has no provider profile, so every multi-protocol platform is also `!IsOpenAI()`.
- Upstream precedent: upstream sends the `api.openai.com` default only from the OpenAI test path. Dispatcher `U/service/account_test_service.go:393-436` sends Grok to `testGrokAccountConnection`, TypeSafe to `testTypeSafeAccountConnection`, and only `IsOpenAI()` (or Responses-protocol multi-protocol) to `testOpenAIAccountConnection` (`:920-923` default).
- The same file already uses the "platform mismatch + empty base URL -> error" pattern in the Anthropic sender: `CC/patches/0004:700-702` (`credentialAccount.Platform != PlatformAnthropic && base_url == ""` -> error, test `CC/tests/test_service_account_codex_eval_service_test.go:437-449`).

### Objection 1 — verified

1. **One fail-closed condition is enough.** Change line 502 from `credentialAccount.IsMultiProtocolAPIKey()` to `!credentialAccount.IsOpenAI()`. Because every multi-protocol platform is non-OpenAI, this is a strict superset of the existing guard. It covers TypeSafe, Grok (API key and upstream), legacy `kiro`, and any future platform. Zero net lines. No stacked guard.
   - Paths that still reach `api.openai.com` after the change: OpenAI API key / upstream with empty base URL (upstream behavior), and OpenAI OAuth + SIWC token (`0004:490-491`, test `:354-369` expects `https://api.openai.com/v1/responses`). Both stay unchanged.
   - The siwc branch (`0004:490`) is OpenAI-only in practice (`extractCodexSIWCAccessToken` reads ChatGPT SIWC credentials). With the change, a non-OpenAI account with a SIWC token and no base URL also fails closed, which is correct.
2. **`GetGrokBaseURL()` support is a feature extension, not a safety fix.** Grok evaluation with empty `base_url` never worked in any plugin version: plugin `HEAD` (`git show HEAD:patches/0004-admin-channel.patch:478`) also fell back to `api.openai.com`. Fail-closed removes the leak. Supporting the `x.ai` default adds new behavior (Grok via OpenAI-protocol eval to `https://api.x.ai/v1`, `U/service/account.go:1925-1936`) that needs its own product decision and test. If the user approves it, the 0-net-line form (reuses upstream `firstNonEmpty`, `U/service/settings_view.go:5`) replaces `0004:498`:
   ```go
   baseURL = strings.TrimSpace(firstNonEmpty(credentialAccount.GetGrokBaseURL(), credentialAccount.GetCredential("base_url")))
   ```
   (`GetGrokBaseURL()` returns `""` for non-Grok, the custom `base_url` verbatim for non-OAuth Grok, else `xai.DefaultBaseURL`.) The candidate's extra `else if IsGrok()` branch (+2) is not necessary.
3. **TypeSafe reject branch is redundant after (1).** TypeSafe with empty `base_url` fails closed by (1). TypeSafe with a custom `base_url` sends OpenAI-protocol JSON to the admin's own TypeSafe host (protocol error, not a disclosure to a third party). Rejecting TypeSafe for evaluation is a support-scope product decision, not a safety fix. If wanted, the correct layer is the entry predicate `isCodexEvalAccountSupported` (`0004:193-198`), not a third guard in the sender.
4. **`fallbackCodexEvalModels` `case PlatformAnthropic, PlatformTypeSafe` (`0004:291`) is reachable, not dead, but misleading.** TypeSafe API-key accounts pass `isCodexEvalAccountSupported`, so `CodexEvalModels` returns Claude model suggestions. TypeSafe never reaches the Anthropic sender (`0004:429` checks only `PlatformAnthropic` / Anthropic protocol routing). This line already existed at plugin `HEAD` (`HEAD:0004:291`), so it is pre-existing. Removing `PlatformTypeSafe` from the case makes TypeSafe fall to `default` (OpenAI models), which is equally misleading. Leave it unless the user decides to drop TypeSafe from evaluation (then it goes with item 3).
5. **Sweep for the same default-host class in evaluation paths:**
   | Path | Default host | Status |
   |---|---|---|
   | `0004:505` OpenAI-protocol sender | `api.openai.com` | **Leak (C1)** |
   | `0004:700-706` Anthropic sender | `api.anthropic.com` | Already fail-closed for non-Anthropic (`:700`) |
   | `0004:682` Anthropic OAuth | `testClaudeAPIURL` | Only Anthropic OAuth reaches it |
   | `0004:787-788` Antigravity OAuth, no project, no base URL | `geminicli.AIStudioBaseURL` | Google token to Google host; same vendor |
   | `0004:807` -> upstream `buildGeminiAPIKeyRequest` (`U/service/account_test_service.go:2585-2593`) | `AIStudioBaseURL` | Matches upstream `routeAntigravityTest` (`:2524-2529`) exactly; not plugin-introduced |
   | `0004:446` OpenAI OAuth | `chatgpt.com` | OpenAI OAuth only |
   | `CodexEvalModels` (`0004:210-253`) | OpenAI uses upstream `FetchOpenAIModelsList`; others only when `base_url` is set | No default-host fallback |
   | `0005-inspection.patch:857` | `NtfyServer` setting | Notification, not a credential path |
   Only C1 is in the class.

### Final fix (C1)

`CC/patches/0004-admin-channel.patch`, line 502 (`account_codex_eval_service.go`):

```diff
 		if baseURL == "" {
-			if credentialAccount.IsMultiProtocolAPIKey() {
+			if !credentialAccount.IsOpenAI() {
 				return nil, fmt.Errorf("No base URL configured for %s account", credentialAccount.Platform)
 			}
 			baseURL = "https://api.openai.com"
```

- Net lines: **0** (+1/-1). New helpers/types: **0**. Upstream files: **0**.
- Regression test (`CC/tests/test_service_account_codex_eval_service_test.go`, `TestCodexEvalMultiProtocolEndpointsAndOllamaCloudFallback`): one subtest that loops over `PlatformGrok` and `PlatformTypeSafe` (`AccountTypeAPIKey`, `{"api_key": "<fixture>"}`, no `base_url`), with `&queuedHTTPUpstream{}`; assert `ErrorContains(err, "No base URL configured")` and `Empty(upstream.requests)`. Same shape as the existing `non-anthropic-empty-base-never-leaks-to-api-anthropic` subtest (`:437-449`). Do not add a sender matrix (`.trellis/spec/backend/native-inspection.md:362` "Add no separate restart or sender matrix").
- Note: existing subtest name `deepseek-and-grok-platforms` (`:304`) tests only DeepSeek. No existing test depends on the Grok/TypeSafe fallback.
- Caveat (not verified): after the change, auto-inspection on a Grok/TypeSafe account gets a Go error before transport instead of a 401 HTTP response from `api.openai.com`. Both are failures; the exact inspection outcome mapping for the two failure shapes was not traced end-to-end.

---

## H1 — Normal-verdict recovery writes `model_mapping` on Ollama Cloud

### Evidence

- `CC/patches/0005-inspection.patch:1404-1438` (`PersistCodexInspectionVerdict`): degraded branch guarded at `:1407` (`... && !account.IsOllamaCloud()`); normal branch `:1422-1437` restores `removed` names as identity entries without an Ollama guard.
- Spec `.trellis/spec/backend/native-inspection.md:217-230`: line 220 ("Skip `model_mapping` edits for Ollama Cloud accounts ...") sits inside the **removal** paragraph (`:217-226`), next to "Skip absent entries and automatic-passthrough accounts" (`:219`). The **recovery** paragraph (`:228-231`) says: "restore names from the saved removal list. Use that list even after global configuration changes or switch-off." The passthrough skip is also removal-only in code (`:1407` only). So the current code matches the spec's structure: skips apply to removal, recovery always undoes saved removals.
- Line 220 was added by this sync (`git diff .trellis/spec/backend/native-inspection.md`: `+Skip model_mapping edits ...`).

### Reachability

- A non-empty `codex_eval_inspection_removed_models` on an Ollama Cloud account can only come from a degraded verdict written by a build **before** this sync (plugin `HEAD`, `git show HEAD:patches/0005-inspection.patch` has no `IsOllamaCloud` at `:1405`). Ollama Cloud existed before `v0.2.28` (`QE` `HEAD` patch has 29 `ollama` references; `.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/v0228-rebase-audit.md:202` "unchanged from `v0.2.27`"), so older builds did inspect Ollama Cloud accounts (`isInspectionSupportedAccount`, `0005:1098-1103`, accepts all API-key accounts).
- For that legacy degrade to remove anything, the Ollama Cloud mapping had to contain identity entries for the configured removal names (defaults are OpenAI names `gpt-6.1-sol`, `gpt-6-sol`, ..., `0005:941`), and the evaluation (raw model name, no mapping, `0004:200-201`) had to complete and classify as degraded. This is very unlikely in practice.
- The harmful case in the candidate (empty mapping + `extra.allowed_models` + pending removals) also needs an admin to clear the mapping after the legacy degrade. A legacy degrade never leaves the mapping empty: it inserts `{"blacklist":"blacklist"}` (`0005:1418-1420`).

### Objection 2 — verified, with a structural consequence the candidate missed

- **Guarding recovery strands legacy state.** If an Ollama Cloud account was degraded by an older build and holds `{"blacklist":"blacklist"}`, the current recovery branch removes the placeholder and restores the admin's original names (`0005:1427-1435`). With the candidate guard, recovery never runs: the placeholder stays, `ollamaCloudOutboundModelNames` (`U/service/account_ollama_cloud_pricing_gate.go:146-151`) returns `["blacklist"]`, the account serves nothing, and every later admin save fails the pricing gate. The candidate makes the legacy case worse.
- **Pricing is still enforced at request time.** `U/service/openai_gateway_ollama_cloud_pricing_preflight.go:212-232` rejects unpriced outbound models before upstream I/O, independent of how the mapping was written.
- **Single-guard structure (if the user still wants the guard):** convert `switch verdict {` to a tagless switch with one Ollama case first. No re-indent, guard exists once, spec line 220 stays true:
  ```diff
  -	switch verdict {
  -	case codexeval.InspectionVerdictDegraded:
  -		// Skip model_mapping edits for Ollama Cloud to preserve its pricing gate.
  -		if settings.ControlModels && !account.IsOpenAIPassthroughEnabled() && !account.IsOllamaCloud() {
  +	switch {
  +	case account.IsOllamaCloud():
  +		// Skip model_mapping edits for Ollama Cloud to preserve its pricing gate.
  +	case verdict == codexeval.InspectionVerdictDegraded:
  +		if settings.ControlModels && !account.IsOpenAIPassthroughEnabled() {
  ...
  -	case codexeval.InspectionVerdictNormal:
  +	case verdict == codexeval.InspectionVerdictNormal:
  ```
  Net **+1** line, 0 helpers. The verdict still persists through the `!changed` path (`:1439-1453`). This option still has the stranding consequence above and also requires a spec edit of the recovery paragraph (`:228-231`).

### Final recommendation (H1)

- **No change** (true severity Low). This needs a user product decision only if the user wants Ollama Cloud recovery to stop restoring legacy removals. Then use the tagless-switch form, accept the stranding consequence, and add a spec sentence in the recovery paragraph.
- Regression test if the guard is approved: `CC/tests/test_service_codex_inspection_models_test.go` (`TestCodexInspectionModelSkips`, `:158-186`): Ollama Cloud, `extra.codex_eval_inspection_verdict = "degraded"`, `codex_eval_inspection_removed_models = ["gpt-6.1-sol"]`, no mapping; `InspectionVerdictNormal` writes verdict only (`mapping == nil` passed to the writer).

---

## M1 — `MistralQuotaCell.vue` leaves `loading = true`

### Evidence (`MP/patches/0006-admin-ui.patch`)

- `probe()` `:347-376`: `isCurrent()` (`:354-355`) checks `current === generation && accountID === props.account.id && conn === connectionKey.value && snap === snapshotKey.value`. `finally` `:374`: `if (isCurrent()) loading.value = false`.
- `watch([id, connectionKey, updated_at])` `:393-401`: on id/conn change it does `generation++` and `loading.value = false`.
- `watch(snapshotKey)` `:402-405`: no `generation++`, no `loading` reset.
- `onBeforeUnmount` `:387-389`: `generation++`.
- Defect real: a same-id, same-connection snapshot change while a probe is in flight makes `snap !== snapshotKey.value`, so `finally` skips the reset and `probe()` returns at `:348` forever.

### Objection 3 — verified: a 0-line fix is enough

Change `:374` to compare only the generation:

```diff
   } finally {
-    if (isCurrent()) loading.value = false
+    if (current === generation) loading.value = false
   }
```

Check of every path:
| Path | `generation` | Result with fix |
|---|---|---|
| Snapshot change (same id/conn) | unchanged | old probe `finally` clears `loading`; stale data dropped by `isCurrent()` at `:363` / `:372` |
| id or connection change | `++` in watcher, watcher sets `loading=false` | old `finally` skips (no overwrite of a newer probe) — same as today |
| A new probe started after the id/conn reset | newer value | old `finally` skips; new probe owns `loading` |
| Unmount | `++` | old `finally` skips — same as today |

- Net **0** (+1/-1). Helpers 0. The candidate's +3 lines (`generation++`, `error=null`, `loading=false` in the snapshot watcher) are redundant.
- Residual (pre-existing, negligible): during the in-flight window, `maybeAutoProbe()` from the snapshot watcher sets the 5-minute debounce (`:382`) and then `probe(false)` returns at `:348`. A changed snapshot is normally fresh, so `snapshotIsStale()` (`:337-340`) usually stops the auto-probe first.
- Regression test (`MP/tests/test_mistral_account_ui.test.ts`, next to `:266-275`): deferred `queryQuota`; click probe; `setProps` with the **same id** and a changed snapshot (`mistral_vibe_used_percent: 40`, fresh `mistral_usage_updated_at`); `settle(quotaResult(99))`; `flushPromises()`; expect bars from the new snapshot (stale reply dropped) and the probe button not `disabled`; a second click calls `queryQuota` again.

---

## M2 — SQL `LIKE 'apikey_quota_%'`

### Evidence

- SQL: `QE/patches/quota-extension.patch:464,472,475,476,611,612,640,641`. Go: `:282,532,537,1846` (`strings.HasPrefix(..., "apikey_quota_")`).
- Every writer of `temp_unschedulable_reason` (`U/repository/account_repo.go:2568-2577` `SetTempUnschedulable`, 24 call sites in `U/service`) writes a code-generated prefix:
  - JSON payloads starting with `{` (`U/service/ratelimit_service.go:2949-2955,3066-3069`, `account_scheduling_threshold_reason.go:40-57`);
  - fixed text prefixes: `"OAuth 401: "` / `"Authentication failed (401)..."` (`ratelimit_service.go:510-512`), `"OpenAI 403 temporary cooldown ..."` (`:1109`), `cn_balance_low: ` (`ratelimit_cn_providers.go:30,100-104`), `"token refresh retry exhausted:"`, `"grok payment required"`, `"grok free usage exhausted"` (`account_test_service.go:1249,1262`);
  - quota-extension's own `apikey_quota_*` reasons (`QE/patches/quota-extension.patch:459,539,1297-1310`).
  Upstream text appears only after a fixed prefix or inside JSON. No upstream, Mistral, Gemini, or codex-candy-eval writer starts a reason with `apikey?quota?`. The only fallback that returns raw message text (`json.Marshal` failure in `account_scheduling_threshold_reason.go:45-48`) returns a normalized code-built message.
- No admin handler input for `temp_unschedulable_reason` was found (`U/handler/dto/types.go:248,377` are response DTO fields).
- Upstream uses the same idiom: `U/repository/account_repo.go:1365` `temp_unschedulable_reason LIKE 'token refresh retry exhausted:%'`.

### Objection 5 — verified

- No real reason value can be wrongly matched. True severity: **Informational**.
- Candidate (`starts_with`, 8 lines) diverges from the upstream `LIKE` idiom and breaks `QE/tests/test_account_repo_quota_test.go:402-403`.
- **Recommendation: no change.** 0 lines.

---

## M3 — `resetMistralQuota` two calls and full `model_rate_limits` wipe

### Evidence

- `MP/patches/0005-quota-account-policy.patch:880-890`:
  ```go
  // resetMistralQuota resets the local quota counters and clears the Mistral
  // budget snapshot and wallet holds in one repository call.
  func (s *adminServiceImpl) resetMistralQuota(ctx context.Context, id int64) error {
      if err := s.accountRepo.ResetQuotaUsedAndClearRateLimitCooldown(ctx, id); err != nil { return err }
      if resetter, ok := s.accountRepo.(mistralQuotaRepository); ok { return resetter.ClearMistralQuotaState(ctx, id) }
      return nil
  }
  ```
- `0005:309-311`: `// ClearMistralQuotaState removes the Mistral managed keys and all model rate limits for ResetAccountQuota.` SQL `:317` ends with `- 'model_rate_limits'`.
- Test asserts the full wipe: `MP/tests/test_account_repo_mistral_quota_test.go:180-183` (`UPDATE accounts SET extra = .*- 'model_rate_limits'`).
- Design intent: `.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/reuse-and-structural-v47.md:117` "**B3**: Clear `MistralManagedExtraKeys` inside `ResetAccountQuota` (atomically or cleanly alongside clearing `model_rate_limits`)."
- Upstream precedent for the full wipe: `U/repository/account_repo.go:2709-2716` `ClearModelRateLimits` (`extra - 'model_rate_limits'`), called by `ClearAccountError` (`U/service/admin_account.go:1588-1612`) and `RateLimitService.ClearRateLimit` (`ratelimit_service.go:2262-2269`).
- Upstream precedent for multi-call resets: `ClearAccountError` runs 5 sequential, separately committed repository calls (`admin_account.go:1601-1612`).
- Upstream `ResetQuotaUsedAndClearRateLimitCooldown` (`U/repository/account_repo.go:4191-4216`) uses `r.sql` directly (not transaction-aware) and only logs outbox failures.
- `sub2api-quota-extension` patches that same SQL: `QE/patches/quota-extension.patch:627-644` adds removal of 13 `apikey_quota_*` keys and clears `apikey_quota_%` temp pauses.

### Objection 4 — verified

1. **The full wipe is intended design** (B3 note, the comment on `ClearMistralQuotaState`, and the test at `:180`). It matches upstream's `ClearModelRateLimits` semantics. It is broader than upstream `ResetAccountQuota` for other platforms, which does not touch `model_rate_limits`. Whether a Mistral quota reset should keep non-Mistral per-model holds is a **product decision**. If the user wants to narrow it, the existing helper does it with 0 net lines (`0005:98-107` `mistralQuotaCleanupSQL` strips only Mistral keys and `mistral:*` scopes):
   ```go
   "UPDATE accounts SET extra = "+mistralQuotaCleanupSQL("extra")+", updated_at = NOW() WHERE id = $1 AND deleted_at IS NULL",
   ```
   and update the regex at `MP/tests/test_account_repo_mistral_quota_test.go:180`.
2. **The candidate `ResetMistralQuota` is structurally wrong.** It copies upstream SQL (duplicated upstream logic). When both plugins are installed, it drops the quota-extension additions (`apikey_quota_*` keys and `apikey_quota_*` pauses stay after a Mistral reset). The candidate's own caveat (`final-check-t3h7-verification.md:289`) admits this. A service-level transaction cannot make the two calls atomic without editing upstream, because the upstream function ignores the context transaction.
3. **Non-atomic partial reset:** if call 2 fails, counters are reset and Mistral snapshot keys remain. A retry is idempotent. Double outbox/snapshot sync is harmless. True severity **Low**.
4. **The only clear defect is the false comment** "in one repository call".

### Final fix (M3)

`MP/patches/0005-quota-account-policy.patch:880-881`:

```diff
-// resetMistralQuota resets the local quota counters and clears the Mistral
-// budget snapshot and wallet holds in one repository call.
+// resetMistralQuota resets the local quota counters. Then it clears the
+// Mistral budget snapshot and all model rate limits.
```

- Net **0** (2 lines rewritten). Helpers 0. No test change.

---

## L1 — `acpTapReader.Read` case order

### Evidence (`MP/patches/0003-runtime-session.patch`)

- `:176-180`: the upstream request context `ctx` is derived from `step.ctx` and cancelled by `context.AfterFunc(r.Context(), cancel)`.
- `:277-285`: `step.ctx.Err()` -> ctx error; `err == io.EOF` -> `errACPUpstreamTruncated`; `reqCtx.Err()` -> `errACPEgressAborted`.
- Consumers: `finish` (`:333-344`) skips redaction for both sentinels; `mistralSafeTurnError` (`MP/patches/0004:910-919`) passes both through unchanged; `forwardViaMistralACP` (`0004:778-786`) logs and closes the pipe with the same call for both. No retry, billing, status, or failover branch distinguishes them. Only the log/error text differs.

### Objection 6 — verified

- **No behavior change** (retry, billing, status, logs other than the text).
- When `reqCtx` is cancelled, the `AfterFunc` cancels the upstream request context, so the upstream body read normally returns `context.Canceled` (not `io.EOF`), and the current order already returns `errACPEgressAborted`. A clean `io.EOF` before `[DONE]` means the upstream body ended first. In that race, "upstream truncated" is the factually correct label. Swapping the cases would label a real upstream truncation as a worker abort.
- The cited spec line (`.trellis/tasks/12-02-mistral-vibe-acp-plugin/implement.md:311`) describes the cancellation-error mapping; it does not require relabeling a clean upstream EOF.
- **Recommendation: no change.** True severity: none.

---

## M-LIVE (all) — facts that hold without the remote deployed build

The live run used a remote Sub2API (`omp` config `mistral-custom`, redacted host). Its build and the account `account_mode` are unknown.

| Conclusion | Holds regardless of remote build? | Needs remote fact |
|---|---|---|
| Local patch code sums all 2xx attempts into the client `usage` (`0003:2031-2049`, `0004:789-797`) | Yes (local code fact) | — |
| The live turns used the ACP lane | High confidence: the model's visible text mentions TypeScript template-string backtick errors (`t3h8` transcript `:17`, `:136`), which only `run_typescript` (ACP) can produce | Exact `account_mode`, server log `attempts` count per spike turn |
| The 2x/3x spikes come from the summation | Consistent with the code; not proven | Remote build contains the summing `sealStep`; server logs |
| `omp` rewrites ACP tool IDs (`call_<12hex>_<n>` -> 9 chars) | Yes (client fact, verified in local `omp 19.5.1` binary) | Remote build still emits `call_` IDs |
| `vibe_http` random ID prefix busts cache | Yes in code | Whether the live account uses `vibe_http`/`payg` at all (evidence says ACP) |
| `search_tool_functions` causes extra attempts | Not evidenced anywhere | Server/ACP logs showing the calls |
| Cause of `"Upstream response stream was interrupted"` (`05:20:54`) | Unknown | Server log `Mistral ACP turn failed` error text |

### M-LIVE-1 — client `usage` inflation

Evidence:
- `sealStep` sums usage over all 2xx attempts (`MP/patches/0003:2031-2049`); `forwardViaMistralACP` emits it to the client (`0004:789-797`).
- Billing: every Mistral entry defers `finalizeMistralForward` (`0004:174-184`, `:2295-2302`, `:2315-2320`); it runs after upstream finishes parsing the synthetic SSE and overwrites `out.Usage` with `turn.usage` when `turn.usageKnown` (`0004:947-949`). When the client value differs from the sum, `turn.usageKnown` is true, so **upstream does not bill from the SSE `usage`**. Billing stays summed.
- ACP output visible to the client includes text/reasoning chunks from all attempts (`0004:723-775`), but not internal `run_typescript` code.

`completion_tokens` question:
- The last attempt's `prompt_tokens` already contains the earlier attempts' output as Vibe's internal history. Last `prompt + completion` is the best single estimate of the final context, and it is one self-consistent upstream response.
- Summed `completion_tokens` adds earlier visible output a second time (it is already inside the last prompt) and adds internal tool-code tokens. Last-only `completion_tokens` under-reports the client's local cost display; server billing is not affected. Using the last 2xx attempt for all three fields is the cleanest rule. The client-cost display difference is a minor product note, not a blocker.

Cleaner structural point:
- `acpTurnResult.usage` must stay the billing sum, and adding a field would add struct surface. The emit site in `forwardViaMistralACP` is the single consumer, so pick the last measured 2xx attempt inline there. No helper (the candidate helper `mistralACPClientUsage` would be a single-call helper). The `min(cached, prompt)` clamp is a stacked guard: one upstream response already has `cached <= prompt`.
- `mistralACPFinishReason` (`0004:637-657`) has a similar backward scan, but it must stay because tests call it directly (`MP/tests/test_mistral_service_test.go:489-491`, `test_mistral_acp_runtime_test.go:281,378,437,466`) and it ignores `UsageKnown`.

Final fix (`MP/patches/0004-gateway-forwarding.patch:789-797`):

```diff
 		var usage map[string]any
 		if result.usageKnown {
+			// Report the last measured attempt. Billing keeps the sum of all attempts.
+			u := result.usage
+			for i := len(result.attempts) - 1; i >= 0; i-- {
+				if a := result.attempts[i]; a.StatusCode >= 200 && a.StatusCode < 300 && a.UsageKnown {
+					u = a.Usage
+					break
+				}
+			}
 			usage = map[string]any{
-				"prompt_tokens": result.usage.InputTokens, "completion_tokens": result.usage.OutputTokens,
-				"total_tokens":          result.usage.InputTokens + result.usage.OutputTokens,
-				"prompt_tokens_details": map[string]any{"cached_tokens": result.usage.CacheReadInputTokens},
+				"prompt_tokens": u.InputTokens, "completion_tokens": u.OutputTokens,
+				"total_tokens":          u.InputTokens + u.OutputTokens,
+				"prompt_tokens_details": map[string]any{"cached_tokens": u.CacheReadInputTokens},
 			}
 		}
```
- Net **+8** lines (comment included; +7 without the comment). Helpers 0. Single-attempt turns are unchanged (last == sum).
- Regression test (`MP/tests/test_mistral_service_test.go`): a two-attempt result (`200`: prompt 160 / cached 0 / out 10; `200`: prompt 162 / cached 160 / out 12) -> client SSE `usage` `prompt_tokens=162`, `cached_tokens=160`, `total_tokens=174`; `finalizeMistralForward` result `Usage{InputTokens: 322, OutputTokens: 22, CacheReadInputTokens: 160}`.

Optional, independent cleanup — `observeACPChunk` reuse (`0003:2905-2942`):
- `extractOpenAIUsageFromJSONBytes` (`U/service/openai_gateway_response_handling.go:1463-1487`) -> `openAIUsageFromGJSON` (`:1737-1777`) keeps `InputTokens = prompt_tokens` (no cached subtraction), so the semantics match the hand decode. It adds top-level `cached_tokens` / `prompt_cache_hit_tokens` (`:1786-1802`) and returns `ok=false` for `usage: null`, which matches `event.Usage != nil`.
- This is a real redundancy cut: remove the 8-line `Usage *struct{...}` and replace `if event.Usage != nil { observed := OpenAIUsage{...}` with `if observed, ok := extractOpenAIUsageFromJSONBytes(data); ok {`. Net about **-8**. The `json.Unmarshal` for `id`/`model`/`choices` stays, so each chunk is parsed twice (small CPU cost).
- No live benefit is evidenced: local live logs show the upstream reports `prompt_tokens_details.cached_tokens` already (non-zero `cache_read_tokens` in `scratch/live-v0229-usage-logs.json`). Treat it as cleanup, not as a live fix.

### M-LIVE-2 and M-LIVE-3(a) — two 9-char tool-ID generators

Evidence:
- HTTP lane: `MP/patches/0004:1512-1529` picks a fresh `crypto/rand` 4-byte prefix per request (`m<4 rand><4 seq>`, base62 `mistralBase62Alphabet` at `0004:1054`) and remaps every history `tool_call.id` (`:1612`) and `tool_call_id` (`:1645-1653`). This changes prompt bytes from the first tool call on every request. The upstream does prefix caching (non-zero `cache_read_tokens` in local live logs), so the cost is real for `vibe_http`/`payg`.
- ACP lane: `0003:538` `s.callPrefix = "call_" + token[:12] + "_"`; `0003:807` `ID: s.callPrefix + seq`; `resumeMatches` requires exact ID equality (`0003:1558-1560`). `token[:12]` exposes 48 of the 256 bits of the loopback MCP Bearer token in client-visible IDs (the MCP route also needs the 256-bit path capability; practical risk negligible).
- **Client rewrite verified (not assumed)** in the local `omp 19.5.1` binary: the compat function `lt(e, o)` is
  ```js
  function lt(e, o) { if (!o) return e; let n = e.replace(/[^a-zA-Z0-9]/g, "");
    if (n.length < 9) { n = n + "ABCDEFGHI".slice(0, 9 - n.length); } else if (n.length > 9) { n = n.slice(0, 9); } return n; }
  ```
  and it is applied with `n.requiresMistralToolIds` to assistant `tool_calls[].id` and `tool.tool_call_id` (binary offsets ~`172348865`, ~`172351544`; history normalizer `qt`/`aLn` at ~`172341277` uses max length 9 and duplicate suffix `"dup"`). So `call_<12hex>_0` becomes `call<5hex>`: resume can never match, and all calls of one batch collapse to the same 9 characters before `omp` de-duplicates them. A valid 9-char alphanumeric ID passes through unchanged. The rewrite is deterministic, not random.

Objection — one shared rule: yes. Both lanes need "a valid `[0-9A-Za-z]{9}` ID derived deterministically from a seed":
- HTTP: seed = original client ID (keep a valid, not-yet-used 9-char ID verbatim; otherwise hash the original, adding `#<n>` on collision).
- ACP: seed = `s.mcpToken + ":" + seq` (no token bytes exposed).
One shared function (sha256 -> 9 base62 characters, reusing `mistralBase62Alphabet`) with **2 callers** is justified under the "no single-call helper" rule. It removes `crypto/rand` from `mistral_http.go` and the `callPrefix` field (`0003:1103`, `:538`). The candidate designs (HTTP `usedWireIDs` hash loop + separate ACP 5+4 encoding) are two generators for one rule.
- Estimated net: about +2 lines across `0003` + `0004` (estimate only; not compiled).
- Regression tests: HTTP — a valid ID (`Ab12Cd34E`) is sent unchanged on two turns; `call_abc` maps to the same 9-char ID on two separate `buildMistralHTTPPayload` calls and is still restored by the response normalizer (`MP/tests/test_mistral_service_test.go:119-160`). ACP — emitted IDs match `^[0-9A-Za-z]{9}$`, are unique per batch, and contain no MCP token substring; a continuation that echoes the IDs resumes.
- Severity: M-LIVE-3(a) Medium (every `omp` tool continuation cold-starts). M-LIVE-2 Medium for cache cost only; not shown to affect the observed live session.

### M-LIVE-3(b) — random `acpToolGroup` alias

Evidence:
- `0003:461-468` `acpToolGroup(requestID)`; `0004:235` `requestID: uuid.NewString()` per turn; the alias is printed in `<sub2api_tool_catalog>` (`0003:548-566`), so every cold start changes the prompt after `request.system`.
- History: `.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/concrete-code-blueprint-v0227.md:762` "Give every request a distinct alias. The prior benchmark reproduced cross-session header replacement with shared aliases." `acp-parity-and-perf-v320.md:36`: the race is in Vibe's process-level `LocalRuntimeHost._mcp_catalog` (`_host.py:1082,4619`) under `2×8` sessions per worker; fix = 1 active request lifecycle per worker. `acp2api-survey-and-plan-a-v2.md:28`: each `session/new` builds a fresh `AgentManager`/`AgentRegistry`.

Verdict:
- The concurrent race is gone with one session per worker. But the task research does **not** show that Vibe removes the alias entry from the process-level `_mcp_catalog` when a session closes. With a constant alias, the next sequential session in the same worker process could reuse a stale catalog entry (old Bearer header or old tool list), which is the same "header replacement" class. **"No remaining purpose" is not confirmed.**
- Needed fact before approval: Vibe 3.2.0 source for catalog cleanup on session close, or a local test of two sequential sessions in one worker with a constant alias, a rotated token, and different tool sets.
- If confirmed safe: the candidate (delete `acpToolGroup`, use constants) is −7 lines.

### M-LIVE-3(c) — `acpParkTTL` 30s -> 50s

Evidence:
- `0003:865` `acpParkTTL = 30 * time.Second`; `0003:2676` park timer.
- Vibe budget: `max_elapsed_ms=60000` per TypeScript program; "Approval and hook waits pause the elapsed-time clock" (`.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/vibe-full-protocol-v320.md:1357-1364`). MCP `tools/call` I/O is not listed as a pause, so parked time counts (medium confidence; inferred from that list).
- `acp2api-survey-and-plan-a-v2.md:18`: a resumed program that hits `ProgramBudgetExceeded` triggers terminal cleanup and a cold replay.

Verdict: at 30s, a program may use up to 30s before its MCP call and still resume inside 60s. At 50s, the margin drops to 10s, so resumes of programs that ran more than 10s before the call fail with `ProgramBudgetExceeded`, which costs an extra attempt or a cold replay. The benefit (longer client tool runs) is not measured. **Speculative and risky — no change.**

### M-LIVE-4 — `search_tool_functions` as root cause

Evidence:
- `0003:109` keeps `run_typescript` and `search_tool_functions`; `0003:548` tells the model "NEVER call search_tool_functions"; `answerCallback` allows both (`0003:2885`).
- `search_tool_functions` appears **0 times** in the `t3h8` transcript (`scratch/t3h8-live-mistral-custom-transcript.txt`), 0 times in `~/.omp/logs/omp.2026-12-13.58903.log`, and 0 times in all scratch `live-*` logs and reports.
- The visible retry cause in the transcript is TypeScript template-literal backtick errors (`:17` "模板字符串中的反引号转义出错了", `:136` "反引号破坏了模板字符串").
- Why it was kept: task research records the keep decision but no explicit reason (`acp2api-survey-and-plan-a-v2.md:27`, `v5-plan-part1-architecture.md:100`, `dsh-mistral-pool-reference.md:66` permission list). The chosen mitigation is the inline catalog: `dsh-mistral-pool-reference.md:67` "Prevents extra `search_tool_functions` LLM round-trips on fresh sessions". The existing filter test keeps only `run_typescript` from `bash` + `run_typescript` input (`MP/tests/test_mistral_acp_runtime_test.go:422-424`).

Verdict:
- The `search_tool_functions` root cause is **speculative**. Removing it from the wire `tools` does not stop Vibe from running its own tool if the model calls it by name, and the upstream reaction to a call of an undeclared function was not checked. **No change.**
- The evidenced driver is backtick handling in `run_typescript`. A one-clause hint in the catalog is prompt engineering with no measured effect: product decision or experiment, not a structural fix.

---

## Open facts the user must supply

1. Remote Sub2API: plugin build or commit of `sub2api-mistral-provider` deployed, and whether it has the egress-race fix.
2. `account_mode` (`vibe_acp` / `vibe_http` / `payg`) of the account that serves `deepseek-v4-1-flash-1017`.
3. Server logs for the spike turns (`Mistral ACP turn completed`, field `attempts`) and for `05:20:54` (`Mistral ACP turn failed`, error text).
4. Product decisions: (a) Grok evaluation via the `x.ai` default (feature, 0-net form above); (b) TypeSafe in evaluation scope at all; (c) H1 Ollama Cloud recovery policy; (d) Mistral reset scope for non-Mistral `model_rate_limits`.
5. M-LIVE-3(b) safety evidence: Vibe `_mcp_catalog` cleanup on session close.

## Caveats / Not Found

- Read-only audit: no build or test was run. Net-line counts for M-LIVE-2/3(a) are estimates.
- C1: the inspection outcome for "Go error before transport" vs "401 response" was not traced end-to-end.
- H1: the exact likelihood that legacy Ollama Cloud accounts hold pending removals cannot be measured without production data.
- `omp` behavior was read from the compiled `omp 19.5.1` binary (minified names); the client version during the live run is assumed to be this local install (`/opt/homebrew/bin/omp` -> `19.5.1`; local live tests in `scratch/live-v0229-fix-usage-logs.json` record user agent `omp/19.5.1`). The live log itself does not print the version.
- Vibe MCP clock semantics for `tools/call` are inferred from the documented pause list, not from Vibe source.
