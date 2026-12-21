# Phase B Frozen Dataflow, Abstraction Census, and Contract: v0.2.30 Audit Follow-Up

- Scope: Accepted audit follow-up items 1, 2, 3, 4, 5, 6, 7, 8a, 8b, and 10 inside `.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming`, revised for Stage 2 Round 2 to close Gate 2 R1 findings `F1`–`F10`.
- Prerequisite baseline: Phase A (Mistral 75 -> 61 types, PATH-first ACP, nested `extra.mistral_usage_snapshot`, `v0.2.30` rebase, 31 verified tracked files) stays intact. Its frozen contract remains in `research/dataflow-and-abstraction-design.md`.
- Notation: `U:path:line` = clean `v0.2.30` (`<tmp>/v0230`), `C:path:line` = `v0.2.30` + current 16 active patches (`<tmp>/composed`), `P:path:line` = workspace or submodule file.
- Supporting evidence: `research/phaseb-r2-plan-evidence.md`, `research/phaseb-r2-probe2-anchors.md`, `research/followup-census-anchors.md`, `research/followup-f245-evidence.md`, `research/followup-plan-quota-mistral.md`, `research/followup-plan-candy-decisions.md`, `research/v0230-audit-decisions.md`.
- Hook-budget manifest exception (`SKILL.md` §3.5, explicitly surfaced for user approval): Both `implement.jsonl` and `check.jsonl` inline 17 core entries (`126,685 B` / `126,640 B` wrapped against the `131,072 B` cap, `4,387 B` headroom, `0` truncations). All remaining large specs (`backend/runtime-installation.md` 22 KB, `backend/gemini-decisions.md` 25 KB, `backend/minimal-linux-delivery.md` 32 KB) and every `research/*.md` file (~250 KB total) are completely indexed in `research/slimming-evidence.md` and read directly from disk.
- Excluded or deferred items (zero active instructions anywhere in this task):
  - Item 1 Route 1 (backend quota takeover) — rejected by user.
  - Item 1 Option D (Mistral read-side host guard) — rejected by user.
  - Item 6 `backend/internal/config/config.go:1177` comment hunk — omitted to avoid needless overlap with `M1:1`.
  - Item 7 OpenAI request-body stripping (3 undocumented Codex internal fields) — rejected by user (Item 7 is strictly request headers and SIWC state gating).
  - Item 8a `cnQuotaProber` interface extension and upstream test-double edits — rejected by user (worker calls existing `cnQuotaProber.QueryUsage`).
  - Item 8b `probe` and `quota_probe` modes — omitted (`quota`-only V1 scope).
  - Item 9 Candy upstream `v0.4.8` — deferred to a later separate two-parent merge.
  - Item 10 Direction B (backend error return) — rejected by user (Fix A spec-only selected).
  - Item 11 Mistral reset all-model-rate-limits — unchanged existing design.
  - Items 5 and 7 extra Go wrapper tests invoking upstream Go test functions — rejected by user.
  - Unchanged upstream `proxy_repo_upstream_billing_probe_test.go:26-39,66-78` edits — NOT edited (`R1`), documented explicitly as a known upstream strict-order SQL-mock conflict while preserving independent `M5` and `QE` proxy ownership (`R3`/`R9`).
- Round 2 plan revisions requiring user approval before Round 2 execution: (1) B3/R9 atomic single-`UPDATE` `UpdateCredentials`, locked post-reversal `RevertProxyFallback` via direct `sqlExecutor` (zero repo copy), and documented 2-test `proxy_repo_upstream_billing_probe_test.go` conflict boundary; (2) B1/R2/R4/R6 restoring unchanged `UpstreamQuotaUsage.vue` props, rendering visible script heading/loading/transport error in `AccountUsageCell.vue`, invalidating stale settled batch values via existing `usageBatchCache.refreshKey` + request token, and narrowing `buildGeminiNativeUsageRefreshKey` (removing unread `extra`); (3) B5/R11 pre-dispatch client disconnect checks; (4) B6/R12 removing dead caller `Accept` copy on official OpenAI API keys; (5) B7–B8/R14–R18 mixed-endpoint/save-error observation preservation, non-null JSON object validation, single real `ChannelMonitorQuotaFetcher` path + uncached stale-identity error, Mistral-only wrapped error text in `MonitorQuotaView.vue`, and 12-provider + >15-account overflow scope; (6) Section 5 topic-boundary paragraph splits (`<= 6` sentences per paragraph, zero wording changes) in 3 backend specs.

---

## 1. End-to-End Data-Flow Completeness (All 9 Flows)

### Flow B1 — Item 1 (Route 2, QE + M6): Independent Native and Script Account Cell Observations

| Dimension | Exact verified specification and primary-source anchors |
| --- | --- |
| Sources | (1) Active script usage: `GET /api/v1/admin/accounts/:id/usage` (`C:backend/internal/server/routes/admin.go:425`, `C:backend/internal/handler/admin/account_handler.go:2573`) or batch `POST /api/v1/admin/accounts/usage/batch` (`C:frontend/src/api/admin/accounts.ts:395`). (2) Native multi-protocol/CN/Mistral quota: `/api/v1/admin/cn-providers/accounts/:id/quota` (`C:frontend/src/components/account/MistralQuotaCell.vue:103`, `CNProviderQuotaCell.vue:188`, `CNProviderBalanceCell.vue:157`). (3) Ollama Cloud: top-level `account.ollama_cloud_usage` (`C:frontend/src/components/account/OllamaCloudUsageCell.vue:97,151`, `C:frontend/src/types/index.ts:1292`, `C:backend/internal/handler/dto/types.go:224`). (4) Official Gemini API-key local passive usage (new branch): `GET /api/v1/admin/accounts/:id/usage?source=passive` (`C:frontend/src/api/admin/accounts.ts:379`, `C:backend/internal/handler/admin/account_handler.go:2573`, scoped route `C:backend/internal/handler/admin/custom_admin_key_statistics.go:146`). |
| Transformations | (1) Active path runs `getUsageForAccount` (`C:backend/internal/service/account_usage_service.go:411`), executes `quota_script` first, persists `apikey_quota_*`, returns `*UsageInfo`. (2) Passive path runs `GetPassiveUsage` -> `getPassiveUsageForAccount` (`:705,:714`): retains Anthropic OAuth/setup-token branch, adds official Gemini API-key branch applying `scopedAccountAccess(..., parent=true)` (matching active `:412` for both HTTP and non-HTTP callers) and calling `getGeminiUsage` (`:1146`, local config + DB logs only, zero HTTP, zero script, zero `tryClearRecoverableAccountError` `:468` write). (3) Frontend `AccountUsageCell.vue`: removes only `hasQuotaScript` exclusion from `showUsageWindows` (`:893`), keeps `shouldFetchUsage` (`:910`) and `AccountsView` batch eligibility (`AccountsView.vue:810`) independent. |
| Storage and wire format | Active and passive HTTP JSON use unchanged `UsageInfo` (`C:backend/internal/service/account_usage_service.go:224`). Restricted admins pass through `scopedUsageDTO` (`C:backend/internal/handler/admin/custom_admin_key_statistics.go:160`). Script cache key (`C:frontend/src/utils/accountUsageRefresh.ts:76,122`) omits Gemini `native_usage` so `last_used_at` never reruns scripts. Dedicated `buildGeminiNativeUsageRefreshKey` derives the local Gemini passive key from existing tier and `last_used_at` inputs (`:80`). |
| Owning boundaries | Quota owns `AccountUsageCell.vue` layout/script/Gemini-passive state, `AccountsView.vue` batch-cache invalidation (`queueBatchedUsage` `:912` / `handleAccountUsageLoaded` `:842` / `flushQueuedUsageBatch` `:847`), `OllamaCloudUsageCell.vue` `hideEmptyPlaceholder` prop, `accountUsageRefresh.ts`, and `account_usage_service.go:714`. `UpstreamQuotaUsage.vue` keeps its unchanged Phase A props (`usage: AccountUsageInfo` required, `showError`, `balanceClass`; zero added props, preserving `QuotaScriptEditor.vue:79,105`). M6 owns `MistralQuotaCell` mount guard (`P:plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch:76`) using existing `cnQuotaCellVisible` (`C:frontend/src/components/account/AccountUsageCell.vue:936`, `credentialsBuilder.ts:708`). Zero cross-plugin imports or platform checks. |
| Consumers | (1) Native branch (`:517` multi-protocol/CN/Mistral/Ollama, `:557` Gemini reading separate native state when scripted). (2) Script sibling block rendered by `AccountUsageCell.vue` when `hasQuotaScript`: displays visible text heading `t('admin.accounts.quotaScript.label')` ("Custom quota script" / "自定义额度脚本") once above every nonempty script result or script error (keeping native upstream label unchanged); renders dedicated visible script pending wait skeleton (separate from the result-only block) while suppressing the empty dash during script loading; mounts `UpstreamQuotaUsage` only when `usageInfo` exists with `:show-error="!error"`, and renders script transport `error` directly in the parent sibling block whenever `error` is set (whether `usageInfo` is null or non-null, so current transport errors always outrank stale `usageInfo.error`). (3) Common local owner rendering local stats (`:718`) and local quota bars (`:752`) ONCE (suppressing former `:605,:637` and unreachable `AccountQuotaInfo` branch `:710,:817`). (4) Single empty placeholder rendered iff no native data/reason, script data/error/loading, local data, or local loading is visible. |
| Ordering and branches | (1) No-script accounts: unchanged generic/native branches. (2) Scripted official Mistral: native `MistralQuotaCell` (`cnQuotaCellVisible == true`) + script sibling + single local block. (3) Scripted relay Mistral: `cnQuotaCellVisible == false` skips `MistralQuotaCell` -> falls through to `:548` generic CN dash, suppressed by Quota when script/local/loading is visible. (4) Scripted Ollama: keeps `eligibleReasonLabel` (`OllamaCloudUsageCell.vue:78,138`), hides reasonless dash (`:84`) via `hideEmptyPlaceholder` when sibling is visible. (5) Scripted official Gemini API-key: native branch renders separate passive `getGeminiUsage` result (never derives unlimited from script or unfinished/failed native fetch) + script sibling renders active script result. (6) Scripted Kimi/CN/OpenCode: native CN cell + script sibling + single local block. |
| Async and cancellation | One stable `rootRef` (`:869`) wraps both branches for `IntersectionObserver` (`attachVisibilityObserver` `:1679`, `detachVisibilityObserver` `:1674`, watchers `:1928,:1940`). Script active/batch state keeps `usageRequest` seq, `usageRefreshKey` (`:990`), `syncManagedUsageState` (`:1603`), `loadUsage` (`:1642`, clearing `pendingAutoLoad` and `pendingAutoLoadSource` at entry before early returns while `flushPendingAutoLoad` captures the original source first, so mobile offscreen script save and manual refresh never replay a second request on viewport entry while independent `pendingGeminiNativeAutoLoad` stays intact), and idiomatic `try/catch/finally` completion guards (`isCurrent()`). **Stale batch invalidation (`AccountsView.vue:842,847,912`, zero second batch key map, zero second invalidation watcher, zero callback option)**: every successful write to `usageBatchByAccountId` (`handleAccountUsageLoaded` AND `flushQueuedUsageBatch`) records `{ data, ts, refreshKey }` in existing `usageBatchCache`. On script removal, `AccountUsageCell.vue` calls `requestBatchedUsage` BEFORE its child eligibility early exits (`:1648-1650,:2035-2045`). At the top of `queueBatchedUsage(account, options)` — BEFORE the parent eligibility early return (`:913-914`) — compare `cached = usageBatchCache.get(account.id)` against `currentKey = buildAccountUsageRefreshKey(account)` for BOTH forced and non-forced calls (covering remounts too): if `!cached || cached.refreshKey !== currentKey` (mismatch or missing metadata after first call / error-only reply), clear `usageBatchByAccountId[id]`, `usageBatchErrorByAccountId[id]`, and `usageBatchLoadingByAccountId[id]`, advance `usageBatchRequestTokenByAccountId[id]`, and delete `account.id` from `pendingUsageBatchIds`. On matching-key `options?.force` manual refresh, keep `usageBatchByAccountId[id]` and set `cached.ts = 0` (preserving `cached.refreshKey`). Native Gemini passive state uses only its dedicated refs (result, loading, error, seq, nativeRefreshKey — zero dead local `Map` or `lastGeminiNativeAccountId`) and scoped watcher (`hook-guidelines.md:54`, `state-management.md:79`), rejecting stale replies by account, nativeRefreshKey, and seq, and clearing when the account ceases to qualify or unmounts (`unmounted`). |
| Error propagation and transitions | Script execution errors arrive in `UsageInfo.error` (`UpstreamQuotaUsage.vue:18`). Script single/batch transport errors render directly in the parent script sibling block whenever `error` is set (passing `:show-error="!error"` to `UpstreamQuotaUsage` when `usageInfo` is non-null) so current transport errors always outrank stale `usageInfo.error` without leaking into native Gemini state. Native Gemini passive errors stay inside the native Gemini block. A script failure never triggers a remote fallback or passive Gemini request. |

### Flow B2 — Item 2 (Candy `B1`, `0006` + `0007`): Shared Embedded URL Helper

| Dimension | Exact verified specification and primary-source anchors |
| --- | --- |
| Source | Callers: `CustomPageView.vue:96,245` (5 args, stored menu URL) and `CodexEvalView.vue:23` (`P:plugins/codex-candy-eval/patches/0006-evaluation-ui.patch:2974`, passes `'/codex-eval', undefined, undefined, theme, locale, true`). |
| Transformation | `buildEmbeddedUrl(baseUrl, userId?, authToken?, theme = 'light', lang?, allowRootRelative = false)` (`C:frontend/src/utils/embedded-url.ts:16`, `P:plugins/codex-candy-eval/patches/0007-sub2api-integration.patch:172`). |
| Storage and wire format | URL string preserving exact existing query keys `user_id`, `token`, `theme`, `lang`, `ui_mode=embedded`, and browser `src_host`/`src_url` (`C:frontend/src/utils/embedded-url.ts:8-14,26-40`, `C:frontend/src/utils/__tests__/embedded-url.spec.ts:40-45`). |
| Owning boundaries | `0007` owns `embedded-url.ts`. `0006` owns `CodexEvalView.vue` caller opt-in. `CustomPageView.vue` untouched. |
| Ordering and branches | (1) Blank `baseUrl` -> return `baseUrl` immediately (`:23`). (2) `allowRootRelative === true && typeof window !== 'undefined' && baseUrl.startsWith('/') && !baseUrl.startsWith('//')` -> `url = new URL(baseUrl, window.location.origin)` -> if `url.origin !== window.location.origin`, return `baseUrl` unchanged (blocks `/\evil.com` and `/\n/evil.com`). (3) All other inputs (including `'not a url'`, `'/local'` without opt-in, `'//evil.com'`, SSR without `window`) -> `new URL(baseUrl)` -> on `catch`, return `baseUrl` unchanged. (4) Append query params and return `url.toString()`. |
| Async, cancellation, errors | Pure synchronous helper. Invalid URLs or cross-origin escapes return original `baseUrl` without throwing. |

### Flow B3 — Items 3 & 4 (Quota `F2` + Mistral `F3`, QE + M5): Proxy & Credential Identity Cleanup

| Dimension | Exact verified specification and primary-source anchors |
| --- | --- |
| Sources | Four repository entrypoints: (1) `proxyRepository.Update` -> `invalidateProxyProbeSnapshots` (`C:backend/internal/repository/proxy_repo.go:95,190,224`). (2) `sweepOneExpiredProxy` -> `sweepOneExpiredProxyOnExec` (`:703,729`, no-switch `:751`, null-target `:764`, replacement `:775`). (3) `accountRepository.RevertProxyFallback` (`C:backend/internal/repository/account_repo.go:4601`). (4) `accountRepository.UpdateCredentials` (`:923`). |
| Transformations | (1) Quota removes every key in `service.APIKeyQuotaManagedExtraKeys` (`C:backend/internal/service/account_upstream_quota.go:51`, incl. `apikey_usage_unsupported_identity`) and clears `temp_unschedulable_until`/`temp_unschedulable_reason` iff `left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_'`, also sweeping all 8 existing unescaped `LIKE 'apikey_quota_%'` occurrences at `P:plugins/sub2api-quota-extension/patches/quota-extension.patch:464,472,475,476,618,619,647,648`, keeping `quota_script`, unrelated JSON, expiration, and non-Quota pauses. (2) Mistral reuses `mistralQuotaCleanupSQL` (`C:backend/internal/repository/account_repo_mistral_quota.go:48`), removing `mistral_usage_snapshot` and known Mistral scopes while preserving unrelated `model_rate_limits`. |
| Storage and wire format | PostgreSQL `accounts.extra` JSONB + `temp_unschedulable_*` columns + scheduler outbox rows via `enqueueProxyProbeAccountChanges` (`proxy_repo.go:266`) / outer `SweepExpiredProxies` (`:673`) / `RevertProxyFallback` (`account_repo.go:4618`). |
| Owning boundaries and ordering | Zero cross-plugin references. (1) `invalidateProxyProbeSnapshots`: M5 runs Mistral cleanup BEFORE existing query (matching Mistral-only rows too, sharing one Mistral SET+WHERE expression across `proxy_repo.go`), seeds `accountIDs`, closes rows -> upstream query runs -> Quota runs AFTER upstream rows close (matching Quota-only rows too, binding `pq.Array(service.APIKeyQuotaManagedExtraKeys)` directly via one shared Quota cleanup SQL expression), appends `accountIDs` -> single deduplication owner `enqueueProxyProbeAccountChanges` (`proxy_repo.go:376`) deduplicates once and enqueues tx outbox. **Known upstream test exception (surfaced for user approval)**: unchanged upstream `proxy_repo_upstream_billing_probe_test.go:26-39,66-78` expects only the single host `UPDATE accounts` + outbox in order and is NOT edited (`R1`). (2) `sweepOneExpiredProxyOnExec` (`change == true`): M5 cleans matching Mistral rows BEFORE `:764/:775` switch branches (guarded by actual proxy change, reusing shared Mistral SET+WHERE expression) -> switch branches return changed IDs & close rows -> Quota cleans Quota state on returned changed IDs AFTER rows close and BEFORE tx commit using ONE unified `proxy_id IS NOT DISTINCT FROM $2` query binding `pq.Array(accountIDs)` and `pq.Array(service.APIKeyQuotaManagedExtraKeys)` directly. (`change == false` calls `invalidateProxyProbeSnapshots` at `:751`.) (3) `RevertProxyFallback` (`U:4238`, 8/8 hunk checks passed in `phaseb-r2-probe2-anchors.md`): Quota leaves M5's `:4239-4245` hunk untouched by renaming `U:4238` to `revertProxyFallbackOnExec` and moving the post-exec outbox (`U:4253-4255`) into the outer `RevertProxyFallback`. The outer method covers all production Ent transaction paths (`dbent.TxFromContext(ctx)` -> `tx.Client()`, else if `r.client != nil` `r.client.Tx(ctx)` with `dbent.ErrTxStarted` falling back to `r.sql`, while bare `*sql.DB` with `r.client == nil` is NOT a supported standalone production transaction path and adds zero speculative `BeginTx` branch), locks the row FIRST via `scanSingleRow` (`SELECT proxy_id IS DISTINCT FROM proxy_fallback_origin_id FROM accounts WHERE id = $1 AND proxy_fallback_origin_id IS NOT NULL AND deleted_at IS NULL FOR UPDATE`, mapping `sql.ErrNoRows` -> `ErrAccountNotInFallback`), executes `(&accountRepository{sql: exec}).revertProxyFallbackOnExec(ctx, accountID)` (minimal `{sql: exec}` literal — zero `*r` copy, zero `schedulerCache` clear), then runs shared Quota cleanup on the locked live API-key row by ID (binding `pq.Array(service.APIKeyQuotaManagedExtraKeys)`) AFTER reversal iff `proxyChanged == true`. (4) `UpdateCredentials`: Quota folds cleanup ATOMICALLY into the single existing `UPDATE accounts` statement (`$1 = credentialsJSON`, `$2 = id`, serializing `service.APIKeyQuotaManagedExtraKeys` via `pq.StringArray(...).Value()` + single-quote doubling as `'<val>'::text[]` with zero custom array formatter, wrapping outer `extra = (CASE ... END)` + conditional `temp_unschedulable_*` clears; preserving SQL `NULL` `extra`, unchanged JSON, OAuth rows, all 9 upstream `UpdateCredentials` `sqlmock` regexes, and disjoint M5 `:1053-1056` branch). |
| Async, tx, and error propagation | All multi-step queries close `RETURNING` / `SELECT ... FOR UPDATE` rows before running the next query on the same tx connection. Any SQL error rolls back the entire transaction without publishing scheduler events. `RevertProxyFallback` honors both context-bound (`dbent.TxFromContext`) and constructor-bound (`dbent.ErrTxStarted`) caller transactions without committing them, commits method-owned transactions before outer best-effort outbox logging, rolls back both reversal and Quota cleanup on failure, and preserves `ErrAccountNotInFallback` on 0 rows. Outer best-effort outbox logging (`proxy_repo.go:673`, `account_repo.go:4618`) stays unchanged. |

