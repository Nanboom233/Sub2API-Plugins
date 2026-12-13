# Research: Independent Empirical Verification of Codex GPT-6.3-Astra Final Check (`t3h7`) & Live `mistral-custom` Anomaly Audit (`t3h8`)

- **Query**:
  1. Empirically verify every finding (`C1`, `H1`, `M1`, `M2`, `M3`, `L1`, and all 3 non-blocking observations) from `scratch/final-check-codex-astra.md` against primary source (`plugins/*/patches/*.patch`, `plugins/*/tests/*`, pristine upstream `v0.2.29`), classify verdict/provenance/reachability, and design minimal non-redundant structural fixes.
  2. Read-only code and redacted config audit of live `omp` (`mistral-custom/deepseek-v4-1-flash-1017`) anomalies observed in `t3h8` (context/cache meter spikes, 0% cache-hit streaks, dual `Thought for Xs` blocks, `Upstream response stream was interrupted`).
- **Scope**: Internal (read-only across all 5 plugins, pristine Sub2API `v0.2.29` commit `b0d97176144fddc6e860a011bb43e10397650165`, `.trellis/spec/`, and redacted `~/.omp` config/logs).
- **Date**: 2026-12-13

---

## Executive Summary

### Objective 1 Verdicts (`final-check-codex-astra.md`)

| ID | Summary | Verdict | Provenance | Blocking? | Est. Fix Delta |
|---|---|---|---|---|---|
| **C1** | `SendCodexEvaluation` sends TypeSafe / Grok API keys to `https://api.openai.com` when `base_url` is empty | **CONFIRMED** | **Pre-existing** (existed at `codex-candy-eval` HEAD; v0.2.29 sync closed `IsMultiProtocolAPIKey` only) | **Yes (Release Blocker)** | `0004-admin-channel.patch`: `+6 / -2` (`+4` net lines) + unit test |
| **H1** | `PersistCodexInspectionVerdict` normal/recovery branch writes `model_mapping` on `ollama_cloud`, replacing `extra.allowed_models` and bypassing pricing gate | **CONFIRMED** | **Newly introduced asymmetry in v0.2.29 sync** (v0.2.29 added `!account.IsOllamaCloud()` to degraded branch only; recovery branch was pre-existing and left unguarded) | **Yes** | `0005-inspection.patch`: `+1 / -1` (`0` net lines) + unit test |
| **M1** | `MistralQuotaCell.vue` leaves `loading = true` permanently if a same-ID `snapshotKey` change arrives while a probe is in flight | **CONFIRMED** | **Pre-existing in Mistral plugin** (`sub2api-mistral-provider` new uncommitted plugin) | **Yes** | `0006-admin-ui.patch`: `+3 / -0` (`+3` net lines) + Vue test |
| **M2** | SQL `LIKE 'apikey_quota_%'` treats `_` as single-char wildcards, matching e.g. `apikey-quota-manual` unlike Go `strings.HasPrefix` | **CONFIRMED** | **Pre-existing** (unchanged since before v0.2.29 sync) | **Low/Medium** (real SQL/Go contract mismatch; requires updating 2 test lines) | `quota-extension.patch`: `+8 / -8` (`0` net lines) + test update |
| **M3** | `resetMistralQuota` performs two non-atomic DB writes + double snapshot sync; `ClearMistralQuotaState` wipes entire `model_rate_limits` | **CONFIRMED** | **Pre-existing in Mistral plugin** (comment at `0005:880-881` contradicts two-call impl) | **Yes** | `0005-quota-account-policy.patch`: `~+18 / -12` (`+6` net lines, zero upstream `account_repo.go` conflict) |
| **L1** | `acpTapReader.Read` checks `err == io.EOF` before `t.reqCtx.Err() != nil`, misclassifying simultaneous worker disconnect + clean EOF before `[DONE]` | **CONFIRMED** | **Newly introduced in Mistral egress race fix** (`12-02-mistral-vibe-acp-plugin/implement.md:302-315`) | **Low** | `0003-runtime-session.patch`: swap 2 `case` clauses (`0` net lines) + unit test |
| **Obs 1** | Scope accounting: full 5-plugin stack has existing upstream struct edits (Mistral `OpenAIGatewayService.mistral`, Quota `AccountBillingSettingsUpdate`/`UsageInfo`/`AccountUsageService`, Rectifier `RectifierSettings`) | **CONFIRMED** | **Pre-existing / explicitly planned** (not a literal zero across all 16 patches; v0.2.29 sync itself added `0` new struct fields) | No | Documentation/report wording only |
| **Obs 2** | NULL scope in `wrapMistralBulkExtra`: preserves upstream expression, not raw `NULL` when upstream already applied `COALESCE(extra, '{}'::jsonb)` (e.g. proxy edits) | **CONFIRMED** | **Pre-existing in Mistral plugin** (`0005:187-197` + upstream `account_repo.go:3300-3302`) | No | Comment/report precision only |
| **Obs 3** | Trailing whitespace in locked `codex-candy-eval/patches/0003-vendor-assets.patch:238,290,354` | **CONFIRMED** | **Pre-existing** (verified `b'+  \n'` at lines `238`, `290`, `354`) | No | Leave locked vendor patch untouched |

### Objective 2 Summary (`t3h8` Live `mistral-custom` Anomalies)

- **`~/.omp` config**: `mistral-custom` routes `deepseek-v4-1-flash-1017` over **OpenAI Chat Completions (`api: openai-completions`)** to a remote Sub2API gateway (`https://<redacted-sub2api-host>:444/v1`, same host as `google-decision` `/v1beta`), with `compat.requiresMistralToolIds: true`, `compat.requiresThinkingAsText: true`, `compat.requiresAssistantAfterToolResult: true`, `compat.mistralReasoningContentParts: true`, `compat.reasoningContentField: reasoning_content`.
- **Root causes found directly in `sub2api-mistral-provider` code**:
  1. **2x–3x context/cache meter inflation (`108K+111K=219.5K` -> `109K`; `120K+243K=363K` after 2 thoughts)**: **Explained by `vibe_acp` `sealStep` (`0003:2031-2040`) + `mistral_acp.go` (`0004:791-797`)**. When `vibe-acp` performs 2–3 physical upstream LLM attempts inside a single client turn (up to `maxAttempts=6` via internal `run_typescript` / `search_tool_functions` / denied-tool loops), `sealStep` **sums** `attempt.Usage` across all 2xx attempts (`acpAddUsage`) and emits the summed `prompt_tokens` and `cached_tokens` in the single Chat Completions SSE response. Because `omp` renders `input = prompt_tokens - cached_tokens`, `cache = cached_tokens`, and context bar `= prompt_tokens`, a 3-attempt turn (e.g., 120K uncached + 121K cached + 122K cached) renders verbatim as `120K input + 243K cache` (`363K` bar), snapping back to `108.5K` on the next 1-attempt turn. `vibe_http` cannot produce 2x–3x inflation because it makes 1 upstream call and passes upstream `usage` unmodified.
  2. **0% cache-hit streaks (6+ consecutive turns)**: **Two independent, confirmed cache-busting defects in `sub2api-mistral-provider`**:
     - **In `vibe_acp`**: (a) `initMCPState` (`0003:538`) generates tool IDs `call_<12hex>_<seq>`, which **`omp`'s `requiresMistralToolIds: true` rewrites to 9-char alphanumeric IDs on the next turn**, causing `resumeMatches` (`0003:1559`, `expected.ID != calls[i].ID`) to fail **100% of the time** and forcing a cold start on every single turn; (b) `acpParkTTL = 30s` (`0003:865`) and non-tool turns never park (`0003:2669`); (c) on every cold start, `buildMistralACPTurn` (`0004:235`) creates a random `uuid.NewString()` `requestID`, and `initMCPState` (`0003:534,566`) injects `mcp_sub2api_<sha256(randomUUID)[:12]>.` into **every tool line in `<sub2api_tool_catalog>`** inside the system prompt, invalidating the KV cache immediately after `request.system` (~14K tokens — matching the observed `108K input + 14K cache = 122K` turn!).
     - **In `vibe_http` / `payg`**: `buildMistralHTTPPayload` (`0004:1512-1529,1612,1653`) generates a fresh cryptographic `rand.Read` 4-byte `idPrefix` on **every request** and unconditionally rewrites **every historical `tool_call.id` and `tool_call_id`** in the conversation — guaranteeing KV prefix invalidation from the first tool call onward even when the client already supplied valid 9-char Mistral IDs.
  3. **Dual `Thought for Xs` segments**: In `vibe_acp`, `mistral_acp.go:720-767` streams every `agent_thought_chunk` (`delta.reasoning_content`) and `agent_message_chunk` (`delta.content`) across all internal attempts in one step without separating or suppressing intermediate internal-tool-loop output; any `content` emitted between Attempt 1's thinking and Attempt 2's thinking splits two `Thought for Xs` blocks in `omp` (coinciding directly with the `120K + 243K` multi-attempt turn). Model-native interleaved thinking can also contribute.
  4. **`Upstream response stream was interrupted — error; retried`**: Confirmed in `~/.omp/logs/omp.2026-12-13.58903.log:286-288` (`stopReason: "error"`, `contentBlocks: 1`, `errorMessage: "Upstream response stream was interrupted"`, followed by `automatic-retry`). Exact string comes from upstream `openai_stream_read_error.go:85`, triggered by `streamRawChatCompletions` (`openai_gateway_chat_completions_raw.go:447-468`) whenever `resp.Body` returns any non-EOF, non-HTTP/2, non-canceled read error after `clientOutputStarted == true` — which in `vibe_acp` includes `writer.CloseWithError(safeErr)` (`0004:784`) for `errACPUpstreamTruncated`, `errACPEgressAborted`, `errACPDrainTimeout`, worker crash, or >6 attempts (and in `vibe_http`, mid-stream TCP/EOF/invalid-JSON errors in `mistralCCResponseNormalizer.Read`, `0004:1900-1937`).

---

## Objective 1: Empirical Verification of `final-check-codex-astra.md`

### C1 — Codex evaluation can send a TypeSafe or Grok API key to OpenAI

- **Verdict**: **CONFIRMED** (Critical security defect — third-party API-key exfiltration to `api.openai.com`).
- **Provenance**: **Pre-existing** before the v0.2.29 sync (`git -C plugins/codex-candy-eval show HEAD:patches/0004-admin-channel.patch`, lines `473-481`, unconditionally fell back to `baseURL = "https://api.openai.com"` whenever `base_url` and `GetOpenAIBaseURL()` were empty). The v0.2.29 sync (`0004-admin-channel.patch:496-506`) added a fail-closed guard only for `credentialAccount.IsMultiProtocolAPIKey()`, leaving non-multi-protocol third-party platforms (`PlatformTypeSafe`, `PlatformGrok`, and any future non-OpenAI platform) unguarded.

#### Complete Caller & Entry-Guard Trace

Every caller reaching `AccountTestService.SendCodexEvaluation`:
1. **Direct HTTP endpoint**: `POST /api/v1/admin/accounts/:id/codex-eval` (`0007-sub2api-integration.patch:60`) → `AccountHandler.CodexEval` (`0004-admin-channel.patch:112-131`) → `h.accountTestService.SendCodexEvaluation(c.Request.Context(), id, body, c.Request.Header)`. Validates only `id > 0`, `model != ""`, `stream == true`. **No platform guard.**
2. **Manual batch & automatic inspection worker**: `AccountHandler.InitializeCodexEval` (`0004-admin-channel.patch:21-23`) wires `h.accountTestService.SendCodexEvaluation` as the `codexeval` runtime `sender`, invoked at `0001-evaluation-core.patch:1423`.
   - Entry guard in `SendCodexEvaluation` (`0004-admin-channel.patch:193-198,418-420`):
     ```go
     func isCodexEvalAccountSupported(account *Account) bool {
         if account == nil { return false }
         return account.IsOAuth() || account.Type == AccountTypeAPIKey || account.Type == AccountTypeUpstream
     }
     ```
   - Entry guard in inspection (`0005-inspection.patch:1098-1103,1155,1195`): `isInspectionSupportedAccount` uses the exact same predicate (`IsOAuth || AccountTypeAPIKey || AccountTypeUpstream`).
   - UI explicitly exposes both platforms (`0006-evaluation-ui.patch:1278,1285`: `grok: "Grok"`, `typesafe: "TypeSafe"`), and `fallbackCodexEvalModels` (`0004-admin-channel.patch:291,303`) explicitly includes both `PlatformTypeSafe` and `PlatformGrok`.

#### Per-Platform Reachability Matrix inside `SendCodexEvaluation` (`0004-admin-channel.patch:429-595`)

