# Research: Phase B census anchors

- Query: Verify Phase B data flow, types, interfaces, and patch boundaries.
- Scope: Internal and upstream source.
- Date: 2026-12-20.
- Baseline: `v0.2.30`, commit `bbdd6de93857a7c3c1a678488f9a963ba4406896`.
- `C:` identifies the composed tree at `<tmp>/composed`.
- `U:` identifies the unpatched tree at `<tmp>/v0230`.
- `P:` identifies a path in the plugin workspace.
- All 16 current patches applied in the order at `P:scripts/build.py:61` and `P:scripts/build.py:81`.
- The ten item labels form nine flows because items 3 and 4 share one flow.
- Findings describe source behavior unless the text says that a change is planned.

## Freeze findings

1. Item 7 SIWC policy is locked by the owner: gate parent-account 401 and 429 writes on `siwcToken == ""` so separate SIWC tokens do not mutate the parent account. See `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/followup-dataflow-and-design.md` and `C:backend/internal/service/account_codex_eval_service.go:435`.
2. Item 8a stores `quotaService` as `cnQuotaProber`, which exposes `QueryUsage(ctx context.Context, accountID int64) (*CNProviderQuotaProbeResult, error)`. By owner decision, keep `cnQuotaProber` unchanged (zero upstream interface or test-double edits) and call existing `s.quotaService.QueryUsage(ctx, freshAccount.ID)` after reloading and rechecking the account in the worker callback. See `C:backend/internal/service/cn_provider_balance_check_service.go:15` and `C:backend/internal/service/cn_provider_quota_service.go:108`.
3. The design requires endpoint statuses, parse-validity flags, a private observation pointer, and worker maps. It does not name their Go fields. The declarations below are explicit proposals, not existing source facts.
4. A boolean pointer preserves unknown PayG versus explicit false. See `C:backend/internal/domain/channel_monitor_quota.go:31` and `C:backend/internal/service/mistral.go:215`.

### Proposed declarations for the freeze

Extend `MistralQuotaSnapshot` with `BudgetStatusCode int`, `SubscriptionStatusCode int`, `BudgetParsed bool`, and `SubscriptionParsed bool`. Keep its existing fields. Add `mistralObservation *MistralQuotaSnapshot` to `CNProviderQuotaProbeResult` as an unexported field with no JSON tag. Set all observation fields before the flight returns. Do not mutate its `Updates` map afterward.

Keep `cnQuotaProber` unchanged with its single `QueryUsage(ctx context.Context, accountID int64) (*CNProviderQuotaProbeResult, error)` method. Do not edit upstream `cn_provider_balance_check_service_test.go` or `command_code_usage_test.go`. The worker reloads the account, rechecks official eligibility and identity backoff, and calls `s.quotaService.QueryUsage(ctx, freshAccount.ID)`.

Add `mistralMu sync.Mutex`, `mistralConnectionKeys map[int64]string`, and `mistralNextEligibleAt map[int64]time.Time` to the worker. Initialize both maps in its constructor. Guard both maps with the mutex. These names are proposed because the source plan specifies their roles but not identifiers.

For the Go wire types, use `NoBudget bool` with JSON tag `no_budget,omitempty`, `PaygEnabled *bool` with JSON tag `payg_enabled,omitempty`, and `DegradedReason string` with JSON tag `degraded_reason,omitempty`. A nil PayG pointer means unknown. A pointer to false means explicitly disabled. These declarations preserve the plan's optional wire values without adding a type.

## Type and boundary census

### Mistral observation and probe result

`C:backend/internal/service/mistral_usage.go:65` defines this per-probe persistence input. It has no JSON tags.

```go
type MistralQuotaSnapshot struct {
    ConnectionKey    string
    ObservedAt       time.Time
    Updates          map[string]map[string]any
    RecoveredWallets []string
}
```

`queryMistralQuota` constructs it once for the repository write at `C:backend/internal/service/mistral_usage.go:301`. The plan extends this existing type with endpoint status and parse-validity data. It does not add a named type.

`C:backend/internal/service/cn_provider_quota_service.go:55` defines the probe result returned to callers.

```go
type CNProviderQuotaProbeResult struct {
    Provider        string                   `json:"provider"`
    Source          string                   `json:"source"`
    Success         bool                     `json:"success"`
    CredentialValid bool                     `json:"credential_valid"`
    Tiers           []CNQuotaTier            `json:"tiers,omitempty"`
    PlanLevel       string                   `json:"plan_level,omitempty"`
    StatusCode      int                      `json:"status_code,omitempty"`
    FetchedAt       int64                    `json:"fetched_at"`
    Persisted       bool                     `json:"persisted"`
    Error           string                   `json:"error,omitempty"`
    Balance         *CNProviderBalanceResult `json:"balance,omitempty"`
}
```

`CNQuotaTier` has `Window string`, `UsedPercent float64`, and `ResetAt string`. Their JSON tags are `window`, `used_percent`, and `reset_at,omitempty`. See `C:backend/internal/service/cn_provider_quota_service.go:48`. The plan attaches an unexported, non-JSON pointer to the frozen observation before the shared flight returns. `QueryUsageForAccount` copies the result struct shallowly at `C:backend/internal/service/cn_provider_quota_service.go:139`. The pointed observation and its maps must therefore stay immutable after publication.

### Periodic probe owner

`C:backend/internal/service/cn_provider_balance_check_service.go:32` owns the periodic worker.

```go
type CNProviderBalanceCheckService struct {
    accountRepo    AccountRepository
    balanceService *CNProviderBalanceService
    quotaService   cnQuotaProber
    cfg            *config.Config
    interval       time.Duration
    stopCh         chan struct{}
    stopOnce       sync.Once
    wg             sync.WaitGroup
}
```

The constructor is `NewCNProviderBalanceCheckService(accountRepo AccountRepository, balanceService *CNProviderBalanceService, quotaService *CNProviderQuotaService, cfg *config.Config, interval time.Duration) *CNProviderBalanceCheckService` at `C:backend/internal/service/cn_provider_balance_check_service.go:45`.

The lifecycle methods are `func (s *CNProviderBalanceCheckService) Start()` at `C:backend/internal/service/cn_provider_balance_check_service.go:62` and `func (s *CNProviderBalanceCheckService) Stop()` at `C:backend/internal/service/cn_provider_balance_check_service.go:91`. Start checks dependencies, the enabled flag, and a positive interval. The ticker waits one interval before its first run. Stop closes `stopCh` once and waits for the worker.

`C:backend/internal/service/cn_provider_balance_check_service.go:225` defines `type accountProbeCheck func(ctx context.Context, account *Account, threshold float64) cnBalanceCheckOutcome`. `C:backend/internal/service/cn_provider_balance_check_service.go:228` defines the complete target.

```go
type accountProbeTarget struct {
    account *Account
    check   accountProbeCheck
}
```

`func (s *CNProviderBalanceCheckService) collectAccountProbeTargets() []accountProbeTarget` is at `C:backend/internal/service/cn_provider_balance_check_service.go:237`. It currently selects active official Command Code and Cline accounts. It does not filter their `Schedulable` field. The plan adds eligible active Mistral API-key accounts and identity-scoped retry state.

### Monitor wire types

The complete Go tier is at `C:backend/internal/domain/channel_monitor_quota.go:31`.

```go
type MonitorQuotaTier struct {
    Window      string  `json:"window"`
    Label       string  `json:"label,omitempty"`
    UsedPercent float64 `json:"used_percent"`
    Used        float64 `json:"used,omitempty"`
    Limit       float64 `json:"limit,omitempty"`
    ResetAt     string  `json:"reset_at,omitempty"`
}
```

