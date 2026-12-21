# Research: Quota and Mistral follow-up plan

- Query: Plan Items 1, 3, 4, 8a, 8b, and 10 before implementation.
- Scope: Sub2API v0.2.30 and the active Quota and Mistral plugin patches.
- Date: 2026-12-19

## Findings

### Sources and evidence

`U:path:line` names the unpatched v0.2.30 source in `<tmp>/v0230`.
`A:path:line` names the source after the active patches in `<tmp>/composed`.
`P:path:line` names a file in this repository or a plugin working tree.
The [v0.2.30 release](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.30) is the upstream baseline.
`P:scripts/build.py:61` and `P:scripts/build.py:81` define plugin and patch order.
`P:.trellis/spec/backend/api-key-quota.md:1` is the current Quota contract.
The prior design and accepted decisions are at `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/dataflow-and-abstraction-design.md:379` and `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/v0230-audit-decisions.md:1`.

The current Quota patch applies alone to v0.2.30.
The current six Mistral patches apply alone in their patch order.
The current patches also apply with Mistral before Quota and with Quota before Mistral.
All current active patches apply in the build order.
These checks cover the current patches only.
No proposed edit or proposed hunk has been applied or verified.
No Go build or test was run for this research.

### Item 1: independent account observations

#### Current dataflow

1. `hasQuotaScript` accepts a nonblank script for an API-key account at `A:frontend/src/utils/accountUsageRefresh.ts:32`.
2. `showUsageWindows` sends such accounts to the generic branch at `A:frontend/src/components/account/AccountUsageCell.vue:893`.
3. `shouldFetchUsage` independently accepts those accounts at `A:frontend/src/components/account/AccountUsageCell.vue:910`.
4. `AccountsView` independently accepts them for batches at `A:frontend/src/views/admin/AccountsView.vue:810`.
5. The single or batch response fills `usageInfo` and the associated cache at `A:frontend/src/components/account/AccountUsageCell.vue:1598`.
6. `UpstreamQuotaUsage` maps script fields, errors, and zero balances at `A:frontend/src/components/account/UpstreamQuotaUsage.vue:7`.
7. The generic branch renders local statistics and local quota bars at `A:frontend/src/components/account/AccountUsageCell.vue:718` and `A:frontend/src/components/account/AccountUsageCell.vue:752`.

The native multi-protocol branch chooses Ollama, OpenCode, Mistral, or CN cells at `A:frontend/src/components/account/AccountUsageCell.vue:517`.
Mistral has its own probe and snapshot at `A:frontend/src/components/account/MistralQuotaCell.vue:71` and `A:frontend/src/components/account/MistralQuotaCell.vue:103`.
The script writes Quota scheduling state at `A:backend/internal/service/account_usage_service.go:415`.
The Mistral probe writes its own wallet state at `A:backend/internal/service/mistral_usage.go:297`.
Neither observation replaces the other.

#### Proposed rendering and refresh

- Remove only the script exclusion from `showUsageWindows`.
- Put a stable `rootRef` around the existing native and generic branches.
- Render the script result as a sibling after the selected native branch.
- Keep the current generic remote display for API keys without scripts.
- Keep `shouldFetchUsage`, batch eligibility, request tokens, cache keys, and five-minute cache behavior.
- Render a script block only for a visible window, a balance including zero, or a script error.
- Render scripted API-key local statistics and local quota bars once in a common owner.
- Suppress their former branch copies when that common owner is active.
- Keep the native branch controls and probe errors in the native branch.
- Show a single empty placeholder only when no native data, native reason, script data, local data, or local loading state is visible.

Use `admin.accounts.usageWindow.upstreamQuota` for a native remote quota title.
Use `admin.accounts.quotaScript.label` for the script source title.
The labels exist in `A:frontend/src/i18n/locales/en/admin/accounts.ts:6` and `A:frontend/src/i18n/locales/zh/admin/accounts.ts:6`.
Keep the Gemini simulated-quota explanation at `A:frontend/src/components/account/AccountUsageCell.vue:680`.
Use compact block spacing and `min-w-0` with a bounded width.
Review `min-w-[220px]` in `A:frontend/src/components/account/CNProviderQuotaCell.vue:5` and `A:frontend/src/components/account/MistralQuotaCell.vue:2`.
Verify the actual narrow table instead of hiding data with clipping.

