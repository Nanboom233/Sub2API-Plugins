# Research: `v0.2.27 -> v0.2.28 -> v0.2.29` Function-Driven Audit (`gemini-decisions` & `sub2api-quota-extension`)

- **Query**: Read-only, function-driven (`功能主导`) upstream `v0.2.27 -> v0.2.28 -> v0.2.29` audit for `plugins/gemini-decisions` and `plugins/sub2api-quota-extension`.
- **Scope**: Internal (`plugins/gemini-decisions`, `plugins/sub2api-quota-extension`, sibling plugins `sub2api-mistral-provider` & `codex-candy-eval`, pristine upstream trees `v0.2.27`, `v0.2.28`, `v0.2.29`).
- **Date**: 2026-12-13

## 0. Upstream Delta & Workspace Baseline

| Item | `v0.2.27` (Baseline) | `v0.2.28` | `v0.2.29` |
|---|---|---|---|
| Upstream Go (`backend/go.mod`) | `go 1.27.4` | `go 1.27.4` (+121 new / 340 mod) | `go 1.27.5` (+8 new / 78 mod / 2 del) |
| Frontend (`frontend/package.json`) | `pnpm@12.16.1`, `vue-i18n 11.4.16`, `dompurify ^3.4.17` | Same scripts | `dompurify ^3.5.0`, `vue-i18n 11.4.25` (`build` script unchanged) |
| `scripts/build.py` (both plugins) | `PNPM="pnpm@12.16.1"`, `PTERM="v0.12.84"` | Uncommitted local edits match root (`GO_BUILD_FLAGS`, `installer_cache`) | Compatible; no change needed |
| `.github/workflows/build.yml` (both) | L11 `default: v0.2.27`, L73 `go-version: "1.27.4"` | Bump | Bump L11 `-> v0.2.29`, L73 `-> "1.27.5"` |

Key upstream shifts:
- **`v0.2.28`**: Composite Account Pool (`composite_account_claims.go`, `gateway_service.go`, `composite_route_resolver.go`, `handler/composite_platform.go`, `routes/gateway.go`); Ollama Cloud pricing gate (`HasIdentifiedTokenPricing` / `HasIdentifiedPositiveTokenPricing`, `NewAdminService` gained `billingService`); `AccountUsageCell.vue` mounts `<OllamaCloudUsageCell>` on `account.ollama_cloud_usage` (dropped `?.eligible`); `scheduler_cache.go` added `"grok_usage_snapshot"`; `BulkUpdateAccounts` prefetches `GetByIDs` when `len(input.Extra) > 0`; `routes/gateway.go` `/messages` refactored to `dispatchOpenAICompatibleGateway`.
- **`v0.2.29`**: Go `1.27.5`; GPT-6.3 pricing; OpenAI `auto_reset_credit_*` cleanup (`EditAccountModal.vue:6713-6725`, `EditAccountModal.spec.ts:2220-2244`); OpenAI service-tier downgrade override (`previousTierEndpoint` in `UpdateAccount`, memoized `loadAccount()` in `UpdateAccountExtra`, `resetTier` SQL `CASE` in `account_repo.go:3297-3304`).

---

# Part 1: `plugins/gemini-decisions`

## 1.1 Baseline & Dry-Run (`git apply --check --binary -v` on Pristine `v0.2.29`)

- **HEAD**: `3e3f478` (uncommitted `M scripts/build.py`, `M tests/support.py`, `M tests/test_build.py` match root).
- **Workflow**: `.github/workflows/build.yml` L11 `v0.2.27`, L73 `"1.27.4"`.
- **Patch**: `patches/gemini-decisions.patch` (1,367 lines; 10 files = 3 new + 7 edited).
- **Tests**: `test_gemini_decisions_{protocol,service,handler,routes,prompt_audit}_test.go`, `test_installer_test.go`, `test_build.py`.

