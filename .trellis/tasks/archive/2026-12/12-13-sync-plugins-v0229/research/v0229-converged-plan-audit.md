# Research: Gate 1 Redundancy, Native-Reuse & Converged Plan Audit (`v0.2.29` Sync)

- **Query**: Zero-context, read-only Gate 1 audit across `gemini-decisions`, `sub2api-quota-extension`, `codex-candy-eval`, `gemini-signature-rectifier`, and root/template tooling before final plan convergence.
- **Scope**: Internal (pristine upstream `v0.2.29`, all 5 plugin patch sets, plugin/upstream test suites, `.trellis/spec/`).
- **Date**: 2026-12-13

---

## 1. Executive Gate 1 Verdict

Primary-source verification against pristine `v0.2.29` confirmed three decisive structural corrections:

1. **`gemini-decisions` (`GD-A1` — Critical Blocker Found)**: Upstream `resolveCompositeModelOwnership` emits an **identical** `CompositeRouteDecision` (`Source: AccountPool`, `CandidatePlatforms: ["gemini", "typesafe"]`, `RequiredClaimStrength: CompositeClaimExplicit`) for BOTH `typesafe(empty) + gemini({"jev-latest": ...})` and `typesafe({"jev-latest": ...}) + gemini({"jev-latest": ...})`. Adding any populated field to `CompositeModelOwnership` **breaks 12+ upstream unit tests** asserting exact struct equality (`require.Equal(t, CompositeModelOwnership{...}, ...)`) and violates `quality-guidelines.md:63`. Pure `routes/gateway.go` narrowing (`GD-A1-2`, `+18` lines, `0` new patched upstream files) is the clean structural fix, requiring explicit user approval for a 1-sentence spec update in `.trellis/spec/backend/gemini-decisions.md:103`.
2. **`codex-candy-eval` (`CC-A1` — Native-Reuse Deletion)**: Custom 10-line `buildAnthropicMessagesEvalURL` AND a 9-line dead OAuth `baseURL != ""` branch (`Account.GetBaseURL()` returns `""` for non-APIKey at `account.go:1218`) can be **deleted** by calling upstream same-package `nativeAnthropicMessagesURL` + `buildAnthropicMessagesURL` + `GetAnthropicProtocolBaseURL` + `GetCNProtocolBaseURL(APIProtocolResponses)` + `normalizeDeepSeekResponsesRequestBody`.
3. **`sub2api-quota-extension` (`QE-A2/B1` — Net-Negative Delta & Exact Coexistence Correction)**: Moving `admin_account.go` H5 after `L921` deletes duplicated `UpstreamBillingProbe*` cleanup (**`-5` net lines**), fixes the real proxy-only `apikey_quota_` pause bug, and sits at **`d = 22`** from `sub2api-mistral-provider` H5 (`v0.2.29` `L943`, corrected from post-patch `L962`).

**User decisions converged from 12 options to 2** (Section 6).

---

## 2. Structural Verification by Plugin

### 2.1 `plugins/gemini-decisions` (`GD-A1`, `GD-A2`, `GD-A3`)

#### `GD-A1` — `/v1/systemone` Composite Account Pool Conflict (DECISION #1)

- **Primary source evidence**:
  - `composite_account_claims.go:53-110`: empty-mapping `typesafe` emits `CompositeClaimExplicit` for `"jev-latest"` (`DetectModelPlatform("jev-latest") == (PlatformTypeSafe, true)` + `IsModelSupported == true`). Exact `model_mapping` on `gemini` also emits `CompositeClaimExplicit`.
  - `gateway_service.go:1670-1743` & `composite_route_resolver.go:141-153`: both `typesafe(empty) + gemini({"jev-latest": ...})` and `typesafe({"jev-latest": ...}) + gemini({"jev-latest": ...})` yield the **bit-identical** `CompositeRouteDecision{Matched: true, Source: CompositeRouteSourceAccountPool, CandidatePlatforms: ["gemini", "typesafe"], RequiredClaimStrength: CompositeClaimExplicit}`.
  - `handler/gateway_systemone.go:71-76` & `handler/composite_platform.go:17-76`: `GatewayHandler.SystemOne` rejects any active pool containing a non-`typesafe` platform (`compositeCandidatesWithinAllowed(["gemini", "typesafe"], ["typesafe"]) == false`) with **HTTP 404** on valid request bodies.
  - `test_gemini_decisions_routes_test.go:205-208`: `serveSystemOneRoute` injects `&handler.GatewayHandler{}` (nil `gatewayService`); only `resolver` holds `resolveCompositeModelOwnership`.
  - **Upstream test blocker**: 12+ tests (`composite_pool_contract_test.go:94,128,153,258`, `composite_platform_test.go:51,55,83,95,111,142,151,159`, `gateway_hotpath_optimization_test.go:599,643`, `openai_account_scheduler_test.go:1308,4020`) assert `require.Equal(t, CompositeModelOwnership{...}, ownership)`. Adding a populated field breaks them and violates `quality-guidelines.md:63`.
