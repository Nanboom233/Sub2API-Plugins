# Research: Upstream `v0.2.28 -> v0.2.29` Rebase & Deep Logic-Interaction Audit (`sub2api-mistral-provider`)

- **Query**: Comprehensive read-only rebase and deep behavioral/logic-interaction audit for updating `plugins/sub2api-mistral-provider` (`patches/0001..0006`) from `Wei-Shaw/sub2api v0.2.28` (`aa5d53fe81509314f371d53e3b3aa6495ac88b00`) to `v0.2.29` (`b0d97176144fddc6e860a011bb43e10397650165`).
- **Scope**: Internal (`upstream-v0228` vs `upstream-v0229`, `plugins/sub2api-mistral-provider/`, `.github/workflows/build.yml`, sibling `plugins/*/patches/`).
- **Date**: 2026-12-12

---

## 1. Complete `v0.2.28 -> v0.2.29` File & Dependency Delta

Diffing pristine `upstream-v0228` against `upstream-v0229` (`diff -rq --exclude=.git`) yields **88 changed files** (**78 modified**, **8 added**, **2 deleted**; `+5033 / -268` lines).

### 1.1 Subsystem File Inventory (88 Files)

| Subsystem | Count | Files (`M`=modified, `A`=added, `D`=deleted) |
|---|---:|---|
| **1. Go Toolchain, Deps, CI & Version** | 10 | `M` `.github/workflows/backend-ci.yml`, `M` `.github/workflows/release.yml`, `M` `.github/workflows/security-scan.yml`, `M` `DEV_GUIDE.md`, `M` `Dockerfile`, `M` `backend/Dockerfile`, `M` `deploy/Dockerfile`, `M` `backend/cmd/server/VERSION`, `M` `backend/go.mod`, `M` `backend/go.sum` |
| **2. OpenAI GPT-6.3 Astra & Persistent Reasoning (Backend)** | 34 | `M` `backend/internal/handler/composite_platform.go`, `M` `backend/internal/handler/openai_gateway_handler.go`, `M` `backend/internal/pkg/apicompat/anthropic_to_responses.go`, `M` `backend/internal/pkg/openai/constants.go`, `M` `backend/internal/pkg/openai/constants_test.go`, `M` `backend/internal/pkg/openai/instructions_test.go`, `M` `backend/internal/service/billing_service.go`, `M` `backend/internal/service/openai_codex_model_metadata.go`, `M` `backend/internal/service/openai_codex_models_service.go`, `M` `backend/internal/service/openai_codex_transform.go`, `M` `backend/internal/service/openai_compact_fallback.go`, `M` `backend/internal/service/openai_compat_model.go`, `M` `backend/internal/service/openai_compat_model_test.go`, `M` `backend/internal/service/openai_compat_prompt_cache_key.go`, `M` `backend/internal/service/openai_gateway_chat_completions.go`, `M` `backend/internal/service/openai_gateway_chat_completions_raw.go`, `M` `backend/internal/service/openai_gateway_forward.go`, `M` `backend/internal/service/openai_gateway_messages_chat_fallback.go`, `M` `backend/internal/service/openai_gateway_request_body.go`, `M` `backend/internal/service/openai_gateway_responses_chat_fallback.go`, `M` `backend/internal/service/openai_gateway_usage.go`, `M` `backend/internal/service/openai_gpt56_max_test.go`, `M` `backend/internal/service/openai_model_alias.go`, `M` `backend/internal/service/openai_reasoning_effort_candidates_test.go`, `M` `backend/internal/service/openai_reasoning_effort_policy.go`, `M` `backend/internal/service/openai_ws_forwarder_ingress.go`, `M` `backend/internal/service/openai_ws_v2_passthrough_adapter.go`, `M` `backend/internal/service/openai_ws_v2_passthrough_adapter_effort_test.go`, `M` `backend/internal/service/pricing_service.go`, `M` `backend/internal/service/upstream_models.go`, `M` `backend/resources/model-pricing/model_prices_and_context_window.json`, `A` `backend/internal/handler/openai_gpt63_policy_test.go`, `A` `backend/internal/pkg/openai/codex_gpt63_astra.json`, `A` `backend/internal/service/openai_gpt63_test.go` |
| **3. OpenAI Service-Tier Billing Override (Backend)** | 15 | `M` `backend/internal/handler/admin/account_codex_import.go`, `M` `backend/internal/handler/admin/account_handler.go`, `M` `backend/internal/handler/admin/openai_oauth_handler.go`, `M` `backend/internal/repository/account_repo.go`, `M` `backend/internal/repository/account_repo_upstream_billing_probe_update_test.go`, `M` `backend/internal/service/account.go`, `M` `backend/internal/service/admin_account.go`, `M` `backend/internal/service/crs_sync_service.go`, `M` `backend/internal/service/openai_bulk_account_settings.go`, `M` `backend/internal/service/openai_gateway_record_usage_test.go`, `M` `backend/internal/service/service_tier_billing.go`, `M` `backend/internal/service/service_tier_billing_test.go`, `A` `backend/internal/handler/admin/account_handler_service_tier_billing_test.go`, `A` `backend/internal/service/account_service_tier_billing_test.go`, `A` `backend/internal/service/crs_sync_service_tier_billing_test.go` |
| **4. OpenAI Quota Auto-Reset Conditions (Backend)** | 6 | `M` `backend/internal/repository/scheduler_cache.go`, `M` `backend/internal/repository/scheduler_cache_unit_test.go`, `M` `backend/internal/service/openai_gateway_scheduling.go`, `M` `backend/internal/service/openai_quota_auto_reset.go`, `M` `backend/internal/service/openai_quota_auto_reset_config.go`, `M` `backend/internal/service/openai_quota_auto_reset_test.go` |
| **5. OpenAI Rate-Limit & Passthrough Fixes (Backend)** | 3 | `M` `backend/internal/service/model_rate_limit.go`, `M` `backend/internal/service/openai_capacity_shed_model_rule_test.go`, `M` `backend/internal/service/openai_gateway_passthrough.go` |
| **6. Frontend (Modals, Whitelist, Keys, i18n, Types)** | 15 | `M` `frontend/src/components/account/BulkEditAccountModal.vue`, `M` `frontend/src/components/account/CreateAccountModal.vue`, `M` `frontend/src/components/account/EditAccountModal.vue`, `M` `frontend/src/components/account/__tests__/BulkEditAccountModal.spec.ts`, `M` `frontend/src/components/account/__tests__/CreateAccountModal.spec.ts`, `M` `frontend/src/components/account/__tests__/EditAccountModal.spec.ts`, `M` `frontend/src/components/keys/UseKeyModal.vue`, `M` `frontend/src/components/keys/__tests__/UseKeyModal.spec.ts`, `M` `frontend/src/composables/__tests__/useModelWhitelist.spec.ts`, `M` `frontend/src/composables/useModelWhitelist.ts`, `M` `frontend/src/i18n/locales/en/admin/accounts.ts`, `M` `frontend/src/i18n/locales/zh/admin/accounts.ts`, `M` `frontend/src/types/index.ts`, `A` `frontend/src/components/account/openaiServiceTierBilling.ts`, `A` `frontend/src/components/account/__tests__/openaiServiceTierBilling.spec.ts` |
| **7. Docs & Partner Assets** | 5 | `M` `README.md`, `M` `README_CN.md`, `M` `README_JA.md`, `D` `assets/partners/logos/cctk.jpg`, `D` `assets/partners/logos/modelflare.png` |

