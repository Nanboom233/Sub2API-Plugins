# 05 · Deep check: screenshot identification, standalone vs combined behavior, and Mistral host/snapshot facts

Citation conventions match file 01. Both trees are at upstream `v0.2.32` (`998890b2d8841464191cea06a297b27d39adb2f6`):
- `A:` = `/tmp/sub2api-research-1231/source` (combined build, all 5 plugins / 16 patches).
- `S:` = `/tmp/sub2api-research-1231/standalone` (Mistral-only standalone build, 6 patches).

## 1. Reference screenshot identification

Reference image (`502x86`): four dark rounded pills (`949 req`, `122.2M`, `A $45.07`, `U $45.07`) with a dark-green (`emerald`) rounded label badge clipped at the bottom-left edge.

- Identical four-pill markup and Tailwind classes exist in `AccountUsageCell.vue`'s native `todayStats` row (`A:frontend/src/components/account/AccountUsageCell.vue:724-747`) and `UsageProgressBar.vue`'s `windowStats` row (`A:frontend/src/components/account/UsageProgressBar.vue:4-34`).
- `UsageProgressBar.vue:149-158` maps `color="emerald"` to `bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300`, matching the dark-green badge directly below `949 req` (e.g. `7d` bar or Mistral `api` tier whose `WINDOW_META.api.color` is `emerald` at `A:MistralQuotaCell.vue:49`).
- `Est. total` (`UsageProgressBar.vue:26-32`, computed by `estimateWindowTotalCost` at `A:AccountUsageCell.vue:1016-1037`) is opt-in, absent from the 4-pill reference screenshot, and mathematically invalid to pair with daily `todayStats` vs budget-cycle `used_percent`.
- Result: reusing `AccountUsageCell.vue`'s native `todayStats` row (`A:724-747`) and formatters (`A:1913-1931`) reproduces the four pills and `usage.accountBilled` / `usage.userBilled` tooltips with zero new components or formatters.

## 2. Primary source anchor map (`A:` combined vs `S:` standalone)

- **`MistralQuotaCell.vue` (`A:frontend/src/components/account/MistralQuotaCell.vue`, 172 lines, `P:0006-admin-ui.patch:792`)**:
  - Template (`:1-28`): renders `data-test="mistral-quota"`, `UsageProgressBar` per tier (`vibe` indigo, `api` emerald, `:3-13`), probe button (`data-test="mistral-quota-probe"`, `:14-23`), manual error line (`:24-26`), and `v-else` `-` (`:28`).
  - Props (`:60`): `{ account: Account }` only.
  - Tiers (`:47-50,74-83`): filters out `initial_budget === 0` or non-finite `used_percent`; `probeTiers` overrides `snapshotTiers`.
  - Async/cancellation (`:67,103-171`): monotonic `generation` counter, module-level `autoProbeUntil` debounce/auth-backoff map (`:30-37`), `watch(..., { immediate: true, flush: 'sync' })` (`:140-167`), and `onBeforeUnmount(() => generation++)` (`:169-171`).
- **`AccountUsageCell.vue` key regions**:
  - Root & spacing: `S:1-2` (`v-if="showUsageWindows"`) vs `A:1-6` (single wrapper with `showUsageWindows && showCommonKeySection ? 'space-y-1.5' : ''`).
  - CN multi-protocol branch: `S:524-560` / `A:528-565` (old Mistral mount was `S:548` / `A:553`).
  - Native API-key common section: `S:703-786` (`<div ref="rootRef" v-else>` -> `<div v-else class="space-y-1">`) vs `A:707-807` (`<div v-if="showCommonKeySection" class="space-y-1">`). Contains `OllamaCloudUsageCell` (`A:712`), `OpenCodeGoUsageCell` (`A:720`), `todayStats` pills (`A:724-747`), `todayStatsLoading` skeleton (`A:748-756`), native `1d`/`7d`/`total` quota bars (`A:758-778`), `quota_script`/`UpstreamQuotaUsage` blocks (`A:780-802`), and outer empty guard `-` (`S:781` / `A:804`).
  - Props & state (`A:841-918`): `todayStats`, `todayStatsLoading`, `usesQuotaScript` (`A:883`), `hasUpstreamUsage` (`A:886-891`).
  - `showUsageWindows` (`S:883-897` / `A:921-935`): checks `gemini`, then `ollama_cloud && apikey` (`return false`), then `isMultiProtocolApiKeyPlatform` (`return true`), then `oauth`/`setup-token`.
  - `shouldFetchUsage` (`A:937-963`): checks `usesQuotaScript`, then `apikey && base_url && !isMultiProtocolApiKeyPlatform`, then named platforms (`anthropic`, `gemini`, `antigravity`, `grok`, `openai`), else `false`.
  - Common-section gates (`A:1864-1879`): `hasApiKeyQuota`, `hasScriptOrLocalVisible = Boolean(todayStats) || todayStatsLoading || hasApiKeyQuota || (usesQuotaScript && (hasUpstreamUsage || loading))`, `showCommonKeySection = !showUsageWindows || (usesQuotaScript && hasScriptOrLocalVisible)`.
  - Today-stats formatters (`A:1913-1931`): `formatKeyRequests`, `formatKeyTokens`, `formatKeyCost`, `formatKeyUserCost`.

