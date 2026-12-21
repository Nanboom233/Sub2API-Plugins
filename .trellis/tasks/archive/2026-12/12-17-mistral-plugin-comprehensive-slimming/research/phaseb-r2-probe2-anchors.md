# Research: Phase B Round 2 Probe 2

- Query: Resolve the reversal patch geometry, census gaps, proxy test design, and browser host anchors.
- Scope: Internal source and the pinned upstream source.
- Date: 2026-12-21.

## Source and verification key

- `U` is `Wei-Shaw/sub2api` at `v0.2.30`, commit `bbdd6de93857a7c3c1a678488f9a963ba4406896`.
- `P` is this repository and its current plugin files.
- `C` is `U` with the textual hunks of all 16 current patches applied in build order.
- `M` is the existing M5 reversal hunk. `Q` is the proposed QE reversal-only change below.
- `T` is `.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming`.

Apple `patch -F 0` applied all 16 patch files to a disposable `U` copy.
It did not restore Git binary patch payloads.
The `C` line references below are to text files. The copy is not a buildable full binary-asset tree.
The browser host and the proposed Go tests were not run.
No manual Go command was run.

## 1. Reversal hunk geometry

`U:backend/internal/repository/account_repo.go:4235-4257` contains the complete original method.
Its signature is line 4238. Its SQL starts at line 4240. Its notification is at lines 4253-4255.
`P:plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch:170-180` supplies `M`.
Its three leading context lines are `U:4239-4241`. Its changed line is `U:4242`.
The M5 hunk does not include the original method signature.

`P:plugins/sub2api-quota-extension/patches/quota-extension.patch:702-787` supplies the current QE design.
It adds a wrapper, copies `*r`, clears `schedulerCache`, and moves the body to `revertProxyFallbackOnExec`.
The QE cleanup SQL at lines 718-725 checks the old origin and proxy fields.
Those two predicates cannot match after the reversal clears `proxy_fallback_origin_id`.

### A zero-collision local change

Keep the M5 SQL hunk unchanged. In QE, add the public wrapper immediately before the original method comment.
Rename the original signature at `U:4238` to `revertProxyFallbackOnExec`.
Keep its `r.sql.ExecContext` line and SQL body unchanged.
Remove the original notification at `U:4253-4255` and put it in the new wrapper.
The original receiver in the helper needs only `sql`.
Call it as `(&accountRepository{sql: exec}).revertProxyFallbackOnExec(ctx, accountID)`.
This allocates a minimal repository value. It does not copy `*r` or clear `schedulerCache`.

The wrapper selects one executor before it locks the account:

1. If `dbent.TxFromContext(ctx)` is non-nil, use its `Client()` and leave commit and rollback to the caller.
2. Otherwise call `r.client.Tx(ctx)`. For `dbent.ErrTxStarted`, use the already bound `r.sql` executor.
3. For a new transaction, defer rollback and use that transaction for the lock, reversal, and cleanup.
4. Use `scanSingleRow` on `SELECT proxy_id IS DISTINCT FROM proxy_fallback_origin_id ... FOR UPDATE`.
5. Restrict the lock to the account ID, a non-null origin, and a non-deleted row.
6. Map `sql.ErrNoRows` to `service.ErrAccountNotInFallback`.
7. Run the original reversal on the selected executor.
8. If the locked Boolean is true, clear QE state on the same executor by account ID.
9. For an owned transaction, commit before the existing best-effort notification on the base executor.
10. For a caller-owned transaction, send the notification on that transaction's executor.

`U:backend/internal/repository/sql_scan.go:18-41` closes the result before it returns.
`U:backend/internal/repository/group_repo.go:22-25` defines the two-method `sqlExecutor` interface.
`U:backend/internal/repository/proxy_restore_probe_integration_test.go:14-17,43-51` constructs a transaction-bound repository.
The `ErrTxStarted` branch must retain that exact path.

Change `clearAPIKeyQuotaStateOnProxyFallbackRevert` to match the locked account by ID after reversal.
Keep `deleted_at IS NULL`, `type = 'apikey'`, and the existing dirty-state condition.
Remove both `proxy_fallback_origin_id IS NOT NULL` and the old proxy comparison from that cleanup.
The captured Boolean supplies the comparison after reversal.