The complete Go snapshot is at `C:backend/internal/domain/channel_monitor_quota.go:46`.

```go
type MonitorQuotaSnapshot struct {
    Source            string             `json:"source"`
    Success           bool               `json:"success"`
    Tiers             []MonitorQuotaTier `json:"tiers,omitempty"`
    Balance           *float64           `json:"balance,omitempty"`
    Balances          []MonitorBalance   `json:"balances,omitempty"`
    Currency          string             `json:"currency,omitempty"`
    PlanLevel         string             `json:"plan_level,omitempty"`
    BalanceLow        bool               `json:"balance_low,omitempty"`
    CredentialInvalid bool               `json:"credential_invalid,omitempty"`
    Error             string             `json:"error,omitempty"`
    FetchedAt         time.Time          `json:"fetched_at"`
}
```

`MonitorBalance` has `Currency string` with JSON `currency` and `Balance float64` with JSON `balance` at `C:backend/internal/domain/channel_monitor_quota.go:65`. The domain package owns these history JSON types because the Ent schema cannot import the service package. The plan adds optional `no_budget` and `payg_enabled` to the tier and `degraded_reason` to the snapshot.

The TypeScript definitions are at `C:frontend/src/api/admin/channelMonitor.ts:30` and `C:frontend/src/api/admin/channelMonitor.ts:48`.

```ts
export interface MonitorQuotaTier {
  window: string
  label?: string
  used_percent: number
  used?: number
  limit?: number
  reset_at?: string
}

export interface MonitorQuotaSnapshot {
  source: string
  success: boolean
  tiers?: MonitorQuotaTier[]
  balance?: number | null
  balances?: MonitorBalance[]
  currency?: string
  plan_level?: string
  credential_invalid?: boolean
  error?: string
  fetched_at: string
}
```

`MonitorBalance` has `currency: string` and `balance: number` at `C:frontend/src/api/admin/channelMonitor.ts:42`. The TypeScript snapshot does not declare the existing Go `balance_low` field. The planned optional fields are `no_budget?: boolean`, `payg_enabled?: boolean`, and `degraded_reason?: string`.

### Provider enums and frontend values

Both `channelmonitor.Provider` at `C:backend/ent/channelmonitor/channelmonitor.go:173` and `channelmonitorrequesttemplate.Provider` at `C:backend/ent/channelmonitorrequesttemplate/channelmonitorrequesttemplate.go:99` are string types. Each defines the following constants with these exact values.

| Constant | Value |
| --- | --- |
| `ProviderOpenai` | `openai` |
| `ProviderAnthropic` | `anthropic` |
| `ProviderGemini` | `gemini` |
| `ProviderGrok` | `grok` |
| `ProviderAntigravity` | `antigravity` |
| `ProviderKimi` | `kimi` |
| `ProviderZhipu` | `zhipu` |
| `ProviderDeepseek` | `deepseek` |
| `ProviderMinimax` | `minimax` |
| `ProviderOpencodeGo` | `opencode_go` |
| `ProviderOllamaCloud` | `ollama_cloud` |

Both packages implement `func ProviderValidator(pr Provider) error` at `C:backend/ent/channelmonitor/channelmonitor.go:195` and `C:backend/ent/channelmonitorrequesttemplate/channelmonitorrequesttemplate.go:121`. Each accepts its listed constants and returns a package-specific invalid enum error for all other values. The same eleven values appear in `C:backend/ent/migrate/schema.go:626` and `C:backend/ent/migrate/schema.go:779`. The source Ent enum declarations are at `C:backend/ent/schema/channel_monitor.go:37` and `C:backend/ent/schema/channel_monitor_request_template.go:41`.

`C:frontend/src/api/admin/channelMonitor.ts:8` defines the TypeScript `Provider` union with those same eleven string values. `PROVIDERS` at `C:frontend/src/constants/channelMonitor.ts:46` lists all eleven. `QUOTA_ONLY_PROVIDERS` at `C:frontend/src/constants/channelMonitor.ts:61` currently contains only `PROVIDER_ANTIGRAVITY`. The plan adds `mistral` to both provider enums, both generated validators, both migration slices, the TypeScript union, and the frontend provider constants. Mistral supports `quota` only in V1.

The service-side `monitorProviders` map at `C:backend/internal/service/channel_monitor_validate.go:16` currently lists ten values. It does not list `opencode_go` even though the generated enums and frontend do. `probeCapableProviders` at `C:backend/internal/service/channel_monitor_validate.go:33` also omits it. Preserve this distinction when describing current behavior.

### Account usage service

`UsageInfo` is the existing shared response type at `C:backend/internal/service/account_usage_service.go:224`. The plan leaves it unchanged.

```go
func (s *AccountUsageService) GetUsage(ctx context.Context, accountID int64, force ...bool) (*UsageInfo, error)
func (s *AccountUsageService) GetUsageForAccount(ctx context.Context, account *Account, force ...bool) (*UsageInfo, error)
func (s *AccountUsageService) GetPassiveUsage(ctx context.Context, accountID int64) (*UsageInfo, error)
func (s *AccountUsageService) getPassiveUsageForAccount(ctx context.Context, account *Account) (*UsageInfo, error)
func (s *AccountUsageService) getGeminiUsage(ctx context.Context, account *Account) (*UsageInfo, error)
```

The definitions are at `C:backend/internal/service/account_usage_service.go:593`, `C:backend/internal/service/account_usage_service.go:606`, `C:backend/internal/service/account_usage_service.go:705`, `C:backend/internal/service/account_usage_service.go:714`, and `C:backend/internal/service/account_usage_service.go:1146`.

## Item 1: Native and script usage

### Current Vue owners

`C:frontend/src/components/account/AccountUsageCell.vue:822` declares these props and defaults.

| Prop | Type | Default |
| --- | --- | --- |
| `account` | `Account` | required |
| `todayStats` | `WindowStats \| null` | `null` |
| `todayStatsLoading` | `boolean` | `false` |
| `manualRefreshToken` | `number` | `0` |
| `batchedUsage` | `AccountUsageInfo \| null` | `null` |
| `batchedUsageError` | `string \| null` | `null` |
| `batchedUsageLoading` | `boolean` | `false` |
| `requestBatchedUsage` | `(account: Account, options?: { force?: boolean }) => void` or `null` | `null` |

The emits at `C:frontend/src/components/account/AccountUsageCell.vue:844` are `account-updated` with `account: Account` and `usage-loaded` with `usage: AccountUsageInfo`. The current refs at `C:frontend/src/components/account/AccountUsageCell.vue:852` are `unmounted`, `loading`, `activeQueryLoading`, `error`, and `usageInfo`. `usageRequest` is the request sequence. `usesQuotaScript` is `computed(() => hasQuotaScript(props.account))` at `C:frontend/src/components/account/AccountUsageCell.vue:859`.

`showUsageWindows` at `C:frontend/src/components/account/AccountUsageCell.vue:893` first excludes a scripted account. It then selects official Gemini, multi-protocol providers, OAuth, or setup-token accounts. It excludes Ollama Cloud API keys from this branch. `shouldFetchUsage` at `C:frontend/src/components/account/AccountUsageCell.vue:910` accepts scripts first. It then accepts non-multiprotocol API keys with a base URL and applies the native platform rules. These are different decisions and must remain separate.

