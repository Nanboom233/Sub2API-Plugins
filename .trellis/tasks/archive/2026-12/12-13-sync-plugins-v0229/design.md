# Technical Design: Sync Other Sub2API Plugins to `v0.2.29`

Authoritative audit: `research/v0229-converged-plan-audit.md` (with raw inventories in `research/audit-gemini-decisions-and-quota-ext.md` and `research/audit-candy-rectifier-and-tooling.md`).

## 1. Per-Plugin Architecture & Native Reuse

### 1.1 `plugins/gemini-decisions` (`patches/gemini-decisions.patch`)

- **`routes/gateway.go` (`GD-A1-2`, `+18` lines, `0` new upstream files)**:
  - Add `narrowCompositeDecisionForSystemOne(decision service.CompositeRouteDecision) (service.CompositeRouteDecision, bool)` beside upstream `narrowCompositeDecisionForGeminiEndpoint` (`L787-820`), called in `compositeTargetPlatformMiddleware` before `L742` when `routePath == handler.EndpointSystemOne`:
    - `CompositeRouteSourceExplicit` / `CompositeRouteSourceDetector`: return `decision, true` unchanged.
    - `CompositeRouteSourceAccount`: if `RequiredClaimStrength == service.CompositeClaimWildcard && TargetPlatform == service.PlatformGemini`, return `service.CompositeRouteDecision{}, false` (blocks solo wildcard `"*"` hijack; `ensureCompositeTargetPlatform` falls back to `PlatformTypeSafe`). Solo explicit `PlatformGemini` (no TypeSafe in group) still bridges to `SystemOneDecisions`.
    - `CompositeRouteSourceAccountPool`: if `slices.Contains(CandidatePlatforms, service.PlatformTypeSafe)`, narrow to single-target `PlatformTypeSafe` (`Source: service.CompositeRouteSourceAccount`, `TargetPlatform: service.PlatformTypeSafe`, `CandidatePlatforms: nil`, `UpstreamModel: decision.PublicModel`), eliminating valid-body HTTP 404 while preserving `CompositeAccountMeetsClaimTier`.
  - Keep `routes/gateway.go` H1 anchored around `v0.2.29`'s `dispatchOpenAICompatibleGateway(c, h.OpenAIGateway.Messages, h.Gateway.Messages)` (`L216-221`).
- **`billing_service.go` & `gateway_forward.go` (`GD-A3-1`)**:
  - Re-anchor `billing_service.go` H2 to `if isGPTImage26Model(modelLower)` (`L1227`, `d = 11` above Mistral H1 at `L1237`).
  - Re-anchor `gateway_forward.go` H2 immediately after `upstreamModel := resolveAccountUpstreamModel(account, requestedModel)` (`L1046`), preserving `account == nil` (`L1037`) and `GenericCompositePoolActive` (`L1040-1045`).
- **Authorized 1-sentence spec update (`.trellis/spec/backend/gemini-decisions.md:103`)**:
  - From: `When no explicit route or platform detection resolves to Gemini, mixed Composite groups without one exact Gemini claim stay on GatewayHandler.SystemOne.`
  - To: `When no explicit route or platform detection resolves to Gemini, mixed Composite groups that also contain an eligible TypeSafe account or lack an exact Gemini claim stay on GatewayHandler.SystemOne.`
- **Tests (`tests/test_gemini_decisions_routes_test.go`)**: update `L257-259` to assert TypeSafe routing (and explicit `CompositeModelRoute` bridging) and add valid-body (non-404) cases for ambiguous TypeSafe+Gemini, solo wildcard Gemini, and solo exact Gemini without TypeSafe.

### 1.2 `plugins/sub2api-quota-extension` (`patches/quota-extension.patch`)

- **`EditAccountModal.vue` (`QE-A1-1`)**: Place H5 (`quota_script` extra assembly) immediately BEFORE `v0.2.29`'s 6-key `auto_reset_credit_*` sanitizer (`L6713-6725`), so upstream sanitizes the assembled `updatePayload.extra` with zero duplicated deletes (`d = 12` below Mistral H9 at `L6700`).
- **`admin_account.go` (`QE-A2-1` / `QE-B1`, `-5` net lines)**:
  - Relocate H5 (`probeIdentityChanged || quotaScriptChanged`) from `L864` to right after upstream `upstreamBillingProbeIdentity` cleanup (`L921`, `d = 22` above Mistral H5 at `L943`).
  - Delete duplicated `UpstreamBillingProbe*` deletions so upstream owns probe flags and `quota-extension` owns only `APIKeyQuotaManagedExtraKeys`, `APIKeyQuotaSchedulingExtraKeys`, and `apikey_quota_` temp-pause clearing.
  - Add a focused test in `tests/test_upstream_quota_test.go` proving single-account `ProxyID`-only update clears `APIKeyQuotaManagedExtraKeys` and `apikey_quota_` pauses.
- **`AccountUsageCell.vue` (`QE-A3-1`)**: Update H1 (`v-if="!usesQuotaScript && account.ollama_cloud_usage"` at `L706`) and H2 (`!account.ollama_cloud_usage` at `L775`).
- **Mechanical re-anchors (`QE-C`)**: `scheduler_cache.go` H1 (`L1758-1760`, `"grok_usage_snapshot"`), `admin_account.go` H3 (`L724`, `previousTierEndpoint`), H7 (`L1111`, before `loadAccount`), H11 (`L1488`, after `validateOllamaCloudPricingGateForBulkUpdate`).

