# Sub2API Breaking-Changes Audit (Part 2)

> Continues `sub2api-breaking-changes-audit-part1.md`. `v5-plan-amendments.md` overrides conflicting fix proposals.

### 1.8 `backend/internal/repository/account_repo.go` (`0005:1-461`, `+379 -5`)

- **Locations**: `0005-quota-account-policy.patch:18-22` (Hunk 1), `0005-quota-account-policy.patch:391-446` (Hunk 5). (Also note over-intrusive placement of 325 lines of new Mistral methods in Hunks 2 & 4.)
- **Quoted Diff**:
```diff
@@ -731,7 +733,8 @@ func lockAndMergeAccountProbeExtra(
-	if err := rows.Err(); err != nil {
+	// 显式关闭（并检查延迟错误）：下一条查询/更新前结果集必须已释放。
+	if err := errors.Join(rows.Err(), rows.Close()); err != nil {
 		return nil, err
 	}
```
```diff
@@ -3286,7 +3651,7 @@ func (r *accountRepository) BulkUpdate(ctx context.Context, ids []int64, updates
-	if len(updates.Extra) > 0 || len(ollamaGroupIdentityChanges) > 0 || len(opencodeGroupIdentityChanges) > 0 || ollamaProxyIdentityChanged != "" || updates.EnsureCodexFingerprintSeed {
+	if len(updates.Extra) > 0 || len(ollamaGroupIdentityChanges) > 0 || len(opencodeGroupIdentityChanges) > 0 || ollamaProxyIdentityChanged != "" || mistralIdentityChanged != "" || updates.EnsureCodexFingerprintSeed {
 		extraExpression := "COALESCE(extra, '{}'::jsonb)"
...
+		if mistralIdentityChanged != "" {
+			caseBranches = append(caseBranches,
+				" WHEN "+mistralIdentityChanged+" THEN "+mistralQuotaCleanupSQL(extraExpression))
+		}
 		if len(caseBranches) > 0 {
 			extraExpression = "CASE" + strings.Join(caseBranches, "") + " ELSE " + extraExpression + " END"
 		}
```
- **Exact Non-Mistral Impact**:
  1. **Non-Mistral SQL & `NULL` `extra` mutation in `BulkUpdate` (`0005:393-446`)**: `MistralQuotaIdentityKeys()` includes `"api_protocol"`, `"api_base_urls"`, `"header_override_enabled"`, and `"header_overrides"` (`mistral_usage.go:866-867`) — keys that did NOT trigger `extra` updates in upstream `BulkUpdate` when `updates.Extra` was empty. Adding `|| mistralIdentityChanged != ""` causes non-Mistral bulk updates modifying any of those 4 credential keys (on OpenAI/Anthropic/CN/Cline/CommandCode accounts) to now emit `SET extra = CASE WHEN (platform = 'mistral' ...) THEN ... ELSE COALESCE(extra, '{}'::jsonb) END`, **mutating PostgreSQL `extra IS NULL` rows to `'{}'::jsonb` on non-Mistral accounts** and changing the generated SQL statement.
  2. **Non-Mistral error-path change in `lockAndMergeAccountProbeExtra` (`0005:18-22`)**: Unconditionally switches `rows.Err()` to `errors.Join(rows.Err(), rows.Close())` for ALL platforms, even though only Mistral runs a second query on `client`. Previously `rows.Close()` errors were discarded in `defer func() { _ = rows.Close() }()`, so any driver `Close()` error now fails non-Mistral updates and wraps `rows.Err()`.
  3. *(Over-intrusive shared file bloat)*: Adds 325 lines of brand-new Mistral-only functions (`mergeMistralManagedExtra`, `lockedMistralAccountState`, `UpdateMistralQuotaSnapshot`, `ClearMistralQuotaState`, SQL builders) directly into upstream `account_repo.go` instead of a new additive file `backend/internal/repository/account_repo_mistral_quota.go` (upstream convention: `account_repo_opencode_go_usage.go`).