### Flow B4 — Item 5 (Decisions `G1`, GD): Subsecond 429 Hint Parsing

| Dimension | Exact verified specification and primary-source anchors |
| --- | --- |
| Source | Upstream HTTP 429 response body read in `ForwardDecisions` (`C:backend/internal/service/gemini_decisions_service.go:166,186`) -> `RateLimitService.HandleUpstreamError` (`C:backend/internal/service/ratelimit_service.go:333`) -> `handle429` (`:1258,:1351`). |
| Transformation | After policy gates (pool mode, explicit error codes, temp unschedulable rules) and header checks, at `C:backend/internal/service/ratelimit_service.go:1351`: `resetAt := ParseGeminiRateLimitResetTime(responseBody)` (`C:backend/internal/service/gemini_messages_compat_service.go:3494`). If `resetAt == nil && account.Platform == PlatformGemini && account.Type == AccountTypeAPIKey && !account.IsGeminiThirdPartyAPIKey()` (`account.go:407`), assign `resetAt = parseGeminiSubsecondRetryResetTime(responseBody)` (`gemini_messages_compat_service.go:3504`, positive `ms`/`us`/`µs`/`μs`/`ns`, 15m cap `:49`, ceiling to Unix second). |
| Storage and consumers | Existing single scheduler notification + `SetRateLimited` call when `resetAt != nil`. If still nil, falls through to `apply429FallbackRateLimit` (`:1410`, configurable 5s default, can be disabled). |
| Owning boundaries and coexistence | `gemini-decisions.patch` adds a hunk in `handle429` (`ratelimit_service.go:1351`), completely separate from `M5:909` (`HandleUpstreamError` earlier classification). Zero copy-paste. |
| Branches and errors | 400/413/422 still bypass `HandleUpstreamError`. `ctx.Err()` checked before policy. Antigravity and third-party Gemini API keys keep unchanged behavior. Failover vs terminal classification and ops events stay unchanged. |

### Flow B5 — Item 6 (Decisions `G2`, GD): Non-Stream Client Disconnect Drain

| Dimension | Exact verified specification and primary-source anchors |
| --- | --- |
| Sources | Entry handlers `GeminiV1BetaDecisions` (`C:backend/internal/handler/gemini_decisions_handler.go:37`, `reqLog` `:49`) and `SystemOneDecisions` (`:92`, `reqLog` `:104`) -> pass `reqLog` into shared `serveDecisions` (`:146`). |
| Transformation | Before user-slot acquire (`:169`), call `slotCtx, nonStreamDrain, cleanupDrain := h.prepareNonStreamDisconnectDrain(c, reqLog, false)` (`C:backend/internal/handler/gateway_nonstream_drain.go:44`) and `defer cleanupDrain()`. Pass `slotCtx` to both `wrapReleaseOnDone` calls (`:180,:274`, `gateway_helper.go:188`). In `ForwardDecisions` (`C:backend/internal/service/gemini_decisions_service.go:78,110`), derive `upstreamCtx, cancelUpstream := detachStreamUpstreamContext(ctx, false)` (`gateway_usage_billing.go:602`) for outbound HTTP request only (`defer cancelUpstream()`) while keeping original `ctx` for policy/cancellation. Transport applies `NewUpstreamAttemptContext` (`httputil/upstream_drain.go:21,39`, bounded 30..3600s timer, default 1800s, 0 disables, `config.go:1177` comment untouched). |
| Ordering, branches, and async/cancel | (1) Pre-selection, failover loop (`:214`, `failover_loop.go:297`), AND pre-dispatch guard: uses original cancellable `ctx`. After account admission/slot acquire and immediately before calling `ForwardDecisions`, check `failoverClientGone(c)` — if disconnected, release the wrapped account slot once and return `499` uncommitted with zero upstream calls and zero billing. Inside `ForwardDecisions`, also check `ctx.Err()` right before `detachStreamUpstreamContext(ctx, false)` (`:110`) and right before `httpUpstream.Do` (`:119`), returning `ctx.Err()` so the handler takes its cancellation path (explicit boundary: covers deterministic pre-dispatch cancellation; cancellation occurring after `Do` begins enters the intended in-flight drain). (2) Mid-flight disconnect -> outbound request continues up to drain timeout while both user and account slots stay held via `slotCtx`. (3) Non-2xx after disconnect: in `ForwardDecisions` (`:166`), record `setOpsUpstreamError(c, resp.StatusCode, "", "")` (`ops_upstream_context.go:462`) BEFORE returning `ctx.Err()` (zero `HandleUpstreamError` account policy write). Call `nonStreamDrain.noteForward(account, nil, forwardErr)` (`gateway_nonstream_drain.go:71`). (4) Unreadable/malformed/oversized/null/transport-error 2xx (`:129`): keeps existing `RecordDecisionsResponseError`, no billing, no replay. (5) Complete valid 2xx: call `nonStreamDrain.noteForward(account, &result.ForwardResult, nil)`, call `logNonStreamDisconnectBilling(c, reqLog, nonStreamDrain, account, &result.ForwardResult)` (`gateway_nonstream_drain.go:173`), submit mandatory usage task ONCE (`:325`). Native path checks `failoverClientGone(c)` (`failover_loop.go:431`) before `c.Data`. Bridge path (`writeSystemOneDecisions`, `:397,:409`) runs translation and ops classification (preserving prompt-block & projection-error events) THEN guards each response write with `failoverClientGone(c)`. Uncommitted disconnected response records status `499`. `cleanupDrain()` cancels `slotCtx`, emits unbilled warning (`classifyNonStreamUnbilled`, `:129`) when non-billable, and releases any remaining `sync.Once` slot wrapper once. |

### Flow B6 — Item 7 (Candy `G3`, `0004-admin-channel.patch`): Official API-Key Request Identity & SIWC State Boundary

| Dimension | Exact verified specification and primary-source anchors |
| --- | --- |
| Source | `AccountTestService.SendCodexEvaluation` (`C:backend/internal/service/account_codex_eval_service.go:232`, `P:plugins/codex-candy-eval/patches/0004-admin-channel.patch:165`), called by Candy/Fingerprint/Pelican (`askCodex`) and SIWC (`siwc.go:33`, `extractCodexSIWCAccessToken` `:167`). |
| Transformations and branches | (1) OpenAI branch (`:270-450`): after URL validation (`:337`), classify `officialAPIKey := credentialAccount.IsOpenAIApiKey() && siwcToken == "" && isOfficialOpenAIModelsBaseURL(apiURL)` (`openai_codex_models_service.go:2886`). When `officialAPIKey`: skip `applyOpenAICodexProbeHeaders` (`:378`) AND skip the caller header copy loop entirely (no dead caller `Accept` copy before unconditional `req.Header.Set("Accept", "text/event-stream")`), keeping Bearer auth, JSON Content-Type, streaming `Accept: text/event-stream`, explicit account `user_agent` when present, and `ApplyHeaderOverrides` (`:417`) last. For OAuth (`chatgpt.com`), custom relays, and SIWC: preserve existing Codex/SIWC headers. (2) Anthropic branch (`sendCodexAnthropicEvaluation`, `:492-585`): when `credentialAccount` is Anthropic API key AND BOTH resolved `baseURL` AND `shouldUseStandardAnthropicAPIKeyProbe(credentialAccount)` (`account_test_service.go:350`) agree on official Anthropic host: set streaming `Accept` then call `applyClaudeAccountTestHeaders(req, credentialAccount, authToken)` (`:369`, applies `ApplyHeaderOverrides` last). For OAuth, setup tokens, custom relays, and other protocol providers: preserve existing Claude Code headers & auth helper (`:550`). (3) Payload preservation (owner-locked): keep the captured Candy evaluation request body 100% unmodified (`codex.go:92,163,188,194,199`), preserving `additional_tools` (verified documented in official OpenAI Responses API reference and Go SDK, `followup-f245-evidence.md:261-318`), challenge instructions, context, model, effort, stream conversion (`:573`), and the 3 internal Codex fields. Never substitute `/test`'s `hi` payload or run `stripCodexAdditionalToolsFromResponsesBody` on OpenAI Responses. |
| Error propagation and state transitions | Non-200 bodies are read and restored in both paths. OpenAI path (`:425-445`) gates BOTH parent-account state mutations — `SetError` (`account_repo.go:1577`) on 401 and `reconcileOpenAI429State` (`account_test_service.go:2436`) on 429 — on `siwcToken == ""` (owner-locked). Thus a separate SIWC token records `auth_error` or `limited` strictly in the SIWC result without mutating the parent account, while the account's own gateway credential keeps existing 401 and 429 handling. Anthropic path retains zero account-state writes (`:569`). Explicit out-of-scope boundary: Item 7 aligns request headers and SIWC state gating only — live official OpenAI HTTP acceptance of the unmodified captured evaluation body is not verified locally and is not claimed. |

### Flow B7 — Item 8a (Mistral `G1`, M5): Unattended Background Refresh

| Dimension | Exact verified specification and primary-source anchors |
| --- | --- |
| Source | `CNProviderBalanceCheckService` ticker (`C:backend/internal/service/cn_provider_balance_check_service.go:62`, `gateway.cn_providers.balance_check_enabled` default `true`, interval `10m` `config.go:2663`, `wire.go:331`, 4 probe slots `:19`, run deadline `30..300s` `:158`). |
| Transformation and branches | Parse account eligibility ONCE without repeating checks: (1) pure `mistralParseOfficialAccount(account *Account) (mode string, allowAPIFallback bool, err error)` (`mistral_usage.go`, no `cfg`) validates Mistral API key, nonblank credential, `mistralAccountSettings` (`vibe_http`/`vibe_acp`/`payg`), and official HTTPS Mistral host (`api.mistral.ai`, port empty or `443`, no userinfo). Thin frozen `mistralOfficialAccountEligible(account *Account) bool` delegates directly to it. (2) `mistralValidatedBillingTargets(cfg *config.Config, account *Account)` (`mistral_usage.go:46`) calls `mistralParseOfficialAccount(account)` once, then enforces outbound URL allowlist via `cn_provider_probe_url.go:28` with non-nil `cfg`. `collectAccountProbeTargets` (`:237`) lists active Mistral accounts (`ListByPlatform` `account_repo.go:1480`, NOT filtering `Schedulable` or temp pauses), filters with one `mistralValidatedBillingTargets(s.cfg, account)` call (worker owns `s.cfg` at `:36`), and skips relays or allowlist-blocked targets silently (no error status, no recurring error logs). Keep single map initialization in `NewCNProviderBalanceCheckService` (`:45`, zero duplicate lazy init or orphan key scan). Check worker backoff under `mistralMu` (`mistralConnectionKeys[id]` vs current `MistralQuotaConnectionKey(account)`, `mistralNextEligibleAt[id]`): if identity changed, clear delay immediately. If backoff active, skip. Prune expired and inactive entries in ONE locked pass over `mistralNextEligibleAt` deleting paired `mistralConnectionKeys`. Zero raw credentials or proxy secrets in keys or logs. |
| Async, persistence, and errors | Probe callback reloads `freshAccount, err := s.accountRepo.GetByID(ctx, account.ID)`, skips silently if inactive or `mistralValidatedBillingTargets(s.cfg, freshAccount)` fails (zero redundant `account != nil` check), rechecks `mistralMu` identity/backoff, then calls the **existing unmodified** `s.quotaService.QueryUsage(ctx, freshAccount.ID)` on `cnQuotaProber` (`:15`, zero upstream interface or test-double edits). `CNProviderQuotaService.QueryUsage` (`:98`) delegates (`:103`, Mistral allowed at `:324`) to `QueryUsageForAccount` (`:108`) -> `mistralQuotaProbe` (`mistral_usage.go:155`) -> `queryMistralQuota` (`:168`, concurrent budget+sub with 15s timeout `cn_provider_quota_service.go:31`). **Mixed-failure & non-null JSON contract**: after both endpoint requests join, build ONE common frozen `*MistralQuotaSnapshot` recording BOTH known `BudgetStatusCode`/`SubscriptionStatusCode` and `BudgetParsed`/`SubscriptionParsed` (requiring a non-null JSON object `{}` — bare `null`, arrays, malformed JSON, empty body all yield `false`) BEFORE returning any peer timeout, transport, or repository save error. Propagate partial `*CNProviderQuotaProbeResult` (`Persisted: false` when write did not complete) alongside non-nil `error` through `CNProviderQuotaService.QueryUsageForAccount` / `singleflight` so the worker inspects `result.mistralObservation` (falling back to `result.StatusCode` if nil) EVEN when `err != nil`: if either endpoint returned 401, 403, or 429, record 15m backoff under `mistralMu`. Manual probes bypass worker backoff. Only `err == nil && result.Persisted == true` returns `cnBalanceCleared` (scheduler sync runs inside repository writer), while partial/error/stale/rejected writes return `cnBalanceNoChange`. |

### Flow B8 — Item 8b (Mistral `G1`, M5 + M6): V1 Channel Monitor `quota` Mode

| Dimension | Exact verified specification and primary-source anchors |
| --- | --- |
| Schema and validation | Forward SQL migration `backend/migrations/253_mistral_channel_monitor_provider.sql` (latest v0.2.30 is `252`, runner `migrations_runner.go:176,196` sorts full filenames + verifies checksums): unions existing `channel_monitors_provider_check` and `channel_monitor_request_templates_provider_check` (`243_ollama_cloud_channel_monitor_provider.sql:23,40`) with `provider = 'mistral'`, failing clearly if either expected check is absent. Update Ent schemas (`ent/schema/channel_monitor.go:37`, `channel_monitor_request_template.go:41`), generated enums & `ProviderValidator` (`ent/channelmonitor/channelmonitor.go:173,195`, `ent/channelmonitorrequesttemplate/channelmonitorrequesttemplate.go:99,121`), and `ent/migrate/schema.go:626,779`. Register `mistral` in `channel_monitor_const.go:11`, `monitorProviders` (`channel_monitor_validate.go:16`, NOT in `probeCapableProviders` `:33`), and `channel_monitor_handler.go:43,67` (`oneof` tags). Add Mistral branch in `monitorAccountQuotaCapability(account *Account) error` (`:221`, called by `ChannelMonitorService.validateLinkedAccount` `:412,:426` and `revalidateLinkedAccount` `:511,:540` with zero changes to `ChannelMonitorService` struct or caller signatures) calling pure `mistralOfficialAccountEligible(account)` (rejecting relays, invalid modes, and blank keys). |
| Cache, singleflight, and fetch | `ChannelMonitorService.RunCheck` (V1 active mode only, `wire.go:1050`, `channel_monitor_service.go:605,638`) -> single real production + test path `Fetch -> fetchShared(accountID int64, preloaded ...*Account) -> fetchUncached(ctx context.Context, accountID int64, now time.Time, preloaded ...*Account)` (preserving exact upstream direct test call sites `fetchShared(13)`/`fetchShared(14)` at `channel_monitor_quota_fetcher_test.go:609,630` and `fetchUncached(ctx, 77, now)` at `:779`; `len(preloaded) == 1` distinguishes a preloaded account — including explicit nil/failed preload — from an omitted `len == 0` call; zero bypassed wrappers, zero closure-thunk signature contortion, explicit non-variadic `identityKey string` on `cachedSnapshot` and `storeSnapshot`). `Fetch` loads current account BEFORE cache hit, computes Mistral `identityKey` via `mistralMonitorQuotaIdentityKey` (`mistralParseOfficialAccount` with one stable invalid marker, never raw invalid extra values), checks `cachedSnapshot(accountID, identityKey, now)`, and runs `DoChan` invoking `fetchShared(accountID, loadedAccount)` (which retains the independent 45s work context and inner cache check). Inside `fetchUncached`, parse `mode, allowAPIFallback, err := mistralParseOfficialAccount(account)` and pass `(mode, allowAPIFallback)` directly into `fetchMistralQuota(ctx, account, mode, allowAPIFallback, now)` so the adapter does not re-parse settings (the separate network boundary `CNProviderQuotaService.QueryUsageForAccount` independently enforces outbound URL allowlist with its own non-nil `s.cfg` via `mistralValidatedBillingTargets`, and propagates partial `mistralObservation` alongside errors). Before publishing to cache, reload current account and recheck eligibility + `identityKey`: if reload fails, eligibility fails, or identity changed (including `allow_api_fallback`-only switches where DB write succeeded), DO NOT cache AND return an uncached `mistral_quota` error snapshot (`Success: false`, using distinct stale-identity text — NEVER `"linked account not found"` which maps to `degraded` at `:851-869`), preserving `CredentialInvalid` (`failed`) precedence when 401/403 was already observed. |
| Wallet-aware status rules | Evaluate fresh `mistralObservation` ONLY (never merge old DB wallets to claim healthy, with priority: credential failure > other endpoint/parse/missing/stale failure > wallet thresholds): (1) Either endpoint 401 or 403 (even when the peer endpoint timed out or save failed) -> `CredentialInvalid: true` -> `failed` (`deriveQuotaCheckResult` `:647`). (2) 429, other non-2xx, outbound allowlist forbidden, transport/timeout, `!BudgetParsed`/`!SubscriptionParsed` (rejecting bare JSON `null`), required lane wallet missing, stale pre-publish identity, or `!Persisted` -> `Success: false` -> `error`. (3) Active lane (`api` for `payg`, `vibe` for Vibe modes, `api` fallback iff `allow_api_fallback`) positive budget `< 90%`, or zero budget with explicit `payg_enabled == true` -> `operational`. (4) Active lane `>= 90%`, OR primary Vibe unavailable while permitted `api` fallback is available, OR all permitted lanes zero budget or `>= 100%` without explicit `payg_enabled == true` -> `Success: true` + non-empty `DegradedReason` -> `degraded` (`quotaDegradedHint` `:678` uses `DegradedReason` when `Source == "mistral_quota"`, preserving generic logic for other sources). Explicit distinction: monitor conservatively treats zero budget with nil `payg_enabled` as unavailable (`degraded`), while scheduler (`mistral.go:215`) requires explicit `false`. Emit `Source: "mistral_quota"`, tiers `vibe` (for Vibe) and `api` (for PayG or enabled fallback), setting `NoBudget: true` and `PaygEnabled: *bool` on zero-budget tiers (keeping wire `UsedPercent`). Keep source/window doc lists complete in `domain/channel_monitor_quota.go` and `frontend/src/api/admin/channelMonitor.ts`. |
| Frontend (`M6`) | Add `'mistral'` to `Provider` (`channelMonitor.ts:8`), `PROVIDERS` (`constants/channelMonitor.ts:46`), `QUOTA_ONLY_PROVIDERS` (`constants/channelMonitor.ts:59`), `PROVIDER_ICONS` (`ProviderIcon.vue:38`, reusing `PlatformIcon.vue:8` mark), `providerOptions` (`MonitorFormDialog.vue:473`), `MonitorFiltersBar.vue:100`, `useChannelMonitorFormat.ts`, `MonitorCard.vue`, `ChannelMonitorView.grok.spec.ts` (`11 -> 12` count + 12-provider comment), and EN/ZH `dashboard.ts` (`:514,:534` / `:519,:539`). Generalize `checkModeOptions` (`:504`) and `selectProvider` (`:672,:686,:694`) to `QUOTA_ONLY_PROVIDERS` so switching between quota-only providers retains `quota` mode and disables `probe`/`quota_probe`. Update `MonitorQuotaView.vue:11,52,55,156` so `no_budget` tiers render localized no-budget / PayG text instead of a percentage bar AND `snapshot?.source === 'mistral_quota'` renders the full backend-sanitized `snapshot.error` with wrapping (`whitespace-normal break-words`, no 48-char cut or CSS `truncate`), preserving existing truncation for other monitor sources. |

### Flow B9 — Item 10 (Quota `C1` Fix A): Spec-Only Clarification

| Dimension | Exact verified specification and primary-source anchors |
| --- | --- |
| Source & branches (unchanged runtime) | `getUsageForAccount` (`C:backend/internal/service/account_usage_service.go:411-445,542`) + `upstreamBillingProbeTargetIsOfficialAPI` (`upstream_billing_probe.go:1144,1162`): (1) Nonblank script -> script first. (2) No script + empty `base_url` -> native path (Gemini/Antigravity/Grok keep native result/error, others return native unsupported error `:542`). (3) No script + nonempty `base_url` -> Gemini/Antigravity/Grok keep native result/error. Other eligible platforms matching recognized official domain list return empty `UsageInfo` with nil error and no HTTP. Custom target probes `GET /v1/usage` silently. Malformed URL hits validator and returns empty silently. |
| Spec change | Update ONLY `.trellis/spec/backend/api-key-quota.md` lines `10`, `81-84`, `286`, `311`, `319` (Section 5). Zero code or test changes. |

---

## 2. Exhaustive Abstraction and Boundary Census

### Table 2A — Every Touched Type and Interface (`0` New Named Go or TS Types, `0` Grouped Rows)

