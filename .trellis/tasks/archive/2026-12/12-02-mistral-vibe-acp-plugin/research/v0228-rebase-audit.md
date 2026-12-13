# Research: Sub2API v0.2.28 Rebase Audit (`sub2api-mistral-provider` v5.3)

- **Query**: Comprehensive read-only rebase audit for retargeting `plugins/sub2api-mistral-provider` (v5.3 on `Wei-Shaw/sub2api v0.2.27` `4f41f253`) directly to `Wei-Shaw/sub2api v0.2.28` (`aa5d53fe81509314f371d53e3b3aa6495ac88b00`).
- **Scope**: internal (`upstream-v0227`, `upstream-v0228`, Mistral `0001..0006.patch`, sibling plugins, workflow/build kit)
- **Date**: 2026-12-11

## Key Findings Summary

1. **Upstream delta**: `v0.2.27 -> v0.2.28` touches **461 files** (`+121`, `~340`, `-0`), led by **`ollama_cloud`** (14th concrete platform, multi-protocol API-key gateway), composite account pools, Codex zstd compression, and dynamic WS HTTP-bridge thresholds. `backend/go.mod` (`go 1.27.4`) has **0 diff**.
2. **Dry-run `git apply --check --binary`**: `0002` & `0003` apply **CLEAN**; `0001`, `0004`, `0005`, `0006` fail on **25 files / 39 hunks** (all localized `ollama_cloud` context/enumeration collisions).
3. **CRITICAL clean-apply semantic bug (`billing_service.go`)**: `0001` applies cleanly at `+69` offset (`v0.2.28` L1235), **above** `v0.2.28`'s new Ollama Cloud fallback for `"mistral-large-3:675b"` (`$0.50/$1.50`, L1458). Because `isMistralModel("mistral-large-3:675b")` is `true`, Mistral's `"mistral-large"` family (`$0.70/$2.10`) steals it and **breaks 3 new upstream tests** (`composite_pool_audit_r6_test.go:159`, `ollama_cloud_pricing_test.go:49`, `ollama_cloud_dynamic_catalog_pricing_test.go:44`). Fix: move `s.mistralFallbackPricing(modelLower)` to L1571 (bottom of `getFallbackPricing`, right before `return nil`), which also raises spacing from `gemini-decisions` (`L1221`) to `d > 340`.
4. **New files & plugin tests**: All 14 Mistral-owned new files have **0 path collisions** and **0 broken upstream function/type signatures**; all plugin tests remain compatible.
5. **Sibling coexistence**: `codex-candy-eval` (7 patches, shares only `admin_account.go`, `d = 5 >= 4`) and `gemini-signature-rectifier` (0 shared files) apply **CLEAN** on `v0.2.28` (**3-plugin combined check viable now**). `gemini-decisions` and `sub2api-quota-extension` still target `v0.2.27` and fail on 3 files each (**5-plugin check blocked until they rebase**; all `d >= 4` margins preserved).
6. **Build kit**: Only `plugins/sub2api-mistral-provider/.github/workflows/build.yml:11` (`default: v0.2.27 -> v0.2.28`) needs editing; `scripts/build.py` and `tests/test_build.py` need no changes.

---

## 1. Upstream `v0.2.27 -> v0.2.28` Global Delta

- Commits: `v0.2.27` = `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`; `v0.2.28` = `aa5d53fe81509314f371d53e3b3aa6495ac88b00`.
- `diff -rq -x .git -x node_modules`: **461 files changed** (`+121 added`, `~340 modified`, `-0 removed`):
  - `backend/internal/service`: `+76 ~186` (`ollama_cloud` platform/models/pricing-gate/preflight, composite generic & OpenAI pools, Codex zstd compression, WS message limit & `previous_response_id` fail-loud, Gemini responses compat, single-pass session seed)
  - `backend/internal/handler`: `+23 ~35` (composite pool attempt policy, single-pass `parseOpenAIResponsesIngressFields`, WS user slot wait, `ollama_cloud` models & usage DTO)
  - `backend/internal/repository`: `+6 ~14` (`ollama_cloud` bulk credential/scheduler cache projection, upstream gzip request)
  - `backend/internal/server`: `+6 ~6` (composite pool route tests, `ollama_cloud` family routing, `api_contract_test.go` + 25th `NewAdminService` arg)
  - `backend/internal/pkg`: `+5 ~11`; `backend/ent` + `migrations`: `+2 ~5` (`243_ollama_cloud_channel_monitor_provider.sql`); `backend/internal/{config,domain,model,securityaudit}`: `+2 ~8`; `frontend/src/**`: `+1 ~63` (`PlatformUsageBreakdown.spec.ts`, `ollama_cloud` UI/catalog/i18n/colors/whitelist, dynamic `QUOTA_PLATFORMS.length`); root/deploy/lockfile/cmd: `+0 ~12`.