- **Structural comparison**:
  - **Recommended — `GD-A1-2` (Pure `routes/gateway.go` narrowing + 1-sentence spec update)**:
    - Add `narrowCompositeDecisionForSystemOne(decision service.CompositeRouteDecision) (service.CompositeRouteDecision, bool)` in `routes/gateway.go` (twin of upstream `narrowCompositeDecisionForGeminiEndpoint` at `L787-820`), called in `compositeTargetPlatformMiddleware` before `L742` when `routePath == handler.EndpointSystemOne`:
      1. `Explicit` / `Detector`: return `decision, true` unchanged.
      2. `Account`: if `RequiredClaimStrength == CompositeClaimWildcard && TargetPlatform == PlatformGemini`, return `CompositeRouteDecision{}, false` (blocks wildcard `"*"` hijack; `ensureCompositeTargetPlatform` falls back to `PlatformTypeSafe` for `jev-latest`). Solo explicit `PlatformGemini` (no TypeSafe) still bridges.
      3. `AccountPool`: if `slices.Contains(CandidatePlatforms, PlatformTypeSafe)`, narrow to single-target `PlatformTypeSafe` (`Source: CompositeRouteSourceAccount`, `TargetPlatform: PlatformTypeSafe`, `CandidatePlatforms: nil`, `UpstreamModel: PublicModel`). Eliminates valid-body **HTTP 404** while preserving `CompositeAccountMeetsClaimTier` (`gateway_scheduling.go:2851`).
    - **Cost**: `+18` lines in `routes/gateway.go` ONLY; `0` new patched upstream files, `0` struct edits, `0` extra account scans.
    - **Spec conflict**: `.trellis/spec/backend/gemini-decisions.md:103` & `test_gemini_decisions_routes_test.go:257-259` (`typesafe(empty) + gemini({"jev-latest": ...})` stays on TypeSafe unless an explicit `CompositeModelRoute` targets Gemini).
  - **Alternative — `GD-A1-1` (Strict `v0.2.27` parity, NOT recommended)**: requires a side-channel callback across 2 new hot upstream files (`composite_route_resolver.go`, `gateway_service.go`, `+35` lines) re-scanning `ListModelAvailabilityCandidates` on `["gemini", "typesafe"]` ties — an awkward workaround fighting `v0.2.28`'s claim tier (`chief-coordinator/SKILL.md` Section 5).
- **Test additions**: add valid-body (non-404) `/v1/systemone` tests for ambiguous TypeSafe+Gemini, solo wildcard Gemini, and solo exact Gemini (without TypeSafe).

#### `GD-A2`, `GD-A3` & Mechanical Hunks

- **`GD-A2` (`POST /v1beta/decisions` + `narrowCompositeDecisionForGeminiEndpoint`, `routes/gateway.go:754-820`)**: **DROP (NOISE)**. Upstream allows `antigravity` wildcard claims on `/v1beta/*`; `GeminiV1BetaDecisions` (`gemini_decisions_handler.go:101`) rejects `PlatformAntigravity` with Google HTTP 400, matching `gemini-decisions.md:17,94`.
- **`GD-A3` (`gateway_forward.go:998-1051`)**: **CONFIRMED `GD-A3-1`**. H1 applies cleanly after `L1008`; re-anchor H2 immediately after **`L1046`** (`upstreamModel := resolveAccountUpstreamModel(account, requestedModel)`), preserving `account == nil` (`L1037`) and `GenericCompositePoolActive` (`L1040-1045`; always `false` for `SystemOneDecisions`).
- **Mechanical**: `routes/gateway.go` H1 (`L216-221`, `dispatchOpenAICompatibleGateway`); `billing_service.go` H2 (`L1227`, `isGPTImage26Model(modelLower)`, `d = 11` from Mistral H1 at `L1237`); `.github/workflows/build.yml` (`v0.2.29`, Go `"1.27.5"`).