- **Minimal Strictly-Additive Replacement**:
  - Leave `if err := rows.Err(); err != nil` untouched; close `rows` ONLY inside `if account.Platform == service.PlatformMistral && account.Type == service.AccountTypeAPIKey`.
  - In `BulkUpdate`, avoid rewriting non-Mistral `NULL` `extra` to `'{}'::jsonb` (when `len(updates.Extra) == 0` and only `mistralIdentityChanged` enters the block, emit `ELSE extra` instead of `ELSE COALESCE(extra, '{}'::jsonb)` — or run Mistral bulk cleanup only when Mistral accounts are targeted).
  - Move all brand-new Mistral repository helpers/methods to a new file `backend/internal/repository/account_repo_mistral_quota.go`.

---

### 1.9 `backend/internal/service/admin_account.go` (`0005:495-695`, `+112 -2`)

- **Locations**: `0005-quota-account-policy.patch:617-663` (Hunk 8 — `BulkUpdateAccounts`); secondary minor over-reach in Hunk 3 (`0005:536-540`), Hunk 5 (`0005:561-563`), Hunk 7 (`0005:584-600`).
- **Quoted Diff**:
```diff
@@ -1047,7 +1097,16 @@ func (s *adminServiceImpl) BulkUpdateAccounts(ctx context.Context, input *BulkUp
 	var cachedTargets []*Account
-	if len(input.Credentials) > 0 || input.ProxyID != nil || needMixedChannelCheck || openAISettings.any() || input.ProbeEnabled != nil || input.RateMultiplier != nil {
+	mistralPolicyTouched := false
+	if _, ok := input.Credentials["account_mode"]; ok {
+		mistralPolicyTouched = true
+	}
+	if input.Extra != nil {
+		if _, ok := input.Extra["allow_api_fallback"]; ok {
+			mistralPolicyTouched = true
+		}
+	}
+	if len(input.Credentials) > 0 || input.ProxyID != nil || needMixedChannelCheck || openAISettings.any() || input.ProbeEnabled != nil || input.RateMultiplier != nil || mistralPolicyTouched {
...
+	if mistralPolicyTouched {
+		for _, accountID := range input.AccountIDs {
+			account, ok := targetsByID[accountID]
+			if !ok {
+				return nil, ErrAccountNotFound
+			}
+			if account.Platform != PlatformMistral {
+				continue
+			}
```
- **Exact Non-Mistral Impact**:
  1. **Alters `BulkUpdateAccounts` error behavior for existing non-Mistral platforms (Kimi, Zhipu, MiniMax, OpenCode Go)**: Upstream `BulkUpdateAccounts` (`admin_account.go:1107, 1118, 1132, 1152`) skipped missing/deleted account IDs when bulk-updating `Credentials` (including `credentials["account_mode"]` for CN/OpenCodeGo accounts) — only `input.ProbeEnabled != nil` rejected missing IDs. Patched `0005:634-640` sets `mistralPolicyTouched = true` whenever `"account_mode"` is in `input.Credentials` and immediately returns `ErrAccountNotFound` if ANY ID in `input.AccountIDs` is absent from `targetsByID`, **aborting non-Mistral batches containing a stale/deleted ID even when zero Mistral accounts are involved**.
  2. *(Minor non-Mistral overhead / side effects)*:
     - Hunk 3 (`0005:536-540`) unconditionally allocates `beforeMistral` + `maps.Clone(account.Credentials)` on every non-Mistral `UpdateAccount`.
     - Hunk 5 (`0005:561-563`) runs `StripMistralManagedExtra(account.Extra, true)` (scanning `model_rate_limits`) on every non-Mistral `UpdateAccount` even though `account.Platform` cannot change during `UpdateAccount`.
     - Hunk 7 (`0005:584-600`) issues an extra `s.accountRepo.GetByID` in `UpdateAccountExtra` if `"allow_api_fallback"` is passed on a non-Mistral account.