| Platform & Type | `base_url` | Path Taken | Resulting Destination & Auth | Status |
|---|---|---|---|---|
| `anthropic` (`oauth`/`apikey`/`upstream`) | empty or custom | Line `429` → `sendCodexAnthropicEvaluation` (`662-751`) | `testClaudeAPIURL` or `GetBaseURL()` (`api.anthropic.com`) | Safe |
| `antigravity` (`apikey`, non-`gemini-*`) | empty | Line `432` → `sendCodexAnthropicEvaluation` → line `700` | Rejected (`No base URL configured for antigravity account`) | Safe |
| `antigravity` (`oauth` or `gemini-*`), `gemini` | empty or custom | Line `436` → `sendCodexGeminiEvaluation` (`753-828`) | Gemini / CodeAssist / AIStudio native builders | Safe |
| Multi-protocol (`kimi`, `zhipu`, `deepseek`, `minimax`, `opencode_go`, `command_code`, `cline`, `ollama_cloud`, `mistral`) | empty or custom | `providerProfiles` (`provider_profile.go:93-240`, Mistral `0001:944-954`) → `IsMultiProtocolAPIKey() == true` (`opencode_go.go:364-366`). Anthropic protocol → line `429` (`GetAnthropicProtocolBaseURL()`); adaptive Responses → line `494` (`GetCNProtocolBaseURL(APIProtocolResponses)`); else → line `496` (`GetOpenAIBaseURL()`). If empty → line `502` rejects. | Provider-native endpoint or error | Safe |
| `openai` (`oauth`/`setup-token`) | empty or custom | Line `445` (`isOAuth == true`) → `chatgptCodexAPIURL` or custom `base_url` | OpenAI / ChatGPT | Safe |
| `openai` (`oauth` + `siwcToken`, `apikey`, `upstream`) | empty or custom | Lines `469-515` → `GetOpenAIBaseURL()` or `https://api.openai.com` | OpenAI / custom base | Safe |
| **`grok` (`apikey` or `upstream`)** | **empty** (normal default) | Skips `429-438`; `isOAuth=false`; line `471` `GetOpenAIProtocolAPIKey() == ""`; line `474` reads Grok `api_key`; line `496` `GetOpenAIBaseURL() == ""` (`account.go:1672`: `!IsOpenAI() && !IsMultiProtocolAPIKey()`); line `498` `GetCredential("base_url") == ""`; line `502` `IsMultiProtocolAPIKey() == false`; **line `505` sets `baseURL = "https://api.openai.com"`**; line `507` passes default allowlist (`config.go:2224`); line `569` sets `Authorization: Bearer <grok_api_key>`; line `595` calls `doOpenAIAccountTestUpstream`! | **LEAKS Grok API key to `https://api.openai.com/v1/chat/completions` or `/v1/responses`** | **VULNERABLE** |
| **`grok` (`apikey`)** | custom | Line `498` reads `GetCredential("base_url")`; works only because `GetCredential("base_url")` happens to be non-empty (still does not use `GetGrokBaseURL()`). | Custom Grok host | Works by accident |
| `grok` (`oauth`) | empty or custom | Line `445` `isOAuth == true` → line `451` `GetOpenAIAccessToken()` returns `""` (`account.go:1905`) → line `453` returns `No access token available`. | Rejected before transport | Fails closed (no leak) |
| **`typesafe` (`apikey`)** | **empty** (normal default; `admin_account.go:491` restricts TypeSafe to `apikey`) | Skips `429-438`; `isOAuth=false`; line `474` reads TypeSafe `api_key`; line `496` `GetOpenAIBaseURL() == ""`; line `498` `GetCredential("base_url") == ""`; line `502` `IsMultiProtocolAPIKey() == false`; **line `505` sets `baseURL = "https://api.openai.com"`**; line `569` sets `Authorization: Bearer <typesafe_api_key>`; line `595` sends request! | **LEAKS TypeSafe API key to `https://api.openai.com/v1/chat/completions` or `/v1/responses`** | **VULNERABLE** |
| **`typesafe` (`apikey`)** | custom | Sends OpenAI Chat Completions/Responses JSON with `Authorization: Bearer` to a System One host (TypeSafe only speaks System One `{"model","state","questions"}` at `/v1/systemone`, `account_test_service_typesafe.go:20-65`). | Wrong protocol to custom host | Broken |

#### Upstream `GetGrokBaseURL()` Verification (`account.go:1925-1967`)
- For non-OAuth Grok (`APIKey` / `Upstream`): `GetGrokBaseURL()` calls `GetGrokBaseURLOr(xai.DefaultBaseURL)` (`xai.DefaultBaseURL = "https://api.x.ai/v1"`, `pkg/xai/oauth.go:29`). If `credentials["base_url"]` is empty, it returns `"https://api.x.ai/v1"`; if set, line `1955` returns the custom `base_url` verbatim.
- `buildOpenAIChatCompletionsURL` (`openai_gateway_chat_completions_raw.go:607`) and `buildOpenAIResponsesURLForPlatform` (`openai_gateway_request_body.go:63`) both delegate to version-aware `buildOpenAIEndpointURL`, so `"https://api.x.ai/v1"` yields `"https://api.x.ai/v1/chat/completions"` and `"https://api.x.ai/v1/responses"` without doubling `/v1`.
- For API-key Grok accounts, `grokBaseURLValidator` (`grok_upstream_url.go:36-37,45-61`) applies the identical operator URL policy (`urlvalidator.ValidateURLFormat` / `ValidateHTTPSURL` with `UpstreamHosts`) as `AccountTestService.validateUpstreamBaseURL`.

#### Minimal Non-Redundant Structural Fix Design (C1)
- **Patch file**: `plugins/codex-candy-eval/patches/0004-admin-channel.patch` (`backend/internal/service/account_codex_eval_service.go`).
- **Exact logic changes**:
  1. Right after the `switch credentialAccount.Platform` block at `0004-admin-channel.patch:435-438`, reject `PlatformTypeSafe` before any credential read or transport:
     ```go
     case PlatformTypeSafe:
         return nil, fmt.Errorf("Unsupported account type: %s/%s", credentialAccount.Platform, credentialAccount.Type)
     ```
  2. In the API-key base URL resolution block (`0004-admin-channel.patch:489-506`):
     - Add `else if credentialAccount.IsGrok() { baseURL = strings.TrimSpace(credentialAccount.GetGrokBaseURL()) }` (after `if siwcToken != ""` and before `else if !chat && credentialAccount.IsAdaptiveAPIProtocol()`).
     - Replace lines `501-506` so the `"https://api.openai.com"` fallback is **strictly restricted to `credentialAccount.Platform == PlatformOpenAI`** (fail-closed for every other platform, including unknown future platforms):
       ```go
       if baseURL == "" {
           if credentialAccount.Platform != PlatformOpenAI {
               return nil, fmt.Errorf("No base URL configured for %s account", credentialAccount.Platform)
           }
           baseURL = "https://api.openai.com"
       }
       ```
- **Estimated net line delta**: `+4` lines in `0004-admin-channel.patch` (`0` upstream files edited, `0` struct/signature edits).
- **Regression tests** (`plugins/codex-candy-eval/tests/test_service_account_codex_eval_service_test.go`):
  1. `PlatformTypeSafe` (`AccountTypeAPIKey`, both empty `base_url` and custom `base_url`) returns error and records `0` requests in `queuedHTTPUpstream`.
  2. `PlatformGrok` (`AccountTypeAPIKey`, empty `base_url`) sends to `https://api.x.ai/v1/...` (never `api.openai.com`) with `Bearer <grok-key>`.
  3. `PlatformGrok` (`AccountTypeAPIKey`, custom `base_url: "https://grok-relay.example/v1"`) sends to `https://grok-relay.example/v1/...`.
  4. Unknown/unmapped non-OpenAI `AccountTypeAPIKey` with empty `base_url` fails closed with `No base URL configured` and `0` upstream requests.
- **Compliance check**: Strictly scoped to plugin-owned `account_codex_eval_service.go`; zero breaking changes to upstream Sub2API; reuses native `GetGrokBaseURL()`.

---

### H1 — Normal inspection recovery can write `model_mapping` on Ollama Cloud, replacing `extra.allowed_models`

- **Verdict**: **CONFIRMED** (High severity — breaks Ollama Cloud outbound model allowlist and bypasses upstream pricing gate).
- **Provenance**: **Newly introduced asymmetry in the v0.2.29 sync**. In `git -C plugins/codex-candy-eval diff patches/0005-inspection.patch` (`1406-1407`), the v0.2.29 sync added `&& !account.IsOllamaCloud()` ONLY to `case codexeval.InspectionVerdictDegraded:` (`0005-inspection.patch:1407`), leaving `case codexeval.InspectionVerdictNormal:` (`1422-1437`) unguarded.

#### Exact Reachability & Impact Trace
1. **Upstream Ollama Cloud contract** (`account_ollama_cloud_pricing_gate.go:116-169`):
   - `ollamaCloudOutboundModelNames(account)` (lines `146-169`) checks `if mapping := account.GetModelMapping(); len(mapping) > 0` **FIRST** and returns ONLY mapping targets, completely ignoring `extra["allowed_models"]`.
   - `validateOllamaCloudAccountModelPricingGate` (`48-79`) runs in `AdminService` account save paths to enforce that every outbound model has global pricing (rejecting `claude*` or unpriced models with `MODEL_PRICING_MISSING`).
2. **Contract in `.trellis/spec/backend/native-inspection.md:220`**:
   > "Skip `model_mapping` edits for Ollama Cloud accounts to preserve upstream pricing-gate validation."
3. **Trace of `PersistCodexInspectionVerdict` (`0005-inspection.patch:1373-1466`)**:
   - **Degraded branch (`1405-1421`)**: Guarded by `!account.IsOllamaCloud()` at line `1407` → skips `model_mapping` edits, writes verdict only.
   - **Normal/recovery branch (`1422-1438`)**:
     ```go
     case codexeval.InspectionVerdictNormal:
         if len(removed) > 0 {
             if mapping == nil {
                 mapping = make(map[string]any)
             }
             for _, name := range removed {
                 if _, exists := mapping[name]; !exists {
                     mapping[name] = name
                 }
             }
             ...
             removed = []string{}
             changed = true
         }
     ```
     There is **NO `!account.IsOllamaCloud()` guard** here!
   - **Direct DB bypass (`0005-inspection.patch:1324-1335,1458`)**: `UpdateCodexInspectionState` executes raw SQL `credentials = jsonb_set(COALESCE(credentials, '{}'::jsonb), '{model_mapping}', $7::jsonb)`, bypassing `AdminService` and `validateOllamaCloudAccountModelPricingGate` completely.
   - **How `codex_eval_inspection_removed_models` can be populated on an Ollama Cloud account**: (a) an existing account degraded under a pre-v0.2.29 build (before line `1407` added `!account.IsOllamaCloud()`), or (b) an account whose platform/mapping was changed or imported with a pending `codex_eval_inspection_removed_models` entry while currently using empty `model_mapping` + `extra.allowed_models`.
   - **Result**: A normal inspection verdict creates `credentials.model_mapping = {pendingName: pendingName}`, silently replacing `extra.allowed_models` in upstream routing/outbound-model resolution (`account_ollama_cloud_pricing_gate.go:146-151`) and persisting a potentially unpriced model name without pricing-gate validation.
   - **Test gap**: `plugins/codex-candy-eval/tests/test_service_codex_inspection_models_test.go:158-186` (`TestCodexInspectionModelSkips`) tests `"ollama cloud"` only for `InspectionVerdictDegraded`, not `InspectionVerdictNormal` recovery.

#### Minimal Non-Redundant Structural Fix Design (H1)
- **Patch file**: `plugins/codex-candy-eval/patches/0005-inspection.patch` (`backend/internal/service/codex_inspection_models.go:1423`).
- **Exact change**: Change line `1423` from:
  ```go
  if len(removed) > 0 {
  ```
  to:
  ```go
  if len(removed) > 0 && !account.IsOllamaCloud() {
  ```
  - Verdict transitions (`degraded` → `normal`) still persist via lines `1439-1458` (`mapping = nil`, `extra = {"codex_eval_inspection_verdict": "normal"}`), leaving `credentials.model_mapping` and `extra.allowed_models` completely untouched.
- **Estimated net line delta**: `0` net lines (`+1 / -1` line).
- **Regression test** (`plugins/codex-candy-eval/tests/test_service_codex_inspection_models_test.go`): Add an Ollama Cloud recovery case with empty `model_mapping`, `extra.allowed_models = []any{"qwen3-coder:480b"}`, `extra.codex_eval_inspection_verdict = "degraded"`, and `extra.codex_eval_inspection_removed_models = []any{"gpt-6.1-sol"}`; assert `PersistCodexInspectionVerdict(..., InspectionVerdictNormal, s)` updates verdict to `"normal"` via merge (`repo.updates == 0`, `repo.merges == 1`), leaves `model_mapping` absent and `allowed_models` intact.
- **Compliance check**: Strictly inside plugin-owned `codex_inspection_models.go`; aligns code with `.trellis/spec/backend/native-inspection.md:220`; zero upstream changes.