---

### 2.2 `plugins/sub2api-quota-extension` (`QE-A1`, `QE-A2/B1`, `QE-A3`, `QE-A4`)

- **`QE-A1-1` (`EditAccountModal.vue:6712-6726`) — CONFIRMED**:
  - `v0.2.29` `L6713-6725` strips 6 `auto_reset_credit_*` / `codex_auto_reset_credit_state` keys from `updatePayload.extra` (tested by `EditAccountModal.spec.ts:2220-2244`, where `buildAccount()` is OpenAI `apikey`).
  - Place H5 **before `L6713`** (between `L6711` and `L6713`): passes `EditAccountModal.spec.ts` with `0` duplicated key deletions; `d = 12` below Mistral H9 (`L6700`, untouched `L6703-6708`).
- **`QE-A2-1` / `QE-B1` (`admin_account.go:864 -> 921`) — CONFIRMED**:
  - `v0.2.29` applies `input.ProxyID` at `L905-913` and runs `upstreamBillingProbeIdentity` cleanup at `L914-921` (including `UpstreamBillingGroupSyncEnabledExtraKey`).
  - Moving H5 after `L921` and deleting duplicated `UpstreamBillingProbe*` lines yields **`-5` net lines**, fixes single-account `ProxyID`-only `apikey_quota_` pause clearing (`api-key-quota.md:132,139`), and breaks `0` tests (`test_upstream_quota_test.go:1207-1290`; `L965` validation still aborts before persistence).
  - **Corrected coexistence distance**: Mistral `0005` H5 anchors at `v0.2.29` `admin_account.go:943` (not post-patch `962`) -> actual **`d = 22`** (`943 - 921`, 15 untouched lines `L925-939`) — SAFE.
  - Add 1 assertion in `test_upstream_quota_test.go` for single-account `ProxyID`-only update clearing managed keys + `apikey_quota_` pause.
- **`QE-A3-1` (`AccountUsageCell.vue:706, 775`) — CONFIRMED**:
  - Drop `?.eligible` in H1 (`v-if="!usesQuotaScript && account.ollama_cloud_usage"`) and H2 (`!account.ollama_cloud_usage`). Passes BOTH upstream `AccountUsageCell.spec.ts:471-541` AND plugin `test_usage_cell.test.ts` (keeps `api-key-quota.md:161`).
- **`QE-A4` (`mistral` `ResetAccountQuota`) & `QE-A5` (`BulkUpdate` `resetTier` SQL / `UpdateCredentials`) — CONFIRMED DROP**: neither is a `v0.2.28`/`v0.2.29` regression; keeps plugins decoupled (`quality-guidelines.md:64`).
- **Mechanical**: `scheduler_cache.go` H1 (`L1758-1760`, `"grok_usage_snapshot"`); `admin_account.go` H3 (`L724`, `previousTierEndpoint`), H7 (`L1111`, `loadAccount`), H11 (`L1488`, after `validateOllamaCloudPricingGateForBulkUpdate`); `.github/workflows/build.yml` (`v0.2.29`, Go `"1.27.5"`).
- **3 exact `d = 4` boundaries with `sub2api-mistral-provider` verified on `v0.2.29`** (all apply cleanly in both orders; preserve anchors during rebase):
  - `CreateAccountModal.vue`: quota H4 after `L5983` (`upstreamRequestIdHeader.value = ''`) vs Mistral H7 after `L5987` (`createSchedulingThresholdOverrideValue.value = 100`), shared untouched `L5985-5986`.
  - `en/admin/accounts.ts` & `zh/admin/accounts.ts`: quota H1 after `L5` (`createAccount:`) vs Mistral H1 after `L9` (`refreshInterval10s:`), shared untouched `L7-8`.