The native multi-protocol branch begins at `C:frontend/src/components/account/AccountUsageCell.vue:517`. Ollama eligible state precedes OpenCode eligible state. `MistralQuotaCell` is mounted by platform alone at `C:frontend/src/components/account/AccountUsageCell.vue:543`. Its patch owner is `P:plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch:76`. The generic CN dash is at `C:frontend/src/components/account/AccountUsageCell.vue:548` and the two CN cells follow it. `cnQuotaCellVisible` is the computed wrapper at `C:frontend/src/components/account/AccountUsageCell.vue:936`.

`export function cnQuotaCellVisible(account: CNUsageCellAccount): boolean` is at `C:frontend/src/components/account/credentialsBuilder.ts:708`. For Mistral it calls `officialAccountAPISupported` at `C:frontend/src/components/account/credentialsBuilder.ts:697`. That helper checks API-key type, parses the effective account URL, and compares HTTPS and the official hostname. The Mistral child also checks the same predicate at `C:frontend/src/components/account/MistralQuotaCell.vue:63`. The plan guards the parent mount with that computed value so a relay reaches the existing CN placeholder branch.

`MistralQuotaCell.vue` declares `account: Account` at `C:frontend/src/components/account/MistralQuotaCell.vue:60`. It has no emits. Its refs are `loading`, `error`, and `probeTiers` at lines 64 through 66. `generation` guards a probe against stale completion at line 67. `visible`, `snapshotTiers`, `tiers`, `updatedAt`, `snapshotKey`, and `connectionKey` are computed at lines 63 and 82 through 89. The component has a 220 pixel minimum width at line 2. Its reasonless dash is at line 28. Its module-level automatic probe debounce and authentication backoff start at line 31.

The Gemini branch starts at `C:frontend/src/components/account/AccountUsageCell.vue:557`. Local Gemini statistics start at `C:frontend/src/components/account/AccountUsageCell.vue:605`. Vertex local quota bars start at `C:frontend/src/components/account/AccountUsageCell.vue:637`. Loading and error display starts at `C:frontend/src/components/account/AccountUsageCell.vue:659`. The native bars start at `C:frontend/src/components/account/AccountUsageCell.vue:670`, and the simulated note starts at `C:frontend/src/components/account/AccountUsageCell.vue:680`. `geminiUsageAvailable` reads six native windows at `C:frontend/src/components/account/AccountUsageCell.vue:946`. `geminiUsageBars` is at `C:frontend/src/components/account/AccountUsageCell.vue:1312` and reads `usageInfo` and `geminiUsesSharedDaily`.

The generic branch has `AccountQuotaInfo` at `C:frontend/src/components/account/AccountUsageCell.vue:700`. It has Ollama and OpenCode children at `C:frontend/src/components/account/AccountUsageCell.vue:706`. Local statistics start at `C:frontend/src/components/account/AccountUsageCell.vue:718`. Local quota bars start at `C:frontend/src/components/account/AccountUsageCell.vue:752`. `UpstreamQuotaUsage` is mounted only when `usageInfo` exists at `C:frontend/src/components/account/AccountUsageCell.vue:774`. The generic dash is at `C:frontend/src/components/account/AccountUsageCell.vue:783`.

`hasUpstreamUsage` at `C:frontend/src/components/account/AccountUsageCell.vue:861` treats a zero balance as data and checks script response errors. It does not include the separate transport `error` ref. `syncManagedUsageState` copies batch result, batch error, and loading into shared refs at `C:frontend/src/components/account/AccountUsageCell.vue:1603`. `loadUsage` stores a single-request transport error in the shared `error` ref at `C:frontend/src/components/account/AccountUsageCell.vue:1642`. It validates unmount state, sequence, account ID, and refresh key before publication. The plan must display script transport errors even when `usageInfo` is null, without placing them in native Gemini state.

`rootRef` is `ref<HTMLElement | null>(null)` at `C:frontend/src/components/account/AccountUsageCell.vue:869`. The current template has two mutually exclusive roots at lines 2 and 698. `attachVisibilityObserver` at `C:frontend/src/components/account/AccountUsageCell.vue:1679` observes `rootRef`, uses a `200px 0px` root margin and `0.01` threshold, and flushes deferred work on intersection. `detachVisibilityObserver` is at line 1674. The root and mobile visibility watcher is at line 1928. The viewport watcher is at line 1940. The plan uses one stable root.

Other affected owners are `isBatchManaged` at `C:frontend/src/components/account/AccountUsageCell.vue:939`, `usageRefreshKey` at line 990, `requestParentBatchUsage` at line 1598, `requestAutoLoad` at line 1662, and `loadActiveUsage` at line 1702. The batch synchronization watcher starts at line 1853. The batch-management watcher starts at line 1861. The account identity watcher starts at line 1868. The refresh-key watcher starts at line 1885. The manual-refresh watcher starts at line 1909. The `usageInfo` emission watcher is at line 866. The plan must split native Gemini sequence, loading, error, result, and refresh key from the script owner across these paths.

`C:frontend/src/components/account/OllamaCloudUsageCell.vue:94` declares `account: Account` and emits `updated: [state: OllamaCloudUsageState]`. `state` and `refreshing` are refs at lines 97 and 98. `snapshot` and `isCredits` are computed at lines 99 and 100. `eligibleReasonLabel` is computed at line 138. The reason text branch is at line 78 and the reasonless dash is at line 84. An optional prop can suppress only that final dash when a sibling renders.

`export const hasQuotaScript = (account: Pick<Account, 'type' | 'extra'>): boolean` is at `C:frontend/src/utils/accountUsageRefresh.ts:32`. `export const buildAccountUsageRefreshKey = (account: Pick<Account, 'id' | 'platform' | 'type' | 'updated_at' | 'last_used_at' | 'rate_limit_reset_at' | 'session_window_start' | 'session_window_end' | 'session_window_status' | 'credentials' | 'extra' | 'proxy_id'>): string` is at `C:frontend/src/utils/accountUsageRefresh.ts:76`. The Gemini native component includes tier and last-use inputs at line 80. The API-key expression is `native_usage: account.platform === 'gemini' && !hasQuotaScript(account) ? nativeRefreshKey : undefined` at line 122. Keep native changes out of the script refresh key.

### Passive HTTP and authorization path

The admin route group installs admin authentication, rate limiting, audit, compliance, and scoped account handling at `C:backend/internal/server/routes/admin.go:26`. It registers `GET /api/v1/admin/accounts/:id/usage` at `C:backend/internal/server/routes/admin.go:425`. The standard handler parses the account ID, defaults `source` to `active`, tests `force=true`, and dispatches `source=passive` to `GetPassiveUsage` at `C:backend/internal/handler/admin/account_handler.go:2573`. Invalid IDs return a bad request. Service errors use `response.ErrorFrom`.

Restricted administrators do not reach that standard handler. `ScopedAdminKeyAccounts` aborts and dispatches to `scopedAdminStatistics` at `C:backend/internal/handler/admin/custom_admin_key_accounts.go:80` and line 104. The restricted handler checks `accounts.usage.read` and the parent of a shadow account at `C:backend/internal/handler/admin/custom_admin_key_statistics.go:52` and line 125. It calls the same passive service at line 146. Errors or nil results become a generic 502. Successful results pass through `scopedUsageDTO`, which removes window statistics without `accounts.stats.read`, at line 160.