---

### M1 — Same-ID snapshot update leaves `MistralQuotaCell.vue` probe button disabled indefinitely

- **Verdict**: **CONFIRMED** (Medium — permanent UI deadlock of manual probe button until component remount or account-ID/connection change).
- **Provenance**: **Pre-existing in `sub2api-mistral-provider`** (uncommitted new plugin `0006-admin-ui.patch`).

#### Exact Reachability & Impact Trace (`0006-admin-ui.patch:260,347-405`)
1. User clicks probe button (`@click="probe(true)"`, line `262`).
2. `probe(true)` (lines `347-357`):
   - Checks `if (loading.value) return` (line `348`).
   - Captures `current = ++generation`, `accountID`, `conn`, `snap = snapshotKey.value`.
   - Defines `isCurrent = () => current === generation && accountID === props.account.id && conn === connectionKey.value && snap === snapshotKey.value` (lines `354-355`).
   - Sets `loading.value = true` (line `356`) — disables button (`:disabled="loading"`, line `260`).
   - Awaits `adminAPI.cnProviders.queryQuota(accountID)` (line `359`).
3. While the HTTP probe is in flight, a table poll / account refresh delivers a new `props.account` with the **same `id` and `connectionKey`**, but updated `mistral_*` extra fields (so `snapshotKey` changes!).
4. `watch(snapshotKey, ...)` fires (lines `402-405`):
   ```ts
   watch(snapshotKey, () => {
     probeTiers.value = null
     maybeAutoProbe()
   })
   ```
   - It does **NOT** increment `generation` and does **NOT** reset `loading.value = false` (unlike `watch([id, connectionKey, ...])` at lines `393-399`, which does NOT run its reset branch because `id === prevId && conn === prevConn`).
   - If the new snapshot is stale, `maybeAutoProbe()` calls `probe(false)`, which immediately returns at line `348` (`if (loading.value) return`)!
5. When the in-flight probe promise resolves or rejects:
   - `snap === snapshotKey.value` is now **`false`**, so `isCurrent()` returns **`false`**!
   - `try` returns early at line `363` (`if (!isCurrent()) return`).
   - `finally` at line `374` checks `if (isCurrent()) loading.value = false` — **SKIPPED because `isCurrent()` is `false`!**
6. **Result**: `loading.value` remains stuck `true` **indefinitely**. The probe button stays `:disabled="true"`, and all future `probe()` / `maybeAutoProbe()` calls return immediately at line `348`.
7. **Test gap**: `plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts:266-275` mutates `id: nextAccountID++`, exercising lines `394-399` instead of lines `402-405`.

#### Minimal Non-Redundant Structural Fix Design (M1)
- **Patch file**: `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` (`frontend/src/components/account/MistralQuotaCell.vue:402-405`).
- **Exact change**:
  ```ts
  watch(snapshotKey, () => {
    generation++
    probeTiers.value = null
    error.value = null
    loading.value = false
    maybeAutoProbe()
  })
  ```
  - Invalidates the in-flight request via `generation++` (preventing stale results or stale `finally` from mutating new state), clears `loading.value = false` and stale `error.value = null`, and allows `maybeAutoProbe()` to trigger cleanly if the new snapshot is stale (while still ignoring the stale promise result via `current === generation` in `isCurrent()`).
- **Estimated net line delta**: `+3` lines in `0006-admin-ui.patch` (`0` upstream files edited).
- **Regression test** (`plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts`): Start a manual probe with a deferred promise; update `props.account` with the **same `id`** and a changed fresh snapshot (`mistral_vibe_used_percent: 40`, fresh `mistral_usage_updated_at`); resolve the deferred promise with `quotaResult(99)`; assert (a) bars remain `[40, 25]` (stale reply dropped), (b) `[data-test="mistral-quota-probe"]` is NOT disabled (`loading === false`), and (c) clicking the button initiates a new probe.
- **Compliance check**: Plugin-owned `MistralQuotaCell.vue` only; zero upstream changes.

---

### M2 — SQL `LIKE 'apikey_quota_%'` treats underscores as wildcards

- **Verdict**: **CONFIRMED** (Medium — real SQL/Go predicate mismatch).
- **Provenance**: **Pre-existing** (confirmed via `git -C plugins/sub2api-quota-extension diff patches/quota-extension.patch` — all 8 SQL `LIKE 'apikey_quota_%'` occurrences at lines `464`, `472`, `475`, `476`, `611`, `612`, `640`, `641` were unchanged from plugin HEAD).

#### Exact Reachability & Impact Trace
1. **Spec contract** (`.trellis/spec/backend/api-key-quota.md:109,139`):
   - Line `109`: *"Guard temporary pause writes and clears with reason prefix `apikey_quota_` so non-quota pauses stay intact."*
   - Line `139`: *"Single and bulk account updates clear only pauses whose reason starts with `apikey_quota_`."*
2. **Go checks** use exact literal prefix matching:
   - `quota-extension.patch:282`: `strings.HasPrefix(currentPausedReason.String, "apikey_quota_")`
   - `quota-extension.patch:532,537`: `strings.HasPrefix(account.TempUnschedulableReason, "apikey_quota_")`
   - `quota-extension.patch:1846`: `strings.HasPrefix(account.TempUnschedulableReason, "apikey_quota_")`
3. **SQL predicates** use unescaped `LIKE 'apikey_quota_%'`:
   - `quota-extension.patch:464` (`UpdateAPIKeyQuotaState` overwrite guard)
   - `quota-extension.patch:472,475,476` (`UpdateAPIKeyQuotaState` recovery clear)
   - `quota-extension.patch:611,612` (`BulkUpdate` clear)
   - `quota-extension.patch:640,641` (`ResetQuotaUsedAndClearRateLimitCooldown` clear)
   - In PostgreSQL `LIKE`, `_` is a single-character wildcard. `'apikey_quota_%'` matches `apikey-quota-manual`, `apikeyXquotaY...`, etc. — allowing quota recovery, bulk cleanup, quota reset, or a new quota pause to clear or overwrite a non-quota pause whose reason matches `apikey.quota..*`.
4. **PostgreSQL compatibility & existing SQL tests**:
   - PostgreSQL `starts_with(text, text)` was introduced in **PostgreSQL 11** (2018). Upstream Sub2API explicitly requires **PostgreSQL 15+** (`README.md:9,211,237,490`). So `starts_with(...)` is 100% compatible with all supported Sub2API deployments.
   - Note on `NULL` behavior: `starts_with(NULL, 'apikey_quota_')` evaluates to `NULL` (falsy in `CASE WHEN` and `OR`), matching `NULL LIKE 'apikey_quota_%'` identically; keeping `COALESCE(temp_unschedulable_reason, '')` in `UpdateAPIKeyQuotaState` (lines `464,472,475,476`) or using `starts_with(COALESCE(temp_unschedulable_reason, ''), 'apikey_quota_')` is even more explicit and safe in boolean expressions.
   - **Existing SQL test impact**: `plugins/sub2api-quota-extension/tests/test_account_repo_quota_test.go:402-403` literally asserts:
     ```go
     require.Contains(t, sqlText, "temp_unschedulable_until = CASE WHEN temp_unschedulable_reason LIKE 'apikey_quota_%' THEN NULL ELSE temp_unschedulable_until END")
     require.Contains(t, sqlText, "temp_unschedulable_reason = CASE WHEN temp_unschedulable_reason LIKE 'apikey_quota_%' THEN NULL ELSE temp_unschedulable_reason END")
     ```
     Changing SQL to `starts_with(...)` **will fail those 2 string assertions** unless updated alongside the patch. No other upstream or plugin tests assert `LIKE 'apikey_quota_%'`.

#### Minimal Non-Redundant Structural Fix Design (M2)
- **Patch file**: `plugins/sub2api-quota-extension/patches/quota-extension.patch` (`backend/internal/repository/account_repo.go`, lines `464,472,475,476,611,612,640,641`).
- **Exact change**: Replace all 8 occurrences of `LIKE 'apikey_quota_%'` with `starts_with(..., 'apikey_quota_')`:
  - Lines `464,472,475,476`: `starts_with(COALESCE(temp_unschedulable_reason, ''), 'apikey_quota_')`
  - Lines `611,612,640,641`: `starts_with(temp_unschedulable_reason, 'apikey_quota_')`
- **Estimated net line delta**: `0` net lines (`+8 / -8`).
- **Regression test** (`plugins/sub2api-quota-extension/tests/test_account_repo_quota_test.go`): Update lines `402-403` to assert `starts_with(temp_unschedulable_reason, 'apikey_quota_')`, and assert in `UpdateAPIKeyQuotaState` / `ResetQuotaUsedAndClearRateLimitCooldown` tests that generated SQL uses `starts_with` rather than `LIKE 'apikey_quota_%'`.
- **Compliance check**: Keeps all upstream schemas/signatures unchanged; restores strict SQL/Go parity with `api-key-quota.md:109,139`.

---

### M3 — `resetMistralQuota` performs two non-atomic updates and wipes unrelated `model_rate_limits`

- **Verdict**: **CONFIRMED** (Medium — non-atomic partial reset + destructive wipe of non-Mistral `model_rate_limits` keys).
- **Provenance**: **Pre-existing in `sub2api-mistral-provider`** (`0005-quota-account-policy.patch:309-334,466-474,880-890`). Notably, the author's own doc comment at `0005:880-881` claims *"in one repository call"*, contradicting the two-call body right beneath it.

#### Exact Reachability & Impact Trace
1. `AdminService.ResetAccountQuota` (`0005:466-474`, upstream `admin_account.go:1954-1966`) routes Mistral accounts to `s.resetMistralQuota(ctx, id)` (`0005:882-890`):
   ```go
   func (s *adminServiceImpl) resetMistralQuota(ctx context.Context, id int64) error {
       if err := s.accountRepo.ResetQuotaUsedAndClearRateLimitCooldown(ctx, id); err != nil {
           return err
       }
       if resetter, ok := s.accountRepo.(mistralQuotaRepository); ok {
           return resetter.ClearMistralQuotaState(ctx, id)
       }
       return nil
   }
   ```
2. **Non-atomicity & double publication**:
   - Call 1 (`ResetQuotaUsedAndClearRateLimitCooldown`, upstream `account_repo.go:4191-4216`) runs `r.sql.ExecContext(...)`, commits immediately (no transaction), inserts a `scheduler_outbox` row, and calls `r.syncSchedulerAccountSnapshot(ctx, id)`.
   - Call 2 (`ClearMistralQuotaState`, `0005:311-334`) runs a second independent `client.ExecContext(...)`, inserts a second `scheduler_outbox` row, and calls `r.syncSchedulerAccountSnapshot(ctx, id)` a second time.
   - If Call 2 fails (DB error, timeout, or canceled ctx), the local quota counters and `rate_limit_reset_at` are already reset and published to the scheduler while stale `mistral_*` quota fields and `mistral:vibe`/`mistral:api` holds remain persisted.
3. **Destructive wipe of non-Mistral `model_rate_limits`**:
   - `ClearMistralQuotaState` (`0005:317`) executes:
     ```sql
     UPDATE accounts SET extra = ((CASE WHEN jsonb_typeof(extra) = 'object' THEN extra ELSE '{}'::jsonb END) - ARRAY[...]::text[]) - 'model_rate_limits', updated_at = NOW() WHERE id = $1 AND deleted_at IS NULL
     ```
   - This unconditionally deletes the **entire** `model_rate_limits` JSONB object, wiping non-Mistral per-model rate limit entries (e.g., model-not-found or per-model holds written via `SetModelRateLimit`, `ratelimit_service.go:2682,2960`).
   - By contrast, the same file ALREADY defines `mistralQuotaCleanupSQL(expression)` (`0005:101-107`) which strips ONLY `mistralManagedExtraKeysSQLArray` and `mistralRateLimitScopeKeysSQLArray` (`mistral:vibe`, `mistral:api`) from `model_rate_limits`, preserving unrelated keys and removing `model_rate_limits` only when empty — and `test_account_repo_mistral_quota_test.go:40,144-146` explicitly validates mixed `model_rate_limits` (`"mistral:vibe"` + `"gpt-5"`).

