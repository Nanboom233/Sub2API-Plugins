# D7 origin: upstream, QE-HEAD, and Phase B

The duplicate script dispatch already exists in QE-HEAD. Phase B retains that path and adds a separate duplicate Gemini passive path.
Upstream has the two-watcher structure. Upstream does not have the API-key timestamp key or the quota-script feature used in D7.
The observed Phase B defect remains real even though the script overlap predates Phase B.

## States and evidence

- **U** is [Sub2API v0.2.30](https://github.com/Wei-Shaw/sub2api/commit/bbdd6de93857a7c3c1a678488f9a963ba4406896), commit `bbdd6de93857a7c3c1a678488f9a963ba4406896`.
- **QE-HEAD** is U plus `git show HEAD:patches/quota-extension.patch` from quota extension commit `0fb087028e7d9f76241604770b8dee93ea3d0f4e`.
- **C** is U plus the current quota-extension patch. These labels apply to all file and line references below.

I applied each patch to the three relevant U frontend files in isolated scratch trees. I compared the requested source ranges and ran the original key functions.
I also ran the original watcher callbacks with Vue 3.5.43 and stub request functions. I changed the account and manual token in separate Vue ticks.
The callback test does not mount the application or send HTTP requests. Built-app Chromium verification on mobile (`700x850`) and desktop (`1440x900`) separately reproduced two active requests when Refresh returned a new `updated_at` while `/admin/accounts/upstream-billing-probe/settings` stayed pending, and two passive requests for official Gemini when `last_used_at` changed.

The Gate 2 report uses the full patch composition. Its Mistral patch adds two lines before the cell watchers.
Thus, the Gate 2 cell watcher lines are two lines later than the C-only lines below. See `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch:115-131`.

## Parent refresh handlers

All four requested C ranges are byte-identical to the corresponding U and QE-HEAD source ranges. Earlier edits cause the line offsets.

| C `AccountsView.vue` | U `AccountsView.vue` | QE-HEAD `AccountsView.vue` |
| --- | --- | --- |
| `1160-1176` | `1149-1165` | `1156-1172` |
| `1242-1250` | `1231-1239` | `1238-1246` |
| `1570-1590` | `1559-1579` | `1566-1586` |
| `1635-1650` | `1624-1639` | `1631-1646` |

The patches do change other parts of `AccountsView.vue`. C changes the usage-loaded callback and batch queue at `:329-339,842-847,915-950`.

The Refresh handler runs `load()` and `loadUpstreamBillingProbeGlobalState()` concurrently with `Promise.all`. It increments the manual token after both finish at C `AccountsView.vue:1578-1587`.
Inside `load()`, `baseLoad()` and then `refreshTodayStatsBatch()` run in sequence at C `:1242-1250`.
`useTableLoader.ts:52-61` publishes rows as soon as the list returns, even if probe settings are still pending.
The other control runs `await load()` and then increments the same token at C `AccountsView.vue:1641-1645`.

## Keys and watchers

- **U:** `updated_at` changes the OpenAI OAuth key at `utils/accountUsageRefresh.ts:32-52,73-74`. The Gemini key excludes `updated_at` and includes `last_used_at` at `:73-105`.
  Both watchers already exist at `AccountUsageCell.vue:1862-1891`. For an eligible OpenAI OAuth row, a changed timestamp can dispatch before the later manual-token dispatch.
  U does not support the scripted API-key path. A timestamp-only change to the D7 Gemini API-key fixture does not change its U key.
- **QE-HEAD:** The API-key key includes the script, connection fields, and `updated_at` at `utils/accountUsageRefresh.ts:106-123`.
  The API-key key watcher immediately requests usage at `AccountUsageCell.vue:1883-1894`. The manual-token watcher requests it again at `:1907-1922`.
  For a scripted eligible row, this happens when the list changes `updated_at` and the manual token follows after the first dispatch.
  QE-HEAD also routes an active script request to `ExecuteQuotaScript`; see `git show HEAD:patches/quota-extension.patch` at lines `1726-1736`.
- **C:** The API-key timestamp key remains at `utils/accountUsageRefresh.ts:126-143`. The two script dispatch paths remain at `AccountUsageCell.vue:1983-1997,2024-2044`.
  Phase B adds `geminiNativeRefreshKey` and its watcher at `:969-976,2013-2022`. It also adds `loadGeminiNativeUsage(true)` to the manual watcher at `:2030-2031`.
  A changed `last_used_at` can therefore start one native passive request before the manual token starts another. See C `utils/accountUsageRefresh.ts:76-100` and `AccountUsageCell.vue:1696-1712`.

In the watcher test, an official Gemini API-key row with only `updated_at` changed produced these callback counts, before and after the manual token:

| State | General usage callbacks | Separate native callbacks |
| --- | --- | --- |
| U | `0 -> 1` | Not present |
| QE-HEAD | `1 -> 2` | Not present |
| C | `1 -> 2` | `0 -> 1` |

For C, a `last_used_at` change produced `1 -> 2` native callbacks and one manual general usage callback.
The test covered single and batch callback paths. Actual batch sends depend on when the batch queue flushes.
QE-HEAD clears its pending batch set before the POST at `AccountsView.vue:847-863`. A held settings response permits the first batch to leave before the token queues another.

## Repair boundary

Coordinate the key-change and manual-token work for each refresh action and usage source. Preserve immediate standalone saves, stable-key manual refreshes, and later retries.
The trace does not prove that a repair must edit the cited parent handlers. It also does not establish a valid one-line repair.
Removing the token loses stable-key refresh. Removing `updated_at` loses detection of saved redacted keys required by `.trellis/spec/backend/api-key-quota.md:275-279`.
An in-flight-only guard misses the case where `/admin/accounts/upstream-billing-probe/settings` stays pending until the first script request settles with an error, after which the subsequent `usageManualRefreshToken` increment dispatches a second request that overwrites the error. Owner decision on 2026-12-21: skip refactoring upstream `AccountsView.vue` Refresh two-watcher timing in this task.

`.trellis/spec/frontend/state-management.md:78-81` forbids a second batch key map, configuration fields, and another invalidation watcher.
It permits the scripted official Gemini local watcher. It does not forbid every local state variable or every map.

The session did not expose the exact model identifier requested by the probe task.