- **Manifests**:
  - `backend/go.mod`: **identical** (`go 1.27.4`).
  - `frontend/package.json`: no `packageManager` field; `pnpm-lock.yaml` stays `lockfileVersion: '9.0'`; upstream CI uses `pnpm/action-setup@v6` + Node 24. Only 3 dep bumps: `dompurify` `^3.4.17 -> ^3.5.0` (and override `dompurify@<3.5.0`), `vue-i18n` `^11.4.16 -> ^11.4.25`, `@intlify/message-compiler` `11.4.16 -> 11.4.25`.
- **Platforms / CN providers**:
  - Added 1 concrete platform: `PlatformOllamaCloud = "ollama_cloud"` (`domain/constants.go:42`, `domain/platforms.go:52`, `Gateway: PlatformGatewayOpenAI`, `LiteLLMProvider: ""`, `CNProvider: false`, `DefaultAPIProtocol: APIProtocolAdaptive`, modes `ollama_legacy` / `ollama_credits`). Concrete platforms: `13 -> 14`.
  - No platforms removed/renamed. CN providers unchanged: `[kimi, zhipu, deepseek, minimax]`.
- **`rg -i mistral` (`v0.2.27` vs `v0.2.28`)**: `v0.2.27` had 4 files (`ModelIcon.vue`, `useModelWhitelist.ts`, `bedrock_request.go`, `openai_model_mapping.go`). `v0.2.28` adds **8 new sites** for Ollama Cloud's hosted `mistral-large-3:675b`:
  - `backend/internal/service/ollama_cloud_models.go:23` (`DefaultOllamaCloudModelIDs`)
  - `backend/internal/service/billing_service.go:1080,1458` (`$0.50/$1.50` fallback card + `strings.Contains(modelLower, "mistral-large-3")`)
  - `backend/internal/service/pricing_service.go:1516` & `openai_gateway_usage.go:182,199` (comments)
  - `backend/internal/service/composite_pool_audit_r6_test.go:150-162`, `ollama_cloud_pricing_test.go:49,369`, `ollama_cloud_dynamic_catalog_pricing_test.go:44` (3 pricing tests asserting `$0.50/$1.50`)
  - `frontend/src/composables/useModelWhitelist.ts:565` & `useModelWhitelist.spec.ts:32` (`ollama_cloud` list)

---

## 2. Dry-Run `git apply --check --binary` on `upstream-v0228`

All 54 modified upstream files are disjoint across `0001..0006` (no file is patched by >1 Mistral patch).

| Patch | Status | Modified Upstream | Clean/Offset | Failing Files / Hunks | New Files |
|---|---|---:|---:|---:|---:|
| `0001-platform-catalog.patch` | **FAIL** | 18 | 6 | **12 files / 19 hunks** | 1 |
| `0002-runtime-install.patch` | **CLEAN** | 0 | 0 | 0 | 3 |
| `0003-runtime-session.patch` | **CLEAN** | 0 | 0 | 0 | 3 |
| `0004-gateway-forwarding.patch` | **FAIL** | 11 | 9 | **2 files / 2 hunks** | 2 |
| `0005-quota-account-policy.patch` | **FAIL** | 6 | 5 | **1 file / 2 hunks** | 2 |
| `0006-admin-ui.patch` | **FAIL** | 19 | 9 | **10 files / 16 hunks** | 3 |
| **Total** | **4 FAIL / 2 CLEAN** | **54** | **29** | **25 files / 39 hunks** | **14** |