`GetPassiveUsage` loads the account at `C:backend/internal/service/account_usage_service.go:705`. Its helper checks `scopedAccountAccess` with `parent=false` and currently rejects every account except Anthropic OAuth or setup-token at line 714. The active service checks the same permission with `parent=true` at `C:backend/internal/service/account_usage_service.go:411`. The `parent` flag checks both a shadow and its parent at `C:backend/internal/service/custom_admin_key_statistics.go:24`. The new Gemini passive branch must apply the active parent check itself. This also covers non-HTTP service callers.

The planned Gemini branch calls `getGeminiUsage` directly after its eligibility and access checks. That helper uses account quota configuration and local usage-log queries only at `C:backend/internal/service/account_usage_service.go:1146`. Missing quota services or no matching quota return an empty successful result. Daily or minute database failures return errors. It builds shared or per-model daily and minute windows. Do not route through `getUsageForAccount`, which runs a configured script first at line 415. Do not route through `getNativeUsageForAccount` if the passive contract forbids state writes. Its Gemini path calls `tryClearRecoverableAccountError` after success at line 468.

The frontend request entry is `export async function getUsage(id: number, source?: 'passive' | 'active', force?: boolean): Promise<AccountUsageInfo>` at `C:frontend/src/api/admin/accounts.ts:379`. Batch usage is a separate POST at line 395. The plan uses one passive native request and the existing active single or batch script request. A script failure must not start a native fallback.

## Item 2: Embedded URL helper

The exact current declaration at `C:frontend/src/utils/embedded-url.ts:16` is:

```ts
export function buildEmbeddedUrl(
  baseUrl: string,
  userId?: number,
  authToken?: string | null,
  theme: 'light' | 'dark' = 'light',
  lang?: string,
): string {
  if (!baseUrl) return baseUrl
  try {
    const url = new URL(baseUrl, typeof window !== 'undefined' ? window.location.origin : undefined)
    if (userId) {
      url.searchParams.set(EMBEDDED_USER_ID_QUERY_KEY, String(userId))
    }
    if (authToken) {
      url.searchParams.set(EMBEDDED_AUTH_TOKEN_QUERY_KEY, authToken)
    }
    url.searchParams.set(EMBEDDED_THEME_QUERY_KEY, theme)
    if (lang) {
      url.searchParams.set(EMBEDDED_LANG_QUERY_KEY, lang)
    }
    url.searchParams.set(EMBEDDED_UI_MODE_QUERY_KEY, EMBEDDED_UI_MODE_VALUE)
    // Source tracking: let the embedded page know where it's being loaded from
    if (typeof window !== 'undefined') {
      url.searchParams.set(EMBEDDED_SRC_HOST_QUERY_KEY, window.location.origin)
      url.searchParams.set(EMBEDDED_SRC_QUERY_KEY, window.location.href)
    }
    return url.toString()
  } catch {
    return baseUrl
  }
}

export function detectTheme(): 'light' | 'dark' {
  if (typeof document === 'undefined') return 'light'
  return document.documentElement.classList.contains('dark') ? 'dark' : 'light'
}
```

The empty input returns immediately at line 23. The composed version resolves every input against the browser origin at line 25. It then adds nonempty user and auth values, theme, optional language, and embedded mode. With a browser it also adds source origin and current URL. It returns the parsed URL or the original value on error at lines 26 through 45. The upstream baseline instead calls `new URL(baseUrl)` at `U:frontend/src/utils/embedded-url.ts:25`.

`C:frontend/src/views/admin/CodexEvalView.vue:23` calls the helper with `/codex-eval`, two undefined values, the current theme, and locale. Its patch source is `P:plugins/codex-candy-eval/patches/0006-evaluation-ui.patch:2974`. Its theme observer is at `C:frontend/src/views/admin/CodexEvalView.vue:24`. The helper patch is at `P:plugins/codex-candy-eval/patches/0007-sub2api-integration.patch:176`.

The plan adds a sixth `allowRootRelative = false` argument. Only an opted-in root-relative value in a browser uses the current origin. The result must retain the same origin after URL parsing. Existing five-argument callers retain upstream absolute-URL and invalid-input behavior. The Candy caller passes `true` and keeps the theme and locale values.

## Items 3 and 4: Proxy and credential cleanup

The shared executor interface at `C:backend/internal/repository/group_repo.go:22` has `ExecContext(ctx context.Context, query string, args ...any) (sql.Result, error)` and `QueryContext(ctx context.Context, query string, args ...any) (*sql.Rows, error)`. `accountTransactionScope(ctx context.Context) *accountRepository` switches both the Ent client and SQL executor to the caller transaction at `C:backend/internal/repository/custom_admin_key_transaction.go:9`.

```go
func invalidateProxyProbeSnapshots(ctx context.Context, exec sqlExecutor, proxyID int64) ([]int64, error)
func enqueueProxyProbeAccountChanges(ctx context.Context, exec sqlExecutor, accountIDs []int64) error
func (r *proxyRepository) sweepOneExpiredProxy(ctx context.Context, snapshot service.Proxy, now time.Time, target *int64, change bool) ([]int64, error)
func (r *proxyRepository) sweepOneExpiredProxyOnExec(ctx context.Context, exec sqlExecutor, snapshot service.Proxy, now time.Time, target *int64, change bool) ([]int64, error)
func (r *accountRepository) RevertProxyFallback(ctx context.Context, accountID int64) error
func (r *accountRepository) UpdateCredentials(ctx context.Context, id int64, credentials map[string]any) error
func mistralQuotaCleanupSQL(expression string) string
```

The respective definitions are `C:backend/internal/repository/proxy_repo.go:224`, line 266, line 703, line 729, `C:backend/internal/repository/account_repo.go:4601`, line 923, and `C:backend/internal/repository/account_repo_mistral_quota.go:48`.

`proxyRepository.Update` uses a caller transaction or opens its own at `C:backend/internal/repository/proxy_repo.go:95`. It locks and compares proxy identity before calling the invalidator and transactional outbox at lines 146 and 190. The invalidator updates API-key rows for that proxy. It removes the native billing, eligible Ollama, and eligible OpenCode snapshots. It reads `RETURNING id`, propagates query, scan, and row errors, and closes the rows. See lines 224 through 263. The existing composed invalidator has no Mistral cleanup yet. The plan adds a Mistral query before this native query and a Quota query after the native rows close. Merge and deduplicate their IDs before the existing outbox call.

The expiry path is `sweepOneExpiredProxyOnExec`, not `SweepExpiredProxies` itself. It rechecks and marks the expired proxy at `C:backend/internal/repository/proxy_repo.go:729`. If `change` is false it calls the invalidator and transactional outbox at line 751. If `change` is true it updates account proxy IDs in the null-target branch at line 764 or replacement branch at line 775. It consumes and closes `RETURNING` rows at lines 791 through 807 before returning IDs. `sweepOneExpiredProxy` rolls back on failure and commits its owned transaction at line 703. The outer `SweepExpiredProxies` publishes the bulk outbox after the child transactions at line 673. That outer outbox failure is logged, not returned.

`RevertProxyFallback` currently uses `r.sql.ExecContext` at `C:backend/internal/repository/account_repo.go:4603`. It clears Mistral quota only on a real proxy change, restores the origin, and clears the origin marker. A zero affected count returns `ErrAccountNotInFallback`. Its outbox failure is logged at line 4618. The revised Quota transaction path honors both context-bound (`dbent.TxFromContext`) and constructor-bound (`dbent.ErrTxStarted`) transactions directly via `sqlExecutor` (zero repository copy), locks the row with `SELECT proxy_id IS DISTINCT FROM proxy_fallback_origin_id ... FOR UPDATE`, runs the inner reversal, and clears Quota state on the locked account after reversal only when the proxy changed.