- **Minimal Strictly-Additive Replacement**:
  - In `BulkUpdateAccounts`: iterate `for _, account := range cachedTargets` and skip `if account == nil || account.Platform != PlatformMistral { continue }` (never returning `ErrAccountNotFound` for missing non-Mistral IDs).
  - In `UpdateAccount`: guard `beforeMistral` snapshot and `StripMistralManagedExtra` behind `if account.Platform == PlatformMistral`.

---

### 1.10 `frontend/src/composables/useModelWhitelist.ts` (`0006:753-798`, `+24 -4`)

- **Location**: `0006-admin-ui.patch:759-780` (Hunk 1; Hunk 2 at `0006:794-798` is clean).
- **Quoted Diff**:
```diff
 // Mistral
 const mistralModels = [
-  'mistral-small-latest', 'mistral-medium-latest', 'mistral-large-latest',
-  'open-mistral-7b', 'open-mixtral-8x7b', 'open-mixtral-8x22b',
-  'codestral-latest', 'codestral-mamba',
-  'pixtral-12b-2409', 'pixtral-large-latest'
+  'mistral-large-latest', 'mistral-large-4', ...
+  ...
+  'zai-glm-latest', 'zai-glm-5-3', 'zai-glm-5', 'zai-glm-5-3-flash', 'zai-glm-5-3-flash-eu',
+  'deepseek-v4-1-flash-1017'
 ]
```
- **Exact Non-Mistral Impact**: Upstream `useModelWhitelist.ts:310,325` spreads `...mistralModels` into the shared exported `allModels` dropdown array used across ALL platforms. Replacing (`-4`) the array **deletes existing upstream model `'codestral-mamba'`** from exported `allModels` (and reorders the original 9 entries), while also injecting non-Mistral-prefixed IDs (`'zai-glm-*'`, `'deepseek-v4-1-flash-1017'`) into `allModels`.
- **Minimal Strictly-Additive Replacement**: Keep all 10 existing upstream entries in `mistralModels` (including `'codestral-mamba'`) intact and strictly append new Mistral-owned model IDs.

---

## 2. Borderline / Over-Intrusive Shared Edits (SHOULD SCOPE STRICTLY TO MISTRAL)

