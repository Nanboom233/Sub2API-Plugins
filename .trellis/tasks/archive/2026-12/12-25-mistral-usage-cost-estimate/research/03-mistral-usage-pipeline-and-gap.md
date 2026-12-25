# 03 · Mistral usage display, pricing pipeline, and the exact gap

Citation conventions are identical to file 01 (`A:` applied tree, `U:` upstream, `P:` patch text).

## 1. How Mistral is registered

| Fact | Evidence |
| --- | --- |
| Platform id `mistral` | `A:backend/internal/domain/constants.go:43`; `A:backend/internal/service/domain_constants.go:57` |
| Platform spec (display name, OpenAI gateway, LiteLLM provider `mistral`) | `A:backend/internal/domain/platforms.go:53` (added by `P:sub2api-mistral-provider/patches/0001-platform-catalog.patch`) |
| Multi-protocol provider profile (3 modes: `vibe_http`, `vibe_acp`, `payg`) | `A:backend/internal/service/provider_profile.go:94-104` (added by `P:...0001-platform-catalog.patch:791`) |
| Frontend catalog mirror | `A:frontend/src/constants/platformCatalog.builtin.json:311-326` (`multi_protocol` at `:317-325`) |
| Account type restricted to API key | `A:backend/internal/service/mistral.go:161-164`; create/update validation `A:backend/internal/service/admin_account.go:534-539`, `:1101-1105` |
| Base URL | `A:backend/internal/service/mistral.go:26` (`https://api.mistral.ai/v1`) |

Because the backend profile exists, the frontend sees `multi_protocol` in the catalog and `isMultiProtocolApiKeyPlatform('mistral')` is true (`A:frontend/src/components/account/credentialsBuilder.ts:364-366`, `A:frontend/src/constants/platformCatalog.ts:114-116`). That single fact drives the current display gap.

## 2. Current Mistral usage display

### 2.1 Frontend

`AccountUsageCell.vue` gets exactly two Mistral lines from the plugin:

```text
P:sub2api-mistral-provider/patches/0006-admin-ui.patch:123
+      <MistralQuotaCell v-else-if="account.platform === 'mistral' && cnQuotaCellVisible" :account="account" />
P:sub2api-mistral-provider/patches/0006-admin-ui.patch:131
+import MistralQuotaCell from './MistralQuotaCell.vue'
```

Applied positions:

- Multi-protocol branch: `A:frontend/src/components/account/AccountUsageCell.vue:528-565`.
- Mistral child cell: `A:...:553`.
- Fallback placeholder for non-official Mistral base URLs: `A:...:554-564` (shows `-` with `admin.accounts.cnProviders.noBalanceEndpoint` plus invisible CN cells).

`MistralQuotaCell.vue` (new file, `P:...0006-admin-ui.patch:792`):

- Template `A:frontend/src/components/account/MistralQuotaCell.vue:1-27`: `UsageProgressBar` per tier (`:5-12`), a probe button (`:13-23`), an error line (`:24-26`), else `-` (`:27`).
- Only quota dimensions exist: `WINDOW_META` = `{ vibe: ..., api: ... }` (`A:...:38-41`).
- Visibility re-checks the same gate: `A:...:47` (`cnQuotaCellVisible`).
- Tiers come from `account.extra.mistral_usage_snapshot` (`A:...:44-52`) or from a probe response (`A:...:100-120`), and require `initial_budget !== 0` plus a finite `used_percent` (`A:...:61-69`).
- No `windowStats` prop is passed to `UsageProgressBar` (`A:...:5-12`), so even the native bar-level pills never appear here.
- The cell never receives `todayStats`: `MistralQuotaCell` props are only `{ account }` (`A:...:42`); `AccountUsageCell` declares `todayStats` at `A:frontend/src/components/account/AccountUsageCell.vue:844`.

Gate for the child cell: `cnQuotaCellVisible` returns `officialAccountAPISupported(account, mode)` for Mistral (`A:frontend/src/components/account/credentialsBuilder.ts:708-714`), which requires `type === 'apikey'` (`:698`), HTTPS, and host equal to the catalog default host (`:697-706`). Relay accounts therefore show the placeholder instead of the cell.