### Complete Failing File & Hunk Ledger (Per-Hunk Verified — All 25 Files / 39 Hunks)

| Patch | File | Failing Hunks | `v0.2.27` Lines | `v0.2.28` Lines | Exact Upstream Cause |
|---|---|---|---:|---:|---|
| `0001` | `backend/internal/config/config.go` | #1/1 | 2201–2206 | 2231–2239 | Added `"ollama.com"`, `"www.ollama.com"` after `"opencode.ai"` |
| `0001` | `backend/internal/domain/constants.go` | #1/1 | 38–43 | 38–44 | Added `PlatformOllamaCloud` before `PlatformComposite` |
| `0001` | `backend/internal/domain/platforms.go` | #1/1 | 48–53 | 48–55 | Added `PlatformOllamaCloud` spec at end of `platformList` |
| `0001` | `backend/internal/domain/platforms_test.go` | #1/2, #2/2 | 14–30, 32–37 | 14–32, 34–39 | Added `PlatformOllamaCloud` to 3 legacy slices + `legacyLiteLLMByPlatf` |
| `0001` | `backend/internal/handler/gateway_handler.go` | #1/3, #3/3 (#2 ok L1567) | 1262–1267, 1551–1556 | 1462–1473, 1758–1764 | Added `PlatformOllamaCloud` in `Models()` & `defaultModelIDsForPlatform()` |
| `0001` | `backend/internal/model/error_passthrough_rule_test.go` | #1/1 | 21–25 | 21–27 | Appended `"ollama_cloud"` to `AllPlatforms()` test |
| `0001` | `backend/internal/server/api_contract_test.go` | #1/2, #2/2 | 866–872, 1192–1198 | 866–872, 1192–1198 | Added `"ollama_cloud"` to both `default_platform_quotas` golden JSON lines |
| `0001` | `backend/internal/service/channel_service_test.go` | #1/1 | 2127–2133 | 2127–2133 | Appended `PlatformOllamaCloud` to `TestMatchingPlatforms` |
| `0001` | `backend/internal/service/composite_platform_test.go` | #1/1 | 251–257 | 317–324 | Appended `PlatformOllamaCloud` to canonical platform buckets test |
| `0001` | `backend/internal/service/domain_constants.go` | #1/1 | 52–57 | 52–59 | Added `PlatformOllamaCloud = domain.PlatformOllamaCloud` |
| `0001` | `backend/internal/service/platform_list_test.go` | #1–#5/5 | 17–31, 39–50, 57–63, 65–71, 128–135 | 17–35, 42–53, 60–66, 68–74, 130–139 | Added `PlatformOllamaCloud` to all 5 legacy platform lists & predicates |
| `0001` | `backend/internal/service/upstream_models.go` | #1/1 | 743–748 | 743–754 | Added `case "ollama.com", "www.ollama.com": providerID = "ollama-cloud"` |
| `0004` | `backend/internal/service/account_test_service.go` | #1/1 | 388–393 | 388–401 | Inserted `if account.IsOllamaCloud()` before `RoutesProtocolByInbound()` |
| `0004` | `backend/internal/service/openai_gateway_cc_pipeline.go` | #1/1 | 219–224 | 224–234 | Inserted `enforceOllamaCloudRequestPricingPreflight` before `detachUpstreamContext` |
| `0005` | `backend/internal/service/admin_account.go` | #7/11, #9/11 | 991–996, 1047–1053 | 1027–1045, 1097–1107 | #7: added `OllamaCloudAllowedModelsExtraKey` gate before `if len(updates)==0`; #9: `BulkUpdateAccounts` prefetch `if` now has `\|\| len(input.Extra) > 0` |
| `0006` | `frontend/src/api/__tests__/settings.authSourceDefaults.spec.ts` | #1/1 | 13–19 | 13–19 | Appended `"ollama_cloud"` to `quotaPlatforms` |
| `0006` | `frontend/src/components/account/CreateAccountModal.vue` | #5/8 | 4475–4480 | 4608–4618 | Added `ollamaAccountMode` / `ollamaMonthlyCreditUsdInput` after `openCodeAccountMode` |
| `0006` | `frontend/src/components/account/__tests__/CreateAccountModal.spec.ts` | #1/1 | 790–796 | 824–831 | Updated `platform-row-aggregators` to include `'Ollama'` |
| `0006` | `frontend/src/components/account/__tests__/credentialsBuilder.platformCatalog.spec.ts` | #1/2, #2/2 | 58–64, 66–72 | 61–67, 69–75 | Appended `'ollama_cloud'` to `legacyIsMultiProtocol` & `legacyHeaderOverride` |
| `0006` | `frontend/src/components/account/credentialsBuilder.ts` | #1/2 (#2 ok) | 392–397 | 412–422 | Added `ollama_legacy` & `ollama_credits` cases in `providerModeLabel()` |
| `0006` | `frontend/src/components/admin/user/__tests__/UserPlatformQuotaModal.spec.ts` | #1–#5/5 | 101–112, 137–143, 152–159, 175–181, 240–246 | 106–122, 145–152, 160–167, 183–190, 316–323 | #1: appended `'ollama_cloud'` at L118; #2–#5: upstream switched hardcoded `13`/`39` to dynamic `QUOTA_PLATFORMS.length` (**drop #2–#5**) |
| `0006` | `frontend/src/components/keys/UseKeyModal.vue` | #1/1 | 1316–1326 | 1321–1346 | Added `ollama_cloud` to `preferredModels` & `labels` |
| `0006` | `frontend/src/constants/__tests__/platforms.spec.ts` | #1/2, #2/2 | 27–33, 60–70 | 27–34, 61–72 | Appended `'ollama_cloud'` / `'Ollama Cloud'` to 3 catalog assertions |
| `0006` | `frontend/src/constants/platformCatalog.builtin.json` | #2/2 (#1 ok +29) | 293–298 | 282–328 | Added `ollama_cloud` block (L282–316) & `"ollama_cloud"` in `composite_precedence` (L326) |
| `0006` | `frontend/src/types/index.ts` | #1/1 | 947–953 | 948–954 | Appended `\| 'ollama_cloud'` to `KnownAccountPlatform` |