### Hunk checks

The probe made three scratch versions of the exact `U` file with the harness patch tool.
`M` contains the exact M5 replacement. `Q` contains the wrapper, signature rename, and notification move.
The prototype used `dbent.TxFromContext`, `dbent.ErrTxStarted`, the locked Boolean, and the minimal receiver.
The prototype called the QE cleanup helper by name. It did not implement the helper's changed SQL.

Python `difflib.unified_diff(..., n=3)` generated the two local diffs.
Apple `patch -C -F 0 -t` checked each diff without applying it.
`-R` checked each reverse operation. All eight checks returned exit 0.

| Input | Diff and direction | Result |
| --- | --- | --- |
| `U` | `M` forward | Pass |
| `U` | `Q` forward | Pass |
| `U+M` | `Q` forward | Pass |
| `U+Q` | `M` forward | Pass |
| `U+M` | `M` reverse | Pass |
| `U+Q` | `Q` reverse | Pass |
| `U+M+Q` | `Q` reverse | Pass |
| `U+M+Q` | `M` reverse | Pass |

For this prototype, M has `@@ -4239,7 +4239,9 @@`.
Q has `@@ -4232,10 +4232,58 @@` and `@@ -4250,9 +4298,6 @@`.
The Q signature hunk ends with the three unchanged lines `U:4239-4241`.
The Q notification hunk starts after the M5 hunk ends at `U:4245`.
Thus the overlapping context stays unchanged in both directions.

These checks cover only the reversal hunks, not every M5 or QE hunk.
They do not prove Go compilation, actual database locking, or the complete QE patch order.
The prototype assumes a non-nil `r.client` when no context transaction exists.
The old method can run with only `r.sql`; an arbitrary `sqlExecutor` has no transaction constructor.
Preserve any supported SQL-only caller and provide a transaction-capable executor before relying on the row lock.

## 2. Census anchors

### Channel monitor request types

`C:backend/internal/handler/admin/channel_monitor_handler.go:41-86` defines both private request types.
The `Create` handler binds a request-local value at lines 323-326.
The `Update` handler binds a request-local value at lines 422-429.
Both pass their fields into service parameters. They are handler input types, not stored domain objects.

```go
type channelMonitorCreateRequest struct {
	Name             string            `json:"name" binding:"required,max=100"`
	Provider         string            `json:"provider" binding:"required,oneof=openai anthropic gemini grok antigravity kimi zhipu deepseek minimax opencode_go ollama_cloud mistral"`
	APIMode          string            `json:"api_mode" binding:"omitempty,oneof=chat_completions responses"`
	Endpoint         string            `json:"endpoint" binding:"omitempty,max=500"`
	APIKey           string            `json:"api_key" binding:"omitempty,max=2000"`
	PrimaryModel     string            `json:"primary_model" binding:"max=200"`
	ExtraModels      []string          `json:"extra_models"`
	GroupName        string            `json:"group_name" binding:"max=100"`
	Enabled          *bool             `json:"enabled"`
	IntervalSeconds  int               `json:"interval_seconds" binding:"required,min=15,max=3600"`
	JitterSeconds    int               `json:"jitter_seconds" binding:"omitempty,min=0,max=3585"`
	TemplateID       *int64            `json:"template_id"`
	ExtraHeaders     map[string]string `json:"extra_headers"`
	BodyOverrideMode string            `json:"body_override_mode" binding:"omitempty,oneof=off merge replace"`
	BodyOverride     map[string]any    `json:"body_override"`
	CheckMode        string            `json:"check_mode" binding:"omitempty,oneof=probe quota quota_probe"`
	AccountID        *int64            `json:"account_id"`
}

type channelMonitorUpdateRequest struct {
	Name             *string            `json:"name" binding:"omitempty,max=100"`
	Provider         *string            `json:"provider" binding:"omitempty,oneof=openai anthropic gemini grok antigravity kimi zhipu deepseek minimax opencode_go ollama_cloud mistral"`
	APIMode          *string            `json:"api_mode" binding:"omitempty,oneof=chat_completions responses"`
	Endpoint         *string            `json:"endpoint" binding:"omitempty,max=500"`
	APIKey           *string            `json:"api_key" binding:"omitempty,max=2000"`
	PrimaryModel     *string            `json:"primary_model" binding:"omitempty,max=200"`
	ExtraModels      *[]string          `json:"extra_models"`
	GroupName        *string            `json:"group_name" binding:"omitempty,max=100"`
	Enabled          *bool              `json:"enabled"`
	IntervalSeconds  *int               `json:"interval_seconds" binding:"omitempty,min=15,max=3600"`
	JitterSeconds    *int               `json:"jitter_seconds" binding:"omitempty,min=0,max=3585"`
	TemplateID       *int64             `json:"template_id"`
	ClearTemplate    bool               `json:"clear_template"`
	ExtraHeaders     *map[string]string `json:"extra_headers"`
	BodyOverrideMode *string            `json:"body_override_mode" binding:"omitempty,oneof=off merge replace"`
	BodyOverride     *map[string]any    `json:"body_override"`
	CheckMode        *string            `json:"check_mode" binding:"omitempty,oneof=probe quota quota_probe"`
	AccountID        *int64             `json:"account_id"`
}
```