---

### 2.3 `plugins/codex-candy-eval` (`CC-A1`, `CC-A2`, `CC-A3`, `CC-A4`, `CC-A5`)

- **`CC-A1` — Native-Reuse Refactor in `0004-admin-channel.patch` (`package service`)**:
  - **Delete** 10-line `buildAnthropicMessagesEvalURL` (`0004:639-648`) AND **delete** 9-line dead `if baseURL != ""` inside `if isOAuth` (`0004:670-678`; `Account.GetBaseURL()` always returns `""` for non-APIKey at `account.go:1218`, matching `account_test_service.go:580-585`).
  - In `sendCodexAnthropicEvaluation` (`!isOAuth`), mirror `gateway_upstream_request.go:1069-1093`:
    1. Check `protocolBase := strings.TrimSpace(credentialAccount.GetAnthropicProtocolBaseURL())` **first**. If non-empty (all multi-protocol `anthropic`/`adaptive` accounts), validate -> `normalized`, set `baseURL = normalized` (so `setAnthropicAPIKeyAuthHeader` applies Ollama Bearer auth), and call upstream **`nativeAnthropicMessagesURL(credentialAccount, normalized)`** (`openai_gateway_messages_anthropic_native.go:156`, version-aware `/v1`, no `?beta=true`).
    2. Otherwise (classic Anthropic / Antigravity): reject empty `base_url` when `Platform != PlatformAnthropic` (blocks key leak to `api.anthropic.com`), resolve `GetBaseURL()` (fallback `"https://api.anthropic.com"`), validate, and call upstream **`buildAnthropicMessagesURL(normalized)`** (`anthropic_messages_url.go:11`). Verified identical for Anthropic API-key/OAuth & Antigravity API-key (`test_service_account_codex_eval_service_test.go:131-159, 248-276`).
  - In `SendCodexEvaluation` (`0004:473-504`):
    1. Hoist `chat` calculation (`L484-493`) above `baseURL` resolution.
    2. Resolve `baseURL`: `siwcToken != ""` -> `GetCredential("base_url")`; else `!chat && IsAdaptiveAPIProtocol()` -> `GetCNProtocolBaseURL(APIProtocolResponses)`; else `GetOpenAIBaseURL()`.
    3. On empty `baseURL`: return error if `IsMultiProtocolAPIKey()` (blocks key leak to `api.openai.com`); else `"https://api.openai.com"`.
    4. When `!isOAuth && !chat && siwcToken == ""`: call `normalizeDeepSeekResponsesRequestBody(credentialAccount, encoded)` (`openai_gateway_request_body.go:233`; no-op on plain OpenAI, stateless `store:false` on `ollama_cloud`/CN native Responses).
- **`CC-A2` (`0005-inspection.patch:1406`) — CONFIRMED CLEAN**:
  - Add `&& !account.IsOllamaCloud()` to `if settings.ControlModels && !account.IsOpenAIPassthroughEnabled()` (`+1` patch line + `TestCodexInspectionModelSkips` case). Prevents writing `"blacklist"` into `ollama_cloud` accounts (which triggers `400 MODEL_PRICING_MISSING` in `account_ollama_cloud_pricing_gate.go:48-79`) while preserving verdicts, priority adjustment, notifications, and `InspectionVerdictNormal` recovery.
- **`CC-A3` (`0004`, `0006`) — CONFIRMED CLEAN**:
  - `fallbackCodexEvalModels` (`0004:290-311`): add `case PlatformOllamaCloud:` reusing upstream `account.GetOllamaCloudOutboundModels()` / `DefaultOllamaCloudModelIDs()` (mirrors `handler/admin/account_handler.go:2991-3002`).
  - `web/credentials.js` (`0006:1273-1287`): add ONLY upstream **`ollama_cloud: "Ollama Cloud"`** to `PLATFORM_LABELS` (omit `mistral` to keep `codex-candy-eval` 100% independent of non-upstream sibling plugins).
  - Verified `validInspectionAccountType`, `isCodexEvalAccountSupported`, and `test_ui.cjs` need no other platform edits.