An ineligible Mistral cell currently renders its own dash at `A:frontend/src/components/account/MistralQuotaCell.vue:27`.
In M6, mount it only when the existing `cnQuotaCellVisible` is true.
An ineligible account then reaches the existing generic CN placeholder at `A:frontend/src/components/account/AccountUsageCell.vue:543`.
Let Quota suppress that placeholder when a script or local block has visible data.
Quota must not import the Mistral component or test for its platform.
`CNProviderQuotaCell` itself renders nothing when ineligible at `A:frontend/src/components/account/CNProviderQuotaCell.vue:2`.
Ollama can show an ineligibility reason at `A:frontend/src/components/account/OllamaCloudUsageCell.vue:77`.
Keep that reason. Suppress only its reasonless dash when another block has visible data.
Add an optional empty-placeholder control to that cell with its current display as the default.
Pass the control from the parent when a sibling has visible data.

#### Gemini needs a separate native result

The Gemini branch reads `usageInfo` at `A:frontend/src/components/account/AccountUsageCell.vue:946` and `A:frontend/src/components/account/AccountUsageCell.vue:1312`.
It does not read the simulated bars from `account.extra`.
For a script account, `getUsageForAccount` returns the script result first at `A:backend/internal/service/account_usage_service.go:411`.
Reusing that result for Gemini can duplicate script output or show an incorrect unlimited state.

Keep the existing active single and batch result for the script.
For an official Gemini API-key account with a script, fetch a separate native result through `source=passive`.
Extend the passive service at `A:backend/internal/service/account_usage_service.go:703` to call `getGeminiUsage` for that case.
Keep account access checks at least as strict as the active usage path.
`getGeminiUsage` uses local quota configuration and usage logs at `A:backend/internal/service/account_usage_service.go:1146`.
It does not run a script or contact the upstream provider.
Use a separate native result, loading state, error, request sequence, and refresh key.
On account, identity, tier, or `last_used_at` change, reject older native replies and refresh this local observation.
Do not add Gemini `native_usage` to the script cache key.
That would rerun the script on every `last_used_at` change.
Clear the native result when the account ceases to qualify.
Never derive unlimited from the script result or from an unfinished or failed native request.

Preserve viewport behavior at `A:frontend/src/components/account/AccountUsageCell.vue:1662`.
Keep a mounted `rootRef` for `IntersectionObserver` at `A:frontend/src/components/account/AccountUsageCell.vue:1679`.
Preserve immediate saved-configuration refresh outside the viewport.
Keep native Gemini and script errors in their own blocks.
Route single and batch transport errors for scripted accounts to the script error owner.
Do not require a non-null usage result to render that error.
Do not show the same transport error in the native Gemini block.
The extra passive request is local and does not provide a remote fallback after script failure.

#### File and test plan

| Owner | Source anchor | Planned edit |
| --- | --- | --- |
| Quota | `P:plugins/sub2api-quota-extension/patches/quota-extension.patch:2071` | Change branch selection, common local data, script sibling, visibility, and stable observer root. |
| Quota | `A:backend/internal/service/account_usage_service.go:703` | Add the authorized local Gemini passive case. Preserve existing Anthropic behavior. |
| Quota | `A:frontend/src/utils/accountUsageRefresh.ts:76` | Keep the script refresh key stable. Derive the separate Gemini native key from its existing inputs. |
| Quota | `A:frontend/src/components/account/OllamaCloudUsageCell.vue:77` | Add a default-preserving control for the reasonless placeholder. |
| M6 | `P:plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch:76` | Add the existing visibility condition to the Mistral mount. Keep adjacent upstream lines unchanged. |
| Quota | `P:plugins/sub2api-quota-extension/tests/test_usage_cell.test.ts:219` | Reverse the Kimi native-cell absence assertion. Check one script block, one local statistics row, and one local quota bar. |
| Quota | `P:plugins/sub2api-quota-extension/tests/test_usage_batch.test.ts:1` | Check batch requests, same-key order, stale replies, manual refresh, and offscreen refresh. |
| M6 | `P:plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts:1` | Check eligible and relay Mistral cells with script-shaped sibling data. |

Add cell cases for Gemini native and script results, native errors, script errors, zero balance, no data, and script removal.
Check that a Gemini tier or `last_used_at` change refreshes only the native result.
Check that old native and script responses cannot overwrite new account state.
Check Ollama reason text and one placeholder for an ineligible Mistral-shaped row.
Quota standalone tests must use stubs and must not import Mistral files.
Add a backend passive Gemini authorization and no-script-execution case.

### Items 3 and 4: identity cleanup

#### Existing database and scheduler flow

