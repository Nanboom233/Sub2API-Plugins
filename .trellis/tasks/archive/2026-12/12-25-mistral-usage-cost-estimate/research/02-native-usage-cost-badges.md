# 02 · Origin of the native `req` / `tokens` / `A $` / `U $` badges

Scope: where the four dark pills in the user screenshot come from, what they mean, and the full data flow.

## 1. Two upstream renderers produce byte-identical pill rows

Both use the same wrapper and pill classes, so the screenshot cannot distinguish them by style alone.

### 1.1 `AccountUsageCell.vue` — "today stats" pill row

Upstream `v0.2.32` markup:

- `U:frontend/src/components/account/AccountUsageCell.vue:722-745` — `<!-- Today stats row (requests, tokens, cost, user_cost) -->` inside the non-usage-window root (`U:...:701-706`).
- Applied tree (all plugins): `A:frontend/src/components/account/AccountUsageCell.vue:724-747`, inside the common key section opened at `A:...:707`.

Exact markup (applied lines 725-747):

```vue
<div v-if="todayStats" class="mb-0.5 flex items-center">
  <div class="flex items-center gap-1.5 text-[9px] text-gray-500 dark:text-gray-400">
    <span class="rounded bg-gray-100 px-1.5 py-0.5 dark:bg-gray-800">
      {{ formatKeyRequests }} req
    </span>
    <span class="rounded bg-gray-100 px-1.5 py-0.5 dark:bg-gray-800">
      {{ formatKeyTokens }}
    </span>
    <span class="rounded bg-gray-100 px-1.5 py-0.5 dark:bg-gray-800" :title="t('usage.accountBilled')">
      A ${{ formatKeyCost }}
    </span>
    <span
      v-if="todayStats.user_cost != null"
      class="rounded bg-gray-100 px-1.5 py-0.5 dark:bg-gray-800"
      :title="t('usage.userBilled')"
    >
      U ${{ formatKeyUserCost }}
    </span>
  </div>
</div>
```

- Pill surface: `rounded bg-gray-100 px-1.5 py-0.5 dark:bg-gray-800`; row text: `text-[9px] text-gray-500 dark:text-gray-400`; row spacing: `gap-1.5`, `mb-0.5`.
- In dark mode the pill background is `gray-800` on the page surface (`dark` class on the admin shell), which is the dark rounded pill in the screenshot.

### 1.2 `UsageProgressBar.vue` — "window stats" pill row

- `U:frontend/src/components/account/UsageProgressBar.vue:3-34` (identical classes), prop `windowStats` at `U:...:78`, formatters at `U:...:231-249` (`formatRequests`, `formatTokens`, `formatCost`, `formatUserCost`).
- Applied tree: row unchanged at `A:frontend/src/components/account/UsageProgressBar.vue:3-34`, prop at `A:...:107`, formatters `A:...:312-329`.
- Guard: `v-if="windowStats && (windowStats.requests > 0 || windowStats.tokens > 0)"` (`A:...:5`) — an all-zero window renders no pills, unlike the today row in 1.1 which renders zeros.
- Every quota bar that receives `:window-stats` shows its own copy of the row.

### 1.3 Other surfaces that show the same numbers, not as pills

- Gemini Vertex today stats (same four pills): `A:frontend/src/components/account/AccountUsageCell.vue:616-637`, gated by `showGeminiTodayStats` = `isGeminiVertex` (`A:...:973-975`, `A:...:916-918`).
- Antigravity OAuth: one plain text line `{{ formatKeyRequests }} req · {{ formatKeyTokens }} · A $... · U $...` at `A:...:234-238`.
- Dedicated `today_stats` column: `frontend/src/components/account/AccountTodayStatsCell.vue:18-48` (label/value rows, not pills). The column is hidden by default: `frontend/src/views/admin/AccountsView.vue:697` (`DEFAULT_HIDDEN_COLUMNS = ['today_stats', ...]`), so the usage cell is the default visible owner of these facts.

## 2. Meaning of `A $` and `U $`

`A $...` = **account-billed cost** (账号计费). `U $...` = **user/API-key billed cost** (用户扣费). Tooltips: `t('usage.accountBilled')` and `t('usage.userBilled')`.

i18n keys (already upstream, no plugin change):

| Key | en | zh | Location |
| --- | --- | --- | --- |
| `usage.accountBilled` | `Account billed` | `账号计费` | `en/dashboard.ts:358`, `zh/dashboard.ts:363` |
| `usage.userBilled` | `User billed` | `用户扣费` | `en/dashboard.ts:357`, `zh/dashboard.ts:362` |