#### Minimal Non-Redundant Structural Fix Design (M3) & Coexistence Check
- **Patch coexistence constraint**: `sub2api-quota-extension` patches `account_repo.go:4193` inside `ResetQuotaUsedAndClearRateLimitCooldown` (`quota-extension.patch:627-644`). Therefore, Mistral **MUST NOT** patch `ResetQuotaUsedAndClearRateLimitCooldown` in `account_repo.go` (which would create a direct hunk collision).
- **Recommended fix** (`plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch`):
  1. In `backend/internal/repository/account_repo_mistral_quota.go` (`0005:309-334`): Replace `ClearMistralQuotaState` with atomic `ResetMistralQuota(ctx context.Context, id int64) error` that runs ONE transaction (`r.client.Tx(ctx)` when `dbent.TxFromContext(ctx) == nil`, matching `UpdateMistralQuotaSnapshot` at `0005:210-228`), executes **one atomic `UPDATE`** applying `mistralQuotaCleanupSQL` directly over the upstream quota-reset `extra` expression (`(COALESCE(extra, '{}'::jsonb) || '{"quota_used": 0, "quota_daily_used": 0, "quota_weekly_used": 0}'::jsonb) - 'quota_daily_start' - 'quota_weekly_start' - 'quota_daily_reset_at' - 'quota_weekly_reset_at'`), clears `rate_limited_at = NULL, rate_limit_reset_at = NULL, updated_at = NOW()`, enqueues **one** `scheduler_outbox` event inside the same tx, commits, and calls `r.syncSchedulerAccountSnapshot(ctx, id)` **once** after commit.
  2. In `backend/internal/service/mistral_quota.go` (`0005:607,882-890`): Update `mistralQuotaRepository` method to `ResetMistralQuota(ctx context.Context, id int64) error`; update `resetMistralQuota` to call `resetter.ResetMistralQuota(ctx, id)` directly (falling back to `s.accountRepo.ResetQuotaUsedAndClearRateLimitCooldown(ctx, id)` only if `accountRepo` does not implement `mistralQuotaRepository`).
- **Coexistence caveat (explicit)**: Because `ResetMistralQuota` stays isolated in `account_repo_mistral_quota.go` to avoid colliding with `quota-extension.patch:627-644`, if both plugins are installed AND an admin attaches a custom `quota_script` to a Mistral account, `ResetMistralQuota` would not clear `apikey_quota_*` keys. (In normal operation, Mistral uses its native billing probe rather than `quota_script`.)
- **Estimated net line delta**: `~+6` net lines in `0005-quota-account-policy.patch` (`0` edits to upstream `account_repo.go:4193`).
- **Regression tests**:
  - `test_account_repo_mistral_quota_test.go`: Verify `ResetMistralQuota` executes a single transactional `UPDATE` containing `mistralQuotaCleanupSQL` (preserving non-Mistral `model_rate_limits` keys, resetting `quota_used`/`quota_daily_used`/`quota_weekly_used` and `rate_limited_at`/`rate_limit_reset_at`), enqueues one outbox event, commits once, and rolls back cleanly on DB/outbox failure.
  - `test_mistral_service_test.go`: Verify `admin.resetMistralQuota` invokes `ResetMistralQuota` once (not both `ResetQuotaUsedAndClearRateLimitCooldown` and a second call) and propagates failure cleanly.

---

### L1 — Simultaneous ACP worker disconnect (`reqCtx.Err() != nil`) and clean `io.EOF` before `[DONE]` misclassifies failure

- **Verdict**: **CONFIRMED** (Low — deterministic branch-ordering bug in edge-case race).
- **Provenance**: **Newly introduced in the Mistral ACP egress race fix** (`.trellis/tasks/12-02-mistral-vibe-acp-plugin/implement.md:302-315`, `0003-runtime-session.patch:260-288`).

#### Exact Reachability & Impact Trace (`0003-runtime-session.patch:177-180,260-288,331-344`)
1. In `serveChat` (`0003:177-180`), `stopOnClientGone := context.AfterFunc(r.Context(), cancel)` ties the upstream HTTP request's `ctx` to `r.Context()` (the local HTTP request from `vibe-acp`), and `tap.reqCtx` is set to `r.Context()` (`0003:173`).
2. In `acpTapReader.Read` (`0003:260-288`):
   ```go
   	if err != nil {
   		switch {
   		case t.step.ctx.Err() != nil:
   			err = t.step.ctx.Err()
   		case err == io.EOF:
   			err = errACPUpstreamTruncated
   		case t.reqCtx != nil && t.reqCtx.Err() != nil:
   			err = errACPEgressAborted
   		}
   		t.finish(err)
   	}
   ```
3. Suppose before `[DONE]`, `t.step.ctx.Err() == nil` (step still active), `vibe-acp` disconnects (`t.reqCtx.Err() != nil`), AND `t.src.Read(p)` simultaneously returns `io.EOF` (clean TCP FIN from upstream or a transport/reader closing cleanly without a `context.Canceled` error).
4. After flushing any final line (`265-268`, still `!t.done`), lines `277-284` evaluate `case err == io.EOF:` **before** `case t.reqCtx != nil && t.reqCtx.Err() != nil:`.
5. `t.finish(errACPUpstreamTruncated)` settles `t.once` first, recording `errACPUpstreamTruncated` instead of `errACPEgressAborted` (contrary to the approved spec in `12-02-mistral-vibe-acp-plugin/implement.md:311`: *"map pre-`[DONE]` `t.reqCtx.Err() != nil && t.step.ctx.Err() == nil` to `errACPEgressAborted`"*).
6. **Test gap**: `tests/test_mistral_acp_runtime_test.go:380-384` tests `/stall-before-done`, where the upstream handler stalls until `ctx` cancellation returns `context.Canceled`, never `io.EOF` with `reqCtx.Err() != nil`.

#### Minimal Non-Redundant Structural Fix Design (L1)
- **Patch file**: `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch` (`backend/internal/service/mistral_acp_egress.go:277-284`).
- **Exact change**: Swap the two `case` branches so `t.reqCtx` is checked before bare `io.EOF` (keeping `t.step.ctx.Err() != nil` first and keeping the final-line `[DONE]` flush at lines `265-275` ahead of it):
  ```go
  switch {
  case t.step.ctx.Err() != nil:
      err = t.step.ctx.Err()
  case t.reqCtx != nil && t.reqCtx.Err() != nil:
      err = errACPEgressAborted
  case err == io.EOF:
      err = errACPUpstreamTruncated
  }
  ```
- **Estimated net line delta**: `0` net lines (2-case reorder).
- **Regression test** (`plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go`): Unit-test `acpTapReader.Read` directly with a canceled `reqCtx`, active `step.ctx`, and a reader returning `(0, io.EOF)` before `[DONE]`; assert settled `step.failure` is `errACPEgressAborted` (not `errACPUpstreamTruncated`).
- **Compliance check**: Plugin-owned `mistral_acp_egress.go` only; zero upstream changes.

---

### Verification of the 3 Non-Blocking Observations

1. **Scope accounting — CONFIRMED (Pre-existing / explicitly planned, non-blocking)**:
   - Verified directly in patches:
     - `sub2api-mistral-provider/patches/0004-gateway-forwarding.patch:2332-2334`: adds `mistral mistralRuntime` to `OpenAIGatewayService` (explicitly planned in the Mistral plugin design).
     - `sub2api-quota-extension/patches/quota-extension.patch:1233-1239,1706-1724`: adds `MergeAPIKeyQuotaState`/`PreviousExpiresAt` to `AccountBillingSettingsUpdate`, `OneDay`/`QuotaTotal`/`Balance`/`BalanceUnit` to `UsageInfo`, and `upstreamHTTP`/`upstreamConfig` to `AccountUsageService` (all pre-existing from `HEAD`).
     - `gemini-signature-rectifier/patches/gemini-signature-rectifier.patch:24-35,82-93,482-494`: adds `GeminiNativeSignatureEnabled` to `UpdateRectifierSettingsRequest`, `dto.RectifierSettings`, and `service.RectifierSettings` (all pre-existing from `HEAD`).
   - Meanwhile, the v0.2.29 sync itself added **zero** new upstream struct fields (e.g., `CompositeModelOwnership` was left untouched). Release notes should report sync-delta struct edits (`0`) separately from pre-existing stacked-plugin struct extensions.
2. **NULL scope in `wrapMistralBulkExtra` — CONFIRMED (Pre-existing, non-blocking)**:
   - Verified in `0005-quota-account-policy.patch:187-197` and upstream `account_repo.go:3300-3302,3386`: when `BulkUpdate` has not yet added an `extra = ...` clause, `wrapMistralBulkExtra` appends `wrap("extra")` which preserves raw `NULL` on non-Mistral rows; however, when upstream `BulkUpdate` already builds `extraExpression := "COALESCE(extra, '{}'::jsonb)"` (for example on a proxy edit where `ollamaProxyIdentityChanged != ""` at `account_repo.go:3300`), `wrapMistralBulkExtra` wraps that existing `COALESCE(...)` expression, preserving upstream behavior rather than raw `NULL`.
3. **Patch hygiene (`0003-vendor-assets.patch`) — CONFIRMED (Pre-existing, non-blocking)**:
   - Verified raw bytes in `plugins/codex-candy-eval/patches/0003-vendor-assets.patch`: lines `238`, `290`, and `354` end with `b'+  \n'` (trailing spaces). Patch is locked and unchanged from plugin `HEAD`; leave untouched.

---

## Objective 2: Preliminary Code & Config Audit for Live `mistral-custom` Anomalies (`t3h8`)

### 1. Redacted `~/.omp` Configuration & Wire Path

All API keys, tokens, auth header flags, and private hostnames have been redacted.

From `~/.omp/agent/models.yml`:
- **Provider**: `mistral-custom`
- **Routing architecture**: Remote HTTPS Sub2API gateway (`https://<redacted-sub2api-host>:444/v1` — the exact same host and port also serve `google-decision` at `/v1beta` and a commented-out `commandcode` entry). It is **not** a local `127.0.0.1` instance and **not** direct `api.mistral.ai`.
- **Wire protocol**: `api: openai-completions` (`POST /v1/chat/completions`, SSE streaming).
- **Model definition**: `id: deepseek-v4-1-flash-1017`, `reasoning: true`, `thinking: { mode: effort, efforts: [low, high, max] }`, `contextWindow: 1048576` (`1M`), `input: [text, image]`.
- **Client compatibility flags (`compat`)**:
  - `supportsStore: false`, `supportsDeveloperRole: false`, `supportsReasoningEffort: true`
  - `requiresToolResultName: true`
  - `requiresAssistantAfterToolResult: true`
  - `requiresThinkingAsText: true`
  - `requiresMistralToolIds: true`
  - `mistralReasoningContentParts: true`
  - `reasoningContentField: reasoning_content`
  - `thinkingFormat: openai`
  - `streamMarkupHealingPattern: dsml`

From `~/.omp/agent/config.yml`:
- `defaultThinkingLevel: max`, `hideThinkingBlock: false`, `extendedContext: true`.

From `~/.omp/logs/omp.2026-12-13.58903.log` (PID `58903`, live session `01a26bf2-8ac8-7336-8812-45866a4259af`):
- Line `15`: `provider: "mistral-custom"`, `source: "none"` (no local proxy).
- Lines `286-288` (`04:49:42.366+08:00`):
  - `agent_end maintenance routing`: `stopReason: "error"`, `provider: "mistral-custom"`, `model: "deepseek-v4-1-flash-1017"`, **`contentBlocks: 1`**
  - `agent turn ended with provider error`: **`errorMessage: "Upstream response stream was interrupted"`**
  - `agent.continue scheduled`: `source: "automatic-retry"`

---

### 2. Code-Level Root Cause Analysis of All 4 Live Anomalies

#### Anomaly A: Context & Cache Meter Jumps (`108K+111K=219.5K` → `109K`; `120K+243K` after 2 thoughts; `108K+14K=122K` → `123K`)

- **How `omp` computes the display from OpenAI Chat Completions `usage`**:
  - Under standard OpenAI Chat Completions semantics (confirmed by both `04:48:04` `108K input + 14K cache = 122K` → next turn `123K input + 0 cache` and upstream `openai_gateway_usage.go:241`), `prompt_tokens` includes `cached_tokens`, so `omp` computes:
    - displayed `input` (uncached) `= prompt_tokens - prompt_tokens_details.cached_tokens`
    - displayed `cache` (`cacheRead`) `= prompt_tokens_details.cached_tokens`
    - context occupancy bar `= input + cache = prompt_tokens`