---

## 3. Deep Semantic Audit (All 54 Modified Files + 14 New Files + New `v0.2.28` Tests)

Status of all 54 modified upstream files in `v0.2.28`: **3 unchanged** (`cn_provider_quota_service.go`, `openai_upstream_connection_reset.go`, `ModelIcon.vue`), **25 failing** (§2), **26 changed but clean/offset-applying** (§3.2).

### 3.1 Critical & Non-Obvious Semantic Issues

1. **[CRITICAL] `backend/internal/service/billing_service.go` (Clean Apply `+69` -> Breaks 3 Upstream Tests!)**:
   - `0001` currently hooks `s.mistralFallbackPricing(modelLower)` right after `jev-latest` (v0.2.28 L1235).
   - `v0.2.28` L1458 added `if strings.Contains(modelLower, "mistral-large-3") { return s.fallbackPrices["mistral-large-3:675b"] }` (`$0.50/$1.50`).
   - Because `isMistralModel("mistral-large-3:675b")` is `true` (`"mistral-"` prefix), `mistralFamilyPrices` (`"mistral-large"`, `$0.70/$2.10`) fires FIRST at L1235 and breaks `composite_pool_audit_r6_test.go:159`, `ollama_cloud_pricing_test.go:49,369`, and `ollama_cloud_dynamic_catalog_pricing_test.go:44`.
   - **Verified fix**: Audited every `if`/`case` in `getFallbackPricing` (`L1222–L1573`): **zero** match any Mistral model except L1458 (`mistral-large-3`). Moving `s.mistralFallbackPricing(modelLower)` to **L1571** (after `grokUnknownTextFamilyFallback`, right before `return nil`) fixes all 3 tests, preserves every Mistral model fallback, and moves the hunk `d > 340` lines away from `gemini-decisions` (L1221).
2. **[HIGH] `CreateAccountModal.spec.ts:827` (Aggregator Row Ordering)**:
   - `CreateAccountModal.vue:271` renders the hardcoded `Ollama` button **after** `v-for="spec in extraMultiProtocolPlatforms"` (which contains `command_code`, `cline`, `mistral`). Expected order MUST be `['OpenCode', 'Command Code', 'Cline', 'Mistral', 'Ollama']`.