`UpdateCredentials` marshals the new map and chooses the context transaction or a new Ent transaction at `C:backend/internal/repository/account_repo.go:923`. Its main update begins at line 946. The existing Mistral identity branch is at line 1008. The revised Quota cleanup folds atomically into that single `UPDATE accounts` statement (`$1 = credentialsJSON`, `$2 = id`) when an API-key credential JSON value changes, preserving SQL `NULL`, unchanged JSON, and non-API-key accounts.

`mistralQuotaCleanupSQL` at `C:backend/internal/repository/account_repo_mistral_quota.go:48` normalizes a non-object input to an empty object. It removes `mistral_usage_snapshot`. It removes the known Mistral scopes from an object-valued `model_rate_limits`. A non-object or empty result removes the entire `model_rate_limits` key. Other fields and non-Mistral scopes survive.

`APIKeyQuotaManagedExtraKeys` at `C:backend/internal/service/account_upstream_quota.go:51` combines `apikey_usage_unsupported_identity` with the scheduling keys at line 36. The latter are the exhausted flag, balance exhausted flag, and used-percent and reset pairs for 5h, 1d, 7d, 30d, and total. Preserve `quota_script` and unrelated fields.

The complete patch sweep found eight unescaped SQL prefix matches. They are `P:plugins/sub2api-quota-extension/patches/quota-extension.patch:464`, line 472, line 475, line 476, line 618, line 619, line 647, and line 648. An underscore in `LIKE` is a wildcard. The literal prefix `apikey_quota_` has 13 characters. The planned comparison is `left(temp_unschedulable_reason, 13) = 'apikey_quota_'`. Keep a null-safe expression where the current code uses `COALESCE`.

## Item 5: Decisions 429 parsing

```go
func (s *RateLimitService) HandleUpstreamError(ctx context.Context, account *Account, statusCode int, headers http.Header, responseBody []byte, requestedModel ...string) (shouldDisable bool)
func (s *RateLimitService) handle429(ctx context.Context, account *Account, headers http.Header, responseBody []byte)
func ParseGeminiRateLimitResetTime(body []byte) *int64
func (a *Account) IsGeminiThirdPartyAPIKey() bool
func parseGeminiSubsecondRetryResetTime(body []byte) *int64
```

The definitions are `C:backend/internal/service/ratelimit_service.go:333`, line 1258, `C:backend/internal/service/gemini_messages_compat_service.go:3494`, `C:backend/internal/service/account.go:407`, and `C:backend/internal/service/gemini_messages_compat_service.go:3504`.

`HandleUpstreamError` applies pool mode, explicit error-code, and temporary-unschedulable rules before the generic 429 path. See `C:backend/internal/service/ratelimit_service.go:333`. `handle429` first checks the OpenAI retry, shadow, Ollama, and CN special cases. It then checks OpenAI and Anthropic response headers. When the unified reset header is absent, the Gemini and Antigravity branch calls `ParseGeminiRateLimitResetTime` at line 1351. A parsed reset causes one scheduling notification and one `SetRateLimited` call. Missing or invalid resets use `apply429FallbackRateLimit` at line 1410, subject to its enabled setting.

`ParseGeminiRateLimitResetTime` checks daily quota and then structured retry delay. The subsecond helper reads `error.message`, accepts positive millisecond, microsecond, and nanosecond durations, caps the delay at 15 minutes, and rounds up to a Unix second. Its expression is at `C:backend/internal/service/gemini_messages_compat_service.go:1974` and its cap is at line 49. The proposed change invokes it only when the existing parser returns nil for an official Gemini API-key account. It keeps Antigravity and third-party Gemini behavior unchanged.

`ForwardDecisions` reads and closes the upstream error body, then checks the original context at `C:backend/internal/service/gemini_decisions_service.go:166`. It skips account policy for 400, 413, and 422. Other errors call `HandleUpstreamError` once at line 186. The existing Mistral patch changes `HandleUpstreamError` around its earlier error classification at `P:plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch:909`. The proposed parser change is inside `handle429`, so these hunks target different functions.

## Item 6: Decisions disconnect drain

The native entry is `func (h *GatewayHandler) GeminiV1BetaDecisions(c *gin.Context)` at `C:backend/internal/handler/gemini_decisions_handler.go:37`. The bridge entry is `func (h *GatewayHandler) SystemOneDecisions(c *gin.Context)` at line 92. Both create an entry-specific `reqLog` at lines 49 and 104. Both call the shared core after validation and audit.

```go
func (h *GatewayHandler) serveDecisions(c *gin.Context, apiKey *service.APIKey, subject middleware.AuthSubject, req decisionsRequest)
func (s *GeminiMessagesCompatService) ForwardDecisions(ctx context.Context, c *gin.Context, account *Account, model, bodyModel string, body []byte) (*GeminiDecisionsForwardResult, error)
func (h *GatewayHandler) prepareNonStreamDisconnectDrain(c *gin.Context, reqLog *zap.Logger, stream bool) (context.Context, *nonStreamDrainTracker, func())
func (t *nonStreamDrainTracker) noteForward(account *service.Account, result *service.ForwardResult, err error)
func logNonStreamDisconnectBilling(c *gin.Context, reqLog *zap.Logger, tracker *nonStreamDrainTracker, account *service.Account, result *service.ForwardResult)
func failoverClientGone(c *gin.Context) bool
func wrapReleaseOnDone(ctx context.Context, releaseFunc func()) func()
func setOpsUpstreamError(c *gin.Context, upstreamStatusCode int, upstreamMessage, upstreamDetail string)
func detachStreamUpstreamContext(ctx context.Context, stream bool) (context.Context, context.CancelFunc)
func NewUpstreamAttemptContext(parent context.Context, defaultTimeout time.Duration) (context.Context, context.CancelFunc)
```

These definitions are at `C:backend/internal/handler/gemini_decisions_handler.go:146`, `C:backend/internal/service/gemini_decisions_service.go:78`, `C:backend/internal/handler/gateway_nonstream_drain.go:44`, line 71, line 173, `C:backend/internal/handler/failover_loop.go:431`, `C:backend/internal/handler/gateway_helper.go:188`, `C:backend/internal/service/ops_upstream_context.go:462`, `C:backend/internal/service/gateway_usage_billing.go:602`, and `C:backend/internal/pkg/httputil/upstream_drain.go:39`.

`setOpsUpstreamError` is private to the service package and is callable in `ForwardDecisions`. A handler would use the exported `func SetOpsUpstreamError(c *gin.Context, upstreamStatusCode int, upstreamMessage, upstreamDetail string)` at `C:backend/internal/service/ops_upstream_context.go:458`. `noteForward` requires the account, result pointer, and error. It is not a one-argument call.

Today the shared core acquires and wraps the user slot at `C:backend/internal/handler/gemini_decisions_handler.go:169`. It checks billing, reserves inflight balance, then checks cancellation before each account selection at line 214. It acquires the account slot at line 242 and wraps it at line 274. It forwards at line 285 and explicitly releases the account slot at line 286. On success it copies billing metadata and submits one mandatory usage task at line 325. The native response and bridge response follow that submission at line 365.

The plan passes the entry logger into the core and calls `prepareNonStreamDisconnectDrain` before the user slot. Its cleanup cancels the separate slot context, records an unbilled result when appropriate, and stops the drain at `C:backend/internal/handler/gateway_nonstream_drain.go:44`. Use that slot context in both wrappers. `wrapReleaseOnDone` uses `sync.Once`, so an explicit release and deferred cleanup cannot release the same wrapper twice.