| Status | Name and anchor | Owner and lifetime | Exact complete fields, signature, or members | Why parameters, multi-return values, or closures cannot replace it |
| --- | --- | --- | --- | --- |
| Changed | `MistralQuotaSnapshot` (`C:backend/internal/service/mistral_usage.go:65`) | `M5`, per probe + frozen read-only share across singleflight waiters | Existing: `ConnectionKey string`, `ObservedAt time.Time`, `Updates map[string]map[string]any`, `RecoveredWallets []string`. Add: `BudgetStatusCode int`, `SubscriptionStatusCode int`, `BudgetParsed bool`, `SubscriptionParsed bool` (no JSON tags). | Already the repository write contract (`UpdateMistralQuotaSnapshot`) and must travel as one immutable snapshot pointer through `CNProviderQuotaProbeResult` across `singleflight.Group` waiters (which return one value `(any, error)`). |
| Changed | `CNProviderQuotaProbeResult` (`C:backend/internal/service/cn_provider_quota_service.go:55`) | `M5`, per probe call + shallow copy across singleflight | Existing: `Provider string` `json:"provider"`, `Source string` `json:"source"`, `Success bool` `json:"success"`, `CredentialValid bool` `json:"credential_valid"`, `Tiers []CNQuotaTier` `json:"tiers,omitempty"`, `PlanLevel string` `json:"plan_level,omitempty"`, `StatusCode int` `json:"status_code,omitempty"`, `FetchedAt int64` `json:"fetched_at"`, `Persisted bool` `json:"persisted"`, `Error string` `json:"error,omitempty"`, `Balance *CNProviderBalanceResult` `json:"balance,omitempty"`. Add unexported non-JSON: `mistralObservation *MistralQuotaSnapshot`. | Existing return contract of `CNProviderQuotaService.QueryUsage`, `QueryUsageForAccount`, `cnQuotaProber`, and `monitorCNQuotaSource`. Adding one unexported field carries full Mistral wallet facts without altering JSON output or changing caller interfaces. |
| Changed | `CNProviderBalanceCheckService` (`C:backend/internal/service/cn_provider_balance_check_service.go:32`) | `M5`, server-lifetime background worker | Existing: `accountRepo AccountRepository`, `balanceService *CNProviderBalanceService`, `quotaService cnQuotaProber`, `cfg *config.Config`, `interval time.Duration`, `stopCh chan struct{}`, `stopOnce sync.Once`, `wg sync.WaitGroup`. Add: `mistralMu sync.Mutex`, `mistralConnectionKeys map[int64]string`, `mistralNextEligibleAt map[int64]time.Time` (initialized in `:45`). | Long-lived worker owns cross-tick backoff state accessed concurrently by `Stop()` and 4 worker goroutines, so it cannot live in local variables or function arguments. |
| Changed | `monitorQuotaCacheEntry` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:76`) | `M5`, in-memory cache value inside `ChannelMonitorQuotaFetcher.cache` | Existing: `snapshot *domain.MonitorQuotaSnapshot`, `expiry time.Time`. Add: `identityKey string`. | Existing value type of `map[int64]monitorQuotaCacheEntry`. Storing `identityKey` inside the entry validates Mistral connection/mode/fallback freshness on lookup without changing map key type or leaking superseded entries. |
| Changed | `domain.MonitorQuotaTier` (`C:backend/internal/domain/channel_monitor_quota.go:31`) | `M5`, persisted Ent monitor history JSON + Go API wire | Existing: `Window string` `json:"window"`, `Label string` `json:"label,omitempty"`, `UsedPercent float64` `json:"used_percent"`, `Used float64` `json:"used,omitempty"`, `Limit float64` `json:"limit,omitempty"`, `ResetAt string` `json:"reset_at,omitempty"`. Add: `NoBudget bool` `json:"no_budget,omitempty"`, `PaygEnabled *bool` `json:"payg_enabled,omitempty"`. | Go Ent history JSON and HTTP wire struct shared between service, Ent history column (`ent/schema/channel_monitor_history.go:50`), and API responses. `*bool` is required to distinguish unknown PayG from explicit `false`. |
| Changed | TS `MonitorQuotaTier` (`C:frontend/src/api/admin/channelMonitor.ts:30`) | `M6`, compile-time TS interface for monitor API wire | Existing: `window: string`, `label?: string`, `used_percent: number`, `used?: number`, `limit?: number`, `reset_at?: string`. Add: `no_budget?: boolean`, `payg_enabled?: boolean`. | Frontend wire contract consumed by `MonitorQuotaView.vue` to render localized no-budget and three-state PayG labels without progress bars. |
| Changed | `domain.MonitorQuotaSnapshot` (`C:backend/internal/domain/channel_monitor_quota.go:46`) | `M5`, persisted Ent monitor history JSON + Go API wire | Existing: `Source string` `json:"source"`, `Success bool` `json:"success"`, `Tiers []MonitorQuotaTier` `json:"tiers,omitempty"`, `Balance *float64` `json:"balance,omitempty"`, `Balances []MonitorBalance` `json:"balances,omitempty"`, `Currency string` `json:"currency,omitempty"`, `PlanLevel string` `json:"plan_level,omitempty"`, `BalanceLow bool` `json:"balance_low,omitempty"`, `CredentialInvalid bool` `json:"credential_invalid,omitempty"`, `Error string` `json:"error,omitempty"`, `FetchedAt time.Time` `json:"fetched_at"`. Add: `DegradedReason string` `json:"degraded_reason,omitempty"`. | Go Ent history JSON and HTTP wire struct consumed by `deriveQuotaCheckResult` and `quotaDegradedHint`. Optional `degraded_reason` preserves backward decoding of legacy snapshots and NULL history rows. |
| Changed | TS `MonitorQuotaSnapshot` (`C:frontend/src/api/admin/channelMonitor.ts:48`) | `M6`, compile-time TS interface for monitor API wire | Existing: `source: string`, `success: boolean`, `tiers?: MonitorQuotaTier[]`, `balance?: number \| null`, `balances?: MonitorBalance[]`, `currency?: string`, `plan_level?: string`, `credential_invalid?: boolean`, `error?: string`, `fetched_at: string`. Add: `degraded_reason?: string`. | Frontend wire contract consumed by `MonitorQuotaView.vue` matching the extended Go snapshot JSON. |
| Changed | `channelmonitor.Provider` (`C:backend/ent/channelmonitor/channelmonitor.go:173`) | `M5`, generated Ent enum + `ProviderValidator` (`:195`) | Existing 11 constants: `ProviderOpenai` (`"openai"`), `ProviderAnthropic` (`"anthropic"`), `ProviderGemini` (`"gemini"`), `ProviderGrok` (`"grok"`), `ProviderAntigravity` (`"antigravity"`), `ProviderKimi` (`"kimi"`), `ProviderZhipu` (`"zhipu"`), `ProviderDeepseek` (`"deepseek"`), `ProviderMinimax` (`"minimax"`), `ProviderOpencodeGo` (`"opencode_go"`), `ProviderOllamaCloud` (`"ollama_cloud"`). Add: `ProviderMistral = "mistral"`. | Generated Ent enum enforced by pre-save `ProviderValidator` and `ent/migrate/schema.go:626` for `channel_monitors.provider`. |
| Changed | `channelmonitorrequesttemplate.Provider` (`C:backend/ent/channelmonitorrequesttemplate/channelmonitorrequesttemplate.go:99`) | `M5`, generated Ent enum + `ProviderValidator` (`:121`) | Same 11 existing constants (`ProviderOpenai`..`ProviderOllamaCloud`). Add: `ProviderMistral = "mistral"`. | Generated Ent enum enforced by pre-save `ProviderValidator` and `ent/migrate/schema.go:779` for `channel_monitor_request_templates.provider`. |
| Changed | TS `Provider` (`C:frontend/src/api/admin/channelMonitor.ts:8`) | `M6`, compile-time TS union across monitor API/UI | Existing 11 literals (`'openai'`, `'anthropic'`, `'gemini'`, `'grok'`, `'antigravity'`, `'kimi'`, `'zhipu'`, `'deepseek'`, `'minimax'`, `'opencode_go'`, `'ollama_cloud'`) + `'mistral'`. | Enforces exhaustiveness across `PROVIDERS`, `QUOTA_ONLY_PROVIDERS`, `PROVIDER_ICONS`, and monitor form/filter options. |
| Changed | `channelMonitorCreateRequest` (`C:backend/internal/handler/admin/channel_monitor_handler.go:41-63`, `M5`, user-approved amendment) | `M5`, request-local Gin JSON binding input in `Create` (`:323-326`) | All 17 existing fields (`Name`, `Provider`, `APIMode`, `Endpoint`, `APIKey`, `PrimaryModel`, `ExtraModels`, `GroupName`, `Enabled`, `IntervalSeconds`, `JitterSeconds`, `TemplateID`, `ExtraHeaders`, `BodyOverrideMode`, `BodyOverride`, `CheckMode`, `AccountID`, full tags in `phaseb-r2-probe2-anchors.md:111-129`); append `mistral` to `Provider` `binding:"required,oneof=..."` tag. | Existing Gin HTTP JSON binding struct for `POST /api/v1/admin/channel-monitors`; cannot be replaced by flat parameters without rewriting Gin's JSON binding contract. |
| Changed | `channelMonitorUpdateRequest` (`C:backend/internal/handler/admin/channel_monitor_handler.go:65-86`, `M5`, user-approved amendment) | `M5`, request-local Gin JSON binding input in `Update` (`:422-429`) | All 18 existing fields (`Name`, `Provider`, `APIMode`, `Endpoint`, `APIKey`, `PrimaryModel`, `ExtraModels`, `GroupName`, `Enabled`, `IntervalSeconds`, `JitterSeconds`, `TemplateID`, `ClearTemplate`, `ExtraHeaders`, `BodyOverrideMode`, `BodyOverride`, `CheckMode`, `AccountID`, full tags in `phaseb-r2-probe2-anchors.md:131-150`); append `mistral` to `Provider` `binding:"omitempty,oneof=..."` tag. | Existing Gin HTTP JSON patch binding struct for `PUT /api/v1/admin/channel-monitors/:id`; pointer fields distinguish omitted vs cleared fields. |
| Changed (Vue prop) | `OllamaCloudUsageCell.vue` props & emits (`C:frontend/src/components/account/OllamaCloudUsageCell.vue:94`) | `QE`, Vue component instance lifetime | Existing prop: `account: Account`. Existing emit: `updated: [state: OllamaCloudUsageState]`. Add optional prop: `hideEmptyPlaceholder?: boolean` (default `false`). | Vue prop boundary lets parent suppress only the `:84` reasonless dash when a sibling has visible data without hiding `:78` ineligibility reasons or coupling child to parent state. |
| Kept | `cnQuotaProber` (`C:backend/internal/service/cn_provider_balance_check_service.go:15`) | Upstream, injected dependency for `CNProviderBalanceCheckService` lifetime | `QueryUsage(ctx context.Context, accountID int64) (*CNProviderQuotaProbeResult, error)` | Existing narrow dependency interface satisfied by `*CNProviderQuotaService` and upstream test doubles `fakeCNQuotaProber` and `commandCodeBalanceProber`. Kept unchanged so zero upstream test files need patching. |
| Kept | `CNQuotaTier` (`C:backend/internal/service/cn_provider_quota_service.go:48`) | Upstream, slice element on `CNProviderQuotaProbeResult.Tiers` | `Window string` `json:"window"`, `UsedPercent float64` `json:"used_percent"`, `ResetAt string` `json:"reset_at,omitempty"` | Existing JSON tier contract returned by CN and Mistral quota probes to UI cells. Reused unchanged. |
| Kept | `domain.MonitorBalance` (`C:backend/internal/domain/channel_monitor_quota.go:65`) | Upstream, slice element on `domain.MonitorQuotaSnapshot.Balances` | `Currency string` `json:"currency"`, `Balance float64` `json:"balance"` | Existing Ent history JSON balance element shared by balance-based monitor providers. Reused unchanged. |
| Kept | TS `MonitorBalance` (`C:frontend/src/api/admin/channelMonitor.ts:42`) | Upstream, element type on TS `MonitorQuotaSnapshot.balances` | `currency: string`, `balance: number` | Existing frontend balance wire type for monitor views. Reused unchanged. |
| Kept | `accountProbeCheck` (`C:backend/internal/service/cn_provider_balance_check_service.go:225`) | Upstream, per-run function value stored on `accountProbeTarget` | `type accountProbeCheck func(ctx context.Context, account *Account, threshold float64) cnBalanceCheckOutcome` | Existing function type shared by the worker pool dispatcher across all CN providers. Reusing it lets Mistral share the exact worker pool without branching on provider inside worker goroutines. |
| Kept | `accountProbeTarget` (`C:backend/internal/service/cn_provider_balance_check_service.go:228`) | Upstream, transient channel job item per worker run | `account *Account`, `check accountProbeCheck` | Existing channel element pairing an account with its probe callback inside the fixed 4-worker goroutine pool (`chan accountProbeTarget` cannot carry multi-returns directly). |
| Kept | `cnBalanceCheckOutcome` (`C:backend/internal/service/cn_provider_balance_check_service.go:310`) | Upstream, per-check return value during worker run | `type cnBalanceCheckOutcome int` with constants `cnBalanceNoChange`, `cnBalancePaused`, `cnBalanceCleared` | Existing tri-state return enum aggregated into worker run counters. Reusing it avoids inventing a parallel Mistral-only result flag. |
| Kept | `ChannelMonitorService` (`C:backend/internal/service/channel_monitor_service.go:72`) | Upstream, server-lifetime service owning monitor CRUD and V1 scheduling (`wire_gen.go`) | `repo ChannelMonitorRepository`, `encryptor SecretEncryptor`, `settings channelMonitorRuntimeReader`, `scheduler MonitorScheduler`, `quotaFetcher *ChannelMonitorQuotaFetcher` | Long-lived service owning repository CRUD, encryption, runtime settings, scheduler, and fetcher orchestration. Keeping `mistralOfficialAccountEligible(account *Account) bool` free of `cfg` preserves all 5 fields and its constructor verbatim. |
| Kept | `CNProviderQuotaService` (`C:backend/internal/service/cn_provider_quota_service.go:73`) | Upstream, application-lifetime singleton (`wire.go:312`, `wire_gen.go:234,352,360`) shared by admin handler, balance checker, and monitor quota fetcher | `accountRepo AccountRepository`, `proxyRepo ProxyRepository`, `httpUpstream HTTPUpstream`, `cfg *config.Config`, `flight singleflight.Group` | Owns process-wide `singleflight.Group` deduplication and non-nil `cfg` for outbound URL allowlist enforcement in `mistralValidatedBillingTargets(s.cfg, account)`. Cannot be replaced by stateless parameters or closures. |
| Kept | `ChannelMonitorQuotaFetcher` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:63`) | Upstream, service-lifetime singleton owned by `ChannelMonitorService` (`wire_gen.go:360`) | `usage monitorUsageSource`, `cnQuota monitorCNQuotaSource`, `cnBalance monitorCNBalanceSource`, `accounts monitorAccountSource`, `balanceThreshold float64`, `mu sync.Mutex`, `cache map[int64]monitorQuotaCacheEntry`, `flight singleflight.Group` | Long-lived service owning the mutex-guarded 5m/60s snapshot cache and `singleflight.Group` across concurrent monitor ticks. Keeping pure eligibility free of `cfg` avoids adding a `cfg` field here. |
| Kept | `monitorUsageSource` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:42`) | Upstream, injected dependency for fetcher lifetime | `GetUsageForAccount(ctx context.Context, account *Account, force ...bool) (*UsageInfo, error)` | Existing narrow dependency interface decoupling fetcher from concrete `*AccountUsageService` for unit tests. |
| Kept | `monitorCNQuotaSource` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:47`) | Upstream, injected dependency for fetcher lifetime | `QueryUsageForAccount(ctx context.Context, account *Account) (*CNProviderQuotaProbeResult, error)` | Existing narrow dependency interface already exposing `QueryUsageForAccount` for CN quota providers. Reused directly by the Mistral monitor adapter without adding a new interface. |
| Kept | `monitorCNBalanceSource` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:52`) | Upstream, injected dependency for fetcher lifetime | `QueryBalanceForAccount(ctx context.Context, account *Account) (*CNProviderBalanceResult, error)` | Existing narrow dependency interface for balance-based CN providers. Preserved unchanged. |
| Kept | `monitorAccountSource` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:57`) | Upstream, injected dependency for fetcher lifetime | `GetByID(ctx context.Context, id int64) (*Account, error)` | Existing narrow dependency interface used to reload the current account before cache lookup and before cache publication. |
| Kept | `UsageInfo` (`C:backend/internal/service/account_usage_service.go:224`) | Upstream, per-request HTTP response DTO and frontend cache payload | All 47 fields: `Source string` `json:"source,omitempty"`, `UpdatedAt *time.Time` `json:"updated_at,omitempty"`, `FiveHour *UsageProgress` `json:"five_hour"`, `SevenDay *UsageProgress` `json:"seven_day,omitempty"`, `SevenDaySonnet *UsageProgress` `json:"seven_day_sonnet,omitempty"`, `SevenDayFable *UsageProgress` `json:"seven_day_fable,omitempty"`, `GeminiSharedDaily *UsageProgress` `json:"gemini_shared_daily,omitempty"`, `GeminiProDaily *UsageProgress` `json:"gemini_pro_daily,omitempty"`, `GeminiFlashDaily *UsageProgress` `json:"gemini_flash_daily,omitempty"`, `GeminiSharedMinute *UsageProgress` `json:"gemini_shared_minute,omitempty"`, `GeminiProMinute *UsageProgress` `json:"gemini_pro_minute,omitempty"`, `GeminiFlashMinute *UsageProgress` `json:"gemini_flash_minute,omitempty"`, `AntigravityQuota map[string]*AntigravityModelQuota` `json:"antigravity_quota,omitempty"`, `AntigravityQuotaGroups []*AntigravityQuotaGroup` `json:"antigravity_quota_groups,omitempty"`, `GrokRequestQuota *xai.QuotaWindow` `json:"grok_request_quota,omitempty"`, `GrokTokenQuota *xai.QuotaWindow` `json:"grok_token_quota,omitempty"`, `GrokRetryAfterSeconds *int` `json:"grok_retry_after_seconds,omitempty"`, `GrokEntitlementStatus string` `json:"grok_entitlement_status,omitempty"`, `GrokQuotaSnapshotState string` `json:"grok_quota_snapshot_state,omitempty"`, `GrokLastQuotaProbeAt string` `json:"grok_last_quota_probe_at,omitempty"`, `GrokLastHeadersSeenAt string` `json:"grok_last_headers_seen_at,omitempty"`, `GrokLastStatusCode int` `json:"grok_last_status_code,omitempty"`, `GrokFreeTokenLimit int64` `json:"grok_free_token_limit,omitempty"`, `GrokLocalUsage *WindowStats` `json:"grok_local_usage,omitempty"`, `GrokLocalUsage24h *WindowStats` `json:"grok_local_usage_24h,omitempty"`, `GrokLocalUsage7d *WindowStats` `json:"grok_local_usage_7d,omitempty"`, `GrokLocalUsageMonthly *WindowStats` `json:"grok_local_usage_monthly,omitempty"`, `ThirtyDay *UsageProgress` `json:"thirty_day,omitempty"`, `OneDay *UsageProgress` `json:"one_day,omitempty"`, `QuotaTotal *UsageProgress` `json:"quota_total,omitempty"`, `Balance *float64` `json:"balance,omitempty"`, `BalanceUnit string` `json:"balance_unit,omitempty"`, `GrokBilling *xai.BillingSummary` `json:"grok_billing,omitempty"`, `SubscriptionTier string` `json:"subscription_tier,omitempty"`, `SubscriptionTierRaw string` `json:"subscription_tier_raw,omitempty"`, `AntigravityQuotaDetails map[string]*AntigravityModelDetail` `json:"antigravity_quota_details,omitempty"`, `AICredits []AICredit` `json:"ai_credits,omitempty"`, `ModelForwardingRules map[string]string` `json:"model_forwarding_rules,omitempty"`, `IsForbidden bool` `json:"is_forbidden,omitempty"`, `ForbiddenReason string` `json:"forbidden_reason,omitempty"`, `ForbiddenType string` `json:"forbidden_type,omitempty"`, `ValidationURL string` `json:"validation_url,omitempty"`, `NeedsVerify bool` `json:"needs_verify,omitempty"`, `IsBanned bool` `json:"is_banned,omitempty"`, `NeedsReauth bool` `json:"needs_reauth,omitempty"`, `ErrorCode string` `json:"error_code,omitempty"`, `Error string` `json:"error,omitempty"` | Existing HTTP JSON contract of `/api/v1/admin/accounts/:id/usage` (active and passive) and `/usage/batch`. Reusing it verbatim for local passive Gemini preserves `scopedUsageDTO` and avoids adding a second response type. |
| Kept | `WindowStats` (`C:backend/internal/service/account_usage_service.go:162`) | Upstream, nested usage statistics record inside `UsageProgress` and `UsageInfo` | `Requests int64` `json:"requests"`, `Tokens int64` `json:"tokens"`, `Cost float64` `json:"cost"`, `StandardCost float64` `json:"standard_cost"`, `UserCost float64` `json:"user_cost"`, `UpstreamErrors *int64` `json:"upstream_errors,omitempty"` | Existing JSON sub-object nested in `UsageProgress` and `AccountUsageCell` `todayStats`. Cannot be flattened without breaking wire compatibility. |
| Kept | `UsageProgress` (`C:backend/internal/service/account_usage_service.go:172`) | Upstream, nested window progress record inside `UsageInfo` | `Utilization float64` `json:"utilization"`, `UtilizationUnknown bool` `json:"utilization_unknown,omitempty"`, `ResetsAt *time.Time` `json:"resets_at"`, `RemainingSeconds int` `json:"remaining_seconds"`, `WindowStats *WindowStats` `json:"window_stats,omitempty"`, `UsedRequests int64` `json:"used_requests,omitempty"`, `LimitRequests int64` `json:"limit_requests,omitempty"` | Existing JSON sub-object populated by `getGeminiUsage` and script usage windows. Reused verbatim by passive Gemini response. |
| Kept | `AntigravityQuotaGroup` (`C:backend/internal/service/account_usage_service.go:182`) | Upstream, nested slice element on `UsageInfo.AntigravityQuotaGroups` | `Key string` `json:"key"`, `Name string` `json:"name"`, `Description string` `json:"description,omitempty"`, `Windows []*AntigravityQuotaWindow` `json:"windows"` | Existing JSON sub-object carried on `UsageInfo` for Antigravity native preservation (Item 10). Untouched. |
| Kept | `AntigravityQuotaWindow` (`C:backend/internal/service/account_usage_service.go:190`) | Upstream, nested window on `AntigravityQuotaGroup.Windows` | `Window string` `json:"window"`, `Utilization float64` `json:"utilization"`, `ResetsAt *time.Time` `json:"resets_at"` | Existing JSON sub-object on `AntigravityQuotaGroup`. Untouched. |
| Kept | `xai.QuotaWindow` (`C:backend/internal/pkg/xai/quota.go:26`) | Upstream, nested window on `UsageInfo.GrokRequestQuota`/`GrokTokenQuota` | `Limit *int64` `json:"limit,omitempty"`, `Remaining *int64` `json:"remaining,omitempty"`, `ResetUnix *int64` `json:"reset_unix,omitempty"`, `ResetAt string` `json:"reset_at,omitempty"` | Existing JSON sub-object carried on `UsageInfo` for Grok native preservation (Item 10). Untouched. |
| Kept | `sqlExecutor` (`C:backend/internal/repository/group_repo.go:22`) | Upstream, per-repository or transaction SQL interface | `ExecContext(ctx context.Context, query string, args ...any) (sql.Result, error)`, `QueryContext(ctx context.Context, query string, args ...any) (*sql.Rows, error)` | Existing repository abstraction unifying `*sql.DB` and `*sql.Tx` so proxy and reversal cleanup helpers run inside caller-owned or method-owned transactions identically. |
| Kept | `nonStreamDrainTracker` (`C:backend/internal/handler/gateway_nonstream_drain.go:25`) | Upstream, per-request handler-goroutine state (created before user-slot acquire, closed in `defer cleanupDrain`) | `drain *service.NonStreamDisconnectDrain`, `reqLog *zap.Logger`, `forwarded bool`, `billable bool`, `account *service.Account`, `err error`, `returnedAt time.Time` | Existing mutable state object coordinating `prepareNonStreamDisconnectDrain`, `noteForward`, `logNonStreamDisconnectBilling`, and deferred unbilled classification across the request lifecycle without duplicating upstream handler logic. |
| Kept | `AccountUsageCell.vue` props & emits (`C:frontend/src/components/account/AccountUsageCell.vue:822,844`) | Upstream/QE, Vue component instance lifetime | Props: `account: Account`, `todayStats: WindowStats \| null`, `todayStatsLoading: boolean`, `manualRefreshToken: number`, `batchedUsage: AccountUsageInfo \| null`, `batchedUsageError: string \| null`, `batchedUsageLoading: boolean`, `requestBatchedUsage: ((account: Account, options?: { force?: boolean }) => void) \| null`. Emits: `account-updated: [account: Account]`, `usage-loaded: [usage: AccountUsageInfo]`. | Existing Vue component boundary consumed by `AccountsView.vue`. Preserving exact props and emits keeps parent table callers unchanged. |
| Kept | `UpstreamQuotaUsage.vue` props (`C:frontend/src/components/account/UpstreamQuotaUsage.vue:7`) | `QE`, Vue component instance lifetime | Props: `usage: AccountUsageInfo` (required), `showError?: boolean`, `balanceClass?: string`. | Existing shared component boundary consumed by both `AccountUsageCell.vue` and `QuotaScriptEditor.vue:79,105`. Keeping props 100% unchanged preserves the editor contract and places visible script heading/loading/transport-error ownership strictly in parent `AccountUsageCell.vue`. |
| Kept | `MistralQuotaCell.vue` props (`C:frontend/src/components/account/MistralQuotaCell.vue:60`) | `M6`, Vue component instance lifetime | Props: `account: Account` (no emits). | Existing Mistral child cell boundary mounted inside `AccountUsageCell.vue`. Keeping props unchanged guarantees zero cross-plugin coupling with Quota. |
| Kept | `ProviderOption` (`C:frontend/src/components/admin/monitor/MonitorFormDialog.vue:468`) | Upstream, compile-time TS interface for `providerOptions` computed array | `value: Provider`, `label: string` | Existing TypeScript interface typing the explicit provider selector array inside `MonitorFormDialog.vue`. Reused directly for `'mistral'`. |
| Kept | `CheckModeOption` (`C:frontend/src/components/admin/monitor/MonitorFormDialog.vue:497`) | Upstream, compile-time TS interface for `checkModeOptions` computed array | `value: CheckMode`, `label: string`, `hint: string`, `disabled: boolean` | Existing TypeScript interface typing the monitor check-mode selector options and their `disabled` state for quota-only providers. |
| Kept | `IconData` (`C:frontend/src/components/user/monitor/ProviderIcon.vue:31`) | Upstream, compile-time TS interface for `PROVIDER_ICONS: Record<Provider, IconData>` | `paths: string[]` | Existing TypeScript interface enforcing exhaustive SVG path entries for every `Provider` union member in `ProviderIcon.vue`. |
| Kept | `MonitorFormDialog.vue` props & emits (`C:frontend/src/components/admin/monitor/MonitorFormDialog.vue:291`) | Upstream, Vue component instance lifetime | Props: `show: boolean`, `monitor: ChannelMonitor \| null`. Emits: `close`, `saved`. | Existing admin monitor dialog boundary consumed by the monitor management view. Preserving exact props and emits keeps parent views unchanged. |
| Kept | `MonitorFiltersBar.vue` props, emits & models (`C:frontend/src/components/admin/monitor/MonitorFiltersBar.vue:83`) | Upstream, Vue component instance lifetime | Props: `loading: boolean`. Emits: `reload`, `create`, `manage-templates`, `search-input`. Models: `search`, `provider`, `enabled`. | Existing filter-bar component contract. Adding `'mistral'` to its internal provider option list requires zero prop or emit changes. |
| Kept | `MonitorQuotaView.vue` props (`C:frontend/src/components/common/MonitorQuotaView.vue:55`) | Upstream, Vue component instance lifetime | Props: `snapshot?: MonitorQuotaSnapshot \| null`. | Existing shared monitor quota display contract consuming extended `MonitorQuotaTier` fields (`no_budget`, `payg_enabled`) without changing component props. |
| Kept | `ProviderIcon.vue` props (`C:frontend/src/components/user/monitor/ProviderIcon.vue:99`) | Upstream, Vue component instance lifetime | Props: `provider: Provider \| string`, `size?: number` (default `20`). | Existing shared icon boundary. Adding `'mistral'` to `PROVIDER_ICONS` satisfies the existing contract without changing callers. |