3. **[HIGH] `admin_account.go` Hunk #9 Redundancy**:
   - `BulkUpdateAccounts` L1101 now prefetches `cachedTargets` whenever `len(input.Credentials) > 0 || ... || len(input.Extra) > 0`. Both `account_mode` and `allow_api_fallback` already trigger prefetch. Drop the L1101 edit and compute `modeTouched`/`fallbackTouched` right before the validation loop in hunk #10 (L1121).
4. **[VERIFIED SAFE] `openai_ws_forwarder_ingress.go:881–899` (`previous_response_id` Guard)**:
   - Closes HTTP-bridged WS turns with `StatusPolicyViolation` when `previous_response_id != ""` is not resolved in-connection (and platform != Grok). Matches Mistral's turn-1 rejection (`test_mistral_service_test.go:359–365` calls `doMistralWSBridgeRequest` and `proxyOpenAIWSHTTPBridgeTurn` directly, unaffected); turn 2+ resolves via `bridgeLastResponseID` once turn 1 emits `response.completed`.
5. **[VERIFIED SAFE] `composite_generic_pool.go` (New in `v0.2.28`)**:
   - `Account.RequiresOpenAIProtocolChain()` (L122) returns `true` for adaptive multi-protocol accounts with no Anthropic endpoint (same as `cline`), so `genericCompositePoolAccountServable` returns `true` (delegates to OpenAI chain) and `GenericCompositePoolCountableAccount` returns `false`.
6. **[LOW / OPTIONAL] `model_rate_limit.go:562–580`**:
   - New `modelRateLimitDiagnosticReasonPrefixes` normalizes unknown persisted reasons to `"other"` in diagnostics. Mistral writes `"mistral_upstream_limit"` (`mistral.go:561`); appending it is optional and non-breaking.

### 3.2 All 26 Clean-Apply-But-Changed Upstream Files (Verified Line-by-Line)