The outbound request currently uses the original context at `C:backend/internal/service/gemini_decisions_service.go:110`. The service must use `detachStreamUpstreamContext(ctx, false)` for that request only. The original context continues to control selection, policy, and failover. `NewUpstreamAttemptContext` starts the bounded timer on client cancellation, and the transport releases it when the response body closes at `C:backend/internal/pkg/httputil/upstream_drain.go:21` and line 39. A configured zero disables the non-stream tracker. Nonzero configuration has a 30 to 3600 second range and a default of 1800 seconds at `C:backend/internal/config/config.go:1177`, line 2696, and line 3609.

After forwarding, call `noteForward(account, forwardResult, forwardErr)` with a nil result or the address of the returned embedded `ForwardResult`. On a complete 2xx body, log and submit billing once before any response projection or write. The existing service records unreadable, malformed, or invalid 2xx responses at `C:backend/internal/service/gemini_decisions_service.go:129`. Such failures do not produce a billable result.

For a non-2xx response after disconnect, the service must record its known status before returning the original context error. It must not run account policy or start a new failover. `classifyNonStreamUnbilled` reads the stored upstream status at `C:backend/internal/handler/gateway_nonstream_drain.go:129`. `failoverClientGone` stops selection and sets 499 only when the response is uncommitted at `C:backend/internal/handler/failover_loop.go:431`.

The bridge must still classify a prompt block and a projection error before it suppresses the response write. `writeSystemOneDecisions` marks a prompt block at `C:backend/internal/handler/gemini_decisions_handler.go:397` and records a projection error at line 409. Guard each response write after that classification. The disconnect timestamp comes from an asynchronous callback, so very fast cancellation can omit a disconnect log. Billing does not depend on that log.

## Item 7: Official evaluation request identity

The sender is `func (s *AccountTestService) SendCodexEvaluation(ctx context.Context, id int64, body []byte, headers http.Header) (*http.Response, error)` at `C:backend/internal/service/account_codex_eval_service.go:232`. Candy owns it through `P:plugins/codex-candy-eval/patches/0004-admin-channel.patch:165`. It validates the JSON model and streaming flag, loads the account, resolves a credential shadow, and dispatches Anthropic and Gemini before its OpenAI-compatible path. See lines 233 through 267.

`func extractCodexSIWCAccessToken(account *Account) string` is at `C:backend/internal/service/account_codex_eval_service.go:167`. The sender identifies an SIWC request from its caller header at line 270 and reads a separate token at line 273. That token changes OAuth selection and outbound authentication. The proposed state guard remains subject to the owner decision above.

```go
func isOfficialOpenAIModelsBaseURL(raw string) bool
func applyOpenAICodexProbeHeaders(h http.Header)
func (s *AccountTestService) reconcileOpenAI429State(ctx context.Context, account *Account, headers http.Header, body []byte)
func (r *accountRepository) SetError(ctx context.Context, id int64, errorMsg string) error
func shouldUseStandardAnthropicAPIKeyProbe(account *Account) bool
func applyClaudeAccountTestHeaders(req *http.Request, account *Account, authToken string)
func (a *Account) ApplyHeaderOverrides(ctx context.Context, h http.Header)
func (s *AccountTestService) sendCodexAnthropicEvaluation(ctx context.Context, account, credentialAccount *Account, model string, body []byte) (*http.Response, error)
```

The definitions are `C:backend/internal/service/openai_codex_models_service.go:2886`, `C:backend/internal/service/openai_codex_identity.go:197`, `C:backend/internal/service/account_test_service.go:2436`, `C:backend/internal/repository/account_repo.go:1577`, `C:backend/internal/service/account_test_service.go:350`, line 369, `C:backend/internal/service/account_header_override.go:185`, and `C:backend/internal/service/account_codex_eval_service.go:492`. The account repository interface declares `SetError` at `C:backend/internal/service/account_service.go:81`.

`isOfficialOpenAIModelsBaseURL` compares a parsed hostname with the official hostname. It does not itself enforce a scheme or port. The sender already validates its selected base URL at `C:backend/internal/service/account_codex_eval_service.go:337`. Current non-OAuth Responses requests add Codex probe headers at line 378. The current sender copies a fixed set of caller protocol headers at line 383, then applies authentication, content type, streaming accept, OAuth identity where applicable, and account overrides at line 417.

For an official OpenAI API key with no separate SIWC token, the plan retains Bearer authentication, JSON content type, streaming accept, an explicit account user agent, and final header overrides. It omits synthetic Codex identity and skips the caller header copy loop entirely. OAuth, relay, and SIWC paths retain their existing identity. Keep the evaluation payload and conversion path intact.

The current non-200 branch reads and restores the response body. It reconciles 429 state and writes account error on 401 at `C:backend/internal/service/account_codex_eval_service.go:435`. `reconcileOpenAI429State` can persist plan type, rate-limit state, and clear an existing error at `C:backend/internal/service/account_test_service.go:2436`.

The Anthropic branch selects its effective protocol endpoint at `C:backend/internal/service/account_codex_eval_service.go:492`. It currently sets Claude defaults and beta headers before applying overrides at line 550. `shouldUseStandardAnthropicAPIKeyProbe` tests API-key type and the account base URL at `C:backend/internal/service/account_test_service.go:350`. The resolved outbound base must also agree before applying the official path. `applyClaudeAccountTestHeaders` sets standard authentication and applies account overrides at line 369. Preserve the existing stream conversion at `C:backend/internal/service/account_codex_eval_service.go:573`. Local source does not establish live acceptance of the captured OpenAI evaluation payload.

## Items 8a and 8b: Mistral probe and quota monitor

### Eligibility, fetch, and persistence

```go
func (s *CNProviderBalanceCheckService) collectAccountProbeTargets() []accountProbeTarget
func mistralValidatedBillingTargets(cfg *config.Config, account *Account) (string, string, error)
func mistralAccountSettings(a *Account) (mode string, allowFallback bool, err error)
func (s *CNProviderQuotaService) QueryUsageForAccount(ctx context.Context, account *Account) (*CNProviderQuotaProbeResult, error)
func (s *CNProviderQuotaService) mistralQuotaProbe(ctx context.Context, account *Account, key string) (string, func(context.Context, *Account) (*CNProviderQuotaProbeResult, error), error)
func (s *CNProviderQuotaService) queryMistralQuota(probeCtx context.Context, account *Account, proxyURL, budgetURL, subURL, connectionKey string) (*CNProviderQuotaProbeResult, error)
func MistralQuotaConnectionKey(account *Account) string
```

The definitions are `C:backend/internal/service/cn_provider_balance_check_service.go:237`, `C:backend/internal/service/mistral_usage.go:46`, `C:backend/internal/service/mistral.go:161`, `C:backend/internal/service/cn_provider_quota_service.go:108`, `C:backend/internal/service/mistral_usage.go:155`, line 168, and `C:backend/internal/service/mistral.go:59`.

`mistralValidatedBillingTargets` requires an API-key account and a nonblank key. It requires HTTPS, the official Mistral hostname, no URL user information, and either no port or port 443. It validates each fixed billing endpoint against outbound URL policy. It returns a bad-request error for an invalid account or host and a forbidden error for a rejected probe URL. See `C:backend/internal/service/mistral_usage.go:46`.