| # | File | Patch:Lines | Diff Summary | Why Over-Intrusive on Shared / Non-Mistral Paths | Cleaner Scoped Alternative |
| --- | --- | --- | --- | --- | --- |
| 1 | `backend/internal/service/openai_model_mapping.go` | `0001:1161-1180` | `+9 -0` in `openAIOAuthForeignModelPrefixes` | Alters `isOpenAIOAuthServableModel` scheduling eligibility for existing **OpenAI OAuth** accounts with empty `model_mapping` (`"mistral-"` and `"mixtral-"` already existed upstream). Adds 6 dash-less prefixes (`"ministral"`, `"codestral"`, `"devstral"`, `"pixtral"`, `"magistral"`, `"voxtral"`) and non-Mistral `"zai-glm-"`. | Drop `"zai-glm-"` and verify whether OpenAI OAuth really needs all 8 extra prefixes; if kept, keep trailing hyphens consistent with upstream (`"mistral-"`, `"mixtral-"`, `"glm-"`). |
| 2 | `backend/internal/repository/scheduler_cache.go` | `0005:462-494` | `+7 -1` (`"account_mode"`, `"allow_api_fallback"`, `MistralManagedExtraKeys`) | Globally adds `"account_mode"` to `filterSchedulerCredentials` and `"allow_api_fallback"` + `MistralManagedExtraKeys` to `filterSchedulerExtra` for **all** platforms, altering the Redis metadata JSON payload for Kimi, Zhipu, DeepSeek, MiniMax, OpenCode Go, Command Code, and Cline accounts. | Follow upstream's existing pattern in `buildSchedulerMetadataAccount` (`scheduler_cache.go:1565` `if account.IsGrokOAuth()`): add an `if account.Platform == service.PlatformMistral` block copying `account_mode`, `allow_api_fallback`, and `MistralManagedExtraKeys`, leaving `filterSchedulerCredentials` / `filterSchedulerExtra` untouched (`-0`). |
| 3 | `backend/internal/service/openai_gateway_cc_pipeline.go` | `0004:3296-3421` | `+85 -2` splits `sendCCUpstreamRequest` into 4 functions | Preserves non-Mistral runtime behavior when `preparedHeaders == nil`, but inserts 85 lines, 2 Mistral-only helpers (`carrierCCHeaders`, `clientHeaders`), an 18-line Mistral lane block, and 3 Mistral branches (`withoutHTTPUpstreamProfile`, `clientHeaders(c)`, `for key, values := range headers`) into the shared upstream CC hot path. | Move `sendCCUpstreamRequestWithHeaders`, `carrierCCHeaders`, `clientHeaders`, and Mistral lane dispatch to `mistral_http.go` (same package `service`), keeping only a minimal early-return hook (`if account.Platform == PlatformMistral { return s.sendMistralCCUpstreamRequest(...) }`) in `openai_gateway_cc_pipeline.go`. |
| 4 | `backend/internal/service/openai_gateway_chat_completions.go` | `0004:3422-3436` | `+3 -1` unconditional `beginMistralForward` | Evaluates `time.Now()`, scans request JSON with `gjson.GetBytes(body, "model").String()`, allocates a no-op closure, and runs `defer finishMistral()` on **every non-Mistral** Chat Completions request before checking `account.Platform != PlatformMistral`. | Guard with `if account != nil && account.Platform == PlatformMistral { ctx, finishMistral := ...; defer finishMistral() }`. |
| 5 | `backend/internal/service/openai_gateway_forward.go` | `0004:3437-3457` | `+9 -1` (`beginMistralForward` outside Mistral `if`) | Lines `3453-3454` run `time.Now()`, `gjson.GetBytes(body, "model")`, and `defer finishMistral()` **outside** the immediately preceding `if account != nil && account.Platform == PlatformMistral` guard (`0004:3447-3452`), adding work on every non-Mistral `/v1/responses` call. | Move `beginMistralForward` + `defer finishMistral()` inside the existing `if account != nil && account.Platform == PlatformMistral` block. |
| 6 | `backend/internal/service/openai_gateway_messages.go` | `0004:3458-3472` | `+3 -1` unconditional `beginMistralForward` | Same unconditional `time.Now()` + `gjson.GetBytes(body, "model")` + no-op `defer finishMistral()` on every non-Mistral `/v1/messages` request. | Guard with `if account != nil && account.Platform == PlatformMistral`. |
| 7 | `backend/internal/service/openai_ws_http_bridge.go` | `0004:3653-3724` | `+31 -6` inline Mistral branch + `else` re-indent | Verified zero bare `return` statements exist in `proxyOpenAIWSHTTPBridgeTurn` (so named returns do not break non-Mistral returns), but runs `beginMistralForward` + `defer` unconditionally, imports `coderws`, and re-indents 6 upstream lines (`-6`) around 20 lines of inline Mistral logic. | Guard `beginMistralForward` behind `if account.Platform == PlatformMistral` and move the 20-line Mistral WS bridge turn execution into a helper in `mistral_http.go`. |
| 8 | `backend/internal/service/openai_gateway_service.go` | `0004:3473-3519` | `+29 -0` (`CloseOpenAIWSPool` inline shutdown) | Inlines 24 lines of Mistral shutdown code directly into `CloseOpenAIWSPool()` and allocates a 10s `context.WithTimeout` timer even when Mistral was never initialized. | Replace with a 1-line `s.closeMistralRuntime()` in `CloseOpenAIWSPool()`, implemented in `mistral_acp.go` with a fast return when `manager == nil && init == nil && cancel == nil`. |
| 9 | `backend/internal/service/openai_plugin_transport.go` | `0004:3520-3605` | `+64 -1` (53-line Mistral helper + 5 imports) | Zero non-Mistral runtime impact (Hunk 2 is strictly guarded), but places 53 lines of Mistral-only `doMistralAccountTestUpstream` and 5 extra imports in an upstream 45-line file. | Move `doMistralAccountTestUpstream` to `mistral_http.go` (same package `service`), reducing `openai_plugin_transport.go` to `+3 -0` (zero import churn). |
| 10 | `frontend/src/api/admin/cnProviders.ts` | `0006:14-34` | `+7 -1` (`cnQuotaAutoProbeUntil` + union widening) | Exports mutable UI debounce state `cnQuotaAutoProbeUntil` from an upstream API client module (`src/api/admin/`) and widens `CNQuotaTier['window']` (`'5h' \| 'weekly' \| 'monthly'` → adds `'vibe' \| 'api'`, risking exhaustive-map TS breaks for any consumer using `Record<CNQuotaTier['window'], ...>`). | Eliminate both edits completely by using a dedicated `MistralQuotaCell.vue` with local Mistral types/state. |
| 11 | `frontend/src/components/account/credentialsBuilder.ts` | `0006:568-648` | `+48 -1` (exports `accountChatBaseUrl`, adds 40L Mistral helpers) | Backward-compatible for existing callers, but changes visibility/signature of upstream private helper `accountChatBaseUrl` (`-1/+1`) solely for `CNProviderQuotaCell.vue` and duplicates upstream's `officialAccountAPISupported` via `OFFICIAL_MISTRAL_HOSTS` + `isOfficialMistralBaseUrl` (see also `user-slimdown-ledger.md` Item #3). | Reuse upstream `officialAccountAPISupported(account, mode)` inside `cnQuotaCellVisible`, move `applyMistralExtra` into a Mistral-owned module (e.g. `MistralAccountFields.vue` or `mistralAccount.ts`), and avoid exporting `accountChatBaseUrl` if not needed. |