| File | `v0.2.29` Apply Status | Exact Conflict / Offset |
|---|---|---|
| `backend/internal/server/routes/gateway.go` | **FAIL (1/3)** | **H1 (`@217`) FAILS**: `/messages` changed to `dispatchOpenAICompatibleGateway(c, h.OpenAIGateway.Messages, h.Gateway.Messages)` (`v0.2.29:217`). H2 (`@366->355`), H3 (`@634->759`) clean. |
| `backend/internal/service/billing_service.go` | **FAIL (1/2)** | H1 (`@790->793`, +3) clean. **H2 (`@1152`) FAILS**: `gpt-image-2.6-*` check refactored to `if isGPTImage26Model(modelLower)` (`v0.2.29:1227`). |
| `backend/internal/service/gateway_forward.go` | **FAIL (1/2)** | H1 (`@987->1006`, +19) clean. **H2 (`@1019`) FAILS**: added `\|\| account == nil` + `if GenericCompositePoolActive(ctx) && account.Platform != ""` (`v0.2.29:1036-1046`). |
| Remaining 7 files (`endpoint.go`, `prompt_snapshot.go`, `prompt_audit_route_coverage_test.go`, `content_moderation_input.go`, 3 new files) | **CLEAN (0)** | Apply cleanly with 0 offset. |

## 1.2 Category A — Real Functional Conflicts / Behavioral Bugs (`gemini-decisions`)

### A1 (CRITICAL): `v0.2.28` Composite Account Pool Breaks `/v1/systemone` Gemini Bridge & TypeSafe Fallback

- **Evidence**:
  - **Contract (`.trellis/spec/backend/gemini-decisions.md:103-104`)**: Composite groups without one exact Gemini claim stay on `GatewayHandler.SystemOne`; ambiguous multi-platform claims fall back to `GatewayHandler.SystemOne`; `typesafe(empty)` + `gemini({"jev-latest": "gemini-decision-1"})` bridges to `SystemOneDecisions`.
  - **`v0.2.27` (`gateway_service.go:1627-1671`)**: `resolveCompositeModelOwnership` only checked exact `credentials.model_mapping` keys. Empty-mapping `typesafe` and wildcard `*` made NO claim; multi-platform ties returned `Ambiguous: true` with `Matched: false`, letting `GatewayHandler.SystemOne` fall back to `DetectModelPlatform("jev-latest") = PlatformTypeSafe`.
  - **`v0.2.28`/`v0.2.29`**:
    1. `composite_account_claims.go:53-108` (`CompositeAccountClaimStrength`): empty-mapping accounts now emit **`CompositeClaimExplicit`** when `DetectModelPlatform(model) == account.Platform && account.IsModelSupported(model)`. Since `DetectModelPlatform("jev-latest") == (PlatformTypeSafe, true)` (`composite_platform.go:251,295`), `typesafe(empty)` emits `CompositeClaimExplicit`. Wildcard `*` emits `CompositeClaimWildcard`.
    2. `gateway_service.go:1670-1725` + `composite_route_resolver.go:141-153`: when `len(strongPlatforms) > 1` (`["gemini", "typesafe"]`), returns `CompositeRouteDecision{Matched: true, Source: CompositeRouteSourceAccountPool, TargetPlatform: "", CandidatePlatforms: ["gemini", "typesafe"], RequiredClaimStrength: CompositeClaimExplicit}`.
    3. Plugin `/systemone` wrapper (`routes/gateway.go` H1): `getGroupPlatform(c) == service.PlatformGemini` is `false` (`TargetPlatform == ""` -> returns `PlatformComposite`), falling through to `h.Gateway.SystemOne(c)`.
    4. `handler/gateway_systemone.go:71-76` + `handler/composite_platform.go:33-76`: `ensureCompositeTargetPlatform` returns early on non-empty `CandidatePlatforms`; `compositeTargetPlatformAllowed` calls `compositeCandidatesWithinAllowed(["gemini", "typesafe"], ["typesafe"])` -> **`false`** -> **HTTP 404**.
