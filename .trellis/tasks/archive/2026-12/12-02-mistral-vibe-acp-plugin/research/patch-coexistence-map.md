# Research: Verified `v0.2.27` Patch Coexistence & Complete File Inventory for `plugins/sub2api-mistral-provider`

- **Baseline**: `Wei-Shaw/sub2api v0.2.27` (`4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`)
- **Date**: 2026-12-03
- **Verification**: Cross-checked by dual read-only audits (`Codex gpt-6.1-sol ultra` + `omp GLM-5.4 max`) against all 106 unique existing patch paths (194 text hunks) using full pristine `v0.2.27` old-side context rather than raw patch-header numbers, plus sequential `git apply --binary` testing in lexical plugin order (`codex-candy-eval` `0001..0007` → `gemini-decisions` → `gemini-signature-rectifier` → `sub2api-mistral-provider` → `sub2api-quota-extension`).

---

## 1. Build Order & Strict `git apply --binary` Rules

1. **Unmodified Build Pipeline**: `scripts/build.py:74-81` applies sorted `patches/*.patch` sequentially via `git apply --binary` (3-line context, zero auto-merge, `.trellis/spec/backend/minimal-linux-delivery.md:66-70`). Stage 0 is excluded; `scripts/build.py`, `tests/test_build.py`, existing submodules, `.trellis/spec/*`, and `README.md` remain untouched.
2. **Submodule Registration Rule**: Do not write a relative `url = ./plugins/sub2api-mistral-provider` into `.gitmodules` (which breaks `git submodule update --init --recursive` against `https://github.com/Nanboom233/Sub2API-Plugins.git`). Register `.gitmodules` with the real remote URL only after user-approved repository creation (`.trellis/spec/guides/index.md:27`).
3. **Fresh `v0.2.27` Responsibility-Scoped Patch Set (`0001`..`0006`)**: Generate `patches/0001-platform-catalog.patch` .. `patches/0006-admin-ui.patch` directly from a clean `v0.2.27` checkout (6 file-disjoint patches covering all 69 touched paths; never reuse earlier `v0.2.26` scratch previews) and verify both standalone apply and full 5-plugin sequential `git apply --binary`.

---

## 2. Contested Upstream Files Kept Completely Untouched (`0` Edits)

Because Browser Sign-In is excluded and Mistral reuses `CNProviderQuotaService`, `CNProviderQuotaCell.vue`, `SensitiveCredentialKeys`, and `CloseOpenAIWSPool()`, all of the following contested upstream files require **zero edits**:

- `backend/internal/server/routes/admin.go`
- `backend/internal/server/routes/gateway.go`
- `backend/internal/service/account_credentials_redact.go`
- `backend/internal/service/account_usage_service.go`
- `backend/internal/service/openai_gateway_passthrough.go`
- `backend/internal/service/wire.go` & `backend/cmd/server/wire_gen.go`
- `frontend/src/api/admin/accounts.ts`
- `frontend/src/views/admin/AccountsView.vue`
- `frontend/src/utils/accountUsageRefresh.ts`
- `backend/internal/service/gateway_tool_rewrite.go`

> Note: `backend/internal/service/account.go` carries the generic `APIProtocolAnthropic` capability check (`a.providerSupportsProtocol(APIProtocolAnthropic)`), and `frontend/src/components/account/AccountUsageCell.vue` carries a conflict-free 1-line relay-fallback guard at `L879` (`return props.account.platform !== 'mistral' || cnQuotaCellVisibleFn(props.account)`).

---

## 3. Shared Upstream Files Touched by Existing Plugins (Pristine `v0.2.27` Coordinates, All `d >= 4`)

> "After N" denotes insertion after pristine `v0.2.27` baseline line `N`.