### 1.2 Dependencies, Tool Versions & Build Compatibility

- **`backend/cmd/server/VERSION`**: `0.2.28` -> `0.2.29`.
- **`backend/go.mod`**:
  - Toolchain directive bumped: `go 1.27.4` -> `go 1.27.5` (`backend/go.mod:3`). All 3 Dockerfiles (`Dockerfile:11`, `backend/Dockerfile:1`, `deploy/Dockerfile:10`), 3 upstream CI workflows (`backend-ci.yml:38,78`, `release.yml:149`, `security-scan.yml:26`), and `DEV_GUIDE.md:56` bump Go to `1.27.5`.
  - Direct `golang.org/x/*` updates: `crypto v0.58.0->v0.60.0`, `mod v0.41.0->v0.42.0`, `net v0.62.0->v0.64.0`, `sync v0.24.0->v0.25.0`, `term v0.47.0->v0.48.0`.
  - Indirect `golang.org/x/*` updates: `sys v0.49.0->v0.50.0`, `text v0.43.0->v0.44.0`, `tools v0.51.0->v0.52.0`.
  - No new third-party dependencies added; `backend/go.sum` updates `golang.org/x/*` hashes and prunes stale sums (`gorilla/websocket v1.5.3`, `mattn/go-runewidth`, `olekukonko/tablewriter`, `rivo/uniseg`, `spf13/cobra`, `golang.org/x/image v0.41.0`).