Root namespace `usage:` starts at `en/dashboard.ts:338` and `zh/dashboard.ts:343`.

Backend `WindowStats` (`A:backend/internal/service/account_usage_service.go:157-172`):

```go
type WindowStats struct {
    Requests     int64   `json:"requests"`
    Tokens       int64   `json:"tokens"`
    Cost         float64 `json:"cost"`          // account cost: COALESCE(account_stats_cost, total_cost) * account_rate_multiplier
    StandardCost float64 `json:"standard_cost"` // SUM(total_cost), no multiplier
    UserCost     float64 `json:"user_cost"`     // SUM(actual_cost), group multiplier applied
    UpstreamErrors *int64 `json:"upstream_errors,omitempty"` // today stats only
}
```

`A $` binds to `cost`, `U $` binds to `user_cost` (`A:frontend/src/components/account/AccountUsageCell.vue:1923-1931`). `standard_cost` is not displayed by these pills.

Formatters:

- `formatKeyRequests` → `formatCompactNumber(requests, { allowBillions: false })` (`A:...:1913-1916`).
- `formatKeyTokens` → `formatCompactNumber(tokens)` (`A:...:1918-1921`); implementation `frontend/src/utils/format.ts:372-385` → `949`, `122.2M`.
- `formatKeyCost` / `formatKeyUserCost` → `toFixed(2)` (`A:...:1923-1931`) → `45.07`.

## 3. API field and end-to-end data flow

The pills are fed by the **`today_stats`** dataset, not by `window_stats`, `usage`, or `quota_usage`.

| Stage | File:line | What happens |
| --- | --- | --- |
| PostgreSQL | `usage_logs` columns `input_tokens`, `output_tokens`, `cache_creation_tokens`, `cache_read_tokens`, `total_cost`, `actual_cost`, `account_stats_cost`, `account_rate_multiplier` | Row per request; column definitions `backend/ent/schema/usage_log.go:106-126` |
| Repository | `A:backend/internal/repository/usage_log_repo_stats.go:276-306` `GetAccountTodayStats` | `COUNT(*)`, token sum, `SUM(COALESCE(account_stats_cost, total_cost) * COALESCE(account_rate_multiplier, 1)) AS cost`, `SUM(total_cost) AS standard_cost`, `SUM(actual_cost) AS user_cost`; filter `account_id = $1 AND created_at >= $2` where `$2 = timezone.Today()` |
| Repository (window variant) | `A:...:308-330` `GetAccountWindowStats` | Same aggregate from an explicit `startTime`; used for `window_stats` |
| Repository (batch) | `A:...:339-380` `GetAccountWindowStatsBatch` | `account_id = ANY($1) ... GROUP BY account_id`; fills zero-value stats for missing accounts (`:368-374`) |
| Service | `A:backend/internal/service/account_usage_service.go:1618-1635` `GetTodayStats` | Calls the repo, maps to `WindowStats`, attaches upstream error counts |
| Service (batch) | `A:...:1673-1741` `GetTodayStatsBatch` | Batch SQL first, per-account fallback, maps through `windowStatsFromAccountStats` (`A:...:1743-1754`) |
| HTTP handler | `A:backend/internal/handler/admin/account_handler.go:2687-2703` `GetTodayStats` (`GET /api/v1/admin/accounts/:id/today-stats`) | `response.Success(c, stats)` |
| HTTP handler (batch) | `A:...:2716-2762` `GetBatchTodayStats` (`POST /api/v1/admin/accounts/today-stats/batch`) | Payload `{"stats": map[accountID]*WindowStats}` (`A:...:2752`) |
| Routes | `A:backend/internal/server/routes/admin.go:426` and `:429` | Registers both routes under `accounts.stats.read` permission (`backend/internal/pkg/adminaccess/catalog.go:25`) |
| Server cache | `A:backend/internal/handler/admin/account_today_stats_cache.go:9` | Batch response cached 30 s with ETag |
| Frontend API | `frontend/src/api/admin/accounts.ts:566-572` `getTodayStats`; `:578-585` `getBatchTodayStats`; `BatchTodayStatsResponse` at `:574-577` | Axios calls |
| View | `A:frontend/src/views/admin/AccountsView.vue:328-340` | Passes `:today-stats="todayStatsByAccountId[String(row.id)] ?? null"` and `:today-stats-loading` into `AccountUsageCell` |
| View fetch | `A:...:954-1005` `refreshTodayStatsBatch` | Skips only when **both** `today_stats` and `usage` columns are hidden (`:959-963`); otherwise requests every visible account ID (`:965`), defaults missing entries to zeros (`:978-981`) |
| Component | `A:frontend/src/components/account/AccountUsageCell.vue:841-860` props `todayStats` / `todayStatsLoading`; pills at `:724-747` | Renders |