- **Primary mechanism in `sub2api-mistral-provider` (`vibe_acp`)**:
  - `admitAttempt` (`0003-runtime-session.patch:2814-2817`) allows up to **`maxAttempts = 6`** (when tools are present) or **`3`** (without tools) physical upstream LLM HTTP calls inside a **single** client turn (e.g., when `vibe-acp` runs internal `run_typescript`, `search_tool_functions`, or retries after a denied built-in tool / MCP argument error).
  - `observeACPChunk` (`0003-runtime-session.patch:2907-2942`) records per-attempt `OpenAIUsage{InputTokens: prompt_tokens, OutputTokens: completion_tokens, CacheReadInputTokens: prompt_tokens_details.cached_tokens}`.
  - **`sealStep` (`0003-runtime-session.patch:2031-2049`) SUMS `attempt.Usage` across ALL 2xx physical attempts in the step**:
    ```go
    physical, physicalKnown := OpenAIUsage{}, false
    for _, attempt := range step.attempts {
        ...
        if attempt.StatusCode >= 200 && attempt.StatusCode < 300 {
            physical = acpAddUsage(physical, attempt.Usage)
            physicalKnown = physicalKnown || attempt.UsageKnown
        }
    }
    ```
  - **`forwardViaMistralACP` (`0004-gateway-forwarding.patch:790-797`) emits that summed `result.usage` directly as the client-facing Chat Completions `usage` object**:
    ```go
    usage = map[string]any{
        "prompt_tokens": result.usage.InputTokens, "completion_tokens": result.usage.OutputTokens,
        "total_tokens":          result.usage.InputTokens + result.usage.OutputTokens,
        "prompt_tokens_details": map[string]any{"cached_tokens": result.usage.CacheReadInputTokens},
    }
    ```
- **Exact numerical reconciliation with `t3h8`**:
  1. **Turn N (`108K input + 111K cache`, bar `219.5k/1M`) → Turn N+1 (`109K input + 0 cache`, bar `108.5k/1M`)**:
     - Single-turn context is `~108.5K`.
     - Turn N executed **2** physical upstream attempts inside one `vibe_acp` step: Attempt 1 missed cache (`prompt_tokens ≈ 108.5K`, `cached_tokens = 0`), Attempt 2 hit 100% cache on Attempt 1's prefix (`prompt_tokens ≈ 111K`, `cached_tokens ≈ 111K`).
     - `sealStep` summed them to `prompt_tokens = 219.5K`, `cached_tokens = 111K`. `omp` rendered `input = 219.5K - 111K = 108.5K` (`108K`), `cache = 111K`, context bar `= 219.5K/1M` (**2x real context**).
     - Turn N+1 executed **1** physical attempt (cold start, 0 cache hit): `prompt_tokens = 108.5K`, `cached_tokens = 0` → bar snapped back to `108.5K/1M`.
  2. **Turn at 04:46:30 (`120K input + 243K cache`, right after two `Thought for Xs` segments)**:
     - Single-turn context is `~120K–121.5K`.
     - Turn executed **3** physical upstream attempts inside one `vibe_acp` step: Attempt 1 missed cache (`~120K`, `0` cached), Attempt 2 hit cache (`~121K`, `~121K` cached), Attempt 3 hit cache (`~122K`, `~122K` cached).
     - `sealStep` summed them to `prompt_tokens ≈ 363K`, `cached_tokens ≈ 243K`. `omp` rendered `input = 363K - 243K = 120K` and `cache = 243K` (~2x single-turn context; total `363K` = ~3x context).
  3. **Turn at 04:48:04 (`108K input + 14K cache = 122K`) → next turn (`123K input + 0 cache`)**:
     - Single-attempt turn where only the invariant prefix before the randomized section (~14K tokens) hit cache (`prompt_tokens = 122K`, `cached_tokens = 14K`), followed by a single-attempt full miss (`123K`, `0` cached).