For update, a nil `CheckMode` or `AccountID` means no change.
An `AccountID` pointer to zero clears the association. `ClearTemplate` clears the template regardless of `TemplateID`.

### Quota fetcher and parser

All anchors in this subsection use `C:backend/internal/service/channel_monitor_quota_fetcher.go`.

| Line | Current declaration |
| --- | --- |
| 131 | `func mistralMonitorQuotaIdentityKey(account *Account) string` |
| 148 | `func (f *ChannelMonitorQuotaFetcher) Fetch(ctx context.Context, accountID int64) *domain.MonitorQuotaSnapshot` |
| 194 | `func (f *ChannelMonitorQuotaFetcher) fetchShared(accountID int64) *domain.MonitorQuotaSnapshot` |
| 198 | `func (f *ChannelMonitorQuotaFetcher) fetchSharedWithAccount(accountID int64, identityKey string, preloaded *Account, preloadErr error) *domain.MonitorQuotaSnapshot` |
| 229 | `func (f *ChannelMonitorQuotaFetcher) cachedSnapshot(accountID int64, now time.Time, identityKey ...string) (*domain.MonitorQuotaSnapshot, bool)` |
| 243 | `func (f *ChannelMonitorQuotaFetcher) storeSnapshot(accountID int64, snapshot *domain.MonitorQuotaSnapshot, expiry time.Time, identityKey ...string)` |
| 253 | `func (f *ChannelMonitorQuotaFetcher) fetchUncached(ctx context.Context, accountID int64, now time.Time) *domain.MonitorQuotaSnapshot` |
| 270 | `func (f *ChannelMonitorQuotaFetcher) fetchUncachedForLoadedAccount(ctx context.Context, account *Account, now time.Time) *domain.MonitorQuotaSnapshot` |
| 643 | `func (f *ChannelMonitorQuotaFetcher) fetchMistralQuota(ctx context.Context, account *Account, now time.Time) *domain.MonitorQuotaSnapshot` |
| 882 | `func quotaDegradedHint(snapshot *domain.MonitorQuotaSnapshot) string` |

`Fetch` loads before cache lookup at lines 159-168 and starts `DoChan` at lines 173-179.
The inner flight rechecks the cache and uses an independent timeout at lines 198-203.
Its reload at lines 219-225 currently returns the stale snapshot on failed identity validation.
The upstream test calls `fetchShared(13)` and `fetchShared(14)` at `C:channel_monitor_quota_fetcher_test.go:609,630`.
It calls `fetchUncached(ctx, 77, now)` at line 779.

The proposed `mistralParseOfficialAccount(*Account) (string, bool, error)` does not exist in `C`.
`C:mistral_usage.go:45-56` currently calls `mistralAccountSettings` inside `mistralOfficialAccountEligible`.
`C:mistral.go:161-187` validates the mode and `allow_api_fallback`.
`fetchMistralQuota` calls eligibility at line 645 and then calls settings again at line 651.
The current fetcher therefore repeats the settings parse for an eligible Mistral account.