## 3. Standalone vs combined behavior & `quota_script` deduplication

- **Standalone (`S:`)**: `showCommonKeySection` and `usesQuotaScript` do not exist (`grep -c` = 0). Routing Mistral to `showUsageWindows = false` sends Mistral directly to `<div ref="rootRef" v-else>` -> `<div v-else class="space-y-1">`, giving native `todayStats` pills + skeleton automatically.
- **Combined (`A:`)**: `AccountUsageCell` renders the `showUsageWindows` branches and `<div v-if="showCommonKeySection">` as siblings (`A:1-6,707`).
  - Prior to this change (`showUsageWindows = true` for Mistral), a Mistral account with `extra.quota_script` opened `showCommonKeySection` (`hasScriptOrLocalVisible` is true via `AccountsView`'s non-null `todayStats`), rendering BOTH the CN branch (`A:553`) and `showCommonKeySection` (`A:724-747`).
  - Under the selected design (`showUsageWindows = false` and old `S:548` mount removed), `A:528` (`showUsageWindows && isMultiProtocolApiKeyPlatform`) never matches Mistral, so `showCommonKeySection` (`A:707`) is the sole owner of `todayStats` whether or not `quota_script` is present — complying with `.trellis/spec/plugins/quota-extension.md` ("showing local account statistics once").

## 4. Mistral modes, official host gate, snapshot fields, and batch stats

- **Official host gate (`A:frontend/src/components/account/credentialsBuilder.ts:697-718`)**: `cnQuotaCellVisible` routes `mistral` to `officialAccountAPISupported`, requiring `type === 'apikey'`, `https:`, and host matching catalog default `api.mistral.ai`. All three modes (`vibe_http`, `payg`, `vibe_acp`) share `https://api.mistral.ai/v1` (`A:frontend/src/constants/platformCatalog.builtin.json:317-324`), matching backend `mistralParseOfficialAccount` (`A:backend/internal/service/mistral_usage.go:44-57`). Custom relay hosts yield `cnQuotaCellVisible = false`.
- **Snapshot payload (`A:backend/internal/service/mistral_usage.go:42,234-239,311-340`)**: `budgetDetail` contains only `usage_percentage`, `initial_budget`, `reset_at`, `payg_enabled`. No currency, spent amount, cycle start, or period length exists. Tiers with `initial_budget == 0` (PAYG wallets) are omitted in both backend (`:338-340`) and frontend (`MistralQuotaCell.vue:74-80`), confirming the stats row must live at the account level outside the tier list.
- **Batch stats & loading states (`A:frontend/src/views/admin/AccountsView.vue:803-822,954-996`)**: `accountSupportsBatchUsage` returns `false` for plain Mistral accounts (gates `/usage` batch only), whereas `refreshTodayStatsBatch` unconditionally fetches all visible account IDs and populates omitted IDs via `buildDefaultTodayStats()` (`{ requests: 0, tokens: 0, cost: 0, standard_cost: 0, user_cost: 0 }`). On fetch error (`:987`), `AccountsView` retains the prior stats map (leaving it empty on first-load failure).

## 5. Layout order and confirmed design invariants

- Across every upstream platform (`anthropic`, `openai`, `gemini` Vertex, `grok`, and common API-key accounts), stats pills always render **above** progress bars (`A:AccountUsageCell.vue:48-67,150-168,615-668,724-778`).
- `MistralQuotaCell` renders `vibe` (`indigo`) before `api` (`emerald`), 0 tiers as Probe-button-only, and manual errors truncated at 80 chars with full `:title` (`MistralQuotaCell.vue:1-28,47-50,126-132`).
- Confirmed invariants:
  1. Reuse `AccountUsageCell.vue`'s native `todayStats` row, skeleton, and formatters (zero new components/formatters).
  2. Keep `Est. total` out of scope.
  3. Keep `showCommonKeySection` as sole stats owner (zero `quota_script` duplicate).
  4. Never derive dollar figures from `initial_budget`.
  5. Keep `todayStats` independent of `tiers.length` so PAYG (`initial_budget == 0`) and relay accounts remain covered.
  6. Keep native zero-row display (`0 req`, `0`, `A $0.00`, `U $0.00`) once `todayStats` loads.