### Table 2B — Every Touched Helper, Function, Migration, and File/Module Boundary (Individual Rows)

| Status | Name / boundary and anchor | Distinct responsibility |
| --- | --- | --- |
| Changed | `AccountUsageCell.vue` (QE hunk `P:plugins/sub2api-quota-extension/patches/quota-extension.patch:2071`) | Separates native `showUsageWindows` from script sibling block, unifies `rootRef`, renders visible `admin.accounts.quotaScript.label` heading above nonempty script results/errors, renders visible script pending wait skeleton, renders parent transport error whenever `error` is set with `:show-error="!error"` on `UpstreamQuotaUsage`, notifies parent `queueBatchedUsage` before child eligibility exits on script removal, clears `pendingAutoLoad` and `pendingAutoLoadSource` at `loadUsage` entry (preventing mobile offscreen duplicate viewport loads while keeping `pendingGeminiNativeAutoLoad` independent), renders local stats/bars once, removes dead `AccountQuotaInfo` branch/import and dead instance-local Gemini map/`lastGeminiNativeAccountId`, keeps idiomatic `try/catch/finally` with `isCurrent()` and braced exits (incl. `:1352`), manages separate Gemini passive refs + scoped watcher. |
| Changed | `AccountsView.vue` `queueBatchedUsage` / `handleAccountUsageLoaded` / `flushQueuedUsageBatch` (`C:frontend/src/views/admin/AccountsView.vue:842,847,912`, QE hunk) | Associates every displayed batch value with its `refreshKey` in existing `usageBatchCache`; at top of `queueBatchedUsage` before eligibility return, clears `usageBatchByAccountId`/`usageBatchErrorByAccountId`/`usageBatchLoadingByAccountId`, bumps `usageBatchRequestTokenByAccountId`, and removes `account.id` from `pendingUsageBatchIds` whenever cached `refreshKey` is absent or mismatches current key (covering script edit, script removal, error-only replies, and remounts); expires `ts = 0` on matching-key manual force refresh while preserving displayed value and `refreshKey`. Zero second batch key map or second watcher. |
| Changed | `AccountUsageCell.vue` (M6 hunk `P:plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch:76`) | Gates `MistralQuotaCell` mount with existing `cnQuotaCellVisible` so relays fall through to generic CN placeholder without cross-plugin coupling. |
| Changed | `OllamaCloudUsageCell.vue` (`C:frontend/src/components/account/OllamaCloudUsageCell.vue:78,84,94`, QE hunk) | Preserves `:78` ineligibility reason text and uses optional `hideEmptyPlaceholder?: boolean` (default `false`) to suppress only `:84` reasonless dash when parent has visible sibling data. |
| Changed | `buildAccountUsageRefreshKey` (`C:frontend/src/utils/accountUsageRefresh.ts:76,122`, QE hunk) | Delegates native Gemini key calculation to `buildGeminiNativeUsageRefreshKey` while keeping `native_usage` omitted from scripted API-key refresh keys so `last_used_at` never reruns scripts. |
| Added (helper) | `buildGeminiNativeUsageRefreshKey` (`C:frontend/src/utils/accountUsageRefresh.ts:80`, `export function buildGeminiNativeUsageRefreshKey(account: Pick<Account, 'platform' \| 'type' \| 'last_used_at' \| 'credentials'> & Partial<Pick<Account, 'id' \| 'session_window_start' \| 'session_window_end'>>): string`, QE hunk) | Single shared expression computing the local Gemini native refresh key from existing tier, `last_used_at`, and session-window inputs (omitting unread `extra`) for both `buildAccountUsageRefreshKey` and scripted official Gemini passive refreshes in `AccountUsageCell.vue`. |
| Changed | `getPassiveUsageForAccount` (`C:backend/internal/service/account_usage_service.go:714`) | Adds official Gemini API-key local passive branch enforcing active `scopedAccountAccess(..., parent=true)` and calling `getGeminiUsage` (`:1146`) directly without HTTP, script, or error-clear writes. |
| Changed | `buildEmbeddedUrl` (`C:frontend/src/utils/embedded-url.ts:16`, `CC7:172`) | Adds optional 6th param `allowRootRelative = false` with root-relative prefix and post-parse same-origin guard, restoring upstream invalid-input handling. |
| Changed | `CodexEvalView.vue` (`C:frontend/src/views/admin/CodexEvalView.vue:23`, `CC6:2974`) | Passes `true` as 6th argument to `buildEmbeddedUrl` for `/codex-eval` while keeping theme observer and locale arguments intact. |
| Added (test) | `P:plugins/codex-candy-eval/tests/test_embedded_url.test.ts` | Flat Vitest entry discovered by `tests/support.py` importing upstream `embedded-url.spec` plus distinct Candy opt-in, port `8080`, authority-escape, and no-`window` assertions (zero duplicate default cases). |
| Changed | `invalidateProxyProbeSnapshots` (`C:backend/internal/repository/proxy_repo.go:224`) | M5 runs shared Mistral SET+WHERE expression (`RETURNING id`) before existing query seeding `accountIDs`. Quota runs shared Quota cleanup SQL (binding `pq.Array(service.APIKeyQuotaManagedExtraKeys)`) after upstream rows close, letting `enqueueProxyProbeAccountChanges` (`:376`) deduplicate once. |
| Changed | `sweepOneExpiredProxyOnExec` (`C:backend/internal/repository/proxy_repo.go:729,764,775`) | M5 runs shared Mistral SET+WHERE expression (`ExecContext`) before switch branches (guarded by proxy change). Quota runs ONE unified `proxy_id IS NOT DISTINCT FROM $2` cleanup query binding `pq.Array(accountIDs)` and `pq.Array(service.APIKeyQuotaManagedExtraKeys)` directly after rows close and before tx commit. |
| Changed | `RevertProxyFallback` (`U:backend/internal/repository/account_repo.go:4238`, 8/8 hunk checks passed) | Quota renames `U:4238` to `revertProxyFallbackOnExec` and moves outbox (`U:4253-4255`) into outer `RevertProxyFallback` leaving M5 `:4239-4245` untouched; selects one production Ent tx executor (`dbent.TxFromContext`, `r.client.Tx` with `dbent.ErrTxStarted` -> `r.sql`, with bare `*sql.DB` `r.client == nil` explicitly out of production scope and zero speculative `BeginTx` branch), locks via `scanSingleRow` `SELECT proxy_id IS DISTINCT FROM proxy_fallback_origin_id ... FOR UPDATE`, calls `(&accountRepository{sql: exec}).revertProxyFallbackOnExec(ctx, accountID)` (zero `*r` copy, zero `schedulerCache` clear), then cleans Quota by locked account ID (binding `pq.Array`) iff `proxyChanged == true`. |
| Changed | `UpdateCredentials` (`C:backend/internal/repository/account_repo.go:923`) | Quota folds cleanup atomically into the single existing `UPDATE accounts` statement (`$1 = credentialsJSON`, `$2 = id`, serializing `service.APIKeyQuotaManagedExtraKeys` via `pq.StringArray(...).Value()` + single-quote doubling with zero manual array formatter) wrapping outer `extra = (CASE ... END)` + conditional `temp_unschedulable_*` clears for changed API-key credentials, preserving SQL `NULL` `extra`, all 9 upstream `sqlmock` regexes, and disjoint M5 `:1053-1056` CASE; also sweeps all 8 existing `LIKE 'apikey_quota_%'` expressions in `quota-extension.patch`. |
| Changed | `handle429` (`C:backend/internal/service/ratelimit_service.go:1351`) | Calls package-private `parseGeminiSubsecondRetryResetTime` (`gemini_messages_compat_service.go:3504`) only when `ParseGeminiRateLimitResetTime` returns nil for an official Gemini API key. |
| Changed | `GeminiV1BetaDecisions` (`C:backend/internal/handler/gemini_decisions_handler.go:37`) | Passes entry-specific `reqLog` (`:49`) into `serveDecisions` for native Decisions requests. |
| Changed | `SystemOneDecisions` (`C:backend/internal/handler/gemini_decisions_handler.go:92`) | Passes entry-specific `reqLog` (`:104`) into `serveDecisions` for System One bridge Decisions requests. |
| Changed | `serveDecisions` (`C:backend/internal/handler/gemini_decisions_handler.go:146`) | Calls `prepareNonStreamDisconnectDrain(c, reqLog, false)` + deferred cleanup before user-slot acquire, passes `slotCtx` to both `wrapReleaseOnDone` calls, checks `failoverClientGone(c)` immediately before calling `ForwardDecisions` (releasing wrapped account slot once and returning uncommitted `499`), calls `noteForward` and `logNonStreamDisconnectBilling`, submits mandatory usage once, and guards native `c.Data` with `failoverClientGone(c)`. |
| Changed | `ForwardDecisions` (`C:backend/internal/service/gemini_decisions_service.go:78,110,119,166`) | Checks `ctx.Err()` before detaching (`:110`) and before outbound `Do` (`:119`), derives `detachStreamUpstreamContext(ctx, false)` for outbound HTTP only, keeps original `ctx` for policy/cancel, and records `setOpsUpstreamError(c, resp.StatusCode, "", "")` before returning `ctx.Err()` on non-2xx after disconnect without account policy write. |
| Changed | `writeSystemOneDecisions` (`C:backend/internal/handler/gemini_decisions_handler.go:397`, `func (h *GatewayHandler) writeSystemOneDecisions(c *gin.Context, req decisionsRequest, account *service.Account, result *service.GeminiDecisionsForwardResult)`) | Retains System One bridge translation, prompt-block classification, and projection-error ops events, then guards each HTTP response write with `failoverClientGone(c)` so disconnected clients receive no write and uncommitted responses record `499`. |
| Changed | `SendCodexEvaluation` (`C:backend/internal/service/account_codex_eval_service.go:232`, `CC4:165`) | Uses standard API-key headers for official OpenAI API keys (`siwcToken == "" && isOfficialOpenAIModelsBaseURL(apiURL)`), skipping `applyOpenAICodexProbeHeaders` and the caller header copy loop entirely (no dead `Accept` copy before unconditional `text/event-stream`), preserving OAuth/relay/SIWC headers and unmodified evaluation payload, and gating parent 401 `SetError` and 429 `reconcileOpenAI429State` (`:435`) on `siwcToken == ""`. |
| Changed | `sendCodexAnthropicEvaluation` (`C:backend/internal/service/account_codex_eval_service.go:492`, `CC4:165`) | Sets streaming `Accept` and calls `applyClaudeAccountTestHeaders` when both resolved `baseURL` and `shouldUseStandardAnthropicAPIKeyProbe` agree on official Anthropic host, preserving OAuth/setup-token/relay headers and stream conversion. |
| Added (helper) | `func mistralParseOfficialAccount(account *Account) (string, bool, error)` (`C:backend/internal/service/mistral_usage.go`) | Single pure account-eligibility and settings parser (no `cfg`, multi-return values: `mode`, `allowAPIFallback`, `err`) validating Mistral API key, nonblank credential, `mistralAccountSettings` (`vibe_http`/`vibe_acp`/`payg`), and official HTTPS Mistral host (`api.mistral.ai`, port empty or `443`, no userinfo). |
| Added (helper) | `func mistralOfficialAccountEligible(account *Account) bool` (`C:backend/internal/service/mistral_usage.go:45`) | Thin frozen boolean caller delegating directly to `mistralParseOfficialAccount(account)` for boolean-only callers (`monitorAccountQuotaCapability`). |
| Changed | `mistralValidatedBillingTargets` (`C:backend/internal/service/mistral_usage.go:46`) | Calls `mistralParseOfficialAccount(account)` once, then enforces outbound URL allowlist policy via `cn_provider_probe_url.go:28` using caller-supplied non-nil `cfg`. Called by `CNProviderQuotaService` and `CNProviderBalanceCheckService`. |
| Changed | `NewCNProviderBalanceCheckService` (`C:backend/internal/service/cn_provider_balance_check_service.go:45`, `M5`) | Single initialization site for `mistralConnectionKeys` and `mistralNextEligibleAt` maps on `CNProviderBalanceCheckService` (zero duplicate lazy init or orphan key scan). |
| Changed | `collectAccountProbeTargets` (`C:backend/internal/service/cn_provider_balance_check_service.go:237`) | Collects active Mistral accounts (incl. paused), filters with single `mistralValidatedBillingTargets(s.cfg, account)` call, skips relays and allowlist-blocked targets silently, and binds `checkMistral`. |
| Changed | `mistralBackoffAllows` / `recordMistralBackoff` / `clearMistralBackoff` / `pruneMistralBackoff` (`C:backend/internal/service/cn_provider_balance_check_service.go:296,309,322,329`, `M5`) | Mutex-guarded worker backoff operations using constructor-initialized maps only (removing duplicate lazy init and orphan scan) and pruning expired/inactive entries in one locked pass over `mistralNextEligibleAt` deleting paired `mistralConnectionKeys`. |
| Kept | `shouldBackoffMistralProbe` (`C:backend/internal/service/cn_provider_balance_check_service.go:345`, `M5`) | Classifies 401/403/429 from frozen `result.mistralObservation` (falling back to `result.StatusCode`) even when `QueryUsage` returned a partial result alongside a peer-timeout/save error. |
| Changed | `checkMistral` (`C:backend/internal/service/cn_provider_balance_check_service.go:358`, `M5`) | Reloads fresh account (zero redundant `account != nil`), rechecks outbound policy & backoff, calls unmodified `s.quotaService.QueryUsage`, records 15m backoff on partial errors when `shouldBackoffMistralProbe`, and returns `cnBalanceCleared` iff `err == nil && result.Persisted == true`. |
| Changed | `queryMistralQuota` & `CNProviderQuotaService.QueryUsageForAccount` (`C:backend/internal/service/mistral_usage.go:168,225,301`, `cn_provider_quota_service.go:108-142`) | Builds ONE common frozen `*MistralQuotaSnapshot` preserving both `BudgetStatusCode`/`SubscriptionStatusCode` and non-null JSON object `BudgetParsed`/`SubscriptionParsed` BEFORE peer timeout or save errors, and propagates partial `*CNProviderQuotaProbeResult` (`Persisted: false` on incomplete write) alongside non-nil `error` across singleflight. |
| Added (migration) | `backend/migrations/253_mistral_channel_monitor_provider.sql` (inside `M5`) | Forward SQL migration dynamically unioning `channel_monitors_provider_check` and `channel_monitor_request_templates_provider_check` with `provider = 'mistral'`, failing clearly if either expected check is absent. |
| Changed | `ent/schema/channel_monitor.go:37` (`M5`) | Adds `"mistral"` to `ChannelMonitor` Ent `provider` enum field definition. |
| Changed | `ent/schema/channel_monitor_request_template.go:41` (`M5`) | Adds `"mistral"` to `ChannelMonitorRequestTemplate` Ent `provider` enum field definition. |
| Changed | `ent/channelmonitor/channelmonitor.go:173,195` (`M5`) | Adds `ProviderMistral = "mistral"` and accepts it in generated `channelmonitor.ProviderValidator`. |
| Changed | `ent/channelmonitorrequesttemplate/channelmonitorrequesttemplate.go:99,121` (`M5`) | Adds `ProviderMistral = "mistral"` and accepts it in generated `channelmonitorrequesttemplate.ProviderValidator`. |
| Changed | `ent/migrate/schema.go:626,779` (`M5`) | Adds `"mistral"` to both Ent migrate enum slices matching `channel_monitors.provider` and `channel_monitor_request_templates.provider`. |
| Changed | `channel_monitor_const.go:11` (`M5`) | Registers `MonitorProviderMistral = "mistral"` constant for V1 channel monitoring. |
| Changed | `monitorProviders` (`C:backend/internal/service/channel_monitor_validate.go:16`, `M5`) | Registers `"mistral"` in `monitorProviders` while omitting it from `probeCapableProviders` (`:33`) so V1 permits `quota` mode only. |
| Changed | `monitorAccountQuotaCapability` (`C:backend/internal/service/channel_monitor_validate.go:221`, `M5`) | Adds Mistral branch calling pure `mistralOfficialAccountEligible(account)` to reject relays, invalid modes, and blank keys (callers `channel_monitor_service.go:412,426,511,540` stay unchanged). |
| Changed | `channelMonitorCreateRequest` & `channelMonitorUpdateRequest` (`C:backend/internal/handler/admin/channel_monitor_handler.go:43,67`, `M5`, user-approved amendment) | Appends `mistral` to the Gin `binding` `oneof` provider allowlist tags on `POST /api/v1/admin/channel-monitors` and `PUT /api/v1/admin/channel-monitors/:id` so V1 Mistral monitors pass HTTP binding and reach `ChannelMonitorService`. |
| Changed | `mistralMonitorQuotaIdentityKey` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:131`, `M5`) | Computes Mistral monitor cache/flight key from `MistralQuotaConnectionKey(account)` + `allow_api_fallback` parsed via `mistralParseOfficialAccount` using one stable invalid marker (never raw invalid extra values). |
| Changed | `ChannelMonitorQuotaFetcher.Fetch` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:148`, `M5`) | Loads current account pre-cache, computes Mistral `identityKey`, checks `cachedSnapshot(accountID, identityKey, now)`, and runs `DoChan` invoking `fetchShared(accountID, loadedAccount)` (zero bypassed wrapper). |
| Changed | `ChannelMonitorQuotaFetcher.fetchShared` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:194`, `M5`) | Single production + test singleflight entry (`fetchShared(accountID int64, preloaded ...*Account)`, preserving direct upstream test calls `fetchShared(13)`/`fetchShared(14)` while distinguishing `len(preloaded) == 1` vs `0`): retains independent 45s work context, rechecks cache inside flight, reloads and rechecks pre-publish eligibility/identity, returning an uncached `mistral_quota` error snapshot with distinct stale text (never `"linked account not found"`) on stale identity (preserving `CredentialInvalid` precedence) instead of returning a stale healthy snapshot. |
| Changed | `ChannelMonitorQuotaFetcher.cachedSnapshot` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:229`, `M5`) | Takes explicit non-variadic `(accountID int64, identityKey string, now time.Time)` and validates `entry.identityKey` match alongside expiry before returning a cached Mistral snapshot. |
| Changed | `ChannelMonitorQuotaFetcher.storeSnapshot` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:243`, `M5`) | Takes explicit non-variadic `(accountID int64, identityKey string, snapshot *domain.MonitorQuotaSnapshot, expiry time.Time)` and stores `identityKey` on `monitorQuotaCacheEntry`. |
| Changed | `ChannelMonitorQuotaFetcher.fetchUncached` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:253`, `M5`) | Single production + test uncached fetch (`fetchUncached(ctx context.Context, accountID int64, now time.Time, preloaded ...*Account)`): parses `mode, allowAPIFallback, err := mistralParseOfficialAccount(account)` and passes them directly to `fetchMistralQuota` (avoiding re-parsing inside `fetchMistralQuota` while keeping clean `*Account` signatures without closure-thunk contortion). |
| Changed | `ChannelMonitorQuotaFetcher.fetchMistralQuota` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:643`, `M5`) | Receives pre-parsed `(mode, allowAPIFallback)` (zero repeat parse), calls `f.cnQuota.QueryUsageForAccount`, preserves `CredentialInvalid` (401/403) precedence even on peer timeout or save error, and maps frozen `mistralObservation` into wallet-aware `MonitorQuotaSnapshot`. |
| Changed | `quotaDegradedHint` (`C:backend/internal/service/channel_monitor_quota_fetcher.go:882`, `M5`) | Uses explicit `snapshot.DegradedReason` when `snapshot.Source == "mistral_quota"`, preserving generic tier logic for all other sources. |
| Changed (test) | `mistralSvcRepo` (`P:plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go:62-98`) | Removes unused `onGetByID` callback (or exercises reload-failure test cleanly), fixes explicit relay auth rejection, and tightens 15m deadline, bounded waits, per-case resets, and fallback-only change assertions. |
| Changed (test) | `newDecisionsDrainScenario` & `runCase` (`P:plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:1403`, `test_gemini_decisions_service_test.go:511`) | Simplifies wide multi-return test helpers into focused scenario-local setup with bounded transition signals (zero sleeps or unbounded waits) and pre-dispatch cancellation barriers. |
| Changed | `frontend/src/api/admin/channelMonitor.ts:8,30,48` (`M6`) | Adds `'mistral'` to TS `Provider` union, optional `no_budget`, `payg_enabled`, `degraded_reason` fields, and complete window/source doc lists (`vibe`, `api`, `monthly`, `ollama_quota`, `mistral_quota`). |
| Changed | `frontend/src/constants/channelMonitor.ts:46,59` (`M6`) | Adds `'mistral'` to `PROVIDERS` and `QUOTA_ONLY_PROVIDERS`. |
| Changed | `frontend/src/i18n/locales/en/dashboard.ts:514,534` (`M6`) | Adds English Mistral provider, wallet, no-budget, and PayG monitor labels. |
| Changed | `frontend/src/i18n/locales/zh/dashboard.ts:519,539` (`M6`) | Adds Chinese Mistral provider, wallet, no-budget, and PayG monitor labels. |
| Changed | `frontend/src/components/user/monitor/ProviderIcon.vue:38` (`M6`) | Adds `'mistral'` SVG icon entry to `PROVIDER_ICONS` reusing the mark from `PlatformIcon.vue:8`. |
| Changed | `frontend/src/components/admin/monitor/MonitorFormDialog.vue` `providerOptions` (`:473`, `M6`) | Adds the `'mistral'` provider option entry to the monitor creation and edit selector. |
| Changed | `frontend/src/components/admin/monitor/MonitorFormDialog.vue` `checkModeOptions` (`:504`, `M6`) | Generalizes disabled check-mode evaluation from Antigravity-only to `QUOTA_ONLY_PROVIDERS` membership so `probe` and `quota_probe` stay disabled for Mistral. |
| Changed | `frontend/src/components/admin/monitor/MonitorFormDialog.vue` `selectProvider` (`:672,686,694`, `M6`) | Generalizes provider-switch mode logic to `QUOTA_ONLY_PROVIDERS` so switching between quota-only providers preserves `quota` mode and restores `probe` only for probe-capable providers. |
| Changed | `frontend/src/components/admin/monitor/MonitorFiltersBar.vue:100` (`M6`) | Adds `'mistral'` to the monitor filter bar provider dropdown options. |
| Changed | `frontend/src/components/common/MonitorQuotaView.vue:11,52,55,156` (`M6`) | Renders localized no-budget and PayG labels instead of a percentage bar when `tier.no_budget` is true, and wraps full backend-sanitized error text without 48-char truncation when `snapshot?.source === 'mistral_quota'` (keeping existing truncation for other sources). |
| Changed | `frontend/src/composables/useChannelMonitorFormat.ts:100-129,152-203,264-291` (`M6`, user-approved amendment) | Adds Mistral orange/amber styling to `providerBadgeClass`, `providerPickerClass`, and `providerGradient` matching admin `platformColors.ts`. |
| Changed | `frontend/src/components/user/monitor/MonitorCard.vue:95-106` (`M6`, user-approved amendment) | Adds Mistral orange/amber icon tint entry to `PROVIDER_TINT` matching admin `platformColors.ts`. |
| Changed | `frontend/src/views/admin/__tests__/ChannelMonitorView.grok.spec.ts:103-107` (`M6`, user-approved amendment) | Updates upstream `MonitorFormDialog` provider-button total count assertion from `11` to `12` and updates its adjacent comment list to all 12 providers. |
| Changed (spec, gated) | `P:.trellis/spec/backend/api-key-quota.md` | Aligns Item 1 sibling display + Gemini passive rules and Item 10 Fix A official-target wording, and splits >6-sentence paragraphs at topic boundaries with zero wording changes (ONLY after approval). |
| Changed (spec, gated) | `P:.trellis/spec/backend/runtime-installation.md` | Aligns Item 2 root-relative opt-in + origin guard and Item 7 official headers + SIWC non-mutation rule, and splits >6-sentence paragraphs at topic boundaries with zero wording changes (ONLY after approval). |
| Changed (spec, gated) | `P:.trellis/spec/backend/gemini-decisions.md` | Aligns Item 5 subsecond 429 fallback and Item 6 non-stream disconnect drain + 499 rules, and splits >6-sentence paragraphs at topic boundaries with zero wording changes (ONLY after approval). |
| Changed (spec, gated) | `P:.trellis/spec/frontend/hook-guidelines.md` | Adds narrow exception at `:54` for scripted official Gemini API-key local passive refresh key/watcher (already synced). |
| Changed (spec, gated) | `P:.trellis/spec/frontend/state-management.md` | Adds narrow exception at `:79` for scripted official Gemini API-key local passive refresh watcher (already synced). |

### Table 2C — Every Removed Item

| Removed item and anchor | Replacement or deletion reason |
| --- | --- |
| `hasQuotaScript` early `return false` in `showUsageWindows` (`C:AccountUsageCell.vue:893`) | Replaced by independent sibling rendering so native observations stay visible and refreshable. |
| Duplicate local stats and local quota bar template blocks across native vs generic branches (`C:AccountUsageCell.vue:605,637,718,752`) | Replaced by one common local owner when scripted, preventing duplicate rows and bars. |
| Dual exclusive `rootRef` elements (`C:AccountUsageCell.vue:2,698`) | Replaced by one stable outer `rootRef` so `IntersectionObserver` never detaches on mode switch. |
| Unconditional `MistralQuotaCell` platform-only mount (`P:0006-admin-ui.patch:76`) | Replaced by `cnQuotaCellVisible`-gated mount so relays fall through to existing CN placeholder without cross-plugin checks. |
| Unconditional `window.location.origin` base in `buildEmbeddedUrl` (`P:0007-sub2api-integration.patch:176`) | Replaced by `allowRootRelative = false` opt-in + prefix + same-origin check to restore upstream invalid-input contract. |
| All 8 unescaped SQL `LIKE 'apikey_quota_%'` expressions (`P:quota-extension.patch:464,472,475,476,618,619,647,648`) | Replaced by literal prefix `left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_'` because `_` is a SQL `LIKE` wildcard. |
| Hardcoded `antigravity`-only checks in `MonitorFormDialog.vue:504,686,694` | Replaced by `QUOTA_ONLY_PROVIDERS` membership so Mistral and Antigravity share one quota-only rule. |
| Hidden subscription-403 masking in `queryMistralQuota` (`C:mistral_usage.go:225-239`) | Replaced by recording both `BudgetStatusCode`/`SubscriptionStatusCode` and parse flags on frozen `MistralQuotaSnapshot`. |
| Legacy Kimi hidden-cell assertion (`P:plugins/sub2api-quota-extension/tests/test_usage_cell.test.ts:219-230`) | Replaced by updated Quota UI assertion verifying that native Kimi cell and custom script block render together as siblings. |
| Legacy official session-header copy assertion (`P:plugins/codex-candy-eval/tests/test_service_account_codex_eval_service_test.go:51`) | Replaced by updated Candy service assertion verifying that official OpenAI API-key requests omit Codex session headers. |
| Hollow `apiKeyQuotaInt64ArrayParam` wrapper, manual `apiKeyQuotaSQLTextArray` builder, pre-update `clearAPIKeyQuotaStateOnCredentialChange`, `*r` repo-copying `RevertProxyFallback` wrapper, and split null/non-null `clearSwitchedProxyAPIKeyQuotaState` branches (Round 1 QE `quota-extension.patch`) | Replaced by direct `pq.Array` binding, `pq.StringArray(...).Value()` 2-arg literal inside single atomic `UpdateCredentials` `UPDATE`, minimal `&accountRepository{sql: exec}` locked `RevertProxyFallback`, and unified `proxy_id IS NOT DISTINCT FROM $2` cleanup expression. |
| Bypassed `fetchSharedWithAccount`/`fetchUncachedForLoadedAccount` wrappers, variadic `identityKey` parameters, duplicate `CNProviderBalanceCheckService` lazy map init/orphan scan, and dead `onGetByID` test callback (Round 1 MP `0005` & `test_mistral_service_test.go`) | Replaced by single real `Fetch -> fetchShared -> fetchUncached` path with optional preload, explicit `identityKey string`, single constructor map init + single locked prune pass, and strict test coverage. |
| Unlisted `UpstreamQuotaUsage.vue` optional/extra props, unreachable `AccountQuotaInfo` branch/import, dead instance-local Gemini native `Map` + `lastGeminiNativeAccountId`, unused `requestGeminiNativeAutoLoad` options, and unread `extra` on `buildGeminiNativeUsageRefreshKey` (Round 1 QE `quota-extension.patch`) | Restored unchanged `UpstreamQuotaUsage.vue` props; moved visible script heading/pending skeleton/transport error to parent `AccountUsageCell.vue`; removed dead state/branches and narrowed `buildGeminiNativeUsageRefreshKey` input. |
| Dead caller `Accept` copy on official OpenAI API keys (Round 1 CC `0004-admin-channel.patch`) | Removed because streaming `Accept: text/event-stream` is always set unconditionally afterward. |