### 2.2 Backend usage endpoint (`/admin/accounts/:id/usage`)

- Dispatch: `A:backend/internal/service/account_usage_service.go:411-447`.
- API-key accounts with a `base_url` take the upstream-billing branch (`:423-425`); only gemini/antigravity/grok additionally call the native path (`:427-433`); otherwise an empty `UsageInfo` is used (`:434-436`).
- Official hosts short-circuit before probing (`:441-444`). `api.mistral.ai` is in the official-domain list, added by the Mistral patch: `A:backend/internal/service/upstream_billing_probe.go:1145` (`"mistral.ai",`), see `P:...0001-platform-catalog.patch:821`.
- Result for an official Mistral account: an empty `UsageInfo`; no `five_hour`/`seven_day`/`window_stats` and no error. This is why `hasUpstreamUsage` stays false for Mistral (`A:frontend/src/components/account/AccountUsageCell.vue:886-891`).
- Relay (non-official) Mistral accounts go through `fillUpstreamAPIKeyUsage` (`A:...:445`), which is unrelated to the cost pills.

This endpoint is **not** the source of the pills; the pills come from `today-stats` (see file 02 §3). Mistral therefore has no backend usage-query gap for this feature.

### 2.3 Quota snapshot (what Mistral does display and persist)

- Snapshot key: `mistral_usage_snapshot` in `accounts.extra` (`A:backend/internal/service/mistral.go:30`).
- Written by the billing probe with a compare-and-swap on connection identity: `A:backend/internal/service/mistral_usage.go:294-377` (field set at `:319`, `updated_at` at `A:backend/internal/repository/account_repo_mistral_quota.go:237`).
- Tiers are appended only when `initial_budget > 0`: `A:backend/internal/service/mistral_usage.go:338-340`. `used_percent` comes from Mistral `usage_percentage`, `reset_at` from the provider billing payload (`:307-316`).
- `reset_at` is a **budget cycle** reset, not a 5h/7d rolling window. No window duration, window start, requests, tokens, or cost is stored in the snapshot.
- The same snapshot drives scheduler lane gating: `A:backend/internal/service/mistral.go:190-264`; scheduler projection at `A:backend/internal/repository/account_repo_mistral_quota.go:57-67`.
- Reset clears the snapshot: `A:backend/internal/service/mistral_usage.go:380-390`.

Consequence: the snapshot alone cannot produce `req` / `tokens` / `A $` / `U $`; only `usage_logs` can.

## 3. Is Mistral billing already recorded accurately?

Short answer: **yes for both transport paths, with the standard upstream-usage caveat; no Mistral-specific zeroing was found.**

Evidence:

| Claim | Evidence |
| --- | --- |
| Mistral models resolve to Mistral prices before the Ollama Cloud `mistral-large-3` rule | `A:backend/internal/service/billing_service.go:1343-1347` (plugin hunk), `A:backend/internal/service/mistral.go:136-151` |
| Live LiteLLM `mistral/<model>` cards are considered "identified" pricing | `A:backend/internal/service/mistral.go:114-132`; hooks at `A:backend/internal/service/billing_service.go:1782-1790`, `:1806-1813` |
| Offline family fallback (USD/1M) | `A:backend/internal/service/mistral.go:101-112`; table applied in `:144-149` |
| Ollama Cloud colon-tagged names stay out of Mistral pricing | `A:backend/internal/service/mistral.go:77-89`; test `plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go:446-520` |
| Gateway writes per-request cost columns | `A:backend/internal/service/openai_gateway_usage.go:552-562` (`TotalCost`, `ActualCost`, component costs) |
| Account-billed multiplier snapshot | `A:...:570` |
| `account_stats_cost` (account-pricing channel cost) is precomputed | `A:...:616-623` |
| Both HTTP and ACP lanes reach this recorder | HTTP lane dispatch `A:backend/internal/service/openai_gateway_forward.go:27-35`, `A:backend/internal/service/openai_gateway_chat_completions.go:99-104`, `A:backend/internal/service/openai_gateway_messages.go:36-41`; ACP usage folded into the result `A:backend/internal/service/mistral_acp.go:1278-1305` (`out.Usage` at `:1296-1298`); handler records `A:backend/internal/handler/openai_gateway_handler.go:1080-1130` and `:1800-1825` |
| No platform-specific suppression | `grep -rn 'PlatformMistral'` across `account_usage_service.go`, `usage_log_repo_stats.go`, `usage_log.go`, `usage_billing*.go`, `gateway_usage_billing.go` returns no match (only `account_handler.go:2985`, model discovery) |