---

## 3. Verified Clean Additive Hunks (37 Files: 26 Prod + 11 Test)

### 3.1 Clean Production Files (26 Files)

| Patch | File Path | Lines | Diff | Verification Notes |
| --- | --- | --- | --- | --- |
| `0001` | `backend/internal/config/config.go` | `0001:1-12` | `+1 -0` | Adds `"*.mistral.ai"` to default outbound host allowlist. Strictly additive. |
| `0001` | `backend/internal/domain/constants.go` | `0001:13-24` | `+1 -0` | Adds `PlatformMistral = "mistral"`. Strictly additive. |
| `0001` | `backend/internal/domain/platforms.go` | `0001:25-36` | `+1 -0` | Appends `PlatformMistral` at end of `platformList` (preserves all existing platform indices & composite precedence). |
| `0001` | `backend/internal/handler/admin/account_handler.go` | `0001:70-96` | `+16 -0` | Strictly guarded by `if account.Platform == service.PlatformMistral`. |
| `0001` | `backend/internal/handler/gateway_handler.go` | `0001:97-140` | `+11 -1` | All 4 hunks (`Models`, `compositeAvailableModels`, `writeModelsList`, `defaultModelIDsForPlatform`) strictly scoped to `service.PlatformMistral`. |
| `0001` | `backend/internal/service/domain_constants.go` | `0001:274-285` | `+1 -0` | Re-exports `PlatformMistral = domain.PlatformMistral`. Strictly additive. |
| `0001` | `backend/internal/service/provider_profile.go` | `0001:1305-1326` | `+11 -0` | Adds `PlatformMistral` entry to `providerProfiles`. Strictly additive. |
| `0001` | `backend/internal/service/upstream_billing_probe.go` | `0001:1327-1338` | `+1 -0` | Adds `"mistral.ai"` to `upstreamBillingProbeOfficialAPIDomains`. Strictly additive. |
| `0004` | `backend/internal/handler/openai_gateway_handler.go` | `0004:1-13` | `+1 -1` | Appends `\|\| requestPlatform == service.PlatformMistral` to HTTPSSE transport guard. Strictly scoped. |
| `0004` | `backend/internal/service/openai_upstream_connection_reset.go` | `0004:3606-3639` | `+10 -1` | Adds `openAIUpstreamRetryKey{}` check; returns `true` identically for all non-Mistral requests (which never attach the key). |
| `0004` | `backend/internal/service/openai_ws_forwarder_ingress.go` | `0004:3640-3652` | `+1 -1` | Appends `\|\| account.Platform == PlatformMistral` to `forceHTTPBridge`. Strictly scoped. |
| `0005` | `backend/internal/service/cn_provider_quota_service.go` | `0005:697-738` | `+21 -0` | Both hunks (`QueryUsageForAccount`, `validateCodingPlanAccount`) strictly guarded by `if account.Platform == PlatformMistral`. |
| `0005` | `backend/internal/service/model_rate_limit.go` | `0005:1199-1235` | `+18 -0` | Adds nil-receiver early returns (matching `modelRateLimitKeysForRequest`) and `if a.Platform == PlatformMistral` guards. |
| `0005` | `backend/internal/service/ratelimit_service.go` | `0005:1236-1252` | `+6 -0` | Strictly guarded by `if account.Platform == PlatformMistral && ...`. |
| `0006` | `frontend/src/components/account/AccountUsageCell.vue` | `0006:35-47` | `+1 -1` | `return props.account.platform !== 'mistral' \|\| cnQuotaCellVisibleFn(props.account)` — strictly `true` for all non-Mistral multi-protocol platforms. |
| `0006` | `frontend/src/components/account/CreateAccountModal.vue` | `0006:306-398` | `+24 -2` | All 9 hunks strictly gated on `form.platform === 'mistral'` (non-Mistral submit leaves `extra` unchanged). |
| `0006` | `frontend/src/components/account/EditAccountModal.vue` | `0006:399-503` | `+28 -3` | All 10 hunks strictly gated on `account.platform === 'mistral'`; non-Mistral placeholders, hints, protocols, and submit payloads unchanged. |
| `0006` | `frontend/src/components/common/ModelIcon.vue` | `0006:706-720` | `+3 -1` | Appends 5 Mistral-only model substrings (`ministral`, `devstral`, `shieldstral`, `timestral`, `clipstral`) to Mistral icon branch. |
| `0006` | `frontend/src/components/common/PlatformIcon.vue` | `0006:721-734` | `+3 -0` | Adds `<svg v-else-if="platform === 'mistral'">`. Strictly additive. |
| `0006` | `frontend/src/components/keys/UseKeyModal.vue` | `0006:735-752` | `+2 -0` | Adds `mistral` entries to `preferredModels` and `labels`. Strictly additive. |
| `0006` | `frontend/src/constants/platformCatalog.builtin.json` | `0006:827-862` | `+18 -1` | Appends `mistral` object to `platforms` and `"mistral"` to end of `composite_precedence`. |
| `0006` | `frontend/src/i18n/locales/en/admin/accounts.ts` | `0006:863-880` | `+7 -0` | Adds `mistral` i18n keys. Strictly additive. |
| `0006` | `frontend/src/i18n/locales/zh/admin/accounts.ts` | `0006:881-898` | `+7 -0` | Adds `mistral` i18n keys (1:1 parity with `en`). Strictly additive. |
| `0006` | `frontend/src/types/index.ts` | `0006:899-911` | `+1 -1` | Appends `\| 'mistral'` to `KnownAccountPlatform`. Strictly additive for registered platform. |
| `0006` | `frontend/src/utils/keyGroupProviders.ts` | `0006:912-923` | `+1 -0` | Adds `mistral: 'other'` to `PROVIDER_BY_PLATFORM`. Strictly additive. |
| `0006` | `frontend/src/utils/platformColors.ts` | `0006:924-1047` | `+15 -0` | Adds `'mistral'` to `Platform` type, color maps, and `isPlatform`. Strictly additive. |