---

## 3. Numbered Freeze-Ready Contract (`R1`–`R24`)

1. **R1 (Scope & Phase A preservation)**: Edit ONLY the 19 approved code/patch/test files (`QE` 5, `MP` 5, `CC` 6 incl. new `test_embedded_url.test.ts`, `GD` 3) plus the 5 gated spec files (3 backend + 2 frontend) ONLY after explicit approval. Preserve all 31 verified Phase A files and invariants (`61` Mistral types, disjoint `M1..M6`, `M5 -> M1` only). Zero edits to `scripts/build.py`, `tests/support.py`, `config.go:1177`, `cnQuotaProber`, `ChannelMonitorService`, `ChannelMonitorQuotaFetcher` fields, `UpstreamQuotaUsage.vue` props, or upstream Go test files (documenting the 2 strict-order `proxy_repo_upstream_billing_probe_test.go:26-39,66-78` expectations as a known upstream-test conflict).
2. **R2 (Zero new named types & frozen component props)**: Add `0` new named Go structs or interfaces and `0` new TS interfaces across all 4 plugins. Extend ONLY the exact existing types and field names in Table 2A. Keep `UpstreamQuotaUsage.vue` props identical to Phase A (`usage: AccountUsageInfo` required, `showError`, `balanceClass`).
3. **R3 (Zero cross-plugin coupling)**: Quota MUST NOT import Mistral files or test `platform === 'mistral'`. Mistral MUST NOT inspect `quota_script` or import Quota files.
4. **R4 (Sibling display, visible heading/loading & observer root)**: Remove only `hasQuotaScript` exclusion from `showUsageWindows`, wrap both branches in one stable `rootRef`, render visible text heading `t('admin.accounts.quotaScript.label')` above nonempty script results/errors in `AccountUsageCell.vue`, render a visible script pending wait skeleton while suppressing the empty dash, mount `UpstreamQuotaUsage` only when `usageInfo` exists and render script transport errors directly in `AccountUsageCell.vue` when `usageInfo == null` (outranking stale `usageInfo.error`), render local stats & local quota bars once, delete dead `AccountQuotaInfo` branch/import, and render one dash iff no native/script/local/loading content is visible.
5. **R5 (Mistral & Ollama placeholder hygiene)**: Gate `M6` `MistralQuotaCell` mount with existing `cnQuotaCellVisible`. Add `hideEmptyPlaceholder?: boolean` (default `false`) on `OllamaCloudUsageCell.vue:94`, keeping `:78` reason text visible and suppressing only `:84` reasonless dash when parent has visible sibling data.
6. **R6 (Gemini passive isolation & stale batch invalidation)**: Extend `getPassiveUsageForAccount` (`:714`) for official Gemini API-key accounts using `scopedAccountAccess(..., parent=true)` and calling local `getGeminiUsage` (`:1146`) directly (zero HTTP, zero script, zero `tryClearRecoverableAccountError`). Export `buildGeminiNativeUsageRefreshKey` (`Pick<Account, 'platform' | 'type' | 'last_used_at' | 'credentials'> & Partial<Pick<Account, 'id' | 'session_window_start' | 'session_window_end'>>`, omitting unread `extra`) in `accountUsageRefresh.ts` for separate native Gemini refs + scoped watcher in `AccountUsageCell.vue` (zero dead local `Map` or `lastGeminiNativeAccountId`), keep `native_usage` out of script refresh key. In `AccountsView.vue`, associate every displayed batch value (`handleAccountUsageLoaded` + `flushQueuedUsageBatch`) with its `refreshKey` in existing `usageBatchCache` (zero second batch key map or second watcher); at the top of `queueBatchedUsage` before the eligibility return, clear displayed usage/error/loading, bump `usageBatchRequestTokenByAccountId`, and remove `account.id` from `pendingUsageBatchIds` whenever cached `refreshKey` is absent or mismatches current key (covering script edit/removal, error-only replies, and remounts), while preserving displayed value and expiring `ts = 0` on matching-key force refresh. Pass `:show-error="!error"` to `UpstreamQuotaUsage` so parent transport error always outranks stale `usageInfo.error`.
7. **R7 (Embedded URL opt-in & origin guard)**: Add `allowRootRelative = false` 6th param to `buildEmbeddedUrl`. Use `window.location.origin` iff `allowRootRelative && typeof window !== 'undefined' && baseUrl.startsWith('/') && !baseUrl.startsWith('//')` AND `parsed.origin === window.location.origin`. Pass `true` only from `CodexEvalView.vue`. Import upstream `embedded-url.spec` inside `test_embedded_url.test.ts` with zero duplicated default assertions.
8. **R8 (Quota literal prefix & key set)**: Clear every key in `service.APIKeyQuotaManagedExtraKeys` (incl. `apikey_usage_unsupported_identity`) and clear pauses ONLY on `left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_'`, sweeping all 8 existing `LIKE 'apikey_quota_%'` occurrences in `quota-extension.patch`. Keep `quota_script`, unrelated JSON, SQL `NULL` `extra` on unchanged/OAuth rows, expiration, and non-Quota pauses.
9. **R9 (Atomic credential, locked reversal & non-overlapping proxy cleanup)**: In `proxy_repo.go`, M5 runs one shared Mistral SET+WHERE expression BEFORE existing queries (`invalidateProxyProbeSnapshots` seeding `accountIDs`, expiry switches before `:764/:775`) and Quota runs one shared cleanup SQL AFTER existing `RETURNING` rows close (direct `pq.Array` binding, unified `proxy_id IS NOT DISTINCT FROM $2` switch branch, guarded by actual proxy change, with `enqueueProxyProbeAccountChanges` as single ID dedup owner). In `account_repo.go`: (a) `UpdateCredentials` folds Quota cleanup atomically into the single existing `UPDATE accounts` (`$1 = credentialsJSON`, `$2 = id`, using `pq.StringArray(...).Value()` literal, preserving SQL `NULL` `extra`, compatible with all 9 upstream `UpdateCredentials` `sqlmock` regexes, and disjoint from M5 `:1053-1056` CASE); (b) `RevertProxyFallback` leaves M5 `:4239-4245` untouched via `revertProxyFallbackOnExec` + minimal `(&accountRepository{sql: exec})` (honoring all production Ent tx paths: `dbent.TxFromContext`, method-owned `r.client.Tx`, and `dbent.ErrTxStarted` bound caller tx, zero `*r` copy, zero `schedulerCache` clear, and zero speculative `BeginTx` branch for test-only bare `*sql.DB` with `r.client == nil`), locks FIRST via `scanSingleRow` `SELECT proxy_id IS DISTINCT FROM proxy_fallback_origin_id ... FOR UPDATE`, runs inner reversal, then runs Quota cleanup by locked account ID iff `proxyChanged == true`.
10. **R10 (Subsecond 429 reuse)**: In `ratelimit_service.go:1351` (`handle429`), invoke `parseGeminiSubsecondRetryResetTime(responseBody)` ONLY when `ParseGeminiRateLimitResetTime(responseBody) == nil` and account is an official Gemini API key (`!IsGeminiThirdPartyAPIKey`). Keep 1 notification, 1 `SetRateLimited`, 400/413/422 exemption, `ctx.Err()`, and policy gates. Verify combined apply with `M5:909`.
11. **R11 (Decisions disconnect drain & pre-dispatch cancellation)**: Pass entry `reqLog` into `serveDecisions`. Call `prepareNonStreamDisconnectDrain(c, reqLog, false)` + defer cleanup before user-slot acquire and pass `slotCtx` to both `wrapReleaseOnDone` calls. Check `failoverClientGone(c)` immediately before calling `ForwardDecisions` (releasing wrapped account slot once and returning uncommitted `499` with zero upstream calls and zero billing). In `ForwardDecisions`, check `ctx.Err()` before detaching (`:110`) and before outbound `Do` (`:119`), use `detachStreamUpstreamContext(ctx, false)` for outbound HTTP only, and record `setOpsUpstreamError(c, resp.StatusCode, "", "")` before `ctx.Err()` on non-2xx after disconnect without account policy write. Call `noteForward(account, forwardResult, forwardErr)`. On complete 2xx, call `logNonStreamDisconnectBilling` + mandatory usage once, guard native and `writeSystemOneDecisions` (`:397`) writes with `failoverClientGone(c)` (preserving bridge prompt-block & projection-error ops events, while uncommitted gets `499`).
12. **R12 (Official Candy API-key headers & unmodified payload)**: In `0004-admin-channel.patch` (`account_codex_eval_service.go`), official OpenAI API key (`IsOpenAIApiKey() && siwcToken == "" && isOfficialOpenAIModelsBaseURL(apiURL)`) skips `applyOpenAICodexProbeHeaders` AND skips the caller header copy loop entirely (removing the dead `Accept` copy before unconditional `Accept: text/event-stream`), keeping Bearer/JSON/streaming `Accept`/explicit `user_agent`/`ApplyHeaderOverrides` last. Official Anthropic API key (both resolved `baseURL` and `shouldUseStandardAnthropicAPIKeyProbe` agree) sets streaming `Accept` then calls `applyClaudeAccountTestHeaders`. Keep OAuth/setup-token/relay headers and keep the captured evaluation request body 100% unmodified (`codex.go` untouched, `additional_tools` verified documented, live official acceptance of full unmodified body outside local verification scope).
13. **R13 (SIWC separate-credential state gate, locked)**: Gate OpenAI parent-account 401 `SetError` and 429 `reconcileOpenAI429State` (`:435`) on `siwcToken == ""` so separate SIWC tokens record `auth_error` or `limited` strictly in SIWC results without mutating the parent account. Keep gateway-credential 401/429 handling and Anthropic zero-state-write unchanged.
14. **R14 (Single official Mistral parser, mixed-error preservation & non-null JSON)**: Use one pure parser `mistralParseOfficialAccount(account *Account) (string, bool, error)` (no `cfg`) with thin frozen `mistralOfficialAccountEligible(account *Account) bool` delegating to it. Keep outbound URL allowlist enforcement inside `mistralValidatedBillingTargets(cfg, account)` using real non-nil `cfg`. In `queryMistralQuota` + `CNProviderQuotaService.QueryUsageForAccount`, build ONE common frozen `*MistralQuotaSnapshot` preserving both known `BudgetStatusCode`/`SubscriptionStatusCode` and non-null JSON object `BudgetParsed`/`SubscriptionParsed` (rejecting bare JSON `null`) BEFORE peer timeout or save errors, and propagate partial `*CNProviderQuotaProbeResult` (`Persisted: false` on incomplete write) alongside non-nil `error` through singleflight.
15. **R15 (Mistral background refresh without `cnQuotaProber` changes)**: Keep `cnQuotaProber` unchanged (zero upstream interface or test-double edits). Keep single map initialization in `NewCNProviderBalanceCheckService` (zero duplicate lazy init or orphan key scan). Collect active official Mistral accounts (incl. paused) in `collectAccountProbeTargets`, filter with single `mistralValidatedBillingTargets(s.cfg, account)` call, skip relays and allowlist-blocked targets silently, reload and recheck with `mistralValidatedBillingTargets(s.cfg, freshAccount)` in worker callback (zero redundant `account != nil`), then call existing `s.quotaService.QueryUsage(ctx, freshAccount.ID)`. Inspect partial `result.mistralObservation` (falling back to `result.StatusCode`) even when `err != nil` for 15m backoff on 401/403/429 under `mistralMu`, reset on identity change, prune expired/inactive in one locked pass over `mistralNextEligibleAt`, zero secrets in keys/logs, bypass for manual probes, return `cnBalanceCleared` iff `err == nil && result.Persisted == true`.
16. **R16 (Migration 253 & Ent validators)**: Add `backend/migrations/253_mistral_channel_monitor_provider.sql` unioning existing `channel_monitors_provider_check` and `channel_monitor_request_templates_provider_check` with `provider = 'mistral'` (fail clearly if expected check absent). Update both Ent schemas, generated `Provider` enums + `ProviderValidator`, and `ent/migrate/schema.go:626,779`.
17. **R17 (Single fetcher path, stale-identity error & wallet-aware status)**: Register `mistral` in `channel_monitor_const.go`, `monitorProviders` (`quota`-only, NOT `probeCapableProviders`), and `channel_monitor_handler.go:43,67` (`oneof` binding tags). Validate Mistral pure eligibility via `mistralOfficialAccountEligible(account)` in `monitorAccountQuotaCapability` (`:221`, callers `:426,:540` unchanged). Use ONE real production + test path `Fetch -> fetchShared(accountID int64, preloaded ...*Account) -> fetchUncached(ctx context.Context, accountID int64, now time.Time, preloaded ...*Account)` (preserving upstream direct calls `fetchShared(13)`/`fetchShared(14)`/`fetchUncached(ctx, 77, now)`, zero bypassed wrappers, zero closure-thunk signature contortion, explicit non-variadic `identityKey string` on `cachedSnapshot`/`storeSnapshot`, passing parsed `(mode, allowAPIFallback)` directly into `fetchMistralQuota` without re-parsing inside `fetchMistralQuota`). Compute Mistral `identityKey` via `mistralParseOfficialAccount` + stable invalid marker (no raw invalid extra values). On failed pre-publish reload/eligibility/identity check (including `allow_api_fallback`-only switches), DO NOT cache AND return an uncached `mistral_quota` error snapshot (`Success: false`, distinct stale text — never `"linked account not found"`), preserving `CredentialInvalid` (`failed`) precedence when 401/403 was observed (even on peer timeout or save error). Apply Flow B8 status table strictly (`failed` > `error` > `operational`/`degraded`, conservative unknown PayG vs scheduler explicit-`false`). Use `degraded_reason` in `quotaDegradedHint` when `source == "mistral_quota"`. Keep source/window doc lists complete in `domain/channel_monitor_quota.go` and `channelMonitor.ts` (including `ollama_quota` and `mistral_quota`).
18. **R18 (Monitor UI & Mistral wrapped errors)**: Add `'mistral'` across `channelMonitor.ts`, `constants/channelMonitor.ts` (`:46,:59`), `ProviderIcon.vue` (reusing `PlatformIcon.vue` mark), `MonitorFormDialog.vue` (generalize `QUOTA_ONLY_PROVIDERS` for `:504,:686,:694`), `MonitorFiltersBar.vue`, `MonitorQuotaView.vue` (localized no-budget/PayG text without progress bar when `no_budget`, AND full wrapped backend-sanitized error text without 48-char truncation when `snapshot?.source === 'mistral_quota'`), EN/ZH `dashboard.ts`, plus user-approved `useChannelMonitorFormat.ts`, `MonitorCard.vue`, and `ChannelMonitorView.grok.spec.ts` (`11 -> 12` button count + 12-provider comment).
19. **R19 (Item 10 Fix A & 5 gated specs)**: Keep all 5 approved specs (`.trellis/spec/backend/{api-key-quota,runtime-installation,gemini-decisions}.md`, `.trellis/spec/frontend/{hook-guidelines,state-management}.md`) synced with final code, zero semicolons in edited prose, STE-100 sentence lengths, and `<= 6` sentences per edited paragraph via topic-boundary splits in the 3 backend specs (zero wording changes, ONLY after approval), with zero code change for Item 10.
20. **R20 (Patch hygiene & ordered matrix apply)**: `-U3` LF on `v0.2.30`, `gofmt -w` on all edited Go sources, disjoint `M1..M6` & `M5 -> M1`, clean ordered apply across standalone QE, MP, CC, GD, `M->Q` & `Q->M` fwd/rev, `GD+M5` on `ratelimit_service.go`, and full 16/16 actual builder order (`scripts/build.py:74,83`, Candy `texmath.js` rev caveat).
21. **R21 (Build-only Go & tightened plugin tests)**: Zero manual `go build`/`vet`/`test`/`run`. Run Go exclusively via `scripts/build.py` (`-tags=unit`). Cover all Phase B logic in tightened plugin tests with zero sleeps, zero unbounded waits, strict relay-call rejection, 15m deadline assertions, `RowsWillBeClosed` + rollback + outbox + atomic `UpdateCredentials` + locked `RevertProxyFallback` coverage (without stacking fragile dynamic `sqlmock` hacks), pre-dispatch cancellation barriers, settled-balance script-change regression, `proxies.getAllWithCount` mock fix, and real keyboard filter selection. Do NOT add extra Go wrapper functions calling upstream Go tests.
22. **R22 (Real PostgreSQL 17.5 verification via PGlite 0.3.14)**: Execute the complete PGlite 0.3.14 harness in §4 against patched `243 -> 253` SQL, patched `proxy_repo`/`account_repo` cleanup SQL, atomic single-`UPDATE` `UpdateCredentials` SQL (incl. SQL `NULL` `extra`, unchanged credentials, OAuth, changed API-key, wildcard trap), and locked `RevertProxyFallback` SQL (`FOR UPDATE`, clean row, no-op, non-fallback, rollback). Report upstream `//go:build integration` suites explicitly as skipped under `-tags=unit`.
23. **R23 (Bound Add-on A Chromium & frontend verification)**: Baseline 65 PNGs verified at `<artifact-dir>/stage2-verify/` (`2880x1800`). Stage 2 captures fresh `1440x900 2x` built-host Chromium screenshots with zero JS/page errors across EN/ZH, light/dark, narrow widths, real keyboard (`Tab`, `Arrow`, `Enter`, `Escape` with committed selection & filtered results), disabled modes (`probe`, `quota_probe`), visible script heading/pending skeleton/error states, valid `run.target` Codex loading state, wrapped Mistral monitor errors, high-count overflow/scroll (12 real providers + >15 linked accounts + high-row-count account & monitor tables), and create/edit save + `Escape` dismissal states (§4.7), plus `check:i18n`, `typecheck`, `lint:check`, plugin Vitest, and all 5 upstream Vitest specs.
24. **R24 (Bound Add-on B cross-platform, runtime smoke & stop rule)**: Verify all 5 server + 5 installer binaries are newer than every modified source, Darwin `arm64` `-version`, `-help`, AND setup-mode startup/HTTP `200` `/setup/status`/`SIGTERM` exit `143` smoke pass with separate empty-dir checks, guaranteed cleanup trap, and zero lingering listeners (recording the verified normal-mode DB+Redis teardown boundary honestly), and foreign Linux/Windows static audit confirms zero OS-specific drift. Stop and ask the coordinator if blocked instead of inventing new flows, types, or file splits.