- **`frontend/package.json` & `frontend/pnpm-lock.yaml`**: **100% identical** between `v0.2.28` and `v0.2.29`.
- **`plugins/sub2api-mistral-provider/scripts/build.py`**: Compatible with `v0.2.29` without edits (`PNPM = "pnpm@12.16.1"` at `:20`; `prepare_installer` at `:105-107` reads `go ` / `toolchain ` directives dynamically from `tree/backend/go.mod`, so the installer module automatically receives `go 1.27.5`).
- **`plugins/sub2api-mistral-provider/.github/workflows/build.yml`**:
  - Line `11`: `default: v0.2.28` (must bump to `v0.2.29`).
  - Line `73`: `go-version: "1.27.4"` (must bump to `"1.27.5"` — otherwise Go `1.27.4` triggers an unpinned toolchain download on `go 1.27.5` while keeping cache keys at `1.27.4` on lines `112`/`114`, or fails outright under `GOTOOLCHAIN=local`).
  - Out-of-scope mono-repo note: root `.github/workflows/build.yml` currently has `default: v0.2.27` (`:11`) and `go-version: "1.27.4"` (`:73`).

### 1.3 Upstream `rg -i mistral` Delta

Both `v0.2.28` and `v0.2.29` contain **30 matches** with **0 semantic changes** (line-number shifts only):
- `backend/internal/service/billing_service.go`: `mistral-large-3` lines shifted `+3` (`1077->1080`, `1080->1083`, `1458->1461`, `1459->1462`).
- `frontend/src/composables/useModelWhitelist.ts`: `case 'mistral'` and Ollama `'mistral-large-3:675b'` shifted `+1` (`532->533`, `565->566`).
- No new upstream Mistral models, pricing entries, Ollama entries, or platform references were added in `v0.2.29`.

### 1.4 `v0.2.28` & `1.27.4` References in `plugins/sub2api-mistral-provider/` (Excl. `dist/`, `.git/`)

| File | Line | Current Value | Required Update |
|---|---:|---|---|
| `plugins/sub2api-mistral-provider/.github/workflows/build.yml` | 11 | `default: v0.2.28` | `default: v0.2.29` |
| `plugins/sub2api-mistral-provider/.github/workflows/build.yml` | 73 | `go-version: "1.27.4"` | `go-version: "1.27.5"` |

No other `0.2.28`, `aa5d53fe`, or `1.27.4` references exist in `patches/`, `scripts/`, or `tests/`.

---

## 2. Patch Dry-Run & Multi-Plugin Coexistence on `v0.2.29`

All dry-runs were executed in an isolated copy `/tmp/v0229-audit-dryrun` using `git apply --check --binary -v` (subsequently removed via `/usr/bin/trash`).

### 2.1 Mistral `0001..0006` Dry-Run Matrix on `v0.2.29`

| Patch | Files (New/Mod) | Individual | Offsets / Failures on `v0.2.29` |
|---|---:|---|---|
| `0001-platform-catalog.patch` | 20 (1/19) | **CLEAN** | 5 offset hunks: `account_handler.go` `#1 (+12)`, `account.go` `#1 (+42)`, `billing_service.go` `#1 (+3), #2 (+3), #3 (+3)` |
| `0002-runtime-install.patch` | 3 (3/0) | **CLEAN** | 0 offsets |
| `0003-runtime-session.patch` | 3 (3/0) | **CLEAN** | 0 offsets |
| `0004-gateway-forwarding.patch` | 13 (2/11) | **CLEAN** | 0 offsets |
| `0005-quota-account-policy.patch` | 8 (2/6) | **FAIL (1 hunk)** | **Fails**: `backend/internal/service/admin_account.go` hunk `#5` (`v0.2.28:860`). Offset hunks: `account_repo.go` `#3 (+6), #4 (+6)`; `admin_account.go` `#2 (+71), #3 (+80), #4 (+80)` (and with `#5` mechanically re-anchored: `#6 (+93), #7 (+119), #8 (+119), #9 (+119), #10 (+119)`). |
| `0006-admin-ui.patch` | 22 (3/19) | **CLEAN** | 14 offset hunks: `CreateAccountModal.vue` `#2..#8 (+48..+69)`; `EditAccountModal.vue` `#4..#9 (+68..+119)`; `useModelWhitelist.ts` `#2 (+1)` |
| **Cumulative `0001..0006` (as-is)** | 69 | **FAIL** | Stops at `0005` `admin_account.go:860` |
| **Cumulative `0001..0006` (re-anchored `0005` `#5`)** | 69 | **CLEAN** | `rc=0` (29 clean offset hunks total across `0001`, `0005`, `0006`) |