`mistralAccountSettings` defaults to `vibe_http`. It accepts `vibe_http`, `vibe_acp`, and `payg`. It rejects a non-string mode, an unknown mode, or a non-boolean `allow_api_fallback`. See `C:backend/internal/service/mistral.go:161`. The periodic worker must select active official Mistral accounts in these modes even when they are unschedulable. It must skip relays without recurring errors. The planned backoff is 15 minutes after 401, 403, or 429. Manual probes bypass it. An identity change clears the delay.

`MistralQuotaConnectionKey` includes platform, account type, selected credential identity, proxy ID, and proxy connection fields at `C:backend/internal/service/mistral.go:47` and line 59. Its credential identity includes account mode. It does not include the extra field `allow_api_fallback`. The monitor identity must include that field separately. The key is derived from the identity and must not expose raw credentials or proxy secrets in logs or map keys.

`queryMistralQuota` requests budget and subscription concurrently at `C:backend/internal/service/mistral_usage.go:168`. Each request has a bounded body and the shared deadline. Cancellation returns an error. Budget and subscription parse results are handled separately at lines 221 through 230. The current result exposes only `budgetStatus` and marks credentials invalid only for either endpoint returning 401 at lines 233 through 239. Thus a budget 200 and subscription 403 can become a successful result and hide the 403. The plan preserves both statuses and both parse-validity results.

For each wallet, valid numeric budget values and an optional reset time create update fields at `C:backend/internal/service/mistral_usage.go:244`. An absent wallet in a valid budget response clears its stored fields. A valid positive budget creates a tier. A positive available budget or explicit PayG marks a wallet recovered. With no valid wallets the function returns an unsuccessful result at line 292. A missing repository capability or stale write returns without `Persisted`. Other write errors return an error. Only a saved snapshot updates the account copy and sets `Persisted` at lines 301 through 316.

The Mistral singleflight is not at `mistral_usage.go:280`. That range is wallet handling and persistence. `QueryUsageForAccount` starts the actual shared flight at `C:backend/internal/service/cn_provider_quota_service.go:123`. Its Mistral key includes `MistralQuotaConnectionKey` through `mistralQuotaProbe`. A waiting caller can cancel independently. The shared probe runs with a background timeout. The returned struct is copied shallowly at line 139. Publish the immutable observation before the flight completes.

`func (r *accountRepository) UpdateMistralQuotaSnapshot(ctx context.Context, account *service.Account, snapshot service.MistralQuotaSnapshot) (map[string]any, error)` starts at `C:backend/internal/repository/account_repo_mistral_quota.go:148`. Its transaction body starts at line 177. Recovery and scheduler synchronization must follow a successful identity-safe persisted write, not a stale or rejected write.

### Monitor provider and migration

`monitorProviders` and `probeCapableProviders` are at `C:backend/internal/service/channel_monitor_validate.go:16` and line 33. `func validateProvider(p string) error` is at line 47. `func providerSupportsProbe(p string) bool` is at line 55. `func validateCheckMode(provider, checkMode string) error` is at line 79. The latter permits `quota` for a provider without a probe adapter and rejects its `probe` and `quota_probe` modes. Register Mistral in the first map but not the second.

`func monitorAccountQuotaCapability(account *Account) error` is at `C:backend/internal/service/channel_monitor_validate.go:221`. The current default branch accepts unknown platforms. Add a Mistral branch with API-key, account-mode, and official-target checks. `validateLinkedAccount` calls it on create at `C:backend/internal/service/channel_monitor_service.go:412`. `revalidateLinkedAccount` calls it on update at line 511. Recheck current eligibility on execution because the linked account can change after validation.

The existing `243_ollama_cloud_channel_monitor_provider.sql` names `channel_monitors_provider_check` at `C:backend/migrations/243_ollama_cloud_channel_monitor_provider.sql:23` and `channel_monitor_request_templates_provider_check` at line 40. Each constraint lists the eleven existing Ent provider values. The planned new migration is `backend/migrations/253_mistral_channel_monitor_provider.sql`. It must preserve the existing values and add `mistral` to both checks. It must fail clearly when an expected check is absent.

The migration runner sorts SQL filenames at `C:backend/internal/repository/migrations_runner.go:176`. It checks the stored checksum of each applied migration at line 196 and rejects unexpected changes at line 204. Add a new migration instead of editing migration 243. The current composed tree has SQL migrations through prefix 252.

### Monitor cache and status

The quota fetcher has these existing interfaces and entry points.

```go
type monitorUsageSource interface {
    GetUsageForAccount(ctx context.Context, account *Account, force ...bool) (*UsageInfo, error)
}
type monitorCNQuotaSource interface {
    QueryUsageForAccount(ctx context.Context, account *Account) (*CNProviderQuotaProbeResult, error)
}
type monitorCNBalanceSource interface {
    QueryBalanceForAccount(ctx context.Context, account *Account) (*CNProviderBalanceResult, error)
}
type monitorAccountSource interface {
    GetByID(ctx context.Context, id int64) (*Account, error)
}
func (f *ChannelMonitorQuotaFetcher) LoadAccount(ctx context.Context, id int64) (*Account, error)
func (f *ChannelMonitorQuotaFetcher) Fetch(ctx context.Context, accountID int64) *domain.MonitorQuotaSnapshot
func (f *ChannelMonitorQuotaFetcher) fetchShared(accountID int64) *domain.MonitorQuotaSnapshot
func (f *ChannelMonitorQuotaFetcher) cachedSnapshot(accountID int64, now time.Time) (*domain.MonitorQuotaSnapshot, bool)
func (f *ChannelMonitorQuotaFetcher) storeSnapshot(accountID int64, snapshot *domain.MonitorQuotaSnapshot, expiry time.Time)
func (f *ChannelMonitorQuotaFetcher) fetchUncached(ctx context.Context, accountID int64, now time.Time) *domain.MonitorQuotaSnapshot
func (f *ChannelMonitorQuotaFetcher) fetchCNQuota(ctx context.Context, account *Account, now time.Time) *domain.MonitorQuotaSnapshot
func deriveQuotaCheckResult(snapshot *domain.MonitorQuotaSnapshot, model string, checkedAt time.Time) *CheckResult
func quotaDegradedHint(snapshot *domain.MonitorQuotaSnapshot) string
```

The interfaces are at `C:backend/internal/service/channel_monitor_quota_fetcher.go:42`. The methods start at lines 122, 131, 172, 188, 198, 204, and 371. The status helpers start at lines 647 and 678. `ChannelMonitorQuotaFetcher` owns a mutex, `map[int64]monitorQuotaCacheEntry`, and a `singleflight.Group` at line 63. Each cache entry contains only a snapshot pointer and expiry at line 76.

Currently `Fetch` returns a cache hit before loading the account. Its flight key contains only the account ID at `C:backend/internal/service/channel_monitor_quota_fetcher.go:131`. `fetchShared` checks the cache again before loading at line 172. A successful snapshot lasts five minutes. An unsuccessful snapshot lasts 60 seconds. A detached fetch has a 45 second timeout. See `C:backend/internal/service/channel_monitor_const.go:89`.

The plan loads the current Mistral account before the cache check. Its cache and flight identity must include the Mistral connection key, account mode, and `allow_api_fallback`. Recheck identity before publishing a result. Keep the existing account-ID behavior for other providers. Route Mistral to its own wallet-aware adapter instead of the default `fetchUsage` branch at `C:backend/internal/service/channel_monitor_quota_fetcher.go:221`.

`fetchCNQuota` maps unsuccessful status 401 or 403 to `CredentialInvalid` at `C:backend/internal/service/channel_monitor_quota_fetcher.go:371`. It cannot see a hidden subscription status today. The Mistral adapter must use the fresh observation, not a merge with an older stored wallet. The design calls for these results.