To remove that repetition, pass the parser's `mode`, `allowFallback`, and error from the load owner to `fetchMistralQuota`.
The adapter uses `mode` at lines 737-752 and `allowFallback` at lines 759-766.
The flight must retain those values with the exact loaded account, including an explicit failed preload.
A `...*Account` tail carries neither parsed value. A complete signature must specify how both values cross the flight boundary.
An anonymous callback or anonymous value can carry them without a new named type, but that interface is not yet verified.

The independent network owner has another validation boundary.
`C:cn_provider_quota_service.go:110-123` calls `mistralQuotaProbe` for Mistral.
`C:mistral_usage.go:180-188` calls `mistralValidatedBillingTargets` before outbound access.
That function calls `mistralOfficialAccountEligible` at lines 62-70 and checks the outbound URL at lines 76-79.
Passing the fetcher's values to its adapter alone removes the duplicate fetcher parse.
It does not make the entire `Fetch` to network path parse the same account only once.
A global one-parse claim needs a compatible data path through `monitorCNQuotaSource` and must retain outbound URL validation.
The pre-publication reload is a separate account load and needs its own validation.

### Worker and test helpers

`C:backend/internal/service/cn_provider_balance_check_service.go` contains these exact declarations:

| Line | Declaration |
| --- | --- |
| 296 | `func (s *CNProviderBalanceCheckService) mistralBackoffAllows(accountID int64, connectionKey string, now time.Time) bool` |
| 309 | `func (s *CNProviderBalanceCheckService) recordMistralBackoff(accountID int64, connectionKey string, until time.Time)` |
| 322 | `func (s *CNProviderBalanceCheckService) clearMistralBackoff(accountID int64)` |
| 329 | `func (s *CNProviderBalanceCheckService) pruneMistralBackoff(activeIDs map[int64]struct{}, now time.Time)` |
| 345 | `func shouldBackoffMistralProbe(result *CNProviderQuotaProbeResult) bool` |
| 358 | `func (s *CNProviderBalanceCheckService) checkMistral(ctx context.Context, account *Account, _ float64) cnBalanceCheckOutcome` |

`P:plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go:62-74` defines `mistralSvcRepo`.
Its fields are the embedded `AccountRepository`, `mu sync.Mutex`, `holds map[string]time.Time`, and `limited time.Time`.
The remaining fields are `snapshot MistralQuotaSnapshot`, `resets int`, `quotaWipe int`, and `accounts map[int64]*Account`.
It also has `listByPlatform map[string][]Account` and two callbacks.
Their types are `onGetByID func(int64) (*Account, error)` and `onUpdateSnapshot func(*Account, MistralQuotaSnapshot) (map[string]any, error)`.
Its methods are `GetByID` at line 76, `ListByPlatform` at 98, `SetModelRateLimit` at 110, and `SetRateLimited` at 120.
The remaining methods are `UpdateMistralQuotaSnapshot` at 125, `ResetQuotaUsedAndClearRateLimitCooldown` at 152, and `ClearMistralQuotaState` at 157.

`P:plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:1403-1419` defines `newDecisionsDrainScenario`.
It accepts `t *testing.T`, `systemOne bool`, `timeoutSeconds int`, `status int`, and `respBody string`.
It returns `env *cachedBillingEnv`, `upstream *decisionsHandlerUpstream`, `slots *decisionsSlotTracker`, and `logs *observer.ObservedLogs`.
It also returns `received chan struct{}`, `release chan struct{}`, `attemptCanceled *atomic.Bool`, and `policyCalls *atomic.Int32`.
Its last return is `serve func(context.Context) (<-chan struct{}, *httptest.ResponseRecorder, *gin.Context)`.
The handler closure starts at line 1471.

`P:plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:511` defines the local `runCase` closure.
Its parameters are `t *testing.T, body string, official bool, fallbackEnabled bool, customize func(*Account)`.
It returns `(*decisionsPolicyRepo, *gin.Context, *httptest.ResponseRecorder, int, time.Time, time.Time, error)`.

### PostgreSQL text array