---

## 4. Executable Stage 2 Verification Commands and Baseline Index

### Baseline UI Preview Index (`<artifact-dir>/stage2-verify/`, 65 PNGs, all `2880x1800`)

- `{en-light,en-dark,zh-light,zh-dark}-{create-install,pending-focus,unknown-size}.png` (12)
- `{en-light,en-dark,zh-light,zh-dark}-progress-{0,150,300}.png` (12)
- `{en-light,en-dark,zh-light,zh-dark}-{glibc-submit,failed,ready,create-payg,quota-hover}.png` (20)
- `{en-light,en-dark,zh-light,zh-dark}-{edit,edit-reopen,edit-ready,edit-payg}.png` (16)
- `en-light-{create-missing,pending-download}.png` (2), `zh-light-{extracting,verifying,scroll-flip}.png` (3)

### Ordered Executable Stage 2 Verification Commands

1. **Task validation & package rules**:
   ```sh
   PYTHONDONTWRITEBYTECODE=1 python3 -B .trellis/scripts/task.py validate .trellis/tasks/12-17-mistral-plugin-comprehensive-slimming
   PYTHONDONTWRITEBYTECODE=1 python3 -B .trellis/scripts/get_context.py --mode packages
   ```

2. **Ordered patch composition, reversal, whitespace, and `gofmt` matrix** (exact Candy filenames and exact `scripts/build.py:74,83` 16-patch build order on isolated `<tmp>` `v0.2.30` tag `bbdd6de93857a7c3c1a678488f9a963ba4406896` clone, trashed after):
   ```sh
   set -eu
   BASE=$(mktemp -d)
   git clone --depth 1 --branch v0.2.30 https://github.com/Wei-Shaw/sub2api.git "$BASE/v0230"
   test "$(git -C "$BASE/v0230" rev-parse HEAD)" = "bbdd6de93857a7c3c1a678488f9a963ba4406896"

   # 2a. Standalone QE (forward + reverse)
   cp -a "$BASE/v0230" "$BASE/t-qe"
   git -C "$BASE/t-qe" apply --check --binary "$PWD/plugins/sub2api-quota-extension/patches/quota-extension.patch"
   git -C "$BASE/t-qe" apply --binary "$PWD/plugins/sub2api-quota-extension/patches/quota-extension.patch"
   git -C "$BASE/t-qe" apply --reverse --check --binary "$PWD/plugins/sub2api-quota-extension/patches/quota-extension.patch"

   # 2b. Standalone MP 0001..0006 (forward + reverse)
   cp -a "$BASE/v0230" "$BASE/t-mp"
   for p in 0001-platform-catalog.patch 0002-runtime-install.patch 0003-runtime-session.patch 0004-gateway-forwarding.patch 0005-quota-account-policy.patch 0006-admin-ui.patch
   do
     git -C "$BASE/t-mp" apply --check --binary "$PWD/plugins/sub2api-mistral-provider/patches/$p"
     git -C "$BASE/t-mp" apply --binary "$PWD/plugins/sub2api-mistral-provider/patches/$p"
   done
   for p in 0006-admin-ui.patch 0005-quota-account-policy.patch 0004-gateway-forwarding.patch 0003-runtime-session.patch 0002-runtime-install.patch 0001-platform-catalog.patch
   do
     git -C "$BASE/t-mp" apply --reverse --check --binary "$PWD/plugins/sub2api-mistral-provider/patches/$p"
     git -C "$BASE/t-mp" apply --reverse --binary "$PWD/plugins/sub2api-mistral-provider/patches/$p"
   done

   # 2c. Standalone CC 0001..0007 (forward) and Standalone GD (forward + reverse)
   cp -a "$BASE/v0230" "$BASE/t-cc"
   for p in 0001-evaluation-core.patch 0002-evaluation-data.patch 0003-vendor-assets.patch 0004-admin-channel.patch 0005-inspection.patch 0006-evaluation-ui.patch 0007-sub2api-integration.patch
   do
     git -C "$BASE/t-cc" apply --check --binary "$PWD/plugins/codex-candy-eval/patches/$p"
     git -C "$BASE/t-cc" apply --binary "$PWD/plugins/codex-candy-eval/patches/$p"
   done
   cp -a "$BASE/v0230" "$BASE/t-gd"
   git -C "$BASE/t-gd" apply --check --binary "$PWD/plugins/gemini-decisions/patches/gemini-decisions.patch"
   git -C "$BASE/t-gd" apply --binary "$PWD/plugins/gemini-decisions/patches/gemini-decisions.patch"
   git -C "$BASE/t-gd" apply --reverse --check --binary "$PWD/plugins/gemini-decisions/patches/gemini-decisions.patch"

   # 2d. Both M->Q and Q->M orders (forward + reverse), plus GD+M5 coexistence on ratelimit_service.go
   cp -a "$BASE/v0230" "$BASE/t-mq"
   for p in 0001-platform-catalog.patch 0002-runtime-install.patch 0003-runtime-session.patch 0004-gateway-forwarding.patch 0005-quota-account-policy.patch 0006-admin-ui.patch
   do
     git -C "$BASE/t-mq" apply --binary "$PWD/plugins/sub2api-mistral-provider/patches/$p"
   done
   git -C "$BASE/t-mq" apply --binary "$PWD/plugins/sub2api-quota-extension/patches/quota-extension.patch"
   git -C "$BASE/t-mq" apply --reverse --binary "$PWD/plugins/sub2api-quota-extension/patches/quota-extension.patch"
   for p in 0006-admin-ui.patch 0005-quota-account-policy.patch 0004-gateway-forwarding.patch 0003-runtime-session.patch 0002-runtime-install.patch 0001-platform-catalog.patch
   do
     git -C "$BASE/t-mq" apply --reverse --binary "$PWD/plugins/sub2api-mistral-provider/patches/$p"
   done

   cp -a "$BASE/v0230" "$BASE/t-qm"
   git -C "$BASE/t-qm" apply --binary "$PWD/plugins/sub2api-quota-extension/patches/quota-extension.patch"
   for p in 0001-platform-catalog.patch 0002-runtime-install.patch 0003-runtime-session.patch 0004-gateway-forwarding.patch 0005-quota-account-policy.patch 0006-admin-ui.patch
   do
     git -C "$BASE/t-qm" apply --binary "$PWD/plugins/sub2api-mistral-provider/patches/$p"
   done
   for p in 0006-admin-ui.patch 0005-quota-account-policy.patch 0004-gateway-forwarding.patch 0003-runtime-session.patch 0002-runtime-install.patch 0001-platform-catalog.patch
   do
     git -C "$BASE/t-qm" apply --reverse --binary "$PWD/plugins/sub2api-mistral-provider/patches/$p"
   done
   git -C "$BASE/t-qm" apply --reverse --binary "$PWD/plugins/sub2api-quota-extension/patches/quota-extension.patch"

   cp -a "$BASE/v0230" "$BASE/t-gdm5"
   git -C "$BASE/t-gdm5" apply --binary "$PWD/plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch"
   git -C "$BASE/t-gdm5" apply --binary "$PWD/plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch"
   git -C "$BASE/t-gdm5" apply --binary "$PWD/plugins/gemini-decisions/patches/gemini-decisions.patch"

   # 2e. Exact 16/16 builder order matching scripts/build.py:74,83 (sorted plugins, sorted patches)
   cp -a "$BASE/v0230" "$BASE/composed"
   for p in \
     plugins/codex-candy-eval/patches/0001-evaluation-core.patch \
     plugins/codex-candy-eval/patches/0002-evaluation-data.patch \
     plugins/codex-candy-eval/patches/0003-vendor-assets.patch \
     plugins/codex-candy-eval/patches/0004-admin-channel.patch \
     plugins/codex-candy-eval/patches/0005-inspection.patch \
     plugins/codex-candy-eval/patches/0006-evaluation-ui.patch \
     plugins/codex-candy-eval/patches/0007-sub2api-integration.patch \
     plugins/gemini-decisions/patches/gemini-decisions.patch \
     plugins/gemini-signature-rectifier/patches/gemini-signature-rectifier.patch \
     plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch \
     plugins/sub2api-mistral-provider/patches/0002-runtime-install.patch \
     plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch \
     plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch \
     plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch \
     plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch \
     plugins/sub2api-quota-extension/patches/quota-extension.patch
   do
     git -C "$BASE/composed" apply --check --binary "$PWD/$p"
     git -C "$BASE/composed" apply --binary "$PWD/$p"
   done

   # 2f. Split whitespace & gofmt on all modified composed Go files and plugin Go tests
   for repo in . plugins/sub2api-quota-extension plugins/sub2api-mistral-provider plugins/codex-candy-eval plugins/gemini-decisions
   do
     git -C "$repo" diff --check -- . ':!*.patch'
     git -C "$repo" -c core.whitespace=-space-before-tab diff --check -- '*.patch'
   done
   git -C "$BASE/composed" diff --check -- ':!backend/internal/codexeval/web/vendor/*'
   gofmt -l \
     "$BASE/composed/backend/internal/service/account_usage_service.go" \
     "$BASE/composed/backend/internal/repository/proxy_repo.go" \
     "$BASE/composed/backend/internal/repository/account_repo.go" \
     "$BASE/composed/backend/internal/service/ratelimit_service.go" \
     "$BASE/composed/backend/internal/handler/gemini_decisions_handler.go" \
     "$BASE/composed/backend/internal/service/gemini_decisions_service.go" \
     "$BASE/composed/backend/internal/service/account_codex_eval_service.go" \
     "$BASE/composed/backend/internal/service/cn_provider_balance_check_service.go" \
     "$BASE/composed/backend/internal/service/cn_provider_quota_service.go" \
     "$BASE/composed/backend/internal/service/mistral_usage.go" \
     "$BASE/composed/backend/internal/service/channel_monitor_const.go" \
     "$BASE/composed/backend/internal/service/channel_monitor_validate.go" \
     "$BASE/composed/backend/internal/service/channel_monitor_quota_fetcher.go" \
     "$BASE/composed/backend/internal/handler/admin/channel_monitor_handler.go" \
     "$BASE/composed/backend/internal/domain/channel_monitor_quota.go" \
     "$BASE/composed/backend/ent/schema/channel_monitor.go" \
     "$BASE/composed/backend/ent/schema/channel_monitor_request_template.go" \
     "$BASE/composed/backend/ent/channelmonitor/channelmonitor.go" \
     "$BASE/composed/backend/ent/channelmonitorrequesttemplate/channelmonitorrequesttemplate.go" \
     "$BASE/composed/backend/ent/migrate/schema.go" \
     plugins/sub2api-quota-extension/tests/test_account_repo_quota_test.go \
     plugins/sub2api-quota-extension/tests/test_upstream_quota_test.go \
     plugins/sub2api-mistral-provider/tests/test_account_repo_mistral_quota_test.go \
     plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go \
     plugins/codex-candy-eval/tests/test_service_account_codex_eval_service_test.go \
     plugins/codex-candy-eval/tests/test_codexeval_codex_test.go \
     plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go \
     plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go
   ```