`invalidateProxyProbeSnapshots` updates accounts only when a billing, Ollama, or OpenCode snapshot matches at `A:backend/internal/repository/proxy_repo.go:224`.
A Quota-only or Mistral-only row does not satisfy that predicate.
An ordinary proxy identity edit calls this function and enqueues returned IDs inside the transaction at `A:backend/internal/repository/proxy_repo.go:187`.
An expired proxy without a fallback switch uses the same transaction-bound path at `A:backend/internal/repository/proxy_repo.go:751`.

An expiry switch has separate null and replacement-proxy SQL branches at `A:backend/internal/repository/proxy_repo.go:764` and `A:backend/internal/repository/proxy_repo.go:775`.
Each branch returns changed account IDs in the proxy transaction.
The outer sweep enqueues a bulk event after those transactions commit at `A:backend/internal/repository/proxy_repo.go:673`.
That event is best effort and the periodic rebuild is the current recovery path.
The existing switch and scheduler invalidation are not one atomic operation.

Manual reversal changes the proxy and already uses `mistralQuotaCleanupSQL` at `A:backend/internal/repository/account_repo.go:4601`.
Its scheduler event is best effort after the update at `A:backend/internal/repository/account_repo.go:4618`.
This method does not immediately synchronize the scheduler snapshot.
The service then propagates the restored proxy to shadow accounts at `A:backend/internal/service/admin_account.go:1818`.
Keep that behavior and its error contract.

#### Cleanup contract

Quota must remove every entry in `service.APIKeyQuotaManagedExtraKeys` at `A:backend/internal/service/account_upstream_quota.go:51`.
This includes `apikey_usage_unsupported_identity` as well as scheduling keys.
Keep `quota_script`, unrelated JSON, unrelated expiration, and non-Quota pauses.
Clear both pause fields only when the reason has the literal prefix `apikey_quota_`.
Do not use an unescaped SQL `LIKE 'apikey_quota_%'` as a literal prefix test.
The underscores in that expression are SQL wildcards.
Use a literal prefix comparison such as `left` with the actual prefix length.
The existing expressions at `A:backend/internal/repository/account_repo.go:3399` show the issue.
Review the affected cleanup call sites for the same ownership rule.

Mistral must reuse `mistralQuotaCleanupSQL` at `A:backend/internal/repository/account_repo_mistral_quota.go:48`.
It removes the wallet snapshot and the known Mistral scopes.
It preserves other object-valued model rate limits and unrelated account state.
For both plugins, use row predicates that select their own state even when the upstream snapshot predicate is false.
Close each `RETURNING` result before the next query on the transaction connection.
Union and deduplicate all changed account IDs before an outbox event.

`UpdateCredentials` is a general repository method at `A:backend/internal/repository/account_repo.go:923`.
The production direct call is in `A:backend/internal/service/account_credentials_persistence.go:28` and its current callers use OAuth flows.
Those callers include OpenAI agent identity and personal access token metadata, token refresh, Gemini, Antigravity, and CRS OAuth refresh.
See `A:backend/internal/service/openai_agent_identity.go:304`, `A:backend/internal/service/openai_alpha_search.go:519`, and `A:backend/internal/service/token_refresh_service.go:921`.
See also `A:backend/internal/service/oauth_refresh_api.go:392`, `A:backend/internal/service/gemini_token_provider.go:141`, `A:backend/internal/service/antigravity_token_provider.go:141`, and `A:backend/internal/service/crs_sync_service.go:400`.
Repository tests also call the method with API-key accounts, for example `A:backend/internal/repository/account_repo_upstream_billing_probe_update_test.go:379`.
Keep the general contract.
For an API-key row, clear Quota state atomically inside the single existing `UpdateCredentials` `UPDATE accounts` statement (preserving exact `$1 = credentialsJSON`, `$2 = id` arguments and existing CASE branches) when the complete stored credential JSON differs from `$1::jsonb`.
Keep Quota state and SQL `NULL` `extra` unchanged when credentials are unchanged or for non-API-key rows.
Preserve current transaction-context behavior, errors, and scheduler synchronization.

#### Proposed non-overlapping patch placement

This placement is a design, not verified hunk evidence.
Generate and check real three-context-line hunks before implementation is accepted.