`C:backend/internal/repository/account_repo.go:32,77-85` imports `github.com/lib/pq` and defines `apiKeyQuotaSQLTextArray`.
`C:backend/internal/repository/proxy_repo.go:3-17` does not currently import `pq`.
`U:backend/go.mod:7,34` already requires `go-sqlmock v1.5.2` and `github.com/lib/pq v1.10.9`.
`C:backend/internal/service/account_upstream_quota.go:36-54` builds the non-nil managed key slice from 13 keys.

`pq.StringArray(service.APIKeyQuotaManagedExtraKeys).Value()` returns a PostgreSQL array string for this slice.
`github.com/lib/pq@v1.10.9/array.go:663-683` returns a string for a non-nil slice and nil for a nil slice.
The same library quotes array elements and escapes double quotes and backslashes at lines 754-765.
For the current identifier-only keys, double SQL single quotes in the returned string and add a `::text[]` cast.
This keeps the production query at two bound arguments and requires no Mistral helper import.
If future keys can contain backslashes, account for PostgreSQL string-literal escaping as well.
Existing QE assertions that search for each SQL fragment `'key'` must change for the library's array-literal representation.

For the current non-nil key slice, the core expression has this form:

```go
value, err := pq.StringArray(service.APIKeyQuotaManagedExtraKeys).Value()
if err != nil {
	return err
}
arrayLiteral := "'" + strings.ReplaceAll(value.(string), "'", "''") + "'::text[]"
```

## 3. Proxy-path test doubles and limits

`U:backend/internal/repository/proxy_repo_upstream_billing_probe_test.go:19-87` uses `sqlmock.New()` with an Ent client.
It asserts begin, SQL, outbox, commit, and rollback on the real `repo.Update` path.
`P:plugins/sub2api-mistral-provider/tests/test_account_repo_mistral_quota_test.go:26-32` already builds a proxy repository with this pattern.
`P:plugins/sub2api-quota-extension/tests/test_account_repo_quota_test.go:425-430` already uses `sqlmock.QueryMatcherFunc` to capture SQL.
`U:backend/go.mod:7` already supplies `sqlmock v1.5.2`.
`sqlmock.ExpectedQuery.RowsWillBeClosed()` exists at the installed module's `expectations.go:158-161`.
`ExpectationsWereMet` checks that flag at `sqlmock.go:187-208`.

The other existing doubles do not supply the required behavior.
`U:server_timing_sql_test.go:22-35,49-66,104-135` has a connector and transaction, but fixed one-column `"value"` rows.
Its transaction has no observable commit or rollback state.
`U:account_repo_temp_unsched_test.go:424-441` captures only the last query and delegates to one database.
`recordingSQLExecutor` at lines 453-474 always returns `sql.ErrNoRows` from `QueryContext`.
`U:account_repo_test.go:65-86,101-120` supplies a parameter-limit driver, not programmable returned IDs.

`U:proxy_repo.go:224-263` returns host query IDs from `invalidateProxyProbeSnapshots`.
M5 adds a Mistral query before that host query at `P:0005-quota-account-policy.patch:500-531,551-564`.
QE adds its query after the host rows close at `P:quota-extension.patch:876-931`.
`U:proxy_repo.go:701-725` makes `sweepOneExpiredProxy` own the transaction when possible.
The no-switch branch calls the real invalidation and the outbox at lines 751-759.
The switch branch closes returned rows at lines 791-808 before it returns their IDs.

The current tests do not establish the real union.
MP appends IDs manually at `P:test_account_repo_mistral_quota_test.go:222-233`.
QE sorts an explicitly constructed union at `P:test_account_repo_quota_test.go:439-455`.
Both bypass the full public transaction in those assertions.

### Candidate for optional unrelated account updates

Stock `sqlmock` has no optional expectation in its `Sqlmock` interface.
Its unordered query matcher sees actual SQL before it checks arguments and returns rows.
See installed `go-sqlmock@v1.5.2/sqlmock_go18.go:198-255,281-336`.
The following is a source-based candidate. It has not been compiled or run.

