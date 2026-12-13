# Research: Sub2API `v0.2.27 -> v0.2.28` Deep Behavioral & Logic-Interaction Audit (`sub2api-mistral-provider` v5.3)

- **Query**: Deep code-level behavioral & logic-interaction audit of `Wei-Shaw/sub2api v0.2.27 -> v0.2.28` (`4f41f253 -> aa5d53fe`) against `plugins/sub2api-mistral-provider` (v5.3) across all 6 subsystems.
- **Scope**: internal (`upstream-v0227`, `upstream-v0228`, pristine v5.3 applied tree `<tmp>/.sub2api-v5-build-tmp/wt`, `plugins/sub2api-mistral-provider/patches/*`)
- **Date**: 2026-12-11

---

## A. Real Logic Conflicts / Runtime Bugs Caused by `v0.2.28` Changes

### A1. [CRITICAL] Two-Way Pricing Conflict & Ollama Cloud Pricing-Gate Bypass (`billing_service.go`, `mistral.go`)

- **Files**: `billing_service.go:1080-1085,1222-1235,1458-1460,1688-1783`, `pricing_service.go:1353-1367,1515-1538`, `account_ollama_cloud_pricing_gate.go:48-79`, `openai_gateway_ollama_cloud_pricing_preflight.go:176-232`, `mistral.go:44-101`
- **`v0.2.28` Lookup Chain (`getModelPricingAt` -> `PricingService` -> `getFallbackPricing`)**:
  - When `normalizePricingModelNameForLookup(model)` detects a `:tag` (`model_pricing_resolver.go:155-162`):
    1. Pass 1 (`billing_service.go:1694`): `getModelPricingAtOnce(model, pricingAt, identifiedOnly=true)` -> `GetIdentifiedModelPricing(model)` (`extractBaseName` now returns `""` for non-Bedrock `:tag` at `pricing_service.go:1518-1523`), then exact map `s.fallbackPrices[model]` (`L1769`).
    2. Pass 2 (`L1697`): `getModelPricingAtOnce(stripped, pricingAt, identifiedOnly=true)` (positive token rate only).
    3. Pass 3 (`L1701`): `getModelPricingAtOnce(model, pricingAt, identifiedOnly=false)` -> `GetModelPricing(model)`, then `s.getFallbackPricing(model)` (`L1771`).
  - When `model` has NO `:` (e.g. `"mistral-large-3"`, `"mistral-large-3-latest"`, `"mistral-large-latest"`, `"mistral-large-2512"`, `"deepseek-v4-1-flash-1017"`), Pass 3 runs directly (`L1709`).
- **Correction to Prior Audit (`v0228-rebase-audit.md`)**:
  - Literal `"mistral-large-3:675b"` hits `s.fallbackPrices["mistral-large-3:675b"]` (`$0.50/$1.50`, cache `$0.50`) in Pass 1 (`L1769`) **without ever calling `getFallbackPricing`**. The 3 upstream tests (`composite_pool_audit_r6_test.go:159`, `ollama_cloud_pricing_test.go:49,369`, `ollama_cloud_dynamic_catalog_pricing_test.go:44`) pass via Pass 1 regardless of `getFallbackPricing` ordering.