### 1.3 `plugins/codex-candy-eval` (`patches/{0004,0005,0006,0007}*.patch`)

- **`0004-admin-channel.patch` (`CC-A1`, native reuse, `-19` dead/custom lines, `+6` net lines)**:
  - Delete 10-line custom `buildAnthropicMessagesEvalURL` and 9-line dead OAuth `if baseURL != ""` branch (`Account.GetBaseURL()` always returns `""` for non-APIKey at `account.go:1218`).
  - In `sendCodexAnthropicEvaluation` (`!isOAuth`): check `strings.TrimSpace(credentialAccount.GetAnthropicProtocolBaseURL())` first; if non-empty, validate -> set `baseURL = normalized` (so `setAnthropicAPIKeyAuthHeader` applies Ollama Bearer auth) -> call upstream **`nativeAnthropicMessagesURL(credentialAccount, normalized)`** (version-aware `/v1`, no `?beta=true`). Otherwise reject empty `base_url` when `Platform != PlatformAnthropic`, resolve `GetBaseURL()` (fallback `https://api.anthropic.com`), validate, and call upstream **`buildAnthropicMessagesURL(normalized)`**.
  - In `SendCodexEvaluation`: hoist `chat` calculation above `baseURL`; resolve `siwcToken != ""` -> `GetCredential("base_url")`, else `!chat && IsAdaptiveAPIProtocol()` -> `GetCNProtocolBaseURL(APIProtocolResponses)`, else `GetOpenAIBaseURL()`; reject empty `baseURL` on `IsMultiProtocolAPIKey()` instead of falling back to `https://api.openai.com`; when `!isOAuth && !chat && siwcToken == ""`, call upstream **`normalizeDeepSeekResponsesRequestBody(credentialAccount, encoded)`**.
- **`0005-inspection.patch` (`CC-A2`, `+1` line)**: Guard degraded `model_mapping` mutation with `&& !account.IsOllamaCloud()` so `ollama_cloud` pricing gate never receives `"blacklist"`.
- **`0004` & `0006` (`CC-A3`, `+7` lines)**: Add `case PlatformOllamaCloud:` in `fallbackCodexEvalModels` reusing `account.GetOllamaCloudOutboundModels()` / `DefaultOllamaCloudModelIDs()`; add `ollama_cloud: "Ollama Cloud"` to `web/credentials.js` `PLATFORM_LABELS` (omit `mistral` for plugin independence).
- **`0004`, `0007`, fixture**: Refresh offsets (`http_upstream.go`, `admin_account.go`, `routes/admin.go`, `embed_on.go`); update `tests/native_inspection_fixture.py:48-51` (`v0.2.29`).
- **Tests**: Add regression cases in `test_service_account_codex_eval_service_test.go` (`CC-A1` multi-protocol Anthropic/adaptive Responses URL & no key leak + `CC-A3` `ollama_cloud` fallback) and `test_service_codex_inspection_models_test.go` (`CC-A2` `ollama_cloud` skip).

### 1.4 `plugins/gemini-signature-rectifier` & Root / Template

- **`plugins/gemini-signature-rectifier`**: Mechanical offset refresh on `gemini_messages_compat_service.go` (`+9`), `frontend/src/api/admin/settings.ts` (`+23`), `SettingsView.vue` (`+1`); `0` functional changes.
- **Workflows (6 files)**: Bump L11 `v0.2.27 -> v0.2.29` and L73 `"1.27.4" -> "1.27.5"` in root + 4 plugins + `plugins/sub2api-plugin-template`.

## 2. Shared-File Coexistence Invariants (`d >= 4` Across All 5 Plugins on `v0.2.29`)

| Shared File (`v0.2.29`) | Plugin Pair | Verified Distance `d` | Notes |
|---|---|---:|---|
| `backend/internal/service/billing_service.go` | `gemini-decisions` / `mistral` | `11` | `L1227` vs `L1237` |
| `backend/internal/service/admin_account.go` | `mistral` / `codex` / `quota` | `5` (min) | `mistral` `L813`, `codex` `L818`, `quota` `L841` / `L921` (`d=22` to `mistral` `L943`) |
| `backend/internal/server/routes/admin.go` | `codex` / `quota` | `11` | `L401` vs `L412` |
| `frontend/src/components/account/EditAccountModal.vue` | `mistral` / `quota` | `>= 6` (`12` at H5) | `quota` H5 at `L6712` vs `mistral` H9 at `L6700` |
| `frontend/src/components/account/CreateAccountModal.vue` | `quota` / `mistral` | `4` (TIGHT) | Preserve `quota` H4 after `L5983` vs `mistral` H7 after `L5987` |
| `frontend/src/i18n/locales/{en,zh}/admin/accounts.ts` | `quota` / `mistral` | `4` (TIGHT) | Preserve `quota` H1 after `L5` vs `mistral` H1 after `L9` |

## 3. Verbatim ASD-STE100 Comments (0 CJK)

- `routes/gateway.go` (`GD-A1-2`):
  `// narrowCompositeDecisionForSystemOne keeps System One on a single platform and rejects wildcard Gemini claims.`
- `codex-candy-eval` `0004` (`CC-A1`):
  `// Multi-protocol accounts use their provider Anthropic endpoint without the beta query parameter.`
  `// Adaptive multi-protocol accounts use their native Responses endpoint when available.`
- `codex-candy-eval` `0005` (`CC-A2`):
  `// Skip model_mapping edits for Ollama Cloud to preserve its pricing gate.`