1. In M5, insert a Mistral cleanup call before the existing query in `invalidateProxyProbeSnapshots`.
2. In M5, seed the existing `accountIDs` slice with those IDs at `A:backend/internal/repository/proxy_repo.go:252`.
3. Keep the original query text and its first context lines intact.
4. In Quota, close and check the original result set, then append the Quota cleanup IDs before the return using one deduplication owner.
5. Each patch merges its own IDs without referring to the other plugin's helper or variables.
6. For expiry switches, let M5 clean matching Mistral rows before the two existing switch branches.
7. In Quota, clean the returned changed IDs after the result set closes and before the transaction commits using a single unified `proxy_id IS NOT DISTINCT FROM $2` branch.
8. Guard both operations with the actual proxy change and the current locked row identity.
9. For manual reversal, run inside one transaction honoring both `dbent.TxFromContext` and `dbent.ErrTxStarted` using the transaction executor directly (no repository struct copy): lock the target row first via `SELECT proxy_id IS DISTINCT FROM proxy_fallback_origin_id ... FOR UPDATE`, run the inner reversal directly on that executor (keeping M5's `:4605` hunk intact), then run Quota cleanup on that locked account after reversal iff `proxyChanged` is true.
10. Keep M5's existing reversal SQL hunk and its surrounding lines intact in the inner method.
11. For `UpdateCredentials`, wrap the existing outer `extra = (CASE ... END)` expression with a conditional subtraction of managed Quota keys plus conditional `temp_unschedulable_*` clears inside the single existing `UPDATE accounts` statement, staying disjoint from M5's middle `WHEN platform = 'mistral'` branch.

The transaction executor must run lock, reversal, and post-reversal cleanup atomically.
It must roll back both on failure and preserve `ErrAccountNotInFallback`.
It must not clear state when current and origin proxy IDs are equal.
It must honor caller-owned transactions (both context-bound and constructor-bound) and avoid publishing a scheduler snapshot before commit.
Keep the existing post-update event semantics unless an implementation deliberately changes and tests that contract.
The M5 and Quota helpers must not reference each other.

For the UI, M6 owns its inserted Mistral line at `P:plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch:72`.
Quota should edit the CN placeholder condition at `A:frontend/src/components/account/AccountUsageCell.vue:547` without changing the M6 context.
Keep the M6 import context and the adjacent CN branch text intact.
Check standalone Quota, standalone Mistral, both patch orders, and full build order after the real edits.
If a hunk overlaps, move the owner boundary and regenerate the patches rather than adding cross-plugin checks.

#### Repository tests

Add focused cases to `P:plugins/sub2api-quota-extension/tests/test_account_repo_quota_test.go:1`.
Cover Quota-only rows, the unsupported identity key, literal prefix matching, non-Quota pauses, and preserved script data.
Cover direct and replacement-proxy expiry branches, no-switch expiry, real and no-op reversal, unchanged credentials, and changed credentials.
Check transaction rollback, returned IDs, and outbox behavior for each affected path.
Use deterministic concurrent identity changes to check that stale observations cannot restore cleared state.

Add cases to `P:plugins/sub2api-mistral-provider/tests/test_account_repo_mistral_quota_test.go:1`.
Cover Mistral-only rows, both expiry switches, no-switch expiry, and a shared row with unrelated model holds.
Check rollback and scheduler events. Retain the existing manual reversal coverage.
Run a combined-plugin case that checks both cleanup owners on the same account.

### Item 8a: unattended Mistral refresh

#### Existing worker

The worker requires the enable flag, repository, balance service, configuration, and a positive interval at `A:backend/internal/service/cn_provider_balance_check_service.go:62`.
`gateway.cn_providers.balance_check_enabled` defaults to true and the interval defaults to ten minutes at `A:backend/internal/config/config.go:2663`.
`ProvideCNProviderBalanceCheckService` uses ten minutes for a nonpositive configured interval at `A:backend/internal/service/wire.go:331`.
A directly constructed service with a nonpositive interval does not start.
The first run waits for one interval at `A:backend/internal/service/cn_provider_balance_check_service.go:74`.
These are configuration keys, not a separate per-provider administrator setting.

`ListByPlatform` selects active rows at `A:backend/internal/repository/account_repo.go:1480`.
The account probe target collector does not filter `Schedulable` or temporary pauses at `A:backend/internal/service/cn_provider_balance_check_service.go:237`.
That permits recovery of paused accounts.
The worker has four account probe slots at `A:backend/internal/service/cn_provider_balance_check_service.go:19`.
Each Mistral probe can run two endpoint requests concurrently at `A:backend/internal/service/mistral_usage.go:198`.
Thus four Mistral probes can make eight simultaneous upstream requests.
The total run deadline is 30 seconds plus the workload budget, capped at 300 seconds at `A:backend/internal/service/cn_provider_balance_check_service.go:158`.
Each quota probe has a 15-second upstream timeout at `A:backend/internal/service/cn_provider_quota_service.go:31`.
There is no Mistral background retry or 401, 403, or 429 backoff today.

#### Proposed integration

M5 should add Mistral to `collectAccountProbeTargets` and reuse `accountProbeTarget` and `CNProviderQuotaService`.
Extract a shared official-account eligibility check from `mistralValidatedBillingTargets` at `A:backend/internal/service/mistral_usage.go:46`.
Require an API key and the same effective official HTTPS billing identity.
Accept `vibe_http`, `vibe_acp`, and `payg` after `mistralAccountSettings` validation at `A:backend/internal/service/mistral.go:159`.
Skip third-party targets before enqueueing a probe.
Do not mark their accounts in error or emit a recurring probe error.
Recheck eligibility after loading the account for the probe.

Keep two mutex-protected maps on the worker, keyed by account ID.
Store the connection key in one map and the next eligible time in the other.
Use a 15-minute backoff after either endpoint returns 401, 403, or 429.
Replace the account's entry when its identity changes.
Remove expired and inactive entries each cycle.
Do not retain secrets in map keys or logs.
A changed account or proxy identity must permit the next attempt immediately.
Manual probes bypass this background-only backoff.
Do not add a new worker, configuration switch, HTTP parser, or repository writer.

Both endpoint statuses must survive the probe result.
Current code recognizes 401 but can report success when the subscription endpoint returns 403 at `A:backend/internal/service/mistral_usage.go:225`.
On a successful identity-safe write, reuse the existing scheduler event and snapshot synchronization in `A:backend/internal/repository/account_repo_mistral_quota.go:177`.
Do not mark a stale or rejected write as a successful background recovery.

Add worker and probe cases to `P:plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go:1`.
Cover enable and interval behavior, all modes, active but paused accounts, relay skips, each endpoint's 401 and 403, 429, backoff expiry, identity changes, and manual bypass.
Check the concurrency bound, stale writer rejection, and recovery scheduler update with deterministic barriers.

### Item 8b: V1 channel monitor

#### Migration and validation

The last v0.2.30 migration is `U:backend/migrations/252_channel_pricing_ultrafast_multiplier.sql:1`.
The earlier provider checks are in `U:backend/migrations/243_ollama_cloud_channel_monitor_provider.sql:13`.
The runner discovers embedded SQL files, sorts complete filenames, and tracks each filename and content checksum at `A:backend/internal/repository/migrations_runner.go:176`.
It does not require sequential numbers.

Add `backend/migrations/253_mistral_channel_monitor_provider.sql` in M5.
For both monitor and request-template provider checks, build the union of the existing check expression and `provider = 'mistral'`.
Preserve all existing providers. Fail clearly if an expected check is absent rather than inventing a narrower list.
Do not change an applied migration.
A later upstream file with a different full name is a separate migration even if its number matches.
If a later migration replaces the check without Mistral, add a new forward migration.
The already recorded plugin migration will not run again.

Add the provider and quota-only rule at `A:backend/internal/service/channel_monitor_const.go:11` and `A:backend/internal/service/channel_monitor_validate.go:15`.
Do not add Mistral to the probe-capable set.
At `A:backend/internal/service/channel_monitor_validate.go:221`, require a Mistral API-key account and an eligible official billing target.
Reject relay accounts at create and update validation.
Recheck at execution because the account can change later.
The existing linked-account path checks the matching platform at `A:backend/internal/service/channel_monitor_service.go:412`.

Update both Ent schemas at `A:backend/ent/schema/channel_monitor.go:37` and `A:backend/ent/schema/channel_monitor_request_template.go:41`.
Update their generated provider enums and validators at `A:backend/ent/channelmonitor/channelmonitor.go:172` and `A:backend/ent/channelmonitorrequesttemplate/channelmonitorrequesttemplate.go:98`.
Update the generated migration schema at `A:backend/ent/migrate/schema.go:1`.
The database migration alone cannot pass Ent's pre-save validators.

#### Observation and cache dataflow

The V1 quota path is monitor service to quota fetcher to account probe to snapshot to check result.
See `A:backend/internal/service/channel_monitor_service.go:636` and `A:backend/internal/service/channel_monitor_quota_fetcher.go:131`.
Route Mistral through the existing `CNProviderQuotaService.QueryUsageForAccount` and its Mistral probe.
Do not call the two billing endpoints or the snapshot writer from a second implementation.

The current probe discards zero-budget wallets from `Tiers` at `A:backend/internal/service/mistral_usage.go:281`.
It also merges partial updates with old saved data at `A:backend/internal/repository/account_repo_mistral_quota.go:217`.
The probe singleflight only mutates the account pointer owned by the executing call at `A:backend/internal/service/mistral_usage.go:308`.
Other waiters cannot safely read their own `account.Extra` for the new observation.

Extend the existing `MistralQuotaSnapshot` with the two endpoint statuses and parse-validity flags.
Attach an immutable pointer to that observation to the existing `CNProviderQuotaProbeResult` as an internal field with no JSON output.
Its existing `Updates` map carries the newly observed wallet fields, including zero and absent PayG.
Its existing `Persisted` result says whether the identity-safe write succeeded.
Freeze the observation before the singleflight returns it.
The monitor consumes that shared result, not a mutated account pointer or a merged old snapshot.
If either endpoint fails, required wallet data is absent, or the writer rejects the observation, return an unsuccessful snapshot.
Never combine a new partial response with an older wallet to claim a fresh healthy result.

The current monitor cache and flight use only account ID at `A:backend/internal/service/channel_monitor_quota_fetcher.go:71` and `A:backend/internal/service/channel_monitor_quota_fetcher.go:139`.
Keep its five-minute success and one-minute error TTLs at `A:backend/internal/service/channel_monitor_const.go:89`.
Load the current account before accepting a cache hit so a platform change cannot reuse an old provider result.
For Mistral, compare the current connection and proxy identity before a cache hit.
Include account mode and `allow_api_fallback` because they change the monitor result.
Use the same identity in the singleflight key.
Recheck the current identity before publishing a result or accepting an in-flight result.
An old identity or rejected writer must not produce `operational`.

#### Wallet status and display contract

The active lane is `api` for `payg` and `vibe` for either Vibe mode.
The `api` lane is an allowed fallback only when `allow_api_fallback` is true.
Require a valid observation for every lane that the selected mode can use.
An unpermitted wallet does not determine the monitor status.
An inactive fallback wallet does not make a healthy primary lane degraded.
Show that wallet as a separate tier when fallback is allowed.

| Observation | V1 status |
| --- | --- |
| Active wallet has positive budget and use below 90 percent | `operational` |
| Active wallet has zero budget and explicit PayG enabled | `operational` |
| Active wallet use is at least 90 percent | `degraded` |
| Primary Vibe wallet is unavailable and an allowed API fallback is available | `degraded` |
| All permitted wallets have zero budget or are exhausted without explicit PayG | `degraded` |
| Either endpoint returns 401 or 403 | `failed` |
| Either endpoint returns 429, transport failure, timeout, invalid JSON, or another unsuccessful status | `error` |
| Required wallet is missing, the result is stale, or the identity-safe write is rejected | `error` |

Evaluate credential failures before other endpoint failures and wallet thresholds.
The upstream mapping uses `failed` for credentials and `error` for other fetch failures at `A:backend/internal/service/channel_monitor_quota_fetcher.go:647`.
The monitor conservatively treats zero budget with absent PayG as unavailable.
The current scheduler requires explicit false for its zero-budget block at `A:backend/internal/service/mistral.go:215`.
This difference must be explicit in tests and user-facing status behavior.

Emit `MonitorQuotaSnapshot.source = mistral_quota`.
Emit a `vibe` tier for the Vibe primary and an `api` tier for the PayG primary or allowed fallback.
For positive budgets, use the observed percentage and reset time.
Extend the existing `MonitorQuotaTier` with optional `no_budget` and `payg_enabled` fields.
For zero budgets, set `no_budget` and preserve the optional PayG value.
Keep the wire-compatible numeric `used_percent`, but do not render its bar for a zero budget.
Show a localized no-budget or PayG label instead.
Add an optional `degraded_reason` to the existing snapshot for the wallet-aware decision.
For `mistral_quota`, `quotaDegradedHint` must use that decision instead of treating every tier as active.
Other sources keep their current generic threshold behavior.
These are fields on existing types, not new wrapper types.

#### Frontend, ownership, and tests

Add Mistral to `Provider`, `PROVIDERS`, `QUOTA_ONLY_PROVIDERS`, and icons at `A:frontend/src/api/admin/channelMonitor.ts:8`, `A:frontend/src/constants/channelMonitor.ts:44`, and `A:frontend/src/components/user/monitor/ProviderIcon.vue:1`.
Add the provider to the explicit form options at `A:frontend/src/components/admin/monitor/MonitorFormDialog.vue:473`.
Add it to the explicit filter options at `A:frontend/src/components/admin/monitor/MonitorFiltersBar.vue:101`.
Update `MonitorQuotaTier` and the shared view at `A:frontend/src/components/common/MonitorQuotaView.vue:10`.
Add Vibe, API, no-budget, and PayG text to the English and Chinese `monitorCommon` locales at `A:frontend/src/i18n/locales/en/dashboard.ts:506` and `A:frontend/src/i18n/locales/zh/dashboard.ts:511`.
Update `selectProvider` at `A:frontend/src/components/admin/monitor/MonitorFormDialog.vue:672`.
When switching between two quota-only providers, retain quota mode.
Only restore probe mode when the destination supports it.

M5 owns the new migration, backend monitor integration, probe result, and worker edits.
M6 owns monitor UI, frontend types, labels, and the existing Mistral account cell.
M1 through M6 must continue to own disjoint files.
The established M5 dependency remains M1 only, as recorded at `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/dataflow-and-abstraction-design.md:379`.
Review the final patch file lists to confirm this claim after editing.

Add `-tags=unit` Go cases executed via `scripts/build.py` (`tests/support.py`):
- In `test_mistral_service_test.go`: provider and mode validation, official and relay accounts, Ent pre-save validators (`channelmonitor.ProviderValidator("mistral")`, `channelmonitorrequesttemplate.ProviderValidator("mistral")`) and `ent/migrate/schema.go` enum checks, every status row, both endpoint failures, malformed JSON, missing required wallets, rejected writes, zero and absent PayG independently, singleflight waiters, and platform/account/proxy/mode/fallback changes across cache and in-flight requests. Use `channel_monitor_quota_mode_test.go:1` and `channel_monitor_quota_fetcher_test.go:1` as patterns.
- In `test_account_repo_mistral_quota_test.go` and `test_account_repo_quota_test.go`: `sqlmock` repository tests matching existing fixtures (migration `253` SQL file parse/structure checks plus proxy cleanup, rollback, outbox, and deterministic stale-CAS).
- Real PostgreSQL 17.5 SQL execution via ephemeral PGlite 0.3.14 (package-local `node "$TMP_PG/verify-phaseb.mjs"` in `<tmp>`, zero manual `go` commands): execute actual patched `243 -> 253` migration SQL (dynamic CHECK union preserving all prior providers, accepting `'mistral'`, rejecting invalid providers, failing cleanly on missing expected constraint) and actual patched `proxy_repo.go` / `account_repo.go` cleanup SQL (literal `left(reason,13)='apikey_quota_'` rejecting wildcard `apikey_quotaXfoo`, Quota-only/Mistral-only/combined rows, rollback, preserved unrelated holds). Report upstream `//go:build integration` tests (e.g. `channel_monitor_quota_integration_test.go`) explicitly as skipped under `-tags=unit` without a native PostgreSQL + Redis daemon, separate from passing PGlite and `sqlmock` evidence.
Add Vitest cases for quota-only provider switches and zero-budget tier text.
Use `A:frontend/src/views/admin/__tests__/MonitorFormDialog.accountSelector.spec.ts:1` and `A:frontend/src/components/common/__tests__/MonitorQuotaView.spec.ts:1` as patterns.
Under Add-on A, inspect the actual Chromium form and quota view in English and Chinese, in light and dark modes, at narrow widths, and with keyboard navigation (`Tab`, `Arrow`, `Enter`, `Escape`) plus disabled mode choices (`probe`, `quota_probe`).
V1 runs only when channel monitoring is enabled and the selected mode is V1 at `A:backend/internal/service/wire.go:1050`.
This change does not add a V2 active refresh.

### Abstraction and type budget

The prior Mistral design counted 61 named types at `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/dataflow-and-abstraction-design.md:66`.
This plan adds no required named Go struct or interface.
Reuse `accountProbeTarget`, `MistralQuotaSnapshot`, `CNProviderQuotaProbeResult`, `MonitorQuotaTier`, and `MonitorQuotaSnapshot`.
Add fields only where a current value loses information at an existing boundary.
Use existing Vue refs, a bounded map, and ordinary tuple returns for the remaining state.
Count actual declarations after implementation and explain any increase against the 61-type baseline.

### Item 10 and Item 1: exact proposed specification edits

These are proposed text replacements in `P:.trellis/spec/backend/api-key-quota.md:1`.
Do not edit the specification as part of this research.
Keep all other text in each section.

At line 10, replace:

> Accounts without a custom script retain native provider results and errors.

with:

> Without a script, native Gemini, Antigravity, and Grok results and errors stay unchanged.
> A blank base URL also keeps the native path and its errors.
> Other eligible API-key accounts with a nonempty official target return an empty successful usage result.

At lines 81 to 84, replace:

> Default detection reads custom API-key targets independently of the billing probe's switch or result.
> Reuse official-domain and adaptive-target selection. Preserve native Gemini, Antigravity, and Grok results and errors.
> Forward `forceProbe` to native Antigravity usage queries. Retain upstream manual-query controls and account rows during refresh.
> Malformed nonempty URLs must reach URL validation rather than the official-target shortcut.

with:

> Default detection reads custom API-key targets independently of the billing probe's switch or result.
> Reuse official-domain and adaptive-target selection.
> A blank base URL uses the native path and keeps its errors.
> For a nonempty base URL, preserve native Gemini, Antigravity, and Grok results and errors.
> For other eligible API-key platforms, an official target returns an empty successful `UsageInfo`.
> Forward `forceProbe` to native Antigravity usage queries.
> Retain upstream manual-query controls and account rows during refresh.
> Malformed nonempty URLs must reach URL validation rather than the official-target shortcut.

At lines 247 to 252, replace:

> Without a script, add general usage requests only for standard-cell API-key platforms with a nonempty `base_url`.
> Keep existing multi-protocol eligibility and native platform cells for those accounts.
> With a script, use the standard API-key remote quota display for every API-key platform.
> Hide the native `account.ollama_cloud_usage` cell while `usesQuotaScript` is true.
>
> Do not issue a second remote query or fall back after a custom failure. Keep local usage and quota information visible.

with:

> Without a script, add general usage requests only for standard-cell API-key platforms with a nonempty `base_url`.
> Keep existing multi-protocol eligibility and native platform cells for those accounts.
> With a script, show the native observation and the script observation as independent sibling blocks.
> Keep native controls and errors with the native block.
> Show the script block only when it has visible data or an error.
> Show local statistics and local quota bars once.
> Show one placeholder only when no native, script, or local data is visible.
> Keep an applicable native ineligibility reason visible.
> Do not issue a second remote query or fall back after a custom failure.
> A separate local Gemini passive request is permitted for a scripted official Gemini API-key account.

At lines 267 to 268, replace:

> Reuse the native Gemini snapshot expression as `native_usage` for Gemini API-key accounts without a quota script.
> Omit `native_usage` for script accounts so `last_used_at` changes do not rerun scripts.

with:

> Reuse the native Gemini snapshot expression as `native_usage` for Gemini API-key accounts without a quota script.
> Omit `native_usage` from the script refresh key so `last_used_at` changes do not rerun scripts.
> For an official Gemini API-key account with a script, store the local native result separately.
> Refresh that result when the native Gemini snapshot inputs change.
> Reject obsolete native replies by account, native refresh key, and request sequence.
> Keep native and script loading states and errors separate.

At line 286, replace:

> | Default mode without usable fields | No mapped fields and no query error |

with:

> | Default mode without usable remote fields | No mapped remote fields and no default-probe error. Native paths can still return their own errors. |

At line 311, replace:

> Accounts without scripts retain native errors. Custom errors use the existing usage error owner.

with:

> Without a script, the blank-base native path and the Gemini, Antigravity, and Grok native paths retain their errors.
> Other eligible API-key platforms with nonempty official targets return an empty successful `UsageInfo`.
> Custom errors use the script usage error owner.

At line 319, replace:

> Base: an official target without a script returns no new remote fields and retains the native cell's empty placeholder.

with:

> Base: an eligible non-Gemini, non-Antigravity, non-Grok API-key account with a nonempty official target returns an empty successful `UsageInfo`.
> Its cell shows a placeholder when no native or local data is visible.

## Caveats / Not Found

- This report does not implement the plan or change the specification.
- Existing patch application checks do not prove the proposed hunk layout or runtime behavior.
- The planned Gemini passive path changes an existing endpoint contract and needs regression tests.
- The proposed migration needs a database upgrade test for both existing provider checks.
- Go tests, frontend tests, browser checks, and actual proposed patch composition remain implementation acceptance work.