- **Actual Two-Way Conflict Inside `getFallbackPricing`**:
  - **Placement 1 — BEFORE L1458 (v5.3 original position `L1235`)**:
    1. **Ollama Cloud `-cloud` / variant tags hijacked**: `"mistral-large-3:675b-cloud"` (documented real request form, `billing_service.go:1446`; misses Pass 1 literal and Pass 2 stripped `"mistral-large-3"`) enters `getFallbackPricing` in Pass 3. `isMistralModel` matches `"mistral-"` -> `mistralFallbackPricing` bills `$0.70/$2.10` (`$0.07` cache) instead of Ollama Cloud's L1458 `$0.50/$1.50` (`$0.50` cache). Direct `getFallbackPricing("mistral-large-3:675b")` calls also return `$0.70/$2.10`.
    2. **Unpriced Ollama Cloud models bypass `v0.2.28` pricing gates**: Any unpriced Ollama Cloud colon-tagged model matching `mistralModelPrefixes` (`"devstral:24b"`, `"codestral:22b"`, `"mixtral:8x7b"`, `"mistral-nemo:12b"`, `"mistral-small3.2:24b"`, `"ministral-3:8b"`) gets a Mistral offline price card instead of `nil`, bypassing both `validateOllamaCloudAccountModelPricingGate` (`account_ollama_cloud_pricing_gate.go:69`) and `enforceOllamaCloudRequestPricingPreflight` (`openai_gateway_ollama_cloud_pricing_preflight.go:226`).
  - **Placement 2 — AFTER L1458 (L1571, as done in the unreviewed rebase)**:
    1. **Official Mistral `"mistral-large-3*"` hijacked by Ollama Cloud L1458**:
       ```go
       if strings.Contains(modelLower, "mistral-large-3") {
           return s.fallbackPrices["mistral-large-3:675b"]
       }
       ```
       Official Mistral `"mistral-large-3"`, `"mistral-large-3-latest"`, `"mistral-large-3-2512"` (no `:`), `"mistral/mistral-large-3"` (if absent from LiteLLM), AND fine-tuned `"ft:mistral-large-3:org:id"` (misses Pass 1 & 2 -> Pass 3) ALL match L1458 **before L1571**:
       - Live LiteLLM lookup `s.pricingService.GetModelPricing("mistral/" + model)` (`mistral.go:90`) is **completely bypassed**.
       - Official Mistral `"mistral-large-3*"` is silently billed at Ollama Cloud's `$0.50/$1.50` with **`$0.50` cache read** (7.1x Mistral's `$0.07` cache read) instead of live LiteLLM or Mistral's `$0.70/$2.10` (`$0.07` cache).
    2. **Ollama pricing-gate bypass persists**: `"devstral:24b"`, `"codestral:22b"`, `"mixtral:8x7b"`, `"mistral-nemo:12b"`, `"mistral-small3.2:24b"` still reach L1571 and bypass both Ollama pricing gates.
  - **Other checked models**: `"mistral-large-latest"` / `"mistral-large-2512"` (no `:`, no `"mistral-large-3"`) and `"deepseek-v4-1-flash-1017"` (`isMistralModel == false`, hits `L1333`) are unaffected. **Critical edge case**: Mistral fine-tuned IDs (`"ft:mistral-small-latest:abc"`, `test_mistral_service_test.go:263`) ALSO contain `:`, so any colon-tag rejection MUST exclude `ft:` (`!strings.HasPrefix(model, "ft:") && strings.Contains(model, ":")`).
- **Options (not pre-selected)**:
  - **Option 1**: Keep `s.mistralFallbackPricing(modelLower)` at v5.3 L1235 (before L1458) AND reject non-`ft:` colon-tagged models (in `mistralFallbackPricing` alone, or in `isMistralModel` which also fixes A3). Preserves official Mistral `"mistral-large-3*"` live LiteLLM + `$0.70/$2.10` + `ft:*`, lets `"mistral-large-3:675b*"` hit L1458 (`$0.50/$1.50`), and closes the Ollama pricing-gate bypass for `"devstral:24b"` / `"mixtral:8x7b"` / `"codestral:22b"`.
  - **Option 2**: Move `s.mistralFallbackPricing` to L1571 AND narrow upstream L1458 to colon-tagged names (`"mistral-large-3:"`). Touches upstream Ollama logic and still needs non-`ft:` colon filtering in `mistralFallbackPricing` to close the gate bypass.
  - **Option 3**: Keep L1571 without colon-tag filtering (current unreviewed rebase). Leaves both official Mistral `"mistral-large-3*"` misbilling and Ollama gate bypass open.

---

### A2. [CRITICAL] `v0.2.28` WS HTTP-Bridge `previous_response_id` Guard Breaks Turn 2+ on Mistral `vibe_acp` (`openai_ws_forwarder_ingress.go`, `mistral_acp.go`)