- **`CC-A4` (`codex_request_compression`) & `CC-A5` (`gpt-6.3-astra` / `persistent`) — CONFIRMED DROP**: `doOpenAIAccountTestUpstream` (`openai_plugin_transport.go:28-50`) intentionally omits zstd compression; `gpt-6.3-astra` auto-normalizes via upstream; `DegradedRemoveModels` default is locked in `native-inspection.md:58`; `"persistent"` is a UI alias.
- **Mechanical**: offset refresh in `0004` (`http_upstream.go` `+2`) and `0007` (`admin_account.go` `+123`, `routes/admin.go` `+2`, `embed_on.go` `+7`); `tests/native_inspection_fixture.py:48-51` (`v0.2.29`); `.github/workflows/build.yml` (`v0.2.29`, Go `"1.27.5"`).

---

### 2.4 `plugins/gemini-signature-rectifier` & Root/Template Tooling

- **`plugins/gemini-signature-rectifier`**: ONLY mechanical offset refresh (`gemini_messages_compat_service.go` `+9`, `frontend/src/api/admin/settings.ts` `+23`, `SettingsView.vue` `+1`) + `.github/workflows/build.yml` (`v0.2.29`, Go `"1.27.5"`). `0` functional changes; `0` shared files.
- **Root & `plugins/sub2api-plugin-template`**: ONLY `.github/workflows/build.yml` L11 (`v0.2.29`) and L73 (`"1.27.5"`). `scripts/build.py`, `tests/support.py`, `tests/test_build.py`, `scripts/installer/` need `0` edits.
- **`AT1-1` (`.gitmodules`)**: Keep `.gitmodules` untouched (defer `sub2api-mistral-provider` registration until remote approval per `.trellis/spec/guides/index.md:25-31`), while still running a 5-plugin combined verification including Mistral.
- **`README.md` & `.trellis/spec/*`**: `0` edits (`.trellis/spec/guides/index.md:7`), except `.trellis/spec/backend/gemini-decisions.md:103` ONLY if user approves Decision #1 Option A.

---

## 3. Converged Included vs Dropped Scope

### 3.1 INCLUDED

