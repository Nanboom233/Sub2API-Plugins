# v5 Plan Part 2: Upstream Hook Map, Budgets, and Caveats

> **Amended**: `v5-plan-amendments.md` (user-approved 2026-12-11) overrides any conflicting text here (pricing, 6-patch split, thinking metadata, UI hooks, allowlist).

## 3. Zero Breaking Changes + Minimal Upstream Patch Map & Coexistence Proof

### 3.1 Upstream Files Reduced to ZERO Edits (Deleted from Patches)

| Upstream File | Current Diff | v5 Diff | Reason |
| --- | --- | --- | --- |
| `frontend/src/components/account/CNProviderQuotaCell.vue` | `+126 -46` | **`0`** | Replaced by standalone `MistralQuotaCell.vue` (fixes Audit §1.2 + Item #13). |
| `frontend/src/api/admin/cnProviders.ts` | `+7 -1` | **`0`** | Module-local map in `MistralQuotaCell.vue` + TS type predicate (fixes Audit §2.10 + Item #13). |
| `backend/internal/service/pricing_service.go` | `+11 -3` | **`0`** | LiteLLM live sync + compact `BillingService` fallback covers Mistral with zero `parsePricingData` mutation (fixes Audit §1.6 + Item #4). |
| `backend/internal/service/openai_model_mapping.go` | `+9 -0` | **`0`** | **Decision D (Locked: Cut)** — Upstream already excludes `"mistral-"`/`"mixtral-"`; pure `mistral` and standard `composite` groups do not touch this file; zero change to `openai` groups. |
| `openai_gateway_handler.go`, `openai_ws_forwarder_ingress.go`, `openai_ws_http_bridge.go` | `+33 -8` | **`+12 -4`** | **Decision C (Locked: Keep-Slim)** — Strictly scoped (`+1/-1`, `+1/-1`, `+10/-2`), delegating WS bridge execution to `mistral_http.go`. |

### 3.2 Complete Minimal-Hook Map for All Remaining Modified Upstream Files

Every single modified upstream production file below has **ZERO breaking changes** to existing platforms and **verified `d >= 4` spacing** against all 4 sibling plugins (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-quota-extension`) on pristine `v0.2.27`:

| Upstream File | Cur Diff | v5 Target | Exact Hook & Zero-Break Guarantee | Sibling Plugin Coexistence (`d >= 4` on pristine `v0.2.27`) |
| --- | --- | --- | --- | --- |
| `backend/internal/config/config.go` | `+1 -0` | `+1 -0` | Add `"*.mistral.ai"` (or `"api.mistral.ai"`) to default URL allowlist. | None touched. |
| `backend/internal/domain/constants.go` | `+1 -0` | `+1 -0` | Add `PlatformMistral = "mistral"`. | None touched. |
| `backend/internal/domain/platforms.go` | `+1 -0` | `+1 -0` | Append `PlatformMistral` at end of `platformList`. | None touched. |
| `backend/internal/service/domain_constants.go` | `+1 -0` | `+1 -0` | Re-export `PlatformMistral`. | None touched. |
| `backend/internal/service/provider_profile.go` | `+11 -0` | `+11 -0` | Add `PlatformMistral` entry to `providerProfiles` (`DefaultTestModel: "mistral-small-latest"`). | None touched. |
| `backend/internal/service/upstream_billing_probe.go` | `+1 -0` | `+1 -0` | Add `"mistral.ai"` to `upstreamBillingProbeOfficialAPIDomains` (`L1135`). | `quota` ends at `L890` (`d = 245`). |
| `backend/internal/handler/admin/account_handler.go` | `+16 -0` | `+5 -0` | `if account.Platform == service.PlatformMistral { response.Success(c, service.MistralAvailableModels(account)); return }` (helper in `mistral.go`). | None touched. |
| `backend/internal/handler/gateway_handler.go` | `+11 -1` | `+11 -1` | 4 strictly Mistral-scoped hooks in `Models`, `compositeAvailableModels`, `writeModelsList`, `defaultModelIDsForPlatform`. | None touched. |
| `backend/internal/service/account.go` | `+3 -1` | **`+3 -0`** | Inside `case APIProtocolAnthropic:` (`L1578`): `if a.Platform == PlatformMistral { break }` before `return APIProtocolAnthropic`. Zero `-` deletions; `PlatformCline` 100% unchanged! | `quota` touches `L3105, L3138` (`d > 1500`). |
| `backend/internal/service/billing_service.go` | `+11 -1` | **`+18 -0`** | **Revert `isDeepSeekModel` completely (`0` edits)!** Add compact ~10-family Mistral-only fallback map in `initFallbackPricing` (`L814+`) and `mistralFallbackPricing(modelLower)` in `getFallbackPricing` (`L1163+`). Zero `deepseek-*`/`zai-glm-*` hijacking! | `gemini-decisions` at `L790-795`, `L1152-1157` (`d = 19` and `d = 6`). |
| `backend/internal/service/composite_platform.go` | `+4 -0` | **`+4 -0`** | `case "mistral":` + move `case isMistralModel(normalized):` to **end of `switch`** (after `PlatformTypeSafe`), matching Mistral-owned prefixes only (no `deepseek-v4-1-flash-1017`). | None touched. |
| `backend/internal/service/upstream_models.go` | `+39 -1` | **`+2 -0`** | **Revert all `upstreamModelCapabilityEntry` & `extractUpstreamModelCatalog` edits!** Keep ONLY `case "api.mistral.ai": providerID = "mistral"` in `matchModelsDevProviderByKnownHost` (`L745`). | None touched. |
| `backend/internal/service/account_test_service.go` | `+81 -43` | **`+3 -0`** | **Revert Hunks 2 & 3 completely!** Keep ONLY `if account.Platform == PlatformMistral { return s.testMistralConnection(c, account, modelID, prompt) }` at `L388`. `processOpenAIChatCompletionsStream(c, body)` 100% untouched! | `quota` at `L281-296` (`d = 92`). |
| `backend/internal/service/openai_gateway_cc_pipeline.go` | `+85 -2` | **`+10 -1`** | Keep `sendCCUpstreamRequest` signature & non-Mistral body intact; add 3-line early return `if account.Platform == PlatformMistral { return s.sendMistralCCUpstreamRequest(...) }` right after Gemini signatures (`L222`); extract tiny `sendCCUpstreamHTTP` or build HTTP req inside `mistral_http.go` reusing `doOpenAIUpstream` + `handleOpenAIUpstreamTransportError` (eliminating ALL 3 Mistral branches from shared non-Mistral CC path!). | None touched. |
| `backend/internal/service/openai_gateway_chat_completions.go` | `+3 -1` | **`+5 -1`** | Guard `beginMistralForward` + `defer` inside `if account != nil && account.Platform == PlatformMistral`. Zero non-Mistral JSON scan/alloc/defer! | None touched. |
| `backend/internal/service/openai_gateway_forward.go` | `+9 -1` | **`+9 -1`** | Move `beginMistralForward` + `defer` INSIDE the existing `if account != nil && account.Platform == PlatformMistral` block. | None touched. |
| `backend/internal/service/openai_gateway_messages.go` | `+3 -1` | **`+5 -1`** | Guard `beginMistralForward` + `defer` inside `if account != nil && account.Platform == PlatformMistral`. | None touched. |
| `backend/internal/service/openai_gateway_service.go` | `+29 -0` | **`+6 -0`** | 5 struct fields (`L451`) + 1-line `s.closeMistralRuntime()` in `CloseOpenAIWSPool` (`L719`). | None touched. |
| `backend/internal/service/openai_plugin_transport.go` | `+64 -1` | **`+3 -0`** | 3-line `if account != nil && account.Platform == PlatformMistral { return s.doMistralAccountTestUpstream(request, account) }` (`L33`). Move helper to `mistral_http.go` (0 import churn). | None touched. |
| `backend/internal/service/openai_upstream_connection_reset.go` | `+10 -1` | `+10 -1` | `openAIUpstreamRetryKey{}` check (add `ok && retry != nil` safety); identical `true` for all non-Mistral requests. | None touched. |
| `backend/internal/handler/openai_gateway_handler.go` | `+1 -1` | `+1 -1` *(or `0` if Decision C)* | `\|\| requestPlatform == service.PlatformMistral` for HTTPSSE WS ingress. | None touched. |
| `backend/internal/service/openai_ws_forwarder_ingress.go` | `+1 -1` | `+1 -1` *(or `0` if Decision C)* | `\|\| account.Platform == PlatformMistral` for `forceHTTPBridge`. | None touched. |
| `backend/internal/service/openai_ws_http_bridge.go` | `+31 -6` | **`+10 -2`** *(or `0` if Decision C)* | Guard `beginMistralForward` behind `if account.Platform == PlatformMistral`; delegate WS bridge turn request to 1 helper call `s.doMistralWSBridgeRequest(...)` in `mistral_http.go` (no `coderws` import in upstream file). | None touched. |
| `backend/internal/repository/account_repo.go` | `+379 -5` | **`+28 -3`** | Move 325 L of Mistral repo methods to new `account_repo_mistral_quota.go`! In `lockAndMergeAccountProbeExtra`: leave `if err := rows.Err(); err != nil` **untouched**; close `rows` ONLY inside `if account.Platform == service.PlatformMistral && account.Type == service.AccountTypeAPIKey` (`L851`, `d = 110` from `quota` `L741`). In `UpdateCredentials` (`L950`): add Mistral `WHEN`. In `BulkUpdate` (`L3255, L3289, L3365`): if only `mistralIdentityChanged` triggered `extra` with empty `updates.Extra`, use `ELSE extra` (never `COALESCE(extra, '{}'::jsonb)`) so non-Mistral `NULL` rows stay `NULL`! In `RevertProxyFallback` (`L4211`): add Mistral `WHEN`. | `quota` touches `L66-76, L558-563, L679-741, L2915-2920, L3162-3167, L3296-3307, L3371-3376, L3440-3446, L4179-4185`. All Mistral hunks (`L851`, `L950`, `L3255`, `L3289`, `L3365`, `L4211`) have `d >= 6`! |
| `backend/internal/repository/scheduler_cache.go` | `+7 -1` | **`+4 -0`** | **Revert `filterSchedulerCredentials` & `filterSchedulerExtra` completely!** Call `projectMistralSchedulerMetadata(&metadata, account)` inside `buildSchedulerMetadataAccount` right after `if account.IsGrokOAuth()` (`L1575`). Non-Mistral Redis metadata JSON is 100% untouched! | `quota` is at `L1744` (`old L1589` in pre-v0.2.27 header, `GrokMediaEligibleExtraKey` at `L1742`): **`d > 165`**! |
| `backend/internal/service/admin_account.go` | `+112 -2` | **`+45 -1`** | `duplicateAccountDiscardedExtraKeys` init (`L156`, `d = 8` from `quota` `L164`); `buildAccountForCreate` (`L432, L445`, `d > 60` from `quota` `L507`); `UpdateAccount` guarded `if account.Platform == PlatformMistral` (`L655, L729, L842, L905` — verified `d >= 9` from `codex L692` and `quota L621, L738, L761, L917`); `UpdateAccountExtra` (`L991`, `d = 4` from `quota L982-987`); `BulkUpdateAccounts` (`L1030, L1050, L1068`: iterate `cachedTargets` skipping non-Mistral, NEVER returning `ErrAccountNotFound` for missing non-Mistral IDs! `d >= 13` from `quota L1017` and `L1183`); `ResetAccountQuota` (`L1720`, `d > 430`). | All 6 hunks strictly verified `d >= 4` against `codex-candy-eval` and `sub2api-quota-extension`! |
| `backend/internal/service/cn_provider_quota_service.go` | `+21 -0` | `+18 -0` | Strictly `if account.Platform == PlatformMistral` in `QueryUsageForAccount` and `validateCodingPlanAccount`. | None touched. |
| `backend/internal/service/model_rate_limit.go` | `+18 -0` | **`+12 -0`** | Remove both standalone `if a == nil` blocks (Item #12); use `if a != nil && a.Platform == PlatformMistral { ... }`. | None touched. |
| `backend/internal/service/ratelimit_service.go` | `+6 -0` | `+6 -0` | Strictly `if account.Platform == PlatformMistral && ...`. | None touched. |
| `frontend/src/components/account/AccountUsageCell.vue` | `+1 -1` | **`+4 -1`** | 1) `<MistralQuotaCell v-else-if="account.platform === 'mistral'" :account="account" />` after `L542` (`d = 145` above `quota L687`); 2) `import MistralQuotaCell from './MistralQuotaCell.vue'` after `L802` (`d = 12` below `quota L790`); 3) `showUsageWindows` guard at `L879` (`d = 6`/`5` from `quota L873`/`L884`). | Mathematically verified `d >= 5` on all 3 hunks! `quota_script` takes precedence automatically via `L873`. |
| `frontend/src/components/account/CreateAccountModal.vue` | `+24 -2` | `+24 -2` | All 9 hunks strictly gated on `form.platform === 'mistral'` (import `applyMistralExtra` from `./MistralAccountFields.vue`). | Verified `d >= 4` against `quota` (`L3253, L4199, L4292, L5747, L5928`). |
| `frontend/src/components/account/EditAccountModal.vue` | `+28 -3` | `+28 -3` | All 10 hunks strictly gated on `account.platform === 'mistral'`. | Verified `d >= 4` against `quota` (`L1947, L3453, L4138, L4704, L6485, L6517`). |
| `frontend/src/components/account/credentialsBuilder.ts` | `+48 -1` | **`+8 -0`** | Add `vibe_http`/`vibe_acp` cases in `providerModeLabel` (`+4`), add `if (platform === 'mistral') return officialAccountAPISupported(account, mode)` in `cnQuotaCellVisible` (`+3`). Keep `accountChatBaseUrl` private (`-0`); delete `OFFICIAL_MISTRAL_HOSTS`, `isOfficialMistralBaseUrl`, and move `applyMistralExtra` out (`-40 L`). | None touched. |
| `frontend/src/composables/useModelWhitelist.ts` | `+24 -4` | **`+18 -0`** | Keep ALL 10 existing upstream entries in `mistralModels` (including `'codestral-mamba'`), append new Mistral-owned IDs only (no `'zai-glm-*'` / `'deepseek-v4-1-flash-1017'`), add `mistralPresetMappings` + `if (platform === 'mistral')`. | None touched. |
| `frontend/src/components/common/{ModelIcon,PlatformIcon}.vue`, `UseKeyModal.vue`, `platformCatalog.builtin.json`, `locales/{en,zh}/admin/accounts.ts`, `types/index.ts`, `keyGroupProviders.ts`, `platformColors.ts` | `+71 -3` | `+71 -3` | Already verified strictly additive in Audit §3.1. | `locales` (`L9`, `d >= 4` from `quota L5`), `types/index.ts` (`L947`, `d > 560` from `quota L1516`). |
| **11 Upstream Test Fixtures** (`6 Go + 5 Vitest`) | `+35 -25` | `+35 -25` | Strictly explicit platform-enumeration list/count updates (Audit §3.2). | None touched. |

---

## 4. Aggressive Line-Budget Slimdown Plan

### 4.1 Production Patch Budget (Current `12,136 L` → Target `~6,050 L`, -50%)

5 clean responsibility-scoped patches (zero artificial `internal/pkg/mistralacp` split; `scripts/build.py` discovers sorted `patches/*.patch` dynamically):

| Patch (v5) | Contents | Current Total (v4.7) | Target v5 (Locked A+B+C, Cut D) | Key Reductions |
| --- | --- | ---: | ---: | --- |
| `0001-platform-catalog.patch` | Platform registration, 6 Go test fixtures, `mistral.go` | `1,403 L` | `~540 L` | Delete `pricing_service.go` (`-57`), `openai_model_mapping.go` (`-20`, Decision D cut), `upstream_models.go` struct/loop (`-53`), `isDeepSeekModel` (`-10`), `mistral.go` bloat (`-609` from `mistralModels`/`mistralModelSpecFor`/`mistralWalletSpec`/constants). |
| `0002-acp-runtime.patch` *(merges old `0002` + `0003`)* | `mistral_acp_install.go`, `mistral_acp_proc_{unix,windows}.go`, `mistral_acp_runtime.go`, `mistral_acp_egress.go`, `mistral_acp_mcp.go` | `4,710 L` | `~2,725 L` | Move into `internal/service` (`-380` DTOs + `-1,252` runtime slim incl. dropping `staleTokenMatch`), stdlib `ReverseProxy` + `ServeMux` (`-320` egress), slim `mcp` (`-185`). Keeps slim Alpine GLIBC (Decision A) & slim 30s parked MCP resume (Decision B, `~355–385 L` prod). |
| `0003-gateway-forwarding.patch` *(old `0004`)* | Gateway hooks + `mistral_http.go` + `mistral_acp.go` | `3,724 L` | `~1,460 L` | Revert `account_test_service.go` (`-167`), shrink `cc_pipeline`/`plugin_transport`/`gateway_service`/`ws_bridge` (`-215`), typed `mistral_http.go` (`-822`, keeps slim Codex WS bridge per Decision C), zero-DTO `mistral_acp.go` (`-969`). |
| `0004-quota-account-policy.patch` *(old `0005`)* | Repo/service quota hooks + `account_repo_mistral_quota.go` + `mistral_usage.go` | `1,252 L` | `~680 L` | Extract 325L out of `account_repo.go` into slim `account_repo_mistral_quota.go` (`~240 L`), slim `admin_account.go`/`scheduler_cache.go`/`model_rate_limit.go`, slim `mistral_usage.go` (`-164`). |
| `0005-admin-ui.patch` *(old `0006`)* | Frontend hooks + `MistralQuotaCell.vue` + `MistralAccountFields.vue` + 5 Vitest fixtures | `1,047 L` | `~640 L` | Revert `CNProviderQuotaCell.vue` (`-258`) + `cnProviders.ts` (`-21`), replace with crisp `MistralQuotaCell.vue` (`~145`), cut 40L from `credentialsBuilder.ts`, trim `useModelWhitelist.ts`. |
| **TOTAL PATCHES** | **All 5 production patches** | **`12,136 L`** | **`~6,045 L`** (**-50%**) | **Zero breaking changes; 0 CJK comments.** |

### 4.2 Locked Feature-Scope Decisions (Confirmed by User 2026-12-10)

- **Decision A — KEEP-SLIM**: Retain slim Alpine private `.deb` GLIBC unpacker in `mistral_acp_install.go` (`~276 L` prod + `~120 L` tests).
- **Decision B — KEEP-SLIM**: Retain slim `30s` demand-evictable parked MCP session continuation (`~355–385 L` prod + `~220–280 L` tests; drop unnecessary `staleTokenMatch`/`acquireStale`) per empirical wire-parity & KV-cache evidence in `research/decisions-b-d-evidence.md`.
- **Decision C — KEEP-SLIM**: Retain slim Codex Responses WebSocket-to-Chat bridge for Mistral (`~264 L` prod, minimal hooks on `openai_gateway_handler.go`, `openai_ws_forwarder_ingress.go`, `openai_ws_http_bridge.go`).
- **Decision D — CUT (`0` edits)**: Leave `backend/internal/service/openai_model_mapping.go` completely untouched (`0` edits); zero impact on `mistral` groups or standard `composite` groups, zero intrusion on `openai` groups.

### 4.3 Plugin Test Slimdown Plan (`8,115 L` → `~2,050–2,400 L` Keep-Slim / `~1,400–1,800 L` With Cuts)

| Test File (`plugins/sub2api-mistral-provider/tests/`) | Current | Target (Keep-Slim) | Concrete Delete / Merge Actions |
| --- | ---: | ---: | --- |
| `test_mistral_acp_test.go` *(renamed/re-annotated from `test_mistral_acp_runtime_test.go`, `// sub2api-package: backend/internal/service`)* | `3,940 L` (51 tests) | **`~800 L`** (~12 tests) | **Delete**: `TestMistralV47RuntimeMCPAndProvisionerRegressions` (186L), `TestMistralV471RuntimeAndProvisionerRegressions` (300L), 10 micro-unit tests on deleted/internal helpers (`TestSmokeOutput*`, `TestSmokeRuntimeDetached*`×3, `TestMistralChildPipeDirections`, `TestMistralCanonicalJSON*`, `TestSSEReaderSurfacesTransportErrors`, `TestMistralDoneBeforeEOFNoContextCanceledRace`, `TestMistralPost200InitialFlushAbort`). **Shrink/Merge**: Break giant 585L `TestMistralACPProcess` into concise subtests (`~180L`); merge 20 overlapping lifecycle/barrier/timer/eviction tests into 4 table-driven tests (`PoolLifecycle`, `EgressReverseProxy`, `MCPBatchAndResume`, `ProvisionerSmoke`). Remove all 25 CJK comments. |
| `test_mistral_service_test.go` | `2,939 L` (49 tests) | **`~780 L`** (~11 tests) | **Delete**: `TestMistralV47PolicyOveragePrefixAndCapacityRegressions` (86L), `TestMistralV47RequestIRSanitizationAndQuotaRegressions` (150L), `TestMistralV471ServiceRegressions` (296L), `TestMistralPricingCatalogMatchesModelSpecs` (45L), `TestMistralACPFinishReasonResponses` (37L), `TestMistralModelRateLimitNilAccountSafe` (7L), and all 11 calls to deleted `normalizeMistralACPRequest`. **Merge**: Collapse 4 `ThinkChunk*` tests, 4 `AccountTest*` tests (testing `processMistralTestStream`, not upstream `processOpenAIChatCompletionsStream`), 4 `WSBridge*` tests, 141L `ToolArguments` test, and scattered redaction/rate-limit/quota/fallback tests into concise table-driven behavioral suites. Remove all 36 CJK comments. |
| `test_account_repo_mistral_quota_test.go` | `562 L` (11 tests) | **`~280 L`** (~5 tests) | Collapse 176L helper boilerplate + 11 overlapping tests into 5 table-driven suites: `SchedulerMetadataProjection` (verifying non-Mistral metadata unchanged!), `QuotaSnapshotCASAndOutbox`, `LockedMergeAndCOWHolds`, `IdentityChangeSQLCleanup` (verifying non-Mistral `NULL` `extra` stays `NULL` in `BulkUpdate`!), `UpdateCredentialsAndRevertFallback`. |
| `test_mistral_handler_test.go` | `92 L` (1 test) | **`~70 L`** (1 test) | Keep slim; drop `zai-glm`/`deepseek-v4-1-flash-1017` assertions. |
| `test_mistral_account_ui.test.ts` | `582 L` (16 tests) | **`~320 L`** (~9 tests) | Update quota tests to mount `MistralQuotaCell.vue` directly + verify `AccountUsageCell.vue` mounts `MistralQuotaCell` for Mistral and leaves `CNProviderQuotaCell` untouched for Zhipu/Kimi; consolidate overlapping refresh tests; verify `'codestral-mamba'` remains in `allModels`. |
| **TOTAL PLUGIN-OWNED TESTS** | **`8,115 L`** | **`~2,250 L`** (**-72%**) | *(~1,600 L if Decisions A+B+C are cut; 0 CJK comments!)* |

### 4.4 100% English Comments Verification Gate (Item #11)

Run before `trellis-check` sign-off (must return **0 matches**):
```bash
python3 - <<'EOF'
import glob, re, sys
bad = []
for path in sorted(glob.glob("plugins/sub2api-mistral-provider/patches/*.patch")):
    cur = ""
    for i, line in enumerate(open(path), 1):
        if line.startswith("diff --git "):
            cur = line.strip().split(" b/", 1)[1]
        if cur.startswith("frontend/src/i18n/locales/zh/"):
            continue
        if line.startswith("+") and not line.startswith("+++"):
            s = line[1:].lstrip()
            if (s.startswith(("//", "/*", "*", "<!--"))) and re.search(r"[\u4e00-\u9fff]", s):
                bad.append(f"{path}:{i}: {s.rstrip()}")
for path in sorted(glob.glob("plugins/sub2api-mistral-provider/tests/test_mistral*") +
                   glob.glob("plugins/sub2api-mistral-provider/tests/test_account_repo_mistral*")):
    for i, line in enumerate(open(path), 1):
        s = line.lstrip()
        if (s.startswith(("//", "/*", "*", "<!--"))) and re.search(r"[\u4e00-\u9fff]", s):
            bad.append(f"{path}:{i}: {s.rstrip()}")
print(f"CJK comment violations: {len(bad)}")
for item in bad:
    print(" ", item)
sys.exit(1 if bad else 0)
EOF
```

---

## 6. Related Specs & Caveats

- `.trellis/spec/backend/quality-guidelines.md` (`### No Breaking Changes Towards Sub2API`, flat `tests/`, single-pass `build.py`).
- `.trellis/spec/frontend/type-safety.md` & `component-guidelines.md` (strict TS without `any`/`as string`, `<script setup lang="ts">`, Tailwind `dark:` variants).
- `.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/sub2api-breaking-changes-audit-part{1,2}.md` (exact `patch:line` diffs for all 58 modified upstream files).
- `.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/user-slimdown-ledger.md` (Items #1–#13).
- **Caveat**: If `test_mistral_acp_runtime_test.go` is kept under the same filename vs renamed to `test_mistral_acp_test.go`, remember to update its `// sub2api-package: backend/internal/pkg/mistralacp` header to `// sub2api-package: backend/internal/service` (the common test runner reads this annotation directly to stage the file!).