| Shared Upstream File | Existing Plugin Changes on Pristine `v0.2.27` | Required `sub2api-mistral-provider` Placement (`d >= 4`) |
| --- | --- | --- |
| `backend/internal/service/admin_account.go` | `codex 0007` inserts after `717`. `quota` inserts/replaces at `166`, `509`, `623`, `625`, `740`, `763`, `919`, `984`, `1005`, `1014`, `1185+`, `1266+`, `1283+`. | 1. Insert Mistral managed keys in `duplicateAccountDiscardedExtraKeys` after `118` (`d >= 40`).<br>2. Insert Mistral managed keys in `UpdateAccount` slice after `728` (`d >= 11` from both `717` and `740`).<br>3. Place `stripMistralManagedExtra` / `validateMistralPolicy` helpers after `1721` (`d > 400`, never near `166`). |
| `backend/internal/repository/account_repo.go` | `quota` touches `69–73`, `560`, `682`, `713`, `730`, `738`, `2917`, `3164`, `3299–3304`, `3373`, `3443`, `4182`. | Extend `lockAndMergeAccountProbeExtra` with `lockedMistralAccountState` + `mergeMistralManagedExtra`, add `UpdateMistralQuotaSnapshot`, and clear stale holds on `BulkUpdate`. Leave `schedulerNeutralExtraKeys` untouched. |
| `backend/internal/repository/scheduler_cache.go` | `quota` inserts after `1744` (`GrokMediaEligibleExtraKey` is at `1742`, not old header `1589`). | 1. Add `"account_mode"` in `filterSchedulerCredentials` (`1642–1651`, no nearby hunk).<br>2. Add `"allow_api_fallback"` in `filterSchedulerExtra` after `1738` (`d = 6` above `1744`). |
| `backend/internal/service/account_service.go` | `quota` inserts after `144`. | Avoid `140–150` completely (only touch outside `140–150` if a narrow repository interface method is needed). |
| `backend/internal/service/account_test_service.go` | `quota` replaces `284–293`. | At `392+` (`d > 90`), route `vibe_acp` connection tests via `s.openAIGatewayService` (never bypassing ACP) and share Mistral payload/response normalization on direct-lane tests. |
| `backend/internal/service/billing_service.go` | `gemini-decisions` inserts after `792` and `1154`. | Add official-only 2026-12 Mistral fallback tariffs after `810` (`d >= 15`) and matcher after `1165` (`d = 11`). |
| `backend/internal/service/upstream_billing_probe.go` | `quota` replaces `402`, `508` and inserts after `835`, `857`, `887`. | Add `"mistral.ai"` in `upstreamBillingProbeOfficialAPIDomains` at `1135–1150` (`d > 240`). |
| `frontend/src/components/account/CreateAccountModal.vue` | `quota` inserts after `3289`, `4223`, `4316`, `5749`, `5976`, `5977`. | 1. Mount `<MistralAccountFields>` after `3275` (`d = 14`).<br>2. Import after `4231` (`d = 8`).<br>3. Reset in `resetForm` **after `5753`** (`@@ -5751,6 +5766,7 @@`, `d = 4` — verified clean in sequential 5-plugin `git apply`).<br>4. Merge `allow_api_fallback` inside `submitCreateAccount` below `5985`. |
| `frontend/src/components/account/EditAccountModal.vue` | `quota` inserts after `1949`, `3443`, `4128`, `4694`, `6478`, `6510`. | 1. Mount `<MistralAccountFields>` after `1943` (`d = 6`).<br>2. Import after `3449` (`d = 6`).<br>3. Place state/sync/submit outside all 6 quota hunks and avoid occupied `<script setup>` tail (`6510`). |
| `frontend/src/types/index.ts` | `quota` inserts after `1524`. | Add `'mistral'` to `KnownAccountPlatform` near `950` (`d > 570`). |
| `frontend/src/i18n/locales/en/admin/accounts.ts` | `quota` inserts after `5` and `1748`. | Insert Mistral keys after `9` (`d >= 4`) and below `geminiProDaily` (`d >= 4`). |
| `frontend/src/i18n/locales/zh/admin/accounts.ts` | `quota` inserts after `5` and `525`. | Mirror exact `en` structure after `9` (`d >= 4`), keeping 1:1 locale parity. |

---

## 4. Non-Colliding Existing Upstream Files in Implementation Inventory

| Area | Upstream Paths (Zero Existing Plugin Hunks at Target Sites) |
| --- | --- |
| Platform & Catalog | `backend/internal/domain/{constants,platforms,platforms_test}.go`, `backend/internal/service/{domain_constants,provider_profile,composite_platform,upstream_models,platform_list_test}.go`, `backend/internal/handler/admin/account_handler.go` |
| Gateway & Tool Rewrite | `backend/internal/service/openai_gateway_cc_pipeline.go` (`sendCCUpstreamRequest` request sanitizer + tail `resp.Body` normalizing `io.ReadCloser`), `backend/internal/service/openai_gateway_forward.go` (`previous_response_id` check before Chat bridge), `backend/internal/service/openai_gateway_service.go` (`CloseOpenAIWSPool` shutdown; `gateway_tool_rewrite.go` and `openai_gateway_passthrough.go` untouched) |
| Wallets & Quota | `backend/internal/service/{model_rate_limit,ratelimit_service,cn_provider_quota_service}.go` |
| Frontend Catalog & Quota | `frontend/src/constants/platformCatalog.builtin.json`, `frontend/src/api/admin/cnProviders.ts`, `frontend/src/composables/useModelWhitelist.ts`, `frontend/src/components/common/{ModelIcon,PlatformIcon}.vue`, `frontend/src/utils/{platformColors,keyGroupProviders}.ts`, `frontend/src/components/keys/UseKeyModal.vue`, `frontend/src/components/account/{credentialsBuilder.ts,CNProviderQuotaCell.vue}` |

---

## 5. Complete List of 11 Cohesive New Production Files (`patches/0001..0006`)

1. `backend/internal/pkg/mistralacp/provisioner.go`
2. `backend/internal/pkg/mistralacp/runtime.go`
3. `backend/internal/pkg/mistralacp/egress.go`
4. `backend/internal/pkg/mistralacp/mcp_bridge.go`
5. `backend/internal/pkg/mistralacp/proc_unix.go`
6. `backend/internal/pkg/mistralacp/proc_windows.go`
7. `backend/internal/service/mistral.go`
8. `backend/internal/service/mistral_http.go`
9. `backend/internal/service/mistral_acp.go`
10. `backend/internal/service/mistral_usage.go`
11. `frontend/src/components/account/MistralAccountFields.vue`