- **Files**: `openai_ws_forwarder_ingress.go:710-728,905-913`, `openai_ws_http_bridge.go:614-618,726,829-833`, `mistral_http.go:1086-1124,1182-1241`, `mistral_acp.go:896-944`, `apicompat/chatcompletions_responses_bridge.go:1677-1680`
- **Exact Runtime Failure Trace**:
  1. `v0.2.28` added a fail-loud guard in the WS HTTP bridge (`openai_ws_forwarder_ingress.go:710-728`): any turn with `previous_response_id != ""` is closed with `1008 StatusPolicyViolation` unless `parent == bridgeLastResponseID && bridgeReplayInputExists && len(bridgeReplayInput) > 0` (or `resolvedBoundAPIKey` for OpenAI APIKey, or `PlatformGrok`).
  2. After Turn 1 (`L905-909`), `bridgeLastResponseID` is populated from **`result.RequestID`**:
     ```go
     responseID := strings.TrimSpace(result.RequestID)
     bridgeLastResponseID = ""
     if result.UpstreamTerminalEvent == "response.completed" || result.UpstreamTerminalEvent == "response.done" {
         bridgeLastResponseID = responseID
     }
     ```
  3. On Turn 1, `doMistralWSBridgeRequest` (`mistral_http.go:1100`) creates `state := apicompat.NewChatCompletionsToResponsesStreamState(originalModel)` with synthetic `state.ResponseID = "resp_..."`. `mistralChatResponsesBody` emits `response.created`/`response.completed` carrying `response.id = "resp_..."`. `proxyOpenAIWSHTTPBridgeTurn` parses `eventResponseID = "resp_..."` (`openai_ws_http_bridge.go:829-833`), sets `result.RequestID = "resp_..."` (`L726`), and `result.UpstreamTerminalEvent = "response.completed"`.
  4. **`vibe_http` and `payg` PASS**: `state.usedACP == false` -> `finalizeMistralForward` returns early (`mistral_acp.go:900`), leaving `result.RequestID = "resp_..."` -> `bridgeLastResponseID == "resp_..."` -> Turn 2+ passes `L711` and replays `bridgeReplayInput`.
  5. **`vibe_acp` FAILS 100% ON TURN 2+**: `proxyOpenAIWSHTTPBridgeTurn` defers `finishMistral()` (`openai_ws_http_bridge.go:614-618`). Because `state.usedACP == true`, `finalizeMistralForward` (`mistral_acp.go:920,931`) runs:
     ```go
     out.RequestID = firstNonEmpty(turn.requestID, out.RequestID)
     ...
     for i, attempt := range turn.attempts {
         ...
         out.RequestID = firstNonEmpty(attempt.RequestID, out.RequestID)
     ```
     This **overwrites `result.RequestID`** from the client-visible `"resp_..."` with Mistral's physical HTTP `X-Request-Id` / `chatcmpl-...` (`mistral_acp_egress.go:202`, `mistral_acp_runtime.go:1203,2093`). `bridgeLastResponseID` (and `stateStore.BindResponseAccount` at `L912`) records the wrong ID. When Turn 2 sends `previous_response_id: "resp_..."`, `parent == bridgeLastResponseID` is **always `false`**, terminating the WS with `1008 StatusPolicyViolation`. (Worked on `v0.2.27` because no `bridgeLastResponseID` check existed.)
- **Turn 1 Shift**: Turn 1 with unknown `previous_response_id` now hits `L721` before `doMistralWSBridgeRequest` (`mistral_http.go:1088`), emitting `1008` with upstream's message instead of `"Mistral requires complete response history"` (direct unit tests in `test_mistral_service_test.go:370-376` call `doMistralWSBridgeRequest`/`proxyOpenAIWSHTTPBridgeTurn` directly and still pass).
- **Options (not pre-selected)**:
  - **Option 1**: In `finalizeMistralForward` (`mistral_acp.go:920,931`), skip overwriting `out.RequestID` when `out.OpenAIWSMode && out.RequestID != ""` (keeps client-visible `"resp_..."` for WS bridge while preserving upstream `X-Request-Id` on HTTP endpoints and in `appendOpsUpstreamError` at `L939`).
  - **Option 2**: Save/restore `result.RequestID` in `openai_ws_http_bridge.go:614-618` around `finishMistral()`.

---

### A3. [HIGH] Composite Group Pool Pollution for `mistral-large-3:675b` (`composite_platform.go`, `composite_account_claims.go`, `mistral.go`)