1. Give each plugin test one closure-backed `sqlmock.QueryMatcherFunc`. Do not add a named Go type.
2. Use one pending query expectation and one pending exec expectation. Use unique expectation labels.
3. On the first match for a label, check the actual SQL and set that expectation's rows or result.
4. Register the next expectation of the same operation inside the matcher. Make the second matcher call for that label idempotent.
5. Require exactly one host query and exactly one query for the test's own plugin.
6. Permit at most one other `UPDATE accounts ... WHERE proxy_id = $1 ... RETURNING id` query.
7. Do not name, import, or inspect the other plugin. Reject any other unexpected SQL.
8. Return `[41, 42]` from the owned query, `[42, 99]` from the host query, and `[99]` from the optional query.
9. Call `invalidateProxyProbeSnapshots` and assert its returned IDs contain exactly `[41, 42, 99]`.
10. Call `sweepOneExpiredProxy` for the no-switch case. Assert the outbox payload is `[41, 42, 99]` and occurs after all updates.
11. Inject an owned-query or outbox error. Assert the error and the real transaction rollback.
12. Apply `RowsWillBeClosed` to each real query. Check all expectations after the operation.

The test can use unordered expectations for the dynamic operation slots and record query and outbox order in the closure.
After the method returns, consume the two unused sentinel expectations with test-only dummy operations.
Then call `ExpectationsWereMet`. The dummy operations do not add IDs to the method's result.
Keep the test single-threaded. The matcher can run twice for one accepted operation.

This candidate relies on appending expectations from a matcher while `sqlmock` scans its expectation slice.
The inspected implementation permits that sequence, but the public API does not promise it.
`RowsWillBeClosed` checks closure by the final assertion. It does not itself prove closure before the next SQL call.
A working test must also establish that timing with an appropriate real transaction or a supported observable driver.
Until those checks run, F9 remains open.
The two upstream ordered mocks at `U:proxy_repo_upstream_billing_probe_test.go:19-87` still expect only the host query.
`P:tests/support.py:54-69` filters test names but compiles the package's existing test files.

`U:integration_harness_test.go:1,28-34,54-91` has an existing PostgreSQL and Redis container harness.
Its `integration` build tag excludes it from the plugin runner's `unit` build.
It can provide separate real-database evidence, but it does not by itself solve both standalone unit builds.

## 4. Browser host and frontend anchors

### Exact build and same-origin host

`C:frontend/vite.config.ts:102-104` sets `outDir: '../backend/internal/web/dist'` and `emptyOutDir: true`.
Thus the built SPA directory is `backend/internal/web/dist` relative to the source root.
`P:scripts/build.py:180-188` removes `GOOS`, `GOARCH`, and `CGO_ENABLED` from the frontend build environment.
It sets `PYTHONDONTWRITEBYTECODE=1`, disables Corepack prompts and auto-pin, and sets `COREPACK_ENABLE_PROJECT_SPEC=0`.
`P:scripts/build.py:229-235` reads `frontend/package.json`'s `pnpm` object into `settings`.
It adds `ignoreScripts=False`, `dangerouslyAllowAllBuilds=True`, and `strictPeerDependencies=False`.
It writes that object as JSON plus a newline to `frontend/pnpm-workspace.yaml` before the frozen install.
`P:scripts/build.py:22,234-236` uses `pnpm@12.16.1`, then builds the frontend.

The existing build entry compiles with the `embed` tag at `P:scripts/build.py:199-204`.
`C:backend/internal/web/embed_on.go:1,29-30` embeds `all:dist`.
Its middleware serves the built SPA and history fallback at lines 86-105.
It bypasses `/codex-eval` and `/codex-eval/` at lines 362-365.
The normal router registers both paths at `C:backend/internal/server/router.go:116-119`.
The handler returns `codexeval.Page()` with same-origin frame and CSP headers at `C:backend/internal/handler/admin/account_codex_eval_handler.go:18-22`.

For the later browser check, use the candidate binary from the approved build entry.
Start normal server mode on `127.0.0.1:<port>` with an isolated configured PostgreSQL and Redis.
The same listener then serves the embedded SPA and the actual `codexeval.Page()` bytes.
Intercept only the requested API fixtures on that origin.
`C:backend/cmd/server/main.go:78-95,98-110` shows that first-run setup mode does not register the normal route.
The assembled page and normal server were not exercised in this probe.

### Exact `codexeval.Page()` assembly