| Fresh observation | Monitor result |
| --- | --- |
| Either endpoint returns 401 or 403 | `failed` |
| Endpoint 429, other non-2xx, transport failure, timeout, or invalid JSON | `error` |
| Required wallet missing, stale identity, or rejected database write | `error` |
| Active lane has a positive budget and usage below 90 percent | `operational` |
| Active lane has zero budget and explicit PayG true | `operational` |
| Active lane usage is at least 90 percent | `degraded` |
| Vibe is unavailable and permitted API fallback is available | `degraded` |
| All permitted lanes have zero budget or usage of at least 100 percent without explicit PayG | `degraded` |

The intended source is `mistral_quota`. The snapshot carries `degraded_reason`. The tiers represent `vibe` for Vibe modes and `api` for PayG or enabled fallback. `quotaDegradedHint` must use the explicit Mistral reason while retaining existing behavior for other sources. `deriveQuotaCheckResult` maps invalid credentials to failed, a missing account to degraded, other failures to error, and a successful warning to degraded at `C:backend/internal/service/channel_monitor_quota_fetcher.go:647`.

The plan gives credential failures priority over other endpoint failures and wallet thresholds at `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/followup-plan-quota-mistral.md:350`. Thus a 403 and 429 pair is `failed`. A valid observation is required for each lane the selected mode can use at line 332. An absent required wallet is an error. An observed primary wallet that cannot serve the request can use an allowed observed API fallback and produce degraded status.

The scheduler intentionally differs from the monitor on unknown PayG. `mistralLane` blocks zero budget only when PayG is known and false at `C:backend/internal/service/mistral.go:215`. The monitor design treats absent PayG conservatively. Keep and test that distinction.

`ChannelMonitorService.RunCheck` requires enabled active probes at `C:backend/internal/service/channel_monitor_service.go:605`. The quota branch calls `runQuotaOnlyCheck` at line 638 and attaches the snapshot to one result. V1 is the active-monitor scope. The plan does not add V2 active refresh.

### Monitor frontend

`MonitorFormDialog.vue` declares `show: boolean` and `monitor: ChannelMonitor | null` at `C:frontend/src/components/admin/monitor/MonitorFormDialog.vue:291`. Its emits are `close` and `saved`. `providerOptions` starts at line 473. `checkModeOptions` starts at line 504 and currently disables probe modes only for Antigravity. `selectProvider(provider: Provider)` is at line 672. It clears the linked account and pins, then applies Antigravity-specific quota switching at lines 686 and 694. Extend that switching to the shared quota-only set. Switching between two quota-only providers must retain quota mode.

`MonitorFiltersBar.vue` declares `loading: boolean`, emits `reload`, `create`, `manage-templates`, and `search-input`, and defines `search`, `provider`, and `enabled` models at `C:frontend/src/components/admin/monitor/MonitorFiltersBar.vue:83`. Its provider options start at line 100. Add the Mistral option there.

`MonitorQuotaView.vue` has optional `snapshot?: MonitorQuotaSnapshot | null` at `C:frontend/src/components/common/MonitorQuotaView.vue:55`. It renders every successful tier as a progress bar at line 11. `windowI18nKeys` starts at line 72, `labelI18nKeys` at line 83, `tierRows` at line 107, `balanceRows` at line 117, and `truncatedError` at line 127. A no-budget tier needs a localized label instead of a progress bar. Show an explicit PayG label when the value is known.

`ProviderIcon.vue` uses `PROVIDER_ICONS: Record<Provider, IconData>` at `C:frontend/src/components/user/monitor/ProviderIcon.vue:38`. Its props are `provider: Provider | string` and optional `size: number`, default 20, at line 99. `iconInfo` and `fallbackText` are computed at lines 106 and 111. An existing Mistral mark is available at `C:frontend/src/components/common/PlatformIcon.vue:8`. Add a matching monitor icon entry when extending the union.

English provider labels and quota labels start at `C:frontend/src/i18n/locales/en/dashboard.ts:514` and line 534. Chinese equivalents start at `C:frontend/src/i18n/locales/zh/dashboard.ts:519` and line 539. Add matching Mistral, wallet, no-budget, and PayG labels in both locales.

## Item 10: Official billing target spec

`getUsageForAccount` first checks account access and executes a nonempty quota script at `C:backend/internal/service/account_usage_service.go:411`. With no script, a nil account, ineligible billing-probe identity, or empty `base_url` falls through to native usage at line 423. For Gemini, Antigravity, and Grok, the function computes native usage first and returns native errors at line 427. Other eligible accounts start with an empty `UsageInfo`. A nonempty recognized official target returns that value without an upstream billing probe at lines 437 through 445.

The official-domain list starts at `C:backend/internal/service/upstream_billing_probe.go:1144`. `func upstreamBillingProbeTargetIsOfficialAPI(baseURL string) bool` starts at line 1162. The recognized Mistral domain appears in that list. A blank base URL does not take the official-target short circuit in `getUsageForAccount` because the earlier native branch has already returned.

The selected change is specification only. Correct `P:.trellis/spec/backend/api-key-quota.md` to state the blank-base and native-platform conditions. Do not add a code error return. The associated specification positions are listed in `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/followup-dataflow-and-design.md:194`.

## Patch ownership anchors

- Quota script and managed keys: `P:plugins/sub2api-quota-extension/patches/quota-extension.patch:840` and line 1335.
- Quota active service branch and cell: `P:plugins/sub2api-quota-extension/patches/quota-extension.patch:1733` and line 2071.
- Quota script and refresh-key helpers: `P:plugins/sub2api-quota-extension/patches/quota-extension.patch:2745` and line 2761.
- Mistral cleanup and persistence: `P:plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch:101` and line 201.
- Mistral billing targets, snapshot, and probe: `P:plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch:574`, line 593, and line 696.
- Mistral cell and visibility: `P:plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch:76` and line 973.
- Decisions entry handlers, shared handler, and service: `P:plugins/gemini-decisions/patches/gemini-decisions.patch:68`, line 123, line 177, and line 1214.
- Candy token extraction, sender, and Anthropic sender: `P:plugins/codex-candy-eval/patches/0004-admin-channel.patch:337`, line 402, and line 662.
- Candy URL caller and shared helper patch: `P:plugins/codex-candy-eval/patches/0006-evaluation-ui.patch:2974` and `P:plugins/codex-candy-eval/patches/0007-sub2api-integration.patch:176`.

## Related specifications and source files

- `P:.trellis/spec/backend/api-key-quota.md` defines quota-script and billing-probe behavior.
- `P:.trellis/spec/backend/gemini-decisions.md` defines Decisions policy and disconnect behavior.
- `P:.trellis/spec/backend/runtime-installation.md` contains the Candy integration contract.
- `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/followup-plan-quota-mistral.md` records the Quota and Mistral plan.
- `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/followup-plan-candy-decisions.md` records the Candy and Decisions plan.
- `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/followup-dataflow-and-design.md` records the Phase B data flows and excluded alternatives.

## Caveats and not found

- Patch application is the only execution check in this census. No Go build, test, vet, run, or plugin build was run.
- The SIWC guard and frozen Go field names are locked in `followup-dataflow-and-design.md`. `cnQuotaProber` stays unchanged.
- The existing service provider map does not contain `opencode_go`. The Ent enum and frontend do contain it.
- Local source does not establish live official API acceptance of the captured Codex evaluation payload.