- **3 Regressions**:
  1. `typesafe(empty)` + `gemini({"jev-latest": "gemini-decision-1"})`: Previously bridged to `SystemOneDecisions` (`test_gemini_decisions_routes_test.go:257-259` now **FAILS**); valid requests now return **HTTP 404** (neither platform serves).
  2. Explicit claims on BOTH `typesafe` and `gemini` (`{"jev-latest": ...}`): Previously succeeded on TypeSafe (`gemini-decisions.md:104`). Test `L260-264` passes only on invalid-body probe (rejected at `L66` before `L73`); valid requests fail with **HTTP 404** at `gateway_systemone.go:73`.
  3. No TypeSafe account + wildcard `gemini({"*": "gemini-decision-1"})`: Previously stayed on `GatewayHandler.SystemOne` (`gemini-decisions.md:103`). Now `CompositeClaimWildcard` sets `TargetPlatform: "gemini"` -> silently bridges catch-all `*` accounts.
- **Options**:
  - **A1-1 (Preserve strict `v0.2.27` contract on `/v1/systemone`)**: Add a `/v1/systemone`-scoped narrowing helper in `routes/gateway.go` (like upstream's `narrowCompositeDecisionForGeminiEndpoint` at `L787-820`): ignore `CompositeClaimWildcard` for Gemini bridging; for `CompositeRouteSourceAccountPool` (`["gemini", "typesafe"]`), inspect explicit `model_mapping` claims — if only Gemini has explicit `model_mapping["jev-latest"]`, pin `TargetPlatform = PlatformGemini` -> `SystemOneDecisions`; if both or neither have explicit mappings, pin `TargetPlatform = PlatformTypeSafe` (clearing `CandidatePlatforms`) so `GatewayHandler.SystemOne` succeeds without 404.
  - **A1-2 (Adopt `v0.2.28` Pool semantics + fix TypeSafe 404)**: Require an explicit `CompositeModelRoute` (`CompositeRouteSourceExplicit`) to bridge when TypeSafe coexists; narrow `AccountPool` containing `PlatformTypeSafe` to `PlatformTypeSafe` (preventing 404) and ignore `CompositeClaimWildcard`; update `gemini-decisions.md` + `test_gemini_decisions_routes_test.go:257-259`.
  - **A1-3 (Narrow pool to `PlatformTypeSafe`, allow wildcard Gemini when alone)**: Narrow `["gemini", "typesafe"]` to `PlatformTypeSafe`, allow `CompositeClaimWildcard` Gemini to bridge when no TypeSafe exists; update spec & tests.

### A2 (Minor Edge Case): `POST /v1beta/decisions` + `narrowCompositeDecisionForGeminiEndpoint` (`routes/gateway.go:754-820`)

- **Evidence**: `v0.2.28` added `narrowCompositeDecisionForGeminiEndpoint` (`L787-820`), allowing `gemini | antigravity` (`L791-793`). A `gemini`+`antigravity` pool narrows to `gemini` (`L813`, safe). However, if only an `antigravity` wildcard `"*"` matches a custom non-`gemini-*` alias, `L811` pins `TargetPlatform = PlatformAntigravity`, causing `GeminiV1BetaDecisions` to return HTTP 400 instead of `v0.2.27` fallback to `PlatformGemini`.
- **Options**:
  - **A2-1**: Keep upstream `narrowCompositeDecisionForGeminiEndpoint` untouched (respects `antigravity` wildcard ownership).
  - **A2-2**: On `/v1beta/decisions` only, narrow `Account`/`AccountPool` claims strictly to `PlatformGemini`.

### A3 (Ordering Check): `gateway_forward.go` `GenericCompositePoolActive` vs `decisionsBridgeRestrictionFromContext`

- **Evidence**: In `v0.2.29` `gateway_forward.go:998-1055`: `checkChannelPricingRestriction` (`L998`) checks `GenericCompositePoolActive(ctx)` (`L1002`) before H1 (`L1006`) and recurses with `WithResolvedTargetPlatform`; `isUpstreamModelRestrictedByChannel` (`L1036`) adds `|| account == nil` (`L1037`) and `GenericCompositePoolActive` (`L1041-1046`) before `resolveAccountUpstreamModel` (`L1047`). `SystemOneDecisions` always resolves `TargetPlatform == PlatformGemini`, so `GenericCompositePoolActive(ctx)` is `false`.
- **Options**:
  - **A3-1 (Recommended)**: Re-anchor H2 immediately after `upstreamModel := resolveAccountUpstreamModel(account, requestedModel)` (`v0.2.29:1047`), preserving upstream nil guard & pool short-circuit.
  - **A3-2**: Place `decisionsBridgeRestrictionFromContext` before `L1041` (only differs if `serveDecisions` ever ran under active pool).

## 1.3 Category B — Upstream Redundancies (`gemini-decisions`)

- **None.** Upstream `v0.2.28`/`v0.2.29` did not add `/v1beta/decisions` or `gemini-decision-1` (`rg "gemini-decision"` = 0).
- New `billing_service.go` helpers `HasIdentifiedTokenPricing` (`L1624`) and `HasIdentifiedPositiveTokenPricing` (`L1642`) automatically return `true` for `"gemini-decision-1"` via `s.fallbackPrices["gemini-decision-1"]` (`InputPricePerToken = 0.10e-6 > 0`).

## 1.4 Category C — Mechanical Re-Anchors, Workflow, Tests & Coexistence (`gemini-decisions`)

- **3 Failing Hunks**: `routes/gateway.go` H1 (`@217->214`, plus A1), `billing_service.go` H2 (`@1152->1225`, `isGPTImage26Model`), `gateway_forward.go` H2 (`@1019->1036`, per A3).
- **Workflow**: `.github/workflows/build.yml` L11 `v0.2.27 -> v0.2.29`, L73 `"1.27.4" -> "1.27.5"`.
- **Constructors & Static Tests**: ALL 16 upstream constructors called by `gemini-decisions/tests/*.go` (`NewGatewayService`, `NewGeminiMessagesCompatService`, `NewGatewayHandler`, `RegisterGatewayRoutes`, `NewAPIKeyService`, `NewBillingCacheService`, `NewBillingService`, `NewRateLimitService`, `NewChannelService`, `NewModelPricingResolver`, `NewCompositeRouteResolver`, `NewConcurrencyHelper`, `NewConcurrencyService`, `NewContentModerationService`, `NewErrorPassthroughService`, `NewSchedulerSnapshotService`, `NewAPIKeyAuthMiddleware`, `NewAsyncImageHandler`) are **unchanged** on `v0.2.29`. `prompt_audit_route_coverage_test.go` (clean, offset 0) and `TestAPIContracts` (only `default_platform_quotas` diff) are unaffected.
- **Coexistence (`d >= 4`)**: Only 1 shared file — `billing_service.go` vs `sub2api-mistral-provider`: `gemini-decisions` H1 (`v0.2.29:796`, mistral untouched); H2 (`v0.2.29:1226`) vs mistral H1 (`v0.2.29:1237`) -> **`d = 11` (SAFE)**.

## 1.5 Category D — Verified Safe Upstream Changes (`gemini-decisions`)

- `endpoint.go` (`SetOpsUpstreamEndpoint` priority: neither `ForwardSystemOne` nor `gemini_messages_compat_service.go` sets it, so `GetUpstreamEndpoint` still derives `"/v1beta/decisions"`), `prompt_snapshot.go` + `prompt_inline_data.go` (strips base64 image URIs only), `gateway_usage_billing.go` (`HasIdentifiedPositiveTokenPricing`, `compositeAliasHasExplicitChannelPrice`), `failover_loop.go`, `gateway_inflight_reservation.go`, `ops_error_logger.go`, `gateway_scheduling.go` (`CompositeAccountMeetsClaimTier`), `model_pricing_resolver.go` (`:tag`), `v0.2.29` GPT-6.3 pricing.

---

# Part 2: `plugins/sub2api-quota-extension`

## 2.1 Baseline & Dry-Run (`git apply --check --binary -v` + Per-Hunk on Pristine `v0.2.29`)

- **HEAD**: `6a559bf` (uncommitted `M scripts/build.py`, `M tests/support.py`, `M tests/test_build.py` match root).
- **Workflow**: `.github/workflows/build.yml` L11 `v0.2.27`, L73 `"1.27.4"`.
- **Patch**: `patches/quota-extension.patch` (2,744 lines; 32 files = 5 new + 27 edited).
- **Tests**: Go (`test_{quota_script,quota_script_handler,upstream_quota,account_repo_quota,installer}_test.go`), Vitest (`test_{quota_editor,usage_cell,usage_batch}.test.ts`), `test_build.py`.
- **Result**: **4 files FAIL (7 failing hunks)**; **28 files CLEAN** (5 new + 23 edited).

| Failing File | Failing Hunks | Exact `v0.2.27 -> v0.2.29` Conflict Cause |
|---|---|---|
| `backend/internal/repository/scheduler_cache.go` | **H1** (`@1589->1757`) | `v0.2.28` added `"grok_usage_snapshot"` after `"grok_billing_snapshot"` (`v0.2.29:1758-1759`). |
| `backend/internal/service/admin_account.go` | **H3** (`@621->721`), **H7** (`@982->1111`), **H11** (`@1264->1446`) | **H3**: `v0.2.29` added `previousTierEndpoint` (`L724`) before `previousProbeIdentity` (`L725`). **H7**: `v0.2.29` added `var loadedAccount *Account; loadAccount := func()` (`L1111-1122`). **H11**: `v0.2.28` inserted `validateOllamaCloudPricingGateForBulkUpdate` (`L1446-1486`) before `updatesUpstreamBillingProbeIdentity` (`L1488`). (Other 9 hunks clean, offset up to `+173`.) |
| `frontend/src/components/account/AccountUsageCell.vue` | **H1** (`@687->699`), **H2** (`@758->772`) | `v0.2.28` changed `account.ollama_cloud_usage?.eligible` -> `account.ollama_cloud_usage` (`L702-706`, `L775`). (H3 clean at `787`.) |
| `frontend/src/components/account/EditAccountModal.vue` | **H5** (`@6485->6712`) | `v0.2.29` inserted 13-line `auto_reset_credit_*` cleanup (`L6713-6725`) before `ensureAntigravityMixedChannelConfirmed` (`L6727`). (H1-H4 clean, `+13..+131`.) |

Notable clean offsets: `go.mod`/`go.sum` (0), `account_repo.go` (`-1..+17`), `account_repo_upstream_billing_probe_update_test.go` (H4 `+21`), `account.go` (`+167`), `wire_gen.go` (0), `CreateAccountModal.vue` (`+135..+292`), `AccountsView.vue` (`+30`), `en/zh accounts.ts` (`+31`/`+18`), `types/index.ts` (`+15`).

## 2.2 Category A — Real Functional Conflicts / Behavioral Bugs (`sub2api-quota-extension`)

### A1 (CRITICAL — `v0.2.29` Sanitizer Ordering Trap): `EditAccountModal.vue:6713-6725` `auto_reset_credit_*` Cleanup vs H5 `quota_script`

- **Evidence**: `v0.2.29` `EditAccountModal.vue:6713-6725` deletes 6 `auto_reset_credit_*` / `codex_auto_reset_credit_state` keys from `updatePayload.extra` for every account that is not a non-shadow OpenAI OAuth account — asserted by `EditAccountModal.spec.ts:2220-2244` (`buildAccount()` is an OpenAI **`apikey`** account). `quota-extension.patch` H5 runs for `props.account.type === 'apikey'` and clones `const extra = { ...(updatePayload.extra || props.account.extra || {}) }` into `updatePayload.extra`.
- **Impact**: Placing H5 **AFTER** `L6725` skips the sanitizer whenever `updatePayload.extra` was initially `undefined`, then copies stale `auto_reset_credit_*` keys from `props.account.extra` into `updatePayload.extra` — **breaking `EditAccountModal.spec.ts:2220-2244`**.
- **Options**:
  - **A1-1 (Recommended)**: Place H5 **BEFORE** `L6713` (between `L6711` and `L6713`), so `L6713-6725` always sanitizes the assembled `updatePayload.extra`. Also keeps `d = 12` below `sub2api-mistral-provider` H9 (`L6700`).
  - **A1-2**: Place after `L6725` and duplicate the 6 `delete` calls (not DRY; drifts if upstream adds keys).

### A2 (REAL FUNCTIONAL BUG): `admin_account.go` `UpdateAccount` Evaluates `probeIdentityChanged` BEFORE `input.ProxyID` Is Applied

- **Evidence**: `quota-extension.patch` H5 (`P1824-1853`) runs at `v0.2.29` `admin_account.go:864` (right after `if input.Extra == nil { prepareCodexFingerprintExtraForUpdate }`), **41 lines BEFORE** `input.ProxyID` updates `account.ProxyID` (`L905-913`) and **50 lines BEFORE** upstream's `if !reflect.DeepEqual(previousProbeIdentity, upstreamBillingProbeIdentity(account))` (`L914-921`).
- **Impact**: On a single-account `ProxyID`-only update, `probeIdentityChanged` at `L864` is `false` (both snapshots have the old `ProxyID`), leaving `apikey_quota_*` temp-unschedulable column pauses intact after proxy rotation (and leaving `APIKeyQuotaManagedExtraKeys` intact on the non-atomic `accountRepo.Update` fallback). H5 also duplicates upstream `L914-921` while omitting `delete(account.Extra, UpstreamBillingGroupSyncEnabledExtraKey)`.
- **Options**:
  - **A2-1 (Recommended)**: Move `probeIdentityChanged || quotaScriptChanged` cleanup to right after upstream `L914-921` (`v0.2.29:921`, `d = 40` above `sub2api-mistral-provider` H5 at `L962`), removing the duplicated `UpstreamBillingProbe*` deletions so upstream owns probe flags and `quota-extension` owns only `APIKeyQuotaManagedExtraKeys` / `APIKeyQuotaSchedulingExtraKeys` + `apikey_quota_` pause clearing.
  - **A2-2**: Keep H5 at `L864` (unchanged from `v0.2.27`; leaves proxy-only `apikey_quota_` pause bug and duplicated cleanup).

### A3 (CONTRACT UPDATE): `v0.2.28` `AccountUsageCell.vue` Mounts `<OllamaCloudUsageCell>` on `account.ollama_cloud_usage`

- **Evidence**: `v0.2.28`/`v0.2.29` `AccountUsageCell.vue:702-706,775` dropped `?.eligible` so ineligible `ollama_cloud` accounts render an `eligible_reason` hint (asserted by `AccountUsageCell.spec.ts:468-545`). Per `.trellis/spec/backend/api-key-quota.md:161`, nonblank `quota_script` overrides native cells for any API-key platform including `ollama_cloud`.
- **Options**:
  - **A3-1 (Recommended)**: Update H1 to `v-if="!usesQuotaScript && account.ollama_cloud_usage"` (`L705`) and H2 to `!account.ollama_cloud_usage` (`L775`).
  - **A3-2**: Retain `?.eligible` (breaks `AccountUsageCell.spec.ts:468-545`).

### A4 (Cross-Plugin Interaction): `sub2api-mistral-provider` Intercepts `ResetAccountQuota` (`admin_account.go:1965`)

- **Evidence**: `quota-extension` clears `apikey_quota_*` keys and `apikey_quota_%` temp pauses inside `account_repo.go` `ResetQuotaUsedAndClearRateLimitCooldown`. `sub2api-mistral-provider` intercepts `ResetAccountQuota` (`admin_account.go:1965`) with `if account.Platform == PlatformMistral { return s.resetMistralQuota(ctx, id) }`, bypassing `ResetQuotaUsedAndClearRateLimitCooldown`.
- **Impact**: On a `mistral` API-key account with a custom `quota_script`, "Reset Quota" will not clear `apikey_quota_*` exhaustion/pauses.
- **Options**:
  - **A4-1 (Recommended for plugin independence)**: Accept and document boundary (Mistral owns Mistral quota reset).
  - **A4-2**: Clear `apikey_quota_*` inside Mistral's reset path (introduces cross-plugin coupling).

### A5 (Verified Boundary — Not a `v0.2.28`/`v0.2.29` Regression): `BulkUpdate` `resetTier` SQL & `UpdateCredentials`/`RevertProxyFallback`

- **`BulkUpdate` `resetTier` SQL (`account_repo.go:3297-3319`)**: Verified SAFE. `resetTier` sets `(CASE ... END)` (`L3303`); `updates.Extra` appends ` || $N::jsonb` (`L3310`); `clearProbe` wraps `(...) - 'upstream_billing_probe'` (`L3314`); H9 appends ` - 'key'` after `L3318`. Valid PostgreSQL; `TestBulkUpdateOpenAITierAddressChange` passes (`updates.Extra == nil`).
- **`UpdateCredentials` (`L866`) & `RevertProxyFallback` (`L4221`)**: Neither was hooked in `v0.2.27`; not a regression (`A5-1`: leave unchanged; `A5-2`: optional future enhancement).

## 2.3 Category B — Upstream Redundancies (`sub2api-quota-extension`)

- **B1**: `admin_account.go` H5 (`v0.2.29:864`) duplicates upstream `L914-921` `UpstreamBillingProbe*` deletions (and misses `UpstreamBillingGroupSyncEnabledExtraKey`). Eliminated by **A2-1**.
- **B2 (Verified Non-Redundant)**: `quota-extension` added NO custom `GetByID` in `UpdateAccountExtra` (so `v0.2.29` `loadAccount()` at `L1111-1122` is a pure H7 context re-anchor) and NO custom `GetByIDs` prefetch in `BulkUpdateAccounts` (`quotaAccountRepoFixture` in `test_upstream_quota_test.go:222` already implements `GetByIDs`, so `v0.2.28` `len(input.Extra) > 0` prefetch is test-safe).

## 2.4 Category C — Mechanical Re-Anchors, Workflow, Modules & Static Tests (`sub2api-quota-extension`)

- **7 Failing Hunks**: `scheduler_cache.go` H1 (`@1589->1757`, include `"grok_usage_snapshot"`); `admin_account.go` H3 (`@621->721`, `previousTierEndpoint`), H7 (`@982->1111`, before `var loadedAccount *Account`), H11 (`@1264->1488`, below `validateOllamaCloudPricingGateForBulkUpdate`); `AccountUsageCell.vue` H1/H2 (per A3-1); `EditAccountModal.vue` H5 (per A1-1).
- **Workflow**: `.github/workflows/build.yml` L11 `v0.2.27 -> v0.2.29`, L73 `"1.27.4" -> "1.27.5"`.
- **`backend/go.mod` & `go.sum`**: Apply cleanly at offset 0 on `v0.2.29` (`regexp2/v2 v2.1.0` & `google/pprof` entry intact; run `go mod verify` / `go test -mod=readonly` during rebase).
- **Static Tests & Constructors**: `v0.2.28` added `billingService` to `NewAdminService` (`admin_service.go:775`) and `NewAccountService`; **zero** `quota-extension` tests call either (`test_upstream_quota_test.go` builds `&adminServiceImpl{...}` directly; `ProvideAccountUsageService` unchanged). No new `lockAndMergeAccountProbeExtra` sqlmock tests added in `v0.2.28`/`v0.2.29` (`TestLockAndMergeAccountProbeExtraProtectsOllamaManagedFields` already existed in `v0.2.27` and is patched). `localeKeyCompleteness.spec.ts` (still `en`+`zh`), `TestAPIContracts`, and `CreateAccountModal.vue` `buildAntigravityExtra`/`buildOpenAIExtra`/`buildAnthropicExtra` are unchanged.

## 2.5 Exact Shared-File Coexistence Matrix (`d >= 4` on `v0.2.29`)

ALL **13 shared files** pass `d >= 4` on `v0.2.29` (ZERO collisions; **3 exact-minimum `d = 4` pairs** to guard during rebase):

| Shared File (`v0.2.29`) | Sibling | Closest Hunk Pair (`v0.2.29` lines) | `d` | Status |
|---|---|---|---:|---|
| `backend/internal/repository/account_repo.go` | `mistral` | quota H10 (`3387`) vs mistral H3 (`3394`) | `6` | SAFE |
| `backend/internal/repository/scheduler_cache.go` | `mistral` | quota H1 (`~1760`) vs mistral H1 (`1577`) | `>180` | SAFE |
| `backend/internal/service/account.go` | `mistral` | quota H1 (`3275`) vs mistral H1 (`1730`) | `>1500` | SAFE |
| `backend/internal/service/account_test_service.go` | `mistral` | quota H1 (`284..288`) vs mistral H1 (`396`) | `>100` | SAFE |
| `backend/internal/service/admin_account.go` | `mistral` | H1 (`167`/`159`) `d=8`; H4 (`841`/`813`) `d=28`; H5-A2-1 (`921`/`962`) `d=40`; H6 (`1046`/`1032`) `d=14`; H7 (`1111`/`1162`) `d=51`; H8 (`1174`/`1162`) `d=12`; H9 (`1183`/`1201`) `d=18` | `>=8` | SAFE |
| `backend/internal/service/admin_account.go` | `codex` | quota H4 (`841`) vs codex H1 (`818`) | `23` | SAFE |
| `backend/internal/service/upstream_billing_probe.go` | `mistral` | quota H5 (`888`) vs mistral H1 (`1138`) | `>240` | SAFE |
| `backend/internal/server/routes/admin.go` | `codex` | quota H1 (`412`) vs codex H2 (`401`) | `11` | SAFE |
| `frontend/src/components/account/AccountUsageCell.vue` | `mistral` | quota H3 (`787`) vs mistral H2 (`800`) | `12` | SAFE |
| `frontend/src/components/account/CreateAccountModal.vue` | `mistral` | H1 `d=14`; H2 `d=8`; H3 `d=9`; **H4 (`5984`) vs mistral H7 (`5988`)** | **`4`** | **TIGHT** |
| `frontend/src/components/account/EditAccountModal.vue` | `mistral` | H1 (`1963`/`1957`) `d=6`; H2 (`3557`/`3563`) `d=6`; H5-A1-1 (`6712`/`6700`) `d=12` | `>=6` | SAFE |
| `frontend/src/i18n/locales/en/admin/accounts.ts` | `mistral` | **quota H1 (`6`) vs mistral H1 (`10`)** | **`4`** | **TIGHT** |
| `frontend/src/i18n/locales/zh/admin/accounts.ts` | `mistral` | **quota H1 (`6`) vs mistral H1 (`10`)** | **`4`** | **TIGHT** |
| `frontend/src/types/index.ts` | `mistral` | quota H1 (`1534`) vs mistral H1 (`951`) | `>580` | SAFE |

## 2.6 Category D — Verified Safe Upstream Changes (`sub2api-quota-extension`)

- `ollama_cloud` (`v0.2.28`): `multi_protocol: true` in `platformCatalog.builtin.json`, `"ollama.com"` in `upstreamBillingProbeOfficialAPIDomains`, included in `EvaluateAccountSchedulingThreshold`, `GetCNProtocolBaseURL` + Create/Edit modal base URL derivation work cleanly.
- `mistral` (sibling): `multi_protocol: true`, `"mistral.ai"` official domain, `<MistralQuotaCell>` inside `showUsageWindows` (cleanly overridden by `usesQuotaScript`).
- `account_usage_service.go` (`v0.2.28` Antigravity expiry/status delegated via `getNativeUsageForAccount`), `wire_gen.go` (`ProvideAccountUsageService` L208 offset 0), `CreateAccountModal.vue` (`ollama_cloud`, `codex_request_compression`, `openai_ignore_default_service_tier_downgrade`), `account_repo.go` (`BulkUpdate` `api_base_urls` sync & `COALESCE(NOT (...), true)`).

---

## Related Specs & Caveats

- **Specs**: `.trellis/spec/backend/{gemini-decisions,api-key-quota,database-guidelines,quality-guidelines,minimal-linux-delivery}.md`; `.trellis/spec/frontend/{component-guidelines,state-management,hook-guidelines,type-safety}.md`.
- **Caveats**: Strictly read-only static + `git apply --check` audit; runtime `go test` / `vitest` must be run after Category A options are chosen and patches rebased. Both plugin submodules already have pre-existing uncommitted root-matching edits to `scripts/build.py`, `tests/support.py`, `tests/test_build.py` (untouched by this audit).