### 3.2 Verified Upstream Test Fixture Updates (11 Files — Audit Criterion #4)

Every one of the 11 modified upstream test files ONLY updates explicit platform-enumeration lists, maps, or platform-count assertions — zero non-enumeration changes:

| Patch | Upstream Test File | Lines | Diff | Enumerated List Updated |
| --- | --- | --- | --- | --- |
| `0001` | `backend/internal/domain/platforms_test.go` | `0001:37-69` | `+4 -0` | `legacyAllPlatforms`, `legacyCompositePrecedence`, `legacyOpenAIGateway`, `legacyLiteLLMByPlatf` |
| `0001` | `backend/internal/model/error_passthrough_rule_test.go` | `0001:141-151` | `+1 -0` | `TestAllPlatformsIncludesEveryConcretePlatform` expected list |
| `0001` | `backend/internal/server/api_contract_test.go` | `0001:152-173` | `+2 -2` | `default_platform_quotas` JSON key map (2 contract assertions) |
| `0001` | `backend/internal/service/channel_service_test.go` | `0001:226-238` | `+1 -1` | `TestMatchingPlatforms` concrete platform slice |
| `0001` | `backend/internal/service/composite_platform_test.go` | `0001:261-273` | `+1 -1` | `TestCompositeGroupSchedulerHasAllCanonicalPlatformBuckets` slice |
| `0001` | `backend/internal/service/platform_list_test.go` | `0001:1181-1247` | `+9 -7` | Concrete platform slices & legacy predicate switch enumerations |
| `0006` | `frontend/src/api/__tests__/settings.authSourceDefaults.spec.ts` | `0006:1-13` | `+1 -1` | `quotaPlatforms` concrete platform list |
| `0006` | `frontend/src/components/account/__tests__/CreateAccountModal.spec.ts` | `0006:533-545` | `+1 -1` | `platform-row-aggregators` button label list |
| `0006` | `frontend/src/components/account/__tests__/credentialsBuilder.platformCatalog.spec.ts` | `0006:546-567` | `+2 -2` | `legacyIsMultiProtocol` & `legacyHeaderOverride` platform lists |
| `0006` | `frontend/src/components/admin/user/__tests__/UserPlatformQuotaModal.spec.ts` | `0006:649-705` | `+7 -7` | Platform row list + count assertions (`13 -> 14`, `39 -> 42`) |
| `0006` | `frontend/src/constants/__tests__/platforms.spec.ts` | `0006:799-826` | `+4 -3` | `concretePlatforms`, `compositePrecedencePlatformIds`, `CONCRETE_PLATFORM_OPTIONS` |