#### Exact Failing Hunk Detail (`0005-quota-account-policy.patch`, `backend/internal/service/admin_account.go:860`)

- **`v0.2.28` (`admin_account.go:860-866`)**:
  ```go
  			delete(account.Extra, OpenCodeGoUsageAutoRefreshExtraKey)
  			delete(account.Extra, OpenCodeGoUsageSnapshotExtraKey)
  		}
  	}
  	// 只在指针非 nil 时更新 Concurrency（支持设置为 0）
  	if input.Concurrency != nil {
  ```
- **`v0.2.29` (`admin_account.go:940-960`)**: Upstream inserted 13 lines (`944-956`) between the closing `}` of the OpenCodeGo block (`943`) and `// 只在指针非 nil 时更新 Concurrency` (`957`):
  ```go
  			delete(account.Extra, OpenCodeGoUsageAutoRefreshExtraKey)
  			delete(account.Extra, OpenCodeGoUsageSnapshotExtraKey)
  		}
  	}
  	if account.Extra != nil && !isOpenAIAutoResetCreditAccount(account) {
  		stripOpenAIAutoResetCreditManagedExtra(account.Extra, true)
  	}
  	if account.Platform == PlatformOpenAI && account.Extra[OpenAIIgnoreDefaultServiceTierDowngradeExtraKey] == true {
  		...
  	}
  	// 只在指针非 nil 时更新 Concurrency（支持设置为 0）
  ```
- **Mistral hunk `#5`** inserts 3 lines inside `if account.Extra != nil` right after line `942` (`if account.Platform == PlatformMistral && (account.Type != AccountTypeAPIKey || !mistralAccountIdentitySame(beforeMistral, account)) { StripMistralManagedExtra(account.Extra, true) }`). Updating only the 2 trailing context lines to lines `944-945` resolves the conflict cleanly.

### 2.2 Sibling Plugin Dry-Run & Coexistence Matrix (`v0.2.28` vs `v0.2.29`)

| Sibling Plugin | `v0.2.28` Alone | `v0.2.29` Alone | Shared Files w/ Mistral | Combined w/ Mistral (re-anchored `0005`) on `v0.2.29` |
|---|---|---|---:|---|
| `codex-candy-eval` | **CLEAN** | **CLEAN** | 1 | **CLEAN** in both orders (`candy+mistral`, `mistral+candy`, `rc=0`) |
| `gemini-signature-rectifier` | **CLEAN** | **CLEAN** | 0 | **CLEAN** in both orders + 3-way (`candy+rect+mistral`, `mistral+candy+rect`, `rc=0`) |
| `gemini-decisions` | **FAIL** (3 files) | **FAIL** (same 3 files) | 1 | Pre-existing drift on `routes/gateway.go:217`, `billing_service.go:1152`, `gateway_forward.go:1019` (unrelated to Mistral or `v0.2.29`) |
| `sub2api-quota-extension` | **FAIL** (3 files) | **FAIL** (4 files) | 12 | Pre-existing drift on `scheduler_cache.go:1589`, `admin_account.go:621/982/1264`, `AccountUsageCell.vue:687/758`, plus new `v0.2.29` drift on `EditAccountModal.vue:6485` (`auto_reset_credit_*` cleanup block) |

### 2.3 Shared-File Hunk Line-Spacing Audit (`d >= 4` Check on `v0.2.29`)

Untouched-line distance `d` between Mistral edit anchors and sibling edit anchors on `v0.2.29` (all shared files verified; **every pair satisfies `d >= 4`**):