| Patch | File (Offset) | `v0.2.28` Upstream Change | Impact on Mistral |
|---|---|---|---|
| `0001` | `handler/admin/account_handler.go` (`+1`) | Added `IsOllamaCloud()` in `respondAvailableModels` after `IsTypeSafe()` | Safe (Mistral runs before `IsTypeSafe()`) |
| `0001` | `service/account.go` (`+109`) | Added `IsOllamaCloud`, `GetOllamaCloudAccountMode`, `GetCredentialAsFloat64`, `IsModelSupported` ollama gate, `GetOpenAIBaseURL` empty fallback, `GetAPIProtocol` `profile.DefaultAPIProtocol`, `IsCodexRequestCompressionEnabled` | Safe (Mistral defines `https://api.mistral.ai/v1`; empty `DefaultAPIProtocol` keeps `chat_completions`) |
| `0001` | `service/billing_service.go` (`+69`) | Added `minimax-m4` + 8 Ollama Cloud cards incl. `mistral-large-3:675b` at L1458 | **CRITICAL (§3.1)** — move hook to L1571 |
| `0001` | `service/composite_platform.go` (`+91,+91`) | Added `WithCompositeCandidatePlatforms`, `WithoutCompositeRouteContext`; `DetectModelPlatform` unchanged | Safe (`composite_platform_test.go:258–286` intentionally maps resold Ollama names to original vendors) |
| `0001` | `service/provider_profile.go` (`+3`) | Added `DefaultAPIProtocol` field + `PlatformOllamaCloud` | Safe (zero-value `""` = `chat_completions`) |
| `0001` | `service/upstream_billing_probe.go` (`+2`) | Comment-only edit on `ollama.com` | Safe |
| `0004` | `handler/openai_gateway_handler.go` (`+446`) | Single-pass `parseOpenAIResponsesIngressFields`, composite pool policy, `acquireOpenAIWSUserSlot`, strict `previous_response_id` affinity for `openai` | Safe (`ResponsesWebSocket` L3216 still forces `HTTPSSE` for Grok/Mistral; `isResponsesWebSocketCompositePlatform` still `openai`/`grok`) |
| `0004` | `service/openai_gateway_chat_completions.go` (`0`) | Added `ollamaCloudClampResponsesMaxOutputTokensBody` L374 | Safe (Mistral returns early at L99) |
| `0004` | `service/openai_gateway_forward.go` (`0`) | Refactored `requestView` / `bodyValidated` / namespace strip options | Safe (all after Mistral entry wrapper & raw-CC gate) |
| `0004` | `service/openai_gateway_messages.go` (`0`) | Added Ollama clamp, `SetOpsUpstreamModel`, `MarkResponseCommitted` in `writeAnthropicError` | Safe |
| `0004` | `service/openai_gateway_service.go` (`+1,+21`) | Added `wsReplayOutputsComplete`, `modelAvailabilityDiagCache`, pool channel restrictions | Safe (`mistral` field & `CloseOpenAIWSPool` untouched) |
| `0004` | `service/openai_plugin_transport.go` (`+5`) | Added `applyCodexRequestCompression` in `OpenAIGatewayService` | Safe (`AccountTestService` method unchanged) |
| `0004` | `service/openai_ws_forwarder_ingress.go` (`0`) | Context-window reset & `previous_response_id` fail-loud guard L881–899 | Safe (§3.1) |
| `0004` | `service/openai_ws_http_bridge.go` (`-4,-4,-4`) | Replaced `openAIWSHTTPBridgeThresholdBytes()` with `openAIWSHTTPBridgeThreshold(account)` | Safe (Mistral doesn't call removed helper) |
| `0005` | `repository/account_repo.go` (`+8,+8`) | `BulkUpdate` updates `ollama_cloud` `api_base_urls` + `COALESCE` on `ollamaGroupIdentityChanges` | Safe (all 4 Mistral hooks unaffected) |
| `0005` | `repository/scheduler_cache.go` (`0`) | Projected `account_mode`, `api_protocol`, `api_base_urls` + Ollama/Grok extra keys | Safe (`projectMistralSchedulerMetadata` & tests intact) |
| `0005` | `service/model_rate_limit.go` (`0`) | Added `activeModelRateLimitDiagnostic` & `modelRateLimitDiagnosticReasonPrefixes` | Safe (optional `"mistral_upstream_limit"` entry) |
| `0005` | `service/ratelimit_service.go` (`0`) | Pool-mode cooldown skip in `HandleUpstreamModelNotFound` L2669 | Safe (`HandleUpstreamError` L424 untouched) |
| `0006` | `components/account/AccountUsageCell.vue` (`+3`) | `showUsageProgress` L882 returns `false` for `ollama_cloud` apikey; apikey branch mounts `OllamaCloudUsageCell` on truthy state | Safe (Mistral hits `isMultiProtocolApiKeyPlatform` -> `<MistralQuotaCell>` at L543) |
| `0006` | `components/account/EditAccountModal.vue` (`+13..+115`) | Ollama credits input, Codex zstd toggle, `defaultProviderApiProtocol` (`'chat_completions'` for Mistral), URL-preserving watchers, `allowed_models` cleanup | Safe (all 9 Mistral hunks valid) |
| `0006` | `components/common/PlatformIcon.vue` (`0`) | Added `ollama_cloud` SVG at L51 | Safe (Mistral SVG at L8) |
| `0006` | `composables/useModelWhitelist.ts` (`+25`) | Added `case 'ollama_cloud'` at L557 | Safe |
| `0006` | `i18n/locales/{en,zh}/admin/accounts.ts` (`0`) | Added `ollamaCloud`, `codexRequestCompression`, auth errors below | Safe (Mistral block at L10) |
| `0006` | `utils/keyGroupProviders.ts` (`0`) | Appended `ollama_cloud: 'other'` L23 | Safe (Mistral at L15) |
| `0006` | `utils/platformColors.ts` (`+1..+14`) | Appended `ollama_cloud` to 14 maps + `isPlatform` | Safe (Mistral after `grok`) |

Also verified on failing file `upstream_models.go`: `v0.2.28` L1239 returns a config error if a multi-protocol account resolves an empty OpenAI base URL — safe for Mistral (`https://api.mistral.ai/v1` always resolves).

### 3.3 New `v0.2.28` Tests & Untouched Modified Files

Scanned all **121 added** and **289 untouched modified** files for platform assertions:
- **Zero new platform-count/enum failures**: `composite_ollama_ownership_test.go:181` uses `model.AllPlatforms()` dynamically; `channelPlatformOptions.spec.ts:13` uses `expect.arrayContaining`; `SettingsView.spec.ts:2052` and `group_handler_platform_test.go` test subsets; `platform_catalog_test.go:139` (`TestFrontendBuiltinPlatformCatalogInSync`) uses `require.JSONEq`.
- Only breaking upstream tests are the 3 `mistral-large-3:675b` pricing tests fixed by §3.1.

### 3.4 All 14 Mistral-Owned New Files & Plugin Tests

- **0 path collisions** in `v0.2.28`.
- Cross-checked every Go function/method removed or signature-changed in `backend/internal/**` (`v0.2.27 -> v0.2.28`) against all 14 new files and `plugins/sub2api-mistral-provider/tests/*`: **0 broken call sites**. Verified `deriveOpenAIContentSessionSeed(body []byte) string` stays intact (`openai_content_session_seed.go:361`), and no Mistral file calls changed/removed `scanCCStream`, `readCCUpstreamJSONResponse`, `openAIWSHTTPBridgeThresholdBytes`, or `NewAdminService`. Frontend new files and `test_mistral_account_ui.test.ts` import only unchanged symbols.

---

## 4. Sibling 4-Plugin Coexistence Status on `v0.2.28`

| Sibling Plugin | Patches | `v0.2.28` Dry-Run | Failing Files on `v0.2.28` | Shared w/ Mistral |
|---|---:|---|---|---|
| `codex-candy-eval` | 7 (`0001..0007`) | **CLEAN** (0 internal overlaps) | None | 1 (`admin_account.go`) |
| `gemini-signature-rectifier` | 1 | **CLEAN** | None | 0 |
| `gemini-decisions` | 1 | **FAIL** (`v0.2.27`) | `routes/gateway.go:217`, `billing_service.go:1152`, `gateway_forward.go:1019` | 1 (`billing_service.go`) |
| `sub2api-quota-extension` | 1 | **FAIL** (`v0.2.27`) | `scheduler_cache.go:1589`, `admin_account.go:1264`, `AccountUsageCell.vue:687` | 12 files |

- **3-plugin combined check (`mistral` + `codex-candy-eval` + `gemini-signature-rectifier`)**: **Viable now** on `v0.2.28` (`codex-candy-eval` & `gemini-signature-rectifier` share 0 files; Mistral `0005` hunk #4 at `admin_account.go` L732 vs `codex-candy-eval` L737 has `d = 5 >= 4`).
- **5-plugin combined check**: **Blocked** until `gemini-decisions` & `sub2api-quota-extension` rebase to `v0.2.28`. Forward `d >= 4` spacing on `v0.2.28` is preserved on every shared file: `billing_service.go` (`d > 340` after L1571 move), `admin_account.go` (hunk #1 `d=8`, #6 `d=14`, rebased #7 L1042 `d=25`/`12`, #8 `d=18`, #10 L1121 `d=58`/`116`), `account_repo.go` (`d=6`/`29`), `EditAccountModal.vue` (`d=6`/`6`/`13`), `CreateAccountModal.vue` (`d=14`/`8`/`9`/`4`), `en/zh/admin/accounts.ts` (`d=4`).

---

## 5. Workflow & Build Kit Check

- `plugins/sub2api-mistral-provider/.github/workflows/build.yml:11`: **Change `default: v0.2.27` -> `default: v0.2.28`**. Toolchain (`go-version: "1.27.4"`, `node-version: "26.13.0"`, `corepack@0.36.0`) matches `v0.2.28`.
- `plugins/sub2api-mistral-provider/scripts/build.py`: `PNPM = "pnpm@12.16.1"`, `GO_BUILD_FLAGS = "-trimpath -gcflags=all=-dwarf=false"`, `package.json["pnpm"] -> pnpm-workspace.yaml` rewrite — **compatible, no change needed**.
- `plugins/sub2api-mistral-provider/tests/test_build.py` & `tests/support.py`: No `v0.2.27` references (`TAG = "v1.2.3-rc.4"`) — **compatible, no change needed**.

---

## 6. Concrete Minimal Rebase Plan

1. **`0001-platform-catalog.patch`**:
   - Re-anchor 12 failing files onto `v0.2.28` `ollama_cloud` context (`config.go` L2235, `domain/constants.go` L42, `domain/platforms.go` L52, `domain/platforms_test.go`, `gateway_handler.go` L1471/1567/1762, `error_passthrough_rule_test.go` L24, `api_contract_test.go` L869/1195 inserting `"mistral"` before `"ollama_cloud"`, `channel_service_test.go` L2130, `composite_platform_test.go` L320, `domain_constants.go` L56, `platform_list_test.go` all 5 hunks, `upstream_models.go` L751).
   - **Move `billing_service.go` `mistralFallbackPricing` hook from L1235 to L1571** (before `return nil`) so Ollama Cloud's `mistral-large-3:675b` (`$0.50/$1.50`) at L1458 wins.
   - Refresh offsets on the 5 remaining clean-apply files.
2. **`0002-runtime-install.patch` & `0003-runtime-session.patch`**: No changes required.
3. **`0004-gateway-forwarding.patch`**:
   - Re-anchor `account_test_service.go` after `if account.IsOllamaCloud()` (L395) and `openai_gateway_cc_pipeline.go` after `enforceOllamaCloudRequestPricingPreflight` (L231); refresh offsets on `openai_gateway_handler.go`, `openai_gateway_service.go`, `openai_plugin_transport.go`, `openai_ws_http_bridge.go`.
4. **`0005-quota-account-policy.patch`**:
   - `admin_account.go`: re-anchor hunk #7 after `OllamaCloudAllowedModelsExtraKey` block (L1042); drop hunk #9's L1101 edit and compute `modeTouched || fallbackTouched` inside hunk #10 (L1121); refresh offsets on remaining hunks + `account_repo.go`.
   - Optional: add `"mistral_upstream_limit"` to `modelRateLimitDiagnosticReasonPrefixes` in `model_rate_limit.go:580`.
5. **`0006-admin-ui.patch`**:
   - Re-anchor `settings.authSourceDefaults.spec.ts` L16, `CreateAccountModal.vue` hunk #5 (after L4616 or L4611), `CreateAccountModal.spec.ts` L827 (`['OpenCode', 'Command Code', 'Cline', 'Mistral', 'Ollama']`), `credentialsBuilder.platformCatalog.spec.ts` L62/L71, `credentialsBuilder.ts` L415–421, `UserPlatformQuotaModal.spec.ts` L118 ONLY (**drop hunks #2–#5**), `UseKeyModal.vue` L1324/1343, `platforms.spec.ts` L31/64/68, `platformCatalog.builtin.json` L317/L326, `types/index.ts` L951; refresh offsets on `AccountUsageCell.vue`, `EditAccountModal.vue`, `useModelWhitelist.ts`, `platformColors.ts`.
6. **Workflow & Verification**:
   - Update `plugins/sub2api-mistral-provider/.github/workflows/build.yml:11` (`default: v0.2.28`).
   - Optional guard in `tests/test_mistral_service_test.go`: assert `mistral-large-3:675b` stays `$0.50/$1.50` while `mistral-large-latest` uses Mistral fallback.
   - Run `git apply --check --binary` (Mistral + 3-plugin combined with `codex-candy-eval` & `gemini-signature-rectifier`), upstream Go unit tests (`TestFrontendBuiltinPlatformCatalogInSync`, Ollama Cloud pricing tests, platform list/contract tests), Vitest suites, Mistral native tests, and `vue-tsc -b && vite build`.

---

## Caveats / Not Found

- Read-only static audit; no patches were applied and no test suites were executed.
- 5-plugin combined apply on `v0.2.28` cannot be run until `gemini-decisions` and `sub2api-quota-extension` rebase off `v0.2.27`.
- Non-regression UI parity note (unchanged from `v0.2.27`): `admin_group.go:defaultModelsListCandidateIDs` and `GroupsView.vue` badge color ternary added explicit `ollama_cloud` branches in `v0.2.28`, while `mistral` uses fallback defaults like `cline` and `command_code`.