Caveats that can make a Mistral row cost zero without being a bug in the display work:

1. ACP turns without reported usage never set `out.Usage` (`A:backend/internal/service/mistral_acp.go:1296`), so the recorded log has zero tokens and zero cost. `measured()` additionally requires a positive token bucket (`A:backend/internal/service/mistral_acp_runtime.go:198-200`).
2. `account_stats_cost` is only computed when the API key has a group (`A:backend/internal/service/openai_gateway_usage.go:617`). Without it, the today-stats SQL falls back to `total_cost * account_rate_multiplier` (`A:backend/internal/repository/usage_log_repo_stats.go:283`), which still yields a non-zero `A $`.
3. Unpriced models raise `ErrModelPricingUnavailable` (test asserts the error for colon-tagged third-party names, `plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go:516-520`); a request that cannot be priced is not silently billed at zero by design.

## 4. Exact root cause of "no native price badges for Mistral"

The gap is **frontend layout/gating only**. It has three layers:

1. **Upstream root split.** `AccountUsageCell` renders `showUsageWindows` accounts in the first root (`U:frontend/src/components/account/AccountUsageCell.vue:2`) and the today-stats pills only in the second root for non-usage-window accounts (`U:...:701-706`, pills `:722-745`).
2. **Multi-protocol branch.** Any platform with a `multi_protocol` profile returns `true` from `showUsageWindows` (`A:frontend/src/components/account/AccountUsageCell.vue:931-933`); its `v-else-if` branch renders quota cells and no stats (`A:...:528-565`). The applied quota-extension refactor gates the pills behind `showCommonKeySection` (`A:...:1877-1879`, section at `:707`), which is false for Mistral without a quota script.
3. **Plugin registration.** Mistral was registered exactly as a multi-protocol provider (`A:backend/internal/service/provider_profile.go:94-104`, `A:frontend/src/constants/platformCatalog.builtin.json:317-325`), so it inherits the CN-provider presentation.

Same-gap precedent (not Mistral-specific): kimi/zhipu/deepseek/minimax/opencode_go/command_code/cline/ollama_cloud all reach the same branch and show no pills (`A:frontend/src/components/account/AccountUsageCell.vue:528-565`; CN child cells have no stats row: `A:frontend/src/components/account/CNProviderQuotaCell.vue:1-27`).

Data availability is **not** the blocker:

- The batch endpoint is platform-agnostic (`A:backend/internal/service/account_usage_service.go:1618-1635`, `A:backend/internal/repository/usage_log_repo_stats.go:276-306`).
- The view already passes `todayStats` into every usage cell (`A:frontend/src/views/admin/AccountsView.vue:328-340`), and the fetch loop covers all listed accounts (`A:...:954-1005`).
- The Mistral component simply never receives or renders it (`A:frontend/src/components/account/MistralQuotaCell.vue:42`; `A:frontend/src/components/account/AccountUsageCell.vue:553`).

## 5. Sibling-plugin interaction in combined builds

### 5.1 Files patched by more than one plugin

Intersections computed from every patch's `+++ b/` headers (method: parse each `plugins/*/patches/*.patch`):