| Shared File | Sibling | Closest Mistral Hunk (`v0.2.29` lines) | Closest Sibling Hunk (`v0.2.29` lines) | `d` (untouched lines) | Status |
|---|---|---|---|---:|---|
| `backend/internal/service/admin_account.go` | `codex-candy-eval` | `#4` `@810-815` (ins `812.5`) | `0007` `@815-820` (ins `817.5`) | **5** | Pass (`>=4`) |
| `backend/internal/service/billing_service.go` | `gemini-decisions` | `#1` `@1235-1240` (ins `1237.5`) | `getFallbackPricing` top (`~1227`) | **~10** | Pass (`>=4`) |
| `backend/internal/repository/account_repo.go` | `sub2api-quota-extension` | `#3` `@3391-3396` (ins `3393.5`) | `@3385-3390` (ins `3387.5`) | **6** | Pass (`>=4`) |
| `backend/internal/repository/scheduler_cache.go` | `sub2api-quota-extension` | `#1` `@1574-1579` (ins `1576.5`) | `filterSchedulerExtra` (`~1760`) | **>180** | Pass (`>=4`) |
| `backend/internal/service/admin_account.go` | `sub2api-quota-extension` | `#1` `@156-161` / `#5` `@940-945` / `#7` `@1159-1164` | `@164-169` / `@1043-1048` / `@1171-1176` | **8** (min) | Pass (`>=4`) |
| `backend/internal/service/account.go` | `sub2api-quota-extension` | `#1` `@1727` | `@3272` | **>1500** | Pass (`>=4`) |
| `backend/internal/service/account_test_service.go` | `sub2api-quota-extension` | `#1` `@393` | `@281-296` | **97** | Pass (`>=4`) |
| `backend/internal/service/upstream_billing_probe.go` | `sub2api-quota-extension` | `#1` `@1135` | `@885` | **245** | Pass (`>=4`) |
| `frontend/src/components/account/AccountUsageCell.vue` | `sub2api-quota-extension` | `#2` `@797-802` (ins `799.5`) | `@784-795` (edit `787-792`) | **7** | Pass (`>=4`) |
| `frontend/src/components/account/CreateAccountModal.vue` | `sub2api-quota-extension` | `#7` `@5985-5990` (ins `5987.5`) | `@5981-5986` (ins `5983.5`) | **4** | Pass (boundary `d=4`) |
| `frontend/src/components/account/EditAccountModal.vue` | `sub2api-quota-extension` | `#3` `@1954-1959` / `#4` `@3560-3565` / `#9` `@6697` | `@1960-1965` / `@3554-3559` / rebased `@6726` | **6** (min) | Pass (`>=4`) |
| `frontend/src/i18n/locales/en/admin/accounts.ts` | `sub2api-quota-extension` | `#1` `@7-12` (ins `9.5`) | `@3-8` (ins `5.5`) | **4** | Pass (boundary `d=4`) |
| `frontend/src/i18n/locales/zh/admin/accounts.ts` | `sub2api-quota-extension` | `#1` `@7-12` (ins `9.5`) | `@3-8` (ins `5.5`) | **4** | Pass (boundary `d=4`) |
| `frontend/src/types/index.ts` | `sub2api-quota-extension` | `#1` `@948` | `@1531` | **580+** | Pass (`>=4`) |

Note: Re-anchoring Mistral's `0005` hunk `#5` at `admin_account.go:940-945` keeps it `>120` lines away from `codex-candy-eval` (`815-820`) and `>90` lines away from `sub2api-quota-extension`'s nearest hunks (`~840` and `1043-1048`).

---

## 3. Deep Upstream Behavioral & Logic-Interaction Audit (4-Category Classification)

Every non-doc diff across all 88 files was read line-by-line, and all 5 removed/renamed backend symbols (`normalizeOpenAIReasoningEffort`, `supportsOpenAIReasoningEffortMax`, `mergeCRSOpenAILongContextBillingExtra`, plus 2 renamed test names) and 1 frontend local symbol (`thresholds`) were cross-checked against `plugins/sub2api-mistral-provider/patches/` and `tests/` (**0 references found**).

### Category A — Real Logic Conflicts / Behavioral Bugs / Missing Hooks

**None (0 findings).**