3. **Full 5-target build & `-tags=unit` Go + plugin Vitest suites (ONLY permitted Go entry)**:
   ```sh
   UPSTREAM_TAG=v0.2.30 PYTHONDONTWRITEBYTECODE=1 COPYFILE_DISABLE=1 python3 -B scripts/build.py
   ```

4. **Patched frontend static, Vitest, and production dist build** (in `$BASE/composed/frontend`, generating `pnpm-workspace.yaml` matching `scripts/build.py:183-188,229-235` before frozen install, outputting SPA to `$BASE/composed/backend/internal/web/dist`):
   ```sh
   (cd "$BASE/composed/frontend" && \
     PYTHONDONTWRITEBYTECODE=1 python3 -B -c '
import json, pathlib
pkg = json.loads(pathlib.Path("package.json").read_text())
ws = dict(pkg.get("pnpm") or {})
ws.update(ignoreScripts=False, dangerouslyAllowAllBuilds=True, strictPeerDependencies=False)
pathlib.Path("pnpm-workspace.yaml").write_text(json.dumps(ws, indent=2) + "\n")
' && \
     COREPACK_ENABLE_DOWNLOAD_PROMPT=0 COREPACK_ENABLE_AUTO_PIN=0 COREPACK_ENABLE_PROJECT_SPEC=0 corepack pnpm@12.16.1 install --frozen-lockfile && \
     corepack pnpm@12.16.1 check:i18n && \
     corepack pnpm@12.16.1 typecheck && \
     corepack pnpm@12.16.1 lint:check && \
     corepack pnpm@12.16.1 exec vitest run \
       src/utils/__tests__/embedded-url.spec.ts \
       src/components/account/__tests__/AccountUsageCell.spec.ts \
       src/views/admin/__tests__/ChannelMonitorView.grok.spec.ts \
       src/views/admin/__tests__/MonitorFormDialog.accountSelector.spec.ts \
       src/components/common/__tests__/MonitorQuotaView.spec.ts && \
     corepack pnpm@12.16.1 build)
   ```