`todayStats` is **not** sourced from `AccountUsageInfo` (`/usage`). The component's `hasUpstreamUsage` only inspects `five_hour`/`one_day`/`seven_day`/`thirty_day`/`quota_total`/`balance` (`A:...:886-891`).

## 4. Exact render conditions

Root split (upstream, unchanged in principle):

- `U:frontend/src/components/account/AccountUsageCell.vue:2` — root `<div v-if="showUsageWindows">`.
- `U:...:696-698` — final template inside that root: `<!-- Other accounts: no usage window -->` plus `-`.
- `U:...:701-706` — `<div v-else>` root for non-usage-window accounts; today pills live at `:722-745`.

`showUsageWindows` (applied `A:...:921-935`):

1. `gemini` → true unless third-party `base_url` (`A:...:924`).
2. `ollama_cloud` + `apikey` → false (`A:...:928`).
3. any platform whose catalog entry has `multi_protocol` → true (`A:...:931-933`).
4. otherwise `type === 'oauth' || type === 'setup-token'` (`A:...:934`).

`showCommonKeySection` (added by the quota-extension plugin, `A:...:1877-1879`): `!showUsageWindows || (usesQuotaScript && hasScriptOrLocalVisible)`. The pills are inside this section (`A:...:707`).

`isMultiProtocolApiKeyPlatform(platform)` = `!!getProviderProfile(platform)` (`A:frontend/src/components/account/credentialsBuilder.ts:364-366`), and `getProviderProfile` reads `multi_protocol` from the builtin catalog (`frontend/src/constants/platformCatalog.ts:114-116`, catalog JSON `frontend/src/constants/platformCatalog.builtin.json`).

Platform matrix for the current applied tree:

| Platform / account type | Pills shown | Where |
| --- | --- | --- |
| `anthropic` `oauth`/`setup-token` | No today pills; `window_stats` pills on 5h and 7d bars if the window stats exist | bars at `A:...:53,64` |
| `anthropic` `apikey` (with base URL) | Yes | common section `A:...:724-747` |
| `openai` `oauth` | No today pills; `window_stats` pills on 5h/7d | `A:...:150,160` |
| `openai` `apikey` (with base URL) | Yes | common section |
| `gemini` official (apikey/oauth) | Quota only; pills only for Vertex service accounts | `A:...:616-637` |
| `antigravity` `oauth` | Plain text line | `A:...:234-238` |
| `grok` `oauth` | Pills on prepaid/billing bars via `window_stats` | `A:...:462,476,485` |
| `grok` `apikey` | Yes (common section) | `A:...:707` |
| `kimi`/`zhipu`/`deepseek`/`minimax`/`opencode_go`/`command_code`/`cline`/`ollama_cloud` | **No** — multi-protocol branch renders quota/balance cells only | `A:...:528-565` |
| `mistral` | **No** — same multi-protocol branch, plus `MistralQuotaCell` | `A:...:528-553` |

## 5. Caching and staleness facts that affect a new display

- Server batch cache 30 s (`A:backend/internal/handler/admin/account_today_stats_cache.go:9`).
- `window_stats` cache in service is 1-minute keyed on account/window start (`A:backend/internal/service/account_usage_service.go:1557-1615`).
- `todayStatsByAccountId` is refreshed by the view's existing refresh loop; the value is non-null after the first successful fetch because the view supplies `buildDefaultTodayStats()` for missing IDs (`A:frontend/src/views/admin/AccountsView.vue:804-810,978-981`).

## 6. Screenshot reading

`949 req` = `formatCompactNumber(949)`; `122.2M` = `formatCompactNumber(122_2xx_xxx)`; `A $45.07` = `cost.toFixed(2)`; `U $45.07` = `user_cost.toFixed(2)`. Equal A/U implies `account_rate_multiplier = 1` and `account_stats_cost == total_cost` for those rows, i.e. no account-level rate markup. This matches either renderer from section 1; the row with exactly four pills and no `Est. total` badge matches `AccountUsageCell` 1.1 or a `UsageProgressBar` without `estimatedTotalCost`.