No upstream `v0.2.29` behavioral change conflicts with Mistral's runtime, gateway forwarding, pricing/billing gates, quota persistence, scheduler projection, rate limiting, composite pools, or admin UI. Every new `v0.2.29` policy/billing/auto-reset hook is strictly gated to `PlatformOpenAI` or `openai.GPT63ModelID(model) != ""`.

### Category B — New Upstream Redundancies

#### B1. Redundant `GetByID` Call in `UpdateAccountExtra` (`0005-quota-account-policy.patch`)

- **Evidence**:
  - `v0.2.29` `backend/internal/service/admin_account.go:1111-1161`: Upstream refactored `UpdateAccountExtra` to introduce a memoized `loadAccount := func() (*Account, error)` closure, replacing individual `s.accountRepo.GetByID(ctx, id)` calls for `openAILongContextBillingEnabledKey`, `OpenAIIgnoreDefaultServiceTierDowngradeExtraKey`, and `OllamaCloudAllowedModelsExtraKey`.
  - Mistral `0005-quota-account-policy.patch` hunk `#7` (`v0.2.28:1040` -> lands at `v0.2.29:1162`): Still calls `account, err := s.accountRepo.GetByID(ctx, id)` directly when `updates["allow_api_fallback"]` is present.
- **Impact**: Functional as-is for single-key updates, but causes a second `GetByID` DB query if a caller submits `allow_api_fallback` alongside another guarded key (`openai_long_context_billing_enabled`, `openai_ignore_default_service_tier_downgrade`, or `ollama_cloud_allowed_models`).
- **Options**:
  - **B1-1 (Adopt upstream helper)**: Replace `account, err := s.accountRepo.GetByID(ctx, id)` with `account, err := loadAccount()`. Single DB read across all checks; matches upstream style.
  - **B1-2 (Keep unchanged)**: Retain `s.accountRepo.GetByID(ctx, id)` to minimize patch churn.

### Category C — Pure Mechanical Re-Anchors, Static Test Count Updates & Version/Toolchain Bump