5. **Executable PostgreSQL 17.5 SQL, migration `253`, legacy history JSON, full managed-key + Mistral combined cleanup, and inter-step rollback harness** (ephemeral `<tmp>` PGlite `0.3.14` using package-local ESM resolution, zero manual `go`, guaranteed cleanup):
   ```sh
   set -eu
   TMP_PG=$(mktemp -d)
   cleanup_pg() {
     if [ -d "$TMP_PG" ]
     then
       /usr/bin/trash "$TMP_PG"
     fi
   }
   trap cleanup_pg EXIT
   mkdir -p "$TMP_PG"
   npm --prefix "$TMP_PG" install --no-save @electric-sql/pglite@0.3.14
   cat > "$TMP_PG/verify-phaseb.mjs" <<'JS'
   import assert from 'node:assert/strict'
   import fs from 'node:fs'
   import path from 'node:path'
   import { PGlite } from '@electric-sql/pglite'

   const composed = process.env.COMPOSED
   const m243 = fs.readFileSync(path.join(composed, 'backend/migrations/243_ollama_cloud_channel_monitor_provider.sql'), 'utf8')
   const m253 = fs.readFileSync(path.join(composed, 'backend/migrations/253_mistral_channel_monitor_provider.sql'), 'utf8')
   const quotaKeysSrc = fs.readFileSync(path.join(composed, 'backend/internal/service/account_upstream_quota.go'), 'utf8')
   const proxyRepoSrc = fs.readFileSync(path.join(composed, 'backend/internal/repository/proxy_repo.go'), 'utf8')
   const accountRepoSrc = fs.readFileSync(path.join(composed, 'backend/internal/repository/account_repo.go'), 'utf8')
   const mistralRepoSrc = fs.readFileSync(path.join(composed, 'backend/internal/repository/account_repo_mistral_quota.go'), 'utf8')

   // Verify patched Go sources contain exact literal prefix, mistralQuotaCleanupSQL, and zero remaining LIKE 'apikey_quota_%'
   assert.doesNotMatch(proxyRepoSrc, /LIKE\s+'apikey_quota_%'/)
   assert.doesNotMatch(accountRepoSrc, /LIKE\s+'apikey_quota_%'/)
   assert.match(proxyRepoSrc, /left\(COALESCE\(temp_unschedulable_reason,\s*''\),\s*13\)\s*=\s*'apikey_quota_'/)
   assert.match(proxyRepoSrc, /mistralQuotaCleanupSQL\(/)
   assert.match(accountRepoSrc, /left\(COALESCE\(temp_unschedulable_reason,\s*''\),\s*13\)\s*=\s*'apikey_quota_'/)
   assert.match(mistralRepoSrc, /func mistralQuotaCleanupSQL\(/)

   // Extract complete 13-key APIKeyQuotaManagedExtraKeys directly from composed source
   const managedKeys = [
     'apikey_usage_unsupported_identity',
     'apikey_quota_exhausted',
     'apikey_quota_balance_exhausted',
     'apikey_quota_5h_used_percent',
     'apikey_quota_5h_reset_at',
     'apikey_quota_1d_used_percent',
     'apikey_quota_1d_reset_at',
     'apikey_quota_7d_used_percent',
     'apikey_quota_7d_reset_at',
     'apikey_quota_30d_used_percent',
     'apikey_quota_30d_reset_at',
     'apikey_quota_total_used_percent',
     'apikey_quota_total_reset_at',
   ]
   for (const k of managedKeys) {
     assert.ok(quotaKeysSrc.includes(`"${k}"`), `missing managed key in source: ${k}`)
   }

   // Exact mistralQuotaCleanupSQL("extra") expression from account_repo_mistral_quota.go:48
   const mistralCleanupExpr = `(SELECT CASE WHEN _h.h = '{}'::jsonb THEN _c.c - 'model_rate_limits' ELSE jsonb_set(_c.c, '{model_rate_limits}'::text[], _h.h, true) END FROM LATERAL (SELECT (extra) AS e) _raw CROSS JOIN LATERAL (SELECT (CASE WHEN jsonb_typeof(_raw.e) = 'object' THEN _raw.e ELSE '{}'::jsonb END) - 'mistral_usage_snapshot' AS c) _c CROSS JOIN LATERAL (SELECT CASE WHEN jsonb_typeof(_c.c -> 'model_rate_limits') = 'object' THEN (_c.c -> 'model_rate_limits') - ARRAY['mistral:shared', 'mistral:vibe', 'mistral:api', 'mistral:overage']::text[] ELSE '{}'::jsonb END AS h) _h)`

   const db = new PGlite()
   const ver = await db.query('SELECT version() AS v')
   assert.match(ver.rows[0].v, /PostgreSQL 17\./)

   // 5a. Baseline monitor/template/history tables + actual 243 + legacy rows + legacy/NULL history JSON
   await db.exec(`
     CREATE TABLE channel_monitors (
       id BIGSERIAL PRIMARY KEY,
       provider TEXT NOT NULL,
       CONSTRAINT channel_monitors_provider_check CHECK (provider IN ('openai','anthropic','gemini','grok','antigravity','kimi','zhipu','deepseek','minimax','opencode_go'))
     );
     CREATE TABLE channel_monitor_request_templates (
       id BIGSERIAL PRIMARY KEY,
       provider TEXT NOT NULL,
       CONSTRAINT channel_monitor_request_templates_provider_check CHECK (provider IN ('openai','anthropic','gemini','grok','antigravity','kimi','zhipu','deepseek','minimax','opencode_go'))
     );
     CREATE TABLE channel_monitor_histories (
       id BIGSERIAL PRIMARY KEY,
       monitor_id BIGINT NOT NULL REFERENCES channel_monitors(id),
       quota_snapshot JSONB NULL
     );
   `)
   await db.exec(m243)
   const legacyMon = await db.query("INSERT INTO channel_monitors (provider) VALUES ('openai'), ('ollama_cloud') RETURNING id, provider")
   assert.equal(legacyMon.rows.length, 2)
   await db.query("INSERT INTO channel_monitor_request_templates (provider) VALUES ('openai'), ('ollama_cloud')")
   await db.query(
     "INSERT INTO channel_monitor_histories (monitor_id, quota_snapshot) VALUES ($1, $2::jsonb), ($1, NULL)",
     [legacyMon.rows[0].id, JSON.stringify({ source: 'usage', success: true, tiers: [{ window: '5h', used_percent: 42 }], fetched_at: '2026-12-19T00:00:00Z' })]
   )

   // 5b. Apply actual patched 253 and assert union preservation, mistral, SQLSTATE 23514, legacy + new JSON
   await db.exec(m253)
   const mistralMon = await db.query("INSERT INTO channel_monitors (provider) VALUES ('mistral') RETURNING id")
   assert.equal(mistralMon.rows.length, 1)
   await db.query("INSERT INTO channel_monitor_request_templates (provider) VALUES ('mistral')")
   await db.query("INSERT INTO channel_monitors (provider) VALUES ('openai')")
   await assert.rejects(
     () => db.query("INSERT INTO channel_monitors (provider) VALUES ('bogus_provider')"),
     (err) => err && err.code === '23514'
   )
   await assert.rejects(
     () => db.query("INSERT INTO channel_monitor_request_templates (provider) VALUES ('bogus_provider')"),
     (err) => err && err.code === '23514'
   )
   await db.query(
     "INSERT INTO channel_monitor_histories (monitor_id, quota_snapshot) VALUES ($1, $2::jsonb)",
     [mistralMon.rows[0].id, JSON.stringify({ source: 'mistral_quota', success: true, degraded_reason: 'no_budget', tiers: [{ window: 'vibe', used_percent: 0, no_budget: true, payg_enabled: false }], fetched_at: '2026-12-20T00:00:00Z' })]
   )
   const hist = await db.query('SELECT id, quota_snapshot FROM channel_monitor_histories ORDER BY id')
   assert.equal(hist.rows.length, 3)
   assert.equal(hist.rows[0].quota_snapshot.source, 'usage')
   assert.equal(hist.rows[0].quota_snapshot.degraded_reason, undefined)
   assert.equal(hist.rows[1].quota_snapshot, null)
   assert.equal(hist.rows[2].quota_snapshot.degraded_reason, 'no_budget')
   assert.equal(hist.rows[2].quota_snapshot.tiers[0].no_budget, true)
   assert.equal(hist.rows[2].quota_snapshot.tiers[0].payg_enabled, false)

   // 5c. Missing expected constraint must fail clearly
   const dbMissing = new PGlite()
   await dbMissing.exec('CREATE TABLE channel_monitors (id BIGSERIAL PRIMARY KEY, provider TEXT NOT NULL); CREATE TABLE channel_monitor_request_templates (id BIGSERIAL PRIMARY KEY, provider TEXT NOT NULL);')
   await assert.rejects(() => dbMissing.exec(m253))
   await dbMissing.close()

   // 5d. Accounts cleanup SQL: 4 row classes (Quota-only, wildcard trap, Mistral-only, combined Quota+Mistral)
   await db.exec(`
     CREATE TABLE accounts (
       id BIGSERIAL PRIMARY KEY,
       type TEXT NOT NULL,
       platform TEXT NOT NULL,
       proxy_id BIGINT NULL,
       credentials JSONB NOT NULL DEFAULT '{}'::jsonb,
       extra JSONB NOT NULL DEFAULT '{}'::jsonb,
       temp_unschedulable_until TIMESTAMPTZ NULL,
       temp_unschedulable_reason TEXT NULL
     );
   `)
   const allManagedObj = Object.fromEntries(managedKeys.map((k) => [k, 'stale']))
   const mistralExtra = {
     mistral_usage_snapshot: { vibe: { used: 100 } },
     model_rate_limits: { 'mistral:shared': '2099-01-01', 'mistral:vibe': '2099-01-01', 'mistral:api': '2099-01-01', 'mistral:overage': '2099-01-01', 'other-model': '2099-01-01' },
   }
   await db.query(
     `INSERT INTO accounts (id, type, platform, proxy_id, extra, temp_unschedulable_until, temp_unschedulable_reason) VALUES
       (1, 'apikey', 'openai', 10, $1::jsonb, NOW() + interval '1 hour', 'apikey_quota_window_exhausted'),
       (2, 'apikey', 'openai', 10, $2::jsonb, NOW() + interval '1 hour', 'apikey_quotaXfoo'),
       (3, 'apikey', 'mistral', 10, $3::jsonb, NOW() + interval '1 hour', 'upstream_429'),
       (4, 'apikey', 'mistral', 10, $4::jsonb, NOW() + interval '1 hour', 'apikey_quota_balance_exhausted')`,
     [
       JSON.stringify({ quota_script: 'keep', keep_me: 1, ...allManagedObj }),
       JSON.stringify({ apikey_quota_exhausted: true }),
       JSON.stringify(mistralExtra),
       JSON.stringify({ quota_script: 'keep-both', keep_me: 4, ...allManagedObj, ...mistralExtra }),
     ]
   )

   // 5e. Inter-step transaction rollback: run Mistral cleanup, fail before Quota cleanup commits, assert both preserved
   await db.exec('BEGIN')
   await db.query(`UPDATE accounts SET extra = ${mistralCleanupExpr} WHERE proxy_id = 10 AND platform = 'mistral' AND type = 'apikey'`)
   await db.exec('ROLLBACK')
   const afterInterStepRb = await db.query('SELECT extra, temp_unschedulable_reason FROM accounts WHERE id = 4')
   assert.ok(afterInterStepRb.rows[0].extra.mistral_usage_snapshot)
   assert.equal(afterInterStepRb.rows[0].extra.apikey_quota_exhausted, 'stale')
   assert.equal(afterInterStepRb.rows[0].temp_unschedulable_reason, 'apikey_quota_balance_exhausted')

   // 5f. Execute actual Mistral cleanup then complete 13-key literal-prefix Quota cleanup sequentially
   await db.exec('BEGIN')
   const mRes = await db.query(
     `UPDATE accounts SET extra = ${mistralCleanupExpr}
      WHERE proxy_id = 10 AND platform = 'mistral' AND type = 'apikey'
        AND (extra ? 'mistral_usage_snapshot' OR extra ? 'model_rate_limits')
      RETURNING id`
   )
   assert.deepEqual(mRes.rows.map((r) => Number(r.id)).sort((a, b) => a - b), [3, 4])
   const qRes = await db.query(
     `UPDATE accounts
      SET
        extra = extra - $1::text[],
        temp_unschedulable_until = CASE WHEN left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_' THEN NULL ELSE temp_unschedulable_until END,
        temp_unschedulable_reason = CASE WHEN left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_' THEN NULL ELSE temp_unschedulable_reason END
      WHERE proxy_id = 10 AND type = 'apikey'
        AND (extra ?| $1::text[] OR left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_')
      RETURNING id`,
     [managedKeys]
   )
   assert.deepEqual(qRes.rows.map((r) => Number(r.id)).sort((a, b) => a - b), [1, 2, 4])
   await db.exec('COMMIT')

   const rows = await db.query('SELECT id, extra, temp_unschedulable_reason FROM accounts ORDER BY id')
   // Row 1: Quota-only cleaned, script + unrelated kept
   assert.equal(rows.rows[0].extra.quota_script, 'keep')
   assert.equal(rows.rows[0].extra.keep_me, 1)
   for (const k of managedKeys) {
     assert.equal(rows.rows[0].extra[k], undefined)
   }
   assert.equal(rows.rows[0].temp_unschedulable_reason, null)
   // Row 2: wildcard trap pause preserved
   assert.equal(rows.rows[1].temp_unschedulable_reason, 'apikey_quotaXfoo')
   // Row 3: Mistral-only cleaned, other-model + upstream_429 preserved
   assert.equal(rows.rows[2].extra.mistral_usage_snapshot, undefined)
   assert.deepEqual(rows.rows[2].extra.model_rate_limits, { 'other-model': '2099-01-01' })
   assert.equal(rows.rows[2].temp_unschedulable_reason, 'upstream_429')
   // Row 4: combined Quota+Mistral cleaned by both owners, script + keep_me + other-model preserved
   assert.equal(rows.rows[3].extra.quota_script, 'keep-both')
   assert.equal(rows.rows[3].extra.keep_me, 4)
   assert.equal(rows.rows[3].extra.mistral_usage_snapshot, undefined)
   assert.deepEqual(rows.rows[3].extra.model_rate_limits, { 'other-model': '2099-01-01' })
   for (const k of managedKeys) {
     assert.equal(rows.rows[3].extra[k], undefined)
   }
   assert.equal(rows.rows[3].temp_unschedulable_reason, null)

   // 5g. Actual 2-arg atomic UpdateCredentials ($1=credentials, $2=id) with host/M5 CASE branches, SQL NULL, OAuth, changed API-key, wildcard trap
   await db.exec('ALTER TABLE accounts ALTER COLUMN extra DROP NOT NULL; ALTER TABLE accounts ADD COLUMN proxy_fallback_origin_id BIGINT NULL; ALTER TABLE accounts ADD COLUMN deleted_at TIMESTAMPTZ NULL;')
   const pgArrayLit = `'{${managedKeys.map((k) => `"${k}"`).join(',')}}'::text[]`
   await db.query(
     `INSERT INTO accounts (id, type, platform, proxy_id, proxy_fallback_origin_id, credentials, extra, temp_unschedulable_until, temp_unschedulable_reason) VALUES
       (5, 'apikey', 'openai', 10, NULL, '{"api_key":"old"}'::jsonb, NULL, NOW() + interval '1 hour', 'apikey_quota_window_exhausted'),
       (6, 'oauth', 'openai', 10, NULL, '{"token":"old"}'::jsonb, NULL, NOW() + interval '1 hour', 'apikey_quota_window_exhausted'),
       (7, 'apikey', 'mistral', 10, NULL, '{"api_key":"old"}'::jsonb, $1::jsonb, NOW() + interval '1 hour', 'apikey_quota_window_exhausted'),
       (8, 'apikey', 'openai', 10, NULL, '{"api_key":"old"}'::jsonb, $2::jsonb, NOW() + interval '1 hour', 'apikey_quotaXfoo'),
       (9, 'apikey', 'mistral', 20, 10, '{"api_key":"k"}'::jsonb, $1::jsonb, NOW() + interval '1 hour', 'apikey_quota_window_exhausted'),
       (10, 'apikey', 'openai', 10, 10, '{"api_key":"k"}'::jsonb, $2::jsonb, NOW() + interval '1 hour', 'apikey_quota_window_exhausted'),
       (11, 'apikey', 'openai', 20, 10, '{"api_key":"k"}'::jsonb, '{}'::jsonb, NULL, NULL),
       (12, 'apikey', 'openai', 10, NULL, '{"api_key":"k"}'::jsonb, $2::jsonb, NOW() + interval '1 hour', 'apikey_quota_window_exhausted')`,
     [JSON.stringify({ quota_script: 'keep-both', keep_me: 7, ...allManagedObj, ...mistralExtra }), JSON.stringify({ quota_script: 'keep', ...allManagedObj })]
   )
   const atomicCredUpdate = `UPDATE accounts
     SET
       credentials = $1::jsonb,
       extra = (CASE
         WHEN platform = 'mistral' AND type = 'apikey' AND credentials IS DISTINCT FROM $1::jsonb THEN ${mistralCleanupExpr}
         WHEN type = 'apikey' AND credentials IS DISTINCT FROM $1::jsonb THEN COALESCE(extra, '{}'::jsonb)
         ELSE extra
       END) - CASE WHEN type = 'apikey' AND credentials IS DISTINCT FROM $1::jsonb THEN ${pgArrayLit} ELSE ARRAY[]::text[] END,
       temp_unschedulable_until = CASE WHEN type = 'apikey' AND credentials IS DISTINCT FROM $1::jsonb AND left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_' THEN NULL ELSE temp_unschedulable_until END,
       temp_unschedulable_reason = CASE WHEN type = 'apikey' AND credentials IS DISTINCT FROM $1::jsonb AND left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_' THEN NULL ELSE temp_unschedulable_reason END
     WHERE id = $2 AND deleted_at IS NULL`
   // Unchanged API-key JSON preserves SQL NULL extra and existing pause
   await db.query(atomicCredUpdate, [JSON.stringify({ api_key: 'old' }), 5])
   const r5 = await db.query('SELECT extra, temp_unschedulable_reason FROM accounts WHERE id = 5')
   assert.equal(r5.rows[0].extra, null)
   assert.equal(r5.rows[0].temp_unschedulable_reason, 'apikey_quota_window_exhausted')
   // Changed OAuth JSON preserves SQL NULL extra and existing pause
   await db.query(atomicCredUpdate, [JSON.stringify({ token: 'new' }), 6])
   const r6 = await db.query('SELECT extra, temp_unschedulable_reason FROM accounts WHERE id = 6')
   assert.equal(r6.rows[0].extra, null)
   assert.equal(r6.rows[0].temp_unschedulable_reason, 'apikey_quota_window_exhausted')
   // Changed combined Mistral+Quota API key atomically clears both owners while keeping quota_script, keep_me, and other-model
   await db.query(atomicCredUpdate, [JSON.stringify({ api_key: 'new' }), 7])
   const r7 = await db.query('SELECT extra, temp_unschedulable_reason FROM accounts WHERE id = 7')
   assert.equal(r7.rows[0].extra.quota_script, 'keep-both')
   assert.equal(r7.rows[0].extra.keep_me, 7)
   assert.equal(r7.rows[0].extra.mistral_usage_snapshot, undefined)
   assert.deepEqual(r7.rows[0].extra.model_rate_limits, { 'other-model': '2099-01-01' })
   for (const k of managedKeys) assert.equal(r7.rows[0].extra[k], undefined)
   assert.equal(r7.rows[0].temp_unschedulable_reason, null)
   // Changed API key preserves wildcard-trap pause apikey_quotaXfoo while clearing managed keys
   await db.query(atomicCredUpdate, [JSON.stringify({ api_key: 'new' }), 8])
   const r8 = await db.query('SELECT extra, temp_unschedulable_reason FROM accounts WHERE id = 8')
   assert.equal(r8.rows[0].extra.apikey_quota_exhausted, undefined)
   assert.equal(r8.rows[0].temp_unschedulable_reason, 'apikey_quotaXfoo')

   // 5h. Locked RevertProxyFallback: SELECT ... FOR UPDATE -> real M5+host reversal -> post-reversal Quota cleanup (dirty change, same-proxy, clean row rollback, no-fallback 0 rows)
   const realRevertSQL = `UPDATE accounts
     SET proxy_id = proxy_fallback_origin_id, proxy_fallback_origin_id = NULL,
       extra = CASE WHEN platform = 'mistral' AND type = 'apikey' AND proxy_id IS DISTINCT FROM proxy_fallback_origin_id THEN ${mistralCleanupExpr} ELSE extra END
     WHERE id = $1 AND proxy_fallback_origin_id IS NOT NULL AND deleted_at IS NULL`
   const postRevertQuotaSQL = `UPDATE accounts
     SET extra = extra - $2::text[],
       temp_unschedulable_until = CASE WHEN left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_' THEN NULL ELSE temp_unschedulable_until END,
       temp_unschedulable_reason = CASE WHEN left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_' THEN NULL ELSE temp_unschedulable_reason END
     WHERE id = $1 AND type = 'apikey' AND deleted_at IS NULL
       AND (extra ?| $2::text[] OR left(COALESCE(temp_unschedulable_reason, ''), 13) = 'apikey_quota_')`
   // Row 9: dirty combined Mistral+Quota real proxy change
   await db.exec('BEGIN')
   const lock9 = await db.query('SELECT proxy_id IS DISTINCT FROM proxy_fallback_origin_id AS changed FROM accounts WHERE id = $1 AND proxy_fallback_origin_id IS NOT NULL AND deleted_at IS NULL FOR UPDATE', [9])
   assert.equal(lock9.rows[0].changed, true)
   await db.query(realRevertSQL, [9])
   await db.query(postRevertQuotaSQL, [9, managedKeys])
   await db.exec('COMMIT')
   const r9 = await db.query('SELECT proxy_id, proxy_fallback_origin_id, extra, temp_unschedulable_reason FROM accounts WHERE id = 9')
   assert.equal(Number(r9.rows[0].proxy_id), 10)
   assert.equal(r9.rows[0].proxy_fallback_origin_id, null)
   assert.equal(r9.rows[0].extra.quota_script, 'keep-both')
   assert.equal(r9.rows[0].extra.mistral_usage_snapshot, undefined)
   assert.equal(r9.rows[0].extra.apikey_quota_exhausted, undefined)
   assert.equal(r9.rows[0].temp_unschedulable_reason, null)
   // Row 10: same-proxy no-op skips Quota cleanup
   await db.exec('BEGIN')
   const lock10 = await db.query('SELECT proxy_id IS DISTINCT FROM proxy_fallback_origin_id AS changed FROM accounts WHERE id = $1 AND proxy_fallback_origin_id IS NOT NULL AND deleted_at IS NULL FOR UPDATE', [10])
   assert.equal(lock10.rows[0].changed, false)
   await db.query(realRevertSQL, [10])
   await db.exec('COMMIT')
   const r10 = await db.query('SELECT extra, temp_unschedulable_reason FROM accounts WHERE id = 10')
   assert.equal(r10.rows[0].extra.apikey_quota_exhausted, 'stale')
   assert.equal(r10.rows[0].temp_unschedulable_reason, 'apikey_quota_window_exhausted')
   // Row 11: clean row locked before reversal + rollback restores proxy_id and origin
   await db.exec('BEGIN')
   const lock11 = await db.query('SELECT proxy_id IS DISTINCT FROM proxy_fallback_origin_id AS changed FROM accounts WHERE id = $1 AND proxy_fallback_origin_id IS NOT NULL AND deleted_at IS NULL FOR UPDATE', [11])
   assert.equal(lock11.rows[0].changed, true)
   await db.query(realRevertSQL, [11])
   await db.exec('ROLLBACK')
   const r11 = await db.query('SELECT proxy_id, proxy_fallback_origin_id FROM accounts WHERE id = 11')
   assert.equal(Number(r11.rows[0].proxy_id), 20)
   assert.equal(Number(r11.rows[0].proxy_fallback_origin_id), 10)
   // Row 12: non-fallback returns 0 rows (maps to ErrAccountNotInFallback)
   const lock12 = await db.query('SELECT proxy_id IS DISTINCT FROM proxy_fallback_origin_id AS changed FROM accounts WHERE id = $1 AND proxy_fallback_origin_id IS NOT NULL AND deleted_at IS NULL FOR UPDATE', [12])
   assert.equal(lock12.rows.length, 0)

   await db.close()
   console.log('PGLITE_PHASEB_OK')
   JS
   COMPOSED="$BASE/composed" node "$TMP_PG/verify-phaseb.mjs"
   ```
   Upstream `//go:build integration` suites (such as `channel_monitor_quota_integration_test.go`) remain reported explicitly as skipped under `-tags=unit`.

6. **Compiled Darwin `arm64` CLI + setup-mode runtime smoke, binary freshness, foreign-OS scan & cache hygiene** (private `mktemp -d`, direct binary PID via `exec`, separate empty-dir checks for `home`/`data`/`work`, guaranteed POSIX cleanup trap):
   ```sh
   set -eu
   SMOKE=$(mktemp -d)
   PID=""
   cleanup_smoke() {
     if [ -n "$PID" ] && kill -0 "$PID" 2>/dev/null
     then
       kill -TERM "$PID" 2>/dev/null || true
       wait "$PID" 2>/dev/null || true
     fi
     if [ -d "$SMOKE" ]
     then
       /usr/bin/trash "$SMOKE"
     fi
   }
   trap cleanup_smoke EXIT
   mkdir -p "$SMOKE/home" "$SMOKE/data" "$SMOKE/work"
   BIN="$PWD/dist/build/darwin-arm64/sub2api-plugins-v0.2.30-darwin-arm64"
   HOME="$SMOKE/home" "$BIN" -version
   HOME="$SMOKE/home" "$BIN" -help

   (cd "$SMOKE/work" && exec env -i PATH="$PATH" HOME="$SMOKE/home" DATA_DIR="$SMOKE/data" SERVER_HOST=127.0.0.1 SERVER_PORT=0 "$BIN" >"$SMOKE/server.log" 2>&1) &
   PID=$!
   PORT=""
   for _ in 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20
   do
     PORT=$(lsof -a -p "$PID" -iTCP -sTCP:LISTEN -nP 2>/dev/null | awk 'NR>1 {sub(/^.*:/, "", $9); print $9; exit}')
     if [ -n "$PORT" ]
     then
       break
     fi
     sleep 0.2
   done
   test -n "$PORT"
   curl --max-time 3 -fsS "http://127.0.0.1:$PORT/setup/status" | grep -q '"needs_setup":true'
   kill -TERM "$PID"
   RC=0
   wait "$PID" || RC=$?
   PID=""
   test "$RC" -eq 143
   test -z "$(lsof -iTCP:"$PORT" -sTCP:LISTEN -nP 2>/dev/null)"
   test -z "$(ls -A "$SMOKE/home")"
   test -z "$(ls -A "$SMOKE/data")"
   test -z "$(ls -A "$SMOKE/work")"

   file dist/build/*/*
   TZ=UTC stat -f '%Sm %z %Sp %N' -t '%Y-%m-%dT%H:%M:%SZ' dist/build/*/*
   for b in dist/build/*/*
   do
     test -z "$(find plugins scripts tests -type f \( -name '*.patch' -o -name '*.go' -o -name '*.py' -o -name '*.ts' -o -name '*.cjs' \) -newer "$b")"
   done
   find plugins dist scripts tests \( -name '__pycache__' -o -name '*.pyc' -o -name '._*' \)
   ```
   *Known runtime limit*: Normal-mode graceful SIGTERM teardown (`main.go:152,181`), `/health`, and live background worker/disconnect execution require PostgreSQL and Redis (`wire_gen.go:35`, `ent.go:104`), which are not running on this Darwin host. Those runtime paths are verified by `-tags=unit` Go tests via `scripts/build.py` and PGlite 17.5 SQL tests rather than claimed from setup-mode smoke.

7. **Built-host Chromium `1440x900 2x` visual & interaction verification**:
   - Serve the real Vite output `$BASE/composed/backend/internal/web/dist` (with SPA history fallback per `frontend/vite.config.ts:102-104`) AND serve the real assembled `/codex-eval` HTML (running the exact placeholder substitution from `$BASE/composed/backend/internal/codexeval/web.go:66-93` over the embedded files) on the SAME ephemeral `127.0.0.1:0` HTTP origin (closed on exit), with Playwright Chromium (`viewport: { width: 1440, height: 900 }`, `deviceScaleFactor: 2`), aborting all non-loopback requests via `page.route` and mocking only admin JSON fixtures for the 5 touched views.
   - Output directory: `<artifact-dir>/phaseb-verify/` (passed at runtime, never hard-coded into `.trellis/tasks/`).
   - Required views & states (across EN/ZH and light/dark themes, asserting zero `pageerror`, zero unexpected `console.error`, AND scanning visible DOM text for zero raw JS exceptions or internal scaffolding):
     - `AccountUsageCell`: Mistral official/relay + script, Gemini official + script, Ollama + script (asserting visible heading text `Custom quota script` / `自定义额度脚本` above nonempty script results/errors), narrow table width, empty/loading/error states (settling Row 3 with `errors[String(id)]` + native Mistral `Vibe 48%` while holding Row 2 pending in a separate request so Row 2 visibly renders the script skeleton and Row 3 visibly renders the error before capture), and **high-count overflow/scroll** (scrollable high-row-count account table with multi-window native + script siblings checking zero overlap or clipping). Confirmation dialogs: not applicable (read-only cell).
     - `CodexEvalView`: root-relative `/codex-eval` iframe URL with theme/locale/port, valid active Candy loading state (`type: "candy"`, matching `run.target: { account_id, group_id }`, numeric `progress: { done, total }` matching `app.js:161-177` & `candy.js:45` with zero JS exceptions or error banners) and storage-error state. High-count scroll and destructive confirmation: not applicable (single iframe host).
     - `MonitorFormDialog`: Mistral selection, `probe`/`quota_probe` disabled states, quota-only provider switching, real keyboard navigation (`Tab`/`Arrow`/`Enter`/`Escape` with focus and selection assertions), **high-count overflow/scroll** (all **12 real provider buttons** without inventing fake production providers + scrollable linked-account selector with 20 accounts), and **confirmation states** (create AND edit save confirmation closing the dialog and rendering the updated row, plus edit `Escape` dismissal without an extra save).
     - `MonitorFiltersBar`: Mistral filter option, real keyboard selection (`Focus` + open + `Arrow` + `Enter` asserting menu closure, committed provider value, reload request, and filtered table rows), and **high-count overflow/scroll** in provider filter dropdown. Confirmation dialogs: not applicable (filter bar only).
     - `MonitorQuotaView`: `no_budget` + three-state PayG (`true`, `false`, omitted) localized text without progress bar, degraded/error/empty states, and **high-count overflow/scroll** (multi-wallet `vibe` + `api` tiers comparing full backend-sanitized Mistral localized error text with wrapped rendered DOM text without 48-char ellipsis clipping). Confirmation dialogs: not applicable (read-only display).
   - Cleanup after all checks: `/usr/bin/trash "$BASE"`.

---

## 5. Exact Gated Spec Paragraph Splits (Round 2 — Edit ONLY After User Approval)

The content edits to all 5 gated specs (`backend/{api-key-quota,runtime-installation,gemini-decisions}.md`, `frontend/{hook-guidelines,state-management}.md`) were already applied after Stage 1 approval. Round 2 proposes ONLY blank-line topic-boundary paragraph splits (`<= 6` sentences per paragraph, zero wording edits, zero new semicolons) on the 3 backend specs:

1. **`P:.trellis/spec/backend/api-key-quota.md`**:
   - Split lines `5-12` (9 sentences) into 2 paragraphs (`5-8` [4] + `9-12` [5]).
   - Split lines `83-90` (8 sentences) into 2 paragraphs (`83-87` [5] + `88-90` [3]).
   - Split lines `253-263` (11 sentences) into 3 paragraphs (`253-254` [2] + `255-260` [6] + `261-263` [3]).
   - Split lines `331-337` (7 sentences, lines `335-336` changed) into 2 paragraphs (`331-334` [4] + `335-337` [3], blank line after line 334).
2. **`P:.trellis/spec/backend/runtime-installation.md`**:
   - Split lines `84-91` (12 sentences) into 3 paragraphs (`84-87` [6] + `88-89` [4] + `90-91` [2]).
   - Split lines `197-208` (17 sentences) into 4 paragraphs (`197-198` [2] + `199` [5] + `200-203` [5] + `204-208` [5]).
3. **`P:.trellis/spec/backend/gemini-decisions.md`**:
   - Split lines `135-138` (8 sentences) into 2 paragraphs (`135-136` [3] + `137-138` [5]).
   - Split lines `246-249` (7 sentences) into 2 paragraphs (`246-247` [5] + `248-249` [2]).
4. **`P:.trellis/spec/frontend/hook-guidelines.md`** (`5` sentences at `53-57`) & **`P:.trellis/spec/frontend/state-management.md`** (`4` sentences at `78-81`): already compliant, zero further edits.

---

## 6. Complete Plain-Language Summary

This revised Round 2 plan keeps all 31 verified Phase A files intact, targets Sub2API v0.2.30, and resolves the Round 1 findings without adding any new named Go or TypeScript types or hollow wrappers.

1. **Account cell display and stale-balance invalidation**: Native provider quota blocks and custom script blocks render as independent siblings under one observer root with zero cross-plugin dependencies. `UpstreamQuotaUsage.vue` keeps its unchanged Phase A props. Parent `AccountUsageCell.vue` renders a visible localized script heading, a separate visible pending script skeleton, and direct parent transport error text that outranks stale script errors via `:show-error="!error"`. Unreachable `AccountQuotaInfo`, the dead local Gemini map, unused autoload options, and the unread `extra` parameter on `buildGeminiNativeUsageRefreshKey` are removed while keeping the three fields the helper reads. `AccountsView.vue` uses existing `usageBatchCache.refreshKey` and `usageBatchRequestTokenByAccountId` in `queueBatchedUsage` to clear stale displayed balances, errors, loading flags, and queued IDs whenever the key changes or metadata is missing, while preserving same-key manual refreshes.
2. **Embedded URL helper**: `buildEmbeddedUrl` retains the opt-in sixth parameter and post-parse same-origin guard. Only `CodexEvalView.vue` opts in, and `test_embedded_url.test.ts` drops duplicate default checks already covered by the imported upstream suite.
3. **Atomic credential, locked reversal, and non-overlapping proxy cleanup**: `UpdateCredentials` folds Quota cleanup atomically into the single existing `UPDATE accounts` statement with two parameters using `pq.StringArray` serialization, eliminating the clean-row race and matching all nine upstream credential regex expectations in static probes while staying disjoint from Mistral's middle branch. `RevertProxyFallback` keeps Mistral's reversal hunk untouched, locks the row via `SELECT ... FOR UPDATE`, invokes `revertProxyFallbackOnExec` on a minimal `{sql: exec}` receiver without copying the repository, and clears Quota after reversal when the proxy changed. `proxy_repo.go` shares one cleanup expression per owner, binds `pq.Array` directly, combines null and replacement expiry branches via `IS NOT DISTINCT FROM`, and deduplicates IDs once in `enqueueProxyProbeAccountChanges`. Two unchanged upstream ordered SQL mock tests in `proxy_repo_upstream_billing_probe_test.go` remain a documented exception pending user approval so both plugins stay independent.
4. **Gemini Decisions updates**: Official Gemini API-key 429 responses reuse the upstream subsecond retry parser after policy gates. Both Decisions routes check client disconnection immediately before dispatch and before detaching or sending so pre-dispatch cancels release slots once and return `499` with zero upstream calls or billing, while mid-flight disconnects continue draining and bill complete 2xx responses once.
5. **Candy official headers and SIWC guard**: Official OpenAI API-key evaluations skip both Codex probe headers and the caller header copy loop, keeping Bearer auth, JSON, streaming Accept, explicit account User-Agent, and final header overrides. Official Anthropic headers, unmodified evaluation payloads, and SIWC parent-account state gating stay intact.
6. **Mistral background refresh and V1 channel monitor**: One pure `mistralParseOfficialAccount` parser feeds `mistralOfficialAccountEligible`, `mistralValidatedBillingTargets`, `mistralMonitorQuotaIdentityKey`, and `fetchUncached`, passing parsed mode and fallback directly into `fetchMistralQuota`. `queryMistralQuota` builds one frozen snapshot preserving both endpoint HTTP statuses and requiring non-null JSON objects before returning peer-timeout or save errors, propagating partial results so worker 15-minute backoff and monitor 401/403 `failed` precedence never drop known statuses. `ChannelMonitorQuotaFetcher` uses one real `Fetch -> fetchShared -> fetchUncached` path preserving upstream direct test signatures, uses explicit `identityKey` parameters on cache helpers, and returns an uncached error with distinct stale text when pre-publish identity fails. `CNProviderBalanceCheckService` uses single map initialization and a single locked prune pass. `MonitorQuotaView.vue` wraps full backend-sanitized Mistral errors without 48-character ellipsis truncation.
7. **Tests, browser verification, specs, and manifest exception**: Plugin tests remove sleeps, unbounded waits, broad relay fallbacks, and stub-only filter checks, and fix the `proxies.getAllWithCount` mock. Browser verification serves the real `backend/internal/web/dist` build and assembled `/codex-eval` page on one loopback origin, covering visible script headings, separate Row 2 loading and Row 3 error states, valid Candy loading fixtures, wrapped Mistral errors, all 12 real providers plus 20 linked accounts, committed keyboard filter selection, and create/edit save plus Escape dismissal. Three backend specs add blank lines only to split paragraphs exceeding six sentences with zero wording changes, and the 17-entry manifest exception remains indexed in `slimming-evidence.md` under the 131,072-byte hook limit.

The total Phase B scope stays fixed at the 19 code, patch, and test files plus the 5 gated specification files, with 0 new named Go or TypeScript types.