| File | Patches (header line inside the patch) |
| --- | --- |
| `backend/internal/repository/account_repo.go` | `P:sub2api-mistral-provider/patches/0005-quota-account-policy.patch:152`; `P:sub2api-quota-extension/patches/quota-extension.patch:181` |
| `backend/internal/repository/proxy_repo.go` | `P:...0005-quota-account-policy.patch:506`; `P:...quota-extension.patch:833` |
| `backend/internal/repository/scheduler_cache.go` | `P:...0005-quota-account-policy.patch:577`; `P:...quota-extension.patch:911` |
| `backend/internal/server/routes/admin.go` | `P:codex-candy-eval/patches/0007-sub2api-integration.patch:45`; `P:sub2api-mistral-provider/patches/0002-runtime-install.patch:1417`; `P:...quota-extension.patch:923` |
| `backend/internal/service/account.go` | `P:...0001-platform-catalog.patch:158`; `P:...quota-extension.patch:935` |
| `backend/internal/service/account_test_service.go` | `P:...0004-gateway-forwarding.patch:14`; `P:...quota-extension.patch:1425` |
| `backend/internal/service/admin_account.go` | `P:codex-candy-eval/...0007-sub2api-integration.patch:84`; `P:...0005-quota-account-policy.patch:591`; `P:...quota-extension.patch:1971` |
| `backend/internal/service/billing_service.go` | `P:gemini-decisions/patches/gemini-decisions.patch:1054`; `P:...0001-platform-catalog.patch:172` |
| `backend/internal/service/ratelimit_service.go` | `P:gemini-decisions/...:1439`; `P:...0005-quota-account-policy.patch:1816` |
| `backend/internal/service/upstream_billing_probe.go` | `P:...0001-platform-catalog.patch:813`; `P:...quota-extension.patch:2162` |
| `frontend/src/components/account/AccountUsageCell.vue` | `P:...0006-admin-ui.patch:115`; `P:...quota-extension.patch:2267` |
| `frontend/src/components/account/CreateAccountModal.vue` | `P:...0006-admin-ui.patch:135`; `P:...quota-extension.patch:2808` |
| `frontend/src/components/account/EditAccountModal.vue` | `P:...0006-admin-ui.patch:340`; `P:...quota-extension.patch:2876` |
| `frontend/src/i18n/locales/en/admin/accounts.ts` | `P:...0006-admin-ui.patch:1505`; `P:...quota-extension.patch:3272` |
| `frontend/src/i18n/locales/zh/admin/accounts.ts` | `P:...0006-admin-ui.patch:1576`; `P:...quota-extension.patch:3296` |
| `frontend/src/types/index.ts` | `P:...0006-admin-ui.patch:1647`; `P:...quota-extension.patch:3320` |

### 5.2 Ordering and semantic constraints

- Default order (sorted by plugin path) = codex-candy-eval → gemini-decisions → gemini-signature-rectifier → sub2api-mistral-provider → sub2api-quota-extension (`scripts/build.py:86-87`, `scripts/build.py:70-81`).
- Reversing mistral and quota-extension yields a byte-identical applied tree (file 01 §3), so no textual ordering constraint exists for `v0.2.32`.
- Semantic constraint that does matter for this feature: the pills live inside the quota-extension-owned common section (`P:sub2api-quota-extension/patches/quota-extension.patch:2364`, `2728-2729`) while the Mistral branch is Mistral-owned (`P:sub2api-mistral-provider/patches/0006-admin-ui.patch:123`). A Mistral change must not alter the shared gating, and a quota-extension change must not move Mistral into the common section implicitly.
- `AccountUsageCell.vue` has one owner per hunk in practice: Mistral adds the child component inside the multi-protocol branch; quota-extension owns the root/class/`showCommonKeySection` structure and the `accountSupportsBatchUsage` additions (`P:...quota-extension.patch:3486`).
- i18n: both plugins add keys under `admin.accounts` but in disjoint sub-objects (Mistral block at `A:frontend/src/i18n/locales/en/admin/accounts.ts:15-39`; quota-script keys elsewhere). New Mistral strings belong under `admin.accounts.mistral` and must be mirrored in `zh` (spec: `.trellis/spec/plugins/vue-admin-ui.md`, "Keep English (en) and Chinese (zh) locale files structurally identical").