1. **C1 — Mandatory Hunk Re-Anchor (`0005-quota-account-policy.patch`)**:
   - `backend/internal/service/admin_account.go` hunk `#5` (`v0.2.28:860` -> `v0.2.29:940-945`).
   - Re-anchor trailing context from `// 只在指针非 nil 时更新 Concurrency` to `if account.Extra != nil && !isOpenAIAutoResetCreditAccount(account) {` / `stripOpenAIAutoResetCreditManagedExtra(account.Extra, true)` (keeping Mistral's 3-line cleanup inside the existing `if account.Extra != nil` block at `935-943`).
2. **C2 — Mandatory Workflow Version & Go Toolchain Bump**:
   - `plugins/sub2api-mistral-provider/.github/workflows/build.yml:11`: `default: v0.2.28` -> `default: v0.2.29`.
   - `plugins/sub2api-mistral-provider/.github/workflows/build.yml:73`: `go-version: "1.27.4"` -> `go-version: "1.27.5"` (required to match `backend/go.mod:3` and avoid CI cache-key skew / `GOTOOLCHAIN=local` failure; see upstream `DEV_GUIDE.md:56`).
3. **C3 — Optional Clean-Offset Refresh (29 Hunks)**:
   - Refresh hunk headers/context on `0001` (`account_handler.go`, `account.go`, `billing_service.go`), `0005` (`account_repo.go`, `admin_account.go`), and `0006` (`CreateAccountModal.vue`, `EditAccountModal.vue`, `useModelWhitelist.ts`) so all 6 patches apply with 0 offsets on `v0.2.29`.
4. **C4 — Static Test Count / Enumeration / i18n Parity Audit**:
   - **0 test updates required.** None of the 8 new or 17 modified upstream test files assert platform counts or enumerate concrete platforms.
   - All existing platform-count/enumeration tests already patched by Mistral (`platforms_test.go`, `error_passthrough_rule_test.go`, `api_contract_test.go`, `channel_service_test.go`, `composite_platform_test.go`, `ollama_cloud_scheduling_test.go` `[30->32]`, `platform_list_test.go`, `settings.authSourceDefaults.spec.ts`, `CreateAccountModal.spec.ts`, `credentialsBuilder.platformCatalog.spec.ts`, `UserPlatformQuotaModal.spec.ts`, `platforms.spec.ts`) remain unchanged in `v0.2.29` (except `CreateAccountModal.spec.ts`, which appended OpenAI service-tier tests at EOF `:1370`, leaving Mistral's hunk at `:824` at offset `0`).
   - `localeKeyCompleteness.spec.ts`: Upstream added identical keys to `en/admin/accounts.ts:681,1120` and `zh/admin/accounts.ts:810,1233`; Mistral's symmetric `mistral.*` block at `:7-12` stays at offset `0` and preserves EN/ZH key parity.

### Category D — Verified Safe Upstream Changes

| Audited Subsystem | Key `v0.2.29` Changes Checked (`file:line`) | Why Safe for Mistral |
|---|---|---|
| **Pricing, Billing & Model Detection** | `billing_service.go:647,1514,1749,2310,2340,2352`; `pricing_service.go:1711-1716`; `model_prices_and_context_window.json:119-169`; `upstream_models.go:1605-1607,1729`; `service_tier_billing.go:71` | Only adds `gpt-6.3-astra` (copy of `gpt-6.2-astra`) and `"persistent"` reasoning level. Mistral's `getFallbackPricing` hook (`billing_service.go:1235`) still precedes Ollama Cloud's `mistral-large-3` rule (`:1461`), and `isMistralModel` still rejects `:`-tagged Ollama models (`composite_pool_audit_r6_test.go:158`). `mistralCoerceEffort` (`mistral.go:140`) ignores unranked levels like `"persistent"`. `ResolveOpenAIServiceTierBilling` calls `account.IgnoresOpenAIDefaultServiceTierDowngrade()` -> `false` for `PlatformMistral`. |
| **Composite Pools, Scheduler & Rate-Limiting** | `model_rate_limit.go:175-182`; `openai_gateway_scheduling.go:627-658`; `scheduler_cache.go:1752-1753`; `openai_quota_auto_reset*.go`; `handler/composite_platform.go:327-335` | `model_rate_limit.go` mapped-model cooldown lookup is inside `case PlatformOpenAI:`. `openai_gateway_scheduling.go` and `openai_quota_auto_reset*` are gated by `isOpenAIAutoResetCreditAccount` (`OpenAI` OAuth non-shadow only). `scheduler_cache.go:1752` adds two OpenAI auto-reset keys in `filterSchedulerExtra` (`175` lines below Mistral's `projectMistralSchedulerMetadata` at `:1574`). `openAIWSReasoningEffortPolicyForAccount` applies composite-pool effort policy only when `account.Platform == PlatformOpenAI` (matching `applyCompositePoolReasoningEffortPolicyForSelectedAccount:317`). |
| **Account Repo & Admin Account Lifecycle** | `account_repo.go:3297-3304` (`BulkUpdate` `resetTier`); `account.go:96,1586-1620`; `admin_account.go:325,425-486,498,579,712,724,944-956,1111-1145`; `account_handler.go:1032,1648,2110`; `openai_bulk_account_settings.go`; `crs_sync_service.go` | `BulkUpdate`'s `resetTier` SQL CASE only modifies `platform = 'openai'` rows; Mistral's `wrapMistralBulkExtra` (`account_repo_mistral_quota.go:125`) wraps upstream's expression inside `_me` so upstream's CASE stays first (`TestBulkUpdateOpenAITierAddressChange` assertions and Mistral SQL cleanup both remain valid). Note: upstream's `resetTier` now coerces `NULL` extra to `{}` on `base_url`-only bulk updates for all rows; `wrapMistralBulkExtra` faithfully preserves `_me.e`. All `Validate/NormalizeOpenAIIgnoreDefaultServiceTierDowngrade*` functions return no-op when `platform != PlatformOpenAI`. `stripOpenAIAutoResetCreditManagedExtra` (`admin_account.go:945`) only deletes the 6 `auto_reset_credit_*` / `codex_auto_reset_credit_state` keys. |
| **OpenAI Gateway, HTTP/WS Bridge & Reasoning Effort** | `openai_gateway_forward.go:28-48,803-812`; `openai_gateway_chat_completions.go:356-367`; `openai_gateway_chat_completions_raw.go:116-135`; `openai_gateway_responses_chat_fallback.go:59-69,114`; `openai_gateway_messages_chat_fallback.go:76`; `openai_gateway_passthrough.go:262,457,484`; `openai_gateway_request_body.go:1809,2782,3321-3345`; `openai_gateway_usage.go:688`; `openai_reasoning_effort_policy.go`; `openai_ws_forwarder_ingress.go:431`; `openai_ws_v2_passthrough_adapter.go:761,1127`; `openai_compact_fallback.go:265`; `apicompat/anthropic_to_responses.go:85,529` | Mistral `/v1/chat/completions` returns early in `ForwardAsChatCompletions` (`:99`); `/v1/responses` and `/v1/messages` use CC fallback + `sendMistralCCUpstreamRequest`; WS forces `forceHTTPBridge = true` (`openai_ws_forwarder_ingress.go:119`). `normalizeGPT63ResponsesRequest` (`forward.go:28`) and `enforceOpenAIGPT63PersistentCeilingFromContext` (`policy.go:722`) check `account.Platform == PlatformOpenAI`. `enforceOpenAIWSGPT63PersistentCeiling` (`ws_ingress.go:431`) checks `openai.GPT63ModelID(upstreamModel) != ""` (no-op for all Mistral models). `openai_gateway_passthrough.go` is unreachable for Mistral (`account.IsOpenAIPassthroughEnabled()` requires `a.IsOpenAI()` at `account.go:2361`). `normalizeOpenAIReasoningEffortForModel` (`request_body.go:3321`) now preserves `"max"` for non-legacy models (including Mistral) instead of folding to `"xhigh"`, aligning usage-log effort with `mistralEffortOrder` (`mistral.go:135`) and `mistral_acp.go:235`. |
| **Frontend Modals, Keys, Whitelist, i18n, Types** | `CreateAccountModal.vue:3637,5030,6128`; `EditAccountModal.vue:2610,4325,5259,6508,6713-6725`; `BulkEditAccountModal.vue:241,2092`; `UseKeyModal.vue:1495`; `useModelWhitelist.ts:15,364`; `types/index.ts:1312-1313`; `en/zh/admin/accounts.ts` | New service-tier toggle is strictly gated to `platform === 'openai' && type === 'apikey'` / `allOpenAIAPIKey`; `CreateAccountModal.vue:6095` `buildOpenAIExtra` returns early when `form.platform !== 'openai'`. `EditAccountModal.vue:6713-6725` strips `auto_reset_credit_*` keys from `updatePayload.extra` after Mistral's `applyMistralExtra` (`:6697`); since `applyMistralExtra` returns a fresh shallow copy (`mistralAccount.ts:13`), `props.account.extra` is not mutated and Mistral keys are untouched. `UseKeyModal.vue` and `useModelWhitelist.ts` only add `gpt-6.3-astra` to OpenAI lists. |
| **Docs & Partner Assets** | `README*.md`, `assets/partners/logos/*` | Removed 2 sponsor entries/logos; zero interaction with plugin. |

---

## 4. Caveats / Verification Boundaries

1. **Compile & Test Execution Boundary**: Live `go test`, `vue-tsc`, and `vitest` were **not** executed against `/tmp/v0229-audit-dryrun` because the local Go installation is `go1.27.4` (`go1.27.5` is not cached in `GOMODCACHE`, and `v0.2.29` `backend/go.mod` requires `go 1.27.5`) and the pristine upstream copy has no `frontend/node_modules`. All structural, symbol-level, SQL, and call-graph findings above are verified from full source/diff inspection and `git apply --check --binary` dry-runs; running `scripts/build.py` (with Go `1.27.5` and `pnpm install`) after applying the Category C (and optional B1) updates remains the required final verification gate.
2. **Sibling Plugins Not Yet Rebased**: `gemini-decisions` and `sub2api-quota-extension` currently fail `git apply` on pristine `v0.2.29` independently of Mistral (`gemini-decisions` already failed on `v0.2.28`; `sub2api-quota-extension` already failed on `v0.2.28` plus `EditAccountModal.vue:6485` on `v0.2.29`). Their coexistence on `v0.2.29` was verified statically via exact `d >= 4` line-spacing on all shared hunks; live combined `git apply` was verified for `codex-candy-eval` and `gemini-signature-rectifier` in both apply orders.
3. **Workspace Hygiene**: `/tmp/v0229-audit-dryrun` and temporary grep files were removed via `/usr/bin/trash`. No repository files outside this research report were modified.