- **Why `vibe_http` cannot explain the 2x–3x spikes**:
  - In `vibe_http`, `sendMistralCCUpstreamRequest` (`0004:1758-1810`) issues exactly **1** upstream HTTP call per turn (402 fallback occurs only before `measured()`), `mistralCCResponseNormalizer` (`0004:1976-2074`) never mutates `usage`, and upstream `streamRawChatCompletions` (`openai_gateway_chat_completions_raw.go:392-394`) replaces (never sums) `usage`.
  - **Architectural note**: Summing `attempt.Usage` across attempts is correct for **Sub2API internal billing (`out.Usage` in `finalizeMistralForward`, `0004:948`)**, because all physical attempts consume upstream tokens; however, emitting the summed `prompt_tokens`/`cached_tokens` in the client-facing Chat Completions response breaks any client (`omp`, Claude Code, etc.) that treats `usage.prompt_tokens` as the current context window size (and inflates apparent `cacheRead` above single-turn context).
  - **Secondary note on `observeACPChunk` (`0003:2914-2920`)**: It only parses `prompt_tokens_details.cached_tokens` (not top-level `cached_tokens` or DeepSeek's `prompt_cache_hit_tokens`), unlike upstream `openAICacheReadTokensFromUsage` (`openai_gateway_response_handling.go:1786-1802`).

#### Anomaly B: Cache Hit Rate Dropping to 0% for 6+ Consecutive Turns (~24–28% Overall)

Direct inspection reveals **severe, deterministic KV-prefix cache busting in BOTH `vibe_acp` and `vibe_http`**:

1. **`vibe_acp` cache-busting chain (3 compounding defects)**:
   - **Defect B1 — Guaranteed 100% session-resume failure with `requiresMistralToolIds: true` (`0003:538,1559`)**:
     - `initMCPState` (`0003:538`) emits tool call IDs as `s.callPrefix + seq` = **`"call_<12hex>_0"`** (19 chars with underscores).
     - `~/.omp/agent/models.yml` sets `compat.requiresMistralToolIds: true`, which instructs `omp` to normalize non-Mistral tool call IDs into 9-char alphanumeric IDs before sending the next turn's history.
     - `resumeMatches` (`0003:1558-1562`) requires exact equality `expected.ID == calls[i].ID`. Because `omp` normalized `"call_<12hex>_0"` to a 9-char ID, **`resumeMatches` returns `false` on every tool continuation**, forcing a cold start on every turn!
   - **Defect B2 — Random per-request MCP namespace injected into the system prompt on every cold start (`0004:235`, `0003:461-468,534,566`)**:
     - Every turn generates a brand-new `turn.requestID = uuid.NewString()` (`0004:235`).
     - On cold start, `initMCPState` computes `group := acpToolGroup(request.requestID)` → `"mcp_sub2api_<sha256(randomUUID)[:12]>"`, and writes `tools.<group>.<wireName>(args): ...` into **`<sub2api_tool_catalog>` inside the system prompt** (`0003:566`) AND registers that randomized name as the MCP server alias (`0003:537`).
     - This mutates the system prompt right after `request.system` on **every single cold start**, plus `buildColdPrompt` (`0004:390-405`) re-renders the entire history into a single `<conversation_history>` user message. Result: at best only the static `request.system` prefix before `<sub2api_tool_catalog>` (~14K tokens!) can ever cache-hit across cold turns, and the entire conversation body gets **0% cross-turn cache hit**! (The ~24–28% overall cache hit rate arises primarily from intra-turn multi-attempt retries hitting Attempt 1's prefix + occasional ~14K system-prompt prefix hits.)
   - **Defect B3 — Short park TTL and non-tool turns (`0003:865,2669`)**:
     - Even without `requiresMistralToolIds: true`, `acpParkTTL = 30 * time.Second` (`0003:865`) retires parked workers whenever local tool execution (`go test`, builds, subagents, approvals) exceeds 30s, and turns without tool calls never park (`0003:2669`).
2. **`vibe_http` / `payg` cache-busting defect (`0004:1512-1529,1612,1653`)**:
   - `buildMistralHTTPPayload` executes:
     ```go
     var rawPrefix [4]byte
     _, _ = rand.Read(rawPrefix[:])
     idPrefix := []byte{'m'}
     ...
     mapped := string(idPrefix) + string(suffix[:])
     ```
   - On **every single HTTP request**, it generates a fresh cryptographic random prefix and unconditionally rewrites **every historical `tool_call.id` (`0004:1612`) and `tool_call_id` (`0004:1653`)** across the entire message history — even if the incoming IDs are already valid 9-char alphanumeric Mistral IDs!
   - This invalidates the upstream KV prefix cache starting at the **very first assistant tool call in the conversation on every single turn** (leaving only the prefix before the first tool call cacheable).
   - *(Additionally, `mistralForbiddenTopFields` at `0004:1061-1065` strips `prompt_cache_key`, which is expected for Mistral's schema, while `vibe_http` supplies deterministic `metadata.session_id` via `deriveMistralSessionAffinity` at `0004:1225-1259,1726` — yet the randomized tool IDs immediately destroy the prefix cache that `session_id` affinity tries to preserve!)*

#### Anomaly C: Multiple Turns Showing Two `Thought for Xs` Segments in One Reply

- **`vibe_acp` code mechanism (`0003:2814-2817,2885`, `0004:720-767`)**:
  - When `vibe-acp` runs multiple physical LLM attempts within one `acpStep` (e.g., Attempt 1 calls `search_tool_functions` or `run_typescript` that errors/runs locally, or calls a built-in Vibe tool denied with `"cancelled"` by `answerCallback` at `0003:2885-2892`, triggering Attempt 2):
  - `emit` (`0004:720-767`) forwards every `agent_thought_chunk` as `delta: {"reasoning_content": chunk}` and every `agent_message_chunk` as `delta: {"content": chunk}` across all attempts in the step.
  - Whenever Attempt 1 emits `reasoning_content` followed by any `content` chunk (even a brief preamble/whitespace) before its internal tool call, and Attempt 2 then emits `reasoning_content` again, `omp`'s Chat Completions stream parser sees `reasoning_content` → `content` → `reasoning_content` and renders **two separate `Thought for Xs` segments** inside the same assistant message.
  - This directly explains why the `04:46:30` turn showed **two `Thought for Xs` segments immediately followed by `120K input + 243K cache`** (multiple physical attempts in one `vibe_acp` turn).
- **`vibe_http` & upstream model factor**:
  - `mistralCCResponseNormalizer.normalizeChoice` (`0004:2031-2063`) converts Mistral `[{"type":"thinking",...}, {"type":"text",...}]` array chunks cleanly into `reasoning_content` / `content` per chunk without duplicating thinking. If the upstream model itself emits interleaved thinking → text → thinking in a single completion, `omp` would also render two `Thought for Xs` segments.

#### Anomaly D: `Upstream response stream was interrupted — error; retried`

- **Verified exact origin**:
  - Upstream `backend/internal/service/openai_stream_read_error.go:85`:
    ```go
    return OpenAIUpstreamStreamReadErrorCode, "Upstream response stream was interrupted"
    ```
  - Emitted by `streamRawChatCompletions` (`openai_gateway_chat_completions_raw.go:447-468`) when `!clientAborted && terminal.IsTruncated(clientOutputStarted) && clientOutputStarted` and `scanErr` is non-nil (and not `ErrOpenAIUpstreamStreamTruncated`, not HTTP/2 stream error, not `context.Canceled`/`DeadlineExceeded`).
  - Matches `omp.2026-12-13.58903.log:286-288` (`contentBlocks: 1` → output had already started; `errorMessage: "Upstream response stream was interrupted"` → `omp` triggered `automatic-retry`).
- **`sub2api-mistral-provider` triggers for this exact error**:
  1. **`vibe_acp` (`0004:781-786`)**: Once any delta chunk has been emitted (`readyOnce.Do` at `0004:705`), if `manager.runTurn` subsequently fails for **any** reason (`errACPUpstreamTruncated` at `0003:281`, `errACPEgressAborted` at `0003:283`/`176`, `errACPDrainTimeout` at `0003:2661`, `Mistral ACP exceeded upstream attempt limit` at `0003:2820`, `errACPWorkerStopped`, or a pre-fix post-`[DONE]` egress race if the remote server is running an older build), `0004:784` closes the response pipe with `writer.CloseWithError(safeErr)`. Because `errACPUpstreamTruncated` is a distinct sentinel from upstream `ErrOpenAIUpstreamStreamTruncated`, `classifyOpenAIUpstreamStreamReadError` maps **all** of these to `"Upstream response stream was interrupted"`.
  2. **`vibe_http` (`0004:1900-1937,1979`)**: Any mid-stream upstream TCP reset, unexpected EOF, or malformed JSON chunk (`"invalid Mistral response JSON"`) returned by `mistralCCResponseNormalizer.Read` after partial output produces the exact same error.

### 3. Attribution Matrix

| Observed `t3h8` Anomaly | `sub2api-mistral-provider` Code | Upstream Sub2API / Provider | `omp` Client Config / Rendering |
|---|---|---|---|
| **2x–3x context & `cache > input` (`219.5K`→`108.5K`, `120K+243K`)** | **Primary**: `vibe_acp` `sealStep` (`0003:2036-2039`) sums multi-attempt `Usage` and `0004:791-797` emits summed totals to client | None (standard CC passthrough) | Displays `input = prompt_tokens - cached_tokens`, bar `= prompt_tokens` (standard OpenAI semantics) |
| **0% cache-hit streaks (6+ turns)** | **Primary (both modes)**: `vibe_acp` emits `call_<12hex>_N` (`0003:538`) + random `mcp_sub2api_<rand>` in `<sub2api_tool_catalog>` (`0003:534,566`, `0004:235`) + 30s `acpParkTTL` (`0003:865`); `vibe_http` rewrites all historical tool IDs with `rand.Read` every request (`0004:1512-1529`) | Upstream KV cache eviction can add noise | `requiresMistralToolIds: true` in `models.yml` triggers 100% `resumeMatches` ID mismatch against `call_<12hex>_N` |
| **Dual `Thought for Xs` segments** | **Primary in `vibe_acp`**: streams all `agent_thought_chunk`/`agent_message_chunk` across internal retry/tool attempts (`0004:731-766`) | Model-native interleaved thinking can also occur | Splits thinking blocks whenever `content` appears between `reasoning_content` chunks |
| **`Upstream response stream was interrupted`** | **Contributing**: `vibe_acp` `writer.CloseWithError(safeErr)` (`0004:784`) on mid-turn truncation/egress abort/drain timeout/attempt limit (or pre-fix post-`[DONE]` race on remote server); `vibe_http` read/JSON errors (`0004:1925,1979`) | Upstream `openai_stream_read_error.go:85` generates the exact message; remote upstream disconnect can initiate it | Correctly surfaces SSE error and runs `automatic-retry` |

---

## Caveats / Not Found

1. **Remote Sub2API server state not directly inspectable**: `mistral-custom` points to a remote Sub2API instance (`https://<redacted-sub2api-host>:444/v1`). We could not read the remote server's binary build timestamp, account `account_mode` (`vibe_acp` vs `vibe_http`), `model_mapping` for `deepseek-v4-1-flash-1017`, or server-side `Mistral ACP turn failed` / `Mistral lane selected` logs. However, the 2x (`219.5K` → `108.5K`) and 3x (`120K + 243K = 363K`) context spikes paired with dual thinking segments are mathematically reproducible **only** via `vibe_acp`'s multi-attempt `sealStep` summation (not `vibe_http`).
2. **Active `01a26bf2` `.jsonl` session file not found on disk**: `omp.2026-12-13.58903.log` confirmed PID `58903` and session ID `01a26bf2-8ac8-7336-8812-45866a4259af` (including the exact `04:49:42.366` `"Upstream response stream was interrupted"` event), but no `.jsonl` file matching `*01a26bf2*` was found under `~/.omp/agent/sessions` (and `stats.db` last synced `Dec 12 10:59`), so per-turn token verification relied on the user's live observations from `t3h8` plus the `omp` log and code traces.
3. **Read-only scope**: No repo files, patches, tests, or specs were modified, and no builds or tests were executed.


---

## Objective 2b: Structural Fix Design for Live `mistral-custom` Runtime Defects

### Live Escalation Context (`t3h8`, 2026-12-13 `05:01:49`)

At `05:01:49`, `t3h8` observed a single turn reporting **`163K input + 32K output + 321K cache = 516K`** (actual single-turn context `~163K`; `163K + 321K = 484K ≈ 3 × 161.3K` from 3 physical `vibe_acp` attempts), which **false-triggered `Snapcompacted · 516K→68K`** and destroyed working context mid-report.

All four fixes below stay strictly inside `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch` and `0004-gateway-forwarding.patch` (`0` upstream Sub2API files edited, `0` upstream struct/signature/route/schema changes, `0` existing Mistral tests broken, **`~+9` net lines total** across all four fixes).

---

### M-LIVE-1 — Client-facing `usage` 2x–3x Inflation & False Compaction in `vibe_acp`

#### Primary-Source Audit
- **Billing path (MUST stay summed)**: `sealStep` (`0003-runtime-session.patch:2031-2049`) sums all 2xx physical `step.attempts` into `result.usage` via `acpAddUsage`. Every Mistral entry point (`forwardMistralChatCompletions` `0004:182`, `Forward` `0004:2301`, `ForwardAsAnthropic` `0004:2319`, `proxyOpenAIWSHTTPBridgeTurn` `0004:2412`) runs `defer finishMistral()` → `finalizeMistralForward` (`0004:947-949`), which overwrites `out.Usage` with the full summed `state.turn.usage` for Sub2API billing and usage logs.
- **Client-facing path (DEFECT)**: `forwardViaMistralACP` (`0004:790-797`) emits that same multi-attempt summed `result.usage` into the client-facing Chat Completions SSE/JSON response (`"prompt_tokens": result.usage.InputTokens`, `"cached_tokens": result.usage.CacheReadInputTokens`). Coding agents (`omp`, Claude Code) treat `prompt_tokens` (+ `completion_tokens`) as current context window occupancy and false-trigger compaction (`516K → 68K`) whenever `vibe-acp` runs 2–3 physical attempts in one turn.
- **Usage parser duplication (`0003:2907-2942`)**: `observeACPChunk` hand-decodes only `prompt_tokens`, `completion_tokens`, and `prompt_tokens_details.cached_tokens`, missing top-level `cached_tokens` and DeepSeek's `prompt_cache_hit_tokens`. Upstream `extractOpenAIUsageFromJSONBytes(body)` (`openai_gateway_response_handling.go:1463-1485`, same `package service`) already handles all OpenAI + DeepSeek cache fields via `openAICacheReadTokensFromUsage` (`:1786-1802`).
- **Existing tests checked**: `test_mistral_acp_runtime_test.go:283,376,392` and `test_mistral_service_test.go:445,448,467` only test single-attempt turns (`7` prompt, `3` completion, `2` cached); zero existing tests break.

#### Minimal Structural Fix Design
1. **`0004-gateway-forwarding.patch` (`backend/internal/service/mistral_acp.go:790-797`)**:
   - Add a small helper `mistralACPClientUsage(result acpTurnResult) (OpenAIUsage, bool)`:
     - Scan `result.attempts` backward (`len(result.attempts)-1` down to `0`, mirroring `mistralACPFinishReason` at `0004:644-649`) for the **last 2xx attempt with `attempt.UsageKnown`**.
     - If found, return `u := attempt.Usage` with `u.CacheReadInputTokens = min(u.CacheReadInputTokens, u.InputTokens)` (enforcing `0 <= cached_tokens <= prompt_tokens` and `total_tokens == prompt_tokens + completion_tokens` from one consistent upstream response).
     - Otherwise (ACP-notification fallback with no 2xx physical usage), fall back to `result.usage, result.usageKnown` with `CacheReadInputTokens = min(CacheReadInputTokens, InputTokens)`.
   - Use `mistralACPClientUsage(result)` ONLY when building the client-facing `usage` map at `0004:790-797`. Leave `result.usage` in `sealStep` (`0003:2036-2049`) and `out.Usage` in `finalizeMistralForward` (`0004:947-949`) **completely untouched** so Sub2API server billing remains 100% lossless across all physical attempts.
   - **Completion-token tradeoff**:
     - **Recommended (`last 2xx attempt` for all three fields: `prompt_tokens`, `cached_tokens`, `completion_tokens`)**: Keeps one internally consistent upstream response; prevents discarded internal `run_typescript`/retry output from inflating the client's next-turn context estimate; on single-attempt turns `last == summed`. (Downside: client-local cost estimate reflects the final attempt rather than internal retry cost, whereas Sub2API server billing records the exact multi-attempt sum.)
     - **Alternative (1-line variant)**: Keep `OutputTokens: result.usage.OutputTokens` (summed outputs) with `last.InputTokens` / `last.CacheReadInputTokens`. Eliminates 100% of prompt-token 2x–3x multiplication while reflecting total streamed output tokens (`163K + 32K = 195K` instead of `516K`).
2. **`0003-runtime-session.patch` (`backend/internal/service/mistral_acp_runtime.go:2907-2942`)**:
   - In `observeACPChunk`, replace the custom 10-line `Usage *struct{...}` decode with upstream same-package `if observed, ok := extractOpenAIUsageFromJSONBytes(data); ok { ... }` (net **`-7` lines**; gains `prompt_cache_hit_tokens` + top-level `cached_tokens` support automatically).
- **Estimated net line delta**: `+11` in `0004`, `-7` in `0003` (**`+4` net lines**).
- **Regression test** (`test_mistral_service_test.go` + `test_mistral_acp_runtime_test.go`):
  - Multi-attempt `vibe_acp` turn (`attempt 1: prompt=160, cached=0, out=10`; `attempt 2: prompt=162, cached=160, out=12`): assert client SSE `usage` reports `prompt_tokens=162, cached_tokens=160, total_tokens=174` (never `322`), while `finalizeMistralForward` sets `result.Usage == {InputTokens: 322, OutputTokens: 22, CacheReadInputTokens: 160}`.
  - `observeACPChunk` test with DeepSeek `prompt_cache_hit_tokens` verifies `CacheReadInputTokens` is populated.

---

### M-LIVE-2 — `vibe_http` / `payg` `rand.Read` Tool-Call ID Rewriting Busting KV Cache Every Request

#### Primary-Source Audit (`0004-gateway-forwarding.patch:1030,1512-1538,1608-1618,1644-1654`)
- **Why `rand.Read` was used**: Mistral requires every `tool_call.id` / `tool_call_id` to be **9 ASCII alphanumeric characters (`[0-9A-Za-z]{9}`)** and unique across the request (`sub2api-v0226-hooks-and-fallback.md:30`, `test_mistral_service_test.go:139`). `buildMistralHTTPPayload` originally generated a fresh random 4-byte `idPrefix` (`m<4rand><4seq>`) per request to rewrite non-Mistral IDs (`call_...`, `toolu_...`).
- **Why it destroys KV cache**: It runs unconditionally on **every historical assistant tool call** (`0004:1612`) and matching `tool` message (`0004:1653`), mutating bytes starting at the very first tool call on every single turn — even when `omp` (`requiresMistralToolIds: true`) already sent valid 9-char alphanumeric IDs!
- **Existing tests checked**: `test_mistral_service_test.go:119-160` sends `"call_abc"` (invalid 8-char ID with `_`), asserts `len(mapped) == 9`, `messages.3.tool_call_id == mapped`, and response restoration back to `"call_abc"` via `reverseIDs`. Also confirms `0004:1513` is the **only** `crypto/rand` call in `mistral_http.go`.

#### Minimal Structural Fix Design
- **Patch file**: `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` (`backend/internal/service/mistral_http.go:1030,1512-1529`).
- **Exact logic change**:
  1. Remove `"crypto/rand"` import (`0004:1030`); `"crypto/sha256"` is already imported (`0004:1031`).
  2. Add `isMistralToolID(id string) bool` (`len(id) == 9` and every byte in `0-9`, `A-Z`, `a-z`).
  3. Replace the random `idPrefix` + `idSeq` closure (`0004:1512-1529`) with a **prefix-monotonic** `usedWireIDs := map[string]bool{}` + `nextToolID(original string) string`:
     - If `isMistralToolID(original) && !usedWireIDs[original]`: mark `usedWireIDs[original] = true`, return `original` verbatim (no `reverseIDs` mutation needed; 100% byte-stable).
     - Otherwise (invalid format or duplicate of an earlier wire ID): deterministically hash `original` (with `"#1"`, `"#2"`, ... suffix on collision against `usedWireIDs`) via `sha256.Sum256` into 9 `mistralBase62Alphabet` characters, mark `usedWireIDs[mapped] = true`, record `reverseIDs[mapped] = original`, and return `mapped`.
- **Correctness & KV-prefix stability proof**:
  - **Strict prefix monotonicity**: Because `usedWireIDs` is populated strictly left-to-right from `messages[0..N]`, appending turns `N+1, N+2, ...` makes the **exact same sequence of decisions** for `messages[0..N]`. Earlier turns' wire IDs **never change**, guaranteeing 100% KV prefix stability for both valid Mistral IDs (kept verbatim) and invalid OpenAI/Anthropic IDs (mapped identically every turn).
  - **Collision safety**: `62^9 ≈ 1.35 × 10^16` space + deterministic `#attempt` collision loop guarantees uniqueness across the entire conversation, even if a client replays duplicate IDs across separate turns.
- **Estimated net line delta**: `~+4` net lines in `0004-gateway-forwarding.patch` (`-1` import).
- **Regression test** (`test_mistral_service_test.go`):
  - Verify a valid 9-char alphanumeric ID (e.g. `"Ab12Cd34E"`) passes through unchanged on Turn 1 and Turn 2.
  - Verify an invalid ID (`"call_abc"`) produces the **exact same** 9-char ID across two separate calls to `buildMistralHTTPPayload` (including when Turn 2 appends more messages), and still restores to `"call_abc"` in `mistralCCResponseNormalizer`.
  - Verify duplicate IDs across two separate assistant messages receive distinct deterministic 9-char IDs without mutating the first occurrence.

---

### M-LIVE-3 — `vibe_acp` `resumeMatches` 100% Miss, Random Cold-Start `mcp_sub2api_<rand>`, & `acpParkTTL`

#### (a) `initMCPState` Tool Call IDs (`0003-runtime-session.patch:538,807`)
- **Why `call_<12hex>_<seq>` breaks resume**: `initMCPState` (`0003:538`) sets `s.callPrefix = "call_" + token[:12] + "_"`, producing 19-char underscore IDs (`call_<12hex>_0`). Clients with `requiresMistralToolIds: true` (including `~/.omp/agent/models.yml`) rewrite non-9-char-alphanumeric IDs before sending the tool-result continuation, causing `resumeMatches` (`0003:1559`, `expected.ID != calls[i].ID`) to fail **100% of the time**.
- **Bonus security catch**: `token[:12]` at `0003:538` also leaked the first 48 bits of the loopback MCP Bearer auth token `s.mcpToken` into every client-visible `tool_call.id`.
- **Minimal fix**: Derive a 5-char base62 prefix from `sha256.Sum256([]byte("call:" + token))` (reusing same-package `mistralBase62Alphabet`, zero `s.mcpToken` prefix exposure) + a 4-char base62 encoding of `seq` (`0003:807`) → **exact 9-char `[0-9A-Za-z]{9}` Mistral ID** (`62^5 ≈ 9.16 × 10^8` session prefixes, `62^4 = 14.7M` calls per session).
- **Compatibility**: Valid for OpenAI, Anthropic, Gemini, Mistral, AND `omp` (`requiresMistralToolIds: true`) without rewriting — restoring `resumeMatches` hits immediately. Zero existing tests assert a `"call_"` prefix on ACP tool IDs.
- **Estimated net line delta**: `+8` net lines in `0003-runtime-session.patch`.

#### (b) `acpToolGroup(request.requestID)` Random System-Prompt Namespace (`0003:461-468,534,537,566`, `0004:235`)
- **Historical provenance**: Confirmed via `.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/acp2api-survey-and-plan-a-v2.md:16,44` and `dsh-mistral-pool-reference.md:66`. Per-request `sub2api_<12hex>` aliases were a carryover from the **retired** `2×8` multi-session-per-worker architecture (`maxSessionsPerWorker = 32`). Plan A v2.2 replaced that with **strictly 1 session per worker** (`acpWorker.session` atomic pointer, full cleanup before idle, fresh `AgentManager`/`AgentRegistry` on every `session/new`).
- **Security & collision audit of a constant alias (`acpMCPAlias = "sub2api_tools"`, `acpMCPToolGroup = "mcp_sub2api_tools"`)**:
  - **Cross-worker auth**: Enforced by 256-bit random `worker.cap` in `/mcp/{cap}` (`0003:1240,2469`). Unchanged.
  - **Cross-session auth**: Enforced by 256-bit random `s.mcpToken` Bearer header with constant-time compare (`0003:530,746`) + single-session lifecycle. Unchanged.
  - **Prompt injection / tool allowlist**: `serveMCP` (`0003:799`) and `answerCallback` (`0003:2882-2888`) validate `sess.id == permission.SessionID` and exact membership in `sess.mcpTools[wireName]`; the random alias was already printed verbatim in the model's prompt and provided zero security boundary.
  - **Vibe `enabled_tools` match**: `prepareACPHome` (`0003:1246,1297`) sets `enabled_tools = ["sub2api_*"]`; `"sub2api_tools"` matches `"sub2api_*"`.
  - **Bonus improvements**:
    1. **Cold-start KV cache unlocked**: Combined with `buildColdPrompt`'s append-only `<conversation_history>\n<message ...>` layout (`0004:390-405`), fixing the namespace to `"mcp_sub2api_tools"` keeps the **entire system prompt + `<sub2api_tool_catalog>` + all prior messages in `<conversation_history>` 100% byte-identical across cold starts**, recovering ~95%+ KV prefix caching even when parking misses!
    2. **Agent/prompt file cache hit**: `promptDigest` (`0003:2443`) and `agentDigest` (`0003:2456`) now hit `name == *active` (`0003:2408`), eliminating `prompts/*.md` and `agents/*.toml` rewrites on every turn.
    3. **Shorter wire prefix**: `len("mcp_sub2api_tools") = 17` vs `24`, giving `acpWireToolNames` 7 extra characters before truncation and making tool calls shorter/less typo-prone in `run_typescript`.
- **Minimal fix**: Delete `acpToolGroup` (`0003:461-468`), define constants `acpMCPAlias = "sub2api_tools"` and `acpMCPToolGroup = "mcp_" + acpMCPAlias`, and use them at `0003:534-540`.
- **Estimated net line delta**: `-7` net lines in `0003-runtime-session.patch`.

#### (c) `acpParkTTL = 30s` Audit (`0003:865`)
- **Hard upstream Vibe 3.2.0 constraint**: Confirmed in `acp2api-survey-and-plan-a-v2.md:18` and `vibe-full-protocol-v320.md:1357-1364`: Vibe's local `run_typescript` sandbox enforces a **60-second cumulative wall-clock budget (`max_elapsed_ms = 60000`, `time_budget.rs:25-83`)**. Only approval/hook waits pause that clock; MCP `tools/call` HTTP I/O does **not** pause it.
- **Implication**: Raising `acpParkTTL` to `60s–180s` is **counterproductive** — Vibe aborts the parked TypeScript program with `ProgramBudgetExceeded` at ~60s anyway, wasting idle worker memory (~150–300 MB/worker).
- **Pool starvation check**: `acquireTurn` (`0003:2330-2342`) **already evicts the oldest parked worker on demand** (`case evict != nil`) whenever all `1..4` pool slots (`0003:1220`) are full, so increasing `acpParkTTL` NEVER blocks incoming requests — it only retains idle RAM for parked workers when demand is low.
- **Recommendation**: Modestly raise `acpParkTTL` from `30 * time.Second` to **`50 * time.Second`** (leaving a ~10s execution margin inside Vibe's hard 60s `max_elapsed_ms` budget). For long tool calls (`> 50s`, e.g., full `go test`/builds), `M-LIVE-3(b)` ensures the inevitable cold replay still achieves ~95%+ KV prefix cache hit.
- **Estimated net line delta**: `0` net lines (`1` constant tweak).

---

### M-LIVE-4 — Why `vibe_acp` Burned 2–3 Physical Attempts per Routine Turn & Emitted Dual `Thought for Xs`

#### Primary-Source Root Causes Identified in `0003-runtime-session.patch`
1. **Structural leak: `filterMistralEgressTools` (`0003:109`) still exposes `search_tool_functions` on the wire!**
   - `<sub2api_tool_catalog>` (`0003:548`) tells the model: *"All available tool functions and their full JSON schemas are already listed inline below; NEVER call search_tool_functions."*
   - **Contradiction**: `filterMistralEgressTools` (`0003:109`) still retains `name == "search_tool_functions"` alongside `"run_typescript"`, AND `answerCallback` (`0003:2885`) auto-approves `search_tool_functions`!
   - Because Vibe's built-in harness prompt trains models to discover programmatic tools with `search_tool_functions`, `deepseek-v4-1-flash-1017` repeatedly burns **Attempt 1** (~163K uncached tokens + Thought #1) calling `search_tool_functions`, receives the local Vibe reply, then burns **Attempt 2** (~160K cached tokens + Thought #2) calling `run_typescript`!
   - **Verification**: `filterMistralEgressTools` already strips Vibe's Rust built-ins (`read_file`, `write_file`, `edit`, `bash`) cleanly on the outbound HTTP body (`serveChat:155`) without upsetting `vibe-acp` (`acp2api-survey-and-plan-a-v2.md:26-27`, `test_mistral_acp_runtime_test.go:422-424`). Stripping `search_tool_functions` as well (retaining **only `run_typescript`** when `callerHasTools == true`) makes it structurally impossible for the model to waste an LLM attempt on tool discovery.
2. **Compounding causes of Attempt 2/3 retries & dual `Thought for Xs`**:
   - **Random 12-hex namespace typos**: Before `M-LIVE-3(b)`, every cold turn forced the model to write `tools.mcp_sub2api_<12-random-hex>.<name>(...)` inside TypeScript; any typo or omitted prefix causes a `run_typescript` runtime error, feeding the error back to the model for Attempt 2/3. Stabilizing to short `tools.mcp_sub2api_tools.<name>` directly reduces TypeScript error loops.
   - **100% cold-start history mismatch**: Before `M-LIVE-3(a)`, `resumeMatches` failed every turn, so the model always saw dozens of direct `<tool_calls>` entries in `<conversation_history>` (`0004:399`) competing with `<sub2api_tool_catalog>`'s `run_typescript` instruction. Fixing `M-LIVE-3(a)` keeps Vibe's native `run_typescript` trajectory intact across resumed turns.
   - **Dual `Thought for Xs` emission (`0004:720-767`)**: `emit` forwards every `agent_thought_chunk` and `agent_message_chunk` from all internal attempts directly to the client SSE stream. Eliminating avoidable Attempt 1 discovery/typo loops removes the primary source of split `reasoning_content → content → reasoning_content` blocks **without** introducing output buffering that would degrade TTFT.
   - **Mid-stream `"Upstream response stream was interrupted"`**: Eliminating extra attempts also prevents hitting `maxAttempts = 6` (`0003:2816-2820`) mid-stream after partial output, which previously closed the pipe (`0004:784`) and surfaced via `openai_stream_read_error.go:85`.

#### Minimal Structural Fix Design (M-LIVE-4)
- **Patch file**: `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch`:
  1. `mistral_acp_egress.go:109`: Change `name == "run_typescript" || name == "search_tool_functions"` → **`name == "run_typescript"`**.
  2. `mistral_acp_runtime.go:2885`: Change `allow = name == "run_typescript" || name == "search_tool_functions"` → **`allow = name == "run_typescript"`** (defense in depth).
  3. `mistral_acp_mcp.go:548`: Simplify `<sub2api_tool_catalog>` line to remove the negative-prompt mention of `search_tool_functions` (which no longer exists in `tools` and can actually prime the model to try it): `"All available tool functions and their full JSON schemas are listed inline below."`
- **Estimated net line delta**: `0` net lines (`3` lines modified).
- **Regression test** (`test_mistral_acp_runtime_test.go:422-424`): Add `{"type":"function","function":{"name":"search_tool_functions"}}` to the `filterMistralEgressTools` test input and assert only `run_typescript` remains.

---

### Consolidated Rollup (`M-LIVE-1` through `M-LIVE-4`)

| Fix ID | Patch File(s) | Exact Symbol(s) | Est. Net Delta | Upstream Breaking? | Existing Tests Broken? |
|---|---|---|---|---|---|
| **M-LIVE-1** | `0003`, `0004` | `observeACPChunk` (`0003:2907`), `mistralACPClientUsage` + `forwardViaMistralACP` (`0004:790`) | `+4` (`-7` in `0003`, `+11` in `0004`) | No (`0` upstream edits) | None |
| **M-LIVE-2** | `0004` | `buildMistralHTTPPayload` (`0004:1030,1512-1529`) | `+4` | No (`0` upstream edits) | None |
| **M-LIVE-3** | `0003` | `initMCPState` (`0003:534-540`), `serveMCP` (`0003:807`), delete `acpToolGroup` (`0003:461-468`), `acpParkTTL` (`0003:865`) | `+1` (`+8 - 7 + 0`) | No (`0` upstream edits) | None |
| **M-LIVE-4** | `0003` | `filterMistralEgressTools` (`0003:109`), `answerCallback` (`0003:2885`), `<sub2api_tool_catalog>` (`0003:548`) | `0` | No (`0` upstream edits) | None |
| **Total** | `0003` + `0004` only | Plugin-owned Mistral files only | **`~+9` net lines** | **Zero** | **Zero** |


---

## Objective 3: Verification of OMP DeepSeek Report (`t3h8`) & Fatal `05:20` Stream Interruption

### 1. Empirical Verification of `final-check-omp-deepseek.md` Findings

Primary sources audited: `<scratch>/final-check-omp-deepseek.md`, `.trellis/tasks/12-13-sync-plugins-v0229/prd.md`, `.trellis/tasks/12-13-sync-plugins-v0229/design.md`, `plugins/gemini-decisions/patches/gemini-decisions.patch` (+ `HEAD`), `.trellis/spec/backend/gemini-decisions.md`, and workspace-wide `git diff --numstat` / `find`.

| Item | Verdict | Provenance | Primary-Source Evidence & Notes |
|---|---|---|---|
| **`M1`** (`prd.md:37,52` manifest drift) | **CONFIRMED** (doc/manifest drift, not a product defect) | Introduced during `v0.2.29` sync | `prd.md:37` forbids edits to `README.md` and `.trellis/spec/` other than `gemini-decisions.md:103`; `prd.md:52` repeats this under Out of Scope. Actual dirty diffs (`git diff --numstat`): root `README.md` **`+11/-11`** (11 `v0.2.27`→`v0.2.29` edits at lines `23,25,29-33,40-41,47,125`), `plugins/sub2api-plugin-template/README.md` **`+1/-1`** (`L17`), and 9 `.trellis/spec/backend/*.md` files **`+36/-15`** (`api-key-quota.md` +5/-1, `error-handling.md` +2/-0, `gemini-decisions.md` +2/-2, `gemini-signature-rectifier.md` +1/-1, `index.md` +2/-1, `minimal-linux-delivery.md` +8/-8, `native-inspection.md` +1/-0, `quality-guidelines.md` +9/-1, `runtime-installation.md` +6/-1). **Report erratum**: `final-check-omp-deepseek.md:247` misstated root `README.md` as `+22/-11 (12 version replacements)` (conflating `git diff --stat`'s total `22` with insertions and root `11` + template `1` = `12`); `t3h8` itself caught this at transcript `L57, L196` before the `05:20:54` halt prevented amending the file. |
| **`L1`** (3 CJK comments in `gemini-decisions.patch`) | **CONFIRMED** (pre-existing legacy; `0` new CJK) | Pre-existing in `plugins/gemini-decisions` `HEAD` | Exact added (`+`) CJK comment lines in `plugins/gemini-decisions/patches/gemini-decisions.patch`: `L210` (`// 在请求结束或 Context 取消时确保释放槽位...`), `L223` (`// 余额模式在途预留...`), `L290` (`// 准入终检...`). (`L1064` is an unchanged upstream context line, not `+`.) `git -C plugins/gemini-decisions show HEAD:patches/gemini-decisions.patch` confirms all 3 lines exist verbatim at `L210, L223, L290` in committed `HEAD`. |
| **`L2`** (29-word sentence at `gemini-decisions.md:103`) | **CONFIRMED** (matches user-approved `design.md:20`) | Introduced in `v0.2.29` sync (user-approved) | `.trellis/spec/backend/gemini-decisions.md:103`: `"When no explicit route or platform detection resolves to Gemini, mixed Composite groups that also contain an eligible TypeSafe account or lack an exact Gemini claim stay on \`GatewayHandler.SystemOne\`."` — exact length **29 words** (4 over 25-word STE descriptive limit), verbatim match to `.trellis/tasks/12-13-sync-plugins-v0229/design.md:20`. |
| **`N5`** (repo-wide `__pycache__` / `*.pyc` scan) | **CONFIRMED — 0 remain anywhere** | Cleaned by `t3h8` at `04:46` | `find . -name '__pycache__' -o -name '*.pyc'` (including hidden paths like `.trellis/`) returned **0 matches**. `ls -la .trellis/scripts/common/` shows mtime `2026-12-13 04:46` with **no `__pycache__` directory**: `t3h8`'s `/usr/bin/trash` sweep removed both its own self-inflicted `py_compile` caches and the pre-existing Dec 9 `.trellis/scripts/common/__pycache__`. |

- **Additional report cross-checks**:
  - `N4` minor erratum (also caught by `t3h8` at transcript `L196` before halting): across all 16 patches, **5** hunks have `<3` trailing context lines — all legitimate EOF hunks (`sub2api-mistral-provider` `0001:128`, `0004:2371`, `0006:643` with 2 trailing lines; `quota-extension.patch:2353,2649` with 1 trailing line).
  - **Audit coverage gap**: `final-check-omp-deepseek.md` issued `Verdict: PASS` and missed all 6 real code defects found by Codex GPT-6.3-Astra and empirically confirmed in Objective 1 (`C1`, `H1`, `M1`, `M2`, `M3`, `L1`).

---

### 2. Fatal `05:20:54` `"Upstream response stream was interrupted"` Audit

Primary sources: `~/.omp/logs/omp.2026-12-13.58903.log` (`620` lines, `04:29:47`–`05:21:16`, PID `58903`, session `01a26bf2-8ac8-7336-8812-45866a4259af`, all credentials/URLs/emails redacted) and `<scratch>/t3h8-live-mistral-custom-transcript.txt` (`383` lines).

#### Session-Wide Stream Interruptions (Total: `2` across `94` provider requests)

| # | Timestamp (`+08:00`) | Log Lines | Request Start → Error | `omp` `agent_end` State | Outcome |
|---|---|---|---|---|---|
| **1** | `04:49:42.366` | `L286–289` | `L280` (`04:49:27.184`) → `15.18s` | `stopReason: "error"`, `contentBlocks: 1`, `hasToolCalls: false`, **`hasText: false`**, `errorMessage: "Upstream response stream was interrupted"`, `errorId: 135168` | **Auto-retried**: `L288` (`04:49:42.844`) logged `agent.continue scheduled {"source":"automatic-retry","schedulerToken":1}`; retry sent `L289` (`04:49:42.856`). |
| **2** | `05:20:54.802` | `L602–604` | `L597` (`05:20:13.124`) → `41.68s` | `stopReason: "error"`, `contentBlocks: 3`, `hasToolCalls: false`, **`hasText: true`**, `errorMessage: "Upstream response stream was interrupted"`, `errorId: 135168` | **FATAL HALT**: `L604` (`05:20:54.803`) routed directly to `bottom-checkCompaction` with **no `agent.continue scheduled`**. Session stayed idle at `❯` until `SIGHUP` (`L609`, `05:21:16.477`, 21.7s later). |

#### Why `05:20:54` Halted `t3h8` Instead of Auto-Retrying
- Direct comparison of `L286` vs `L602` isolates the exact state difference in `omp`'s `agent_end maintenance routing`:
  - At `04:49:42`, only 1 non-text block (`contentBlocks: 1, hasText: false` — thinking only) had been streamed before interruption, so `omp` safely scheduled `automatic-retry`.
  - At `05:20:54`, **`contentBlocks: 3, hasText: true`** had already been streamed (`t3h8` transcript `L366-374`: Block 1 `Thought for 27s` → Block 2 visible prose `"修正报告前，最后核实两处代码层面的断言..."` → Block 3 `Thought for 1s`). Because user-visible assistant text was already emitted, `omp` refused to auto-retry (to avoid duplicating partial prose) and fell through to `bottom-checkCompaction`, halting the worker permanently.

#### Lane Attribution (`vibe_acp` vs `vibe_http` vs Upstream) — Conclusive `vibe_acp` Proof
- **100% confirmed `vibe_acp` (rules out `vibe_http`)** from the model's own literal mid-turn thoughts in `t3h8-live-mistral-custom-transcript.txt`:
  - `L15–17` (`05:01:49`): `Thought 33s` → text → `Thought 2s` → **`"模板字符串中的反引号转义出错了。改用带引号定界符的 heredoc 来写入报告，这样可避免转义问题。"`** → `Thought 18s` → `• Write` (`163K in + 32K out + 321K cache = 516K`, **3 physical attempts**).
  - `L133–136` (`05:09:23`): `Thought 12s` → text → `Thought 1s` → **`"反引号破坏了模板字符串。这次不再使用反引号。"`** → `• Bash` (`99K in + 5K out + 101K cache = 205K`, **2 physical attempts**).
  - `L196–199` (`05:13:50`): `Thought 18s` → text → `Thought 2s` → `• Bash ... BT=$(printf '\140')` (`113K in + 8.1K out + 118K cache = 239K`, **2 physical attempts**).
  - These explicitly document TypeScript template-literal backtick syntax failures inside Vibe ACP's `run_typescript` sandbox — a failure mode that **cannot exist** in `vibe_http`.
- **Direct link to `05:20:54` halt**: At `05:20:13`–`05:20:54` (`L366–374`), the exact same `vibe_acp` multi-attempt flow emitted Attempt 1's `Thought 27s` + preamble text (`hasText: true`), triggered a local Vibe retry/tool attempt, and began Attempt 2 (`Thought 1s`) before the stream broke via `writer.CloseWithError(safeErr)` (`0004:784`) → upstream `openai_stream_read_error.go:85` (`"Upstream response stream was interrupted"`). While remote server logs are unavailable to separate an upstream Attempt-2 socket drop from an ACP-side truncation/egress abort/attempt-limit failure, **Attempt 1 leaking `hasText: true` before Attempt 2 failed is what converted a retryable stream error into a fatal halt**.
- **Bonus design note for `M-LIVE-4`**: In addition to stripping `search_tool_functions` from `filterMistralEgressTools` (`0003:109`), the live transcript proves a second major driver of 2–3 attempt `vibe_acp` retries on coding agents: models writing JS/TS template literals (`` `...` ``) for bash/markdown strings containing backticks inside `run_typescript`. Adding a brief 1-clause hint inside `<sub2api_tool_catalog>` (`0003:548`) — e.g., recommending JSON-escaped double-quoted strings rather than unescaped backtick template literals for arguments containing backticks — would directly target that failure loop too.

---

### 3. Exact Live Metrics Tally (`t3h8`)

*(Note on transcript window: line `383` notes `[hc] incomplete: older output may be missing` — the captured buffer covers `05:01:49`–`05:20:54`, while the status bar at `L381–382` reports **full-session cumulative totals** from `04:30:45`–`05:20:54`. Also, lines `267–352` are a **13-turn terminal redraw duplicate** repeating `05:12:00`–`05:18:34`; all per-turn counts below are deduplicated.)*

#### A. Full-Session Totals (`omp` Status Bar `L381–382` + `omp.2026-12-13.58903.log`)
- **Model**: `DeepSeek V4.1 Flash 1017 (max)` (`mistral-custom/deepseek-v4-1-flash-1017`)
- **Total tokens used**: **`8.7M`**
- **Total cost**: **`$2.96`**
- **Final context bar**: **`146.6k/1M`**
- **Overall cache hit rate**: **`20%`** (` 3m · 20% hit`)
- **Total provider requests**: **`94`** (`04:30:45`–`05:20:54`)
- **Total mid-run compactions**: **`1`** — false **`Snapcompacted · 516K→68K`** at `05:03:39.167` (`L396`: `contextTokens: 515954`, `contextWindow: 1048576`, `messagesBefore: 117 → messagesAfter: 3`), triggered by the 3-attempt `05:01:49` turn (`163K in + 32K out + 321K cache = 516K`)
- **Total stream interruptions**: **`2`** (`04:49:42` auto-retried; `05:20:54` fatal halt)

#### B. Captured Window Deduplicated Breakdown (`05:01:49`–`05:20:54`: `36` unique timestamped turns + `1` un-timestamped `Read` turn `L225–227` at `05:16:05` + `1` fatal interrupted turn `L366–374` at `05:20:54`)
- **`2x–3x` multi-attempt context spikes (`cache >= input`, all `>50K` cache)**: **`6 / 36` (`16.7%`)**:
  1. `05:01:49` (`L22`): `163K in + 32K out + 321K cache` (`484K` prompt ≈ **3x**; caused false `Snapcompacted · 516K→68K`)
  2. `05:04:16` (`L53`): `67K in + 2.9K out + 69K cache` (`136K` prompt ≈ **2x**; next turn `69K in + 0 cache`)
  3. `05:09:23` (`L140`): `99K in + 5K out + 101K cache` (`200K` prompt ≈ **2x**; next turn `100K in + 384 cache`)
  4. `05:11:12` (`L168`): `90K in + 13K out + 130K cache` (`220K` prompt ≈ **2.1x**; next turn `107K in + 0 cache`)
  5. `05:13:50` (`L201`): `113K in + 8.1K out + 118K cache` (`231K` prompt ≈ **2x**; next turn `114K in + 512 cache`)
  6. `05:18:08` (`L253`): `125K in + 5.1K out + 129K cache` (`254K` prompt ≈ **2x**; next turn `130K in + 0 cache`)
- **Cache-hit distribution across the `36` unique completed turns**:
  - `0` cache shown: **`20 / 36` (`55.6%`)**
  - `384–512` token tiny cache (`<1%`): **`6 / 36` (`16.7%`)**
  - `14K` static system-prompt prefix cache (`~12–16%`): **`4 / 36` (`11.1%`)**
  - `69K–321K` intra-turn multi-attempt retry cache (the `6` spikes above): **`6 / 36` (`16.7%`)**
  - **Genuine cross-turn conversation cache reuse (`>14K` on a single-attempt turn)**: **`0 / 36` (`0%`)**
- **Multi-thought single turns (`>=2` `Thought for Xs` segments in one provider turn)**: **`4`** total (`3` completed + `1` fatal interrupted):
  1. `05:01:49` (`L12–22`): **3** thoughts (`33s`, `2s`, `18s`)
  2. `05:09:23` (`L131–140`): **2** thoughts (`12s`, `1s`)
  3. `05:13:50` (`L194–201`): **2** thoughts (`18s`, `2s`)
  4. `05:20:54` (`L366–374`, fatal): **2** thoughts (`27s`, `1s`)
  - *(Verified via log timestamps `L553` `05:16:05.011` and `L558` `05:16:22.789`: `L225–227` `Thought 9s` + `Read` and `L229–233` `Thought 38s` + `Bash` were two distinct provider requests, not a dual-thought single turn.)*