---

## 4. Related Specs & Caveats

### Related Specs
- `.trellis/spec/backend/quality-guidelines.md:60-66` — Authoritative `No Breaking Changes Towards Sub2API` contract.
- `.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/user-slimdown-ledger.md` — Overlapping findings (Items #1, #3, #4, #9) noting `deepseek-v4-1-flash-1017`, `isOfficialMistralAPIHost`/`OFFICIAL_MISTRAL_HOSTS`, and `mistralModels` parallel pricing database.
- `.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/patch-coexistence-map.md` — 5-plugin `git apply --binary` (`-U3`, `d >= 4`) coordinate constraints to preserve when refactoring these hunks.

### Caveats
- **Plugin test coupling**: Reverting `account_test_service.go` (`processOpenAIChatCompletionsStream` signature) and `CNProviderQuotaCell.vue`/`cnProviders.ts` (`cnQuotaAutoProbeUntil` / Mistral quota cell split) requires updating plugin-owned tests in `plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go:1459` and `plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts` to test Mistral's own helpers/component instead of modified upstream internals.
- **`gateway_handler.go` static fallback propagation**: Although `gateway_handler.go` itself is strictly Mistral-scoped, `defaultModelIDsForPlatform(PlatformMistral)` delegates to `DefaultMistralModelIDs()`, which currently includes `"deepseek-v4-1-flash-1017"` and `"zai-glm-*"`; cleaning `mistralModels` (Sections 1.4–1.6, 1.10) automatically resolves this downstream leak as well.
- **`0002` and `0003`**: Verified 0 modified upstream files (6 brand-new files under `backend/internal/pkg/mistralacp/`).