- **Files**: `composite_platform.go:204-208` (WT), `composite_account_claims.go:53-110`, `gateway_service.go:1670-1743`, `composite_route_resolver.go:138-154`, `ollama_cloud_models.go:23`, `mistral.go:44-56`
- **Trigger**: Composite group contains BOTH an `ollama_cloud` account exposing `"mistral-large-3:675b"` (`extra.allowed_models` or `model_mapping`) AND a default `mistral` account with empty `model_mapping` (allow-all).
- **Execution Trace**:
  - `resolveCompositeModelOwnership` scans `domain.ConcretePlatformIDs()` (both `ollama_cloud` and `mistral`).
  - `CompositeAccountClaimStrength(ollamaAcc, "mistral-large-3:675b")` (`L89-98`) -> `CompositeClaimExplicit`.
  - `CompositeAccountClaimStrength(mistralAcc, "mistral-large-3:675b")` (`L101-107`): empty mapping -> `DetectModelPlatform("mistral-large-3:675b")` -> `isMistralModel` -> `(PlatformMistral, true)` AND `mistralAcc.IsModelSupported("mistral-large-3:675b")` -> `true` -> **`CompositeClaimExplicit`**.
  - Ownership therefore builds an **`account_pool` of `["mistral", "ollama_cloud"]`** (`composite_route_resolver.go:141-153`) instead of routing solely to `ollama_cloud`. When the pool schedules the `mistral` account, it sends `"mistral-large-3:675b"` to `https://api.mistral.ai/v1`, failing with upstream 400/404.
  - Note: Without a `mistral` account in the group, `ollama_cloud` claims `"mistral-large-3:675b"` cleanly (`TargetPlatform=ollama_cloud`). If `ollama_cloud` omits it, detector fallback returns `PlatformMistral` (consistent with upstream's `gpt-oss:120b` -> `openai`, `glm-5.3` -> `zhipu` tests in `composite_platform_test.go:258-281`).
- **Options (not pre-selected)**:
  - **Option 1**: Reject non-`ft:` colon-tagged names in `isMistralModel` (`!strings.HasPrefix(normalized, "ft:") && strings.Contains(normalized, ":")`). Resolves **both A1 and A3** while keeping explicit `model_mapping` claims and `ft:mistral-*` intact.
  - **Option 2**: Keep `isMistralModel` unchanged (matching upstream's `gpt-oss:120b` detector convention) and require explicit `model_mapping`/routes when mixing `mistral` + `ollama_cloud` in a composite group.

---

### A4. [MEDIUM] `HasIdentifiedPositiveTokenPricing` Blind Spot for Mistral in Composite Groups (`billing_service.go`, `openai_gateway_usage.go`, `gateway_usage_billing.go`)

- **Files**: `billing_service.go:1642-1657`, `openai_gateway_usage.go:318-324`, `gateway_usage_billing.go:962-969`, `pricing_service.go:1389-1407`
- **Behavior**: In `v0.2.28`, `openai_gateway_usage.go:318-324` switches `concreteBillingModel` from `result.Model` to `result.UpstreamModel` in `composite` groups whenever `!s.billingService.HasIdentifiedPositiveTokenPricing(result.Model)`. Because LiteLLM keys Mistral models as `"mistral/<model>"` (not bare names) and Mistral's fallback table is in `mistralFamilyPrices` rather than `s.fallbackPrices`, `HasIdentifiedPositiveTokenPricing("mistral-large-latest")` returns **`false`**. Thus composite remaps of standard Mistral public models (e.g. `"mistral-large-latest" -> "mistral-small-latest"`) bill `UpstreamModel` rather than `result.Model` (unlike Claude/GPT/DeepSeek/Grok). (Parallels pre-existing `HasIdentifiedTokenPricing` behavior for `UpstreamResponseModel`.)
- **Options**: Leave as-is (billing actual upstream model on remap), or add `"mistral/" + model` lookup to `HasIdentifiedTokenPricing` / `HasIdentifiedPositiveTokenPricing`.

---

### A5. [LOW / OBSERVABILITY] Scheduler `model_rate_limited` Diagnostics Miss Mistral Wallet Holds (`model_rate_limit.go`)

- **Files**: `model_rate_limit.go:43-149`, `openai_account_scheduler.go:1392-1402`, `gateway_scheduling.go:2741-2749`, `mistral.go:562`
- **Behavior**: `v0.2.28`'s `activeModelRateLimitDiagnostic(ctx, requestedModel)` only iterates `a.modelRateLimitKeysForRequest(ctx, requestedModel)` (which omits Mistral scopes `"mistral:shared"`, `"mistral:vibe"`, `"mistral:api"`, `"mistral:overage"`), AND `"mistral_upstream_limit"` is absent from `modelRateLimitDiagnosticReasonPrefixes` (`L116-135`). Scheduler diagnostics therefore classify Mistral wallet holds as `"other"`. (Correction to prior audit: adding `"mistral_upstream_limit"` to `modelRateLimitDiagnosticReasonPrefixes` alone is insufficient without hooking `activeModelRateLimitDiagnostic`.) Scheduling decisions themselves remain unaffected (`isModelRateLimitedWithContext` still calls `a.mistralLane`).

---

### A6. [LOW / TEST & CATALOG INVARIANTS] Strict Array Ordering for `ollama_cloud` (`platformCatalog.builtin.json`, `CreateAccountModal.spec.ts`)

- `TestFrontendBuiltinPlatformCatalogInSync` (`platform_catalog_test.go:124-139`) uses strict `require.JSONEq`: `platforms[]` and `composite_precedence[]` order in `platformCatalog.builtin.json` MUST match `domain/platforms.go` `platformList`. `ProviderProfileInfo.DefaultAPIProtocol` has `omitempty` (`platform_catalog.go:29`), so Mistral omits it cleanly.
- `CreateAccountModal.vue:280` renders hardcoded `Ollama` AFTER `v-for="spec in extraMultiProtocolPlatforms"` (`command_code`, `cline`, `mistral`), so `CreateAccountModal.spec.ts:827` MUST expect `['OpenCode', 'Command Code', 'Cline', 'Mistral', 'Ollama']`.

---

## B. New Upstream Redundancies / Dead Hooks Introduced by `v0.2.28`

| # | Location | Native `v0.2.28` Behavior | Mistral Hook Status & Nuance |
|---|---|---|---|
| B1 | `account_repo_mistral_quota.go:60-65` vs `scheduler_cache.go:1656` | `filterSchedulerCredentials` now projects `"account_mode"`, `"api_protocol"`, `"api_base_urls"`. | Redundant for all valid non-nil `account_mode`. **Subtlety**: `filterSchedulerCredentials` (`L1659`) skips `value == nil`, whereas `projectMistralSchedulerMetadata` preserves an explicit JSON `null` key (making `mistralAccountSettings` reject corrupted rows instead of defaulting to `vibe_http`). Lines 66-73 (`allow_api_fallback` + `MistralManagedExtraKeys`) remain **required**. |
| B2 | `admin_account.go:1101` (`BulkUpdateAccounts` prefetch `if`) | Prefetch `if` now includes `\|\| input.Schedulable != nil \|\| input.Status != "" \|\| len(input.Extra) > 0`. | `\|\| mistralPolicyTouched` is **100% redundant** (`modeTouched` => `len(Credentials) > 0`; `fallbackTouched` => `len(Extra) > 0`). Only the validation loop after `cachedTargets` load (`L1121`) is needed. |
| B3 | `UserPlatformQuotaModal.spec.ts` hunks #2-#5 | Replaced hardcoded `13`/`39` with `QUOTA_PLATFORMS.length` (`L145,160,183,316`). | Hunks #2-#5 in `0006` are obsolete; keep hunk #1 only. |
| B4 | `mistral_http.go:1087-1091` vs `openai_ws_forwarder_ingress.go:710-728` | Ingress now rejects unresolved Turn 1 `previous_response_id` with `1008` before calling `proxyOpenAIWSHTTPBridgeTurn`. | `doMistralWSBridgeRequest` `turn <= 1` guard is unreachable via full `ForwardWebSocket`, but still exercised by unit tests (`test_mistral_service_test.go:370-376`) and benign defense-in-depth. |

---

## C. Pure Mechanical Context Re-Anchors (Zero Logic Change)

All remaining 23 failing files on `v0.2.28` are pure `ollama_cloud` enumeration/context collisions with zero logic impact on Mistral:
- **`0001` (12 files)**: `config.go:2235`, `domain/constants.go:42`, `domain/platforms.go:52`, `domain/platforms_test.go`, `gateway_handler.go:1471,1762`, `error_passthrough_rule_test.go:24`, `api_contract_test.go:869,1195`, `channel_service_test.go:2130`, `composite_platform_test.go:320`, `domain_constants.go:56`, `platform_list_test.go` (5 hunks), `upstream_models.go:751`.
- **`0004` (2 files)**: `account_test_service.go:395` (after `if account.IsOllamaCloud()`), `openai_gateway_cc_pipeline.go:231` (after `enforceOllamaCloudRequestPricingPreflight`, which returns `nil` when `!account.IsOllamaCloud()`).
- **`0005` (1 file)**: `admin_account.go:1042` (hunk #7 after `OllamaCloudAllowedModelsExtraKey` check, gated on `account.IsOllamaCloud()`).
- **`0006` (8 files)**: `settings.authSourceDefaults.spec.ts:16`, `CreateAccountModal.vue:4616`, `credentialsBuilder.platformCatalog.spec.ts:62,71`, `credentialsBuilder.ts:415-421`, `UseKeyModal.vue:1324,1343`, `platforms.spec.ts:31,64,68`, `types/index.ts:951`, `platformCatalog.builtin.json:317,326` (subject to A6 ordering).

---

## D. Verified Safe Upstream Changes (Line-by-Line Traced)

| Subsystem / Files | `v0.2.28` Feature Traced | Code-Level Proof of Safety for Mistral |
|---|---|---|
| **Composite Pools** (`composite_generic_pool.go`, `composite_pool_policy.go`, `composite_pool_attempt_policy.go`, `server/routes/gateway.go`, `openai_gateway_scheduling.go`, `gateway_handler.go`, `openai_gateway_handler.go`) | Cross-family & OpenAI-family composite account pools, per-attempt quota/channel policy, `RequiresOpenAIProtocolChain`, `genericCompositePoolAccountServable`, `GenericCompositePoolCountableAccount`, `dispatchOpenAICompatibleGateway`. | `domain.UsesOpenAIGateway(PlatformMistral) == true`, `IsOpenAICompatible() == true`, `IsMultiProtocolAPIKey() == true`, `GetAnthropicProtocolBaseURL() == ""`. Both `chat_completions` (default) and `adaptive` Mistral accounts yield `genericCompositePoolAccountServable == true` (`L84`/`L95`), `GenericCompositePoolCountableAccount == false` (`L110`/`L113`), `compositePoolAccountDelegatesToOpenAI == true` (`L339,349`), `compositePoolAccountDelegatesResponsesToOpenAI == true` (`L363`), `compositePoolAccountDelegatesChatCompletionsToOpenAI == true` (`L376`). OpenAI-family pools enter `OpenAIGatewayHandler`; cross-family pools enter `GatewayHandler` and delegate Mistral to `OpenAIGatewayService` + `submitDelegatedOpenAIUsage`. `openai_gateway_handler.go:211-225,339-366` dynamically cover `IsMultiProtocolAPIKeyProvider` / `PlatformGatewayOpenAI`. `isResponsesWebSocketCompositePlatform` (`L372`) stays `openai`/`grok` (unchanged from `v0.2.27`). |
| **Account Protocol & Models** (`account.go`, `provider_profile.go`, `upstream_models.go`, `account_handler.go`, `admin_group.go`) | `DefaultAPIProtocol`, `GetAPIProtocol()`, `GetOpenAIBaseURL()` empty return for multi-protocol without default, `IsModelSupported()` Ollama gate, `upstream_models.go:1239`, `account_handler.go:2979`. | Mistral profile sets `DefaultAPIProtocol: ""` (keeps `chat_completions` default), `Routing: ProviderRoutingByInbound`, and `https://api.mistral.ai/v1` for all 3 modes -> `GetOpenAIBaseURL()`/`GetOpenAIFormatBaseURL()` never empty. Mistral's `account.go:1579` guard rejects `api_protocol="anthropic"`. `IsModelSupported` Ollama gate checks `a.IsOllamaCloud()`. `account_handler.go` Mistral check precedes `IsTypeSafe`/`IsOllamaCloud`. Unchanged non-regression parity omissions (`cline`/`command_code`-like): `admin_group.go:303`, `account_service.go:261`, `openai_codex_models_service.go:1211,1374`, `GroupsView.vue:160`. |
| **Forwarding, Compression & Streaming** (`openai_gateway_forward.go`, `openai_gateway_chat_completions*.go`, `openai_gateway_messages.go`, `openai_gateway_cc_pipeline.go`, `openai_plugin_transport.go`, `openai_ws_http_bridge.go`, `openai_gateway_count_tokens.go`) | `applyCodexRequestCompression` (zstd), `requestView`/`bodyValidated`/namespace strip, Ollama `max_tokens`/reasoning compat, `MarkResponseCommitted` in `writeOpenAIResponsesFallbackError` & `writeAnthropicError`, `openAIWSHTTPBridgeThreshold(account)`, `shouldEstimateOpenAIInputTokensLocally`. | `applyCodexRequestCompression` (`openai_codex_request_compression.go:54`) requires `IsCodexRequestCompressionEnabled()` -> `IsOpenAIOAuthLike()` (`PlatformOpenAI` + OAuth/SetupToken) -> **cannot trigger on Mistral**. `shouldForwardOpenAIResponsesViaRawChatCompletions` (`openai_gateway_forward.go:1445-1456`) returns `true` for Mistral (`chat_completions` & `adaptive`), exiting `/v1/responses` to raw CC before `requestView`/L634; `/v1/chat/completions` returns early at L99; `/v1/messages` resolves `APIProtocolChatCompletions` at L74 -> `sendMistralCCUpstreamRequest`. Ollama raw CC helpers gate on `isOllamaCloudOutboundBaseURL`/`IsOllamaCloud()`. `MarkResponseCommitted` in `writeOpenAIResponsesFallbackError` (`L431`) prevents double-write on Mistral's `validateMistralResponsesHistory` 400. `shouldEstimateOpenAIInputTokensLocally` (`L153`) returns `true` for `IsMultiProtocolAPIKey()`. |
| **Account Test & Repo/RateLimit/Quota** (`account_test_service.go`, `account_repo.go`, `ratelimit_service.go`, `cn_provider_quota_service.go`, `admin_account.go`) | `testOllamaCloudAccountConnection` (`L393`), `BulkUpdate` Ollama `api_base_urls` `CASE` (`account_repo.go:3247`), `HandleUpstreamModelNotFound` pool-mode skip (`ratelimit_service.go:2669`), Ollama save-time pricing gate. | `testOllamaCloudAccountConnection` gates on `IsOllamaCloud()` -> Mistral (`vibe_http`/`vibe_acp`/`payg`) hits `testMistralConnection`. `account_repo.go:3247` is `CASE WHEN platform = 'ollama_cloud' ... ELSE credExpr END`; `wrapMistralBulkExtra` and all 4 Mistral cleanup hooks remain intact. `HandleUpstreamModelNotFound` pool-mode skip aligns with `handleMistralUpstreamError` (`mistral.go:523`). `cn_provider_quota_service.go` has 0 diff. All `validateOllamaCloudAccountModelPricingGate` calls in `admin_account.go` no-op when `!account.IsOllamaCloud()`. |
| **Frontend Admin UI** (`EditAccountModal.vue`, `CreateAccountModal.vue`, `AccountUsageCell.vue`, `BulkEditAccountModal.vue`, `credentialsBuilder.ts`, `useModelWhitelist.ts`, `UseKeyModal.vue`, `PlatformUsageBreakdown.vue`, `UserPlatformQuotaModal.vue`, `ccswitchImport.ts`) | `defaultProviderApiProtocol`, URL-preserving watchers, `allowed_models` load/cleanup, Ollama credits UI, Codex zstd toggle, `showUsageWindows` L882 `ollama_cloud` branch, `UserPlatformQuotaModal` unknown-platform preservation. | `defaultProviderApiProtocol('mistral')` returns `'chat_completions'` (matches `v0.2.27`). `EditAccountModal.vue:3832,3866` watchers preserve custom relay URLs across Mistral modes. `CreateAccountModal.vue:4790` (`selectGenericMultiProtocolPlatform`) + `currentOpenCodeOrCNMode()` (`L4672`) resolve `vibe_http`/`vibe_acp`/`payg` cleanly. `AccountUsageCell.vue:882` skips only `ollama_cloud` apikey; Mistral enters L519 (`isMultiProtocolApiKeyPlatform`), `account.ollama_cloud_usage?.eligible` is always `false` (`ollamaCloudUsageLegacyPlatforms` at `ollama_cloud_usage.go:1061` excludes `mistral`) -> mounts `<MistralQuotaCell>`. `credentialsBuilder.ts` (`officialAccountAPISupported`, `cnQuotaCellVisible`) unchanged. Ollama/Codex UI strictly gated by platform. |

---

## Caveats / Not Found

- Read-only static code audit; no patches, source files, or tests were modified or executed.
- `plugins/sub2api-mistral-provider/` in the workspace currently holds an uncommitted prior rebase attempt (`0001` already moved `mistralFallbackPricing` to L1571 and `test_mistral_service_test.go:284-294` asserts `getFallbackPricing("mistral-large-3:675b") == $0.50/$1.50`), whereas `<tmp>/.sub2api-v5-build-tmp/wt` is the pristine v5.3 (`v0.2.27`) baseline compared above.