| ID | Target | Summary | Native Reuse / Net Delta |
|---|---|---|---|
| `GD-A1` | `gemini-decisions` (`routes/gateway.go`, routes test) | Fix `/v1/systemone` Composite Pool 404 & block wildcard `*` Gemini hijack (Decision #1) | Mirrors `narrowCompositeDecisionForGeminiEndpoint` (`+18` lines Opt A) |
| `GD-A3-1` | `gemini-decisions` (`gateway_forward.go`, `billing_service.go`, `routes/gateway.go`, `build.yml`) | Re-anchor H2 after `L1046`, `isGPTImage26Model` (`L1227`), `/messages`, `v0.2.29` / Go `1.27.5` | Preserves nil/pool guards (`0` net functional lines) |
| `QE-A1-1` | `sub2api-quota-extension` (`EditAccountModal.vue`) | Place H5 before `L6713` (`d = 12` from Mistral H9) | Reuses upstream sanitizer (`0` duplicated deletes) |
| `QE-A2-1` | `sub2api-quota-extension` (`admin_account.go`, `test_upstream_quota_test.go`) | Move H5 after `L921` (`d = 22` from Mistral H5), drop duplicated `UpstreamBillingProbe*` cleanup, add proxy-only test | Eliminates `QE-B1` (**`-5` net patch lines**) |
| `QE-A3-1` | `sub2api-quota-extension` (`AccountUsageCell.vue`) | Drop `?.eligible` on `account.ollama_cloud_usage` in H1/H2 (`L706`, `L775`) | Matches `AccountUsageCell.spec.ts` (`0` net lines) |
| `QE-C` | `sub2api-quota-extension` (`scheduler_cache.go`, `admin_account.go` H3/H7/H11, `build.yml`) | Mechanical re-anchors + `v0.2.29` / Go `1.27.5` | Guard 3 `d = 4` Mistral anchors |
| `CC-A1` | `codex-candy-eval` (`0004`, service test) | Delete `buildAnthropicMessagesEvalURL` & dead OAuth branch; reuse native URL/normalizer helpers; stop key leaks (Decision #2) | Deletes 19 custom/dead lines (`+6` net lines in `0004`) |
| `CC-A2` | `codex-candy-eval` (`0005`, inspection model test) | Guard degraded `model_mapping` edit with `&& !account.IsOllamaCloud()` + skip test (Decision #2) | Protects pricing gate (`+1` patch line) |
| `CC-A3` | `codex-candy-eval` (`0004`, `0006`) | `PlatformOllamaCloud` model fallback + `ollama_cloud` in `PLATFORM_LABELS` (Decision #2) | Native helpers; no `mistral` coupling (`+7` patch lines) |
| `CC-C` | `codex-candy-eval` (`0004`, `0007`, `native_inspection_fixture.py`, `build.yml`) | Mechanical offset refresh + `v0.2.29` / Go `1.27.5` | `0` functional lines |
| `GSR-C` | `gemini-signature-rectifier` (patch, `build.yml`) | Mechanical offset refresh (`+9`, `+23`, `+1`) + `v0.2.29` / Go `1.27.5` | `0` functional lines |
| `TOOL-C` | Root & `sub2api-plugin-template` (`build.yml` ×2) | Bump `v0.2.29` + Go `"1.27.5"` | `0` code changes |

### 3.2 DROPPED

| ID | 1-Line Rationale |
|---|---|
| `GD-A2` | Noise; upstream `narrowCompositeDecisionForGeminiEndpoint` + HTTP 400 matches `gemini-decisions.md:17,94`. |
| `QE-A4` | Not a `v0.2.28`/`v0.2.29` regression; avoids cross-plugin coupling with Mistral (`quality-guidelines.md:64`). |
| `QE-A5` | `BulkUpdate` `resetTier` SQL verified valid; `UpdateCredentials`/`RevertProxyFallback` unchanged since `v0.2.27`. |
| `CC-A4` | Matches upstream `AccountTestService.doOpenAIAccountTestUpstream` (omits zstd compression). |
| `CC-A5` | `gpt-6.3-astra` auto-normalized via upstream; `DegradedRemoveModels` locked in `native-inspection.md:58`; `"persistent"` is UI-only. |
| `CC-A3 (mistral)` | Non-upstream sibling plugin; keep `codex-candy-eval` standalone. |
| `AT1-2` (`.gitmodules`) | Defer Mistral submodule registration until remote repo approval (`.trellis/spec/guides/index.md:25-31`). |
| `README.md` / specs | Unsolicited doc/spec edits forbidden (`.trellis/spec/guides/index.md:7`), except Decision #1 if approved. |

---

## 4. Per-Plugin Edit Scope, Net Delta & ASD-STE100 Comments

| Target | Files Edited | Est. Net Patch Delta (excl. tests) |
|---|---|---|
| `plugins/gemini-decisions` | `patches/gemini-decisions.patch`, `tests/test_gemini_decisions_routes_test.go`, `.github/workflows/build.yml` (+ optional `gemini-decisions.md:103`) | `+18` lines (Opt A) / `+35` (Opt B) |
| `plugins/sub2api-quota-extension` | `patches/quota-extension.patch`, `tests/test_upstream_quota_test.go`, `.github/workflows/build.yml` | **`-5` lines** |
| `plugins/codex-candy-eval` | `patches/{0004,0005,0006,0007}*.patch`, `tests/{test_service_account_codex_eval_service_test.go,test_service_codex_inspection_models_test.go,native_inspection_fixture.py}`, `.github/workflows/build.yml` | `+14` lines (`-19` dead/custom removed) |
| `plugins/gemini-signature-rectifier` | `patches/gemini-signature-rectifier.patch`, `.github/workflows/build.yml` | `0` lines |
| Root + `sub2api-plugin-template` | `.github/workflows/build.yml` (×2) | `0` lines |

**ASD-STE100 comments** (concise, active voice, matching repo English comments):
- `routes/gateway.go` (`GD-A1-2`): `// narrowCompositeDecisionForSystemOne keeps System One on a single platform and rejects wildcard Gemini claims.`
- `0004` (`CC-A1`): `// Multi-protocol accounts use their provider Anthropic endpoint without the beta query parameter.`
- `0004` (`CC-A1`): `// Adaptive multi-protocol accounts use their native Responses endpoint when available.`
- `0005` (`CC-A2`): `// Skip model_mapping edits for Ollama Cloud to preserve its pricing gate.`

---

## 5. Execution & Verification Order

1. **Wave 1 (Parallel per-plugin rebase on pristine `v0.2.29`)**: Update patches, focused tests, and `build.yml` across all 4 plugins + root/template `build.yml`.
2. **Wave 2 (Standalone checks on `v0.2.29`, Go `1.27.5`)**:
   - `git apply --check --binary` with **0 offset / 0 fuzz** per plugin on pristine `v0.2.29`.
   - `gemini-decisions`: unfiltered `go vet -mod=readonly -tags=unit` + `go test -mod=readonly -tags=unit -count=1` on all 5 packages (`geminidecisions`, `service`, `handler`, `routes`, `securityaudit`), verifying upstream `TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage` & `CompositeModelOwnership` tests pass.
   - `sub2api-quota-extension`: `go test -mod=readonly` (plugin Go suites + upstream `account_repo_upstream_billing_probe_update_test.go`), `go mod verify`, Vitest (`test_{quota_editor,usage_cell,usage_batch}.test.ts` + upstream `EditAccountModal.spec.ts` & `AccountUsageCell.spec.ts`).
   - `codex-candy-eval`: `go test -mod=readonly` (`codexeval`, `service`, `handler/admin`, `repository`) + `node tests/test_ui.cjs`.
   - `gemini-signature-rectifier`: `go test -mod=readonly` + Vitest (`test_rectifier_settings.test.ts`).
3. **Wave 3 (4-plugin root combined build)**: `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest tests/test_build.py` and `UPSTREAM_TAG=v0.2.29 PYTHONDONTWRITEBYTECODE=1 python3 -B scripts/build.py`.
4. **Wave 4 (5-plugin combined coexistence + race check including Mistral)**: On a temporary `v0.2.29` tree outside the repo (cleaned after), apply all 5 plugins in **both orders** (`4-registered -> mistral` and `mistral -> 4-registered`), then run `go vet` + `go test -race -count=1` on touched packages (`routes`, `service`, `repository`, `handler`, `handler/admin`, `codexeval`).

---

## 6. Only User Decisions Remaining (2 Items)

1. **Decision 1 — `gemini-decisions` `/v1/systemone` Composite Pool (`GD-A1`)**:
   - **Option A (Recommended)**: Narrow `/v1/systemone` in `routes/gateway.go` only (`+18` lines, `0` new upstream files, fixes valid-body 404 & blocks wildcard `*` hijack) + approve 1-sentence spec edit to `.trellis/spec/backend/gemini-decisions.md:103` (under `v0.2.28`, empty-mapping TypeSafe owns `jev-latest`; use an explicit `CompositeModelRoute` to bridge in mixed TypeSafe+Gemini groups).
   - **Option B**: Preserve strict `v0.2.27` spec via a side-channel callback across 2 additional upstream files (`composite_route_resolver.go`, `gateway_service.go`, `+35` lines, extra account scan on pool ties).
2. **Decision 2 — `codex-candy-eval` `ollama_cloud` Alignment (`CC-A1` + `CC-A2` + `CC-A3`)**:
   - **Option A (Recommended)**: Include all three `v0.2.28` fixes (`CC-A1` native-reuse sender eliminating third-party key leaks & deleting 19 custom/dead lines; `CC-A2` 1-line pricing-gate guard; `CC-A3` native model fallback + `ollama_cloud` label). Net `+14` lines, `0` new upstream files.
   - **Option B**: Mechanical offset + `v0.2.29` / Go `1.27.5` rebase only; defer `ollama_cloud` fixes.

---

## Caveats / Not Found

- Strictly read-only static verification; runtime test execution follows user plan approval.
- Pre-existing aligned uncommitted build-kit edits (`scripts/build.py`, `tests/support.py`, `tests/test_build.py`) in root and all 5 registered submodules were left untouched.