`C:backend/internal/codexeval/web.go:10-64` embeds `web/ui.html`, `style.css`, and `theme.css`.
It embeds vendor files `markdown-it.min.js`, `markdown-it-cjk-friendly.min.js`, `texmath.js`, `temml.min.js`, and `temml.css`.
It embeds `storage.js`, `credentials.js`, `app.js`, `catalog.js`, `components.js`, `candy.js`, and `siwc.js`.
It also embeds `fingerprint.js`, `pelican.js`, and `inspection.js`.

At lines 66-70 it serializes the fingerprint request count and aliases into `/*FINGERPRINT_CONFIG*/{}`.
It serializes `pelicanVariants` into `/*PELICAN_VARIANTS*/[]`.
`C:fingerprint_detector.go:572-577` embeds the license and sets the request count to 3.
`C:fingerprint.go:63` supplies the aliases. `C:pelican.go:14-34` supplies the variants.

`web.go:71-90` replaces `/*APP_STYLES*/` with Temml CSS, theme CSS, and app CSS in that order.
It replaces `<!--PLUGIN_VERSION-->`, escaped `<!--CANDY_PROMPT-->`, and `<!--FINGERPRINT_LICENSE-->`.
It replaces each script placeholder with its embedded source, including the two configured scripts.
`Page()` returns the assembled `uiHTML` at line 93.
Serving `web/ui.html` alone omits those replacements.

### Account batch state

All anchors in this subsection use `C:frontend/src/views/admin/AccountsView.vue` unless stated otherwise.
The component passes the three batch props and `queueBatchedUsage` at lines 328-337.
The exact declarations at lines 791-800 are:

```ts
const usageBatchByAccountId = ref<Record<string, AccountUsageInfo | null>>({})
const usageBatchErrorByAccountId = ref<Record<string, string | null>>({})
const usageBatchLoadingByAccountId = ref<Record<string, boolean>>({})
const usageBatchRequestTokenByAccountId = ref<Record<string, number>>({})
const usageBatchCache = new Map<number, { data: AccountUsageInfo; ts: number; refreshKey: string }>()
const USAGE_BATCH_CACHE_TTL = 5 * 60 * 1000
const pendingUsageBatchIds = new Set<number>()
let usageBatchFlushTimer: ReturnType<typeof setTimeout> | null = null
let queuedUsageBatchForce = false
let usageBatchRequestToken = 0
```

`flushQueuedUsageBatch` starts at line 847. It takes and clears `pendingUsageBatchIds` at lines 849-853.
It captures per-account tokens at lines 857-860 and reads `result.usage` and `result.errors` at lines 865-866.
The token and refresh-key guards are at lines 872-878 and 896-902.
`queueBatchedUsage` starts at line 912. It checks the cache at lines 920-927 and queues IDs at lines 935-945.
The accounts watcher filters four state maps at lines 1435-1449. Unmount clears pending IDs at lines 2682-2688.

`C:frontend/src/components/account/AccountUsageCell.vue:870-895` owns `loading`, `error`, `usageInfo`, and `scriptErrorText`.
`requestParentBatchUsage` and `syncManagedUsageState` are at lines 1648-1658.
Mount and prop watchers are at lines 1973-2033. The refresh-key watcher is at lines 2035-2056.
Those anchors distinguish parent batch state from the cell's local state.

## Related specifications

- `.trellis/spec/backend/api-key-quota.md` defines quota behavior and proxy cleanup ownership.
- `.trellis/spec/backend/runtime-installation.md` defines the embedded evaluation page contract.
- `.trellis/spec/backend/gemini-decisions.md` defines the Decisions behavior.
- `.trellis/spec/frontend/hook-guidelines.md` and `state-management.md` define frontend request and state rules.

## Caveats / Not Found

- The reversal proof covers the named local hunks only. The QE cleanup change and full patch set still need verification.
- The proof prototype does not resolve an arbitrary SQL-only repository with no transaction-capable client.
- The literal end-to-end one-parse-per-load claim is not established across the independent network validation boundary.
- The optional-query `sqlmock` design is uncompiled. It does not yet prove row-close timing before the next statement.
- The same-origin browser host needs the candidate binary, normal configuration, PostgreSQL, and Redis.
- The disposable textual tree lacks Git binary payloads and cannot establish the page's rendered output.
